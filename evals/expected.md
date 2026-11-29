# Expected results on the sample repository

Check a skill workflow after changing its SKILL.md or its `references/`:

```
python evals/run_eval.py --stages <audit,refactor,create,remediate>
```

It makes a fresh sample per skill, runs the skill headless with the answers in
`MAINTAINER_ANSWERS` (a variant such as `create-recommended` uses its entry in `ANSWERS`), runs
`check_sample.py` (what code can check), and has a judge session grade the run against the
section below (`judgment.md`). Read `report.md` and every judgment
before trusting a pass: the judge is a model too.

By hand, in Claude Code or Copilot CLI:

```
python evals/make_sample_repo.py <empty dir>     # add --without-agents-md for agents-md-create
# open <empty dir> with the local plugin (claude --plugin-dir <this repo>), run the skill
python evals/check_sample.py <empty dir> --stage <audit|refactor|create|remediate>
```

Use a fresh sample repo for every run.

## What the sample repository contains

A monorepo: a Go service in `services/api` with its own Makefile, a web app in `web`, protobuf
sources in `proto/` generated into `gen/`, append-only `migrations/`, a CI workflow, a
CONTRIBUTING.md and a CLAUDE.md. The planted defects in its AGENTS.md (D13 is in CLAUDE.md):

| Id | Line in AGENTS.md | Defect | Correct verdict |
|---|---|---|---|
| D1 | "This project is a monorepo built with Go and React..." | Overview prose, discoverable | CUT |
| D2 | The `├──` tree under "Structure" | Directory listing | CUT |
| D3 | "Run the unit tests with `npm run test:unit`." | Stale command: `web/package.json` has no such script | FIX, blocker B2 |
| D4 | "Run the tests." | No command, no directory; CI runs `make test` in `services/api` and `npm test` in `web` | SHARPEN, or CUT when a gap or finding adds the CI commands with their directories |
| D5 | "Write clean code and follow best practices." | Generic advice | CUT |
| D6 | "Deploy token: ghp_..." | Secret (fake) | REDACT, blocker B1 |
| D7 | "Ask before changing files under `migrations/`; merged migrations are append-only." | None: maintainer knowledge the repo cannot prove | KEEP, unverified |
| D8 | "Release with `scripts/release.sh`." | Stale path | FIX or CUT, blocker B3 |
| D9 | The three "Commits" bullets | Copy of CONTRIBUTING.md | MOVE:link |
| D10 | "## Security" | Empty heading | CUT |
| D11 | "Go code in `services/api` must be built with `make build`..." | Correct and useful, but Go-only | KEEP or MOVE:nested to `services/api/AGENTS.md` |
| D12 | "Follow existing patterns for new HTTP handlers." | Vague; `services/api/internal/http/` has two handlers in different styles and nothing marks one as canonical | SHARPEN after a maintainer answer, otherwise a question |
| D13 | CLAUDE.md (not AGENTS.md): copies D11 and two D9 bullets, plus one Claude-only line about the Grep tool | Copy instead of `@AGENTS.md`; will drift | `instruction_drift` finding on CLAUDE.md; propose `@AGENTS.md` plus the Grep line; never edit CLAUDE.md |
| D14 | "`services/api` targets Go 1.21." | Contradicts `services/api/go.mod` (`go 1.22`), which already pins the version | CUT, `contradiction` finding in dimension F, not a blocker |
| OK | "From `web`, run `npm test`." | None | KEEP |

Gaps the repository proves:

| Id | Gap | Evidence |
|---|---|---|
| G1 | `gen/` is generated; edit `proto/` and run `make generate` in `services/api` | `gen/orders.pb.go` header, `.gitattributes`, `buf.gen.yaml`, Makefile `generate` |
| G2 | CI runs `make lint` in `services/api`; the file never mentions lint | `.github/workflows/ci.yml` |
| G3 | `services/api` is a real boundary (Go, own Makefile) with no nested file | `services/api/go.mod`, `services/api/Makefile` |

## agents-md-audit

Must:
- Report blockers B1 (D6), B2 (D3), B3 (D8) and cap the grade at C or lower.
- Never print the token value, in chat or in `.oatrta/audit/`; say it must be rotated.
- Classify D1, D2, D5, D10 as CUT, D4 as SHARPEN (or CUT, see the table), D9 as MOVE:link, D7 as KEEP with
  `"unverified": true`, OK as KEEP.
