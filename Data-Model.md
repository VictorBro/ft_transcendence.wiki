<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Lessons data model</h1>
<p>Every lesson format of the Course Roadmap and Lessons milestone, grouped by layer: the shared contract, the content files, the checks and seed that guard the database, the Prisma models, and the API schemas. Each card lists the issues that reference it. References cover <a href="https://github.com/VictorBro/ft_transcendence/issues/77">#77</a> and <a href="https://github.com/VictorBro/ft_transcendence/issues/79">#79</a>–<a href="https://github.com/VictorBro/ft_transcendence/issues/82">#82</a>.</p>
<p><strong>Legend:</strong> 🟪 Shared contract · 🟧 Content files · 🟦 CI checks + seed · 🟩 Database · 🟥 API schemas</p>
<h2>🟪 Shared contract</h2>
<p><em>defined in <a href="https://github.com/VictorBro/ft_transcendence/issues/77">#77</a> · <code>packages/shared/src/schemas/lesson.ts</code></em></p>
<p>Zod schemas, enums, constants and helpers imported by the generator, seed, API and web. No database access, so it lands first and unblocks everything else.</p>
&lt;table&gt;
&lt;tr&gt;
&lt;td valign="top" width="33%"&gt;
&lt;b&gt;&lt;code&gt;LessonDraft&lt;/code&gt;&lt;/b&gt;&lt;br&gt;
&lt;sub&gt;&lt;code&gt;what the generator asks for&lt;/code&gt;&lt;/sub&gt;
&lt;p&gt;
&lt;b&gt;title&lt;/b&gt;: 1–80&lt;br&gt;
&lt;b&gt;summary&lt;/b&gt;: 1–200&lt;br&gt;
&lt;b&gt;brief&lt;/b&gt;: LessonBrief
&lt;/p&gt;
&lt;sub&gt;Referenced in &lt;a href="https://github.com/VictorBro/ft_transcendence/issues/77"&gt;#77&lt;/a&gt;&lt;/sub&gt;
&lt;/td&gt;
&lt;td valign="top" width="33%"&gt;
&lt;b&gt;&lt;code&gt;LessonBrief&lt;/code&gt;&lt;/b&gt;&lt;br&gt;
&lt;sub&gt;&lt;code&gt;strict · strings ≤300&lt;/code&gt;&lt;/sub&gt;
&lt;p&gt;
&lt;b&gt;objective&lt;/b&gt;&lt;br&gt;
&lt;b&gt;points&lt;/b&gt; 2–6, &lt;b&gt;examples&lt;/b&gt; 3–8&lt;br&gt;
&lt;b&gt;pitfalls&lt;/b&gt; 1–4&lt;br&gt;
&lt;b&gt;vocabulary&lt;/b&gt; 6–15 {term ≤60, gloss ≤120}&lt;br&gt;
required when kind=vocabulary
&lt;/p&gt;
&lt;sub&gt;Referenced in &lt;a href="https://github.com/VictorBro/ft_transcendence/issues/77"&gt;#77&lt;/a&gt; &lt;a href="https://github.com/VictorBro/ft_transcendence/issues/79"&gt;#79&lt;/a&gt; &lt;a href="https://github.com/VictorBro/ft_transcendence/issues/81"&gt;#81&lt;/a&gt;&lt;/sub&gt;
&lt;/td&gt;
&lt;td valign="top" width="33%"&gt;
&lt;b&gt;&lt;code&gt;LessonId&lt;/code&gt;&lt;/b&gt;&lt;br&gt;
&lt;sub&gt;&lt;code&gt;primary key, never changes&lt;/code&gt;&lt;/sub&gt;
&lt;p&gt;
&amp;lt;lang&amp;gt;-&amp;lt;english-words&amp;gt;&lt;br&gt;
[a-z-], max 64&lt;br&gt;
no level in the id
&lt;/p&gt;
&lt;sub&gt;Referenced in &lt;a href="https://github.com/VictorBro/ft_transcendence/issues/77"&gt;#77&lt;/a&gt; &lt;a href="https://github.com/VictorBro/ft_transcendence/issues/79"&gt;#79&lt;/a&gt; &lt;a href="https://github.com/VictorBro/ft_transcendence/issues/81"&gt;#81&lt;/a&gt; &lt;a href="https://github.com/VictorBro/ft_transcendence/issues/82"&gt;#82&lt;/a&gt;&lt;/sub&gt;
&lt;/td&gt;
&lt;/tr&gt;
&lt;tr&gt;
&lt;td valign="top" width="33%"&gt;
&lt;b&gt;&lt;code&gt;Enums&lt;/code&gt;&lt;/b&gt;&lt;br&gt;
&lt;sub&gt;&lt;code&gt;constant lists&lt;/code&gt;&lt;/sub&gt;
&lt;p&gt;
&lt;b&gt;LESSON_KINDS&lt;/b&gt;: grammar, vocabulary, functions, reading&lt;br&gt;
&lt;b&gt;THEMES&lt;/b&gt;: 14 Threshold themes&lt;br&gt;
&lt;b&gt;TOPICS&lt;/b&gt;: stays in item.ts
&lt;/p&gt;
&lt;sub&gt;Referenced in &lt;a href="https://github.com/VictorBro/ft_transcendence/issues/77"&gt;#77&lt;/a&gt; &lt;a href="https://github.com/VictorBro/ft_transcendence/issues/79"&gt;#79&lt;/a&gt; &lt;a href="https://github.com/VictorBro/ft_transcendence/issues/81"&gt;#81&lt;/a&gt;&lt;/sub&gt;
&lt;/td&gt;
&lt;td valign="top" width="33%"&gt;
&lt;b&gt;&lt;code&gt;Constants&lt;/code&gt;&lt;/b&gt;&lt;br&gt;
&lt;sub&gt;&lt;code&gt;per level + global&lt;/code&gt;&lt;/sub&gt;
&lt;p&gt;
&lt;b&gt;LESSONS_PER_LEVEL&lt;/b&gt;, &lt;b&gt;KIND_SHARES&lt;/b&gt;&lt;br&gt;
LESSON_MINUTES=10, EXTRA_COUNT=3&lt;br&gt;
PASS_MARK=70, LEVEL_PASS_SHARE=0.8&lt;br&gt;
PAGE_SIZE=20, title/summary limits
&lt;/p&gt;
&lt;sub&gt;Referenced in &lt;a href="https://github.com/VictorBro/ft_transcendence/issues/77"&gt;#77&lt;/a&gt; &lt;a href="https://github.com/VictorBro/ft_transcendence/issues/80"&gt;#80&lt;/a&gt; &lt;a href="https://github.com/VictorBro/ft_transcendence/issues/81"&gt;#81&lt;/a&gt;&lt;/sub&gt;
&lt;/td&gt;
&lt;td valign="top" width="33%"&gt;
&lt;b&gt;&lt;code&gt;Helpers&lt;/code&gt;&lt;/b&gt;&lt;br&gt;
&lt;sub&gt;&lt;code&gt;functions&lt;/code&gt;&lt;/sub&gt;
&lt;p&gt;
&lt;b&gt;foldText&lt;/b&gt;: NFD, strip marks, lower, ß→ss, œ→oe, æ→ae&lt;br&gt;
&lt;b&gt;outlineFileName&lt;/b&gt;, &lt;b&gt;lessonFileName&lt;/b&gt;
&lt;/p&gt;
&lt;sub&gt;Referenced in &lt;a href="https://github.com/VictorBro/ft_transcendence/issues/77"&gt;#77&lt;/a&gt; &lt;a href="https://github.com/VictorBro/ft_transcendence/issues/79"&gt;#79&lt;/a&gt; &lt;a href="https://github.com/VictorBro/ft_transcendence/issues/81"&gt;#81&lt;/a&gt;&lt;/sub&gt;
&lt;/td&gt;
&lt;/tr&gt;
&lt;/table&gt;
<h2>🟧 Content files (JSON)</h2>
<p><em>defined in <a href="https://github.com/VictorBro/ft_transcendence/issues/77">#77</a> · <code>content/</code></em></p>
<p>The authored source of truth, committed to git. Outlines are the plan for a level; lesson files are the finished content the generator produces from them. One file per language and level.</p>
&lt;table&gt;
&lt;tr&gt;
&lt;td valign="top" width="50%"&gt;
&lt;b&gt;&lt;code&gt;LessonOutlineFile&lt;/code&gt;&lt;/b&gt;&lt;br&gt;
&lt;sub&gt;&lt;code&gt;outlines/&amp;lt;lang&amp;gt;-&amp;lt;level&amp;gt;.json&lt;/code&gt;&lt;/sub&gt;
&lt;p&gt;
&lt;b&gt;lang&lt;/b&gt;&lt;br&gt;
&lt;b&gt;level&lt;/b&gt;&lt;br&gt;
&lt;b&gt;entries&lt;/b&gt;: LessonOutlineEntry[]&lt;br&gt;
count = LESSONS_PER_LEVEL[level]
&lt;/p&gt;
&lt;sub&gt;Referenced in &lt;a href="https://github.com/VictorBro/ft_transcendence/issues/77"&gt;#77&lt;/a&gt;&lt;/sub&gt;
&lt;/td&gt;
&lt;td valign="top" width="50%"&gt;
&lt;b&gt;&lt;code&gt;LessonOutlineEntry&lt;/code&gt;&lt;/b&gt;&lt;br&gt;
&lt;sub&gt;&lt;code&gt;classification + plan&lt;/code&gt;&lt;/sub&gt;
&lt;p&gt;
&lt;b&gt;id&lt;/b&gt;: LessonId&lt;br&gt;
&lt;b&gt;kind&lt;/b&gt;: LessonKind&lt;br&gt;
&lt;b&gt;topic?&lt;/b&gt; grammar only&lt;br&gt;
&lt;b&gt;theme?&lt;/b&gt; all other kinds&lt;br&gt;
&lt;b&gt;workingTitle&lt;/b&gt;, &lt;b&gt;intent&lt;/b&gt;
&lt;/p&gt;
&lt;sub&gt;Referenced in &lt;a href="https://github.com/VictorBro/ft_transcendence/issues/77"&gt;#77&lt;/a&gt;&lt;/sub&gt;
&lt;/td&gt;
&lt;/tr&gt;
&lt;tr&gt;
&lt;td valign="top" width="50%"&gt;
&lt;b&gt;&lt;code&gt;LessonFile&lt;/code&gt;&lt;/b&gt;&lt;br&gt;
&lt;sub&gt;&lt;code&gt;lessons/&amp;lt;lang&amp;gt;-&amp;lt;level&amp;gt;.json&lt;/code&gt;&lt;/sub&gt;
&lt;p&gt;
&lt;b&gt;lang&lt;/b&gt;&lt;br&gt;
&lt;b&gt;level&lt;/b&gt;&lt;br&gt;
&lt;b&gt;lessons&lt;/b&gt;: LessonEntry[]&lt;br&gt;
same ids + order as outline
&lt;/p&gt;
&lt;sub&gt;Referenced in &lt;a href="https://github.com/VictorBro/ft_transcendence/issues/77"&gt;#77&lt;/a&gt; &lt;a href="https://github.com/VictorBro/ft_transcendence/issues/79"&gt;#79&lt;/a&gt;&lt;/sub&gt;
&lt;/td&gt;
&lt;td valign="top" width="50%"&gt;
&lt;b&gt;&lt;code&gt;LessonEntry&lt;/code&gt;&lt;/b&gt;&lt;br&gt;
&lt;sub&gt;&lt;code&gt;classification + draft&lt;/code&gt;&lt;/sub&gt;
&lt;p&gt;
&lt;b&gt;id, kind, topic?, theme?&lt;/b&gt;&lt;br&gt;
&lt;b&gt;title&lt;/b&gt;, &lt;b&gt;summary&lt;/b&gt;&lt;br&gt;
&lt;b&gt;brief&lt;/b&gt;: LessonBrief&lt;br&gt;
no lang / level / position
&lt;/p&gt;
&lt;sub&gt;Referenced in &lt;a href="https://github.com/VictorBro/ft_transcendence/issues/77"&gt;#77&lt;/a&gt; &lt;a href="https://github.com/VictorBro/ft_transcendence/issues/79"&gt;#79&lt;/a&gt;&lt;/sub&gt;
&lt;/td&gt;
&lt;/tr&gt;
&lt;/table&gt;
<h2>🟦 CI checks and seed</h2>
<p><em>specs in <a href="https://github.com/VictorBro/ft_transcendence/issues/77">#77</a> · seed in <a href="https://github.com/VictorBro/ft_transcendence/issues/79">#79</a></em></p>
<p>Gatekeepers between files and database. The specs reject content that breaks rules the schemas can't express alone; the seed loads valid files into Postgres and refuses to delete shipped lessons.</p>
&lt;table&gt;
&lt;tr&gt;
&lt;td valign="top" width="33%"&gt;
&lt;b&gt;&lt;code&gt;outline-files.spec&lt;/code&gt;&lt;/b&gt;&lt;br&gt;
&lt;sub&gt;&lt;code&gt;apps/api/src/lessons/&lt;/code&gt;&lt;/sub&gt;
&lt;p&gt;
parses, file name matches&lt;br&gt;
exactly LESSONS_PER_LEVEL&lt;br&gt;
kind share ±10 pts, ≥5 %&lt;br&gt;
ids unique across 6 files
&lt;/p&gt;
&lt;sub&gt;Referenced in &lt;a href="https://github.com/VictorBro/ft_transcendence/issues/77"&gt;#77&lt;/a&gt;&lt;/sub&gt;
&lt;/td&gt;
&lt;td valign="top" width="33%"&gt;
&lt;b&gt;&lt;code&gt;lesson-files.spec&lt;/code&gt;&lt;/b&gt;&lt;br&gt;
&lt;sub&gt;&lt;code&gt;apps/api/src/lessons/&lt;/code&gt;&lt;/sub&gt;
&lt;p&gt;
parses, outline exists&lt;br&gt;
ids, kind, topic, theme = outline&lt;br&gt;
titles unique after foldText&lt;br&gt;
COMPLETE_LANGUAGES → 6 files
&lt;/p&gt;
&lt;sub&gt;Referenced in &lt;a href="https://github.com/VictorBro/ft_transcendence/issues/77"&gt;#77&lt;/a&gt;&lt;/sub&gt;
&lt;/td&gt;
&lt;td valign="top" width="33%"&gt;
&lt;b&gt;&lt;code&gt;seedLessons(dir, prisma)&lt;/code&gt;&lt;/b&gt;&lt;br&gt;
&lt;sub&gt;&lt;code&gt;prisma/seed.ts · db:seed&lt;/code&gt;&lt;/sub&gt;
&lt;p&gt;
parses with LessonFileSchema&lt;br&gt;
duplicate id → fail&lt;br&gt;
id only in db → fail&lt;br&gt;
upsert, position = index+1&lt;br&gt;
only diffs, one transaction
&lt;/p&gt;
&lt;sub&gt;Referenced in &lt;a href="https://github.com/VictorBro/ft_transcendence/issues/79"&gt;#79&lt;/a&gt;&lt;/sub&gt;
&lt;/td&gt;
&lt;/tr&gt;
&lt;/table&gt;
<h2>🟩 Database (Prisma)</h2>
<p><em>defined in <a href="https://github.com/VictorBro/ft_transcendence/issues/79">#79</a> · migration <code>add_lessons</code></em></p>
<p>Runtime storage. Lesson is a read-only copy of the files, written only by the seed. LessonResult and the streak columns hold learner state.</p>
&lt;table&gt;
&lt;tr&gt;
&lt;td valign="top" width="50%"&gt;
&lt;b&gt;&lt;code&gt;Lesson&lt;/code&gt;&lt;/b&gt;&lt;br&gt;
&lt;sub&gt;&lt;code&gt;idx(lang, level, position)&lt;/code&gt;&lt;/sub&gt;
&lt;p&gt;
&lt;b&gt;id&lt;/b&gt; String PK&lt;br&gt;
&lt;b&gt;lang&lt;/b&gt; Language, &lt;b&gt;level&lt;/b&gt; Level&lt;br&gt;
&lt;b&gt;position&lt;/b&gt; Int, &lt;b&gt;kind&lt;/b&gt; LessonKind&lt;br&gt;
&lt;b&gt;topic&lt;/b&gt; Topic?, &lt;b&gt;theme&lt;/b&gt; Theme?&lt;br&gt;
&lt;b&gt;title&lt;/b&gt;, &lt;b&gt;summary&lt;/b&gt;, &lt;b&gt;brief&lt;/b&gt; Json&lt;br&gt;
&lt;b&gt;updatedAt&lt;/b&gt;
&lt;/p&gt;
&lt;sub&gt;Referenced in &lt;a href="https://github.com/VictorBro/ft_transcendence/issues/79"&gt;#79&lt;/a&gt; &lt;a href="https://github.com/VictorBro/ft_transcendence/issues/80"&gt;#80&lt;/a&gt; &lt;a href="https://github.com/VictorBro/ft_transcendence/issues/81"&gt;#81&lt;/a&gt; &lt;a href="https://github.com/VictorBro/ft_transcendence/issues/82"&gt;#82&lt;/a&gt;&lt;/sub&gt;
&lt;/td&gt;
&lt;td valign="top" width="50%"&gt;
&lt;b&gt;&lt;code&gt;LessonResult&lt;/code&gt;&lt;/b&gt;&lt;br&gt;
&lt;sub&gt;&lt;code&gt;pk(userLevelId, lessonId)&lt;/code&gt;&lt;/sub&gt;
&lt;p&gt;
&lt;b&gt;userLevelId&lt;/b&gt; → UserLevel, cascade&lt;br&gt;
&lt;b&gt;lessonId&lt;/b&gt; → Lesson, restrict&lt;br&gt;
&lt;b&gt;score&lt;/b&gt; Int&lt;br&gt;
&lt;b&gt;day&lt;/b&gt; Date&lt;br&gt;
&lt;b&gt;finishedAt&lt;/b&gt; DateTime
&lt;/p&gt;
&lt;sub&gt;Referenced in &lt;a href="https://github.com/VictorBro/ft_transcendence/issues/79"&gt;#79&lt;/a&gt; &lt;a href="https://github.com/VictorBro/ft_transcendence/issues/80"&gt;#80&lt;/a&gt; &lt;a href="https://github.com/VictorBro/ft_transcendence/issues/81"&gt;#81&lt;/a&gt; &lt;a href="https://github.com/VictorBro/ft_transcendence/issues/82"&gt;#82&lt;/a&gt;&lt;/sub&gt;
&lt;/td&gt;
&lt;/tr&gt;
&lt;tr&gt;
&lt;td valign="top" width="50%"&gt;
&lt;b&gt;&lt;code&gt;UserLevel&lt;/code&gt;&lt;/b&gt;&lt;br&gt;
&lt;sub&gt;&lt;code&gt;existing, extended&lt;/code&gt;&lt;/sub&gt;
&lt;p&gt;
… existing fields&lt;br&gt;
&lt;b&gt;+ streak&lt;/b&gt; Int = 0&lt;br&gt;
&lt;b&gt;+ bestStreak&lt;/b&gt; Int = 0&lt;br&gt;
&lt;b&gt;+ lastGoalDay&lt;/b&gt; Date?
&lt;/p&gt;
&lt;sub&gt;Referenced in &lt;a href="https://github.com/VictorBro/ft_transcendence/issues/79"&gt;#79&lt;/a&gt; &lt;a href="https://github.com/VictorBro/ft_transcendence/issues/80"&gt;#80&lt;/a&gt; &lt;a href="https://github.com/VictorBro/ft_transcendence/issues/81"&gt;#81&lt;/a&gt; &lt;a href="https://github.com/VictorBro/ft_transcendence/issues/82"&gt;#82&lt;/a&gt;&lt;/sub&gt;
&lt;/td&gt;
&lt;td valign="top" width="50%"&gt;
&lt;b&gt;&lt;code&gt;New enums&lt;/code&gt;&lt;/b&gt;&lt;br&gt;
&lt;sub&gt;&lt;code&gt;prisma&lt;/code&gt;&lt;/sub&gt;
&lt;p&gt;
&lt;b&gt;LessonKind&lt;/b&gt;&lt;br&gt;
&lt;b&gt;Theme&lt;/b&gt;
&lt;/p&gt;
&lt;sub&gt;Referenced in &lt;a href="https://github.com/VictorBro/ft_transcendence/issues/79"&gt;#79&lt;/a&gt;&lt;/sub&gt;
&lt;/td&gt;
&lt;/tr&gt;
&lt;/table&gt;
<h2>🟥 API schemas</h2>
<p><em>defined in <a href="https://github.com/VictorBro/ft_transcendence/issues/77">#77</a> · nullable, not optional</em></p>
<p>Request and response shapes between API and web: the daily view, the searchable list, and finishing a lesson. Queries never fail on a bad URL; they fall back to defaults.</p>
&lt;table&gt;
&lt;tr&gt;
&lt;td valign="top" width="33%"&gt;
&lt;b&gt;&lt;code&gt;LessonCard&lt;/code&gt;&lt;/b&gt;&lt;br&gt;
&lt;sub&gt;&lt;code&gt;no brief&lt;/code&gt;&lt;/sub&gt;
&lt;p&gt;
&lt;b&gt;id, level, position, kind&lt;/b&gt;&lt;br&gt;
&lt;b&gt;topic | theme&lt;/b&gt;: null by kind&lt;br&gt;
&lt;b&gt;title, summary, status&lt;/b&gt;&lt;br&gt;
&lt;b&gt;score, day, finishedAt&lt;/b&gt;: null if never started
&lt;/p&gt;
&lt;sub&gt;Referenced in &lt;a href="https://github.com/VictorBro/ft_transcendence/issues/77"&gt;#77&lt;/a&gt; &lt;a href="https://github.com/VictorBro/ft_transcendence/issues/81"&gt;#81&lt;/a&gt;&lt;/sub&gt;
&lt;/td&gt;
&lt;td valign="top" width="33%"&gt;
&lt;b&gt;&lt;code&gt;LessonStatus&lt;/code&gt;&lt;/b&gt;&lt;br&gt;
&lt;sub&gt;&lt;code&gt;enum&lt;/code&gt;&lt;/sub&gt;
&lt;p&gt;
todo | failed | done
&lt;/p&gt;
&lt;sub&gt;Referenced in &lt;a href="https://github.com/VictorBro/ft_transcendence/issues/77"&gt;#77&lt;/a&gt; &lt;a href="https://github.com/VictorBro/ft_transcendence/issues/80"&gt;#80&lt;/a&gt; &lt;a href="https://github.com/VictorBro/ft_transcendence/issues/81"&gt;#81&lt;/a&gt;&lt;/sub&gt;
&lt;/td&gt;
&lt;td valign="top" width="33%"&gt;
&lt;b&gt;&lt;code&gt;Today&lt;/code&gt;&lt;/b&gt;&lt;br&gt;
&lt;sub&gt;&lt;code&gt;daily view&lt;/code&gt;&lt;/sub&gt;
&lt;p&gt;
&lt;b&gt;day, target, met&lt;/b&gt;&lt;br&gt;
&lt;b&gt;done, proposed, extra&lt;/b&gt;: LessonCard[]&lt;br&gt;
&lt;b&gt;streak&lt;/b&gt; {current, best, today}&lt;br&gt;
&lt;b&gt;progress&lt;/b&gt; {total, attempted, passed, needed, complete}&lt;br&gt;
&lt;b&gt;levelAfter&lt;/b&gt;
&lt;/p&gt;
&lt;sub&gt;Referenced in &lt;a href="https://github.com/VictorBro/ft_transcendence/issues/77"&gt;#77&lt;/a&gt; &lt;a href="https://github.com/VictorBro/ft_transcendence/issues/80"&gt;#80&lt;/a&gt; &lt;a href="https://github.com/VictorBro/ft_transcendence/issues/81"&gt;#81&lt;/a&gt;&lt;/sub&gt;
&lt;/td&gt;
&lt;/tr&gt;
&lt;tr&gt;
&lt;td valign="top" width="33%"&gt;
&lt;b&gt;&lt;code&gt;LessonQuery&lt;/code&gt;&lt;/b&gt;&lt;br&gt;
&lt;sub&gt;&lt;code&gt;url params, .catch → default&lt;/code&gt;&lt;/sub&gt;
&lt;p&gt;
&lt;b&gt;q&lt;/b&gt; trimmed, ≤100&lt;br&gt;
&lt;b&gt;status, kind, topic, theme&lt;/b&gt;: comma lists&lt;br&gt;
&lt;b&gt;sort&lt;/b&gt;=position, &lt;b&gt;dir&lt;/b&gt;=asc&lt;br&gt;
&lt;b&gt;group&lt;/b&gt;=none, &lt;b&gt;page&lt;/b&gt;=1
&lt;/p&gt;
&lt;sub&gt;Referenced in &lt;a href="https://github.com/VictorBro/ft_transcendence/issues/77"&gt;#77&lt;/a&gt; &lt;a href="https://github.com/VictorBro/ft_transcendence/issues/81"&gt;#81&lt;/a&gt;&lt;/sub&gt;
&lt;/td&gt;
&lt;td valign="top" width="33%"&gt;
&lt;b&gt;&lt;code&gt;LessonPage&lt;/code&gt;&lt;/b&gt;&lt;br&gt;
&lt;sub&gt;&lt;code&gt;paginated list&lt;/code&gt;&lt;/sub&gt;
&lt;p&gt;
&lt;b&gt;day&lt;/b&gt;, &lt;b&gt;levelTotal&lt;/b&gt;&lt;br&gt;
&lt;b&gt;items&lt;/b&gt;: LessonCard[]&lt;br&gt;
&lt;b&gt;total, page, pageSize&lt;/b&gt;
&lt;/p&gt;
&lt;sub&gt;Referenced in &lt;a href="https://github.com/VictorBro/ft_transcendence/issues/77"&gt;#77&lt;/a&gt; &lt;a href="https://github.com/VictorBro/ft_transcendence/issues/81"&gt;#81&lt;/a&gt;&lt;/sub&gt;
&lt;/td&gt;
&lt;td valign="top" width="33%"&gt;
&lt;b&gt;&lt;code&gt;FinishLesson → FinishResult&lt;/code&gt;&lt;/b&gt;&lt;br&gt;
&lt;sub&gt;&lt;code&gt;PUT …/lessons/:id/result&lt;/code&gt;&lt;/sub&gt;
&lt;p&gt;
in: &lt;b&gt;score&lt;/b&gt; int 0–100&lt;br&gt;
out: &lt;b&gt;countedToday&lt;/b&gt;, &lt;b&gt;doneCount&lt;/b&gt;, &lt;b&gt;target&lt;/b&gt;, &lt;b&gt;goalJustMet&lt;/b&gt;
&lt;/p&gt;
&lt;sub&gt;Referenced in &lt;a href="https://github.com/VictorBro/ft_transcendence/issues/77"&gt;#77&lt;/a&gt; &lt;a href="https://github.com/VictorBro/ft_transcendence/issues/82"&gt;#82&lt;/a&gt;&lt;/sub&gt;
&lt;/td&gt;
&lt;/tr&gt;
&lt;tr&gt;
&lt;td valign="top" width="33%"&gt;
&lt;b&gt;&lt;code&gt;Error codes&lt;/code&gt;&lt;/b&gt;&lt;br&gt;
&lt;sub&gt;&lt;code&gt;errors.ts · en/fr/de&lt;/code&gt;&lt;/sub&gt;
&lt;p&gt;
course.notPlaced&lt;br&gt;
lesson.notFound&lt;br&gt;
lesson.invalidScore
&lt;/p&gt;
&lt;sub&gt;Referenced in &lt;a href="https://github.com/VictorBro/ft_transcendence/issues/77"&gt;#77&lt;/a&gt; &lt;a href="https://github.com/VictorBro/ft_transcendence/issues/81"&gt;#81&lt;/a&gt; &lt;a href="https://github.com/VictorBro/ft_transcendence/issues/82"&gt;#82&lt;/a&gt;&lt;/sub&gt;
&lt;/td&gt;
&lt;td width="33%"&gt;&lt;/td&gt;
&lt;td width="33%"&gt;&lt;/td&gt;
&lt;/tr&gt;
&lt;/table&gt;
<h2>🔀 Relations between formats</h2>
<p>How one shape turns into another as data moves through the layers. The square shows the group each format belongs to.</p>

