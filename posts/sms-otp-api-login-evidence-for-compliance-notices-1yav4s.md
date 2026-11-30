# SMS OTP API Login Evidence for Compliance Notices (Verify Code Before Recording Delivery)

Short answer: Choose an SMS OTP API for SaaS login by testing verification, retry controls, and rate limiting separately from the delivery record for a customer support compliance notice. A successful login code establishes an authentication event; it does not establish that the customer received the notice. For US and EU deployment, require evidence for each claim your application will make.

The proposed experiment has one acceptance constraint: a reviewer must be able to distinguish a verified login from a notice delivery event without reading message bodies or raw codes. This is a design note, not a report of measured results. The simple approach puts a single `delivered` flag on the support case after code verification. That fails the constraint by construction: the flag describes the wrong event. The proposed approach keeps authentication and notice evidence separate, linked through an opaque case reference.

Keep the distinction.

## What should an SMS OTP API verify before recording SaaS login evidence?

The NIST authenticator guidance treats out-of-band verification as an authentication mechanism. It requires short-lived authentication secrets, acceptance only once during their validity period, and rate limiting when the secret has less than 64 bits of entropy. It also treats use of the public switched telephone network as restricted and calls for consideration of indicators such as SIM changes and number porting. Those boundaries matter more than a short SDK example: an accepted SMS code must not quietly become the application's evidence that a compliance document was delivered or read.

A support workflow can require the customer to authenticate before opening a notice. That gives the application several distinct observations: the challenge was issued, verification succeeded, the notice was dispatched, and perhaps a transport later supplied a receipt. Each observation supports a narrower statement than “the customer received and understood this notice.” The evidence available here does not establish the legal meaning of delivery in either the US or EU. Have the responsible compliance owner define that meaning before choosing the events to retain.

This also changes the selection question. The best SMS OTP API for this workflow is the one whose documented behavior can satisfy the authentication contract and expose enough evidence to test it. No product ranking follows from the two standards cited here.

Don't promote the evidence beyond its scope.

## Define the experiment around competing claims

Use a synthetic support case, `case-demo-143`, with a notice revision, `notice-r3`. These are example identifiers, not customer data or a measured incident. Exercise two designs against the same case. In the simple design, a successful OTP check marks the notice delivered. In the proposed design, that check records authentication success and leaves notice delivery unresolved until a distinct notice event supplies relevant evidence.

The decisive test is small: authenticate successfully, then prevent notice dispatch in the test harness. The simple design still claims delivery. The proposed design must retain authentication success while recording no delivery evidence. A second test submits a transport receipt without a successful login; it must not create an authenticated session. These are expected test outcomes, not benchmark results.

For SaaS login, test expired codes, replay after success, concurrent verification attempts, resend requests, and an ambiguous send timeout. NIST supplies the authentication constraints; the harness supplies the application-specific checks. Replaying the same accepted code must fail even when requests arrive at different workers. A resend must not accidentally erase the failed-attempt budget. Decide explicitly whether resending preserves a challenge or replaces it, because that decision determines which codes remain eligible for verification.

The trade-off is additional state and operational work. A solo builder has to implement retention, concurrency handling, and reconciliation instead of treating a single boolean as the audit model. The payoff is a record that can answer the actual support question. Keeping raw codes or complete prompt traces would add sensitive data without resolving that question. A limitation of this approach is that separate event records cannot establish a legally sufficient delivery claim by themselves; the applicable requirement still needs an explicit mapping to authenticated evidence.

An audit trail isn't a legal verdict.

## A focused event boundary in TypeScript

For a Node.js integration, keep the adapter narrow and make the application record distinguish the event types. This example validates the association of an event with a case and notice revision. It does not implement an OTP verifier, verify transport signatures, or make a legal delivery determination. Its input must come from an authenticated, validated event processor.

```ts
type NoticeContext = {
  caseId: string;
  noticeRevision: string;
};

type Evidence = NoticeContext & (
  | { kind: "login_verified"; challengeRef: string }
  | { kind: "notice_dispatched"; messageRef: string }
  | {
      kind: "notice_transport_receipt";
      messageRef: string;
      receiptRef: string;
    }
);

function summarize(context: NoticeContext, events: readonly Evidence[]) {
  const relevant = events.filter(
    (event) =>
      event.caseId === context.caseId &&
      event.noticeRevision === context.noticeRevision,
  );
  const dispatched = new Set(
    relevant.flatMap((event) =>
      event.kind === "notice_dispatched" ? [event.messageRef] : [],
    ),
  );

  return {
    authenticationObserved: relevant.some(
      (event) => event.kind === "login_verified",
    ),
    noticeDispatchObserved: dispatched.size > 0,
    linkedReceiptRefs: relevant.flatMap((event) =>
      event.kind === "notice_transport_receipt" &&
      dispatched.has(event.messageRef)
        ? [event.receiptRef]
        : [],
    ),
  };
}

const example = summarize(
  { caseId: "case-demo-143", noticeRevision: "notice-r3" },
  [{
    caseId: "case-demo-143",
    noticeRevision: "notice-r3",
    kind: "login_verified",
    challengeRef: "challenge-demo-a",
  }],
);
// example records authentication without notice dispatch or receipts.
```

