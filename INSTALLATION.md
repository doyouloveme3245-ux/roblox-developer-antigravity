# Installation Guide

This guide explains how to install the `roblox-developer` Agent Skill in a Google Antigravity workspace.

## Requirements

- Google Antigravity with Agent Skills support.
- A Roblox project or workspace where you want to use the skill.
- Access to the repository package archive.

## Install the skill

1. Download the v3.0.0 package archive from the repository.
2. Extract the archive. On Windows, 7-Zip can open `.tar.xz` files.
3. Locate the `.agents/` directory inside the extracted `roblox-developer-github/` folder.
4. Copy `.agents/` into the root of your Antigravity workspace. Merge with an existing `.agents/` directory if one is already present; do not overwrite unrelated skills.
5. Reopen or refresh the workspace so Antigravity can discover the skill.
6. Ask Antigravity to use `roblox-developer` when working on Roblox tasks.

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

## Verify installation

Open the workspace and confirm that Antigravity can discover the `roblox-developer` skill. Give it a small Roblox task and check that it follows the skill's inspect-plan-implement-validate workflow.

If the skill is not detected:

- Confirm that `SKILL.md` is located at `.agents/skills/roblox-developer/SKILL.md`.
- Confirm that the YAML frontmatter at the top of `SKILL.md` is intact.
- Refresh or reopen the workspace.
- Check the current Antigravity Skills documentation for version-specific behavior: https://antigravity.google/docs/skills

## Starter kit notes

The `ServerAuthoritativeShop` example includes a documented Roblox instance hierarchy and source files for the server and client. Follow the starter kit's own `README.md` to create the required instances and place each script in the correct service.

The included examples are learning and starting points. Adapt them to the target game and test them in Roblox Studio before publishing.

## External tooling

The skill provides instructions and reference material. It does not install Roblox Studio, configure a Studio MCP server, grant Roblox permissions, or publish a game. Configure external tools separately and review their permissions before use.
