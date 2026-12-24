# SPEC-001: BigQuery Graph macro package

- Status: Proposed; implementation and compatibility evidence pending
- Package: `dbt_bigquery_graph`
- Repository: [yu-iskw/dbt-bigquery-graph](https://github.com/yu-iskw/dbt-bigquery-graph)
- Scope: Approach B (macro-only integration); prerequisite for [SPEC-002](002-property-graph-materialization.md)
- Baseline: repository initial commit `7a33cfdfc0a9cebc215b0a3d2c87129ac860a3b3`
- Last updated: 2026-12-24

## 1. Objective and scope

Enable users to define, create, replace, inspect, delete, and query BigQuery property graphs through standard dbt macros without writing their own graph-specific macros, installing a custom adapter, or modifying dbt itself. Users who need fine-grained control must also be able to compose the low-level primitives independently.

A BigQuery property graph is a logical schema over existing BigQuery tables and views, not a copy of their rows. dbt remains responsible for building those tables and views. This spec does not introduce a new dbt relation type, automatically manage graph DAG nodes, or guarantee that dbt recognizes property graphs in its ordinary relation cache. Running an operation is not equivalent to building a model. SPEC-002 addresses DAG integration.

### Goals

- Use the existing BigQuery connection in dbt Core v1 and dbt v2.
- Separate pure, fundamental SQL-generation and structural-validation macros from warehouse execution and user-facing convenience macros.
- Accept native Jinja mappings/lists, YAML and JSON content, dbt variables, and CLI arguments; use a shared versioned definition format.
- Return structured Jinja values for composition and optional JSON/YAML strings at boundaries.
- Document public macro arguments; perform actual runtime input validation independently of dbt's optional argument-documentation validation.
- Supply reproducible macro unit tests, real BigQuery integration tests, and compatibility gates.
- Fail safely, preserve dbt's environment-specific relation naming, and avoid automatic destructive changes.

### Non-goals for the first release

- An independent Python or Rust adapter, first-class property graph relation support, full GQL parsing or inference, graph visualization, infrastructure provisioning, arbitrary file-system access from Jinja, automatic graph synchronization for every dbt invocation, and a general graph database abstraction.
- Full coverage of every BigQuery graph syntax form. Repeated labels, property expressions/aliases, and alternate endpoint keys are extensions only after the initial subset is verified. Unsupported structured options must produce errors, not silently lose semantics.
- Automated semantic graph schema diff, garbage collection, auto-migration of incompatible upstream schemas, and automatic deletion of graphs removed from a definition registry.

## 2. Verified foundation and unresolved capabilities

| Capability | Evidence | Implementation consequence |
|---|---|---|
| Graph creation and deletion | [BigQuery GQL schema statements](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/graph-schema-statements) | Generate native DDL. No new connection protocol. |
| Graph querying as relational output | [Graphs within SQL](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/graph-sql-queries) | Generate a `GRAPH_TABLE` FROM item; graph output may feed usual dbt SQL. |
| Graph catalog | [PROPERTY_GRAPHS](https://docs.cloud.google.com/bigquery/docs/information-schema-property-graphs) | Query graph-specific metadata instead of table-oriented get_relation. |
| Macro arguments and CLI invocation | [arguments](https://docs.getdbt.com/reference/resource-properties/arguments?version=2), [run-operation](https://docs.getdbt.com/reference/commands/run-operation) | Support native structured args; documentation is not runtime schema validation. |
| Serialization | [return](https://docs.getdbt.com/reference/dbt-jinja-functions/return), [fromjson](https://docs.getdbt.com/reference/dbt-jinja-functions/fromjson), [fromyaml](https://docs.getdbt.com/reference/dbt-jinja-functions/fromyaml), [tojson](https://docs.getdbt.com/reference/dbt-jinja-functions/tojson?version=2), [toyaml](https://docs.getdbt.com/reference/dbt-jinja-functions/toyaml?version=2) | Return native values internally; serialize explicitly. These are dbt Jinja context functions, not file readers. |
| v2 architecture | [Contribute a dbt v2 adapter](https://docs.getdbt.com/guides/adapter-creation-v2?step=1&version=2) | Prefer a package; v2 adapters are built into the engine. |
| Side effects during compile | [execute](https://docs.getdbt.com/reference/dbt-jinja-functions/execute), [run_query](https://docs.getdbt.com/reference/dbt-jinja-functions/run_query) | An execute guard alone is not sufficient; enforce command context for writes. |

The v1 BigQuery adapter source [implements table/routine discovery](https://github.com/dbt-labs/dbt-adapters/blob/f312a3377d17926ddfccdd15d351fe3a990c3d5a/dbt-bigquery/src/dbt/adapters/bigquery/impl.py). The v2 [BigQuery metadata adapter](https://github.com/dbt-labs/dbt/blob/93b0767d112dbc20be8f7c38b6f90dd3d1431969/crates/dbt-adapter/src/metadata/bigquery/mod.rs) likewise does not establish graph discovery. This is evidence against assuming native graph lifecycle support, not proof that arbitrary GQL cannot execute.

Two community precedents use dbt graph operations: [KAYAC lineage graph](https://techblog.kayac.com/dbt-bigquery-lineage-sync) and [LUUP GraphRAG](https://zenn.dev/luup_developers/articles/data-arbon-20261206). Neither is a substitute for compatibility tests in this package.

**Hard prerequisite:** provision an authorized test dataset in a graph-capable BigQuery project/reservation and region. Google's [BigQuery release notes](https://docs.cloud.google.com/bigquery/docs/release-notes) describe Enterprise/Enterprise Plus requirements for core graph processing and the transitional exception for existing allowlisted Standard/on-demand users through April 26, 2027. Check actual entitlement, query job location, permissions and billing before testing. Database service constraints and dbt limitations must be reported separately.

## 3. Layered design

```mermaid
flowchart TD
    A[Native mapping / CLI args / vars / YAML or JSON text] --> U[Utility: parse, resolve, normalize]
    R[dbt ref and source or explicit relation names] --> U
    U --> V[Fundamental: validate resolved schema]
    V --> S[Fundamental: render SQL]
    S --> E[Fundamental: controlled execute / read metadata]
    E --> B[Existing BigQuery adapter]
    B --> Q[BigQuery property graph and source relations]
    E --> O[Utility: result envelope / serialization]
    S --> C[Custom materialization in SPEC-002]
```

Three concerns remain separate:

1. **Pure primitives:** deterministic native values and SQL text; no warehouse calls.
2. **Fundamental I/O:** single-purpose graph execution and catalog access; no orchestration or file parsing.
3. **Utilities:** convenience APIs operating on definitions, arguments, registries, and output formats. Compose the primitives, rather than reimplementing their SQL.

All public names belong to `dbt_bigquery_graph`. Keep signatures stable within a major package version. Dispatched public macro families use a literal `adapter.dispatch('macro_name', 'dbt_bigquery_graph')`, a BigQuery implementation and a default implementation that fails clearly for unsupported adapters where appropriate. Pure format handling can use one shared implementation. See [macro conventions](../../macros/CLAUDE.md).

## 4. Versioned definition contract

### 4.1 User-facing definition (v1)

Example file `graphs/people.yaml` in a consuming project. This is package-specific data, not a dbt resource file:

```yaml
version: 1
graph:
  identifier: people_graph
nodes:
  - alias: Person
    relation:
      kind: ref
      name: people
    key: [id]
    label: Person
    properties: [id, name]
edges:
  - alias: Follows
    relation:
      kind: ref
      name: follows
    key: [edge_id]
    source:
      node: Person
      columns: [source_id]
      references: [id]
    destination:
      node: Person
      columns: [destination_id]
      references: [id]
    label: Follows
    properties: []
```

A smaller, node-only JSON example demonstrates that the same schema accepts JSON without a separate implementation:

```json
{
  "version": 1,
  "graph": {"identifier": "people_graph"},
  "nodes": [
    {
      "alias": "Person",
      "relation": {"kind": "ref", "name": "people"},
      "key": ["id"],
      "label": "Person",
      "properties": ["id", "name"]
    }
  ],
  "edges": []
}
```

Edges are optional; the example above intentionally defines a smaller graph.

### 4.2 Fields and validation

| Path | Type | Rules |
|---|---|---|
| version | integer | Required; exactly 1 (not boolean or string). |
| graph | mapping | Required in operations. Identifier required; database and schema optional and default independently to target project/dataset. |
| nodes | list of mappings | Required; nonempty. |
| edges | list of mappings | Optional; default empty list. |
| alias | string | Required, unique ignoring case across the package's node and edge aliases. Conservative identifier rules below. |
| relation | mapping | Required; tagged union below. |
| key | list of strings | Required, nonempty, no duplicates, ordered; cap at current BigQuery limit of 16 columns. |
| label | string | Required; one explicit label per element for v1. |
| properties | list of strings | Required, explicit allowed columns. Empty list means NO PROPERTIES, not all columns. No expressions or raw SQL. |
| source/destination | mapping | Required for edges only; node is a declared node alias; columns and references are nonempty ordered lists of equal length. For v1, references must equal the referenced node's key in order. |

Reject unknown keys, non-mappings, non-list collections where lists are required, nulls where required, duplicate keys in the **resolved collection** (YAML parser duplicate mapping key behavior is separately tested), empty identifiers, unsupported versions, dangling aliases, and duplicate local property/column names case-insensitively. Use field-path diagnostics such as `edges[0].destination.references`. No unsafe default of all properties. For elements sharing a label, require the same explicit set of property names; consistency of property value types is a warehouse check. Structural validation cannot prove warehouse data types, uniqueness, or referential integrity; BigQuery validation and data tests handle these.

Relation discriminators:

```yaml
# ref to a model or seed in current project:
{kind: ref, name: people}
# ref to package (optional version only when supported by selected engines):
{kind: ref, package: shared_models, name: people, version: 2}
# declared dbt source:
{kind: source, source_name: raw, table_name: people}
# literal relation (read from pre-created table or view):
{kind: relation, database: example-project, schema: analytics, identifier: people}
```

Reject extra or missing discriminator fields. A literal relation requires all three components and is never modified. For operations, users must have built any referenced dbt models/seeds beforehand. Resolve logical refs/sources through dbt, not by guessing schema, aliases, custom database names or quoting. Ref version support is a compatibility-gated extension; do not fall back from a versioned ref to an unversioned ref.

### 4.3 Resolved canonical representation

After parsing and structural validation, resolution converts each relation descriptor to a JSON-serializable mapping:

```json
{
  "version": 1,
  "graph": {"database": "example-project", "schema": "analytics_dev", "identifier": "people_graph"},
  "nodes": [
    {
      "alias": "Person",
      "relation": {"database": "example-project", "schema": "analytics_dev", "identifier": "people"},
      "key": ["id"],
      "label": "Person",
      "properties": ["id", "name"]
    }
  ],
  "edges": []
}
```

A graph name and a relation name use the same three-component data shape but have different lifecycle semantics. Never cache a graph as a dbt table or pass its identifier to table-specific adapter APIs.

When a complete graph_target is passed (for a graph model), an omitted graph or a partial graph name is allowed only if all supplied fields agree with graph_target. For standalone operations graph.identifier remains mandatory. The resolved definition is the input of the fundamental renderer. Preserve the order of nodes, edges, keys, endpoints and properties; deterministic emission for the same normalized input is required. Define fixed field order for the normalized mapping. Do not treat serialized map ordering as semantic equality. Preserve user input unchanged; return newly constructed objects. Use `relation_name(relation)` for extracting the actual database/schema/identifier from a dbt Relation when writing a custom macro.

### 4.4 Quoting, safety and constraints

- v1 intentionally supports a conservative ASCII identifier subset: project components contain letters/digits/hyphens/underscores (nonempty, no path separators); dataset, table, graph, alias, column and label names match `[A-Za-z_][A-Za-z0-9_]*`. Respect warehouse identifier length limits; do not silently truncate. Hyphenated project IDs must work. Broader valid BigQuery names may be added with tests.
- Quote each SQL identifier in the correct BigQuery syntax; for a complete name use a backticked fully-qualified path, and individual names in element definitions use backticks. Identifier handling must validate components before quoting, not concatenate user-supplied raw SQL. Verify the exact renderer with live graph DDL, including aliases and label quoting.
- Enforce a graph location compatible with its node/edge relations and query execution location; warehouse permission/location failures propagate as failures. Initial package integration covers one dataset plus same-location cross-dataset inputs only if verified.
- Never build SQL literals by interpolating unchecked strings. Metadata filters use validated identifier names and correctly escaped string literals. Avoid unknown labels/properties exposed by implicit defaults.
- Initially support standard tables and logical views; explicitly document and test additional BigQuery-supported source types before advertising them. Ephemeral nodes/edges are unsupported physical inputs; reject when identifiable and otherwise let warehouse validation fail. Never infer physical tables by constructing names from an ephemeral ref.
- BigQuery accepts keys and graph definitions without enforcing all data integrity constraints. Users must test uniqueness, non-null keys and endpoint integrity.

## 5. Fundamental public macro API

These macros are deliberately granular. They accept resolved structures, not file paths or YAML strings. All listed signatures are proposed API contracts, not existing implementations. Type names are documentation types compatible with dbt macro properties.

### 5.1 Pure primitives (no database I/O)

| Macro signature | Return | Contract |
|---|---|---|
| `relation_name(relation)` | dict | Read actual database/schema/identifier from a dbt Relation or validate a resolved name mapping. No catalog lookup. |
| `quote_name(name)` | string | Fully-qualified validated BigQuery object path. |
| `validate_resolved_graph(definition)` | dict | Validate canonical resolved structure, return normalized copy, or compiler error. |
| `node_table_sql(node)` | string | Single validated node declaration. |
| `edge_table_sql(edge, nodes)` | string | Single validated edge declaration; validate endpoint aliases/key order against nodes. |
| `create_property_graph_sql(definition, mode='create')` | string | Single DDL statement, fully qualified. Modes: create, replace, if_not_exists. Reject others. No side effects. |
| `drop_property_graph_sql(graph, if_exists=false)` | string | Single native DROP statement; no side effects. |
| `property_graph_metadata_sql(dataset, identifier=none)` | string | Dataset-qualified INFORMATION_SCHEMA query; optional exact name filter; order by name. |
| `graph_table_sql(graph, gql)` | string | `GRAPH_TABLE(qualified_graph <trusted GQL body>)` FROM item. Does not execute; gql is expressly trusted developer-supplied syntax, not arbitrary end-user input. |

Use native dict/list returns via `{% do return(value) %}` or `{{ return(value) }}` as appropriate. Renderers return trimmed SQL strings without a terminal semicolon; do not concatenate distinct statements. Reject unsupported SQL mode before generation.

Illustrative output for the full example:

```sql
CREATE OR REPLACE PROPERTY GRAPH `example-project.analytics_dev.people_graph`
NODE TABLES (
  `example-project.analytics_dev.people` AS `Person`
    KEY (`id`)
    LABEL `Person` PROPERTIES (`id`, `name`)
)
EDGE TABLES (
  `example-project.analytics_dev.follows` AS `Follows`
    KEY (`edge_id`)
    SOURCE KEY (`source_id`) REFERENCES `Person` (`id`)
    DESTINATION KEY (`destination_id`) REFERENCES `Person` (`id`)
    LABEL `Follows` NO PROPERTIES
)
```

Exact keyword/quoting combinations are subject to BigQuery integration acceptance. Node-only graphs omit the EDGE TABLES clause entirely. `replace` and `if_not_exists` are mutually exclusive DDL modes.

### 5.2 Fundamental warehouse I/O

| Macro signature | Return | Contract |
|---|---|---|
| `create_property_graph(definition, mode='create')` | dict | Execute one create DDL using renderer and existing BigQuery adapter; return execution envelope. |
| `drop_property_graph(graph, if_exists=false, confirm=false)` | dict | Require explicit confirmation before executing renderer. Never drop tables. |
| `list_property_graphs(dataset)` | dict | Retrieve dataset-scoped graph records; status and items list. Deterministic ordering. |
| `get_property_graph(graph)` | dict | Retrieve exact graph; status and item (null only for absent graph after a successful lookup). |
| `property_graph_exists(graph)` | dict | Return status and exists (bool after successful lookup; null when not executed). |

`dataset` is a validated mapping of database/schema. Query the documented columns `property_graph_catalog`, `property_graph_schema`, `property_graph_name`, `property_graph_metadata_json`, and `ddl` from the dataset's PROPERTY_GRAPHS view. Use the selected adapter's supported query/statement API; verify v2 ADBC behavior and metadata permissions in M0-M1. For a catalog row, parse metadata JSON into native structures, preserve the original DDL and graph name, fail on malformed metadata, and tolerate unknown metadata fields. Do not promise a vendor-metadata schema independent of BigQuery. An authorized successful zero-row lookup means absent; 403, location and query failures must never be converted into absence.

Return envelopes (all JSON/YAML-serializable primitives):

```json
{"status":"executed","operation":"create","mode":"replace",
 "graph":{"database":"example-project","schema":"analytics_dev","identifier":"people_graph"}}
```

```json
{"status":"ok","item":{"graph":{"database":"example-project","schema":"analytics_dev","identifier":"people_graph"},
 "ddl":"CREATE PROPERTY GRAPH ...","metadata":{}}}
```

For absent: `{"status":"ok","item":null}`. For list: `{"status":"ok","items":[]}` when empty. For parse/no execution: `{"status":"not_executed","item":null}`, or the analogous items/exists field with null; writes return a `not_executed` envelope in parse only. Never conflate parse-time with absent. `executed` means the command completed, not that `IF NOT EXISTS` necessarily created a new object. Do not invent job IDs or affected-row counts. On warehouse/validation failure raise a dbt error and let CLI exit non-zero; no false success envelopes.

Execution boundary:

- Pure rendering/validation is callable during parse and compile (when given concrete inputs). Read-only catalog methods perform no I/O during parse; actual reads are allowed when explicitly invoked during execution, including a deliberate read during compilation.
- Mutating public operations may execute only via an explicit `run-operation` invocation (initial release); `execute` false yields no write, and an execute-mode call from compile, docs, show, or model rendering fails before submitting SQL. Detect the actual command via documented flags; test the exact command spelling/availability in both engines and fail closed when unknown. Do not rely on `execute` alone.
- No auto-run hook or write-on-import. SPEC-002 invokes the pure renderer from a materialization statement block, so it need not bypass this public-operation guard.
- The package does not open transactions around DDL, delete source relations or retry ambiguous failures blindly.

## 6. User-facing utility macros

Provide a convenient API that requires no user-written wrapper macro:

| Macro signature | Return | Responsibility |
|---|---|---|
| `parse_graph_definition(definition, format='native')` | dict | Accept native mapping, JSON text, or YAML text according to explicit format; fail on malformed/unsupported input. |
| `resolve_graph_definition(definition, graph_target=none)` | dict | Native definition to canonical resolved structure using ref/source or explicit paths; graph_target is an optional complete name override used by SPEC-002, rejecting contradictory supplied names. |
| `prepare_graph(definition, format='native', graph_target=none)` | dict | Parse, structurally validate, resolve, validate canonical schema. No catalog query/DDL. |
| `render_graph(definition, format='native', mode='create', graph_target=none)` | string | Prepare then generate DDL. No I/O. |
| `deploy_graph(definition, format='native', mode='create', output='native')` | dict or string | Prepare, execute explicitly, then return execution envelope in requested format. No implicit replace. |
| `describe_graph(graph, output='native')` | dict or string | Get metadata and serialize an envelope. |
| `serialize_graph_result(value, output='native')` | native value or string | Return unchanged native value or JSON/YAML text; error on unknown output or unsupported input. |
| `deploy_graph_from_var(var_name, mode='create', output='native')` | dict or string | Retrieve one native definition with var, then deploy. Fail if absent. |
| `print_graph_result(value, output='json')` | none | Explicitly emit one serialized result using print/log as documented and tested; never write a file. |
| `graph_operation(definition=none, format='native', mode='create', dry_run=false, output='json', var_name=none)` | dict or string | CLI-oriented entrypoint; exactly one of definition or var_name is required (var_name implies native format); dry_run returns and prints a plan with SQL and target but does not execute DDL; otherwise delegates to deploy and prints result. |

Additional `inspect_graph_operation(graph, output='json')` provides a CLI entrypoint to print metadata; `drop_graph_operation(graph, confirm=false, if_exists=false, output='json')` delegates to guarded drop and prints its result. Unlike general-purpose `run_query`, these operations have one defined graph action.

For dry run, return `{"status":"planned","operation":"create","mode":"replace","graph":{...},"sql":"..."}`. Dry run validates structure/resolution only; no claim of server-side semantic validation. It is not a BigQuery dry-run request.

### 6.1 Structured files, arguments, and project variables

Use the same macro for all input routes. The package must not assume Jinja can read arbitrary paths, nor invent a `read_file` context function. YAML/JSON are serialized data, not executable Jinja; no evaluating nested templates. Files are decoded outside dbt and passed as data.

**Route A — native CLI arguments.** dbt's --args parses a YAML mapping and passes values as macro keyword arguments; JSON is suitable for the same mapping. For an existing top-level definition file, use an external standard YAML/JSON reader to wrap the object under the declared `definition` argument. Example with Python and PyYAML installed in the calling environment:

```bash
ARGS="$(python -c 'import json,sys,yaml; print(json.dumps({"definition":yaml.safe_load(open(sys.argv[1])), "mode":"replace","dry_run":True}))' graphs/people.yaml)"
dbt run-operation dbt_bigquery_graph.graph_operation --args "$ARGS"
```

A JSON definition needs only the standard Python json module. This script is illustrative, not a new runtime package dependency. Use a safe YAML loader; if duplicate keys must be rejected at the raw-file layer, use a strictly configured external loader before wrapping. For large payloads use project vars rather than command-line length; do not pass secrets in CLI arguments. Never shell-eval YAML or JSON. Validate names and target before switching dry_run off.

**Route B — serialized text.** Invoke with `definition: "<complete YAML or JSON string>"`, `format: yaml|json` in --args or pass a string literal/multiline string from Jinja. Use fromyaml/fromjson with an explicit error sentinel then validate mapping shape. Do not serialize and deserialize already-native objects unnecessarily. Both syntax errors and scalars/lists instead of a mapping are validation failures.

**Route C — dbt vars.** Use ordinary dbt configuration (or `--vars` supplied by the caller) to store a mapping. Example excerpt from a root project's dbt_project.yml:

```yaml
vars:
  people_graph_definition:
    version: 1
    graph: {identifier: people_graph}
    nodes:
      - alias: Person
        relation: {kind: ref, name: people}
        key: [id]
        label: Person
        properties: [id, name]
    edges: []
```

```bash
dbt run-operation dbt_bigquery_graph.deploy_graph_from_var \
  --args '{"var_name":"people_graph_definition","mode":"replace","output":"json"}'
```

This utility returns data to Jinja. For explicit CLI output, invoke `dbt run-operation dbt_bigquery_graph.graph_operation --args '{"var_name":"people_graph_definition","mode":"replace","output":"json"}'`. No arbitrary `graphs/*.yaml` discovery, no new dbt YAML resource type, and no custom user macros required. `vars.yml`, where supported by pinned versions, is optional; dbt_project.yml/--vars is the common compatibility baseline.

**Route D — advanced native composition.** Call pure primitives in user macros or SQL models without using the utility layer. A caller can convert a dbt Relation from ref/source using relation_name, or pass the canonical mapping directly. Keep parse-time dependencies explicit when used inside models; operation-time ref does not schedule any other models.

### 6.2 Return values and external consumption

Default return format is native, so callers can access fields and pass lists/dicts to other macros:

```jinja
{% set result = dbt_bigquery_graph.get_property_graph({
    'database': target.project,
    'schema': target.dataset,
    'identifier': 'people_graph'
}) %}
{% if result.status == 'ok' and result.item is not none %}
  {% set json_text = tojson(result.item) %}
  {% set yaml_text = toyaml(result.item) %}
{% endif %}
```

Check target.project/target.dataset fields in the pinned BigQuery profiles. For engines exposing database/schema aliases, normalize the runtime fields in one private helper.

- Native is the stable composition boundary; JSON and YAML are string serialization choices. Use dbt context functions `tojson` and `toyaml`, and test round-trip equality by reparsing, not by comparing whitespace or key ordering.
- CLI macro return values are not a portable stdout protocol. Explicit operation entrypoints print a single tagged payload (e.g. prefix `DBT_BIGQUERY_GRAPH_RESULT:` followed by one JSON line by default; YAML may be multiline). Verify exact logging behavior with v1/v2, including structured log mode; do not claim the full stdout stream is a JSON/YAML file. For YAML, use an unambiguous begin/end marker in explicit output mode. External callers extract the payload and write files themselves. No log scraping dependency inside core macros.
- The envelope contains primitives only. Do not expose agate/Arrow tables or Relations as public structured output; convert warehouse rows to a stable shape at the boundary. Raw metadata/DDL is potentially sensitive: no automatic printing of it, only explicit describe/inspect requests. Logs never contain credentials.

### 6.3 Query graph in a regular dbt model

```sql
{{ config(materialized='table') }}

-- depends_on: {{ ref('people') }}
-- depends_on: {{ ref('follows') }}

select *
from {{ dbt_bigquery_graph.graph_table_sql(
    {'database': target.project, 'schema': target.dataset,
     'identifier': 'people_graph'},
    'MATCH (a:Person)-[:Follows]->(b:Person)
     RETURN a.id AS source_id, b.id AS destination_id'
) }}
```

The two-phase workflow is `dbt seed/build` for the inputs, `dbt run-operation ...graph_operation` to create the graph, then `dbt run --select person_connections`. The comments declare data dependencies, not a graph-creation task; do not present this as a single dependency-complete dbt build. Test v2 baseline/strict/off separately; choose the least permissive working static analysis mode; document downstream effects of off. Direct GQL query fragments are a developer-authored trusted-SQL facility, not a safe parameter substitution API.

## 7. Repository implementation layout

The repository is still the template `dbt_package_template`, with Postgres/DuckDB fixtures. First initialize consistently using the repo's [package initialization checklist](../../.claude/skills/initialize-dbt-package/references/init-package-checklist.md). Proposed names: `dbt_bigquery_graph`, `dbt_bigquery_graph_integration_tests`, `dbt-bigquery-graph`. Keep the local package entry in integration_tests/packages.yml and dbt-unittest dependency. Do not rename unrelated third-party packages.

```text
macros/
  graph/
    relation_name.sql
    quote_name.sql
    validate_resolved_graph.sql
    node_table_sql.sql
    edge_table_sql.sql
    create_property_graph_sql.sql
    drop_property_graph_sql.sql
    property_graph_metadata_sql.sql
    graph_table_sql.sql
    create_property_graph.sql
    drop_property_graph.sql
    list_property_graphs.sql
    get_property_graph.sql
    property_graph_exists.sql
  utilities/
    parse_graph_definition.sql
    resolve_graph_definition.sql
    prepare_graph.sql
    render_graph.sql
    deploy_graph.sql
    describe_graph.sql
    serialize_graph_result.sql
    deploy_graph_from_var.sql
    print_graph_result.sql
    graph_operation.sql
    inspect_graph_operation.sql
    drop_graph_operation.sql
  properties.yml
integration_tests/
  macros/tests/
    graph/            # mirrored test_<macro>.sql files
    utilities/
    test_macros.sql   # existing single unit-test entrypoint
  data/              # existing seed-paths setting
  models/            # query fixture models
  tests/             # data assertions
  scripts/           # existing shell runner plus graph lifecycle phases
  noxfile_core.py
  noxfile_fusion.py  # adapt existing Fusion lane for current dbt v2 runtime
  profiles.yml or generated test profile
```

Use one primary SQL file per family, with public dispatcher and adapter implementation(s) in the same file per repo convention. Add every public macro to macros/properties.yml, including all arguments, their supported dbt type, default (if any) and return semantics in description. Example (types describe values; dbt doesn't enforce the full nested schema):

```yaml
version: 2
macros:
  - name: render_graph
    description: Returns a single graph creation DDL string without executing SQL.
    arguments:
      - name: definition
        type: any
        description: Native mapping or serialized text according to format.
      - name: format
        type: string
        description: native (default), yaml, or json.
      - name: mode
        type: string
        description: create (default), replace, or if_not_exists.
      - name: graph_target
        type: any
        description: Optional complete graph name mapping; null by default.
```

Type `any` is deliberate where an argument is a native mapping or string, or null/mapping, to avoid claiming a union type unsupported by some versions. Macro argument names must match Jinja signatures. Enable validate_macro_args in supported test configurations and run full parse with warnings escalated for package argument mismatches; do not suppress them globally. Implement independent structural validation for nested attributes.

## 8. Verification strategy

Tests must be reproducible, assert semantics, and distinguish pure macro unit tests, parser/contract tests, and real BigQuery integration tests. Existing Postgres/DuckDB success is not evidence about BigQuery Graph.

### 8.1 Test harness and version policy

- Reuse existing uv/nox/Makefile harness, mirroring macros/ under integration_tests/macros/tests/ per [test conventions](../../integration_tests/CLAUDE.md). Use [dbt-unittest](https://github.com/yu-iskw/dbt-unittest) assertions and register suites in existing test_macros().
- Keep dbt v1 and v2 binaries/environments separate; pin resolved exact versions and record dbt --version, adapter version (v1), package lock and v2 distribution/driver when visible. Start with compatible v1.10/v1.11 lines of existing harness plus latest supported v1 stable and v2 stable; validate availability of matching dbt-bigquery rather than assuming patch numbers align. Set a supported release matrix only after actual passes. Newer/pre-release is optional exploratory, not required until declared.
- Validate dbt-unittest on each engine. If a helper is unsupported in dbt v2, use equivalent native assertions in the test harness and log the gap; never skip the whole suite and call it green.
- Pure macro tests run in the real dbt Jinja environment using dbt run-operation test_macros. They must not submit graph DDL or rely on warehouse data (dbt bootstrap may still require a profile/connection). SQL executed against BigQuery is classified as integration regardless of its location in the macro test runner.
- Test expected compiler/warehouse failures as separate invocations from a Python/shell subprocess runner; assert non-zero status, relevant package error marker or error class, and absence of side effects. Do not rely on catching Jinja exceptions inside macros.
- Keep make run-unit-tests and make run-integration-tests entrypoints; add explicit BigQuery and v2 lane targets / nox parameterization. Transition copied Postgres/DuckDB harness to BigQuery; if retained at all they only verify adapter-neutral parsing. Unsupported graph operations must fail clearly with non-BigQuery adapters.

### 8.2 Macro unit/contract acceptance matrix

| ID | Case | Required assertion |
|---|---|---|
| B-U01 | Identifier quoting and actual Relation conversion | Exact FQN with hyphenated project; no guessed alias. Invalid/injection characters fail. |
| B-U02 | Native, YAML, JSON input | Same normalized structure and SQL for equivalent objects. Input unchanged. |
| B-U03 | Validation errors | Wrong version/type, unknown key, missing required key, invalid relation kind, duplicated alias/key, invalid endpoint arity/order, empty nodes fail with field path. |
| B-U04 | Node/edge rendering | Exact SQL golden fixtures including ordered composite keys, distinct labels, no properties, node-only and cross-dataset names. |
| B-U05 | DDL modes | Exact CREATE / OR REPLACE / IF NOT EXISTS / DROP / IF EXISTS; invalid mode errors. No trailing statement. |
| B-U06 | Metadata/query renderers | Fully qualified dataset view, exact name filter, stable sort, GRAPH_TABLE expression with trusted GQL. |
| B-U07 | Serializer and result contracts | Native map, JSON/YAML round-trip including absent/null, empty list, boolean, nested vendor metadata; invalid format errors. |
| B-U08 | Parse and command guards | parse/compile/docs/show never issue graph DDL; dry_run returns plan only; drop without confirm fails. |
| B-U09 | Resolution | Literal mapping, ref, source, aliased relation, target defaults; unknown references fail; versioned ref flagged if unsupported. Actual manifest tests in integration. |
| B-U10 | Public docs/dispatch | Full parse validates names/types; dispatch uses exact namespace; BigQuery implementation selected, default rejects unsupported adapters. |

Use golden text fixtures for deterministic renderer output, not generated snapshots without review. Compare token-normalized SQL where formatting is not contractual and exact text where quoting/order is meaningful. Negative-case fixtures include an identifier with backtick/semicolon and invalid YAML/JSON. A mock of SQL generation is not sufficient to establish valid BigQuery syntax.

### 8.3 BigQuery live fixture

Create fresh isolated datasets per engine, invocation and CI run. Seed `people`: (1,Alice), (2,Bob), (3,Carol); seed `follows`: (1,1,2), (2,2,3). Add a same-dataset logical view fixture, a source and an aliased model; use a second composite-key fixture (two-component node ids and edge keys). Data tests on sources/seed-derived models must enforce unique/not-null keys and valid endpoints. A known direct graph query should return exactly the multiset {(1,2),(2,3)}; a two-hop query should return (1,3). Compare sorted scalar results including count, not only successful query completion. Use JSON output for graph-valued results only if explicitly tested; scalar property projections are the release baseline.

Recommended execution order in the existing integration script (separate fixture selectors, not one dbt build):

1. Direct BigQuery graph DDL/GQL/metadata/drop control, independently of dbt; use a distinct sentinel graph to establish availability. Verify IAM and edition. dbt deps, full dbt parse, dbt seed/build upstream fixture models and tests.
2. Execute graph_operation dry run with both YAML/JSON routes; inspect graph metadata to prove no creation.
3. Execute graph_operation on full definition; inspect exact graph metadata and consume through GRAPH_TABLE in normal model(s); run data tests.
4. Run repeat modes and replace with a changed **valid** property definition; verify graph metadata and result differences. Verify graph reflects changed underlying rows without rebuilding its definition.
5. Run explicit drops, verify absence and source table preservation. Cleanup in a finally/trap using allowlisted per-run datasets.

| ID | Integration scenario | Observable pass criterion |
|---|---|---|
| B-I01 | Native warehouse control | Direct DDL/create/read/GQL/drop works in test project independently of dbt. |
| B-I02 | CLI nested args / serialization | YAML-native, JSON-native, serialized YAML/JSON, vars routes all create equivalent definitions; tagged outputs parse externally. |
| B-I03 | Create/inspect/list/exists | Exact graph FQN appears in graph-specific catalog; decoded JSON and DDL present; nonexistent graph returns absent after successful read. |
| B-I04 | Query model / singular data test | Exact direct and two-hop result sets; table and view lanes tested individually. |
| B-I05 | Lifecycle | create collision fails; if_not_exists leaves definition unchanged; replace updates schema; drop if_exists idempotent; source tables intact. |
| B-I06 | Environment isolation | Different targets/aliases resolve physical names correctly; no production graph touches; same logical input in independent datasets. |
| B-I07 | Warehouse validation | Nonexistent input/column, incompatible key type or location, wrong permissions produce explicit failures; no false absent/success. |
| B-I08 | Graph integrity | Duplicate/null keys and orphan endpoints caught by explicit dbt tests (do not assume declared PK/FK enforced). |
| B-I09 | Source/view and composite keys | Valid graph DDL, projection results and metadata across source/model/view relations and ordered composite endpoints. |
| B-I10 | Live source changes | Updating source data changes GQL results without copying rows/recreating graph; schema-breaking change is caught/reported. |
| B-I11 | Static analysis (v2) | Record baseline and strict outcomes; off only as isolated fallback. Pass supported configuration and note downstream impact; validate each model materialization separately. |
| B-I12 | No-write safety | Inspect graph metadata/job history before and after parse, compile, docs generate, show, invalid confirmation and dry run; no creation/drop/replacement. |
| B-I13 | Error/cleanup | Simulate failed graph operation; CI sees non-zero and retains readable sanitized logs; cleanup touches only owned fixtures. |

Tests for endpoint properties/permissions must not assume exact vendor error text across releases; assert error categories and actual state. If an engine cannot execute a supported feature, record exact reproduction, phase and error; no broad exception handling or downgrade to on-demand when graph processing is unavailable.

### 8.4 CI, security, reproducibility

- No service-account JSON secrets in repository, profiles, logs, or artifacts. Prefer short-lived Google Cloud authentication via GitHub Actions OIDC / Workload Identity Federation after project administrator authorization; local developer uses authorized ADC. Separate test project, narrowly scoped job and dataset permissions for table/graph create/get/list/update/delete. No production credentials.
- CI lint/parser/macro tests and integration lanes are distinct statuses. Live BigQuery tests run on trusted PRs or an authorized protected/manual workflow; never grant credentials to untrusted fork code. Record skipped/blocked integration separately from success. Required release gate: at least one successful full live lane per claimed engine/version.
- Generate unique dataset names from a sanitized run identifier; enforce exact test project and dataset prefix before any write or cleanup. Set job location, expiration/TTL for temporary resources where available, timeouts, and cost controls appropriate to the reservation. Cleanup in finally even after failure; never drop a shared dataset. Keep bounded tiny fixtures.
- Persist sanitized version manifest, dbt compilation/manifest/run results when emitted, and test reports, including SQL for reproducible fixtures. Do not retain arbitrary production DDL/metadata. Report test status by phase and engine.
- Use markdown and code lint, full dbt parse, macro-runner assertions and integration script; check existing root commands are consistent with CI and nox.

## 9. Incremental implementation milestones

| Milestone | Work | Exit gate / decision |
|---|---|---|
| B0 | Template identity initialization; pin versions; direct BQ control; check dbt run-operation, args, native return, parse/serialize, command flags, ADBC DDL and catalog result behavior | Direct warehouse prerequisite and smallest macro DDL/query reproduced with each candidate engine. If v2 fails, diagnose parser vs driver; continue v1 without claiming v2. |
| B1 | Pure renderer and validation; public documentation; unit fixtures | B-U01–07 and B-U10 pass on supported engine environments; exact DDL succeeds in direct control. |
| B2 | Guarded execution and metadata; CLI operations | B-U08 and B-I01–03, B-I05/B-I07/B-I12 pass; no accidental writes. |
| B3 | Structured inputs, ref/source resolution, serializers and user utilities | B-U02/B-U07/B-U09 and B-I02/B-I06/B-I09 pass; no user wrapper macro required. |
| B4 | Downstream graph query models, integrity, full compatibility CI | B-I04/B-I08/B-I10–13 complete; pin/version support matrix published; docs/examples tested. |
| B5 (optional) | Rich graph syntax and semantic drift detection | Extend versioned schema only with concrete demand, native GQL evidence and new tests. |

Do not begin SPEC-002 implementation until B1–B2 are reproducible and the shared renderer/definition API is stable enough. B3/B4 can proceed independently.

### Definition of done

- [ ] Every documented API has a signature, macro properties arguments, return contract, success and invalid-input tests.
- [ ] The example file works through CLI args and vars and supports round-trip JSON/YAML.
- [ ] Node-only and directed-edge graphs created with native SQL by existing adapter; metadata and exact query results verified.
- [ ] Lifecycle, no-write safeguards, target isolation, and failure recovery verified in live test datasets.
- [ ] Existing root Makefile/nox/CI conventions adapted; macro unit and live integration checks clearly distinct.
- [ ] Supported dbt v1/v2 versions and limitations reflect actual evidence, not just documentation.
- [ ] README quickstart explains two-phase orchestration and never implies operations are DAG nodes.

## 10. Explicit open issues and fallback policy

- Can both dbt v2 distributions execute graph DDL through ADBC and correctly fetch PROPERTY_GRAPHS? Test transport separately from static SQL analysis.
- Which BigQuery SQL analyzer modes accept GRAPH_TABLE? Is off usable without unacceptable loss for downstream models?
- Does the metadata view behave consistently in target regions and projects under least privilege? Do returned JSON fields vary? Keep vendor details opaque and test.
- Does replacing a graph change grants or metadata that users rely on? Do not promise grant preservation or atomic cross-object deployment; verify in a separate fixture if supported.
- Can dbt Jinja parse serialized inputs equivalently, and does YAML silently use last duplicate mapping key? Require strict external duplicate detection when necessary; validate parsed structures regardless.
- What are actual ref/version, dispatch and print behaviors in pinned v2 releases? Reproduce rather than assuming v1 equivalence.
- If only v1 passes, ship the v1-tested macro package with explicit v2 experimental status. If pure macros work in v2 but DDL transport does not, retain the reusable generator and investigate an upstream issue; do not add a hidden alternate client/credentials path.
