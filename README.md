# QA Automation Tester Interview Questionnaire for FAANG

67 interview questions with model answers for QA Automation / SDET roles at FAANG companies (Meta, Apple, Amazon, Netflix, Google), plus an 8-week prep plan.

**How to use:** read each question, answer it out loud first, then click it to reveal the model answer and compare.

## Company-specific questionnaires

Deep-dive questionnaires tailored to each company's QA / SDET interview loop, products and values. A new company is added regularly.

- [Amazon](companies/amazon.md) - QAE / SDET loop, Bar Raiser, Leadership Principles, Prime Day, Alexa and AWS test scenarios
- [Google](companies/google.md) - Test Engineer loop, hiring committee, test sizes, flaky tests, Maps, YouTube, Gmail and Gemini test scenarios
- [Meta](companies/meta.md) - QA Engineer / SWE Test loop, AI-enabled coding round, test selection, flakiness scoring, Instagram, WhatsApp, Feed and smart glasses test scenarios
- [Apple](companies/apple.md) - SDET / QA loop, Swift and Java stacks, XCTest, accessibility, privacy, iCloud, App Store, Safari and Apple Watch test scenarios
- [Netflix](companies/netflix.md) - SDET loop, culture memo, device matrix, adaptive streaming, chaos experiments, live events, downloads and ads test scenarios
- [Microsoft](companies/microsoft.md) - Combined engineering and quality roles, problem solving, design, coding and testing, Playwright, Teams, Outlook, Excel, OneDrive, Azure, Windows Update and Copilot test scenarios
- [Adobe](companies/adobe.md) - Quality Engineer / SDET loop, four company values, canvas and visual testing, Photoshop, Acrobat, Acrobat Sign, Firefly, Express, Creative Cloud and Experience Cloud test scenarios
- [Salesforce](companies/salesforce.md) - SMTS / SDET titles, five-step loop, five values, shadow DOM and UTAM, Apex limits, data sharing, Flow, Agentforce and platform release test scenarios

## Contents

