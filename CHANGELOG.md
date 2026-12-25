# @omnirun/cli

## 0.8.0

### Minor Changes

- 61876f6: Use `@omnirun/sdk` 0.7. The CLI no longer sends a command or a code run a second time when the connection to the server is lost or it answers 500, 502, 503 or 504; before, such a command could run twice. A lost answer is now reported as an error: check whether the command ran before you run it again. A blocking command waits for its own `--timeout` instead of 60 seconds. Needs Node.js 24.21 or newer.

## 0.7.1

### Patch Changes

- 1753b3e: Fix beamup preview/gateway URLs leaking the legacy claudebox.io domain by passing the OmniRun preview domain into every beamup Sandbox.create call, redact OAuth credential material from the Claude beamup flow output, and correct the README local-dev install steps and a malformed LLM model id.

## 0.7.0

### Minor Changes

- 168d0dd: Add `omni llm` command group with chat, models, and usage subcommands for the LLM proxy.

## 0.6.0

### Minor Changes

- bd69660: Add sandbox history command and sandbox info fallback to historical records

## 0.5.3

### Patch Changes

- 4303f14: Fix sandbox info showing undefined for sandboxId and templateId

## 0.5.2

### Patch Changes

- db756b0: Fix e2ee defaulting to true which broke sandbox creation after SDK 0.3.1 update

## 0.5.1

### Patch Changes

- 692bd4d: Bump @omnirun/sdk dependency to >=0.3.1 to include exposures module

## 0.5.0

### Minor Changes

- 21eea4e: Add preview URL commands (expose, exposures, close, refresh-exposure) and --expose flag on beamup commands

## 0.4.1

### Patch Changes

- e3d63d9: feat: guided OpenClaw setup when no local state exists. Prompts for API keys with masked input, generates minimal config on the sandbox, and auto-generates a gateway auth token.

## 0.4.0

### Minor Changes

- 224c429: Add `omni beamup codex` and `omni beamup gemini` commands for launching OpenAI Codex CLI and Google Gemini CLI in E2EE sandboxes with automatic credential transfer
- 6755ae9: feat: add `omni beamup openclaw` and `--permanent` flag for all beamup commands

  - `omni beamup openclaw`: Launch OpenClaw in an E2EE sandbox with full state directory transfer via `files.write()`. Permanent by default (timeout=0).
  - `--permanent` flag on `beamup claude`, `beamup codex`, `beamup gemini`: Creates sandboxes that never auto-expire.
  - Timeout precedence: `--timeout` > `--permanent` > command default.
  - Non-TTY mode for openclaw prints gateway URL via `getHost(4767)`.
  - Refactored CLI to export `createProgram()` for DI-based testing.

## 0.3.3

### Patch Changes

- bfee67a: Fix credential transfer: read OAuth tokens from macOS Keychain, use CLAUDE_CONFIG_DIR for sandbox auth

## 0.3.2

### Patch Changes

- 13830b0: Use pre-baked coder user instead of runtime useradd in sandbox

## 0.3.1

### Patch Changes

- 5e6988f: Run Claude Code as non-root user in sandbox to fix permission restrictions

## 0.3.0

### Minor Changes

- d971908: Add `omni beamup claude` command to launch Claude Code in an E2EE sandbox with automatic credential transfer

## 0.2.0

### Minor Changes

- Replace manual API key entry with email-based OTP authentication in `omni auth init`