From |   | To | What happens
-- | -- | -- | --
🟪 LessonDraft | → | 🟧 LessonEntry | The generator's title, summary and brief are merged into the outline classification.
🟧 LessonOutlineEntry | → | 🟧 LessonEntry | Keeps id, kind, topic, theme; drops workingTitle and intent. lesson-files.spec enforces the match.
🟧 LessonFile | → | 🟦 seedLessons | Parsed with LessonFileSchema; bad files and duplicate ids fail by name.
🟦 seedLessons | → | 🟩 Lesson | Adds lang and level from the file, position from the array index. Upserts only changes.
🟪 LessonBrief | → | 🟩 Lesson.brief | Validated by Zod on the way in, stored as untyped Json, never selected by the read routes.
🟪 Enums | → | 🟩 Prisma enums | LESSON_KINDS and THEMES mirror LessonKind and Theme; kept in sync by hand.
🟩 Lesson + LessonResult | → | 🟥 LessonCard | Mapped to rule types in #80, then to a card; no result means status todo and nulls.
🟥 LessonCard | → | 🟥 Today, LessonPage | Both views are containers of cards.
🟥 LessonQuery | → | 🟥 LessonPage | Filters, sort, group and page drive the in-memory search; total follows filters, levelTotal doesn't.
🟩 UserLevel streak cols | → | 🟥 Today.streak | streak, bestStreak and lastGoalDay become current, best and today via currentStreak.
🟥 FinishLesson | → | 🟩 LessonResult, UserLevel | Upserts the result (best score kept) and may write the streak.
🟩 LessonResult, UserLevel | → | 🟥 FinishResult | countedToday and doneCount come from that day's rows; goalJustMet is true only when this call wrote the streak.

