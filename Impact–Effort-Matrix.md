## 1. Objective

The Impact–Effort Matrix helps the team prioritize FlashHelper's proposed features based on their expected contribution to the product's core value and the effort required to design, implement, and test them. The matrix supports feature prioritization but does not determine the MVP scope mechanically. The team also considers feature dependencies, the need to deliver a complete user experience, implementation feasibility, and evidence from user research. Initial survey findings have informed the reassessment of several feature priorities, while unresolved assumptions and implementation uncertainties remain subject to further validation.
## 2. Evaluation Criteria
**Impact** estimates how much a feature contributes to FlashHelper's core value: connecting HCMUT students who need in-person assistance with nearby students who are willing and able to help.
- **High:** Directly enables or completes the core assistance process.
- **Medium:** Improves coordination, trust, participation, or the overall user experience but is not independently sufficient to deliver the core value.
- **Low:** Provides limited immediate value for testing the core proposition or mainly supports future expansion.

**Effort** estimates the relative complexity of design, implementation, integration, and testing.
- **Low:** Can be implemented with limited functionality and few dependencies.
- **Medium:** Requires several coordinated components or additional validation and testing.
- **High:** Involves substantial implementation complexity, significant dependencies, or additional privacy and operational considerations.
The ratings are relative estimates for this project, not measured development costs.
## 3. Impact–Effort Matrix
| Feature | Impact | Effort | Priority | Rationale |
|---|---|---|---|---|
| HCMUT student email sign-in | Medium | Medium | MVP | Helps restrict access to the intended university community and establish user identity. |
| Create a help request | High | Low–Medium | MVP | Enables students to express a need and initiates the core assistance process. |
| Specify the assistance location | High | Medium | MVP | Provides essential location information for finding potentially suitable helpers. |
| Discover nearby help requests | High | Medium | MVP | Connects requests with students who may be able to provide assistance nearby. |
| Accept a help request | High | Low–Medium | MVP | Establishes a clear commitment between a requester and a potential helper. |
| In-app communication | High | High | MVP — simplified | Supports coordination between both parties. A basic implementation is sufficient; advanced messaging features are unnecessary initially. |
| Push notifications | Medium–High | Medium | MVP — basic | Helps potential helpers discover requests promptly. Initial notifications can be limited to essential request events. |
| Request status and completion confirmation | High | Medium | MVP | Tracks the assistance process and provides a clear completion event for updating reward points. |
| Basic reward point system | Medium| Medium | MVP — basic | Supports reciprocal assistance. The initial implementation should focus on point balances and clearly defined earning and spending rules. |
| Post-completion ratings | Medium | Low–Medium | Next priority | Provides feedback about assistance quality but is not essential to establishing the initial connection. |
| Helper leaderboard | Low–Medium | Medium | Deferred | May encourage participation, but its effectiveness has not yet been validated and it is not required for the core assistance process. |
| Continuous background GPS tracking | Low for the initial release | High | Excluded | Adds complexity, battery consumption, and privacy concerns beyond the needs of the initial product. |
| Expansion to other universities | Low for the initial release | High | Excluded | Increases the target audience, operational scope, and testing requirements before the HCMUT use case is validated. |
| Advanced social and gamification features | Low for the initial release | Medium–High | Excluded | Add implementation work without currently established evidence that they are necessary to test the core value proposition. |
## 4. Prioritization Decisions
### 4.1. Core Features
Features such as request creation, location specification, nearby request discovery, and request acceptance have high impact because they directly enable the connection between students who need help and students who can provide it.
Request status and completion confirmation are also essential because the interaction needs a clear outcome. Without them, the team would have difficulty determining whether assistance was completed or applying the reward point rules consistently.
Although in-app communication has relatively high implementation effort, it remains a priority because both parties need a way to coordinate the assistance. Its scope should be limited to basic communication rather than advanced messaging functionality.
Push notifications and the basic reward point system are also retained, with limited initial functionality. Notifications support timely discovery, while reward points represent the reciprocal assistance model proposed for FlashHelper.
### 4.2. Features with Lower Initial Priority
Post-completion ratings and the helper leaderboard may improve trust, feedback, and motivation. However, they are not required to establish whether students can successfully find and provide assistance. They can be reconsidered after the core process has been tested.
Continuous background GPS tracking, expansion to other universities, and advanced social features are excluded from the initial release. The team should first evaluate location-based discovery using a simpler approach and validate the product within the HCMUT community.
### 4.3. Why the Matrix Is Not Used Mechanically
A feature's priority cannot be determined by its impact and effort ratings alone.
Some features are necessary because other features depend on them. For example, completion confirmation supports the reward point system, while location information supports nearby request discovery. Similarly, in-app communication may require more effort than a simple feature, but removing it without providing a suitable alternative could leave the assistance process incomplete.
The team therefore considers the dependencies between features and whether the combined scope can deliver a coherent, testable user experience. The resulting MVP scope is documented separately in the [MVP Scope](https://github.com/FlashHelper/FlashHelper/wiki/MVP-Scope) page.

## 5. Assumptions and Limitations

The current ratings combine initial user research findings with the team's estimates of implementation complexity. Survey results from 20 respondents have provided preliminary evidence about assistance needs, student verification, privacy preferences, location sharing, and interest in the proposed product.

However, these findings do not establish actual feature adoption or validate every implementation decision. The matrix therefore remains subject to several uncertainties:

- The frequency and specific scenarios of students' in-person assistance needs have not been fully established.
- Students' willingness to request and provide assistance to people they do not know requires further validation.
- The usefulness of location-based discovery must be balanced against students' preference for conditional location sharing.
- The proposed verification method has not yet been validated as the preferred approach.
- The effectiveness of reward points in encouraging reciprocal assistance remains uncertain.
- Actual implementation effort may differ from the team's initial estimates.

The team should distinguish between features supported by initial user research, features retained because they are necessary for a complete assistance workflow, and features included as product design hypotheses that require further validation.
## 6. Review and Reassessment
The team should revisit the matrix when additional evidence becomes available, particularly after follow-up interviews, usability testing of the interactive prototype, technical prototyping, and initial MVP testing.

Priority changes should be based on evidence about user needs, feature dependencies, implementation effort, and the ability to deliver the core assistance process. This keeps the matrix useful as a decision-making tool rather than a fixed list of feature rankings.