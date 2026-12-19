# Study Workspace Template

This folder layout turns a coding agent (OpenCode, Claude Code) into a strict Socratic tutor that remembers where you are between sessions. Copy it once per subject, drop in your materials, and let the agent set up the rest.

## Bootstrap a new subject

1. Copy the template and make it a git repo:

   ```sh
   git clone https://github.com/acrilique/study-template my-subject
   cd my-subject
   rm -rf .git   # drop the template's history
   git init
   ```

2. Put your material in `materials/`. Past exams and solved problem sets are the most valuable, because the map is built around what is actually asked. A syllabus helps with ordering. If you have no material at all, skip this step and name a textbook in the interview.

3. Open the agent in the folder and say:

   > bootstrap this workspace

   It asks about the subject, deadline, exam format, reference textbook, scope, and your background, then reads `materials/` and writes the mastery map and the subject-specific guardrails in `AGENTS.md`.

4. Review what it wrote before the first session. Check that:
   - the rows of `progress/mastery-map.md` cover the whole exam and nothing else,
   - the subskills are things you can be asked to *do*, not "understand X",
   - the notation line matches what your course uses,
   - the guardrails in `AGENTS.md` fit how the subject is examined.

   Edit the files by hand or tell the agent what to change.

5. Commit:

   ```sh
   git add -A && git commit -m "Initial commit, scaffolding"
   ```

## A study session

1. Open the agent in the folder and say `teach me`, or name a topic: `quiz me on row 7`.
2. It reads your progress, checks weak prerequisites first, then asks one question at a time.
3. When you are done, say `wrap up`. It updates the levels, dates, notes, and misconceptions, and summarises what it changed.
4. Read the diff and commit it. The git history becomes a log of your sessions.

Commands that work at any point:

| Say | Effect |
|---|---|
| `show progress` | Renders the mastery map with a level bar per row |
| `harder` / `easier` | Adjusts difficulty |
| `just tell me` | Gives the answer for the current question only |
| `wrap up` / `end session` / `save state` | Writes progress to disk |

## What is in here

| Path | Purpose |
|---|---|
| `AGENTS.md` | Rules the agent reads at the start of every session: load progress, tutor Socratically, save state on "wrap up". Has placeholders that bootstrap fills in. |
| `BOOTSTRAP.md` | One-time instructions for the agent: interview you, read the materials, build the mastery map. It deletes itself when done. |
| `progress/mastery-map.md` | One row per topic, with concrete subskills, prerequisites, a 0–5 level, last review date, and notes. This is the memory. |
| `progress/misconceptions.md` | Specific mistakes you made, kept until you pass two independent checks on each. |
| `materials/` | Your slides, problem sets, past exams, lab guides. Any folder structure. |
| `.opencode/skills/socratic-tutor/` | The tutoring method: one question at a time, no answers handed over, levels earned on two or more checks. Adapted from [janestreet/agent_skills](https://github.com/janestreet/agent_skills) under the MIT licence, which is kept next to it in `LICENSE.md`. |
