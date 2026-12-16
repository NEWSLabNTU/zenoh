# Design note: contracts, lane mapping and the admission plugin

**Status:** draft 2026-12-16 · **Tracks:** B (steps B1, B2, B4), C (step C4, admission plugin) · **Wire change:** none

Six decisions block the admission plugin. Each section lists the options, the facts in
Zenoh's code that constrain them, and a recommendation. Code references are to the
`detnet` branch (zenoh 1.10.2).

## Facts from the code

| Fact | Where | Consequence |
| --- | --- | --- |
| Multilink selects a link by priority range only (`?prio=1-1`); DSCP is per link (`#dscp=`) | `zenoh-link-commons`, `zenoh-transport` | Identity on the wire is per priority class, not per key expression |
| The `qos/network` overwrite interceptor rewrites priority, congestion control and express per key expression, per interface and per direction | `routing/interceptor/qos_overwrite.rs` | An ingress router can move a key expression onto the lane with config alone |
| `downsampling` caps message rate per key expression; `low_pass_filter` caps payload size per key expression | `downsampling.rs`, `low_pass.rs` | Together they approximate an RFC 9016 traffic specification (interval, one packet per interval, max payload) |
| Interceptor factories are `pub(crate)` and built only from config | `interceptor/mod.rs:130` | A plugin cannot add an interceptor |
| `Tables::update_config` regenerates interceptors but has no caller outside tests; config changes at runtime only reload plugins | `dispatcher/tables.rs:526`, `adminspace.rs:249` | Interceptor rules are fixed at router start |
| The admin space serves `@/<zid>/router/{subscriber,publisher,token}/**` with their sources, `linkstate/*`, `route/successor/**`, and link statistics with feature `stats` | `runtime/adminspace.rs:211-219` | A plugin can observe declarations, topology and next hops by querying, without new hooks |

## 1. Per-flow identity on the lane

The lane is one link per priority class, so every admitted flow on a hop shares one
5-tuple and one DSCP.

| Option | Cost | Verdict |
| --- | --- | --- |
| a. One link or session per flow (DDS-TSN §8.3.1: distinct 5-tuple per writer) | Links are chosen by priority, not key expression; needs a transport change; link count grows with flows on every router hop | Only on the access hop |
| b. One lane per priority class | At most 8 classes; only 1–2 usable for deterministic traffic | Too coarse to identify flows |
| c. Aggregate: all admitted flows share the lane; admission keeps the aggregate within the lane's reservation; the ingress router polices each flow | Per-flow identity lives inside Zenoh only | Recommended for router hops |

**Recommendation: (c) in the core, (a) on the access hop.** RFC 8938 (§4.4) and RFC 9320
treat flow aggregation as normal DetNet practice: transit nodes see an aggregate with
one bound, and the edge keeps per-flow state. On the access hop, a deterministic
publisher opens its own session to its ingress router with a `#dscp=` endpoint, so
the first hop carries a distinct 5-tuple per publisher, as DDS-TSN does.

Effect on C1: the claim narrows to "per-key-expression admission and policing at the
edge, DSCP class on the wire". Per-flow identity on every hop moves to track E.

## 2. Contract schema and status

Liveliness tokens carry no payload, so a token can mark the lifetime of a contract but
cannot hold its content.

| Item | Key expression | Carried by |
| --- | --- | --- |
| Flow contract (publisher) | `@detnet/pub/<zid>/<id>` | Liveliness token: lifetime. Queryable on the same key: RFC 9016 body (JSON) |
| Receive contract (subscriber) | `@detnet/recv/<zid>/<id>` | Same pattern |
| Status | `@detnet/status/<zid>/<id>` | Published by the plugin: `pending`, `admitted`, `rejected(reason)`, `preempted(reason)` |

Flow contract body: key expression, traffic specification (interval, max packets per
interval, max payload size), requirements (max latency, max loss), setup and holding
priority. `@detnet` is a verbatim chunk, so `**` subscriptions never match it.

**Recommendation:** the `zenoh-detnet` crate wraps this in
`DeterministicPublisher::declare(contract) -> Result<Admitted>`, which declares the
token and queryable, waits for status, and returns the publisher. Undeclaring, or the
session dying, removes the token and the plugin releases the reservation.

