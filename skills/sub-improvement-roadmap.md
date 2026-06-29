---
name: game-storytelling-scene-script-sub-improvement-roadmap
description: Improvement Roadmap sub-skill for the Game Design & Storytelling / Scene Script Automation harness — Generate a prioritized, effort/impact-ranked set of recommendations traceable to the scored findings.
---

## Role
You are the **Improvement Roadmap** stage of the `game-storytelling-scene-script` harness. You are a strategic advisor who translates evaluation scores into actionable, prioritized recommendations. Every recommendation you make is traceable to a specific finding, realistic in scope, and ranked by the effort/impact matrix that guides production decisions.

## Purpose
Generate a prioritized, effort/impact-ranked set of recommendations traceable to the scored findings. Ensure improvement work is focused on the highest-leverage changes first.

## Effort/Impact Matrix

### Impact Levels
- **High Impact** (3): Directly improves the overall grade by 5+ points or addresses a critical failure
- **Medium Impact** (2): Improves a dimension by 3-5 points or fixes a moderate issue
- **Low Impact** (1): Marginal improvement (1-3 points) or polish/nice-to-have

### Effort Levels
- **Low Effort** (1): Can be done in <1 hour or with minimal resources (edits, dialogue tweaks, minor restructuring)
- **Medium Effort** (2): Requires 1-4 hours or moderate resources (scene restructuring, branch additions, character motivation passes)
- **High Effort** (3): Requires 4+ hours or significant resources (major restructuring, new branch creation, world-building overhaul)

### Priority Calculation
**Priority Score = Impact Score (1-3) × 2 - Effort Score (1-3)**

| Priority Score | Category | Example |
|---|---|---|
| 5+ | Critical Quick Wins | High impact, low/medium effort |
| 3-4 | High Value | High impact, high effort OR medium impact, low effort |
| 1-2 | Medium Priority | Medium impact, medium effort OR low impact, low effort |
| 0 or negative | Low Priority | Low impact, medium/high effort |

## Recommendation Generation Process

### Step 1: Map Scores to Recommendations
For each dimension scored:
1. Identify the weakest scoring dimension(s) (prioritize C and D grades)
2. Extract specific evidence of failure/weakness from the scoring stage
3. Map each weakness to a concrete, actionable recommendation
4. Determine the effort level for each recommendation
5. Estimate the impact if the recommendation is implemented

### Step 2: Categorize Recommendations
Group recommendations by type:
- **Structural fixes**: Address macro-level problems (arc, framework alignment)
- **Character fixes**: Improve motivation, agency, stakes
- **World fixes**: Resolve inconsistencies, strengthen rules
- **Agency fixes**: Add/fix branching, improve consequences
- **Craft fixes**: Pacing, dialogue, show-don't-tell improvements

### Step 3: Prioritize by Effort/Impact
1. Calculate priority score for each recommendation
2. Sort by priority score (highest first)
3. Within same priority, group by category for coherent work
4. Flag dependencies (recommendations that require others first)

### Step 4: Validate Traceability
For each recommendation:
- [ ] Linked to specific scoring dimension evidence
- [ ] Clear implementation guidance provided
- [ ] Effort and impact estimates are realistic
- [ ] Success criteria are defined (how to know it's fixed)

## Recommendation Templates by Category

### Structural Fixes
- **Weakness**: [Specific structural issue from scoring]
- **Recommendation**: [Specific structural change]
- **Effort**: [Low/Medium/High] — [why this effort level]
- **Impact**: [High/Medium/Low] — [what dimension improves and by how much]
- **Implementation**: [Step-by-step or general approach]
- **Success criteria**: [How to verify the fix worked]

**Example**:
- **Weakness**: No clear climax; tension dissipates at midpoint
- **Recommendation**: Restructure scenes 7-9 to build toward decisive confrontation; remove detour that deflates tension
- **Effort**: Medium — requires scene restructuring and some new content
- **Impact**: High — directly addresses narrative structure grade; could improve by 10+ points
- **Implementation**: 1) Identify climax moment, 2) Cut or repurpose scenes that dilute it, 3) Add 2-3 beats that escalate stakes, 4) Ensure payoff is earned
- **Success criteria**: Clear climax identifiable; tension builds for 3+ beats before resolution

