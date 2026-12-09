# Code Review

Every code module has one primary owner and one backup speaker. Below, each member’s Trello cards are linked with the lines of source code that member is responsible for on each card. Each card has a *Frontend Code (Jack)* list and a *Backend Code (Ben)* list, and the links here are the same as the links on the cards: they point at exact lines on `main` (commit `b28dafd`). The board is [Ingenious on Trello](https://trello.com/b/fvTBTzUH/ingenious).

## Ingenious/core/*
**Primary** Ben \
**Backup** Jack

## Ingenious/frontend/*
**Primary** Jack \
**Backup** Ben

Where each part of the app lives, and which files each Trello card uses: [Frontend Layout](Frontend-Layout).

## Jack Taylor (taylojt): the iPhone app

Primary owner of `frontend/*`; backup speaker for `core/*`. A card is marked **primary** when its Trello member label is Jack. On the other cards Jack is responsible for the lines listed here, which are the ones on the card.

### Skeletal Product

**[Zoom Authentication](https://trello.com/c/eUZFpbhc/2-zoom-authentication)** (primary; Sprint 1 (Oct 9–Oct 22))

- [Zoom authorization session and callback-state check](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Zoom/ZoomConnection.swift#L10-L47)
- [Build Zoom authorization URL](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Zoom/ZoomActions.swift#L34-L43)
- [Submit authorization code and record connection state](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Zoom/ZoomActions.swift#L49-L71)

**[Zoom Token Renewal](https://trello.com/c/NRhZncez/75-zoom-token-renewal)** (primary: Ben; Sprint 1 (Oct 9–Oct 22))

- [Recognize authorization-required responses and offer reconnection](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Zoom/ZoomActions.swift#L49-L71)
- [Reconnect Zoom control](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Zoom/ZoomConnection.swift#L17-L46)

**[Create/Delete/Read a Task](https://trello.com/c/KWoGBtSA/68-create-delete-read-a-task)** (primary; Sprint 2 (Oct 23–Nov 5))

- [Task list with All/My scope picker and New task entry](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Tasks/TasksScreen.swift#L15-L43)
- [Collapsible Todo and Completed task groups](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Tasks/TasksScreen.swift#L45-L73)
- [Submit a new task with its trimmed to-dos](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Tasks/CreateTaskSheet.swift#L22-L26)
- [Task fields: name, audience, overview, due date, to-dos, and assignees](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Tasks/CreateTaskSheet.swift#L27-L69)
- [Task details: state, due date, people, overview, and to-dos](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Tasks/TaskDetailScreen.swift#L60-L88)
- [Delete task row for Executives and the Leader](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Tasks/TaskDetailScreen.swift#L96-L98)
- [Delete confirmation and request](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Tasks/TaskDetailScreen.swift#L112-L122)
- [List, read, create, and change API calls](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Tasks/TaskActions.swift#L19-L90)

**[Create/Delete/Read a Meeting](https://trello.com/c/E6ocLd7R/69-create-delete-read-a-meeting)** (primary; Sprint 2 (Oct 23–Nov 5))

- [Register a meeting row for Executives and the Leader](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Meetings/MeetingsScreen.swift#L17-L22)
- [Meeting list with status, time, and audience tag](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Meetings/MeetingsScreen.swift#L23-L38)
- [Register the chosen meeting with its title and audience](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Zoom/RegisterMeetingSheet.swift#L21-L27)
- [Find a hosted meeting by its Zoom number and choose it](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Zoom/RegisterMeetingSheet.swift#L28-L62)
- [Zoom number lookup request](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Zoom/RegisterMeetingSheet.swift#L83-L98)
- [Meeting details and delete confirmation](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Meetings/MeetingDetailScreen.swift#L20-L118)
- [Meeting read and delete API calls](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Meetings/MeetingActions.swift#L25-L82)
- [Zoom meeting lookup and registration API calls](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Zoom/ZoomActions.swift#L76-L97)

**[Join/Leave an Organization](https://trello.com/c/VUOFpyUu/72-join-leave-an-organization)** (primary; Sprint 2 (Oct 23–Nov 5))

- [Search organizations and join](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Organization/MembershipScreens.swift#L85-L128)
- [Leave control and confirmation](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Organization/OrganizationScreen.swift#L38-L57)
- [Search and join API calls](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Organization/OrganizationActions.swift#L178-L189)
- [Leave organization API call](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Organization/OrganizationActions.swift#L149-L152)

**[Get Zoom Summary](https://trello.com/c/8JeVvlHD/5-get-zoom-summary)** (primary: Ben; Sprint 2 (Oct 23–Nov 5))

- [Fetch the chosen session's Zoom summary](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Zoom/ZoomSummarySheet.swift#L19-L27)
- [List and choose a completed session](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Zoom/ZoomSummarySheet.swift#L47-L69)
- [Load the completed sessions of the meeting](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Zoom/ZoomSummarySheet.swift#L74-L84)
- [List sessions and retrieve summary API calls](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Zoom/ZoomActions.swift#L102-L120)
- [Zoom and Ingenious summary status rows](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Meetings/ProcessingDetailsScreen.swift#L17-L18)
- [Status wording for the saved Zoom summary and the Ingenious summary](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Meetings/ProcessingDetailsScreen.swift#L42-L64)

**[Role-Based Visibility](https://trello.com/c/HQGcqCbC/1-role-based-visibility)** (primary: Ben; Sprint 1 (Oct 9–Oct 22))

- [Member, Executive, Leader, and audience definitions](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Shared/SharedModels.swift#L6-L32)
- [Load current organization role and membership](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Organization/OrganizationActions.swift#L28-L43)
- [Task controls restricted to Executive and Leader](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Tasks/TaskDetailScreen.swift#L58-L99)
- [Meeting controls restricted to Executive and Leader](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Meetings/MeetingDetailScreen.swift#L74-L97)

**[Create/Delete/Read an Organization](https://trello.com/c/2cNkk4Ig/70-create-delete-read-an-organization)** (primary; Sprint 2 (Oct 23–Nov 5))

- [Organization creation form](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Organization/MembershipScreens.swift#L135-L154)
- [Organization name, signed-in role, and People entry](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Organization/OrganizationScreen.swift#L16-L37)
- [Delete organization row for the Leader](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Organization/OrganizationScreen.swift#L40-L42)
- [Delete organization confirmation and request](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Organization/OrganizationScreen.swift#L58-L63)
- [Roster grouped by role](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Organization/PeopleScreens.swift#L9-L58)
- [Load memberships and roster](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Organization/OrganizationActions.swift#L68-L92)
- [Delete organization API call](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Organization/OrganizationActions.swift#L159-L162)
- [Create organization API call](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Organization/OrganizationActions.swift#L195-L201)

**[Zoom Summary Task Extraction](https://trello.com/c/B3RmHuTm/71-zoom-summary-task-extraction)** (primary: Ben; Sprint 3 (Nov 6–Nov 18))

- [Fetch Zoom summary, then automatically request extraction](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Zoom/ZoomSummarySheet.swift#L18-L30)
- [Send extraction request with local timezone and reload outcomes](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Meetings/MeetingActions.swift#L90-L98)
- [Retry extraction from stored source](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Meetings/MeetingDetailScreen.swift#L74-L90)
- [Display generated topics, decisions, people, and tasks](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Meetings/MeetingDetailScreen.swift#L125-L165)
- [Display task counts and visibility-skipped tasks](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Meetings/ProcessingDetailsScreen.swift#L10-L39)

### MVP

**[Task History](https://trello.com/c/kv9Qbzs0/84-task-history)** (primary; Sprint 3 (Nov 6–Nov 18))

- [History list, newest first, with the Current tag](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Tasks/TaskHistoryScreen.swift#L15-L29)
- [Load the task history](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Tasks/TaskHistoryScreen.swift#L31-L39)
- [History entry with changes, source, and expandable details](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Tasks/TaskHistoryScreen.swift#L41-L73)
- [Describe the changes between adjacent snapshots](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Tasks/TaskHistoryScreen.swift#L95-L111)
- [Expanded snapshot fields](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Tasks/TaskHistoryScreen.swift#L113-L133)
- [Load task history API call](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Tasks/TaskActions.swift#L57-L60)
- [Decode complete task snapshots](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Tasks/TaskModels.swift#L66-L84)

**[Change Member Role](https://trello.com/c/hBI91puz/95-change-member-role)** (primary: Ben; Sprint 3 (Nov 6–Nov 18))

- [Role picker and affected-assignment preview](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Organization/PeopleScreens.swift#L105-L129)
- [Refresh role-change preview](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Organization/PeopleScreens.swift#L148-L157)
- [Preview and apply member role API calls](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Organization/OrganizationActions.swift#L101-L117)

**[Change Task Visibility](https://trello.com/c/NRMyAW3i/80-change-task-visibility)** (primary: Ben; Sprint 3 (Nov 6–Nov 18))

- [Audience picker and visibility change request](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Tasks/TaskAudienceSheet.swift#L22-L38)
- [Consequence text for restricting or reopening a task](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Tasks/TaskAudienceSheet.swift#L40-L49)
- [Submit task visibility change and refresh lists](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Tasks/TaskActions.swift#L85-L90)
- [Identify ordinary-member assignees removed by restriction](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Tasks/TaskActions.swift#L96-L98)

**[Change Meeting Visibility](https://trello.com/c/1g5FvNuN/94-change-meeting-visibility)** (primary: Ben; Sprint 3 (Nov 6–Nov 18))

- [Audience picker, linked-task option, and change request](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Meetings/MeetingAudienceSheet.swift#L25-L56)
- [Preview the linked-task changes when the audience changes](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Meetings/MeetingAudienceSheet.swift#L57-L61)
- [Preview and apply meeting visibility API calls](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Meetings/MeetingActions.swift#L55-L72)

**[Embedded Agent](https://trello.com/c/SBMV1TsK/74-embedded-agent)** (primary: Ben; Sprint 3 (Nov 6–Nov 18))

- [Chat transcript with streamed answers](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Ask/AskScreen.swift#L13-L32)
- [Prompt field and Ask button](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Ask/AskScreen.swift#L33-L50)
- [Message bubbles with Markdown answers](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Ask/AskScreen.swift#L54-L81)
- [Send a question and append the streamed answer to the chat](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Ask/AskActions.swift#L10-L34)
- [Send the chat request and check the reply status](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Ask/AskActions.swift#L36-L55)
- [Read server-sent events: text, error, and done](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Ask/AskActions.swift#L56-L81)
- [Authenticated request construction](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/App/AppModel.swift#L63-L72)

**[Synchronize to Google Calendar](https://trello.com/c/YD0RnW9k/107-synchronize-to-google-calendar)** (primary; Sprint 5 (Dec 1–Dec 9))

- [Calendar section with the switch, the calendar menu, and the access message](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Calendar/CalendarSection.swift#L18-L45)
- [Keep the calendar list current as the phone’s calendars change](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Calendar/CalendarSection.swift#L47-L57)
- [Turn the sync on or off and ask for calendar access](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Calendar/CalendarActions.swift#L50-L70)
- [Choose the destination calendar](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Calendar/CalendarActions.swift#L72-L91)
- [Create or update one event per meeting and per dated task](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Calendar/CalendarActions.swift#L93-L113)
- [Write the events, update them in place, and remove the ones that left the list](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Calendar/CalendarActions.swift#L127-L163)
- [Remove the events this app added](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Calendar/CalendarActions.swift#L115-L125)
- [Sync the meetings after they load](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Meetings/MeetingActions.swift#L20-L31)
- [Sync the tasks after they load](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Tasks/TaskActions.swift#L20-L33)
- [Calendar section on the Account screen](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Account/AccountScreen.swift#L24-L24)
- [Calendar access description shown in the iOS permission prompt](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious-Info.plist#L10-L11)

### Stretch Goals

**[Leadership Transfer](https://trello.com/c/CNDBXVUe/16-leadership-transfer)** (primary; Sprint 3 (Nov 6–Nov 18))

- [Leader-only transfer control](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Organization/PeopleScreens.swift#L105-L134)
- [Transfer confirmation and request](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Organization/PeopleScreens.swift#L158-L168)
- [Transfer API call and membership reload](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/frontend/Ingenious/Organization/OrganizationActions.swift#L123-L128)

### Jack’s cards with no code yet

These cards are in Project Backlog.

- [Zoom Notice Intake](https://trello.com/c/edgPY7H4/87-zoom-notice-intake) (Stretch Goals; Sprint 5 (Dec 1–Dec 9))
- [Adding Unapplied Tasks](https://trello.com/c/U4DsHZGT/104-adding-unapplied-tasks) (Stretch Goals; Sprint 5 (Dec 1–Dec 9))
- [Preserve Login Status](https://trello.com/c/mwhRTJmU/105-preserve-login-status) (Stretch Goals; Sprint 5 (Dec 1–Dec 9))
- [Disconnect Zoom](https://trello.com/c/zK2BgDmv/106-disconnect-zoom) (Stretch Goals; Sprint 5 (Dec 1–Dec 9))

## Ben Rao (benyirao): the backend

Primary owner of `core/*`; backup speaker for `frontend/*`. A card is marked **primary** when its Trello member label is Ben. On the other cards Ben is responsible for the lines listed here, which are the ones on the card.

### Skeletal Product

**[Zoom Authentication](https://trello.com/c/eUZFpbhc/2-zoom-authentication)** (primary: Jack; Sprint 1 (Oct 9–Oct 22))

- [Forward OAuth callback to iOS](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/handlers/zoom.py#L30-L58)
- [Authenticate Zoom connection request](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/handlers/zoom.py#L61-L69)
- [Exchange authorization code](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/utils/zoom/credential.py#L12-L67)
- [Verify connected Zoom identity](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/utils/zoom/credential.py#L125-L149)
- [Save connection and synchronize shared credentials](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/utils/zoom/credential.py#L201-L220)
- [Credential locking, upsert, and shared-token updates](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/utils/db/credentials.py#L18-L76)

**[Zoom Token Renewal](https://trello.com/c/NRhZncez/75-zoom-token-renewal)** (primary; Sprint 1 (Oct 9–Oct 22))

- [Reuse access token or refresh near expiration](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/utils/zoom/credential.py#L152-L163)
- [Exchange the refresh token](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/utils/zoom/credential.py#L70-L122)
- [Refresh the shared identity and handle definitive rejection](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/utils/zoom/credential.py#L166-L198)
- [Lock shared credentials during a refresh](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/utils/db/credentials.py#L18-L31)
- [Update shared tokens and remove them after a definitive rejection](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/utils/db/credentials.py#L60-L88)

**[Create/Delete/Read a Task](https://trello.com/c/KWoGBtSA/68-create-delete-read-a-task)** (primary: Jack; Sprint 2 (Oct 23–Nov 5))

- [List accessible current tasks](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/handlers/tasks.py#L19-L58)
- [Create a task with its initial snapshot](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/handlers/tasks.py#L61-L79)
- [Read task details](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/handlers/tasks.py#L82-L100)
- [Delete a task](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/handlers/tasks.py#L299-L316)
- [Validate task fields and eligible assignees](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/utils/information/tasks.py#L78-L140)
- [Read latest task snapshot](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/utils/db/tasks.py#L52-L69)
- [Insert tasks and snapshots; delete tasks](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/utils/db/tasks.py#L162-L235)

**[Create/Delete/Read a Meeting](https://trello.com/c/E6ocLd7R/69-create-delete-read-a-meeting)** (primary: Jack; Sprint 2 (Oct 23–Nov 5))

- [Check hosted Zoom meeting candidates](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/handlers/zoom.py#L72-L84)
- [Register selected Zoom meeting](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/handlers/zoom.py#L87-L133)
- [List and read accessible meetings](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/handlers/meetings.py#L32-L94)
- [Delete meeting while retaining tasks](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/handlers/meetings.py#L205-L227)
- [Verify meeting host and selected occurrence](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/utils/zoom/zoom.py#L60-L153)
- [Read, register, and delete meeting records](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/utils/db/meetings.py#L4-L112)

**[Join/Leave an Organization](https://trello.com/c/VUOFpyUu/72-join-leave-an-organization)** (primary: Jack; Sprint 2 (Oct 23–Nov 5))

- [Join as the acting user without replacing membership](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/handlers/members.py#L15-L28)
- [Leave organization and record assignment cleanup](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/handlers/members.py#L162-L184)
- [Remove membership and prepare task changes](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/utils/information/members.py#L65-L72)
- [Remove current task assignments](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/utils/information/tasks.py#L168-L187)
- [Insert and delete membership records](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/utils/db/members.py#L35-L70)

**[Get Zoom Summary](https://trello.com/c/8JeVvlHD/5-get-zoom-summary)** (primary; Sprint 2 (Oct 23–Nov 5))

- [List completed sessions for a registered meeting](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/handlers/zoom.py#L136-L155)
- [Verify session, associate it, and store summary](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/handlers/zoom.py#L158-L258)
- [List and verify hosted completed sessions](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/utils/zoom/zoom.py#L156-L247)
- [Retrieve exact-session summary from Zoom](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/utils/zoom/zoom.py#L250-L285)
- [Atomically replace saved summary source](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/utils/zoom/zoom.py#L288-L305)
- [Associate actual session and update retrieval status](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/utils/db/meetings.py#L115-L153)

**[Role-Based Visibility](https://trello.com/c/HQGcqCbC/1-role-based-visibility)** (primary; Sprint 1 (Oct 9–Oct 22))

- [Current membership, role thresholds, and visibility rule](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/utils/information/members.py#L8-L62)
- [Enforce current task read and mutation permissions](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/utils/information/tasks.py#L13-L75)
- [Enforce current meeting read and mutation permissions](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/utils/information/meetings.py#L14-L33)
- [Filter task lists by current task visibility](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/handlers/tasks.py#L19-L58)
- [Filter meetings and linked tasks independently](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/handlers/meetings.py#L32-L94)
- [Derive current Leader from database membership](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/utils/db/members.py#L4-L32)

**[Create/Delete/Read an Organization](https://trello.com/c/2cNkk4Ig/70-create-delete-read-an-organization)** (primary: Jack; Sprint 2 (Oct 23–Nov 5))

- [Read an organization and its roster](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/handlers/organizations.py#L19-L32)
- [List and search organizations](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/handlers/organizations.py#L35-L56)
- [Create an organization with its Leader](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/handlers/organizations.py#L59-L73)
- [Delete an organization](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/handlers/organizations.py#L76-L96)
- [Create organization and Leader membership together](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/utils/db/organizations.py#L94-L118)
- [Load current roster and derived Leader role](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/utils/db/members.py#L4-L32)
- [Delete organization](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/utils/db/organizations.py#L134-L143)
- [Organization-owned record cascades](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/db/create.sql#L46-L133)

**[Zoom Summary Task Extraction](https://trello.com/c/B3RmHuTm/71-zoom-summary-task-extraction)** (primary; Sprint 3 (Nov 6–Nov 18))

- [Read saved source, run extraction, and save new tasks atomically](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/handlers/meetings.py#L230-L361)
- [Extraction prompt and structured submission tool](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/utils/harness/summary.py#L21-L44)
- [Run standalone extraction agent](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/utils/harness/summary.py#L47-L96)
- [Validate extracted task fields](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/utils/information/meetings.py#L136-L170)
- [Resolve roster identities and skip visibility-ineligible tasks](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/utils/information/meetings.py#L173-L205)
- [Insert the task identity and its meeting-generated history entry](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/utils/db/tasks.py#L162-L175)
- [Persist meeting-generated snapshot](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/utils/db/tasks.py#L202-L223)
- [Return summary and accessible linked tasks](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/handlers/meetings.py#L53-L94)

### MVP

**[Task History](https://trello.com/c/kv9Qbzs0/84-task-history)** (primary: Jack; Sprint 3 (Nov 6–Nov 18))

- [Read the full history of an accessible task](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/handlers/tasks.py#L103-L111)
- [Task history read under current task and source-meeting access](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/utils/information/tasks.py#L24-L61)
- [Select current state by highest history ID](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/utils/db/tasks.py#L52-L68)
- [Read descending snapshots and source metadata](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/utils/db/tasks.py#L71-L88)
- [Persist complete manual and meeting snapshots](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/utils/db/tasks.py#L178-L223)
- [Complete task-history schema and source constraint](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/db/create.sql#L111-L133)

**[Change Member Role](https://trello.com/c/hBI91puz/95-change-member-role)** (primary; Sprint 3 (Nov 6–Nov 18))

- [Preview assignments removed by demotion](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/handlers/members.py#L31-L59)
- [Change role and record assignment cleanup atomically](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/handlers/members.py#L62-L98)
- [Remove current executives-only assignments](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/utils/information/tasks.py#L168-L187)
- [Update stored membership role](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/utils/db/members.py#L48-L58)
- [Record cleanup as a complete history snapshot](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/utils/db/tasks.py#L178-L199)

**[Change Task Visibility](https://trello.com/c/NRMyAW3i/80-change-task-visibility)** (primary; Sprint 3 (Nov 6–Nov 18))

- [Change visibility and assignments in one history entry](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/handlers/tasks.py#L213-L241)
- [Calculate removed ordinary-member assignees](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/utils/information/tasks.py#L143-L156)
- [Authorize task mutation using current organization state](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/utils/information/tasks.py#L64-L75)
- [Save complete manual snapshot](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/utils/db/tasks.py#L178-L199)

**[Change Meeting Visibility](https://trello.com/c/1g5FvNuN/94-change-meeting-visibility)** (primary; Sprint 3 (Nov 6–Nov 18))

- [Preview linked-task visibility and assignment changes](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/handlers/meetings.py#L97-L137)
- [Apply meeting and optional linked-task changes together](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/handlers/meetings.py#L140-L202)
- [Find tasks linked through any history source](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/utils/db/tasks.py#L4-L38)
- [Calculate assignment removals](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/utils/information/tasks.py#L143-L156)
- [Save task snapshot](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/utils/db/tasks.py#L178-L199)
- [Update meeting visibility](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/utils/db/meetings.py#L53-L63)

**[Embedded Agent](https://trello.com/c/SBMV1TsK/74-embedded-agent)** (primary; Sprint 3 (Nov 6–Nov 18))

- [Admit chat, save prompt, load user history, and start SSE](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/handlers/chat.py#L207-L249)
- [Run native agent with tools, streaming, and startup fallback](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/handlers/chat.py#L118-L204)
- [Deliver assistant text and controlled completion/error events](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/handlers/chat.py#L85-L115)
- [Build the native agent](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/utils/harness/agent.py#L119-L169)
- [Build the request-bound tools: search, task history, and meeting summary](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/utils/harness/toolbox.py#L51-L157)
- [Native weather tool](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/utils/harness/toolbox.py#L23-L48)
- [Save completed assistant and tool messages](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/handlers/chat.py#L73-L82)
- [Load the user-owned conversation](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/utils/db/harness_db.py#L6-L20)
- [Save conversation messages](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/utils/db/harness_db.py#L23-L50)

**[Chunk Embedding](https://trello.com/c/acz9AuKB/79-chunk-embedding)** (primary; Sprint 4 (Nov 19–Nov 30))

- [Split meeting summaries into chunks with original-file byte ranges](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/utils/search/chunking.py#L16-L66)
- [Render and split task history snapshots into chunks with character ranges](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/utils/search/chunking.py#L69-L82)
- [Load the local embedding model](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/utils/search/embedding.py#L9-L32)
- [Embed chunk text locally in batches](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/utils/search/embedding.py#L35-L80)
- [Prepare meeting chunks of at most 500 tokens with embeddings](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/utils/search/indexing.py#L18-L35)
- [Prepare task chunks of at most 500 tokens with embeddings](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/utils/search/indexing.py#L38-L55)
- [Index and store the chunks of new task history snapshots](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/utils/search/indexing.py#L58-L78)
- [Index and store the chunks of a saved meeting summary](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/utils/search/indexing.py#L81-L95)
- [Store chunk rows with their source ranges and embeddings](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/utils/db/chunks.py#L66-L96)
- [Chunk tables with source ranges and 384-dimension vectors](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/db/create.sql#L135-L155)

**[Permission-Filtered Semantic Search (RAG)](https://trello.com/c/7IJGUduC/85-permission-filtered-semantic-search-rag)** (primary; Sprint 4 (Nov 19–Nov 30))

- [Derive the user's search scope from current membership and role](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/utils/search/retrieval.py#L69-L74)
- [Eligible-chunk query that applies membership and visibility before ranking](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/utils/db/chunks.py#L11-L63)
- [Semantic vector search over only the eligible chunks](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/utils/search/retrieval.py#L46-L66)
- [Keyword search over only the visible chunk keys](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/utils/search/retrieval.py#L22-L43)
- [Fuse and diversify the ranked candidates](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/utils/search/retrieval.py#L77-L134)
- [Coordinate the filtered hybrid search and return the closest passages](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/utils/search/retrieval.py#L167-L248)
- [Search tool the agent calls on the user’s behalf](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/utils/harness/toolbox.py#L55-L67)

### Stretch Goals

**[Leadership Transfer](https://trello.com/c/CNDBXVUe/16-leadership-transfer)** (primary: Jack; Sprint 3 (Nov 6–Nov 18))

- [Promote recipient if needed and transfer leadership](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/handlers/members.py#L101-L125)
- [Require current Leader authority](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/utils/information/members.py#L52-L57)
- [Promote recipient to Executive](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/utils/db/members.py#L48-L58)
- [Update organization Leader](https://github.com/JackTaylor42/Ingenious/blob/b28dafd80cad49317897bbb6cc43cf82f8cca380/core/utils/db/organizations.py#L121-L131)

### Ben’s cards with no code yet

These cards are in Project Backlog.

- [Conversation History & Input Budgeting](https://trello.com/c/jUg3pY7z/91-conversation-history-input-budgeting) (Stretch Goals; Sprint 5 (Dec 1–Dec 9))
