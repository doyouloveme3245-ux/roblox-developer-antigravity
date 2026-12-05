# Roblox Developer for Antigravity

[![Version](https://img.shields.io/badge/version-3.0.0-2f6feb)](SURUM-NOTLARI.md)

A general-purpose Agent Skill for **Google Antigravity** that helps plan, build, review, debug, test, and optimize Roblox experiences with Luau and Roblox Studio.

The skill's technical instructions are written in English. Its default user-facing communication language is Turkish.

## What is included in v3.0.0?

- **Core skill definition** for end-to-end Roblox development workflows.
- **Engineering references** covering project architecture, Luau patterns, client-server security, persistence, UI/gameplay, Studio workflows, debugging, testing, performance, and production readiness.
- **Reusable Luau templates** for server services, secure RemoteEvent handling, DataStore patterns, GUI controllers, ProximityPrompt interactions, and TestService examples.
- **Server-authoritative shop starter kit** demonstrating server-side purchase validation and client-facing UI.
- **Turkish installation guide** and release notes.

## Download

Download the complete package:

**[roblox-developer-antigravity-skill-v3.0.0.tar.xz](roblox-developer-antigravity-skill-v3.0.0.tar.xz)**

The archive contains the full `.agents/skills/roblox-developer/` skill directory and supporting documentation.

## Installation

1. Download and extract the TAR.XZ archive (7-Zip supports this format on Windows).
2. Open the extracted `roblox-developer-github/` folder.
3. Copy its `.agents/` directory into the root of your Antigravity workspace.
4. Reopen or refresh the workspace so Antigravity can discover the skill.
5. Ask Antigravity to use `roblox-developer` for Roblox-related work.

The final workspace structure should look like this:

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

For the detailed Turkish guide, see **[KURULUM-TR.md](KURULUM-TR.md)**.

## Design principles

The skill is intended to work across Roblox genres, including obby, simulator, tycoon, roleplay, horror, survival, adventure, racing, combat, and original experiences.

Its workflow emphasizes:

1. Inspect the existing project before changing it.
2. Clarify requirements and identify relevant constraints.
3. Propose a practical architecture and implementation plan.
4. Build maintainable Luau code with clear client/server boundaries.
5. Validate remote requests and keep authoritative game state on the server.
6. Test changes, investigate failures, and report limitations honestly.
7. Avoid unrelated rewrites and preserve existing project behavior.

## Important safety and quality notes

- The included code is a **starter kit**, not a universal drop-in production system. Review and adapt it to the target game's architecture.
- Never trust the client with authoritative currency, inventory, damage, purchases, permissions, or saved progression.
- The sample shop is a demonstration. It does not implement Robux purchases or persistent currency.
- The DataStore template is not a complete profile/session-locking solution. Do not rely on it alone for valuable inventories, trading, or multi-server session coordination.
- Runtime behavior must be tested in Roblox Studio. Reviewing source code does not prove that a feature works in-game.
- A Studio MCP connection or other external tooling is separate from this skill and must be configured independently.
- Never commit secrets, API keys, personal data, or private Roblox credentials.

## Repository layout

```text
roblox-developer-antigravity/
├── KURULUM-TR.md
├── SURUM-NOTLARI.md
└── roblox-developer-antigravity-skill-v3.0.0.tar.xz
    └── roblox-developer-github/
        └── .agents/skills/roblox-developer/
```

## Version

Current package version: **3.0.0**

See [SURUM-NOTLARI.md](SURUM-NOTLARI.md) for the release history.