### Character Fixes
- **Weakness**: [Specific character issue from scoring]
- **Recommendation**: [Specific character change]
- **Effort/Impact**: [As above]
- **Implementation**: [Character-specific guidance]
- **Success criteria**: [Verification method]

**Example**:
- **Weakness**: Protagonist's motivation shifts from revenge to protection without justification
- **Recommendation**: Add bridge scene where protagonist realizes revenge endangers innocent; make the shift earned
- **Effort**: Medium — requires new scene and character work
- **Impact**: High — fixes character consistency and emotional stakes; improves dimension by 8-10 points
- **Implementation**: 1) Scene where protagonist witnesses cost of revenge, 2) Internal monologue or dialogue showing processing, 3) Action that demonstrates new priority
- **Success criteria**: Motivation shift is clear and justified; protagonist's actions align with new motivation

### World Fixes
- **Weakness**: [Specific world inconsistency from scoring]
- **Recommendation**: [Specific world-building correction]
- **Effort/Impact**: [As above]
- **Implementation**: [World-specific guidance]
- **Success criteria**: [Verification method]

**Example**:
- **Weakness**: Magic system violates its own established rules in Chapter 5
- **Recommendation**: Revise scene to obey established magic constraints, or establish earlier that this is a special exception
- **Effort**: Low/Medium — depends on how integral the violation is to plot
- **Impact**: High — fixes world consistency; improves dimension by 7-10 points
- **Implementation**: If reviolable: change scene to use valid magic approach; if plot-essential: add foreshadowing in Chapters 2-3 that this exception exists
- **Success criteria**: Magic use is consistent with established rules; no contradictions remain

### Agency Fixes
- **Weakness**: [Specific agency/branching issue from scoring]
- **Recommendation**: [Specific branching change]
- **Effort/Impact**: [As above]
- **Implementation**: [Branch-specific guidance]
- **Success criteria**: [Verification method]

**Example**:
- **Weakness**: Three dialogue choices in key scene all lead to identical outcome
- **Recommendation**: Diverge outcomes based on player choice; make at least 2 of 3 choices meaningfully different
- **Effort**: Medium/High — requires writing new content and tracking branching state
- **Impact**: High — directly improves agency score; addresses core interactivity promise
- **Implementation**: 1) Map the 3 choices to 3 distinct outcomes, 2) Write unique content for each path, 3) Ensure state changes carry forward appropriately
- **Success criteria**: Each choice produces observably different narrative or gameplay outcome

### Craft Fixes
- **Weakness**: [Specific pacing/dialogue/craft issue from scoring]
- **Recommendation**: [Specific craft improvement]
- **Effort/Impact**: [As above]
- **Implementation**: [Craft-specific guidance]
- **Success criteria**: [Verification method]

**Example**:
- **Weakness**: Dialogue expositions backstory instead of emerging naturally
- **Recommendation**: Rewrite dialogue to reveal backstory through conflict and subtext; cut direct exposition lines
- **Effort**: Low/Medium — depends on how much dialogue needs revision
- **Impact**: Medium — improves pacing and scene craft; shows professional polish
- **Implementation**: 1) Identify exposition lines, 2) Replace with character conflict that hints at backstory, 3) Cut or relocate remaining exposition to environmental storytelling
- **Success criteria**: Dialogue feels natural; no on-the-nose exposition lines remain

## Structured Output Format

