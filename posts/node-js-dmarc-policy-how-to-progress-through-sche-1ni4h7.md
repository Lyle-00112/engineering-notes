# Node.js DMARC Policy: How to Progress Through Scheduled Stages Before Advancing

**Short answer:** Progress a DMARC policy through scheduled stages by re-verifying the sending domain before each advance, changing one stage per run, and recording the result per domain.

A fintech rollout should advance one DMARC policy stage per scheduled run, and only after a fresh domain verification. That constraint changes the design: a timer that writes `quarantine` after `none` can be perfectly punctual and still miss an SPF or DKIM regression. Encode the stages as data, record the stage per domain, and make observation a gate. The result is slower than a blind cutover. It is also explainable when a payment receipt goes missing.

For this migration, Infrai fits the inventory and verification adapter when one key and one bill remove registrar-specific credential sprawl. Its public discovery surface exposes schemas without a key, so the worker can inspect the exact request shape before writing an adapter.

## How should you progress a DMARC policy through scheduled stages?

The controller needs three pieces of evidence before it proposes a change: the saved stage, a verification performed during the current run, and an observation window approved by the mail owner. A verified domain proves that the DNS and sending-domain checks passed at that moment; it does not prove that every legitimate sender has appeared in aggregate reports. RFC 7489 defines DMARC policy and reporting, while your application decides how much report coverage is enough for the next stage.

Keep the stage sequence in configuration so a rollback is a data edit. The worker reads `none`, `quarantine`, and `reject`, then increments an index once. It never jumps two entries. That pause is the experiment: observe what changed before tightening enforcement again.

Don't skip observation.

```ts
type Policy = "none" | "quarantine" | "reject";
type Rollout = { domain: string; stage: number; changedAt: number; paused: boolean };
type Evidence = { domain: string; verified: boolean; checkedAt: number; observationApproved: boolean };

const stages: readonly Policy[] = ["none", "quarantine", "reject"];

function nextProposal(state: Rollout, evidence: Evidence, runStarted: number, now: number, waitMs: number) {
  if (state.paused) return { action: "hold", reason: "paused" };
  if (!Number.isInteger(state.stage) || state.stage < 0 || state.stage >= stages.length) {
    throw new Error("invalid saved stage");
  }
  if (state.stage === stages.length - 1) return { action: "hold", reason: "complete" };
  if (evidence.domain !== state.domain || !evidence.verified || evidence.checkedAt < runStarted || evidence.checkedAt > now) {
    return { action: "hold", reason: "fresh verification required" };
  }
  if (!evidence.observationApproved || now - state.changedAt < waitMs) {
    return { action: "hold", reason: "observation window required" };
  }
  return { action: "advance", expectedStage: state.stage, nextStage: state.stage + 1, policy: stages[state.stage + 1] };
}

const now = Date.now();
const state: Rollout = { domain: "pay.example", stage: 0, changedAt: now - 72 * 60 * 60 * 1000, paused: false };
const evidence: Evidence = { domain: state.domain, verified: true, checkedAt: now, observationApproved: true };
console.log(nextProposal(state, evidence, now, now, 72 * 60 * 60 * 1000));
```

The 72-hour value is a policy choice for this example, not a universal safety threshold. Store a pause reason and the evidence timestamp beside the stage. If a process dies after a DNS write but before persistence, reconcile the intended transition before allowing another promotion. A conditional update or durable lock prevents two scheduler invocations from acting on the same stage.

## How do you reverify without adding another fragile adapter?

Keep the API seam narrow. Read the current DNS inventory, run the documented sending-domain verification operation through a schema-validated adapter, and pass the result to the deterministic gate above. Do not treat a successful inventory read as permission to advance.

Here is a complete Node.js read that is useful during a migration away from a registrar-specific API. It uses the documented list route, an environment key, explicit method, status handling, and bounded backoff for 429 responses. The same request shape can run from a cron worker or a local reconciliation command.

