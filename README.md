# Validating Architectural Migration Hypotheses: Monolith to Microfrontend

> **Master's Thesis** — Edi Graovac | Algebra University College, Zagreb, 2026
>
> An empirical case study of migrating **eSUSTAV** — a real-world multi-tenant web platform — from a monolithic React/Vite application to a Webpack 5 Module Federation microfrontend architecture using an Nx monorepo.

---

## Abstract

Modern web applications increasingly face challenges related to scalability, team autonomy, and deployment agility as they grow in size and complexity. Monolithic frontend architectures, while straightforward to develop in early stages, tend to become bottlenecks as multiple teams work on the same codebase — resulting in long build times, tightly coupled deployment pipelines, and reduced development velocity over time.

This thesis investigates the migration of **eSUSTAV**, a multi-tenant web platform used within student organization infrastructure, from a monolithic monorepo structure to a microfrontend architecture implemented using Webpack Module Federation. The platform consists of six distinct application modules — **eINFO, eADMIN, SUPRACH, eAKTIVNOSTI, ePARTNERI, and eIZBORI** — built on React and TypeScript, making it a representative case study for mid-scale frontend migrations.

The research adopts a **hypothesis-driven methodology**: six architectural hypotheses are formulated prior to implementation, systematically tested by collecting and comparing concrete metrics before and after migration.

📄 **[Read the full thesis (PDF)](./Master_Thesis_Edi_Graovac_v2_lektorirano.pdf)**

---

## Research Hypotheses

Six measurable hypotheses were defined **before** writing a single line of migration code — thresholds were set based on literature claims, not reverse-engineered from results.

| ID | Hypothesis | Target |
|----|-----------|--------|
| **H1** | Incremental builds are faster when changes are isolated to a single module | ≥ 50% reduction |
| **H2** | Parallel module builds reduce total CI/CD pipeline time | ≥ 30% reduction |
| **H3** | Lazy loading reduces Time to Interactive on initial load | ≥ 25% reduction |
| **H4** | Individual modules can be deployed independently without rebuilding others | Pass / Fail |
| **H5** | Runtime memory consumption decreases as only active modules are loaded | ≥ 20% reduction |
| **H6** | Build infrastructure costs decrease due to Nx caching and affected-build strategies | ≥ 25% reduction |

---

## Platform: eSUSTAV

eSUSTAV is the operational backbone of [eSTUDENT](https://estudent.hr), a student organization in Croatia, managing student activities, partner relationships, elections, peer reviews, and administrative workflows across six functional modules.

### Module Architecture

```
Shell (Host)          → port 3000  — auth, routing, shared providers
├── eINFO             → port 3001  — information & announcements
├── eAKTIVNOSTI       → port 3002  — student activities
├── ePARTNERI         → port 3003  — partner management
├── eIZBORI           → port 3004  — elections
├── eADMIN            → port 3005  — administration
└── SUPRACH           → port 3006  — peer review system
```

Each remote exposes `./App` via Module Federation and is independently buildable and deployable.

---

## Tech Stack

| Layer | Monolith | MFE |
|-------|---------|-----|
| Build tool | Vite 6 | Webpack 5 + Module Federation |
| Monorepo | — | Nx |
| Framework | React 18 + TypeScript | React 18 + TypeScript |
| UI | Ant Design 5 | Ant Design 5 |
| Routing | react-router-dom 7 | react-router-dom 7 |
| State/Data | react-query 3 + axios | react-query 3 + axios |
| Auth | @react-oauth/google | @react-oauth/google |
| Deployment | — | Docker + nginx |

---

## Repository Structure

This repository is the **thesis root** — it references both the original monolith and the new MFE project as Git submodules.

```
master-thesis-microfrontend/
├── README.md
├── Master_Thesis_Edi_Graovac_v2_lektorirano.pdf   ← full thesis document
├── topic_description.md             ← official thesis topic submission
├── measurements/                    ← raw benchmark data
│   ├── baseline_results.md
│   ├── build_*.log                  ← build time logs
│   └── lighthouse_*.json            ← Lighthouse audit results
├── blog_post_microfrontend_migration.md   ← data-driven migration story
├── blog_post_strategy_guide.md            ← migration strategy guide
│
├── dev-esustav-public/   ← [submodule] original monolith (read-only reference)
└── dev-esustav-mfe/      ← [submodule] microfrontend implementation
```

### Cloning with submodules

```bash
git clone --recurse-submodules https://github.com/edi2410/master-thesis-microfrontend.git
```

If you already cloned without submodules:

```bash
git submodule update --init --recursive
```

---

## MFE Architecture Overview

```
                    ┌─────────────────────┐
                    │    Shell (Host)      │
                    │  BrowserRouter       │
                    │  UserContextProvider │
                    │  AxiosProvider       │
                    │  QueryClient         │
                    └────────┬────────────┘
                             │ Module Federation
          ┌──────────────────┼──────────────────┐
          │                  │                  │
    ┌─────▼────┐      ┌──────▼──────┐    ┌─────▼──────┐
    │  eINFO   │      │ eAKTIVNOSTI │    │  ePARTNERI │  ...
    │  <Routes>│      │  <Routes>   │    │  <Routes>  │
    └──────────┘      └─────────────┘    └────────────┘
          │                  │                  │
          └──────────────────┴──────────────────┘
                    @esustav/shared
              (UserContext, AxiosContext, types, hooks)
```

**Key design decisions:**
- Shell is the sole `BrowserRouter` provider — remotes use `<Routes>` only
- `@esustav/shared` is a singleton package provided by the shell; remotes set `import: false`
- `react`, `react-dom`, `react-router-dom` are shared singletons with `eager: true` on shell only

---

## Running Locally

**Requirements:** Node.js 18+, npm 9+

```bash
# 1. Clone with submodules
git clone --recurse-submodules https://github.com/edi2410/master-thesis-microfrontend.git
cd master-thesis-microfrontend/dev-esustav-mfe

# 2. Install dependencies
npm install

# 3. Start shell + a remote (in separate terminals)
npx nx serve shell
npx nx serve einfo
```

Open [http://localhost:3000](http://localhost:3000)

---

## Measurements & Results

Raw benchmark data is available in the [`measurements/`](./measurements/) directory:

| File | Contents |
|------|---------|
| `baseline_results.md` | Summary of all collected metrics |
| `build_monolith_*.log` | Monolith cold build logs (3 runs) |
| `build_mfe_cold_1.log` | MFE cold build log |
| `lighthouse_monolith_*.json` | Lighthouse audits — monolith (3 runs) |
| `lighthouse_mfe_*.json` | Lighthouse audits — MFE (3 runs) |

---

## Thesis Structure

1. Introduction
2. Review of existing research on microfrontend architectures
3. Case Study: eSUSTAV Platform
4. Research Methodology
5. Microfrontend Architecture Design
6. Migration Implementation
7. Results
8. Critical Evaluation of Hypothesis Validation Results
9. Summary and Future Work

---

## Author

**Edi Graovac**
Master's student, Algebra University College, Zagreb
graovacedi@gmail.com

---

## License

The source code in submodules is proprietary to the eSTUDENT organization.
Thesis text and research artifacts © 2026 Edi Graovac — All rights reserved.
