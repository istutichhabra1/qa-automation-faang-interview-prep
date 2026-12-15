# Meta QA Automation / SDET Interview Questionnaire

28 original practice questions with model answers for QA Engineer, QA Engineering Lead and test-focused Software Engineer roles at Meta (Facebook, Instagram, WhatsApp, Messenger, Threads and Reality Labs).

**As of 15 December 2026.** Interview formats change by team, level and region, so confirm details with your recruiter.

**How to use:** answer each question out loud first, then click it to reveal the model answer.

## What to expect at Meta

- **Role titles:** "SDET" appears only sometimes. Also search for **QA Engineer**, **QA Engineering Lead** and **Software Engineer, Test** (for example "Software Engineer, Test & Privacy").
- **Seniority:** many QA postings are for experienced people. A Bengaluru "QA Engineering Lead - Enterprise Products" posting asked for 6+ years, plus test automation for both mobile and web. It may no longer be open, so check Meta Careers for current roles.
- **What the job looks like:** postings talk about building test strategy, setting quality metrics, working with infrastructure teams on automation, and sometimes guiding vendor testers. Several ask for coding in Python, PHP, Java or C/C++.
- **Interview loop:** Meta's software engineer loop is the well-documented one: recruiter call → 45-minute technical screen with two coding problems → onsite with coding, design and behavioral rounds → team matching before the offer. Public information on QA loops is thin. One prep guide describes a recruiter screen, a test automation screen, then rounds on automation coding, test strategy, system-level quality and behavioral, but it does not name its sources.
- **No "Run" button:** guides say the classic coding screen uses an editor with code execution turned off. Practise tracing your code by hand.
- **AI-enabled coding round:** piloted since October 2025 for software engineers. It is about 60 minutes in a multi-file project with a terminal, unit tests and an AI assistant, and moves from fixing bugs to adding features. Ask your recruiter whether it applies to your role.
- **What they emphasise:** speed with safety. Meta's engineering blog covers machine-learned test selection, flakiness scoring and AI-generated tests that try to catch a bug before the change lands.

## Contents

