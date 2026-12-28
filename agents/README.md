# Bounded Vehicle Agents

Agents coordinate tasks through registered, typed capabilities. They are not privileged control authorities.

Required design:
- Identity and least-privilege access.
- Capability registry and policy version.
- Typed input/output contracts.
- Separate read-only and state-changing operations.
- Timeouts, cancellation, idempotency and rate limits.
- Independent validation at the receiving vehicle service.
- Explicit confirmation for sensitive actions.
- Auditable partial failure and recovery.
- No direct shell, unrestricted network, raw ECU memory or arbitrary actuator access.
