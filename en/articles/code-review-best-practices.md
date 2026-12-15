---
title: How to Make Code Review More Effective in the AI Era
lang: en
kind: article
translation_id: code-review-best-practices
description: Practices for improving human and AI code review, avoiding unnecessary changes, and improving code quality.
---

# How to Make Code Review More Effective in the AI Era

With AI, we can write more code in the same amount of time. But someone still needs to check that it solves the right problem and does not create new ones. How can we make code review more useful, regardless of whether a human or an LLM performs it?

This article brings together practices that help you find more real problems, avoid unnecessary changes, and improve code quality. Many of them have been familiar to engineers for years, but they have become even more relevant with the rise of AI.

## For those who don't like reading long articles

- Define shared standards for code style and quality.
- Automate deterministic checks: linters, static analysis, and independent tests.
- Choose a reviewer with stronger review skills in the relevant domain.
- When reviewers have comparable expertise, choose a model from a different family.
- Perform reviews in an independent context.
- Require evidence for every reported problem.
- Separate finding problems from fixing them. Classify review findings.
- Involve multiple independent reviewers for critical changes.
- Include a review by a Senior Engineer: humans have more context and are better at weighing business priorities.

The recommendations are ordered by their implementation priority within a project. This is not a universal ranking measured in a single study: different teams will have different problems.

## 1. Agree on what good code looks like

Here is a familiar situation: a Pull Request comment comes down to "this would be better written a little differently." The code works, it is easy to read, and the tests pass, but the reviewer prefers another implementation. We spend time rewriting it without making the product any better.

There is a similar problem with LLMs: Claude writes the code, GPT suggests rewriting it, and Claude restores the previous implementation during the next review. Not because of a bug, but because the models have different preferences.

