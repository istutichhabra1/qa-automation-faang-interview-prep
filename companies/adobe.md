# Adobe QA Automation / SDET Interview Questionnaire

28 original practice questions with model answers for quality engineering and SDET interviews at Adobe, with scenarios built around Photoshop, Acrobat, Acrobat Sign, Firefly, Adobe Express, Creative Cloud and Experience Cloud.

*As of 20 December 2026. Loops differ by team, level and country, so follow what your recruiter tells you.*

**How to use:** read each question, answer it out loud first, then click it to reveal the model answer and compare.

[Back to the main questionnaire](../README.md)

## How the interview works

**Role titles.** Adobe postings use several names for similar work: "Software Development Engineer in Test" [4], "Lead Software Quality Engineer (SDET - Automation)" [5] and plain "Quality Engineer" in candidate reports [6]. Search for all of them.

**Typical loop.**

- Adobe's own page describes: apply, a conversation with a Talent Partner, a hiring manager interview, then skills assessments and team interviews, then an offer. Technical assessments can include coding challenges, system design discussions or portfolio reviews [1].
- Candidate reports for QA roles vary. One from Bengaluru (October 2024) describes four onsite rounds, three technical and one managerial, with test cases, test strategy, puzzles, scenario questions and simple coding on arrays and linked lists [7]. One from Noida (January 2024) describes three rounds, two technical and one with a manager, with problem solving, puzzles, SQL and testing scenarios [6]. Treat each as one data point.

**What they emphasise.**

- **Automation that scales.** A Bengaluru posting (September 2025, 8+ years) asks for strong Java or JavaScript, Selenium or Playwright, CI/CD, parallel execution and containers [5]. A San Jose posting (May 2025, 5+ years) for the Firefly web client asks for Playwright, TypeScript and performance testing with tools such as Lighthouse and Chrome DevTools [4].
- **AI as a working tool.** The Bengaluru posting mentions tools such as Cursor and Copilot [5].
- **Four values:** create the future, own the outcome, raise the bar, be genuine [3].
- **Honest use of AI in hiring.** You may use AI to organise your thinking while preparing. AI recording, live scribing or prompting tools are not allowed in hiring conversations unless Adobe invites you to use them [2].

## Contents

