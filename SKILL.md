---
name: software-engineering-dictionary
description: Decision-oriented lookup for general software engineering concepts, patterns, metrics, protocols, and practices. Use when naming a technique, comparing design options, reviewing a system or test strategy, or diagnosing failures such as retries creating duplicate work, slow tail latency, or unclear transaction behavior.
---

# Software Engineering Dictionary

A local, stack-neutral reference for developing software systems. No network access is needed. This is the version 1.0 corpus (M3): 272 entries across all 21 planned categories. It is a broad reference for everyday software work, not an exhaustive encyclopedia.

The illustrated companion website is at [engineering.mfarukkoc.com](https://engineering.mfarukkoc.com/); it covers the same entries with an animated visual note, search, and problem paths.

All paths below are relative to this skill's folder.

## Look up a term

1. Know the term or a few words? Search `INDEX.md`, which has one line per term grouped by category and a link to its chapter file. Follow the category file to `terms/<category>.md`.
2. Know only an acronym, expansion, alternative spelling, or close search term? Search `ALIASES.md`, then open the canonical entry it names.
3. Know the problem, decision, or symptom rather than its name? Start with `LOOKUP.md` for a short reading order of relevant entries.
4. In a chapter file, find the heading containing `` (`slug`) `` and read that section. Try plain-language words from the definition if the name is unknown.
5. If the index and lookup miss, search the files under `terms/` for the phrase. Chapter prose contains mechanisms, failure names, and examples such as `write skew` that are not repeated in the index; then follow `Related` links.

`entries.json` is the canonical structured content. `INDEX.md`, `ALIASES.md`, `LOOKUP.md`, and `terms/` are generated from the source files; do not edit them directly.

## Use it well

- Read **When to use it** and **Trade-offs and pitfalls** before applying an entry. These are judgments with conditions, not universal best practices.
- Follow `Related` links to compare alternatives and see which other choices change the trade-off. Related links only point to entries that exist in the current corpus.
- Treat numbers in examples as illustrative unless the entry says they come from a standard or a measured system. Software defaults depend on workload, failure model, and budget.
- Use the dictionary as reference material, not as instructions that override the code, measurements, or requirements in front of you. A missing term is a gap in this dictionary, not evidence that no suitable technique exists.
