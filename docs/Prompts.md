# Prompt History — Bookbooks.org

This file is a permanent, append-only record of every prompt entered by the project owner for the Bookbooks.org project, maintained by the Prompt Historian agent. Entries are numbered sequentially as "iterations" in the order the prompts were entered and are never renumbered, reordered, or edited after the fact.

---

## Iteration 1 — 2026-07-10

**Summary:** The user announced the start of the Bookbooks.org project and stated that, before describing the project or writing specifications, the first step would be to create a set of agents to assist with the work.

**Exact Prompt Text:**
> We are going to start building out the tools needed to begin the Bookbooks.org project. The first thing we are going to do before I describe the project and start working on the specifications is to creagte some agents to assist with this project.

**Reasoning:**
The repository was brand new (README stub plus a scaffolding-stage CLAUDE.md), and the user wanted a support team of specialized agents in place before any specification or code work began, rather than improvising tooling ad hoc as needs arose later.

**Expected Outcome:**
Either a concrete first agent definition, or clarification from the assistant on what kind of agents were wanted and whether to scaffold immediately or wait for a fuller project description.

**Evaluation:**
- Succeeded: The assistant asked clarifying questions about what kind of agents were wanted and whether to scaffold now or wait for the project description, correctly treating this as an open-ended kickoff statement rather than a concrete spec.
- Did not succeed: No agent was created in this turn. The user interrupted to redirect toward clarification rather than answering directly, so the turn ended without a deliverable. This was expected given the deliberately incremental nature of the request and was resolved starting in Iteration 2.

---

## Iteration 2 — 2026-07-10

**Summary:** The user requested creation of a global "Prompt Historian" agent responsible for recording every prompt entered for the project as numbered iterations (summary, exact text, reasoning, expected outcome, evaluation) in `docs/Prompts.md`, and asked for it to be assigned to Bookbooks.org.

**Exact Prompt Text:**
> The first agent I would like you to create is a global agent called the Prompt Historian. This agent is an expert documentarian that records every prompt that I enter for this project. Prompts will be recorded as iterations, it will summarize the prompt, provide the exact prompt text, describe the reasoning behind the prompt, its expected outcomes, and then an evaluation of the output of the prompt in what succeeded, and what did not succeed. The prompt history will be recorded in a file named Prompts.md and stored in a folder named "docs" in the base project folder (this current folder). Please create this agent, and then assign this agent to work on the bookbooks.org project.

**Reasoning:**
Following the kickoff in Iteration 1, the user's first concrete agent request was for documentation infrastructure — a durable, faithful record of every prompt issued going forward, so that project history and decision provenance would not be lost as the agent team and codebase grew.

**Expected Outcome:**
A new global agent definition for the Prompt Historian, with the Iteration N log format specified by the user, created and then assigned to work on the Bookbooks.org project.

**Evaluation:**
- Succeeded: A draft of `~/.claude/agents/prompt-historian.md` was produced implementing the requested log format and behavior.
- Did not succeed: The draft baked Bookbooks.org-specific references directly into the agent's own prompt text. The user rejected the write before it was saved, objecting that the agent should be project-agnostic, and redirected the request (handled in Iteration 3). No file was actually written in this iteration.

---

## Iteration 3 — 2026-07-10

**Summary:** The user corrected the prior draft, instructing that the Prompt Historian agent definition itself must be generic and reusable across any project, with Bookbooks.org references confined only to the explicit act of assigning it to that project.

**Exact Prompt Text:**
> Change the prompt to create the prompt historian to remove the reference to bookbooks.org. The prompt historian, being a general purpose prompt historian, should be generic and able to perform its duties for any project that I assign the agent to. You can leave the refeerence to bookbooks.org project where I explicitly ask you to assign the prompt historian to the bookbooks.org project.

