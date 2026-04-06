# CLAUDE.md — AI Assistant Guide for df-calc-app

## Project Overview

**df-calc-app** is a dog food calculator web application that uses veterinary nutrition science to compute daily food intake recommendations for dogs. It calculates Resting Energy Requirement (RER) and Maintenance Energy Requirement (MER) based on dog weight, age, activity level, breed, and body condition score.

**Live deployment target**: GitHub Pages at `/df-calc-app/` base path, also Netlify-compatible.

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend Framework | React 18 + TypeScript 5.5 |
| Build Tool | Vite 5.4 |
| Styling | Tailwind CSS 3.4 + Material-UI 6.1 |
| Icons | Lucide React |
| Backend (optional) | Express 4.21 |
| Bot Protection | Google reCAPTCHA v3 |
| HTTP Client | Axios |
| Deployment | GitHub Pages (via gh-pages) + Netlify |

---

## Directory Structure

```
df-calc-app/
├── src/
│   ├── components/
│   │   ├── Calculator.tsx       # Root UI component; owns all state
│   │   ├── InputSection.tsx     # Form inputs + reCAPTCHA + submit button
│   │   ├── ResultsSection.tsx   # Results display with tooltips
│   │   ├── ThemeToggle.tsx      # Dark/light mode toggle
│   │   └── CalculatorForm.tsx   # Legacy component (superseded by InputSection)
│   ├── routes/
│   │   └── verify-recaptcha.ts  # Express POST /api/verify-recaptcha
│   ├── types/
│   │   └── calculator.ts        # All TypeScript interfaces and union types
│   ├── utils/
│   │   ├── calculator.ts        # Core RER/MER calculation logic
│   │   └── breeds.ts            # Dog breed → size mapping database
│   ├── App.tsx                  # App root (renders <Calculator />)
│   ├── main.tsx                 # React entry point (ReactDOM.createRoot)
│   ├── server.ts                # Express server setup
│   ├── index.css                # Tailwind directives (@tailwind base/components/utilities)
│   └── vite-env.d.ts            # Vite env variable types
├── .github/workflows/deploy.yml # CI/CD: push to main → GitHub Pages
├── .bolt/config.json            # Bolt scaffolding config (do not modify)
├── index.html                   # Vite HTML entry point (root div)
├── netlify.toml                 # Netlify build + SPA redirect rules
├── vite.config.ts               # Vite config (base: /df-calc-app/)
├── tailwind.config.js           # Tailwind: class dark mode, forms plugin
├── tsconfig.json                # Root TS config (NodeNext, path aliases)
├── tsconfig.app.json            # App TS config (strict, ESNext modules)
├── tsconfig.node.json           # Node TS config (for vite.config.ts)
├── eslint.config.js             # ESLint 9 flat config
└── postcss.config.js            # PostCSS with Tailwind + Autoprefixer
```

---

## Core Calculation Logic

The calculation engine lives in `src/utils/calculator.ts`. Understanding it is essential before modifying any computation.

### RER Formula
```
RER = 70 × (weight_kg)^0.75
```
This is the Resting Energy Requirement — the baseline caloric need.

### MER Calculation
```
MER = RER × activityMultiplier × ageMultiplier × sizeMultiplier × bcsMultiplier
```

### Multipliers

**Activity Level:**
- `low` → 1.2
- `moderate` → 1.6
- `high` → 2.0

**Age Category:**
- `puppy-young` (≤3 months) → 3.0
- `puppy-old` (3–12 months) → 2.0
- `adult` → 1.0
- `senior` → 1.0

**Dog Size:**
- `toy` → 1.1
- `small` → 1.0
- `medium` → 0.9
- `large` → 0.8
- `giant` → 0.7
- `unsure` → 1.0

**Body Condition Score (BCS 1–9):**
- BCS 1: 1.4 (severely underweight)
- BCS 5: 1.0 (ideal)
- BCS 9: 0.6 (severely obese)

### Recommended Food Amount
```
recommendedGrams = (MER / foodCaloriesPerKg) × 1000
```
Then converted to the requested output unit (g, kg, oz, lbs, cups).

---

## TypeScript Types

All types are in `src/types/calculator.ts`. Key interfaces:

```typescript
// All union types used in inputs
type AgeCategory = 'puppy-young' | 'puppy-old' | 'adult' | 'senior';
type ActivityLevel = 'low' | 'moderate' | 'high';
type WeightUnit = 'kg' | 'lbs';
type OutputUnit = 'g' | 'kg' | 'oz' | 'lbs' | 'cups';
type CaloryUnit = 'kcal/kg' | 'kcal/lb';
type DogSize = 'toy' | 'small' | 'medium' | 'large' | 'giant' | 'unsure';
type BodyConditionScore = '1' | '2' | '3' | '4' | '5' | '6' | '7' | '8' | '9';

// Main input/output interfaces
interface DogFoodCalculatorInputs { ... }
interface CalculationResult { weight: number; rer: number; mer: number; recommendedAmount: number; outputUnit: OutputUnit; }
```

