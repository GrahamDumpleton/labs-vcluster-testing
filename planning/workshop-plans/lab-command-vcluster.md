# Workshop Plan: Virtual Cluster CLI

## 1. Workshop Metadata

- **Name:** `lab-command-vcluster`
- **Title:** Test of using the vCluster CLI
- **Status:** Needs moderate fixup — [tasks](../tasks.md#virtual-cluster-cli)
- **Description:** Test of creating a virtual cluster using the vcluster CLI.
- **Duration:** ~25m
- **Difficulty:** Intermediate
- **Type:** Elective
- **Prerequisites:** None (basic Kubernetes knowledge assumed)

## 2. Workshop Configuration

- **Namespace budget:** large
- **Security policy:** baseline
- **Session applications:**
  - Terminal: enabled, split layout
  - Console: disabled
  - Editor: enabled
  - vCluster: disabled (learner creates manually via CLI)
  - Files: enabled
- **Packages:**
  - vcluster CLI v0.30.3 from `ghcr.io/educates/educates-extension-packages/vcluster:v0.30.3`
- **Session objects:**
  - ClusterRoleBinding: binds `edit` ClusterRole to session ServiceAccount for vcluster CLI permissions
  - ServiceAccount: session-specific ServiceAccount with Helm-managed labels/annotations
- **Setup scripts:**
  - `workshop/setup.d/download-vcluster-cli.sh` — Downloads vcluster CLI v0.30.1 to `~/bin` (note: superseded by extension package v0.30.3)
  - `workshop/setup.d/replace-values.sh` — Runs `envsubst` on `~/exercises/values.yaml` to substitute `${SESSION_NAME}`

## 3. Learning Objectives

- Use the vcluster CLI to create a virtual cluster in a session namespace
- Configure vcluster with custom values: RBAC disabled, ServiceAccount mapping, ingress sync
- Use `vcluster list` and `vcluster connect` to manage and access virtual clusters
- Deploy workloads and expose them via ingress in a CLI-created virtual cluster
- Understand the RBAC and session configuration needed to support CLI-based vcluster creation

## 4. Connection to Other Workshops

This workshop takes a fundamentally different approach from `lab-builtin-vcluster` — instead of Educates provisioning the vcluster automatically, the learner creates and manages it manually. This gives more control but requires additional RBAC setup. The CLI skills learned here are a prerequisite for `lab-command-nested-vcluster`.

## 5. Exercise Files to Create

- **`exercises/values.yaml`** — vcluster Helm values for the CLI-created cluster. Configures: ingress disabled, ServiceAccount (using `${SESSION_NAME}` substituted at setup), event sync disabled, ingress sync to host enabled, RBAC roles disabled, resource quotas and limit ranges disabled.
- **`exercises/vcluster-values.yaml`** — Additional vcluster Helm values. Configures: etcd backing store, k8s distribution, OrderedReady pod management, ingress class sync from host, ingress sync to host.

## 6. Workshop Instruction Pages

### Page 00: Workshop Overview (`00-workshop-overview.md`)
- Explains the workshop creates a vcluster via the CLI using an Educates extension package
- Notes the need for additional ClusterRoleBindings and a specific ServiceAccount

### Page 01: Workshop Instructions (`01-workshop-instructions.md`)
- `execute-1` — `vcluster version` to verify CLI installation
- Shows the vcluster values configuration (displayed as a code block, not clickable)
- Explains the developer scenario: limited namespace access, need full cluster
- `execute-1` — `vcluster create` with `--create-namespace=false --connect=false -f values.yaml`
- Explains the `--create-namespace=false` flag (namespace already exists) and `--connect=false` (deferred connection)
- `execute-1` — `vcluster list` to see the created cluster
- Explains the difference between host cluster and vcluster kubectl contexts
- `execute-1` — `vcluster connect` to switch kubectl context to the vcluster
- `execute-2` — `kubectl get namespaces` to verify vcluster access (uses terminal 2)
- `execute-2` — `kubectl create deployment hello` with helloworld image
- `execute-2` — `kubectl rollout status deployment/hello`
- `execute-2` — `kubectl describe deploy hello`
- `execute-2` — `kubectl expose deploy/hello --port=8080`
- `execute-2` — `kubectl create ingress hello` with session-specific hostname
- `execute-2` — `curl` to verify the service is accessible

### Page 98: Workshop Definition (`98-workshop-definition.md`)
- `editor:open-file` — Opens `~/resources/workshop.yaml`

### Page 99: Workshop Summary (`99-workshop-summary.md`)
- `dashboard:create-dashboard` — View workshop definition
- `dashboard:open-url` — GitHub repository link
- `dashboard:open-url` — Educates documentation link

## 7. Terminal Working Directory Tracking

The `exercises/` directory exists, so terminals start in `~/exercises`.

- Terminal 1: starts in `~/exercises`, no `cd` commands — all commands run from `~/exercises`
- Terminal 2: starts in `~/exercises`, no `cd` commands — all commands run from `~/exercises`

Note: `vcluster connect` in terminal 1 modifies the kubeconfig, which is why subsequent kubectl commands run in terminal 2 (to use the vcluster context).

## 8. Design Notes

- The workshop uses older clickable action syntax (`execute-1`, `execute-2`) rather than the current `terminal:execute` with `session` parameter. This is a legacy pattern.
- There are two vcluster values files: `values.yaml` (used directly by the `vcluster create` command) and `vcluster-values.yaml` (additional configuration). The `replace-values.sh` setup script substitutes `${SESSION_NAME}` in `values.yaml` before the workshop starts.
- The `download-vcluster-cli.sh` setup script downloads v0.30.1, but the extension package provides v0.30.3. The setup script appears to be a leftover from before the extension package was added and may be redundant.
- The RBAC setup is notable: a ClusterRoleBinding with `edit` role is needed because the vcluster CLI creates resources that require cluster-level permissions. The ServiceAccount is pre-created with Helm labels to avoid conflicts with vcluster's own Helm-based installation.
- Console is explicitly disabled (`enabled: false`) in this workshop since the learner creates their own cluster and the console would initially show the host namespace, not the vcluster.
