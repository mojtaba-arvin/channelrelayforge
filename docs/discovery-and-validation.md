# Discovery and validation

## Purpose

This document records questions and proposed validation expectations that remain open for the ChannelRelayForge product concept. It is not an approved execution plan, technical specification, architecture, consent policy, or release gate.

## Users and delivery use cases

- Who is the primary buyer and day-to-day user?
- Which consuming products and notification use cases matter most?
- Which channels are needed first: SMS, email, voice, chat, or push?
- What current integration and operational work should a reusable delivery capability reduce?
- Who monitors delivery exceptions and manages provider relationships?

## Channel and provider coverage

- Which providers and channel capabilities are relevant to the initial use cases?
- Which provider-specific sender, template, session, and delivery-status requirements apply?
- What country, region, and jurisdiction restrictions affect delivery?
- How should provider errors and capability differences be represented?
- What provider pricing, rate limits, and operational constraints matter?

## Preferences, consent, and authorization

- Which recipient preference and permission information must be available before delivery?
- Which party is responsible for establishing consent or another applicable authorization?
- How should unknown, expired, withdrawn, or channel-restricted permission be handled?
- How should preference changes propagate to consuming products?
- Which audit evidence is required to explain why a delivery was or was not attempted?

## Templates and localization

- Which template capabilities are needed for supported channels?
- Who owns message content, variables, and localized variants?
- How should missing variables, invalid templates, and unsupported locales be handled?
- What channel-specific formatting and content constraints apply?
- How should the delivery layer preserve the consumer's content policy?

## Delivery lifecycle and reliability

- Which receipt states are available from each provider?
- How should accepted, queued, sent, delivered, failed, bounced, or unknown states be distinguished?
- Which failures are retryable, and which must stop?
- How are repeated requests identified and deduplicated?
- What retry limits, delay policies, and escalation thresholds are appropriate?
- Under which conditions is provider failover permitted?
- How should the product represent ambiguous outcomes where a provider's final status is unknown?

## Consumer contracts and operations

- What information must a consuming product supply for a delivery request?
- Which status and receipt information should be returned to the consumer?
- What compatibility and deprecation expectations do consumers need?
- Which SDK languages, runtimes, and distribution forms are actually required?
- What observability and audit information should be available without exposing unnecessary recipient data?

## Privacy, security, and trust

- Which recipient and delivery records are sensitive?
- What data may be retained, and for how long?
- What controls are needed for credentials, sender identities, and provider access?
- How are consumer, tenant, and recipient boundaries protected?
- What deletion, access, and audit requirements apply?
- Which contractual and jurisdictional obligations affect each channel?

## Proposed validation expectations

The product research suggested the following categories as possible checks. They are retained as proposed validation expectations, not approved requirements or evidence of existing implementation.

1. Delivery requests should require the relevant consumer-supplied recipient, channel, content reference, and authorization context before an attempt is considered.
2. Delivery attempts and provider feedback should be traceable to the request and its applicable contract context.
3. Missing, malformed, unauthorized, stale, or contradictory inputs should fail explicitly rather than being interpreted as permission to send.
4. Repeated requests should be handled according to explicit deduplication rules, without claiming exactly-once delivery.
5. Retry and failover behavior should be evaluated against representative provider failures and ambiguous delivery outcomes.
6. Recipient preference and authorization changes should be respected according to defined ownership and freshness rules.
7. Consumer and tenant boundaries, sensitive credentials, retention, deletion, and audit expectations should be testable.

## Evidence required before claims are made

Do not claim guaranteed delivery, exactly-once behavior, fixed delivery time, universal channel coverage, provider-independent equivalence, consent compliance, or production reliability without evidence appropriate to the exact claim and context.

Useful evidence may eventually include representative provider responses, channel-specific failure cases, repeat-request scenarios, preference and authorization changes, ambiguous receipts, failover cases, template-rendering examples, security checks, and feedback from consuming-product teams. The exact evidence set, sample scope, and pass criteria have not been selected.

## Decisions intentionally left open

No architecture or implementation decision is established by this document. It does not choose providers, SDK languages, package boundaries, message schemas, API/event contracts, queues, retry algorithms, idempotency mechanisms, preference stores, consent models, template engines, routing logic, databases, deployment topology, or release processes.

Those decisions should follow validated consumer needs, permitted recipient communication, channel/provider constraints, and measurable evidence requirements rather than being inferred from this discovery note.
