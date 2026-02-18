# Course Topics: Virtual Clusters with vcluster

Topics are organized thematically. Each topic notes which workshop covers it, or is marked as **not yet covered** for future expansion.

## Builtin vCluster

### 1. Accessing a builtin virtual cluster
Connecting to the virtual cluster provisioned by Educates, verifying cluster-admin access, querying cluster nodes and namespaces.
- **Covered by:** lab-builtin-vcluster

### 2. Deploying applications to a builtin virtual cluster
Deploying workloads (e.g., Helm charts, Kubernetes manifests) into the virtual cluster and exposing them via ingress.
- **Covered by:** lab-builtin-vcluster

### 3. Kubernetes dashboard in a virtual cluster
Accessing the Kubernetes dashboard for visual cluster management within a virtual cluster session.
- **Covered by:** lab-builtin-vcluster, lab-builtin-vcluster-all-features

### 4. Dedicated ingress controller and custom domains
Configuring a dedicated ingress controller (e.g., projectcontour) within the virtual cluster with per-session custom domains.
- **Covered by:** lab-builtin-vcluster-all-features

### 5. Custom resource allocation for vcluster components
Adjusting memory and storage requirements for the vcluster syncer StatefulSet and other control plane components.
- **Covered by:** lab-builtin-vcluster-all-features

### 6. Pre-populating resources via session objects
Using Educates session objects to inject ConfigMaps, Secrets, and other resources into the virtual cluster at creation time.
- **Covered by:** lab-builtin-vcluster-all-features

### 7. Service mapping between host and virtual clusters
Exporting services from virtual to host cluster (`fromVirtual`) and importing services from host to virtual cluster (`fromHost`).
- **Covered by:** lab-builtin-vcluster-all-features

### 8. Customizing the Kubernetes version
Selecting a specific Kubernetes version for the virtual cluster.
- **Not yet covered** — partially shown in lab-builtin-vcluster-all-features but not a dedicated topic

### 9. vcluster storage configuration
Configuring persistent storage and backing store options (etcd, SQLite) for virtual clusters.
- **Not yet covered**

## CLI-Based vCluster

### 10. Installing the vcluster CLI
Installing the vcluster CLI tool via the Educates extension package mechanism.
- **Covered by:** lab-command-vcluster, lab-command-nested-vcluster

### 11. Creating a virtual cluster with the CLI
Using `vcluster create` to provision a virtual cluster in a namespace, including configuration via values files.
- **Covered by:** lab-command-vcluster

### 12. RBAC and ServiceAccount configuration for vcluster
Configuring custom RBAC rules, disabling default role/clusterRole creation, and setting up ServiceAccounts for vcluster.
- **Covered by:** lab-command-vcluster

### 13. Connecting to and managing CLI-created vclusters
Using `vcluster list`, `vcluster connect`, and kubeconfig management to interact with CLI-created virtual clusters.
- **Covered by:** lab-command-vcluster

### 14. Deploying applications to CLI-created vclusters
Deploying workloads and exposing services in a virtual cluster created via the CLI.
- **Covered by:** lab-command-vcluster

### 15. Nested virtual clusters
Creating a virtual cluster inside another virtual cluster (Educates builtin vcluster as host), demonstrating multi-level cluster hierarchy.
- **Covered by:** lab-command-nested-vcluster

### 16. vcluster lifecycle management
Pausing, resuming, upgrading, and deleting virtual clusters using the CLI.
- **Not yet covered**

### 17. Custom Kubernetes distributions
Using k3s, k0s, or vanilla k8s as the distribution for a virtual cluster.
- **Not yet covered**

## Resource Management and Automation

### 18. Direct resource injection into vclusters
Injecting Kubernetes resources (Secrets, ConfigMaps) directly into a virtual cluster using Educates session configuration.
- **Covered by:** lab-add-resources-to-vcluster

### 19. Installing operators in a virtual cluster
Installing kapp-controller (or other operators) into a virtual cluster to enable declarative resource management.
- **Covered by:** lab-add-resources-to-vcluster

### 20. Resource deployment via kapp-controller and OCI images
Using kapp-controller App resources to fetch and deploy configuration from OCI image artefacts with ytt templating.
- **Covered by:** lab-add-resources-to-vcluster

### 21. Resource deployment via kapp-controller and HTTP
Using kapp-controller App resources to fetch and deploy configuration from HTTP endpoints.
- **Covered by:** lab-add-resources-to-vcluster

### 22. GitOps with virtual clusters
Using ArgoCD or Flux to manage resources deployed into virtual clusters.
- **Not yet covered**

### 23. vcluster security policies and network policies
Configuring pod security policies, network policies, and RBAC patterns within virtual clusters.
- **Not yet covered**

### 24. vcluster networking deep-dive
Advanced ingress configuration, service mesh integration, and cross-cluster networking patterns.
- **Not yet covered**

### 25. Monitoring and observability for virtual clusters
Collecting metrics, logs, and traces from virtual clusters; dashboard and alerting setup.
- **Not yet covered**

### 26. Multi-tenant virtual cluster patterns
Using vclusters for multi-tenant isolation — one vcluster per team/environment, shared host cluster patterns.
- **Not yet covered**

### 27. Virtual clusters for CI/CD pipelines
Using vclusters as ephemeral test environments in CI/CD workflows.
- **Not yet covered**

## Notes on Topic Selection

- Topics 1-7, 10-15, and 18-21 are covered by existing workshops. Topics 8-9, 16-17, and 22-27 are candidates for future workshops.
- Topics 8 and 9 (Kubernetes version, storage configuration) are partially touched by existing workshops but not dedicated topics. They could be folded into an expanded version of an existing workshop or become standalone workshops.
- Topics 22-27 are broader Kubernetes/platform engineering topics applied to vclusters. Each would likely be a standalone workshop.
- Topics 16-17 (lifecycle management, custom distributions) are natural extensions of the CLI-based workshops and could be combined into a single workshop or kept separate.
