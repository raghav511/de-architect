# Improvement backlog

Top unblocked item goes next. Each item: goal served (1 understand, 2 remember, 3 perform, 4 apply, 5 keep coming back) and how it is tested.

## Next

2. **Ship the recorded reels** (2): every iteration, run `tools/reels/build.py` to link the Heart recordings finished so far and ship them; when the recording of all 1,194 reels finishes, ship the last batch. Test: reels flow, every beat has audio.
4. **Architect's lens: Spark (s03)** (1, 3). Same test.
8. **Architect's lens: Snowflake and Databricks (s08)** (1, 3).
9. **Architect's lens: Debezium and CDC (s06)** (1, 3).
10. **Architect's lens: Flink and streaming engines (s05)** (1, 3).
11. **Architect's lens: Postgres internals (d01)** (1, 3).
12. **Module O1: data mesh and data products** (1, 4): after s10; add to BASE_MODS, sw.js PROGRAM, validate.py mods; chapter, lab, quiz, interview, reels. Test: validate, path order, learn flow.
13. **Module O2: golden paths and self-serve templates** (1, 4).
14. **Module O3: governance (contracts, lineage, access, PII, retention)** (1, 4).
15. **Module O4: running the platform as a product (SLOs, adoption, cost showback, roadmap)** (1, 4).
16. **Module O5: capstone foundation blueprint** (4): after r01; end-to-end design using the simulator. Test: simulator scenario passes, capstone steps tick.
17. **Live scorecards in the nightly coach digest** (`tools/coach/coach.py`) (3). Test: digest includes the last live mock's averages and weakest dimension.
18. **In-browser labs for modules 2, 3, 7, 8** where they still assume Docker or a cloud account (4). One module per iteration.
19. **Duplicate guard for company questions** in `tools/validate.py` (same normalised question text under two ids) (5).
20. **iPhone Safari pass** with the simulator or mobile-mcp (5): Today, Reels audio, live mock mic, simulator touch.
21. **Review 2026-11-21: Spark Real-Time Mode with aggregations and dedup** (s05 5.7): only an aggregator reported it so far; confirm on the Spark or Databricks release notes, then update 5.7 and its reels. Test: validate, reels build.
22. **Review 2026-11-21: deny policies on AI securables and pipeline flows as Unity Catalog objects** (o03, beta on Databricks 12 Nov): one paragraph in the access section once GA. Test: validate.
23. **Review 2026-11-21: company questions have not grown since 7 Nov** (`data/recent.json`): the refresh cannot confirm dated reports from search summaries alone; try public dated sources (LeetCode Discuss, Medium posts with dates) and log what was searched. Test: refresh note lists searches.
24. **Review 2026-11-21: reel beats for the 8.4 dynamic tables default and 4.6 batched tests**: add one Inside and caveats beat each in `tools/reels/auto/s08.json` and `s04.json` and record them. Test: build.py, voice.py.
26. **Review 2026-11-27: 36 chapter sections have no reel series** (a03 A3.6, a06 A6.10 to A6.12, c13 four, c14 three, c15 two, o04 seven, o05 eight, s09 9.6): `python3 tools/reels/write.py <mid>` one module a night, then build and record. Test: build.py, smoke Reels.
27. **Review 2026-11-27: a network layer and customer-owned retention in guardrails** (a06 A6.11): AWS WAF AI Security rules for LLM, MCP and A2A endpoints (GA 23 Nov) and Anthropic Enterprise Frontier Safeguards (beta); one paragraph and one interview question. Test: validate.
28. **Review 2026-11-27: vector sizing with 16, 4 and 2 bits per dimension** (a05 A5.9, OpenSearch 3.9): extend the 10 million documents sizing answer. Test: validate.
29. **Review 2026-11-27: AI 7 has no design problem** (validate.py warning): add one to `data/design.json`. Test: validate has no warning for a07.
30. **Review 2026-12-04: managed CDC into Iceberg** (s06 6.9 and the platform step): Aurora PostgreSQL to S3 Tables replication is in preview since 2 Dec 2026; once it is generally available, add it to the lens row on when to move off Debezium, with lag, deletes and reconciliation as the questions to ask. Test: validate, steps check.
31. **Review 2026-12-04: Postgres 19 in the D1.9 reels**: the lens text now covers REPACK CONCURRENTLY, parallel autovacuum, logical decoding without a restart, WAIT FOR LSN and pg_plan_advice; add one Inside and caveats beat on them to `tools/reels/auto/d01.json` and record it. Test: build.py, voice.py.
32. **Review 2026-12-04: model ids in lab code** (s02 chapter example uses a dated Claude Haiku 4.5 id; Claude Sonnet 4.5 was retired on the API on 30 Nov 2026): check each model id in `data/program/*.txt` against the current models page and prefer an alias or a note that ids retire. Test: validate.
33. **Review 2026-12-04: a data quality gate in the warehouse** (s09 9.4): Snowflake violation actions on data metric functions (preview 1 Dec 2026) skip downstream dynamic table refreshes; one sentence in write, audit, publish once it is generally available. Test: validate.
34. **Review 2026-12-11: who a semantic view runs as** (a04 A4.3 and o03 O3.3): Snowflake caller's-rights and composable semantic views are in preview since 11 Dec 2026; once generally available, add one paragraph to A4.3 on owner's versus caller's rights for a metric layer that an agent queries, and on shared definitions imported by domain views. Test: validate.
35. **Review 2026-12-11: workload routing by label** (o04 O4.5): BigQuery conditional reservation assignments with precedence are in preview since 9 Dec 2026; once generally available, add a sentence on routing interactive and batch work by job label, and on labels as a control that showback must check. Test: validate.
37. **Review 2026-12-11: tokenised filters in the O3.4 reels**: O3.4 now says to compare tokens instead of detokenising the column; add one Inside and caveats beat on it to `tools/reels/auto/o03.json` and record it. Test: build.py, voice.py.
38. **Review 2026-12-19: stateless MCP in the 7.9 example and the A3.4 reels**: A3.4 now says MCP over HTTP is stateless since the July 2026 specification (no handshake or session, HTTP with server-sent events and sampling deprecated); check 7.9's Python example against the current SDK and add one Inside and caveats beat to the A3.4 reels in `tools/reels/auto/a03.json`, then build and record.
39. **Review 2026-12-19: a real-time read warehouse in 10.4** (s10 choosing a serving store): Databricks Lakehouse Real-Time is in Public Preview since 16 Dec 2026 (read-only, sub-second, guardrails on files and shuffle); once generally available, add a row to 10.4's table on serving straight from the lakehouse and when a key-value or OLAP store still wins.
40. **Review 2026-12-19: incremental materialized views on open tables** (s02 2.9 and s04): Iceberg materialized views on AWS Glue 6.1 and EMR 8.2 refresh incrementally through filters and inner joins (17 Dec 2026); add a paragraph comparing them with dynamic tables and dbt incremental models, with the query shapes that cannot refresh incrementally.
41. **Review 2026-12-19: a quiz question on Databricks search optimization** (s08): 8.8 now names it beside Snowflake's; add one quiz question on when a search index helps and why a masked table cannot use it.