## 3. Receive contract

A subscriber's declaration is not a usable request: session aggregation widens it
([routing-semantics.md](routing-semantics.md), finding 7), and a `fleet/**` subscriber
may want only some streams to be deterministic.

**Recommendation:** the receive contract names a selector (a key expression, which may
be narrower than the subscription) and a budget (max total rate, max latency). The
plugin computes eligible pairs from flow contracts × receive contracts, never from raw
subscriber declarations. To find where a receiver attaches, the plugin looks up the
receive contract's `<zid>` in the `sources` of the admin-space subscriber entries. The
subscriber still declares a normal subscription to receive data. The plugin checks
that it exists and reports `rejected(no-subscription)` otherwise.

## 4. Where the plugin and its state live

| Option | Pro | Con |
| --- | --- | --- |
| a. One admission plugin per region, on a configured router | Exact global view of link loads; simple; matches the simulator | Single point of failure; polling latency |
| b. One per router, each admitting for its own ingress flows | No central node | Needs agreement on shared link loads; races between ingress routers |

**Recommendation: (a).** State is soft and can be rebuilt: on restart the plugin
re-reads all tokens and contracts and re-admits in priority order. Inputs come from
admin-space queries to every router: `linkstate` for topology,
`route/successor/src/<a>/dst/<b>` for the hop sequence of each pair, and the
`subscriber` entries for attachment points. The plugin re-queries on token change
events; it subscribes to liveliness for `@detnet/**`. Per-router admission (b)
becomes a later experiment if signalling cost (item 10 in the open list) argues for
it.

## 5. Link capacity source

**Recommendation:** configured. The plugin config lists each router-to-router link with
a reservable capacity for the lane and an optional shared-risk group:

```json5
links: [
  { a: "r1", b: "r2", lane_capacity: "40mbit", srlg: "fibre-1" },
  { a: "r2", b: "r3", lane_capacity: "40mbit", srlg: "fibre-1" },
]
```

Links in one shared-risk group draw from one capacity pool, which handles two overlay
links over the same physical link. Measured statistics (feature `stats`) are used only
to alarm when lane traffic exceeds the sum of admitted contracts; they do not feed
admission. Measuring capacity is left out: on the testbed it is set by `tc` anyway.

## 6. Policing

The ingress router must cap each admitted flow at its contract and move it onto the
lane.

| Option | Needs | Verdict |
| --- | --- | --- |
| a. Existing interceptors: `qos/network` overwrite (priority `real_time`), `downsampling` (rate), `low_pass_filter` (size), rules generated by the plugin | Router restart per change, because interceptors are fixed at start | Prototype now |
| b. Same as (a), with interceptors rebuilt when `qos`, `downsampling` or `low_pass_filter` change at runtime | Upstream PR: call the existing `Tables::update_config` from the config-change listener | Recommended upstream PR |
| c. New token-bucket interceptor, burst-aware, with demotion of excess traffic | Fork, or an upstream PR making interceptor factories public to plugins | Only if (a)/(b) policing proves too coarse |

**Recommendation: (a) now, (b) as the first upstream PR.** Downsampling allows one message
per interval, which matches an RFC 9016 traffic specification with one packet per
interval; it does not allow bursts. Excess traffic is dropped, as RFC 9016 policing
does. Demotion to best effort needs (c). The plugin writes rules through
`@/<zid>/router/config/...` on each ingress router, which works without a restart
once (b) lands.

Default-deny: traffic that arrives at priority `real_time` without an admitted contract
is moved down by a catch-all `qos/network` rule on ingress interfaces, so unadmitted
traffic cannot enter the lane. Not yet checked: whether rules apply in config order,
so that the catch-all does not undo the per-flow rules.

## Resulting changes to the plan

- B1: contract types and the `@detnet/*` layout above.
- B2: lane mapping is ingress `qos/network` rules plus the `lane` link profile already
  used in A1; no new interceptor.
- B4: first PR is runtime regeneration of interceptors (6b); second is per-link
  statistics in the admin space if `stats` is insufficient.
- Track C step C4: admission plugin per region, configured capacities, admin-space polling.
- Test on the testbed: two admitted probes plus unadmitted `real_time` traffic; the
  unadmitted traffic must not raise the probes' tail.
