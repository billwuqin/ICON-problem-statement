---
title: "Problem Statement for Autonomous Agent Observability, Intervention and Control (I&C) in Multi-Agent Operational Environments"
abbrev: "Observability and I&C"
category: info

docname: draft-wnd-opsawg-icon-ps-latest
submissiontype: IETF
number:
date:
consensus: true
v: 3
# area: AREA
# workgroup: WG Working Group
keyword:
 - agent observability
 - ai guardrail
 - agent intervention and control

author:
 -
    fullname: Qin Wu
    organization: Huawei
    email: bill.wu@huawei.com
 -
    fullname: Daniele Ceccarelli
    organization: Cisco
    email: daniele.ietf@gmail.com
 -
    fullname: Zhenqiang Li
    organization: CMCC
    email: li_zhenqiang@hotmail.com
 -
    fullname: Luis. M. Contreras
    organization: Telefonica
    email: luismiguel.contrerasmurillo@telefonica.com
 -
    fullname: Daniel King
    organization: Lancaster University
    email: d.king@lancaster.ac.uk

contributor:
-
    fullname: Parisa Foroughi
    organization: Nokia
    email: parisa.foroughi@nokia.com
-
    fullname: Justin Kintzele
    organization: J DIESEL NY
    email: jkintzele@jdieselny.com
-
    fullname: Shailesh Prabhu
    organization: Nokia
    email: shailesh.prabhu@nokia.com
-
    fullname: Qiufang Ma
    organization: Huawei
    email: maqiufang1@huawei.com
-
    fullname: Giuseppe Fioccola
    organization: Huawei
    email: giuseppe.fioccola@huawei.com

normative:

informative:

  MCP:
    title: Model Context Protocol
    target: https://modelcontextprotocol.io/
    date: November 2024

  A2A:
    title: Agent2Agent (A2A) protocol
    target: https://google-a2a.github.io/A2A/#/documentation?id=agent2agent-protocol-a2a
    date: April 2025

  IG1507:
    title: TM Forum, IG1507 Intervention and Control for Agentic Operation V1.0.0 DRAFT
    target: https://projects.tmforum.org/wiki/pages/viewpage.action?pageId=411641744
    date: May 2026

  IG1251G:
    title: TM Forum, IG1251G IP Network AN Level 4 Agentic Architecture for Multi-Scenario Autonomy
    target: https://projects.tmforum.org/wiki/pages/viewpage.action?pageId=401824956
    date: May 2026

  OpenTelemetry:
    title: OpenTelemetry (OTel)
    target: https://opentelemetry.io/

  AgentControl:
    title: Agent Control (Open-Source Runtime Guardrail Layer)
    target: https://github.com/agentcontrol/agent-control

  A2H:
    title: Agent-to-Human (A2H) Protocol Specification
    target: https://github.com/twilio-labs/Agent2Human

  Freehand:
    title: "Freehand: The Bitter Lesson Comes to Agent Harnesses"
    target: https://arxiv.org/abs/2612.02442
    date: December 2026

--- abstract

This document provides an overview of the issues associated with the
deployment of the observability, intervention, and control of autonomous
agent pipelines in managed operational and infrastructure environments. The
term "Observability, Intervention and Control" is used to describe a set of automated and
human-initiated mechanisms that guarantee the capability to observe, evaluate, constrain,
correct, and terminate Autonomous agents at any point, for any reason, irrespective of
their level of autonomy under which it operates, to ensure resilience, recovery,
and operational continuity.

The set of enabled observability, intervention and control reflects operator
service offerings to ensure that autonomous operations can be stopped, or safely
redirected when required and is designed in conjunction with agent to agent, agent
to tools, agent to human interaction and service and network policy.

This document also identifies several key areas that the Agent Observability,
Intervention and Control group will investigate to guide its
architectural and protocol work and associated documents.

--- middle

# Introduction

Autonomous AI agents are increasingly deployed across managed operational domains - including IP
and mobile networks, data centers, cloud platforms, and operational technology (OT) environments
at both the infrastructure and service levels {{IG1507}} {{IG1251G}}. Agent lifecycle management
comprises the following phases:

- Agent Discovery: Discover capabilities and skills and onboard the agent.

- Agent Deployment: Move the agent from pilot projects to production environments.

- Agent Upgrade: Update large language models, tools, prompts, and memory-related software.

To help operators govern autonomous agents consistently across heterogeneous environments, observability, control,
and intervention mechanisms must work in a collaborative manner to protect operations across the agent lifecycle,
and separate domain-agnostic supervisory semantics from domain-specific actuation payloads.

Because AI-driven operations are non-deterministic, autonomous agents can deviate from expected
operational and compliance boundaries. Current AI control mechanisms - often referred to as "AI
guardrails" - attempt to constrain agent behavior through input, output, and pre-action filters
with static boundary parameters (for example, blocking prompt injections or escalating predefined
high-risk commands).

However, as agentic AI systems construct multi-step workflows that modify live networks and
infrastructure, static pre-execution guardrails are insufficient. When an autonomous agent gradually
drifts from its intended goal, exceeds its delegated authority, or triggers cascading changes across
external tools and sub-agents at machine speed, operators currently lack vendor-neutral standards to
observe execution behavior and intervene safely before operational damage occurs.

Specifically, this document addresses four intertwined operational gaps:

- Lack of Runtime Behavioral Visibility and Attribution: General-purpose telemetry (such as OpenTelemetry
  {{OpenTelemetry}}) records raw execution traces, but lacks standardized semantics to link specific
  infrastructure changes back to an agent's declared operational objective, delegated authority scope,
  authorization decision records, and post-change service health.

- No Dynamic Runtime Guardrails: Existing identity and authorization frameworks (such as WIMSE and OAuth 2.0
  {{?RFC6749}}) establish workload identity and issue baseline scopes, but operators lack standardized mechanisms
  to dynamically tighten resource limits, narrow permitted operational scope, or hold high-risk actions for human
  approval mid-workflow when runtime risk increases.

- Incompatible, Asynchronous Intervention Semantics: When an agent loops, drifts, or delegates tasks across
  separate orchestrators, sandboxes, and sub-agents, halting the agent process does not guarantee that
  already-dispatched infrastructure operations stop. Supervisors lack interoperable protocols to pause, constrain,
  redirect, terminate, or roll back workflows — and to distinguish command receipt from confirmed execution effects
  and enforcement guarantees.

- Cross-Boundary Visibility and Enforcement Gaps: When autonomous workflows cross organizational or administrative
  trust boundaries, operators cannot rely on an external agent's self-reported state or directly control its internal
  runtime. At the same time, federated deployments lack standardized interfaces to delegate or constrain supervisory
  actions across independently administered domains.

Crossing a management or trust boundary in ICON operates under two distinct models:

1. Gateway Mediation for External or Unmanaged Agents: When an external entity runs an autonomous agent that interacts
   with local resources, the resource operator does not intervene in the remote agent's internal execution loop. Instead,
   ICON governs the interaction at local mediating gateways, tool endpoints, and infrastructure boundaries through
   independent observation, policy evaluation, rate limiting, and access revocation.

