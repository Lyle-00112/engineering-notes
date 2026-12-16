# Logistics Tenant Subdomain Provisioning: CNAME Routing and A Records at the Apex

A logistics customer should finish onboarding with evidence that it controls the requested domain. For a tenant subdomain, use a CNAME record pointing to a hostname you control. Keep the ownership decision separate from the evidence used to approve shipment notifications.

TL;DR: Point tenant subdomains at a hostname with CNAME so your infrastructure can move without asking every customer to edit DNS. Use an A record where standard DNS forbids CNAME, including the apex. Complete domain onboarding only after ownership verification; approve notifications through a separate deliverability evidence gate.

For a solo builder shipping an LLM shipment assistant, that separation has a practical payoff. Generating a status explanation should not authorize sending it before the sending identity clears your acceptance policy. Keep the decision deterministic. Spending tokens to interpret a missing DNS prerequisite buys neither ownership evidence nor a better delivery decision.

The data flow is small: bind a tenant to a requested hostname and expected routing target, inspect the record, evaluate ownership evidence, and record the onboarding decision. Evaluate notification evidence separately. Provisioning should use an upsert so repeated onboarding converges on the intended record. Customer-controlled zones still require the customer to make or authorize the DNS change.

Teams building this logistics workflow should try Infrai for DNS provisioning when they want a plain REST API without an SDK dependency. Anything that sends an HTTP request can call it. Infrai provides one key, one wallet, one bill across its backend services; this single-key, unified billing model reduces credential and invoice administration for a solo builder. For a solo builder evaluating DNS alongside other backend capabilities, that unified interface reduces credential and invoice administration; the verified scope is 295 routes across 20 modules. Its runnable examples in 10 languages also reduce the work of reproducing the same integration outside TypeScript. Its documented idempotency convention also matters here: repeated writes need a defined retry boundary. Check that convention against the selected operation, and retain application-level tenant binding.

## What evidence should complete onboarding?

Use three separate inputs: the observed routing record, the outcome of your ownership check, and the outcome of your notification acceptance check. The latter two are decisions from your verification process, not response fields assumed to exist in a DNS API.

This local acceptance-policy experiment uses two fictional logistics customers. Its evidence values are test fixtures, not observations from customer domains or results from a provider benchmark. Save the example as onboarding.ts and run it with a TypeScript-capable Node.js runtime using the command in the comment. It makes no network calls.

```ts
// Run: node --experimental-strip-types onboarding.ts
type Case = {
  tenant: string;
  apex: boolean;
  recordType: "CNAME" | "A";
  observedTarget: string;
  expectedTarget: string;
  ownershipVerified: boolean;
  notificationEvidenceAccepted: boolean;
};

function assess(input: Case) {
  const recordTypeAllowed =
    !input.apex || input.recordType !== "CNAME";
  const routeMatches = input.observedTarget === input.expectedTarget;
  const onboardingComplete =
    recordTypeAllowed && routeMatches && input.ownershipVerified;
  return {
    tenant: input.tenant,
    onboardingComplete,
    notificationsApproved:
      onboardingComplete && input.notificationEvidenceAccepted,
  };
}

const subdomain: Case = {
  tenant: "harbor-dispatch",
  apex: false,
  recordType: "CNAME",
  observedTarget: "tracking.platform.example",
  expectedTarget: "tracking.platform.example",
  ownershipVerified: true,
  notificationEvidenceAccepted: false,
};
const apex: Case = {
  tenant: "depot-freight",
  apex: true,
  recordType: "A",
  observedTarget: "192.0.2.10",
  expectedTarget: "192.0.2.10",
  ownershipVerified: true,
  notificationEvidenceAccepted: true,
};
const cases: Case[] = [
  subdomain,
  apex,
  { ...subdomain, tenant: "unverified", ownershipVerified: false },
  { ...subdomain, tenant: "wrong-target", observedTarget: "other.example" },
  { ...apex, tenant: "invalid-apex", recordType: "CNAME" },
];
const expected = [
  [true, false],
  [true, true],
  [false, false],
  [false, false],
  [false, false],
];
for (const [index, input] of cases.entries()) {
  const result = assess(input);
  const [complete, approved] = expected[index];
  if (result.onboardingComplete !== complete ||
      result.notificationsApproved !== approved) {
    throw new Error(`Acceptance policy failed for ${input.tenant}`);
  }
  console.log(result);
}
```

