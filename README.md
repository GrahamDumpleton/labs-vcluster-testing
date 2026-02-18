vcluster Testing
================

A collection of interactive workshops for the [Educates](https://docs.educates.dev/) training platform demonstrating the use of virtual Kubernetes clusters (vclusters). Workshops cover builtin vcluster support, CLI-based management, and resource automation patterns.

## Workshops

* [lab-builtin-vcluster](workshops/lab-builtin-vcluster) - Demonstrates creation
  of a virtual cluster per workshop session using the builtin support provided by
  Educates. **Beginner** — recommended starting point.

* [lab-builtin-vcluster-all-features](workshops/lab-builtin-vcluster-all-features) -
  Demonstrates all available builtin vcluster configuration: dedicated ingress
  controller, custom memory, session objects, and service mapping. **Intermediate.**

* [lab-command-vcluster](workshops/lab-command-vcluster) - Demonstrates creation
  of a virtual cluster using the `vcluster` CLI with custom RBAC and values
  configuration. **Intermediate.**

* [lab-command-nested-vcluster](workshops/lab-command-nested-vcluster) - Demonstrates
  creation of a virtual cluster inside a builtin virtual cluster using the `vcluster`
  CLI. **Advanced.**

* [lab-add-resources-to-vcluster](workshops/lab-add-resources-to-vcluster) -
  Demonstrates how to prepopulate a virtual cluster with resources, including
  installation of `kapp-controller` in that virtual cluster. **Intermediate-Advanced.**

## Suggested Learning Paths

- **New to vclusters**: Start with `lab-builtin-vcluster` for a gentle introduction
- **Familiar with vclusters, want CLI control**: Start with `lab-command-vcluster`
- **Interested in automation**: `lab-add-resources-to-vcluster` (assumes basic vcluster familiarity)

## Deployment

To deploy all the workshops run:

```
kubectl apply -f https://github.com/educates/labs-vcluster-testing/releases/latest/download/workshops.yaml
kubectl apply -f https://github.com/educates/labs-vcluster-testing/releases/latest/download/trainingportal.yaml
```

Educates version 3.5.1 or later is required to run these workshops.

Note that some workshops have prerequisites that need to be satisfied else they
will not work. Check the README for each workshop for more details.

## Project Structure

```
planning/               Course planning documents (topics, workshop breakdowns, per-workshop plans)
workshops/              Educates workshop implementations
resources/              Training portal configuration
```

See [planning/course-brief.md](planning/course-brief.md) for the full course vision and design principles.
