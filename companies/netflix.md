# Netflix QA Automation / SDET Interview Questionnaire

28 original practice questions with model answers for Software Engineer in Test (SDET) roles at Netflix (TV, web and mobile players, discovery, live events, ads and games).

**As of 17 December 2026.** Interview formats change by team, level and region, so confirm details with your recruiter.

**How to use:** answer each question out loud first, then click it to reveal the model answer.

## What to expect at Netflix

- **Role titles:** Software Engineer in Test and Software Development Engineer in Test (SDET), usually with a team name such as Android Player or TV & Web Player.
- **Seniority:** both postings read for this guide are senior (level 5) roles in Los Gatos, California. If you are earlier in your career, treat this file as practice for streaming and device testing in general.
- **Tech stack depends on the team:** the Android Player posting asks for Kotlin, Java and the Android SDK. The TV & Web Player posting asks for JavaScript and TypeScript. Both want people who build test frameworks and tooling, not only use them.
- **Streaming knowledge counts:** both postings mention adaptive streaming, DRM and codecs.
- **Interview loop:** Netflix does not publish one fixed SDET loop in the pages below. One candidate on Blind (2024) was told to expect 2 virtual rounds and 4 onsite rounds of 1 hour each, after a hiring manager call. InterviewStack, a prep site that cites no source, describes a recruiter screen, a technical phone screen and 4 onsite rounds covering automation coding, test infrastructure design and culture.
- **What they emphasise:** judgment about which test belongs at which layer, reliable signals from real devices, learning safely in production, and the culture memo. Read the memo before you interview.

## Contents

