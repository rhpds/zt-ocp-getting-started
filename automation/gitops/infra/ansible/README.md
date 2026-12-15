# rhpds.zt_getting_started

Provisioning-gate roles for the ZT OpenShift Getting Started catalog items.

## Roles

- `zt_readiness_gate` — after Showroom is up, polls
  `/stream/qa/healthcheck` and fails the provisioning run when the seat is not
  usable. Enabled automatically when the Showroom runtime-automation runner is
  enabled, so it never runs on stages that do not serve the endpoint.

Install as a git collection from this directory:

```yaml
requirements_content:
  collections:
    - name: https://github.com/rhpds/zt-ocp4-getting-started.git#/automation/gitops/infra/ansible
      type: git
      version: "{{ zt_getting_started_tag }}"
```
