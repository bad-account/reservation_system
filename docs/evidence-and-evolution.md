## C01 Engineering Spike
- Question / unknown: Can a new team member perform a clean repository checkout and successfully build and run the project relying exclusively on the instructions in `README.md`, without the system crashing due to a missing local SQLite database or unconfigured SMTP credentials?  
- What we did: 
1. The second team member performed a clean clone of the repository into a fresh directory on his computer.
2. Attempted to compile and run the application using standard CLI commands (`dotnet build` and `dotnet run`).

- Observed result: During the first run, attempting to complete a reservation caused an email to not be sent due to missing configuration keys. The SQLite database schema was successfully created and seeded on application launch via `Database.Migrate()` / `EnsureCreated()`. After adding the step-by-step setup guide in `README.md`, the run succeeded on the first attempt without errors.

- Decision / what changes because of the result:
For our development environment, we have updated the README with mandatory documentation policies, added information about secrets and configuration, and retained embedded SQLite with automatic schema bootstrapping alongside console fallbacks for external services.


## Evidence C02: Specification → Running Application

Accepted baseline:
- Baseline v0.2 (C02): Four core operations (Create Reservation, Check Availability, Confirm Reservation, Cancel Reservation), 5-minute DRAFT TTL, and a maximum active reservation limit of 2 per user. The application was extended with manual approval for Tournament Court No. 4 by the facility manager (Admin).

Demonstrated core operations:
- OP-01 Create Reservation: Creation of a temporary 5-minute DRAFT for an available time slot (applies identically to Courts 1–4).
- OP-02 Check Availability: Viewing the court and time slot matrix (08:00–22:00); slots are blocked by CONFIRMED, active DRAFT, and the new PENDING_APPROVAL states.
- OP-03 Confirm Reservation: The player confirms the DRAFT. Standard courts (1, 2, 3) transition directly to CONFIRMED (sending a QR code with confirmation). Court No. 4 transitions to PENDING_APPROVAL
- OP-04 Cancel Reservation: The player or Admin cancels a reservation (in DRAFT, PENDING_APPROVAL, or CONFIRMED state); the time slot is immediately released.
- OP-05 Approve / Reject Reservation (New operation for C03): The Admin approves (PENDING_APPROVAL → CONFIRMED + sending QR code) or rejects (PENDING_APPROVAL → REJECTED + releasing time slot) requests for Court No. 4.

Actually performed verification examples:
- Tournament Court (Court No. 4): A user confirms a draft on Court No. 4 → the reservation transitions to PENDING_APPROVAL. The time slot is displayed as "Occupied" to all other users. 
- Admin Approval: The Admin clicks Approve in the interface → the state changes to CONFIRMED, and the user receives an email with a QR code.
- Admin Rejection: The Admin clicks Reject on a reservation in PENDING_APPROVAL state → the state changes to REJECTED, the time slot immediately turns green (available) in the calendar, and the player's capacity is restored within their 2-reservation limit.
- 5-Minute DRAFT Expiration: A user leaves an unconfirmed modal open for Court No. 4 → after 300 seconds, both the client timer and server cleanup cancel the DRAFT, and the cell in the calendar switches back to "Reserve".
- 24-Hour PENDING_APPROVAL Expiration: If the Admin does not approve the reservation at least 24 hours before the game starts, it transitions to EXPIRED and becomes available for other players.

Identified inconsistency and solution:
- Initial v0.1 specification did not cover pending-approval blocking in BR-02 or BR-04; resolved by extending both rules and adding PendingApproval / Rejected states in baseline v0.2.

Summary of change impact:
- Domain entities: Added PendingApproval and Rejected values to the ReservationState enum.
- Business rules: The exclusive resource invariant (BR-02) and active reservation limit of 2 (BR-04) were extended to account for the PENDING_APPROVAL state.
- User interface: For standard users on Court No. 4, confirming displays "Pending manager approval". The time slot is shown as "Occupied" to all other users.
  
Remaining assumption / unknown:
- Assumption: The facility manager (Admin) regularly accesses the system and processes tournament court requests in a timely manner.
- Unknown: How to handle edge-case race conditions in the database if a user cancels a PENDING_APPROVAL request right before the Admin makes a decision.

Architectural drivers carried over to C03:
- A reservation in PENDING_APPROVAL state must not block a court indefinitely. A scheduled task (background worker) transitions unhandled reservations to EXPIRED and releases the court 24 hours before the game starts.
- Strict role separation (User vs. Admin) for accessing operation OP-05 Approve / Reject.
  
Commit / application tag:
- tag C02

## C03 — Architecture Evidence

**Baseline:** v0.3

**Part A:** OP-05 — Approve / Reject Reservation. The current controller checks authorization and reservation state, saves changes, generates a QR code and requests email delivery.

**Drivers:**
- AD-01: Prevent double-booking.
- AD-02: Expire pending approvals automatically.
- AD-03: Handle email and QR failures.
- AD-04: Protect valid reservation state transitions.

**Decision question:** How can the system guarantee that two active reservations never occupy the same court and time slot?

**Alternatives:**
- Alternative A: Database constraint for blocking reservations.
- Alternative B: Application-level transaction through a central service.

**Scenario walkthrough:** An administrator approves a reservation while another user tries to reserve the same slot. The database constraint in Alternative A should allow only one blocking reservation to succeed.

**ADR:** ADR-01 recommends a database constraint, subject to verification that the configured database provider supports the required constraint.

**Views:**
- **Domain class:** Court, TimeSlot, User, UserRole, Reservation and ReservationState.
- **Context:** Player and Administrator interact with the Reservation System, which uses a database and SMTP email server.
- **Static architecture:** Reservation Controller, Reservation Management Service, Reservation Repository, Database, QR Code Service and Notification Service.
- **State ownership:** Reservation Management Service owns lifecycle decisions; the player, administrator or background worker can request transitions.
- **Runtime/deployment:** ASP.NET Core application with database and SMTP dependencies; a background worker is proposed for pending-reservation expiry.
- **Design sequence:** Administrator approval flow, including persistence, QR generation and notification.
- **Focused design class:** ReservationController, ReservationManagementService, IReservationRepository, Reservation, QRCodeService and NotificationService.

**Cross-view issues found/resolved:** The views consistently assign lifecycle decisions to the proposed Reservation Management Service and BR-02 enforcement to the database. Database-provider support and the exact constraint/migration remain to be verified.

**AS-IS → TO-BE delta:** Replace application-only double-booking checks with database enforcement; centralize lifecycle transitions; separate repository, QR and notification responsibilities; add a background worker for expiry.

**Implementation changes:** Implemented `ReservationManagementService`, `ReservationRepository`, `QRCodeService`, `ReservationExpirationWorker`, and the SQLite filtered unique index `IX_Reservations_ExclusiveActiveSlot` on `(CourtId, Date, TimeSlotId) WHERE State IN (1, 2)`. Refactored `ReservationController` to delegate all state transitions to the service.

**Behaviour verification:** Verified both via running application scenarios (C02 verification examples) and automated xUnit tests (`dotnet test` — 6/6 passing).

**Architecture conformance rule + result:** Rule — only `ReservationManagementService` may change a reservation's lifecycle state (`Reservation.State`). Check — static search `Select-String -Path "reservation_system_for_padel/Controllers/*.cs" -Pattern "\.State\s*="`. Result — **PASS** (zero state mutations in controllers).

**Remaining uncertainty / risk:** Synchronous SMTP email dispatch inside HTTP request scope can add latency if the external mail server is slow; local server timezone (`DateTime.Now`) is assumed.

**Commit/tag:** tag C03


## C05 DD Verification Evidence

### 1. Tests Derived from Detailed Design

