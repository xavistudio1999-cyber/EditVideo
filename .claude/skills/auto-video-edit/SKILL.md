---
name: auto-video-edit
description: Automatically create or edit video projects, footage, cuts, captions, motion graphics, or renders. Use HyperFrames, Remotion, and MiniMax according to the existing project and task.
---

# Auto video edit

Deliver the requested video change with the smallest safe edit. Work in the existing project; preserve its style, format, assets, and scripts unless asked otherwise. Make the edit and render when requested; don't return a plan instead of doing the work.

## Token and cost budget

- Inspect `git status --short`, `package.json` (if present), the README, and only the target composition and directly used assets. Don't dump whole directories or unrelated files.
- Reuse existing scripts, components, footage, and generated assets. Avoid broad refactors, repeated file reads, and multiple speculative approaches.
- Don't install packages or call paid/external generation APIs unless required and authorized. Ask before MiniMax generation if the user hasn't approved the cost or given a budget. Never print or commit credentials.
- Keep progress and final output brief; report changed files, render location, and any blocker.

## Tool roles

- **HyperFrames:** primary project format and final edit/composition/render when the project uses HyperFrames. Follow the installed version and project conventions; check `hyperframes --help` or existing scripts instead of guessing CLI flags.
- **Remotion:** build or modify React-based scenes/animations when Remotion is already configured or the requested scene benefits from it. Export those scenes for the HyperFrames edit when appropriate; don't create a second renderer or migrate projects without need.
- **MiniMax:** generate only the missing video/image/audio assets the request calls for. Reuse the project's existing MiniMax integration and settings; do not invent endpoints, models, or credentials.

For a new video, use MiniMax for requested/approved AI media, Remotion for useful React motion scenes, and HyperFrames for assembly and final render. In an existing project, preserve its architecture and integrate the tools only where relevant; don't force migrations. If a requested tool or credential is unavailable, state that plainly; don't silently substitute another provider.

## Workflow

1. Extract the requested change, output format, duration, and any explicit budget. If a critical choice is missing, ask one concise question; otherwise use project defaults.
2. Locate the smallest relevant set of source files and assets. Check available tools, scripts, and credentials without exposing secret values.
3. Make the edit directly. Preserve source media; put generated/intermediate files in the project's established output or asset directory.
4. Validate with the cheapest relevant check or preview. Render the requested output using the project's existing HyperFrames/Remotion command. Don't run duplicate full renders.
5. Report what changed, the output path, and whether validation/render succeeded. Surface errors; never claim an unrendered video is complete.
