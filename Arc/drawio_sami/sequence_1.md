```mermaid
sequenceDiagram
    title Happy Path

    participant User
    participant MobileAppUI
    participant MobileAppLogic
    participant Backend
    participant NativeCalendarAPI

    activate User
    User->>MobileAppUI: requestBooking()
    deactivate User
    
    activate MobileAppUI
    MobileAppUI->>MobileAppLogic: processValidatedInput(details)
    deactivate MobileAppUI
    
    activate MobileAppLogic
    activate Backend
    MobileAppLogic->>Backend: createBookingRequest(userDetails, requestDetails)
    deactivate MobileAppLogic
    deactivate Backend
    
    activate Backend
    alt Internal Booking successful
    activate Backend
        Backend-->>MobileAppLogic: bookingSuccessful(confirmation)
        activate MobileAppLogic
    else Anruf nötig
        Backend-->>MobileAppLogic: jobAccepted(jobId)
        
        MobileAppLogic->>MobileAppUI: displayWaitingState()
        activate MobileAppUI
        deactivate MobileAppLogic
        deactivate MobileAppUI
        
        Backend->>MobileAppLogic: onBookingSuccess(finalDetails)
        activate MobileAppLogic
        deactivate Backend
    end
    

    par 
        MobileAppLogic->>MobileAppUI: displaySuccess(details)
        activate MobileAppUI
        MobileAppUI-->>MobileAppLogic: displayed
        deactivate MobileAppUI
    and
        MobileAppLogic->>MobileAppLogic: saveToLocalDatabase(details)
    and
        MobileAppLogic->>NativeCalendarAPI: createCalendarEntry(details)
        activate NativeCalendarAPI
        NativeCalendarAPI-->>MobileAppLogic: created
        deactivate NativeCalendarAPI
    end

    deactivate MobileAppLogic
```