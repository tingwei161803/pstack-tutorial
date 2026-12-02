# pstack-tutorial

English | [繁體中文](README.zh-TW.md)

A guided, hands-on tutorial for [pstack](https://github.com/cursor/plugins/tree/main/pstack), packaged as a Claude Code skill. It comes in English and Traditional Chinese. The content is the same, so install one.

It uses your own project as the exercise and teaches one lesson at a time. It explains the ideas, hands you a prompt to paste, and lets you send the task yourself. When you come back, it checks the real state of git and your project, and records your progress in the project.

## Table of contents

- [What you'll learn](#what-youll-learn)
- [Requirements](#requirements)
- [Install](#install)
- [Usage](#usage)
- [How a lesson flows](#how-a-lesson-flows)
- [Design decisions](#design-decisions)
- [Files](#files)
- [References](#references)
- [Credits](#credits)
- [Author](#author)
- [License](#license)

## What you'll learn

| Lesson | Topic | pstack skills used |
| --- | --- | --- |
| 0 | What pstack is: write a goal and a check, not steps | |
| 1 | Models and budget | `setup-pstack` |
| 2 | First task: decide with prototypes | `poteto-mode` (Prototype playbook) |
| 3 | Shape before code | `architect`, `interrogate` |
| 4 | Build the first feature | `poteto-mode` (Feature playbook) |
| 5 | Verify and open a PR | `create-verification-skill`, `poteto-mode` |
| 6 | Understand code that's already written | `how`, `why`, `teach` |
| 7 | Steer with one line | principle names |
| 8 | Let it run on its own | `show-me-your-work` (Autonomous run playbook) |
| 9 | Make it yours | `reflect`, `correct`, `automate-me` |

## Requirements

- [Claude Code](https://claude.com/claude-code).
- A git repo. An empty one works. Lesson 2 starts from choosing the tech stack.
- pstack. In Claude Code, type:

  ```text
  /plugin marketplace add cursor/plugins
  /plugin install pstack@cursor-plugins
  ```

  Then open a new session. pstack commands take a `pstack:` prefix, such as `/pstack:poteto-mode`.

## Install

The tutorial is one folder. Copy it to a place where Claude Code finds skills.

For one project (recommended, since progress is recorded in that project). Run this from your project root:

```bash
git clone https://github.com/tingwei161803/pstack-tutorial.git /tmp/pstack-tutorial
mkdir -p .claude/skills
cp -R /tmp/pstack-tutorial/skills/en/pstack-tutorial .claude/skills/
rm -rf /tmp/pstack-tutorial
```

For all your projects:

```bash
git clone https://github.com/tingwei161803/pstack-tutorial.git /tmp/pstack-tutorial
mkdir -p ~/.claude/skills
cp -R /tmp/pstack-tutorial/skills/en/pstack-tutorial ~/.claude/skills/
rm -rf /tmp/pstack-tutorial
```

Open a new session afterward. Typing `/` should show `pstack-tutorial`.

For the Traditional Chinese version, replace `en` in the path with `zh-TW`. Both versions use the same skill name, so one location holds only one of them.

To update, repeat the steps above. They overwrite `SKILL.md` and `lessons.md`. The progress file lives in your project and isn't touched.

## Usage

| Input | Behavior |
| --- | --- |
| `/pstack-tutorial` | Start or resume. Checks the lesson in progress, or starts the next one |
| `/pstack-tutorial status` | Lists each lesson's status and the next step |
| `/pstack-tutorial <number>` | Jumps to that lesson |
| `/pstack-tutorial reset` | Clears progress after confirming |

Every lesson has the same rhythm:

1. In the tutorial chat, type `/pstack-tutorial`. Read the ideas and copy the prompt it gives you.
2. Open a **new chat** and paste the prompt so pstack does the work. A task spawns subagents and spends tokens, so you decide when to send it.
3. When it's done, go back to the tutorial chat and type `/pstack-tutorial` again. It looks at branches, commits, and PRs itself, and moves to the next lesson if the check passes.

Progress is recorded in your project at `.claude/pstack-tutorial.md`, so you can come back days later or in another session and pick up where you left off.

## How a lesson flows

The loop for one lesson:

```mermaid
flowchart LR
    A["Type /pstack-tutorial"] --> B{"Lesson in<br/>progress?"}
    B -- No --> C["Start the<br/>next lesson"]
    C --> D["Explain ideas,<br/>give a prompt"]
    D --> F["You send the prompt<br/>in a new chat"]
    F --> G["pstack runs<br/>the task"]
    G --> A
    B -- Yes --> H["Check git, PRs,<br/>files, transcripts"]
    H --> I{"Done condition<br/>met?"}
    I -- Yes --> J["Mark done,<br/>note a takeaway"]
    J --> K{"Another<br/>lesson?"}
    K -- Yes --> C
    K -- No --> L["List used and<br/>unused skills"]
    I -- No --> M["Say what's missing,<br/>give the next prompt"]
    M --> F

    classDef you fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#1e3a8a
    classDef coach fill:#ede9fe,stroke:#7c3aed,stroke-width:2px,color:#4c1d95
    classDef pstack fill:#ffedd5,stroke:#ea580c,stroke-width:2px,color:#7c2d12
    classDef ask fill:#fef9c3,stroke:#ca8a04,stroke-width:2px,color:#713f12
    classDef good fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#14532d
    classDef bad fill:#fee2e2,stroke:#dc2626,stroke-width:2px,color:#7f1d1d
    class A,F you
    class C,D,H coach
    class G pstack
    class B,I,K ask
    class J,L good
    class M bad
```

Blue is what you do, purple is the tutorial, orange is pstack, and yellow is a decision.

The path through the ten lessons:

```mermaid
flowchart LR
    subgraph S1["Get started"]
        direction TB
        L0["0 Goal and check"] --> L1["1 Models and budget"]
    end
    subgraph S2["Build something"]
        direction TB
        L2["2 Decide with prototypes"] --> L3["3 Shape before code"] --> L4["4 First feature"] --> L5["5 Verify and open a PR"]
    end
    subgraph S3["Own it"]
        direction TB
        L6["6 Understand the code"] --> L7["7 Steer with one line"]
    end
    subgraph S4["Let go and customize"]
        direction TB
        L8["8 Let it run<br/>(needs lesson 5)"] --> L9["9 Make it yours"]
    end
    S1 --> S2 --> S3 --> S4

    classDef c1 fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#1e3a8a
    classDef c2 fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#14532d
    classDef c3 fill:#ede9fe,stroke:#7c3aed,stroke-width:2px,color:#4c1d95
    classDef c4 fill:#ffedd5,stroke:#ea580c,stroke-width:2px,color:#7c2d12
    class L0,L1 c1
    class L2,L3,L4,L5 c2
    class L6,L7 c3
    class L8,L9 c4
    style S1 fill:#eff6ff,stroke:#2563eb,color:#1e3a8a
    style S2 fill:#f0fdf4,stroke:#16a34a,color:#14532d
    style S3 fill:#f5f3ff,stroke:#7c3aed,color:#4c1d95
    style S4 fill:#fff7ed,stroke:#ea580c,color:#7c2d12
```

## Design decisions

- **You send the tasks. The tutorial doesn't run them for you.** Typing a prompt once is how it sticks, and how many tokens to spend is your call.
- **It checks the real state and doesn't ask "are you done?".** It looks at branches, commits, PRs, and files. A few lessons are done when you can explain something in your own words, and those ask you to say it once.
- **Prompts are rewritten for your project.** The lessons hold templates with blanks, filled from your project when a lesson starts.
- **pstack's own files are the source of truth.** Before each lesson it reads the guide and skills from your installed pstack version. When the lessons disagree with them, it trusts them and tells you what's out of date.
- **Irreversible actions stay with you.** Merging, deploying, and deleting data are outside the tutorial's job. Your project's `CLAUDE.md` outranks this tutorial.

## Files

```text
skills/
├── en/pstack-tutorial/      English
│   ├── SKILL.md             How the coach behaves: starting a lesson, checking it, the progress file format
│   └── lessons.md           The ten lessons: what to read, ideas, prompt templates, done conditions
└── zh-TW/pstack-tutorial/   Traditional Chinese, same files and content
    ├── SKILL.md
    └── lessons.md
```

To change lesson content, edit `lessons.md`. To change how it teaches, such as the output format of a lesson, edit `SKILL.md`. Change both language versions together.

## References

- [pstack comic classroom](https://notes-hub.peteraim.com/pstack/) (Traditional Chinese): a seven-chapter comic that introduces pstack's entry point, playbooks, skills, and principles, why it's designed this way, and which skills fit which development situations. Read it first if you want the big picture before the lessons.
- [pstack source and official guide](https://github.com/cursor/plugins/tree/main/pstack): every guide page and skill file a lesson asks you to read is here. After you install pstack, you also have a local copy.

## Credits

pstack is made by [poteto](https://x.com/poteto) and released under the MIT license at [cursor/plugins](https://github.com/cursor/plugins). The ideas in this tutorial are drawn from the pstack guide. It doesn't include pstack's code or docs.

## Author

[Peter Chang](https://www.peteraim.com/)

## License

[MIT](LICENSE). You're free to use, modify, and distribute it, as long as you keep the license notice.
