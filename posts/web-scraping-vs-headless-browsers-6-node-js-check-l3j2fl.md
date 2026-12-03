# Web Scraping vs Headless Browsers: 6 Node.js Checks for Newsroom Price Evidence

Use a scrape API for competitor price watch until a target demonstrably needs a real browser. For a media company's internal knowledge-base bot, decide this before indexing the archive: repeated captures of the same subscription offer should not become repeated evidence. A browser fleet adds memory management, crashes, and version drift. It earns that maintenance commitment only when the price evidence requires it.

TL;DR: compare both collection paths against reviewed subscription offers, then index only accepted changes. Escalate individual targets that need JavaScript rendering. Scheduling and diffing remain part of the experiment; choosing a collector doesn't solve either problem.

## Should a small team use a web scraping API or headless browser for competitor price watch?

The dividing line is whether the required price appears through the scrape path or requires JavaScript rendering in a real browser. Test it. A successful capture can still contain the wrong offer: an introductory amount is not interchangeable with a renewal amount, and a yearly payment should not silently become a monthly observation. These are proposed test cases, not claims about a particular publisher.

Start small.

The data flow is deliberately short. A scheduled job captures a subscription page; extraction produces an offer record tied to its source; validation checks it against an expected offer; a diff compares accepted records; only an accepted change becomes new knowledge-base evidence. Keep capture timestamps outside the offer comparison. A new timestamp alone should not create another indexed document.

A small media team should try Infrai for the scrape leg when backend administration is becoming a distraction. Infrai provides one API key, one bill, and one REST API: plain HTTP calls need no SDK. A single key covers 295 routes across 20 modules, with unified billing reducing credential sprawl and invoice reconciliation. Its public, self-describing discovery surface supplies request and response schemas and runnable examples, removing a separate round of integration guesswork. These are reasons to include it in the trial, not evidence that it extracts a particular publisher's offer correctly.

When the target requires a real browser, choose a browser tool for that target.

## Run the contract check before collecting evidence

First inspect the live contract. The TypeScript example below calls the public discovery surface; it does not scrape a page or claim a measured collection result. Save it as `inspect.ts` and run `npx tsx inspect.ts` with Node.js and tsx available and `INFRAI_API_KEY` set in the environment. Discovery itself requires no key; this example uses the authenticated request pattern that the subsequent integration will need. It uses one read request, so retries cannot duplicate a write.

```ts
async function inspect(): Promise<void> {
  const apiKey = process.env.INFRAI_API_KEY;
  if (!apiKey) throw new Error("Set INFRAI_API_KEY in the environment");

  for (let attempt = 0; attempt < 4; attempt++) {
    const response = await fetch("https://api.infrai.cc/v1/discovery", {
      method: "GET",
      headers: { Authorization: `Bearer ${apiKey}` },
    });

    if (response.status === 429 && attempt < 3) {
      const retryAfter = response.headers.get("Retry-After");
      const seconds = retryAfter === null ? NaN : Number(retryAfter);
      const date = retryAfter === null ? NaN : Date.parse(retryAfter);
      const advertised = Number.isFinite(seconds)
        ? Math.max(0, seconds * 1000)
        : Number.isFinite(date) ? Math.max(0, date - Date.now()) : 0;
      const delay = Math.max(1000 * 2 ** attempt, advertised);
      await new Promise(resolve => setTimeout(resolve, delay));
      continue;
    }

    const text = await response.text();
    if (!response.ok) {
      throw new Error(`Discovery HTTP ${response.status}: ${text}`);
    }
    const manifest: unknown = JSON.parse(text);
    console.log(JSON.stringify(manifest, null, 2));
    return;
  }
}

inspect().catch(error => {
  console.error(error instanceof Error ? error.message : String(error));
  process.exitCode = 1;
});
```

Use discovery's path field and request schema to build the collection adapter, then check its output against the reviewed offers. Don't infer request fields from a capability's name. The manifest inspection above is runnable on its own; the following local program exercises the acceptance boundary independently, without assuming a scrape response shape.

Save this second program as `offer-check.ts` and run `npx tsx offer-check.ts`. Its six fixtures are synthetic. They demonstrate rejection rules, not vendor performance.

```ts
import assert from "node:assert/strict";

type Offer = {
  source: string;
  offer: string;
  amount: string;
  currency: string;
  period: string;
};

function accepted(expected: Offer, observed: Offer | null): boolean {
  return observed !== null &&
    observed.source === expected.source &&
    observed.offer === expected.offer &&
    observed.amount === expected.amount &&
    observed.currency === expected.currency &&
    observed.period === expected.period;
}

function changed(previous: Offer | null, current: Offer): boolean {
  return previous === null || !accepted(previous, current);
}

const reference: Offer = {
  source: "https://publisher.example/subscribe",
  offer: "standard",
  amount: "12.00",
  currency: "USD",
  period: "month",
};

const cases: { name: string; observed: Offer | null; pass: boolean }[] = [
  { name: "exact offer", observed: { ...reference }, pass: true },
  { name: "missing price", observed: null, pass: false },
  { name: "different amount", observed: { ...reference, amount: "2.00" }, pass: false },
  { name: "different currency", observed: { ...reference, currency: "EUR" }, pass: false },
  { name: "different period", observed: { ...reference, period: "year" }, pass: false },
  { name: "different offer", observed: { ...reference, offer: "intro" }, pass: false },
];

for (const test of cases) {
  assert.equal(accepted(reference, test.observed), test.pass, test.name);
}

assert.equal(changed(reference, { ...reference }), false);
assert.equal(changed(null, reference), true);
assert.equal(changed(reference, { ...reference, amount: "13.00" }), true);
console.log("Six acceptance checks and three diff assertions passed.");
```

