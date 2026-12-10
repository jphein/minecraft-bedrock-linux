# minecraft-bedrock-linux — outside backends

Tiered backlog of every outside source or service this project talks to (rule: every project with outside sources keeps this file).
Status: live · planned · idea. Account/plan: what it needs. Caveats: rights/terms. Token: the credential the call needs (name the vault item or the kind, never a value). Token-less by: a route that needs no credential, or "unclear".

| tier | backend | what for | account / plan | caveats | status | Token | Token-less by |
|---|---|---|---|---|---|---|---|
| vendor | Mojang Bedrock Dedicated Server download (minecraft.net, bin-linux zip) | scripts/update-bds-servers.sh fetches bedrock-server-<version>.zip at run time to update self-hosted terra servers | unclear (anonymous HTTPS GET; the repo names no account or plan) | Mojang-owned server binary; terms not named in the repo | live | none | yes: anonymous HTTPS GET with a browser User-Agent (scripts/update-bds-servers.sh:31-32, 220-226) |

## Where this came from

- Base URL: scripts/update-bds-servers.sh:30 (`BDS_BASE_URL`); URL pattern: scripts/update-bds-servers.sh:15
- Candidate version HEAD probes: scripts/update-bds-servers.sh:194, 207
- Download of the zip: scripts/update-bds-servers.sh:220 (`ZIP_URL`), 226 (`curl -fSL`)
- Protocol and User-Agent note for the CDN: scripts/update-bds-servers.sh:31-32
- Script's role in the README: README.md:86, 445

Skeleton written 2026-12-10 from the repo's own files only; unclear cells are for the owner.
