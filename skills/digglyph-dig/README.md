<p align="center">
  <img src="assets/glyph.svg" alt="Glyph, a mole in a field hat, looks over a ledge" width="220">
</p>

<h1 align="center">DigGlyph</h1>

<p align="center"><strong>Dig deeper than the diff.</strong></p>

A diff shows you which lines changed. It does not show you what the change means, or what it breaks three files away.

Meet Glyph. Give this mole a branch, and it digs through the code, the tests, and the ticket. It comes back with what it found, and you decide what to do with it.

## What you get

- 🧭 **The intent:** what the change makes the software do, in plain words.
- 🎫 **The ticket check:** what matches the ticket, what is missing, and what is extra.
- 🔎 **Issues with evidence:** each one is reproduced with a test, traced through the code, or marked as suspected.
- 🗺️ **A review guide:** where to start, which files to read next, and what to check in each one.

No issues is a good result too. Glyph never tells you to approve or reject a change. That part is yours.

## Install it

### Ask your agent

Copy this prompt into your agent:

```text
Install the DigGlyph skill from https://github.com/tapresle/agent-skills for me.

1. Ask me where to keep the repository, then clone it there.
2. Link the folder skills/digglyph-dig into your personal skills folder. If you
   do not know where that folder is, ask me. If you cannot use a link, copy the
   folder.
3. If a skill named digglyph-dig is already there, ask me before you replace it.
4. Tell me where you installed the skill and how to start it.

Do not run the skill yet.
```

### Install it yourself

1. Clone the repository:

   ```bash
   git clone https://github.com/tapresle/agent-skills.git
   cd agent-skills
   ```

2. Find the skills folder of your agent in its documentation. Put its path in the first line, then run both lines:

   ```bash
   SKILLS_FOLDER="/path/to/your/skills"
   ln -sn "$PWD/skills/digglyph-dig" "$SKILLS_FOLDER/digglyph-dig"
   ```

You can also copy the folder `skills/digglyph-dig` instead of a link. With a link, `git pull` updates the skill.

## Try it

Start your agent in the repository that you want to review, and name a branch:

```text
/digglyph-dig feature/SHOP-12-search
```

If your agent does not use slash commands, ask it to use the DigGlyph skill on that branch.

That is all you need. To choose the target branch or the ticket yourself, say so:

```text
/digglyph-dig feature/search into release/2.0, the ticket is SHOP-12
```

## A small example

A ticket asks for a customer directory that shows only active customers. It also says that order history exports stay the same. The diff looks small: four files, with one changed word in a shared function and a new page size. All tests pass.

Glyph digs, and part of the report can look like this:

> **Intent:** The directory shows only active customers.
>
> | Requirement | Result |
> | --- | --- |
> | Show only active customers by default | Match |
> | Let staff include inactive customers | Missing |
> | Keep order history exports the same | Broken |
> | Not in the ticket: the page size drops from 50 to 25 | Extra |
>
> **Issue, reproduced:** The history export loses the orders of inactive customers. `src/exports/history.js` uses the same shared function. A test for this passes before the change and fails after it.
>
> **Start here:** `src/customers/listCustomers.js`. Check each caller of this function.

The example is short and comes from one of the [test repositories](evals/README.md) of the skill.

## Before you use it

- **It runs code.** Glyph can install the packages of the project and run its tests in a temporary copy. The copy is not a sandbox, so use the skill only in projects that you trust. It is told to ask first when the author of a change is unknown.
- **Your source goes to the model provider of your agent.** Make sure that you can send it there.
- **It leaves your work alone.** Glyph is told never to edit, fetch, or switch branches in your repository.

## Good to know

**What do I need?** Git 2.45 or later, and an agent that supports skills. The branches must already be on your computer. When one is missing, Glyph gives you the command to fetch it.

**How does it find the target branch?** It uses the default branch of `origin`. Without one, it uses `main` or `master`, if only one of them exists. Otherwise, it asks.

**How does it find the ticket?** It looks for a key such as `SHOP-12`, or an issue number, in the branch name. Your agent needs access to the tracker. You can also paste the text of the ticket, or work without one.

**Which agents does it work with?** The instructions are for any agent, but the tests ran only with Claude Code. Two settings in `SKILL.md`, `argument-hint` and `disable-model-invocation`, are for Claude Code. Another agent can ignore them, and can then start the skill without a direct request.

**Can it be wrong?** Yes. Results can differ between runs, so each issue shows its evidence for you to check.

## Dig into the details

- [The skill](SKILL.md): the instructions that your agent follows.
- [The tests](evals/README.md): how the skill is tested, and the results so far.
- [The decisions](https://github.com/tapresle/agent-skills/blob/main/docs/decisions/features/digglyph-dig.md): why Glyph works this way.
