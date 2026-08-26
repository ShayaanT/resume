# Summer Co-op Work Term Report

**Software Engineer Intern, Manulife Financial Corporation**

| | |
|---|---|
| Name | Shayaan Tanvir |
| Student Number | [Student Number] |
| Program | Bachelor of Engineering Science, Software Engineering |
| Institution | University of Western Ontario |
| Company | Manulife Financial Corporation |
| Position Title | Software Engineer Intern |
| Work Term | May 2026 – August 2026 |
| Date of Submission | August 26, 2026 |

---

## 1. Introduction

This report reflects on my four-month summer co-op work term as a Software Engineer Intern at Manulife Financial Corporation in Toronto, Ontario, from May to August 2026. Over the term I worked within a persistent Agile squad supporting enterprise applications, and my assignments spanned two distinct areas: modernizing an automated user interface regression suite for a John Hancock retirement product, and triaging and remediating security vulnerabilities across a large legacy codebase. The sections that follow describe the company, my position, those projects and the lessons I took from them, and suggestions for how Western might prepare future students for similar placements.

## 2. Company Overview

Manulife Financial Corporation is a Canadian multinational insurance and financial services provider headquartered on Bloor Street in Toronto. It was founded in 1887 as The Manufacturers Life Insurance Company, and its first policyholder was Canada's first Prime Minister, Sir John A. Macdonald. The company demutualized and listed publicly in 1999, and in 2004 it merged with the Boston-based John Hancock Financial Services in what was at the time the largest cross-border transaction in Canadian history, making Manulife the largest life insurer in Canada and the second largest in North America. Today the company employs more than 37,000 people, works with over 106,000 agents, and serves more than 37 million customers across roughly 25 markets.

The organization operates under two principal brands: Manulife in Canada and Asia, and primarily John Hancock in the United States. Internally it is structured into five reporting segments: Asia, Canada, U.S., Global Wealth and Asset Management, and Corporate and Other. Its products and services cover individual life and health insurance, group benefits, banking, annuities, retirement plan services, and institutional and retail asset management. That breadth matters from an engineering perspective, because the technology organization supports an equally wide portfolio of systems, some in production for well over a decade.

Manulife's stated ambition is to be the number one choice for customers by delivering seamless and personalized health, wealth, and protection solutions, supported by six values: obsess about customers, do the right thing, think big, get it done together, own it, and share your humanity. Those values were not abstractions during my term. The emphasis on doing the right thing was visible in how seriously security findings were treated, and the emphasis on getting it done together was visible in a squad culture where asking a question early was treated as more responsible than quietly guessing.

## 3. Position Description

I joined as a Software Engineer Intern embedded in a persistent squad rather than on a standalone intern project, which meant I participated in the same delivery cadence as full-time engineers. The squad operated under the Scaled Agile Framework, so my calendar included daily stand-ups, backlog refinement, sprint planning, sprint reviews, retrospectives, and Program Increment planning, where the squad committed to objectives alongside the other teams in our train. Work was tracked in Azure DevOps, and my day-to-day technical responsibilities included picking up user stories, writing and reviewing code, and raising pull requests.

The technical scope of the role was broad. I worked across a Spring Boot and Java service layer, Angular and React front ends, SQL data access, and TypeScript-based test automation, and I read considerably more code than I wrote, particularly in the older parts of the estate that included .NET and PHP components. Alongside feature work, the squad carried keep-the-lights-on responsibilities, so I also spent time investigating defects and supporting existing functionality.

The non-technical side of the role proved just as substantial. I collaborated regularly with tech leads, developers, quality assurance analysts, and business analysts, and a meaningful portion of my time went to clarifying requirements, documenting findings, and presenting work to people who were not going to read my code. Onboarding included corporate training in information security, privacy, and the code of business conduct, along with the practical enablement I needed to work in a regulated environment: repository access, secure development standards, and the internal tooling used for scanning and issue tracking. Mentorship was informal but consistent. I was paired with a senior developer who reviewed my pull requests and was available for questions, and my tech lead scoped my assignments so that each one built on the last. The vulnerability triage work described below began as a special assignment outside the squad's ordinary sprint content and grew into the largest piece of work I owned.

## 4. Major Projects and Key Learnings

### Test Automation Migration for the John Hancock US Retirement Platform

