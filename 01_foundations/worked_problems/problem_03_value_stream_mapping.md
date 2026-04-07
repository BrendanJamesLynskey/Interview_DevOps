# Problem 03: Value Stream Mapping

## Problem Statement

A SaaS company reports that it takes an average of 4 weeks from the time a developer starts working on a feature to when it reaches production. The engineering team believes the problem is slow CI builds, but leadership suspects the bottleneck is elsewhere. You have been asked to conduct a value stream mapping exercise and propose improvements to reduce the end-to-end lead time to under one week.

---

## Worked Solution

### Step 1: Identify the Value Stream Boundaries

Define the scope of the value stream:
- **Start**: Developer picks up a feature from the backlog
- **End**: Feature is live in production and verified by monitoring
- **Value**: A working feature available to end users

### Step 2: Map the Current State

Walk through the process with representatives from each team involved. For each step, record processing time (PT), wait time (WT), and percentage complete and accurate (%C&A).

```
Backlog --> Development --> Code Review --> CI Build --> QA Testing
    --> Staging Deploy --> UAT Sign-off --> Prod Deploy --> Verification
```

| Step | Processing Time | Wait Time | %C&A | Notes |
|---|---|---|---|---|
| 1. Backlog grooming | 2 hours | 3 days | 80% | Features wait for sprint planning |
| 2. Development | 3 days | 0 | 85% | Active coding work |
| 3. Code review | 2 hours | 2 days | 70% | Reviews queue up, rework needed |
| 4. CI build and test | 45 minutes | 0 | 95% | Automated, but queues at peak |
| 5. QA manual testing | 2 days | 3 days | 60% | QA team is shared, features queue |
| 6. Staging deployment | 30 minutes | 1 day | 90% | Waiting for shared staging env |
| 7. UAT sign-off | 1 hour | 3 days | 85% | Product manager availability |
| 8. Production deployment | 1 hour | 2 days | 95% | Weekly deployment window |
| 9. Verification | 30 minutes | 0 | 95% | Smoke tests post-deploy |

**Summary:**
- Total processing time: approximately 6 days
- Total wait time: approximately 14 days
- Total lead time: approximately 20 working days (4 weeks)
- Wait time accounts for 70% of total lead time

### Step 3: Identify Bottlenecks

The value stream map reveals that the CI build (45 minutes) is not the bottleneck. The major bottlenecks are:

1. **QA manual testing** (3 days wait + 2 days processing): The shared QA team creates a queue. The 60% C&A rate means 40% of features need rework after QA, creating loops.

2. **UAT sign-off** (3 days wait): Product manager is not available when features are ready for review, creating a scheduling bottleneck.

3. **Batched deployments** (2 days wait): The weekly deployment window means features wait an average of 2 days for the next window.

4. **Code review delays** (2 days wait): Reviews are not prioritised, and the 70% C&A rate indicates frequent rework cycles.

### Step 4: Design the Future State

Target each bottleneck with specific improvements:

**Bottleneck 1: QA Testing**

- Shift testing left: increase automated test coverage to reduce reliance on manual QA
- Add automated integration tests and E2E tests to the CI pipeline
- Embed QA engineers in development teams rather than maintaining a separate QA team
- Implement risk-based testing: not every feature needs full manual regression
- Target: reduce QA wait to 0 (embedded), reduce QA processing to 4 hours (focused exploratory testing)

**Bottleneck 2: UAT Sign-off**

- Deploy features to staging behind feature flags and notify the product manager asynchronously
- Implement preview environments that product managers can access on their own schedule
- For low-risk changes, replace UAT with automated acceptance tests
- Target: reduce UAT wait from 3 days to same-day

**Bottleneck 3: Batched Deployments**

- Replace weekly deployment windows with on-demand deployments
- Implement automated canary deployments with rollback
- Use feature flags to decouple deployment from release
- Target: reduce deployment wait from 2 days to 0

**Bottleneck 4: Code Review**

- Establish a team norm that reviews are addressed within 4 hours
- Use smaller pull requests (under 400 lines) to reduce review time
- Implement automated code quality checks (linting, static analysis) to reduce review burden
- Target: reduce review wait from 2 days to 4 hours

### Step 5: Project the Future State Metrics

| Step | Processing Time | Wait Time | Notes |
|---|---|---|---|
| 1. Backlog | 1 hour | 0 | Continuous flow, no sprint batching |
| 2. Development | 2 days | 0 | Smaller features, less rework |
| 3. Code review | 1 hour | 4 hours | Team norm, smaller PRs |
| 4. CI build and test | 45 min | 0 | Enhanced automated tests |
| 5. Automated + exploratory QA | 4 hours | 0 | Embedded QA, mostly automated |
| 6. Staging deployment | 10 min | 0 | Automated, ephemeral environments |
| 7. UAT / acceptance | 1 hour | 4 hours | Async review, automated acceptance |
| 8. Production deployment | 10 min | 0 | On-demand, automated canary |
| 9. Verification | 15 min | 0 | Automated health checks |

**Future state summary:**
- Total processing time: approximately 3 days
- Total wait time: approximately 1 day
- Total lead time: approximately 4 working days
- Reduction: from 20 days to 4 days (80% improvement)

### Step 6: Prioritise Improvements by Impact and Effort

| Improvement | Impact | Effort | Priority |
|---|---|---|---|
| On-demand deployments | High (saves 2 days) | Medium | 1 |
| Code review norms | High (saves 2 days) | Low | 1 |
| Embed QA in teams | High (saves 3 days) | Medium | 2 |
| Increase test automation | High (saves 2 days) | High | 2 |
| Async UAT process | Medium (saves 3 days) | Low | 1 |
| Ephemeral environments | Medium (saves 1 day) | Medium | 3 |

### Step 7: Establish Ongoing Measurement

- Track lead time, processing time, and wait time for each stage continuously
- Use tools like Jellyfish, LinearB, or custom dashboards to visualise the value stream
- Repeat the value stream mapping exercise quarterly to identify new bottlenecks
- Share metrics transparently with all teams to maintain focus on flow

The key insight from this exercise is that the engineering team's intuition about CI build times was wrong. The actual bottlenecks were organisational (shared QA team, batched deployments, scheduling dependencies) rather than technical. Value stream mapping provides data to challenge assumptions and focus improvement efforts where they will have the greatest impact.
