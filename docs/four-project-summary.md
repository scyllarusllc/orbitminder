# Four-project architecture — unified summary / 四项目统一架构

**2026-12-03 · Proposed extension / 建议方案。** This extends the [existing architecture](architecture.md) without replacing its ownership rules. No live integration is claimed. 本文不代表接口已联调或上线。

| Product | Responsibility / 职责 |
| --- | --- |
| OrbitMinder | Optional control plane: project overview, task status, priorities, approval UI / 总控、进度、优先级与审批 |
| AgentSteers | Scoped agent execution, job lifecycle, cancellation and execution evidence / 授权执行、任务生命周期与审计 |
| InboxTend | Authoritative email, email tasks and existing agent runs / 邮件、邮件任务及原有执行 |
| SMS Tend | Authoritative SMS, device synchronization and subscription entitlements / 短信、设备同步及订阅权益 |

```mermaid
flowchart TB
 U[User] --> OM[OrbitMinder]
 GH[GitHub] --> OM
 IB[InboxTend] --> OM
 SMS[SMS Tend] --> OM
 AS[AgentSteers] --> OM
 OM -.-> IB
 OM -.-> SMS
 OM -.-> AS
```
Solid arrows: proposed/read-only status flows; dashed: future explicitly approved commands, not live APIs. 实线为只读状态流，虚线为未来授权操作。

## Shared contract and safety / 统一协议与安全

- Exchange minimal owner-scoped metadata: source, task ID, revision, status, priority, timestamps, source link, executor and job ID; exclude raw messages, attachments, credentials and purchase tokens. 仅交换必要元数据，不集中存储通信正文或凭证。
- Each action has one authoritative executor. Preserve existing InboxTend runs and SMS Tend sync; never double-dispatch. 每个操作只有一个执行方。
- Commands require explicit scoped approval, receiving-server authorization, expiry, revision check, idempotency and auditable outcome; reconcile uncertain results. Email/SMS content is untrusted, not authorization. 审批不能替代服务端鉴权。
- Keep independent deployment, storage and subscriptions. Mark stale/unknown and mock status explicitly. OrbitMinder outages must not stop native services. 独立部署、数据隔离、明确数据新鲜度。

## Delivery order / 实施顺序

1. P0: Verify existing InboxTend read-only feed, owner isolation and OrbitMinder cache; verify AgentSteers read-only status and real/mock distinction. 优先核验现有只读链路。
2. P1: Define versioned common task/event contract; add opt-in SMS Tend metadata feed after reviewing privacy, encryption and platform limits; preserve existing subscription security plan. 统一契约，再接入短信摘要。
3. P2: Add approval-gated delegation and native actions only after manual end-to-end verification of authorization, replay protection, cancellation and failure recovery. 最后实现授权控制。

**Verification boundary / 核验边界:** based on existing OrbitMinder architecture and prior project review summaries; current cross-repository API compatibility, deployment and runtime behavior remain unverified. No application code or deployment changes are implied. Follow existing repository manual-verification rules.
