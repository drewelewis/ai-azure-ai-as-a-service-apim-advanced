# APIM Regional Redundancy Guide

Fact-checked against the Microsoft references below and the repository's Bicep
on 2026-12-09. Current-state statements describe source declarations, not a live
Azure inventory or a completed failover exercise.

## Recommendation and current state

For stronger disaster recovery (DR), business continuity, and release isolation,
the proposed design is **two independent APIM services, one in each region**,
operating active/passive behind a single globally routed client hostname.

This is a proposed architecture, not functionality currently deployed by this
guide. The repository currently declares one Premium APIM service and two Foundry
accounts. APIM supports optional zone configuration, but the top-level module
currently uses its defaults of one scale unit and no configured availability
zones. Both Foundry private endpoints are placed in the primary-region VNet.
Backend redundancy alone therefore does not provide an independent regional
gateway path.

See [top-level wiring](infrastructure/bicep/main.bicep),
[APIM configuration](infrastructure/bicep/apim-gateway.bicep), and
[Foundry and private endpoints](infrastructure/bicep/foundry-hub-project.bicep).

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

## Required end-to-end design

The proposed topology below shows **active/passive** operation. Each regional
Application Gateway is a separate Azure resource, not APIM's built-in API gateway.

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
This guide proposes Front Door Standard or Premium, not Front Door (classic).

| Operating mode | East US origin | West US origin | Behavior |
|---|---|---|---|
| Active/passive (shown) | Priority `1` | Priority `2` | East serves normally; West receives traffic when no priority-1 origin is healthy. |
| Active/active | Priority `1`, chosen weight | Priority `1`, chosen weight | Both can serve; latency eligibility and weights influence distribution, not an unconditional exact percentage. |
| Blue/green cutover to West | Priority `2` | Priority `1` | New traffic prefers validated West; retain East for draining and rollback. |

These are proposed Bicep-owned routing settings applied through `azd provision`,
not an implemented mode selector. Configure health probes and latency tolerance
alongside the priorities and weights. If every origin is unhealthy, Front Door
can still distribute requests across the origins; probes are not a fail-closed
availability guarantee.

Each regional path needs its own VNet, subnets, egress, private endpoints, and DNS
resolution that remain usable without the other region. Adding only a second APIM
while retaining a primary-region networking dependency would leave a DR gap.

In this topology, Front Door's origins are the public HTTPS listeners on the
regional Application Gateways, not the internal APIM addresses. Application
Gateway is retained to match this repository's internal-VNet APIM ingress design;
it is not a universal requirement for every Front Door/APIM architecture.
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

The repository's current Application Gateway probe targets APIM's built-in
`/status-0123456789abcdef` endpoint in
[`waf-appgw.bicep`](infrastructure/bicep/waf-appgw.bicep). That is gateway liveness,
not evidence that application policies or Foundry calls succeed. This guide
proposes a separate policy-aware readiness path; none is implemented here.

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
therefore does not establish that Bronze, Silver, and Gold callers are healthy.

Front Door does not automatically consume synthetic-test results or monitoring
alerts. A design that aggregates those results into readiness needs an explicit,
secured regional mechanism with freshness checks; stale success must not mean
indefinite readiness. Such a mechanism is not implemented in this repository.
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

All infrastructure, routing, policy, and RBAC changes must be declared in the
owning Bicep templates and applied through `azd provision`, not patched through
the Portal or mutating `az` commands. This guide changes documentation only; the
second regional stack and its release automation remain to be implemented.

## Microsoft references

- [Front Door routing order, priority, weights, latency tolerance, and session affinity](https://learn.microsoft.com/en-us/azure/frontdoor/routing-methods)
- [Front Door FAQ: configuration propagation and connection-draining limitations](https://learn.microsoft.com/en-us/azure/frontdoor/front-door-faq)
- [Restricting public origins with service tags and the Front Door identifier](https://learn.microsoft.com/en-us/azure/frontdoor/origin-security)
- [Front Door caching guidance for authenticated APIs](https://learn.microsoft.com/en-us/azure/frontdoor/front-door-caching)
- [APIM revisions and API-specific release control](https://learn.microsoft.com/en-us/azure/api-management/api-management-revisions)
- [Foundry data processing, stateful features, and deployment-type residency](https://learn.microsoft.com/en-us/azure/foundry/responsible-ai/openai/data-privacy)
- [APIM multi-region deployment and configuration synchronization](https://learn.microsoft.com/en-us/azure/api-management/api-management-howto-deploy-multi-region)
- [APIM policy scopes and runtime processing](https://learn.microsoft.com/en-us/azure/api-management/api-management-howto-policies)
- [Front Door health probes, HTTP status rules, and all-origins-unhealthy behavior](https://learn.microsoft.com/en-us/azure/frontdoor/health-probes)