The absence of a `delivered` field is deliberate. A transport receipt needs an interpreted status, an authenticated source, and a policy for what that status means before it supports a delivery claim. The example records the existence of linked evidence only. It also leaves session binding to the authentication layer: a matching case identifier alone must never authorize access to a notice.

| Observation | Claim it supports | Claim still unresolved |
| --- | --- | --- |
| Accepted OTP | Authentication succeeded under the verification policy | Notice was dispatched |
| Recorded dispatch | Application recorded a notice send event | Transport confirmed delivery |
| Linked receipt | A receipt exists for the recorded message | Recipient read the notice |

An audit record needs more than this in-memory projection. Persist validated events with stable identifiers, occurrence and ingestion times, and source references under a defined retention policy. Handle duplicates before generating counts, retain the relationship to the notice revision, and restrict access to the stored evidence. These are proposed implementation requirements. They are not properties established by the code above.

## Retry budgets belong beside the verification contract

For the integration trial, ask what happens after the network times out during a send. The application may lack evidence of whether the remote operation completed. Retrying blindly can produce another SMS and another charge, while declaring the first attempt failed can make the record misleading. Define an idempotency or reconciliation contract and test it before enabling automatic retries. If the integration cannot resolve an ambiguous outcome, preserve that uncertainty in the attempt record.

Separate three controls: code-verification attempts, resend frequency, and aggregate send volume. The first protects the authentication secret; the others bound nuisance traffic and messaging spend. Apply the policy across application instances and use account or challenge context rather than relying exclusively on an IP address. Shared networks and automated attackers make an IP-only budget an awkward proxy for the user. These are design choices to evaluate, not capabilities implied by an API's name.

A six-digit code is an illustrative choice, not a recommendation for every assurance requirement. It has 1,000,000 possible decimal values, which is below NIST's 64-bit threshold for mandatory rate limiting. Length alone does not solve replay or expiry. In the test harness, inspect the shared state after concurrent requests and confirm that exactly one acceptance can consume a valid challenge.

Test the race.

For an LLM-enabled support application, keep code verification and notice status transitions in deterministic application code. A model can draft an explanation from approved evidence, but its generated sentence should not create a receipt or reset a retry budget. This boundary also avoids spending tokens to classify an event whose type the application already knows.

## Measure the evidence before copying the choice

Before deployment, run the same synthetic cases through the US and EU routes you intend to use. Record send acceptance latency, time to successful verification, resend count, ambiguous outcomes, and the fraction of notice events that reconcile to a dispatch record. Keep route observations separate; this note contains no regional delivery measurements and makes no claim that either region behaves uniformly. Set acceptance thresholds from the support workflow's requirements before examining results.

Include a deployment check for event-schema compatibility and a rollback exercise that preserves existing challenges and evidence. Alert on broken case associations and unresolved receipt records. For cost, measure sends per completed authentication and storage per retained notice record; a unit price cannot tell you how many retries the workflow will generate.

Count attempts, too.

Email fallback needs its own interpretation. DMARC specifies domain alignment and policy handling for email authentication. It does not turn an authenticated email into evidence that a human read a compliance notice. Treat email authentication, SMS authentication, dispatch, and receipt evidence as separate claims even if the support interface displays them together.

Ship the smallest workflow that can keep those claims honest. Expand it when the measurements or the compliance requirement justify the additional state.

## References

The authenticator guidance supports the claims about restricted telephone-network authentication, secret lifetime, single use, and verification rate limiting. The email standard supports the distinction between domain authentication and human receipt. Neither source establishes a legal delivery rule for this support workflow.

## Further reading

- NIST SP 800-63B, Digital Identity Guidelines, especially out-of-band authenticators and rate limiting: https://pages.nist.gov/800-63-3/sp800-63b.html
- RFC 7489, Domain-based Message Authentication, Reporting, and Conformance: https://datatracker.ietf.org/doc/html/rfc7489