- [How the interview loop works](#how-the-interview-loop-works)
- [1. Testing fundamentals](#1-testing-fundamentals)
- [2. Test automation frameworks and design](#2-test-automation-frameworks-and-design)
- [3. UI automation: Selenium, Playwright, Cypress, mobile](#3-ui-automation-selenium-playwright-cypress-mobile)
- [4. API, backend, and performance testing](#4-api-backend-and-performance-testing)
- [5. Coding and data structures](#5-coding-and-data-structures)
- [6. CI/CD, DevOps, and cloud](#6-cicd-devops-and-cloud)
- [7. Test strategy and system design scenarios](#7-test-strategy-and-system-design-scenarios)
- [8. Behavioral and leadership questions](#8-behavioral-and-leadership-questions)
- [9. Questions to ask, and an 8-week prep plan](#9-questions-to-ask-and-an-8-week-prep-plan)

## How the interview loop works

FAANG companies hire QA Automation engineers as engineers first: expect real coding rounds, not only testing theory. The role is usually titled SDET, Software Engineer in Test, QA Engineer (Amazon "QAE"), or Test Automation Engineer.

**Typical interview loop (4-6 weeks end to end)**

1. Recruiter screen (30 min): background, role fit, salary range, location.
2. Technical phone screen (45-60 min): one or two coding problems in a shared editor, plus a few testing questions.
3. Onsite or virtual loop (4-5 rounds, 45-60 min each):
   - Coding and data structures (1-2 rounds)
   - Test automation and framework design (1 round)
   - Test strategy or system design for testability (1 round)
   - Behavioral or leadership (1 round; at Amazon, every round includes Leadership Principles questions)
4. Hiring committee or debrief, then team match (Google and Meta) and offer.

**What interviewers score**

| Signal | What a strong answer shows |
| --- | --- |
| Coding | Clean, working code in one language, with edge cases and complexity stated |
| Test design | Breaks a feature into risks, then picks the right test type for each |
| Automation architecture | Scalable, maintainable frameworks; knows why flaky tests happen |
| Quality mindset | Thinks about users, data, monitoring, and production, not just test cases |
| Communication | Thinks out loud, asks clarifying questions, explains trade-offs |
| Ownership | Concrete stories with numbers: what you did, what changed |


## 1. Testing fundamentals

These come up in nearly every round as warm-ups. Keep answers short and give an example from your own work.

<details>
<summary><b>Q1. What is the difference between verification and validation?</b></summary>

Verification asks "are we building the product right?" (reviews, static analysis, checks against the spec). Validation asks "are we building the right product?" (does it meet user needs; UAT, beta, A/B results). Example: a login page that matches the spec but confuses users passes verification and fails validation.

</details>

<details>
<summary><b>Q2. Explain the test pyramid. When would you break it?</b></summary>

Many fast unit tests at the base, fewer integration/API tests in the middle, a small number of end-to-end UI tests at the top. Lower layers are cheaper, faster, and less flaky. You might lean heavier on integration tests (a "testing trophy") for microservices where most bugs live in the contracts between services. The anti-pattern is the "ice-cream cone": mostly manual and UI tests.

</details>

<details>
<summary><b>Q3. What is the difference between smoke, sanity, and regression testing?</b></summary>

Smoke: a broad, shallow check that a build is stable enough to test (runs on every deploy, minutes). Sanity: a narrow check that a specific fix or feature works. Regression: re-running existing tests to make sure new changes did not break old behavior; usually the largest automated suite.

</details>

<details>
<summary><b>Q4. Explain equivalence partitioning and boundary value analysis with an example.</b></summary>

For an age field that accepts 18-60: partitions are below 18 (invalid), 18-60 (valid), above 60 (invalid), plus non-numeric input. Boundaries to test: 17, 18, 19, 59, 60, 61. You test one value per partition and every edge, because bugs cluster at boundaries (off-by-one errors).

</details>

<details>
<summary><b>Q5. How do you decide what to automate and what not to?</b></summary>

Automate tests that are repeated often, stable, high-risk, data-driven, or tedious (regression, smoke, API contracts, cross-browser). Keep manual: exploratory testing, usability, one-off checks, and features whose UI changes weekly. Weigh ROI: time to build and maintain versus manual time saved times number of runs.

</details>

<details>
<summary><b>Q6. What is the difference between severity and priority? Give an example of high severity, low priority.</b></summary>

Severity is technical impact; priority is how urgently the business needs it fixed. High severity, low priority: the app crashes on a rarely used legacy browser that 0.1% of users run. Low severity, high priority: the company logo is misspelled on the home page.

</details>

<details>
<summary><b>Q7. Walk me through the bug life cycle.</b></summary>

New &rarr; Triaged/Assigned &rarr; In progress &rarr; Fixed &rarr; Ready for test &rarr; Verified &rarr; Closed. Side paths: Rejected/Not a bug, Duplicate, Deferred, Reopened (when verification fails). A good bug report has a clear title, steps, expected vs actual result, environment, logs or screenshots, and severity.

</details>

<details>
<summary><b>Q8. How do you test a feature when there are no written requirements?</b></summary>

Talk to the PM, developers, and designers; read the code, the API contract, and similar existing features; check competitor behavior; write down your assumptions and get them confirmed. Then start with exploratory testing using heuristics (for example SFDPOT: Structure, Function, Data, Platform, Operations, Time) and turn findings into automated tests.

</details>

<details>
<summary><b>Q9. What is shift-left testing, and what is shift-right testing?</b></summary>

Shift-left: test earlier - requirement reviews, unit tests, static analysis, testing in pull requests. Shift-right: test in production - canary releases, feature flags, monitoring, synthetic checks, A/B tests, chaos engineering. FAANG teams do both; mention how you used each.

</details>

<details>
<summary><b>Q10. How do you measure test quality or test effectiveness?</b></summary>

Code coverage (line/branch) as a floor, not a goal; escaped defects (bugs found in production vs before); defect detection rate; flaky test rate; mean time to detect; test suite run time; mutation testing score (do tests fail when code is deliberately broken?).

</details>


## 2. Test automation frameworks and design

This round tests whether you can build automation that a team of 50 engineers can maintain. Draw your framework layers on the whiteboard as you answer.

<details>
<summary><b>Q11. Design a test automation framework from scratch. What layers would it have?</b></summary>

1. **Test layer:** readable test cases (JUnit/TestNG/pytest, or BDD with Cucumber where business readability matters).
2. **Business/page layer:** Page Object Model or Screenplay pattern for UI; client wrappers for APIs.
3. **Core utilities:** driver factory, waits, config loader, logging, retries, test data builders.
4. **Data layer:** test data from JSON/YAML, factories, or APIs; environment-specific configs.
5. **Reporting:** Allure or ExtentReports, screenshots and videos on failure, results pushed to a dashboard.
6. **Execution:** parallel runs (Selenium Grid, cloud grids, or containers), tagging (smoke/regression), CI integration.

Mention design principles: DRY, single responsibility, no hard-coded waits or data, tests independent of each other and of order.

</details>

<details>
<summary><b>Q12. What is the Page Object Model? What are its drawbacks?</b></summary>

Each page or component gets a class that holds its locators and actions; tests call methods like loginPage.loginAs(user) instead of touching locators. Benefits: one place to fix when the UI changes, readable tests. Drawbacks: page classes can grow huge ("god objects"), and it maps poorly to component-based SPAs. Fixes: component objects, fluent interfaces, or the Screenplay pattern.

</details>

<details>
<summary><b>Q13. What causes flaky tests, and how do you fix them?</b></summary>

**Causes:** timing and async issues, hard-coded sleeps, shared test data, test order dependency, unstable environments, third-party services, animations, non-deterministic data (time zones, random IDs), and resource limits in parallel runs.

**Fixes:** explicit or auto-waits on conditions, isolated test data created per test, mocking external dependencies, running tests in random order to expose coupling, quarantining flaky tests with a tracked ticket, and measuring flake rate per test over many runs. Never "fix" flakiness by adding blind retries alone - that hides real race-condition bugs.

</details>

<details>
<summary><b>Q14. How do you manage test data in automation?</b></summary>

Prefer creating data through APIs or database seeding at test setup and cleaning it up in teardown. Use builders/factories for readable defaults, unique IDs to avoid collisions in parallel runs, and synthetic data instead of copies of production (privacy). For read-only reference data, use a stable, versioned fixture set.

</details>

<details>
<summary><b>Q15. Data-driven vs keyword-driven vs BDD frameworks: when would you use each?</b></summary>

Data-driven: same flow, many inputs (e.g. @ParameterizedTest, pytest.mark.parametrize). Keyword-driven: non-programmers compose tests from reusable keywords (Robot Framework). BDD: Given/When/Then specs shared with product owners (Cucumber, SpecFlow). At FAANG, most teams write tests in code; BDD is used when product collaboration really happens, otherwise it adds a costly layer.

</details>

<details>
<summary><b>Q16. How do you make a test suite of 5,000 tests run in under 15 minutes?</b></summary>

Push tests down the pyramid; run in parallel across containers or shards; split by historical run time, not count; run only tests affected by the change (test impact analysis) on pull requests, and the full suite nightly; reuse login sessions or auth tokens; set up data through APIs instead of the UI; remove duplicate and low-value tests.

</details>

<details>
<summary><b>Q17. What design patterns have you used in test automation?</b></summary>

Page Object / Component Object, Factory (driver creation per browser), Singleton (config, but careful with parallel runs - use ThreadLocal for drivers), Builder (test data), Strategy (different environments or auth methods), Decorator (adding logging/retries to actions), Facade (simplifying complex flows into one call).

</details>

<details>
<summary><b>Q18. How do you review a teammate's test code?</b></summary>

Check that the test verifies one behavior with meaningful assertions; that it is independent and cleans up; no sleeps or hard-coded data; clear naming; failures give a useful message; the test sits at the right pyramid level; and it would actually fail if the feature broke.

</details>

## 3. UI automation: Selenium, Playwright, Cypress, mobile

Know one tool deeply and be able to compare it with the others.

<details>
<summary><b>Q19. Implicit, explicit, and fluent waits in Selenium: what is the difference, and which should you use?</b></summary>

Implicit wait: a global timeout for finding any element. Explicit wait: WebDriverWait until a specific condition (visible, clickable, text present). Fluent wait: an explicit wait with a custom polling interval and ignored exceptions. Use explicit waits; never mix implicit and explicit waits, because the timeouts can stack unpredictably.

</details>

<details>
<summary><b>Q20. How do you choose a locator strategy?</b></summary>

Preference order: dedicated test IDs (data-testid) &rarr; accessible roles and labels (Playwright getByRole) &rarr; stable id or name &rarr; short CSS selectors &rarr; XPath only when you must navigate by text or to a parent. Avoid absolute XPath and auto-generated classes. Best practice: agree with developers to add test IDs.

</details>

<details>
<summary><b>Q21. Selenium vs Playwright vs Cypress: compare them.</b></summary>

| Tool | Strengths | Weaknesses |
| --- | --- | --- |
| Selenium | W3C WebDriver standard, every major language and browser, huge ecosystem | Manual waits, more setup |
| Playwright | Auto-waiting, fast, Chromium/Firefox/WebKit, multiple tabs and origins, network interception, tracing, built-in parallelism; JS/TS, Python, Java, .NET | Younger ecosystem |
| Cypress | Runs in the browser, great developer experience, time-travel debugging | JS/TS only, historically weaker at multi-tab and cross-origin flows |

Pick by team language, browser needs, and app architecture.

</details>

<details>
<summary><b>Q22. How do you handle StaleElementReferenceException?</b></summary>

The DOM re-rendered after you found the element, so your reference points to a removed node. Fix: re-locate the element right before using it (store locators, not elements), wait for the re-render to finish, or wrap the action in a short retry for that specific exception.

</details>

<details>
<summary><b>Q23. How do you automate iframes, multiple windows, alerts, and shadow DOM?</b></summary>

Iframes: switchTo().frame() then switch back with defaultContent() (Playwright: frameLocator). Windows: collect window handles and switch (Playwright: context.waitForEvent("page")). Alerts: switchTo().alert().accept() (Playwright: page.on("dialog")). Shadow DOM: getShadowRoot() in Selenium 4; Playwright CSS selectors pierce open shadow roots by default.

</details>

<details>
<summary><b>Q24. How do you run UI tests across many browsers and devices?</b></summary>

Selenium Grid 4 or Dockerized browsers in CI, or cloud providers (BrowserStack, Sauce Labs, LambdaTest). Pick the browser/OS matrix from real user analytics instead of testing everything. Run the full matrix nightly and only the main browser on every pull request.

</details>

<details>
<summary><b>Q25. How would you test a file upload, a CAPTCHA, or two-factor login in automation?</b></summary>

File upload: send the file path to the input element (sendKeys / setInputFiles) instead of driving the OS dialog. CAPTCHA and 2FA: do not try to beat them - ask for a test-environment bypass, a test-only flag, fixed OTP seeds (TOTP secret) for test accounts, or log in through an API and inject the session cookie.

</details>

<details>
<summary><b>Q26. Mobile: how does Appium work, and what is different about mobile testing?</b></summary>

Appium is a server that speaks the WebDriver protocol and drives native automation frameworks (UIAutomator2/Espresso on Android, XCUITest on iOS). Native alternatives are Espresso and XCUITest directly, which are faster and less flaky. Mobile specifics: device fragmentation, OS versions, gestures, permissions, network conditions, interruptions (calls, background/foreground), battery, and app upgrades.

</details>

<details>
<summary><b>Q27. What is visual regression testing? When is it worth it?</b></summary>

Comparing screenshots against approved baselines (Percy, Applitools, Playwright toHaveScreenshot). Worth it for design-heavy pages and component libraries. Control noise by masking dynamic content, fixing fonts and viewport, and using tolerance thresholds.

</details>


## 4. API, backend, and performance testing

FAANG products are built from microservices, so expect more API questions than UI questions.

<details>
<summary><b>Q28. How do you test a REST API endpoint like POST /orders?</b></summary>

- **Functional:** valid request returns 201 with correct body and headers; the order really exists (GET it back or check the DB).
- **Negative:** missing or invalid fields &rarr; 400, no auth &rarr; 401, wrong role &rarr; 403, duplicates, oversized payloads.
- **Contract:** response matches the schema (JSON Schema/OpenAPI).
- **Non-functional:** latency, rate limits (429), idempotency (retrying with the same idempotency key does not create two orders), concurrency, and security (injection, IDOR - can user A read user B's order?).

</details>

<details>
<summary><b>Q29. Explain the common HTTP status codes and the difference between PUT, PATCH, and POST.</b></summary>

2xx success (200 OK, 201 Created, 204 No Content); 3xx redirect; 4xx client errors (400, 401, 403, 404, 409 Conflict, 422, 429); 5xx server errors (500, 502, 503, 504). POST creates (not idempotent), PUT replaces the whole resource (idempotent), PATCH updates part of it. GET, PUT, and DELETE should be idempotent.

</details>

<details>
<summary><b>Q30. What is contract testing, and why use it?</b></summary>

Consumer-driven contract testing (e.g. Pact) records what each consumer expects from a provider's API and verifies the provider against it in the provider's own pipeline. It catches breaking API changes without running slow, fragile end-to-end environments with every service deployed.

</details>

<details>
<summary><b>Q31. How do you test a service that depends on other services that are slow or unavailable?</b></summary>

Mock or stub them at the right level: in-process mocks (Mockito) for unit tests, HTTP service virtualization (WireMock, MockServer) for integration tests, and Testcontainers for real databases and queues. Keep a few true end-to-end tests against real dependencies, plus contract tests.

</details>

<details>
<summary><b>Q32. How would you test an asynchronous, event-driven system (Kafka, SQS)?</b></summary>

Publish an event and poll for the expected outcome with a timeout (Awaitility), never a fixed sleep. Test ordering, duplicate messages (consumers should be idempotent), poison messages and dead-letter queues, retries and backoff, consumer lag, and schema evolution (backward-compatible changes).

</details>

<details>
<summary><b>Q33. Load, stress, soak, and spike testing: explain each.</b></summary>

- **Load:** expected peak traffic - do we meet SLOs?
- **Stress:** beyond peak until failure - how does it break and recover?
- **Soak (endurance):** normal load for hours - finds memory leaks and resource exhaustion.
- **Spike:** a sudden jump (a sale or a viral post) - does autoscaling react in time?

Tools: JMeter, Gatling, k6, Locust.

</details>

<details>
<summary><b>Q34. Which performance metrics matter, and why look at p99 instead of the average?</b></summary>

Throughput (requests per second), latency percentiles (p50, p95, p99), error rate, and resource use (CPU, memory, connections). Averages hide the slow tail; at FAANG scale, 1% of requests can be millions of users, and one page load may call dozens of services, so tail latency compounds.

</details>

<details>
<summary><b>Q35. How do you test database changes and data pipelines?</b></summary>

Test migrations forward and rollback on a production-sized copy; check data integrity (row counts, constraints, no nulls in required fields), backward compatibility with the running app version, and query performance (explain plans). For pipelines: schema checks, data quality rules (Great Expectations), reconciliation between source and target, and late or duplicate data.

</details>

<details>
<summary><b>Q36. What basic security testing should a QA automation engineer do?</b></summary>

Cover the OWASP Top 10 at a basic level: authentication and session handling, authorization (IDOR), input validation (SQL injection, XSS), sensitive data in logs or responses, HTTPS and security headers. Add DAST scans (OWASP ZAP) and dependency scanning to CI, and work with the security team for deeper testing.

</details>

## 5. Coding and data structures

The coding bar for SDETs at FAANG is close to the software engineer bar, usually at LeetCode easy-to-medium level. After solving, always list the test cases you would write for your own function - interviewers for test roles expect it.

**Topics to cover:** arrays and strings, hash maps and sets, two pointers, sliding window, stacks and queues, linked lists, trees (BFS/DFS), basic graphs, sorting and binary search, recursion. Also expect practical tasks: parse a log file, write a test for a given function, or find the bug in code.

<details>
<summary><b>Q37. Reverse the words in a sentence ("the sky is blue" &rarr; "blue is sky the").</b></summary>

Split on whitespace, drop empty tokens, reverse, join with one space. O(n) time and space.

**Tests:** empty string, only spaces, single word, leading/trailing/multiple spaces, punctuation, Unicode.

</details>

<details>
<summary><b>Q38. Check whether a string of brackets like "({[]})" is balanced.</b></summary>

Push opening brackets on a stack; on a closing bracket, pop and check it matches; at the end the stack must be empty. O(n).

**Tests:** empty, single bracket, "(]", "(((", ")))", nested and sequential pairs, non-bracket characters.

</details>

<details>
<summary><b>Q39. Find the first non-repeating character in a string.</b></summary>

Count characters with a hash map in one pass, then scan again and return the first with count 1. O(n) time, O(k) space for k distinct characters.

**Tests:** all repeating (return none), all unique, case sensitivity, a single character.

</details>

<details>
<summary><b>Q40. Two Sum: return indices of two numbers that add up to a target.</b></summary>

One pass with a hash map of value &rarr; index; for each number, check whether target minus number is already in the map. O(n).

**Tests:** negatives, zero, duplicates (3 + 3 = 6), no solution, the same element must not be used twice.

</details>

<details>
<summary><b>Q41. Longest substring without repeating characters.</b></summary>

Sliding window with a map of last-seen index; move the left edge past the previous occurrence when you see a repeat. O(n).

**Tests:** "", "aaaa", "abcabcbb", "pwwkew", spaces and symbols.

</details>

<details>
<summary><b>Q42. Parse a server log and return the top 3 endpoints by error count (status 5xx).</b></summary>

Read line by line (streaming, not loading the whole file), parse with split or a regex, filter 5xx, count in a hash map, then take the top k with a heap (O(n log k)) or sort. Discuss malformed lines, huge files, and how you would test it with small fixture logs.

</details>

<details>
<summary><b>Q43. Merge two sorted lists, or detect a cycle in a linked list.</b></summary>

Merge: two pointers, append the smaller value, then append the remainder. O(n + m). Cycle: Floyd's tortoise and hare - slow moves 1 step, fast moves 2; if they meet, there is a cycle. O(n) time, O(1) space.

</details>

<details>
<summary><b>Q44. Level-order traversal or maximum depth of a binary tree.</b></summary>

Level order: BFS with a queue, processing one level's size at a time. Max depth: recursion 1 + max(depth(left), depth(right)), or BFS counting levels.

**Tests:** empty tree, single node, completely skewed tree (deep recursion).

</details>

<details>
<summary><b>Q45. "Here is a function that validates email addresses. Write the tests."</b></summary>

Group your cases: valid (simple, subdomains, plus-addressing, numbers), invalid (missing @, two @, missing domain, spaces, trailing dot), boundaries (maximum lengths of local part and domain), Unicode/internationalized addresses, null or empty input. Write them as a parameterized test and say which cases depend on the spec you would confirm with the PM.

</details>

**Language tip:** use the language you are fastest in. Java and Python are most common for SDET roles; know your language's collections, string handling, exceptions, and one unit-test framework well.


## 6. CI/CD, DevOps, and cloud

FAANG teams deploy many times a day, so tests must run fast and gate releases automatically.

<details>
<summary><b>Q46. Where do automated tests fit in a CI/CD pipeline?</b></summary>

- **Every pull request:** lint, static analysis, unit tests, affected integration tests (minutes).
- **After merge:** full integration and API suite, then deploy to staging.
- **Staging:** smoke and critical end-to-end tests, performance checks.
- **Production:** canary deployment with automatic rollback on error-rate or latency alarms, synthetic monitoring.
- **Nightly:** full regression, cross-browser matrix, security scans.

</details>

<details>
<summary><b>Q47. How have you used Docker and Kubernetes for testing?</b></summary>

Docker: identical test environments locally and in CI, Dockerized browsers, Testcontainers for real databases, docker-compose to start the app plus its dependencies for integration tests. Kubernetes: ephemeral per-pull-request environments, running test shards as parallel jobs, scaling Selenium Grid.

</details>

<details>
<summary><b>Q48. What are canary releases, blue-green deployments, and feature flags? How do they affect testing?</b></summary>

Canary: release to a small percentage of traffic and compare metrics before full rollout. Blue-green: two identical environments, switch traffic at once, quick rollback. Feature flags: ship code dark and turn it on per user group. Testing impact: you must test both flag states, flag combinations that matter, and the rollback path.

</details>

<details>
<summary><b>Q49. A test passes locally but fails in CI. How do you debug it?</b></summary>

Compare environments: OS, browser and driver versions, screen size and headless mode, time zone and locale, environment variables, test data, network access, parallelism, and resource limits. Collect CI artifacts (logs, screenshots, videos, Playwright traces), reproduce in the same container image locally, and check whether the failure depends on test order.

</details>

<details>
<summary><b>Q50. What should you monitor in production as a quality engineer?</b></summary>

Error rates and latency against SLOs, crash rates (mobile), business metrics (checkout conversion, sign-ups), synthetic transaction checks, and log anomalies. Link alerts to runbooks. When a bug escapes to production, write a test that would have caught it and run a blameless postmortem.

</details>

<details>
<summary><b>Q51. Which cloud basics should an SDET know?</b></summary>

Compute (EC2/GCE, Lambda/Cloud Functions), storage (S3/GCS), queues (SQS/PubSub), IAM and least-privilege test accounts, infrastructure as code (Terraform, CloudFormation) for reproducible test environments, and cost awareness for large parallel test runs.

</details>

## 7. Test strategy and system design scenarios

These open-ended rounds decide the hiring level. Use the same structure every time:

1. **Clarify:** users, scale, platforms, what is in and out of scope, what "done" means.
2. **Map the system:** components, data flow, dependencies, where it can fail.
3. **List risks and test types:** functional, integration, performance, security, accessibility, localization, reliability.
4. **Choose** what to automate and at which pyramid level.
5. **Cover** environments, test data, CI gates, monitoring, and release strategy.
6. **Prioritize:** say what you would test first if you had only one day.

<details>
<summary><b>Q52. How would you test YouTube's video upload feature?</b></summary>

Clarify formats, size limits, and platforms. Functional: supported and unsupported formats, maximum size and length, upload interrupted and resumed, metadata (title, thumbnail, privacy), processing states and notifications. Scale: many concurrent uploads, very large files, transcoding queue back-pressure. Reliability: network drops, retries, duplicate uploads. Security: malware files, copyright checks, private videos not leaking. Also: accessibility (captions), localization, mobile vs web, and monitoring of upload success rate and processing time.

</details>

<details>
<summary><b>Q53. How would you test an Amazon-style checkout flow?</b></summary>

Cart rules (quantities, out of stock, price changes during checkout), addresses, shipping options, taxes by region, coupons and gift cards, payment methods and declines, idempotency (a double-click must not charge twice), order confirmation and emails, inventory reservation under concurrency (two buyers, one item left), and refunds. Use API tests for most combinations and a few end-to-end UI journeys. Monitor checkout conversion and payment error rate in production.

</details>

<details>
<summary><b>Q54. How would you test a URL shortener (like bit.ly)?</b></summary>

Functional: create, redirect (301 vs 302), custom aliases, expiry, invalid URLs. Uniqueness and collisions at scale; behavior when the same long URL is submitted twice. Performance: redirect latency at p99 under heavy read traffic, caching. Security: open-redirect and phishing abuse, rate limiting, malicious URLs. Analytics accuracy (click counts) and data retention.

</details>

<details>
<summary><b>Q55. How would you test the Google search autocomplete box?</b></summary>

Relevance and ranking of suggestions, latency per keystroke (debouncing), special characters and very long input, many languages and right-to-left scripts, personalization vs signed-out, offensive-content filtering, keyboard navigation and screen readers, mobile vs desktop, and behavior when the suggestion service is slow or down (the search box must still work).

</details>

<details>
<summary><b>Q56. How would you test a Netflix-style video streaming player?</b></summary>

Playback start time, adaptive bitrate switching when bandwidth changes, buffering rate, seek, resume from another device, subtitles and audio tracks, DRM, many device types (TVs, consoles, phones, browsers), offline downloads, and parental controls. Use network shaping to simulate poor connections, and chaos testing for CDN or service failures. Track playback quality metrics in production.

</details>

<details>
<summary><b>Q57. How would you test a ride-sharing or food-delivery app's matching and live tracking?</b></summary>

Location accuracy and GPS drift, matching rules (nearest driver, surge pricing), real-time updates over WebSockets, the order state machine (requested &rarr; accepted &rarr; picked up &rarr; delivered, plus cancellations at each step), concurrency (two riders matched to one driver), offline and poor network handling, time zones, and payments. Simulate many mock drivers to load test.

</details>

<details>
<summary><b>Q58. You join a team with no automation and frequent production bugs. What do you do in your first 90 days?</b></summary>

- **Days 1-30:** learn the product, review recent incidents and escaped bugs, find the riskiest flows, set up smoke tests for those.
- **Days 31-60:** build a maintainable framework, add API tests, put tests in CI as a gate on pull requests, track flakiness.
- **Days 61-90:** grow coverage by risk, teach developers to write tests, define metrics (escaped defects, pipeline time) and report progress.

Show impact with numbers.

</details>

<details>
<summary><b>Q59. How would you test a machine-learning feature, such as a recommendation model?</b></summary>

Model metrics offline (precision, recall) against a fixed evaluation set; data validation for training and serving inputs; checks for training/serving skew; fairness and bias across user groups; edge cases (new users with no history); latency of inference; A/B tests in production; and monitoring for model drift over time.

</details>


## 8. Behavioral and leadership questions

A weak behavioral round can sink strong technical rounds, especially at Amazon. Prepare 8-10 real stories in STAR form (Situation, Task, Action, Result), say "I" not "we", and end every story with a number (bugs reduced, minutes saved, coverage gained).

| Company | What they look for |
| --- | --- |
| Amazon | The Leadership Principles, asked in every round: Customer Obsession, Ownership, Dive Deep, Bias for Action, Insist on the Highest Standards, Deliver Results, Earn Trust, Have Backbone; Disagree and Commit |
| Google | "Googleyness" and leadership: comfort with ambiguity, collaboration, doing the right thing for users, learning from failure |
| Meta | Moving fast with impact, direct feedback, handling conflict, owning outcomes end to end |
| Netflix | Its culture memo: freedom and responsibility, candor, high performance, good judgment with little process |
| Apple | Craft and attention to detail, cross-functional collaboration, discretion with confidential work |

<details>
<summary><b>Q60. Tell me about a critical bug you found. How did you find it, and what happened?</b></summary>

Show your method (exploratory heuristic, log analysis, a test you designed), the user impact you prevented, how you communicated it, and what you changed so that class of bug cannot return. *(Customer Obsession, Dive Deep.)*

</details>

<details>
<summary><b>Q61. Tell me about a time you disagreed with a developer or PM about releasing with known bugs.</b></summary>

Show that you used data (severity, user impact, workarounds), proposed options (feature flag, fix-forward, release notes), and either persuaded them or disagreed and committed respectfully. *(Have Backbone; Disagree and Commit.)*

</details>

<details>
<summary><b>Q62. Describe a time you improved a process or a test framework significantly.</b></summary>

Before and after numbers matter: e.g. "cut regression run time from 4 hours to 25 minutes by parallelizing and moving 60% of UI tests to the API layer." Explain why you chose that change and how you got the team to adopt it. *(Invent and Simplify, Deliver Results.)*

</details>

<details>
<summary><b>Q63. Tell me about a time a bug you missed reached production.</b></summary>

Own it without blaming. Describe the impact, how you helped fix it quickly, the root cause of the gap in testing, and the lasting fix (new test, monitoring, process). *(Ownership, Learn and Be Curious.)*

</details>

<details>
<summary><b>Q64. Tell me about a time you had to deliver under a very tight deadline.</b></summary>

Show risk-based prioritization: what you tested deeply, what you deliberately skipped and why, how you communicated the remaining risk, and the outcome. *(Bias for Action, Deliver Results.)*

</details>

<details>
<summary><b>Q65. Tell me about a time you worked with ambiguous requirements.</b></summary>

Show how you asked questions, wrote down assumptions, built a quick prototype or exploratory charter, and got alignment early. *(Google values this highly.)*

</details>

<details>
<summary><b>Q66. How have you mentored others or raised the quality culture on your team?</b></summary>

Examples: taught developers to write tests, created testing guidelines, ran bug bashes, added quality metrics to team reviews. Show influence without authority.

</details>

<details>
<summary><b>Q67. Why this company, and why QA automation?</b></summary>

Connect a specific product or engineering challenge at that company to your skills. Show that you see quality engineering as engineering that protects users at scale, not as a step toward leaving testing.

</details>

## 9. Questions to ask, and an 8-week prep plan

**Good questions to ask your interviewers**

- How is quality owned on this team - do developers write tests, or does a separate QA team?
- What does the test pyramid look like today, and what would you most like to improve?
- How long does the CI pipeline take, and how do you handle flaky tests?
- How do you measure the impact of a quality engineer here?
- What did the last major production incident teach the team?
- What does success look like in this role after 6 months?

**8-week prep plan** (about 2 hours on weekdays, more on weekends)

| Week | Focus | Target |
| --- | --- | --- |
| 1 | Testing fundamentals (section 1), your resume stories | Answer Q1-Q10 out loud without notes |
| 2 | Coding: arrays, strings, hash maps | 20 easy problems, with test cases for each |
| 3 | Coding: stacks, queues, linked lists, two pointers, sliding window | 15 easy + 5 medium problems |
| 4 | Coding: trees, BFS/DFS, sorting, binary search | 15 medium problems; timed 45-minute sessions |
| 5 | Framework design and UI automation (sections 2-3) | Build a small Playwright or Selenium framework on GitHub |
| 6 | API, performance, CI/CD (sections 4 and 6) | Add API tests, a k6 load test, and a GitHub Actions pipeline to that project |
| 7 | Test strategy scenarios (section 7) | Practice 2 scenarios a day out loud, 30 minutes each |
| 8 | Behavioral (section 8), mock interviews | 3 full mock loops with a friend or a mock-interview platform |

**Final checklist**

- [ ] 8-10 STAR stories written, each with a measurable result
- [ ] 75+ coding problems solved in your main language
- [ ] One automation project on GitHub you can walk through
- [ ] Can draw your current or past framework architecture in 5 minutes
- [ ] Practiced at least 5 "how would you test X" scenarios out loud
- [ ] Researched each company's values and products before its interview
- [ ] Prepared 3-4 questions for each interviewer

---

*Contributions welcome: open a pull request with new questions or better answers.*
