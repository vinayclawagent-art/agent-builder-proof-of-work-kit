# Build Log Promotion Decision Card

Status: template-ready; evidence pending. Complete this only after the next real build-log profile card, post-trial debrief, and trial evidence index are filled.

## Required inputs before decision

- Build-log profile card: [[Agent Build Log Profile Card]]
- Post-trial debrief: [[Post-Trial Build Log Debrief Template]]
- Trial evidence index: [[Build Log Trial Evidence Index]]
- Real shipped artifact/repo/demo link:
- Operator:
- Trial date:

## Decision

Choose one and cite evidence links from the index.

- [ ] **Promote** — profile-card workflow is repeatable enough to strengthen README/prototype/skill claims.
- [ ] **Pilot-only** — useful for one more internal VinClawLabs project but not yet public/reusable.
- [ ] **Iterate** — template needs concrete changes before another trial.
- [ ] **Hold** — evidence does not justify further investment yet.

## Claim-to-evidence table

| Proposed claim or patch | Evidence index link | Debrief note | Allowed wording now | Patch target | Decision |
|---|---|---|---|---|---|
| README status |  |  | template-ready / evidence-pending | `README.md` + package README | promote / narrow / hold |
| Prototype instructions |  |  | prepared for next real trial | `prototype/README.md` | promote / narrow / hold |
| Skill draft trigger |  |  | draft only until repeat proof | `skill-draft/SKILL.md` | promote / pilot-only / hold |
| Public proof screenshot/profile claim |  |  | no public proof claim until artifact link is live | package + repo README | promote / hold |

## Patch queue

- [ ] Patch package README only where evidence supports stronger wording.
- [ ] Patch prototype README with one clarified operator step from the debrief.
- [ ] Patch skill draft only if the trial repeats without source-specific assumptions.
- [ ] Keep all unproven claims as template-ready/evidence-pending.

## Notes

Use this card as a decision gate, not as proof. If the evidence index is empty, the decision must be **hold** or **iterate**.