2. Delegated Supervision Across Federated Domains: Direct lifecycle intervention (such as pausing, narrowing scope, or
   terminating a workflow) across separate administrative domains is in scope only when an explicit trust relationship
   and delegated authorization exist between those domains.

Unilateral or unauthenticated intervention by an outside supervisor into an agent runtime operated by another
administrative entity is explicitly out of scope. All cross-domain supervisory requests rely on underlying workload
authentication and authorization mechanisms (such as WIMSE and OAuth 2.0 {{?RFC6749}}) to verify the supervisor's
identity and delegated scope before local enforcement occurs.

ICON does not assume that supervised autonomous agents are well-behaved, cooperative, or immune to compromise. Through
prompt injection, poisoned retrieval context, supply-chain tampering, or severe reasoning drift, an agent runtime may
become adversarial or non-cooperative—actively attempting to suppress telemetry, alter its local execution transcript,
or bypass inline SDK guardrails.

Accordingly, ICON separates guarantees that depend on agent runtime cooperation from hard operational guarantees
enforced independently of the agent:

- Degraded Internal Visibility: If an agent disables in-process instrumentation or manipulates its mutable runtime
  memory, internal Chain-of-Thought traces and self-reported status can no longer be trusted.

- Enforced Boundary Guarantees: Even when an agent runtime is completely non-cooperative, ICON preserves deterministic
  governance at mediating gateways, policy enforcement points, and managed infrastructure boundaries - specifically
  independent capture of tool and API invocations, external policy gating, credential revocation, concurrency rate
  limiting, out-of-band termination, and fail-closed isolation when mandatory supervisory telemetry or heartbeat
  channels are severed.

This document defines the problem statement for continuous agent behavioral observability, dynamic policy control,
and runtime intervention across managed operational environments, using network and cloud infrastructure operations
as primary motivating domains. It outlines the operational gaps and required system properties to characterize agent
trajectory records, enable continuous monitoring and evaluation, and support human-in-the-loop and human-on-the-loop
oversight. Where possible, any solution work will be built in a modular way using existing IETF protocols. No protocol
solution choices are made in this document; instead, functional requirements must first be agreed upon, followed by a
gap analysis of existing protocols.

To avoid duplication of effort across the IETF, ICON adopts a modular, layered scoping model. Specifically, ICON consumes
foundational capabilities defined by other IETF Working Groups and emerging initiatives—namely workload and agent identity
from WIMSE, authorization delegation via OAuth 2.0 {{?RFC6749}}, fine-grained authorization and access-control decisions
from external Policy Decision Points (PDPs) or established frameworks, tamper-evident cross-domain audit evidence from
AUDIT, agent-to-agent communication semantics from agentproto, and agent discovery from DAWN.

ICON will not define new authentication or authorization protocols, extend existing authorization protocols, or re-specify
these underlying mechanisms; instead, its standardization scope is strictly limited to the missing runtime observability,
supervision-plane control interface (consuming external authorization decisions, holding actions pending human approval,
and recording granular decision outcomes), and out-of-band intervention layers required to safely operate and govern
autonomous agents in managed environments.

Note that ICON defines general, domain-agnostic observability, control, and intervention mechanisms for autonomous agents
acting on infrastructure or service state for which an operator is accountable, with network and cloud/AI infrastructure
operations serving as the primary motivating and validating domains.

ICON is strictly scoped to supervising the operational behavior, delegated authority, and infrastructure-impacting actions
of autonomous software agents. It is not designed for, and must not be used as, a mechanism for pervasive monitoring,
behavioral profiling, or workplace surveillance of the human operators or end users interacting with those agents.

# Conventions and Definitions

{::boilerplate bcp14-tagged}

-  Autonomous Agent: An AI-driven software entity capable of accepting
    a declarative goal and executing non-deterministic tasks.

-  Agent Drift: Gradual performance degradation or misalignment of
    reasoning patterns over time in a production environment.

-  Cascading Failure: A scenario where a failure in one downstream
    agent propagates across multi-agent boundaries.

- Human to Agent Communication: The interaction between human users and Autonomous Agent designed to perform tasks, solve
    problems, or provide information. Unlike standard human-to-machine interaction where a human drives every step of a
    task, human-agent communication involves delegation, where the human provides a goal and the agent autonomously figures out
    how to achieve it.

- Observability: The visibility into an agent's internal state, decision-making logic, and workflow execution from its
   external telemetry outputs (e.g., logs, traces, metrics), enabling human   operators or monitoring systems to understand what
   the agent is doing and why it behaves in a specific manner.

- Intervention: A reactive, emergency action to intervene or take control of an agent with boundary violations, anomalies, failures,
                or risks, so as to block harmful decisions, disrupt hazards, malicious abuse, and promptly mitigate losses.

- Control: Establish a deterministic operational boundary for the agent before execution. By pre-defining the agent's behavior scopes,
           operational constraints, and security baselines, it fundamentally mitigates abnormal behaviors from agents.

- Evaluation: Using Trajectory Record to assess the performance and understand how an Agent solves problems, e.g., checking if the
          agent took the shortest sequence of actions or wasted resources on redundant tools or analyzing specific segments of the
          trajectory to see if the agent excels at information retrieval but struggles with mathematical synthesis.

- Human Oversight/Human on the Loop: The practice of delegating authority to autonomous agents with guardrail policies or constraints
          and keeping humans away from being actively involved in continuously monitoring of Autonomous agents and provide on demand
          intervention or control on the Autonomous Agents if needed. This practice prevent Humans suffering from alert fatigue if
          forced to watch every routine step. In the agent trajectory management, it ensures that Autonomous Agents do not go off
          the rails, violate safety protocols, or waste resources. It transforms a fully autonomous "black box" into a controllable
          and collaborative system.

- Human in the Loop: Human-in-the-Loop (HITL) requires explicit human approval before an agent can execute an action or the next action.

- Behavior: pattern of reasoning, decisions, and actions an Autonomous agent takes to achieve a specific goal such as reasoning sequence,
            the sequence and logic of execution paths.

- Trajectory Record: Keep track of Agent behavior and produce audit log or trace information to Capture the entire "flight path"
                     or reasoning sequence the agent followed to reach its conclusion using a structured Thought,Action,Observation
                     loop.

- Accountability: The legal, operational, and regulatory responsibility retained by human operators and their organizations for managed
          infrastructure and the outcomes of autonomous agent actions.

- Attribution: The verifiable binding of specific runtime decisions, tool invocations, and infrastructure changes to the responsible
          autonomous agent instance, its delegated authority scope, and the triggering workflow step.

- Management/Trust Boundary: The administrative, policy, and security demarcation separating independently governed agent runtimes,
          supervisory planes, or infrastructure domains. Across a management/trust boundary, an operator cannot assume implicit visibility
          or lifecycle control over external agents; supervision occurs either through independent observation and policy enforcement at
          local mediating gateways or through explicitly authorized, federated supervisory delegation.

