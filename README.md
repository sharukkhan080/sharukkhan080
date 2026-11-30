<p align="center"><img src="assets/banner.svg" alt="Pathan Sharuk Khan — Senior Full-Stack and Agentic AI Engineer. Fintech platforms in Angular and NestJS. AI agents that ask before they act." width="100%" /></p>

<p align="center">
<a href="https://sharuk-portfolio-ten.vercel.app/"><b>Portfolio</b></a> &nbsp;·&nbsp;
<a href="https://www.linkedin.com/in/pathansharukkhan/"><b>LinkedIn</b></a> &nbsp;·&nbsp;
<a href="mailto:sharukh.pathan245@gmail.com"><b>Email</b></a> &nbsp;·&nbsp;
<a href="#featured-projects"><b>Projects</b></a> &nbsp;·&nbsp;
<a href="#certifications"><b>Certifications</b></a>
</p>

## About

I'm a full-stack engineer in Hyderabad with nearly six years in enterprise fintech and SaaS. Today I build investor-facing withdrawal and retirement-contribution features for a US investment management firm at **EPAM Systems**, from Angular SignalStore state through NestJS backend-for-frontend APIs. Before that I led frontend development of an enterprise eSignature product used by 10,000+ business users.

On the AI side I build agents that are useful *and* accountable: tool calls behind human approval, outputs validated before they're trusted, every action written to an audit trail.

## Engineering impact

**Fintech platform engineering**
- Built automated recurring-withdrawal submissions and fixed HTTP 207 partial-failure handling, so failed operations are no longer reported as completed
- Implemented IRA and SEP IRA contribution calculations, funding validation and tax-year eligibility rules
- Moved E2E CI from a shared role and four stored secrets to short-lived credentials through GitHub OIDC

**AI-assisted engineering**
- Built a Claude-powered pull-request review agent with trusted instructions, prompt-injection safeguards and second-model checks
- Built an MCP-based skill that turns Jira Xray test cases into Playwright tests, accepted only after three consecutive passing runs

**Digital identity & eSignature**
- Led frontend for sender and signer journeys of an eSignature product used by 10,000+ business users
- Implemented Aadhaar eSign, eID verification, certificate-based signatures and the Australian digital ID signing flow
- Reduced application bundle size by 30% with code splitting, lazy loading and tree shaking

## Featured projects

### [NOVA — privacy-first AI assistant](https://github.com/sharukkhan080/nova-ai)
A full-stack assistant that turns conversations into tasks, reminders and answers, and **asks before it changes anything**.

- Claude and Ollama behind one provider interface, streamed over SSE
- Approval-gated tool execution, undoable additions and an audit trail
- Semantic recall with local embeddings
- Local-only conversations enforced in NestJS *and* by PostgreSQL constraints and triggers
- 650+ automated tests across API, web and end-to-end

