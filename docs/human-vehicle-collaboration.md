# Human–Vehicle Collaboration and AI Interaction

## 1. Purpose

An AIDV should help people understand the vehicle, make better decisions and complete tasks with less effort. It must not hide system limits, manipulate the driver, silently change important settings or shift responsibility through ambiguous automation.

Human-centred design is part of the system architecture: identity, permissions, consent, communication, confirmation, override, accessibility and handover all require defined interfaces.

## 2. Human roles and needs

| Human role | Main need | Typical AIDV support | Guardrail |
|---|---|---|---|
| Driver | Situation awareness, safe assistance, minimal distraction | Risk alerts, route/energy advice, vehicle-state explanation | Do not create visual/manual workload or imply automation beyond its ODD |
| Passenger | Comfort, accessibility, journey context | Cabin assistance, entertainment, translation, accessibility | Separate passenger permissions from driving authority |
| Fleet operator | Availability, energy and maintenance planning | Fleet health, charging and route recommendations | Data access and remote actions governed by enterprise policy |
| Technician | Faster fault isolation and repair evidence | DTC correlation, guided tests, service history summary | Recommendations are not proof; technician validates repair |
| Remote support | Help resolve a user problem | Diagnostics summary and approved remote workflows | Strong authentication, limited permissions, consent and audit |
| Emergency responder | Clear vehicle status and rescue-relevant information | Approved emergency information interface | Strict data minimisation and market-specific rules |

## 3. Interaction modes

- **Inform:** present current status and source-aware facts.
- **Explain:** describe why a warning, recommendation or system transition occurred.
- **Recommend:** offer a choice with benefits, trade-offs and uncertainty.
- **Confirm:** request explicit consent for sensitive or consequential actions.
- **Assist:** perform a bounded task through an approved capability.
- **Escalate:** request human help or transfer control when the system cannot safely proceed.
- **Hand over:** communicate system capability, limits, urgency and the action expected of the human.
- **Recover:** show what the system did after an error, timeout or cancellation.

## 4. Human interaction architecture

~~~mermaid
flowchart TB
  H[Driver / passenger / operator / technician]
  ID[Identity, role and consent]
  INT[Intent understanding]
  UX[HMI policy: distraction, accessibility, urgency]
  EX[Explanation and uncertainty]
  CONF[Confirmation / override / cancel]
  ORCH[Task orchestration]
  GOV[Vehicle policy and safety authority]
  SVC[Approved vehicle service]
  FB[Outcome and post-condition feedback]
  H <--> ID
  ID --> INT --> UX
  UX <--> EX
  UX <--> CONF
  CONF --> ORCH --> GOV --> SVC --> FB
  FB --> EX
  GOV -->|reject / defer / safe fallback| EX
~~~

## 5. Consent and confirmation design

Separate the following concepts:

- **Preference:** a user-selected default, such as preferred cabin temperature.
- **Consent:** permission to use data or perform an identified operation.
- **Confirmation:** approval of one specific consequential action.
- **Override:** a human action that changes or cancels an active system behaviour where the system design permits it.
- **Takeover:** a formally defined transition of driving responsibility, applicable only to the automation concept and ODD.

Do not treat a stored preference as blanket consent for data sharing, payment, remote access or vehicle movement.

## 6. Driver attention and automated driving

AIDV must not assume that a human can instantly resume control. For any automated-driving or driver-assistance feature, the vehicle programme must define:
- Intended automation level and operational design domain.
- Driver monitoring assumptions and limitations.
- Attention demand and permissible HMI interactions.
- Transition demand and minimum risk manoeuvre strategy where applicable.
- Clear mode indication and state transitions.
- Driver override behaviour and priority.
- Human factors validation and misuse cases.

Use the relevant SAE taxonomy and applicable regional rules for automation claims. Do not market assistance as self-driving when the feature does not provide that capability.

## 7. Conversational AI boundaries

A language model may:
- Interpret an ordinary-language request into a structured intent.
- Ask clarifying questions.
- Explain vehicle status using approved read-only data.
- Summarise an authorised diagnostic or service result.
- Coordinate low-risk, allowlisted tasks.

A language model must not:
- Bypass the capability registry or vehicle policy.
- Generate raw actuator commands.
- Change its own privilege level.
- treat untrusted external content as vehicle policy.
- Invent a completed action when the service did not acknowledge it.
- replace an approved takeover or emergency warning mechanism.

## 8. Human-centred performance measures

Measure task success, comprehension, glance/distraction demand, response time, false-alert burden, confirmation abandonment, override rate, inappropriate reliance, accessibility, language robustness, trust calibration and user-reported usefulness.

More automation is not automatically better. The objective is appropriate reliance: people understand when the system is useful, uncertain, unavailable or asking them to act.
