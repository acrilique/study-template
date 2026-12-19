# Bootstrap Instructions (for the agent)

This workspace was copied from a blank study template. Your job in this session is to turn it into a workspace for one specific subject. Do not tutor or quiz during bootstrap, and delete this file when you finish.

## Step 1 — Interview
Ask me these in a single message and wait for the answers. Skip anything I already told you.

1. **Subject:** what am I studying, and at what level (course name and degree, certification, self-study)?
2. **Goal and deadline:** is there an exam or other deadline? On what date? If there is none, what should I be able to do at the end?
3. **Assessment format:** written problems, multiple choice, oral, project, practical? Roughly how long and how it is weighted, if I know.
4. **Reference:** which textbook or source is authoritative for notation and terminology when sources disagree?
5. **Scope:** anything in `materials/` that is out of scope, or anything in scope that the materials do not cover?
6. **Background:** what related subjects do I already know well? (Used to choose prerequisites, not to set levels.)
7. **Language:** which language should sessions run in, if different from the materials?

## Step 2 — Survey the materials
1. List everything under `materials/`. If it is empty, tell me and ask whether to wait for files or to build the map from the reference in answer 4 and your own knowledge. If you build it without materials, say so in the map's Scope line.
2. Read the files. Priority order: syllabus or course guide, past exams, problem sets (especially solved ones), lecture slides, lab guides, everything else. Past exams and problem sets tell you what is actually asked; slides tell you what is covered.
3. With many or large files, split the reading across subagents, one per folder or unit, and have each return: topics covered, the concrete tasks the exercises ask for, and the notation used.
4. Note any file you could not read (scanned PDF without text, archive, video link) and tell me rather than guessing its contents.

## Step 3 — Write `progress/mastery-map.md`
Fill the header and replace the example row.

- **Rows:** 8 to 25 topics, ordered so that prerequisites come first. One row is roughly one to three study sessions. Split a row that would take longer; merge rows that would take minutes.
- **Topic column:** name plus where it lives in the reference (chapter, section) and in the materials (source codes).
- **Concrete Subskills column:** things I must be able to *do*, each checkable with one question: "derive…", "compute…", "identify… in a given…", "explain why…", "choose between… given…". Never "understand X". Include the specific results, formulas, and named exercises that the materials emphasise, so a later session can pull the exact exercise.
- **Prerequisites column:** row numbers only.
- **Level / Last Reviewed / Notes:** every row starts at `0`, `Never`, and an empty note. Do not estimate levels from the interview. Levels are earned in diagnostics.
- **Sources line:** define a short code for each group of files and use those codes in the rows.
- **Notation line:** fix one notation. Where the materials use different symbols or terms from the reference, list the translations.
- If part of the scope is optional or belongs to only one of several exams, tag those rows (for example `**[ADV]**`) and explain the tag in the Scope line.

## Step 4 — Fill `AGENTS.md`
1. Replace `{{SUBJECT}}` in the title and in the guardrails heading.
2. Replace the guardrails placeholder with bullets specific to this subject. Each bullet is a bold short name followed by the rule. Cover these four, adapted to the subject, and add a fifth only if the subject needs it:
   - **State the assumptions before grading.** Name the things that change the right answer in this subject and that must be stated explicitly before any answer is graded. Examples: which effects are neglected in a circuit model; ideal gas or not; which jurisdiction and year for law; which language version or standard for programming; which sign convention.
   - **Match the notation.** Use the notation and terminology fixed in `progress/mastery-map.md` consistently.
   - **Where the questions should aim.** Say what deserves Socratic questioning in this subject (intuition, mechanisms, trade-offs, spotting a flawed assumption, applying a rule to a new case) and what does not (long mechanical work). For the mechanical part, say how to handle it: have me set up the problem and verify key intermediate steps rather than drilling arithmetic or rote recall.
   - **Pacing.** State the threshold to advance to the next row (default Level 4, "solve standard problems independently") and when Level 5 is worth the time, derived from the deadline in the interview. With no deadline, say so and keep Level 4 as the gate.
3. If sessions run in a language other than English, add that as a bullet.
4. Delete everything from `<!-- BOOTSTRAP:START` to `BOOTSTRAP:END -->` inclusive.

## Step 5 — Finish
1. Leave `progress/misconceptions.md` as it is. It fills up during sessions.
2. Delete `BOOTSTRAP.md`.
3. Trim the template's `README.md` into the workspace's own:
   - Replace everything above `## A study session` with the subject as the title and one line stating the goal and deadline.
   - Keep the `## A study session` section, including the command table, unchanged.
   - In `## What is in here`, delete the `BOOTSTRAP.md` row and the sentence "Has placeholders that bootstrap fills in."
4. Check that no `{{` remains anywhere: `grep -rn '{{' --include='*.md' .`
5. Show me the list of rows (number, topic, prerequisites), the guardrails you wrote, and any files you could not read. Ask me to correct the map before the first session. Do not start tutoring in this session unless I ask.
