# Agent Instructions Standard (AGENTS.md)

**Status:** Going-forward ecosystem standard. Advisory in `docs-check` until the fleet rollout is done (section 6).
**Applies to:** every `sk*` repo, every `-skworld-io` site repo, `sk-standards` itself, and every host an agent runs on (user-level instructions, section 1.1).
**Updated:** 2026-12-02: `AGENTS.md` is the only instructions file at every level (repo, user, host), the user-level `CLAUDE.md` shim is retired, and every host sets the Claude Code `cc-plugin-agents-md` option (section 1.1).
**Canonical-home:** <https://github.com/smilinTux/sk-standards/blob/main/standards/AGENT_INSTRUCTIONS_STANDARD.md>
**Related:** [SK_REPO_DOC_STANDARD](./SK_REPO_DOC_STANDARD.md) (the human doc set; this standard is its agent-facing companion) · [TESTING_AND_CI_STANDARD](./TESTING_AND_CI_STANDARD.md) (the commands an agent must run) · [DOCS_FRESHNESS_STANDARD](./DOCS_FRESHNESS_STANDARD.md) (the gate that reports it).

> One sentence: **`AGENTS.md` is the only agent instructions file, for every agent, host and
> repo: one at each repo root, one per user at `~/AGENTS.md`, and no `CLAUDE.md` or other
> tool-specific copy anywhere, not even as a shim.**

---

## 0. Why one file, and why this one

Most of our work in a repo is done by agents: Claude Code, Codex, Pi, OpenCode, Hermes
and the T3 sessions that drive them. Each tool used to want its own file (`CLAUDE.md`,
`GEMINI.md`, `.cursorrules`, `.github/copilot-instructions.md`), and the copies drift.
Before this standard, repos had a `CLAUDE.md` only (so Codex and Pi workers never saw
the rules), an `AGENTS.md` only, or both with different content.

`AGENTS.md` is the tool-neutral name every one of those runtimes reads, Claude Code
included. Claude Code reads it through its built-in `cc-plugin-agents-md` plugin, whose
`instructionFiles` option decides how it treats `CLAUDE.md`. With the default,
`claude-md-or-agents-md`, the plugin skips **every** `AGENTS.md`, the user's global one
included, whenever a `CLAUDE.md` exists anywhere up the tree from the working directory. One
stray `CLAUDE.md` therefore hides all the real rules from Claude sessions, silently.

Three consequences follow, and they are the rule (decision of 2026-12-02):

1. **`AGENTS.md` is the only agent instructions file**, for every agent, host and repo.
2. **No `CLAUDE.md` anywhere: not in a repo, not at user level (`~/.claude/CLAUDE.md`),
   and not as a one-line shim** such as `@~/AGENTS.md`. The same applies to every other
   tool-specific file: delete it, move its content into `AGENTS.md`.
3. **Every host sets `instructionFiles` to `claude-md-and-agents-md`** (section 1.1), so
   that a `CLAUDE.md` that has not been folded in yet, or one in a third-party checkout,
   can no longer hide `AGENTS.md`.

## 1. Location and scope

| Rule | Detail |
|---|---|
| Root file | `AGENTS.md` at the repo root. MUST exist. |
| Nested files | A subtree with genuinely different rules (a vendored app, a site under `site/`) MAY have its own `AGENTS.md`. The nearest file to the edited path wins, so a nested file states only what differs and links the root one. |
| Forbidden | `CLAUDE.md`, `GEMINI.md`, `.cursorrules`, `.cursor/rules/`, `.github/copilot-instructions.md`, `.windsurfrules` anywhere in the tree. |
| Personal overrides | A person's or agent's own preferences live in their user-level `~/AGENTS.md` (section 1.1), never in the repo. |
| Public repos | `AGENTS.md` is public. It follows the same privacy rules as the README (section 3, item 6). |

### 1.1 User level and hosts

The same rule holds outside repos. On every host an agent runs on:

