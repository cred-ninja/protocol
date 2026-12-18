# Credential Delegation Protocol for AI Agents in Multi-System Environments

- **Internet-Draft** `draft-sweeney-wimse-credential-delegation-03`
- **Date** 2026-12-17
- **Intended status** Standards Track
- **Working group** WIMSE

The [filing source](ietf/draft-sweeney-wimse-credential-delegation-03.mkd) is authoritative. See the generated [XML](ietf/draft-sweeney-wimse-credential-delegation-03.xml) and [text](ietf/draft-sweeney-wimse-credential-delegation-03.txt).

## Abstract

Autonomous AI agents increasingly require access to protected resources across multiple service providers on behalf of human users. Existing OAuth 2.0 extensions address individual aspects of this problem (token exchange, proof-of-possession, and structured authorization) but no current specification defines how these mechanisms compose into a coherent credential delegation framework for AI agents.

This document specifies the Credential Delegation Protocol: a profile of OAuth 2.0 Token Exchange (RFC 8693), Demonstrating Proof-of-Possession (RFC 9449), Rich Authorization Requests (RFC 9396), and Client-Initiated Backchannel Authentication (OpenID Connect CIBA) that enables human users to delegate scoped, attenuated credentials to AI agents operating across heterogeneous service providers.

The protocol defines: agent identity lifecycle management using ephemeral key pairs; capability-shaped delegation tokens bound to specific operations and resources; credential wrapping semantics that prevent exposure of underlying OAuth tokens to agents; consent-gated delegation flows for asynchronous agents; cascading revocation at the issuing authority; and tamper-evident audit evidence.

This document defines profiles of existing OAuth and JOSE mechanisms, including an optional durable receipt profile. It introduces no new OAuth grant type and requires no changes to upstream resource servers.


## Introduction

### Problem Statement

