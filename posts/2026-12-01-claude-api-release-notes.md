---
title: "Claude API: Sonnet 4.5 retired, Opus 4.8 fast mode removed"
date: 2026-12-01
description: Anthropic's November 30 release notes retire Claude Sonnet 4.5 on the API, remove fast mode from Claude Opus 4.8, and extend analytics and compliance APIs to the new projects experience.
---

## What changed

Anthropic's Claude API release notes for November 30, 2026 cover six changes:

- **Claude Sonnet 4.5 retired**: both `claude-sonnet-4-5-20250929` and `claude-sonnet-4-5` now return an error on the Claude API instead of a response. Anthropic recommends moving to Claude Sonnet 5.5.
- **Fast mode removed for Claude Opus 4.8**: a request to `claude-opus-4-8` that sets `speed: "fast"` (a parameter for getting quicker replies) now returns an error. Opus 4.8 itself still works at normal speed; to keep using fast mode at all, you need to switch to Claude Opus 5.5.
- **Enterprise Analytics API**: a new endpoint, `GET /v1/organizations/analytics/projects`, reports daily usage for Anthropic's new "projects" experience (currently in beta for Claude Enterprise organizations). The older project-usage endpoint still only reports on "classic" projects, not the new kind.
- **Compliance API**: now also covers the new projects experience (beta, Claude Enterprise only). These new-style projects come back from project endpoints with `is_coordinated: true` and IDs starting with `chan_`; remote-session endpoints return their sessions too, and a new `project_ids[]` filter lets you list sessions for specific projects of this kind.
- **Claude Managed Agents**: any managed agent configured with `speed: "fast"` on Opus 4.8 needs to be updated, since that combination no longer works. Removing `speed` keeps the agent on Opus 4.8; updating creates a new version of the agent.
- **Fallback behavior**: if your fast-mode requests are set up to fall back to Opus 4.8 when fast mode is at capacity, that fallback is affected by the removal above — Anthropic's docs explain what to set instead, for both server-side fallback and SDK-level fallback.

## Why it matters

The Sonnet 4.5 retirement and the Opus 4.8 fast-mode removal are both breaking changes: existing code that calls either will start failing with an error, not a warning, as of this release. Anyone running production traffic on `claude-sonnet-4-5` or using `speed: "fast"` with Opus 4.8 needs to update before they're affected, not after. The analytics and compliance additions matter mainly to Claude Enterprise admins piloting the new "projects" feature, since the old usage and compliance endpoints won't show data for it.

## How to use it

- If your code calls `claude-sonnet-4-5-20250929` or `claude-sonnet-4-5`, switch to Claude Sonnet 5.5 now; the old model IDs return errors immediately.
- If you send `speed: "fast"` with `claude-opus-4-8`, either drop `speed` to keep using Opus 4.8 at normal speed, or move to Claude Opus 5.5 to keep fast mode.
- If you have a Claude Managed Agent set to `speed: "fast"` on Opus 4.8, update it: send a `model` object without `speed` to stay on Opus 4.8, which creates a new agent version.
- If you rely on fallback from fast mode to Opus 4.8, check Anthropic's fallback documentation and adjust your `speed` setting for both server-side and SDK-based fallback.
- Claude Enterprise admins piloting the new projects experience can pull its usage from `GET /v1/organizations/analytics/projects` and query it through the Compliance API using the `chan_`-prefixed project IDs.

## Source

- [Claude API release notes, November 30, 2026](https://platform.claude.com/docs/en/release-notes/overview#november-30-2026)
