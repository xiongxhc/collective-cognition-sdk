# Collective Cognition Specification

This directory contains the implemented Normative Stable SourceRecord `0.1.0`, Portable Cognition `0.1.0`, [Host Integration `0.1.0`](host-integration.md), Runtime and Security Profile `0.1.0`, Cross-Connector Interoperability Profile `0.1.0`, and [Collective Cognition Charter `1.0.0`](collective-cognition-charter.md) contracts plus compatibility baselines `0.1.0` through `0.11.0` and candidate baseline `1.0.0-rc.1`. Runtime and Security Profile `0.1.0` is implemented, full local-gate verified, and independently reviewed. The private `0.11.0` Slice A contract candidate packages the Charter, standalone cognitive-object and cognition-event schemas and fixtures, reference projection validators, and seven additive root projection exports. The checked [public API reference](../docs/public-api.md), historical [Distribution Readiness Profile `0.1.0`](distribution-readiness.md), [RFC 0009](../rfcs/0009-public-api-and-distribution-readiness.md), [RFC 0010](../rfcs/0010-durable-cognition-workflow.md), [RFC 0011](../rfcs/0011-cross-connector-interoperability.md), and [RFC 0012](../rfcs/0012-phase-3-charter-and-stable-package.md) document the current supported surface without authorizing npm publication. The runnable TypeScript code and emitted package artifacts are the current reference implementation. Package `0.11.0` remains private and unpublished. The current package is release candidate `1.0.0-rc.1`; its publication guard is removed, it is not published, and its publication stays blocked on registry-name confirmation and accountable-human approval. The repository makes no production-readiness, adoption, certification, cross-language-standard, or long-term-support claim.

The private, unpublished `0.11.0` Slice A is integrated on `main` at merge commit `669b3ed3a30cccee098730fe6cf558bc37e18ac5` via PR #15; its PR checks all passed. Post-merge CI run `32950251966` passed all eight jobs, including Node `24.14.0` Ubuntu job `98119822963`, which passed "runs a fictional external host through an explicit source fixture and SQLite target". This records supported-runtime CI acceptance only; real-device acceptance, public RC/stable publication, npm OIDC/bootstrap work, production readiness, adoption, certification, SLA, and LTS remain pending or unclaimed.

## Current Architecture

The current direction is defined by:

