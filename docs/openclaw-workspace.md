# OpenClaw Workspace Notes

KnowieClaw is not only a collection of reusable skills. It is also a small OpenClaw workspace: the root-level markdown files are part of how the agent is initialized and steered.

OpenClaw's workspace documentation lists these files as standard workspace files: `AGENTS.md`, `SOUL.md`, `USER.md`, `IDENTITY.md`, `TOOLS.md`, `HEARTBEAT.md`, `BOOTSTRAP.md`, `memory/`, `MEMORY.md`, and `skills/`. The bootstrapping documentation also describes `BOOTSTRAP.md` as a first-run ritual that writes identity and preference files, then removes itself after initialization.

Useful references:

- OpenClaw Agent workspace: https://docs.openclaw.ai/concepts/agent-workspace
- OpenClaw Agent bootstrapping: https://docs.openclaw.ai/start/bootstrapping
- OpenClaw SOUL.md guide: https://docs.openclaw.ai/concepts/soul

## Files Kept In This Repository

| File | Role |
|---|---|
| `AGENTS.md` | Operating instructions, memory rules, workflow routing, and workspace-level boundaries. |
| `SOUL.md` | Persona, tone, default stance, and behavioral style. |
| `IDENTITY.md` | Agent name, identity, and communication style. |
| `USER.md` | Reusable user-profile template. Fill personal details only in a private local workspace. |
| `TOOLS.md` | Reusable local-tooling template. Real hostnames, device names, accounts, and endpoints belong in the private local copy. |
| `HEARTBEAT.md` | Default heartbeat behavior and proactive-work checklist. |
| `BOOTSTRAP.md` | Optional first-run bootstrap script. In a live workspace, it can be deleted after initialization. |
| `skills/` | Workspace-specific skills for academic reading, literature review, English learning, CLI tutoring, and review. |

## Files Not Kept Here

The following are intentionally excluded from Git:

- `memory/`
- `MEMORY.md`
- `.env` and `.env.*`
- `secrets/` and `private/`
- generated reports and temporary build outputs
- downloaded papers, raw sessions, and local runtime state

This keeps the repository useful as a recoverable OpenClaw workspace while avoiding the risky part of workspace backup: private memory, credentials, and one-off local artifacts.
