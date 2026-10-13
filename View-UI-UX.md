# View UI/UX

Design mockups for **Ingenious Meetings**, the prototype app for the Meeting-to-Task Assistant. The platform is iPhone (portrait) with Apple's Human Interface Guidelines and a neutral system look. These are low-fidelity screens drawn from the UX specification, not a built interface.

- **Specification:** [Exhibit E-DA](LLM-Exhibits#exhibit-e-da-ux-interactions-specification-ios), version 9.
- **Screen index:** [Exhibit E-DB](LLM-Exhibits#exhibit-e-db-screen-mockups-for-usability-testing-index), 242 screen files.
- **Reviews:** [G-DA](LLM-Exhibits#exhibit-g-da-summary-of-all-goldfish-1-output-usability-critique-of-e-da), [G-DB](LLM-Exhibits#exhibit-g-db-summary-of-all-goldfish-2-output-product-quality-audit-of-e-da) and [G-DC](LLM-Exhibits#exhibit-g-dc-summary-of-all-goldfish-3-output-review-of-the-e-db-mockups-against-e-da).
- **Interactive prototype (Figma):** the link will be added here once the prototype is published and shared with the course staff.

## UI/UX flow map

Each box is a screenshot of a real screen file; each arrow is a tap that leads to the next screen. Sheets and Stretch screens are marked in their titles. Taps between boxes that are not neighbours are listed under the map in the image. The app never switches tabs by itself, so the map is grouped by tab: Meetings, Tasks, Ask and Organization.

[![UI/UX flow map](https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/flow-map.png?raw=true)](https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/flow-map.svg)

Open the image for the full-size vector file ([flow-map.svg](https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/flow-map.svg)).

## Individual screen mockups

Each screen below is shown in one representative state; select a picture to open that file (SVG, 390 by 844 points, no arrows or annotations). Every screen has more states than the one shown: empty, loading, error, each role, scrolled, and a few at a larger text size. The last column counts the files for that screen. All 242 files are in [docs/ux/screens/svg](https://github.com/JackTaylor42/Ingenious/tree/main/docs/ux/screens/svg), with PNG previews in [docs/ux/screens/png](https://github.com/JackTaylor42/Ingenious/tree/main/docs/ux/screens/png); file names follow the pattern `SCR-NN-state.svg`, and the index in Exhibit E-DB names what each file shows.

| Screen | Name | What it is for | Files |
| --- | --- | --- | --- |
| <a href="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/svg/SCR-01-welcome.svg"><img src="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/png/SCR-01-welcome.png?raw=true" width="150" alt="SCR-01 Welcome (demo entry)"></a> | **SCR-01 Welcome (demo entry)** | Get a test person signed in as a prepared demo user with one tap. | 2 |
| <a href="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/svg/SCR-02-list-executive.svg"><img src="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/png/SCR-02-list-executive.png?raw=true" width="150" alt="SCR-02 Meetings (list)"></a> | **SCR-02 Meetings (list)** | See every meeting the person may see and where each stands. | 12 |
| <a href="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/svg/SCR-03-register-executive-filled.svg"><img src="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/png/SCR-03-register-executive-filled.png?raw=true" width="150" alt="SCR-03 Register a meeting (sheet)"></a> | **SCR-03 Register a meeting (sheet)** | Tell the app which Zoom meeting belongs to the organization and who may see what it produces. | 16 |
| <a href="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/svg/SCR-04-detail-ready-general-executive.svg"><img src="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/png/SCR-04-detail-ready-general-executive.png?raw=true" width="150" alt="SCR-04 Meeting detail"></a> | **SCR-04 Meeting detail** | Read what happened in the meeting and what came of it. | 33 |
| <a href="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/svg/SCR-05-details-ready-general.svg"><img src="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/png/SCR-05-details-ready-general.png?raw=true" width="150" alt="SCR-05 Processing details"></a> | **SCR-05 Processing details** | Explain what happened to a meeting and, when it failed, offer the way forward. | 15 |
| <a href="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/svg/SCR-06-tasks-all-executive.svg"><img src="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/png/SCR-06-tasks-all-executive.png?raw=true" width="150" alt="SCR-06 Tasks (list)"></a> | **SCR-06 Tasks (list)** | See every task the person may see, who has it and whether it is done. | 15 |
| <a href="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/svg/SCR-07-task-venue-executive.svg"><img src="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/png/SCR-07-task-venue-executive.png?raw=true" width="150" alt="SCR-07 Task detail"></a> | **SCR-07 Task detail** | See one task's current state and who is responsible; executives can act on it. | 26 |
| <a href="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/svg/SCR-08-history-executive-expanded.svg"><img src="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/png/SCR-08-history-executive-expanded.png?raw=true" width="150" alt="SCR-08 History"></a> | **SCR-08 History** | See how the task changed over time. | 14 |
| <a href="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/svg/SCR-09-visibility-meeting-unchanged.svg"><img src="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/png/SCR-09-visibility-meeting-unchanged.png?raw=true" width="150" alt="SCR-09 Who can see this (sheet)"></a> | **SCR-09 Who can see this (sheet)** | Let an executive decide who can see a meeting or a task, knowing the consequence first. | 16 |
| <a href="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/svg/SCR-10-assign-steady.svg"><img src="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/png/SCR-10-assign-steady.png?raw=true" width="150" alt="SCR-10 Assign people (sheet)"></a> | **SCR-10 Assign people (sheet)** | Let an executive put people on a task or take them off. | 8 |
| <a href="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/svg/SCR-11-ask-answered-venue.svg"><img src="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/png/SCR-11-ask-answered-venue.png?raw=true" width="150" alt="SCR-11 Ask"></a> | **SCR-11 Ask** | Get a trustworthy answer in everyday language, with where it came from. | 17 |
| <a href="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/svg/SCR-12-source-venue-oct14-executive.svg"><img src="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/png/SCR-12-source-venue-oct14-executive.png?raw=true" width="150" alt="SCR-12 Source"></a> | **SCR-12 Source** | Show the written passage an answer relied on, and lead to the task. | 8 |
| <a href="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/svg/SCR-13-org-executive.svg"><img src="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/png/SCR-13-org-executive.png?raw=true" width="150" alt="SCR-13 Organization"></a> | **SCR-13 Organization** | One place for who you are, the people, the Zoom link and registering a meeting. | 15 |
| <a href="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/svg/SCR-14-people-leader.svg"><img src="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/png/SCR-14-people-leader.png?raw=true" width="150" alt="SCR-14 People"></a> | **SCR-14 People** | See who is in the organization and what role each has. | 9 |
| <a href="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/svg/SCR-15-person-leader-to-executive.svg"><img src="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/png/SCR-15-person-leader-to-executive.png?raw=true" width="150" alt="SCR-15 Person (sheet)"></a> | **SCR-15 Person (sheet)** | Change a person's role or remove them. | 11 |
| <a href="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/svg/SCR-16-zoom-needs-reconnecting.svg"><img src="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/png/SCR-16-zoom-needs-reconnecting.png?raw=true" width="150" alt="SCR-16 Zoom connection"></a> | **SCR-16 Zoom connection** | Know whether meetings can be received and fix it if not. | 12 |
| <a href="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/svg/SCR-17-not-found.svg"><img src="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/png/SCR-17-not-found.png?raw=true" width="150" alt="SCR-17 Not found"></a> | **SCR-17 Not found** | Show the same screen for something that is gone and something the person may not see. | 3 |
| <a href="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/svg/SCR-18-gate.svg"><img src="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/png/SCR-18-gate.png?raw=true" width="150" alt="SCR-18 Connect Zoom (gate)"></a> | **SCR-18 Connect Zoom (gate)** | Make connecting Zoom the one required step before the app can be used. | 3 |
| <a href="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/svg/SCR-19-conversations-list.svg"><img src="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/png/SCR-19-conversations-list.png?raw=true" width="150" alt="SCR-19 Conversations (Stretch, sheet)"></a> | **SCR-19 Conversations (Stretch, sheet)** | Return to a saved conversation. | 5 |
| <a href="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/svg/SCR-20-zoom-signin.svg"><img src="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/png/SCR-20-zoom-signin.png?raw=true" width="150" alt="SCR-20 Zoom sign-in (demo stand-in, sheet)"></a> | **SCR-20 Zoom sign-in (demo stand-in, sheet)** | Let a tester complete or refuse the Zoom connection without a real Zoom account. | 2 |

## Flows

The specification describes nine flows; each is a short, numbered path through the screens above.

1. Connect Zoom, and repair the link later (SM-01)
2. Register a meeting (SM-02)
3. Read what a meeting produced (SM-03 to SM-05, SM-08)
4. Recover a failed meeting (SM-07)
5. See who has a task and what changed (SM-05, SM-10)
6. Ask a question (SM-12, SM-13)
7. Decide who can see something and who is responsible (SM-09)
8. Manage people (SM-09, SM-16)
9. Follow up in a conversation (SM-14, Stretch)

## Notes on the mockups

- **Stretch.** Conversations (SCR-19) and the leave, remove and transfer actions are Stretch and are marked as such in the index.
- **Demo only.** The Welcome screen (SCR-01), the Zoom sign-in sheet (SCR-20) and the Demo only section of the Organization tab stand in for things a real app would not have; they exist so the prototype can be tested without a live Zoom account.
- **Illustrative states.** Two Stretch files (three "Right now" lines in Ask, and a long passage with Show more) are illustrative; the scripted data cannot produce them.
- **Review status.** The last pass of fixes after the Goldfish 3 review (E-DA version 9 and 29 added screens) was not reviewed by a further fresh reviewer.
