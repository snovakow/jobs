# jobs

An AI-driven job search. Claude finds live postings, checks that they are
real, ranks them against my resume and says how to pitch the strongest ones.
A ledger remembers every posting surfaced so far, so nothing already dealt
with gets ranked twice.

It is tuned to my own search, which centres on visualization — real-time 3D
and XR, video, and frontend work with real technical depth — but most of the
machinery is general.

The whole system is a playbook of prompts, run from Claude Code. Claude keeps
nothing between threads, so each step reads the files the steps before
it wrote and writes its own back into this repository. Every step but the
last runs in a thread of its own; the last, applying, continues
triage's. The files here are that state: the prompts, the latest pass's
results and the ledger.

Two documents divide the work. The runbook, `RUNBOOK.md`, is what I follow:
each step as the actions to take and the commands to enter. The playbook,
`root/00-playbook.txt`, is what the agents run from: each step's prompt, the
templates setup copies, and the reasons behind them. Each step is a Claude Code
command, and most read their prompt when they run, from the playbook or from a
search prompt setup built from it. Only the sweep leaves Claude Code, for
Advanced Research on claude.ai, and the browser steps run in my own Chrome,
driven from Claude Code through the Claude in Chrome extension.

## How a pass works

Setup runs once, and again only when something real changes, such as a
revised resume, a new target, or a segment the sweep keeps leaving thin. It
reads the resume, writes a positioning read — the job titles, search
keywords, LinkedIn descriptions and target companies that fit — and turns it
into three standalone search prompts. A re-run reworks the searches that
have been finding little or missing the roles I add myself: those triage
names, and any segment a small program counts as thin over a full round of
passes, the latest ones that between them reached every target company the
segment lists. Every pass after that is Steps 2 to 5.

| Step | Command | Where it runs | Produces |
| --- | --- | --- | --- |
| 1. Setup | `/setup` | Claude Code | The positioning read and three search prompts |
| 1B. Verify | `/verify`, run by `/setup` | Claude Code, in a fresh context | A pass/fail check of every file setup wrote |
| 2. Sweep | `/sweep` checks its file | Advanced Research on claude.ai, one run, and a second when the first runs out of searches | `03-results.txt` |
| 2B. Link check | `/linkcheck`, which runs `/diffcheck` | Chrome, driven from Claude Code, then a check in a fresh context | `03-results.txt` with closed postings cut |
| 3. LinkedIn AI job search | `/linkedin`, then `/capture` | Chrome, driven from Claude Code | `04-linkedin.txt` |
| 3B. Indeed | `/indeed`, then `/capture` | Chrome, driven from Claude Code | `04-indeed.txt` |
| 4. Triage | `/triage` | Claude Code | `05-triage.txt` and rows appended to `ledger.csv` |
| 5. Apply | `/advice`, and by hand | You, with Claude Code and Chrome | Status updates in `ledger.csv`, and rows appended to it |

The **sweep** searches employer career pages and hosted job boards —
Greenhouse, Lever, Ashby, Workday and the like — in a run covering four
segments: graphics and XR, video infrastructure, frontend with depth, and
Apple-platform apps that deliver visualization or media. One run's searches
reach only part of its target companies and keywords, so it ends its file by
listing what it did not reach. A second run in the same thread takes up some
of that, and the next pass's sweep starts with the rest, so the lists rotate
and every target is checked within a few passes.

The **link check** exists because Research can read a posting that has already
closed: a search index, a cached copy or an aggregator keeps a posting's text
long after the employer takes it down, and a row read from one looks like any
other. Claude Code opens every sweep row's link in Chrome, as the page now
stands, and cuts the postings that have closed, before triage reads the file.
Neither a dead link nor a live aggregator page is proof on its own: employers
move between job boards, leaving old links dead while the role stays open, and
an aggregator can show a whole posting under a notice that it was removed. So
the check looks for the role on the employer's own career page, and keeps the
row, with that link, only if the role is listed there. A staffing agency's
posting, which may exist only on job boards, stays if its link is live.

The browser run's edits are checked in turn, in a fresh context of their own.
It edits the file in place to cut a few rows, and a long run can still change
a row on the way that nobody asked it to touch. Its LINK CHECK block says
exactly what it meant to change, so the check diffs the file against the
sweep's committed copy, and any difference the block does not account for is
a mistake: when there is one, the check rebuilds the file from the sweep's
copy and the block.

The **LinkedIn run** exists because Research cannot read LinkedIn. Claude Code
uses LinkedIn's AI job search in my own logged-in Chrome instead, in one run:
five descriptions of the job I want, two for segment 1 and one for each other
segment, each leading with the work rather than a job title.

