# Milestone 2: where we are

Checked on GitHub on 21 October 2026.

## Milestone 2 in one sentence

We build everything **around** the lessons: the daily page, the page with all lessons, the streak, XP and achievements, and we have Claude write the ~4,000 lessons. The real page where you **do** a lesson comes later (Milestone 3). Until then, clicking a lesson opens a **stub page** with a "finish with this score" button.

There are **two separate tracks** moving at the same time:
- **A: the app** (the server, the pages, the XP);
- **B: the lessons** (the files Claude writes).

The pages do not wait for the lessons: #134 first puts one row per lesson in the database, with just its working title. The real files then fill those same rows as they land (#135, then #84 and the next ones).

## Useful vocabulary

| Word | What it means |
|---|---|
| **Outline** | The list of a level's lessons: id, kind, topic or theme, working title. One file per language and level in `content/outlines/` |
| **The 4 lesson kinds** | vocabulary, grammar, functions (situations: at the café, introducing yourself…), reading |
| **Course day** | The date in the learner's time zone. It never goes back, even when the learner flies west |
| **Daily goal** | 10, 30 or 60 minutes, so 1, 3 or 6 lessons. A failed lesson still counts |
| **Streak** | The number of days in a row the goal was met |
| **Level complete** | Every lesson of the level attempted **and** at least 80% passed |
| **`LESSON_STUB`** | The switch that turns on the stub lesson page and the "finished" route. On in dev, in CI and on the evaluation stack. Never on the real server |

## ✅ Done

| Issue | What it did |
|---|---|
| #76 | The docs for lessons, the daily goal and the streak (`docs/LESSONS.md`). PR #139 merged |
| #77 | Define what a lesson looks like and how many there are per level |
| #78 | Store the learner's time zone, so their day ends at **their** midnight |
| #79 | Create the lesson and result tables in the database |
| #80 | The rules: which lessons to propose today, goal met or not, streak, level complete |
| #81 | The server can **read** and search the lessons (`GET today`, `GET lessons`) |
| #88, #89, #90, #105 | The **outlines**: the titles of the 3,990 lessons, in de, en and fr |
| #115, #116 | Decide how reading and functions lessons work |
| #117 | Freeze Bastian's prototype (`lesson_prototype@928484d`), so it can be ported |
| #106, #108, #113 | Small fixes (tu in French, error codes, question order) |

## 🔥 In progress

| Issue | PR | Who | Status |
|---|---|---|---|
| **#134** Put the lessons in the database from the outlines | #140 | you | Approved. The required check `build web (arm64)` got stuck during the GitHub incident: rerun the `images` run, then squash-merge |
| **#82** The "I finished the lesson" button, server side | #141 | luca | Approved, reviewed. A small fix in `meetGoal` is due before #95 (see #95 below) |
| **#94** The rules for XP, the daily challenge and achievements | #132 | avarrett and you | Open |
| **#137** Explain the new plan | #138 | you | Open. The issue closes when the PR is merged |

### #134: the lessons in the database, with just their title

