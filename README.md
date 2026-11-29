# object-pascal-spec

**Object Pascal language specification (Delphi 13 Florence, dcc 37.0)** - the
language, its static semantics and the compiler's diagnostics.

> **Disclaimer.** This is an unofficial, community-authored specification of the
> Object Pascal language as implemented by Embarcadero Delphi. It is not
> affiliated with, endorsed by, or supported by Embarcadero Technologies.
> "Delphi" and related marks are trademarks of Embarcadero Technologies, Inc.
> All descriptions are original prose documenting publicly observable language
> behavior; no proprietary documentation text is reproduced.

A structured, feature-by-feature catalogue of the **Object Pascal language** as
compiled by **dcc 37.0** (Delphi 13 Florence), with the release each feature
came in, back to the original 1995 dialect. What the 13.1 point release
changed is listed from its release notes in
[Appendix A](A-version-history.md).

> **Scope:** the language - syntax, types, type system, OOP model, generics,
> RTTI, memory model - its static semantics, and the compiler's diagnostics
> with the settings that govern them: compiler directives, the command line,
> the project properties, the search for units.
> **Out of scope:** the RTL/VCL/FMX class libraries, the IDE and code
> generation. A class is only mentioned where it is *part of the language
> contract* (e.g. `TObject`, `IInterface`, `TValue`).

## Purpose - a specification for a parser and a semantic analyzer

The primary consumer of this document is **a parser that builds an AST for
Object Pascal and a semantic analyzer that reproduces the compiler's
verdicts** - which programs compile, and which errors, warnings and hints the
compiler gives - not an end-user tutorial. Therefore a feature captures the
information needed to *recognise and interpret* the construct:

- **Concrete syntax** - an EBNF production precise enough to drive parsing.
- **Lexical facts** - which tokens are involved, reserved words vs. directives.
- **Disambiguation** - how the parser resolves grammar conflicts (dangling
  `else`, generic `<` vs. less-than, call vs. reference, `with` scoping, etc.).
- **Static semantics** - scope & name resolution, type/assignment compatibility,
  overload & operator resolution, evaluation order, what is legal where.
- **Diagnostics** - the error, warning or hint the compiler gives at the
  boundary of a rule, by its code.
- **AST shape hints** - the node kind(s) the construct should lower to and the
  meaningful children/attributes a tree-builder needs to retain. The `*AST:*`
  hint names the node kind a tree-builder should produce (e.g. `Call`,
  `BinaryOp`); a few concepts intentionally fold into one kind.

The description that opens a feature is one or two sentences; the rules are in
its **Grammar** and **Semantics & parsing notes** blocks, which run as long as
the feature has rules.

## Primary sources

1. **The compiler itself.** Where it and the documentation disagree the
   compiler wins - for syntax as well as for behaviour.
2. **Embarcadero DocWiki - Delphi Language Reference**, the base for every note
   that was not put to the compiler.
   https://docwiki.embarcadero.com/RADStudio/en/Delphi_Language_Reference
3. **"What's New" per release** and the official Embarcadero blog posts
   announcing language changes, for *which version* a feature landed in.

**Provenance convention.** A note carrying a marker that names the compiler
and its version - `dcc64 37.0, 2026-10-30`, `dcc64 / dcc32 37.0, 2026-10-30`
when both were run, the compiler of another target where the note is about
it - was checked by compiling, and where needed running, a test program with
that compiler; the date is the day of the check, and some markers carry none
(`dcc32 37.0`, `dcc-verified`). Notes without a marker are
documentation-derived.

---

## How this reference is organised

The language is split into **20 chapters + 3 appendices**, one Markdown file each.
Grouping is *logical* (by concept), not chronological.

