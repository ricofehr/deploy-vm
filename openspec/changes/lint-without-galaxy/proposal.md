## Why

The `Ansible Lint` check runs `ansible/ansible-lint-action@v6` on a GitHub-hosted runner. That
action repository no longer resolves, so the check cannot run at all, and the action installed
`ansible/requirements.yml` from Ansible Galaxy, which has answered `503 Service Unavailable` for
days: a real lint failure would look the same as the outage. Every pipeline of the owner's
repositories is meant to run on the cluster's own runners.

## What Changes

- The `build` job (check name `Ansible Lint`, unchanged) no longer uses the action. It checks out the
  role submodules, installs the pinned `ansible-core` and `ansible-lint` from a new
  `requirements.txt`, installs the collections of `ansible/requirements.yml` into a gitignored
  `ansible/collections/` directory (pointed at by `ANSIBLE_COLLECTIONS_PATH` in the job), and runs
  `ansible-lint --offline` from `ansible/` at the configured `production` profile.
- Collections come from Galaxy first. When Galaxy fails, each comes from its GitHub repository at the
  commit of its release tag, listed in a new `.github/scripts/install-collections.sh`. Every run checks
  that this list carries the pinned versions and that the installed versions equal them.
- `ansible.posix` moves from 1.5.1 to 1.5.2: the upstream `1.5.1` tag still declares version 1.5.0 in
  its `galaxy.yml`, so the GitHub fallback could never satisfy the version check. 1.5.2 changes no
  module this repository or its roles use (`synchronize`: documentation only; `sysctl`: unchanged).
- Every job runs on `runs-on: yakir`; `.github/actionlint.yaml` declares the label.
- OpenSpec is initialised and the shared `openspec-archive` workflow is added (it runs on `yakir`).

## Capabilities

### New Capabilities
- `ci-lint`: how the playbook is linted in CI, where the jobs run, and that the lint does not depend
  on Galaxy being up.

### Modified Capabilities

## Impact

- Branch: `ci/lint-without-galaxy`
- Files: `.github/workflows/ansible-lint.yml`, `.github/workflows/openspec-archive.yml` (new),
  `.github/scripts/install-collections.sh` (new), `.github/actionlint.yaml` (new),
  `ansible/requirements.yml`, `requirements.txt` (new), `.gitignore`, `README.md`, `openspec/`.
- No change to the playbook, roles or Terraform, and no `ansible.cfg` (a deploy runs from
  `ansible/` and would read it). PR title type `ci`: no release.
- Needs the `yakir-deploy-vm` scale set (being added by the ai-factory runner change) and, for the
  archive workflow, the `OPENSPEC_ARCHIVE_TOKEN` secret.
