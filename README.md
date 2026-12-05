# Roblox Developer for Antigravity

A general-purpose Antigravity Agent Skill for building, reviewing, debugging, testing, and optimizing Roblox experiences with Luau and Roblox Studio.

The skill instructions are written in English for consistency with technical documentation. By default, the assistant communicates with the user in Turkish.

## What it covers

- Roblox project inspection and architecture
- Luau scripting and reusable modules
- Client/server responsibilities and secure remotes
- DataStore and persistence patterns
- GUI, gameplay, interactions, and common systems
- Debugging, testing, performance, and production readiness
- Reusable templates and a server-authoritative shop starter kit

## Installation

Copy the `.agents/skills/roblox-developer/` directory into the root of your Antigravity workspace so the final path is:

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

Then reopen or refresh the Antigravity workspace. Ask Antigravity to use the `roblox-developer` skill for Roblox-related work.

For detailed Turkish setup instructions, see [KURULUM-TR.md](KURULUM-TR.md).

## Repository contents

- `.agents/skills/roblox-developer/SKILL.md`: main skill definition and workflow
- `.agents/skills/roblox-developer/references/`: focused engineering guidance
- `.agents/skills/roblox-developer/templates/`: reusable Luau templates
- `.agents/skills/roblox-developer/starter-kits/`: integrated example systems
- `SURUM-NOTLARI.md`: release notes

## Important notes

- The examples are starter templates, not drop-in guarantees. Review and adapt them to your game's architecture and test them in Roblox Studio before release.
- Never trust the client with authoritative currency, inventory, damage, purchases, permissions, or saved progression.
- Do not commit secrets, API keys, personal data, or private Roblox credentials.
- Studio playtesting is still required for runtime verification. A code review alone does not prove that a system works in-game.

## Version

Current package version: **3.0.0**

## Language

The skill's technical instructions are primarily English. User-facing communication defaults to Turkish.
