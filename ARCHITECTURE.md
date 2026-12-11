# Architecture (scope, not yet fully built)

Goal: `neoprompt` is the one place these universal truths and reusable
tools live. Each AI coding agent reads its own native config format, so
thin adapters translate `RULES.md` + `skills/` into whatever each one
actually reads, without duplicating content — symlink/include, not
copy-paste, so there's exactly one copy to keep correct.

## Agent-agnostic core (already exists)

- `RULES.md` — the universal truths themselves, no tool-specific framing
- `skills/` — concrete reusable tooling (e.g. `prompt-color`), plain
  scripts where possible so any agent's shell-execution tool can run them

## Precedence: Spec −∞

`RULES.md` is the canonical highest-level behavioral specification: apply it
before and while interpreting in-scope project and environment specs. It governs
agent behavior, while each project spec remains authoritative for that project's
facts and desired state. Surface apparent conflicts rather than silently
ignoring either. Higher-priority system/developer instructions, applicable
safety constraints, and law still govern. This precedence is not automatically
injected into every project or running session; its agent entry point or adapter
must reference or load `RULES.md` for the rules to be in context.

## Adapters (per agent's native convention)

### Claude Code — done
Reads `.claude/skills/*/SKILL.md` and `CLAUDE.md`. Already wired:
`.claude/skills -> ../skills` symlink in this repo; same pattern applies
when activating a skill in another project.

### AGENTS.md consumers, including Codex and Pi (pi.dev)

A thin root `AGENTS.md` now points to `RULES.md`, this architecture, and
`SESSION-HANDOFF.md` without copying the canonical content. This applies
when an agent works in this repository; other projects need their own
entry point referencing the installed/cloned core and their private state.
Discovery rules are harness-specific, not interchangeable by assumption.

`guides/PI.md` documents Pi context discovery, intentional session resume,
parallel-session limitations, privacy, and installed-document references.
The universal checklist in `SESSION-HANDOFF.md` remains harness-neutral.

## Not yet done

- No adapter installation/generation script or new symlink wiring.
- No claim that editing documentation updates already-running sessions.
- No new extensions, SDK integration, or skill-discovery integration.
- Codex-specific discovery behavior still needs its own documentation
  review before implementing a global adapter for it.

## Private companion repo

`neoprompt` itself is universal and public — no project-specific or
sensitive content belongs here, ever. A separate, private repo
(`neoprompt-private`) holds that: real servers, how to actually reach
credentials (the procedure, never the plaintext secret itself), where
local git repos live, and a per-project/per-environment index — one
operator's own context, not universal truths.

**Convention**: when told to "import neoprompt and neoprompt-private,"
an agent should clone `neoprompt-private` into this repo's own
`private/` directory (already in `.gitignore` here, so it can never be
accidentally committed into the public repo) and read it alongside
`RULES.md`. Apply the universal rules first, then `private/`'s specifics
for whichever project/environment is actually active that session.

`neoprompt-private` carries its own `SPEC.md` — a fill-in-the-blank
template for documenting one environment at a time (servers, credential
*procedures*, local repo locations, known deficiencies, pointers to any
deeper project-specific knowledge base). Copy that template into a new
file per distinct environment rather than merging unrelated ones
together.

**Bootstrapping access**: since `neoprompt-private` is itself private,
cloning it needs a credential — but a minimal one, not an account's main
secret. The operator's actual instance uses a Git host token scoped to
read-only and restricted to this one repo (confirmed: Forgejo supports
this natively via per-token repo restriction on token creation; plain
SSH deploy keys were tried first but may not actually be wired up on
every Git host's SSH integration, so verify that live before relying on
one). Whatever the mechanism, it should be the kind of thing safe to
paste directly into a fresh session to bootstrap — small blast radius if
it ever leaked.
