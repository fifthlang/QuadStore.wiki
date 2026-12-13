## How to use this with spec-kit

Treat each row below as one spec-kit feature. Run `/specify` with the row's goal and acceptance criteria, then `/plan` and `/tasks`. Put the cross-cutting rules in the constitution first, so every feature inherits them:

- Integer-ID terms only in hot paths.
- No allocations in query and join loops.
- BenchmarkDotNet regression gates.
- W3C conformance suites as the definition of done.
- Every feature ships with tests before it merges.

Keep milestones in order. Each depends on the ones above it. I only saw QuadStore's README, so M1 is an audit that may let you skip or shrink some items.

## Phase A: storage foundation

|ID|Milestone|Acceptance criteria|
|---|---|---|
|M0|Constitution and benchmark harness|Performance budgets are written down. Baseline BenchmarkDotNet suites cover load, lookup and join. CI fails on a regression of more than 10%.|
|M1|Audit and architecture decision record|Documents the dictionary, thread-safety, memory layout and the dotNetRDF coupling. Decides which parts stay and which are rewritten.|
|M2|Term dictionary|Interns IRIs, blank nodes and literals to `uint`/`ulong` IDs. Thread-safe and bidirectional. Handles literal datatype and language tags, and has a bulk-load path.|
|M3|Quad record and permutation indexes|Sorted SPOG, POSG, OSPG and GSPO (and more) indexes. Any bound pattern becomes a single range scan.|
|M4|Pattern-matching API|`Match(s?,p?,o?,g?)` returns a span-based, allocation-free enumerator. The planner picks the best index.|
|M5|Concurrent writes and snapshot reads|Multi-writer insert is safe. Readers get an immutable snapshot (MVCC or epoch). Stress tests cover this.|
|M6|Deletion and tombstones|Supports triple removal, graph deletion and compaction. This unblocks incremental reasoning.|
|M7|Statistics|Per-predicate cardinalities and distinct counts. They feed join ordering later.|

## Phase B: resilience and query

|ID|Milestone|Acceptance criteria|
|---|---|---|
|M8|Write-ahead log|Every mutation is logged. Crash-recovery tests (kill during write) lose no committed data.|
|M9|Persistent snapshots and checkpoints|Fast restart via memory-mapped files. Checkpoint plus log replay.|
|M10|Transactions|Atomic multi-quad commit and rollback with isolation semantics.|
|M11|Parsers and serializers|N-Triples, N-Quads, Turtle, TriG, RDF/XML, JSON-LD. Passes the W3C RDF test suites. Streams and bulk loads fast.|
|M12|Native join engine|Index nested-loop and merge joins, with cost-based ordering using M7 statistics.|
|M13|Native SPARQL 1.1 query|Passes the W3C SPARQL query test suite. Replaces the per-query snapshot copy that Leviathan currently needs.|
|M14|SPARQL Update and Protocol|Passes the update tests. Provides an HTTP endpoint with content negotiation.|
|M15|Backup, metrics and observability|OpenTelemetry metrics and traces, online backup, health checks.|

## Phase C: reasoning core

|ID|Milestone|Acceptance criteria|
|---|---|---|
|M16|Rule model and parser|Datalog-style rule AST over quads, safety checks, stratification analysis. Supports user rules.|
|M17|Rule compiler|Rules become join plans over the permutation indexes. Handles built-ins and constraints.|
|M18|Semi-naive evaluator (single thread)|Delta tracking per round. Runs to a fixpoint. Results match a naive reference implementation on test sets.|
|M19|Inferred-graph separation|Inferred quads go to a dedicated graph or flag. Provenance marker on each. Queries can include or exclude inferences.|
|M20|RDFS entailment|Passes the W3C RDFS entailment tests.|
|M21|Parallel materialization|Work-stealing across threads. Near-linear scaling on LUBM. Deterministic results.|
|M22|Incremental addition|Adding quads triggers only the delta derivation.|
|M23|Incremental deletion|DRed or backward/forward algorithm. Checked against full recomputation on randomized add/delete tests.|
|M24|Equality (`owl:sameAs`) handling|Equivalence classes with a representative. Does not explode the fact count.|
|M25|Transitive and symmetric property optimization|Dedicated closure structures that beat generic rule evaluation on deep hierarchies.|

## Phase D: OWL profiles and scale

|ID|Milestone|Acceptance criteria|
|---|---|---|
|M26|OWL-to-RDF structural layer|Reads lists, restrictions and axioms. Provides a functional-syntax and OWL/XML parser and an axiom API.|
|M27|OWL 2 RL rules|Implements the full RL rule tables plus inconsistency detection. Passes the OWL 2 RL conformance tests.|
|M28|Datatype and literal reasoning|Value-space comparison, canonical forms, XSD facet support.|
|M29|OWL 2 QL|Query rewriting (e.g. PerfectRef-style) so reasoning needs no materialization. Integrates with the SPARQL planner.|
|M30|OWL 2 EL|Saturation algorithm (completion rules, as in ELK). Scales to SNOMED-sized ontologies.|
|M31|OWL 2 DL tableau reasoner|SROIQ tableau with blocking and optimizations. This is the largest item. Consider scoping it as a separate project.|
|M32|Reasoning services|Classification, consistency checking, realization, explanations (justifications). Profile detection selects the engine automatically.|
|M33|Storage scale-out|Larger-than-memory support (paged or columnar), compression of ID columns, roaring bitmap use where it helps.|
|M34|Distribution (optional)|Sharding or replication, and distributed materialization.|
|M35|Hardening|Fuzzing, long-running soak tests, chaos and crash tests, a published benchmark report (LUBM, UOBM, BSBM), and documentation.|

## Sequencing notes

- **Critical path.** M2 to M6 gate everything. M18 and M23 are the riskiest algorithms, so write their reference-implementation tests first.
- **Order of profiles.** RL (M27) comes first because it reuses the rule engine. EL (M30) and QL (M29) need different algorithms. DL (M31) is a separate reasoner, so don't block the release on it.
- **Conformance as the spec.** For each profile milestone, the W3C test suite is the acceptance test. That keeps the `/specify` step short.
- **Splitting.** If a milestone's `/tasks` output goes beyond about 20 tasks, split it. M11, M13, M23 and M31 are the likeliest to need it.