- [1. Testing fundamentals](#1-testing-fundamentals)
- [2. Automation and frameworks](#2-automation-and-frameworks)
- [3. API and performance testing](#3-api-and-performance-testing)
- [4. Coding (with expected test cases)](#4-coding-with-expected-test-cases)
- [5. Test strategy scenarios on Netflix products](#5-test-strategy-scenarios-on-netflix-products)
- [6. Behavioral: Netflix's values](#6-behavioral-netflixs-values)
- [Sources](#sources)

## 1. Testing fundamentals

<details>
<summary><b>Q1. A new "skip recap" button is being added to the player. Which tests go at which layer?</b></summary>

- **Unit:** the rule for when the button shows and hides, including a missing or invalid recap marker.
- **Component or screenshot:** the button's look, focus state, long translations and right-to-left layout.
- **Integration:** the player receives marker data and seeks to the correct position.
- **End-to-end on a device:** one or two journeys, such as press the button and confirm that playback continues after the recap.
- **Manual or exploratory:** how it feels with a TV remote, and interaction with subtitles and the next-episode prompt.

The principle: put each check at the lowest layer that can catch the bug. Keep device tests for what only a device can prove.

</details>

<details>
<summary><b>Q2. You cannot test every device. How do you choose a device matrix?</b></summary>

1. List the dimensions that change behaviour: OS version, chipset, memory, screen size, manufacturer, decoder support and input type.
2. Rank devices by member usage, past defects and business risk.
3. Group similar devices and pick one representative from each group. Always include a low-end device and the oldest supported OS.
4. Use pairwise combinations for the remaining dimensions.
5. Run a small set on every pull request and a wide set after merge, daily or weekly.
6. Review the matrix regularly using production errors by device.

A write-up of Netflix's Android testing describes this split as a "narrow grid" for pull requests and a "full grid" for later runs.

</details>

<details>
<summary><b>Q3. What is the difference between a test oracle and a test assertion? Give a video example.</b></summary>

An **oracle** is how you know what the right result is. An **assertion** is the code that compares the actual result with it.

For "the video is playing", a weak oracle is "the pause icon is visible". A stronger one combines several signals: the playback position advances, frames are being rendered, no error event fired and the audio track is active. The assertion then checks those values within a tolerance, for example that the position moved by about 5 seconds in 5 seconds.

Choosing a weak oracle is a common reason why a test passes while the user sees a black screen.

</details>

<details>
<summary><b>Q4. How do you test a feature that is part of an A/B test?</b></summary>

- Test every variant (called a cell) and the control, not only the new experience.
- Force the allocation in test accounts, so the test never depends on random assignment.
- Check that allocation is sticky: the same member sees the same variant after restarting or switching device, if that is the design.
- Verify that the correct analytics events are sent. Wrong events lead to a wrong decision even when the UI works.
- Check the fallback when the experiment service is unavailable.
- Check risky overlaps with other running experiments. Do not try every combination.
- When the experiment ends, remove the losing variant's code and tests.

</details>

<details>
<summary><b>Q5. When would you delete an automated test?</b></summary>

When it costs more than the information it gives. Signs include:

- It duplicates a check that already exists at a lower layer.
- The feature is gone or the experiment has ended.
- It is flaky, and the risk can be covered in a more reliable way.
- It never fails for a real reason and is slow to run.

Before deleting, confirm what risk it covered and where that risk is covered now. Record the reason in the pull request. The Netflix Android Player posting lists retiring tests that no longer add value as part of the job.

</details>

## 2. Automation and frameworks

<details>
<summary><b>Q6. Design a framework that runs the same playback test on a smart TV, a phone and a browser.</b></summary>

- **Test layer:** describes intent only, such as `player.play(title)` and `player.seekTo(60)`.
- **Player interface:** one contract with `play`, `pause`, `seekTo`, `position` and `state`.
- **Platform drivers:** one adapter per platform, for example Playwright for web, Espresso for Android and a remote-control agent for TVs.
- **Capabilities:** each device declares what it supports (4K, HDR, touch), and tests declare what they need. The scheduler matches them.
- **Device service:** reserves devices, checks health, resets state and releases them.
- **Results:** video, logs, network capture and player events attached to every failure.

Trade-off: a shared interface reduces duplication but can hide platform behaviour. Keep platform-specific tests separate instead of filling shared tests with `if` conditions.

</details>

<details>
<summary><b>Q7. Your test says "click play, wait 10 seconds, check position". Why is that weak, and how would you improve it?</b></summary>

A fixed wait is too long on a fast device and too short on a slow one, and it does not say what it is waiting for. Wait for a condition instead.

```ts
import { test, expect } from '@playwright/test';

test('playback starts and advances', async ({ page }) => {
  await page.goto('/watch/demo-title');
  await page.getByRole('button', { name: 'Play' }).click();

  const position = () =>
    page.locator('video').evaluate((v: HTMLVideoElement) => v.currentTime);

  await expect.poll(position, { timeout: 15_000 }).toBeGreaterThan(0);
  const start = await position();
  await expect.poll(position, { timeout: 10_000 }).toBeGreaterThan(start + 2);
});
```

This proves that playback started and kept moving. I would also listen for player errors, because `currentTime` alone does not prove that the picture is visible. The URL and button name are for a demo page.

</details>

<details>
<summary><b>Q8. A device test fails 4% of the time. Walk me through what you do.</b></summary>

1. **Collect evidence:** group failures by device, OS, build, lab host and error message.
2. **Find the owner of the flake:** product race condition, test code, test data, device or network.
3. **Reproduce it:** run the test many times on the same device, then change one factor at a time.
4. **Contain it:** if it blocks others, move it out of the merge gate, with a ticket, an owner and a deadline.
5. **Fix the cause:** wait on state, isolate data, reset the device or fix the product bug.
6. **Prove it:** run it enough times before it gates again. At a 4% failure rate, 20 clean runs still happen about 44% of the time by luck (0.96^20). About 75 clean runs brings that below 5%.

A retry is useful for labelling a flake. It is not a fix, because it can hide a real race condition.

</details>

<details>
<summary><b>Q9. SafeTest is an open-source tool from Netflix. What problem does it solve, and when would you not use it?</b></summary>

SafeTest joins a test runner (Jest or Vitest), Playwright and a UI framework such as React. The test mounts a component in a real browser, and it can also control mocks or props from the test code.

**Good fit:** states that are hard to reach end to end, such as error screens or unusual API responses, plus visual checks in a real browser.

**Not a good fit:** pure logic, where a unit test is faster, or a full journey across real services, where an end-to-end test gives more confidence. Setup also needs work with your bundler, so a small team may prefer a simpler tool.

If you have not used it, say so, then explain how you would evaluate it.

</details>

<details>
<summary><b>Q10. Hundreds of lab devices stream events to your test runner. How do you stop lost messages from causing false failures?</b></summary>

- Give every session an ID and every event a sequence number, so gaps are visible.
- Send events through a durable log that can be replayed, not only a live connection.
- Let the client reconnect and continue from its last offset.
- Make handling idempotent, because a replay can deliver an event twice.
- Report "infrastructure error" separately from "test failed".
- Monitor delivery delay and reconnects for each device.

This is a real problem that Netflix wrote about in 2015. Its Netflix Test Studio moved from long polling to WebSockets and then to Apache Kafka, which gave reliable delivery and replay.

</details>

## 3. API and performance testing

<details>
<summary><b>Q11. How would you test an API that returns a member's "Continue Watching" list?</b></summary>

- **Contract:** status code, schema, required fields, and position not greater than duration.
- **Rules:** finished titles leave the list, most recent comes first, and no duplicates for a series.
- **Isolation:** one profile never sees another profile's history, and a Kids profile follows maturity settings.
- **Security:** missing, expired or another member's token is rejected.
- **Consistency:** stop on one device and check that the position appears on another within the agreed time. Poll with a limit, because the update may not be instant.
- **Edge cases:** new member, title no longer licensed, very long history and simultaneous updates from two devices.
- **Failure:** if this service is down, the home page should still load without the row.

</details>

<details>
<summary><b>Q12. Which metrics tell you that streaming quality got worse?</b></summary>

| Metric | What it shows |
| --- | --- |
| Start time | Delay between pressing play and the first frame |
| Start failures | Sessions that never begin |
| Rebuffer rate | How often, and how long, playback stalls |
| Average bitrate or quality | Picture quality delivered |
| Dropped frames | Decoder or CPU trouble |
| Crashes and memory | Client stability |

Compare percentiles (p50, p95, p99) and split by device, region, network and app version. An average can look healthy while one TV model is unusable. Read the metrics together: a higher bitrate with more rebuffering is not an improvement.

</details>

<details>
<summary><b>Q13. How do you test adaptive bitrate streaming under a poor network?</b></summary>

Use a network shaper to run repeatable profiles:

- Steady low bandwidth: playback starts at a suitable quality and does not stall.
- Sudden drop: quality goes down before the buffer runs out.
- Recovery: quality rises again without switching up and down repeatedly.
- High latency and packet loss.
- Full disconnect for 5 seconds, then for 2 minutes: short gaps are covered by the buffer, and long ones show a clear message and can resume.
- Wi-Fi to mobile data, respecting the member's data settings.

Assert on player events (quality changes, buffer length, stalls) with tolerances, not on exact timing. Use a fixed test stream, so only the network changes.

</details>

<details>
<summary><b>Q14. What is a chaos experiment, and how do you run one safely?</b></summary>

It is a controlled test of a belief such as "if the ratings service is slow, members can still press play".

1. State the hypothesis and the steady-state metric.
2. Send a small share of traffic to a baseline group and the same share to an experiment group.
3. Inject one fault, such as an error or extra latency, into the experiment group only.
4. Compare the groups, and stop automatically if members are affected.
5. Fix the weakness and repeat.

A summary of Netflix's ChAP paper lists the safeguards: experiments run on weekdays in business hours, stop early on excessive customer impact, and all together touch no more than 5% of traffic in a region.

For a team new to this, start in a test environment and agree a rollback plan first.

</details>

<details>
<summary><b>Q15. Performance tests on a low-end TV give different numbers on every run. How do you still catch regressions?</b></summary>

- Control the setup: same device, firmware, test stream, network profile and starting state.
- Discard a warm-up run if you are measuring warm performance, and measure cold start separately.
- Run several times and compare medians or distributions, not single values.
- Run the old and new builds alternately on the same device, so temperature or network drift affects both.
- Alert when the change is larger than the normal noise and large enough to matter to members.
- Track trends, because many small slowdowns add up.

</details>

## 4. Coding (with expected test cases)

<details>
<summary><b>Q16. Given a list of watched intervals in seconds, return the number of unique seconds watched.</b></summary>

Members rewind and rewatch, so intervals can overlap. Sort by start time, then merge.

```java
static int uniqueSeconds(int[][] intervals) {
    if (intervals == null || intervals.length == 0) return 0;
    int[][] sorted = intervals.clone();
    Arrays.sort(sorted, Comparator.comparingInt(a -> a[0]));
    int total = 0, start = sorted[0][0], end = sorted[0][1];
    for (int[] next : sorted) {
        if (next[0] > end) {
            total += end - start;
            start = next[0];
            end = next[1];
        } else {
            end = Math.max(end, next[1]);
        }
    }
    return total + end - start;
}
```

Time O(n log n), extra space O(n).

| Input | Expected |
| --- | --- |
| `[]` or `null` | 0 |
| `[[0,10]]` | 10 |
| `[[0,10],[5,15]]` | 15 |
| `[[0,10],[10,20]]` (touching) | 20 |
| `[[20,30],[0,10]]` (unsorted) | 20 |
| `[[0,100],[10,20]]` (nested) | 100 |

Ask whether an interval can end before it starts. This version assumes valid input.

</details>

<details>
<summary><b>Q17. Given stream start and end times, return the highest number of streams running at the same time.</b></summary>

Sort starts and ends separately. Each start adds a stream, and each end that is not later than the next start frees one.

```java
static int maxConcurrent(int[][] sessions) {
    int n = sessions.length;
    int[] starts = new int[n], ends = new int[n];
    for (int i = 0; i < n; i++) {
        starts[i] = sessions[i][0];
        ends[i] = sessions[i][1];
    }
    Arrays.sort(starts);
    Arrays.sort(ends);
    int active = 0, max = 0, e = 0;
    for (int s : starts) {
        while (e < n && ends[e] <= s) {
            active--;
            e++;
        }
        active++;
        max = Math.max(max, active);
    }
    return max;
}
```

Time O(n log n), space O(n).

| Input | Expected |
| --- | --- |
| `[]` | 0 |
| `[[1,5]]` | 1 |
| `[[1,5],[2,6],[3,7]]` | 3 |
| `[[1,5],[5,9]]` (one ends as another starts) | 1 |
| `[[1,10],[2,3],[4,5]]` | 2 |

State the boundary rule out loud: here a stream that ends at 5 does not overlap one that starts at 5. Sessions are assumed to have an end later than the start.

</details>

<details>
<summary><b>Q18. Choose a video bitrate: return the highest one that fits within 80% of the measured bandwidth, or the lowest available if none fits.</b></summary>

```java
static int pickBitrate(int[] available, int bandwidthKbps) {
    if (available == null || available.length == 0)
        throw new IllegalArgumentException("no bitrates");
    long limit = bandwidthKbps * 80L / 100;
    int lowest = Integer.MAX_VALUE, best = -1;
    for (int b : available) {
        lowest = Math.min(lowest, b);
        if (b <= limit) best = Math.max(best, b);
    }
    return best == -1 ? lowest : best;
}
```

Time O(n), space O(1). Multiplying by `80L` uses `long` and avoids overflow.

| Bitrates | Bandwidth | Expected |
| --- | --- | --- |
| `[500,1500,3000]` | 5000 | 3000 |
| `[500,1500,3000]` | 2000 | 1500 |
| `[500,1500,3000]` | 1875 (limit exactly 1500) | 1500 |
| `[500,1500,3000]` | 100 | 500 |
| `[3000,500,1500]` (unsorted) | 2000 | 1500 |
| `[]` | any | exception |

A real player also considers buffer level and device limits. Mention this, but do not add it unless asked.

</details>

<details>
<summary><b>Q19. Classify a test from its recent results: STABLE, FLAKY, BROKEN or UNKNOWN.</b></summary>

Agree the rules first. Here: fewer than 5 runs is UNKNOWN, all passes is STABLE, all failures is BROKEN, and a mix is FLAKY. All runs are on the same code version.

```java
static String classify(List<Boolean> passed) {
    if (passed == null || passed.size() < 5) return "UNKNOWN";
    long passes = passed.stream().filter(p -> p).count();
    if (passes == passed.size()) return "STABLE";
    return passes == 0 ? "BROKEN" : "FLAKY";
}
```

| Input | Expected |
| --- | --- |
| `null` or empty | UNKNOWN |
| 4 passes | UNKNOWN |
| 5 passes | STABLE |
| 5 failures | BROKEN |
| 4 passes, 1 failure | FLAKY |

The "same code version" condition matters. Passes before a commit and failures after it point to a regression, not a flaky test.

</details>

## 5. Test strategy scenarios on Netflix products

<details>
<summary><b>Q20. Netflix is streaming a live sports event tonight. What is your test plan before and during it?</b></summary>

Live has no second chance, so the plan covers preparation and response.

**Before:** rehearse with a test event on the real pipeline. Load test sign-in and the "everyone presses play at once" spike. Check joining late, rewinding to live, ad breaks, captions, and delay on priority devices. Freeze risky changes. Practise failover.

**During:** watch start failures, rebuffering and errors by device and region. Keep a few real devices playing in different places. Use agreed thresholds, owners and a runbook for each action.

**After:** check the replay, review incidents and turn each gap into a test.

Also test the end of the event, including an overrun past the scheduled time.

</details>

<details>
<summary><b>Q21. How would you test downloads for offline viewing on a phone?</b></summary>

- **Happy path:** download, switch to airplane mode, play, seek, change subtitles.
- **Interruptions:** network loss, app killed, phone restart, low battery, incoming call.
- **Storage:** full disk, SD card removed, and space freed after delete.
- **Rights:** expiry, renewal when back online, title leaving the catalogue, plan change and device limits.
- **Settings:** Wi-Fi only and quality choice.
- **Sync:** offline progress updates other devices after reconnecting, with a clear rule for conflicts.
- **Upgrade:** existing downloads still play after an app update.

Automate the download state machine and expiry rules with a controllable clock. Keep real-device tests for storage and interruptions.

</details>

<details>
<summary><b>Q22. Members on one TV model report a black screen with sound. How do you investigate?</b></summary>

1. **Scope it:** model, firmware, app version, title, region and start date. Check whether one release or one title format matches.
2. **Form hypotheses:** audio works, so network and sign-in are probably fine. Suspect video decode, HDR, DRM output protection or a UI layer covering the video.
3. **Reproduce** on the same model and firmware, changing one factor at a time: HDR against SDR, codec, resolution.
4. **Reduce the impact:** roll back, turn off a flag, or serve a different format to that model.
5. **Prevent it:** add a check that frames are really displayed, add the model to the matrix, and alert on this failure by device.

Share the impact and next update time early, before the root cause is known.

</details>

<details>
<summary><b>Q23. How would you test the recommendation rows on the home page when every member sees something different?</b></summary>

Do not assert on exact titles. Test properties that must always hold:

- No unavailable titles for the member's country, and none above the profile's maturity limit.
- No duplicates inside a row, and no empty rows.
- Artwork, title and link all match.
- The page falls back to a general list when personalisation fails.
- The same input and model version give the expected ranking in a controlled environment, if the design is deterministic.

Use seeded profiles: brand new, heavy viewer, Kids and one language only. Ranking quality is judged with offline evaluation and A/B tests, which is separate from functional correctness.

</details>

<details>
<summary><b>Q24. The ad-supported plan gets a new mid-roll ad format. What can go wrong, and how do you test it?</b></summary>

- **Transitions:** black frames, a volume jump, or content resuming at the wrong position.
- **Rules:** wrong number of ads, ads on an ad-free plan, or ads where they are not allowed.
- **Seeking:** skipping past an ad break, rewinding over one and repeated ads.
- **Failure:** the ad server is slow or empty. The show should continue.
- **Measurement:** start, completion and error events sent exactly once, because billing may depend on them.
- **Interaction:** pause, captions, casting and closing the app during an ad.

Use a fake ad server that returns chosen responses, including timeouts. Then run a small set of real-device tests with the real integration.

</details>

## 6. Behavioral: Netflix's values

Use real examples from your own work, study or projects. The points below show what a good answer contains.

<details>
<summary><b>Q25. (Candor) Tell me about a time you gave a colleague feedback that was hard to say.</b></summary>

- **Situation:** one sentence on the work and the relationship.
- **What you said:** specific behaviour and its effect, said directly and privately. For example, "The last three bug fixes had no test, and two came back."
- **How you listened:** what you learned from their side.
- **Result:** what changed, and what you would do better next time.

Netflix's memo treats feedback as a normal part of daily work, so also prepare an example of hard feedback that you received and acted on. Avoid an answer where you only complained to a manager.

</details>

<details>
<summary><b>Q26. (Judgment) Describe a release decision you made or influenced without complete information.</b></summary>

- What was known, what was not known, and the deadline.
- The risk in user terms: who is affected, how badly, and whether it can be undone.
- The options, such as ship, delay, ship behind a flag or ship to a small group.
- Your recommendation and the reason.
- What happened, including if you were wrong.

A strong answer shows that you reduced uncertainty cheaply first, for example with one focused hour of testing in the riskiest area. If the decision was not yours, say so and explain what you contributed.

</details>

<details>
<summary><b>Q27. (Disagree then commit) Tell me about a time the team chose an approach you argued against.</b></summary>

- State the other view fairly, so it is clear that you understood it.
- Explain the evidence you brought and how you raised it openly.
- Show the moment the decision was made, and who made it.
- Describe how you helped it succeed afterwards.
- Share what you learned, even if you were right.

The memo expects people to look for different opinions before a decision and then support it. "I told them so" is the wrong ending.

</details>

<details>
<summary><b>Q28. (People over process) Your team has a 60-item manual checklist before each release. What would you do with it?</b></summary>

1. Ask why each item exists. Some may come from a real incident or a legal need.
2. Check the data: which items have found a bug in the last few releases?
3. Sort them: automate, keep as manual, move earlier or delete.
4. Try the shorter list on a low-risk release and watch escaped defects.
5. Share the results, so the team can decide together.

The memo's idea is simple, useful process, not zero process. Show that you give people context and trust, and that you keep the few controls that really protect members.

</details>

## Sources

Pages opened while preparing this file (17 December 2026):

- [Netflix Culture Memo](https://jobs.netflix.com/culture) (Netflix)
- [Software Engineer in Test 5, Android Player](https://www.showbizjobs.com/jobs/netflix-software-engineer-in-test-5-android-player-in-los-gatos/jid-g6xemqg) (Netflix posting on ShowbizJobs)
- [Software Development Engineer in Test 5, TV & Web Player](https://www.showbizjobs.com/jobs/netflix-software-development-engineer-in-test-5-tv-web-player-developer-experience-release-quality-in-los-gatos/jid-gp0b64r) (Netflix posting on ShowbizJobs)
- [NTS: Real-time Streaming for Test Automation](https://medium.com/netflix-techblog/nts-real-time-streaming-for-test-automation-7cb000e933a1) (Netflix Technology Blog, 2015)
- [Inside Netflix's Approach to Large-Scale Android App Testing](https://talent500.com/blog/?p=43375) (Talent500)
- [Automating chaos experiments in production](https://blog.acolyer.org/2019/07/05/automating-chaos-experiments-in-production/) (the morning paper, a summary of the ChAP paper)
- [SafeTest: Next Generation Testing Framework from Netflix](https://testguild.com/netflix-safetest/) (Test Guild)
- [Netflix SDET interview process](https://www.teamblind.com/search/SDETNetflix) (Blind search page, one candidate post from 2024)
- [Netflix SDET Interview Preparation Guide](https://www.interviewstack.io/preparation-guide/netflix/software_development_engineer_in_test/entry) (InterviewStack)

*All questions and answers above are original practice material, not leaked or copied interview questions. This is an independent study guide, not affiliated with Netflix.*

⬅️ [Back to the main FAANG QA Automation questionnaire](../README.md)