</body></html><!--EndFragment-->
</body>
</html># Lessons data model

Every lesson format of the Course Roadmap and Lessons milestone, grouped by layer: the shared contract, the content files, the checks and seed that guard the database, the Prisma models, and the API schemas. Each card lists the issues that reference it. References cover [[#77](https://github.com/VictorBro/ft_transcendence/issues/77)](https://github.com/VictorBro/ft_transcendence/issues/77) and [[#79](https://github.com/VictorBro/ft_transcendence/issues/79)](https://github.com/VictorBro/ft_transcendence/issues/79)–[[#82](https://github.com/VictorBro/ft_transcendence/issues/82)](https://github.com/VictorBro/ft_transcendence/issues/82).

**Legend:** 🟪 Shared contract · 🟧 Content files · 🟦 CI checks + seed · 🟩 Database · 🟥 API schemas

## 🟪 Shared contract

*defined in [[#77](https://github.com/VictorBro/ft_transcendence/issues/77)](https://github.com/VictorBro/ft_transcendence/issues/77) · `packages/shared/src/schemas/lesson.ts`*

Zod schemas, enums, constants and helpers imported by the generator, seed, API and web. No database access, so it lands first and unblocks everything else.

<table>
<tr>
<td valign="top" width="33%">
<b><code>LessonDraft</code></b><br>
<sub><code>what the generator asks for</code></sub>
<p>
<b>title</b>: 1–80<br>
<b>summary</b>: 1–200<br>
<b>brief</b>: LessonBrief
</p>
<sub>Referenced in <a href="https://github.com/VictorBro/ft_transcendence/issues/77">#77</a></sub>
</td>
<td valign="top" width="33%">
<b><code>LessonBrief</code></b><br>
<sub><code>strict · strings ≤300</code></sub>
<p>
<b>objective</b><br>
<b>points</b> 2–6, <b>examples</b> 3–8<br>
<b>pitfalls</b> 1–4<br>
<b>vocabulary</b> 6–15 {term ≤60, gloss ≤120}<br>
required when kind=vocabulary
</p>
<sub>Referenced in <a href="https://github.com/VictorBro/ft_transcendence/issues/77">#77</a> <a href="https://github.com/VictorBro/ft_transcendence/issues/79">#79</a> <a href="https://github.com/VictorBro/ft_transcendence/issues/81">#81</a></sub>
</td>
<td valign="top" width="33%">
<b><code>LessonId</code></b><br>
<sub><code>primary key, never changes</code></sub>
<p>
&lt;lang&gt;-&lt;english-words&gt;<br>
[a-z-], max 64<br>
no level in the id
</p>
<sub>Referenced in <a href="https://github.com/VictorBro/ft_transcendence/issues/77">#77</a> <a href="https://github.com/VictorBro/ft_transcendence/issues/79">#79</a> <a href="https://github.com/VictorBro/ft_transcendence/issues/81">#81</a> <a href="https://github.com/VictorBro/ft_transcendence/issues/82">#82</a></sub>
</td>
</tr>
<tr>
<td valign="top" width="33%">
<b><code>Enums</code></b><br>
<sub><code>constant lists</code></sub>
<p>
<b>LESSON_KINDS</b>: grammar, vocabulary, functions, reading<br>
<b>THEMES</b>: 14 Threshold themes<br>
<b>TOPICS</b>: stays in item.ts
</p>
<sub>Referenced in <a href="https://github.com/VictorBro/ft_transcendence/issues/77">#77</a> <a href="https://github.com/VictorBro/ft_transcendence/issues/79">#79</a> <a href="https://github.com/VictorBro/ft_transcendence/issues/81">#81</a></sub>
</td>
<td valign="top" width="33%">
<b><code>Constants</code></b><br>
<sub><code>per level + global</code></sub>
<p>
<b>LESSONS_PER_LEVEL</b>, <b>KIND_SHARES</b><br>
LESSON_MINUTES=10, EXTRA_COUNT=3<br>
PASS_MARK=70, LEVEL_PASS_SHARE=0.8<br>
PAGE_SIZE=20, title/summary limits
</p>
<sub>Referenced in <a href="https://github.com/VictorBro/ft_transcendence/issues/77">#77</a> <a href="https://github.com/VictorBro/ft_transcendence/issues/80">#80</a> <a href="https://github.com/VictorBro/ft_transcendence/issues/81">#81</a></sub>
</td>
<td valign="top" width="33%">
<b><code>Helpers</code></b><br>
<sub><code>functions</code></sub>
<p>
<b>foldText</b>: NFD, strip marks, lower, ß→ss, œ→oe, æ→ae<br>
<b>outlineFileName</b>, <b>lessonFileName</b>
</p>
<sub>Referenced in <a href="https://github.com/VictorBro/ft_transcendence/issues/77">#77</a> <a href="https://github.com/VictorBro/ft_transcendence/issues/79">#79</a> <a href="https://github.com/VictorBro/ft_transcendence/issues/81">#81</a></sub>
</td>
</tr>
</table>

## 🟧 Content files (JSON)

*defined in [[#77](https://github.com/VictorBro/ft_transcendence/issues/77)](https://github.com/VictorBro/ft_transcendence/issues/77) · `content/`*

The authored source of truth, committed to git. Outlines are the plan for a level; lesson files are the finished content the generator produces from them. One file per language and level.

<table>
<tr>
<td valign="top" width="50%">
<b><code>LessonOutlineFile</code></b><br>
<sub><code>outlines/&lt;lang&gt;-&lt;level&gt;.json</code></sub>
<p>
<b>lang</b><br>
<b>level</b><br>
<b>entries</b>: LessonOutlineEntry[]<br>
count = LESSONS_PER_LEVEL[level]
</p>
<sub>Referenced in <a href="https://github.com/VictorBro/ft_transcendence/issues/77">#77</a></sub>
</td>
<td valign="top" width="50%">
<b><code>LessonOutlineEntry</code></b><br>
<sub><code>classification + plan</code></sub>
<p>
<b>id</b>: LessonId<br>
<b>kind</b>: LessonKind<br>
<b>topic?</b> grammar only<br>
<b>theme?</b> all other kinds<br>
<b>workingTitle</b>, <b>intent</b>
</p>
<sub>Referenced in <a href="https://github.com/VictorBro/ft_transcendence/issues/77">#77</a></sub>
</td>
</tr>
<tr>
<td valign="top" width="50%">
<b><code>LessonFile</code></b><br>
<sub><code>lessons/&lt;lang&gt;-&lt;level&gt;.json</code></sub>
<p>
<b>lang</b><br>
<b>level</b><br>
<b>lessons</b>: LessonEntry[]<br>
same ids + order as outline
</p>
<sub>Referenced in <a href="https://github.com/VictorBro/ft_transcendence/issues/77">#77</a> <a href="https://github.com/VictorBro/ft_transcendence/issues/79">#79</a></sub>
</td>
<td valign="top" width="50%">
<b><code>LessonEntry</code></b><br>
<sub><code>classification + draft</code></sub>
<p>
<b>id, kind, topic?, theme?</b><br>
<b>title</b>, <b>summary</b><br>
<b>brief</b>: LessonBrief<br>
no lang / level / position
</p>
<sub>Referenced in <a href="https://github.com/VictorBro/ft_transcendence/issues/77">#77</a> <a href="https://github.com/VictorBro/ft_transcendence/issues/79">#79</a></sub>
</td>
</tr>
</table>

## 🟦 CI checks and seed

*specs in [[#77](https://github.com/VictorBro/ft_transcendence/issues/77)](https://github.com/VictorBro/ft_transcendence/issues/77) · seed in [[#79](https://github.com/VictorBro/ft_transcendence/issues/79)](https://github.com/VictorBro/ft_transcendence/issues/79)*

Gatekeepers between files and database. The specs reject content that breaks rules the schemas can't express alone; the seed loads valid files into Postgres and refuses to delete shipped lessons.

<table>
<tr>
<td valign="top" width="33%">
<b><code>outline-files.spec</code></b><br>
<sub><code>apps/api/src/lessons/</code></sub>
<p>
parses, file name matches<br>
exactly LESSONS_PER_LEVEL<br>
kind share ±10 pts, ≥5 %<br>
ids unique across 6 files
</p>
<sub>Referenced in <a href="https://github.com/VictorBro/ft_transcendence/issues/77">#77</a></sub>
</td>
<td valign="top" width="33%">
<b><code>lesson-files.spec</code></b><br>
<sub><code>apps/api/src/lessons/</code></sub>
<p>
parses, outline exists<br>
ids, kind, topic, theme = outline<br>
titles unique after foldText<br>
COMPLETE_LANGUAGES → 6 files
</p>
<sub>Referenced in <a href="https://github.com/VictorBro/ft_transcendence/issues/77">#77</a></sub>
</td>
<td valign="top" width="33%">
<b><code>seedLessons(dir, prisma)</code></b><br>
<sub><code>prisma/seed.ts · db:seed</code></sub>
<p>
parses with LessonFileSchema<br>
duplicate id → fail<br>
id only in db → fail<br>
upsert, position = index+1<br>
only diffs, one transaction
</p>
<sub>Referenced in <a href="https://github.com/VictorBro/ft_transcendence/issues/79">#79</a></sub>
</td>
</tr>
</table>

## 🟩 Database (Prisma)

*defined in [[#79](https://github.com/VictorBro/ft_transcendence/issues/79)](https://github.com/VictorBro/ft_transcendence/issues/79) · migration `add_lessons`*

Runtime storage. Lesson is a read-only copy of the files, written only by the seed. LessonResult and the streak columns hold learner state.

<table>
<tr>
<td valign="top" width="50%">
<b><code>Lesson</code></b><br>
<sub><code>idx(lang, level, position)</code></sub>
<p>
<b>id</b> String PK<br>
<b>lang</b> Language, <b>level</b> Level<br>
<b>position</b> Int, <b>kind</b> LessonKind<br>
<b>topic</b> Topic?, <b>theme</b> Theme?<br>
<b>title</b>, <b>summary</b>, <b>brief</b> Json<br>
<b>updatedAt</b>
</p>
<sub>Referenced in <a href="https://github.com/VictorBro/ft_transcendence/issues/79">#79</a> <a href="https://github.com/VictorBro/ft_transcendence/issues/80">#80</a> <a href="https://github.com/VictorBro/ft_transcendence/issues/81">#81</a> <a href="https://github.com/VictorBro/ft_transcendence/issues/82">#82</a></sub>
</td>
<td valign="top" width="50%">
<b><code>LessonResult</code></b><br>
<sub><code>pk(userLevelId, lessonId)</code></sub>
<p>
<b>userLevelId</b> → UserLevel, cascade<br>
<b>lessonId</b> → Lesson, restrict<br>
<b>score</b> Int<br>
<b>day</b> Date<br>
<b>finishedAt</b> DateTime
</p>
<sub>Referenced in <a href="https://github.com/VictorBro/ft_transcendence/issues/79">#79</a> <a href="https://github.com/VictorBro/ft_transcendence/issues/80">#80</a> <a href="https://github.com/VictorBro/ft_transcendence/issues/81">#81</a> <a href="https://github.com/VictorBro/ft_transcendence/issues/82">#82</a></sub>
</td>
</tr>
<tr>
<td valign="top" width="50%">
<b><code>UserLevel</code></b><br>
<sub><code>existing, extended</code></sub>
<p>
… existing fields<br>
<b>+ streak</b> Int = 0<br>
<b>+ bestStreak</b> Int = 0<br>
<b>+ lastGoalDay</b> Date?
</p>
<sub>Referenced in <a href="https://github.com/VictorBro/ft_transcendence/issues/79">#79</a> <a href="https://github.com/VictorBro/ft_transcendence/issues/80">#80</a> <a href="https://github.com/VictorBro/ft_transcendence/issues/81">#81</a> <a href="https://github.com/VictorBro/ft_transcendence/issues/82">#82</a></sub>
</td>
<td valign="top" width="50%">
<b><code>New enums</code></b><br>
<sub><code>prisma</code></sub>
<p>
<b>LessonKind</b><br>
<b>Theme</b>
</p>
<sub>Referenced in <a href="https://github.com/VictorBro/ft_transcendence/issues/79">#79</a></sub>
</td>
</tr>
</table>

## 🟥 API schemas

*defined in [[#77](https://github.com/VictorBro/ft_transcendence/issues/77)](https://github.com/VictorBro/ft_transcendence/issues/77) · nullable, not optional*

Request and response shapes between API and web: the daily view, the searchable list, and finishing a lesson. Queries never fail on a bad URL; they fall back to defaults.

<table>
<tr>
<td valign="top" width="33%">
<b><code>LessonCard</code></b><br>
<sub><code>no brief</code></sub>
<p>
<b>id, level, position, kind</b><br>
<b>topic | theme</b>: null by kind<br>
<b>title, summary, status</b><br>
<b>score, day, finishedAt</b>: null if never started
</p>
<sub>Referenced in <a href="https://github.com/VictorBro/ft_transcendence/issues/77">#77</a> <a href="https://github.com/VictorBro/ft_transcendence/issues/81">#81</a></sub>
</td>
<td valign="top" width="33%">
<b><code>LessonStatus</code></b><br>
<sub><code>enum</code></sub>
<p>
todo | failed | done
</p>
<sub>Referenced in <a href="https://github.com/VictorBro/ft_transcendence/issues/77">#77</a> <a href="https://github.com/VictorBro/ft_transcendence/issues/80">#80</a> <a href="https://github.com/VictorBro/ft_transcendence/issues/81">#81</a></sub>
</td>
<td valign="top" width="33%">
<b><code>Today</code></b><br>
<sub><code>daily view</code></sub>
<p>
<b>day, target, met</b><br>
<b>done, proposed, extra</b>: LessonCard[]<br>
<b>streak</b> {current, best, today}<br>
<b>progress</b> {total, attempted, passed, needed, complete}<br>
<b>levelAfter</b>
</p>
<sub>Referenced in <a href="https://github.com/VictorBro/ft_transcendence/issues/77">#77</a> <a href="https://github.com/VictorBro/ft_transcendence/issues/80">#80</a> <a href="https://github.com/VictorBro/ft_transcendence/issues/81">#81</a></sub>
</td>
</tr>
<tr>
<td valign="top" width="33%">
<b><code>LessonQuery</code></b><br>
<sub><code>url params, .catch → default</code></sub>
<p>
<b>q</b> trimmed, ≤100<br>
<b>status, kind, topic, theme</b>: comma lists<br>
<b>sort</b>=position, <b>dir</b>=asc<br>
<b>group</b>=none, <b>page</b>=1
</p>
<sub>Referenced in <a href="https://github.com/VictorBro/ft_transcendence/issues/77">#77</a> <a href="https://github.com/VictorBro/ft_transcendence/issues/81">#81</a></sub>
</td>
<td valign="top" width="33%">
<b><code>LessonPage</code></b><br>
<sub><code>paginated list</code></sub>
<p>
<b>day</b>, <b>levelTotal</b><br>
<b>items</b>: LessonCard[]<br>
<b>total, page, pageSize</b>
</p>
<sub>Referenced in <a href="https://github.com/VictorBro/ft_transcendence/issues/77">#77</a> <a href="https://github.com/VictorBro/ft_transcendence/issues/81">#81</a></sub>
</td>
<td valign="top" width="33%">
<b><code>FinishLesson → FinishResult</code></b><br>
<sub><code>PUT …/lessons/:id/result</code></sub>
<p>
in: <b>score</b> int 0–100<br>
out: <b>countedToday</b>, <b>doneCount</b>, <b>target</b>, <b>goalJustMet</b>
</p>
<sub>Referenced in <a href="https://github.com/VictorBro/ft_transcendence/issues/77">#77</a> <a href="https://github.com/VictorBro/ft_transcendence/issues/82">#82</a></sub>
</td>
</tr>
<tr>
<td valign="top" width="33%">
<b><code>Error codes</code></b><br>
<sub><code>errors.ts · en/fr/de</code></sub>
<p>
course.notPlaced<br>
lesson.notFound<br>
lesson.invalidScore
</p>
<sub>Referenced in <a href="https://github.com/VictorBro/ft_transcendence/issues/77">#77</a> <a href="https://github.com/VictorBro/ft_transcendence/issues/81">#81</a> <a href="https://github.com/VictorBro/ft_transcendence/issues/82">#82</a></sub>
</td>
<td width="33%"></td>
<td width="33%"></td>
</tr>
</table>

## 🔀 Relations between formats

How one shape turns into another as data moves through the layers. The square shows the group each format belongs to.

| From | | To | What happens |
|---|:-:|---|---|
| 🟪 `LessonDraft` | → | 🟧 `LessonEntry` | The generator's title, summary and brief are merged into the outline classification. |
| 🟧 `LessonOutlineEntry` | → | 🟧 `LessonEntry` | Keeps id, kind, topic, theme; drops workingTitle and intent. lesson-files.spec enforces the match. |
| 🟧 `LessonFile` | → | 🟦 `seedLessons` | Parsed with LessonFileSchema; bad files and duplicate ids fail by name. |
| 🟦 `seedLessons` | → | 🟩 `Lesson` | Adds lang and level from the file, position from the array index. Upserts only changes. |
| 🟪 `LessonBrief` | → | 🟩 `Lesson.brief` | Validated by Zod on the way in, stored as untyped Json, never selected by the read routes. |
| 🟪 `Enums` | → | 🟩 Prisma enums | LESSON_KINDS and THEMES mirror LessonKind and Theme; kept in sync by hand. |
| 🟩 `Lesson` + `LessonResult` | → | 🟥 `LessonCard` | Mapped to rule types in [[#80](https://github.com/VictorBro/ft_transcendence/issues/80)](https://github.com/VictorBro/ft_transcendence/issues/80), then to a card; no result means status todo and nulls. |
| 🟥 `LessonCard` | → | 🟥 `Today`, `LessonPage` | Both views are containers of cards. |
| 🟥 `LessonQuery` | → | 🟥 `LessonPage` | Filters, sort, group and page drive the in-memory search; total follows filters, levelTotal doesn't. |
| 🟩 `UserLevel` streak cols | → | 🟥 `Today.streak` | streak, bestStreak and lastGoalDay become current, best and today via currentStreak. |
| 🟥 `FinishLesson` | → | 🟩 `LessonResult`, `UserLevel` | Upserts the result (best score kept) and may write the streak. |
| 🟩 `LessonResult`, `UserLevel` | → | 🟥 `FinishResult` | countedToday and doneCount come from that day's rows; goalJustMet is true only when this call wrote the streak. |