- OpenTelemetry: also known as OTel, is a vendor-neutral open source Observability framework for instrumenting, generating, collecting,
  and exporting telemetry data such as traces, metrics, and logs ({{OpenTelemetry}}).

# Problem Space

Deploying autonomous agentic systems in managed production environments - such as telecom networks, data centers,
and operational technology systems—introduces fundamental operational challenges. Legacy management paradigms rely
on deterministic, rule-driven automation, creating a structural mismatch between machine-speed agent execution and
human-speed oversight. This gap appears in the following three distinct aspects.

## The Observability Aspect

### Limited Transparency in Planning, Reasoning, and Tools Execution

As agents increasingly execute complex operational tasks (e.g., service
provisioning, fault diagnosis), they frequently delegate critical planning
paths and execution decisions to the underlying Large Language Models (LLMs)
or sub-task agents. This delegation creates an optimization barrier:

* **Lack of Trajectory Transparency:** Operators cannot
 validate the safety or intent of an agent's planned mutations and trace how
 an agent’s internal Chain-of-Thought (CoT) reasoning maps directly to mutating
 network configuration diffs (e.g., CLI changes or Network configuration changes)
 before or after execution. This may lead to unexpected consequence on the
 infrastructure.

* **Ambiguity of Data Attribution and Memory Mutations:** There is no standardized
  mechanism to observe where context comes from or how shared knowledge stores are
  modified. Operators cannot verify which external knowledge base, version, or
  retrieval weight led an agent to make a high-risk operational decision, nor detect
  when an agent writes corrupted or poisoned state into persistent or cross-session
  memory stores (such as shared vector databases or context repositories).

* **Invisible Tool Parameter Bindings:** Input and output states of invoked tools,
   scripts, and APIs are encapsulated within proprietary agent execution loops,
   preventing real-time validation of parameter bindings and performance evaluation.

* **Disconnect Between Tool Execution Success and Service Outcomes:** Tool invocation
   traces only report whether a local script, CLI command, or API call returned a
   successful status code - not whether the operation actually achieved its intended
   network or service objective. Without correlating agent execution identifiers with
   existing network telemetry and assurance streams (such as YANG-Push, BMP, or IPFIX),
   supervisors cannot distinguish a successful API call from actual SLA/KPI recovery or
   unintended service degradation.

### Ambiguity of Runtime Attribution and Operational Accountability

While human operators and their organizations retain legal and operational accountability
for managed infrastructure, complex agent-to-agent, human-to-agent, and agent-to-tool
interactions scatter execution across coordinating sub-agents, foundational models, and
abstraction layers. Without standardized attribution records — alongside clear logs, traces,
and operational health metrics such as action execution latency and error rates — operators
cannot reliably trace a network failure, performance degradation, or policy violation back
to the specific agent instance, delegated authority scope, localized model decision, or
human approval step that triggered it. This ambiguity creates severe complications for
real-time containment, post-incident root-cause analysis, and regulatory compliance reporting.

Furthermore, when supervising third-party, unmanaged, or potentially compromised agents, operators
cannot rely on an agent's self-reported logs or mutable memory. A malfunctioning or subverted agent
may suppress local telemetry hooks or rewrite its own execution history, making independent capture
of action attribution and enforcement records at mediating gateways and infrastructure boundaries
mandatory.

### High-Velocity Telemetry Data Ingestion Inefficiency for Evaluation and Intervening

Agents are explicitly designed to operate with high degrees of autonomy, speed, and
scale. However, Operators currently lack the corresponding telemetry
mechanism and human-on-the-loop infrastructure required to observe, evaluate, and intercept
these systems at the same machine-speed pace.  Consequently, effective
real-time oversight becomes functionally impossible. Always relying on human
escalation paradigms is usually impractical due to the sheer volume and velocity
of the data points involved in active agent pipelines:

* **Asynchronous Tracking and Clock Drift:** Distributed environments lack an authoritative
 causal event-ordering model. This prevents Operators from cleanly aligning internal agent
 reasoning loops chronologically with external network  telemetry changes.

* **Telemetry Storms:** Intensive CoT reasoning logs and high-frequency tool invocation
 traces can lead to telemetry storms that overwhelm Agent Observability Data collectors, yet legacy pipelines
 lack adaptive backpressure or dynamic sampling mechanisms.

* **Security vs. accountability Trade-off:** Standard telemetry logging lacks context-aware, dynamic
 update. Operators are forced to choose between logging complete trajectories (risking
 the leakage of PII, credentials, or topology details) or omitting data (ruining post-incident
 accountability and cryptographic audit trails).

* **Data Minimization and Privacy-Preserving Attribution:** Capturing raw conversational prompts or full
  internal reasoning traces risks exposing end-user personally identifiable information (PII), operator
  identities, and sensitive network topology. Supervisory telemetry must decouple agent execution
  attribution (binding an action to a delegated workload identity and policy decision) from bulk
  surveillance of human interactions, capturing only the minimal operational metadata needed for
  safety evaluation and accountability.

* **Absence of Measurable Supervision Verification Criteria:** Operators lack standardized metrics and
 pass/fail acceptance criteria to empirically verify that observability, drift-detection, and intervention
 mechanisms perform reliably in production - such as measuring trajectory capture completeness, drift detection
 latency and precision, sensitive-data redaction accuracy, and bounded emergency intervention latency.

## The Control Aspect

### Inadequacy of Boundary Constraints and Risk Evaluation

Agent behavior cannot be reliably constrained using predefined, deterministic
rules or traditional static guardrails. Because agents rely on dynamic reasoning
patterns to achieve declarative goals, their exact execution trajectories remain
non-deterministic. This intrinsic variability bypasses legacy input/output filters
that fail to account for real-time contextual adaptation and makes operational
outcomes significantly less predictable during runtime execution, leading to
multi-step execution risks:

* **Implicit Impact Evaluation:** Autonomous Agents lack a standardized
   protocol to evaluate and classify the risk tier (e.g., Low, Medium, High, Critical)
   or estimate the potential blast radius (affected devices, link traffic, customer
   scope) of an action sequence before deploying in production network.

* **Automation Storms:** Autonomous reasoning can lead to high-velocity loops.
    Without standardized per-device, per-operator access control, or global
   concurrency access controls and rate limits, agents run the risk of losing control
   on the network elements.

* **Undefined Action Cancellation Semantics:** Existing control frameworks do not
     natively support state-aware cancellation transitions,leading to partial,
     configurations or applied configuration without monitoring.

* **Ungoverned Shared Memory Persistence:** While internal model weights and transient
    inference context remain internal to the agent runtime, persistent or shared memory
    stores (e.g., external vector databases or cross-session context repositories) are
    often accessed without policy enforcement or state-modification tracking - allowing
    a drifting or compromised agent to poison shared state across subsequent workflows
    and collaborating agents.


### Static Identity Management and Access Control

