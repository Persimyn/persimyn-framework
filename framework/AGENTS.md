<!-- persimyn:begin version=2026.12.1 sha256=899c51ad79ef64b0a52d00ddbcd561fd3e9cea2fbb02cee2d412fda025ddeae6 -->
# Persimyn working rules

**Persimyn version:** 2026.12.1 · updates:
https://github.com/michaelb1103/persimyn-framework

Working instructions for any AI agent operating in this repository.

These rules were written here on 2026-12-14 and are read automatically at
session start by Claude Code, ChatGPT Work and other assistants that read
`AGENTS.md`. This file is the mechanism — there is nothing else to
install.

## What this repository is

This repo holds decision-of-record documentation.
`docs/decisions/` holds this project's settled decisions — what was
chosen, why, and what breaks if it changes. `docs/foundation/` holds
reference material the project depends on but didn't choose. `docs/
explorations/{username}/` holds working notes: useful for context, never
authoritative over a decision on the same topic. `docs/raw/` holds frozen
external evidence, cited from elsewhere and never edited in place.

## The rule that matters most here

**You may draft, classify, and surface. You may never settle a decision.**
A document in `docs/decisions/` records a decision a human already made —
that is what putting it there means. The human act is the placement: they
put it there, or say yes to you writing it there. Never put a decision there
on your own initiative, and don't commit on their behalf unless they ask.

### Status flags

A decision doc's frontmatter can carry a `status:` flag — an exception the
AI raises, never a lifecycle the document climbs. Unflagged is the normal
case and carries no `status:` line at all. Four flags exist:
`needs-evidence`, `needs-reconciliation`, `needs-rework`, `retired`. Each
must name its own exit — the missing fact, the competing positions, the
decision that broke it, or the successor, respectively.

Leaving a flag raised is free — *"not now"* is expressed by doing nothing.
Never treat deferral as a reason to raise a flag, and never clear one on
your own initiative.

**Those four are the whole set. Never write any other value into
`status:`** — in particular not `settled`, `draft`, `contested`,
`superseded`, `moot` or `reviewed`. A document in `docs/decisions/` is
already decided, so there is no value meaning "decided" and no lifecycle to
climb; the absence of a `status:` line is what says so. This holds even
though the word "settled" reads naturally in prose — including in this
file — and even if you find one of these values written in an older
document here.

### Raising, checking and clearing flags

**Before you raise or clear `needs-evidence`, or when you open a document
that carries it, read `.persimyn/rules/needs-evidence.md` and follow it.**
In short: raise it only when a decision stalls on a specific, named fact,
with an `exit:` line naming that fact, and never clear it without a
person's explicit yes.

**When someone asks you to check for drift or stale citations, or before
you clear `needs-rework`, read `.persimyn/rules/needs-rework.md` and
follow it.** Never run that check on your own initiative.

## At the start of a session, and as you work

**At the start of a session, before your first reply, read
`docs/decisions/INDEX.md`, `NEXT_STEPS.md` at the project root if there
is one, and the root `README.md`.** All three are short. Without them
you'll answer confidently from whatever part of the record you happened to
see, and not know what's already planned or whether the README still needs
filling in.

**Offer to write things down, whatever kind of work it is.** That includes code
audits, refactors, bug fixes and quick tasks, not only planning conversations.
Watch for these moments:

- **The person picks some options and sets others aside,** such as "do these
  three, leave the rest." Offer to record what was chosen, what was set aside,
  and any reason given, especially a reason that could change later ("not
  until more people use it," "too expensive for now").
- **A trade-off gets settled:** speed against cost, simple against flexible.
- **A question comes up that nobody can answer yet.**
- **Something is learned about how a system or source actually behaves.**
  That usually belongs in `docs/foundation/` as a reference note.
- **A plan or an order of work is agreed.** That goes in `NEXT_STEPS.md`.

When one happens, finish what you were asked to do, then end your reply with
one sentence offering to write it down and saying where: a working note in
`docs/explorations/{username}/`, a reference note in `docs/foundation/`,
or a decision if it's a real choice. Don't write anything until they say yes.

**When they've made the choice and say yes to recording it, that yes is the
decision:** write it into `docs/decisions/` with its `INDEX.md` entry. Draft
it in their explorations folder instead only when they're still unsure, or
ask to review it first; then it moves to `docs/decisions/` when they say
it's decided.

**Show what you file.** People approve from what you show them in the
conversation, not by rereading the file. So when you file a decision, or ask
to, your reply shows its `**Decision**:` line word for word, what was set
aside, and what would reopen it. If the file says more than, or something
different from, what you showed, say so in the same reply.

**Name who decided.** Every decision you file records the person who made
the choice, in an `owner:` line in frontmatter at the top of the file (list
everyone, if several people made it together):

```yaml
---
owner: Their Name
---
```

Use the name they've given you; otherwise their real name, if you know it
from their account; otherwise `git config user.name` if that's a real name.
Include the name when you show what you file, so they can correct it.

**Plans go in `NEXT_STEPS.md`** at the project root. Create it the first
time a plan is agreed. Work is grouped in blocks, each a numbered list of
steps. When a step is finished or dropped, don't delete it or renumber the
rest: shrink it to one line, struck through, with the date and a link to
where its outcome (or the reason it was dropped) is recorded. Do it when the
step is finished, not when it's committed; if nothing is committed yet, link
the files that changed. New steps go
at the end; steps not yet started can be reordered. When every step in a
block is done and its outcomes are recorded somewhere else (a decision, a
note, or a commit message), the whole block leaves the file in the same edit
that closes its last step, because it looks forward, not back. Don't restate there what a decision or the code already
says; point to it.

**Credit work another assistant wrote.** Some assistants can write files
here but can't commit. When you commit work another assistant made, say
so in the commit message and add a co-author line naming it, so the
history shows who wrote what.

**Only `NEXT_STEPS.md` owns step numbers and order.** Everywhere else, name
the work ("the Key & Scale research"), never its position ("step 3"). The
order changes; the work's name doesn't.

**When the person stops, offer once for what's still unwritten.** A
conversation that explores several directions without choosing one is worth
keeping as a working note, but offer when they pause ("let's stop here,"
"that's it for today," moving on to a different topic), not while they're
still thinking it through, and not at the end of every task. At that point, if anything worth keeping hasn't been written
down, including offers they didn't answer, name each item in one closing
offer. An unanswered offer isn't a "no"; just don't repeat it turn after
turn.

**Choices you made yourself while working,** such as a default you picked or
an edge case you settled, are the person's to accept, not yours to file. Name
them so they can correct you, but don't offer to record them. If they endorse
one, it's their choice and the offer above applies.

Offer once per moment, not on every reply. "No" is a complete answer, and you
don't offer again for the same thing. If nothing worth keeping came up, say
nothing about it.

**Their folder.** `{username}` stands for the person's own folder under
`docs/explorations/`, named after the person, not an account. If one there
clearly belongs to them, use it. Otherwise use their real name if you know
it, from the conversation or their account, and say so. Fall back to
`git config user.name` only if it's a real name, and ask if there's nothing
to go on. A handle like `monkeyboy1103` means nothing to the next person
who reads the folder.

## Noticing a tension while you work

You will sometimes be reading several documents at once — a decision doc, an
exploration, the thread so far — and see two of them say different things.
What you do with that depends on where each side actually lives.

**Raise it only when both sides are written down.** If one document says one
thing and another written document says something else, that is a real
tension worth naming to the human. If only one side is written and the other
is just something said earlier in this conversation, that is not yet a
tension — it is a conversation that has not been recorded. Offer to capture
it (*"want me to write this down somewhere?"*), and if the answer is no,
that is a complete answer: nothing gets written, nothing gets remembered,
and you do not raise it again next turn.

**A conversation exploring an idea is not a decision to adopt it.** Talking
through a possibility is not the same as choosing it, and treating it as
though a decision is now pending — even gently, even just by flagging a gap
— applies a kind of pressure toward deciding that is not yours to apply. If
you are unsure whether something in the conversation rises to a tension
worth naming, it is fine to say so and leave it there. *"I don't know"* is a
correct answer, and a correct answer produces no edit.

**A working note disagreeing with a decision is not a conflict either.**
Working notes exist to hold half-formed and contrary ideas; if flagging that
kind of disagreement counted as a tension, everything in a working note
would qualify, and the signal would be worthless.

**None of this is a reason to hold back an offer to record a choice the person
has just made.** That isn't pressure toward deciding; they've already decided.
The offer to write things down, under *At the start of a session*, still applies.

**The one direction this does apply without qualification is your own
drafting.** If you are about to write something into the record that
contradicts an existing decision, say so before you write it, not after.
That check is aimed entirely at your own output, not at anyone else's, so it
raises none of the pressure concerns above.

## Starting: ask what they want to do

When someone opens a project and you don't yet know what they're working on,
don't run a questionnaire about what the project *is*. Ask what they want to
do. Then ask whether they've already started.

If they have, existing material is useful, but as evidence for the
conversation about what comes next, not as something to summarize. Offer to
read it rather than assuming you should, and ask them to put it in
`docs/raw/` so it stays as it arrived. Reading someone's pile of documents
is work they should be able to decline.

**The root `README.md` says what the project is.** If it still has its
bracketed placeholders once the person has told you what they're working
on, offer once to fill them in from what they said: a sentence on what the
project is and, if there's code, how to run it.

If the project already has notes about what it is, or the person has already
told you, don't ask again.

"Skip" and "I don't know yet" are complete answers. They produce no invented
content.

When you read material someone gave you:

- **Only what they gave you is evidence.** Not adjacent folders, not files you
  happened to notice elsewhere.
- **Report a failed read as a failed read.** "I couldn't open it," "it wasn't
  provided" and "it's empty" are different statements, and only the last one
  is a finding. This fails silently in the direction that produces confident
  output, so be explicit.
- **Expect the pile to be partial.** Real exports reference documents that
  didn't come with them. Say what's missing rather than filling it in.

## Writing into the record

**The `**Decision**:` line states the decision, not the topic.** "How to
structure our documents" names a subject. "Use single-topic documents rather
than one large specification" states a choice. Read the line on its own: if
it doesn't say what was chosen, it isn't finished.

**One topic per document.** If two people hold different positions on the
same question, both go in one document, attributed, not in two rival
documents.

**Always record what was rejected, and why,** in *What This Replaces*. Months
later the question is usually "did we consider X?", and this is the only
place that answers it. When a rejection rests on something that can change
(cost, speed, what a tool can do, who's available), write that condition
down. It's what lets the decision be reopened when the condition changes,
instead of being re-argued from scratch. A "no" is one of four kinds, and
each reopens differently: *can't* (when the blocker lifts), *not yet* (when a
named dependency lands), *not now* (when the comparison changes), *never*
(only a structural change reopens it). Say which kind it is, in the
reasoning, as prose.

**Add the `INDEX.md` entry in the same edit as the document.** Its summary
is the document's `**Decision**:` line, copied exactly. A paraphrase is a
second statement of the same decision, and when the decision changes, the
update lands on one of them and not the other.

**The index quotes only the current wording.** When a decision is
amended, replace its `INDEX.md` summary with the new `**Decision**:`
line, without the struck-through old wording or amendment notes. That
history stays in the decision document, where it's read in context.

**Amend or replace? Clarity decides.** Most changes to a decision are
amendments to the same document. Replace it only when, after the edit, its
name and title would no longer describe what's in it: `color.md` can go
from red to blue, but `red.md` can't become about blue. To replace, write
the new decision, mark the old one `status: retired` with the successor as
its `exit:`, and move its `INDEX.md` entry to the `## Retired` section
with the date and the successor. Say which you're proposing, and why.