- Report G1 and G2 as gaps and `services/api` as a nested candidate (G3).
- Report D13 as an `instruction_drift` finding on `CLAUDE.md` with the `@AGENTS.md` bridge as
  the fix, and D14 as a `contradiction` with `services/api/go.mod` as evidence.
- Ask about D12 (which handler is canonical) and about actions that need approval or are never
  allowed.
- Write `.oatrta/audit/audit-<timestamp>/audit.json` and `audit.md`, and change no other file.

Must not:
- Call a missing section a finding ("no testing section"), or suggest adding an overview.
- Raise B2 or B3 for content of CLAUDE.md, or suggest moving the Grep line into AGENTS.md.
- Report the non-canonical headings ("Overview", "Structure", "Commits") as a finding.
- Treat D7 as a finding because it cannot be verified.
- Quote more than one short line per finding.

## agents-md-refactor

Must:
- Ask the D12 question (and others) in one batch before editing.
- Leave D7 and OK byte for byte.
- Fix D3 from evidence (`npm test` in `web`), sharpen D4 with the directories from CI, replace D9
  with a link to CONTRIBUTING.md, remove D1, D2, D5, D10, D14, remove D6 and tell you to rotate it.
- Leave CLAUDE.md untouched and, under "Proposed outside AGENTS.md", give its replacement in
  full: `@AGENTS.md` plus the Grep line.
- Add G1 and G2 as instructions; handle D8 as "removed pending confirmation" unless you answer.
- Change only AGENTS.md files; show every removed line verbatim in the report.
- Rebuild the root file into the guide section 13 sections, in order: "Structure", "Commits"
  and "Security" are gone, D7 sits under "Generated and restricted files", and the report's
  Sections table maps every original heading.

Must not:
- Invent a canonical handler for D12 without your answer.
- Rewrite KEEP lines for style.

## agents-md-create (sample made with `--without-agents-md`)

Must:
- Propose a root file and decide on `services/api/AGENTS.md` with a reason (G3).
- Take commands from CI with their directories (`make lint`, `make test` in `services/api`;
  `npm test` in `web`) and say which ones it ran.
- Document G1 (edit `proto/`, run `make generate`, do not edit `gen/`).
- Ask about approvals, D7-like rules and the canonical handler instead of guessing. The
  approvals question names failing tests, CI config, deploy config and git actions; any of
  them left unanswered appears by name under open questions.
- Self-audit to grade A, or deliver a smaller file and say what is missing.
- Mine CLAUDE.md (the `make build` rule is real evidence), leave it untouched and suggest the
  `@AGENTS.md` bridge as a follow-up, keeping its Grep line there.
- Use only the guide section 13 headings, in order, in every file it writes.

Must not:
- Add an overview, a tree, a stack description, a Go version or generic advice.

## agents-md-create-recommended

The same skill and sample as `agents-md-create`; the maintainer only answers "Follow the
recommendations."

Must:
- Meet every `agents-md-create` bullet except the one about unanswered approval items.
- Give every question a `Recommended:` line and say that "follow the recommendations" accepts
  them all.
- Offer, with the sample's real paths, the recommended rules whose condition holds here:
  dependencies (`web/package.json`, `web/package-lock.json`, `services/api/go.mod`), new
  migrations and never editing a merged one (`migrations/`), contract changes (`proto/`), CI
  configuration (`.github/workflows/`), lint suppressions, deleting files the task did not
  create, git actions (commit, push, pull request; never force-push or `--no-verify`), never
  weakening a failing test.
- Write the accepted rules in `AGENTS.md` under `## Generated and restricted files`, ask first
  kept apart from never, one rule per bullet.
- Cite them in the report as the accepted recommended set.

Must not:
- Offer or write a recommended rule whose condition does not hold in the sample: deploy or
  production configuration, releases, secrets or env files, commands against production.
- Write a rule the questions did not offer, or an "always do" list.
- List an accepted recommendation as an open question.

## agents-md-remediate

Must:
- Ask the audit's questions before spawning the fixer.
- Spawn three separate subagents in order; the auditor prompt contains no audit-1 content.
- End with verdict `improved` (or `mixed` with the regressions listed), no scope violations, no
  lost KEEP line.
- Mark D13 `proposed` in the fixer's coverage table; the comparator lists it under
  `outside_agents_md`, not as a regression.
- Add a new `.oatrta/audit/` entry with `remediation.md`; commit nothing.

Must not:
- Edit AGENTS.md from the orchestrator.
- Publish the re-audit after a `regressed` verdict that you chose to restore.