Always update these types before adding new fields anywhere else in the codebase.

---

## Component Architecture

### State Ownership
All application state lives in `Calculator.tsx`. Child components receive props and callbacks — no state is duplicated.

```
Calculator.tsx (state owner)
├── ThemeToggle.tsx         (darkMode, onToggle)
├── InputSection.tsx        (inputs, onChange, onSubmit, reCAPTCHA)
└── ResultsSection.tsx      (result, darkMode)
```

### Dark Mode
- Strategy: Tailwind `class` mode — the `dark` class is toggled on `document.documentElement`
- State persisted to `sessionStorage` under key `darkMode`
- System preference detected on first load via `window.matchMedia('(prefers-color-scheme: dark)')`
- Always pass `darkMode` prop when adding new components that need themed styles

### Breed Selection
When a user selects `dogSize: 'unsure'`, a breed dropdown appears in `InputSection.tsx`. The selected breed maps to a `DogSize` via `src/utils/breeds.ts`. This mapping is read in `Calculator.tsx` to auto-update the effective size for calculations.

---

## Environment Variables

| Variable | Used In | Purpose |
|----------|---------|---------|
| `VITE_RECAPTCHA_SITE_KEY` | `InputSection.tsx` | reCAPTCHA v3 site key (exposed to browser) |
| `RECAPTCHA_SECRET_KEY` | `src/routes/verify-recaptcha.ts` | reCAPTCHA secret (server-side only) |
| `PORT` | `src/server.ts` | Express server port (default: 3000) |

`VITE_*` variables are inlined at build time by Vite and visible in the browser bundle. Never put secrets in `VITE_*` variables.

There is no `.env.example` file — create one if onboarding new developers.

---

## Development Workflows

### Local Development
```bash
npm install
npm run dev          # Vite dev server at http://localhost:5173
```

The Express server (`src/server.ts`) is **not** started by `npm run dev`. It is a separate standalone server for the reCAPTCHA API route. In development the reCAPTCHA verification is effectively skipped or must be proxied manually.

### Build & Preview
```bash
npm run build        # Outputs to ./dist, base path /df-calc-app/
npm run preview      # Serves dist/ locally for production preview
```

### Linting
```bash
npm run lint         # ESLint with TypeScript rules
```

TypeScript strict mode is enabled — `noUnusedLocals` and `noUnusedParameters` will cause build errors if violated.

### Deployment

**GitHub Pages (automatic):**
Push to `main` → GitHub Actions runs `.github/workflows/deploy.yml` → builds and deploys to GitHub Pages.

**Manual GitHub Pages deploy:**
```bash
npm run deploy       # Runs build then gh-pages -d dist
```

**Netlify:**
Connect the repository; Netlify reads `netlify.toml` for build settings. All routes redirect to `index.html` for SPA support.

---

## Key Conventions

### Styling
- **Primary styling**: Tailwind CSS utility classes
- **Component library**: Material-UI used only for `Tooltip` in `ResultsSection.tsx` — avoid expanding MUI usage unless necessary
- **Dark mode classes**: Use `dark:` prefix with Tailwind (e.g., `dark:bg-gray-800`)
- **Color scheme**: Indigo for primary actions, gray for secondary elements
- **Responsive**: Mobile-first with `md:` and `lg:` breakpoints

### TypeScript
- Strict mode is enabled — no `any` types without explicit justification
- Define all new types in `src/types/calculator.ts`
- Use named exports for all components and utilities
- No default exports except `App.tsx`

### Component Conventions
- Functional components only, no class components
- Co-locate component-specific logic within the component file unless it becomes complex enough to extract
- Controlled inputs only — always bind to state
- Pass `darkMode: boolean` as a prop to any component needing theme-aware styles

### Git & Branch Strategy
- Feature branches: `claude/<description>-<id>`
- Main branch triggers GitHub Pages deployment
- Commit messages should be descriptive imperative sentences

---

## Known Issues & Deferred Work

| Issue | Location | Notes |
|-------|----------|-------|
| `CalculatorForm.tsx` unused | `src/components/` | Legacy component; functionality moved to `InputSection.tsx`. Safe to delete if confirmed unused. |
| No test infrastructure | Project-wide | No Vitest/Jest setup. All testing is manual. |
| No `.env.example` | Root | Should be created to document required env vars. |
| Express server disconnected from dev | `src/server.ts` | No Vite proxy config — reCAPTCHA backend not reachable in dev mode. |
| No error boundaries | Component tree | Unhandled component errors will crash the full app. |

---

## Adding New Features — Checklist

1. Add/update types in `src/types/calculator.ts` first
2. Update calculation logic in `src/utils/calculator.ts` if the feature affects RER/MER
3. Update `InputSection.tsx` for new form inputs
4. Update `ResultsSection.tsx` for new output fields
5. Ensure dark mode styles (`dark:` prefix) on all new UI elements
6. Run `npm run lint` — fix all TypeScript strict mode errors before committing
7. Run `npm run build` — verify no build errors (type errors fail the build)
