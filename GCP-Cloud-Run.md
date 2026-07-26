

Creates a Cloud Run v2 service with scaling, secrets, and invoker IAM.

Use this module when a Rabbit service needs a serverless container - HTTP APIs, Pub/Sub push targets, or background workers that scale to zero.

## Supported Features

- Container image, port, CPU/memory, concurrency, and timeout configuration.
- Min/max instance scaling, including scale-to-zero.
- Environment variables, with Secret Manager-backed values via `secret_env`.
- `roles/run.invoker` grants via the `invokers` list.
- Ingress restriction and dedicated runtime service account.

## Prerequisites

- GCP credentials with permission to manage Cloud Run and service IAM (`roles/run.admin`, `roles/iam.serviceAccountUser`).
- The `run.googleapis.com` API enabled on the project (enabled automatically via `google_api_name`).
- The container image pushed to a registry the project can pull from (Artifact Registry in the same project is the default path).
- For `secret_env`: the runtime service account needs `roles/secretmanager.secretAccessor` on the referenced secrets.

## Important Notes

- The image reference is managed by Terraform. Pin a tag or digest in YAML and bump it to deploy; pushing a floating tag (e.g. `:latest`) does not redeploy the service until the YAML changes or a new revision is otherwise created. This mirrors the versioned-pin pattern used by the CloudFront/Lambda modules.
- Services are IAM-gated by default: with no `invokers`, nothing can call the service. Add `"allUsers"` to `invokers` for public access.
- `secret_env` always references the `latest` secret version; rotate by adding a new version.
- Renaming `service_name` recreates the service and changes its URL.

## Minimal Example

```yaml
services:
  - name: "My API"
    module: "gcp-cloud-run"
    id: "my-api"
    configurations:
      service_name: "my-api"
      image: "us-central1-docker.pkg.dev/my-project/my-repo/my-api:v1.2.3"
      invokers:
        - "serviceAccount:sa-caller@my-project.iam.gserviceaccount.com"
```

## Outputs

| Output | Description |
| --- | --- |
| `service_name` | Cloud Run service name. |
| `service_uri` | Cloud Run service URI. |
| `latest_revision` | Name of the latest ready revision. |

## Full Configuration Schema

```yaml
configurations:
  service_name: ""                # Required. Service name, unique per region.
  region: "us-central1"           # Optional. Deployment region.
  image: ""                       # Required. Full image reference (pin a tag or digest).

  # Scaling
  min_instances: 0                # Optional. 0 enables scale-to-zero.
  max_instances: 3                # Optional.

  # Container
  port: 8080                      # Optional. Container port receiving traffic.
  cpu: "1"                        # Optional. e.g. "1", "1000m", "2".
  memory: "512Mi"                 # Optional. e.g. "512Mi", "1Gi".
  cpu_idle: true                  # Optional. true = CPU only during requests.
  startup_cpu_boost: false        # Optional. Extra CPU during cold start.
  concurrency: null               # Optional. Max concurrent requests per instance.
  timeout: null                   # Optional. Request timeout, e.g. "300s".
  execution_environment: "EXECUTION_ENVIRONMENT_GEN2"  # Optional.

  # Identity and access
  service_account: ""             # Optional. Runtime SA email; defaults to the compute default SA.
  ingress: "INGRESS_TRAFFIC_ALL"  # Optional. Also: INGRESS_TRAFFIC_INTERNAL_ONLY,
                                  #   INGRESS_TRAFFIC_INTERNAL_LOAD_BALANCER
  invokers: []                    # Optional. Members granted roles/run.invoker.
                                  #   - "serviceAccount:sa@project.iam.gserviceaccount.com"
                                  #   - "allUsers" (public access)

  # Environment
  env: {}                         # Optional. Plain env vars: NAME: "value"
  secret_env: {}                  # Optional. Secret Manager-backed env vars:
                                  #   NAME: "secret-name"   (latest version injected)

  labels: {}                      # Optional. Labels applied to the service.
```
