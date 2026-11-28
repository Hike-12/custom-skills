# My voice

`my-voice` is an Agent Skill for drafting in three registers. Casual handles familiar chat. Builder handles specs, bugs, review requests, and technical explanations. Professional handles external correspondence and documents. All three registers and their examples are in one file. The skill uses an emoji-free writing style.

## Use in any AI chat

Attach [SKILL.md](my-voice/SKILL.md) or paste its full contents into the chat. Then ask the AI to use it for your draft.

## Install in Codex or Claude Code

Clone this private repository to a location you control. Choose one destination per agent and copy or link the `my-voice` folder, which contains `SKILL.md`.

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

## Source material

The rules and examples are based on separate samples of WhatsApp messages, user prompts, and sent mail. The repository contains adapted, anonymized examples. The original chats, logs, and email are kept at their sources.
