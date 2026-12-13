# Automated dependency updates → semantic release → container registry

An end-to-end GitHub Actions setup that automates the whole lifecycle of a
container image.

```
Dependabot          PR check (pr.yml)        semantic-release        docker-publish
  opens a PR   ──►   build image, and    ──►  on push to master:  ──► on release published:
  bumping            auto-merge if green      tag + GitHub Release     push to registry
  alpine:3.12                                                          (latest, 3, 3.2, 3.2.1)
```

## The parts

### 1. Keep the base image current — [.github/dependabot.yml](.github/dependabot.yml)

Dependabot watches the [Dockerfile](Dockerfile) and opens a pull request when a
newer Alpine tag is available, bumping `FROM alpine:3.12` for you.

It also watches the actions used in the workflows (`actions/checkout@v7`,
`docker/build-push-action@v7`, …) once a week. All action bumps of one run
arrive **grouped** in a single PR, "bump the github-actions group with N
updates", rather than one PR per action — see below for why.

### 1b. Validate & auto-merge PRs — [.github/workflows/pr.yml](.github/workflows/pr.yml)

Every pull request builds the Docker image (multi-arch, nothing pushed). For
**Dependabot** PRs, a second job runs only `needs:` the build — so it can merge
only when the build passed — and merges the PR automatically (a regular merge
commit). The merge lands on `master`, which kicks off Part 2.

> **Note on merging:** the merge job merges directly (`gh pr merge --merge`).
> This works out of the box with no branch protection. If `master` is protected
> with *required status checks*, a direct merge can race the checks — switch the
> command to `gh pr merge --auto --merge`, enable **Settings → General → Allow
> auto-merge**, and add the `Build image` check to branch protection. If
> protection also requires a review, the bot must `gh pr review --approve` first.
> To auto-merge only patch/minor bumps, gate the merge step on
> `steps.meta.outputs.update-type` from the `dependabot/fetch-metadata` step.

### 2. Tag & release on merge to master — [.github/workflows/release.yml](.github/workflows/release.yml)

