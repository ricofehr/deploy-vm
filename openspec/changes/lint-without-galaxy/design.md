## Context

The playbook (`ansible/playbook.yml`) pulls five roles in as git submodules (`base`, `git`,
`gitconfig`, `oh-my-zsh`, `vim`) and two local ones (`ansible`, `devtools`). `ansible/.ansible-lint`
sets profile `production` and excludes the submodule roles and `collections`. The repository's own
code uses one non-builtin module, `ansible.posix.synchronize`; the submodule roles also use
`community.general` and `ansible.posix.sysctl`. Both collections are pinned in
`ansible/requirements.yml`. The cluster runners use GitHub's stock runner image: git, curl and sudo,
no python3.

## Goals / Non-Goals

**Goals:** a green check means ansible-lint ran and passed at profile `production`; a Galaxy outage
does not turn it red; the collection versions are reproducible; every job runs on `yakir`.

**Non-Goals:** changing the playbook, the roles or Terraform; linting the submodule roles (each is
linted in its own repository); vendoring the collections; caching between runs; a shellcheck job.

## Decisions

- **Run the tools directly instead of the action.** `pip install -r requirements.txt` gives the same
  ansible-core/ansible-lint pair as a local venv; `ansible-lint --offline` stops ansible-lint from
  installing `requirements.yml` itself.
- **Lint from `ansible/`**, where `.ansible-lint` lives, instead of copying it to the root and
  rewriting its exclusions as the old job did.
- **Check out the submodules.** The syntax check loads every role of the playbook; the submodule
  roles stay excluded from the rules.
- **`ANSIBLE_COLLECTIONS_PATH` in the job, not an `ansible.cfg`.** `deploy-to-azure` runs
  `ansible-playbook` from `ansible/`, so an `ansible.cfg` there would change where a real deploy finds
  its collections. The variable confines the lint to the pinned set. `ansible/collections/` is
  gitignored and already excluded by `.ansible-lint`. It is playbook-adjacent, so a local deploy after
  a local lint would use the same pinned versions there.
- **The lint itself proves the collections are used.** ansible-lint's syntax check fails on
  `ansible.posix.synchronize` (in `roles/devtools`) when it does not resolve, so no separate
  `ansible-doc` step is needed. `community.general` is used only by the excluded submodule roles; it
  is installed because it is pinned, and its version is checked like the other.
- **Fallback by commit SHA, not by tag.** Tags can move; `git+https://…,<sha>` cannot. The table
  (`name version commit`) lives in the install script and its version column is checked against
  `requirements.yml` on every run, so a pin bumped without its fallback line fails even while Galaxy
  is up. The commit column is only proven when the fallback runs (the installed version must then
  match): bump both columns together, from the release tag's commit.
- **Installed version read from `MANIFEST.json`** in `ansible/collections/`, not from
  `ansible-galaxy collection list`, which also searches other paths.
- **`ansible.posix` 1.5.2 instead of 1.5.1.** The upstream `1.5.1` tag ships `galaxy.yml` version
  1.5.0, so a build from that commit installs as 1.5.0 and the version check fails. 1.5.2 is the
  closest release whose tag builds as itself; its diff touches no module used here beyond a
  documentation line. `community.general` stays at 7.0.1.

## Risks / Trade-offs

- [GitHub down as well] → the job fails red, which is right: nothing was linted.
- [Dependabot bumps `requirements.yml` alone] → the table check fails and names both versions.
- [pip resolves unpinned transitive dependencies] → same as the action; the direct tools are pinned.
- [Old collections on a new ansible-core] → only the lint runs them; it passes with 7.0.1 and 1.5.2.

## Follow-ups

- **Tag commits checked on every run.** The version column alone does not prove the commit; `git ls-remote --tags` of `refs/tags/<version>` (and its peeled `^{}` line) must equal the fallback commit, so a mistyped commit fails on every run instead of at the next Galaxy outage. It costs one request per collection to GitHub, which the fallback needs anyway.
- **Dependabot.** Weekly updates for GitHub Actions, the pip-pinned lint tools and every other supported manifest; Galaxy collections have no Dependabot ecosystem, so they stay manual (with their fallback line).
- **Unreachable GitHub is reported as such.** The tag lookup retries twice (5 s, 10 s); when GitHub still cannot be reached, the error says so instead of reporting the tag as missing.
- **Dependabot exceptions.** The two outside authors' role submodules (`ansible/roles/git`, `ansible/roles/oh-my-zsh`) are ignored: Dependabot would move them to an unreleased branch head that runs as root on every VM. azurerm majors are ignored: with `~>3.0` and no lock file, azurerm 4 is the only PR Dependabot could open, and no CI job checks Terraform.