## Needs approval (do not build until the user approves in chat)

- **Rewrite git history** to remove the old Gmail author address and name from past commits (force push to main): only if the user says so.
- **GitHub secret scanning and push protection**: a repo setting the user turns on.
- Anything the morning suggestions routine proposes (`tools/insights/`).
- **UX proposals from the Mobbin benchmark** (`tools/crawl/UX.md`, 2026-11-07), each needs a yes before building: (1) Up next shows two section names and "+N more"; (2) a week strip of streak days on the level chip; (3) one primary button on Up next; (4) reel title and module at the bottom above the caption; (5) reel filters folded into one chip; (6) no 1/1175 counter in Shuffle; (7) one progress line for reels with many beats; (8) right or wrong right after each practice-quiz answer with a one-line why; (9) one Continue button in quizzes; (10) live mock Start and level on the first iPhone screen; (11) one way out of a quiz (Back or ✕, not both).

## Done

- Review 2026-12-19: A3.4 says MCP over HTTP is stateless since the July 2026 specification; A3.1 says slow tools return a job id and are collected later (async tools; was item 36); the 8.8 lens names Databricks search optimization beside Snowflake's, with its row filter and mask limit; 6.6 adds the CDC log removed before it was read.
- Review 2026-12-11: O3.3 says tags carry row rules as well as masks (Snowflake tag-based policies, Databricks ABAC on views); O3.4 adds the tokenised-filter rule with Snowflake tokenization policies and inverse functions and BigQuery format-preserving encryption; O3.5 puts shared UDFs in the lineage graph.
- Review 2026-12-04: Postgres 19 in the Postgres lens (D1.9: REPACK CONCURRENTLY, parallel autovacuum and scoring, wraparound warnings, logical decoding without a restart, sequence replication, WAIT FOR LSN, pg_plan_advice); was item 25.
- Reels page error (backlog 1): the cause was reel pictures in a shape the engine did not draw (flows given as steps or nodes) in a neighbouring reel; the engine now never throws on a picture, build.py normalizes and checks every picture, reels without beats are dropped; Q41; the reels journey no longer clicks a fixed option of a shuffled check.
- Unguessable quizzes (critic review item 3): per-attempt option order, answers by option, 189 options reworded (right option longest 87% → 21%), validate.py rule, quiz-same, Q36–Q39. Left: about 1,000 reel checks still have the right option longest (order is now shuffled; the daily reel review rewords up to 15 a day).
- 1.35.2: Iceberg architect's lens (2.9, linked from 8.5) with 6 internals answers (v3 deletion vectors), 3 interview and 3 quiz questions, 8 reels.
- 1.32.0: Kafka architect's lens (5.9) with 6 internals answers (v3 deletion vectors), 3 interview questions, 8 reels.
- 1.32.0: sign-in turned on with the exam app's client ID, sign-ins bound to Data Architect (nonce), cache clean-up limited to this app (user request: no data shared with the exam app).
- 1.31.1: `tools/smoke.js` (16 checks, Chromium and WebKit; 1 real issue found and fixed: start-up stuck on Loading when a download stalls) and a real-Safari reel check in the iOS Simulator.
- 1.31.0: Sign in with Google with 24-hour sessions (user request). Waiting on the user: create the OAuth client ID and set CLIENT_ID and OWNERS in the deployed sync script.
- 1.29.0: security review (secret scan on commit and ship, profile out of the repo, CSP, private commit email, grader sandbox reads) and the approved home page reorganization.
- 1.28.1: the 4 long-failing journeys pass (3 outdated tests, 1 real issue: New this week source links did not say they open a new tab).
- 1.28.0: QA trust release (22 trust tests, 15 confirmed issues fixed) and four-level reels for every section.
