# Google QA Automation / SDET Interview Questionnaire

28 original practice questions with model answers for Test Engineer (TE) and test-focused Software Engineer roles at Google, including teams in Bengaluru and Hyderabad.

**As of 15 December 2026.** Interview formats change by team, level and region, so confirm details with your recruiter.

**How to use:** answer each question out loud first, then click it to reveal the model answer.

## What to expect at Google

- **Role titles:** "SDET" is rarely the title here. Look for **Test Engineer** (often with a team name such as YouTube, Google Cloud or Platforms and Devices) and **Software Engineer, Engineering Productivity**. Older material also mentions "Software Engineer in Test (SET)" and "Software Engineer, Tools and Infrastructure".
- **What the job looks like:** Google's Test Engineer postings say the role is not manual testing. You write automation, and you build tools so that developers can test their own code. Bengaluru postings have asked for Python, Java or C++, plus WebDriver, Espresso and EarlGrey on YouTube, or AI/ML-assisted test automation and triage on Pixel.
- **Typical engineering loop:** recruiter call → technical phone screen (coding) → roughly 4-6 interviews → hiring committee review → team matching. Published guides mostly describe the software engineer loop. For test roles, also prepare for "how would you test X" and automation design questions.
- **Hiring committee:** people who did not interview you review the written feedback. Think out loud, so your reasoning ends up in the interviewer's notes.
- **Structured interviews:** Google says it asks candidates for a role the same questions and scores them on a shared rubric covering role-related knowledge, problem solving and leadership. "Googleyness" (comfort with ambiguity, humility, collaboration) is the informal name for the behavioral side.
- **New in 2026:** Google was reported to be piloting a "code comprehension" round where candidates read, debug and optimize existing code with Gemini. The report covered junior and mid-level software engineering roles in select US areas, so do not assume it applies to test roles or to India. Ask your recruiter.
- **What they emphasise:** clean code, small fast tests over big UI suites, flakiness control, and testing for a global user base.

## Contents

