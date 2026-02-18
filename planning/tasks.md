# Course Tasks

Outstanding tasks for the course. Organized by workshop, with priorities:

- **P1** — Must fix: broken functionality, missing core content, or incorrect syntax
- **P2** — Should fix: incomplete sections, redundant files, or weak guidance
- **P3** — Nice to have: cosmetic improvements, edge case handling

---

## Builtin Virtual Cluster Basics

**Status:** Mostly complete

**Plan:** [workshop-plans/lab-builtin-vcluster.md](workshop-plans/lab-builtin-vcluster.md)

- [ ] **P2** — Page `04-workshop-definition.md` prose says "open the workshop definition file `~/exercises/workshop.yaml`" but the clickable action opens `~/resources/workshop.yaml`. Fix the prose to match the action. ([source](../workshops/lab-builtin-vcluster/workshop/content/04-workshop-definition.md))

---

## Builtin Virtual Cluster — All Features

**Status:** Mostly complete

**Plan:** [workshop-plans/lab-builtin-vcluster-all-features.md](workshop-plans/lab-builtin-vcluster-all-features.md)

- [ ] **P1** — Page `04-additional-session-objects.md` uses bare `` ```execute `` instead of `` ```terminal:execute ``. Update to current clickable action syntax. ([source](../workshops/lab-builtin-vcluster-all-features/workshop/content/04-additional-session-objects.md))
- [ ] **P3** — The `fromHost` service mapping example uses `kyverno/kyverno-svc-metrics`, which requires Kyverno on the host cluster. Verify this works in target environments or replace with a more universally available service. ([source](../workshops/lab-builtin-vcluster-all-features/workshop/content/05-copy-services.md))

---

## Virtual Cluster CLI

**Status:** Needs moderate fixup

**Plan:** [workshop-plans/lab-command-vcluster.md](workshop-plans/lab-command-vcluster.md)

- [ ] **P1** — Page `01-workshop-instructions.md` uses legacy `execute-1`/`execute-2` syntax throughout. Update all occurrences to `terminal:execute` with `session: 1` or `session: 2`. ([source](../workshops/lab-command-vcluster/workshop/content/01-workshop-instructions.md))
- [ ] **P1** — Page `01-workshop-instructions.md` displays the vcluster values configuration as a plain indented code block. Replace with an `editor:open-file` clickable action for `~/exercises/values.yaml` so learners view it in the editor. ([source](../workshops/lab-command-vcluster/workshop/content/01-workshop-instructions.md))
- [ ] **P2** — Remove `workshop/setup.d/download-vcluster-cli.sh`. It downloads vcluster CLI v0.30.1 but the extension package already provides v0.30.3. The setup script is redundant and installs an older version. ([source](../workshops/lab-command-vcluster/workshop/setup.d/download-vcluster-cli.sh))
- [ ] **P2** — Page `98-workshop-definition.md` just opens the workshop.yaml file with no explanation. Expand to highlight key configuration sections (RBAC objects, extension package, security policy) using `editor:select-matching-text`. ([source](../workshops/lab-command-vcluster/workshop/content/98-workshop-definition.md))

---

## Nested Virtual Clusters

**Status:** Incomplete

**Plan:** [workshop-plans/lab-command-nested-vcluster.md](workshop-plans/lab-command-nested-vcluster.md)

- [ ] **P1** — Page `01-workshop-instructions.md` uses legacy `execute-1`/`execute-2` syntax throughout. Update all to `terminal:execute` with `session: 1` or `session: 2`. ([source](../workshops/lab-command-nested-vcluster/workshop/content/01-workshop-instructions.md))
- [ ] **P1** — External ingress exposure section is commented out with an HTML comment and `TODO: Work out how to expose this externally`. Either resolve the ingress issue and enable the section, or remove the commented-out code and explicitly note external access as a current limitation. ([source](../workshops/lab-command-nested-vcluster/workshop/content/01-workshop-instructions.md))
- [ ] **P2** — Instruction content is very thin (only one substantive page covering both vcluster creation and deployment). Expand to better explain the nested vcluster concept, guide the learner through each step with context, and verify results with clickable actions. ([source](../workshops/lab-command-nested-vcluster/workshop/content/01-workshop-instructions.md))
- [ ] **P2** — Page `98-workshop-definition.md` just opens the workshop.yaml file with no explanation. Expand to highlight key configuration sections (builtin vcluster + CLI extension package combination) using `editor:select-matching-text`. ([source](../workshops/lab-command-nested-vcluster/workshop/content/98-workshop-definition.md))

---

## Adding Resources to a Virtual Cluster

**Status:** Significantly incomplete

**Plan:** [workshop-plans/lab-add-resources-to-vcluster.md](workshop-plans/lab-add-resources-to-vcluster.md)

- [ ] **P1** — Workshop has only 3 pages (overview, one info page, summary). The single instruction page (`01-info.md`) only shows an `editor:select-matching-text` for `$(vcluster_secret)` and nothing else. Needs substantial content expansion. ([source](../workshops/lab-add-resources-to-vcluster/workshop/content/01-info.md))
- [ ] **P1** — No `terminal:execute` commands to verify any of the three injected Secrets exist (e.g., `kubectl get secret git-credentials-1 -n default -o yaml`). Add verification steps for each injection method.
- [ ] **P1** — No `editor:open-file` actions to view the ytt templates (`templates/git-credentials-2.yaml`, `templates/git-credentials-3.yaml`). Add clickable actions to inspect the template files. ([template 2](../workshops/lab-add-resources-to-vcluster/templates/git-credentials-2.yaml), [template 3](../workshops/lab-add-resources-to-vcluster/templates/git-credentials-3.yaml))
- [ ] **P1** — Doesn't walk through or explain the three resource injection methods (direct injection via `vcluster.objects`, kapp-controller App via OCI image, kapp-controller App via HTTP). Each method should be covered with explanation and verification.
- [ ] **P1** — Doesn't verify kapp-controller is running inside the virtual cluster (e.g., `kubectl get pods -A` to show kapp-controller pods).
- [ ] **P2** — Should be split into multiple instruction pages, one per injection method, rather than cramming everything into a single page. Suggested structure: direct injection, kapp-controller installation, OCI image method, HTTP method.
