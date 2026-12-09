# Candidates — Friday 5 PM Hotfix: the sharpest one-line commit message

Gate: exactly one line: the git commit message for a Friday 5 PM production hotfix. It must work as a real commit subject: names what broke and that it is fixed, in as few hard words as possible; humour comes from the hour, not a bolted-on pun. 72-char commit-subject gate.
Winner shape (2026-11-27 analysis): first-person voice + huge specific
numbers + a 3–8-word visceral twist + a named concrete detail.

| # | chars | candidate |
|---|---|---|
| C1 | 61 | fix: stop Friday 5pm deploy from deleting everyone's sessions |
| C2 | 62 | hotfix: restore login after 5pm deploy locked out 40,000 users |
| C3 | 57 | fix: undo Friday deploy that charged every customer twice |
| C4 | 54 | hotfix: bring back checkout before the weekend notices |
| C5 | 59 | fix: 5pm deploy broke search; revert and buy the team pizza |
| C6 | 58 | hotfix: stop the Friday deploy eating 12,000 carts an hour |
| C7 | 59 | fix: payments down since 5pm; restore charges before Monday |
| C8 | 60 | hotfix: revert Friday deploy, unbreak login, go home at last |

## Pick

C2. Sharpest commit subject: names what broke (login locked out) and that it is fixed (restore), huge specific number (40,000 users), and the humour is the hour itself (5pm deploy). C6 has a good number too but 'eating carts' is vaguer about the fix; C5 bolts a pizza pun on, which the brief rules out; C8 reads like three commands, not one subject.

## Revision (v1 → v2)

v1 was C2 verbatim. v2 adds 'the' before '5pm deploy' for subject grammar; still 66 chars, inside the 72-char gate.

Final line (66 chars):

> hotfix: restore login after the 5pm deploy locked out 40,000 users
