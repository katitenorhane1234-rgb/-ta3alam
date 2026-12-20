# Project memory

## Product intent & audience

- Project is deployed via ta3alam hosting (possibly also Netlify). User asked to unpublish the live site; no product-specific intent inferred yet.

## Brand personality & voice

- None inferred yet.

## Visual design & UX direction

- Stack per `.ta3alam/prompt`: Vite + React, JSX, Tailwind CSS, lucide-react icons, `@/` path alias. No custom UI/icon packages unless requested.

## Decisions, constraints & rationale

- Unpublishing is handled in the ta3alam UI (Publish menu → Unpublish → confirm) or via Netlify project settings (Domains & Hosting → Unpublish), not in code. Custom domains must be disconnected first. Unpublishing keeps project files, chat, and database intact; site can be republished later.

## Open questions & assumptions

- Whether the site was published via ta3alam hosting or Netlify is unconfirmed.
- No product/brand details known yet; seed context as features emerge.
