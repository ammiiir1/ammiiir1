# OpenCode Profile Switcher

A plugin for OpenCode V2 that switches an entire workflow's model setup between saved profiles with a single `/profile` command.

- **Role:** Creator & Software Engineer
- **Period:** 2026-11-14 – 2026-11-14
- **Relationship:** Independent personal project

## Overview

OpenCode Profile Switcher removes the need to edit each primary agent and subagent's model by hand whenever the model setup needs to change. Instead of touching every agent individually, the user defines model and reasoning-effort combinations as JSON profiles and switches between them, so the whole workflow's model setup moves together in one step.

Profiles are JSON files stored in `~/.config/opencode/profiles/` (or `$XDG_CONFIG_HOME/opencode/profiles/`). A top-level `model` sets the default model, and an `agent` map assigns a model plus an optional `reasoningEffort` to built-in and custom primary agents and subagents through one shared agent structure. Example profiles ship with the package and are shown as templates when the profiles directory contains no JSON files.

Switching updates the active session, applies agent settings, keeps the TUI and Desktop GUI in sync, and remembers the selected profile per repository. The plugin is distributed on npm and can also be installed directly from GitHub.

## Responsibilities & Contributions

- Conceived and built the plugin for OpenCode V2 on top of a plugin SDK compatible with `@opencode/plugin` 2.3.x.
- Designed the JSON profile model, including a default model and a shared agent structure covering model and optional reasoning effort across built-in and custom primary agents and subagents.
- Implemented the profile switch flow: applying the selected model to the active root session, refreshing agent settings, persisting the selection in `.opencode/model-profile.json`, and remembering the selected profile per repository.
- Implemented TUI and Desktop GUI synchronization for clients connected to the same OpenCode server, including the reload the plugin handles after a switch.
- Added example profiles that ship with the package and act as templates when no profiles are defined yet.
- Packaged and published the plugin on npm, alongside direct-from-GitHub installation.
- Worked on Linux and Windows compatibility improvements on top of the macOS installation the plugin was tested and confirmed working on; those platforms are not yet tested on a real installation.

## Notable Implementation Details

- **Profile model:** JSON profiles in `~/.config/opencode/profiles/` (or `$XDG_CONFIG_HOME/opencode/profiles/`), with a top-level `model` for the default model and an `agent` map assigning a model plus optional `reasoningEffort` to built-in and custom primary agents and subagents using one shared agent structure.
- **Switching inside live sessions:** Switching works in existing sessions without losing conversation history — the selected model is applied to the active root session, agent settings are refreshed, and the selection is saved in `.opencode/model-profile.json`.
- **Per-repository selection:** The selected profile is remembered per repository rather than globally.
- **TUI and Desktop GUI sync:** The TUI and Desktop GUI stay in sync when connected to the same OpenCode server, with the plugin handling the reload after a switch; the Desktop GUI plugin interface is described as experimental.
- **Best-effort reasoning effort:** `reasoningEffort` is applied best-effort, because the available variants depend on the model and provider.
- **Packaging and distribution:** Published on npm as `@ammiiir1/opencode-profile-switcher`, installable with `opencode plugin add @ammiiir1/opencode-profile-switcher` or directly from GitHub (`opencode plugin add github:ammiiir1/opencode-profile-switcher`); normal installation needs no build step, `opencode reload` refreshes profiles without reinstalling, and `opencode plugin update` and `opencode plugin remove` are supported.

## Tech Stack

- TypeScript
- JavaScript
- Node.js
- OpenCode Plugin SDK

## Public URL

- https://www.npmjs.com/package/@ammiiir1/opencode-profile-switcher

## Repository URL

- https://github.com/ammiiir1/opencode-profile-switcher

## Related Experience

- [Senior Full-Stack Engineer (Agentic Development) @ Self-Employed / Freelance](../../experiences/senior-full-stack-engineer-agentic-development-self-employed/README.md)