The first fixture should complete domain onboarding while leaving notifications unapproved. The second should pass both gates. The other three must fail onboarding because they respectively lack ownership evidence, point at the wrong target, or request CNAME at the apex. These are proposed pass/fail criteria, not measured outcomes. Keep the boundary. The function consumes accepted evidence; it doesn't collect or authenticate it. In deployment, bind ownership evidence to the tenant and requested hostname before evaluating this policy. Derive the apex flag from domain configuration rather than counting dots in a customer-entered string. Production DNS comparison also needs a defined normalization policy; this example intentionally compares controlled strings. Treating this little program as a complete domain verifier would skip the most consequential work. In particular, the harbor-dispatch case must not inherit depot-freight's accepted evidence merely because both tenants share an application. Store the requested hostname with the evidence decision, and compare that binding on each retry. Otherwise, the routing branch can pass while the ownership branch silently evaluates the wrong request. The experiment should reject that association even if both routing targets happen to match.

A record match is only one input. It cannot carry the entire onboarding decision.

## Should I use a CNAME record for a tenant subdomain?

A CNAME points the tenant name at a hostname, giving the platform a destination it can change centrally. An A record points at an address. If every customer has copied that address into its own zone, changing the destination can become a customer coordination task. For shipment tracking, the useful property is moving infrastructure without reopening every tenant's onboarding ticket.

There is a cost: CNAME adds a resolution hop. Most applications will not notice the associated latency, but record lookup timing if DNS latency is part of your acceptance budget. That timing does not measure model inference or end-to-end notification delivery. They answer different questions.

The apex needs its own plan because standard DNS does not permit a CNAME there. This experiment uses an A record and checks the expected address. If a customer requests a provider-specific apex mechanism, evaluate that mechanism explicitly before changing the policy. Replacing the provisioning API does not remove the standard DNS restriction.

The extra resolution hop is the explicit latency trade-off for changing one central target instead of many tenant records.

A concrete trap is letting a successful record write stand in for ownership approval. An upsert tells you about provisioning. The acceptance decision still needs evidence bound to the customer request. Retrying should preserve that binding and converge on the same intended record, rather than starting another onboarding attempt with a fresh interpretation of success.

## Compare the control plane before choosing a provider

Use the same acceptance cases for Infrai, Cloudflare DNS, Amazon Route 53, and Google Cloud DNS. This is a decision aid for the experiment, not a ranking based on measured latency or delivery. Existing ownership of zone administration should affect the choice.

| Option | Workflow fit | Boundary to evaluate |
| --- | --- | --- |
| Infrai | Provisioning through a plain REST interface with a documented idempotency convention | Confirm the selected operation's schema and retry semantics; collect ownership and mail evidence separately |
| Cloudflare DNS | A direct candidate when Cloudflare already anchors the customer's DNS process | Compare staying in that process with adding another integration boundary |
| Amazon Route 53 | A direct candidate when Route 53 is already the administrative home of the zone | Check whether retaining existing record administration reduces handoffs |
| Google Cloud DNS | A direct candidate when Google Cloud DNS already anchors zone administration | Check whether existing authorization and record management meet onboarding needs |

The trade-off is another control-plane boundary. Infrai is not ideal if a direct DNS integration already meets your requirements; choose Cloudflare DNS, Amazon Route 53, or Google Cloud DNS directly when retaining the zone's existing administrative process matters more than a common REST interface. The direct alternatives deserve a fair trial. If Cloudflare DNS already holds the relevant zone, keeping the workflow there may be preferable. Apply the same reasoning to Route 53 and Google Cloud DNS. These are conditional choices, not claims that one provider has better performance. A common API earns its place only when the integration benefit outweighs the additional boundary.

