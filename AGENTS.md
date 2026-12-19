# {{SUBJECT}} — Study Workspace Rules

<!-- BOOTSTRAP:START — this block is removed at the end of bootstrapping -->
## Not Bootstrapped Yet
This workspace is still a blank template. Do not tutor, quiz, or run a diagnostic yet.
Read `BOOTSTRAP.md` and follow it; every other section of this file applies only once that is done.
<!-- BOOTSTRAP:END -->

## Session Start (Mandatory)
Before teaching or asking your first question in any new session:
1. Read `progress/mastery-map.md` and `progress/misconceptions.md`.
2. Load and follow the `socratic-tutor` skill for all tutoring, quizzing, and review turns. Where the skill and this file disagree, this file wins. The skill's "subskills" are the Concrete Subskills of the row being worked on, and the saved mastery map replaces the skill's initial skill map.
3. Pick the row: the one I name, otherwise the first row in the map that is below the advance threshold in the Pacing guardrail.
4. Run the skill's session-start diagnostic only on that row, and only if its Last Reviewed is `Never`. For a row reviewed before, skip the diagnostic and resume from its level and notes. Re-check a row rated Level 3 or higher only as a surprise spaced-review question or when its last review is older than 5 days.
5. Exception to rule 4: if the row depends on a prerequisite rated below Level 4 in `progress/mastery-map.md`, test that prerequisite with 1–2 quick checks first, however recently it was reviewed.
6. Draw questions from `materials/` (exercises, past exams, lecture examples) whenever a fitting one exists, citing it with the source codes defined in the mastery map.

## {{SUBJECT}} Guardrails
{{GUARDRAILS — bullets written during bootstrap, see BOOTSTRAP.md step 4}}

## Showing Progress
When I say "show progress", render the whole mastery map in the skill's bar format, one line per row. While working on a row, the map the skill renders after a level change shows that row's subskills.

## Session End (Persist State to Disk)
When I say "wrap up", "end session", or "save state":
1. Update `progress/mastery-map.md` with updated levels (0–5), today's date, and brief notes: what was demonstrated, what needed help, and what is still untested in that row. A row's level is the lowest level among its subskills, and a subskill never checked counts as 0; list in the notes the subskills that sit above the row level, with their levels.
2. Add any newly discovered conceptual traps to `progress/misconceptions.md` (1–2 lines each, concrete and specific). If an existing item showed up again, append the new variant and date to that item instead of adding a duplicate.
3. Record each passed check on an active item as `Checks passed: n (what, date)`. Move an item from Active to Resolved only after I pass two independent checks on it, and note what the two checks were.
4. Summarize the exact updates you made so I can review the diff.
