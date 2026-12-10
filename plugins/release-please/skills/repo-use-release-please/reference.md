# release-please reference

Background for the `repo-use-release-please` skill. Read the section you need
rather than the whole file.

Authoritative sources:

* action inputs: <https://github.com/googleapis/release-please-action#configuration>
* config schema: <https://github.com/googleapis/release-please/blob/main/schemas/config.json>
* strategies and per-strategy behaviour:
  <https://github.com/googleapis/release-please/blob/main/docs/customizing.md>
* manifest mode: <https://github.com/googleapis/release-please/blob/main/docs/manifest-releaser.md>

## Release types

`release-type` picks the strategy, and the strategy decides which files a release
pull request rewrites besides `.release-please-manifest.json`. The frequently
used ones:

| Release type | Rewrites |
| --- | --- |
| `simple` | `version.txt`, and only when it already exists. The default of this skill. |
| `node` | the `version` of `package.json`, plus the lock file when there is one |
| `python` | the version in `pyproject.toml` / `setup.py` / `setup.cfg` / `<package>/__init__.py`, whichever is present |
| `rust` | the `version` of `Cargo.toml`, plus `Cargo.lock` |
| `ruby` | the quoted version string in the file named by `version-file` (default `lib/<component>/version.rb`), plus the gem's own entry in `Gemfile.lock` when the component — `package-name` — is set. The default for a gem in this skill. |
| `go` | nothing — the tag is the release |
| `terraform-module` | the module versions written in `*.tf` and `README.md` |

Every strategy also writes `CHANGELOG.md` unless `skip-changelog` says
otherwise. The `customizing.md` link above has the complete list; check it before
using a release type that is not in the table.

## Config options worth knowing

All of these go either at the top level of `release-please-config.json`, where
they apply to every package, or inside a `packages` entry, where they apply to
that package only. A `packages` entry wins over the top level.

| Option | What it does |
| --- | --- |
| `skip-changelog` | Leaves `CHANGELOG.md` out entirely. The release notes still go into the GitHub release. |
| `changelog-path` | Somewhere other than `CHANGELOG.md`. |
| `changelog-sections` | Which commit types show up in the notes, and under which heading. |
| `include-v-in-tag` | `true` by default, so tags are `v1.2.3`. Set it to `false` for `1.2.3`. |
| `package-name` | The package's name, which becomes its component. |
| `include-component-in-tag` | `true` by default, so a package with a component is tagged `<component>-v1.2.3` (`<component>/v1.2.3` for `ruby`). Set it to `false` for `v1.2.3`. |
| `initial-version` | The version of the first release. Without it the first release of a repository with no version is `1.0.0`. |
| `release-as` | Forces the next release to a version you choose. Remove it once that release is out, or every later release repeats it. |
| `bump-minor-pre-major` | While the version is below `1.0.0`, a breaking change bumps the minor instead of the major. |
| `extra-files` | Extra files with a version to rewrite, either annotated with release-please comments or addressed with `jsonpath` / `xpath`. |
| `versioning` | `default` derives the bump from the commits; `always-bump-patch` and friends override that. |
| `separate-pull-requests` | One release pull request per package instead of one shared one. Monorepo only. |
| `draft` / `prerelease` | Creates the GitHub release as a draft or a prerelease. |

## `bootstrap-sha` and `last-release-sha`

Both are top level only, both take a full SHA, and both bound how far back
release-please looks for commits.

* `bootstrap-sha` is for a repository being set up: pick a commit *older* than
  the first entry you want in the release notes. It is ignored from the moment
  the first release pull request is merged, so it can be left in the file.
* `last-release-sha` is for repairing a mistake — a bad release pull request that
  was merged, for instance. It is never ignored, so remove it once the next
  correct release is out.

The skill adds `bootstrap-sha` when the version seeded into
`.release-please-manifest.json` has no GitHub release, because release-please
finds the previous release through the GitHub releases API, not through tags. A
repository whose tags were pushed by hand has tags but no releases, and without
`bootstrap-sha` the first release notes would list the entire history.

## Getting the first release out