Modern network environments rely on established identity and access-control mechanisms - such as
OAuth 2.0 {{?RFC6749}}, WIMSE, and the NETCONF Access Control Model (NACM) {{?RFC8341}} - to
authenticate entities and evaluate resource permissions. However, these mechanisms were designed
around human operators or deterministic software processes, and when autonomous AI agents operate
across multi-step workflows, existing operational frameworks lack a standardized way to bind
runtime agent actions to external authorization decisions.

Specifically, current management interfaces treat access decisions as binary (permit or deny) at
the point of execution. They do not natively convey intermediate authorization states—such as
holding an agent's proposed network change for human-in-the-loop approval—nor do they preserve
the granular policy-check context across an agent's multi-step reasoning and tool-invocation
trajectory. Without a consistent supervision interface to consume and bind external authorization
outcomes to agent execution steps, deployments face four operational challenges:

- **Unenforced Role Separation at Runtime:** Even when distinct credentials and roles (Read-Only, Propose,
  Validate, Approve, Execute) exist in the external identity layer, agent frameworks lack a standardized
  way to consume and enforce credential-bound Separation of Duties across execution steps. As a result,
  a single agent may plan, validate, and execute network configuration changes end-to-end without
  pausing for supervisory or human approval.

- **Static Binding of Dynamic Context:** While external policy engines can evaluate dynamic attributes,
  management interfaces lack a mechanism to ingest updated authorization scopes or dynamically constrain
  an agent's runtime privileges when task context, sub-agent delegation chains, or risk scores change
  mid-workflow.

- **Concurrency and Authority Precedence Conflicts:** In federated multi-vendor topologies, multi-agent
  operations lack distributed resource locking and standardized authority-precedence consumption.
  When an action spans multiple network domains (e.g., routing vs. security), runtime environments
  lack a deterministic way to reconcile conflicting external policy outcomes or ensure a Human Operator
  or Supervisor Agent explicitly preempts a lower-level autonomous agent.

- **Control Unreachability and Evasion Vulnerability:** Existing management interfaces do not define a
  standardized fail-closed or fail-hold state when an agent loses connectivity to its supervision plane-
  whether due to network partitioning or an agent actively severing its monitoring channel. Without
  deterministic fail-closed enforcement at mediating gateways and policy enforcement points, an unmonitored
  agent can continue altering infrastructure state unconstrained.

### Fragmentation Across Heterogeneous Integration Layers

Agentic systems operating across mixed Operational Support Systems (OSS)
and Network Management domains must interact with a highly heterogeneous
mix of legacy systems, modern APIs, and third-party platforms. Establishing
consistent, operational and compliance boundaries across these disparate
integration layers is exceptionally complex as agents may routinely validate intent,
invoke actions or retrieve data through pathways, e.g. {{MCP}} and {{A2A}},
that were never designed with network management automation we used today.

**Absence of Federated Multi-Domain and Hierarchical Supervision:** Operators
frequently run autonomous agents inside independently administered domain controllers
(such as transport, core, and cloud/data-center domains) or across stacked supervisory
hierarchies. Existing management tools assume either isolated per-domain silos or a
single centralized controller - lacking standardized interfaces to coordinate cross-domain
supervision and policy precedence while allowing local domain controllers to retain
authoritative network context and deterministic fallback behavior during supervisory
disconnects.

### Multi-Vendor Dependency Risks

As Operators begin sourcing agentic control capabilities from diverse third-party
vendors, independent software providers, and hyperscalers, operational
accountability becomes externalized in ways that are difficult to technically
or contractually enforce. A typical production agent implementation features
highly fragmented dependency chains spanning completely separate vendor
ecosystems, including LLM/AI model providers, infrastructure hosts, core
agent frameworks, tool/API repositories, and interconnection fabrics.

## The Intervention Aspect

### Lack of Human Oversight Capabilities such as Rollback and Recover

When an autonomous agent deviates from expected boundaries (e.g., entering
infinite reasoning loops, suffering from reasoning drift, or getting stuck
in deadlocks), the current human oversight capabilities including runtime
intervention for execution interruption, deterministic transaction rollback
and Recovery, and human escalation remain highly immature and lack
interoperability:

* **Lack of Out-of-Band Kill Switches:** The legacy Frameworks lack an
   asynchronous, out-of-band communication interface that can force an
   uncooperative or frozen agent execution loop to immediately pause or
   stop, completely independent of its internal LLM responsiveness.

* **Information Loss During Escalation:** When an agent encounters an
   ambiguous state and needs to escalate a problem to a higher human
   authority, it lacks an interoperable protocol to encapsulate and
   pass its full reasoning provenance and context trail seamlessly.

* **Lack of Granularity Control in Recovery:** Operators lack standard
   mechanisms to trigger targeted rollbacks. They cannot choose
   whether to revert a single execution step (Workflow level),
   a distinct operation (Task level), or an entire multi-step
   execution (Context level).

* **Dangerous Infrastructure Overrides:** Operators must rely on
   primitive infrastructure-level actions (e.g., killing a process,
   revoking an API key, or suspending a service account). These
   actions wipe out the runtime memory, provide no out-of-band
   state preservation, and allow no selective pausing or soft
   redirection.

* **Agent Execution vs In-Flight Network Operation Mismatch:** Halting
   or pausing an agent's reasoning loop does not automatically terminate
   asynchronous or already-dispatched downstream operations (such as live
   network configuration commits or infrastructure mutations), nor does it
   distinguish whether underlying infrastructure operations remain in
   progress, partially completed, or require recovery. Furthermore, when
   direct configuration rollback is unsafe or impossible for non-reversible
   operations, existing mechanisms lack standardized support for triggering
   compensating workflows and verifying resulting network state.

* **Unmitigated Monitoring Evasion and Telemetry Severing:** A compromised
  or misbehaving agent may attempt to disable in-process instrumentation,
  suppress telemetry streams, or alter its own execution transcript to evade
  guardrails. Legacy supervision architectures fail to distinguish self-reported
  agent telemetry from independent boundary capture and lack deterministic
  fail-closed isolation when supervisory telemetry channels are severed.

Without human oversight capabilities, the existing network operation
can not ensure any disruptions or degradations are promptly addressed
which lead to harmful outcome for high risk network configuration
changes.

# Standardization Area

This section outlines key areas where standardization is required to support the design,
implementation, and operation of Agent Observability, Intervention and Control Architecture.
In the Agent Fabric Network,

- Two or multiple scenario specific Autonomous Agents such as network management agents can work together to support multi-scenario autonomy or close loop management.

- Two or more domain-specific autonomous agents operating within independently administered domain controllers can coordinate under federated, multi-level supervision
  - preserving local domain authority and network context without requiring a single centralized supervisory platform.

- Two or multiple scenario specific Autonomous Agents such as network management agents can work together to support collaboration between service layer and network layer.
the agent gateway can be used to collect metric, log, audit information from each Autonomous Agent.

The intent is to identify foundational areas that require align with network management technologies developed in IETF OPS Area as a key validation target and drive network
automation moving toward AI Driven Network Operation.

- Agent Observability, Intervention and Control Network Management Architecture: Developing or selecting a framework for enforcing boundaries,
  detecting, evaluating, interrupting, correcting, and recovering from agent behavior within operational and compliance boundaries;

