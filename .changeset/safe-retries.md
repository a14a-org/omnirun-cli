---
"@omnirun/cli": minor
---

Use `@omnirun/sdk` 0.7. The CLI no longer sends a command or a code run a second time when the connection to the server is lost or it answers 500, 502, 503 or 504; before, such a command could run twice. A lost answer is now reported as an error: check whether the command ran before you run it again. A blocking command waits for its own `--timeout` instead of 60 seconds. Needs Node.js 24.21 or newer.
