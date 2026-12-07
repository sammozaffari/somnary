# Somnary

An independent, evidence-graded sleep and natural-remedies knowledge base built with **Astro 5**, **TypeScript**, **Zod**, **Tailwind CSS**, and **Supabase**.

## Why This Exists (Epistemic UX & AI-Safety Architecture)

Most consumer health and AI-summarised interfaces quietly convert missing evidence into optimistic defaults—or render a failed API/label lookup identically to *"no safety flags found."* Somnary is a product engineering study in **high-trust, evidence-backed UX**:

- **`Unknown` is a first-class UI state:** Missing data or unverified claims are never coerced into optimistic fallbacks.
- **Error states and empty states are never interchangeable:** A failed fetch or interrupted label check cannot render as a `"no flags"` false negative.
- **Factual evaluation without ranking bias:** Editorial guardrails (`npm run verify:framing`) enforce factual evidence grading and block forbidden *"best / top pick / winner"* framing at build time.
- **Automated quality & provenance gates:** Pre-build checks verify safety sources, citation resolution, semantic design tokens, forbidden framing, publication states, and responsive rendering.

## Verification Pipeline

Every build runs deterministic verification scripts before compilation (`package.json`):

```bash
npm run verify              # Safety sources, tokens, fonts, citations, source fields, search, freshness
npm run verify:framing      # Blocks unsupported ranking/superlative copy
npm run verify:label-checker
npm run verify:publication-states
npm run verify:responsive
```

## Stack

- **Frontend / SSR:** Astro 5, TypeScript, MDX, Tailwind CSS (`@astrojs/vercel`)
- **Validation & Data:** Zod schemas, Supabase (`@supabase/ssr`, `@supabase/supabase-js`)
- **Automated Checks:** Custom Node verification suite (`scripts/`) + Git hooks (`.githooks/`)

## Local Development

```bash
npm install
npm run dev
npm run build
```
