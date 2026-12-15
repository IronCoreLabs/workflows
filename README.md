# IronCore Labs Workflows

## Bootstrapping

To get workflows set up in a repository, follow these steps. Some of these steps aren't required for these workflows, but they're collected here to make all our repositories consistent.

1. In the GitHub web UI:
   1. Under `General settings`
      - `Allow auto-merge`: yes
      - `Automatically delete head branches`: yes
   1. Under `Collaborators and teams`
      - `ICL-Engineering`: Admin
      - `Ops`: Admin
      - language-specific group: Admin
      - `leeroy-travis`: Write
   1. Under `Branches`, create a new rule for `main` with these settings
      - `Require a pull request before merging`: yes
        - `Require approvals`: yes
        - `Allow specified actors to bypass required pull requests`: `leeroy-travis`
        - `Do not allow bypassing the above settings`: yes
   1. Under `Code security and analysis`, enable all the things.
1. Review the `.github/CODEOWNERS` file. It's unrelated to the workflows, but now's a good chance to check it.
   - Make sure the any groups appearing in `CODEOWNERS` have been granted at least `Write` access to the repository.
1. Examine existing tags and make sure they're compatible with the new system: It will set tags based on the contents of the language-specific version file. If necessary, manually adjust versions so there will be no conflicts.
1. Edit the language-specific version file (`package.json`, `Cargo.toml`, `version.sbt`) and increment to the next pre-release version. (E.g., `1.2.3` -> `1.2.4-pre`) Once your PR is merged, `main` should always be a pre-release.
1. Decide which workflows you're going to use. For a service, it'll likely be: `bump-version.yaml docker.yaml deploy.yaml` plus a language-specific CI workflow.
1. Commit those changes on a branch. Push, PR, and merge.

## Continuous Deployment

These workflows are modular components of a system to manage "deployments" when a PR is merged to `main`. A "deployment" could mean updating a deployment in Kubernetes, or it could mean publishing a new release of a public repository.

1. bump-version: Bumps the patch version.
   - Triggered by merge to main.
   - Removes `-pre` or similar from the version, commits and tags, and creates a GitHub prerelease.
   - Bumps the version, adds `-pre`, and commits to main.
2. docker: Builds a docker container.
   - Pushes the container image to a repo.
   - Triggered by a GitHub prerelease, or workflow_dispatch.
   - Mostly idempotent. Can rebuild a docker container from the original tag, but the container may have different OS packages.
   - If triggered by a prerelease, publishes the release. (This triggers the deploy workflow.)
3. deploy: Updates a deployment.
   - Triggered by publishing a release (`prerelease: false`), or workflow_dispatch.
   - Gets the docker tag either from the release name or a workflow_dispatch required parameter.
4. licensed-copy: Copies a release to the licensed repository.
   - Triggered by checking the box in the "Deploy vX to licensed repository" issue that docker opens. The caller needs an `issues: [edited]` trigger.
   - Starts depot's copy-image workflow, which comments the outcome on the issue.

### Authentication

Several actions require a secret called `WORKFLOW_PAT` to be set to the value of a personal access token with permissions to operate on various repos. A personal access token (PAT) has been created for the `leeroy-travis` user in GitHub, and the value of the token is put into two organization-wide secrets: the workflow secret WORKFLOW_PAT and also the Dependabot secret WORKFLOW_PAT.

The PAT has been configured with `workflow` and `admin:org.read:org` permissions.

To rotate the PAT, log in to leeroy-travis, go to Settings ... Developer settings ... Personal access tokens ... Tokens (classic). Select the "org WORKFLOW_PAT" token, then "Regenerate token". Set the expiration to "never" and save, then copy the value of the token. Then log in as an account that is an admin of the IronCore Labs GitHub organization, go to IronCore ... Settings ... Secrets and variables ... Actions". Edit the "WORKFLOW_PAT" secret, click "enter a new value", and paste the PAT value.

Repeat this process for the "Dependabot" secrets, updating "WORKFLOW_PAT".