- Agent Observability Data Model and Verification Metrics: Enabling operational system behavioral assessment through structured operational telemetry
  (trajectories, logs, metrics, traces) paired with measurable verification criteria and benchmarking methodologies (in coordination with BMWG)
  to validate capture completeness, drift detection accuracy, and bounded intervention latency; The data model must enforce data minimization - excluding
  raw end-user content and non-operational human activity by default - so that observability streams cannot be repurposed for pervasive monitoring of
  human users.

- Human and Agent Interaction protocol for Human Escalation/Intervention, Agent Intervention and Control. This protocol need to separate
  domain-agnostic supervisory state transitions (such as request receipt versus confirmed enforcement effect) from domain-specific actuation payloads


# Relationship and Scoping with Other IETF Efforts

Autonomous agent ecosystems span multiple functional layers, several of which are already being addressed by dedicated IETF Working Groups
and proposed efforts. Rather than developing a monolithic stack, ICON strictly scopes its standardization work to the missing runtime
governance layers while consuming external capabilities as foundational building blocks:

- Identity, Authentication, and Authorization (WIMSE, OAuth):
  ICON relies on existing identity and authorization mechanisms—such as the Workload Identity in Multi-System Environments (WIMSE)
  working group, OAuth 2.0 {{?RFC6749}} and MUST NOT define new authentication or authorization protocols or extend existing ones.
  Cryptographic agent identities and tokens are established via WIMSE and OAuth, while fine-grained access-control decisions originate
  from external Policy Decision Points (PDPs) or established management-plane access-control frameworks. ICON's scope is limited to
  consuming those external authorization decisions, enforcing runtime execution states (including holding actions pending human
  approval), and recording granular check outcomes for accountability.

- Audit Evidence and Provenance (AUDIT): ICON leverages the AUDIT architecture {{?I-D.kuehlewind-audit-architecture}} for cryptographic
  evidence collection, cross-domain correlation identifiers, and post-mortem verification of delegation chains. While AUDIT focuses on
  tamper-evident historical accountability, ICON standardizes the agent operational observability semantics and real-time evaluation hooks needed to
  detect drift and trigger proactive intervention before damage occurs.

- Communication Semantics (agentproto): ICON assumes underlying agent-to-agent and agent-to-tool message framing, transport, and interaction
  semantics are provided by protocols developed in agentproto (or existing transport frameworks such as MCP and A2A). ICON standardizes only
  the supervisory control plane—such as out-of-band pause, redirect, checkpoint, rollback, and human-escalation signaling—that operates
  alongside or preempts those communication channels.

- Agent Discovery (DAWN): ICON consumes capability advertisement, endpoint resolution, and metadata discovery mechanisms from Discovery of
  Autonomous Workload/Agent Networks (DAWN). ICON uses discovered capability profiles as baseline inputs for pre-execution control boundaries
  and does not define new discovery protocols.

By delegating identity, discovery, baseline messaging, and cryptographic audit logging to these respective groups, ICON narrows its
standardization scope exclusively to: (1) continuous behavioral observability and drift evaluation models, (2) dynamic runtime control boundaries
and risk-gating mechanisms, and (3) standardized, state-aware intervention and recovery protocols.

# Security Considerations

The security considerations applicable to Network Digital Twin and Agentic AI based Architecture for AI driven Network Operations
{{?I-D.wmz-nmrg-agent-ndt-arch}} are also applicable to this document. Exposing runtime observability streams and out-of-band
intervention interfaces across management and trust boundaries introduces significant security risks if supervisory channels
are compromised or improperly scoped:

- Unauthorized Preemption and Denial of Service: Because intervention primitives can pause, constrain, or terminate active
  operational workflows, an unauthenticated or over-privileged caller could abuse the supervisory interface to disrupt critical
  infrastructure operations. All supervisory control channels MUST authenticate callers and verify explicit authorization (using
  underlying mechanisms such as WIMSE and OAuth 2.0 {{?RFC6749}}) before accepting or executing intervention commands.

- Confused-Deputy and Cross-Domain Escalation: In multi-agent and federated deployments, an upstream supervisor or delegating
  agent may attempt to trigger actions beyond its own delegated authority. Local domain enforcement planes MUST validate that the
  requesting supervisor's identity and delegated scope cover both the target agent instance and the specific resource domain,
  rejecting unilateral or out-of-scope cross-boundary intervention requests.

- Replay and Message Integrity: Supervisory state transitions, human-approval verdicts, and out-of-band kill or rollback commands
  MUST be integrity-protected and bound to unique workflow, step, and freshness identifiers to prevent replay or tampering in
   transit.

- Telemetry Confidentiality vs. Audit Integrity: Trajectory records and supervisory logs frequently contain sensitive operational
  topology, credentials, or personally identifiable information (PII). Implementations MUST support policy-driven redaction at
  collection boundaries while preserving cryptographic provenance and tamper-evident audit records (in coordination with AUDIT
  {{?I-D.kuehlewind-audit-architecture}}) so that supervised agents cannot alter or forge their own execution history.

- Resilience Against Non-Cooperative or Compromised Agents (Evasion and Monitoring Tampering): Compromised or rogue agents (e.g.,
  via prompt injection or supply-chain tampering) may actively attempt to forge reasoning traces, alter local transcripts, or
  suppress in-process telemetry. Accordingly, internal agent self-reporting MUST NOT be treated as authoritative for compliance
  or safety enforcement. Critical safety boundaries, tool-call mediation, token/capability revocation, and audit record capture
  MUST be enforced externally at mediating gateways and independent enforcement planes. Furthermore, severing or tampering with
  supervisory telemetry channels MUST trigger deterministic fail-closed isolation (such as suspending tool access or revoking
  credentials) rather than allowing unmonitored execution to continue.

- Hardening the Supervisory Control Channel (Hijacking, Preemption, and Availability): Because intervention interfaces can pause,
  redirect, or terminate active operational workflows, the supervisory channel itself is a high-value target for attackers seeking
  to hijack agent execution or cause Denial of Service (DoS) during critical operations. All supervisory channels MUST enforce
  mutual authentication, transport confidentiality and integrity, and strict least-privilege authorization scoping (using underlying
  mechanisms such as WIMSE and OAuth 2.0 {{?RFC6749}})—explicitly separating read-only observability access from high-privilege
  preemption or termination authority—alongside rate limiting and availability protections against control-plane DoS.

- Preventing Pervasive Monitoring and Human Surveillance: Continuous observability and gateway mediation introduce the risk of
  repurposing supervisory interfaces to surveil human operators or end users, which constitutes an attack under {{?RFC7258}}.
  To mitigate this risk, ICON architectures MUST adhere to data minimization and purpose limitation: (1) supervisory telemetry
  MUST scope collection to agent execution states, delegated workload identities, and infrastructure-mutating tool invocations
  rather than continuous capture of human user prompts or personal behavior; (2) human-in-the-loop approval records MUST record
  only the minimal authorization outcome and role/identity binding required for operational accountability; and (3) observability
  streams MUST enforce role-based access controls and edge redaction so that operational safety monitoring cannot be expanded
  into general user surveillance.

