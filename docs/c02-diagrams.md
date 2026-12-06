# Use case diagram
```mermaid
flowchart LR
    subgraph SystemBoundary ["Padel Court Reservation System"]
        UC1[Check Availability]
        UC2[Create Reservation]
        UC3[Confirm Reservation]
        UC4[Cancel Reservation]
        UC5[Approve / Reject Reservation]
    end

    User[User]
    Admin[Admin]
    NotificationService[Notification Service]
    QRCodeGenerator[Access QR Code Generator]

    User --> UC1
    User --> UC2
    User --> UC3
    User --> UC4

    Admin --> UC5

    UC3 --> NotificationService
    UC3 --> QRCodeGenerator
    UC4 --> NotificationService
    UC5 --> NotificationService
    UC5 --> QRCodeGenerator
```

# Reservation state diagram
```mermaid
stateDiagram-v2
    [*] --> DRAFT : createDraft [active court, future slot, available, limit < 2, Court 4 >= 24h]

    DRAFT --> CONFIRMED : confirmDraft [within 5 min TTL & Courts 1..3]
    DRAFT --> PENDING_APPROVAL : confirmDraft [within 5 min TTL & Court 4]
    DRAFT --> [*] : cancelDraft / timeout [TTL > 5 min, deleted from DB]

    PENDING_APPROVAL --> CONFIRMED : approveReservation [by Admin]
    PENDING_APPROVAL --> REJECTED : rejectReservation [by Admin]
    PENDING_APPROVAL --> CANCELED : cancelReservation [by User or Admin before start]
    PENDING_APPROVAL --> EXPIRED : autoExpire [unapproved <= 24h before game]

    CONFIRMED --> CANCELED : cancelReservation [player & >12h before start OR admin]
    CONFIRMED --> EXPIRED : timePassed [Date & TimeSlot end passed]

    REJECTED --> [*]
    CANCELED --> [*]
    EXPIRED --> [*]
```

# Activity Diagram: Create & Confirm Reservation (OP-01 & OP-03)
```mermaid
flowchart TD
    Start([User clicks on an available slot]) --> AuthCheck{Is user signed in?}
    
    AuthCheck -- No --> LoginRedirect[Redirect to Login page] --> EndLogin([End])
    
    AuthCheck -- Yes --> RulesCheck{Validate conditions:<br/>1. Court is active & slot is in future<br/>2. Slot is not occupied - Confirmed/Pending/Draft<br/>3. User active limit < 2<br/>4. If Court 4: >= 24h before start}
    
    RulesCheck -- Failed --> ShowError[Display error message] --> EndError([End])
    
    RulesCheck -- Passed --> CreateDraft[Save DB record: State = DRAFT]
    CreateDraft --> DraftConflict{Concurrent DB conflict?}
    DraftConflict -- Yes --> ShowError
    DraftConflict -- No --> OpenModal[Open confirmation Modal + start 5 min countdown]
    
    OpenModal --> UserAction{User action in Modal}
    
    UserAction -- Clicks Confirm --> TTLCheck{Has > 5 minutes passed?}
    
    TTLCheck -- Yes --> ExpireDraft[Delete DRAFT from DB] --> ShowExpired[Display Draft Expired error] --> EndExpired([End])
    
    TTLCheck -- No --> CourtCheck{Is it Court No. 4?}
    
    CourtCheck -- Yes --> PendingDB[Update DB: State = PENDING_APPROVAL]
    PendingDB --> PendingConflict{DB unique index conflict?}
    PendingConflict -- Yes --> ShowError
    PendingConflict -- No --> SendPendingEmail[Send pending-approval email - no QR]
    SendPendingEmail --> EndPending([End: Awaiting Admin Approval])
    
    CourtCheck -- No --> ConfirmDB[Update DB: State = CONFIRMED]
    ConfirmDB --> ConfirmConflict{DB unique index conflict?}
    ConfirmConflict -- Yes --> ShowError
    ConfirmConflict -- No --> GenQR[Generate access QR code]
    GenQR --> SendEmail[Send confirmation email with QR code]
    SendEmail --> SuccessState([End: Reservation Confirmed])
    
    UserAction -- Clicks Cancel --> CancelDraft[Delete DRAFT from DB]
    CancelDraft --> SlotReleased([End: Slot Released])
    
    UserAction -- Closes Modal via X --> KeepDraft([End: DRAFT saved - Pending Completion])
    
    UserAction -- 5 min timer expires --> ExpireDraft
```

# Activity Diagram: Cancel Reservation (OP-04)
```mermaid
flowchart TD
    Start([User / Admin requests cancellation]) --> AuthCheck{Is user signed in?}
    
    AuthCheck -- No --> LoginRedirect[Redirect to Login page] --> EndLogin([End])
    
    AuthCheck -- Yes --> PermCheck{Is user Reservation Owner<br/>OR Admin?}
    
    PermCheck -- No --> ErrPerm[Display error: Access Denied] --> EndPerm([End])
    
    PermCheck -- Yes --> CutoffCheck{Is State == CONFIRMED<br/>AND !isAdmin<br/>AND start <= now + 12h?}
    
    CutoffCheck -- Yes --> ErrCutoff[Reject: Must cancel > 12h before start] --> KeepRes([End: Reservation remains CONFIRMED])
    
    CutoffCheck -- No --> UpdateDB[Update DB: State = CANCELED]
    UpdateDB --> SendEmail[Send cancellation email]
    SendEmail --> EndSuccess([End: Slot Released & Email Sent])
```
