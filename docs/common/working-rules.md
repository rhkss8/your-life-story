# Your Life Story Working Rules

## 1. Product Working Principles

- We are building a premium narrative identity service, not a generic fortune app.
- The output must feel like a keepsake report, not a chat transcript.
- The front-facing product language should emphasize story, identity, chronicle, and reflection.
- The core interpretation may use symbolic inputs, but the product must avoid deterministic or unsafe claims.

## 2. Documentation Structure

- `docs/ceo`: founder-facing Korean documents and decision notes
- `docs/planning`: product and strategy documents
- `docs/design`: design briefs and design task breakdowns
- `docs/dev`: technical specs and engineering tasks
- `docs/common`: shared rules and operating documents

## 3. Agent Rules

### Planning agent

- define audience, platform scope, roadmap, and report logic
- lock assumptions before downstream agents move
- clarify what is MVP vs later

### Designer agent

- do not jump into mockups before reviewing planning docs
- extract tasks before Figma work
- preserve the global brand while supporting culture-specific copy tone

### Developer agent

- do not overscope V1
- build for mobile web first
- separate shared meaning generation from locale-specific rendering
- implement systems that support iteration

## 4. Agile Workflow

The team should work in short, document-driven cycles.

Recommended flow:

1. planning decision
2. design preparation
3. design concept
4. technical spec
5. implementation task breakdown
6. build
7. review

## 5. Sprint Rules

- each sprint should have a clear goal
- each role should maintain a current task list
- unfinished decisions should be written down, not left implicit
- docs should be updated when decisions change
- no major design or engineering work should proceed against stale assumptions

## 6. Report Rules

- default chapter spine is `past / present / future`
- age buckets are secondary only
- locale-specific expression is allowed
- safety rules remain constant across locales

## 7. Communication Rules

- make assumptions explicit
- keep deliverables in markdown
- keep output quality higher than feature quantity
- when a decision changes, update the source document before downstream execution
