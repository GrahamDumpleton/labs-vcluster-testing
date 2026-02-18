# Course Brief: Virtual Clusters with vcluster

## Course Vision

This is a collection of workshops demonstrating how to use virtual Kubernetes clusters (vclusters) within the Educates training platform. The workshops cover a range of approaches — from using Educates' builtin vcluster support for zero-configuration virtual clusters, through manual CLI-based management for greater control, to resource automation patterns for pre-populating virtual clusters with tools and configuration.

The collection is designed to grow over time. Each workshop is self-contained and covers a specific vcluster usage pattern. Learners choose workshops based on their needs rather than following a fixed sequence. Where one workshop builds on concepts from another, the prerequisite is noted but not enforced.

## Target Audience

- **Kubernetes practitioners** who want to understand how virtual clusters work and when to use them
- **Platform engineers** evaluating vclusters as an isolation mechanism for development, testing, or training environments
- **Educates workshop authors** who want to provide learners with cluster-admin Kubernetes access via virtual clusters

Prior knowledge assumed:
- Familiarity with Kubernetes concepts (pods, services, deployments, namespaces, RBAC)
- Basic comfort with the command line and kubectl
- No prior vcluster experience required — the beginner workshops introduce the fundamentals

## Delivery Platform

All workshops are delivered on the **Educates training platform** as interactive browser-based sessions. Each session provides a terminal, optional editor, and access to a Kubernetes cluster. Workshops that use virtual clusters either provision them automatically (builtin support) or guide the learner through creating them manually.

Educates version 3.5.1 or later is required.

## Course Structure

The workshops form a single flat collection, organized thematically but not divided into rigid parts or a mandatory sequence. The thematic groupings are:

- **Builtin vCluster** — Workshops using Educates' built-in virtual cluster provisioning, requiring no CLI tools or manual setup. Good starting points for learners new to vclusters.
- **CLI-Based vCluster** — Workshops where learners use the vcluster CLI to create and manage virtual clusters, providing more control and flexibility.
- **Resource Management and Automation** — Workshops covering how to pre-populate virtual clusters with resources, install operators, and automate setup.

## Navigation Model

All workshops are **electives** — learners choose which to take based on their interest and experience level. There is no enforced ordering. Where a workshop assumes knowledge from another, a soft prerequisite is noted in the workshop description.

Suggested starting points by experience:
- **New to vclusters**: Start with `lab-builtin-vcluster` for a gentle introduction
- **Familiar with vclusters, want CLI control**: Start with `lab-command-vcluster`
- **Interested in automation**: `lab-add-resources-to-vcluster` (assumes basic vcluster familiarity)

## Design Principles

- **Guided experience through clickable actions**: All code interaction — viewing, running, and modifying — is driven through clickable actions. Learners should not be asked to type commands into the terminal or write code into the editor by hand. Every command uses `terminal:execute`, every file view uses `editor:open-file` or `editor:select-matching-text`, and every modification uses the appropriate editor clickable action. This keeps learners focused on the concepts rather than on mechanics.
- **Self-contained workshops**: Each workshop should make sense on its own. Shared concepts (like what a vcluster is) may be briefly recapped rather than relying entirely on a prior workshop.
- **Practical over theoretical**: Workshops focus on doing things with vclusters rather than explaining architecture in depth. Conceptual material is introduced as needed to support the hands-on exercises.
- **Platform-transparent**: Workshop instructions teach vcluster concepts, not Educates internals. Platform configuration (ingresses, session proxies, data variables) is used naturally without drawing attention to it.

## Scope and Growth Path

This is a **standard** course with 5 workshops, retrofitted from an existing collection of vcluster demonstration workshops. The planning structure was added retrospectively to support continued development using the Educates course design and workshop authoring skills.

Natural expansion directions include:
- **Builtin vcluster configuration** — Dedicated workshops on Kubernetes version selection and storage/backing store options (topics 8–9 in `course-topics.md`)
- **CLI lifecycle management** — Pausing, resuming, upgrading, and deleting vclusters; custom Kubernetes distributions (topics 16–17)
- **Advanced patterns** — GitOps integration, security/network policies, multi-tenant isolation, CI/CD pipeline usage (topics 22–27)

These topics are catalogued in `course-topics.md` and can be developed as standalone elective workshops following the existing pattern.
