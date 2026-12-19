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

In Claude Code, add this repository once:

```
/plugin marketplace add lucasguarabyra/my-claude
```

Then install the skill you want:

```
/plugin install adhd-mode@my-claude
```

After that, there is no command to memorize. Describe what you need, and Claude should load the skill when it fits.

<details>
<summary><b>Without the plugin system</b></summary>

<br>

Copy the skill folder to your personal skills directory:

```bash
git clone https://github.com/lucasguarabyra/my-claude.git
mkdir -p ~/.claude/skills
cp -R my-claude/skills/adhd-mode ~/.claude/skills/
```

In the Claude app, compress the skill folder as a ZIP file and upload it in the Skills area of the settings.

</details>

## How it is organized

Each skill has its own folder, so it can be read, copied or changed without depending on the others.

```
my-claude/
├── .claude-plugin/
│   └── marketplace.json     the list of skills that can be installed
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
