## 1. Request Assistance

This flow describes how a student creates a help request and connects with a student who can provide assistance.

```mermaid
flowchart TD
    A([Start]) --> B[Sign in]
    B --> C[Create help request]
    C --> D[Specify location]
    D --> E{Valid request?}
    E -- No --> C
    E -- Yes --> F[Submit request]
    F --> G[Notify nearby helpers]
    G --> H{Helper accepts?}
    H -- No --> G
    H -- Yes --> I[Communicate and coordinate]
    I --> J([Assistance arranged])
```

## 2. Provide Assistance and Earn Points

This flow describes how a student accepts a help request, provides assistance, and earns reward points.

```mermaid
flowchart TD
    A([Start]) --> B[Sign in]
    B --> C[View nearby requests]
    C --> D[Select a request]
    D --> E{Accept request?}
    E -- No --> C
    E -- Yes --> F[Contact requester]
    F --> G[Provide assistance]
    G --> H[Confirm completion]
    H --> I[Update request status]
    I --> J[Award reward points]
    J --> K([End])
```

## Key Decisions

| Decision | Expected behavior |
|---|---|
| Invalid request information | Allow the requester to correct it |
| No helper accepts | Keep the request available while active |
| Student declines a request | Return to the request list |
| Assistance is completed | Update request status and reward points |

## Notes

These flows describe the main MVP interactions. Request expiration, cancellation, and unconfirmed completion remain to be clarified.

## Related Pages

- [MVP Scope](https://github.com/FlashHelper/FlashHelper/wiki/MVP-Scope)
- [User Stories](https://github.com/FlashHelper/FlashHelper/wiki/User-Stories)
- [Impact–Effort Matrix](https://github.com/FlashHelper/FlashHelper/wiki/Impact%E2%80%93Effort-Matrix)