# IANA Considerations

This document has no IANA actions.

# Acknowledgments
{:numbered="false"}

The authors of this document would also like to thank Benoit Claise, Daniele Ceccarelli for review and comments.

--- back

# Solution Space for Autonomous Agent Observability, Intervention and Control

## OpenTelemetry for Agent Observability and Drift Tracking

Modern agents orchestrate complex workflows: reasoning chains, tool execution, knowledge
retrieval, multi-agent collaboration. When things go wrong, or right, you need to understand
exactly what happened. Traditional network monitoring such as gRPC, SNMP, YANG Push, IPFIX
can't capture reasoning processes or decision context. OpenTelemetry {{OpenTelemetry}} addresses
this by utilizing unified GenAI and Agent Semantic Conventions to standardize how metrics, logs,
and distributed traces are captured across multi-agent system.

Implementing OpenTelemetry for Autonomous Agents focuses heavily on distributed tracing and Context
Monitoring to how an agent processes information, arrives at decisions, and executes tasks
to establish baselines and identify drift early as follows:

- Distributed Tracing (Spans): The agent as a whole run acts as the root span. Every individual
  reasoning loop, agent delegation, LLM invocation, and tool/API execution is mapped as a child span.
  This layout instantly reveals where latencies, bottlenecks, or errors occur.

- GenAI Semantic Conventions: Standardized metadata tags provide explicit context. Spans automatically
  record critical variables across four critical domains: System Context, Token Economics, Vector Retrieval,
  and Agent Reasoning,like gen_ai.request.model, gen_ai.usage.input_tokens, and gen_ai.usage.output_tokens.

- Protocol, Decision and System Events: When opted-in, Opentelemetry logs every agent actions, every decision,
  every protocol communication between agents or between agent and tools. This visibility allows engineers to
  review the exact context that caused an agent to exhibit non-deterministic behavior or get stuck in an infinite
  loop.

## Context-Aware AI Guardrails and Validation

These are most mature, and most operationally familiar AI control mechanism in production today. AI Guardrail
approaches currently realized in the industry operate at defined transition points in the agent pipeline, primarily
prompt filtering at the LLM input boundary, response validation at the LLM output boundary, and access control
restrictions on tool invocation boundary. Currently, AI Guardrails are checks that run alongside your agents to catch
bad input or bad output — without necessarily involving your selected large language model(expensive or cheap).
For example, imagine you have an Autonomous Agent that uses network active
and reactive assurance component to identify and resolve network issues, ensuring that any
disruption or degradations are promptly addressed. You wouldn't expect operational anomalies
or performannce drifts produce harmful results, leading to high risk network operation failure.
if the guardrail detects such operational anomalies, it can immediately raise an error and
prevent harmful results of high risk network operators.

AI Guardrail are realized through 4 different mechanisms:

- Rule based filters: Apply pattern matching, keyword blocking, regular expressions, and deterministic logic to
  prompts, context retrieval and completions.

- LLM based safety classifiers: Use a secondary language model to evaluate the primary model's output for safety
  policy compliance before it is returned.

- Agent framework based guardrail libraries: Provide structured policy specification languages (e.g. NeMo Guardrails)
  that allow developers to express policy rules in a higher-level format, with the framework handling enforcement
  logic.

- Prompt engineering constraints: shape model behavior by instruction rather than by interception.

AI Guardrails enforce policy constraints at boundaries to prevent non-deterministic or harmful network operations.
Take Multi-Step & Hybrid Defense as an example, AI Guardrail Combines rule-based filters, LLM safety classifiers,
and frameworks like NeMo Guardrails to evaluate multi-agent alignment across pipelines.

## Agent Drift Detection

Agent drift refers to the gradual degradation in an agent's performance and alignment with intended behavior over time
in production environments. It exists in many forms depending on the aspect of the system affected. For example, goal
drift occurs when the quality of goal execution deviates from expectations, context drift when the relevance or
accuracy of the working context deteriorates; reasoning drift when there is a decline in the agent's planning and
decision-making capability, and collaboration drift when the effectiveness of interactions with tools, external APIs,
or other agents degrades.

Agent drift is a well-recognized problem in academic research and agent frameworks. However, there is no universally
applicable control mechanism that addresses all scenarios in practice. A key reason for this is the
strong dependence on domain-specific expertise and observability mechanisms to detect, diagnose, and mitigate drift
effectively. Many of these also may require fine-tuning the base model with revised data sets. So a runtime control of
drift needs to be addressed in a case-by-case basis. Some of the practices followed for addressing the Agent drift are
as follows

- Goal drift is observed by statistical evaluation of production tasks against the evaluation tasks. The mitigation
  may involve fine-tuning the model with revised task lists and associated agent performance.

- Context drift is detected by monitoring the retrieved context, retrieval parameters/metrics and mitigated through
  context refresh, context window management and memory management.

- Reasoning drift is detected through metrics such as relevance, success rate, tool selection/usage, LLM-as-a-judge
  and it is mitigated through fine-tuning of models, optimizing the prompts/prompt engineering

- Collaboration drift is typically detected through interaction success rates across agent interactions and mitigated
  by fixing the issues with tool/API/agent interactions.

## Quality Gates for Human Oversight & Stage Transitions

Quality gates are checkpoints that evaluate whether an operation should proceed or not, or should be conditionally
allowed.

Specifically, Quality Gates evaluate work products across two complementary dimensions: performance evaluation
(assessing goal progress, resource efficiency, and behavioral drift to inform adaptive throttling or policy
adjustments) and failure and safety evaluation (detecting policy breaches, invariant violations, or cascading
faults that require immediate execution holds or human escalation).

Unlike Guardrails which enforce policy constraints at defined boundaries of Agent implementation, Quality
Gates assess whether the work product of one stage meets a defined quality standard before permitting progression to
the next. The concept is borrowed from DevOps practice i.e. quality gates in CI/CD pipelines that prevent code from
advancing through build, test, and deployment stages unless it meets defined quality criteria. While guardrails determine
crossing points i.e. what enters and exits defined zones, quality gates determine progression points - whether work of
sufficient quality advances to the next stage.

Quality gates are the ideal mechanism to involve humans for agent tasks
execution quality assessment, i.e., at stage transitions where the accumulated work product of a whole reasoning
stage is ready for assessment where the human is presented with a complete plan, a complete risk assessment, and a
specific decision to make.

Currently none of the available agent frameworks have a named capability called quality gate. However, some of the
existing functionality can be leveraged for realizing this. For example LangGraph has concept of conditional edges that
enable dynamic, non-linear workflows which allows routing execution to different nodes based on a state-evaluating
function or if-else statements. Similarly, Google ADK (Agent Development Kit) provides callback that can be invoked
before or after tool use and implement quality gate logic. So most of the techniques that exist today are agent
framework specific.


### Existing Intervention Approaches for Human and Agent Interaction