- [1. Testing fundamentals](#1-testing-fundamentals)
- [2. Automation and frameworks](#2-automation-and-frameworks)
- [3. API and performance testing](#3-api-and-performance-testing)
- [4. Coding (with expected test cases)](#4-coding-with-expected-test-cases)
- [5. Test strategy scenarios on Meta products](#5-test-strategy-scenarios-on-meta-products)
- [6. Behavioral: Meta's values](#6-behavioral-metas-values)
- [Sources](#sources)

## 1. Testing fundamentals

<details>
<summary><b>Q1. A team ships many times a day. How do you keep quality high without becoming the bottleneck?</b></summary>

Move checks to where they are cheapest, and limit the damage when something slips through:

- **Before merge:** static analysis, unit tests and the tests most relevant to the change, finished in minutes.
- **After merge:** broader integration and end-to-end runs, with a fast way to find and revert the bad change.
- **At release:** feature flags, staff-only use first, then a small percentage of users.
- **In production:** alerts on user-facing metrics and a rehearsed switch-off.

QA's role shifts from approving each release to building the safety net and deciding where deep exploratory testing is worth it. Payments, privacy and login still deserve a slower path.
</details>

<details>
<summary><b>Q2. What is mutation testing, and what does it tell you that coverage does not?</b></summary>

Mutation testing makes small deliberate faults (mutants) in the code, such as changing `>` to `>=`, and reruns the tests. If a test fails, the mutant is "killed". If all pass, it "survived", which points to a missing or weak check.

Coverage says a line ran. Mutation testing says whether anything would notice if that line were wrong.

The drawbacks are the cost of many runs and **equivalent mutants**, which change the code but not its behavior, so no test can kill them. Meta's ACH tool narrows this down: an engineer describes a worrying fault in plain text, an LLM creates realistic mutants for it, and the tool generates tests that catch them.
</details>

<details>
<summary><b>Q3. How do you decide whether a bug should block a release?</b></summary>

Ask five things: who is affected and how many, how bad it is (privacy, money, safety, data loss), whether there is a workaround, whether we can switch the feature off remotely, and whether it is new or already live.

- Wrong audience can see a private post, even for 0.1% of users → block.
- Misaligned icon on one old device → ship and log it.
- Crash in a feature behind a flag → ship with the flag off.

State the recommendation, the evidence and the risk of waiting. At a company with billions of users, also convert percentages into people: 0.1% of one billion is one million.
</details>

<details>
<summary><b>Q4. How would you test a "Like" button?</b></summary>

It looks trivial, which is the point of the question. Clarify the platform and the surfaces first, then group your ideas:

- **Function:** like, unlike, change reaction, count updates, the author is notified once.
- **State:** still liked after refresh, on another device, and in every place the post appears.
- **Speed and repetition:** double tap, rapid toggling; the last action wins.
- **Network:** tap offline, then reconnect. The optimistic update is kept or rolled back clearly.
- **Permissions:** post deleted, user blocked, or audience changed while the post is on screen.
- **Scale:** a celebrity post receiving thousands of likes per second; counts may lag but must settle correctly.
- **Accessibility:** label, state announced, not shown by color alone.

Finish with priorities: state correctness and permissions first.
</details>

## 2. Automation and frameworks

<details>
<summary><b>Q5. Running every test on every change is too expensive. How would you choose which tests to run?</b></summary>

Build it up in steps:

1. **Dependency-based:** run the tests that depend on the changed files. Safe and simple, but a change to a core library selects nearly everything.
2. **History-based:** rank tests by how often they failed for similar files, plus recency and runtime.
3. **Learned model:** predict the chance that each test fails for this change, and run those above a threshold.

Meta reported that its learned approach ran about a third of the dependent tests while catching over 99.9% of regressions before they were visible to other engineers.

Safeguards matter as much as the model: run the full suite on a schedule, measure what selection missed, always include a small critical set, and retry failures in the training data so the model does not learn from flaky results.
</details>

<details>
<summary><b>Q6. "Is this test flaky?" may be the wrong question. What would you ask instead?</b></summary>

Ask **how** flaky it is. Any real test can fail for reasons unrelated to the code, so treat reliability as a measured number.

Meta's published approach is a probabilistic flakiness score: an estimate, from recent results, of how likely a test is to fail on good code even though a retry would pass. Passing results are trusted, while failures are retried.

How I would use a score like this:
- Show the trend per test and alert the owner when it rises.
- Remove tests above a limit from the blocking suite until they are fixed.
- Compare with the simplest possible test in the same framework. If that one is also flaky, fix the framework first.

Retries are for measuring. Silently retrying until green hides real intermittent bugs.
</details>

<details>
<summary><b>Q7. An AI tool generates tests for each code change and some of them fail. How do you decide which failures deserve an engineer's attention?</b></summary>

A failing generated test proves that behavior changed, not that the change is wrong. It may be exactly what the author intended.

1. Rerun to remove flaky failures.
2. Confirm the test passes on the parent version and fails on the new one.
3. Filter known false-positive patterns with rules, such as broken mocks or tests tied to implementation details.
4. Compare the behavior change with the stated purpose of the change.
5. Ask the author a plain question: "This input used to return X and now returns Y. Is that expected?"

Track the true-positive rate, because engineers ignore noisy tools. Meta describes a similar pipeline, with rule-based and LLM-based filters, and reported that engineers rated about 60% of the reports they reviewed as true positives.
</details>

<details>
<summary><b>Q8. Design UI automation for a mobile app used on thousands of device models.</b></summary>

- **Keep the UI layer thin:** business rules in unit tests, server behavior in API tests, and UI tests only for key journeys such as login, post, message and share.
- **Choose devices from data:** group by OS version, RAM, screen size and chipset, then pick a few per group. Include low-end Android phones, which matter in markets like India.
- **Tools:** Espresso and XCUITest for speed and stability, or Appium if sharing code matters more.
- **Stability:** accessibility IDs as locators, animations off, accounts created through APIs, no fixed sleeps.
- **Execution:** emulators on each change, real devices nightly for camera, notifications and battery.
- **Evidence:** video, logs and network trace for each failure.

Add random or model-based exploration for crashes, because scripted tests only follow paths you thought of.
</details>

<details>
<summary><b>Q9. You must create test users for a social network: friends, blocks, groups and private posts. How do you manage that data?</b></summary>

Treat the **relationships** as the test data, not only the users.

```java
User asha  = users.create().build();
User ravi  = users.create().friendOf(asha).build();
User meera = users.create().blockedBy(asha).build();
Post post  = asha.post("hello").visibleTo(FRIENDS);
```

- A builder creates only the graph that the test needs, through APIs.
- Unique users per test allow parallel runs.
- Test accounts are isolated so that they can never interact with real people.
- Clean up by tag or expiry, so that a crashed test does not leave data behind.
- Wait for the relationship to be readable before asserting, because it may take time to spread.

Never copy real user data into test environments.
</details>

## 3. API and performance testing

<details>
<summary><b>Q10. How is testing a GraphQL API different from testing REST?</b></summary>

- **Status codes:** a GraphQL server often returns HTTP 200 even when part of the query failed. Assert on both `data` and `errors`.
- **Partial results:** one field can fail while others succeed. Check that nullable fields fail gracefully.
- **Client-chosen shape:** test the queries that clients really send, plus aliases, fragments and variables.
- **Authorization per field:** asking for a friend's `email` through a nested path must obey the same rule as asking directly.
- **Abuse:** very deep or wide queries need depth, cost or rate limits.
- **Performance:** watch for N+1 fetches, where a list of 50 posts triggers 50 author lookups.
- **Compatibility:** removing a field breaks old app versions still in use, so check schema changes in CI.
</details>

<details>
<summary><b>Q11. A user changes a post from Public to Friends. The change is saved, but a stranger can still see the post for 30 seconds. How do you test this kind of problem?</b></summary>

This is stale data across caches and replicas, on a privacy rule.

1. Clarify the requirement: how fast must the new audience apply, and is any delay acceptable?
2. List every path to the content: feed, profile, search, direct link, notification, embed, image URL, already open screen.
3. Change the audience, then poll each path as a stranger and record the time until access is denied.
4. Repeat from another region, with a warmed cache, and with two quick changes in a row.
5. Force the failure: delay or drop the invalidation message and confirm that the system fails closed.

Assert the maximum delay, not only the final state. I would treat a leak here as a high severity bug even though it fixes itself.
</details>

<details>
<summary><b>Q12. How would you load test a messaging service before New Year's Eve?</b></summary>

- **Model:** use last year's peak and growth. Midnight arrives time zone by time zone, so expect sharp waves. Include group messages, where one send becomes many deliveries, and large media.
- **Run:** ramp to expected peak, hold, go well beyond it, then add a sudden spike.
- **Measure:** send-to-deliver time at p50, p95 and p99, error rate, queue depth and connection count.
- **Correctness under load:** no lost, duplicated or wrongly ordered messages. Give each message an ID and reconcile at the end.
- **Failure:** lose a region or a server group during peak, and watch for a reconnect storm.
- **Degradation:** agree what to drop first, such as typing indicators, so that messages still go through.

Finish with a recovery check: how long does the backlog take to clear?
</details>

<details>
<summary><b>Q13. An app release makes the news feed scroll feel slower, but all functional tests pass. How do you catch this earlier?</b></summary>

Make performance a tested requirement:

- **Metrics:** dropped frames, cold start, time to first post, memory, and data used.
- **Lab test:** scroll a fixed, recorded feed on the same physical devices. Repeat many runs for old and new builds and compare the distributions, because single runs are noisy.
- **Gate:** fail or flag the change when the drop is both statistically clear and large enough to matter.
- **Low-end focus:** a fast phone hides the problem.
- **Field data:** compare the same metrics during staged rollout, split by device class.

To find the cause, bisect the builds and profile the main thread for work such as image decoding or layout during scrolling.
</details>

## 4. Coding (with expected test cases)

Practise these in a plain editor without running them. Trace one example by hand, state the complexity, then offer test cases before you are asked.

<details>
<summary><b>Q14. Given two users' friend lists, return their mutual friends, sorted, without duplicates.</b></summary>

```java
static List<Integer> mutualFriends(List<Integer> a, List<Integer> b) {
    Set<Integer> first = new HashSet<>(a);
    Set<Integer> mutual = new TreeSet<>();
    for (int id : b) {
        if (first.contains(id)) mutual.add(id);
    }
    return new ArrayList<>(mutual);
}
```

Time: O(n + m) lookups plus sorting the matches. Space: O(n). If both lists arrive sorted, two pointers remove the need for the extra set.

**Test cases:** no overlap; full overlap; one list empty; both empty; duplicates inside one list; one user far more connected than the other (build the set from the smaller list); IDs above 127, which catch code that wrongly compares `Integer` objects with `==`.
</details>

<details>
<summary><b>Q15. Find the degrees of separation between two people in a friendship graph. Return -1 if they are not connected.</b></summary>

Every friendship counts the same, so BFS gives the shortest path.

```java
static int degrees(Map<String, List<String>> friends, String from, String to) {
    if (from.equals(to)) return 0;
    Set<String> seen = new HashSet<>(Set.of(from));
    Queue<String> queue = new ArrayDeque<>(List.of(from));
    int distance = 0;
    while (!queue.isEmpty()) {
        distance++;
        for (int i = queue.size(); i > 0; i--) {
            for (String next : friends.getOrDefault(queue.poll(), List.of())) {
                if (next.equals(to)) return distance;
                if (seen.add(next)) queue.add(next);
            }
        }
    }
    return -1;
}
```

Time: O(people + friendships). Space: O(people). For a huge graph, mention searching from both ends at once.

**Test cases:** same person → 0; direct friends → 1; friend of a friend → 2; two routes of different length; a cycle (must not loop forever); separate groups → -1; unknown person; someone with no friends.
</details>

<details>
<summary><b>Q16. Write a rate limiter: each user may perform at most <code>limit</code> actions in any window of <code>windowMs</code> milliseconds.</b></summary>

```java
static class RateLimiter {
    private final int limit;
    private final long windowMs;
    private final Map<String, Deque<Long>> accepted = new HashMap<>();

    RateLimiter(int limit, long windowMs) {
        this.limit = limit;
        this.windowMs = windowMs;
    }

    boolean allow(String user, long nowMs) {
        Deque<Long> times = accepted.computeIfAbsent(user, u -> new ArrayDeque<>());
        while (!times.isEmpty() && nowMs - times.peekFirst() >= windowMs) {
            times.pollFirst();
        }
        if (times.size() >= limit) return false;
        times.addLast(nowMs);
        return true;
    }
}
```

Passing the time in makes it testable without sleeping. Each call is O(1) amortised, and memory is up to `limit` entries per user. This version is not thread-safe and never removes idle users, so say so.

**Test cases:** exactly `limit` actions pass and the next fails; allowed again at exactly `windowMs`, still refused 1 ms earlier; two users do not affect each other; rejected attempts do not extend the block; limit 0; a burst across a window edge.
</details>

<details>
<summary><b>Q17. Merge k users' posts, each list already sorted newest first, into one feed of the latest n posts.</b></summary>

```java
record Post(long time, String id) {}

static List<Post> feed(List<List<Post>> lists, int n) {
    // each entry: {list index, position in that list}
    PriorityQueue<int[]> heap = new PriorityQueue<>((x, y) ->
        Long.compare(lists.get(y[0]).get(y[1]).time(), lists.get(x[0]).get(x[1]).time()));
    for (int i = 0; i < lists.size(); i++) {
        if (!lists.get(i).isEmpty()) heap.add(new int[]{i, 0});
    }
    List<Post> result = new ArrayList<>();
    while (result.size() < n && !heap.isEmpty()) {
        int[] top = heap.poll();
        List<Post> source = lists.get(top[0]);
        result.add(source.get(top[1]));
        if (top[1] + 1 < source.size()) heap.add(new int[]{top[0], top[1] + 1});
    }
    return result;
}
```

Time: O((k + n) log k). Space: O(k) plus the result. `Long.compare` avoids the overflow you risk by subtracting timestamps.

**Test cases:** no lists; some lists empty; one list; n = 0; n larger than the total; equal timestamps (agree a tie-break rule); one very active user and many quiet ones; the result is always newest first.
</details>

<details>
<summary><b>Q18. An AI assistant wrote this username check: <code>return name.matches("[a-zA-Z0-9._]+") &amp;&amp; name.length() &lt; 30;</code> The rules are 1-30 characters, lowercase letters, digits, dots and underscores, with no dot at the start or end and no two dots together. Review it.</b></summary>

Compare the code with the rules one at a time:

1. `< 30` rejects a valid 30-character name. It should be `<= 30`.
2. Uppercase is allowed, but the rule says lowercase only.
3. Dots at the start or end, and double dots, are not checked.
4. `null` throws an exception. Agree what should happen.

```java
static boolean isValidUsername(String name) {
    return name != null
        && name.length() <= 30
        && name.matches("[a-z0-9_]+(\\.[a-z0-9_]+)*");
}
```

**Test cases:** 1, 30 and 31 characters; empty; null; `a.b` valid; `.a`, `a.` and `a..b` invalid; `_` valid; uppercase; space; emoji; a letter from another script that looks like "a".

When AI helps in an interview, reviewing its output against the requirements is the skill on display. Say what you checked and why.
</details>

## 5. Test strategy scenarios on Meta products

<details>
<summary><b>Q19. How would you test Instagram Stories disappearing after 24 hours?</b></summary>

- **Expiry:** visible just before 24 hours, gone just after, based on server time and not the phone clock.
- **Every path:** story tray, profile, direct link, shares in messages, and a viewer who already has it open.
- **What should remain:** the owner's archive and highlights, if enabled.
- **Audience:** Close Friends, hidden-from list, private account, and a follower removed while the story is live.
- **Time:** posting around a daylight saving change or while travelling.
- **Upload:** created offline and posted later. Clarify when the 24 hours start.
- **Viewer list:** correct for the owner, never visible to others.

Automate expiry with a controllable server clock or a short test-only lifetime. Keep one real 24-hour check running continuously as a production probe.
</details>

<details>
<summary><b>Q20. Design a test strategy for WhatsApp group messages with end-to-end encryption.</b></summary>

You cannot check message content on the server, so verify at the devices.

- **Delivery:** every member receives each message once, with consistent ordering and correct sent, delivered and read marks.
- **Membership:** a removed member receives nothing new. Clarify what a newly added member should see, then test it.
- **Devices:** linked devices, a reinstall, a new phone, and the security code change notice.
- **Offline:** one member offline for days, then catching up on hundreds of messages and media.
- **Compatibility:** old and new app versions, Android and iOS, in the same group.
- **Privacy:** no plain text in logs, notifications when previews are off, crash reports or server traces.

Automate with several simulated clients in one test, asserting on each client's final conversation. Use specialist review for the cryptography itself.
</details>

<details>
<summary><b>Q21. How would you test a change to the Facebook Feed ranking model?</b></summary>

There is no single correct order, so test in layers:

- **Data:** features present, fresh and in the expected range.
- **Hard rules:** blocked users, deleted posts and posts outside the audience never appear, whatever the score.
- **Properties:** hiding a post removes it; no duplicates; the feed still works for a new user with no friends.
- **Offline evaluation:** compare with the current model on past data, split by language, region and new versus long-time users.
- **Fallback:** if the model is slow or down, a simpler feed loads.
- **Online:** an A/B test with guardrail metrics such as hides, reports, load time and crashes, not only engagement.

Say that a rise in clicks alone does not prove a better feed, and agree stop conditions before starting.
</details>

<details>
<summary><b>Q22. Ray-Ban Meta style smart glasses pair with a phone app. What is your test plan?</b></summary>

Treat it as one system: glasses, firmware, Bluetooth, phone app and cloud.

- **Privacy and safety first:** the capture light works whenever recording, recording stops when expected, media goes only to the owner's account.
- **Pairing:** first setup, re-pairing, two phones, phone restarted, permission denied.
- **Connection:** walking out of range and back, crowded wireless areas, switching to a call.
- **Voice:** accents, wind, traffic noise, accidental wake-ups.
- **Firmware update:** low battery or lost connection midway, and recovery afterwards.
- **Power and heat:** long recordings, standby, charging in the case.
- **Versions:** new app with old firmware, and the reverse.

Automate the app and protocol with a simulated device, use a lab rig for audio and power, and keep field testing for real environments.
</details>

<details>
<summary><b>Q23. An advertiser sets a daily budget of ₹1,000. How would you test that an ads system respects it?</b></summary>

Money and concurrency make this high risk.

- **Clarify:** is the daily limit strict, or may one day go over and balance out later? Get the rule in writing before asserting anything.
- **Boundaries:** spend just below, at and above the limit; a budget smaller than one click.
- **Concurrency:** many servers showing the ad in the same second as the budget runs out.
- **Changes midday:** budget raised, lowered below current spend, ad paused, card declined.
- **Time:** the day resets in the account's time zone, including daylight saving days.
- **Accuracy:** currency rounding, duplicate click events, late events, invalid clicks refunded.
- **Reconciliation:** delivery logs, reported spend and invoice must match.

Automate with simulated traffic and a fake clock, then run a daily reconciliation check in production with alerts.
</details>

## 6. Behavioral: Meta's values

Meta's six published values are Move Fast, Focus on Long-Term Impact, Build Awesome Things, Live in the Future, Be Direct and Respect Your Colleagues, and Meta, Metamates, Me. Use STAR (Situation, Task, Action, Result) with your own real examples. The notes below describe what a strong answer contains. A small, honest example beats an inflated one.

<details>
<summary><b>Q24. (Move Fast) Tell me about a time you shortened testing without raising the risk.</b></summary>

Explain what was slow, how you knew, and what you removed, automated or ran in parallel. The key part is how you decided what was safe to skip and how you checked afterwards that quality held. Give before and after numbers. Simply working late is not a process improvement.
</details>

<details>
<summary><b>Q25. (Focus on Long-Term Impact) Describe a time you chose a slower fix because it would pay off later.</b></summary>

Good QA examples: adding stable locators instead of patching each broken test, or building API data setup instead of repeating UI steps. Show the short-term cost, how you got agreement, and the benefit you saw later. Mention what you postponed to make room for it.
</details>

<details>
<summary><b>Q26. (Be Direct and Respect Your Colleagues) Tell me about a time you told a developer something they did not want to hear.</b></summary>

Strong answers are specific and kind: you spoke to the person early, brought evidence such as a recording or log, described the effect on users, and listened to their view. Include how the working relationship was afterwards. Avoid stories where you escalated first or where the other person is the villain.
</details>

<details>
<summary><b>Q27. (Live in the Future) How have you used a new tool or AI in testing, and how did you check that it was right?</b></summary>

Name the task, why you tried the tool, and how you verified the output, for example by breaking the code on purpose to see whether the generated tests fail. Include one thing it got wrong and where you decided not to use it. Curiosity plus healthy doubt is the signal here.
</details>

<details>
<summary><b>Q28. (Meta, Metamates, Me) Tell me about a time you helped the team with something outside your own tasks.</b></summary>

Pick something with a clear need: covering a release, documenting a painful setup, helping a new joiner, or fixing a shared test environment. Explain how you noticed it, what you did about your own work meanwhile, and what changed for the team. Credit the people who helped.
</details>

## Sources

- [QA Engineering Lead - Enterprise Products, Bengaluru (Meta posting on The Muse)](https://www.themuse.com/jobs/meta/qa-engineering-lead-enterprise-products-7c18ac)
- [QA Engineering Lead, Reality Labs (Wearables) (Meta Careers)](https://metacareers.com/jobs/2029567367481236)
- [Software Engineer, Test & Privacy (Meta Careers)](https://metacareers.com/jobs/1169787890789499)
- [Meta's interview process and questions (interviewing.io)](https://interviewing.io/meta-interview-questions)
- [Meta QA Engineer preparation guide, mid-level (InterviewStack.io)](https://interviewstack.io/preparation-guide/meta/qa_engineer/mid_level)
- [Meta's six values (Fortune)](https://fortune.com/2022/02/16/mark-zuckerberg-meta-facebook-corporate-values-metamates-rebrand-metaverse/)
- [Predictive test selection (Engineering at Meta)](https://engineering.fb.com/2018/11/21/developer-tools/predictive-test-selection/)
- [Probabilistic flakiness: How do you test your tests? (Engineering at Meta)](https://engineering.fb.com/2020/12/10/developer-tools/probabilistic-flakiness/)
- [LLM-powered bug catchers: ACH (Engineering at Meta)](https://engineering.fb.com/2025/02/05/security/revolutionizing-software-testing-llm-powered-bug-catchers-meta-ach/)
- [Catching bugs before they land: JiTTests (Engineering at Meta)](https://engineering.fb.com/2026/10/29/security/catching-bugs-before-they-land-jittestings-human-on-the-loop-approach-at-full-scale/)

_All questions and answers above are original practice material, not leaked or copied interview questions. This is an independent study guide, not affiliated with Meta._

⬅️ [Back to the main FAANG QA Automation questionnaire](../README.md)
