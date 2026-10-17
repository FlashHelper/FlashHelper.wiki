The current product direction relies on several assumptions about students' needs, existing behavior, willingness to participate, and the value of location-based connections. These assumptions have not yet been validated and must be investigated before the team commits to a specific MVP scope.

## Key Assumptions

| Assumption | Why it matters | What happens if it is wrong? |
|---|---|---|
| HCMUT students experience immediate, in-person assistance needs on campus frequently enough to justify a dedicated solution. | The product must address a meaningful problem rather than an occasional inconvenience. | The team may need to narrow the problem to a specific scenario or reconsider the product direction. |
| Students experience difficulty finding suitable helpers through their existing methods, such as asking friends, messaging groups, or approaching nearby people. | FlashHelper needs to offer meaningful value beyond existing alternatives. | A dedicated application may add unnecessary friction without solving an important problem. |
| Students who need assistance are willing to request help from other students they do not already know. | The proposed service depends on interactions beyond existing social networks. | The team may need to limit the service to trusted communities or redesign the interaction model. |
| Enough students will be willing and available to respond to requests, including requests from people they do not know. | A connection service provides limited value if requests rarely receive responses. | The team may need a smaller, more focused use case or a different way to recruit and engage helpers. |
| Proximity is an important factor when choosing a helper for the relevant assistance scenarios. | Proximity is a potential differentiator and justification for location-aware functionality. | Location-based matching may not be necessary, and a simpler request-and-response workflow may be sufficient. |
| Students can use the service without unacceptable concerns about personal safety, privacy, or unwanted interactions. | The product involves interactions between students and may use location-related information. | The team may need stronger safeguards, reduced information exposure, or a narrower scope. |
| A dedicated mobile application offers enough convenience over existing channels or a web-based alternative to justify its development and adoption costs. | The project must justify its platform choice rather than assuming mobile is inherently better. | A web application or integration with existing channels may be more appropriate. |

## Most Important Uncertain Assumption


### *Assumption statement*

HCMUT students experience immediate, in-person assistance needs on campus frequently enough, and with sufficient difficulty using existing methods, that a dedicated solution could provide meaningful value.

### *Why this assumption is critical*

This assumption concerns the existence and significance of the underlying problem. If students rarely experience these situations, or if their existing methods already solve them adequately, the proposed application may not justify the effort required to develop, maintain, and adopt it.

Other assumptions, such as willingness to share location or the preferred matching mechanism, become relevant only after the team establishes that there is a meaningful problem worth solving.

### *Why it is uncertain*

The team has not yet established how frequently these situations occur, which scenarios are most important, or how much difficulty students experience when seeking assistance. These questions require evidence from target users rather than intuition alone.

### *How it can be tested*

The team should investigate recent, actual incidents through a survey and, where feasible, follow-up interviews with HCMUT students.

Questions should focus on:
- The most recent time a student needed in-person assistance on campus.
- The type of assistance needed and the context in which it occurred.
- How the student attempted to find help.
- Whether the student found help successfully and how long it took.
- What difficulties occurred and whether the situation remained unresolved.

The team should analyze the frequency and nature of reported incidents, the effectiveness of existing methods, and differences between user groups or assistance scenarios.

### *How the result could change the product decision*

- *Supporting evidence:* If meaningful assistance needs recur and existing methods have notable limitations, continue investigating which scenario should be prioritized for the MVP.
- *Contradictory evidence:* If these needs are rare or existing methods usually work well, reconsider the target problem, narrow the scope, or investigate a different direction.
- *Inconclusive evidence:* If the findings are insufficient or inconsistent, conduct more focused interviews or investigate a specific assistance scenario before committing to an MVP.

The team should define its evaluation criteria before collecting responses and avoid treating hypothetical interest in using FlashHelper as proof that the problem exists.