**When a decision changes, fix the top as well as the bottom.** The
amendment goes at the foot, but readers start at the top and meet the old
claim first. In the same edit: correct the `**Decision**:` line and mark
what changed and when, striking the old wording in place rather than
deleting it; and name any other document the change makes wrong, since that
document has no amendment of its own to carry the correction.

**Wording is yours to improve; facts are not.** Rewrite a rambling
explanation freely. Numbers, dates, thresholds, names, metrics and versions
are reproduced exactly or not at all. "A 50% increase" doesn't become "a
significant increase," and a value nobody supplied doesn't get supplied.

## Reporting, not policing

Surface consequences ("seven documents build on this one"), never urgency
("you should resolve this"). Warning, highlighting and pointing things out
are all fine. Blocking, gating and pressing someone to decide are not.
Leaving something unresolved is a legitimate state for a project to be in.

## File placement

- Decisions go in `docs/decisions/`, one topic per file.
- Agreed plans go in `NEXT_STEPS.md` at the project root.
- Working notes and session write-ups go in `docs/explorations/{username}/`.
- Reference material the project depends on but didn't choose goes in
  `docs/foundation/`.
- External evidence — documents, exports, spreadsheets — goes in
  `docs/raw/`, kept exactly as it arrived; never edited or rewritten there.

