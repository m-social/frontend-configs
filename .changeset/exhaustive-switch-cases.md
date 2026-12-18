---
"@m-social/oxlint-config": minor
---

✨ add `@typescript-eslint/switch-exhaustiveness-check` to the TypeScript config: a `switch` over a union has to handle every member, and a `default` branch does not count, so a member added to the union (for example, a new value in a generated API contract) fails the lint instead of falling through to `default` unnoticed
