# Gaming SMS API: Replay Tests for Webhook and Polling Delivery Status

Choose the SMS API for app alerts that can pass a delivery-status replay test for a gaming compliance notice. The deciding constraint is whether an operator can reconstruct what happened to one notice, including uncertainty, after the application loses a status observation.

TL;DR: compare webhook and polling delivery status by feeding both paths into the same audit record and testing missing, repeated, and conflicting observations. A successful send request alone should never satisfy your application's delivery-evidence acceptance test. This is a proposed experiment and acceptance contract, with no measured provider results.

The narrow experiment below concerns a compliance notice for a player account. It doesn't establish that SMS meets any particular legal notice requirement. Define that requirement separately before choosing the evidence your system must retain.

## How should an SMS API expose delivery status for app alerts?

Start with a question an operator should be able to answer: which version of the notice was submitted for which account, what delivery evidence was subsequently observed, and what remained unresolved at the review deadline? Treat those as separate assertions. The proposed record links an internal notice identifier, a content version, a send-attempt identifier, a provider message identifier when available, and timestamped observations. Keep the exact notice content under a separate retention and access policy; a content version is useful only if the corresponding approved text remains recoverable.

Keep uncertainty visible.

For this test, define four local labels: accepted, delivered, failed, and unknown. They are application labels, not a claim that every SMS service exposes those exact states. Require an adapter to document which external evidence supports each mapping. In particular, don't let a label called delivered silently acquire the meaning of player acknowledgment or legal completion. Those meanings need their own evidence.

This is where a minimal integration can fail the proposed test. A single mutable status field may look sufficient on the account screen, but overwriting it discards the observations needed to explain a later disagreement. Choose an observation journal plus a derived display state. The trade-off is additional storage and reconciliation work in exchange for a record whose derivation can be inspected.

## Compare webhook and polling against the same deadline

Use two candidate adapters in the experiment: one receives webhook observations, and one fetches status through polling. Require both to return the same local observation shape. Whether a specific service supports either interface, authenticates callbacks, retains queryable history, or exposes a delivery timestamp must be checked in its current documentation before implementation. None of those capabilities should be inferred from the phrase simple SMS API.

For the webhook candidate, deliberately feed a repeated callback and then an older observation after a newer one. Check that the journal preserves the evidence without letting arrival order alone decide the outcome. Test receiver unavailability too, but don't assume callback retry behavior. The acceptance contract should say how an unresolved notice becomes visible when no further event arrives.

For polling, deliberately return the same observation twice, interrupt the poller, and restart it near the review deadline. Check that progress survives restart and that the notice still has an owner when its status remains unknown. Set a finite request budget and an escalation deadline as explicit experiment inputs. Don't present an arbitrary interval as a service guarantee.

The experiment therefore compares operational obligations as well as status access. Webhooks introduce a receiver that needs authentication and durable ingestion. Polling introduces a scheduler that needs durable progress and a request budget. A combined design is an option only when the service actually exposes both interfaces and the additional work resolves an identified evidence gap. For a solo builder, maintaining two paths needs a concrete justification.

## A focused replay test for conflicting observations

Use a synthetic fixture, not a fabricated delivery benchmark.

The example has 3 observations for 1 send attempt: accepted, delivered, and then accepted again. The last observation deliberately arrives late. Its timestamps are invented test inputs.

The TypeScript function below is a pure replay check suitable for a Node.js test runner. It retains the input observations and returns the strongest unambiguous outcome under a deliberately conservative local policy. If both delivered and failed appear, it requests review instead of guessing.