- the [implemented cognitive-core design](https://github.com/xiongxhc/collective-cognition-sdk/blob/main/docs/superpowers/specs/2026-07-24-collective-cognition-core-design.md);
- the [approved universal-ingestion design](https://github.com/xiongxhc/collective-cognition-sdk/blob/main/docs/superpowers/specs/2026-07-24-universal-ingestion-design.md).
- the [approved compatibility, versioning, and deprecation design](../docs/superpowers/specs/2026-07-27-compatibility-versioning-deprecation-design.md).
- the [implemented and final-review verified Portable Cognition design](../docs/superpowers/specs/2026-07-27-portable-cognition-contract-design.md).
- the [SQLite cognition-store design](../docs/superpowers/specs/2026-07-29-sqlite-cognition-store-design.md), which is implemented and final-review verified.
- [RFC 0006: Maintained Source Connectors](../rfcs/0006-maintained-source-connectors.md), implemented and final-review verified.
- the implemented and final-review verified [Markdown cognition adapter guide](../docs/markdown-cognition-adapter-guide.md) and [RFC 0007](../rfcs/0007-markdown-cognition-adapter.md).
- [RFC 0008: Runtime and Security Profile](../rfcs/0008-runtime-security-profile.md), implemented and verified with the versioned JSON inventory at `collective-cognition-sdk/runtime-security/0.1.0`.
- [RFC 0009: Public API and Distribution Readiness](../rfcs/0009-public-api-and-distribution-readiness.md), implemented with a checked API reference and descriptive JSON inventory at `collective-cognition-sdk/distribution-readiness/0.1.0`.
- [RFC 0010: Durable Cognition Workflow](../rfcs/0010-durable-cognition-workflow.md), implemented with source-neutral workflow and SQLite workflow-store subpaths plus a closed installed executable.
- [RFC 0012: Phase 3 Charter and Stable Package](../rfcs/0012-phase-3-charter-and-stable-package.md), whose integrated private Slice A packages the Charter, projection, conformance, external-host, and compatibility boundary without changing immutable historical contracts; public release gates remain open.

The core design and Phase 2 universal ingestion are implemented and final-review verified locally. [RFC 0001](../rfcs/0001-universal-source-record-ingestion.md) records the implemented ingestion semantics.

The governing boundary is:

```text
external material → neutral SourceRecord → explicit promotion → CognitiveObject
```

The implemented architecture has four explicit layers: source collection produces neutral `SourceRecord` values; cognition defines Charter-governed objects, events, transitions, authorization, and errors; projections validate language-neutral cognitive-object and cognition-event resources without persistence; and external hosts own authentication, isolation, storage, publication, recovery, and operational policy.

The historical team-memory direct-to-Evidence path was replaced. `SourceRecord` remains the universal boundary. Team-memory is one maintained compatible connector below a versioned subpath, not SDK root behavior.

## Start Here

- Review the [roadmap](https://github.com/xiongxhc/collective-cognition-sdk/blob/main/docs/ROADMAP.md) and distinguish completed phases from planned ones.
- Run `npm test`, `npx tsc --noEmit`, `npm run check`, `npm run example`, `npm run example:portable`, `npm run example:host`, `npm run example:markdown`, `npm run example:workflow`, `npm run example:interoperability`, `npm run example:stable-host:acceptance`, and `npm run pack:check` for the complete private Slice A gate. The public `npm run example:stable-host -- ...` command separately requires the explicit absolute source-record and cognition-database paths documented in the README.
- Run `npm run example:markdown` for a self-cleaning temporary Markdown target; it does not access a vault or database.
- Read the normative [`SourceRecord 0.1.0` contract](source-record.md) and its [`JSON Schema`](schemas/0.1.0/source-record.schema.json).
- Read the normative [`Portable Cognition 0.1.0` contract](portable-cognition.md), its [`JSON Schema`](schemas/0.1.0/portable-cognition.schema.json), and its [conformance fixtures](conformance/0.1.0/portable-cognition/).
- Read the normative [Host Integration Contract `0.1.0`](host-integration.md) and [RFC 0004](../rfcs/0004-host-integration-contract.md) before changing host-owned cognition persistence, publication, replay, or read behavior.
- Read the normative [Runtime and Security Profile `0.1.0`](runtime-security.md) and [RFC 0008](../rfcs/0008-runtime-security-profile.md) before changing authentication, encryption, tenant or workspace isolation, durable publication recovery, or the boundary between `sdk-enforced`, `conformance-verified`, `host-required`, and `out-of-scope` controls.
- Read the [Collective Cognition Charter `1.0.0`](collective-cognition-charter.md), resolve `collective-cognition-sdk/charter/1.0.0`, and use the versioned cognitive-object and cognition-event schemas and fixtures before changing language-neutral projection semantics.
- Import `collective-cognition-sdk/runtime-security/0.1.0` when a host needs the machine-readable inventory; the JSON tells a host what remains unimplemented and does not enforce host-required controls.
- Use the checked [public API reference](../docs/public-api.md) for supported imports and executables. Read the normative [Distribution Readiness Profile `0.1.0`](distribution-readiness.md), its [machine-readable JSON](distribution-readiness/0.1.0/profile.json), and [RFC 0009](../rfcs/0009-public-api-and-distribution-readiness.md) before changing package-channel status, release gates, publication blockers, or non-claims.
- Read the candidate profile extension and Release Evidence Record sections of [distribution-readiness.md](distribution-readiness.md) before authoring a `0.2.0-rc.N` profile or a release record. Candidate profiles add `supportedRuntime`, `supportBoundaries`, and `plannedPublication` to the closed shape; release evidence is verified by [`scripts/verify-release-evidence.mjs`](../scripts/verify-release-evidence.mjs) and a release archive by [`scripts/verify-package-archive.mjs`](../scripts/verify-package-archive.mjs). Neither script publishes, authenticates, or grants release authority.
- Read the [Durable Cognition Workflow Guide](../docs/durable-cognition-workflow-guide.md) and [RFC 0010](../rfcs/0010-durable-cognition-workflow.md) before changing atomic workflow composition, SQLite workflow schema version `2`, downstream publication/projection outcomes, or the installed workflow CLI.
- Read [RFC 0005](../rfcs/0005-sqlite-cognition-store.md) before changing the optional SQLite adapter, its source/cognition separation, or its package subpath.
- Read [RFC 0006](../rfcs/0006-maintained-source-connectors.md) and the [connector author guide](../docs/connector-author-guide.md) before changing connector packaging, conformance, source identity, or maintained mapping behavior.
- Read the normative [compatibility policy](compatibility.md), [baseline `0.1.0`](compatibility/0.1.0/baseline.json), and [change cases](compatibility/0.1.0/change-cases.jsonl).
- Run `npm run test:schema` for the combined SourceRecord, Portable Cognition, standalone cognitive-object, standalone cognition-event, and linked lifecycle schema gate; `pack:check` and npm prepack inherit it.
- Run `node --test tests/conformance.test.ts` for the canonical SourceRecord suite.
- Run `npm run build` and `npm run test:compatibility` for baseline checks.
- Inspect [`conformance/0.1.0/source-record/valid.jsonl`](conformance/0.1.0/source-record/valid.jsonl) and [`conformance/0.1.0/source-record/invalid.jsonl`](conformance/0.1.0/source-record/invalid.jsonl).
- Review RFC 0001 before changing ingestion semantics or connector boundaries.
- Review [RFC 0002](../rfcs/0002-compatibility-versioning-and-deprecation.md) before changing compatibility, versioning, or deprecation semantics.
- Review [RFC 0003](../rfcs/0003-portable-cognition-contract.md) before changing Portable Cognition exchange semantics.
- Inspect the [compatibility test](../tests/compatibility.test.mjs) and its [approved design](../docs/superpowers/specs/2026-07-27-compatibility-versioning-deprecation-design.md).
- Use the [RFC process](../rfcs/README.md) for semantic, compatibility, or governance changes.

## Normative SourceRecord 0.1.0

`source-record.md` defines the normative serialized, lifecycle, collision, and trust-boundary rules. `schemas/0.1.0/source-record.schema.json` is the language-neutral Draft 2020-12 structural contract. The package exposes that schema at `collective-cognition-sdk/schemas/source-record/0.1.0`.

`conformance/0.1.0/source-record/valid.jsonl` contains canonical SourceRecords directly. It covers every JSON content shape, optional source instance, observed time, offset and fractional timestamps, opaque caller-supplied integrity metadata, actor, context, and colon- or dot-namespaced extensions. The SDK does not verify `contentHash` syntax or bind it to `content`; an external trust boundary must perform any such verification.

`conformance/0.1.0/source-record/invalid.jsonl` contains fixture envelopes with:

- `description`: the invalid case;
- `ruleId`: the normative SourceRecord rule;
- `expectedCode`: the stable error code;
- optional `validationLayer`: `lexical` for pre-parse checks or `runtime` for schema-inexpressible rules;
- exactly one of `record` or lossless `recordJson`: the SourceRecord value to validate.

The invalid corpus covers every machine-checkable rule `SR-001` through `SR-011`, including lossless lexical cases for duplicate member names and lone surrogates and a runtime-layer depth-257 fixture for the schema-inexpressible recursive bound. The valid corpus includes the depth-256 boundary. The schema suite proves strict compilation and rejection of schema-layer fixtures even when `format` assertion is disabled. The runtime conformance suite verifies all fixtures through SDK and CLI outcomes plus equivalent canonical JSON and JSONL results. Focused runtime suites additionally enforce direct-object parity, immutable accepted values, revision collision behavior, bounded normalization, promotion identity, sanitized diagnostics, and fail-closed authorization. Connector tests prove team-memory defaults to raw omission and that team-memory and Git emit valid records under the same SourceRecord contract.

## Supported Experimental Connector Surfaces

Connector conformance is available at
`collective-cognition-sdk/connector-conformance/0.1.0`. It validates connector
output, duplicate revision keys, normative round trips, and optional repeated
determinism without defining discovery, credentials, scheduling, transport,
interpretation, promotion, or persistence.

The first maintained compatible connector is available at
`collective-cognition-sdk/connectors/team-memory/0.1.0`. It reads an explicitly
selected structural `teammem-event-ledger/1` SQLite database, requires public
non-secret `sourceInstance` identity, omits raw content by default, and does
not depend on `team-memory-agent`. The dedicated
`collective-cognition-teammem` CLI exports canonical SourceRecord JSONL only.

Package `0.10.0` introduced two maintained connectors; current private package `0.11.0` preserves both. The second is available at
`collective-cognition-sdk/connectors/git/0.1.0`; it performs read-only bounded
collection from an explicit local repository through a local Git executable,
follows first-parent history from the exact tip, and keeps full message and
author-email fields behind disabled-by-default privacy options. The
[Git connector guide](../docs/git-connector-guide.md) defines its closed
options and sanitized errors. There is no Git CLI.

[Cross-Connector Interoperability Profile `0.1.0`](interoperability.md) and its
versioned resources are owned by `collective-cognition-sdk-maintainers`. The
profile proves the maintained pair can use one generic ingestion path; it adds
no connector registry, plugin discovery or runtime, network connector,
scheduler, or automatic cognition.

External connectors may live in independent repositories and packages. They
can import the root SourceRecord API plus the conformance subpath without
importing the maintained connector. Conformance is not certification, does
not imply endorsement, and is not an LTS commitment.

## Supported Experimental Markdown Projection

The source checkout and current private package `0.11.0` preserve the deterministic read-only Markdown cognition
adapter. It projects selected Portable Cognition `0.1.0` cognitive objects and
events into an explicitly initialized managed directory with stable paths,
marker/manifest ownership, conflict detection, and optional safe pruning. It
does not persist cognition, discover a vault, require Obsidian or Git, or
import human Markdown edits. Its explicit `99,999,999` object and event target
version ceiling keeps every managed object revision path within the fixed
eight-digit grammar and fails before target I/O. The intended package subpath is
`collective-cognition-sdk/adapters/markdown/0.1.0`, introduced in private package `0.6.0`.
Its compatibility baseline, clean-consumer verification, temporary-vault
acceptance, and independent whole-branch review are complete. Bundled Node.js
`24.14.0` passed `444` tests with `1` expected skip, the focused version
boundary passed `41/41`, two temporary team-vault runs passed, and
typecheck/check/examples/pack/diff verification was clean. Acceptance used
temporary vaults only. The adapter remains Supported Experimental rather than a
Normative Stable contract.
See the [operator guide](../docs/markdown-cognition-adapter-guide.md) and
[RFC 0007](../rfcs/0007-markdown-cognition-adapter.md).

## Normative Portable Cognition 0.1.0

`portable-cognition.md` defines the Normative Stable serialized exchange contract for cognitive objects, cognition events, transition contexts, authorization decisions, and serializable domain errors. `schemas/0.1.0/portable-cognition.schema.json` is its language-neutral Draft 2020-12 structural contract. The package exposes the schema at `collective-cognition-sdk/schemas/portable-cognition/0.1.0` and its valid, invalid, and cognitive-loop fixtures through versioned conformance subpaths.

The Charter's standalone projection resources are also Normative Stable: `collective-cognition-sdk/schemas/cognitive-object/0.1.0`, `collective-cognition-sdk/schemas/cognition-event/0.1.0`, cognitive-object valid and invalid fixtures, and cognition-event valid, invalid, and lifecycle fixtures. The package root exposes `COGNITIVE_OBJECT_PROJECTION_VERSION`, `COGNITION_EVENT_PROJECTION_VERSION`, `COGNITION_PROJECTION_MAX_JSON_DEPTH`, `deserializeCognitiveObjectProjection`, `deserializeCognitionEventProjection`, `validateCognitiveObjectProjection`, and `validateCognitionEventProjection` as the seven-member reference TypeScript projection surface.

The contract provides an envelope and runtime codec, not identity authentication, authorization-policy execution, connector packaging, runtime policy, or security policy. Confirmation metadata remains an assertion rather than proof of a human approval. The domain-error shape has no dedicated stack, cause, exception-name, or path fields, and the runtime does not automatically project caught exceptions; caller-supplied `message` and `details` still require host filtering for secrets, paths, and operational details. `npm run test:schema` runs the Portable Cognition suite together with SourceRecord and both standalone projection suites.

## Normative Host Integration 0.1.0

[`host-integration.md`](host-integration.md) defines the accepted host-owned persistence and publication boundary for Portable Cognition records. It requires detached immutable snapshots, versioned object-revision and event identities, coherent transition commits, observable atomicity, optimistic concurrency, persistence-before-publication, event-ID publication idempotency, recoverable `committed_but_unpublished` outcomes, and deterministic detached reads.

The contract is storage and transport neutral: it does not require a database, queue, transaction manager, automatic retries, or exactly-once downstream effects. Hosts operate only on explicit cognition targets and never discover, inspect, or couple to a SourceRecord store through these ports. The reusable host conformance runner, focused host suites, and host recovery example provide current executable evidence, and Host Integration `0.1.0` is implemented and final-review verified. The optional SQLite `CognitionStore` reference adapter is available only through `collective-cognition-sdk/stores/sqlite/0.1.0`; it is implemented and final-review verified. A host needs these ports only when it chooses to persist or publish cognition after explicit promotion; source collectors do not depend on them. Security policy, publication readiness, durable publication, and additional production adapters remain deferred.

## Normative Compatibility Baselines

`compatibility.md` defines the normative compatibility, versioning, and deprecation policy. Baselines `0.1.0` through `0.10.0` remain byte-immutable historical records. Historical `0.10.0` additively introduced the maintained Git connector, Interoperability Profile resources, RFC 0011, reference exchange, and guide while preserving root export names and every earlier package entrypoint. Current `compatibility/0.11.0/baseline.json` additively records the Charter, standalone projection schemas and fixtures, seven root projection exports, external-host evidence, and all eight new resource subpaths while retaining every historical package entrypoint and executable contract. Candidate `compatibility/1.0.0-rc.1/baseline.json` records the same root, executable, and error inventories under `packagePolicyVersion` `1.0.0` and adds the `./compatibility/1.0.0-rc.1` and `./distribution-readiness/0.2.0-rc.1` resource subpaths without changing any earlier entrypoint. The package exposes each baseline at `collective-cognition-sdk/compatibility/<version>`.

SourceRecord `0.1.0`, Portable Cognition `0.1.0`, Host Integration `0.1.0`, Runtime and Security Profile `0.1.0`, Distribution Readiness Profile `0.1.0`, Interoperability Profile `0.1.0`, Collective Cognition Charter `1.0.0`, the standalone cognitive projection schemas and fixtures, and compatibility baselines `0.1.0` through `0.11.0` plus candidate baseline `1.0.0-rc.1` are Normative Stable. Before `1.0.0`, the package root, installed CLIs, maintained connectors and adapters, validators, and declared non-normative subpaths are Supported Experimental. Unexported modules remain Internal. Under `packagePolicyVersion` `1.0.0`, Supported Experimental is an operational-maturity label and every surface classified in `STAB-002` is protected by Semantic Versioning. The SQLite stores are self-contained, and no shared `sqlite-internal` source, JavaScript, or declaration module is built or packaged. Compatibility checks detect exact baseline drift, independently hash public declaration entrypoint closures, and exercise supported historical migrations; they do not automatically determine semantic compatibility or certify host behavior.

The private, unpublished `0.11.0` Slice A is integrated on `main` at merge commit `669b3ed3a30cccee098730fe6cf558bc37e18ac5` via PR #15; its PR checks all passed. Post-merge CI run `32950251966` passed all eight jobs, including Node `24.14.0` Ubuntu job `98119822963`, which passed "runs a fictional external host through an explicit source fixture and SQLite target". This records supported-runtime CI acceptance only; real-device acceptance, public RC/stable publication, npm OIDC/bootstrap work, production readiness, adoption, certification, SLA, and LTS remain pending or unclaimed. Phase 3 as a whole remains in progress, while Phase 4 and Phase 5 remain complete historical slices.

## Planned Normative Content

Remaining specification work will add additional type-specific cognitive-object semantics and versioned machine-readable schemas where Portable Cognition's intentionally open `data` fields are insufficient. The Host Integration Contract already maps every rule to runtime validation, conformance evidence, or an explicit prose-only rationale.

Release-candidate work still requires stable-package policy and migration closure, a release-candidate compatibility baseline and readiness profile, and release-candidate archive evidence. Stable publication then requires registry-name confirmation, explicit accountable-human approval, OIDC trusted publication, stable-tag and stable-baseline verification, and post-publication evidence. The `1.0.0-rc.1` release commit removes `"private": true` from the manifest; it performs no npm package publication, tag, or registry mutation.

Implementation details specific to TypeScript, SQLite, Markdown, a UI, one connector, or one organization do not belong in the language-neutral core specification.

## Contribution Acceptance

A specification contribution must:

1. identify a concrete user or interoperability problem;
2. state normative behavior with `MUST`, `MUST NOT`, `SHOULD`, and `MAY`;
3. preserve attribution, provenance, immutable history, and human authority;
4. keep source collection separate from cognitive interpretation;
5. include valid, invalid, and compatibility fixtures when machine-checkable;
6. document migration, privacy, and deferral implications;
7. update the reference implementation or explicitly track implementation as deferred;
8. reconcile every affected Markdown document.

Accepted text must not silently infer decisions, truth, evidence status, organizational values, consent, or authority from raw source material.
