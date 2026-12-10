---
name: repo-use-release-please
description: Set the current repository up to release with googleapis/release-please-action. Writes the release-please workflow, release-please-config.json and .release-please-manifest.json, defaulting to release-type `simple` with no CHANGELOG.md and no version.txt, or for a RubyGems gem to release-type `ruby` with a job that pushes the gem through Trusted Publishing, then opens the pull request from a worktree.
argument-hint: "[release-type]"
disable-model-invocation: true
allowed-tools:
  - Bash(cat ${CLAUDE_SKILL_DIR}/reference.md)
  - Bash(git rev-parse:*)
  - Bash(git remote get-url:*)
  - Bash(git symbolic-ref --short:*)
  - Bash(git tag --list:*)
  - Bash(git log --oneline:*)
  - Bash(git status:*)
  - Bash(git ls-files:*)
  - Bash(gh api 'repos/googleapis/release-please-action/contents/package-lock.json?ref=v4':*)
  - Bash(curl -s https://rubygems.org/api/v1/gems/:*)
  - Bash(jq empty:*)
---

Set the current repository up to release with
[googleapis/release-please-action](https://github.com/googleapis/release-please-action).

Release type: `$ARGUMENTS` when an argument was given. Without an argument it is
`ruby` when the repository is a RubyGems gem (step 1), and `simple` otherwise.
That gem check is the only inference: never infer any other release type from
what the repository contains — a `package.json` does not make it `node`.

When the release type is `ruby` and the repository is a gem, the setup also
publishes the gem: the sections marked **Gem** below say what changes.

`${CLAUDE_SKILL_DIR}/reference.md` lists the release types and the config
options. Read it when the release type is not `simple`, or when a step below
points at it. It sits outside the repository, so read it with
`cat ${CLAUDE_SKILL_DIR}/reference.md`, which needs no permission prompt.

## 1. Look at the repository

Run these in the repository the user is in:

* `git rev-parse --show-toplevel` — stop with an explanation if this is not a git
  repository.
* `git remote get-url origin` — the workflow only makes sense for a GitHub
  remote. Report it and ask before continuing if the remote is missing or is not
  GitHub.
* `git symbolic-ref --short refs/remotes/origin/HEAD`, falling back to
  `gh repo view --json defaultBranchRef -q .defaultBranchRef.name` — the branch
  the workflow triggers on.
* `git tag --list 'v*' --sort=-v:refname | head -n 1` — the version the manifest
  is seeded with.
* Whether `release-please-config.json`, `.release-please-manifest.json`,
  `.github/workflows/`, `CHANGELOG.md` or `version.txt` already exist.
* Whether the repository is a gem: exactly one `*.gemspec` at the top level.
  More than one gemspec, or one only in a subdirectory, is not this case — use
  `simple` and say why.

**Gem.** For a gem, also find:

* the gem name, from `spec.name` in the gemspec;
* the version file: the file that defines the `VERSION` constant the gemspec's
  `spec.version` reads, usually `lib/<gem name>/version.rb`. Check that it holds
  the version as one quoted string, such as `VERSION = "1.2.3"` — release-please
  rewrites the quoted version string in that file. If the gemspec writes the
  version itself, or the constant is built some other way, report it and ask;
* whether the `Rakefile` has `require "bundler/gem_tasks"` — publishing runs
  `rake release`. Without it, report that and ask whether to set up publishing
  anyway (the user adds the line) or leave the `push-gem` job out;
* the Ruby version for the publishing job: when `.ruby-version`,
  `.tool-versions` or `mise.toml` names one, `ruby/setup-ruby` reads it on its
  own and the job gives no `ruby-version`. Otherwise use the newest version the
  repository's existing CI workflows run, and `ruby` (the latest stable) when
  there is none;
* whether the gem is on RubyGems.org:
  `curl -s https://rubygems.org/api/v1/gems/<gem name>.json` — JSON with a
  `version` means it is published.

If the repository already has a release-please config, manifest or workflow,
report what is there and ask before overwriting anything.

Also glance at `git log --oneline -20`. If the history does not look like
[Conventional Commits](https://www.conventionalcommits.org/), say so — without
them release-please never proposes a release — but carry on.

## 2. Work in a worktree

Use the `EnterWorktree` tool with `name: release-please`. If the session is
already in a worktree, stay where it is and create a branch there instead. If the
tool is unavailable or fails, create the branch in the working copy the user is
in and say that is what happened.

## 3. Write the files

Three files, and only these three. Do not create `version.txt`, and do not
create `CHANGELOG.md`; leave an existing `CHANGELOG.md` alone.

**`.github/workflows/release-please.yml`** — verbatim, with `main` under
`branches:` replaced by the default branch found in step 1:

```yaml
name: release-please

on:
  push:
    branches:
      - main

# contents: create the tag, the GitHub release and the release branch.
# pull-requests: open and update the release pull request.
# issues: manage the `autorelease: *` labels, which go through the issues API.
permissions:
  contents: write
  pull-requests: write
  issues: write

jobs:
  release-please:
    runs-on: ubuntu-latest
    steps:
      - uses: googleapis/release-please-action@v4
        with:
          config-file: release-please-config.json
          manifest-file: .release-please-manifest.json
```

**Gem.** Use this workflow instead, which pushes the gem to RubyGems.org in the
same run once release-please has created a release. Replace `main` as above, and
set `ruby-version` as found in step 1, dropping the `with:` of `ruby/setup-ruby`
down to `bundler-cache: true` when a version file names the Ruby:

```yaml
name: release-please

on:
  push:
    branches:
      - main

# contents: create the tag, the GitHub release and the release branch.
# pull-requests: open and update the release pull request.
# issues: manage the `autorelease: *` labels, which go through the issues API.
permissions:
  contents: write
  pull-requests: write
  issues: write

jobs:
  release-please:
    runs-on: ubuntu-latest
    outputs:
      release_created: ${{ steps.release.outputs.release_created }}
      tag_name: ${{ steps.release.outputs.tag_name }}
    steps:
      - uses: googleapis/release-please-action@v4
        id: release
        with:
          config-file: release-please-config.json
          manifest-file: .release-please-manifest.json

  push-gem:
    needs: release-please
    if: needs.release-please.outputs.release_created == 'true'
    runs-on: ubuntu-latest
    # id-token: get a RubyGems.org API key through Trusted Publishing.
    permissions:
      contents: read
      id-token: write
    steps:
      - uses: actions/checkout@v6
        with:
          ref: ${{ needs.release-please.outputs.tag_name }}
          persist-credentials: false
      - name: Set up Ruby
        uses: ruby/setup-ruby@v1
        with:
          ruby-version: '4.0'
          bundler-cache: true
      # `rake release` skips tagging and git push because release-please has
      # already created the tag, so this only builds and pushes the gem.
      - uses: rubygems/release-gem@v1
```

Why it is built this way:

* The gem is pushed by a job in the same workflow, not by a workflow on
  `release:` or on a tag push, because a tag or release created with the default
  `GITHUB_TOKEN` does not start other workflows.
* `rubygems/release-gem` gets a short-lived API key through RubyGems.org Trusted
  Publishing, so no API key is stored in the repository's secrets. Only
  `push-gem` gets `id-token: write`, and it gets nothing else that writes.
* It runs `bundle exec rake release`. Bundler's `release:source_control_push`
  skips tagging and `git push` when the tag `v<version>` already exists, which it
  does: release-please has just created it, and `release-gem` fetches the tags
  first. So the job builds and pushes the gem and nothing more. This depends on
  the tag being `v<version>`, release-please's default; do not set
  `include-v-in-tag: false` for a gem.

When step 1 found the gem is not on RubyGems.org yet, its first push goes through
a pending trusted publisher, and `rubygems/release-gem` needs the ID of the
RubyGems.org account that will own the gem: ask the user for it and add

```yaml
        with:
          owner: "<account ID>"
```

to that step. Leave it out for a published gem.

Leave the `push-gem` job out when step 1 found no `bundler/gem_tasks` and the
user chose not to publish.

**`release-please-config.json`** — for the default release type:

```json
{
  "$schema": "https://raw.githubusercontent.com/googleapis/release-please/v17.3.0/schemas/config.json",
  "packages": {
    ".": {
      "release-type": "simple",
      "skip-changelog": true
    }
  }
}
```

The tag in `$schema` is the release-please version that
`googleapis/release-please-action@v4` bundles at the time the skill runs, so the
schema an editor checks the file against matches what the action runs, and the
URL names a fixed schema rather than a moving `main`. Look it up rather than
trusting the `v17.3.0` above, which only shows the format:

```
gh api 'repos/googleapis/release-please-action/contents/package-lock.json?ref=v4' -H 'Accept: application/vnd.github.raw' --jq '.packages["node_modules/release-please"].version'
```

and write `v<the version it prints>`. If the lookup fails, say so and ask which
tag to use; do not fall back to `main`.

`skip-changelog` is what keeps `CHANGELOG.md` out of the release pull request;
the release notes go into the GitHub release instead. The `simple` strategy also
updates `version.txt`, but its updater does not create the file, so leaving it
out of the repository is all it takes to not have one.

For a release type other than `simple`, put that release type in and ask whether
to keep `skip-changelog: true` — a language strategy usually also rewrites a
version in a package manifest, which `skip-changelog` does not affect. See
`reference.md`.

**Gem.** Do not ask about `skip-changelog`; keep it, and name the version file
found in step 1:

```json
{
  "$schema": "https://raw.githubusercontent.com/googleapis/release-please/v17.3.0/schemas/config.json",
  "packages": {
    ".": {
      "release-type": "ruby",
      "version-file": "lib/<gem name>/version.rb",
      "skip-changelog": true
    }
  }
}
```

The `ruby` strategy rewrites the quoted version string in `version-file`, and
the gemspec reads it from there, so the release pull request bumps the gem's
version too.

When `Gemfile.lock` is committed (`git ls-files --error-unmatch Gemfile.lock`),
also add these two to the package:

```json
      "package-name": "<gem name>",
      "include-component-in-tag": false,
```

The strategy rewrites the gem's own `<gem name> (x.y.z)` entry in `Gemfile.lock`
only when it knows the gem name, which comes from `package-name`; without it the
lock file keeps the old version and is out of step with the gemspec, which
`bundle install` in frozen mode — what `bundler-cache: true` runs when a lock
file exists — can refuse. `include-component-in-tag: false` keeps the tag at
`v<version>`, which the publishing job relies on; with `package-name` alone it
would become `<gem name>/v<version>`.

**`.release-please-manifest.json`** — seeded with the version from step 1:

```json
{
  ".": "1.2.3"
}
```

Use `0.0.0` when the repository has no version tag. This file has to be
committed: its updater does not create it either, and without it a release pull
request would carry no changes at all.

Then check whether the seeded version has a GitHub release:
`gh release view <tag>`. If it does not, add a top-level `"bootstrap-sha"` to
`release-please-config.json` with the full SHA of that tag
(`git rev-parse '<tag>^{commit}'`), so release-please does not treat the whole
history as unreleased. See `reference.md` for `bootstrap-sha` versus
`last-release-sha`.

## 4. Check

* `jq empty` on both JSON files.
* `actionlint .github/workflows/release-please.yml` when `actionlint` is
  installed.
* `gh api repos/{owner}/{repo}/actions/permissions/workflow` — the workflow needs
  `can_approve_pull_request_reviews: true`, or the action fails with
  `GitHub Actions is not permitted to create or approve pull requests`. Leave
  `default_workflow_permissions` alone: the workflow file asks for the write
  permissions it needs in its own `permissions:` block, so a repository default of
  `read` works and keeps every other workflow on a read-only token.

Report what the setting is and, when it is false, show the command that fixes it —
with `default_workflow_permissions` set to the value the repository already has,
because this `PUT` writes both fields:

```
gh api -X PUT repos/{owner}/{repo}/actions/permissions/workflow \
  -f default_workflow_permissions=read \
  -F can_approve_pull_request_reviews=true
```

Do not run it yourself unless the user says to. An organization policy can pin
this setting, in which case the fix belongs in the organization settings.

When the `GET` is refused with `Resource not accessible by personal access
token`, the token cannot read the repository's administration settings. Say so,
and what would let it: the *Administration* repository permission on a
fine-grained token — read-only to check, read and write for the `PUT` — or the
`repo` scope on a classic token. The user can also look at the checkbox *Allow
GitHub Actions to create and approve pull requests* under Settings → Actions →
General instead.

**Gem.** Publishing cannot work until RubyGems.org trusts the workflow. Report
what to register there, which the user has to do on RubyGems.org:

* a published gem: on the gem's page, *Trusted publishers* → add a GitHub
  Actions publisher with the repository owner, the repository name, workflow
  filename `release-please.yml` and no environment;
* a gem that is not on RubyGems.org yet: the same plus the gem name, as a
  *pending* trusted publisher in the account settings. The first push of a new
  gem also needs the `owner:` input from step 3. See `reference.md`.

## 5. Commit and open the pull request

Commit with a Conventional Commits message, `ci: release with
release-please-action` unless the user wants another one, push the branch, and
open the pull request with `gh pr create`. Title and body in English.

## 6. Report

* the files written and the release type used;
* the pull request URL;
* the GitHub setting from step 4, if it still needs changing;
* that a `ci:` commit is not user-facing, so the first release pull request
  appears only once a `feat:` or `fix:` commit lands on the default branch — and
  that `release-as` or `initial-version` forces a release before that
  (`reference.md`);
* that tags and releases created with the default `GITHUB_TOKEN` do not trigger
  other workflows, which matters if a publish workflow is meant to run on the
  release (`reference.md`) — for a gem, that the `push-gem` job avoids this by
  running in the same workflow.

**Gem.** Also report:

* the version file and the Ruby version the publishing job uses;
* the Trusted Publisher to register on RubyGems.org from step 4, and that the
  first release's `push-gem` fails until it is there;
* that `push-gem` has never run yet: check its log after the first release.
