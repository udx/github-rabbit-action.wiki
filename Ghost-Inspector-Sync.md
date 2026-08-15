

Syncs Ghost Inspector test suites, tests, and variables from Rabbit configuration.

Use this module when a Rabbit service needs automated browser testing managed through IaC, with test definitions stored alongside infrastructure config.

## Supported Features

- Suite creation or lookup by folder and suite name.
- Suite-level options (browser, region, timing).
- Suite schedule configuration.
- Suite variable management (including private variables).
- Test import with steps on first apply.
- Test metadata updates on subsequent applies, with opt-in managed-step replacement.
- Test defaults inherited by all tests.

## Prerequisites

- A Ghost Inspector API key stored in GCP Secret Manager.
- GCP credentials with permission to read the API key secret.

## Important Notes

- `gi_api_key` is resolved by R2A from a GCP Secret Manager path before Terraform runs.
- When `suite_id` is empty, the module finds or creates a folder with `folder_name` and a suite with `suite_name` inside it.
- `variables` replaces the suite's entire variable set on each apply. Omit to leave variables unmanaged.
- Test steps are only imported on the first apply by default. The Ghost Inspector API does not support updating steps in place, so only metadata is updated on subsequent applies.
- Set `replace_steps_on_change: true` on an individual test with at least one declared `steps` entry to compare its managed steps with the existing test. When they differ, R2A exports the current test, overlays the manifest-managed fields and steps, then deletes and re-imports one replacement after the export and delete succeed. If that replacement import fails, R2A makes one best-effort import of the exported definition to restore the deleted test before failing the apply. This preserves Ghost Inspector settings not modeled by R2A, such as notifications, data sources, schedules, and viewport settings. The replacement receives a new Ghost Inspector test ID; historical results stay with the removed test and are not carried forward. See Ghost Inspector's [test API](https://docs.ghostinspector.com/public-api/tests/) for the update and delete operations.
- `test_defaults` are shallow-merged into every test definition; test-level values take precedence.

## Minimal Example

```yaml
services:
  - name: "Ghost Inspector Sync"
    module: "ghost-inspector-sync"
    id: "gi-sync"
    deployment_order: 160
    configurations:
      gi_api_key: "projects/<project-id>/secrets/<ghost-inspector-api-key-secret>"
      folder_name: "My App"
      suite_name: "Production Tests"
      tests:
        homepage:
          name: "Homepage loads"
          startUrl: "https://example.com/"
          replace_steps_on_change: true
          steps:
            - command: "open"
              target: ""
              value: "/"
```

## Outputs

| Output | Description |
| --- | --- |
| `resolved_suite_id` | Ghost Inspector suite ID used for the sync, whether configured directly or resolved by the module. |
| `synced_test_ids` | List of Ghost Inspector test IDs that were synced. |
| `test_count` | Number of tests configured for sync. |
| `synced_variable_names` | Names of suite variables managed by this module. |
| `variable_count` | Number of suite variables configured for sync. |

## Full Configuration Schema

The fields below are public module inputs under `configurations`.

```yaml
configurations:
  gi_api_key: ""
  suite_id: ""
  folder_name: ""
  suite_name: ""
  description: ""
  options: {}
  schedule: {}
  variables: {}
  test_defaults: {}
  tests: {}
```

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `gi_api_key` | string | Yes | Ghost Inspector API key or GCP Secret Manager path. |
| `suite_id` | string | No | Existing suite ID. When empty, `folder_name` and `suite_name` are used. |
| `folder_name` | string | Conditional | Folder name to find or create. Required when `suite_id` is empty. |
| `suite_name` | string | Conditional | Suite name to find or create. Required when `suite_id` is empty. |
| `description` | string | No | Suite description synced on every apply. |
| `options` | map | No | Suite-level options passed to the GI suite update API. |
| `schedule` | object | No | Suite schedule configuration. |
| `schedule.enabled` | boolean | No | Enables the schedule. |
| `schedule.interval` | string | No | Schedule interval, such as `daily`. |
| `schedule.time` | string | No | Schedule time, such as `08:00`. |
| `variables` | map | No | Suite variables. Values can be strings or objects with `value` and `private: true`. |
| `test_defaults` | map | No | Default settings inherited by all tests. |
| `tests` | map[test] | No | Map of test definitions keyed by logical slug. |
| `tests.<slug>.replace_steps_on_change` | boolean | No | When `true`, replace an existing test only if its managed steps differ. Defaults to `false`. Replacement creates a new test ID and does not retain the removed test's history. |
