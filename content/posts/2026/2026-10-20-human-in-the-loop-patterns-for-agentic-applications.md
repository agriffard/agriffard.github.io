---
title: "Human-in-the-Loop Patterns for Agentic Applications"
slug: human-in-the-loop-patterns-for-agentic-applications
author: agriffard
pubDatetime: 2026-10-20T12:00:00Z
categories: [Development]
tags: [AI, Agents, Architecture, HITL]
description: "Design agentic applications that know when to ask, approve, interrupt, resume, or defer to people instead of relying on human review as an afterthought."
draft: true
---

An agent should not be a black box that is allowed to act indefinitely and occasionally supervised. For consequential work, human involvement must be part of the application architecture.

Human-in-the-loop, or HITL, is not just an approval button at the end of an AI response. It is a set of interruption, review, correction, escalation, and continuation patterns that make autonomy predictable.

In an agentic application, a human may be needed to:

- clarify ambiguous instructions;
- approve an action with consequences;
- inspect generated work;
- correct partial or faulty output;
- investigate an exception;
- provide a credential or decision unavailable to the agent;
- take over when the system reaches an operating boundary.

The goal is not to keep a person permanently involved. The goal is to involve the person at the right point, with enough context to make a good decision.

## First separate recommendation from execution

A common design mistake is to let an agent create and execute a plan in the same loop. If the action is reversible and low risk, that may be acceptable. If it changes money, configuration, customer data, permissions, or production infrastructure, it is safer to separate:

```text
Recommend -> Review -> Approve -> Execute -> Verify
```

The agent proposes an operation, but no side effect occurs until the system has an explicit authorization state.

A durable task model is useful:

```csharp
public enum AgentTaskStatus
{
    Draft,
    AwaitingHumanApproval,
    Approved,
    Executing,
    Completed,
    Failed,
    Cancelled
}

public sealed record AgentTask(
    Guid Id,
    string Goal,
    IReadOnlyList<AgentAction> ProposedActions,
    AgentTaskStatus Status,
    string? ApprovalBy,
    DateTimeOffset? ApprovedAt);
```

The state should not live only in a conversation. A database, queue, or workflow engine should record it so that a process restart does not lose the decision or repeat an action.

## Pattern 1: Clarification before execution

Use clarification when the agent cannot infer an important part of the goal.

For example, a customer support agent may receive:

```text
Cancel the remaining charges for this account.
```

The agent should not guess whether this means subscriptions, unpaid invoices, future renewals, or only disputed charges.

A clarification step can return a structured request:

```csharp
public sealed record ClarificationRequest(
    string Question,
    IReadOnlyList<string> Options,
    bool AllowsCustomAnswer);

public sealed record AgentResult(
    string Summary,
    ClarificationRequest? Clarification,
    IReadOnlyList<AgentAction>? ProposedActions);
```

Clarification is better than a free-form chat loop when the answer changes execution. Structured choices, validation, and a short explanation reduce ambiguity.

Do not ask a person to repeat information already available to the system. Include the relevant context, the reason a choice is needed, and the consequence of each option.

## Pattern 2: Approval before consequential actions

Approval is appropriate when an action is:

- difficult or expensive to reverse;
- externally visible;
- performed in production;
- tied to financial or legal consequences;
- capable of changing permissions;
- likely to expose private data.

The approval request should contain more than a button:

```text
The agent proposes:
1. Restart the checkout service.
2. Wait 10 minutes for health checks.
3. Roll back if error rate exceeds 5%.

Expected impact: 2-3 minutes of checkout interruption
Estimated risk: Medium
Requested by: Deployment Agent
Authorization expires: 15 minutes
```

The action card should include the target, expected effects, rollback plan, required authorization level, and expiration time.

An approval means that the proposed operation was authorized. It should not mean that every future action derived from the original goal is permanently authorized.

## Pattern 3: Preview and edit

Many agent outputs are easier to review as an intermediate artifact than after execution.

Examples include:

- an email draft;
- a deployment plan;
- a database migration;
- a source code patch;
- a customer-facing report;
- a policy or configuration change.

The application should show the proposed change and allow a human to edit it before approval:

```text
Draft -> Human edit -> Diff -> Approval -> Apply
```

For code, a review flow can present:

- the list of modified files;
- the generated diff;
- test output;
- unresolved concerns;
- security or policy findings.

The human should not have to rediscover the original intent. The UI should show how the draft relates to the instructions and which assumptions the agent made.

## Pattern 4: Confidence and uncertainty escalation

A model may produce a plausible answer even when it has insufficient evidence. Agents should therefore expose uncertainty rather than optimize for one confident response.

Escalate when:

- multiple tools return conflicting information;
- required evidence is unavailable;
- the confidence is below an application threshold;
- a result depends on sensitive or undocumented knowledge;
- policy constraints conflict with the goal;
- the agent has attempted an action repeatedly.

Escalation can be explicit:

```csharp
public sealed record HumanReview(
    string Reason,
    IReadOnlyList<string> Evidence,
    IReadOnlyList<string> Options,
    string? RecommendedOption);
```

Do not expose an arbitrary probability by itself. A human reviewer needs evidence and a clear decision to make.

## Pattern 5: Interruptible execution

Long-running agents must not ignore a cancellation, timeout, or approval decision.

An execution loop should check for control messages between steps:

