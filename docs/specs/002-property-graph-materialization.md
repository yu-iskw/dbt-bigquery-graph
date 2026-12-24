# SPEC-002: BigQuery property graph materialization

- Status: Proposed, experimental until lifecycle and engine compatibility gates pass
- Package: `dbt_bigquery_graph`
- Repository: [yu-iskw/dbt-bigquery-graph](https://github.com/yu-iskw/dbt-bigquery-graph)
- Scope: Approach C (DAG-aware custom materialization)
- Depends on: [SPEC-001: BigQuery Graph macro package](001-macro-package.md)
- Baseline: repository initial commit `7a33cfdfc0a9cebc215b0a3d2c87129ac860a3b3`
- Last updated: 2026-12-24

## 1. Objective

Enable a dbt project to manage property graph definitions declaratively as executable DAG nodes, with normal inputs, graph queries, and graph integrity tests in the same build. Reuse SPEC-001's definition schema, validators, SQL renderer, metadata APIs and serializers instead of implementing a second graph compiler or a custom adapter.

A graph is not a queryable relational table. Define what native-ish behavior is feasible through dbt's supported custom Jinja materialization mechanism, and document the boundaries of that behavior. Do not hide engine limitations by misrepresenting a graph as a table in the relation cache.

### User stories

- As a dbt developer, I define a graph using YAML/JSON/native mappings or a small model file and package macros, without writing a custom macro.
- A graph build waits for its declared upstream node and edge models/tests.
- A graph-consuming model declares a dependency and executes GQL using the same target-specific graph name.
- I can rebuild a graph, inspect it, identify drift or failure, query it in downstream data models, and isolate dev/test/prod.
- I can use a macro-only workflow if my dbt engine cannot safely support the custom materialization.

### Non-goals

- Modify dbt Core or v2, add a native graph RelationType, guarantee graph-aware catalog/docs/state features, implement a whole GQL parser, provision graph infrastructure, synchronize all database objects automatically, or offer transactions/atomicity across multiple BigQuery objects.
- Do not equate a model DAG dependency with BigQuery enforcing graph integrity. Data tests still matter.
- No auto-deletion of graphs when graph model files disappear; no silent cleanup of graph objects owned by other projects.
- No change to the public syntax or native mapping values in SPEC-001 unless negotiated there and tested in both specs.

## 2. Architectural constraints and verified sources

- dbt supports [custom materializations](https://docs.getdbt.com/guides/create-new-materializations), including v2. Materializations normally return created Relations to maintain a relation cache.
- v1 [relation types](https://github.com/dbt-labs/dbt-adapters/blob/f312a3377d17926ddfccdd15d351fe3a990c3d5a/dbt-adapters/src/dbt/adapters/contracts/relation.py) do not define a property graph. Its [BigQuery adapter](https://github.com/dbt-labs/dbt-adapters/blob/f312a3377d17926ddfccdd15d351fe3a990c3d5a/dbt-bigquery/src/dbt/adapters/bigquery/impl.py) uses table/routine metadata and table deletion for ordinary relations.
- v2 [metadata adapter](https://github.com/dbt-labs/dbt/blob/93b0767d112dbc20be8f7c38b6f90dd3d1431969/crates/dbt-adapter/src/metadata/bigquery/mod.rs) likewise does not establish graph-specific discovery.
- BigQuery defines graph DDL and graph-specific [metadata](https://docs.cloud.google.com/bigquery/docs/information-schema-property-graphs); an ordinary table/view cannot share a graph name. BigQuery's [graph schema overview](https://docs.cloud.google.com/bigquery/docs/graph-schema-overview) explains that breaking input table/column changes can invalidate a graph.
- dbt v2 [static analysis](https://docs.getdbt.com/docs/build/about-static-analysis?version=2) may be disabled at model level on valid unrecognized dialect features, but `off` cascades to descendants. Determine behavior rather than assuming every parser path honors it.
- dbt [ref](https://docs.getdbt.com/reference/dbt-jinja-functions/ref) links model dependencies and renders relation names. Dependencies may need explicit SQL comments when ref calls occur only during execution. dbt [state selection](https://docs.getdbt.com/reference/node-selection/methods?version=2) treats meta/tag changes as metadata-only; vars changes may not be sufficient for state:modified. Never advertise graph-aware state selection without tests.

These facts establish the design constraints, not proof that a graph model can successfully execute. Critical uncertainty: can a graph-only materialization return an empty relations list and still support dependable graph name resolution and downstream execution across engines?

## 3. Design alternatives and gated decision

| Variant | Description | Benefits | Blocking risks |
|---|---|---|---|
| C1: graph-only | `property_graph` model creates actual graph named by its dbt relation identity; no relational cache insertion. | Best UX, no extra physical table. | Non-SELECT model body, graph discovery, empty return, downstream metadata hydration, docs/state. |
| C2: explicit manifest relation | Separate `property_graph_manifest` materialization creates a real one-row metadata table and separate property graph. | Honest relational cache contract; regular model SQL shape. | Two assets, non-atomic deployment, schema drift, naming and cleanup. |
| B: operations only | SPEC-001 creates graph outside dbt model DAG. | Lowest risk, actual graph metadata used. | Requires explicit multi-step ordering. |

**First test C1 with a minimal fixture.** Do not spend effort on C2 unless C1 fails a mandatory lifecycle criterion or has unacceptable static-analysis fallout. If C2 cannot safely maintain DAG/lifecycle either, ship B and provide a minimal reproduction for upstream dbt. Different engine variants may have different support verdicts, but the package must never silently choose C2 or create extra physical objects for a user who selected C1.

### 3.1 Target DAG

```mermaid
flowchart TD
  P[people model or seed] --> G[people_graph property graph model]
  F[follows model or seed] --> G
  P --> PT[unique and not-null tests]
  F --> FT[unique and endpoint relationship tests]
  PT -. dbt build gating .-> G
  FT -. dbt build gating .-> G
  G --> Q[person_connections: GRAPH_TABLE]
  G --> T[Graph singular integrity test]
  Q --> D[Ordinary downstream table]
```

Solid arrows indicate intended dbt model dependencies. Dotted arrows are desired test gates under dbt build, not claims about explicit graph edges. Test scheduling, failure propagation and multi-parent relationship tests using actual selected-resource/run-results evidence.

## 4. Shared configuration and model input

### 4.1 C1: pure graph model definition

The user writes the same versioned mapping as SPEC-001. For this materialization, omit graph identity or provide only fields consistent with the model-derived graph target. The graph's identity is the resolved `this.database`, `this.schema`, `this.identifier`, including dbt-generated aliases/schema/database naming. Use the package's relation_name helper; never use model file name as a substitute. When invoked via SPEC-001 operation instead, the definition must provide a graph identity.

Example root dbt_project.yml excerpt:

```yaml
vars:
  people_graph_definition:
    version: 1
    nodes:
      - alias: Person
        relation: {kind: ref, name: people}
        key: [id]
        label: Person
        properties: [id, name]
    edges:
      - alias: Follows
        relation: {kind: ref, name: follows}
        key: [edge_id]
        label: Follows
        properties: []
        source: {node: Person, columns: [source_id], references: [id]}
        destination: {node: Person, columns: [destination_id], references: [id]}
```

`models/graphs/people_graph.sql`:

```jinja
{{ config(materialized='property_graph') }}

-- depends_on: {{ ref('people') }}
-- depends_on: {{ ref('follows') }}

{{ dbt_bigquery_graph.property_graph_model_sql(
    var('people_graph_definition'),
    this
) }}
```

The model helper calls SPEC-001's utility render_graph with graph_target set to the fully-qualified name from this, and mode='replace'. It returns one CREATE OR REPLACE PROPERTY GRAPH statement with no database mutation. Comments render as SQL comments and declare dependencies. For a static no-file example, a model can pass an inline native Jinja mapping. For external `graphs/people.yaml` or JSON, load and wrap data on the command line into --vars (or check a project var into version control); not arbitrary file access from Jinja. Serialized content is accepted via explicit format using the same parser.

This is a proposed non-SELECT model body, not proven compatible with either engine. First exercise a tiny static DDL model with explicit Jinja refs and one graph before building the structured-definition helper.

### 4.2 Explicit and verified dependency rules

The logical definition supports `ref`, `source` and literal names. A property graph's source relations must be built/available at execution time.

1. Each model/seed/source referenced by the graph definition must be declared in the dbt graph. For initial implementation require static `-- depends_on: {{ ref(...) }}` and `-- depends_on: {{ source(...) }}` SQL comments when references are data-driven in a graph definition. For users with large graph definitions, provide a utility that emits the required comment **text** for generation/copying; it is not an automatic parser extension and must not be invoked solely at runtime to claim a parse-time dependency.
2. Package resolution must call dbt's real ref/source in the supported dbt parse/compile contexts, never invent a name that ignores dbt aliases or custom schema naming.
3. During compatibility probing inspect manifest.json `depends_on.nodes` to verify expected exact unique IDs for ref/source inputs. Where model context makes the manifest available, validate expected dependency declarations at runtime before DDL. If context is unavailable/insufficient, require an external manifest assertion/test and fail closed for missing declarations identifiable by the engine. Do not infer dependency edges from resolved warehouse names.
4. Literal relations create no dbt dependency by design; users are responsible for availability. Physical input models only; graph input cannot be ephemeral or another property graph object.
5. Graph consumers must explicitly use ref on the graph model for scheduling. The helper returns only the graph FQN, not a pretend selectable table relation. SQL identifiers in `GRAPH_TABLE` are graph names, not a table scan.
6. Selection semantics: `dbt build --select +people_graph+` is the main verified path, not `dbt build --select people_graph` building all parents automatically. Explicitly test parent-only, child-only, tags/path selection and missing upstream cases. An ordinary dbt run is not a data-test gate.

Proposed consumer model `models/person_connections.sql`:

```jinja
{{ config(materialized='table') }}

select *
from {{ dbt_bigquery_graph.graph_table_sql(
    dbt_bigquery_graph.graph_model_name(ref('people_graph')),
    'MATCH (a:Person)-[:Follows]->(b:Person)
     RETURN a.id AS source_id, b.id AS destination_id'
) }}
```

`graph_model_name` returns the graph identity mapping, not a Relation that can be queried as a table. C1 support requires dbt allowing this ref to a graph-only DAG node without failing metadata hydration; verify. If a dbt engine cannot resolve that ref reliably, do not tell users to use a hard-coded FQN and call the dependency complete.

### 4.3 Configuration interface

| Config or option | Proposed behavior |
|---|---|
| materialized: property_graph | Opt-in graph-only materialization. |
| database/schema/alias | Standard dbt config; used as actual graph identity. |
| full_refresh | Re-execute desired graph DDL; never drop node/edge relations. No drop/recreate of graph solely because full_refresh is set. |
| tags/enabled | Standard dbt behavior; no custom handling. |
| pre_hook/post_hook | Run using customary materialization hook semantics, after name/definition validation, within actual execution only. A post-hook failure is a run failure; graph could already exist. |
| grants, persist_docs, contract.enforced | Not implicitly applied to non-relational graph objects. Explicit unsupported enabled settings fail with actionable explanation; do not silently execute table-specific APIs. Prove exact config detection for supported engines. |
| incremental_strategy, partition_by, cluster_by, unique_key | Not meaningful for graph definition; reject explicit incompatible settings rather than ignore. |
| static_analysis (v2 only) | Use baseline first, strict for tests, off only when needed and explicitly configured; do not set it globally or on v1. |

Restrict features to what the selected engine actually supports. Avoid custom config keys until proven portable; use official config surface and existing Jinja macros. User-defined graph schemas stored only in meta or vars are not assumed to trigger dbt state:modified. The package initially recommends explicit graph model selection when graph definitions change. Use version-controlled files and CI test assertions for that workflow; do not promise state-based graph reconciliation.

## 5. Package API (extensions to SPEC-001)

These helpers do not introduce a second definition schema. They must be documented in macro properties and included in mirror-layout macro tests.

| Macro | Returns | Responsibility |
|---|---|---|
| `property_graph_model_sql(definition, model_relation, format='native')` | string | Use relation_name(model_relation), prepare_graph with graph_target, render create DDL with replace mode. No I/O. Reject contradictory user-supplied graph name. |
| `graph_model_name(model_relation)` | dict | Convert C1 model identity to canonical graph name. No warehouse lookup; never fabricate Relation.type. |
| `graph_manifest_model_name(model_relation)` | dict | C2 only: canonical graph name with deterministic suffix `__graph` derived from the real manifest table identity; reject overflow/collisions. |
| `graph_dependency_comments(definition, format='native')` | string | Optional offline generation helper yielding literal SQL depends_on Jinja comment lines for ref/source descriptors (escaped supported names); no execution, no claimed automatic DAG wiring. Literal paths are reported only in docs/validation, not invented refs. |
| `validate_graph_model_config()` | none | Private-by-convention materialization helper; validate explicit incompatible configs, build command context and target safety. Not required for consumer use. |

Use SPEC-001 get_property_graph/list_property_graphs/serialize_graph_result to obtain metadata and native objects or JSON/YAML outputs. In graph tests use SPEC-001 graph_table_sql. Keep the stable resolution and quoting logic in one place. No requirement for consumers to implement macros just to create a graph or consume metadata.

The narrow definition override semantics in SPEC-001: model helper accepts omitted graph or a partial graph name if all supplied fields match the resolved model target. After adding the target, validate against the complete canonical schema. Operation utility still requires a definition graph identifier, so incomplete model-only definitions cannot deploy to an ambiguous target via run-operation.

## 6. C1 implementation and lifecycle

### 6.1 Minimal feasibility experiment (not production code)

```jinja
{% materialization property_graph, adapter='bigquery' %}

    {% call statement('main') %}
        {{ sql }}
    {% endcall %}

    {{ return({'relations': []}) }}

{% endmaterialization %}
```

Here `sql` denotes the compiled model SQL exposed to this materialization. Test that variable/context and statement invocation in both engines (v1 adapter built-in table implementation also uses compiled_code). This spike assumes model SQL has one generated graph DDL and that dbt accepts an empty relations list. It deliberately contains no caching hacks. Add production safeguards only after the spike passes.

### 6.2 Production execution contract

At materialization runtime:

1. Validate target is BigQuery, execution command is a supported run/build command, resolved object identity and allowed configs. Validate generated graph definition/identity at compilation using the model helper; the model contract is that its sole non-comment SQL is the helper's single CREATE OR REPLACE statement. Model/Jinja authors are trusted executable code; this is not a sandbox for arbitrary untrusted SQL. Do not try to parse arbitrary SQL with a regular expression.
2. Query SPEC-001 graph-specific get_property_graph for the name if required for preflight and status; an absent graph is valid, but metadata permission/lookup errors fail closed. Optionally detect actual table/view name collision through supported relation APIs; if uncertain, let native graph DDL fail. Never call adapter.drop_relation on a collision, and never delete or replace a colliding table. Restrict inputs to target's intended graph name; no rename tricks.
3. Run validated pre-hooks, then execute compiled DDL via main statement. The package emits no preliminary DROP. Avoid duplicate rendering and never invoke SPEC-001 public mutation operations during compile.
4. Query graph-specific metadata after successful DDL; verify exact identity and expected graph existence. More thorough semantic schema comparison is a separately tested enhancement; state must not be labeled reconciled from existence alone. On error propagate failure.
5. Run post-hooks. Produce dbt run-results success only when operation and required verification succeed.
6. Return an **explicit empty relations list** only if C1 feasibility gate proves this satisfies both engines' materialization contract. No api.Relation.create(type='table') for the actual graph, no fake catalog rows, and no generic relation cache manipulation.

Do not write a graph during parsing, compile, docs generate or show. Validate this with actual BigQuery metadata/job observations. Even if dbt passes execute=true during compile, mutation is restricted to materialization execution and supported command context.

### 6.3 Lifecycle matrix

| Existing state | Expected action |
|---|---|
| No graph | Create graph (via CREATE OR REPLACE). |
| Graph exists | Re-execute desired CREATE OR REPLACE; no graph drop first. |
| Real table/view with graph name | Fail safely; preserve table/view and its data. |
| Invalid desired graph | Fail before submission if structurally invalid; otherwise warehouse rejects. Do not claim old graph retained without verifying actual state. |
| Missing/broken input | Fail graph build or upstream build; downstream must skip according to selected graph dependencies. |
| Graph was deleted externally | Explicit rebuild recreates it; do not trust relation cache. |
| Graph definition removed from project | No automatic drop. User calls confirmed SPEC-001 drop operation or an explicit deployment process. |
| Alias/name moves | New graph at new name; old graph remains until confirmed cleanup. |
| Concurrent deployment to same graph | Not coordinated automatically; serialize by graph/environment in orchestrator. No lock or transaction claim. |
| Error after DDL (metadata/post-hook) | Failed run; graph may exist or reflect new definition. Inspect and explicitly retry. |

Graph definitions are logical metadata; repeated valid creation is operationally simple but is not a substitute for explicit migration for destructive upstream schema changes. BigQuery does not guarantee atomic update of multiple input tables and the graph as one dbt transaction. Preserve underlying tables, design compatible additive migrations or a versioned cutover for breaking changes, and verify exact behavior when a query encounters an invalid graph. No destructive reverse operation inferred from partial success.

## 7. C2 fallback: real manifest table, not fake relation

Only implement after a documented C1 failure demonstrating why the relational invariant is necessary. Expose a distinct opt-in custom materialization:

```yaml
# models/graphs/properties.yml excerpt
version: 2
models:
  - name: people_graph_manifest
    config:
      materialized: property_graph_manifest
      meta:
        dbt_bigquery_graph:
          definition:
            version: 1
            nodes:
              - alias: Person
                relation: {kind: ref, name: people}
                key: [id]
                label: Person
                properties: [id, name]
            edges: []
```

`models/graphs/people_graph_manifest.sql`:

```jinja
-- depends_on: {{ ref('people') }}

select
  cast(null as string) as graph_database,
  cast(null as string) as graph_schema,
  cast(null as string) as graph_identifier,
  cast(null as string) as definition_json
where false
```

Model SQL above is only a declared relational schema shape; materialization must build an actual one-row table instead of using those zero rows as a successful result. The model's real relation is `people_graph_manifest`; the actual property graph is `people_graph_manifest__graph`. These names are distinct by construction (BigQuery disallows a graph and table sharing the same name). Inputs may also be exposed via vars in the SQL/config as supported; use resolved definition at execution, never parse arbitrary compiled SELECT output.

### 7.1 Fallback manifest semantics

- Read mapping from `config.get('meta')` using the tested engine context. Use SPEC-001 prepare_graph(definition, graph_target=graph_manifest_model_name(this)); validate no conflicting graph name.
- Build/update the graph with shared DDL renderer and verify catalog existence. Then materialize exactly one actual row with graph identity and canonical desired definition serialized with tojson. The manifest is a *deployment record*, not authoritative graph metadata. Preserve JSON as a STRING using safe literal encoding (e.g., a tested BigQuery string-literal helper); no raw interpolation of JSON into SQL. Keep graph catalog as source of truth. Avoid storing sensitive properties' values, credentials, or unrelated metadata.
- Use existing BigQuery table-relation/materialization conventions for the companion table; return only its real table Relation from the materialization. Do not insert a property graph into cache. Collision protection applies independently to manifest and graph: do not repurpose arbitrary pre-existing tables; require explicit ownership evidence (known manifest schema and graph identity in existing row, or a reserved fresh deployment namespace). Never delete a colliding graph/table to make the pair fit.
- Graph verified but manifest write fails: dbt records failure; old manifest may exist. Downstream build should not proceed. Explicit retry repairs manifest; no assumption of rollback. Manifest exists but graph missing/drifted: explicit build reconciles expected graph; a read-only status/validation compares actual metadata to desired/manifest evidence (existence and identity minimum, semantic comparison optional).
- No generic drop of manifest implies graph drop; separate explicit teardown operation using SPEC-001 confirmed drop and confirmed manifest cleanup. If both require cleanup, graph then manifest, and verify each. No automatic cleanup from dbt deleting a table or graph model.
- Report extra table and its naming/retention/access controls. No implicit switching between C1 and C2. A migration must explicitly choose a new graph name and account for old graph cleanup.
- Fallback disables static analysis only if actually necessary (test declared SELECT schema shape against physical output). Any meta-config definition changes require explicit graph selection; do not assume state:modified detects them.

Consumer uses the distinct helper:

```jinja
select *
from {{ dbt_bigquery_graph.graph_table_sql(
    dbt_bigquery_graph.graph_manifest_model_name(ref('people_graph_manifest')),
    'MATCH (a:Person) RETURN a.id AS id'
) }}
```

The graph-only model and companion model remain mutually exclusive representations for one managed graph target. C2 is not a workaround for driver inability to execute BigQuery DDL.

## 8. Testing plan

Reuse SPEC-001's version matrix, direct warehouse controls, package initialization, local-package test harness, coding and documentation standards. The materialization suite must add tests that are impossible to establish by macro unit tests alone: actual dbt DAG construction, execution, cache semantics and lifecycle.

### 8.1 Repository additions

```text
macros/
  materializations/
    property_graph.sql
    property_graph_manifest.sql   # conditional, only after decision gate
    property_graph_model_sql.sql
    graph_model_name.sql
    graph_manifest_model_name.sql # conditional
    graph_dependency_comments.sql
    validate_graph_model_config.sql
  properties.yml
integration_tests/
  macros/tests/materializations/
    test_property_graph_model_sql.sql
    test_graph_model_name.sql
    test_graph_dependency_comments.sql
    test_graph_manifest_model_name.sql # conditional
  macros/tests/test_macros.sql
  models/
    graph_inputs/
    graphs/
      people_graph.sql
    graph_consumers/
      person_connections.sql
  tests/
    graph_integrity.sql
  scripts/
    run_graph_materialization_tests.sh
```

Follow actual integration_tests/data seed-path configuration and mirror macro tree per [integration conventions](../../integration_tests/CLAUDE.md). Keep SPEC-001 operation integration selectors independent from custom materialization fixtures so an unsupported C path does not invalidate tested B support.

Public helper dispatcher names and documented args match signatures. Where a materialization itself is selected by a dbt materialization block, define adapter='bigquery', with a clear unsupported-adapter error if needed, not a second adapter namespace. Add test suites to existing test_macros(). Test macros with dbt-unittest, or equivalent supported native assertions where noted in SPEC-001; use subprocesses for expected failures.

### 8.2 Unit and compile tests

| ID | Case | Assertion |
|---|---|---|
| C-U01 | Model helper uses this | Same graph renderer as SPEC-001 and exact resolved FQN including aliased model, custom schema and project; no I/O. |
| C-U02 | Model definition input | Inline mapping, var mapping, serialized YAML/JSON normalize equivalently. Model override permits omitted graph; contradictory supplied names fail. |
| C-U03 | Graph model name helper | Returns JSON-native name map; no fake relation type or get_relation call. |
| C-U04 | Dependency comments | Deterministic ref/source comment text including package/version when supported; literal relations no ref. Missing/invalid descriptors fail. |
| C-U05 | Config guards | Incompatible table-specific settings rejected; legal config accepted. Compile/docs/show do not write. |
| C-U06 | Manifest naming (C2) | Deterministic suffix, distinct from real table, no truncation, collision rejected; canonical JSON round trip. |
| C-U07 | Return contract experiment | Record actual behavior of empty relation list and correct C2 real-table list for pinned engines. Pure mock is insufficient; verify in C-I02/C-I07. |

A dbt parse test must inspect manifest nodes, unique IDs, materialized configuration, dependencies, aliased database/schema and the graph-consuming model's edge. A compile test inspects compiled DDL/query when supported and proves no property graph DDL was sent. `dbt compile` may run read-only introspection, so use actual object/job evidence rather than assuming no queries.

### 8.3 Live fixtures and end-to-end assertions

Use the same `people` and `follows` seeds from SPEC-001. Keep explicit unique/not-null tests and relationship tests on them. Use a fresh schema, not a pre-existing graph from B. Run:

```bash
dbt deps
dbt parse
dbt build --select +people_graph+
```

Expected: upstream fixtures and required tests complete, actual graph object appears in PROPERTY_GRAPHS (not TABLES), downstream model contains exactly (1,2) and (2,3), graph integrity test passes, ordinary descendant table builds. Assert actual run results/manifest, catalog and query results. Test each engine independently with isolated target/log/artifact directories. Preserve artifacts for failed reproduction without secrets.

Example singular data test returns failing rows (zero required for success):

```jinja
-- depends_on: {{ ref('people_graph') }}

with actual as (
  select source_id, destination_id
  from {{ dbt_bigquery_graph.graph_table_sql(
      dbt_bigquery_graph.graph_model_name(ref('people_graph')),
      'MATCH (a:Person)-[:Follows]->(b:Person)
       RETURN a.id AS source_id, b.id AS destination_id'
  ) }}
), expected as (
  select 1 as source_id, 2 as destination_id union all
  select 2 as source_id, 3 as destination_id
), actual_counts as (
  select source_id, destination_id, count(*) as n
  from actual group by source_id, destination_id
), expected_counts as (
  select source_id, destination_id, count(*) as n
  from expected group by source_id, destination_id
)
select
  coalesce(a.source_id, e.source_id) as source_id,
  coalesce(a.destination_id, e.destination_id) as destination_id
from actual_counts a
full outer join expected_counts e using (source_id, destination_id)
where coalesce(a.n, 0) != coalesce(e.n, 0)
```

The fixture keys are tested non-null separately. The count comparison catches unexpected, missing and duplicated edges. It is a test of the represented graph data, not a proof of real-world data provenance.

| ID | Live test | Evidence / acceptance |
|---|---|---|
| C-I01 | Parse/compile/docs no graph writes | Manifest dependencies exact; graph absent before/after compile; no graph DDL in history. Materialization selection supported. |
| C-I02 | Clean build C1 | New graph in PROPERTY_GRAPHS; no real table/view at graph name; dbt success, exact query results and data tests; observed empty return/cache behavior. |
| C-I03 | Dependency ordering and tests | Clean build with multiple parents and ref/source; actual run-results order and status. Inject invalid seed/model/test and require dependent graph/consumer skips as appropriate. |
| C-I04 | Rebuild and full-refresh | Repeat build, graph definition changed, then --full-refresh; metadata and graph data reflect desired properties; input rows preserved. |
| C-I05 | Collision protection | Pre-create unrelated table/view at intended graph name; build fails, table/view untouched. Inject invalid DDL/graph input; no false success. |
| C-I06 | Reconciliation / missing graph | Manually drop owned fixture graph; explicit rebuild restores; no stale cached table or graph. Renamed graph creates new name without automatic delete. |
| C-I07 | Downstream ref and cache | ref graph resolves actual name; no adapter attempt to read graph as ordinary columns/table or unsupported cache type, or documented gated failure. Consumer exact results. |
| C-I08 | Static analysis matrix (v2) | baseline, strict, and isolated off attempts on graph model + consumer; record stage and exact error. Confirm no global disabling and actual descendant impact. |
| C-I09 | Config/hook behavior | Valid pre/post hooks run only in materialization; invalid graph config fails before writes; post-hook failure recorded and actual graph state inspectable. |
| C-I10 | Targets, packages, sources | Independent target datasets, custom generate_schema_name/alias, input source and package-qualified refs, verified fully qualified graph and input names. |
| C-I11 | Selection and state | Parent/child-only, + ancestors/descendants, tag/path selection, state:modified on model body vs external var/meta change, state/defer scenario as exploratory. Report exact selected resources, don't infer supported graph discovery. |
| C-I12 | Catalog and docs | dbt docs generate behaves safely, never mutates graph, and missing graph catalog fields are explicit limitations. If docs hard-fails, report reproducible blocker and decide whether acceptable. |
| C-I13 | Broken schema / retry | Remove required column in an isolated test, graph use/build fails visibly; repair schema/definition and retry. No claims of automatic rollback. |
| C-I14 | External delete / cleanup | Confirmed graph drop through SPEC-001, source tables remain; missing graph and consumer failure detected. Cleanup only owned fixtures. |
| C-I15 | Manifest fallback (conditional) | Actual one-row table and distinct graph; valid cache entry for manifest only, stored definition parses, downstream exact query results, no graph sharing physical table name. |
| C-I16 | Partial failures (C2) | Force graph DDL failure then manifest-write failure independently, assert unsuccessful run/no downstream execution, actual object states and recoverability on explicit retry. |

Also test dbt v2 strict SQL analysis on an ordinary downstream SQL model after disabling graph-model analysis; record whether analysis is still disabled/inherited. A successful run in off mode alone is not strict compatibility. Test docs/catalog and state functions separately from graph data correctness; label these features as verified, limited, blocked or unsupported.

### 8.4 Test execution and release criteria

- Existing `make run-unit-tests`, `make run-integration-tests`, and v2/Fusion-specific targets should execute added suites through uv/nox and explicit selectors. Adapt the copied Postgres/DuckDB template harness as specified in SPEC-001. Keep B and C result statuses separate.
- Real BigQuery integration is mandatory for each engine claimed supported. Do not satisfy C-I tests with mock BigQuery SQL or just compilation. A blocked integration job (edition/IAM/network) is not a pass.
- Use per-run datasets, workload identity auth on trusted CI, no credential-bearing fork workflows, minimal privileges, TTL/timeouts and guarded cleanup per SPEC-001.
- Capture engine/driver versions, materialization SQL, manifest/run_results artifacts, metadata snapshots and graph result assertions; separate metadata/DDL from production data and redact credentials. Assert source preservation after destructive graph-only tests.
- Required C1 gates per supported lane: C-I01–07, C-I09–10, C-I13–14; C-I08 mandatory for v2; document limitations/capability boundaries discovered in C-I11–12 before release. Any claim of working catalog, state or defer behavior needs positive tests for that claim.
- C2 gates: analogous common cases using real manifest object plus C-I15–16 and explicit checks against both graph/table name collisions. Do not release C2 unless it improves the failing C1 behavior and meets its own invariants.

## 9. Incremental development milestones and decision records

| Stage | Scope | Exit criterion |
|---|---|---|
| C0 | Reuse SPEC-001 B0–B2; test tiny static SQL model, statement main, empty relations list, graph-specific metadata | Create graph through materialization on pinned v1 and v2 candidates; record each stage/failure. |
| C1 | Explicit ref-backed graph body, consumer and initial tests; no YAML abstraction yet | C-I01–03/C-I07 succeed, or produce exact engine blocking behavior. Decide direct variant per engine. |
| C2 | Structured definition model helper using SPEC-001, explicit dependency contract, config/errors, docs | C-U01–05 and C-I04–06/C-I09–10 pass; no separate graph schema/compiler. |
| C3 | v2 analysis and ecosystem probes, state/docs and migration scenarios | C-I08/C-I11–14 recorded, supported capability matrix published. No false native graph support claims. |
| C4 (conditional) | Manifest fallback prototype and recovery tests | C2 fallback solves demonstrated C1 blocker; C-I15–16 and common gates pass. If not, reject it. |
| C5 | Release preparation | Verified Quickstart, integration results and limitations, no silent switches; update README/harness docs. |

Use separate commits/tasks for the spikes, reusable helpers, lifecycle safeguards, live integration and documentation. Make tests red for missing features before implementing them where practical.

### Acceptance policy by engine

| Observed evidence | Decision |
|---|---|
| C1 graph-only + downstream ref + safe lifecycle pass | Offer property_graph on this engine, with verified feature limits. |
| C1 fails only because of parser/static analysis | Try model-scoped off; if safe and acceptable, document downstream cost; otherwise investigate upstream parser enhancement or C2. |
| C1 fails on relation metadata/cache but C2 meets required gates | Offer explicit property_graph_manifest alternative, never silently alias it to property_graph. |
| Driver cannot execute GQL/DDL | C2 cannot fix transport. Keep SPEC-001 pure tools or verified v1 route; report reproducible upstream issue. |
| Both C1/C2 fail safe lifecycle or dependency scheduling | Ship macro-only B; do not create fake native support. |

## 10. Definition of done

- [ ] A graph can be declared in a model with the SPEC-001 structured schema; no user-written custom macro required.
- [ ] Explicit ref/source dependencies are represented in the actual dbt manifest, including package/alias behaviors covered by support claims.
- [ ] A clean dependency-aware build creates a graph and exact downstream GQL result, including graph-specific tests.
- [ ] Rebuild, full refresh, source failure, graph-name collision, external deletion, name change, partial failure, and teardown have tested non-destructive semantics.
- [ ] Parse/compile/docs/show emit no property graph writes; no fake cached graph relation.
- [ ] Public helper args, return types and JSON/YAML pathways documented and unit-tested; actual BigQuery behavior tested end to end.
- [ ] C1 or explicit C2 decision made independently for each claimed engine based on actual integration artifacts.
- [ ] README explicitly distinguishes a graph model node from a native graph relation; state/defer/catalog limitations transparent.
- [ ] Test harness commands and CI report independent macro and materialization results.

## 11. Open questions for future upstream contribution

If package limits are consequential, prepare minimal reproductions and discuss extending the existing BigQuery adapter in dbt (v2 monorepo) rather than making a new database adapter. Candidate upstream requirements:

1. Graph-aware object type and metadata discovery from PROPERTY_GRAPHS, with appropriate permissions and location semantics.
2. Relation/name handling appropriate to graph objects (not SELECT * FROM graph), graph-specific lifecycle and cache policy.
3. BigQuery GQL / GRAPH_TABLE static analyzer and schema inference for relational outputs.
4. Artifact/catalog/state semantics that distinguish physical graph definition, source relations, and graph query outputs.
5. Regression tests for graph SQL and model scheduling.

The package is a way to collect evidence for these requirements, not proof that all should be implemented. A reliable B or C2 workflow might remove the need for upstream changes.

## 12. Related documentation

- [SPEC-001](001-macro-package.md): shared macro APIs, definition and test infrastructure.
- [dbt macro argument properties](https://docs.getdbt.com/reference/resource-properties/arguments?version=2)
- [dbt tojson](https://docs.getdbt.com/reference/dbt-jinja-functions/tojson?version=2) and [toyaml](https://docs.getdbt.com/reference/dbt-jinja-functions/toyaml?version=2)
- [BigQuery Graph overview](https://docs.cloud.google.com/bigquery/docs/graph-overview)
- [BigQuery CREATE/DROP PROPERTY GRAPH](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/graph-schema-statements)
- [BigQuery GRAPH_TABLE](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/graph-sql-queries)
- [Dataform property graph integration](https://docs.cloud.google.com/dataform/docs/create-property-graphs) as a design reference for native dependency-aware graph definitions, not a dependency.
