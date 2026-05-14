# DDM Public Skills Instructions

- This repository contains only public-safe DDM skill exports.
- Do not add private references, internal paths, service tokens, debug procedures, or platform-only recovery instructions.
- Every installable skill must be declared in `catalog.json`.
- Public skills must be installable with `npx skills add <repo> --skill <skill-id>`.
- If a skill requires private DDM services, keep it in the private `ddm-skills` source workspace instead.