```csharp
while (!token.IsCancellationRequested)
{
    var next = await planner.NextStepAsync(
        task,
        token);

    if (next.RequiresApproval)
    {
        await taskStore.MarkAwaitingApprovalAsync(task.Id);
        await approvals.RequestAsync(next, task.UserId);
        await taskStore.WaitForApprovalAsync(task.Id, token);
    }

    if (taskStore.IsCancelled(task.Id))
    {
        break;
    }

    await executor.ExecuteAsync(next, token);
}
```

An interrupted task should leave a recoverable state:

```text
Step 1 complete
Step 2 waiting for approval
Step 3 not started
```

Restarting the application should not lose the plan or execute completed steps twice. Side effects should be idempotent when possible.

## Pattern 6: Human takeover

Some failures require a person to operate directly instead of receiving another agent suggestion.

Examples include:

- an identity or credential is locked;
- the agent cannot access an external system;
- a customer requests an exception;
- the situation has no safe policy-compliant response;
- multiple review attempts still disagree;
- the agent detects an unknown or novel failure mode.

A takeover screen should preserve the agent's evidence and history but allow a human operator to:

- disable autonomous continuation;
- change or cancel the plan;
- execute an action manually;
- record the final outcome;
- explain the resolution.

When the human resumes control, the agent should not assume that the context is unchanged.

## Pattern 7: Corrective feedback

Human decisions are valuable training and operational data.

Examples of useful feedback include:

- "This result is accurate.";
- "The format is acceptable.";
- "This action should not have been proposed.";
- "The expense category is wrong.";
- "The customer address is correct, but the city is missing.";
- "Pause the workflow and ask the customer."

Collect feedback on the specific part that was wrong:

```csharp
public sealed record ReviewFeedback(
    Guid TaskId,
    Guid StepId,
    FeedbackOutcome Outcome,
    IReadOnlyList<string>? CorrectedValues,
    string? Reason,
    string ReviewerId);
```

Avoid a vague single thumbs-down signal unless the application only needs aggregate quality metrics. The operator should be able to say *what* failed and *which* action or output contained the failure.

Corrective feedback can improve prompts and evaluation datasets, but it should not automatically change production behavior without review and testing.

## Pattern 8: Exception queues

Not every human decision requires someone to wait in the primary workflow.

For operations that can pause safely, create an exception queue:

```text
Urgent: financial approval required
Normal: missing customer information
Deferred: policy comparison needed
```

Queue items should include:

- priority;
- age;
- owner;
- reason for review;
- affected entity;
- proposed options;
- SLA or expiration;
- available evidence.

Route the item according to the skill and authority it requires. Do not send every uncertain decision to the same generic queue.

## Pattern 9: Post-action verification

Human approval before execution is insufficient for systems that can partially fail.

After an action, verify:

- whether the intended target changed;
- whether the change is complete;
- whether a downstream side effect occurred;
- whether an external system confirmed the result;
- whether monitoring signals remain within limits.

```text
Execute -> Confirm Result -> Monitor -> Complete or Escalate
```

An API status code is not always proof that the user's goal was achieved. The application may need to query the target system, reconcile records, or compare logs.

If verification fails, pause before attempting a retry. A duplicate payment, notification, deployment, or deletion can be worse than a slower workflow.

## Designing the human control plane

A useful HITL architecture separates the agent loop from control decisions:

```text
Agent Service
  ├── Task state
  ├── Proposed actions
  ├── Execution history
  └── Evidence

Human Control Plane
  ├── Approval
  ├── Clarification
  ├── Editing
  ├── Takeover
  └── Feedback

Execution Services
  ├── APIs
  ├── Databases
  ├── Queues
  └── Infrastructure
```

The agent recommends and gathers evidence. The control plane authorizes, pauses, edits, or redirects. Execution services perform the approved side effect.

This separation makes the system easier to audit and gives the application a single place to enforce authorization, timeouts, and non-repudiation.

## A practical policy table

| Operation | Human pattern |
|---|---|
| Search or summarize internal data | No human review |
| Generate a draft | Edit and optionally approve |
| Ask a question | Clarification |
| Send a customer message | Approval or post-action review |
| Change billing records | Approval plus verification |
| Delete data | Explicit approval plus confirmation |
| Deploy production infrastructure | Approval, rollback plan, and monitoring |
| Modify permissions | Separate approval and audit |
| Recover from an unknown failure | Human takeover |

The exact policy depends on your organization, but every side effect should have a documented autonomy level.

## Avoiding review fatigue

HITL does not mean asking people to approve every generated character or function call. It means placing control where consequences justify it.

To reduce fatigue:

- batch low-risk reviews;
- show only the material difference;
- preselect a recommendation, but require intent;
- expire old approval requests;
- route decisions to the right role;
- let humans set exceptions;
- measure review time and override frequency;
- remove unnecessary gates after evidence proves they add no safety.

If every action requires approval, autonomy becomes a progress bar and review becomes rubber stamping. If no consequential action requires approval, the system can be fast and unsafe.

## Observability and accountability

Every human decision should be linked to:

- the task;
- the proposed action;
- the evidence presented;
- the reviewer;
- the decision;
- the timestamp;
- the reason;
- the resulting execution.

This record answers more than "who clicked approve?" It reconstructs why the system acted and whether the decision matched the evidence.

Logs should never contain more sensitive data than necessary. Capture identifiers and redacted summaries when the full value is not needed for an audit.

## Conclusion

Human-in-the-loop is an architecture pattern, not a warning label.

The strongest agentic applications distinguish between recommending, deciding, executing, and verifying. They ask for clarification before assumptions become actions, require approval before consequential changes, preserve interruptible state, and provide clear takeover paths.

The aim is not to remove people from the loop. It is to keep people in the loop where judgment, authority, and accountability cannot be delegated.