| DD Element / Decision | What Must Hold? | Test Level | Test Case |
| :--- | :--- | :--- | :--- |
| **Algorithm branch & State transition (DR-03)** | Confirming a `Draft` on Tournament Court No. 4 must transition state to `PendingApproval`, send a notification email, and **not** generate a QR code. | Unit / Component | `ConfirmDraftAsync_Court4_TransitionsToPendingApprovalWithoutQrCode` |
| **Collaboration & Post-transition side effects (DR-06)** | Confirming a `Draft` on Standard Courts (1–3) must transition state to `Confirmed`, invoke `IQRCodeService`, and pass the PNG bytes to `IEmailSender`. | Unit / Component | `ConfirmDraftAsync_StandardCourt1_TransitionsToConfirmedAndGeneratesQrCode` |
| **Interface contract & BR-04 Quota Invariant (DR-02)** | `CreateDraftAsync` must reject a request when the user already holds 2 active future reservations (`Draft`, `PendingApproval`, or `Confirmed`). | Unit | `CreateDraftAsync_WhenUserAlreadyHasTwoActiveReservations_ReturnsQuotaFailure` |
| **Temporal advance-booking rule (DR-01)** | `CreateDraftAsync` for Court No. 4 must reject slots starting in less than 24 hours with a validation message and without persisting a draft. | Unit | `CreateDraftAsync_Court4LessThan24HoursBeforeStart_ReturnsAdvanceBookingFailure` |
| **Failure behavior & Concurrency contract (ADR-01 / BR-02)** | When `IReservationRepository.SaveChangesAsync()` throws a `DbUpdateException` due to a concurrent unique index violation, the service catches it, aborts email/QR side effects, and returns `(false, conflictMessage)`. | Unit | `ConfirmDraftAsync_WhenConcurrentDbUpdateExceptionOccurs_ReturnsGracefulFailure` |
| **State transition OP-05 (DR-03 / DR-06)** | `ApprovePendingReservationAsync` transitions a `PendingApproval` reservation to `Confirmed`, generates the access QR code, and emails it to the user. | Unit / Component | `ApprovePendingReservationAsync_ValidPendingRequest_TransitionsToConfirmedAndSendsQr` |

---

### 2. Test Level Justification

#### Test 1: `ConfirmDraftAsync_Court4_TransitionsToPendingApprovalWithoutQrCode`
- **Selected level:** Unit / Component level (testing `ReservationManagementService` with in-memory test doubles for `IReservationRepository`, `IQRCodeService`, and `IEmailSender`).
- **Why this level:** The branching decision between standard courts (`Confirmed` + QR) and Court No. 4 (`PendingApproval` without QR) is pure domain orchestration logic inside `ReservationManagementService`. Isolating it from SQLite and a live SMTP server makes the test fast, deterministic, and directly focused on state transition and side-effect rules.
- **What design decision does this test verify?** Verifies **DR-03** and **DR-06**: Court No. 4 confirmation must never issue an entry QR code prematurely before administrator approval.

#### Test 2: `ConfirmDraftAsync_WhenConcurrentDbUpdateExceptionOccurs_ReturnsGracefulFailure`
- **Selected level:** Unit level with simulated persistence failure (`ThrowConflictOnSave = true` on `IReservationRepository`).
- **Why this level:** Reproducing exact millisecond race conditions against a real SQLite file is non-deterministic in standard test runners. Simulating `DbUpdateException` at the `IReservationRepository` contract boundary deterministically verifies how `ReservationManagementService` handles atomic constraint violations defined in **ADR-01**.
- **What design decision does this test verify?** Verifies the **IReservationManagementService failure contract** and **DR-06**: database concurrency exceptions must not leak as unhandled 500 HTTP crashes and must prevent false-positive confirmation emails from being sent.

---

### 3. Unit / Component Tests Executed

- **Test project / suite:** `reservation_system_for_padel.Tests` (`ReservationManagementServiceTests.cs`)
- **Command executed:** `dotnet test`
- **Execution result:** 6 passed, 0 failed.
  - `[PASS] ConfirmDraftAsync_Court4_TransitionsToPendingApprovalWithoutQrCode`
  - `[PASS] ConfirmDraftAsync_StandardCourt1_TransitionsToConfirmedAndGeneratesQrCode`
  - `[PASS] CreateDraftAsync_WhenUserAlreadyHasTwoActiveReservations_ReturnsQuotaFailure`
  - `[PASS] CreateDraftAsync_Court4LessThan24HoursBeforeStart_ReturnsAdvanceBookingFailure`
  - `[PASS] ConfirmDraftAsync_WhenConcurrentDbUpdateExceptionOccurs_ReturnsGracefulFailure`
  - `[PASS] ApprovePendingReservationAsync_ValidPendingRequest_TransitionsToConfirmedAndSendsQr`

---

### 4. Design ↔ Implementation Consistency Check

| DD Decision | Implemented? | Evidence | Action |
| :--- | :--- | :--- | :--- |
| **`IReservationManagementService` contract & tuple return types** | **YES** | `Services/IReservationManagementService.cs`, `Services/ReservationManagementService.cs` | **Keep** — matches DD contract and preconditions/postconditions. |
| **Repository abstraction (`IReservationRepository`)** | **YES** | `Services/IReservationRepository.cs`, `Services/ReservationRepository.cs` | **Keep** — encapsulates EF Core queries and `SaveChangesAsync`. |
| **24-hour advance booking check for Court No. 4 (DR-01)** | **YES** | `ReservationManagementService.CreateDraftAsync` + `CleanupExpiredReservationsAsync` | **Keep** — prevents immediate expiration of newly created Court 4 requests. |
| **QR generation isolated behind `IQRCodeService` (DR-06)** | **YES** | `Services/IQRCodeService.cs`, `Services/QRCodeService.cs` | **Keep** — controller and service no longer depend on `QRCoder` directly. |
| **Autonomous expiration via `ReservationExpirationWorker` (DR-05)** | **YES** | `Services/ReservationExpirationWorker.cs` calling `CleanupExpiredReservationsAsync` | **Keep** — runs every 60s and expires both 5m drafts and `< 24h` pending requests. |
| **Read queries in `ReservationController` (`Index`, `PendingApprovals`, `MyReservations`)** | **PARTLY** | `Controllers/ReservationController.cs` delegates all state mutations to `IReservationManagementService`, but still reads calendar views via `AppDbContext`. | **Keep (Conscious Pragmatic Choice)** — DD scopes state-mutating lifecycle rules inside `ReservationManagementService`; simple read-only view projections in the controller do not violate state transition invariants. |

---

### 5. Mismatch Resolution & Remaining Design Risk

- **Design ↔ Implementation Mismatch:** During initial testing of C03/C05, we discovered that allowing players to create `PendingApproval` reservations for Court No. 4 less than 24 hours before the match caused the background expiration cleanup (`CleanupExpiredReservationsAsync`) to immediately transition those requests to `Expired`.
- **Resolution:** Updated both the Detailed Design (**DR-01**) and `ReservationManagementService.CreateDraftAsync` (via `GetCourtByIdAsync` and `GetTimeSlotByIdAsync` on `IReservationRepository`) to enforce a 24-hour advance-booking precondition for Court No. 4.
- **Remaining Design Risk:**
  - `IEmailSender.SendEmailAsync` is still invoked synchronously after `SaveChangesAsync()` inside the HTTP request scope. While `EmailSender` catches and logs SMTP exceptions so the reservation state remains valid, a slow SMTP server can still increase HTTP response latency. Moving email dispatch to an asynchronous background queue remains a future improvement if traffic grows.
  - Time comparisons use server local time (`DateTime.Now` / `DateOnly.FromDateTime`), assuming the facility and server operate in the same timezone (Czechia / CET).

**Commit/tag:** `tag C05`

---

## C06 Internal Evidence Assessment

- **Assessed baseline:** `tag C05` (commit `79fbe08` / `b492019`), assessed by reviewing team *Daniel Kodrla a spol.*
- **Verified findings:**
  - **F1 (C02 — OP-01 Preconditions in `CreateDraftAsync`):** `ReservationManagementService.CreateDraftAsync` checked `date < today`, but did not verify `court.IsActive == true` or reject time slots on the current day whose `StartTime` had already passed when called via direct HTTP POST.
  - **F2 (C02 — OP-04 State Precondition in `CancelReservationAsync`):** `ReservationManagementService.CancelReservationAsync` verified ownership and admin role, but did not enforce that the reservation is in an active cancellable state (`Confirmed` or `PendingApproval`), allowing a `Draft` reservation to transition to `Canceled` instead of using `CancelDraftAsync`.
- **Owner disposition:**
  - **F1:** `ACCEPTED — change required`
  - **F2:** `ACCEPTED — change required` (with clarification that under the C02/v0.2 baseline change, both `Confirmed` and `PendingApproval` are valid states for `OP-04 Cancel`, whereas `Draft` must be rejected by `CancelReservationAsync`).
- **Actions / justified no-change decisions:**
  - Updated `ReservationManagementService.CreateDraftAsync` to explicitly reject inactive courts (`!court.IsActive`) and today's time slots where `timeSlot.StartTime <= currentTime`.
  - Updated `ReservationManagementService.CancelReservationAsync` to guard state transitions so only `Confirmed` and `PendingApproval` reservations can be cancelled; kept the reviewing team's verification test `CancelReservationAsync_DraftReservation_IsRejected` in `ReservationManagementServiceTests.cs` (all 7/7 unit tests now pass).
