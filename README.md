# Custom skills

Each skill fits in a single file.

| Skill | Use it for |
| --- | --- |
| [my-voice](my-voice/SKILL.md) | Emoji-free writing in Casual, Builder, and Professional registers |
| [ui-design-system](ui-design-system/SKILL.md) | Frontend work that follows the repo's design system, motion rules, and browser checks |
| [safe-dead-code-cleanup](safe-dead-code-cleanup/SKILL.md) | Knip-guided cleanup with dynamic-reference checks and a passing full E2E suite |
| [mcp-preflight](mcp-preflight/SKILL.md) | Engineering guidance, version-specific docs, and live verification |

## Use in any AI chat

Attach the relevant `SKILL.md` or paste its full contents into the chat. Then ask the AI to apply it to your task.

## Install in Codex or Claude Code

Clone this private repository to a location you control. Choose one destination per agent and copy or link the skill's folder. The examples use `my-voice`. Replace it with the name of the skill you want to install.

| Scope | Destination |
| --- | --- |
| Codex, all local projects | `~/.agents/skills/my-voice` |
| Codex, legacy or configured skills location | `~/.codex/skills/my-voice` if your client scans that directory |
| Codex, current project | `<project>/.agents/skills/my-voice` |
| Claude Code, all local projects | `~/.claude/skills/my-voice` |
| Claude Code, current project | `<project>/.claude/skills/my-voice` |

On macOS or Linux, run the following from the clone. Set `skill_root` to your chosen destination's parent. The project-level path should be relative to the target project, or an absolute path to that project's skills directory.

```sh
skill_root="$HOME/.agents/skills"
mkdir -p "$skill_root"
ln -s "$(pwd)/my-voice" "$skill_root/my-voice"
```

To make a standalone copy, run `cp -R ./my-voice "$skill_root/"` instead. For either method, choose a destination that does not already contain `my-voice`.

On Windows, run this from the clone in PowerShell. Set `$skillRoot` to the destination's parent. A junction keeps the skill linked to the local clone and works without symbolic-link privileges.

```powershell
$skillRoot = Join-Path $HOME '.agents/skills'
$skillPath = Join-Path $skillRoot 'my-voice'
$sourceSkill = (Resolve-Path -LiteralPath './my-voice').Path

if (Test-Path -LiteralPath $skillPath) {
    throw "A skill already exists at $skillPath."
}
New-Item -ItemType Directory -Path $skillRoot -Force | Out-Null
New-Item -ItemType Junction -Path $skillPath -Target $sourceSkill
```

For a standalone Windows copy, replace the last line with `Copy-Item -LiteralPath $sourceSkill -Destination $skillPath -Recurse`. Keep the clone at the same path when using a link. Pull updates in the clone, or copy the updated folder into each standalone installation.

Start a new session. Invoke `$my-voice` in Codex or `/my-voice` in Claude Code. A natural-language request works when the agent selects the skill, for example, "Draft a short follow-up in my voice asking whether the recipient had a chance to check the proposal."

Installation reference: [Codex skills](https://learn.chatgpt.com/docs/build-skills) and [Claude Code skills](https://code.claude.com/docs/en/skills).

## My voice source material

The rules and examples are based on separate samples of WhatsApp messages, user prompts, and sent mail. The repository contains adapted, anonymized examples. The original chats, logs, and email are kept at their sources.
