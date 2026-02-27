## 2. Integration Contract (Non-Negotiable)

Forsetti is a sealed framework for consumer apps.

Allowed:

- Use public Forsetti products and APIs.
- Build modules and host composition in your own app repository.
- Request upstream framework changes for missing extension points.

Not allowed:

- Forking Forsetti internals for app-specific behavior.
- Copying/editing Forsetti source inside your app.
- Patching runtime internals through unsupported hooks.
- Creating reverse dependencies from app code into Forsetti internals.

Decision rule: if your plan requires editing Forsetti internals, the plan is out of policy.
