## 1. Primary User Goal

Enable HCMUT students who need in-person assistance on campus to connect with other students who are willing and available to help, while maintaining control over their personal and location information.

FlashHelper aims to make it easier for students to request and offer assistance within the HCMUT community. Initial survey findings indicate that students experience difficulties finding assistance and have preferences regarding identity visibility and location sharing. However, whether these needs occur frequently enough to justify a dedicated application remains an assumption to be further validated through user research.

## 2. Core Value Path

The MVP should support a complete assistance process:

1. A student signs in using their HCMUT student email.
2. The student creates a help request and provides the relevant assistance location.
3. Other students discover relevant help requests based on the available location information.
4. Potential helpers receive notifications about relevant requests through the application.
5. A potential helper reviews and accepts a request based on their availability and the task requirements.
6. Both parties communicate through the application to coordinate the assistance.
7. The requester confirms completion, and the request status is updated.
8. The system records the completed assistance and updates reward points according to the defined rules, if the reward mechanism is retained in the initial MVP.

This path represents the minimum end-to-end experience needed to test whether FlashHelper can connect students who need help with students who are willing and able to provide it. Location sharing should remain task-specific, and accepting a request must be a voluntary decision by the potential helper.

Detailed feature prioritization is documented in the [[Impact–Effort Matrix](https://github.com/FlashHelper/FlashHelper/wiki/Impact%E2%80%93Effort-Matrix)](https://github.com/FlashHelper/FlashHelper/wiki/Impact%E2%80%93Effort-Matrix) page. The detailed steps and interactions will be documented separately in the [[Critical User Flows](https://github.com/FlashHelper/FlashHelper/wiki/Critical-User-Flows)](https://github.com/FlashHelper/FlashHelper/wiki/Critical-User-Flows) page.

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
| Continuous background GPS tracking | Excluded | Adds implementation complexity, battery consumption, and privacy concerns. The MVP uses task-specific location information instead of continuous tracking |
| Expansion to other universities | Excluded from the initial release | Increases the implementation and testing scope before the HCMUT use case is validated. |
| Advanced social and gamification features | Excluded | Their contribution to the core value proposition has not yet been established. |

The basic reward point system is not excluded. It remains part of the MVP because it supports the reciprocal assistance model proposed for FlashHelper. Only advanced gamification features are deferred.

These exclusions are initial scope decisions rather than permanent restrictions. The team may reconsider them after evaluating user research, implementation feasibility, and feedback from MVP testing.

## 5. Why These Features Belong in the MVP

The selected features are intended to form one complete and testable experience.

Request creation, task-specific location information, request discovery, and request acceptance establish the connection between students who need assistance and students who are willing and available to provide it. In-app communication supports coordination, while basic notifications help users receive important updates. Request status and completion confirmation provide a clear endpoint for each assistance interaction.

Student verification and controlled identity visibility address the need to establish trust while respecting users' privacy preferences. The platform should verify access to the HCMUT community without requiring users to expose unnecessary personal information publicly.

The basic reward point system remains a proposed product mechanism rather than a user need established by the initial survey. Its inclusion should therefore depend on its contribution to the reciprocal assistance model and its implementation feasibility.

Some features may require more implementation effort than others. The team prioritizes a limited implementation of necessary capabilities rather than adding advanced functionality. The final MVP scope should preserve a coherent assistance process while allowing unresolved product assumptions to be tested.

The selection is informed by the [Impact–Effort Matrix](https://github.com/FlashHelper/FlashHelper/wiki/Impact%E2%80%93Effort-Matrix), but the matrix is not used mechanically. Feature dependencies, the completeness of the user experience, and the team's available time and resources are also considered.

## 6. Major Risks and Unresolved Assumptions

The MVP scope is informed by initial survey findings from 20 respondents. These findings provide preliminary evidence about students' assistance needs, existing methods, verification preferences, privacy concerns, and interest in the proposed product. However, several assumptions remain unresolved:

- **Actual demand:** Students experience in-person assistance needs frequently enough to justify a dedicated application. Initial findings indicate difficulties in finding assistance, but the frequency of actual incidents remains uncertain.
- **Limitations of existing methods:** Existing methods, such as asking friends or posting in group chats, do not adequately address all relevant assistance situations.
- **Willingness to request help:** Students are comfortable requesting assistance from students they do not already know.
- **Helper availability:** Potential helpers are willing and available to respond to requests depending on their schedules and task requirements.
- **Trust and privacy:** Students can use the platform comfortably when student verification and controlled identity visibility are provided.
- **Location sharing:** Task-specific location information can support assistance discovery without requiring continuous location tracking.
- **Notification usefulness:** Essential notifications help users discover relevant requests and coordinate assistance.
- **Point system effectiveness:** Reward points encourage reciprocal assistance without creating excessive complexity or opportunities for abuse.
- **Implementation feasibility:** The team can design, implement, and test the selected features within the available project time and resources.

The most critical unresolved assumption remains whether students experience sufficiently frequent and significant assistance problems that existing methods cannot adequately address.

Surveys and follow-up interviews should investigate actual recent experiences, existing methods, difficulties encountered, and whether assistance from nearby students would have improved the outcome. Hypothetical willingness to use FlashHelper alone is insufficient to establish actual demand.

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