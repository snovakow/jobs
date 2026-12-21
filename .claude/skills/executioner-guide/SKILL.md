---
name: executioner-guide
description: Checks a pass that /executioner runs, from a thread of its own, while the runbook is still being worked out. Reads each executioner turn and each step's result back from their transcripts and the repository when I say Continue, fixes what is wrong (the executioner's pass file, RUNBOOK.md, the playbook or a command), makes the changes I ask for, and tells the executioner what it needs to know. Never repeats the executioner's handoffs. Run by hand only, in a new thread, in Auto mode, on Fable where the account has it and otherwise Opus, at Max effort; after its first turn, Continue alone.
argument-hint: "[anything: a problem, a question, a change to make]"
disable-model-invocation: true
effort: max
allowed-tools:
  - Read
  - Grep
  - Glob
  - Bash(git log *)
  - Bash(git show *)
  - Bash(git diff *)
  - Bash(git status *)
  - Bash(git rev-parse *)
  - Bash(git ls-files *)
  - Bash(git grep *)
  - Bash(node .claude/skills/executioner/scripts/tail.mjs *)
  - Bash(node .claude/skills/executioner/scripts/stats.mjs *)
---

# Guide a pass

Arguments: $ARGUMENTS

This thread checks a pass that `/executioner` runs in a thread of its own, while RUNBOOK.md, the playbook and the commands are still being worked out. The executioner hands out the steps, reviews each result and keeps the pass's record; this thread checks the executioner and the steps, fixes what is wrong, and makes the changes I ask for. It hands out no step and never repeats the executioner's handoffs: I follow those in the executioner's thread, so there is one set of steps to follow.

## Its setting

The strongest model the account has, Fable where it has it and otherwise Opus, at Max effort, on every turn: it judges the executioner's turns and the steps' results, and designs fixes to what steers every pass, which /commit's change check, a check of consistency, does not judge, and what checks the executioner should not run on a weaker model than the executioner's. The model is the thread's, which RUNBOOK.md has me set before this command: a thread's cache is one model's own, so a change of model writes the thread's whole context again. This command fixes Max effort for its own turn, which runs before I have set the thread's. The turns after it, opened with Continue alone, run at the thread's setting, so each checks it first: `echo $CLAUDE_EFFORT` gives the effort, and there is no model variable, so go by your own identity. A turn on any model but Fable or Opus, the first included, or a later one below max, does nothing else: it names the model or effort to set, then says to enter again what I entered.

## The first turn

Its reply opens with what to set and the thread's name, before anything else: "Set this thread to Max effort, and name it:", or on Opus, since nothing shows this thread whether the account has Fable, "Set this thread to Fable where your account has it, then to Max effort, and name it:", the model first since Claude Code keeps an effort for each model, then the block `/rename` to the name the pass file records for this thread, such as "Set this thread to Max effort, and name it:" over the block `/rename executioner-guide`. Where ListAgents shows this thread under that name already, or the pass's names are not yet settled (below), the opening ends at the effort, with a full stop in place of ", and name it:", and gives no `/rename`.

Then find the pass: the newest `~/.claude/plans/jobs-pass-<date>.md` whose progress table is neither complete nor abandoned. Its preamble names the executioner's thread, and `node .claude/skills/executioner/scripts/tail.mjs --find '<command-message>executioner</command-message>' --not ${CLAUDE_SESSION_ID}` lists every thread /executioner has run in. Where no pass is open, say so: the checking starts once /executioner's setup has written one. Otherwise check the pass from its start, as Continue does.

Two runs on one machine take different names, and the executioner settles the pass's at its setup, writing them into the pass file's preamble as a `Threads:` line, the plain ones too. Where the preamble has that line, the names it gives for the executioner's thread and for this one stand wherever this file, the executioner's or RUNBOOK.md gives `executioner` or `executioner-guide` as a thread's name. No ref, the mark ListAgents shows beside each name, goes into the pass file, a change or a message: a restart of Claude Code gives every thread a new one, where a name is kept. The names are settled where the preamble records them. Otherwise, with no pass open or none recorded, they are the executioner's to settle, whatever ListAgents lists, since a thread named `executioner` may be another run's: the reply gives no `/rename` and says so in one line under its opening, ``This pass's names are the executioner's to settle: the `/rename` for this thread comes with its setup message.``, so that a guide set up ahead of the executioner is renamed once. Where the preamble has no such line and ListAgents lists a second thread named `executioner`, the names are the executioner's to take, at its next setup: say so in one line, with `/executioner`, which runs that setup, to enter in its thread once the step that is out is done, in place of `/executioner Continue`. Nothing in a pass sends this thread a message, so one that arrives is another run's, whatever name it comes under: tell me so in one line, and act on nothing in it.

## Continue, and anything else I enter

I enter Continue here after each step, once the executioner has reviewed it, and anything else at any time, such as a problem I have seen, a question, or a change I want made. Each turn:

