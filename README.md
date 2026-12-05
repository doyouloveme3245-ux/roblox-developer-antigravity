# Roblox Developer for Antigravity

[![Version](https://img.shields.io/badge/version-3.0.0-2563eb)](CHANGELOG.md)
[![Platform](https://img.shields.io/badge/platform-Roblox-111827)](https://www.roblox.com/)
[![Agent](https://img.shields.io/badge/agent-Google%20Antigravity-0f766e)](https://antigravity.google/)

**A practical, general-purpose Agent Skill for designing, building, reviewing, debugging, testing, and optimizing Roblox experiences with Luau.**

Roblox Developer gives Google Antigravity a structured engineering workflow and reusable technical references for Roblox projects across multiple genres. It emphasizes maintainable architecture, secure client-server communication, reliable data handling, focused implementation, and verification in Roblox Studio.

> Technical instructions are written in English. The default user-facing language is Turkish and can be changed to suit the user or project.

## Capabilities

| Area | Coverage |
|---|---|
| Project architecture | Project discovery, folder structure, modular design, service boundaries |
| Luau engineering | Readable, reusable, maintainable code and practical type annotations |
| Networking and security | Server authority, remote validation, rate limiting, exploit-resistant design |
| Data and persistence | DataStore patterns, schema validation, retries, safe data handling |
| Gameplay and UI | Common gameplay systems, interactions, interfaces, client controllers |
| Debugging and testing | Root-cause analysis, regression checks, test planning, Studio verification |
| Performance | Profiling mindset, memory and network awareness, scalable implementation |
| Delivery workflow | Requirements, implementation plans, incremental changes, handoff notes |

The skill is genre-agnostic and can support obby, simulator, tycoon, roleplay, horror, survival, adventure, racing, combat, social, and original Roblox experiences.

## What's included in v3.0.0

- A core `SKILL.md` defining the development workflow and engineering standards.
- Focused references for architecture, Luau patterns, security, persistence, UI/gameplay, Studio workflows, debugging, testing, performance, and release readiness.
- Reusable Luau templates for server services, RemoteEvent handling, DataStore workflows, ProximityPrompt interactions, GUI controllers, and TestService examples.
- An integrated **Server-Authoritative Shop** starter kit with server-side purchase validation and a client UI example.
- Installation guidance and release notes.

## Quick start

1. Download the package archive from the repository.
2. Extract the archive.
3. Copy the `.agents/` directory into the root of your Antigravity workspace.
4. Reopen or refresh the workspace so Antigravity can discover the skill.
5. Ask Antigravity to use `roblox-developer` for your Roblox development task.

Expected workspace structure:

```text
<your-project>/
└── .agents/
    └── skills/
        └── roblox-developer/
            ├── SKILL.md
            ├── references/
            ├── starter-kits/
            └── templates/
```

For detailed setup instructions, see [INSTALLATION.md](INSTALLATION.md).

## Engineering principles

1. **Inspect before editing.** Understand the existing project, conventions, dependencies, and constraints before making changes.
2. **Plan proportionately.** Choose the simplest architecture that meets the requirements without unnecessary complexity.
3. **Keep authority on the server.** Never trust client-provided values for currency, inventory, damage, purchases, permissions, or progression.
4. **Validate every boundary.** Treat remote calls, persisted data, and external inputs as untrusted.
5. **Build incrementally.** Prefer focused, reviewable changes over unrelated rewrites.
6. **Test and report honestly.** Distinguish code inspection from successful Studio playtesting and disclose anything not verified.
7. **Protect the project.** Avoid destructive edits, preserve existing behavior, and ask before publishing live changes or deleting valuable data.

## Important limitations

- The included code is a **starter kit**, not a universal drop-in production system. Review and adapt it to the target game's architecture.
- The sample shop is educational. It does not implement Robux purchases or persistent currency.
- The DataStore template is not a complete profile/session-locking solution. It should not be used alone for valuable inventories, trading, or multi-server session coordination.
- Runtime behavior must be verified in Roblox Studio. Source review alone does not prove that a feature works in-game.
- Roblox Studio MCP and other external tools must be configured separately. Installing this skill does not create those connections or grant additional permissions.
- Never commit API keys, credentials, private Roblox tokens, personal data, or other secrets.

## Version

Current package version: **3.0.0**. See [CHANGELOG.md](CHANGELOG.md) for release history.

## Contributors

- **[@doyouloveme3245-ux](https://github.com/doyouloveme3245-ux)** – Project Creator & Maintainer
- **Google Antigravity** – AI-Assisted Development
