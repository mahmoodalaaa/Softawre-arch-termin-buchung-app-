```mermaid

sequenceDiagram
    title Error Handling: Unreachability

    participant User
    participant MobileAppUI
    participant MobileAppLogic
    participant Backend

    activate Backend
    Backend->>MobileAppLogic: onFailure(reason: 'not_reachable')
    deactivate Backend

    activate MobileAppLogic
    activate MobileAppUI
    MobileAppLogic->>MobileAppUI: displayErrorWithOptions("We couldn't reach anyone.", ["Try again", "Check data", "Cancel"])
    deactivate MobileAppLogic
    deactivate MobileAppUI
    


    alt [User chooses 'retry']
        activate User
        User->>MobileAppUI: retryBooking()
        deactivate User
        MobileAppUI->>MobileAppLogic: forwardUserAction("retry")
        MobileAppLogic->>Backend: retryBookingJob(jobId)

    else [User chooses 'check contact info']
        User->>MobileAppUI: checkContactDetails()
        MobileAppUI->>MobileAppLogic: forwardUserAction("check_details")
        MobileAppLogic->MobileAppUI: navigateToContactScreen()

    else [User chooses 'cancel']
        User->>MobileAppUI: cancelFlow()
        MobileAppUI->>MobileAppLogic: forwardUserAction("cancel")
        MobileAppLogic->MobileAppUI: navigateToPreviousScreen()
    end
```