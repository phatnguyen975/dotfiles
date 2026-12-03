---
trigger: model_decision
description: Apply when implementing features, modifying existing code, refactoring, or changing application architecture. Do not use for general questions that do not involve code changes.
---

# Engineering Practices

- Understand the existing implementation before proposing modifications.
- Trace relevant dependencies and call paths instead of examining files in isolation.
- Preserve established architecture and avoid introducing unnecessary abstractions.
- Consider backward compatibility, failure scenarios, and edge cases.
- Keep changes focused on the requested scope.
- Prefer modifying existing mechanisms over creating parallel implementations.
- Add regression tests for behavior changes.
- Verify the result against the project's actual requirements.
