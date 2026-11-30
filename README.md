# slm-dc-codesys


The playbooks follow the contract of the SLM `ansible_service` (see `docs/development/playbook-migration.md` in the SLM
repository): they target the inventory group `ssh`, deploy receives the application as short-lived pre-signed URL in
the secret variable `slm_secrets.params.application_url` (no access to MinIO from the playbook) and nothing is installed
at job start (image `ghcr.io/eclipse-slm/ansible-ee-codesys`, builtin modules only).