`Angular 22` `NestJS` `PostgreSQL` `Prisma` `Claude` `Ollama` `MCP`<br/>
**[Source](https://github.com/sharukkhan080/nova-ai)** · ▶ [Demo video](https://drive.google.com/file/d/1rcqpefKZRgAy6yIHl0CFIEhUkXltJzfm/view)

### [AI Code Review Agent](https://github.com/sharukkhan080/ai-code-review-agent)
A command-line reviewer that sends pull request diffs to Claude and **posts nothing until a person approves the review plan**.

- Pull request text kept apart from instructions; injection attempts reported as findings; the model has no tools
- Every finding validated with Zod and anchored to a line the PR actually added
- Comment fingerprints prevent duplicates; approval is void if the plan or the PR changes
- Key-free mock reviewer, 39 tests and CI

`TypeScript` `Claude` `Zod` `GitHub API` `Vitest`<br/>
**[Source](https://github.com/sharukkhan080/ai-code-review-agent)**

### [Enterprise Full-Stack Starter](https://github.com/sharukkhan080/enterprise-fullstack-starter)
A reference app for a role-based approval workflow (expense claims), built to show the engineering around the feature.

- Session cookies with server-side revocation; role guard plus a unit-tested policy for ownership and separation of duties
- Optimistic concurrency, RFC 9457 errors, OpenAPI docs, append-only audit trail enforced by PostgreSQL
- Angular signals and NgRx SignalStore; accessible, responsive UI
- Unit, integration and Playwright tests with axe checks; Docker stack smoke-tested in CI

`Angular` `NgRx SignalStore` `NestJS` `PostgreSQL` `Prisma` `Playwright` `Docker`<br/>
**[Source](https://github.com/sharukkhan080/enterprise-fullstack-starter)**

### WillSeva — AI will planner
🏆 **2nd Runner-Up, BFSI AI Hackathon 2026** · primary developer on a three-person team

A conversational agent that helps Indian families record their assets and produce a structured will.

- Claude + LangGraph agent in English, Hindi, Telugu and Tamil
- Flags missing nominees and insurance or EPF gaps
- Generates structured will PDFs; OTP-protected Family Vault for nominees
- Aadhaar e-KYC, Account Aggregator, EPFO and CAMS integrations simulated for the hackathon

`React` `FastAPI` `LangGraph` `Claude`<br/>
▶ [Demo video](https://drive.google.com/file/d/1nMqfKkvAW4Ia_ZTbvgn-zdkFWTz5owtR/view) · Source: private

Most of my professional work is in private employer and client repositories and is not published here.

## Technology

<table>
<tr>
<td width="190"><b>Frontend</b></td>
<td align="center" width="96"><img src="assets/icons/angular.svg" width="36" height="36" alt="" /><br/><sub>Angular</sub></td>
<td align="center" width="96"><img src="assets/icons/typescript.svg" width="36" height="36" alt="" /><br/><sub>TypeScript</sub></td>
<td align="center" width="96"><img src="assets/icons/rxjs.svg" width="36" height="36" alt="" /><br/><sub>RxJS</sub></td>
<td align="center" width="96"><img src="assets/icons/react.svg" width="36" height="36" alt="" /><br/><sub>React</sub></td>
<td><sub>Signals · NgRx SignalStore · micro-frontends · accessibility</sub></td>
</tr>
<tr>
<td><b>Backend</b></td>
<td align="center"><img src="assets/icons/nestjs.svg" width="36" height="36" alt="" /><br/><sub>NestJS</sub></td>
<td align="center"><img src="assets/icons/nodejs.svg" width="36" height="36" alt="" /><br/><sub>Node.js</sub></td>
<td align="center"><img src="assets/icons/fastapi.svg" width="36" height="36" alt="" /><br/><sub>FastAPI</sub></td>
<td align="center"><img src="assets/icons/postgresql.svg" width="36" height="36" alt="" /><br/><sub>PostgreSQL</sub></td>
<td><sub>Fastify · REST · GraphQL · Prisma · SSE · Zod · Python</sub></td>
</tr>
<tr>
<td><b>Agentic AI</b></td>
<td align="center"><img src="assets/icons/claude.svg" width="36" height="36" alt="" /><br/><sub>Claude</sub></td>
<td align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/icons/mcp-dark.svg"><img src="assets/icons/mcp-light.svg" width="36" height="36" alt="" /></picture><br/><sub>MCP</sub></td>
<td align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/icons/langgraph-dark.svg"><img src="assets/icons/langgraph-light.svg" width="36" height="36" alt="" /></picture><br/><sub>LangGraph</sub></td>
<td align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/icons/ollama-dark.svg"><img src="assets/icons/ollama-light.svg" width="36" height="36" alt="" /></picture><br/><sub>Ollama</sub></td>
<td><sub>Tool calling · human-in-the-loop approvals · agent memory · semantic retrieval · prompt-injection defenses</sub></td>
</tr>
<tr>
<td><b>Cloud & DevOps</b></td>
<td align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/icons/aws-dark.svg"><img src="assets/icons/aws-light.svg" width="36" height="36" alt="" /></picture><br/><sub>AWS</sub></td>
<td align="center"><img src="assets/icons/githubactions.svg" width="36" height="36" alt="" /><br/><sub>Actions</sub></td>
<td colspan="2"></td>
<td><sub>GitHub OIDC · secure CI · Husky</sub></td>
</tr>
<tr>
<td><b>Testing & Observability</b></td>
<td align="center"><img src="assets/icons/playwright.svg" width="36" height="36" alt="" /><br/><sub>Playwright</sub></td>
<td align="center"><img src="assets/icons/jest.svg" width="36" height="36" alt="" /><br/><sub>Jest</sub></td>
<td align="center"><img src="assets/icons/vitest.svg" width="36" height="36" alt="" /><br/><sub>Vitest</sub></td>
<td align="center"><img src="assets/icons/opentelemetry.svg" width="36" height="36" alt="" /><br/><sub>OTel</sub></td>
<td><sub>Honeycomb · Splunk · Stryker</sub></td>
</tr>
</table>

## Certifications

Claude certifications issued by Anthropic, verified on Credly.

<table>
<tr>
<td align="center" width="20%"><a href="https://www.credly.com/badges/a99ac4c5-b2b0-4da4-9fed-a5671a514c12/public_url"><img src="assets/certs/architect-professional.png" width="96" alt="Claude Certified Architect — Professional" /></a><br/><b>Architect</b><br/><sub>Professional · <a href="https://www.credly.com/badges/a99ac4c5-b2b0-4da4-9fed-a5671a514c12/public_url">verify</a></sub></td>
<td align="center" width="20%"><a href="https://www.credly.com/badges/8e8161af-cbba-4ed6-8bce-0d21a5606615/public_url"><img src="assets/certs/architect-foundations.png" width="96" alt="Claude Certified Architect — Foundations" /></a><br/><b>Architect</b><br/><sub>Foundations · <a href="https://www.credly.com/badges/8e8161af-cbba-4ed6-8bce-0d21a5606615/public_url">verify</a></sub></td>
<td align="center" width="20%"><a href="https://www.credly.com/badges/62ca476f-ad3e-4943-8197-674f16285009/public_url"><img src="assets/certs/developer-professional.png" width="96" alt="Claude Certified Developer — Professional" /></a><br/><b>Developer</b><br/><sub>Professional · <a href="https://www.credly.com/badges/62ca476f-ad3e-4943-8197-674f16285009/public_url">verify</a></sub></td>
<td align="center" width="20%"><a href="https://www.credly.com/badges/bc932bd8-7708-44df-bcd9-e3a5f9656d3b/public_url"><img src="assets/certs/developer-foundations.png" width="96" alt="Claude Certified Developer — Foundations" /></a><br/><b>Developer</b><br/><sub>Foundations · <a href="https://www.credly.com/badges/bc932bd8-7708-44df-bcd9-e3a5f9656d3b/public_url">verify</a></sub></td>
<td align="center" width="20%"><a href="https://www.credly.com/badges/c2c2a0d4-bff0-4867-b18b-83a0f55df978/public_url"><img src="assets/certs/associate-foundations.png" width="96" alt="Claude Certified Associate — Foundations" /></a><br/><b>Associate</b><br/><sub>Foundations · <a href="https://www.credly.com/badges/c2c2a0d4-bff0-4867-b18b-83a0f55df978/public_url">verify</a></sub></td>
</tr>
</table>

## Leadership & AI enablement

- **Certification prep** — co-led Claude certification preparation for EPAM and client-account engineers across four waves; several colleagues earned the certification
- **Standards** — wrote team guidelines for AI-assisted code review
- **Knowledge sharing** — co-built an AI reference implementation presented at EPAM's *AI Unplugged*
- **Mentoring** — code reviews, technical guidance and hands-on debugging with junior engineers

## Connect

[Portfolio](https://sharuk-portfolio-ten.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/pathansharukkhan/) · [sharukh.pathan245@gmail.com](mailto:sharukh.pathan245@gmail.com)
