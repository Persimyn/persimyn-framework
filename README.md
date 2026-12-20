# Persimyn

Persimyn keeps a record of each decision, who made it and why. It also
captures the alternatives you set aside and any conditions you give for
reconsidering them. The record lives in plain Markdown files in your
project folder, where you and your assistants can read it.

Neither you nor your assistant remembers everything. Context gets
compressed, sessions end, and you switch between assistants. Persimyn's
working rules ask the assistant to offer to write down a choice while the
reasoning is fresh, and to wait for your yes. Weeks later, a new session,
another assistant or a colleague reads the same record you do, so you can
be unsure out loud: talk through three options, build one, and keep the
other two with the reason they lost.

[persimyn.com](https://persimyn.com) shows an example: a conversation, the
decision file it saved, and the same decision coming back three months
later.

This is version 2026.12.9.

## Install

Open your project folder with your assistant and say:

> Install Persimyn from https://github.com/persimyn/persimyn-framework
> into this folder, following its INSTALL.md.

To update an installed copy, say the same with *update* in place of
*install*. The assistant reads [`INSTALL.md`](INSTALL.md), which tells it
whether to install, adopt an existing `AGENTS.md`, or update, and asks you
before it changes anything it doesn't own.

## What it adds to a folder

- `AGENTS.md`: Persimyn's working rules, as a block between
  `<!-- persimyn:begin -->` and `<!-- persimyn:end -->` markers. The markers
  record the version and a hash of the block, so an update can tell whether
  anyone edited it. Anything you write below the end marker is yours.
- `CLAUDE.md`: a short file that pulls in `AGENTS.md` for Claude Code.
- `.persimyn/rules/`: procedure files the rules point to, read when they
  apply: writing a decision, keeping `NEXT_STEPS.md`, starting a project,
  and the two status flags with steps of their own. Persimyn owns them and
  replaces them on update.
- `docs/` with four folders (`decisions`, `foundation`, `explorations`,
  `raw`), each with a short README, and an empty `decisions/INDEX.md`. These
  are created only where missing. If `decisions/` already holds decisions
  but no index, the empty index is left out, since it would say nothing is
  decided; the assistant offers to draft one instead.
- A `README.md` template, only if the project has none. The rules offer to
  fill it in once you've said what the project is. `NEXT_STEPS.md` isn't
  installed: the rules create it when a plan is agreed.

An install or update never touches the content of your `docs/` folders, and
never touches anything below the managed block in `AGENTS.md`.

## Assistants

Tested in Claude Code, ChatGPT Work and Antigravity, with each assistant's
recommended model. Other assistants that read `AGENTS.md` may work, and
smaller models may follow the rules less reliably. An assistant that reads only the first part of
`AGENTS.md` isn't supported: the rules are written to be read whole.

## License

MIT. See [`LICENSE`](LICENSE).
