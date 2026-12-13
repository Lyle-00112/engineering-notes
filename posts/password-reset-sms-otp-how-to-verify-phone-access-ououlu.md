# Password Reset SMS OTP: How to Verify Phone Access With Expiring Code

A password-reset message can arrive after its code has expired. For an e-commerce account, delivery evidence and authorization evidence therefore need separate records. TL;DR: use an SMS OTP service to dispatch the challenge, enforce expiration and single use in the recovery flow, and retain a secret-free decision record. A successful send must never authorize a password change.

This experiment note proposes a Node.js verification harness, not a delivery benchmark. Its evaluation constraint is narrow: can the application explain why it accepted or rejected a reset attempt without retaining the OTP? The simple approach—record a successful send and accept a matching code—misses expiration, replay, and which recovery action the challenge authorized. The chosen design binds the challenge to an account and purpose, checks its deadline, and consumes it before reporting acceptance.

Keep it small.

An LLM has no useful role in deciding whether six digits authorize an account reset. Deterministic checks avoid token spending and an extra latency dependency in this path.

## How should Node.js code verify a phone number with SMS OTP?

A phone challenge demonstrates access to that phone at the time of verification. It doesn't establish legal identity, permanent ownership of a number, or a merchant's compliance. The recovery policy must connect the existing account to its established destination and specify what a successful challenge permits. Accepting an arbitrary replacement phone number during recovery defeats that binding.

Use three distinct records: the pending challenge, the delivery reference, and the verification decision. The challenge contains the deadline and a protected verifier. The delivery reference lets operations investigate a message without putting its secret in an audit log. The decision records the account reference, recovery purpose, timestamp, result, and policy version. Select retention with the people responsible for the merchant's obligations; a code sample cannot supply that policy. Keep access to these records restricted, because even secret-free recovery metadata can reveal account activity.

The example chooses a 300-second lifetime and five guesses. Those are application settings, not provider defaults or a compliance standard. Short expiry limits the useful window for a stolen code but leaves less room for delayed delivery. Measure both outcomes.

## Build and exercise the verification decision

Step 1: isolate verification from delivery. Save the following as `recovery.ts` and run it with a TypeScript runner such as `npx tsx recovery.ts`. It uses Node.js built-ins and exercises the local decision path. It doesn't send an SMS or expose an HTTP server. That boundary keeps the experiment executable without guessing a provider's request fields.

Step 2: issue a challenge for an established account. Give the code only to the trusted delivery adapter; never write it to ordinary logs. Step 3: submit input to the verifier, then assert the replay and expiration outcomes. The program includes all three steps so the assumptions are inspectable together.

```ts
import { createHmac, randomBytes, randomInt, timingSafeEqual } from 'node:crypto';
import assert from 'node:assert/strict';

const policy = { version: 'reset-v1', ttlMs: 300_000, maxAttempts: 5 };
const secret = randomBytes(32);
type Challenge = {
  account: string;
  digest: Buffer;
  expiresAt: number;
  attempts: number;
};
const pending = new Map<string, Challenge>();
const evidence: Array<{
  challengeId: string; account: string; purpose: 'password-reset';
  at: number; policyVersion: string; result: 'accepted' | 'rejected';
}> = [];

function digest(id: string, code: string): Buffer {
  return createHmac('sha256', secret).update(`${id}:${code}`).digest();
}

function issue(account: string, now: number) {
  const id = randomBytes(16).toString('hex');
  const code = randomInt(0, 1_000_000).toString().padStart(6, '0');
  pending.set(id, {
    account, digest: digest(id, code),
    expiresAt: now + policy.ttlMs, attempts: 0,
  });
  return { id, code };
}

function verify(id: string, account: string, code: string, now: number) {
  const item = pending.get(id);
  let result: 'accepted' | 'rejected' = 'rejected';
  if (item && item.account === account) {
    item.attempts += 1;
    const active = now < item.expiresAt && item.attempts <= policy.maxAttempts;
    const matches = /^\d{6}$/.test(code) &&
      timingSafeEqual(item.digest, digest(id, code));
    if (active && matches) result = 'accepted';
    if (result === 'accepted' || !active || item.attempts >= policy.maxAttempts) {
      pending.delete(id);
    }
  }
  evidence.push({
    challengeId: id, account, purpose: 'password-reset', at: now,
    policyVersion: policy.version, result,
  });
  return result;
}

const start = Date.now();
const first = issue('shop-account-42', start);
assert.equal(verify(first.id, 'shop-account-42', first.code, start + 1), 'accepted');
assert.equal(verify(first.id, 'shop-account-42', first.code, start + 2), 'rejected');
const expired = issue('shop-account-42', start);
assert.equal(verify(expired.id, 'shop-account-42', expired.code, start + 300_000), 'rejected');
const limited = issue('shop-account-42', start);
for (let attempt = 0; attempt < 5; attempt += 1) {
  assert.equal(verify(limited.id, 'shop-account-42', 'invalid', start + 1), 'rejected');
}
assert.equal(verify(limited.id, 'shop-account-42', limited.code, start + 2), 'rejected');
console.log(JSON.stringify(evidence, null, 2));
```

