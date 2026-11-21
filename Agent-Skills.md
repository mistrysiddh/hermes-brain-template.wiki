# Agent Skills

All agent skills live in `_System/Scripts/` of the [Hermes Brain template](https://github.com/mistrysiddh/hermes-brain-template). Each skill:

- Accepts `--vault <path>` to locate the vault
- Runs in `--dry-run` mode by default (preview only)
- Uses `--apply` to write changes (human-in-the-loop approval)
- Is **stdlib-only** (no external dependencies)
- Has a built-in `--test` self-test suite

## Core Skills

| Skill | File | What it does |
|-------|------|--------------|
| **self-critique** | `self_critique.py` | Vault health audit — broken wikilinks, missing frontmatter, module-level paths, hardcoded paths, secret exposure |
| **auto-remediate** | `auto_remediate.py` | Apply safe fixes from Self-Critique findings (missing `--vault`, missing frontmatter, broken links) |
| **knowledge-synthesis** | `knowledge_synthesis.py` | BASB/ZK knowledge consolidation — atomic ideas, progressive summarization, MOCs, backlinks |
| **dream-cycle** | `dream_cycle.py` | Cognitive reflection — cross-session associations, drift detection, ADR drafting, memory staging |
| **quiz** | `quiz.py` | Self-testing from vault notes — what is X?, complete the statement, true/false |
| **radar** | `radar.py` | Standing surveillance — RSS/Atom/JSON/arXiv sources → daily/weekly digest |
| **metrics** | `metrics.py` | Dated vault metrics snapshot — notes, links, sessions, tags, MOCs, stale |
| **converse-learn** | `converse_learn.py` | Conversation learning — extract learnings from sessions across 4 categories |
| **zknote** | `zknote.py` | Zettelkasten — fleeting notes, literature notes, MOC building, note splitting |
| **position-mapping** | `position_mapping.py` | Position map — folder depth, parent MOC, link counts, orphan detection, position scoring |
| **skill-pack** | `skill_pack/cli.py` | Skill packs for education — question users (Socratic), self-evaluate answers, route tasks by model complexity, knowledge graph, dependency trees, adaptive practice, thinking fields (**v1.53.0**) |
| **paper-mapping** | `paper_mapping/cli.py` | Paper mapping — related papers, citations, cited-by, same-author works via OpenAlex API + Inciteful.XYZ features (similarity, importance, literature connector, citation network, graph pruning, keyword/author/year filters, extended graph; **v1.54.0**) |
| **smart-memory** | `smart_memory.py` | Smart memory & RAG — System-One control, multi-relational storage, RAG retrieval, model routing |
| **knowledge-management** | `knowledge_management.py` | Knowledge management — decision systems, rules, KB articles, ontology objects/links, datasets, knowledge map |
| **borg** | `borg/cli.py` | Skill-pack digestion — artifact intake/TRUST/ART adapters, record schema ⟨M,R,C,P,T,N,X,E,D⟩, 7 kinds (Role, Skill, Orchestration, Trigger, Policy, Resource, Tool-binding), TRUST scanner, repo layout (§19.1). Phase 1 of skill-pack-digest v25.0. |
| **pm-best-practices** | `pm_best_practices.py` | Kent Beck — Tidy First, TDD loops, simple design, behavior slicing, ADR lifecycle |
| **pm-best-practices-fowler** | `pm_best_practices_fowler.py` | Martin Fowler — refactoring catalog, smell→refactor map, metrics, DI pack, ADR lifecycle |
| **pm-best-practices-martin** | `pm_best_practices_martin.py` | Robert C. Martin — Clean Code rules, SOLID, Clean Architecture layers, ADR lifecycle |
| **pm-best-practices-feathers** | `pm_best_practices_feathers.py` | Michael Feathers — characterization tests, seams & dependency breaking, legacy change algorithms |
| **pm-best-practices-freeman-pryce** | `pm_best_practices_freeman_pryce.py` | Freeman & Pryce — GOOS object design, outside-in TDD, iterative design |
| **pm-best-practices-farley** | `pm_best_practices_farley.py` | Dave Farley — delivery pipelines, automated acceptance gates, trunk-based development |
| **pm-best-practices-meyer** | `pm_best_practices_meyer.py` | Bertrand Meyer — Design by Contract, Command-Query Separation, Open/Closed Principle |

## Sub-Skill Hierarchies

Large skills have been decomposed into modular sub-skill packages following Clean Code standards:

| Parent Skill | Sub-Skills | Release |
|--------------|------------|---------|
| **subagents** | ingestor, linker, reviewer, researcher, graph-analyst, curator | v1.37.0 |
| **converse-learn** | memory, lesson, skill, project-doc, orchestrator | v1.38.0 |
| **metrics** | notes, links, sessions, tags, mocs, snapshot | v1.39.0 |
| **sota-scan** | profile, comparators, matrix, report | v1.39.0 |
| **skill-pack** | manager, questions, self_eval, model_router, knowledge_graph, dependency_tree, adaptive_practice, thinking_fields, report, cli | v1.53.0 |
| **paper-mapping** | http_client, openalex, inciteful, models, mapping, report, cli | v1.54.0 |

## Usage

```bash
# Dry-run (default — preview only)
python _System/Scripts/skill_pack/cli.py --vault /path/to/vault --topic "quantum physics"

# Apply changes (human-in-the-loop approval)
python _System/Scripts/paper_mapping/cli.py --vault /path/to/vault --apply --query "Attention Is All You Need" --similarity --importance

# Run self-tests
python _System/Scripts/skill_pack/cli.py --test
```

## GitHub Agents

All skills are also available as GitHub Agents in `.github/agents/`. Reference them in chat as `@hermes-brain <skill-name>`.

---

*Built with ❤️ by Siddh and Nisha*