Modern network agents orchestrate complex workflows that occasionally run into infinite reasoning loops, reasoning drifts,
or operational deadlocks. When boundaries are violated or an agent begins to misbehave, operators require a clear mechanism
to step in and pause, correct, or safely redirect the agent. Traditional infrastructure-level overrides (such as process
kills or API credential revocations) cannot gracefully manage context state, leaving network configurations partially applied.
Existing intervention mechanisms address this by establishing structured Human-in-the-Loop (HITL) communication models to
bridge the gap between autonomous task execution and external human oversight.

Implementing intervention approaches for Autonomous Agents focuses heavily on task suspension, state-aware recovery, and runtime
command injection to intercept failures early through the following mechanisms:

- Infrastructure-Level Controls (Repurposed): The most immediate, though primitive, intervention approach borrows
  standard IT infrastructure management actions. Operators forcefully apply process termination, API key revocation,
  or service account suspension to stop an agent. While highly effective at freezing uncooperative pipelines, these
  brute-force approaches wipe out the agent’s runtime memory and provide no mechanism for graceful recovery or
  selective sub-task modification.

- Framework-Specific Interaction Primitives: Modern orchestration frameworks provide embedded, code-level capabilities
  to pause and resume agent execution streams. For example, frameworks like LangGraph utilize native checkpointing states
  to let an agent pause its reasoning cycle, seek guidance or explicit input from a human, and subsequently proceed based
  on that human injection. Similarly, tools like CrewAI allow developers to define hard limits on loop iterations to
  prevent agents from spiraling into resource-wasting loops.

- External Kill-Switch Toolkits: Emerging control architectures, such as the Microsoft Agent Control Toolkit, introduce
  decoupled frameworks to monitor and forcefully halt an agent's execution externally when explicit trust, risk, or
  compliance boundaries are broken. However, these toolkit-driven intervention signals remain tightly bound to their
  native vendor platforms and lack proven interoperability when managing heterogeneous multi-vendor agent topologies
  across a production network.

## Existing Identity & Access Management Approaches

Modern network agents operate with high degrees of dynamic autonomy, executing complex cross-domain workflows that
alter live network states based on evolving context. Traditional Identity and Access Management (IAM) frameworks
cannot securely map to these systems on their own, as they assume deterministic software processes or static human
identities with pre-provisioned metadata. Existing identity and authorization mechanisms address these challenges
at the identity and policy-decision layers through sandboxed runtime environments, short-lived tokens, and
behavior-driven trust tracking:

- Sandboxed Environment Isolation: A prominent approach to managing agent risk is isolating the agent's runtime
  execution loop into secure sandboxes. Operators run the agent in a restricted environment so that it cannot
  cross structural trust boundaries or compromise critical infrastructure, even if the underlying model is actively
  manipulated.

- Static Privilege Control & Short-Lived Tokens: Baseline deployments apply least-privilege principles using standard
  IAM constructs such as workload identities (e.g., WIMSE), service accounts, and OAuth 2.0 {{?RFC6749}} scopes. To
  counter credential leakage risks, systems utilize short-lived, limited-access JSON Web Tokens (JWTs) with narrow
  scopes and rapid expirations, restricting tool access to a compressed temporal window.

- Context-Aware and Dynamic Trust Level Assignment: Advanced policy engines move past static configurations by computing
  dynamic, behavior-driven trust scores in real time. Rather than treating an agent as permanently trusted, external
  Policy Decision Points (PDPs) dynamically track operational compliance and lower trust scores upon policy violations,
  narrowing active permission profiles accordingly.

Rather than embedding custom authentication or access-control logic inside the agent framework, Advanced emerging mechanisms
relies on these external mechanisms to establish workload identity and evaluate policy. In operational deployments, an AI
agent proposing a network action invokes an external authorization layer (such as an enterprise PDP) using its WIMSE or
OAuth credentials, and the supervision plane consumes the resulting decision.

When the external authorization layer determines that a high-impact action requires human oversight, it returns an explicit
deferral outcome ("held for human decision") rather than a hard denial. The ICON supervision plane pauses execution, routes
the proposed action and its supporting context to an authorized human operator, and records both the individual authorization
checks and the subsequent human decision so that any resulting network change can be traced back to its exact approval chain.


# Gap Analysis of the Current Approaches

## Gap in OpenTelemetry for Agent Observability

While OpenTelemetry (OTel) is the industry standard for collecting traces, metrics, and logs, it has critical limitations when
applied to Autonomous Agent observability.

- Continuous Monitoring and Outcome Correlation: OpenTelemetry operates as a passive application-tracing plane rather than a
  network-aware evaluation engine. It records that an agent invoked a tool and received a successful response, but lacks native
  correlation with underlying network state and service-level telemetry (such as YANG-Push, BMP, or IPFIX) to verify whether the
  action restored service health or degraded SLAs/KPIs.

- Lack Evaluation Metrics: Furthermore, OpenTelemetry only captures the execution process, not objectives, constraints to drive
  the agent to perform a task. It lacks native support for observing metrics such as internal confidence levels associated with
  an agent's reasoning logic.

- Human on the Loop Support: OpenTelemetry originated in cloud-native microservice architectures, its tracing lifecycle
  cannot represent asynchronous Human-in-the-Loop (HITL) workflows. Consequently, it provides no mechanism to signal
  within a trace that a specific step constitutes a high-risk action, has been suspended, and is currently awaiting
  human approval.

- Attribution and Accountability Support: Without structured trajectory and delegation records, operators cannot trace
  whether a change was triggered by a specific autonomous agent instance under delegated authority or directly by a human operator.

## Gap in AI Guardrails

There are many areas where guardrails cannot provide adequate control based on the current capabilities.

- Action focus: The majority of the guardrails focus on the text boundary whereas in agentic system the critical
  boundary is the action execution, i.e. the point where a tool call, API invocation, or database write reaches a
  live system.

- Multistep execution: Guardrails are typically applied at single-turn boundaries, i.e. they evaluate one input
  or one output at a time. Currently, there is no well-defined mechanism for evaluating the control implications
  of action sequences, or how a series of individually valid steps may collectively lead to unintended or non-compliant
  outcomes. This gap highlights the need for sequence-aware control and intervention mechanisms that can evaluate intent,
  track execution context across steps, and assess cumulative impact.

- Indirect instruction susceptibility: Agents are susceptible to security attacks, particularly those that exploit how
  context is constructed and consumed during execution. One prominent class of such attacks is prompt injection, which
  takes advantage of a key limitation in current guardrail architectures - i.e. the assumption that malicious or unauthorized
  instructions will appear only at the user input boundary. In reality, agentic systems ingest information from multiple
  sources, and instructions can be introduced indirectly through retrieved documents (RAG), tool outputs, system messages,
  or intermediate reasoning steps. Addressing this limitation requires a shift from boundary-focused guardrails to
  context-aware intervention and control mechanisms.

- Heavy human dependency:  Many guardrail implementations rely on human review for edge cases or escalations, which does not
  scale in high-speed or high-volume environments. Also, there is a fine balance required between flexibility of agent execution
  and reasoning, with the boundary of execution which is subjective.

