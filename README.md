# Cartograph

**A map of a TypeScript or JavaScript codebase, built by parsing it, not by guessing.** Folders become boxes, imports become lines, and every file shows what it depends on, what depends on it, and what could break if it changes.

![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![React Flow](https://img.shields.io/badge/React_Flow-FF0072?logo=react&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?logo=supabase&logoColor=white)
![Clerk](https://img.shields.io/badge/Clerk-6C47FF?logo=clerk&logoColor=white)
![Status](https://img.shields.io/badge/status-phase_6_of_13-blue)

---

## Contents

- [Why](#why)
- [The rule](#the-rule)
- [Features](#features)
- [How it works](#how-it-works)
- [Getting started](#getting-started)
- [Project structure](#project-structure)
- [Roadmap](#roadmap)
- [Author](#author)

## Why

Teams now ship code that nobody fully read: an agent wrote it, someone checked that it worked, and it was merged. The questions that follow are structural. What is this file? What depends on it? What breaks if it changes? Answering them by reading imports one file at a time stops working at around thirty files. Cartograph answers them for the whole repository at once, and an analysis belongs to the team, so the next person starts from the map.

## The rule

> **Every box and every line comes from really parsing the code.**

AI may explain and label, but it never decides that two files are connected, and it never walks the graph when arithmetic can. A dependency graph that is 90% right is worse than none, because nobody can tell which 10% is wrong.

## Features

Built so far:

- **Parser.** Walks a repository (respecting `.gitignore`), reads every file's imports with the TypeScript compiler API through ts-morph, and turns plain imports, re-exports and literal dynamic imports into edges. It honours `tsconfig` path aliases and workspace packages.
- **Coverage report.** For every import: resolved inside the repo, external, deliberately excluded, or failed, with the reason and examples of each failure.
- **Interactive canvas.** Folders as boxes and imports as edges, laid out with dagre and drawn with React Flow. Folders open into their files.
- **Detail pane.** For the selected file: what it imports, what imports it, and its role by framework convention.
- **Blast radius and dependency chain.** Files that could break within two levels if the selected file changes, and, in the other direction, what it depends on two levels deep.
- **Insights.** Files nothing imports, files imported by an unusual number of others, import cycles, and files over 1,000 lines.
- **Teams.** Sign-in with Clerk, organization workspaces, and a Postgres schema protected by row-level security scoped to the organization.

## How it works

```mermaid
flowchart LR
    R[Repository on disk] --> W[Walk<br/>.gitignore, hashes, lines]
    W --> I[Read imports<br/>ts-morph]
    I --> RES[Resolve<br/>tsconfig paths, packages]
    RES --> G[Graph<br/>files + edges, fan-in/out]
    G --> J[Typed result file<br/>checked contract]
    J --> UI[Canvas, detail pane,<br/>blast radius, insights]
```

The parser imports no web framework, UI library or database client: it takes a directory and returns data. Its output is a typed contract that is checked before it is written, so a result whose numbers do not add up never reaches the UI. Framework knowledge enters only through adapters, and the default adapter assumes no framework at all.

## Getting started

### Prerequisites

- Node.js 22.18 or later (the parser runs TypeScript directly with Node's type stripping)
- pnpm

### Install and run

```bash
git clone https://github.com/mc2068/cartograph.git
cd cartograph
pnpm install
pnpm dev     # http://localhost:3000
```

Open `/preview` to explore a real map without an account or database: it renders the parser's output for the `src` folder of [honojs/hono](https://github.com/honojs/hono).

### Parse your own repository

```bash
pnpm parse <path-to-repo> --out result.json   # print a summary and write the full result
pnpm parse --read result.json                 # read a written result back
```

### Scripts

| Command | What it does |
| --- | --- |
| `pnpm dev` | Start the dev server |
| `pnpm build` | Production build |
| `pnpm parse` | Run the parser on a directory |
| `pnpm test` | Unit tests (Node's built-in test runner) |
| `pnpm lint` | ESLint |

The signed-in app needs Clerk and Supabase keys in `.env.local`; apply the migrations in [`supabase/migrations/`](supabase/migrations/).

## Project structure

```
parser/     Repository walker, import reader, resolver, graph builder and CLI (framework-free, tested)
lib/        Graph maths: folding, layout, reach (blast radius), insights, file categories (tested)
app/        Next.js app: canvas, explorer, detail pane, rail, and the /preview route
supabase/   Migrations: organization-scoped tables and row-level security
docs/       Product decisions and a written spec for each of the 13 phases
```

## Roadmap

Each phase has a written spec in [`docs/specs/`](docs/specs/).

- [x] 1. Auth and teams
- [x] 2. Dashboard and schema
- [x] 3. The parser
- [x] 4. The canvas
- [x] 5. Detail pane
- [x] 6. Graph maths, the rail and insights
- [ ] 7. The pipeline: paste a public GitHub URL and get its map
- [ ] 8. Framework adapters
- [ ] 9. CommonJS and Express
- [ ] 10. Explain a file, cached and traced
- [ ] 11. Evals
- [ ] 12. The agent: ask the repository a question and watch it look up the answer
- [ ] 13. The landing page

## Author

**Mohamed Chakroun**, AI engineering student at INSAT, Tunis
[GitHub](https://github.com/mc2068) · [LinkedIn](https://www.linkedin.com/in/mohamed-chakroun-250786429/)
