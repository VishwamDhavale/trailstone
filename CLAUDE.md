# CLAUDE.md

Instructions for AI agents working on this repo live in **[AGENTS.md](AGENTS.md)** —
read that file. It is the single source of truth so the two never drift.

Short version: keep it small enough to audit (split `trailstone.mjs` only for a real need),
zero dependencies, no build step, no server, hooks must always exit 0, never make anything that *gates* fuzzy, run `node trailstone.mjs --selfcheck` before and
after, and record real decisions with `node trailstone.mjs decide`.
