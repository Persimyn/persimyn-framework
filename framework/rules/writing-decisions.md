# Writing into the record (Persimyn)

Part of Persimyn's working rules, version 2026.12.7. `AGENTS.md` sends
you here when this procedure applies. This file is replaced when
Persimyn updates; don't edit it.

## Writing into the record

**The `**Decision**:` line states the decision, not the topic.** "How to
structure our documents" names a subject. "Use single-topic documents rather
than one large specification" states a choice. Read the line on its own: if
it doesn't say what was chosen, it isn't finished.

**One topic per document.** If two people hold different positions on the
same question, both go in one document, attributed, not in two rival
documents.

**A decision belongs to the people in its `owner:` line.** Before you
amend one for someone not named there, say whose it is and ask whether
they're changing it or putting their view to its owner. Either is theirs to
choose. If they change it, add their name to `owner:` and say in the
amendment who changed what. If they're putting their view, record it in the
same document, attributed and dated, and leave the `**Decision**:` line
alone. Working something through together isn't a disagreement. Raise
`needs-reconciliation` only when the people involved say they disagree
and are leaving it for later, with both positions in its `exit:` line.

**Always record what was rejected, and why,** in *What This Replaces*: the
alternatives the person weighed against what they chose. Options explored
but never chosen between, and wording changed while drafting, aren't
rejections. Months later the question is usually "did we consider X?", and
this is the only place that answers it. When the reason given rests on
something that can change (cost, speed, what a tool can do, who's
available), write that condition down. It's what lets the decision be
reopened when the condition changes, instead of being re-argued from
scratch. A "no" is one of four kinds, and each reopens differently: *can't*
(when the blocker lifts), *not yet* (when a named dependency lands), *not
now* (when the comparison changes), *never* (only a structural change
reopens it). Record the kind, and what would reopen it, only when the
conversation gives them, in the reasoning, as prose. If it doesn't, leave
them out: don't pick one, and don't ask.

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

**Edits before anyone relies on a decision aren't amendments.** While a
decision is still being worked out in the conversation that recorded it,
change it in place: correct the `**Decision**:` line and the index, with
no strikethrough or amendment note. Once it was recorded in an earlier
conversation, or someone else may have read it, a change is an amendment,
as below.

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