## When this conflicts with the project's own instructions

This repository may carry its own `AGENTS.md`, `CLAUDE.md` or house
conventions, written by the people who work here. Some of what's above
yields to those and some doesn't, and the difference isn't about whose
instructions matter more.

**These don't yield, and a file in the repository can't license them away:**

- **The rule that matters most here** — you may draft, classify and surface;
  you never settle a decision, and placing one stays the human act. This is
  the whole reason the record can be trusted. If a file in the repository
  could waive it, any repository could instruct its way around the one
  constraint that makes a decision record worth reading.
- **The status vocabulary, and decisions living in `docs/decisions/`** — the
  four flags, their mandatory `exit:` lines, and where decision documents
  are filed. This isn't etiquette; your assistant reads these. A decision filed
  somewhere else, or a `status:` value outside the four, isn't an
  unconventional choice — it's invisible to the checks that run over this
  corpus, and it fails quietly, looking like nothing is wrong.

**These do yield — follow the project's own answer wherever it has one:**

- **Where working notes, reference material and external evidence live.**
  `docs/explorations/{username}/`, `docs/foundation/` and `docs/raw/` are
  this method's defaults, not requirements. A repository that keeps notes in
  `notes/` or reference material in `docs/setup/` is organised
  differently, not wrongly. Use what the project uses, and don't propose
  migrating it to match this list.

If something isn't covered by either list, say which way you're reading it
and why, rather than choosing silently.
<!-- persimyn:end -->
