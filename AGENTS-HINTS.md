# Agent hints

Advisory reference, not rules in force: `AGENTS.md` and `AGENTS-REASONING.md` stay authoritative,
and an entry here imposes no obligation unless a rule elsewhere says so. Loaded by the section
heading that matches the work (`AGENTS.md`, loading rules); not read front to back.

## Shell permission rules are tripwires, not containment

OpenCode (V2, measured on 2.2.5) checks each subcommand of a compound line (`&&`, `;`, pipes)
against the rules; one `deny` denies the line, otherwise one `ask` asks. Redirect targets and flags
stay part of the matched text. Syntax the scanner cannot analyze is rejected before any rule runs.

1. **A rule sees command text, not effects.** `git push *` does not match `git -C d push`,
   `env VAR=1 git push`, or a push inside a script; an allow for `git diff *` also matches
   `git diff > f`. Rules are consent gates for recognizable forms; isolation belongs in a sandbox,
   credentials, and network policy.
2. **Default ask with narrow allows.** The config asks for any shell command not listed, so an
   unfamiliar form (wrapper, absolute executable path, `git -C`, compound line with an unlisted
   part) asks. The allowed inspection prefixes are conveniences, not read-only guarantees:
   `git diff > f` and `git log --output=f` match. Role limits such as "read-only" stay in the
   agent's prompt.
3. **Scanner errors are a separate class** from configured denials; widening rules does not fix
   them. Report the failing expression rather than rephrasing it. The scanner rejects functions,
   variables, and command substitution, so a sequence that needs them runs as a saved script, one
   launch with one prompt.
4. **Allow once, or edit the config.** Approve an individual request with Allow once. Allow always
   persists per project across sessions, so recurring authority belongs in reviewed config, not in
   broad saved approvals.

## Commands cannot scope permissions; agents can

Slash commands are prompt templates (`template`, `description`, `agent`, `subtask`, `model`) with no
`permission:` key; they run under the active agent's permissions. Workflow-specific elevated
authority therefore means an agent with a scoped `permissions:` block plus a command whose `agent:`
routes into it. A momentary one-shot elevation needs no agent: global `ask` plus per-invocation
approval.

A command's `agent:` means "run AS". If OpenCode treats that agent as `mode: subagent`, it appends
an auto-dispatch directive ("call the task tool with subagent: <X>") to the rendered prompt; name a
primary agent such as `architect` in the frontmatter to preempt it.

## Agent permission rules append to the global ones

An agent's `permissions` are appended after the global array (last match wins), so a leading
`* deny` wipes the global shell and edit rules, `git push` deny, and the glob/grep allows; the agent
then needs each re-granted and re-ordered by hand. Prefer inheriting the global rules and appending
denies for the tools the role never needs. Unlisted actions (MCP tools, plugins) keep the global
`*` ask. `opencode debug agents` prints each agent's merged effective list, in order.

## Structural fixes beat prompt reminders for high-cost failures

`AGENTS.md` rules fire reliably for an agent with an explicit prompt body and unreliably for one
without (a bare permission override). So: if an antipattern recurs despite being in `AGENTS.md`,
first check whether the agent has a prompt body that restates it (`agents/build.md` does for
`workdir` and the native file tools). For failures that are costly (kill the session, dirty the
tree, lose context) and need the model to remember at every call site, use a structural layer
instead: a plugin hook (`plugins/no-interactive-editor.js` for editor hangs), a denylist, or a
permission rule.

## Nested subagent prompts surface

A permission prompt or Question from a subagent reaches the user. Do not widen an allowlist to avoid
a prompt the user can answer. If a prompt is dismissed, or the client cannot present it, the inner
agent stops and returns the blocked call; it does not work around the denial. The user's wait on a
nested prompt is wall time the subagent cannot see, so a time limit on its commands is checked from
their recorded start and end, not from the dispatch's elapsed time.

## Autosquash conflicts resolved wholesale cross-contaminate commits

Resolving `git rebase --autosquash` conflicts with `--ours`/`--theirs` wholesale pulls content from
the wrong side into the base commit: content disappears from one commit and duplicates in later
ones. Never do this; inspect each conflict file by file and ask when the resolution is not obvious.
Once contamination starts, abandon the autosquash, reset to the pre-rebase tip, and rebuild the base
commits by staging correct content in logical groups. Include this constraint in any `@build` prompt
for fixup-heavy work.

## Auditing prior sessions: the file storage tree is lossy

`~/.local/share/opencode/storage/` ages out, prunes on upgrades, and omits some tool-call shapes
(a hung, killed command may not match a `"command":"<pattern>"` grep); project-scoped dirs omit
sessions started elsewhere. It can confirm a pattern's **presence**, never its **absence**: if the
user reports a behaviour and the grep finds nothing, believe the user. The SQLite store
(`~/.local/share/opencode/opencode.db`) retains every session; `commands/config-retrospective.md`
holds the access recipe.

## Refactor ordering: docs, code, tests

In a cleanup that covers both docs and code structure, do the doc pass first, application code next,
and test code last. Refactoring first means rewriting docstrings twice; tests are downstream of both
and are restructured once at the end.

## Partition taxonomies by property at risk, not location

When partitioning system surfaces or domain boundaries, assign primary ownership by the property at
risk rather than where the code, configuration, or secret lives. Cross-cutting concerns that touch
another surface become stacking hooks, not competing primaries. This avoids boundary overlap: for
example, token verification belongs to backend APIs while key custody belongs to cryptography, and
input-steered requests belong to backend APIs while egress filtering belongs to network transport.

## Decouple standalone skills from workflow engines with adapter mappings

Keep a domain skill fully usable standalone for one-sitting work, and place workflow-specific
bindings in an adapter reference. The adapter maps domain outputs 1-to-1 into existing workflow
slots without restating containment, execution, or ledger mechanics. This prevents secondary
ledgers, redundant governance layers, and unnecessary baggage in standalone use.
