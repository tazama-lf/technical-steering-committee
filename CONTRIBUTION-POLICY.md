<!-- SPDX-License-Identifier: Apache-2.0 -->

# Community Contribution Policy

## Table of contents

- [1. Purpose](#1-purpose)
- [2. Scope](#2-scope)
- [3. Roles](#3-roles)
- [4. Contribution categories](#4-contribution-categories)
  - [4.1 Category 1](#41-category-1)
  - [4.2 Category 2](#42-category-2)
  - [4.3 When in doubt](#43-when-in-doubt)
- [5. Process for Category 1 contributions](#5-process-for-category-1-contributions)
- [6. Process for Category 2 contributions: TSC Issue Management Process](#6-process-for-category-2-contributions-tsc-issue-management-process)
- [7. Requirements for all contributions](#7-requirements-for-all-contributions)
  - [7.1 Source control](#71-source-control)
  - [7.2 Quality](#72-quality)
  - [7.3 Restricted repositories](#73-restricted-repositories)
  - [7.4 Licensing and conduct](#74-licensing-and-conduct)
- [8. Exceptions](#8-exceptions)
- [9. Decision-making and transparency](#9-decision-making-and-transparency)
- [10. Amendments](#10-amendments)

## 1. Purpose

Tazama is moving from funded product development, through implementation-driven funded development, towards a community-led model. In the community-led model, the community sources features and enhancements, collaborates on roadmap prioritization, and works together on development and implementation, with the goal of long-term sustainability for the project.

This policy sets out how community contributions are classified, reviewed, and accepted going forward. The Technical Steering Committee (TSC) adopts this policy under its authority in the [Technical Charter](CHARTER.md), Section 2(g), to establish community workflows and to approve and implement policies and processes for contributing.

The TSC Issue Management Process in Section 6 was adopted by vote of the TSC voting members at the [TSC meeting of 3 March 2026](https://www.youtube.com/watch?v=GrYxPLl0P7s) and presented to the wider community at the [TSC meeting of 9 April 2026](https://www.youtube.com/watch?v=BMdtIvdcfG8). This policy records that process in writing.

## 2. Scope

This policy applies to every contribution to any active repository in the Tazama GitHub organizations, including code, tests, documentation, configuration, and Continuous Integration and Continuous Delivery (CI/CD) workflows, from any Contributor or Committer as defined in the Charter. The Tazama GitHub organizations are:

- [tazama-lf](https://github.com/tazama-lf): public repositories containing the core Tazama processors and supporting components
- [frmscoe](https://github.com/frmscoe): private repositories containing rule definitions
- [tazama-rules](https://github.com/tazama-rules): a read-only mirror of the private rule repositories, which does not accept contributions

## 3. Roles

- **Contributors** submit issues, code, documentation, tests, and other artifacts, as defined in the Charter.
- **CODEOWNERS** are responsible for the health of the source code and review and approve pull requests. CODEOWNERS are defined centrally for all repositories through the `@tazama-lf/core-codeowners` (Tazama staff) and `@tazama-lf/community-codeowners` GitHub teams.
- **The Tazama product team** triages issues and discussions, prepares TSC issues for review, advises and makes recommendations to the TSC on [Category 2](#42-category-2) contributions, coordinates changes to shared libraries and to restricted repositories (see Section 7.3), and sets up GitHub project containers for large programmes of work.
- **The TSC** governs the design, architecture, design principles, roadmap, release schedule, and contribution policies of Tazama, and is the only body that can approve a [Category 2](#42-category-2) contribution. The TSC meets fortnightly on Thursdays at 17:00 South African Standard Time (SAST), according to the [public calendar](https://zoom-lfx.platform.linuxfoundation.org/meetings/tazama).
- **Working groups** are formal bodies delegated by the TSC and led by the community, formed to deliver a specific piece of work, according to the [Working Group Governance Guidelines](WORKING-GROUP-GOVERNANCE.md).

## 4. Contribution categories

Every contribution falls into one of two categories.

| | Category 1 | Category 2 |
| --- | --- | --- |
| **Nature** | Small and non-invasive | Large or invasive; affects design, architecture, or the roadmap |
| **Where it starts** | An issue in the repository where the work will happen | An issue in the [TSC repository](https://github.com/tazama-lf/technical-steering-committee/issues) |
| **Reviewed by** | Repository CODEOWNERS, through the pull request | The TSC, through the TSC Issue Management Process, before implementation; then CODEOWNERS, through the pull request(s) |

### 4.1 Category 1

A contribution is Category 1 when the change is contained within a single component and does not change how Tazama is designed, built, or integrated. Examples:

- Bug fixes that do not change documented behaviour or interfaces
- Documentation corrections and improvements
- New or improved tests
- Small refactors with no change to behaviour
- Dependency updates within the current major version, including updates that address Dependabot or `npm audit` alerts
- Minor enhancements to an existing feature that do not change its interfaces

### 4.2 Category 2

A contribution is Category 2 when the change has an impact on the design, architecture, or roadmap of Tazama, or otherwise needs TSC approval, insight, or support. Category 2 includes any contribution that:

- Introduces a new component, service, or repository, or deprecates or removes an existing one
- Changes the overall architecture or how components interact
- Breaks an Application Programming Interface (API) contract, including types, Data Transfer Objects (DTOs), and message schemas, or changes a data model or other contract between components
- Introduces a breaking change to a shared library (for example `frms-coe-lib`, `frms-coe-startup-lib`, or `auth-lib`); shared libraries are closely coupled to every consumer, so a breaking change must be rolled out to all consumers and tested end-to-end
- Introduces a new runtime dependency, framework, language, database, or infrastructure requirement, or makes an optional external service a hard dependency
- Changes the security, authentication, or authorization model
- Spans multiple repositories or components, or involves a large number of changes across the platform
- Adds a significant new feature or capability, or affects the published roadmap or release schedule
- Departs from the [Tazama design principles](https://github.com/tazama-lf/docs/blob/dev/Guides/tazama-design-principles.md), which the TSC owns
- Requires a licensing exception (see Charter, Section 9(c))

### 4.3 When in doubt

A contributor who is unsure which category applies should treat the contribution as Category 2, or ask in the [Tazama Slack](https://www.tazama.org/slack-access/) (`#TSC` or `#get-help` channels) or in [GitHub Discussions](https://github.com/orgs/tazama-lf/discussions) before starting work.

The TSC reserves the right to reclassify any contribution as Category 2, including a pull request already submitted as Category 1, when a more complete understanding of the contribution's impact shows that the change affects design, architecture, or the roadmap. A CODEOWNER or TSC member who believes a Category 1 pull request is Category 2 may place the pull request on hold and refer the pull request to the TSC by:

1. Commenting on the pull request with the reasons for the referral.
2. Adding the issue linked to the pull request to the [TSC Prioritization project board](https://github.com/orgs/tazama-lf/projects/17) with the status "To be reviewed".

A pull request reclassified as Category 2 remains on hold until the TSC review in Section 6 is complete.

## 5. Process for Category 1 contributions

1. **Work from an issue.** Every change starts from an issue logged in the repository where the work will happen: no issue, no change.
2. **Create a feature branch from `dev`**, named `feat-<your-org>/<scope>` (see Section 7.1).
3. **Keep the change small and in scope.** One feature or fix per pull request, touching only the files the change requires. Do not refactor unrelated code or apply repository-wide formatting.
4. **Run local checks before committing.** Prettier, ESLint, TypeScript type checking, and unit tests must pass locally, through the Husky pre-commit hooks. Do not disable Husky.
5. **Open a draft pull request** against the `dev` branch, link the issue under "Development" in the pull request sidebar, and mark the pull request ready for review only when the work is complete.
6. **Address automated review.** CodeRabbit performs an initial review. Every CodeRabbit comment must be addressed, either by changing the code or by replying with the reason for not changing the code.
7. **Obtain two approvals:**
   - The first review is by a developer from the contributor's own team. An unaffiliated contributor, who has no team, requests a community review instead by posting a link to the pull request in the `#get-help` channel on the [Tazama Slack](https://www.tazama.org/slack-access/). A community review counts only when the reviewer is a member of the `@tazama-lf/contributors` GitHub team and is not the author of the pull request.
   - The second review is by a Tazama or community CODEOWNER, normally added automatically.
   - The Tazama team does not review a pull request until the first review, by the contributor's team or by the community, is complete.
8. **Merge.** Once the pull request is approved and all checks pass, the pull request is merged into `dev` and the issue is closed.

## 6. Process for Category 2 contributions: TSC Issue Management Process

Category 2 contributions must be reviewed and approved by the TSC **before** implementation begins, so that contributors do not invest effort in changes the project cannot accept. The Tazama product team and other participants may advise and make recommendations, but the decision rests with the TSC alone.

```mermaid
flowchart LR
    A[Log issue] --> B[Review issue]
    B -->|Proceed| C[Address issue]
    B -->|Not yet: update required| D[Update issue]
    D --> B
    B -->|Declined| E[Close issue]
    C -->|Complete| E
```

1. **Log issue.** Anyone in the community may open an issue in the [TSC repository](https://github.com/tazama-lf/technical-steering-committee/issues) for an idea, feature, request, or enhancement that needs TSC evaluation. The issue should describe:
   - The problem or opportunity, and who benefits
   - The proposed solution and its design
   - The impact on architecture, interfaces, shared libraries, other components, and existing deployments
   - For a breaking change, a migration plan for affected consumers and deployments
   - Alternatives considered
   - Who is expected to do the work, and an indicative timeline
2. **Triage.** The Tazama product team triages new TSC issues, may ask the contributor for more information, may add a recommendation to the issue, and helps prepare the issue for presentation at a TSC meeting. The product team schedules and prioritizes triaged issues on a TSC meeting agenda. A contributor with an urgent issue should contact the TSC Chair directly to request prioritization.
3. **Review issue.** The TSC reviews the issue at a scheduled TSC meeting. The contributor is encouraged to attend and present the issue. Issues should be shared with TSC participants ahead of the meeting; where participants have not had time to review an issue, the TSC may introduce the issue at one meeting and decide at a later meeting. The review has one of three outcomes, recorded on the issue:
   - **Proceed:** the TSC is comfortable that the issue can proceed to delivery, as proposed or with stated conditions.
   - **Not yet (update required):** the TSC needs more information to decide, or the proposed solution is incomplete and needs rework.
   - **Declined:** the TSC considers that the proposal does not fit the Tazama mission, product direction, or roadmap, and the TSC records its reasons on the issue. A declined issue is not a sanctioned TSC endeavour; the contributor remains free to pursue the work independently.
4. **Update issue.** For a "not yet" outcome, the contributor updates the issue with the requested information or rework, and the issue returns to a future TSC meeting for review.
5. **Address issue.** For a "proceed" outcome, the issue moves to delivery. Delivery can take any form, including documentation, development, or a new component.
   - The community is expected to collaborate on delivery, and the TSC may form a working group for larger pieces of work.
   - For a large number of changes across the platform, the contributing team should ask the Tazama product team to set up a dedicated GitHub project container for the work.
   - Implementation follows the Category 1 steps in Section 5: each affected repository gets its own issue, and every resulting issue and pull request must reference the approved TSC issue.
   - CODEOWNERS review the pull requests for conformance with what the TSC approved; material deviations from the approved design return to the TSC for review.
6. **Close issue.** The TSC issue is closed when the work is complete, or when the proposal is declined or withdrawn.

## 7. Requirements for all contributions

### 7.1 Source control

- **Submit changes through a pull request from a feature branch** named `feat-<your-org>/<scope>`. Write access to Tazama repositories is granted by role, according to the TSC's role-based access controls, through membership of the `@tazama-lf/contributors` GitHub team. Fork-based contribution is planned for a future iteration of this policy (see [#43](https://github.com/tazama-lf/technical-steering-committee/issues/43)).
- **Target the `dev` branch.** The default branch of each repository is `main`, so contributors must switch to `dev` after cloning, branch from `dev`, and set `dev` as the pull request base. Pull requests to `main` are blocked, and `main` is locked except during a release.
- **Never push or force-push to `dev` or `main`.** Force-push only to your own feature branch, and still run the pre-commit hooks when you do.
- **Carry a [Developer Certificate of Origin](https://developercertificate.org/) (DCO) sign-off** on every commit (`git commit -s`). DCO compliance is enforced on all repositories, and a pull request without DCO sign-off cannot be merged.
- **Sign every commit** (for example with GPG), so that every commit shows as "Verified" on GitHub. Commit signing is enforced on all repositories.
- **Link every pull request to its issue** under "Development" in the pull request sidebar. An automated check that blocks merging a pull request with no linked issue is planned (see [tazama-lf/workflows#20](https://github.com/tazama-lf/workflows/issues/20)).
- **Use the [commit message conventions](https://github.com/tazama-lf/docs/blob/dev/Guides/committing-changes.md)**, and give the pull request a title that passes the Conventional Commits check.

### 7.2 Quality

- **Meet the [Definition of Done](https://github.com/tazama-lf/docs/blob/dev/Guides/definition-of-done.md)** and the [Tazama coding practices](https://github.com/tazama-lf/docs/blob/dev/Guides/dev-coding-practices.md).
- **Maintain test coverage of at least 95%**, with meaningful tests that cover all logical code branches. Contributors are encouraged to write failing tests before changing the source code.
- **Do not disable lint rules** except for a single line or block, with a comment explaining why the code cannot conform.
- **Update documentation** for any change in behaviour, including the README, `.env.example`, and Postman environments.
- **Never commit secrets, credentials, large binaries, or local artifacts** such as `.env` files, dumps, coverage reports, build outputs, or IDE-specific files.

### 7.3 Restricted repositories

Changes to the following repositories require consultation with the Tazama product team before work starts:

- [tazama-stack](https://github.com/tazama-lf/tazama-stack)
- [postman](https://github.com/tazama-lf/postman)
- [tms-configuration](https://github.com/frmscoe/tms-configuration) (default system configuration)

### 7.4 Licensing and conduct

- **License code under the Apache License, Version 2.0**, and documentation under Creative Commons Attribution 4.0 (Charter, Section 9), with Software Package Data Exchange (SPDX) license identifiers where applicable.
- **Follow the [Contributing Guide](https://github.com/tazama-lf/.github/blob/main/CONTRIBUTING.md)**, including the [Code of Conduct](https://github.com/tazama-lf/.github/blob/main/CODE_OF_CONDUCT.md).

## 8. Exceptions

Any exception to, or deviation from, this policy must be agreed by the TSC before the contributor departs from the policy. A contributor requests an exception through the TSC Issue Management Process in Section 6, and the TSC records its decision on the issue. The Tazama product team may advise the TSC on the impact and outlook of a requested exception.

Requirements set by the Charter can be varied only as the Charter allows. A licensing exception requires a two-thirds vote of the entire TSC (Charter, Section 9(c)), and Developer Certificate of Origin sign-off is mandatory for all inbound code contributions (Charter, Section 9(b)(ii)).

## 9. Decision-making and transparency

The TSC operates by consensus. The TSC voting members vote only when consensus cannot be reached, for example to break a tie between opposing positions, and any vote follows Charter Section 5.

TSC meetings are open to the public, recorded, and published on YouTube. Follow-up working sessions on a TSC issue are also recorded where possible and linked from the issue, so that anyone following an issue can see how the TSC reached its decision.

## 10. Amendments

The TSC may amend this policy by decision under Charter Section 5. Changes are made by pull request to this repository so that the changes are recorded publicly.
