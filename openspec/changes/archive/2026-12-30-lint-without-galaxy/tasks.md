## 1. Pinned tools and collections

- [x] 1.1 Add `requirements.txt` (ansible-core 2.22.1, ansible-lint 26.11.1); move `ansible.posix` to 1.5.2 in `ansible/requirements.yml`
- [x] 1.2 Gitignore `ansible/collections/` (already excluded in `ansible/.ansible-lint`)
- [x] 1.3 Add `.github/scripts/install-collections.sh`: fallback table checked against `ansible/requirements.yml`, Galaxy install with a timeout, GitHub fallback at the pinned commit, installed version read from `MANIFEST.json`
- [x] 1.4 Check locally: with Galaxy down the fallback installs 7.0.1 and 1.5.2; a changed pin fails naming both versions; a broken `requirements.yml` fails; shellcheck clean; `ansible-lint --offline` passes at profile `production`, and fails when `ansible.posix` is missing

## 2. Workflows on yakir

- [x] 2.1 Rewrite `.github/workflows/ansible-lint.yml` (job `build`, name `Ansible Lint`): `runs-on: yakir`, timeout, `contents: read`, checkout (with submodules) and setup-python pinned by SHA, `ANSIBLE_COLLECTIONS_PATH`, the install script, `ansible-lint --offline` from `ansible/`
- [x] 2.2 Add `.github/actionlint.yaml` declaring `yakir`; actionlint clean

## 3. OpenSpec and docs

- [x] 3.1 `openspec init`, copy the shared `openspec-archive.yml` verbatim
- [x] 3.2 README: how to lint locally and what CI runs

## 4. Live check

- [x] 4.1 Once the `yakir-deploy-vm` scale set is live (ai-factory runner change merged): `Ansible Lint` runs on a runner pod of it and passes Done: on PR #1, both runs passed on `yakir-deploy-vm` runner pods (e.g. `yakir-deploy-vm-runner-2qqxl`); the log shows Galaxy failing and the GitHub fallback.

## 5. Follow-ups asked during review

- [x] 5.1 Check on every run that each fallback commit is the commit its release tag points to (`git ls-remote`, annotated tags peeled); a mistyped commit fails at once. Verified locally: the real table passes, a commit with one changed character fails naming both commits
- [x] 5.2 Add `.github/dependabot.yml` (weekly, minor/patch grouped per ecosystem) for every manifest Dependabot supports; list the uncovered pins in its header. Validated with `check-jsonschema --builtin-schema vendor.dependabot`
- [x] 5.3 Retry the tag lookup twice and report an unreachable GitHub separately from a wrong tag. Verified: with github.com redirected to an invalid host, every collection fails with "could not reach GitHub"; the real table passes
- [x] 5.4 Dependabot ignores the outside authors' role submodules and azurerm majors; the header lists the molecule image and the Vagrant box
