# Working on agent skills

This repository holds agent skills. Each skill is a folder that an AI agent can load. This file extends the baseline of the developer at `~/.claude/AGENTS.md`. If you do not have that baseline, follow this file.

## Layout

- `skills/<name>/SKILL.md`: the instructions that the agent loads. The folder name and the `name` field are the same.
- `skills/<name>/README.md`: the page for people. It says what the skill does, how to install it with any agent, and what to know before use. It includes a prompt that asks an agent to install the skill.
- `skills/<name>/assets/`: images for the README.
- `skills/<name>/evals/`: the test guide and the test scripts.
- `docs/decisions/`: why each skill works as it does.

A skill folder works on its own. Do not link from a skill to a file in another skill.

## Add or change a skill

1. Write the story: the goal, the acceptance criteria, and the non-goals. Stories are GitHub issues, or are agreed in chat.
2. Write a short plan. Wait until the developer agrees and says to start.
3. Work on a branch from `main`: `feature/<id-or-slug>`, `bugfix/<id-or-slug>`, or `spike/<id-or-slug>`. Never merge a spike.
4. Run a request without the change first, and record what fails. Then change the skill, and run the request again.
5. Add a new skill to the table in `README.md`.
6. Get a review from someone, or from a fresh agent, that did not build the change.
7. Open a pull request. The developer approves each merge.

Ask before you add a dependency, delete files or data, or widen what a skill can do on the computer of its user.

## Write a skill

- Prefer an instruction in `SKILL.md` to a script. Add a script only for work that must give the same result each time.
- Keep an instruction only when a test run without it gives a worse result.
- Write instructions for any agent. When a feature belongs to one agent, say so in the README of the skill.
- Say in the README what the skill can run, read, and send. Say which agents you tested.

## Tools

The repository has no packages, no build, and no lint command. Scripts are shell scripts that need only standard command-line tools. When a skill needs more, its README says so.

## Test a skill

Follow the test guide in the `evals` folder of the skill. Use synthetic repositories and synthetic data only. Do not run fresh agents, servers, databases, or slow tests unless the developer asks for them.

Cover the cases that work and the cases that must fail. Never weaken a test to get a pass. Report what you did not test.

## Code and prose

- Write small functions with one clear job, descriptive names, and simple control flow.
- Write no comments in code. Use a better name, a function, or a test. Record a decision that the code cannot show in `docs/decisions/`. Keep only tool directives, such as the `#!` line of a script, license headers, and version labels after a pinned SHA or digest. No tool checks this rule, so check it in each review.
- Write prose in short sentences and simple words. Use active voice, sentence case for headings, and descriptive link text. Never use en dashes or em dashes.
- Never put secrets or personal data in files, commits, issues, or pull requests.
- Start a commit subject with the issue key, if there is one, and use the imperative. Do not add AI attribution to commits, issues, or pull requests.

## Decision records

A skill with decisions has one file in `docs/decisions/features/`. Its parts are in this order. Omit an empty part.

1. `## Notes`: explain current code that is not obvious. Name the file and the function. Update the note with the code.
2. `## Decisions`: give each decision a `###` heading that names the question, not the answer. State the decision, the options, and why. Edit the entry in place when the decision changes. Do not change its heading, because links use it.
3. `## Changes`: add one dated line, oldest first, when you add, change, or reverse a decision. Example: `- 2026-12-23: Added "Git access".`

Record a short decision that fits no skill in `docs/decisions/log.md`, as `YYYYMMDD: Decision. Why.` Propose new and changed decisions to the developer before you add them.

## Overrides

This section lists each rule that this repository relaxes from the baseline of the developer.

- **Baseline rule "Add `CLAUDE.md`" (section 13):** This repository has no `CLAUDE.md`. The skills and the guide are for any agent.
- **Baseline rule "A comment check enforces the ban" (section 5):** This repository has no comment check. It holds Markdown and a few shell scripts, so a check does not justify a package setup.
