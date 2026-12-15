# CR-EO-02 — Telecom-Operator Enterprise Ontology (Phase 2)

> **Paired with [CR-ESA-02](./CR-ESA-02.md)** — telecom-operator sector content lands in lock-step across both pillars. The two CRs share Phase boundaries and a single phase-pick menu; review both before proceeding.

## Status

- **State:** Proposed — paired phase plan and decision register reconciled; implementation awaits explicit phase selection and required decisions.
- **Series tag:** `CR-EO` (Enterprise Ontology).
- **Sibling CR:** `CR-ESA-02` (telecom-operator semantic architecture asset) — same phase boundaries.
- **Predecessors:** `CR-EO-01` (Phase 1 MERGED — `802c183` on `technehub-labs/dea-ontology`); `CR-AR-01` (Phase 1 MERGED — assessment-registry scope extension runtime enables `asset_class: ontological` registration).
- **Successors (parked):** CR-EO-03 (cloud service provider sector — paired with CR-ESA-03); CR-EO-04 (Phase 4 promotion of `dea-catalog-ontologies` — fintech + healthcare); CR-EO-05 (Phase 6 EO Maturity Assessment on `Assessment-Models/dea-catalog-assessment-tools`).
- **Visibility target:** Private at land; promoted to public after this Phase ships (mirroring ESA-1 / EO-1 promotion pattern).
- **Phase authority:** Shared phase plan and decision register in this CR are mirrored in CR-ESA-02; paired PRs are required for each phase.

## Primary objective

