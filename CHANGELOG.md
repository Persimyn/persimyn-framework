# Changelog

Each entry says what changed and **what to check in your record**. An update
shows you the entries newer than your installed version and changes none of
your documents.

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
