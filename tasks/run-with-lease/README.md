# Jumpstarter Run With Lease Task

This Tekton task acquires a lease, runs one or more commands against the leased exporter, and **releases the lease automatically when the commands finish** — all in a single task, using the [Jumpstarter](https://github.com/jumpstarter-dev/jumpstarter) `jmp shell` CLI.

It relies on `jmp shell`'s built-in lease acquisition, which releases the lease on exit **even if the commands fail**. This makes it the leak-proof, self-contained alternative to composing `jumpstarter-get-lease` + `jumpstarter-run-command` + `jumpstarter-release-lease`, and it needs no Tekton `finally` block for cleanup.

Use the three-task composition instead when you need the lease ID as a pipeline result, want to hold a lease across several independent tasks, or want to extend/share the lease mid-run.

## Parameters
- **client-name**: The client intending to acquire the lease. (_default_: `default`)
- **exporter-labels**: A list of label selectors in the format key=value used to identify exporters. (Required)
- **lease-duration**: Maximum time to hold the lease in HH:MM:SS format. (_default_: `01:00:00`)
- **timeout**: Max wait for lease acquisition; seconds (e.g. `3600`) or a duration (e.g. `30m`). (_default_: `3600`)
- **jmp-jScript**: The command(s) to execute inside the leased environment. (Required)
- **lease-context**: Optional observability metadata as comma-separated key=value pairs (e.g. `build_id=42,commit=abc123`), passed to `jmp shell --context` for CI correlation. (_default_: empty)
- **image**: The container image containing the jmp CLI. (_default_: `quay.io/jumpstarter-dev/jumpstarter:0.9.0`)
- **home**: Home directory for the container image user. (_default_: `/root`)
- **client-config**: Jumpstarter client config contents, can be used instead of the workspace.

## Secrets

**Optional** Secret containing the `ClientConfig` file used by the task to acquire the lease for the specified client.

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
- **source**: Optional workspace containing source code / input files. When bound, the commands run from this workspace; command-only jobs can omit it.

## Platforms
The Task can be run on `linux/amd64` and `linux/arm64` platforms.

## Usage
```yaml
apiVersion: tekton.dev/v1
kind: TaskRun
metadata:
  name: jumpstarter-run-with-lease-run
spec:
  taskRef:
    name: jumpstarter-run-with-lease
  params:
    - name: client-name
      value: "my-client"
    - name: exporter-labels
      value:
        - "board=my-board"
    - name: lease-duration
      value: "01:00:00"
    - name: jmp-jScript
      value: |
        j power on
        j power status
  workspaces:
    - name: jumpstarter-client-secret
      secret:
        secretName: jumpstarter-client
```