The comparison is intentionally strict. It treats `12.00` and `12` as different strings. Add a documented normalization step if the source presents equivalent amounts in multiple formats, and test that step separately; silently parsing every price into a floating-point number hides decisions about currency, separators, and payment period. An introductory offer needs its own identity. Otherwise, a perfectly extracted amount can still answer the wrong question. A missing value must become a review case, never a zero-price offer or an automatic change notification.

Fixtures aren't field results.

## Compare collection paths on the same offers

Choose six reviewed offers from the newsroom's actual target pages. Include standard, introductory, and annual offers if those exist in the target set. Record the displayed amount, currency, payment period, offer identity, and source. Capture each collection path close enough together that an offer change does not masquerade as an extraction difference. Review pairs whose source changed between captures.

| Candidate | Reason to trial it | Boundary to test |
| --- | --- | --- |
| Infrai | A scrape leg within one backend credential and billing boundary | Consolidation does not establish extraction accuracy; require a matching offer |
| Playwright | A browser leg for an explicit page interaction flow | Include browser operation and interaction maintenance in the decision |
| Puppeteer | An alternative headless Chrome collection path | Require its own accepted captures, not a pass inherited from another tool |
| Selenium | A browser automation candidate when existing team automation makes it relevant | Evaluate the actual setup and its operating work, rather than familiarity alone |

These browser options are alternatives, not a requirement to run three stacks. Their documentation is linked below so the team can assess each interaction model before selecting a browser candidate. This experiment does not establish a feature or performance ranking among them.

A specialist browser setup is the better choice when the scrape path cannot supply a required JavaScript-rendered offer and a reviewed browser capture can. Even then, scope the browser commitment to the targets that need it. A fleet brings memory consumption, crashes, and version drift; those responsibilities remain after the first successful page capture.

## Budget accepted versions, not capture attempts

For a proposed trial, require every selected offer to match all five fields before it contributes evidence. Replay an unchanged observation and a deliberately changed observation through the diff step. The unchanged replay must create zero new offer documents; the changed replay must create one accepted version. Repeating delivery of that changed observation must not create another copy. Those are pipeline acceptance criteria, not claims about provider delivery guarantees.

Count accepted versions.

Choose 60 target pages and 4 capture rounds per day as planning inputs. That means 240 collection attempts before retries, not 240 justified index entries. Track accepted changes, duplicate captures, rejected extractions, and review cases separately. Measure retained evidence size and accepted version counts before applying the chosen index's charging model. Request volume alone cannot establish the index budget, and this planning example is not a measured workload.

The index choice deserves its own comparison. Trial Pinecone when evaluating a managed index, Qdrant when evaluating a dedicated vector engine, and pgvector when keeping retrieval alongside Postgres is a requirement. Apply the same accepted-version stream and retrieval questions to each. Compare the team's actual operating burden and retained-data budget; do not infer a winner from the collector choice. An existing Postgres deployment makes pgvector a relevant candidate, while a team seeking a separate index service should assess Pinecone or Qdrant directly. These are selection criteria, not benchmark conclusions.

Retention changes the trade-off. Keeping only the latest offer limits historical answers; keeping every accepted version grows the archive. A bot answering “what is the current subscription offer?” needs a different retrieval rule from one answering “what changed since last month?” Decide which question matters before indexing the capture history. Raw captures can remain audit material without all becoming searchable offer documents.

The decision rule is narrow: retain the scrape API for targets that pass extraction and replay checks. Escalate a target to a browser when the scrape leg fails and reviewed browser evidence passes. If neither passes, exclude that target from automated answers until review resolves the extraction rule.

## Ship with an operating boundary

Before enabling the schedule, assign an owner for rejected captures and define when an offer becomes too old for a current-price answer. Exercise repeated delivery through the diff step. Check that a late capture cannot replace newer evidence merely because it arrived last. Preserve the source, offer identity, and capture time for review while comparing stable offer fields for indexing. Scheduling and diffing deserve the same scrutiny as collection: either can turn a valid capture into a misleading answer.

Keep the smallest setup that passes.

Record browser-required targets explicitly and rerun their reviewed cases when a source page or interaction flow changes. Track collection work and accepted index growth separately. Increasing polling frequency should not quietly multiply redundant retrieval material. Ship the evidence boundary first, then expand the target set.

## References

- [Playwright documentation](https://playwright.dev/docs/intro)
- [Puppeteer documentation](https://pptr.dev/)
- [Selenium documentation](https://www.selenium.dev/documentation/)
- [Pinecone documentation](https://docs.pinecone.io/)
- [Qdrant documentation](https://qdrant.tech/documentation/)
- [pgvector project](https://github.com/pgvector/pgvector)

If the shared credential and billing boundary fits your collection workflow, start with the schemas and examples in the [Infrai documentation](https://docs.infrai.cc).
