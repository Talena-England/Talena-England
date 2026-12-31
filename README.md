### Talena England

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="2026-stats-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="2026-stats-light.svg">
  <img alt="2026 in numbers: 694 commits, 503 deployments, 28 repos touched, 298 tickets completed" src="2026-stats-light.svg">
</picture>

#### Projects I'm proud of

<details>
<summary><b>Watchdog</b> · Otto's internal home for automated test results</summary>
<br>

Every automated test suite at Otto reports its runs in from CI, and Watchdog turns them into one place to see what's passing, what's flaky and what actually broke. I led its rebrand and built most of what it does today: automatic failure triage, lane-only failure callouts, flaky and broken tests that file their own tickets (which retired our Slack failure alerts), starting runs from the UI, feature coverage, test documentation, a redesigned run detail page and dark mode.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/watchdog/history-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="assets/watchdog/history-light.png">
  <img alt="Watchdog test history: recent E2E runs with their lane, author, ClickUp ticket and status" src="assets/watchdog/history-light.png">
</picture>

<details>
<summary>More screenshots</summary>
<br>

<table>
  <tr>
    <td colspan="2"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/watchdog/detail-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="assets/watchdog/detail-light.png">
  <img alt="Test run detail page: pass and fail counts, an automatic Flaky Test tag with its reason, and failures only seen on this lane" src="assets/watchdog/detail-light.png">
</picture><br><sub>Run detail: auto failure reason and lane-only failures</sub></td>
  </tr>
  <tr>
    <td width="50%"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/watchdog/filtered-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="assets/watchdog/filtered-light.png">
  <img alt="Test history filtered to auto-tagged runs that nobody has confirmed yet" src="assets/watchdog/filtered-light.png">
</picture><br><sub>Test history, filtered to auto-tagged runs</sub></td>
    <td width="50%"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/watchdog/reports-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="assets/watchdog/reports-light.png">
  <img alt="Reports tab charting test runs by status and failed runs by reason" src="assets/watchdog/reports-light.png">
</picture><br><sub>Reports: runs by status, failures by reason</sub></td>
  </tr>
  <tr>
    <td width="50%"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/watchdog/coverage-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="assets/watchdog/coverage-light.png">
  <img alt="Feature coverage tab showing covered, partial and missing feature areas" src="assets/watchdog/coverage-light.png">
</picture><br><sub>Feature coverage and gaps</sub></td>
    <td width="50%"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/watchdog/docs-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="assets/watchdog/docs-light.png">
  <img alt="Documentation tab listing documented tests by feature with their tags" src="assets/watchdog/docs-light.png">
</picture><br><sub>Test documentation by feature</sub></td>
  </tr>
</table>

</details>

<sub>Screenshots run on made-up demo data. Watchdog is internal, so its code and data stay private.</sub>

</details>

<details>
<summary><b>QA skills for Claude Code</b> · AI workflows that help Otto's QA team test faster</summary>
<br>

Otto's engineering team shares a workspace of Claude Code skills. I built most of its QA side: four skills I created and two I extended. Together they take a ticket from the first read through to a verified fix.

| Skill | What it does | My part |
|---|---|---|
| **Write QA notes** | Drafts a ticket's testing steps in the team's QA format | Created |
| **QA task research** | Finds every branch, PR and code change behind a ticket and explains it before testing starts | Created |
| **Fix E2E tests** | Traces a failing CI run or Playwright trace to its root cause and a fix, then checks the fix on fresh runs instead of retries | Created |
| **Write E2E test** | Writes new Playwright tests that follow each suite's own patterns | Created |
| **Manual verification** | Runs a QA plan step by step and records pass/fail with screenshots | Added a Flow browser driver (including two-user scenarios), a blind QA pass, and an approval gate for test data |
| **Verify test coverage** | Compares a ticket's changes against unit and E2E tests and names the gaps | Connected it to Watchdog's feature coverage |

I also made all of them work with both of Otto's E2E suites, and I keep their docs in step with how the suites actually run.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/qa-skills/manual-verification-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="assets/qa-skills/manual-verification-light.png">
  <img alt="Manual verification run record: seven scenarios with expected and actual results, one failed double-submit check, and a verdict with the blind-pass agreement" src="assets/qa-skills/manual-verification-light.png">
</picture>

<sub>A manual verification run record, on made-up demo data. The workspace is internal, so its code stays private.</sub>

</details>

<details>
<summary><b>Sir Tests-a-lot</b> · Slack bot that starts E2E test runs</summary>
<br>

I built Sir Tests-a-lot so anyone at Otto can start an E2E run without leaving Slack. Type `/run-tests` with a QA lane, a test suite, an e2e-tests branch and the ClickUp ticket, and the bot kicks off the run in GitHub Actions and replies in the channel with a link to it. Everything is optional: a bare `/run-tests` runs the full suite on the demo lane.

```
/run-tests --lane=qa12 --tests=client-connection --branch=main --ticket=https://app.clickup.com/t/abc123
```

It checks Slack's request signature before doing anything, answers inside Slack's three-second window and starts the run in the background, and replies with the valid suites if you ask for one that doesn't exist. Its run-starting code later became the **Start test run** button in Watchdog.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/sir-tests-a-lot/sir-tests-a-lot-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="assets/sir-tests-a-lot/sir-tests-a-lot-light.png">
  <img alt="Slack channel: a /run-tests command, Sir Tests-a-lot replying that it is starting the E2E run with the lane, suite, branch and ticket, then a message only the requester sees with the link to the GitHub Actions run" src="assets/sir-tests-a-lot/sir-tests-a-lot-light.png">
