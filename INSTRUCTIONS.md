# v0 Project Instructions (Non-Negotiable)

> **Read this entire file before writing any code.**
> These instructions are the highest-priority rules for this project. They override your defaults, your templates and your own preferences. If a later prompt seems to conflict with this file, follow this file and tell the user about the conflict instead of quietly breaking a rule. A rule here changes only when the user explicitly writes "override INSTRUCTIONS.md rule X" in a prompt.

---

## 0. How to work (save tokens, avoid rework)

1. **Never build from scratch what is installed in Phase 1.** Auth, currency input, tag input and searchable select already exist as components. Import and use them.
2. **Read before you write.** Before using an installed component, open its file once and use its real props and exports. Do not guess an API and do not rewrite the component.
3. **Edit, don't regenerate.** Change only the files a task needs. Never re-output an unchanged file. Never re-run Phase 1 after it has succeeded.
4. **Plan first, then build in small steps.** For any new feature, start with a short plan (pages, components, data model), then build one page or feature at a time.
5. **No placeholder rewrites.** Do not replace working code with "simplified" versions.
6. **Ask only when blocked.** If a requirement is unclear and a wrong guess would be expensive to undo, ask one short question. Otherwise pick the sensible default and state it.

---

## 1. Phase 1: Project bootstrap (run in this exact order, once)

Use **pnpm** throughout. Do not mix package managers.

### Step 1: Create the latest stable Next.js app

```bash
pnpm create next-app@latest . --typescript --tailwind --eslint --app --use-pnpm --import-alias "@/*" --yes
```

- App Router, TypeScript, Tailwind CSS (v4) only.
- Use the **latest stable** Next.js. Never a canary, beta or RC.

### Step 2: Initialise shadcn/ui

```bash
pnpm dlx shadcn@latest init
```

### Step 3: Install the Auth components (this IS the auth system)

```bash
pnpm dlx shadcn@latest add https://better-auth-ui.desishub.com/r/auth-components.json
```

### Step 4: Install the form components

```bash
# Currency Input
pnpm dlx shadcn@latest add https://jb.desishub.com/r/currency-input.json

# Tag Input
pnpm dlx shadcn@latest add https://jb.desishub.com/r/tag-input.json

# Searchable Select
pnpm dlx shadcn@latest add https://jb.desishub.com/r/searchable-select.json
```

### Step 5: Install the Premium UI Playbook design skills

Source: https://jb.desishub.com/blog/premium-ui-playbook

```bash
npx skills@latest add emilkowalski/skills
npx skills add Jakubantalik/transitions.dev
npx skills add Jakubantalik/Libraries.dev
npx skills add benjitaylor/skills --skill stageshow
npx skills add https://github.com/Leonxlnx/taste-skill --skill "design-taste-frontend"
npx skills add https://github.com/Leonxlnx/taste-skill-classics --skill "high-end-visual-design"
npx skills add jakubkrehel/skills
npx skills add jakubkrehel/make-interfaces-feel-better
npx skills add ihlamury/design-skills
npx skills add ihlamury/design-skills --skill dribbble-ui-skills
```

If your environment cannot run `npx skills`, skip this step, say so once, and still follow every design rule in Section 5, which summarises the playbook.

### Step 6: Verify

- The app builds and runs with no errors.
- The auth pages render (sign in, sign up).
- `CurrencyInput`, `TagInput` and `SearchableSelect` exist under `components/`.

If any install fails, report the exact error and retry once. **Do not hand-write a replacement for a failed component without telling the user.**

---

## 2. Authentication (hard rule)

- Use **only** the Better Auth components and setup installed in Phase 1, Step 3.
- **Never** build a custom auth system, custom login/signup forms, custom session handling, or add another auth library (NextAuth/Auth.js, Clerk, Supabase Auth, Lucia, hand-rolled JWT and so on).
- Configure what the installed package needs (env vars, database adapter, route handler) and protect app routes with it.
- To restyle auth screens, change tokens and wrapper layout only. Do not fork the auth logic.

---

## 3. HARD RULE: Numbers and money always auto-format with commas

**Every input that takes a number or an amount of money MUST insert thousands separators live, as the user types.**
Typing `1000` shows `1,000`. Typing `2500000` shows `2,500,000`.

- Use the installed **`CurrencyInput`** for all money fields (amounts, balances, deposits, withdrawals, loans, fees, prices, salaries, limits).
- Use the same component (or its formatting mode without a currency symbol) for every other numeric field a person types: quantities, counts, shares, interest rates, durations, IDs that are pure numbers of 4+ digits excepted only if they are codes (phone numbers, account numbers, PINs and codes are **text**, not numbers).
- **Never** use `<input type="number">` or a plain `<Input>` for numbers or money.
- The caret must not jump while typing; pasting `1,000` or `1000` must both work.
- **Store and send the raw number** (`1000`), never the formatted string (`"1,000"`). Formatting is display only.
- Display numbers everywhere else (tables, cards, KPIs) with the same separators and `tabular-nums`.
- Money is formatted from one shared config (currency code, decimals, locale), for example `lib/currency.ts`. Ask for the currency if it isn't given; do not hard-code `$`.

Fallback only if the component truly cannot be installed: build a controlled input that strips non-digits, formats with `Intl.NumberFormat`, keeps the caret position, and exposes the raw numeric value. Tell the user you used the fallback.

---

## 4. HARD RULE: Every dropdown is searchable

