# DDM Public Skills

This repository contains public-safe DDM skills exported from the private `ddm-skills` source workspace.

## Current Status

No public skill is installable from this repository yet.

The first planned public candidate is `ddm-agent-pb`, but it must be reviewed and exported from the private source workspace before it is listed as installable.

## Install Pattern

When a public skill is available, install it by explicit skill name:

```bash
npx skills add https://github.com/zhouchangui/ddm-public-skills --skill <skill-id>
```

Do not install the whole repository without `--skill`.

## Public Safety Rule

Public skills must not contain:

- tokens, cookies, Authorization headers, API keys, or secrets
- private machine paths or internal-only service URLs
- internal platform recovery procedures
- private Supabase/R2/admin/debug instructions
- private prompts, unreleased workflows, or sensitive validation logs

All public content is exported from the private source workspace after review.