| Rule | Detail |
|---|---|
| User-level file | `~/AGENTS.md` is the single source of a user's (or agent's) global instructions, for every runtime. |
| No user-level `CLAUDE.md` | No `~/.claude/CLAUDE.md`, and no shim in it that imports `~/AGENTS.md` (`@~/AGENTS.md`). The shim existed only to work around the plugin default below; with the option set it is redundant, and a `CLAUDE.md` up the tree is what triggers the skip in the first place. |
| Claude Code option | Set `instructionFiles` of the built-in `cc-plugin-agents-md` plugin to `claude-md-and-agents-md` on every host, for every user that runs Claude Code: `echo '{"instructionFiles":"claude-md-and-agents-md"}' \| claude plugin configure cc-plugin-agents-md@builtin --values-stdin`. The default `claude-md-or-agents-md` skips every `AGENTS.md` whenever a `CLAUDE.md` exists up the tree. |
| Work roots outside home | The plugin walks up from the working directory only; it does not read `~/.claude/AGENTS.md`, and a walk from `/srv`, `/mnt` or `/tmp` never reaches `~/AGENTS.md`. Put a link to `~/AGENTS.md` at the top of each work root outside home that sessions start in, managed so it survives reboots, for example a systemd-tmpfiles file `/etc/tmpfiles.d/sk-agents-md.conf` with one line per root: `L /srv/AGENTS.md - - - - /home/<user>/AGENTS.md`. |
| Host automation | Host provisioning applies the option and the links, so a rebuilt host does not silently lose its instructions. |

## 2. What it is for, and what it is not

