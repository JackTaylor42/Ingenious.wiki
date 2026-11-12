# Frontend Layout

The iPhone app is in [`frontend/Ingenious/`](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious). Each feature has its own folder, and each screen or sheet has its own file, so the code for a feature is one folder away. Every type and function carries a comment in the course's REQUIRES / MODIFIES / EFFECTS format.

## Folders

| Folder | Files |
| --- | --- |
| `App/` | `IngeniousApp.swift`: the app entry point, `RootView` (chooses the Welcome screen, the no-organization screen or the tabs) and `MainTabs`. `AppModel.swift`: the shared `@Observable` state, the request pipeline (`request`, `send`, `post`, `read`, `change`), sign-in, sign-out and account deletion. |
| `Shared/` | `Theme.swift`: colors and Figtree font styles. `Components.swift`: small reusable views and date formatting. `EditSheet.swift`: the Cancel and Save sheet every edit screen uses. `KeyboardDismissal.swift`: tap outside a text field to put the keyboard away. `SharedModels.swift`: `Position`, `Audience`, `Person`, `APIError` and the date and `Result` helpers. |
| `Account/` | `WelcomeScreen.swift`: sign in and create account. `AccountScreen.swift`: the account, its Zoom section, sign out and delete account. |
| `Zoom/` | `ZoomConnection.swift`: `ConnectZoomButton` and `ZoomConnectionSection`. `RegisterMeetingSheet.swift`: find a Zoom meeting by number and register it. `ZoomSummarySheet.swift`: choose an ended session and fetch Zoom's summary. `ZoomModels.swift`, `ZoomActions.swift`: the Zoom types and the Zoom server calls. |
| `Meetings/` | `MeetingsScreen.swift`: the list. `MeetingDetailScreen.swift`: one meeting, with its status, summary and executive controls. `ProcessingDetailsScreen.swift`, `MeetingAudienceSheet.swift`, `StatusLine.swift`, `MeetingModels.swift`, `MeetingActions.swift`. |
| `Tasks/` | `TasksScreen.swift`: the list. `TaskDetailScreen.swift`: one task. `TaskHistoryScreen.swift`: its history. `CreateTaskSheet.swift`, `EditTaskSheets.swift` (overview, to-dos, due date, assign), `TaskAudienceSheet.swift`, `TaskRow.swift`, `TaskModels.swift`, `TaskActions.swift`. |
| `Organization/` | `OrganizationScreen.swift`: the tab's home. `PeopleScreens.swift`: the people list and `PersonSheet` (roles, transfer leadership, remove). `MembershipScreens.swift`: switch, join, create and the no-organization screen. `OrganizationModels.swift`, `OrganizationActions.swift`. |
| `Ask/` | `AskScreen.swift`: the chat. `AskModels.swift`: `ChatLine`. `AskActions.swift`: `ask` and the streaming reader. |

## How the files are named

- A file ending in `Screen.swift` or `Screens.swift` is a full screen, and one ending in `Sheet.swift` or `Sheets.swift` is a sheet.
- `...Models.swift` holds the types decoded from the server.
- `...Actions.swift` is an extension of `AppModel` with that feature's server calls. The state itself stays in `App/AppModel.swift`.

## Where each Trello card lives

These are the cards with frontend code. The others have none: Zoom Token Renewal, Sign-In Check on Requests, Chunk Embedding, RAG and Cited Chunk Reference. Each card's Frontend Code links point at the same files.

