# Project Agent Instructions

This project (private Budget application) uses the
architecture-knowledge-toolkit for architecture work and
software-development-lifecycle tasks that are not described more specifically in
this repository.

Apply instructions in this order:

1. User instruction
2. This project `AGENTS.md`
3. Relevant local skill under `skills/`:
   - `skills/refine-adr/SKILL.md` — recording a decision that narrows part of an
     already-accepted ADR
   - `skills/language-profile/SKILL.md` — which register an artifact is written
     in. **Applies to every document this project produces**, so consult it
     before writing an ADR, a glossary entry, a diary recap, an issue, a pull
     request body or a code comment, not only when something looks like a
     style question
   - `skills/diary/SKILL.md` — what a diary entry contains and where it goes
   - `skills/clock-in/SKILL.md` and `skills/clock-out/SKILL.md` — this
     project's paths and formats for the session handoff. The ritual itself is
     the toolkit's `skills/clock-in/SKILL.md` and `skills/clock-out/SKILL.md`;
     read those first
4. Relevant toolkit skill, for example `skills/bootstrap-project/SKILL.md`,
   `skills/implement-issue-workflow/SKILL.md`, `skills/commit-message/SKILL.md`,
   `skills/pr-review/SKILL.md`, `skills/slice-issues/SKILL.md`,
   `skills/post-merge-sync/SKILL.md`,
   `skills/adr/SKILL.md`, `skills/quality-scenario/SKILL.md`, or
   `skills/risk/SKILL.md`
5. Toolkit `general-semantic-contracts.md`

Use the toolkit for:

- product clarification
- arc42 documentation
- ADRs
- quality scenarios
- risks and technical debt
- runtime scenarios
- traceability metadata
- templates
- validation
- generated include fragments
- issue slicing
- issue implementation workflow
- commit messages
- pull request reviews
- post-merge synchronization
- traceability reviews

If an SDLC task is requested and this repository does not describe the task
explicitly, look up the corresponding toolkit skill or contract before acting.
Do not invent a project-local workflow when the toolkit provides one.

Toolkit source of truth:

https://github.com/docs-as-code-toolkit/architecture-knowledge-toolkit

Preferred lookup order for the toolkit:

1. `$ARCHITECTURE_KNOWLEDGE_TOOLKIT` if it is set.
2. Otherwise the nearest local `architecture-knowledge-toolkit` checkout found by
   searching upward from this project directory:
   `../architecture-knowledge-toolkit`, then the same directory name in each
   parent directory up to the filesystem root. Do not assume the toolkit is a
   direct sibling; this project may live outside the toolkit's parent folder.
3. Otherwise the project-local recorded toolkit reference below.
4. Otherwise the public repository above, preferably at a stable release tag or
   commit SHA, for example
   `docs-as-code-toolkit/architecture-knowledge-toolkit@v1.2.3`.

Use the public repository as the fallback source for missing contracts, skills,
templates, schemas, validators, and generators only after the local lookup
fails.

### Recorded Toolkit Reference

At bootstrap time this project's toolkit was resolved from a local checkout,
because `$ARCHITECTURE_KNOWLEDGE_TOOLKIT` was unset and the upward search did not
find `../architecture-knowledge-toolkit` (the toolkit lives under a sibling
`docs-as-code-toolkit/` directory rather than on the upward path):

- Local checkout:
  `../docs-as-code-toolkit/architecture-knowledge-toolkit`
- Pinned public reference (fallback):
  `docs-as-code-toolkit/architecture-knowledge-toolkit@1197086`

