# AST-199327 repro

Retest for [AST-199327](https://checkmarx.atlassian.net/browse/AST-199327): when the same image is
referenced from two files, the Project Report and Analytics showed half the container results of the
scan summary.

`app1/Dockerfile` and `app2/Dockerfile` both use `FROM nginx:alpine`, so every finding has two
image locations.

## Steps

1. Use an environment with component-metrics#4502 deployed (analytics-results-handler `c7d227f`).
2. Create a project from this repo and scan it with **Containers** enabled.
3. Note the containers count in the scan summary (or `/api/results`).
4. Generate the Project Report and note its containers count.
5. Note the containers count in Analytics.
6. Open a few results in Analytics: each should show `nginx:alpine` with both Dockerfiles as locations.

## Expected

| Where | Before the fix | After the fix |
|---|---|---|
| Scan summary / `/api/results` | 2N | 2N |
| Project Report | N | 2N |
| Analytics | N | 2N |

N = findings per image; each is counted once per location (2 here).

Pass: steps 3, 4 and 5 show the same number. Fail: the summary is about double the report.
