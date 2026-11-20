# Critical User Flows

## 1. Request Assistance

This flow describes how a student creates a help request, provides relevant assistance location information, and connects with a student who is willing and available to help.

```mermaid
flowchart TD
    A([Start]) --> B[Sign in]
    B --> C[Create help request]
    C --> D[Enter request details and assistance location]
    D --> E{Valid request?}
    E -- No --> F[Display validation errors]
    F --> C
    E -- Yes --> G[Submit request]
    G --> H[Set status to Awaiting Acceptance]
    H --> I[Notify relevant potential helpers]
    I --> J{Helper accepts?}
    J -- No --> K[Keep request active]
    K --> L{Requester cancels or another helper accepts?}
    L -- No --> K
    L -- Yes --> M{Request cancelled?}
    M -- Yes --> N[Set status to Cancelled]
    M -- No --> O[Set status to In Progress]
    J -- Yes --> O
    O --> P[Notify requester]
    P --> Q[Communicate and coordinate]
    Q --> R([Assistance in Progress])
```

## 2. Provide Assistance and Earn Points

This flow describes how a student discovers and accepts a suitable help request, provides assistance, and receives reward points after the requester confirms completion.

```mermaid
flowchart TD
    A([Start]) --> B[Sign in]
    B --> C[View relevant help requests]
    C --> D[Select a request]
    D --> E[Review request details and location]
    E --> F{Accept request?}
    F -- No --> C
    F -- Yes --> G[Accept request]
    G --> H[Set status to In Progress]
    H --> I[Notify requester]
    I --> J[Communicate and coordinate]
    J --> K[Provide assistance]
    K --> L[Mark assistance as provided]
    L --> M[Notify requester to confirm completion]
    M --> N{Requester confirms completion?}
    N -- No --> O[Keep completion pending]
    O --> P{Requester confirms?}
    P -- No --> O
    P -- Yes --> Q[Set status to Completed]
    N -- Yes --> Q
    Q --> R[Award reward points]
    R --> S([End])
```

## 3. Key Decisions

| Decision | Expected Behavior |
|---|---|
| Invalid request information | Display validation errors and allow the requester to correct the information. |
| No helper accepts | Keep the request active while it remains available. |
| Student declines a request | Return to the request list without changing the request status. |
| Helper accepts a request | Update the request status to In Progress and notify the requester. |
| Requester cancels a request | Update the request status to Cancelled, subject to the applicable cancellation rules. |
| Helper marks assistance as provided | Notify the requester that completion confirmation is required. |
| Requester does not confirm completion | Keep the completion pending until the confirmation process is resolved. |
| Requester confirms completion | Update the request status to Completed and award the applicable reward points. |

## 4. Important Interaction and State Considerations

The prototype should account for the following interaction states:

- **Request validation:** Missing or invalid information should be clearly identified, allowing the requester to correct it.
- **Request availability:** Helpers should only be able to accept requests that are still available.
- **Location privacy:** Location information should be provided for individual assistance requests. Continuous background GPS tracking is not part of the MVP.
- **Request status:** The application should distinguish between Awaiting Acceptance, In Progress, Completed, and Cancelled.
- **Notifications:** Essential notifications should inform users about request acceptance, relevant request updates, and completion confirmation.
- **Completion confirmation:** Reward points should only be updated after the requester confirms completion.
- **Identity and privacy:** The interface should communicate how student identity is presented to the other party and provide appropriate privacy controls.


## 5. Related Pages

- [MVP Scope](https://github.com/FlashHelper/FlashHelper/wiki/MVP-Scope)
- [User Stories](https://github.com/FlashHelper/FlashHelper/wiki/User-Stories)
- [Impact–Effort Matrix](https://github.com/FlashHelper/FlashHelper/wiki/Impact%E2%80%93Effort-Matrix)
- [Business Canvas](https://github.com/FlashHelper/FlashHelper/wiki/Business-Canvas)