| Trello card | Files |
| --- | --- |
| CRUD account | [Account/WelcomeScreen.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Account/WelcomeScreen.swift), [App/AppModel.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/App/AppModel.swift), [Account/AccountScreen.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Account/AccountScreen.swift) |
| CRUD meeting | [Meetings/MeetingDetailScreen.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Meetings/MeetingDetailScreen.swift), [Meetings/MeetingActions.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Meetings/MeetingActions.swift), [Meetings/MeetingsScreen.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Meetings/MeetingsScreen.swift), [Meetings/ProcessingDetailsScreen.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Meetings/ProcessingDetailsScreen.swift), [Meetings/MeetingModels.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Meetings/MeetingModels.swift) |
| CRUD organization | [Organization/MembershipScreens.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Organization/MembershipScreens.swift), [Organization/OrganizationActions.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Organization/OrganizationActions.swift), [App/IngeniousApp.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/App/IngeniousApp.swift), [Organization/OrganizationScreen.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Organization/OrganizationScreen.swift) |
| CRUD people | [Organization/MembershipScreens.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Organization/MembershipScreens.swift), [Organization/OrganizationActions.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Organization/OrganizationActions.swift), [Organization/PeopleScreens.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Organization/PeopleScreens.swift) |
| CRUD task | [Tasks/TasksScreen.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Tasks/TasksScreen.swift), [Tasks/CreateTaskSheet.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Tasks/CreateTaskSheet.swift), [Tasks/TaskActions.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Tasks/TaskActions.swift), [Tasks/TaskDetailScreen.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Tasks/TaskDetailScreen.swift), [Tasks/TaskHistoryScreen.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Tasks/TaskHistoryScreen.swift), [Tasks/EditTaskSheets.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Tasks/EditTaskSheets.swift) |
| Zoom Authentication | [Zoom/ZoomConnection.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Zoom/ZoomConnection.swift), [Zoom/ZoomActions.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Zoom/ZoomActions.swift) |
| Meeting Registration | [Meetings/MeetingsScreen.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Meetings/MeetingsScreen.swift), [Zoom/RegisterMeetingSheet.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Zoom/RegisterMeetingSheet.swift), [Zoom/ZoomActions.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Zoom/ZoomActions.swift) |
| Role-Based Visibility | [Organization/MembershipScreens.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Organization/MembershipScreens.swift), [Organization/PeopleScreens.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Organization/PeopleScreens.swift), [Shared/SharedModels.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Shared/SharedModels.swift), [Tasks/TaskDetailScreen.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Tasks/TaskDetailScreen.swift), [Meetings/MeetingDetailScreen.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Meetings/MeetingDetailScreen.swift) |
| Get Zoom Summary | [Zoom/ZoomSummarySheet.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Zoom/ZoomSummarySheet.swift), [Zoom/ZoomActions.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Zoom/ZoomActions.swift), [Meetings/MeetingDetailScreen.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Meetings/MeetingDetailScreen.swift) |
| Summary Task and Detail Extraction | [Meetings/MeetingDetailScreen.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Meetings/MeetingDetailScreen.swift), [Meetings/MeetingActions.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Meetings/MeetingActions.swift), [Meetings/MeetingModels.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Meetings/MeetingModels.swift), [Meetings/ProcessingDetailsScreen.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Meetings/ProcessingDetailsScreen.swift) |
| Change Meeting Visibility | [Meetings/MeetingAudienceSheet.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Meetings/MeetingAudienceSheet.swift), [Meetings/MeetingActions.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Meetings/MeetingActions.swift) |
| Change Task Visibility | [Tasks/TaskAudienceSheet.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Tasks/TaskAudienceSheet.swift), [Tasks/TaskActions.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Tasks/TaskActions.swift) |
| Assign People to Tasks | [Tasks/EditTaskSheets.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Tasks/EditTaskSheets.swift), [Tasks/TaskActions.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Tasks/TaskActions.swift) |
| Track Task History | [Tasks/TaskHistoryScreen.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Tasks/TaskHistoryScreen.swift), [Tasks/TaskActions.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Tasks/TaskActions.swift) |
| Agent Loop | [Ask/AskScreen.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Ask/AskScreen.swift), [Ask/AskActions.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Ask/AskActions.swift) |
| Change Membership | [Organization/OrganizationActions.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Organization/OrganizationActions.swift) |
| Remove Member and Leave | [Organization/PeopleScreens.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Organization/PeopleScreens.swift), [Organization/OrganizationScreen.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Organization/OrganizationScreen.swift), [Organization/OrganizationActions.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Organization/OrganizationActions.swift) |
| Context Compression | [Ask/AskActions.swift](https://github.com/JackTaylor42/Ingenious/blob/main/frontend/Ingenious/Ask/AskActions.swift) |

## Comments

Each type and function has a block above it:

```swift
/// REQUIRES: what must be true before the call.
/// MODIFIES: what it changes outside its own scope; Nothing. if nothing.
/// EFFECTS: what it does and returns.
```

Views and model types follow the same three fields: REQUIRES is what the view needs in the environment or what the type decodes from, MODIFIES is the model state and server data the view changes, and EFFECTS is what it shows or represents.