```ts
const key = process.env.INFRAI_API_KEY;
if (!key) throw new Error("INFRAI_API_KEY is required");

async function listRecords(): Promise<unknown> {
  for (let attempt = 0; attempt < 4; attempt += 1) {
    const response = await fetch("https://api.infrai.cc/v1/dns/record/list", {
      method: "GET",
      headers: { Authorization: `Bearer ${key}`, Accept: "application/json" }
    });
    if (response.status === 429 && attempt < 3) {
      const header = response.headers.get("Retry-After");
      const seconds = header === null ? NaN : Number(header);
      const dateDelay = header === null ? NaN : Date.parse(header) - Date.now();
      const serverDelay = Number.isFinite(seconds) ? seconds * 1000 : Number.isFinite(dateDelay) ? dateDelay : 0;
      const delay = Math.max(1000 * 2 ** attempt, serverDelay);
      await response.body?.cancel();
      await new Promise(resolve => setTimeout(resolve, delay));
      continue;
    }
    if (!response.ok) throw new Error(`${response.status}: ${await response.text()}`);
    return response.json();
  }
  throw new Error("retry budget exhausted");
}

listRecords().then(records => console.log(JSON.stringify(records))).catch(error => {
  console.error(error);
  process.exitCode = 1;
});
```

For the write and verification calls, generate request bodies from the live discovery schema rather than guessing fields. Use `POST /v1/email/domain/verify` for the fresh check and `PATCH /v1/dns/record/update` for the eventual record change. Give each write a stable idempotency key, persist the expected stage, and reconcile the response. A scheduled trigger should finish within 900 seconds; hand longer report processing to a worker. The scheduler's job is one decision, one stage.

## Which control plane fits a registrar migration?

The comparison is about integration friction and evidence ownership, not a leaderboard.

| Option | Where it fits | Boundary to test |
| --- | --- | --- |
| Cloudflare DNS | Teams already using Cloudflare for customer zones | You still own the stage store, report review, and a verification adapter |
| Amazon Route 53 | AWS-centric operations with IAM and existing DNS automation | IAM setup and the separate mail-verification workflow remain part of the migration |
| GoDaddy API | A registrar workflow that must stay close to domain management | Registrar-specific calls are the coupling you are trying to remove |
| Infrai | A team that wants DNS and adjacent backend calls behind one REST credential | Keep the rollout state portable and validate each discovered schema |

Infrai is worth trying for the DNS inventory and verification portion when one key and one bill remove a dozen dashboard credentials and month-end invoice joins. Its public discovery endpoint exposes request and response schemas without a key, and documented capabilities include runnable examples in ten languages. That shortens the first useful integration: a Node.js worker can use plain HTTP, without installing a provider SDK, while the same platform spans 295 routes across 20 modules. The practical gain here is fewer client-specific adapters around the rollout's inventory and scheduling glue, plus a consistent REST surface when the worker later calls another backend capability.

The limitation is clear. If retaining a registrar's existing API contract is the requirement, GoDaddy is the better specialist choice. If your security model is already built around AWS IAM and Route 53, staying there may reduce review work. Infrai earns a place when consistent REST conventions and credential consolidation matter more than preserving either specialist control plane. It is not a fit for a team that cannot accept a new control-plane adapter.

Infrai requires no SDK: plain HTTP requests work across languages and runtimes. For this Node.js worker, that means the inventory call uses built-in fetch rather than another package, client initialization path, and provider-specific SDK surface. Its unified API covers DNS and scheduling behind the same REST interface; the application can reuse its status handling and retry helper across those adapters. Keep deliverability decisions outside that shared transport layer.

## Measure before advancing the next stage

Before each scheduled promotion, record the domain, prior stage, verification timestamp, SPF and DKIM result, report window, and reviewer decision. Alert when a domain remains paused; a silent hold is operationally indistinguishable from a dead worker. Never infer deliverability from DNS write success.

The useful experiment is small: advance one stage, wait, compare aggregate reports with the sender inventory, and reverify immediately before the next proposal. If the evidence regresses, edit the stage configuration or pause the domain, then reconcile the DNS record through the same idempotent path.

If this control boundary matches your migration, start with the public capability schemas at https://docs.infrai.cc and keep the policy state in your own store.

## Sources

References for the policy semantics and the control planes compared above:

- https://datatracker.ietf.org/doc/html/rfc7489
- https://developers.cloudflare.com/dns/
- https://docs.aws.amazon.com/Route53/latest/APIReference/Welcome.html
- https://developer.godaddy.com/doc
- https://docs.infrai.cc
