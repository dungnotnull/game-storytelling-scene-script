# PROJECT-detail.md — Game Design & Storytelling / Scene Script Automation (Skill #152)

## Executive Summary
Generates and evaluates game narrative and detailed scene scripts grounded in world-building theory and player-engagement design. This skill is a full Claude harness in the **design-creative-media** cluster. It runs a research-first, framework-grounded workflow that scores the subject against named world-renowned methodologies and returns a prioritized improvement roadmap, while continuously updating its knowledge base.

## Problem Statement
Game narratives fail when world-building is inconsistent, player agency is illusory, or pacing collapses. This skill drafts and scores scene scripts and branching narratives against established storytelling and game-design theory.

## Target Users & Use Cases
Practitioners, reviewers, and decision-makers who need an expert-grade, evidence-based assessment in this domain. Trigger examples:
1. **Scene script** — User: "Write a tense dungeon confrontation scene" -> Skill drafts scene with beats/dialogue, scores pacing/agency.
2. **Branching quest** — User: "Design a quest with 3 endings" -> Skill builds branch tree, scores consequence design.
3. **Lore check** — User: "Is my world consistent?" -> Skill audits lore, flags contradictions, scores consistency.
4. **Character arc** — User: "Build an arc for the rival NPC" -> Skill maps motivation/arc, scores believability.
5. **Degraded mode** — User: "Draft offline" -> Falls back to brain patterns, flags trend data stale.

## Harness Architecture
```
/game-storytelling-scene-script (main.md)
   ├── sub-intake .................... Intake & Context Gathering
   ├── sub-framework-selector ........ Evaluation Framework Selector
   ├── sub-scoring-engine ............ Scoring Engine
   ├── sub-improvement-roadmap ....... Improvement Roadmap
   ├── [research] WebSearch/WebFetch + SECOND-KNOWLEDGE-BRAIN
   ├── [challenge] devil's-advocate assumption review
   └── synthesize ................... professional deliverable + quality gates
```

## Full Sub-Skill Catalog
### sub-intake — Intake & Context Gathering
- **Purpose:** Collect the structured inputs, scope, and goals needed to run the analysis; ask clarifying questions when key facts are missing.
- **Inputs:** case context from prior stage.
- **Outputs:** structured result passed to the next stage.
- **Tools:** Read, WebSearch/WebFetch (as needed).
- **Quality gate:** output is complete, evidence-cited, and consistent with frameworks before proceeding.
### sub-framework-selector — Evaluation Framework Selector
- **Purpose:** Pick the most appropriate named world-renowned framework(s) for the case and justify the choice.
- **Inputs:** case context from prior stage.
- **Outputs:** structured result passed to the next stage.
- **Tools:** Read, WebSearch/WebFetch (as needed).
- **Quality gate:** output is complete, evidence-cited, and consistent with frameworks before proceeding.
### sub-scoring-engine — Scoring Engine
- **Purpose:** Apply the multi-dimensional rubric to produce weighted scores with evidence citations for each dimension.
- **Inputs:** case context from prior stage.
- **Outputs:** structured result passed to the next stage.
- **Tools:** Read, WebSearch/WebFetch (as needed).
- **Quality gate:** output is complete, evidence-cited, and consistent with frameworks before proceeding.
### sub-improvement-roadmap — Improvement Roadmap
- **Purpose:** Generate a prioritized, effort/impact-ranked set of recommendations traceable to the scored findings.
- **Inputs:** case context from prior stage.
- **Outputs:** structured result passed to the next stage.
- **Tools:** Read, WebSearch/WebFetch (as needed).
- **Quality gate:** output is complete, evidence-cited, and consistent with frameworks before proceeding.

## Evaluation Frameworks (World-Renowned, Citable)
| Framework / Standard | Role in this skill |
|---|---|
| Hero's Journey (Campbell) & Three-Act | Macro narrative structure. |
| Save the Cat beat sheet | Scene-level pacing beats. |
| MDA framework (Mechanics-Dynamics-Aesthetics) | Ties narrative to gameplay feel. |
| Environmental & embedded storytelling | World-building delivered through space and objects. |
| Freytag's pyramid | Dramatic tension curve per scene/arc. |

## Scoring Model
| Dimension | Weight | What is assessed |
|---|---|---|
| Narrative structure & arc | 25% | coherent macro structure and dramatic curve |
| Character & motivation | 20% | believable arcs, stakes, agency |
| World-building consistency | 20% | internal lore/rules coherence |
| Player agency & branching | 20% | meaningful choices, consequence design |
| Pacing & scene craft | 15% | beat-level pacing, dialogue, show-don't-tell |
Each dimension is scored 0-100 with cited evidence; the weighted total yields an overall grade (A: 90+, B: 75-89, C: 60-74, D: <60).

## Skill File Format Specification
- Frontmatter: `name`, `description`.
- Required sections: Role & Persona, Workflow (Harness Flow), Sub-skills Available, Tools, Output Format, Quality Gates.

## E2E Execution Flow
1. Parse user request; if inputs are insufficient, `sub-intake` asks targeted questions.

3. `sub-framework-selector` picks framework(s) and justifies the choice.
4. Research stage gathers highest-tier evidence (see evidence hierarchy); degrade gracefully to SECOND-KNOWLEDGE-BRAIN if offline.
5. `sub-scoring-engine` scores each dimension with citations.
6. Challenge stage stress-tests conclusions.

8. `sub-improvement-roadmap` produces ranked actions.
9. Synthesize deliverable; run Quality Gates; present.

**Error handling:** missing inputs -> ask; conflicting evidence -> present both and grade certainty; tool failure -> fallback + explicit limitation notice.

## SECOND-KNOWLEDGE-BRAIN Integration
- Sources: https://www.gamedeveloper.com, https://www.gdcvault.com, https://www.reddit.com/r/gamedesign, https://www.gamesindustry.biz
- ArXiv categories: cs.HC
- Crawl queries: game narrative design world-building; branching narrative player agency consequence; environmental storytelling game design; game writing dialogue best practices
- Append format: dated entries with Title, Authors, Year, Venue, DOI/URL, key finding, relevance.

## Supporting Tools Spec
`tools/knowledge_updater.py`: inputs = source list + queries; outputs = appended SECOND-KNOWLEDGE-BRAIN entries; schedule = weekly cron; dedup by URL/DOI hash.

## Quality Gates (must all pass before final output)
- Every score cites at least one source or the chosen framework.
- Challenge stage completed; key assumptions tested.
- Roadmap items are prioritized by effort and impact and traceable to findings.
- Limitations and evidence certainty are stated explicitly.

## Test Scenarios
1. **Scene script** — User: "Write a tense dungeon confrontation scene" -> Skill drafts scene with beats/dialogue, scores pacing/agency.
2. **Branching quest** — User: "Design a quest with 3 endings" -> Skill builds branch tree, scores consequence design.
3. **Lore check** — User: "Is my world consistent?" -> Skill audits lore, flags contradictions, scores consistency.
4. **Character arc** — User: "Build an arc for the rival NPC" -> Skill maps motivation/arc, scores believability.
5. **Degraded mode** — User: "Draft offline" -> Falls back to brain patterns, flags trend data stale.

## Key Design Decisions
1. Framework-grounded scoring (no ad-hoc criteria).
2. Research-first with graceful degradation to the local knowledge brain.
3. Mandatory challenge stage to counter confirmation bias.
4. standard quality gates enforced before delivery.
5. Self-improving knowledge base via weekly crawl.
