# Ingenious — Meeting-to-Task Assistant

**Team Ingenious** · EECS 498-002 · Skeletal Product milestone

An iPhone app and a backend service for student organizations. An executive registers a Zoom meeting. After it ends, an executive picks the Zoom session in the app, the service saves Zoom's meeting summary, and an AI step turns it into topics, decisions and a list of tasks tied to the responsible people. Members can also ask an assistant in the app; it streams answers but cannot yet look up the organization's tasks and meetings. Everything follows the organization's own rules: executives see everything, and ordinary members see only what has been opened to everyone. The app is a native SwiftUI app for iOS 26 in `frontend/`; the backend is a FastAPI service in `core/`. The View UI/UX page shows the app as built, with screenshots.

## Table of contents

1. [Getting Started](Getting-Started) — how to build and run the project, and the third-party tools, libraries, SDKs and APIs it depends on.
2. [LLM Exhibits](LLM-Exhibits) — the audit table, a one-page summary, and the full exhibits E-A to E-G and G-A to G-E, followed by the UI/UX exhibits E-DA, E-DB and G-DA to G-DC.
3. [Project Architecture and Features](Project-Architecture-and-Features) — an As built section first (what exists now, with a diagram, the data tables, the roles and a designed-versus-built table), then the original design, kept as history: elevator pitch, technical plan, alternatives, and detailed implementation.
4. [View UI/UX](View-UI-UX) — the UI/UX design as built: the flow map, one section per screen with screenshots, what changed from the mockups and why, the usability evidence, and the E-DB mockup index.
5. [Frontend Layout](Frontend-Layout) — the app's feature folders, what each file is for, and which files each Trello card uses.
6. [Code Review](Code-Review) — who owns and backs up each part of the code, with each member’s Trello cards and the lines of code they are responsible for.
7. [Team Roster](Team-Roster) — who is on the team and what each member contributed.
8. [AGENTS.md and Honor Code and Peer-Review Pledge](AGENTS.md-and-Honor-Code-and-Peer-Review-Pledge) — the coding-agent rules for this repository and the signed pledge.

## Where the planning documents live

The Story Map, the acceptance criteria (Exhibits E-H, E-I, E-J and the E-J v2 Amendments), and the review reports behind the architecture page are in the repository's [`docs/` folder](https://github.com/JackTaylor42/Ingenious/tree/main/docs). The work is tracked on the team’s [Trello board](https://trello.com/b/fvTBTzUH/ingenious). Each feature card links to the lines of code that implement it, and [Code Review](Code-Review) lists those cards and links by owner.
