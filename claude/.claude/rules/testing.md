---
paths:
  - "**/*_test.*"
  - "**/*.test.*"
  - "**/*.spec.*"
  - "**/test_*.py"
  - "**/__tests__/**"
  - "**/tests/**"
  - "**/spec/**"
---

# Tests

- Watch every test you add or change fail before you keep it. For a bug fix, run it
  against the code without the fix. For new code, break the line it covers (flip the
  condition, drop the call, return a wrong value), run the test, then undo the break. A
  test that stays green gets a stronger assertion or gets deleted.
- When you report the work, name the break each new test caught, or say why you could not
  make one.
- `~/.claude/agents/review-tests.md` lists the shapes of tests that cannot fail and of weak
  tests. Write none of them.