- [1. Testing fundamentals](#1-testing-fundamentals)
- [2. Automation and frameworks](#2-automation-and-frameworks)
- [3. API and performance testing](#3-api-and-performance-testing)
- [4. Coding (with expected test cases)](#4-coding-with-expected-test-cases)
- [5. Test strategy scenarios on Google products](#5-test-strategy-scenarios-on-google-products)
- [6. Behavioral: Googleyness and leadership](#6-behavioral-googleyness-and-leadership)
- [Sources](#sources)

## 1. Testing fundamentals

<details>
<summary><b>Q1. Google classifies tests as small, medium and large. What do those sizes mean, and how do they differ from unit, integration and end-to-end?</b></summary>

**Size** is about the resources a test may use:

| Size | Runs in | Not allowed |
|---|---|---|
| Small | One process | Network, disk, sleep, other blocking calls |
| Medium | One machine | Network calls beyond localhost |
| Large | Can span machines | Few limits, so slowest and least predictable |

**Scope** (unit, integration, end-to-end) is about how much code the test is validating. The two usually move together but are separate: a test of one DAO method against a local database is narrow in scope but medium in size.

Why it matters: size can be enforced by tooling. If a "small" test tries to open a socket, it can simply fail, which keeps the fast suite fast and deterministic.
</details>

<details>
<summary><b>Q2. What is the "Beyoncé Rule", and how would you apply it on a team with very few tests?</b></summary>

It is Google's shorthand for: if you care about a behavior, put a test on it. If an infrastructure change breaks your product and no CI test caught it, the missing test is your gap, not only their mistake.

On a team with few tests:
1. List the behaviors users or other teams depend on, starting with login, payment and data saving.
2. Add a regression test with every bug fix from today.
3. Require tests for new or changed code, rather than stopping work to backfill everything.
4. Track escaped defects to show which area needs tests next.
</details>

<details>
<summary><b>Q3. A team has 90% code coverage but bugs still reach production. How is that possible, and what would you do?</b></summary>

Coverage shows which lines ran, not whether anything checked the result. Common causes: weak or missing assertions, missing inputs and error paths, over-mocked dependencies, and integration or configuration faults that unit tests cannot see.

What I would do:
- Group recent escaped bugs by cause and by the cheapest test that would have caught each one.
- Run mutation testing on the critical modules: if a changed operator does not fail a test, the assertions are weak.
- Add medium-size tests where the escapes came from interactions.
- Use coverage to find untested code, not as a target. Targets invite tests written only to raise the number.
</details>

<details>
<summary><b>Q4. How would you test a search box if you were given no requirements?</b></summary>

Start with clarifying questions: who uses it, on which platforms, what is searched, and what "good" means (relevance, speed). Then organise ideas instead of listing randomly:

- **Function:** exact, partial, no-result and misspelled queries; filters; pagination.
- **Input:** empty, spaces only, very long text, emoji, Hindi and other scripts, right-to-left text, mixed scripts.
- **Security:** script injection, query injection, data the user is not allowed to see.
- **Performance:** response time under load, slow network, fast typing that cancels older requests.
- **Usability and accessibility:** keyboard use, screen reader labels, focus order.

Finish by prioritising: "With one hour, I would cover the common query path, empty and no-result states, and injection first." The prioritisation is usually the strongest part of the answer.
</details>

## 2. Automation and frameworks

<details>
<summary><b>Q5. Your team has 2,000 end-to-end tests and 300 unit tests. How do you fix this "ice cream cone"?</b></summary>

Google's published guidance is a mix of roughly 80% narrow, 15% medium and 5% broad tests. Do not delete the big tests on day one:

1. Measure runtime, flake rate and real bugs caught for each end-to-end test.
2. Keep the few that protect critical user journeys.
3. For the rest, ask "what is this really checking?" Validation rules move to unit tests, service contracts to API tests.
4. Write the smaller test first, prove it fails on the same fault, then remove the large one.
5. Fix testability problems, such as logic buried in the UI layer, with developers.
6. Report time saved and escaped defects so the team trusts the change.
</details>

<details>
<summary><b>Q6. A test passes 97% of the time. Walk me through what you do.</b></summary>

First, quantify it: rerun it many times on the same commit to confirm it is flaky rather than broken by a change.

Then isolate the cause:
- Fails only in the full suite → shared state or test order.
- Fails only under load → timing, fixed sleeps, race conditions.
- Fails at certain times → clock, timezone, expired data.
- Fails on one machine type → environment or resources.

Fix the root cause: wait on conditions, create unique data per test, inject a fake clock, replace external calls. While fixing, move it out of the blocking suite with an owner and a deadline.

Do not assume the test is at fault. A Google Testing Blog footnote noted that when one team traced a newly flaky test to a code change, about one time in six the cause was a real production bug. Also, 3% flakiness is worse than it sounds: 50 such tests would let a clean build pass only about 22% of the time (0.97^50).
</details>

<details>
<summary><b>Q7. Design an automation framework for an app on web, Android and iOS.</b></summary>

- **Test layer:** readable tests written around user journeys, with no locators.
- **Domain layer:** actions such as `playVideo()` or `addToPlaylist()`, shared as an interface.
- **Platform layer:** Playwright or WebDriver for web, Espresso for Android, EarlGrey or XCUITest for iOS.
- **Data layer:** accounts and content created through APIs, unique per test.
- **Infrastructure:** parallel shards, device farm, screenshots, video and logs on failure.
- **Reporting:** pass rate, flake rate, duration and owner for each test.

State the trade-off: native tools are faster and more stable but mean separate code per platform, while one cross-platform tool shares code but is usually slower. My choice would be to put most checks at API and component level and keep a thin set of UI journeys per platform.
</details>

<details>
<summary><b>Q8. A developer submits a change in a huge shared codebase. How do you decide which tests to run before merge and after?</b></summary>

Use the build dependency graph to select only the tests that could be affected by the changed files.

- **Before merge:** affected small tests and fast medium tests. Target a few minutes and near-zero flakiness, because this blocks people.
- **After merge:** the wider affected set, including large tests, batched over several commits.
- **Before release:** full critical journeys, performance and compatibility checks.

If a post-merge batch fails, bisect the commits to find the culprit and roll it back first, then debug. For a low-level library that affects almost everything, run a prioritised sample before merge and the rest afterwards.
</details>

<details>
<summary><b>Q9. When would you use a real dependency, a fake, a stub or a mock?</b></summary>

- **Real:** preferred when it is fast, deterministic and easy to set up.
- **Fake:** a lightweight working version, such as an in-memory database. Good for services many teams use, ideally maintained by the service owner and tested against the same contract as the real one.
- **Stub:** returns fixed answers. Useful for forcing rare states such as a timeout or HTTP 500.
- **Mock with interaction checks:** use when the call itself is the outcome, such as "send exactly one email".

Over-mocking gives tests that repeat the implementation. They break on harmless refactors and still pass when the real service changes.
</details>

## 3. API and performance testing

<details>
<summary><b>Q10. What would you test in a "share file" API for a product like Google Drive?</b></summary>

- **Happy path:** share as viewer, commenter and editor; response and stored permission both match.
- **Permission matrix:** every role trying every action, including a viewer trying to share onwards. Check the denied cases as carefully as the allowed ones.
- **Validation:** invalid email, unknown file ID, sharing with yourself, duplicate share.
- **Inheritance:** file inside a shared folder; access removed from the folder.
- **Revocation:** access stops on already open sessions and old links within the agreed time.
- **Idempotency and concurrency:** the same request retried; two owners editing permissions together.
- **Information leaks:** error messages should not reveal that a private file exists.
- **Limits:** maximum collaborators, rate limiting.
</details>

<details>
<summary><b>Q11. How would you test that a search endpoint meets a 200 ms p95 latency target?</b></summary>

1. Clarify the target: measured at server or client, for which region, at what request rate?
2. Build a realistic workload: a mix of popular (cached) and rare (uncached) queries, short and long, in several languages. Repeating one query only tests the cache.
3. Warm up, ramp to expected peak, hold, then go beyond peak to find the breaking point.
4. Use an open workload model that sends requests at a fixed rate. If the tool waits for each slow response before sending the next, it hides the latency.
5. Report p50, p95, p99 and error rate. Never report only the average.
6. Compare against the previous build in the same environment, and alert on a relative regression in CI.
</details>

<details>
<summary><b>Q12. A service rewrite must behave exactly like the old one. How do you test it?</b></summary>

Use A/B diff testing: send the same requests to both versions and compare the responses.

- Take sampled, privacy-scrubbed traffic, plus handmade edge cases that rarely occur in production.
- Normalise expected noise: timestamps, request IDs, unordered lists.
- Run old against old first. Any differences there are the noise baseline.
- Group the differences by cause so that people review a few categories, not thousands of rows.
- Never replay writes against production. Use isolated storage and compare the final state.

Limit to mention: a diff shows that behavior changed, not which version is right. Old bugs need a deliberate keep-or-fix decision.
</details>

<details>
<summary><b>Q13. How do you keep verifying quality after release?</b></summary>

- **Canary:** release to a small share of traffic and compare error rate, latency and key user metrics with a baseline running the old version at the same time.
- **Feature flags:** separate deployment from launch and allow a fast switch-off. Test both flag states.
- **Probers:** small, mostly read-only checks running continuously against production.
- **Monitoring:** alerts on symptoms users feel, with a runbook.
- **Rollback:** rehearsed, including data format compatibility with the older version.

Then close the loop: each production issue becomes a test at the smallest level that can catch it.
</details>

## 4. Coding (with expected test cases)

Practise these in a plain document without autocomplete. State the complexity, then offer test cases before you are asked.

<details>
<summary><b>Q14. You have CI results as (testName, commitId, passed). Return the tests that are flaky, meaning they both passed and failed on the same commit.</b></summary>

```java
record Run(String test, String commit, boolean passed) {}

static Set<String> flakyTests(List<Run> runs) {
    Map<List<String>, Boolean> firstResult = new HashMap<>();
    Set<String> flaky = new TreeSet<>();
    for (Run r : runs) {
        Boolean first = firstResult.putIfAbsent(List.of(r.test(), r.commit()), r.passed());
        if (first != null && first != r.passed()) {
            flaky.add(r.test());
        }
    }
    return flaky;
}
```

Time: O(n) map work, plus sorting cost for the flaky names. Space: O(n). Using a `List` as the key avoids the collisions you can get by joining strings.

**Test cases:** empty input; always passing; always failing (broken, not flaky); pass then fail on the same commit (flaky); pass on commit A and fail on commit B (a regression, not flaky); same commit with two different tests; one test flaky on two commits is reported once.
</details>

<details>
<summary><b>Q15. Given a list of meetings as [start, end), find the minimum number of rooms needed.</b></summary>

```java
static int minRooms(int[][] meetings) {
    int[][] sorted = meetings.clone();
    Arrays.sort(sorted, Comparator.comparingInt(m -> m[0]));
    PriorityQueue<Integer> endTimes = new PriorityQueue<>();
    for (int[] m : sorted) {
        if (!endTimes.isEmpty() && endTimes.peek() <= m[0]) {
            endTimes.poll();          // reuse the room that frees up first
        }
        endTimes.add(m[1]);
    }
    return endTimes.size();
}
```

Time: O(n log n). Space: O(n).

**Test cases:** no meetings → 0; one → 1; `[9,10),[10,11)` → 1 (the boundary case, clarify it first); `[9,12),[10,11),[10,13)` → 3; identical meetings; unsorted input; one long meeting covering many short ones. Ask how zero-length or reversed meetings should be handled.
</details>

<details>
<summary><b>Q16. Find the shortest path length on a grid from top-left to bottom-right, where 1 is a blocked road. Return -1 if there is no route.</b></summary>

Every move costs the same, so use BFS. With different road costs, switch to Dijkstra.

```java
static int shortestPath(int[][] grid) {
    int rows = grid.length;
    if (rows == 0 || grid[0].length == 0) return -1;
    int cols = grid[0].length;
    if (grid[0][0] == 1 || grid[rows - 1][cols - 1] == 1) return -1;

    int[][] moves = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};
    boolean[][] seen = new boolean[rows][cols];
    Deque<int[]> queue = new ArrayDeque<>();
    queue.add(new int[]{0, 0, 0});    // row, col, steps
    seen[0][0] = true;

    while (!queue.isEmpty()) {
        int[] cur = queue.poll();
        if (cur[0] == rows - 1 && cur[1] == cols - 1) return cur[2];
        for (int[] mv : moves) {
            int r = cur[0] + mv[0], c = cur[1] + mv[1];
            if (r >= 0 && r < rows && c >= 0 && c < cols && !seen[r][c] && grid[r][c] == 0) {
                seen[r][c] = true;
                queue.add(new int[]{r, c, cur[2] + 1});
            }
        }
    }
    return -1;
}
```

Time and space: O(rows × cols).

**Test cases:** empty grid; 1×1 open → 0; 1×1 blocked → -1; start or end blocked; no route; single row; a route that must go up or left; two routes of different length; a large open grid for performance.
</details>

<details>
<summary><b>Q17. Build an autocomplete: given past queries with counts, return the top 3 suggestions for a prefix.</b></summary>

```java
static List<String> suggest(Map<String, Integer> counts, String prefix) {
    return counts.entrySet().stream()
        .filter(e -> e.getKey().startsWith(prefix))
        .sorted(Map.Entry.<String, Integer>comparingByValue().reversed()
            .thenComparing(Map.Entry.comparingByKey()))
        .limit(3)
        .map(Map.Entry::getKey)
        .toList();
}
```

This is the simple version: O(n) to scan plus sorting the matches. Say so, then improve it: a trie whose nodes each store their top 3 makes a lookup O(length of prefix), at the cost of more memory and costlier updates.

**Test cases:** no match → empty list; fewer than 3 matches; equal counts fall back to alphabetical order; empty prefix returns the overall top 3; prefix equal to a full query; upper and lower case (clarify); non-English text; a very popular query that does not match must not appear.
</details>

<details>
<summary><b>Q18. This helper is meant to return the last N log lines. Review it and find the bugs: <code>return lines.subList(lines.size() - n, lines.size() - 1);</code></b></summary>

Code reading matters as much as writing. Problems:

1. `subList` excludes the end index, so `size() - 1` drops the newest line.
2. If `n` is larger than the list, the start index is negative and it throws.
3. A negative `n` is not handled.
4. `subList` returns a view, so later changes to `lines` affect or break the result.

```java
static List<String> lastLines(List<String> lines, int n) {
    if (n < 0) throw new IllegalArgumentException("n must be >= 0");
    int from = Math.max(0, lines.size() - n);
    return List.copyOf(lines.subList(from, lines.size()));
}
```

**Test cases:** n = 0; n = 1 (catches the first bug at once); n equal to the size; n larger than the size; empty list; negative n; changing the original list afterwards.
</details>

## 5. Test strategy scenarios on Google products

<details>
<summary><b>Q19. How would you test directions in Google Maps?</b></summary>

Clarify scope first: driving only, or also two-wheeler, transit and walking? Then cover:

- **Route correctness:** one-way roads, turn restrictions, closures, tolls and ferries. There is rarely one right answer, so assert properties: the route is connected, legal, and not much longer than a trusted reference.
- **ETA quality:** compare predicted with actual travel time on past trips, by city and hour.
- **Live behavior:** a missed turn triggers rerouting; GPS drift, tunnels, parallel service roads.
- **Connectivity:** offline maps, network lost midway.
- **Device:** battery use, background mode, voice guidance during a call.
- **Locale:** units, road names in local scripts, disputed place names.

Automate with simulated GPS traces, and use field testing for what simulation misses. Safety-related faults, such as routing into a closed road, get top priority.
</details>

<details>
<summary><b>Q20. Design a test strategy for YouTube video upload and playback.</b></summary>

- **Upload:** formats, very large files, pause and resume, network change from Wi-Fi to mobile, duplicate upload, corrupt file.
- **Processing:** each resolution is produced, audio stays in sync, captions attach, status is accurate when one step fails.
- **Playback:** start time, rebuffering, quality switching on poor networks, seek, background play, resume on another device.
- **Rules:** private and unlisted videos, age and region limits, removed videos.
- **Scale:** a new video that suddenly becomes popular.

Put most checks at API level for the processing pipeline, use a small device matrix chosen from usage data, and track start time and rebuffer rate during a staged rollout.
</details>

<details>
<summary><b>Q21. How would you test Gmail's "Undo send"?</b></summary>

- **Core:** undo inside the window returns the draft intact, with recipients, attachments and formatting. After the window, the mail is sent exactly once.
- **Boundary:** clicking undo in the final instant must give one clear result, never "undone" on screen but delivered anyway.
- **Interruptions:** closing the tab, losing the network, or logging out during the window.
- **Multiple clients:** send on the phone and check the state on the web.
- **Several mails:** two quick sends, undo only the first.
- **Accessibility:** the message is announced and can be reached by keyboard in time.

For automation, inject a fake clock to test the window at unit level instead of sleeping, then keep one end-to-end test with a real recipient mailbox.
</details>

<details>
<summary><b>Q22. How would you test a Gemini-style AI assistant when the same prompt gives different answers?</b></summary>

Exact-match assertions do not work, so layer the checks:

- **Deterministic parts:** login, history, streaming, file upload, limits and error handling are tested normally.
- **Property checks:** valid JSON when asked, correct language, cited links resolve, length limits respected.
- **Evaluation sets:** fixed prompts scored with a rubric on accuracy, helpfulness and grounding. Run each prompt several times and compare the score distribution with the last version.
- **Automated graders:** useful for scale, but calibrate them regularly against human ratings.
- **Safety:** prompt injection, harmful requests, personal data leaks, uneven quality between languages.
- **Release gate:** no drop beyond an agreed threshold on any key slice, not only on the average.
</details>

<details>
<summary><b>Q23. A Pixel software update is going out to phones already in users' hands. What is your test strategy?</b></summary>

- **Update itself:** from several older versions, low battery, low storage, interrupted download, reboot midway, fallback if boot fails.
- **User data:** photos, messages, accounts and settings survive.
- **Core functions:** calls, emergency calling, camera, Wi-Fi, Bluetooth, fingerprint.
- **Performance and power:** compare battery drain, startup time and heat with the previous build, using repeated runs because single runs are noisy.
- **Compatibility:** popular apps, carriers, accessories.
- **Rollout:** internal users, then beta, then a small percentage, with halt criteria agreed before launch.

The key risk is that a bad update can make a phone unusable, so update and recovery paths deserve more effort than cosmetic changes.
</details>

## 6. Behavioral: Googleyness and leadership

Use STAR (Situation, Task, Action, Result) with your own real examples. The notes below describe what a strong answer contains. If you are early in your career, a small, honest example beats an inflated one.

<details>
<summary><b>Q24. (Focus on the user) Tell me about a time you raised a quality issue that met the spec but was bad for users.</b></summary>

Show how you noticed it (using the product like a customer, support tickets, accessibility checks), the evidence you brought, and how you proposed a realistic fix rather than only objecting. End with the effect on users. If the team decided not to fix it, explain how you handled that.
</details>

<details>
<summary><b>Q25. (Comfort with ambiguity) Describe a time you had to test something with unclear or changing requirements.</b></summary>

Strong answers show structure: the questions you asked, the assumptions you wrote down and shared, the risk you covered first, and how you adjusted when things changed. Avoid making the story about blaming the product team.
</details>

<details>
<summary><b>Q26. (Emergent leadership) Tell me about improving something without having the authority to demand it.</b></summary>

Good QA examples: introducing a bug report template, cleaning up a flaky suite, adding a smoke test to CI. Explain how you persuaded people, such as a small pilot, data, or making adoption easy, and who else contributed. Google's idea of leadership includes stepping back when someone else is better placed to lead.
</details>

<details>
<summary><b>Q27. (Intellectual humility) Tell me about a time you were wrong about a bug or a testing decision.</b></summary>

Choose a real mistake: a missed defect, a wrong root cause, a test approach that did not work. State what you believed, what evidence changed your mind, how quickly you told others, and the specific habit or check you changed afterwards. "I work too hard" style answers fail this question.
</details>

<details>
<summary><b>Q28. (Great just isn't good enough) How have you made a process that already worked clearly better?</b></summary>

Give the starting point with a number, why you thought it could improve, what you tried (including what failed), and the measured result, such as suite time, reproduction rate or review turnaround. Finish with what you would improve next.
</details>

## Sources

- [Test Engineer, System Test Team, Bengaluru (Google posting on AnitaB.org)](https://jobs.anitab.org/companies/google-24698/jobs/60703644-test-engineer-system-test-team)
- [Test Engineer, YouTube, Bengaluru (Google posting on The Muse)](https://themuse.com/jobs/google/test-engineer-youtube-23f8df)
- [A guide to structured interviewing (Google re:Work)](https://rework.withgoogle.com/intl/en/guides/a-guide-to-structured-interviewing-for-better-hiring-practices)
- [Google's interview process (interviewing.io)](https://interviewing.io/guides/hiring-process/google)
- [Google to let candidates use AI in interviews (Yahoo Finance)](https://finance.yahoo.com/sectors/technology/articles/asking-kid-math-test-without-151500986.html)
- [Ten things we know to be true (Google)](https://about.google/philosophy)
- [Testing Overview, Software Engineering at Google](https://abseil.io/resources/swe-book/html/ch11.html)
- [Larger Testing, Software Engineering at Google](https://abseil.io/resources/swe-book/html/ch14.html)
- [Test Sizes (Google Testing Blog)](https://testing.googleblog.com/2010/12/test-sizes.html?m=1)
- [Where do our flaky tests come from? (Google Testing Blog)](https://testing.googleblog.com/2017/04/where-do-our-flaky-tests-come-from.html)

_All questions and answers above are original practice material, not leaked or copied interview questions. This is an independent study guide, not affiliated with Google._

⬅️ [Back to the main FAANG QA Automation questionnaire](../README.md)