| # | File | Scope |
|---|------|-------|
| 01 | [01-program-structure.md](01-program-structure.md) | Programs, units, libraries & packages, `uses` and namespaces, qualified names, compiler directives, conditional compilation, include files, the hint and warning settings (`{$WARN}`, `{$WARNINGS}`, `{$HINTS}`, `{$MESSAGE}`, the project properties - 1.3.6) |
| 02 | [02-fundamental-types.md](02-fundamental-types.md) | Ordinal, integer, char, boolean, real, enumerated, subrange, set types, type aliases |
| 03 | [03-variables-constants.md](03-variables-constants.md) | Variables, inline variables, type inference, `absolute`, `threadvar`, constants, typed constants, `resourcestring`, scope & lifetime, the name resolution order |
| 04 | [04-expressions-operators.md](04-expressions-operators.md) | Operators, precedence, type casts & conversions, intrinsic routines |
| 05 | [05-statements.md](05-statements.md) | if, inline-if/ternary, case, for, for-in, while, repeat, with, goto, break/continue; the flow analysis of a body (5.8: H2077, W1035, W1036, W1037); the `for` counter's warnings W1015 / W1019 and the zero-times loop H2135 (5.5.1, 5.5.3) |
| 06 | [06-routines.md](06-routines.md) | Procedures/functions, parameters, overloading, default params, inlining, calling conventions, procedural types, external, `noreturn` |
| 07 | [07-strings.md](07-strings.md) | String types, code pages, `PChar`, indexing, conversions between string and character types, character arrays as strings, string helpers (the literals are B.6) |
| 08 | [08-arrays.md](08-arrays.md) | Static, dynamic, multidimensional, open arrays, `array of const` |
| 09 | [09-records.md](09-records.md) | Records, variant records, methods, operator overloading, custom managed records, record constructors |
| 10 | [10-pointers-files.md](10-pointers-files.md) | Pointer types, typed pointers, `file` types |
| 11 | [11-classes.md](11-classes.md) | Class declaration, fields, methods, visibility, constructors/destructors, nested types & constants |
| 12 | [12-inheritance-polymorphism.md](12-inheritance-polymorphism.md) | Inheritance, virtual/dynamic, override/reintroduce, abstract, sealed/final, `is`/`as` |
| 13 | [13-properties-events.md](13-properties-events.md) | Properties (array/indexed/default), published, method pointers, events |
| 14 | [14-interfaces.md](14-interfaces.md) | Interface declaration, GUIDs, `dispinterface`, method resolution, reference counting, delegation, weak/unsafe references, interface properties |
| 15 | [15-class-mechanics-helpers.md](15-class-mechanics-helpers.md) | Class methods/vars/properties, class constructors/destructors, class references (metaclasses), class & record helpers |
| 16 | [16-generics.md](16-generics.md) | Generic types & methods, constraints, covariance, type inference |
| 17 | [17-anonymous-methods.md](17-anonymous-methods.md) | Anonymous methods/closures, `reference to` types, variable capture |
| 18 | [18-exceptions.md](18-exceptions.md) | try/except/finally, raise, exception object ownership, exception hierarchy, nested/inner exceptions |
| 19 | [19-rtti-attributes.md](19-rtti-attributes.md) | Classic & extended RTTI, `TypeInfo`, attributes, `TValue`, virtual method interceptors |
| 20 | [20-memory-management.md](20-memory-management.md) | Stack/heap, `New`/`Dispose`/`GetMem`, lifetime, managed types and their initialization and finalization points, reference counting, ARC history, weak/unsafe references |
| A | [A-version-history.md](A-version-history.md) | Appendix: version → year → codename → key language additions |
| B | [B-lexical-grammar.md](B-lexical-grammar.md) | Appendix: lexical structure - token list, reserved words vs. directives, literal grammar, comments/whitespace, the shared EBNF productions referenced by every chapter, and the table of the non-terminals the chapters own (B.13) |
| C | [C-diagnostics.md](C-diagnostics.md) | Appendix: every hint and warning of dcc 37.0 - number, text, `{$WARN}` identifier, default, class, whether it was reproduced, the position it is reported at - an index of the error codes the chapters cite, and the list of what is open |

---

## Feature numbering

Every feature has a stable ID:

- **`C.S.F`** - chapter number (matches the file, e.g. `05`), section within
  the chapter, feature within the section: **`5.4.1`** = chapter 5, section 4,
  feature 1.
- **`C.S`** - a section that is one feature carries the two-part id alone
  (`4.5`, `5.7`, `6.10`).
- **Chapter grammar umbrella** - most chapters open with an un-numbered section
  of that name: the chapter's productions in one block, with the notes that
  hold for the whole chapter. It has no id and is cited by the chapter's
  number.
- **`B.n`**, **`B.n.m`** - sections of appendix B. **`C.n.m`** - an item of
  appendix C, one message each, in the appendix's own table (text, slots,
  `{$WARN}` identifier, default, class, whether it was reproduced, the
  position it is reported at, governing sections - C.1).

IDs are stable - when inserting new features, append rather than renumber.

**Cross-references** are by id: a bare id (`5.5.1`), sometimes behind a
section sign, names the section in whichever chapter its first number says. A
link opens the section's file, not the section; search the id.

## Per-feature template

A feature is written in this block. The table, the description and
**Semantics & parsing notes** are in every feature. **Grammar** is present
where the construct has a production of its own - otherwise its syntax is in
the chapter's grammar umbrella or in [Appendix B](B-lexical-grammar.md) -
and **Example** and the `*AST:*` hint where the feature has a shape of its
own to show.

````markdown
### 5.4.1 Inline `if` expression (ternary operator)

