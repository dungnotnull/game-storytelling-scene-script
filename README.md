# Game Storytelling & Scene Script Automation

**A research-first, framework-grounded AI skill for generating and evaluating game narrative and detailed scene scripts.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Phase: Production Ready](https://img.shields.io/badge/Phase-Production%20Ready-green.svg)](https://github.com/dungnotnull/game-storytelling-scene-script)
[![Skill #152](https://img.shields.io/badge/Skill-%23152-orange.svg)](https://github.com/dungnotnull/game-storytelling-scene-script)

## Overview

This skill transforms how game narratives are written and evaluated. It combines world-renowned storytelling frameworks with game design theory to produce professional, actionable analysis of game narratives, scene scripts, and branching stories. Every recommendation is grounded in established theory and backed by evidence—no ad-hoc opinions, no vague feedback.

**Perfect for:** Game writers, narrative designers, indie developers, and anyone who crafts interactive stories.

## What It Does

This skill analyzes and improves game narratives across five dimensions:

| Dimension | What It Evaluates |
|-----------|-------------------|
| **Narrative Structure & Arc** | Coherent macro structure and dramatic curve |
| **Character & Motivation** | Believable arcs, stakes, and agency |
| **World-Building Consistency** | Internal lore and rules coherence |
| **Player Agency & Branching** | Meaningful choices and consequence design |
| **Pacing & Scene Craft** | Beat-level pacing, dialogue, and show-don't-tell |

## Core Features

### Research-First Analysis
- Gathers evidence from authoritative sources (ArXiv, GDCVault, GameDeveloper.com)
- Grounds every assessment in world-renowned frameworks
- Gracefully degrades to internal knowledge base when offline

### Framework-Grounded Evaluation
Uses established frameworks recognized across the industry:

- **Hero's Journey (Campbell) & Three-Act Structure** — Macro narrative architecture
- **Save the Cat Beat Sheet** — Scene-level pacing and dramatic moments
- **MDA Framework** — How mechanics create aesthetic experiences
- **Environmental Storytelling** — World-building through space and objects
- **Freytag's Pyramid** — Dramatic tension and curve analysis

### Actionable Improvement Roadmap
- Prioritized recommendations ranked by effort vs. impact
- Concrete implementation guidance for each suggestion
- Traceability from findings to specific recommendations
- Resource requirements and dependency mapping

### Production-Ready Deliverables
- Professional-grade analysis reports
- Multi-dimensional scoring with letter grades (A-D)
- Evidence citations for every assessment
- Quality gates that ensure reliable outputs

## How It Works

The skill follows a rigorous 7-stage workflow:

1. **Intake** — Gathers complete context (work type, characters, setting, goals)
2. **Framework Selection** — Chooses the minimum set of frameworks needed
3. **Research** — Gathers latest evidence from authoritative sources
4. **Scoring** — Evaluates each dimension with cited evidence
5. **Challenge** — Devil's advocate review to test assumptions
6. **Roadmap** — Generates prioritized, traceable recommendations
7. **Synthesis** — Assembles professional report with quality gates

## Use Cases

### Scene Script Analysis
Input: "Write a tense dungeon confrontation scene"
Output: Full scene with beats/dialogue, scored for pacing and player agency, with improvement roadmap

### Branching Narrative Design
Input: "Design a quest with 3 endings"
Output: Branch structure with consequence analysis, agency scoring, and architectural recommendations

### World Consistency Audit
Input: "Is my world consistent?"
Output: Comprehensive audit flagging contradictions, scoring internal coherence, prioritized fixes

### Character Development
Input: "Build an arc for the rival NPC"
Output: Character motivation analysis, believability scoring, arc development roadmap

### Degraded Mode Operation
Input: "Draft offline" (no internet access)
Output: Falls back to internal knowledge base, flags limitations, still delivers actionable analysis

## Installation

### Prerequisites
- Python 3.8 or higher
- Git

### Setup

1. Clone the repository:
```bash
git clone https://github.com/dungnotnull/game-storytelling-scene-script.git
cd game-storytelling-scene-script
```

2. Install dependencies (optional, for knowledge updates):
```bash
pip install crawl4ai beautifulsoup4 requests
```

3. Verify installation:
```bash
python tools/knowledge_updater.py --help
```

## Project Structure

```
game-storytelling-scene-script/
├── README.md                          # This file
├── CLAUDE.md                          # Skill metadata and cluster integration
├── PROJECT-detail.md                  # Complete technical specification
├── PROJECT-DEVELOPMENT-PHASE-TRACKING.md  # Development roadmap and status
├── SECOND-KNOWLEDGE-BRAIN.md          # Self-improving knowledge base
├── skills/
│   ├── main.md                        # Main harness and workflow orchestration
│   ├── sub-intake.md                  # Intake & context gathering sub-skill
│   ├── sub-framework-selector.md      # Framework selection sub-skill
│   ├── sub-scoring-engine.md          # Multi-dimensional scoring sub-skill
│   └── sub-improvement-roadmap.md     # Improvement roadmap sub-skill
├── tools/
│   └── knowledge_updater.py           # Knowledge base maintenance pipeline
└── tests/
    └── test-scenarios.md              # Comprehensive test scenarios
```

## Usage

### Basic Usage

This skill is designed to be invoked through AI assistants that support skill-based workflows. When integrated:

1. Provide your narrative work (scene script, quest outline, world documentation, etc.)
2. Specify your goals (improve pacing, check consistency, design branching, etc.)
3. Receive a comprehensive analysis with prioritized improvements

### Knowledge Base Updates

To keep the skill's knowledge current with the latest research:

```bash
# Run weekly to fetch latest papers and industry insights
python tools/knowledge_updater.py
```

The knowledge updater:
- Crawls ArXiv (cs.HC category) for relevant research
- Fetches content from authoritative game industry sources
- Deduplicates existing entries
- Appends new findings with relevance scoring

### Running Test Scenarios

Verify the skill works correctly:

```bash
# Review the test scenarios in tests/test-scenarios.md
# Each scenario covers a different use case and edge condition
```

## Development Status

**Current Version:** 1.0 (Production Ready)

**Completed Phases:**
- ✅ Phase 0: Research & Skill Architecture
- ✅ Phase 1: Core Sub-Skills Implementation
- ✅ Phase 2: Main Harness & Quality Gates
- ✅ Phase 3: Knowledge Pipeline & Self-Improvement
- ✅ Phase 4: Testing & Validation
- ✅ Phase 5: Integration & Cross-Skill Wiring

**Production Readiness:**
- Code: 100% production-ready, no placeholders
- Documentation: Complete and opensource-ready
- Testing: Comprehensive scenarios defined
- Knowledge Base: Seeded with 15 foundational citations
- Integration: Full cluster alignment documented

## Contributing

Contributions are welcome! Areas for future enhancement:

1. **Additional Work Types**: Extend intake for new narrative forms (visual novels, interactive fiction, etc.)
2. **Extended Frameworks**: Add new evaluation frameworks to the candidate set
3. **Custom Dimensions**: Add specialized scoring dimensions (accessibility, localization-readiness, etc.)
4. **Regression Cases**: Add real user runs to the test scenarios
5. **Knowledge Expansion**: Identify and add new authoritative sources

## Citation

If you use this skill in your work, please cite:

```bibtex
@software{game_storytelling_scene_script,
  title = {Game Storytelling & Scene Script Automation},
  author = {Dung Nguyen},
  year = {2026},
  url = {https://github.com/dungnotnull/game-storytelling-scene-script},
  version = {1.0}
}
```

## Acknowledgments

Built upon established frameworks and research:
- Joseph Campbell's Hero's Journey
- Blake Snyder's Save the Cat beat sheet
- Hunicke, LeBlanc & Zubek's MDA Framework
- Gustav Freytag's dramatic structure
- Environmental storytelling principles from Henry Jenkins and others

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Star History

If you find this skill useful, please consider giving it a star!

[![Star History Chart](https://api.star-history.com/svg?repos=dungnotnull/game-storytelling-scene-script&type=Date)](https://star-history.com/#dungnotnull/game-storytelling-scene-script&Date)

---

**Made with ❤️ for the game development community**

For questions, issues, or discussions, please visit the [GitHub Issues](https://github.com/dungnotnull/game-storytelling-scene-script/issues) page.
