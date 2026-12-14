# PO · Prompt Optimizer

**Turns rough notes or dictation into three ready-to-use prompts. Refine the chosen one separately.**

Codex · 2026.12.14 · [Русский](README.md)

[Features](#features) · [Install](#install) · [Commands](#commands) · [FAQ](#faq)

<a name="features"></a>

## What it does

```text
$po Turn my notes into a prompt to compare two plans using my statements. Do not switch plans.
```

Three standalone prompts with guidance on which to use. The comparison itself does not run.

## Why use it

You might dictate “write the report” and then correct yourself: “just the outline for now.” PO keeps the latest goal, audience, numbers and constraints so you can refine the wording without repeating the context.

## How it works

1. Supply rough notes, dictation or a failed prompt.
2. Choose a precise brief for direct work, an expert brief for testing a claim, or an autonomous brief for a verifiable outcome.
3. Refine one option or paste it into your chosen model.

<a name="install"></a>

## Installation

Paste into Codex:

```text
Install the Codex skill from https://github.com/NGerasimoB/po, branch main.
Copy the root contents including resources, excluding .git, to $CODEX_HOME/skills/po/
(normally ~/.codex/skills/po/). Preserve local edits.
Check dependencies and skill discovery without running production tasks.
```

<details>
<summary><strong>Requirements</strong></summary>

Codex · Windows / macOS / Linux

Normal Codex use needs no additional keys or Python. The optional Hermes Telegram adapter requires separate setup, Python, MiniMax and Telegram credentials. Its --dry-run mode still calls the model.

</details>

<details>
<summary><strong>Manual setup</strong></summary>

Download and extract the [ZIP](https://github.com/NGerasimoB/po/archive/refs/heads/main.zip) or run:

```sh
git clone --depth 1 https://github.com/NGerasimoB/po.git
```

Copy the extracted contents without `.git` to `$CODEX_HOME/skills/po/`. Defaults: `~/.codex` or `%USERPROFILE%\.codex` on Windows. Check this path: `skills/po/SKILL.md`.

</details>

<details>
<summary><strong>Verification, updates and removal</strong></summary>

In a new chat type `$po` and check the skill picker. Save local edits and replace only this skill folder to update. To uninstall, remove it and start a new chat.

</details>

<a name="commands"></a>

## Commands

| Prompt | Result |
| :--- | :--- |
| `$po Shorten option two, keeping deadlines and format` | One revised prompt instead of three new drafts |
| `$po Why did the model write code instead of analyzing it?` | A diagnosis without running the underlying task |
| `$po Merge one and three without adding conditions` | One complete prompt |

<a name="faq"></a>

## FAQ

<details>
<summary><strong>Do I have to name a model?</strong></summary>

No. Name the target model or environment if relevant. You can also specify language and number of options.

</details>

<details>
<summary><strong>How do I run the task?</strong></summary>

Selecting an option chooses text. Explicitly ask to execute the second option to switch to execution.

</details>

<details>
<summary><strong>Change history</strong></summary>

2026.12.14 · First standalone publication of this package.

</details>

<details>
<summary><strong>Technical documentation</strong></summary>

- [SKILL.md](SKILL.md)
- [references/prompt-patterns.md](references/prompt-patterns.md)
- [references/scripted-po-delivery.md](references/scripted-po-delivery.md)
- [scripts/po_quick.py](scripts/po_quick.py)

</details>

<details>
<summary><strong>License and sources</strong></summary>

No package-wide license is specified.

</details>

---

Packaged by [NGerasimoB](https://github.com/NGerasimoB) · [Skill catalog](https://github.com/NGerasimoB#readme)
