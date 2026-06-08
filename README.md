# OpenClaw Workbench

OpenClaw Workbench is a standalone Windows-first local desktop platform for discovering and running OpenClaw-compatible skills.

It is not the OpenClaw Control Center. It is a separate product shell focused on:

- local skill discovery
- Windows first-run setup checks
- workspace authorization
- task execution UX prototype
- local evidence and safety flow design
- future Electron-based installer packaging

## Current Status

This repository contains the first standalone slice:

- Electron desktop shell
- secure preload IPC surface
- first-run doctor
- static HTML product prototype
- Windows migration guide
- PRD and task breakdown

The runtime execution bridge is not implemented yet.

## Quick Start

Install dependencies:

```bash
npm install
```

Run the local doctor:

```bash
npm run desktop:doctor
```

Open the desktop shell:

```bash
npm run desktop:dev
```

Run tests:

```bash
npm test
```

## Windows Packaging

From a Windows machine:

```powershell
npm install
npm run desktop:doctor
npm run desktop:dev
npm run desktop:dist:win
```

The expected installer output is under:

```text
release\
```

## Docs

- [PRD](docs/PRD.md)
- [Task Breakdown](docs/TASK_BREAKDOWN.md)
- [Windows Migration Guide](docs/WINDOWS_MIGRATION_GUIDE.md)
- [HTML Prototype](docs/prototypes/windows-skill-platform.html)

## Security Defaults

- Do not copy plaintext API keys into committed files.
- Keep task execution readonly until the runtime bridge has explicit approval gates.
- Use Windows Credential Manager or an encrypted OS-backed store for future secret handling.
