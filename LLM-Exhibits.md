# LLM Exhibits

The three items from the Scoping exercise, in one file: (1) a one-page audit table, (2) a one-page summary of each of Exhibits E-A to E-G and G-A to G-E in chronological order, and (3) the full Exhibits E-A to E-G and G-A to G-E in chronological order. The UI/UX exercise adds Exhibits E-DA, E-DB, G-DA, G-DB and G-DC to each of the three parts, after the scoping exhibits.

**Card ids.** The SM-nn ids in these exhibits are the ids of the first Story Map. The Trello board now uses card names; the [Project Architecture and Features](Project-Architecture-and-Features#card-names-v1-ids-and-the-trello-board) page maps each id to its Trello card name.

## 1. Audit table: critiques, adjustments, outcomes

| Exhibit Name | Key Criticisms Identified | Adjustment Made | Final Outcome |
| --- | --- | --- | --- |
| **E-A** Pain points (critiqued in G-A, 3 rounds) | R1: top rank merged two problems and counted one incident twice; "no summaries" is a situation, not a complaint; row 4 is partly joking; engagement missing. R2: key cell misquoted; `V3` and `V4` tested unevenly; "no harm" rule applied unevenly. R3: the merge did too much work; importance scale measures specificity, not severity; no order without row 4; leader-versus-member counter-signal buried. | Split and recounted; added row-4 notes and counts with and without it; merged `V3`/`V4` in R2, then undid the merge in R3; "gaps with no reported harm" list; engagement theme; counter-signals section; renamed importance scale; "how fragile this ranking is" section. | Every pain point is 1 of 3; `V2` and `V3` tied first. Critiques stayed Substantial and began to contradict each other, so the loop was stopped; the exhibit shows alternatives instead of one order. |
| **E-B** Features (critiqued in G-B, 3 rounds) | R1: top feature rested on an inflated count; summaries had the weakest evidence; no separation of asked-for from inferred. R2: ordering rule misapplied; weak links beat direct ones; top row mixed a promised and an inferred feature. R3: rule was loosened to give rank 1 a feature; reminders' link to `V4` unsupported; chat delivery is a channel, not a feature; effect of row 4 not shown. | "Requested by an interviewee?" column; Direct/Partial labels; new ordering rule stated; notices split from reminders; chat delivery folded into notices; ties by distinct respondents; order without row 4; finding stated plainly. | Meeting notices first (not in the value proposition); the proposal's features address the top incidents only weakly. Still Substantial after 3 rounds; loop stopped; limits stated. |
| **E-C** Agreed designs (Goldfish 2; critique G-C) | Goldfish 2: could say what E-C builds, not why; 24 gaps; no link to E-A or E-B. Goldfish 3: effort on access control and cross-organization sharing nobody asked for; top pain points barely addressed; Zoom dependence; scope too large; success criteria untestable. | Added Section 3 (provenance, glossary, map to E-A and E-B, functionality levels, findings, seven open questions). **No design decision was changed**; they belong to the team. | Verdict Substantial. Recorded as open questions for the team; the scoping step chooses a small slice. G-C was not fed back for design revision. |
| **E-D** Unit-testable features | No separate review. Inherits the E-C weaknesses above. | Earlier updated to match E-C changes (blocks, notifications, new checks). Used as the source of Rigorous Features. | 123 features, 19 exclusion checks. **Not independently reviewed.** |
| **E-E** Top 3 Base Scopes (critiqued in G-D, 2 rounds) | R1: nodes bundle several jobs; missing Zoom permission, scheduler, change detection, attendance; counts too low; top three unstable. R2: Arc C inconsistent with its own note and fell out of the top three; T = 4 counts the stack; tie broken two inconsistent ways; bases overlap. | Added missing nodes; reworded arcs F and B; corrected Arc C; stated an evidence-order tie rule; named pivotal nodes; stated limits and node union. | Top 3: F, A, D (B the alternate). Provisional. Still Substantial after 2 rounds; third version not re-reviewed. |
| **E-F, E-G** Stretch goals (critiqued in G-E, 2 rounds) | R1: "0 net-new" hides work; shared access, push and Zoom parts have no owner; B-A-G "lowest risk" unsupported. R2: unannounced ties; Arcs C and A lacked data sources; H on A needs a task store; one Zoom login serves three features. | Regenerated on corrected arcs; cautions and a single recommended path written in (Arc D, then F, then G); weakest pairing named. | Stretch goals G and D for F, H and G for A, F and G for D. Provisional; third versions not re-reviewed. |
| **E-DA** UX interactions specification (critiqued in G-DA by Goldfish 1, 6 rounds) | R1: "hidden means absent" contradicted by History, chips and passages; controls named but not placed; save, confirm and absent-versus-disabled differed from sheet to sheet. R2: hidden content handled three ways; who may remove a member; manual task changes versus "left out"; missing state machines. R3: prototype data and behavior unspecified; Switch user wiped the data. R4: red line collided with helper text; custom parts versus "standard controls only"; an Ask thread leaked an executives-only answer; no passage text. R5: mostly internal contradictions and test-data mistakes; unreachable error states; wireframes requested. R6: small contradictions and wrong examples; one product decision flagged by the spec. | One rule for what a member may learn about an executives-only meeting; one confirm-and-save pattern; "the app never switches tabs by itself"; a status table of words, symbols and colors; a full prototype section (seed data, timers, Ask answers, Demo only controls); tab badges as the only notifications; empty-state grids; a Zoom gate; wireframes. | Version 9. Critiques stayed Substantial through round 6, but the reviewer judged about 80 percent buildable; the loop was stopped for time. The round-6 fixes (v7) were not re-reviewed. One decision remains for the team: whether task text from an executives-only meeting may be shown to members. |
| **E-DA** (audited in G-DB by Goldfish 2, 3 rounds) | R1: Zoom was only a repair screen, not a required step; no reaction to a failure for whoever added the meeting; thin processing report; no "also apply to tasks" choice; no leave action for the leader; three equal blue buttons; extra colors; errors that vanish after five seconds; a forced tab switch. R2: all 16 StoryMap cards map to screens; a count that could include an executives-only task; contradictory data; red used outside the color rule; the gate had no exit; unreachable failure states. R3: no screen for organization creation and choice; more colors than one accent; contrast; custom error line; scripted failures made the main flow look broken; Proposal items left out. | Zoom connection became a required gate; the processing report gained tasks found, items left out and not-applied assignments, filtered by role; the meeting badge and "For you" tag; "also apply to tasks"; palette cut to red for problems, orange for the banner, gray otherwise; unified confirmations; scripted failures moved behind Demo only switches; excluded Proposal items listed with reasons. | Substantial after 3 rounds; stopped for time; the v7 fixes were not audited again. Creating and choosing organizations is not designed (stated in E-DA). |
| **E-DB** Screen mockups (critiqued in G-DC by Goldfish 3, 2 rounds) | R1 (169 screens): History counts that did not add up; one visibility screen staged with the wrong item; inline titles that named the item; expanding rows that looked like pushing rows; custom colors for tags, disabled buttons and switches; three different empty and error patterns; many missing states. R2 (213 screens): text matched E-DA almost word for word; no file showed a task, meeting or Source pushed from another screen with the right Back label; two Stretch files unreachable with the scripted data; Ask, Try again and Show more under 44 points; gray Cancel on the Zoom sheet; no Done key on the number pad; shortened inline titles; loading and error files missing for six screens. | Rebuilt from 169 to 213 screens (E-DA v8); after round 2, E-DA v9 (seven clarifications) and 242 screens, including cross-tab navigation, loading and error files, meeting versions of the visibility sheet states, pull to refresh and two more larger-text screens. | Minor after round 2; the final pass was not re-reviewed. Kept on purpose and listed: gray Tasks badge, blue Welcome rows, no Leave alert (Stretch), two illustrative Stretch files. |

**Process notes.** The E-A/E-B review loop was stopped after three rounds because critiques began to contradict each other and three form responses cannot settle the disagreements. The scoping reviews (G-D, G-E) stopped after two rounds each because of time. Goldfish 1 ran as separate new sessions; Goldfish 2 to 5 ran as isolated sub-agent sessions launched from the coordinating Claude Code session, each given only the exhibits named for it. Every Goldfish and Elephant prompt included the "no code" instruction and a plain-English instruction. Where this table says "not reviewed again", the final version has not been checked by a fresh reviewer. The UI/UX reviews (Goldfish 1 and 2 of E-DA, Goldfish 3 of E-DB) also ran as isolated sub-agent sessions given only the files named for them; Goldfish 1 and 2 were stopped at "Substantial" and Goldfish 3 at "Minor" because the work was due, and the last fixes in each case were not reviewed by a further fresh session.

## 2. One-page summary of each exhibit (chronological)

Each summary below fits on one page. Two supplementary summaries, for the Goldfish 2 review and the Phase 2 extraction, are included because they are steps of the same process that have no exhibit letter.

### Summary: Exhibit E-A: Interview pain points, ranked

Produced by the Elephant (original draft, then three revisions after Goldfish 1 critiques G-A). Inputs: the stakeholder questionnaire responses and the project proposal deck.

**What it is.** A ranked list of the problems stakeholders described that relate to the app's value proposition (task and meeting tracking, structured summaries, a searchable memory bank). It rests on **three short written form responses**, not spoken interviews, and says so first: all three came from one circle of acquaintances, one respondent's answers are partly joking, and only one respondent is a general member.

**Final ranking (each 1 of 3 respondents).**

1.  **Missed meeting and the week's task overview** (`V2`), tied for first.
2.  **A planned event cancelled** (`V3`), tied for first. Whether "the organization" was an outside group or the respondent's own club is ambiguous.
3.  **Delegated work left undone** (`V4`), from the row-4 respondent only (0 of 2 without that row).
4.  **Difficulty learning decision details** (`Q2`, `W2`), the only "ongoing difficulty" rather than a specific incident.

**Other sections.** *Gaps with no reported harm* (not ranked): no summaries in one club, extra meetings for different schedules, decisions seldom revisited, and nobody reading minutes often. *Engagement and attendance* (a theme not counted, since the value proposition mostly does not address it): all three clubs described engagement efforts, two use points, two track attendance. *Counter-signals:* the only general member reports the pain while the two leaders say they know every decision, and one leader keeps decisions need-to-know on purpose. A slide-by-slide check shows several claims in the proposal deck's stakeholder slides are not supported by the responses.

**How fragile it is.** The exhibit states that the order depends on three responses, one joking row and the reading of a few ambiguous cells. A table shows the order without row 4 and the alternative counts if `V3` and `V4` were merged (2 of 3).

**Use downstream.** E-A's ranking sets the weights of the Story Arcs in Phase 2.

---

### Summary: Exhibit E-B: Value-proposition features, prioritized

Produced by the Elephant (original draft, then three revisions after Goldfish 1 critiques G-B). Inputs: E-A and proposal slides 6 to 11.

**What it is.** The features from the proposal ordered by how they relate to E-A's ranked pain points. It is an analytical priority, **not a preference order stated by interviewees**: the questionnaire asked what clubs do today, so no feature was requested by an interviewee and no one mentioned AI.

**Ordering rule.** A feature's position follows the highest-ranked pain point it directly addresses or partly mitigates. Every link is labeled **Direct** or **Partial**. Ties go to Direct links, then to the feature linked to more distinct respondents.

**Final order.**

1.  **Meeting notices with time and purpose**, delivered in the chat apps clubs use (Slack, GroupMe). The only Direct link (to `V2`), but *not in the value proposition*.
2.  **Delegated-task list**: Partial links to `V2` and `V4`.
3.  Tied: **meeting summaries**, **searchable decision and task history**, **shared schedule**, **task reminders**. All rest on respondent 2 alone, with Partial links.

**What the rule finds.** No feature acts on the cancelled event (`V3`), and delegated work left undone (`V4`) has only one weak link. The proposal's own features address the top-ranked incidents weakly or not at all. Without row 4, the task list falls into the tie.

**Other sections.** Practices clubs already use but the proposal does not offer (attendance tracking, points, incentives). Unranked: the availability heat map (its only support is a gap), Discord, Zoom, file organizing, file upload. A *How fragile this ranking is* section warns that a different reasonable reading of E-A changes the order.

**Use downstream.** E-B's links decide which arcs inherit which weight in Phase 2.

---

### Summary: Exhibit G-A: Critiques of Exhibit E-A (three rounds)

Produced by Goldfish 1: three brand-new sessions acting as a senior product manager, each checking E-A against the questionnaire and deck.

**Round 1 (8 problems, Substantial).** The top pain point merged two different problems and counted the missed-meeting incident twice; "no summaries" described a situation, not a complaint; the cancellation was outside the value proposition; respondent 4's partly joking answers were not checked; engagement and attendance were missing; the weakest ranks padded the list; "importance" was undefined; the tiny sample was not stated. *Adjustment:* split the merged item, added a row-4 reliability note and counts with and without it, added an engagement theme and a sample warning.

**Round 2 (12 problems, Substantial).** The key cell `V2` was misquoted and has two readings; `V3` was dropped by a test `V4` would also fail; "no harm" was applied unevenly; a better reason was needed for leaving out `L4`; ties ignored the without-row-4 count; slide-claim failures were not listed. *Adjustment:* quoted `V2` exactly, merged `V3` and `V4`, created a "gaps with no reported harm" list, listed failing slide claims.

**Round 3 (11 problems, Substantial).** The reviewer partly *reversed* round 2: the merge pulled an out-of-scope incident to first place; the importance scale measures how specific an answer is, not how bad it was; the order without row 4 was not shown; the leader-versus-member counter-signal was buried; a third reading of `V2`; smaller wording and slide-check points. *Adjustment (final pass):* undid the merge, renamed the scale, added the without-row-4 order, the counter-signals section and a "how fragile this ranking is" section, and fixed the small items.

**Final outcome.** Critiques stayed Substantial after three rounds and began to contradict each other, because three form responses cannot settle the disagreements. The loop was stopped and the exhibit now shows its alternatives instead of one order.

---

### Summary: Exhibit G-B: Critiques of Exhibit E-B (three rounds)

Produced by Goldfish 1: three brand-new sessions acting as a senior product manager, each checking E-B against E-A, the questionnaire, and the deck.

**Round 1 (8 problems, Substantial).** The top feature rested on an inflated count; the headline summary feature had the weakest evidence; the order broke its own rule (notifications ranked too low); needs asked for and the author's inferences were not separated; one row used evidence that cut the other way; a channel-integration row had no pain point; low use was treated as unmet demand; points and attendance sat in a footnote. *Adjustment:* restated counts, added a "Requested by an interviewee?" column (No for every row), moved notices up, rewrote the ordering rule.

**Round 2 (9 problems, Substantial).** The rule was misapplied (a task list that "does not act on the cause" ranked above a schedule); weak links beat direct ones; chat delivery was left unranked though the evidence pointed to it; the top row bundled a promised feature with an inferred one; the notes on delegated work were too generous. *Adjustment:* re-derived the order, split task reminders from meeting notices, ranked chat delivery with notices.

**Round 3 (11 problems, Substantial).** The reviewer reversed parts of round 2: ranking by pain-point position put weak links above direct ones; the rule was loosened so that rank 1 would get a feature; reminders' link to `V4` was unsupported; chat delivery is a channel for notices, not a feature; the effect of row 4 was only described in words; ties counted one person twice. *Adjustment (final pass):* dropped reminders' link to `V4`, folded chat delivery into meeting notices, broke ties by distinct respondents, added the order without row 4, and stated the finding that the proposal's features address the top incidents only weakly.

**Final outcome.** Still Substantial after three rounds, with later rounds partly contradicting earlier ones. The loop was stopped and the exhibit states how fragile its order is.

---

### Summary: Exhibit E-C: Agreed feature designs and ruled-out options

Produced by the Elephant in a long design discussion with the team's design lead; reviewed by Goldfish 2 and Goldfish 3 (G-C). Section 3 was added after review.

**What it is.** The team's settled design for a student-organization mobile app with a backend AI agent, plus a list of options explicitly ruled out. "Agreed" means agreed by the project team; nothing here has been tested with stakeholders.

**Main parts of the design.**

- **Organizations and access:** any user creates an organization and becomes its leader; executives, department leaders and members; access by department and individual grants, blocks (scoped to the organization that issues them), mandatory visibility for executives and department leaders, and private saved groups.
- **Meetings:** create or register Zoom meetings, optional departments and people, sharing across organizations, cancellation and agent actions with human approval.
- **Content pipeline:** Zoom notifies the backend when a transcript is ready; duplicates are ignored; failures become "source error" records; members can upload minutes or transcripts. The language model turns content into task-based summaries and creates or updates tasks automatically; uncertain assignments stay unresolved.
- **Tasks:** versioned history with manual undo, newer evidence applied automatically, assignees notified of reversals, daily reminders from seven days before a due date, meeting-change notices and a weekly digest.
- **Search and agent:** access filtering first, then meaning, keyword and metadata ranking; a streamed chat agent. Google Calendar availability heat map for leaders.

**Ruled out:** other meeting platforms and chat integrations (GroupMe, Discord), guessing an organization from a Zoom account, treating a meeting link as permission, replacing uploads with later automatic transcripts, agenda drafting, organization-wide blocks, and several earlier access schemes.

**Added after review (Section 3).** Provenance, a glossary, a map to E-A and E-B, the three functionality levels, the reviewers' main findings, and seven open questions for the team. **No design decision was changed.**

---

### Summary: Goldfish 2 review: Can E-C be explained from E-A, E-B and E-C alone?

Supplementary summary (a review step in the assignment that has no exhibit letter). Produced by Goldfish 2, a brand-new session acting as a staff software engineer, given only E-A, E-B and E-C.

**What the Goldfish said E-C is.** A mobile app for student organizations that schedules meetings, tracks tasks, turns meeting content into structured summaries, and keeps a searchable memory bank. All AI work runs on a server; the phone takes questions and shows answers. Members register Zoom meetings or upload minutes; the server turns the content into task-based summaries, creates and updates tasks (versioned, with manual undo), sends reminders and notices, and shows a Google Calendar availability heat map to leaders. Most of the document is detailed rules for who can see what. The Goldfish also described what E-C deliberately leaves out (GroupMe and Discord, guessing a club from a Zoom account, treating a link as permission).

**Result: "Mostly" for what, "No" for why.** It could explain what E-C builds but not why, because E-C never connected to E-A or E-B. It listed **24 gaps**, rated Substantial overall:

- No mapping from E-C features to pain points or to E-B's features; the biggest parts (Zoom, cross-club sharing, the detailed access system) had no support in the documents.
- E-C excluded chat-app delivery that E-B's top feature needs, and never said whether in-app push was the only channel or whether notices include the meeting's purpose.
- Undefined terms: skeletal product, MVP, memory bank, source error, mandatory visibility, BM25, pgvector, meeting-instance UUID, "clear" versus "uncertain" assignment.
- Unexplained origin of the 50/25/25 targets; unclear who "agreed" the decisions; unstated primary user.
- Missing items: platform, privacy and consent for recording, language-model failure handling, how availability turns into a scheduled meeting, how and whom the agent asks for clarification.

**Adjustment made.** A new Section 3 was added to E-C: provenance ("agreed" means the project team; untested with stakeholders), the origin of the 50/25/25 targets (course requirements), a glossary, the two release stages, a table mapping each E-C area to E-A and E-B (including "no interview support"), the functionality levels, and open questions for the team. Design decisions were not changed.

**Outcome.** The "explain E-C" test is now satisfiable for the what and, with the mapping, the why. The reviewer's gaps that needed team decisions (primary user, platform, consent) remain listed as open questions.

---

### Summary: Exhibit G-C: Critique of Exhibit E-C

Produced by Goldfish 3 (a fresh session acting as a senior product manager, given E-A, E-B and E-C). Goldfish 2, a staff engineer asked to explain E-C from the documents alone, found that it could say *what* E-C builds but not *why*, and listed 24 gaps.

**Goldfish 2 result.** E-C never cited E-A or E-B, used undefined terms (skeletal product, MVP, memory bank), and left the stages and the origin of the 50/25/25 targets unexplained. *Adjustment:* a new Section 3 in E-C supplies provenance, a glossary, a mapping to E-A and E-B, and the functionality levels.

**Goldfish 3 critique (15 problems; 11 Substantial).**

- Most design effort goes to access control and cross-organization sharing that no respondent asked for.
- The top-ranked pain points are barely addressed, and the one Direct feature (meeting notices with time and purpose, delivered in chat apps) is not met; in-app push only, GroupMe and Discord excluded.
- The design depends on Zoom transcripts although no respondent mentioned Zoom, and on clubs producing minutes that the evidence says they may not have.
- The main user (leaders or general members) is undecided; the only member reporting pain gets the least access.
- The scope is too large for a small team in one semester; a thin first slice is suggested. Search is over-engineered for a club's small data.
- Several access rules conflict or could leak restricted content; automatic reversal of a human's edit could hurt trust; the success criteria are not measurable.
- Minor: functionality levels unmapped (fixed), approval flow, reminder overload, leader turnover, data retention.

**What is solid.** Honest handling of failures and uncertainty, access filtering before search, the duplicate-transcript rule, rejecting "link equals permission", and the central AI idea (extract tasks and people, answer questions about them).

**Outcome.** Verdict Substantial. The critique was recorded and became the open questions in E-C Section 3.6; design decisions are the team's and were not changed. The scoping step (E-E to E-G) chooses a small slice, which responds to the scope and evidence concerns.

---

### Summary: Exhibit E-D: Unit-testable feature list

Produced by the Elephant from E-C. Not independently reviewed by a separate Goldfish; updated when E-C's rules changed.

**What it is.** E-C translated into **123 features and 19 exclusion checks**. Each row has an ID, a plain feature name, a pass condition that a unit test could check, and its prerequisite features. No code is included.

**The 13 groups.** Mobile interface and backend agent (6); accounts, organizations and roles (13); content grants, visibility and blocks (25); private groups (6); meeting calendar and Zoom operations (12); shared meetings and tasks (6); Zoom authorization, ingestion and duplicates (7); source errors and uploads (10); summaries, task extraction and revisions (16); reminders, notifications and the weekly digest (5); search, indexing and agent context (10); Google Calendar availability and heat map (7); and 19 negative checks, one per ruled-out option in E-C.

**How tests are meant to work.** Tests use isolated records, a controlled clock, and stand-ins for the language model, embeddings, Zoom, Google Calendar, notifications and streaming. They check processing of defined inputs and outputs, matching, prompt context and permissions. They do not prove that a live model is accurate or that stakeholders are better served; that needs separate validation.

**Coverage table.** A final table maps each MVP success criterion from E-C to the feature IDs that deliver it.

**Changes after E-C was refined.** Added: blocks scoped to the issuing organization and the effect on shared tasks, assignment-removal notices, who resolves unclear assignments, the rule for newer evidence reversing a manual edit, meeting-change and weekly-digest notifications, and four new exclusion checks.

**Limit.** The list follows E-C, so it inherits E-C's weaknesses (access control and Zoom dominate; little interview support). It is the source of the Rigorous Features used in the scoping step.

---

### Summary: Phase 2 extraction: Story Arcs, weights and Rigorous Features

Supplementary summary (the data-extraction step that feeds E-E). Produced by an Elephant-role "deterministic data parser" sub-agent given E-A to E-D and the assignment's definitions, then the scoping script.

**Method.** The parser grouped E-A's pain points and E-B's features into nine Story Arcs (start-to-finish user journeys), assigned each a weight from E-A's rank (tied pain points share a weight; arcs resting only on gaps are lower), and listed the smallest set of Rigorous Features each needs. It was told to output only a dictionary. The script (T = 4) scored the arcs.

| Arc | Weight | Features (final) |
|----|----|----|
| A: Meeting Notice Before It Starts | 100 | push, access filtering, scheduler |
| B: Cancelled Event Alert | 100 | Zoom OAuth, push, access filtering |
| C: Delegated Work Follow-Through | 70 | Zoom signal, Zoom OAuth, LLM extraction, access, push, scheduler |
| D: Meeting To Task List | 100 | Zoom signal, Zoom OAuth, LLM extraction, task versioning, access |
| E: Decision Detail Lookup | 50 | hybrid search, access, streaming agent |
| F: Meeting Summary For Any Member | 100 | Zoom signal, Zoom OAuth, LLM extraction, access |
| G: Shared Meeting Schedule | 100 | Zoom OAuth, access |
| H: Task Due-Date Reminders | 100 | scheduler, push |
| I: Availability Heat Map Scheduling | 75 | Google Calendar sync, scheduler, access |

**Three runs of the script.**

1.  *First run (parser's raw output):* Top 3 were D (100), B (50), F (50); Arc A, C and others had missing nodes.
2.  *After the first architect review:* added Zoom OAuth to D and F, a scheduler to A and C; Top 3 became F (100), C (70), A (50).
3.  *After the second review:* Arc C corrected (Zoom nodes and access filtering added, task history removed), which dropped it to 23.3; ties broken by a stated evidence order. Top 3: **F (100), A (50), D (50)**, with B the alternate.

**What this step shows.** The weights are flat (six of nine arcs are 100, because E-A ties the top two pain points and most E-B features link only to the missed meeting), so scores mostly measure how close an arc's feature count is to the target of 4. The selection changed twice under small corrections, so it is provisional.

**Process disclosures.** The parser's output was copied unchanged into the script for the first run, with a typo in the assignment's script fixed (a newline printed as the letter n). Later versions were edited by the coordinating session after reviewer findings; every version is kept in the project archive.

---

### Summary: Exhibit E-E: Top 3 Base Scopes

Produced by an Elephant-role extraction (Story Arcs and Rigorous Features from E-A to E-D), then the scoping script, then three versions after architect reviews (G-D). The full exhibit is in section 3 below.

**What it is.** Nine Story Arcs (start-to-finish user journeys), each weighted by the E-A pain point it serves and each listing the smallest set of Rigorous Features it needs (outside services, saved state, database joins; not screens or plain create/read/update/delete). The script scores each arc as weight ÷ (1 + \|features − T\|) with **T = 4**, because the stack combines a mobile client, a backend agent, a database, and several outside services.

**The Top 3 Base Scopes.**

1.  **Arc F: Meeting Summary For Any Member**, score 100.0 (4 nodes): Zoom connection, Zoom transcript signal, language-model extraction, access filtering. Pivotal node: the language-model step.
2.  **Arc A: Meeting Notice Before It Starts**, score 50.0 (3 nodes): push notifications, scheduled jobs, access filtering. Matches E-B's top feature, the only Direct link to the missed meeting. Pivotal node: the scheduled job.
3.  **Arc D: Meeting To Task List**, score 50.0 (5 nodes): F's nodes plus task history and undo. Pivotal node: the language-model step.

Arcs A, D and B tie at 50.0. A stated tie rule (arcs listed by strength of evidence) puts B as the **alternate**; E-B finds no feature that acts on B's pain point.

**How it changed.** The architect reviews (Goldfish 4, two rounds) found missing nodes: Zoom's permission to fetch transcripts (added to D and F), scheduled jobs (added to A and C), and Zoom plus access filtering for Arc C, which then fell out of the top three. The first tie-break was arbitrary input order; it is now a stated rule.

**Honest limits.** Six of nine weights are 100, so scores mostly measure closeness to T, not strength of evidence. Counts are minimums (reviewers estimated 1.5 to 2 times). The three bases are not independent: F sits inside D, and with A the union is 7 of the 10 nodes. The selection changed twice under small corrections, so it is provisional. Evidence is thin and Zoom was never mentioned by a respondent.

---

### Summary: Exhibit G-D: Critique of Exhibit E-E

Produced by Goldfish 4: two brand-new sessions acting as a senior systems architect, each given only E-E (an earlier and a later version).

**Round 1 (6 Substantial problems).** The nodes were mostly genuine, but several bundle more than one job (Zoom ingestion, extraction, access filtering, push). Missing: Zoom permission to fetch transcripts (Arcs D and F), scheduled jobs (Arcs A and C), change detection (B), attendance and a decision-summary step (F), background processing, human review of extracted tasks, consent. Realistic counts were roughly double the listed ones; the scoring rewards landing on exactly 4; the top three would change with small fixes; Arc F "adds nothing once Arc D is built" was not true; no pivotal node was named per arc.

*Adjustment:* added `zoom_oauth` to D and F and `scheduler_cron` to A and C, reworded F and B so they need no attendance or change-detection node, named supporting steps as limits instead of counting them, corrected the weight-100 count, re-ran the script.

**Round 2 (5 Substantial problems).** Pivotal nodes named: F and D, the language-model step; A, the scheduled job. Arc C was inconsistent with E-E's own note that it rests on Zoom transcripts and lacked access filtering; correcting it drops C below the 50.0 tie. T = 4 counts stack components, not rigorous features per journey. The three-way tie was resolved two inconsistent ways (input order, then prose). The Top 3 is not three independent scopes. Weights carry almost no information.

*Adjustment:* corrected Arc C (it fell to 23.3), replaced the arbitrary tie-break with a stated evidence-order rule, named pivotal nodes, stated that the bases overlap and the union is 7 nodes, renamed Arc F. Top 3 became F, A, D with B the alternate.

**Final outcome.** Still Substantial after two rounds. The corrected third version was **not reviewed again**; E-E states that its selection is provisional.

---

### Summary: Exhibit E-F: Stretch Goal 1 for each Base Scope

Produced by the scoping script (greedy expansion), reviewed in G-E. The full exhibit is in section 3 below.

**What it is.** For each base scope, the other arc with the best leverage, meaning its weight divided by the number of *new* rigorous features it would add. The other two bases are in the candidate pool.

| Base | Stretch Goal 1 | New features |
|----|----|----|
| Arc F: Meeting Summary For Any Member | Arc G: Shared Meeting Schedule | 0 |
| Arc A: Meeting Notice Before It Starts | Arc H: Task Due-Date Reminders | 0 |
| Arc D: Meeting To Task List | Arc F: Meeting Summary For Any Member | 0 |

**Cautions recorded in the exhibit.**

- "0 new features" is not "no new work." Arc G needs one stored meeting status and will not see changes made inside Zoom; it should cover only meetings created or registered in the app. Arc F on Arc D adds a second output per transcript and a new access question.
- **Arc H on Arc A is the weakest pairing.** Arc A has no task records or owners, so reminders need task entry screens built by hand. A safer first stretch goal for A is Arc G, or build H after Arc D.
- **Arc D then F is the cleanest path:** one source of meeting data, one extraction step, no notification traffic.
- Pick one base, not three; the bases overlap on access filtering, push, scheduled jobs and the Zoom connection.

**Status.** This is the third version, produced after two review rounds. It was not reviewed again.

---

### Summary: Exhibit E-G: Stretch Goal 2 for each Base Scope

Produced by the scoping script (second greedy step), reviewed in G-E. The full exhibit is in section 3 below.

**What it is.** After Stretch Goal 1 is added to the base, the best remaining arc by the same leverage measure, counting only features not already present.

| Base  | SG1   | Stretch Goal 2                 | New features        |
|-------|-------|--------------------------------|---------------------|
| Arc F | Arc G | Arc D: Meeting To Task List    | 1 (task history)    |
| Arc A | Arc H | Arc G: Shared Meeting Schedule | 1 (Zoom connection) |
| Arc D | Arc F | Arc G: Shared Meeting Schedule | 0                   |

**Combined builds.** Arc F + G + D: 5 rigorous features. Arc A + H + G: 4. Arc D + F + G: 5, the same five as Arc D alone. Arc F + G + D and Arc D + F + G are nearly the same build reached in a different order.

**Cautions recorded in the exhibit.**

- **Shared pieces need one owner:** one access check every feature calls; one notification step that decides who is told and re-checks access and meeting status at the moment of sending; one rule that ignores repeated Zoom signals so repeated transcripts never duplicate tasks or overwrite a person's edits.
- **One Zoom connection serves summaries, the schedule and any cancellation.** An expired login or an absent host stops all three; show a "connection broken" state. Cancelling needs broader Zoom permission than reading a transcript.
- Arc A + H + G is the only path with no language-model content, so it is the weakest on the course's novel-functionality requirement, though the smallest.
- Ranking is by cheapness, not user value. If only one path is built: Arc D, then F, then G.

**Status.** Third version after two review rounds; not reviewed again.

---

### Summary: Exhibit G-E: Critique of Exhibits E-F and E-G

Produced by Goldfish 5: two brand-new sessions acting as a lead engineering manager, given E-E, E-F and E-G (earlier and later versions).

**Round 1 (7 Substantial risks).** Treating "no new feature name" as "no new risk" is wrong: every arc shares access filtering, push, the Zoom connection and the transcript pipeline. Findings: duplicate handling must cover every Zoom signal; access filtering has several readers with different questions and must be re-checked at send time; notices can leak or go stale; "0 or 1 net-new feature" hides real parts (A's start-time source and timed job, B's change signal, G's stored status, F's attendance); meeting data has no single owner; task history and summaries can disagree; one Zoom login serves two jobs. The "lowest risk" label on the B-A-G path was unsupported. *Adjustment:* regenerated E-E, E-F and E-G after the architect review and added the cautions and a single recommended path.

**Round 2 (7 Substantial risks).** Three of six picks were unannounced ties; Arc C and Arc A lacked data sources. Per base: F then G Medium, then B High (first push sender, broader Zoom permission, status conflict with G); C then H Low, then A High (no access filtering in the base); A then H Medium (no task records), then B Medium. Risks: the access rule is not defined once; one Zoom connection serves three features; meeting status has two writers and a missing source; notices share one sender; re-reading a transcript can duplicate or overwrite tasks; greedy tie-breaking hides safer picks (D for F's second step, G for A's second step). Recommended: write the access rules and one check first, build one notification step with duplicate protection, request all Zoom permissions at once; safest single path F then D.

*Adjustment:* re-ran the script with corrected arcs and a stated tie rule, which changed the bases to F, A and D; wrote the shared-piece cautions into E-F and E-G; named H on A as the weakest pairing and D then F as the cleanest path.

**Final outcome.** Still Substantial after two rounds. The corrected third versions were **not reviewed again**; the exhibits mark their picks as provisional.

---

### Summary: Exhibit E-DA: UX interactions specification (iOS)

Produced by the Elephant (a new context), then revised through six Goldfish 1 rounds (G-DA), three Goldfish 2 rounds (G-DB) and the review of the mockups (G-DC); the current version is 9. Inputs: the StoryMap and its acceptance criteria, the Project Proposal, and the choices of iPhone, Apple Human Interface Guidelines and a neutral system look.

**What it is.** A plain-text description of what a person sees and does in the prototype of Ingenious Meetings: the purpose, the scope (which StoryMap cards are designed, what is left out, what is Stretch), 17 rules that apply to every screen, the roles, the prototype's demo users and scripted behavior, the app structure (four tabs: Meetings, Tasks, Ask, Organization), nine flows, 20 screens with goal, rationale, layout, actions, states and roles, a table from the 16 StoryMap cards to screens, and a short list of assumptions for the team to check.

**Rules that matter most.**
- The app never switches tabs by itself; Back retraces the stack of the tab the person is in.
- Hidden means absent: a member is never told that an executives-only meeting exists; the line "Update on Oct 14" is all a member learns about a hidden origin.
- One confirm-and-save pattern for every sheet; removing a person and handing over leadership use a single alert.
- Status is a word plus a symbol, never color alone; red marks only problems, overdue items and destructive actions; the tab badges are the only notifications.
- A recovery table says what each person may do when a meeting fails, by role and by who registered it.

**The prototype.** Demo users Alex Kim (executive and leader), Sam Rivera (executive), Jordan Lee (member) and Priya Nair (a person who has not signed in), a fixed "today" of Oct 16, seed meetings, tasks, overviews and passages, scripted timers and Ask answers, and a Demo only section (Switch user keeps the data; Next question fails; Next Process again fails; Reset demo data). The Zoom sign-in is a stand-in sheet.

**Scope and limits.** All 16 StoryMap cards map to screens. Creating and choosing organizations is not designed. Conversations, leaving, removing and transferring leadership are marked Stretch. One decision is left to the team: whether task text that came from an executives-only meeting may be shown to members.

**Use downstream.** E-DB is drawn from it screen by screen, and the usability test is written against it.

---

### Summary: Exhibit E-DB: Screen mockups for usability testing

Produced by the Elephant in a new context from E-DA (version 9) and reviewed by Goldfish 3 (G-DC). The full exhibit is in section 3 below, and the screens are in the repository under `docs/ux/screens/`.

**What it is.** 242 standalone, low-fidelity iPhone screens (390 by 844 points), one file per screen state, as SVG with a PNG preview of each, with no arrows or annotations, plus an index that says which E-DA section each file shows. A UI/UX flow map shows 20 of the screens as real screenshots joined by the taps between them.

**Conventions.**
- Neutral system look: blue only on tappable things, red only for problems, overdue and destructive actions, orange only for the banner fill and its warning symbol, gray otherwise.
- Rows at least 60 points tall, controls at least 44 points; text wraps instead of truncating; screens longer than the phone have a `-scrolled` companion; two screens also appear at an accessibility text size.
- Empty, error and Not found states share one pattern; rows that push show a right chevron and rows that expand show a down chevron.
- Stretch states are marked in the index.

**How it was reviewed.** Goldfish 3 saw each version as contact sheets with E-DA and nothing else. Round 1 (169 screens) was Substantial; the mockups were rebuilt to 213 screens. Round 2 was Minor; a last pass added E-DA clarifications and 29 screens (242 in total).

**Limits.** Two Stretch files (three "Right now" lines, a long passage with Show more) are illustrative because the scripted data cannot produce them. The last pass was not reviewed by a further Goldfish. The clickable prototype is not part of these files.

---

### Summary: Exhibits G-DA, G-DB and G-DC: the UI/UX reviews

These three exhibits are themselves one-page summaries of what the fresh reviewers returned, so they are given in full in section 3 rather than shortened again here.

| Exhibit | Reviewer | Looked at | Rounds | Last verdict |
| --- | --- | --- | --- | --- |
| G-DA | Goldfish 1, Principal Native Mobile UI/UX Developer | E-DA only: per screen, its purpose, the obvious tap and up to three confusions | 6 | Substantial (stopped for time) |
| G-DB | Goldfish 2, Product Quality Auditor | E-DA with the Proposal, the StoryMap and the look and feel: coverage, conflicts, extras | 3 | Substantial (stopped for time) |
| G-DC | Goldfish 3, Principal Native Mobile UI/UX Developer | E-DB screens with E-DA: contradictions, non-native patterns, small or low-contrast items, missing states | 2 | Minor |

## 3. Full exhibits (chronological)

The exhibits appear in the order they were produced. E-A and E-B are shown in their final (revised) form; each Goldfish critique that led to a revision follows them. The UI/UX exhibits (E-DA, G-DA, G-DB, E-DB, G-DC) come last, in the order they were produced.

| Exhibit | What it is |
| --- | --- |
| [Exhibit E-A](#exhibit-e-a-interview-pain-points-ranked-by-frequency-and-importance) | Interview pain points, ranked |
| [Exhibit E-B](#exhibit-e-b-value-proposition-features-prioritized-by-interview-pain-points) | Value-proposition features, prioritized |
| [Exhibit G-A](#exhibit-g-a-critique-of-exhibit-e-a-goldfish-1-round-1) | Goldfish 1 critique of E-A, round 1 |
| [Exhibit G-B](#exhibit-g-b-critique-of-exhibit-e-b-goldfish-1-round-1) | Goldfish 1 critique of E-B, round 1 |
| [Exhibit G-A (round 2)](#exhibit-g-a-round-2-critique-of-revised-exhibit-e-a-goldfish-1-fresh-session) | Goldfish 1 critique of E-A, round 2 |
| [Exhibit G-B (round 2)](#exhibit-g-b-round-2-critique-of-revised-exhibit-e-b-goldfish-1-fresh-session) | Goldfish 1 critique of E-B, round 2 |
| [Exhibit G-A (round 3)](#exhibit-g-a-round-3-critique-of-revised-exhibit-e-a-goldfish-1-fresh-session) | Goldfish 1 critique of E-A, round 3 |
| [Exhibit G-B (round 3)](#exhibit-g-b-round-3-critique-of-revised-exhibit-e-b-goldfish-1-fresh-session) | Goldfish 1 critique of E-B, round 3 |
| [Exhibit E-C](#exhibit-e-c-agreed-feature-designs-and-ruled-out-options) | Agreed feature designs and ruled-out options |
| [Exhibit G-C](#exhibit-g-c-critique-of-exhibit-e-c) | Critique of E-C (Goldfish 2 and 3) |
| [Exhibit E-D](#exhibit-e-d-unit-testable-feature-list) | Unit-testable feature list |
| [Exhibit E-E](#exhibit-e-e-top-3-base-scopes) | Top 3 Base Scopes |
| [Exhibit G-D](#exhibit-g-d-critique-of-exhibit-e-e) | Critique of E-E (Goldfish 4) |
| [Exhibit E-F](#exhibit-e-f-stretch-goal-1-for-each-base-scope) | Stretch Goal 1 for each Base Scope |
| [Exhibit E-G](#exhibit-e-g-stretch-goal-2-for-each-base-scope) | Stretch Goal 2 for each Base Scope |
| [Exhibit G-E](#exhibit-g-e-critique-of-exhibits-e-f-and-e-g) | Critique of E-F and E-G (Goldfish 5) |
| [Exhibit E-DA](#exhibit-e-da-ux-interactions-specification-ios) | UX interactions specification (version 9) |
| [Exhibit G-DA](#exhibit-g-da-summary-of-all-goldfish-1-output-usability-critique-of-e-da) | Goldfish 1 summary and round records |
| [Exhibit G-DB](#exhibit-g-db-summary-of-all-goldfish-2-output-product-quality-audit-of-e-da) | Goldfish 2 summary and round records |
| [Exhibit E-DB](#exhibit-e-db-screen-mockups-for-usability-testing-index) | Screen mockups: index of 242 screens |
| [Exhibit G-DC](#exhibit-g-dc-summary-of-all-goldfish-3-output-review-of-the-e-db-mockups-against-e-da) | Goldfish 3 summary and round records |

---

### Exhibit E-A: Interview pain points ranked by frequency and importance

#### How fragile this ranking is

This order rests on three short form responses, one of which (row 4) is partly a joke, and on readings of a few ambiguous cells (`V2`, `V3`). No pain point is reported by more than one respondent, so every rank below is separated only by the type of evidence and by whether row 4 is counted. A different reasonable reading changes the order: merging `V3` with `V4`, treating `V3` as out of scope, or counting `U2` as a difficulty each gives a different top or a different tie (see "Alternative counts"). Without row 4, one pain point disappears and the top two stay tied (see "Order without row 4"). Read the ranking as one possible order, not a settled one.

**Read this first: the evidence is thin.** This exhibit rests on three short written form responses in *Stakeholder Questionnaire (Responses).xlsx*. They were not spoken interviews. All three were submitted on the same afternoon, 6 minutes 4 seconds apart from first to last (`A2:A4`). All three respondents graduate in Winter 2027 (`D2:D4`), so they likely come from one circle of acquaintances, even though they belong to different clubs (`C2:C4`). Respondent 3 reports little relevant pain apart from one cancelled event (`V3`): their club already sends summaries to attendees and absentees (`L3`), they know every decision (`Q3`), and they already use a calendar tool (`X3`). Respondent 4's answers are partly joking (see the note on row 4 below).

**Further limits.**
- Only respondent 2 is solely a general member (`E2`). Respondent 3 is a committee chair (and also a general member, possibly of their second club, `C3`), and respondent 4 is on the executive board (`E3`, `E4`). So "I'm aware of every decision" (`Q3`, `Q4`) is a leader's view, and any pain about general members not knowing decisions can only come from respondent 2.
- Column `V` is the only question that asked for a specific incident. Every "specific incident" rating below comes from that column, so the ratings partly reflect how the form was designed.
- Column `V` asked about a time the respondent failed to follow a schedule or decision. Only `V2` describes the respondent's own failure; `V3` and `V4` describe someone else's.
- The form actually sent differs from the interview guide on slides 12–14. For example, the guide's question about who often does not show up, and why, was never asked.

**Method.** Only problems the respondents described as going wrong or as difficult are ranked as pain points. Situations described without any reported problem are listed separately under "Gaps with no reported harm". Pain points are ordered first by the **number of respondents who described them**, then by the **type of evidence**, then by the **count without row 4**. Two types of evidence are used:

- **Specific incident:** the response describes a specific incident in which something actually went wrong.
- **Ongoing difficulty:** the response describes an ongoing difficulty, by a preset answer or in free text, without a specific incident.

Earlier drafts called these "High" and "Moderate" importance, and used a third level, "Low", which is no longer used. **This scale measures the type of evidence, not how bad the consequence was.** Three form answers cannot support a judgment of how severe each consequence was. A one-time incident ranks above an ongoing difficulty only because it is more specific, so the ranks that depend on this scale are close to tied.

Each person counts at most once per pain point, and each incident supports only one pain point. This exhibit covers only pain points related to the value proposition (slides 6–8). Other themes are listed after the table and are not counted. Cell references are to the `Form Responses 1` sheet. The proposal's stakeholder slides (3–5) were not used as interview evidence, because several of their claims do not match the responses (listed at the end).

**Row 4 reliability.** Respondent 4 gave a joke name (`B4`), added "God Emperor and All Knowing Pharaoh" to their position (`E4`), described decisions as made "under omerta" (`W4`), and included profanity in their tools answer (`X4`). Their multiple-choice answers are consistent with each other (closed leader meetings in `P4`, summaries only on request in `L4`, decisions rarely tracked in `S4`), and their incident in `V4` is specific and written plainly. I treat row 4 as **usable but unverified**: it is included in the main counts, and every count is also shown without it. Row 4 contributes one incident (`V4`) and one clear statement of what a leader wants (`W4`: decisions kept need-to-know on purpose). If row 4 is trusted enough to count `V4`, `W4` deserves the same weight (see "Counter-signals").

**Ties.** All four pain points are 1 of 3. The two at the top (`V2`, `V3`) are both specific incidents and both 1 of 2 without row 4, so they stay tied. `V4` comes next because it disappears without row 4. Decision details come last because they are an ongoing difficulty rather than a specific incident.

| Rank | Pain point | Frequency | Type of evidence and interview evidence | Related value proposition |
| --- | --- | --- | --- | --- |
| 1 (tie) | **A member missed a meeting and the week's task overview.** | **1 of 3** respondents (`V2`). Without row 4: **1 of 2.** | **Specific incident.** The cell says: "I did not see what the meeting was at 5:30, so I did not show up. This meant that I missed the overview of what my weeks tasks were." Three readings: **(a)** the member never saw that a 5:30 meeting existed; **(b)** the member saw it but did not know what it was for, so skipped it; **(c)** the member knew meetings happened but did not see that this one was at 5:30, possibly because the time changed. Reading (b) is plausible because attendance is not required (`F2`). Readings (b) and (c) are both plausible because the club meets several times a week (`H2`, `U2`). `V2` does not say where the meeting was announced. The club lists only Slack for announcements (`O2`, `N2`) and left the tools question blank (`X2`), so the meeting was **probably, by inference,** announced on Slack. | Event scheduling and tracking (slide 6). Slide 6's tracker for delegated tasks (a to-do list) relates to the missed task overview. Meeting notices are an **inference**; slide 7's "app notification" is for delegated tasks, not meetings. |
| 1 (tie) | **A planned event was cancelled at the last minute.** | **1 of 3** respondents (`V3`). Without row 4: **1 of 2.** | **Specific incident.** The respondent was "supposed to have an event scheduled for February", "last year", but "the organization cancelled on me last minute" (`V3`). They moved the points members would have earned from that event to another event, because the cancellation "was not their fault". In the cell, "their" refers to the members who would have earned the points, not to the respondent. "The organization" is ambiguous. If it means an **outside partner**, the cancellation came from outside the club, and the app could at most spread news of the change. If it means the **respondent's own club** (AED), it was an internal decision; a recorded decision and notice might have reached the organizer sooner, but "last minute" suggests the decision itself was made late. Either way, the app could not have prevented it. | **No feature in Exhibit E-B is linked to `V3`.** Under the own-club reading only, it fits slide 7's "last-minute scrambling when decisions aren't communicated", but `V3` describes no delay in passing on the news. |
| 3 | **Delegated work was left undone.** | **1 of 3** respondents (`V4`). Without row 4: **0 of 2.** | **Specific incident.** "We intended to have a speaker come", but the person coordinating it did not do it ("shirked her responsibility"), which "left us high and dry" (`V4`). The cell does not say when the group found out, or whether anyone could have noticed earlier. The app could not have made the person do the work. This rests entirely on row 4. | Tracker showing tasks, the person in charge, and completion state (slide 6); slide 7 maps "last-minute scrambling" to tracking tasks and the person in charge. In Exhibit E-B, only the task list links to `V4`, and only weakly (Partial). |
| 4 | **A general member has difficulty learning the details of decisions.** | **1 of 3** respondents (`Q2`, `W2`). Without row 4: **1 of 2.** | **Ongoing difficulty.** The general member chose the preset answer "I only know the overall status, and it would be difficult to learn specifics" (`Q2`), and wrote in free text that this is common for general members (`W2`). Their club makes important decisions in closed meetings with leaders only (`P2`). The same respondent says other members are familiar with the club's status (`R2`, "Yes") and that people track decisions "Often" (`S2`), so the difficulty is about specifics, not about general awareness. The other two respondents are leaders (see "Further limits"); respondent 4 answered only "Maybe" about whether members know the club's status (`R4`). | Decision extraction and a queryable meeting memory bank, subject to club access rules (slides 6 and 8). See "Counter-signals" for why leaders may not want this. |

| Pain point | With row 4 (main) | Without row 4 |
| --- | --- | --- |
| Missed meeting and task overview (`V2`) | 1 of 3 | 1 of 2 |
| Planned event cancelled (`V3`) | 1 of 3 | 1 of 2 |
| Delegated work left undone (`V4`) | 1 of 3 | 0 of 2 |
| Difficulty learning decision details (`Q2`, `W2`) | 1 of 3 | 1 of 2 |

**Order without row 4.**

| Rank | Pain point | Count without row 4 | Type of evidence |
| --- | --- | --- | --- |
| 1 (tie) | Missed meeting and task overview (`V2`) | 1 of 2 | Specific incident |
| 1 (tie) | Planned event cancelled (`V3`) | 1 of 2 | Specific incident |
| 3 | Difficulty learning decision details (`Q2`, `W2`) | 1 of 2 | Ongoing difficulty |

Without row 4, `V4` disappears and nothing else moves. `V2` and `V3` remain tied. Row 4's `W4`, which argues against sharing decisions with members, also disappears; see "Counter-signals".

**Alternative counts.** Each of these is a reasonable reading that changes the order:
- **Merging `V3` and `V4`** (an earlier draft did this, because both are a planned event or commitment that fell through): the merged item is 2 of 3 (1 of 2 without row 4) and ranks first alone; `V2` second; decision details third; no ties. The merge was an option, not a finding: the two incidents have different causes, and no feature links to `V3`.
- **Treating `V3` as out of scope** (no feature acts on it): `V2` first, `V4` second, decision details third; without row 4, `V2` then decision details.
- **Counting `U2` as an ongoing difficulty** (see "Gaps with no reported harm"): `U2` ties with decision details at rank 4 (rank 3 without row 4), and the availability heat map would enter the ranked features in Exhibit E-B.
- **Counting `L4`:** "no meeting summaries" would be 2 of 3 (1 of 2 without row 4), but it would still not be ranked, because neither `L2` nor `L4` describes harm.

#### Counter-signals: who reports pain and who does not

- **The only general member reports pain; the two leaders report none.** Respondent 2, a general member (`E2`), reports both the missed meeting (`V2`) and the difficulty learning decisions (`Q2`, `W2`). Respondents 3 and 4, who hold leadership roles (`E3`, `E4`), say they know every decision (`Q3`, `Q4`).
- **One leader wants decisions kept need-to-know.** Respondent 4 says decisions are shared on a need-to-know basis on purpose, so that executive work goes smoothly "when nobody second guesses anything" (`W4`). This is the only stated preference about decisions in the data, and it runs against slide 7 ("transferring executive-level organization to members") and slide 6's decision search.
- **2 of 3 clubs decide in closed leader meetings** (`P2`, `P4`). The third decides in open meetings with all members (`P3`), which likely explains why respondent 3 knows every decision and says not knowing is "not common" (`W3`).
- **Respondent 4 is unsure whether members know the club's status** (`R4`, "Maybe").
- **The tension.** If leaders are the ones who would choose and set up the app, the people who reported pain are not the people who would choose it, and at least one leader prefers the opposite of what the decision features offer. The deck does not settle this: slide 1's elevator pitch is still a placeholder ("REPLACE ME WITH ELEVATOR PITCH"), and no slide says whether the main user is leaders or general members.

#### Gaps with no reported harm (not ranked)

These describe a situation related to the value proposition, but no respondent described it as causing a problem. They are not pain points.

- **No meeting summaries (`L2`).** One club has no summaries. The respondent did not call this a problem. Their missed task overview (`V2`) is the kind of loss a summary for absentees could soften, but they did not blame the lack of summaries, and `V2` is counted as a pain point. **`L4` is not counted:** respondent 4's club keeps summaries but gives them out only on request (`L4`), which is not the same as having none. The respondent is a leader who is "involved in every minute detail" (`E4`, `M4`) and did not call it a problem. Counting it would make this gap 2 of 3 (1 of 2 without row 4).
- **No respondent reads minutes often.** Respondents 2 and 3 read agendas or minutes "Sometimes" (`T2`, `T3`), and respondent 4 "Never" (`T4`). This holds even in respondent 3's club, which already sends summaries to everyone (`L3`). It is a 3-of-3 signal that bears on whether summaries would be read.
- **Extra meetings for different schedules (`U2`).** One club holds multiple meetings per week to accommodate different schedules (`U2`, `H2`). This stays here, not in the ranking, because it was given as an answer about improving engagement, and the respondent described what the club does, not a difficulty they face. The difficulty behind it (members' schedules differ) is implied, not stated. It may connect to `V2`, from the same club: with several meetings a week, it may be easier to miss which meeting is when (readings (b) and (c) of `V2`). That connection is an inference.
- **Decisions seldom revisited and minutes never read (`S4`, `T4`).** Respondent 4 says people rarely keep track of decisions and that they never read agendas or minutes. No harm is described, and the same respondent says they know every decision (`Q4`). This is a low-use signal that matters as a risk for the memory bank (see Exhibit E-B).

#### Keeping members engaged and attending (theme, not counted)

This theme is not counted in the ranking because the value proposition mostly does not address it. It is, however, the theme on which the most respondents describe putting in effort.

- **Engagement efforts:** all 3 respondents described one. Extra meetings for different schedules (`U2`); gift card raffles and free merchandise (`U3`); an attempt at a semester-long points system (`U4`). Respondent 3 says engagement is already high because membership depends on meeting criteria for events members must attend (`U3`). No respondent described low engagement as a harm.
- **Points:** 2 of 3 mention points (`U4`, `V3`). One (`U4`) says only that they tried to make a point system, which may mean it did not last. In `V3`, points are earned at events, and the organizer moved them by hand to another event after a cancellation.
- **Attendance tracking:** 2 of 3 clubs require attendance (`F3`, `F4`). One tracks it in a spreadsheet (`G3`), the other with QR codes (`G4`). The third club does not require attendance (`F2`).
- **Related incidents counted elsewhere:** the missed meeting in `V2` is an attendance failure, and the points handling in `V3` follows the cancelled event. Both are counted as pain points. This theme is not counted, so neither incident is used twice.
- **Without row 4:** engagement efforts 2 of 2; points 1 of 2; required attendance with tracking 1 of 2.
- **Value proposition fit:** the availability heat map (slide 7) touches `U2`. Nothing on slides 6–11 offers points, attendance tracking, or incentives. Slide 5 lists a points system as a "want", but it does not appear in the value proposition.

#### Mentioned, not counted

- **Meetings not organized and efficient (`J2`).** One respondent said their meetings are generally not organized and efficient. This would meet the "ongoing difficulty" definition, but the value proposition does not claim to change how meetings are run, so it is outside this exhibit's scope. The same respondent says the meetings share a structure (`I2`) but selected none of the listed structures (`K2`). Respondent 4 also selected none (`K4`) yet called their meetings organized (`J4`), even though they only sometimes follow a structure (`I4`).
- **Tools in use.** Respondents use Slack, GroupMe, email, text, Google Calendar, and GreekTrack (`N2:O4`, `X3`, `X4`). No one described using several tools as a problem. Slack is used for formal announcements by 2 of 3 (`O2`, `O4`), and GroupMe by 2 of 3 for both informal and formal messages (`N3`, `N4`, `O3`, `O4`). No one mentioned Discord or Zoom. Respondent 3's club already uses GreekTrack to post events early and keep track of them (`O3`, `X3`).

#### Slide claims checked against the responses

- **Fails.** Slide 3, "⅔ interviewees reported having none at all" (meeting summaries): only `L2` has none. `L4` has summaries on request, and `L3` sends them to everyone.
- **Fails.** Slide 3, "All interviewees reported a time where a task was not completed by the person responsible": only `V4` describes this. `V2` is the respondent missing a meeting, and `V3` is a cancellation.
- **Roughly fits.** Slide 3, "Up-to-date, accurate information on activities", illustrated with the `V2` quote: it fits readings (a) and (c) of `V2`. Under reading (b), what was missing was the meeting's purpose.
- **Fails.** Slide 4, "Every interviewee reported this concern" (accommodating different schedules): only `U2` mentions schedules.
- **Fails as an illustration.** Slide 4 attaches the `V4` quote to "last-minute scrambling when decisions aren't communicated". `V4` is about a person not doing assigned work, not about a decision that was not communicated. Slide 7's mapping of that pain point to task tracking leans on this quote.
- **Fails.** Slide 4, "nobody reported that members are consistently aware of decisions": respondent 3 says not knowing decisions "is not common" (`W3`) and that people track decisions "Very often" (`S3`). Respondent 2 says people track them "Often" (`S2`). Column `R` (`R2`, `R3` "Yes") asks about the club's overall status, not decisions, so it supports this only indirectly.
- **Holds in part.** Slide 4, "⅔ of interviewees reported their meetings to be structured and efficient": two say their meetings are efficient (`J3`, `J4`). Of those, only respondent 3 also says every meeting shares a structure (`I3`); respondent 4 says only "sometimes" (`I4`).
- **Holds roughly.** Slide 5, "A points system for engagement and attendance improvements (⅔ interviewees)": 2 of 3 mention points (`U4`, `V3`), but `U4` says only that they tried to make one. Neither respondent said they want one; both describe what their club does or tried.
- **Holds.** Slide 5, "GroupMe for internal communication (⅔ interviewees)": `N3`, `N4`.
- **Holds as a practice, not a want.** Slide 5 lists "third-party software for event tracking" as a want, with the `X3` quote. `X3` describes what respondent 3's club already does with GreekTrack; it is not a request.

---

---

### Exhibit E-B: Value-proposition features prioritized by interview pain points

#### How fragile this ranking is

This order follows the ranking in [Exhibit E-A](#exhibit-e-a-interview-pain-points-ranked-by-frequency-and-importance), which rests on three short form responses, one partly joking row (row 4), and readings of a few ambiguous cells (`V2`, `V3`). Every link from a feature to a pain point is a judgment, and all but one are Partial. Four features are tied below the top two, because they all rest on one respondent. Without row 4, the task list loses its only other link and falls into that tie (see "Order without row 4"). A different reasonable reading of E-A changes this order too: merging `V3` and `V4`, or counting `U2` as a difficulty, would move features up or down (see "Alternative counts" in E-A). Read this as one possible order, not a settled one.

**Ordering rule.**

1. **Position:** a feature's position follows the highest-ranked pain point in E-A that it directly addresses or partly mitigates.
2. **Labels:** every link is labeled **Direct** (the feature acts on what went wrong in the cited incident) or **Partial** (the feature would have softened the consequence, or helped only if people used it). A link is called Direct only where the cited cells support it.
3. **Ties:** a Direct link comes before a Partial link. If still tied, the feature linked to more **distinct respondents** comes first. Features backed only by one respondent tie on this measure, and are left tied.
4. **Unranked:** features linked to no ranked pain point are listed as unranked.

**What the rule finds.** E-A's top-ranked pain points are three incidents: a missed meeting (`V2`), a cancelled event (`V3`), and delegated work left undone (`V4`). **No feature acts on `V3`.** `V4` has only one weak, Partial link (the task list). `V2` has the only Direct link, and it comes from meeting notices, which are not in the value proposition. So **the features in the value proposition address the top-ranked incidents only weakly or not at all.** Most links in the table are Partial.

**One row is not in the value proposition.** Meeting notices are ranked in this table, labeled "Not in the value proposition", because they are the only feature with a Direct link. Slide 11's "(possibly) Feedback to chat for reminder" gives them a partial basis in the planned functionality.

This is an analytical product priority, **not** a preference order stated by the three interviewees. The questionnaire asked what people do today (for example, columns `U` and `X`), not what they want, so **no feature below was requested by an interviewee**, and no interviewee mentioned AI. Interview citations refer to `Form Responses 1` in *Stakeholder Questionnaire (Responses).xlsx*. The proposal references cover its value proposition (slides 6–8) and functionality (slides 9–11). Its stakeholder slides (3–5) were not used as interview evidence.

| Priority | User-facing feature | E-A pain-point link | Link label | Requested by an interviewee? | Interview evidence and proposal/functionality connection |
| --- | --- | --- | --- | --- | --- |
| 1 | **Meeting notices with time and purpose.** Notify the relevant members of an upcoming meeting, saying when it is and what it is for. **Delivery requirement:** reach members in the chat apps their club already uses, mainly Slack and GroupMe. **Not in the value proposition.** | **#1 (tie): missed meeting (`V2`).** **Why here:** linked to rank 1, and the only Direct link in the table. | Notice: **Direct.** Delivery in chat apps: **Partial.** | **No.** Rests on `V2` alone, plus slide 11's "(possibly) Feedback to chat for reminder". Including the purpose is an **inference from one ambiguous cell**, not a stakeholder request. | `V2` says: "I did not see what the meeting was at 5:30". **What it would have changed:** under reading (a), the member never saw that the meeting existed, and a notice could have told them. Under reading (b), the member saw it but did not know what it was for, and a notice that states the purpose could have told them. Under reading (c), the member missed the time, possibly because it changed, and a notice with the time could have told them. **Whether changes to a meeting matter is unknown:** reading (c) allows it, but no cell confirms a change. Attendance is not required (`F2`) and meetings are frequent (`H2`), so a notice may still be ignored. The deck's notifications are for delegated tasks (slide 7). **On delivery:** the club with the missed meeting lists only Slack (`O2`, `N2`), so the meeting was probably announced there (an inference; `V2` does not say), and the member still missed it. A timely reminder in Slack might work where the original post did not, but nothing in the cells shows it; this is why the delivery link is Partial. Slack is used for announcements by 2 of 3 clubs (`O2`, `O4`), and GroupMe by 2 of 3 (`N3`, `N4`, `O3`, `O4`), which supports the deck's GroupMe integration (slides 8 and 10). **Gap in the value proposition:** the deck integrates GroupMe and Discord (slide 8), but no respondent uses Discord and the deck has no Slack integration. |
| 2 | **Delegated-task list with an owner and completion status.** Show each task, who is responsible, and whether it is done. | **#1 (tie): missed meeting (`V2`)**; also **#3: delegated work left undone (`V4`)**. **Why here:** linked to rank 1 by a Partial link; linked to two distinct respondents (2 and 4), more than any other Partial feature. | `V2`: **Partial.** `V4`: **Partial.** | **No.** Rests on `V2` and `V4` (row 4), and slides 6–7. Without row 4 it rests on `V2` alone. | **What it would have changed:** in `V2`, the member could have seen that week's tasks without attending, if the tasks had been entered. In `V4`, leaders could have seen that the speaker was not confirmed, but only if someone checked the list, or the task had a due date and was updated. `V4` mentions neither. A tracker shows that a task is undone; it does not make it done. Nothing in `V4` shows the group lacked visibility, as opposed to one person not acting. Capturing assignments automatically from meetings or chat comes from slide 11, not from any interview. |
| 3 (tie) | **Accessible, structured meeting summaries.** Make topics, decisions, and people involved available to the appropriate attendees and absentees; allow summaries to be viewed and corrected. | **#1 (tie): missed meeting (`V2`)**; also **#4: decision details (`Q2`, `W2`)**. **Why here:** linked to rank 1 by a Partial link; both links come from respondent 2 only, so it ties with the other one-respondent features. | `V2`: **Partial.** `Q2`/`W2`: **Partial.** | **No.** The need is **inferred**. Rests on `V2`, `Q2`, `W2` (all respondent 2), and slides 6 and 8–10. | **What it would have changed:** in `V2`, an absentee summary could have given the member the missed task overview, if they read it. Respondent 2's club has no summaries (`L2`); respondent 3's club already sends them to absentees (`L3`). For decision details, a summary that includes decisions could help a general member learn the specifics (`Q2`, `W2`), but only if leaders share it, and that club decides in closed leader meetings (`P2`). **This feature rests on thin interview evidence.** No one reported harm from missing summaries; the lack of them is only a gap (see E-A). No respondent reads minutes often (`T2`, `T3` "Sometimes"; `T4` "Never"), even in respondent 3's club, which sends summaries to everyone. The memory bank is the third of three offerings on slide 6. About 4 of the 7 items on slides 9–11 concern summaries or meeting records: slide 9's two items (access and editing of summaries, retrieval of saved files), slide 10's conversion of minutes, and slide 11's reading of decisions from meetings. Summaries improve the record, not how the meeting is run. |
| 3 (tie) | **Searchable decision and task history.** Let authorized members retrieve decision details and the current state of a task or event. | **#1 (tie): missed meeting (`V2`)**; also **#4: decision details (`Q2`, `W2`)**. **Why here:** same as summaries; tied with it. | `V2`: **Partial.** `Q2`/`W2`: **Partial.** | **No.** Rests on `V2`, `Q2`, `W2` (all respondent 2), and slides 6, 9 and 11. | **What it would have changed:** in `V2`, the member could have looked up that week's tasks, but only if the tasks were recorded and the member thought to ask. For decision details, a general member said learning specifics would be difficult and that this is common (`Q2`, `W2`); search helps only if decisions are recorded and shared. **The evidence shows low use of records, not a demand for search:** respondent 4 says decisions are rarely tracked and minutes never read (`S4`, `T4`), and respondents 2 and 3 read minutes only sometimes (`T2`, `T3`). **Risk:** two of three clubs decide in closed leader meetings (`P2`, `P4`), and one leader keeps decisions need-to-know on purpose (`W4`; see "Counter-signals" in E-A). Leaders may not record decisions where the app can find them, and may not want general members to search them. The proposal offers a queryable meeting memory bank (slide 6), retrieval of saved files (slide 9), and semantic search for task and event state (slide 11). |
| 3 (tie) | **Shared schedule and event tracking.** One place where meetings and events are posted, with their current status. | **#1 (tie): missed meeting (`V2`).** **Why here:** linked to rank 1 by a Partial link, from respondent 2 only; tied with the other one-respondent features. | **Partial.** | **No.** Rests on `V2`, `X2`, `O2`, and slide 6. | **What it would have changed:** the club with the missed meeting left the tools question blank (`X2`) and lists only Slack (`O2`, `N2`). A schedule is a new place to look, so it helps only if the member checks it. It is also the record that meeting notices are sent from. It is not linked to `V3`: the cancelled event could be marked cancelled, but `V3` describes no problem that this would have softened. **Existing alternatives:** respondent 3's club already posts events early and tracks them on GreekTrack (`O3`, `X3`), and respondent 4's club announces through Google Calendar (`O4`). Showing extracted decisions on the calendar (slide 11) has no interview basis. |
| 3 (tie) | **Task reminders.** Remind the person responsible for a delegated task before it is due. | **#1 (tie): missed meeting (`V2`).** **Not linked to `V4`.** **Why here:** linked to rank 1 by a Partial link, from respondent 2 only; tied with the other one-respondent features. | `V2`: **Partial.** | **No.** Rests on `V2` alone, plus slide 7 (app notification for delegated tasks) and slide 11 ("possibly" reminders sent back to chat). | **What it would have changed:** in `V2`, a reminder could have told the member about their tasks for the week, if those tasks had been entered with the member as the person responsible. This is the same kind of link as the task list's link to `V2`. **No link to `V4`:** the cell says the coordinator "shirked" the work, which suggests avoidance rather than forgetting, and a reminder does not prompt someone who chose not to act; `V4` also mentions no due date or status update. Reminders depend on the task list existing. |

**Order without row 4.** Without row 4, `V4` disappears from E-A, so the task list keeps only its Partial link to `V2` (respondent 2).

| Priority | Feature | Link | Label |
| --- | --- | --- | --- |
| 1 | Meeting notices with time and purpose (not in the value proposition) | `V2` | Direct (delivery in chat apps: Partial) |
| 2 (tie) | Delegated-task list | `V2` | Partial |
| 2 (tie) | Meeting summaries | `V2`; `Q2`/`W2` | Partial |
| 2 (tie) | Searchable decision and task history | `V2`; `Q2`/`W2` | Partial |
| 2 (tie) | Shared schedule | `V2` | Partial |
| 2 (tie) | Task reminders | `V2` | Partial |

Without row 4, the task list drops from second into a five-way tie, because every remaining Partial feature rests on respondent 2 alone. The deck's task tracker (slide 6) and task notifications (slide 7) are then supported only by Partial links to one respondent's missed meeting.

#### Practices described in interviews, not in the value proposition

These are things clubs already do, not requests. They are the clearest pattern of effort in the responses, but nothing on slides 6–11 offers them. Slide 5 lists a points system as a "want".

- **Attendance tracking.** 2 of 3 clubs require attendance (`F3`, `F4`). One tracks it in a spreadsheet (`G3`), the other with QR codes (`G4`).
- **Points for engagement and attendance.** 2 of 3 mention points (`U4`, `V3`). One (`U4`) says only that they tried to make a point system. In `V3`, points are earned at events, and the organizer moved them by hand to another event after a cancellation.
- **Engagement incentives.** One club uses gift card raffles and free merchandise (`U3`).

#### Unranked capabilities

- **Availability-based meeting scheduling** (heat map with Google Calendar, slides 7 and 10). Its only support, extra meetings for different schedules (`U2`), is a gap with no reported harm in E-A, not a pain point. If `U2` were counted as an ongoing difficulty (an alternative in E-A), this feature would enter the table. Only one club uses Google Calendar (`O4`). Slide 4's claim that every interviewee raised schedules is not supported; only `U2` does.
- **No pain-point support:** organizing files by organizational structure (slide 8), Discord integration (slide 8; no respondent uses Discord), Zoom API integration (slide 10; no respondent mentioned Zoom), and file upload (slide 9; it appears above only as a way to supply summary content).
- **Implementation methods, not features:** combining APIs, AI embeddings, and retrieval-augmented search (slide 11) are ways to build the ranked features, not stakeholder needs.

---

---

### Exhibit G-A: Critique of Exhibit E-A (Goldfish 1, round 1)

*Source note from the Goldfish: it used the CSV in place of the `.xlsx` and the PDF in place of the `.pptx`. It treated row 1 of the CSV as the header and lettered the columns A to X. Every cell cited in E-A and E-B exists in that grid and says what the exhibits claim. It could not confirm the sheet name `Form Responses 1`.*

**What it does well:** the cell citations are accurate. It doesn't repeat the slide deck's inflated claims; for example, it counts the scheduling problem as 1 of 3, where slide 4 says every interviewee raised it. It also explains why W4 is left out. The problems below are about how the evidence is counted and interpreted, not about made-up evidence.

1. **Rank 1 merges two different problems and counts V2 twice.** (Substantial)
   - Where: Rank 1 (`V2`, `V4`) and Rank 3 (`V2`).
   - Why it matters: V2 is a member who didn't see a meeting notice. V4 is a coordinator who didn't do her job. The causes and fixes differ: one is about a notice reaching people, the other is about someone being held to a task. Rank 1 only reaches "2 of 3" because of the merge. The same V2 incident then shows up again as Rank 3. The rule "each person counts once per pain point" is technically kept, but one incident ends up supporting two pain points.
   - Fix: Split them. "Delegated work left undone" becomes 1 of 3 (V4). "Missed a meeting because the notice wasn't seen" becomes 1 of 3 (V2). Use V2 once. After the split, nothing in E-A clearly reaches 2 of 3.
2. **Rank 2 describes a situation, not a complaint.** (Substantial)
   - Where: Rank 2 (`L2`, `L4`). See also `T2`, `T4` and `W4`.
   - Why it matters: Neither person said that missing summaries caused a problem, and the exhibit admits this. Respondent 4 says they never read minutes (T4), and respondent 2 reads them only sometimes (T2). L4 ("summaries by request only") is probably deliberate, given the same person's need-to-know policy in W4. The exhibit leaves out W4 because it's a policy, yet counts L4 as a pain point. That's inconsistent. Because the ranking puts frequency first, a condition with no reported harm ranks above Ranks 3 and 4, which are rated "High".
   - Fix: Call it "an observed gap with no reported harm". Either count it as 1 of 3 (leaving out L4), or rank it below the pain points with real consequences.
3. **Rank 4 is outside the value proposition.** (Substantial)
   - Where: Rank 4 (`V3`).
   - Why it matters: An outside organization cancelled the event. The respondent handled it by moving the points and reported no communication failure. The exhibit admits the app couldn't have prevented it, but still rates it "High" and counts it.
   - Fix: Move it to the closing note as "mentioned, not counted", the same way W4 is handled.
4. **Respondent 4's answers aren't checked for reliability.** (Substantial)
   - Where: Row 4 (`B4`, `E4`, `W4`, `X4`).
   - Why it matters: The name, the position ("God Emperor…"), the "omerta" answer and the tools answer are clearly jokes or include profanity. Row 4 supplies the evidence for Rank 1 (V4), Rank 2 (L4) and Rank 8 (S4, T4). If row 4 is given less weight, Ranks 1 and 2 both drop to 1 of 3.
   - Fix: Say whether row 4 was judged serious and why. Show the counts with and without it.
5. **Engagement and attendance are missing.** (Substantial)
   - Where: `U2`, `U3`, `U4`, `V3`, `G3`, `G4`.
   - Why it matters: Each interviewee described an effort to raise engagement: extra meetings (U2), raffles and free merchandise (U3), and a points system (U4). V3 also involves points. Attendance is tracked by hand, with a spreadsheet (G3) or QR codes (G4). This is the one theme where most respondents are putting in effort, and it relates to meetings and events. E-A keeps only U2, and recasts it as a scheduling issue.
   - Fix: Add "keeping members engaged and attending" at 2 of 3 (U2, U4). Say that U3 reports engagement is already high, and say that the value proposition mostly doesn't address it.
6. **Ranks 7 and 8 aren't real pain points for this product.** (Minor)
   - Where: Ranks 7 and 8 (`J2`, `K2`, `I2`, `K4`, `S4`, `T4`, `Q4`).
   - Why it matters: Rank 7: the exhibit itself says summaries won't improve how meetings are run. Rank 7 also uses K2 ("none of the above") as evidence but ignores K4, which gives the same answer. It doesn't mention I2, where the same person says the meetings share a structure. Rank 8: importance is "Unclear" and no harm is reported. The same respondent says they know every decision (Q4).
   - Fix: Move both to the closing note.
7. **The ranking method is partly circular, and "importance" isn't defined.** (Minor)
   - Where: The intro paragraph, and Rank 5 (`P2`, `P4`).
   - Why it matters: Ties are broken by "how directly the value proposition addresses them". That favors whatever the product already does. "High" and "Moderate" are never defined. Rank 5 leaves out the likely cause: decisions are made in closed meetings of leaders only (P2), so the general member's difficulty may be by design, just as in W4.
   - Fix: Define the importance levels. Break ties by severity only. Cite P2.
8. **The small sample and one satisfied respondent go unstated.** (Minor)
   - Where: Row 3 (`L3`, `Q3`, `S3`, `J3`, `X3`), and `A2:A4`, `D2:D4`.
   - Why it matters: Respondent 3 reports almost no relevant pain. They already send summaries, know the decisions and use a calendar tool. All three forms were submitted within 6 minutes on the same day, and all three people graduate in Winter 2027. These were short form answers, not interviews.
   - Fix: Say this plainly at the top, so readers don't over-trust "2 of 3".

**Verdict: Substantial.** Once the merge, the double count, the out-of-scope rows and the non-complaints are fixed, E-A shrinks to roughly four pain points, almost all at 1 of 3. None stands out as the leader.

---

---

### Exhibit G-B: Critique of Exhibit E-B (Goldfish 1, round 1)

**What it does well:** it states that its order is the author's analysis, not the interviewees' preference. It admits that the heat map wasn't requested and that cancellations can't be prevented. It also lists the capabilities that have no support.

1. **Priority 1 rests on the inflated count.** (Substantial)
   - Where: Priority 1 (`V2`, `V4`).
   - Why it matters: Only V4 supports a task tracker (see G-A #1). In V4, a person didn't do her job. A tracker shows that the task is undone, but it doesn't make it done. Nothing shows the group lacked visibility, as opposed to having a person problem.
   - Fix: Restate the support as 1 of 3, and say what the tracker would actually have changed in the V4 story.
2. **The deck's headline AI feature has the weakest evidence, and the row doesn't say so.** (Substantial)
   - Where: Priority 2 (`L2`, `L4`, `T2`, `T4`; slides 6 and 8–11).
   - Why it matters: No one asked for summaries, and no one reported harm from not having them. The people who would gain read minutes only "sometimes" (T2) or "never" (T4). The secondary link to Rank 7 is contradicted by the row's own last sentence. The meeting memory bank is the largest thing to build, and it rests on the thinnest evidence.
   - Fix: Drop the link to Rank 7. Label the need as inferred. Consider ranking it below the schedule and notification features.
3. **The order breaks the exhibit's own rule.** (Substantial)
   - Where: Priority 4 (notices and reminders).
   - Why it matters: The rule says a feature rises when it addresses a higher-ranked pain point. Notifications support E-A Rank 1, yet they sit below features tied only to 1-of-3 items. V2's actual failure ("did not see") is fixed most directly by a notice, not a calendar. Slide 7 also names notifications as the fix.
   - Fix: Move notifications up, or rewrite the rule and justify the exception.
4. **Asked-for needs and the author's inferences aren't separated row by row.** (Substantial)
   - Where: Rows 1 to 5.
   - Why it matters: The questionnaire never asked what features people want. Columns U and X ask what people already do. So every feature is an inference, but only rows 6 and 7 say so. "Capture assignments from meetings or chat" (row 1) and "extracted decisions on a calendar" (row 3) come from slide 11, with no interview basis. No interviewee mentioned AI.
   - Fix: Add a column, "Requested by an interviewee?". It would say "No" for every row, plus what each inference rests on.
5. **Priority 3 uses evidence that cuts the other way.** (Minor)
   - Where: Priority 3 (`X3`, `V3`, `U2`).
   - Why it matters: X3 describes GreekTrack, a tool that respondent already uses to post events early. That shows the need is already met for that club, which makes GreekTrack competition, not demand. V3 is out of scope (G-A #3). U2 is also used for Priority 6.
   - Fix: Drop X3 as support and note GreekTrack as an existing alternative.
6. **Priority 7 has no pain point but is still ranked.** (Minor)
   - Where: Priority 7 (`O2`, `O4`).
   - Why it matters: This contradicts the exhibit's own rule. Also, Slack is used for formal announcements by 2 of 3 respondents, and no one uses Discord. Yet the deck integrates Discord and not Slack. The row mentions this only softly.
   - Fix: Move it to "Unranked", and state the Slack and Discord mismatch as a gap in the value proposition.
7. **Priority 5 treats low use as unmet demand.** (Minor)
   - Where: Priority 5 (`S4`, `T4`, `P2`, `P4`, `W4`).
   - Why it matters: The person who never reads minutes is weak evidence for a search tool. If leaders decide in closed meetings and keep things secret on purpose, the decisions may never be recorded for the app to find.
   - Fix: Say that the evidence shows low use, and name the risk that leaders won't record decisions.
8. **Points and attendance appear only in a footnote.** (Minor)
   - Where: The "Unranked capabilities" paragraph (`U3`, `U4`, `V3`, `G3`, `G4`).
   - Why it matters: This is the clearest need the interviews support that the value proposition doesn't cover. Attendance is currently tracked with spreadsheets and QR codes.
   - Fix: List it as "supported by interviews but not in the value proposition".

**Verdict: Substantial.** Most of the problems are inherited from E-A. On top of those, E-B's order breaks its own rule, and the table never says that none of these features was actually requested.

---

---

### Exhibit G-A (round 2): Critique of revised Exhibit E-A (Goldfish 1, fresh session)

*Source note from the Goldfish: the spreadsheet was read as a zipped CSV and the deck as a PDF. There was no final proposal summary. It could not confirm the sheet name `Form Responses 1`. Before comparing, it formed its own view: only row 2 (a general member) describes a real problem with not knowing things (`V2`, `Q2`/`W2`); rows 3 and 4 are leaders who say they know everything; `V3` and `V4` are both planned events that fell through; nobody asked for any feature; only column V asked for an incident.*

1. **`V2` is misread.** (Substantial) The cell says "I did not see what the meeting was at 5:30", not "did not see what time the meeting was". The member names the time. Two readings: (a) they never saw that a 5:30 meeting existed; (b) they saw it but did not know what it was for and skipped it. Reading (b) is plausible because attendance is not required (`F2`) and the club meets several times a week (`H2`). E-A's added claim that the notice "was posted in a channel the member did not catch" is an inference from `O2`; `V2` never mentions Slack. Under (b) the cause is an unclear meeting purpose, so E-B's claim that notifications "act on the cause" depends on reading (a). Fix: quote the cell exactly, give both readings, cite `F2` and `H2`.
2. **`V3` is excluded on an assumed reading, by a test `V4` would also fail.** (Substantial) E-A says "the organization" that cancelled is "most likely the outside partner", but in a survey about your own organization it could be the respondent's own club, which would match the deck's "last-minute scrambling when decisions aren't communicated" (slides 4 and 7). `V3` is dropped because "the app could not have prevented it", yet `V4` is counted as High although E-A admits the response does not say anyone could have noticed earlier, and E-B admits nothing in `V4` shows a visibility problem. Read together, `V3` and `V4` are "a planned event fell through at the last minute": 2 of 3, the only pain point above 1 of 3. Fix: apply one test to both. Count `V3` (alone or merged with `V4`), or move `V4` out by the same rule.
3. **"No harm described" is applied unevenly.** (Substantial) `U2` and `L2` are counted as Low although no harm is described (E-A's own Low definition: "does not describe it as causing a problem"). `S4`/`T4` are dropped because "no harm is described", yet they sit squarely within the memory-bank part of the value proposition. Fix: move all four to a "gaps, no reported harm" list (recommended, which leaves three real pain points), or count all four as Low.
4. **Leaving out `L4` decides the top of the ranking, and the reason is weak.** (Substantial) Counting `L4` makes summaries 2 of 3, the most frequent item. E-A justifies the exclusion with `W4`, which is about decisions being need-to-know, not summaries, and admits the response does not say the on-request rule is deliberate. A better reason: the respondent is a leader (`E4`, `M4`) and did not call it a problem. Fix: give that reason and state plainly that the top rank flips if `L4` is counted.
5. **The rank-1 tie ignores E-A's own row-4 test.** (Substantial) `V2` survives without row 4 and `V4` does not, yet they are tied. Fix: use the count without row 4 as the tie-breaker. `V2` becomes rank 1 alone and `V4` rank 2. This changes E-B's order.
6. **The stated limits miss two weaknesses.** (Minor) Only row 2 is purely a general member (rows 3 and 4 are leaders, `E3`, `E4`), so "I know every decision" (`Q3`, `Q4`) is a leader's view and decision-awareness pain can only come from one respondent. Column V is the only question that asks for an incident, so every High rating comes from column V and partly reflects the form's design. "Within six minutes" is really 6 minutes 4 seconds (trivial). Fix: add both limits.
7. **Rank 3 ignores column R and borrows another club's policy.** (Minor) Row 2 says other members are familiar with the club's status (`R2` "Yes") and that people track decisions "Often" (`S2`); row 4 answers "Maybe" (`R4`). E-A explains row 2's club with row 4's secrecy policy (`W4`), but these are different clubs. `Q2` is a preset choice, not "the respondent's own words"; only `W2` is free text. Fix: cite `R2`, `S2`, `R4`, drop the borrowed explanation, correct the "own words" claim.
8. **The rank-1 `V4` headline adds a claim the cell does not make.** (Minor) "The group finds out too late" is not in `V4`, and E-A's own evidence column says so. Fix: retitle it "Delegated work was left undone."
9. **Two value-proposition links are overstated.** (Minor) Slide 7's "App notification for delegated tasks" is about tasks, not meetings. Fix: state that meeting notices are an inference.
10. **Small slips in the engagement theme.** (Minor) QR codes (`G4`) are not tracking attendance "by hand". `U4` mentions a semester points system but does not say points are tied to events (`U3` implies it more clearly).
11. **The "earlier draft" rows confuse a new reader.** (Minor) Replace the last two rows of the counts table with a single "alternative counts" note.
12. **The failing slide claims are not listed.** (Minor) E-A says slides 3 to 5 "do not match" but names no claims. Failing: slide 3 "⅔ have none at all" (only `L2`); slide 3 "All interviewees reported a task not completed" (only `V4`); slide 4 "Every interviewee reported" schedule concerns (only `U2`); slide 4 "nobody reported that members are consistently aware" (`R2` and `R3` say "Yes"). Holding: slide 4's "⅔ structured and efficient" (`J3`, `J4`).

**Right in E-A, needs no change:** row 4 handling is fair and the with/without counts are arithmetically correct; citations spot-checked as accurate (`A`, `D`, `L3`, `Q3`, `X3`, `B4`, `E4`, `P4`, `S4`, `W4`, `X4`, `O2`, `O4`, `U2`, `H2`, `T2`, `I2`, `K2`, `I4`, `J4`, `K4`, `F2:F4`, `G3`, `G4`, `N2:O4`); the ranking follows the stated method; not using slides 3 to 5 as evidence is correct; the "evidence is thin" warning is honest.

**Verdict: Substantial.** The exhibit is careful and honest in tone, but the top of its ranking rests on three choices made unevenly (`V3`, `L4`, the "no harm" rule) and one misread cell (`V2`).

---

---

### Exhibit G-B (round 2): Critique of revised Exhibit E-B (Goldfish 1, fresh session)

1. **The ordering rule is misapplied at priorities 2 and 3.** (Substantial) The rule ranks features that act on a cause before those that only soften a consequence. E-B says of the task list that nothing in `V4` shows the group lacked visibility, so it does not act on `V4`'s cause; "shirked" means avoidance, so reminders do not either. For `V2` the task list only softens the consequence, while the shared schedule at least partly acts on its cause. Fix: by its own rule the shared schedule ranks above the task list, which drops further combined with G-A #5.
2. **The rule lets a weak link to a top pain point beat a direct link to a lower one.** (Substantial) Summaries (priority 4) rank above search (priority 5), although E-B calls summaries the thinnest evidence and their only link to rank 1 "softens the consequence", while search addresses rank 3 directly (`Q2`/`W2`). Fix: position features by the pain points whose cause they act on; use "softens" links only to break ties. Summaries fall to the bottom with `L2`.
3. **Delivery through existing chat apps is left unranked though E-B's own reasoning puts it near the top.** (Substantial) Priority 1's risk note says app notices fail unless they reach people where they already look, and the one missed meeting happened in a Slack-only club (`O2`, `N2`). So "no counted pain point supports this" is wrong; `V2` supports it. E-B also does not credit that GroupMe is used by 2 of 3 clubs (`N3`, `N4`, `O3`, `O4`), support for the deck's GroupMe integration (slides 8 and 10). Fix: rank it alongside priority 1, and keep the point that the deck has no Slack integration.
4. **Priority 1 bundles a promised feature with an inferred one, and its rank comes from the inferred half.** (Substantial) Task reminders are in the deck (slide 7; slide 11 "possibly"); meeting notices are not. The "acts on the cause" claim comes from the meeting-notice half, which depends on the disputed reading of `V2`. "When a meeting is set or changed" has no support, since `V2` involved no change. Fix: split the row; mark the meeting-notice row as not in the value proposition or move it to "suggested additions".
5. **The "what it would have changed" note for `V4` is generous.** (Minor) A reminder does not prompt someone who chose to avoid a task, and "warned leaders while there was still time" needs a due date and status updates that `V4` does not mention. Priority 2's note ("does not make it done") is fair. Fix: match priority 1's note to it.
6. **Priority 3 misses its strongest supporting cell.** (Minor) Row 2 left the tools question blank (`X2`) and lists only Slack; the club with the missed meeting is the one with no calendar. Fix: add `X2`.
7. **Priority 4 makes one unsupported claim and misses the best risk evidence.** (Minor) "Largest to build" has no basis in the sources; "headline offering" overstates slide 6, where the memory bank is the third of three items (better: most of slides 9 to 11 serve summaries). `T3` ("Sometimes") shows even the club that sends summaries to everyone has a member who reads them only sometimes. Fix: drop "largest to build", soften "headline", add `T3`.
8. **Priority 2 contradicts itself.** (Minor) The "Requested" column says it rests "on `V4` alone" while the link column also claims `V2`. Fix: make the columns agree.
9. **The "Supported by interviews but not in the value proposition" heading overstates.** (Minor) These are practices, not needs, and the same slips as G-A #10 appear. Fix: rename it "Practices described in interviews, not in the value proposition."

**Right in E-B, needs no change:** the "Requested by an interviewee?" column is accurate (No for every row); slide claims are accurate (slides 6 to 11, including "(possibly)" on slide 11); the refutation of slide 4's "every interviewee" claim; the Slack and Discord gap; file organizing, Zoom and file upload correctly marked as unsupported; separating implementation methods from features; priority 5's access risk and priority 6's note.

**Verdict: Substantial.** The notes are mostly honest and the slide checks accurate, but the order is not consistent with E-B's own rule, the rule rewards weak links, and the capability most tied to the only clean incident is left unranked.

#### Coverage of the sources (from the Goldfish)
Response cells never used: `R2:R4` (matters: weaken E-A rank 3, disprove slide 4's "nobody reported members consistently aware"); `E2:E4` (only one respondent is a general member); `X2` (blank, matters for the shared schedule); `T3` (matters for summaries); `S2` ("Often", cuts against rank 3); `C3` (minor, row 3 may mix two organizations); `M2:M4`, `G2`, `H3:H4` (background only). Slides never used: 12 to 14, the interview guide (the form actually sent differs from the guide; the guide's question about who often does not show up, and why, was never sent, partly explaining thin attendance evidence); slides 1 and 2 do not matter.

---

---

### Exhibit G-A (round 3): Critique of revised Exhibit E-A (Goldfish 1, fresh session)

*Source note from the Goldfish: it used `Stakeholder Questionnaire.csv.zip` (unzipped to a temporary folder) and `Project Proposal.pdf`. No final proposal summary. It could not confirm the sheet name. Every cell reference matched the CSV. Its own reading before opening the exhibits: three real signals: (1) respondent 2, a general member, missed a meeting and that week's task assignments (`V2`); (2) the same person finds decision details hard to learn (`Q2`, `W2`); (3) a leader deliberately keeps decisions need-to-know (`W4`). Everything else is a current practice or an incident with no clear link to the app.*

1. **Rank 1's merge breaks the exhibit's own scope rule.** (Substantial) E-A covers only pain points related to the value proposition, but merges `V3` with `V4` by outcome ("an event fell through"), not by anything the app could act on. `V3` is the weaker incident: a service-committee event the organizer says "the organization cancelled on me", described as "not their fault", handled by moving points, and from "last year". E-B confirms no feature links to `V3`. The merge is the only reason any pain point reaches 2 of 3 and the only reason the exhibit can say "no ties". Fix: use the unmerged counts as the main ranking, or better, move `V3` to "mentioned, not counted" as out of scope. That gives `V2` first, `V4` second, `Q2` third.
2. **"Importance" measures how specific an answer is, not how bad the consequence was.** (Substantial) The exhibit calls importance its "assessment of the consequence", but High means "a specific incident" and Moderate means "ongoing, no incident", a test of evidence type. A one-time, self-resolved cancellation (`V3`) outranks a difficulty the respondent calls "common for general members" (`W2`). The "no ties" claim depends on this scale. The exhibit never defines or explains the unused Low level. Fix: rename the scale ("specific incident" vs "ongoing") and admit ranks 2 and 3 are close to tied, or define importance by consequence (how many affected, how badly, whether it recurs). State that Low is unused, or define it.
3. **The ranking without row 4 is never shown.** (Substantial) Counts with and without row 4 are correct and "usable but unverified" is fair. But without row 4 all three pain points are 1 of 2, and rank 1 (`V3` alone) ties with rank 2 at High, so "no ties" holds only with the joke row. Row 4 is used selectively: its incident (`V4`) is counted while its clearest message (`W4`) is set aside in one line. Fix: show the full order without row 4, and treat `W4` as seriously as `V4`.
4. **The leader-versus-member counter-signal is buried.** (Substantial, to the conclusions) `W4` says need-to-know decision-making is deliberate so members do not "second guess". `P2` and `P4` show 2 of 3 clubs decide in closed leader meetings. `R4` is only "Maybe". This is the only stated desire about decisions in the data and it runs against slide 7 ("transferring executive-level organization to members") and slide 6's decision search. The pain comes from the one general member (`V2`, `Q2`); the two leaders report none (`Q3`, `Q4`). E-A never asks: if leaders would set up the app, the only reported pain belongs to people who would not choose it. Fix: add a short "counter-signals" section covering `W4`, `P2`/`P4`, `P3` (the open-meeting contrast), and who reports pain versus who reports none.
5. **`U2` probably fits the exhibit's own Moderate definition.** (Substantial if accepted; a judgment call) "Trying to accommodate different schedules by having multiple meetings per week" describes an ongoing difficulty and its workaround, in free text. That is the Moderate definition; being an answer to the engagement question does not change what it describes. Possible link: same club as `V2`, where several meetings a week may have made it easier to miss which meeting was when. If counted: Moderate, 1 of 3 (1 of 2 without row 4), tying with rank 3, and the availability heat map moves into the ranked table. Slide 4's "every interviewee" claim is false either way. Fix: count it, or explain why "trying to accommodate" is not a difficulty.
6. **Two of three answers in column V do not answer the question.** (Minor) Column V asked about a time you failed to follow a schedule or decision. Only `V2` answers that; `V3` and `V4` describe someone else's failure. This weakens both incidents behind rank 1 and is missing from the limits note. Fix: add one sentence.
7. **`V2` has a third reading.** (Minor) "I did not see what the meeting was at 5:30" can also mean "I did not see that the meeting was at 5:30": the member knew meetings existed but missed the time, possibly because it changed. This matters in E-B, where the meeting-notice feature is shaped around reading (b) and rules out change notices. Fix: add reading (c).
8. **Rank 2's value-proposition column leaves out the task tracker.** (Minor) `V2`'s stated loss is "the overview of what my weeks tasks were", which is slide 6's to-do list. E-A lists only event scheduling, yet E-B links the task list to rank 2. Fix: add it.
9. **"2 of 3 clubs use points" overstates `U4`.** (Minor) `U4` says "we have tried to make a point system", which may mean it did not stick. The same wording appears in E-B. Fix: "2 of 3 mention points; one says only that they tried."
10. **Low reading of minutes across all three respondents is not stated.** (Minor) `T2` and `T3` say "Sometimes", `T4` says "Never". No one reads minutes often: a 3-of-3 signal bearing on the summary feature. Fix: add it to the no-reported-harm section.
11. **The check of slide claims is incomplete.** (Minor) Not checked: slide 4 attaches the `V4` quote to "decisions aren't communicated" though `V4` is about a person not doing assigned work (the slide-7 mapping rank 1 leans on); slide 5's three claims ("Points (⅔)" roughly holds with the `U4` caveat; "GroupMe (⅔)" holds, `N3`, `N4`; the `X3` quote shows a current practice, not a want); slide 3's "Up-to-date, accurate information" with the `V2` quote (roughly fits). Fix: add these checks.

**Right in E-A, needs no change:** every quoted cell matches; the 6 minutes 4 seconds, shared graduation term and position readings are correct; row-4 counts and the "Alternative counts" arithmetic are correct; rank 3's Moderate rating and its `R2`/`S2` detail are well handled; not counting `L4` as "no summaries" is correct; all five slide verdicts (four "Fails", one "Holds in part") are correct; leaving `J2` and the tool list out of the count is justified; the limits section is honest, with one gap (problem 6).

**Verdict: Substantial.** The cell-level work is careful and accurate. The problems are in the framework: a merge that pulls an out-of-scope incident to the top, an importance scale that measures specificity rather than consequence, and a counter-signal that is set aside.

---

---

### Exhibit G-B (round 3): Critique of revised Exhibit E-B (Goldfish 1, fresh session)

1. **The ordering rule puts weak links above direct ones.** (Substantial) The rule is applied correctly at every step, but ranks by pain-point position first and link strength second. The top two features are Partial links that by E-B's own notes would have changed "probably little" (reminders) or helped only "if someone checked the list" (task list). The only two Direct links sit at priority 3. Fix: rank on E-A's unmerged pain points, or make link strength the first sort.
2. **The rule was loosened so that rank 1 would get a feature.** (Substantial) The stated reason, that the stricter rule "would leave E-A's rank 1 with no feature at all", is a finding, not a defect to engineer away: as E-A merges it, the top pain point is not something the app addresses. Fix: keep the stricter rule, say this directly, and remove the revision-history note.
3. **Reminders' link to rank 1 is labeled Partial, but the evidence supports almost nothing.** (Substantial) E-B's own note says "shirked" suggests avoidance, a reminder does not prompt someone who chose not to act, and a warning to leaders needs due dates and status updates `V4` never mentions. Nothing meets "would have softened the consequence". Fix: drop the link or add a weaker label; reminders then fall to the rank 2 group.
4. **Chat delivery is called Direct and counted as its own feature.** (Substantial) It is the delivery channel for meeting notices, so `V2`'s one link occupies two top slots. The Direct label rests on an inference that `V2`'s club announced on Slack, and E-B's own caution says that Slack post was already missed. The deck has no Slack integration. Fix: fold it into meeting notices as a delivery requirement, or label it Partial.
5. **The effect of row 4 is described in words, never shown.** (Substantial) Without row 4 the task list and reminders keep only a Partial link to rank 2, fall below summaries and search (which link to two ranked pain points), and tie with the shared schedule: top to bottom. The deck's lead offering (slide 6's task tracker; slide 7) depends in the interviews on the joke row. Fix: add the order without row 4.
6. **The "linked to more pain points" tie-break counts one person twice.** (Substantial, low stakes) Ranks 2 and 3 both come only from respondent 2, so summaries and search beat the shared schedule only because they link to two answers from the same person. Fix: break ties by distinct respondents; summaries, search and the shared schedule then tie.
7. **The meeting-notice feature is shaped by one reading of an ambiguous cell.** (Minor) "Purpose" is included on reading (b) and change notices are ruled out as "not supported here". Under reading (c) the time, or a change to it, is exactly what was missed. Fix: define the notice as time plus purpose, and say changes are unknown rather than unsupported.
8. **A feature marked "Not in the value proposition" is ranked in the value-proposition table.** (Minor) Slide 11's "(possibly) Feedback to chat for reminder" gives it a partial basis in the planned functionality that E-B does not cite. Fix: cite slide 11 and either retitle the table or move the row.
9. **"It has no calendar today" overreads a blank cell.** (Minor) `X2` is empty, which does not prove no calendar. Fix: "reported no tools."
10. **Two small overstatements.** (Minor) "2 of 3 clubs use points" has the `U4` "tried" problem; "most of slides 9–11 serve summaries" is loose (about 4 of 7 bullets; slide 11's search is for task and event state).
11. **The unranked heat map depends on E-A's `U2` decision.** (Minor, conditional) If G-A problem 5 is accepted, the heat map moves into the ranked table.

**Right in E-B, needs no change:** the rule is applied correctly step by step; "Requested by an interviewee? No" is correct for every row (the interview guide's slide-13 question on improving participation would have asked, but was dropped); "no interviewee mentioned AI" is correct; every slide reference is correct; the Slack gap is correct (Slack used by 2 of 3 for announcements, the deck integrates Discord which no one uses); Discord, Zoom and organizing files correctly listed as unsupported; the "What it would have changed" notes are the strongest part of either exhibit; summaries and search as Partial for rank 3 is right given closed leader meetings (`P2`); not linking the schedule to `V3` is right; the practices section and implementation-methods list are accurate.

**Verdict: Substantial.** The notes are honest, but the ordering rule and two generous labels put the weakest evidence at the top. Under E-A's unmerged counts, or without row 4, meeting notices lead and the task tracker drops toward the bottom. That reverses the headline.

#### Coverage of the sources (from the Goldfish)
`P3` (open meetings with all members) matters: neither exhibit cites it, and it explains why respondent 3 knows every decision. `K3` matters a little (the only club with formal votes and reports, already sends summaries, so needs that feature least). `H3`, `H4` minor. `M2`, `M3`, `B2`, `B3`, `G2` do not matter. **Slide 1 matters: the elevator pitch is still a placeholder ("REPLACE ME WITH ELEVATOR PITCH"), and the deck never says whether its main user is leaders or general members, the central tension in this evidence.** Slides 3–5 only partly checked (see G-A 11). Slides 12–14 used for only one example; the other dropped questions (who does not show up and why, how to improve participation, external stakeholders) are why the data has almost no stated desires.

---


---

---

### Exhibit E-C: Agreed Feature Designs and Ruled-Out Options

**MVP success criteria:** The MVP succeeds when a student organization can use the mobile app to turn available content from registered Zoom meetings or uploaded meeting minutes and transcripts into structured summaries and correctly linked tasks, then retrieve meeting decisions, task ownership, current status, and task history through the backend agent. Clear assignments and updates must be processed automatically, uncertain assignments and source failures must be reported, duplicate automated transcripts must be ignored, and task changes must retain history for manual undo. Members must be able to manage meetings and tasks within their authority, receive the agreed due-date reminders, meeting-change notifications, and weekly digest, and use Google Calendar availability to support scheduling, with human approval for agent-created or cancelled Zoom meetings. Access must follow the agreed organization, department, individual, block, and assignment rules across direct viewing and agent retrieval. Shared tasks must remain consistent across organizations, while private information and availability opt-outs remain protected. Together, these capabilities must make meeting information accessible to authorized members and make delegated work easier to identify, follow, and complete.

#### 1. Settled designs

##### Product and mobile experience

- The app serves student organizations through meeting scheduling, task tracking, structured meeting summaries, and a searchable organizational memory bank.
- All AI processing runs in the backend. The mobile app provides the user interface, accepts prompts, and displays streamed responses from the backend agent.
- The agent calls an LLM to process user requests.
- The skeletal product receives and processes Zoom-generated meeting summaries. The MVP processes meeting minutes or transcripts.
- The functionality targets remain 50% basic interface and create, retrieve, update, and delete operations; 25% advanced functionality using an AI capability or individual third-party integration; and 25% novel functionality combining integrations, deeply embedded AI, or a custom algorithm.
- The central AI capability is automatically identifying tasks and relevant people using existing task and member records, maintaining task information, and retrieving it accurately when queried.

##### Organizations, membership, and roles

- Users sign in and initially belong to no organization. They apply to join an organization, and its leader approves membership.
- Any user can create an organization. The founder automatically becomes the leader, who's an executive and receives organization-wide access.
- A user may belong to multiple organizations and multiple departments within an organization.
- Each organization has exactly one leader, who is an executive. The leader can transfer leadership to another member and remain an executive. The leader must transfer leadership before leaving the organization.
- Executives can appoint executives and department leaders. Their authority over content access is defined below.
- Executives can withdraw department leader appointments. Only the leader can withdraw executive appointments.
- Executive appointment automatically adds the member to the Board department; withdrawal removes that Board membership.

##### Access to meetings, transcripts, and tasks

- Access is managed through department and individual grants and explicit blocks. It applies to meeting calendar entries, associated transcripts and summaries, and tasks.
- Executives have mandatory visibility of all meetings and tasks in their organization. Department leaders have mandatory visibility of those labeled with their departments. These role-based rights must be retained when access settings change.
- A department grant gives access to everyone in that department. Meetings and tasks can have multiple department labels.
- Explicit inclusion in a meeting's people field grants access to that meeting, its transcript, and its generated tasks, including when the member lacks access to its department.
- Meeting creators can see their meetings. If neither departments nor people are specified, the creator and the organization's executives have access.
- Task assignees always have access to their assigned tasks. Assignment alone does not grant access to a restricted source meeting or its transcript.
- Current task permissions govern access to the overview and all historical task records sharing the same task identifier, regardless of when access was granted.
- Access records include the organization identifier so grants issued by each organization can be distinguished.
- Organization membership and content permissions are enforced through hard filters before retrieval. Relevance scoring cannot grant access to otherwise inaccessible information.
- Organization identifiers associate meetings, summaries, and tasks with the organizations allowed to access them.

##### Task access inherited from meetings

- A generated task inherits its meeting's department and individual access grants, combined with the task's existing grants. A new task has no prior grants to combine.
- When a later meeting mentions an existing task, its department and individual access grants expand that task's access. Regranting access through a later meeting restores previously removed task access.
- Removing someone from a meeting's access does not withdraw the access already inherited by its tasks.
- Leaving a department withdraws access obtained through that department because department grants are evaluated against current membership. Individual grants and access through retained task assignments remain.

##### Managing access, blocks, and assignments

- Executives and department leaders can change access settings for meetings and tasks they can access, but only for people subordinate to them. Executives manage department leaders and ordinary members within their organization; department leaders manage ordinary members within their own departments.
- Explicitly removing a person's access adds them to the block list and removes their individual access grant. The block prevents access through a department grant, while mandatory executive and department-leader visibility remains protected.
- Blocks are organization-scoped, like grants: a block issued by one organization removes only access that organization grants. Access granted by another organization remains.
- Granting access adds an access grant and removes the corresponding block.
- Explicitly blocking someone on a task also removes their assignment. Removing an assignment alone preserves access.
- On a shared task, the assignee list is one shared record. A block issued by one organization on a member of both organizations removes that member's assignment from the shared task. The other organization's grants remain, so the member can still view the task, and the other organization's managers can reassign them through a separate action. The other organization's managers are notified of the removal.
- Assignment changes require the same subordinate-only authority as access changes. Assigning someone grants task access. Regranting access does not restore an earlier assignment; reassignment requires a separate action.
- Losing department-based access does not automatically remove an assignment. A retained assignee continues to have task access through the assignment.
- When a member leaves an organization, all their assignments on that organization's tasks and all access grants issued by that organization are removed. Access grants issued by other organizations remain.
- For shared meetings and tasks, an organization's managers can manage access and assignments only within their own organization's authority.

##### Private groups for selecting people

- Every user can define and save private groups of people in the database. Each group is private to its creator.
- When managing access, a user can select departments, individual people, or their saved groups.
- Selecting a group copies its current members into the selection. The resulting grants apply to those individuals rather than to a continuing group relationship; later group edits do not change existing grants.
- Group selection is subject to the same subordinate-only authority as selecting people individually.

##### Meeting calendar and Zoom operations

- Any member can create or register a meeting in organizations they belong to. They may select more than one of those organizations.
- A meeting's detail page shows its title, start and end times, Zoom link, and optional departments and people. Multiple departments can be selected.
- Members can enter meeting details in the app, and the backend uses the Zoom API to create the meeting and add it to the app's calendar.
- The agent can also arrange Zoom meeting creation and calendar placement, subject to human approval.
- Members can cancel meetings they created. Executives can cancel any meeting in their organization. Agent-assisted cancellation requires human approval and must obey the same cancellation permissions.
- Existing Zoom meetings can be registered by providing a meeting link and selecting the organization or organizations. Departments and people can be added within the app.
- Registration has two states: calendar-only registration, and registration enabled for automatic meeting-content retrieval. Metadata is obtained through authorized Zoom access where available; calendar-only registration supports manually supplied details when automatic retrieval is unavailable.
- Automatic retrieval depends on the necessary Zoom host or account authorization and on content being available.

##### Shared meetings and tasks across organizations

- A meeting registered with multiple organizations remains one event, associated with each selected organization.
- Authorized members of those organizations see the same transcript, and processing produces the same shared tasks.
- Shared tasks have a common completion state, overview, and assignee list. An authorized change is reflected across the participating organizations.
- Members from either organization who meet the task's editing permissions can manage it.

##### Automatic content reception and duplicate handling

- Members may connect their Zoom accounts through their own OAuth authorization. These connections provide authorized access; the meeting's explicit organization associations determine where its content belongs.
- Only meetings created or registered in the app are candidates for automatic content reception. Meetings created through the app receive their organization associations at creation.
- Zoom notifies the backend when transcript content is ready. The backend fetches and processes the content automatically.
- Incoming content is checked against meeting-instance identifiers and transcript metadata to prevent duplicate storage and processing.
- Once a transcript is stored for the same meeting instance UUID, a later automatically received Zoom transcript is ignored and does not replace it, including when the stored transcript came from a manual upload.
- Zoom transcript arrival notifications are part of the design, including when content has already been supplied for that meeting.

##### Missing content and deliberate uploads

- If transcript retrieval fails or content is unavailable, the meeting's summary record contains a source-error entry, including the unavailable-content message and API error code. Metadata identifies it as a source error rather than meeting content.
- The member who created or added the meeting is notified about the retrieval problem.
- Source-error records remain retrievable with their meeting metadata, allowing the agent to identify the relevant meeting and explain why its content is unavailable.
- Members can manually upload transcripts for meetings they created or added at any time. Uploads support metadata such as title, start and end times, organization, and departments; meeting time and organization are required.
- A deliberate upload can supply or revise meeting content and triggers processing that may update task states.
- Uploaded content attached to a shared meeting is available under that meeting's existing organization and visibility rules.
- When meeting content is unavailable, authorized members can still create tasks manually and supply assignees, completion state, and an overview.

##### Structured summaries and task processing

- The backend processes meeting content into structured summaries organized around tasks, preserving relevant topics, decisions, and people.
- Summary chunks link meeting evidence to the tasks they discuss. If the content describes a new task, the system creates a task record; existing tasks are identified using the current task database.
- Each task records its name, assignees, completion state, and brief overview. Tasks can belong to multiple departments and have an optional due date.
- Clear task extraction and updates occur automatically without confirmation for every change.
- Uncertain assignments remain unresolved instead of becoming confirmed assignments. The agent seeks clarification when the intended person or the commitment to perform the task is unclear.
- After processing meeting content into a summary and tasks, the agent provides a brief report containing the meeting's topic and details, including title, time, departments, and people; the number of new tasks added; any manual edits reversed by newer evidence; and any problems, including source errors or unresolved assignments.
- The report goes to the member who created or registered the meeting, or to the uploader for manual uploads.
- Unresolved assignments can be resolved by that member, by executives, and by leaders of the task's departments, each within their own organization's authority. For a shared meeting, people from either organization can resolve them, and the first resolution stands.

##### Task history, editing, and removal

- Task state changes are saved as new timestamped versions. Previous states remain available for history and manual undo rather than being overwritten.
- The agent compares the dates of the underlying meeting evidence when deciding the current state and generating the task overview. Uploading an older transcript later should add historical evidence without automatically reverting a more recent state.
- Meeting evidence dated after a manual edit is applied automatically, even if it reverses the manual edit (for example, reopening a task someone marked complete). The change is highlighted in the processing report, and the task's assignees are notified. Evidence dated before a manual edit only adds history and does not change the current state.
- Task assignees, leaders of any department associated with the task, and executives can change its completion state or overview. Manual changes also create new versions.
- Relevant department leaders and executives can remove tasks they do not want their organization to track. Removal takes the task out of that organization's active tracking while retaining its history in the memory bank and leaving other organizations' tracking unaffected.
- For tasks with a due date, assignees receive a daily push reminder beginning seven days before the due time.

##### Meeting notifications and weekly digest

- When a meeting is created, changed, or cancelled, the app sends a push notification to the people and members of the departments who have access to that meeting.
- Each member receives a weekly digest of their open tasks and upcoming meetings, limited to what they can access.
- These notifications use the same push mechanism as due-date reminders.

##### Search and organizational memory

- Retrieval combines semantic search, BM25 keyword search, and additional metadata scoring, within the access restrictions described above.
- Meeting-summary chunks provide historical evidence. Searchable task records provide the task's current state and overview. Meeting schedules are also embedded and searchable.
- Queries can use personnel, task, department, and time information to locate relevant records. Meeting metadata also supports finding a meeting whose content is represented by a source-error entry.
- At ingestion, chunks receive term-frequency information and vector embeddings stored with pgvector. Document-frequency statistics are maintained across the chosen search collection as content is ingested.
- Retrieved information and the user's conversation history with the agent provide context for the LLM's answer.
- If no meeting summaries exist, retrieval returns no summary content. The system does not assume an existing organizational memory at first use.

##### Availability heat map and Google Calendar

- Members can authorize Google Calendar access to synchronize their schedules for an availability heat map on a separate page.
- Synchronization runs daily at midnight. A manual update action triggers the backend to retrieve the latest schedules.
- The heat map can be filtered by departments or individual members.
- Executives can see availability for all participating members in their organization. Department leaders can see availability for members of their departments. Ordinary members cannot access the heat-map page.
- Members can opt out at any time. Opted-out members are excluded from the heat map.

#### 2. Agreed exclusions and ruled-out options

- **Other content platforms:** Ingestion from meeting platforms other than Zoom, integration with external communication platforms including GroupMe and Discord, and external chat histories in the agent's context will not be implemented in the current design. These options are excluded for now.
- **Implicit organization routing:** Inferring a meeting's organization or sharing it across organizations solely from a connected Zoom account or the user's memberships is ruled out. Meetings require explicit organization associations.
- **Link-based content authorization:** Treating possession of a Zoom join link as authorization to retrieve its transcript is rejected. The required Zoom authorization must be obtained separately.
- **Zoom always taking precedence:** Automatically replacing an uploaded transcript with a later Zoom transcript is no longer considered. The later automated duplicate is ignored.
- **Treating retrieval failures as meeting evidence:** Summarizing source-error entries as substantive meeting content or extracting tasks from them is ruled out. These entries only explain unavailable content.
- **Approval as a permission override:** Using human confirmation to bypass the acting user's permissions is rejected. Approval cannot authorize an otherwise forbidden action.
- **The earlier access levels:** The Everyone / Department / None access-level scheme will not be implemented. It is replaced by department and individual grants, explicit blocks, and mandatory role visibility.
- **Access limited by the date of authorization:** Restricting task history to records after a member gained access is no longer considered. Historical access windows will not be implemented; current task access permits the full overview and all task versions.
- **Live group permissions:** Ongoing grants tied to private group membership will not be implemented. Groups only select their current members; later group edits do not update existing grants.
- **Automatic withdrawal of inherited task access:** Revoking inherited task access solely because meeting access was removed is ruled out. Existing task access remains.
- **Permanent removal despite later inheritance:** Keeping removed task access permanently denied despite a later meeting regranting it is rejected. Later inheritance can restore access.
- **Removing assignment whenever department access is lost:** Automatically removing an assignment solely because department membership or department-based access was lost is no longer considered. The assignment continues to grant task access unless the person is explicitly blocked or leaves the organization.
- **Coupling assignment removal to access removal in both directions:** Automatically revoking access when an assignment is removed, or automatically restoring an assignment when access is regranted, is ruled out. Reassignment requires a separate action.
- **Assignment as a way around access-management authority:** Using assignment to bypass subordinate-only access-management authority is rejected. Assignment changes must follow the same authority limits as access grants.
- **Withdrawing grants from every organization on departure:** Removing grants issued by other organizations when a member leaves one organization is ruled out. Only the departing organization's grants are withdrawn.
- **Blocks that apply across all organizations:** A block overriding access granted by another organization will not be implemented. Blocks are scoped to the issuing organization.
- **Keeping a shared assignment after a block:** Retaining a member's assignment on a shared task after one organization blocks them is rejected.
- **Flag-and-wait for conflicts with manual edits:** Pausing for human clarification when newer meeting evidence conflicts with a manual edit is no longer considered. Newer evidence is applied automatically and highlighted in the report.
- **Improving how meetings are run:** Features that make meetings themselves more organized, including agenda drafting, will not be implemented. The app improves the meeting record and communication, not the conduct of the meeting.
- **Preventing outside event cancellations:** The app cannot prevent cancellations by outside organizations. Notifications only communicate changes.

---

---

### Exhibit G-C: Critique of Exhibit E-C

*Produced by Goldfish 3 (a fresh, isolated session acting as a senior product manager, given only E-A, E-B and E-C). Goldfish 2 (a fresh session acting as a staff engineer asked to explain E-C from E-A, E-B and E-C alone) could say what E-C builds but not why, and found 24 gaps rated Substantial; its main finding was that E-C never connects to E-A or E-B. Section 3 of E-C was added in response.*

**Short version:** E-C is a very detailed design for permissions and meeting-transcript processing. The evidence in E-A and E-B supports a much smaller product, and E-C is thin on the things E-A and E-B do support. The access rules alone look bigger than the work a small team can finish in one semester.

1. **The design effort is mostly on access control, which no interviewee asked for.** (Substantial) E-A has zero reported pain about permissions; the only related signals point the other way (`W4`, `P2`, `P4`). E-C builds departments, individual grants, blocks, inherited task access, private groups, and per-organization blocks. Fix: cut to one simple rule for the semester (for example, every member sees everything, and a meeting can optionally be marked "leaders only").
2. **Cross-organization shared meetings and tasks have no support in the evidence.** (Substantial) No respondent mentioned sharing between clubs. It forces rules such as one organization's block removing an assignment that another's managers must restore. Fix: move to a later release; a meeting belongs to one organization.
3. **The top-ranked pain points are barely addressed, and the one Direct feature is almost missing.** (Substantial) E-B's priority 1 is a meeting notice with time and purpose delivered in chat apps. E-C delivers in-app push, does not require the purpose, and rules out GroupMe and Discord. `V3` gets one line saying nothing can be done; E-B itself says a reminder does not help someone who chose not to act (`V4`). Fix: state that the first release does not meet E-B's delivery requirement, or add a cheap one-way channel; make "purpose" a required field; be honest that `V3` and `V4` are not solved.
4. **The product depends on Zoom, and no respondent mentioned Zoom.** (Substantial) Zoom transcripts need a plan with transcription, host permission, and OAuth. If clubs meet in person, manual upload is the real input, and respondents 2 and 4 keep no minutes or give them only on request. Fix: ask a few clubs how they meet; make text upload primary and Zoom a stretch goal.
5. **No evidence that clubs will produce the input, or read the output.** (Substantial) Nobody reads minutes often (`T2`, `T3`, `T4`), one club has no summaries (`L2`), and leaders decide in closed meetings. Fix: add a stated assumption and a cheap check ("at least N clubs can supply minutes for 3 meetings"), and a plain test with a real member who missed a meeting.
6. **The audience is never decided, and several rules quietly pick leaders.** (Substantial) The only member reporting pain gets the least access; "authorized members" lets the criteria pass even if that member sees nothing. Fix: decide the buyer and daily user; add a criterion for the general member.
7. **Scope is not realistic for a small team in one semester.** (Substantial) The pieces (sign-in, organizations, roles, approvals, access, Zoom OAuth and webhooks, Google Calendar nightly sync, transcript parsing, LLM extraction, versioned history, reminders, push, digest, three-way search, streamed agent, human approval, heat map) are each substantial. Fix: name a thin first slice: sign in, one organization, upload text, create tasks, list tasks with owner and status, one reminder, ask the agent what the tasks are.
8. **Over-engineered search for a small amount of data.** (Substantial) A club has dozens of tasks and a few meetings a week. Fix: access filter plus recent records plus one embedding search; add keyword scoring only if tests show wrong answers.
9. **Contradictions and unclear rules in the access design.** (Substantial) Assignees see a task but not its source meeting, yet the agent's answers may quote the evidence; removing someone from a meeting leaves inherited task access, so the task overview may leak what was discussed; historical task records may contain text from meetings a person was never allowed to see; blocking removes an assignment but losing department access does not; a meeting with no labels is leaders-only; ordinary members cannot see the heat map yet can create meetings. Fix: write each rule as one plain sentence with one example, and delete any rule that cannot be explained that way.
10. **Auto-applied reversals of manual edits can hurt trust.** (Substantial) A later transcript saying "still working on it" would reopen a task a person marked done and notify assignees; transcript mistakes would override a human. Fix: apply automatically only for new tasks; show reversals as a suggestion the human accepts; or measure the AI's error rate first.
11. **Success criteria are not testable as written.** (Substantial) One long sentence of "must"s with no numbers or definition of clear or uncertain, and none tied to E-A's pain points. Fix: a short checklist with measurable tests (for example, accuracy on 10 sample transcripts; no blocked user sees blocked content; a member who missed a meeting finds that week's tasks in under a minute).
12. **The three functionality levels are not mapped.** (Minor) Added as section 3.4 of E-C.
13. **Human approval for agent actions is underspecified.** (Minor) Who approves, timeout, and what the approval screen shows are not stated; consider dropping agent-initiated cancellation from the first release.
14. **Reminder and notification gaps.** (Minor) Daily reminders for seven days plus a weekly digest will annoy people, no mute, tasks without due dates get none, time zones unaddressed, and push does not reach people without the app.
15. **Smaller gaps.** (Minor) Leader turnover recovery, join-approval bottleneck, clubs with no departments, deleted tasks still searchable, whether heat-map data is deleted on opt-out, data retention and consent for recording, LLM failure and cost handling, and whether attendance and points deserve a later place.

**What is solid:** honest handling of limits (source failures shown, uncertain assignments left unresolved, every change versioned with undo); access filtering before retrieval; the duplicate-transcript rule with a concrete key; rejecting "link equals permission" and "approval overrides permission"; removing the Everyone/Department/None scheme and live group permissions; keeping GroupMe, Discord, and meeting-conduct features out of the first release; the manual task fallback; the central AI feature (extract tasks and people, keep them current, answer questions) matching E-B's task list and summaries; the 50/25/25 mapping being plausibly satisfied.

**Overall verdict: Substantial.** The central idea is reasonable and fits E-A and E-B in part, but the design puts most of its effort into permissions and cross-organization rules that no evidence supports, misses E-B's top priority, depends on Zoom and on clubs producing transcripts the evidence says they may not have, and cannot be finished in a semester. The success criteria are not measurable. Items 1 to 7 and 11 should be resolved first.

---

---

### Exhibit E-D: Unit-Testable Feature List

This exhibit translates [Exhibit E-C](#exhibit-e-c-agreed-feature-designs-and-ruled-out-options) into features with observable behavior. Each row identifies a feature, a unit-test pass condition, and prerequisite features. Dependencies identify the main prerequisites; tests can supply their results through controlled fixtures. No implementation code is included, and no additional authorization policy is introduced.

Unit tests use isolated records, a controlled clock, and substitutes for the LLM, embeddings, Zoom, Google Calendar, notification delivery, and streaming transport. Interface behavior can be tested through its state and displayed values. AI tests verify processing of defined inputs and outputs, matching, prompt context, and permissions; they do not establish a live model's general accuracy. Live API compatibility and end-to-end stakeholder outcomes require separate validation.

#### Delivery objectives and success criteria

The app serves student organizations through meeting scheduling, task tracking, structured summaries, and a searchable memory bank. The skeletal product processes Zoom-generated summaries; the MVP processes meeting minutes or transcripts. The functionality targets remain **50% basic interface and create, retrieve, update, and delete operations; 25% advanced functionality using an AI capability or individual third-party integration; and 25% novel functionality combining integrations, deeply embedded AI, or a custom algorithm**. These percentages are delivery targets, not additional runtime features or assigned percentages for the rows below.

MVP acceptance combines the features below: available meeting content becomes structured summaries and correctly linked tasks; authorized members retrieve decisions, owners, current state, and history; clear updates are automatic; ambiguity and source failures are reported; automated duplicates are ignored; task changes support undo; scheduling, approval, reminders, organization isolation, shared-task consistency, and availability privacy behave as specified. The intended stakeholder outcomes are accessible meeting information and delegated work that is easier to identify, follow, and complete. Unit tests provide evidence for individual behaviors rather than proving those overall outcomes by themselves.

#### 1. Mobile interface and backend agent

Source: E-C, Product and mobile experience; Search and organizational memory.

| ID | Feature | Unit-test pass condition | Dependencies |
| --- | --- | --- | --- |
| APP-01 | Submit mobile prompts to the backend | Submitting a prompt sends its text and the authenticated user's context to the backend agent. The mobile request path delegates AI work to the backend. | ORG-01 |
| APP-02 | Display streamed agent responses | Given successive response fragments, the interface displays them in order and produces the completed response. | APP-01 |
| APP-03 | Process requests through a backend LLM call | Given a submitted prompt and prepared context, the backend invokes the LLM substitute and returns its response through the streaming path. | APP-01, SEARCH-09 |
| APP-04 | Retain and include the user's agent conversation history | A subsequent request includes that user's preceding conversation with the agent alongside the new prompt and retrieved context. | APP-01 |
| APP-05 | Display the authorized active task list | The mobile task list displays tasks actively tracked by the selected organization and permitted for the viewer. Organization-local untracking removes the task from that organization's active list. | ACCESS-24, TASK-10 |
| APP-06 | Display permitted summaries and task details | The mobile interface presents retrieved structured summaries, task names, assignees, completion states, overviews, optional due dates, and permitted task history from authorized results. | ACCESS-24, TASK-01, TASK-07 |

#### 2. Accounts, organizations, and roles

Source: E-C, Organizations, membership, and roles.

| ID | Feature | Unit-test pass condition | Dependencies |
| --- | --- | --- | --- |
| ORG-01 | Sign in and represent an initially unaffiliated account | A signed-in new user has no organization memberships until membership is granted or the user creates an organization. | — |
| ORG-02 | Apply for organization membership | A user's application is recorded without immediately granting organization membership or content access. | ORG-01 |
| ORG-03 | Approve membership through the organization leader | Approval by the organization's leader grants membership; an actor without that authority cannot approve it. | ORG-02, ORG-05 |
| ORG-04 | Create an organization | Any signed-in user can create an organization; the founder becomes its leader and an executive with organization-wide visibility. | ORG-01 |
| ORG-05 | Maintain exactly one executive leader | An organization retains exactly one leader, and that leader holds executive status. A change that would leave zero or multiple leaders is not applied. | ORG-04 |
| ORG-06 | Transfer leadership | Transferring leadership to another organization member makes that member the sole leader and an executive; the previous leader remains an executive. | ORG-05 |
| ORG-07 | Require leadership transfer before departure | A current leader cannot leave the organization; departure becomes permitted after leadership is transferred. | ORG-06, ACCESS-22 |
| ORG-08 | Represent multiple organization and department memberships | The same user can hold memberships in multiple organizations and multiple departments without conflating their organization contexts. | ORG-01, ORG-04 |
| ORG-09 | Appoint executives | An executive can appoint another organization member as an executive; an ordinary member cannot perform that appointment. | ORG-08 |
| ORG-10 | Appoint department leaders | An executive can assign a department-leader role within the organization; an ordinary member cannot perform that appointment. | ORG-08 |
| ORG-11 | Withdraw department-leader appointments | An executive can withdraw a department-leader appointment; an ordinary member cannot perform that withdrawal. | ORG-10 |
| ORG-12 | Restrict executive withdrawal to the leader | The organization leader can withdraw another member's executive appointment; another executive without leadership cannot. | ORG-05, ORG-09 |
| ORG-13 | Synchronize executive roles with Board membership | Executive appointment adds Board department membership; withdrawal removes it. Founder and incoming-leader executive appointments follow the same rule. | ORG-04, ORG-06, ORG-09, ORG-12 |

#### 3. Content grants, visibility, and blocks

Source: E-C, Access to meetings, transcripts, and tasks; Task access inherited from meetings; Managing access, blocks, and assignments.

| ID | Feature | Unit-test pass condition | Dependencies |
| --- | --- | --- | --- |
| ACCESS-01 | Associate content and grants with organizations | Meetings, summaries, and tasks retain their organization associations. Access records retain the organization identifier that issued the grant. | ORG-08 |
| ACCESS-02 | Apply meeting visibility to calendar and content views | An authorized meeting viewer can see its calendar entry, transcript, and summary; a user without meeting access cannot obtain those representations. | ACCESS-01 |
| ACCESS-03 | Preserve mandatory executive visibility | An executive can see every meeting and task in their organization. Access-setting changes do not remove that mandatory visibility. | ACCESS-01, ORG-09 |
| ACCESS-04 | Preserve mandatory department-leader visibility | A department leader can see meetings and tasks labeled with their departments. Access-setting changes do not remove that mandatory visibility. | ACCESS-01, ORG-10 |
| ACCESS-05 | Evaluate department grants against current membership | A department grant admits every current member of that department, subject to explicit blocks and mandatory-role rules. Multiple department labels are supported. | ORG-08, ACCESS-03, ACCESS-04, ACCESS-13 |
| ACCESS-06 | Grant access through explicitly included meeting people | An organization member named in the meeting's people field receives access to that meeting and its content, even without membership in its labeled departments. | ACCESS-02 |
| ACCESS-07 | Give creators meeting access and apply unlabeled defaults | A creator can see their meeting. For a meeting with neither departments nor people specified, its creator and the organization's executives can see it; an unrelated ordinary member receives no default grant. | ACCESS-02, ACCESS-03 |
| ACCESS-08 | Grant task access through assignment | Assigning a person gives that person access to the task. Retained assignments continue to grant access after department membership changes. | ACCESS-01, ACCESS-17 |
| ACCESS-09 | Keep source-meeting access separate from task access | A task assignee without source-meeting permission can retrieve the task but cannot retrieve the restricted source meeting or transcript through that assignment. | ACCESS-02, ACCESS-08 |
| ACCESS-10 | Authorize the full task overview and history using current access | A currently authorized task viewer can see its overview and all historical records with the same task identifier, including records predating their grant. A currently unauthorized viewer cannot. | ACCESS-01, TASK-07 |
| ACCESS-11 | Restrict access management to permitted resources and subordinates | An executive can manage grants and blocks for department leaders and ordinary members in their organization, on meetings and tasks they can access. A department leader can manage ordinary members in their own departments, on accessible resources. Peers, superiors, and targets outside the manager's authority are rejected. | ACCESS-01, ACCESS-03, ACCESS-04 |
| ACCESS-12 | Grant individual access and clear the corresponding block | An authorized grant creates the individual access entry and removes the corresponding block. | ACCESS-11, ACCESS-13 |
| ACCESS-13 | Block a person and remove their individual grant | Explicit access removal creates a block and deletes the individual grant. The block is recorded against the issuing organization and defeats only access granted by that organization, including department-based access, while preserving mandatory executive and department-leader visibility. Access granted by another organization is unaffected. | ACCESS-11 |
| ACCESS-14 | Remove assignment when a task is explicitly blocked | Blocking an ordinary assignee on a task removes their assignment as well as applying the access block. | ACCESS-13, TASK-01 |
| ACCESS-15 | Preserve access when assignment is removed | Removing an assignment leaves the person's task access intact. | ACCESS-17, ACCESS-08 |
| ACCESS-16 | Keep regranting access separate from reassignment | Regranting a blocked person's task access clears the corresponding block but does not recreate the removed assignment. | ACCESS-12, ACCESS-14 |
| ACCESS-17 | Apply access-management authority to assignment changes | A permitted manager can assign or reassign subordinate people. An actor cannot bypass access-management authority by using an assignment operation. | ACCESS-11, TASK-01 |
| ACCESS-18 | Combine meeting grants with existing task grants | A generated task receives its source meeting's department and individual grants, including explicitly named meeting people. For an existing task, processing retains its existing grants and adds the meeting grants; a new task starts with the inherited grants. | ACCESS-05, ACCESS-06, TASK-04 |
| ACCESS-19 | Expand and restore task access through later mentions | A later meeting mentioning an existing task adds its department and individual grants to that task. A later regrant restores previously removed task access and clears the corresponding block without automatically restoring assignment. | ACCESS-18, ACCESS-12, ACCESS-16 |
| ACCESS-20 | Preserve inherited task access after meeting-access removal | Removing a person from the meeting's access does not remove grants already inherited by its tasks. | ACCESS-18, ACCESS-13 |
| ACCESS-21 | Reevaluate department access without removing retained assignments | Leaving a department removes access obtained solely through its department grant. Individual grants remain; assignments remain and continue to grant task access. | ACCESS-05, ACCESS-08 |
| ACCESS-22 | Clean up assignments and grants on organization departure | Leaving an organization removes all the member's assignments on that organization's tasks and all grants issued by it. Grants issued by other organizations remain. | ACCESS-01, ORG-08, TASK-01 |
| ACCESS-23 | Restrict managers to their own organization's authority on shared resources | A manager acting through Organization A can manage access and assignments only for people within A's subordinate scope. Sharing a resource with B does not confer authority over B's members. | ACCESS-11, ACCESS-17, SHARE-01 |
| ACCESS-24 | Enforce visibility before direct content retrieval | Direct meeting, summary, transcript, task, and task-history retrieval checks membership and the applicable current content permissions. An inaccessible record is not returned. | ACCESS-01 through ACCESS-10, ACCESS-13 |
| ACCESS-25 | Apply a block to a shared task's assignment across organizations | When Organization A blocks a member of both A and B on a shared task, the member's assignment is removed from the shared assignee list and Organization B's grants remain, so the member can still view the task. Organization B's managers receive a notification of the removal, and the assignment returns only through a separate reassignment action. | ACCESS-13, ACCESS-14, ACCESS-16, SHARE-04, NOTIFY-01 |

#### 4. Private groups and access-selection controls

Source: E-C, Private groups for selecting people.

| ID | Feature | Unit-test pass condition | Dependencies |
| --- | --- | --- | --- |
| GROUP-01 | Save a private group of people | Any user can define a named group of selected people and persist it with that user as its owner. | ORG-01 |
| GROUP-02 | Limit group visibility to its creator | The creator can retrieve their saved groups; another user cannot retrieve those private groups. | GROUP-01 |
| GROUP-03 | Select departments, people, or saved groups for access changes | The access-management selection supports departments, individual people, and the acting user's saved groups. | GROUP-02, ACCESS-11 |
| GROUP-04 | Expand a group into its current individual members | Selecting a group copies its current member list into the access selection. Grants produced from it are individual grants rather than live grants to the group. | GROUP-03, ACCESS-12 |
| GROUP-05 | Keep existing grants unchanged after a group edit | Changing a saved group's membership does not modify individual grants previously created from that group. | GROUP-04 |
| GROUP-06 | Enforce authority on each selected group member | People selected through a group receive the same subordinate-scope checks as individually selected people; the group cannot bypass those checks. | GROUP-04, ACCESS-11 |

#### 5. Meeting calendar and Zoom operations

Source: E-C, Meeting calendar and Zoom operations; Automatic content reception and duplicate handling.

| ID | Feature | Unit-test pass condition | Dependencies |
| --- | --- | --- | --- |
| MEET-01 | Capture meeting details in the mobile interface | The meeting form retains title, start and end times, and optional people and departments, including multiple departments. The resulting record supports a Zoom link. | APP-01 |
| MEET-02 | Restrict creation and registration to joined organizations | A member can select one or more organizations they belong to; creation or registration for an organization they do not belong to is rejected. | ORG-08, ACCESS-01 |
| MEET-03 | Create a Zoom meeting through the backend | Given authorized member input and a successful Zoom API substitute response, the backend creates a meeting and saves the returned Zoom association and link. | MEET-01, MEET-02, ZOOM-01 |
| MEET-04 | Add created meetings to the app calendar with organization associations | A newly created meeting appears in the selected organizations' calendar data and carries those explicit associations from creation. | MEET-03, ACCESS-01 |
| MEET-05 | Display authorized meeting details | Selecting a visible calendar entry displays its title, start and end times, Zoom link, departments, and people; absent optional fields are supported. | MEET-01, ACCESS-24 |
| MEET-06 | Register an existing Zoom meeting by link | Registration stores the existing meeting's Zoom link and selected organizations, with optional app-specific departments and people. | MEET-01, MEET-02 |
| MEET-07 | Obtain metadata through authorized Zoom access | Given an authorized, successful metadata response, registration populates the meeting metadata from that response. The link alone is not treated as content authorization. | MEET-06, ZOOM-01 |
| MEET-08 | Support calendar-only registration | When automatic metadata or content retrieval is unavailable, manually supplied meeting details permit calendar-only registration without claiming content-retrieval authorization. | MEET-06 |
| MEET-09 | Represent content-enabled registration | Registration is represented as either calendar-only or enabled for automatic meeting-content retrieval. Retrieval eligibility checks the necessary host or account authorization and content availability. | MEET-08, ZOOM-01 |
| MEET-10 | Require approval for agent-created Zoom meetings | Before approval, an agent's meeting-creation proposal makes no Zoom creation call. After approval, an authorized request creates the meeting and places it on the calendar. Approval does not bypass permissions. | APP-03, MEET-02, MEET-03, MEET-04 |
| MEET-11 | Authorize direct meeting cancellation | The creator can cancel their meeting, and an executive can cancel a meeting in their organization. Other actors cannot cancel through those privileges. An authorized cancellation invokes the Zoom cancellation operation and updates calendar state. | MEET-03, MEET-06, ACCESS-03 |
| MEET-12 | Require approval and permission for agent cancellation | An agent cancellation makes no cancellation call before approval. An approved request still obeys creator/executive cancellation authority; unauthorized confirmation is rejected. | APP-03, MEET-11 |

#### 6. Shared meetings and tasks

Source: E-C, Shared meetings and tasks across organizations; Task history, editing, and removal.

| ID | Feature | Unit-test pass condition | Dependencies |
| --- | --- | --- | --- |
| SHARE-01 | Associate one meeting event with multiple organizations | Registering one event with A and B produces one shared event identity with both organization associations, rather than separate source events. | MEET-02, MEET-04, MEET-06 |
| SHARE-02 | Expose the same meeting content to authorized viewers in each organization | Authorized viewers through A and B receive the same transcript. Each request still obeys its applicable content permissions. | SHARE-01, ACCESS-24, ZOOM-04 |
| SHARE-03 | Generate shared tasks from shared content | Processing the shared meeting produces shared task identifiers for both organizations rather than independent organization-specific task copies. | SHARE-01, TASK-04 |
| SHARE-04 | Synchronize task status, overview, and assignees | An authorized change to a shared task's state, overview, or assignee list is visible from both organizations because both reference the same task. | SHARE-03, TASK-08, ACCESS-17 |
| SHARE-05 | Permit authorized task editors from either organization | A member from either participating organization who meets the task-editing rules can edit it; sharing alone does not give every viewer editing authority. | SHARE-03, TASK-08, ACCESS-23 |
| SHARE-06 | Remove active tracking locally while retaining shared history | Untracking a task in A removes it from A's active list, retains its memory-bank history, and leaves B's active tracking unchanged. | SHARE-03, TASK-10 |

#### 7. Zoom authorization, automatic ingestion, and duplicate handling

Source: E-C, Automatic content reception and duplicate handling; Meeting calendar and Zoom operations.

| ID | Feature | Unit-test pass condition | Dependencies |
| --- | --- | --- | --- |
| ZOOM-01 | Connect a member's Zoom account through OAuth | A successful OAuth substitute result is associated with that member and is available for backend Zoom operations within its authorized access. | ORG-01 |
| ZOOM-02 | Limit automatic reception to registered meetings | A content-ready notification for an app-created or registered meeting is eligible for processing; an unregistered meeting is not ingested merely because a connected user can access it. | MEET-04, MEET-06, MEET-09 |
| ZOOM-03 | Route incoming content using explicit organization associations | Incoming content is associated with the meeting's registered organizations. The connected user's other memberships do not create additional sharing. | ZOOM-02, ACCESS-01 |
| ZOOM-04 | Fetch and process ready transcript content automatically | Given a recognized content-ready notification, available content, and sufficient authorization, the backend retrieves the transcript and triggers processing without a manual initiation step. | ZOOM-01, ZOOM-02, SOURCE-01, TASK-04 |
| ZOOM-05 | Check meeting-instance identifiers and transcript metadata for duplicates | Defined duplicate fixtures are recognized using meeting-instance identifiers and transcript metadata, rather than being stored and processed as new automated content. | ZOOM-02 |
| ZOOM-06 | Ignore later automated transcripts for an already populated meeting UUID | If a transcript is already stored for that meeting-instance UUID, an incoming automated transcript creates no replacement transcript and no new task-processing run. This includes an existing manually uploaded transcript. | ZOOM-05, SOURCE-04 |
| ZOOM-07 | Notify on Zoom transcript arrival even when content already exists | A recognized Zoom transcript arrival produces the arrival notification behavior whether or not the duplicate rule suppresses storage and processing. | ZOOM-02, ZOOM-06 |

#### 8. Source errors, manual uploads, and input modes

Source: E-C, Missing content and deliberate uploads; Product and mobile experience.

| ID | Feature | Unit-test pass condition | Dependencies |
| --- | --- | --- | --- |
| SOURCE-01 | Accept Zoom-generated summaries for the skeletal product | A supplied Zoom meeting summary enters the backend processing path as summary content. | ZOOM-03, TASK-04 |
| SOURCE-02 | Accept meeting minutes and transcripts for the MVP | A meeting-minutes or transcript input enters the summary-and-task processing path with its meeting association and metadata. | ACCESS-01, TASK-03, TASK-04 |
| SOURCE-03 | Store retrieval failure as a source-error summary entry | Unavailable content or a retrieval failure creates an entry in the meeting's summary record containing the unavailable-content message, API error code, meeting metadata, and a source-error classification. | MEET-06, ZOOM-02 |
| SOURCE-04 | Authorize deliberate transcript uploads | A member who created or added a meeting can upload its transcript at any time. An unrelated member does not receive upload authority merely from being able to view the meeting. | MEET-03, MEET-06 |
| SOURCE-05 | Validate upload metadata | Upload input supports title, start and end times, organizations, and departments. Missing required meeting time or organization is rejected. | SOURCE-04 |
| SOURCE-06 | Process deliberate uploads even when content already exists | An authorized manual upload supplies or revises meeting content and triggers task processing, including when the meeting already has a transcript. The automated duplicate-suppression rule does not suppress the deliberate upload. | SOURCE-04, SOURCE-05, TASK-04 |
| SOURCE-07 | Apply existing shared-meeting visibility to uploads | Uploading to a shared meeting makes the content available through that meeting's existing organization and visibility rules without adding unrelated viewers. | SOURCE-06, SHARE-01, ACCESS-24 |
| SOURCE-08 | Notify the meeting creator or registrant about source failure | A retrieval problem triggers notification to the member who created or added the meeting. | SOURCE-03 |
| SOURCE-09 | Explain missing content through retrieval | A permitted query matching a source-error meeting passes its metadata and error entry to the agent, which reports the unavailable content rather than inventing a meeting account. | SOURCE-03, SEARCH-07, APP-03 |
| SOURCE-10 | Exclude source errors from substantive extraction | A source-error entry is not treated as discussion content, does not produce substantive meeting summaries, and does not generate tasks from the error message. | SOURCE-03, TASK-03, TASK-04 |

#### 9. Summaries, task extraction, records, and revisions

Source: E-C, Structured summaries and task processing; Task history, editing, and removal; Missing content and deliberate uploads.

| ID | Feature | Unit-test pass condition | Dependencies |
| --- | --- | --- | --- |
| TASK-01 | Store task fields and department associations | A task record retains its name, assignees, completion state, brief overview, zero or multiple department associations, and an optional due date. | ACCESS-01 |
| TASK-02 | Create tasks manually without meeting content | An authorized member can create a task with assignees, completion state, and overview despite unavailable meeting content. Assignments still obey assignment authority. | TASK-01, ACCESS-17 |
| TASK-03 | Produce structured, task-oriented summaries | Given controlled extraction results for minutes or a transcript, processing stores a structured summary organized around tasks and preserves identified topics, decisions, and people. | TASK-01 |
| TASK-04 | Identify existing tasks and create genuinely new task records | Processing consults existing task records. A defined existing-task match updates or links that task; a defined new-task result creates a new identifier with its extracted fields. | TASK-01, TASK-03 |
| TASK-05 | Resolve people against member records | A clear extracted person match uses the corresponding member record. An ambiguous identity is not silently converted into a confirmed assignee. | ORG-08, TASK-04 |
| TASK-06 | Link summary chunks to discussed tasks | Stored summary chunks retain links to the task identifiers they discuss, including newly created and existing tasks. | TASK-03, TASK-04 |
| TASK-07 | Append timestamped task revisions | Applying a task-state change inserts a new timestamped version under the same task identifier and preserves all earlier versions. | TASK-01 |
| TASK-08 | Authorize manual completion-state and overview edits | An assignee, a leader of any associated department, or an executive with the applicable task access can edit completion state or overview. A viewer without editing authority cannot. Each permitted edit creates a revision. | TASK-07, ACCESS-24 |
| TASK-09 | Undo a task change without erasing history | Selecting a prior state for manual undo restores that state while retaining the recorded earlier changes and the timestamped undo state. | TASK-07, TASK-08 |
| TASK-10 | Untrack tasks through department leaders or executives | A relevant department leader or executive can remove a task from their organization's active tracking. Its task records and historical memory remain available under permissions; an ordinary viewer cannot untrack it through these privileges. | TASK-01, ACCESS-24 |
| TASK-11 | Reconcile evidence chronologically | The task-update context includes the dates of the underlying evidence. A defined older-transcript fixture adds historical evidence without reverting an established newer state; the overview reflects the chronology rather than upload order. Evidence dated before a manual edit adds history only; evidence dated after a manual edit is applied automatically, even if it reverses the manual edit. | TASK-04, TASK-07, APP-03 |
| TASK-12 | Preserve unresolved identities or commitments and request clarification | A defined ambiguous-person or uncertain-commitment result remains unresolved, produces no invented confirmed assignment, and generates a clarification request. | TASK-04, TASK-05 |
| TASK-13 | Apply clear extraction and updates automatically | A clear processing result creates or updates tasks without per-change human confirmation, while still producing revisions and enforcing applicable action permissions. | TASK-04, TASK-07, ACCESS-17 |
| TASK-14 | Report processing results briefly | The report contains meeting topic/title, time, departments, people, the number of new tasks added, any manual edits reversed by newer evidence, and any source errors or unresolved assignments. Updating an existing task does not count it as a new task. The report is delivered to the member who created or registered the meeting, or to the uploader for a manual upload. | TASK-04, TASK-11, TASK-12, SOURCE-03 |
| TASK-15 | Notify assignees when newer evidence reverses a manual edit | When processing applies newer evidence that reverses a manual edit, the task's assignees receive a notification. | TASK-11, NOTIFY-01 |
| TASK-16 | Authorize resolution of unresolved assignments | The meeting creator or registrant (or the uploader), executives, and leaders of the task's departments can resolve an unresolved assignment, each within their own organization's authority. For a shared meeting, a permitted person from either organization can resolve it, and the first resolution stands. An unauthorized person cannot. | TASK-12, ACCESS-11, SHARE-01 |

#### 10. Reminders, notifications, and weekly digest

Source: E-C, Task history, editing, and removal; Meeting notifications and weekly digest.

| ID | Feature | Unit-test pass condition | Dependencies |
| --- | --- | --- | --- |
| REMIND-01 | Start due-date reminders seven days before the due time | With a controlled clock, a task with a due date becomes reminder-eligible seven days before its due time. The same due-date rule does not make a task without a due date eligible. | TASK-01 |
| REMIND-02 | Push reminders to assignees once per day | During the specified reminder period, notification calls target the task's assignees once per day; repeated evaluations on the same day do not produce a second daily reminder. | REMIND-01, ACCESS-08 |
| NOTIFY-01 | Send push notifications through a shared notification path | Reminders, meeting-change notices, digests, and the other notifications named in this exhibit are delivered through the same notification substitute. | — |
| NOTIFY-02 | Notify on meeting creation, change, and cancellation | Creating, changing, or cancelling a meeting sends a notification to the people named on it and the members of its departments who have access. A member without access to the meeting receives none. | MEET-04, MEET-11, ACCESS-24, NOTIFY-01 |
| NOTIFY-03 | Send a weekly digest | With a controlled clock, each member receives one digest per week listing their open tasks and upcoming meetings. It contains only records the member can access. | TASK-01, MEET-04, ACCESS-24, NOTIFY-01 |

The specification establishes the due-date start point and daily cadence, and a weekly digest cadence. It does not establish additional completion, overdue, digest-day, or timezone policies; these rows do not introduce them.

#### 11. Search, indexing, and agent context

Source: E-C, Search and organizational memory; Access to meetings, transcripts, and tasks.

| ID | Feature | Unit-test pass condition | Dependencies |
| --- | --- | --- | --- |
| SEARCH-01 | Compute per-chunk term frequencies at ingestion | Given a defined chunk and token fixture, indexing records its expected term frequencies. | TASK-06 |
| SEARCH-02 | Maintain collection-level document frequencies | Ingesting defined chunks updates document-frequency statistics across the chosen search collection according to how many chunks contain each term. | SEARCH-01 |
| SEARCH-03 | Obtain and store chunk embeddings with pgvector | Ingestion invokes the embedding substitute for each chunk and stores its returned vector through the pgvector persistence boundary, linked to that chunk. | TASK-06 |
| SEARCH-04 | Index task records and meeting schedules for semantic retrieval | Task current-state/overview content and meeting schedule content receive searchable embeddings and retain their task or meeting identifiers. | TASK-01, MEET-04, MEET-06, SEARCH-03 |
| SEARCH-05 | Hard-filter candidates by organization and content permissions | Before relevance scoring, the candidate set excludes records outside the user's permitted organizations or content permissions. Restricted candidates do not reappear merely because they have high similarity or metadata scores. | ACCESS-24, SEARCH-04 |
| SEARCH-06 | Combine semantic retrieval, BM25, and metadata scoring | Given controlled semantic, keyword, and metadata scores, retrieval uses all three components to rank permitted candidates. The feature does not prescribe unagreed weights or thresholds. | SEARCH-01, SEARCH-02, SEARCH-03, SEARCH-05 |
| SEARCH-07 | Use personnel, task, department, and time metadata | A query fixture referring to a person, task, department, or time can match and score records using the corresponding stored metadata, including a meeting with unavailable source content. | SEARCH-06, SOURCE-03 |
| SEARCH-08 | Retrieve historical evidence and current task information | A permitted task query can retrieve linked meeting-summary history and task current-state/overview information, plus relevant indexed schedules. Restricted source meetings remain excluded even when the task itself is accessible. | TASK-06, SEARCH-04, SEARCH-05, ACCESS-09, ACCESS-10 |
| SEARCH-09 | Build LLM context from permitted retrieval and agent history | The context builder combines the prompt, permitted retrieved records and metadata, and the user's agent conversation history. It does not insert restricted source records. | SEARCH-08, APP-04 |
| SEARCH-10 | Return no summary content before summaries exist | With no stored meeting summaries, summary retrieval returns an empty result rather than assuming or fabricating existing organizational memory. | SEARCH-05 |

#### 12. Google Calendar availability and heat map

Source: E-C, Availability heat map and Google Calendar.

| ID | Feature | Unit-test pass condition | Dependencies |
| --- | --- | --- | --- |
| AVAIL-01 | Connect Google Calendar through member authorization | A member's successful Google Calendar authorization is retained for backend schedule synchronization. | ORG-01 |
| AVAIL-02 | Synchronize schedules daily at midnight | A controlled scheduler reaching the daily midnight trigger calls the Google Calendar substitute and updates participating members' stored schedules. | AVAIL-01 |
| AVAIL-03 | Refresh schedules manually | Selecting the update action triggers backend retrieval of the latest Google Calendar schedule data and replaces the displayed synchronization result with that data. | AVAIL-01 |
| AVAIL-04 | Build a heat map from synchronized schedules | A defined schedule fixture produces the expected availability display data on the separate heat-map page. | AVAIL-02, AVAIL-03 |
| AVAIL-05 | Filter the heat map by departments and selected members | Department and individual filters return the matching eligible schedule set without expanding the viewer's allowed scope. | AVAIL-04, AVAIL-06 |
| AVAIL-06 | Enforce availability-viewing roles | Executives can view participating members throughout their organization; department leaders can view participating members of their departments; ordinary members cannot access the heat-map page or its schedule data. | ORG-08, ORG-09, ORG-10 |
| AVAIL-07 | Exclude members who opt out | A member can turn availability sharing off at any time. Their schedule is excluded from subsequent heat-map results, including executive and department-leader views. | AVAIL-04, AVAIL-06 |

#### 13. Explicit exclusion checks

These checks preserve every ruled-out option from E-C. They reference feature tests rather than adding duplicate implementation features.

| ID | Ruled-out behavior | Required negative assertion | Related features |
| --- | --- | --- | --- |
| EX-01 | Other meeting platforms, external communication integrations, and external chat history | The current design does not ingest non-Zoom platform meetings, implement GroupMe or Discord integration, or add external chat histories to agent context. Supported manual minutes/transcript uploads remain available. | ZOOM-02, SOURCE-02, SOURCE-04, APP-04, SEARCH-09 |
| EX-02 | Inferring organization routing from Zoom account or memberships | A notification does not create organization associations from the connected user's memberships; only explicit meeting associations route content. | ZOOM-03 |
| EX-03 | Treating a meeting link as transcript authorization | A link alone does not enable transcript retrieval without the required Zoom authorization. | MEET-07, MEET-09 |
| EX-04 | Giving a later automated Zoom transcript precedence over an upload | A stored uploaded transcript is not overwritten or reprocessed by a later automated duplicate for the same meeting UUID. | ZOOM-06 |
| EX-05 | Treating retrieval errors as substantive meeting content | A source-error entry produces no substantive summary or extracted task from its error message. | SOURCE-10 |
| EX-06 | Using approval to bypass permissions | Approved agent creation/cancellation or another confirmed action cannot proceed when the actor lacks the required permission. | MEET-10, MEET-12, ACCESS-11, ACCESS-17 |
| EX-07 | Implementing Everyone / Department / None levels | Authorization uses grants, blocks, and mandatory role visibility, not the retired three-level scheme. | ACCESS-03 through ACCESS-13 |
| EX-08 | Restricting task history by access-start date | A current task grant does not hide older task versions merely because they predate authorization. | ACCESS-10 |
| EX-09 | Live access relationships to private groups | Changing private group membership does not automatically change grants previously issued from the group selection. | GROUP-04, GROUP-05 |
| EX-10 | Revoking inherited task grants when meeting access is removed | Meeting-access removal does not delete the task's previously inherited access. | ACCESS-20 |
| EX-11 | Permanently preserving denial against a later regrant | Later meeting inheritance can restore task access and clear the corresponding block. | ACCESS-19 |
| EX-12 | Removing assignments solely because department access is lost | Department departure does not remove the assignment; the assignee retains task access through assignment. Organization departure and explicit task blocking retain their separate cleanup rules. | ACCESS-08, ACCESS-14, ACCESS-21, ACCESS-22 |
| EX-13 | Removing access with assignment, or restoring assignment with access | Removing assignment does not revoke access; regranting access does not recreate assignment. | ACCESS-15, ACCESS-16 |
| EX-14 | Bypassing access-management authority through assignment | Assignment requests outside the actor's subordinate scope do not create assignments or grants. | ACCESS-17 |
| EX-15 | Removing every organization's grants on departure from one | Departure from A does not delete grants issued by B. | ACCESS-22 |
| EX-16 | Blocks that apply across all organizations | A block issued by A does not remove access granted by B. | ACCESS-13, ACCESS-25 |
| EX-17 | Keeping a shared assignment after a block | After A blocks a member of both organizations, the shared assignment is removed. | ACCESS-25 |
| EX-18 | Flag-and-wait for conflicts with manual edits | Newer evidence that conflicts with a manual edit is applied without waiting for human clarification. | TASK-11, TASK-15 |
| EX-19 | Features that improve how meetings are run | No agenda drafting or meeting-conduct feature exists. | NOTIFY-02, NOTIFY-03 |

#### 14. MVP capability coverage

| Success criterion from E-C | Feature coverage |
| --- | --- |
| Mobile access to backend AI, streamed answers, and organizational records | APP-01 through APP-06 |
| Registered Zoom content or uploaded minutes/transcripts become structured summaries and correctly linked tasks | MEET-06 through MEET-09; ZOOM-01 through ZOOM-06; SOURCE-02, SOURCE-04 through SOURCE-07; TASK-03 through TASK-06 |
| Retrieve decisions, ownership, current status, overview, and full permitted task history | ACCESS-09, ACCESS-10; TASK-01, TASK-06, TASK-07; SEARCH-01 through SEARCH-10 |
| Automatic clear assignments and updates; unresolved cases and errors reported | TASK-05, TASK-11 through TASK-16; SOURCE-03, SOURCE-08 through SOURCE-10 |
| Ignore automated duplicates and retain task revisions for undo | ZOOM-05, ZOOM-06; TASK-07, TASK-09 |
| Manage meetings and tasks within authority, with approval for agent Zoom actions | ACCESS-11 through ACCESS-23; MEET-01 through MEET-12; TASK-02, TASK-08, TASK-10 |
| Due-date reminders, meeting-change notifications, weekly digest, and availability-assisted scheduling | REMIND-01, REMIND-02; NOTIFY-01 through NOTIFY-03; AVAIL-01 through AVAIL-07 |
| Correct direct-view and agent-retrieval permissions | ORG-01 through ORG-13; ACCESS-01 through ACCESS-24; GROUP-01 through GROUP-06; SEARCH-05, SEARCH-08, SEARCH-09 |
| Shared-task consistency and organization-specific tracking | SHARE-01 through SHARE-06; ACCESS-01, ACCESS-22, ACCESS-23 |
| Protected private groups, restricted content, and availability opt-outs | GROUP-02; ACCESS-09, ACCESS-24; SEARCH-05, SEARCH-09; AVAIL-06, AVAIL-07 |

---

---

### Exhibit E-E: Top 3 Base Scopes

**How these were produced.** Nine Story Arcs were extracted from Exhibits E-A to E-D. Each arc is weighted by the E-A pain point it serves (100 is the top rank; tied pain points share a weight). Each arc lists the smallest set of *Rigorous Features* it needs: parts that need cross-session state, outside services, or database joins, not ordinary screens or create/read/update/delete. A script scores each arc as **weight ÷ (1 + |features − T|)**, where **T = 4** is the target number of rigorous features. T = 4 was chosen because the stack combines a mobile client, a backend agent, a database, and several outside services (Zoom, Google Calendar, push). The three highest scores are the base scopes. Sign-in is a standard supporting step and is not counted, as the assignment instructs.

**Tie rule.** Ties in score are broken by the order the arcs are listed. The arcs are listed in order of evidence strength (the order of Exhibit E-B), so the better-supported arc wins a tie. This replaces an earlier input order that was arbitrary.

**Version history.** This is the third version. An architect-role reviewer (Exhibit G-D) examined each earlier version.
- *Version 1 to 2:* added `zoom_oauth` to Arcs D and F (a transcript cannot be fetched without the host's permission) and `scheduler_cron` to Arcs A and C; reworded Arc F to need no attendance node and Arc B to be a change made in the app; corrected the count of weight-100 arcs.
- *Version 2 to 3:* the second review found Arc C inconsistent with this exhibit's own note that it rests on Zoom transcripts. Added `zoom_webhook_ingestion`, `zoom_oauth` and `rbac_access_filtering` to Arc C, and removed `task_versioning` from C (reminders need only a due date). Renamed Arc F "Meeting Summary For Any Member". Applied the evidence-order tie rule above. Arc C fell out of the top three.
- *Not changed, and why:* several nodes bundle more than one job (Zoom ingestion, push, access filtering). They stay single nodes so counts remain comparable; this understates effort. Supporting steps (sign-in, background processing and retries, a human check on extracted tasks, consent for recorded meetings, language-model limits) are recorded as limits, not counted as rigorous features. Earlier versions are kept in the project archive.

**The rigorous features, in plain words.**

| Feature name | What it is |
| --- | --- |
| `push_notifications` | Sending phone notifications through an outside push service |
| `rbac_access_filtering` | Checking each person's role and grants on every request so they see only what they may see, and deciding who is told |
| `zoom_oauth` | Letting a member connect their Zoom account and calling Zoom on their behalf (fetching transcripts, cancelling meetings) |
| `zoom_webhook_ingestion` | Receiving Zoom's "transcript ready" signal, ignoring duplicates, and starting processing |
| `llm_task_extraction` | Using a language model to find tasks, decisions and people in meeting text and match them to member and task records |
| `task_versioning` | Saving every task change as a new timestamped version, with undo |
| `pgvector_hybrid_search` | Searching stored summaries and tasks by meaning, keywords, and details, after access filtering |
| `llm_agent_streaming` | A backend agent that calls the language model and streams its answer to the phone |
| `scheduler_cron` | Jobs that run on a schedule, such as daily reminders or pre-meeting notices |
| `google_calendar_sync` | Letting a member connect Google Calendar and syncing their availability |

**All nine arcs and their scores (T = 4), in tie-break order.**

| Arc | Weight | Rigorous features | Count | Score |
| --- | --- | --- | --- | --- |
| A: Meeting Notice Before It Starts | 100 | push_notifications, rbac_access_filtering, scheduler_cron | 3 | 50.0 |
| D: Meeting To Task List | 100 | zoom_webhook_ingestion, zoom_oauth, llm_task_extraction, task_versioning, rbac_access_filtering | 5 | 50.0 |
| C: Delegated Work Follow-Through | 70 | zoom_webhook_ingestion, zoom_oauth, llm_task_extraction, rbac_access_filtering, push_notifications, scheduler_cron | 6 | 23.3 |
| F: Meeting Summary For Any Member | 100 | zoom_webhook_ingestion, zoom_oauth, llm_task_extraction, rbac_access_filtering | 4 | 100.0 |
| E: Decision Detail Lookup | 50 | pgvector_hybrid_search, rbac_access_filtering, llm_agent_streaming | 3 | 25.0 |
| G: Shared Meeting Schedule | 100 | zoom_oauth, rbac_access_filtering | 2 | 33.3 |
| H: Task Due-Date Reminders | 100 | scheduler_cron, push_notifications | 2 | 33.3 |
| B: Cancelled Event Alert | 100 | zoom_oauth, push_notifications, rbac_access_filtering | 3 | 50.0 |
| I: Availability Heat Map Scheduling | 75 | google_calendar_sync, scheduler_cron, rbac_access_filtering | 3 | 37.5 |

#### The Top 3 Base Scopes (script output)

1. **Arc F: Meeting Summary For Any Member.** Score 100.0 (weight 100, 4 nodes). Features: `zoom_oauth`, `zoom_webhook_ingestion`, `llm_task_extraction`, `rbac_access_filtering`. *Journey:* a meeting's transcript arrives, the language model turns it into a summary of decisions, and any member allowed to see the meeting, including one who missed it, reads it. Serves the E-B summaries feature and the missed-meeting pain point (`V2`), through a Partial link. *Pivotal node:* `llm_task_extraction` (a manual upload could replace the Zoom nodes but nothing replaces the model); `zoom_oauth` is the riskiest outside gate.
2. **Arc A: Meeting Notice Before It Starts.** Score 50.0 (weight 100, 3 nodes). Features: `push_notifications`, `scheduler_cron`, `rbac_access_filtering`. *Journey:* members who may see an upcoming meeting get a notice before it starts. Matches E-B's top feature (meeting notices, the only Direct link to `V2`), without chat-app delivery or the meeting's stated purpose. *Pivotal node:* `scheduler_cron`, which fires the notice. Meeting times come from meetings entered in the app.
3. **Arc D: Meeting To Task List.** Score 50.0 (weight 100, 5 nodes). Features: `zoom_webhook_ingestion`, `zoom_oauth`, `llm_task_extraction`, `task_versioning`, `rbac_access_filtering`. *Journey:* a transcript arrives, tasks and owners are found and saved with history and undo, and members see the tasks they may see. Serves E-B's task list through Partial links to `V2` and `V4`. *Pivotal node:* `llm_task_extraction`, with `zoom_oauth` the riskiest gate.

**Three-way tie at 50.0.** Arcs A, D and B all score 50.0. By the evidence-order tie rule, A and D take the places and **Arc B (Cancelled Event Alert) is the alternate**; E-B finds no feature that acts on its pain point (`V3`). Arc C (23.3) is out of the top three.

#### Honest limits of this scoring

- **Weights are flat.** Six of nine arcs have weight 100, because E-A ranks the missed meeting (`V2`) and the cancelled event (`V3`) tied for first and most E-B features link to `V2` only. Scores mostly reflect how close an arc's feature count is to T, not how strongly the evidence supports the arc.
- **The score rewards landing on 4.** An arc that truly needed 6 features scores lower than one that needed 4 even if it serves the same need. The top three changed twice when nodes were corrected, so the selection is **not stable**; treat it as provisional.
- **Counts are minimums.** Reviewers estimated realistic counts at 1.5 to 2 times those listed. `rbac_access_filtering` appears in most arcs and is a different amount of work in a simple notice than in a search over restricted summaries.
- **The three bases are not independent.** Arc F sits inside Arc D (D = F plus `task_versioning`). Together with Arc A, the union of nodes is 7: `zoom_oauth`, `zoom_webhook_ingestion`, `llm_task_extraction`, `rbac_access_filtering`, `task_versioning`, `push_notifications`, `scheduler_cron`. That is most of the product, not three small scopes.
- **Evidence is thin.** Most links to the top pain points are Partial (see E-B), and the evidence is three form responses and one partly joking row. Arcs F and D rest on Zoom transcripts, and no respondent mentioned Zoom or reading minutes often (E-A, E-B, G-C).
- **Data sources.** Arc A takes meeting times from meetings entered in the app, so it misses meetings changed inside Zoom. Zoom's permission to fetch a transcript depends on the host's plan and settings.
- **Not counted:** sign-in, background processing and retries, a human check on extracted tasks, consent for recorded meetings, and language-model cost and length limits.

---

---

### Exhibit G-D: Critique of Exhibit E-E

#### Round 1 (on the first version of E-E)

*Produced by Goldfish 4 (a fresh, isolated session acting as a senior systems architect, given only E-E). It noted that E-E never separates a "Pivotal Node" from a plain Rigorous Feature, and that every score matched the formula.*

**Verdicts on listed nodes.** Arc D: `zoom_webhook_ingestion`, `llm_task_extraction` and `rbac_access_filtering` are each several jobs in one (for example, ingestion bundles a public address Zoom can call, fetching the transcript with the host's permission, duplicate and late-delivery handling, and mapping events to a meeting record; extraction bundles finding tasks and matching names and tasks to records); `task_versioning` is Rigorous but light. Arc B: `zoom_oauth` is Rigorous but the arc never says how a cancellation is detected; `push_notifications` is several jobs in one; `rbac_access_filtering` is used for a different purpose (who to tell). Arc F: `llm_task_extraction` is the wrong node for a summary of decisions; the other two as in D.

**Missed nodes or dependencies.** Sign-in and member identity (all three arcs); Zoom permission to fetch transcripts (D, F did not list `zoom_oauth`); Zoom plan and recording settings (free accounts or in-person meetings leave nothing to ingest); detecting a cancelled or changed event (B); working out recipients and avoiding duplicate alerts (B); fallback when push is off (B); attendance, who was absent (F); a decision-summary job (F); delivering the summary to the absentee (F); background processing and retries (D, F); language-model provider limits and cost (D, F); a human check on extracted tasks (D); consent and privacy for recorded meetings (D, F); and `scheduler_cron` missing from Arcs A and C, which affects the ranking.

**Other problems.**
1. (Substantial) Node counts are too low: realistic counts are roughly D 7 to 9, B 5 to 6 (or 3 to 4 if the app owns the events), F 6 to 7, so D would score about 17 to 25 instead of 100.
2. (Substantial) The scoring rewards landing on exactly 4, not value; the stated reason for T = 4 does not explain why 5 or 6 should be penalized.
3. (Substantial) The top three would change with fixes: adding `scheduler_cron` makes Arc A 3 nodes (score 50.0) and Arc C 4 nodes (score 70.0, beating B and F).
4. (Substantial) The Top 3 is weaker than it looks: Arc D contains Arc F, and Arc B has no E-B feature behind it and its tie with F was broken by input order.
5. (Substantial) "Arc F adds nothing once Arc D is built" is not true: F needs attendance matching, a decision summary and delivery to the absentee.
6. (Substantial) Pivotal versus Rigorous is not addressed: no node is marked as the one an arc cannot finish without.
7. (Minor) The limits section says five arcs have weight 100; the table shows six.
8. (Minor) Arc B's title says cancelled while its journey says changed or cancelled.
9. (Minor) "Serves ... through Partial links" should appear as a note on the score.
10. (Minor) The plain-words table hides the dependency chain (fetching a transcript implies Zoom access).

**What is solid.** Scores are computed correctly from the formula; the exhibit states its limits openly; the nodes themselves are legitimate (outside services, database matching, saved state) and the problems are bundling and omission; naming the tie-break rule is honest; Arc D is a coherent end-to-end story.

**Overall verdict: Substantial.** Realistic counts are roughly double the listed ones, D no longer scores 100, and adding the missing scheduler to Arcs A and C reorders the top three.

**Adjustment made.** E-E was revised and the script re-run (see E-E, second version): `zoom_oauth` added to D and F; `scheduler_cron` added to A and C; F reworded to need no attendance node; B reworded as a change made in the app; the weight-100 count corrected to six. Bundling, supporting steps (sign-in, background processing, human review, consent, model limits) and the "realistic count" warning were recorded as limits instead of added as nodes. A second independent review of the revised E-E is appended below.

#### Round 2 (on the second version of E-E)

*Produced by a new Goldfish 4 session (senior systems architect, given only the second version of E-E). Arithmetic and ranking were correct. It named a pivotal node for each arc, which the exhibit had not done.*

**Pivotal nodes.** Arc F: `llm_task_extraction` (`zoom_oauth` is the riskiest outside gate). Arc C: `llm_task_extraction` (`scheduler_cron` is what reminders cannot do without). Arc A: `scheduler_cron`.

**Node verdicts.** Arc F: all four nodes kept; `llm_task_extraction` is oversized for a summary (the matching to member and task records belongs to the task arcs); `rbac_access_filtering` is borderline rigorous (a plain "may this member see this meeting" check). Arc C: `task_versioning` is doubtful (a reminder needs only a due date). Arc A: `rbac_access_filtering` is borderline (it decides who is told).

**Missed nodes or dependencies.** Arc C had no meeting-text source (neither Zoom node) although E-E said it rests on Zoom transcripts, and no `rbac_access_filtering`. Arc A has no stated source of meeting times and must re-time or cancel pending notices when a meeting moves. Push is two outside dependencies (Apple and Google). Hidden Zoom work: verifying the signal, storing and refreshing tokens, plan and recording settings, matching speakers to members. Arc F depends on the host having connected Zoom.

**Other problems.**
1. (Substantial) The top three do not survive correcting Arc C: with the Zoom nodes and access filtering it scores 17.5 (7 nodes) or 23.3 (6 nodes), below the three-way tie at 50.0.
2. (Substantial) T = 4 counts components of the stack, not rigorous features per journey; with true counts of about 6 to 8, the formula rewards the most undercounted arcs.
3. (Substantial) The three-way tie was resolved two inconsistent ways: input order, then prose calling D the natural alternate. One stated, non-arbitrary rule was needed.
4. (Substantial) The Top 3 is not three independent scopes: F is inside D, and the union with A is 7 distinct nodes.
5. (Substantial) Weights carry almost no information (six of nine are 100), so a top three should not look this precise.
6. (Minor) `rbac_access_filtering` is one node in six arcs but different work in each.
7. (Minor) Arc F's journey said the model "turns it into decisions and tasks" although it delivers only a summary.
8. (Minor) "Absentee" in Arc F's title no longer matched the design, which never identifies absentees.

**What is solid.** Correct arithmetic, recording rather than counting supporting steps, the earlier four corrections, and the exhibit's own admissions that counts are minimums, D contains F, and the choice is unstable.

**Overall verdict: Substantial.**

**Adjustment made (third version of E-E).** Added `zoom_webhook_ingestion`, `zoom_oauth` and `rbac_access_filtering` to Arc C and removed `task_versioning` from it (score 23.3, out of the top three). Renamed Arc F "Meeting Summary For Any Member". Replaced the arbitrary tie-break with a stated rule (arcs listed in order of evidence strength). Named pivotal nodes. Stated that the three bases are not independent and the union is 7 nodes. Result: Top 3 is F, A and D, with B as the alternate. **The third version was not reviewed again;** the review loop stopped here and the exhibit says its selection is provisional.

---

---

### Exhibit E-F: Stretch Goal 1 for each Base Scope

For each base scope in Exhibit E-E, the script picks the other arc with the best leverage: its weight divided by the number of *new* rigorous features it would add (plus 0.1 so that zero new features does not divide by zero). The other two base scopes are in the candidate pool, as the assignment specifies. Ties follow the evidence-order tie rule in E-E. All arcs and node meanings are in Exhibit E-E. This is the third version, run on the corrected arcs.

| Base scope | Stretch Goal 1 | Net-new features | What it adds |
| --- | --- | --- | --- |
| Arc F: Meeting Summary For Any Member | **Arc G: Shared Meeting Schedule** | **0** (100% overlap) | One calendar of meetings and their status, reusing the Zoom connection and access filtering. |
| Arc A: Meeting Notice Before It Starts | **Arc H: Task Due-Date Reminders** | **0** (100% overlap) | Daily task reminders, reusing push and the scheduled job. |
| Arc D: Meeting To Task List | **Arc F: Meeting Summary For Any Member** | **0** (100% overlap) | A readable summary of each meeting, built on the same transcript pipeline. |

**Cautions from the architecture and engineering-manager reviews (Exhibits G-D and G-E).**
- **"0 net-new" is not "no new work".** Arc G needs one stored meeting status that other features agree with; it will not see changes made inside Zoom unless a refresh or Zoom signal is added, so G should be limited to meetings created or registered in the app. Arc F on top of Arc D is cheap, but it adds a second output from each transcript and an access question (who may read a summary of a meeting they missed).
- **Arc H on Arc A is the weakest pairing in this table.** Arc A has no task records, no owners and no way to create tasks, so H needs task entry screens and storage built by hand. The script picks it because it adds no new rigorous feature. A safer first stretch goal for Arc A is Arc G (adds only `zoom_oauth`), or building Arc H after Arc D.
- **Arc D then F is the cleanest path:** one source of meeting data, one extraction step, and no notification traffic.
- Pick one base, not three. The bases overlap on access filtering, push, scheduled jobs and the Zoom connection.

---

---

### Exhibit E-G: Stretch Goal 2 for each Base Scope

The script repeats the greedy step after Stretch Goal 1 has been added to the base: for each base, it picks the best remaining arc by weight ÷ (net-new features + 0.1), counting only features not already in the base plus Stretch Goal 1. Ties follow the evidence-order tie rule in E-E. All arcs and node meanings are in Exhibit E-E. This is the third version.

| Base scope | Stretch Goal 1 (from E-F) | Stretch Goal 2 | Net-new features | What it adds |
| --- | --- | --- | --- | --- |
| Arc F: Meeting Summary For Any Member | Arc G | **Arc D: Meeting To Task List** | **1** (`task_versioning`) | Tasks and owners from the same transcripts, saved with history and undo. |
| Arc A: Meeting Notice Before It Starts | Arc H | **Arc G: Shared Meeting Schedule** | **1** (`zoom_oauth`) | A shared calendar of meetings; needs the Zoom connection. Arc B ties with G here; G wins by the tie rule. |
| Arc D: Meeting To Task List | Arc F | **Arc G: Shared Meeting Schedule** | **0** (100% overlap with base + Stretch Goal 1) | A shared calendar of meetings, reusing the Zoom connection and access filtering. |

**Combined build for each base (base plus both stretch goals).**
- Arc F + G + D: 5 rigorous features (`zoom_oauth`, `zoom_webhook_ingestion`, `llm_task_extraction`, `rbac_access_filtering`, `task_versioning`).
- Arc A + H + G: 4 rigorous features (`push_notifications`, `scheduler_cron`, `rbac_access_filtering`, `zoom_oauth`).
- Arc D + F + G: 5 rigorous features (the same five as Arc D).

**Cautions from the reviews (Exhibits G-D and G-E).**
- **Arc F + G + D and Arc D + F + G are nearly the same build**, reached in a different order. Choosing between them is a choice of which to build first, not of different products.
- **Shared pieces need one owner.** Build one access check that every feature calls, one notification step that decides who is told and checks current access and meeting status at send time, and one rule that ignores repeated Zoom signals (including repeated transcripts, which must never create duplicate tasks or overwrite a person's edits).
- **One Zoom connection serves summaries, the schedule and any cancellation.** If a member's login expires or the host never connects, all three stop; show a "connection broken" state instead of failing silently. Cancelling a meeting through Zoom needs broader permission than reading a transcript.
- **Arc A + H + G is the only path with no language-model content**, so it is the weakest on the course's novel-functionality requirement, although it is the smallest.
- **Ranking is by cheapness, not user value.** The greedy rule favors expansions that add zero or one rigorous feature; it does not weigh how much stakeholders need them.
- **Recommended order if only one path is built:** one base, Arc D, then Arc F, then Arc G. This is the path the architecture reviewers rated safest.

---

---

### Exhibit G-E: Critique of Exhibits E-F and E-G

#### Round 1 (on the first versions of E-F and E-G)

*Produced by Goldfish 5 (a fresh, isolated session acting as a lead engineering manager, given only E-E, E-F and E-G). It judged the expansions from the feature lists and stated limits only.*

**Headline.** The exhibits treat "no new feature name" as "no new risk". Every arc touches the same few shared parts: access filtering, push, the Zoom connection, and the transcript pipeline. Adding a second reader of any of them is where things break. The greedy rule asks only what a stretch goal adds to the feature count, not whether it is useful or safe.

**Per-base assessment.**
- **Base D, then F, then A: Medium.** SG1 (F) is Low to Medium: "0 net-new" hides a second output per transcript (a summary), a need to know who attended (nothing in D covers attendance), and a new access question (who may read a summary of a meeting they missed). SG2 (A) is Medium: it adds push to a base with none, and "meeting start time" has no source in D's path; it probably needs a Zoom connection or calendar feed and a timed job, so about 3 real new parts, not 1.
- **Base B, then A, then G: Medium to High**, despite E-G calling it "lowest architectural risk". B needs a way to learn about changes (the list has Zoom calling, not a Zoom signal to us, and no scheduled check), so either B polls Zoom or needs the webhook feature from D and F. A and B send different notices and can collide (starting-soon after cancelled, duplicates). G is High: "0 net-new" is the most misleading claim in the set, because a shared schedule must store and show meeting status to many people, and B's alerts and A's notices must agree with it.
- **Base F, then A, then B: Medium.** A has the same hidden parts as under D. B (SG2) is Medium to High: a "transcript ready" signal is not a "meeting cancelled" signal, and it ties the transcript pipeline to a separate Zoom login problem. F is contained in D, so building F as a base wastes the chance to build D first.

**Cascading failure risks.**
1. Duplicate handling must cover every Zoom signal, not only transcripts. (Substantial)
2. Access filtering has several readers with different questions (may a non-attendee read this summary; who gets this notice; who sees this meeting in the schedule); build one yes/no check every feature calls, and check it again at send time. (Substantial)
3. Notices can leak or go stale between queueing and sending; re-check access and meeting status at send time, and let cancellation take priority over a pending start notice. (Substantial)
4. "0" or "1" net-new features hides real parts (A: start-time source and timed job; B: change signal; G: stored meeting status; F: attendance); re-score with them counted before locking any stretch goal. (Substantial)
5. Meeting data has no single owner; pick one stored record per meeting and say which source wins on conflict. (Substantial)
6. Task history and summaries can disagree after an undo or edit; decide whether a summary is frozen or follows current tasks. (Substantial)
7. One Zoom login serves two jobs, and an expired login silently stops alerts and the schedule for that person; show a reconnect prompt. (Substantial for the B path)
8. Wrong language-model output spreads to more people; keep a visible way to correct it and do not auto-send notices built from model output. (Minor)
9. The B versus F tie at 50.0 was broken only by input order; say so. (Minor)
10. T = 4 and flat weights mean stretch goals are ranked by cheapness, not user value; say so. (Minor)

**Recommended build order.** Build one base, D, since it carries the AI core. (1) Shared foundation first: the access check, a single meeting record, and a rule that ignores repeat signals. (2) D itself. (3) SG1 = F after D is stable, after deciding what "missed the meeting" means and who may read the summary. (4) SG2 = A only after re-scoring with its hidden parts and with a send-time re-check; otherwise drop it. (5) Do not attempt B or G as stretch goals on this path unless the evidence gap in E-E is closed. If the team insists on the B path: settle how change signals arrive, then A, then G last, treating G as a feature with its own storage. Safer second stretch goals than A for D: H (task due-date reminders) and C (delegated work follow-through), which depend on data D already owns.

**What is solid.** The E-E limits are honest and specific; E-F and E-G correctly note that D then F adds little architecture and that A should follow a base that already has push; E-G is candid that the B path has no AI content; the combined-build counts are arithmetically right.

**Overall verdict: Substantial.** The numbers are consistent, but the "0 net-new" claims hide real work, shared pieces have no owner or send-time re-check, and the "lowest risk" label on the B, A, G path is not supported. Recommend D as the single base, F next, and either H or C before A as the second stretch goal, pending a re-score that counts hidden parts.

**Adjustment made after round 1.** E-E, E-F and E-G were regenerated after the architect review (G-D) corrected the arcs, and cautions about hidden work, shared pieces and the single recommended path were added.

#### Round 2 (on the second versions of E-F and E-G)

*Produced by a new Goldfish 5 session (lead engineering manager, given the second versions of E-E, E-F and E-G). Arithmetic and picks reproduced.*

**Two framing points.** Three of six picks were ties that E-G did not say were ties (for example Arc B and Arc D tied at 90.9 after Arc F and Arc G; Arc B and Arc G tied after Arc A and Arc H), settled by input order. Two of three bases (Arc C and Arc A) had no data source: C extracts tasks from meeting text with no Zoom connection or signal; A sends notices about meetings with no way to know about meetings.

**Per base.** Base F: SG1 (G) Medium, because it hides a job to keep meeting status current and Zoom-side changes reach neither G nor B; SG2 (B) High, because it is the first sender of phone notifications, cancelling needs broader Zoom permission, and it sets the status G displays. If D replaced B the risk would be Low to Medium. Base C: SG1 (H) Low with two conditions (read the task as it is when the reminder is sent; never send twice); SG2 (A) High as written, because Base C contains no access filtering although it stores tasks and every old version. Base A: SG1 (H) Medium, because A has no tasks or way to create them; SG2 (B) Medium.

**Cascading failure risks.** (1) Substantial: the access rule is not defined once, and for Base C it does not exist; (2) Substantial: one Zoom connection serves summaries, the schedule and cancellations, so one broken login breaks three things; (3) Substantial: "meeting status" has two writers and a missing source; (4) Substantial: notices from several features share one sender and a collision starts earlier than E-G said; (5) Substantial for C and D: re-reading a transcript can duplicate or overwrite tasks; (6) Minor: reminders and task history can disagree after an undo; (7) Substantial: Bases C and A have no stated data source; (8) Minor to Substantial: task creation without AI is real work; (9) Substantial: greedy tie-breaking hides safer options (D for F's second step, G for A's second step); (10) Minor: the same extraction feeds more than one feature.

**Recommended order.** Before any stretch goal: write the three access rules and one check, build one notification step with duplicate protection, request the full Zoom permissions at once and show broken connections. Then Base F: F, then D, then G only with a plan for Zoom-side status, B last. Safest single path: F then D.

**What is solid.** Arithmetic and combined counts; "0 net-new is not no new work"; the "one owner" and send-time re-check cautions; admitting the weakest path on novelty and that ranking is by cheapness; "pick one base, not three".

**Overall verdict: Substantial.** Some picks were ties or lacked data sources, and the cautions were placed too late.

**Adjustment made (third versions of E-F and E-G).** After the arcs were corrected and the tie rule stated, the script was re-run: bases F, A and D; stretch goals G and D for F, H and G for A, F and G for D. E-F and E-G state the hidden work, name Arc H on Arc A as the weakest pairing, name D then F as the cleanest path, and note the shared Zoom connection, status, notification and duplicate-handling risks. **The third versions were not reviewed again;** the loop stopped there.

---

### Exhibit E-DA: UX Interactions Specification (iOS)

**Team:** Ingenious · **App name (prototype):** Ingenious Meetings · **Version:** 9 (after Goldfish 1 round 6, Goldfish 2 round 3 and Goldfish 3 rounds 1 and 2) · **Platform:** iPhone, portrait, current iOS and the previous major version, Apple Human Interface Guidelines · **Look and feel:** neutral system look

---

#### 1. What this document is

This is the plain-text specification of the app's screens and how people move between them. It says what each screen is for, what is on it, what happens at each tap, how the screen changes when something goes wrong, and how the prototype behaves so it can be tested. It contains no code and no finished artwork. Simple Mermaid diagrams show the main flows.

**What the app does.** A student organization registers its Zoom meetings. When a meeting ends, the service behind the app reads the transcript and produces a plain-language summary and a list of tasks with the people responsible. Executives see everything. Ordinary members see only what has been opened to everyone. Members ask questions in everyday language and get answers that cite the tasks they came from, or are told plainly that the records do not say.

**Sources.** The Project Proposal deck (value proposition on slides 6 to 8, functionality on slides 9 to 11), the StoryMap's sixteen cards (SM-01 to SM-16), and the platform and look-and-feel choices above. Citations to slides and cards in the rationale lines explain why a screen exists; they are not needed to build it.

---

#### 2. Scope: what is designed and what is left out

| StoryMap card | What the person does in the app |
| --- | --- |
| SM-01 Zoom account connection | Must connect Zoom before using the app; checks or reconnects it later |
| SM-02 Meeting registration and organization routing | Registers a Zoom meeting for their organization |
| SM-03, SM-04 Notice intake, transcript storage | Sees whether a meeting is waiting, processing, ready, or has a problem |
| SM-05 Structured summary and task chunks | Reads the meeting summary, the tasks it produced and a short processing report |
| SM-06 Role-based visibility | Sees only what their role allows; executives see an "Executives only" label |
| SM-07 Resilient processing and recovery | Sees what went wrong with a meeting, is told about it, and asks for another try |
| SM-08 Cross-meeting task matching | Sees that a meeting updated an existing task or created a new one |
| SM-09 Executive controls and assignment rules | Changes visibility, assigns people, edits who is an executive |
| SM-10 Task tracking with dated versions | Reads a task's current state and its dated history |
| SM-11, SM-12 Embedding and search | No screen of their own; used by the Ask screen |
| SM-13 Grounded answering | Asks a question and reads a cited answer |
| SM-14 Conversation history (Stretch) | Asks follow-ups in a saved conversation |
| SM-15 Current-task enrichment (Stretch) | An answer shows the task's current state |
| SM-16 Leadership transfer and member removal (Stretch) | Leader hands over leadership; an executive removes a member; a member leaves |

**Left out on purpose.** Account sign-up, sign-in and password reset (a demo user replaces them); creating or choosing an organization (one organization is active); adding people to an organization; bug reporting; reviews and feedback; payments and subscriptions; push notifications and reminders; creating events, a calendar view and calendar integration (the StoryMap excludes calendar sync and meeting creation); availability heat maps; chat-app integrations; points systems and third-party event trackers; editing summaries, uploading files and organizing files; iPad and landscape; editing a task's state, due date or to-dos by hand (tasks reflect what was said in meetings; the only manual change is who is assigned); security, scale and reliability hardening beyond the visible behavior described here. The StoryMap also excludes manual transcript upload and a full membership-management interface.

**Stretch-only behavior** (not part of the baseline build): Conversations and Start over on Ask, follow-up questions, the "Right now" line in answers (SM-14, SM-15); Transfer leadership, Remove from organization, Leave, and the Remove option for non-leader executives (SM-16); swipe to delete a conversation.

---

#### 3. Rules that apply to every screen

1. **Structure.** A bottom tab bar with four tabs. Each tab holds its own navigation stack. Tab root screens use a large title that shrinks when the list scrolls; pushed detail screens use a small inline title that names the kind of screen ("Meeting", "Task", "Source", "History", "People", "Processing details", "Zoom connection") and show the item's full name as the first line of content, so a long name never competes with the Back label. Creating or deciding something opens a sheet from the bottom with Cancel at top left and the confirming action at top right. A sheet may hold its own navigation stack.
2. **Navigation.** A detail screen is pushed onto the stack of the tab the person is in. **The app never switches tabs by itself.** Back returns to the previous screen of the same tab; tapping the selected tab icon returns to its root. A person may move from a task to a meeting to a task without limit; Back retraces the steps. The Zoom connection screen (SCR-16) can be pushed from the Meetings banner, from the Organization tab, from Processing details, or inside the Register sheet.
3. **Controls.** Standard system controls: lists, disclosure groups, segmented controls (short labels), text fields, buttons, alerts, action sheets and sheets. A row that pushes a screen shows a right-pointing chevron, with its current value on the right where it has one; an action row that pushes a screen (Connect Zoom, Reconnect Zoom) has a blue title and a chevron. A row that expands in place shows a down chevron that turns up when it is open. **A row that opens a sheet or performs an action has a blue title, no chevron, and its current value on the right in gray.** **Custom parts** are built from these and are described once here: a **tag** is a small rounded rectangle with Footnote text in the primary label color on a light gray fill (New, Updated, Just registered, For you, Current); the tag **Executives only** also carries its symbol; a **banner row** is the first row of a list with a light orange fill, an orange warning symbol and primary-color text; a **card** is a rounded rectangle with the system secondary background; the **input bar** is a standard text field with an **Ask** button docked above the tab bar. Fills use system colors that adapt to dark mode.
4. **Touch.** Every tappable thing is at least 44 by 44 points.
5. **Type and color.** System font with Dynamic Type; rows grow taller and wrap instead of truncating (inline titles truncate at the end); system colors. **Blue appears only on things that can be tapped.** Status is never shown by color alone: each status has a word and a symbol, and VoiceOver reads the status word first. Secondary text uses the system secondary label color or darker, at Footnote size or larger. A disabled button keeps secondary-label text with a thin outline, so the reason beside it is still tied to it; a disabled text button in a navigation bar (Register, Save) is just secondary-label text, as on the system. System controls keep their system colors (a switch is green when on).
6. **Light mode first.** Dark mode follows the system but is not tested.
7. **Language.** Plain English. No code names, no error numbers, no words such as "job", "chunk", "embedding" or "version". People are shown by name, tasks and meetings by title. Names inside messages are filled in from the data; the examples in this document use the demo people.
8. **Empty, loading and error states.** Every list and every screen that loads data has an empty state, a loading state (system spinner) and an error state ("Couldn't load this." with **Try again**, which reloads). Empty and error states use one pattern, the same as Not found: a centered symbol, one sentence, and where it helps one blue button. Where a Save, Register or Ask button already exists, it is the retry and no second button appears. The one exception is an Ask answer card, which carries its own **Try again** because the input bar may already hold a new question.
9. **Refreshing.** Every list and detail screen supports pull to refresh. While a screen shows a meeting that is Waiting or Processing the app re-checks every 10 seconds; while Ask is Working it re-checks every 2 seconds. It stops when the status is final or the screen is closed.
10. **Confirmation and saving.** Changes to who can see something and to someone's role show a consequence line and are confirmed by **Save**. Removing a person and handing over leadership ask once in an alert whose title names the person and whose button is a specific verb. Assigning and unassigning ask nothing. On success every sheet closes and the screen behind it already shows the new value; there is no extra message. The one exception is **Register a meeting** opened from the Organization tab, where the new row is on another tab: that screen shows the plain, non-tappable line "Registered. It is in your Meetings list." at the top until the person leaves the tab. **On failure the sheet stays open and a red line appears directly under the navigation bar, above the sheet's content; it stays until the person taps the button again, closes the sheet or taps its own Dismiss.** On a full screen the same red line appears under the navigation bar with a **Dismiss** button. A message about one field appears under that field.
11. **Unsaved changes.** On any sheet with unsaved changes, Cancel or swiping down shows an action sheet with **Discard Changes** (red) and **Keep Editing**.
12. **Absent or disabled.** If the person has no right to an action at all, the control is **absent**, so the screen does not reveal what others can do. If the person has the right but a rule blocks the action now, or blocks one specific item, it is shown **disabled with a one-line reason**.
13. **Hidden means absent, and one rule for origins.** A member never sees a lock, a count of hidden items, or a message that something was hidden. The title, people and summary of a meeting are shown only to people who may see that meeting. Wherever a task's information comes from a meeting the person may not see (History, Where this came from, a Source) the app shows only "Update on Oct 14" in the primary label color without a chevron, with no title, no link and no word "meeting". **The text recorded about a task (its state, overview, to-dos, people, and the passage in a Source) belongs to the task and is shown to anyone who may see the task, even when it came from an executives-only meeting.** This is intended. Counts and lists on a screen include only items the person may see. If a person opens something that has become unavailable to them (for example after a role change, from a list loaded earlier) they see **Not found** (SCR-17).
14. **Status words, symbols and colors.** Red marks problems, overdue and destructive actions (Leave, Remove, Transfer, and Restore in the demo reset alert). Orange appears only as the banner fill and on the warning symbol (also used on the Zoom connection row). Everything else is gray or the primary label color.

| Thing | Word | Symbol (SF Symbols) | Color |
| --- | --- | --- | --- |
| Meeting | Waiting for transcript | clock | Gray |
| Meeting | Processing | arrow.triangle.2.circlepath | Gray |
| Meeting | Ready | checkmark.circle | Gray |
| Meeting | Problem | exclamationmark.triangle | Red |
| Task | Open | circle | Gray |
| Task | In progress | circle.lefthalf.filled | Gray |
| Task | Done | checkmark.circle.fill | Gray |
| Visibility | Executives only | person.2.badge.key | Gray |
| Tabs | Meetings, Tasks, Ask, Organization | calendar, checklist, bubble.left.and.bubble.right, building.2 | |

15. **Text sizes and rows.** Row titles use the system Body style in semibold; secondary lines use Footnote; status uses Subheadline with its symbol. A list row has at most three lines at the default text size (an Updated task in a Ready meeting adds its "Changed:" line as a fourth) and is at least 60 points tall; at larger text sizes the same three parts simply wrap and the row grows.
16. **Tab badges.** The **Meetings** tab shows a number badge for the Problem meetings the person registered (for executives, all Problem meetings); it goes away when the problem is fixed, not when the meeting is viewed. The **Tasks** tab shows a number badge for tasks newly assigned to the person since they last opened the Tasks tab; those rows carry the tag **For you** until the row is opened; the badge clears when the Tasks tab is opened, even if a row still carries the tag.
17. **Recovery actions for a failed meeting.** What a person can do depends on who they are and why it failed (the table follows).

| Why it failed | Registrant | Executive who did not register it | Anyone else |
| --- | --- | --- | --- |
| Not the lost-Zoom case | **Process again** | **Process again** | Reason only |
| Zoom access was lost | **Reconnect Zoom** (no Process again) | **Process again**, disabled, with "Waiting for Jordan Lee to reconnect Zoom." | Reason only: "Zoom access was lost. Jordan Lee needs to reconnect Zoom." | These badges are the app's only notifications.

---

#### 4. People and roles

| Role | Who | What changes in the app |
| --- | --- | --- |
| **Member** | An ordinary member | Sees only everyone-visible meetings and tasks. No visibility, assignment or role controls. |
| **Executive** | A member the leader has made an executive | Sees everything. Changes visibility, assigns and unassigns people, registers executives-only meetings. (Stretch) removes ordinary members. |
| **Leader** | The one executive who founded the organization | Everything an executive can do, plus edits who is an executive and (Stretch) hands over leadership. |

---

#### 5. The prototype: demo users, data and scripted behavior

##### 5.1 Demo users and controls

The app opens on **Welcome** (SCR-01), a list of three prepared demo users who can sign in; a fourth person, Priya Nair, appears only in lists and as an assignee. All belong to **Demo Student Club**. "Today" in the demo is the fixed date Oct 16, not the device clock. Roles shown in the list are the current roles. At the bottom of the Organization tab (SCR-13) a **Demo only** section holds these rows:

- **Switch user.** Returns to Welcome. It **keeps** all data changes, but clears the Ask thread, the All/My choice, every navigation stack and the selected tab, so a tester can compare what two roles see without one person's screens leaking to the next.
- **Zoom link state.** A row with the current value that opens a list: Connected / Needs reconnecting / Not connected. It applies to the signed-in person. Needs reconnecting shows the banner at once. Not connected makes registering fail with "Zoom isn't connected." at once, and shows the Connect Zoom gate (SCR-18) at the next sign-in.
- **Next question fails** and **Next Process again fails.** Switches that make the next Ask question, or the next Process again, fail once so the error states can be tested.
- **Reset demo data.** Asks "Restore the demo data?" with **Restore** and **Cancel**; then restores the starting data, restarts the scripted timers, sets every Zoom link to Connected, and returns to Welcome.

Every Zoom link starts Connected, so no one sees the banner or the gate at first launch. "Zoom access was lost" is the recorded reason for the Volunteer social meeting; its registrant can still tap **Reconnect Zoom**, which re-confirms the link and processes the meeting again. The system web sign-in sheet that Zoom would show is replaced in the demo by a stand-in sheet (SCR-20) with **Allow** and **Cancel**, so both outcomes can be tested. Dates show month and day; the demo year is not displayed.

| Person | Role | Signs in |
| --- | --- | --- |
| Alex Kim | Executive and leader | Yes |
| Sam Rivera | Executive (not the leader) | Yes |
| Jordan Lee | Member | Yes |
| Priya Nair | Member | No |

##### 5.2 Starting data

| Meeting | Visible to | State | Registered by |
| --- | --- | --- | --- |
| Weekly exec meeting (Oct 14) | Executives only | Ready | Alex |
| General meeting (Oct 7) | Everyone | Ready; two items left out; one assignment not applied | Alex |
| Fundraiser planning (Oct 15) | Everyone | Processing | Alex |
| Alumni mixer (Oct 8) | Everyone | Problem: Zoom has no transcript for this meeting | Alex |
| Volunteer social (Oct 9) | Everyone | Problem: Zoom access was lost | Jordan |
| Open house planning (Oct 20) | Everyone | Waiting for transcript | Jordan |

| Task | Visible to | State | People | Due | Overview | To-dos |
| --- | --- | --- | --- | --- | --- | --- |
| Book the venue | Everyone | In progress | Alex | Oct 23 | Alex is booking the venue; the deposit was approved on Oct 14. | Pay the deposit; Confirm the date with the venue |
| Order T-shirts | Everyone | Open | Jordan | Oct 30 | Jordan will order the club T-shirts once the budget is confirmed. | Get the final headcount; Place the order |
| Confirm the AV rental | Everyone | Open (overdue) | Sam | Oct 15 | Sam is confirming the AV equipment for the fundraiser. | Call the rental company |
| Send the follow-up email | Everyone | Done | Sam | Oct 9 | Sam sent the follow-up email to all members. | (none) |
| Review sponsor contracts | Executives only | Open | Alex | Nov 4 | Alex is reviewing the three sponsor contracts before signing. | Read each contract; Flag changes to the executives |

| Task | Came from |
| --- | --- |
| Book the venue | General meeting (New); Weekly exec meeting (Updated: state, overview) |
| Order T-shirts, Confirm the AV rental, Send the follow-up email | General meeting (New) |
| Review sponsor contracts | Weekly exec meeting (New) |

| Ready meeting | Topics | Decisions | People mentioned |
| --- | --- | --- | --- |
| General meeting (Oct 7) | Fall recruitment; Venue for the fundraiser; T-shirt order | Hold the fundraiser on Oct 23; Order T-shirts after the budget is confirmed | Alex Kim, Jordan Lee, Sam Rivera |
| Weekly exec meeting (Oct 14) | Budget; Sponsors | Approve the venue deposit | Alex Kim, Priya Nair |

"Book the venue" has two history entries. First, from the General meeting on Oct 7: "Created: Open · Due: Oct 23 · People: Alex". Second, from the Weekly exec meeting on Oct 14: "State: Open → In progress · Overview updated". Its Where this came from list shows both meetings.

**Passages shown in Sources.** Book the venue, recorded Oct 14: "Alex will book the venue now that the deposit has been approved. Target date is Oct 23." Book the venue, recorded Oct 7: "Alex agreed to look into booking the venue for the fundraiser on Oct 23." Order T-shirts, recorded Oct 7: "Jordan will order T-shirts once the budget is confirmed." Review sponsor contracts, recorded Oct 14: "Alex will review the sponsor contracts and report back by Nov 4."

**Processing report of the General meeting (SCR-05).** Meeting: Oct 7, 6:00 PM. Tasks found: 4 created, 0 changed. Items left out: 2. Not applied: "Order T-shirts: 'Chris' was also named, but the name didn't match anyone in the club, so that person was not assigned."

##### 5.3 Scripted behavior

Timers run only while the app is open and count from app launch. Switch user does not pause or restart them; Reset restarts them. New tasks take the visibility of the meeting that created them.

- **Meeting status.** Fundraiser planning becomes Ready 20 seconds after the app opens, with the task **Prepare the sponsor pitch** (New, Sam, due Oct 28; "Sam is preparing the pitch deck for sponsors."; to-do "Draft the slides"; Topics: Sponsor pitch; Decisions: Pitch to three sponsors; People: Priya Nair). **Process again** on Alumni mixer makes it Processing, then Ready after 10 seconds (the Demo only row **Next Process again fails** makes the next attempt fail once with "Couldn't start another try."), with the task **Book the alumni speaker** (New, Sam, due Nov 1; "Sam is lining up a speaker for the alumni mixer."; to-do "Email the speaker"; Topics: Alumni speaker; Decisions: Invite one speaker; People: Sam Rivera). Reconnecting Zoom as Jordan restarts Volunteer social: Processing, then Ready after 10 seconds, with the task **Recruit volunteers** (New, Jordan, due Oct 25; "Jordan is collecting volunteer sign-ups for the social."; to-do "Share the sign-up form"; Topics: Volunteer sign-ups). A newly registered meeting stays Waiting.
- **Registering** (spaces and dashes ignored; 9 to 11 digits): 987 654 321 creates the meeting "Ingenious planning session", Oct 21, 6:00 PM, Waiting, registered by the signed-in person; 111 111 111 and any number not listed here are unknown to Zoom; 222 222 222 belongs to another host; 333 333 333 is already registered (so a second 987 654 321 is too); 444 444 444 is the person's personal meeting number. A title the person types replaces the title Zoom supplies; if neither exists the title is "Untitled meeting".
- **Ask** (each answer appears 3 seconds after **Ask**; the real service may take longer; matching ignores case; if a question contains several keywords the first in this order wins): "venue": "Alex Kim is booking the venue. The deposit was approved on Oct 14 and the target date is Oct 23." with sources Book the venue (Oct 14) and Book the venue (Oct 7); "shirt": "Jordan Lee is ordering the T-shirts, due Oct 30." with source Order T-shirts (Oct 7); "sponsor": for executives "Alex Kim is reviewing the sponsor contracts, due Nov 4." with source Review sponsor contracts (Oct 14), for members the not-enough-information answer; a question containing "decid": "The group decided to hold the fundraiser on Oct 23 and to order T-shirts after the budget is confirmed." with source Book the venue (Oct 7); anything else: not enough information. Failures are never forced in the main flow. To test the Error state, the Demo only row **Next question fails** makes the next question fail once. The two tappable examples on the empty Ask screen are "Who is booking the venue?" and "What is the budget for the fundraiser?".
- **Badges.** Meetings badge: Alex 2 and Sam 2 (all Problem meetings), Jordan 1 (Volunteer social). Jordan's Tasks badge shows 1 after Recruit volunteers appears; Sam's shows 1 after Prepare the sponsor pitch or Book the alumni speaker appears.
- **Data lives in memory** and survives Switch user, but not closing the app.

---

#### 6. App structure

```mermaid
flowchart TD
    W[SCR-01 Welcome] --> G[SCR-18 Connect Zoom gate]
    W --> T
    G --> T
    G --> S[SCR-20 Zoom sign-in stand-in sheet]
    subgraph T[Tab bar]
        M[Meetings SCR-02]
        K[Tasks SCR-06]
        A[Ask SCR-11]
        O[Organization SCR-13]
    end
    M --> M1[Meeting detail SCR-04]
    M1 --> M2[Processing details SCR-05]
    M2 --> Z
    M1 --> Z
    M --> R[Register a meeting SCR-03 sheet]
    R --> Z[Zoom connection SCR-16]
    M --> Z
    M1 --> K1
    K --> K1[Task detail SCR-07] --> K2[History SCR-08]
    M1 --> K3
    K1 --> M1
    K1 --> K3[Who can see this SCR-09 sheet]
    K1 --> K4[Assign people SCR-10 sheet]
    A --> A1[Source SCR-12] --> K1
    A1 --> M1
    A --> A2[Conversations SCR-19 sheet, Stretch]
    O --> O1[People SCR-14] --> O2[Person SCR-15 sheet]
    O --> Z
    O --> R
    O --> W
    Z --> S
    X[Not found SCR-17] -.-> M1
    X -.-> K1
    X -.-> A1
```

| Tab | Purpose | Root screen |
| --- | --- | --- |
| Meetings | See the organization's meetings and what came out of them | SCR-02 |
| Tasks | See every task, who has it and what state it is in | SCR-06 |
| Ask | Ask a question and get a cited answer | SCR-11 |
| Organization | Who you are, people, Zoom connection, register a meeting | SCR-13 |

---

#### 7. Flows

##### Flow 1. Connect Zoom, and repair the link later (SM-01)
*Why:* The StoryMap's first stage is "Link my Zoom", and an account is only active once Zoom is connected. No transcript arrives without it, so this is core.
1. A person whose Zoom is **Not connected** signs in and sees the gate (SCR-18): **Connect Zoom**. Until it succeeds they cannot reach the tabs. In the demo, **Back to demo users** returns to Welcome.
2. Tap **Connect Zoom**: the Zoom sign-in sheet opens (SCR-20 in the demo). **Allow** connects; **Cancel** returns to the gate with "Zoom was not connected."
3. Later, a banner at the top of the Meetings list and the Organization screen appears when the person's own link **needs reconnecting**. Tap it to push SCR-16 on the current tab, then tap **Reconnect Zoom**. Success: SCR-16 shows **Connected as** the person's name and, if meetings were waiting on it, "Meetings that were waiting on this will be tried again."

##### Flow 2. Register a meeting (SM-02)
*Why:* "Tell the app which meeting is the club's." Registration decides who may see everything the meeting produces.
1. Meetings tab **+**, or Organization tab **Register a meeting**.
2. Enter the Zoom meeting number; optionally a title. Executives choose who can see it; members have no choice (everyone).
3. Tap **Register**. Success: the sheet closes. The new meeting is in the Meetings list at its date position, tagged **Just registered**, as **Waiting for transcript**; if the person registered from the Organization tab they see the line "Registered. It is in your Meetings list." and find it by opening the Meetings tab. Failure: the sheet stays open with a sentence under the number field.

##### Flow 3. Read what a meeting produced (SM-03 to SM-05, SM-08)
*Why:* "Know what was decided and who owes what" (deck slides 6 and 8).
1. Meetings tab, tap a meeting (SCR-02, then SCR-04).
2. See the tasks the meeting produced (tagged **New** or **Updated**) and tap one (SCR-07), or scroll to read the summary below them.
3. Tap **Processing details** (SCR-05) to see a short report of how the meeting was processed.

##### Flow 4. Recover a failed meeting (SM-07)
*Why:* A failed transcript must not be a dead end, and whoever registered the meeting must be told (deck slide 4: last-minute scrambling).
1. The Meetings tab badge counts the Problem meetings the person registered. The row shows **Problem**.
2. Open it. The reason is shown right there. What the person can do depends on who they are and why it failed (the table is in section 3, rule 17).
3. After the registrant reconnects Zoom, the meeting is processed again by itself.
4. Everyone who can see the meeting can tap **Processing details** (SCR-05) to read the report.

##### Flow 5. See who has a task and what changed (SM-05, SM-10)
*Why:* "Tracker for delegated task, people in charge, and completion state" (deck slide 6), and "app notification for delegated tasks" (slide 7).
1. The Tasks tab badge counts tasks newly assigned to the person. Open the tab, scan the list (SCR-06); new ones carry **For you**. Tap a task (SCR-07).
2. Read state, due date, people, overview and to-dos. Tap **History** (SCR-08) for dated entries.

##### Flow 6. Ask a question (SM-12, SM-13)
*Why:* "AI-powered memory bank for meeting summary, decision extraction, and query" (deck slide 6).
1. Ask tab. Type a question or tap an example (which fills the field), then tap **Ask**. The field clears and the keyboard closes.
2. A working state shows while the answer is prepared. One question runs at a time.
3. The answer appears with its sources. Tap a source (SCR-12), read the passage, then tap **Open task** (SCR-07, on the Ask tab's stack).
4. If the records do not say, the app says so and shows no sources.

##### Flow 7. Decide who can see something and who is responsible (SM-09)
*Why:* "Transferring executive-level organization to members" (deck slide 4) needs executives to control access and ownership.
1. An executive opens a task (SCR-07) or a meeting (SCR-04).
2. **Who can see this** (in **Executive controls** at the bottom of both): tap the row, choose, read the consequence line, tap **Save** (SCR-09). Save is the confirmation.
3. **Assign**: tap **Assign** next to People on the task (SCR-10), tick people, tap **Save**.

##### Flow 8. Manage people (SM-09, SM-16)
1. Organization tab, **People** (SCR-14). The leader taps **Manage** on another person (SCR-15), changes **Role** between Member and Executive, reads the consequence line and taps **Save**.
2. (Stretch) The leader may tap **Transfer leadership**. (Stretch) Any executive may open an ordinary member and tap **Remove from organization**. To remove an executive the leader first sets them to Member and saves.
3. (Stretch) A member leaves with **Leave Demo Student Club**, near the bottom of the Organization tab above the Demo only section; the leader must transfer leadership first.

##### Flow 9. Follow up in a conversation (SM-14, Stretch)
In the baseline build each question is answered on its own and a follow-up is treated as a new question. In the Stretch build the field reads "Ask a follow-up", an answer is added to the same thread, **Start over** (top right) clears the thread, and **Conversations** (top left) opens the saved conversations (SCR-19).

---

#### 8. Screens

For every screen: **Goal**, **Rationale**, **Layout** (top to bottom), **Actions** (tap by tap), **States**, **Roles**. Anything marked (Stretch) is not part of the baseline build. Tab root screens are titled with the tab's name, except Organization, which is titled with the organization's name.

##### SCR-01 Welcome (demo entry)
- **Goal.** Get a test person signed in as a prepared demo user with one tap.
- **Rationale.** The app needs a signed-in person to show anything, but sign-in is outside the value (the StoryMap starts after sign-in). Demo users keep the executive, non-leader executive and member views, which drive the design.
- **Layout.** A root screen (no Back). Large title **Choose a demo user**; a grouped list of three rows, each with the person's name and, below it in gray, the current role ("Executive and leader", "Executive", "Member"); a footnote "Ingenious Meetings · Demo organization: Demo Student Club".
- **Actions.** Tap a row. If the person's Zoom is Connected, the tab bar replaces this screen and the Meetings tab opens signed in as that person. If it is Not connected, SCR-18 opens first.
- **States.** None; no text fields.
- **Roles.** Not applicable.

##### SCR-02 Meetings (list)
- **Goal.** See every meeting the person may see and where each stands.
- **Rationale.** StoryMap stages 3 and 4 ("Transcript arrives on its own", "Know what was decided"). Status on each row answers "has it been processed?" without opening anything.
- **Layout.** Large title **Meetings**; **+** top right (blue); the Meetings tab shows its badge. When relevant, the first item is the "Zoom needs reconnecting" banner row. One list ordered by the meeting's date, latest first (a future meeting is at the top). Each occurrence of a recurring meeting is its own row, with the same title and its own date, added when Zoom delivers that occurrence's transcript. Each row, top to bottom: title (with the tag **Just registered** until the person opens a meeting they registered); status word with symbol; date and time, and **Executives only** after it for executives.
- **Actions.** Tap a row: SCR-04. Tap **+**: SCR-03. Tap the banner: SCR-16.
- **States.** Empty: "No meetings yet. Register your first Zoom meeting." with a blue **Register a meeting** button (rule 8). Loading and error per section 3.
- **Roles.** Members never see executives-only meetings, and never see that any exist. The banner appears only for the signed-in person's own link, and only when it needs reconnecting.

##### SCR-03 Register a meeting (sheet)
- **Goal.** Tell the app which Zoom meeting belongs to the organization and who may see what it produces.
- **Rationale.** SM-02. A meeting has exactly one owning organization and a visibility, and everything produced from it inherits those rules.
- **Layout.** Navigation bar: Cancel (top left), title **Register a meeting**, **Register** (top right, enabled when the number has 9 to 11 digits). Below the bar, when there is a failure, the red line (rule 10). Then the form, in the system inset grouped style with the label on the left of each row. First row: **Zoom meeting number** (number pad, placeholder "9 to 11 digits"; a **Done** button above the pad, or tapping outside the field, closes the keyboard; spaces and dashes are ignored if pasted), with the hint under it: "A scheduled meeting you host, not your personal number." (the hint is hidden while a number error shows) Then **Title** (optional, placeholder "Use Zoom's title"). Executives also see **Who can see it** as a segmented control (**Everyone** selected by default / **Executives only**); members see no such control and a plain line: "Visible to everyone in Demo Student Club." Last, a footnote: "One registration covers every repeat of a recurring meeting. Only the meeting's host can register it."
- **Actions.** Fill in the number, tap **Register**.
- **States.** Registering: **Register** is replaced by a spinner and fields are locked. Problems with the number appear in red under the number field when **Register** is tapped: "Zoom doesn't know this meeting for your account." / "You are not the host of this meeting." / "This is your personal meeting number, which Zoom reuses for every meeting. Use a scheduled meeting's number." / "This meeting is already registered." / "Zoom isn't connected." with the action row **Connect Zoom**, which pushes SCR-16 inside the sheet so the typed values are kept; when the link is connected there, it returns to the form. A failure that is not about the number ("Couldn't register. Check your connection.") appears as the red line under the navigation bar.
- **Roles.** Executives choose visibility; members do not see the choice.

##### SCR-04 Meeting detail
- **Goal.** Read what happened in the meeting and what came of it.
- **Rationale.** SM-05's output: the tasks derived from it (deck slide 6) and a structured summary (topic, decision, people; slide 8). Tasks come first because they are the payoff.
- **Layout.** Inline title **Meeting**; first line of content: the full meeting title; status word with symbol; date and time; for executives the tag **Executives only** after the date when the meeting is executives-only. Then by state:
  - **Ready:** **Tasks from this meeting** (rows: task name with the tag **New** or **Updated**; then state word with symbol; then people by first name; for an updated task a line "Changed: state, overview"; if there are no tasks to show: "No tasks to show for this meeting."). **Summary** lists with no entries are not shown; **Summary** with three short lists: **Topics**, **Decisions**, **People mentioned**; a **Processing details** row.
  - **Waiting for transcript:** "No transcript yet. It appears here after the meeting has ended and Zoom has finished processing the recording. This needs cloud recording with an audio transcript turned on in Zoom." and the **Processing details** row.
  - **Processing:** spinner, "Reading the transcript.", and the **Processing details** row.
  - **Problem:** "This meeting couldn't be processed." and the reason line from SCR-05 ("Zoom has no transcript for this meeting. Cloud recording and audio transcript must be on."); then the action from the table in rule 17; then the **Processing details** row.
  - In every state, for executives only, a last section **Executive controls** with the row **Who can see this** (blue title, current value on the right).
- **Actions.** Tap a task: SCR-07. Tap **Processing details**: SCR-05. **Process again**: the button shows a spinner, then the status changes to Processing. **Reconnect Zoom**: SCR-16. **Who can see this**: SCR-09.
- **States.** Loading; Not found (SCR-17). If **Process again** cannot be started: red line "Couldn't start another try." under the navigation bar with **Dismiss**.
- **Roles.** Members get Not found for an executives-only meeting, and never see an executives-only task listed under a meeting they can see.

##### SCR-05 Processing details
- **Goal.** Explain what happened to a meeting and, when it failed, offer the way forward.
- **Rationale.** SM-05, SM-07 and SM-08: anyone who can see a meeting must be able to see what was found and what went wrong, and the person responsible must be able to act (deck slide 4: last-minute scrambling when things are not communicated).
- **Layout.** Inline title **Processing details**; the full meeting title and its date and time. Rows in this fixed order: **Transcript** (Stored / Not received yet / Could not be retrieved, with one reason line); **Summary** (Done / In progress / Not started / Could not be completed, with a reason line if it failed); **Tasks found** ("4 created, 0 changed", counting only tasks the person may see); **Items left out** ("2 things said in this meeting couldn't be turned into tasks and are left out. Nothing needs to be done."), shown only above zero; **Not applied**, lines such as "Order T-shirts: 'Chris' was also named, but the name didn't match anyone in the club, so that person was not assigned.", shown only for tasks the person may see; **Registered by** (name). Each row starts with its status symbol (checkmark.circle for good, exclamationmark.triangle in red for a failed row, clock for waiting). Last, below the rows, the action from the table in rule 17 (for the registrant of a lost-Zoom meeting this is the single **Reconnect Zoom** row that also follows the reason line).
- **Reasons shown (Transcript):** "Zoom has no transcript for this meeting. Cloud recording and audio transcript must be on." / "Zoom did not respond." / "The transcript was empty." / "The transcript was too large." / "Zoom access was lost. Jordan Lee needs to reconnect Zoom." (for the registrant: "Zoom access was lost. Reconnect Zoom to try again." with the action row **Reconnect Zoom**, which pushes SCR-16). Summary failed: "The summary could not be completed." Waiting: "No transcript yet."
- **Actions.** **Process again** asks the service to repeat only the step that failed; SCR-05 is popped and SCR-04 shows Processing.
- **States.** While the request is being accepted, **Process again** shows a spinner. If the request fails: red line "Couldn't start another try." under the navigation bar with **Dismiss**.
- **Roles.** The screen is open to everyone who can see the meeting. The action follows rule 17.

##### SCR-06 Tasks (list)
- **Goal.** See every task the person may see, who has it and whether it is done.
- **Rationale.** The to-do list offering (deck slide 6), the delegated-task notification (slide 7) and StoryMap stage 6 ("See each task's current state and history").
- **Layout.** Large title **Tasks**; the Tasks tab shows its badge; segmented control **All tasks** / **My tasks**. Two disclosure groups: **Open and in progress** (expanded; soonest due first, no due date last) and **Done** (collapsed, with a count in its header; most recently due first; with a count of 0 the header has no chevron and does nothing). Each row, at most three lines: (1) task name with the tag **For you** if new to the person; (2) state word with symbol, and for tasks with a due date "· Due Oct 23", written "· Overdue Oct 15" in red when the task is not done and past due; (3) people by first name in alphabetical order, at most two then "+N" ("Alex, Jordan +2"; if two people share a first name their full names are used), then the **Executives only** tag for executives.
- **Actions.** Tap a row: SCR-07. Tap a group header to expand or collapse it.
- **States.**

| Situation | What shows |
| --- | --- |
| All tasks, none at all | "No tasks yet. Tasks appear after a meeting is processed." |
| All tasks, none open | Open group reads "Nothing open."; Done group shown |
| My tasks, none at all | "Nothing is assigned to you." |
| My tasks, none open | Open group reads "Nothing open is assigned to you."; Done group shown |

  Loading and error per section 3.
- **Roles.** Members never see executives-only tasks.

##### SCR-07 Task detail
- **Goal.** See one task's current state and who is responsible; executives can act on it.
- **Rationale.** SM-10 (current state, dated history) and SM-09 (executive controls). It answers "track tasks and person in charge" (deck slide 7).
- **Layout.** Inline title **Task**; first line of content: the task name, with the tag **Executives only** after it for executives when the task is executives-only. Then: **State** (word and symbol) with the gray line "State and due date come from meetings."; **Due date** ("No due date" if none); **People** (full names, or "No one is assigned yet."; for executives the action text **Assign** at the trailing edge, and the whole row opens SCR-10); **Overview**; **To-dos** (plain bullet list, not tickable; "No to-dos" if none); **History** row ("History · 2 entries" or "History · 1 entry", the number of entries the task has; chevron); **Where this came from** (rows "Weekly exec meeting · Oct 14", tappable with a chevron, or "Update on Oct 14", not tappable and without a chevron; absent if empty); and, for executives only, a last section **Executive controls** with the row **Who can see this** (blue title, current value on the right).
- **Actions.** **History**: SCR-08. A tappable origin row: SCR-04. **Assign**: SCR-10. **Who can see this**: SCR-09.
- **States.** Loading; Not found.
- **Roles.** Members see everything except the executive controls. Origins follow rule 13.

##### SCR-08 History
- **Goal.** See how the task changed over time.
- **Rationale.** SM-10, "Task tracking with dated versions". An entry is recorded when a meeting changes the task, or when a person's assignment changes (including people removed when a task becomes executives-only or when a person loses executive status), because the person in charge is part of the record. Changing visibility alone records nothing. Names of people appear because every member can see the People list.
- **Layout.** Inline title **History**; the task name as the first line of content; entries with the newest date first; the top entry carries the tag **Current**. Each row, top to bottom: the change line, then the source and date. The change line lists only what changed, old value then new: "State: Open → In progress", "Due: Oct 20 → Oct 23", "People: Alex → Alex, Jordan", "Overview updated", "To-dos updated". The first entry reads "Created: Open · Due: Oct 23 · People: Alex". The source is "Weekly exec meeting · Oct 14", or "Changed by Alex Kim · Oct 16" for an assignment change (not tappable), or "Update on Oct 14" when the person may not see the meeting.
- **Actions.** Tap anywhere on a row: it expands in place (the chevron turns) to show that entry's state, overview, due date, to-dos and people. Several rows can be open. The source line is plain text and does not open the meeting (use Where this came from on the task).
- **States.** A task with one entry shows just its Created row.
- **Roles.** Same as the task. Origins follow rule 13.

##### SCR-09 Who can see this (sheet)
- **Goal.** Let an executive decide who can see a meeting or a task, knowing the consequence first.
- **Rationale.** SM-09 and SM-06: visibility is the control that makes the app safe for leadership content. For meetings it includes the card's optional "also apply to the tasks this meeting created".
- **Layout.** Navigation bar: Cancel, title **Who can see this?**; the item's name is the first line of content below the bar, **Save** (disabled until the choice or the switch changes). Below, the red line when there is a failure. A segmented control **Everyone** / **Executives only**. For a meeting only: a switch **Also apply to tasks created from this meeting** (off). Below, a consequence area of reserved height; a line appears only while something differs from what is saved and disappears if the person changes it back:
  - Task to Executives only (for Order T-shirts): "These members will be removed from this task: Jordan Lee." (or "No one will be removed.") "The removal is recorded in the task's history."
  - Task to Everyone: "Everyone in Demo Student Club will be able to read this task. People who were removed earlier are not put back."
  - Meeting to Executives only: "Members will no longer see this meeting at all."
  - Meeting to Everyone: "Everyone in Demo Student Club will be able to read this meeting."
  - With the switch on, one more line lists every task created from the meeting, Done ones included, and the effect: "These 4 tasks will also become Executives only: Book the venue, Order T-shirts, Confirm the AV rental, Send the follow-up email. Members removed from them: Jordan Lee." Going to Everyone: "These 4 tasks will also become Everyone: …". Without the switch: "Tasks from this meeting keep who can see them."
- **Actions.** Choose, tap **Save**. Save is the only confirmation. On success the sheet closes and the screen behind shows the new value.
- **States.** Saving: spinner on **Save**. Failure: the sheet stays open with the red line "Nothing was changed." under the navigation bar; **Save** can be tapped again.
- **Roles.** Executives only; members never reach it.

##### SCR-10 Assign people (sheet)
- **Goal.** Let an executive put people on a task or take them off.
- **Rationale.** SM-09: assignments are the "person in charge" the proposal promises (slide 6).
- **Layout.** Navigation bar: Cancel, title **Assign people**, **Save**. Below: the red line when there is a failure; the task name; a search field only when the organization has more than 8 members (so it is not visible in the demo); two groups headed **Assigned** and **Others**, each alphabetical by first name. Each row: name; role label on the right; a checkmark for assignees. On an executives-only task, an ordinary member's row is disabled and shows a second line "Can't hold an executives-only task". Executives may assign themselves. A task that is Done can be assigned. Rows stay in place while editing and move between groups only after **Save**, so the list does not jump under the finger.
- **Actions.** Tap a row to toggle its checkmark. **Save** saves all changes at once and closes the sheet.
- **States.** Saving: spinner on **Save**. Failure: the sheet stays open with the red line "Couldn't save changes.".
- **Roles.** Executives only.

##### SCR-11 Ask
- **Goal.** Get a trustworthy answer in everyday language, with where it came from.
- **Rationale.** SM-12 and SM-13; the memory bank offering (slide 6) and semantic search (slide 11). Showing sources and an honest "not enough information" is what makes the answers believable.
- **Layout.** Large title **Ask**; (Stretch) **Conversations** top left and **Start over** top right. A thread of question and answer cards, newest at the bottom, scrolling under the title; the thread is kept while the app is open and until Switch user. At the bottom, above the tab bar, the input bar: a text field "Ask about meetings and tasks" (typing stops at 1,000 characters) and **Ask** (disabled while the field is empty or an answer is Working); under it a gray line "Follow-up questions aren't remembered yet, so ask each question in full." (not shown in the Stretch build). When the keyboard is open the input bar sits directly above it and the tab bar stays behind the keyboard; a new answer scrolls into view; the thread keeps the last 20 questions. In the empty state, above the input bar: a centered line "Ask what was decided or who is doing what. Answers come from your meetings and tasks." and, under the heading **Try asking**, the two example questions as list rows (tapping a row fills the field).
- **Actions.** Type and tap **Ask**; the field clears and the keyboard closes. Tapping an example fills the field and does not send it. Tap a row under **Sources** on an answer: SCR-12.
- **States.** **Working:** the question appears with "Looking through your meetings and tasks…"; the field accepts text but **Ask** stays disabled. If the person leaves the tab the answer still arrives and is shown on return; after 2 minutes the card turns to the Error state. **Answered:** the answer text; (Stretch, SM-15) one line per cited task, at most three, "Right now: Book the venue is In progress, due Oct 23, Alex"; then **Sources** as rows, most relevant first, at most five. Each source row has two lines: "Book the venue · Oct 14" (the task name and the date it was recorded), then the start of the passage, "Alex will book the venue now that…". **Not enough information:** "The available records don't contain enough information to answer that." with no sources. **Error:** "Couldn't get an answer." with **Try again**, which sends the same question again and replaces the failed card's content.
- **Roles.** Answers draw only on what the person may see, with no sign that anything was left out.

##### SCR-12 Source
- **Goal.** Show the written passage an answer relied on, and lead to the task.
- **Rationale.** SM-13: a cited source must be readable under the task's rules without opening a meeting the person may not see.
- **Layout.** Inline title **Source**; the task name as the first line of content; "Recorded Oct 14"; the passage in a card (the one or two sentences recorded about this task from a meeting; the demo passages are short; a longer passage shows six lines, then **Show more**, which expands the card in place); the button **Open task** (the main action, blue); a section **Where this came from** with one row: "Weekly exec meeting · Oct 14" (tappable with a chevron only if the person may see that meeting; otherwise a gray "Update on Oct 14" with no chevron).
- **Actions.** **Open task** pushes SCR-07 onto the Ask tab's stack. A tappable origin row pushes SCR-04 on the same stack. Back returns here.
- **States.** If the source can no longer be opened, the app shows Not found (SCR-17).
- **Roles.** Origins follow rule 13.

##### SCR-13 Organization
- **Goal.** One place for who you are, the people, the Zoom link and registering a meeting.
- **Rationale.** Keeps setup-like actions in one tab so the three working tabs stay about the value.
- **Layout.** Large title (organization name); line "Signed in as Alex Kim · Leader"; the "Zoom needs reconnecting" banner row when relevant. Rows: **People** (count of everyone; chevron); **Zoom connection** (status as value, with the orange warning symbol before it when it needs attention; chevron); **Register a meeting** (action row). (Stretch) **Leave Demo Student Club** (red; for the leader disabled, shown in gray, with "Transfer leadership first, in People"). A separated section **Demo only**: **Switch user**; **Zoom link state** (value on the right); **Next question fails** and **Next Process again fails** (switches); **Reset demo data**.
- **Actions.** Tap a row to open it. **Switch user** returns to SCR-01. **Reset demo data** asks "Restore the demo data?" with **Restore** and **Cancel**.
- **States.** Loading, error.
- **Roles.** Everyone sees all rows. The banner and the Zoom connection row show the same problem on purpose: the banner is a prompt, the row is the place to fix it.

##### SCR-14 People
- **Goal.** See who is in the organization and what role each has.
- **Rationale.** SM-09: roles are the basis of visibility (deck slide 4, "Transferring executive-level organization").
- **Layout.** Inline title **People**; a list with section headers **Leader**, **Executives**, **Members**, each ordered by name. Each row: name and, for the person's own row, "(You)" (which never opens anything); on tappable rows the blue action text **Manage** on the right; the whole row is tappable.
- **Actions.** Tap a row with **Manage** to open SCR-15. Rows without **Manage** do nothing:

| Viewer | Rows with Manage (baseline) | Rows with Manage (Stretch) |
| --- | --- | --- |
| Leader | Every other person | Every other person |
| Executive, not the leader | None | Ordinary members |
| Member | None | None |

- **States.** Loading, error.
- **Roles.** Members see the list read-only.

##### SCR-15 Person (sheet)
- **Goal.** Change a person's role or remove them.
- **Rationale.** SM-09 (executive list) and SM-16 (Stretch).
- **Layout.** For the leader viewing another person: navigation bar with Cancel, the person's name, **Save** (disabled until something changes); the red line when there is a failure; a segmented control **Role** (**Member** / **Executive**); a consequence line that appears after a change: to Executive: "Jordan Lee will see executives-only meetings and tasks and can change who sees what."; to Member: "Jordan Lee will lose access to executives-only meetings and tasks and will be removed from executives-only tasks."; (Stretch) below, the red action rows **Transfer leadership** (any member or executive) and **Remove from organization** (ordinary members only; for an executive it is shown disabled, with the reason "Set the role to Member and save first."). The red rows act at once and drop any unsaved role change. For a non-leader executive viewing an ordinary member (Stretch): the navigation bar has **Done** instead of Cancel and Save, and the sheet shows only the person's name, role and the red row **Remove from organization**.
- **Actions.** **Save** applies the role. **Transfer leadership** opens an alert, title "Transfer leadership to Jordan Lee?", message "Jordan becomes the leader and an executive, and you stay an executive. Only the new leader can hand it back.", buttons **Transfer** and **Cancel**. **Remove from organization** opens an alert, title "Remove Jordan Lee?", message "Jordan loses access to Demo Student Club and is removed from its tasks.", buttons **Remove** and **Cancel**.
- **States.** Saving: spinner on **Save**. Failure: the sheet stays open with the red line "Nothing was changed.". After a leadership transfer the sheet closes and the People list shows the new leader under **Leader** and the former leader (the viewer) under **Executives**.
- **Roles.** Leader and (Stretch) executives only.

##### SCR-16 Zoom connection
- **Goal.** Know whether meetings can be received and fix it if not.
- **Rationale.** SM-01: the pipeline depends on this link, and failure must be visible (SM-07).
- **Layout.** Inline title **Zoom connection**; a status line (**Connected as** name / **Needs reconnecting** / **Not connected**); the sentence "Meetings are received through your Zoom account. If it isn't connected, new transcripts won't arrive."; **Connect Zoom** when not connected; **Reconnect Zoom** when it needs reconnecting, and as a secondary action row when connected (it asks Zoom to confirm the link again; it does not disconnect); footnote: "Each meeting uses the Zoom link of the person who registered it. This is your link."
- **Actions.** Tap the button: the Zoom sign-in sheet opens (SCR-20 in the demo).
- **States.** Waiting for Zoom: the button is replaced by a spinner. Cancelled: red line "Zoom was not connected." ("Zoom was not reconnected." when it needed reconnecting) with **Dismiss**; failed: "Zoom did not confirm."; the status is unchanged. Success: the status line shows **Connected as**, plus "Meetings that were waiting on this will be tried again." only if some were; the screen stays open, and Back returns to where the person came from (when it was pushed inside the Register sheet, it returns to the form by itself).
- **Roles.** Each person manages only their own connection.

##### SCR-17 Not found
- **Goal.** Show the same screen for something that is gone and something the person may not see.
- **Rationale.** SM-06 requires access to be denied without substituting another record; the hidden-means-absent rule (section 3, rule 13) makes the words give nothing away.
- **Layout.** A pushed screen shown in place of the one the person tried to open (that screen is not left on the stack), with the system Back button; symbol "questionmark.circle"; title **Not found**; "This item isn't available."
- **Actions.** Back (system) returns to the screen before it, refreshed. If the item becomes unavailable while a sheet is open, the sheet shows its failure line instead ("Nothing was changed." or "Couldn't save changes.").
- **States.** None.
- **Roles.** All.

##### SCR-18 Connect Zoom (gate)
- **Goal.** Make connecting Zoom the one required step before the app can be used.
- **Rationale.** SM-01: an account is active only after Zoom consent, and sign-in alone does not count. Zoom is the data source, so this step is part of the value.
- **Layout.** A root screen with an inline title **Connect Zoom**; the sentence "Ingenious Meetings reads your Zoom meeting transcripts. Connect your Zoom account to continue."; **Connect Zoom** (the only blue button); a blue action row **Back to demo users** (demo only).
- **Actions.** Tap **Connect Zoom**: the Zoom sign-in sheet opens (SCR-20). **Allow**: the Meetings tab opens. **Back to demo users**: SCR-01.
- **States.** Waiting for Zoom: spinner in place of the button. Cancelled or failed: red line "Zoom was not connected." under the navigation bar with **Dismiss**, button remains. If the link drops later in a session the gate does not return; the banner is used.
- **Roles.** Everyone whose Zoom is Not connected.

##### SCR-19 Conversations (Stretch, sheet)
- **Goal.** Return to a saved conversation.
- **Rationale.** SM-14: follow-ups only make sense with history.
- **Layout.** Navigation bar: **Done** (top right), title **Conversations**. List newest first: the first question and the date. Swipe a row to **Delete**.
- **Actions.** Tap a row: the current thread is saved, that conversation replaces it in Ask, and the sheet closes. A thread is saved when it is replaced, started over, or the person switches user.
- **States.** Empty: "No saved conversations."
- **Roles.** A person sees only their own conversations.

##### SCR-20 Zoom sign-in (demo stand-in, sheet)
- **Goal.** Let a tester complete or refuse the Zoom connection without a real Zoom account.
- **Rationale.** The real step is a Zoom web page outside the app; this sheet makes both outcomes testable.
- **Layout.** Navigation bar title **Zoom**; the sentence "Ingenious Meetings wants to read your meeting transcripts."; two buttons **Allow** (blue) and **Cancel** (gray) in the body, because it stands in for a web page. When it is started from the Register sheet it opens over that sheet.
- **Actions.** **Allow**: the sheet closes and the connection is confirmed. **Cancel**: the sheet closes and the cancelled path shows.
- **States.** None.
- **Roles.** Everyone.

---

#### 9. Traceability: StoryMap card to screens

| Card | Screens |
| --- | --- |
| SM-01 | SCR-18, SCR-20, SCR-16, SCR-13, banners on SCR-02 and SCR-13 |
| SM-02 | SCR-03, SCR-02 |
| SM-03, SM-04 | SCR-02 (badge), SCR-04, SCR-05 |
| SM-05 | SCR-04, SCR-05, SCR-06, SCR-07 |
| SM-06 | Every list and detail screen (section 3, rules 12 and 13), SCR-17 |
| SM-07 | SCR-02 (badge), SCR-04, SCR-05, SCR-16 |
| SM-08 | SCR-04 (tags), SCR-05 (tasks found), SCR-07 (Where this came from) |
| SM-09 | SCR-07, SCR-09, SCR-10, SCR-14, SCR-15 |
| SM-10 | SCR-06 (For you), SCR-07, SCR-08 |
| SM-11, SM-12 | SCR-11 (no screen of their own) |
| SM-13 | SCR-11, SCR-12 |
| SM-14 (Stretch) | SCR-11 (Conversations, Start over), SCR-19 |
| SM-15 (Stretch) | SCR-11 ("Right now" lines) |
| SM-16 (Stretch) | SCR-15, SCR-13 (Leave) |

---

#### 10. Assumptions to check

1. One organization is active at a time; creating and choosing organizations are not designed, so the founder-becomes-leader rule and cross-organization separation are not visible in this prototype.
2. No real Zoom meeting is needed to test; everything runs on the prepared data in section 5.
3. The real Zoom sign-in is a web page outside the app; the demo uses the stand-in sheet SCR-20.
4. Notifications are limited to the two tab badges; there are no push notifications.
5. The text recorded about a task is visible to anyone who may see the task, even when it came from an executives-only meeting (rule 13). The team should confirm this is the intended privacy policy. The line "Update on Oct 14" tells a member only that the task changed that day, not that a hidden meeting exists.
6. Whether a task is completed is known only from what later meetings say; a person cannot mark a task Done.
7. Executives registering a meeting default to **Everyone**; the safer default for confidential content is a product decision to confirm.

---

### Exhibit G-DA: Summary of all Goldfish 1 output (usability critique of E-DA)

**Who.** Goldfish 1 was six brand-new sessions, each acting as a Principal Native Mobile UI/UX Developer and given only the current E-DA. For every screen each session gave its purpose, the most obvious tap and whether the transition is ambiguous, the top three visual elements in order, and up to three confusing things, then listed gaps and questions.

| Round | Version reviewed | Verdict | What dominated the findings |
| --- | --- | --- | --- |
| 1 | v1 | Substantial | The "hidden means absent" rule was contradicted by History, Mentioned in, chips and passages; controls were named but never placed; save, confirm and absent-versus-disabled patterns differed from sheet to sheet |
| 2 | v2 | Substantial | Hidden content handled three different ways; who may remove a member; manual task changes versus "left out"; missing state machines and demo reset; success outcomes missing |
| 3 | v3 | Substantial | Prototype behavior and data unspecified; Switch user wiped the data so roles could not be compared; error lines "above" a button that sits in the navigation bar |
| 4 | v4 | Substantial | Red-line position collided with helper text; custom parts versus "standard controls only"; Ask thread leaked an executives-only answer across Switch user; no passage text; duplicate-looking citations |
| 5 | v5 | Substantial | Almost entirely internal contradictions and test-data mistakes (3 new tasks versus 4; "no one assigned" versus Jordan assigned); unreachable error states; request for wireframes |
| 6 | v6 | Substantial ("I could build roughly 80 percent of this tomorrow") | Small contradictions and wrong examples; one product decision (the visibility policy) that the spec itself flags |

**How the design changed because of it.** The spec gained a single rule for what a member may learn about an executives-only meeting; one confirm-and-save pattern for every sheet; a fixed navigation rule (the app never switches tabs by itself); a status table with words, symbols and colors; a full prototype section with seed meetings, tasks, overviews, passages, scripted timers, Ask answers and Demo only controls; tab badges as the only notifications; explicit empty-state grids; a Zoom gate and a stand-in sign-in sheet so both outcomes can be tested; and a role-by-reason table for recovering a failed meeting.

**What was not resolved.** The reviewers kept returning "Substantial" because each round found fresh small contradictions or wanted more detail, not because the structure was in doubt. The loop was stopped after round 6 for time. The last round's findings were fixed in v7 but not re-reviewed by a seventh fresh session. One decision remains for the team: whether text recorded about a task may be shown to members when it came from an executives-only meeting (assumption 5 in E-DA).

**Later changes.** After this loop, E-DA moved to v8 and v9 because of Goldfish 3's review of the mockups (G-DC): the rule wording for tags, the Updated row, destructive actions and disabled bar buttons, a digit hint and Done key on the number pad, and a disabled Remove row with a reason. Goldfish 1 did not review those two versions.

#### Round records

These are condensed records of each fresh reviewer's report (the reviewers' full replies were returned to the coordinating session and not kept as files); each record lists the verdict, the main problems and the other findings.

##### Goldfish 1, round 1 (Principal Native Mobile UI/UX Developer; given only E-DA v1)

**Verdict: Substantial.** The reviewer read every screen and listed purpose, main tap, visual order and up to three confusions each, then a gap list. This file keeps the findings that drove the revision.

**Three most important problems**
1. "Hidden means absent" was contradicted by the spec's own screens: History source names, "Mentioned in", source chips and the evidence passage could expose an executives-only meeting's name, date or text.
2. Controls and behaviors were referenced but never placed or defined: the Assign button, New conversation and Earlier conversations, the reconnect banner, Departments and People chips, the "system search sheet", the button when Zoom is Connected, how Ask threads behave, and any way to switch the demo user.
3. Save, confirm and disabled-versus-absent patterns were inconsistent across SCR-03, 09, 10 and 15, and "top of list" conflicted with "newest first".

**Misreads (each is a clarity problem)**
- "SCR-02 to SCR-04" read as a range including the Register sheet.
- "Confirm in the sheet" read as a second dialog; Save is the only control.
- "Chevron only for executives" read as "members don't see the row".
- "Tap Assign" with no Assign button in the layout.
- "Everyone else sees the reason and no button" read as "cannot open See details".
- "Earlier conversations" assumed to live in the Ask tab.
- Departments and People chips: purpose unclear.
- Evidence to Task detail: which tab's stack?

**Per-screen findings (short form)**
- SCR-01: app name never given; no way to switch user; two equal buttons against the one-accent rule.
- SCR-02: "newest first" versus "appears at the top"; status third in each row; Waiting meetings sort above Ready ones; "Problem" vague; no timeout for Waiting.
- SCR-03: Departments and People unexplained; disabled segment cannot show a sentence on tap and contradicts "hidden means absent"; digit rule (9 to 11) versus when Register enables; default visibility unstated; landing place when opened from Organization.
- SCR-04: tasks (the payoff) last and an admin row first; Waiting copy wrong for a future meeting; "Not found" never designed; no route to SCR-05 from a Ready meeting.
- SCR-05: "items" undefined; unmatched row orphaned for Ready meetings; overlapping status words; who registered a meeting not shown; what Try again redoes; retry limit.
- SCR-06: no sort or grouping; row crams five things; initials break "names, not codes"; no state filter.
- SCR-07: Assign has no location; read-only to-dos look tappable; People too low; "Mentioned in ... tap only if visible" implies hidden names are shown.
- SCR-08: date of a manual change; exec-only meeting name leaks as a source; what counts as a version; no "current" marker.
- SCR-09: Save versus confirmation unclear; no warning for Executives only to Everyone; title does not name the item; radio rows versus segmented control elsewhere.
- SCR-10: no Cancel; saves per tap or on Done; wall of repeated disabled text; unassign confirmation; dismiss with unsaved changes.
- SCR-11: one question or a thread; example questions send or fill; cancel and concurrent questions; which five sources; "Ask again" versus "Try again"; field listed last.
- SCR-12: destination stack and Back; leak of passage and date; "passage" undefined; SM-15 placement.
- SCR-13: Register row opens a sheet but looks like a push row; Zoom status too quiet; "who am I signed in as" nowhere.
- SCR-14: "system search sheet of known people" does not exist on iOS; plain executive taps a person and gets an empty sheet.
- SCR-15: example sentence cannot occur in the demo; consequence sentences missing; sheet types overloaded.
- SCR-16: three statuses, two button labels; Connected state button; real Zoom login in the demo; reconnect banner undefined.

**Gaps and questions (grouped)**
App name and symbols; switching user; shared screens across tabs and Back; one rule for what a member may see about an executives-only meeting; location of Assign, New conversation, Earlier conversations, reconnect banner and Not found; registration details (defaults, demo numbers, landing); Zoom ownership; retry rules; saving and confirming; disabled versus absent; Ask behavior; task sorting and editing; people-management edge cases; refresh interval; Dynamic Type and VoiceOver; Not-found and Welcome wording; consequence sentences.

##### Goldfish 1, round 2 (fresh session; given only E-DA v2)

**Verdict: Substantial.** The structure (four tabs, sheets, role rules) was judged buildable, but with many guesses.

**Three most important problems**
1. Contradictions in the permission and hidden-content rules: hidden meetings were handled three different ways (Mentioned in, History, Source); who may remove a member (Flow 8 versus SCR-14); whether manual task changes exist (Section 2 versus SCR-08); Flow 3 versus SCR-04 order.
2. Missing state machines and untestable demo paths: meeting status transitions and timeouts, Upcoming versus Past, what a "visit" is, unreachable Zoom failure states, no successful Add member, no demo reset.
3. Missing success outcomes and visual detail: what happens after Save, Done and Add; where the banner goes; where Register lands; no hierarchy, symbols or row anatomy.

**Misreads (clarity problems)**
- Flow 3 said summary then tasks; SCR-04 put tasks first.
- "Upcoming (soonest first; Waiting meetings)" read as "only Waiting".
- Sources "nearest first" read as nearest in date.
- SCR-15 role line unclear about whose role changes.
- Flow 8 versus SCR-14 on removing members.
- Rule 11's example read as a member viewing an executives-only task.
- "Example questions" in section 5 not tied to the Ask screen.
- Banner on Meetings pointing at a screen drawn only under Organization.
- "Retrying" state on SCR-05 unreachable because SCR-04's Processing state had no Processing details row.

**Notable per-screen findings**
- SCR-01: button styling; static role lines; no demo reset.
- SCR-02: sections undefined; one empty state for two sections; banner shown to members.
- SCR-03: spaces and dashes; no demo trigger for two errors; link to SCR-16 from a sheet.
- SCR-04: no Processing details row while Processing; "People" meaning; tasks empty state.
- SCR-05: audience; reasons never listed; unmatched line has no action.
- SCR-06: no symbols named; collapsed Done versus My tasks empty; same first names; no overdue marker.
- SCR-07: nine blocks without emphasis; Who can see this far from People; empty states.
- SCR-08: sorted by recorded time but shows meeting date; manual versions; change-line format.
- SCR-09: success outcome missing; consequence line on open; Try again as text.
- SCR-10: reason on item; Cancel versus swipe; search with four people.
- SCR-11: "visit"; polling lag; leaving the tab; thread looks like a conversation.
- SCR-12: "notes" undefined; meeting link missing; "no longer available" differs from Not found.
- SCR-14: removal path; no "you" marker.
- SCR-15: options table missing; fixed example names inconsistent with demo roles.
- SCR-16: reconnect failure; unreachable states in the demo.
- SCR-17: two back controls; wording hints something exists.
- SCR-18: no demo email that matches; account-probing privacy note; Add location.

##### Goldfish 1, round 3 (fresh session; given only E-DA v3)

**Verdict: Substantial**, with the findings shifting from design contradictions to prototype behavior and testability.

**Three most important problems**
1. The prototype's behavior and data were not specified: what changes a meeting's status, what registering creates, what Ask answers to an arbitrary question, which tasks come from which meetings and what each version contains.
2. The demo could not show its own point: Switch user wiped the data, so comparing roles, the non-leader executive view, overdue tasks and the error and reconnect states were unreachable.
3. Several patterns could not be built as written or contradicted each other: a red line "above" a button that sits in the navigation bar, failure text inside a system alert, rule 12 versus Try again for the registrant, chevron meaning (push versus expand), SCR-05 row order.

**Misreads**
- Switch user "to compare roles" versus "restores data".
- SCR-05 failed row "directly above Try again" while Registered by was last.
- "Above its button" with the button in the nav bar.
- Stretch "History" on Ask read as the task History screen.
- "Waiting" versus "Waiting for transcript"; "(Stretch)" placed on options and on a viewer; "Open" used four ways; Mentioned in to meeting missing from the diagram; "Who can see this" only under Ready.

**Other per-screen findings**
- SCR-02: status-first rows versus name-first in SCR-06; banner position; Problem meetings sink in a date-ordered list.
- SCR-03: footer help comes too late; generic failure not listed; where to find the number.
- SCR-04: single Problem sentence wrong for most reasons; Visible-to line duplicates the row; fix is two taps away.
- SCR-05: no In progress value; no summary-failure reason; "matched" is not plain English; reconnect advice wrong for a viewer who is not the registrant.
- SCR-07: Assign should read Edit once people exist; controls mixed into data; "Mentioned in" and "version" read badly.
- SCR-08: sort versus displayed dates; whole People list versus only what changed; policy on passages from executives-only meetings.
- SCR-09: understated effect of a meeting going Executives only.
- SCR-10: role label versus disabled reason; search untestable with four people.
- SCR-11: "answered on its own" versus Flow 9; History screen undefined; character limit behavior; field clears.
- SCR-15: alert cannot hold a failure line; leader removing an executive; irreversible transfer wording.
- SCR-16: Reconnect while Connected; explanation unwritten; all states unreachable in the demo.
- SCR-17: symbol; pushed screen versus in-place; item vanishing while a sheet is open.
- SCR-18: Return key; edit after match; "account" with no accounts.
- Platform: minimum iOS, VoiceOver beyond status-first, Dynamic Type cap; rationale citations not resolvable inside the file.

##### Goldfish 1, round 4 (fresh session; given only E-DA v4)

**Verdict: Substantial**, but the reviewer called the document "unusually detailed for a prototype spec"; the remaining findings were contradictions in error and transition rules and gaps in prototype data.

**Three most important problems**
1. Error and transition rules contradicted themselves or were incomplete: the red failure line collided with the helper text under the title on SCR-03; durations were missing; rule 3 said "standard controls only" while the spec needed banners, tags, cards and a docked input bar; Try again on SCR-04 and the Connect Zoom link from the Register sheet were undefined.
2. Prototype data and the Switch user rules were incomplete: missing overviews, to-dos and source passages; undefined behavior for unscripted meeting numbers; the Ask thread persisted across Switch user and leaked an executives-only answer; Welcome sublines and the Zoom link control scope undefined; Reset vague.
3. The core trust flow (Ask, Source, Task) was under-designed: citations looked like duplicates, the passage came before the task it belongs to, the main action was last, three exits, and no passage text.

**Misreads:** the composed meeting title read as a single string; "Taken from Zoom" versus "Untitled meeting"; four sign-in users read from the people table; "History · 2 changes" counting creation; two red-line positions on SCR-03; example questions read as "tap to ask".

**Other findings:** pushed detail titles (large or inline) unspecified; "From meetings" header contradicts rule 13; "Edit" reads as editing the task; History shows only new values for due date and people; "Updated" tag says nothing about what changed; Reconnect Zoom while connected does nothing visible; a non-registrant executive sees Try again that cannot work after lost Zoom access; SCR-15 alert has no name and uses "Confirm"; no path from leader to remove an executive; SCR-19 sheet or push, delete, and what happens to the current thread; Waiting polls forever; the diagram missing arrows.

##### Goldfish 1, round 5 (fresh session; given only E-DA v5)

**Verdict: Substantial**, but the findings were now almost entirely internal contradictions and test-data mistakes that the author could fix, plus a request for wireframes.

**Three most important problems**
1. Rules contradict each other exactly where a builder must choose: tabs never switch, yet "View in Meetings" sat on the wrong tab; rows capped at three lines but required to wrap; Try again "disabled" in one place and "absent" in another; orange and red used where the color rule did not allow; a "Look up" button that no longer exists.
2. The prototype's own data did not match its text, and several states could not be reached: the General meeting report said 3 new tasks while four came from it; the "Not applied" example said no one was assigned while Jordan was; Not connected, cancelled sign-in, lost Zoom access and the "Zoom isn't connected" register error were unreachable.
3. Conditional logic was scattered over rationale lines, flows and footnotes, with no wireframes; controls were inconsistent between screens (Who can see this at the top of meetings and the bottom of tasks; Assign inline versus Executive controls).

**Misreads:** "Meeting registered. View in Meetings" read as a tab switch; the Meetings badge read as "unread"; "Not applied ... tasks the person may see" read as "assigned to the person"; "three users" versus four people; SCR-18 missing; "disabled" versus "absent"; the stale "Look up"; Who can see this placed differently.

**Other findings:** SCR-03 helper paragraph outranks the field and a number pad cannot type spaces; gate has no exit and no Dismiss; "Process" retry button above the reason; SCR-04 "Updated" tag limited to one field; History rows for role changes; SCR-09 Save disabled when only the apply-to-tasks switch is on; SCR-10 rows move only after Done; Ask Stretch buttons collide in name with History and the New tag; Error Try again replaces or adds a card; SCR-15 for a non-leader executive has a Save that can never enable; SCR-16 back destinations; SCR-17 "replaces"; SCR-19 Done versus Cancel; Meetings registered by others and the New tag; today as a constant.

##### Goldfish 1, round 6 (fresh session; given only E-DA v6)

**Verdict: Substantial**, in the reviewer's words "I could build roughly 80 percent of this tomorrow". The remaining findings were small contradictions, wrong examples and a few undefined behaviors.

**Three most important problems**
1. The visibility policy is a product decision that the spec flags itself (task text from executives-only meetings is visible to anyone who may see the task; "Update on Oct 14").
2. Some actions completed silently: registering from the Organization tab showed nothing.
3. Internal contradictions and wrong examples: Try again versus the Ask button rule; orange outside the banner; Sam Rivera listed as a member removed from a task; Jordan's Zoom state; "Done" meaning four things; Stretch items mixed into baseline layouts; Cancel versus Close.

**Other findings:** the Flow 4 role table was not self-contained; "New" meant three things; the "Updated" tag listed at most two fields; task rows in a meeting showed no state; the Reconnect Zoom action on the meeting screen had no destination; "Processing again" was nearly unreachable; the SCR-09 example contradicted the seed data; the SCR-10 button said Done while SCR-09 said Save; a stale Look up reference; a garbled sentence in SCR-08's rationale; Leave versus Demo only order; the diagram missed two arrows.

**Disposition:** every item above except the visibility policy was fixed in v7. The policy is recorded as assumption 5 for the team.

---

### Exhibit G-DB: Summary of all Goldfish 2 output (product quality audit of E-DA)

**Who.** Goldfish 2 was three brand-new sessions acting as a Product Quality Auditor, each given the current E-DA, the Project Proposal deck text, the StoryMap's cards and image, and the look-and-feel preference. Each listed discrepancies under Coverage, Conflicts (with the look and feel or Apple's guidelines) and Extras (anything the inputs do not require, including hardening and standard supporting flows).

| Round | Version reviewed | Verdict | Main findings |
| --- | --- | --- | --- |
| 1 | v4 | Substantial | Zoom was only a repair screen, not a required step; no reaction to a failure for whoever added the meeting; thin processing report; missing "also apply to tasks" choice; no leave action for the leader; three equal blue buttons; extra colors; a redundant sheet-then-alert; errors that vanish after five seconds; a forced tab switch and animation; Add member by email is outside the StoryMap |
| 2 | v5 | Substantial | All 16 cards mapped to screens; remaining: a count that could include an executives-only task; data that contradicted itself; a stale button reference; red used for actions the color rule did not allow; the gate had no exit; the "View in Meetings" line contradicted "no tab switching"; unreachable failure states |
| 3 | v6 | Substantial | Every card that needs interaction has a screen except organization creation and choice; more colors than one accent; contrast; custom error line; silent success from the Organization tab; scripted failures made the main flow look broken; whole rows not tappable; Proposal items left out |

**How the design changed.** Zoom connection became a required gate (SCR-18) with a stand-in sign-in; the processing report gained tasks found, items left out and not-applied assignments, filtered by role; the meeting badge and the "For you" tag give whoever added a meeting or a task a signal; the visibility sheet gained "also apply to tasks"; Add member and the Stretch extras were trimmed or labeled; the palette was reduced to red for problems, orange for the banner, and gray otherwise; confirmations were unified; scripted failures moved behind Demo only switches; whole rows became tappable; and the Organization-tab registration shows a plain line.

**What stays on purpose.** The Proposal items the StoryMap excludes (scheduling and calendar, file upload and organizing, editing summaries, push notifications, chat integrations, points) are listed in Section 2 with the reason. Creating and choosing organizations is not designed, so the founder-becomes-leader and cross-organization rules are not visible in this prototype. The demo scaffolding is labeled as test scaffolding, not product scope. The loop was stopped after round 3 for time; the final round's items were fixed in v7 without a fourth audit.

**Later changes.** After this audit, E-DA moved to v8 and v9 because of Goldfish 3's review of the mockups (G-DC), with small wording and control changes. Goldfish 2 did not audit those two versions against the Proposal and the StoryMap.

#### Round records

These are condensed records of each fresh reviewer's report (the reviewers' full replies were returned to the coordinating session and not kept as files); each record lists the verdict, the main problems and the other findings.

##### Goldfish 2, round 1 (Product Quality Auditor; given E-DA v4, the Proposal, the StoryMap and the look-and-feel)

**Verdict: Substantial.** The core path (connect, register, status, summary, tasks, ask, controls) is covered end to end. The gaps are the Zoom-gated account step, several report and notice moments, and Proposal items with no design and no "Left out" entry.

###### A. Coverage gaps
- SM-01: Zoom is a required step before an account is active; the spec only offers a repair screen after the person is in. "Not connected" is never prompted.
- SM-07: reconnecting Zoom does not visibly restart the meeting.
- SM-04 and SM-07: the final error is meant to be reported to whoever added the meeting; the spec shows only a passive Problem status.
- SM-05: the processing report is thin (no count of new tasks, no problems list).
- SM-09 and SM-10: ineligible or ambiguous assignees "are reported"; nowhere does a person learn that.
- SM-09 step 6: the optional "also apply to the tasks this meeting created" choice is missing from SCR-09.
- SM-16: the leader cannot leave before handing over (no leave action); transferring to an ordinary member takes two steps.
- SM-02, SM-06, SM-08: organization choice and founding are not designed (deliberate).
- SM-02 and SM-04: what later occurrences of a recurring meeting look like.
- SM-14 (Stretch): the Stretch version of Ask is not described; no way to remove a saved conversation.
- Proposal: event scheduling and calendar view; editing summaries, file upload and file organization; knowing a task is completed; notification for delegated tasks; points system and third-party event tracking (not named in "Left out").

###### B. Conflicts with the look-and-feel or Apple HIG
- Three equal filled blue buttons on Welcome against one accent and one prominent button.
- Extra colors (green, red, orange) on top of blue; blue on non-tappable status text; low contrast of small gray, green and orange text.
- Action sheet followed by an alert is redundant; "Confirm" is not a specific verb.
- Error lines that vanish after five seconds.
- Forced tab switch and highlight animation after registering.
- Square-and-pencil as a "opens a sheet" marker is non-standard.
- Connect Zoom link inside the Register sheet closes it and discards input without the Discard prompt.
- Long segmented labels truncate at larger sizes.
- Welcome tagline and app name read as a splash.
- Absent versus disabled used inconsistently.
- Row density.

###### C. Extras not required by the Proposal or StoryMap
- Sign-in stand-in and user switching; the Demo only section.
- Add member by email (the StoryMap puts a full membership-management interface out of scope).
- Design detail beyond the cards: the Not found screen, absent versus disabled rules, Retrying state, two-minute timeout, one-question rule, polling, 1,000-character limit with counter, My tasks remembered choice, "+N" and same-first-name rule.
- Current state block on Source (SM-15 is about the answer).
- Assignment changes recorded in History.

##### Goldfish 2, round 2 (Product Quality Auditor; given E-DA v5, the Proposal, the StoryMap and the look-and-feel)

**Verdict: Substantial**, but the auditor found that all 16 StoryMap cards map to screens and the traceability table holds. Remaining issues: contradictions inside the spec, a count leak, some hardening the spec says it excludes, and a few look-and-feel and HIG conflicts.

###### A. Coverage
- Proposal items with no screen: editing summaries, uploading and organizing files; event scheduling and calendar display (Section 2 should cite the exact StoryMap exclusion); notification for delegated tasks only as a badge; completion known only from later meetings (consistent with SM-10).
- SM-06 founding and SM-02 organization selection have no UI (acknowledged).
- The failure paths exist but are unreachable in the prototype (sign-in sheet always succeeds; no scripted failure for Try again, Ask or Save).
- SCR-05 "Tasks found" and "Items left out" counts are not filtered by role and could include an executives-only task (breaks rule 13 and SM-06).
- SCR-05 has no meeting time; departments appear nowhere.
- Data inconsistency: the General meeting report says "3 new" but four tasks came from it.
- The "Not applied" example names "Chris", yet the task shows Jordan, Jordan's passage and answer.
- Tags cover only Updated state, due date and people, not overview or to-dos.

###### B. Conflicts
- A second accent (orange) in the banner and Zoom row; custom tags and cards with fixed fills may not adapt to dark mode; six non-problem states all gray and low contrast.
- A chevron on rows that open a sheet signals a push on iOS.
- Rows capped at three lines versus wrapping under Dynamic Type; segmented labels may truncate.
- The numeric keypad has no Return key and no way to reach Title.
- SCR-20 gate has no exit.
- SCR-15 Stretch sheet shows Save that can never enable when the only action is Remove.
- "Discard changes?" should be an action sheet.
- Red used for Leave, Transfer and Remove although rule 14 limits red to problems and overdue.
- "No extra message on success" versus the "Meeting registered" line.
- Rule 8 mentions a Look up button that no longer exists.
- Try again disabled versus absent for the same case; "Try again" used for three different things.
- Screen ids jump from SCR-17 to SCR-19.

###### C. Extras
- Demo scaffolding (Welcome, Demo only section, scripted timers) is not product scope.
- Information hiding beyond SM-06 (rules 12 and 13, Not found), polling, timeouts, one-question rule, character limit, Retrying state, search threshold, conversation delete, Reconnect while connected, All/My switch and overdue marking, a second registration entry point, assignment entries in History, Members list visible to members.
- Members, Person, Leave, Remove and Transfer sit close to the StoryMap's out-of-scope "full membership-management interface" (Stretch parts are marked).

##### Goldfish 2, round 3 (Product Quality Auditor; given E-DA v6, the Proposal, the StoryMap and the look-and-feel)

**Verdict: Substantial.** Every StoryMap card that needs a person to interact has a designed screen, except the organization-creation and organization-choice parts of SM-06 and SM-02. The larger gaps are against the Proposal, which the spec leaves out on purpose and cites.

###### A. Coverage
- SM-06 founding and SM-02 organization choice have no UI (acknowledged); SM-01 has no "Zoom account does not match" message; the report omits departments and tentative or ambiguous assignees; stuck Waiting or Processing meetings have no "taking longer" state; the error to the person who added the meeting is only a badge; Ask answers only on three keywords.
- Proposal items left out and cited: scheduling and calendar, editing summaries and files, marking work done, push notifications, chat integrations, points, leadership handover in the baseline.

###### B. Conflicts
- More colors than one accent; low contrast of gray status and tags; a custom red line instead of system patterns; silent success from the Organization tab; whole rows not tappable (Manage, Assign); gray tappables and buttons in the body (SCR-18, SCR-20); a long wrapping title on SCR-09; Cancel versus Close on view-only sheets; Try again versus the Ask button; mixed confirmation styles.

###### C. Extras
- Demo scaffolding and scripted failures in the main flow ("the hero flow will look broken"); polling, timeouts and limits; overdue marking, All/My switch, History entries for assignment changes, read-only People list, Reconnect while connected, example questions, title override, duplicate entry points, the badge shown to all executives (the audience is an open decision), Start over and delete in Stretch.

**Disposition in v7:** scripted failures moved behind Demo only switches; Ask got a "decid" answer; whole rows tappable; SCR-09 title shortened; Done on view-only sheets; silent success fixed; contrast wording tightened; the rest are accepted exclusions or open decisions cited in the spec.

---

### Exhibit E-DB: Screen Mockups for Usability Testing (index)

The 242 screens are in the repository folder [docs/ux/screens](https://github.com/JackTaylor42/Ingenious/tree/main/docs/ux/screens) (`svg/` for the vector files, `png/` for previews). The flow map below is [flow-map.svg](https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/flow-map.svg).

![UI/UX flow map](https://github.com/JackTaylor42/Ingenious/blob/main/docs/ux/screens/flow-map.png?raw=true)

**Source:** E-DA version 9 (UX interactions specification). **Files:** 242 SVG files in `docs/ux/screens/svg/`, one per screen state, iPhone portrait 390 by 844 points; PNG previews of every file are in `docs/ux/screens/png/`; everything is produced by `docs/ux/screens/gen_screens.py`.

**Conventions.** Each file is a standalone, minimal, low-fidelity screen with no arrows, callouts or annotations. Tab roots use a large title; pushed screens use a short inline title that names the kind of screen ("Meeting", "Task", "Source", "History", "People", "Processing details", "Zoom connection") with the item's full name as the first line of content, and a short Back label naming the screen or tab it came from (it falls back to "Back" when the full label would crowd the centered title). Sheets show a grabber, Cancel at top left and the confirming action at top right (plain secondary-label text when disabled) over a dimmed strip of the screen behind; the Register form is an inset grouped form with the label at the left of each row. Blue is used only on tappable things, red only for problems, overdue and destructive actions (plus the Meetings tab badge, which counts Problem meetings), and orange only for the banner fill and the warning symbol. The Tasks tab badge is dark gray because E-DA allows red only for those three meanings; switches are green when on (system color). Empty, error and Not found states share one pattern: a centered symbol, one sentence and, where it helps, one blue button. Rows that push show a right chevron; rows that expand in place show a down chevron that turns up when open. Symbols are simple line stand-ins for the SF Symbols named in E-DA rule 14; in SCR-05, "Not applied" and the zero-count "Tasks found" row use a neutral gray circle with a dash as a stand-in, because E-DA names symbols only for good, failed and waiting rows, and "Registered by" has no symbol. Rows are at least 60 points tall and every tappable control at least 44 points (segmented controls are drawn 44 points tall; the Ask button is a 64 by 44 pill); text wraps instead of truncating, and tag text is in the primary label color. A full-width pink line under the navigation bar is the failure line with its Dismiss button; a disabled button keeps secondary-label text with a thin outline. A screen that is longer than the phone is drawn in full and the viewport clips it at the tab bar; a thin scroll indicator sits at the right edge and a second file with the suffix `-scrolled` shows the same screen scrolled to its end, with content running up under a navigation bar that is a 92 percent white fill with a hairline. Ask threads are shown scrolled so the newest card is visible. Four screens (Tasks, a Ready meeting, a task and an answered question) are also drawn at an accessibility text size, about 1.5 times larger. Dates show month and day only, "today" is Oct 16, and meetings whose time E-DA does not give are shown at 6:00 PM, the General meeting's time. States marked Stretch are not part of the baseline build. Interactions are not described here; E-DA does that.
| File | Screen | State or role | E-DA section |
| --- | --- | --- | --- |
| `SCR-01-welcome.svg` | SCR-01 | Welcome, starting roles | §8 SCR-01; §5.1 |
| `SCR-01-welcome-jordan-executive.svg` | SCR-01 | Welcome after the leader made Jordan Lee an executive (current roles shown) | §8 SCR-01; §5.1 |
| `SCR-02-list-empty.svg` | SCR-02 | Empty: no meetings yet (symbol, sentence, blue button) | §8 SCR-02 States; §3 rule 8 |
| `SCR-02-list-error.svg` | SCR-02 | Error: "Couldn't load this." with Try again | §3 rule 8 |
| `SCR-02-list-executive.svg` | SCR-02 | Executive (Alex or Sam), starting data, Meetings badge 2, no banner | §8 SCR-02; §3 rules 14, 16; §5.2, 5.3 |
| `SCR-02-list-executive-banner.svg` | SCR-02 | Executive, with the "Zoom needs reconnecting" banner row | §8 SCR-02; §7 Flow 1 |
| `SCR-02-list-executive-fundraiser-ready.svg` | SCR-02 | Executive, after Fundraiser planning became Ready (badge still 2) | §5.3 Meeting status; §8 SCR-02 |
| `SCR-02-list-executive-just-registered.svg` | SCR-02 | Executive, after registering 987 654 321: row tagged Just registered, Waiting for transcript, at its date position | §7 Flow 2; §8 SCR-02; §5.3 Registering |
| `SCR-02-list-executive-just-registered-scrolled.svg` | SCR-02 | Executive, after registering 987 654 321: row tagged Just registered, Waiting for transcript, at its date position, scrolled to the end of the screen | §7 Flow 2; §8 SCR-02; §5.3 Registering |
| `SCR-02-list-executive-refreshing.svg` | SCR-02 | Executive, pull to refresh: the list pulled down a little with the system spinner above the first row | §3 rule 9 |
| `SCR-02-list-loading.svg` | SCR-02 | Loading: centered spinner | §3 rule 8 |
| `SCR-02-list-member.svg` | SCR-02 | Member (Jordan), starting data, Meetings badge 1, no executives-only meeting, no banner | §8 SCR-02; §3 rule 13; §5.3 Badges |
| `SCR-02-list-member-banner.svg` | SCR-02 | Member, with the banner row | §8 SCR-02; §7 Flow 1 |
| `SCR-02-list-member-no-badge.svg` | SCR-02 | Member (Jordan) after Volunteer social became Ready: no Meetings badge; Tasks badge 1 | §3 rule 16; §5.3 |
| `SCR-03-register-discard.svg` | SCR-03 | Executive, unsaved changes: Cancel pressed, action sheet Discard Changes / Keep Editing | §3 rule 11 |
| `SCR-03-register-error-already-registered.svg` | SCR-03 | Member, error under the number field: already registered | §8 SCR-03 States |
| `SCR-03-register-error-connection.svg` | SCR-03 | Member, failure not about the number: red line under the navigation bar | §3 rule 10; §8 SCR-03 States |
| `SCR-03-register-error-not-host.svg` | SCR-03 | Member, error under the number field: not the host | §8 SCR-03 States |
| `SCR-03-register-error-personal-number.svg` | SCR-03 | Executive, error under the number field: personal meeting number | §8 SCR-03 States |
| `SCR-03-register-error-unknown.svg` | SCR-03 | Executive, error under the number field (hint hidden): unknown to Zoom | §8 SCR-03 States |
| `SCR-03-register-error-zoom-not-connected.svg` | SCR-03 | Executive, error under the number field: Zoom isn't connected, with the Connect Zoom row (blue, chevron) | §8 SCR-03 States; §3 rule 3; §5.1 Zoom link state |
| `SCR-03-register-executive-after-zoom-connected.svg` | SCR-03 | Executive, back on the form after connecting Zoom inside the sheet: typed values and choice kept, error gone | §8 SCR-03 States; §8 SCR-16 States |
| `SCR-03-register-executive-empty.svg` | SCR-03 | Executive, empty form (gray placeholder "9 to 11 digits", Register disabled), Who can see it control shown | §8 SCR-03 |
| `SCR-03-register-executive-executives-only.svg` | SCR-03 | Executive, Executives only chosen (no extra line) | §8 SCR-03 |
| `SCR-03-register-executive-filled.svg` | SCR-03 | Executive, number and title filled (Register enabled) | §8 SCR-03; §5.3 Registering |
| `SCR-03-register-executive-registering.svg` | SCR-03 | Executive, registering: spinner in place of Register, fields locked | §8 SCR-03 States |
| `SCR-03-register-executive-title-keyboard.svg` | SCR-03 | Executive, typing the title: text keyboard open, Register enabled | §8 SCR-03 |
| `SCR-03-register-executive-typing.svg` | SCR-03 | Executive, typing the number: number pad open with the Done bar above it, Register still disabled (7 digits) | §8 SCR-03 |
| `SCR-03-register-member-empty.svg` | SCR-03 | Member, empty form (Register disabled), plain visibility line, no control | §8 SCR-03 |
| `SCR-03-register-member-filled.svg` | SCR-03 | Member, number filled, title left empty (Register enabled) | §8 SCR-03 |
| `SCR-04-detail-error.svg` | SCR-04 | Error: "Couldn't load this." with Try again | §3 rule 8 |
| `SCR-04-detail-loading.svg` | SCR-04 | Loading: centered spinner | §3 rule 8 |
| `SCR-04-detail-problem-lostzoom-executive.svg` | SCR-04 | Problem (Zoom access lost), executive who did not register it: Process again disabled with reason | §3 rule 17; §3 rule 12 |
| `SCR-04-detail-problem-lostzoom-member.svg` | SCR-04 | Problem (Zoom access lost), member who did not register it: reason only | §3 rule 17 |
| `SCR-04-detail-problem-lostzoom-registrant.svg` | SCR-04 | Problem (Zoom access lost), registrant (Jordan, a member): Reconnect Zoom row (blue, chevron), no Process again | §3 rules 3, 17; §7 Flow 4 |
| `SCR-04-detail-problem-nozoom-executive.svg` | SCR-04 | Problem (no transcript), executive who did not register it (Sam): Process again (Drawn the same as the registrant view because E-DA gives both the same action) | §3 rule 17; §7 Flow 4 |
| `SCR-04-detail-problem-nozoom-member.svg` | SCR-04 | Problem (no transcript), member: reason only, no action | §3 rule 17; §3 rule 12 |
| `SCR-04-detail-problem-nozoom-processing-again.svg` | SCR-04 | Problem (no transcript), executive: Process again tapped, spinner on the button | §8 SCR-04 Actions |
| `SCR-04-detail-problem-nozoom-registrant.svg` | SCR-04 | Problem (no transcript), registrant (Alex): Process again | §3 rule 17; §7 Flow 4; §8 SCR-04 Problem |
| `SCR-04-detail-problem-start-error.svg` | SCR-04 | Problem, executive: Process again could not be started, red line with Dismiss | §8 SCR-04 States |
| `SCR-04-detail-processing-alumni-executive.svg` | SCR-04 | Processing, Alumni mixer after Process again, executive | §5.3 Meeting status; §8 SCR-04 Actions |
| `SCR-04-detail-processing-executive.svg` | SCR-04 | Processing, Fundraiser planning, executive | §8 SCR-04 Processing |
| `SCR-04-detail-processing-member.svg` | SCR-04 | Processing, member | §8 SCR-04 Processing |
| `SCR-04-detail-processing-volunteer-member.svg` | SCR-04 | Processing, Volunteer social after Zoom was reconnected, member (Jordan) | §5.3 Meeting status; §8 SCR-04 |
| `SCR-04-detail-ready-alumni-executive.svg` | SCR-04 | Ready, Alumni mixer after Process again succeeded, executive | §5.3 Meeting status; §8 SCR-04 |
| `SCR-04-detail-ready-fundraiser-executive.svg` | SCR-04 | Ready, Fundraiser planning after it finished processing, executive | §5.3 Meeting status; §8 SCR-04 |
| `SCR-04-detail-ready-general-executive.svg` | SCR-04 | Ready, General meeting, executive: four tasks tagged New, summary, Processing details, Executive controls | §8 SCR-04 Ready; §5.2 |
| `SCR-04-detail-ready-general-executive-large-text.svg` | SCR-04 | Ready, General meeting, executive, at an accessibility text size (about 1.5 times larger) | §3 rules 5, 15; §8 SCR-04 Ready |
| `SCR-04-detail-ready-general-executive-large-text-scrolled.svg` | SCR-04 | Ready, General meeting, executive, at an accessibility text size (about 1.5 times larger), scrolled to the end of the screen | §3 rules 5, 15; §8 SCR-04 Ready |
| `SCR-04-detail-ready-general-executive-scrolled.svg` | SCR-04 | Ready, General meeting, executive: four tasks tagged New, summary, Processing details, Executive controls, scrolled to the end of the screen | §8 SCR-04 Ready; §5.2 |
| `SCR-04-detail-ready-general-member.svg` | SCR-04 | Ready, General meeting, member: no Executive controls | §8 SCR-04 Roles; §3 rule 12 |
| `SCR-04-detail-ready-general-member-no-tasks.svg` | SCR-04 | Ready, General meeting, member, after its tasks became Executives only: "No tasks to show for this meeting." | §8 SCR-04 Ready; §3 rule 13 |
| `SCR-04-detail-ready-general-member-scrolled.svg` | SCR-04 | Ready, General meeting, member: no Executive controls, scrolled to the end of the screen | §8 SCR-04 Roles; §3 rule 12 |
| `SCR-04-detail-ready-volunteer-member.svg` | SCR-04 | Ready, Volunteer social after Zoom was reconnected, member (Jordan); empty Decisions and People lists are not drawn | §5.3 Meeting status; §8 SCR-04 Ready |
| `SCR-04-detail-ready-weekly-executive.svg` | SCR-04 | Ready, Weekly exec meeting (Executives only tag after the date), executive: Updated task with "Changed" line, New task | §8 SCR-04 Layout, Ready; §5.2 |
| `SCR-04-detail-ready-weekly-executive-from-source.svg` | SCR-04 | Weekly exec meeting pushed from a Source origin row: Ask tab selected, Back label "Source" | §3 rule 2; §8 SCR-12 Actions |
| `SCR-04-detail-ready-weekly-executive-from-source-scrolled.svg` | SCR-04 | Weekly exec meeting pushed from a Source origin row: Ask tab selected, Back label "Source", scrolled to the end of the screen | §3 rule 2; §8 SCR-12 Actions |
| `SCR-04-detail-ready-weekly-executive-from-task.svg` | SCR-04 | Weekly exec meeting pushed from a task's "Where this came from": Tasks tab selected, Back label "Task" | §3 rule 2; §8 SCR-07 Actions |
| `SCR-04-detail-ready-weekly-executive-from-task-scrolled.svg` | SCR-04 | Weekly exec meeting pushed from a task's "Where this came from": Tasks tab selected, Back label "Task", scrolled to the end of the screen | §3 rule 2; §8 SCR-07 Actions |
| `SCR-04-detail-ready-weekly-executive-scrolled.svg` | SCR-04 | Ready, Weekly exec meeting (Executives only tag after the date), executive: Updated task with "Changed" line, New task, scrolled to the end of the screen | §8 SCR-04 Layout, Ready; §5.2 |
| `SCR-04-detail-waiting-executive.svg` | SCR-04 | Waiting for transcript, Open house planning, executive | §8 SCR-04 Waiting |
| `SCR-04-detail-waiting-just-registered.svg` | SCR-04 | Waiting for transcript, the meeting just registered (Ingenious planning session), executive | §7 Flow 2; §8 SCR-04 |
| `SCR-04-detail-waiting-member.svg` | SCR-04 | Waiting for transcript, member (no Executive controls) | §8 SCR-04 Waiting |
| `SCR-05-details-error.svg` | SCR-05 | Error: "Couldn't load this." with Try again | §3 rule 8 |
| `SCR-05-details-loading.svg` | SCR-05 | Loading: centered spinner | §3 rule 8 |
| `SCR-05-details-problem-lostzoom-executive.svg` | SCR-05 | Failed meeting (Zoom access lost), executive who did not register it: Process again disabled with reason | §8 SCR-05; §3 rule 17 |
| `SCR-05-details-problem-lostzoom-member.svg` | SCR-05 | Failed meeting (Zoom access lost), member who did not register it: reason only | §8 SCR-05 Roles; §3 rule 17 |
| `SCR-05-details-problem-lostzoom-registrant.svg` | SCR-05 | Failed meeting (Zoom access lost), registrant (Jordan): single Reconnect Zoom row (blue, chevron) below the rows | §8 SCR-05; §3 rules 3, 17 |
| `SCR-05-details-problem-nozoom-executive.svg` | SCR-05 | Failed meeting (no transcript), executive who did not register it (Sam): Process again below the rows (Drawn the same as the registrant view because E-DA gives both the same action) | §8 SCR-05; §3 rule 17 |
| `SCR-05-details-problem-nozoom-member.svg` | SCR-05 | Failed meeting (no transcript), member: reason only, no action | §8 SCR-05 Roles; §3 rule 17 |
| `SCR-05-details-problem-nozoom-processing-again.svg` | SCR-05 | Failed meeting, Process again tapped: spinner on the button | §8 SCR-05 States |
| `SCR-05-details-problem-nozoom-registrant.svg` | SCR-05 | Failed meeting (no transcript), registrant: red triangle on the failed row, neutral dash symbol on the zero-count row, Process again below the rows | §8 SCR-05; §3 rule 17 |
| `SCR-05-details-problem-start-error.svg` | SCR-05 | Failed meeting, Process again could not be started: red line with Dismiss | §8 SCR-05 States |
| `SCR-05-details-processing.svg` | SCR-05 | Processing: transcript stored, summary in progress | §8 SCR-05 |
| `SCR-05-details-ready-general.svg` | SCR-05 | Ready meeting (General meeting): every row starts with its symbol; 4 created 0 changed, items left out, not applied | §8 SCR-05; §5.2 Processing report |
| `SCR-05-details-ready-general-member-restricted.svg` | SCR-05 | Ready meeting (General meeting), member, after its tasks became Executives only: 0 created, 0 changed and no Not applied row (Reachable by turning the switch on in SCR-09; the left-out row stays because it is not about a task) | §8 SCR-05 Layout; §3 rule 13; §8 SCR-09 Layout |
| `SCR-05-details-ready-weekly-executive.svg` | SCR-05 | Ready meeting (Weekly exec meeting), executive: 1 created, 1 changed; no left-out rows | §8 SCR-05; §5.2 |
| `SCR-05-details-waiting.svg` | SCR-05 | Waiting for transcript: clock symbols on the waiting rows | §8 SCR-05 Reasons |
| `SCR-06-tasks-all-empty.svg` | SCR-06 | Empty: All tasks, none at all | §8 SCR-06 States |
| `SCR-06-tasks-all-executive.svg` | SCR-06 | All tasks, executive, Done collapsed (count 1, down chevron), overdue in red, Executives only tag | §8 SCR-06; §3 rules 3, 14 |
| `SCR-06-tasks-all-executive-done-expanded.svg` | SCR-06 | All tasks, executive, Done expanded (chevron turned up) | §8 SCR-06 |
| `SCR-06-tasks-all-executive-for-you.svg` | SCR-06 | All tasks, executive (Sam) after Prepare the sponsor pitch appeared: row tagged For you | §3 rule 16; §5.3 Badges |
| `SCR-06-tasks-all-executive-large-text.svg` | SCR-06 | All tasks, executive, at an accessibility text size (about 1.5 times larger): rows grow and wrap | §3 rules 5, 15; §8 SCR-06 |
| `SCR-06-tasks-all-executive-large-text-scrolled.svg` | SCR-06 | All tasks, executive, at an accessibility text size (about 1.5 times larger): rows grow and wrap, scrolled to the end of the screen | §3 rules 5, 15; §8 SCR-06 |
| `SCR-06-tasks-all-member.svg` | SCR-06 | All tasks, member (no executives-only task) | §8 SCR-06 Roles |
| `SCR-06-tasks-all-member-for-you.svg` | SCR-06 | All tasks, member (Jordan) after Recruit volunteers appeared: row tagged For you (tab badge already cleared) | §3 rule 16; §5.3 Badges |
| `SCR-06-tasks-all-none-open.svg` | SCR-06 | All tasks, none open: "Nothing open." and the Done group | §8 SCR-06 States |
| `SCR-06-tasks-error.svg` | SCR-06 | Error: "Couldn't load this." with Try again | §3 rule 8 |
| `SCR-06-tasks-loading.svg` | SCR-06 | Loading: centered spinner | §3 rule 8 |
| `SCR-06-tasks-my-empty.svg` | SCR-06 | Empty: My tasks, none at all | §8 SCR-06 States |
| `SCR-06-tasks-my-executive.svg` | SCR-06 | My tasks, executive (Alex); Done count 0 has no chevron | §8 SCR-06 |
| `SCR-06-tasks-my-member.svg` | SCR-06 | My tasks, member (Jordan) | §8 SCR-06 |
| `SCR-06-tasks-my-none-open.svg` | SCR-06 | My tasks, none open: "Nothing open is assigned to you." and the Done group | §8 SCR-06 States |
| `SCR-07-task-av-overdue-executive.svg` | SCR-07 | Confirm the AV rental (Open, overdue Oct 15 in red), executive, History · 1 entry | §8 SCR-07; §3 rule 14 |
| `SCR-07-task-av-overdue-executive-scrolled.svg` | SCR-07 | Confirm the AV rental (Open, overdue Oct 15 in red), executive, History · 1 entry, scrolled to the end of the screen | §8 SCR-07; §3 rule 14 |
| `SCR-07-task-email-done-member.svg` | SCR-07 | Send the follow-up email (Done, no to-dos), member, History · 1 entry | §8 SCR-07; §5.2 |
| `SCR-07-task-error.svg` | SCR-07 | Error: "Couldn't load this." with Try again | §3 rule 8 |
| `SCR-07-task-loading.svg` | SCR-07 | Loading: centered spinner | §3 rule 8 |
| `SCR-07-task-pitch-executive.svg` | SCR-07 | Prepare the sponsor pitch (scripted, from Fundraiser planning), executive (Sam) | §5.3 Meeting status; §8 SCR-07 |
| `SCR-07-task-pitch-executive-scrolled.svg` | SCR-07 | Prepare the sponsor pitch (scripted, from Fundraiser planning), executive (Sam), scrolled to the end of the screen | §5.3 Meeting status; §8 SCR-07 |
| `SCR-07-task-speaker-executive.svg` | SCR-07 | Book the alumni speaker (scripted, from Alumni mixer), executive (Sam) | §5.3 Meeting status; §8 SCR-07 |
| `SCR-07-task-speaker-executive-scrolled.svg` | SCR-07 | Book the alumni speaker (scripted, from Alumni mixer), executive (Sam), scrolled to the end of the screen | §5.3 Meeting status; §8 SCR-07 |
| `SCR-07-task-sponsor-executive.svg` | SCR-07 | Review sponsor contracts (Executives only tag after the name), executive, History · 1 entry | §8 SCR-07; §5.2 |
| `SCR-07-task-sponsor-executive-scrolled.svg` | SCR-07 | Review sponsor contracts (Executives only tag after the name), executive, History · 1 entry, scrolled to the end of the screen | §8 SCR-07; §5.2 |
| `SCR-07-task-tshirts-no-people-executive.svg` | SCR-07 | Order T-shirts after everyone was unassigned: "No one is assigned yet.", executive | §8 SCR-07; §8 SCR-10 |
| `SCR-07-task-tshirts-no-people-executive-scrolled.svg` | SCR-07 | Order T-shirts after everyone was unassigned: "No one is assigned yet.", executive, scrolled to the end of the screen | §8 SCR-07; §8 SCR-10 |
| `SCR-07-task-venue-after-assign-executive.svg` | SCR-07 | Book the venue after Jordan Lee was assigned: two people, History · 3 entries, executive | §8 SCR-07; §8 SCR-08 |
| `SCR-07-task-venue-after-assign-executive-scrolled.svg` | SCR-07 | Book the venue after Jordan Lee was assigned: two people, History · 3 entries, executive, scrolled to the end of the screen | §8 SCR-07; §8 SCR-08 |
| `SCR-07-task-venue-executive.svg` | SCR-07 | Book the venue (In progress), executive: Assign, both origins tappable, History · 2 entries, Executive controls | §8 SCR-07; §5.2 |
| `SCR-07-task-venue-executive-from-meeting.svg` | SCR-07 | Book the venue pushed from a meeting: Meetings tab selected, Back label "Meeting" | §3 rule 2; §8 SCR-04 Actions |
| `SCR-07-task-venue-executive-from-meeting-scrolled.svg` | SCR-07 | Book the venue pushed from a meeting: Meetings tab selected, Back label "Meeting", scrolled to the end of the screen | §3 rule 2; §8 SCR-04 Actions |
| `SCR-07-task-venue-executive-from-source.svg` | SCR-07 | Book the venue pushed from a Source with Open task: Ask tab selected, Back label "Source" | §3 rule 2; §8 SCR-12 Actions |
| `SCR-07-task-venue-executive-from-source-scrolled.svg` | SCR-07 | Book the venue pushed from a Source with Open task: Ask tab selected, Back label "Source", scrolled to the end of the screen | §3 rule 2; §8 SCR-12 Actions |
| `SCR-07-task-venue-executive-large-text.svg` | SCR-07 | Book the venue, executive, at an accessibility text size (about 1.5 times larger) | §3 rules 5, 15; §8 SCR-07 |
| `SCR-07-task-venue-executive-large-text-scrolled.svg` | SCR-07 | Book the venue, executive, at an accessibility text size (about 1.5 times larger), scrolled to the end of the screen | §3 rules 5, 15; §8 SCR-07 |
| `SCR-07-task-venue-executive-scrolled.svg` | SCR-07 | Book the venue (In progress), executive: Assign, both origins tappable, History · 2 entries, Executive controls, scrolled to the end of the screen | §8 SCR-07; §5.2 |
| `SCR-07-task-venue-member.svg` | SCR-07 | Book the venue, member: no Assign, no Executive controls; hidden origin reads "Update on Oct 14" in the primary color | §8 SCR-07 Roles; §3 rule 13 |
| `SCR-07-task-venue-member-scrolled.svg` | SCR-07 | Book the venue, member: no Assign, no Executive controls; hidden origin reads "Update on Oct 14" in the primary color, scrolled to the end of the screen | §8 SCR-07 Roles; §3 rule 13 |
| `SCR-07-task-volunteers-member.svg` | SCR-07 | Recruit volunteers (scripted, from Volunteer social), member (Jordan) | §5.3 Meeting status; §8 SCR-07 |
| `SCR-08-history-after-assignment.svg` | SCR-08 | Book the venue, executive, after an assignment change: new top entry "Changed by Alex Kim · Oct 16" | §8 SCR-08 Layout |
| `SCR-08-history-error.svg` | SCR-08 | Error: "Couldn't load this." with Try again | §3 rule 8 |
| `SCR-08-history-executive.svg` | SCR-08 | Book the venue, executive: two entries collapsed (down chevrons), top entry tagged Current | §8 SCR-08; §5.2 |
| `SCR-08-history-executive-expanded.svg` | SCR-08 | Book the venue, executive: top entry expanded in place (chevron turned up) | §8 SCR-08 Actions |
| `SCR-08-history-loading.svg` | SCR-08 | Loading: centered spinner | §3 rule 8 |
| `SCR-08-history-member.svg` | SCR-08 | Book the venue, member: hidden source reads "Update on Oct 14" | §8 SCR-08 Roles; §3 rule 13 |
| `SCR-08-history-single-entry-av.svg` | SCR-08 | Confirm the AV rental, executive: one entry | §8 SCR-08 States |
| `SCR-08-history-single-entry-email.svg` | SCR-08 | Send the follow-up email, member: one entry (created as Done) | §8 SCR-08 States |
| `SCR-08-history-single-entry-pitch.svg` | SCR-08 | Prepare the sponsor pitch, executive (Sam): one entry | §5.3 Meeting status; §8 SCR-08 |
| `SCR-08-history-single-entry-speaker.svg` | SCR-08 | Book the alumni speaker, executive (Sam): one entry | §5.3 Meeting status; §8 SCR-08 |
| `SCR-08-history-single-entry-sponsor.svg` | SCR-08 | Review sponsor contracts, executive: one entry | §8 SCR-08 States |
| `SCR-08-history-single-entry-tshirts.svg` | SCR-08 | Order T-shirts, member: a task with one entry shows just its Created row | §8 SCR-08 States |
| `SCR-08-history-single-entry-volunteers.svg` | SCR-08 | Recruit volunteers, member (Jordan): one entry | §5.3 Meeting status; §8 SCR-08 |
| `SCR-08-history-tshirts-after-unassign.svg` | SCR-08 | Order T-shirts, executive, after Jordan Lee was unassigned or removed: two entries, newest is the assignment change (E-DA SCR-08 gives the "People: old → new" format; the new value reads "No one") | §8 SCR-08 Layout; §8 SCR-07 Layout |
| `SCR-09-visibility-meeting-discard.svg` | SCR-09 | Meeting, unsaved choice: Cancel pressed, action sheet Discard Changes / Keep Editing | §3 rule 11 |
| `SCR-09-visibility-meeting-error.svg` | SCR-09 | Meeting, save failed: red line "Nothing was changed." with Dismiss, sheet stays open | §8 SCR-09 States; §3 rule 10 |
| `SCR-09-visibility-meeting-general-to-everyone-switch-on.svg` | SCR-09 | General meeting saved as Executives only, changed to Everyone, switch on: the four tasks | §8 SCR-09 Layout |
| `SCR-09-visibility-meeting-general-to-executives-switch-off.svg` | SCR-09 | General meeting saved as Everyone, changed to Executives only, switch off | §8 SCR-09 Layout |
| `SCR-09-visibility-meeting-general-to-executives-switch-on.svg` | SCR-09 | General meeting changed to Executives only, switch on (green): the four tasks and the member removed | §8 SCR-09 Layout |
| `SCR-09-visibility-meeting-saving.svg` | SCR-09 | Meeting, saving: spinner in place of Save | §8 SCR-09 States |
| `SCR-09-visibility-meeting-unchanged.svg` | SCR-09 | Meeting (General meeting), saved as Everyone, switch off, nothing changed (no lines) | §8 SCR-09 |
| `SCR-09-visibility-meeting-weekly-to-everyone-switch-off.svg` | SCR-09 | Weekly exec meeting saved as Executives only, changed to Everyone, switch off | §8 SCR-09 Layout |
| `SCR-09-visibility-meeting-weekly-to-everyone-switch-on.svg` | SCR-09 | Weekly exec meeting saved as Executives only, changed to Everyone, switch on: its one task | §8 SCR-09 Layout |
| `SCR-09-visibility-task-discard.svg` | SCR-09 | Task, unsaved choice: Cancel pressed, action sheet Discard Changes / Keep Editing | §3 rule 11 |
| `SCR-09-visibility-task-error.svg` | SCR-09 | Task, save failed: red line "Nothing was changed." with Dismiss, sheet stays open | §8 SCR-09 States; §3 rule 10 |
| `SCR-09-visibility-task-saving.svg` | SCR-09 | Task, saving: spinner in place of Save | §8 SCR-09 States |
| `SCR-09-visibility-task-to-everyone.svg` | SCR-09 | Task saved as Executives only, changed to Everyone | §8 SCR-09 Layout |
| `SCR-09-visibility-task-to-executives.svg` | SCR-09 | Task changed to Executives only, one member removed: consequence lines, Save enabled | §8 SCR-09 Layout |
| `SCR-09-visibility-task-to-executives-no-removal.svg` | SCR-09 | Task (Book the venue) changed to Executives only, no member on it: "No one will be removed." (The line about recording the removal in history is left out when no one is removed, because changing visibility alone records nothing (SCR-08)) | §8 SCR-09 Layout |
| `SCR-09-visibility-task-unchanged.svg` | SCR-09 | Task (Order T-shirts), saved as Everyone, nothing changed (Save disabled, no lines) | §8 SCR-09 |
| `SCR-10-assign-discard.svg` | SCR-10 | Unsaved change: Cancel pressed, action sheet Discard Changes / Keep Editing | §3 rule 11 |
| `SCR-10-assign-done-task.svg` | SCR-10 | A Done task can be assigned: every row enabled, Jordan ticked, Save enabled (E-DA only says a Done task can be assigned, so nothing is disabled) | §8 SCR-10 Layout |
| `SCR-10-assign-editing.svg` | SCR-10 | Editing: Jordan ticked but the row stays in Others until Save; Save enabled | §8 SCR-10 Layout |
| `SCR-10-assign-error.svg` | SCR-10 | Save failed: red line "Couldn't save changes." with Dismiss, sheet stays open | §8 SCR-10 States |
| `SCR-10-assign-executives-only-task.svg` | SCR-10 | Executives-only task: ordinary members disabled with "Can't hold an executives-only task" | §8 SCR-10 Layout; §3 rule 12 |
| `SCR-10-assign-none-assigned.svg` | SCR-10 | Nobody assigned yet (all people under Others) | §8 SCR-10 |
| `SCR-10-assign-saving.svg` | SCR-10 | Saving: spinner in place of Save | §8 SCR-10 States |
| `SCR-10-assign-steady.svg` | SCR-10 | Book the venue: Alex assigned (Assigned group), others listed; Save disabled | §8 SCR-10 |
| `SCR-11-ask-answered-decided.svg` | SCR-11 | Answered for a question containing "decid", one source (Book the venue · Oct 7) | §5.3 Ask |
| `SCR-11-ask-answered-shirt.svg` | SCR-11 | Answered with one source (Order T-shirts) | §5.3 Ask |
| `SCR-11-ask-answered-sponsor-executive.svg` | SCR-11 | Answered for an executive: sponsor contracts, one source | §5.3 Ask; §8 SCR-11 Roles |
| `SCR-11-ask-answered-venue.svg` | SCR-11 | Answered with two sources ("Book the venue · Oct 14" and "· Oct 7", then the passage start) | §8 SCR-11 States; §5.3 Ask |
| `SCR-11-ask-answered-venue-large-text.svg` | SCR-11 | Answered with two sources at an accessibility text size (about 1.5 times larger) | §3 rules 5, 15; §8 SCR-11 |
| `SCR-11-ask-answered-venue-large-text-scrolled.svg` | SCR-11 | Answered with two sources at an accessibility text size (about 1.5 times larger), scrolled to the end of the screen | §3 rules 5, 15; §8 SCR-11 |
| `SCR-11-ask-empty.svg` | SCR-11 | Empty: centered line, "Try asking" heading with two example rows, input bar | §8 SCR-11 Layout; §5.3 Ask |
| `SCR-11-ask-error.svg` | SCR-11 | Error: "Couldn't get an answer." with Try again on the card | §8 SCR-11 States; §3 rule 8 |
| `SCR-11-ask-example-filled.svg` | SCR-11 | An example tapped: the field is filled, Ask enabled, nothing sent yet | §8 SCR-11 Actions |
| `SCR-11-ask-keyboard.svg` | SCR-11 | Keyboard open: input bar directly above the keyboard, tab bar behind it | §8 SCR-11 Layout |
| `SCR-11-ask-not-enough-information.svg` | SCR-11 | Not enough information, no sources (example question about the budget) | §8 SCR-11 States |
| `SCR-11-ask-not-enough-information-sponsor-member.svg` | SCR-11 | Not enough information for a member asking about sponsor contracts (no sign anything was left out) | §5.3 Ask; §8 SCR-11 Roles; §3 rule 13 |
| `SCR-11-ask-stretch-answered.svg` | SCR-11 | Stretch: Conversations and Start over, "Ask a follow-up", one Right now line, no gray follow-up note | §7 Flow 9; §8 SCR-11 (Stretch) |
| `SCR-11-ask-stretch-right-now-three.svg` | SCR-11 | Stretch: an answer with three Right now lines (one per cited task, Footnote size) (Stretch only; the question and answer text are illustrative because the scripted answers cite one task) | §8 SCR-11 States (Stretch) |
| `SCR-11-ask-stretch-thread.svg` | SCR-11 | Stretch: follow-up thread, "Ask a follow-up" field, Start over and Conversations, no baseline footnote (older cards scrolled under the title) | §7 Flow 9; §8 SCR-11 (Stretch) |
| `SCR-11-ask-thread.svg` | SCR-11 | Thread of two questions, newest at the bottom | §8 SCR-11 Layout |
| `SCR-11-ask-working.svg` | SCR-11 | Working: question with "Looking through your meetings and tasks…", Ask disabled | §8 SCR-11 States |
| `SCR-12-source-error.svg` | SCR-12 | Error: "Couldn't load this." with Try again | §3 rule 8 |
| `SCR-12-source-loading.svg` | SCR-12 | Loading: centered spinner | §3 rule 8 |
| `SCR-12-source-long-passage.svg` | SCR-12 | A longer passage: six lines, then Show more (The passage text is illustrative; the demo passages are short) | §8 SCR-12 Layout |
| `SCR-12-source-sponsor-oct14-executive.svg` | SCR-12 | Source Review sponsor contracts, recorded Oct 14, executive | §5.2 Passages |
| `SCR-12-source-tshirts-oct7.svg` | SCR-12 | Source Order T-shirts, recorded Oct 7 | §5.2 Passages |
| `SCR-12-source-venue-oct14-executive.svg` | SCR-12 | Source Book the venue, recorded Oct 14, executive: origin row tappable | §8 SCR-12; §5.2 Passages |
| `SCR-12-source-venue-oct14-member.svg` | SCR-12 | Source Book the venue, recorded Oct 14, member: origin reads "Update on Oct 14", primary color, no chevron | §8 SCR-12 Roles; §3 rule 13 |
| `SCR-12-source-venue-oct7.svg` | SCR-12 | Source Book the venue, recorded Oct 7: origin General meeting is visible to everyone | §8 SCR-12; §5.2 |
| `SCR-13-org-error.svg` | SCR-13 | Error: "Couldn't load this." with Try again | §3 rule 8 |
| `SCR-13-org-executive.svg` | SCR-13 | Executive, not the leader (Sam), no banner | §8 SCR-13 |
| `SCR-13-org-leader.svg` | SCR-13 | Leader (Alex), Zoom connected, no banner; Demo only section with switches (off) | §8 SCR-13; §5.1 |
| `SCR-13-org-leader-banner.svg` | SCR-13 | Leader with the banner and the Zoom connection row showing the orange warning symbol | §8 SCR-13; §3 rule 14 |
| `SCR-13-org-loading.svg` | SCR-13 | Loading: centered spinner | §8 SCR-13 States |
| `SCR-13-org-member.svg` | SCR-13 | Member (Jordan), no banner (all rows shown) | §8 SCR-13 Roles |
| `SCR-13-org-member-banner.svg` | SCR-13 | Member with the banner | §8 SCR-13; §7 Flow 1 |
| `SCR-13-org-not-connected.svg` | SCR-13 | Leader after Zoom link state was set to Not connected: row value Not connected with warning symbol, no banner | §5.1 Zoom link state; §8 SCR-13 |
| `SCR-13-org-registered-line.svg` | SCR-13 | Leader after registering a meeting from this tab: plain, non-tappable line "Registered. It is in your Meetings list." at the top (no symbol, no divider) | §3 rule 10; §7 Flow 2 |
| `SCR-13-org-stretch-leave-leader.svg` | SCR-13 | Stretch: leader with Leave in gray and "Transfer leadership first, in People" | §3 rule 12; §8 SCR-13 (Stretch) |
| `SCR-13-org-stretch-leave-leader-scrolled.svg` | SCR-13 | Stretch: leader with Leave in gray and "Transfer leadership first, in People", scrolled to the end of the screen | §3 rule 12; §8 SCR-13 (Stretch) |
| `SCR-13-org-stretch-leave-member.svg` | SCR-13 | Stretch: member with the red Leave Demo Student Club row above Demo only | §7 Flow 8 (Stretch); §8 SCR-13 |
| `SCR-13-org-stretch-leave-member-scrolled.svg` | SCR-13 | Stretch: member with the red Leave Demo Student Club row above Demo only, scrolled to the end of the screen | §7 Flow 8 (Stretch); §8 SCR-13 |
| `SCR-13-reset-alert.svg` | SCR-13 | Demo only: alert "Restore the demo data?" with Restore (red, bold) and Cancel (blue) | §5.1 Reset demo data; §8 SCR-13 Actions |
| `SCR-13-zoom-link-state-list.svg` | SCR-13 | Demo only: the Zoom link state list (Connected / Needs reconnecting / Not connected), Connected selected (Demo control without its own screen id in E-DA; filed under SCR-13) | §5.1 Zoom link state |
| `SCR-14-people-error.svg` | SCR-14 | Error: "Couldn't load this." with Try again | §3 rule 8 |
| `SCR-14-people-executive.svg` | SCR-14 | Executive, not the leader (Sam): no Manage rows (baseline) | §8 SCR-14 table |
| `SCR-14-people-leader.svg` | SCR-14 | Leader (Alex): Manage on every other person; own row shows (You) | §8 SCR-14 table |
| `SCR-14-people-leader-jordan-executive.svg` | SCR-14 | Leader after saving Jordan Lee as Executive: Jordan now under Executives | §7 Flow 8; §8 SCR-15 |
| `SCR-14-people-loading.svg` | SCR-14 | Loading: centered spinner | §3 rule 8 |
| `SCR-14-people-member.svg` | SCR-14 | Member (Jordan): read-only list, no Manage | §8 SCR-14 Roles |
| `SCR-14-people-stretch-after-remove.svg` | SCR-14 | Stretch: after Jordan Lee was removed from the organization (no longer listed) | §8 SCR-15 Actions (Stretch) |
| `SCR-14-people-stretch-after-transfer.svg` | SCR-14 | Stretch: after leadership moved to Jordan Lee; former leader (viewer) under Executives | §8 SCR-15 States (Stretch) |
| `SCR-14-people-stretch-executive.svg` | SCR-14 | Stretch: executive (Sam) sees Manage on ordinary members | §8 SCR-14 table (Stretch) |
| `SCR-15-alert-remove.svg` | SCR-15 | Stretch: alert "Remove Jordan Lee?" with Remove (red) and Cancel | §8 SCR-15 Actions (Stretch) |
| `SCR-15-alert-transfer.svg` | SCR-15 | Stretch: alert "Transfer leadership to Jordan Lee?" with Transfer (red) and Cancel | §8 SCR-15 Actions (Stretch) |
| `SCR-15-person-discard.svg` | SCR-15 | Unsaved role change: Cancel pressed, action sheet Discard Changes / Keep Editing | §3 rule 11 |
| `SCR-15-person-error.svg` | SCR-15 | Save failed: red line "Nothing was changed." with Dismiss | §8 SCR-15 States |
| `SCR-15-person-leader-to-executive.svg` | SCR-15 | Role changed to Executive: consequence line, Save enabled | §8 SCR-15; §3 rule 10 |
| `SCR-15-person-leader-to-member.svg` | SCR-15 | Sam Rivera changed from Executive to Member: consequence line, Save enabled | §8 SCR-15; §3 rule 10 |
| `SCR-15-person-leader-unchanged.svg` | SCR-15 | Leader viewing Jordan Lee (Member): Role control, Save disabled | §8 SCR-15 |
| `SCR-15-person-saving.svg` | SCR-15 | Saving: spinner in place of Save | §8 SCR-15 States |
| `SCR-15-person-stretch-executive.svg` | SCR-15 | Stretch: leader viewing an executive: red Transfer leadership row, Remove from organization disabled (gray) with "Set the role to Member and save first." | §8 SCR-15 (Stretch) |
| `SCR-15-person-stretch-member.svg` | SCR-15 | Stretch: leader viewing an ordinary member: red Transfer leadership and Remove from organization rows | §8 SCR-15 (Stretch) |
| `SCR-15-person-stretch-remove-only.svg` | SCR-15 | Stretch: non-leader executive viewing an ordinary member: Done, role row, red Remove from organization | §8 SCR-15 (Stretch) |
| `SCR-16-zoom-cancelled.svg` | SCR-16 | Cancelled while not connected: red line "Zoom was not connected." with Dismiss, status unchanged | §8 SCR-16 States |
| `SCR-16-zoom-cancelled-reconnect.svg` | SCR-16 | Cancelled while reconnecting: red line "Zoom was not reconnected." with Dismiss | §8 SCR-16 States |
| `SCR-16-zoom-connected.svg` | SCR-16 | Connected as Alex Kim, with Reconnect Zoom as a secondary action row (pushed from the Meetings tab) | §8 SCR-16 |
| `SCR-16-zoom-error.svg` | SCR-16 | Error: "Couldn't load this." with Try again | §3 rule 8 |
| `SCR-16-zoom-failed.svg` | SCR-16 | Failed: red line "Zoom did not confirm." with Dismiss, status unchanged | §8 SCR-16 States |
| `SCR-16-zoom-from-organization.svg` | SCR-16 | Needs reconnecting, pushed from the Organization tab (Back label and selected tab differ) | §3 rule 2; §8 SCR-16 |
| `SCR-16-zoom-in-register-sheet.svg` | SCR-16 | Not connected, pushed inside the Register a meeting sheet (sheet navigation) | §3 rule 2; §8 SCR-03 States; §8 SCR-16 |
| `SCR-16-zoom-loading.svg` | SCR-16 | Loading: centered spinner | §3 rule 8 |
| `SCR-16-zoom-needs-reconnecting.svg` | SCR-16 | Needs reconnecting, with the Reconnect Zoom button | §8 SCR-16; §7 Flow 1 |
| `SCR-16-zoom-not-connected.svg` | SCR-16 | Not connected, with the Connect Zoom button | §8 SCR-16 |
| `SCR-16-zoom-reconnected-waiting-meetings.svg` | SCR-16 | Success after reconnecting (Jordan): Connected as, plus "Meetings that were waiting on this will be tried again." | §8 SCR-16 States; §7 Flow 1 |
| `SCR-16-zoom-waiting.svg` | SCR-16 | Waiting for Zoom: spinner in place of the button | §8 SCR-16 States |
| `SCR-17-not-found.svg` | SCR-17 | Not found, reached from the Meetings list (same screen for gone and for not allowed) | §8 SCR-17; §3 rule 13 |
| `SCR-17-not-found-from-source.svg` | SCR-17 | Not found, reached from a source (only the Back label and tab differ) | §8 SCR-17; §3 rule 13 |
| `SCR-17-not-found-from-task.svg` | SCR-17 | Not found, reached from a task (only the Back label and tab differ) | §8 SCR-17; §3 rule 13 |
| `SCR-18-gate.svg` | SCR-18 | Connect Zoom gate, default | §8 SCR-18; §7 Flow 1 |
| `SCR-18-gate-cancelled.svg` | SCR-18 | Connect Zoom gate after Cancel: red line "Zoom was not connected." with Dismiss | §8 SCR-18 States |
| `SCR-18-gate-waiting.svg` | SCR-18 | Connect Zoom gate, waiting for Zoom: spinner in place of the button | §8 SCR-18 States |
| `SCR-19-conversations-empty.svg` | SCR-19 | Stretch: empty, "No saved conversations." | §8 SCR-19 States (Stretch) |
| `SCR-19-conversations-error.svg` | SCR-19 | Stretch: error, "Couldn't load this." with Try again | §3 rule 8 |
| `SCR-19-conversations-list.svg` | SCR-19 | Stretch: saved conversations, newest first, Done at top right | §8 SCR-19 (Stretch) |
| `SCR-19-conversations-loading.svg` | SCR-19 | Stretch: loading, centered spinner | §3 rule 8 |
| `SCR-19-conversations-swipe-delete.svg` | SCR-19 | Stretch: the first row swiped to reveal Delete (red) | §8 SCR-19 (Stretch) |
| `SCR-20-zoom-signin.svg` | SCR-20 | Zoom sign-in stand-in sheet: Allow and Cancel | §8 SCR-20 |
| `SCR-20-zoom-signin-over-register.svg` | SCR-20 | Stand-in sheet opened over the Register a meeting sheet (lower sheet edge visible) | §8 SCR-20 Layout |

---

### Exhibit G-DC: Summary of all Goldfish 3 output (review of the E-DB mockups against E-DA)

**Who.** Goldfish 3 was two brand-new sessions acting as a Principal Native Mobile UI/UX Developer, each given E-DA and the E-DB screens as contact sheets (four 390 by 844 point screenshots per sheet, with file names) and nothing else. Each reported contradictions with E-DA, non-native patterns, cramped, low-contrast or small-target problems, missing states and anything else a tester would stumble on.

| Round | Screens | Verdict | Main findings |
| --- | --- | --- | --- |
| 1 | 169 (E-DA v7) | Substantial | History counts that did not add up; one visibility screen staged with the wrong item; inline titles that named the item; expanding rows that looked like pushing rows; custom colors for tags, disabled buttons and switches; three different empty and error patterns; a form that was not inset grouped; many missing states (loading, in-progress spinners, recovery cells, scripted tasks, keyboard, Show more, Stretch follow-up, larger text) |
| 2 | 213 (E-DA v8) | Minor | Text matched E-DA almost word for word. Open: no file showed a task, meeting or Source pushed from another screen with the right Back label; two Stretch files not reachable with the scripted data; Ask, Try again and Show more under 44 points; gray Cancel on the Zoom sheet; no Done key on the number pad; shortened inline titles; Restore in blue; checkmarks on rows that are not successes; no loading or error files for six screens |

**How the design changed.** After round 1, E-DA became v8 and E-DB was rebuilt from 169 to 213 screens. After round 2, E-DA became v9 with seven clarifications (disabled text buttons in a bar, Restore as destructive, the Updated row's fourth line, a button on the empty Meetings screen, a digit hint and Done key on the number pad, and a disabled Remove row with its reason), and E-DB grew to 242 screens: gray state words in task detail, a plain registered line, a blue Cancel on the Zoom sheet, a 44 point Ask button, Try again and Show more, no symbol on "Registered by" and a dash symbol on "Not applied", opaque navigation bars on scrolled screens, and 29 new files (task, meeting and Source pushed from each other with their Back labels, loading and error states, History after a removal, meeting versions of the visibility sheet states, a Done task in Assign, a restricted member's processing details, pull to refresh, two more larger-text screens).

**What stays on purpose.**
- The Tasks tab badge is dark gray, because E-DA allows red only for problems, overdue and destructive actions; the Meetings badge counts problem meetings and is red.
- Welcome rows are blue names, because blue marks tappable things.
- Two Stretch files (three "Right now" lines, a long passage with Show more) are illustrative: the scripted data cannot produce them, and E-DB marks them as illustrative.
- Leave Demo Student Club (Stretch) has no alert file; E-DA does not describe the tap.
- The red failure line with its Dismiss button is a custom pattern, kept on purpose; the keyboard return key is not relabeled.

**Not re-reviewed.** The loop stopped after round 2 because the verdict was Minor and the work was due. The v9 changes and the 29 new files were checked by the generator's text-width test and by looking at the changed files, not by a third Goldfish.

#### Round records

These are condensed records of each fresh reviewer's report (the reviewers' full replies were returned to the coordinating session and not kept as files); each record lists the verdict, the main problems and the other findings.

##### Goldfish 3, round 1 (fresh session; given E-DA v7 and the 169-screen contact sheets of the first E-DB)

**Verdict: Substantial.** The screens matched the wording of E-DA almost word for word; what was found was native-look and legibility problems, a few contradictions and many missing states. This record is a short note of the findings as they were fed back to the generator, not the reviewer's full text.

**Contradictions**
- History counts did not match the tasks' entries (for example "History · 1 entry" on a task with several rows).
- One visibility screen (SCR-09) was staged with the wrong item and wrong consequences text.
- Some inline titles named the item instead of the kind of screen.

**Non-native patterns**
- Expanding rows used the same right chevron as pushing rows.
- Tags and disabled buttons used custom colors instead of system ones; switches were not system green.
- Empty and error states used different patterns on different screens.
- Form rows were not an inset grouped form.

**Legibility**
- Text close to row edges, small tags, and no larger-text examples.

**Missing states**
- Loading, in-progress spinners (Register, Process again, Save, Waiting for Zoom).
- Recovery cells of rule 17 (lost Zoom as a member or executive, no transcript as a non-registrant).
- The three scripted tasks (pitch, speaker, volunteers), Ask with keyboard open, Show more on a long passage, Stretch follow-up thread, Stretch People list after Remove, Not found from a task and from a source.

**Result:** E-DA went from v7 to v8 (wording of rules 13 and 14, example rows) and the generator was given a 27-item fix list; E-DB was regenerated as 213 screens.

##### Goldfish 3, round 2 (fresh session; given E-DA v8, INDEX.txt and the 54 contact sheets of the 213-screen E-DB)

**Verdict: Minor.** The reviewer checked every string, count, badge, role, date and data value it compared against E-DA sections 3, 5 and 8 and found them matching. What remained was a short list of control-level fixes and missing files.

**Three most important problems**
1. Navigation context is never shown: no file shows a task pushed from a meeting, a meeting pushed from a task, or either pushed from Source with the right Back label (rule 2).
2. Two Stretch files are not reachable with the scripted data (three "Right now" lines; long passage with Show more), and the Order T-shirts History after removal and the Leave tap have no file or text.
3. Small or weak controls: the text-only Ask button, "Try again" and "Show more" under 44 points; gray Cancel on the Zoom sheet reads as disabled; no Done key on the number pad; titles shortened to "Zoom conn…" and "Zoom link…".

**Contradictions (9)**
- Three-line limit broken by the Updated row's "Changed:" line; Register disabled with no digit hint; disabled Ask and Register had no outline; SCR-07 state word and symbol black but gray in rows; "Overdue Oct 15" in red not in SCR-07's layout; Registered line drawn as a status row; SCR-02 empty state said "action row" but showed a button; the two unreachable files above.

**Non-native (8)**
- No Done key on the number pad; return key labelled "return"; gray Cancel on the Zoom sheet; truncated inline titles; gray Tasks badge reads as inactive; Reset demo data and Restore in blue; Welcome rows blue without chevrons; custom red error bar (acceptable).

**Small or cramped (12 items)**
- Ask, Try again, Show more and Dismiss targets; gray-on-gray footnotes and Stretch lines; date broken across lines; separator against the input bar; a tag close to the chevron; large-text blank band; glyphs cut under the bar in scrolled files.

**Missing states (9 groups)**
- Cross-stack navigation; loading or error for SCR-12, 16, 05, 08, 14, 19; History after removal; Leave (Stretch); SCR-09 meeting variants of discard, saving and error; SCR-10 Done-task assign; SCR-05 for a member; more large-text screens; pull to refresh.

**Other**
- Remove row absent for an executive with no reason (rule 12); "Update on Oct 14" semibold like tappable rows; a checked person under Others until Save; checkmark symbols on Registered by and Not applied reading as success.

**Action taken (final pass, not re-reviewed by a further Goldfish):** E-DA v9 clarifications (rules 5, 14, 15, SCR-02, SCR-03, SCR-15) and a bounded fix pass on E-DB; see G-DC.

---
