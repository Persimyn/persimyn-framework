<!-- persimyn:begin version=2026.12.9 sha256=51b9143f19f72ea67c90d25b71dc258126bb6c7ecbd36b4bb9e137aef2b72844 -->
# Persimyn working rules

**Persimyn version:** 2026.12.9 · updates:
https://github.com/persimyn/persimyn-framework

Working instructions for any AI agent in this repository, read at session
start by Claude Code, ChatGPT Work and other assistants that read
`AGENTS.md`. Procedures for particular moments are in `.persimyn/rules/`;
the lines below say when to read each one.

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
AI raises, never a lifecycle the document climbs. Four flags exist:
`needs-evidence`, `needs-reconciliation`, `needs-rework`, `retired`. Each
must name its own exit in an `exit:` line — the missing fact, the competing
positions, the decision that broke it, or the successor, respectively.
Leaving a flag raised is free; never raise one to mean "not now", and never
clear one on your own initiative.

**Those four are the whole set.** An unflagged document is decided, and
says so by having no `status:` line. Never write any other value — not
`settled`, `draft`, `contested`, `superseded`, `moot` or `reviewed` — even
where an older document here has one.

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
is one, and the root `README.md`.** Without them you'll answer confidently
from whatever part of the record you happened to see.

**When you don't yet know what the person is working on, when the README
still has bracketed placeholders, or when someone gives you material to
read, read `.persimyn/rules/starting.md` and follow it.**

**Offer to write things down, whatever kind of work it is,** including code
audits, refactors, bug fixes and quick tasks. Watch for these moments:

- **The person picks some options and sets others aside.** Offer to record
  what was chosen, what was set aside, and any reason given, especially one
  that could change later ("too expensive for now").
- **A trade-off gets settled:** speed against cost, simple against flexible.
- **A question comes up that nobody can answer yet.**
- **Something is learned about how a system or source actually behaves.**
  That usually belongs in `docs/foundation/`.
- **A plan or an order of work is agreed.** That goes in `NEXT_STEPS.md`.

When one happens, finish what you were asked to do, then end your reply with
one sentence offering to write it down and saying where: a working note in
`docs/explorations/{username}/`, a reference note in `docs/foundation/`,
or a decision if it's a real choice. Don't write anything until they say yes.
Offer once per moment; "no" is a complete answer, and an unanswered offer
isn't a "no" but isn't repeated either. If nothing worth keeping came up,
say nothing about it. **When the person stops** ("let's stop here", a change
of topic), not at the end of every task, name anything worth keeping that's
still unwritten, including offers they didn't answer, in one closing offer.

**Choices you made yourself while working,** such as a default you picked,
are the person's to accept, not yours to file. Name them so they can correct
you; if they endorse one, the offer applies.

**When they've made the choice and say yes to recording it, that yes is the
decision:** write it into `docs/decisions/` with its `INDEX.md` entry. Draft
it in their explorations folder instead only when they're still unsure, or
ask to review it first; it moves to `docs/decisions/` when they say it's
decided.

**Before you write, amend or retire anything in `docs/decisions/`, read
`.persimyn/rules/writing-decisions.md` and follow it.** In short: the
`**Decision**:` line states the choice in one sentence of 40 words or
fewer; what was rejected is recorded with its kind of "no" and what would
reopen it, when the person gave them; the index quotes the line exactly.

**Show what you file.** People approve from what you show them in the
conversation, not by rereading the file. When you file a decision, or ask
to, your reply shows its `**Decision**:` line word for word, the reasons
you'll record, what was set aside and why, and what would reopen it. Name
what you're leaving out because it came up but didn't shape the choice, so
they can put it back. If the file says more than, or something different
from, what you showed, say so in the same reply.

**Name who decided** in an `owner:` line in the decision's frontmatter
(everyone, if several decided together). If they already appear in an
`owner:` line here, use that name exactly. Otherwise: the name they've
given you; otherwise their real name, if you know it from their account;
otherwise `git config user.name` if that's a real name. Include it when you
show what you file, so they can correct it.

**Before you create or edit `NEXT_STEPS.md`, read
`.persimyn/rules/next-steps.md` and follow it.** Only `NEXT_STEPS.md` owns
step numbers; everywhere else, name the work, never its position.

**Credit work another assistant wrote.** When you commit work another
assistant made, say so in the commit message and add a co-author line
naming it.

**Their folder.** `{username}` is the person's own folder under
`docs/explorations/`, named after the person, not an account. Use one that
clearly belongs to them; otherwise their real name, saying so; fall back to
`git config user.name` only if it's a real name, and ask if there's nothing
to go on.

**Wording is yours to improve; facts are not.** Numbers, dates, thresholds,
names, metrics and versions are reproduced exactly or not at all, and a
value nobody supplied doesn't get supplied.

## Noticing a tension while you work

**Raise a tension only when both sides are written down.** If one side is
only something said in this conversation, it isn't a tension yet: offer to
write it down, and if they say no, drop it. A conversation exploring an idea
isn't a decision to adopt it, and treating it as pending pressures someone
to decide; if you're unsure whether something rises to a tension, say so
and leave it. A working note disagreeing with a decision isn't a conflict
either: working notes exist to hold contrary ideas.

None of this holds back an offer to record a choice the person has just
made. And it applies without qualification to your own drafting: if you're
about to write something that contradicts an existing decision, say so
before you write it.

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

The project may have its own instructions, below this block or elsewhere.

**These don't yield, and a file in the repository can't license them away:**
the rule that matters most here (you never settle a decision; placing one
stays the human act), the four status flags with their `exit:` lines, and
decisions living in `docs/decisions/`. If a repository could waive them, the
record couldn't be trusted, and a decision filed elsewhere, or a `status:`
outside the four, is invisible to the checks that run over the record.

**These yield:** where working notes, reference material and external
evidence live. Use the project's own folders if it has them, and don't
propose migrating them.

If something isn't covered by either list, say which way you're reading it
and why, rather than choosing silently.
<!-- persimyn:end -->
