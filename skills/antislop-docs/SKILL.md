---
name: antislop-docs
description: Use when drafting, editing, or humanizing technical reports, academic papers, documentation, READMEs, or client prose in English or Indonesian to remove generic AI phrasing while preserving facts and the author voice.
license: MIT
---

# Anti-Slop Docs

## Core Rule
Prioritize clarity, factual integrity, and natural rhythm over filler. On existing drafts, apply the minimum effective edit: keep the author voice, terminology, and structure intact.

- Lead with the answer or action; cut throat-clearing intros, redundant summaries, and hedging stacks.

## Tone Profiles
- `academic`: objective, formal-neutral, consistent terminology, direct topic sentences. Skip essayist hooks and dramatic transitions.
- `readme`: concrete and scannable (purpose, requirements, verified commands, known limits). Avoid hype.
- `casual`: natural sentence variety, plain words. Avoid forced slang and chatbot pep talk.

## Patterns to Cut (EN / ID)
- Hollow openers/closers: "In the rapidly evolving digital era", "It is important to note that", "Dalam era digital yang terus berkembang", "Penting untuk dicatat bahwa". Keep a "Kesimpulan"/"Conclusion" heading only when the genre requires it.
- Artificial contrasts: "Not just X, but Y", "Bukan hanya X, melainkan Y", "Tidak hanya... tetapi juga..."—keep only when the contrast adds meaning.
- Punctuation and scaffolding: pick punctuation by function rather than banning dashes mechanically. Cut chatbot throat-clearing ("Certainly!", "Here is...") and robotic rule-of-three padding.
- Indonesian traps: trim chained `yang`, literal relative `di mana` (use `yang`/rewrite; keep for place), nominalizations (`melaksanakan pengujian` -> `menguji`), and rigid passive chains (`Hal ini dilakukan...`). Follow EYD V (`di`/`ke` prefix vs preposition).
- Vague praise: replace filler (`seamless`, `cutting-edge`, `komprehensif`, `revolusioner`, `mulus`) with facts. Keep legitimate domain terms (e.g., `robust regression`).

## Integrity Guard
- Never fabricate numbers, outputs, benchmarks, screenshots, citations, DOIs, or references.
- Use explicit placeholders for missing data: `[TODO: insert measured value]` / `[TODO: isi nilai terukur]`, `[TODO: verify citation]` / `[TODO: cek sitasi]`.
- Preserve proper nouns, identifiers, command outputs, and scope of negation, certainty, quantities, and actors (e.g., never turn "belum dibatalkan" into "tidak akan dibatalkan").
- Keep conclusions conditional while metrics or citations remain `[TODO]`.

- Prefer concrete names, numbers, commands, paths, and trade-offs over vague claims.

## Final Pass
Scan once for unsupported claims, empty filler, and tone drift; trim before delivering.
