

Syncs Ghost Inspector test suites, tests, and variables from Rabbit configuration.

Use this module when a Rabbit service needs automated browser testing managed through IaC, with test definitions stored alongside infrastructure config.

The sync engine is the [udx/ghostinspector](https://github.com/udx/terraform-provider-ghostinspector) Terraform/OpenTofu provider, so suites, tests, steps, and variables are real managed state: drift shows in plan output, and existing Ghost Inspector objects are adopted instead of duplicated.

## Supported Features

- Suite adoption by configured `suite_id`, or find-or-create by folder and suite name.
- Suite-level options (browser, region, timing) as default test settings.
- Suite concurrency cap (`maxConcurrentTests`) and screenshot capture control (`screenshotTarget`, `screenshotExclusions`; the screenshot keys also work per test).
- Suite schedule configuration (write-only, see notes).
- Suite variable management (including private variables).
- Test adoption by name on first apply, no import runs needed.
- Declared steps always managed: drift triggers a provider-side replacement.
- `execute` references between tests rewired automatically on replacement.
- Test defaults inherited by all tests.

## Prerequisites

- A Ghost Inspector API key stored in GCP Secret Manager.
- GCP credentials with permission to read the API key secret.

## Important Notes

- `gi_api_key` is resolved by R2A from a GCP Secret Manager path before Terraform runs.
- `suite_name` is required in both modes; `folder_name` is required when `suite_id` is empty.
- When `suite_id` is set, the suite is adopted by ID; adoption fails rather than creating a different suite if the ID does not exist.
- `variables` replaces the suite's entire variable set on each apply. Omit to leave variables unmanaged.
- The Ghost Inspector API cannot update steps in place. Declared steps are always managed: when a test's live steps drift from the declared ones, the provider exports the test, overlays the managed fields and steps, deletes it, and re-imports one replacement, with a best-effort restore of the exported definition if the replacement import fails. The replacement receives a new test ID; historical results stay with the removed test. Other tests referencing the replaced test through `execute` steps are rewired by the dependency graph. See Ghost Inspector's [test API](https://docs.ghostinspector.com/public-api/tests/) for the underlying operations.
- The previous engine's `replace_steps_on_change` flag is accepted for configuration compatibility but ignored.
- `description` and `schedule` are write-only: the Ghost Inspector suite update API discards them and never returns them on read, so configured values are kept in Terraform state and UI-side drift is invisible.
- `test_defaults` are shallow-merged into every test definition; test-level values take precedence. They are also pushed to the suite as its default test settings.
- Step `target` accepts a selector string or a list of selector candidates. Step `private: true` masks values in the Ghost Inspector UI and is preserved through replacements.
- `execute` steps use literal Ghost Inspector test IDs. Replacing a shared module test does not rewire its parents in this version (a Terraform child module cannot form graph edges between instances of one resource); update the parent's execute reference to the new ID explicitly after a module replacement. Provider-side cascade rewiring is tracked as a future enhancement.
- Renaming a test's logical slug destroys the old resource address (deleting the live test) before creating the new one; rename via the test's `name` field or `tofu state mv`.
- Suite deletion is refused while the suite still contains tests. Switching between suite_id modes plans a suite replacement and stops at that guard.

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
          steps:
            - command: "open"
              target: ""
              value: "/"
```

## Outputs

| Output | Description |
| --- | --- |
| `resolved_suite_id` | Ghost Inspector suite ID used for the sync, whether configured directly or resolved by the module. |
| `synced_test_ids` | Logical slugs of the tests managed for the suite. |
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
| `suite_id` | string | No | Existing suite ID to adopt. When empty, `folder_name` and `suite_name` are used to find or create the suite. |
| `folder_name` | string | Conditional | Folder name to find or create. Required when `suite_id` is empty. |
| `suite_name` | string | Yes | Suite name; names the suite resource and is used for find-or-create when `suite_id` is empty. |
| `description` | string | No | Suite description (write-only). |
| `options` | map | No | Suite default test settings overrides. Keys are validated against the supported settings surface; unknown keys fail the apply with an explicit error (the previous engine passed any key through). Supported keys: `browser`, `region`, `userAgent`, `geolocation`, `maxWaitDelay`, `maxAjaxDelay`, `globalStepDelay`, `finalDelay`, `autoRetry`, `screenshotCompareEnabled`, `screenshotCompareThreshold`, `screenshotTarget`, `screenshotExclusions`, `failOnJavaScriptError`, `maxConcurrentTests`. |
| `options.maxConcurrentTests` | number | No | Suite-level cap on parallel test execution; `0` is unlimited. Must be `>= 0`. Suite-level only (also accepted in `test_defaults`, where it applies to the suite, not per test). |
| `options.screenshotTarget` | string | No | CSS or XPath selector; the final screenshot captures only that element instead of the whole page. Empty string explicitly clears the API-side value (whole-page capture resumes); omitting the key leaves it unmanaged. Also valid per test. |
| `options.screenshotExclusions` | string | No | Comma-separated CSS selectors hidden before the final screenshot. Empty/omitted semantics as for `screenshotTarget`. Also valid per test. |
| `schedule` | object | No | Suite schedule configuration (write-only). |
| `schedule.enabled` | boolean | No | Enables the schedule. |
| `schedule.interval` | string | No | Schedule interval, such as `daily`. |
| `schedule.time` | string | No | Schedule time, such as `08:00`. |
| `variables` | map | No | Suite variables. Values can be strings or objects with `value` and `private: true`. |
| `test_defaults` | map | No | Default settings inherited by all tests. |
| `tests` | map[test] | No | Map of test definitions keyed by logical slug. Declared steps are always managed; drift replaces the test (new ID, history not carried over). |
