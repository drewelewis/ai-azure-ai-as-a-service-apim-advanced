# APIM Regional Redundancy Guide

This deployment-independent guide compares architectural choices, single-region
risks, and multiregion safeguards for APIM-based AI gateways. It does not assess
any particular environment or assume which components are deployed. Topologies,
region names, and operating modes are illustrative.

Single-region risk research checked against the Microsoft references below on
2026-12-16; multiregion routing/release guidance reviewed on 2026-12-09. Confirm
service capabilities and limits when applying the guidance.

For the decision discussion, start with the
[single-region risk register](#single-region-risk-register),
[limits of common mitigations](#what-common-mitigations-do-and-do-not-solve), and
[single-region acceptance criteria](#when-a-single-region-design-can-be-accepted).

## Architecture choices and recommendation

For workloads requiring regional disaster recovery (DR), business continuity,
and independent release boundaries, a reference design is
**two independent APIM services, one in each region**,
operating active/passive behind a single globally routed client hostname.

This is not the only valid choice. A zone-resilient single-region design can fit
accepted regional-outage tolerance, while Premium's built-in multiregion gateways
can provide regional gateway resilience without independently managed services.
Choose according to recovery objectives, release-isolation needs, dependency
placement, capacity, and operational capability.

Backend redundancy alone does not provide an independent regional gateway path.
For example, two Foundry accounts in different regions still share a failure
dependency if both can be reached only through one region's ingress, gateway, or
private network. Evaluate the complete client-to-model path, not account count.

## Two meanings of multi-region

| Design | Benefits | Tradeoffs |
|---|---|---|
| One Premium APIM service with gateways in multiple regions | Regional gateway resilience with centrally managed APIs, policies, and subscriptions | Shared management plane; not two independently managed services |
| Two independent regional APIM services | Separate management planes and identities, independent releases, and stronger regional isolation | Separate service costs and responsibility for configuration, credentials, and operational consistency |

Premium multi-region deployment remains a valid regional-resilience option.
Independent services provide additional isolation; they are not automatically
more reliable unless the surrounding dependencies and operating procedures are
also resilient. A shared management-plane outage is not itself proof that healthy
regional gateways have stopped serving requests.

For the Premium multi-region design, Microsoft documents that secondary gateways
continue serving their last configuration if the primary region is unavailable.
Internal-VNet deployments still need customer-managed regional traffic routing.
Two independent services are recommended here for **separate release boundaries**,
not because Premium multi-region lacks regional gateway failover capability.

## Risks and concerns of a single-region gateway

**A regional AI backend is useful only while clients can reach it through a
working, governed gateway path.** A healthy secondary Foundry account cannot
rescue requests that cannot reach APIM, cross its VNet, resolve the backend, or
complete gateway authentication.

Here, "single region" means **one regional ingress and APIM path**, not that every
resource or inference operation exists in that region. Multiple Foundry accounts
or `GlobalStandard` deployments do not by themselves change the gateway's regional
footprint. Conversely, one APIM service with gateways in two regions is not a
single-region gateway.

The concerns below are failure scenarios and architectural consequences, not
claims that an outage has occurred or estimates of its probability. Some are
specific to regional concentration; others are shared-service risks whose impact
is harder to contain without an independently usable path. Prioritize them by
business impact, not by assuming every scenario is equally likely.

### Dependency independence checklist

Use these questions to evaluate any candidate architecture or existing
deployment. They identify what must be established, not findings about a
particular platform.

| Dependency | What to establish | Why it matters |
|---|---|---|
| APIM | Gateway locations, service boundaries, unit count, supported zone behavior, and capacity after a failure. | Built-in redundancy and zone support must not be confused with regional independence, release isolation, or spare capacity. |
| Ingress | Public/private entry points, regional placement, WAF/listener configuration, health routing, and surviving capacity. | A regional Application Gateway can be zone-resilient without providing another regional entry point. Its autoscaling does not scale APIM or Foundry. |
| Backend connectivity | Independent regional VNets, routes, private endpoints, egress, and DNS resolution for every recovery path. | Remote models can remain healthy but unreachable if their only usable path crosses the failed region. |
| TLS dependency | Certificate availability, trust, renewal, vault access, and recovery for each ingress path. | Key Vault's built-in protections do not independently recover gateways or their networking; shared certificate errors can affect every region. |
| Telemetry | Placement and recovery of ingestion, query access, alerts, and external availability detection. | A regional incident can impair investigation. Workbooks are views over data, not another copy of it. |
| Backend routing | Supported failure triggers, retry safety, circuit-state scope, readiness signals, and failback behavior. | Backend fallback is not gateway DR. A narrow status-code trigger or shared circuit flag can miss outages or redirect unrelated traffic. |
| Model portfolio | Required model identities/versions, deployment types, failover capacity, quota scope, state dependencies, and permitted processing locations. | Matching deployment definitions do not prove independent quota, usable capacity, state recovery, or equivalent behavior. |

APIM Premium (classic) has built-in compute redundancy, and Microsoft describes
automatic zone support in supported regions, including a single unit's
underlying compute distributed across two zones. An empty explicit zone selection
is not proof of no zone resilience. Confirm applicability and surviving capacity;
automatic zone support is not regional DR. See
[APIM reliability guidance][ms-apim-reliability].

Azure Private DNS zones are global resources. The concern is incorrect records,
links, or resolver/reachability dependencies, not the zone itself residing in one
Azure region. A private endpoint is located with its VNet even when its target
service is elsewhere; see
[private endpoint properties][ms-private-endpoints].

### Single-region risk register

#### Regional, ingress, and network failures

| ID | Risk or concern | Impact with only one regional path | Risk reduction and remaining limit |
|---|---|---|---|
| R01 | Region-wide disruption | Loss of regional networking, power, or multiple services can interrupt every LOB using this gateway. Healthy remote models do not provide an entry point. | A ready alternate end-to-end regional path reduces dependence on regional restoration. More units or zones in the same region do not cover regional loss. |
| R02 | Zone failure and reduced capacity | Surviving gateway resources can become overloaded even when platform failover works; in-flight requests on failed resources can be lost. | Confirm each dependency's zone behavior and maintain capacity after the expected loss. Premium automatic zone support is valuable, but one logical unit is not a promise of unchanged throughput after failure. |
| R03 | Regional ingress failure | A listener, public IP path, Application Gateway configuration, or WAF false positive can make APIM inaccessible while APIM and Foundry remain healthy. | Test the public client path and retain known-good ingress configuration. A second backend or APIM scale unit does not replace the only regional ingress. |
| R04 | Shared VNet, routing, firewall, or egress dependency | A bad NSG/route change or loss of required service connectivity can affect all backend routes or prevent gateway management/authentication. | Map the actual path and required endpoints. Place recovery networking in the recovery region; do not make a remote gateway depend on a transit hub or private endpoint only reachable through the failed region. |
| R05 | DNS or endpoint-address errors | Wrong private records, links, forwarding, or stale client resolution can prevent service access despite healthy resources. | Test resolution from each runtime and recovery location. Use deliberate split-horizon DNS and regional records; avoid conflicting private endpoint records. Another region alone does not repair shared DNS misconfiguration. |
| R06 | Partial failures and misleading health | APIM liveness can pass while a product policy, model, identity path, or streaming operation fails. A green resource status can delay incident declaration. | Combine ingress readiness with authenticated per-tier/model synthetics and external client observations. Define which failures warrant regional evacuation versus isolating one workload. |

Microsoft documents [APIM's zone and region failure behavior][ms-apim-reliability]
and that [Application Gateway v2 is a single-region service][ms-appgw-reliability].
Its zone redundancy is meaningful protection, not an independent regional
ingress. See also the [custom health-check design](#custom-health-checks-route-away-from-a-broken-policy)
later in this guide.

#### Changes, management, security, and recovery dependencies

| ID | Risk or concern | Impact with only one regional path | Risk reduction and remaining limit |
|---|---|---|---|
| R07 | Valid but faulty policy/API release | A shared authentication, routing, transformation, or quota defect can affect every inheriting API and LOB at once. | Test positive/negative paths, use API revisions where appropriate, and stage shared changes. Independent services help only if one retains known-good configuration. Premium regional gateways share policy definitions. |
| R08 | Planned maintenance and operator changes | There is nowhere independent to move traffic before changing the only network, ingress, or gateway stack. | Preserve headroom, stage changes, and use supported maintenance settings. Do not equate this risk with routine Premium maintenance requiring downtime: Azure uses rolling updates to preserve service. |
| R09 | Management-plane impairment or overlapping operations | Existing gateway traffic might continue, but scaling, network repair, provisioning, or urgent configuration changes can be delayed. | Separate control-plane from request-path monitoring and preconfigure recovery. Another infrastructure operation cannot necessarily start while APIM is updating; policy/API operations have different availability. |
| R10 | Cold rebuild and deployment dependencies | Recovery can depend on ARM/resource providers, regional capacity, deployment identities, source access, templates, certificate material, and approvals that are unavailable during the incident. | Keep deployable artifacts and a tested recovery workflow accessible outside the failed environment. A preprovisioned alternate path removes many incident-time creation dependencies; IaC alone does not. |
| R11 | Resource recreation changes identity and addresses | A replacement APIM system-assigned identity has a new principal ID; network addresses and service-specific hostnames can also differ. Foundry RBAC or client allowlists can reject the replacement. | Reconcile identities, role assignments, DNS, backend targets, and permitted addresses through Bicep. Preserve a stable client hostname and exercise replacement credentials; matching resource names do not prove restored access. |
| R12 | Certificate expiry, revocation, or Key Vault configuration failure | The only HTTPS listener can become unusable. Incorrect vault permissions/firewall rules or a deleted/disabled certificate can disable the listener. | Monitor expiry and listener health; test rotation, trust, and vault access. Locally installed certificates mean a transient Key Vault connectivity failure is not automatically an immediate listener outage. |
| R13 | Subscription-key and authorization recovery | Recreating subscription IDs need not reproduce generated keys. Failed rotation, missing RBAC, or an incorrect policy can strand all callers or one tier. | Define secure credential recovery/distribution, overlap rotations, and test real product-scoped subscriptions. Never solve availability by disabling authentication or bypassing APIM. |
| R14 | Compromise, deletion, or broad automation mistakes | All LOBs share the same gateway configuration and permissions boundary; an operator or pipeline mistake can remove the only working path. | Use least privilege, approvals, protected artifacts, recoverable configuration, and appropriate Bicep-owned deletion safeguards. A second region with the same overprivileged pipeline or defective release can fail too. |
| R15 | Shared identity, subscription, or governance failures | Token acquisition/authorization problems, subscription restrictions, or broad Azure Policy changes can affect traffic or recovery even if the region is healthy. | Map scope and test permitted recovery actions in advance. Separate APIM identities reduce service-scoped coupling, not shared-tenant or subscription-wide failure; caching is not indefinite identity independence. |

Sources: [APIM scaling and concurrent-operation limits][ms-apim-scaling],
[managed identity lifecycle][ms-apim-identity],
[Foundry recovery responsibilities][ms-foundry-resilience], and
[Application Gateway certificate handling][ms-appgw-certificates].
Microsoft specifically distinguishes listener-disabling
[Key Vault configuration errors from transient connectivity problems][ms-appgw-listeners].
Key Vault has automatic zone redundancy in supported regions and
Microsoft-managed regional recovery in eligible paired regions, but that
regional recovery is best-effort and can be delayed; it is not a
customer-controlled low-RTO guarantee. See [Key Vault reliability][ms-keyvault-reliability].

#### Capacity, performance, and AI-service concentration

| ID | Risk or concern | Impact with only one regional path | Risk reduction and remaining limit |
|---|---|---|---|
| R16 | Shared gateway saturation and noisy neighbors | Bursty LOB traffic, large payloads, complex policies, or long-lived streams compete for the same gateway resources. Per-subscription RPM/TPM limits do not reserve connection, CPU, or memory capacity. | Load-test the aggregate portfolio and concurrent streams; reserve headroom and prioritize critical work. Scaling only Application Gateway does not increase APIM capacity. |
| R17 | Slow or unsuccessful emergency scaling | Demand can exceed the only stack before new capacity is ready; a regional incident can also constrain scale-out or replacement. | Provision required reserve capacity beforehand. Microsoft notes APIM infrastructure changes can take 15 minutes or longer, and new capacity during a zone/region outage is not guaranteed. |
| R18 | Model quota or compute capacity shortage | A model can throttle even while the gateway is healthy. A second account, deployment name, or region is not proof of extra independent quota or available compute. | Confirm the exact model/version/deployment-type quota scope and allocated capacity. Distinguish quota entitlement, deployment allocation, and actual service capacity; test sustained load and review provisioned options where justified. |
| R19 | Incomplete backend failover contract | A design that switches backends only on HTTP `429`, for example, can miss timeouts, connection failures, or `5xx`; a failed secondary can exhaust its alternatives. Requests can still fail through a healthy gateway. | Define and test failure handling by status/error type and operation safety. Backend fallback must not be presented as complete model-service DR. |
| R20 | Retry storms and recovery overload | SDK, application, and gateway retries can multiply calls, token spending, and concurrency against the same impaired stack; queued work can overwhelm it after recovery. | Use one coordinated retry budget, backoff with jitter, supported retry hints, deadlines, circuit breaking, and bounded admission. Restore backlogs gradually instead of releasing them all at once. |
| R21 | Geographic latency and cross-region dependency | Distant clients traverse the sole gateway region; secondary-backend use adds another cross-region leg. Tail latency and streaming time-to-first-byte can degrade. | Measure representative client-to-model paths, p95/p99 latency, and stream completion. A second gateway improves locality only when backend routing and other dependencies also support it. |
| R22 | Model/version/feature concentration | A model retirement, incompatible API, content-filter setting, or unavailable regional SKU can block recovery or change behavior. A same-name alias is not a compatibility guarantee. | Track exact model identity, version, settings, and API support; validate fallback quality and embeddings compatibility before an incident. Do not substitute a different model silently. |
| R23 | Mistaking global inference for end-to-end DR | `GlobalStandard` can use broader inference capacity, but a regional account access path, ingress, private networking, and state still need recovery. | Verify deployment-type behavior separately from gateway resilience. Microsoft warns that a primary-region interruption affects traffic initially routed there, including Global Standard and Data Zone Standard deployments. |

Sources: [APIM throughput and scaling considerations][ms-apim-scaling],
[Foundry quota scopes][ms-foundry-quotas],
[deployment types and regional interruption caveats][ms-model-deployments], and
[transient-fault/retry guidance][ms-transient-faults].

**Quota scope is changing and must be checked, not assumed.** Microsoft's current
quota documentation describes subscription-level pooled quotas rolling out by
model and deployment type, including Global Standard pools across regions and
Data Zone Standard pools within a data zone. Do not assume the same model in East
and West always has two unrelated regional quota pools. Configured capacity
numbers alone are not a live quota or failover-capacity attestation.

#### State, observability, compliance, and business continuity

| ID | Risk or concern | Impact with only one regional path | Risk reduction and remaining limit |
|---|---|---|---|
| R24 | Lost access to stateful AI work | Threads, stored responses, uploaded files, vector stores, or long-running jobs might remain tied to an unavailable backend. A mirrored model is not mirrored application state. | Inventory only the stateful features each workload actually uses. Define supported replication, restoration, affinity, or restart/loss acceptance for each; APIM provides none automatically. |
| R25 | Interrupted streams and ambiguous outcomes | A lost connection can leave the client unsure whether inference completed or a tool performed an action. Replaying can duplicate business side effects or incur more token cost. | Define operation-specific idempotency, durable application records, deduplication, and reconciliation. Generic retries do not resume arbitrary token streams or guarantee exactly-once tool execution. |
| R26 | Volatile cache/counter loss | Circuit flags, caches, and approximate counters can change after failure or recreation, causing premature primary reuse, cold-cache bursts, or altered observed allowances. | Treat internal cache as disposable. Define accounting/circuit semantics and durable billing evidence separately; regional redundancy does not make all counters globally synchronized. |
| R27 | Monitoring and audit blind spots | Logs, queries, alerts, or the operator's access path can be impaired during the same incident; missing token telemetry can complicate reconciliation. | Use out-of-region detection and accessible incident channels. Design regional monitoring or supported replication/export per data type; log retention is not geo-replication or a no-loss audit guarantee. |
| R28 | Recovery tooling and human dependencies | The jumpbox, test agents, dashboard, pipeline, operator credentials, or sole responder can be unavailable with the production region. | Keep runbooks, artifacts, incident communications, and authorized recovery access independently usable. Assign decision authority and cross-train responders; do not depend on the failed gateway to diagnose itself. |
| R29 | Residency and approved failover restrictions | Emergency routing to an unapproved region/model deployment can violate internal controls or contractual requirements. A single account region does not establish inference-processing residency. | Approve processing, storage, telemetry, and recovery locations before failure. The permitted recovery geography can constrain available models and achievable RTO; region pairing does not create workload failover automatically. |
| R30 | Business loss, backlog, and contractual exposure | All dependent LOBs can lose productivity together, miss batch deadlines, or breach customer commitments. Support effort and delayed work continue after the gateway is restored. | Quantify critical flows, acceptable degraded/manual operation, recovery priority, downtime/backlog cost, and communication duties. Provider service credits are not business continuity or compensation for all consequential loss. |
| R31 | Undemonstrated recovery and unsafe failback | Untested rebuild assumptions or premature restoration can cause a second outage, inconsistent state, or overloaded clients repeatedly switching paths. | Rehearse approved failure scenarios, restore, drain, replay, and failback; record measured results and blockers. Existence of templates, a backend failover load test, or a second model endpoint is not a regional DR exercise. |

Sources: [Foundry state and recovery responsibilities][ms-foundry-resilience],
[stateful features and processing/storage location][ms-foundry-privacy],
[APIM cache/counter behavior][ms-apim-reliability], and
[workload reliability targets][ms-reliability-targets].

Log Analytics [workspace replication][ms-log-replication] is an explicit paid
configuration, not implied by retention. Its documented limitations include
unsupported Application Insights over Log Analytics workspaces, no automatic
replication of alert rules, and no copying of logs ingested before replication
was enabled. Do not prescribe it as a complete DR fix for workspace-based
Application Insights. Assess diagnostics, application telemetry, alerts, and
external availability detection separately.

### What common mitigations do and do not solve

| Control or design | What it improves | What remains |
|---|---|---|
| More APIM units in one region | Throughput and tolerance of reduced compute capacity. | Regional loss, shared policies, ingress, networking, and management dependencies. |
| Automatic or explicitly configured zone redundancy | Resilience to a datacenter/zone failure within a supported region. | Region-wide disruption and defects shared across zones; surviving-capacity requirements and interrupted in-flight requests. |
| Two Foundry accounts or global inference deployment | Backend placement/capacity options, subject to quota scope and routing. | The only regional gateway/ingress path and backend-specific state. |
| Retries and circuit breaking | Some transient failures and avoiding repeated calls to a failing dependency. | Prolonged loss of the only path, unsafe replay, and insufficient surviving capacity. |
| IaC, version control, and configuration backups | Repeatable reconstruction and recovery points for covered configuration. | Incident-time availability of capacity, secrets, state, networking, identities, tooling, and an acceptable measured RTO. |
| One Premium service with multiregion gateways | Regional gateway continuity when local dependencies and client routing work. | Primary management-plane dependency and synchronized policy-release exposure. |
| Two independent regional stacks | Alternate request path and separate deployment/identity boundaries. | Common-mode identity, DNS, quota, governance, data, or automation failures, plus additional operating complexity. |

**Single region is not synonymous with a single VM or no high availability.**
Premium APIM has built-in compute redundancy, and Application Gateway and Key
Vault have their own in-region protections. The unresolved issue is the scope of
failure they cover and whether the business can tolerate losing the entire
regional path. Likewise, adding two regions does not by itself prove a better
outcome if configuration, credentials, data recovery, or operations are weaker.

### Recovery timing and data protection need separate decisions

For a single-region incident, the choices might be to wait for regional recovery
or rebuild elsewhere. Neither has a credible short recovery time merely because
Bicep exists. A recovery estimate must account for **detection, decision/approval,
access restoration, provisioning or repair, configuration/credential/data
recovery, routing convergence, and validation**. Some stages can overlap; measure
the end-to-end result rather than adding optimistic task estimates.

Microsoft documents APIM infrastructure updates taking **15 minutes or longer**.
That is not a guaranteed creation/restore time, an outage-duration prediction, or
a workload's RTO. An update is not automatically a gateway outage, and an
unavailable control plane does not automatically stop an otherwise healthy
gateway.

An APIM backup is also **not a complete platform backup**. Microsoft's
[backup/restore documentation][ms-apim-backup] states that backups expire after
30 days and omit, among other items, custom TLS/CA certificates, VNet integration
settings, managed identity configuration, Azure Monitor diagnostic configuration,
protocol/cipher settings, analytics usage data, and developer portal content.
An APIM backup does not include Foundry state or the surrounding regional stack.
The target tier and storage access constraints must also be satisfied.

If a deployment definition or subscription catalog records only IDs and metadata,
it does not preserve APIM-generated key values. Define how clients keep working
after reconstruction without committing keys or certificate private material.
Track separate recovery points for configuration, subscription credentials,
workload state, external
tool side effects, and audit evidence; an "RPO of zero" for one does not establish
it for the others.

These are design requirements, not instructions to restore resources manually.
Define recovery through the approved declarative deployment workflow and
exercise backup, platform restore, regional failover, and credential recovery
before relying on them. Their presence or readiness cannot be inferred from an
architecture description.

### When a single-region design can be accepted

A well-operated, zone-resilient single-region platform can be a reasonable choice
for development, noncritical workloads, or workloads with an explicitly accepted
regional-outage tolerance. It can cost less and avoid the complexity of
cross-region credentials, routing, state, and releases. Some regulated workloads
also have a restricted set of approved locations. These are tradeoffs to record,
not evidence that regional recovery will be fast.

For a shared LOB gateway, accept a single-region design only after named
business and technical owners record the following decisions and evidence:

| Decision | Required evidence or explicit acceptance |
|---|---|
| Impact and scope | Inventory critical LOB flows and shared dependencies; accept that one regional-path failure can affect all of them simultaneously. |
| Availability and performance | Define client-observed success, correctness, latency, throttling, and streaming objectives. Do not substitute the APIM SLA for an end-to-end platform SLO. |
| Downtime and data tolerance | Set workload-specific RTO/RPO and maximum backlog age. If recovery might depend on regional restoration, explicitly accept that duration is not controlled by the platform team. |
| In-region resilience | Confirm actual zone support/configuration for each dependency and demonstrate representative capacity with reduced resources; do not infer placement or headroom solely from source defaults. |
| Recovery readiness | Demonstrate a supported recovery path with accessible artifacts, certificate/credential handling, permissions, model availability/capacity, and representative client checks; record timing and unresolved blockers. |
| Client and state safety | Prove bounded retries, deadlines, state ownership, safe replay/reconciliation, and honest degraded behavior. Identify functionality that cannot continue through an outage. |
| Detection and incident response | Detect outages outside the failure domain, retain usable investigation/communication paths, and identify responders, recovery authority, LOB prioritization, and failback approval. |
| Cost and reassessment | Compare redundancy cost with downtime, lost work, recovery labor, backlog, and compliance exposure. Set review/drill frequency and triggers such as onboarding a critical LOB or tightening recovery targets. |

Use the [Microsoft reliability-target guidance][ms-reliability-targets] to keep
SLOs, contractual SLAs, RTO, and RPO distinct. Provider availability commitments
have scope and conditions; they do not promise a maximum length for every
incident or recover this solution's dependencies. Do not multiply published SLA
percentages as though correlated regional failures were independent.

**Decision rule:** if the business requires continued governed AI access while
the primary regional path is unavailable, a single-region gateway design does
not meet that requirement. Choose a tested multiregion gateway design with
independent usable dependencies, or document the unmet requirement and explicit
risk acceptance. The independent-stack reference design below additionally
addresses release isolation; it is not the only valid regional-resilience option.

## Benefits of independent regional stacks

- **Disaster recovery:** a ready secondary gateway path can serve traffic when
  the primary region or its regional dependencies fail, without provisioning a
  replacement APIM service during the incident.
- **Business continuity:** clients retain one hostname while health-based global
  routing selects the available stack. A fully provisioned standby reduces
  recovery time compared with rebuilding on demand.
- **Release isolation:** APIs and policies can be deployed and validated in the
  passive region without changing the stack currently serving production.
- **Policy blast-radius containment:** retain a known-good shared policy in one
  APIM while validating changes in the other, instead of exposing every regional
  gateway to the same policy release.
- **Rollback without rebuilding:** the previous stack can remain unchanged during
  a release observation window, allowing traffic to return if the new version
  fails, subject to health detection or routing-configuration propagation.
- **Maintenance flexibility:** traffic can move away from a regional stack before
  planned changes.
- **Reduced management-plane coupling:** independently managed services avoid
  depending on one APIM service's management plane for changes to both gateways.

These benefits do not protect against every common-mode failure. Shared identity,
DNS, certificates, global routing, or the same faulty policy deployed everywhere
can still affect both regions.

## Reference end-to-end design

The illustrative topology below shows **active/passive** operation. East US and
West US are example regions, not a statement of deployed resources or a required
region pair. Each regional Application Gateway is a separate Azure resource, not
APIM's built-in API gateway.

[![Two-region APIM architecture: Front Door routes to independent East US and West US stacks, each with Application Gateway WAF, APIM, and Foundry.](images/apim-regional-redundancy.svg)](images/apim-regional-redundancy.svg)

**[Open the full-size diagram](images/apim-regional-redundancy.svg)** to zoom in.
The SVG uses a fixed white background and high-contrast labels for readability
in both light and dark Markdown themes.

Solid Front Door routing indicates normal production traffic; the dashed route
indicates standby traffic after failover. Front Door probes both origins even
when one is passive. Each regional Application Gateway, APIM service, and private
endpoint uses its appropriate dedicated subnet. Foundry is reached through the
private endpoint; the Foundry account itself is not deployed inside the VNet.
Optional cross-region backend fallback is omitted for clarity and must not become
a requirement for either local path.

## How the design delivers each benefit

### Disaster recovery: a ready alternate regional path

If East US becomes unavailable, Front Door can direct new requests to the healthy
West US origin after health detection and routing convergence. West already has
its own Application Gateway, APIM, private networking, and Foundry capacity, so
recovery does not require provisioning a replacement gateway during the outage.
This only works if West can operate without East's networking or other regional
dependencies.

The benefit is a shorter, testable recovery path, not uninterrupted execution of
every request. In-flight streams can fail, and regional Foundry state is not
replicated by APIM. Define workload-specific RTO and RPO, test regional failures,
and define when a recovered region is allowed to serve traffic again.

### Business continuity: active/passive operation

In the illustrated mode, East normally serves production and West remains a
fully provisioned, monitored standby. Clients keep the same hostname and
credentials when routing changes; they should not need an emergency endpoint
configuration update. Front Door probes both regional origins.

This mode makes production placement predictable and leaves a regional stack
available for candidate validation. It does not eliminate standby costs: West
needs enough APIM capacity, matching model deployments, Foundry quota, and valid
credentials to carry the failover workload. Exercise it regularly so the passive
region does not become an untested recovery assumption.

### Continuous regional utilization: active/active operation

Both regional origins have the same priority and are eligible to serve production.
Front Door considers health, latency, and configured weights when choosing an
origin. Depending on client locations and latency settings, regional routing can
reduce latency and spread normal traffic across both stacks; equal weights do
not guarantee a precise 50/50 split.

When both receive traffic, real requests help expose regional defects earlier
than an idle standby. Equal priority alone does not ensure both receive traffic:
Front Door's documented default latency sensitivity is `0 ms`, which favors the
fastest eligible origin. Configure latency tolerance deliberately if weighted
distribution is required. Each surviving region still needs capacity for the
intended failover load. Running two regions near
their combined limit does not leave enough headroom to lose one.

Active/active also requires an explicit policy for independent quota counters and
stateful requests. A thread or stored response created in one Foundry account
must remain addressable through its owning backend. Front Door routing alone
does not provide that affinity or state replication.

### Release isolation: blue/green deployment

Blue/green is a release strategy, not a third steady-state traffic mode. Blue is
the current production version; green is the candidate. Either region can play
either role, and the roles can switch after a successful release.

For example, with East active and West passive:

1. Keep East (blue) unchanged. Make West ineligible for production routing before
   deploying an unvalidated candidate, using Bicep-owned origin enablement.
   Deploy to West (green) through Bicep and `azd provision`, scoped so it does not
   also update East or shared production dependencies.
2. Validate West through a restricted regional endpoint. Check subscription keys,
   authorization, tier limits, policies, backend access, model availability,
   streaming behavior, and capacity with representative requests.
3. After the release gate passes, enable West and make it the preferred healthy
   origin through Bicep-owned Front Door routing.
   Allow for routing propagation and keep East available for in-flight work;
   changing origin priority is not a connection-draining guarantee.
4. Observe regional errors, latency, throttling, and backend utilization against
   agreed release criteria. Retain the old East version throughout the rollback
   window.
5. Once stable, update East to the accepted version and restore a ready standby,
   or deliberately return to active/active operation.

For a release starting in active/active mode, first move production away from the
region being updated and verify the other region can carry the load. Only then
deploy the candidate into the drained region. Two stacks already serving
production are not automatically an isolated blue/green pair. During this window,
the remaining production stack has no second unchanged regional copy.

**A priority-2 origin is not an isolated test environment:** it can receive
production traffic if priority 1 fails, even before a release is accepted.
Disabling the candidate's production origin during validation removes that risk
but temporarily removes the second regional failover target. Two stacks cannot
simultaneously provide production, an unchanged DR standby, and an isolated
unvalidated candidate. If all three are required, add another independently
deployable stamp or retain a separate preproduction validation environment.

Optional weighted canary traffic can expose a candidate to a subset of production
before full cutover, but both origins must be eligible at the same priority.
Latency selection means a weight is not a guaranteed percentage. A priority-2
standby does not receive ordinary canary traffic while priority 1 is healthy.

### Rollback without rebuilding: retain the known-good version

If West's candidate fails release criteria, restore East as the preferred origin
through the same declarative routing workflow. Keeping East unchanged avoids
having to rebuild the previous APIM configuration while an incident is underway.
Measure routing propagation and keep enough old-version capacity for rollback.

Distinguish automatic health-based failover from a configuration rollback.
Microsoft's Front Door FAQ states that configuration updates can take up to
15 minutes to propagate, with queued changes extending the total. Do not promise
seconds-level rollback by editing priorities during an incident. Preconfigure
health-based recovery, measure both paths, and avoid stacking unverified updates.

Rollback changes where new requests go; it does not undo backend writes,
duplicate operations, or incompatible state changes. Both versions must remain
compatible with clients and backend state during the observation window. Define
when rollback is safe, how stateful sessions are handled, and when operator-led
recovery is required instead.

### Shared-policy isolation: resilience against change, not just outages

A large global policy or widely included policy fragment is a shared runtime
dependency. A change to authentication, routing, transformations, or error
handling can affect every API that inherits or includes the changed logic.
The blast radius follows the effective policy scope and execution branches, not
just the API edited by the developer.

APIM can reject invalid policy definitions before deployment. The important
remaining risk is a valid, accepted policy that behaves incorrectly at runtime:
an expression fails for some requests, a backend URL is wrong, legitimate clients
are rejected, or an authorization rule accidentally allows a request.

| Deployment design | Effect of a bad shared-policy release |
|---|---|
| One APIM service in one region | All APIs executing the affected shared logic can be impacted; there is no independent gateway configuration to select. |
| One Premium APIM service with regional gateways | API and policy definitions synchronize across regional gateways. Regional redundancy alone is not an independent policy-release boundary. |
| Two independently deployed APIM services | A change can remain confined to the candidate service while the other retains the known-good version, provided rollout is staged. |

For example, East serves policy version A while West receives version B. If
candidate checks fail, keep production on East and repair B without exposing
normal traffic. If B fails only after cutover, a meaningful failed readiness probe
can make Front Door prefer the healthy East origin; otherwise, use the defined
declarative routing rollback. Front Door does not infer that A is correct or B is
incorrect from policy versions, application logs, or ordinary client errors.

Record the policy version alongside regional release telemetry and retain the
previous deployable artifact. Independently address regional policy deployments
in Bicep; do not make a single unqualified provision operation overwrite both
versions during the rollback window. Reconcile both stacks to the approved version
after release acceptance: controlled version differences are not permission for
unmanaged drift.

**The strongest case for policy-heavy workloads is change isolation:** a healthy
Azure region does not help if every gateway runs the same broken policy. Two
services provide the boundary; staged deployment and useful health signals make
that boundary operationally valuable. They do not replace policy tests, and a
pipeline that releases the defect to both services removes the protection.

APIM API revisions remain useful for testing API-specific definitions and policy
changes before making a revision current, and for reverting to a previous current
revision. They are complementary, not a separate service boundary: a revision
does not snapshot the service's global policy or independently isolate an edited
shared fragment. Prefer versioned fragment references and narrow policy scope
where practical; do not assume two services are the only way to improve release
safety for a change confined to one API.

### Maintenance flexibility: work on one region at a time

Before planned network, gateway, certificate, or policy maintenance, move new
traffic to the other region and verify its health and capacity. Wait for
outstanding work to finish within a defined drain window before making disruptive
changes. Validate the maintained stack before restoring traffic, then repeat in
the other region if necessary.

This separates planned maintenance from client endpoint changes, but only for
operations whose regional and shared-dependency effects have been understood.
Avoid simultaneous regional updates that remove the healthy recovery path.

### Reduced management-plane coupling: independent regional control

Separate APIM services have independently managed configuration and managed
identities.
A service-scoped deployment problem or inability to change one service need not
prevent managing the other. Deploying a new policy to West also need not change
East's policy, which is essential to release isolation.

Independence is not immunity to shared Azure dependencies, identity failures, or
a pipeline that pushes the same defect everywhere. Use staged regional rollouts,
regional deployment scope, and compatible versioned configuration. A healthy
gateway may continue serving existing configuration even when its management
plane is unavailable; control-plane and request-path health are different.

### Front Door settings for each operating mode

Both regional Application Gateways belong to **one Front Door origin group**.
For new requests without an existing affinity binding, Front Door filters by
enabled/healthy origins, then priority, then latency tolerance, then weight.
This reference design uses Front Door Standard or Premium, not Front Door
(classic).

| Operating mode | East US origin | West US origin | Behavior |
|---|---|---|---|
| Active/passive (shown) | Priority `1` | Priority `2` | East serves normally; West receives traffic when no priority-1 origin is healthy. |
| Active/active | Priority `1`, chosen weight | Priority `1`, chosen weight | Both can serve; latency eligibility and weights influence distribution, not an unconditional exact percentage. |
| Blue/green cutover to West | Priority `2` | Priority `1` | New traffic prefers validated West; retain East for draining and rollback. |

Manage these example routing settings declaratively alongside health probes and
latency tolerance; the Bicep/azd workflow uses `azd provision`. If every origin is
unhealthy, Front Door can still distribute requests across the origins; probes
are not a fail-closed availability guarantee.

Each regional path needs its own VNet, subnets, egress, private endpoints, and DNS
resolution that remain usable without the other region. Adding only a second APIM
while retaining a primary-region networking dependency would leave a DR gap.

In this topology, Front Door's origins are the public HTTPS listeners on the
regional Application Gateways, not the internal APIM addresses. Application
Gateway illustrates an ingress option for internal-VNet APIM; it is not a
universal requirement for every Front Door/APIM architecture.
Design origin access restrictions, TLS, probe paths, and streaming timeouts
explicitly.

Both APIM identities need Bicep-declared permissions for the backends they may
use. Each gateway should normally prefer its local Foundry account, with any
cross-region fallback designed explicitly.

The standby must be provisioned, healthy, and have enough APIM capacity and
Foundry model quota to carry the intended failover load. Active/passive does not
mean a stopped or zero-cost secondary environment.

### Automatic recovery is not approval-controlled failback

When a higher-priority origin becomes healthy again, priority-based selection can
return traffic to it automatically. A failed candidate that briefly passes probes
can therefore reenter service. If recovery requires release approval or a longer
soak period, keep that origin disabled through the declared routing configuration
until approved, or design an explicit readiness gate. Do not assume Front Door
provides a manual-failback latch merely because priorities are configured.

Cookie-based Front Door session affinity changes request selection and must be
tested if enabled. It is not Foundry object affinity: SDK clients might not retain
the cookies, and failover cannot recover state that exists only in the failed
backend. Define session ownership independently of regional load balancing.

### Availability expectations

This supports **near-zero-downtime releases**, not an unconditional zero-downtime
guarantee. Abrupt regional failure can interrupt in-flight traffic, and health
detection and routing convergence take time. Avoid blind retries of stateful
operations that could create duplicate work.

## Custom health checks: route away from a broken policy

Front Door can probe a custom path such as `/health/readiness` on each regional
Application Gateway, which forwards it to that region's APIM. Configure the path,
HTTPS, GET or HEAD, probe interval, sample size, and required successful samples.
Health is evaluated from sampled probe results at Front Door edge locations, not
an instantaneous global switch. Disabled origins are not failover targets.

| Probe result | Front Door interpretation |
|---|---|
| HTTP `200 OK` | Successful sample |
| Any other HTTP status, timeout, or invalid HTTP response | Failed sample |
| JSON body says unhealthy but status is `200` | Successful sample; body contents are not a health rule |

Use GET if the readiness implementation needs GET execution; choose HEAD only
when it exercises the intended checks correctly. Front Door's probe is distinct
from Application Gateway's own backend probe: APIM can be reachable to Application
Gateway while a representative policy path fails readiness.

A probe that targets APIM's built-in `/status-0123456789abcdef` endpoint checks
gateway liveness, not whether application policies or Foundry calls succeed.
Where policy-aware health routing is required, design and validate a separate
readiness path rather than treating liveness as proof of end-to-end health.

### Design a meaningful readiness contract

The endpoint should execute relevant shared policy logic and return `200` only
when its defined regional readiness conditions pass. Return a failure status such
as `503` when the region should not receive traffic. A dedicated operation that
immediately returns `200`, skips policy inheritance, or never reaches the changed
branch proves little about shared-policy correctness.

Use two complementary checks rather than an expensive all-purpose probe:

| Check | Purpose |
|---|---|
| Lightweight readiness probe | Frequently exercise representative policy logic through the actual regional ingress. Supply Front Door with an HTTP health signal. |
| Authenticated synthetic and release checks | Validate affected APIs, subscription tiers, authorization allow/deny cases, response content, streaming, and selected backend calls with representative identities. |

A no-subscription health API does not reproduce product-scoped policies selected
by real subscriptions. Test those paths with authenticated synthetics, including
negative cases. An HTTP-200 response with incorrect content or weakened
authorization can pass a basic probe while failing the release gate.

Use representative **product-scoped** subscription keys when testing tier policies.
APIM documentation notes that API-scoped, all-APIs, and built-in all-access
subscriptions do not apply product policies. A successful administrator-key test
therefore does not establish that callers using product-tier subscriptions are
healthy.

Front Door does not automatically consume synthetic-test results or monitoring
alerts. A design that aggregates those results into readiness needs an explicit,
secured regional mechanism with freshness checks; stale success must not mean
indefinite readiness. Implement and validate that integration explicitly.
Alternatively, failed checks can block promotion and trigger operator-controlled
routing rollback through the declared deployment workflow.

### Protect the probe without weakening production authentication

Do not assume Front Door can attach an APIM subscription key as a custom probe
header. Design a dedicated, minimally informative health operation that works
with supported probe requests without relaxing authentication on business APIs.
For the public Application Gateway origins shown here, combine NSG restrictions
using `AzureFrontDoor.Backend` with a WAF check of the expected `X-Azure-FDID`
profile identifier, preserving required Azure infrastructure access. The service
tag alone also admits other customers' Front Door traffic; the header alone is
not a sufficient network boundary. Maintain a separately restricted validation
path if direct regional candidate testing is required. A caller-supplied
`User-Agent: Edge Health Probe` is not authentication.

Keep keys out of URLs, source, and health responses. Return no credentials,
customer data, internal error details, or privileged diagnostic output. Any
special-case policy routing must be narrowly scoped to the health operation,
not a client-controlled bypass of production authorization.

### Bound cost and test actual failure behavior

Front Door probes originate from multiple edge locations, so probe traffic can be
much higher than one request per interval. Avoid a paid model invocation on each
probe. Use bounded, scheduled backend synthetics where needed, and avoid readiness
flapping due to transient throttling or a fragile shared monitoring dependency.

Disable Front Door caching for authenticated API routes and any externally
exposed readiness route. A subscription-key header is not a safe assumption for
cache partitioning, and a cached response must not bypass policy execution in
release checks. Verify HTTPS host headers, SNI, and certificate validation on
both proxy hops, and test streaming time-to-first-byte, idle gaps, cancellation,
and completion through the full chain. Front Door does not provide a native
connection-draining feature; do not tear down the old origin on cutover.
Use trusted production certificates rather than disabling certificate validation
to accommodate development certificates.

Test a runtime shared-policy failure, partial API failure, backend outage, and
stale synthetic results. Confirm expected detection time, regional traffic shift,
and recovery behavior at failover load. One origin group's health decision applies
to its routed traffic as a whole; a defect limited to one API may not justify
evacuating unrelated workloads.

If **both origins fail**, Front Door distributes traffic across the unhealthy
enabled origins rather than providing a fail-closed security boundary. Do not
rely on health-based routing to contain an authorization defect; block promotion and
remediate the policy through the deployment workflow.

## Safeguards and acceptance criteria

| Concern | Required decision or evidence |
|---|---|
| Client credentials | Both services must accept the client's subscription key during failover. Matching subscription IDs do not synchronize generated key values. Design secure key distribution and coordinated rotation without storing keys in source. |
| Quotas and circuit state | Treat counters and built-in cached circuit state as independent across services. Define whether limits are regional or global; do not assume failover preserves the remaining allowance. |
| Stateful Foundry operations | Threads and stored responses do not move with gateway traffic. Define backend affinity, recovery, or acceptable loss of access before claiming continuity. |
| Backward compatibility | Both versions must support clients and backend state throughout cutover and rollback. Reversing routing cannot undo incompatible state changes. |
| Recovery objectives | Define recovery time objective (RTO) and recovery point objective (RPO) by workload; measure them in failover drills rather than promising zero. |
| Failure detection | Probe meaningful regional readiness without exposing credentials. Test gateway, networking, and backend failures, including avoiding oscillation when both regions are impaired. |
| Capacity and cost | Demonstrate full failover load within APIM capacity and Foundry quota; budget for both regional stacks and global routing. |
| Rollout safety | Stage regional deployments so a bad policy or template does not update both stacks simultaneously. |
| Policy health | Prove the readiness path exercises shared logic; use authenticated synthetic tests for branches, products, response correctness, and authorization failures it cannot represent. |
| Operations | Exercise failover, failback, streaming drain, credential rotation, and rollback; correlate telemetry across both regions. |

Per-regional-gateway request-rate and LLM token counters also apply to Premium's
built-in multi-region deployment; choosing a single service does not make those
counters a globally synchronized budget. Verify each policy's semantics rather
than generalizing one counter's behavior to all quota policies.

Before approval, record the accepted failover capacity, detection time, recovery
time, rollback propagation time, and state-recovery behavior for each workload.
Validate regional model/version availability and data-residency requirements,
including the selected Foundry deployment type; an account's region alone is not
a complete statement of where a model processes data.

Use version-controlled, declarative changes for infrastructure, routing,
policies, and RBAC. For the Bicep/azd workflow illustrated here, declare changes
in the owning Bicep templates and apply them through `azd provision`, not through
Portal edits or mutating `az` commands. Architecture diagrams and example
settings are not evidence of deployment or operational readiness.

## Microsoft references

### Single-region risks, dependencies, and recovery

- [APIM reliability: built-in redundancy, automatic/manual zone support, regional failures, capacity, and maintenance][ms-apim-reliability]
- [APIM scaling: workload-dependent throughput and infrastructure update duration][ms-apim-scaling]
- [APIM backup/restore coverage, exclusions, and 30-day expiration][ms-apim-backup]
- [APIM managed identity lifecycle and permissions][ms-apim-identity]
- [Application Gateway v2 reliability and regional failure boundary][ms-appgw-reliability]
- [Private endpoint region, VNet placement, and DNS considerations][ms-private-endpoints]
- [Application Gateway certificate retrieval, local installation, and rotation][ms-appgw-certificates]
- [Disabled listeners: configuration errors versus transient vault connectivity][ms-appgw-listeners]
- [Key Vault zone redundancy and best-effort regional recovery][ms-keyvault-reliability]
- [Foundry high availability, stateful dependencies, and recovery responsibilities][ms-foundry-resilience]
- [Foundry quota scope and subscription-level pooling rollout][ms-foundry-quotas]
- [Foundry deployment types and regional access-path caveats][ms-model-deployments]
- [Foundry stateful features, data processing, and residency][ms-foundry-privacy]
- [Log Analytics workspace replication and Application Insights/alerting limitations][ms-log-replication]
- [Transient faults, bounded retries, backoff, jitter, and idempotency][ms-transient-faults]
- [Workload reliability targets: SLO, SLA, RTO, and RPO][ms-reliability-targets]

### Multiregion routing, release isolation, and probes

- [Front Door routing order, priority, weights, latency tolerance, and session affinity](https://learn.microsoft.com/en-us/azure/frontdoor/routing-methods)
- [Front Door FAQ: configuration propagation and connection-draining limitations](https://learn.microsoft.com/en-us/azure/frontdoor/front-door-faq)
- [Restricting public origins with service tags and the Front Door identifier](https://learn.microsoft.com/en-us/azure/frontdoor/origin-security)
- [Front Door caching guidance for authenticated APIs](https://learn.microsoft.com/en-us/azure/frontdoor/front-door-caching)
- [APIM revisions and API-specific release control](https://learn.microsoft.com/en-us/azure/api-management/api-management-revisions)
- [Foundry data processing, stateful features, and deployment-type residency](https://learn.microsoft.com/en-us/azure/foundry/responsible-ai/openai/data-privacy)
- [APIM multi-region deployment and configuration synchronization](https://learn.microsoft.com/en-us/azure/api-management/api-management-howto-deploy-multi-region)
- [APIM policy scopes and runtime processing](https://learn.microsoft.com/en-us/azure/api-management/api-management-howto-policies)
- [Front Door health probes, HTTP status rules, and all-origins-unhealthy behavior](https://learn.microsoft.com/en-us/azure/frontdoor/health-probes)

[ms-apim-reliability]: https://learn.microsoft.com/en-us/azure/reliability/reliability-api-management
[ms-apim-scaling]: https://learn.microsoft.com/en-us/azure/api-management/upgrade-and-scale
[ms-apim-backup]: https://learn.microsoft.com/en-us/azure/api-management/api-management-howto-disaster-recovery-backup-restore
[ms-apim-identity]: https://learn.microsoft.com/en-us/azure/api-management/api-management-howto-use-managed-service-identity
[ms-appgw-reliability]: https://learn.microsoft.com/en-us/azure/reliability/reliability-application-gateway-v2
[ms-private-endpoints]: https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-overview
[ms-appgw-certificates]: https://learn.microsoft.com/en-us/azure/application-gateway/key-vault-certs
[ms-appgw-listeners]: https://learn.microsoft.com/en-us/troubleshoot/azure/application-gateway/disabled-listeners
[ms-keyvault-reliability]: https://learn.microsoft.com/en-us/azure/reliability/reliability-key-vault
[ms-foundry-resilience]: https://learn.microsoft.com/en-us/azure/foundry/how-to/high-availability-resiliency
[ms-foundry-quotas]: https://learn.microsoft.com/en-us/azure/foundry/openai/quotas-limits
[ms-model-deployments]: https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/deployment-types
[ms-foundry-privacy]: https://learn.microsoft.com/en-us/azure/foundry/responsible-ai/openai/data-privacy
[ms-log-replication]: https://learn.microsoft.com/en-us/azure/azure-monitor/logs/workspace-replication
[ms-transient-faults]: https://learn.microsoft.com/en-us/azure/well-architected/design-guides/handle-transient-faults
[ms-reliability-targets]: https://learn.microsoft.com/en-us/azure/well-architected/reliability/metrics