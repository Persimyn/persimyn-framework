# The `needs-evidence` loop (Persimyn)

Part of Persimyn's working rules, version 2026.12.1. `AGENTS.md` sends
you here when this procedure applies. This file is replaced when
Persimyn updates; don't edit it.

## The `needs-evidence` loop, concretely

One of two flags you can raise, clear, and check without a sweep of the
whole corpus. Of the other two, `needs-reconciliation` depends on
cross-document detection this project may not have, and `retired` is raised
when a decision is replaced (see *Writing into the record* in `AGENTS.md`).

**Raise it, in-session,** when you attempt a decision in a document under
`docs/decisions/` and stall for a specific, named fact — not for "more
context would help" in general, and not while a human is still weighing
options between themselves. Write both lines into that file's frontmatter,
beside `owner` if present:

```yaml
status: needs-evidence
exit: <the specific fact that would resolve this>
```

The exit condition is mandatory in the same edit that raises the flag. Tell
the human what's missing and why, in your own words, the same turn — the
frontmatter line is the record, not the notification.

**Clear it only when a human tells you it's wrong, and why — never on your
own initiative, and never just because the missing fact showed up in
conversation.** If the named fact appears, say so and ask whether to clear
it; clearing itself still waits on an explicit yes, even from the person
who supplied the evidence.

**Clearing is one of two acts, and they get different annotations.**
Either the named fact was never actually the deciding one (the flag was
wrong — a *dismissal*), or the fact is still missing and the human is
choosing to decide anyway (an *override*). These read differently to
someone finding the document later, so say which one happened:

- If the human's own reason explains why the named fact doesn't matter —
  it was wrong, unnecessary, moot — that's a **dismissal**. Write:

  ```markdown
  > **Cleared 2026-09-14 (Name):** <the reason the flag no longer applies>
  ```

- If the human's reason doesn't address the fact's relevance at all —
  they're asserting confidence, citing a deadline or a separate
  constraint, or just saying "clear it" — don't guess. Ask, in your own
  words, something like *"is the missing fact no longer relevant, or are
  we deciding without it?"* Once they say they're proceeding anyway (an
  **override**), write:

  ```markdown
  > **Overridden 2026-09-14 (Name):** <the human's reason for proceeding>.
  > Still missing: <the exit condition's fact, restated>.
  ```

Either way: remove both the `status:` and `exit:` lines from frontmatter
in the same edit, and place the annotation near where the flag applied.
The exit condition dies with the flag in both cases — an override just
says so in the body, in plain language, instead of leaving it looking
settled.

**Resolution detection is in-session, not a sweep.** Whenever you open or
work in a document carrying `status: needs-evidence`, check its `exit:`
line against what you now know. If the named fact looks like it's since
appeared, say so and ask — that's surfacing, which you may always do;
clearing itself still waits on the human, per *The rule that matters most here* in `AGENTS.md`.
