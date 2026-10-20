## 1. Objective

This page defines the user stories for FlashHelper's significant MVP features. Each story describes a user goal and the value the user expects to receive, rather than a technical implementation task.

The stories are based on the current product direction and proposed MVP scope. Since user research has not yet established all user needs, these stories should be treated as hypotheses to validate rather than confirmed findings.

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

As a student requesting assistance, I want to specify where I need help so that potential helpers can determine whether they are close enough to assist me.

**MVP Feature:** Location-based request discovery.

### 3.3. Discover and Accept Requests

**US-04 — Discover Nearby Requests**

As a student who is willing to help, I want to find requests near my location so that I can identify assistance opportunities that are practical for me to respond to.

**MVP Feature:** Location-based request discovery.

**US-05 — Accept a Help Request**

As a potential helper, I want to accept a request that I can handle so that the requester knows someone is willing to provide assistance.

**MVP Feature:** Request acceptance.

### 3.4. Coordinate Assistance

**US-06 — Communicate with the Other Student**

As a requester or helper, I want to communicate with the other student within the application so that we can clarify the request and coordinate where and how the assistance will take place.

**MVP Feature:** In-app communication.

**US-07 — Receive Relevant Notifications**

As a student who may be able to help, I want to receive notifications about relevant nearby requests so that I can discover assistance opportunities without constantly checking the application.

**MVP Feature:** Push notifications.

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

## 4. Evidence and Traceability

The current stories are derived from the proposed product direction and Business Canvas. They are not yet supported by completed user research findings.

| Evidence or Hypothesis | User Need | Requirement | Related User Stories | MVP Feature |
|---|---|---|---|---|
| Students may need immediate in-person assistance on campus. | Request help when needed. | Students can describe and submit a help request. | US-02 | Help request creation |
| Location may affect whether a student can provide assistance. | Find assistance within a practical distance. | Requests include location information and can be discovered nearby. | US-03, US-04 | Location-based request discovery |
| Existing methods may not connect requesters with available helpers quickly enough. | Discover and respond to relevant requests. | Helpers can find and accept requests. | US-04, US-05 | Request discovery and acceptance |
| Requesters and helpers need to coordinate the assistance. | Clarify details and arrangements. | Both parties can communicate within the application. | US-06 | In-app communication |
| Potential helpers may not continuously check the application. | Learn about relevant requests promptly. | The system sends relevant push notifications. | US-07 | Push notifications |
| Both parties need to understand the progress and outcome of a request. | Track and confirm assistance completion. | Request status can be updated and completion confirmed. | US-08, US-09 | Request status and completion confirmation |
| The proposed product uses reciprocal assistance. | Understand, earn, and spend reward points. | Users can view balances and points can be updated according to defined rules. | US-10, US-11, US-12 | Basic reward point system |
| The platform is intended for the HCMUT community. | Access a community-focused platform. | Students can sign in using their university email. | US-01 | HCMUT student email sign-in |

These mappings identify the assumptions behind each requirement. They should be updated when surveys, interviews, or product testing provide stronger evidence about actual user needs.

## 5. Validation Priorities

The following assumptions should receive particular attention during user research and MVP testing:

- Students experience relevant assistance needs often enough to justify a dedicated platform.
- Existing methods do not adequately address some of these needs.
- Students are willing to request or provide assistance to people they do not know.
- Location-based discovery and notifications make finding helpers easier.
- In-app communication is an acceptable way to coordinate assistance.
- Reward points encourage reciprocal participation without creating excessive complexity or opportunities for misuse.

The team should prioritize evidence from actual recent experiences over hypothetical statements about whether students would use FlashHelper.

## 6. Scope Notes

These stories describe the intended user value for the initial MVP. They do not specify the detailed screen behavior, navigation, error handling, or step-by-step interaction sequence.

Those details belong in the [Critical User Flows](https://github.com/FlashHelper/FlashHelper/wiki/Critical-User-Flows) page.

Features such as post-completion ratings, a helper leaderboard, continuous background GPS tracking, and expansion to other universities are not included in these MVP user stories because they are outside the current initial scope.