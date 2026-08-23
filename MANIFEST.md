# Riddim & Spice — Metro Vancouver Caribbean Food Directory + Advisory

## Manifest

**Project:** Riddim & Spice — Metro Vancouver Caribbean Food Directory + Advisory  
**Last Updated:** 2026-08-22  
**Schema Version:** 1.0.0

---

## Files

| # | File | Role | Records |
|---|------|------|---------|
| 1 | `metro_vancouver_directory.json` | Authoritative Directory | 35 businesses |
| 2 | `metro_vancouver_advisory_kb.json` | Advisory Knowledge Base | 9 cuisines, 17 dishes, 4 guides |
| 3 | `metro_vancouver_decision_logic.json` | Decision Logic | 11 query types |
| 4 | `metro_vancouver_source_registry.json` | Source Registry | 137 entries |
| 5 | `metro_vancouver_verification_queue.json` | Verification Queue | 111 work items |
| 6 | `metro_vancouver_research_gaps.json` | Research Gap Report | 10 gaps |
| 7 | `metro_vancouver_directory_human_readable.md` | Human-readable summary | — |
| 8 | `MANIFEST.json` | Machine-readable manifest | — |
| 9 | `MANIFEST.md` | Human-readable manifest | — |

---

## ID System Rule

**Stable IDs never change.**

- Businesses: `business_001` through `business_035`
- Cuisines: `cuisine_jamaican`, `cuisine_trinidadian`, etc.
- Dishes: `dish_jerk_chicken`, `dish_oxtail`, etc.
- Guides: `guide_first_timer`, etc.

**Example:** If "Di Reggae Cafe" gets corrected to "Di Reggae Café & Grill," the ID `business_001` stays the same. The system does not break.

---

## Technical Rules

1. **Dietary Inference:** Never infer dietary information. Only mark verified.
2. **Ownership Claims:** Do not repeat unverified ownership claims without source.
3. **Closed Business Handling:** Keep closed businesses in directory with CLOSED status. Do not reuse IDs.
4. **Halal Disputed:** `business_003` (Jambo Grill) must never be recommended as halal without independent certification.

---

## Workflow Status

| Component | Status |
|-----------|--------|
| Directory Research | STARTED / PARTIAL (20 of 35 records) |
| Advisory KB | COMPLETE |
| Decision Logic | COMPLETE |
| Source Registry | COMPLETE (137 entries) |
| Verification Queue | ACTIVE (111 open) |
| Research Gaps | DOCUMENTED |

---

## Critical Warnings

- **VQ-001 / business_003:** Jambo Grill halal status is DISPUTED. Requires owner-provided certification.
- **VQ-002 / business_020:** Trade Winds last verified 2019. Must confirm 2026 status before recommendation.
- **VQ-003 / business_007:** Calabash Bistro is at risk of closure due to DTES conditions.
- **VQ-004 / business_009:** Lion's Den Cafe future uncertain after owner's stroke.
- **business_012:** Baby Dhal Roti Shop CLOSED May 2026.
