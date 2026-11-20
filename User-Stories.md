## 1. Objective

This page defines the user stories for FlashHelper's significant MVP features. Each story describes a user goal and the value the user expects to receive, rather than a technical implementation task.

The stories are based on the current product direction, proposed MVP scope, and initial user research findings. The survey provides preliminary evidence for some user needs, particularly the difficulty of finding assistance and the importance of student verification and privacy. However, other aspects, such as willingness to help strangers, actual usage frequency, and the effectiveness of location-based discovery and reward points, remain hypotheses to validate.

The intended traceability is:

**Evidence → User Need → Requirement → User Story → MVP Feature**

## 2. User Roles

FlashHelper has two primary user roles:

- **Requester:** An HCMUT student who needs in-person assistance on campus.
- **Helper:** An HCMUT student who is willing and able to provide assistance to another student.

A student may act as either a requester or a helper depending on the situation.

## 3. User Stories

### 3.1. Account Access

**US-01 — Access the HCMUT Community**

As an HCMUT student, I want to sign in using my university email so that I can access a platform intended for the HCMUT student community.

**MVP Feature:** HCMUT student email sign-in.

### 3.2. Request Assistance

**US-02 — Create a Help Request**

As a student who needs assistance, I want to describe what I need help with so that nearby students can understand my situation and decide whether they can help.

**MVP Feature:** Help request creation.

**US-03 — Specify the Assistance Location**

As a student requesting assistance, I want to provide relevant location information for my request so that potential helpers can determine whether they can conveniently reach the assistance location.

**MVP Feature:** Task-specific location information for help requests.

### 3.3. Discover and Accept Requests

**US-04 — Discover Relevant Nearby Requests**

As a student who is willing to help, I want to discover help requests using the location information provided by requesters so that I can identify assistance opportunities that are practical for me to respond to.

**MVP Feature:** Location-based request discovery using task-specific location information.

**US-05 — Accept a Help Request**

As a potential helper, I want to accept a request that I can handle so that the requester knows someone is willing to provide assistance.

**MVP Feature:** Request acceptance.

### 3.4. Coordinate Assistance

**US-06 — Communicate with the Other Student**

As a requester or helper, I want to communicate with the other student within the application so that we can clarify the request and coordinate where and how the assistance will take place.

**MVP Feature:** In-app communication.

**US-07 — Receive Relevant Notifications**

As a student who may be able to help, I want to receive notifications about relevant help requests and request updates so that I can stay informed without constantly checking the application.

**MVP Feature:** Basic push notifications for essential request events.

### 3.5. Complete a Request

**US-08 — Track Request Progress**

As a requester or helper, I want to know the current status of a help request so that both parties can understand whether it is awaiting acceptance, in progress, or completed.

**MVP Feature:** Request status management.

**US-09 — Confirm Assistance Completion**

As a requester, I want to confirm when the requested assistance has been completed so that the request can be closed and the appropriate reward points can be updated.

**MVP Feature:** Completion confirmation.

### 3.6. Participate in Reciprocal Assistance

**US-10 — View My Reward Points**

As an HCMUT student, I want to view my reward point balance so that I can understand my participation in FlashHelper's reciprocal assistance system.

**MVP Feature:** Basic reward point system.

**US-11 — Earn Points by Helping Others**

As a helper, I want to receive reward points after completing eligible assistance requests so that my contributions are recognized and I can use the points according to the platform's rules.

**MVP Feature:** Basic reward point system.

**US-12 — Spend Points to Request Assistance**

As a student who needs help, I want to use reward points according to the platform's rules so that the point system supports a reciprocal exchange of assistance between students.

**MVP Feature:** Basic reward point system.

The exact rules for earning, spending, and updating points must be defined before implementation. The stories describe the intended value, not a finalized point economy.

### 4. Evidence and Traceability

The user stories are linked to initial survey findings, product hypotheses, and proposed product decisions. The survey provides preliminary evidence for several user needs, while other requirements remain design hypotheses that require further validation.

| Evidence or Hypothesis | User Need | Requirement | Related User Stories | MVP Feature |
|---|---|---|---|---|
| 16/20 respondents reported needing at least 15 minutes or finding it very difficult to find assistance. | Find suitable assistance more easily. | Students can create help requests and discover opportunities to provide assistance. | US-02, US-04, US-05 | Request creation, discovery, and acceptance |
| 13/20 respondents preferred conditional location sharing, while only 5/20 selected location as their most important feature. | Share relevant location information while maintaining control over privacy. | Users can provide task-specific location information without continuous background tracking. | US-03, US-04 | Task-specific location-based discovery |
| 10/20 respondents selected student verification as their most important feature. | Access a platform intended for verified students. | Students can access the platform through a proposed university email verification process. | US-01 | HCMUT student verification |
| 12/20 respondents preferred anonymity with student verification, while 5/20 preferred using a nickname. | Control how their identity is presented to other students. | The application should provide appropriate identity visibility and privacy controls. | US-01, US-06 | Account access and privacy controls |
| Helper willingness depends on availability and task requirements for 10/20 respondents. | Decide whether a request is practical to handle. | Potential helpers can review and voluntarily accept suitable requests. | US-04, US-05 | Request discovery and acceptance |
| Requesters and helpers need to coordinate assistance. | Clarify request details and arrangements. | Both parties can communicate within the application. | US-06 | Basic in-app communication |
| Potential helpers may not continuously check the application. | Stay informed about relevant request events. | The system provides essential notifications. | US-07 | Basic push notifications |
| Both parties need to understand request progress and completion. | Track and confirm assistance completion. | Request status can be updated and completion can be confirmed. | US-08, US-09 | Request status and completion confirmation |
| The proposed product uses reciprocal assistance, but the effectiveness of reward points has not been validated. | Understand and participate in the proposed point-based system. | Users can view, earn, and spend points according to defined rules. | US-10, US-11, US-12 | Basic reward point system |

These mappings distinguish preliminary research findings from unvalidated assumptions and product decisions. They should be refined as additional interviews, usability tests, and prototype feedback become available.

## 5. Validation Priorities

The following areas require further validation during prototype testing and additional user research:

- **Actual assistance demand:** Initial survey findings suggest that students experience difficulty finding assistance, but the frequency and urgency of these needs remain uncertain.
- **Willingness to interact with strangers:** Whether students are comfortable requesting and providing assistance to unfamiliar students remains unvalidated.
- **Helper availability:** Students' willingness to help depends on their availability and the requirements of each request.
- **Location and privacy:** Users should be able to share relevant location information without unnecessary or continuous location tracking.
- **Identity visibility and trust:** The prototype should validate whether users understand and feel comfortable with the proposed identity and privacy controls.
- **Communication and notifications:** The usability and usefulness of in-app communication and essential notifications should be evaluated through representative tasks.
- **Reward point effectiveness:** The team should investigate whether the basic point system encourages reciprocal participation without introducing unnecessary complexity.

The team should prioritize evidence from actual recent experiences and observed prototype interactions over hypothetical statements about whether students would use FlashHelper.

## 6. Scope Notes

These stories describe the intended user value for the initial MVP. They do not specify the detailed screen behavior, navigation, error handling, or step-by-step interaction sequence.

Those details belong in the [Critical User Flows](https://github.com/FlashHelper/FlashHelper/wiki/Critical-User-Flows) page.

Features such as post-completion ratings, a helper leaderboard, continuous background GPS tracking, and expansion to other universities are not included in these MVP user stories because they are outside the current initial scope.