At exactly 300 seconds, the code is rejected. After one success, the same input is rejected. After five bad submissions, the right code is also rejected. These assertions are acceptance criteria, not measured production results.

There's a deployment limit: the map, key, and evidence array live in one process. A deployed service needs persistent verifier storage and atomic acceptance plus consumption; otherwise two workers can accept the same challenge. Bind the resulting reset authorization to the intended account and action, and consume that authorization atomically too. A generic success boolean passed around the storefront is an easy place to lose the binding. Use a durable, protected HMAC key rather than regenerating the example's key on each process start.

Don't expose these functions directly as public handlers. Add recovery-session binding, input limits, account-enumeration protection, and rate limits across the account, destination, and request source. A guess counter alone doesn't constrain someone who keeps requesting fresh challenges.

## Choose delivery by the evidence boundary

Infrai offers one key, one bill, and a single REST API across 295 routes and 20 modules. That breadth lets a builder add communications alongside other backend capabilities without collecting another credential and invoice for every service. Its public discovery supplies request and response schemas plus runnable examples, which helps review the delivery adapter before wiring it into recovery. Use the SMS OTP capability for dispatch and its resend capability for another delivery attempt; inspect the schemas to establish code custody rather than guessing request or response fields.

For the dispatch experiment, save this separate program as `dispatch.ts`. Set `INFRAI_ORIGIN` to the documented API origin, supply `INFRAI_API_KEY`, and set `OTP_REQUEST_FILE` to a JSON request validated against the current discovery schema. Set `OTP_OPERATION_ID` to a durable identifier for this dispatch; reuse it when retrying the same operation. The payload is intentionally supplied as a file because code custody must be established from the actual schema before integrating the local verifier above. Never assume that a managed service accepts the application's generated code.

```ts
import { readFile } from 'node:fs/promises';

function required(name: string): string {
  const value = process.env[name];
  if (!value) throw new Error(`Missing ${name}`);
  return value;
}

const origin = new URL(required('INFRAI_ORIGIN'));
if (origin.protocol !== 'https:') throw new Error('HTTPS is required');
const body = JSON.stringify(JSON.parse(
  await readFile(required('OTP_REQUEST_FILE'), 'utf8'),
));
const operationId = required('OTP_OPERATION_ID');
for (let attempt = 0; attempt < 4; attempt += 1) {
  const response = await fetch(new URL('/v1/sms/otp', origin), {
    method: 'POST',
    headers: {
      Authorization: `Bearer ${required('INFRAI_API_KEY')}`,
      'Content-Type': 'application/json',
      'Idempotency-Key': operationId,
    },
    body,
  });
  if (response.status === 429 && attempt < 3) {
    const retryAfter = response.headers.get('Retry-After');
    const seconds = retryAfter === null ? NaN : Number(retryAfter);
    const requested = Number.isFinite(seconds)
      ? Math.max(0, seconds * 1000)
      : Math.max(0, Date.parse(retryAfter ?? '') - Date.now());
    const delay = Math.max(500 * 2 ** attempt, requested || 0);
    await response.body?.cancel();
    await new Promise(resolve => setTimeout(resolve, delay));
    continue;
  }
  const result = await response.text();
  if (!response.ok) throw new Error(`Dispatch ${response.status}: ${result}`);
  console.log('Dispatch accepted; inspect and store the schema-defined reference securely.');
  break;
}
```

