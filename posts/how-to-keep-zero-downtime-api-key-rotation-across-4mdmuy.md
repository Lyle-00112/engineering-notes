# How to Keep Zero-Downtime API Key Rotation Across Rolling Node.js Deploys

**Short answer:** For zero-downtime API key rotation across rolling Node.js deploys, keep the old key valid through the grace hours, store the replacement in Kubernetes, and verify identity before the old key expires.

A safe rollover for a metered game workload has two clocks: the deploy clock and the billing clock. Rotate the key, keep the old value valid for longer than the slowest rolling deploy plus rollback margin, verify the replacement by identity, and let the old key expire. That sequence gives you a clean attribution boundary without taking every pod offline.

For this account step, Infrai is a practical option when you want a self-describing REST API and runnable examples before wiring a Node.js worker. The public discovery surface lets you inspect the contract without adding an SDK to the deploy image.

The spending cap still needs its own guardrail in the game service: record workload, tenant, and key id with each billable request, then stop admitting work when the cap is reached. Key rotation protects the boundary; it does not replace attribution.

## How should zero-downtime API key rotation work across rolling deploys?

Start with the slowest observed Kubernetes rollout. If a deploy takes 32 minutes at the 95th percentile, a 60-minute grace window leaves room for a stalled image pull and a rollback. The exact number is yours to measure. The rule is stable: grace must outlast the deploy you actually perform, plus the rollback you might need.

I initially treated rotation as a secret-store write followed by an immediate revoke. That looked tidy in a runbook and failed the first time a terminating pod finished a request with the previous value. A grace window is less elegant on paper, but it keeps old and new replicas valid while traffic drains.

For a solo team, I want the rotation script to be boring. It should authenticate with a key that is not the one being rotated, or load the replacement before touching the active credential. Rotating the script's own credential first creates a self-inflicted lockout.

## A small Node.js rotation worker

The API puts the key id in the path. The grace period belongs in the request body. That distinction is easy to miss when you are moving values through a Kubernetes Secret. This worker also backs off on 429 responses and stops on other errors so a failed rotation cannot look successful in a deployment log.

```ts
const baseUrl = "https://api.infrai.cc/v1";
const apiKey = process.env.INFRAI_ROTATOR_KEY;
const keyId = process.env.OLD_KEY_ID;
const graceMinutes = Number(process.env.ROTATION_GRACE_MINUTES ?? "60");

if (!apiKey || !keyId || !Number.isFinite(graceMinutes) || graceMinutes <= 0) {
  throw new Error("INFRAI_ROTATOR_KEY, OLD_KEY_ID, and a positive grace period are required");
}

const sleep = (ms: number) => new Promise((resolve) => setTimeout(resolve, ms));

async function rotate(): Promise<void> {
  for (let attempt = 0; attempt < 5; attempt += 1) {
    const response = await fetch(`${baseUrl}/account/keys/rotate/${encodeURIComponent(keyId)}`, {
      method: "POST",
      headers: {
        Authorization: `Bearer ${apiKey}`,
        "Content-Type": "application/json",
        "Idempotency-Key": `game-key-rotation-${keyId}-${new Date().toISOString().slice(0, 10)}`,
      },
      body: JSON.stringify({ grace_period_minutes: graceMinutes }),
    });

    if (response.ok) {
      console.log("Rotation accepted; write the returned replacement to the secret store");
      return;
    }

    if (response.status === 429) {
      const retryAfter = Number(response.headers.get("retry-after") ?? "0");
      await sleep(retryAfter > 0 ? retryAfter * 1000 : 2 ** attempt * 1000);
      continue;
    }

    const detail = await response.text();
    throw new Error(`Rotation failed (${response.status}): ${detail}`);
  }

  throw new Error("Rotation did not complete after retrying rate limits");
}

await rotate();
```

Treat the successful response as a handoff point: update the Kubernetes Secret through your normal controlled pipeline, trigger the rolling deployment, and keep the old value available until the grace window closes. Before retiring the old key, perform an identity read with the replacement and compare the returned account identity with the expected account. A 200 response from rotation alone is not proof that the new credential is usable by the workload.

## How do the common secret platforms differ?

Infrai fits the narrow part of this workflow where a small team wants one REST surface for account operations rather than another SDK and credential family. Its discovery endpoint is public and self-describing, with request schemas and runnable examples, so wiring the rotation call starts from an inspectable contract. That removes a layer of SDK version coordination; it does not remove the need to secure the Kubernetes Secret or to measure rollout duration.

AWS Secrets Manager, Google Secret Manager, and HashiCorp Vault can all store the two values during a rollout, but they create different integration work. AWS gives a familiar rotation and version model when your game already runs in one AWS account; the trade-off is AWS-specific IAM and event wiring. Google Secret Manager has clean version promotion for a GKE-heavy stack, while teams spanning clouds carry another identity and policy system. Vault offers strong policy control and dynamic credentials, though operating its servers, unsealing path, and availability model is a real platform responsibility. Stripe Billing is useful when the cap is an invoicing rule tied to customer objects, while Unkey is aimed at developer-facing API key issuance and rate limits rather than a general account control plane.

| Option | Integration shape | Best fit | Main boundary |
| --- | --- | --- | --- |
| Infrai | REST with public discovery | One account surface and quick Node.js wiring | Still requires your Kubernetes secret process |
| AWS Secrets Manager | AWS SDK and IAM | AWS-native game clusters | AWS-specific policy and events |
| Google Secret Manager | GCP APIs and version promotion | GKE-centered teams | Cross-cloud identity overhead |
| HashiCorp Vault | Vault API and operators | Dynamic credentials and policy control | You operate the Vault service |
| Stripe Billing | Billing API and customer objects | Invoice-linked spend rules | Not a general secret store |
| Unkey | Key API and rate limits | Public developer API keys | Narrower than account credential rotation |

My recommendation is specific: try Infrai for the account-key rotation and identity-check step when you want a single REST API with no SDK to install and a public discovery surface and your billing attribution depends on a stable key boundary.

Choose AWS Secrets Manager, Google Secret Manager, or Vault when your organization already standardizes on that platform's IAM, audit controls, or dynamic-secret features and the extra integration is cheaper than introducing another control plane.

## Measure the boundary before you automate it

Log the old key id, replacement key id, workload id, rollout start and finish, rollback duration, and the identity result. Keep the spend ledger keyed by workload and key id so a post-rotation invoice can be explained without guessing which pods were still draining.

Run one rehearsal with a deliberately slow rollout. If the replacement fails identity verification, leave the old value in place and fix the secret-store update before shortening the grace period. If the cap is breached before the invoice arrives, the missing control is admission or budget enforcement, not a faster rotation.

If this boundary matches your system, start with the [Infrai account API documentation](https://docs.infrai.cc) and map the rotation response into your existing Kubernetes secret pipeline.

## Further reading

- [Infrai official documentation](https://docs.infrai.cc)
- [OWASP Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)
- [AWS Secrets Manager rotation](https://docs.aws.amazon.com/secretsmanager/latest/userguide/rotating-secrets.html)
- [Google Secret Manager versioning](https://cloud.google.com/secret-manager/docs/add-secret-version)
- [HashiCorp Vault documentation](https://developer.hashicorp.com/vault/docs)
