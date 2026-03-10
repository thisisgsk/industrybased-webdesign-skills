# Code Quality & Conventions Reference

## File & Folder Structure

### Recommended Project Structure (Next.js / React)
```
project-root/
├── public/
│   ├── fonts/              ← Self-hosted woff2 font files
│   ├── images/             ← Static images (logos, favicons, OG images)
│   └── favicon.ico
├── src/
│   ├── app/                ← Next.js App Router pages
│   │   ├── layout.tsx      ← Root layout
│   │   ├── page.tsx        ← Homepage
│   │   ├── globals.css     ← Global styles + design tokens
│   │   └── [page-name]/
│   │       └── page.tsx
│   ├── components/
│   │   ├── ui/             ← Primitive UI components (Button, Card, Input)
│   │   ├── layout/         ← Layout components (Header, Footer, Container)
│   │   └── sections/       ← Page sections (Hero, Features, Pricing)
│   ├── lib/                ← Utility functions, API clients, constants
│   ├── hooks/              ← Custom React hooks
│   ├── types/              ← TypeScript type definitions
│   └── assets/             ← SVGs, Lottie files imported as components
├── .eslintrc.js
├── .prettierrc
├── tailwind.config.ts
├── tsconfig.json
├── next.config.js
└── package.json
```

### Naming Conventions
| Entity | Convention | Example |
|--------|-----------|---------|
| Files (components) | kebab-case | `hero-section.tsx` |
| Files (utilities) | kebab-case | `format-date.ts` |
| React components | PascalCase | `HeroSection`, `PricingCard` |
| Functions / hooks | camelCase | `useScrollPosition`, `formatCurrency` |
| CSS classes (BEM) | kebab-case | `.hero-section__title--large` |
| CSS custom properties | kebab-case | `--color-bg-primary` |
| Constants | UPPER_SNAKE_CASE | `MAX_RETRIES`, `API_BASE_URL` |
| TypeScript types/interfaces | PascalCase | `UserProfile`, `NavItem` |
| Folders | kebab-case | `hero-section/`, `pricing-card/` |

---

## CSS Conventions

### Custom Property Naming
Follow a three-tier naming convention:
```css
/* Tier 1: Primitives (raw values) */
--blue-500: #3b82f6;
--gray-900: #111827;

/* Tier 2: Semantic (purpose-driven) */
--color-bg-primary: var(--gray-900);
--color-text-primary: #ededed;
--color-accent: var(--blue-500);

/* Tier 3: Component (scoped) */
--button-bg: var(--color-accent);
--card-border: var(--color-border);
```

### Media Query Organization
Always mobile-first. Group media queries at the component level, not in separate files:
```css
.card {
  padding: 16px;
  display: flex;
  flex-direction: column;
}

@media (min-width: 768px) {
  .card {
    padding: 24px;
    flex-direction: row;
  }
}

@media (min-width: 1024px) {
  .card {
    padding: 32px;
  }
}
```

### CSS Comment Standards
```css
/* ==========================================================================
   Section: Hero
   ========================================================================== */

/* Component: Card
   Displays content in a bordered container with optional hover effects.
   Variants: --featured, --compact
   ========================================================================== */

/* TODO: Replace with design token when available */

/* HACK: Workaround for Safari backdrop-filter rendering bug */
```

---

## JavaScript / TypeScript

### TypeScript: Default on Every Project
- TypeScript catches bugs at development time, provides better IDE support, and serves as documentation.
- Always use `strict: true` in `tsconfig.json`.
- Never use `any` except in type assertions validated by runtime checks.
- Prefer `interface` for object shapes, `type` for unions and intersections.

### ESLint Configuration
Essential rules for UI development:
```json
{
  "extends": [
    "eslint:recommended",
    "plugin:@typescript-eslint/recommended",
    "plugin:react-hooks/recommended",
    "plugin:jsx-a11y/recommended",
    "prettier"
  ],
  "rules": {
    "no-console": "warn",
    "no-unused-vars": "off",
    "@typescript-eslint/no-unused-vars": "error",
    "react-hooks/exhaustive-deps": "warn",
    "jsx-a11y/anchor-is-valid": "error"
  }
}
```

### Prettier Configuration
Enforce consistent formatting — no debates:
```json
{
  "semi": true,
  "singleQuote": true,
  "tabWidth": 2,
  "trailingComma": "es5",
  "printWidth": 100,
  "bracketSpacing": true,
  "arrowParens": "always",
  "endOfLine": "lf"
}
```

### Component Architecture Rules
1. **Single responsibility**: Each component does one thing. If a component handles layout AND data fetching AND rendering, split it.
2. **Props interface clarity**: Every component's props must be typed with a clear interface at the top of the file.
3. **Composition over configuration**: Prefer composable child components over massive prop APIs.
4. **When to split a component**:
   - It has more than ~150 lines of JSX
   - It manages more than 3 pieces of state
   - A portion of it is reused elsewhere
   - It mixes concerns (data fetching + presentation)
5. **When to keep it together**:
   - It's a single-use page section
   - The "sub-components" would only have 5–10 lines each
   - Splitting would create excessive prop drilling

---

## Git Conventions

### Commit Messages (Conventional Commits)
```
<type>(<scope>): <description>

feat(hero): add animated gradient background
fix(nav): correct mobile menu z-index overlap
style(card): adjust padding for tablet breakpoint
refactor(forms): extract validation logic to shared hook
chore(deps): update Next.js to 14.2
docs(readme): add deployment instructions
perf(images): convert hero images to AVIF format
```

**Types**: `feat`, `fix`, `style`, `refactor`, `chore`, `docs`, `perf`, `test`

### Branch Naming
```
feature/hero-section
fix/mobile-nav-overflow
refactor/design-tokens
chore/update-dependencies
```

### .gitignore (Web Projects)
```gitignore
# Dependencies
node_modules/

# Build output
.next/
dist/
out/
build/

# Environment
.env
.env.local
.env.*.local

# IDE
.vscode/settings.json
.idea/

# OS
.DS_Store
Thumbs.db

# Debug
npm-debug.log*
yarn-debug.log*
yarn-error.log*

# Vercel
.vercel

# TypeScript
*.tsbuildinfo
```

---

## Code Review Checklist

Before merging any PR, verify:
- [ ] TypeScript compiles with zero errors
- [ ] ESLint passes with zero errors
- [ ] Prettier formatting applied
- [ ] No `console.log` left in production code
- [ ] No `any` types without justification comment
- [ ] All components have typed props interfaces
- [ ] New components follow naming conventions
- [ ] CSS follows mobile-first approach
- [ ] Accessibility: new interactive elements have focus styles and labels
- [ ] Images have alt text and use optimized formats
- [ ] No hardcoded strings that should be design tokens
