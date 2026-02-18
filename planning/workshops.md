# Workshop Collection: Virtual Clusters with vcluster

This file lists all workshops in the collection. Since this is a flat collection of electives (not a multi-part course), all workshops are in this single file.

## Workshop Structure Conventions

Each workshop entry includes:
- **Covers topics** — Which topics from `course-topics.md` are addressed
- **Prerequisites** — Soft prerequisites: other workshops that provide useful background (not enforced)
- **Difficulty** — Beginner, intermediate, or advanced
- **Status** — Current workshop completeness and link to tasks
- **Learning objectives** — What the learner will be able to do after completing the workshop
- **Narrative arc** — The progression from start to finish
- **Code exercises** — The specific hands-on activities

---

### Workshop 1: Builtin Virtual Cluster Basics

**Detailed plan:** [workshop-plans/lab-builtin-vcluster.md](workshop-plans/lab-builtin-vcluster.md)

**Directory name:** `lab-builtin-vcluster`

**Covers topics:** 1 (Accessing a builtin virtual cluster), 2 (Deploying applications), 3 (Kubernetes dashboard)

**Prerequisites:** None — this is the recommended starting point for learners new to vclusters

**Difficulty:** Beginner

**Status:** Mostly complete — [tasks](tasks.md#builtin-virtual-cluster-basics)

**Learning objectives:**
- Access a virtual cluster provisioned by Educates with cluster-admin privileges
- Deploy an application using Helm and verify it runs in the virtual cluster
- Access the Kubernetes dashboard for visual cluster management
- Understand the Educates workshop definition that enables builtin vcluster support

**Narrative arc:** The learner starts by accessing the pre-provisioned virtual cluster and exploring what cluster-admin access looks like. They then deploy a simple nginx application via Helm, configure ingress to expose it, and verify it works. Next they explore the Kubernetes dashboard as an alternative way to manage the cluster. Finally, they review the workshop definition to understand how the builtin vcluster was configured.

**Code exercises:**
- Run kubectl commands to explore the virtual cluster (nodes, namespaces, cluster info)
- Deploy nginx using Helm and create an ingress to expose it
- Access the Kubernetes dashboard and navigate its interface
- Review the workshop YAML definition

---

### Workshop 2: Builtin Virtual Cluster — All Features

**Detailed plan:** [workshop-plans/lab-builtin-vcluster-all-features.md](workshop-plans/lab-builtin-vcluster-all-features.md)

**Directory name:** `lab-builtin-vcluster-all-features`

**Covers topics:** 3 (Kubernetes dashboard), 4 (Dedicated ingress controller), 5 (Custom resource allocation), 6 (Pre-populating resources), 7 (Service mapping)

**Prerequisites:** lab-builtin-vcluster (soft — provides useful background on builtin vclusters)

**Difficulty:** Intermediate

**Status:** Mostly complete — [tasks](tasks.md#builtin-virtual-cluster--all-features)

**Learning objectives:**
- Configure a dedicated ingress controller with custom per-session domains in a virtual cluster
- Adjust memory and storage settings for vcluster control plane components
- Pre-populate a virtual cluster with resources using Educates session objects
- Map services between the virtual cluster and the host cluster in both directions
- Access the Kubernetes dashboard within the advanced vcluster configuration

**Narrative arc:** The learner starts by accessing the virtual cluster and discovering it has a dedicated ingress controller with its own domain. They deploy a service and see it available on the custom domain. They then explore how the syncer's memory has been customized. Next they examine pre-created session objects (ConfigMaps with session details). They experiment with service mapping — exporting a service from virtual to host and importing one from host to virtual. They access the dashboard, and finally review the full workshop definition to see how all these features were configured.

**Code exercises:**
- Access the virtual cluster and inspect the ingress controller setup
- Deploy a service and access it via the dedicated domain
- Inspect syncer StatefulSet resource configuration
- Query pre-populated ConfigMaps injected via session objects
- Explore service exports (fromVirtual) and imports (fromHost)
- Access the Kubernetes dashboard
- Review the workshop YAML definition with all feature flags

---

### Workshop 3: Virtual Cluster CLI

**Detailed plan:** [workshop-plans/lab-command-vcluster.md](workshop-plans/lab-command-vcluster.md)

**Directory name:** `lab-command-vcluster`

**Covers topics:** 10 (Installing the CLI), 11 (Creating a vcluster with the CLI), 12 (RBAC and ServiceAccount configuration), 13 (Connecting to CLI-created vclusters), 14 (Deploying applications)

**Prerequisites:** None (basic Kubernetes knowledge assumed)

**Difficulty:** Intermediate

**Status:** Needs moderate fixup — [tasks](tasks.md#virtual-cluster-cli)

**Learning objectives:**
- Install the vcluster CLI via the Educates extension package mechanism
- Create a virtual cluster using the CLI with custom values configuration
- Configure RBAC and ServiceAccount settings for a CLI-created vcluster
- Connect to a CLI-created virtual cluster and manage it
- Deploy applications into the CLI-created virtual cluster

**Narrative arc:** The learner starts with the vcluster CLI already available (installed via extension package). They create a virtual cluster using `vcluster create` with a custom values file that configures RBAC, ServiceAccount, and sync settings. They use `vcluster list` to see the cluster and `vcluster connect` to obtain access. They deploy an application and expose it via ingress. Finally they review the workshop definition to understand how the CLI was made available and what RBAC was needed.

**Code exercises:**
- Create a vcluster with `vcluster create` using a values file
- List and inspect vclusters with `vcluster list`
- Connect to the vcluster with `vcluster connect`
- Deploy nginx via Helm and create an ingress
- Review RBAC configuration and workshop definition

---

### Workshop 4: Nested Virtual Clusters

**Detailed plan:** [workshop-plans/lab-command-nested-vcluster.md](workshop-plans/lab-command-nested-vcluster.md)

**Directory name:** `lab-command-nested-vcluster`

**Covers topics:** 10 (Installing the CLI), 15 (Nested virtual clusters)

**Prerequisites:** lab-builtin-vcluster and lab-command-vcluster (soft — understanding both builtin and CLI approaches helps)

**Difficulty:** Advanced

**Status:** Incomplete — [tasks](tasks.md#nested-virtual-clusters)

**Learning objectives:**
- Create a virtual cluster inside an existing Educates builtin virtual cluster
- Understand multi-level cluster hierarchy and its use cases
- Manage kubeconfig for nested virtual cluster access

**Narrative arc:** The learner starts in an Educates session that already has a builtin virtual cluster. They install/use the vcluster CLI within this virtual cluster to create a nested vcluster — a virtual cluster inside a virtual cluster. They connect to the nested cluster, verify access, and deploy an application. They review the workshop definition to see how the builtin vcluster and CLI extension were combined.

**Code exercises:**
- Explore the existing builtin virtual cluster environment
- Create a nested vcluster using the CLI from within the builtin vcluster
- Connect to the nested vcluster and verify access
- Deploy a simple application in the nested cluster
- Review the workshop definition

---

### Workshop 5: Adding Resources to a Virtual Cluster

**Detailed plan:** [workshop-plans/lab-add-resources-to-vcluster.md](workshop-plans/lab-add-resources-to-vcluster.md)

**Directory name:** `lab-add-resources-to-vcluster`

**Covers topics:** 18 (Direct resource injection), 19 (Installing operators), 20 (Resource deployment via OCI images), 21 (Resource deployment via HTTP)

**Prerequisites:** lab-builtin-vcluster (soft — basic familiarity with builtin vclusters)

**Difficulty:** Intermediate-Advanced

**Status:** Significantly incomplete — [tasks](tasks.md#adding-resources-to-a-virtual-cluster)

**Learning objectives:**
- Inject Kubernetes resources directly into a virtual cluster using Educates session configuration
- Install kapp-controller into a virtual cluster for declarative resource management
- Deploy resources into a virtual cluster using kapp-controller with OCI image sources and ytt templating
- Deploy resources into a virtual cluster using kapp-controller with HTTP sources

**Narrative arc:** The learner starts with a builtin virtual cluster and explores three methods of adding resources to it. First, they see a Secret that was directly injected via Educates session configuration. Next, they discover that kapp-controller has been installed into the vcluster (also via session configuration). They then examine two kapp-controller App resources that deploy additional secrets — one fetching templates from an OCI image and another from an HTTP endpoint, both using ytt templating with data values. The workshop demonstrates progressively more sophisticated automation patterns.

**Code exercises:**
- Inspect the directly-injected Secret in the virtual cluster
- Verify kapp-controller is running inside the virtual cluster
- Examine kapp-controller App resources and their sources (OCI image, HTTP)
- Inspect the ytt templates used for resource generation
- Review the workshop definition and session object configuration

---

## Future Expansion Ideas

If this collection grows, consider:

- **Kubernetes version and storage configuration** — A workshop covering custom Kubernetes version selection and backing store options (etcd vs SQLite). Topics 8–9 from `course-topics.md`.
- **vcluster lifecycle management** — Pausing, resuming, upgrading, and deleting vclusters via the CLI. Could combine with custom Kubernetes distributions (k3s, k0s, vanilla k8s). Topics 16–17.
- **GitOps with virtual clusters** — Using ArgoCD or Flux to manage resources in vclusters. Topic 22.
- **Security and network policies** — Pod security policies, network policies, and RBAC patterns within vclusters. Topic 23.
- **Multi-tenant isolation patterns** — One vcluster per team or environment, shared host cluster patterns. Topic 26.
- **CI/CD pipeline integration** — Using vclusters as ephemeral test environments in CI/CD workflows. Topic 27.
