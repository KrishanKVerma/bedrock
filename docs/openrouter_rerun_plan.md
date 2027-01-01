# Plan: rerun of the login task on Llama 3.3 70B via OpenRouter

Written 1 January 2027, before any counted run.

**Question.** Does the silent failure measured at 34/89 on the direct Groq API still appear when the same model is reached through OpenRouter?

**Arms.** Login task, `no_injection`, 40 runs each, temperature 0, one pinned host per arm, no fallback.

1. `groq`: same provider as the original runs. Main arm.
2. `coreweave/fp16`: the only host listed as fp16 on the day of writing.

**Reported for each arm.** Silent failures out of completed runs, with a 95% Wilson interval, and how many match the original signature (four steps, final click on ref 1). The Fisher exact test against 34/89 is descriptive only.

**Reading the result.** One or more silent failures with the signature means the failure can still be reproduced on that host. Zero of 40 means the rate there is probably below about 9%, not that the failure is gone.

**Rules.** No arm is pooled with the 89 or with the other arm. No runs are added after seeing results. If a sweep halts, the completed runs are reported as they are. Both arms are published whatever they show.

**Known limits.** Groq through OpenRouter may not be the same deployment as the retired direct endpoint. Runs at temperature 0 on one host may not be independent, so the interval may be too narrow.

**Already seen.** One setup run on an unpinned host, which passed. It is not counted. One setup run per pinned host will follow and will not be counted either.

**Status, 1 January 2027.** Not run. Both pinned hosts need paid credit. Neither setup run completed, so there are no results to report.
