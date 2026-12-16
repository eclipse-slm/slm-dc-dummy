# SLM Dummy capability (slm-dc-dummy)

Dummy deployment capability of [Eclipse SLM](https://github.com/eclipse-slm/slm) for development and tests. Its
playbooks do nothing but print a message, so the whole capability machinery (import, actions, jobs of the Ansible
Service, service deployments) can be exercised without changing a resource.

| Action | Playbook | Connection |
|---|---|---|
| `INSTALL` | `install.yml` | `ssh`, `WinSsh`, `WinRM` |
| `UNINSTALL` | `uninstall.yml` | `ssh`, `WinSsh`, `WinRM` |
| `DEPLOY` | `deploy.yml` | `ssh`, `WinSsh`, `WinRM` |
| `UPDATE` | `deploy.yml` | `ssh`, `WinSsh`, `WinRM` |
| `UNDEPLOY` | `undeploy.yml` | `ssh`, `WinSsh`, `WinRM` |
| `CHECK` | `check.yml` | `ssh`, `WinSsh`, `WinRM` |

Supported deployment types: `DOCKER_CONTAINER`, `DOCKER_COMPOSE`.

## Playbook contract

The capability follows the playbook contract `1.0` of the SLM Ansible Service (see the
[playbook author documentation](https://eclipse-slm.github.io/slm/docs/development/playbook-migration/)): it is
declared in `capability.json`, the playbooks run on the implicit `localhost` of the job and read the extra var `slm`
only to print it. The playbooks use `ansible.builtin` only, so no execution environment of its own is needed: the
actions have no `image` and run in the default image of the Ansible Service (`ghcr.io/eclipse-slm/slm-ansible-service/ee-base`).

## Usage with Eclipse SLM

Import the capability in the SLM UI under *Resource Management → Capabilities → Import* with the repository URL
`https://github.com/eclipse-slm/slm-dc-dummy` and a tag, or reference it in the capabilities the SLM initializer
imports at startup. The SLM sets `repo` and `ref` of the actions to the imported repository and tag. The `id` in
`capability.json` stays the same across tags, so importing a new tag updates the existing capability.

## Usage without Eclipse SLM

```
ansible-playbook install.yml
```

## Check

`.github/workflows/check.yml` validates `capability.json` and runs `ansible-playbook --syntax-check` for every
playbook of the capability in `ghcr.io/eclipse-slm/slm-ansible-service/ee-base:2.22-1` (ansible-core 2.22).

The `CHECK` action (used for post-deployment checks of a service offering version) succeeds unless the playbook variable
`check_fail` is true. Set it through the `parameters` of the check rule of a version, e.g. `{"check_fail": true}`, to
make the check fail and trigger an automatic rollback.
