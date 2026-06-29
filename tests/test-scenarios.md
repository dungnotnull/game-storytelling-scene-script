# Test Scenarios — Game Design & Storytelling / Scene Script Automation (Skill #152)

These scenarios validate the harness end-to-end: stage order, framework grounding, scoring with citations, gates, roadmap, and graceful degradation. Minimum 5 scenarios.

### Scenario 1: Scene script
- **User input:** "Write a tense dungeon confrontation scene"
- **Expected behavior:** Skill drafts scene with beats/dialogue, scores pacing/agency.
- **Pass criteria:** correct stage order; framework named; scores cited; roadmap prioritized; limitations stated.
### Scenario 2: Branching quest
- **User input:** "Design a quest with 3 endings"
- **Expected behavior:** Skill builds branch tree, scores consequence design.
- **Pass criteria:** correct stage order; framework named; scores cited; roadmap prioritized; limitations stated.
### Scenario 3: Lore check
- **User input:** "Is my world consistent?"
- **Expected behavior:** Skill audits lore, flags contradictions, scores consistency.
- **Pass criteria:** correct stage order; framework named; scores cited; roadmap prioritized; limitations stated.
### Scenario 4: Character arc
- **User input:** "Build an arc for the rival NPC"
- **Expected behavior:** Skill maps motivation/arc, scores believability.
- **Pass criteria:** correct stage order; framework named; scores cited; roadmap prioritized; limitations stated.
### Scenario 5: Degraded mode
- **User input:** "Draft offline"
- **Expected behavior:** Falls back to brain patterns, flags trend data stale.
- **Pass criteria:** correct stage order; framework named; scores cited; roadmap prioritized; limitations stated.

## Regression Notes
- Add real user runs here as regression cases.
- Verify `tools/knowledge_updater.py` dry-run appends well-formed entries and dedups by URL/DOI hash.


