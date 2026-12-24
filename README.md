# Agent skills

Skills that I build and use with AI agents. Each one is a folder of instructions that teaches an agent to do one job well.

| Skill | What it does |
| --- | --- |
| [<img src="skills/digglyph-dig/assets/glyph.svg" alt="" width="48"><br>DigGlyph](skills/digglyph-dig/README.md) | Helps you understand a code change before you approve it. You get its intent, issues with evidence, and a guide for your own review. |

## Install a skill

The README of each skill has a prompt that you can give to your agent. The agent then installs the skill for you.

To install a skill yourself:

1. Clone this repository:

   ```bash
   git clone https://github.com/tapresle/agent-skills.git
   cd agent-skills
   ```

2. Find the skills folder of your agent in its documentation. Put its path and the name of the skill in the first two lines, then run all three:

   ```bash
   SKILLS_FOLDER="/path/to/your/skills"
   SKILL="digglyph-dig"
   ln -sn "$PWD/skills/$SKILL" "$SKILLS_FOLDER/$SKILL"
   ```

You can also copy the skill folder instead of a link. With a link, `git pull` updates the skill.

Read the README of a skill before you use it. It says what the skill can run, read, and send.

## Work on the skills

Start with the [project guide](AGENTS.md). The [decision records](docs/decisions/features/) explain why each skill works as it does.
