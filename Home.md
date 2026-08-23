A fork of Axon Framework 5 whose entire purpose is migrating its build system from Maven to Gradle — one file at a time, each one individually inspected against the Maven source and given its own conversion decision. Not affiliated with the Axon Framework team or AxonIQ — a technical portfolio artifact only.

This wiki is a set of short pointers, not a duplicate of the real documentation — each page states one thing worth knowing and links to the authoritative source (the diagram pages, `todo.md`, the code itself) rather than repeating it. For the full picture, start with [`README.md`](https://github.com/Terrence721/AxonFramework-Full#readme) and [`todo.md`](https://github.com/Terrence721/AxonFramework-Full/blob/main/todo.md) in the main repo.

## Migration

- [Migration Approach](./⭐-Migration-Approach) — why file-by-file, not an automated conversion
- [Module Status](./⭐-Module-Status) — what's converted, what's still Maven-only
- [Versioning Approach](./⭐-Versioning-Approach) — no version catalog, this fork's own version scheme
- [Divergences From Upstream](./⭐-Divergences-From-Upstream) — every place this fork deliberately doesn't match upstream's behavior

## Build & Publishing

- [Build-Logic Conventions](./⭐-Build-Logic-Conventions) — the three convention plugins every module applies
- [Publishing Pipeline](./⭐-Publishing-Pipeline) — Central Portal, signing, the nmcp settings plugin

## Elsewhere

- [Diagram pages](https://terrence721.github.io/AxonFramework-Full/diagrams/migration-pipeline.html) — the primary architecture reference the pages above point to
- [Portfolio page](https://terrence721.github.io/AxonFramework-Full/portfolio.html)
- [GitHub Project board](https://github.com/users/Terrence721/projects/8)
- [Milestones](https://github.com/Terrence721/AxonFramework-Full/milestones) — completed phases
