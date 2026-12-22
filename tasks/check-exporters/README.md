# Jumpstarter Check Exporters Task

This Tekton task is a preflight availability check for [Jumpstarter](https://github.com/jumpstarter-dev/jumpstarter) exporters. It lists the exporters matching a set of label selectors (via `jmp get exporters`) and reports how many were found. By default it **fails fast when nothing matches**, so a pipeline can gate on hardware availability instead of burning the full lease-acquisition timeout waiting for an exporter that will never appear.

## Parameters
- **client-name**: The client used to query the controller. (_default_: `default`)
- **exporter-labels**: A list of label selectors in the format key=value used to identify exporters. (Required)
- **fail-if-none**: Fail the task when no exporter matches the selectors (`"true"` or `"false"`). (_default_: `"true"`)
- **image**: The container image containing the jmp CLI. (_default_: `quay.io/jumpstarter-dev/jumpstarter:0.10.0-rc.4`)
- **home**: Writable home directory for the jmp CLI (config and cache). (_default_: `/tekton/home`)
- **client-config**: Jumpstarter client config contents, can be used instead of the workspace.

## Results
- **matching-count**: The number of exporters matching the provided selectors.

## Secrets

**Optional** Secret containing the `ClientConfig` file used by the task to query the controller.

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
```yaml
apiVersion: tekton.dev/v1
kind: TaskRun
metadata:
  name: jumpstarter-check-exporters-run
spec:
  taskRef:
    name: jumpstarter-check-exporters
  params:
    - name: client-name
      value: "my-client"
    - name: exporter-labels
      value:
        - "board=my-board"
    - name: fail-if-none
      value: "true"
  workspaces:
    - name: jumpstarter-client-secret
      secret:
        secretName: jumpstarter-client
```