Run this with the same TypeScript runner after configuring those inputs. Keep response bodies out of routine logs until their secret fields have been reviewed. Dispatch acceptance is still only dispatch acceptance.

Compare who owns verification and what evidence can be exported. Twilio Verify, Vonage Verify, and Amazon SNS are three real alternatives. The questions below are selection criteria to verify in their documentation and a trial, not a claim that any product establishes compliance.

| Candidate | Evaluation focus | Appropriate boundary and trade-off |
| --- | --- | --- |
| Twilio Verify | Verification lifecycle, expiry controls, and decision records | Evaluate managed verification when outsourcing challenge custody matters; confirm evidence export before choosing it. |
| Vonage Verify | Verification flow, destination support, and available records | Evaluate another managed verification option against the same recovery policy; confirm regional fit rather than assuming parity. |
| Amazon SNS | SMS transport and delivery records | Evaluate when the application deliberately owns OTP verification; challenge storage and decision evidence remain application work. |

Moving between managed verification and message transport is more work than replacing a send function. Keep delivery identifiers separate from the application's recovery challenge identifier. The broader platform also offers one key, one wallet, and one bill: unified billing reduces invoice reconciliation when recovery messaging sits alongside other backend services. That administrative benefit doesn't replace the verification evidence.

The broader API option has relevant scope limits. Communication events use polling, so evidence collection must tolerate the interval between checks. Email fallback needs application-owned OTP logic. SMTP relay, voice, WhatsApp, and RCS are outside its channel scope. Geography restrictions and country-based spending cutoffs belong in the application. For a domestic Chinese deployment, establish the actual provider and regulatory evidence independently before making a compliance claim. A consistent contract doesn't settle those questions.

Resending deserves its own policy. Decide whether it invalidates the previous challenge, enforce a cooldown, and record which delivery attempts belong to which recovery action. Don't silently extend expiration on every click. Repeated sends can consume resources even when the verifier itself is tiny; count attempts before optimizing token costs elsewhere in the storefront.

## Measure the recovery outcome before copying the choice

For each accepted reset, can an investigator find the account binding, challenge identifier, expiration decision, policy version, and consumed authorization without retrieving a plaintext secret? Test expiry at the boundary, simultaneous submissions, process restarts, repeated resends, and a customer who receives the first message after requesting the second. These tests expose different mistakes, and a clean delivery receipt won't answer them.

Then measure time to successful verification, expired submissions, resend frequency, blocked attempts, and delay before delivery status becomes observable. Separate user completion time from provider response latency. No latency or delivery measurements are claimed here.

Favor managed verification when outsourcing challenge decisions reduces work you can responsibly maintain. Favor application-owned verification when the required policy needs that control and the team can operate atomic state, retention, and abuse defenses. Ship the smaller defensible boundary first.

## References

- Twilio Verify documentation: https://www.twilio.com/docs/verify
- Vonage Verify documentation: https://developer.vonage.com/en/verify/overview
- Amazon SNS SMS documentation: https://docs.aws.amazon.com/sns/latest/dg/sns-mobile-phone-number-as-subscriber.html
- Node.js cryptography reference: https://nodejs.org/api/crypto.html

## Sources

RFC 6376, DomainKeys Identified Mail: https://datatracker.ietf.org/doc/html/rfc6376. This covers email authentication when evaluating a fallback channel; it doesn't establish SMS verification or authorize a password reset.