```ts
type Observation = {
  noticeId: string;
  attemptId: string;
  source: "webhook" | "poll";
  status: "accepted" | "delivered" | "failed" | "unknown";
  receivedAt: string;
};

function replay(observations: readonly Observation[]) {
  const journal = observations.map((event) => ({ ...event }));
  const attempts = new Set(
    journal.map((event) =>
      JSON.stringify([event.noticeId, event.attemptId])
    )
  );
  if (attempts.size > 1) {
    throw new Error("Replay one notice attempt at a time");
  }

  const statuses = new Set(journal.map((event) => event.status));
  const conflict = statuses.has("delivered") && statuses.has("failed");
  const outcome = conflict ? "review"
    : statuses.has("delivered") ? "delivered"
    : statuses.has("failed") ? "failed"
    : statuses.has("accepted") ? "accepted"
    : "unknown";

  return { journal, outcome };
}

const fixture: Observation[] = [
  { noticeId: "notice-163", attemptId: "attempt-a",
    source: "webhook", status: "accepted",
    receivedAt: "2026-12-01T10:00:00Z" },
  { noticeId: "notice-163", attemptId: "attempt-a",
    source: "webhook", status: "delivered",
    receivedAt: "2026-12-01T10:00:12Z" },
  { noticeId: "notice-163", attemptId: "attempt-a",
    source: "webhook", status: "accepted",
    receivedAt: "2026-12-01T10:00:15Z" },
];

const result = replay(fixture);
if (result.outcome !== "delivered" || result.journal.length !== 3) {
  throw new Error("Replay acceptance check failed");
}
```

Arrival time is retained as evidence of ingestion, not used as proof of the order in which delivery events occurred. Keep authenticated source evidence alongside the normalized observation in a real implementation. The function neither verifies callbacks nor persists anything; those are separate acceptance checks at the adapter and storage boundaries. It also intentionally avoids sending the notice again. A status replay should never create a second send attempt as a side effect.

To evaluate polling with the same fixture, change only the source field to poll. Extend the replay checks with these cases:

- Add a fourth observation with failed and require review.
- Add a repeated observation and verify that the outcome stays stable while the received evidence remains available.
- Pass an empty journal and require unknown.

These checks exercise the evidence policy without asserting how any external service behaves.

Preserve the contradiction.

## Keep the acceptance boundary narrow

An email fallback needs a separate test. RFC 7208 defines SPF authorization for the use of domains in SMTP MAIL FROM and HELO identities; it doesn't establish an SMS delivery record. Likewise, the OWASP Forgot Password Cheat Sheet addresses password-recovery controls. If a notice includes a recovery action, review that flow against the security guidance independently. Neither source supplies a delivery-status contract for an SMS service.

Keep an LLM out of the evidence decision. It may assist with drafting approved notice text, but this proposed acceptance policy uses explicit observations and deterministic rules. That keeps model latency and token expenditure away from status processing and makes the decision reproducible when the model or communications adapter changes.

## Measure the unresolved cases before copying the choice

Before rollout, run both adapters against the same synthetic cases and then a documented service evaluation. Record the fraction of notices still unresolved at the chosen deadline, time from an observation becoming available to durable ingestion where that time can be established, conflicting outcomes, and operator interventions. Count status requests and retained evidence bytes as resource budgets. No price comparison is needed to see whether a polling schedule creates unnecessary work.

Deploy the recorder before enabling automated decisions based on it. During evaluation, inspect unresolved records rather than converting them to delivered to clear a dashboard. Agree on who reviews them and what permits another send attempt. This is a small workflow, but leaving its ownership undefined defeats the point of collecting evidence. For example, extend the synthetic scenario with a second attempt after the first remains unknown: the account view should identify both attempts, and the reviewer should be able to recover the observations for each independently. Otherwise, a later delivered label could conceal which attempt it describes. This is an acceptance requirement to test, not an observed production incident.

The release criterion should be concrete: every injected gap, duplicate, restart, and conflict either reconstructs the expected observation history or produces an explicit review task. Choose the webhook or polling implementation that meets that criterion within the team's operating budget. Copy the test contract only after defining your own notice deadline, retention requirement, and meaning of delivery.

## References

- RFC 7208, Sender Policy Framework: https://datatracker.ietf.org/doc/html/rfc7208
- OWASP Forgot Password Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Forgot_Password_Cheat_Sheet.html
