# Is the endpoint answering? (part 4)

Read these from **Serving > trainer-case-selection > Metrics**, with the time range set to cover your burst (cell 11 prints when it started and ended, in UTC: right after the burst, **Last 30 mins** covers it). Hover over a point to read its value. `calls.json`, written by cell 11, keeps your twenty calls and what came back.

The endpoint is shared and its charts may not show your broken calls: `calls.json` is the record of your own failures.

| Number | Value | Unit |
|---|---|---|
| Request rate (chart: Response rate) | 0.60 (peak at the burst, Dec 11 9:29 AM local) | per second |
| Error rate (chart: Response error rates; add the 4XX and 5XX lines) | 0.03 (4XX + 5XX, at the burst, Dec 11 9:29 AM local) | per second |
| Latency P50 (chart: Latency, p50) | 17 | ms |
| Latency P99 (chart: Latency, p99) | 19 | ms |

Failures I caused on purpose: 3 of my 20 calls: call 4 (a wrong token, 401), call 11 (a required field left out, 400) and call 17 (a timeout far too short, no status code). Each returned "no score now".

Share of my unbroken calls that failed: 0% (0 of 17; all 17 returned 200 with a score)

Is the endpoint answering as it should, against the limits in README.md? Write yes or no after "Verdict:".

Verdict: yes

Why: 0% of my 17 unbroken calls failed (limit: no more than 15%), and P99 latency is 19 ms (limit: under 30,000 ms). The 0.03 per second of errors comes from the 3 calls I broke on purpose (wrong token, missing field, too-short timeout), so they show a fault in my calls, not in the endpoint, and don't count against it.