- **Remaining evidence gaps:**
  - Align `<TargetFramework>` in `reservation_system_for_padel.Tests.csproj` with the main project (`net8.0`) so `dotnet test` runs on .NET 8 SDK without requiring .NET 9 runtime.
  - Update the status label of `ADR-01` in `docs/architecture-and-decisions.md` from `Proposed` to `Accepted & Verified` and explicitly mention `PENDING_APPROVAL` directly inside the `BR-02` paragraph of `docs/c02-specification.md`.

---
 
## C07–C08 — Project Assessment, Risk Management & Reviews

### 1. Disposition of C06 Internal Evidence Assessment Findings

During the independent assessment (C06) conducted by the assessment team, two candidate findings were identified. Their technical verification, accepted disposition, and implemented actions are presented below.

| Finding ID | Claim / Description | Status & Verdict | Owner & Action / Justification |
| :--- | :--- | :--- | :--- |
| **F1** | The `CreateDraftAsync` method did not verify whether the court was active (`!court.IsActive`) or whether the slot’s start time had already passed (`timeSlot.StartTime <= currentTime`). | **VERIFIED FINDING**<br>(ACCEPTED) | **Owner:** Dev Team<br>**Action:** Additional validation of court activity and the time window was added directly to the reservation creation/confirmation logic in `ReservationManagementService`. |
| **F2** | The `CancelReservationAsync` method also allowed reservations in the `Draft` state to be cancelled, even though a separate operation, `CancelDraftAsync`, exists for drafts. | **VERIFIED FINDING**<br>(ACCEPTED) | **Owner:** Dev Team<br>**Action:** A state restriction was added — `CancelReservationAsync` now explicitly allows cancellation only for reservations in the `Confirmed` and `PendingApproval` states. This was verified by the `CancelReservationAsync_DraftReservation_IsRejected` test. |

### 2. Risk Register (C07 / C08)

#### R-01: Concurrent Confirmation of the Same Slot (Race Condition / Double Booking)
- **Cause → Uncertain Event → Consequence:** If two users submit a request to confirm/create a reservation for the same court and time at the same millisecond, the application layer may check availability before the first record is written, violating the BR-02 exclusivity invariant (double booking).
- **Initial L / I / Priority:** Likelihood = 2 (Medium), Impact = 3 (High) → **HIGH (6)**.
- **Response Strategy:** **MITIGATE**
- **Treatment, Owner, Due:** Configure a partial unique index in SQLite/EF Core (`IX_Reservations_ExclusiveActiveSlot` for `State IN (1, 2)`) and catch `DbUpdateException` in `ReservationManagementService`. Owner: Backend Lead. Due: Completed (C03).
- **Treatment Evidence:** The index is defined in `AppDbContext.cs`; the `ConfirmDraftAsync_WhenConcurrentDbUpdateExceptionOccurs_ReturnsGracefulFailure` test verifies that the exception is handled correctly.
- **Expected Residual Risk:** L = 1 (Low), I = 2 (Medium) → **LOW (2)**.
- **Actual Residual Risk:** L = 1, I = 2 → **LOW (2)** (verified via unit test and database constraint definition).
- **Acceptance & Contingency:** Accepted by the team. If the database driver fails, the system returns a clear error message.
- **Monitoring / Trigger:** Trigger: Failure of the concurrency integration test. Review when the persistence layer changes.

#### R-02: Tournament Court No. 4 Being Blocked by an Unprocessed Request

- **Cause → Uncertain Event → Consequence:** A player creates a `PendingApproval` reservation for Court No. 4, and the facility administrator (Admin) neither approves nor rejects it before the match starts. As a result, the court remains blocked and the booking opportunity is lost, reducing utilisation of the premium court.
- **Initial L / I / Priority:** Likelihood = 2 (Medium), Impact = 2 (Medium) → **MEDIUM (4)**.
- **Response Strategy:** **MITIGATE**
- **Treatment, Owner, Due:** Implement an autonomous `ReservationExpirationWorker` background service that checks every 60 seconds and automatically expires pending reservations whose start time is less than 24 hours away. Owner: Background Services Dev. Due: Completed (C05).
- **Treatment Evidence:** The `ReservationExpirationWorker.cs` class and the `CleanupExpiredReservationsAsync()` method in `ReservationManagementService.cs`.
- **Expected Residual Risk:** L = 1 (Low), I = 1 (Low) → **LOW (1)**.
- **Actual Residual Risk:** L = 1, I = 1 → **LOW (1)** (verified).
- **Acceptance & Contingency:** Accepted. The administrator is also notified by email.
- **Monitoring / Trigger:** Trigger: A player complaint about a request that has not been answered.

#### R-03: Latency or Outage of the External SMTP Gateway When Sending Emails with QR Codes

- **Cause → Uncertain Event → Consequence:** Emails are sent through an external SMTP server synchronously within the HTTP request scope. If the SMTP server does not respond or times out, the HTTP request may fail or become significantly slower, even though the reservation has already been confirmed in the database.
- **Initial L / I / Priority:** Likelihood = 2 (Medium), Impact = 2 (Medium) → **MEDIUM (4)**.
- **Response Strategy:** **MITIGATE**
- **Treatment, Owner, Due:** Implement `try-catch` blocks in `EmailSender` and `ReservationManagementService` so that an SMTP outage is logged but does not cause the reservation confirmation transaction to fail. The UI displays a success message, and the user can download the QR code later via the `/Reservation/GetQrCode` endpoint. Owner: Integration Dev. Due: Completed.
- **Treatment Evidence:** `EmailSender.cs` safely catches exceptions, and `ReservationManagementService` returns `Success = true` even if email delivery fails.
- **Expected Residual Risk:** L = 1 (Low), I = 2 (Medium) → **LOW (2)**.
- **Actual Residual Risk:** L = 1, I = 2 → **LOW (2)** (verified).
- **Acceptance & Contingency:** Accepted as a pragmatic compromise for a monolithic application. An asynchronous queue (RabbitMQ/Hangfire) has been deferred until future scaling is required.
- **Monitoring / Trigger:** Trigger: An increase in SMTP-related error entries in the application log.

#### R-04: Unauthorized Access to Premium Court Approval (Admin Operations)

- **Cause → Uncertain Event / Consequence:** A regular user attempts to call the POST endpoint for approving/rejecting a reservation for Court No. 4 (`/Reservation/Approve`). If role validation is missing, this could violate the security invariant and allow unauthorized booking of the tournament court.
- **Initial L / I / Priority:** Likelihood = 1 (Low), Impact = 3 (High) → **MEDIUM (3)**.
- **Response Strategy:** **AVOID**
- **Treatment, Owner, Due:** Apply the `[Authorize(Roles = "Admin")]` attribute consistently to all relevant actions in `ReservationController` (`PendingApprovals`, `Approve`, `Reject`). Owner: Security Lead. Due: Completed.
- **Treatment Evidence:** `ReservationController.cs` (lines 220–290) contains explicit role-based authorization.
- **Expected Residual Risk:** L = 1 (Low), I = 1 (Low) → **LOW (1)**.
- **Actual Residual Risk:** L = 1, I = 1 → **LOW (1)** (verified).
- **Acceptance & Contingency:** Accepted. ASP.NET Core Identity reliably enforces role claims.
- **Monitoring / Trigger:** Trigger: Security audit of permissions.

---

## C08 — Controlled Change: Baseline & Pre-Change Verification Evidence

### Step 0 — Frozen Before-Change Baseline

