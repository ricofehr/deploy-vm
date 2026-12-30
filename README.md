# deploy-vm

Vm with useful packages and softwares for deploy applications: azcli, awscli, ansible, terraform, kubectl, helm, podman

## Local install

```
$ git submodule update --init --recursive
$ vagrant up
```

## Azure Deployment

Deploy to azure
- a resource group
- a dedicated vnet
- 2 subnets : one for the deploy VM and one for the bastion VM
- 1 Azure Virtual Machine
- Security group to allow only inbound SSH for OWN_IP

(Optional) Prepare a .tfenv file with service principal data
```
#!/bin/sh

export ARM_CLIENT_ID="XXXXXXXXXXXXXXXXXXXXXXXXX"
export ARM_CLIENT_SECRET="XXXXXXXXXXXXXXXXXXXXXXX"
export ARM_TENANT_ID="XXXXXXXXXXXXXXXXXXXXXX"
export ARM_SUBSCRIPTION_ID="XXXXXXXXXXXXXXXXXXXXXXX"
```

Run with arguments (replace OWN_IP, PREFIX_NAME and SSH_USERNAME with your values)
```
$ ./deploy-to-azure -i $OWN_IP -p $PREFIX_NAME -s $SSH_USERNAME
```

## Lint

```sh
git submodule update --init --recursive
pip install -r requirements.txt
.github/scripts/install-collections.sh   # ansible/requirements.yml into ansible/collections/ (Galaxy, else GitHub)
cd ansible && ANSIBLE_COLLECTIONS_PATH="$PWD/collections" ansible-lint --offline   # profile "production" (.ansible-lint)
```

CI (`.github/workflows/ansible-lint.yml`, check `Ansible Lint`) runs the same commands on the
self-hosted `yakir` runners. The install script falls back to each collection's GitHub repository at
a pinned commit when Galaxy fails. Bumping a collection in `ansible/requirements.yml` means bumping
its line in the script's `FALLBACK` table too (version and the release tag's commit); every run
checks the version, the commit is only exercised when the fallback runs.
