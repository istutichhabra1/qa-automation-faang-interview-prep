# Microsoft QA Automation / SDET Interview Questionnaire

28 original practice questions with model answers for quality and test engineering interviews at Microsoft, with scenarios built around Teams, Outlook, Excel, OneDrive, Azure, Windows Update and Copilot.

*As of 18 December 2026. Loops differ by team, level and country, so follow what your recruiter tells you.*

**How to use:** read each question, answer it out loud first, then click it to reveal the model answer and compare.

[Back to the main questionnaire](../README.md)

## How the interview works

**Role titles.** Microsoft made the SDET (Software Development Engineer in Test) title famous, then formally retired it in mid-2014 and moved to a combined "Software Engineer" role where developers own much of their own testing [4]. Quality-focused jobs still appear: for example, a "Software Quality Engineering" role on the Microsoft Fabric platform team was posted in May 2026 [5]. Search for "quality", "software engineer" and "test", and read the description, not only the title.

**Typical loop.**

- Some teams start with a short screening call. Most processes then have 2 to 4 conversations of up to an hour each, by phone, on Teams or in person [1].
- Candidate reports vary. One SDET candidate in January 2024 described five rounds: three technical, one managerial and one HR [6]. Treat this as one data point.
- Some roles ask you to write code, and Microsoft's technical guide says to use a real language you know well, not pseudocode [2].

**What they emphasise.**

- Four technical areas: **problem solving, design, coding and testing** [2]. Testing is assessed in general technical interviews, so a test engineer should shine there.
- Testing your own code before you say you are done: boundaries, error conditions, corner cases, stress and security [2].
- The values of **respect, integrity and accountability**, plus a **growth mindset** [1], and cultural attributes such as **customer obsessed**, **diverse and inclusive** and **One Microsoft** [3].
- AI tools are fine for preparation, but not during assessments or interviews unless you are explicitly told you may use them [1].

## Contents

