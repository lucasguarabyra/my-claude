<p align="center">
  <img src="assets/banner.svg" alt="my-claude: one shelf for the skills I create" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Claude-skills-e8a15b" alt="Claude skills">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-4c7a5f" alt="MIT license"></a>
</p>

# My Claude

This repository centralizes the custom skills I create for Claude, and later MCPs and similar tools.

A skill is a text file with instructions that Claude loads when the situation asks for it. Instead of explaining the same thing in every conversation, it is written once, reviewed, and reused. The ones shared here come from subjects I work with or study, such as productivity, academic writing and production engineering.

## The skills

| Skill | What it does | Status |
|---|---|---|
| [**adhd-mode**](skills/adhd-mode) | Acts as an external executive function. It helps you start, prioritize, estimate, plan and switch tasks when the brain does not cooperate. | Ready to use |
| [**usp-pg-abnt**](skills/usp-pg-abnt) | Academic writing for USP graduate work, following ABNT standards. | In progress |
| [**scientific-article-writing**](skills/scientific-article-writing) | Scientific article writing, focused on production engineering. | In progress |

## How to install

For Claude Code on macOS or Linux, run the command of the skill you want in the terminal. This one installs **adhd-mode**:

```bash
mkdir -p ~/.claude/skills/adhd-mode && curl -fsSL https://raw.githubusercontent.com/lucasguarabyra/my-claude/main/skills/adhd-mode/SKILL.md -o ~/.claude/skills/adhd-mode/SKILL.md
```

Then open a new session and type `/adhd-mode`. It is also possible to only describe what you need, and Claude should load the skill when it fits. To update a skill, run its command again.

In the Claude app, compress the skill folder as a ZIP file and upload it in the Skills area of the settings.

## How it is organized

Each skill has its own folder, so it can be read, copied or changed without depending on the others.

```
my-claude/
└── skills/
    └── adhd-mode/
        ├── SKILL.md         the instructions that Claude reads
        └── README.md        the explanation for people
```

## Use it, change it, share it

Before installing any skill, from here or from anywhere else, open its `SKILL.md` and read it. It is plain text, and it is good to know what Claude is being asked to do.

If something does not work for you, change it. If the change could help more people, open an issue or a pull request explaining what was happening and what got better.

## Author and license

Created by [Lucas Guarabyra](https://github.com/lucasguarabyra), digital product designer and master's student at the University of São Paulo, researching innovation, product development and AI.

Shared under the [MIT License](LICENSE).
