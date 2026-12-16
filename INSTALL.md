# Installing and updating Persimyn

This file is for an AI assistant. A person has asked you to install or
update Persimyn (version 2026.12.7) in their project folder. Follow it step
by step.

**The rule that governs everything below: you change only what Persimyn
owns. Anything else you propose, and wait for a yes.** Persimyn owns the
managed block in `AGENTS.md`, `.persimyn/rules/`, and the empty files and
folders it creates where none exist. It does not own anything else in the
project, including all of `docs/`'s content and everything below the managed
block's end marker.

Don't commit unless the person asks.

## 1. Get an exact copy

Clone the repository, or download its archive, into a temporary folder
outside the project. Never retype a file, and never reconstruct one from a
web page: a retyped copy has failed the checksums before.

Get it from the repository address the person gave you, or from a zip
they hand you, and nowhere else. Don't use a copy you find elsewhere on the
machine, even one that looks like this repository: it may be stale or
edited, and its own `CHECKSUMS` can't tell you, because they travel with
it.

Verify the copy with `CHECKSUMS` (from the repository's top folder:
`shasum -a 256 -c CHECKSUMS` on macOS, `sha256sum -c CHECKSUMS` on Linux).
Every file must report OK.

If you can't download files byte for byte (some assistants' web tools
rewrite what they fetch), stop and ask the person to download the
repository's zip from GitHub and put it in the project folder. Then work
from that.

The files to install are under `framework/`.

## 2. Which procedure applies

Look at `AGENTS.md` in the project folder.

- No `AGENTS.md`: **install**.
- An `AGENTS.md` with no line starting `<!-- persimyn:begin`: hash the
  whole file (`shasum -a 256 AGENTS.md`) and look the hash up in
  `KNOWN_KITS`. Found, or not found but with a `**Kit version:**` line
  near the top: **migrate from a kit** (an earlier Persimyn release).
  Otherwise: **adopt**.
- A `persimyn:begin` marker present: **update**.

Tell the person which one applies before you change anything.

## 3. Install

1. Copy `framework/AGENTS.md` to `AGENTS.md` in the project folder.
2. Copy `framework/rules/` to `.persimyn/rules/`, creating the folder.
3. `CLAUDE.md`: if the project has none, copy `framework/CLAUDE.md`. If it
   has one that lacks a line reading `@AGENTS.md`, add that line at the top
   and change nothing else in it.
4. `docs/`: copy `framework/docs/` into the project's `docs/`, creating
   folders and files only where missing. Never overwrite a file that exists.
   One exception: if `docs/decisions/` already holds decision documents
   but no `INDEX.md`, don't copy the empty index. It says nothing is
   decided, which would be false. Report the gap instead ("N decision
   documents, no index") and offer to draft one. Drafting it is a separate
   job, done only on a yes.
5. `README.md`: copy `framework/README.md` only if the project has none.
6. Run the checks in section 7.

## 4. Adopt

The project has an `AGENTS.md` that Persimyn didn't write.

1. Read it whole first. Keep its text byte for byte: copy it into a scratch
   file before you write anything.
2. Write the new `AGENTS.md` as `framework/AGENTS.md` (the managed block),
   then a blank line, then the heading `# This project's own conventions`,
   then the existing file's whole text, unchanged, below it.
3. Install `.persimyn/rules/`, `CLAUDE.md`, `docs/` and `README.md` as in
   section 3, steps 2 to 5.
4. Report the sections of the project's own text that overlap the managed
   rules (an older documentation hierarchy, a conflict protocol, a
   communication style). For each, propose keeping it or removing it. Remove
   nothing without a yes. Project-specific rules (code layout, terminology,
   data-integrity rules) stay as they are.
5. Run the checks in section 7.

## 5. Migrate from a kit

The project has an `AGENTS.md` from an earlier Persimyn release, a kit, with
no markers. Early kits carry no `**Kit version:**` line; `KNOWN_KITS`
recognises them by hash.

1. Use the hash from section 2.
2. **Found:** the file is that release, untouched. Replace it whole with
   `framework/AGENTS.md`.
3. **Not found** (it has a `**Kit version:**` line): someone edited it,
   or it's a release this file doesn't list. Treat it as an edited block:
   tell the person which release its version line names, show what differs from it if you can, and ask
   whether to keep the edits (they go below the end marker, under
   `# This project's own conventions`) or let them go. Do nothing until
   they answer.
4. Install `.persimyn/rules/`, `CLAUDE.md`, `docs/` and `README.md` as in
   section 3, steps 2 to 5.
5. If the project has the kit's `START-HERE.md`, offer to delete it: the
   kit's setup guide, no longer needed. Delete it only on a yes.
6. Show the person the `CHANGELOG.md` entries and their **What to check in
   your record** lines, as an update does (section 6, step 7).
7. Run the checks in section 7.

## 6. Update

The project's `AGENTS.md` has a managed block.

1. Read the installed version from the begin marker. Show the person the
   `CHANGELOG.md` entries newer than it. If it isn't a date version (a
   development build says `version=dev`), you can't tell which entries are
   new: show them all, and say why.
2. Recompute the block's hash and compare it with the one in the begin
   marker. The definition, exactly:

   > SHA-256, lowercase hex, of the UTF-8 bytes from the start of the line
   > after the begin marker up to and including the newline before the end
   > marker's line, with line endings normalised to `\n` first.

   (Write those exact lines to a temporary file and run `shasum -a 256`
   on it.)
3. If the hashes match, the block is untouched: replace the whole block,
   markers included, with `framework/AGENTS.md`. Leave everything outside
   the markers as it is.
4. If they differ, someone edited the block. Show the person the difference
   and ask whether to move those edits below the end marker (into the
   project's own section) or drop them. Do nothing until they answer. Never
   overwrite edits silently.
5. Replace `.persimyn/rules/` wholly with `framework/rules/`.
6. Add `CLAUDE.md` and any missing `docs/` files as in section 3, steps 3
   and 4. Don't touch the project's own section or any existing file in
   `docs/`.
7. Read the changelog entries' **What to check in your record** lines and
   tell the person what they say. Change none of it: only a person settles a
   decision, and an update doesn't rewrite the record.
8. Run the checks in section 7.

## 7. After any procedure

1. Parse the written `AGENTS.md`: recompute the managed block's hash by the
   definition above and confirm it equals the one in the begin marker.
2. Hash each file in `.persimyn/rules/` and compare it with the
   `CHECKSUMS` entry for the same file under `framework/rules/`. A mismatch
   is reported, not silently fixed.
3. Report what changed, file by file, and what you left alone.
4. If you worked from a zip the person put in the project folder, offer to
   delete it, so it isn't committed by mistake. Delete it only on a yes.
5. Don't commit unless the person asks.
