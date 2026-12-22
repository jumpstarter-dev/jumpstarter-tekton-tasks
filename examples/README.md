# Example Pipelines

## Pipeline using Jumpstarter Setup SA Client
`jumpstarter-sa-client-pipeline.yaml` dynamically sets up the client config using the Kubernetes service account, then acquires a lease, runs a command, and releases the lease. The release runs in a Tekton `finally` block, so the lease is always released even if the command fails.

## Pipeline using a Preconfigured Client Secret
`jumpstarter-preconfigured-client-pipeline.yaml` assumes a Jumpstarter Secret containing the client config already exists and is mounted via a workspace, then acquires a lease, runs a command, and releases the lease (again via `finally`).

## Pipeline using Run With Lease (recommended for simple CI jobs)
`jumpstarter-run-with-lease-pipeline.yaml` shows the leak-proof, self-contained flow: it gates on exporter availability with `jumpstarter-check-exporters`, then uses `jumpstarter-run-with-lease` to acquire a lease, run commands, and release the lease automatically on exit — no separate release task or `finally` block required.
