
Creates Firebase Realtime Database instances in a GCP project. Supports
multiple instances per project (one DEFAULT, many USER).

## Example

```yaml
---
revision: 1
services:
  - name: 'content hub realtime databases'
    id: 'gcp-firebase-rtdb'
    module: 'gcp-firebase-rtdb'
    configurations:
      default_region: us-central1
      instances:
        ica-content-hub-production:
          region: us-central1
          type: USER_DATABASE
          desired_state: ACTIVE
        ica-content-hub-staging:
          region: us-central1
          type: USER_DATABASE
          desired_state: ACTIVE
```

## Configuration

| Key | Default | Description |
|-----|---------|-------------|
| `default_region` | `us-central1` | Fallback region for instances without explicit `region` |
| `instances` | `{}` | Map of instance ID to config |
| `instances.<id>.region` | `default_region` | Region for this instance |
| `instances.<id>.type` | `USER_DATABASE` | `USER_DATABASE` or `DEFAULT_DATABASE` |
| `instances.<id>.desired_state` | `ACTIVE` | `ACTIVE` or `DISABLED` |

## Outputs

- `instance_urls` - map of instance ID to database URL (e.g. `https://<id>.firebaseio.com`)
- `instance_names` - map of instance ID to fully qualified resource name

## Prerequisites

The Firebase API (`firebasedatabase.googleapis.com`) must be enabled on the
project. The deploying service account needs `roles/firebase.admin` or
`roles/firebasedatabase.admin`.

This resource requires the `google-beta` Terraform provider (the RTDB
resource has not graduated to the GA `google` provider).

## Notes

- Instance IDs are globally unique across all Firebase projects.
- USER_DATABASE instances can be created and deleted; DEFAULT_DATABASE can
  only be created once per project and region.
- Deleting an instance does not free the ID for reuse.
