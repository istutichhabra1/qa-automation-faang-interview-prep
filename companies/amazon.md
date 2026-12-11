# Amazon QA Automation / SDET Interview Questionnaire

28 original practice questions with model answers for **Quality Assurance Engineer (QAE)** and **Software Development Engineer in Test (SDET / SDE-Test)** roles at Amazon, including AWS and Amazon India teams.

> **As of 11 December 2026.** Interview formats change by team and level, so confirm details with your recruiter.

**How to use:** answer each question out loud first, then click it to reveal the model answer.

## What to expect at Amazon

- **Role titles:** Quality Assurance Engineer (QAE I/II), Software Development Engineer in Test (SDET I/II), and SDE II-Test style titles on some teams. QAEs own end-to-end product quality and act as the voice of the customer; SDETs lean further into building test tooling and frameworks.
- **Typical loop:** recruiter screen → online assessment (coding plus work-style / work-simulation sections are commonly reported) → phone screen → a loop of roughly 4-6 interviews of 45-60 minutes. Rounds usually mix coding, test design / testing theory, test-system or framework design, and a hiring-manager deep dive.
- **Bar Raiser:** one interviewer comes from outside the hiring team and is there to keep the hiring bar high. Expect deep follow-ups on your past projects and automation strategy.
- **Leadership Principles everywhere:** almost every round includes behavioral questions mapped to Amazon's 16 Leadership Principles (Customer Obsession, Ownership, Insist on the Highest Standards, Dive Deep, Bias for Action, Deliver Results and more). Answer in **STAR** format and bring numbers.
- **What they emphasise:** customer impact, testing at very large scale (distributed services, peak events like Prime Day), operational thinking (monitoring, rollback, canaries) and data-backed decisions.

## Contents