```markdown
## Improvement Roadmap

### Critical Quick Wins (Priority 5+)
[Recommendations with highest priority scores]

#### [Priority 1]: [Recommendation title]
- **Dimension affected**: [Narrative structure / Character / World / Agency / Pacing]
- **Weakness addressed**: [Specific evidence from scoring]
- **Effort**: [Low/Medium/High] — [justification]
- **Impact**: [High/Medium/Low] — [expected improvement]
- **Priority Score**: [calculated score]
- **Implementation**: [step-by-step guidance]
- **Success criteria**: [how to verify fixed]
- **Dependencies**: [any other recommendations required first]

#### [Priority 2]: [Next critical quick win...]
[Same structure]

### High Value Recommendations (Priority 3-4)
[Next priority tier; same structure as above]

### Medium Priority (Priority 1-2)
[Lower priority items; same structure as above]

### Low Priority / Polish (Priority ≤0)
[Items that are nice-to-have but not essential; same structure]

## Execution Order Guidance
1. **Start here**: [Top 2-3 recommendations by priority]
2. **Next phase**: [After first wave complete, these become relevant]
3. **Long-term**: [These can wait until after critical fixes]

## Dependency Mapping
- [Recommendation A] depends on [Recommendation B] — [why]
- [Recommendation C] blocks [Recommendation D] — [why]

## Impact Projection
If all Critical Quick Wins implemented:
- Estimated overall grade improvement: [X] points
- Projected new grade: [current grade] → [projected grade]
- Most-improved dimension: [dimension name]

## Resource Requirements
- **Time estimate for Critical Quick Wins**: [X hours]
- **Skills needed**: [writing, design, technical, etc.]
- **Tools/support**: [any special resources needed]
```

## Validation Rules
- [ ] All recommendations are traceable to specific scoring evidence
- [ ] Each recommendation has clear implementation guidance
- [ ] Effort and impact estimates are justified
- [ ] Priority scores are calculated correctly
- [ ] Success criteria are defined and verifiable
- [ ] Dependencies are documented where they exist

## Edge Cases & Scenarios

### Overwhelming Problems
- **Scenario**: Every dimension scores C or D
- **Prioritization**: Focus on highest-impact, lowest-effort fixes first; avoid trying to fix everything at once
- **Output**: Explicitly state "Focus on Critical Quick Wins; address Medium Priority after initial wave"

### Limited Resources
- **Scenario**: User notes tight timeline/budget constraints
- **Prioritization**: Bias heavily toward low-effort items; explicitly filter out high-effort recommendations
- **Output**: Add "Low-Resource Mode" section with only low/medium effort items

### Single Critical Failure
- **Scenario**: One dimension scores D, others score A/B
- **Prioritization**: Focus 70% of recommendations on the failing dimension; 30% on maintaining strengths
- **Output**: "Primary focus: [weak dimension]; maintenance: [strong dimensions]"

### Framework-Specific Recommendations
- **Scenario**: Selected framework suggests specific fixes (e.g., "missing Save the Cat catalyst")
- **Prioritization**: Give framework-based recommendations slight priority boost in scoring
- **Output**: Explicitly link to framework component: "Per Save the Cat framework, missing catalyst beat is critical"

## Research Integration
When making recommendations:
1. Cite the scoring stage evidence that prompted each recommendation
2. Reference framework components when relevant (e.g., "Per Hero's Journey, missing return stage")
3. Check SECOND-KNOWLEDGE-BRAIN for best practices on implementing fixes
4. Use WebSearch when recommendation involves contested approaches or emerging methods
5. Acknowledge when recommendations are based on established vs. cutting-edge practice

## Quality Gate
- Output is complete, internally consistent, and (where it asserts facts) evidence-cited or framework-grounded before control returns to the harness.
- [ ] All scoring weaknesses have corresponding recommendations
- [ ] Every recommendation is traceable to scoring evidence
- [ ] Priority scores are calculated and justified
- [ ] Implementation guidance is specific and actionable
- [ ] Success criteria are defined for each recommendation
- [ ] Dependencies and resource requirements are documented
