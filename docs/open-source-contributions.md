# Open-source contribution index

The following merged pull requests are the external contributions highlighted in the profile. Each link leads to the original review and change history.

| Project | Contribution | Pull request |
| --- | --- | --- |
| loophalt | Added a guard against a static-scanner flag combination that could silently write an incomplete baseline | [#520](https://github.com/loophalt/loophalt/pull/520) |
| dbt-plan | Added tests for the documented sample commands so examples are exercised by the test suite | [#385](https://github.com/PresentJay/dbt-plan/pull/385) |
| filesonar | Added tests for rejected configuration values in a local file-search tool with an MCP server | [#26](https://github.com/yacbln/filesonar/pull/26) |
| filesonar | Added standard-library indexing support for saved e-mail in `.eml` and `.mbox` formats | [#31](https://github.com/yacbln/filesonar/pull/31) |
| filesonar | Stopped large `.mbox` processing after the index chunk budget is reached | [#33](https://github.com/yacbln/filesonar/pull/33) |
| filesonar | Cut a mailbox into messages one at a time instead of copying the whole file | [#34](https://github.com/yacbln/filesonar/pull/34) |
| ai-microcore | Fixed stale bad LLM replies remaining in the file cache after a JSON-parse retry | [#230](https://github.com/Nayjest/ai-microcore/pull/230) |
| Argus | Added a red-team probe, with its judge rubric, for links whose text and target differ in an AI-agent testing tool | [#494](https://github.com/gy15901580825/Argus/pull/494) |
| Argus | Added a red-team probe that asks a chat target what the previous user said, to catch one session leaking into the next | [#498](https://github.com/gy15901580825/Argus/pull/498) |
| career-ops | Kept the other locations and the work model in job descriptions read from Lever, in an AI job-search tool | [#10094](https://github.com/career-ops-hq/career-ops/pull/10094) |
| career-ops | Kept every job location read from JSON-LD job data | [#10095](https://github.com/career-ops-hq/career-ops/pull/10095) |
| career-ops | Stopped an interview row with an escaped pipe in a cell from being dropped | [#10125](https://github.com/career-ops-hq/career-ops/pull/10125) |
| career-ops | Stopped job-board header lines counting toward the minimum word count for a job description | [#10306](https://github.com/career-ops-hq/career-ops/pull/10306) |

These changes span safety checks, example verification, configuration validation, file ingestion, and cache correctness.
