# Deployment architecture and rollout

Rabbit deployment has four execution layers. Each layer owns one part of the contract so callers do not need to duplicate lifecycle, authentication, or container-runtime behavior.

```text
caller repository
  -> udx/gh-workflows infra-build
  -> udx/github-rabbit-action
  -> usabilitydynamics/rabbit-automation-action image (R2A)
  -> usabilitydynamics/udx-worker base image
```

`udx/r2a-fb` is adjacent to this path. `infra-build` uses it after a successful apply to write sparse Firebase deployment metadata; it is not the R2A execution engine.

## Ownership

| Layer | Owns | Must not own |
| --- | --- | --- |
| Caller repository | Triggering workflow, repository config, environment policy, variables, secrets, and requested operation | Shared lifecycle algorithms, Terraform execution, or container internals |
| `infra-build` | Input validation, GitHub Environment/concurrency selection, Google and optional AWS authentication, Firebase metadata, and optional New Relic marker | Rabbit config merging, deployment guardrails, or R2A process behavior |
| `github-rabbit-action` | Lifecycle resolution, config discovery and merge, guardrails, R2A invocation, plan/report artifacts, PR comments, and Slack notification | Acquiring cloud credentials or maintaining the R2A image |
| R2A | OpenTofu/Terraform setup, state-backend setup, ordered module execution, and structured output artifacts | GitHub workflow policy or provider login |
| Worker | Pinned base runtime, cloud CLIs, configuration and secret-reference plumbing | IaC policy, lifecycle selection, or provider login |

## Credential boundary

The caller establishes cloud identity before it invokes `github-rabbit-action`.

- `infra-build` uses GitHub OIDC to create Google ADC credentials and, when configured, AWS session credentials.
- `github-rabbit-action` forwards the prepared credentials to R2A. The Google credential file is mounted read-only; AWS uses the standard session environment variables.
- R2A and Worker use those established credentials. Neither accepts a provider role, workload-identity provider, raw service-account key, or custom login flow as a substitute.

This boundary keeps identity policy with the GitHub job and keeps the reusable action and container portable.

## Data and result flow

1. The caller passes `.rabbit/` configuration and workflow inputs to `infra-build`.
2. `infra-build` validates the request, selects the GitHub Environment, then authenticates the runner.
3. `github-rabbit-action` resolves the lifecycle from the caller policy, merges the selected configuration, applies plan/apply/destroy safeguards, and starts R2A.
4. R2A writes plans, Terraform output JSON, and `r2a-output-manifest.json` to the mounted workspace.
5. `github-rabbit-action` turns those artifacts into summaries, PR comments, and notifications. `infra-build` then performs only its owned post-deploy hooks.

Consumers should read the output manifest and action outputs rather than parse container logs or assume artifact filenames.

## Migration completion checklist

Before making this path the only supported `infra-build` runtime:

1. Release the lifecycle and caller-credential contract in `github-rabbit-action`, then replace any temporary commit SHA with the released immutable tag.
2. Release the R2A image version that accepts the standard `GOOGLE_APPLICATION_CREDENTIALS` contract and pin that image version in production callers.
3. Merge the `infra-build` migration only after the two dependencies are released and its action reference is updated to the released tag.
4. Run a staging plan from a representative caller with GitHub-hosted OIDC, optional AWS credentials, Docker Hub authentication if configured, and the caller lifecycle policy.
5. Verify the GitHub Environment gate, read-only Google credential mount, AWS session forwarding, config merge, R2A manifest/artifacts, PR reporting, Slack notification, Firebase metadata update, and New Relic marker.
6. Run a non-production apply only after the staging plan is clean. Do not use a production apply as the first integration test.
7. Remove legacy runtime switches and stale documentation only after the release tag is in use and the end-to-end evidence is recorded.

## Release order

Release from the bottom of the dependency chain upward:

1. Worker, when a base-runtime change is required.
2. R2A, pinned to the Worker image version it needs.
3. `github-rabbit-action`, pinned to the R2A image version it supports.
4. `gh-workflows` `infra-build`, pinned to the released composite-action tag.
5. Caller repositories, in staged cohorts.

Keep Worker maintenance, R2A runtime changes, composite-action behavior, reusable workflow policy, and caller rollouts in separate pull requests. A caller test failure should not be fixed by changing a shared layer unless the shared contract is proven faulty.
