# Workshop Plan: Builtin Virtual Cluster — All Features

## 1. Workshop Metadata

- **Name:** `lab-builtin-vcluster-all-features`
- **Title:** Test of builtin virtual cluster with all features
- **Status:** Mostly complete — [tasks](../tasks.md#builtin-virtual-cluster--all-features)
- **Description:** Test of using builtin support for creating a virtual cluster with all features.
- **Duration:** ~30m
- **Difficulty:** Intermediate
- **Type:** Elective
- **Prerequisites:** lab-builtin-vcluster (soft)

## 2. Workshop Configuration

- **Namespace budget:** x-large
- **Security token:** disabled
- **Session applications:**
  - Terminal: enabled, split layout
  - Console: enabled
  - Editor: enabled
  - vCluster: enabled with advanced configuration:
    - Ingress: enabled with subdomain `default` (provides per-session dedicated domain)
    - Syncer resources: 2Gi memory
    - Objects: ConfigMap `session-details` injected into `default` namespace
    - Services fromVirtual: `default/nginx` → `my-internal-nginx-svc`
    - Services fromHost: `kyverno/kyverno-svc-metrics` → `default/kyverno-svc-metrics`
  - Files: enabled
- **Additional files:**
  - `vcluster-values.yaml` — Custom vcluster Helm values: proxy extra SANs, ingress class sync, ingress sync to host
- **Packages:** None
- **Session objects:** None (beyond vcluster.objects)
- **Setup scripts:** None

## 3. Learning Objectives

- Configure a dedicated ingress controller (projectcontour) with custom per-session domains in a virtual cluster
- Adjust memory settings for the vcluster syncer StatefulSet
- Pre-populate a virtual cluster with ConfigMaps using the `vcluster.objects` configuration
- Map services between the virtual cluster and the host cluster using `fromVirtual` and `fromHost`
- Access the Kubernetes dashboard within an advanced vcluster configuration

## 4. Connection to Other Workshops

This workshop extends `lab-builtin-vcluster` by demonstrating every available builtin vcluster configuration option. Learners should have basic familiarity with what a builtin vcluster is. The service mapping and object injection patterns shown here are also relevant to `lab-add-resources-to-vcluster`, which takes resource injection further with kapp-controller.

## 5. Exercise Files to Create

No exercises/ directory exists for this workshop.

**Additional files at workshop root:**
- `vcluster-values.yaml` — Custom vcluster Helm values for proxy SANs and sync configuration

## 6. Workshop Instruction Pages

### Page 00: Workshop Overview (`00-workshop-overview.md`)
- Lists the advanced features covered: Kubernetes version, dedicated ingress, custom memory, session objects, service export/import
- Shows the per-session dedicated hostname using data variables

### Page 01: Accessing the Cluster (`01-accessing-the-cluster.md`)
- `terminal:execute` — `kubectl get nodes` to verify cluster-admin access
- Explains that the dedicated ingress controller (projectcontour) is deployed
- `terminal:execute` — `kubectl get pods -A` to see ingress controller pods

### Page 02: Deploying a Service (`02-deploying-a-service.md`)
- `terminal:execute` — Helm install of nginx with ingress using the dedicated subdomain (`nginx.{session_name}.{ingress_domain}`)
- Explains the dedicated hostname pattern for ingresses
- `terminal:execute` — `kubectl rollout status deployment/nginx`
- `terminal:execute` — `curl` to verify access via the dedicated domain

### Page 03: Custom Memory for vCluster (`03-custom-memory-for-vcluster.md`)
- Explains the syncer StatefulSet and default 1Gi memory allocation
- Shows the YAML snippet for customizing syncer memory
- `editor:open-file` — Opens `~/resources/workshop.yaml`
- `editor:select-matching-text` — Highlights the `syncer:` section showing the 2Gi setting

### Page 04: Additional Session Objects (`04-additional-session-objects.md`)
- Explains `session.applications.vcluster.objects` for pre-populating resources
- `editor:select-matching-text` — Highlights the `objects:` section in the workshop definition
- `execute` — `kubectl get configmap session-details -n default -o yaml` to verify the injected ConfigMap

### Page 05: Copy Services (`05-copy-services.md`)
- Explains service mapping from virtual to host cluster (`fromVirtual`)
- Shows the YAML pattern for `fromVirtual` mapping
- `editor:select-matching-text` — Highlights `fromVirtual:` in workshop definition
- Explains the `vcluster_namespace` data variable for the host-side namespace
- Explains service mapping from host to virtual cluster (`fromHost`)
- Shows the YAML pattern for `fromHost` mapping
- `editor:select-matching-text` — Highlights `fromHost:` in workshop definition
- Explains namespace conventions for host services

### Page 10: Kubernetes Dashboard (`10-kubernetes-dashboard.md`)
- `dashboard:open-dashboard` — Opens the Console tab
- Note about VS Code Kubernetes extension

### Page 98: Workshop Definition (`98-workshop-definition.md`)
- `editor:open-file` — Opens `~/resources/workshop.yaml`
- `editor:select-matching-text` — Highlights `vcluster:` section
- `editor:select-matching-text` — Highlights `console:` section

### Page 99: Workshop Summary (`99-workshop-summary.md`)
- `dashboard:create-dashboard` — View workshop definition
- `dashboard:open-url` — GitHub repository link
- `dashboard:open-url` — Educates documentation link

## 7. Terminal Working Directory Tracking

No `exercises/` directory exists, so terminals start in `~`. No `cd` commands are used.

- Terminal 1 and Terminal 2 both start in `~`
- No directory changes throughout the workshop

## 8. Design Notes

- This workshop serves as a comprehensive reference for all builtin vcluster configuration options. It demonstrates features individually so learners can adopt only what they need.
- The `vcluster-values.yaml` at the workshop root provides additional Helm values to the vcluster (proxy SANs for DNS, ingress class and ingress sync). This is separate from the `session.applications.vcluster` configuration in workshop.yaml.
- Page numbering jumps from 05 to 10 for the Kubernetes Dashboard, leaving room for additional feature pages.
- The `fromHost` service mapping example uses `kyverno/kyverno-svc-metrics` which assumes Kyverno is installed on the host cluster — this is a prerequisite that may not be satisfied in all environments.
- Page 04 uses older `execute` syntax (without the `terminal:` prefix) for the kubectl command.