The **Indeed run** exists for the same reason, and runs signed out, which it
checks before it searches. It searches Indeed for four sets of quoted
keywords, one set per segment, each searched once for Toronto and once for
Canada-remote.

**Triage** merges every result file, sets aside anything already dealt with,
and ranks the rest into three tiers: apply now, apply if the first tier is
thin, and skip, with a five-word reason. For each first-tier role it names the
resume bullets to lead with and the line to open the application with, and it
gives the same advice for any lower-tier role I choose to apply to. Across the
whole pass it reports which missing skills keep coming up, and it reads my past
decisions back against its tiers to show where its ranking and my choices
disagree, and which searches find postings I go on to apply to, so the next
setup can rework a search that rarely does. It reads the roles I add myself
too, for what kept each out of the searches, so that the next setup can rework
a search that missed them, or I can change the rule of mine that kept them
out. A small program checks its inputs before it ranks and the ledger after it
writes, and the reply ends with what those checks found and any fix they call
for, then with any rule of its prompt that made it write something the files
contradict, for me to read before the triage is saved.

**Applying** is manual. So is deciding whether a posting is applied, closed or
skipped; triage only ranks. Claude Code records a decision in the ledger when
told one, and adds a role I find myself, given its link, until the next pass
starts.

## Why it is built this way

- **Verified beats voluminous.** Research finds postings; a browser confirms
  them. Every sweep row is opened in Chrome, on the employer's own site,
  before triage reads it, and any that has closed is cut. Nothing recalled
  from training data, no guessed links. Six real postings are a better result
  than forty plausible ones.
- **Every posting is a row.** A posting that does not fit cleanly — wrong
  city, older than 30 days, a page that would not open — goes into the table
  with a status token (`OK`, `RELOCATE`, `UNCLEAR`, `STALE`, `UNVERIFIED`)
  rather than into a paragraph under it. Everything downstream keys off rows,
  and a posting that exists only in prose is one the system cannot see.
- **The ledger only grows.** `ledger.csv` holds every posting ever surfaced.
  Triage appends to it without touching an existing row, shows that from git
  in its reply, and matches postings on company and role title, normalized,
  so a role is never split by URL: the same role arrives as a LinkedIn or
  Indeed link from one run and an employer link from another. Titles differ
  between boards too, so postings also match where they show one opening,
  such as a link to the same posting, or a title one board extends with a
  subtitle. Triage only ever writes `new`; `applied`, `closed` and `skipped`
  record what a person did or found. Setup never writes the ledger once it
  exists, and its check fails a run that touched it.
- **Files never travel.** Every step reads the repository and writes its
  result back into it, so nothing is attached, downloaded or moved by hand,
  apart from the sweep's files: Research takes its prompt, the resume and the
  last pass's results as attachments, and can only hand its report over as a
  download. A check that compares a file with an earlier copy reads that copy
  from git, and every version of every file is in the history.
- **Silence is never a report.** Any block a run must print has an explicit
  empty form, such as `LINK CHECK: NONE`, so a run with nothing to report
  can be told apart from one that skipped the step.
- **Max effort where a model could flatter.** Setup, its verifier and
  triage run at Max effort, because that is where a model pleases you
  instead of informing you: a first tier padded to look healthy, a check
  that passes everything. The verifier has to print its evidence under every
  pass, and so does the check of the link check's file, which runs at Max
  effort for the same reason. Both run in a fresh context, apart from the
  thread whose work they judge. The LinkedIn and Indeed runs end at
  Max effort too: the last step of each checks every posting it collected
  against what it searched for, quoting the words that tie each one to its
  search, and holds out of the results file a description, or a keyword set in
  one location, if most of its postings fail the check. The quotes end the
  file, so triage repeats the check from them, and will not rank a file that
  carries none.
- **Light where nothing is judged.** Saving a pass's files, writing out the
  sweep's report and checking it, and the bookkeeping after triage run on
  smaller models or at lower effort. The expensive settings stay with the
  steps that judge.
- **Searches name the work.** A LinkedIn description that opened with a
  generic job title returned generic roles, so each description leads with
  the work itself. Indeed matches the words searched for, so each keyword is a
  phrase real postings use that names the work — a technology, a standard,
  a kind of work or a title such as rendering engineer — never a generic
  title, never an everyday word ("Metal" finds fabrication jobs), and never a
  phrase mostly analysts use ("data visualization" finds BI roles).
- **The resume is read as a history.** A skills list weighs every skill the
  same; a work history shows what a career is about. The prompts that judge
  fit read it that way, so a skill that served the main work does not make a
  role built around that skill look like a match. A role whose product is
  the main work still counts when it is built on that skill, ranked lower
  where it asks for current depth the resume does not show.

## Repository layout

