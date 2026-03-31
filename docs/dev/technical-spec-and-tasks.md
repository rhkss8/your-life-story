# Developer Agent: Technical Spec And Task Breakdown

## 1. MVP Technical Direction

Recommended stack for MVP:

- frontend: `Next.js` with TypeScript
- styling: modern CSS with design tokens
- backend: Next.js server routes or a small service layer
- auth: optional for MVP, guest-first flow acceptable
- storage: cloud object storage for uploads
- database: PostgreSQL
- payments: Stripe
- AI orchestration: prompt pipeline with structured section generation

## 2. Product Requirements To Support

- mobile-first responsive web app
- optional portrait and palm image upload
- report generation with multi-section output
- locale-aware expression layer
- teaser and paid full-report flow
- quote-card extraction or rendering

## 3. Core System Modules

### Web app

- landing page
- onboarding flow
- report reading page
- paywall / checkout
- share surfaces

### Application backend

- report request creation
- upload handling
- generation job orchestration
- payment status handling
- report retrieval

### AI generation pipeline

- input normalization
- narrative frame generation
- locale expression mapping
- section-by-section writing
- safety pass
- quote-card extraction

## 4. Suggested Data Entities

- `user_session`
- `report_request`
- `uploaded_asset`
- `narrative_frame`
- `report_section`
- `payment_record`
- `locale_profile`

## 5. Non-Functional Priorities

- generation reliability
- readable structured outputs
- mobile performance
- upload stability
- observability for prompt failures

## 6. Development Task List

1. Set up web app foundation and routing
2. Implement onboarding flow and validation
3. Implement upload flow for portrait and palm image
4. Define report schema and storage model
5. Implement generation job pipeline
6. Implement locale profile configuration
7. Implement teaser/full report rendering
8. Integrate Stripe checkout
9. Implement quote-card rendering
10. Add analytics and error tracking

## 7. Open Technical Questions

- sync generation vs queued async job
- guest session vs account requirement
- image analysis in V1 vs image-as-context only
- PDF export in MVP or post-MVP
- whether quote cards are rendered server-side or client-side