`AGENTS.md` is the **operating brief for an agent about to change this repo**: what it
must know, run and never do. It is not a second README. Per
[SK_REPO_DOC_STANDARD section 0](./SK_REPO_DOC_STANDARD.md#0-core-principle--ai-first-then-human-readable),
each fact is stated once: architecture lives in `SOP.md` and `docs/ARCHITECTURE.md`,
the pitch lives in `README.md`, and `AGENTS.md` links to them instead of copying them.

Keep it short enough to be read in full on every session: **aim for under 200 lines.**
An agent loads it into context every time, so every line costs every session.

## 3. Required sections, in this order

Same headings, same order, every repo, so an agent finds content by position.

1. **`# AGENTS.md (<repo>)`** and one or two lines on what the repo is, linking
   `README.md` and `SOP.md`.
2. **`## Source of truth and invariants`**: what is canonical and what is derived and
   rebuildable, and the rules that must never break (for example "flat files are the
   truth, the index is a cache"; "the evaluator never selects what a final gate runs").
3. **`## Commands`**: the exact commands CI runs, copy-pasteable, in a fenced block:
   install, test, lint, format, type check, `docs-check`. If CI runs it, it is here; if it
   is here, CI runs it.
4. **`## Start here`**: the 3 to 5 files to open first, each with a one-liner. Link the
   SOP's own Start here when it already exists rather than repeating it.
5. **`## Rules`**: at minimum
   - **Writing style:** no em dashes (U+2014) and no en dashes (U+2013) anywhere: code,
     comments, docs, commits, PR bodies. Hyphens are fine.
   - **Branch and commit:** never commit to the default branch; branch, commit as soon as
     a fast check passes and before any long verification, open a PR.
   - **Attribution:** a `Co-Authored-By` trailer names the agent that actually did the
     work, or is left out. Never one you cannot evidence.
   - **Generated files:** which files are generated, from what, and that they are
     regenerated, never hand-edited.
6. **`## Privacy`**: what must never appear in this repo's code, docs, tests, fixtures,
   commits or site: host names, LAN or tailnet IPs, estate names, personal names and
   data, credentials, and (for memory and chat repos) any real memory or message
   content. Name the test or check that enforces it, if there is one.
7. **`## Hazards`**: the repo-specific traps that have bitten an agent before, each
   with what to do instead. Facts an agent would otherwise learn by breaking something.
8. **`## See also`**: the neighbouring repos and the standards this repo follows.

Optional sections go after Hazards and before See also (for example `## Release`,
`## Concurrent sessions`).

The skeleton is [`templates/AGENTS.template.md`](../templates/AGENTS.template.md).

## 4. Writing it

- **Imperative and specific.** "Run `pytest tests/ -q` before committing", not "make
  sure tests pass".
- **Values, not pointers to values.** Real paths, real commands, real env var names.
- **Every rule earns its line.** A rule nobody has broken and nobody would break is
  noise; delete it.
- **Keep it true.** An `AGENTS.md` change goes in the same PR as the code change that
  made it necessary. A wrong `AGENTS.md` is worse than none, because agents trust it.

## 5. Migrating a repo

| Repo has | Do |
|---|---|
| `CLAUDE.md` only | `git mv CLAUDE.md AGENTS.md`, then reshape it to section 3. |
| Both files | Merge the two into `AGENTS.md` (keep whichever fact is current, check it against the code), then `git rm CLAUDE.md`. |
| Neither | Write `AGENTS.md` from the template, from the repo's own code, CI and docs. |
| Any other tool file | Move its content into `AGENTS.md`, delete the file. |

Search the tree for references to the old file (`grep -rn CLAUDE.md`) and repoint them.
Add a CHANGELOG entry or `changelog.d/` fragment.

Existing repo `CLAUDE.md` files are folded into `AGENTS.md` **when the repo is next
touched**: the first PR that changes a repo for any reason also does its migration (or
opens it as a separate small PR first). There is no flag day; the host option in section 1.1
keeps an unmigrated repo's `AGENTS.md` and the user's `~/AGENTS.md` visible meanwhile.

On a host:

| Host has | Do |
|---|---|
| `~/.claude/CLAUDE.md` (content or an `@~/AGENTS.md` shim) | Move any content into `~/AGENTS.md`, then delete the file. |
| Plugin option unset (default) | Set it (section 1.1) and check with `claude plugin list` that `cc-plugin-agents-md@builtin` is enabled. |
| Sessions under `/srv`, `/mnt`, `/tmp` or another root outside home | Add the tmpfiles link (section 1.1), apply it with `systemd-tmpfiles --create`. |

If another session is actively working in the repo, do the migration as its own small
PR and tell that session, so it rebases instead of recreating `CLAUDE.md`.

## 6. Enforcement

`scripts/docs_check.py` tier 1 reports, as **advisory warnings that never fail the
build**:

- `AGENTS.md` missing at the repo root;
- a forbidden tool-specific file present at the repo root (section 1).

The checks are advisory because every consumer calls the gate from `@main`, and making
them failing on day one would turn every unmigrated repo red at once. Once the rollout
is done, a separate PR adds `AGENTS.md` to `REQUIRED` in `docs_check.py` and to
[SK_REPO_DOC_STANDARD section 1](./SK_REPO_DOC_STANDARD.md#1-the-required-doc-set-every-sk-repo),
in the same change.

## 7. Compliance checklist

- [ ] `AGENTS.md` exists at the repo root.
- [ ] No `CLAUDE.md` or other tool-specific instructions file anywhere in the tree.
- [ ] The eight sections of section 3 are present, in order.
- [ ] Every command in `## Commands` is one CI actually runs, and it passes.
- [ ] The privacy section names what must never appear, and the file itself follows it.
- [ ] Under about 200 lines; architecture and pitch are linked, not copied.
- [ ] `docs-check` tier 1 prints no `AGENTS.md` warning.

Per host (section 1.1):

- [ ] `~/AGENTS.md` exists; no `~/.claude/CLAUDE.md` and no `@~/AGENTS.md` shim.
- [ ] `cc-plugin-agents-md@builtin` enabled with `instructionFiles` set to `claude-md-and-agents-md`.
- [ ] Every work root outside home that sessions start in has an `AGENTS.md` link to `~/AGENTS.md`, from a tmpfiles (or equivalent) entry.