Deliver the first sector-specific **Enterprise Ontology** under [`technehub-labs/dea-ontology`](https://github.com/technehub-labs/dea-ontology) — for the **telecom operator** sector — with a structural separation between the **business-area** and the **technology-area** of the sector, and within the technology-area an explicit subset of **natively-reusable big topics** that are factored out as cross-sector candidates.

The deliverable establishes the pattern every future sector ontology follows; the telecom choice is the proving ground for the business/tech split.

## Why now

EO-01 Phase 1 grounded the discipline (CHARTER + TENETS + three axioms with ECF derivation). Without a first sector, the discipline has no concrete instantiation. Telecom was chosen as the first pair because it is one of the two sectors with the deepest existing semantic-asset ecosystem in industry (TMForum SID/ODA, GSMA, ONF, 3GPP, MEF, ETSI ZSM) — the reuse-from-existing is highest here, and the cross-sector reuse case for the technology-area is strongest here (telecom radio/RAN, OSS/BSS, charging, identity, network-as-a-service primitives are reused by other sectors).

The user's 2026-08-27 directive specified the architectural split:
> "For the telecom ontology we need to separate business-area from technology-area in order to manage the evolution. Also within technology area there will be the key big topics that are natively reusable, and those that are technology type and domain specific."

This CR implements that directive.

## Architectural principle

**The telecom-operator Enterprise Ontology is organised along two orthogonal axes that cross-cut every tenet extension, every axiom, and every ontology file.**

### Axis 1 — area (business / technology)

| Area | Scope | Audience | Evolution cadence |
|---|---|---|---|
| **business-area** | What the telecom operator *does*: customer-facing products (mobile plans, fixed broadband, enterprise connectivity, IoT, content), commercial relationships (B2C subscribers, B2B enterprises, B2B2X partners), commercial processes (order-to-activate, bill-to-pay, retention), regulatory compliance (telecom licensing, lawful intercept, data sovereignty). | Product managers, commercial architects, regulatory affairs, customer-experience designers. | Slower (months to quarters). Driven by market shifts, regulatory changes, M&A. |
| **technology-area** | How the operator *delivers*: network domains (RAN, transport, core, OSS/BSS), service platforms (charging, identity, policy, messaging), data platforms (CDR/data-lake, real-time analytics), integration patterns (TMForum Open Digital Architecture, ONF SDN controllers), operational concerns (observability, AIOps, assurance). | Network architects, platform engineers, SRE/Ops, integration engineers. | Faster (weeks to months). Driven by vendor releases, standards evolution, technology refresh. |

### Axis 2 — reusability (within technology-area only)

| Subset | Definition | Cross-sector reuse |
|---|---|---|
| **natively-reusable big topics** | Subject matter that is **the same** across multiple sectors and therefore should be authored once and imported (not redefined). Examples: charging / billing primitives, identity / authentication primitives, observability / AIOps primitives, network-as-a-service primitives, message-bus / event-stream primitives. | Strong candidates for promotion to `technehub-labs/eo-shared-technology-primitives` (a sibling repo) or to the parent EO repo's `axioms/` extension. |
| **technology-type** | Subject matter that is **telecom-specific** but reusable within the telecom sector across multiple operators / vendors. Examples: 3GPP-defined network functions (AMF, SMF, UPF), TMForum SID entities (Customer, Service, Resource), GSMA-defined identifiers (IMSI, MSISDN, ICCID). | Sector-internal reuse. Not promoted to cross-sector. |
| **domain-specific** | Single-operator or single-deployment concerns (vendor-specific configuration, deployment-instance identifiers, internal-only topology). | Not reused. Lives only in operator-private extensions. |

### Why the split

1. **Evolution management.** Business-area axioms change on the order of months (new product, regulatory change); technology-area axioms change on the order of weeks (vendor release, standards update). Conflating them creates noisy change logs and forces every business-domain expert to review every technology change. Separating them lets each area evolve at its own cadence.
2. **Reuse factoring.** The natively-reusable subset is the *prime candidate* for cross-sector promotion. Until you explicitly separate it from the technology-type and domain-specific subsets, you cannot factor it out without rewriting. The split is the precondition for reuse.
3. **Cross-discipline discipline.** ESA owns *how meaning is organised*; EO owns *what is formally asserted*. Both pillars must honour the same area + reusability axes — otherwise semantic-layer architecture drifts from formal ontology. CR-ESA-02 mirrors this split.

## Scope

### In scope

- The paired phases defined in the Shared phase plan and governed by the Shared decision register.
- EO owns formal ontological commitments, OWL/RDF axioms, ontology imports, upper-ontology alignment, reasoning-profile declaration, ontology lifecycle and external ontology mappings.
- ESA owns the semantic-architecture organisation and semantic-layer assets. EO provides the formal definitions and mapping assertions that ESA may reference; it does not duplicate ESA vocabulary, taxonomy, thesaurus or KG records.

### Out of scope

- ESA-side semantic-layer architecture and vocabulary/graph assets, owned by CR-ESA-02.
- Other sectors, including cloud service providers, banking, healthcare and government, which require separate paired CRs.
- Operator-private production ontologies, configurations and deployment-instance data. Phase 2.3d establishes extension boundaries only.
- Registry admission decisions, which remain owned by Assessment Registry even when both sector repositories provide registration material.

## Boundaries with sibling CRs

| Concern | Owner | Cross-ref |
|---|---|---|
| Telecom semantic-layer architecture (vocabularies, taxonomy, thesaurus, ontology-as-layer, KG) | ESA-02 | EO-02 axioms implement ESA-02 semantic-layer architecture |
| Telecom formal OWL/RDF axioms + area + reusability split | EO-02 | ESA-02 semantic-layer architecture references EO-02 area split |
| Sector upper-ontology choice + reasoning profile | EO-02 | ESA-02 vocabulary governance respects EO-02 profile |
| Sector lifecycle policy (semver + mapping-to-replacement) | EO-02 | ESA-02 vocabulary lifecycle policy aligns with EO-02 ontology lifecycle |
| Cross-sector reusable technology primitives | EO-02 (at the location selected under D-06) | ESA-02 vocabulary governance for shared primitives |
| Cross-ontology mappings (TMForum SID, 3GPP, GSMA, …) | EO-02 | Mappings are EO assets (formal); ESA references them in concept-graph topology |
| Registry entry for telecom sector | EO-02 + ESA-02 (paired) | Both register through AR (CR-AR-01) |
| Phase 4 promotion of `dea-catalog-ontologies` | CR-EO-04 / CR-ESA-04 | Telecom patterns inform promotion mechanics |

## Design constraints

1. **Two-axis split is non-negotiable.** Per the 2026-08-27 directive. Every axiom file declares its area (`business-area` or `technology-area`) and its reusability classification (`reusable` / `type` / `domain`) in the `oecc:` header. Violations are non-conformant by definition.
2. **No conflation across the split.** Business-area axioms must not import technology-area axioms; technology-area axioms may import business-area axioms only when the technology serves the business (e.g. a charging-service axiom may reference the Product entity in business-area). The directionality is one-way: business-area is upstream.
3. **Reusable subset is minimal at first.** The initial telecom sector declares at most 5–8 natively-reusable big topics. The selection criteria are explicit (see decision D-05; decision gate Phase 2.3b) — every topic must clear the "used in at least one other sector candidate" bar, or be on a documented roadmap for cross-sector use.
4. **`oecc:` header on every axiom file.** Per Axiom 1 of EO-01 — this is structural, not optional. The `oecc:` header includes the area + reusability classification per Constraint 1.
5. **Lifecycle policy per Axiom 3 of EO-01.** Semver (breaking axiom change = major bump); mapping-to-replacement declared for any deprecation.
6. **Methodical + incremental.** Per the 2026-08-27 directive. Each phase lands in a single PR with full scorecard + verification; no big-bang rollouts.
7. **No content outside the telecom sector.** This CR ships telecom content only. Cloud-service-provider and other sectors are deferred to CR-EO-03+.
8. **Land-as-authored.** This CR doc ships verbatim into `change-requests/CR-EO-02.md`. Sector content lands in paired ESA/EO sector folders; both follow the shared decision register and paired phase-gate review before any Phase 2.x PR is opened.

## Phasing rule (per the 2026-08-27 directive)

Every Phase 2.x PR for the telecom-operator sector MUST satisfy four explicit, visible conditions before it can be merged. These conditions are non-negotiable; they exist to ensure the area + reusability split and the evolution path are *demonstrable* in every PR, not merely declared in the CR doc.

| # | Condition | What it produces (visible artifact) | Why |
|---|---|---|---|
| **PR-1** | **Visible deliverable.** Each PR ships a governed, reviewable artifact. For Phase 2.1, the sector README and declaration tenet are the formal declaration artifacts; later phases add semantic-layer or ontology records, mappings and manifests as specified. | The diff for the PR is the deliverable; reading the diff shows the split in action. | Splits that live only in docs drift. The artifact is the proof. |
| **PR-2** | **Visible evolution path.** Each PR's `CHANGELOG.md` entry in `sectors/telecom-operator/` shows the prior state → new state delta in tabular form, naming every class / property / vocabulary / axiom that changed. | A row per PR with columns `what`, `where` (ECF cell / axiom / edge kind), `area` (business / technology-reusable / technology-type / technology-domain), `why`, `impact on reusable subset` (none / added / reclassified / deprecated). | Evolution cannot be managed if it is not visible. The table makes the split auditable. |
| **PR-3** | **Visible split.** The PR diff must demonstrate the area + reusability classification for every new artifact: the `oecc:` header on every ontology file from its first introduction; the frontmatter / metadata block on every semantic-layer file from its first introduction; the directory placement under `ontology/{business,technology/{reusable,type,domain}}/`. | One PR cannot add a business-area axiom that *also* declares itself technology-reusable — the split is enforced by the directory + the header, not by convention. | Conflation across the split is the failure mode the directive targets; making it visible prevents it. |
| **PR-4** | **Visible evolution path before content lands.** Phase 2.1 (sector README + sector declaration tenet) explicitly shows the evolution path of the sector: the order in which subsequent phases add content, the reusability-subset boundary that gates Phase 2.3b, the cross-sector candidate list. Phase 2.2 (tenet extensions) explicitly shows the evolution path of each tenet extension: which base axiom it extends, which ECF cells it populates, what triggers a reclassification. | A reader of `sectors/telecom-operator/README.md` + `tenets/` files can answer "what changes next, and why" without reading the CR doc. | Evolution managed visibly is evolution managed. The CR is a planning artifact; the sector folder is the running record. |

### PR-gate checklist (every Phase 2.x PR)

Each PR's description MUST include:

```
## PR-gate checklist (CR-EO-02 / CR-ESA-02 Phasing rule)

- [ ] PR-1 — Visible deliverable: list every new governed artifact under `sectors/telecom-operator/...` with a one-line summary; Phase 2.1 declaration documents qualify as the formal artifacts
- [ ] PR-2 — Visible evolution path: include a CHANGELOG.md delta table (what / where / area / why / impact on reusable subset)
- [ ] PR-3 — Visible split: confirm the Phase 2.1 declaration records the classification; from Phase 2.3 onward confirm each ontology / semantic artifact has classification in header / frontmatter / directory placement
- [ ] PR-4 — Visible evolution path before content lands: confirm the previous phase's evolution-path declaration is updated by this PR (cite the file + line)
```

A PR that fails any of the four conditions is non-conformant; review is blocked until the conditions are met. The CR-ESA-02 paired CR applies the same rule to the ESA-side semantic-layer stack.

### Reclassification protocol (Constraint 6 + Phasing rule)

When a sector artifact moves between reusability classifications (e.g. an axiom originally in `technology/type/` is later identified as cross-sector reusable and moves to `technology/reusable/`), the move is itself a Phase. It triggers:

1. A sector-tenet amendment citing the new ECF cells populated.
2. A CHANGELOG.md delta row with `impact on reusable subset: reclassified`.
3. A mapping-to-replacement declaration (Axiom 3 of EO-01) on the original location, so consumers that referenced the old location continue to resolve.
4. A registry entry update (CR-AR-01 §Phase 1 axes coherence).

Reclassification is **not** a silent rename; it is a first-class lifecycle event under the phasing rule.



## Shared phase plan

CR-ESA-02 and CR-EO-02 are delivered as paired, phase-aligned changes. A phase may contain repository-specific artifacts, but both sides must be reviewed together and their paired PRs must identify the same phase. There is no separate final phase in which one repository retroactively delivers the other's work.

| Phase | Shared objective | ESA deliverable | EO deliverable |
|---|---|---|---|
| **2.1** | Sector declaration and evolution path | sectors/telecom-operator/README.md; tenets/01-sector-declaration.md; sector CHANGELOG.md | sectors/telecom-operator/README.md; tenets/01-sector-declaration.md; sector CHANGELOG.md |
| **2.2** | Sector commitments and foundational declarations | Extensions to the three ESA tenets, with ECF derivations and area/reusability implications | Extensions to the three EO tenets, with ECF derivations; upper-ontology and reasoning-profile decisions recorded here |
| **2.3a** | Business-area semantic foundation | Business vocabularies, taxonomy, thesaurus and KG assertions | Business-area ontology axioms |
| **2.3b** | Natively reusable technology topics | ESA semantic-layer assets that reference, never copy, the shared primitives selected under D-06 | Reusable technology ontology axioms and their shared-primitive import/reference contract |
| **2.3c** | Telecom technology-type topics | Telecom-specific/type vocabularies and semantic-layer assets | Telecom technology-type ontology axioms |
| **2.3d** | Operator/domain-specific extension boundary | Domain-specific namespace and README stubs only; operator content remains out of scope | Domain-specific namespace and README stubs only; operator content remains out of scope |
| **2.4** | Cross-model relationships and interoperability | Concept-graph edge-kind inventory, directionality and cardinality rules | External ontology mappings, alignment assertions and mapping provenance |
| **2.5** | Lifecycle and compatibility governance | Vocabulary lifecycle declarations, ownership and deprecation/replacement paths | Ontology lifecycle, versioning and compatibility declarations |
| **2.6** | Coordinated registry publication | ESA semantic asset registration material and paired registry submission | EO ontological asset registration material and paired registry submission |

**Phase 2.1 is deliberately limited to declaration.** It does not decide the upper ontology, reasoning profile, reusable-topic membership, mapping targets, or registry schema. Those decisions are recorded in the decision register below and resolved at their assigned phase gates.

**Per-file metadata is incremental, not deferred.** Every ontology file introduced in Phases 2.3a–2.3d must carry the required oecc header from its first commit. The same applies to ESA semantic-layer metadata and area/reusability classification. Phase 2.5 governs lifecycle policy; it is not a catch-up phase for missing structural metadata.

**Paired delivery rule:** each phase is one coordinated delivery unit. Where implementation requires two PRs, both PR descriptions reference the paired PR, use the same phase identifier, and are reviewed against the same decision register and phase acceptance criteria. Phase 2.6 additionally requires coordination with Assessment Registry; a local manifest is not registry admission.

## Shared decision register

The following numbered decisions replace the informal and undefined numbered-pick references in the original drafts. The register is authoritative for both CRs. A decision is not considered selected merely because options or a recommendation are documented here. Unless marked baseline, it remains open until explicitly approved in the paired CR review.

| ID | Decision | Options / decision criteria | Decision gate | Status |
|---|---|---|---|---|
| **D-01** | Area and reusability classification | Baseline: business-area versus technology-area; only the technology area is subdivided into reusable, type and domain. Classification is mutually exclusive for each asset at a given version. | Phase 2.1 | **Baseline agreed by this paired CR** |
| **D-02** | Sector ownership and accountable design authority | Name a sector asset owner and accountable review authority; if no named design partner is available, retain an explicit unassigned/TBD state and do not imply approval or ownership. | Before Phase 2.1 merge | **Open** |
| **D-03** | Upper-ontology alignment | Options include no external upper ontology (none) or a justified alignment to a named upper ontology. Evaluate semantic fit, licensing, governance, interoperability and migration cost. No candidate is preselected. | Phase 2.2 | **Open** |
| **D-04** | Reasoning profile | Select a profile only after ontology scope, expressivity needs, expected scale and reasoner/tool support are assessed. OWL 2 EL is a candidate, not a default decision. | Phase 2.2, before Phase 2.3a ontology axioms | **Open** |
| **D-05** | Reusable technology-topic selection | Select no more than 5–8 initial topics. Each must be demonstrably cross-sector reusable or supported by a documented cross-sector roadmap; distinguish genuinely shared concepts from telecom-specific implementations. | Phase 2.3b | **Open** |
| **D-06** | Shared primitive location and authority | Choose either a dedicated eo-shared-technology-primitives repository or a governed reusable area in dea-ontology. Decide ownership, identifiers, versioning, imports and change control before reusable axioms are authored. ESA references the selected authority; it does not copy its definitions. | Before Phase 2.3b | **Open** |
| **D-07** | External mapping targets and scope | Candidate sources include TM Forum SID, 3GPP, GSMA and other justified standards. Select a bounded target set using authority, version availability, licensing, scope relevance and mapping maintenance cost. Do not infer endorsement of ODA or any candidate source. | Phase 2.4 | **Open** |
| **D-08** | Lifecycle ownership and compatibility policy | Assign accountable owners; define versioning, compatibility, deprecation, replacement and provenance rules consistently for vocabularies and ontology assets. | Phase 2.5 | **Open** |
| **D-09** | Registry publication contract | Confirm eligible asset classes, required manifest fields, compatibility axes and admission workflow with Assessment Registry. Local files do not constitute registry admission. | Phase 2.6 | **Open** |

### Decision control

1. D-01 is the agreed architectural baseline and must be reflected consistently in both sector declarations.
2. D-02 must be resolved before Phase 2.1 is merged; an explicit TBD may be recorded only if the governance authority accepts an unassigned owner state.
3. D-03 and D-04 must be resolved before formal ontology axioms are authored in Phase 2.3a.
4. D-05 and D-06 must be resolved before Phase 2.3b.
5. D-07 must be resolved before Phase 2.4 mappings are authored.
6. D-08 and D-09 must be resolved before Phase 2.5 and Phase 2.6 respectively.
7. Any change to a selected decision is a governed change recorded in both CRs and the relevant sector changelogs. A decision in one repository does not silently amend the paired repository.

## Definition of Done for this proposal PR

## Definition of Done for this proposal PR

This proposal PR ships ONLY:

1. Repository state — `technehub-labs/dea-ontology` at Phase 1 merged state (currently `802c183`).
2. `change-requests/CR-EO-02.md` (this doc, verbatim).
3. `change-requests/README.md` row linking this CR.

**Not shipped in this PR:** sector content (lives in Phase 2.1–2.7); mapping declarations (Phase 2.4); registry entry (Phase 2.6); ESA-side sector content (CR-ESA-02, parallel).

## Risks

1. **Over-decomposition of the reusable subset.** Risk: the natively-reusable set becomes so large it is no longer "minimal at first." Mitigation: hard cap of 5–8 topics for Phase 2.3b; selection criteria must clear "used in at least one other sector candidate" bar or be on a documented cross-sector roadmap.
2. **Upper-ontology choice contention.** Risk: the telecom community debates BFO vs DOLCE vs SUMO vs TMForum's own foundational model. Mitigation: D-03 requires a documented comparison and explicit approval; no candidate is preselected.
3. **Reusable-extraction thrash.** Risk: as more sectors land, the reusable subset needs re-classification. Mitigation: lifecycle policy (Axiom 3) governs re-classification as a deprecation event with mapping-to-replacement.
4. **Cross-sector mapping scope creep.** Risk: TMForum SID, 3GPP, GSMA, ONF, MEF, ETSI ZSM, ODA — too many to map in one cycle. Mitigation: Phase 2.4 maps the D-07 approved mapping-target selections only; additional mappings ship in a separately approved later sector phase.
5. **Drift from ESA side.** Risk: EO-02 area + reusability split diverges from ESA-02 area + reusability split. Mitigation: paired CRs with shared decision D-01 (area + reusability classification scheme); the two sectors mirror each other in concept-graph edges vs formal axioms.
6. **Empty Phase 2.1 perception.** Risk: Phase 2.1 (sector README + sector declaration tenet) looks trivial. Mitigation: the sector README carries the area + reusability classification framework, which is the structural foundation — every subsequent axiom file inherits from it.

## Decision status

Decision status and approval gates are maintained in the shared decision register above. No open decision is silently treated as selected.

## References

## References

- [CR-EO-01 — Enterprise Ontology umbrella](https://github.com/technehub-labs/dea-ontology/blob/main/change-requests/CR-EO-01.md) (MERGED Phase 1).
- [CR-ESA-02 — Telecom-Operator Semantic Architecture (paired)](./CR-ESA-02.md).
- ECF: [`technehub-labs/dea-metaframework`](https://github.com/technehub-labs/dea-metaframework).
- Concepts Model: [`technehub-labs/dea-concepts-model`](https://github.com/technehub-labs/dea-concepts-model).
- Metamodel: [`technehub-labs/dea-metamodel`](https://github.com/technehub-labs/dea-metamodel) (CR-8; 1.0.0).
- Sibling: CR-EO-01 (Enterprise Ontology grounding — MERGED Phase 1).
- Parallel: CR-AR-01 (assessment-registry scope extension runtime — MERGED Phase 1).
- Predecessor (Phase 4 promotion target): [`technehub-labs/dea-catalog-ontologies`](https://github.com/technehub-labs/dea-catalog-ontologies).
