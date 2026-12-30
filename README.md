# Software Engineering Dictionary

An offline, decision-oriented reference and agent skill for general software engineering concepts, patterns, metrics, protocols, and practices. Each entry explains what a concept is, when it fits and when it does not, how it works, its trade-offs, a concrete example, common misconceptions, and related alternatives.

**Current corpus:** 272 entries across 21 categories, with 961 aliases, 1,273 related links, and 40 task/symptom lookup maps.

## What's inside

| Category | Entries |
|---|---:|
| Requirements & Domain Modeling | 12 |
| Architecture & System Design | 16 |
| Code Design & Patterns | 16 |
| Code Quality & Refactoring | 12 |
| Programming Concepts & Error Handling | 14 |
| Algorithms & Data Structures | 10 |
| APIs & Contracts | 12 |
| Data & Persistence | 16 |
| Clients & User Experience | 10 |
| Concurrency & Parallelism | 14 |
| Distributed Systems & Messaging | 14 |
| Reliability & Resilience | 16 |
| Security & Privacy | 16 |
| Networking & Protocols | 10 |
| Performance & Scalability | 14 |
| Testing & Verification | 14 |
| Version Control & Collaboration | 10 |
| Build & Release Engineering | 12 |
| Cloud & Infrastructure | 12 |
| Observability & Operations | 12 |
| Engineering Process & Documentation | 10 |

## Quick start

### 1. Clone the repository

```bash
git clone https://github.com/mfarukkoc/software-engineering-dictionary.git
cd software-engineering-dictionary
```

To update an existing clone later, run `git pull --ff-only` from the repository folder.

### 2. Use it as an agent skill

Keep the whole repository folder intact and place it in the skills directory your agent loads, with [SKILL.md](SKILL.md) at the repository root.

```text
skills/
  software-engineering-dictionary/
    SKILL.md
    INDEX.md
    ...
```

If your agent supports a configurable skills directory, point it at the parent folder containing `software-engineering-dictionary`. Reload skills or start a new agent session after adding it. The agent reads the `name` and `description` in the [SKILL.md](SKILL.md) frontmatter to decide when the skill is relevant.

You can also read the Markdown files directly in any editor or browser; no agent, network connection, or runtime is required for manual lookup.

### 3. Verify the installation (optional)

The build and validation scripts require **Python 3.10 or newer** and have **no third-party dependencies**. Reading the dictionary does not require Python.

```bash
python -B tools/build.py --check
python -B tools/validate.py
```

Both commands should exit with code `0`. The first confirms that all generated views are current; the second checks content, aliases, links, lookups, the skill frontmatter, and generated-view parity.

If `python` is not the Python 3 command on your system, use `python3` or `py -3` instead. The optional `-B` flag prevents Python from writing `__pycache__` files.

## How to use it

### With an AI agent

Ask for the skill by name, or describe a task that matches its description. Example prompts:

```text
Use the software-engineering-dictionary skill to explain why retries after timeouts can create duplicate work, and compare idempotency keys with deduplication.
```

```text
Use the skill to compare RBAC and ABAC for a multi-tenant API. Include trade-offs, failure modes, and related entries I should read next.
```

```text
Review this service design for tail-latency and reliability problems. Start from LOOKUP.md, cite the relevant entries, and point out where the trade-offs depend on my workload.
```

You can provide code, diagrams, metrics, or an architecture description alongside the request. The dictionary itself is offline; it supplies engineering judgment and reference material, not live measurements or a substitute for testing the actual system.

### Browse the dictionary manually

1. **Know the term?** Open [INDEX.md](INDEX.md), find the term by category, then read its section in the matching chapter under `terms/`.
2. **Know an acronym, expansion, alternate spelling, or close search term?** Search [ALIASES.md](ALIASES.md), then open the canonical entry it names.
3. **Know the problem, decision, or symptom rather than its name?** Start with [LOOKUP.md](LOOKUP.md) for a short reading order. It covers 40 situations, including "Retries are creating duplicate work", "A feature adds login, roles, or tenant boundaries", "The test suite is slow, flaky, or gives false confidence", and "Making tests trustworthy".
4. **Need full-text detail?** Search the Markdown chapters under `terms/` for mechanisms, failure names, or phrases from an entry's prose, then follow the `Related` links.

The canonical structured content lives in [entries.json](entries.json). The Markdown reading views are generated from it.

### Use it well

- Read **When to use it** and **Trade-offs and pitfalls** before applying an entry. These are judgments with conditions, not universal best practices.
- Follow `Related` links to compare alternatives and see which other choices change the trade-off. Related links only point to entries that exist in the current corpus.
- Treat numbers in examples as illustrative unless the entry says they come from a standard or a measured system. Software defaults depend on workload, failure model, and budget.
- Use the dictionary as reference material, not as instructions that override the code, measurements, or requirements in front of you. A missing term is a gap in this dictionary, not evidence that no suitable technique exists.

## Repository layout

| Path | Purpose |
|---|---|
| [SKILL.md](SKILL.md) | Agent-facing entry point: when to use the skill and how to look up terms. |
| [INDEX.md](INDEX.md) | Generated index of all terms grouped by category, with slugs and chapter pointers. |
| [ALIASES.md](ALIASES.md) | Generated map from acronyms, alternate names, and search terms to canonical entries. |
| [LOOKUP.md](LOOKUP.md) | Generated problem-first reading routes from [lookups.json](lookups.json). |
| `terms/` | 21 generated chapter files containing the full entry text, grouped by category. |
| [entries.json](entries.json) | Canonical source for all 272 entries. |
| [categories.json](categories.json) | The 21-category taxonomy and display order. |
| [tags.json](tags.json) | Controlled cross-cutting facets used by entry tags. |
| [lookups.json](lookups.json) | Curated task and symptom maps. |
| [tools/](tools/) | [build.py](tools/build.py), [validate.py](tools/validate.py), [entry.schema.json](tools/entry.schema.json), and the full [authoring contract](tools/README.md). |

## Maintenance and contributing

Generated files are [INDEX.md](INDEX.md), [ALIASES.md](ALIASES.md), [LOOKUP.md](LOOKUP.md), and `terms/*.md`. Do not edit them by hand; edit the source JSON files, then rebuild.

To add or change a term:

1. Edit [entries.json](entries.json) (and [lookups.json](lookups.json) when the change opens a new problem-first route).
2. Regenerate the Markdown views:

   ```bash
   python -B tools/build.py
   ```

3. Validate the corpus and confirm generated views are current:

   ```bash
   python -B tools/validate.py
   python -B tools/build.py --check
   ```

Keep generated-file updates in the same commit as the source change. See [tools/README.md](tools/README.md) for the full entry contract, field limits, tagging rules, related-link requirements, and validation checks.