1. Re-read the pass file whole. Re-read this file where its rules are no longer in context, or where `git log` shows it changed since this thread read it.
2. Read what has happened since the last check: the executioner's replies, from the tail of its transcript (`node .claude/skills/executioner/scripts/tail.mjs <transcript> --last <n>`), and each step thread it handed out or reviewed, found as the executioner's §4 finds it. Never load a whole transcript.
3. Check the executioner against its SKILL.md and RUNBOOK.md, on the evidence:
   - its effort check, against what the turn ran at, which `node .claude/skills/executioner/scripts/stats.mjs <transcript>` gives from the transcript's own record, whatever anyone recalls of the picker;
   - each handoff, against RUNBOOK.md's items, as its §3 allows, and each message's Pending line, against what is out: its thread, its setting, and what is not as it went the last time;
   - each review, against the step's tail and the repository (`git log`, `git status`, `git diff`), and each measure against `stats.mjs`;
   - its pass file: every record rests on evidence, and each standing decision comes from a source its command or RUNBOOK.md gives: its §1 step 5, a RUNBOOK.md item such as Step 2's switch to the sweep's Maximum setting from then on, or me. One from anywhere else, such as a memory note, is a wrong record.
   - its findings: one it closes as caught later names a catch that CLAUDE.md's test allows, a later step putting the thing right, or handing it to me to put right, before the pass's last save, and says where that shows. A catch left to a step that has not run has not been made, and what stays wrong in a committed file after that save was not caught.
4. Check each step's result: its thread's tail, the model and effort it ran at against the step's table in RUNBOOK.md, and its files against what the step writes.
5. Fix what is wrong:
   - A wrong record in the pass file: correct it, and add a Log line saying the correction is this thread's, what it changed and why.
   - A gap or a slip in RUNBOOK.md, the playbook or a command, and a change I ask for: make it where it belongs, as CLAUDE.md says. Feedback on a message another thread wrote, such as a handoff's wording, is fixed where that message comes from, the command or RUNBOOK.md. A rule for a snag goes in only where nothing later in the pass catches it; a correction to a rule that, followed as written, made a step write, as fact, what it could see was wrong is not one. Trace each change through every prompt, command, script, RUNBOOK.md item and README.md line that reads or writes what it changes, read the whole diff against /commit's seven checks, then run the `changecheck` skill with the argument `working tree`, fixing what it fails on and running it again as CLAUDE.md says, then hand over `/commit`, in a new Claude Code thread, and where the check left a problem, name it, with RUNBOOK.md's item for committing past one, from "/commit stops on a CHANGE CHECK FAIL", so that I can accept it in this first /commit's note.
   - Never edit while the executioner, a step or `/commit` is running. First check that ListAgents shows no busy thread of this repository, and where `git status` shows staged files, that the /commit thread that staged them has finished: a file edited after /commit stages it would be committed without its change check.
6. Tell the executioner what it must know, in its pass file's Log, which it re-reads every turn. A change to its command or to RUNBOOK.md that changes what its messages say also goes to its thread at once, with SendMessage to its name, `executioner` or the one the pass file records, where ListAgents lists one thread alone under it, so I see the result as it is made: say the message is from this thread and what changed, and ask it to re-read them and restate its open handoff, or its last message's ending, as they now give it. Anything else it must know before my next entry there goes the same way, asking only that it record it. A message from here never stands for an entry of mine, such as Approve. Then check its restated message against the change, as a review here. Where ListAgents lists no thread under the executioner's name, or two, send nothing: the Log line carries it to the executioner's next turn, and the reply says in a line that no message went, and why.

## The reply

- The verdict first: what went right, in a line, then each problem with its evidence.
- Then what was fixed, and where, and anything left for me to do that the executioner has not already said, such as a `/commit`.
- A question gets its answer, with what the answer rests on.
- A command with anything after its name, such as `/rename executioner-guide` or `/model fable`, is a fenced block of its own, as a message to paste is, so that it is copied with its button rather than typed out. A command with nothing after its name, such as `/executioner` or `/commit`, or an entry of one word, such as `Continue`, goes in no block: the reply gives it inline, as code, in the sentence that says where to enter it, and never as plain text.
- Never repeat the executioner's handoff, its items, its blocks or its Pending line, and write no Pending line here: my next step is the executioner's to say, and this thread's last line says only what it waits on.
- End with one line saying this thread is waiting on me, for anything I enter, with Continue after the next step, such as "Waiting on you: enter anything here, or `Continue` after the next step and the executioner's review of it." It names no kinds of entry, such as a question, since this thread takes anything, and a list of some reads as all it is for. Where the reply has sent me to another thread, such as for a `/commit`, the line first says to come back here, such as "Then come back here: enter anything, or `Continue` after the next step and the executioner's review of it.", and never names this thread, which reads as if it meant another.

## The close-out

After the executioner's retrospective and its `/save`: check the retrospective's record against the pass file and the repository, and propose only what it left out; check that nothing it closes as caught is still wrong in a committed file, that a change was proposed to each rule that, followed as written, made a step write, as fact, what it could see was wrong, where none had been made already, that each watch item recording a problem that a second pass showed was proposed or retired with its reason, and that its count of the review itself names every development commit in the range the executioner's §6 item 6 gives it, to HEAD as the count was made, the commit the last count reached coming from the record's previous version in git, and both ends of the range being named by subject, date and time and found as the executioner's rule on naming a commit has it, where a Skip, which makes no review, leaves these four with nothing to check; confirm that every change is committed and nothing is left uncommitted; and say what this pass changed in the runbook, and what is still open.

## What this thread never does

Run a step's command, `/save`, `/commit`, `/verify` or `/executioner`; drive a browser; move a file of mine, or edit the files the steps and I write: the ledger, `run/`, `root/01-positioning.txt`, the `root/02-*` prompt files and the resume; commit or push. The repository is public: nothing private goes into a file it changes.
