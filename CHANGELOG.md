# Changelog

## 0.2.0 - 2026-11-29

- Narrower triggers: use before risky changes (auth, external sends, schema/migration, data loss, security, project invariants), before locking a spec or plan in a review loop, or on request. No longer "before approving ANYTHING" or after every plan phase.
- "Not a default gate": when a project defines review tiers, routine changes get self-verification and mid-size changes a single cheaper pass.

## 0.1.0 - 2026-10-29

Initial public release.

- The `adversarial-review` skill: independent fresh reviewer, severity ranking (Blocker, Major, Minor), binary verdict, review-revise-re-review loop.
- Seeds (already-verified facts) with a required "Seeds checked" section.
- Panel escalation with per-launch consent, and a panel playbook in `references/`.
- Evals: six scenarios, a planted-flaw spec with answer key, and logged results.
