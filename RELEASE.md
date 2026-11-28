# ATGV SDLC Library v0.0.11

- Add Windows x64 offline dependency package builder for React, Angular, NestJS, .NET and Spring Boot.
- Include per-stack installed-module inventories and SHA-256 checksums; add a local package importer and Windows artifact workflow.
- Preserve the source catalog size limit and existing stack manifests. Host runtimes and optional browser binaries remain separate prerequisites.
- Package publication and Windows build/test verification are pending; no dependency binaries are committed in this source revision.

- Restore online dependency provisioning through ATGV; Windows offline archives are no longer required. Existing verified local packages can be reused.