```text
RUNBOOK.md                  Every step of a pass, as the actions to take and
                            the commands to enter
CLAUDE.md                   What Claude Code needs in every thread
                            here: where prompts live, the ledger's rules
.claude/skills/             Claude Code commands: one for each step, most
                            reading the step's prompt from the playbook or
                            from a search prompt built from it; /save, which
                            commits a pass's files; /commit, which reviews
                            every other change and commits it;
                            /executioner, which hands out a pass's steps,
                            keeps its progress and reviews it; and
                            /executioner-guide, which checks the executioner
                            and each step from a thread of its own
.claude/scripts/prompt.py   Prints a step's prompt from the playbook or a
                            search prompt, for its command
.claude/scripts/sweeps.py   Reads the sweep's files across passes from git,
                            for /sweep's and setup's counts
root/                       Permanent files, never dated or copied
  00-playbook.txt           What the commands run from: the prompts, the
                            templates setup copies, and the reasoning
  01-positioning.txt        The positioning read from setup
  02-sweep.txt              The Research prompt, covering four segments
  02-linkedin.txt           The LinkedIn prompt: five descriptions for its AI
                            job search
  02-indeed.txt             The Indeed prompt, covering four keyword sets in
                            two locations
  ledger.csv                Every posting surfaced, with its status
  resume.pdf                The resume the judging steps read
run/                        The most recent pass
  03-results.txt            Sweep results
  04-linkedin.txt           LinkedIn results
  04-indeed.txt             Indeed results
  05-triage.txt             The ranked pass
  06-retrospective.txt      The executioner's review of the pass
```

These are the working files of an active search, committed as they stand
after each pass. Each pass overwrites `run/`; earlier passes are in the
commit history. Filenames never change, so every command reads and writes
the same paths every pass.

## Running a pass

[`RUNBOOK.md`](RUNBOOK.md) has every step in the order a pass runs it, with
the commands to enter and what to do when something goes wrong.
[`root/00-playbook.txt`](root/00-playbook.txt) holds each step's prompt and
the reasoning behind it, the prompt templates and the segment definitions.

You will need:

- Claude Code, signed in to a Claude plan with file creation, Advanced
  Research and Claude in Chrome. `RUNBOOK.md` is written for VS Code; in the
  terminal, where it says to enter `@browser`, start Claude Code with
  `claude --chrome`, or with `claude --chrome --resume` to go back to a
  thread already under way
- the Claude in Chrome extension, connected to Claude Code, in a Chrome
  profile logged in to LinkedIn
- auto mode for the browser steps, so the extension doesn't ask permission at
  every site, and for the `/executioner` and `/executioner-guide` threads, so
  their routine reads and edits don't wait on a permission prompt

A pass does not have to happen in one sitting, or in full: the sweep and its
link check, then triage, is a real pass. Good roles close within two or three
weeks, so a longer gap between passes lets postings open and close unseen.

A pass spans many threads, often over several days, so it can also be run from
one more thread, started with `/executioner`, that keeps track of it. That
thread runs none of the steps. It hands out each step, naming the thread it
runs in and the account's usage, so a step a usage limit could cut is started
knowingly, reads the step's result from that thread's transcript rather than
having me paste it, confirms the result with git before the next step goes
out, and measures what each step cost: its model and effort, its time and its
tokens. After the steps it reviews the pass beside earlier ones and proposes
changes to the runbook, the playbook, the commands and itself, each with the
evidence behind it and the measure that will show whether it worked; it makes
only those I approve, and `/commit` reviews them like any other change. A
problem it has watched is proposed or retired once a second pass shows it, but
a rule that made a step write what the step could see was wrong, such as one
triage objects to, is never only watched: a change to it is proposed, since the
rule would write the same wrong again. It also counts the changes it proposed
against those raised elsewhere, so that what its reviews missed shows. It keeps
the pass's progress in a file outside the repository, and its review of the
pass in `run/06-retrospective.txt`, which the next pass's executioner starts
from.

While the runbook is still being worked out, one more thread, started with
`/executioner-guide`, checks each step and each of the executioner's reviews
against the transcripts and the repository, fixes what it finds, and tells the
executioner what it needs to know. Its changes go through `/commit` too.

## Adapting it

The machinery — the file flow, the status tokens, the ledger and the checks —
is general. What ties it to my search:

- `resume.pdf`
- the passages that describe my background, in the Step 1 prompt, the prompt
  templates and the triage prompt
- the four segment definitions in the playbook's appendix
- the location rules, which target Ontario and Canada-remote roles, and the
  Toronto and Canada locations the LinkedIn and Indeed runs search

Change those, run `/setup`, which checks its own output with Step 1B, and the
three generated prompts are aimed at the new search.
