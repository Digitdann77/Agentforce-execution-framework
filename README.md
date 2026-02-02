# Agentforce Execution Framework (S.P.E.)
## Specification · Planning · Execution

A guided, production-ready framework for building Salesforce Agentforce agents with supporting Flows and optional Data Cloud documentation.

This framework is:
- One repo per Agentforce project
- Markdown-first
- Guided, not rigid
- Designed for manual or AI-assisted execution (Claude Code friendly)
- Self-annealing: it improves through real project usage

---

## How This Framework Works

### The S.P.E. Architecture

Every Agentforce solution follows a three-layer model:

| Layer | Purpose | Agentforce Equivalent |
|-----|--------|----------------------|
| Specification | Intent, boundaries, rules | Agent instructions, templates |
| Planning | Decision routing | Agentforce Builder topics |
| Execution | Deterministic logic | Flows, Apex, Salesforce automation |

This framework focuses on **Specification**, which drives Planning and Execution.

---

## The 5-Phase Execution Cycle

| Phase | Focus | Primary Outputs |
|----|----|----|
| 1. Design | Requirements & org understanding | PROJECT, REQUIREMENTS, ORG-ANALYSIS |
| 2. Build | Agent + automation | Agents, Topics, Actions, Flows |
| 3. Test | Verification | Test results, fixes |
| 4. Deploy | Production rollout | Deployment confirmation |
| 5. Observe | Monitoring & iteration | Improvements, learnings |

Phases are **sequential**. Do not skip ahead.

---

## Phase 1 — Design (Specification)

### Goal
Fully understand the business problem, constraints, and success criteria **before building anything**.

### Required Documents

#### PROJECT.md
- Project name
- Client / Org
- Business objective
- Agent purpose
- In-scope / out-of-scope
- Success criteria

#### REQUIREMENTS.md
- Functional requirements
- Non-functional requirements (security, performance)
- Escalation rules
- Guardrails (what the agent must not do)

#### ORG-ANALYSIS.md
- Org type (Sandbox / Dev / Production)
- Existing automation (Flows, Apex, triggers)
- Constraints and limits

### Exit Criteria
All three documents are completed and reviewed.
No build work starts until this is done.

---

## Phase 2 — Build (Planning → Execution)

### Goal
Implement the agent exactly as specified.

### Agent Definition (Template)

**Agent Name**  
**Primary Use Case**  

**Topics**
- Topic name → intent → action

**Guardrails**
- Explicit boundaries
- Disallowed actions

**Escalation Rules**
- When to hand off to human or system

### Flow Design (Template)

**Flow Name**  
**Trigger**  
**Inputs**  
**Logic Summary**  
**Outputs**  
**Error Handling**

### Apex Usage Rules
Apex is allowed only when:
- Flow cannot meet the requirement
- External API integration is required
- Performance limits demand it

Every Apex class must have:
- Clear justification
- Documentation
- Test coverage

---

## Phase 3 — Test (Verification)

### Goal
Confirm the agent behaves correctly and safely.

### Agent Testing
- Topic routing accuracy
- Permission enforcement
- Escalation behavior

### Flow Testing
- Happy path
- Failure path
- Edge cases

### Documentation
All results are recorded in **VERIFICATION.md**.

---

## Phase 4 — Deploy

### Goal
Release the agent to the target org safely.

### Deployment Checklist
- Correct org targeted
- Permissions assigned
- Flows active
- Agent validated post-deploy