Every push to `master` runs [semantic-release](https://semantic-release.gitbook.io/).
It reads the [Conventional Commit](https://www.conventionalcommits.org/) messages
since the last release, decides the next version, creates the git tag, and
publishes a GitHub Release. Configuration lives in [.releaserc.yaml](.releaserc.yaml).

### 2b. Turn hand-pushed tags into releases — [.github/workflows/tag-release.yml](.github/workflows/tag-release.yml)

Part 3 keys **only** on the `release` event. That keeps it from firing twice per
semantic-release run (a tag push *and* a release publish would both trigger it).
The trade-off: a `vX.Y.Z` tag pushed **by hand** wouldn't produce an image,
because nothing turned it into a release.

This workflow closes that gap — on any pushed `v*.*.*` tag it creates a matching
GitHub Release (with auto-generated notes), which then drives Part 3. For tags
that semantic-release pushed it detects the release already exists and does
nothing, so it only ever acts on manual tags.

Version bump is driven by commit prefixes:

| Commit prefix              | Release |
| -------------------------- | ------- |
| `fix:`                     | patch → `3.2.1` |
| `chore(deps):` (Dependabot uses this) | patch → `3.2.1`, via a custom `releaseRule` |
| `feat:`                    | minor → `3.3.0` |
| `feat!:` / `BREAKING CHANGE:` | major → `4.0.0` |

> Note: plain `chore:` triggers **no** release under semantic-release's default
> rules. Only the `chore(deps)` scope is mapped to a patch (see
> [.releaserc.yaml](.releaserc.yaml)), so hand-written chores stay release-free
> while dependency bumps still ship.

### 3. Build & push Docker images on release — [.github/workflows/docker-publish.yml](.github/workflows/docker-publish.yml)

Publishing a release builds a multi-arch image and pushes it to a container
registry — Docker Hub unless configured otherwise, see
[Pushing to another registry](#pushing-to-another-registry). (A
hand-pushed `vX.Y.Z` tag gets there too — Part 2b turns it into a release
first.) `docker/metadata-action` expands the semver tag into the conventional
Docker tags:

```
v3.2.1  →  docker.io/youruser/yourapp:latest, …:3, …:3.2, …:3.2.1
```

Pre-releases like `v3.2.1-rc.1` are pushed under that exact tag only and are not
marked `latest`.

## Required repository configuration

**Secrets** (Settings → Secrets and variables → Actions → *Secrets*):

| Name                | Value |
| ------------------- | ----- |
| `REGISTRY_PASSWORD` | Password or access token for the registry — for Docker Hub an [access token](https://hub.docker.com/settings/security). Not needed for the GHCR option |

`GITHUB_TOKEN` is provided automatically — no setup needed.

**Variables** (Settings → Secrets and variables → Actions → *Variables*):

| Name                | Value |
| ------------------- | ----- |
| `REGISTRY`          | Registry host, e.g. `ghcr.io` or `quay.io`. Optional: defaults to `docker.io` (Docker Hub) |
| `REGISTRY_USERNAME` | Login name on the registry. Optional: defaults to the GitHub owner name, lowercased |
| `IMAGE`             | Image path on the registry, **without** the host, e.g. `youruser/yourapp`. Optional: defaults to this GitHub repository's `owner/name`, lowercased |

All three are only needed when the registry names differ from the GitHub ones.
With none set, `MyUser/My-App` on GitHub logs in to Docker Hub as `myuser` and
pushes `docker.io/myuser/my-app`. The image is always lowercased, because image
references must be lowercase on every registry. A `REGISTRY_USERNAME` you set
yourself is passed through as is — only the GitHub-owner fallback is lowercased.

The username is deliberately a variable, not a secret. It isn't sensitive —
it's usually part of every public image name — and GitHub masks every secret
value as `***` in the logs, so as a secret it would turn
`docker.io/youruser/yourapp` into `docker.io/***/yourapp` throughout the build
output.

### Pushing to another registry

Nothing in the workflow is specific to Docker Hub except two defaults:
`docker/login-action` logs in to Docker Hub when it gets no `registry`, and an
image name without a host means `docker.io/…`. The workflow makes both explicit
through the `REGISTRY` variable, so:

- **Quay, GitLab, Harbor, self-hosted, …** — set `REGISTRY` (and
  `REGISTRY_USERNAME` / `IMAGE` if the names differ) and store the registry's
  access token as `REGISTRY_PASSWORD`.
- **GitHub Container Registry** — set `REGISTRY` to `ghcr.io`, then in
  [docker-publish.yml](.github/workflows/docker-publish.yml) switch the login to
  the commented-out **`OPTION GHCR`** lines and uncomment the job's
  `permissions:` block (`packages: write`). It logs in with the workflow's own
  `GITHUB_TOKEN`, so there is no secret to create or rotate.
- **AWS ECR** doesn't fit this pattern: it authenticates through
  `aws-actions/configure-aws-credentials` + `aws-actions/amazon-ecr-login`
  instead of a username/password, and the repository must exist before the
  first push.

## Cross-workflow triggering (the automatic chain has a catch)

The diagram at the top shows each stage kicking off the next. Two of those
handoffs — **auto-merge → release** and **release → docker-publish** — depend on
one workflow's action triggering the next workflow. **Out of the box, they
won't fire.**

GitHub blocks this on purpose:

> events triggered by the `GITHUB_TOKEN`, with the exception of
> `workflow_dispatch` and `repository_dispatch`, will not create a new workflow
> run
> — [GitHub docs](https://docs.github.com/en/actions/security-for-github-actions/security-guides/automatic-token-authentication#using-the-github_token-in-a-workflow)

It's a guard against workflows recursively spawning each other. The fallout in
this repo:

- The Dependabot merge in [pr.yml](.github/workflows/pr.yml) pushes to `master`
  as `github-actions[bot]` → **release.yml does not run.**
- The GitHub Release in [release.yml](.github/workflows/release.yml) is created
  as `github-actions[bot]` → **docker-publish.yml does not run.**

For a demo, you can just perform the later step by hand (merge the PR yourself,
or publish the release / push a `vX.Y.Z` tag manually). To make the chain fully
automatic, the triggering events must originate from an identity that **isn't**
the automatic token. Two options — pick one:

All three workflows that hand off to the next stage —
[pr.yml](.github/workflows/pr.yml), [release.yml](.github/workflows/release.yml)
and [tag-release.yml](.github/workflows/tag-release.yml) — already contain the
wiring for every choice. Each spot that needs a token has a **`DEFAULT`**
(`GITHUB_TOKEN`), an **`OPTION A`** and an **`OPTION B`** line; keep exactly one
per spot and comment out the others. As shipped, Option A is active.

### Option A — GitHub App token (recommended)

A GitHub App is its own identity (`your-app[bot]`), distinct from
`github-actions[bot]`, so events it creates *do* trigger downstream workflows.
It hands out short-lived (~1 h) tokens, so there's no long-lived credential to
leak or rotate on a schedule.

1. **Create the App** — Settings → Developer settings → **GitHub Apps** → *New
   GitHub App*. Give it a name (this becomes the `[bot]` author), set any
   Homepage URL, and **uncheck Webhook → Active** (not needed).
2. **Permissions** — under *Repository permissions* grant: **Contents:
   Read and write**, **Issues: Read and write**, **Pull requests: Read and
   write**, **Workflows: Read and write**. The first three mirror the
   `permissions:` blocks in the workflows. *Workflows* has no counterpart there
   (the `GITHUB_TOKEN` can never get it), but the auto-merge needs it, see
   [Why the App needs *Workflows*](#why-the-app-needs-workflows) below.
   - Adding a permission to an App that is already installed doesn't take
     effect on its own: the installation has to accept it (Settings →
     Applications → *Installed GitHub Apps* → the App → review the request).
3. **Create**, then note the **App ID** on the App's General page.
4. **Generate a private key** (same page) — a `.pem` file downloads. Treat it
   like a password.
5. **Install the App** → *Install App* → your account/org → **Only select
   repositories** → this repo.
6. **Store the credentials** (Settings → Secrets and variables → Actions):
   - Variable **`RELEASE_APP_ID`** = the App ID number
   - Secret **`RELEASE_APP_PRIVATE_KEY`** = the full contents of the `.pem`
     file (including the `-----BEGIN…`/`-----END…` lines)
   - **Also** add `RELEASE_APP_PRIVATE_KEY` as a *Dependabot* secret (Settings
     → Secrets and variables → **Dependabot**): the auto-merge job in pr.yml
     only runs for Dependabot PRs, and those runs can't read Actions secrets.
7. **Keep the `OPTION A` lines** active in all three workflows (the default as
   shipped), including the *Generate app token* steps.

#### Why the App needs *Workflows*

GitHub only lets a token with the *Workflows* permission create or change files
under `.github/workflows/`. Without it, the auto-merge in pr.yml fails with:

```
GraphQL: refusing to allow a GitHub App to create or update workflow
`.github/workflows/docker-publish.yml` without `workflows` permission (mergePullRequest)
```

Confusingly, it doesn't fail every time. When Dependabot bumps an action, its
PR changes workflow files — but merging an up-to-date PR only takes over the
file contents Dependabot already wrote, which GitHub accepts. It fails when the
PR is **behind** `master` in a workflow file it touches, typically because two
action bumps were opened at the same time and the first one has just been
merged. The merge then has to combine both changes into a version of the file
that exists in neither commit, which counts as the App writing a workflow
itself.

With *Workflows: Read and write* granted, both cases merge.

[dependabot.yml](.github/dependabot.yml) also avoids the situation in the
first place: it groups all action bumps of a run into **one** PR, which can't
fall behind a sibling PR. (Grouping has a second benefit: Dependabot keeps at
most five PRs per ecosystem open by default and opens no further ones until
some are closed; a single group PR never reaches that limit.)

### Option B — Fine-grained Personal Access Token (quicker, less ideal)

Simpler to set up, but it's tied to a user account and is long-lived (needs
rotation).

1. **Create the PAT** — Settings → Developer settings → **Personal access
   tokens → Fine-grained tokens** → *Generate new token*.
2. **Resource owner** = you/your org, **Repository access** = *Only select
   repositories* → this repo.
3. **Repository permissions**: **Contents: Read and write**, **Issues: Read and
   write**, **Pull requests: Read and write**, **Workflows: Read and write**
   (same reason as for the App, see
   [Why the App needs *Workflows*](#why-the-app-needs-workflows)). Set an expiry
   and put a reminder to rotate it.
4. **Store it** as secret **`RELEASE_TOKEN`**, both as an *Actions* and as a
   *Dependabot* secret (see the note in Option A).
5. **Switch every spot to its `OPTION B` line** in all three workflows, and
   comment out the *Generate app token* steps — without the App credentials
   they would fail.

## Notes & gotchas

- **Conventional Commits are required** for semantic-release to cut versions.
  The Dependabot config uses the `fix` prefix so image bumps ship as patch
  releases.
- **The chain isn't automatic by default:** the `GITHUB_TOKEN` cannot trigger
  downstream workflows, so auto-merge → release and release → docker-publish
  need a GitHub App token or PAT. See
  [Cross-workflow triggering](#cross-workflow-triggering-the-automatic-chain-has-a-catch)
  above.
- **`GITHUB_TOKEN` and protected branches:** the default token cannot push to a
  branch protected against direct pushes, but semantic-release here only creates
  tags/releases, which the granted `contents: write` permission covers. If your
  release setup needs to push commits (e.g. a changelog) to a protected
  `master`, use a PAT or a GitHub App token instead.
- **First release:** with no prior tags, semantic-release starts at `1.0.0` on
  the first `feat:` (or `1.0.0` per its default). Push an initial `v1.0.0`
  release manually if you want a specific starting point.
