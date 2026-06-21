
Creates a Kubernetes Opaque secret for application-level sensitive data.

Use this module when a Rabbit service needs to inject secrets into pods that are not managed by GCP Secret Manager directly.

## Supported Features

- Opaque secret creation in a specified namespace.
- Secret data provided via Terraform variable (populated by R2A at runtime).

## Prerequisites

- A kubeconfig secret created by the `k8s-access` module.
- The target namespace must exist.

## Important Notes

- The secret is always named `app-secret` in the target namespace.
- `secret_data` is populated by R2A at runtime from the Terraform variable, not from the YAML config file.
- The `configurations` block specifies the namespace and service metadata but the actual secret values come from the `secret_data` variable.

## Minimal Example

```yaml
services:
  - name: "k8s Secret"
    module: "k8s-secret"
    id: "app-secret"
    deployment_order: 70
    configurations:
      namespace: "www-example-com"
      service_name: "www-example-com-production"
```

## Outputs

This module does not produce outputs.

## Full Configuration Schema

The fields below are public module inputs under `configurations`.

```yaml
configurations:
  service_name: "www-example-com-production"
  namespace: "www-example-com"
  service_type: "ClusterIP"
  service_port: 30001
  service_labels:
    app: "www-example-com-production"
    component: "www-example-com-production"
  service_selector:
    app: "www-example-com-production"
    component: "www-example-com-production"
  port_name: "http"
  port: 80
  target_port: 8080
```

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `namespace` | string | Yes | Kubernetes namespace for the secret. |
| `service_name` | string | Yes | Service name identifier. |
| `service_type` | string | No | Service type. Defaults to `ClusterIP`. |
| `service_port` | number | No | Service port. Defaults to `30001`. |
| `service_labels` | map[string] | No | Labels for the service. |
| `service_selector` | map[string] | No | Selector labels. |
| `port_name` | string | No | Port name. Defaults to `http`. |
| `port` | number | No | Port number. Defaults to `80`. |
| `target_port` | number | No | Target port. Defaults to `8080`. |
