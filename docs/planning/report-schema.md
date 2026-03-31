# Your Life Story Report Schema

## 1. Purpose

This document defines the standard structure of the generated report so product, prompt, design, and engineering can align on one output format.

The high-level chapter logic should follow the guidance in `docs/planning/chapter-framework.md`, with `past / present / future` as the default emotional spine.

## 2. Output Object

Each report should be composed from the following blocks:

1. `cover`
2. `opening_summary`
3. `origins`
4. `character_profile`
5. `path_so_far`
6. `current_chapter`
7. `future_arcs`
8. `relationships`
9. `work_and_ambition`
10. `signature_lines`
11. `closing_note`

## 3. Section Definitions

### cover

- title
- subtitle
- optional chapter label
- one standout quote

### opening_summary

- 1 short paragraph
- defines emotional tone, central contradiction, and overall energy

### origins

- early tendencies
- inherited atmosphere
- beginning-of-life narrative pattern

### character_profile

- strengths
- vulnerabilities
- social presence
- emotional posture
- internal conflict

### path_so_far

- should align with the global `past` frame
- repeated patterns
- inferred turning points
- abandoned or unresolved themes

### current_chapter

- should align with the global `present` frame
- present tension
- what is emerging
- what feels blocked
- why this chapter matters

### future_arcs

- should align with the global `future` frame
- 2 to 3 possible paths
- framed as possibilities, not certainties
- each path should have a title and short explanation

### relationships

- bonding style
- distance pattern
- attraction pattern
- misunderstanding pattern

### work_and_ambition

- craft style
- ambition pattern
- leadership or contribution style
- momentum cycle

### signature_lines

- 3 to 5 short lines
- highly quotable
- emotionally vivid
- optimized for card visuals

### closing_note

- warm ending
- reflective
- open-ended

## 4. Length Guidance

- full report target: 900 to 1600 words
- each body section: 80 to 180 words
- opening summary: 60 to 120 words
- signature lines: 12 to 24 words each

## 5. Tone Rules

- elegant and literary
- specific without pretending certainty
- emotionally resonant but not melodramatic
- reflective rather than instructional

## 6. Safety Rules

- no direct prediction of death, disease, crime, catastrophe
- no guaranteed outcomes
- no prescriptive life advice framed as necessity
- no shaming language

## 7. Visual Mapping

- `cover` maps to full-bleed hero
- `opening_summary` maps to editorial intro block
- `future_arcs` maps to card trio or branching chapter layout
- `signature_lines` maps to social share cards

## 8. Engineering Notes

- sections should be generated separately but stitched into one coherent voice
- report should support both mobile-first reading and image-card extraction
- schema should allow optional omission of `relationships` or `work_and_ambition` if one is selected as a launch priority
