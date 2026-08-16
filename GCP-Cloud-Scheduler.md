
Manages [Cloud Scheduler](https://cloud.google.com/scheduler/docs) HTTP cron jobs via Terraform.

## Features

- Multiple jobs per service block.
- HTTP targets with custom headers, OIDC, or OAuth authentication.
- Configurable retry policies.
- Optional request body for POST/PUT/PATCH methods.
- Per-job region and timezone overrides.

## Prerequisites

- `cloudscheduler.googleapis.com` API enabled on the project.
- For OIDC/OAuth auth: the Cloud Scheduler service agent needs `roles/iam.serviceAccountTokenCreator` on the target service account. The target endpoint must grant the service account appropriate invoke permissions (e.g., `roles/run.invoker` for Cloud Run).

## YAML Reference

```yaml
---
revision: 1
services:
  - name: "My Scheduled Jobs"
    id: "gcp-cloud-scheduler-my-app"
    module: "gcp-cloud-scheduler"
    configurations:
      default_region: "us-central1"
      default_time_zone: "America/New_York"
      jobs:
        # Simple HTTP GET with custom header auth
        my-sync-production:
          schedule: "*/10 * * * *"
          description: "Sync data every 10 minutes"
          attempt_deadline: "300s"
          http_target:
            uri: "https://my-function-abc123-uc.a.run.app"
            http_method: "GET"
            headers:
              x-access-token: "my-token-value"

        # OIDC-authenticated request (no plaintext secrets)
        my-sync-staging:
          schedule: "*/10 * * * *"
          description: "Sync staging data"
          http_target:
            uri: "https://my-staging-function-abc123-uc.a.run.app"
            http_method: "GET"
            oidc_token:
              service_account_email: "my-sa@my-project.iam.gserviceaccount.com"

        # POST with body and retry config
        my-webhook:
          schedule: "0 9 * * 1"
          description: "Weekly Monday 9am webhook"
          time_zone: "America/Chicago"
          attempt_deadline: "60s"
          http_target:
            uri: "https://hooks.example.com/trigger"
            http_method: "POST"
            body: '{"event":"weekly_sync"}'
            headers:
              Content-Type: "application/json"
          retry_config:
            retry_count: 3
            min_backoff_duration: "5s"
            max_backoff_duration: "60s"
            max_doublings: 3

        # Paused job (created but not running)
        my-disabled-job:
          schedule: "0 0 * * *"
          paused: true
          http_target:
            uri: "https://example.com/nightly"
```

## Job Configuration Fields

| Field | Required | Default | Description |
|-------|----------|---------|-------------|
| `schedule` | Yes | - | Cron expression (e.g. `*/10 * * * *`) |
| `description` | No | `""` | Human-readable description (max 500 chars) |
| `region` | No | `default_region` | GCP region for the job |
| `time_zone` | No | `default_time_zone` | tz database name for schedule interpretation |
| `attempt_deadline` | No | `"300s"` | Request timeout (15s-30min for HTTP targets) |
| `paused` | No | `false` | Create job in paused state |
| `http_target.uri` | Yes | - | Full URI the request is sent to |
| `http_target.http_method` | No | `"GET"` | HTTP method |
| `http_target.headers` | No | `{}` | Request headers map |
| `http_target.body` | No | - | Request body (POST/PUT/PATCH only) |
| `http_target.oidc_token` | No | - | OIDC auth for Cloud Run / third-party endpoints |
| `http_target.oauth_token` | No | - | OAuth auth for GCP endpoints |
| `retry_config.retry_count` | No | - | Max retry attempts (max 5) |
| `retry_config.min_backoff_duration` | No | - | Min wait before retry |
| `retry_config.max_backoff_duration` | No | - | Max wait before retry |
| `retry_config.max_retry_duration` | No | - | Total retry time limit |
| `retry_config.max_doublings` | No | - | Doublings of retry interval |

## Notes

- The `body` field is automatically base64-encoded by the module.
- Only one of `oidc_token` or `oauth_token` can be specified per job.
- Prefer `oidc_token` over plaintext header tokens when the target supports IAM authentication.
- `retry_config` block is optional; omit it entirely to use Cloud Scheduler defaults.
