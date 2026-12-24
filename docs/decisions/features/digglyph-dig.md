# DigGlyph

## Decisions

### Form of the product

DigGlyph is an agent skill. It states the intent of a change, compares it with the ticket, finds issues with evidence, and guides the manual review.

#### Options

- **An agent skill.** It can explain what a change means. It works in any language, and you can ask it questions. It needs AI, and its results can differ between runs.
- **A local web application.** It worked offline and gave repeatable results. Compiler-based analyzers found the callers. It showed evidence, but the reviewer had to work out what the evidence means.

#### Why

The application did not give the developer what they wanted from a review. The explanation of a change matters more than offline use and repeatable results. The earlier DigGlyph repository, which is private, keeps the application, in case the skill needs its analyzers later.

### Source sent to the model provider

The skill can send source to the model provider of the agent that runs it. It sends source nowhere else. The person who runs it makes sure that this is permitted for the project.

#### Options

- **Permit the model provider only.** An agent cannot review code that it does not read.
- **Send no source.** The application followed this rule. It makes a skill impossible.

#### Why

The skill cannot work without this. The limit keeps source away from all other services.

### Execution of project code

The skill can run the build and tests of a project that you know, in a temporary copy of a pinned commit. To run the skill is the approval. It asks first when the author of the change is unknown, for example for a pull request from a fork. It does not use live services, real databases, or `.env` files.

#### Options

- **Run tests in a known project.** A test that fails is strong evidence for an issue.
- **Never run project code.** This is safer, but no issue can be reproduced.

#### Why

A reproduced issue is worth more than a suspected one. A temporary copy keeps the repository unchanged, but it is not a sandbox. The code can still read files and use the network, so the skill is for code that you trust.

### Git access

The skill reads a repository with the Git command-line tool, at pinned commits. It never reads the checkout as a substitute, and it never fetches. To run tests, it makes a temporary copy with `git clone --shared` and checks out the pinned commit there.

#### Options

- **`git clone --shared` for the copy.** It borrows the objects of the source repository. It can check out a commit that only a remote-tracking branch contains. In a synthetic test, it copied every file and left the source files unchanged. When the source repository is a shallow clone, the checkout of such a commit can fail. The skill then reports that it cannot run tests.
- **`git archive` for the copy.** It omits files that `.gitattributes` marks as `export-ignore`. Projects can mark their tests this way, so a reproduction could run without them.
- **`git worktree`.** It writes to the Git data of the reviewed repository.

#### Why

Git is the source of truth for its own data. The work on the application also showed these effects:

- Git can start programs that the configuration of a repository names, for example with `core.fsmonitor`, external diffs, and text conversion. The options `-c core.fsmonitor=false`, `--no-ext-diff`, and `--no-textconv` stop these.
- A command such as `git status` can refresh the index. `GIT_OPTIONAL_LOCKS=0` stops that.
- A partial clone can fetch missing objects from the network. `GIT_NO_LAZY_FETCH=1` stops that. This is why the skill needs Git 2.45 or later. An older version ignores the variable without an error, and can then fetch.
- Git reads `.gitattributes` from the checkout, also when it compares two commits. A local edit can hide a committed change as binary. `--text` stops that.

### Target and ticket of a review

The reviewer gives only a branch. The skill infers the target from the default branch that Git recorded for `origin`, and the ticket from the branch name. A target or a ticket that the reviewer names wins. When the target or the copy of a branch is unclear, the skill asks.

#### Options

- **Infer, and ask when it is unclear.** The usual request is short. The report says what the skill inferred, so the reviewer can correct it.
- **Require the target and the ticket.** Nothing is inferred, but the reviewer types the same facts for each review.
- **Use the local `main`.** It is often out of date. The review can then include work that is already merged.

#### Why

A wrong target adds unrelated work to the review, and the report still looks normal. A question costs less than that. In a test without this rule, an agent chose between `main` and `master` and did not ask.

## Changes

- 2026-12-23: Added "Git access".
- 2026-12-23: Merged from `docs/decisions/architecture/stack.md`. The earlier DigGlyph repository keeps that file, with the other decisions about the application.
- 2026-12-23: Added "Form of the product". It reverses the choice of a local web application, because the application showed evidence without its meaning.
- 2026-12-23: Added "Source sent to the model provider". It reverses the rule that no source leaves the computer.
- 2026-12-23: Added "Execution of project code". It reverses the rule that project scripts never run.
- 2026-12-23: Changed "Git access" to use a shared clone for the copy that runs tests.
- 2026-12-24: Added "Target and ticket of a review".
- 2026-12-24: Merged from `docs/decisions/architecture/skill.md` of the earlier DigGlyph repository.
