# ci-lint Specification

## Purpose

How the playbook is linted in CI: ansible-lint at the production profile, with pinned tools, on the cluster's self-hosted runners, and without depending on Ansible Galaxy being up.

## Requirements

### Requirement: The playbook is linted in CI on the cluster runners
The `build` job (check `Ansible Lint`) SHALL run ansible-lint from `ansible/` at the profile of
`ansible/.ansible-lint` on every push and pull request, with the role submodules checked out, the
pinned tools of `requirements.txt` and the pinned collections of `ansible/requirements.yml`. Every job
of the repository SHALL run on the cluster's self-hosted runners (`runs-on: yakir`).

#### Scenario: Pull request is linted
- **WHEN** a pull request is opened or updated
- **THEN** the `Ansible Lint` check runs `ansible-lint --offline` and fails on any error-level violation

#### Scenario: Collection does not resolve
- **WHEN** `ansible.posix.synchronize` cannot be resolved from the installed collections
- **THEN** the `Ansible Lint` check fails

#### Scenario: Jobs run on the cluster runners
- **WHEN** any workflow job of the repository starts
- **THEN** it runs on a runner of the `yakir` scale set, not on a GitHub-hosted runner

### Requirement: The lint does not depend on Galaxy
When Ansible Galaxy fails, the `build` job SHALL install each collection pinned in
`ansible/requirements.yml` from its GitHub repository at a pinned commit. It SHALL fail when the
fallback table does not carry the pinned version or when an installed version differs from the pinned
one.

#### Scenario: Galaxy is unavailable
- **WHEN** Ansible Galaxy answers with an error while the job installs the collections
- **THEN** the job installs each collection from GitHub at its pinned commit and ansible-lint decides
  the result

#### Scenario: Fallback table out of date
- **WHEN** `ansible/requirements.yml` pins a version the fallback table does not list
- **THEN** the job fails and names the collection and both versions, whether Galaxy is up or not
