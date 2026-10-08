# LLM Exhibits

The three items from the Scoping exercise, in one file: (1) a one-page audit table, (2) a one-page summary of each of Exhibits E-A to E-G and G-A to G-E in chronological order, and (3) the full Exhibits E-A to E-G and G-A to G-E in chronological order.

## 1. Audit table: critiques, adjustments, outcomes

| Exhibit Name | Key Criticisms Identified | Adjustment Made | Final Outcome |
| --- | --- | --- | --- |
| **E-A** Pain points (critiqued in G-A, 3 rounds) | R1: top rank merged two problems and counted one incident twice; "no summaries" is a situation, not a complaint; row 4 is partly joking; engagement missing. R2: key cell misquoted; `V3` and `V4` tested unevenly; "no harm" rule applied unevenly. R3: the merge did too much work; importance scale measures specificity, not severity; no order without row 4; leader-versus-member counter-signal buried. | Split and recounted; added row-4 notes and counts with and without it; merged `V3`/`V4` in R2, then undid the merge in R3; "gaps with no reported harm" list; engagement theme; counter-signals section; renamed importance scale; "how fragile this ranking is" section. | Every pain point is 1 of 3; `V2` and `V3` tied first. Critiques stayed Substantial and began to contradict each other, so the loop was stopped; the exhibit shows alternatives instead of one order. |
| **E-B** Features (critiqued in G-B, 3 rounds) | R1: top feature rested on an inflated count; summaries had the weakest evidence; no separation of asked-for from inferred. R2: ordering rule misapplied; weak links beat direct ones; top row mixed a promised and an inferred feature. R3: rule was loosened to give rank 1 a feature; reminders' link to `V4` unsupported; chat delivery is a channel, not a feature; effect of row 4 not shown. | "Requested by an interviewee?" column; Direct/Partial labels; new ordering rule stated; notices split from reminders; chat delivery folded into notices; ties by distinct respondents; order without row 4; finding stated plainly. | Meeting notices first (not in the value proposition); the proposal's features address the top incidents only weakly. Still Substantial after 3 rounds; loop stopped; limits stated. |
| **E-C** Agreed designs (Goldfish 2; critique G-C) | Goldfish 2: could say what E-C builds, not why; 24 gaps; no link to E-A or E-B. Goldfish 3: effort on access control and cross-organization sharing nobody asked for; top pain points barely addressed; Zoom dependence; scope too large; success criteria untestable. | Added Section 3 (provenance, glossary, map to E-A and E-B, functionality levels, findings, seven open questions). **No design decision was changed**; they belong to the team. | Verdict Substantial. Recorded as open questions for the team; the scoping step chooses a small slice. G-C was not fed back for design revision. |
| **E-D** Unit-testable features | No separate review. Inherits the E-C weaknesses above. | Earlier updated to match E-C changes (blocks, notifications, new checks). Used as the source of Rigorous Features. | 123 features, 19 exclusion checks. **Not independently reviewed.** |
| **E-E** Top 3 Base Scopes (critiqued in G-D, 2 rounds) | R1: nodes bundle several jobs; missing Zoom permission, scheduler, change detection, attendance; counts too low; top three unstable. R2: Arc C inconsistent with its own note and fell out of the top three; T = 4 counts the stack; tie broken two inconsistent ways; bases overlap. | Added missing nodes; reworded arcs F and B; corrected Arc C; stated an evidence-order tie rule; named pivotal nodes; stated limits and node union. | Top 3: F, A, D (B the alternate). Provisional. Still Substantial after 2 rounds; third version not re-reviewed. |
| **E-F, E-G** Stretch goals (critiqued in G-E, 2 rounds) | R1: "0 net-new" hides work; shared access, push and Zoom parts have no owner; B-A-G "lowest risk" unsupported. R2: unannounced ties; Arcs C and A lacked data sources; H on A needs a task store; one Zoom login serves three features. | Regenerated on corrected arcs; cautions and a single recommended path written in (Arc D, then F, then G); weakest pairing named. | Stretch goals G and D for F, H and G for A, F and G for D. Provisional; third versions not re-reviewed. |

**Process notes.** The E-A/E-B review loop was stopped after three rounds because critiques began to contradict each other and three form responses cannot settle the disagreements. The scoping reviews (G-D, G-E) stopped after two rounds each because of time. Goldfish 1 ran as separate new sessions; Goldfish 2 to 5 ran as isolated sub-agent sessions launched from the coordinating Claude Code session, each given only the exhibits named for it. Every Goldfish and Elephant prompt included the "no code" instruction and a plain-English instruction. Where this table says "not reviewed again", the final version has not been checked by a fresh reviewer.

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

## 3. Full exhibits (chronological)

The exhibits appear in the order they were produced. E-A and E-B are shown in their final (revised) form; each Goldfish critique that led to a revision follows them.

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