- [1. Testing fundamentals](#1-testing-fundamentals)
- [2. Automation and frameworks](#2-automation-and-frameworks)
- [3. API and performance testing](#3-api-and-performance-testing)
- [4. Coding (with expected test cases)](#4-coding-with-expected-test-cases)
- [5. Test strategy scenarios on Amazon products](#5-test-strategy-scenarios-on-amazon-products)
- [6. Behavioral: Leadership Principles](#6-behavioral-leadership-principles)
- [Sources](#sources)

---

## 1. Testing fundamentals

<details>
<summary><b>Q1. A feature ships to millions of customers on day one. How do you decide what "enough testing" means before launch?</b></summary>

Tie the exit criteria to customer risk, not to a test count:

- **Risk map:** list the customer journeys the feature touches (browse, cart, checkout, payment, order history) and rank each by blast radius x likelihood of failure.
- **Coverage per risk tier:** P0 journeys need automated happy-path, negative and boundary tests plus a manual exploratory pass; low-risk areas can rely on unit and contract tests.
- **Measurable gates:** zero open Sev-1/Sev-2 defects, all P0 automation green for N consecutive runs, performance within agreed latency and error budgets, and a tested rollback plan.
- **Post-launch safety net:** feature flag or weblab, canary or one-box deployment, alarms on business metrics (orders per minute, payment failure rate).

"Enough" is reached when the remaining risk is understood, documented and accepted by the owners, and can be detected and reversed quickly.
</details>

<details>
<summary><b>Q2. Explain the difference between severity and priority using an example from an e-commerce site.</b></summary>

- **Severity** = technical impact of the defect. **Priority** = how soon the business needs it fixed.
- High severity, low priority: a crash in a rarely used admin export that has a manual workaround.
- Low severity, high priority: the wrong discount percentage shown on a homepage banner during a sale. Nothing crashes, but customers are misled and trust drops, so it must be fixed now.
- High/high: "Place order" button fails for a payment method used by a large share of customers.

Severity is usually set by QA; priority is agreed with the product owner.
</details>

<details>
<summary><b>Q3. How would you apply equivalence partitioning and boundary value analysis to a "quantity" field that allows 1-10 units per order?</b></summary>

- **Partitions:** valid (1-10), invalid low (0 and negatives), invalid high (11+), invalid type (decimals, letters, empty, very long strings).
- **Boundaries:** 0, 1, 2, 9, 10, 11.
- **Extra cases worth adding:** quantity limit combined with available stock (stock = 3 but user asks for 5), limit applied per customer across multiple orders, value changed in the cart after the product page, and tampering with the request so the server, not just the UI, enforces the rule.
</details>

<details>
<summary><b>Q4. What is the test pyramid, and when would you deliberately break its shape?</b></summary>

Many fast unit tests at the bottom, fewer service / integration and contract tests in the middle, and a thin layer of end-to-end UI tests on top. It keeps feedback fast and flakiness low.

Reasons to deviate:
- **Service-heavy systems** (most AWS-style back ends): the middle layer of API and contract tests becomes the widest, because that is where most risk lives.
- **Legacy code with no unit tests:** start with a few broad end-to-end characterisation tests as a safety net, then push coverage downward while refactoring.
- **Critical revenue flows:** keep a small, extremely stable set of E2E checkout tests even if they are slower.
</details>

## 2. Automation and frameworks

<details>
<summary><b>Q5. Design a UI automation framework for a large web team using Java, Selenium or Playwright, and TestNG. What layers would it have?</b></summary>

- **Test layer:** TestNG classes that read like business scenarios; groups such as smoke, regression, checkout.
- **Page / component objects:** one class per page or reusable component (search bar, cart drawer); no assertions inside them.
- **Driver management:** a factory that creates thread-safe drivers (ThreadLocal) for local, Selenium Grid or cloud runs; browser chosen by config.
- **Test data layer:** builders and API helpers that create users, products and orders through APIs instead of the UI.
- **Config:** environment files per stage (beta, gamma, prod-like) and secrets pulled from a vault, never committed.
- **Reporting:** Allure or Extent reports with screenshots, traces and logs on failure, published from CI.
- **Utilities:** explicit waits, retry only for known infrastructure noise, and a tag for quarantined flaky tests.

Explain trade-offs: Playwright gives auto-waiting, network interception and tracing; Selenium has the widest grid and language support.
</details>

<details>
<summary><b>Q6. Your regression suite has 1,500 UI tests and takes 3 hours. How do you bring it under 30 minutes?</b></summary>

1. **Measure first:** collect per-test duration and failure history.
2. **Delete or demote:** remove duplicates; move checks that do not need a browser to API or unit level.
3. **Set up state through APIs:** log in with tokens or cookies, seed carts through services instead of clicking.
4. **Parallelise:** TestNG parallel methods with thread-safe drivers, sharded across containers or a grid.
5. **Tiered runs:** a 10-minute smoke set on every merge, the full set nightly, and impact-based selection (run tests mapped to changed modules) for pull requests.
6. **Fix flakiness**, because retries silently add time.
</details>

<details>
<summary><b>Q7. How do you find and eliminate flaky tests instead of just adding retries?</b></summary>

- Track pass/fail per test across runs; anything that flips without a code change is flaky.
- Quarantine it (separate group, does not block the pipeline) and open a ticket with an owner.
- Root causes to check: hard-coded sleeps, shared test data, test-order dependence, animations, async back-end processing (eventual consistency), environment instability.
- Fixes: explicit waits on a real condition, unique data per test, polling an API until state settles, mocking third-party calls.
- Report a flakiness rate as a team metric so it stays visible.
</details>

<details>
<summary><b>Q8. How would you plug automated tests into a deployment pipeline that goes beta → gamma → one-box → production?</b></summary>

- **Build stage:** unit tests and static analysis; fail fast.
- **Beta:** integration and API tests against real dependencies in a test stage.
- **Gamma (prod-like):** full regression, contract tests and a short load test; this is the main approval gate.
- **One-box / canary in production:** a small slice of traffic; automated synthetic checks plus alarms on error rate and latency. Breaching an alarm triggers automatic rollback.
- **Full production:** continuous synthetic monitors (canaries) that run key journeys every few minutes.

Each stage has an automated approval step so no human has to remember to check results.
</details>

<details>
<summary><b>Q9. How do you test a mobile app feature on both Android and iOS without writing everything twice?</b></summary>

- Use Appium (or a cross-platform layer) with a shared test layer and platform-specific screen objects behind a common interface.
- Keep locators in accessibility IDs agreed with developers, so they are stable across platforms.
- Push most logic checks to API level; keep device tests for rendering, gestures, permissions, deep links, push notifications and offline behaviour.
- Run on a device farm across a matrix of OS versions and screen sizes chosen from real usage data.
</details>

## 3. API and performance testing

<details>
<summary><b>Q10. What would your API test suite cover for a "Create Order" REST endpoint?</b></summary>

- **Functional:** valid order returns 201 with an order ID; response schema matches the contract.
- **Validation:** missing fields, invalid product ID, quantity 0 or above the limit, unsupported currency → 400 with clear error codes.
- **Auth:** no token → 401; token for another customer → 403.
- **Idempotency:** the same request with the same idempotency key creates only one order.
- **State:** inventory reserved, payment authorised, order visible in order history; on payment failure no inventory remains reserved.
- **Concurrency:** two customers buying the last unit at the same time.
- **Non-functional:** latency (p50/p99) and behaviour when a downstream service times out.

Tools: REST Assured with TestNG, JSON schema validation, and contract tests (for example Pact) with consumers.
</details>

<details>
<summary><b>Q11. How do you test a service that consumes messages from a queue (for example SQS) and writes to a database?</b></summary>

- Publish a test message and poll the database (with a timeout) until the record appears; never use fixed sleeps.
- Check duplicate delivery: the same message twice must not create two records (consumers must be idempotent).
- Check ordering assumptions if the queue does not guarantee order.
- Send malformed messages and confirm they go to a dead-letter queue after the configured retries, with an alarm.
- Kill the consumer mid-processing and confirm the message becomes visible again and is processed once.
- Measure throughput and queue age under load.
</details>

<details>
<summary><b>Q12. How would you plan load testing for a peak shopping event like Prime Day?</b></summary>

1. **Model real traffic:** use past peak data for the mix of browse, search, add-to-cart and checkout, plus spikes when deals unlock.
2. **Targets:** agree throughput, p99 latency and error-rate goals with the service owners, with headroom above the forecast.
3. **Test types:** ramp-up load test, spike test (deal-start bursts), soak test (hours at high load to find leaks), and a stress test to find the breaking point.
4. **Dependencies:** know which downstream services are real and which are stubbed, and coordinate so you do not overload shared systems.
5. **Observe:** dashboards for CPU, memory, thread pools, DB connections, throttling and autoscaling behaviour.
6. **Act:** file bottlenecks, re-test after fixes, and run game days that also test runbooks and alarms.
</details>

<details>
<summary><b>Q13. What is contract testing and why does it matter in a microservice company?</b></summary>

Each consumer records the requests it sends and the fields it relies on; the provider's pipeline verifies it still satisfies every consumer contract before deploying. It catches breaking changes (a renamed field, a new required parameter) without spinning up the whole system, so hundreds of independently deployed services can move fast without breaking each other.
</details>

<details>
<summary><b>Q14. An API's p99 latency doubled after a release but p50 is unchanged. How do you investigate?</b></summary>

- Compare before/after by endpoint, region, host and request type; a p99-only change usually affects a subset of requests.
- Look for: a new slow code path (large carts, specific product types), cache miss rate changes, garbage-collection pauses, connection-pool exhaustion, retries to a slow dependency, or a single bad host.
- Use distributed tracing to find which span grew.
- Reproduce with a targeted load test, then confirm the fix with the same test and keep it as a regression check.
</details>

## 4. Coding (with expected test cases)

<details>
<summary><b>Q15. Given a list of search keywords typed by customers, return the top K most frequent ones. Then list your test cases.</b></summary>

~~~java
public static List<String> topK(List<String> words, int k) {
    Map<String, Integer> count = new HashMap<>();
    for (String w : words) count.merge(w.toLowerCase().trim(), 1, Integer::sum);
    PriorityQueue<String> heap = new PriorityQueue<>(
        (a, b) -> count.get(a).equals(count.get(b)) ? b.compareTo(a) : count.get(a) - count.get(b));
    for (String w : count.keySet()) {
        heap.offer(w);
        if (heap.size() > k) heap.poll();
    }
    List<String> result = new ArrayList<>(heap);
    result.sort((a, b) -> count.get(a).equals(count.get(b)) ? a.compareTo(b) : count.get(b) - count.get(a));
    return result;
}
~~~

Time O(n log k), space O(n).

**Expected test cases:** empty list → empty result; k = 0; k larger than distinct words → all words; ties broken alphabetically; case and whitespace variants ("Laptop", " laptop") counted together; one very large input for performance; null entries (decide: skip or throw, and test it).
</details>

<details>
<summary><b>Q16. Merge overlapping delivery time windows, for example [[9,11],[10,12],[14,15]] → [[9,12],[14,15]].</b></summary>

~~~java
public static List<int[]> merge(List<int[]> slots) {
    List<int[]> out = new ArrayList<>();
    if (slots == null || slots.isEmpty()) return out;
    slots.sort(Comparator.comparingInt(s -> s[0]));
    int[] cur = slots.get(0).clone();
    for (int i = 1; i < slots.size(); i++) {
        int[] s = slots.get(i);
        if (s[0] <= cur[1]) cur[1] = Math.max(cur[1], s[1]);
        else { out.add(cur); cur = s.clone(); }
    }
    out.add(cur);
    return out;
}
~~~

**Expected test cases:** empty or null input; one window; unsorted input; windows that only touch ([9,10],[10,11] → decide if they merge, here yes); one window fully inside another; all windows overlapping; no overlaps; invalid window where start > end.
</details>

<details>
<summary><b>Q17. Services must be deployed in dependency order. Given dependencies, return a valid order or report a cycle.</b></summary>

Use Kahn's topological sort: count incoming edges, start from services with zero dependencies, and remove edges as you go.

~~~java
public static List<String> deployOrder(Map<String, List<String>> dependsOn) {
    Map<String, Integer> indegree = new HashMap<>();
    Map<String, List<String>> users = new HashMap<>();
    for (var e : dependsOn.entrySet()) {
        indegree.putIfAbsent(e.getKey(), 0);
        for (String dep : e.getValue()) {
            indegree.putIfAbsent(dep, 0);
            indegree.merge(e.getKey(), 1, Integer::sum);
            users.computeIfAbsent(dep, x -> new ArrayList<>()).add(e.getKey());
        }
    }
    Deque<String> ready = new ArrayDeque<>();
    indegree.forEach((s, d) -> { if (d == 0) ready.add(s); });
    List<String> order = new ArrayList<>();
    while (!ready.isEmpty()) {
        String s = ready.poll();
        order.add(s);
        for (String u : users.getOrDefault(s, List.of()))
            if (indegree.merge(u, -1, Integer::sum) == 0) ready.add(u);
    }
    if (order.size() != indegree.size()) throw new IllegalStateException("Cycle detected");
    return order;
}
~~~

**Expected test cases:** no services; a single service with no dependencies; a straight chain; a diamond (A→B, A→C, B→D, C→D); a direct cycle (A↔B); a self-dependency; a dependency that is not itself listed as a key; disconnected groups. Assert order validity (every dependency appears before its user), not one exact order.
</details>

<details>
<summary><b>Q18. Implement an LRU cache for recently viewed products with get and put in O(1). How would you test it?</b></summary>

Use a LinkedHashMap with access order, or a HashMap plus a doubly linked list.

~~~java
class RecentlyViewed<K, V> extends LinkedHashMap<K, V> {
    private final int capacity;
    RecentlyViewed(int capacity) { super(16, 0.75f, true); this.capacity = capacity; }
    @Override protected boolean removeEldestEntry(Map.Entry<K, V> eldest) { return size() > capacity; }
}
~~~

**Expected test cases:** get on an empty cache; put up to capacity then one more evicts the least recently used; a get refreshes recency so a different item is evicted; updating an existing key does not grow the size; capacity 1; capacity 0 or negative (reject); concurrent access (this version is not thread-safe, so either wrap it or document it).
</details>

## 5. Test strategy scenarios on Amazon products

<details>
<summary><b>Q19. How would you test product search on amazon.in?</b></summary>

- **Relevance:** exact title, brand, category, misspellings ("iphon"), Hindi or transliterated queries, synonyms, plural/singular.
- **Filters and sort:** price range, Prime eligible, rating, delivery date; filters combined; sort stability across pages.
- **Edge input:** empty query, very long query, special characters, script injection, emoji.
- **Results correctness:** price and availability match the product page; out-of-stock and region-restricted items handled.
- **Performance:** autocomplete latency per keystroke, results latency at peak.
- **Accessibility and devices:** screen readers, mobile web, app, low bandwidth.
- **Measurement:** A/B experiments with click-through and conversion as quality signals, not only pass/fail tests.
</details>

<details>
<summary><b>Q20. Design a test strategy for one-click "Buy Now" checkout.</b></summary>

- **Pre-conditions:** default address and payment set; missing or expired card → user is routed to a full checkout.
- **Duplicate protection:** double tap, network retry or browser back must not create two orders (idempotency key).
- **Payment paths:** card, UPI, wallet, cash on delivery, gift-card balance, partial payment, bank decline, 3-D Secure / OTP step.
- **Order state:** inventory reserved, confirmation email/SMS, order visible, cancellation window works.
- **Failure handling:** payment succeeds but order service times out → reconcile, never charge without an order.
- **Security:** CSRF, session hijack, price tampering in the request.
- **Monitoring:** alarms on order rate and payment failures right after release.
</details>

<details>
<summary><b>Q21. How would you test an Alexa skill or voice feature such as "Alexa, reorder my coffee"?</b></summary>

- **Intent recognition:** many phrasings, accents and languages (including Hinglish for India), background noise, far-field audio. Use recorded and synthetic utterance sets.
- **Dialogue flow:** confirmation prompts, the user saying "no" or staying silent, interruptions, multi-turn context.
- **Business logic:** the previous order exists, the item is in stock, the price has changed, voice purchasing PIN or confirmation is required.
- **Multimodal devices:** screen and no-screen devices behave consistently.
- **Privacy and safety:** a child or guest voice cannot complete purchases when purchase controls are on.
- **Automation:** test the skill back end through simulated requests (text in, structured response out); keep real-device audio tests for a small set.
</details>

<details>
<summary><b>Q22. What would you test for Prime Video playback across devices?</b></summary>

- Start-up time, buffering ratio and adaptive bitrate switching under throttled networks.
- Device matrix: smart TVs, Fire TV, mobile, web, consoles, chosen by usage share.
- Resume position synced across devices; subtitles and audio tracks; DRM and download-for-offline expiry.
- Live sports: high concurrency at kick-off, latency to live edge, ad insertion.
- Entitlements: Prime vs rental vs channel subscription, region availability.
- Metrics-driven quality: client telemetry dashboards and alarms rather than only scripted tests.
</details>

<details>
<summary><b>Q23. An AWS-style storage service adds a new "copy object between regions" API. How would you test it?</b></summary>

- **Correctness:** content checksum and metadata preserved; large objects (multipart) and zero-byte objects.
- **Permissions:** IAM policies on source and destination, cross-account cases, encrypted objects with different keys.
- **Failures:** destination region unavailable, partial copy, retries are safe (idempotent), clear error codes.
- **Limits and quotas:** maximum object size, throttling behaviour and its error responses.
- **Durability and consistency:** read-after-write expectations in the destination.
- **Compatibility:** SDKs and CLI in several languages; backward compatibility for existing clients.
- **Operations:** metrics, logs and alarms exist before launch; a canary runs the API continuously in every region.
</details>

## 6. Behavioral: Leadership Principles

Answer with **STAR** (Situation, Task, Action, Result), use your own real examples, and include numbers. The bullets below show what a strong answer should contain.

<details>
<summary><b>Q24. (Customer Obsession) Tell me about a time you pushed back on a release because of customer impact.</b></summary>

A strong answer shows: the specific defect and who it would hurt, data you gathered (affected users, severity), how you presented options (delay, ship behind a flag, ship with a known-issue fix date), the decision, and the measurable outcome. Avoid stories where you only "raised a bug"; show you worked backwards from the customer.
</details>

<details>
<summary><b>Q25. (Ownership) Describe a problem outside your direct responsibility that you fixed anyway.</b></summary>

Examples that fit QA well: a flaky shared test environment, a missing alarm, a broken CI step owned by another team. Show that you did not stop at "that's not my job", how you coordinated with the owners, what you built or changed, and the lasting result (for example pipeline failure rate dropped from 20% to 3%).
</details>

<details>
<summary><b>Q26. (Insist on the Highest Standards / Dive Deep) Tell me about a bug that others dismissed but you kept investigating.</b></summary>

Show the signal you noticed (an intermittent failure, an odd metric), the method you used (logs, traces, reproducing under load, bisecting commits), the root cause, and what you changed to stop the whole class of bugs (a new test, a lint rule, a monitor). Bar Raisers often ask follow-ups such as "what exactly did the logs show?", so know the details.
</details>

<details>
<summary><b>Q27. (Bias for Action / Invent and Simplify) Give an example of automating something that saved your team significant time.</b></summary>

Describe the manual pain with numbers (hours per release), the simplest solution you chose and why, how you got adoption, and the result (time saved, defects caught earlier). Mention a trade-off you accepted to move fast, and how you reduced that risk.
</details>

<details>
<summary><b>Q28. (Have Backbone; Disagree and Commit / Earn Trust) Tell me about a time you disagreed with a developer or manager about quality.</b></summary>

Show that you disagreed with data, respectfully, and listened to the other view; how the decision was made; and that once it was made you committed fully, even if it was not your preferred option. A strong ending shares what you learned and how the relationship stayed strong.
</details>

---

## Sources

- [Amazon Leadership Principles (About Amazon)](https://www.aboutamazon.com/about-us/leadership-principles)
- [Amazon interview guide (About Amazon)](https://www.aboutamazon.com/news/workplace/amazon-interview-guide)
- [What to expect as a Quality Assurance Engineer (Amazon hiring site)](https://amazon.jobs/content/en/how-we-hire/university/additional-tech)
- [Amazon SDET II interview experience, Chennai (LeetCode Discuss)](https://leetcode.com/discuss/post/7629323/amazon-sdet-ii-interview-experience-chen-8w7b/)

All questions and answers above are original practice material, not leaked or copied interview questions.

⬅️ Back to the [main FAANG QA Automation questionnaire](../README.md)
