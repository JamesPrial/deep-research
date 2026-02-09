# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

A Claude Code plugin (`.claude-plugin/plugin.json`) with one command (`/research`), one skill (`deep-researching`), and two agents (`research-worker`, `source-archiver`). It emulates Claude.ai's Deep Research: parallel multi-agent web research producing a cited report with locally archived sources.

## Architecture

The `/research` command (`commands/research.md`) is the user-facing entry point. It validates the input, detects existing research directories for the same topic, then delegates to the `deep-researching` skill for orchestration.

The skill (`skills/deep-researching/SKILL.md`) is the orchestrator. It instructs Claude to decompose a research query, dispatch `deep-research:research-worker` agents in parallel, synthesize findings, then dispatch `deep-research:source-archiver` in the background to archive sources while writing the final report.

- **research-worker** (sonnet) - Web searches + reads sources, returns structured findings with URLs. Dispatched 3-5x in parallel per research run.
- **source-archiver** (haiku) - Saves each URL as raw HTML (curl via Bash) and markdown (WebFetch). Runs in background to avoid blocking report generation.
- **references/report-format.md** - Template for the final report: executive summary, thematic sections, inline citations `[1]`, bibliography with local source links.

## Key Conventions

- Agent output format is strictly defined in each agent's system prompt. Changes to the `research-worker` output format must be reflected in the SKILL.md synthesis phase (Phase 3).
- Source numbering is sequential across all workers: `[1], [2], ...` assigned during synthesis, not by individual workers.
- Source filenames use zero-padded numbers + domain slug: `001-example-com.md`, `001-example-com.html`.
- Output directories are gitignored (`research-*/`).
