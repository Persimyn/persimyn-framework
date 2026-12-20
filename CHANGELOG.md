# Changelog

Each entry says what changed and **what to check in your record**. An update
shows you the entries newer than your installed version and changes none of
your documents.

## 2026.12.9

- **Your reasons, not the assistant's.** Before filing a decision, the
  assistant now shows the reasons it will record, and records only reasons
  you gave or agreed to. If there are none, the record says so. An
  alternative is recorded as set aside only if it shaped the choice.
  Options you only asked about, and examples the assistant offered, are
  left out, and the assistant tells you what it left out.
- **Shorter decision lines.** A `**Decision**:` line is now one sentence
  of 40 words or fewer, with the detail in the document. The index quotes
  each line and is read at the start of every session, so long lines cost
  context every time.
- **README.** "Only you settle it" is now "wait for your yes": the rules
  ask the assistant to wait, and nothing enforces it.
- **What to check in your record:** nothing has to change. Earlier
  decisions may include reasons the assistant supplied, or decision lines
  over 40 words. They can stay as they are, or be trimmed the next time
  you amend them.

## 2026.12.8

- **An issue form.** Reports on GitHub now use a short form: which
  assistant and model, which Persimyn version, what you were doing, and
  what happened. It lives in the repository and isn't installed into
  projects.
- **README.** Links to persimyn.com for an example of a saved decision.
- No change to the rules. Nothing to check in your record.

## 2026.12.7

- **README wording.** The README now says Persimyn records what was
  decided, who decided it and why, the alternatives set aside, and any
  conditions you give for reconsidering them, matching the rules since
  2026.12.6. No change to the rules. Nothing to check in your record.

## 2026.12.6

- **Fewer questions about a "no".** When a decision sets something aside,
  the assistant records its kind of "no" and what would reopen it only if
  you said them, and no longer asks when you didn't. Options you only
  explored, and wording changed while drafting, aren't recorded as
  rejected. Nothing to check in your record, though earlier decisions may
  carry "still unspecified" lines from the old question; they can stay or
  go.

- **Asking before changing someone else's decision.** Before amending a
  decision whose `owner:` line names someone else, the assistant says whose
  it is and asks whether you're changing it or putting your view to them.
  Either is your choice. `needs-reconciliation` is raised only when the
  people involved say they disagree and are leaving it for later.

- **No amendments for changes made while drafting.** A decision changed in
  the same conversation that recorded it is edited in place, without
  strikethrough or an amendment note. Once it was recorded in an earlier
  conversation, or someone else may have read it, changes are amendments,
  as before.

## 2026.12.5

- **A new address.** Persimyn moved to
  https://github.com/persimyn/persimyn-framework. The old address still
  redirects, and this update writes the new one into your `AGENTS.md`.
  Nothing to check in your record.

## 2026.12.4

- **A shorter block.** The rules in `AGENTS.md` go from 340 lines to 186,
  leaving more room for your own instructions below them. Three sections
  move into `.persimyn/rules/`, unchanged, and the block says when to read
  each: `writing-decisions.md` (writing, amending and retiring decisions),
  `next-steps.md` (keeping `NEXT_STEPS.md`) and `starting.md` (a new
  project, and material someone gives you). The rest is reworded more
  briefly, with the same rules.
- **Asking, not guessing, about a "no".** When a decision sets something
  aside and nobody said what kind of "no" it is or what would reopen it,
  the assistant now asks rather than picking one.
- **One name per person.** If the person deciding already appears in an
  `owner:` line, the assistant uses that name exactly, so different
  assistants don't record the same person under different names.

**What to check in your record:** nothing needs changing. If different
names for the same person already appear in your `owner:` lines, you may
want to make them match.

## 2026.12.3

- **No build date in the block.** The line "These rules were written here
  on …" is gone. In a release it gave the day the release was built, not
  the day the rules reached your project, and it changed the block on every
  release. The version line says which release you have.
- **Updating from a development build.** `INSTALL.md` now says what to do
  when the installed version is `dev`: show every changelog entry, and say
  why.
- **The zip after an install.** If the assistant worked from a zip you put
  in the project folder, it now offers to delete it once it's done, so it
  isn't committed by mistake.

**What to check in your record:** nothing. The rules are unchanged.

## 2026.12.2

- **Where the copy comes from.** `INSTALL.md` now says to get the framework
  only from the repository address you gave, or from a zip you hand over,
  never from a copy the assistant finds elsewhere on your machine. A local
  copy may be stale or edited, and its `CHECKSUMS` travel with it, so they
  can't show that. In testing, an assistant that couldn't reach GitHub
  installed from a clone it found on disk instead of asking for the zip.

**What to check in your record:** nothing. This release changes how the
framework is installed, not the rules.

## 2026.12.1

First version of the framework as a repository, written against the
`kit-rc5` zip it replaces.

- **A managed block.** `AGENTS.md` now holds Persimyn's rules between
  `<!-- persimyn:begin version=… sha256=… -->` and `<!-- persimyn:end -->`
  markers. The begin marker records the version and a hash of the block, so
  an update can tell an untouched block from an edited one. Everything below
  the end marker belongs to the project.
- **Two procedures moved out of the block** into `.persimyn/rules/`: the
  `needs-evidence` loop and the `needs-rework` check. The block keeps a short
  trigger for each, and tells the assistant to read the file when it applies.
- **The one law moved to the top.** *The rule that matters most here* now
  follows the description of the repository, ahead of the session-start
  rules. Its text is unchanged.
- **Three housekeeping rules:** the index quotes a decision's current
  wording only; a block leaves `NEXT_STEPS.md` in the same edit that closes
  its last step; when you commit work another assistant wrote, credit it in
  the commit message with a co-author line.
- **The version line is renamed** from `**Kit version:**` to
  `**Persimyn version:**`, and the header names the setups in use, Claude
  Code and ChatGPT Work.

**What to check in your record:**

- An `INDEX.md` whose summaries still carry struck-through wording or
  amendment notes. The new rule quotes only the current `**Decision**:` line.
- `NEXT_STEPS.md` blocks whose steps are all done. The new rule removes a
  block in the edit that closes its last step.