OAuth 2.0 [RFC6749](https://www.rfc-editor.org/rfc/rfc6749.html) solved human-to-service authorization. When a user authorizes an application to act on their behalf, the application receives an access token representing that delegation. This model assumes a human present at a browser for the consent ceremony.

AI agents operate autonomously. They are ephemeral (spawned on demand), numerous (many agents per user per service), and adversarially promptable: a compromised prompt can direct an agent to misuse any credential it holds. Existing standards fail the agent delegation use case in seven specific ways:

1. **No agent identity primitive.** OAuth clients require pre-registration. Agents are ephemeral and cannot register at instantiation time. SPIFFE requires admin provisioning. No standard defines bootstrapping an agent identity from nothing.

2. **Delegation chain attenuation.** RFC 8693 describes current and prior actors. The composition also needs per-hop containment of authority and a verified link between each delegation and its parent.

3. **No credential wrapping.** Agents need to use credentials at resource servers that do not understand delegation. No standard defines how a delegation token authorizes credential exercise without exposing the raw credential to the agent.

4. **No granular authorization.** OAuth scopes are coarse string identifiers. Agents need resource- and operation-level capability binding: not "can access Google Drive" but "can read file X until time T." RFC 9396 provides the structural mechanism but no agent-specific vocabulary or attenuation rules.

5. **No synchronous revocation cascade.** Revoking a root delegation must immediately invalidate all derived delegations. UCAN revocation is gossip-based. RFC 8693 explicitly defers revocation to implementations. The observable authorization cutoff and the resolution of already admitted effects are separate properties.

6. **No asynchronous consent.** Agent-initiated flows require user approval without a redirect URI. CIBA [OIDC-CIBA](https://openid.net/specs/openid-client-initiated-backchannel-authentication-core-1_0.html) provides the mechanism but is not profiled for agent delegation scenarios, and CIBA + DPoP interaction is underspecified.

7. **No delegation audit chain.** No standard defines an immutable, portable audit trail for "Agent A used User B's credential C to perform operation D at time T via delegation chain E."

This document profiles existing standards to address all seven gaps.

### Relationship to Existing Work

The IETF landscape for agent authorization moved quickly during 2026. The OAuth Working Group was rechartered in June 2026 with agents acting on behalf of users explicitly in scope. The WIMSE Working Group held an interim meeting on June 3, 2026 dedicated to AI agent authentication and authorization and has since adopted that work as AIMS. Several dozen individual drafts now address some slice of agent identity or delegation. This section positions this protocol against the working group documents and the individual drafts closest to its mechanics. It is not a survey.

#### Frameworks and Working Group Documents

**draft-ietf-wimse-aims** ([AIMS](https://datatracker.ietf.org/doc/html/draft-ietf-wimse-aims-01)): AI Identity Management System, a framework for AI agent authentication and authorization, adopted by WIMSE and described here at draft-ietf-wimse-aims-01. The framework identifies the need for concrete delegation mechanics and defers them to OAuth flows. This document supplies those mechanics and is designed as a companion, not a replacement.

**draft-ietf-wimse-arch** ([WIMSE-ARCH](https://datatracker.ietf.org/doc/html/draft-ietf-wimse-arch-09)): Defines the trust domain model and terminology used here for WIMSE deployments. The Delegation Server is a service within a trust domain. A deployment can map a workload identifier to a local actor as described in [Workload Identity Token Profiles](#workload-profiles).

**draft-ietf-wimse-wpt** ([WIMSE-WPT](https://datatracker.ietf.org/doc/html/draft-ietf-wimse-wpt-02)): Defines the Workload Proof Token (WPT), a proof-of-possession mechanism for workloads. An optional WIT/WPT profile authenticates the workload to the configured service. DPoP [RFC9449](https://www.rfc-editor.org/rfc/rfc9449.html) still binds DT exercise. [Workload Identity Token Profiles](#workload-profiles) describes the composition.

**draft-ni-wimse-ai-agent-identity** ([WIMSE-AGENT](https://datatracker.ietf.org/doc/draft-ni-wimse-ai-agent-identity/)): Addresses agent identity within WIMSE. The did:key model used here is compatible. This document adds credential wrapping, revocation, consent gating, and chain verification.

**draft-reece-wimse-cross-org-delegation** ([CROSS-ORG-REQS](https://datatracker.ietf.org/doc/draft-reece-wimse-cross-org-delegation/)): A problem statement and requirements catalogue for cross-organizational delegation, used on the WIMSE list as a common frame for evaluating delegation proposals. A future revision of this document will map the protocol against those requirements.

#### Delegation Chain Mechanics

**draft-ietf-oauth-identity-chaining** ([OAUTH-CHAINING](https://datatracker.ietf.org/doc/draft-ietf-oauth-identity-chaining/)): In the RFC Editor queue at -17. Chains identity and authorization across trust domains by exchanging a token in one domain for a JWT assertion accepted in another. It preserves identity across hops but does not constrain what each hop may do. This protocol adds structural attenuation and receipt-based chain verification on the same RFC 8693 substrate. The two compose.

**draft-niyikiza-oauth-attenuating-agent-tokens** ([AAT](https://datatracker.ietf.org/doc/draft-niyikiza-oauth-attenuating-agent-tokens/)): Defines tokens a holder can attenuate offline. Same goal as [Delegation Chain Integrity](#chain-integrity), different trust model: AAT verification relies on the root issuer key and offline derivation, while this protocol keeps the Delegation Server in the loop at every hop in exchange for synchronous revocation ([Revocation](#revocation)) and server-checked equal-or-narrower containment.

**draft-asor-wimse-agent-delegation-chain** ([ASOR](https://datatracker.ietf.org/doc/html/draft-asor-wimse-agent-delegation-chain-03)): Defines an offline-verifiable Delegation Chain of RFC 9068 JWTs, each committing to its parent's signing input by hash, carrying authority as exactly one RFC 9396 `agent_delegation` detail with a three-form scope grammar (literal, wildcard, and opaque provider-issued scopes, Section 4.1 of that draft) and a typed constraint vocabulary (Section 4.2), naming the principal in `sub` and the acting agent in `client_id` at every hop, and verified by a deterministic algorithm with no call to an authorization server. This protocol is the server-side counterpart: the Delegation Server is in the loop at every hop, the gateway holds credentials, and aggregate budgets have a single writer, while a receipt chain verified offline still proves scope narrowing, depth, linkage, expiry ordering, and, with [Constraint Ceilings](#constraint-ceilings), ceiling narrowing. That draft describes the two as halves of one design separated by whether a server is in the path, and points deployments that need synchronous cascading revocation or shared aggregate accounting to the Delegation Server defined here (Sections 8 and 9.4 of that draft). The two share the scope grammar, the constraint vocabulary, the subsumption rules, and the `sub`/`client_id` split, so one subsumption implementation serves both. The tokens the DS verifies itself use a different wire format: [ASOR](https://datatracker.ietf.org/doc/html/draft-asor-wimse-agent-delegation-chain-03) carries scopes and constraints inside a single closed `agent_delegation` detail and rejects any other detail type, while this document's Delegation Tokens carry `cred_delegation` capabilities and a separate `delegation_constraints` claim. For tokens meant to be verified away from the DS, including tokens a user mints with no DS involved, [Chain-Verifiable Profile](#chain-verifiable-profile) adopts the [ASOR](https://datatracker.ietf.org/doc/html/draft-asor-wimse-agent-delegation-chain-03) format unchanged, so a custody server and an offline verifier read the authority those tokens carry in one vocabulary. Cred's reference implementation is run against the Asor interop vectors; [Implementation Status](#impl-status) gives the results, the commits they were taken at, what each vector set covers, and the failures and gaps. This document cites -03 (27 October 2026). -03 leaves the -02 token format unchanged, keeps all thirty-five -02 vectors and adds one (`reject_child_adds_detail_type`), and requires `now < exp` at step 5 of its verification algorithm, as the JWT `exp` claim does; -02 admitted `now = exp`. It also stops requesting registration of `del_depth`, `del_max_depth`, and `par_hash`, which [AAT](https://datatracker.ietf.org/doc/draft-niyikiza-oauth-attenuating-agent-tokens/) requests with a different definition of `del_max_depth`; a token under [Chain-Verifiable Profile](#chain-verifiable-profile) carries those claims as [ASOR](https://datatracker.ietf.org/doc/html/draft-asor-wimse-agent-delegation-chain-03) defines them.

**draft-ietf-oauth-delegate-sd-jwt** ([DELEGATE-SD-JWT](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-delegate-sd-jwt-00)): Delegates SD-JWT credentials through holder key binding. It operates on the credential format. This document specifies brokered custody, live exercise and scope attenuation in [Delegation Chain Integrity](#chain-integrity).

**draft-zhu-oauth-async-delegation** ([ASYNC-DELEG](https://datatracker.ietf.org/doc/draft-zhu-oauth-async-delegation/)): Defines delegated refresh tokens so agents can act while the user is offline. This protocol answers the same need by keeping refresh tokens in the Credential Vault and giving agents only short-lived DTs. The two are alternative positions on whether agents may hold long-lived credentials at all.

**draft-oauth-ai-agents-on-behalf-of-user** ([OBO-USER](https://datatracker.ietf.org/doc/draft-oauth-ai-agents-on-behalf-of-user/); expired February 2026): Introduced `requested_actor` and `actor_token` parameters binding the acting agent into the authorization code exchange. That closes the same actor-binding weakness this protocol closes with `prf` receipts, but only for the first hop and only at the authorization server. See [Delegation Chain Splicing](#splicing).

#### Credential Intermediation

**draft-hartman-credential-broker-4-agents** ([CB4A](https://datatracker.ietf.org/doc/draft-hartman-credential-broker-4-agents/); expired): Specifies a credential vaulting broker that mediates agent API access through short-lived, narrowly scoped proxy credentials. Architecturally the closest work to the Delegation Server and Credential Vault defined here. CB4A defines the broker; this document additionally defines the delegation chain (attenuation, receipts, sub-delegation), the consent flow, and the revocation cascade such a broker must enforce.

**draft-araut-oauth-transaction-tokens-for-agents** ([TXN-AGENTS](https://datatracker.ietf.org/doc/html/draft-araut-oauth-transaction-tokens-for-agents-03)): Uses the `agentic_ctx` claim to propagate agent chain metadata while preserving `sub` and `act` on transaction-token replacement. The Link profile in [Transaction Context for Enrolled Link Agents](#link-txn) uses transaction context under the base Transaction Tokens draft.

**draft-schwenkschuster-wimse-credential-exchange** ([WIMSE-CRED-X](https://datatracker.ietf.org/doc/draft-schwenkschuster-wimse-credential-exchange/); expired): Despite the similar name, addresses a workload exchanging its own credential for a different format or trust domain. This document addresses human-to-agent delegation over stored credentials that are never issued to the requesting party.

#### Consent, Mandates, and Audit Evidence

**draft-yossif-agent-mandate-problem** ([MANDATE-PS](https://datatracker.ietf.org/doc/draft-yossif-agent-mandate-problem/)): A problem statement on verifiable human mandates: intent authorized at one time, executed autonomously later. The consent records ([Consent Flow](#consent-flow)) and capability constraints defined here are a concrete answer to part of that problem space.

**draft-nelson-agent-delegation-receipts** ([DELEG-RECEIPTS](https://datatracker.ietf.org/doc/draft-nelson-agent-delegation-receipts/)): Defines a delegation receipt recording what an agent may do, for how long, and under what instructions, with scope attenuation rules for multi-agent chains and a revocation registry with cascade semantics. The root receipt is signed by the authorizing human principal's key. A sub-receipt is signed by the parent's delegatee: the parent's optional `delegateeKey` must match the sub-receipt's signing key, compared as JWK thumbprints [RFC7638](https://www.rfc-editor.org/rfc/rfc7638.html), and a receipt without `delegateeKey` is terminal. The `prf` receipts in [Delegation Chain Integrity](#chain-integrity) are DS-signed and bind hops within a chain; Nelson's root receipt is principal-signed and binds the principal's instruction to the agent's run. They answer different trust questions and can coexist. Section 4.6 of that draft states that custody of the signing key is attested by the deployment out of band and cannot be shown from the receipt bytes. Consistent with that, a principal-signed root receipt adds assurance beyond a server-signed one where the deployment attests that the principal's key is held by the user and the user verifies what it signs; a key the operator holds or can export proves no more than the operator's own signature. A sub-receipt carries the assurance of the delegatee key that signed it, not the principal's.

**draft-nennemann-wimse-ect** ([ECT](https://www.ietf.org/archive/id/draft-nennemann-wimse-ect-01.txt)): Execution Context Tokens record and link task evidence. The events in [Audit Events and Checkpoints](#audit-checkpoints) are issued by the roles that own each observed transition. Translating those events to ECTs would require a separate mapping.

**draft-goswami-agentic-jwt** ([AGENTIC-JWT](https://datatracker.ietf.org/doc/draft-goswami-agentic-jwt/)): Describes agent checksums and workflow-aware intent binding. This document does not define an agent checksum or intent-binding claim.

### Design Principles

**Compose, don't invent.** Every mechanism reuses an existing standard. New concepts appear only where the gaps identified in [Problem Statement](#problem-statement) are confirmed.

**Attenuation is structural.** Agents cannot widen authority at any delegation hop. This is enforced by the Delegation Server, not by trusting agents. Inspired by UCAN attenuation semantics and the object-capability model [MILLER-2006].

**Credentials are never possessed.** Agents receive and exercise delegated authority through the Delegation Server. Raw credentials never cross the boundary to the agent host: the underlying credential is never delivered to the Agent, so an Agent turned into a confused deputy [CONFUSED-DEPUTY] cannot leak it. This does not protect the credential at the DS itself ([Trusted Delegation Server and Gateway](#trusted-ds)).

**Revocation is synchronous.** The issuing authority orders revocation against subsequent admission as described in [Revocation](#revocation).

**Capability-shaped, not identity-scoped.** Delegation tokens authorize specific operations on specific resources with specific constraints, not "Agent X can access Service Y." Follows the NORA (designation = authority) principle from capability security.

**Chain integrity is cryptographic.** Each delegation hop produces a signed receipt. A verifier with trusted issuer evidence can check the lineage without trusting intermediate agents.

## Terminology

The uppercase requirements keywords have the meanings specified in BCP 14 ([RFC 2119](https://www.rfc-editor.org/rfc/rfc2119.html) and [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174.html)).

**Delegation Server (DS)**

A service that issues, manages, and revokes Delegation Tokens on behalf of Subjects. The DS establishes identity, scope and live grant status. It can share a deployment with the Exercise Gateway.

**Agent**

An autonomous software entity that performs actions on behalf of a Subject across one or more service providers. An Agent authenticates to the DS using an ephemeral key pair and receives Delegation Tokens authorizing specific operations. An Agent MUST NOT possess or have access to the underlying credentials stored in the Credential Vault.

**Subject**

The human user who authorizes credential delegation. The Subject authenticates to the DS, deposits credentials into the Credential Vault, defines delegation policies, and approves or denies consent-gated delegation requests.

**Delegation Token (DT)**

A signed JWT issued by the DS that authorizes an Agent to perform specified operations on specified resources via the authorized Exercise Gateway. A DT contains capability claims structured per [RFC9396](https://www.rfc-editor.org/rfc/rfc9396.html), a DPoP key binding for proof-of-possession verification, and an opaque credential handle. Delegation Tokens MUST NOT contain raw OAuth tokens or credentials.

**Exercise Gateway**

The logical admission and dispatch role on the path from an Agent to a Provider. The gateway enforces the DS's authority decision, resolves credentials within the Credential Vault, and owns dispatch and outcome records.

**Provider**

The upstream resource server or effect owner. Its interface supplies evidence of acceptance, completion, or other outcomes at its boundary.

**Credential Vault**

Server-side secure storage in the gateway's custody. Credentials are referenced by opaque handles and used inside the gateway trust boundary on behalf of Agents presenting valid Delegation Tokens.

**Capability**

A structured authorization grant specifying a permitted operation, a target resource, and optional constraints (time bounds, rate limits, argument restrictions). Expressed using the `authorization_details` object defined in [RFC9396](https://www.rfc-editor.org/rfc/rfc9396.html) and bound to a specific Delegation Token.

**Attenuation**

The process by which a Capability is further constrained when delegated from one entity to another. An attenuated Capability MUST be equal to or narrower than the corresponding effective authority of its parent.

**Delegation Chain**

An ordered sequence of Delegation Tokens from Subject to Agent_1 to Agent_2 ... to Agent_N, where each link attenuates the authority of the previous. The chain is verifiable from any link back to the root consent event via signed delegation receipts.

**Credential Exercise**

The act of the gateway using a stored credential on behalf of an Agent after verifying the DT, DPoP proof and current authority.

## Architecture Overview

The DS, Exercise Gateway and Provider have distinct roles. The baseline puts the DS and gateway in one deployment and permits them to share a process. A different physical custody arrangement leaves the authority and accounting boundaries unchanged.

```text
+---------+   consent and policy    +-------------------+
| Subject | ---------------------> | Delegation Server |
+---------+                         +---------+---------+
                                              |
                                 live authority and scope
                                              |
+---------+  token, proof, intent   +---------v--------+
|  Agent  | ---------------------> | Exercise Gateway |
+---------+                         +----+---------+---+
                                         |         |
                                  custody|         | dispatch
                                         |         |
                                    +----v--+  +---v------+
                                    | Vault |  | Provider |
                                    +-------+  +----------+
```
<a id="arch-figure"></a>

The DS MUST own decisions about identity, scope, consent and grant status. The gateway MUST own admission, credential custody and dispatch, using the DS's current authority decision. The Provider owns its acceptance and effects. Each role reports facts within its own authority. A DS decision authorizes an admission under its policy. A gateway dispatch record or an upstream acknowledgement can provide additional evidence about what happened downstream.

Credentials remain inside the vault and trusted outbound execution path. An Agent sees delegation artifacts and authorized results. Credential reflection, redirects, logs and operator custody require their own controls ([Proxy Semantics](#proxy-semantics) and [Trusted Delegation Server and Gateway](#trusted-ds)). A remote gateway deployment would additionally need authenticated, audience-bound authority delivery and a measured recovery boundary. This document defines no remote DS-to-gateway wire protocol.

### Protocol Version Negotiation

The protocol-version value for the base HTTP envelope is `0.1.0`. The strict profiles in this revision require explicit deployment and client configuration. The version header alone conveys no agreement on a proof, receipt or operation profile.

HTTP protocol clients MUST advertise the highest Cred Protocol version they support for a request using the `Cred-Protocol-Version` request header. The header value MUST be a single semantic-version string in `MAJOR.MINOR.PATCH` form. Delegation Servers MUST set `Cred-Protocol-Version` on every protocol response, including error responses, to the version selected by the server for that response.

Each implementation MUST maintain:

- a supported-version set, ordered from newest to oldest
- a configured version floor, below which requests are rejected

For this draft, the supported-version set is `["0.1.0"]` and the default version floor is `0.1.0`.

A Delegation Server MUST reject a request that advertises a version lower than the configured floor or a version outside the supported-version set. The server MUST return HTTP 426 with a JSON body containing:

```json
{
  "error": "protocol_version_unsupported",
  "message": "Cred Protocol version 0.0.9 is not supported",
  "requested_version": "0.0.9",
  "supported_versions": ["0.1.0"],
  "minimum_version": "0.1.0",
  "current_version": "0.1.0"
}
```

The response MUST also include `Cred-Protocol-Version` set to the server's current version so clients can distinguish protocol drift from authentication, authorization, or policy failures.

During the `0.1.0` compatibility window, a missing `Cred-Protocol-Version` request header MAY be treated as `0.1.0`. This allowance exists only because there is no earlier wire version to downgrade to. Implementations that raise the version floor above `0.1.0` MUST reject missing protocol-version headers with `protocol_version_unsupported`.

## Agent Identity

### Ephemeral Key Pairs

An Agent MUST generate a key pair at instantiation for a signature algorithm the DS accepts. A DS MUST support Ed25519 and P-256 for native agent proofs. The interoperable JOSE identifiers for the new profiles are the fully specified `Ed25519` and `ES256` ([RFC9864](https://www.rfc-editor.org/rfc/rfc9864.html)). A verifier MAY accept legacy `EdDSA` for Ed25519 in an explicitly configured classical compatibility profile. The ML-DSA profile in [Durable Receipts](#durable-receipts) applies only to durable receipts. The DID is derived deterministically from the public key using the `did:key` method [DID-KEY](https://w3c-ccg.github.io/did-key-spec/), a DID method conforming to [DID-CORE](https://www.w3.org/TR/did-core/). Deriving a DID requires no registration. The DS authenticates possession separately from enrollment and authorization.

Each verifier MUST select a validation policy by artifact type, issuer, purpose and accepted algorithm, independently of the object's header. It MUST restrict verification to trusted keys eligible for that purpose and algorithm, including the expected key type and curve or parameter set, and reject inconsistent or unsupported combinations ([RFC8725](https://www.rfc-editor.org/rfc/rfc8725.html)). The same policy applies when verifying every link in a chain. Proof verifiers MUST detect repeated proof identifiers atomically in the profile's declared replay domain.

### Agent Authentication

The native endpoint-bound actor assertion uses the JWT assertion construction of [RFC7523](https://www.rfc-editor.org/rfc/rfc7523.html) and is signed with the private key corresponding to the Agent's `did:key`. It supplements configured client or deployment authentication. For this assertion the DS MUST verify the signature and DID, exact endpoint audience, equal issuer and subject, bounded time and single use. When the same request proves a native agent key using DPoP, the DS MUST verify that both proofs use that key. OAuth JWT client authentication has separate semantics: deployments using it MUST validate the client registration and require the authorization server issuer identifier as the sole audience, as specified in [RFC10070](https://www.rfc-editor.org/rfc/rfc10070.html). The endpoint audience below applies to the actor proof.

Required actor assertion claims:

| Claim | Value | Notes |
|-------|-------|-------|
| `iss` | Agent DID | `did:key:z...` |
| `sub` | Agent DID | Same as `iss` |
| `aud` | DS endpoint URL | |
| `iat` | Current time | |
| `exp` | iat + max 300s | 5-minute maximum |
| `jti` | Unique nonce | Prevents replay |

Optional claims:

| Claim | Value | Notes |
|-------|-------|-------|
| `agent_model` | Model identifier | Vendor-prefixed, e.g., `"vendor:model-id"` |
| `agent_operator` | Operator DID or URL | Organization running the agent |

### Agent Lifecycle

Agents SHOULD generate a new key pair per session. A key change changes the native DID. The DS MUST require fresh Subject authorization for a new DID unless a configured, trusted continuity profile authenticates the old and new identities and the scope of the continuity. New tokens still require fresh proof of the new holder key and a current authorization decision. Existing grants may be invalidated earlier when a trusted deployment lifecycle signal is available.

<a id="wag-composition"></a>

### Workload Authorization Grant Composition

[WAG](https://datatracker.ietf.org/doc/html/draft-carleton-workload-authz-grant-02) describes a platform-issued JWT authorization grant presented to an authorization server. In a future composition the authorization server validates the grant under a named platform registration. A trusted bridge would bind the resulting workload evidence to the configured trust domain, registration and exact workload subject. The DS would still require separate holder proof and local Subject authorization. A bare workload subject or a bearer grant supplies neither. The receiver of the DT remains the current actor in `act.sub`, while source identity belongs in receipt evidence. This revision assigns no WAG bridge, token input or holder-binding profile.

<a id="workload-profiles"></a>

### Workload Identity Token Profiles

A deployment can enable either pinned workload proof profile independently. It MUST validate the WIT under configured trust-domain anchors, check the issuer-scoped workload identifier and intended proof recipient, and map the identifier to an authorized local agent before using it ([WIT](https://datatracker.ietf.org/doc/html/draft-ietf-wimse-workload-creds-03) and [WIMSE-ID](https://datatracker.ietf.org/doc/html/draft-ietf-wimse-identifier-04)). It MUST verify the request proof with the WIT confirmation key and consume the proof identifier or nonce atomically within its freshness window. Replicas serving the same replay domain MUST share replay state and refuse admission when the required replay decision is unavailable.

For WPT -02, use the [WIMSE-WPT](https://datatracker.ietf.org/doc/html/draft-ietf-wimse-wpt-02) header and proof contract, including the recipient URI, `wth` and `tth` when a Txn-Token is present. For brokered DT exercise with WIMSE authentication, use WIT and HTTP Message Signatures in addition to DT and DPoP. The signature MUST satisfy [HTTP-SIG](https://datatracker.ietf.org/doc/html/draft-ietf-wimse-http-signature-09) and [RFC9421](https://www.rfc-editor.org/rfc/rfc9421.html), including receiver audience, time window and client-generated nonce. Cover the request method, path and query or the specified CONNECT components, the WIT, and the applicable Authorization, Txn-Token, content type and Content-Digest fields. Verify the digest when a message body is covered ([RFC9530](https://www.rfc-editor.org/rfc/rfc9530.html)). The client-generated nonce MUST have at least 64 bits of cryptographically secure randomness and SHOULD have at least 96 bits. When responses are signed, verify the request nonce binding required by [HTTP-SIG](https://datatracker.ietf.org/doc/html/draft-ietf-wimse-http-signature-09). A server-issued nonce needs a separately defined replay contract.

<a id="local-transport"></a>

### Local Transport Identity

A deployment can map a peer authenticated by a local transport adapter to a configured actor. It MUST obtain peer identity from the trusted transport or its authenticated identity API, apply the configured domain and peer policy, and independently verify the mapped actor's holder proof and authorization. For example, a Tailscale Serve deployment can map an authenticated WhoIs stable node identifier under local tailnet policy. The deployment MAY require a fresh WhoIs lookup at admission for early node removal. A deployment applying that freshness policy MUST refuse admission when the required lookup fails. Node removal guarantees apply only within that deployment's transport profile.

## Delegation Token Format

A Delegation Token is a DPoP-bound JWT [RFC9449](https://www.rfc-editor.org/rfc/rfc9449.html) issued by the Delegation Server.

### Required Claims

| Claim | Value | Specification |
|-------|-------|---------------|
| `iss` | DS identifier | |
| `sub` | Subject identifier | User on whose behalf delegation occurs |
| `aud` | Gateway identifier | One intended enforcement audience |
| `client_id` | Agent DID | Acting agent, per [RFC9068](https://www.rfc-editor.org/rfc/rfc9068.html) Section 2.2 and [AIMS](https://datatracker.ietf.org/doc/html/draft-ietf-wimse-aims-01) Section 10.3 |
| `act` | `{"sub": "<Agent DID>"}` | Current actor plus prior-actor history, per RFC 8693, Section 4.1 |
| `authorization_details` | Capability array | Per RFC 9396 |
| `delegation_constraints` | Ceiling array | Per-key ceilings in the [ASOR](https://datatracker.ietf.org/doc/html/draft-asor-wimse-agent-delegation-chain-03) Section 4.2 shape; see [Constraint Ceilings](#constraint-ceilings). OPTIONAL on a root token; REQUIRED on a child whose parent carries any |
| `cnf` | `{"jkt": "<DPoP thumbprint>"}` | Per RFC 9449 |
| `iat` | Issuance time | |
| `exp` | Expiry time | Max 1 hour; 15 minutes RECOMMENDED |
| `jti` | Unique identifier | |
| `consent_id` | Consent record ID | Traceable to root consent event |
| `credential_handle` | Opaque string | References Vault entry; MUST NOT be the credential itself |

`client_id` and `act.sub` name the same current actor. `client_id` follows the adopted AIMS Section 10.3 convention (acting agent in `client_id`, delegating principal in `sub`); `act` adds the RFC 8693 history trail so a verifier can tell the current actor from prior actors without a second claim set. The two MUST agree; a token in which they differ is malformed.

`client_id` keeps the meaning [RFC9068](https://www.rfc-editor.org/rfc/rfc9068.html) Section 2.2 takes from [RFC8693](https://www.rfc-editor.org/rfc/rfc8693.html) Section 4.3: the client that requested the token. The DS therefore issues a Delegation Token only to the agent it names. For a child token the receiving agent is the requester ([Sub-Delegation Exchange](#sub-delegation-exchange)), so the authenticated requester, `client_id`, and `act.sub` are one party at every hop.

### Capability Structure

Capabilities are expressed as RFC 9396 `authorization_details` objects. This example authorizes reading one Drive file:

```json
{
  "type": "cred_delegation",
  "provider": "google",
  "operations": ["drive.files.get"],
  "resources": ["file:abc123"],
  "expires": "2027-01-28T22:00:00Z"
}
```

The DS MUST validate that requested sub-delegated capabilities are equal to or narrower than the parent's effective capabilities. It MUST establish containment under the selected operation and resource vocabulary before issuance. The example matches one file identifier. A capability with an `expires` time ceases to authorize exercise at that time. The DS MUST bound a child's capability expiry by the effective expiry of its parent's corresponding authority.

Numeric and enumerated ceilings are carried in `delegation_constraints` ([Constraint Ceilings](#constraint-ceilings)).

### Constraint Ceilings

A Delegation Token MAY carry a `delegation_constraints` claim: an array of objects, each with a REQUIRED `key` naming the constrained dimension and exactly one typed constraint value. The shape and the type vocabulary are those of Section 4.2 of [ASOR](https://datatracker.ietf.org/doc/html/draft-asor-wimse-agent-delegation-chain-03), so that a Cred receipt chain and an Asor Delegation Chain can be checked by the same subsumption code:

- `max` (number): the quantity MUST NOT exceed it.
- `min` (number): the quantity MUST NOT be less than it.
- `one_of` (array): the value MUST be a member.
- `not_one_of` (array): the value MUST NOT be a member.
- `prefix` (string): the value MUST have it as a prefix.
- `rank` (number or label): position in an ordered enumeration; the value's rank MUST NOT exceed the constraint's. A label-valued `rank` carries its enumeration in an `order` member, least to most permissive, as in [ASOR](https://datatracker.ietf.org/doc/html/draft-asor-wimse-agent-delegation-chain-03) Section 4.2.
- `max_lifetime` (number): the sum of the quantity over every exercise under the token MUST NOT exceed it.
- `max_subtree` (number): the sum of the quantity over every exercise under the token and its descendants MUST NOT exceed it.

```json
"delegation_constraints": [
  { "key": "max_rows", "max": 5000 },
  { "key": "region", "one_of": ["us", "eu"] },
  { "key": "egress", "rank": "none",
    "order": ["none", "internal", "any"] }
]
```

Parsing is fail-closed. A constraint object is closed: its members are `key`, one type member, and any member that type defines (`order` for `rank`). An entry with no type member, more than one, any other member, a malformed value, or a (`key`, type) pair repeated within the array makes the whole claim malformed, and a token with a malformed `delegation_constraints` claim is invalid before any subsumption is evaluated. A constraint of a type the DS does not implement is not malformed for that reason alone; it is carried, and it is never treated as absent. A verifier that encounters an unknown constraint type MUST treat the action as denied (fail closed), never as unconstrained, as in Section 4.2 of [ASOR](https://datatracker.ietf.org/doc/html/draft-asor-wimse-agent-delegation-chain-03).

Subsumption follows Section 4.3 of [ASOR](https://datatracker.ietf.org/doc/html/draft-asor-wimse-agent-delegation-chain-03): for every constraint in the parent, the child MUST carry a constraint under the same `key` and the same type whose admissible set is a subset of the parent's (`max` no greater, `min` no smaller, `one_of` a subset, `not_one_of` a superset, `prefix` extending the parent's prefix, `rank` no higher). A constraint present in the parent and absent from the child means the child is unbounded on that dimension, which is wider, and the DS MUST refuse to issue the child. The child MAY add constraints the parent does not carry. When a sub-delegation request omits `delegation_constraints`, the DS inherits the parent's ceilings into the child unchanged.

A DS or verifier that does not implement the type of a constraint present in the parent cannot evaluate subsumption for it. It MUST treat the child as not subsumed unless the child carries a constraint with the same `key` and type whose JCS serialization [RFC8785](https://www.rfc-editor.org/rfc/rfc8785.html) is byte-identical to the parent's, and even then any exercise under that constraint is denied, as at step 8 of Section 6 of [ASOR](https://datatracker.ietf.org/doc/html/draft-asor-wimse-agent-delegation-chain-03) (outcome `unknown_constraint` in Table 2 of that draft).

Two constraints with the same `key` and different types, such as a `min` and a `max` forming a range, are evaluated independently. A label-valued `rank` without `order`, or whose label is not a member of `order`, is malformed. A child's `order` MUST be identical to its parent's for the same `key`; a verifier reads the ordering from the token and needs no registry entry per key.

`max`, `min`, `one_of`, `not_one_of`, `prefix`, and `rank` bound each exercise and are checked offline by any holder of the chain. `max` is per exercise only; a producer MUST NOT express a cumulative bound with it. The type, not the `key`, states whether a bound is per exercise or cumulative: a verifier gives a `key` name no meaning, so it cannot detect a `max` that its producer meant as a running total. A `max` on a quantity that exists only as a running count, such as a count of calls, bounds nothing, since each exercise contributes one; such a count is bounded with `max_lifetime` or `max_subtree` (Section 4.2 of [ASOR](https://datatracker.ietf.org/doc/html/draft-asor-wimse-agent-delegation-chain-03)). The DS defines what quantity each key it issues measures, so it is the party that can enforce this: a DS MUST NOT issue a token, including a child requested in a sub-delegation, that carries a `max` on a key it meters as a running count. `max_lifetime` and `max_subtree` name cumulative bounds: a verifier holding only the chain checks that a child's cumulative bound is no wider than its parent's, but two holders of the same chain cannot both decrement a running total correctly without a shared writer. One authoritative writer for each bound MUST check and reserve the cumulative total atomically at admission ([Durable Exercise Admission](#durable-admission)). The claim carries the bound. The accounting authority maintains the total.

<a id="chain-integrity"></a>

### Delegation Chain Integrity

To bind each delegation to its verified context, each delegation hop MUST produce a signed delegation receipt containing: the parent DT's `jti`, the child DT's `jti`, the delegating agent's DID, the receiving agent's DID, the root delegated subject (the outer `sub`), the attenuated capability set, and any source identity evidence recorded for the receiving agent (see [Workload Authorization Grant Composition](#wag-composition)). The DS signs the receipt and records its content identifier in the child DT's `prf` array. Chain verification traces `prf` links back to the root consent event.

At every hop, the DS MUST re-verify the parent token and its signed receipt chain, including issuer trust, signatures, expiry, DPoP binding, and revocation state, before issuing a child. It MUST establish that the delegator currently holds the authority being delegated and is allowed to delegate it. Signed provenance alone does not establish either condition. If a required authority or freshness check cannot be completed, the DS MUST NOT issue or exercise the child on the basis of that unresolved input.

Authority MUST remain equal or narrow monotonically: the child's operations and resources MUST be contained in the parent's effective authority, and its constraint ceilings MUST be subsumed by those of the parent as specified in [Constraint Ceilings](#constraint-ceilings). Containment is the per-hop admission check. Where independent policies constrain the same action, their intersection MUST be order-independent; an unrecognized or unevaluable constraint MUST NOT be silently discarded. A child's lifetime MUST NOT exceed the remaining lifetime of the parent or the applicable consent grant.

For this on-behalf-of delegation profile, each child MUST preserve the root delegated subject in outer `sub` and name the receiving, current actor in `act.sub`. Prior actors MAY be represented using nested `act` as defined in RFC 8693 Section 4.1. Nested actors provide historical attribution only and MUST NOT be used independently to authorize an action. The DS's signed receipts MUST bind the subject and current actor attribution to the parent and child token identifiers and the effective capability set. Actor attribution is attested per hop, not re-derived downstream: each hop's receipt records the `act` value the DS verified at that hop together with the time it was verified, and a verifier reconstructing the chain composes those attestations rather than inferring a prior hop's actor from a later token. The `act` claim is the attribution carrier, not proof of authority or a replacement for signed receipts.

The DS SHOULD keep, for each hop, an audit record distinct from the receipt that identifies the receipt links, the grant and policy inputs evaluated, their as-of times and validity horizons, the decision, and any failed or unresolved check with a reason. The shape of that record is deployment-defined; verifier-side companion work may standardize it. A verifier MUST have authenticated evidence sufficient to reconstruct the chain to root consent, including the per-hop authority narrowing and subject/actor bindings; raw upstream credentials need not be forwarded. A valid receipt chain does not establish that issuer standing or consent remains current. Required freshness and revocation checks remain separate from chain reconstruction.

#### Sub-Delegation Exchange

A child exchange has two steps:

1. Authorization. The delegator MUST present its parent DT with fresh DPoP, identify the receiving Agent and specify the requested authority. The DS MUST verify current delegation authority and bind the grant to the parent evidence, verified root Subject, recipient DID, authorized constraints, child identifier and short expiry. The DS signs the child receipt and returns a single-use grant bound to that receipt.
2. Issuance. The recipient MUST authenticate as itself and present the grant as `subject_token`, its own endpoint-bound actor assertion as `actor_token`, and a fresh DPoP proof from the key that will be used at exercise. The DS MUST match the authenticated recipient and proven key to the grant and receipt, recheck current consent, policy and every ancestor's status, and refuse redemption if required evidence is unavailable. It MUST preserve the bound child identifier, Subject, grant lineage and authorized ceilings. The receiving actor is named in `client_id` and `act.sub`, with the delegator recorded for attribution and `cnf` bound to the proven recipient key.

The DS MUST allow at most one issuance for a grant, including under concurrent redemption or recovery. An unused grant presented outside its expiry, a consumed grant and a mismatched recipient MUST be refused. Where outcome recovery is offered, the DS MUST correlate the grant with a single durable issuance outcome and disclose it only to the same currently authorized recipient under fresh proof. An uncertain response gives no basis to mint a second child. The grant's interoperable token-type identifier and the recovery interface remain open.

<a id="native-root"></a>

### Native Root Issuance

Native issuance at the DS is the baseline. For the native DID profile, the DS MUST require the actor assertion and fresh DPoP on root and applicable backchannel authorization requests. The DS MUST resolve the verified Subject, current actor and holder key, establish current local consent and Permission for the enrolled provider account, and issue only the intersection of the requested authority, those policies and the current provider grant. The DS MUST record a stable local grant identifier and signed lineage to the consent evidence. Reissuance continuing the same grant keeps that identifier while each DT has its own `jti`.

The OAuth client is separately authenticated when the chosen profile requires client authentication. Where the client and actor coincide, the DS verifies that binding explicitly. A typed external root exchange would need a named issuer, independently authenticated client, holder binding, explicit subject and scope mapping and current status. This revision defines native issuance and the child exchange above. A foreign chain can be checked under [Chain-Verifiable Profile](#chain-verifiable-profile) as evidence.

### Chain-Verifiable Profile

The Delegation Tokens defined above are verified by the DS that issued them, with its receipt chain. Some tokens must instead be verified by a party that is not that DS and holds only the chain: a resource server or another server checking authority offline, or any verifier handed a token a user minted directly with no DS involved. Such tokens use the Delegation Chain format of [ASOR](https://datatracker.ietf.org/doc/html/draft-asor-wimse-agent-delegation-chain-03) unchanged: exactly one `authorization_details` entry, of type `agent_delegation`, carrying `scopes` and `constraints` inside it, with `sub` naming the principal at every hop, `client_id` naming the acting agent, `cnf`, `par_hash`, `del_depth`, and `del_max_depth` as that draft defines them. This document does not redefine that format, and a token under this profile is checked with the algorithm of Section 6 of [ASOR](https://datatracker.ietf.org/doc/html/draft-asor-wimse-agent-delegation-chain-03).

Cumulative ceilings (`max_lifetime`, `max_subtree`, and any running spend total) are enforced only where a single writer holds the total, as the DS does in [Constraint Ceilings](#constraint-ceilings). A verifier away from the DS enforces the per-exercise ceilings and checks that a child's cumulative bounds are no wider than its parent's. It permits an action under a cumulative constraint only if it holds the running total that constraint is measured over, or a component that holds that total, such as the issuing DS, authorizes the action; otherwise it denies, as step 8 of Section 6 of [ASOR](https://datatracker.ietf.org/doc/html/draft-asor-wimse-agent-delegation-chain-03) requires. Separate verifiers that each see only some of the exercises do not between them hold the total.

When a DS issues a token under this profile:

- The token MUST conform to [ASOR](https://datatracker.ietf.org/doc/html/draft-asor-wimse-agent-delegation-chain-03). It MUST NOT carry a `cred_delegation` detail or a top-level `delegation_constraints` claim, since [ASOR](https://datatracker.ietf.org/doc/html/draft-asor-wimse-agent-delegation-chain-03) rejects any second detail.
- Its lifetime MUST NOT exceed 1 hour, the cap on a Delegation Token ([Token Lifetime](#token-lifetime)).
- Each permitted operation on a resource is expressed as a scope string. Section 4.1 of [ASOR](https://datatracker.ietf.org/doc/html/draft-asor-wimse-agent-delegation-chain-03) classifies a scope as literal, wildcard, or opaque by its bytes, not by who issued it, so a provider-issued string such as `crm.read` is a literal scope that a parent's `crm.*` covers. The DS MUST choose each scope string so that, under that classification, it admits no more than the capability it maps. The mapping from the capability the DS holds to those scope strings is deployment-defined, and the DS MUST record it in the receipt for the hop.
- The DS signs a delegation receipt for the hop as in [Delegation Chain Integrity](#chain-integrity) and records the token's `jti` in it. It does not add `prf`, `consent_id`, or `credential_handle` to the token, which [ASOR](https://datatracker.ietf.org/doc/html/draft-asor-wimse-agent-delegation-chain-03) does not define; the receipt chain held by the DS remains the evidence that ties the token to consent.
- The DS MAY accept at its exercise endpoint ([Exercise Flow](#exercise-flow)) a token it issued under this profile, resolving the credential and consent from the receipt recorded under the token's `jti`.

When a DS is presented with a token under this profile that it did not issue, it MAY verify the token per Section 6 of [ASOR](https://datatracker.ietf.org/doc/html/draft-asor-wimse-agent-delegation-chain-03) and evaluate the authority it carries with the scope grammar and subsumption rules of [Constraint Ceilings](#constraint-ceilings). Verifying such a token does not make it the parent of a Delegation Token. This revision does not define how a DS accepts a token it did not issue as the root of its own chain, or how a chain continues from a DS-issued token into hops minted without a DS; that composition is left to a later revision.

## Credential Wrapping

### Exercise Flow

The Agent presents a DT and DPoP proof to the gateway's `/exercise` endpoint. Before admitting the request, the gateway MUST verify the token signature, issuer, intended gateway audience, holder key, expiry and proof, including `ath` and the request commitment in [DPoP Binding](#dpop-binding). The DS MUST issue the DT for one intended gateway audience. The gateway MUST obtain current authority from the DS, including the applicable consent, grant, Permission and ancestor status. It MUST resolve the typed operation and target against a versioned allowlist, check the request against the effective capabilities and evaluate all applicable ceilings. It MUST refuse a request if required authorization, mapping, replay, accounting or audit state cannot be evaluated.

The gateway MUST recheck live authority and expiry at the point of dispatch admission, including after local queueing. Only then does it obtain the credential from its vault, send the authorized provider request and disclose the authorized result. The gateway MUST prevent upstream credentials and unauthorized response fields from reaching the Agent.

### Proxy Semantics

The Agent supplies an operation identifier, resource and operation-specific parameters. The gateway MUST resolve these to an authorized provider account, destination and request through its pinned mapping. It MUST restrict forwarded headers, refuse redirects outside the authorized destination policy and prevent credential reflection through responses. Provider access tokens are attached only at the trusted outbound boundary.

The existing typed GitHub issue read illustrates the boundary. An additional candidate is `github.issues.list` for a single explicitly bounded page in one repository. A profile enabling that operation MUST bound page size before dispatch and treat pagination as a separate authorized operation. This document assigns no generic typed provider-write interface.

<a id="durable-admission"></a>

### Durable Exercise Admission

A deployment using cumulative ceilings MUST maintain durable accounting for every applicable bound with one authority per bound. `max_lifetime` covers exercises under the named token and `max_subtree` covers the named token and its descendants. A grant-wide bound is an additional account keyed by the stable issuer- and tenant-scoped grant identifier. Grant-wide spend MUST survive reissuance, holder rotation and narrowing of the same grant. An independently authorized new grant or explicitly authorized amendment is needed to add allowance.

In the durable admission profile, the gateway MUST bind the supplied logical operation ID to the tenant, Subject, current actor, gateway and stable grant. It MUST store a fingerprint of the operation version, target, parameters and effect-relevant request inputs. A repeated ID with different inputs MUST be refused. A repeat with matching inputs is eligible to retrieve recorded status or an authorized stored result under fresh proof and current disclosure policy. The gateway MUST retain admission records or tombstones through the declared retry window to prevent a second admission for the same logical operation.

The accounting authority MUST reserve against all applicable bounds atomically with the admission decision. The gateway MUST persist the operation and a single dispatch claim before any possible send, including under concurrency, restart or failover. It MUST refuse new admission if the required durable state is unavailable. A same-host SQLite deployment can provide this contract using shared transactional state on one host. Cross-host claims require a shared transactional backend and verification of failure and recovery behavior in that topology.

Measure metered quantities at the gateway or through authenticated provider evidence. A response-side limit after dispatch bounds disclosure. A limit on upstream consumption requires a bounded provider operation or a provider-side reservation. The gateway MUST record a response withheld under policy independently of any observed provider effect.

<a id="exercise-outcomes"></a>

### Dispatch, Retry and Outcomes

The gateway MUST distinguish refusal before any possible send, dispatch or upstream acceptance, an observed terminal outcome, and an indeterminate outcome. It MAY release a reservation once durable evidence establishes that no dispatch was possible. After a possible send, a timeout, unavailable finalization or lost response MUST leave an unresolved outcome attached to the original claim and reservation until reconciled. The gateway MUST keep authoritative provider evidence distinct from its own observations.

A retry under the same logical operation ID uses fresh proof and the same intent. A known pre-dispatch failure may be retried under fresh admission. After a possible send, recovery uses authoritative provider status or the provider's documented deduplication contract. Any resend MUST obey that contract and current authority. Operations whose effects cannot be recovered are outside this durable effectful profile. A later independent read starts a new operation and charge. An admitted or completed operation can remain undisclosable when the Subject's current policy denies result access.

<a id="native-rs"></a>

### Native Resource Server Support (Future)

A future direct-presentation profile could issue an audience-bound access token for a Provider using [RFC8693](https://www.rfc-editor.org/rfc/rfc8693.html). The lifetime of any token issued for that purpose MUST NOT exceed 1 hour or the remaining lifetime of the source DT. The Provider would own live admission, status and accounting for that path. This revision defines brokered exercise.

## Revocation

The issuer MUST invalidate the named delegation and all descendants as one logical authority change, and record its effective time. For any subsequent dispatch admission that observes the change, the gateway MUST refuse an exercise under that authority with HTTP 401 and `delegation_revoked`. Required authority that is unavailable or too stale for the declared admission policy MUST stop new admission. A deployment claiming a time bound MUST state the covered issuer, gateway, topology, observation point and freshness contract, and verify the bound there.

**Revocation endpoint** `DELETE /delegation/{jti}`

The response MUST include `revoked_count`, the number of newly invalidated tokens. That count describes issuer state. Dispatch, provider effect and closure require separate records. A gateway check before release to the sender cannot make an upstream effect atomic with revocation. Stronger closure claims require positive evidence or confirmed exclusion for each named effect and sink. Already-admitted operations follow [Dispatch, Retry and Outcomes](#exercise-outcomes).

Offline chain verification or a cached status entry has only its declared freshness. The DS's guarantees apply to its own issuance and covered gateway admission. An off-path enforcement point with no fresh status may continue to honor a still-valid token until expiration. A DS-issued token under [Chain-Verifiable Profile](#chain-verifiable-profile) carries the one-hour bound in [Token Lifetime](#token-lifetime). Enforcement across administrative domains needs a separate status and admission contract.

## Consent Flow

### CIBA-Derived Agent Consent

When an Agent requests a delegation that exceeds pre-authorized policies, the DS initiates a CIBA [OIDC-CIBA](https://openid.net/specs/openid-client-initiated-backchannel-authentication-core-1_0.html) backchannel authentication request to the Subject. The Subject approves or denies on their registered device. On approval, the DS issues the Delegation Token. The Agent polls or receives a push notification when the token is available.

<a id="verified-subject"></a>

### Verified Subject and Strict Browser Approval

The DS MUST resolve the Subject from authenticated issuer- and tenant-scoped identity and map it to exactly one local provider account. A caller-supplied subject is a consistency check. Missing, ambiguous, stale or mismatched mapping MUST prevent strict issuance or exercise. The DS MUST look up an explicit Permission scoped to the verified Subject, actor and provider or connection, persist the authorizing lineage, and recheck current Permission, consent, connection and status on reuse, child issuance, redemption and exercise. The strict child flow MUST verify the authorizing grantor Permission as well as the recipient's applicable authority. Operators enabling strict lineage MUST reissue older handles and receipts whose authorizing Permission cannot be established and refuse such unreissued artifacts on the strict path.

In the strict browser approval profile, the approval service MUST authenticate the approving user with a configured OpenID Provider, validate the OIDC authentication response ([OIDC-CORE](https://openid.net/specs/openid-connect-core-1_0.html)), and bind the verified issuer and subject through an enrolled mapping to the pending request before recording a decision. The decision endpoint MUST verify CSRF protection bound to the authenticated browser session and pending request. Admin approval, if configured, uses a separate authenticated role. Poll redemption MUST recheck the bound Subject, current approval and the same sender key used to initiate the request.

An independently enrolled approval key can provide additional evidence about the exact grant. In the illustrative canonical grant construction, G is the validated JSON grant, C is its UTF-8 JCS representation ([RFC8785](https://www.rfc-editor.org/rfc/rfc8785.html)), and D is SHA-256 over the UTF-8 label `cred.grant.approve.v1`, a single zero octet, and C. In the JWS variant, C is the payload and the key signs the JWS Signing Input ([RFC7515](https://www.rfc-editor.org/rfc/rfc7515.html)). In the WebAuthn variant, D is the challenge and the credential signs the WebAuthn assertion input ([WEBAUTHN](https://www.w3.org/TR/webauthn-3/)). The DS can record D as a grant commitment. A verified OIDC login and DS-signed approval record attest to server-observed approval. Independent approval evidence additionally depends on the key enrollment and approval ceremony. This example assigns no new approval wire profile.

### Consent Records

The DS MUST store an immutable record of each consent event, including: Subject identifier, Agent DID, capabilities granted, grant time, expiry, and the full delegation chain context at time of consent. Records and required lineage MUST be retained for at least 90 days and for as long as dependent grants can be used. Historical verification terms for durable receipts are governed by [Durable Receipts](#durable-receipts).

The DS MAY make consent conditional on evidence, bound to the consent event, that a verified, accountable principal stands behind the Subject. The evidence comes from an issuer that the DS accepts and states the assurance at which that issuer established the principal. Where the DS requires such evidence, the consent record MUST also include a reference to it: the issuer, the stated assurance, and a value that only the issuer, or a party the issuer names, can resolve to the principal under a resolution process the issuer publishes. The consent record MUST NOT include any other value from that evidence. This document does not define the form of the evidence or of the reference.

### Re-Consent Triggers

Consent MUST be re-requested when:

1. an Agent requests broader capabilities than previously granted
2. the grant has expired
3. a verified change of operator, or a DID change under the Agent Lifecycle rules, requires fresh authorization
4. a security event triggers policy re-evaluation

<a id="link-txn"></a>

### Transaction Context for Enrolled Link Agents

For explicitly enrolled Link agents, the DS and gateway MUST require a valid, proof-bound Txn-Token ([TXN](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-transaction-tokens-11)) at issuance and every brokered exercise. They MUST verify issuer, type, expiry, trust-domain audience, and binding to the exact token header under the selected workload proof. They MUST resolve the transaction Subject through the registered client mapping, match the verified Subject and current connection, and intersect the transaction scope with the live grant, Permission and operation policy. Autonomous transactions, unavailable authority or policy, unmapped subjects or scopes, and unbound or stale proofs MUST prevent admission. The DT and DPoP proof continue to bind exercise to the Agent. The DS MUST refuse sub-delegation under this profile. Administrative revocation is independent of transaction context.

At first enrollment the operator MUST drain and reissue affected handles and verify a coordinated policy revision and live authorization across serving instances before admitting strict traffic. Every enrolled instance MUST refuse strict admission when its required policy is unavailable.

### Cross-App Access

A deployment can act as the requesting OAuth client for one configured Identity Provider and Resource Authorization Server pair under ID-JAG -06 ([ID-JAG](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-identity-assertion-authz-grant-06)). It authenticates as a registered client to the Identity Provider's token endpoint and exchanges the verified login-context assertion for an ID-JAG using [RFC8693](https://www.rfc-editor.org/rfc/rfc8693.html), with the configured Resource Authorization Server audience and any applicable resource and scope parameters. It independently authenticates to the Resource Authorization Server and presents the ID-JAG there as a [RFC7523](https://www.rfc-editor.org/rfc/rfc7523.html) JWT authorization grant. The Identity Provider issues the ID-JAG. The Resource Authorization Server validates it and decides the access token's authority.

A client enabling this profile MUST verify issuer and subject binding, use separately configured client registrations and endpoints, and apply the audience, resource, scope, token type and expiry checks of [ID-JAG](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-identity-assertion-authz-grant-06) at their respective boundaries. OAuth JWT client authentication, when selected, follows [RFC10070](https://www.rfc-editor.org/rfc/rfc10070.html) independently at each endpoint. The requesting client MUST retain the identity assertion, ID-JAG and provider token within its acquisition and gateway custody boundary. Native agent issuance remains a separate local decision, restricted to the verified tenant, Subject, connection and effective provider scope. The client MUST distinguish the OAuth errors for each exchange, including conditions that require fresh user authentication. This is a client-side upstream acquisition role. It supplies no external delegation root or substitute for local subject authorization.

The individual IETF AAuth proposal ([IETF-AAUTH](https://datatracker.ietf.org/doc/html/draft-hardt-oauth-aauth-protocol-11)) and the OpenID AAuth effort ([OPENID-AAUTH](https://openid.net/announcing-the-agent-auth-aauth-working-group/)) use different work streams. A future bridge would need a named interoperating peer and a profile that assigns identity, authority and accounting at its boundary.

<a id="audit-checkpoints"></a>

### Audit Events and Checkpoints

The DS, gateway and accounting authority MUST record their own authority, admission, dispatch and outcome facts at the respective transition. Required lifecycle records or durable outbox entries MUST commit with the state transition. The dispatch record MUST be durable before a possible send. A failure after possible dispatch MUST preserve the known operation state for reconciliation. Separate effective, observation and recording times, and append corrections referencing the original event.

A strict export MUST identify its schema version, issuer-scoped event ID, authenticated actor and Subject references, tenant, grant and lineage, relevant policy and freshness, and the recorded decision or outcome and reason. Include the stable operation and budget references where applicable. An authenticated recipient may receive audience-scoped identifiers. Implementations MUST exclude secrets, proof credentials and raw provider bodies from export. If an export uses a resumable at-least-once stream, the receiver MUST deduplicate by authority and event ID, and the exporter MUST identify when a cursor is unavailable.

A strict export MUST have an externally held checkpoint. To claim independently verifiable history, the verifier MUST authenticate that checkpoint and check the exported history against it under the declared freshness and custody policy. A deployment-local integrity check can report its own chain and coverage. It supplies local evidence of integrity through the recorded head.

<a id="impl-status"></a>

## Implementation Status

Note to the RFC Editor: please remove this section and the reference to [RFC7942](https://www.rfc-editor.org/rfc/rfc7942.html) before publication.

This section records the status of known implementations of the protocol defined by this specification at the time of posting of this Internet-Draft, and is based on a proposal described in [RFC7942](https://www.rfc-editor.org/rfc/rfc7942.html). The description of implementations in this section is intended to assist the IETF in its decision processes in progressing drafts to RFCs. Please note that the listing of any individual implementation here does not imply endorsement by the IETF. Furthermore, no effort has been spent to verify the information presented here that was supplied by IETF contributors. This is not intended as, and must not be construed to be, a catalog of available implementations or their features. Readers are advised to note that other implementations may exist.

According to [RFC7942](https://www.rfc-editor.org/rfc/rfc7942.html), "this will allow reviewers and working groups to assign due consideration to documents that have the benefit of running code, which may serve as evidence of valuable experimentation and feedback that have made the implemented protocols more mature. It is up to the individual working groups to use this information as they see fit".

### Cred SDK

**Implementer**

Kieran Sweeney (author of this document)

**Location**

https://github.com/cred-ninja/sdk/tree/b2433a922c72241aeab58efe06dde92b9434c5ea (2.3.0 source snapshot, 2026-12-05)

**License**

Apache-2.0

**Language**

TypeScript (Node.js) and Python clients. The server is implemented in TypeScript.

**Maturity**

Experimental. The observations below describe the named source snapshot and its existing conformance evidence. The snapshot implements parts of this protocol; available endpoints and claim layouts can differ from the strict profiles.

**Contact**

kieran@kierans.net

**Native issuance and identity.** The SDK emits Ed25519 `did:key` identities and the server verifies Ed25519 and P-256. The server's root and backchannel endpoints verify supplied endpoint-bound actor assertions and can require them in addition to the normal authentication and DPoP checks. Sub-delegation and exchange use endpoint-bound `actor_token` assertions. The strict verified-subject and subject-scoped Permission controls are opt-in for ordinary traffic. Older ordinary handles and receipts without complete Permission lineage require reissue under the strict subject-scoped profile. The ordinary compatibility flow remains available. WIT with WPT -02 or HTTP Signature -08 uses opt-in external identity mappings. Tailscale transport identity is local and exercise has no fresh WhoIs requirement in this snapshot.

**Tokens, chains and exercise.** The server advertises protocol version 0.1.0 and issues `dt+jwt` tokens with actor, subject, consent, proof, capability and opaque credential references. Its DT format lacks the intended gateway audience claim of this revision. A child can be issued by a compatibility call or by redeeming a short-lived single-use grant. Recipient DPoP at grant redemption depends on server policy. The server uses process-local state for opaque grants, CIBA approvals and Cred proof replay. It issues native Asor-format chains and verifies parent chains. Brokered DT exercise uses `POST /api/v1/use`; `POST /exercise` accepts the typed `github.issues.get` operation for a repository and issue number. Both verify request proof and use the same broker path. The SDK uses a SHA-256 JCS request-body commitment in DPoP (`cred_req`) over its own request structures. The capability catalogue supports repositories and exact Drive files, and the ordinary path checks capability-level expiry at issuance and exercise. Typed issue listing and exercise of Asor-format tokens are unavailable. The snapshot offers an opt-in, single-process DPoP nonce challenge for brokered exercise. The profile is disabled by default.

**Consent, custody and accounting.** The CIBA-derived flow provides polling, key binding and consent gating. Its built-in browser approval relies on a signed bearer link. The strict OIDC/CSRF browser approval profile is absent. Configured external backchannel polling verifies the provider's `id_token` signature, issuer, client audience, subject and time. SQLite consent purging enforces the retention floor and preserves consent records referenced by live delegations, including older records without an expiry. Provider credentials remain in the broker for brokered exercise. Separately configured legacy raw-token routes exist in this source. The broker measures and enforces operation constraints, including cumulative limits under its supported ledger, with live revocation checks before dispatch. This does not establish the durable operation-ID, settlement or cross-host profile. Local audit integrity and revoke events are available. Externally checkpointed strict export is a separate profile.

**Link and XAA.** Brokered Link uses DPoP and live connection, client, grant and Permission enforcement. Link supports revoking a single bound delegation and its descendants under the Link client control path. Configured Link trust domains can require a proof-bound Txn-Token. Link custom ceilings and strict Link sub-delegation are unavailable. The opt-in XAA adapter acts as the requesting client for one ID-JAG -06 IdP and Resource Authorization Server pair. It uses vault custody and ordinary brokered root exercise in a controlled loopback profile for one configured `/documents` resource. XAA CIBA approval and XAA child issuance are unavailable. The compatibility evidence uses local test peers, with no hosted interoperability result.

**Receipt algorithms and test scope.** The server and clients use classical signing and verification. The TypeScript and Python receipt helpers expose local algorithm allowlists, with the Ed25519 `EdDSA` path as their supported compatibility format. The optional durable receipt formats and ML-DSA profile below are new design text. The source snapshot has no implementation of either. The earlier public native Asor vector run at SDK commit `42b39f4` passed 35 of 35 -02 vectors and 36 of 36 -03 vectors. The older claim-mapped runner at the same commit measured 20 passes for -01, and 21 passes and 4 failures for each of -02 and -03, with 10 and 11 gaps respectively. These historical results use different verification paths over fixed vectors. They cover neither live holder and status checks nor HTTP conformance. The pinned results and runners are at https://github.com/cred-ninja/protocol/tree/main/conformance/asor-delegation-chain.

## Security Considerations

### Confused Deputy Mitigation

Capability-shaped tokens eliminate ambient authority. An adversarially-prompted agent cannot widen its own capabilities since attenuation is DS-enforced. OAuth access tokens are ambient authority: any code holding the token exercises its full scope. For adversarially-promptable agents, this is a structural exploit vector. Cred delegation tokens are operation-bound, resource-specific, and constraint-bearing, following the principle that designation should equal authority [CONFUSED-DEPUTY].

<a id="splicing"></a>

### Delegation Chain Splicing

The receiver MUST validate signed parent and child linkage within their verified delegation context. The `prf` references identify receipt evidence. Authorization depends on the verified evidence, current holder and live policy in [Delegation Chain Integrity](#chain-integrity) and [Sub-Delegation Exchange](#sub-delegation-exchange).

### DPoP Binding

A gateway MUST verify a fresh [RFC9449](https://www.rfc-editor.org/rfc/rfc9449.html) proof, including `htm`, `htu`, `ath` on token presentation and a nonce when required by the selected DPoP policy. Token and proof MUST be bound to the same key. RFC 9449 protects method, URI and token presentation. For JSON exercise, this profile adds a protected proof-payload claim `cred_req`. Its value is the unpadded base64url SHA-256 digest of the UTF-8 JCS form of the complete exercise request object ([RFC8785](https://www.rfc-editor.org/rfc/rfc8785.html)). The gateway MUST reject invalid or ambiguous JSON, including duplicate member names, before canonicalization and compare the computed digest before dispatch. The operation ID, target, parameters and all caller-controlled effect-relevant inputs MUST be inside the committed object. This commitment binds the request to the proof. Current authorization and the operation record govern admission and retry independently.

### Prompt Injection Containment

Because the underlying credential is never delivered to the Agent, a successful prompt injection attack on the Agent cannot exfiltrate it. That does not cover the DS itself ([Trusted Delegation Server and Gateway](#trusted-ds)) or a credential that an upstream response reflects or mints. The agent can only exercise capabilities already granted in its DT, and only via the DS `/exercise` endpoint. The blast radius of a compromised agent is bounded by its current DT's `authorization_details`.

### Chain Depth Limits

Implementations SHOULD enforce a maximum delegation chain depth of 5. Unbounded sub-delegation creates exponential revocation cascades and audit complexity.

### Token Lifetime

The default DT lifetime of 15 minutes limits the blast radius of any single token compromise. Implementations MUST NOT issue DTs with a lifetime exceeding 1 hour. The same cap applies to a token a DS issues under [Chain-Verifiable Profile](#chain-verifiable-profile) and to an access token it issues by exchange ([Native Resource Server Support (Future)](#native-rs)), so that a token used away from the DS outlives a revocation by at most 1 hour ([Revocation](#revocation)).

### Model Identity and Substitution

The `agent_model` claim is self-asserted. A credential valid for an agent remains valid if the operator substitutes the underlying model, a threat class raised against the AIMS predecessor framework in March 2026. Verifying model identity requires attestation of the agent runtime and is out of scope for this document. Deployments that need it should treat these claims as advisory policy input, not proof, and look to remote attestation work in the RATS WG.

### Long-Term Evidence

Classical receipt signature verification requires historical trust and an explicit reliance window. A signed receipt is evidence of an issuer's historical assertions. It does not confer current authority or prove a provider effect. Deployment retention SHOULD cover the declared dispute and audit term. Apply [Durable Receipts](#durable-receipts) when relying on a durable receipt.

### Durable Receipts

A durable receipt is a signed evidence artifact, separate from the DT, DPoP proof and upstream token. An issuer supporting durable receipts MUST publish the relying context, historical verification term and eligible trusted verification material to enrolled relying parties before signing. The term MUST be derived from the documented dispute and audit retention policy. The issuer and verifier MUST preserve the original receipt bytes, policy and historical key eligibility for the agreed term, including applicable time and compromise evidence. A verifier MUST distinguish verified, invalid and indeterminate evidence under that policy. Missing required historical key, timestamp or status evidence MUST prevent a verified historical assertion.

<a id="durable-classical"></a>

#### Classical Version 1

The protected Compact JWS header ([RFC7515](https://www.rfc-editor.org/rfc/rfc7515.html)) MUST contain `typ` equal to `cred-durable-receipt-v1+jwt`, a configured fully specified `alg` of `Ed25519` or `ES256`, and a `kid` that identifies a receipt-signing key uniquely within the issuer. The issuer and verifier MUST scope eligible keys to receipt signing and to enrolled relying parties. Key resolution MUST use locally trusted issuer material. A verifier MUST reject a header that supplies key material or a key location (`jwk`, `jku`, `x5c`, or `x5u`).

The payload is a JSON object. The issuer MUST include the following members:

| Member | Meaning |
|---|---|
| `iss` | Trusted DS issuer identifier |
| `aud` | Single enrolled relying-context identifier |
| `jti` | Unique receipt identifier in the issuer namespace |
| `iat` | Receipt signing time as a NumericDate |
| `grant_id` | Stable grant identifier within issuer and tenant |
| `tenant` | Issuer-qualified tenant context |
| `sub` | Verified Subject in the issuer context |
| `consent_id` | Link to the authorizing consent record |
| `delegation_id` | Identifier of the corresponding DT |
| `act` | Verified current actor attribution, with `sub` naming the actor |
| `cnf` | Object with `jkt` for the verified holder key |
| `authorization_details` | Effective capability array |
| `exp` | Expiry of the recorded delegated authority as a NumericDate |
| `policy_id` | Identity and policy revision for the decision |

The issuer MUST include `delegation_constraints` when ceilings apply. A derived receipt MUST include `parent_hash`, the unpadded base64url SHA-256 digest of the exact ASCII Compact JWS of the parent durable receipt. A root receipt MUST omit `parent_hash`. A verifier MUST validate every required signature and claim under its expected profile, relying context and trust policy, check the parent commitments from the original bytes, and check immutable grant, tenant, Subject and consent linkage and equal-or-narrower authority. A verifier evaluating an expired recorded grant can still verify the historical signature using authenticated time evidence. A claim of live authority requires separate current authorization, status, budget and holder evidence.

<a id="durable-mldsa"></a>

#### Optional ML-DSA Version 1

This profile uses the same payload and Compact JWS construction as [Classical Version 1](#durable-classical). It requires protected `typ` `cred-durable-receipt-mldsa-v1+jwt`, protected `alg` `ML-DSA-44` and an issuer-unique receipt `kid`. The issuer MUST use a dedicated receipt-signing key and distribute its public key as an `AKP` JWK with `alg` and `pub` per [RFC9964](https://www.rfc-editor.org/rfc/rfc9964.html) and [FIPS204](https://doi.org/10.6028/NIST.FIPS.204). The verifier MUST validate issuer, relying context, key purpose, key type, parameter set, algorithm, public key and signature sizes and the exact Compact JWS Signing Input under [RFC9964](https://www.rfc-editor.org/rfc/rfc9964.html) before relying on claims. It MUST apply the version 1 lineage and historical-evidence checks. Any missing or invalid required ML-DSA evidence MUST yield an invalid or indeterminate result according to the verification cause; classical verification is available only as its own configured profile. This profile adds no ML-DSA request proof, DID, access token or transaction token format.

Historical reliance after key retirement requires authenticated historical keys and evidence of when the original signature was made or recorded, under the deployment policy. An authenticated timestamp or independently protected log can supply time evidence. A separate archival policy can anchor a batch of existing classical receipts, with inclusion and renewal evidence. Batch anchoring preserves evidence within that policy. It does not produce individually ML-DSA-signed receipts.

<a id="trusted-ds"></a>

### Trusted Delegation Server and Gateway

The DS is trusted for its identity, policy and authorization decisions. The gateway and vault are trusted with provider credentials, and the Provider is authoritative for provider effects. Co-location concentrates these privileges under one operator. A DS-signed receipt supplies evidence of the server's grant assertion. Independently verifiable Subject approval additionally needs evidence rooted in enrollment outside unilateral DS control and the ceremony described in [Verified Subject and Strict Browser Approval](#verified-subject).

## IANA Considerations

This document requests registration of the following claims in the "JSON Web Token Claims" registry, using the template of Section 10.1.1 of [RFC7519](https://www.rfc-editor.org/rfc/rfc7519.html). For each, the Change Controller is the IETF.

| Claim Name | Claim Description | Specification Document(s) |
|---|---|---|
| `agent_model` | Agent model identifier | [Agent Authentication](#agent-authentication) of this document |
| `agent_operator` | Agent operator | [Agent Authentication](#agent-authentication) of this document |
| `consent_id` | Consent record identifier | [Delegation Token Format](#delegation-token-format) of this document |
| `credential_handle` | Opaque Credential Vault handle | [Delegation Token Format](#delegation-token-format) of this document |
| `delegation_constraints` | Constraint ceilings of a Delegation Token | [Constraint Ceilings](#constraint-ceilings) of this document |
| `prf` | Delegation receipt references | [Delegation Chain Integrity](#chain-integrity) of this document |

The ceiling claim is named `delegation_constraints` because `constraints` is already registered in the "JSON Web Token Claims" registry, by Section 13.3 of [OIDC-FED](https://openid.net/specs/openid-federation-1_0.html), with a different value.

This document requests registration of `Cred-Protocol-Version` ([Protocol Version Negotiation](#protocol-version-negotiation)) in the "Hypertext Transfer Protocol (HTTP) Field Name Registry" defined in Section 16.3.1 of [RFC9110](https://www.rfc-editor.org/rfc/rfc9110.html), with status "provisional".

This revision uses provisional profile identifiers in the durable receipt protected `typ` fields. It also defines the DPoP request commitment claim `cred_req` and durable receipt claims `grant_id`, `tenant`, `delegation_id`, `policy_id` and `parent_hash`. Their final registry and naming treatment is open. The profile reuses the JOSE algorithm identifier `ML-DSA-44` from [RFC9964](https://www.rfc-editor.org/rfc/rfc9964.html).

The following are open for a later revision:

- [RFC9396](https://www.rfc-editor.org/rfc/rfc9396.html) defines no registry for `authorization_details` type values. Section 2 of [RFC9396](https://www.rfc-editor.org/rfc/rfc9396.html) recommends a collision-resistant namespace for types used across servers; this revision keeps the bare `cred_delegation` type and requests no registration for it.
- The delegation grant of [Sub-Delegation Exchange](#sub-delegation-exchange) is redeemed with the [RFC8693](https://www.rfc-editor.org/rfc/rfc8693.html) token exchange grant type. The token type identifier that names the grant in `subject_token_type` is not yet defined. Earlier revisions requested `urn:ietf:params:oauth:grant-type:cred-delegation`, which no part of the protocol uses; this revision withdraws that request.


## Changes from -02

- Clarified equal-or-narrower attenuation, corrected the one-file example and distinguished canonical grant bytes in JWS from the WebAuthn challenge digest.
- Kept the native root baseline and made the recipient, key and grant lineage checks explicit in child exchange. Deferred external root and WAG profiles pending named trust and holder contracts.
- Separated DS authority, in-path gateway custody and dispatch, and provider outcomes. Specified proof-bound exercise, durable accounting and retry, and scoped revocation and audit claims to their observable boundaries.
- Added verified Subject and strict browser approval requirements, policy and handle cutover for enrolled Link deployments, and a description of the XAA requesting-client role.
- Added DID continuity, pinned WIMSE profiles with client-generated HTTP-signature nonces, local transport freshness, historical evidence and an optional ML-DSA-44 durable receipt alongside the classical profile.
- Reconciled implementation status with a named SDK source snapshot and retained the scope and provenance of historical Asor tests.
- Added an optional consent condition on evidence that a verified, accountable principal stands behind the Subject, and the reference to that evidence the consent record then carries.

## Changes from -01
{:numbered="false"}

- [Workload Authorization Grant Composition](#wag-composition): the WAG identity travels only as receipt evidence and MUST NOT be carried in `act`; the -01 allowance for `act` `iss` and `sub` contradicted the `client_id`/`act.sub` agreement rule (Songbo Bu).
- [Delegation Token Format](#delegation-token-format): `client_id` keeps its RFC 8693 Section 4.3 meaning, the requesting client; the DS issues a token only to the agent it names.
- New [Sub-Delegation Exchange](#sub-delegation-exchange): a hop is an authorization step by the delegating agent, which yields a single-use grant bound to the receiving agent, and an issuance step in which the receiving agent performs the token exchange under its own key (Songbo Bu). The DS assigns the child's `jti` at authorization, so the receipt can name it, and re-checks the parent's expiry and revocation at issuance.
- [Constraint Ceilings](#constraint-ceilings) aligned with draft-asor-wimse-agent-delegation-chain-02: label-valued `rank` carries its `order` on the wire, replacing the registered-ordering rule; constraint objects are closed; uniqueness is per (`key`, type), so ranges are allowed; `max` is per exercise only; `max_lifetime` and `max_subtree` added, with the DS as the single writer of their running totals. A constraint of an unrecognized type no longer makes the claim malformed: it is carried, a child covers it only with a JCS byte-identical constraint [RFC8785](https://www.rfc-editor.org/rfc/rfc8785.html), and any exercise under it is denied, as in Sections 4.2 and 4.3 of [ASOR](https://datatracker.ietf.org/doc/html/draft-asor-wimse-agent-delegation-chain-03). The type, not the `key`, states whether a bound is per exercise or cumulative. A DS refuses a `max` on a key it meters as a running count.
- [Exercise Flow](#exercise-flow): the steps include the revocation check and the constraint check, with the atomic debit of cumulative totals, that [Revocation](#revocation) and [Constraint Ceilings](#constraint-ceilings) already required. [Revocation](#revocation) ties the 401 for a revoked token to the authority check.
- Related Work: the [ASOR](https://datatracker.ietf.org/doc/html/draft-asor-wimse-agent-delegation-chain-03) paragraph updated to -02 and corrected. The two drafts share grammar, vocabulary, and subsumption but not a wire format; the -01 statement that either verifier checks the other's chains was wrong.
- New [Chain-Verifiable Profile](#chain-verifiable-profile): tokens meant to be verified away from the issuing DS, including user-minted tokens, use the [ASOR](https://datatracker.ietf.org/doc/html/draft-asor-wimse-agent-delegation-chain-03) `agent_delegation` format unchanged. A DS may issue them and may read and check ones it did not issue; using such a token as the root of a DS chain is left to a later revision (Caleb Dyer). Cumulative ceilings under the profile are enforced only where a single writer holds the total; a verifier away from the DS enforces per-exercise ceilings and denies an action under a cumulative constraint unless it, or a component that authorizes the action for it, holds the running total.
- [Revocation](#revocation): `revoked_count` reports invalidation, not closure; a delegation exchanged for direct presentation to a resource server is only partially revoked until that token expires unless the resource server checks authority at commit; cascading revocation holds within one DS, and enforcement across administrative domains is out of scope (Deonte O'dell Watts). A call already dispatched upstream when a revocation takes effect is not recalled.
- [Token Lifetime](#token-lifetime): the 1-hour cap also covers a token a DS issues under [Chain-Verifiable Profile](#chain-verifiable-profile) and an access token it issues by exchange ([Native Resource Server Support (Future)](#native-rs)); [Revocation](#revocation) states the resulting bound: an enforcement point away from the DS admits no new action under a revoked delegation after the presented token expires, at most 1 hour after issuance.
- [Agent Identity](#agent-identity): ML-DSA permitted alongside Ed25519 and P-256; every verifier holds a local list of accepted algorithms, as in [ASOR](https://datatracker.ietf.org/doc/html/draft-asor-wimse-agent-delegation-chain-03) Section 6 step 1.
- Related Work, Nelson paragraph: updated to -15, which binds the delegatee by key thumbprint and states that key custody is attested out of band; a principal-signed root receipt adds assurance where that attestation shows a user-held, user-verified key. New [Long-Term Evidence](#long-term-evidence) in Security Considerations.
- [Implementation Status](#impl-status): SDK described at `main` commit 42b39f4 after integration of the catalogue capabilities, server-measured per-exercise ceilings, CIBA-derived consent with retention, and Cred Link Delegation Tokens. Remaining authentication, exercise-interface, capability, consent, revocation and nonce differences are stated separately. Native [ASOR](https://datatracker.ietf.org/doc/html/draft-asor-wimse-agent-delegation-chain-03) results lead: 35 of 35 -02 vectors and 36 of 36 -03 vectors, with rejection outcome, hop and rule checked. The older hop-model measurement and the limits of library-level testing remain explicit. Related Work records the changes from [ASOR](https://datatracker.ietf.org/doc/html/draft-asor-wimse-agent-delegation-chain-03) -02 to -03.
- Limits stated: after [architecture diagram](#arch-figure), in [Design Principles](#design-principles), and in [Prompt Injection Containment](#prompt-injection-containment), the claim that credential theft is eliminated is bounded to the Agent; [DPoP Binding](#dpop-binding) states that a DPoP proof covers method and URI, not the operation and parameters in the request body; new [Trusted Delegation Server and Gateway](#trusted-ds) in Security Considerations states that the DS is trusted with the deposited credentials and what its signed receipts do and do not prove.
- [Agent Authentication](#agent-authentication): the optional `agent_checksum` claim is removed.
- IANA Considerations: JWT claim registrations completed with their template fields; `Cred-Protocol-Version` requested as a provisional HTTP field. The `authorization_details` type request is withdrawn, since [RFC9396](https://www.rfc-editor.org/rfc/rfc9396.html) defines no registry for type values, and so is the grant type URI, which no part of the protocol uses. The ceiling claim is renamed from `constraints` to `delegation_constraints` and registered, since `constraints` is already registered by OpenID Federation 1.0 with a different value. The undefined token type for the delegation grant is recorded as open.
- References: [ASOR](https://datatracker.ietf.org/doc/html/draft-asor-wimse-agent-delegation-chain-03) -01 to -03 and moved to normative, since [Chain-Verifiable Profile](#chain-verifiable-profile) depends on its format and verification algorithm; Nelson -13 to -15; [AAT](https://datatracker.ietf.org/doc/draft-niyikiza-oauth-attenuating-agent-tokens/) -01 to -02; [WIMSE-AGENT](https://datatracker.ietf.org/doc/draft-ni-wimse-ai-agent-identity/) -03 to -04; [DELEGATE-SD-JWT](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-delegate-sd-jwt-00) -00 marked expired; [RFC7519](https://www.rfc-editor.org/rfc/rfc7519.html) normative; [FIPS204](https://doi.org/10.6028/NIST.FIPS.204), [RFC7638](https://www.rfc-editor.org/rfc/rfc7638.html), [RFC8785](https://www.rfc-editor.org/rfc/rfc8785.html), and [RFC9110](https://www.rfc-editor.org/rfc/rfc9110.html) informative.

## Changes from -00
{:numbered="false"}

- Workload Authorization Grant composition ([Workload Authorization Grant Composition](#wag-composition)): WAG-provisioned workloads authenticate per [Agent Authentication](#agent-authentication); `act.sub` stays the Agent DID; WAG identity travels as receipt identity evidence or as `act` `iss` and `sub`; WAG bearer status noted, proof of possession comes from the Delegation Token's DPoP binding.
- Delegation Token adds `client_id` naming the acting agent per [RFC9068](https://www.rfc-editor.org/rfc/rfc9068.html) and [AIMS](https://datatracker.ietf.org/doc/html/draft-ietf-wimse-aims-01) Section 10.3, which MUST agree with `act.sub`.
- New [Constraint Ceilings](#constraint-ceilings): the `constraints` claim adopts the [ASOR](https://datatracker.ietf.org/doc/html/draft-asor-wimse-agent-delegation-chain-03) Section 4.2 vocabulary (`max`, `min`, `one_of`, `not_one_of`, `prefix`, `rank`) and Section 4.3 subsumption, fail-closed parsing, inherit-on-omit, and the rank-label ordering rule. Numeric ceilings leave the capability object. Lifetime aggregates stay DS-debited.
- [Delegation Chain Integrity](#chain-integrity): per-hop re-verification of authority and freshness; monotonic narrowing stated as containment plus order-independent intersection; root subject preserved in `sub`, current actor in `act.sub`, prior actors as nested `act` for attribution only; actor attribution attested per hop with its as-of time; receipt content adds the root subject and identity evidence; a SHOULD-level per-hop audit record distinct from the receipt; sub-delegation subset rule reads equal or narrower.
- Related Work: [ASOR](https://datatracker.ietf.org/doc/html/draft-asor-wimse-agent-delegation-chain-03) added; AIMS and WAG references refreshed; Delegate SD-JWT paragraph notes the adoption call and the chain rules it leaves to this layer.
- New [Implementation Status](#impl-status) per [RFC7942](https://www.rfc-editor.org/rfc/rfc7942.html): what the open source SDK implements and does not, and what the [ASOR](https://datatracker.ietf.org/doc/html/draft-asor-wimse-agent-delegation-chain-03) interop vector results do and do not cover.
- Related Work and references refreshed against Datatracker on 2026-10-13: identity chaining is in the RFC Editor queue at -17; the Delegate SD-JWT adoption call has closed, result pending; newer revisions of the Nelson, Reece, Zhu, Raut, Ni, Goswami, and WPT drafts; CB4A and ECT noted as expired.
- References: [RFC9068](https://www.rfc-editor.org/rfc/rfc9068.html) normative; [ASOR](https://datatracker.ietf.org/doc/html/draft-asor-wimse-agent-delegation-chain-03), [RFC7942](https://www.rfc-editor.org/rfc/rfc7942.html), and [RFC9421](https://www.rfc-editor.org/rfc/rfc9421.html) informative.

## Acknowledgments
{:numbered="false"}

The design of this protocol draws on UCAN attenuation semantics [UCAN-SPEC](https://github.com/ucan-wg/delegation), the object-capability literature, and ongoing work in the IETF WIMSE and OAuth working groups. Threat modeling was informed by [OWASP-AGENTIC](https://owasp.org/) and [NIST-AGENT-ID](https://www.nccoe.nist.gov/). Rafael Asor's delegation chain draft supplied the constraint vocabulary adopted in -01; Iman Schrock found the defect in the first scope-class proposal; Wes Jackson supplied the per-hop attestation framing in [Delegation Chain Integrity](#chain-integrity); Songbo Bu found the `act`/`client_id` contradiction in the WAG composition text and the requester gap behind [Sub-Delegation Exchange](#sub-delegation-exchange); Caleb Dyer argued for carrying rank order in the token and raised the user-minted deployment shape behind [Chain-Verifiable Profile](#chain-verifiable-profile); Deonte O'dell Watts asked for the revocation limits now stated in [Revocation](#revocation); Marc Molas wrote the consent evidence text in [Consent Records](#consent-records).
