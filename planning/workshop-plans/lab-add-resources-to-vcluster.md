# Workshop Plan: Adding Resources to a Virtual Cluster

## 1. Workshop Metadata

- **Name:** `lab-add-resources-to-vcluster`
- **Title:** Test of adding resources to a virtual cluster
- **Status:** Significantly incomplete — [tasks](../tasks.md#adding-resources-to-a-virtual-cluster)
- **Description:** Test of how to add resources to a virtual cluster.
- **Duration:** ~20m
- **Difficulty:** Intermediate-Advanced
- **Type:** Elective
- **Prerequisites:** lab-builtin-vcluster (soft)

## 2. Workshop Configuration

- **Namespace budget:** medium
- **Security token:** disabled
- **Session applications:**
  - Terminal: enabled, split layout
  - Console: enabled
  - Editor: enabled
  - vCluster: enabled with objects:
    - Secret `git-credentials-1` injected into `default` namespace with git credential data variables (`git_protocol`, `git_host`, `git_username`, `git_password`)
  - Git: enabled
  - Files: enabled
- **Packages:** None
- **Session objects (host-side):**
  1. kapp-controller App: installs kapp-controller v0.59.1 into the vcluster using the `$(vcluster_secret)` kubeconfig reference. Fetches release YAML from GitHub, deploys via kapp.
  2. Secret `credentials-data-values`: stores git credentials as ytt data values in the `$(session_namespace)-vc` namespace.
  3. kapp-controller App `git-credentials-2`: fetches templates from the workshop OCI image (`$(image_repository)/labs-vcluster-testing/lab-setup-vcluster-files:$(workshop_version)`), applies ytt templating with the credentials secret, deploys into the vcluster.
  4. kapp-controller App `git-credentials-3`: fetches template via HTTP from the session URL (`$(session_url)/files/objects/git-credentials-3.yaml?token=$(services_password)`), applies ytt templating, deploys into the vcluster.
- **Setup scripts:**
  - `workshop/setup.d/generate-resource-objects.sh` — Uses ytt to render `templates/git-credentials-3.yaml` with git credential environment variables, outputs to `~/objects/git-credentials-3.yaml` (served via the session file server)

## 3. Learning Objectives

- Inject Kubernetes resources directly into a virtual cluster using `session.applications.vcluster.objects`
- Use the `$(vcluster_secret)` data variable to access vcluster credentials from the host namespace
- Install kapp-controller into a virtual cluster from a host-side App resource
- Deploy resources into a virtual cluster using kapp-controller with OCI image sources and ytt templating
- Deploy resources into a virtual cluster using kapp-controller with HTTP sources

## 4. Connection to Other Workshops

This workshop extends `lab-builtin-vcluster` by demonstrating how to pre-populate a virtual cluster with resources beyond simple objects. While `lab-builtin-vcluster-all-features` shows basic object injection via `vcluster.objects`, this workshop goes further by installing an operator (kapp-controller) and using it for declarative resource management with multiple source types.

## 5. Exercise Files to Create

No exercises/ directory exists.

**Template files:**
- `templates/git-credentials-2.yaml` — ytt template: creates a Secret `git-credentials-2` in `default` namespace, base64-encodes git credential data values
- `templates/git-credentials-3.yaml` — ytt template: identical structure to git-credentials-2.yaml but creates Secret `git-credentials-3`

## 6. Workshop Instruction Pages

### Page 00: Workshop Overview (`00-workshop-overview.md`)
- Explains the workshop demonstrates installing kapp-controller and creating resources at vcluster creation time

### Page 01: Accessing the Cluster (`01-info.md`)
- Explains that Kubernetes clients target the virtual cluster
- Introduces the `$(vcluster_secret)` data variable for host-side access to vcluster credentials
- `editor:select-matching-text` — Highlights `$(vcluster_secret)` in `~/resources/workshop.yaml`
- Explains kapp-controller can use this secret to install Apps into the vcluster from the host

### Page 99: Workshop Summary (`99-workshop-summary.md`)
- `dashboard:create-dashboard` — View workshop definition
- `dashboard:open-url` — GitHub repository link
- `dashboard:open-url` — Educates documentation link

## 7. Terminal Working Directory Tracking

No `exercises/` directory exists, so terminals start in `~`.

- Terminal 1 and Terminal 2 both start in `~`
- No directory changes throughout the workshop

## 8. Design Notes

- This workshop demonstrates three distinct methods of resource injection, each progressively more sophisticated:
  1. **Direct injection** via `vcluster.objects` — simplest, good for static resources
  2. **kapp-controller App via OCI image** — templates bundled with the workshop image, deployed with ytt and data values from a Secret
  3. **kapp-controller App via HTTP** — templates served from the session file server, generated at session startup by the setup script
- The workshop is notably light on instruction content (only 3 pages including overview and summary). Most of the complexity is in the workshop definition YAML. The single instruction page (01-info.md) focuses on the `vcluster_secret` mechanism rather than walking through all three resource injection methods.
- The `$(vcluster_secret)` data variable is a key Educates feature: it provides the name of the Secret in the host namespace containing the kubeconfig for accessing the vcluster. This enables host-side controllers (like kapp-controller running on the host) to manage resources inside the vcluster.
- The setup script `generate-resource-objects.sh` renders the ytt template at session startup so it can be served via the session file server (the HTTP fetch method). The OCI image method uses the template directly from the published workshop image.
- The `session_namespace`-vc namespace convention is an Educates vcluster implementation detail: the vcluster's backing resources run in a namespace named `{session_namespace}-vc`.
- Git application is enabled to provide the git credentials that are being injected as demo content.
