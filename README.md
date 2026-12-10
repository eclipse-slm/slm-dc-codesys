# SLM CODESYS capability (slm-dc-codesys)

Deployment capability of [Eclipse SLM](https://github.com/eclipse-slm/slm): installs the CODESYS runtime on a Linux
resource and deploys / undeploys a CODESYS boot application on it.

## Description

* **Install** (`install.yml`): downloads *CODESYS Control for Linux SL 4.10.0.0* and *CODESYS Edge Gateway for Linux
  4.10.0.0* from the CODESYS store, installs the contained Debian packages (CodeMeter, `codesyscontrol`,
  `codesysedge`) with `dpkg` and starts CodeMeter, the runtime and Edge Gateway as systemd services (see
  [Services](#services)). Requires a Debian-based Linux (apt, dpkg, systemd) on **amd64 (x86_64)**: CODESYS Control
  for Linux SL and its CodeMeter package exist for amd64 only (ARM devices need the separate products CODESYS Control
  for Linux ARM SL / ARM64 SL, which this capability does not install), so `install.yml` fails early on other
  architectures. Of the Edge Gateway package, which contains one deb per platform, only the amd64 deb is installed.
* **Uninstall** (`uninstall.yml`): stops and disables the services, purges the packages `codesyscontrol`,
  `codemeter-lite` and `codesysedge` and removes the systemd units of the runtime and the Edge Gateway.
* **Deploy** (`deploy.yml`): registers the application in `/etc/CODESYSControl_User.cfg` (section `[CmpApp]`,
  `Application.1 = Name`), downloads the application archive (zip) from `slm_secrets.params.application_url`, extracts
  it to `/var/opt/codesys/PlcLogic/MyApplication` and restarts the runtime through systemd.
* **Undeploy** (`undeploy.yml`): stops the runtime through systemd and deletes
  `/var/opt/codesys/PlcLogic/MyApplication`.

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

### Services

CodeMeter ships a systemd unit. The packages `codesyscontrol` and `codesysedge` only ship init scripts
(`/etc/init.d/codesyscontrol`, `/etc/init.d/codesysedge`) that start the process directly, without redirecting to
`systemctl`, and their `postinst` starts it that way. systemd would not know these processes (`systemctl is-active`
reports `inactive` although they run). So `install.yml` installs the native units `files/codesyscontrol.service` and
`files/codesysedge.service` to `/etc/systemd/system/`. They run the same init scripts (`Type=forking`) and share their
PID files (`/run/codesyscontrol.pid`, `/run/codesysedge.pid`), so systemd tracks the real process and restarts it on
failure. `tasks/systemd-services.yml` (used by `install.yml`, `deploy.yml` and `undeploy.yml`) stops a service
through systemd and then through its init script (this catches a process started outside systemd, e.g. by the
`postinst` or by an installation of capability version 2.0.0 or older) and starts it through systemd again. Manage the
services with `systemctl` (`systemctl status|restart codesyscontrol`), not with the init scripts.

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
  ghcr.io/eclipse-slm/slm-ansible-service/ee-base:2.22-1 \
  ansible-playbook -i inventory.yml deploy.yml -e @vars.yml
```

The image runs as user `1000:0` with home `/home/runner`; the mounted SSH key must be readable by uid 1000. The
`Dockerfile` in the repository root is only a development container.

## Execution environment

This capability needs no additional collections, roles or Python packages and runs in the default execution environment
of the SLM (`ghcr.io/eclipse-slm/slm-ansible-service/ee-base:2.22-1`, ansible-core 2.22), so `capability.json` sets no `image`. To bring an own one, add a
directory `execution-environment/` and the workflow `.github/workflows/build-execution-environment.yml` and reference the
image in `capability.json` as `ghcr.io/eclipse-slm/ansible-ee-<name>:${capability.version}` (see the playbook
migration guide of the SLM, `docs/development/playbook-migration.md`).

## Tests

The playbooks are tested with molecule **in the execution environment the SLM runs them in**. This capability has no
own execution environment, so the test image is the molecule variant of the default image of the SLM
(`ghcr.io/eclipse-slm/slm-ansible-service/ee-base:2.22-1` plus molecule, built by the shared workflow from its input `ee-image`).

**Container tests** (scenario `molecule/container`, workflow `.github/workflows/molecule.yml` with the shared workflow
`molecule-container-test.yml` of Eclipse SLM): on every pull request, on pushes to `main`, weekly (Monday 04:17 UTC,
to detect breakage from updated distribution images) and manually. One job per platform builds a privileged container
with systemd from the official distribution image and runs

1. `install.yml` (the `INSTALL` action) and verify: CodeMeter, `codesyscontrol` and `codesysedge` 4.10.0.0 installed,
   the runtime (port 11740), the Edge Gateway (1217) and CodeMeter (22350) listen, their units are active and enabled,
   and exactly one runtime and one Edge Gateway process run, each the main process of its unit,
2. `deploy.yml` (the `DEPLOY` action) with a dummy application archive (`file://` URL as
   `slm_secrets.params.application_url`, `molecule/container/extra-vars.yml`) and verify: application extracted to
   `/var/opt/codesys/PlcLogic/MyApplication`, registered in `/etc/CODESYSControl_User.cfg`, archive removed, runtime
   restarted through systemd (unit active, one process, the main process of the unit),
3. `undeploy.yml` (the `UNDEPLOY` action) and verify: application deleted, runtime stopped (unit inactive, no
   process left),
4. `uninstall.yml` (the `UNINSTALL` action) and verify: packages removed, Edge Gateway and CodeMeter stopped, units
   removed.

The dummy application is not a real CODESYS boot application, so the test covers the playbooks, not the execution
of a PLC program. `molecule/container/prepare.yml` makes the minimal container look like a typical server: package
lists present, `libusb-1.0-0` and `procps` installed (`install.yml` installs the packages with `dpkg -i`, which does
not resolve dependencies), and `/.dockerenv` removed (the maintainer scripts of the CODESYS packages do not register
their init scripts when they detect a container). Run it locally (Docker on a cgroup v2 host, the repository writable
for uid 1000; build the test image as in the shared workflow, `ee/molecule/` of eclipse-slm/slm-ansible-service):

```bash
docker build --build-arg EE_IMAGE=ghcr.io/eclipse-slm/slm-ansible-service/ee-base:2.22-1 -t ee-base-molecule \
  <eclipse-slm/slm-ansible-service checkout>/ee/molecule
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock --group-add "$(stat -c %g /var/run/docker.sock)" \
  -v "$PWD:$PWD" -w "$PWD" -e MOLECULE_IMAGE=debian:13 -e MOLECULE_PLATFORM_NAME=debian13 \
  ee-base-molecule molecule test -s container
```

Containers share the kernel of the runner. Approach and limits: `ee/README.md` (section *Molecule
tests*) in [eclipse-slm/slm-ansible-service](https://github.com/eclipse-slm/slm-ansible-service).

### Test matrix

| Operating system | GitHub Actions (containers) | Jenkins (VMs) |
|---|---|---|
| Ubuntu 26.04 | ✓ `ubuntu:26.04` | – |
| Ubuntu 24.04 | ✓ `ubuntu:24.04` | – |
| Ubuntu 22.04 | ✓ `ubuntu:22.04` | – |
| Ubuntu 20.04, 18.04 | – (end of life, systemd not reliable in containers on cgroup v2) | – |
| Debian 13 | ✓ `debian:13` | – |
| Debian 12 | ✓ `debian:12` | – |
| Debian 11 | – (end of life, systemd not reliable in containers on cgroup v2) | – |
| RHEL family (CentOS, AlmaLinux) | – (not supported: the playbooks use apt/dpkg) | – |
| Windows | – (not supported by the capability) | – |

This repository has no `Jenkinsfile`, so there are no VM tests. Only `amd64` is tested (and supported, see
[Description](#description)).

## Compatibility

| SLM version | capability version | playbook contract | notes | automated tests |
|---|---|---|---|---|
| 1.3.0 | – | – | not shipped | – |
| 1.4.0 | 1.0.0 | – | executed by AWX; shipped as branch `main`, now tagged `1.0.0` | – |
| 1.5.0 | 1.1.0 | 1.0 | executed by the `ansible_service` | – |
| 1.5.0 | `main` (next release) | 1.0 | executed by the `ansible_service` | containers: Ubuntu 22.04/24.04/26.04, Debian 12/13 (see [Test matrix](#test-matrix)) |

From SLM 1.5.0 on, compatibility follows the playbook contract (`playbookContract` in `capability.json`): the major
version must equal the SLM's and the minor version must not be greater than the SLM's; the SLM rejects incompatible
capabilities at import.

## License

Apache License 2.0, see [LICENSE](LICENSE).