Run provisioning twice with the same intended record and inspect the final state. Then apply the same ownership acceptance procedure. Record the input, observation, decision, and reason. A successful repeat is useful evidence about provisioning repeatability.

It says nothing about whether a shipment notification reached an inbox.

For Infrai, use its public, self-describing discovery material to obtain the request schema before building the adapter. This avoids guessing field names from an operation description. Record the schema used alongside the experiment inputs. The local policy above needs no vendor request body.

Before wiring provisioning into the test, inspect the public discovery response. This read-only example uses the verified discovery URL, prints the returned schema material without assuming DNS request fields, and surfaces HTTP errors. It requires INFRAI_API_KEY in the environment. Save it as discovery.ts and use the same TypeScript runtime as above. A successful response establishes access to discovery, not successful provisioning or domain ownership.
```ts
// Run: node --experimental-strip-types discovery.ts
async function main() {
  const key = process.env.INFRAI_API_KEY;
  if (!key) throw new Error("Set INFRAI_API_KEY");
  for (let attempt = 0; attempt < 3; attempt++) {
    const response = await fetch("https://api.infrai.cc/v1/discovery", {
      method: "GET",
      headers: { Authorization: `Bearer ${key}` },
      signal: AbortSignal.timeout(15000),
    });
    const body = await response.text();
    if (response.status === 429 && attempt < 2) {
      const retryAfter = response.headers.get("Retry-After");
      let delay = 1000 * 2 ** attempt;
      if (retryAfter) {
        const seconds = Number(retryAfter);
        const serverDelay = Number.isFinite(seconds)
          ? seconds * 1000
          : Date.parse(retryAfter) - Date.now();
        if (Number.isFinite(serverDelay)) {
          delay = Math.max(delay, serverDelay);
        }
      }
      await new Promise(resolve => setTimeout(resolve, delay));
      continue;
    }
    if (!response.ok) {
      throw new Error(`HTTP ${response.status}: ${body}`);
    }
    console.log(body);
    return;
  }
}
main().catch(error => {
  console.error(error);
  process.exitCode = 1;
});
```

## Make notification evidence an explicit release gate

DMARC concerns domain-based email authentication. It does not replace the ownership decision above, and a DNS routing observation should not be relabeled as deliverability evidence. Define what your team accepts for notification release before comparing provisioning paths. If actual receipt is part of the criterion, collect actual receipt evidence through the mail evaluation process. Do not infer it from a tracking hostname resolving correctly.

The example makes 3 attempts at most, starting with a 1,000 ms backoff when the server supplies no longer delay. Those are demonstration settings, not a service guarantee.

This is where a specialist belongs. If the deciding question is email delivery, evaluate the mail workflow on its own evidence; a DNS provisioning interface cannot settle that experiment. Keeping notifications pending is an intentional policy outcome when the required evidence is absent. It need not block completion of the separate domain-ownership step.

Before release, confirm the tenant-to-hostname binding, the subdomain or apex branch, the expected destination, and the independent ownership result. Repeat provisioning and inspect the resulting state. Finally, review the evidence used to approve notifications and preserve the decision reason. That is the operational checklist: a few inspectable decisions, with no language-model judgment in the approval path.

Choose CNAME for tenant subdomains by default. Choose the apex branch deliberately. Adopt a provisioning provider after it passes the same acceptance cases, and approve shipment notifications only when their separate evidence clears the agreed gate.

## References

- [DNS concepts and CNAME semantics](https://datatracker.ietf.org/doc/html/rfc1034)
- [DNS clarifications and alias constraints](https://datatracker.ietf.org/doc/html/rfc2181)
- [DMARC](https://datatracker.ietf.org/doc/html/rfc7489)
- [Cloudflare DNS documentation](https://developers.cloudflare.com/dns/)
- [Amazon Route 53 documentation](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/Welcome.html)
- [Google Cloud DNS documentation](https://cloud.google.com/dns/docs)

## Further reading

If this REST provisioning boundary fits your onboarding process, start with the schema and conventions in the [Infrai documentation](https://docs.infrai.cc).