### Salesforce CLI Reference
```bash
# Authenticate (assumed already done)
sf org login web --alias target-org

# Deploy metadata
sf project deploy start --target-org target-org

# Retrieve metadata
sf project retrieve start --target-org target-org

# Run tests
sf apex run test --target-org target-org

Phase 5 — Observe (Self-Annealing)
Goal

Learn from production usage and improve the framework.

What to Capture

What slowed you down?

What was unclear?

What repeated across projects?

Where Flow fell short?

Where Apex was unavoidable?

Improvement Log (IMPROVEMENTS.md)

For every issue:

Describe the friction

Propose a framework improvement

Apply it if valuable

Decision Tracking

All architectural decisions are logged in DECISIONS.md with:

Date

Decision

Reason

This prevents re-learning the same lessons.

Using This Framework with Claude Code
Recommended Prompt

You are assisting with a Salesforce Agentforce project using this framework.
Always follow the current phase.
Do not invent Agentforce concepts.
Prefer Flow over Apex unless justified.
Log decisions and improvements as we go.

Claude should:

Read the Design docs first

Follow phases sequentially

Call out gaps or ambiguity

Suggest framework improvements when friction appears

Self-Annealing Rules (Critical)

This framework improves only if you:

Use it on real Agentforce projects

Log friction honestly

Promote good patterns into templates

Delete what you don’t use

Commit changes after each project

Over time, this becomes:

Your Agentforce playbook

Your execution memory

Your consulting edge

Final Principle

Specification before automation.
Clarity before speed.
Learning before scaling.

agentforce-execution-framework/
├── directives/                 # WHAT to build
│   ├── README.md
│   ├── service-agent-directive.md
│   ├── sales-agent-directive.md
│   └── sdr-agent-directive.md
│
├── execution/                  # HOW to build it
│   ├── README.md
│   ├── salesforce-cli-commands.md
│   ├── apex-patterns.md
│   └── flow-patterns.md
│
├── templates/                  # Reusable templates
│   ├── PROJECT.md.template
│   ├── REQUIREMENTS.md.template
│   └── agentSpec.yaml.template
│
├── .planning/                  # Phase guides
│   ├── 01-design/
│   ├── 02-build/
│   ├── 03-test/
│   ├── 04-deploy/
│   └── 05-observe/
│
├── CLAUDE.md                   # System prompt for Claude
├── .gitignore
├── LICENSE
├── CHANGELOG.md
└── README.md

# Service Agent Build Directive

## Goal
Build a production-ready Agentforce Service Agent that handles common support inquiries using knowledge articles and escalates complex issues to human agents.

## Inputs
- **Client Org:** Sandbox org URL and credentials
- **Knowledge Base:** Existing Salesforce Knowledge articles
- **Escalation Rules:** When to transfer to human agent
- **Success Metrics:** Resolution rate, transfer rate, customer satisfaction

## Tools/Execution Steps
Use the following execution patterns:

1. **Org Authorization**
   - execution/salesforce-cli-commands.md → "Authorize Org" section
   
2. **Agent Creation**
   - execution/apex-patterns.md → "Invocable Apex Action" pattern
   - execution/flow-patterns.md → "Record-Triggered Flow" pattern

3. **Knowledge Integration**
   - Set up Agentforce Data Library
   - Configure retrievers for knowledge articles
   - Ground prompt templates with RAG

## Outputs
- Configured Service Agent in Agentforce Builder
- 3-5 topics with classifications and instructions
- 2-3 agent actions (Flows + Prompt Templates)
- Test results from Conversation Preview
- Deployment to Experience Cloud site

## Edge Cases
- **No Knowledge Articles:** Create sample articles first
- **Multi-language Support:** Configure language detection
- **Complex Escalation Logic:** Build decision flow separately

## Definition of Done
- [ ] Agent responds to 5 test queries correctly
- [ ] Escalation triggers at appropriate times
- [ ] Knowledge grounding returns relevant articles
- [ ] Human handoff works smoothly
- [ ] Client approves agent behavior

## Notes
- Agentforce Data Library setup takes 10-30 minutes
- Test thoroughly before deploying to production
This is how senior Agentforce engineers work.

# Salesforce CLI Commands - Execution Reference

## Authorize Org

### Production/Sandbox
```bash
sf org login web --alias client-name --set-default
```

### Scratch Org
```bash
sf org create scratch --definition-file config/project-scratch-def.json \
  --alias scratch-org \
  --set-default
```

## Retrieve Metadata

### Retrieve All
```bash
sf project retrieve start --target-org client-name
```

### Retrieve Specific Components
```bash
sf project retrieve start \
  --metadata ApexClass,Flow,CustomObject \
  --target-org client-name
```

## Deploy to Org

### Deploy All
```bash
sf project deploy start --target-org client-name
```

### Deploy Specific Components
```bash
sf project deploy start \
  --source-dir force-app/main/default/classes \
  --target-org client-name
```

## Generate Agent Spec
```bash
sf agent generate agent-spec --target-org client-name
```

## Error Handling
If authorization fails:
1. Check org credentials
2. Verify IP restrictions
3. Try `sf org login web --alias client-name` again
```

---

## **🔥 YOUR REPO SHOULD HAVE:**

### **Option A: Full DO/DOE Structure (Recommended)**

**Why:** Gives Claude Code context on HOW to build systematically

**Add these folders:**
```
directives/          # SOPs for building agents
execution/           # CLI commands, Apex patterns, Flow patterns
CLAUDE.md           # System prompt for orchestration
```

**Claude can then:**
1. Read `directives/service-agent-directive.md`
2. Execute steps from `execution/salesforce-cli-commands.md`
3. Follow orchestration logic from `CLAUDE.md`
4. Build the agent systematically

---

### **Option B: Hybrid (Templates + Guides)**

**Why:** Simpler, ships faster, less to maintain

**Keep current structure:**
```
templates/          # Empty doc templates
.planning/          # Phase-by-phase guides
docs/               # Reference documentation
```

**Add later when you have 5+ clients:**
```
directives/         # Client-specific build SOPs
execution/          # Reusable execution patterns


