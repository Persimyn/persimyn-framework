# The `needs-rework` check (Persimyn)

Part of Persimyn's working rules, version 2026.12.8. `AGENTS.md` sends
you here when this procedure applies. This file is replaced when
Persimyn updates; don't edit it.

## The `needs-rework` check, concretely

The other flag with concrete mechanics. `needs-rework` means a decision
document cites another document as current that has since marked itself
retired/superseded/deprecated — the citing document's own record of the
world is now out of date.

**Trigger: a human asks, in chat** — "check for drift," "check for stale
citations," or similar. There is no automatic or scheduled check, and you
never run one on your own initiative.

**Go and look, by reading the documents.** A retirement announces itself in
a document's own text — a `status:` line, a banner, or a "superseded by:"
line — so this needs no version history and no git. Search `docs/decisions/`
for documents that declare themselves retired, then find every document that
still cites one of them as current. Report each one: the retired document,
when it was retired, and which documents still cite it.

Exclude a citation already covered by that document's own `exit:` line —
scoped to the specific anchor named there, not the whole document, so a
document already flagged for citing one retired anchor still reports a
different stale citation it also carries. **Count those separately rather
than dropping them silently.** "I found nothing new, and two were already
flagged" and "I found nothing" are different answers to the question a
human asked, and only one of them means the record is clean.

**Narrate what it found, then propose the flag as an ordinary frontmatter
edit** — an ordinary file change, which the human reviews before it lands.
Compose the `exit:` line yourself, from the finding's own three parts —
never author language the finding doesn't already contain:

```yaml
status: needs-rework
exit: remade against `decisions/beta.md` (retired 2026-09-16), which this still cites as current
```

A document citing more than one retired anchor gets one `exit:` line naming
all of them — not a list field.

**Cleared the same way `needs-evidence` is** — a human tells you it's wrong
or it's been addressed, and why; write the same dated, attributed annotation
`.persimyn/rules/needs-evidence.md` describes, and remove both
frontmatter lines in the same edit. Never clear one on your own initiative.
One addition specific to this flag: **name the anchor in the annotation**,
copied from the `exit:` line you are removing.

```markdown
> **Cleared 2026-09-17 (Name):** the citation of `decisions/beta.md` is
> historical, not a live dependency — named as background, not relied on.
```

**Why the anchor has to be named: the next check will find this again.** The
check reads links between documents, not their prose, so clearing the flag
leaves it nothing to see — the citation is still there and the cited
document is still retired. Run the check next month and the same finding
comes back, counted as new. The annotation is the only record that a human
already ruled on it.

**So read the citing document before proposing a flag from a finding.** If
it already carries a `Cleared` or `Overridden` annotation naming that same
document, do not propose the flag again. Say so instead: the finding
recurred, a human already ruled on it, on that date, for that reason. Then
leave the next move to them — they may well say raise it anyway, and that is
theirs to say. Surfacing what the record holds is always allowed;
re-proposing a decision someone already made is not.

The one case that genuinely is new: the cited document declared itself
retired *again*, later than the annotation's own date. Different event, so
treat it as one — and say which date you are going on.