In [CROCODIL: Cross-Model Code Editing with LLMs (2026)](https://aclanthology.org/2026.findings-emnlp.1362/), models made unnecessary changes more often to code written by other models than to their own. The authors reduced this effect by fine-tuning a model: its reward depended on the size of the edit, successful builds, and tests. The impact of a shared style guide was not measured separately.

Start with shared rules, not with choosing an AI model. Agree on naming conventions, code structure, architectural principles, requirements for tests, security, and error handling. Automate the verification of formalized rules.

This also aligns with [Google's Code Review guidelines](https://google.github.io/eng-practices/review/reviewer/standard.html): technical facts and shared standards matter more than personal preferences.

**What this gives us:** less overcorrection, fewer debates about style, and fewer comments that do not improve the code.

## 2. Make code quality checks deterministic wherever possible

If a linter can clearly identify a broken rule, why spend an engineer's time or LLM tokens looking for that violation? If a function's behavior can be verified with a test, why rely only on whether the code looks correct to a reviewer?

A deterministic check produces a reproducible result when given the same inputs, tool versions, configuration, and execution conditions. Unlike subjective review, it allows us to verify specific properties of code against predefined rules.

A project should use:

- **Formatter and Linter:** formatting, style rules, and common code problems (for example, Prettier and ESLint).
- **Type Checker and Static Analysis:** type errors, violations of technical rules, and some security risks (for example, TypeScript and SonarQube).
- **Unit, Integration, and E2E Tests:** verification of business logic, interactions between components, and system behavior from the user's perspective.
- **CI Quality Gates:** mandatory execution of these checks before merging and again after fixes.

Independent tests are especially important. If an LLM misunderstands a requirement and writes both the code and the tests based on the same assumption, CI can be green even though the product works incorrectly. For important business logic, define the expected behavior from the original requirements independently of the implementation, involving another engineer, QA, or a separate AI agent. The reviewer can run tests, but should not change the expected results just to make them pass.

[Reassessing One-Round Test-Time Refinement for Code Generation (2026)](https://www.mdpi.com/2673-2688/7/9/353) compared seven models across three benchmarks. Each model refined its own code in two ways: after self-review without executing the code (the Self-Refine method), and based on test results.

| Approach | Improved | Unchanged | Worsened |
| --- | ---: | ---: | ---: |
| Self-review without code execution | 4 | 1 | 16 |
| Refinement based on test results | 16 | 5 | 0 |

Each row covers 21 model-benchmark combinations, not individual tasks. Objective feedback significantly improved the effectiveness of the fixes.

Green CI does not guarantee that there are no defects: linters check only the defined rules, and tests cover only the scenarios included in them. Flaky tests also need to be fixed. Human and AI reviews remain necessary for evaluating architecture, checking whether requirements are fully covered, and finding problems beyond automated checks.

**What this gives us:** fewer false positives, false negatives, unnecessary style debates, and regressions. Most importantly, we get an independent way to verify the work of both the author and the reviewer.

## 3. Choose a reviewer who is good at reviewing

Just because a model is good at writing React components does not mean it is good at finding caching problems, race conditions, or API vulnerabilities. The same applies to humans: a good Frontend Engineer will not necessarily be a good reviewer of changes to a distributed database.

When choosing a model for review, do not simply pick the most expensive or largest one. Look at benchmarks that specifically measure the ability to find errors, preferably in tasks similar to yours.

[CriticBench (ACL, 2024)](https://aclanthology.org/2024.findings-acl.91/) compared 17 LLMs across 15 task datasets. Stronger models were generally better at critiquing weaker ones, and specialized training improved review performance. Self-review ability did not always improve alongside general competence.

In the Microsoft and MIT study [Is Self-Repair a Silver Bullet for Code Generation? (ICLR, 2024)](https://www.microsoft.com/en-us/research/publication/is-self-repair-a-silver-bullet-for-code-generation/), feedback from GPT-4 helped GPT-3.5 fix code more effectively. There was no need to change model families.

Test several models on old Pull Requests with known defects. How many problems did they find (Recall)? How many findings were valid (Precision)? Did they miss any critical defects? How much does the review cost? This is more useful than a ranking in a general coding benchmark.

**What this gives us:** fewer missed defects (False Negatives) and incorrect findings (False Positives).

## 4. Try a model from a different family

If two colleagues have worked on the same projects for years and are used to solving problems in the same way, they may miss the same errors. An engineer with a different background may notice something they overlooked.

The same applies to models. Models from the same family may have similar approaches, preferences, and weaknesses. Some of them also tend to rate responses from models in their own family more favorably. This is called **Family Bias**.

[Play Favorites (2025)](https://arxiv.org/abs/2508.06709) found Family Bias in some models. [When Does Verification Pay Off? (2025–2026)](https://arxiv.org/abs/2512.02304) compared 37 models across nine benchmarks and found benefits of cross-family verification. Both studies mainly deal with evaluating responses and reasoning, rather than production code.

In practice, if Claude wrote the code, you can try GPT or Gemini as the reviewer. But if Claude is significantly better at finding problems in your domain, there is no point in replacing it with a weaker model just for the sake of independence.

**What this gives us:** a different perspective on the solution and a lower risk of Family Bias and Shared Blind Spots.

## 5. Give the reviewer a chance to form an independent opinion

The author presents a Pull Request and immediately explains why the solution is optimal, why there are no performance problems, and why all edge cases are covered. Even an experienced reviewer may unconsciously evaluate the code through the lens of these claims.

Similarly, when an LLM is asked to review code in a chat where it has just justified its own solution, it continues working with its previous assumptions instead of performing an independent analysis.

This is why we need **Context Isolation**: a new session or a separate agent. Provide the task, code, constraints, standards, and test results, but not the generation history, the author's self-assessment, or other reviewers' conclusions. Give human reviewers time to examine the changes independently before discussing them.

There is no need to hide important technical context. If a solution was chosen because of limitations of a third-party API, the reviewer should know about them. We want to isolate subjective assessments, not useful information.

Context Isolation is a way to reduce the risk of bias, not a guarantee of improvement.

**What this gives us:** a lower risk of Anchoring Bias and Confirmation Bias.

## 6. Ask reviewers to demonstrate the problem, not just expect us to believe it

Imagine an AI review comment: "This function may cause performance issues. I recommend optimizing it." What should we do with this finding? What exactly is the problem? Under what conditions does it occur? Does it even exist in our project?

A concrete scenario is much more useful: for example, when loading a list of 1,000 items, we make 1,000 additional database queries even though we could retrieve the necessary data with a single query. Now we have something to verify, discuss, and fix.

Require both AI and human reviewers to support their findings with a test, requirement, reproduction scenario, static analysis, measurement, or technical argument. Label a suspicion as a suspicion. If there are no problems, `No findings` is a perfectly valid result.

As the study on automated checks in section 2 shows, objective feedback helps us not only find a problem but also verify whether the proposed fix actually improved the code.

Of course, not every architectural problem can be immediately demonstrated with a unit test. Even then, the reviewer should explain under what conditions the problem will occur and what its consequences will be.

**What this gives us:** fewer false positives, unnecessary changes, and debates about imaginary problems.

## 7. Do not let the reviewer automatically rewrite everything they dislike

We should separate two tasks: finding a problem and fixing it. They are not the same thing. A reviewer can correctly identify a defect and propose the wrong way to fix it. Or they can find no defect at all but rewrite half a component for the sake of a questionable improvement.

This is especially important when an AI reviewer applies fixes itself. In [Cross-Model LLM Code Review (2026)](https://arxiv.org/abs/2607.21656), the reviewer did not write comments but returned the final code directly. When Codex reviewed Claude's code, it fixed 3 solutions and broke 13, reducing the success rate from 91.4% to 82.8%.

The process can work like this: first, the reviewer returns a list of findings. Then a human or a separate agent validates them and decides which ones should be fixed. Only after that do we make changes and run the tests.

To avoid mixing real defects with ideas for the future, classify each finding by type and priority.

| Type | What it means |
| --- | --- |
| Issue | A real problem: a bug, a violated requirement, or a security or reliability risk. |
| Improvement | The code works, but it could be improved. |
| Code style | A finding related to agreed style and formatting rules. |

| Priority | What it means |
| --- | --- |
| Critical | For example, data loss, a critical vulnerability, or system failure. |
| High | A significant problem with functionality, reliability, or an important requirement. |
| Medium | A problem with a noticeable but limited impact. |
| Low | A minor problem or a suggested improvement. |

Not every comment should block a Pull Request. A clear variable name that follows the standards does not need to be changed just because the reviewer prefers a different one. At the same time, an authorization problem remains critical even if it can be fixed with a single line of code.

**What this gives us:** less Overcorrection, Scope Creep, and fewer regressions after review.

## 8. Involve multiple reviewers for important changes

Do we need to run three different AI models to review a change to a button label? Probably not. But if we are changing authorization, payments, or performing a data migration, an additional independent review may cost much less than a missed defect.

There is an interesting advantage to using different models. In [When Does a Second Model Help? (2026)](https://arxiv.org/abs/2610.01471), researchers prepared 30 artifacts (code, technical documentation, and presentation scripts) with 150 artificially introduced errors. All artifacts were created by one model and then reviewed in new sessions.

| Combination | Errors found |
| --- | ---: |
| Two reviews by the author model | 42.7% (64 out of 150) |
| One review by the author model and one by a different model | 56.7% (85 out of 150) |

The pair involving a different model found 14 percentage points more errors (adjusted p = 0.006). However, the study did not establish an advantage over two reviews by an external model, and the sample size was small.

In [Replacing Judges with Juries (2024)](https://arxiv.org/abs/2404.18796), a group of smaller models from different families produced evaluations that aligned more closely with human judgments than those of a single powerful model. The study focused on evaluating responses, not code defects.

For risky changes, involve independent reviewers. Combine their findings, remove duplicates, and verify the evidence. Do not vote on whether a defect exists: if one reviewer finds a real vulnerability and two others miss it, the vulnerability does not disappear.

**What this gives us:** a better chance of finding errors that the first reviewer missed.

## 9. Include a review by a Senior Engineer

The AI reviewer found no problems, and CI is green. Can we merge without a human? For a small documentation fix, probably yes. For important changes, no.

No matter how capable a model is, it always has less context than a human. The model sees the diff, part of the repository, and the prompt. A Senior Engineer remembers why a module was written in a particular way, what incidents have already happened, and what was promised to the customer. Much of this knowledge is not documented anywhere.

A human is also better at weighing which requirements matter more when they conflict, and deciding what level of risk is acceptable to the business. A model can list risks, but a human is responsible for the decision.

In the Microsoft Research study [(When) Should a Software Factory be Lights-off? (2026)](https://arxiv.org/abs/2610.13668), AI reviewers were tested on 1,800 tasks with real defects. Results were worse on private corporate repositories: only 22.8% of defects were visible in the diff itself, compared with 46.1% in GitHub projects. Humans found around half of the defects on their own and 82.1% together with the best-performing agent. For important changes, the authors recommend leaving the final decision to an accountable human.

In [From Industry Claims to Empirical Reality (MSR, 2026)](https://arxiv.org/abs/2604.03196), Pull Requests reviewed only by AI agents reached merge in 45.2% of cases, compared with 68.4% after human review. This is a correlation, not evidence of causation.

In practice, AI performs the first pass, and a Senior Engineer reviews what the model cannot see: business goals, architectural consequences, and risks.

**What this gives us:** context that is not available in the repository, well-considered business decisions, and a human accountable for the final decision.

## Why is code review sometimes ineffective in the first place?

Humans and LLMs have limitations that will not disappear just because we ask them to review code more carefully. Here are a few to keep in mind:

- **Blind Spots.** We do not always notice things we do not know enough about. For example, a reviewer may be excellent at checking business logic but miss a race condition.
- **Shared Blind Spots.** Two reviewers may miss the same problem because they have similar knowledge or are used to solving tasks in the same way.
- **Confirmation Bias.** Instead of trying to disprove the correctness of a solution, we look for arguments that support it. For example, we only check scenarios where the code is expected to work.
- **Self-Preference Bias.** We are more likely to agree with a solution we created ourselves. In LLMs, this can appear as an overly favorable evaluation of their own responses.
- **Family Bias.** A model may rate the results of other models from the same family more favorably.
- **Anchoring Bias.** An initial assessment influences further analysis. For example, the author's statement that "all edge cases have been checked" may cause the reviewer to pay less attention to them.
- **Overcorrection.** We change more than necessary. Sometimes we even break something that previously worked.

Self-Preference Bias in LLMs was studied in [LLM Evaluators Recognize and Favor Their Own Generations (NeurIPS, 2024)](https://arxiv.org/abs/2404.13076), and Confirmation Bias in human software testing was studied in [Confirmation Bias and Time Pressure (IEEE TSE, 2023)](https://eprints.gla.ac.uk/394737/). We should not assume that humans and LLMs have identical psychological mechanisms, but the practical consequences for code review may be similar.

## Why is reviewing your own code not enough?

**When the author and reviewer are the same person, they share the same blind spots.** If an engineer misunderstood the API requirements, reading the code again may only reinforce their incorrect assumptions. Confirmation Bias and Self-Preference Bias make this problem worse.

The situation is similar with LLMs. Asking a model to "now review your own work" does not give it new knowledge, test results, or an independent perspective. The model may repeat the same incorrect conclusions or even break correct code.

In [Large Language Models Cannot Self-Correct Reasoning Yet (ICLR, 2024)](https://arxiv.org/abs/2310.01798), self-correction without external feedback sometimes made results worse. The picture is similar for code: in the study from section 2, self-review without running tests worsened results more often than it improved them.

Self-Review helps find some defects, but it cannot replace independent review and objective checks.

## Does the reviewer need to be stronger than the author?

**To find a complex error, the reviewer needs to understand the specific problem the author was solving well enough.** Otherwise, the reviewer risks not only missing a defect but also proposing an incorrect fix.

In [Cross-Model LLM Code Review (2026)](https://arxiv.org/abs/2607.21656), Claude Opus 4.7 and Codex GPT-5.5 solved 116 tasks and reviewed their own and each other's code. Results were evaluated using tests that were not available to the reviewers during the review.

| Who wrote the code | Without review | Claude review | Codex review |
| --- | ---: | ---: | ---: |
| Claude Opus 4.7 | 91.4% | 91.4% (0 pp) | 82.8% (-8.6 pp) |
| Codex GPT-5.5 | 71.6% | 89.7% (+18.1 pp) | 84.5% (+12.9 pp) |

Claude, which performed better on these tasks, significantly improved Codex's code. In the opposite direction, the result worsened. Codex's self-review also helped (+12.9 pp), but less than a review by the stronger model. This supports the importance of reviewer competence rather than simply switching models. However, the experiment evaluated the final code, not the accuracy of individual findings, and does not establish a universal advantage for Claude.

Even a weaker reviewer can find a real defect that the author missed. But the value of an additional perspective does not mean that applying every suggested fix will improve the code.

### The same logic applies to Junior, Mid-level, and Senior Engineers

A Junior Engineer with no experience in distributed systems is unlikely to find a complex synchronization bug in a Senior Engineer's code. But they may notice a missed requirement or an unclear implementation. When working with a specific library, a Junior Engineer may sometimes have more expertise than a Staff Engineer. What matters is knowledge of the domain, not the job title itself.

[An empirical study of Modern Code Review (2016)](https://rebels.cs.uwaterloo.ca/journalpaper/2015/03/03/an-empirical-study-of-the-impact-of-modern-code-review-practices-on-software-quality.html), based on the Qt, VTK, and ITK projects, links reviewer experience with the number of post-release defects. In [Component-Based Software Reviews (2006)](https://ciencia.iscte-iul.pt/publications/on-the-influence-of-practitioners-expertise-in-component-based-software-reviews/28198), greater expertise helped reviewers find different types of defects, although the experiment involving students does not allow a direct comparison between professional Junior and Senior levels.

These principles apply equally when a human reviews code written by another engineer or by an LLM. This creates a new problem for engineers who are just starting their careers.

## A related conclusion: what does this mean for Junior Engineers?

A related conclusion follows from this article: high-quality review of generated code requires Senior Engineer-level expertise. The reviewer needs to understand the problem at least as well as the author, require evidence, and distinguish real defects from personal preferences.

In the past, Junior Engineers were hired for relatively simple tasks: writing a form, adding an API endpoint, or covering a function with tests. Now an LLM generates this code faster than a Junior Engineer can type it, so the main reason for hiring entry-level engineers is disappearing. At the same time, Junior Engineers do not yet have the experience to guide models in system design or review complex AI-generated code.

This is why it is more attractive for a company to spend its budget on AI model tokens for experienced engineers rather than on the salaries of several Junior Engineers. The [Stanford Digital Economy Lab](https://digitaleconomy.stanford.edu/news/canariesaug26/) is already reporting a similar signal: in June 2026, employment among workers aged 22–25 in highly AI-exposed occupations was approximately 19% lower than it would have been if it had followed the same trend as employment in less AI-exposed occupations. This does not prove that AI is the only cause.

**If the economic incentive to hire Junior Engineers disappears, where will future Senior Engineers come from?**
