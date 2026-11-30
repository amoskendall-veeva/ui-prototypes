---
layout: default
title: UI Prototypes
---

# Welcome to Amos Kendall UI Prototypes

This is the central hub for static UI prototypes to explore new design concepts and interactions.

## Current Prototypes

*   [Records Drill Down Prototype](drill-down.html) - A prototype demonstrating record filtering and drill-down functionality.
*   [Process Monitor Metric & Chart Drill-Down Prototype](process-monitor-drilldown.html) - An interactive prototype evaluating 3 different UX interaction models (Single-Click, Double-Click, and Hovercard links) for drilling down from high-level Process Monitor charts and metrics into granular process records.
*   [Multi-Pass Process Join Prototype](multi-pass-join.html) - A prototype demonstrating multi-process joins and process monitoring.
*   [Process Map Variants Explainer](process-map-variants.html) - An interactive explainer for Process Maps: define a map of up to 5 objects, drag record timelines, and watch the variant (unique leaf orderings), the step overlap / cross lane transition table, and the swimlane Process Graph update live.
*   [Process Graph Filters Prototype](process-graph-filters.html) - Adds filter controls to the Process Graph: multi-select variants, compare two variants side by side, quick-select every variant that includes (or skips) a state or transition, a rolled-up "Others" bar with partial-selection styling, and two graph filters pre-defined in the Process View configuration.
*   [Cross-Lane Strategies Analysis](crossing-lane-strategies.html) - Analysis of three strategies for deriving cross-lane handoffs in 1:many process timelines (Deviation + CAPAs), with a timeline visualization and comparison tables and graphs.
*   [Task Explorer Prototype](taskExplorer.html) - A prototype demonstrating task-level drill-downs within process states, featuring a frequency heatmap and variant side-panel.
*   [Copilot + Vault MCP in Teams Prototype](copilot-vault-mcp.html) - A clickable walkthrough of the Vault MCP used as a Microsoft Copilot declarative agent inside Teams, following the *FO – Copilot MCP Integration* and the Copilot + Vault MCP demo plan. Each scenario opens with a delegated OAuth slice: the first question returns a 401 challenge, the user signs in to Vault with SSO and grants consent in a popup, and the call is retried with a bearer token. Three scenarios from the demo plan: (1) Quality morning brief, where a QA Lead finds aging deviations (Query Agent, rendered as an MCP App list), gets an investigation summary (Base Object Chat), then has Copilot send an email, book a meeting from free/busy and post to a Teams channel; (2) What changed in this SOP?, where Document Version Compare lists the material changes between two approved versions and Copilot posts them to a training channel and emails the area supervisors; (3) Submission readiness check-in (RIM), where the Content Plan Readiness Assistant reports readiness issues for an EU variation, Copilot books a sync with the plan owners with the blockers in the invite, and a readiness job is queued only after the user confirms. A prototype bar steps through the beats with a talk track (→ or Next), and toggles realistic tool timing (Query Agent ≈ 18 s) and MCP App vs text fallback; an "Under the hood" panel logs every OAuth, MCP and Microsoft 365 call.
*   [Veeva Vault UI Styling & Layout Guidelines](Vault-Styling.md) - Documentation for Vault UI consistency.

---

Check back frequently for updates and new design concepts.