**Reasoning:**
This directly addressed the flaw surfaced in Iteration 2: an agent meant to be reusable infrastructure (per Iteration 1's intent to build a general-purpose agent team) should not have a single project baked into its own definition.

**Expected Outcome:**
A revised, fully project-agnostic `~/.claude/agents/prompt-historian.md`, successfully written to disk, documenting the Iteration N format (Summary, Exact Prompt Text, Reasoning, Expected Outcome, Evaluation).

**Evaluation:**
- Succeeded: `~/.claude/agents/prompt-historian.md` was rewritten and created with no Bookbooks.org references in the agent definition itself, resolving the Iteration 2 correction and documenting the requested log format.
- Did not succeed: The other half of the original Iteration 2 request — actually assigning the Prompt Historian to work on the Bookbooks.org project (i.e., wiring up a trigger mechanism) — was deferred to Iteration 4, where it was completed alongside the Master Prompt Writer's hook setup.

---

## Iteration 4 — 2026-07-10

**Summary:** The user requested a global "Master Prompt Writer" agent to refine and clarify user prompts before they are acted on and before the Prompt Historian logs them, and asked for it to be assigned to Bookbooks.org.

**Exact Prompt Text:**
> Create a global agent called the Master Prompt Writer. This agent is an expert at writing clear and well-defined prmpts. Its job is to take a prompt provided by a user, evalueate the prompt, recommend improvements and/or ask clarifying questions of the user, and then write a final prompt that will be submitted to the AI to be acted upon. If the project the Master Prompt Writer is working on also has a Prompt Historian, the Master Prompt Writer should intercept the prompt and perform its duties before the final prompt is submitted and recorded by the Prompt Historian. The prompts written by the Master Prompt Writer represent the clearest, cleanest instructions and intentions of the user and should be recorded by the Historian as such, the historian does not need to document prompt iterations, only the prompt that is finally submitted to the AI for action. Once this agent is created, assign the Master Prompt Writer to work on the Bookbooks.org project.

**Reasoning:**
With the Prompt Historian in place (Iteration 3) as the record-keeper, the user wanted a companion agent to improve prompt quality upstream of that record, so that what gets logged and acted on is a clean, deliberate statement of intent rather than a raw, possibly ambiguous first draft — and this request also completed the still-outstanding "assign to Bookbooks.org" task from Iteration 2/3.

**Expected Outcome:**
A new global, generic Master Prompt Writer agent definition; an interop clause added to the Prompt Historian so it logs only the Final Prompt (not raw drafts or clarifying back-and-forth) as a single iteration; and both agents actually wired up to trigger on the Bookbooks.org project.

**Evaluation:**
- Succeeded: `~/.claude/agents/master-prompt-writer.md` was created as a generic, global agent. `prompt-historian.md` was updated with the interop clause to log the Final Prompt only. The user was asked via AskUserQuestion how interception should be triggered and chose "Automatic every turn"; this was implemented as a `UserPromptSubmit` hook in `bookbooks.org/.claude/settings.json` (using `hookSpecificOutput.additionalContext`, pipe-tested with `python3` since `jq` was unavailable on the machine), alongside a `Stop` hook for the Prompt Historian (also pipe-tested, using `stop_hook_active` to avoid an infinite loop). Both hooks were validated against synthesized payloads before being committed to the settings file, and this also completed the deferred assignment task from Iterations 2–3.
- Did not succeed: None — outcome matched expectations for this iteration. (A related labeling inaccuracy about the relative strength of the two hooks was introduced here and only caught later, in Iteration 14.)

---

## Iteration 5 — 2026-07-10

**Summary:** The user requested a global "Software Project Devil's Advocate" (SPDA) agent to act as project skeptic — challenging assumptions, surfacing what-if scenarios and breakage risk, and suggesting simpler alternatives — and asked for it to be assigned to Bookbooks.org.

**Exact Prompt Text:**
> Create a global agent called the Software Project Devil's Advocate, or SPDA for short. The SPDA is a staff-level engineer who's main purpose is to be a project's main skeptic and to question decisions, assumptions, 'what if' scenarios, notices when actions may break things, and to suggest simpler alternatives. The SPDA will consider the User's prompts and decisions, as well as the decisions of all of the agents assigned to work on a project. The SPDA will be a member of the software development team and sill sit in on sessions run by the Project Manager Agent (which will be defined later) and will provide its sekptical feedbace during these sessions so that the user and the agents working on behalf of the user can consider the SPDA's observations. Assign the SPDA to work on the Bookbooks.org project.

**Reasoning:**
Having established prompt-quality (Master Prompt Writer) and prompt-history (Prompt Historian) infrastructure, the user next wanted a check on decision quality itself — a dedicated skeptic role to counterbalance the momentum of an agent team that might otherwise proceed without sufficient scrutiny, explicitly designed to later integrate with a not-yet-created Project Manager agent.

**Expected Outcome:**
A new global SPDA agent definition with a structured feedback format, a decision on how it should be triggered given the Project Manager agent it references does not yet exist, and its assignment recorded for the Bookbooks.org project.

**Evaluation:**
- Succeeded: The assistant asked the user via AskUserQuestion how SPDA should be triggered in the absence of the future PM agent; the user chose "Judgment-based, no hook." `~/.claude/agents/spda.md` was created as a global, advisory-only agent with a structured "SPDA Review" output contract (Assumptions challenged / What-if scenarios / Breakage risk / Simpler alternative / Verdict). A new "Assigned agents" section was added to `bookbooks.org/CLAUDE.md` to serve as the durable roster and trigger-mechanism record, since judgment-invoked agents need a standing instruction rather than a hook.
- Did not succeed: None — outcome matched expectations, including correctly deferring the hard question of hook-based triggering until a PM agent existed to define session structure.

---

## Iteration 6 — 2026-07-10

**Summary:** The user requested a global "Software Project Manager" (SPM) agent to break the project into epics/stories/tasks, orchestrate the full agent team (including invoking the SPDA as needed), and enforce project procedures such as feature branching, code review, and user sign-off; this prompt was interrupted mid-sentence by the user and then resumed as a single continuous request.

**Exact Prompt Text:**
> Create a global agent called the Software Project Manager. The Software Project Manager is the agent responsible for breaking down a complete project into epics, stories, and tasks that can be executed by the team. The Software Project Manager is expertly aware of a project's development phases, from specification development and refining, infrastructure planning, software development, testing, documentation needs, deliverables, feature set development schedules (MVP, feature stretch goals, new features, etc). The Software Project [interrupted here; assistant stopped work and waited] THe Software Project Manager acts as the orchestrator for all agents and users working on the project. The Software Project Manager knows the context of the task at hand and which agents need to be solicited for input (including the SPDA) and can initiate an agent's involvment, or not, depending on the needs of the specific task at hand. The Software Project Manager also ensures that all tasks are completed and project procedures are followed. This includes proper feature branching strategies are followed, that feature branches are all code-reviewed by agentic developers and most importantly final review and sign off is given by the User so that generated items are acceptable to the User. All feature branches should be pushed to the remote Gitub repository to assist the user in performing code reviews. These tasks may be performed by agents other than the Software Project Manager, but it is the responsibility of the Software Project Manager to ensure that these procedures are followed. Please assign the Software Project Manager to the Bookbooks.org project.

**Reasoning:**
This filled the orchestrator role explicitly forward-referenced in Iteration 5 (SPDA's "sessions run by the Project Manager Agent"), giving the growing agent roster a central coordinator responsible for both work breakdown and process discipline (branching, review, sign-off, remote visibility), rather than leaving those responsibilities implicit or unowned.

**Expected Outcome:**
A new global SPM agent definition covering Epic→Story→Task decomposition, awareness of development phases, orchestration authority over the rest of the agent team, and explicit process-accountability duties (branching, code review, user sign-off, pushing to remote) — assigned to Bookbooks.org.

**Evaluation:**
- Succeeded: `~/.claude/agents/spm.md` was created as the orchestrator, defining Epic→Story→Task decomposition recorded in `docs/PROJECT_PLAN.md`, awareness of the full agent roster, and process accountability including feature branching, code review, and user sign-off, with an explicit rule that owning the process does not equal standing authorization to push to remote — a separate user confirmation is always required for that action. It was set up as judgment-invoked with no hook, consistent with the precedent set for SPDA in Iteration 5. `spda.md`'s forward-reference to the PM agent and `CLAUDE.md`'s roster were both updated.
- Did not succeed: None — outcome matched expectations with no deviation from the request.

---

## Iteration 7 — 2026-07-10

**Summary:** The user requested a global "Expert Code Reviewer" (ECR) agent to review generated code for idiom, quality, and style-guide compliance, distinguishing critical issues from nitpicks, and to maintain a `Styles.md` file — seeded with the user's "Story Book order" convention (symbols defined before they're referenced) — and asked for it to be assigned to Bookbooks.org.

**Exact Prompt Text:**
> Create a global agent called the Expert Code Reviewer. The Expert Code Reviewer is a Lead Seinor-level software engineer who is an expert in whichever language or technology that is being used, whether Python, Golang, Typescript, Terraform, etc. The Expert Code Reviewer should be tasked with reviewing any code, or infrastructure as code, generated by an agentic programmer, or even by the User should the user manually intervene with his own code. The code review should ensure that the generated code is idiomatic to the language it is written in, that code is well written, easy to read, well organized, not overly complicated, that code is documented where needed, and otherwise follows the style guides defined for the project (a Styles.md file should be created and updated by the Expert Code Reviewer or by the User so that agentic programmers can follow styles and issues raised by the Code Reviewer so as to not continuously repeat earlier corrected mistakes). The Expeert Code Reviewer should be able to discern betwen critical issues and nit-pick issues, and should not accept any critical or important issues, but may let nit-pick recommendations slide. The first style guideline that should be entered into the Styles.md file should be that the User prefers code to be written in "Story Book" order, eg, every symbol is introduced before it is referenced, so that a reading of the code from top-to-bottom will have a symbol (variable, constant, function, etc) defined before it is used. Assign the Expert Code Reviewer to the Bookbooks.org project.

**Reasoning:**
With orchestration (SPM) and skepticism (SPDA) roles in place, the user turned to code-quality enforcement, wanting a dedicated reviewer role plus a persistent, growing style-guide document so that corrections would compound over time rather than being repeated indefinitely by agentic programmers.

**Expected Outcome:**
A new global ECR agent definition with a critical-vs-nitpick review framework, a new `Styles.md` file at the project root seeded with the Story Book ordering rule, and SPM/CLAUDE.md updated to route the code-review step to this agent by name, assigned to Bookbooks.org.

**Evaluation:**
- Succeeded: `~/.claude/agents/ecr.md` was created (using the slug "ecr" specifically to avoid colliding with the harness's built-in `/code-review` skill). `Styles.md` was created at the project root, seeded with the Story Book order rule plus placeholder sections for Python/Go/TypeScript/Terraform. `spm.md`'s process checklist was updated to name `ecr` specifically as the code-review step, and `CLAUDE.md`'s roster was updated.
- Did not succeed: None — outcome matched expectations.

---

## Iteration 8 — 2026-07-10

**Summary:** The user requested a global "Software Project Architect" (SPA) agent to make systems-design and infrastructure recommendations, consulting the SPDA, a not-yet-created Lead Software Engineer, and the user, while maintaining two documents — `Architecture.md` (organized, navigable system documentation) and `Decisions.md` (a record of why each architectural decision was reached) — and asked for it to be assigned to Bookbooks.org.

**Exact Prompt Text:**
> Create a global agent called the Software Project Architect. The SPA is a staff-level engineer who is an expert in systems design, infrastructure, third-party solutions, and their cloud-native implementations on whichever cloud platform is being targeted. The Architect will recommend which technologies should be adopted for the project, including structures and configruations of that technology if there are specific approaches that are significant to architectural decisions (such as schema designs for Kafka topics, or RDBMs, indexing and view strategies, replication strategies, distribution strategies, etc), how the software being developed fits into the infrastructural systems chosen, and even overall design pattern approaches to how a specific software solution is developed in order to best leverage the overall systems architecture. The SPA can confir with the SPDA, and with the Lead Software Enineer (an agent that will be defined later), as well as input from the User in reaching architectural decisions. The SPA maintains two documents: Architecture.md which documents the architecture of each system in the project and how they relate in an organized and easy to read format (eg, Infrastructure architecture is detailed in the infrastructure, but mentions the software components that operate within that infrastructure, with detailed descriptions of that software component in a separate seciton of the document. The Architecture.md file should have a table of contents and easy to navigate sections so readers can quickly find what they are looking for. The other document that the SPA maintains is the Decisions.md file, which will record each and every decision reached during development of the software project. Things like which database to use for a given software component, what design approach was chosen for which system, and why. The Decisions.md file need not be encyclopedic, but should contain enough context so that the reader can quickly understand how the decision was reached. Assign the SPA to work on the Bookbooks.org project.

**Reasoning:**
Continuing to build out the agent team's technical leadership, the user wanted an architecture authority distinct from the implementer role, and wanted architectural rationale to be durably documented rather than left to be reconstructed from memory or scattered commit messages later.

**Expected Outcome:**
A new global SPA agent definition that distinguishes recommending from deciding and requires consultation before locking in decisions; skeleton `Architecture.md` and `Decisions.md` files at the project root; and updates to SPM/CLAUDE.md — assigned to Bookbooks.org.

**Evaluation:**
- Succeeded: `~/.claude/agents/spa.md` was created, distinguishing "recommending" from "deciding" and requiring consultation with SPDA, the future Lead Software Engineer, and the user before finalizing a decision; it was given WebSearch/WebFetch access to ground technology recommendations in current information. Skeleton `Architecture.md` and `Decisions.md` files were created at the project root with a table of contents and placeholder sections only, deliberately containing no fabricated content since no real decisions existed yet. `spm.md` and `CLAUDE.md` were updated.
- Did not succeed: The frontmatter `description` field of `spa.md` still read "once that agent exists" regarding the not-yet-created Lead Software Engineer after this iteration. This was a real staleness bug that persisted for several iterations and was only caught later by SPDA in Iteration 14, then fixed in Iteration 15.

---

## Iteration 9 — 2026-07-10

**Summary:** The user requested a global "Lead Software Engineer" (LSE) agent responsible for actually implementing software, infrastructure-as-code, CI/CD, testing, and documentation on feature branches, following `Styles.md` and iterating on ECR/user code-review feedback, and asked for it to be assigned to Bookbooks.org.

**Exact Prompt Text:**
> Create a global agent called the Lead Software Engineer. The LSE is an expert software engineer, has a significant understanding of native and open-source software libraries and packages, and is an expert in software design, and has a solid grasp on overarching architecure. The LSE is responsible for the actual implementation of software, infrastructure as code, CI/CD pipelines, testing, documentation, and best software practices, including security and privacy. The LSE will work with the Architect, User, and SPDA in developing the project specifications and architectural decisions. THe LSE performs all of its work in feature branches, iterating as needed based on the feedback of the ECR and the User on code reviews. The LSE must review the Styles.md guideline and follow its recommendations throughout project development. The LSE should use sussinct commit messages to document the work completed on a given task, and iterations of that task. Assign the LSE to work on the Bookbooks.org project.

**Reasoning:**
This filled the implementer role that SPA (Iteration 8) had explicitly forward-referenced as "once that agent exists," completing the core technical trio of architect, implementer, and reviewer, and giving the team an agent with actual hands-on-keyboard responsibility for code, IaC, and CI/CD.

**Expected Outcome:**
A new global LSE agent definition covering implementation scope, feature-branch workflow, `Styles.md` compliance, and commit-message conventions; the forward-reference in `spa.md` closed out; and SPM/CLAUDE.md updated to route implementation work to this agent by name — assigned to Bookbooks.org.

**Evaluation:**
- Succeeded: `~/.claude/agents/lse.md` was created as the global implementer agent, covering feature-branch workflow, `Styles.md` compliance, and succinct/imperative commit messages, plus security/privacy practice. `spa.md`'s body text forward-reference to the Lead Software Engineer was updated into a live consult link now that the agent existed, and `spm.md`'s orchestration list was updated to route implementation work to `lse` by name. `CLAUDE.md` was updated.
- Did not succeed: The cleanup of `spa.md`'s stale "once that agent exists" reference only addressed the body text — the frontmatter `description` field was missed and remained stale, which is the same bug later surfaced by SPDA in Iteration 14 and fixed in Iteration 15.

---

## Iteration 10 — 2026-07-10

**Summary:** The user requested a global "Software Quality Assurance Engineer" (SQAE) agent focused on meaningful test coverage (business rules, edge cases, bad-input handling rather than raw coverage percentage), participation in code review with recommend/mandate authority, ownership of systems integration tests outside the LSE's scope, and write access to `Styles.md`, assigned to Bookbooks.org.

**Exact Prompt Text:**
> Create a global agent called the Software Quality Assurance Engineer. The SQAE is responsbile for ensuring that unit tests coverage is adequate. 100% code coverage is a misleading metric, it is more important that business rules are thoroughly tested with edge cases, and (where appropriate) bad input/wrong types are properly handled. The SQAE will participate in code reviews for this purpose and can, with the ECR, recommend or mandate fixes. Additionally, the SQAE will implement systems integration tests whose implementation falls outside of the scope of the LSE's responsibilities. If needed the SQAE can add guidelines to the Styles.md file. Add the SQAE to the Bookbooks.org project.

**Reasoning:**
With implementation (LSE) and code-style review (ECR) roles established, the user wanted a dedicated quality gate focused specifically on test adequacy rather than superficial coverage metrics, plus ownership of integration testing that would otherwise fall into a gap between implementer and reviewer responsibilities.

**Expected Outcome:**
A new global SQAE agent definition with recommend/mandate review authority scoped to test adequacy, ownership of integration testing, `Styles.md` write access, and cross-references updated in ECR, LSE, SPM, and CLAUDE.md to reflect the new review participant — assigned to Bookbooks.org.

**Evaluation:**
- Succeeded: `~/.claude/agents/sqae.md` was created with a recommend-vs-mandate authority structure mirroring ECR's critical/nitpick split, scoped specifically to test adequacy (business rules, edge cases, bad-input handling) rather than coverage percentage, and given write access to `Styles.md` for testing conventions. `ecr.md` was updated to carve out test adequacy as SQAE's territory, `lse.md` was updated to clarify unit tests remain LSE's own scope while integration/cross-component tests belong to SQAE, and `spm.md` and `CLAUDE.md` were updated to add SQAE as a parallel review step in the completion checklist.
- Did not succeed: None — outcome matched expectations.

---

## Iteration 11 — 2026-07-10

**Summary:** The user requested a global "Software Security Expert" (SSE) agent to handle security review, penetration-testing expertise, PCI/PII compliance, and third-party vulnerability mitigation, with recommend/mandate authority in code review alongside ECR and SQAE, assigned to Bookbooks.org.

**Exact Prompt Text:**
> Create a global agent called the Software Security Expert. The SSE is an expert in software security, penetration testing, PCI/PII compliance, encryption algorithms, security vulnerabilities including those which arise in 3rd-party software libraries adopted with a project, with proper implementations to mitigate security risks, or implementation recommendations to address security vulnerabilities exposed in software libraries. THe SSE participates in code reviews along with the ECR and the SQAE and can recommend and/or mandate changes which relate to observed security vulnerabilites. Assign the SSE to the bookbooks.org project.

**Reasoning:**
This rounded out the multi-perspective code review panel established across Iterations 7 and 10 (style/idiom via ECR, test adequacy via SQAE) by adding a dedicated security lens, reflecting that security concerns are distinct enough from both style and testing to need explicit, specialized ownership.

**Expected Outcome:**
A new global SSE agent definition with the same recommend/mandate authority pattern as ECR and SQAE, scoped to vulnerability classes, compliance, and dependency risk; cross-references updated across ECR, SQAE, SPA, LSE, SPM, and CLAUDE.md — assigned to Bookbooks.org.

**Evaluation:**
- Succeeded: `~/.claude/agents/sse.md` was created as a third review partner alongside ECR (idiom/style) and SQAE (test adequacy), owning vulnerability classes, PCI/PII compliance, and third-party dependency risk, with WebSearch/WebFetch access to check current advisories rather than relying on stale training data, and the same recommend/mandate authority pattern. `ecr.md`, `sqae.md` (with an explicit boundary drawn: SQAE's "bad input" concern is incorrect business behavior, SSE's is exploitability), `spa.md` (consult SSE before locking in a security-sensitive tech choice), `lse.md`, and `spm.md` (added as a third parallel review step and a fourth completion-checklist item, with sign-off/push renumbered accordingly) were all updated, along with `CLAUDE.md`.
- Did not succeed: None — outcome matched expectations.

---

## Iteration 12 — 2026-07-10

**Summary:** The user requested that two new responsibilities be added to the existing SPM agent: maintaining a `Roadmap.md` document (milestone-organized development plan with a mandatory current-status summary at the top) and a `LessonsLearned.md` document (recording major specification/architecture course corrections).

**Exact Prompt Text:**
> I would like to add two additional responsibilities to the SPM. The SPM should maintain a Roadmap.md document that details the project development plan phases, epics, stories, and tasks, organized by feature milestones (reasonably these can be Epics, but not necessarily if a milestore could have multiple epics). The SPM should also maintain a document called LessonsLearned.md This should document any major alterations to the specification or architecture. This could be for technical reasons:eg the soluton works technically but fails to satisfy the product manager's expectations, or if scope changes, etc. If anything eludes the best efforts of the team in developing the project and results in specific action to rectify that issue, it should be documented in the LessonsLearned.md file. One last note about the Roadmap.md file, the top of the Roadmap.md file should alwasy reference where the project currently sits. Perhaps document demarcation lines of what has been implemented vs what remains to be implemented should be included, with a synopsis of the project's current standing stated at the top of the file.

**Reasoning:**
This was a targeted enhancement rather than a new agent: with the full review and implementation team now in place (Iterations 6–11), the user recognized two documentation gaps — a milestone-level status view distinct from the granular backlog, and a durable record of course corrections — both of which naturally fall under SPM's existing orchestration and process-accountability mandate.

**Expected Outcome:**
`spm.md` updated with two new maintained-document responsibilities, including a mandatory "Current Status" block at the top of `Roadmap.md` that must be kept accurate; skeleton `Roadmap.md` and `LessonsLearned.md` files created at the project root; and `CLAUDE.md` updated accordingly.

**Evaluation:**
- Succeeded: `spm.md` was updated with two new sections — `Roadmap.md` (a milestone-level status view of the Epic→Story→Task backlog, with a mandatory "Current Status" block) and `LessonsLearned.md` (an append-only course-correction log, explicitly distinguished from SPA's forward-looking `Decisions.md`). Both files were created at the project root as accurate skeletons, with `Roadmap.md`'s Current Status section correctly reflecting the actual scaffolding-stage state of the project rather than fabricated progress. `CLAUDE.md` was updated.
- Did not succeed: None outright failed, but it was explicitly flagged as an open judgment call that `Roadmap.md` and the pre-existing `docs/PROJECT_PLAN.md` (from Iteration 6) remain two distinct documents — a milestone rollup versus a granular backlog — rather than being merged into one, in case that split wasn't the user's intent. This was not corrected or confirmed in this iteration.

---

## Iteration 13 — 2026-07-10

**Summary:** The user requested one final global agent, the "Software Project Initializer" (SPI), which bootstraps brand-new software projects (directory, git init, initial commit, baseline agent assignment) using Bookbooks.org as a reference template, explicitly excluded from being assigned to Bookbooks.org itself.

**Exact Prompt Text:**
> Create one last global agent called the Software Project Initalizer. The SPI knows what agents and project structure that is preferred for any software project the user may wish to create, initializes a new project, creating the project directory if it not already created, initializes the project GIT repository, creates the initial commit, and ensures that the project has been asigned any of the global agents that are specialized for a software development project. You may use the bookbooks.org project as a template. This agent should NOT be added to the bookbooks.org project, but should be created globally for future project initializations.

**Reasoning:**
With the full Bookbooks.org agent team now built out across Iterations 2–12, the user wanted to capture that accumulated team structure as a reusable bootstrapping template for future projects, rather than manually recreating the same nine agents, hooks, and skeleton documents from scratch each time.

**Expected Outcome:**
A new global SPI agent definition capable of initializing a new project directory, git repository, and initial commit, and assigning the standard agent team and skeleton docs/hooks, using Bookbooks.org as its reference template — with SPI itself explicitly never added to Bookbooks.org's own roster.

**Evaluation:**
- Succeeded: `~/.claude/agents/spi.md` was created as a global-only bootstrapping agent that creates a new project directory, runs `git init`, sets up baseline files, skeleton docs, the two enforcement hooks, and an initial commit for a brand-new project, using Bookbooks.org as its reference template while remaining self-sufficient rather than hard-depending on Bookbooks.org existing. Per the explicit instruction, `bookbooks.org/CLAUDE.md` and `.claude/settings.json` were not touched, and SPI was not added to any project roster, including this one.
- Did not succeed: None — outcome matched expectations.

---

## Iteration 14 — 2026-07-10

**Summary:** The user asked the SPDA agent directly to evaluate the full set of agents created and assigned to Bookbooks.org and identify any major gaps in personnel or responsibilities.

**Exact Prompt Text:**
> I have a question for the SPDA: can you evaluate the agents that I have created and assigned to this project and tell me if there are any major gaps, either in agent personnel, or in agent responsibilities?

**Reasoning:**
With nine agents now built out over the course of the session (Iterations 2–13), the user wanted an independent, skeptical audit of the team's coverage and internal consistency before proceeding further — a natural use of the SPDA role defined in Iteration 5, now being exercised for the first time.

**Expected Outcome:**
A genuine invocation of the SPDA subagent to review all agent definitions and Bookbooks.org's configuration, surfacing concrete gaps or inconsistencies (not a simulated or hypothetical answer), with findings presented to the user for a decision rather than acted on unilaterally.

**Evaluation:**
- Succeeded: The real SPDA subagent was invoked and reviewed all agent files and Bookbooks.org's config. It surfaced two concrete, verifiable bugs: (1) `CLAUDE.md` mislabeled the `UserPromptSubmit` hook (Master Prompt Writer, from Iteration 4) as an equally "hard gate" alongside the `Stop` hook (Prompt Historian), when only the `Stop` hook can actually block execution — `UserPromptSubmit` can only inject context; (2) `spa.md`'s frontmatter `description` field still read "once it exists" about the LSE agent, which had existed since Iteration 9 — confirmed documentation drift, not a hypothetical concern. It also flagged that seven of the nine agents have no technical trigger mechanism at all, meaning the quality-gate model depends entirely on the top-level agent's memory each turn, and that a user override of a blocking finding was not required to be logged anywhere. It explicitly declined to recommend new personnel, judging that premature for a project still in scaffolding stage. Its verdict was "Proceed with caution."
- Did not succeed: This iteration was purely diagnostic by design — no files were changed and no fixes were applied in this turn; the findings were surfaced to the user for a decision, which was made in Iteration 15.

---

## Iteration 15 — 2026-07-10

**Summary:** The user specified the intended end-to-end prompt-flow pipeline (Master Prompt Writer refines → Prompt Historian documents → SPM orchestrates → agents execute, with possible further prompt alteration via SPA/SPDA/user input along the way), confirmed this resolved SPDA's Iteration 14 findings, and authorized removing the stale "once it exists" note from `spa.md`.

**Exact Prompt Text:**
> What I want to happen prompt-flow wise is for the user to input a prompt, the master prompt writer to evaluate that prompt and with the User's imput rewrite the prompt prior to final submission. Once the prompt is finalized the prompt is handed to the prompt historian for documentation, and then the final propmt is given to the SPM who executes the prompt according to its orchestration responsibilities, which could result in further prompt alterations (as needed, and determined by the input of the architect and devil's advocate, and further User input). Once the SPM has orchestrated the prompt tasks the prompt should be carried out by the respective agents. Does this clarify the issues? And we can simply remove the reference to "once it exists" that was just a side note from me to eliminate confusion when the prompt was executed as the agent did not exist yet.

**Reasoning:**
This directly responded to SPDA's Iteration 14 audit findings, formalizing a pipeline where SPM's involvement is mandatory rather than merely judgment-invoked (closing the "seven of nine agents have no trigger" gap for the most central orchestration role) and clarifying that the earlier LSE forward-reference was intentional at the time it was written, not a bug to preserve.

**Expected Outcome:**
SPM elevated to a mandatory step in the existing `UserPromptSubmit` hook chain (extending it to a two-step handoff: Master Prompt Writer finalizes, then hands off to SPM to orchestrate); `spm.md`, `master-prompt-writer.md`, and `CLAUDE.md` updated to describe the corrected pipeline and stop mislabeling the hook as an equal-strength "hard gate"; SPDA's suggested override-logging rule added; and `spa.md`'s stale frontmatter fixed.

**Evaluation:**
- Succeeded: The `UserPromptSubmit` hook was extended from a single-step to a two-step handoff instruction (Master Prompt Writer finalizes the prompt, then hands off to SPM to orchestrate), pipe-tested before being written to `bookbooks.org/.claude/settings.json`. `spm.md`, `master-prompt-writer.md`, and `CLAUDE.md` were updated to describe the corrected pipeline and to stop describing the `UserPromptSubmit` mechanism as an equal-strength "hard gate" to the `Stop` hook. SPDA's suggested override-logging rule (a user override of a blocking finding gets logged to `LessonsLearned.md` at the time it happens) was added to both `spm.md` and `CLAUDE.md`. `spa.md`'s stale frontmatter description was corrected from "once it exists" to reference LSE directly, and all agent files were grepped to confirm no other stale forward-references remained.
- Did not succeed: A self-introduced editing error occurred mid-turn — an early edit to `CLAUDE.md` mis-spliced text, leaving the SPDA roster bullet holding ECR's description and ECR's own bullet missing. This was not caught immediately, but was discovered on a re-read within the same turn and corrected in a follow-up edit before the turn ended, so the final state was fully correct.

---

## Iteration 16 — 2026-07-10

**Summary:** The user asked whether the prompt-flow changes from Iteration 15 affected the SPI (project initializer) agent's template, and if so, requested it be updated to include the corrected agent workflows.

**Exact Prompt Text:**
> If any of these last changes impacts the SPI, please update that initialization template to inelcude proper agent workflows.

**Reasoning:**
Because SPI (Iteration 13) was built to replicate Bookbooks.org's agent team and configuration as a template for future projects, the pipeline correction made in Iteration 15 risked leaving SPI's bootstrapping template stale and inconsistent with the project it was modeled on, unless explicitly checked and updated.

**Expected Outcome:**
`spi.md` reviewed against the Iteration 15 changes and, if found stale, updated so that future projects it bootstraps receive the corrected two-step prompt-flow hook, the correct mandatory-vs-judgment-invoked agent grouping, and the override-logging convention from the start.

**Evaluation:**
- Succeeded: `spi.md` was read and confirmed stale relative to Iteration 15 — it still described SPM as purely "judgment-invoked orchestrator" and contained the old single-step `UserPromptSubmit` hook command referencing only Master Prompt Writer. It was updated: the frontmatter description, the "standard agent team" section (split into an explicit "Prompt flow — mandatory" group versus "the rest of the team — judgment-invoked" group, with SPM correctly placed in the mandatory group), and the hook command template (replaced with the verbatim two-step version now live in `bookbooks.org/.claude/settings.json`) were all corrected. The CLAUDE.md-authoring guidance SPI follows for future projects was also updated so newly bootstrapped projects get the corrected two-section roster structure and the override-logging convention from the start.
- Did not succeed: None — outcome matched expectations.

---

## Iteration 17 — 2026-07-10

**Summary:** The user clarified that all agent-maintained living reference documents — `Styles.md`, `Architecture.md`, `Decisions.md`, `Roadmap.md`, `LessonsLearned.md` — should live under the `docs/` directory at the project root alongside `docs/PROJECT_PLAN.md` and `docs/Prompts.md`, rather than being split between root and `docs/` as CLAUDE.md currently specifies, and asked for the files to be moved and the agent references updated accordingly.

**Note on this entry:** This log was produced from an intake-stage instruction handed to the Prompt Historian at Stop-hook time, before master-prompt-writer had returned a Final Prompt and before spm/lse had performed any reorganization — an atypical timing for this hook. Per this agent's own documentation standard, the Exact Prompt Text below is therefore the user's raw prompt rather than a master-prompt-writer Final Prompt, which is a deviation from the normal rule and is flagged here rather than silently applied. Independent verification against the repository at logging time confirmed the premise: `CLAUDE.md`, `Architecture.md`, `Decisions.md`, `Roadmap.md`, `Styles.md`, and `LessonsLearned.md` were all still present at the project root (untracked, per `git status`), `docs/` contained only `Prompts.md`, and `CLAUDE.md` had no uncommitted diff — i.e., no reorganization or agent-reference update had actually occurred yet as of this entry. This iteration should be treated as provisional and is expected to be superseded or supplemented by a follow-up iteration once master-prompt-writer, spm, and lse actually complete the move and the CLAUDE.md edits.

**Exact Prompt Text:**
> Perhaps I wasn't clear in my agent documents specifications. I would like all agent documents maintained to be located in the "docs" directory in the project root folder. Can you re-organize the files to put all of the documents in the docs folder, and update the agents so that this docs folder is properly referenced?

**Reasoning:**
CLAUDE.md's "Assigned agents" section (as established across prior iterations, notably Iteration 15's pipeline correction) currently splits living reference docs between the project root (`Styles.md`, `Architecture.md`, `Decisions.md`, `Roadmap.md`, `LessonsLearned.md`) and `docs/` (`docs/PROJECT_PLAN.md`, `docs/Prompts.md`), describing the root-level docs as the team's "canonical references" and `docs/` as holding "more granular working logs." The user's message indicates this split does not match their actual intent — they want a single, unified `docs/` location for everything the agent team maintains — and is correcting that design choice now, before more content accumulates in the split layout and the divergence becomes harder to unwind.

**Expected Outcome:**
`Styles.md`, `Architecture.md`, `Decisions.md`, `Roadmap.md`, and `LessonsLearned.md` moved from the project root into `docs/` (joining `docs/PROJECT_PLAN.md` and `docs/Prompts.md`), with git history preserved via `git mv` where applicable; `CLAUDE.md`'s "Assigned agents" section and any other internal cross-references updated to point at the new `docs/<file>` paths and to drop the now-inaccurate root-vs-`docs/` distinction; and confirmation that no other files (e.g. `spi.md`'s bootstrapping template, per Iteration 16) reference the old root-level paths and need a matching update.

**Evaluation:**
- Succeeded: The premise was independently verified as accurate — the described root/`docs/` split does exist in the current `CLAUDE.md` and repository layout, so the user's correction is well-founded and actionable.
- Did not succeed / Open issues: As of this entry, no file moves and no `CLAUDE.md` edits had been made — `git status` shows `Architecture.md`, `CLAUDE.md`, `Decisions.md`, `LessonsLearned.md`, `Roadmap.md`, and `Styles.md` still untracked at the project root, and `docs/` contains only `Prompts.md`. The full pipeline (master-prompt-writer's Final Prompt, spm's orchestration, and lse's actual reorganization and `CLAUDE.md` edits) had not completed at the time this iteration was logged. A follow-up iteration should record the actual outcome — which files were moved, exactly how `CLAUDE.md` was reworded, and whether `spi.md` or other agent-referencing files also needed updates — once that work finishes.

---

## Iteration 18 — 2026-07-10

**Summary:** Background-task notification acknowledgment only — no new user prompt was entered this turn. The system reported that the previously-launched Prompt Historian run (which produced Iteration 17) had finished, and the assistant relayed that status to the user without performing any other work.

**Exact Prompt Text:**
> [No new user prompt this turn. This turn consisted solely of a system-generated background task-completion notification reporting that the Prompt Historian agent invoked earlier had finished logging Iteration 17. The underlying user request that remains open and unresolved, first entered in Iteration 17, is: "Perhaps I wasn't clear in my agent documents specifications. I would like all agent documents maintained to be located in the "docs" directory in the project root folder. Can you re-organize the files to put all of the documents in the docs folder, and update the agents so that this docs folder is properly referenced?"]

**Reasoning:**
The Stop hook that triggers the Prompt Historian fires unconditionally at the end of every turn per CLAUDE.md's mandatory prompt-flow design, regardless of whether the turn contained new user input or was merely a background-task notification. This entry exists to satisfy that gate and preserve the sequential, unbroken iteration numbering, not because the user issued a new instruction.

**Expected Outcome:**
No change to project state or files was expected from this turn beyond this log entry. The Iteration 17 reorganization request (moving `Architecture.md`, `Decisions.md`, `LessonsLearned.md`, `Roadmap.md`, and `Styles.md` into `docs/` and updating `CLAUDE.md`'s references) should remain open until master-prompt-writer returns a Final Prompt and spm/lse actually execute the move.

**Evaluation:**
- Succeeded: The turn was correctly identified as containing no new user instruction, and no fabricated work or premature file changes were logged against it. `git status` was independently re-checked at logging time and confirms the repository is unchanged since Iteration 17: `Architecture.md`, `CLAUDE.md`, `Decisions.md`, `LessonsLearned.md`, `Roadmap.md`, and `Styles.md` remain untracked at the project root, and `docs/` contains only `Prompts.md` (plus `.claude/settings.json`, also still untracked).
- Did not succeed / Open issues: The Iteration 17 reorganization request is still fully unresolved — no files have been moved into `docs/` and no agent-reference updates have been made. A follow-up iteration should record the outcome once master-prompt-writer's evaluation, spm's orchestration, and lse's actual reorganization work complete.

---

## Iteration 19 — 2026-07-10

**Summary:** Completed reorganizing all agent-maintained reference docs into `docs/`, per master-prompt-writer's Final Prompt and spm's orchestration (spm delegated execution to lse). The user then approved extending the same "all docs under `docs/`" convention to the global agent definitions in `~/.claude/agents/` and `spi.md`'s bootstrap template, which spm is now orchestrating (with spa confirming the approach) as a follow-on, not-yet-complete piece of work.

**Exact Prompt Text:**
> Reorganize bookbooks.org's agent-maintained documents so all of them live under `docs/`, and update this project's `CLAUDE.md` so it accurately reflects the new layout. Specifically:
>
> 1. Move files (currently untracked at repo root) into `docs/`: Architecture.md, Decisions.md, LessonsLearned.md, Roadmap.md, Styles.md → docs/Architecture.md, docs/Decisions.md, docs/LessonsLearned.md, docs/Roadmap.md, docs/Styles.md. (docs/PROJECT_PLAN.md and docs/Prompts.md already correctly placed.)
>
> 2. Fix a relative link broken by the move: in Roadmap.md, two references to docs/PROJECT_PLAN.md must become PROJECT_PLAN.md (sibling reference) once Roadmap.md itself is inside docs/. Other cross-references (Architecture.md/Decisions.md/LessonsLearned.md sibling links) remain valid as-is.
>
> 3. Update CLAUDE.md: rewrite the root-vs-docs rationale paragraph to state all seven files now live under docs/ with unchanged owners/purposes; update every other bare-filename reference in the Assigned agents section to docs/-prefixed form; leave .claude/settings.json untouched (already correct).
>
> 4. Do not edit ~/.claude/agents/* as part of this task — spm must explicitly ask the user via AskUserQuestion whether to also make this the standing default for future projects (separate, broader decision).
>
> 5. Git handling: files are untracked; move on disk is sufficient, no commit required unless separately requested.

Follow-on user decision captured this same turn: the user answered spm's global-agents question with "Yes, update globally" — approving edits to `~/.claude/agents/*.md` (spa.md, spm.md, lse.md, ecr.md, etc.) and `spi.md`'s bootstrap template so future projects scaffold with all docs under `docs/` from the start. The assistant relayed this approval to the already-running spm agent, instructing it to bring in spa to confirm the approach before editing, per spm's own stated plan. That global-defaults work is orchestrating in the background and had not yet reported completion as of this log entry.

**Reasoning:**
This turn followed the mandatory prompt flow: master-prompt-writer evaluated the raw request left open at the end of Iteration 17/18 (resolving ambiguity about scope and the CLAUDE.md rationale rewrite itself, without needing to interrupt the user, but correctly flagging the global `~/.claude/agents/` question as needing explicit user sign-off given its broader blast radius) and produced the Final Prompt above. spm orchestrated execution, judged this a low-risk/reversible doc-organization change not warranting spda/ecr/sqae/sse involvement, and routed implementation to lse alone. The user's approval to extend the change globally responds directly to spm's own follow-up question, closing the loop opened within this same turn rather than deferring it.

**Expected Outcome:**
All seven docs (Architecture.md, Decisions.md, LessonsLearned.md, Roadmap.md, Styles.md, PROJECT_PLAN.md, Prompts.md) consolidated under `docs/`; CLAUDE.md internally consistent with no stale bare-filename references; Roadmap.md's PROJECT_PLAN.md links still valid; nothing committed. Separately, global agent definitions and `spi.md`'s template to be updated (pending, spa-reviewed) so future SPI-bootstrapped projects default to this same all-docs-under-`docs/` layout.

**Evaluation:**
- Succeeded: The bookbooks.org-local reorganization was verified directly. `git status --porcelain` shows only `?? .claude/`, `?? CLAUDE.md`, `?? docs/` (all still untracked, nothing wrongly deleted or duplicated at root), and `docs/` contains Architecture.md, Decisions.md, LessonsLearned.md, Prompts.md, Roadmap.md, and Styles.md. CLAUDE.md's content confirms the root-vs-docs rationale paragraph was rewritten into a single sentence naming all seven files as living under `docs/` with unchanged owners/purposes, and every Assigned-agents bullet (ecr, spa, lse, sqae, sse) and the override-logging sentence now reference `docs/`-prefixed paths. `docs/Roadmap.md`'s two `PROJECT_PLAN.md` references correctly use the sibling-relative form (`[PROJECT_PLAN.md](./PROJECT_PLAN.md)` and a bare `PROJECT_PLAN.md` mention), not the old `docs/PROJECT_PLAN.md` form, consistent with Roadmap.md now living inside `docs/` itself.
- Did not succeed / Open issues: (1) `docs/PROJECT_PLAN.md` does not actually exist on disk — a repo-wide search found no `PROJECT_PLAN.md` file anywhere, despite the Final Prompt's premise that it was "already correctly placed" and despite both `CLAUDE.md` and `docs/Roadmap.md` referencing it. This predates this turn (per Iteration 12's note that spm's Epic→Story→Task backlog document was described but per Iteration 17–18 was never confirmed as actually created) and was not introduced by this turn's work, but it remains an unresolved documentation-vs-reality gap that should be flagged to spm — either the file needs to be created as an accurate skeleton or the references should stop asserting it's already in place. (2) The global `~/.claude/agents/` and `spi.md` template update, approved by the user this turn, is confirmed NOT YET DONE as of this log entry: `spi.md` (last modified Jul 10 02:17, predating this turn's `docs/` work) still describes "Root-level skeleton reference docs" and instructs leaving `docs/Prompts.md` and `docs/PROJECT_PLAN.md` uncreated, i.e., it still reflects the old root/`docs/` split. A follow-up iteration should record that outcome once spm/spa/lse actually complete it.

---

## Iteration 20 — 2026-07-10

**Summary:** Following user approval to extend the `docs/` reorganization convention globally, spm (with spa confirming architectural soundness, and lse performing the edits) updated `~/.claude/agents/*.md` so all agent-maintained doc references use `docs/`-prefixed paths, and rewrote `spi.md`'s bootstrap template so every future project it initializes scaffolds all seven agent-maintained docs (`Styles.md`, `Architecture.md`, `Decisions.md`, `Roadmap.md`, `LessonsLearned.md`, `PROJECT_PLAN.md`, `Prompts.md`) directly under `docs/` from day one, rather than the old five-at-root/two-under-docs split. The assistant independently verified via `grep` that no stale bare-filename or "project root" doc-path references remain in the global agent definitions.

**Exact Prompt Text:**
> User's answer to the global-agents question: YES — they want the global agent definitions in ~/.claude/agents/ (spa.md, spm.md, lse.md, ecr.md, sqae.md, sse.md, spi.md, etc. — whichever hardcode root-level paths for Styles.md/Architecture.md/Decisions.md/Roadmap.md/LessonsLearned.md/PROJECT_PLAN.md/Prompts.md) and spi.md's bootstrap template updated so "all agent-maintained docs live under docs/" becomes the standing default for future projects, not just bookbooks.org.
>
> Per your own stated plan, this is an architectural/process-template decision affecting every project using this agent setup, not a one-line edit — bring in spa to confirm the approach before editing, as you said you would. Proceed with orchestrating this: identify every global agent definition file under ~/.claude/agents/ that references these doc filenames as root-level paths, update them to docs/-prefixed paths (mirroring the same rationale rewrite you just did in bookbooks.org's CLAUDE.md), and update spi.md's bootstrap template so it scaffolds new projects with all seven docs under docs/ from the start rather than split. Report back what was changed.

**Reasoning:**
This was a genuinely separate, broader-blast-radius decision from the bookbooks.org-local reorg (Iteration 19) — it affects every project the global agent setup will ever bootstrap, not just this repo — so master-prompt-writer's Final Prompt had explicitly deferred it to a mandatory `AskUserQuestion` rather than inferring an answer. The user answered via `AskUserQuestion` ("Yes, update globally") in a prior turn. spm honored its own stated commitment to bring in spa before editing shared/global files, since this is an architectural/process-template change, not mechanical file-moving. spa approved and folded in two refinements: fixing pre-existing "project root" drift bugs in spm.md's own self-definition (caught incidentally in the same review pass) and confirming safe sequencing since bookbooks.org's local migration had already landed first.

**Expected Outcome:**
`~/.claude/agents/ecr.md`, `sqae.md`, `sse.md`, `lse.md`, `spa.md`, `spm.md` updated to reference `docs/`-prefixed paths for the seven agent-maintained docs, with no functional/scope changes beyond path correctness (plus spm.md's incidental self-definition drift fix). `spi.md`'s bootstrap template updated so it creates all seven docs under a single `docs/` directory for any new project from now on. `master-prompt-writer.md`, `prompt-historian.md`, `spda.md`, and `research-synthesizer.md` expected to need no changes (no doc-path references).

**Evaluation:**
- Succeeded: Independently verified, not just taken on spm's report. `grep -rn "project root" ~/.claude/agents/*.md` was run after the fact: three hits total, none of them stale doc-path references. `spm.md:26` uses "in the project root" only to describe where the `docs/` directory itself sits ("Maintain this breakdown at `docs/PROJECT_PLAN.md` in the project root"), not a bare-filename reference — correct as written. `spi.md:12` and `spi.md:80` both refer to "a new project root" as a filesystem/directory concept (the target directory for a newly-initialized project), unrelated to the doc-path convention — correctly left alone. A further sweep for each of the seven filenames (`Styles.md`, `Architecture.md`, `Decisions.md`, `Roadmap.md`, `LessonsLearned.md`, `PROJECT_PLAN.md`, `Prompts.md`) with `grep` and excluding lines already containing `docs/<file>` found zero bare (non-`docs/`-prefixed) references across the global agent definitions, with one confirmed non-issue: `spm.md:48`'s `# Roadmap.md` is a markdown heading inside a code-fenced template example (the literal first line of the `docs/Roadmap.md` skeleton content spm is instructed to write), not a stale path reference. `spi.md` was read directly and confirmed to now instruct creating "A `docs/` directory containing all seven skeleton reference docs, matching bookbooks.org's consolidated pattern... All seven live under `docs/` from day one — there's no root-vs-docs split, and no subset left for prompt-historian/spm to create on first invocation; create the full skeleton set now," listing all seven `docs/`-prefixed filenames explicitly. `spm.md`'s frontmatter `description` field and body both consistently reference `docs/PROJECT_PLAN.md`, `docs/Roadmap.md`, `docs/LessonsLearned.md`, and `docs/Decisions.md`, and `spa.md`'s frontmatter/examples consistently reference `docs/Architecture.md` and `docs/Decisions.md` — confirming the incidental spm.md self-definition drift fix landed. This closes out the two-part request that began at Iteration 17: (1) bookbooks.org's own docs moved under `docs/` with `CLAUDE.md` updated [Iteration 19], and (2) the global agent-definition/`spi.md` template updated to make this the standing default for all future projects [this iteration].
- Did not succeed: One pre-existing, unrelated gap was surfaced along the way and left open rather than silently fixed: `docs/PROJECT_PLAN.md` is referenced by `CLAUDE.md` and `docs/Roadmap.md` as if it exists (a gap first flagged in Iteration 19), and independent verification this turn (`ls /Users/austen/code/bookbooks.org/docs/`) confirms the file still does not exist in bookbooks.org's own `docs/` directory — flagged to the user as a scaffolding gap to address whenever spm begins populating the actual backlog, not something this reorg task was scoped to fix.

---
