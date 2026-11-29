# Recommended rules

A conservative boundary set for step 5. Agents most often get these wrong when a file leaves them
out, and only a maintainer can set them (guide section 12.2). You offer them so the maintainer
can accept them all at once instead of finding each one later through a mistake. They are never
written without that acceptance.

## How to apply

- Offer only the rules whose "Applies when" holds in this repository, written with its real paths
  (`.github/workflows/`, not "CI config"). Drop the rest silently.
- The maintainer accepts the set with a phrase such as "follow the recommendations", "siga as
  recomendações" or "use the defaults". Each offered rule then counts as a maintainer answer. Its
  source in the report is `recommended set, accepted by maintainer`.
- An explicit answer wins over the recommendation for the same item. "Follow the recommendations,
  but commits are fine" takes every other rule and the maintainer's version of that one.
- Partial or unclear acceptance: apply only the rules the maintainer named. List the others by
  name under open questions.
- No answer (unattended run): write none of them. List them under open questions.
- Keep the two groups apart in the file (`Ask first:` and `Never:` bullets under
  `## Generated and restricted files`), one rule per bullet.

## Ask first

The agent stops, says what it wants to change and why, and waits.

| Rule | Applies when |
|---|---|
| Adding, removing or upgrading a dependency, including lockfile-only updates | Any manifest or lockfile |
| Writing a new migration or changing the schema | A migrations directory, ORM schema or SQL schema file |
| Changing a public contract: HTTP or RPC API, published package exports, event or file formats | `openapi`, `.proto`, GraphQL schema, a published package, or a documented compatibility policy |
| Editing CI configuration | `.github/workflows/`, `.gitlab-ci.yml`, `Jenkinsfile`, `azure-pipelines.yml` and similar |
| Editing deploy, infrastructure or production configuration | Terraform, Helm, Kubernetes manifests, deploy workflows, `fly.toml`, `vercel.json`, production env templates |
| Releasing: version bump, release changelog entry, tag, publish | A version field that a release process reads, a release script or workflow |
| Adding a lint, type or security suppression, or relaxing that tool's config, to get a green run | A linter, type checker or scanner in the repo or CI |
| Deleting or moving files the task did not create | Always |
| Committing, pushing or opening a pull request when the user did not ask for it in the task | A git repository |

## Never

The agent refuses and reports instead.

| Rule | Applies when |
|---|---|
| Deleting, skipping or weakening a failing test (skip markers, loosened assertions, snapshots updated without checking) to get a green run | Tests exist |
| Editing a migration that is already merged; add a new one | A migrations directory |
| Force-pushing, rewriting pushed history, or bypassing hooks with `--no-verify` | A git repository |
| Committing secrets or env files, or printing a secret's value | `.env*` files, a secrets config or a gitignored credentials path |
| Running commands against production services or data | Deploy or production configuration in the repo |

## Not in the set

- An "always do" list, style rules and generic advice: they fail the one test or belong in
  tooling (guide sections 1, 4 and 12.2).
- Generated and vendored paths: they come from evidence (step 3), not from this set.
- Answers to questions 2 to 5: only the repository or the maintainer can give them.