## Gap in Agent Drift Analysis

Agent drift is hard to detect as it seldom produce a failure event, only the effect of the drift can be observed through
continuous monitoring. Current drift management techniques are retrospective and does not intercept the degraded agent
behavior as it occurs or does not automatically adjust agent policy in response to detected drift, and does not coordinate
drift signals with runtime intervention mechanisms. Agent drift management has similarities to Anomaly management. So a
potential direction is to leverage some of the techniques used in Anomaly management applied to Agents.

## Gap in Quality gates

Three limitations characterize current implementation of quality gate.

- Implementation dependency on framework primitives. Quality gate behavior is entirely developer-constructed from
  framework-specific primitives. There is no standard quality gate interface, no standard evaluation schema, no standard
  routing decision vocabulary, and no standard AUDIT record format. A quality gate implemented in LangGraph is architecturally
  incompatible with one implemented in CrewAI or AutoGen. They cannot be governed, observed, or audited through common
  infrastructure.

- Absence of external observability: Quality gate evaluations remain internal to the agent workflow. No current framework
  exposes standardized observable events showing which evaluation dimension was assessed (performance drift vs. failure/safety
  violation), what criteria or score applied, or why a specific routing or hold decision occurred.

- No central intervention and control. Quality gate outcomes particularly human review and/or rejection decisions
  are not connected to a central control infrastructure. A gate that routes to human review pauses execution within the agent
  framework, but that pause is not expressed as a standardized intervention signal that a central control authority can monitor,
  escalate, or resolve. The gate operates in isolation from the broader management and control stack.

## Gap in the existing Intervention Approaches

As highlighted above intervention mechanisms exist in primitive and framework-specific forms. They have the following limitations.

- Absence of a standardized external interface that allows an authorized authority outside the framework or outside the
  agent application to signal intervention and receive a guaranteed response

- Current practice of intervention (leveraging infrastructure level interventions) is largely binary: either the agent runs or it
  does not. It lacks mechanisms that are flexible and applied across spectrum of scenarios - soft redirect, scope restriction,
  checkpoint, task suspension, rollback, hard termination

- State Preservation and Downstream Operation Separation: Current intervention tools stop an agent without preserving its execution
  state for recovery or distinguishing the agent's halted state from in-flight network changes - offering no standard way to trigger
  compensating workflows when direct rollback is unsafe or impossible.

- Current intervention mechanism requires either a human decision or a pre-coded condition to trigger it. There is no mechanism
  that continuously monitors agent behavior against control policies and automatically triggers a proportionate intervention
  response when a deviation is detected

- Existing intervention mechanisms operate on enforcement components with different lifecycles and enforcement capabilities. An
  intervention successfully applied to one component may not affect related execution activities managed by other components.
  Without consistent semantics for intervention scope and enforcement outcomes, independent supervisory systems cannot reliably
  determine whether the intended intervention has been fully or partially enforced across heterogeneous implementations.

## Gap in the existing Identity and Access Management Approaches

Existing IETF protocols provide mature foundations for workload authentication (WIMSE), authorization delegation (OAuth 2.0 {{?RFC6749}}).
Accordingly, the gap addressed by ICON is not the absence of authentication or authorization protocols.
Rather, the gap lies in the lack of a standardized supervision-plane interface that integrates these external authorization systems with
autonomous agent execution lifecycles. Specifically, existing mechanisms do not standardize:

- How an agent supervision plane consumes external authorization outcomes—including a distinct state for actions held pending a human decision—and enforces execution pauses or dynamic scope downgrades.

- How granular authorization check results, policy references, and human approval outcomes are bound to the agent's execution record to support deterministic reverse tracing from a network change to its authorizing entities.


## Gap in Open-Source Tooling, Control Semantics, and Self-Managed Harnesses

Open-source projects and adjacent protocols each cover one slice of agent operation, but none provide an interoperable, cross-vendor supervisory control interface spanning observation, enforcement, and outcome confirmation. In-band guardrail servers such as Agent Control {{AgentControl}} wrap model or tool calls through an SDK decorator to evaluate inputs and outputs against pluggable rules (for example, prompt injection or PII checks), leaving out-of-band preemption of unresponsive agents and standardized intervention receipts outside their contract. Likewise, the Agent-to-Human (A2H) protocol {{A2H}} standardizes multi-channel approval messaging (such as AUTHORIZE and ESCALATE intents) for reaching a human reviewer, rather than supervisor-initiated pause, constraint, or termination semantics on an independent enforcement plane. Cooperative transport protocols ({{MCP}}, {{A2A}}, and agentproto) carry agent-to-tool and agent-to-agent tasks rather than preemptive external supervision, while identity and policy engines (WIMSE, OAuth 2.0 {{?RFC6749}}, NACM {{?RFC8341}}, OPA, and Cedar) supply credentials or allow/deny verdicts that ICON consumes rather than replacing.

Recent self-managed harness designs such as Freehand {{Freehand}} further sharpen the record-integrity gap by allowing capable agents to manage their own shell, memory, and transcript. When the supervised agent can edit its own transcript, working memory and operational record collapse into the same artifact, preventing an external reviewer from distinguishing routine context compaction from altered evidence. Similarly, across heterogeneous domains (data center, mobile, or operational technology), bare command labels such as "pause" or "stop" lack shared meaning unless domain-agnostic supervisory state transitions (request accepted versus applied, plus partial, failed, or unknown outcomes) are separated from domain-specific actuation payloads. The table below summarizes these gaps across the four capabilities motivating ICON:

| Ecosystem / Class | Role Relative to ICON | Independent (Non-Agent-Editable) Record | Receipt-vs-Effect Confirmation | Cross-Vendor Intervention Semantics | Async / Non-Real-Time Enforcement |
| :--- | :--- | :---: | :---: | :---: | :---: |
| OpenTelemetry {{OpenTelemetry}} / AAIF | Reused telemetry substrate | Partial (depends on external collector) | No | No | N/A (passive) |
| MCP {{MCP}} / A2A {{A2A}} / agentproto | Underlying task transport | No | Partial (task status only) | No (cooperative) | Partial |
| Agent Control {{AgentControl}} | In-band SDK guardrail layer | Partial (server logs wrapped calls) | No | No (wrapper/rule API) | No (inline call check) |
| A2H {{A2H}} | Human approval channel | Partial (approval log only) | Partial (intent status only) | No (no enforcement plane) | Yes (human async) |
| WIMSE / OAuth / NACM / OPA / Cedar | Consumed identity & PDP | Partial (PDP decision logs) | No | No (point-in-time verdict) | N/A (decision only) |
| Self-managed harnesses {{Freehand}} | Supervised runtime class | No (agent-editable transcript) | No | No | No |
| ICON Target Scope | Supervisory & enforcement seam | Required (out-of-band) | Required | Required (domain-agnostic) | Required (bounded async) |
{: #tab-oss-gap title="Summary of Gaps Across Existing Ecosystems Relative to ICON"}
