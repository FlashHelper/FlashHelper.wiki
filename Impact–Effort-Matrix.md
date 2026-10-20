## 1. Objective

The Impact–Effort Matrix is used to prioritize FlashHelper's proposed features and define the scope of the Minimum Viable Product (MVP) for the design and implementation stages.

The MVP should be the smallest product that provides a complete user flow and can deliver and test the core value of FlashHelper: connecting HCMUT students who need assistance with nearby students who are able and willing to help.

The priorities in this matrix are preliminary assessments based on the product direction and Business Canvas. Actual user needs, difficulties with existing methods, and students' willingness to participate still need to be validated through user research.

## 2. Primary User Goal and Core Value Path

**Primary user goal:** Enable HCMUT students to submit help requests and connect with nearby students to receive in-person assistance on campus.

**Core value path:**

1. A student signs in to the application.
2. A student who needs help creates a request and provides the relevant location or assistance area.
3. The system displays the request to nearby students and sends notifications to relevant users.
4. A student accepts the request.
5. Both parties communicate within the application to agree on how and where the assistance will take place.
6. The requester confirms that the assistance has been completed.
7. The system updates reward points according to the defined rules.

This flow covers both sides of the platform: students requesting help and students providing help. The point system remains within the MVP because it is part of the reciprocal assistance mechanism proposed in the Business Canvas.

## 3. Impact–Effort Matrix

Impact represents the expected contribution of a feature to FlashHelper's core value. Effort represents its relative complexity in terms of design, implementation, and testing.

| Feature | Impact | Effort | Priority | Rationale |
|---|---|---|---|---|
| HCMUT student email sign-in | High | Medium | MVP | Restricts access to the HCMUT community and supports user identification. |
| Create a help request | High | Low–Medium | MVP | Starts the core value flow by allowing students to describe their problems and submit requests. |
| Identify the location or area where help is needed | High | Medium | MVP | Provides the basis for identifying nearby requests and potential helpers. |
| View nearby help requests | High | Medium | MVP | Allows helpers to find suitable requests within a practical travel distance. |
| Accept a help request | High | Low–Medium | MVP | Establishes a clear connection between the requester and a student willing to help. |
| In-app communication | High | Medium–High | MVP | Allows both parties to communicate and agree on assistance details and location without switching to another communication channel. |
| Push notifications for relevant nearby requests | High | Medium | MVP | Helps potential helpers discover new requests promptly and improves the chance of a connection. |
| Update request status and confirm completion | High | Medium | MVP | Provides a clear way to close requests and serves as the basis for updating reward points. |
| Basic reward point system | High | Medium | MVP | Supports the reciprocal assistance model by displaying point balances and updating points according to the product rules. |
| Post-completion ratings | Medium | Low–Medium | Next priority | Collects feedback on assistance quality but is not essential to completing the core connection flow. |
| Helper leaderboard | Medium | Medium | Not prioritized | Recognizes contributions and may encourage participation, but is not required to complete the core assistance flow. |
| Continuous background GPS tracking | Low for the MVP | High | Excluded from MVP | Increases implementation complexity, battery consumption, and privacy risks. |
| Expansion to other universities within VNU-HCM | Low for the initial MVP | High | Excluded from MVP | Increases the implementation and testing scope. The initial release focuses on the HCMUT community. |
| Advanced social and gamification features | Low for the MVP | Medium–High | Excluded from MVP | There is not yet sufficient evidence that these features are necessary to test the product's core value. |

## 4. Rationale for Prioritization Decisions

### 4.1. Features Included in the MVP

The team prioritizes the features required to complete a help request from beginning to end: creating a request, identifying the location, finding nearby helpers, accepting a request, communicating, confirming completion, and updating reward points.

Sign-in helps identify users within the HCMUT community. Location information and nearby request listings support proximity-based connections. Push notifications help potential helpers discover new requests, while in-app communication allows both parties to communicate directly after connecting.

The basic point system remains in the MVP to represent FlashHelper's reciprocal assistance model. Its initial scope focuses on displaying point balances and updating points based on defined events. Rules for earning and spending points, request cancellations, and exceptional cases should be agreed upon before implementation.

### 4.2. Features Not Prioritized for the Initial MVP

Post-completion ratings can be implemented in a simple form if resources allow. A helper leaderboard can be considered after the core assistance flow and basic point system are working reliably.

Continuous GPS tracking, expansion to multiple universities, and advanced gamification are excluded from the initial MVP. These features increase implementation effort but are not directly necessary to test whether FlashHelper can help students find suitable nearby assistance.

Excluding these features from the initial MVP does not mean they will never be developed. The team can reconsider them based on user research and feedback from product testing.

## 5. Assumptions and Risks to Monitor

The current prioritization decisions depend on the following assumptions:

- HCMUT students experience in-person assistance needs on campus frequently enough to justify a dedicated application.
- Existing methods, such as asking friends or posting in group chats, do not effectively address some of these situations.
- Students are willing to accept requests from people they do not know.
- There are enough potential helpers nearby for the connection to provide practical value.
- Location sharing and communication with unfamiliar students can be implemented without unacceptable privacy, safety, or trust concerns.
- The point system can encourage mutual assistance without creating incentives for abuse.

The team should validate these assumptions through surveys and interviews about actual experiences, the methods students have used to seek help, and the specific difficulties they encountered. Hypothetical willingness to use FlashHelper is not sufficient on its own to establish actual demand.

## 6. MVP Evaluation Criteria

After releasing a test version, the team can monitor the following metrics:

- **Request acceptance rate:** Measures whether students seeking help can connect with potential helpers.
- **Median time to acceptance:** Measures how quickly a request receives a response.
- **Request completion rate:** Measures whether the assistance flow reaches its intended outcome.
- **Positive rating rate:** Tracks experience quality if the rating feature is implemented.
- **Percentage of users who both request and provide help:** Indicates participation in the reciprocal assistance model.
- **Abnormal point-related activity:** Helps identify behavior that could undermine or abuse the point system.

Specific quantitative targets should be defined once the team has initial data or a reasonable supporting basis. These metrics are proposed evaluation criteria, not established research findings.

## 7. Conclusion

FlashHelper's MVP focuses on delivering a complete assistance flow: creating a request, finding nearby helpers, accepting the request, communicating in the application, receiving push notifications, confirming completion, and updating reward points.

This initial scope is intended to test the product's core value within the HCMUT community. After collecting user research and real-world testing results, the team should reassess feature priorities based on the frequency of assistance needs, difficulties with existing methods, the availability of nearby helpers, and implementation feasibility.