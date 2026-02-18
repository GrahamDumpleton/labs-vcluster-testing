# Workshop Plan: Nested Virtual Clusters

## 1. Workshop Metadata

- **Name:** `lab-command-nested-vcluster`
- **Title:** Test of creating nested vCluster
- **Status:** Incomplete — [tasks](../tasks.md#nested-virtual-clusters)
- **Description:** Test of creating a virtual cluster inside Educates builtin vCluster using the vCluster CLI.
- **Duration:** ~25m
- **Difficulty:** Advanced
- **Type:** Elective
- **Prerequisites:** lab-builtin-vcluster and lab-command-vcluster (soft)

## 2. Workshop Configuration

- **Namespace budget:** large
- **Security policy:** baseline
- **Security token:** disabled
- **Session applications:**
  - Terminal: enabled, split layout
  - Console: disabled
  - Editor: enabled
  - vCluster: enabled (builtin — serves as the host for the nested vcluster)
  - Files: enabled
- **Packages:**
  - vcluster CLI v0.30.3 from `ghcr.io/educates/educates-extension-packages/vcluster:v0.30.3`
- **Session objects:** None
- **Setup scripts:** None

## 3. Learning Objectives

- Create a virtual cluster inside an existing Educates builtin virtual cluster using the CLI
- Understand the multi-level cluster hierarchy (host → builtin vcluster → nested vcluster)
- Manage kubeconfig contexts across multiple cluster levels
- Deploy workloads in a nested virtual cluster

## 4. Connection to Other Workshops

This workshop combines concepts from `lab-builtin-vcluster` (builtin vcluster as the host environment) and `lab-command-vcluster` (CLI-based vcluster creation). The key difference from `lab-command-vcluster` is that the vcluster is created inside a builtin vcluster rather than a regular namespace, so no custom RBAC is needed (the learner already has cluster-admin on the builtin vcluster).

## 5. Exercise Files to Create

No exercises/ directory exists for this workshop.

## 6. Workshop Instruction Pages

### Page 00: Workshop Overview (`00-workshop-overview.md`)
- Explains the workshop creates a vcluster inside an Educates builtin vcluster using the CLI extension package

### Page 01: Workshop Instructions (`01-workshop-instructions.md`)
- `execute-1` — `vcluster version` to verify CLI installation
- `execute-1` — `kubectl get nodes` to verify builtin vcluster access
- `execute-1` — `kubectl get ns` to see builtin vcluster namespaces
- Explains the scenario: developer with limited access needing full cluster capabilities
- `execute-1` — `vcluster create development --connect=false`
- Explains `--connect=false` for deferred connection
- `execute-1` — `vcluster list` to see the created nested cluster
- `execute-1` — `vcluster connect development` to switch context
- `execute-2` — `kubectl get namespaces` to verify nested vcluster access
- `execute-2` — `kubectl create deployment hello` with helloworld image
- `execute-2` — `kubectl rollout status deployment/hello`
- HTML comment with TODO: external ingress exposure not yet working (commented out section with `kubectl describe`, `kubectl expose`, `kubectl create ingress`, and `curl`)

### Page 98: Workshop Definition (`98-workshop-definition.md`)
- `editor:open-file` — Opens `~/resources/workshop.yaml`

### Page 99: Workshop Summary (`99-workshop-summary.md`)
- `dashboard:create-dashboard` — View workshop definition
- `dashboard:open-url` — GitHub repository link
- `dashboard:open-url` — Educates documentation link

## 7. Terminal Working Directory Tracking

No `exercises/` directory exists, so terminals start in `~`.

- Terminal 1: starts in `~`, no `cd` commands
- Terminal 2: starts in `~`, no `cd` commands

Note: `vcluster connect` in terminal 1 modifies the kubeconfig, so subsequent kubectl commands run in terminal 2.

## 8. Design Notes

- This workshop is simpler than `lab-command-vcluster` because running inside a builtin vcluster means the learner already has cluster-admin access — no custom ClusterRoleBindings or ServiceAccount setup is needed.
- External ingress exposure from the nested vcluster is not yet working — the `kubectl expose`, `kubectl create ingress`, and `curl` steps are commented out with a TODO. This is a known limitation of the nested vcluster topology.
- The workshop uses older clickable action syntax (`execute-1`, `execute-2`) rather than `terminal:execute`.
- The vcluster CLI is provided by both the extension package (v0.30.3) and the builtin vcluster has no additional Helm values — it uses Educates defaults.
- Unlike `lab-command-vcluster`, no `--create-namespace=false` flag is needed because the CLI creates its own namespace inside the builtin vcluster where the learner has full permissions.
