# github-copilot-skills

[日本語版 README](README.ja.md)

This repository manages custom skills for GitHub Copilot Chat.

## Purpose

- Version skill definitions
- Accumulate reusable workflows for teams and individuals
- Centralize conversion and operation rules

## Directory Structure

```text
.github/
  skills/
    markdown-to-textile-codeclass/
      SKILL.md
```

## Install And Use Skills

1. Copy the target skill directory into your project under `.github/skills/`.
2. Keep the directory name and the frontmatter `name` in `SKILL.md` identical.
3. Open the project in VS Code with Copilot Chat enabled.
4. Ask Copilot with phrases that match the skill `description`.

Example copy command:

```bash
mkdir -p /path/to/your-project/.github/skills
cp -R .github/skills/markdown-to-textile-codeclass /path/to/your-project/.github/skills/
```

### If You Want Personal Reuse

Important:

- Copilot skills are not loaded directly from the user profile prompt folder.
- Skills must be placed in each target project's `.github/skills/` directory.

A practical personal workflow:

1. Keep this repository as your personal skill catalog.
2. Copy only the skills you need when starting a new project.

Example:

```bash
mkdir -p /path/to/your-project/.github/skills
cp -R /path/to/github-copilot-skills/.github/skills/markdown-to-textile-codeclass /path/to/your-project/.github/skills/
```

Note:

- If you need always-on personal behavior from your profile, use user-level `prompt` or `instructions` files under `VSCODE_USER_PROMPTS_FOLDER`.

## Registered Skills

| Skill name                    | Path                                                    | Details                                                  |
| ----------------------------- | ------------------------------------------------------- | -------------------------------------------------------- |
| markdown-to-textile-codeclass | `.github/skills/markdown-to-textile-codeclass/SKILL.md` | `.github/skills/markdown-to-textile-codeclass/README.md` |

## Maintenance Policy

- One skill per directory
- Keep the skill name and directory name identical
- Include trigger keywords in `description`
- Update the README skill list when adding or changing skills

## TODO

- Add an installation script to copy selected skills into a target project (for example: `scripts/install-skill.sh`)
