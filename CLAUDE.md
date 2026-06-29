# CLAUDE.md — Game Design & Storytelling / Scene Script Automation (Skill #152)

**Slug:** `game-storytelling-scene-script`  •  **Cluster:** `design-creative-media`  •  **Source idea:** 152  •  **Phase:** Built (v1)

## Tagline
Generates and evaluates game narrative and detailed scene scripts grounded in world-building theory and player-engagement design.

## Problem This Skill Solves
Game narratives fail when world-building is inconsistent, player agency is illusory, or pacing collapses. This skill drafts and scores scene scripts and branching narratives against established storytelling and game-design theory.

## Harness Flow Summary
1. **Intake** (`sub-intake`) — gather structured inputs, scope, goals.

2. **Framework selection** (`sub-framework-selector`) — choose named world-renowned framework(s).
3. **Research** (WebSearch/WebFetch + SECOND-KNOWLEDGE-BRAIN) — gather highest-tier evidence.
4. **Scoring** (`sub-scoring-engine`) — multi-dimensional weighted scores with citations.
5. **Challenge** — devil's-advocate review of assumptions and weak evidence.

**Roadmap** (`sub-improvement-roadmap`) — prioritized effort/impact recommendations.
**Synthesize** — assemble the professional deliverable; pass Quality Gates.

## Gates
- No mandatory safety/compliance gate for this cluster, but the standard Quality Gates below still apply.

## Sub-skills
- `skills/sub-intake.md` — Intake & Context Gathering: Collect the structured inputs, scope, and goals needed to run the analysis; ask clarifying questions when key facts are missing.
- `skills/sub-framework-selector.md` — Evaluation Framework Selector: Pick the most appropriate named world-renowned framework(s) for the case and justify the choice.
- `skills/sub-scoring-engine.md` — Scoring Engine: Apply the multi-dimensional rubric to produce weighted scores with evidence citations for each dimension.
- `skills/sub-improvement-roadmap.md` — Improvement Roadmap: Generate a prioritized, effort/impact-ranked set of recommendations traceable to the scored findings.

## Tools Required
- `WebSearch`, `WebFetch` — live evidence and standards updates
- `Read`, `Write` — load knowledge base, emit deliverables
- `Bash` — run `tools/knowledge_updater.py`
- Skill tool — invoke sub-skills in sequence

## Knowledge Sources
- ArXiv: cs.HC
- Authoritative domain sources:
  - https://www.gamedeveloper.com
  - https://www.gdcvault.com
  - https://www.reddit.com/r/gamedesign
  - https://www.gamesindustry.biz
- Crawl queries: game narrative design world-building; branching narrative player agency consequence; environmental storytelling game design; game writing dialogue best practices

## Supporting Tools
- `tools/knowledge_updater.py` — crawl4ai pipeline that grows `SECOND-KNOWLEDGE-BRAIN.md` (weekly cron recommended).

## Active Development Tasks
- [x] Scaffold full deliverable set
- [x] Define 4 sub-skills with comprehensive implementation details
- [x] Expand SECOND-KNOWLEDGE-BRAIN with foundational research citations
- [x] Enhance main harness with detailed execution flow and error handling
- [x] Complete Phase 5 cross-skill integration documentation
- [ ] Expand SECOND-KNOWLEDGE-BRAIN with first live crawl (production deployment)
- [ ] Add regression cases from real user runs (production deployment)

## Phase 5: Integration & Cross-Skill Wiring

### Cluster Alignment (design-creative-media)
This skill is part of the `design-creative-media` cluster and shares the following integration patterns with sibling skills:

#### Reusable Sub-Skills
The following sub-skills are designed for reuse by other skills in the cluster:

1. **sub-intake.md** — Generic intake & context gathering pattern
   - Adaptable for any structured analysis workflow
   - Question flow templates can be customized per domain
   - Validation rules are domain-agnostic

2. **sub-framework-selector.md** — Framework selection methodology
   - Applicable to any domain with established evaluation frameworks
   - Minimum set principle and justification patterns are transferable
   - Coverage matrix approach works across domains

3. **sub-scoring-engine.md** — Multi-dimensional scoring rubric
   - Weighted scoring model is domain-agnostic
   - Evidence citation pattern is reusable
   - Grade calculation and band criteria are adaptable

4. **sub-improvement-roadmap.md** — Prioritization and recommendation engine
   - Effort/impact matrix is universally applicable
   - Priority calculation formula is transferable
   - Traceability requirements apply to any analysis

#### Cross-Skill Interfaces
For sibling skills that need to integrate with this skill:

**Input Contract**:
- Accepts structured context via the intake stage
- Supports custom work types beyond the 5 defined
- Allows framework pre-selection by calling skill
- Handles partial information with graceful assumption documentation

**Output Contract**:
- Provides professional report in standard format
- Exports structured data for further processing
- Supports summary-only mode for integration points
- Returns structured scores and recommendations in machine-readable format

#### Composition Patterns
This skill can be composed with other cluster skills for advanced workflows:

1. **Sequential Composition**: Use this skill's roadmap output as input to a design-implementation skill
2. **Parallel Composition**: Run multiple analysis types (narrative + visual + audio) for comprehensive review
3. **Hierarchical Composition**: Use this skill's scoring as input to a portfolio-level meta-analysis

#### Shared Resources
- `SECOND-KNOWLEDGE-BRAIN.md`: Domain knowledge base that can be extended for other creative skills
- `tools/knowledge_updater.py`: Generic crawl pipeline that can be adapted for other domains
- Quality Gates: Standard quality criteria applicable across the cluster

### Extension Points
Future skills in this cluster can extend this skill's patterns:

1. **Additional Work Types**: Add new intake question flows for specific narrative forms (interactive fiction, visual novels, etc.)
2. **Extended Frameworks**: Add new frameworks to the candidate set without modifying core logic
3. **Custom Dimensions**: Add scoring dimensions for specialized analysis (e.g., accessibility, localization-readiness)
4. **Integration Hooks**: Add callback points for pre/post processing by other skills

## Related Root Docs
- `PROJECT-detail.md` — full technical spec
- `PROJECT-DEVELOPMENT-PHASE-TRACKING.md` — phase roadmap
- `SECOND-KNOWLEDGE-BRAIN.md` — self-improving knowledge base
