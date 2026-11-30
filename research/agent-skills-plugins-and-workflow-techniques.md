# Field survey: current AI coding-agent workflows

**Checked:** 2026-11-30
**Scope:** Representative, non-exhaustive survey beyond a skills-library inventory. This is evidence for later decisions, not an adoption shortlist.

## Question and method

What workflow capabilities are available across coding agents and harnesses today, how do they work, and what is actually portable? The survey deliberately mixes better versions of familiar workflows with new techniques and interaction models; it does not filter on novelty or presumed library gaps. Discovery routes included first-party product documentation and changelogs across Anthropic, OpenAI, GitHub/Microsoft, Google, and open-source harnesses; protocol specifications and client-support matrices; and maintainer/practitioner accounts. Material behavior claims are corroborated with the source that owns the interface. Maintainer/practitioner results are labeled as reports, not independent efficacy evidence.

The user's existing library is context only. Possible transfer to existing workflows or skills is framed as a hypothesis for discussion, not a conclusion or prerequisite. No adoption decision is made here.

## Concrete workflow examples first

The examples mix improvements to recognizable work with newer interaction models. “Example workflow” describes documented capabilities; “What it improves/enables” is an inference from those mechanics, not a measured result; a transfer note is a hypothesis to discuss with the user, not a selection or conclusion. Where an example combines separate capabilities, it is labeled as a composition rather than a shipped end-to-end feature.

### 1. Make a recurring review workflow available on demand *(familiar workflow, better packaging)*

