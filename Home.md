Welcome to the lifelock-trust wiki!
WORKING RULES
- You are inside a GitHub Codespace. Use the terminal for files and git. Do NOT use push_files or any GitHub remote/MCP tool.
- If a command fails, read the error, fix it, and retry. Do not ask me for permissions or settings.

PROJECT CONTEXT
"LifeLock Trust" is a DEMO-ONLY TypeScript monorepo (pnpm workspaces) that simulates an incapacity-triggered smart trust: when a person is proven incapacitated by multiple doctors' signatures, simulated funds, custody, and medical directives transfer to designated trustees. All data is synthetic. No real money, keys, records, hospitals, or devices. Read the existing code and docs (README.md, docs/, packages/core) first, so the wiki matches what is actually built.

TASK: CREATE THE PROJECT WIKI
Create a folder docs/wiki with these Markdown pages (GitHub wiki naming, hyphens in file names):

1. Home.md: what the project is in plain English, the problem it solves, the one-paragraph "how it works", a prominent demo disclaimer ("DEMO ONLY. All data is synthetic. Not legal, medical, or financial advice."), and links to every other page using [[Page-Name]] wiki links.
2. Getting-Started.md: prerequisites (Node 20, pnpm), clone, `pnpm install`, copy .env.example to .env with DEMO_MODE=true, `pnpm test`, `pnpm demo`, ports (web 3000, API 3001), running in a GitHub Codespace, and a troubleshooting section.
3. Architecture.md: monorepo layout (apps/web, apps/api, packages/core, simulators, shared, docs, e2e), what each package does, and a Mermaid diagram of how they connect.
4. Trust-State-Machine.md: every state and event, the allowed transitions table (copied from the real code), a Mermaid state diagram, and the guards (attestation threshold, challenge window, trustee quorum, grantor veto).
5. Trust-Policy.md: every policy field in plain English, the three presets (Conservative, Balanced, FastDemo), and what each validator warning and error means.
6. Cryptography.md: vault encryption, Shamir key splitting, signed attestations, replay protection, hash-chained audit log, and the real-credential guard. State clearly that this is demo-grade and what production would need (HSM or MPC, hardware-backed keys, audited libraries).
7. Safety-Design.md: the key safeguards: multiple doctors from different institutions, challenge window with grantor veto, trustee quorum, scoped payments, wearable data can only open a claim and never move funds, duress code, reverse transition if the person recovers.
8. Demo-Scenarios.md: the 8 planned scenarios (car accident coma, early-onset dementia, false alarm, forged signature attack, same-hospital collusion, EHR outage with retry, recovery, audit tamper detection) with expected results for each. Mark which are implemented and which are planned.
9. Threat-Model.md: a table of threats and mitigations (forged signature, single corrupt doctor, replay, malicious trustee, spoofed wearable data, false positive, audit tampering, over-broad fund release, early vault access, coercion).
10. Roadmap.md: phase checklist with checkboxes. Phases 1 to 3 checked off (scaffold, crypto, state machine and policy). Unchecked: 4 simulators, 5 risk score and liveness, 6 execution engine, 7 API and live updates, 8 UI, 9 scenario runner and end-to-end tests, 10 docs and polish.
11. Path-To-Production.md: what a real version would need (legal review of trust and incapacity law, HIPAA and GDPR compliance, real identity proofing of doctors, regulated custody, hardware key management, security audit, regulatory approval).
12. _Sidebar.md: navigation links to all pages.
13. _Footer.md: "LifeLock Trust is a demo project. All data is synthetic."

Write clear, friendly, accurate content. Do not invent features that are not built. Anything not yet built must be labeled "Planned".

PUBLISH
1. Commit docs/wiki to the main repo: `git add docs/wiki`, `git commit -m "docs: add project wiki pages"`, `git push origin main`.
2. Publish to the GitHub Wiki:
   - `git clone https://github.com/levinyangena-code/lifelock-trust.wiki.git /tmp/wiki`
   - copy all files from docs/wiki into /tmp/wiki
   - `cd /tmp/wiki && git add . && git commit -m "Update wiki" && git push origin master` (if the branch is named main, push to main)
3. If the wiki push fails, show me the exact error and stop. Do not try other methods.

WHEN DONE
Reply with the list of pages created, whether both pushes succeeded, and the wiki URL: https://github.com/levinyangena-code/lifelock-trust/wiki