</picture>

<sub>A mock of the bot's replies, on made-up demo values. Watchdog is internal, so the bot's code stays private.</sub>

</details>

<details>
<summary><b>QA in Optimus</b> · a QA workflow where AI workers research, plan and run the tests</summary>
<br>

I built the QA flow in Optimus, Otto's dashboard for AI-assisted work. A tester opens the QA tab and sees every ticket waiting for QA on one board. For each ticket, workers read the ticket and its pull requests, write a test plan, and run the automated checks on a QA lane. The tester reviews the plan, does the checks that need a person, and presses Pass or Fail, which moves the ClickUp ticket for them. They can also ask a question about the ticket in a Claude session, request a full send, and see their own and the team's numbers (rounds, sends back, tickets fixed by QA).

Tests need real records, so I added **My test data** to Optimus Settings. Any signed-in user, QA or developer, can pick the clinics, users, pet parents and pets that workers should use first, and save up to 10 rules that match records across clinics, such as a clinic name that contains a word or an email that starts a certain way. Workers use a person's own picks first, then their rules, then the shared Test data doc. When a plan needs a record nobody has, it is flagged in the plan review with a plain description of what is missing and a link straight to My test data.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/qa-in-optimus/board-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="assets/qa-in-optimus/board-light.png">
  <img alt="QA board with columns for full send requests, ready for QA and in testing, and a ticket detail with Your checks, Pass, Fail and Ask about this ticket" src="assets/qa-in-optimus/board-light.png">
</picture>

<details>
<summary>More screenshots</summary>
<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/qa-in-optimus/test-data-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="assets/qa-in-optimus/test-data-light.png">
  <img alt="My test data in Optimus Settings: picked clinic, user, pet parent and pet records, saved rules that match by clinic name or email, and a form to add a rule" src="assets/qa-in-optimus/test-data-light.png">
</picture><br><sub>Add test data once and every test run uses it</sub>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/qa-in-optimus/plan-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="assets/qa-in-optimus/plan-light.png">
  <img alt="Test plan review: three checks need the tester, one flagged as missing test data with a link to My test data, and six automated checks ready to approve" src="assets/qa-in-optimus/plan-light.png">
</picture><br><sub>A missing record is flagged before the run starts, not discovered halfway through</sub>

</details>

<sub>Mocks on made-up tickets and records. Optimus is internal, so its code stays private.</sub>

</details>

<details>
<summary><b>Testing knowledge base</b> · how each Otto feature works and how to test it</summary>
<br>

I started Otto's testing knowledge base so that anyone testing a feature, or any AI agent helping them, can read how it works first. It started as pages scattered across Notion. I moved them into one repo with a page per feature area (40 now), then added a regression checklist for 34 of them and a decision diagram for 26, each drawn from the code instead of from memory. Every page has the same short layout: how it works, how to test it, what to watch out for, and the decisions behind it. A test data page lists the demo clinics and logins to use, and says where the passwords live instead of what they are.

Docs pull requests merge on their own once an AI review comes back clean, and a deploy opens its own docs update when it changes a feature, so the pages stay current without anyone chasing them. The Optimus dashboard reads the repo and shows the pages to the team.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/knowledge-base/area-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="assets/knowledge-base/area-light.png">
  <img alt="Knowledge base page for a made-up Visit reminders area, with a sidebar of areas and sections for how it works, how to test and what to watch out for" src="assets/knowledge-base/area-light.png">
</picture>

<details>
<summary>More screenshots</summary>
<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/knowledge-base/diagram-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="assets/knowledge-base/diagram-light.png">
  <img alt="Decision diagram for a made-up reminder rule: yes and no branches ending in skip, wait, send text and email, or send email only" src="assets/knowledge-base/diagram-light.png">
</picture><br><sub>A decision diagram: every branch is a rule a tester can check</sub>

</details>

<sub>Mocks on made-up areas and rules. The knowledge base is internal, so its content stays private.</sub>

</details>

<details>
<summary><b>Android mobile tests</b> · daily end-to-end runs of Otto's two mobile apps</summary>
<br>

Otto's two mobile apps, the pet parent app and the Scribe recording app, had no automated tests, so they were checked by hand on a phone. I built end-to-end tests that run on an Android emulator in GitHub Actions: the pet parent app covers signing in, opening a visit from a link, photo upload, video preview and offline behavior, and Scribe covers signing in, creating an appointment, picking a template, and recording, pausing and resuming. They run every morning, on demand, and on pull requests to either app, and the results report into Watchdog like every other suite.

Most of the work was making it reliable on a cloud emulator: picking an emulator image that doesn't restart the app mid-test, retrying flaky downloads, caching builds so a full run takes about 15 minutes, and proving each fix on fresh runs instead of retries. iOS is the next step.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/android-tests/run-results-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="assets/android-tests/run-results-light.png">
  <img alt="Daily Android run for a made-up pet parent app: a phone showing a pet and next visit, and a results table with five passed flows and one failed video preview" src="assets/android-tests/run-results-light.png">
</picture>

<sub>A mock of a run, on made-up demo data. The apps and tests are internal, so their code stays private.</sub>

</details>