My first major project was porting the user interface regression suite for John Hancock's US Retirement platform from Selenium with TestNG in Java to Playwright with TypeScript. The existing suite contained over one hundred tests and had grown slow and brittle. Because each test authenticated independently, a substantial share of every run was spent repeating login flows rather than exercising the functionality under test, and intermittent timing failures eroded the team's confidence in the results.

My responsibilities covered translating the existing test cases, establishing the structure of the new suite, and validating that the migrated tests preserved the original coverage. The most consequential design decision was to authenticate once and share a single stored session across the suite instead of logging in per test. Combined with Playwright's automatic waiting, which removed most of the explicit sleeps that the Selenium implementation depended on, this reduced total suite runtime by roughly seventy percent and made the results markedly more stable. The outcome was a suite the squad could run far more frequently, which is what makes automated regression testing worth maintaining in the first place.

### Security Vulnerability Triage and Remediation

The second and larger project was triaging more than 3,800 security findings across a legacy codebase spanning .NET, Java, and PHP. The findings came from static application security testing and software composition analysis in Snyk Code and Snyk SCA, together with secret scanning in GitGuardian, and they covered a wide range of vulnerability classes: SQL injection, cross-site scripting, server-side request forgery, path traversal, XML external entity processing, insecure cryptography, hardcoded credentials, and cookie and configuration misconfigurations.

Raw scanner output on a codebase of that age is not a work plan, and the real task was turning volume into something the team could act on. For each alert I confirmed whether the finding was genuine, classified it by its Common Weakness Enumeration category, assessed severity and real-world exploitability in the context of how the code was actually reachable, and framed the business risk in terms a non-engineer could weigh. I then wrote per-alert remediation plans recommending permanent fixes where they were feasible, including query parameterization, input allow-listing, migrating weak cryptography to AES-GCM with PBKDF2 key derivation, moving hardcoded credentials into a managed secret vault, and applying cookie security attributes site-wide. Where a full fix was blocked, typically by a major library upgrade that could not be absorbed in the available time, I proposed documented interim mitigations such as client-side prototype pollution guards, and I implemented a subset of the recommended fixes directly in the codebase.

### Key Learnings

The clearest technical lesson was that severity is contextual. A finding that a scanner rates as critical may be unreachable in practice, while a moderate finding on an internet-facing path may deserve immediate attention, and only reading the surrounding code resolves that question. I also learned how much of security engineering is judgment and communication rather than tooling: the remediation plan is the deliverable, and a fix nobody understands or approves is not a fix. On the automation side, a performance problem is often an architecture problem in disguise, since the runtime improvement came from rethinking session handling rather than tuning individual tests. Professionally, I became far more comfortable working inside code I did not write, asking questions early, and writing for an audience of analysts and leads rather than engineers alone.

## 5. Comments on the Overall Experience

This was an excellent work term. The most valuable aspect was being treated as a contributing member of a delivery squad rather than as a visitor, which meant my work was reviewed to the same standard as anyone else's and had to hold up in production. I appreciated that my assignments were scoped to stretch me without leaving me stranded, and that the people around me were willing to explain context that would have taken me far longer to reconstruct alone. The security work in particular shaped my direction: it confirmed an interest I had been developing through coursework and personal projects, and showed me what that interest looks like as professional practice at enterprise scale. If I could change one thing, I would have asked for more exposure to how remediation is prioritized above the squad level, since I saw the analysis end of that process more clearly than the governance end. I would recommend the placement to other students without hesitation.

## 6. Suggestions for Pre-Placement Preparation

Three additions to Western's preparation would have helped me start faster. First, structured exposure to secure coding and the OWASP Top 10 before a placement would be valuable, since my program covers security concepts well in a networking context but spends less time on the application vulnerability classes that dominate real triage queues. Second, a short workshop on working in large existing codebases would address the single biggest adjustment I faced: coursework trains students to write programs from scratch, while professional work usually begins by reading unfamiliar code and locating the small region that matters. Practice with navigating a repository, reading a pull request, and tracing a bug through unfamiliar layers would transfer directly. Third, a practical introduction to enterprise Agile, particularly the vocabulary of Program Increment planning, story points, and keep-the-lights-on work, would remove a week of quiet confusion for students entering large organizations, particularly if it were paired with a brief primer on communicating technical work to non-technical stakeholders.

## 7. Conclusion

My summer at Manulife gave me two substantial projects, a realistic view of engineering inside a regulated financial institution, and a clearer sense of my career direction. I leave with stronger skills in test automation and application security, a better appreciation for how engineering decisions are justified to a business audience, and gratitude to the squad and mentors who invested in my development.
