# View UI/UX

**Ingenious Meetings** is a native iPhone app (SwiftUI, iOS 26) for the Meeting-to-Task Assistant. It runs in portrait, in light mode only, and uses the Figtree typeface. This page shows the app as built, with a screenshot of nearly every screen (the Known gaps section lists the exceptions), who sees what, why each screen is designed the way it is, and where the built app differs from the earlier design mockups.

The page was first written when only the design mockups existed. It was last updated on December 11, 2026 to match the app in the repository's `main` branch at commit `3891632` ([source](https://github.com/JackTaylor42/Ingenious/tree/main/frontend/Ingenious)). Since the November 11 version, the app's files moved into feature folders (see [Frontend Layout](Frontend-Layout)), a Calendar section was added to the Account screen, the to-do lists in the task sheets became editable in place, the Ask request began to send the phone's time zone, and Zoom's sign-in began to open in a private web session. The page now also reports the results of the usability test and explains the main design decisions. Every screen section ends with a Source line that links the Swift files implementing it.

- **Specification:** [Exhibit E-DA](LLM-Exhibits#exhibit-e-da-ux-interactions-specification-ios), version 9. It describes the design the app was built from.
- **Design mockups:** [Exhibit E-DB](LLM-Exhibits#exhibit-e-db-screen-mockups-for-usability-testing-index), 242 screen files. They are listed in [Design mockups (E-DB) and what became of each](#design-mockups-e-db-and-what-became-of-each).
- **Expert reviews of the design:** [G-DA](LLM-Exhibits#exhibit-g-da-summary-of-all-goldfish-1-output-usability-critique-of-e-da), [G-DB](LLM-Exhibits#exhibit-g-db-summary-of-all-goldfish-2-output-product-quality-audit-of-e-da) and [G-DC](LLM-Exhibits#exhibit-g-dc-summary-of-all-goldfish-3-output-review-of-the-e-db-mockups-against-e-da). These were run by fresh model reviewer sessions before any participant used the design. They are not test results. See [Usability evidence](#usability-evidence).
- **Usability test results:** two participants, 13 tasks, on the Figma prototype. The numbers, the interview findings and the four changes they led to are in [Usability evidence](#usability-evidence). Best-of video: [https://youtu.be/kjxPk03KP-A](https://youtu.be/kjxPk03KP-A).
- **Demo video of the app (Skeletal Product):** [https://youtu.be/fIae0eVIfzA](https://youtu.be/fIae0eVIfzA), up to 7 minutes. Each feature is named, then shown working. It covers account, organization, people, meetings, tasks and Zoom. The Calendar section was added later and is not in it.
- **Figma file** (E-DB mockups and the 13 usability-test workflows, view only): [editable file](https://www.figma.com/design/lZgId19xmFJ3PXgLBLcVNG) and [one-screen presentation](https://www.figma.com/proto/lZgId19xmFJ3PXgLBLcVNG/Ingenious-Meetings?node-id=2-2&starting-point-node-id=2%3A2&scaling=scale-down&hide-ui=1).
- **Usability test pilot run video:** [https://youtu.be/d919dMoN_Qw](https://youtu.be/d919dMoN_Qw).

**About the screenshots.** They were taken between November 8 and 11, 2026 in the iOS Simulator (iPhone 17 Pro) from the built app, running against a local test server with made-up sample data: an organization called Ingenious with a leader (Ingenious Admin), two executives (Sam Rivera, Priya Nair) and one member (Jordan Lee). The screenshots show the leader's view, because that role sees the most; the one exception is the Ask answer, which comes from the deployed server. Zoom was not connected on the test server. The screenshots are 1206 by 2622 pixels, reduced to 600 pixels wide. They were not retaken after the later changes listed above, so the Calendar section has no image and the two Account images predate it. [Known gaps on this page](#known-gaps-on-this-page) lists what each image does and does not show.

## Contents

1. [What changed since the mockups](#what-changed-since-the-mockups)
2. [UI flow map](#ui-flow-map)
3. [Rules that apply to every screen](#rules-that-apply-to-every-screen)
4. [Who sees what, by role](#who-sees-what-by-role)
5. [Screens](#screens): [Welcome](#welcome), [Meetings](#meetings-list), [Register a meeting](#register-a-meeting-sheet), [Meeting detail](#meeting-detail), [Get Zoom summary](#get-zoom-summary-sheet), [Processing details](#processing-details), [Who can see this (meeting)](#who-can-see-this-meeting-sheet), [Tasks](#tasks-list), [New task](#new-task-sheet), [Task detail](#task-detail-and-its-edit-sheets), [History](#history), [Ask](#ask), [Organization](#organization), [People](#people-and-manage-sheet), [Switch organization](#switch-organization-join-and-create), [Account](#account), [Calendar](#calendar)
6. [Design mockups (E-DB) and what became of each](#design-mockups-e-db-and-what-became-of-each)
7. [Usability evidence](#usability-evidence)
8. [Design decisions and why](#design-decisions-and-why)
9. [Flows](#flows)
10. [Known gaps on this page](#known-gaps-on-this-page)

## What changed since the mockups

The mockups (E-DA version 9 and E-DB) were drawn before the app and the backend existed. Most of the structure survived: four tabs, the same list-to-detail pattern, sheets for edits, status shown as a word and a symbol, and role-based controls. These are the main differences and the reason for each.

| Area | Earlier design (E-DA, E-DB) | Built app | Why it changed |
| --- | --- | --- | --- |
| Signing in | Welcome listed three demo users. No sign-up or passwords. | Welcome has Sign in and Create account, with first and last name, username and password (8 to 20 characters, no spaces), and a Server address field. A notice appears when a session ends. | The backend now has accounts and sessions. E-DA left accounts out on purpose. |
| Zoom connection | A required step (gate) before the app could be used, plus a Zoom connection screen. | Optional. It lives on the Account page, and each Zoom action offers Connect Zoom when the server says authorization is needed. Zoom's sign-in page opens in a private web session that shares no cookies with Safari. | Only executives need Zoom, to register meetings and fetch summaries. The server has no call that reports whether Zoom is connected, so the app cannot check it up front. The Account page remembers a successful connection on the device. The private session was added because the browser's saved cookies were getting in the way of reconnecting. |
| Registering a meeting | One form: 9 to 11 digit number, optional title, audience. | Enter the number, tap Find meeting, choose the match, then name it and pick the audience. | The server looks the meeting up in the host's Zoom account and returns candidates. |
| Meeting status | Waiting for transcript, Processing, Ready, Problem. | Waiting, Fetching, Needs summary, Ready, Problem. | Getting a summary now takes two manual executive steps: Get Zoom summary, then Create summary. The server reports only pending, ready or error for each step, so there is no progress percentage. A usability test participant also could not tell whether a transcript was still processing, finished or failed, so every state is now a word. |
| Fixing a failed meeting | One Process again button, with a table of who may use it and when. | Get Zoom summary and Create summary, shown to executives and the leader. | The server has two separate steps, and both can fail. |
| Task states | Open, In progress, Done. | Todo and Completed. | The server stores only incomplete and complete. The Figma usability-test workflows still show three sections. In the test a participant read an open task as completed, so the lists are labeled sections with "None" under an empty one. |
| Editing a task | Only assignees could be changed by hand. | Executives and the leader can mark complete or reopen, and change the due date, people, overview, to-dos and visibility. They can also create and delete tasks. The to-dos are text fields that can be edited in place, deleted and, in the To-dos sheet, reordered. | The server has an endpoint for each of these. The to-do rows were plain text until November 12, when editing in place was added. |
| Ask | Cited answers with a Sources list, example questions, a Conversations list (Stretch). | Streamed text answers. No sources, no examples, no conversation list. The assistant now searches the meeting and task records the person may see, and the app sends the phone's time zone with each question. | The chat service streams text only. It finds passages and reads task histories and meeting summaries on the assistant's behalf, but it sends no sources to the app, so there is nothing to list or open. |
| Not found screen | One Not found screen for items that are gone or hidden. | A "Couldn't load this." screen with the server's sentence and Try again. | Not built. The app shows the server's plain-language error instead. |
| Organization tab | People, Zoom connection, Register a meeting, a Demo only section. | People, Switch organization, Account, and Leave or Delete organization. | Real accounts replaced the demo controls. Registering lives only on Meetings. |
| Organizations | Not designed (one fixed organization). | Join, create, switch, leave and delete. | The backend supports them. |
| Adding people | Left out. | An Add people row that opens the iOS share sheet with an invite. | The server only lets a person join an organization themselves, so the app sends an invite instead. |
| Look | System font, blue for tappable things, dark mode followed the system but was untested. | Figtree, an indigo accent, soft corners, light mode only. | The Direction A style sheet chosen on November 2, 2026. See [Rules that apply to every screen](#rules-that-apply-to-every-screen). |
| Notices | Tab badges only. | Tab badges only, but the Tasks badge clears one task at a time as each task is opened. | The app counts tasks that have not been opened yet. |
| Calendar | Not designed. The Story Map listed Google Calendar sync as out of scope (Exhibit E-H). | A Calendar section on the Account page: a switch, a choice of calendar on the phone, and a one-way export of meetings and of the person's Todo tasks that have a due date. See [Calendar](#calendar). | Added after the agreed Story Map, with the instructor's permission. The phone already syncs its calendars with a Google account, so the app needs no Google sign-in and no backend change. |
| Changes from the usability test | The prototype the two participants used. | Four changes: labeled task sections with "None" under an empty one, a Decisions heading, a progress bar while Zoom's summary is fetched, and a bold, larger Created date in History. | The test showed where participants stumbled. One change, the download time estimate, was only partly carried over. See [Usability evidence](#usability-evidence). |

## UI flow map

Each box is a screen of the built app, or a section of one. Rounded boxes are sheets. An arrow is a tap. The app never switches tabs by itself, so each tab keeps its own stack of screens and Back returns to the screen before.

The figure shows the whole app at a glance: signing in, the four tabs with their main screens and sheets, and, along the bottom, the calendar sync path that starts on the Account screen. The map after it lists every screen and sheet.

![The final UI/UX flow: Welcome, the four-tab bar with its screens and sheets, and the calendar sync path](images/ux-flow-final.png)

```mermaid
flowchart TD
    W["Welcome<br/>Sign in or Create account"]
    W -->|"in an organization"| TAB["Tab bar"]
    W -->|"no organization"| NO["No organization<br/>Join or create one"]
    NO --> JOIN["Join an organization"]
    NO --> CREATE(["New organization sheet"])
    NO --> AC
    JOIN --> TAB
    CREATE --> TAB

    TAB --> M["Meetings"]
    TAB --> T["Tasks"]
    TAB --> A["Ask"]
    TAB --> O["Organization"]

    M --> REG(["Register a meeting sheet"])
    M --> MD["Meeting detail"]
    MD --> PD["Processing details"]
    MD --> GZ(["Get Zoom summary sheet"])
    MD --> MV(["Who can see this sheet"])
    MD --> TK
    REG --> ZW["Zoom sign-in<br/>web session"]
    GZ --> ZW

    T --> NT(["New task sheet"])
    T --> TK["Task detail"]
    TK --> HI["History"]
    TK --> ES(["Edit sheets: Due date, People,<br/>Overview, To-dos, Who can see this"])

    O --> PE["People"]
    PE --> PM(["Manage person sheet"])
    PE --> INV(["Add people<br/>iOS share sheet"])
    O --> SW["Switch organization"]
    SW --> JOIN
    SW --> CREATE
    O --> AC["Account"]
    AC --> ZW
    AC --> CAL["Calendar section<br/>switch, iOS permission prompt,<br/>choose a calendar"]
    AC -->|"Sign out or Delete account"| W
    O -.->|"Leave or Delete organization, if it was the last one"| NO
    TAB -.->|"session ended"| W
```

<details>
<summary>The same map as an outline, in case the diagram does not render</summary>

```
Welcome (Sign in / Create account)
  -> signed in, in an organization -> Tab bar
  -> signed in, no organization -> No organization
       Join an organization (search, tap Join) -> Tab bar
       Create an organization (sheet) -> Tab bar
       Account
Tab bar
  Meetings
    Register a meeting (sheet; executives and leader)
      Zoom sign-in (web session, only if Zoom is not connected)
    Meeting detail
      Processing details
      Tasks from this meeting -> Task detail
      Get Zoom summary (sheet; executives and leader)
      Who can see this (sheet; executives and leader)
      Delete meeting (alert; executives and leader)
  Tasks
    New task (sheet; executives and leader)
    Task detail
      History
      Edit sheets: Due date, People, Overview, To-dos, Who can see this (executives and leader)
      Delete task (alert; executives and leader)
  Ask
  Organization
    People
      Add people (share sheet; executives and leader)
      Manage person (sheet; as allowed by role)
    Switch organization -> Join an organization, Create an organization (sheet)
    Account
      Connect Zoom / Reconnect Zoom (private web session)
      Calendar: Add to my calendar switch (iOS permission prompt), Calendar choice
      Sign out, Delete account
    Leave organization (alert), Delete organization (leader only, alert)
Any screen: when the server says the session ended, the app returns to Welcome.
```

</details>

## Rules that apply to every screen

These are what the code does today. Where a rule came from the earlier design, the source is named.

| Rule | In the app | Source and reason |
| --- | --- | --- |
| Four tabs | Meetings, Tasks, Ask, Organization. Each tab has its own navigation stack. Detail screens push onto the tab you are in. The app never switches tabs by itself. | E-DA rule 2. G-DB round 1 found a forced tab switch in the first design. |
| Sheets for edits | A sheet has Cancel on the left, a title, and one confirming action on the right (Save, Create, Register, Get). The confirming action stays disabled until the sheet has what it needs: a change, a choice or a name. On success the sheet closes and the screen behind it already shows the new value. | E-DA rule 10. G-DA round 1 found that sheets saved in different ways. |
| Failures | A red line at the top of the screen or sheet shows the server's own sentence. The sheet stays open. Screens that load data show "Couldn't load this." with Try again. | E-DA rule 8. |
| Destructive actions | Red text. Delete meeting, Delete task, Delete or Leave organization, Delete account, Transfer leadership and Remove from organization each ask once in an alert that names the item and what will be lost. | E-DA rules 10 and 14. |
| Status | A word and a symbol: Waiting (clock), Fetching (circling arrows), Needs summary (document), Ready (check), Problem (warning triangle, red). Tasks show Todo or Completed with a circle or filled check. Red marks only problems, overdue dates and destructive actions. | E-DA rule 14. Color is never the only cue. |
| Tags | "Executives only", "For you" and "Current" are small rounded labels. | E-DA rule 3. |
| Notifications | Only the two tab badges. Meetings shows the number of Problem meetings you registered. Tasks shows the number of Todo tasks assigned to you that you have not opened. Those rows carry a "For you" tag. | E-DA rule 16. G-DB round 1 asked for the badge and the tag. |
| Hidden means absent | A control a person has no right to use is not drawn. A member sees no Register row, no New task row, no Executive controls, no Edit buttons and no Manage labels. The server removes anything a member may not see. | E-DA rules 12 and 13. G-DA round 1 found this rule contradicted in several screens, and it was fixed in the design. |
| Origins | A task's History names the meeting a change came from. If the server leaves the title out because the person may not see that meeting, the app shows "From a meeting". | E-DA rule 13. |
| Refreshing | Pull to refresh on the Meetings, Tasks, People, Organization and Switch organization lists and on Meeting detail and Task detail. There is no automatic polling. | E-DA rule 9 asked for polling every 10 seconds. It was not built. |
| Keyboard | Tapping anywhere outside a text field closes the keyboard, on every screen and sheet. | Partner feedback, November 10. |
| Type | Figtree in four weights, scaled with Dynamic Type. Row titles are SemiBold 17. Secondary text is 13 to 15. Tab bar labels use the system font. | Direction A style sheet. E-DA specified the system font. |
| Color | Indigo `#4338CA` for tappable text, near-black `#17172B` for text, gray `#5C5C70` for secondary text, red `#D70015` for danger. Contrast was checked against WCAG AA: secondary text on white is 6.5 to 1, the indigo accent on white is 7.9 to 1, red on white is 5.4 to 1. | Direction A style sheet. The earlier chevron gray and warning orange were darkened because both were under 3 to 1. |
| Light mode only | The app forces light mode. | E-DA rule 6 said dark mode followed the system and was not tested. The build removed the untested case. |
| Permissions | The app asks iOS for calendar access only when the person turns on Add to my calendar, never at launch. The prompt says what the app will do: "Ingenious adds your meetings and your tasks with a due date to the calendar you choose." | iOS requires a usage sentence for calendar access; the app's `Ingenious-Info.plist` holds it. Asking at the moment of use means a person who never wants the feature is never asked. |

## Who sees what, by role

The app hides controls by role. The server decides which meetings and tasks a person may read and refuses actions the role does not allow, so hiding a control is a convenience and not the security rule.

| Screen or control | Member | Executive | Leader |
| --- | --- | --- | --- |
| Meetings and tasks listed | Only those visible to Everyone | All | All |
| "Executives only" tag on rows | Never shown (such rows are not sent) | Shown | Shown |
| Register a meeting row | Absent | Yes | Yes |
| Meeting detail: summary, tasks, Processing details | Yes, for visible meetings | Yes | Yes |
| Meeting detail: Executive controls (Get Zoom summary, Create summary, Who can see this, Delete meeting) | Absent | Yes | Yes |
| New task row | Absent | Yes | Yes |
| Task detail: read all fields and History | Yes, for visible tasks | Yes | Yes |
| Task detail: Mark complete, Edit buttons, Assign, Who can see this, Delete task | Absent | Yes | Yes |
| Ask | Yes | Yes | Yes |
| People: Add people row | Absent | Yes | Yes |
| People: Manage a person | Absent (rows are not tappable) | Members only | Everyone except yourself |
| Manage sheet: change role, Transfer leadership | Not reachable | Not shown (an executive sees "Member" and Remove) | Yes |
| Remove from organization | Not reachable | Members only | Members. An executive must first be set to Member and saved. |
| Organization: Leave | Yes (red) | Yes (red) | Greyed, with "Transfer leadership first, in People." |
| Organization: Delete organization | Absent | Absent | Yes (red) |
| Switch organization, Account, Sign out, Delete account | Yes | Yes | Yes. The server refuses Delete account while you lead an organization. |
| Connect or Reconnect Zoom | Yes | Yes | Yes |
| Calendar: Add to my calendar, choose a calendar | Yes | Yes | Yes. The export copies only the meetings the person can already see and the tasks assigned to them. |

The earlier design also split recovery of a failed meeting by who registered it. The built app does not: every executive and the leader sees the same two buttons.

## Screens

Each section opens with a short description of the screen in ordinary prose. It then lists what is on the screen, what each role sees, why the screen is designed this way, and what differs from the mockups, and it ends with a Source line that links the Swift files that implement the screen. "E-DA SCR-nn" names the screen in the specification. The file links point to the `main` branch of the [code repository](https://github.com/JackTaylor42/Ingenious); [Frontend Layout](Frontend-Layout) explains the folders.

### Welcome

Welcome is the first thing a signed-out person sees. They choose Sign in or Create account, fill a short form and tap one button. The app then takes them to their organization's tabs or, if they belong to none, to a screen where they can join or create one. The screen is kept small so that signing in takes as little reading as possible, and when something goes wrong the reason appears at the top of the form in the server's own words.

<p>
<img src="images/ui-01a-welcome-sign-in.png" width="220" alt="Welcome screen on Sign in, empty fields">
<img src="images/ui-01b-welcome-session-ended.png" width="220" alt="Welcome screen with the notice Your session ended. Sign in again.">
<img src="images/ui-02-welcome-create-account.png" width="220" alt="Welcome screen on Create account, with first name, last name, username, password and the password rule">
</p>

- **On the screen.** The title Ingenious Meetings, a Sign in / Create account control, an Account section (Username and Password; First name and Last name are added on Create account), a button, and a Server section with the server address. Create account shows "Passwords are 8 to 20 characters with no spaces." The button stays disabled until every field is filled. A red line shows the server's reason when a request fails, or "Your session ended. Sign in again." after a session ends. Create account signs the person in when it succeeds.
- **Details.** Switching between Sign in and Create account clears every field, so one form never pre-fills the other. The fields carry no autofill hints. The password is kept in memory and cleared after a successful sign in. The session ticket is kept in memory only.
- **By role.** Not applicable. Nobody is signed in yet.
- **Why.** The StoryMap starts after sign-in, so the design used a demo list. The backend then added accounts, so the app needed real fields. A Server address field lets the same build talk to the deployed server or a local one.
- **Differs from the design.** E-DA SCR-01 was a list of demo users with no text fields. SCR-18 (the Zoom gate) and SCR-20 (the Zoom sign-in stand-in) did not carry over; see [Account](#account).
- **Source:** [Account/WelcomeScreen.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Account/WelcomeScreen.swift), [App/AppModel.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/App/AppModel.swift) (sign in, create account and ending a session) and [App/IngeniousApp.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/App/IngeniousApp.swift) (`RootView`, which shows Welcome when no one is signed in).

### Meetings (list)

Meetings is the first tab and the place an executive starts. Without opening anything, it tells the person which meetings exist and whether each one has been turned into a summary and tasks yet. An executive who wants to add a meeting taps the labeled row at the top, and everyone else simply reads the list.

<img src="images/ui-03-meetings-list.png" width="240" alt="Meetings tab: Register a meeting row, then five meetings with status and date, and tab badges 2 and 2">

- **On the screen.** Large title Meetings. A **Register a meeting** row at the top ("Add a past or upcoming Zoom meeting you host."). Then one row per meeting, newest first: title, status (word and symbol), date and time, and an "Executives only" tag where it applies. The Meetings tab shows a badge with the number of Problem meetings you registered. Pull to refresh. Empty list: "No meetings yet."
- **By role.** Members see only meetings visible to Everyone and never see the Register row. Executives and the leader see every meeting and the Register row.
- **Why.** E-DA SCR-02: the status on each row answers "has this been processed?" without opening the meeting. The Register action is a labeled row and not a toolbar plus button because partner feedback on November 10 said executives could not find the plus button. The earlier mockup had a plus at the top right.
- **Differs from the design.** The "Zoom needs reconnecting" banner and the "Just registered" tag were not built. The status words changed (see [What changed](#what-changed-since-the-mockups)).
- **Source:** [Meetings/MeetingsScreen.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Meetings/MeetingsScreen.swift), [Meetings/StatusLine.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Meetings/StatusLine.swift), [Meetings/MeetingModels.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Meetings/MeetingModels.swift) (the status words and symbols), [Meetings/MeetingActions.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Meetings/MeetingActions.swift) (loading and the Problem badge count) and [App/IngeniousApp.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/App/IngeniousApp.swift) (the tab bar).

### Register a meeting (sheet)

Registering tells Ingenious which Zoom meeting belongs to the organization. The person types the number from the Zoom invite and the app asks the server to find it in their Zoom account. They then confirm which match they meant, name it and choose who may see what it produces. Splitting the sheet into find, choose and name keeps each step small, and lets the server's answer, not the person's typing, decide what gets registered.

<img src="images/ui-04-register-meeting.png" width="240" alt="Register a meeting sheet with a Meeting number field and a Find meeting button">

- **On the screen.** Cancel, the title, and Register (disabled until a meeting is chosen and its title is not blank). A **Zoom meeting** section with the meeting number (number pad) and **Find meeting**. The footer reads "The number from the Zoom invite. Finds meetings you host, past or upcoming, from the start of last month." Spaces and dashes in the number are ignored.
- **After Find meeting.** A "Choose the meeting" list shows each match with its start time and a "Past" label for meetings already held. If exactly one matches, it is selected. If none match: "No meetings match." Once a meeting is chosen, a **Name in Ingenious** field (starting from Zoom's title) and a **Who can see this** control (Everyone by default, or Executives only) appear. If Zoom is not connected, "Zoom authorization required." appears with a Connect Zoom button, and the search runs again after connecting.
- **By role.** Executives and the leader only. Members never reach it.
- **Why.** E-DA SCR-03 and the Trello card [Create/Delete/Read a Meeting](https://trello.com/c/E6ocLd7R/69-create-delete-read-a-meeting) (first-map id SM-02): a meeting has one owning organization and one audience, and everything made from it inherits them. The two-step find-then-choose flow follows the server, which checks the number against the host's Zoom account. Letting the executive pick the audience at registration keeps the safe choice visible from the start.
- **Differs from the design.** The design validated a 9 to 11 digit number on Register and showed the number errors under the field. The app shows the server's sentence in the red line.
- **Source:** [Zoom/RegisterMeetingSheet.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Zoom/RegisterMeetingSheet.swift), [Zoom/ZoomActions.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Zoom/ZoomActions.swift), [Zoom/ZoomModels.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Zoom/ZoomModels.swift) and the shared sheet frame [Shared/EditSheet.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Shared/EditSheet.swift).

### Meeting detail

Meeting detail is where a meeting record is read. What it shows depends on how far the meeting has got. Before and during processing it says what is happening and what an executive can do next. Once the summary exists it leads with the tasks that came out of the meeting, followed by the decisions, topics and people mentioned. The same screen holds the executive's controls, set apart under their own heading so that nobody mistakes them for content.

<p>
<img src="images/ui-05a-meeting-ready.png" width="200" alt="Meeting detail for a Ready meeting: tasks from this meeting">
<img src="images/ui-05b-meeting-ready-scrolled.png" width="200" alt="The same meeting scrolled: decisions, topics, people mentioned, Processing details, Executive controls">
<img src="images/ui-06-meeting-waiting.png" width="200" alt="A Waiting meeting with the message No summary yet">
<img src="images/ui-07-meeting-fetching.png" width="200" alt="A Fetching meeting with a progress bar">
<img src="images/ui-08-meeting-problem.png" width="200" alt="A Problem meeting: Summary couldn't be created, with Executive controls">
</p>

- **On the screen.** Inline title Meeting, then the meeting's title, status and date. By status:
  - **Waiting.** "No summary yet. An executive can get its Zoom summary here once the meeting has ended."
  - **Fetching.** "Fetching Zoom's summary" with a moving bar.
  - **Needs summary.** "Zoom's summary is saved. Topics, decisions and tasks appear after an executive creates the summary." While creating: "Creating the summary" with a bar.
  - **Problem.** A card: "Zoom's summary couldn't be fetched." with "An executive can try again with Get Zoom summary.", or "Summary couldn't be created." with "...Create summary."
  - **Ready.** **Tasks from this meeting** (name, state with symbol, due date, people), then **Decisions**, **Topics** and **People mentioned**. A list the server cannot supply shows "This isn't available right now."
  - Every status ends with a **Processing details** row.
- **Executive controls** (executives and leader). **Get Zoom summary** (until the summary is ready), **Create summary** (once Zoom's summary is saved and the summary is not ready; its note reads "Turn Zoom's saved summary into topics, decisions and tasks.", and "This can take up to two minutes." while it runs), **Who can see this** with the current audience on the right, and **Delete meeting**. Delete asks: "This permanently deletes the meeting record. Its tasks and their history stay."
- **By role.** Members see everything above except Executive controls, and only for meetings visible to Everyone.
- **Why.** E-DA SCR-04. Tasks come first because they are the point of the meeting record. Problems are shown as a card with the next step named, so the person is not left guessing (G-DB round 1 found no reaction to a failure for whoever added the meeting). The section is headed Decisions because a test participant struggled to find an event date in a section the prototype first called Summaries. The moving bar while Zoom's summary is fetched answers a test participant who could not tell whether a transcript download was running, finished or failed. See [Usability evidence](#usability-evidence).
- **Differs from the design.** The design offered one Process again button and a per-role recovery table. The built recovery is the two executive buttons, because the backend has two steps. The "New" and "Updated" task tags and the "Changed:" line were not built; History shows changes instead. The bar has no "time left" line, because the server reports only pending, ready or error.
- **Source:** [Meetings/MeetingDetailScreen.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Meetings/MeetingDetailScreen.swift), [Meetings/MeetingActions.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Meetings/MeetingActions.swift), [Meetings/MeetingModels.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Meetings/MeetingModels.swift), the status line [Meetings/StatusLine.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Meetings/StatusLine.swift) and the moving bar (`IndeterminateBar`) in [Shared/Components.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Shared/Components.swift).

### Get Zoom summary (sheet)

This sheet is an executive's first manual step after a meeting ends. It lists the sessions Zoom has on record for the meeting number and asks which one was the meeting. One tap then saves Zoom's summary and starts the Ingenious summary. The sheet reports each stage in words, because the whole operation can take up to two minutes and a silent wait would look like a freeze.

<img src="images/ui-09-zoom-summary-sheet.png" width="240" alt="Zoom summary sheet showing Zoom authorization required and a Connect Zoom button">

- **On the screen.** Cancel, the title Zoom summary, and Get. The list shows each ended Zoom session for the meeting (start time and "Ended" time), or "No ended sessions since the start of last month." The footer reads "Choose the session that was this meeting. Ingenious saves Zoom's summary, then creates topics, decisions and tasks from it." Tapping Get shows "Fetching Zoom's summary…", then "Creating the summary and tasks. This can take up to two minutes." If the second step fails, the sheet says "Zoom's summary was saved, but the Ingenious summary failed:" and the reason.
- **The screenshot** shows the state when Zoom is not connected: "Zoom authorization required." and a **Connect Zoom** button. The session list needs a connected Zoom account and was not captured.
- **By role.** Executives and the leader only.
- **Why.** One Zoom meeting number can have several ended sessions, so the executive picks the right one. Get runs both steps in one tap.
- **Differs from the design.** New. The design assumed the transcript arrived by itself.
- **Source:** [Zoom/ZoomSummarySheet.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Zoom/ZoomSummarySheet.swift), [Zoom/ZoomActions.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Zoom/ZoomActions.swift), [Zoom/ZoomConnection.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Zoom/ZoomConnection.swift) (the Connect Zoom button) and [Zoom/ZoomModels.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Zoom/ZoomModels.swift).

### Processing details

Processing details answers the question "what happened to this meeting?" for anyone who can see it. It reports each of the two processing steps in a word, says how many tasks were created and who registered the meeting, and, for the one case where a task is deliberately left out, names the task and says why.

<img src="images/ui-10-processing-details.png" width="240" alt="Processing details: Zoom summary Saved, Ingenious summary Done, 5 created 0 changed, registered by, and one skipped task">

- **On the screen.** The meeting's title and date; **Zoom summary** (Saved, Couldn't be fetched, Fetching, or Not fetched yet); **Ingenious summary** (Done, Failed, Not created yet, or Not started); **Tasks found** ("5 created, 0 changed"); **Registered by**; and **Skipped tasks**. Skipped tasks explains: "An executives-only meeting can't give tasks to Members, so tasks assigned to one weren't created." It lists each skipped task with "For <people> · Due <date>", or "None".
- **By role.** Everyone who can see the meeting can open it.
- **Why.** E-DA SCR-05. G-DB round 1 found the processing report too thin. The skipped-task list explains the one case of a missing task that the server reports.
- **Differs from the design.** The design had Transcript, Summary, Items left out and Not applied rows with per-reason sentences. The server now returns a status for each step and the skipped-task list only.
- **Source:** [Meetings/ProcessingDetailsScreen.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Meetings/ProcessingDetailsScreen.swift) and [Meetings/MeetingModels.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Meetings/MeetingModels.swift).

### Who can see this (meeting sheet)

This sheet lets an executive decide whether Members can see a meeting at all. The choice can also take people off the meeting's tasks, so the sheet lists those tasks and names the people who would lose them before Save is enabled. The aim is that nobody changes who can read leadership content without first seeing what the change does.

<img src="images/ui-11-meeting-visibility.png" width="240" alt="Who can see this sheet for a meeting, with the apply-to-tasks switch on and two tasks listed">

- **On the screen.** Cancel, the title, and Save. The meeting's name, a control for Everyone or Executives only, and a switch **Also apply to tasks linked to this meeting**. A sentence appears when the choice changes ("Members will no longer see this meeting at all." or "Everyone in the organization will be able to read this meeting."). With the switch off: "Tasks linked to this meeting keep who can see them." With it on, a **These tasks also change** list names each task and says "Removes <names>" or "No one removed". Save works only when the audience changed, or the switch is on and the list is not empty. The list is loaded from the server before anything is saved.
- **By role.** Executives and the leader only.
- **Why.** E-DA SCR-09 and the Trello cards [Role-Based Visibility](https://trello.com/c/HQGcqCbC/1-role-based-visibility), [Change Task Visibility](https://trello.com/c/NRMyAW3i/80-change-task-visibility) and [Change Meeting Visibility](https://trello.com/c/1g5FvNuN/94-change-meeting-visibility) (first-map ids SM-06 and SM-09): visibility is the control that makes the app safe for leadership content, so the consequence is shown before Save. G-DB round 1 asked for the "also apply to tasks" choice.
- **Differs from the design.** The preview is a list of tasks and the people each change would remove. It does not repeat the full-sentence summary the mockup showed.
- **Source:** [Meetings/MeetingAudienceSheet.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Meetings/MeetingAudienceSheet.swift), [Meetings/MeetingActions.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Meetings/MeetingActions.swift) and the shared sheet frame [Shared/EditSheet.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Shared/EditSheet.swift).

### Tasks (list)

Tasks is where a person finds out what work is theirs and where it stands. It lists the work in two groups, what still needs doing and what is finished, and one control narrows the list to the person's own tasks. Executives and the leader also see a labeled row for adding a task by hand. Each task is one row that shows its name, due date and people, so the person can judge the whole list without opening anything.

<p>
<img src="images/ui-12-tasks-all.png" width="240" alt="Tasks tab, All tasks, with the New task row and the Todo section open">
<img src="images/ui-13-tasks-mine.png" width="240" alt="Tasks tab, My tasks, with two Todo tasks and a collapsed Completed section">
</p>

- **On the screen.** Large title Tasks. A **All tasks / My tasks** control. A **New task** row ("Add a task by hand."). Two sections, **Todo** (open by default) and **Completed** (collapsed), each with a count and a chevron; an empty section shows "None". Each row has the task name, a "For you" tag if it is newly assigned to you, the due date ("Overdue" in red when a Todo task is past due), the people by first name or "No one assigned", and an "Executives only" tag. Todo is sorted by due date, soonest first, with no date last. Completed is sorted by due date, latest first. Pull to refresh.
- **By role.** Members see only tasks visible to Everyone and no New task row. The Tasks tab badge counts Todo tasks assigned to you that you have not opened.
- **Why.** E-DA SCR-06. Two groups keep what still needs doing at the top and finished work out of the way, and "My tasks" answers "what is mine?" in one tap. Each group is a labeled section, with "None" under an empty one, because a test participant read an open task as completed when the prototype did not label its groups clearly (see [Usability evidence](#usability-evidence)).
- **Differs from the design.** The design had three groups (Open, In progress, Done). The server stores only incomplete and complete, so there are two. This also differs from the Figma usability-test workflows, which still show three. The row no longer shows a state word because the section already says it.
- **Source:** [Tasks/TasksScreen.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Tasks/TasksScreen.swift), [Tasks/TaskRow.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Tasks/TaskRow.swift), [Tasks/TaskActions.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Tasks/TaskActions.swift) (loading, the For you test and the badge count) and [Tasks/TaskModels.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Tasks/TaskModels.swift).

### New task (sheet)

New task lets an executive add work that the meeting summary missed. It is one form in a sheet. A name is the only required field, and everything else (who can see it, an overview, a due date, to-dos and people) can be filled in now or edited later from the task's own screen.

<img src="images/ui-14-new-task.png" width="240" alt="New task sheet with name, audience, overview, due date, to-dos and people">

- **On the screen.** Cancel, the title, and Create (disabled until the name is not blank). A **Name** field ("What needs to happen?"), **Who can see this** (Everyone or Executives only; Everyone by default), an optional **Overview**, a **Due date** switch that opens a date picker, a **To-dos** list, and a **People** list where tapping a person checks them. Each to-do is a text field that can be edited in place. An **Add** button appends a new one, swiping a row deletes it, and an **Edit** button in the section header shows delete buttons. Blank to-dos are dropped when the task is created. The screenshot was taken before the Edit button was added.
- **By role.** Executives and the leader only.
- **Why.** Tasks otherwise come only from meeting summaries, so an executive could not add one the summary missed.
- **Differs from the design.** New. E-DA left manual task creation out. Known gap: the People list shows everyone, including members, even when Executives only is chosen. The server refuses a member on an executives-only task and the sheet then shows the server's sentence.
- **Source:** [Tasks/CreateTaskSheet.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Tasks/CreateTaskSheet.swift), [Tasks/TaskActions.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Tasks/TaskActions.swift) (`createTask`) and the shared sheet frame [Shared/EditSheet.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Shared/EditSheet.swift).

### Task detail and its edit sheets

Task detail shows one task in full, one field per row, and puts the action for each field beside it. A Member reads the whole task and sees no buttons. An executive or the leader sees Mark complete, an Edit or Assign button on each field, and a separate Executive controls group for the audience and for deleting the task. Each edit opens its own small sheet, so a person changes one thing at a time and sees the result on the screen they came from.

<p>
<img src="images/ui-15-task-detail.png" width="220" alt="Task detail for Book the venue with State, Due date, People, Overview, To-dos, History and Executive controls">
<img src="images/ui-16-task-assign.png" width="220" alt="Assign people sheet; Jordan Lee is listed under Executives only">
<img src="images/ui-17-task-visibility.png" width="220" alt="Who can see this sheet for a task, with Everyone chosen and its consequence sentence">
</p>

- **On the screen.** Inline title Task, then the task name and these rows: **State** (Todo or Completed; **Mark complete** or **Reopen**), **Due date** (**Edit**), **People** (**Assign**), **Overview** (**Edit**), **To-dos** (**Edit**), **History · N entries**, and, for executives and the leader, **Executive controls** with **Who can see this** and **Delete task**. Delete asks: "This permanently deletes the task and its history. Meetings it came from stay." Opening a task marks it as seen, which lowers the Tasks badge.
- **Edit sheets.** Mark complete and Reopen act at once. Every other edit opens a sheet with Cancel and Save, and Save stays disabled until something changes: **Due date** (a calendar, and a red Clear due date), **Assign people** (checkmarks; on an executives-only task members are listed greyed under "Executives only"), **Overview**, **To-dos** (each row is a text field to edit in place, Add appends one, swiping a row deletes it, and Edit shows delete buttons and drag handles to reorder) and **Who can see this** (Everyone or Executives only; choosing Executives only says which members will be removed from the task and that the removal goes into History).
- **By role.** Members read every field and History but see no buttons and no Executive controls.
- **Why.** E-DA SCR-07, SCR-09 and SCR-10, and the Trello cards [Change Task Visibility](https://trello.com/c/NRMyAW3i/80-change-task-visibility) and [Task History](https://trello.com/c/kv9Qbzs0/84-task-history) (first-map ids SM-09 and SM-10). Each field has its own action beside it, so the control sits next to what it changes. Showing the members who would be removed before Save is the rule that "changes to who can see something show a consequence line".
- **Differs from the design.** E-DA let executives change only the assignees, and said state, due date and to-dos came from meetings. The built app also lets them edit those by hand. The Assign sheet has no search field and no Assigned/Others grouping. The screenshots show the leader's view and were taken before the to-do rows became editable; the To-dos sheet has no image.
- **Source:** [Tasks/TaskDetailScreen.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Tasks/TaskDetailScreen.swift), [Tasks/EditTaskSheets.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Tasks/EditTaskSheets.swift) (Overview, To-dos, Due date and Assign people), [Tasks/TaskAudienceSheet.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Tasks/TaskAudienceSheet.swift), [Tasks/TaskActions.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Tasks/TaskActions.swift) and the shared sheet frame [Shared/EditSheet.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Shared/EditSheet.swift).

### History

History shows how a task changed over time and where each change came from. Each entry lists only what changed, so a reader can scan down the list instead of comparing two versions. The oldest entry carries the creation date, in bold type larger than the lines around it, because a test participant opened History and still missed the date when it was subtle.

<img src="images/ui-18-task-history.png" width="240" alt="History for Book the venue with three entries, the top one tagged Current">

- **On the screen.** Inline title History and the task name. Entries, newest first. The top entry carries the tag **Current**. Each entry lists only what changed: "State: Todo → Completed", "Due date: Nov 12 → Nov 14", "Overview updated", "To-dos updated", "Who can see this: Everyone", "People: Sam, Jordan". The oldest entry reads "Created: Oct 28" with a line such as "Todo · Due: Nov 12 · People: Ingenious". Under each entry is its **source**: "Edited by <name> · date" for a manual edit, or the meeting's title and date. Tapping an entry expands it to show State, Overview, Due date, To-dos and People as they were then.
- **By role.** Anyone who can see the task can see its History.
- **Why.** E-DA SCR-08 and the Trello card [Task History](https://trello.com/c/kv9Qbzs0/84-task-history) (first-map id SM-10, dated versions). Showing where each change came from lets a person tell a meeting decision from a manual edit. The changes are worked out by comparing neighbouring entries.
- **Differs from the design.** Close to the design. A source line "Update on Oct 14" became "From a meeting" when the title is hidden. A task's People line uses first names. The "Created" line, in Figtree Bold 20 against 17 for the line under it, is the change the test led to (see [Usability evidence](#usability-evidence)).
- **Source:** [Tasks/TaskHistoryScreen.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Tasks/TaskHistoryScreen.swift), [Tasks/TaskModels.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Tasks/TaskModels.swift), [Tasks/TaskActions.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Tasks/TaskActions.swift) (`taskHistory`) and the type styles in [Shared/Theme.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Shared/Theme.swift).

### Ask

Ask is a plain conversation. The person types a question, and the answer streams in beneath it. The assistant searches the meeting and task records the person is allowed to see, so a question such as who is booking the venue can be answered from summaries and task histories without the person opening either. The app shows the conversation and nothing else: no filters, no modes and no list of sources.

<p>
<img src="images/ui-19-ask-empty.png" width="240" alt="Ask tab empty: Ask about tasks, meetings, and the organization, and a text field">
<img src="images/ui-20-ask-answer.png" width="240" alt="Ask tab with a question bubble and an answer with bold text">
</p>

- **On the screen.** Large title Ask. Empty state: "Ask about tasks, meetings, and the organization." Question bubbles are tinted, answers are gray. While waiting, the answer bubble says "Answering…", then the text streams in. Bold and italic in the answer are shown. A failure appears under the bubble as a red line. The input is a text field ("Ask a question", one to four lines) and an **Ask** button, which stays disabled while the field is empty. A second question while one is running shows "You're still waiting on an answer. Try again when it finishes." Each question carries the phone's time zone, so that "today" or "this Friday" means the person's own day.
- **By role.** The same for everyone. The app adds no filter. The server decides what the assistant may read. It can search passages of meeting summaries and task versions that the person may see (a Member only the items visible to Everyone), read one task's history or one meeting's summary, and look up the person's organizations and their people.
- **Sources.** An answer carries no sources. The assistant does search the person's meetings and tasks, but the server streams only text, an error and a done signal, so the app receives no list of the meetings or tasks that an answer used and cannot open one. Whether an answer names a meeting or task is up to the assistant's own wording.
- **History.** The server keeps one conversation per person across all of that person's organizations and uses it as context for later questions. The app shows only the exchange from the current sign-in and clears it on sign out. Earlier exchanges are not shown again.
- **The screenshot** with an answer is from the deployed server on November 8. It shows a weather question that was used to check streaming and bold text. The local test server has no chat model key, so an answer about meetings could not be captured.
- **Why.** E-DA SCR-11. A question box and a thread is the simplest layout for asking in everyday language. A request can take up to 150 seconds, so the answer streams in and the person can see it start. G-DA round 4 found that an answer from an executives-only meeting could stay on screen after switching users. The app clears the thread on sign out.
- **Differs from the design.** No example questions, no Sources list (SCR-12 is not built), no "Right now" lines, and no Conversations list. The assistant now answers from the person's own meetings and tasks, but the chat service streams text only, so the design's promise that an answer shows where it came from is not met.
- **Source:** [Ask/AskScreen.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Ask/AskScreen.swift), [Ask/AskActions.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Ask/AskActions.swift) (sending the question and reading the stream) and [Ask/AskModels.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Ask/AskModels.swift).

### Organization

Organization is the tab for everything that is not meeting or task work: who is in the organization, which organization is active, the person's own account, and leaving or deleting the organization. Keeping these rows here leaves the other three tabs about the meetings and tasks themselves.

<img src="images/ui-21-organization.png" width="240" alt="Organization tab for Ingenious: People, Switch organization, Account, Leave Ingenious greyed, Delete Ingenious">

- **On the screen.** The large title is the organization's name. Under it: "Signed in as <name> · <role>". Rows: **People** (with the count), **Switch organization**, **Account**. Then **Leave <organization>** (red; asks "You'll be removed from its tasks and lose access to it."). For the leader, Leave is greyed with "Transfer leadership first, in People." and a red **Delete <organization>** appears (asks "This permanently deletes its meetings, tasks and history for everyone. It can't be restored.").
- **By role.** See [Who sees what](#who-sees-what-by-role).
- **Why.** E-DA SCR-13 kept setup actions in one tab so the three working tabs stay about the meeting and task work.
- **Differs from the design.** Registering a meeting and the Zoom connection moved (to Meetings and to Account), and the Demo only section was removed. Renaming an organization is not built, because the server has no call for it.
- **Source:** [Organization/OrganizationScreen.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Organization/OrganizationScreen.swift), [Organization/OrganizationActions.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Organization/OrganizationActions.swift) and [Organization/OrganizationModels.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Organization/OrganizationModels.swift).

### People and Manage sheet

People lists everyone in the organization, grouped by role, and is where roles are managed. The leader can change anyone's role, hand over leadership or remove a person. An executive can manage Members. A Member can only read the names. Inviting someone is a row at the top of the list that opens the iOS share sheet, because the server cannot add another person to an organization.

<p>
<img src="images/ui-22-people.png" width="220" alt="People: Add people row, Leader, Executives and Members, with Manage on each manageable row">
<img src="images/ui-23a-person-manage.png" width="220" alt="Manage sheet for Jordan Lee: Role, Transfer leadership, Remove from organization">
<img src="images/ui-23b-person-promote.png" width="220" alt="Manage sheet with Executive chosen and its consequence sentence">
</p>

- **On the screen.** An **Add people** row ("Share an invite to join <organization>."). Then the sections **Leader**, **Executives** and **Members**, with "(You)" beside your own name and **Manage** on every person you may manage. **Add people** opens the iOS share sheet with a message that names the organization and the server address and says: sign in or create an account, tap Join an organization, search the name and tap Join.
- **Manage sheet** (leader). A **Role** control (Member or Executive), with a sentence about the effect. Promoting says the person "will see executives-only meetings and tasks and can change who sees what". Demoting says they "will lose access to executives-only meetings and tasks" and lists the tasks they will be removed from, taken from the server before Save. **Transfer leadership** asks "<name> becomes the leader and you stay an executive. Only the new leader can hand it back." **Remove from organization** asks once. For an executive, Remove is greyed with "Set the role to Member and save first."
- **By role.** The leader manages everyone but themselves. An executive manages members only and sees "Member" and Remove. A member sees names only.
- **Why.** E-DA SCR-14 and SCR-15, and the Trello cards [Change Member Role](https://trello.com/c/hBI91puz/95-change-member-role) and [Leadership Transfer](https://trello.com/c/CNDBXVUe/16-leadership-transfer) (first-map ids SM-09 and SM-16): roles drive what each person may see, so a person's role is visible and changeable in one place. The consequence is shown before Save.
- **Differs from the design.** Transfer leadership and Remove were Stretch in the design and are built. Add people is new: the server has no call to add another person, so the app shares an invite.
- **Source:** [Organization/PeopleScreens.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Organization/PeopleScreens.swift) (the list and `PersonSheet`), [Organization/OrganizationActions.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Organization/OrganizationActions.swift) and [Shared/SharedModels.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Shared/SharedModels.swift) (the roles).

### Switch organization, Join and Create

These screens let a person belong to more than one organization. Switching is a single list with a check on the current one. Joining searches by exact name. Creating asks only for a unique name and makes the creator the leader. A person who belongs to no organization lands on a short screen that offers Join, Create and Account.

<p>
<img src="images/ui-24-switch-organization.png" width="220" alt="Organizations list with the current one checked, then Join an organization and Create an organization">
<img src="images/ui-25-join.png" width="220" alt="Join screen with a search field and the list of organizations">
</p>

- **On the screen.** **Switch organization** lists your organizations with your role under each name and a check on the current one. Tapping one switches and reloads the tabs. **Join an organization** opens a search field. An exact name shows one result. Otherwise: "No exact match. Names have to match in full, so here are all organizations." Tapping a row joins as a Member. **Create an organization** opens a sheet with a Name field ("You'll be its Leader. Names have to be unique."). A person with no organization sees "You're not in an organization yet." with Join, Create and Account.
- **By role.** Everyone.
- **Why.** The design left organizations out ("one organization is active"). Real accounts need a way to belong to one.
- **Differs from the design.** New.
- **Source:** [Organization/MembershipScreens.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Organization/MembershipScreens.swift) (Switch organization, Join, Create and the No organization screen) and [Organization/OrganizationActions.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Organization/OrganizationActions.swift).

### Account

Account is a page a person visits rarely but needs to be able to find. It holds the Zoom connection, the Calendar section, Sign out and Delete account, in that order, so the harmless actions come first and the destructive one comes last, in red. Zoom and Calendar both depend on this phone and this person rather than on an organization, which is why they sit here and not in a tab.

<p>
<img src="images/ui-26a-account-not-connected.png" width="240" alt="Account page with Connect Zoom, Sign out and Delete account">
<img src="images/ui-26b-account-connected.png" width="240" alt="Account page showing Already connected to Zoom with Reconnect Zoom">
</p>

- **On the screen.** Your name and username. A **Zoom** section: before connecting, "Connect the Zoom account that hosts your meetings so executives can register them and fetch their summaries." and **Connect Zoom**. After connecting: a check and "Already connected to Zoom." with **Reconnect Zoom**. The button opens Zoom's own sign-in page in a private web session that shares no cookies with Safari, and returns to the app. A **Calendar** section, described under [Calendar](#calendar). An **Account** section with **Sign out** and **Delete account** (red; asks "You will leave every organization and your chat history will be deleted.").
- **Details.** Sign out is only here. The "connected" mark is remembered on the device for each server and user and cleared when Zoom says authorization is needed, because the server cannot report it.
- **By role.** The same for everyone. Only executives and the leader need Zoom.
- **Why.** E-DA SCR-16 and the Trello cards [Zoom Authentication](https://trello.com/c/eUZFpbhc/2-zoom-authentication) and [Zoom Token Renewal](https://trello.com/c/NRhZncez/75-zoom-token-renewal) (first-map id SM-01): the pipeline depends on the Zoom link, so the person can check and repair it. Keeping it here, and offering it again inside the Zoom actions, keeps members out of a step they do not need.
- **Differs from the design.** The design made Zoom a required gate with a stand-in sign-in sheet. The built app uses Zoom's real sign-in page.
- **The two screenshots.** The Connect Zoom state was captured on the local test server. The "Already connected to Zoom." state was captured on November 10 and matches the current code for the Zoom section. Both were taken before the Calendar section was added, so neither shows the Calendar band that now sits between Zoom and Account.
- **Source:** [Account/AccountScreen.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Account/AccountScreen.swift), [Zoom/ZoomConnection.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Zoom/ZoomConnection.swift) (`ZoomConnectionSection` and `ConnectZoomButton`), [Zoom/ZoomActions.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Zoom/ZoomActions.swift) and [App/AppModel.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/App/AppModel.swift) (sign out and delete account).

### Calendar

The Calendar section sits on the Account screen, between Zoom and Sign out. It does one thing. It copies the person's meetings and their dated tasks onto a calendar on the phone, so they appear beside everything else the person already plans around. The copy is one way: Ingenious writes events and never reads the calendar back, and the backend is not involved. This feature was added after the agreed Story Map, which lists Google Calendar sync as out of scope ([Exhibit E-H](https://github.com/JackTaylor42/Ingenious/blob/main/docs/Exhibit%20E-H.md)), and it was built with the instructor's permission. It is tracked on the Trello card [Synchronize to Google Calendar](https://trello.com/c/YD0RnW9k/107-synchronize-to-google-calendar). There is no screenshot of it yet.

The section opens with a switch, **Add to my calendar**, which starts off. Turning it on makes iOS show its own permission prompt for calendar access, with the sentence "Ingenious adds your meetings and your tasks with a due date to the calendar you choose." If the person refuses, the switch stays off and a red line reads "Calendar access is off. Allow it for Ingenious in Settings, then try again." If the person allows it, the app starts with the phone's default calendar for new events and shows a **Calendar** row. Tapping that row opens a menu of the calendars on the phone that accept new events. Each is shown as its title with its account in brackets, ordered by account, and the row itself shows the chosen one. A Google account added under Calendar in iOS Settings appears in this menu as a calendar. Choosing it lets the phone's own sync carry the events to Google Calendar, since Ingenious has no Google sign-in. The menu is read again when the switch is turned on and whenever the phone reports that its calendars changed, so an account added while the screen is open shows up without leaving it. Choosing another calendar moves the events already made to it.

What becomes an event is fixed. Every meeting in the current organization that the person can see becomes an event that starts at the meeting time and lasts one hour, because the app is not told how long a meeting runs. Its note reads "Ingenious meeting" followed by Everyone or Executives only. Every Todo task that is assigned to the person and has a due date becomes an all-day event on its due date, titled "Task:" and the task's name, with the overview and the to-dos as its note. Completed tasks, tasks with no due date and tasks assigned to other people are left out. Events are made or updated whenever the meetings or tasks load (when the tabs open, on pull to refresh, and after an edit) and when the switch or the calendar changes. Nothing runs in the background. The app remembers the identifier of each event it made, so a later sync updates the same event instead of adding a copy, never touches an event the person made, and removes the event for a meeting or task that has left the list (a task completed, reassigned, given no due date or deleted). Events are kept separately for each organization. Edits made to an Ingenious event in the Calendar app are put back the next time the lists load. Turning the switch off removes every event Ingenious added, and so does deleting the account. Signing out leaves them in place, and the person's choice comes back at the next sign in unless calendar access has been taken away in Settings.

- **On the screen.** A Calendar band, the **Add to my calendar** switch, the **Calendar** row (only while the switch is on and the phone has a calendar to offer) and a note under them. The note reads: "Puts meetings, and your tasks that have a due date, on a calendar on this phone. To see them in Google Calendar, add your Google account in Settings under Calendar, then choose its calendar here. Executives-only titles are copied too, so avoid a calendar you share. Turning this off removes what Ingenious added." The only error line is the refused-access sentence above. If the chosen calendar disappears (for example because its account was removed), syncing pauses instead of moving the events to another calendar, and the row reads "Choose". A save that fails is skipped without a message.
- **By role.** The same for everyone. A Member's calendar receives only the meetings visible to Everyone and the tasks assigned to them. An executive's or the leader's receives the executives-only meetings, and executives-only tasks assigned to them, as well, with their titles, which is why the note warns against a shared calendar.
- **Why.** Two pain points in [Exhibit E-A](https://github.com/JackTaylor42/Ingenious/blob/main/docs/Exhibit%20E-A.md) concern time: a member missed a meeting because they did not see it, and another club needed extra meetings to fit different schedules. Interviewees also named Google Calendar among the tools they already use. Putting meetings and due dates on the calendar the person already checks reaches them without asking them to open another app. See [Design decisions and why](#design-decisions-and-why).
- **Differs from the design.** New. The specification and the Story Map left calendar sync out. One test participant suggested a calendar view; this feature is not that, because Ingenious shows no calendar of its own. It was built after the test sessions and has not been tested with participants.
- **Source:** [Calendar/CalendarSection.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Calendar/CalendarSection.swift) (the section and its menu), [Calendar/CalendarActions.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Calendar/CalendarActions.swift) (permission, choice and the events), [Account/AccountScreen.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Account/AccountScreen.swift), [Meetings/MeetingActions.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Meetings/MeetingActions.swift) and [Tasks/TaskActions.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Tasks/TaskActions.swift) (each calls the sync after loading), [App/AppModel.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/App/AppModel.swift) (the saved choice and the cleanup on deleting an account) and [Ingenious-Info.plist](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious-Info.plist) (the permission sentence).

## Design mockups (E-DB) and what became of each

The 242 mockup files are unchanged and are still the design the app was built from. Select a picture to open the file. The last column says what each mockup became.

[![Design flow map from E-DB](https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/flow-map.png?raw=true)](https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/flow-map.svg)

The map above is the earlier design's flow map, with a real E-DB screen in each box. Open it for the full-size vector file ([flow-map.svg](https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/flow-map.svg)). All files are in [docs/ux/screens/svg](https://github.com/JackTaylor42/Ingenious/tree/main/docs/ux/screens/svg), with PNG previews in [docs/ux/screens/png](https://github.com/JackTaylor42/Ingenious/tree/main/docs/ux/screens/png). Each screen is shown in one representative state; the "Files" column counts every state of it.

| Screen | Name | What it is for | Files | In the built app |
| --- | --- | --- | --- | --- |
| <a href="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/svg/SCR-01-welcome.svg"><img src="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/png/SCR-01-welcome.png?raw=true" width="150" alt="SCR-01 Welcome (demo entry)"></a> | **SCR-01 Welcome (demo entry)** | Get a test person signed in as a prepared demo user with one tap. | 2 | Replaced by [Welcome](#welcome) with accounts. |
| <a href="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/svg/SCR-02-list-executive.svg"><img src="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/png/SCR-02-list-executive.png?raw=true" width="150" alt="SCR-02 Meetings (list)"></a> | **SCR-02 Meetings (list)** | See every meeting the person may see and where each stands. | 12 | Built: [Meetings](#meetings-list). Register is a labeled row. No banner. |
| <a href="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/svg/SCR-03-register-executive-filled.svg"><img src="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/png/SCR-03-register-executive-filled.png?raw=true" width="150" alt="SCR-03 Register a meeting (sheet)"></a> | **SCR-03 Register a meeting (sheet)** | Tell the app which Zoom meeting belongs to the organization and who may see what it produces. | 16 | Built, with a find-then-choose flow: [Register a meeting](#register-a-meeting-sheet). |
| <a href="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/svg/SCR-04-detail-ready-general-executive.svg"><img src="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/png/SCR-04-detail-ready-general-executive.png?raw=true" width="150" alt="SCR-04 Meeting detail"></a> | **SCR-04 Meeting detail** | Read what happened in the meeting and what came of it. | 33 | Built: [Meeting detail](#meeting-detail). Recovery is Get Zoom summary and Create summary. |
| <a href="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/svg/SCR-05-details-ready-general.svg"><img src="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/png/SCR-05-details-ready-general.png?raw=true" width="150" alt="SCR-05 Processing details"></a> | **SCR-05 Processing details** | Explain what happened to a meeting and, when it failed, offer the way forward. | 15 | Built, with fewer rows: [Processing details](#processing-details). |
| <a href="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/svg/SCR-06-tasks-all-executive.svg"><img src="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/png/SCR-06-tasks-all-executive.png?raw=true" width="150" alt="SCR-06 Tasks (list)"></a> | **SCR-06 Tasks (list)** | See every task the person may see, who has it and whether it is done. | 15 | Built with two sections: [Tasks](#tasks-list). |
| <a href="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/svg/SCR-07-task-venue-executive.svg"><img src="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/png/SCR-07-task-venue-executive.png?raw=true" width="150" alt="SCR-07 Task detail"></a> | **SCR-07 Task detail** | See one task's current state and who is responsible; executives can act on it. | 26 | Built, with more executive edits: [Task detail](#task-detail-and-its-edit-sheets). No "Where this came from" row. |
| <a href="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/svg/SCR-08-history-executive-expanded.svg"><img src="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/png/SCR-08-history-executive-expanded.png?raw=true" width="150" alt="SCR-08 History"></a> | **SCR-08 History** | See how the task changed over time. | 14 | Built: [History](#history). |
| <a href="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/svg/SCR-09-visibility-meeting-unchanged.svg"><img src="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/png/SCR-09-visibility-meeting-unchanged.png?raw=true" width="150" alt="SCR-09 Who can see this (sheet)"></a> | **SCR-09 Who can see this (sheet)** | Let an executive decide who can see a meeting or a task, knowing the consequence first. | 16 | Built for meetings and tasks: [meeting sheet](#who-can-see-this-meeting-sheet), [task sheet](#task-detail-and-its-edit-sheets). |
| <a href="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/svg/SCR-10-assign-steady.svg"><img src="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/png/SCR-10-assign-steady.png?raw=true" width="150" alt="SCR-10 Assign people (sheet)"></a> | **SCR-10 Assign people (sheet)** | Let an executive put people on a task or take them off. | 8 | Built, without search or grouping: [Task detail](#task-detail-and-its-edit-sheets). |
| <a href="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/svg/SCR-11-ask-answered-venue.svg"><img src="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/png/SCR-11-ask-answered-venue.png?raw=true" width="150" alt="SCR-11 Ask"></a> | **SCR-11 Ask** | Get a trustworthy answer in everyday language, with where it came from. | 17 | Built as a streamed text thread, without sources: [Ask](#ask). |
| <a href="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/svg/SCR-12-source-venue-oct14-executive.svg"><img src="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/png/SCR-12-source-venue-oct14-executive.png?raw=true" width="150" alt="SCR-12 Source"></a> | **SCR-12 Source** | Show the written passage an answer relied on, and lead to the task. | 8 | Not built. The chat service returns text only. |
| <a href="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/svg/SCR-13-org-executive.svg"><img src="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/png/SCR-13-org-executive.png?raw=true" width="150" alt="SCR-13 Organization"></a> | **SCR-13 Organization** | One place for who you are, the people, the Zoom link and registering a meeting. | 15 | Built: [Organization](#organization). Zoom moved to Account, Register to Meetings. |
| <a href="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/svg/SCR-14-people-leader.svg"><img src="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/png/SCR-14-people-leader.png?raw=true" width="150" alt="SCR-14 People"></a> | **SCR-14 People** | See who is in the organization and what role each has. | 9 | Built, plus Add people: [People](#people-and-manage-sheet). |
| <a href="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/svg/SCR-15-person-leader-to-executive.svg"><img src="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/png/SCR-15-person-leader-to-executive.png?raw=true" width="150" alt="SCR-15 Person (sheet)"></a> | **SCR-15 Person (sheet)** | Change a person's role or remove them. | 11 | Built, including the Stretch Transfer leadership and Remove: [Manage sheet](#people-and-manage-sheet). |
| <a href="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/svg/SCR-16-zoom-needs-reconnecting.svg"><img src="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/png/SCR-16-zoom-needs-reconnecting.png?raw=true" width="150" alt="SCR-16 Zoom connection"></a> | **SCR-16 Zoom connection** | Know whether meetings can be received and fix it if not. | 12 | Replaced by the Zoom section of [Account](#account). |
| <a href="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/svg/SCR-17-not-found.svg"><img src="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/png/SCR-17-not-found.png?raw=true" width="150" alt="SCR-17 Not found"></a> | **SCR-17 Not found** | Show the same screen for something that is gone and something the person may not see. | 3 | Not built. A load error with Try again is shown instead. |
| <a href="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/svg/SCR-18-gate.svg"><img src="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/png/SCR-18-gate.png?raw=true" width="150" alt="SCR-18 Connect Zoom (gate)"></a> | **SCR-18 Connect Zoom (gate)** | Make connecting Zoom the one required step before the app can be used. | 3 | Not built. Zoom is optional. |
| <a href="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/svg/SCR-19-conversations-list.svg"><img src="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/png/SCR-19-conversations-list.png?raw=true" width="150" alt="SCR-19 Conversations (Stretch, sheet)"></a> | **SCR-19 Conversations (Stretch, sheet)** | Return to a saved conversation. | 5 | Not built (Stretch). |
| <a href="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/svg/SCR-20-zoom-signin.svg"><img src="https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/png/SCR-20-zoom-signin.png?raw=true" width="150" alt="SCR-20 Zoom sign-in (demo stand-in, sheet)"></a> | **SCR-20 Zoom sign-in (demo stand-in, sheet)** | Let a tester complete or refuse the Zoom connection without a real Zoom account. | 2 | Replaced by Zoom's real sign-in page in a web session. |

## Usability evidence

Two kinds of evidence back the design, and this section keeps them apart. The first is an expert review. Fresh model reviewer sessions critiqued the specification and the mockups in 11 rounds before any participant saw the design. The second is a task-based usability test in which two participants worked through 13 tasks on the Figma prototype of the mockups while one team member ran the session and another recorded it. Only the test involved people. Neither covers the app as built: the built app has not been put in front of participants, and the sections below say which of its screens differ from what was tested.

### 1. Expert review before the tests (G-DA, G-DB, G-DC)

Three review loops were run on the design by fresh model sessions that saw only the files named for them. They are expert reviews, not tests with people, and they finished before any participant used the design.

| Review | What it looked at | Rounds | Last verdict |
| --- | --- | --- | --- |
| G-DA | E-DA only: for each screen, its purpose, the obvious tap and up to three confusions | 6 | Substantial. The last round judged about 80 percent buildable. Stopped for time. |
| G-DB | E-DA with the Proposal, the StoryMap and the look and feel: coverage, conflicts, extras | 3 | Substantial. Stopped for time. |
| G-DC | The E-DB mockups with E-DA: contradictions, non-native patterns, small targets, missing states | 2 | Minor. |

What the reviews changed, and whether the built app keeps it:

| Finding | Design change | In the built app |
| --- | --- | --- |
| G-DA round 1: "hidden means absent" was contradicted on several screens. | One rule for what a member may learn about an executives-only item. | Kept. Controls are absent by role and the server leaves hidden items out. |
| G-DA round 1: sheets saved and confirmed in different ways. | One confirm-and-save pattern for every sheet. | Kept. Every sheet is Cancel, title, one confirming action. |
| G-DB round 1: a forced tab switch. | "The app never switches tabs by itself." | Kept. |
| G-DA round 4: an executives-only answer stayed in the Ask thread after switching users. | The thread is cleared on switching user. | Kept in a different form: the thread is cleared on sign out. |
| G-DB round 1: nobody was told when their meeting failed. | A meeting badge, a "For you" tag, and a role-by-reason recovery table. | Badge and tag kept. The recovery table was replaced by Get Zoom summary and Create summary. |
| G-DB round 1: the processing report was thin. | Tasks found, items left out, not applied, registered by. | Reduced to what the server reports: step status, tasks found, registered by, skipped tasks. |
| G-DB round 1: no "also apply to the tasks" choice. | A switch on the meeting visibility sheet. | Kept. |
| G-DB round 1: Zoom was only a repair screen. | A required Zoom gate. | Not kept. Zoom is optional. See [What changed](#what-changed-since-the-mockups). |
| G-DB round 1 and 3: too many colors; low contrast. | Red for problems, one accent, gray otherwise. | Kept. The Direction A style sheet fixed the accent and checked contrast against WCAG AA. |
| G-DC round 2: Ask, Try again and Show more under 44 points; no Done key on the number pad. | Larger targets, a Done key. | Not rechecked. The app uses system controls, but the Ask and Edit buttons are plain text buttons and their size has not been measured. The iOS number pad has no Done key, and a tap outside the field closes it. |

### 2. Usability test with two participants

**How the test was run.** The team ran the 13-task script (section 6 of the [UI/UX submission](https://github.com/JackTaylor42/Ingenious/blob/main/docs/EGMUIUX.md), drawn from [Exhibit E-TA](https://github.com/JackTaylor42/Ingenious/blob/main/docs/Exhibit%20E-TA.md)) in two recorded sessions. Each session had a tester, a recorder and one participant. The two team members took turns as tester and recorder, and the participants were two people outside the team. The participants worked through the tasks on the interactive Figma prototype of the E-DB mockups, not on the built app. The script tells the tester to read each task aloud, show only the current screen, give no coaching and ask the participant to think aloud. Every task has a benchmark, which is the fewest control taps on the intended route, and the sessions recorded the taps actually used. After the tasks the tester asked eight debrief questions. The team's summary reports the taps as averages over the two sessions and the answers as one combined summary, so this page cannot separate one participant's answers from the other's.

The summary does not record the participants' roles or how familiar they were with meeting or task-tracking apps, so this page describes them only as two people who were not on the team. It does not name or identify them. The test plan sets a formative target of at least six observations per role or condition, so two participants is a small sample. The results show where two people stumbled, not how often anyone would. The best-of video, which collects the key moments of the sessions, is at [https://youtu.be/kjxPk03KP-A](https://youtu.be/kjxPk03KP-A), and the earlier pilot run is at [https://youtu.be/d919dMoN_Qw](https://youtu.be/d919dMoN_Qw). The two full session recordings are listed in the team's summary and are not linked here, because they show the participants. An earlier version of this page, and the UI/UX submission, said that no participant results were recorded. That was true when they were written. [G-TA](https://github.com/JackTaylor42/Ingenious/blob/main/docs/Exhibit%20G-TA.md) and [G-TB](https://github.com/JackTaylor42/Ingenious/blob/main/docs/Exhibit%20G-TB.md) review the test plan, not the sessions, so they report no participant findings.

**What the numbers say.** Eight of the 13 tasks took the expected number of taps or fewer. Seven matched the benchmark exactly: registering an executive meeting, checking transcript storage, finding personally assigned tasks, finding completed work, adding an assignee, promoting a member and transferring leadership. One, asking a question and inspecting the evidence, took 3 taps against 4 expected. Five took more. Finding a meeting decision took 4 taps against 1, comparing task history 5 against 3, restricting a meeting and the tasks created from it 5 against 4, connecting Zoom 3 against 2, and discovering a new assignment 3 against 2. The two largest gaps match what the participants said. The decision they were asked to find was an event within an event and was hard to spot. Finding a task's history was one of the two areas the participants named when asked about the easiest and hardest tasks, and the team's slides read it as the hardest. Both participants rated overall satisfaction 6 on a scale from 1 (very dissatisfied) to 7 (very satisfied). Both rated their confidence that they could repeat the tasks without help 7 on a scale from 1 (not confident) to 7 (very confident). Both said they would want to use the app for their own organization. These are the only ratings in the summary. The test plan also calls for per-task ease and satisfaction ratings, but the summary does not report them, so none are given here.

**What the participants said.** Asked what most influenced their satisfaction rating, the participants said they liked the minimalist design and both wanted a more distinctive style. Asked which task felt easiest and which hardest, they named managing people and finding a task's history, and the team's slides read these as easiest and hardest in that order, which agrees with the taps (promoting a member took the 4 taps expected, and the history task 5 against 3). One participant found the manage-members screen larger than the small amount of content on it called for. One could not tell from the transcript storage screen whether a transcript was still processing, had finished or had failed. Asked what the app would help them do that they could not do now, they said search through transcripts and tasks, and one suggested a calendar view. Asked for the single change that would help most, one named a Maize Pages integration and the other repeated that the interface should improve. Asked whether any text or control was hard to read or identify, they pointed to the task's created date and to the decisions, which were either too small or at the bottom of the page. The script's ninth question, whether there is anything else the participant wants to say, is not in the summary.

### 3. What the tests changed, and where it lives in the app now

The team made four changes because of what happened in the sessions. The table gives each finding with its time in the best-of video, the change made to the prototype, and where that change is in the built app today. The prototype had three task sections and a download progress bar with a time estimate. The built app differs in two of the four, for reasons the table gives.

| Finding (time in the best-of video) | Change to the prototype | Where it is in the built app |
| --- | --- | --- |
| Find an assigned task (1:25). A participant read an open task as already completed. | Tasks were grouped into clearly labeled Todo, In progress and Completed sections, with "None" under an empty one. | The Tasks tab has labeled **Todo** and **Completed** sections, each with a count and "None" when empty. There are two sections, not three, because the server stores only incomplete and complete. See [Tasks](#tasks-list). |
| Find a meeting decision (1:58). A participant had trouble finding a decision about an event date, because it was an event within an event. | The "Summaries" section was renamed "Decisions". | Meeting detail has a **Decisions** section, followed by **Topics** and **People mentioned**, under **Tasks from this meeting**. See [Meeting detail](#meeting-detail). |
| Check transcript storage (3:02). A static spinning wheel did not show progress or say whether the transcript was done or had failed. | A loading bar with the estimated time to complete. A partial download is cancelled instead of uploaded. | Partly. Meeting detail shows a moving bar under "Fetching Zoom's summary" and "Creating the summary", and every state is a word (Waiting, Fetching, Needs summary, Ready, Problem), with a card that names the failed step and the button that retries it. There is no time estimate or percentage, because the server reports only pending, ready or error. The app says nothing about partial downloads. See [Meeting detail](#meeting-detail). |
| Find the task creation date (3:42). A participant opened History but did not notice the created date, because the text was too subtle. | "Created: <date>" was made bold and slightly larger. | History shows the oldest entry as "Created: <date>" in Figtree Bold 20, larger than the line under it at 17. See [History](#history). |

Other findings did not lead to a change that the team's records show. The summary lists no change for the size of the manage-members screen, and the built Manage sheet has not been rechecked against that finding. The decisions still sit below the tasks, so on a meeting with many tasks a person may have to scroll to reach them, and the renaming is the only change made for that finding. The request for a more distinctive style is not tied to a decision in the records. The requests for search, a calendar view and a Maize Pages integration were not built. The Calendar section is the nearest thing to the calendar request, but it is not a calendar view inside Ingenious. It was added after the tests, and nobody has tested it with participants.

### 4. The 13 tasks in the built app

The table lists each of the 13 test tasks with its benchmark and average taps, where the task is done in the built app and what changed. The tasks were written for the mockups. The tap counts are observations of the prototype and not measurements of the built app, whose routes were not counted with participants.

| Task | Goal | Expected taps | Average taps | Where it is done in the built app | What changed |
| --- | --- | --- | --- | --- | --- |
| 1 | Connect Zoom: enable Zoom transcripts | 2 | 3 | [Account](#account), Connect Zoom | No gate. The button is on Account. |
| 2 | Register an executive meeting | 4 | 4 | [Register a meeting](#register-a-meeting-sheet) | The number is now found first, then chosen. The audience control is the same. |
| 3 | Check transcript storage: tell whether the transcript is stored | 2 | 2 | [Processing details](#processing-details) | The row reads "Zoom summary: Saved". The wording is new. |
| 4 | Find a meeting decision | 1 | 4 | [Meeting detail](#meeting-detail), Decisions | Same place, now headed Decisions as the test led to. The list is below the tasks. |
| 5 | Find personally assigned tasks: show only my tasks | 2 | 2 | [Tasks](#tasks-list), My tasks | Same control. |
| 6 | Find completed work: open a completed task | 3 | 3 | Tasks, Completed | The Completed section starts collapsed. A tap opens it. |
| 7 | Discover a new assignment: find a newly assigned task | 2 | 3 | Tab badge and "For you" tag | The badge drops by one as each task is opened. |
| 8 | Compare task history: say when a task was created | 3 | 5 | [History](#history), the "Created" entry | Same place. The Created line is bold and larger, and each entry also names its source. |
| 9 | Restrict a meeting and the tasks created from it | 4 | 5 | [Who can see this](#who-can-see-this-meeting-sheet) | Same switch. The sheet lists the affected tasks. |
| 10 | Add a task assignee and keep the old one | 3 | 3 | Assign people sheet | No search field. |
| 11 | Promote a member to executive | 4 | 4 | [Manage sheet](#people-and-manage-sheet) | Same control. |
| 12 | Ask and inspect supporting evidence | 4 | 3 | [Ask](#ask) | The evidence step cannot be done: there is no Sources list. |
| 13 | Transfer leadership (Stretch) | 3 | 3 | Manage sheet, Transfer leadership | Same place, and an alert asks first. It was Stretch in the design. |

Tasks 5 to 7 were written for a Figma prototype with three task sections (Todo, In progress, Completed). The built app has two.

## Design decisions and why

This section explains why the app looks and behaves as it does. Each decision is tied to three kinds of evidence: the interview pain points in [Exhibit E-A](https://github.com/JackTaylor42/Ingenious/blob/main/docs/Exhibit%20E-A.md), the usability findings above, and what the backend can and cannot do. The evidence is thin, and the section says where. E-A ranks pain points from three questionnaire responses, so a pain point that two of the three people described is the strongest signal available and one that a single person described is a lead, not a finding. The usability test is thin in another way: two participants on a prototype. Where a decision rests on something else, such as a backend limit or feedback from the project partner, the paragraph says so.

**Four tabs, lists that open into detail, and sheets for edits.** The two most frequent pain points in the interviews were that weekly tasks get missed or left undone (two of three interviewees) and that meeting summaries are not routinely available (two of three). Those are two different jobs, one about work and one about records, so they get two tabs, Tasks and Meetings, and each tab is a list that opens into a detail screen. A list answers the question the person arrives with, such as what is on their plate or which meetings exist, and the detail screen answers the follow-up. Back always returns to the same list. A third tab, Ask, serves the member who said that learning the specifics of a decision would be hard. A fourth, Organization, collects the setup work (people, organizations, account) so that the three working tabs stay about the work. Each tab keeps its own stack of screens and the app never switches tabs for the person, because the review found a forced tab switch in the first design (G-DB round 1) and the rule was written to prevent it. Edits happen in sheets that all follow one pattern: Cancel on the left, a title, and one confirming action on the right that stays disabled until something has changed. G-DA round 1 found that the first sheets confirmed in different ways. The pattern keeps each edit to one field and makes it impossible to save a sheet nobody changed. The test gives the structure only loose support. Seven of the 13 tasks took exactly the expected number of taps, including the people-management tasks, which the team's slides record as the easiest area, but the test ran on the prototype, not on the built app.

**Controls a person may not use are absent, not disabled.** The organizations in the interviews keep some decisions with a few people on purpose. One respondent said that restricted access to executive decisions was intentional, and E-A does not count that as a problem to remove. The product therefore has to let executives keep content from members without a member ever learning that the content exists. A greyed-out Register a meeting row would tell a member that registering exists, and an executives-only meeting shown with a lock would tell them that a hidden meeting exists. So a member sees no Register row, no New task row, no Edit buttons and no Manage labels, and the server leaves hidden meetings and tasks out of every list instead of sending them to be hidden by the app. G-DA round 1 found that the first specification contradicted this rule on several screens, and the design was changed to one rule: hidden means absent. The hiding is a convenience, because the server refuses any action that the role does not allow. The few places where something is shown but cannot be used are all places where the person may know the control exists and needs to learn what to do next. The leader's Leave row is greyed with "Transfer leadership first, in People." and an executive's Remove is greyed with "Set the role to Member and save first." Where a choice would take someone off a task, as when a meeting or task is restricted or a role is lowered, the sheet names the affected people before Save, so that a person changes who can see something only after seeing what the change does.

**Status is a word and a symbol, and processing is shown as two steps.** Two of the four problems that participants hit in the test were about state. One participant read an open task as already completed, and another could not tell whether a transcript was still processing, finished or failed. In neither case was a feature missing: the state was on the screen but not clear. The built app therefore states every status in words on every row and detail screen (Waiting, Fetching, Needs summary, Ready and Problem for meetings, Todo and Completed for tasks) and pairs each word with a symbol, so that color is never the only cue. Red is reserved for problems, overdue dates and destructive actions, so a red mark always asks for attention; G-DB rounds 1 and 3 had found too many colors and low contrast in the first design. A meeting that has failed shows a card that names the step that failed and the button that retries it. G-DB round 1 found that nobody was told when their meeting failed, and the top pain point in the interviews is about delegated work being left undone. The five meeting states exist because the backend has two manual steps, saving Zoom's summary and then creating topics, decisions and tasks, and it reports only pending, ready or error for each. That is also why the app shows a moving bar and no percentage. The prototype's "About 10 sec left" line would have promised something the server cannot know.

**Zoom is optional, and tasks are Todo or Completed.** The first design made connecting Zoom a required gate. The built app puts the connection on the Account page and offers Connect Zoom again inside any Zoom action that needs it. There are three reasons. Only executives and the leader register meetings or fetch summaries, so a member, the person whose pain the interviews describe (missing the week's tasks, not seeing a meeting, learning decision details), should not need a Zoom account to read their tasks. The server also has no call that reports whether Zoom is connected, so a gate could not be checked; the app remembers a successful connection on the device and forgets it when the server says that authorization is needed. And Zoom's own sign-in page, the only way to connect, now opens in a private web session, because the browser's saved cookies once blocked reconnecting. The gated prototype's connect task took 3 taps against 2 expected, and the built flow has not been tested. Tasks have two states because that is all the server stores: incomplete and complete. The prototype had three sections, and an In progress section would need a state that the server does not keep. The lesson of the test carries over anyway. Unlabeled groups read as the wrong state, so each group in the app is a labeled section with a count and "None" when empty, and Completed starts collapsed so that finished work stays out of the way. This two-section form has not been tested with participants.

**Ask is a streamed text thread.** Two interviewees said that summaries are not routinely available, one of them that they exist only on request, and a member said that learning the specifics of a decision would be hard. Asking in everyday language removes both the request and the reading, and a question box with a thread is a layout people already know from messaging, so it needs no teaching. The answer streams because a request can take up to two minutes (the server gives the assistant 120 seconds and the app waits up to 150), and a blank screen for that long reads as broken. "Answering…" and then growing text show that work has started. The server allows one chat request per person at a time, so the app says "You're still waiting on an answer" instead of sending a second one. The thread is cleared on sign out because G-DA round 4 found an executives-only answer still on screen after the user switched. What the assistant may read is decided by the server from the person's role, so the app adds no filter of its own. The cost is the missing Sources list. The assistant searches the meetings and tasks that the person may see, but the server streams only text, so the app cannot show or open what an answer drew on. In the test, the evidence task took 3 taps against 4 expected, but the prototype had a Sources screen. The built Ask cannot do the second half of that task, and this is the largest gap between the design and the app. Until sources are sent, a person has to judge an answer by its wording alone.

**The Figtree and indigo look.** The mockups used the system font and a blue accent. The built app uses Figtree, an indigo accent (`#4338CA`), near-black text and soft corners, all from the Direction A style sheet chosen on November 2. The reasons are practical. One accent for everything tappable makes tappable things look alike. The secondary text, the accent and the red were checked against WCAG AA (6.5 to 1, 7.9 to 1 and 5.4 to 1 on white), because G-DB found low contrast in the first design, and the type scales with Dynamic Type so that people who enlarge their text can still read the screens. Both test participants liked the minimalist design and wanted a more distinctive style. A typeface and a color of its own give the app more character than the system defaults without adding clutter. The records do not show that the look was chosen because of that comment, and nobody has tested the built look with participants. The same participants said that the created date and the decisions were too small or too low on the page. The creation date is now bold and larger than the lines around it, and the decisions still sit below the tasks. The app is light only because dark mode was never tested, and an untested mode would be a risk for little gain.

**The calendar export is one way.** Two interview pain points concern time. A member missed a meeting because they did not see it, and another club held extra meetings to cover different schedules. Respondents also named Google Calendar among the tools they already use, and a test participant suggested a calendar view. Copying meetings and due dates onto the calendar a person already checks reaches them without asking them to open another app. The export is one way because of the constraints around it. The backend has no calendar route, and Google Calendar sync was outside the agreed Story Map, so the feature stays on the phone. It uses EventKit, writes to a calendar the person picks, and relies on the phone's own account sync to reach Google, so Ingenious needs no Google sign-in. Nothing is read back, which means that nothing done in a calendar can change a meeting or a task. That matters in an app whose main safety rule is who can see what. The costs are stated on the screen. Executives-only titles are copied too, so the note warns against a shared calendar. The feature starts off, asks iOS for permission only when it is turned on, and removes every event it made when it is turned off or the account is deleted. It was added after the Story Map with the instructor's permission and after the usability tests, so it is reasoned from the interviews and not tested.

**Labeled rows, the server's own wording, and how far the evidence goes.** Some decisions came from the project partner's feedback and not from the interviews or the test. On November 10 the partner said that executives could not find the plus button for registering a meeting, so Register a meeting and New task became labeled rows at the top of their lists, and tapping outside a text field now closes the keyboard on every screen. A failed request shows the server's own sentence in a red line. The backend returns a controlled, plain-language message for each failure, and showing it keeps the app and the server from telling the person different things. These choices are small, but they come from watching real people fail to find something, which is the same kind of evidence as the test. What the evidence does not settle is a longer list. The interviews are three people. The test is two people on a prototype. Neither group saw the built app, the Calendar section or the Ask thread. The decisions above are reasoned from that evidence and from the backend's limits, and the next round of testing should be run on the built app.

## Flows

The specification describes nine flows. This is how each fares in the built app. A tenth flow, the calendar export, was added after the specification.

| # | Flow | Built app |
| --- | --- | --- |
| 1 | Connect Zoom, and repair the link later ([Zoom Authentication](https://trello.com/c/eUZFpbhc/2-zoom-authentication), [Zoom Token Renewal](https://trello.com/c/NRhZncez/75-zoom-token-renewal); first-map id SM-01) | Changed: from Account, or from the sheet that needs it. No gate. |
| 2 | Register a meeting ([Create/Delete/Read a Meeting](https://trello.com/c/E6ocLd7R/69-create-delete-read-a-meeting); first-map id SM-02) | Built, with find-then-choose. |
| 3 | Read what a meeting produced ([Get Zoom Summary](https://trello.com/c/8JeVvlHD/5-get-zoom-summary), [Zoom Summary Task Extraction](https://trello.com/c/B3RmHuTm/71-zoom-summary-task-extraction); first-map ids SM-03 to SM-05, SM-08) | Built. |
| 4 | Recover a failed meeting (first-map id SM-07; no card on the current board) | Changed: Get Zoom summary, then Create summary. |
| 5 | See who has a task and what changed ([Zoom Summary Task Extraction](https://trello.com/c/B3RmHuTm/71-zoom-summary-task-extraction), [Task History](https://trello.com/c/kv9Qbzs0/84-task-history); first-map ids SM-05, SM-10) | Built. |
| 6 | Ask a question ([Embedded Agent](https://trello.com/c/SBMV1TsK/74-embedded-agent), [Permission-Filtered Semantic Search (RAG)](https://trello.com/c/7IJGUduC/85-permission-filtered-semantic-search-rag); first-map ids SM-12, SM-13) | Built. The assistant searches the meetings and tasks the person may see and streams its answer as text. It cannot show sources. |
| 7 | Decide who can see something and who is responsible ([Change Task Visibility](https://trello.com/c/NRMyAW3i/80-change-task-visibility), [Change Meeting Visibility](https://trello.com/c/1g5FvNuN/94-change-meeting-visibility); first-map id SM-09) | Built. |
| 8 | Manage people ([Change Member Role](https://trello.com/c/hBI91puz/95-change-member-role), [Leadership Transfer](https://trello.com/c/CNDBXVUe/16-leadership-transfer); first-map ids SM-09, SM-16) | Built, including Transfer leadership and Remove. |
| 9 | Follow up in a conversation ([Conversation History & Input Budgeting](https://trello.com/c/jUg3pY7z/91-conversation-history-input-budgeting); first-map id SM-14, Stretch) | Not built. The server remembers the conversation, but the app shows only the current thread. |
| 10 | Put meetings and dated tasks on the phone's calendar ([Synchronize to Google Calendar](https://trello.com/c/YD0RnW9k/107-synchronize-to-google-calendar); not in the specification, and listed as out of scope in the Story Map) | Built, one way, in the Calendar section of Account. Added after the agreed Story Map with the instructor's permission. See [Calendar](#calendar). |

## Known gaps on this page

**The screenshots.** Every screenshot is the leader's view. The member and executive views are described from the code and the role table above, not shown. The images were taken between November 8 and 11, 2026 in the iOS Simulator against a local test server, and they have not been retaken, so some later changes have no image. The Calendar section has none, and the two Account images were taken before it was added, so neither shows the Calendar band. The New task image predates the Edit button on its To-dos list, and the To-dos sheet, which can now reorder rows, has no image. The private Zoom sign-in session and the rebuilt progress bar make no visible difference to the app's own screens, so they need no new image. A few screens were never captured: the Create organization sheet, the No organization screen, the share sheet for Add people, the alerts and the load error screen. They are described from the code.

**Images that stand in for a state.** The Ask answer is a weather question answered by the deployed server, because the local test server has no chat model key. It shows streaming and bold text but not an answer about meetings. The Get Zoom summary image shows the not-connected state, because the session list needs a connected Zoom account and was not captured. The "Already connected to Zoom." image is from November 10 and still matches the Zoom section of the current code.

**The evidence.** The usability test covers the Figma prototype with two participants, and its tap counts are observations of that prototype. The built app has not been tested with people, and neither have the Calendar section, the editable to-dos, Add people or the Ask thread as built. The team's summary combines the two participants' interview answers, reports no per-task ease ratings, does not record the participants' roles, and leaves out the answers to the script's ninth question. Two findings have little or no change on record: the size of the manage-members screen (none) and the decisions that sit below the tasks (only a renaming). The interviews behind Exhibit E-A are three questionnaire responses.

**The design files.** The E-DB mockups were not redrawn, and the Figma workflows still show three task sections. The last pass of fixes to E-DA (version 9 and 29 added screens) was not reviewed by a further fresh reviewer, and the target-size finding from G-DC has not been rechecked in the built app. One gap in the New task sheet is known and open: its People list shows everyone, including members, even when Executives only is chosen, and the server's sentence appears if the save is refused.
