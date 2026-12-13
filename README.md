# Phan Tộc · Gia Phả Họ Phan

A digital genealogy archive for the Phan family of Cẩm Nê village (Đà Nẵng, Vietnam): an interactive family tree, member profiles, a death-anniversary calendar, and a **Vietnamese kinship engine** that tells any two relatives what to call each other.

**Live:** https://phantoc.vercel.app

## Why

Vietnamese families have kept a *gia phả* (genealogy book) for centuries. Generic family-tree tools miss what matters most in it: **kinship terms**. What you call a relative depends on which side of the family they're on, whether their branch is senior or junior to yours, and who married in. Your father's older brother is *bác*, his younger brother is *chú*, and the younger brother's wife is *thím*. Phan Tộc computes these terms instead of making the family look them up.

## Features

- **Family tree:** D3 tidy tree with pan/zoom and a selectable root person
- **Kinship finder:** pick two people and get the term each uses for the other, plus the path that connects them
- **Member profiles:** photos, documents and biographical notes, with a redacted public view and a full editor view
- **Death anniversaries (*giỗ*):** upcoming memorials computed from the lunar calendar
- **Import / export:** CSV and GEDCOM
- **Roles:** admin, editor and guest, enforced by Postgres Row-Level Security (32 policies)

## The kinship engine

`lib/kinship/` finds the lowest common ancestor of the two people with a breadth-first search over parent edges. It then maps generation distance, paternal or maternal side, branch seniority, and marriage links to the right Vietnamese terms. Adoption can count as a blood relation or not. **34 unit tests** cover core relations, marriage, edge cases, and a worked example from a real family branch.

## Architecture

```mermaid
flowchart LR
  B[Browser] --> N["Next.js 16 on Vercel<br/>Server Components + Server Actions<br/>auth middleware"]
  N --> P[(Supabase Postgres<br/>Row-Level Security)]
  N --> A[Supabase Auth]
  N --> S[Supabase Storage<br/>photos, documents]
```

**Stack:** Next.js 16 (App Router) · React 19 · TypeScript · Supabase (Postgres, Auth, Storage) · Tailwind CSS v4 · D3 · React Hook Form + Zod · Vitest · Bun · Vercel

Routes are in Vietnamese on purpose, because the URL is part of the product: `/cay` (tree), `/thanh-vien/[id]` (member), `/gio` (anniversaries), `/bang-dieu-khien` (dashboard).

## How it was built

Spec first, then AI-assisted implementation:

1. [Product brief](docs/product-brief.md): users, roles, features and visual direction
2. [Architecture proposal](docs/architecture-proposal.md): 11 sections covering the data model, kinship engine, security model and roadmap
3. Implementation with Claude Code, guided by [`CLAUDE.md`](CLAUDE.md) and gated by lint, typecheck and tests

## Run locally

Requires [Bun](https://bun.sh) and a Supabase project.

```bash
bun install
cp .env.example .env.local   # add your Supabase URL and publishable key
```

1. In the Supabase SQL editor, run `supabase/migrations/20260509120000_phantoc_init.sql`, then `supabase/seed.sql`.
2. Run `bun run dev` and open http://localhost:3000.
3. Register at `/dang-nhap`. The first registered user becomes admin.

Quality gates: `bun run lint` · `bun run typecheck` · `bun run test`

## Credits

The kinship model was informed by [homielab/giapha-os](https://github.com/homielab/giapha-os) (MIT).
