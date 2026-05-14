# Public-Safe Export Checklist

Before adding a skill to this public repository:

- [ ] The private source skill exists in `ddm-skills`.
- [ ] `catalog.json` in `ddm-skills` marks the skill `publicSafe: true`.
- [ ] The exported files contain no tokens, cookies, Authorization headers, API keys, or secrets.
- [ ] The exported files contain no private machine paths or internal-only service URLs.
- [ ] The exported references are public-safe and do not mention internal recovery/debug procedures.
- [ ] The skill can be installed with `npx skills add https://github.com/zhouchangui/ddm-public-skills --skill <skill-id>`.
- [ ] A validation diary records the export and install smoke test.
