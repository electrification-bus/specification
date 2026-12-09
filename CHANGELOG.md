# Changelog

All notable changes to the Electrification Bus specification: the data models, capability catalogs, registries, and framework.

**This project is in rapid development and does not yet cut formal releases.** Changes are grouped by **date, not by release tag**. Each artifact (capability catalog, data model, registry) carries its own `Version:` in its document header, and those **per-artifact versions are the unit downstream implementations depend on** (see the [README status table](README.md#status) for the current set, and [`conventions/spec-provenance.md`](conventions/spec-provenance.md) for how a downstream pins them). This changelog records what changed and when, so an implementer can answer "what moved since I last synced?" without reading raw git history.

Entries are tagged with the affected artifact and a category (Added / Changed / Renamed / Deprecated / Removed / Fixed). The commit hash in parentheses links each entry to git history. Formal releases and version tags will begin once the specification stabilizes.

## 2026-12-09

### Added

- **data-model/distribution-enclosure** (0.14 -> 0.15): **`info/breaker-position`**, so a load circuit on a multi-load breaker can say which part of the breaker it occupies. The document already described the idea in prose, as a "manufacturer-specific sub-position label (top / bottom / inside / outside)" a load circuit MAY carry, but named no property, so there was nothing for a publisher to publish or a consumer to read.

  It matters wherever a multi-load breaker is modelled as a feed circuit with load circuits, because the load circuits are then distinguishable only by name and rating. A consumer judging a reading against the breakers behind it cannot tell which load is the tandem's top breaker and which the bottom, and on a tandem-quad cannot tell the two-pole load from the two single-pole ones. The value is a string enum, `TOP`, `BOTTOM`, `INSIDE` or `OUTSIDE`, and the catalog states which values each arrangement uses, since they follow the breaker's construction rather than the panel's geometry.

  A circuit that occupies its whole breaker **omits** the property rather than publishing a whole-breaker value. The alternative, an `ALL`-style value on every circuit, would put a retained property on every ordinary single-pole and two-pole circuit in a fleet to carry no information. The cost of omitting is that absence conflates "occupies the whole breaker" with "position unknown"; a consumer that needs to separate them reads `connection/fed-by-device-id`, which a load circuit always publishes and a whole-breaker circuit does not.

## 2026-08-20

### Added

- **framework** (0.8 -> 0.9), **capability/meter** (0.3 -> 0.4), **capability/switch** (0.2 -> 0.3): **`shared-with-device-ids`**, so a publisher can say that the hardware behind a capability covers more than its host device. A capability's coverage is otherwise defined by attachment, which is complete for the ordinary 1:1 case and is why no coverage property existed. Shared hardware is the exception attachment cannot express: one current transformer measuring a multi-circuit breaker's several branches, or one relay switching them. Previously a publisher could publish the value on every member (over-counting, with nothing warning the consumer), on one arbitrary member (under-counting), or omit the capability (truthful, and still the recommended fallback, but the measurement is then simply unavailable).

  The declaration is a `string`, MAY, carrying a comma-separated list of the **other** devices the same hardware covers, following the device-ID idiom `connection` already uses. It is a **peer list, symmetric and with no designated owner**: every member names all the others, and a publisher that names peers asymmetrically has published a defect rather than a shape a consumer must reconcile. Nominating one member as the holder of the value would reintroduce the arbitrary choice the property exists to remove.

  The declaration's shape and its symmetry rule live in `framework.md` under §"Capability coverage and shared hardware"; what sharing *means* for the values lives in each catalog, because it genuinely differs. On `meter` the values describe the whole group, so a consumer **MUST NOT** aggregate them across members: summing `active-power` over three circuits behind one sensor reports three times the real load, and the energy registers accumulate the group's flow once rather than once per member. On `switch` no aggregation caveat is needed, since `relay = OPEN` is independently true of every member; what the declaration carries there is a **control** consequence instead, that commanding one member commands all of them, which a consumer offering per-device control should surface before it acts.

  This had to be specified rather than left to a vendor extension, because the two options fail asymmetrically for a consumer that does not understand them: omitting the capability under-counts and fails safe, while publishing linked values that an unaware consumer sums over-counts and fails unsafe. An undocumented vendor property cannot carry a normative MUST NOT. Coverage of a co-measured thing that is *not* published as its own eBus device is out of scope at 0.x; the omit-the-capability convention still serves it. ([#10](https://github.com/electrification-bus/specification/issues/10))

### Changed

- **capability/power-flows** (0.1 -> 0.2): **reversed the reference direction** of `grid`, `battery` and `pv`, and stated for the first time the frame and the balance that make the four properties one coherent snapshot. 0.1 gave each property a sign in the terms natural to the thing it described (`grid` positive = importing, `battery` positive = discharging, `pv` positive = producing), which is three separately-reasoned conventions rather than one frame, and it never said how the four relate to each other. 0.2 applies a single reference direction to all four, **positive = out of the site node** toward the named entity, so exporting, charging and consuming are positive while importing, discharging and production are negative. `site` is unchanged, having already had that direction. That single frame is what closes the roll-up: the four now sum to zero, which the catalog states explicitly, together with the requirement that `site` be the *total* site load (including load the coordinator does not meter on its own branches) for the balance to hold, and a caution that a consumer must not recover an omitted flow as the negated sum of the others, since it cannot distinguish "no such source" from "not measured".

  Also new: an explicit statement that [`meter.md`](capabilities/meter.md)'s reference-direction rule does **not** govern this capability, a roll-up computed for the site as a whole not being a measurement taken at a metered point; and a table naming the three properties that are the **negation** of a `meter/active-power` published elsewhere by the same publisher (`grid` against the service `lugs` device, `battery` against the BESS device's own meter, `pv` against a backfeeding PV circuit). Both values of such a pair are correct in their own frame, but publishing one as a *copy* of the other is a sign inversion rather than a shortcut. That is easy to do when the two are derived from the same source value, which is why the relationship is now written down.

  This aligns the catalog with the reference implementer, which has published the 0.2 frame all along; the 0.1 text described no shipping publisher. **Unlike the 2026-07-31 reference-direction clarification, this is a real version bump and downstream lockfiles must re-pin**: an implementation written against 0.1 must invert `grid`, `battery` and `pv`. Property JSON, manifest, and README status table regenerated. Found when a partner integrator asked whether the convention was due to change between firmware releases, their integration having negated those three values from the start to compensate.

- **framework** (0.7 -> 0.8): defined **what a requirement level means, and where**, which the specification had never stated. The Conformance Latitude section said the keywords govern *how* a property is published "not **whether** a device publishes it", and that these documents are "not a checklist a conformant device must match" -- but read literally that voids `door`'s `state` MUST, `switch`'s `relay` MUST and `grid-forming`'s `capable` MUST, all of which are correct. The missing middle term is now written down next to the overshoot: **publishing a capability is itself the claim.** A capability catalog may set a *constitutive* property to MUST, one the capability exists to carry, because a publisher that cannot supply it omits the whole node; publishing `door` claims a monitored door. That escape hatch is what licenses the MUST, so a catalog carrying one now also carries an `## Absence semantics` section saying what absence of the node means. A device model, by contrast, answers "does this device type have this capability", and presence is not mandated: it recommends at SHOULD, and states MUST only where every conformant publisher can comply (a capability with no mandatory contents, such as `info`; or a host device that is itself omittable, such as a MID child).

  The vacuum was being filled by the inverted rule. **capabilities/meter.md:20** read "All properties are MAY at the capability level; a device model tightens specific properties to SHOULD or MUST (for example a utility meter's `imported-energy`, an enclosure's `active-power`)". Both cited examples are counterfactual: `devices/utility-meter.md:132` says "all `meter` properties are MAY here", and `devices/distribution-enclosure.md:113` sets `active-power` to SHOULD. The only document that ever followed the instruction is `devices/bess.md`, which is why it carried 15 of the corpus's MUST rows against 198 MAY and 67 SHOULD. `capabilities/grid.md:35` and `capabilities/soc.md:37` carried the same formulation and are reframed; `grid.md`'s is kept as the one legitimate role-scoped exception, since `islanding-state` is constitutive of a MID but the catalog cannot say so without binding utility meters that publish the same node.

- **data-model/bess** (0.14 -> 0.15): seven presence requirements relaxed to SHOULD, all of them values a proxied vendor API may simply not expose: the parent's `soc`, `meter` and `status` nodes, the battery child's per-pack `soc`, and the `soc`, `active-power` and `communication-state` property rows. `info` stays MUST on all five device types (no `info` property is itself MUST, so a publisher knowing only a device ID complies), and the two Notes cells that read as smuggled property mandates are reworded to say so. `grid` on the MID child and `meter` on the meter child stay MUST, both resting entirely on their host child being omittable, and each now says why. A new conformance-latitude paragraph states that only the parent device and its `info` node are intrinsic to a BESS.

- **capability/soc** (0.1 -> 0.2): added a floor, the one *new* requirement in this change. **At least one** of `soc` / `soe` MUST be present, in the form `doe.md` and `price.md` already use, because relaxing the BESS-side requirements would otherwise make it legal to publish a `soc` node containing only `total-energy-storage`, telling a consumer nothing about charge. A kWh-only publisher satisfies it via `soe`.

- **capability/{meter,switch,breaker,info,connection}**: added the `## Absence semantics` sections the new rule requires. `switch` was carrying the corpus's only unhatched MUST: `relay` was mandatory with nothing anywhere saying that omitting `switch` is the conformant way out. `meter` and `info` become load-bearing for the same reason once the BESS-side presence requirements come off, since they are where a consumer is now pointed to learn what absence means.

- **capability/grid-forming** (0.1 -> 0.2), **data-model/circuit** (0.3 -> 0.4), **data-model/distribution-enclosure** (0.13 -> 0.14), **convention/property-json** (0.2 -> 0.3), plus `CONTRIBUTING.md`, `capabilities/README.md` and both JSON schemas: wording aligned to the rule. `grid-forming`'s Req cells carried their qualifier inline as "MUST (when the capability is published)" -- the rule reinvented locally before it was written down -- now normalized, with the qualifier in the description where the generator can carry it. The lugs `meter` prose MUSTs in `distribution-enclosure.md:272` become a SHOULD table. The dead `req_default` key and the unimplemented "monotonic conformance" invariant are removed from `property-catalog.schema.json`.

- **tools/check-property-catalogs.py**: the new rule is now mechanically enforced rather than prose. The tool fails, in both modes, on any capability catalog that sets a property to MUST without carrying an `## Absence semantics` section. This is the invariant that keeps the rule from drifting back: the reason `switch.md` could carry an unhatched MUST indefinitely is that nothing checked. Mutation-verified against `door.md` and `switch.md`, each failing with exit 1 when its section is removed. Deliberately scoped to the Req column, so the value-constraint MUSTs in `charge-limit.md` and `voltage-response.md` Notes cells, which govern how a value is published rather than whether, do not trip it. `.github/workflows/spec-checks.yml` already runs this tool on every push and pull request, so no CI change is needed.

  **Nothing previously conformant becomes non-conformant.** Every level change is a relaxation, the corpus is DRAFT and every artifact is 0.x. The exposure is consumer-side: a consumer written against `bess.md` 0.14 could reasonably have assumed `soc`, `meter/active-power` and `status/communication-state` were always present on a BESS, and after this they are not. The `soc`/`soe` floor and the new absence sections are what limit that.

### Fixed

- **capability/power-flows** (0.2 -> 0.3): the negation table's `grid` row was stated unconditionally and is only true where the service lugs *are* the utility connection point. Two ordinary topologies break it: an upstream DER, such as a BESS wired between the utility and the main lugs, and an enclosure chain, where the enclosure is fed by another enclosure rather than by the service. In both, the lugs measure panel-side flow while `grid` measures utility-side flow, and the two differ by whatever the intervening device contributes or absorbs. A publisher computes `grid` from the lugs together with that device rather than by negating the lugs.

  The specification already documented the topology: `distribution-enclosure.md`'s worked multi-panel example is titled for an upstream Powerwall, and the reference simulator has always computed grid from the lugs *and* the BESS for exactly this reason, in a function named for it. The 0.2 table nonetheless assumed the simple case. `battery` and `pv` are unconditional and are unchanged: those describe the same flow as their counterpart in every topology.

  The row is qualified rather than removed, and the text now tells a consumer how to detect the case, by reading `fed-by-device-id` on the lugs device's `connection` node. Found against live hardware: a three-panel chain whose most upstream panel has both the PV array and a Powerwall sitting between the utility and its main lugs, where the lugs and `grid` legitimately disagree.

: rebuilt Example 2, whose `power-flows` block was never a capture of that panel. It was a verbatim transplant from the Tesla Powerwall example in [`devices/bess.md`](devices/bess.md), which describes a different site: `bess.md`'s site meter reads `-2750.0` with `imported-energy 99828300.0` / `exported-energy 5990700.0`, and Example 2 carried those same three numbers as `power-flows/grid` and the upstream lugs energy registers; its solar meter `5530.0` was `power-flows/pv`, and its load meter `2740.0` was `power-flows/site`. Every defect followed from that. The roll-up claimed the site was exporting while the panel's own `meter/active-power` and service lugs both read `2145.6` of import. It published 5530 W of PV generation although the example contains no PV device, no PV circuit and no PV in its prose. The four values summed to `+5520` rather than closing. And with the phantom generation removed, roughly 3.4 kW of load had no source at all: the EV charger alone draws 5350 W against a 2145.6 W import and an idle battery.

  Rebuilt around the install the example actually describes: the Powerwall discharges 4831.9 W to cover most of an EV charging session, the utility supplies the remaining 2145.6 W, and both balances now close exactly. Every enclosure terminal sums to zero in the enclosure frame (`2145.6 - 382.2 + 4831.9 - 5350.0 - 245.3 - 1000.0`), and the four `power-flows` values sum to zero in the site frame (`-2145.6 - 4831.9 + 0.0 + 6977.5`). Four consequential corrections fell out: the feedthrough lugs' `active-power` was positive, asserting a downstream backfeed that nothing in the example models and that no `power-flows` property could account for; the unprinted circuits behind the `...` elision now state their `-1000.0 W` aggregate, without which a reader cannot derive either balance; the proxied BESS child gained the `meter/active-power` that [`bess.md`](devices/bess.md) requires of it and that the example had simply omitted; and the closing note, which described "two sign frames in play", now describes three and works each balance, since `power-flows` is neither the enclosure frame nor a DER's device frame but the inverse of both.

- **integration-guide/bess-and-distribution-enclosure** (0.1 -> 0.2): the "Power-flows (brief)" section described the enclosure folding a BESS's `meter/active-power` into `power-flows/battery` without saying that the fold **inverts the sign**. It is the only prose in the specification that describes that derivation, and it was silent on the one step most likely to be got wrong, in the direction of getting it wrong: a reader following it literally would copy the value across. It now states the inversion and works the example, `4831.9` on the device against `-4831.9` on the enclosure.

- **data-model/distribution-enclosure**: the Example 2 `shed-forecast` block is internally inconsistent and is **not** fixed here, to keep this change to one subject. It reports 480 minutes to fall from `soc 98.5` to a `soc-threshold-shed` of 49, then only 240 more to consume the remaining 49%, so the battery drains twice as fast after load shedding as before it. Tracked separately.

## 2026-08-05

### Added

- **convention/property-json** (0.1 -> 0.2): documented **abstract unit tokens**. Four properties carry `"unit": "energy"` rather than a concrete unit (`soc`'s `soe`, `total-energy-storage` and `loadup-headroom`, and `info`'s `nameplate-capacity`), because a reservoir's stored-energy magnitudes are reported in the device's native energy unit: electrical `kWh` for a BESS, thermal `Wh` for a water heater, neither the same unit nor summable. That was stated only in `soc.md`'s prose, so nothing told a reader of the machine-readable catalogs that `"unit": "energy"` is a dimension rather than a unit, and `"unit": "energy"` and `"unit": "kWh"` were indistinguishable in shape. The convention now carries a token table and two rules that follow from it: a publisher MUST substitute a concrete unit in its runtime `$description` (the token is never published on the wire), and a consumer MUST read the unit from the runtime `$description` rather than the catalog for any property carrying a token, or it renders the literal string `energy`. `tools/check-property-catalogs.py` gains `ABSTRACT_UNITS` and `CONCRETE_UNITS` and now emits an advisory note for any unit that is neither, so a typo such as `enrgy` surfaces instead of passing silently as an opaque string; the current corpus produces zero notes. Advisory, never fatal, consistent with the descriptive-not-prescriptive stance: the note nudges, it does not constrain what a conformant publisher may do. Found while auditing a downstream implementation against the catalogs, via [python-sdk#27](https://github.com/electrification-bus/python-sdk/issues/27). ([#7](https://github.com/electrification-bus/specification/issues/7))

### Fixed

- **registry/device-types** (0.4 -> 0.5): registered four device-type identifiers that data-model documents already declare but the registry had never listed: `energy.ebus.device.utility-meter` (declared by `devices/utility-meter.md`, and the type the reference publisher in the Python SDK emits) plus the three BESS child roles `energy.ebus.device.battery`, `energy.ebus.device.inverter` and `energy.ebus.device.meter` (declared by `devices/bess.md`). The registry is descriptive rather than exhaustive and consumers must tolerate unknown `$type` values, so nothing was broken by the omission, but a registry that omits types its own data models declare cannot be used to check conformance, and a reader looking up a type a device actually publishes found nothing. The `meter` row notes its distinction from `utility-meter` (an internal metering point within a system, versus the utility's revenue meter at the service entrance), the two being easy to confuse. No data model changed: this is the registry catching up to them. Found while auditing a downstream implementation's capability table against the catalogs, via [python-sdk#27](https://github.com/electrification-bus/python-sdk/issues/27).

## 2026-07-31

### Fixed

- **capability/meter**, **data-model/distribution-enclosure**, **data-model/circuit**: specified the reference direction of a circuit's `meter` as **host-dependent**, resolving a disagreement between `meter.md` (which listed circuits under the default positive-is-imported direction), `distribution-enclosure.md` (silent on it), and the reference simulators. A circuit **hosted in a distribution enclosure** uses the **enclosure frame**: positive `active-power` is power into the enclosure busbar, so a consuming load reads negative `active-power` and accumulates `exported-energy`, while a backfeeding circuit reads positive and accumulates `imported-energy` (the same enclosure frame as the feed lugs and service entrance, so the enclosure's power balance closes: with positive = into the enclosure at every terminal, the signed powers sum to zero). A **standalone or instrument** circuit keeps the `meter.md` default (positive = consumption into the conductor). `meter.md` drops `circuits` from its default-direction list and adds the host-dependent clause; `distribution-enclosure.md` adds an explicit hosted-circuit reference-direction subsection, and its Example 2 load circuits now read negative; `circuit.md` adds a host-dependent note to its `meter` section and shows both frames in its examples. This aligns the spec to the reference implementer (SPAN), which already publishes the enclosure frame (its adapter maps the panel's branch fields through verbatim, sign preserved). The sign convention is prose, not encoded in the property catalogs, so no property, datatype, unit, or the `meter` default rule changed. In-place DRAFT clarification: the artifact versions are unchanged (`meter` 0.2, `distribution-enclosure` 0.12, `circuit` 0.3) and no downstream lockfile re-pin is required; only the document Date headers moved (manifest, README status table, and property JSON regenerated). A consumer that had read hosted-circuit signs under the default frame should verify against the enclosure frame.

## 2026-07-30

### Added

- **convention/property-json**: device profiles now cover every device model. Added `outlet`, `pdu`, `utility-meter`, and `water-heater` (`devices/*.json`) alongside `bess`, `circuit`, and `distribution-enclosure`; `proxy.md` has no profile (it is the proxy-publication convention and declares no device type). No version change: the profiles are generated siblings, co-versioned with their prose.

### Changed

- **framework** — added a "Conformance Latitude" clarification to the Conformance Language section, making the specification's permissive posture explicit: it describes what a device *can* and *should* publish, and *how*, not a fixed set every device must publish. A publisher publishes the subset it supports, MAY publish properties this spec does not define, and MAY widen or redefine a property's datatype or value set, provided it advertises the shape it publishes in its Homie 5 `$description` / `$format`. The RFC 2119 keywords govern *how* a property is published, not *whether*. Also noted that the capability catalogs, data models, and their machine-readable property-JSON siblings are a recommendation and a reference, not a checklist a conformant device must match. In-place DRAFT clarification: no mechanism or feature changed, the artifact version stays 0.7 and no downstream re-pin is required; only the document Date header moved.
- **capability/load-shed** 0.2 → 0.3: `load-shed/priority` is now **settable**. The catalog previously carried no settable attribute (read-only by default), but the property is intended to be writable so a consumer or host controller can set a circuit's shed class over the bus (for example, assigning which circuits shed first, or marking a circuit `NEVER`). Added the Settable column (`priority` = yes) and a note that a publisher unable to accept writes for internal reasons advertises it read-only (`$settable: false`) in its `$description`, a permitted deviation under the framework's conformance latitude. Additive for consumers (those that treated `priority` as read-only are unaffected); implementers of `load-shed` re-pin to 0.3, and the generated `circuit.json` load-shed `catalog_version` follows to 0.3.
- **capability/info** 0.1 → 0.2: added two optional identity / rating properties, and a Unit column to the identity table. `part-number` (string, MAY): a manufacturer part or SKU number that MAY differ from `model`, since distinct part numbers can designate the same model. `nameplate-capacity` (float, MAY, device-native energy unit): the rated nameplate energy capacity, a term of art for energy-storage devices (a BESS in kWh electrical, a storage water heater in Wh thermal); energy-storage device types SHOULD publish it, while power-rated devices (PV, inverter, EVSE) publish rated power via `nominal-power` instead. `nameplate-capacity` is the static rated reference for state of charge (`soc` is roughly `soe` / `nameplate-capacity`), distinct from the dynamic `total-energy-storage` in `soc` that the two diverge from as the reservoir degrades. It is promoted from a device-specific `info` property in `bess.md` to the shared core (BESS's `nominal-power` stays BESS-specific). Also tightened the `model` vs `part-number` distinction: `model` is the human-facing model or product designation (e.g. "Powerwall 2 AC", or a configuration code like "MAIN_32"), while `part-number` is the orderable part / SKU code (e.g. "1232100-00-E"); the device-specific `product-name` in `bess.md` is retired, since a product designation belongs in `model` and a metering-point role label in the device's Homie `$name`. Additive; implementers of `info` re-pin to 0.2, and every device profile's `info` `catalog_version` follows automatically.

### Renamed

- **directory `data-models/` renamed to `devices/`**: the per-device data models moved from `data-models/` to `devices/`, giving clean symmetry with the registries (`devices/` pairs with `registries/device-types.md`, as `capabilities/` pairs with `registries/capability-types.md`) and retiring the overloaded name (a capability catalog is itself a data model). `capabilities/` is unchanged, and every intra-repo link was updated. One-line redirect stubs remain at the old `data-models/*.md` paths for a deprecation window, so existing `blob/main/data-models/*.md` links still resolve. Downstream action: the lockfile pin key `implements.data-models` is renamed to `implements.devices` (see [`conventions/spec-provenance.md`](conventions/spec-provenance.md)); re-key and re-sync `.ebus-spec.json`. The generated `devices/*.json` device profiles moved with their prose.

### Fixed

- **data-model/distribution-enclosure**: the generated device profile (`devices/distribution-enclosure.json`) now composes the `breaker` capability for the enclosure's main breaker. The prose already declared it (the node tree, the conformance-latitude list, and the `pcs` section all reference the main-breaker rating published on `breaker/rating`), but the machine-readable profile omitted it because the section lacked a `Node type:` anchor. Added the anchoring `#### breaker` section so the profile matches the documented capability set. In-place DRAFT correction: the artifact version stays 0.12 and no downstream re-pin is required; only the document Date header moved.
- **capability/shed**: the generated catalog (`capabilities/shed.json`) now records the full `asserted-islanding-state` value set `NONE,ON_GRID,OFF_GRID`; it previously carried only `NONE`. The prose always declared the full set, but the generator's enum extractor reads only individually-backticked tokens, and this one row uniquely wrote its set as a single backticked `$format = "..."` string, so only the trailing `default` `NONE` was captured. Reworded the row to list the tokens as individually-backticked values so the extractor captures all three. In-place DRAFT correction: the artifact version stays 0.2 and no downstream re-pin is required; only the document Date header moved.

## 2026-07-29

### Added

- **convention/property-json** 0.1: a new convention defining machine-readable property definitions. Each versioned capability catalog and data-model document gains a co-located JSON sibling (`capabilities/<name>.json`, `devices/<name>.json`) generated from and verified against the prose. The JSON is descriptive, not prescriptive (per the framework Design Principles): a `capability-catalog` is the recommended, extensible property vocabulary for a capability (how to publish each property if you do; MAY by default, with datatypes and enum value sets a publisher may widen or redefine and advertise in `$format`), and a `device-profile` is a light, advisory composition of which capabilities each device type publishes plus the spec's capability-level Req guidance where stated. A device's runtime Homie `$description` remains authoritative for what it actually publishes. The JSON inherits its prose file's `Version:` (so an existing artifact pin covers both files and no new pin key is introduced), and stamps a `schema_version` token whose contract is this convention. See [`conventions/property-json.md`](conventions/property-json.md).

### Changed

- **data-model/circuit**: relocated the circuit's per-capability conformance and the `meter/active-power` requirement from prose into tables, so they are machine-readable (a prerequisite for the co-located property-definition JSON above). No conformance value changed: `info` remains MUST (always present), `connection` SHOULD, and `meter` / `switch` / `breaker` / `load-shed` / `pcs` remain optional (MAY, each published when the circuit has that function); `meter/active-power` remains SHOULD. Added a capability-level conformance table to the Circuit Device section and a per-property Req table to the `meter` section; the `info` and `pcs` property tables already carried a Req column. In-place DRAFT restatement: the artifact version stays 0.3 and no downstream lockfile re-pin is required; only the document Date header moved.

## 2026-07-15

### Changed

- **capability/pcs** 0.2 → 0.3 — restored the operator-set import limit as `operator-import-limit` (with `-enablement` / `-active` companions) and added `OPERATOR` to `binding-constraint`. This reinstates the fourth amps-native constraint the earlier de-conflation had folded away as `grid-import-limit`, under a provenance-correct name: an aggregator / fleet-operator cap set over a vendor management API (e.g. SPAN `SOURCE_FLEET_CONTROL_API`), distinct from `requested-import-limit` (homeowner-voluntary, `SOURCE_USER`) and from `doe` (the CSIP watts envelope). Also added per-source `-active` companions to every amps limit (`feed` / `off-grid` / `requested` / `operator`), mirroring the "enabled and activation conditions met" signal that `binding-constraint` (only the single winning source) does not carry; sharpened `requested-import-limit` to the voluntary, self-imposed case; and noted that the source set is vendor-neutral and extensible via `$format`. The amps-native limit family now mirrors SPAN's Gen3 PowerUp `ConfigurableServiceLimit` map 1:1. Additive; no break to the prior 0.2 surface.

### Fixed

- **capability/shed** — corrected the `soc-priority.v1` worked example to model the real two-sided hysteresis it uses in practice: the single `soc-threshold` scalar becomes a shed/release **pair** (`soc-threshold-shed` / `soc-threshold-release`, defaults 49 / 51), with the deadband between them preventing relay chatter when aggregate BESS SoC hovers at the setpoint. Illustration-only: the `shed` capability contract (the `asserted-islanding-state` and `policy` properties, and the `json` escape-hatch mechanism) is unchanged, and `soc-priority.v1`'s parameter schema is publisher-advertised in `$format`, not normative here. In-place DRAFT fix: the artifact version stays 0.1 and no downstream lockfile re-pin is required; only the document Date header moved (manifest + README status table regenerated).

## 2026-07-12

### Added

- **capability/shed** 0.1 — canonicalized the enclosure-wide shed controls into a versioned catalog, completing the capability-catalog completeness backlog (every registered capability now has a catalog, except the allowlisted device-defining `water-heater`). `shed` is the settable, write-side sibling of the read-only `shed-forecast`: two inputs to one auto-shed engine. `asserted-islanding-state` (unchanged mechanism) is now framed as a *scoped* fallback (it overrides the effective islanding-state of the host's own premises-segment island, consistent with the islanding-scopes model, not a global bit). The standalone `soc-threshold` scalar is **retired** in favor of a self-describing `policy` document.

### Changed

- **framework** 0.6 → 0.7 — broadened design principle #10 from "scalars by default; `json` only for atomic compounds" to **"scalars by default; `json` as the escape hatch."** Homie 5 is scalar-first; `json` is the deliberate fallback for a value a scalar cannot represent, now for **two** reasons: *atomicity* (a compound applied as one unit, as before) and *expressiveness* (an open-ended or structured scheme no fixed scalar or enum can capture, made self-describing by a JSON Schema in `$format`). The `json-datatype` framework-feature description was updated to match.
- **capability/shed policy** — the shed algorithm and its tunable parameters are now one settable `json` property, `shed/policy` = `{ "algorithm": <id>, "parameters": { … } }`, whose parameter shape is advertised as a JSON Schema in `$format`. This is the *expressiveness* use of principle #10: the model is no longer tied to one algorithm. The `algorithm` id is the behavioral contract (a consumer that recognizes it may tune; one that does not treats the policy as opaque). SPAN's scheme becomes the worked `soc-priority.v1` example. Supersedes the earlier per-trigger companion-scalar convention (`shed/soc-threshold`).
- **capability/load-shed** 0.1 → 0.2 — extensibility section rewritten to reference `shed/policy` instead of the companion-scalar rule; added a note that `load-shed/priority`'s datatype is implementation-determined (`enum` by default, but MAY be `json` with a JSON Schema `$format` for schemes that need structured per-circuit policy — the same escape hatch, per principle #10).
- **data-model/distribution-enclosure** 0.9 → 0.10, **registry/capability-types** → 0.19 — the inline `shed` spec re-pointed to `capabilities/shed.md` (keeping the enclosure-specific interaction note: the `soc-priority.v1` algorithm and the comm-status observation); `soc-threshold` references updated to `policy.parameters.soc-threshold`.
- **capability/pcs** 0.1 → 0.2, **data-model/distribution-enclosure** 0.10 → 0.11 — clarified how `pcs` relates to the full set of grid-coordination capabilities (additive, non-breaking; no property changes). Added a "Relationship to the other grid-coordination capabilities" section drawing the **hard-limit vs coordination-signal** line: the constraints that compose into the `pcs` `min()` (its own FSR / off-grid / requested amps limits, plus `doe` in watts and `voltage-response` in volts) versus the coordination signals that do **not** (`price`, `grid-event`, `flex`, which shape how the site operates *beneath* the enforced limit rather than setting it). Records the sorting rule (physically-enforced-regardless-of-command belongs in the `min()`; incentivizes-or-requests does not) and closes the open `setpoint-source` question: `binding-constraint` already reports the enforced limit's provenance, so no new property is needed.

## 2026-07-11

### Fixed

- **capability/meter** — corrected the reactive-power and reactive-energy unit strings from `VAR` / `VARh` to the lowercase `var` / `varh`: the IEC 80000-6 standardized symbol, and the casing the [Homie convention](https://github.com/electrification-bus/convention)'s recommended-unit list uses for SI symbols (`W`, `Hz`, `Pa`, ...). This also removes an internal inconsistency: `devices/bess.md` already used the lowercase `var` (its Enphase mapping notes the source is "already var"). Apparent power/energy (`VA` / `VAh`) were already correct and are unchanged. In-place DRAFT fix: `$unit` is an advisory display attribute (consumers dispatch on property ID and datatype, not the unit string), so the artifact version stays 0.1 and no downstream lockfile re-pin is required; only the document Date header moved (manifest + README status table regenerated).

### Added

- **capability/soc** 0.1 and **capability/status** 0.1 — canonicalized these cross-cutting capabilities into standalone versioned catalogs. They were defined only inline in the data models, so they could not be pinned in a downstream lockfile or tracked for drift. `soc` reconciles the BESS electrical reservoir and the water-heater thermal reservoir; `status` defines the `fault-state` / `communication-state` / `active-alerts` core plus device-specific diagnostics.
- **capability/pcs** 0.1 — **re-architected** and canonicalized, de-conflating `doe` from `pcs`. Previously the enclosure `pcs` was an amps import-limit family that re-published the DOE (`grid-import-limit`) and voltage-support (`undervoltage-import-limit`) reductions as amps slots, conflating `doe` / `voltage-response` with `pcs` and flattening every constraint into amps at the data-model layer. Now `pcs` is the premises Firm Service Rating **plus** the `min()` arbitrator: it carries the amps-native limits (`feed` / `off-grid` / `requested`), the effective `import-limit`, and a `binding-constraint` (`FSR` / `DOE` / `VOLTAGE` / ...). The grid envelope (`doe`, watts) and voltage baseline (`voltage-response`, volts) stay in their own native-unit capabilities and are reconciled, not re-copied in amps. Adds the failsafe structure (always-on FSR + voltage baseline beneath the time-bounded DOE; never revert to unlimited). Removed `breaker-rating` (→ `breaker/rating`, the enclosure now publishes `breaker` for its main breaker) and `grid-islandable` (superseded by the islanding-scopes model in `bess.md`: an enclosure's backup capability is derivable from the capability set (a MID `grid` child for a premises-wiring island, or an `output-island` for a device-output island), so a dedicated flag is redundant by design). **Breaking** for `pcs` publishers/consumers; `doe.md` / `voltage-response.md` get one-line pointer updates (no redesign). Grounded in the PowerUp constraint-classes analysis.
- **capability/dispatch** 0.1 and **capability/charge-limit** 0.1; **`config` retired** — the generic `config` grab-bag decomposed. BESS: `nominal-power`→`info`, `operational-state`→`status`, `backup-reserve` / `available-*-power`→`dispatch` (which was defined inline in `bess.md` and **unregistered** — now registered and catalogued). EVSE: `max-charge-current`→`charge-limit/installer-max`, `user-max-charge-current`→`charge-limit/owner-limit`, a `min()`-composed charge-current ceiling where every reduction (owner / HEMS / grid / PCS) lowers the one limit and the lowest wins. **Breaking** for `config` publishers. Also extended `tools/check-capability-catalogs.py` to flag used-but-unregistered capabilities (it caught `dispatch`).
- **capability/load-shed** 0.1 — canonicalized and **corrected a stale registry entry**: the circuit load-shed capability was registered as `energy.ebus.capability.priority` and listed properties (`relay-controllable`, PCS metadata) that had since moved to `switch` / `pcs`. Registered the real `energy.ebus.capability.load-shed` node (its topic is `load-shed/priority`), retired the `priority` entry, and authored the catalog.
- **capability/door** 0.1, **capability/output-island** 0.1, **capability/demand** 0.1, **capability/power-quality** 0.1 — canonicalized into versioned catalogs (completeness backlog).
- **capability/grid-forming** 0.1, **capability/power-flows** 0.1, **capability/shed-forecast** 0.1 — canonicalized into versioned catalogs (completeness backlog).
- **capability/grid** 0.1 — canonicalized the grid-boundary capability (grid-tied versus islanded, sensed utility-supply health, and the grid-forming-entity) into a versioned catalog; a MID publishes the islanding subset, a utility meter the supply-health subset (framework principle #7).
- **capability-catalog completeness policy** — every capability is potentially cross-cutting, so every capability now has (or requires) a standalone versioned catalog; a *device-defining* capability (e.g. `water-heater`) is the allowlisted exception. Added `tools/check-capability-catalogs.py` to enforce this and surface the remaining canonicalization backlog, and documented the policy in `capabilities/README.md`.

### Renamed

- **data-model/bess** 0.8 → 0.9 — normalized the `status` property names to the canonical catalog core: `communication` → `communication-state`, `device-fault` → `fault-state` (value sets aligned to `OK`/`DEGRADED`/`LOST`/`UNKNOWN` and `OK`/`FAULT`/`UNKNOWN`). **Breaking for BESS publishers and consumers.**

### Changed

- **data-model/water-heater** 0.2 → 0.3, **data-model/distribution-enclosure** 0.3 → 0.4, **data-model/utility-meter** 0.3 → 0.4 — the `soc` / `status` sections now reference the new catalogs, keeping only device-specific properties.
- **registry/capability-types** → 0.12 — `soc` / `status` re-pointed to their catalogs.
- **data-model/bess** 0.9 → 0.10, **data-model/distribution-enclosure** 0.4 → 0.5, **data-model/utility-meter** 0.4 → 0.5, **registry/capability-types** → 0.13 — the `grid` sections / row now reference `capabilities/grid.md`.
- **data-model/bess** 0.10 → 0.11, **data-model/distribution-enclosure** 0.5 → 0.6, **registry/capability-types** → 0.14 — `grid-forming` / `power-flows` / `shed-forecast` re-pointed to their catalogs.
- **data-model/bess** 0.11 → 0.12, **data-model/distribution-enclosure** 0.6 → 0.7, **data-model/utility-meter** 0.5 → 0.6, **registry/capability-types** → 0.15 — `door` / `output-island` / `demand` / `power-quality` re-pointed to their catalogs.
- **data-model/bess** 0.12 → 0.13, **data-model/distribution-enclosure** 0.7 → 0.8, **registry/capability-types** → 0.17 — the `config` decomposition.
- **data-model/distribution-enclosure** 0.8 → 0.9, **data-model/circuit** 0.2 → 0.3, **registry/capability-types** → 0.18 — the `pcs` re-architecture (`doe`/`voltage-response`/`breaker` catalogs touched for pointer/publisher updates, no version change).
- **data-model/circuit** 0.1 → 0.2, **registry/capability-types** → 0.16, **framework** 0.5 → 0.6 — `load-shed` re-pointed to its catalog; the stale `capability.priority` identifier corrected to `capability.load-shed` in the registry and the framework capability list.

## 2026-07-10

### Added

- **capability/grid-event** 0.1 — new catalog: the grid's demand-response asks and grid-condition alerts (conservation, critical-peak, grid emergency) as one site-level, publish-only signal, parallel to `price` and `doe`. Anchored on OpenADR 3, IEEE 2030.5 DRLC, CTA-2045-B, and the CAISO Flex Alert / EEA hierarchy. (`4e752e7`)
- **capability/voltage-response** 0.1 — new catalog: the load-side undervoltage current-reduction (a Volt-Watt analog). Static undervoltage setpoint as the primary form, optional proportional curve; enforced through a new `pcs` `undervoltage-import-limit` slot. (`58415de`)
- **capability/flex** 0.1 — new canonical catalog for the flexible-load control-and-feedback surface (broken out of `water-heater.md`). (`a03fba6`)
- **process** — added `CHANGELOG.md`, the `conventions/` area with the `.ebus-spec.json` provenance-lockfile convention (`conventions/spec-provenance.md`), a generated `spec-manifest.json`, and `tools/gen-spec-manifest.py` (which generates the manifest and the README status table from document headers). Added `tools/drift-report.py`, which checks downstream `.ebus-spec.json` lockfiles against the manifest on the artifact, framework, and feature axes; the manifest now also carries the framework feature list.

### Renamed

- **capability/price** (was `tariff`) — the capability reports the price *value*, not the rate *structure* (rate structure is out of scope). Identifier is now `energy.ebus.capability.price`. (`b11ae8c`)
- **capability/flex** (was `dr`) — canonicalized and renamed. `event` → `request`, `dr-response` → `response`, `opted-out` boolean → `opt-out` four-way enum (NONE/LOCAL/GRID/ALL); `throttle-granularity` removed in favor of the device advertising its control surface in the `request` `$format` JSONSchema; added optional `request.cause`. **Breaking for publishers/controllers of the former `dr` capability.** (`a03fba6`)

### Changed

- **data-model/distribution-enclosure** 0.2 → 0.3 — may now publish `doe` (the acting-on envelope), `price`, `grid-event`, and `voltage-response`; the `pcs` import-limit family gains the `undervoltage-import-limit` slot. (`f663073`, `4e752e7`, `58415de`, `a03fba6`)
- **data-model/utility-meter** 0.2 → 0.3 — added the `price` section; trimmed `doe` to reference the catalog. (`b11ae8c`)
- **data-model/water-heater** 0.1 → 0.2 — the `dr` section is replaced by a reference to `capabilities/flex.md`, keeping only the water-heater-specific `LOAD_UP` thermal refinements. (`a03fba6`)
- **registry/capability-types** → 0.11 — rows added / repointed for `doe`, `price`, `grid-event`, `voltage-response`, and `flex`; `pcs` retermed.
- **framework** 0.4 → 0.5 — added the **Framework Features** list: canonical identifiers for the reusable framework mechanisms (parent-child model, `json` datatype, `$format` JSONSchema, settable properties, discovery, mTLS, proxy publishers), which downstream libraries declare via their provenance lockfile `supports`.

### Deferred

- **capability/policy-envelope** and **capability/settlement-proof** (CSIP3 PSSN) — deferred pending PSSN ratification. `settlement-proof` is to be rescoped to a lightweight compliance report, not a settlement-grade cryptographic proof.

## 2026-07-09

### Added

- **capability/doe** 0.1 — canonicalized the dynamic operating envelope into a catalog, and made it **publisher-agnostic**: a distribution enclosure may now publish it (the envelope it is acting on), not only a utility meter. (`f663073`, `4b308b6`)

### Changed

- **capability/pcs** — retired the coined "CSL" umbrella term; anchored on UL 3141 PIL / PEL and IEEE 2030.5 DOE. The import-limit family composes by `min()` (most-restrictive-wins). (`a409d43`)

## 2026-07-05

### Added

- **capabilities/ area** — introduced canonical cross-cutting capability catalogs (defined once, referenced by many data models); piloted **breaker** 0.1 and **switch** 0.1. (`71ee1ce`)
- **capability/meter** 0.1 — canonical metering catalog; reconciled the metering divergence across device types. (`a4fe552`)
- **capability/info** 0.1 — canonical shared-identity catalog. (`9c2cf02`)
- **capability/connection** 0.1 — canonical wiring-topology catalog; filled topology gaps (backup boundary, `feeds-role`, service / protection ratings). (`f6b7f77`)
- **data-model/circuit** 0.1 — extracted the circuit as its own container-neutral data model; models tandem / quad breakers as a feed circuit over per-load circuits. (`e0b9980`, `3af661a`)

### Changed

- **data-models (all)** — de-SPAN audit: demoted baked-in SPAN smart-panel MUSTs (metered / switchable invariants) to optional. (`9d48cca`)
- **data-model/distribution-enclosure** — PV / EVSE / MID identity profiles and the proxied BESS child now reference `capabilities/info.md` and `bess.md`. (`3178701`, `96fbca3`)

## 2026-07-04

### Added

- **extensions/ area** — added the extensions area and the `energy.ebus.imported` Homie extension; promoted `extensions/imported.md` to STABLE 1.0.0. (`7264ff3`, `a2ce6da`, `9ee4afd`)

## 2026-07-01

### Changed

- **capability/doe** — modeled the operating envelope as per-direction `json` arrays. (`a1cd3bd`)
- **data-model/distribution-enclosure** — redesigned the shed override as a bidirectional `asserted-islanding-state` enum; shed-override acceptance is comm-loss only. (`c01a0b1`, `201f535`)
- **data-model/bess** — modeled a coordinated multi-unit BESS on N circuits. (`b7c37c6`)
- **data-model/water-heater** — documented why the demand-response event uses the `json` datatype (atomicity). (`8cbb9af`)

## 2026-06-27

### Added

- **data-model/water-heater** 0.1 — new data model: a storage water heater as a controllable, grid-flexible load and dispatchable thermal-storage resource, with CTA-2045-B / Rheem-EcoNet / Matter / Cala worked example bindings. (`f6ad9cc`, `db0ae8e`)
- **data-model/pdu** 0.1 and **data-model/outlet** 0.1 — new data models for plug-in power distribution units and their outlets. (`d46fe7f`)

### Changed

- **data-model/bess** — modeled plug-in batteries and UPS devices (the device-output island). (`d46fe7f`)

## 2026-06-08

### Changed

- **integration-guide/utility-meter-and-distribution-enclosure** — honour the DOE valid-until window by default. (`dbb4755`)
- **data-model/utility-meter** — `doe` power-limit properties are integers, not floats. (`7d6c120`)

## 2026-06-07

### Added

- **data-model/bess** 0.6 — landed the BESS (battery energy storage system) data model. (`f78b754`, `040f479`)
- **device.bridge** — added `energy.ebus.device.bridge`, a device type for standalone proxy hosts. (`e8d4949`, `6b3bd05`)
- Repository governance: added `CONTRIBUTING.md`; expanded the README Governance section and status table. (`336eefe`, `42b239d`)

### Changed

- Established **"Electrification Bus"** as the canonical project name, with "eBus" as the nickname. (`a553c4c`)
- Pre-public audit pass and `NOTICES.md` trademark section. (`38a35b9`, `84bd449`)

## 2026-06-06

### Added

- **framework** 0.3.0 — landed the framework specification on main (renamed from `specification.md`): network architecture, discovery (mDNS, with an `auth_methods` TXT record), messaging (MQTT / Homie), broker hosting, TLS / mTLS client authentication, proxy publishers, and design principles. (`893e8c7`, `26c636f`, `a9f142d`, `b1233d7`)
- **data-model/utility-meter** — landed the utility-meter data model and the utility-meter ↔ distribution-enclosure integration guide; registered its capability types. (`1cbd614`, `eb50d04`)
- **registry/external-id-schemes** 0.1 — new registry. (`4e3dac9`)
- **capability/doe** — added to the utility meter for utility-signaled service limits, with the doe → pcs integration guide. (`27d44c9`, `f5386d9`)

### Changed

- **registry/circuit-tags** — broadened applicability beyond circuits. (`657d75b`)
- Dropped the `capability.` prefix from Homie node IDs across the spec; pinned the Homie node-ID character set. (`392390b`, `43a2413`)

## 2026-06-05

### Added

- **data-model/utility-meter** 0.1 (exploratory) — first draft of the utility-meter data model. (`7462fe9`)

## Earlier

The earliest framework working draft predates this window; see `git log` for full detail.
