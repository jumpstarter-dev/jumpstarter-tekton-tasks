# Jumpstarter Share Lease Task

This Tekton task manages sharing of an existing lease in the [Jumpstarter](https://github.com/jumpstarter-dev/jumpstarter) system using the `jmp share` CLI. It lets the lease owner grant other clients access to the same leased exporter (`add`), revoke that access (`remove`), or list who the lease is currently shared with (`list`).

This is useful for fan-out workflows where several pipeline tasks — each running as a different Jumpstarter client — need to operate on the same leased hardware without acquiring their own leases.

## Parameters
- **jmp-lease-id**: The lease to manage sharing for. (Required)
- **action**: The sharing action to perform: `add`, `remove`, or `list`. (_default_: `add`)
- **clients**: Client names to share with (for `add`) or revoke (for `remove`). Ignored when `action` is `list`. (_default_: `[]`)
- **client-name**: The owner client intending to manage the lease sharing. (_default_: `default`)
- **image**: The container image containing the jmp CLI. (_default_: `quay.io/jumpstarter-dev/jumpstarter:0.10.0-rc.4`)
- **home**: Writable home directory for the jmp CLI (config and cache). (_default_: `/tekton/home`)
- **client-config**: Jumpstarter client config contents, can be used instead of the workspace.

> **Note:** `remove` is a soft guarantee — it stops the controller from granting the client *new* connections, and a shared client's live `jmp shell` session exits on its own within a short poll interval. To hard-stop everyone immediately, release the lease with the `jumpstarter-release-lease` task.

## Secrets

**Optional** Secret containing the `ClientConfig` file used by the task to authenticate as the lease owner.

```yaml
apiVersion: jumpstarter.dev/v1alpha1
kind: ClientConfig
metadata:
  namespace: jumpstarter
  name: default
endpoint: grpc.jumpstarter.apps.cluster.com:443
tls:
  ca: ''
  insecure: true
token: token
grpcOptions: {}
drivers:
  allow: []
  unsafe: true
```
The ClientConfig can be created using the jmp CLI. For additional information, please see [Create a Client](https://docs.jumpstarter.dev/getting-started/setup-exporter-client.html#create-a-client).
```yaml
kind: Secret
apiVersion: v1
metadata:
  name: jumpstarter-client
data:
  default.yaml: ClientConfig-file-content
type: Opaque
```

## Workspaces
- **jumpstarter-client-secret**: Mounts the Jumpstarter opaque secret containing the client config data. The secret should include a key named `default.yaml` with the client config content as its value (optional).

## Platforms
The Task can be run on `linux/amd64` and `linux/arm64` platforms.

## Usage

### Share a lease with other clients
```yaml
apiVersion: tekton.dev/v1
kind: TaskRun
metadata:
  name: jumpstarter-share-lease-run
spec:
  taskRef:
    name: jumpstarter-share-lease
  params:
    - name: client-name
      value: "my-client"
    - name: jmp-lease-id
      value: "lease-abc123"
    - name: action
      value: "add"
    - name: clients
      value:
        - "client-alice"
        - "client-bob"
  workspaces:
    - name: jumpstarter-client-secret
      secret:
        secretName: jumpstarter-client
```

### List who a lease is shared with
```yaml
apiVersion: tekton.dev/v1
kind: TaskRun
metadata:
  name: jumpstarter-share-lease-list-run
spec:
  taskRef:
    name: jumpstarter-share-lease
  params:
    - name: jmp-lease-id
      value: "lease-abc123"
    - name: action
      value: "list"
  workspaces:
    - name: jumpstarter-client-secret
      secret:
        secretName: jumpstarter-client
```