A release pull request appears only when there is at least one user-facing commit
since the last release — a `feat:`, a `fix:`, or anything in
`changelog-sections`. `ci:`, `chore:`, `docs:`, `style:`, `test:` and friends do
not count, so the setup commit alone leaves nothing to release.

To release without waiting for such a commit, set `release-as` to the version you
want, let the release pull request open, and delete `release-as` afterwards.

## The token, and workflows that should run on a release

Anything the default `GITHUB_TOKEN` pushes — the release branch, the tag, the
release — does not trigger another workflow run. That is a GitHub rule against
recursive workflows, not a release-please limitation.

It matters in two places:

* a `on: release` or `on: push: tags:` publish workflow never fires;
* a required CI check never runs on the release pull request, so the pull request
  cannot be merged if that check is required.

Both are fixed by giving the action a token that is not `GITHUB_TOKEN`: a
fine-grained PAT with `contents: write` and `pull-requests: write` on the
repository, or a GitHub App installation token, passed as the `token` input.

The first one is also avoided without another token by publishing from a later
job of the release-please workflow itself, gated on the action's
`release_created` output. That is what the skill writes for a gem.

## Publishing a gem to RubyGems.org

The `push-gem` job the skill writes for a gem runs
[rubygems/release-gem](https://github.com/rubygems/release-gem), which:

1. fetches the tags;
2. exchanges the job's OIDC token for a short-lived RubyGems.org API key
   (Trusted Publishing) — hence `id-token: write`, which lets the job ask GitHub
   for that token and grants no access to the repository;
3. runs `bundle exec rake release` from `bundler/gem_tasks`.

Bundler's `release:source_control_push` skips tagging and `git push` when the tag
`v<version>` already exists, so after release-please has tagged the release,
`rake release` only builds the gem and pushes it. That needs the tag to be
exactly `v<version>`: keep `include-v-in-tag` at its default and set
`include-component-in-tag: false` whenever a `package-name` is set.

RubyGems.org has to trust the workflow before the first push:

* a published gem: on the gem's page, *Trusted publishers* → create one for
  GitHub Actions with the repository owner, the repository name and the workflow
  filename `release-please.yml`;
* a gem that is not on RubyGems.org yet: a *pending* trusted publisher with the
  same fields and the gem name, from the account's trusted publisher settings.
  `rubygems/release-gem` then also needs the ID of the RubyGems.org account that
  will own the gem as its `owner` input for that first push.

Anything that runs in a job with `id-token: write` can get that API key, which is
why only `push-gem` has it.

## The repository setting the action needs

`gh api repos/{owner}/{repo}/actions/permissions/workflow` shows
`can_approve_pull_request_reviews`. When it is false the action fails with
`GitHub Actions is not permitted to create or approve pull requests`. This is the
setting labelled *Allow GitHub Actions to create and approve pull requests* under
Settings → Actions → General. An organization can pin it, in which case it has to
be changed in the organization settings.

The same endpoint also carries `default_workflow_permissions`, and it does not
need to change. A per-workflow `permissions:` block raises the `GITHUB_TOKEN`
above the repository default, so the generated workflow gets its
`contents: write`, `pull-requests: write` and `issues: write` even where the
default is `read` — and leaving the default at `read` is what keeps the token
read-only in every workflow that does not ask for more, including workflows added
later. Since a `PUT` to that endpoint writes both fields, pass the value the
repository already has back with it.

## Labels

release-please tracks state with the labels `autorelease: pending`,
`autorelease: tagged` and `autorelease: published`, which it manages through the
issues API — hence `issues: write` in the workflow. Dropping that permission
means passing `skip-labeling: true` to the action, and losing the state tracking
that goes with the labels.

## Monorepos

Give `packages` one entry per releasable directory:

```json
{
  "packages": {
    "packages/a": { "release-type": "node" },
    "packages/b": { "release-type": "node" }
  }
}
```

Add `"include-component-in-tag": true` so the tags become
`<component>-v1.2.3` instead of colliding on `v1.2.3`, and seed
`.release-please-manifest.json` with one entry per path. `separate-pull-requests`
decides whether each package gets its own release pull request.
