
Creates a Firestore database - including **Enterprise edition with the
MongoDB-compatible endpoint**, GCP's managed answer to "we need a MongoDB"
(first consumer: disco-chat / LibreChat, which requires MongoDB).

## Example

```yaml
---
revision: 1
services:
  - name: 'app mongo-compatible database'
    id: 'gcp-firestore-staging'
    module: 'gcp-firestore'
    configurations:
      database: my-app-staging
      location: nam5
      mongodb_compatible: true
      delete_protection: false
```

## Outputs

- `database_id` - fully-qualified database resource name.
- `database_uid` / `mongodb_connection_host` - host for the connection string:
  `mongodb://<user>:<pw>@<uid>.<location>.firestore.goog:443/<db>?loadBalanced=true&tls=true&retryWrites=false&authMechanism=SCRAM-SHA-256`

## Post-provision steps (no Terraform support yet)

SCRAM user credentials and their IAM grants are not yet supported by the
google provider - after apply, run once per database:

```bash
gcloud firestore user-creds create <cred-name> --database=<db> --project=<project>
PN=$(gcloud projects describe <project> --format="value(projectNumber)")
gcloud projects add-iam-policy-binding <project> \
  --member="principal://firestore.googleapis.com/projects/$PN/name/databases/<db>/userCreds/<cred-name>" \
  --role="roles/datastore.user" --condition=None
# apps that create their own indexes at boot (e.g. Mongoose ensureIndexes) also need:
gcloud projects add-iam-policy-binding <project> \
  --member="principal://firestore.googleapis.com/projects/$PN/name/databases/<db>/userCreds/<cred-name>" \
  --role="roles/datastore.indexAdmin" --condition=None
```

Store the returned password in Secret Manager.

## Operational notes (learned from live use)

- Index builds are **asynchronous admin operations (~4-5 min each)**; apps
  that create many indexes at first boot will crash-loop until builds finish
  (one-time per database).
- `partialFilterExpression` indexes are not supported; sparse unique indexes are.
- IAM grants to user-cred principals take several minutes to propagate.
