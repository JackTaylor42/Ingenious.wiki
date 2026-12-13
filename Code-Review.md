# Code Review

Review assignments and source links come from the [Ingenious Trello cards](https://trello.com/b/fvTBTzUH/ingenious). Code links point to commit `5bf0dd4`.

## Ingenious/core/*
**Primary** Ben \
**Backup** Jack

## Ingenious/frontend/*
**Primary** Jack \
**Backup** Ben

## Trello Cards

### Skeletal Product

[**Zoom Authentication**](https://trello.com/c/eUZFpbhc/2-zoom-authentication) (multiple owner; Sprint 1 (Oct 9–Oct 22))

Ben:

- [Forward OAuth callback to iOS](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/handlers/zoom.py#L29-L57)
- [Authenticate Zoom connection request](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/handlers/zoom.py#L60-L68)
- [Exchange authorization code](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/zoom/credential.py#L12-L70)
- [Verify connected Zoom identity](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/zoom/credential.py#L128-L152)
- [Save connection and synchronize shared credentials](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/zoom/credential.py#L204-L223)
- [Credential locking, upsert, and shared-token updates](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/db/credentials.py#L18-L76)

Jack:

- [Zoom authorization session and callback-state check](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Zoom/ZoomConnection.swift#L10-L47)
- [Build Zoom authorization URL](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Zoom/ZoomActions.swift#L34-L43)
- [Submit authorization code and record connection state](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Zoom/ZoomActions.swift#L63-L71)

[**Zoom Token Renewal**](https://trello.com/c/NRhZncez/75-zoom-token-renewal) (multiple owner; Sprint 1 (Oct 9–Oct 22))

Ben:

- [Reuse access token or refresh near expiration](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/zoom/credential.py#L155-L166)
- [Exchange the refresh token](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/zoom/credential.py#L73-L125)
- [Refresh the shared identity and handle definitive rejection](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/zoom/credential.py#L169-L201)
- [Lock shared credentials during a refresh](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/db/credentials.py#L18-L31)
- [Update shared tokens and remove them after a definitive rejection](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/db/credentials.py#L60-L88)

Jack:

- [Recognize authorization-required responses and offer reconnection](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Zoom/ZoomActions.swift#L53-L61)
- [Reconnect Zoom control](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Zoom/ZoomConnection.swift#L17-L46)

[**Create/Delete/Read a Task**](https://trello.com/c/KWoGBtSA/68-create-delete-read-a-task) (multiple owner; Sprint 2 (Oct 23–Nov 5))

Ben:

- [List accessible current tasks](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/handlers/tasks.py#L19-L58)
- [Create a task with its initial snapshot](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/handlers/tasks.py#L61-L81)
- [Read task details](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/handlers/tasks.py#L84-L102)
- [Delete a task](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/handlers/tasks.py#L291-L308)
- [Require the role’s permission to edit tasks](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/information/members.py#L26-L28)
- [Authorize a task change by edit permission and current visibility](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/information/tasks.py#L65-L74)
- [Validate task fields, visibility, and eligible assignees](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/information/tasks.py#L77-L139)
- [Read latest task snapshot](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/db/tasks.py#L60-L76)
- [Insert tasks and snapshots; delete tasks](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/db/tasks.py#L170-L243)

Jack:

- [Task list with All/My scope picker and New task entry](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Tasks/TasksScreen.swift#L15-L43)
- [Collapsible Todo and Completed task groups](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Tasks/TasksScreen.swift#L45-L73)
- [Submit a new task with its trimmed to-dos and eligible assignees](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Tasks/CreateTaskSheet.swift#L25-L31)
- [Task fields: name, visibility, overview, due date, to-dos, and assignees](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Tasks/CreateTaskSheet.swift#L32-L80)
- [Task details: state, due date, people, overview, and to-dos](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Tasks/TaskDetailScreen.swift#L60-L88)
- [Delete task row for roles that can edit tasks](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Tasks/TaskDetailScreen.swift#L96-L98)
- [Delete confirmation and request](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Tasks/TaskDetailScreen.swift#L112-L122)
- [List, read, create, and change API calls](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Tasks/TaskActions.swift#L19-L91)

[**Create/Delete/Read a Meeting**](https://trello.com/c/E6ocLd7R/69-create-delete-read-a-meeting) (multiple owner; Sprint 2 (Oct 23–Nov 5))

Ben:

- [Check hosted Zoom meeting candidates](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/handlers/zoom.py#L71-L83)
- [Register selected Zoom meeting](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/handlers/zoom.py#L86-L133)
- [List and read accessible meetings](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/handlers/meetings.py#L34-L100)
- [Delete meeting while retaining tasks](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/handlers/meetings.py#L163-L187)
- [Authorize meeting read and edit by current role](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/information/meetings.py#L15-L40)
- [Verify meeting host and selected occurrence](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/zoom/zoom.py#L60-L153)
- [Read, register, and delete meeting records](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/db/meetings.py#L4-L112)

Jack:

- [Register a meeting row for roles that can edit meetings](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Meetings/MeetingsScreen.swift#L18-L23)
- [Meeting list with status, time, and visibility tag](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Meetings/MeetingsScreen.swift#L24-L39)
- [Register the chosen meeting with its title and visibility](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Zoom/RegisterMeetingSheet.swift#L21-L27)
- [Find a hosted meeting by its Zoom number and choose it](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Zoom/RegisterMeetingSheet.swift#L28-L62)
- [Title and visibility fields for the chosen meeting](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Zoom/RegisterMeetingSheet.swift#L63-L70)
- [Zoom number lookup request](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Zoom/RegisterMeetingSheet.swift#L82-L97)
- [Meeting details, role-based controls, and delete confirmation](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Meetings/MeetingDetailScreen.swift#L24-L128)
- [Meeting list and read API calls](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Meetings/MeetingActions.swift#L20-L48)
- [Meeting delete API call](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Meetings/MeetingActions.swift#L75-L83)
- [Zoom meeting lookup and registration API calls](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Zoom/ZoomActions.swift#L73-L97)

[**Join/Leave an Organization**](https://trello.com/c/VUOFpyUu/72-join-leave-an-organization) (multiple owner; Sprint 2 (Oct 23–Nov 5))

Ben:

- [Join with the organization’s current default role without replacing membership](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/handlers/members.py#L17-L30)
- [Leave organization and record assignment cleanup](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/handlers/members.py#L86-L98)
- [Reject the last President’s departure](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/information/members.py#L55-L57)
- [Remove membership and prepare task changes](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/information/members.py#L73-L79)
- [Remove current task assignments](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/information/tasks.py#L159-L169)
- [Check that another President remains](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/db/members.py#L68-L73)
- [Insert a membership with the organization’s default role](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/db/members.py#L76-L86)
- [Delete a membership](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/db/members.py#L97-L102)

Jack:

- [Search organizations and join](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Organization/MembershipScreens.swift#L86-L129)
- [Leave control with the last-President note](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Organization/OrganizationScreen.swift#L43-L45)
- [Leave confirmation and request](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Organization/OrganizationScreen.swift#L55-L60)
- [Search and join API calls](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Organization/OrganizationActions.swift#L280-L296)
- [Leave organization API call](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Organization/OrganizationActions.swift#L249-L258)

[**Get Zoom Summary**](https://trello.com/c/8JeVvlHD/5-get-zoom-summary) (multiple owner; Sprint 2 (Oct 23–Nov 5))

Ben:

- [List completed sessions for a registered meeting](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/handlers/zoom.py#L136-L155)
- [Verify session, associate it, and store summary](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/handlers/zoom.py#L158-L241)
- [Require read access and the role’s permission to edit meetings](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/information/meetings.py#L21-L29)
- [List and verify hosted completed sessions](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/zoom/zoom.py#L156-L247)
- [Retrieve exact-session summary from Zoom](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/zoom/zoom.py#L250-L285)
- [Atomically replace saved summary source](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/zoom/zoom.py#L288-L305)
- [Associate actual session and update retrieval status](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/db/meetings.py#L115-L153)

Jack:

- [Fetch the chosen session's Zoom summary](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Zoom/ZoomSummarySheet.swift#L19-L27)
- [List and choose a completed session](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Zoom/ZoomSummarySheet.swift#L47-L69)
- [Load the completed sessions of the meeting](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Zoom/ZoomSummarySheet.swift#L74-L84)
- [List sessions and retrieve summary API calls](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Zoom/ZoomActions.swift#L99-L120)
- [Zoom and Ingenious summary status rows](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Meetings/ProcessingDetailsScreen.swift#L17-L18)
- [Status wording for the saved Zoom summary and the Ingenious summary](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Meetings/ProcessingDetailsScreen.swift#L27-L49)

[**Role-Based Visibility**](https://trello.com/c/HQGcqCbC/1-role-based-visibility) (multiple owner; Sprint 1 (Oct 9–Oct 22))

Ben:

- [Current membership, President authority, edit permission, and role-based visibility rule](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/information/members.py#L8-L33)
- [Validate role-list visibility against the organization’s roles](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/information/members.py#L36-L52)
- [Enforce current task read permission](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/information/tasks.py#L13-L21)
- [Enforce current task mutation permission](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/information/tasks.py#L65-L74)
- [Enforce current meeting read and mutation permissions](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/information/meetings.py#L15-L40)
- [Filter task lists by current task visibility](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/handlers/tasks.py#L19-L58)
- [Filter meetings and linked tasks independently](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/handlers/meetings.py#L34-L100)
- [Select tasks visible to a role](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/db/tasks.py#L4-L46)
- [Load current members with their roles and edit permissions](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/db/members.py#L4-L19)
- [Role and membership tables with edit permissions](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/db/create.sql#L52-L75)

Jack:

- [Role: its name and whether its holders may edit meetings and tasks](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Shared/SharedModels.swift#L3-L33)
- [Visibility: everyone or chosen roles, and which roles it allows](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Shared/SharedModels.swift#L35-L81)
- [The signed-in user's role and edit permissions](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Organization/OrganizationActions.swift#L34-L66)
- [Load the roster and the roles](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Organization/OrganizationActions.swift#L127-L148)
- [Task controls shown only to roles that can edit tasks](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Tasks/TaskDetailScreen.swift#L58-L99)
- [Meeting controls shown only to roles that can edit meetings](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Meetings/MeetingDetailScreen.swift#L79-L102)
- [Visibility picker: Everyone or chosen roles](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Shared/VisibilityPicker.swift#L13-L36)

[**Create/Delete/Read an Organization**](https://trello.com/c/2cNkk4Ig/70-create-delete-read-an-organization) (multiple owner; Sprint 2 (Oct 23–Nov 5))

Ben:

- [Read an organization and its roster](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/handlers/organizations.py#L22-L35)
- [List and search organizations](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/handlers/organizations.py#L38-L59)
- [Create an organization with its President](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/handlers/organizations.py#L62-L78)
- [Delete an organization](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/handlers/organizations.py#L81-L104)
- [Create organization, built-in roles, and President membership together](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/db/organizations.py#L71-L93)
- [Load current roster with each member’s role](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/db/members.py#L4-L19)
- [List a user’s organizations with their roles](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/db/organizations.py#L30-L43)
- [Delete organization](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/db/organizations.py#L105-L114)
- [Organization-owned record cascades](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/db/create.sql#L44-L141)

Jack:

- [Organization creation form](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Organization/MembershipScreens.swift#L136-L155)
- [Organization name, signed-in role, and People and Roles entries](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Organization/OrganizationScreen.swift#L16-L32)
- [Delete organization row for the President](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Organization/OrganizationScreen.swift#L46-L50)
- [Delete organization confirmation and request](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Organization/OrganizationScreen.swift#L61-L66)
- [Roster grouped by role, President first](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Organization/PeopleScreens.swift#L8-L58)
- [Load memberships and roster](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Organization/OrganizationActions.swift#L104-L135)
- [Delete organization API call](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Organization/OrganizationActions.swift#L260-L268)
- [Create organization API call](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Organization/OrganizationActions.swift#L298-L309)

[**Zoom Summary Task Extraction**](https://trello.com/c/B3RmHuTm/71-zoom-summary-task-extraction) (multiple owner; Sprint 3 (Nov 6–Nov 18))

Ben:

- [Read saved source, run extraction, and publish the summary and task proposals without creating tasks](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/handlers/meetings.py#L190-L300)
- [Extraction prompt and structured submission tool](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/harness/summary.py#L19-L42)
- [Run standalone extraction agent](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/harness/summary.py#L45-L92)
- [Validate extracted task fields](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/information/meetings.py#L159-L193)
- [Resolve roster identities and number every proposal](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/information/meetings.py#L196-L216)
- [Read the saved summary and validate its stored proposals](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/information/meetings.py#L92-L156)
- [Return summary, proposals, and accessible linked tasks](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/handlers/meetings.py#L55-L100)

Jack:

- [Fetch Zoom summary, then automatically request the summary and proposed tasks](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Zoom/ZoomSummarySheet.swift#L18-L30)
- [Send the summary request with local timezone and reload the meetings](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Meetings/MeetingActions.swift#L85-L97)
- [Controls to get the Zoom summary or create the summary again from the saved one](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Meetings/MeetingDetailScreen.swift#L79-L95)
- [Display proposed tasks, applied tasks, topics, decisions, and people](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Meetings/MeetingDetailScreen.swift#L130-L177)
- [Display proposed and applied task counts](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Meetings/ProcessingDetailsScreen.swift#L19-L19)
- [Proposed tasks list with selection and the Apply selected button](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Meetings/MeetingDetailScreen.swift#L179-L219)
- [Proposed task's overview, to-dos, due date, and people](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Meetings/ProposedTaskScreen.swift#L23-L63)

### MVP

[**Task History**](https://trello.com/c/kv9Qbzs0/84-task-history) (multiple owner; Sprint 3 (Nov 6–Nov 18))

Ben:

- [Read the full history of an accessible task](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/handlers/tasks.py#L105-L113)
- [Task history read under current task and source-meeting access](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/information/tasks.py#L24-L62)
- [Select current state by highest history ID](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/db/tasks.py#L60-L76)
- [Read descending snapshots and source metadata](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/db/tasks.py#L79-L96)
- [Persist complete manual and meeting snapshots](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/db/tasks.py#L186-L231)
- [Complete task-history schema and source constraint](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/db/create.sql#L119-L141)

Jack:

- [History list, newest first, with the Current tag](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Tasks/TaskHistoryScreen.swift#L15-L29)
- [Load the task history](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Tasks/TaskHistoryScreen.swift#L31-L39)
- [History entry with changes, source, and expandable details](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Tasks/TaskHistoryScreen.swift#L41-L73)
- [Describe the changes between adjacent snapshots](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Tasks/TaskHistoryScreen.swift#L95-L111)
- [Expanded snapshot fields](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Tasks/TaskHistoryScreen.swift#L113-L133)
- [Load task history API call](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Tasks/TaskActions.swift#L56-L63)
- [Decode complete task snapshots](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Tasks/TaskModels.swift#L63-L86)

[**Change Member Role**](https://trello.com/c/hBI91puz/95-change-member-role) (multiple owner; Sprint 3 (Nov 6–Nov 18))

Ben:

- [Preview assignments removed by a role change](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/handlers/members.py#L33-L46)
- [Change role and record assignment cleanup atomically](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/handlers/members.py#L49-L63)
- [Validate who may change which role](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/information/members.py#L60-L70)
- [Remove current assignments the new role cannot view](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/information/tasks.py#L159-L169)
- [Update stored membership role](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/db/members.py#L89-L94)
- [Record cleanup as a complete history snapshot](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/db/tasks.py#L186-L207)
- [Create a role](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/handlers/roles.py#L47-L61)
- [Change a role’s name and permissions](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/handlers/roles.py#L64-L88)
- [Delete a role and move its members, visibility, and default to a replacement](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/handlers/roles.py#L107-L147)
- [Insert, update, replace, and delete role records](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/db/members.py#L33-L65)

Jack:

- [Role picker and affected-assignment preview](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Organization/PeopleScreens.swift#L104-L131)
- [Refresh the role-change preview](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Organization/PeopleScreens.swift#L147-L152)
- [Preview and apply member role API calls](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Organization/OrganizationActions.swift#L152-L173)
- [Role form: name, edit switches, make default, and delete with a replacement role](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Organization/RoleScreens.swift#L85-L149)
- [Create, change, and delete role API calls](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Organization/OrganizationActions.swift#L175-L214)

[**Change Task Visibility**](https://trello.com/c/NRMyAW3i/80-change-task-visibility) (multiple owner; Sprint 3 (Nov 6–Nov 18))

Ben:

- [Change visibility and assignments in one history entry](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/handlers/tasks.py#L215-L233)
- [Validate the role list and require the editor’s own role in it](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/information/members.py#L36-L52)
- [Decide which assignees can view the task](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/information/tasks.py#L122-L130)
- [Calculate assignees removed by the new visibility](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/information/tasks.py#L142-L147)
- [Authorize task mutation using current organization state](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/information/tasks.py#L65-L74)
- [Save complete manual snapshot](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/db/tasks.py#L186-L207)

Jack:

- [Visibility picker and visibility change request](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Tasks/TaskVisibilitySheet.swift#L23-L36)
- [Consequence text for restricting or reopening a task](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Tasks/TaskVisibilitySheet.swift#L38-L47)
- [Submit task visibility change and refresh lists](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Tasks/TaskActions.swift#L86-L91)
- [Identify the assignees removed by the new visibility](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Tasks/TaskActions.swift#L93-L99)
- [Choose Everyone or chosen roles](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Shared/VisibilityPicker.swift#L13-L36)

[**Change Meeting Visibility**](https://trello.com/c/1g5FvNuN/94-change-meeting-visibility) (multiple owner; Sprint 3 (Nov 6–Nov 18))

Ben:

- [Preview linked-task visibility and assignment changes](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/handlers/meetings.py#L103-L125)
- [Apply meeting and optional linked-task changes together](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/handlers/meetings.py#L128-L160)
- [Authorize a meeting change and claim its guard](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/information/meetings.py#L32-L49)
- [Find tasks linked through any history source](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/db/tasks.py#L4-L46)
- [Calculate assignment removals](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/information/tasks.py#L142-L147)
- [Save task snapshot](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/db/tasks.py#L186-L207)
- [Update meeting visibility](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/db/meetings.py#L53-L63)

Jack:

- [Visibility picker, linked-task option, and change request](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Meetings/MeetingVisibilitySheet.swift#L26-L57)
- [Preview the linked-task changes when the visibility changes](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Meetings/MeetingVisibilitySheet.swift#L58-L63)
- [Preview and apply meeting visibility API calls](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Meetings/MeetingActions.swift#L50-L73)
- [Choose Everyone or chosen roles](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Shared/VisibilityPicker.swift#L13-L36)

[**Embedded Agent**](https://trello.com/c/SBMV1TsK/74-embedded-agent) (multiple owner; Sprint 3 (Nov 6–Nov 18))

Ben:

- [Admit chat, save prompt, load user history, and start SSE](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/handlers/chat.py#L172-L218)
- [Run the native agent with tools and streaming](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/handlers/chat.py#L119-L169)
- [Deliver assistant text and controlled completion/error events](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/handlers/chat.py#L85-L116)
- [Build the native agent with per-tool call limits](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/harness/agent.py#L115-L122)
- [Discover the chat tools and load their call limits](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/harness/toolbox.py#L16-L48)
- [Search tool](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/toolbox/search.py#L7-L27)
- [Task history tool](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/toolbox/tasks.py#L13-L52)
- [Meeting summary tool](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/toolbox/meetings.py#L13-L30)
- [Organization and roster tools](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/toolbox/organizations.py#L15-L45)
- [Per-run tool call limits](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/toolbox.toml#L2-L5)
- [Build the chat model from the runner configuration](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/harness/runners.py#L14-L49)
- [Save completed assistant and tool messages](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/handlers/chat.py#L73-L82)
- [Load the user-owned conversation](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/db/harness_db.py#L6-L20)
- [Save conversation messages](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/db/harness_db.py#L23-L50)

Jack:

- [Chat transcript with streamed answers](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Ask/AskScreen.swift#L13-L32)
- [Prompt field and Ask button](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Ask/AskScreen.swift#L33-L50)
- [Message bubbles with Markdown answers](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Ask/AskScreen.swift#L54-L81)
- [Send a question and append the streamed answer to the chat](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Ask/AskActions.swift#L10-L34)
- [Send the chat request and check the reply status](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Ask/AskActions.swift#L36-L55)
- [Read server-sent events: text, error, and done](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Ask/AskActions.swift#L56-L81)
- [Authenticated request construction](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/App/AppModel.swift#L64-L73)

[**Synchronize to Google Calendar**](https://trello.com/c/YD0RnW9k/107-synchronize-to-google-calendar) (Sprint 5 (Dec 1–Dec 9))

Primary owner: Jack

- [Calendar section with the switch, the calendar menu, and the access message](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Calendar/CalendarSection.swift#L18-L45)
- [Keep the calendar list current as the phone’s calendars change](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Calendar/CalendarSection.swift#L47-L57)
- [Turn the sync on or off and ask for calendar access](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Calendar/CalendarActions.swift#L50-L70)
- [Choose the destination calendar](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Calendar/CalendarActions.swift#L72-L91)
- [Create or update one event per meeting and per dated task](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Calendar/CalendarActions.swift#L93-L113)
- [Write the events, update them in place, and remove the ones that left the list](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Calendar/CalendarActions.swift#L127-L163)
- [Remove the events this app added](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Calendar/CalendarActions.swift#L115-L125)
- [Sync the meetings after they load](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Meetings/MeetingActions.swift#L20-L31)
- [Sync the tasks after they load](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Tasks/TaskActions.swift#L20-L33)
- [Calendar section on the Account screen](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Account/AccountScreen.swift#L24-L24)
- [Calendar access description shown in the iOS permission prompt](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious-Info.plist#L10-L11)

[**Chunk Embedding**](https://trello.com/c/acz9AuKB/79-chunk-embedding) (Sprint 4 (Nov 19–Nov 30))

Primary owner: Ben

- [Split meeting summaries into chunks with original-file byte ranges](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/search/chunking.py#L13-L76)
- [Render and split task history snapshots into chunks with character ranges](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/search/chunking.py#L79-L92)
- [Load the local embedding model](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/search/embedding.py#L10-L35)
- [Embed chunk text locally in batches](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/search/embedding.py#L38-L82)
- [Prepare meeting chunks within the 500-token budget with embeddings](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/search/indexing.py#L19-L40)
- [Prepare task chunks within the 500-token budget with embeddings](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/search/indexing.py#L43-L62)
- [Index and store the chunks of new task history snapshots](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/search/indexing.py#L65-L89)
- [Index and store the chunks of a saved meeting summary](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/search/indexing.py#L92-L106)
- [Chunk size, overlap, and embedding batch settings](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/config.toml#L23-L25)
- [Store chunk rows with their source ranges and embeddings](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/db/chunks.py#L66-L96)
- [Chunk tables with source ranges and 384-dimension vectors](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/db/create.sql#L143-L163)

[**Permission-Filtered Semantic Search (RAG)**](https://trello.com/c/7IJGUduC/85-permission-filtered-semantic-search-rag) (Sprint 4 (Nov 19–Nov 30))

Primary owner: Ben

- [Eligible-chunk query that applies membership and role visibility before ranking](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/db/chunks.py#L11-L63)
- [Semantic vector search over only the eligible chunks](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/search/retrieval.py#L53-L74)
- [Keyword search over only the visible chunk keys](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/search/retrieval.py#L20-L50)
- [Fuse and diversify the ranked candidates](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/search/retrieval.py#L77-L147)
- [Coordinate the filtered hybrid search, recheck access, and return the closest passages](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/search/retrieval.py#L182-L267)
- [Resolve candidate chunks again under the caller’s current membership and role](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/db/chunks.py#L105-L130)
- [Reload each selected source under the caller’s current role before opening its text](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/db/chunks.py#L133-L194)
- [Search tool the agent calls on the user’s behalf](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/toolbox/search.py#L7-L27)

### Stretch Goals

[**Leadership Transfer**](https://trello.com/c/CNDBXVUe/16-leadership-transfer) (multiple owner; Sprint 3 (Nov 6–Nov 18))

Ben:

- [Preview the assignments a role change would remove](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/handlers/members.py#L33-L46)
- [Appoint a President or change a role](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/handlers/members.py#L49-L63)
- [Only a President may appoint; a President may change only their own role, and not if last](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/information/members.py#L55-L70)
- [Check that another President remains](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/db/members.py#L68-L73)
- [Update stored membership role](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/utils/db/members.py#L89-L94)
- [A President leaves only when another President remains](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/handlers/members.py#L86-L98)
- [Account deletion is rejected for the last President](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/core/handlers/users.py#L122-L148)

Jack:

- [Appoint as President control, with Remove from organization](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Organization/PeopleScreens.swift#L132-L141)
- [Appoint confirmation and request](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Organization/PeopleScreens.swift#L153-L163)
- [Role list: a President choosing another role steps down](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Organization/PeopleScreens.swift#L110-L126)
- [Only a President manages people, and a President only while another remains](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Organization/PeopleScreens.swift#L74-L82)
- [Change role API call, then reload the organization](https://github.com/JackTaylor42/Ingenious/blob/5bf0dd4444a23d4f5ced3c323d4c5ea3ad969a3f/frontend/Ingenious/Organization/OrganizationActions.swift#L162-L173)


