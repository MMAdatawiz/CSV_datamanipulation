# CSV Query Tool (C++) — Detailed Project Report

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Architecture Design — How It Was Finalized](#2-architecture-design--how-it-was-finalized)
3. [Component Architecture Diagram](#3-component-architecture-diagram)
4. [Layer-by-Layer Component Implementation](#4-layer-by-layer-component-implementation)
   - 4.1 [Storage Layer](#41-storage-layer)
   - 4.2 [Lexer (Tokenizer)](#42-lexer-tokenizer)
   - 4.3 [Parser (AST Builder)](#43-parser-ast-builder)
   - 4.4 [AST Node Types](#44-ast-node-types)
   - 4.5 [Query Optimizer](#45-query-optimizer)
   - 4.6 [Expression Evaluator](#46-expression-evaluator)
   - 4.7 [Join Executor](#47-join-executor)
   - 4.8 [Query Executor (Main Pipeline)](#48-query-executor-main-pipeline)
   - 4.9 [Index Layer](#49-index-layer)
   - 4.10 [CsvQueryEngine — Engine Entry Point](#410-csvqueryengine--engine-entry-point)
   - 4.11 [TablePrinter — Output Formatter](#411-tableprinter--output-formatter)
5. [SQL Statement Implementation (Statement by Statement)](#5-sql-statement-implementation-statement-by-statement)
   - 5.1 [SELECT](#51-select)
   - 5.2 [WHERE Clause](#52-where-clause)
   - 5.3 [JOIN](#53-join)
   - 5.4 [GROUP BY + HAVING](#54-group-by--having)
   - 5.5 [ORDER BY](#55-order-by)
   - 5.6 [DISTINCT](#56-distinct)
   - 5.7 [LIMIT](#57-limit)
   - 5.8 [Aggregate Functions](#58-aggregate-functions)
   - 5.9 [Scalar Functions](#59-scalar-functions)
   - 5.10 [LOAD](#510-load)
   - 5.11 [CREATE TABLE](#511-create-table)
   - 5.12 [INSERT INTO](#512-insert-into)
   - 5.13 [DELETE FROM [WHERE]](#513-delete-from-where)
   - 5.14 [ALTER TABLE](#514-alter-table)
   - 5.15 [CREATE INDEX / DROP INDEX](#515-create-index--drop-index)
   - 5.16 [SHOW TABLES / DESCRIBE / SHOW INDEXES](#516-show-tables--describe--show-indexes)
   - 5.17 [UPDATE](#517-update)
   - 5.18 [Subqueries](#518-subqueries)
   - 5.19 [EXPORT](#519-export)
6. [Detailed Source File Descriptions](#6-detailed-source-file-descriptions)
7. [Type System Design](#7-type-system-design)
8. [Error Handling Strategy](#8-error-handling-strategy)
9. [Testing Architecture](#9-testing-architecture)
10. [Build System](#10-build-system)
11. [Key Design Decisions and Rationale](#11-key-design-decisions-and-rationale)

---

## 1. Project Overview

The CSV Query Tool is a self-contained SQL query engine written in C++17 that executes SQL queries against CSV files loaded into memory. It has **zero runtime dependencies** beyond the C++17 standard library. The project implements the full internal pipeline of a relational database engine — lexer, parser, AST, optimizer, executor, type system, and result formatter — all from scratch.

The engine supports:
- Full `SELECT` with aliases, arithmetic expressions, and table aliases
- `INNER`, `LEFT`, and `RIGHT` `JOIN` with multi-table chaining
- `WHERE` clause with `AND/OR/NOT`, `LIKE`, `BETWEEN`, `IN`, `IS [NOT] NULL`
- `GROUP BY` + `HAVING`
- `ORDER BY` (multi-column, `ASC`/`DESC`)
- `LIMIT`, `DISTINCT`
- Aggregate functions: `COUNT`, `SUM`, `AVG`, `MIN`, `MAX` (with `DISTINCT` variant)
- Scalar functions: `UPPER`, `LOWER`, `LENGTH`, `TRIM`, `ABS`, `ROUND`, `COALESCE`, `CONCAT`, `SUBSTRING`
- DDL: `CREATE TABLE`, `ALTER TABLE` (add/drop/rename column, rename table)
- DML: `INSERT INTO` (positional, named-column, multi-row), `DELETE FROM [WHERE]`, `UPDATE … SET … WHERE`
- Subqueries: scalar subqueries in WHERE, `IN (SELECT …)`, derived tables in `FROM (SELECT …) AS alias`
- Export: `EXPORT (SELECT …) TO 'file'` — writes CSV or JSON; format auto-detected from extension
- Indexing: `CREATE INDEX` / `DROP INDEX` (hash-based)
- REPL (interactive shell) + programmatic API (`executeQuery`)
- 133 unit tests — all passing

---

## 2. Architecture Design — How It Was Finalized

### Problem Statement
The challenge was to execute SQL over CSV files without embedding a third-party database. Two approaches were considered:
1. **Translate SQL to file operations** — parse SQL minimally, scan CSV directly.
2. **Full database engine pipeline** — model the implementation on how real databases work internally.

The second approach was chosen because it produces a more maintainable, extensible system where each layer has a single responsibility.

### Design Decisions Made

**Decision 1 — Separate parse from execute.**
The SQL string is never interpreted directly. It is always tokenized first (Lexer), parsed into a structured AST (Parser), and then executed against the in-memory data (Executor). This separation means the parser knows nothing about data and the executor knows nothing about SQL text.

**Decision 2 — In-memory row store.**
All CSV data is loaded upfront into `vector<Row>` where each `Row` is a `vector<Value>`. This is the simplest model that enables SQL semantics (random access, multi-pass aggregation, sorting). Streaming would require fundamental changes to the pipeline for multi-pass operations like `ORDER BY`.

**Decision 3 — `std::variant` for the value type.**
Every cell value is stored as:
```cpp
using Value = std::variant<std::monostate, long long, double, bool, std::string>;
```
`std::monostate` represents SQL `NULL`. This gives type safety at zero heap overhead — unlike a `void*` or `std::any` approach, which would require a heap allocation per value.

**Decision 4 — `ExprKind` enum tag on AST nodes.**
Every AST expression node has a `kind()` method returning an `ExprKind` enum. The executor and evaluator switch on this tag and `static_cast` to the concrete type. This is faster than `dynamic_cast` (no RTTI), equivalent to the tagged-union pattern used in production compilers.

**Decision 5 — Hand-written recursive-descent parser.**
No external parser generator. SQL has a well-known grammar. Recursive descent maps directly to it: each grammatical rule becomes a function. Operator precedence is encoded by function call depth. This produced a single-file parser with no external toolchain dependency.

**Decision 6 — Rule-based optimizer.**
No statistics-based cost model. Two rules only: (1) predicate pushdown before joins, (2) route equality predicates through hash indexes if one exists. This covers the common case without the complexity of a full cost-based optimizer.

**Decision 7 — Two-path join: hash join + nested-loop fallback.**
For equi-joins (`a.col = b.col`), the join executor detects the equality pattern, builds a hash map on the right side, and probes it — O(n+m). For non-equi-joins (e.g., `a.salary > b.min`), it falls back to nested-loop — O(n×m). This covers all practical join types.

---

## 3. Component Architecture Diagram

```
SQL Text Input
      │
      ▼
┌─────────────┐
│    Lexer    │  Scans characters → emits vector<Token>
│  (Lexer.cpp)│  Handles: identifiers, keywords, literals, operators, comments
└──────┬──────┘
       │ vector<Token>
       ▼
┌─────────────────┐
│   SQLParser     │  Recursive-descent — builds AST from token stream
│ (SQLParser.cpp) │  Output: SelectStatement | UpdateStatement | DeleteStatement | ExportStatement | Command
└──────┬──────────┘
       │ ParseResult (std::variant<SelectStatement, UpdateStatement, DeleteStatement, ExportStatement, Command>)
       ▼
┌─────────────────────────────────────────────────────────┐
│                   CsvQueryEngine                        │
│  - Owns: TableRegistry, IndexManager, QueryExecutor    │
│  - Routes: SELECT → QueryExecutor                      │
│            UPDATE → QueryExecutor::executeUpdate       │
│            EXPORT → exportResults (CSV/JSON writer)    │
│            Command → handlers                          │
│  - REPL loop + executeSql() + executeQuery() API        │
└──────────────┬──────────────────────────────────────────┘
               │ SelectStatement
               ▼
┌──────────────────────────────────────────────────────────────────┐
│                       QueryExecutor                              │
│  10-step pipeline + UPDATE + subquery materialisation:           │
│  Pre-0: materializeSubqueries — inline non-correlated subqueries │
│  Step 1: Resolve primary table or execute derived-table subquery │
│  Step 2: Try index scan via IndexManager + HashIndex            │
│  Step 3: JOIN(s) with predicate pushdown via QueryOptimizer     │
│  Step 4: Filter remaining WHERE via ExpressionEvaluator         │
│  Step 5: GROUP BY + aggregation (hash map grouping)             │
│  Step 6: HAVING filter via ExpressionEvaluator                  │
│  Step 7: Project columns, build output schema, capture ORDER BY │
│  Step 8: std::stable_sort (ORDER BY)                            │
│  Step 9: Hash deduplication (DISTINCT)                          │
│  Step 10: Resize (LIMIT)                                        │
└──────────────┬───────────────────────────────────────────────────┘
               │ QueryResult
               ▼
       ┌───────────────┐
       │ TablePrinter  │  ASCII table formatting
       └───────────────┘

Supporting Components:
  ┌────────────────────┐  ┌──────────────────────────┐
  │  ExpressionEvaluator│  │      JoinExecutor        │
  │  - evaluate()       │  │  - hashJoin()            │
  │  - evaluateBoolean()│  │  - nestedLoopJoin()      │
  │  - LIKE via regex   │  │  - extractEquiJoin()     │
  └────────────────────┘  └──────────────────────────┘

  ┌────────────────────┐  ┌──────────────────────────┐
  │   QueryOptimizer   │  │       HashIndex           │
  │  - pushDown()      │  │  - unordered_map lookup  │
  │  - canUseIndex()   │  │  - O(1) equality lookup  │
  └────────────────────┘  └──────────────────────────┘

  ┌────────────────────┐  ┌──────────────────────────┐
  │   TableRegistry    │  │      CsvTable            │
  │  - registerTable() │  │  - load() from CSV       │
  │  - getTable()      │  │  - inferSchema()         │
  │  - rename()        │  │  - parseCsvFile()        │
  └────────────────────┘  └──────────────────────────┘

  ┌────────────────────┐
  │      Schema        │
  │  - resolveColumn() │
  │  - merge()         │
  │  - withTableName() │
  └────────────────────┘
```

---

## 4. Layer-by-Layer Component Implementation

---

### 4.1 Storage Layer

**Files:** `Value.hpp`, `DataType.hpp`, `Column.hpp`, `Row.hpp`, `Schema.hpp/.cpp`, `CsvTable.hpp/.cpp`, `TableRegistry.hpp`

#### Value.hpp — The Universal Cell Type

Every value in the engine (row cells, literal constants, aggregate results) is a `Value`:
```cpp
using Value = std::variant<std::monostate, long long, double, bool, std::string>;
```
The alternatives in order:
- `std::monostate` — SQL NULL (index 0, always-falsy in boolean context)
- `long long` — INTEGER (64-bit signed)
- `double` — DOUBLE (64-bit IEEE 754)
- `bool` — BOOLEAN
- `std::string` — STRING / TEXT

The file also provides inline utility functions:
- `isNull(v)` — checks `holds_alternative<monostate>`
- `valueToString(v)` — converts any value to a display string; doubles that are whole numbers omit the decimal point
- `valueToDouble(v)` — numeric coercion; throws on NULL
- `valueToBool(v)` — SQL truthiness (non-zero numbers, non-empty strings = true)
- `compareValues(a, b)` — compares two non-null values: numeric pair uses `double` comparison; otherwise case-insensitive string comparison
- `compareNullSafe(a, b)` — NULLs sort before all other values; delegates to `compareValues` otherwise

#### DataType.hpp

An enum class with four values: `INTEGER`, `DOUBLE`, `BOOLEAN`, `STRING`. Used in `Column` metadata and in the output schema of a `QueryResult`. Separate from the actual `Value` variant — the schema declares the expected type, but the runtime value may differ (e.g., a NULL value in an INTEGER column).

#### Column.hpp

A lightweight value type (`struct Column`) holding:
- `name` — column name (unqualified)
- `type` — `DataType`
- `tableName` — which table the column belongs to (used in multi-table schemas after JOINs)

Provides `withTableName(t)` to create a copy with a different table qualification.

#### Row.hpp

A `Row` is a thin wrapper over `std::vector<Value>`:
```cpp
struct Row {
    std::vector<Value> values;
    const Value& get(int idx) const;
    static Row merge(const Row& a, const Row& b);  // concatenate two rows (for JOINs)
    static Row nullRow(int n);                       // n NULL values (for outer joins)
};
```
`Row::merge` creates a new row by concatenating values from two rows — this is how a joined row is formed.

#### Schema.hpp/.cpp

`Schema` holds a `vector<Column>` plus two internal lookup maps built at construction:
- `nameIndex_` — maps lowercase column name → column index; stores `-1` for ambiguous names (same column name appearing in multiple joined tables)
- `qualifiedIndex_` — maps `"tablename.columnname"` (lowercase) → column index

Key methods:
- `resolveColumn(table, column)` — tries qualified lookup first; falls back to unqualified; throws on ambiguity or missing
- `findColumn(name)` — returns index or `-1` without throwing (used for aggregate column lookup)
- `withTableName(tname)` — returns a new `Schema` with all columns tagged to `tname`; used when loading a table with an alias
- `merge(left, right)` — concatenates two schemas; called after every JOIN to produce the merged schema for subsequent pipeline stages

The ambiguity detection in `nameIndex_` is important: after joining `employees` and `departments`, a bare `id` reference is ambiguous because both tables have an `id` column. The engine requires `e.id` or `d.id` in this case.

#### CsvTable.hpp/.cpp

Encapsulates a single in-memory table. Stores the table name, schema, rows (`vector<Row>`), source file path, and load time.

**Loading a CSV file (`CsvTable::load`):**
1. Call `parseCsvFile(filePath)` — returns `vector<vector<string>>` (raw string grid)
2. First row is headers; remaining rows are data
3. Call `inferSchema(tableName, headers, dataRows)` — determine column types
4. Parse each data row into typed `Value` cells via `parseValue(raw, type)`
5. Return a fully constructed `CsvTable`

**CSV parser (`parseCsvFile`):**
The parser is a state-machine character scanner:
- Tracks `inQuotes` state
- Inside quotes: `""` → literal `"` (RFC 4180 escaping)
- Outside quotes: `,` ends a field, `\n` or `\r\n` ends a row
- Fields are whitespace-trimmed after splitting
- Handles both Windows (`\r\n`) and Unix (`\n`) line endings

**Type inference (`inferSchema`):**
Starts every column as `DataType::INTEGER` (most specific), then widens:
```
INTEGER → (if any non-integer cell) → DOUBLE
DOUBLE  → (if any non-numeric cell) → STRING
BOOLEAN → (if any non-boolean cell) → STRING
```
Empty cells (NULL) are skipped — they do not widen the type. This widening chain runs once per column over all data rows, producing the final inferred type.

**Schema mutation methods:**
- `addColumn(col)` — appends column to schema, extends every existing row with `std::monostate{}` (NULL)
- `dropColumn(name)` — removes column from schema, erases value at that index from every row
- `renameColumn(old, new)` — replaces column descriptor in schema; row data unchanged

#### TableRegistry.hpp

An ordered map of table name → `CsvTable`. Uses both an `unordered_map<string, CsvTable>` (O(1) lookup) and a `vector<string>` (insertion-ordered name list for `SHOW TABLES` display). Provides `getTable`, `registerTable`, `rename`, `clear`.

---

### 4.2 Lexer (Tokenizer)

**Files:** `Lexer.hpp`, `Lexer.cpp`, `Token.hpp`, `TokenType.hpp`

#### TokenType.hpp

An enum class with one value per token type: keywords (`SELECT`, `FROM`, `WHERE`, `JOIN`, ...), literals (`INTEGER_LITERAL`, `DECIMAL_LITERAL`, `STRING_LITERAL`, `TRUE_TOK`, `FALSE_TOK`, `NULL_TOK`), identifiers (`IDENTIFIER`), operators (`PLUS`, `MINUS`, `STAR`, `DIVIDE`, `MODULO`, `EQUALS`, `NOT_EQUALS`, `LESS_THAN`, `GREATER_THAN`, `LESS_THAN_EQUALS`, `GREATER_THAN_EQUALS`), punctuation (`LEFT_PAREN`, `RIGHT_PAREN`, `COMMA`, `SEMICOLON`, `DOT`), and `EOF_TOK`.

There are 50+ keyword token types, each mapped from its uppercase string in a static `unordered_map<string, TokenType> KEYWORDS`.

#### Token.hpp

```cpp
struct Token {
    TokenType   type;
    std::string value;   // raw text (e.g., "SELECT", "42", "employees")
    int         line;
    int         col;
};
```
Line and column numbers are tracked for error messages: "Parse error at line 2, col 15: ..."

#### Lexer.cpp — Tokenization

The `tokenize()` method runs a loop until end of input:
1. Skip whitespace and `--` line comments
2. Dispatch on the current character:
   - Letter or `_` → `readIdentifierOrKeyword()` — scans alphanumeric/underscore, uppercases it, looks it up in `KEYWORDS`; if not found, returns `IDENTIFIER`
   - Digit → `readNumber()` — reads integer digits; if a `.` followed by digit is seen, reads decimal → emits `INTEGER_LITERAL` or `DECIMAL_LITERAL`
   - `'` → `readString()` — scans until closing `'`; `''` inside becomes a single `'` (SQL standard escaping)
   - `"` → `readQuotedIdentifier()` — double-quoted identifiers; emits as `IDENTIFIER`
   - Other → `readOperatorOrPunctuation()` — single-char switch; handles two-char operators `<=`, `>=`, `!=`, `<>` by peeking ahead

The result is a flat `vector<Token>` ending with `EOF_TOK`.

---

### 4.3 Parser (AST Builder)

**Files:** `SQLParser.hpp`, `SQLParser.cpp`

The `SQLParser` takes a `vector<Token>` (or a raw SQL string, in which case it calls `Lexer` internally). It maintains a cursor `pos_` into the token vector and implements these navigation primitives:
- `peek()` — current token (does not advance)
- `peekAt(offset)` — lookahead at `pos_ + offset` (used for `table.*` detection)
- `advance()` — consume and return current token
- `check(type)` — true if current token matches type
- `consume(type)` — advance if type matches, throw otherwise
- `makeError(msg)` — constructs a `runtime_error` with line/col from the current token

#### Top-Level Dispatch (`parse()`)

```cpp
ParseResult SQLParser::parse() {
    switch (peek().type) {
        case SELECT:   return parseSelect();
        case UPDATE:   return parseUpdate();
        case EXPORT:   return parseExport();
        case LOAD:     return parseLoad();
        case SHOW:     return parseShow();
        case DESCRIBE: return parseDescribe();
        case CREATE:   return parseCreate();
        case DROP:     return parseDrop();
        case INSERT:   return parseInsert();
        case DELETE:   return parseDelete();
        case ALTER:    return parseAlter();
    }
}
```

`ParseResult` is `std::variant<SelectStatement, UpdateStatement, DeleteStatement, ExportStatement, Command>`. SELECT returns a `SelectStatement`; UPDATE returns an `UpdateStatement`; DELETE returns a `DeleteStatement`; EXPORT returns an `ExportStatement`; everything else returns a `Command`.

#### Expression Parsing Hierarchy

The expression parser implements standard precedence via layered functions:

```
parseOr()                ← lowest precedence
  └── parseAnd()
        └── parseNot()
              └── parseComparison()    ← IS NULL, BETWEEN, IN, LIKE, =, !=, <, >
                    └── parseAddition()  ← +, -
                          └── parseMultiplication()  ← *, /, %
                                └── parseUnary()     ← unary -
                                      └── parsePrimary()    ← literals, refs, functions, ()
```

Each level calls the next level to get its operands, naturally producing correct precedence without any operator table.

---

### 4.4 AST Node Types

**Files:** `src/parser/ast/` directory

All nodes inherit from `Expr` (in `Expr.hpp`) and implement `ExprKind kind() const`. Nodes are `std::shared_ptr<Expr>` (aliased as `ExprPtr`).

| Node Class | ExprKind | Fields | Represents |
|---|---|---|---|
| `LiteralExpr` | `LITERAL` | `Value val` | A constant: integer, double, string, bool, NULL |
| `ColumnRefExpr` | `COLUMN_REF` | `tableName`, `columnName` | `e.salary` or `salary` |
| `BinaryExpr` | `BINARY` | `left`, `op`, `right` | `a + b`, `x = y`, `AND`, `OR` |
| `FunctionCallExpr` | `FUNCTION_CALL` | `name`, `arguments`, `distinct`, `alias` | `COUNT(*)`, `AVG(salary) AS avg` |
| `StarExpr` | `STAR` | `tableName` (optional) | `*` or `e.*` |
| `NotExpr` | `NOT_EXPR` | `expr` | `NOT x` |
| `IsNullExpr` | `IS_NULL` | `expr`, `negated` | `x IS NULL`, `x IS NOT NULL` |
| `BetweenExpr` | `BETWEEN` | `expr`, `low`, `high`, `negated` | `x BETWEEN 1 AND 10` |
| `InExpr` | `IN_EXPR` | `expr`, `values[]`, `subquery` (shared_ptr), `negated` | `x IN (1,2,3)` or `x IN (SELECT …)` |
| `SubqueryExpr` | `SUBQUERY` | `stmt` (shared_ptr\<SelectStatement\>) | Scalar subquery `(SELECT …)` in WHERE |

**New statement types** added to `SelectStatement.hpp` alongside `SelectStatement`:
- `SetItem` — `columnName` + `ExprPtr value` (one assignment in an UPDATE)
- `UpdateStatement` — `tableName`, `vector<SetItem> setItems`, `ExprPtr whereClause` (nullable)
- `ExportStatement` — `SelectStatement query`, `filePath`, `format` ("CSV" or "JSON")

**`TableRef`** now has an additional `shared_ptr<SelectStatement> subquery` field and an `isSubquery()` predicate for the `FROM (SELECT …) AS alias` case.

**SelectStatement** holds:
- `selectItems` — `vector<SelectItem>` (each item = expression + optional alias)
- `fromTable` — `TableRef` (name + alias)
- `joins` — `vector<JoinClause>` (join type + table ref + ON expression)
- `whereClause` — `ExprPtr` (nullable)
- `groupBy` — `vector<ExprPtr>`
- `havingClause` — `ExprPtr` (nullable)
- `orderBy` — `vector<OrderByItem>` (expression + ascending flag)
- `limit` — `std::optional<int>` (absent = no limit)
- `distinct` — `bool`

**Command** holds:
- `type` — `CommandType` enum
- `parameters` — `unordered_map<string, string>` (named parameters like `tableName`, `filePath`)
- `columnNames`, `columnTypes` — for CREATE TABLE / ALTER
- `valueRows` — for INSERT INTO

---

### 4.5 Query Optimizer

**File:** `optimizer/QueryOptimizer.hpp`

A rule-based, stateless optimizer. All methods are `const`. Contains two rules:

#### Rule 1: Predicate Pushdown (`pushDown`)

Given a WHERE expression and a target table alias:
1. Flatten the top-level `AND` conjuncts into a `vector<ExprPtr>` using `flattenAnd()`
2. For each conjunct, call `referencesOnlyTable(conj, targetTable)` — walks the expression tree; returns true if every `ColumnRefExpr` in it either has no table qualifier or has a qualifier matching `targetTable`
3. Conjuncts that reference only `targetTable` → `pushed` (applied before the join)
4. All others → `remaining` (applied after the join)
5. Reconstruct each list back into AND-chains using `combineAnd()`

This is called before every JOIN in the pipeline. The pushed expression filters the right-side rows before they enter the join, potentially reducing join input by orders of magnitude.

#### Rule 2: Index Selection (`canUseIndex`)

Checks if the WHERE clause is a simple equality `col = literal` or `literal = col` where `col` belongs to `tableName` and an index exists for it. If yes, the executor routes through `HashIndex::lookup` instead of a full scan.

---

### 4.6 Expression Evaluator

**Files:** `ExpressionEvaluator.hpp`, `ExpressionEvaluator.cpp`

The evaluator takes an `ExprPtr`, a `Row`, and a `Schema`. It returns a `Value` by dispatching on `ExprKind`:

- **LITERAL** → return `LiteralExpr::val` directly
- **COLUMN_REF** → call `schema.resolveColumn(table, name)` to get index; return `row.get(idx)`
- **BINARY** → see below
- **FUNCTION_CALL** → if aggregate: look up pre-computed value in schema; else evaluate scalar function
- **NOT_EXPR** → evaluate inner, negate the boolean
- **IS_NULL** → evaluate inner, check `isNull()`, apply optional negation
- **BETWEEN** → evaluate expr, low, high; return `low <= val <= high`, with NULL propagation
- **IN_EXPR** → evaluate expr and each list element; return true on first `==` match

#### Binary Expression Evaluation

`AND` and `OR` short-circuit: `AND` returns false immediately if the left side is false; `OR` returns true immediately if the left side is true. This is important for expressions like `is_active = true AND salary / 0 > 1` — without short-circuit, this would always throw a division-by-zero error.

For all other binary operators, both sides are evaluated first, then NULL propagates (any NULL operand → NULL result, except comparisons which return UNKNOWN/false). Comparisons call `compareValues(a, b)`. Arithmetic converts both sides to `double` via `valueToDouble()` and applies the operator.

`smartNumericResult(result, left, right)` is used for `+`, `-`, `*`, `%`: if both inputs were `long long` and the result is a whole number, it returns `long long` to preserve integer types.

#### LIKE Implementation

`LIKE` converts the SQL pattern to a `std::regex`:
- `%` → `.*`
- `_` → `.`
- Regex special characters are escaped with `\`

The regex is matched with `icase` flag (case-insensitive), which is standard SQL behavior for `LIKE`.

#### Scalar Function Evaluation

Each function name is matched with a string comparison. Functions operate on evaluated arguments:
- `UPPER` / `LOWER` — `std::transform` with `::toupper` / `::tolower`
- `TRIM` — `find_first_not_of` + `find_last_not_of` for whitespace
- `LENGTH` — `valueToString(v).size()` cast to `long long`
- `ABS` — `std::abs(valueToDouble(v))`
- `ROUND(n, scale)` — `std::round(d * factor) / factor` where `factor = 10^scale`
- `COALESCE` — iterates arguments, returns first non-null
- `CONCAT` — appends `valueToString` of all non-null arguments
- `SUBSTRING(s, pos, len)` — 1-based `pos`, delegates to `std::string::substr`

---

### 4.7 Join Executor

**Files:** `JoinExecutor.hpp`, `JoinExecutor.cpp`

The join executor handles combining rows from two tables.

#### Equi-join Detection (`extractEquiJoin`)

Inspects the ON condition. If it is a `BinaryExpr` with `op == "="` and both sides are `ColumnRefExpr`, it tries to resolve the left ref against the left schema and the right ref against the right schema (and vice versa if the first attempt fails). If successful, it returns an `EquiCols` struct containing the resolved column indices. If not (e.g., ON condition is an inequality or involves arithmetic), returns `std::nullopt`.

#### Hash Join (`hashJoin`)

Used when equi-join is detected — O(n+m):
1. **Build phase** — iterate right-side rows; for each, stringify the join column value and insert the row index into `unordered_map<string, vector<size_t>> hashTable`
2. **Probe phase** — for each left row, look up its join key in the hash table; for each matching right row index, emit `Row::merge(left, right[ri])`
3. **LEFT JOIN** — if no match found for a left row, emit `Row::merge(left, Row::nullRow(rightColCount))`
4. **RIGHT JOIN** — track matched right row indices in `unordered_set<size_t>`; after probe phase, emit unmatched right rows paired with null left rows

#### Nested-Loop Join (`nestedLoopJoin`)

Used when equi-join is not detected — O(n×m):
For each left row, iterate all right rows. Merge the two rows into a combined row against the merged schema. Evaluate the ON condition on the merged row. If true, emit. LEFT JOIN: if no right row matched, emit the left row with null right side.

---

### 4.8 Query Executor (Main Pipeline)

**Files:** `QueryExecutor.hpp`, `QueryExecutor.cpp`

The `QueryExecutor::execute(stmt)` method drives the full 10-step pipeline:

#### Pre-step: materializeSubqueries
Before the pipeline starts, `materializeSubqueries(expr)` is called on both `whereClause` and `havingClause`. It recursively walks the expression tree and replaces any subquery node with its result:
- `SubqueryExpr` → call `execute(*sq->stmt)`, extract the first cell, replace with `LiteralExpr`
- `InExpr` with `subquery != nullptr` → call `execute(*in->subquery)`, extract all first-column values, replace with a literal `InExpr`
- `BINARY`, `NOT_EXPR`, `IS_NULL`, `BETWEEN`, `FUNCTION_CALL` → recurse into children
- Anything else → return unchanged

This runs subqueries once before the pipeline, not once per row, making them non-correlated.

#### Step 1: Resolve Primary Table or Derived-Table Subquery
If `stmt.fromTable.isSubquery()` is true, the primary data source is not a registered table but an inline `SelectStatement`:
```cpp
QueryResult subResult = execute(*stmt.fromTable.subquery);
// build Schema from subResult.columnNames/columnTypes with alias
// rows from subResult.rows
```
Otherwise, the original path is used:
```cpp
CsvTable& primaryTable = registry_.getTable(stmt.fromTable.tableName);
Schema currentSchema = primaryTable.getSchema().withTableName(alias);
std::vector<Row> rows = primaryTable.getRows();
```
The schema is tagged with the alias (or table name if no alias). `rowsScanned_` is incremented.

#### Step 2: Index Scan (`tryIndexScan`)
Inspects the WHERE clause. If it is a binary `=` expression with one side being a `ColumnRefExpr` and the other a `LiteralExpr`, and an index exists on that column, the index is used:
```cpp
const HashIndex* idx = indexManager_.getIndex(tableName, colRef->columnName);
auto* indices = idx->lookup(lookupValue);
// Return only rows at those indices
```
If no index applies, the full row vector is passed unchanged.

#### Step 3: JOINs with Predicate Pushdown
For each join clause:
1. Load the join table and tag its schema with its alias
2. Call `optimizer_.pushDown(remainingWhere, joinAlias)` — extract predicates that apply only to the right-side table
3. Filter the right-side rows with the pushed predicate before the join
4. Execute the join (`joinExecutor_.execute(...)`)
5. Merge schemas: `currentSchema = Schema::merge(currentSchema, joinSchema)`
6. Update `remainingWhere` to the non-pushed portion

This means for a query `... JOIN departments d ON e.dept_id = d.id WHERE d.name = 'Eng'`, the predicate `d.name = 'Eng'` is pushed down to filter `departments` rows before the join — potentially reducing hundreds of rows to one.

#### Step 4: Filter Remaining WHERE
```cpp
if (remainingWhere)
    rows = filterRows(rows, remainingWhere, currentSchema);
```
`filterRows` iterates rows and calls `evaluator_.evaluateBoolean(predicate, row, schema)`.

#### Step 5: GROUP BY + Aggregation
If `stmt.groupBy` is non-empty or any `SelectItem` contains an aggregate function, `performAggregation` is called.

**`performAggregation`:**
If no GROUP BY expressions, delegates to `aggregateWholeTable` (aggregate the entire dataset as one group).
Otherwise:
1. Build groups: for each row, compute a composite key (join GROUP BY column values with `\x01` separator) → insert row index into `unordered_map<string, vector<size_t>>`; maintain insertion order in `vector<string> keyOrder`
2. Build aggregate schema: group-by columns (name + type from the input schema) + aggregate columns (canonical name like `AVG(salary)`, type `DOUBLE` or `INTEGER` for COUNT)
3. For each group (in insertion order): evaluate group-by expressions on first row → build group values; collect all rows for the group; compute each aggregate via `computeAggregate`

**`computeAggregate`:**
Dispatches on function name:
- `COUNT(*)` → `group.size()`
- `COUNT(col)` → count non-null evaluations of `col`; with `DISTINCT`: use `set<string>` to deduplicate
- `SUM(col)` → accumulate; stay integer if all values are integer, widen to double if any double appears
- `AVG(col)` → sum / count of non-null values
- `MIN(col)` / `MAX(col)` → scan group for lowest/highest non-null value using `compareValues`

#### Step 6: HAVING
```cpp
if (stmt.havingClause)
    rows = filterRows(rows, stmt.havingClause, currentSchema);
```
Identical mechanism to WHERE, but runs after aggregation. The schema at this point contains the aggregate column names (e.g., `AVG(salary)`), so `HAVING AVG(salary) > 75000` can be resolved.

#### Step 7: Project + Capture Sort Keys (combined pass)

`expandSelectItems` resolves `*` and `table.*` into individual `ColumnRefExpr` items. For each resulting item, the output column name is taken from `SelectItem::getOutputName()` (which checks alias, `FunctionCallExpr::alias`, then canonical function name).

The projection and ORDER BY key capture are done in a single pass to avoid evaluating expressions twice:
```cpp
struct ProjRow {
    vector<Value> vals; // projected output
    vector<Value> keys; // ORDER BY sort keys
};
```
For each input row: evaluate each `SelectItem` expression → `vals`. For each ORDER BY item: first try to match it to an output column by alias/name lookup (`findOutCol`) → use the already-projected value. If not found, evaluate the ORDER BY expression against the original row schema.

This is essential for `ORDER BY avg_salary DESC` where `avg_salary` is an alias for `AVG(salary)` — the sort key is the already-computed projection, not a re-evaluation.

#### Step 8: Sort (ORDER BY)
```cpp
std::stable_sort(combined.begin(), combined.end(), [&](const ProjRow& a, const ProjRow& b) {
    for (int i = 0; i < orderBy.size(); i++) {
        int cmp = compareNullSafe(a.keys[i], b.keys[i]);
        if (cmp != 0) return orderBy[i].ascending ? cmp < 0 : cmp > 0;
    }
    return false; // stable: equal rows keep original order
});
```
`stable_sort` preserves relative order of equal rows. Multi-column sort: iterate ORDER BY items until a non-zero comparison is found.

#### Step 9: DISTINCT
```cpp
if (stmt.distinct)
    outputRows = removeDuplicates(outputRows);
```
Iterates projected rows; builds a string key from all values joined with `\x01`; uses `set<string>` to track seen keys. First occurrence is kept.

#### Step 10: LIMIT
```cpp
if (stmt.limit && *stmt.limit < outputRows.size())
    outputRows.resize(*stmt.limit);
```

Returns `QueryResult(outputNames, outputTypes, outputRows, elapsedMs, rowsScanned)`.

---

### 4.9 Index Layer

**Files:** `index/HashIndex.hpp`, `index/IndexManager.hpp`

#### HashIndex

An index on a single column of a single table:
```cpp
std::unordered_map<std::string, std::vector<int>> index_;
```
Built at construction time: iterate all rows, stringify the column value, append the row index to the map entry. `lookup(value)` returns a pointer to the `vector<int>` of matching row indices, or `nullptr` for no match.

Note: NULL values are not indexed (no entry for `isNull`). So `WHERE col = NULL` cannot use the index and falls through to full scan — but `IS NULL` is also not an equality comparison, so this is correct.

#### IndexManager

Owns all `HashIndex` objects in an `unordered_map<string, HashIndex>` (indexed by index name) plus a table-column lookup `unordered_map<string, string>` mapping `"table.column"` → index name. Also maintains an insertion-ordered `vector<string>` for `SHOW INDEXES` display.

`createIndex(name, table, column, csvTable)` — resolves the column index in the table's schema, constructs a `HashIndex`, stores it.

`hasIndex(table, column)` / `getIndex(table, column)` — used by `QueryExecutor::tryIndexScan` to check and retrieve.

---

### 4.10 CsvQueryEngine — Engine Entry Point

**Files:** `CsvQueryEngine.hpp`, `CsvQueryEngine.cpp`

The engine class owns all subsystems as member variables:
```cpp
TableRegistry    registry_;
IndexManager     indexManager_;
QueryExecutor    executor_;      // has references to registry_ and indexManager_
TablePrinter     printer_;
bool             showStats_;
```

It provides two execution paths:

**`executeSql(sql)`** — for the REPL:
- Wraps everything in `try/catch`; prints errors to stdout
- Parses the SQL, visits the `ParseResult` variant
- `SelectStatement` → `executor_.execute(stmt)` → `printer_.print(result)`
- `UpdateStatement` → `executor_.executeUpdate(stmt)` → print message
- `DeleteStatement` → `executor_.executeDelete(stmt)` → print message
- `ExportStatement` → `exportResults(stmt)` — writes file, prints confirmation
- `Command` → `handleCommand(cmd)` → specific handler method

**`executeQuery(sql)`** — for the programmatic/test API:
- No `try/catch` — lets exceptions propagate to the caller (test framework catches them)
- Returns `QueryResult` for SELECT, UPDATE, and DELETE; returns `QueryResult("Export complete.")` for EXPORT; returns `QueryResult("OK")` for commands
- Used by all 133 unit tests

**`exportResults(stmt)`:**
Executes the inner `SelectStatement` via `executor_.execute(stmt.query)`, then writes the `QueryResult` to a file:
- **CSV format** — RFC 4180-compliant: header row, comma-separated data, fields containing `,`, `"`, or newlines are double-quoted with internal `"` doubled
- **JSON format** — JSON array of objects; strings are backslash-escaped; NULL → `null`; integers/doubles/booleans use native JSON types

Format is determined by the `FORMAT` keyword, or auto-detected from the file extension (`.csv` → CSV, `.json` → JSON, otherwise CSV).

**REPL (`startRepl`):**
Reads lines in a loop. Maintains a `buffer` for multi-line SQL (accumulates until `;` is seen). Dot-commands (`.help`, `.quit`, `.stats`, `.clear`) are handled without buffering. Prompts show `csv-query> ` for fresh input and `         > ` for continuation lines.

**`handleCommand`:**
A simple `switch` on `CommandType` that dispatches to specific private methods: `loadTable`, `showTables`, `describeTable`, `createIndex`, `dropIndex`, `showIndexes`, `createTable`, `insertInto`, `alterAddColumn`, `alterDropColumn`, `alterRenameColumn`, `alterRenameTable`. (DELETE is handled as a `DeleteStatement` variant, not through `handleCommand`.)

---

### 4.11 TablePrinter — Output Formatter

**Files:** `util/TablePrinter.hpp`, `util/TablePrinter.cpp`

Formats a `QueryResult` as an ASCII table to `stdout`.

**Column width calculation:**
For each column, takes `max(header_length, max(cell_display_length_for_all_rows))`. This ensures the table fits its content without fixed-width padding.

**Number alignment:**
Numbers (`long long`, `double`) are right-aligned; strings and booleans are left-aligned. This mirrors the convention in `psql` and `mysql` CLI tools.

**Stats footer (when `showStats_` is true):**
```
3 rows (12.34 ms) [scanned: 1000]
```

**`formatValue`:**
- NULL → `"NULL"`
- `long long` → `std::to_string`
- `bool` → `"true"` / `"false"`
- `double` — if whole number (no fractional part), omit decimal; otherwise up to 6 significant digits with trailing zeros stripped

---

## 5. SQL Statement Implementation (Statement by Statement)

---

### 5.1 SELECT

**Parser** (`parseSelect`):
1. Consume `SELECT` token
2. Check for `DISTINCT` keyword → set `stmt.distinct = true`
3. `parseSelectList()` — parse comma-separated `SelectItem`s; each item is an expression + optional alias
4. `FROM` + `parseTableRef()` — table name + optional alias
5. While `isJoinKeyword()` → `parseJoinClause()`
6. Optional `WHERE` → `parseExpression()`
7. Optional `GROUP BY` → `parseExpressionList()`
8. Optional `HAVING` → `parseExpression()`
9. Optional `ORDER BY` → `parseOrderByList()`
10. Optional `LIMIT` → read `INTEGER_LITERAL`, store as `stmt.limit`

**Executor**: Steps 1–10 of the query pipeline (see Section 4.8).

---

### 5.2 WHERE Clause

**Parser**: `parseExpression()` → `parseOr()` → full recursive descent.

Special handling in `parseComparison()`:
- `IS [NOT] NULL` → `IsNullExpr`
- `[NOT] BETWEEN x AND y` → `BetweenExpr`
- `[NOT] IN (...)` → `InExpr` with `parseExpressionList()` for the value list
- `[NOT] LIKE` → `BinaryExpr(op="LIKE")` wrapped in `NotExpr` if negated
- `<>` is normalized to `!=` during parsing

**Executor**: `filterRows(rows, predicate, schema)` in Steps 4 and 6.

---

### 5.3 JOIN

**Parser** (`parseJoinClause`):
- Detect join type keyword: `INNER`, `LEFT [OUTER]`, `RIGHT [OUTER]`, `CROSS`
- Consume `JOIN`, parse table ref, consume `ON`, parse expression
- Returns `JoinClause{joinType, tableRef, onCondition}`

**Executor (Step 3)**:
For each join clause in `stmt.joins`:
1. Push predicate for right table
2. Filter right rows
3. Call `joinExecutor_.execute(leftRows, leftSchema, rightRows, rightSchema, onCondition, joinType)`
4. Merge schemas

**JoinExecutor**: See Section 4.7.

---

### 5.4 GROUP BY + HAVING

**Parser**: `GROUP BY expr, expr, ...` → `stmt.groupBy`; `HAVING expr` → `stmt.havingClause`

**Executor (Step 5)**:

Trigger condition: `hasGroupBy || containsAggregates(selectItems)`.
- `containsAggregates` walks all `SelectItem` expressions recursively to check for any `FunctionCallExpr` where `isAggregate()` is true
- If no GROUP BY but aggregates exist → `aggregateWholeTable` (treat entire dataset as one group)
- If GROUP BY → `performAggregation` (see Section 4.8, Step 5)

HAVING (Step 6): Apply `filterRows` on the aggregated result.

---

### 5.5 ORDER BY

**Parser** (`parseOrderByList` → `parseOrderByItem`): parse expression + optional `ASC`/`DESC` keyword; default is `ASC`.

**Executor (Steps 7–8)**:
1. In Step 7 (projection), capture sort keys while projecting: for each ORDER BY item, check if it matches an output column alias/name → use the projected value; else evaluate against the original schema
2. In Step 8, `stable_sort` by the captured keys

Multi-column sort: iterate ORDER BY items sequentially; return on first non-zero comparison.

---

### 5.6 DISTINCT

**Parser**: `DISTINCT` keyword right after `SELECT` → `stmt.distinct = true`

**Executor (Step 9)**: `removeDuplicates(outputRows)` — builds a string key from all projected values, uses `set<string>` to track seen rows.

---

### 5.7 LIMIT

**Parser**: `LIMIT n` (integer literal) → `stmt.limit = std::optional<int>(n)`

**Executor (Step 10)**: `outputRows.resize(*stmt.limit)` if limit < current row count.

---

### 5.8 Aggregate Functions

**Parsing** (`parseFunctionCall`):
- Function name is uppercased
- `COUNT(*)` → `StarExpr` argument
- `COUNT(DISTINCT col)` → `distinct = true` flag on `FunctionCallExpr`
- Other aggregates → standard argument list
- Alias after `)` is consumed into `FunctionCallExpr::alias`

**Detection** (`containsAggregates`, `collectAggregates`):
`collectAggregatesFromExpr` walks the expression tree recursively, collecting all `FunctionCallExpr` nodes where `isAggregate()` is true. Deduplicates by canonical name (e.g., two references to `AVG(salary)` → collected once).

**Computation** (`computeAggregate`): see Section 4.8, Step 5.

**Output column naming** (`getOutputName` in `SelectStatement.hpp`):
For a `FunctionCallExpr`, checks `fc->alias` first (the alias consumed during parsing), then falls back to `fc->toCanonicalName()` which produces e.g. `AVG(salary)`. This was the fix for the ORDER BY alias bug.

---

### 5.9 Scalar Functions

All scalar functions are evaluated in `ExpressionEvaluator::evaluateFunction`. When a `FunctionCallExpr` is encountered in the executor's expression evaluation context (not during aggregation), the evaluator checks `func->isAggregate()`. If true, it tries to look up the pre-computed value from the schema (placed there by the aggregation step). If false, it evaluates the scalar function directly.

See Section 4.6 for function-by-function descriptions.

---

### 5.10 LOAD

**Parser** (`parseLoad`):
```sql
LOAD 'path/to/file.csv' AS table_name;
```
Produces `Command{type=LOAD_TABLE, parameters={"filePath": ..., "tableName": ...}}`.

**Executor** (`loadTable` in `CsvQueryEngine`):
1. `CsvTable::load(filePath, tableName)` — CSV parser + type inference (see Section 4.1)
2. `registry_.registerTable(move(table))` — stores the table
3. Prints: `Table 'name' loaded: N rows, M columns (X ms)`

---

### 5.11 CREATE TABLE

**Parser** (`parseCreateTable`):
```sql
CREATE TABLE name (col1 TYPE1, col2 TYPE2, ...);
```
Reads table name, then loops reading column name + type pairs separated by commas.
Produces `Command{type=CREATE_TABLE, columnNames=[...], columnTypes=[...]}`.

**Executor** (`createTable` in `CsvQueryEngine`):
1. For each column name/type pair, call `parseDataType(typeStr)` → `DataType`
2. `CsvTable::createEmpty(tableName, columns)` — creates a `CsvTable` with an empty row vector
3. `registry_.registerTable(...)` — stores it

Supported type strings: `INTEGER`/`INT`, `DOUBLE`/`FLOAT`/`DECIMAL`/`NUMERIC`, `BOOLEAN`/`BOOL`, `STRING`/`VARCHAR`/`TEXT`.

---

### 5.12 INSERT INTO

**Parser** (`parseInsert`):
```sql
INSERT INTO t VALUES (v1, v2, ...);               -- positional
INSERT INTO t (col1, col2) VALUES (v1, v2), ...;  -- named-column, multi-row
```
The optional column list is detected by checking for `(` before `VALUES`. Each value row is parsed by `parseValueRow()` → `parseLiteralValue()` which handles strings, integers, decimals, booleans, `NULL` (stored as empty string in the command), and negative numbers.

**Executor** (`insertInto` in `CsvQueryEngine`):
1. Get the table from registry
2. For each value row:
   - Named-column: build a `vector<Value>` pre-filled with NULL; for each `cmd.columnName[i]`, resolve the column index via `schema.findColumn`, parse the value with `parseTypedValue(raw, type, isNull)`
   - Positional: require exact column count; parse each value in order
3. `table.addRow(Row(values))`

---

### 5.13 DELETE FROM [WHERE]

**Parser** (`parseDelete`):
```sql
DELETE FROM table_name;                          -- truncate
DELETE FROM table_name WHERE condition;           -- conditional delete
```
Returns a `DeleteStatement{tableName, whereClause}`. The `whereClause` is an `ExprPtr` (nullable — `nullptr` means delete all rows).

**Executor** (`executeDelete`):
- **No WHERE clause** — calls `table.clearRows()`, sets `rows_` to empty vector (truncate).
- **With WHERE clause** — iterates rows with an iterator, evaluates the predicate via `ExpressionEvaluator::evaluate()` for each row, and erases matching rows in-place using `rows.erase(it)`. Non-matching rows are skipped (`++it`).

Returns a `QueryResult` with a message indicating how many rows were deleted (e.g., `"Deleted 3 row(s) from employees"`).

---

### 5.14 ALTER TABLE

Four sub-commands, all starting with `ALTER TABLE table_name`:

#### ADD COLUMN
```sql
ALTER TABLE t ADD [COLUMN] col_name TYPE;
```
**Parser**: `parseAlter` checks for `ADD` keyword; optional `COLUMN` keyword; reads `col_name` and `TYPE`. Produces `ALTER_ADD_COLUMN` command.

**Executor** (`alterAddColumn`): Calls `table.addColumn(Column{name, dt})` — adds to schema and appends NULL to every row.

#### DROP COLUMN
```sql
ALTER TABLE t DROP [COLUMN] col_name;
```
**Executor** (`alterDropColumn`): Calls `table.dropColumn(name)` — validates not last column, removes from schema, erases value at that index from every row.

#### RENAME COLUMN
```sql
ALTER TABLE t RENAME [COLUMN] old_name TO new_name;
```
**Executor** (`alterRenameColumn`): Calls `table.renameColumn(old, new)` — replaces the `Column` descriptor in the schema; row data is unchanged.

#### RENAME TABLE
```sql
ALTER TABLE t RENAME TO new_name;
```
Disambiguated from RENAME COLUMN by checking if the next token after `RENAME` is `TO`.

**Executor** (`alterRenameTable`): Calls `registry_.rename(old, new)` — updates the key in the map; the `CsvTable`'s internal name is also updated.

---

### 5.15 CREATE INDEX / DROP INDEX

#### CREATE INDEX
```sql
CREATE INDEX index_name ON table_name(column_name);
```
**Parser**: Consumes `INDEX`, reads index name, `ON`, table name, `(`, column name, `)`.
**Executor** (`createIndex`): Calls `indexManager_.createIndex(name, table, column, csvTable)` — resolves column index in table schema, constructs `HashIndex`, stores in manager.

#### DROP INDEX
```sql
DROP INDEX index_name;
```
**Executor** (`dropIndex`): Calls `indexManager_.dropIndex(name)` — removes from both the name map and the table-column lookup.

---

### 5.16 SHOW TABLES / DESCRIBE / SHOW INDEXES

These are read-only metadata queries.

**SHOW TABLES**: Iterates `registry_.getTableOrder()` (insertion-ordered vector); prints a formatted table with name, row count, column count, source file path (truncated to 20 chars).

**DESCRIBE table**: Prints table name, file, row count, then a column list with index, name, type.

**SHOW INDEXES**: Iterates `indexManager_.getIndexOrder()`; prints index name, table, column, and distinct value count.

---

### 5.17 UPDATE

**Parser** (`parseUpdate`):
```sql
UPDATE table_name
SET col1 = expr1 [, col2 = expr2 ...]
[WHERE condition];
```
Consumes `UPDATE`, reads the table name, consumes `SET`, then loops reading `column = expression` pairs separated by commas. If `WHERE` follows, `parseExpression()` is called for the condition. Returns `UpdateStatement{tableName, setItems, whereClause}`.

**Executor** (`executeUpdate` in `QueryExecutor`):
1. Retrieve the `CsvTable` from `TableRegistry` and build its schema
2. Call `materializeSubqueries(stmt.whereClause)` on the WHERE condition
3. Pre-resolve each SET column index: `schema.resolveColumn("", item.columnName)` for each `SetItem`
4. Also materialize any subqueries in each SET value expression
5. Iterate all rows: evaluate `whereClause` against the row (skip if false); for each matching row, evaluate each `SetItem.value` expression against the **current** row values and write the result into `row.values[colIdx]`
6. Return `QueryResult("N row(s) updated in 'table'."`)

Mutation is in-place on the `CsvTable`'s row vector — no copy is made.

**Engine dispatch** (`CsvQueryEngine::executeSql` / `executeQuery`): `UpdateStatement` arm calls `executor_.executeUpdate(stmt)` and prints (or returns) the message.

---

### 5.18 Subqueries

Three subquery positions are supported, all handled via the `materializeSubqueries` pre-pass.

#### Scalar subquery in WHERE
```sql
SELECT name FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees);
```
**Parser** (`parsePrimary`): when a `LEFT_PAREN` is followed by `SELECT`, the inner `SelectStatement` is parsed and wrapped in `SubqueryExpr` (ExprKind `SUBQUERY`).

**Executor** (`materializeSubqueries`, `SUBQUERY` case): calls `execute(*sq->stmt)`, extracts `result.rows[0][0]`, returns a `LiteralExpr`. If the subquery returns no rows, returns `LiteralExpr::makeNull()`.

#### IN subquery
```sql
SELECT name FROM employees
WHERE department_id IN (SELECT id FROM departments WHERE location = 'NY');
```
**Parser** (`parseComparison`): in the `IN` branch, if `(` is followed by `SELECT`, the inner `SelectStatement` is parsed and an `InExpr(left, subquery, negated)` is constructed.

**Executor** (`materializeSubqueries`, `IN_EXPR` case): if `in->subquery != nullptr`, calls `execute(*in->subquery)`, extracts all first-column values, builds a literal `InExpr(materializeSubqueries(in->expr), values, in->negated)`. Standard `evaluateIn` logic then runs at evaluation time.

#### Derived table in FROM
```sql
SELECT sub.name, sub.salary
FROM (SELECT name, salary FROM employees WHERE salary > 80000) AS sub
ORDER BY sub.salary;
```
**Parser** (`parseTableRef`): if a `LEFT_PAREN` is followed by `SELECT`, the inner `SelectStatement` is parsed, `)` consumed, alias required → returns `TableRef("", alias, subStmt)` with `subquery` field set.

**Executor** (Step 1, `isSubquery()` branch): calls `execute(*stmt.fromTable.subquery)` to get a `QueryResult`, then builds a `Schema` from the subresult column names/types tagged with the alias, and copies the rows. The rest of the pipeline proceeds identically to a regular table.

> **Correlated subqueries** (referencing outer-query columns) are **not** supported — they would require re-executing the subquery per outer row, passing an outer-row context.

---

### 5.19 EXPORT

**Parser** (`parseExport`):
```sql
EXPORT (SELECT ...) TO 'filepath' [FORMAT CSV | JSON];
```
Consumes `EXPORT`, requires `(`, calls `parseSelect()` for the inner query, consumes `)`, `TO`, reads the file path string. Optional `FORMAT` keyword: reads `CSV` or `JSON`. If absent, auto-detects from file extension (`.json` → JSON, otherwise CSV). Returns `ExportStatement{query, filePath, format}`.

**Executor** (`exportResults` in `CsvQueryEngine`):
1. Call `executor_.execute(stmt.query)` — runs the full SELECT pipeline
2. Open `stmt.filePath` for writing (throws on failure)
3. Write output in the chosen format:
   - **CSV**: header row with column names, one data row per result row; fields containing `,`, `"`, or `\n` are double-quoted with internal `"` doubled (RFC 4180)
   - **JSON**: `[\n  {"col": val, ...},\n  ...\n]`; strings escaped for `"`, `\`, `\n`; `std::monostate` → `null`; integers/doubles/booleans use unquoted JSON literals
4. Print: `Exported N row(s) to 'file' (FORMAT).`

---

## 6. Detailed Source File Descriptions

### `src/main.cpp`
Entry point. Creates a `CsvQueryEngine` and calls `startRepl()`. Approximately 10 lines.

### `src/CsvQueryEngine.hpp`
Declares the `CsvQueryEngine` class. Public API: `startRepl()`, `executeQuery(sql)`, `executeSql(sql)`. Private members: `registry_`, `indexManager_`, `executor_`, `printer_`, `showStats_`. Private methods for each command type. Forward-declares all subsystem classes.

### `src/CsvQueryEngine.cpp`
~600 lines. Implements:
- REPL loop with multi-line SQL buffering
- `executeSql` (with try/catch for REPL error display) and `executeQuery` (no catch, for tests)
- `handleCommand` switch dispatcher
- All command implementations (loadTable, createTable, insertInto, alterAddColumn, alterDropColumn, alterRenameColumn, alterRenameTable, createIndex, dropIndex, showTables, describeTable, showIndexes)
- `DeleteStatement` dispatch (calls `executor_.executeDelete()`)
- `exportResults` — executes a SELECT and writes the result to a CSV or JSON file
- `parseDataType`, `parseTypedValue` helpers
- `printWelcome`, `printHelp`, `handleDotCommand`

### `src/parser/TokenType.hpp`
Enum class with ~75 members. One entry per keyword (SQL and meta-commands — including `UPDATE`, `SET`, `EXPORT`, `FORMAT`), literal type, operator, and punctuation.

### `src/parser/Token.hpp`
`struct Token { TokenType type; string value; int line; int col; }`. Trivial.

### `src/parser/Lexer.hpp` / `Lexer.cpp`
~215 lines total. `Lexer` class with `tokenize()` public method. Private: `skipWhitespaceAndComments`, `readIdentifierOrKeyword`, `readNumber`, `readString`, `readQuotedIdentifier`, `readOperatorOrPunctuation`. Static `KEYWORDS` map.

### `src/parser/SQLParser.hpp` / `SQLParser.cpp`
~700 lines. Implements the full recursive-descent parser. One method per grammar rule. Maintains `tokens_` vector and `pos_` cursor. `ParseResult` is now `std::variant<SelectStatement, UpdateStatement, DeleteStatement, ExportStatement, Command>`. Added `parseUpdate()`, `parseDelete()` (returns `DeleteStatement` with optional WHERE), and `parseExport()`, and subquery support in `parseTableRef()`, `parseComparison()` (IN branch), and `parsePrimary()` (parenthesised SELECT).

### `src/parser/ast/Expr.hpp`
Defines `ExprKind` enum and `Expr` base class with `virtual ExprKind kind() const = 0`. Concrete AST node classes: `LiteralExpr`, `ColumnRefExpr`, `BinaryExpr`, `FunctionCallExpr` (with `isAggregate()`, `toCanonicalName()`), `StarExpr`, `NotExpr`, `IsNullExpr`, `BetweenExpr`, `InExpr` (now also holds `shared_ptr<SelectStatement> subquery` for the `IN (SELECT …)` form). Forward-declares `struct SelectStatement` to break the circular include. `ExprPtr = shared_ptr<Expr>`.

### `src/parser/ast/SelectStatement.hpp`
`SelectItem` (expression + alias + `getOutputName()`), `TableRef` (name + alias + optional `subquery` field + `isSubquery()` + `getEffectiveName()`), `JoinClause`, `JoinType`, `OrderByItem`, `SelectStatement`. Also defines `SubqueryExpr` (scalar subquery expression node), `SetItem` (one column=expression assignment), `UpdateStatement`, `DeleteStatement` (table name + optional `ExprPtr whereClause`), and `ExportStatement`. The `getOutputName()` method on `SelectItem` implements the alias resolution logic including the FunctionCallExpr alias check.

### `src/parser/ast/Command.hpp`
`CommandType` enum (14 values), `Command` struct with `type`, `parameters` map, `columnNames`, `columnTypes`, `valueRows`. `getParam(key)` helper that throws if key not found.

### `src/storage/DataType.hpp`
`enum class DataType { INTEGER, DOUBLE, BOOLEAN, STRING }`. Inline `dataTypeToString` and `parseDataType` helpers.

### `src/storage/Value.hpp`
~91 lines. The `Value` type alias and all inline utility functions: `isNull`, `valueToString`, `valueToDouble`, `valueToBool`, `compareValues`, `compareNullSafe`. No class — all free functions operating on `std::variant`.

### `src/storage/Column.hpp`
`struct Column { string name; DataType type; string tableName; }`. Inline `withTableName` helper.

### `src/storage/Row.hpp`
`struct Row { vector<Value> values; }`. Inline `get(idx)`, `size()`, static `merge(a, b)` (concatenation), static `nullRow(n)`.

### `src/storage/Schema.hpp` / `Schema.cpp`
~80 lines. `Schema` class: `tableName`, `columns`, private `nameIndex_`, `qualifiedIndex_`. `buildIndexes()` called in constructor. `resolveColumn`, `findColumn`, `withTableName`, `merge`, `getColumn`, `getColumnCount`.

### `src/storage/CsvTable.hpp` / `CsvTable.cpp`
~275 lines. `CsvTable` class with static factory methods `load()` and `createEmpty()`. CSV parser state machine, type inference with widening chain, value parsers. Schema mutation: `addColumn`, `dropColumn`, `renameColumn`.

### `src/storage/TableRegistry.hpp`
~60 lines. Ordered map of tables with `registerTable`, `getTable`, `hasTable`, `rename`, `clear`, `getTableOrder`.

### `src/executor/QueryResult.hpp`
~35 lines. `QueryResult` struct: `columnNames`, `columnTypes`, `rows`, `executionTimeMs`, `rowsScanned`, `message`. Two constructors: data result and message-only result.

### `src/executor/ExpressionEvaluator.hpp` / `ExpressionEvaluator.cpp`
~305 lines. `ExpressionEvaluator` class (stateless, all `const` methods). `evaluate()` dispatch, `evaluateBoolean()`, `evaluateBinary()` with short-circuit AND/OR, `evaluateLike()` via `std::regex`, `evaluateFunction()` for all scalar functions, `evaluateBetween()`, `evaluateIn()`.

### `src/executor/JoinExecutor.hpp` / `JoinExecutor.cpp`
~137 lines. `JoinExecutor` class (holds reference to `ExpressionEvaluator`). `execute()` dispatch, `hashJoin()` with build+probe+LEFT+RIGHT phases, `nestedLoopJoin()`, `extractEquiJoin()` with bidirectional column resolution.

### `src/executor/QueryExecutor.hpp`
~90 lines. Declares the `QueryExecutor` class with the full pipeline. Public methods: `execute(SelectStatement)`, `executeUpdate(UpdateStatement)`. Private methods for each stage: `tryIndexScan`, `filterRows`, `performAggregation`, `aggregateWholeTable`, `computeAggregate`, `expandSelectItems`, `removeDuplicates`, `materializeSubqueries`, utility helpers.

### `src/executor/QueryExecutor.cpp`
~660 lines. The complete implementation of the 10-step query execution pipeline, plus `executeUpdate` (in-place row mutation for UPDATE) and `materializeSubqueries` (recursive expression-tree walker that inlines subquery results as literals before the pipeline runs). The most complex file in the project.

### `src/optimizer/QueryOptimizer.hpp`
~250 lines (header-only). `QueryOptimizer` class with `pushDown()` and `canUseIndex()`. Private helpers: `flattenAnd()`, `combineAnd()`, `referencesOnlyTable()`, `referencesOnlyTableInExpr()`.

### `src/index/HashIndex.hpp`
~55 lines (header-only). `HashIndex` class: constructor builds `unordered_map<string, vector<int>>`. `lookup()` returns pointer to row index vector.

### `src/index/IndexManager.hpp`
~80 lines (header-only). `IndexManager` class: stores `HashIndex` objects, provides `createIndex`, `dropIndex`, `hasIndex`, `getIndex`, `getIndexByName`, `getIndexOrder`, `clear`.

### `src/util/TablePrinter.hpp` / `TablePrinter.cpp`
~120 lines. `TablePrinter` class with `print(QueryResult)`. Computes dynamic column widths, right-aligns numbers, left-aligns strings, prints ASCII box-drawing table, optional stats footer.

### `tests/` directory
`test_framework.hpp` — custom lightweight test runner with `TEST` macro, `ASSERT_EQ`, `ASSERT_TRUE`, `ASSERT_FALSE`, `ASSERT_THROWS`, `ASSERT_NO_THROW`. Collects pass/fail counts and prints summary.

`tests/test_parser.cpp` — ~30 test cases covering SELECT parsing, WHERE clauses, JOINs, function calls, INSERT, ALTER, etc.

`tests/test_executor.cpp` — ~76 test cases covering full end-to-end execution: filtering, aggregation, joins, ORDER BY, DISTINCT, LIMIT, indexes, DDL/DML, UPDATE (5 cases), subqueries — scalar, IN, derived table (6 cases), and EXPORT — CSV and JSON (5 cases).

`tests/test_storage.cpp` — ~20 test cases covering CSV loading, type inference, schema operations, row manipulation.

---

## 7. Type System Design

The type system has two levels:

**Compile-time (C++ type system):**
`std::variant<std::monostate, long long, double, bool, std::string>` encodes all possible runtime SQL types. The C++ compiler enforces that every code path handling a `Value` must either use `std::visit`, `std::holds_alternative`, or an explicit `std::get<T>` — preventing silent type mismatches.

**Runtime (SQL type system):**
Schema stores `DataType` per column (INTEGER, DOUBLE, BOOLEAN, STRING). These are used for:
1. Display formatting in `TablePrinter` and `formatValue`
2. Output schema of `QueryResult`
3. Type coercion in `insertInto` / `parseTypedValue`

The two levels interact at load time and INSERT: raw string cell values are parsed into the variant type that matches the declared schema type. During query execution, the variant itself drives all type-specific behavior (not the schema type) — meaning an INTEGER column that happens to hold a `double` variant (due to widening) will be compared numerically.

**Arithmetic coercion:**
Binary arithmetic always converts both operands to `double` via `valueToDouble`. The result is converted back to `long long` by `smartNumericResult` if both inputs were integers and the result is a whole number. This implements SQL's implicit numeric widening.

**Comparison:**
`compareValues(a, b)`: if both values are numeric (long long or double), compare as doubles. Otherwise, compare as strings (case-insensitive). This matches SQL's behavior for `ORDER BY` (numeric sort on numeric columns, lexicographic sort on strings).

---

## 8. Error Handling Strategy

**Parser errors:** `SQLParser::makeError(msg)` constructs a `std::runtime_error` with the line and column of the current token. Example: `"Parse error at line 2, col 15: Expected token type but got 'FROM'"`.

**Executor errors:** `std::runtime_error` thrown from `Schema::resolveColumn` ("Unknown column: salary"), `CsvTable::dropColumn` ("Cannot drop the last column"), `computeAggregate` ("Unknown aggregate: FOO"), arithmetic helpers ("Division by zero").

**Storage errors:** `CsvTable::load` throws if the file cannot be opened or is empty. `TableRegistry::getTable` throws if the table name is not registered.

**Two-tier error handling in CsvQueryEngine:**
- `executeSql` (REPL path): wraps in `try/catch(exception& e)` → prints `"Error: ..."` and continues the REPL loop
- `executeQuery` (test/API path): no catch → exceptions propagate to the caller; the test framework's `ASSERT_THROWS` catches them

This means the REPL is resilient (a bad query doesn't kill the session), while the test API gets clean exception semantics.

---

## 9. Testing Architecture

**Test runner** (`test_framework.hpp`):
A lightweight macro-based framework. `TEST("name", { body })` expands to a function invocation with try/catch. `ASSERT_EQ(a, b)` throws an `AssertionFailure` if `a != b`. `ASSERT_THROWS(expr, ExceptionType)` runs `expr` and fails if no exception is thrown. The runner accumulates pass/fail counts and prints the final `--- Results: N passed, M failed (T total) ---`.

**Test organization:**
- **`test_storage.cpp`** — unit tests for `CsvTable::load`, type inference, CSV parsing edge cases (quoted fields, embedded commas, Windows line endings), `Schema::resolveColumn`, ambiguity detection
- **`test_parser.cpp`** — unit tests for the SQL parser; verifies that specific SQL strings produce the expected AST structure (correct operator, correct column names, correct alias)
- **`test_executor.cpp`** — 76 end-to-end integration tests. Builds tables via `CREATE TABLE` + `INSERT`, then runs SQL and asserts on `QueryResult` row counts and cell values. Includes:
  - Original 60 tests: SELECT, WHERE, JOIN, GROUP BY, ORDER BY, DISTINCT, LIMIT, aggregates, scalar functions, indexes, DDL/DML
  - 5 UPDATE tests: all rows, WHERE filter, row count, multiple SET columns, arithmetic expression
  - 6 subquery tests: IN subquery, NOT IN subquery, scalar subquery comparison, scalar AVG subquery, derived table SELECT, derived table aggregate
  - 5 EXPORT tests: CSV output, JSON output, auto-detect CSV, auto-detect JSON, bad-path throws

**Sample data:**
Three CSV files in `sample-data/`: `employees.csv` (name, department_id, salary, is_active), `departments.csv` (id, name, location), `salaries.csv` (employee_id, year, amount). These are used across executor tests to validate joins, aggregations, and multi-table queries.

---

## 10. Build System

**`CMakeLists.txt`:**
- `cmake_minimum_required(VERSION 3.16)`
- `set(CMAKE_CXX_STANDARD 17)` — C++17 required
- Collects all `.cpp` source files with `file(GLOB_RECURSE ...)`
- Builds two targets:
  - `csv-query-tool` — the REPL executable (all sources + `main.cpp`)
  - `csv-query-tool-tests` — the test executable (all sources except `main.cpp` + test files)
- `target_include_directories` set to `src/` so all includes are relative to `src/`
- Compiler flags: `-Wall -Wextra -O2` for GCC/Clang

**Build procedure:**
```bash
mkdir build && cd build
cmake .. -G "MinGW Makefiles"   # Windows
cmake --build . -- -j4
```

**Zero dependencies:** no `find_package`, no `FetchContent`, no external libraries. The only includes used are from the C++17 standard library.

---

## 11. Key Design Decisions and Rationale

| Decision | Alternative Considered | Rationale for Choice |
|---|---|---|
| `std::variant` for `Value` | `void*`, `std::any`, virtual base class | Zero heap overhead; type-safe; `holds_alternative` is explicit; no virtual dispatch cost per cell |
| `ExprKind` tag + `static_cast` | `dynamic_cast` / `virtual evaluate()` | No RTTI cost; compiler can verify all cases in a switch; same pattern used in Clang/LLVM AST |
| `shared_ptr<Expr>` for AST nodes | `unique_ptr`, arena allocation | Multiple owners: optimizer inspects the same sub-expressions that executor evaluates; `shared_ptr` handles this naturally |
| `std::optional<int>` for LIMIT | sentinel value `-1` | Explicit optionality; `-1` is valid input that could be confused with "no limit" |
| Hand-written recursive-descent | ANTLR, Bison | Zero dependencies; full control over error messages; operator precedence encoded structurally; no generated code to maintain |
| `unordered_map` + insertion-order `vector` for GROUP BY | `std::map` (sorted), `std::vector` (O(n²)) | O(1) average insert + deterministic output order without sorting overhead |
| Hash join with nested-loop fallback | Always nested-loop, always hash | Hash join O(n+m) for the common equi-join case; nested-loop handles all other ON conditions without special-casing |
| Predicate pushdown before join | Filter after join | Reduces join input size dramatically; a filter from 1000 rows to 10 makes the join 100× cheaper |
| Single projection+sort-key pass (Step 7) | Separate projection, then re-evaluate ORDER BY | Avoids double evaluation of aggregate expressions; ensures ORDER BY aliases resolve to the already-projected value |
| `stable_sort` for ORDER BY | `sort` | Preserves relative order of equal rows; matches SQL standard behavior for ORDER BY |
| NULL = `std::monostate` | `bool isNull` flag, `std::optional` wrapping | Monostate is the zero-cost "empty" alternative in the variant; no extra storage; `holds_alternative<monostate>` is the natural check |
| LIKE via `std::regex` | Manual wildcard matching | Handles both `%` and `_` correctly with minimal code; regex `icase` flag gives correct case-insensitive behavior |
| Separate `executeSql` and `executeQuery` paths | Single path with or without catch | Test path needs clean exception propagation; REPL path needs error resilience; same logic, different error contract |
| Subquery materialization before pipeline (not per-row) | Re-execute subquery for each outer row (correlated) | Non-correlated subqueries run once, inline their results as literals — no repeated execution cost; correlated subqueries would require a different architecture |
| UPDATE mutates `CsvTable::getRows()` in-place | Copy rows, mutate copy, swap | The row vector is already owned by the `CsvTable`; in-place mutation is simpler and O(n) rather than O(2n); no need for rollback since there is no transaction model |
| EXPORT writes result of a full SELECT pipeline | Special export scan bypass | Reuses the complete executor pipeline — filters, joins, ORDER BY, LIMIT all work for free; no duplicated logic |

---

*End of Project Report*
