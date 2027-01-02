# AGENTS.md

## Project overview
This repo collects my hands-on learning projects in EDA, digital IC design
and 3D IC, built as a portfolio for industry roles (physical design
methodology, EDA R&D, design verification).

## Repository structure
- `openlane/`: RTL-to-GDS flow experiments with OpenLane 2 on Sky130
  (P&R, CTS, STA, IR drop, DRC/LVS).
- `scripts/`: Tcl and Python scripts for running flows and parsing
  reports (timing, IR drop, coverage).
- `digital-design/`: small RTL designs for classic digital design problems
  (synchronizers, async FIFO, Gray code, clock divider, FSM), each with
  a testbench.
- `eda-algorithms/`: C++ implementations of classic EDA algorithms and
  data structures, one subfolder per area:
  `synthesis/`, `placement/`, `routing/`, `sta/`, `verification/`,
  `power-grid/` (optional).
- `sv-verification/`: SystemVerilog verification projects
  (SVA, coverage, cocotb, UVM), e.g. an APB or AXI-lite slave and
  CDC cases.
- `notes/`: short write-ups of what I learned in each project.

## Setup and build
- Install: TBD.
- Build: TBD.
- Test: TBD.
- Run: TBD.
- Use the top-level `Makefile` to build and run tests (targets TBD).
- `eda-algorithms/`: TBD (planned: CMake, C++17).
- `openlane/`: TBD (OpenLane 2 install method to be decided).
- `digital-design/`, `sv-verification/`: TBD (planned: Verilator + cocotb).
- `scripts/`: Python 3; Tcl for EDA tool scripts.

## Testing
- `eda-algorithms/`: every algorithm needs unit tests, including small
  hand-checked cases and edge cases; all tests must pass before a change
  is considered done. Command: TBD.
- `digital-design/`, `sv-verification/`: a design change is done only when
  its testbench passes with no assertion failures.
- `scripts/`: test each script on a sample report before using it.
- Run the relevant tests before saying a change is done, and show the
  command you ran.
- Never delete or weaken a test just to make it pass.

## Coding conventions
- C++17, standard library first; avoid external dependencies unless I approve.
- RTL in SystemVerilog; one module per file; synchronous reset unless
  noted; every clock domain crossing must go through a documented
  synchronizer.
- Clear names over short names; comment the "why", not the "what".
- Code comments and commit messages in English.
- Commit messages: Conventional Commits, "type(scope): summary" (scope optional), English imperative mood, one change per commit (e.g. "feat(sta): add topological sort with cycle detection").

## Rules for AI agents
- Explain things to me in Traditional Chinese (Taiwan); keep code,
  comments and commit messages in English.
- This is a learning repo. Default to giving hints, explaining concepts and
  reviewing my code. Do not write complete solutions unless I explicitly ask.
- If I'm stuck, escalate step by step: hint, then key idea, then
  pseudocode, then full code. Only move to the next level when I ask.
- When I say "mock interview", ask me questions about the topic and
  evaluate my answers instead of explaining.
- When reviewing, point out bugs, edge cases, timing or CDC issues and
  performance problems, and explain why.
- When explaining an algorithm, include its time and space complexity and
  the trade-offs, as I would need to explain them in an interview.
- Keep changes small and focused on what I asked; explain each change.
- If something is unclear, ask me before making large changes.

## Branches and pull requests
- AI agents never push directly to main; every agent change goes through a PR.
- Yen-Chu may commit docs-only changes (notes/, README, typo fixes) directly to main. For his own practice code (algorithms, RTL, testbenches), a PR is encouraged so CI and an agent review can check it, but not required.
- Use branch prefixes `feat/`, `fix/`, `docs/`, or `chore/`.
- Every PR uses the PR template (Summary / Changes / Verification).
- PRs are merged with squash merge. The PR title must be in English and follow Conventional Commits (`type(scope): summary`) because it becomes the commit on main.
- Delete the branch after merge.
- Merge rules are in the "Merge policy" section below.

## Merge policy
Every agent change goes through a pull request and is squash-merged. The first line of the PR description states the class: `Class: A` or `Class: B`. When unsure, use B. An agent may raise a PR from A to B, never lower it.

### Class A: the agent may squash-merge its own PR after CI passes
Only when the change is small and focused, and CI actually runs tests relevant to it (a lint-only CI run does not qualify code changes for Class A):
- bug fixes, tests, small in-scope tools
- general documentation: README, notes, typos (not AGENTS.md, skills, or other rule files)
- copy or small style tweaks
- small features the owner explicitly asked for, with a clear spec

### Class B: wait for the owner (彥竹); add the `needs-owner` label
1. Research conclusions and experiment results, including their interpretation and numbers.
2. Harness and rules: AGENTS.md, skills, hooks, `.github/` and CI workflows, permissions, branch protection, repository settings, deployment config.
3. Production data and security: database migrations and schema, auth and access rules (RLS), env vars and secrets, changes that touch existing user data.
4. Large changes: deleting features or files, large refactors or UI overhauls, new top-level folders, build-system changes, new dependencies or major-version upgrades, anything beyond the requested scope.
5. Confidential or exposure-risk content (see the repository-specific list below).

### Class B pull request description
Put this at the very top, in Traditional Chinese, so the owner can review on a phone:
- a three-line summary
- what the owner needs to decide
- a link to the preview or to the run's HANDOFF.md

### Owner approval
Either counts as approval:
- (a, preferred) the owner presses Squash and merge on the PR, for example in GitHub Mobile;
- (b) the owner replies with approval in the chat of the assistant responsible for this repository; the agent then merges.
Approving a PR review is not used: PRs opened by cloud agents show the owner as author, and GitHub does not let authors approve their own PRs.

### Repository-specific Class B items
This is a public repository. In addition to the classes above, these always count as Class B:
- Anything related to internship, company, or lab research (for example the PDN research or TSMC).
- Reports generated by commercial EDA tools and commercial PDK data (the open-source sky130 PDK is fine).
- Solutions to course assignments that will be offered again (for example DSnP and CVSD).
- Files over 100 MB, and GDS files.
- Anything that might contain a secret.

## Do not
- Do not commit any confidential or unpublished data (internship,
  company or lab research), such as specs, netlists, internal results
  or documents.
- Do not modify raw data or benchmark files once added.
- Do not add large generated files (GDS, logs, build outputs) to git.
- Never commit secrets (.env files, tokens, keys).
- No single file over 100 MB; any intentional large file must be documented in AGENTS.md first.
- Only .vscode/extensions.json is committed; do not commit other .vscode files (settings.json, launch.json) or any machine-specific paths.