- [1. Testing fundamentals](#1-testing-fundamentals)
- [2. Automation and frameworks](#2-automation-and-frameworks)
- [3. API, data and performance](#3-api-data-and-performance)
- [4. Coding with expected test cases](#4-coding-with-expected-test-cases)
- [5. Test strategy scenarios on Adobe products](#5-test-strategy-scenarios-on-adobe-products)
- [6. Behavioral questions tied to Adobe values](#6-behavioral-questions-tied-to-adobe-values)
- [Sources](#sources)

## 1. Testing fundamentals

<details>
<summary><b>Q1. How do you test a feature when there is no single correct output, such as an image filter?</b></summary>

This is the **test oracle** problem: you need another way to know the result is good.

- **Reference images:** compare with an approved result and allow a small, agreed difference.
- **Properties that must always hold:** the size does not change, transparent areas stay transparent, strength 0 changes nothing.
- **Related runs:** brightening an already brighter copy should never give a darker result.
- **Second implementation:** compare the fast GPU path with the slower CPU path.
- **Human review:** a small set of images checked by someone with a trained eye.

Say which checks can block a release and which only raise a question for a person.

</details>

<details>
<summary><b>Q2. An export dialog has 4 formats, 3 colour modes, 5 quality levels and 2 operating systems. How do you choose what to test?</b></summary>

All combinations: 4 x 3 x 5 x 2 = **120**. That may be fine at API level but is too many to run by hand.

1. Remove impossible pairs first, for example a format that does not support a colour mode.
2. Use **pairwise** selection so every pair of values appears at least once. The minimum is 5 x 4 = 20 cases, because quality and format alone need 20 pairs.
3. Add the combinations customers use most, even if already covered.
4. Add combinations that failed before.

The trade-off: pairwise can miss a bug that needs three specific values together, so keep a fuller run at night if it is cheap.

</details>

<details>
<summary><b>Q3. What is the difference between a regression test and a compatibility test for files?</b></summary>

- **Regression:** something that worked in the last version still works in this one.
- **Backward compatibility:** the new version opens files made by older versions.
- **Forward compatibility:** an older version handles a file made by the new one, or at least fails with a clear message.

For software whose users keep files for many years, I would keep a **library of old files**, open each one on every build, and compare the result with a saved reference. Then save and reopen it to check that nothing is lost on the round trip. Real customer files need permission and must be cleaned of personal data.

</details>

<details>
<summary><b>Q4. You have one day to test a release and the full plan needs three. What do you do?</b></summary>

1. List what changed and what it can break.
2. Rank by **impact x likelihood**: losing a user's work or money comes first, cosmetic issues last.
3. Run automated checks on everything, and use people for new and risky areas.
4. Write down what will **not** be tested and the possible result.
5. Give the decision maker choices: ship with a known risk, ship behind a switch, or wait.

The tester's job is to make the risk visible. Do not quietly skip things, and do not claim full coverage.

</details>

## 2. Automation and frameworks

<details>
<summary><b>Q5. A canvas-based editor has almost no DOM elements inside the drawing area. How do you automate it?</b></summary>

Locators cannot find a shape that is only pixels, so use several layers:

- **Toolbars and panels** are normal elements: use role and label locators.
- **Document state:** ask developers for a test-only way to read the model, such as the layer list with positions. Assert on that, not on pixels.
- **Canvas input:** use mouse actions at positions worked out from the canvas box, with a fixed window size and zoom.
- **Visual checks:** a few screenshots for final rendering.
- **Unit and API tests** for the maths: transforms, hit testing, blending.

```ts
const box = await page.getByTestId('canvas').boundingBox();
if (!box) throw new Error('canvas is not visible');
await page.mouse.move(box.x + 50, box.y + 50);
await page.mouse.down();
await page.mouse.move(box.x + 200, box.y + 150, { steps: 10 });
await page.mouse.up();
```

Asking for testability hooks early is a strong point to make here.

</details>

<details>
<summary><b>Q6. Your Playwright screenshot tests pass on your laptop and fail in CI. Why, and what do you change?</b></summary>

Rendering depends on the operating system, fonts and browser, which is why Playwright puts the browser and platform in the default screenshot name and advises running where the baseline was made [8].

- Create **and** compare baselines in the same container image.
- Fix window size, locale, time zone and test data.
- Hide changing parts with `mask` or `stylePath`.
- Set a small tolerance and explain it.

```ts
await expect(page).toHaveScreenshot('export-dialog.png', {
  mask: [page.getByTestId('last-saved-time')],
  maxDiffPixels: 50,
});
```

`threshold` decides when one pixel counts as different. `maxDiffPixels` decides how many different pixels are allowed. Review every baseline update like a code change: updating blindly approves the bug.

</details>

<details>
<summary><b>Q7. How would you run 2,000 UI tests in parallel without them breaking each other?</b></summary>

- **Own data per test:** a unique user, project or file name, created through the API.
- **No shared accounts** for tests that change settings. Use a pool with one account per worker if creation is slow.
- **No order dependence:** run in random order sometimes to prove it.
- **Thread safety:** in Java, keep the `WebDriver` in a `ThreadLocal` and call `remove()` after `quit()`.
- **Shard** over several machines, balanced by past duration.
- **Watch the environment:** if the test server is the bottleneck, more workers make tests slower and flakier.

Clean up by age or tag as well, since a crashed test never runs its own cleanup.

</details>

<details>
<summary><b>Q8. When would you choose Selenium, and when Playwright?</b></summary>

| Need | Likely choice |
| --- | --- |
| Large existing Java and TestNG suite that works | Stay with Selenium |
| New web app, TypeScript team | Playwright |
| Auto-waiting, tracing and network stubbing built in | Playwright |
| Very wide browser and vendor grid support | Selenium |
| Real Safari on a Mac | Selenium (Playwright runs its own WebKit build) |
| Native desktop or mobile app | Neither alone: use a tool made for that platform |

Avoid saying one is simply "better". If asked to migrate, move one valuable flow first, measure its run time and failure rate, and stop adding new tests to the old suite.

</details>

<details>
<summary><b>Q9. How do you use an AI coding assistant to write tests without lowering quality?</b></summary>

- **Good uses:** a first draft of page objects, test data, repeated refactoring, explaining an unfamiliar failure.
- **Give it context:** the requirement, an example of your style, and the cases you want.
- **Review it like a new teammate's code.** Common faults: checks that can never fail, invented methods, fixed sleeps, only happy paths.
- **Prove the test can fail:** break the feature or change the expected value and watch it go red.
- **Protect data:** no customer data or secrets in prompts, and follow company rules.

Measure by useful things such as bugs found and upkeep time, not by the number of tests generated.

</details>

## 3. API, data and performance

<details>
<summary><b>Q10. How would you test an API that converts a document to PDF and takes up to two minutes?</b></summary>

A long job is usually **asynchronous**: `POST` returns `202` with a job ID, and the client polls or receives a webhook.

- **Start:** valid file, unsupported type, empty file, over the size limit, password-protected file.
- **Status:** moves only in allowed directions, for example queued, running, then done or failed. A finished job never goes back.
- **Result:** correct page count, text, fonts and links. The download link expires as documented.
- **Failure:** a clear error code, and no half-made file offered as a success.
- **Repeat:** sending the same request twice with the same idempotency key creates one job.
- **Security:** another user cannot read the job or file by guessing its ID.

In the test, poll with a deadline. Do not sleep for two minutes.

</details>

<details>
<summary><b>Q11. How do you test a webhook that tells a customer's system a document was signed?</b></summary>

- **Delivery:** the event arrives with the right ID, type and time.
- **Authenticity:** a valid signature is accepted, and a changed body is rejected.
- **Retries:** the receiver returns 500 or times out, and the sender tries again with growing gaps, then stops.
- **Duplicates:** retries can deliver the same event twice, so the receiver must ignore an event ID it has seen.
- **Order:** "completed" may arrive before "viewed".
- **Slow receiver:** one customer's slow server does not delay others.

Use a small stub server that records requests and can be told to fail. That makes each case repeatable.

</details>

<details>
<summary><b>Q12. SQL: find users who have more than one active subscription to the same product.</b></summary>

```sql
SELECT user_id, product_id, COUNT(*) AS active_count
FROM subscriptions
WHERE status = 'active'
GROUP BY user_id, product_id
HAVING COUNT(*) > 1;
```

`WHERE` filters rows before grouping. `HAVING` filters the groups.

Test data to prepare:

| Case | Expected |
| --- | --- |
| One active row | Not returned |
| Two active rows, same product | Returned with count 2 |
| Two active rows, different products | Not returned |
| One active and one cancelled | Not returned |
| Empty table | No rows |

Follow-up: prevent it with a rule in the database, such as a unique index on active rows where the database supports it, not only a check in the app.

</details>

<details>
<summary><b>Q13. A web editor feels slow after an hour of use. How do you investigate?</b></summary>

Slow over time suggests something is building up.

1. **Reproduce** with a script that repeats open, edit, undo and close, and record memory after each round.
2. **Compare heap snapshots** in Chrome DevTools. Look for objects that should have gone, such as closed documents or detached elements.
3. **Record a performance profile** early and late in the session. Look for long tasks and growing event listener counts.
4. **Check the GPU and network** too: textures not released, or a growing queue of autosaves.
5. **Protect it:** a nightly soak test that fails when memory after N rounds is above an agreed limit.

Page-load tools such as Lighthouse will not show this, because the problem appears long after load.

</details>

## 4. Coding with expected test cases

Solutions are in Java. Say your test cases out loud before you run the code.

<details>
<summary><b>Q14. Parse a print range such as "1-3,5" into page numbers for a document with a known page count.</b></summary>

Split on commas, then handle a single number or a range. A `TreeSet` removes duplicates and sorts.

```java
static List<Integer> pages(String input, int pageCount) {
    if (input == null || input.isBlank()) throw new IllegalArgumentException("empty range");
    TreeSet<Integer> out = new TreeSet<>();
    for (String part : input.split(",", -1)) {
        String p = part.trim();
        if (!p.matches("\\d{1,9}(\\s*-\\s*\\d{1,9})?")) throw new IllegalArgumentException("bad part: " + p);
        String[] ends = p.split("\\s*-\\s*");
        int from = Integer.parseInt(ends[0]);
        int to = ends.length == 2 ? Integer.parseInt(ends[1]) : from;
        if (from < 1 || to > pageCount || from > to) throw new IllegalArgumentException("out of range: " + p);
        for (int i = from; i <= to; i++) out.add(i);
    }
    return new ArrayList<>(out);
}
```

| Input (10 pages) | Expected |
| --- | --- |
| `1-3,5` | 1, 2, 3, 5 |
| `5,1-3,2` | 1, 2, 3, 5 |
| ` 2 - 4 ` | 2, 3, 4 |
| `10` | 10 |
| `0`, `11`, `3-1` | exception |
| `1,,2`, `a`, `-3`, empty | exception |

Ask whether `3-1` should be an error or mean "print backwards". Limiting the digits avoids integer overflow.

</details>

<details>
<summary><b>Q15. Compare two images of the same size and count the pixels that differ by more than a tolerance.</b></summary>

Each pixel is an `int` in `0xRRGGBB` form. A pixel differs if any channel differs by more than the tolerance.

```java
static int diffPixels(int[][] a, int[][] b, int tolerance) {
    if (a.length != b.length) throw new IllegalArgumentException("different height");
    int count = 0;
    for (int y = 0; y < a.length; y++) {
        if (a[y].length != b[y].length) throw new IllegalArgumentException("different width");
        for (int x = 0; x < a[y].length; x++) {
            for (int shift = 16; shift >= 0; shift -= 8) {
                int d = Math.abs(((a[y][x] >> shift) & 0xFF) - ((b[y][x] >> shift) & 0xFF));
                if (d > tolerance) { count++; break; }
            }
        }
    }
    return count;
}
```

Time O(width x height), space O(1).

| Case | Expected |
| --- | --- |
| Identical images | 0 |
| One channel differs by exactly the tolerance | 0 |
| One channel differs by tolerance + 1 | 1 |
| All three channels of one pixel differ | 1, not 3 |
| Tolerance 255 | 0 |
| Different sizes | exception |
| Empty images | 0 |

Good follow-up: an image moved by one pixel can fail badly although it looks the same, so pixel counting alone is not how people see.

</details>

<details>
<summary><b>Q16. Build an undo and redo history that remembers at most N steps.</b></summary>

Use two deques. A new action clears the redo side, and the oldest step is dropped at the limit.

```java
static class History<T> {
    private final Deque<T> undo = new ArrayDeque<>(), redo = new ArrayDeque<>();
    private final int limit;
    private T current;

    History(T start, int limit) {
        if (limit < 0) throw new IllegalArgumentException("limit");
        this.current = start;
        this.limit = limit;
    }
    void apply(T next) {
        undo.push(current);
        if (undo.size() > limit) undo.removeLast();
        current = next;
        redo.clear();
    }
    T undo() {
        if (!undo.isEmpty()) { redo.push(current); current = undo.pop(); }
        return current;
    }
    T redo() {
        if (!redo.isEmpty()) { undo.push(current); current = redo.pop(); }
        return current;
    }
}
```

Every operation is O(1). States must not be `null`, because `ArrayDeque` does not accept it.

| Steps (start A) | Expected |
| --- | --- |
| undo with no history | A |
| B, undo | A |
| B, undo, redo | B |
| B, undo, C, redo | C (the redo side was cleared) |
| limit 2: B, C, D, then undo three times | B (A was dropped) |
| limit 0: B, undo | B |

Mention memory: a real editor would store changes, not a full copy of the document each time.

</details>

<details>
<summary><b>Q17. Remove repeated values from a sorted linked list, then test it.</b></summary>

`Node` has an `int val` and a `Node next`. Compare each node with the next one and skip equals.

```java
static Node removeRepeats(Node head) {
    Node n = head;
    while (n != null && n.next != null) {
        if (n.val == n.next.val) n.next = n.next.next;
        else n = n.next;
    }
    return head;
}
```

Time O(n), space O(1).

| Input | Expected |
| --- | --- |
| empty | empty |
| 7 | 7 |
| 1, 1, 1 | 1 (do not move forward after a removal) |
| 1, 1, 2, 3, 3 | 1, 2, 3 |
| 1, 2, 3 | unchanged |

If the list is **not** sorted, use a `HashSet` of seen values: still O(n) time, but O(n) space.

</details>

<details>
<summary><b>Q18. Rotate an image, given as a rectangular grid, 90 degrees clockwise.</b></summary>

A pixel at row `r`, column `c` moves to row `c`, column `rows - 1 - r`.

```java
static int[][] rotate(int[][] g) {
    if (g.length == 0) return new int[0][0];
    int rows = g.length, cols = g[0].length;
    int[][] out = new int[cols][rows];
    for (int r = 0; r < rows; r++)
        for (int c = 0; c < cols; c++)
            out[c][rows - 1 - r] = g[r][c];
    return out;
}
```

Time and space O(rows x cols).

| Input | Expected |
| --- | --- |
| `[[1]]` | `[[1]]` |
| `[[1,2],[3,4]]` | `[[3,1],[4,2]]` |
| `[[1,2,3]]` | `[[1],[2],[3]]` |
| `[[1],[2]]` | `[[2,1]]` |
| empty | empty |

Property test: four rotations return the original. Use a grid that is not square, because square-only tests hide swapped rows and columns.

</details>

## 5. Test strategy scenarios on Adobe products

These are practice scenarios based on public product behaviour. They do not describe Adobe's internal test plans.

<details>
<summary><b>Q19. Photoshop: how would you test saving a very large layered file?</b></summary>

The main rule: **the user never loses the last good version.**

- **Correctness:** save, close, reopen, and compare layers, masks, text, colour profile and metadata.
- **Interruptions:** crash, power loss or a removed drive halfway. The old file must still open.
- **Space:** full disk, or no space for temporary files.
- **Location:** local, network, external and cloud-synced folders, read-only files, long paths and non-English names.
- **Limits:** just under and over format limits, with a clear message.
- **While saving:** the user keeps editing. Is the saved file one consistent moment?
- **Speed:** time and memory against the last version for a fixed set of files.

Automate round trips with a file library, and inject failures at different points of the save.

</details>

<details>
<summary><b>Q20. Acrobat: how do you test that a PDF looks right and is still usable by everyone?</b></summary>

- **Looks right:** render pages to images and compare with references. Include missing fonts, right-to-left text, large pages, transparency and forms.
- **Works:** links, bookmarks, form fields, search, copy and paste in the right order.
- **Accessible:** tags, reading order, alternative text, keyboard use, and a check with a real screen reader. An automated checker finds only part of the problems.
- **Safe:** damaged or hostile files fail cleanly. Fuzz the parser in a sandbox.
- **Redaction:** removed text must be gone from the file itself, including copy, search and metadata, not only covered by a black box.

Redaction is a strong example to raise, because a visual check alone passes while private data still leaks.

</details>

<details>
<summary><b>Q21. Acrobat Sign: two people must sign in order. What would you test?</b></summary>

- **Order:** the second person cannot sign before the first, even with a direct link.
- **States:** sent, viewed, signed, declined, expired, cancelled. Test allowed moves and, as important, the forbidden ones.
- **Identity:** a forwarded link, a wrong access code, an expired session.
- **Integrity:** any change after signing is detected, and the audit record shows who, what and when.
- **At the same time:** the sender cancels while the signer clicks "Sign". One clear result, the same for both.
- **Time:** expiry at midnight in which time zone? Reminders stop after completion.
- **Devices:** a signature drawn on a phone appears correctly on desktop.

A state transition table is the best technique here. Test most of it through the API and keep one full UI journey.

</details>

<details>
<summary><b>Q22. Firefly: how do you test a text-to-image feature when every result is different?</b></summary>

Split the predictable part from the generated part.

- **Around the model (exact checks):** prompt limits, image size and count, credits charged once, cancel, retry, history and download. Use a stubbed model so these tests are fast and stable.
- **The output (measured checks):** score a fixed prompt set for match to the prompt, visible defects and variety, then compare with the current version.
- **Safety:** disallowed prompts are refused, including other languages, misspellings and instructions hidden in an uploaded image.
- **Fairness:** neutral prompts about people do not always give one type of person.
- **Failure:** on a timeout, the user gets a clear message and is not charged.

Use people to review a sample, and set the release threshold before looking at the scores. If a fixed seed is available, it helps with debugging, but do not expect the same pixels after a model change.

</details>

<details>
<summary><b>Q23. Adobe Express: two people edit the same design at the same moment. What can go wrong?</b></summary>

- Both move the same item: everyone must finish with the **same** result.
- One deletes an item while the other edits its text.
- Undo should reverse **my** last action, not my colleague's.
- One person goes offline, makes ten edits and returns.
- Permission changes from "edit" to "view" during a session.
- A slow connection delivers changes late or in a different order.

Approach: drive two browser contexts in one test for a few key journeys. Below that, test the merge logic with many random sequences of edits, deliver them in different orders, and assert that all copies end up equal. Log the random seed so failures can be replayed.

</details>

<details>
<summary><b>Q24. Creative Cloud: a user's plan ends while they are offline. How do you test access?</b></summary>

First get the rule from the product owner: is there a grace period, how long, and what stays available?

- **Boundaries:** one minute before and after expiry, and before and after the grace period.
- **Clock changes:** moving the computer clock back must not extend access.
- **Back online:** status updates without a reinstall, and a renewed plan works soon after.
- **User's work:** they can still reach their own files, as the policy says.
- **Payment edge cases:** failed card then success, refund, plan change, the same account on too many devices.
- **Messages:** clear, correct in each language, and not shown to paying users.

Two kinds of error matter: letting in someone who should not be, and **blocking a paying customer**. Measure both. Use a controllable clock in tests, not real waiting.

</details>

<details>
<summary><b>Q25. Experience Cloud: analytics numbers differ from the customer's own sales system. How do you test the pipeline?</b></summary>

1. **Agree definitions:** time zone, currency, what counts as an order, refunds, bots.
2. **Trace one known order** from the browser event to the final report and find where it changes.
3. **Inject a known set:** send exactly 1,000 marked events, including duplicates and late ones, and compare with the expected totals.
4. **Reconcile at each stage:** count in, count out, count rejected. The numbers must add up.
5. **Check normal causes:** consent refused, ad blockers, page closed before the event was sent. Some gap is expected, so agree an acceptable size.

Keep the known set as a daily automated check. Also test that one customer can never see another customer's data.

</details>

## 6. Behavioral questions tied to Adobe values

Use your own true examples. Keep to situation, task, action and result, and add what you learned.

<details>
<summary><b>Q26. Create the future: tell me about something you improved that nobody asked you to.</b></summary>

**What they look for:** you notice a customer's or teammate's problem and try something new.

**Structure:**

- The problem, and how you noticed it.
- The small experiment you ran first, and why it was cheap to try.
- The result, with a number if you have a real one.
- What did not work, and what you changed.

**If you are early in your career:** a script that saved your team 20 minutes a day is a good story when it is true.

</details>

<details>
<summary><b>Q27. Own the outcome, be genuine: you find a serious bug the night before a release. What do you do?</b></summary>

**What they look for:** you care about the result for customers, not only about reporting a ticket, and you speak honestly under pressure.

**Structure:**

- Confirm it quickly: steps, who is affected, is there a workaround.
- Tell the right people at once, in plain words, without blame.
- Offer choices: fix and retest, switch the feature off, or delay.
- Support the decision and watch the release closely.
- Afterwards, find why it was caught so late and fix that.

**Avoid:** "I blocked the release" as the hero ending. The interesting part is how you helped the team decide.

</details>

<details>
<summary><b>Q28. Raise the bar: describe a time you were not satisfied with your own testing.</b></summary>

**What they look for:** honesty about what is not going well, and steady improvement.

**Structure:**

- What you had done, and the sign that it was not good enough: an escaped bug, a flaky suite, slow feedback.
- Your own part in it, said plainly.
- The change you made, and how you checked that it helped.
- How you shared it, so the whole team improved.

**Avoid:** a hidden boast such as "I test too carefully".

</details>

## Sources

Pages opened while preparing this file (20 December 2026). The questions and answers are original.

1. [Adobe Careers: Interviewing at Adobe](https://www.adobe.com/careers/interviewing-at-adobe)
2. [Adobe Careers: AI and your hiring experience](https://careers.adobe.com/us/en/ai-and-your-hiring-experience)
3. [Adobe Blog: Evolving Adobe's values and culture](https://blog.adobe.com/en/publish/2023/03/07/evolving-adobes-values-culture)
4. [AnitaB.org job board: Software Development Engineer in Test, Adobe, San Jose](https://jobs.anitab.org/companies/adobe-software-2/jobs/50838603-software-development-engineer-in-test) (posted May 2025)
5. [AnitaB.org job board: Lead Software Quality Engineer (SDET - Automation), Adobe, Bengaluru](https://jobs.anitab.org/companies/adobe-software-2/jobs/58492780-lead-software-quality-engineer-sdet-automation) (posted September 2025)
6. [Glassdoor: Adobe Quality Engineer interview reports](https://www.glassdoor.co.in/Interview/Adobe-Interview-E1090-RVW339453.htm) (self-reported by candidates)
7. [Glassdoor: Adobe Software QA Engineer interview reports](https://www.glassdoor.co.uk/Interview/Adobe-Software-QA-Engineer-Interview-Questions-EI_IE1090.0,5_KO6,26.htm) (self-reported by candidates)
8. [Playwright docs: Visual comparisons](https://playwright.dev/docs/test-snapshots)

*This is an independent study guide, not affiliated with Adobe.*

[Back to the main questionnaire](../README.md)