| | |
|---|---|
| **Introduced** | 13.0 Florence (2025) |
| **Deprecated** | - |
| **Status** | ✅ Current |

One- or two-sentence description of what the feature is and when to use it.

**Grammar**

```ebnf
InlineIfExpr = "if" Expression "then" Expression "else" Expression ;
```

**Example**

```pascal
var Max := if A > B then A else B;
```

**Semantics & parsing notes**

- *Context:* this is an **expression**, not a statement - it appears wherever
  an expression is expected (RHS of `:=`, argument, etc.). Distinguish from the
  `if`-*statement* (chapter 5.3.1) by parse context.
- *Disambiguation:* `else` is mandatory here, so there is no dangling-`else`
  problem; both branch expressions must be assignment-compatible to a common type.
- *Evaluation:* only the selected branch is evaluated (short-circuit), unlike the
  `IfThen` RTL functions.
- *AST:* `InlineIf { cond, thenExpr, elseExpr }`. Result type = common type
  of the two branches.
````

### Field rules

- **Introduced** - the release that added the feature: a version, with
  codename and year for the recent ones (`13.0 Florence (2025)`), in the
  shorthand below for the older ones (`Delphi 2009`, `Delphi 1`); `Pascal
  (pre-1995)` for what predates Delphi 1 (classic Turbo/Wirth Pascal). A
  feature that came in steps names each step in free text (`strings D2;
  interfaces D3`).
- **Deprecated** - the version that *officially* deprecated the feature (compiler
  warning / docs), or `-` if still current. Removed features note ` / removed in X`.
- **Status** - a badge of the legend below with its word, optionally followed
  by a qualifier (`Current (Intel targets only)`, `Legacy (COM automation)`,
  `Platform-specific (Windows/COM)`). The values in use are Current, Legacy,
  Platform-specific and Removed; no feature is marked Deprecated at present.
- **Grammar** - one or more EBNF productions (notation below). Reference shared
  productions (`Expression`, `TypeRef`, `Block`, `Ident`…) by name rather than
  re-deriving them; the canonical set lives in [Appendix B](B-lexical-grammar.md).
- **Semantics & parsing notes** - bullets covering, as applicable: parse context,
  disambiguation/conflict resolution, scope & name resolution, type rules,
  evaluation order, the diagnostics at the rule's boundary, and the target
  **AST node shape**.
- **Diagnostics in the text** - a code followed by text inside one pair of
  backticks is the compiler's line verbatim, with the names of the example
  (`E2010 Incompatible types: 'Integer' and 'Double'`) or the slots of the
  message (`'%s'`); a quote that leaves part of the line out starts or ends
  with `...`. A warning raised to an error keeps its number and changes its
  letter - `W1000` and `E1000` are one message (1.3.6);
  [Appendix C](C-diagnostics.md) lists the hints and warnings and indexes the
  error codes.

### EBNF notation

| Symbol | Meaning |
|--------|---------|
| `=` … `;` | production definition / terminator |
| `"abc"` | terminal (literal token / keyword) |
| `Foo` | non-terminal (defined elsewhere) |
| `[ x ]` | optional (0 or 1) |
| `{ x }` | repetition (0 or more) |
| `( x \| y )` | grouping / alternation |
| `?desc?` | informal terminal described in prose (e.g. `?digit?`) |
| `(* text *)` | comment inside a production |

Identifiers and reserved words compare case-insensitively; the spelling
written is kept (one hint, H2365, compares letter case).

## Status legend

| Badge | Meaning |
|-------|---------|
| ✅ Current | Supported and recommended |
| ⚠️ Legacy | Works, but superseded by a newer idiom |
| 🚫 Deprecated | Officially deprecated; avoid in new code |
| ❌ Removed | No longer compiles on current versions |
| 🧪 Platform-specific | Behaviour differs / existed only on some targets (e.g. mobile ARC) |

## Version shorthand

`1` `2` … `7`, `2005`-`2010`, `XE`-`XE8`, `10.0` Seattle, `10.1` Berlin,
`10.2` Tokyo, `10.3` Rio, `10.4` Sydney, `11` Alexandria, `12` Athens,
`13`/`13.1` Florence; `D1` ... `D7` abbreviate Delphi 1 ... Delphi 7 and a bare
`2009` or `XE2` the Delphi of that name. Full table in
[Appendix A](A-version-history.md).

---

## Status

All 20 chapters and appendices A-C are populated. Notes are being verified
against the compiler and corrected where it disagrees; a verified note carries
the provenance marker described under Primary sources.

---

## License

[MIT](LICENSE) © 2026 Oleksandr Skliar. See the disclaimer at the top of this
file regarding trademarks and the unofficial status of this specification.