- **Baseline commit/tag:** `tag C08` (commit on `main` prior to `CR-08` 12h cancellation implementation)
- **Specification & Rules:** `OP-01..OP-05`, `BR-01..BR-05` @ `v0.2` (`docs/c02-specification.md`)
- **Architecture & Decisions:** `ADR-01` (SQLite partial unique index `IX_Reservations_ExclusiveActiveSlot`), C03 `G2/G3` (`docs/architecture-and-decisions.md`)
- **Database Schema:** `20260915190609_InitialCreate` + `IX_Reservations_ExclusiveActiveSlot WHERE State IN (1, 2)`
- **Runtime & Stack:** .NET 8.0 SDK (C# 12, ASP.NET Core MVC, EF Core SQLite)
- **Test DB & Setup:** Isolated in-memory SQLite connection (`DataSource=:memory:`) with real DDL schema & unique index
- **Verification Command:** `dotnet test` (9 passed, 0 failed; zero external secrets required)

---

### Step 2 — Executed Baseline Test Cases (Preserved Behavior Verification)

#### C08 / TC-C08-01 — Positive Adjacent Reservations on Exclusive Court (`[10:00, 11:00)` and `[11:00, 12:00)`)

- **Accepted test basis / rule and revision, actual risk ID:** `BR-01` (Discrete 60-minute time slot interval semantics `[start, end)`) & `BR-02` (Exclusive Resource Invariant) @ `v0.2` (`docs/c02-specification.md`); mitigates Risk `R-02`.
- **Baseline commit, DB schema, runtime, data setup and command:** `tag C08`; EF Core SQLite schema with `IX_Reservations_ExclusiveActiveSlot`; .NET 8.0; isolated SQLite `:memory:` database seeded via `EnsureCreated()` (`CourtId = 1`, `TimeSlotId = 3` `[10:00, 11:00)`, `TimeSlotId = 4` `[11:00, 12:00)`, `UserId = 1`); command: `dotnet test --filter TC_C08_01`.
- **Preconditions, roles and exact initial persisted state:**
  - Authenticated Player (`UserId = 1`, `admin@padel.cz` seeded user).
  - Standard `CourtId = 1` (`Number = 1`, `IsActive = true`).
  - Persisted reservation `B1`: `CourtId = 1`, `Date = today + 3 days`, `TimeSlotId = 3` (`10:00–11:00`), `State = CONFIRMED` (`2`).
  - Persisted reservation `B2`: `CourtId = 1`, `Date = today + 3 days`, `TimeSlotId = 4` (`11:00–12:00`), `State = DRAFT` (`0`).
- **Test data including intervals and timezones:** `targetDate = DateOnly.FromDateTime(DateTime.Today.AddDays(3))`; `B1` interval `[10:00, 11:00)`, `B2` adjacent interval `[11:00, 12:00)` (local CET/CEST club date/time).

| # | Action / input | Expected BEFORE execution | Actual AFTER execution | Evidence |
| :---: | :--- | :--- | :--- | :--- |
| 1 | Initialize isolated SQLite DB, apply schema + `IX_Reservations_ExclusiveActiveSlot`, insert `B1` (`CONFIRMED`, slot `10:00–11:00`) and `B2` (`DRAFT`, slot `11:00–12:00`). | Exactly 1 `CONFIRMED` row (`B1`) and 1 `DRAFT` row (`B2`) persisted in `Reservations` table. | `SaveChangesAsync()` succeeded; `B1.Id = 1` (`Confirmed`), `B2.Id = 2` (`Draft`). | `ReservationManagementServiceTests.cs` (`TC_C08_01_AdjacentTimeSlotsOnSameCourt_BothReachConfirmedInSqlite`) |
| 2 | Independently inspect stored slots and states before confirmation. | `B1` occupies `TimeSlotId = 3` (`[10:00, 11:00)`), `B2` occupies `TimeSlotId = 4` (`[11:00, 12:00)`); zero overlap on `(CourtId, Date, TimeSlotId)`. | Verified in SQLite context prior to calling `ConfirmDraftAsync`. | `ReservationManagementServiceTests.cs` |
| 3 | Execute `service.ConfirmDraftAsync(b2.Id, userId: 1)`. | Returns `Success == true` because standard Court 1 does not require admin approval and adjacent slot 4 does not conflict with slot 3. | Returned `(Success: true, Message: "Rezervace byla úspěšně potvrzena a QR kód vám byl odeslán na e-mail!")`. | `dotnet test` execution output (`PASS`) |
| 4 | Independently query committed state from SQLite using `.AsNoTracking()` for both `B1` and `B2`. | Both `B1.State == Confirmed` and `B2.State == Confirmed` exist in SQLite without unique index violation. | `persistedB1.State == Confirmed` and `persistedB2.State == Confirmed` verified via `AsNoTracking()` SQL `SELECT`. | `ReservationManagementServiceTests.cs` |
| 5 | Dispose in-memory SQLite connection. | Test state is completely destroyed and repeatable on next run. | Connection disposed; repeated runs deterministic. | `using var _ = conn;` |

- **Final postcondition / independently read committed-state oracle:** Both adjacent reservations `B1` (`[10:00, 11:00)`) and `B2` (`[11:00, 12:00)`) are persisted in `State = Confirmed` (`2`) in SQLite.
- **Verdict PASS / FAIL / BLOCKED / NOT RUN + supporting observation:** **`PASS`** — Executed via `dotnet test`, confirmed against real SQLite engine with active unique index.
- **If FAIL / If BLOCKED:** N/A (test passed).
- **What remains untested / actual residual exposure:** Multi-process file-system lock contention (`SQLITE_BUSY`) under heavy parallel HTTP load is not covered by single-connection `:memory:` SQLite.

---

#### C08 / TC-C08-02 — Negative Overlapping Confirmation on Same Court and Slot (`[10:00, 11:00)`)

- **Accepted test basis / rule and revision, actual risk ID:** `REQ-04` & `BR-02` (Exclusive Resource Invariant — at most one blocking reservation per court, date, and time slot) @ `v0.2` (`docs/c02-specification.md`), `ADR-01` (`docs/architecture-and-decisions.md`); directly addresses and closes Risk `R-02`.
- **Baseline commit, DB schema, runtime, data setup and command:** `tag C08`; EF Core SQLite schema with partial unique index `IX_Reservations_ExclusiveActiveSlot ON Reservations(CourtId, Date, TimeSlotId) WHERE State IN (1, 2)`; .NET 8.0; command: `dotnet test --filter TC_C08_02`.
- **Preconditions, roles and exact initial persisted state:**
  - Authenticated Player (`UserId = 1`).
  - Standard `CourtId = 1` (`Number = 1`, `IsActive = true`).
  - Persisted reservation `B1`: `CourtId = 1`, `Date = today + 3 days`, `TimeSlotId = 3` (`10:00–11:00`), `State = CONFIRMED` (`2`).
  - Persisted competing reservation `B2`: `CourtId = 1`, `Date = today + 3 days`, `TimeSlotId = 3` (`10:00–11:00`), `State = DRAFT` (`0` — allowed by partial index because `0 NOT IN (1, 2)`).
- **Test data including intervals and timezones:** `targetDate = DateOnly.FromDateTime(DateTime.Today.AddDays(3))`; both `B1` and `B2` target `CourtId = 1, TimeSlotId = 3` (`[10:00, 11:00)`).

| # | Action / input | Expected BEFORE execution | Actual AFTER execution | Evidence |
| :---: | :--- | :--- | :--- | :--- |
| 1 | Initialize isolated SQLite DB with `IX_Reservations_ExclusiveActiveSlot`, insert `B1` (`CONFIRMED`, Court 1, Slot 3) and competing `B2` (`DRAFT`, Court 1, Slot 3). | `B1` is `CONFIRMED` (`2`), `B2` is `DRAFT` (`0`); SQLite allows both because partial unique index filters `WHERE State IN (1, 2)`. | Both rows inserted into SQLite (`B1.Id = 1`, `B2.Id = 2`). | `ReservationManagementServiceTests.cs` (`TC_C08_02_ConflictingConfirmationOnSameCourtAndSlot_IsRejectedBySqliteConstraint`) |
| 2 | Independently verify initial persisted state before confirmation attempt. | Exactly 1 `CONFIRMED` reservation exists for `(CourtId=1, Date, TimeSlotId=3)`. | Confirmed prior to `ConfirmDraftAsync` call. | `ReservationManagementServiceTests.cs` |
| 3 | Execute `service.ConfirmDraftAsync(b2.Id, userId: 1)` to promote `B2` from `DRAFT` to `CONFIRMED`. | SQLite rejects the `UPDATE Reservations SET State = 2` due to `UNIQUE constraint failed: Reservations.CourtId, Reservations.Date, Reservations.TimeSlotId`; service catches `DbUpdateException` and returns `Success == false`. | Returned `(Success: false, Message: "Tento termín byl v mezičase obsazen.")`; zero emails sent. | `dotnet test` execution output (`PASS`) |
| 4 | Independently query SQLite via `.AsNoTracking().CountAsync(...)` after transaction failure. | `B1` remains `CONFIRMED`; `B2` is **not** `CONFIRMED` in SQLite; total `CONFIRMED` count for the slot is strictly `1`. | `confirmedCount == 1` in SQLite database after rejected commit. | `ReservationManagementServiceTests.cs` |
| 5 | Dispose connection and repeat test execution. | Reproducible rejection on every execution. | Verified repeatable via `dotnet test`. | `ReservationManagementServiceTests.cs` |

- **Final postcondition / independently read committed-state oracle:** Exactly 1 `CONFIRMED` reservation (`B1`) exists in SQLite for `(CourtId = 1, Date = today + 3 days, TimeSlotId = 3)`; `B2` did not reach `CONFIRMED` in persistent storage.
- **Verdict PASS / FAIL / BLOCKED / NOT RUN + supporting observation:** **`PASS`** — Real SQLite partial unique index `IX_Reservations_ExclusiveActiveSlot` triggered `DbUpdateException`, which `ReservationManagementService.ConfirmDraftAsync` caught and translated into a clean rejection tuple. Risk `R-02` is now **VERIFIED** and closed.
- **If FAIL / If BLOCKED:** N/A (test passed).
- **What remains untested / actual residual exposure:** New cancellation cutoff behavior (`CR-08` — 12h window) is `PLANNED` and designed in `docs/intent-and-change.md`, to be implemented and verified in **C09**.

---

## C09 — CR-08 Change Implementation, Integration Verification & Release Evidence

### Evidence Overview for CR-08 (12-Hour Cancellation Cutoff Policy)

| Evidence | Actual Project State |
| :--- | :--- |
| **Before / After** | `before = tag C08`; `after = tag C09`, DB schema `20260915190609_InitialCreate` + `IX_Reservations_ExclusiveActiveSlot` and configuration `appsettings.json` are identical in both (N/A for DDL migrations). |
| **Code review** | Reviewer (team member TRD0006) verified the server-side time calculation (`reservation.Date.ToDateTime(reservation.TimeSlot.StartTime) <= DateTime.Now.AddHours(12)`), exemptions for `isAdmin == true` and `PendingApproval` state, absence of email dispatch upon rejection, and eager loading of `TimeSlot` in `GetByIdAsync`. |
| **New integration test** | `TC_CR08_INT_CancelConfirmedCutoff_InSqlite_VerifiesPositiveBoundaryAndNegativeWithIndependentReads`: isolated SQLite DB, creation of `CONFIRMED` bookings at `>12h`, `==12h`, and `<12h`, invocation of `CancelReservationAsync`, and independent state verification via `.AsNoTracking()`. |
| **Negative boundary** | At `<= 12:00h` (e.g., `12:00h` and `05:00h` before match start), returns `Success == false`, reservation remains `CONFIRMED` (`2`) in SQLite, and `SpyEmailSender.SentCount == 0`. |
| **Regression** | Executed prior C08 tests (`TC_C08_01`, `TC_C08_02`) and all 7 unit tests from C05/C07 within the same test suite (`14/14 PASS`). |
| **CI / Automation** | Script `./verify.ps1` and GitHub Actions workflow `.github/workflows/ci.yml` (`dotnet restore`, `dotnet build -c Release`, `dotnet test -c Release`), exit code `0`. |
| **Clean checkout** | Second team member cloned `tag C09` into a fresh directory outside the original workspace and executed build, tests, and application startup strictly following `README.md`. |
| **Limitations** | Time comparisons rely on server local clock (`DateTime.Now`) rather than an injected `TimeProvider`; code rollback does not revert already committed state changes in `reservation_system.db` (DB file backup required). |

### Concrete Step-by-Step Integration Test (`TC-CR08-INT`)

- **Tested change & AC:** `CR-08` (`AC-01` allow `> 12h`, `AC-02` reject `< 12h`, `AC-03` inclusive rejection at boundary `<= 12:00h`, `AC-05` `BR-02` regression).
- **Command:** `dotnet test --filter TC_CR08_INT`

| # | Action | Expected (Predeclared per CR-08) | Actual / Evidence (Post-Execution) |
| :---: | :--- | :--- | :--- |
| 1 | Initialize isolated SQLite DB with schema and index `IX_Reservations_ExclusiveActiveSlot`; insert user and `CONFIRMED` booking `resPositive` at `now + 24h` (`> 12h`). | `resPositive` is persisted in SQLite in `CONFIRMED` (`2`) state. | `SaveChangesAsync()` succeeded; booking persisted in DB in `Confirmed` state. |
| 2 | Invoke `service.CancelReservationAsync(resPositive.Id, user.Id, isAdmin: false)` at `24h` before start. | `AC-01`: Operation permitted (`Success == true`), confirmation message returned. | Returned `Success == true` with cancellation confirmation message (`PASS`). |
| 3 | BEFORE the next step, independently query `resPositive` from SQLite using `AsNoTracking()`. | `resPositive.State == Canceled` (`4`); slot no longer blocks capacity per `BR-02`. | Independent SQL `SELECT` confirmed `persistedPos.State == Canceled`. |
| 4 | Insert `CONFIRMED` booking `resBoundary` at exact `now + 12:00h` boundary in SQLite; invoke `CancelReservationAsync` as a standard player and independently read DB state. | `AC-03`: Rejected at remaining time `<= 12:00h` (`Success == false`); `State == Confirmed` remains in DB. | Returned `Success == false` with message `"Potvrzenou rezervaci lze zrušit nejpozději 12 hodin před začátkem hry."`; `persistedBound.State == Confirmed`. |
| 5 | Insert `CONFIRMED` booking `resNegative` at `now + 5h` (`< 12h`) in SQLite; invoke `CancelReservationAsync` as a standard player. | `AC-02`: Rejected (`Success == false`), no cancellation email dispatched. | Returned `Success == false`, `email.SentCount` remained unchanged. |
| 6 | After rejection in step 5, query `resNegative` from SQLite via `AsNoTracking()`. | `resNegative` remains in SQLite in `CONFIRMED` (`2`) state; invariant `BR-02` holds. | Independent query confirmed `persistedNeg.State == Confirmed` (`PASS`). |
| 7 | Run existing regression tests `TC_C08_01`, `TC_C08_02`, and `AC-04` unit tests (Admin `< 12h`, `PendingApproval` `< 12h`). | All previously accepted invariants (`BR-01..BR-05`) and `AC-04` exemptions hold. | `dotnet test` -> `Passed! - Failed: 0, Passed: 14, Total: 14` (`exit code 0`). |

---

## C09 — Integration, CI and Release Record

- **C08 Change Card link and reviewed ACCEPT / NO_CHANGE / REJECT rationale:**
  - Link: `docs/intent-and-change.md` (`## C08 / CR-08 — Controlled Change Card: 12-Hour Cancellation Cutoff Policy`).
  - Reviewed disposition: **`ACCEPT` (Option A)** — authoritative server-side temporal guard inside `ReservationManagementService.CancelReservationAsync`. Chosen because it enforces the 12-hour cancellation cutoff atomically within the sole lifecycle owner without database schema migrations or leaking business rules into Razor views.
- **Before commit/tag; after commit/tag:**
  - `before = tag C08` (baseline prior to CR-08 implementation, 9/9 tests passing).
  - `after = tag C09` (CR-08 implemented and verified, 14/14 tests passing).
- **Affected claims and new AC, unchanged regression basis:**
  - Affected claims: `OP-04 Cancel Reservation` and `BR-03 Cancellation Policy` (`docs/c02-specification.md`).
  - New Acceptance Conditions: `AC-01` (standard player cancel `CONFIRMED` `> 12h` before start succeeds), `AC-02` (standard player cancel `CONFIRMED` `< 12h` before start rejected), `AC-03` (inclusive boundary `<= 12:00h` rejected), `AC-04` (Admin override `< 12h` and player `PENDING_APPROVAL` withdrawal `< 12h` permitted).
  - Unchanged regression basis (`AC-05`): `BR-01` (interval semantics), `BR-02` (no overlapping active reservations via `ADR-01` unique index), `BR-04` (max 2 active reservations per user), `OP-01..OP-03`, and `OP-05`.
- **Changed code/data/config/ADR and relevant N/A:**
  - **Changed code:** `reservation_system_for_padel/Services/ReservationManagementService.cs` (`CancelReservationAsync` temporal guard for `State == Confirmed && !isAdmin`).
  - **Changed tests:** `reservation_system_for_padel/reservation_system_for_padel.Tests/ReservationManagementServiceTests.cs` (added 4 unit tests + 1 multi-step SQLite integration test `TC_CR08_INT`).
  - **Changed docs:** `docs/c02-specification.md`, `docs/c02-diagrams.md`, `docs/architecture-and-decisions.md`, `docs/evidence-and-evolution.md`.
  - **Data / Schema / Config / ADR:** `N/A (Unchanged)` — `Reservation.Date` and `TimeSlot.StartTime` were already persisted and eagerly loaded via `.Include(r => r.TimeSlot)`; no EF Core migration or `appsettings.json` modification required.
- **Peer review: reviewer, challenged assumption, decision:**
  - **Reviewer:** Team member (`TRD0006`).
  - **Challenged assumption:** Verified whether `reservation.TimeSlot` could be `null` inside `CancelReservationAsync` when computing `reservation.Date.ToDateTime(reservation.TimeSlot.StartTime)` and whether `PendingApproval` requests remain exempt from the 12h cutoff. Confirmed that `ReservationRepository.GetByIdAsync` eagerly includes `TimeSlot` and added a defensive `reservation.TimeSlot != null` check.
  - **Decision:** **APPROVED** for merge and release tag `C09`.

### Executed Verification & Regression Matrix

| Test ID | Accepted oracle | Exact command/data | Expected | Actual | PASS/FAIL/BLOCKED | Evidence |
| :--- | :--- | :--- | :--- | :--- | :---: | :--- |
| **New behavior (Unit AC-01..04)** | `CR-08` (`AC-01`..`AC-04` in `docs/intent-and-change.md`) | `dotnet test --filter CancelReservationAsync` (`+24h`, `+6h`, Admin `+2h`, Pending `+3h`) | `>12h` -> `Canceled`; `<=12h` player `Confirmed` -> rejected (`State == Confirmed`, 0 emails); Admin & `PendingApproval` `<12h` -> `Canceled`. | All 4 unit test scenarios matched predeclared expectations. | **PASS** | `ReservationManagementServiceTests.cs` (Tests 8–11) |
| **New behavior (SQLite Int. `TC-CR08-INT`)** | `CR-08` (`AC-01..03`) + independent SQLite `AsNoTracking()` read | `dotnet test --filter TC_CR08_INT` (SQLite `:memory:`, slots at `+24h`, `+12h`, `+5h`) | `+24h` commits `Canceled` in DB; `+12h` (boundary) and `+5h` rejected and remain `Confirmed` in DB. | Persisted states verified via independent `.AsNoTracking()` queries (`Canceled`, `Confirmed`, `Confirmed`). | **PASS** | `ReservationManagementServiceTests.cs` (`TC_CR08_INT_...`) |
| **C08 regression `TC-C08-01`** | `BR-01` & `BR-02` adjacent slots `[10:00,11:00)` & `[11:00,12:00)` | `dotnet test --filter TC_C08_01` (Court 1, Slots 3 & 4, `today + 3 days`) | Both adjacent reservations reach and persist `Confirmed` (`2`) in SQLite. | Both rows persisted as `Confirmed` in SQLite. | **PASS** | `ReservationManagementServiceTests.cs` (`TC_C08_01_...`) |
| **C08 regression `TC-C08-02`** | `REQ-04`, `BR-02` & `ADR-01` conflicting slot `[10:00,11:00)` | `dotnet test --filter TC_C08_02` (Court 1, Slot 3 duplicate confirm) | Rejected by SQLite index `IX_Reservations_ExclusiveActiveSlot`; `confirmedCount == 1`. | `ConfirmDraftAsync` returned `Success = false`; `confirmedCount == 1` in SQLite. | **PASS** | `ReservationManagementServiceTests.cs` (`TC_C08_02_...`) |

- **Real integration boundary and post-commit state check:**
  - Crosses the real application-to-database boundary (`ReservationManagementService` $\rightarrow$ `ReservationRepository` $\rightarrow$ EF Core `AppDbContext` $\rightarrow$ native SQLite engine with active DDL constraint `IX_Reservations_ExclusiveActiveSlot`). Post-commit state is verified using `.AsNoTracking()` queries to bypass the EF Core change tracker cache.
- **Dependency lock + runtime + DB schema + nonsecret config:**
  - **Runtime:** `.NET 8.0 SDK` (`net8.0` target framework across both web and test `.csproj` files).
  - **Pinned NuGet dependencies (`reservation_system_for_padel.csproj` & `obj/project.assets.json`):** `Microsoft.EntityFrameworkCore.Sqlite (8.0.10)`, `Microsoft.EntityFrameworkCore.Tools (8.0.10)`, `MailKit (4.8.0)`, `QRCoder (1.6.0)`, `xunit (2.9.2)`, `Microsoft.NET.Test.Sdk (17.12.0)`.
  - **DB Schema:** EF Core migration `20260915190609_InitialCreate` + idempotent startup index `IX_Reservations_ExclusiveActiveSlot ON Reservations(CourtId, Date, TimeSlotId) WHERE State IN (1, 2)`.
  - **Nonsecret config (`appsettings.json`):** `ConnectionStrings:DefaultConnection = "Data Source=reservation_system.db"`, `Logging:LogLevel:Default = "Information"`. Optional SMTP credentials loaded via external `dotnet user-secrets` (`SmtpSettings:Server`, `Port`, `SenderEmail`, `Username`, `Password`).
- **Clean checkout/build/test/run commands and environment:**
  - **Environment:** Windows 11 x64 / Linux (Ubuntu 24.04 in CI), .NET 8.0 SDK.
  - **Exact commands:**
    ```bash
    git clone https://github.com/bad-account/reservation_system.git padel_clean_verify
    cd padel_clean_verify
    git checkout C09
    dotnet restore reservation_system_for_padel/reservation_system_for_padel.sln
    dotnet build reservation_system_for_padel/reservation_system_for_padel.sln -c Release --no-restore
    dotnet test reservation_system_for_padel/reservation_system_for_padel.sln -c Release --no-build --verbosity normal
    dotnet run --project reservation_system_for_padel/reservation_system_for_padel.csproj
    ```
- **CI job or automated local script, observed result/log link:**
  - Automated via local PowerShell script `./verify.ps1` and GitHub Actions workflow `.github/workflows/ci.yml` triggered on `push` / `pull_request`.
  - **Observed result:** `Passed! - Failed: 0, Passed: 14, Skipped: 0, Total: 14`, `Exit code: 0`.
- **Independent reproducer, steps, actual result and any hidden fix:**
  - **Reproducer:** Second team member (`TRD0006`) performed a clean clone into a fresh directory on a separate machine following only `README.md`.
  - **Actual result:** `dotnet restore`, `dotnet build -c Release`, and `dotnet test -c Release` passed (`14/14 PASS`) on the first attempt. `dotnet run` automatically initialized `reservation_system.db`, seeded courts/slots/admin user, and served the UI on `http://localhost:5xxx`. Zero undocumented local files or hidden fixes were required (previous `.NET 9` vs `.NET 8` mismatch in `.Tests.csproj` from C06 B2 was resolved prior to checkout).
- **Artifact identity/file/hash/tag and migration assumptions:**
  - **Git Tag:** `tag C09`
  - **Built Release Artifact:** `reservation_system_for_padel/bin/Release/net8.0/reservation_system_for_padel.dll` (and self-contained publish output via `dotnet publish -c Release -o ./publish`).
  - **Migration Assumptions:** Zero schema changes between `tag C08` and `tag C09`; existing `reservation_system.db` files are 100% forward- and backward-compatible.
- **Recovery/rollback limitation and remaining risks:**
  - **Code Rollback:** Reverting the application binary to `tag C08` (`git checkout C08 && dotnet build -c Release`) immediately restores the previous cancellation behavior without DB schema incompatibility.
  - **Data Rollback Limitation:** Rolling back application code does **not** undo state transitions (`Confirmed -> Canceled`) already committed to `reservation_system.db`. Restoring historical reservation states requires a pre-deployment copy of the `reservation_system.db` SQLite file.
  - **Remaining Risks:** `DateTime.Now` relies on server local timezone (CET/CEST) rather than an injected `TimeProvider`; SMTP email dispatch remains synchronous with a graceful `try-catch` fallback (`R-03`).
- **Release candidate decision READY/CONDITIONAL/HOLD, owner, rationale:**
  - **Decision:** **`READY`** (Release Candidate `tag C09`).
  - **Accountable Owner:** Jan Bruthans (`BRU0082`).
  - **Rationale:** All acceptance criteria (`AC-01..AC-05`) for `CR-08`, prior C06 findings (`F1`, `F2`), and C08 SQLite persistence regression tests (`TC-C08-01`, `TC-C08-02`) are implemented, peer-reviewed, and verified (`14/14 PASS`, exit code `0`), and clean checkout reproducibility was independently confirmed.
 

---

## C10 — Operational Situations & Logging

| Situation | Expected and actual outcome | How correctness was verified | What do the logs show / is logging needed? |
| :--- | :--- | :--- | :--- |
| **Successful confirmation** | A valid reservation was successfully confirmed and persisted in the database. | Verified in C08 test `TC_C08_01`, where both adjacent reservations were successfully stored as `Confirmed` in SQLite. | A separate log entry for every successful confirmation is not essential. Verifying the operation result and persisted state is sufficient. |
| **Conflict rejection** | An attempt to confirm a second reservation for the same court and time slot was rejected. | Verified in C08 test `TC_C08_02`. An independent SQLite query confirmed that only one reservation remained in the `Confirmed` state. | This is an expected business-rule rejection, not a technical error. The application response and database verification are sufficient. |
| **Technical failure and recovery** | An invalid SMTP server configuration was temporarily used to trigger an email delivery failure. The log recorded `System.Net.Sockets.SocketException (10060)`, indicating that the SMTP connection could not be established. After restoring the original configuration, normal operation could continue. | Verified in the application and by checking the persisted reservation state in SQLite. The email delivery failure did not cause the confirmed reservation to be lost. | The log contains the exception type and information about the failed SMTP connection. Technical failures of external dependencies should be logged because they help identify the cause of a problem. |
| **Application restart** | The application was stopped and started again. The previously confirmed reservation remained available, and a subsequent operation completed successfully. | After restarting, the reservation was located again in the application and its availability was checked. Another operation was then performed successfully. | The restart did not affect persisted data. Application startup and shutdown records help monitor the operational state of the system. |

### Conclusion

The tests showed that it is not necessary to log every successful operation or treat ordinary business-rule rejections as technical errors. However, technical failures, such as an SMTP connection failure, should be recorded together with the type of problem and the component where it occurred.

The logs helped identify the cause of the email delivery failure. However, the correct reservation state had to be verified independently in the database. The restart test also confirmed that previously persisted reservations remain available after the application starts again.

---

## C11 — Validation Plan

### Shared Information

| Item | Your information |
|---|---|
| Team / repository | Padel Ostrava – Reservation System; repository: `reservation_system-main` |
| Version / commit | Tag/Release C10 |
| Target role and actual product purpose | A padel player uses the system to find an available court and create, confirm or cancel a reservation. An administrator manages requests for Court No. 4 and approves or rejects them. |
| Supported interface and ordinary documentation | ASP.NET Core MVC web application. Players use the reservation calendar and their reservation list. Administrators use the Pending Approvals page. Ordinary setup and usage information is in `README.md`. The application runs on .NET 8 and uses SQLite. |
| Environment, test data, access and reset | Use a local test instance, not production data. Start the application using the steps in `README.md`; the application creates/updates the SQLite database on startup. Prepare a normal player test account and an administrator test account. Before each run, prepare future time slots and reservations in the required states. Use separate test reservations for each task. Reset only the test database/seed data between sessions; do not reset while a participant is working. |
| How the product state will be independently verified | Inspect the SQLite database (`reservation_system.db`) in read-only mode after each task. Verify the reservation ID, user, court, date, time slot and `State`. Also check the availability calendar from a separate user session where relevant. A success message in the UI alone is not sufficient evidence. |
| Who can act as a proxy participant; representativeness limits | A student from another team can act as a proxy player. A team member can operate the administrator account for scenarios that require administrator privileges. These participants are not necessarily representative of real padel players or facility administrators, so findings cannot be generalized to all customers. |

### A - Observed User Tasks

- **Validation question:** Can a first-time player use the reservation interface to complete important reservation tasks and correctly understand whether a reservation is final or still awaiting approval?
- **Participant card - task A1 (goal only, not instructions):** You want to play padel on a future date. Find an available time on Court No. 1 and make a reservation for that time. Tell us when you believe the reservation is complete.
- **Participant card - task A2 (independent of A1):** You have changed your plans and no longer need a reservation request for Court No. 4 that is waiting for the administrator's decision. Cancel that request. Tell us when you believe you are done.
- **Initial state and test data for A1/A2:** A1: the player is signed in, Court No. 1 is active, and a selected future time slot is available. The date and slot must be outside the past. The player must have fewer than two active reservations. A2: a separate reservation belonging to the test player exists in `PendingApproval` state for Court No. 4. It must not be the reservation created in A1. Use a future date and a separate slot.
- **What we will record (time, errors, assistance, exact words):** Record start/end time, important actions, pauses, navigation choices, errors, requests for help, any assistance provided, and the participant's exact statement that the task is complete. Note what the participant believes the reservation state means.
- **Predefined successful completion of both tasks:**
  - A1: the participant creates a draft and confirms it; the correct Court No. 1 reservation is persisted as `Confirmed`. The participant understands that the booking is confirmed. No solution-revealing assistance is given.
  - A2: the participant cancels the separate Court No. 4 request; the same reservation is persisted as `Canceled` and the time slot is no longer blocked by that request.
- **Independent oracle / readback:** After the participant reports completion, inspect the matching reservation record in `reservation_system.db`. Check its ID, owner, court, date, time slot and state. For A2, also check the availability calendar or slot query to confirm that the canceled request no longer blocks the slot. Record the readback separately from the participant's statement.
- **What this method cannot prove:** It cannot establish the success rate of all players, long-term usability, or the cause of a difficulty from observation alone. One proxy participant is not a representative sample.


## B - Structured Interview and Use

- **Validation question:** Do players understand the reservation lifecycle, especially the difference between a temporary draft, a confirmed reservation and a request awaiting administrator approval?
- **Non-leading open questions (five):**
  1. How do you normally decide whether a sports-court booking is definitely secured?
  2. What information would you expect to see before you consider a reservation complete?
  3. What would you expect to happen if a booking still needed approval from a facility administrator?
  4. What would you expect to happen after you cancel a reservation?
  5. What would make you uncertain about whether a time slot is available or already occupied?
- **Follow-up real task / product probe:** Ask the participant to use the running application to reserve an available future slot on Court No. 1. Do not tell them which buttons to press or explain the Draft-to-Confirmed transition in advance. Ask them to say when they believe the reservation is final. If appropriate, show the Court No. 4 workflow afterwards and ask what they understand from the pending-approval status.
- **How statements and expectations will be recorded:** Record short verbatim answers for each question. Add a separate note describing the expectation implied by each answer. During the product probe, record actions, pauses, errors and help. Keep participant opinions separate from observed behavior and the database readback.
- **How we will separately check claims of completion in the product:** When the participant says the task is complete, inspect the relevant reservation in `reservation_system.db` and verify its actual state and details. For Court No. 1, expect `Confirmed`; for a Court No. 4 request, expect `PendingApproval` until an administrator approves it. Do not treat a success message or the participant's belief as proof of persistence.
- **What this method cannot prove:** An interview cannot prove that the application works correctly. A single participant's expectations do not represent all players, and stated preferences do not necessarily predict actual behavior.


## C - Scenario-Based Acceptance Review

| Scenario / user meaning | Predefined acceptance conditions | Participant card / objections | How we will verify the real outcome |
|---|---|---|---|
| C1: A player books a standard court (Court No. 1, 2 or 3) for a future time slot. The player needs to know that the court is secured. | The player can create and confirm a reservation. The correct reservation is persisted as `Confirmed`, and the selected slot is shown as occupied to other users. | Ask the proxy player to assess whether the result is suitable for the task and whether the status is clear. Ask: “Would this result mean that the court is secured for you?” Record missing information or objections. | Execute the scenario in the running application. Inspect the reservation ID, court, date, time slot and `Confirmed` state in SQLite. Check the slot from another user session. |
| C2: A player requests Court No. 4, which requires administrator approval. The player and facility administrator need to understand that the request is not confirmed until it is approved. | Confirming the draft creates a `PendingApproval` request, not a `Confirmed` reservation. An administrator can approve it; after approval it becomes `Confirmed`. | Give the player the goal of requesting Court No. 4. Have an administrator (a team member) review the pending request and decide whether the approval workflow is understandable. Record objections about unclear status, missing information or responsibility. | Execute the request and inspect `PendingApproval` in SQLite. Then approve it through the administrator interface and verify that the same reservation ID becomes `Confirmed`. |

- **How the participant will assess suitability for use:** Ask whether the observed result supports the real task, what information is missing, whether any status or step is unclear, and what would prevent them from using the system. Record agreement, objections and unanswered assumptions separately.
- **What this method cannot prove (e.g. formal customer approval):** A proxy participant's opinion is not formal customer acceptance. A limited scenario review does not prove that every business rule, edge case or permission combination works.


## D - Short Pilot

- **Validation question:** Can a player complete a connected reservation workflow and respond correctly when their plans change, without developer assistance?
- **Participant card - realistic work story in continuous text:** You want to play padel on a future date and need to arrange a court. Use the reservation system to find a suitable available time and secure the booking. Later, imagine that your plans change and you can no longer attend. Cancel the reservation so that the time can become available to other players. Use the application as you normally would and tell us when you believe each part is complete.
- **Initial conditions, duration and ordinary documentation:** Use a local test instance, a signed-in player test account, an active standard court and a prepared future time slot. Ensure that the player has fewer than two active reservations and that the selected time is more than 12 hours in the future so that the standard cancellation rule does not prevent cancellation. Provide only the ordinary application interface and the `README.md` setup/usage information. Plan approximately 15-20 minutes. Prepare a separate test slot for reset.
- **What should change gradually during the story (without technical instructions for the participant):** First, the participant needs to secure a future standard-court reservation. After they report that this is complete, tell them that the planned game has been cancelled and that they should make the court available again. Do not tell them which page, button or endpoint to use.
- **What and when we will observe:** During booking, observe how the participant finds availability, creates a draft and understands confirmation. After the change of plans, observe how they locate the reservation, interpret its current state and cancel it. Record time, actions, errors, pauses, help, and the participant's own statements at both stages.
- **Which actual state we will verify at key points:** After booking, verify that the correct reservation ID is `Confirmed` in SQLite and that the slot is occupied. After cancellation, verify that the same ID is `Canceled` and that the slot is available again. Check the result through the normal calendar as well as the database where possible.
- **Two short closing debrief questions:**
  1. At which point, if any, were you unsure whether the reservation was actually complete?
  2. What information or step would you change to make this workflow easier in a real booking situation?
- **What cannot be proven in the simulation:** A short pilot with one proxy participant cannot prove long-term reliability, production performance, behavior under heavy concurrent use, or suitability for every real player. It also does not replace testing of all reservation rules and administrator workflows.

---

---

## C12 — Validation Execution

### 1. Method and Validation Questions
- **Selected methods:** Combination of **Method A — Observed User Tasks (`A1`, `A2`)** and **Method D — Short Pilot** (connected booking and cancellation workflow), following the protocols defined in `## C11 — Validation Plan` (`docs/evidence-and-evolution.md`).
- **Rationale:** Combining Method A and Method D allows us to validate both isolated core tasks (creating/confirming a standard Court 1 booking and cancelling an existing `PendingApproval` Court 4 request) and a realistic connected user story where plans change mid-workflow (`OP-01` → `OP-03` → `OP-04`), covering our declared completed functionality without developer guidance.
- **Validation questions:**
  - *Method A:* Can a first-time player use the reservation interface to complete important reservation tasks and correctly understand whether a reservation is final or still awaiting approval?
  - *Method D:* Can a player complete a connected reservation workflow and respond correctly when their plans change, without developer assistance?

### 2. Execution Details
- **Date:** 2026-12-06
- **Tested version:** `tag C11` / commit `2dc9b26`
- **Participant:** `P1` — `family member`, unfamiliar with our application, acting as a **proxy** padel player (consent obtained; no personal data recorded).
- **Environment & setup:** Local ASP.NET Core MVC instance (`dotnet run --project reservation_system_for_padel`), local SQLite test database (`reservation_system.db`). A standard player account will be created by  `P1`, fewer than 2 active reservations. For `A2`, a separate `PendingApproval` reservation for Court No. 4 (`Id = 17`, date `2026-12-11`, slot `12:00 - 13:00`) was prepared in advance. For `D`, a future standard-court slot more than 12 hours ahead (`2026-12-10`, `12:00 - 13:00`) will be created by `P1`. Only the ordinary UI, `README.md`, and C11 participant goal cards were provided. No protocol amendments were made.

### 3. Results — Method A (Observed User Tasks)

| Task | Duration | Observed Actions, Errors & Assistance | Participant's Belief / Exact Statement | Expected State (C11 Oracle) | Actual Persisted State (`reservation_system.db` read-only check) | Verdict |
| :--- | :---: | :--- | :--- | :--- | :--- | :---: |
| **A1:** Book an available future slot on Court No. 1 | `46s` | `Created account, clicked calendar, swtiched to 2026-12-11, clicked green "Reserve" button on Court 1, then clicked "Confirm"`. Errors: 0. Assistance: None. | *"Thumbs up"* | New Court 1 reservation persisted with `State = Confirmed` (`2`). | `SELECT Id, UserId, CourtId, Date, TimeSlotId, State FROM Reservations WHERE Id = 16;` → `CourtId=1, Date='2026-12-11', TimeSlotId=7, State=2 (Confirmed)`. Slot shown as occupied in separate session. | `PASS` |
| **A2:** Cancel existing `PendingApproval` request on Court No. 4 (`Id = 17`) | `8s` | `Clicked on "My reservations", found the reservation in the list and clicked on "Cancel"`. Errors: 0. Assistance: None. | *"Thumbs up"* | Reservation `Id = 17` persisted with `State = Canceled` (`4`); slot unblocked. | `SELECT Id, State FROM Reservations WHERE Id = 17;` → `State=4 (Canceled)`. Calendar immediately displayed the Court 4 slot as available. | `PASS` |

### 4. Results — Method D (Short Pilot: Connected Story)

| Stage | Duration | Observed Actions, Errors & Assistance | Participant's Statement | Expected State (C11 Oracle) | Actual Persisted State (`reservation_system.db` read-only check) | Verdict |
| :--- | :---: | :--- | :--- | :--- | :--- | :---: |
| **D1 (Book):** Find an available future standard-court slot (>12h ahead) and secure the booking | `19s` | `Clicked calendar, swtiched to 2026-12-10, clicked greed "Reserve" button on Court 1, then clicked "Confirm"` | *"Okay!"* | New reservation persisted with `State = Confirmed` (`2`); slot occupied. | `SELECT Id, CourtId, Date, TimeSlotId, State FROM Reservations WHERE Id = 18;` → `State=2 (Confirmed)`. Slot marked occupied in calendar. | `PASS` |
| **D2 (Plan change → Cancel):** Plans change; locate the booking and cancel it so the court is released | `5s` | `Clicked the reservation in the calendar and clicked on "Cancel"` | *"Okay!"* | Same reservation `Id = 18` persisted with `State = Canceled` (`4`); slot available again. | `SELECT Id, State FROM Reservations WHERE Id = 18;` → `State=4 (Canceled)`. Calendar immediately showed the slot as available (green). | `PASS` |

**Closing debrief answers (Method D):**
1. *At which point, if any, were you unsure whether the reservation was actually complete?*
   - `P1`: *"No."*
2. *What information or step would you change to make this workflow easier in a real booking situation?*
   - `P1`: *"There is no way [nothing to change]."*

### 5. Findings
- **What worked:**
  - `P1` completed all tasks quickly (`A1`: 46 s including registration, `A2`: 8 s, `D1`: 19 s, `D2`: 5 s) with zero errors and no developer assistance.
  - Both cancellation paths proved intuitive in practice: `P1` cancelled the Court No. 4 `PendingApproval` request via *My reservations* (`A2`) and cancelled the newly created Court No. 1 booking directly from the calendar (`D2`).
  - Independent SQLite readbacks (`reservation_system.db`) matched `P1`'s expectations in every step (`State = 2 Confirmed`, `State = 4 Canceled`). This supports the claim that `OP-01`, `OP-03`, and `OP-04` enable a first-time user to achieve their booking and cancellation goals without guidance.
- **What did not work / friction observed:**
  - No functional errors, blockers, or navigation detours were observed during `A1`, `A2`, `D1`, or `D2`.
  - Because `P1` gave very brief closing responses (*"No."*, *"There is no way [nothing to change]."*), the session did not uncover deeper qualitative insights into how users interpret edge-case states or error messages.

### 6. Decision
- **Keep:** Retain the current calendar availability matrix, two-step `Draft → Confirm` modal, and cancellation access from both *My reservations* and the calendar view.
- **Next action / deferred improvement:** No code changes are required before final submission. For any future validation round, include a think-aloud prompt and additional participants outside the team's personal circle to gather more detailed qualitative feedback on Court No. 4 approval states and the 12-hour cancellation cutoff (`CR-08`).

### 7. Limitations
- Conducted with a single proxy participant (`n = 1`, a family member), which is not a representative sample of general padel club customers and may introduce politeness bias (very brief positive feedback).
- The study cannot establish statistical usability metrics, long-term reliability, or production performance under concurrent load.
- Several system paths were outside this session's scope and remain validated only by automated tests or earlier exercises: administrator approval/rejection (`OP-05`), rejection of late cancellations (`<= 12h`, `CR-08`), 5-minute draft expiration (`BR-05`), and concurrent double-booking conflicts (`BR-02`).
