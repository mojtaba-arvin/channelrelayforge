# Product scope

## Product boundary

ChannelRelayForge is intended to provide reusable, consent-aware message-delivery capabilities across SMS, email, voice, chat, and push.

The product concept includes provider adapters, templates, recipient preference and permission context, delivery receipts, retries, deduplication, escalation, and provider failover. The consuming product retains message content, timing, authorization, and business policy.

## Capability areas in the product concept

| Capability area | Intended purpose | Documentation status |
|---|---|---|
| Multi-channel delivery | Route authorized messages through supported SMS, email, voice, chat, and push channels. | Part of the stated product concept; actual providers and channel coverage remain open. |
| Provider adapters | Represent provider-specific delivery operations behind a common boundary. | Part of the stated product concept; provider choices and capability contracts remain open. |
| Templates | Support reusable message templates and localized content. | Part of the stated product concept; formats and ownership remain open. |
| Preferences and consent context | Consider recipient preferences and applicable permission information before delivery. | Important product boundary; authorization ownership and policy contract remain to be defined. |
| Delivery receipts | Preserve status and feedback reported by providers. | Part of the stated product concept; receipt semantics and statuses remain open. |
| Retries and deduplication | Handle retryable errors and repeated requests. | Part of the stated product concept; idempotency and retry guarantees remain open. |
| Escalation and failover | Surface delivery exceptions and support permitted alternative paths. | Part of the stated product concept; thresholds and fallback rules remain open. |

## Product-level expectations

Future delivery workflows should be:
- explicit about the intended channel and provider context;
- traceable across requests, attempts, and provider feedback;
- clear about recipient preference and authorization context;
- explicit when a delivery outcome is unknown or ambiguous;
- careful not to duplicate a message merely because a request was repeated; and
- observable to the consuming product without taking over its business policy.

These are product expectations to validate, not measured properties or existing implementation guarantees.

## Consumer-owned policy boundary

The consuming product owns message content, send timing, trigger conditions, recipient identity, authorization, preferences, and escalation policy.

ChannelRelayForge does not independently decide to contact a person and does not treat the technical availability of a recipient address or channel as permission to send.

## Non-goals and boundaries

- **Not a content-policy owner.** The consumer decides what a message says and whether it should be sent.
- **Not an authorization authority.** A delivery request does not create consent or other permission.
- **Not a guaranteed-delivery service.** No exactly-once, guaranteed-delivery, or fixed-time claim is established.
- **Not a provider-specific product.** The concept is provider-neutral; no provider is selected.
- **Not an autonomous engagement system.** The product does not decide when a business should contact a customer.
- **Not a proven deployed product.** This documentation does not establish implementation, provider adoption, production operation, or measured delivery reliability.

## Scope still to be resolved

Supported providers and channel coverage; supported SDK languages and runtimes; template and localization requirements; recipient preference and authorization contract; message identity and idempotency; delivery receipt semantics; retry and failure classification; escalation and fallback policies; provider pricing and routing considerations; data retention and audit; and conformance testing remain open.

## Relationship to implementation

This document describes only the product-level scope currently supported by the concept. It intentionally does not prescribe provider SDKs, message buses, queues, databases, data schemas, APIs, retry algorithms, routing engines, deployment topology, or package boundaries.