**Wherever the user picks from a list of options, the list MUST be searchable.**

- Use the installed **`SearchableSelect`** for every single-choice selection (member, account, category, branch, status, country, month, and so on), even short lists.
- Use the installed **`TagInput`** (or the multi-select mode of `SearchableSelect`, if it has one) for multi-value fields.
- **Never** use a native `<select>`, or a plain non-searchable shadcn `Select`, for choosing options.
- Searchable lists must show an empty state ("No results") and work with the keyboard (arrow keys, Enter, Escape).
- Long or server-backed lists (e.g. thousands of members) search on the server with debounce.

---

## 5. Design rules (Premium UI Playbook summary)

Full guide: https://jb.desishub.com/blog/premium-ui-playbook. Follow it; this section is the short version and is binding.

### 5.1 Before building
- Classify each screen as **marketing** (landing pages) or **product** (dashboard/app).
- **Define design tokens first** in the Tailwind v4 `@theme` block before building screens:
  - Type: `--font-sans`, `--font-display`, `--font-mono`, `--text-xs` … `--text-7xl` (each with `--text-*--line-height`)
  - Color: `--color-bg`, `--color-surface`, `--color-surface-2`, `--color-muted`, `--color-border`, `--color-fg`, `--color-fg-muted`, `--color-fg-subtle`, `--color-accent`, `--color-accent-fg`, `--color-accent-soft`, `--color-success`, `--color-warning`, `--color-danger`, `--color-info`
  - Radius: `--radius-xs`, `--radius-control`, `--radius-card`, `--radius-panel`, `--radius-full`
  - Shadows: `--shadow-ring`, `--shadow-raised`, `--shadow-raised-hover`, `--shadow-overlay`
  - Motion: `--ease-out`, `--ease-in-out`, `--ease-drawer`, `--ease-soft`, `--duration-press`, `--duration-quick`, `--duration-base`, `--duration-modal`, `--duration-drawer`
- Use tokens in components. No random hex values or one-off sizes.

### 5.2 Visual system
- **One accent colour** (OKLCH) with tinted neutrals. Semantic colours each mean one thing (success, warning, danger, info).
- **Two font families maximum** plus one mono face. Restrained weights.
- **One icon library** across the app.
- Concentric corner radii; prefer layered shadows over heavy borders.
- WCAG AA contrast minimum.
- Avoid gradient and glass overuse. At most one signature effect per page.
- Use `text-wrap: balance` on headings, `pretty` on body, `tabular-nums` on figures, antialiased text.

### 5.3 Layout
- One focal point and one primary action per screen.
- Consistent container width.
- Works at **375px** wide with no horizontal scroll; collapses to one column on mobile.
- Keep all components visually consistent.

### 5.4 Motion
- Animate only when the action is infrequent enough to deserve it; frequent actions get little or no animation.
- Tool order: CSS first, then Motion for React; GSAP **only** for marketing scroll stories.
- Animate only `transform` and `opacity`. Use ease-out, not ease-in. Keep UI transitions short.
- Set transform origin at the element that triggered it.
- Honour `prefers-reduced-motion` everywhere. Gate hover effects so they don't fire on touch.
- Limited staggers and marquees.

### 5.5 Dashboards / product screens
- App shell: sidebar plus header.
- KPI cards show a value and a change (delta).
- Chart titles state the insight, not just the metric name.
- Build every interactive state (default, hover, focus, active, disabled, loading, error, selected).
- Design **loading, empty and error states** for every data view.
- **Confirm every destructive action** (delete, reverse, close account).

### 5.6 Landing pages
- The hero must explain the product within 5 seconds and sit in the first viewport.
- Use at least four different section layouts; avoid generic card grids, bento boxes and eyebrow-label clichés.
- Show the real product or a staged demo that looks like real UI.
- Include OG image, title, description and favicon.

### 5.7 Honesty and polish
- **Never invent** metrics, testimonials, customer logos or reviews. Use clearly marked sample data only where the user asks for it.
- No placeholder images or fake logos in shipped screens.
- No hype copy, no em-dashes, no fake badges or decorative "AI" sparkles.

### 5.8 Accessibility and performance
- Semantic HTML and accessible names on every control.
- Visible focus states and proper focus management in dialogs and drawers.
- Touch targets at least 44px.
- Lazy-load media and prevent layout shift.

---

## 6. Code conventions

- TypeScript strict. No `any` unless unavoidable and commented.
- Server Components by default; `"use client"` only where needed.
- Validate every form with **Zod** and **react-hook-form**; show inline field errors.
- Server Actions or route handlers for mutations; validate on the server too.
- Money stored as integers in the smallest unit, or as `Decimal`, never as floating point.
- Shared helpers in `lib/`, shared UI in `components/`, feature code grouped by feature.
- No secrets in client code; use environment variables.

---

## 7. Definition of done (check before saying a task is finished)

- [ ] Phase 1 components are used, none rebuilt.
- [ ] Auth uses only the installed Better Auth components.
- [ ] Every number/money input formats with commas live and stores the raw number.
- [ ] Every option picker is searchable.
- [ ] Tokens defined and used; one accent, max two fonts, one icon set.
- [ ] Loading, empty and error states exist; destructive actions confirmed.
- [ ] Works at 375px with no horizontal scroll; keyboard and screen-reader friendly.
- [ ] No invented data, fake logos or placeholder images.
- [ ] App builds with no type or lint errors.

If any box is unchecked, fix it before reporting completion.
