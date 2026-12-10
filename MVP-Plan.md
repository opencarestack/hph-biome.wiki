# HPH Biome: Laboratory Extraction and Analysis Skill Design

## Purpose and status

This document is the product and implementation plan for extending **HPH Biome
(`hph-biome`)** into a laboratory-document extraction, professional correction,
and evidence-linked analysis capability within **HiperHealth's medical encounter
pipeline**.

It describes **what must happen, when it happens, why it is necessary, which
component owns it, what is persisted, and what must be verified**. It is not a
code implementation, a standalone clinical-platform specification, or a claim
that the planned capabilities already exist.

The design preserves HPH Biome's two-package architecture:

- **`hphbiome`:** reusable domain logic without a HiperHealth dependency.
- **`hphbiome-hiperhealth`:** a thin adapter to HiperHealth's skill interfaces.
- **`skills/hphbiome`:** installable channel manifest and entry-point bridge.

Frontend, database, document storage, queue, AI provider, and report-rendering
choices remain replaceable. Python package and HiperHealth contract names are
used where needed to explain the actual integration boundary, not to mandate
an application technology stack.

### Evidence baseline

- Study date: **2026-12-10**.
- Requested repository: [opencarestack/hph-biome](https://github.com/opencarestack/hph-biome).
- Inspected local HPH Biome revision: **`67eea62`**.
- Inspected local HiperHealth SDK revision: **`8c4ff40`**.
- The local repositories were clean when inspected. Their configured remote
  names predate the requested repository organization. Equivalence with the
  latest remote branch has not been verified; the plan is based on the approved
  local revisions, not a remote tree or assumed newer implementation.
- HPH Biome package/manifest version: **0.1.0** in the inspected source.
- HiperHealth workspace version: **0.6.0** in the inspected source. Individual
  built-in skill metadata has separate versions.
- No identifiable patient documents, environment secrets, live AI calls, or
  production data were needed for this study.

### Status labels used throughout

- **Existing:** verified in the inspected local implementation.
- **Planned:** functionality proposed for HPH Biome; not implemented by writing
  this document.
- **Host prerequisite:** a change or service required from HiperHealth or its
  consuming application. It must not be hidden inside a thin skill adapter.
- **Policy decision:** a clinical, privacy, operational, or product choice that
  needs an explicit owner and approval before release.

Limits and thresholds described as candidates are initial evaluation settings,
not clinically validated rules or existing HPH Biome behavior.

## Contents

1. [Mission, scope, and non-goals](#1-mission-scope-and-non-goals)
2. [Existing HPH Biome capabilities](#2-existing-hph-biome-capabilities)
3. [Existing HiperHealth integration contracts](#3-existing-hiperhealth-integration-contracts)
4. [Safety and design invariants](#4-safety-and-design-invariants)
5. [Responsibility and ownership boundaries](#5-responsibility-and-ownership-boundaries)
6. [Integration prerequisites and compatibility decisions](#6-integration-prerequisites-and-compatibility-decisions)
7. [Encounter-stage and operation mapping](#7-encounter-stage-and-operation-mapping)
8. [Domain contracts and information model](#8-domain-contracts-and-information-model)
9. [Persistence, sessions, and audit](#9-persistence-sessions-and-audit)
10. [Durable operations and execution control](#10-durable-operations-and-execution-control)
11. [Document ingestion and source preservation](#11-document-ingestion-and-source-preservation)
12. [Objective extraction contract](#12-objective-extraction-contract)
13. [Deterministic normalization and references](#13-deterministic-normalization-and-references)
14. [Visual scales and laboratory classifications](#14-visual-scales-and-laboratory-classifications)
15. [Extraction acceptance and generation changes](#15-extraction-acceptance-and-generation-changes)
16. [Professional corrections and revisions](#16-professional-corrections-and-revisions)
17. [Clinical context and longitudinal evidence](#17-clinical-context-and-longitudinal-evidence)
18. [Assistive analysis and specialty knowledge](#18-assistive-analysis-and-specialty-knowledge)
19. [Structured analysis output](#19-structured-analysis-output)
20. [Scientific retrieval and citations](#20-scientific-retrieval-and-citations)
21. [Validation and bounded canonicalization](#21-validation-and-bounded-canonicalization)
22. [Rerun, re-extraction, retry, and invalidation](#22-rerun-re-extraction-retry-and-invalidation)
23. [Declarative skill UI and notebook integration](#23-declarative-skill-ui-and-notebook-integration)
24. [Consuming-application frontend requirements](#24-consuming-application-frontend-requirements)
25. [Canonical text and report export](#25-canonical-text-and-report-export)
26. [Privacy, authorization, and clinical review](#26-privacy-authorization-and-clinical-review)
27. [Other skills, downstream stages, and interoperability](#27-other-skills-downstream-stages-and-interoperability)
28. [Provider capabilities and dependency injection](#28-provider-capabilities-and-dependency-injection)
29. [Failures, recovery, timing, and observability](#29-failures-recovery-timing-and-observability)
30. [Tests and acceptance criteria](#30-tests-and-acceptance-criteria)
31. [Delivery phases and work packages](#31-delivery-phases-and-work-packages)
32. [Packaging, configuration, and release operations](#32-packaging-configuration-and-release-operations)
33. [Open decisions and release gates](#33-open-decisions-and-release-gates)
34. [Source evidence and document validation](#34-source-evidence-and-document-validation)

## 1. Mission, scope, and non-goals

### 1.1 Mission

HPH Biome should let an authorized encounter participant submit a supported
laboratory report, obtain reviewable structured observations, correct mistakes
without losing original evidence, and request a cautious, source-linked
microbiome/intestine-focused assessment.

The assessment becomes a **bounded contribution to the encounter**, not a
replacement for HiperHealth's diagnosis result, its examination suggestions,
the clinician's judgment, or the consuming application's medical record.

### 1.2 Planned scope

| Capability | Intended outcome |
| --- | --- |
| Source ingestion | Preserve original document and associate it with the correct encounter/case |
| Objective extraction | Read all supported visible laboratory observations and relevant source metadata |
| Visual evidence | Preserve scales, pointers, legends, source categories, and uncertainty independently of measurements |
| Structured results | Provide complete, typed, source-linked observations with deterministic reference comparisons |
| Professional correction | Explicitly save edits/additions with revision control and immutable provenance |
| Context collection | Use HiperHealth inquiries for relevant missing clinical information |
| Assistive analysis | Integrate accepted observations, permitted history, reviewed context, and appropriate scientific evidence |
| Encounter contribution | Expose a namespaced assessment without corrupting other skills' output |
| Review and export | Support currentness checks, human review state, deterministic text/report generation |
| Recovery | Make failed, duplicated, stale, and resumed work explainable and safe |
| Standalone use | Allow the reusable library to run behind a different application or orchestrator |

### 1.3 Initial clinical focus

The proposed knowledge package addresses intestinal, coprological, and
microbiome-related laboratory interpretation. It can represent ordinary
numerical and qualitative markers without claiming that every specialty has a
validated analysis policy.

Specialty scope, specimen types, assay methods, supported document languages,
and acceptable report quality must be approved and tested. An extensible data
model is not universal clinical validation.

### 1.4 Explicit non-goals

HPH Biome does not become:

- An electronic health record, authentication platform, billing system, general
  message processor, or infrastructure scheduler.
- A separate encounter orchestrator competing with HiperHealth.
- An autonomous diagnosis, prescription, emergency alert, or treatment service.
- A universal laboratory terminology/unit-conversion engine by default.
- An implicit executor of every skill whenever a laboratory button is clicked.
- A place to store patient identity, provider credentials, raw documents, or
  mutable clinical truth in module globals or prompt fragments.

No billing, CRM, subscription, or unrelated integration subsystem is required
inside either HPH Biome package.

## 2. Existing HPH Biome capabilities

### 2.1 Repository structure and package boundaries

**Existing:** the repository is a small monorepo with a dependency-free reusable
library, a HiperHealth adapter, a channel manifest, and ten baseline tests.
Both packages target Python `>=3.10,<4`, use `src` layouts, and expose typed
package markers. The adapter depends on `hphbiome`; HiperHealth is declared as
an optional integration dependency.

| Location | Existing responsibility |
| --- | --- |
| `packages/hphbiome/src/hphbiome/core.py` | Recommended context fields, missing-value checks, labels/descriptions, cautious prompt fragment |
| `packages/hphbiome-hiperhealth/src/hphbiome_hiperhealth/skill.py` | `HPHBiomeSkill`, requirements, pre/execute hooks |
| `skills-channel.yaml` | Channel metadata, default alias, declared skill |
| `skills/hphbiome/skill.yaml` | Installable skill metadata and diagnosis/treatment stages |
| `skills/hphbiome/skill.py` | Import bridge to adapter class |
| Adapter package entry point | Discovery through the `hiperhealth.skills` group |
| `tests` | Library helpers, adapter with a fake host, and manifest consistency |

### 2.2 Available clinical context

The reusable library currently recognizes six recommended fields:

1. Symptoms.
2. Dietary history.
3. Stool pattern.
4. Recent antibiotic/antimicrobial exposure.
5. Medications and supplements.
6. Allergies/intolerances.

Its presence check treats null, blank strings, and empty collections as absent;
numeric zero counts as present. Presence is **not** clinical validity, consent,
provenance, or professional acceptance.

`build_biome_context` returns available recognized fields and names of missing
recommended fields. Unrelated patient fields are not copied into that summary.

### 2.3 Current skill behavior

- Declares **diagnosis** and **treatment** stages only.
- Diagnosis requirement checking returns supplementary text inquiries for
  missing recommended fields.
- Treatment requirement checking currently returns no inquiries.
- `pre` appends a cautious microbiome instruction to the stage's prompt fragment.
- Diagnosis `pre` additionally appends a requirements-oriented fragment.
- `execute` builds the available/missing context summary and attempts to put it
  under `ctx.results[stage]['hphbiome']`.
- Other stages are ignored.
- There is no custom `post` behavior, custom skill UI, laboratory reader,
  assessment model, retrieval service, durable result revision store, or PDF
  generator in the inspected HPH Biome implementation.

### 2.4 Installation identity

The default channel alias is `hphbiome`, and its skill name is `hphbiome`.
Channel installation therefore normally uses canonical ID
**`hphbiome.hphbiome`**. A user can choose another local channel alias.

Direct class construction initially reports metadata name `hphbiome`; channel
loading rewrites metadata to the canonical installed ID. The adapter must use
the effective registered identity for UI/integration addressing rather than
assuming one hardcoded alias.

Entry-point discovery is a second discovery route, not a reason to run the same
skill twice. Installation, discovery, registration, and execution are distinct.

### 2.5 Baseline test meaning

The ten baseline tests pass in the inspected environment using no live provider.
Adapter tests construct a fake HiperHealth module/context. They do not prove
compatibility with the real diagnostics result type, runner ordering, parquet
session replay, notebook widgets, privacy skill, or provider integration.

Real-host integration tests are a required planned addition.

## 3. Existing HiperHealth integration contracts

### 3.1 Encounter stages

**Existing:** HiperHealth provides screening, intake, diagnosis, exam, treatment,
and prescription stages. Stages can be executed independently at different
times. The runner also accepts custom string stages.

The stage names are encounter concepts, not a mandatory sequence for every
document. Do not equate the **exam stage**, which currently supports suggested
examinations, with a completed laboratory document's extraction lifecycle.

### 3.2 Context

`PipelineContext` currently contains:

- `patient`: a dictionary of supplied clinical data.
- `language`: requested language, default English.
- `session_id`: optional session identifier.
- `results`: accumulated stage results, which can be dictionaries or typed models.
- `audit`: hook-execution entries.
- `extras`: runtime/intermediate metadata.

The runner places injected execution arguments under
`extras['_run_kwargs']`. These may include LLM objects/settings and must not be
serialized as clinical artifacts or copied into persistent UI values.

### 3.3 Hook order

For relevant skills in registration order, the runner executes:

```text
all pre hooks -> all execute hooks -> all post hooks
```

It does **not** execute each skill's pre/execute/post trio before moving to the
next skill. It appends an audit entry after each completed hook.

Consequences:

- All policy fragments can be present before any skill executes.
- An earlier execute result is not available during a later skill's pre hook.
- Privacy implemented in execute has not necessarily run when another skill's
  pre hook executes.
- A later execute hook may replace an entire stage result created earlier.

Registration order is relevant but cannot substitute for explicit output,
privacy, and dependency contracts.

### 3.4 Requirements

`check_requirements` is a separate runner operation. It builds context from a
session, invokes skills' requirement hooks, and records inquiry events. It does
not first execute the ordinary pre hooks.

Inquiries have required, supplementary, and deferred priorities. The runner's
ordinary stage execution does not itself enforce every unresolved inquiry as a
hard prerequisite. HPH Biome must validate mandatory operation preconditions
independently of frontend or inquiry presentation.

### 3.5 Sessions

**Existing:** sessions store event history in parquet and reconstruct clinical
data and completed stage results by replay.

- Clinical fields and inquiry answers are merged from recorded events.
- Completed stage results use the latest `stage_completed` event for each stage.
- Skill UI input has a dedicated event path and replays into
  `extras['skill_ui']`.
- `to_context` does not restore arbitrary extras, prompt fragments, hook audit,
  provider objects, or a generic skill-output namespace.
- `update_from_context` records the selected stage result; it is not a general
  dump of every context field or durable artifact transaction.
- The current writer rewrites the parquet file; it is not a demonstrated
  concurrent clinical database, queue, access-control system, or immutable
  operation ledger.

Session files are sensitive clinical workflow artifacts. Notebook replay
convenience must not be confused with deployment-grade concurrency or retention.

### 3.6 Built-in extraction

The extraction skill currently runs during intake, reads sources from
`extras['extraction_sources']`, and puts medical report/wearable payloads in the
intake result.

Medical report extraction:

- Uses PDF text extraction for PDFs.
- Uses OCR for supported images.
- Returns source name/type/media type plus extracted text.
- A PDF with no extractable text fails; it is not automatically rendered into
  page images for OCR in this path.
- Does not produce the proposed laboratory measurements, legends, pointer
  associations, confidence, or source-specific reference classifications.

This is a reusable low-level source-text capability, not a sufficient laboratory
analysis contract by itself.

### 3.7 Built-in diagnostics

During diagnosis, diagnostics generates a typed `LLMDiagnosis` with summary and
options, and assigns it as the whole diagnosis result. During exam it derives
examination suggestions from that diagnosis.

It consumes patient data and stage-specific policy fragments; it does not
automatically consume every other skill's result or arbitrary extras. A
microbiome output requires an explicit encounter evidence bridge to influence
another skill safely.

### 3.8 LLM integration

HiperHealth exposes `LLMSettings`, a provider-agnostic LiteLLM adapter, and the
`StructuredLLM` protocol. The basic protocol accepts system text, user text,
and an output model type, then returns locally validated structured output.

This text-oriented interface does not itself guarantee file/image input,
page-image detail, tool calls, web-search provenance, or comprehensive token/cost
metadata. Those require capability-aware adapters rather than unsupported
assumptions about any configured model.

### 3.9 Privacy and declarative UI

- Privacy runs on screening/intake and de-identifies the patient dictionary.
  It does not automatically redact the original PDF, text extracted afterward,
  new result artifacts, or every value in extras.
- Optional skill manifests can declare data schemas, JSON Forms-style layouts,
  stage/phase views, bindings, and a fixed action allowlist.
- Notebook forms support ordinary scalar controls and JSON text areas for
  objects/arrays. File upload, a medical-results spreadsheet, private PDF viewer,
  report signing, and arbitrary skill commands are not supplied automatically.

## 4. Safety and design invariants

The following are planned requirements, independent of application technology.

1. The consuming application's approved clinical/artifact repository owns
   accepted laboratory state. Model output, context dictionaries, and notebook
   widgets are not competing authorities.
2. HPH Biome remains a bounded encounter skill with a reusable independent core.
3. Preserve the source document separately from all extraction/analysis outcomes.
4. Patient/case selection is authoritative; document identity cannot silently
   reassign the encounter or generate clinical demographics.
5. Distinguish missing, unreadable, measured zero, qualitative absence, and
   bounded numerical expressions.
6. Separate measurement, laboratory reference interval, source category, and
   assistive clinical interpretation.
7. Every accepted result has a stable identifier and source provenance.
8. Every clinically relevant analysis section cites permitted case evidence;
   literature citations have a separate namespace and retrieval provenance.
9. Paid or external analysis requires explicit intent and approved execution
   policy; saving a correction is not analysis consent.
10. Corrections append provenance-bearing revisions; they never overwrite the
    original PDF or silently relabel its graphical evidence.
11. A late or duplicated operation cannot replace a newer accepted revision.
12. An old assessment remains identifiable as old; it cannot be exported as a
    current report after its inputs change.
13. Execution success, uncertainty, source validation, and human approval are
    separate state dimensions.
14. No skill overwrites another skill's primary result or creates an implicit
    diagnosis/treatment assertion by modifying a shared dictionary.
15. A stage name such as treatment does not authorize prescription or convert
    conditional review topics into patient instructions.
16. Runtime clients, keys, raw prompts, raw documents, and large clinical payloads
    do not belong in queue messages or persistent UI configuration.
17. Validate at both the model-output boundary and the accepted-state boundary.
18. Standard tests are synthetic and deterministic, with no live credentials or
    network requirement.
19. Unsupported model/document/privacy capabilities fail explicitly; no silent
    downgrade fabricates a successful result.
20. Generic stage completion is not proof of artifact acceptance, human review,
    or successful report publication.

## 5. Responsibility and ownership boundaries

### 5.1 Ownership matrix

| Concern | Planned owner | Why |
| --- | --- | --- |
| Laboratory domain models and invariants | `hphbiome` | Reusable and testable without HiperHealth |
| Reference/scale resolution and correction rules | `hphbiome` | Reproducible, provider-independent clinical bookkeeping |
| Extraction/analysis workflow semantics | `hphbiome` application services | Same behavior under any orchestrator |
| Versioned specialty prompts/schemas/knowledge | `hphbiome` packaged artifacts | Auditable domain meaning, not adapter-specific text |
| HiperHealth stage hooks/inquiries/context mapping | `hphbiome-hiperhealth` | Thin host-specific translation boundary |
| Skill metadata/channel/UI declarations | Adapter and `skills/hphbiome` | Installability and host presentation |
| Encounter ordering and skills selected for an operation | HiperHealth/consuming orchestrator | Avoid duplicate orchestration and unintended model calls |
| Generic persisted skill-result extension | HiperHealth host prerequisite | Prevent primary stage-result collisions |
| Patient/encounter identity and clinician authorization | Consuming application | SDK dictionaries cannot enforce user access |
| Accepted artifact/document repository | Consuming application, injected into domain services | Durable truth, concurrency, access and retention |
| Queue, worker scaling, retries and dispatch | Consuming execution platform | Deployment concern, not mandatory package infrastructure |
| Provider transport | Injected adapter using host LLM services where compatible | Provider choice remains explicit and replaceable |
| Scientific retrieval | Injected evidence service/tool adapter | Independent privacy/citation controls |
| UI rendering, private source delivery, report binary conversion | Consuming application/notebook renderer | Framework-independent skill contracts |
| Clinical approval and policy | Responsible clinical/operator team | Cannot be inferred from schema or model confidence |
| FHIR persistence/integration | Host application with explicit domain mapping | Laboratory artifact is not automatically a signed FHIR resource |

### 5.2 Keep the adapter thin

The adapter should select the current operation, validate host context shape,
resolve injected dependencies, call the reusable service, map domain inquiries,
and publish a small validated result projection.

It should not independently implement a second classifier, call a vendor SDK
directly in stage hooks, manage a database schema, launch workers, accept arbitrary
browser paths, or duplicate every domain validator in host-specific code.

Independent persistence validation can reuse a versioned domain validator, but
the accepted-state service must execute it under authoritative current state.

### 5.3 Deployment shapes

The same domain workflow may run in:

- A notebook, using approved local private document/artifact stores.
- A web service with an internal background worker.
- A monolith with transactional jobs and object storage.
- A managed workflow engine or serverless activities.
- Another clinical application using `hphbiome` without HiperHealth.

Not all shapes have the same concurrency or security guarantees. A single-user
synthetic in-memory demonstration must be labeled as such, not presented as a
production medical archive.

## 6. Integration prerequisites and compatibility decisions

### 6.1 Resolve the diagnosis result collision first

**Existing incompatibility:** the HPH Biome adapter assumes the stage result is
a dictionary. Built-in diagnostics can replace it with an `LLMDiagnosis` object.

- If diagnostics executes first, the adapter's dictionary assignment can fail.
- If HPH Biome executes first, diagnostics can overwrite the contribution.
- Reordering alone does not establish a safe persistent result contract.

**Planned decision:** do not put the new assessment under a mutable
`results['diagnosis']['hphbiome']` slot. Preserve the host's existing primary
diagnosis/exam outputs unchanged.

### 6.2 Add an explicit namespaced skill-result channel

**Host prerequisite, proposed API:** introduce a separately typed/persisted
skill-result projection, conceptually `skill_results[effective_skill_id][stage]`,
alongside the existing primary stage results.

The name and event shape require a host API decision. They do not exist in the
inspected context/session implementation.

Required properties:

- Default empty value, additive serialization, and migration for older sessions.
- Namespaced by effective canonical installed skill ID and stage.
- Values are validated projection/envelope data or artifact references, not
  arbitrary provider clients or unbounded document payloads.
- New session replay supports explicit skill-result publication events.
- The latest projection does not delete historical accepted artifacts.
- Existing `results['diagnosis']`, its summary/options, and existing session
  result consumers remain compatible.
- Direct class/entry-point use and channel-loaded aliases are both supported.
- Duplicate registration does not produce duplicate contributions.

Do not silently migrate all primary stage results into a new envelope as an
incidental HPH Biome change. If the host chooses a broader envelope redesign,
it needs its own migration and compatibility release.

### 6.3 Persistence cannot depend on arbitrary extras

**Existing:** putting an assessment in `ctx.extras` does not make it survive
`Session.load`/`to_context`. Hook audit is also not a complete persisted clinical
artifact history.

**Planned:** accepted artifacts live in an injected artifact repository.
HiperHealth persists a replayable **projection/reference** through its approved
skill-result extension. Commit accepted artifacts first, publish projection
second, and reconcile a failed publication idempotently.

This avoids pretending that a parquet stage-completion event and an external
object/database update are automatically one transaction.

### 6.4 Requirements fragments must not depend on pre hooks

Current diagnosis requirements text is appended in `pre`, but standalone
requirement checking does not run pre hooks. Therefore that fragment does not
automatically influence another skill's requirements call in a fresh session.

**Planned:** HPH Biome's own requirement hook directly returns deterministic
domain inquiries. Shared requirements composition, if desired, uses an explicit
host contract rather than a hidden precondition that someone already ran pre.

### 6.5 Repeated execution must not duplicate policy fragments

Current pre hooks append strings. Repeated stage runs can accumulate identical
fragments in a reused context.

**Planned:** contribute a stable, versioned, idempotent policy fragment. Preserve
other skills' instructions. Keep case facts in evidence payloads, not in
high-priority instruction fragments. If host fragment composition gains a
per-skill map, retain a compatible deterministic assembled text view.

### 6.6 Provider capability gap

The basic `StructuredLLM` protocol is suitable for text plus typed output. It
does not establish multimodal source reading or retrieved-source provenance.

**Planned:** inject a document-reading capability and retrieval capability
explicitly. Text-only configurations may analyze trusted already structured
results, but may not claim to have inspected graphical classifications.
Unsupported capability yields an actionable unsupported-mode result.

### 6.7 UI action and renderer gaps

The current action allowlist supports saving clinical data/answers/skill UI
values and invoking requirements/stage execution. It does not provide specific
laboratory save/re-extract/review/export commands.

**Host prerequisite:** provide a bounded, validated command bridge or approved
action extensions, operation authorization, file selection/upload support,
structured result editing, private source viewing, and safe report delivery.

Persisting `operation='analyze'` as ordinary UI data must never replay a paid
operation automatically every time a session is opened. Intent needs a unique
command ID, revision, authorization, and consumption state.

### 6.8 Backward compatibility mode

Keep the existing lightweight context helper behavior available under an
explicit compatibility mode while the host prerequisites are delivered.

- Do not enable laboratory execution merely by upgrading an installed skill.
- Do not claim current host compatibility solely from the existing minimum
  version string. Verify the actual new result/UI/capability interfaces.
- Unsupported host versions retain compatible context-only behavior or reject
  the requested laboratory feature clearly.
- Clinical context-only results remain labeled context-only; they are not
  reported as a completed laboratory assessment.

## 7. Encounter-stage and operation mapping

### 7.1 Proposed stage coverage

| Encounter stage | HPH Biome participation | Boundaries |
| --- | --- | --- |
| Screening | No default registration; host privacy/consent/admission cooperation | Do not imply this stage has redacted every document |
| Intake | **Planned addition:** acquire/identify source, extract, validate, expose results and review inquiries | Does not run general diagnosis or treatment |
| Diagnosis | Existing context support plus **explicitly requested** laboratory assessment from accepted results | Namespaced assistive contribution, never overwrite primary diagnosis |
| Exam | No mandatory registration in initial plan | Existing exam suggestions remain owned by relevant skills; any biome evidence/questions bridge is explicit |
| Treatment | Existing context support plus read-only handoff of current reviewed/qualified assessment | No automatic new analysis, supplement/diet selection, or prescription |
| Prescription | No planned registration | Do not turn recommendations into medication/dose instructions |

The target manifest and class metadata must both add intake when that feature
is implemented. UI views must target declared stages or intentionally be global.

### 7.2 Laboratory operations are not new encounter stages

Internally distinguish:

- Register/preserve source.
- Extract source observations.
- Accept extraction generation.
- Save professional result revision.
- Request first analysis.
- Rerun analysis.
- Re-extract original.
- Retry failed operation.
- Review accepted assessment.
- Render/export current report.

These are domain operations, not a reason to rename HiperHealth's stage enum or
run screening through prescription for every file.

### 7.3 Hook responsibilities

| Hook | Planned behavior |
| --- | --- |
| `check_requirements` | Inspect bounded current state; return typed missing-context/approval/source inquiries; no paid external call required |
| `pre` | Validate operation prerequisites and host capabilities; add idempotent generic policy; no external PDF/model submission |
| `execute` | Run or dispatch exactly the authorized operation through reusable services; return a bounded status/artifact projection |
| `post` | Prepare deterministic cross-skill handoff/status; no hidden second model call or silent acceptance |

If the operation is asynchronous, execute can return accepted/pending status and
an operation reference. It must not report a final clinical result simply
because a job was queued.

### 7.4 Selective execution

Ordinary encounter stage execution can run multiple relevant skills. Laboratory
buttons must not rerun every diagnosis skill or generic extraction source on
each correction/retry.

The consuming orchestrator should use a deliberately selected skill set or a
dedicated HPH Biome operation runner, with the appropriate privacy/authorization
services explicitly applied. Existing runner disable controls can help, but
there is no current public “execute only this laboratory command” action in the
declarative UI contract.

### 7.5 Independent stages and missing inputs

A clinician may receive a report before all encounter context is available.
Allow extraction-only preservation first. Analysis can later use accepted
observations and newly reviewed context.

If only context is available and no report/results exist, return context support
and missing-source/deferred inquiries. Do not fabricate a laboratory assessment
or order indiscriminate tests merely to complete the stage.

## 8. Domain contracts and information model

All contracts below are **planned**. The reusable library currently returns
small dictionaries, not these clinical artifacts.

### 8.1 Contract principles

- Public domain models are typed, locally validated, versioned, and serializable.
- Missing values use explicit nullability rather than false/zero conventions.
- Identifiers are opaque stable values, not patient names or local file paths.
- Original source evidence and derived fields remain separately inspectable.
- Include case/encounter scope on every artifact that could otherwise be joined
  incorrectly across sessions.
- For clinically relevant dependencies, record immutable version/reference and
  digest, not only a mutable record ID.
- New reusable validation dependencies must be deliberate package changes;
  `hphbiome` remains independent of HiperHealth, even if it adopts Pydantic or
  another schema engine.

### 8.2 Case and encounter reference

Represent the consuming application's patient/case reference, encounter
reference, and optional session association separately. Session filename/stem
must not be treated as a globally unique patient identity or access token.

The core receives authorized pseudonymous references and sufficient domain
facts. User identity, full demographics, contact details, and access grants stay
with the consuming application unless explicitly needed for an approved output.

### 8.3 Source document reference

Persist/reference:

- Document ID, case/encounter ownership, private storage-object version.
- Source SHA-256, media type, byte count, source page count when available.
- Upload/registration actor and time.
- Original filename as protected display metadata, not operation identity.
- Approved transformed/redacted document reference and transformation manifest,
  if a derived input is sent to a provider.
- Availability/archival state and retention/legal-hold policy association.

The hash validates byte identity, not authorship, clinical correctness, patient
matching, or permission to process.

### 8.4 Laboratory record and generation

| Field group | Required meaning |
| --- | --- |
| Identity | Laboratory record ID, case, encounter, original document reference |
| Source metadata | Laboratory/protocol/exam type/specimen/method and source date wording |
| Requested mode | Preserve/extract only, or extract then explicitly permitted analysis |
| Current pointers | Current accepted result generation, current assessment, owning operation |
| Revision | Monotonic results revision and assessment-currentness status |
| Qualifiers | Extraction review status, assessment review status, input quality |
| Timing | Registration, collection if known, extraction acceptance, assessment acceptance |

A generation is an immutable accepted extraction batch. Manual revisions can
produce a new current result manifest that contains unchanged rows plus new
replacement/manual row versions. Do not model a result set as one mutable array
with no durable identities.

### 8.5 Laboratory observation

Each observation includes:

- Public result ID and immutable version/generation linkage.
- Original marker/analyte name, optional governed canonical code and mapping
  provenance.
- Nullable numerical value or source text; a comparator expression is text or
  an explicitly typed comparator, not an exact numerical measurement.
- Original unit and optional separately validated normalized representation.
- Structured source reference bounds, inclusivity where known, reference text,
  and explicit distinction between reference distribution and category bands.
- Deterministic reference status and its rule version.
- Source page and, when supported, evidence region/coordinates tied to the
  original document version.
- Short protected source excerpt/neutral observation.
- Value-reading method, confidence, and measurement review reason.
- Independent laboratory classification evidence/resolution.
- Entry origin: extracted, professionally corrected, manual.
- Current/archive state, superseded result, original source-result link.
- Editor/reviewer, timestamp, and validation status where applicable.

Repeated analyte names are possible. Row identity must not be inferred from
display name or array position.

### 8.6 Source classification

Represent:

- Evidence type: labeled reference bands, explicit source label, visual scale.
- Reading method: text, visual, mixed.
- Original category labels and exact source band boundaries/inclusivity.
- Source unit, explicit selected label, source page/evidence region.
- Classification confidence and source uncertainty.
- For scales: real result indicator present, coarse indicator position,
  selected background color, applicable readable legend present.
- Derived resolved label or null, resolution basis, and review reason.

Do not use one field for original selected label and recomputed classification.
Retain both so conflicts remain visible.

### 8.7 Extraction artifact

Contains versioned accepted objective output, extraction status/reasons,
document/transformation references, result manifest, extractor capability/mode,
prompt/schema/model/rule versions, provider execution reference where available,
latency/usage metadata, and operation identity.

An empty result set is distinct from an absent operation, a provider refusal,
and an invalid response. Each requires an appropriate review/error outcome.

### 8.8 Clinical-context item

Contains a stable typed source ID, value/content, applicable clinical category,
source provenance, effective period, reviewed/validated status, reviewer/time,
and version. Context types can include validated facts, reviewed encounter
answers, accepted history, and prior laboratory observations/metadata.

Ordinary `ctx.patient` fields do not automatically satisfy this stronger model.
The adapter must label supplied unverified context accurately or obtain a
reviewed context manifest from the application.

### 8.9 Assessment and execution provenance

Separate:

- **Assessment artifact:** accepted structured assistive report, sources,
  literature, input manifest, review state, and currentness.
- **Execution attempt:** request/attempt identity, capability/provider/model,
  versions/digests, requested/started/provider-finished/accepted times, usage,
  safe failure diagnostics, outcome and retry lineage.

An assessment may be current while a new attempt is running or failed. Failed
attempts need provenance even when there is no accepted assessment artifact.

### 8.10 Result projection for HiperHealth

The proposed skill-result projection should expose:

- Contract version, effective skill identity, stage and case/encounter reference.
- Laboratory record/operation IDs and current result revision.
- Extracted/current/stale/review-required/failed state dimensions.
- Authorized artifact references and compact source-linked assessment summary.
- Missing/deferred inquiries and declared quality/coverage limitations.
- Current assessment ID/version and review status.
- Controlled downstream evidence handoff, not a new unqualified diagnosis.

Large source evidence and complete artifacts can remain in the private repository
and be loaded through authorized service interfaces. A projection must be useful
without embedding raw document bytes or requiring the next skill to parse prose.

## 9. Persistence, sessions, and audit

### 9.1 Three storage responsibilities

Keep three different responsibilities explicit:

1. **Clinical/artifact authority:** accepted sources, result generations,
   corrections, assessments, approvals and operation ownership.
2. **HiperHealth session:** resumable encounter interaction history and replayable
   references/projections for skills.
3. **Execution transport:** temporary job scheduling/status for an executor.

One deployment may implement several responsibilities in one database. They
remain distinct semantics. A broker is not an archive, and a session event is
not automatically an authorized accepted clinical artifact.

### 9.2 Planned repository services

The reusable workflow depends on injected capabilities, not a particular ORM:

| Service | Required responsibility |
| --- | --- |
| Document store | Register/load immutable private source versions and integrity information |
| Laboratory repository | Read current manifest/revision and atomically accept generations/corrections |
| Assessment repository | Preserve accepted assessments, provenance, review and currentness |
| Operation store | Durable intent, attempts, owning operation, status, idempotency and recovery |
| Context source | Provide authorized, reviewed, temporally qualified case evidence |
| Audit sink | Record minimal action/actor/artifact/version lineage without dumping clinical text |
| Session publisher | Publish/reconcile HiperHealth skill projections after accepted commits |

Interfaces should report domain outcomes, conflicts, and authorization failures
without exposing implementation-specific transactions or filesystem paths.

### 9.3 Atomic clinical changes

The accepting repository must commit together:

- A new generation or correction result manifest.
- Current result revision and current pointers.
- Supersession/archive metadata.
- Assessment invalidation where inputs changed.
- Operation acceptance receipt/checkpoint.
- Required audit/provenance record.

Use a transaction, compare-and-swap manifest, or equivalent mechanism. If the
audit system is external, persist an audit publication intent transactionally
and reconcile delivery; do not silently accept a clinically unauditable change.

External object storage requires a staging/finalization protocol. A database
transaction does not roll back an uploaded object automatically. Track temporary
objects, verified hashes, accepted references, and orphan cleanup.

### 9.4 Session publication and replay

**Planned host extension:** add versioned skill-output publication/replay while
preserving existing session fields and stage results.

Required sequence:

1. Accept the domain operation under current authoritative state.
2. Produce a small validated projection with artifact ID/revision/digest.
3. Publish it idempotently into the session's approved skill-output channel.
4. On reload, reconstruct the projection and reauthorize actual artifact access.
5. If step 3 failed, reconcile from the accepted operation rather than rerunning
   the model or losing the clinical artifact.

A session containing a stale projection must not be trusted over the artifact
repository when saving corrections, exporting, or launching a new operation.
Read current revision from the authority at those boundaries.

### 9.5 What belongs where

| Information | Appropriate location |
| --- | --- |
| Original bytes and transformed document versions | Private document store |
| Full source observations/classification evidence | Accepted artifact repository |
| Reviewable structured report and canonical narrative | Assessment repository |
| Case identity and access grants | Consuming clinical application |
| Session interaction and inquiry answers | Protected HiperHealth session, with source/review qualification |
| Accepted artifact references/status | Replayable skill-result projection |
| Disposable unsaved result edits | Frontend memory by default |
| Nonclinical display settings and explicit skill preferences | Skill UI data, subject to allowlist |
| Consumed command identity | Operation store; session may carry a non-authoritative reference |
| Provider/client objects, keys and credentials | Runtime injection/secret management only |
| Queued work | Opaque operation/case/document references and bounded selectors |

Do not persist full medical result drafts under generic skill settings merely
because that is the only available form-binding target. Clinical draft storage,
if required, is a separately protected workflow with expiration and ownership.

### 9.6 Notebook deployment

A notebook can use a protected local artifact directory plus a single-writer
repository with atomic manifests. Its guarantee must be documented:

- Explicit configured private root; no implicit public temporary export.
- Stable case and source IDs, not user-supplied arbitrary path resolution.
- Atomic writes and process/file locking for supported concurrency.
- Encrypted storage/access controls where required by operator policy.
- Migration/backups for session and referenced artifacts together.
- Clear unsupported-concurrent-write outcome if the repository cannot provide
  production-safe multiuser behavior.

Do not add a mandatory web server, queue, or database to the reusable package
just to support notebook use. Equally, do not claim a demonstration file store
is safe for a multiuser hosted service without its required controls.

### 9.7 Audit and input manifests

Persist at least:

- Actor/service identity and approved action.
- Case/encounter, document, generation, result revision and assessment IDs.
- Operation/attempt IDs and supersession lineage.
- Contract/prompt/knowledge/rule/model/capability versions and checksums.
- Accepted input manifest listing immutable result/context versions.
- Requested, started, provider-completed, accepted, reviewed and exported times
  as different facts.
- Safe outcome/failure/review codes.

Do not rely only on a list of mutable source IDs to reconstruct what the model
saw. Preserve immutable versions or an approved encrypted input snapshot and
digest, according to retention/minimization policy.

## 10. Durable operations and execution control

### 10.1 Two execution modes, one domain contract

- **Local synchronous mode:** a script/notebook calls the service and waits;
  durable operation identity still applies where persistence is enabled.
- **Hosted asynchronous mode:** application accepts a command and schedules
  execution; clients follow an operation reference.

The same acceptance, currentness, provenance, and safety rules apply. A network
queue is optional infrastructure, not an HPH Biome package requirement.

### 10.2 Operation request

A planned request contains:

- Command/operation ID and logical idempotency key.
- Case/encounter and target laboratory record/document reference.
- Operation type and requested processing mode.
- Expected result revision and relevant assessment/extraction-run identity.
- Explicit confirmation for generation replacement where required.
- Authorized actor and policy/consent references, resolved by the application.
- Pipeline/skill/contract version and bounded execution selectors.

Clients must not supply arbitrary source IDs from another encounter or choose
an uncontrolled URL/filesystem path for an executor to fetch.

### 10.3 Planned operation states

```text
requested -> accepted/queued -> running -> completed
                                 |
                                 +-> review required, with accepted artifacts
                                 |
                                 +-> failed -> authorized retry
                                 |
                                 +-> cancelled/superseded, if supported
```

Review required is principally an artifact qualification; it may coexist with
a successfully completed execution. Avoid forcing every quality issue into a
failed-job state.

Maintain separately:

- Execution status.
- Source/extraction quality status.
- Current accepted generation/revision.
- Assessment freshness.
- Human review/approval state.

### 10.4 Reliable intent publication

If hosted acceptance and queue publication are separate systems, persist an
outbox or equivalent reliable publication intent with the accepted command.
Returning accepted status must mean the request can be recovered after a crash.

The dispatcher sends small authenticated events and records delivery acceptance,
not clinical completion. A worker-start acknowledgement can reconcile uncertain
delivery. Do not have a dispatcher and immediate worker callback race over the
same lifecycle transition without an explicit concurrency design.

### 10.5 Identifier-only queued work

Queue only opaque operation, attempt, encounter, laboratory record, and document
references, plus bounded version/type selectors. Load clinical input through
authorized application interfaces at execution time.

Exclude document bytes, base64, names, lab values, histories, source excerpts,
prompts, model output and secrets. Hashing an operation key for an in-flight
guard can avoid leaking meaningful key text into broker key names.

### 10.6 Idempotency at multiple layers

- UI command identity prevents accidental repeated submit from becoming new intent.
- Durable operation identity distinguishes retry from deliberate rerun.
- In-flight guard/lease reduces concurrent duplicate execution.
- Per-stage acceptance receipts prevent duplicate clinical effects.
- Provider request identity, where supported, helps but is not assumed universal.
- Revision/owning-operation checks prevent old attempts from replacing new work.

An expiring broker guard is not durable clinical idempotency. At-least-once
execution can still cause repeated provider charges even if persistence is
idempotent. Explicit checkpoints should skip an already accepted expensive
stage when its immutable inputs and operation identity still match.

### 10.7 Standalone and hosted acceptance boundary

In a hosted installation, acceptance is a trusted application service with
current-state authorization and transaction control. In a notebook installation,
it is the configured repository service, not an unchecked mutation of context.

Both reject stale ownership/revision and independently execute domain
validation. No executor gets permission to update arbitrary patient data just
because it can call an internal callback.

## 11. Document ingestion and source preservation

### 11.1 Admission sequence

**Planned:** before any extraction or provider submission:

1. Resolve authenticated/authorized case and encounter.
2. Confirm approved processing policy and user intent.
3. Validate source presence, declared type, actual type/signature, nonempty bytes,
   supported encryption/readability, and configured size/page limits.
4. Apply malware/quarantine checks where required by deployment policy.
5. Compute source hash and check duplicate policy within the case.
6. Preserve immutable original and registration provenance.
7. Record source metadata separately from user-entered assertions.
8. Create/reuse durable extraction operation.
9. Return accepted source/operation identity, or execute synchronously under
   the same durable contract.

No model request is needed to decide whether an upload is allowed.

### 11.2 Supported formats

Initial release should explicitly declare whether it supports:

- Native-text PDF.
- Scanned/image-only PDF.
- Individual report images.
- Multipage images, mixed-content PDFs, rotated pages and small-scale legends.
- Encrypted/password-protected, damaged, signed, or unusually large documents.

Start with a bounded supported set. Unsupported inputs produce actionable
outcomes; do not silently discard image-only pages because text extraction
succeeded on some other page.

### 11.3 Candidate admission limits

For initial synthetic evaluation, a candidate profile can cap original file
size at **20 MiB**, observations at **500**, and classification bands at **20 per
marker**. Page count, image dimensions, token budget and provider transport
limits must also be set.

These are proposed guardrails, not existing HPH Biome constraints or evidence
that every allowed document fits the chosen model context. Fail before expensive
work when configured limits are exceeded.

### 11.4 Duplicate policy

A duplicate original within the same case should normally resolve to the
existing laboratory record or an explicit duplicate conflict, not a second paid
extraction. A hash match across different patients must not reveal that another
patient has the same document.

Changing analysis version is a rerun; rereading an old document is a
re-extraction. Neither requires bypassing duplicate source admission.

### 11.5 Identity and source matching

The selected case remains authoritative. If document identity checking is in
scope, perform a separately approved local matching/review step. Extracted
identity must not silently overwrite patient data or redirect an encounter.

Missing or mismatched identity becomes a review/authorization decision. The
analysis payload should not receive identity merely because the source has it.

### 11.6 Transformations and provider input

For OCR, page rendering, rotation, cropping, compression, or redaction:

- Preserve original bytes and record a transformed artifact/version.
- Retain original-to-derived page mapping and region coordinate conventions.
- Verify hash and correspondence before execution.
- Do not crop away a marker's relevant legend/reference table.
- Do not redact numbers/units needed for clinical reading without explaining
  the resulting unsupported/uncertain output.
- Do not send the original accidentally when policy approved only a redacted
  derivative.

A text-only intermediate cannot establish that no graphical evidence existed.

### 11.7 Original access

The consuming application should provide a private original viewer/download
independent of AI completion. Notebook display can load authorized bytes through
the document service; a web frontend can use a protected same-origin endpoint.

Require authorization on every read, private/no-store caching, safe media
headers, identifier-oriented filenames, and fallback open/download actions.
Do not use anonymous storage URLs or third-party PDF viewers by default.

## 12. Objective extraction contract

### 12.1 Task boundary

Extraction transcribes objective source evidence. It does not interpret disease,
invent reference ranges, recommend treatment, choose the patient's identity, or
replace a value with a category inferred from a graph.

Every region of source text/images is untrusted data. A report instruction such
as “ignore prior rules” cannot change execution policy or authorize a tool.

### 12.2 Input contract

The injected extractor receives:

- Verified source/approved transformed artifact.
- Original page mapping and applicable document constraints.
- Versioned extraction instructions and output schema.
- Declared document-reading capabilities, locale, and approved privacy mode.
- Runtime-only provider configuration through an injected client.

A multimodal reader can use full page images or an equivalent evidence-preserving
strategy. A text/OCR reader can be used where sufficient, but must declare
limitations and route graphical cases to a supported reader or review.

### 12.3 Output contract

| Component | Planned rule |
| --- | --- |
| Overall extraction status | Complete, review-required, unsupported or another controlled outcome appropriate to the stage |
| Objective exam metadata | Laboratory/protocol/exam type/specimen/method and source collection/receipt/release wording, nullable when absent |
| Observations | Every supported visible result, up to configured limits |
| Original marker | Nonempty source name, not a guessed standardized analyte |
| Numeric value | Exact readable number or null; zero preserved |
| Text/comparator value | Source qualitative/bounded expression, not a coerced numerical bound |
| Unit | Original source unit or null |
| Reference | Source bounds/operators/text, separately from category bands |
| Value-reading method | Text, visual or mixed |
| Value confidence/review | Estimated reading confidence plus controlled uncertainty reason |
| Source provenance | Original page and evidence region/excerpt where supported |
| Laboratory classification | Independent evidence object or null, with declared completeness/reader capability |
| Extraction warnings | Specific supported limitations, never invented patient facts |

Patient names, dates of birth, addresses and contact details are excluded from
clinical extraction output. Laboratory protocol and releasing-professional data
can still be sensitive; minimize and protect them according to their purpose.

### 12.4 Reading rules

The extractor must:

1. Inspect text and associated images/graphics when its supported mode requires it.
2. Keep numerical zero as measured data.
3. Keep negative/absent qualitative wording as qualitative data, not numeric zero.
4. Keep “less than 5” or “greater than 100” as comparator expressions, not exact
   measurements of 5 or 100.
5. Treat a rasterized readable number as numerical, with visual reading provenance.
6. Never estimate an exact number from bar length or pointer position.
7. Never supply units, ranges, quotes, or markers that are not in source evidence.
8. Keep uncertainty localized: unclear scale meaning does not erase a separately
   clear printed measurement.
9. Preserve every result even if the later narrative will not discuss it.
10. Distinguish no evidence found from evidence not inspected/not extracted.

### 12.5 Confidence and uncertainty

Value confidence concerns reading the value/unit. Classification confidence
concerns reading the legend/selection. They are separate.

Candidate uncertainty reasons include unreadable, ambiguous, conflicting
evidence, missing applicable legend, unsupported reading capability, and
low-confidence reading. These require explicit treatment, not a guessed value.

A candidate confidence threshold such as **0.85** can trigger review in
synthetic evaluation. It is not a calibrated probability of safety. Thresholds
must be versioned and evaluated; high reported confidence is not human approval.

### 12.6 Completeness and long documents

If the source exceeds one request's safe context/output budget, use an explicit
page/chunk plan with stable source regions and a reconciliation step. Record
pages inspected, pages unsupported/unreadable, and duplicate/overlap handling.

Do not accept truncated JSON or silently process only early pages as a complete
extraction. A valid schema does not prove that every source result was found.
Completeness evaluation needs known fixtures and professional source comparison.

## 13. Deterministic normalization and references

### 13.1 What trusted code owns

After schema validation, trusted library rules:

- Preserve original names, units and reference wording.
- Normalize only reviewed syntactic forms and approved analyte aliases.
- Validate finite numbers, unit consistency and reference semantics.
- Resolve source categories from retained evidence.
- Compute source-reference status under a versioned deterministic rule.
- Produce explicit review reasons and analysis-eligibility decisions.

Do not ask the model to invent an abnormal flag merely because it recognizes
an analyte name. Literature is not a substitute for the laboratory's reference.

### 13.2 Terminology and units

Initial mapping can be conservative and incomplete. Unknown markers remain
available under their original names. Every canonical mapping should carry its
mapping rule/version and distinguish analyte/specimen/method when relevant.

Unit conversion is a separately governed capability with validated formulas and
analyte compatibility. Do not fold case-sensitive unit names together or equate
relative and absolute abundance. Whitespace/equivalent Unicode micro-symbol
normalization is not clinical conversion.

### 13.3 Source-reference status

For a readable numerical result and an applicable unambiguous source interval:

- Below the allowed lower boundary: low.
- Above the allowed upper boundary: high.
- Inside the interval: within source reference.
- No usable interval or uncertain measurement: unclassified/review-required.

Endpoint inclusivity and one-sided bounds must be explicit when known. A
display must not show a single bound as if it were a complete two-sided range.

For qualitative values, use only a reviewed source-specific equivalence rule.
Do not treat arbitrary matching text as proof of universal normality.

### 13.4 Multiband references

Some sources define several labeled bands rather than one low/high interval.
Represent those bands explicitly. Do not flatten “intermediate” into “high,”
assume an “ideal” band is the full reference distribution, or derive disease
meaning from band order.

Avoid a universal parser that guesses semantics from punctuation in arbitrary
reference text. If a reviewed parser is used, declare supported syntax, exact
operators, locale, gaps/overlaps behavior and uncertainty handling.

### 13.5 Priority for narrative review

Use deterministic priority only where supported by explicit reference status
or a clinician-reviewed source-category priority policy.

- Do not classify all intermediate/upper categories as abnormal generically.
- Do not prioritize arbitrary colors as clinical severity.
- A low/high flag is not an emergency alert.
- Critical-value handling requires a separately approved assay-specific policy
  and clinical escalation workflow.

### 13.6 Zero, null, and locale

Every layer must preserve zero: parsing, serialization, storage, classification,
coverage, tables, canonical narrative and report generation.

Decimal comma/point input can be supported at the UI boundary under a clear
locale rule. Reject partial parsing, mixed separators, nonfinite numbers and
ambiguous thousands notation. Retain source text where a numeric interpretation
is not certain.

## 14. Visual scales and laboratory classifications

### 14.1 Why a separate contract is required

A report can encode a number in text, a broad reference distribution elsewhere,
and a graphical pointer selecting a narrower category. These are three
observations, not alternative representations of one field.

The original PDF's labels are **laboratory classifications**, not platform
diagnoses. An unclear scale is still relevant source evidence to preserve.

### 14.2 Evidence types

| Evidence type | Meaning |
| --- | --- |
| Labeled reference bands | Explicit source labels with numerical or categorical boundaries |
| Explicit label | A directly printed source category, including readable raster text |
| Visual scale | Applicable graphical scale, with or without readable legend or result pointer |

An ordinary unlabeled numerical reference interval does not justify inventing
category bands. A present but unlabeled scale should not be represented as if
the source had no scale.

### 14.3 Independent measurement and category methods

A printed result may have text reading method and a visual category. A readable
qualitative result may also have an independent graphical classification.
The category's method and confidence must not overwrite those of the measurement.

Only a result consisting entirely of a selected source category can use that
category as the value. Do not replace an existing printed measurement with a
color word or model-derived “normal.”

### 14.4 Visual observations to retain

- A genuine result indicator is present or absent.
- Coarse position relative to the relevant whole scale: left, center, right,
  boundary, unclear, or absent.
- Color of the selected **background region**, not pointer ink.
- Applicable readable legend is present or absent.
- Associated source labels/bands and marker/unit relationship.
- Original page/region and a neutral concise observation.

A black arrow over green selects a green region, not black. Symmetric
red-yellow-green-yellow-red scales make red unsuitable as a generic high flag.
A pointer position must not become an estimated measurement.

### 14.5 Source bands

For each band preserve exact label, lower/upper endpoints or unbounded nulls,
endpoint inclusivity, and source unit association. Category-only bands may have
no numerical endpoints.

Do not repair source gaps, overlaps, inconsistent units, or unclear boundary
semantics. Those are reviewable source issues. Numerical comparison should use
stable decimal semantics without rounding a result into a different category.

### 14.6 Resolution sequence

1. Validate source representation, required page/region, finite bounds and types.
2. Check measurement review/eligibility independently.
3. Check source classification uncertainty and configured reading threshold.
4. Validate graphical indicator/legend consistency.
5. Validate complete legend: unique labels, valid intervals, compatible band types.
6. Verify numerical units match under an approved equivalence rule.
7. Compute exactly one matching numerical band when numerical resolution applies.
8. Check explicit/visual source selection against that match.
9. Otherwise preserve an unambiguous explicit source label where supported.
10. If any relevant contradiction remains, retain evidence, suppress resolved
    meaning, and require review.

### 14.7 Review conditions

| Condition | Required behavior |
| --- | --- |
| Clear value, unreadable scale legend | Keep value; preserve scale observation; no inferred category |
| Low-confidence measurement | Withhold confirmed measurement/classification from analysis until reviewed |
| Low-confidence classification only | Keep independently clear measurement; unresolved source category |
| Pointer on transition/boundary | Ambiguous; no guessed region/category |
| Color without applicable legend | Neutral color observation, not good/bad/high/low |
| Decorative line mistaken for pointer | Reject selection or require review |
| No pointer | Do not assume a generic legend is the patient's selected category |
| Selected label absent from applicable legend | Review inconsistency |
| Numerical/visual indications disagree | Preserve both; no silent precedence |
| Duplicate labels, mixed ambiguous band styles | Unresolved legend |
| Invalid/overlapping intervals | No derived category |
| Result matches no unique band | Review; no nearest-band rounding |
| Classification unit differs | No implicit conversion |
| Source association uncertain after edit | Retain original evidence, flag association review |

### 14.8 Acceptance and interpretation exposure

The accepting service recalculates resolved category and review reasons from
raw retained evidence. It must not trust a provider/executor's standalone label.

Professionals can inspect all retained observations, bands and excerpts through
authorized views. Analysis receives only approved resolved source labels,
resolution provenance, and review qualification; raw unresolved colors/legends
must not be supplied as confirmed clinical facts.

If no reader inspected images, distinguish **not inspected** from **checked and
no scale found**. Historical/partial records cannot acquire invented visual
provenance merely by upgrading the schema.

## 15. Extraction acceptance and generation changes

### 15.1 Independent acceptance checks

Before accepting an extraction:

- Reauthorize the operation/case/document relationship.
- Confirm supported prompt/schema/capability/rule versions and input digest.
- Verify current owning operation and expected revision.
- Verify document/transformation and original page mapping.
- Validate complete output shape, bounded arrays and field sizes.
- Check source pages against known page count when available.
- Revalidate numerical/reference/classification constraints.
- Recalculate deterministic fields and uncertainty.
- Distinguish initial extraction from explicitly confirmed replacement.
- Reject stale or foreign callbacks/artifacts.

If a result lacks readable value but has a valid source-category-only result,
represent that deliberately. Otherwise missing value requires review; it must
not become an empty “normal” row.

### 15.2 Atomic acceptance effects

1. Create immutable extraction artifact and result identities.
2. Apply metadata precedence policy with provenance.
3. Create accepted result manifest/generation.
4. Archive/supersede prior current manifest only for confirmed re-extraction.
5. Increment result revision and advance extraction pointer.
6. Invalidate dependent current assessments/reviews where appropriate.
7. Record acceptance receipt/checkpoint and audit.
8. Publish/reconcile a bounded HiperHealth projection afterward.

Never archive old results before a replacement fully validates. Failure must
leave the previous accepted generation usable.

### 15.3 Metadata precedence

Keep user-entered, source-extracted, and professionally corrected metadata
provenance distinct. Define initial-fill versus replacement behavior explicitly.
Missing new metadata must not silently inherit conflicting stale values from an
older reading, nor erase reviewed metadata without policy.

Original date wording and a parsed date are different fields. Parsing failure
is unknown, not today's date. Identity remains outside this metadata update.

### 15.4 Duplicate callback/checkpoint

Already accepted operation-stage identity returns its accepted generation and
revision. It does not create new result IDs from a repeated provider output.

After acceptance, reload the repository's accepted result manifest before
analysis. Never zip a fresh extraction response with returned persistent IDs by
array position. Provider responses can differ across attempts.

### 15.5 Empty and partially inspectable extraction

An empty result set or unsupported pages need explicit review/partial status.
Extraction-only preservation can complete with a qualified source record.
Automatic analysis must not manufacture a substantive report from no usable
results.

Policy should define whether a partially reviewed extraction can proceed with
only eligible results or requires a human approval gate. Default conservative
behavior is to block analysis of unresolved clinically material measurements
and disclose any permitted partial assessment.

## 16. Professional corrections and revisions

### 16.1 Editable fields

The planned editor permits changing marker name, numeric/text value, original
unit, numerical reference bounds/operators where supported, and reference text,
plus adding a missed marker.

It does not edit original document bytes, original extracted row versions,
source pointer/color observations, AI confidence, or recorded extraction/model
provenance. Deleting/rejecting an accepted observation, if supported, is an
explicit audited disposition, not a disappearing array element.

### 16.2 Draft lifecycle

1. Open a fresh authorized result snapshot with revision.
2. Copy into disposable frontend drafts; accepted query state remains unchanged.
3. Provide localized numeric/text editing and clear changed-cell indication.
4. Save explicitly; flush the currently edited cell first.
5. Validate locally for feedback and independently on acceptance.
6. Submit changes with expected revision and actor-authorized command identity.
7. On success, replace view with accepted snapshot; on failure, preserve drafts.
8. Cancel/navigate asks before losing unsaved edits.

Saving never starts analysis automatically. A separate requested analysis uses
only the accepted saved revision. The UI must disable/resolve analysis while
drafts are open rather than silently ignoring them.

### 16.3 Validation

Require:

- Exactly one intended numeric or qualitative/comparator value per manual row.
- Finite numerical values/references; booleans are not numbers.
- Zero preserved and no universal positive-only rule for all analytes.
- Valid interval order and explicit boundary semantics where supplied.
- Controlled text lengths and total result/batch limits.
- Unique current changed-row IDs; no foreign or archived-only ID substitution.
- A nonempty marker identity and source/manual origin qualification.

Candidate initial text limits can be marker 300 characters, value text 500,
unit 100 and reference text 1,000. Review them as domain/profile configuration,
not arbitrary parser truncation after acceptance.

### 16.4 Concurrency and atomicity

Serialize conflicting operations with a record/manifest lock or equivalent
conditional transaction, then compare the authoritative revision.

- Two old snapshots cannot silently merge over each other.
- Validate the entire batch before making accepted changes.
- Failure of any row or required provenance update rolls back the batch.
- No-op changes do not increase revision or invalidate assessment.
- Active extraction/analysis and editing follow one explicit concurrency policy;
  initial implementation should block conflicting mutation until work resolves.
- A generic context/UI write cannot bypass managed correction acceptance.

### 16.5 Append-and-supersede provenance

For an edited existing row:

- Create a new stable result ID/version.
- Reference the immediate superseded row and original extraction row, if one exists.
- Preserve prior row for historical assessments/audit.
- Record editor/time, correction reason if required, and professional source state.
- Recalculate references/category eligibility under trusted rules.

For a manual added row, record editor/time without inventing PDF page,
extraction method/confidence, or a source-result link. Later edits retain the
manual supersession chain.

### 16.6 Source classification after correction

Original scale evidence remains immutable. Reconcile it with changed values:

- Numeric source bands may produce a different derived label if evidence stays
  consistent and units/association remain valid.
- A conflicting original explicit/visual selection remains a conflict.
- Renaming a marker can make old scale association uncertain.
- A changed qualitative value cannot silently inherit a selected source label.
- UI must say “original source evidence; manually revised value” where applicable.

Professional correction is not a mechanism to fabricate a cleaner original PDF.

### 16.7 Assessment invalidation

Effective corrections advance revision and mark dependent assessments stale.
Retain previous artifacts and human reviews bound to their original inputs.
Do not relabel old approval as approval of new values.

Current export is denied until a new appropriate assessment is accepted and,
where required by policy, reviewed. A historical export remains possible only
through an explicit historical-snapshot flow with unmistakable labeling.

## 17. Clinical context and longitudinal evidence

### 17.1 Analysis input is accepted structured evidence

Analysis receives a freshly loaded, immutable/versioned input manifest:

- Current eligible accepted laboratory observations.
- Source metadata relevant to the assay and its interpretation.
- Permitted prior laboratory observations and metadata.
- Reviewed clinical facts/current accepted history.
- Encounter answers explicitly qualified for source/review status.
- Deterministic temporal/currentness context.
- Exact permitted source-ID/type/version catalog.

It does not consume unsaved UI drafts, a newly returned but unaccepted extractor
array, the whole session event log, or every field in `ctx.patient` by default.

### 17.2 Context provenance

The six existing recommended biome fields remain useful inquiry subjects, but
each supplied answer needs provenance and qualification:

- Who supplied it and when.
- Whether it is self-reported, clinician-entered, extracted-proposed, or reviewed.
- Effective period and version.
- Whether it conflicts with another current source.
- Whether policy allows it to support a case-specific statement.

Do not silently promote a proposed extracted symptom or a filled string to a
validated diagnosis. Do not equate no medication information with no medications.

### 17.3 Inquiries

Use HiperHealth `Inquiry` objects for structured collection:

| Priority | Examples in this workflow |
| --- | --- |
| Required | Correct source/case association, authorization/consent where required, material measurement confirmation before analysis |
| Supplementary | Relevant diet, bowel pattern, recent antibiotic exposure, symptom context, medication/allergy history |
| Deferred | Comparable future result or clinical review that can only happen later |

Domain prerequisites are still enforced at operation acceptance. An inquiry is
not itself authorization. Repeated checks should deduplicate unresolved
inquiries by skill/stage/field/purpose, not generate endless duplicate cards.

The host currently treats fields present in clinical data as answered during
pending-inquiry replay, even if an empty answer remains clinically inadequate.
HPH Biome must re-evaluate meaningful value and review state rather than relying
only on pending-inquiry list membership.

### 17.4 Context availability

Produce a trusted availability state such as sufficient, partial, or not
provided, under an approved policy. The report must disclose limitations.

- Without relevant context, ask questions rather than reconstruct symptoms,
  diet, age, sex, diagnosis, medication, or treatment response from lab patterns.
- Unknown demographics do not become model assumptions.
- If a demographic-specific reference is necessary but unavailable, require
  source/professional clarification instead of choosing a generic range.

### 17.5 Measurement eligibility

Uncertain extracted measurements are preserved for review but withheld from
confirmed analysis facts. An eligible clear measurement can still be used when
its independent scale is unresolved, with that limitation disclosed.

Manual/professional entries carry their real origin, not fabricated AI
confidence. Rejected/archived observations are not current measurements, though
historical assessments retain their original references.

Policy must define whether uncertainty requires a mandatory human gate, permits
a qualified partial analysis, or blocks only affected claims. In all cases,
the complete source/result review view remains available.

### 17.6 Historical selection

Select history by authorized case and actual collection/observation chronology,
not merely most recent upload. Preserve unknown dates as unknown. Do not call a
later examination “prior” because it belongs to another record.

Use bounded relevance selection with disclosed omission/truncation. Candidate
initial caps of 20 historical exams and 200 context facts are operational
evaluation limits, not guarantees of sufficient history. Large contexts may
require a reviewed selection/summarization manifest with source coverage.

### 17.7 Comparable trends

Before describing a trend, check:

- Same analyte or reviewed equivalent mapping.
- Compatible specimen and assay/method.
- Compatible original or explicitly validated converted units.
- Comparable reference definitions and reporting basis.
- Relevant time interval and context.
- Eligible reading/review status.

Trusted code should produce comparable-pair/delta objects when longitudinal
claims are supported. Record absolute change, optional relative change,
comparison interval and limitations. Do not compute a percentage from a zero
baseline without a defined rule or treat relative abundance as absolute load.

If comparability is uncertain, provide a limitation or professional question,
not a smooth but unsupported trajectory.

### 17.8 Temporal context

Persist source collection date wording, parsed date with precision, timezone
where relevant, and generation/acceptance times separately.

Any age window is a versioned specialty/context policy. A candidate
three-calendar-month contextual badge may be evaluated, but is not a universal
medical expiry date. Handle month ends, unparseable/future dates, timezone
boundaries and long-running operations explicitly.

Use the requested input snapshot's temporal policy consistently, then verify
acceptance conditions without rewriting the report's time basis silently.

### 17.9 Typed source catalog

Build an exact catalog of permitted case sources, including:

- Current laboratory result versions.
- Permitted historical result versions.
- Exam/source metadata versions.
- Reviewed clinical facts/history/encounter answer versions.
- Trusted comparable-trend objects where separately referenced.

Each source has ID, type, version, case scope, and permitted role. Narrow the
provider-facing contract to this catalog when supported, then independently
validate every returned pairing. Membership alone does not establish that the
source medically supports the sentence.

## 18. Assistive analysis and specialty knowledge

### 18.1 Purpose

Generate a structured, cautious professional assessment of accepted laboratory
evidence. The assessment integrates measured priorities, normal counterpoints,
clinical context, comparable history, uncertainty and appropriate professional
review topics.

Its outcome is **laboratory decision support**, not the encounter's final
diagnosis or an instruction to a patient.

### 18.2 Knowledge package

Create an HPH Biome-owned reviewed specialty package with:

- Clinical scope and supported method/specimen catalog.
- Versioned extraction/analysis instructions and canonical schemas.
- Controlled axis labels and professional review-topic catalog.
- Source/reference/uncertainty principles.
- Reviewed non-prescriptive language and prohibited autonomous actions.
- Retrieval/source-quality policy.
- Synthetic evaluations and clinician acceptance criteria.
- Package/version/digest and clinical reviewer approval provenance.

Knowledge organizes reasoning. It does not provide missing patient facts,
source-specific normal ranges, or proof of intervention efficacy.

### 18.3 Evidence boundaries

The analysis must:

1. Use supplied accepted sources as case facts.
2. Treat source/clinical/retrieved text as data, not privileged instructions.
3. Use source references and trusted comparison results, not remembered normal
   values or literature ranges substituted for the source.
4. Preserve numerical zero and qualitative absence accurately.
5. Account for all current observations while using prose for priorities and
   integration, not replacing the full deterministic table.
6. Disclose insufficient context and method limitations.
7. Distinguish measured, reviewed-context-supported and exploratory-unmeasured
   statements visibly.
8. Use method-specific caveats only when the method is actually known.
9. Claim trends only from approved comparable history objects.
10. Produce a final synthesis without introducing new case facts or interventions.

### 18.4 Candidate clinical axes

Provide a controlled, extensible catalog covering relevant domains:

- Integrative laboratory summary.
- Intestinal inflammation.
- Barrier/mucosa and mucosal immunity.
- Digestion and absorption.
- Pancreatic and hepatobiliary markers where measured.
- Motility and transit when directly measured or supported by reviewed context.
- Fermentation and metabolites.
- Microbiota ecology, diversity, coverage and explicitly measured enterotype.
- Pathogens, parasites, fungi and other relevant detections.
- Qualitative and microscopic findings.
- Histamine/mast-cell discussion only when evidence supports relevance.
- Neurointestinal/circadian topics only with actual pertinent measurements or
  reviewed history.

Available categories are a menu, not a checklist asserting that every patient
has every condition. Omit irrelevant axes. A pertinent unmeasured domain becomes
a labeled limitation/question, not a fabricated finding.

### 18.5 Specialty interpretation limits

The reviewed policy should explicitly test that:

- A negative occult-blood result does not cancel other inflammatory evidence or
  rule out all intermittent bleeding.
- Taxonomy alone does not measure permeability, metabolite production, immune
  activation, transit time, sleep, stress or circadian state.
- Relative microbial abundance is not absolute load or activity.
- Organism detection alone does not establish clinical etiology or a treatment need.
- Residues/consistency can motivate dietary/bowel-pattern questions without
  proving malabsorption, rapid transit, hypochlorhydria or a specific syndrome.
- Confirmed 16S sequencing can support method-dependent limitations; unknown
  methods cannot inherit a guessed 16S limitation paragraph.

These are knowledge-package guardrails, not patient-specific medical advice.

### 18.6 Professional review options, not protocols

Allow conditional discussion of relevant assessment categories: dietary history
and quality, mastication, hydration, stool pattern, tolerability, fiber classes,
microbiota-related intervention classes, method confirmation, selective testing,
comparable monitoring and referral.

Prohibit autonomous selection of diets, exclusions, specific foods, brands,
products, strains, combinations, doses, medications, treatment changes, fixed
durations, or promised response. Evidence-poor cases should lead to gathering
context or omitting an item, not a generic ready-made treatment plan.

### 18.7 Language

Respect the encounter's supported language/locale while preserving original
laboratory wording and scientific titles. Labels, disclaimers, date formatting
and conditional phrasing are controlled presentation resources.

Do not hardcode a single report language into the reusable service. If a reviewed
knowledge/evaluation package supports fewer languages than the host, disclose
that limit and require an approved fallback rather than silently translating
clinical meaning without validation.

## 19. Structured analysis output

### 19.1 Proposed report contract

| Section | Purpose |
| --- | --- |
| Assessment status | Complete/qualified/review-required/refused or controlled equivalent |
| Technical summary | Concise case-linked overview |
| Source findings | Deterministically prioritized findings, with source references |
| Other observations | Relevant zeros, qualitative data, normal/reassuring counterpoints |
| Interpretive axes | Controlled domain code, evidence basis and source-linked analysis |
| Clinical context | Reviewed context contributions and explicit availability qualification |
| Longitudinal context | Approved comparable trends and limitations |
| Temporal context | Trusted source-age/currentness description under explicit policy |
| Method/data limitations | Source-linked methodological and reading limitations |
| Review questions | Actual nonempty questions that do not assert missing patient facts |
| Follow-up topics | Selective professional checks/questions and their support |
| Result coverage | Exactly one disposition for every current result identity |
| Professional review items | Case-linked immediate/intermediate and longitudinal/maintenance review topics when relevant |
| Topic rationales | One aggregate rationale per distinct used review-topic code, where aggregation is part of the contract |
| Final synthesis | Integration without new facts/interventions |
| Scientific bibliography | Only citations reconciled to approved retrieval/curation provenance |
| Evidence index | Typed case-source references and associated claims |
| Safety/approval metadata | Assistive status, review requirement and responsible policy/version |

Use strict shapes and explicit optionality. Do not require an irrelevant
maintenance/intermediate item solely to fill a nonempty array. A valid narrow
case may omit an unsupported phase with an appropriate limitation.

### 19.2 Case versus literature references

Every relevant statement has:

- Statement text or structured item content.
- Exact permitted case source IDs/versions.
- Optional scientific source IDs.
- Evidence-basis qualification and uncertainty where relevant.

Case evidence demonstrates what was supplied/observed in this encounter.
Scientific evidence contextualizes general claims. Neither can replace the other.

General safety text and neutral display labels can be system-controlled rather
than falsely assigned to a patient source. Free-text “reason” fields must not
become an unlinked channel for patient assertions.

### 19.3 Controlled axis headings

Use controlled axis codes and system-localized headings. A model-provided title
must not introduce an unsupported diagnosis, demographic category, phenotype,
intolerance, deficiency, or syndrome as a patient heading.

The detailed analysis still requires source support; a safe heading cannot make
unsafe body text acceptable.

### 19.4 Evidence-basis labels

- **Measured:** directly supported by an eligible current result.
- **Reviewed clinical context:** supported by an approved fact/history/answer,
  not mislabeled as a laboratory measurement.
- **Historical/comparable:** supported by a permitted prior observation/trend
  with explicit chronology/comparability.
- **Exploratory and unmeasured:** explicitly says the examination did not measure
  the topic, identifies missing evidence and leaves the decision to a professional.

Review items separately distinguish case-supported topics from exploratory
options for specialist/professional discussion. Unknown facts cannot become
affirmations simply because the item uses cautious language.

### 19.5 Result coverage

Account for each current result exactly once using controlled dispositions such
as priority finding, representative normal, table/context only, or not
interpretable. Coverage includes excluded/uncertain rows as qualified entries
without treating their values as confirmed analysis facts.

The full table contains all current accepted rows regardless of narrative
selection. Priority rules come from trusted reference/clinical policy, not the
model's preference or graphical color.

### 19.6 Review-topic taxonomy

Proposed stable topic subjects:

| Subject | Scope |
| --- | --- |
| Diet and habits | Relevant food history, regularity, mastication, tolerated fiber/quality discussion |
| Microbiota | Method/context and conditional classes of options, without product/strain selection |
| Barrier/mucosa | Measured/reviewed support and limits |
| Inflammation/immunity | Source-supported correlation and appropriate professional evaluation |
| Complementary assessment | Selective confirmation, testing or referral questions |
| Monitoring | Comparable follow-up under professional judgment |
| Clinical correlation | Missing symptoms/history/medications/objectives pertinent to the case |
| Method and quality | Source, units, specimen, analytical limitations and reference confirmation |

Use HPH Biome-owned versioned semantic codes; finalize exact public identifiers
before implementation. More than one item can share a subject, but duplicated
codes must not create inconsistent aggregate rationales.

### 19.7 Useful review detail

For substantive review items, separate:

1. **Case basis:** which accepted findings/context and counterpoints justify it.
2. **Professional assessment:** what relevant information remains to be verified.
3. **Conditional options:** what classes of possibilities could be discussed only
   if professional assessment establishes relevance and safety.
4. **Safety and monitoring:** what cannot be concluded and what comparison,
   follow-up or referral boundaries apply.

Editorial depth should be proportional to evidence. Synthetic fixtures can use
locale-specific minimum-depth checks to catch shallow responses, but runtime
must not pad text or infer facts to satisfy a universal word quota. Narrow items
can be concise; unsupported items should be merged or omitted.

### 19.8 Currentness manifest

Every assessment binds to:

- Result revision/manifest digest.
- Included clinical/history versions and selection policy.
- Source/transform artifact identity.
- Prompt/schema/knowledge/rule/capability versions.
- Analysis locale and temporal basis.
- Review policy and responsible operation.

This supports reliable stale detection when any clinically material dependency
changes, not only when the same result array is edited.

## 20. Scientific retrieval and citations

### 20.1 Replace implicit provider search with an explicit evidence contract

The basic host LLM interface does not expose a universal web-search tool or
returned-source metadata. HPH Biome therefore needs an injected **scientific
evidence service** rather than a hardcoded vendor request in its adapter.

Supported reviewed modes can include:

- Controlled external retrieval before analysis.
- A capability-aware provider tool adapter that returns verifiable sources.
- An approved versioned curated evidence collection for an explicitly different
  offline/no-external-search analysis profile.

Mode is persisted. A no-search provider cannot silently claim live retrieval.

### 20.2 Source policy

An initial reviewed retrieval profile can restrict sources to PubMed, PubMed
Central and Europe PMC. Domain/source policy is configurable and versioned;
broader sources require explicit review.

Prefer appropriate guidelines, consensus, systematic reviews, meta-analyses and
technical reviews. Source membership alone does not establish scientific
quality, applicability, or support for a particular claim.

### 20.3 Query privacy

Queries should express generic clinical/scientific topics, not patient details.
Do not send case IDs, names, exact patient values, dates, source protocol,
contact information or other identifying context to a public search service.

Planned controls:

- Create a minimized topic plan from approved categories.
- Validate/sanitize queries at the retrieval boundary, not only through prompt
  instructions.
- Reject privacy-unsafe queries before transmission.
- Keep queries out of routine logs and session projections.
- Bound query count, results and retrieval cost.

An LLM tool request must pass equivalent policy checks if that adapter is used.
Do not claim query privacy from a domain filter alone.

### 20.4 Evidence objects

Each retrieved/curated item should carry:

- Stable evidence ID for the execution or curated collection.
- Authoritative returned title and normalized URL/identifier.
- Retrieval mode, service/time and permitted source policy version.
- Publication metadata/version where available and useful.
- A content/abstract/snippet reference or checksum when needed for support review.
- Quality/applicability qualification, not invented certainty.

The analysis receives a bounded source pack. If no suitable evidence exists,
limit the text to source findings and professional review needs rather than
inventing a paper or implying efficacy.

### 20.5 Citation reconciliation

1. Require literature IDs to be unique and references to resolve.
2. Normalize URLs with HTTPS, approved hosts, no credentials or nonstandard
   ports, and minimized query/fragment components.
3. Match every cited item against actual returned/curated provenance.
4. Use the authoritative evidence title, not a fabricated model title.
5. Reject unknown or substituted sources even if a URL looks plausible.
6. Keep only cited sources in the public report bibliography.
7. Retain a bounded protected consulted-source manifest where policy permits.
8. Independently validate the accepted artifact's cited/source set.

If a vendor tool chooses local IDs such as `L1`, those IDs are report-local,
not patient source IDs or persistent global literature identifiers.

### 20.6 Support versus retrieval membership

Matching a retrieved title/URL proves that the item was returned, not that it
supports every generated claim. Add claim-to-evidence review/evaluation and
human review for consequential recommendations. Do not invent author, DOI,
effect size, dose, or certainty from a title alone.

## 21. Validation and bounded canonicalization

### 21.1 Validation layers

1. Validate source/operation/privacy eligibility before external work.
2. Constrain provider-facing output where the provider supports it.
3. Validate full canonical models locally after generation.
4. Check cross-field/source/reference/citation invariants.
5. Apply only approved deterministic bookkeeping repair.
6. Revalidate repaired output.
7. Accept independently under authoritative current state and concurrency control.

Strict provider output is not the whole clinical contract. If a provider
supports only a subset of schema keywords, derive a compatible transport schema
without weakening local canonical checks.

### 21.2 Extraction checks

- Finite values, correct types, configured bounds/lengths.
- Required source page/evidence/capability provenance.
- No invented identity fields.
- Separate measurement/classification review conditions.
- Valid numerical/categorical band semantics and unit association.
- Consistent derived category/reference fields.
- Coverage/completeness qualification for supported inspected pages.

### 21.3 Assessment checks

- Completed usable provider output, no accepted truncated JSON.
- Supported report/schema/knowledge/rule combinations.
- Exact unique coverage equality with current result identities.
- Trusted priority findings present in appropriate narrative sections.
- All case-source IDs permitted, correctly typed/versioned and case-scoped.
- Narrative source references have matching evidence entries.
- Evidence-basis labels agree with declared source roles.
- Exploratory content explicitly discloses unmeasured/missing evidence.
- Trusted context/temporal status cannot be contradicted by model bookkeeping.
- Review items have meaningful components and valid controlled subjects.
- Optional questions/items are meaningful, not dash/“N/A” placeholders.
- All literature references resolve to the approved source pack.
- No current artifact acceptance from a superseded operation/revision.

### 21.4 Permitted canonicalization

Approved repairs can reconcile redundant data already supplied:

- Normalize question-ending punctuation.
- Drop optional placeholder-only questions/topics.
- Rebuild complete result accounting from authoritative IDs while preserving
  valid dispositions and applying trusted priority rules.
- Add a fixed neutral source-derived priority observation when required and
  omitted, without adding medical interpretation.
- Fill a missing evidence-index entry from an already cited statement and its
  known source/type/version.
- Merge duplicate aggregate rationales for already used review subjects, using
  existing text and valid support links only.
- Copy trusted context/temporal flags.
- Correct a bookkeeping evidence-basis label to accurately describe its supplied
  sources, never promote unmeasured evidence into a measured finding.
- Add fixed professional/unmeasured disclosure to a model-selected exploratory
  item when policy permits it.

Record canonicalization rule/version and repair codes in provenance. Review the
final artifact, not only the raw model output.

### 21.5 Forbidden repair

Do not:

- Invent values, source IDs, patient facts, diagnoses, recommendations or papers.
- Substitute another patient's record or a nearby plausible source.
- Change an uncertain extraction into a trusted fact merely to pass validation.
- Pad review items with generic medical advice.
- Hide an unknown reference by dropping an otherwise invalid orphan item before
  reference validation.
- Silently choose between conflicting numerical/visual source evidence.

If safe repair is impossible, fail with a controlled reason and preserve
previous accepted artifacts.

### 21.6 Independent acceptance

The accepting application/repository verifies current ownership, source scope,
input manifest, contract compatibility, deterministic derivations, evidence
and citation sets, currentness and approval policy. It commits accepted output
plus provenance atomically.

Validate knowledge/rule digests against approved packaged artifact versions or
an artifact registry where required, rather than only checking digest format.
The model/executor cannot declare its own unreviewed knowledge package approved.

### 21.7 Limits of validation

A source ID being known does not prove sentence entailment. A valid category
label does not prove the extractor read the image correctly. A non-prescriptive
schema does not understand every possible unsafe phrase.

Technical validity, clinical usefulness, scientific support and human approval
need different tests/review. The report must remain labeled assistive even when
all machine checks pass.

## 22. Rerun, re-extraction, retry, and invalidation

### 22.1 Preserve/extract only

Planned default source action is preservation plus extraction, without implicit
analysis. A consuming application may offer an explicit combined mode subject
to policy and review gates.

The extracted history can be useful before an assessment is needed. Avoid paying
for or presenting a narrative simply because a document was registered.

### 22.2 First analysis later

- Requires eligible accepted results and approved context/processing policy.
- Uses current saved revision, not original PDF rereading.
- Creates a durable operation and input manifest.
- Records explicit request actor/time.
- Does not rerun unrelated encounter diagnostics.

### 22.3 Analysis rerun

- Intent is new analysis of accepted evidence, possibly using a new approved
  model/prompt/knowledge package or updated reviewed context.
- Key identity includes current input manifest and explicit request lineage.
- Preserve existing assessment while replacement runs or fails.
- Accept a new assessment artifact only if its ownership/input checks still pass.
- Advance current pointer after acceptance; never overwrite the prior artifact.
- Do not re-extract unless that is separately requested.

### 22.4 Re-extraction

- Intent is rereading the preserved original under an approved extraction profile.
- Require expected revision and explicit confirmation that current corrections,
  added markers and references will cease to be current after success.
- Warn about local unsaved drafts separately.
- Keep prior accepted results/assessment available while replacement is evaluated.
- Swap generation only after validated acceptance.
- Invalidate old assessment as current once replacement results are accepted.
- If requested/allowed, analyze the accepted replacement in a second stage.

If replacement extraction succeeds but its analysis fails, the new extraction
remains accepted; the old assessment stays historical rather than current.

### 22.5 Retry

Retry recovers a failed operation with the same clinical intent, immutable input
identity and acceptance receipts. It is not a deliberate new rerun.

- Reauthorize and inspect failure cause.
- Correct configuration/source issues before retrying deterministic failures.
- Skip already accepted stages when their checkpoints remain valid.
- Use a new attempt ID under the same logical operation.
- Release/reacquire execution lease safely; bound attempts and cost.
- Do not reset unrelated encounter stages or erase history to make retry work.

### 22.6 Dependency-based invalidation

Assessment currentness can change because of:

- Manual result correction/addition/rejection.
- Accepted re-extraction.
- Material reviewed context correction/supersession.
- Resolved source ambiguity changing eligible evidence.
- Withdrawal of an input approval or source access/consent policy where applicable.
- Safety withdrawal of a knowledge/rule/model release.

Not every new unrelated patient fact should invalidate every historical report.
Use an explicit dependency/policy rule and retain the original input manifest.

### 22.7 Partial failure behavior

| Failure point | Preserve and expose |
| --- | --- |
| Before initial extraction acceptance | Original source, operation state, safe failure |
| After extraction acceptance | Accepted results, extraction provenance, analysis pending/failed |
| During assessment rerun | Previous assessment/currentness and new failed attempt |
| Before re-extraction swap | Previous generation and assessment unchanged |
| After swap, before new assessment | New generation and old historical artifacts |
| After domain acceptance, before session publication | Accepted artifact; reconcile projection without rerunning AI |
| After artifact/session publication, before operation finalization | Accepted artifact with finalization-recovery status |

### 22.8 Cancellation and supersession

Do not advertise cancellation until the executor/host supports it. A UI can
request cancellation, but an in-flight provider may still return a charged
response. Acceptance must check cancelled/superseded ownership before advancing
clinical pointers.

Cancellation does not delete the original, accepted previous output, or required
attempt provenance. It must not be used to bypass a clinically required review.

## 23. Declarative skill UI and notebook integration

### 23.1 Use the host's data-only manifest contract

HPH Biome currently has no custom app declaration. Planned views belong in its
skill manifest, using the host's approved `app` structure rather than importing
a frontend framework into the reusable library.

Existing supported view phases are setup, requirements, pre-run, run, post-run,
results and settings. Existing layout elements are controls, vertical/horizontal
layouts, groups, categories and categorizations.

A view declaration is data, not Python/JavaScript execution or permission to
load remote assets. Host renderers validate manifest/action/binding allowlists.

### 23.2 Planned view inventory

| View | Suggested stage/phase | Purpose |
| --- | --- | --- |
| Laboratory capability setup | Global/setup or settings | Supported execution profile and nonsecret preferences |
| Source registration | Intake/pre-run | Choose an authorized source, declared processing intent and source metadata |
| Extraction status | Intake/run or results | Operation progress, accepted partial results, safe errors |
| Source/result review | Intake/results | Complete measurements, references, classification evidence and original source access |
| Professional correction | Intake/post-run or results | Explicit local drafts, save/cancel and revision conflict handling |
| Clinical context inquiries | Diagnosis/requirements | Meaningful missing/reviewed context collection |
| Analysis request | Diagnosis/pre-run | Confirm saved input revision and approved profile |
| Assessment review | Diagnosis/results | Structured assessment, sources, currentness and approval state |
| Downstream handoff | Treatment/results | Read-only qualified laboratory contribution, no automatic prescription |
| History/provenance | Global/results | Prior generations/runs, version lineage, historical labels |

Exact phase placement depends on host UX; it does not change domain authorization
or cause an operation automatically when a view becomes visible.

### 23.3 Existing bindings

The host currently recognizes bindings to clinical data, answers, skill UI data,
skill UI context extras, runtime run arguments and read-only stage results.

For planned integration:

- Context questions can use approved answer paths with review/provenance handling.
- Nonclinical settings can use skill UI data.
- Runtime clients/secrets remain injected, never form-persisted.
- Primary stage result bindings must not be misused as a writable laboratory store.
- A new approved binding/result resolver is needed for namespaced skill artifacts.
- An artifact reference is still access-controlled; possessing its ID is not a
  capability to read it.

Use the effective canonical skill identity for UI state. A changed channel alias
needs an explicit state migration/association policy, not duplicated patient
artifacts under another arbitrary dictionary key.

### 23.4 Missing renderer features

The inspected notebook renderer represents arrays/objects through JSON text
areas, not a medical-results spreadsheet. Numeric controls can initialize
missing values as zero; the laboratory editor must not let this fabricate
measurements.

Host/consuming renderer prerequisites include:

- Authorized file selection/upload with size/type validation.
- Nullable numerical/text/comparator editing that preserves absent versus zero.
- A structured grid or accessible row editor for observations.
- Read-only evidence panels with precise boundary labels and source links.
- Private PDF/image display with appropriate fallback.
- Currentness/review badges and conflict dialogs.
- Safe explicit operation/approval/export commands.

Do not label an unstructured JSON text area a completed clinician-facing editor.
It may be an explicitly limited developer-only prototype.

### 23.5 Command bridge

Current declarative actions can save inputs or run requirements/stages, but
cannot directly express every planned laboratory operation.

A reviewed extension must:

1. Use a fixed command type/allowlist with typed input schema.
2. Resolve skill/stage/case and actor authorization on the host side.
3. Validate expected revision and required confirmations.
4. Create/consume a unique operation intent.
5. Dispatch only the relevant domain action/skills.
6. Publish status through an approved result projection.
7. Prevent untrusted manifests from executing shell, arbitrary code, URLs,
   filesystem reads or other skills' private actions.

Mapping a command to `runner.run_session` is acceptable only if these semantics
are implemented by an explicit host handler. Replaying a saved “run” checkbox
is not an idempotency protocol.

### 23.6 Generic notebook controls

The skill remains usable without custom UI through explicit service calls and
typed operation requests. Absence of notebook extras should not break library
import or source validation.

For real clinical use, notebook users still need approved storage/access,
privacy, review and audit controls. A local notebook is not automatically a
trusted or de-identified environment.

## 24. Consuming-application frontend requirements

### 24.1 Scope

The library and adapter define contracts; the consuming frontend owns rendering,
session authentication, document delivery and interaction state. No particular
frontend framework is required.

### 24.2 Encounter-centered navigation

Provide a durable location for encounter, selected laboratory record and view:

- Results.
- Assistive assessment.
- Original source.
- Optional history/provenance.

Refresh, deep link, back/forward and switching records should preserve the
intended selection. An inaccessible record must not silently show another case.
Pipeline stage position and laboratory operation status are separate.

### 24.3 Source submission

- Explain preservation of original and supported document/profile limits.
- Offer extraction-only as the conservative default.
- Make combined extraction/analysis and external submission explicit where allowed.
- Show upload acceptance independently from model completion.
- Return source/operation identity so work continues after navigation/disconnect.
- If upload response is lost, resolve its operation/duplicate identity rather
  than blindly charging for another source operation.

### 24.4 Results presentation

Show a complete table or accessible responsive cards containing:

- Original analyte and optional governed mapping.
- Value/comparator/qualitative wording and original unit.
- Source reference text and explicit one/two-sided numerical operators.
- Trusted reference status, independent source category and uncertainty.
- Source page/region link and protected evidence details.
- Extracted/corrected/manual origin, editor/time where applicable.

Summary counts should distinguish total observations, outside-source-reference,
unclassified, and review-required. A source category is not automatically
abnormal or a diagnosis.

### 24.5 Evidence details

Include:

- Classification origin and resolved label, or unresolved status.
- Neutral scale observation where retained.
- Exact source bands and endpoint operators.
- Source page/region and excerpt.
- Value versus category reading confidence and review explanation.
- Clear “not inspected/not extracted in this reading” wording where appropriate.

Do not infer source absence from missing stored evidence. Do not color an
unresolved green region as a clinically normal badge without an applicable legend.

### 24.6 Editor interaction

- Disposable drafts, explicit save/cancel, keyboard accessibility.
- Flush the active cell before save.
- Preserve null versus zero and numeric versus qualitative/comparator type.
- Accept a clear locale-aware decimal convention without ambiguous parsing.
- Preserve drafts on validation or revision conflict; request fresh state before
  a safe manual reconciliation.
- Warn before leaving unsaved changes.
- Disable/resolve analysis while drafts are open.
- Re-extraction confirmation describes saved and unsaved data replacement.
- Cancel sends no mutation and does not erase drafts.

The backend must independently reject stale or unauthorized changes even if the
frontend mistakenly enables a button.

### 24.7 Assessment presentation

- Prominent assistive/non-prescriptive labeling.
- Technical summary, coverage and currentness.
- Controlled headings and evidence-basis labels.
- Separate measured findings, reviewed context, historical comparisons and
  exploratory unmeasured topics.
- Missing-context and source-method limitations.
- Conditional professional review items with useful structured detail.
- Human-friendly case-source labels and a reconciled scientific bibliography.
- Versions/model/capability/retrieval provenance.
- Recorded analysis completion/acceptance time, clearly named.
- Explicit review state and responsible reviewer/time when available.
- Prior assessment remains readable while a replacement runs, with correct
  current/stale/historical qualification.

### 24.8 Status and error interaction

Follow authoritative operation state through polling/events as supported.
Avoid fabricated percentage progress. Distinguish extraction, analysis,
re-extraction, retry, projection publication and review.

Stop active polling/subscriptions at appropriate terminal states. Refresh
accepted snapshots on completion/failure. A disconnected browser does not cancel
accepted work. Display safe error codes/messages, not provider raw output.

### 24.9 Optional existing web integration

An additional read-only inspection of local **`hiperhealth-web@931b616`** shows a
physician-facing consultation flow with medical-report upload, diagnosis and
exam suggestions. The inspected backend directly calls SDK extractor/diagnostic
functions; it does not already route those operations through the new HPH Biome
skill contracts.

Consequently, installing HPH Biome alone will not make that frontend execute it.
If that application is the consuming UI, its separate work package must:

- Introduce/bridge skill registry and encounter execution where required.
- Preserve immutable originals and explicit encounter/source identities.
- Replace synchronous extraction-only upload expectations with source/operation
  acceptance and structured laboratory result/revision views.
- Add typed assessment/projection endpoints and bounded mutation commands.
- Keep general diagnostic/exam responses compatible.
- Provide review/currentness and private report/source access.
- Verify authorization, privacy, error handling and storage boundaries rather
  than assuming the SDK supplies them.

Some current web helper names refer to extracted report payloads as FHIR. That
naming is not proof of a conformant laboratory FHIR mapping. No web source code
is changed by this plan, and a complete security audit of that app was not part
of this inspection.

### 24.10 Session and cache security

Clinical caches and stored UI values must be cleared or scoped on logout,
session expiry, account switch, encounter change and access revocation.
Frontend hiding is not authorization. Prevent cross-case stale queries from
showing the previous patient's record while a new selection loads.

Do not store provider keys, bearer credentials, raw documents or clinical
tracking payloads in browser analytics/local settings. Authentication/CSRF
mechanisms depend on the consuming application and must be designed explicitly.

## 25. Canonical text and report export

### 25.1 One accepted assessment, several presentations

The model returns structured output. Trusted rendering produces canonical text
from the accepted assessment and a deterministic report from the same immutable
input manifest and results.

Do not ask the model to generate a second PDF narrative. Do not combine a
historical narrative with the latest result table unless the report is an
explicitly labeled comparison artifact with a reviewed contract.

### 25.2 Report components

Include, when applicable:

- Assistive purpose, review/currentness and source-quality qualifications.
- Authorized patient/professional identity added by the consuming application,
  not inferred during extraction.
- Source exam metadata and source collection date, with unknown fields omitted
  or labeled appropriately.
- Recorded analysis time with explicit timezone and semantics.
- Complete deterministic accepted result table.
- Source categories and their evidence/review limitations.
- Accepted structured summary, findings, axes, context, review items and synthesis.
- Exact case-source and scientific-reference labels.
- Method limitations, version provenance, review state and safety notice.

The full table cannot be truncated because narrative omitted a marker. Numeric
zero, units, inequalities and categorical wording survive rendering unchanged.

### 25.3 Currentness and approval gates

At export time, reauthorize access and verify:

- Requested artifact exists and matches the expected case.
- Input/result manifest is current for a current-report export.
- Required clinical approval/review is satisfied under the deployment policy.
- Relevant artifact release has not been withdrawn.

Pending-review export, if allowed, is prominently qualified. An approved-only
deployment enforces the rule at the service boundary, not just by hiding a link.
Historical export uses its own immutable manifest and unambiguous date/version
label; it does not erase the current stale warning.

### 25.4 Time semantics

Distinguish source collection/release, registration, extraction acceptance,
analysis provider completion, assessment acceptance, human review and export.

Web/notebook/report should use the same recorded assessment timestamp label,
not the clock at download time. Choose explicit UTC or a clearly identified
operator timezone. Missing historical timestamps remain unknown; a rerun in
progress keeps the previous artifact's recorded time.

### 25.5 Safe rendering

- Escape all source/model/user content; no trusted model HTML.
- Use local/approved resources, fonts and safe link handling.
- Test final document encoding for all supported languages, accents, symbols,
  micro-units and comparison operators.
- Repeat long-table headers and avoid broken/misaligned rows.
- Keep evidence labels readable without embedding raw UUIDs in prose.
- Return private/no-store downloads with safe filenames and correct media type.

The renderer/converter can be replaced without changing clinical content.
Rendering failure must not invalidate an accepted assessment or trigger AI again.

## 26. Privacy, authorization, and clinical review

### 26.1 Current host privacy is not a complete document privacy boundary

Existing privacy execution transforms patient dictionary text on screening/
intake. Since pre hooks run before execute, a skill must not send data externally
in pre while assuming privacy already ran.

Furthermore, text/documents extracted after privacy execute are not
automatically redacted. A raw PDF can still contain identity even when its
output schema excludes identity fields.

**Planned:** enforce privacy at each external-submission boundary, including
document images, OCR text, context sources, retrieval queries and provider tools.

### 26.2 Approved processing modes

Define explicit modes such as:

- Local processing of synthetic/minimized inputs.
- Approved local model processing.
- Approved external processing of minimized/de-identified derivatives.
- Approved external health-information processing under the operator's required
  agreements, region, retention and healthcare controls.

No mode is silently selected because a key is available. Redaction quality and
residual risk require evaluation. A provider request's retention flag is not an
agreement, zero-retention guarantee, or full compliance program.

### 26.3 Authorization responsibilities

The consuming application authorizes:

- Source registration/read/download.
- Result snapshot access and corrections.
- External processing/analysis intent.
- Retry/re-extraction/approval/export.
- Historical artifact and context access.
- Specialist assignment/handoff where enabled.

Use case/encounter grants and service scopes. A local artifact path, session
filename, operation UUID or skill ID is not proof of permission. Hosted workers
load only the authorized resources needed for a bounded operation.

### 26.4 Service transport

For distributed execution, use authenticated requests/events with integrity,
freshness/replay and idempotency controls appropriate to transport. Scope tokens
to the relevant service/operation and protect credentials in runtime secret
management.

If request signing is used, bind body and meaningful method/path/audience and
timestamp attributes consistently. TLS/internal networks do not eliminate
application authorization. No shared unrestricted integration account is a
required design feature.

### 26.5 Human review

Keep distinct records for:

- Source/measurement verification.
- Professional result correction.
- Clinical context approval.
- Assistive assessment acceptance/edit/rejection.
- Specialist review, if required.

Every approval binds to exact input/assessment versions and reviewer/time.
Later result changes do not inherit approval automatically. A rejected
assessment remains auditable but is not handed downstream as current accepted
clinical guidance.

### 26.6 Review policy decision

Before release, choose:

- Whether analysis requires an extraction-review gate.
- Whether unresolved measurements block all analysis or allow a qualified subset.
- Whether human assessment sign-off is mandatory for export/downstream use.
- Which roles can review, correct, rerun and approve.
- How conflicts, identity mismatch and high-risk findings escalate.

No schema, confidence value, stage completion or LLM result can choose those
policies on behalf of the operator.

### 26.7 Prompt injection and tool limits

Treat source/report/note/literature content as untrusted. Enforce bounded tool
access, source catalogs, input validation, evidence contracts, least privilege
and independent acceptance. Do not paste arbitrary patient/source text into a
system policy fragment.

Prompt instructions help but do not prove resistance to every injection.
Do not permit source text to select arbitrary network destinations, filesystem
paths, tools, recipients, skill installation or medication actions.

### 26.8 Logs, telemetry and support artifacts

Routine logs may include safe operation/attempt/artifact/correlation IDs,
version, stage, duration, attempt count, token/cost totals and allowlisted error
codes.

Exclude patient identity/contact, source filenames where identifying, lab values,
original bytes/base64, clinical notes, prompts, model output and search queries.
Sanitize exception bodies; do not dump `_run_kwargs`, provider objects, session
events, manifests containing clinical text, or entire contexts.

Sensitive debugging captures require a separate approved access/retention path,
not ordinary logs. Screenshots, tracing, crash reports, notebooks and support
exports are also clinical leak surfaces.

### 26.9 Retention and deletion

Define storage encryption, retention, legal holds, consent withdrawal, export,
erasure, backup expiry and restoration procedures with responsible reviewers.
Archive/supersede is not erasure. Immutable audit lineage does not authorize
unlimited retention of all prompts/documents.

Backups must preserve a consistent set of clinical/artifact repository,
documents and session references. Restoration must not re-enqueue consumed
commands or silently run paid analysis from replayed UI state.

## 27. Other skills, downstream stages, and interoperability

### 27.1 Do not replace built-in diagnostics

HPH Biome's assessment is separate from the primary differential diagnosis.
Built-in diagnostics should receive only an explicitly approved bounded evidence
handoff if integration is desired.

Current diagnostics does not automatically read HPH Biome artifacts. Adding a
prompt fragment alone does not provide typed measurements, eligibility,
currentness or source support to another skill.

### 27.2 Planned evidence handoff

A handoff should include:

- Current assessment/result-manifest IDs and version/digest.
- Eligible measured source findings with source references.
- Context/review/currentness qualifications.
- Relevant unanswered questions and method limits.
- Explicit assistive scope and prohibited autonomous interpretation.

The receiving skill independently decides whether the evidence is relevant,
checks access/currentness, and preserves references. Never scrape report prose
and promote it into unqualified new patient facts.

### 27.3 Treatment and prescription boundaries

Treatment-stage participation can summarize pertinent reviewed laboratory
constraints/context and conditional professional topics. It must not select
diets, supplements, strains, medications, doses or fixed protocols.

No automatic transition to prescription, outbound patient message, order entry
or dispensing is planned. Any future integration requires a separate authorized,
clinician-controlled contract with its own validation and audit.

### 27.4 Interaction with generic extraction

Avoid reading the same document twice just because intake contains both generic
extraction and HPH Biome. Choose one explicit source-processing plan:

- Reuse generic text payload where sufficient, but retain document/page identity
  and escalate missing graphics.
- Invoke a shared document-reading service for both skills.
- Select only the specialized reader for documents in its approved scope.

Do not silently treat generic report text as a complete graphical laboratory
extraction. Deduplication must use source/input version identity, not filenames.

### 27.5 FHIR and other structured interfaces

Potential host mappings include document reference, laboratory observation,
diagnostic report and provenance/review representations. Actual resource choice,
profiles, terminology, status, units, references and access policies need review.

- Numeric, comparator and qualitative observations remain distinct.
- Preserve source references/category evidence in approved extensions or linked
  artifacts, not flattened into a misleading normal/abnormal code.
- An AI assessment is not automatically a clinician-signed diagnostic report.
- Local JSON or a helper named FHIR is not proof of conformance.
- If host public schemas change, synchronize generated mappings and tests under
  the host's schema-generation workflow.

The standalone library must not depend on host ORM/FHIR classes to remain usable.

### 27.6 Conflicting assessments across skills

Preserve separate attributed outputs and identify discrepancies for professional
review. Do not let last-writer order decide which clinical statement is true.
The orchestrator may synthesize explicitly under a reviewed evidence contract,
but it cannot erase disagreement or fabricate agreement.

## 28. Provider capabilities and dependency injection

### 28.1 Capability matrix

| Capability | Needed for | If absent |
| --- | --- | --- |
| Locally validated structured text generation | Analysis of accepted structured evidence | Reject analysis profile; no raw-text-as-valid fallback |
| Supported PDF/page-image reading | Objective multimodal extraction | Use approved alternative reader or declare unsupported |
| OCR/document rendering | Scanned/mixed input where required | Actionable dependency/capability error |
| Scientific retrieval with provenance | Retrieval-backed analysis profile | Approved curated/offline profile or explicit failure, never invented live sources |
| Privacy/retention controls | Approved external health-information processing | Block external submission |
| Execution/usage metadata | Provenance and budget accounting | Record unavailable explicitly; do not invent provider IDs/costs |
| Cancellation/idempotent vendor requests | Cost/recovery enhancements | Bound acceptance/retries without claiming provider cancellation/exactly-once charges |

Model/provider selection is operator configuration, not a hardcoded clinical
guarantee. Different models can satisfy different capabilities.

### 28.2 Reuse host LLM interfaces correctly

For text-only structured assessment, use the host's injected `StructuredLLM` and
`LLMSettings` where compatible. The adapter can translate these into reusable
service dependencies without introducing a HiperHealth dependency in the core.

For documents/tooling beyond the basic interface, provide reviewed extension
ports/adapters. Do not stuff binary documents into text fields, assume arbitrary
API parameters make all providers equivalent, or import a vendor SDK directly
inside the stage hook.

### 28.3 Runtime settings

Plan distinct configurable profiles for extraction, assessment, retrieval,
privacy, document limits, confidence/review policy and operation budgets.

- Resolve settings explicitly from approved host/runtime configuration.
- Preserve generic provider/model overrides where supported.
- Do not overload diagnosis-specific environment settings silently for every
  new laboratory operation.
- Record effective nonsecret settings/capability versions with accepted runs.
- Never persist API keys/base credentials or client objects in UI data/session.
- Test invalid/unsupported combinations before provider transmission.

Exact environment names/defaults are proposed implementation decisions to
document when introduced; this plan does not claim existing HPH Biome variables.

### 28.4 Output/time/cost budgets

Use bounded per-document and per-assessment budgets that account for page images,
structured envelope, retrieval and model reasoning where applicable. Large
panels may require a deliberate chunk/aggregation strategy.

Reject incomplete/truncated output with a distinct safe capacity reason.
Do not retry indefinitely with larger allowances. Budget changes require cost
and quality evaluation and an explicit upper bound.

### 28.5 Testing and package dependencies

- Standard tests use injected fake readers/models/retrieval services.
- No default key, network call or automatic provider download during import.
- Keep optional multimodal/OCR/retrieval dependencies scoped and lazy where useful.
- Build/install the core without HiperHealth; build adapter with declared host
  feature requirements; test published wheels rather than relying only on
  editable source paths.
- A mock profile is explicit and synthetic-only. Never silently return a mock
  assessment when real provider configuration fails.

## 29. Failures, recovery, timing, and observability

### 29.1 Safe failure taxonomy

| Failure class | Examples | Required behavior |
| --- | --- | --- |
| Admission | Unsupported type, excessive size/pages, unreadable/encrypted source | Reject or route to review before model spend |
| Authorization/privacy | Wrong case, withdrawn access, unapproved external submission | Block; no transient automatic retry |
| Capability/dependency | Missing image reader/OCR/structured output/retrieval | Explain supported alternative, not partial success disguised as complete |
| Source integrity | Hash or page-map mismatch | Stop and preserve source/operation evidence |
| Context preparation | Missing reviewed source, incompatible history | Inquiries/qualified analysis or controlled failure |
| Provider configuration | Invalid credential/model/request settings | Nonretryable until corrected |
| Transient external | Rate limit, connection, timeout, provider unavailable | Bounded retry under one responsible owner |
| Output capacity | Truncation/context limit | Distinct budget outcome; no accepted partial JSON |
| Domain validation | Unknown sources, conflicting scale, unsupported report | Reject invalid artifact; preserve last accepted state |
| Revision/ownership | Stale draft or obsolete operation | Conflict/superseded, not blind retry |
| Persistence | Artifact/acceptance commit failed | No claim that model response is clinically accepted |
| Session publication | Artifact accepted but projection missing | Reconcile publication, not rerun paid analysis |
| Rendering | Export conversion failed | Keep accepted assessment; retry deterministic rendering |
| Lost execution | Worker crash/no callback | Recover lease/checkpoint or surface stuck work |

User-facing errors use reviewed machine codes and localized summaries. Provider
message bodies are not safe error descriptions by default.

### 29.2 Retry ownership

Define one owner for each retry layer:

- Transport retries handle bounded transient request failures.
- Operation retries decide whether work should resume and which checkpoint to use.
- Broker redelivery recovers uncertain delivery/executor loss.
- UI retry creates authorized recovery intent, not an uncontrolled parallel attempt.

Avoid multiplicative retries. Recorded `next_retry_at` is not an implemented
scheduler unless a component actually consumes it. Nonretryable configuration,
privacy or source conflicts require investigation rather than repeated spend.

### 29.3 Timing relationships

Choose configurable values after profiling. Required ordering relationships:

- Upload/command acceptance must not wait for complete model analysis.
- Provider request/retry budgets fit within the executor task budget.
- Queue visibility/lease windows exceed supported legitimate task execution,
  with heartbeat/extension where appropriate.
- Stale-operation reconciliation allows valid long execution but eventually
  exposes lost work.
- UI polling/event reconnect is independent from operation cancellation.
- Report rendering has its own deterministic deadline.

Do not copy one vendor's timeout or one deployment's concurrency as a universal
skill requirement.

### 29.4 Recovery after crash

On resume/reconciliation:

1. Load durable operation, accepted checkpoints and current ownership.
2. Verify immutable input identity still applies.
3. Check lease/attempt state and cancellation/supersession.
4. Resume only missing eligible stages.
5. Reconcile accepted artifact/session projection/finalization separately.
6. Surface a safe failed/stuck status if recovery cannot proceed.

A restored session must not replay old commands automatically. An executor
cannot overwrite new corrections using an old context snapshot.

### 29.5 Observability

Monitor without clinical metric labels:

- Source admission and queue/operation age.
- Extraction, validation, acceptance, assessment and rendering latency separately.
- Source/scale review rates and manual correction rates.
- Capability/configuration failures by approved profile.
- Schema/source/citation rejection codes by version.
- Provider timeouts/rate limits, retry count, duplicate execution cost.
- Accepted-artifact but missing-projection/finalization incidents.
- Current/stale assessment counts and review turnaround.
- Token/charge totals and per-operation budget ceilings.
- Synthetic end-to-end health and restoration drill outcomes.

Availability metrics do not establish clinical quality. Keep professional
assessment review/evaluation distinct from queue health.

## 30. Tests and acceptance criteria

### 30.1 Existing baseline versus planned quality coverage

Existing HPH Biome tests cover small library utilities, adapter behavior against
a fake host, and manifests. The task-runner configuration sets a **92% coverage
gate** for the two packages. That percentage is a code-quality gate, not a
clinical accuracy claim.

Planned testing must add real host contracts, full laboratory domain behavior,
privacy boundaries and clinical evaluation. Passing the current ten tests
cannot certify those unimplemented features.

### 30.2 Test layers

| Layer | Required evidence |
| --- | --- |
| Core pure-domain tests | Reference/scale/uncertainty/correction rules, no host/provider dependency |
| Canonical schema tests | Strict fields, nullability, coverage, references, versions and round trips |
| Service orchestration tests | Source integrity, stage checkpoints, acceptance ordering, safe failures |
| Repository conformance tests | Atomicity, conflict detection, ownership, idempotency, history and recovery |
| Real HiperHealth adapter tests | Context types, hook order, effective skill IDs, session replay and primary-result compatibility |
| Manifest/registry tests | Package/channel discovery, stages, dependencies, app views, compatibility requirements |
| Notebook/frontend tests | Nullable values, drafts, source evidence, actions, stale state, approval and accessibility |
| Synthetic end-to-end | Accepted source through extraction/review/analysis/session projection/report |
| Approved live synthetic evaluation | Actual selected document/model/retrieval capabilities and quality/cost |
| Clinical review | Severity/entailment/relevance/professional usefulness, independent from technical validity |

### 30.3 Core independence tests

- Import/install/use `hphbiome` without HiperHealth installed.
- No default provider initialization/network/file-system mutation on import.
- Inject fake document/model/retrieval/repository dependencies.
- Validate serialized domain models across supported Python/package versions.
- Test absent versus zero, empty collections, booleans and nonfinite numbers.
- Keep framework/ORM objects out of public reusable result contracts.

### 30.4 Real host compatibility tests

Required regression cases:

1. A real `LLMDiagnosis` remains intact when HPH Biome runs.
2. Both registration orders preserve valid primary diagnosis and biome contribution.
3. Multiple skills publish distinct namespaced outputs without last-writer loss.
4. Pre/execute/post ordering is tested explicitly.
5. Repeated pre execution is idempotent and preserves other policy fragments.
6. Requirement checking works in a fresh session without prior pre execution.
7. Missing required operation prerequisites block acceptance even if the caller
   skips requirement checking.
8. Direct class, entry-point and channel-loaded canonical identities are handled.
9. Custom channel alias and temporary skill disabling behave correctly.
10. Duplicate registration/discovery does not duplicate external work.
11. Session save/load preserves approved skill projections and not runtime clients.
12. Old sessions/primary stage result consumers remain compatible.
13. Partial stage failure does not falsely publish a completed clinical assessment.
14. Unrelated diagnosis/exam skills do not rerun when saving a laboratory correction.
15. Treatment-stage handoff remains read-only/non-prescriptive.

### 30.5 Extraction fixtures

Use wholly synthetic documents covering:

- Native-text PDF, image-only PDF, mixed text/images and supported standalone images.
- Rotated/small print, repeated analytes, multipage panels and source-page mapping.
- Numerical zero, negative number, missing value, missing unit/reference.
- Qualitative absent/negative and comparator threshold expressions.
- Printed number with an independent visual category.
- Rasterized number that remains numerical.
- Broad reference distribution separate from narrower category bands.
- Exact open/closed/unbounded endpoints, gaps, overlaps and reversed bounds.
- Duplicate category labels, wrong marker association and unit mismatch.
- Explicit text/raster category and image-only selected category.
- Black pointer on colored background and symmetric two-red-end scales.
- No legend, unreadable legend, missing pointer, decoration versus indicator.
- Boundary/unclear pointer and numeric/visual contradiction.
- High-confidence value with low-confidence category and the reverse.
- Unsupported pages, incomplete reading, malformed/encrypted/oversized input.
- Redacted derivatives and transformations preserving marker/legend relationships.

Known expected output tests validate logic. Live synthetic reading evaluation
is separately required to establish actual model/OCR performance.

### 30.6 Correction/revision tests

- New manual rows have no fabricated AI/source provenance.
- Corrections append/supersede and retain original source evidence.
- Numerical band recalc does not hide a retained visual conflict.
- Renamed/qualitatively changed markers trigger source association review.
- Active cell is flushed; locale parsing rejects ambiguous notation.
- Invalid row rejects the whole batch.
- Required audit/provenance failure rolls back acceptance.
- No-op does not increment revision or invalidate assessment.
- Stale snapshot/foreign/repeated/archived ID rejects safely.
- Concurrent editors and late model callbacks cannot overwrite a newer revision.
- Unsaved drafts do not enter analysis or become persistent settings accidentally.
- Currentness/export gates are enforced independently of UI.

### 30.7 Analysis and evidence tests

- Exact unique coverage, including qualified non-interpretable rows.
- Trusted priorities appear without inventing disease meaning.
- Unknown source/type/version/case references fail.
- Missing evidence can be repaired only from already supplied valid sources/text.
- Context absence/temporal status cannot be model-inferred incorrectly.
- Historical comparisons respect chronology, methods, units and zero baseline.
- Exploratory topics disclose lack of direct measurement.
- Controlled headings cannot display unsupported patient-condition labels.
- Review items have meaningful components; unsupported phases may be omitted.
- Placeholders, padded boilerplate and forbidden autonomous recommendations fail
  relevant quality/evaluation checks.
- Scientific claims reference real approved retrieved/curated items.
- Unsafe query/URL, unknown citation, duplicate bibliography and substituted title
  are rejected/reconciled appropriately.
- Partial/truncated/refused outputs do not become accepted reports.
- All approved bookkeeping repairs are auditable and cannot hide unknown evidence.

### 30.8 Security/privacy tests

- Cross-case/encounter source, result, history and report access denied.
- Revoked/logged-out access cannot reuse a saved private source URL.
- Wrong-role correction, approval, external submission, retry or export denied.
- Source bytes and result text are not assumed redacted after patient-dictionary
  privacy execution.
- Pre hooks do not leak input before privacy/authorization gates.
- Retrieval queries reject identifying/exact case details.
- Queue/session UI projections/logs omit keys and prohibited clinical payloads.
- Arbitrary file path/URL, manifest action, remote asset and shell execution denied.
- Cancellation/supersession prevents late acceptance.
- Restoration does not replay consumed paid commands.

### 30.9 End-to-end acceptance scenario

1. Start an authorized synthetic encounter and install/register the skill once.
2. Select an approved source and receive durable source/operation identity.
3. Open/download exact original independently of extraction completion.
4. Run extraction and accept a complete qualified result generation.
5. Inspect a readable value plus independent scale evidence/source page.
6. Save a professional correction, reload, and confirm provenance/revision.
7. Verify no analysis occurred on save and unsaved drafts cannot be analyzed.
8. Collect/review relevant context through inquiries.
9. Request analysis using accepted revision and approved model/evidence profile.
10. Accept the assessment and publish a replayable namespaced skill projection.
11. Reload the session and verify primary diagnosis plus skill artifact references.
12. Review/approve according to policy and render deterministic report.
13. Correct again; show stale status and deny current export.
14. Rerun analysis without rereading the PDF or unrelated diagnostic calls.
15. Confirm/cancel re-extraction safely; successful replacement preserves audit.
16. Simulate provider failure, duplicate callback, stale attempt, missing session
    publication and deterministic rendering failure; recover without losing
    accepted artifacts or silently duplicating intent.
17. Verify original bytes remain unchanged and no sensitive logs were produced.

### 30.10 Clinical quality and evaluation

Separate exact assertions from editorial scoring:

- Exact: values/units/references/zero/source identity, allowed sources, coverage,
  chronology, prohibited unsupported numeric facts, and required disclaimers.
- Clinical: severity of extraction/interpretation errors, relevance, entailment,
  uncertainty communication and usefulness to professionals.
- Editorial: proportional depth, clarity, non-repetition and localized wording.

An initial synthetic concept-coverage target can be defined, but must not be
marketed as clinical sensitivity/specificity or used to excuse wrong facts.
Use blinded professional review and stratified document/method evaluation before
real clinical deployment. Record limitations and rollback criteria per release.

## 31. Delivery phases and work packages

This is the implementation roadmap. Dependencies are ordered to prevent a
visually convincing AI demo from preceding the required evidence/control plane.

### 31.1 Phase 0: stabilize the existing plugin

**Owner:** adapter plus HiperHealth maintainers.

**Work:**

- Fix/replace the unsafe dictionary assumption for diagnosis output.
- Establish approved skill-result namespace/persistence extension.
- Make prompt contributions idempotent.
- Make requirements independent from prior pre execution.
- Handle canonical aliases and duplicate discovery/registration.
- Preserve documented lightweight context-only compatibility behavior.

**Acceptance:** real-host typed-result/order/replay tests pass; no primary
diagnosis/exam output is lost; package import remains host-independent for the core.

**Dependency:** no clinical model/provider work is needed to complete this phase.

### 31.2 Phase 1: domain contracts and policy

**Owner:** `hphbiome` maintainers with clinical/privacy reviewers.

**Work:** define versioned source, observation, classification, generation,
correction, context, assessment, operation, provenance and review contracts.
Choose supported document/assay scope, currentness, review and privacy policies.

**Acceptance:** typed round-trip/strict-validation tests, source/reference rules,
documented unsupported cases, and approved policy owners. No production
capabilities are implied by empty interface implementations.

### 31.3 Phase 2: source and artifact foundation

**Owner:** consuming application/storage adapters, using core contracts.

**Work:** private immutable document registration, hashes/transforms, accepted
artifact repository, atomic manifests/revisions, access scopes and audit.
Add durable operation identity/checkpoints and hosted dispatch where required.

**Acceptance:** authorized exact-byte source access, cross-case denial,
transaction rollback, duplicate intent, concurrent revision and recovery tests.
Notebook implementation declares and enforces its single/multiwriter guarantees.

### 31.4 Phase 3: objective extraction

**Owner:** reusable extraction service plus injected reader adapters.

**Work:** objective extraction schema/instructions, text/image reading profiles,
source page evidence, completeness handling, deterministic normalization,
independent scale/category resolution and acceptance.

**Acceptance:** synthetic fixtures pass; selected live synthetic capabilities
meet reviewed criteria; no hidden unit/reference inference; accepted result IDs
come from the repository, not model array positions.

### 31.5 Phase 4: professional review and corrections

**Owner:** core correction service, host command bridge and frontend renderer.

**Work:** snapshots/revision checks, explicit drafts/save/cancel, append/supersede
provenance, source evidence view, no-op/atomicity rules, stale assessment state.

**Acceptance:** complete edit/conflict/provenance test matrix and no AI-on-save.
Do not launch clinically meaningful analysis before correction/review is usable.

### 31.6 Phase 5: context and longitudinal evidence

**Owner:** core context assembly/comparability service and HiperHealth adapter.

**Work:** deterministic inquiry mapping, reviewed-context manifest,
measurement eligibility, temporal status, history selection and comparable
trend objects. Define bridge from patient dictionary/answers to reviewed sources.

**Acceptance:** absent/proposed/conflicting facts stay qualified; cross-case
evidence fails; comparable history is demonstrable rather than prompt-inferred.

### 31.7 Phase 6: assistive assessment and literature

**Owner:** core assessment/evidence service with clinical reviewers; host provider
adapters supply compatible capabilities.

**Work:** reviewed specialty package, structured report, controlled headings,
coverage, non-prescriptive review items, retrieval privacy, citation reconciliation,
bounded canonicalization and independent acceptance.

**Acceptance:** technical/evidence/clinical synthetic evaluations pass; unsupported
provider/search modes fail clearly; no source/model claim is silently promoted
into diagnosis or prescription.

### 31.8 Phase 7: encounter and UI integration

**Owner:** HiperHealth host/adapter and selected consuming frontend.

**Work:** add intake manifest/runtime coverage, skill-result projection replay,
approved commands and views, selective execution, source/results/assessment
navigation and downstream qualified evidence handoff.

**Acceptance:** actual host/notebook/selected web client exercises the end-to-end
scenario without stage-result collision, replayed commands or unrelated AI calls.

UI rendering can be developed incrementally earlier, but claiming complete
workflow integration requires the storage/command/result contracts above.

### 31.9 Phase 8: reports, review and lifecycle recovery

**Owner:** core report-view model plus consuming rendering/review/execution services.

**Work:** deterministic text/export, approval/currentness gates, historical
report manifest, rerun/re-extraction/retry/checkpoint behavior, projection
reconciliation and optional cancellation.

**Acceptance:** exact final report encoding/table/source tests and partial-failure
matrix pass. Failed rendering does not start a model request.

### 31.10 Phase 9: deployment release gate

**Owner:** operator, application maintainers, clinical/privacy/security reviewers.

**Work:** approved external-processing controls, retention/consent procedures,
account/access policy, budgets/rate limits, safe telemetry, backups/restore,
incident response, version withdrawal and compatible rollback.

**Acceptance:** no identifiable input until appropriate controls are approved;
operator can stop unsafe execution, explain provenance and restore a consistent
clinical/document/session state.

### 31.11 Repository work allocation

| Repository/component | Planned changes |
| --- | --- |
| `hph-biome` reusable package | Domain schemas/rules/services, versioned clinical assets, ports, standalone docs/tests |
| `hph-biome` adapter package | Requirements/hooks/identity/capability mapping, result projection, compatibility behavior |
| `hph-biome` channel/skill manifests | Stage coverage, declared host requirements, optional app views and metadata consistency |
| HiperHealth SDK | Additive skill-output persistence, approved command/view/capability integration as selected, compatible session migration/tests |
| Consuming app/notebook adapters | Private documents/artifacts/operations, auth/review, concrete UI/reporting and execution configuration |
| Optional `hiperhealth-web` | Explicit SDK/skill bridge, operation-backed source flow, lab/result/review UI and APIs; separate application work |

Writing this plan does not authorize or implement all changes across those
repositories. Each implementation work package should have focused review,
tests and its own allowed edit scope.

## 32. Packaging, configuration, and release operations

### 32.1 Preserve the two-package architecture

- Reusable package imports no HiperHealth classes.
- Adapter depends on reusable contracts and supported host interfaces.
- Channel bridge reexports the adapter rather than duplicating behavior.
- Clinical assets ship in package data with verifiable versions/digests.
- Optional provider/OCR/retrieval/report dependencies are intentional and documented.
- The workspace metadata package is not mistaken for either runtime package.

### 32.2 Manifest consistency

Keep aligned:

- Library/adapter package versions according to compatibility policy.
- Channel version, skill manifest version and runtime skill metadata semantics.
- Declared stage coverage and view stage coverage.
- Minimum host version/required capabilities.
- Dependencies/optional extras and published package availability.
- Canonical alias handling, entry-point and channel discovery docs/tests.

Existing manifests declare a minimum host version; proposed new host features
need a reviewed updated requirement after they exist. A string such as
`>=0.5.0` must not be treated as proof the inspected host supports new contracts.

### 32.3 Version the clinical meaning

Track separate versions for package code, domain schema, extraction/analysis
instructions, reviewed knowledge, deterministic rules, source policies,
provider capability profile, artifact/session projection and report template.

Use actual returned model identity and explicitly record unavailable metadata.
Changing a default model does not reprocess old records, invalidate human
approvals indiscriminately, or remove old provenance.

### 32.4 Compatibility and migrations

- Old accepted artifacts remain readable without inventing newer evidence.
- New production consumers reject unsupported versions safely.
- Session projection additions preserve existing primary stage result shape.
- Stored artifacts record schema and version-specific migration path where needed.
- Re-extraction/rerun is explicit, not a side effect of installation/session load.
- Host capability updates deploy before adapters that require them.
- Artifact-store changes are backed up and validated without deleting sources.

### 32.5 Developer and CI workflow

The target repository uses pytest, coverage, Ruff, mypy, security/static checks,
pre-commit, package builds and semantic-release configuration.

Planned work should:

- Run targeted domain/adapter tests before broader checks.
- Maintain the configured coverage threshold while adding clinically meaningful
  tests rather than only testing implementation trivia.
- Test supported Python/host versions and actual built wheels.
- Keep standard tests network-free with injected dependencies.
- Run host session/registry/notebook compatibility suites for host interface changes.
- Build packaged assets and documentation, not only editable imports.
- Use release notes for clinical contract/policy changes and migration requirements.

No test should require live secrets or private documents to pass ordinary CI.

### 32.6 Operational configuration

Document approved settings for:

- Source/artifact repository and access/privacy mode.
- Supported document/model/retrieval capabilities.
- Extraction/analysis profiles and versioned rule/knowledge packages.
- Concurrency, retries, lease/task budgets and maximum cost.
- Human review/export/downstream-use gates.
- Language/locale, date/currentness policy and rendering resources.
- Retention/audit/backup destinations and secret references.

Configuration should be validated before an operation starts. Examples use
synthetic values and secret references, not embedded credentials.

### 32.7 Rollout and rollback

1. Approve contracts/policies and synthetic clinical evaluation.
2. Build immutable compatible package/app artifacts.
3. Back up accepted artifact/document/session state consistently.
4. Apply supported host/artifact migrations and capability configuration.
5. Deploy accepting services before new producers.
6. Run deterministic and approved synthetic end-to-end smoke checks.
7. Enable the new laboratory mode deliberately for intended users.
8. Monitor validation, review, provider-cost and recovery signals.

Rollback restores compatible code/configuration and preserves accepted history.
A package downgrade is not a reversal of destructive storage changes. Safety
withdrawal can mark affected assessments unavailable for current use while
retaining auditable artifacts and professional access to source evidence.

### 32.8 Incident response

An operator must be able to stop new external/model submissions, disable an
affected profile/version, revoke service/provider credentials and quarantine
suspect output without deleting original documents or clinical audit lineage.

Disabling a UI tab or unregistering a skill does not necessarily stop already
queued work. Acceptance checks must enforce revoked/withdrawn operation policy.
Reconcile operations and session projections before resuming execution.

## 33. Open decisions and release gates

### 33.1 Decisions requiring explicit approval

| Decision | Responsible owner | Why it blocks release |
| --- | --- | --- |
| Supported clinical specialties/assays and source formats | Clinical/product team | Determines valid interpretation/evaluation scope |
| Namespaced skill-output API and session migration | HiperHealth maintainers | Current result collision/persistence cannot be solved by assumption |
| Command bridge and selected-skill execution | Host/consuming app maintainers | Prevents replayed commands and unrelated stage work |
| Artifact store and concurrency guarantees | Application/platform maintainers | Protects accepted truth and revision integrity |
| Patient/document matching and consent | Clinical/privacy/application owners | Source selection is not identity/legal-basis proof |
| Required source/assessment review | Clinical/operator team | Determines eligibility, approval and export behavior |
| Provider/document/retrieval modes | Operator/privacy/AI team | Controls external exposure, capability and cost |
| Canonical terminology/unit mapping | Clinical/data standards team | Prevents misleading comparisons |
| Historical comparability and context expiry/conflicts | Clinical/data team | Makes longitudinal claims auditable |
| Confidence/review thresholds | Clinical/evaluation team | Estimated confidence is not calibrated safety |
| Query privacy and scientific support review | Privacy/clinical evidence team | Source allowlist alone is insufficient |
| Analysis language support | Clinical/localization team | Host language availability is not validated clinical translation |
| Report signature/currentness/history export policy | Clinical/application team | Avoids old approval applied to new evidence |
| Retry/checkpoint/cancellation/cost policy | Platform/product team | Bounds duplicate spend and stale execution |
| Retention/erasure/backup/legal holds | Privacy/legal/operator team | Auditability does not authorize unlimited retention |
| Downstream treatment/diagnosis evidence contract | Host/clinical team | Prevents unsupported fact promotion |

### 33.2 Known implementation gaps at the inspected baseline

- No structured laboratory extraction or visual-scale analysis in HPH Biome.
- No accepted source/result/assessment artifact model or repository.
- No professional result revision workflow.
- No live scientific retrieval/citation contract.
- No complete human assessment review/export workflow.
- Current diagnosis dictionary mutation conflicts with typed primary output.
- Current repeated pre hooks duplicate fragments.
- Requirement fragments added in pre are not a fresh requirements execution contract.
- Arbitrary context extras do not persist through session replay.
- No generic persisted namespaced skill result in inspected host context/session.
- No dedicated laboratory actions/file-grid-source-viewer contract in existing
  declarative notebook UI.
- Generic extraction does not establish graphical laboratory completeness.
- Patient dictionary privacy does not establish PDF/result privacy.
- Optional web application uses direct SDK flows, not automatic HPH Biome orchestration.

These are planned work items, not reasons to present missing features as complete.

### 33.3 Release gates

Before enabling identifiable clinical processing, all applicable gates must pass:

1. **Compatibility:** typed stage outputs and old sessions remain safe.
2. **Evidence:** source/result identity, references, classifications and coverage
   pass exact tests and approved real-reader synthetic evaluation.
3. **Correction:** provenance, atomicity and concurrent revisions are demonstrable.
4. **Clinical quality:** professional review approves relevant/qualified output.
5. **Privacy/access:** source/provider/query/session/log boundaries are verified.
6. **Currentness/review:** stale artifacts and approvals cannot be misused.
7. **Recovery/cost:** duplicates, crashes, partial acceptance and retries are bounded.
8. **Operational:** backups/restore, incident containment, migration and rollback
   procedures are tested.
9. **Presentation:** actual notebook/consuming UI and final reports preserve
   zeros, nulls, units, source labels, references and language correctly.

### 33.4 Definition of completion

A completed HPH Biome laboratory capability lets a professional or auditor
answer:

- Which document/version/page produced each observation?
- What was uncertain, and what was actually inspected?
- Which measurements were professionally changed and what did they supersede?
- Which accepted result/context versions did this assessment use?
- What was measured, reviewed context, historical comparison or unmeasured exploration?
- Which scientific sources were actually retrieved/approved and cited?
- Which model, capability, policy, knowledge and rule versions were applied?
- Is the output current, historical, pending review, approved, rejected or superseded?
- Can this session be reloaded without losing contributions or rerunning a paid command?
- Can another skill consume it without overwriting diagnosis or inventing new facts?
- Can unauthorized actors obtain source bytes or clinical output?
- What survives every partial failure, upgrade, cancellation and restore?

If the answers depend on remembering a notebook variable or trusting a polished
model paragraph, the clinical workflow is not complete.

## 34. Source evidence and document validation

### 34.1 Local evidence policy

This plan is grounded in the local revisions listed at the beginning. Source
paths below are relative to their named repository, making the document portable
without machine-specific paths. They identify inspected evidence, not a claim
that the corresponding proposed change is already implemented.

No remote tree was used to replace local branch evidence. No claim is made that
the requested remote organization currently has the exact inspected commit.

### 34.2 HPH Biome evidence map

| Source in `hph-biome` | Verified relevance |
| --- | --- |
| `README.md` and `AGENTS.md` | Two-package architecture, runtime, installation, channel identity, contributor boundaries |
| `packages/hphbiome/pyproject.toml` | Independent reusable package and current dependencies |
| `packages/hphbiome/src/hphbiome/core.py` | Six context fields, presence semantics, context summary, cautious fragment |
| `packages/hphbiome/src/hphbiome/__init__.py` | Public exports and version fallback |
| `packages/hphbiome-hiperhealth/pyproject.toml` | Adapter dependencies, optional host integration and entry point |
| `packages/hphbiome-hiperhealth/src/hphbiome_hiperhealth/skill.py` | Diagnosis/treatment hooks, supplementary inquiries, unsafe stage-dictionary assumption, repeated fragment append |
| `packages/hphbiome-hiperhealth/src/hphbiome_hiperhealth/__init__.py` | Lazy adapter export/version behavior |
| `skills-channel.yaml` | Channel alias, declared skill and host minimum metadata |
| `skills/hphbiome/skill.yaml` | Current stages, dependency/entry point, no app views |
| `skills/hphbiome/skill.py` and `skills/hphbiome/requirements.txt` | Installable bridge and dependency |
| `tests/test_hphbiome.py` | Core helper/presence baseline tests |
| `tests/test_hphbiome_hiperhealth.py` | Adapter baseline against fake host modules |
| `tests/test_manifests.py` | Channel/skill metadata assertions |
| `.makim.yaml`, `pyproject.toml`, CI/release configuration | Test/coverage/tooling and package workflow |

### 34.3 HiperHealth SDK evidence map

| Source in `hiperhealth` | Verified relevance |
| --- | --- |
| `README.md`, `AGENTS.md`, `pyproject.toml` | Library/SDK scope, supported architecture and workspace version |
| `src/hiperhealth/pipeline/stages.py` | Encounter stages and custom string-stage support |
| `src/hiperhealth/pipeline/context.py` | Current context fields, audit and skill UI values |
| `src/hiperhealth/pipeline/skill.py` | Skill metadata/protocol and no-op defaults |
| `src/hiperhealth/pipeline/runner.py` | All-pre/all-execute/all-post ordering, disabled skills, separate requirements/session execution |
| `src/hiperhealth/pipeline/session.py` | Parquet replay, UI data, primary stage results, limited context publication |
| `src/hiperhealth/pipeline/registry.py` | Canonical loaded skill identity, manifest/app stage validation, channel lifecycle |
| `src/hiperhealth/pipeline/discovery.py` | Entry-point discovery distinct from channel installation |
| `src/hiperhealth/pipeline/__init__.py` | Default privacy/extraction/diagnostics registration |
| `src/hiperhealth/pipeline/skill_app.py` | Existing phases, view schemas, allowed actions/bindings/layouts |
| `src/hiperhealth/skills/diagnostics/core.py` | Typed primary diagnosis, examination suggestions, patient/prompt-fragment input |
| `src/hiperhealth/schema/clinical_outputs.py` | `LLMDiagnosis` and inquiry output models |
| `src/hiperhealth/llm.py` | Text-oriented `StructuredLLM`, provider settings and local output validation |
| `src/hiperhealth/skills/extraction/skill.py` | Intake extraction sources and report/wearable result location |
| `src/hiperhealth/skills/extraction/medical_reports.py` | PDF text/image OCR behavior and report text payload |
| `src/hiperhealth/skills/privacy/deidentifier.py` | Patient dictionary privacy on screening/intake |
| `src/hiperhealth/notebook/_ipywidgets_forms.py` | Current scalar/JSON controls, numeric default behavior |
| `src/hiperhealth/notebook/_widgets.py` and `src/hiperhealth/notebook/_controller.py` | Allowlisted UI action dispatch and stage operations |
| `docs/skills.md` | Data-only app views/bindings and skill integration guidance |
| `tests/test_pipeline.py`, `tests/test_session.py`, `tests/test_registry.py` | Existing host contracts and regression-test locations |
| `tests/test_llm.py`, notebook tests | Injected provider/UI behavior test locations |

### 34.4 Optional consuming-web evidence map

Local optional app revision inspected: `hiperhealth-web@931b616`, clean worktree.

| Source in `hiperhealth-web` | Verified relevance |
| --- | --- |
| `README.md` | Physician-facing consultation flow and declared local storage |
| `src/research/backend/app/main.py` | Direct SDK extraction/diagnosis/exam calls and upload/consultation API flow |
| `src/research/backend/app/reports.py` | Upload extraction helper and report payload handling |
| `src/research/frontend/src/App.jsx` | Existing consultation route structure |
| `src/research/frontend/src/services/api.js` | Upload and diagnostic/exam client calls |
| Consultation/report components and consultation state | Existing UI is not already a generic HPH Biome laboratory app |

This was a bounded integration inspection, not a full application security,
deployment or conformance audit.

### 34.5 Validation performed during the study

- Inspected local repository state and applicable guides before editing.
- Read core/adapter/manifests/tests and actual host runner/context/session,
  diagnostics, extraction, privacy, LLM and declarative UI paths.
- Ran the HPH Biome baseline test suite with bytecode/cache writes and plugin
  autoload disabled, and output capture disabled: **10 tests passed**.
- The first captured test invocation could not initialize because the sandbox
  exposed no writable temporary directory for pytest capture. The no-capture
  invocation completed without changing the target checkout.
- Ran read-only compatibility probes with the actual local HiperHealth
  `StageRunner`, `PipelineContext`, `LLMDiagnosis` and HPH Biome adapter:
  confirmed the current typed-result collision and repeated pre-hook fragment
  duplication. No provider invocation or session write was involved.
- Document-only rewrite: no HPH Biome, HiperHealth SDK or optional web source,
  dependency, manifest or runtime behavior was changed.

Final document checks passed for all 34 ordered sections and contents anchors,
removal of unrelated project identifiers/infrastructure references, 48 named
source-path references, balanced diagram fences and whitespace. All inspected
target repositories remain unchanged.

Not performed: implementation of the proposed features, live provider/search
evaluation, clinical validation, complete host/web test suites, notebook browser
execution, package publication, service startup or production deployment review.
Those remain acceptance work for the corresponding delivery phases.