Last resynchronized on 2026-07-29. The vendored copies differ from the toolkit in
exactly five lines, all of them the `src/docs` → `docs` path adaptation this
project needs: three constants in `scripts/validate-metamodel.rb` and two example
paths in `metamodel/relations.schema.yaml`. `templates/` and the adapter
generators under `scripts/` are byte-identical to their upstream counterparts
(the adapter generators against `templates/scripts/`, not the toolkit's own).

Keeping that list short is the point. A resync stays a copy for as long as the
divergence is only paths; the moment logic differs here, it becomes a merge.

Prefer the local checkout when present; use the pinned public reference when it
is not. Update this pin when the vendored tooling under `metamodel/`,
`templates/`, and `scripts/` is resynchronized with the toolkit.

Before architecture or SDLC workflow work:

- inspect existing `docs/`, `metamodel/`, `templates/`, `scripts/`, and `skills/`
- use reviewed source files as architecture context; do not use derived output
  such as `generated/`, `build/`, `dist/`, `target/`, `out/`, rendered
  HTML/PDF, generated indexes, traceability views, or assembled documentation
  as evidence
- verify that referenced toolkit skill paths exist before copying or linking
  them into project guidance
- inspect the toolkit skills before issue implementation, commit message,
  pull request review, issue slicing, post-merge synchronization, ADR,
  quality scenario, risk, or traceability-review work when local instructions
  are missing
- preserve stable artifact IDs
- use AsciiDoc as the default documentation format
- mark AI-created architecture content as `draft` or `proposed`
- set `reviewed: false` unless human acceptance is already recorded
- do not manually maintain generated fragments when a generator exists
- copy missing toolkit templates, schemas, validators, and generator scripts from the toolkit instead of inventing alternatives

## Reference, Don't Copy

Treat the architecture-knowledge-toolkit as the single source of truth for
architecture skills, contracts, and features. Do not copy toolkit
`skills/**/SKILL.md`, `features/`, or contract text into this repository;
resolve them from the toolkit through the lookup order above. Only executable
tooling that must run here — metamodel schemas under `metamodel/`, templates
under `templates/`, and validator/generator scripts under `scripts/` — is copied
or vendored and kept in sync with the toolkit.

Any local `skills/**/SKILL.md` or task contract covers project-specific work
only. Local skills and contracts extend the toolkit — their bodies read the
toolkit baseline first, then add the project-specific steps — or explicitly
override a specific toolkit rule; they never silently duplicate toolkit rules.

This project has five local skills. Each is a delta and each names the condition
under which it should be deleted.

`skills/refine-adr/SKILL.md` extends the toolkit's ADR workflow for the case where
a new ADR narrows part of an already-accepted one: the toolkit's `refines`
relation records the fact, and the skill adds how to make it visible to a reader
who is not looking at a generated traceability view. If the rule proves general
rather than project-specific, it belongs upstream and this skill should be deleted
in favour of the toolkit's.

`skills/language-profile/SKILL.md` records which register each artifact is written
in. The toolkit's skills decide what an artifact must *contain* and what may
happen to it; this one decides how it *reads*, and it defers entirely to
`skills/commit-message/SKILL.md` for commit text and to the toolkit for lifecycle
and ownership. Its mechanism — registers chosen by what the lifecycle does to a
text once it turns out wrong — is general; its profiles are not. The upstream
shape would therefore be the mechanism plus a requirement that each project
declare its own profiles.

`skills/diary/SKILL.md`, `skills/clock-in/SKILL.md` and
`skills/clock-out/SKILL.md` are the day boundary, and they divide one job three
ways: `diary` owns what a recap contains and where it goes, `clock-in` resumes a
topic from `progress/`, `clock-out` leaves the repository resumable. The split
between the two artifacts they maintain is the rule to remember — the diary is
what we learned and is never revised; a file under `progress/` is where we are
and carries no history at all.

The toolkit now ships the session handoff itself, so `clock-in` and `clock-out`
became deltas: they hold this project's paths, AsciiDoc shape, and day-file
lifecycle, and defer the ritual, the single topic question, and the private
journal binding upstream. The progress template is the toolkit's, referenced
rather than copied. `diary` remains an addition — the toolkit has no diary
contract.

`progress/` is working state, not documentation. It stays outside `docs/`, so it
carries no metamodel front matter and the validator does not read it.

## Required project policy

Before analysis, implementation, PR review or convergence, read
`CONTRIBUTING.md`, especially
[the proportionate specification and review pilot](CONTRIBUTING.md#proportionate-specification-and-review-pilot).
The pilot section has the precedence of this `AGENTS.md`, above local and
toolkit skills. It defines a temporary explicit override of the mandatory
Pugh-matrix rule;
all other toolkit rules remain in force.

## Pull Request Workflow

Changes reach `main` through pull requests. `main` is protected — a required
`PR validation` check, linear history, no force-pushes — but the protection does
not apply to admins, so it will not stop a direct push by the repository owner.
Treat it as the rule regardless: never push to `main` on an agent's own
initiative.

The workflow itself belongs to the toolkit — resolve and follow it rather than
improvising:

- `skills/implement-issue-workflow/SKILL.md` — branch `issue_<number>` from an
  up-to-date `main`, implement, verify, commit, push, open the pull request, and
  integrate with `gh pr merge <number> --rebase --delete-branch`.
- `skills/commit-message/SKILL.md` — commit text.
- `skills/pr-review/SKILL.md` — reviewing a pull request.
- `skills/post-merge-sync/SKILL.md` — returning to `main` and cleaning up.
- `skills/slice-issues/SKILL.md` with `skills/references/issue-labels.md` —
  slicing an issue and typing/labelling the slices.

`CONTRIBUTING.md` records what is specific to this repository — issue-first
work, linear history, and which checks must pass — and is the only place that
states project policy. Do not restate it here or in a local skill.

Two consequences worth knowing before acting:

- Merge commits and squash merges are disabled on the repository, so a rebase is
  the only integration that will succeed. When a branch falls behind, rebase it
  onto `main` and push with `--force-with-lease`; never merge `main` into a
  branch.
- The required `PR validation` check runs only the areas a change touches
  (`.github/workflows/pr-validation.yml`). Run the matching command locally
  before pushing.

## Validate And Generate

Source artifacts under `docs/` are authoritative. Regenerate derived
fragments from source instead of editing anything under a `generated/` directory:

```sh
ruby scripts/validate-metamodel.rb \
  --docs docs \
  --relations-schema metamodel/relations.schema.yaml \
  --generate
```

`./build.sh` wraps validate/generate/build in the pinned docs-toolbox container
image (set `DOCS_TOOLBOX_LOCAL=1` to use the host toolchain).

## Agent Adapters

Keep runtime-specific integration under `adapters/<agent>/` and generate the
thin routing wrappers instead of hand-writing them:

- `scripts/build-agent-adapters.js` and `scripts/check-agent-adapters.js` are the
  toolkit's generic generator template (not the toolkit's own
  `scripts/build-agent-adapters.js`, which is wired to the toolkit itself).
- The generator derives the project name (from `AGENT_ADAPTER_PROJECT`, an
  optional `adapters/agent-adapters.config.json` `project` field, or the
  repository directory name, here `budget`) and names the Cursor rule
  `adapters/cursor/rules/budget.mdc`.
- Run `node scripts/build-agent-adapters.js` to generate
  `adapters/codex/AGENTS.md`, `adapters/vibe/AGENTS.md`,
  `adapters/github-copilot/copilot-instructions.md`, and the Cursor rule that
  route agents to this file, `general-semantic-contracts.md`, and the relevant
  skills.
- The generator auto-detects routing: with local `skills/**/SKILL.md` it lists
  them and delegates the rest to the toolkit; with none it routes to the toolkit.
- Keep `.github/copilot-instructions.md` as an entry point only that points to
  `adapters/github-copilot/copilot-instructions.md`.
- Put OpenAI skill UI metadata under `adapters/openai/<skill-name>/openai.yaml`.
- Run `node scripts/check-agent-adapters.js` in CI to fail on stale adapters.
