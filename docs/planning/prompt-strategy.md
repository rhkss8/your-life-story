# Your Life Story Prompt Strategy

## 1. Objective

Generate reports that feel authored, premium, emotionally specific, and safe.

## 2. Core Prompt Architecture

The generation stack should be separated into layers:

1. input interpretation
2. narrative synthesis
3. locale and cultural expression mapping
4. section writing
5. quote extraction
6. safety and style pass

## 3. Input Interpretation Layer

Transform raw user input into structured internal signals:

- life tone
- emotional tension
- social style
- ambition pattern
- current chapter tension
- symbolic motifs

This layer should not produce user-facing text.

## 4. Narrative Synthesis Layer

Build an internal narrative frame from interpreted signals:

- central contradiction
- defining momentum
- recurring pattern
- present turning point
- 2 to 3 future possibilities

This layer creates coherence across sections.

## 5. Locale and Cultural Expression Layer

The service should adapt how it speaks by market or locale without changing the core meaning of the report.

This layer should govern:

- directness vs subtlety
- emotional intensity
- comfort with fate-like wording
- preferred self-discovery vocabulary
- symbolic density
- relationship emphasis

Recommended launch approach:

- one shared narrative engine
- one shared report schema
- multiple locale tone profiles

Suggested initial profiles:

- `global_en_us`
- `global_en_eu_neutral`
- `ko_kr`
- `ja_jp`

This is not ordinary translation. It is cultural expression design.

## 6. Section Writing Layer

Generate each report section with:

- a clear purpose
- section-specific tone constraints
- length limits
- consistency with the shared narrative frame

## 6. Style Requirements

- literary, not academic
- intimate, not invasive
- specific, not overly concrete
- restrained, not theatrical
- modern global English, not niche mystic jargon

Locale-specific versions may vary in emotional texture and metaphor density, but should preserve the same brand quality bar.

## 7. Safety Instructions

- treat all inferences as symbolic interpretation
- never present certainty about outcomes
- avoid medical, legal, criminal, or death claims
- avoid dependency language

Safety rules must remain stable across locales.

## 8. Prompt Components

Each prompt chain should reference:

- brand voice rules
- report schema
- section purpose
- user input summary
- internal narrative frame
- locale style guide
- safety constraints

## 9. Anti-Patterns

- generic personality filler
- repetitive sentence rhythm
- horoscope cliches
- dramatic claims with no grounding
- obvious AI phrasing like `based on your input`
- literal translation that ignores local emotional norms

## 10. Output Quality Checks

- does the report sound like a biography excerpt?
- does it contain a central contradiction?
- does each section feel distinct?
- is the future framed as possibilities?
- are there lines worth sharing?
- does the language fit the target locale's emotional expectations?

## 11. Implementation Guidance

- use structured generation instead of one giant prompt
- store reusable tone modules
- separate teaser generation from full report generation
- create a dedicated quote-card extraction pass
- separate internal meaning representation from locale-specific rendering
