# MVP Scope

## 1. Primary User Goal

Enable HCMUT students who need in-person assistance on campus to connect with nearby students who are willing and able to help.

FlashHelper aims to make it easier for students to request and offer assistance within the HCMUT community. Whether students experience these needs frequently enough to justify a dedicated application remains an assumption to be validated through user research.

## 2. Core Value Path

The MVP should support a complete assistance process:

1. A student signs in using their HCMUT student email.
2. The student creates a help request and specifies the relevant location.
3. Other students discover nearby requests through the application.
4. Potential helpers receive push notifications about relevant requests.
5. A student accepts a request.
6. Both parties communicate through the application to coordinate the assistance.
7. The requester confirms completion.
8. The system updates reward points according to the defined rules.

This path represents the minimum end-to-end experience needed to test whether FlashHelper can connect students who need help with students who can provide it.

Detailed feature prioritization is documented in the [Impact–Effort Matrix](https://github.com/FlashHelper/FlashHelper/wiki/Impact%E2%80%93Effort-Matrix). The detailed steps and interactions will be documented separately in [Critical User Flows](https://github.com/FlashHelper/FlashHelper/wiki/Critical-User-Flows).

## 3. Minimum Required Features

The MVP includes the following capabilities:

- **HCMUT student email sign-in:** Restricts access to the intended university community.
- **Help request creation:** Allows students to describe the assistance they need.
- **Location-based request discovery:** Helps potential helpers find relevant requests nearby.
- **Request acceptance:** Establishes a connection between the requester and a willing helper.
- **In-app communication:** Allows both parties to coordinate the assistance without switching to another communication channel.
- **Push notifications:** Helps potential helpers discover requests and receive relevant updates.
- **Request status and completion confirmation:** Tracks the request and establishes when assistance has been completed.
- **Basic reward point system:** Displays point balances and updates points according to defined rules.

These features are included because they work together to deliver the core assistance experience. The MVP should not treat them as independent functions; they must support a coherent process from requesting help to completing the request.

The initial implementation should remain simple. In-app communication should focus on basic coordination, notifications should cover essential events, and the point system should use clearly defined rules rather than advanced gamification.

## 4. Features Intentionally Excluded from the MVP

The following features are excluded or deferred from the initial release:

| Feature | Decision | Reason |
|---|---|---|
| Post-completion ratings | Deferred | Feedback may improve trust and service quality, but it is not essential to completing the initial assistance process. |
| Helper leaderboard | Deferred | Ranking may encourage participation, but its effectiveness has not yet been validated. |
| Continuous background GPS tracking | Excluded | Adds implementation complexity, battery consumption, and privacy concerns. |
| Expansion to other universities | Excluded from the initial release | Increases the implementation and testing scope before the HCMUT use case is validated. |
| Advanced social and gamification features | Excluded | Their contribution to the core value proposition has not yet been established. |

The basic reward point system is not excluded. It remains part of the MVP because it supports the reciprocal assistance model proposed for FlashHelper. Only advanced gamification features are deferred.

These exclusions are initial scope decisions rather than permanent restrictions. The team may reconsider them after evaluating user research, implementation feasibility, and feedback from MVP testing.

## 5. Why These Features Belong in the MVP

The selected features are intended to form one complete and testable experience.

Request creation, location-based discovery, and request acceptance establish the connection between students who need assistance and students who can provide it. In-app communication and push notifications support coordination and timely discovery. Request status and completion confirmation provide a clear endpoint, while the basic point system supports the proposed reciprocal assistance model.

Some of these features may require more implementation effort than others. However, removing a feature without a suitable alternative could leave the core process incomplete. The team therefore prioritizes a limited implementation of each necessary capability rather than adding advanced functionality.

The selection is informed by the [Impact–Effort Matrix](https://github.com/FlashHelper/FlashHelper/wiki/Impact%E2%80%93Effort-Matrix), but the matrix is not used mechanically. Feature dependencies, the completeness of the user experience, and the team's available time and resources are also considered.

## 6. Major Risks and Unresolved Assumptions

The MVP scope depends on assumptions that still need to be validated:

- **Actual demand:** HCMUT students experience in-person assistance needs frequently enough to justify a dedicated application.
- **Limitations of existing methods:** Asking friends or posting in group chats does not adequately address some of these situations.
- **Willingness to help:** Students are willing to request and provide assistance to people they do not know.
- **Availability of nearby helpers:** Enough potential helpers are available nearby for the platform to provide practical value.
- **Trust and safety:** Students are comfortable using the platform when appropriate privacy and safety measures are in place.
- **Location and notification usefulness:** Location-based discovery and push notifications make finding suitable helpers easier.
- **Point system effectiveness:** Reward points encourage reciprocal assistance without creating excessive complexity or opportunities for abuse.
- **Implementation feasibility:** The team can design, implement, and test the selected features within the available project time and resources.

The most critical unresolved assumption is whether students experience these problems frequently enough, and whether existing methods are insufficient enough, to justify a dedicated platform.

Surveys and follow-up interviews should investigate actual recent experiences, existing methods, difficulties encountered, and whether nearby assistance would have improved the outcome. Hypothetical willingness to use FlashHelper alone is insufficient to establish actual demand.

## 7. MVP Evaluation

The MVP should be evaluated through testing with HCMUT students. The team can assess whether users can complete the assistance process and monitor the following indicators:

- **Request acceptance rate:** The proportion of submitted requests that receive an acceptance.
- **Median time to acceptance:** The time between submitting a request and a helper accepting it.
- **Request completion rate:** The proportion of accepted requests that reach confirmed completion.
- **Reciprocal participation:** The proportion of users who both request and provide assistance.
- **Abnormal point-related activity:** Activity that may indicate misuse of the reward system.

These indicators are proposed evaluation criteria, not established results. Specific numerical targets should be defined when the team has initial data or a reasonable basis for comparison.

## 8. Conclusion

FlashHelper's MVP focuses on one core outcome: connecting HCMUT students who need in-person assistance with nearby students who are willing and able to help.

The initial scope includes student sign-in, help request creation, location-based discovery, request acceptance, in-app communication, push notifications, completion confirmation, and a basic reward point system. Features that are not necessary to test this core value are excluded or deferred.

This scope is designed to remain small enough for the team to design, implement, test, release, and evaluate while preserving the proposed value of FlashHelper. The team should revise its decisions as user research and MVP testing provide evidence about actual demand, user behavior, and implementation feasibility.