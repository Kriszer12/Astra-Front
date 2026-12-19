# Pre-release Tests – v0.2.03

## Commander rename targeted tests
PASS: first commander rename costs 0 Aetherium and increments only `commanderRenameCount`.
PASS: each later commander rename costs exactly 10 Aetherium.
PASS: commander and planet rename counters remain independent.
PASS: submitting the current name is a no-op and costs nothing.
PASS: insufficient Aetherium blocks a paid rename without changing state.
PASS: invalid markup, one-character names, whitespace-only names and overlong names are rejected.
PASS: Hungarian accented names are accepted and normalized.
PASS: legacy saves retain their commander name and migrate missing `commanderRenameCount` to 0.
PASS: saves with an existing commander rename counter retain it.
PASS: UI action, modal, overview control and top command-bar refresh wiring are present.

## Regression and package checks
PASS: prior planet rename flow remains intact (first free, subsequent 10 Aetherium).
PASS: both inline JavaScript blocks pass `node --check`.
PASS: no duplicate HTML IDs.
PASS: ZIP integrity test passes; ZIP `index.html` is byte-identical to standalone HTML.
PASS: original v0.2.02 package contents and assets are preserved; v0.2.03 adds commander rename documentation.

Real Android-device testing has not been performed.
