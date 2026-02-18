# vCluster Workshops — AI Assistant Instructions

See [README.md](README.md) for the project overview, workshop list, and deployment instructions.

See [planning/course-brief.md](planning/course-brief.md) for the full course vision, target audience, and design principles.

## Workshop Conventions

- **Naming prefix**: All workshop directories use the `lab-` prefix (e.g., `lab-builtin-vcluster`)
- **Session applications**: Terminal is always enabled with `layout: split`. Editor and console are enabled as needed per workshop. Security token is disabled by default unless kubectl access is required.
- **Workshop structure**: Each workshop lives under `workshops/<name>/` with `resources/workshop.yaml`, `workshop/content/` for instructions, and optionally `exercises/`, `templates/`, and `workshop/setup.d/` directories.
- **vcluster CLI version**: Workshops using the CLI reference the Educates extension package at `ghcr.io/educates/educates-extension-packages/vcluster:v0.30.3`

## Design Principles

Workshops use a **guided experience through clickable actions** — all code viewing, command execution, and file modification is done via clickable actions rather than asking learners to type. See [planning/course-brief.md](planning/course-brief.md) for full details.

## Skills

- Use the **educates-course-design** skill for course-level planning: updating topics, adding new workshops to the collection, creating per-workshop plans.
- Use the **educates-workshop-authoring** skill for creating or modifying workshop files: workshop definitions, instruction pages, exercise files, and session configuration.
