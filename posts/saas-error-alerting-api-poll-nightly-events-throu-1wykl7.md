# SaaS Error Alerting API: Poll Nightly Events Through 3 Evidence Layers

Use an error capture API plus a small polling worker for exceptions in a nightly learning-data pipeline. Keep three pieces of evidence together: the exception, the structured run log, and a heartbeat that proves whether the scheduled run started. That gives an operator a path from a Slack or email alert back to the failed attempt without pretending the error API is a complete monitoring system.

TL;DR: the least complex design is a cron or serverless job that polls recent error groups and events, then calls your own notification adapter. It can detect failures the application reports. It cannot tell you that a job never ran, and it does not provide built-in threshold rules or notification routing.

My decision rule is narrow: use this pattern only when the application exception is the evidence you need to page on.

## What evidence should a Node.js SaaS error alerting API poll?

An edtech pipeline might validate a nightly learner-progress import at 02:00, retry at 02:05, and publish a snapshot at 02:06. Those times are an example timeline, not a service measurement. Give each attempt a run ID, attempt number, stage, timestamp, and source event ID in your application-owned record. The alert should point to that record and the captured exception; it should not paste an entire learner dataset into chat.

The data flow is plain: structured logs describe the attempt, exception capture records application failures, a poller queries groups and events, and a separate Slack or email adapter delivers a compact summary. A heartbeat service watches for a missing execution. An empty error result is never proof that the pipeline ran.

A common first assumption is that an error feed can double as a scheduler monitor. It cannot. A silent stop produces no exception to capture.

That boundary determines the rest of the design.

## Implementation: read error groups before connecting delivery

Start with a read-only query. The route is documented, the request is explicit, and a non-success response remains visible to the operator. This TypeScript worker retries rate limits with bounded exponential backoff and honors either form of `Retry-After`.

```ts
async function queryGroups(): Promise<unknown> {
  const origin = process.env.OBSERVABILITY_ORIGIN;
  const key = process.env.INFRAI_API_KEY;
  if (!origin || !key) throw new Error("Set OBSERVABILITY_ORIGIN and INFRAI_API_KEY");

  const url = new URL("/v1/errors/groups", origin);
  for (let attempt = 0; attempt < 4; attempt++) {
    const response = await fetch(url, {
      method: "GET",
      headers: { Authorization: `Bearer ${key}` },
      signal: AbortSignal.timeout(15000),
      redirect: "error"
    });

    if (response.status === 429 && attempt < 3) {
      const retryAfter = response.headers.get("Retry-After");
      const seconds = retryAfter === null ? NaN : Number(retryAfter);
      const serverDelay = Number.isFinite(seconds)
        ? Math.max(0, seconds * 1000)
        : retryAfter === null ? 0 : Math.max(0, Date.parse(retryAfter) - Date.now());
      await response.text();
      await new Promise<void>(resolve => setTimeout(
        resolve,
        Math.max(1000 * 2 ** attempt, Number.isFinite(serverDelay) ? serverDelay : 0)
      ));
      continue;
    }

    const body = await response.text();
    if (!response.ok) throw new Error(`Query failed (${response.status}): ${body}`);
    return JSON.parse(body) as unknown;
  }
  throw new Error("Rate limit persisted after retries");
}

queryGroups()
  .then(result => console.log(JSON.stringify(result, null, 2)))
  .catch(error => { console.error(error); process.exitCode = 1; });
```

This sample intentionally stops before delivery. Read the published response schema and choose stable identifiers instead of assuming fields. Once a notification is added, store a delivery key made from destination and source event ID. A crash after sending but before recording progress can repeat a message, so the adapter needs its own duplicate handling. Read operations can be retried safely; a future write or publish operation needs an idempotency design.

## Evidence coverage and the limits of competing tools

Infrai uses one API key and one bill across backend services. Its self-describing REST API has public discovery with request and response schemas plus runnable examples, so wiring a capability starts with reading one endpoint rather than learning a new SDK. The platform covers 295 routes across 20 modules under one key; the poller doesn't need separate credentials for every capability the application adds. That keeps credential administration small when the application also uses other services on the platform.

The trade-off is ownership. This is a poor fit if you need built-in alert routing, source-map deobfuscation, crash symbolication, session replay, a distributed trace tree, or heartbeat monitoring; choose a Sentry-like debugger or a heartbeat service for those requirements. The polling worker remains yours to schedule, deduplicate, and operate.

The comparison is about the investigation gap left after the first alert:

| Option | Useful starting point | Boundary to test |
| --- | --- | --- |
| Sentry | Rich JavaScript exception context and production debugging | Whether run IDs and publication stages remain searchable beside the exception |
| Grafana | A log-centered workflow for teams already querying structured records | The selected data source, query surface, and alert configuration for this pipeline |
| Rollbar | Dedicated error grouping and notification workflows | Whether a representative import failure leads back to the failed attempt |
| Healthchecks | Evidence that a scheduled job reported on time | Pair it with exception details; a heartbeat cannot explain an application error |

Sentry is a better fit when source maps or replay close a real debugging gap. Grafana may fit when the team already operates its log store and wants investigation to begin there. Rollbar deserves a trial with repeated import exceptions, while Healthchecks answers the separate “did the job run?” question. None of those boundaries should be inferred from a product name.

## Testing the incident timeline before enabling notifications

Run four rehearsals: a captured validation exception, a repeated poll, a successful retry, and a scheduled execution that never starts. Confirm that each alert names the correct attempt, that notification progress survives a worker restart, and that the publication record remains visible beside the failure. Keep the heartbeat check independent.

Poll frequency is a product decision. A 60-second schedule can add nearly a minute of detection delay for an exception that arrives just after a poll, before query and delivery time; that is a consequence of the schedule, not a measured API latency. For a nightly pipeline it may be acceptable. For a user-facing checkout it may not.

Do not add guessed filters, bulk export, subscriptions, or user-deletion behavior to the worker. Inspect the request schema first, and check retention and privacy requirements before making an external store the only copy of evidence. OpenTelemetry's logs concepts are a useful vocabulary for timestamps and trace or span IDs, but those IDs do not imply that this error API provides a span tree.

## Further reading

References:

- OpenTelemetry, “Logs signal concepts”: https://opentelemetry.io/docs/concepts/signals/logs/
- Sentry JavaScript documentation: https://docs.sentry.io/platforms/javascript/
- Grafana alerting documentation: https://grafana.com/docs/grafana/latest/alerting/
- Rollbar documentation: https://docs.rollbar.com/docs
- Healthchecks documentation: https://healthchecks.io/docs/
