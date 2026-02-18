# Workshop Plan: Builtin Virtual Cluster Basics

## 1. Workshop Metadata

- **Name:** `lab-builtin-vcluster`
- **Title:** Test of builtin virtual cluster
- **Status:** Mostly complete — [tasks](../tasks.md#builtin-virtual-cluster-basics)
- **Description:** Test of using builtin support for creating a virtual cluster.
- **Duration:** ~20m
- **Difficulty:** Beginner
- **Type:** Elective
- **Prerequisites:** None

## 2. Workshop Configuration

- **Namespace budget:** medium
- **Security token:** disabled
- **Session applications:**
  - Terminal: enabled, split layout
  - Console: enabled
  - Editor: enabled
  - vCluster: enabled (builtin, default configuration)
  - Files: enabled
- **Packages:** None
- **Session objects:** None
- **Setup scripts:** None

## 3. Learning Objectives

- Access a virtual cluster provisioned by Educates with cluster-admin privileges
- Deploy an application using Helm and verify it runs in the virtual cluster
- Access the Kubernetes dashboard showing virtual cluster resources
- Understand the workshop definition settings that enable builtin vcluster support

## 4. Connection to Other Workshops

This is the simplest workshop in the collection and the recommended starting point. It introduces the concept of a builtin virtual cluster and demonstrates basic operations. Other workshops build on these concepts:
- `lab-builtin-vcluster-all-features` extends this with advanced configuration options
- `lab-add-resources-to-vcluster` adds resource injection patterns on top of the builtin vcluster

## 5. Exercise Files to Create

No exercises/ directory exists for this workshop. The workshop uses only terminal commands and the editor to view the workshop definition.

## 6. Workshop Instruction Pages

### Page 00: Workshop Overview (`00-workshop-overview.md`)
- Brief introduction: demonstrates Educates builtin virtual cluster functionality
- No clickable actions

### Page 01: Accessing the Cluster (`01-accessing-the-cluster.md`)
- Explains that Kubernetes clients target the virtual cluster (not the host)
- `terminal:execute` — `kubectl get nodes` to demonstrate cluster-admin access
- Explains that cluster-admin access enables operations use cases

### Page 02: Deploying a Service (`02-deploying-a-service.md`)
- `terminal:execute` — Helm install of nginx with ingress configuration using session data variables (`session_name`, `ingress_domain`)
- `terminal:execute` — `kubectl rollout status deployment/nginx` to wait for deployment
- `terminal:execute` — `curl` to verify the service is accessible via ingress

### Page 03: Kubernetes Dashboard (`03-kubernetes-dashboard.md`)
- `dashboard:open-dashboard` — Opens the Console tab showing virtual cluster resources
- Note about VS Code Kubernetes extension as an alternative

### Page 04: Workshop Definition (`04-workshop-definition.md`)
- `editor:open-file` — Opens `~/resources/workshop.yaml`
- `editor:select-matching-text` — Highlights the `vcluster:` section showing `enabled: true`
- `editor:select-matching-text` — Highlights the `console:` section

### Page 99: Workshop Summary (`99-workshop-summary.md`)
- `dashboard:create-dashboard` — Creates a tab to view the workshop definition YAML
- `dashboard:open-url` — Links to the GitHub repository
- `dashboard:open-url` — Links to Educates documentation

## 7. Terminal Working Directory Tracking

No `exercises/` directory exists, so the terminal starts in `~` (home directory). No `cd` commands are used — all commands run from the home directory.

- Terminal 1 and Terminal 2 both start in `~`
- No directory changes throughout the workshop

## 8. Design Notes

- This workshop uses the simplest possible vcluster configuration — just `enabled: true` — making it a clean baseline for understanding what Educates provides out of the box.
- The workshop definition review page (page 04) is a recurring pattern across all workshops in this collection, helping learners connect what they experienced with the YAML configuration that produced it.
- The `publish.files` section includes `/resources/**` rather than `/exercises/**` since this workshop has no exercises directory.
- The workshop uses older clickable action syntax in places (e.g., page 04 references `~/exercises/workshop.yaml` in prose but opens `~/resources/workshop.yaml` — a minor inconsistency in the prose).
