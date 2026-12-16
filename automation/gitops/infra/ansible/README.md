# rhpds.zt_getting_started

Provisioning-gate and hardening roles for the ZT OpenShift Getting Started
catalog items.

## Roles

- `zt_readiness_gate` — after Showroom is up, polls
  `/stream/qa/healthcheck` and fails the provisioning run when the seat is not
  usable. Enabled automatically when the Showroom runtime-automation runner is
  enabled, so it never runs on stages that do not serve the endpoint.
- `zt_olm_role_aggregation` — first workload on the cluster config. Stores
  `OLMConfig.spec.features.roleAggregation.disable` so OLMv0 stops folding
  operator custom-resource permissions into the namespace `admin` and `edit`
  roles (RHSB-2026-022 / CVE-2026-133354), then sweeps aggregation labels OLM
  already created. Fails provisioning when the stored setting does not stick,
  which is how a cluster on a pre-fix build gets caught. Fixed in 4.22.26,
  4.21.46, 4.20.50 and 5.0.4.

Install as a git collection from this directory:

```yaml
requirements_content:
  collections:
    - name: https://github.com/rhpds/zt-ocp4-getting-started.git#/automation/gitops/infra/ansible
      type: git
      version: "{{ zt_getting_started_tag }}"
```
