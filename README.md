# slm-dc-codesys


The playbooks follow the contract of the SLM `ansible_service` (see `docs/development/playbook-migration.md` in the SLM
repository): they target the inventory group `ssh`, deploy receives the application as short-lived pre-signed URL in
the secret variable `slm_secrets.params.application_url` (no access to MinIO from the playbook) and nothing is installed
at job start (builtin modules only).

## Execution environment

This capability needs no additional collections, roles or Python packages and runs in the default execution environment
of the SLM (`ghcr.io/eclipse-slm/ansible-ee-base`), so `capability.json` sets no `image`. To bring an own one, add a
directory `execution-environment/` and the workflow `.github/workflows/build-execution-environment.yml` and reference the
image in `capability.json` (see the playbook migration guide of the SLM, `docs/development/playbook-migration.md`).