**Example workflow:** A developer asks for a focused PR/API review. The host sees a short skill name/description, loads the `SKILL.md` checklist only when relevant, then lets the skill consult a reference document or helper script. A separate read-only reviewer agent can inspect the resulting diff, and a deterministic hook can run the formatter or selected checks after edits. Agent Skills describes the on-demand content pattern; Claude Code and Codex document skill loading; Codex/Claude also document subagents and hooks. This is a composition, not one portable package feature. ([Agent Skills spec](https://agentskills.io/specification); [Claude Code Skills](https://code.claude.com/docs/en/skills); [Codex Skills](https://developers.openai.com/codex/build-skills); [Codex subagents](https://developers.openai.com/codex/agent-configuration/subagents); [Claude hooks](https://code.claude.com/docs/en/hooks))

To share the review procedure and an MCP context server together, a team could package those in Agent Plugins v1. A Claude Code or VS Code/Copilot-specific plugin can add other components such as agents or hooks, but those additions are not part of the v1 portable core. ([Agent Plugins spec](https://agent-plugins.org/specification); [Claude plugin components](https://code.claude.com/docs/en/plugins); [VS Code plugin compatibility](https://code.visualstudio.com/docs/agent-customization/agent-plugins))

**What it improves/enables:** A repeatable checklist and references need not be pasted into every prompt; independent review and deterministic checks can catch issues the authoring turn overlooks.

**Transfer hypothesis to discuss:** An existing review skill could be kept as the procedure and output contract, with a reviewer role or executable check added only if repeated work shows value. Whether that improves this user's process is open.

**Tradeoffs to verify:** The skill format's core is portable, but locations, optional frontmatter, invocation, tool names, and cloud loading differ. A skill does not enforce its own instructions. A second model adds cost and may not be independent; hooks are executable code with harness-specific failure and permission semantics. ([Agent Skills spec](https://agentskills.io/specification); [VS Code hook migration guidance](https://code.visualstudio.com/docs/agent-customization/hooks))

### 2. Triage and investigate a CI failure from the event, not a blank chat *(familiar workflow, more automated)*

**Example workflow:** A failed CI run or newly opened bug triggers an agent. It reads the failing job and repository instructions, reproduces the failure in the configured environment, makes a scoped change, reruns the check, then returns a proposed PR or an evidence-backed report. GitHub Agentic Workflows express tasks in Markdown plus YAML and compile to Actions; Copilot Automations can run from schedules, repository events, or an API with selected tools. ([Agentic Workflows](https://docs.github.com/en/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/about-github-agentic-workflows); [Copilot Automations](https://docs.github.com/en/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/about-automations))

**What it improves/enables:** Repeated triage has an explicit trigger and a prepared environment; a human can review a concrete diff or evidence packet rather than replaying debugging steps. Workflows can be read-only or permit only selected validated write types.

**Transfer hypothesis to discuss:** A repository skill might encode a triage checklist and evidence format, while a later event workflow invokes that procedure. That is one possible layering, not a recommendation to automate this user's tickets.

**Tradeoffs to verify:** Trigger filtering, plan/repository eligibility, identity and secrets, network access, allowed tools, run budget, timeouts, retries, and human approval. Agentic Workflows are GA, but the upstream repo warns that releases `>=0.83.3, <0.85.4` were retired after a security vulnerability; verify the exact current release. Copilot Automations require eligible private/internal repositories and plans. ([GA announcement](https://github.blog/changelog/2026-10-28-github-agentic-workflows-generally-available/); [gh-aw security notice](https://github.com/github/gh-aw); [Copilot automation availability](https://docs.github.com/en/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/about-automations#availability-and-permissions))

### 3. Verify a UI or integration like a user, not only as a diff *(familiar testing, broader evidence)*

**Example workflow:** For a UI bug, the agent starts the app in an isolated worktree, follows the failing user path in a browser, captures a before/after screenshot and console/log evidence, changes code, then repeats the path. For a service regression, expose the local logs/metrics/traces the agent needs and check an explicit latency/error objective. Anthropic documents browser automation in its long-running-agent experiment; OpenAI describes per-worktree app/observability environments driven through Chrome DevTools. ([Anthropic long-running harness](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents); [OpenAI harness engineering](https://openai.com/index/harness-engineering/))

**What it improves/enables:** It can catch integration, visual, or observability failures that a diff or unit tests do not expose, and gives a reviewer evidence of the path actually exercised.

**Transfer hypothesis to discuss:** A project-specific skill could record the launch recipe and user-visible acceptance steps; a later runtime could add browser/telemetry tools. This only fits work with a repeatable, testable interface and a safe environment.

**Tradeoffs to verify:** Browser and simulator setup can be flaky or expensive; screenshots and logs may contain sensitive data; tools may not see every browser-native UI; tests/evals can be gamed or incomplete. Keep the verifier separate from the completion claim and preserve artifacts for review.

### 4. Carry a multi-hour task through fresh contexts *(familiar task, durable state)*

**Example workflow:** An initializer sets up the environment, writes a feature checklist and launch script, and commits the scaffold. Later sessions read the progress log and Git history, choose one unfinished feature, run a smoke check, implement it, verify it end-to-end, and leave an updated progress artifact. Anthropic documents this approach for work spanning context windows. ([Anthropic: effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents))

**What it improves/enables:** A fresh context can resume from repository state rather than relying on a transcript or lossy compaction; the feature list makes “done” observable and reduces premature completion.

**Transfer hypothesis to discuss:** If work on this library or future research commonly spans sessions, a short progress/decision artifact could complement a skill. If tasks are short and independently verifiable, maintaining extra state may not pay for itself.

**Tradeoffs to verify:** Durable files can become stale, conflict with code, or be mistaken for authoritative instructions. Separate state from policy, link it to evidence, and check that resume procedures still run the app and tests.

### 5. Use a bounded loop for a narrow task with an external completion test *(portable technique; wrapper-dependent)*

**Example workflow:** A well-scoped greenfield task repeats an agent turn against the same task and evolving repository. Each iteration runs the same tests or browser check, saves useful progress in files/Git, and stops on a verifier result or explicit completion condition. Huntley's original Ralph description frames it as a simple loop; the Claude plugin and Gemini extension implement it with different lifecycle hooks and context-reset behavior. ([Huntley's original technique](https://ghuntley.com/ralph/); [Anthropic Ralph plugin](https://github.com/anthropics/claude-plugins-official/blob/main/plugins/ralph-loop/README.md); [Gemini Ralph extension](https://github.com/gemini-cli-extensions/ralph))

**What it improves/enables:** It can reduce repeated manual prompting where each iteration produces useful evidence and a clear test supplies backpressure. It can be composed from a CLI and hooks rather than a full task platform.

**Transfer hypothesis to discuss:** A skill could specify the task, verifier, and stop/handoff rules while the harness supplies a loop. The technique may not fit subjective tasks, tasks needing frequent human steering, or environments without a trustworthy verifier.

**Tradeoffs to verify:** Repeated turns can burn budget, reinforce a wrong interpretation, or exploit a weak test. Set a hard iteration/time/cost limit, keep a manual stop, and inspect whether each iteration is a new process, new turn, or same session and what state persists. Maintenance is version-specific: the Gemini Ralph repository's last push was 2026-02-02; Google says Gemini CLI is transitioning to Antigravity CLI without one-to-one feature parity. ([Gemini Ralph repository](https://github.com/gemini-cli-extensions/ralph); [Google transition notice](https://developers.googleblog.com/an-important-update-transitioning-gemini-cli-to-antigravity-cli/))

### 6. Let a tracker assign work to isolated agents *(new operating model)*

**Example workflow:** A tracker item moves into an eligible state; an orchestrator creates or reuses an isolated workspace, gives the agent a task-specific prompt, monitors/retries it, and returns a plan, PR, or investigation report for human review. Symphony describes bounded concurrency, issue-state reconciliation, and retry behavior. ([Symphony account](https://openai.com/index/open-source-codex-orchestration-symphony/); [Symphony draft specification](https://github.com/openai/symphony/blob/main/SPEC.md))

**What it improves/enables:** Human attention can shift from starting and nudging sessions to prioritizing queued work, reviewing outputs, and handling exceptions. Independent tasks can proceed without keeping the user's terminal session open.

**Transfer hypothesis to discuss:** A future workflow might treat a task map or ticket as a durable handoff unit if unattended work is desired. A Wayfinder map is a decision process with explicit human gates; it must not be reinterpreted as permission for autonomous implementation.

**Tradeoffs to verify:** Symphony is a draft spec, not a ready-made product guarantee, and leaves approval/sandbox policy to implementers. Ticket semantics, task claim/release, workspace persistence, identity, network, retry limits, observability, and human handoff need concrete policy. OpenAI's performance claims are its team's report, not a general benchmark.

### 7. Search a registry when the needed capability is not known in advance *(new discovery model)*

**Example workflow:** A user asks an agent to audit an unfamiliar file format. The client searches an approved registry for relevant skills or tools, presents the publisher and capability, then asks before enabling or connecting a result. GitHub Agent Finder documents search against a registry selected by the user and explicitly says results are not auto-installed; ARD defines the broader catalog/registry protocol. ([GitHub Agent Finder](https://github.blog/changelog/2026-06-17-agent-finder-for-github-copilot-now-available/); [ARD specification](https://agenticresourcediscovery.org/spec/))

**What it improves/enables:** The client can surface capabilities that the user did not preinstall or know by name, loading only what the current task calls for rather than carrying every tool description in context.

**Transfer hypothesis to discuss:** If users often cannot name the right skill or tool before starting, task-time discovery could be compared with a curated local library. The result depends on acceptable registries and how the client preserves approval/provenance.

**Tradeoffs to verify:** ARD remains a proposal. Search relevance is not trust; registry quality, publisher verification, artifact freshness, native protocol support, permissions, and no-auto-install behavior matter. Discovery can reduce curation overhead while increasing dependence on registry policy and remote availability. ([ARD spec status](https://github.com/ards-project/ard-spec); [ARD identity/trust and relevance rules](https://agenticresourcediscovery.org/spec/))

### 8. Pause a workflow for a structured human decision, not a free-form prompt *(new interaction model)*

**Example workflow (composed from separate protocol features; not claimed as one shipped product):** During a dependency migration, a server offers a rendered comparison of candidate upgrade paths, asks which target version to use in a schema-backed form, pauses its long-running task, then resumes when the user replies. MCP Apps, elicitation, and Tasks describe the pieces: inline UI, structured user input, and resumable asynchronous work. ([MCP Apps](https://modelcontextprotocol.io/extensions/apps/overview); [elicitation](https://modelcontextprotocol.io/specification/latest/client/elicitation); [Tasks](https://modelcontextprotocol.io/extensions/tasks/overview))

**What it improves/enables:** A consequential decision can be captured as a typed choice at the point it is needed, while task state is preserved; a rich UI can show a reviewable diff or dashboard instead of asking the user to infer from a text dump.

**Transfer hypothesis to discuss:** A skill could define the decision point, options, evidence to show, and approval requirement even if the current harness only supports a text question. A host-specific UI or remote-task implementation would be a separate investigation.

**Tradeoffs to verify:** Support is host-specific and negotiated; UI resources need sandbox/origin/CSP review; identity and sensitive data handling matter; cancellation in MCP Tasks is cooperative. The public client matrix currently marks no Tasks implementation, so verify a live host rather than infer support from the spec. ([MCP Apps security/client support](https://modelcontextprotocol.io/extensions/apps/overview#security-model); [MCP extension support matrix](https://modelcontextprotocol.io/extensions/client-matrix))

### 9. Swap the editor or call a peer agent without importing its internals *(new interoperability model)*

**Example workflow:** An engineer keeps an IDE but starts an ACP-compatible coding agent inside it; the agent streams updates, requests permissions, and presents diffs. For a specialized external capability, an A2A client can discover an agent card and delegate a long-running task without accessing that agent's internal tools or memory. The ACP documentation says full remote support is still in progress; A2A v1.0 describes the peer-agent task model, but this survey did not verify a coding workflow using A2A end-to-end. ([ACP overview](https://agentclientprotocol.com/protocol/overview); [A2A specification](https://a2a-protocol.org/latest/specification/))

**What it improves/enables:** The editor and coding agent can evolve independently; an agent can also ask an independently operated specialist to complete a task through a shared contract rather than configuring that specialist's internals.

**Transfer hypothesis to discuss:** This matters only if editor choice or peer-agent delegation is a real requirement. Otherwise a native integration may be simpler; this is a boundary to know about, not a reason to add a protocol.

**Tradeoffs to verify:** ACP remote support is in progress, some registry entries are adapters, and A2A coding adoption remains uncertain here. Check protocol version, actual methods/features, auth, permissions, session persistence, and provider cost.

## A non-exhaustive map of the landscape

The following is a navigation aid, not a closed taxonomy or vendor ranking. A single workflow may span several rows.

| Workflow question | Representative capability | Example evidence and limit |
| --- | --- | --- |
| What instructions or procedure should load? | `AGENTS.md`, Agent Skills, harness-specific rules, dynamically selected skills | `AGENTS.md` is plain Markdown. Agent Skills add discoverable metadata and optional resources/scripts; frontmatter and invocation semantics still vary. ([AGENTS.md](https://agents.md/); [Agent Skills spec](https://agentskills.io/specification)) |
| How are related capabilities shipped together? | Plugins, extensions, marketplaces | Agent Plugins v1.0 makes Skills + MCP the portable core; hooks, agents, commands, and installation/security behavior remain client-specific. ([Agent Plugins spec](https://agent-plugins.org/specification)) |
| How does the agent run or get controlled? | Hooks, subagents, worktrees, sandboxes, permission policies | Hooks can run at tool/session/stop boundaries; they are deterministic integration points, but event names, payloads, and failure semantics differ. ([Claude hooks](https://code.claude.com/docs/en/hooks); [Codex hooks](https://developers.openai.com/codex/hooks); [Copilot hooks](https://docs.github.com/en/copilot/reference/hooks-reference)) |
| How does it connect to tools, editors, or peer agents? | MCP, ACP, A2A | These cover host↔server, editor↔coding-agent, and agent↔agent relationships respectively; do not treat them as synonyms. ([MCP](https://modelcontextprotocol.io/specification/latest); [ACP](https://agentclientprotocol.com/get-started/introduction); [A2A](https://a2a-protocol.org/latest/specification/)) |
| How does it find something not already installed? | ARD catalogs/registries and product agent finders | ARD discovers; the selected resource still executes through its own protocol and policy. ([ARD](https://agenticresourcediscovery.org/spec/); [GitHub Agent Finder](https://github.blog/changelog/2026-06-17-agent-finder-for-github-copilot-now-available/)) |
| How does it keep working and prove progress? | Scheduled/event work, ticket queues, retries, progress files, repo maps, memory, tests, browser/telemetry loops | These can be portable design techniques, product workflows, or both. Local/cloud execution and state persistence are not interchangeable. ([Symphony](https://github.com/openai/symphony/blob/main/SPEC.md); [Anthropic long-running harnesses](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)) |

## Portability and current status: what is and is not established

| Example | Evidence of availability/maintenance checked | Boundary or uncertainty |
| --- | --- | --- |
| **Agent Skills** | Open specification plus current Claude Code, Codex, and VS Code documentation. The [`agentskills` repository](https://github.com/agentskills/agentskills) was pushed 2026-11-04. | The directory shape is the portable core. Supported locations, implicit/explicit invocation, frontmatter extensions, scripts, cloud sync, and context budgets vary. The spec itself marks `allowed-tools` experimental. |
| **Agent Plugins** | v1.0.0 is marked Published; the [specification repository](https://github.com/agentplugins/agent-plugins-spec) was pushed 2026-11-20. VS Code documents support; Google's 2026-08-06 announcement says it joined as a core maintainer and was beginning product support. | v1.0 standardizes only Skills and MCP config. It does not standardize installation, trust, permissions, sandbox, or all bundled components. Do not equate any two vendors' “plugin” labels. |
| **ARD** | GitHub Agent Finder was announced as available on all Copilot plans; Hugging Face publishes a Discover implementation. The spec repo was pushed 2026-11-24. | The published ARD spec is v0.91 **Proposal**; registry coverage and trust verification remain separate. GitHub says results are not auto-installed. |
| **MCP extensions** | Official spec pages describe Apps, Tasks, and Skills over MCP; [`ext-apps`](https://github.com/modelcontextprotocol/ext-apps) and [`ext-skills`](https://github.com/modelcontextprotocol/ext-skills) repositories were pushed 2026-11-30 and 2026-11-29. | Extensions are opt-in. The client matrix is community-maintained; Skills-over-MCP support is still being implemented, and the matrix currently marks no client for Tasks. Check the target client rather than inferring support from the spec. |
| **ACP** | The [protocol repository](https://github.com/agentclientprotocol/agent-client-protocol) was pushed 2026-11-30; Zed's registry lists many agents and editor integrations. | ACP's own intro says full remote-agent support is still in progress. Some registry entries are adapters rather than native implementations. |
| **OpenAI Symphony** | Published specification and maintainer account; the [repository](https://github.com/openai/symphony) was last pushed 2026-09-15. | Draft v1, not a product guarantee; Linear is the specification's tracker version and implementation security/approval choices are left open. |
| **GitHub Agentic Workflows** | GitHub announced GA on 2026-10-28; the repository was pushed 2026-11-30. | The repo README says releases `>=0.83.3, <0.85.4` were retired after a security vulnerability. Verify current version and advisory before trying any workflow. |
| **Cloud/session automation** | GitHub documents Copilot Automations and eligibility; Claude documents cloud scheduled tasks and `/loop`; Codex documents scheduled tasks/worktrees. | Availability and persistence depend on plan, client, machine state, runner, event type, identity, network, and permission policy. Claude labels cloud scheduled tasks research preview. |

Dates above are point-in-time maintenance/availability signals, not a ranking of quality. Documentation, specs, source code, and feature flags can change independently. A spec establishes a contract; it does not establish that a given product implements it.

## Cross-cutting transfer hypotheses (not recommendations)

These summarize patterns from the examples above. They are discussion prompts, not a shortlist or prerequisites; usefulness depends on the work and the available harness.

1. A question to explore is whether a short agent-facing map with linked sources of truth would help more than a large always-loaded prompt. OpenAI's report describes `AGENTS.md` as a table of contents; Aider computes a ranked code-symbol map.
2. Durable progress artifacts may help long tasks resume from observable state: Anthropic documents a progress log and feature checklist, while OpenAI's Symphony specification uses issue state and workspaces.
3. Embedding verification in the loop may provide stronger evidence than asking an agent to self-report completion; unit tests, browser behavior, logs, or metrics can cover different failure modes.
4. Worktrees or isolated workspaces may reduce concurrent edit collisions, but do not increase human review capacity and can differ from the real environment if setup or secrets are missing.
5. Lifecycle hooks can add context, validate outputs, log events, or block actions, but they are harness-specific adapters, not portable policy. Exact payloads, timeouts, fail-open/fail-closed behavior, permissions, and cloud availability require testing.
6. A bounded loop may fit an objectively verifiable task. Ralph examples show implementation patterns, not evidence that persistent retries converge; stop limits and external verification are material constraints.

These are synthesis/inference from the cited implementations, not claims of measured comparative performance.

## Questions to carry into the map

No tickets were created here. These are candidate-specific uncertainties for the map owner to chart if they could change a later shortlist:

- Is the later decision about portable instructions only, or are package installation, MCP tools, hooks, browser/desktop access, and scheduled runners in scope too?
- Would task-time search across registries be useful, and what registry provenance/trust/approval rules would make that acceptable? ARD is promising but still a proposal.
- Which execution model matters: local foreground sessions, isolated worktrees, GitHub/other hosted jobs, or scheduled/event-triggered work? What identities, secrets, network access, and human review boundary are acceptable?
- Is a skill's markdown folder enough, or would a plugin package that adds MCP servers and executable hooks be needed? How much harness-specific behavior is tolerable?
- Does the target editor need to be interchangeable with the agent (ACP), or do workflows need agent-to-agent delegation (A2A)? Which concrete clients and capabilities need to interoperate?
- What evidence should count as “verified”: unit/eval tests, browser behavior, logs/metrics, a second reviewer, or some combination—and what should stop a loop?
- Which candidate-level features are actually supported and maintained in the exact surface/account/plan we would use? The survey establishes examples, not their fit to this user.

## Primary sources and practitioner/maintainer leads

### Specs and protocols

- [Agent Skills format specification](https://agentskills.io/specification)
- [Agent Plugins specification v1.0](https://agent-plugins.org/specification)
- [Model Context Protocol specification](https://modelcontextprotocol.io/specification/latest)
- [MCP Apps](https://modelcontextprotocol.io/extensions/apps/overview) · [Tasks](https://modelcontextprotocol.io/extensions/tasks/overview) · [Skills over MCP](https://modelcontextprotocol.io/extensions/skills/overview) · [client matrix](https://modelcontextprotocol.io/extensions/client-matrix)
- [Agent Client Protocol](https://agentclientprotocol.com/get-started/introduction)
- [A2A v1.0 specification](https://a2a-protocol.org/latest/specification/)
- [Agentic Resource Discovery specification](https://agenticresourcediscovery.org/spec/) and [canonical repository](https://github.com/ards-project/ard-spec)

### Vendor/harness sources

- Anthropic: [Skills](https://code.claude.com/docs/en/skills) · [Plugins](https://code.claude.com/docs/en/plugins) · [Hooks](https://code.claude.com/docs/en/hooks) · [Subagents](https://code.claude.com/docs/en/sub-agents) · [scheduled tasks](https://code.claude.com/docs/en/routines) · [long-running-agent harness](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)
- OpenAI: [Codex Skills](https://developers.openai.com/codex/build-skills) · [Plugins](https://developers.openai.com/codex/plugins) · [Hooks](https://developers.openai.com/codex/hooks) · [Subagents](https://developers.openai.com/codex/agent-configuration/subagents) · [Worktrees](https://developers.openai.com/codex/environments/git-worktrees) · [harness engineering](https://openai.com/index/harness-engineering/) · [Symphony account and specification](https://openai.com/index/open-source-codex-orchestration-symphony/)
- GitHub/Microsoft: [Agent Finder](https://github.blog/changelog/2026-06-17-agent-finder-for-github-copilot-now-available/) · [Copilot Automations](https://docs.github.com/en/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/about-automations) · [Agentic Workflows GA](https://github.blog/changelog/2026-10-28-github-agentic-workflows-generally-available/) · [Agentic Workflows docs](https://docs.github.com/en/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/about-github-agentic-workflows) · [gh-aw source and security notice](https://github.com/github/gh-aw)
- VS Code: [Agent Skills](https://code.visualstudio.com/docs/agent-customization/agent-skills) · [Agent Plugins](https://code.visualstudio.com/docs/agent-customization/agent-plugins) · [Hooks](https://code.visualstudio.com/docs/agent-customization/hooks) · [Automations](https://code.visualstudio.com/docs/agents/run/automations)
- Google: [Agent Plugins announcement](https://developers.googleblog.com/agent-plugins-package-your-skills-tools-and-more/) · [Gemini CLI to Antigravity CLI transition](https://developers.googleblog.com/an-important-update-transitioning-gemini-cli-to-antigravity-cli/) · [Gemini CLI hooks](https://developers.googleblog.com/tailor-gemini-cli-to-your-workflow-with-hooks/) · [Google ARD announcement](https://developers.googleblog.com/announcing-the-agentic-resource-discovery-specification/)

### Maintainer/practitioner and project sources

- [Geoffrey Huntley's original Ralph description](https://ghuntley.com/ralph/) (practitioner account; product plugin behavior is checked separately above)
- [Aider repository map](https://aider.chat/docs/repomap.html) and [repository](https://github.com/Aider-AI/aider)
- [OpenHands persistent memory](https://docs.openhands.dev/sdk/guides/persistent-memory) and [SDK repository](https://github.com/OpenHands/software-agent-sdk)
- [Hugging Face ARD Discover implementation](https://huggingface.co/blog/agentic-resource-discovery-launch)
- [GitHub-maintained Claude plugin repository](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/ralph-loop) and [Google-maintained Gemini extension example](https://github.com/gemini-cli-extensions/ralph)