## Docker Hub

We have a personal access token (PAT) that we use to authenticate to Docker Hub. Its purpose is to bypass rate limits on pulls from Docker Hub. It shouldn't be necessary on GitHub-owned runners, because they have a special deal with Docker. But on other runners it's important.

The PAT is stored as an organization secret in GitHub, named `DOCKERHUB_TOKEN`. It corresponds to login information kept in `gdrive/IronCore Engineering/IT_Info/leeroy-travis/docker-hub-info.txt.iron`.

To rotate the token:

1. Log in to Docker Hub.
1. Issue a new PAT. It only needs read access to public repositories.
1. Log in to GitHub.
1. Edit the organization secrets for IronCoreLabs, and replace the value of `DOCKERHUB_TOKEN`.

## crates.io

`rust-release.yaml` publishes with [Trusted Publishing](https://crates.io/docs/trusted-publishing) as of `rust-release-v2`: there's no API token, the job exchanges a GitHub OIDC token for one that's scoped to the crate and expires in 30 minutes. Each crate needs a config on crates.io before its first release on v2, or the publish fails.

To set one up, you must already be an owner of a crate that has been published at least once. Go to the crate's `Settings` ... `Trusted Publishing`, `Add` a GitHub config, and fill in:

| Field             | Value                                                                     |
|-------------------|---------------------------------------------------------------------------|
| Repository owner  | `IronCoreLabs`                                                            |
| Repository name   | The crate's repo                                                          |
| Workflow filename | The file in that repo that calls `rust-release.yaml`, e.g. `release.yaml` |
| Environment       | Leave empty unless the repo defines a GitHub environment for releases     |

The workflow filename is the caller's, not `rust-release.yaml`. crates.io identifies the publisher from the OIDC claims of the workflow run that GitHub started, which name the consuming repo and its entry workflow; this repo doesn't appear in the config at all. Repos publishing several crates need one config per crate, all naming the same workflow.

`cargo_command_publish_args` goes after both `cargo package` and `cargo publish`. A workspace that publishes only some of its members needs it: a bare `cargo package` packages the others too, `publish = false` or not, and fails on a path dependency with no version. `--package my-crate` limits the release to that crate.

Two constraints come from crates.io: it rejects the `pull_request_target` and `workflow_run` triggers, and a caller that sets a `permissions` block on the job calling `rust-release.yaml` has to include `id-token: write`, since a called workflow can't hold permissions its caller didn't grant.

Running `rust-release.yaml` with `dry_run: true` also does the token exchange, so a dry run checks the crates.io config rather than just the packaging. The rehearsal has to come from the registered workflow file, so callers expose it as a dispatch input rather than as a separate workflow:

```yaml
on:
  release:
    types: [created]
  workflow_dispatch:
    inputs:
      dry_run:
        description: "Rehearse the release without publishing, to check the crates.io Trusted Publishing config"
        type: boolean
        default: false

jobs:
  rust-release:
    uses: IronCoreLabs/workflows/.github/workflows/rust-release.yaml@rust-release-v2.0.0
    with:
      # inputs is empty on release events, and '' fails dry_run's boolean type check.
      dry_run: ${{ inputs.dry_run || false }}
    secrets: inherit
```

A caller with no `release` trigger can drop the `|| false`.

## Workflow Tag Bumping

Tags are moved automatically when PRs merge to `main`: each reusable workflow declares its major version in a `# tag-version: vN` comment, and the `move-tags.yaml` workflow creates or moves the matching tag. Increment the comment in your PR to release a breaking change as a new major version. See [RELEASING.md](RELEASING.md) for details.

Note: a workflow file that doesn't contain `workflow_call` is treated as CI local to this repo — it's excluded from version checking and never gets a tag. The detection in `move-tags.list.sh` is a literal string match, not yaml parsing, so don't mention `workflow_call` in the comments of a local workflow or it will be mistaken for a reusable one and fail the version check.