- **Why:** the pages (#86, #87, #96) need `Lesson` rows to show, but not their content. Without this issue, they would wait until Claude has written the lessons.
- **What it does:** the seed reads `content/outlines/<lang>-<level>.json` and creates one row per entry: title = working title, summary = intent, `brief` = `{}`, position = rank in the outline.
- **Rules kept:** a second seed writes nothing. A duplicate id stops the seed. A lesson that disappears from an outline also stops the seed, because a shipped lesson is moved, never deleted (except the `<lang>-test-` test fixtures).
- **Done when:** 3,990 rows after `make`, and 0 writes on a second `make seed`.
- **Effect on other issues:** every level now has lessons, so the "B2 lessons are not ready yet" state is gone from #85, #86, #87, #94, #95 and #97.

### #82: finish a lesson, meet the goal, keep the streak

- **The route:** `PUT /api/courses/:lang/lessons/:id/result { score }`, with a whole score from 0 to 100. It sits behind `LESSON_STUB`, and answers 404 when the switch is off.
- **Everything happens in one transaction:**
  1. lock the course (`SELECT … FOR UPDATE`), so two tabs never count the day twice;
  2. keep the **best** score, but move the day and time to this finish;
  3. `meetGoal`: if the day's lessons reach the goal and the day is not met yet, the streak moves.
- **It also changes `setGoal`:** lowering the goal can meet the day with the lessons already done. Raising it never unmeets a day.
- **Its answer:** `{ countedToday, doneCount, target, goalJustMet }`.
- **What depends on it:** #85 replays finishes through it, #95 adds XP to its transaction, and #96 calls it from the stub page.

### #94: the gamification rules (pure functions, no database)

- **XP:** 10 for the first finish of a lesson in a day, plus every point added to that lesson's best score. 20 for meeting the daily goal, 30 for the challenge.
- **Ranks:** rank 2 at 100 XP, rank 3 at 300, rank 4 at 600 (going from rank n to n+1 needs n × 100 more XP). Always say "rank", never "level": "level" is A1 to C2.
- **Daily challenge:** one of six (grammar, vocabulary, functions, reading, score ≥ 90, one lesson more than the goal). It comes from a hash of the course id and the day, so nothing is stored.
- **16 achievements:** first lesson; 25, 100 and 500 lessons passed; streak of 3, 7, 30 and 100 days; 10 and 50 challenges; one per level complete (A1 to C2). Earned once, never lost.
- **Where:** `packages/shared/src/schemas/gamification.ts` and `apps/api/src/lessons/gamification.rules.ts`.
- **Not built at all:** leaderboards (they would publish other learners' data), badges (they would duplicate achievements), rewards (nothing to spend them on).

### #137: the new plan

It records the 8 decisions of the replan:
- the prototype's lesson model replaces the old one;
- the lessons are written by Claude Code, on each member's own subscription, no longer by Gemini;
- only the schemas and the validators are ported from the prototype;
- the pages do not wait for the content.

## Track A: the app

| Issue | What it is for | Needs |
|---|---|---|
| **#85** | Create 6 demo learners with weeks of history | #82, #134 |
| **#86** | The **daily page** | #82, #85, #134 |
| **#87** | The **all lessons page**, with search, filters, sorting and pages | #85, #134 |
| **#95** | Actually award XP, the challenge and achievements | #94, #82, #85 |
| **#96** | The **stub lesson page** and the browser tests | #82, #86, #87, #134 |
| **#97** | Show XP, rank, the challenge and the achievements page | #95, #86, #96 |

### #85: the 6 demo learners (dev only)

- **Why:** some page states take weeks of use to reach: a streak of 12, a level complete, a broken streak, a second course.
- **How:** the history is **replayed through the real services** (`signUp`, `createCourse`, `setLevel`, `setGoal`, `finish`), day by day, with an injected clock. Results are never written by hand. Thanks to that, once #95 lands, XP and achievements fill in by themselves.
- **Safety:** it only runs when `NODE_ENV=development` **and** `DEMO_PASSWORD` is not empty in `.env`. The demo code is loaded with a dynamic `import()`, so the real server never loads it. No automated test may use these accounts.
- **The 6 learners**, all on French A1:

| Learner | What it shows |
|---|---|
| `demo.anna` | streak of 3, goal met today |
| `demo.ben` | streak of 12 with "reach today's goal to keep it", 1 of 3 today; his progress survived a level switch |
| `demo.chloe` | broken streak (best: 21); today 2 of 3, one of them failed |
| `demo.david` | streak of 6 still alive, 0 today |
| `demo.eva` | level complete, "Start A2" button |
| `demo.felix` | an English course with no level, which sends him to onboarding |

- **Done when:** each learner shows its state on the dev stack, and a second seed gives the same results. `test/demo.e2e-spec.ts` replays ben and chloe under other emails.

### #86: the daily page (`/learn/[lang]`)

- **What it shows:**
  - the lessons done today, with their score, or "Failed, best 40%: counts today";
  - the proposed lessons; the first is "Next up", with the only filled button;
  - three extra lessons, under "Want more?", or "Keep going" once the goal is met;
  - the streak line ("5 day streak. Today counts.");
  - the progress in the level.
- **The "level complete" card** only appears when both conditions hold (everything attempted and 80% passed). It carries the "Start B1" button, or "You finished C2" at the top level.
- **New:** a `LevelPicker` next to the goal picker, and a `ProgressBar` in `packages/ui` that #97 reuses.
- **Constraints:** the page renders without JavaScript, and passes the phone layout check. Lesson links lead to a 404 until #96 lands.
- **Done when:** a screenshot of each state in the PR, taken with the demo learners of #85.

### #87: the all lessons page (`/learn/[lang]/lessons`)

- **This is the "Advanced search" module:** search, filters, sorting, grouping and pages, over the level's 120 to 320 lessons.
- **A plain GET form:** every state is a URL, so back, refresh and JavaScript off all work.
- **Filters:** status (not started, failed, done), kind, topics and themes as checkboxes. Sort: order, score or last finished. Group: none, status, day (Today / Yesterday / a date) or kind.
- **Robust:** a hand-edited URL (`?sort=foo&page=0`) shows the default view, never an error.
- **Search without accents:** `maedchen` finds `Mädchen`, and "present" finds "présent".
- **No level picker here:** only a link to the daily page.

### #95: award XP, the challenge and achievements

- **Database:** one migration. `UserLevel` gains `xp`, `lastChallengeDay` and `challengesDone`, and a new `UserAchievement` table appears (one row per course and achievement, never twice).
- **`award(tx, course, day, event)`** is a plain function, like `meetGoal`. It is called **in the same transaction** as `finish` and `setGoal`, under the course lock.
- **What changes in the answers:**
  - a finish also returns `xpGained`, `challengeJustDone` and `newAchievements`;
  - `GET today` gains the rank, the challenge and what was earned today;
  - a new route `GET /api/courses/:lang/achievements` returns the 16 achievements with their progress.
- **Done when:** two simultaneous finishes that both meet the challenge award the 30 XP only once, and XP never goes down.
- **Know before starting (from the review of #141):**
  - fix `meetGoal` first so `justMet` comes from what `metOn` returns, otherwise it could award 20 XP too many and move `lastGoalDay` backwards;
  - always lock `UserLevel` **before** writing to `User`, to avoid deadlocks;
  - `lockCourse` reads the course with raw SQL (`SELECT *`): do not put `@map` on the new `UserLevel` columns;
  - in `setGoal`, keep what `meetGoal` returns, which is thrown away today;
  - the stub is on in the evaluation stack: anyone there can give themselves XP through `/api/docs`. A team decision.

### #96: the stub lesson page and the browser tests

- **The page `/learn/[lang]/lessons/[id]`:** title, summary, level, kind, status, best score, and "The lesson itself arrives in the next milestone."
- **The "Finish with score" form:** it calls the route of #82, then goes back to the daily page. It only appears when `LESSON_STUB` is `true`. The variable is read on the server, not as `NEXT_PUBLIC_`, because the same image serves CI and the deploy.
- **Playwright tests:**
  - goal 10 met in one lesson;
  - a failed lesson that still counts;
  - six lessons proposed at goal 60;
  - **two tabs** finishing at the same time: the day is met only once;
  - the all lessons page without JavaScript.
- **Also:** the test fixtures switch to French A1 as the first course and German as the second.
- **Later:** Milestone 3 replaces this page with the real one and deletes `LESSON_STUB`.

### #97: show the gamification

- **Daily page:**
  - "Rank 3 · 397 of 600 XP", with a bar that starts empty again at each rank;
  - the challenge card ("Finish a reading lesson. +30 XP"), linking to the filtered list;
  - "New today".
- **New page `/learn/[lang]/achievements`:** the 16 achievements. Earned ones show their date; locked ones are greyed, with their progress. A "How it works" section takes its numbers from the shared constants, so the text always matches the rules.
- **The stub page** also shows the finish result: "+90 XP", the challenge done, the new achievements.
- **A test fails** if an achievement or challenge has no title or no rule in one of the languages (en, fr, de).

## Track B: the lessons

| Issue | What it is for | Needs |
|---|---|---|
| **#135** | Port the prototype's **validators**. No lesson is copied | #134 |
| **#136** | Make the validators work for German and English | #135 |
| **#83** | The **tool that writes the lessons** with Claude Code | #76 ✅, #135 (and #136 for de and en) |
| **#84** | Write the 120 French A1 lessons (the demo level) | #83 |
| **#91** | Write the German lessons, A1 to C2 | #83, #84, #136 |
| **#92** | Write the English lessons, A1 to C2 | #83, #84, #136 |
| **#93** | Write the French lessons, A2 to C2 | #83, #84 |

Rule for every lesson: if the validators pass and there is no gross error, it is good enough. Nobody reviews every lesson.

### #135: port the prototype's validators

- **What gets copied:** 14 files (~2,400 lines, zod only), from `lesson_prototype@928484d` to `packages/shared/src/lessons/`, with their 85 tests.
- **Trap:** do not copy `common.ts` or `outline.ts`. 18 of their names already exist in `@ft/shared`, and the duplicate does not compile. For the same reason, export the folder by name, not with `export *`.
- **One function to check everything, `validateLesson(kind, brief, content, ctx)`:**
  - it runs the brief and content checks, plus the grammar length rules, which the prototype forgets to call;
  - it rejects a title over 80 characters.
- **The files:** `content/briefs/<id>.json` for every lesson, plus `content/lessons/<id>.json` for every kind except vocabulary. The seed reads them when they exist and fills the rows #134 created. A migration adds a `content` column.
- **Cleanup:** the old `LessonBrief*` and `LessonDraft*` schemas are removed.

### #136: the validators in German and English

- **Gender:** only where the language has one (fr, de). In English a noun has no gender, so there is no gender step in the lesson.
- **Articles per language:**
  - French: `un` / `une` / `des`;
  - German: `der` / `die` / `das`, and `die` in the plural;
  - English: no article required.
- **The English "you":** it is used for both singular and plural, so a repeated pronoun is allowed when the form is the same.
- **Instruction texts** say "German" or "English" instead of "French".
- **French must not break:** every French test ported by #135 must still pass.

### #83: the tool that writes the lessons

- **The split of the work:** Claude writes **only the texts**: words, sentences, questions, answers, translations. The code computes everything else: the envelope, the ids, the structure, and above all **every duration**, which the validators check to the second.
- **The command:** `pnpm --filter @ft/api lessons:author <lang> <level> [--kind <kind>] [--max <n>]`.
  - For each lesson without files, it calls `claude -p` with the kind's guide and the neighbouring lessons.
  - It then completes the lesson and checks it. On errors, it sends the issues back to Claude, with **4 attempts** at most before giving up.
  - It never touches an existing file. `--max` spreads the quota over several days.
- **The guides:** one per kind, in `docs/authoring/`.
- **One PR per kind** is fine.

### #84, #91, #92, #93: write the lessons

- **#84 (French A1) first:** it is the demo level and the one the tests use. 120 lessons: 48 vocabulary, 48 grammar, 14 functions, 10 reading. This issue also **tunes the guides**: when a lesson comes out wrong because of the guide, fix the guide in the same PR.
- **Then:** German (#91), English (#92), then French A2 to C2 (#93).
  - Level by level, **one PR per level**, starting with A1.
  - Within a level, split the kinds between members, so each one uses their own Claude quota.
  - In the last PR of a language, add the language to `COMPLETE_LANGUAGES`: from then on, a missing lesson fails CI.

## Off topic

**#61**: update the dev container's tools. Housekeeping, nothing depends on it.

## Suggested order

1. **Merge #140 (#134) and #141 (#82).** Together, they unblock almost everything. Also merge #132 (#94) and #138 (#137).
2. **#85**, then **#86**, **#87** and **#95** in parallel. On the lessons side: **#135**.
3. **#96**, then **#97**. On the lessons side: **#136** and **#83**.
4. Run the tool: **#84**, then **#91**, **#92** and **#93**.
