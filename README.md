# SLM CODESYS capability (slm-dc-codesys)

Deployment capability of [Eclipse SLM](https://github.com/eclipse-slm/slm): installs the CODESYS runtime on a Linux
resource and deploys / undeploys a CODESYS boot application on it.

## Description

* **Install** (`install.yml`): downloads *CODESYS Control for Linux SL 4.10.0.0* and *CODESYS Edge Gateway for Linux
  4.10.0.0* from the CODESYS store, installs the contained Debian packages (CodeMeter, `codesyscontrol`,
  `codesysedge`) with `dpkg` and starts Edge Gateway, CodeMeter and the runtime. Requires a Debian-based Linux (apt,
  dpkg) on a platform supported by CODESYS Control for Linux SL.
* **Uninstall** (`uninstall.yml`): stops the services and purges the packages `codesyscontrol`, `codemeter-lite` and
  `codesysedge`.
* **Deploy** (`deploy.yml`): registers the application in `/etc/CODESYSControl_User.cfg` (section `[CmpApp]`,
  `Application.1 = Name`), downloads the application archive (zip) from `slm_secrets.params.application_url`, extracts
  it to `/var/opt/codesys/PlcLogic/MyApplication` and restarts the runtime.
* **Undeploy** (`undeploy.yml`): stops the runtime and deletes `/var/opt/codesys/PlcLogic/MyApplication`.

| Action | Playbook | Connection | Parameters |
|---|---|---|---|
| `INSTALL` | `install.yml` | `ssh` | none |
| `UNINSTALL` | `uninstall.yml` | `ssh` | none |
| `DEPLOY` | `deploy.yml` | `ssh` | `slm_secrets.params.application_url` (required) |
| `UNDEPLOY` | `undeploy.yml` | `ssh` | none |

`slm_secrets.params.application_url` is a URL the target host can download the application archive from; the SLM
passes a short-lived pre-signed URL of the uploaded application (no storage access from the playbook). `deploy.yml`
checks it in a play on `localhost`. Supported deployment type: `CODESYS`. All playbooks target the inventory group
`ssh`, use `become` and return no results.

## Usage with Eclipse SLM

The capability is defined by `capability.json` in this repository. Import it in the SLM UI under *Resource Management →
Capabilities → Import* with the repository URL `https://github.com/eclipse-slm/slm-dc-codesys` and a tag (e.g.
`1.1.0`); it is also part of the default capabilities the SLM imports at startup. The SLM takes the git `ref` of the
playbooks from the imported tag.

## Usage without Eclipse SLM

The playbooks are plain Ansible playbooks that only use `ansible.builtin`, so any Ansible installation can run them.
Put the target hosts into the group `ssh`:

```yaml
# inventory.yml
all:
  children:
    ssh:
      hosts:
        plc1:
          ansible_host: 192.168.0.30
          ansible_user: admin
          # ansible_become_password: ...   (or run ansible-playbook with -K)
```

Extra vars for `deploy.yml` (the other playbooks need none):

```yaml
# vars.yml
slm_secrets:
  params:
    application_url: "https://files.example.com/my-application.zip"
```

```bash
ansible-playbook -i inventory.yml install.yml
ansible-playbook -i inventory.yml deploy.yml -e @vars.yml
```

`collections/requirements.yml` is empty, nothing has to be installed. To use the same environment as the SLM, run the
playbooks in its default execution environment image:

```bash
docker run --rm -v "$PWD:/runner/project" -w /runner/project \
  -v ~/.ssh:/home/runner/.ssh:ro \
  ghcr.io/eclipse-slm/ansible-ee-base:1.0.0 \
  ansible-playbook -i inventory.yml deploy.yml -e @vars.yml
```

The image runs as user `1000:0` with home `/home/runner`; the mounted SSH key must be readable by uid 1000. The
`Dockerfile` in the repository root is only a development container.

## Execution environment

This capability needs no additional collections, roles or Python packages and runs in the default execution environment
of the SLM (`ghcr.io/eclipse-slm/ansible-ee-base:1.0.0`), so `capability.json` sets no `image`. To bring an own one, add a
directory `execution-environment/` and the workflow `.github/workflows/build-execution-environment.yml` and reference the
image in `capability.json` as `ghcr.io/eclipse-slm/ansible-ee-<name>:${capability.version}` (see the playbook
migration guide of the SLM, `docs/development/playbook-migration.md`).

## Compatibility

| SLM version | capability version | playbook contract | notes |
|---|---|---|---|
| 1.3.0 | – | – | not shipped |
| 1.4.0 | 1.0.0 | – | executed by AWX; shipped as branch `main`, now tagged `1.0.0` |
| 1.5.0 | 1.1.0 | 1.0 | executed by the `ansible_service` |

From SLM 1.5.0 on, compatibility follows the playbook contract (`playbookContract` in `capability.json`): the major
version must equal the SLM's and the minor version must not be greater than the SLM's; the SLM rejects incompatible
capabilities at import.

## License

Apache License 2.0, see [LICENSE](LICENSE).