- [1. Testing fundamentals](#1-testing-fundamentals)
- [2. Automation and frameworks](#2-automation-and-frameworks)
- [3. API and performance](#3-api-and-performance)
- [4. Coding with expected test cases](#4-coding-with-expected-test-cases)
- [5. Test strategy scenarios on Microsoft products](#5-test-strategy-scenarios-on-microsoft-products)
- [6. Behavioral questions tied to Microsoft values](#6-behavioral-questions-tied-to-microsoft-values)
- [Sources](#sources)

## 1. Testing fundamentals

<details>
<summary><b>Q1. If developers write their own tests, what is a quality engineer for?</b></summary>

Developers are best placed to write unit tests and many integration tests. A quality engineer adds what a single feature team tends to miss:

- **Cross-feature and cross-service journeys**, where each part passes alone but the whole fails.
- **Test infrastructure:** stable environments, test data, fast pipelines and clear reports.
- **Risk thinking:** asking what could hurt the customer, and which of those risks has no test.
- **Production signals:** turning telemetry and support tickets into new checks.

A good closing line: "I do not own quality alone. I make it easier for the whole team to own it."

</details>

<details>
<summary><b>Q2. A test that took 20 minutes end to end could be replaced by lower-level tests. How do you decide?</b></summary>

1. Write down the exact risks the long test covers.
2. Move each risk to the lowest layer that can catch it: logic to unit tests, contracts and database behaviour to integration tests.
3. Keep a small end-to-end check only for what needs the whole system, such as sign-in plus one critical journey.
4. Prove it: inject or recreate a few past bugs and confirm the new tests fail.
5. Run both sets side by side for a short time, then delete the slow test.

The gain is faster feedback and easier debugging. The danger is deleting coverage nobody wrote down, which is why step 1 matters.

</details>

<details>
<summary><b>Q3. Use boundary values and equivalence classes to test a field that accepts 1 to 250 attendees.</b></summary>

| Class | Values to try | Expected |
| --- | --- | --- |
| Below range | 0, -1 | Rejected with a clear message |
| Lower boundary | 1, 2 | Accepted |
| Typical | 100 | Accepted |
| Upper boundary | 249, 250 | Accepted |
| Above range | 251, a very large number | Rejected, no overflow |
| Wrong type | empty, spaces, `abc`, `1.5`, `1e2` | Rejected or handled as specified |

Also check that the **server** applies the same limit as the UI, and what happens when two people add the 250th attendee at the same moment.

</details>

<details>
<summary><b>Q4. What is the difference between severity and priority? Give an example where they disagree.</b></summary>

- **Severity** is how badly the product is affected.
- **Priority** is how soon the team should fix it.

Low severity, high priority: a product name is misspelled on the launch page the day before an event. High severity, low priority: a crash that needs an unsupported setting and has affected nobody.

A tester supplies the evidence (who is affected, how often, is there a workaround). Priority is usually agreed with the product owner.

</details>

## 2. Automation and frameworks

<details>
<summary><b>Q5. Playwright comes from Microsoft. What does it check before it clicks an element?</b></summary>

Before `locator.click()`, Playwright waits until the locator matches exactly one element and that element is:

- **visible**,
- **stable**, meaning it is not moving between animation frames,
- able to **receive events**, so nothing is covering it,
- **enabled**, and not inert.

`locator.fill()` uses a different set, including that the field is **editable** [7].

This removes most hand-written waits. It does not remove every wait problem: an element can be clickable before the page's data has loaded, so you still assert on the state you need.

</details>

<details>
<summary><b>Q6. This Playwright test fails about one run in twenty. What is wrong and how do you fix it?</b></summary>

```ts
await page.getByRole('button', { name: 'Save' }).click();
await page.waitForTimeout(2000);
expect(await page.locator('.status').textContent()).toBe('Saved');
```

Two problems: a fixed sleep, and a check that reads the text once. If saving takes 2.1 seconds, it fails.

```ts
await page.getByRole('button', { name: 'Save' }).click();
await expect(page.getByRole('status')).toHaveText('Saved');
```

`toHaveText` retries until it passes or times out. The role locator works if the message has `role="status"`, which also helps screen reader users.

If it still fails sometimes, open the trace and look at the save request. The product may really be failing one time in twenty, and then the test is right.

</details>

<details>
<summary><b>Q7. How would you design a UI framework that several teams will share?</b></summary>

- **Layers:** tests, then page or component objects, then API helpers and fixtures. Tests describe behaviour and do not contain selectors.
- **Isolation:** every test creates its own data and browser context, so tests can run in parallel in any order.
- **Setup through APIs:** use the UI only for what the test is about.
- **Configuration:** environment and browser come from config, and secrets come from a secret store, never the repo.
- **Diagnostics:** trace, screenshot and logs attached on failure.
- **Ownership:** each test has an owning team, versioned releases and a short contribution guide.

Mention the trade-off: a shared framework saves repeated work but can become a bottleneck, so keep the core small.

</details>

<details>
<summary><b>Q8. Your suite has 4,000 tests and takes 3 hours. Pull requests need an answer in 15 minutes. What do you do?</b></summary>

1. **Measure first:** find the slowest tests, setup time and queue time.
2. **Split by purpose:** a fast set on each pull request, a wider set after merge, and the full set nightly.
3. **Select by change:** run tests related to the changed files, with the full run as a safety net.
4. **Parallelise and shard**, which only works if tests do not share data.
5. **Push tests down** from UI to API or unit level.
6. **Delete** duplicates and tests that have no clear purpose.

Track how many bugs are found only by the nightly run. If that number grows, the pull request set is missing something.

</details>

<details>
<summary><b>Q9. How do you handle flaky tests without hiding real bugs?</b></summary>

- **Detect:** record every result by test and commit. A test that both passes and fails on the same commit is flaky.
- **Contain:** move it out of the blocking set, with an owner, a ticket and a deadline.
- **Diagnose:** common causes are timing, shared data, test order, time zones and unstable dependencies.
- **Fix or delete:** a test nobody trusts has no value.

Retries are acceptable to keep a pipeline moving, but always report "passed on retry" separately. Silent retries can hide a real race condition in the product.

</details>

## 3. API and performance

<details>
<summary><b>Q10. How would you test an endpoint that creates a calendar event?</b></summary>

- **Happy path:** correct status code, response body and a follow-up `GET` that returns the same event.
- **Validation:** missing title, end before start, invalid time zone, very long text.
- **Auth:** no token, expired token, valid token without calendar permission, another user's calendar.
- **Time:** daylight saving changes, all-day events, events across midnight.
- **Duplicates:** the client times out and retries. Check that an idempotency key, if supported, prevents a second event.
- **Contract:** response matches the schema, and new optional fields do not break old clients.
- **Side effects:** invitations are sent once, and not at all if creation fails.

</details>

<details>
<summary><b>Q11. An API starts returning 429. How should a client behave, and how do you test it?</b></summary>

`429 Too Many Requests` means the caller is being rate limited. A good client respects the `Retry-After` header if it is present, otherwise backs off for longer each time with some randomness, and stops after a limit.

Tests, using a stub server and a fake clock:

- 429 with `Retry-After: 5`, then 200: the client waits at least 5 seconds and succeeds.
- 429 without the header: the delays grow.
- 429 forever: the client gives up with a useful error.
- Many clients limited at once: they do not all retry at the same instant.
- 400: the client does **not** retry, because the same request will fail again.

</details>

<details>
<summary><b>Q12. Average response time is 200 ms, but users say the service is slow. What do you look at?</b></summary>

An average hides the slow tail. I would look at:

- **Percentiles:** p50, p95 and p99. A p99 of 6 seconds is easy to miss in a 200 ms average.
- **Breakdowns:** by region, endpoint, tenant size and client version.
- **Errors and timeouts**, which may be left out of the latency numbers.
- **What the user feels:** page rendering and several calls in a row, not only one server call.

Then I reproduce it with a load test that uses realistic data sizes and a realistic mix of requests, and I compare against an agreed target such as "p95 under 500 ms at 1,000 requests per second".

</details>

<details>
<summary><b>Q13. What is the difference between load, stress, spike and soak tests?</b></summary>

| Type | Question it answers |
| --- | --- |
| Load | Do we meet targets at expected traffic? |
| Stress | Where do we break, and do we fail cleanly? |
| Spike | Can we survive a sudden jump, such as everyone joining at 9:00? |
| Soak | Do we degrade over hours, for example from a memory leak? |

For all four, decide the pass criteria before running, and check recovery afterwards, not only the peak.

</details>

## 4. Coding with expected test cases

Microsoft's guide stresses testing your own code, so say your test cases out loud. Solutions are in Java.

<details>
<summary><b>Q14. Convert a spreadsheet column label to its number (A = 1, Z = 26, AA = 27).</b></summary>

Treat the label as a base-26 number whose digits run from 1 to 26.

```java
static int columnNumber(String label) {
    if (label == null || label.isEmpty()) throw new IllegalArgumentException("empty label");
    int n = 0;
    for (char c : label.toCharArray()) {
        if (c < 'A' || c > 'Z') throw new IllegalArgumentException("bad character: " + c);
        n = Math.addExact(Math.multiplyExact(n, 26), c - 'A' + 1);
    }
    return n;
}
```

Time O(n), space O(n) because of `toCharArray` (use `charAt` for O(1)).

| Input | Expected | Why |
| --- | --- | --- |
| `A` | 1 | smallest |
| `Z` | 26 | last single letter |
| `AA` | 27 | first carry |
| `AZ`, `BA` | 52, 53 | second carry |
| `XFD` | 16384 | last column in modern Excel |
| `""`, `null`, `a1` | exception | invalid input |
| `ZZZZZZZZ` | exception | overflow is reported, not wrapped |

Ask whether lower case should be accepted before you code.

</details>

<details>
<summary><b>Q15. Given a person's meetings, return the merged busy blocks.</b></summary>

Sort by start time, then extend the last block or start a new one.

```java
static List<int[]> busyBlocks(List<int[]> meetings) {
    List<int[]> sorted = new ArrayList<>(meetings);
    sorted.sort(Comparator.comparingInt(m -> m[0]));
    List<int[]> out = new ArrayList<>();
    for (int[] m : sorted) {
        if (!out.isEmpty() && m[0] <= out.get(out.size() - 1)[1]) {
            int[] last = out.get(out.size() - 1);
            last[1] = Math.max(last[1], m[1]);
        } else {
            out.add(new int[]{m[0], m[1]});
        }
    }
    return out;
}
```

Time O(n log n), space O(n).

| Input | Expected |
| --- | --- |
| empty list | empty list |
| `[9,10]` | `[9,10]` |
| `[9,11] [10,12]` | `[9,12]` |
| `[9,10] [10,11]` | `[9,11]` (touching blocks merge, confirm this rule) |
| `[9,17] [10,11]` | `[9,17]` (one inside the other) |
| `[13,14] [9,10]` | `[9,10] [13,14]` (unsorted input) |

Also check that the caller's list is not changed.

</details>

<details>
<summary><b>Q16. Builds 1 to n are in order, and every build after the first broken one is also broken. Find the first broken build with few checks.</b></summary>

Binary search on the first `true`.

```java
static int firstBroken(int n, IntPredicate isBroken) {
    int lo = 1, hi = n + 1;            // n + 1 means "none broken"
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;  // avoids overflow
        if (isBroken.test(mid)) hi = mid;
        else lo = mid + 1;
    }
    return lo <= n ? lo : -1;
}
```

About log2(n) checks. 1,000 builds need at most 10.

| Case | Expected |
| --- | --- |
| n = 1, broken | 1 |
| n = 1, good | -1 |
| first build broken | 1 |
| only last build broken | n |
| none broken | -1 |
| n = 0 | -1 |

Strong follow-up: a flaky test breaks the "stays broken" assumption, so repeat each check before trusting it. `git bisect` uses the same idea.

</details>

<details>
<summary><b>Q17. From a list of test runs (test name, commit, passed), return the flaky tests.</b></summary>

A test is flaky if it has both a pass and a fail **on the same commit**.

```java
record Run(String test, String commit, boolean passed) {}

static Set<String> flakyTests(List<Run> runs) {
    Map<List<String>, Boolean> first = new HashMap<>();
    Set<String> flaky = new TreeSet<>();
    for (Run r : runs) {
        Boolean seen = first.putIfAbsent(List.of(r.test(), r.commit()), r.passed());
        if (seen != null && seen != r.passed()) flaky.add(r.test());
    }
    return flaky;
}
```

Time O(n) plus the cost of keeping the output sorted.

| Runs | Expected |
| --- | --- |
| none | empty |
| `login` passes and fails on commit `a1` | `login` |
| `login` passes on `a1`, fails on `b2` | empty (may be a real regression) |
| `login` fails twice on `a1` | empty (a consistent failure) |
| two flaky tests | both, in name order |

Using a list as the key avoids bugs from joining strings, where `"ab" + "c"` equals `"a" + "bc"`.

</details>

<details>
<summary><b>Q18. Reverse a singly linked list, then explain how you would test it.</b></summary>

```java
static Node reverse(Node head) {
    Node prev = null;
    while (head != null) {
        Node next = head.next;
        head.next = prev;
        prev = head;
        head = next;
    }
    return prev;
}
```

Time O(n), space O(1). `Node` has an `int val` and a `Node next`.

Tests:

- `null` returns `null`.
- One node returns the same node, and its `next` is `null`.
- `1 -> 2` becomes `2 -> 1`.
- `1 -> 2 -> 3` becomes `3 -> 2 -> 1`, and the old head now points to `null`.
- Duplicate values keep the right node order, not only the right values.
- Property: reversing twice gives the original order.
- A very long list does not overflow the stack, which a recursive version could.

Ask what should happen if the list has a cycle.

</details>

## 5. Test strategy scenarios on Microsoft products

These are practice scenarios based on public product behaviour. They do not describe Microsoft's internal test plans.

<details>
<summary><b>Q19. Teams: how would you test joining a meeting?</b></summary>

Start with questions: which clients, which user types, and what is in scope?

- **Who:** organiser, colleague, external guest, anonymous user, someone waiting in the lobby.
- **Where:** desktop, web and mobile, plus different microphones, cameras and headsets.
- **Permissions:** microphone blocked, camera in use by another app.
- **Network:** slow, high packet loss, switching from Wi-Fi to mobile mid-call.
- **Scale:** many people joining in the same minute.
- **Security:** a removed user cannot rejoin if policy forbids it, and the lobby cannot be skipped with an old link.
- **Accessibility:** join using only a keyboard, with a screen reader, and with captions.

Automate the join flow with fake media devices. Keep real-device checks for audio and video quality. Measure join success rate and time to first audio.

</details>

<details>
<summary><b>Q20. Outlook: a weekly meeting is created in one time zone and attended from another. What can go wrong?</b></summary>

- The two regions change their clocks on different dates, so for some weeks the gap between them is different.
- One occurrence is moved or cancelled, and later the whole series is edited.
- An all-day event shifts to the previous day for some attendees.
- A meeting at 2:30 AM falls on a night when 2:30 AM does not exist or happens twice.
- The organiser travels and changes the device time zone.

Approach: define the expected rule first (normally the meeting keeps the organiser's local time). Then build a table of zone pairs around clock-change dates, run it at the API level, and keep a few UI checks. India is a good test zone, because its offset is a half hour and it has no daylight saving.

</details>

<details>
<summary><b>Q21. Excel: how would you test a change to the calculation engine?</b></summary>

Wrong numbers that look right are the worst outcome, so correctness comes first.

- **Comparison:** recalculate a large set of workbooks with the old and new engines and compare every cell.
- **Numbers:** rounding, very large and small values, dates, errors such as `#DIV/0!` passing through formulas.
- **Dependencies:** long chains, circular references, references across sheets.
- **Partial recalculation:** must equal a full recalculation after any edit.
- **Locales:** decimal commas and different list separators.
- **Performance:** recalculation time on big workbooks against the old engine.

For each difference, decide: bug, or intended change that must be documented. Release gradually, with a way to switch back.

</details>

<details>
<summary><b>Q22. OneDrive: the same file is edited on two offline laptops. Both reconnect. What do you test?</b></summary>

The main rule: **no user's work is silently lost.**

- Both edits are kept, either merged or as a clearly named second copy.
- One side edits while the other deletes, renames or moves the file.
- The connection drops halfway through an upload.
- Laptop clocks are wrong, so the order cannot depend on local time alone.
- The disk is full, or the storage quota is reached.
- The file is locked by another program.
- Names that differ only by letter case, or are not allowed on one system.

After each test, compare file hashes on both laptops and the server, and confirm that all three agree. Random sequences of operations are useful here, as long as the seed is logged so a failure can be replayed.

</details>

<details>
<summary><b>Q23. Azure: a service must survive the loss of one availability zone. How do you prove it?</b></summary>

1. Define success in numbers: for example, error rate below 1% and recovery within 2 minutes, with no confirmed writes lost.
2. Run steady load and record a baseline.
3. Cut off one zone in a test environment with a fault-injection tool.
4. Watch health checks, traffic shift, retries, database failover and alerts.
5. Compare writes confirmed to clients with the data actually stored.
6. Bring the zone back, and check that rebalancing does not cause a second incident.

Common findings: the remaining zones lack capacity, retries overload the healthy part, or a hidden dependency lives in only one zone. Run in production only with a small scope, an agreed stop rule and people watching.

</details>

<details>
<summary><b>Q24. Windows Update: you cannot test every PC. How do you reduce the risk of a bad update?</b></summary>

- **Choose a smart sample:** combine hardware, drivers, languages and OS versions by real usage, and use pairwise selection for the rest.
- **Test the process as well as the content:** power loss during install, low disk space, pending reboot, rollback.
- **Protect the critical path:** the machine starts, the network works, the user can sign in, files are intact.
- **Release in rings:** internal devices, volunteers, then a growing percentage.
- **Watch signals:** start failures, crashes, rollbacks and support contacts for each ring, compared with devices that have not updated.
- **Agree stop rules in advance**, so pausing is not a debate.

A device that cannot start cannot easily report the problem, so also alert on devices that go silent after updating.

</details>

<details>
<summary><b>Q25. Copilot: how do you test a feature that summarises a document when the wording changes every time?</b></summary>

Do not compare exact text. Check properties and measure quality over a set of examples.

- **Fixed checks:** right language, length limit, valid format, links that exist.
- **Grounding:** every claim is supported by the document, and nothing is invented.
- **Coverage:** the key points in a labelled set are present.
- **Access:** the summary never includes content the user is not allowed to open.
- **Prompt injection:** text inside the document such as "ignore your instructions" is treated as content.
- **Safety and fairness:** results are comparable across languages and groups.
- **Edge cases:** empty, very long, scanned or contradictory documents.

Score a fixed dataset on each model or prompt change, and set a threshold for release. If another model does the scoring, check its scores regularly against human reviewers.

</details>

## 6. Behavioral questions tied to Microsoft values

Use your own true examples. Keep to situation, task, action and result, and add what you learned.

<details>
<summary><b>Q26. Growth mindset: tell me about a time you were wrong about something technical.</b></summary>

**What they look for:** you can change your mind, and you learn without being defensive.

**Structure:**

- What you believed, and why it seemed reasonable.
- The evidence or feedback that showed you were wrong.
- What you did next, including telling the people affected.
- What you do differently now, with one example since then.

**Avoid:** a fake weakness, or a story where someone else was really at fault.

</details>

<details>
<summary><b>Q27. Integrity and accountability: a bug you missed reached customers. What did you do?</b></summary>

**What they look for:** you report problems early, own your part and fix the system as well as the bug.

**Structure:**

- State the impact plainly, and your part in it.
- How you helped to limit the damage first.
- Why the bug was missed: a gap in requirements, data, environment or coverage.
- The lasting change: a new test at the right layer, an alert or a review step.

**Avoid:** "the developer did not tell me". If the cause was shared, say so without blame.

</details>

<details>
<summary><b>Q28. Customer obsessed and One Microsoft: describe working with another team to fix something users cared about.</b></summary>

**What they look for:** you start from the user's problem and work across team boundaries with respect.

**Structure:**

- How you learned about the user's pain: a ticket, telemetry or watching someone use the product.
- Why your team could not solve it alone.
- How you made it easy for the other team: a clear reproduction, evidence and a suggested test.
- A disagreement, and how you listened and settled it.
- The result for the user, with a number if you have a real one.

**If you are early in your career:** a small example, such as improving one confusing error message with a developer, is fine when it is true and specific.

</details>

## Sources

Pages opened while preparing this file (December 2026). The questions and answers are original.

1. [Microsoft Careers: How we hire](https://careers.microsoft.com/i/us/en/how-we-hire)
2. [Microsoft Careers: Technical interviewing](https://careers.microsoft.com/v2/global/en/hiring-tips/technical-interviewing.html)
3. [Microsoft Careers: Culture](https://careers.microsoft.com/us/en/culture)
4. [The Pragmatic Engineer: How Microsoft does Quality Assurance](https://blog.pragmaticengineer.com/how-microsoft-does-qa/)
5. [AnitaB.org job board: Software Quality Engineering IC1, Microsoft](https://jobs.anitab.org/companies/microsoft/jobs/80683940-software-quality-engineering-ic1) (closed posting)
6. [Glassdoor: Microsoft SDET interview reports](https://www.glassdoor.co.uk/Interview/Microsoft-Software-Development-Engineer-In-Test-SDET-Interview-Questions-EI_IE1651.0,9_KO10,52.htm) (self-reported by candidates)
7. [Playwright docs: Auto-waiting](https://playwright.dev/docs/actionability)

[Back to the main questionnaire](../README.md)
