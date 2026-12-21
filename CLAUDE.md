# jobs

A job search run as a playbook of prompts, with Claude Code as home base.

- `RUNBOOK.md` is the person's instructions for a pass: what to do, where
  and at what setting, and never why. `root/00-playbook.txt` is what the
  commands run from: each step's prompt, the appendix templates Step 1
  copies, the rules and definitions the steps act on, and the reasons
  behind them and behind RUNBOOK.md's instructions. Each step is a command
  in `.claude/skills/`, and all but /sweep read their prompt when they run,
  through `.claude/scripts/prompt.py`: from the playbook, or for the
  LinkedIn and Indeed runs, from the 02-* file Step 1 built from it. A
  prompt changes in the playbook, never in a command.
- Add a rule to RUNBOOK.md, the playbook or a command for a snag in a pass
  only when nothing later in the pass already catches it. A later step
  catches a snag when it puts it right, or hands it to me to put right,
  before the pass's last save. What stays wrong in a committed file after
  that save was not caught. Correcting a rule that, followed as written,
  made a step write, as fact, what it could see was wrong adds no rule for
  a snag, however it was caught.
- `root/ledger.csv` only grows. Triage appends rows, and never rewrites a
  row it did not add this pass. Outside triage, append only the rows Step
  5's ANOTHER ROLE WORTH PURSUING describes, and in an existing row change
  only the field asked for: a status in Step 5, a tier in its tier check, or
  the notes a RUNBOOK.md fix names. Every field double-quoted, LF line
  endings.
- When I give a Step 5 decision, set that row's status as STATUS VALUES in
  the playbook defines it, and change nothing else in the row.
- The playbook and every file a step writes are plain text. Only
  run/05-triage.txt, which I read, wraps at 79 columns; the rest take lines
  of any length, so an edit never rewraps a paragraph. Table rows, ledger
  rows and the entries of a COVERAGE, LINK CHECK or CAPTURE CHECK block stay one line
  each, however long, and run/03-results.txt keeps the lines Research
  wrote. The playbook's 79-dash rules mark where each prompt starts and
  ends.
- The repository is public: nothing private goes in a file or a commit
  message. `/save` commits a pass's files, and `/commit` commits every
  other change once the `changecheck` skill has reviewed it; nothing is
  pushed. A thread that makes such a change runs `changecheck` with the
  argument `working tree` before it hands over `/commit`, fixing each
  problem it fails on and running it again until it passes. It stops
  short of a PASS only for a problem it judges wrong, one wholly in a
  change it did not make, or a second run in a row with no `CHANGE CHECK`
  line, and names each when it hands over `/commit`. `/verify` is Step 1B's
  check of the files setup writes, never a check to run before a commit.
- A commit is named by its subject and date, never by its hash, wherever it
  is written down: a file, a commit message, a message to me. Where a later
  thread has to find the commit again, its time goes with the date. A rebase,
  or any other rewrite of history, changes the hash of every commit from the
  first one it touches, so a hash written down stops naming anything. A hash
  goes only where git needs one within a single run: inside a script, or in a
  command given to be copied and entered, such as the `git reset --soft` with
  which /commit restores commits it took back.
