# 01 - Program Structure & Compilation

The outermost grammar: how source files are shaped (programs, units, packages),
how units import each other and scope names, and how compiler directives -
especially conditional compilation and includes - alter the token stream the
parser sees.

> ⚠️ This chapter governs the **directive pre-pass**. A correct parser cannot
> treat directives as comments: `{$IFDEF}`/`{$INCLUDE}` change which tokens
> exist. See [§B.2.2](B-lexical-grammar.md#b22-compiler-directives).

## Chapter grammar umbrella

```ebnf
SourceFile = Program | Unit | Package | Library ;

Program    = [ "program" [ QualifiedIdent ] [ "(" IdentList ")" ] ";" ]
             [ UsesClause ] ProgramBody "." ;       (* heading optional, 1.1.1 *)
Unit       = "unit" QualifiedIdent [ HintDirectives ] ";"
             InterfaceSection ImplementationSection
             ( InitSection | "end" ) "." ;
Library    = "library" [ QualifiedIdent ] ";" [ UsesClause ] ProgramBody "." ;
ProgramBody = Block | { DeclSection } "end" ;   (* main "begin" optional, 1.1.1 *)
Package    = "package" QualifiedIdent ";" [ RequiresClause ] [ ContainsClause ] "end" "." ;
```

---

## 1.1 Program & unit structure

### 1.1.1 The program file

| | |
|---|---|
| **Introduced** | Pascal (pre-1995) |
| **Deprecated** | - |
| **Status** | ✅ Current |

The main entry-point file (`.dpr`). Its `Block` body is the program's startup
code.

**Grammar**

```ebnf
Program     = [ "program" [ QualifiedIdent ] [ "(" IdentList ")" ] ";" ]
              [ UsesClause ] ProgramBody "." ;
ProgramBody = Block | { DeclSection } "end" ;       (* Block, DeclSection: B.12 *)
```

**Example**

```pascal
program Hello;
uses System.SysUtils;
begin
  Writeln('Hi');
end.
```

**Semantics & parsing notes**

- The legacy `(Input, Output)` program parameter list is accepted and ignored
  (dcc-verified, dcc64 37.0, probed 2026-10-02): plain
  identifiers, at least one, commas between - any names, a repeat
  (`(A, A)`), the program's own name, an escaped keyword (`&begin`) compile;
  `()`, a number, a dotted name, a reserved word, `Input: Text` and a
  trailing comma are E2029. The names declare nothing and refer to nothing:
  `program P(Foo); begin Foo := 1; end.` is E2003, and
  `program P(Input); var Input: Integer;` compiles. A `library` takes none
  (`library L(A);` is E2029 `';' expected but '(' found`).
- *The heading is optional, and so is the name inside it* (dcc64 37.0,
  2026-11-29): a file that starts at `uses`, at a declaration or at `begin`
  is a program (`begin Writeln(1); end.` alone compiles), and `program;`,
  `program (A);` and `library;` compile. Such a module has no name of its
  own: messages call it `PROGRAM` (`H2164 Variable 'X' is declared but never
  used in 'PROGRAM'`), and nothing qualifies its declarations - the file's
  name written as a qualifier is `E2003`. A heading that is written ends in
  `;` (`program P begin` is `E2029 ';' expected but 'BEGIN' found`). A
  unit's heading is required: a file that starts at `interface` is `E2029
  'UNIT' expected but 'INTERFACE' found`, and `unit;` is `E1038` (1.1.2).
- ⚠️ The file ends with `end.` - the trailing **`.`** terminates the compilation
  unit; tokens after it are ignored. Not even lexed for errors: a change
  note after `end.` with an apostrophe (`don't`) is no E2052, only `W1011
  Text after final 'END.' - ignored by compiler` - in a unit as in a
  program (probed, dcc64 37.0, 2026-10-15).
  What counts as text, and where the warning stands (dcc64 37.0,
  2026-11-13): spaces, line breaks,
  any control character (`#26` too) and `//` comments are not text - `end.
  // done` and a file of such lines after `end.` give no W1011. Anything
  else is: a word, a number, a `.`, a quote, a directive (`{$R+}`, a dead
  `{$IFDEF NOPE}x{$ENDIF}`), and also a `{ }` or `(* *)` comment alone. The
  warning is on the line where that FIRST element ends - a comment over
  lines 4 to 6 warns on 6, one left unclosed on the file's last line, a
  word on its own line; what follows it does not matter. A directive there
  is still read: an `{$IFDEF}` left open after `end.` is W1011 and then
  E2280. An `end.` an include supplies is followed by the rest of that
  include, then by the includer's text after the `{$I}`: `{$I wend.inc}`
  with `begin end.` in `wend.inc`, then `foo` on the program's line 3,
  warns on line 3 of the program.
- ⚠️ The program's name is declared in its global scope: a global of the same
  name is `E2004 Identifier redeclared` (see §1.1.2 for the whole rule).
- ⚠️ *The main `begin ... end` is optional in a program too, not only in a
  library (1.1.3):* `program P; var X: Integer; end.` compiles to an
  executable that does nothing - the declarations are followed directly by
  `end.`. A program header takes no hint directive (unlike a unit's,
  1.1.2): `program P deprecated;` and `library L platform;` are `E2029 ';'
  expected but identifier 'deprecated' found`. dcc64 37.0, 2026-10-30.
- *AST:* `Program { name, params, uses, block }`, `ProgramParams { names }`.

### 1.1.2 The unit file

| | |
|---|---|
| **Introduced** | Turbo Pascal / Delphi 1 |
| **Deprecated** | - |
| **Status** | ✅ Current |

A reusable compilation unit (`.pas`) with a public `interface` and a private
`implementation`, plus optional initialization/finalization.

**Grammar**

```ebnf
InterfaceSection      = "interface" [ UsesClause ] { InterfaceDecl } ;
ImplementationSection = "implementation" [ UsesClause ] { ImplDecl } ;
InterfaceDecl         = ConstSection | TypeSection | VarSection   (* ch.03, ch.02 *)
                      | ProcHeading { CallDirective } ";" { Directive [ ";" ] }
                                              (* a heading with no body, ch.06 *)
                      | ExportsClause ;                           (* 1.1.3 *)
ImplDecl              = DeclSection ;                             (* B.12 *)
InitSection           = "initialization" StatementList
                        [ "finalization" StatementList ] "end"
                      | "begin" StatementList "end" ;   (* legacy: begin..end as init *)
(* a unit with neither ends "implementation ... end." - Unit, chapter umbrella *)
```

**Example**

```pascal
unit Math.Utils;
interface
  function Square(X: Integer): Integer;
implementation
  function Square(X: Integer): Integer;
  begin Result := X * X; end;
initialization
  RegisterStuff;
finalization
  CleanupStuff;
end.
```

**Semantics & parsing notes**

- ⚠️ *Two-scope visibility:* names declared in `interface` are exported (visible to
  importers); names in `implementation` are unit-private. The name-resolution pass
  must model these as two nested scopes.
- ⚠️ *...but one scope for redeclaration.* An `implementation` declaration that
  takes an `interface` name is `E2004 Identifier redeclared` - a `var` beside an
  interface `var`, a `type` beside a `const`, a routine beside a `type`, a
  `label`, an enumeration value on either side (dcc64 37.0, probed 2026-09-27).
  Three kinds of pair compile: a routine's implementation or an overload the
  implementation adds (their mismatches are `E2037`/`E2267`, never `E2004`), a
  used unit's name on either side (`implementation uses B` beside an interface
  `var B`; an implementation `var B` hiding an interface `uses B`), and two
  types of different generic arity (`G<T>` beside `G`; two `G<T>` clash). A
  forward class declared in the interface cannot be completed in the
  implementation: `E2004` and `E2086`.
- *Forward completeness:* routines declared in `interface` must be defined in
  `implementation`; the interface declaration acts as an implicit forward.
- *What the interface takes:* constants, `resourcestring`s, types, variables,
  `threadvar`s, routine headings and `exports`; a `label` declaration there
  is `E2049 Label declaration not allowed in interface part`, while the
  implementation takes one (dcc64 37.0, 2026-11-29).
- `initialization`/`finalization` are reserved words; the legacy bare `begin … end`
  before `end.` is an older equivalent of `initialization`. It takes no
  `finalization` part: `begin S; finalization T; end.` is `E2029 'END'
  expected but 'FINALIZATION' found`. Nor is there a `finalization` without
  `initialization`: `implementation finalization S; end.` is `E2029
  Declaration expected but 'FINALIZATION' found` (dcc64 37.0, 2026-10-30).
  The two spellings compile to the same
  code, but not to the same `.dcu`: under `$D+ $L+` the section's line
  records differ (on one line with its statements too; the word's case and
  column do not matter), under `-$D- -$L-` the files are identical - a
  tool that reprints a unit keeps the word as written (dcc64/dcc32 37.0,
  probed 2026-09-29).
- ⚠️ *The unit's declared name must match its file name* (dotted names too:
  `unit MyProject.Unit1;` must live in `MyProject.Unit1.pas`) - dcc-verified,
  dcc32 37.0: a file `Foo.pas` containing `unit Bar;` fails with
  `E1038 Unit identifier 'Bar' does not match file name`, and any program that
  `uses` it fails to build at all (`F2063 Could not compile used unit`). It
  does NOT apply to a program, a library or a package: `program
  Zed;` in `Q.dpr` builds `Q.exe`, `library Zed;` in `Q.dpr` builds `Q.dll`,
  and `package Zed;` in `Q.dpk` builds `Q.bpl` beside `Zed.dcp` (the `.dcp`
  takes the package's name, which a `requires` clause names) - dcc64 37.0,
  probed 2026-10-11. A rename of such a header obliges no file rename.
- ⚠️ *The module's own name is declared in its global scope - when that name
  is ONE identifier.* A unit-level declaration spelled like the unit's name is
  `E2004 Identifier redeclared`, in the `interface` and the `implementation`
  section alike and case-insensitively (`unit U; ... var u: Integer;` fails):
  `var`, `threadvar`, `const`, `resourcestring`, a non-generic `type`, a
  routine (both of its headers report), an enumeration value. A program's and
  a library's name work the same way (`program P; var P: Integer;` fails).
  What compiles is everything in a NESTED scope - a routine's local `var`,
  `const` or `type`, a parameter, a class or record field, method or property,
  a generic type parameter - and two module-level shapes: a GENERIC type
  (`type U<T> = class end;` in unit `U`: the declared name carries its arity),
  and anything in a unit with a DOTTED name, which is no single identifier
  (`unit NS.U;` compiles `var U`, `var NS` and `type U = class end`;
  `unit NS.Sub.U;` compiles `var Sub`). The name stays usable as a qualifier
  of the unit's own names (`U.P` in U's initialization). dcc-verified, dcc64
  37.0, 2026-09-27. Such a qualifier reaches the IMPLEMENTATION's declarations
  made so far as well as the interface's, and never a member of the enclosing
  type: `Xq.Own.QoHash(1, 2)` in a method of a class with its own `QoHash`
  calls an implementation-only routine, `Xq.Own.QoVer` an implementation
  constant past a same-named static method (Vcl.Graphics'
  `Vcl.Graphics.GetHashCode(ResData, ResDataSize)`, System.Character's
  `System.Character.UnicodeDataVersion` - dcc64 37.0, 2026-10-08). This is the other side of §1.2.1's hiding rule: a
  declaration may hide a USED unit's name, never its own module's.
- *Hint directives on the heading* (`unit U deprecated;`) and the warning a
  `uses` entry then gets: 1.2.1.
- *AST:* `Unit { name, interfaceDecls, implDecls, init?, final? }`.

### 1.1.3 Library & package files

| | |
|---|---|
| **Introduced** | `library` D1; `package` D3 |
| **Deprecated** | - |
| **Status** | ✅ Current |

`library` builds a shared library (DLL/.so/.dylib); `package` is a Delphi-specific
bundle of units (BPL).

**Grammar**

```ebnf
Library        = "library" [ QualifiedIdent ] ";" [ UsesClause ] ProgramBody "." ;
Package        = "package" QualifiedIdent ";" [ RequiresClause ] [ ContainsClause ] "end" "." ;
ExportsClause  = "exports" ExportEntry { "," ExportEntry } ";" ;
ExportEntry    = QualifiedIdent [ "(" FormalParams ")" ]          (* FormalParams: ch.06 *)
                 [ "index" ConstExpr ] [ "name" ConstExpr ] [ "resident" ] ;
RequiresClause = "requires" QualifiedIdent { "," QualifiedIdent } ";" ;
ContainsClause = "contains" ContainsEntry { "," ContainsEntry } ";" ;
ContainsEntry  = QualifiedIdent [ "in" StringLiteral ] ;   (* uses-like paths *)
```

**Semantics & parsing notes**

- `exports` (reserved word) lists routines exposed from a library, with directive
  modifiers `index`/`name` (directives, B.4.2).
- ⚠️ *`exports` is also legal inside a **unit*** (interface or implementation
  section) - the entries take effect when the unit is linked into a library. The
  RTL uses this (`System.Internal.MachExceptions.pas`). The parser must accept
  `ExportsClause` as a declaration in units, not only in library files.
- *Entry clauses (dcc64 37.0, probed 2026-10-01):* `index`, `name` and `resident` come in THAT order only, each at most once - `Q name 'a' index 3`, `Q resident name 'a'`, a repeated `name` / `index` / `resident` are all E2029 (", or ; expected"). `name` and `index` take any constant expression (`name 'a' + 'b'`, a named constant); an overload is picked by a parameter list - `P(A: Integer) name 'a'` (parameter NAMES are required: `P(Integer)` is E2067) - and the same routine may be exported twice under two names. An entry may be a bare `Q;`.
- ⚠️ *A library may omit the main `begin`-block entirely:*
  `library X; ... exports Foo name 'Test'; end.`;
  so may a program (1.1.1).
- *Where `exports` may stand, and what it names* (dcc64 37.0, 2026-10-30): at the global level of a library, of a unit,
  and of a PROGRAM too (`program P; procedure Q; ... exports Q; begin end.`
  compiles); inside a routine it is `E2191 EXPORTS allowed only at global
  scope`. An entry is a routine's name, unit-qualified if wanted (`exports
  UExp.Q name 'q1';` compiles); a class's static class method is not
  exportable - `exports TK.S` is `E2276 Identifier 'TK' cannot be exported`.
- `requires`/`contains` are package-only clauses: `requires` names other
  PACKAGES (semantic analysis must not resolve them as units; their `.dcp`
  files are, transitively, where a unit with no source and no `.dcu` is
  found - 1.2.2), dotted names
  included - `requires rtl, Nope.Sub.Pkg;` parses and fails only on the
  lookup (`E2202 Required package 'Nope.Sub.Pkg' not found`, reported as
  Fatal), while a string there is `E2029 Identifier expected but string
  constant found` (dcc64 37.0, 2026-10-30); `contains` names
  units and - like a program's `uses` - may bind each to a source path with
  `in 'path'` (dcc-verified: the RTL's own BuildWinRTL.dpk,
  `System.SysUtils in 'sys\System.SysUtils.pas'`). A `.dpk`'s contains-list is
  therefore a full uses-like dependency graph, analyzable like a program's.
- *A package file is its heading and the two clauses, nothing else* (dcc64
  37.0, 2026-11-29): `requires` first, then `contains`, each at most once
  and each optional - `package P; end.` and a package with `contains` alone
  compile. `contains` before `requires`, a second `requires` or `contains`,
  a `uses` clause, a declaration (`const X = 1;`) and a `begin` are each
  `E2029 'END' expected but ... found`.
- *AST:* `Library` / `Package`.

---

## 1.2 Units, uses & namespaces

### 1.2.1 The `uses` clause

| | |
|---|---|
| **Introduced** | Turbo Pascal / D1; `in 'file'` form D-early |
| **Deprecated** | - |
| **Status** | ✅ Current |

Imports other units; may appear once in the `interface` and once in the
`implementation` section (and in a program/library).

**Grammar**

```ebnf
UsesClause = "uses" UsesEntry { "," UsesEntry } ";" ;
UsesEntry  = QualifiedIdent [ "in" StringLiteral ] ;   (* "in" path used in .dpr *)
```

**Example**

```pascal
uses
  System.SysUtils, System.Classes,
  MyUnit in 'src\MyUnit.pas';
```

**Semantics & parsing notes**

- ⚠️ *Resolution-order significance:* when the same identifier is exported by
  multiple used units, the **last unit in the `uses` list wins**. The
  name-resolution pass must preserve `uses` order.
- *Interface vs. implementation uses - circularity:* a cycle made only of
  INTERFACE `uses` is fatal, `F2047 Circular unit reference to 'UC1'`
  (UC1's interface uses UC2, UC2's interface uses UC1); the same cycle
  closed through an `implementation` uses compiles (UC3's interface uses
  UC4, UC4's implementation uses UC3). dcc64 37.0, 2026-10-30. It is reported
  once, at the entry that closes the cycle in compile order - from `program
  Circ; uses UC1;` that is UC2's `uses UC1` (`UC2.pas(3)`), not UC1's `uses
  UC2`. A unit naming itself is F2092, not this.
- *One clause per section, right after its header:* a second `uses`, and a
  `uses` after a declaration (`program P; const A = 1; uses X;`), is `E2029
  Declaration expected but 'USES' found` (dcc64 37.0, 2026-10-30).
  ⚠️ It is the one error the clause gives: dcc skips the clause through its
  `;`, over as many lines as it takes, and does not use its units - `uses
  NoSuchUnit;` there is no F1026, and a name of a unit listed only there is
  `E2003 Undeclared identifier` (`uses System.Classes;` after a constant,
  then `var L: TList;`). The same in a unit's interface and implementation
  (dcc64 37.0, 2026-11-20).
- *Only ANOTHER unit can be used.* A unit naming itself is `F2092 Program or
  unit 'a1' recursively uses itself`; a program file found under the name is
  compiled as a unit and fails (`E2029 'UNIT' expected but 'PROGRAM' found`,
  then `F2063`) - and from a unit the program itself uses, dcc64 37.0 stops
  at `F2084 Internal Error`; `System` and `SysInit` are `E2004` (§1.2.4's
  implicit units) - dcc64 37.0,
  2026-10-13.
- ⚠️ *The interface section sees its own `uses` only.* A name in the
  interface resolves through the interface clause even when an
  implementation-used unit, listed later, declares it too: with
  `interface uses UA; var G: TFoo; H: TGen<Integer>; type TD =
  class(TFoo)` and `implementation uses UB`, both units declaring `TFoo`
  and `TGen<T>`, `G`, `H` and `TD`'s ancestor are UA's. In the
  implementation both clauses are visible, the implementation's first
  (§3.3.2 step 6). The real shape: `interface uses Vcl.Graphics` (the class
  `TBitmap`) beside `implementation uses Winapi.Windows` (the record
  `TBitmap = tagBITMAP`).
- A unit named twice - in both clauses, or twice in one - is `E2004
  Identifier redeclared` at the second entry. dcc64 37.0, probed 2026-10-12.
- The `in 'file'` form binds a unit name to a source path - in a program's
  or a library's `uses` (`.dpr`) and in a package's `contains` (1.1.3); in a
  unit's `uses` it is `E2029 ',' or ';' expected but 'IN' found` (dcc64
  37.0, 2026-10-30). The path is one string literal in any spelling of B.6 -
  `in 'U'#117'.pas'`, `in #85'.pas'`, a multiline literal - and not a
  constant expression: `in 'U' + '.pas'` is `E2029 ',' or ';' expected but
  '+' found` (dcc64 37.0, 2026-11-29).
- The unit a file of an `in` clause declares must be the clause's name:
  `uses foo in 'bar.pas'` over `unit bar` is `F2085 Unit name mismatch:
  'foo' 'bar'`, fatal, with no position; a file whose unit name differs
  from its own file name is E1038 first (1.1.2), then `F2063` (dcc64 37.0,
  2026-11-29).
- ⚠️ *A declaration may be spelled like a used unit's name:* it is legal,
  not E2004. An undotted entry is an identifier (§1.2.3), and a declaration
  of its name HIDES the bare unit name from that point on (dcc64 37.0:
  `uses B; var B: Integer;` compiles). A dotted entry's last segment is no
  identifier at all, so a declaration spelled like it hides nothing: `uses
  System.SysUtils; type SysUtils = Integer;` compiles and
  `System.SysUtils.TBytes` still works, while `SysUtils.TBytes` without the
  declaration is `E2003 Undeclared identifier: 'SysUtils'` even under
  `-NSSystem` (probed 2026-10-12). The RTL relies on
  it: Winapi.WinSock2 declares `QOS = _QualityOfService` while using
  Winapi.Qos. The module's OWN name is the exception - redeclaring it is E2004
  (§1.1.2).
- ⚠️ *A unit's heading may carry hint directives, and a `uses` entry
  naming such a unit is their use*: W1006 `Unit '%s' is deprecated`, W1004
  `... is specific to a library`, W1005 `... is specific to a platform`,
  W1007 `... is experimental` ([C.2.5-C.2.8](C-diagnostics.md)).
  dcc64 37.0, 2026-11-27.
  - *The heading.* `unit U deprecated;`, any of the four words, several
    with no `;` between (`unit U platform deprecated 'text' platform;`);
    a second run after the `;` is `E2029 'INTERFACE' expected`. A
    `deprecated 'text'` is accepted and never printed. A program or library
    heading takes none (1.1.1).
  - *Every entry, one message per directive.* The interface's `uses`, the
    implementation's, a program's and a library's, with or without `in
    '...'`; each using module reports its own entry, whoever else uses the
    unit. Nothing else is a use: a name qualified by the unit (`U.Foo`)
    adds no message, and the unit's symbols are not marked by its heading.
  - *The name printed is the unit's own heading's*, in its spelling and in
    full: `uses U02B in 'u02b.pas'` over `unit u02b` prints `'u02b'`, a
    dotted unit its dotted name (`'ns.u06a'`).
  - *Line and state.* The message stands on the line of the token AFTER the
    unit's name - the name's own line in `U,` and `U in 'f.pas',`, the
    next line when the `,` / `;` / `in` starts it - and answers to the
    state AT the name: `{$WARN UNIT_DEPRECATED OFF} U {$WARN UNIT_DEPRECATED
    ON},` is silent, `U {OFF}, {ON}` reports.
  - *A unit carrying a kind is silent about that kind inside*: no W1006 for
    the deprecated units a deprecated unit uses, no W1000 for the deprecated
    symbols it uses (2.5.2); the other kinds report.
  - A `.dcu` keeps the heading's directives (and the heading's spelling of
    the name): the entry reports the same without the source.
- *AST:* ordered `uses[]` per section, each `{ qualifiedName, path? }`.

### 1.2.2 Dotted (namespaced) unit names

| | |
|---|---|
| **Introduced** | Delphi XE2 (namespaces); concept earlier on .NET |
| **Deprecated** | - |
| **Status** | ✅ Current |

Unit names may be dotted (`System.SysUtils`); the leading segments form a
**namespace** prefix that can be defaulted via project "unit scope names".

**Semantics & parsing notes**

- ⚠️ A dotted name is **one unit identifier**, not member access - `System.Classes`
  is the unit `System.Classes`, parsed as a `QualifiedIdent` in `uses`. In a
  reference `A.B.C`, which leading segments are the unit is decided by
  1.2.3's rule.
- *Unit scope names* (a project setting) let `Classes` resolve to `System.Classes`
  implicitly. This is configuration the resolver consults; the parser just records
  the dotted name.
- *Unit aliases* (dcc `-A` / project setting `DCC_UnitAlias`, e.g.
  `WinTypes=Winapi.Windows`) rewrite a `uses` name to a different real unit
  BEFORE any file/namespace resolution runs - a whole-name match, applied at
  most once (aliases do not chain). Distinct from unit scope names: an alias
  changes WHICH unit a name means; a unit scope name only supplies a missing
  namespace prefix for a name that would otherwise be ambiguous/unqualified.
- ⚠️ A unit scope name is tried against the name **as spelled, dotted or not**
  - it is not restricted to unqualified names. `uses Generics.Collections` with
  `-NSSystem` resolves to `System.Generics.Collections` (dcc-verified).
- Prefixes are tried only **after** the as-spelled lookup fails, so a dotted
  name that does name a real unit (`Vcl.Forms`) is never captured by a prefix.

**Resolution order for a `uses` name**

1. Explicit `in '<path>'`, if present.
2. Unit alias (`-A`), whole-name, once.
3. As spelled: `<dotted-name>.pas`.
4. Each unit scope name in order: `<scope>.<name-as-spelled>.pas`.

⚠️ **The program's `in` path locates the unit for every importer, through
every spelling that reaches it.** A unit the program file names with
`X in 'path'` (or the project's file list names) IS that file for the whole
project, and each candidate spelling of steps 2-4 is checked against those
units before the file lookup for that candidate: with
`Acme.Forms in 'patched\Acme.Forms.pas'` in the program and another
`Acme.Forms.pas` on the search path, a unit writing `uses Forms` under
`-NSAcme` compiles against the patched copy, `uses Foo.Bar` under `-NSAcme`
reaches a pinned `Acme.Foo.Bar` with no `Foo.Bar` anywhere, and `uses Foo`
under `-AFoo=Acme.Forms` reaches the pinned copy too. The order still holds:
an EARLIER candidate with a file of its own wins over a later one that is
pinned - with `Forms.pas` on the search path, `uses Forms` is that unit and
the pinned `Acme.Forms` is not reached (dcc64 37.0, probed 2026-10-10).

A name no step resolves is fatal: `F2613 Unit 'X' not found.`, from a
program's `uses` and from a unit's alike. `F1027 Unit not found: 'System' or
binary equivalents (.dcu)` is said of `System` alone, when the search path
does not hold it (dcc64 / dcc32 37.0, 2026-11-29).

⚠️ **A unit may exist only inside a package's `.dcp`, and is then found only
through a LINKED package.** A `.dcp` holds the compiled units of a package
(the IDE's `designide.dcp` holds `DockForm`, `DesignIntf`, `ToolsAPI`, with
no `.pas` or `.dcu` of them anywhere in the install). dcc takes a unit from
one when the package is linked: named in the `requires` of the package being
compiled, or in a program's runtime packages (`-LU`, `DCC_UsePackage`), and
`requires` reaches transitively - each `.dcp` lists its own. A `.dcp` merely
lying on the search path is not consulted. And a linked package's unit wins
over a `.pas` of the same name on the search path. dcc64 37.0, 2026-11-18,
with `lib\win64\release` on `-U`:

- `program P1; uses DockForm;` - `F2613 Unit 'DockForm' not found.`; with
  `-LUdesignide` it compiles.
- `package PkgP; requires designide; contains PkgU;` (PkgU uses DockForm)
  compiles; the same with `requires rtl` is F2613 at PkgU's `uses`.
- `IDEImageResourcesContainer` lives only in `DesignIDEResources.dcp`, which
  `designide` requires: `requires designide` alone and `-LUdesignide`
  both reach it.
- With `Vcl.Samples.Gauges.pas` (declaring `OnlyLocal`) on `-U` and
  `-LUVclSmp`, `WriteLn(OnlyLocal)` is `E2003`: the unit came from
  `VclSmp.dcp`. Without `-LU` the local `.pas` is the unit.

#### Where the default lists come from

⚠️ **The compiler has no built-in unit scope names or aliases.** They come
from its configuration - the command line, the project - and not from dcc:
with `--no-config` and the library directory on `-U`, `uses System.SysUtils`
compiles, and `uses SysUtils`, `uses WinTypes` and `uses
Generics.Collections` are each `F2613 Unit '...' not found.` The compiler's
own configuration file (`dcc64.cfg` beside it) carries the library path and
a few aliases and no scope names: plain `dcc64` reads `uses WinTypes` as
`Windows` (`F2613 Unit 'Windows' not found.`) and finds no `SysUtils` (dcc64
37.0, 2026-11-29).

The IDE builds both lists in two groups - a platform-neutral base plus a
Windows-conditioned group that comes first (unit scope names as written into a
new project's `.dproj`; aliases in `CodeGear.Common.Targets`):

| | Windows-only group | Base group (all platforms) |
|---|---|---|
| **Unit scope names** | `Winapi`, `System.Win`, `Data.Win`, `Datasnap.Win`, `Web.Win`, `Soap.Win`, `Xml.Win` | `Vcl`, `Vcl.Imaging`, `Vcl.Touch`, `Vcl.Samples`, `Vcl.Shell`, `System`, `Xml`, `Data`, `Datasnap`, `Web`, `Soap` |
| **Unit aliases** | `WinTypes`/`WinProcs` → `Winapi.Windows`; `DbiTypes`/`DbiProcs`/`DbiErrs` → `BDE` | `Generics.Collections` → `System.Generics.Collections`; `Generics.Defaults` → `System.Generics.Defaults` |

The two settings differ in how a project's own entry combines with the default:

- `DCC_Namespace` **replaces** - the project states the whole list (its own
  `.dproj` text appends `$(DCC_Namespace)`, so what the project writes is what
  the compiler gets).
- `DCC_UnitAlias` is **prepended** to the defaults, not substituted. The default
  aliases therefore apply even to a project that declares its own.

### 1.2.3 Qualified name resolution

| | |
|---|---|
| **Introduced** | Pascal; expanded with namespaces XE2 |
| **Deprecated** | - |
| **Status** | ✅ Current |

A reference may be qualified `Unit.Symbol` (or `Namespace.Unit.Symbol`) to
disambiguate.

**Semantics & parsing notes**

- ⚠️ The dotted-name ambiguity is real: `A.B.C` could be unit `A.B` member `C`,
  unit `A` member `B` member `C`, or namespaced unit `A.B.C`. The rule: the
  HEAD identifier is looked up like any other name (3.3.2; the third bullet
  below); when nothing nearer than the unit level takes it, the LONGEST
  dotted prefix that spells a unit qualifier - a `uses` entry as written,
  `System`, `SysInit`, the unit's own name - is the unit, and the rest are
  members. With units `A` (a record variable `B` with a field `C`) and `A.B`
  (a constant `C`) both used, in either order, `A.B.C` is the constant; with
  `A` alone used it is the field; and a local variable `A` takes the name
  from both (dcc64 37.0, 2026-11-29). Keep the raw dotted token list on the
  AST so the resolver can re-segment.
- ⚠️ *A unit qualifies by the name WRITTEN in the `uses` entry - whole, never
  its last segment.* An undotted entry is an identifier in the outermost scope:
  with `uses Log` (resolved by `-NS Ns` to `Ns.Log`), `Log.Tail` qualifies and
  `Log('a')` is E2029 - the unit name hides the unit's own routine `Log`. A
  dotted entry declares no single identifier at all: with `uses Ns.Log`,
  `Log('a')` calls the routine and `Log.Tail` is E2035 (the routine, called
  short of its argument); with `uses Ns.Other`, `Other.F` and a bare `Other` are
  E2003; with `uses System.SysUtils`, `SysUtils.IntToStr` is E2003; in unit
  `Ns.Own`, `Own.G` is E2003 while `Ns.Own.G` compiles. A namespace-resolved
  entry does not qualify by its resolved name either: `uses B.C` resolved by
  `-NS A` to `A.B.C` takes `B.C.T`, and `A.B.C.T` is E2003 - except under
  `System`, which is a unit itself: with `uses SysUtils`, `System.SysUtils.
  IntToStr` compiles. dcc64 37.0, probed 2026-10-01.
- ⚠️ *A unit qualifier's FIRST segment is looked up like any other name, so
  every name that outranks a used unit hides it there* - not only a local
  or a declaration of the unit itself: in a method, a member of the class or
  of an ancestor declared in ANOTHER unit (`TDer = class(TBase)`, TBase with
  a method `QLib2`: `QLib2.GV` in TDer's method is `E2018 Record, object or
  class type required`, the same text compiles in a plain routine of the
  unit); in a `with` body, a target's member (5.7: `with B do QLib2.GV` is
  E2018); and the head of a DOTTED entry too - with `uses Winapi.Windows`, a
  field named `Winapi` makes `Winapi.Windows.GetCurrentProcess` in the
  class's method E2018. dcc64 37.0, probed 2026-10-03.
- ⚠️ *What a unit qualifier reaches* (dcc-verified, dcc64 37.0, probed
  2026-10-02): the unit's interface, and a missing member is
  `E2003 Undeclared identifier` on the MEMBER - `System.Missing`,
  `ThisUnit.Missing`, `System.SysUtils.Missing`, a type `System.TMissing`, an
  ancestor `class(System.TMissing)`, a call `System.Missing(1)` - in a
  method body, a type declaration and a with body alike, once the name is
  the unit's: `UPr.Missing2` in a class with no member named UPr,
  `F: UPr.TMissing` in a class, `with R2 do UPr.Missing3` over a record with
  no such field are each E2003, while an inherited field `UPr` (in a
  method's body) or a with target's (in its body) takes the name, so
  `UPr.Count` is that field's (dcc64 37.0, 2026-11-13). Beyond the
  interface: every intrinsic qualifies by `System` (`System.Length(S)`,
  `System.SizeOf(I)`, `System.Write(1)`, `System.Exit`, `System.Halt`,
  `System.Integer(1)`, `System.Pointer(nil)` all compile), the keyword types do
  (`System.string`, `System.file`), and a unit qualifying itself reaches its
  implementation too (`ThisUnit.ImplVar` from a routine below the variable
  compiles).

### 1.2.4 Implicit units (`System`, `SysInit`)

| | |
|---|---|
| **Introduced** | Turbo Pascal (`System`); `SysInit` early 32-bit Delphi |
| **Deprecated** | - |
| **Status** | ✅ Current |

Every unit's interface scope is seeded with **two** units it never names in a
`uses` clause: `System` and `SysInit`.

**Semantics & parsing notes**

- `System` is the well-known case (every RTL/VCL identifier not otherwise
  qualified - `TObject`, `Integer`, `sLineBreak`, ... - resolves through it).
  Less obvious: `SysInit` gets the exact same treatment, silently, for a
  smaller set of linker/startup globals - `HInstance`, `ModuleIsLib`,
  `ModuleIsPackage`, `DllProc`, and a few more (`rtl/sys/SysInit.pas`). RTL
  code (`System.Classes.pas`'s `InternalReadComponentRes`, among others)
  reads `HInstance` bare with no `uses SysInit` anywhere in the file.
- dcc-verified: a unit with an **empty** `uses` clause (or none at all) still
  compiles a function body that reads `HInstance` or `ModuleIsLib`. Naming
  either unit explicitly (`uses System;` / `uses SysInit;`) is itself a
  compile error - `E2004 Identifier redeclared` - the same failure
  for both.
- Neither unit implicitly uses itself, and `SysInit` does not implicitly gain
  `System` some OTHER way than every other unit does - it has no `uses`
  clause of its own and relies on the same blanket `System` seeding.
- Both are last-resort scopes: a name that no local scope and no `uses`
  entry declares is looked up in `System` first, then in `SysInit`, before
  it is undeclared - a plain reference and an inherited-member lookup
  inside a method body alike.
- Both names also QUALIFY with no `uses` entry: `SysInit.HInstance` is
  written exactly like `System.TObject` - Vcl.Dialogs and FMX.Dialogs.Win
  pass `SysInit.HInstance` where a with target's field `hInstance` hides the
  bare name, and Vcl.Controls' `TDragObject.Instance` returns it (both ship
  and compile with dcc64 37.0). The qualifier is no symbol of the unit: `SysInit`
  there is a unit name, like `System` and the unit's own name.
- ⚠️ *`System.` qualifies COMPILER INTRINSICS too, though nothing declares
  them* - the rule is 1.2.3's ("What a unit qualifier
  reaches"; `System.Delete(S, 1, 1)` and `System.Inc(N)` compile too, dcc32
  37.0). It is routinely used to reach the intrinsic past a member of the same name
  (`System.Delete` inside a class that has its own `Delete`, as
  `System.WideStrings` does). So the `System` qualifier's namespace is the
  unit's interface PLUS the compiler-provided names, not just what
  `System.pas` textually declares.
- *AST:* no node - this is pure resolver seeding, invisible in the parse
  tree; a `uses[]` list never gains a `System`/`SysInit` entry.

---

## 1.3 Compiler directives

### 1.3.1 Switch & parameter directives

| | |
|---|---|
| **Introduced** | Turbo Pascal / D1 |
| **Deprecated** | - |
| **Status** | ✅ Current |

Short toggles (`{$X+}`/`{$X-}` or long `{$OPTIMIZATION ON}`) and parameter
directives that set compiler options.

**Grammar**

```ebnf
SwitchDirective = "{$" SwitchGroup "}" | "{$" LongSwitch "}" ;
SwitchGroup     = SwitchItem { "," SwitchItem }
                  [ "," ( LongSwitch | ?a parameter directive? ) ] ;
SwitchItem      = SwitchLetter ( "+" | "-" )
                | "A" ( "1" | "2" | "4" | "8" | "16" ) | "Z" ( "1" | "2" | "4" )
                | "D" ( "0" | "1" | "2" ) | "YD" ;
SwitchLetter    = "A" .. "Z" ;
LongSwitch      = LongOption ( "ON" | "OFF" | Value ) ;
LongOption      = ?a directive's long name - the tables below? ;
Value           = ?the directive's own argument: ALIGN 8, MINENUMSIZE 4, APPTYPE CONSOLE? ;
(* Every directive production of 1.3 stands for both spellings of B.2.2,
   "{$ ... }" and "(*$ ... *)". Letters, names and state words are
   case-insensitive: {$r+,q+}, {$optimization On}. *)
```

**Semantics & parsing notes**

- Many switches change **semantics** the type-checker depends on:
  `{$BOOLEVAL}` (short-circuit, ch.04), `{$WRITEABLECONST}`/`{$J}` (ch.03),
  `{$SCOPEDENUMS}` (ch.02), `{$POINTERMATH}`/`{$TYPEDADDRESS}` (ch.04),
  `{$M}`/RTTI, `{$ALIGN}`/packing (ch.09), and `{$MINENUMSIZE n}`/`{$Z}` -
  ⚠️ the latter changes the **storage size of enumerated types** (interop headers
  set `{$MINENUMSIZE 4}`). The state at a position is the linear option state
  described below.
- *The forms* (dcc64 37.0, 2026-11-29):
  - *Switch or parameter.* A letter is a switch when `+` or `-` (or its
    digit) follows it IMMEDIATELY; with anything else after it, it is the
    parameter directive of the same letter: `{$I+}` sets IOCHECKS and `{$I
    -}` names an include (`F1026 File not found: '-.pas'`), `{$R +}` a
    resource (`E1026 File not found: '+.RES'`), `{$L +}` an object file
    (`'+.OBJ'`); `{$M+}` beside `{$M 16384,1048576}`, `{$D+}` beside `{$D
    'text'}`. A digit takes no blank either (`{$A 8}`, `{$Z 4}`: `E1030
    Invalid compiler directive: '$A 8'`; the long forms `{$ALIGN 8}`,
    `{$MINENUMSIZE 4}` do), and only the digits of the grammar exist
    (`{$A3}`, `{$A32}`, `{$Z3}`, `{$Z8}`, `{$D3}`, `{$B1}`, `{$YX}`: E1030).
    A letter with no parameter form and a blank after it is accepted and
    changes nothing (`{$B +}`).
  - *A group* is items joined by commas with no blank: `{$R+,Q+}` sets
    both. `{$R+, Q+}` is `E1030 Invalid compiler directive: '$ '`, `{$R-,}`
    and `{$Q+,R}` are E1030 too; whatever else follows an item ends the
    directive unread - `{$R+ ,Q+}` and `{$R+junk}` set R alone. The LAST
    item may be a long form or a parameter directive: `{$R+,OVERFLOWCHECKS
    ON}` sets both, `{$R-,I file.inc}` includes the file.
  - *A long form takes one option and needs its word.* What follows the
    state word is ignored: `{$RANGECHECKS ON,Q+}` and `{$RANGECHECKS OFF,
    OVERFLOWCHECKS OFF}` change R alone. `{$RANGECHECKS}`, `{$RANGECHECKS
    +}` and `{$RANGECHECKS+}` are `E1030 Invalid compiler directive:
    'RANGECHECKS'`, and so is a word the option does not take
    (`{$MINENUMSIZE ON}`, `{$APPTYPE BOGUS}`).
  - *An unknown directive is an error, not a comment*: `{$FOOBAR}` in live
    text is `E1030 Invalid compiler directive: 'FOOBAR'`; in a skipped
    branch it is not read (1.3.2).
- *The letters.* Every letter `A` .. `Z` is a switch: its `+` and `-` forms
  compile and `{$IFOPT}` reads it. Their long forms, and the state a unit starts in
  with no configuration, on every target (dcc64 37.0, 2026-11-29):

  | Letter | Long form | Start |
  |---|---|---|
  | `A` | `ALIGN` (`ON`, `OFF`, 1, 2, 4, 8, 16; ch.09) | on |
  | `B` | `BOOLEVAL` (ch.04) | off |
  | `C` | `ASSERTIONS` | on |
  | `D` | `DEBUGINFO` | on |
  | `G` | `IMPORTEDDATA` | on |
  | `H` | `LONGSTRINGS` | on |
  | `I` | `IOCHECKS` | on |
  | `J` | `WRITEABLECONST` (3.2.2) | off |
  | `L` | `LOCALSYMBOLS` | on |
  | `M` | `TYPEINFO` (19.1.1); `{$METHODINFO ON}` reads as `M+` too, and `{$TYPEINFO OFF}` does not take that back | off |
  | `O` | `OPTIMIZATION` | on |
  | `P` | `OPENSTRINGS` (6.2.2) | on |
  | `Q` | `OVERFLOWCHECKS` | off |
  | `R` | `RANGECHECKS` | off |
  | `S` | `STACKCHECKS` | off |
  | `T` | `TYPEDADDRESS` (4.8) | off |
  | `U` | `SAFEDIVIDE` | off |
  | `V` | `VARSTRINGCHECKS` | on |
  | `W` | `STACKFRAMES` | off |
  | `X` | `EXTENDEDSYNTAX` | on |
  | `Y` | `REFERENCEINFO`, `DEFINITIONINFO` (`{$YD}`) | on |
  | `Z` | `MINENUMSIZE` (1, 2, 4 - no `ON` / `OFF`; ch.02) | off |
  | `E`, `F`, `K` | none | off |
  | `N` | none | on |

  Long forms that take `ON` / `OFF` and move no letter: `DENYPACKAGEUNIT`,
  `EXCESSPRECISION`, `EXTENDEDCOMPATIBILITY`, `FINITEFLOAT`,
  `HIGHCHARUNICODE`, `HINTS`, `IMPLICITBUILD`, `INLINE`, `LEGACYIFEND`,
  `OBJEXPORTALL`, `OLDTYPELAYOUT`, `POINTERMATH`, `REALCOMPATIBILITY`,
  `SCOPEDENUMS`, `STRINGCHECKS`, `STRONGLINKTYPES`, `VARPROPSETTER`,
  `WARNINGS`, `WEAKLINKRTTI`, `ZEROBASEDSTRINGS`. `DESIGNONLY` and `RUNONLY`
  are `E2224 $DESIGNONLY and $RUNONLY only allowed in package unit`
  elsewhere.
- ⚠️ *Where each switch is read.* A switch that changes a name or a type is
  read at one position of the construct it governs, not at its
  declaration's in general (probed, dcc64 37.0, 2026-11-13):

  | Switch | What it changes | Read at |
  |---|---|---|
  | `{$T}` / `{$TYPEDADDRESS}` | `@X` is a `^T` of X's type, two typed pointers of one base meet (4.8, 10.1.2) | the `@`; for two pointer variables the statement |
  | `{$J}` / `{$WRITEABLECONST}` | a typed constant is a variable (3.2.2): a `var` parameter takes it - `F(TC)` binds `F(var A: Integer)` over `F(A: Int64)`, under `{$J-}` the Int64 one, and a lone `var` one is `E2197 Constant object cannot be passed as var parameter` | the first token of the constant's type: `const T: {$J+} Integer {$J-} = 5` and `const T {$J+}: Integer {$J-} = 5` are variables, `const T {$J+}: {$J-} Integer = 5` and `const T: Integer = {$J+} 5;` are not; the use decides nothing (`{$J+} G(TD)` of a `{$J-}` TD is E2197) |
  | `{$P}` / `{$OPENSTRINGS}` | a `var S: ShortString` parameter is an open string (6.2.2); under `{$P-}` it takes a ShortString alone - `O1(S10)` for a `string[10]` binds `O1(const S: string)` (W1057) over it; a forward declaration and its body read under different states are two signatures (`E2254`, `E2065`) | the token after the parameter's type: `(var S {$P-}: ShortString {$P+})` is open, `(var S: {$P+} ShortString {$P-})` is not |
  | `{$X}` / `{$EXTENDEDSYNTAX}` | under `{$X-}` a function has no implicit `Result` - the name is the enclosing scope's (a local `var Result` is no `E2004`, a field `Result` of the method's class is the field) or `E2003`, a function call as a statement is `E2014 Statement expected, but expression of type 'Integer' found` (a function method's, `inherited M;` of a function method's and a function-typed procedural variable's too; a constructor's not), and a zero-based character array no longer converts to PChar (`PC := A`, `G(A)` for `G(P: PChar)`: `E2010`); PChar arithmetic, `PC := 'x'`, `S := PC`, `S := A` and Writeln of a PChar stay | `Result`: the function's body's first token, its first declaration or its `begin` - a function literal's too, and a nested routine its own (`function F: Integer; {$X-} stdcall; {$X+} begin Result := 1` compiles); the call statement and the conversion: the token after the expression (`F1(3) {$X-};` is E2014, `PC := {$X+} A;` under `{$X-}` compiles) |
  | `{$V}` / `{$VARSTRINGCHECKS}` | under `{$V-}` the `var` short-string parameter of a lone routine takes a short string of any length (`V20(S10)`, `V20(SS)` for `var S: string[20]`; `E2033` under `{$V+}`); an overload set is chosen as under `{$V+}` (`O3(S10)` beside `O3(I: Integer)` is `E2250`; beside `const S: string` the string one) | the call (a `{$V-}` at the declaration changes nothing) |
  | `{$H}` / `{$LONGSTRINGS}` | nothing: under `{$H-}` a bare `string` stays UnicodeString - `SizeOf` 8 on Win64 and 4 on Win32, `S[1]` a Char, `S[0]` `E2157`, a ShortString to a `var S: string` `E2033`, an overload set takes the UnicodeString one, an inline `var` infers it, a record's `string` field is 8 bytes (dcc64 / dcc32 37.0, dcc64 35.0); `{$IFOPT H-}` alone sees it | - |
  | `{$B}`, `{$O}`, `{$R}`, `{$Q}`, `{$I}`, `{$C}`, `{$D}`, `{$L}`, `{$Y}`, `{$W}`, `{$U}`, `{$G}`, `{$S}` | no name or type: each against its default, `F(B1 and B2)` and `F(B1 or F(B2))` take `F(B: Boolean)` over `F(I: Integer)`, `var V := B1 and B2` is a Boolean, `Q + Q` of two Bytes and `W * W` of two Words are Integers, an enumeration's and a record's SizeOf unchanged | - |
  | `{$M}` / `{$TYPEINFO}` | RTTI (19.1.1): under `{$M+}` a published field of a non-class type is `E2217` | the class |

  "Read at" is the visible token whose state decides: a directive written
  before that token counts, one after it does not. A declaration-time
  switch (`$J`, `$P`) is part of what the declaration means, so a unit that
  uses it sees the state its declaration was read in, never its own.
- ⚠️ *Every long form moves the letter `{$IFOPT}` reads*, the ones without a
  letter of their own in the docs' table too: `{$TYPEINFO ON}` is `M+`,
  `{$DEFINITIONINFO ON}` is `{$YD}` and reads as `Y+` (its `OFF` as `Y-`),
  `{$STACKCHECKS ON}` is `S+`. The forms with a digit or a letter: `{$D0}`
  is `D-`, `{$D1}` and `{$D2}` are `D+`, `{$YD}` is `Y+`; `{$A4}` is `A+`,
  `{$A1}` `A-`, `{$Z2}` `Z+`. A group goes on after `{$D1,R+}` (R+), but
  not after `{$YD,R+}` - the R+ is dropped. `{$RUNONLY ON}` moves no letter
  (probed, dcc64 37.0, 2026-10-15).
- ⚠️ *Option state is linear in preprocessing order and unit-local.* A
  switch set in an include holds after the include ends (`{$I x.inc}` with
  `{$R+}` inside, then `{$IFOPT R+}` in the includer: taken); a `{$PUSHOPT}`
  in an include pairs with the includer's `{$POPOPT}` (1.3.4); a switch
  written inside a routine body holds past its `end` (`{$R+}` in `Foo`'s
  body, `{$IFOPT R+}` after it: taken) - no declaration or block scopes it;
  a global switch (`{$D-}`) written after a declaration is still read by
  `{$IFOPT}` from there on; a unit's switches never reach the unit that uses
  it (unit `UA` ending in `{$R+}{$B+}`, the program's `{$IFOPT R+}` and
  `{$IFOPT B+}` after `uses UA`: not taken). So the options at a position are
  the project's start state with every live switch directive before it
  applied in order, an include's at its `{$I}` (probed, dcc64 37.0,
  2026-10-15).

**Directive families** - the ones with no effect on the token stream are
still directives the compiler knows; a name it does not know is E1030 (the
forms, above):

| Family | Directives | Effect |
|---|---|---|
| Switches | `{$X+}`/`{$X-}`, long `{$OPTIMIZATION ON}` | the option state of this section; saved and restored by `{$PUSHOPT}` / `{$POPOPT}` (1.3.4) |
| Language switches with no letter | `{$SCOPEDENUMS}` (ch.02), `{$POINTERMATH}` (ch.04, ch.10), `{$ZEROBASEDSTRINGS}` (7.2.1: the index base and `Low` / `High` of `string`, `AnsiString`, `WideString`; read at the indexing expression; default OFF), `{$HIGHCHARUNICODE}`, `{$INLINE}`, `{$TEXTBLOCK NATIVE\|CR\|LF\|CRLF}` (B.6.3) | part of the option state |
| Conditionals | `{$IFDEF}` `{$IF}` `{$IFOPT}` `{$ELSE(IF)}` `{$ENDIF}` `{$IFEND}` `{$DEFINE}` `{$UNDEF}`, `{$LEGACYIFEND}` | include/exclude token ranges (1.3.2) |
| Inclusion & linking | `{$I file}` / `{$INCLUDE}`, `{$L file.obj}` / `{$LINK}`, `{$R res}` / `{$RESOURCE}` | splice source / link object files / bind resources |
| Warnings & messages | `{$WARN ident ON\|OFF\|ERROR\|DEFAULT}`, `{$WARNINGS ON\|OFF\|ERROR}`, `{$HINTS ON\|OFF}`, `{$MESSAGE HINT\|WARN\|ERROR\|FATAL 'txt'}` | diagnostics control (1.3.6) |
| Packaging | `{$WEAKPACKAGEUNIT}`, `{$DENYPACKAGEUNIT}`, `{$IMPLICITBUILD}`, `{$DESIGNONLY}`, `{$RUNONLY}`, `{$LIBPREFIX}` / `{$LIBSUFFIX}` / `{$LIBVERSION}`, `{$DESCRIPTION}` | package/BPL behaviour |
| C++Builder interop | `{$HPPEMIT}`, `{$EXTERNALSYM}`, `{$NODEFINE}`, `{$OBJTYPENAME}` | .hpp header generation only - safe to skip |
| IDE-only | `{$REGION 'x'}` / `{$ENDREGION}` | code folding; no compile effect |
| RTTI & layout | `{$RTTI}` (ch.19), `{$M}`, `{$METHODINFO}`, `{$ALIGN}`, `{$MINENUMSIZE}` | metadata & memory layout |
| Output/binary | `{$APPTYPE CONSOLE\|GUI}`, `{$SETPEFLAGS}`, `{$SETPEOPTFLAGS}`, `{$SETPEOSVERSION}`, `{$SETPESUBSYSVERSION}`, `{$IMAGEBASE}`, `{$MINSTACKSIZE}` / `{$MAXSTACKSIZE}`, `{$SONAME}`/`{$SOPREFIX}`/`{$SOSUFFIX}`/`{$SOVERSION}` (Linux), `{$E ext}` / `{$EXTENSION}` | executable/library output shaping |
| Codegen misc | `{$EXCESSPRECISION}` (x64 floats), `{$VARPROPSETTER}` (COM Variant setters), `{$STRONGLINKTYPES}`, `{$WEAKLINKRTTI}`, `{$OBJEXPORTALL}`, `{$NOINCLUDE}` | target-specific codegen |

### 1.3.2 Conditional compilation

| | |
|---|---|
| **Introduced** | Turbo Pascal; `{$IF}`/`{$ELSEIF}` expression form Delphi 6/2009 |
| **Deprecated** | - |
| **Status** | ✅ Current |

Includes or excludes regions of source based on defined symbols or constant
expressions.

**Grammar**

```ebnf
CondCompile = "{$IFDEF" Ident "}"  | "{$IFNDEF" Ident "}"
            | "{$IF" ConstExpr "}" | "{$ELSEIF" ConstExpr "}"
            | "{$IFOPT" SwitchLetter ( "+" | "-" ) "}"      (* test a switch state *)
            | "{$ELSE}" | "{$ENDIF}" | "{$IFEND}"
            | "{$DEFINE" Ident "}" | "{$UNDEF" Ident "}" ;
(* Both spellings of B.2.2, names case-insensitive (1.3.1). Before the
   closing brace each directive but $IFOPT takes text that is not read:
   after the Ident, after the first complete ConstExpr, after ELSE, ENDIF
   and IFEND (notes below). In the ConstExpr, Defined "(" Ident ")" tests a
   conditional symbol and Declared "(" Designator ")" a declaration. *)
```

**Example**

```pascal
{$IFDEF MSWINDOWS}
  UseWinApi;
{$ELSEIF Defined(LINUX)}
  UsePosix;
{$ENDIF}
```

**Semantics & parsing notes**

- ⚠️ *This is the core of the directive pre-pass.* Excluded regions are **not
  parsed** (their tokens are skipped entirely, including unbalanced constructs). A
  parser that tokenises first and parses later must apply conditional exclusion
  during/before tokenisation.
- *A skipped branch is still scanned as Pascal tokens*, and that decides
  where it ends: a directive counts only outside a comment and a string
  (dcc64 37.0, 2026-11-29).
  - An `{$ENDIF}` in a `//` comment, inside `'{$ENDIF}'`, inside `(* ... *)`
    or after a plain `{` does not close the branch. A `{` or `(*` comment
    runs to its own closer and can swallow the real `{$ENDIF}` (then E2280).
  - A `'` opens a string that ends at its closing quote or at the end of
    the line, with no E2052 (a skipped `don't { or this` is harmless). A
    multiline literal (B.6.3) is one string: an `{$ENDIF}` on a line of it
    is text. A quote after a `^` opens a string too - no caret character
    (B.6.2) is read - and an `asm` body is scanned the same way (6.10).
  - Of the directives in skipped text only the conditional ones are read.
    An opener nests; a closer is checked against `{$LEGACYIFEND}` (below);
    an `{$IF}` / `{$ELSEIF}` expression is still evaluated for its errors -
    `{$IF 1}` there is E2012, `{$IF System.Nope > 1}` E2003, an `{$ELSEIF
    1}` after a taken branch E2012 - while an unresolvable bare name
    reports nothing; `{$IFDEF}` with no symbol is E2173. Every other
    directive, known or unknown, is not read: a skipped `{$FOOBAR}`, `{$I
    nosuch.inc}`, `{$MESSAGE FATAL 'x'}` or `{$DEFINE}` reports nothing.
- `{$IF}` evaluates a **compile-time constant expression** that may use
  `Defined(X)`, `Declared(X)`, and predefined consts like `CompilerVersion`.
- `{$IFDEF}`, `{$IFNDEF}`, `{$DEFINE}` and `{$UNDEF}` read the **leading
  identifier** of their argument and ignore whatever follows it - dcc-probed
  (35.0 and 37.0 agree): `{$ifdef CPU386)}` tests `CPU386` (Delphi 11's
  `getmem.inc` ships that stray paren), `{$DEFINE FOO BAR}` defines only
  `FOO`, `{$UNDEF FOO)}` undefines `FOO`.
- ⚠️ *A conditional symbol's name is an identifier (B.3), case-insensitive
  beyond ASCII too* (dcc64 37.0, probed 2026-10-15): `{$DEFINE <A-umlaut>X}` makes
  `{$IFDEF <a-umlaut>x}` true, and Cyrillic and Greek capitals match their
  small letters. The fold is the identifiers' (B.3), except that
  a symbol name folds MORE: a title-case digraph (U+01C5 DZ
  with caron, U+01C8, U+01CB, U+01F2) matches its upper- and lower-case
  forms, the final sigma U+03C2 matches U+03A3, U+03F5 matches U+0395,
  U+1FBE matches U+0399, and the ohm, Angstrom and capital sharp s signs
  (U+2126, U+212B, U+1E9E) match U+03C9, U+00E5 and U+00DF - none of which
  is one identifier. The Kelvin sign and the long s still match neither `k`
  nor `s`.
- `{$IFOPT X+}`/`{$IFOPT X-}` tests the current **state of a switch directive**
  (e.g. `{$IFOPT R-}` = "if range checking is off") - the option state of
  1.3.1 at the directive. Used in the RTL (`System.pas`, `System.Variants`).
  It takes one letter and its sign, nothing else: a long name (`{$IFOPT
  RANGECHECKS+}`), a group (`{$IFOPT R+,Q-}`), a blank before the sign, a
  digit and a missing sign are each `E1030 Invalid compiler directive:
  '$IFOPT'` (dcc64 37.0, 2026-11-29).
- ⚠️ *`{$IF}` terminator rules & `{$LEGACYIFEND}`:* historically `{$IF}` had to be
  closed with `{$IFEND}` (not `{$ENDIF}`). Modern compilers accept `{$ENDIF}` for
  `{$IF}` **unless** `{$LEGACYIFEND ON}` is in effect, which re-imposes the strict
  pairing. The conditional pre-pass must implement both modes (the
  `Xml.*` units set it). The precise rule (dcc64 37.0, 2026-10-30): in the default mode the two
  closers are interchangeable both ways - `{$IFDEF}`/`{$IFNDEF}` closed by
  `{$IFEND}` compiles too. Under `{$LEGACYIFEND ON}` each opener takes its
  own: `{$IF}...{$ENDIF}` is `E2029 $IFEND expected but $ENDIF found`,
  `{$IFDEF}...{$IFEND}` is `E2029 $ENDIF expected but $IFEND found`; the
  wrong closer still closes (a further `{$IFEND}` after it is `E1030 Invalid
  compiler directive: '$IFEND'`), and a False `{$IF}` is checked the same.
  Further (dcc64 37.0, 2026-11-13): the mode is read at the CLOSER, not at the opener -
  `{$IF True}{$LEGACYIFEND ON}{$ENDIF}` is E2029 and `{$LEGACYIFEND
  ON}{$IF True}{$LEGACYIFEND OFF}{$ENDIF}` compiles. An `{$ELSEIF}` makes
  any chain an `$IF` one: `{$IFDEF X}{$ELSEIF Y}{$IFEND}` compiles and
  `{$IFDEF X}{$ELSEIF Y}{$ENDIF}` is E2029; an `{$ELSE}` changes nothing,
  and `{$IFOPT}` takes `{$ENDIF}` like `{$IFDEF}`. A closer inside a dead
  branch is checked (`{$IFDEF NOPE}{$IF True}{$ENDIF}{$ENDIF}` is E2029 on
  the inner one), while a `{$LEGACYIFEND ON}` inside a dead branch does
  nothing. It is a switch like the others: `{$PUSHOPT}` / `{$POPOPT}`
  save and restore it, an include's setting outlives the include, and
  each E2029 is reported and the compile goes on to the next.
- Symbols come from `{$DEFINE}`, project options, built-ins (`MSWINDOWS`,
  `CPUX64`, etc.) and the program's application type (`CONSOLE`, below).
- ⚠️ *The built-in set is the compiler's, and the documentation's list is wrong
  in both directions.* dcc 37.0 with `--no-config`,
  2026-09-29. Every target defines `CONDITIONALEXPRESSIONS`, `UNICODE`,
  `VER370`, `DCC`, `NATIVECODE`, `MANAGED_RECORD`, `WEAKREF`, `WEAKINTFREF` and
  `WEAK_NATIVEINT`; then:

  | Compiler | Adds |
  |---|---|
  | dcc32 | `MSWINDOWS WIN32 CPU386 CPUX86 CPU32BITS ASSEMBLER UNDERSCOREIMPORTNAME` |
  | dcc64 | `MSWINDOWS WIN64 CPUX64 CPU64BITS ASSEMBLER` |
  | dccosx64 | `MACOS MACOS64 OSX OSX64 POSIX POSIX64 CPUX64 CPU64BITS EXTERNALLINKER LLVM PIC` |
  | dccosxarm64 | `MACOS MACOS64 OSX OSX64 POSIX POSIX64 CPUARM CPUARM64 CPU64BITS EXTERNALLINKER LLVM PIC` |
  | dcciosarm64 | `IOS IOS64 MACOS MACOS64 POSIX POSIX64 CPUARM CPUARM64 CPU64BITS EXTERNALLINKER LLVM PIC` |
  | dcciossimarm64 | the same plus `IOSSIMULATOR` |
  | dccaarm | `ANDROID ANDROID32 POSIX POSIX32 CPUARM CPUARM32 CPU32BITS EXTERNALLINKER LLVM PIC` |
  | dccaarm64 | `ANDROID ANDROID64 POSIX POSIX64 CPUARM CPUARM64 CPU64BITS EXTERNALLINKER LLVM PIC` |

  No target defines `CPUINTEL` (not Win32, Win64 or macOS Intel), Android 32
  defines `ANDROID32` (not `ANDROID32ARM`), both macOS targets define `OSX` and
  `OSX64` (the Arm one too), and `UNDERSCOREIMPORTNAME` is dcc32's alone. The
  RTL takes other branches for the difference: `System.SysUtils` declares
  `TNativeIntHelper`/`TNativeUIntHelper` only `{$IF not defined(WEAK_NATIVEINT)}`
  (so there are none - §15.3.2), `System.TypInfo` and
  `System.Generics.Collections` have `WEAKREF` code. Not determined: the sets of the
  Linux64 and WinArm64 compilers.
- ⚠️ *The switch start state* (what `{$IFOPT}` sees before any directive) is the
  same on every target: `A C D G H I L N O P V X Y` on, the rest off - `N+`
  included, although `$N` has done nothing for decades. That is the
  no-config state; the command line's `-$` switches change it for every
  unit, by the in-file rules (1.3.1): `-$D0` is `D-`, `-$D1` `D+`, `-$YD`
  `Y+`, `-$A4` `A+` with the cap 4, `-$Z2` `Z+`. A `.dproj` reaches dcc
  as exactly such switches - msbuild turns `DCC_Optimize=false` into
  `-$O-`, `DCC_DebugInformation=0` into `-$D0`, `DCC_SymbolReferenceInfo=1`
  into `-$YD`, `DCC_Alignment=4` into `-$A4` - so a Release configuration
  takes the `{$IFOPT D-}` branches (probed, dcc64 37.0 and msbuild,
  2026-10-15).
- ⚠️ *Where `CONSOLE` comes from.* It is no target's built-in: dcc defines
  it in every unit compiled with a program whose last live
  `{$APPTYPE CONSOLE}` stands before its `uses` clause (after it, the units
  are already compiled; a later `{$APPTYPE GUI}` before `uses` takes it
  back), but not in the program's own text. `-CC` (a `.dproj`'s
  `DCC_ConsoleTarget`) defines it in the program's text and in the units,
  unless the program's `{$APPTYPE GUI}` before `uses` takes it from the
  units; `-CG` is the same as nothing (probed, dcc64 37.0, 2026-10-15).
- ⚠️ *`{$DEFINE}`/`{$UNDEF}` (and switch changes) are LOCAL to the unit being
  compiled*: every unit starts from the project's symbols and switches.
- ⚠️ *Undocumented dcc tolerances* (all shipped in `System.ObjAuto.pas`,
  verified against RTL 13.0 - a conforming parser must accept them):
  1. **Multiple `{$ELSE}` in one chain** - `{$IF}…{$ELSE}…{$ELSE OTHERCPU}…{$ENDIF}`
     compiles; each `$ELSE` activates iff no earlier branch was taken.
  2. **Trailing junk after a `{$IF}` expression** is ignored -
     `{$IF SizeOf(Extended) >= 10)}` (stray `)`) compiles. The rule is
     "the first complete expression decides": `{$IF Defined(A) Defined(B)
     and Defined(C)}` (a missing `and`) is `Defined(A)`,
     `{$IF 0 > 0)}` is False, `{$IF Defined(X) any words}` is `Defined(X)`,
     `{$IF SizeOf(Pointer) = 8 SizeOf(Integer) = 2}` is the first comparison.
     An operator left without its right operand is not junk: `{$IF not
     Defined(X) or}` is E2015 (probed, dcc64 37.0).
  3. Trailing text after `{$ELSE}`/`{$ENDIF}`/`{$IFEND}` is an ignored
     comment (`{$ENDIF OTHERCPU}`, `{$ELSE !CPUX86}`) - widely used.
- *Errors of the structure* (dcc64 37.0, 2026-11-29):
  - a conditional still open at the end of the unit, or of an include
    (1.3.3): `E2280 Unterminated conditional directive`, fatal;
  - `{$ELSE}`, `{$ELSEIF}`, `{$ENDIF}` or `{$IFEND}` with no conditional
    open: `E1030 Invalid compiler directive: '$ELSE'` (`'$ELSEIF'`,
    `'$ENDIF'`, `'$IFEND'`);
  - `{$ELSEIF}` after the `{$ELSE}` of its chain: `E2029 $IFEND expected but
    $ELSEIF found` - although a second `{$ELSE}` is accepted (tolerance 1);
  - an `{$IF}` / `{$ELSEIF}` expression that is a constant and no Boolean:
    `E2012 Type of expression must be BOOLEAN` (`{$IF 1}`, `{$IF 1 + 1}`,
    `{$IF 1.5}`, `{$IF 'a'}`);
  - `{$IFDEF}`, `{$DEFINE}` or `{$UNDEF}` with no symbol: `E2173 Missing or
    invalid conditional symbol in '$IFDEF' directive` (`'$DEFINE'`,
    `'$UNDEF'`);
  - `Defined` takes one identifier in parentheses: `Defined(A.B)` is `E2029
    ')' expected but '.' found`, `Defined(1X)` and `Defined()` `E2029
    Identifier expected`, `Defined NOPE` `E2029 '(' expected`;
  - the 33rd conditional nested in 32 open ones, of any kind and in live or
    skipped text: `E2279 Too many nested conditional directives`;
  - a directive's name ends at a blank or at a character no name holds:
    `{$IFDEFNOPE}` is `E1030 Invalid compiler directive: 'IFDEFNOPE'`, while
    `{$IF(1=1)}` and `{$ELSEIF(1=1)}` compile.
- ⚠️ *`{$IF}` sees unit constants:* the compiler evaluates `$IF` with
  visibility of constants/enums (`{$IF Ord(soBeginning) = STREAM_SEEK_SET}`,
  `Xml.adomxmldom.pas`), by the rules below.
- ⚠️ *What "visible to `{$IF}`" actually means - position, not existence.* The
  expression is evaluated against the symbol table **as of that point in the
  file**, so a constant is only usable if it is declared *textually above* the
  directive. All three of these read as UNRESOLVED even though the name exists
  in the unit:

  ```pascal
  {$IF LateConst = 7}   // <- does NOT see the line below
  const LateConst = 0;
  ```

  the same directive in the *interface* over a constant in the *implementation*,
  and a routine's local constant read OUTSIDE that routine. The lookup uses
  the scope in effect at the directive, as `Declared()` does: a routine's
  `const LC = 5` IS resolved in the routine's own body and in a routine
  nested in it (`{$IF LC < 3}` takes the `{$ELSE}` branch in both, `{$IF LC
  = 5}` the true branch), and only an unrelated routine after it reads LC as
  unresolved (the abort to True, like the control `{$IF NOPE < 3}`). dcc64
  37.0, 2026-10-31. Only an **untyped** constant
  resolves: a `var`, a **typed** constant (`const C: Integer = 7`), a function
  and a type name all fail to resolve too. Qualified constants DO resolve
  normally (`{$IF UConst.QC > 1}`, `{$IF System.MaxInt > 1}`) - but a qualified
  name whose unit is known and whose member is not is a hard **E2003**, not a
  fallback.
- ⚠️ *A qualifier in `{$IF}` is a unit's name exactly as in code (1.2.3)* -
  the name the `uses` clause WROTE, whole, or `System`, `SysInit`, or the
  unit's own - and the name may go on through a type: `{$IF Ns.QBase.QC =
  5}` with `uses Ns.QBase` (three parts), `{$IF Ord(UC.TE.e3) = 2}`, `{$IF
  System.SysUtils.MinDateTime < 0}`. The unit's OWN name reaches the
  implementation's declarations too, and by position like a bare name: in
  unit UQ, `{$IF UQ.IC > 1}` over an implementation `const IC = 5` above it
  is True, and `{$IF P3.Late > 1}` above `const Late` is E2003.
  `System.CompilerVersion` is the compiler's value like the bare name
  (System.pas declares it `0.0`, dcc assigns it), `System.RTLVersion`
  System's constant. Probed dcc64 37.0, 2026-10-14.
- ⚠️ *An unresolvable name does not evaluate to False - the verdict depends on
  where it sits, and one case ABORTS the whole expression:*

  | shape | verdict |
  |---|---|
  | arithmetic (`X+1=1`, `1 shl X = 2`, `-X = 0`, `+X = 1`, `X div 2 = 0`) | **True** |
  | relational vs a numeric literal/const, either side (`X>1`, `1=X`, `X>KnownConst`, `X=$10`) | **True** |
  | `X in [1,2]`, `1 in [X]` | **True** |
  | a cast or an intrinsic over it (`Byte(X) = 1`, `Integer(X) <> 0`, `Ord(X) = 1`, `Odd(X)`, `Abs(X) = 1`, `High(X) > 1`) | **True** |
  | unresolvable vs unresolvable (`X > Y`) | **True** |
  | bare boolean (`X`, `(X)`) | **False** |
  | `not X`, `not not X`, `not (X >= '1.0')`, `(not X) = False` | **False** |
  | vs a string literal (`X >= '1.0'`, `'1.0' <= X`) | **False** |
  | vs a char literal (`X = 'a'`, `X = #65`) | **False** |
  | vs a Boolean literal (`X = True`, `X = False`, `not (X = True)`) | **False** |
  | any **dotted** name whose prefix is unknown, in EVERY shape - arithmetic and `not` included (`A.B`, `A.B > 1`, `A.B < 5`, `A.B = 0`, `A.B + 1 = 1`, `not A.B`, `A.B in [1]`, `A.B.C > 1`) | **False** |

  "Unresolvable" covers more than a name declared nowhere: a `var` and a
  typed constant are the same to `{$IF}` - `V > 1`, `TC <> 7` and `TC = 7`
  (with `const TC: Integer = 7`) all abort True, while the untyped `UC <> 7`
  is False; `{$IF V}` bare is E2012. An error token stays one under `not`:
  the inner False is not inverted (probed dcc64 37.0, 2026-10-14).

  The True cases are an **abort**, not a value: the verdict propagates to the
  top of the directive and the rest of the expression is discarded. All four of
  these take the TRUE branch -

  ```pascal
  {$IF not (X > 1)}        {$IF not not (X > 1)}
  {$IF ((X > 1))}          {$IF (X > 1) and False}
  ```

  - so `X > 1` and `not (X > 1)` are True *simultaneously*. Short-circuit still
  protects, because dcc evaluates strictly left to right and never reaches the
  name: `{$IF False and (X > 1)}`, `{$IF Defined(NOPE) and (X > 1)}` and
  `{$IF Declared(X) and (X > 1)}` are all False.

  The False cases are not a value either - they are an error token, silently
  swallowed at the top of the directive but a hard **E2015 Operator not
  applicable** the moment it has to feed `and`/`or`: `{$IF X >= '1.0'}`
  compiles and is False, `{$IF (X >= '1.0') and True}` does not compile.
- *What `{$IF}` folds - a constant expression's full arithmetic* (probed
  dcc64 37.0, 2026-10-14):
  - strings concatenate and compare as strings: `'ab' + 'cd' = 'abcd'` is
    True and `= 'zz'` False; a constant `cVer = '10.' + '5'` makes `cVer =
    '10.5'` True and `cVer >= '10.6'` False. A string against a number is
    E2008 (`SizeOf(Integer) + 'a' = 'x'`). A `#` character is part of the
    string: `#66 = 'B'`, `'a' + #66 = 'aB'`, `'a'#66'c' = 'aBc'`.
  - `and`, `or`, `xor` and `not` are BITWISE on integers: `(6 and 1) <> 0`
    is False, `(5 xor 4) = 1`, `(1 or 2) = 3`, `not 0 = -1`, `not $FF =
    -256` True, and a constant `M = $10 or $01` is `$11`.
  - `in` over a set constructor of numbers, ranges, characters or enum
    values: `3 in [1, 2, 3]`, `3 in [1..5]`, `'b' in ['a'..'c']`, `e2 in
    [e1, e2]` True, `7 in [1, 2, 3]` False.
  - the ordinal intrinsics: `Ord('A') = 65`, `Ord(e3) = 2`, `Ord(True) = 1`,
    `Chr(65) = 'A'`, `Succ(1) = 2`, `Succ('a') = 'b'`, `Pred(e2) = e1`,
    `Abs(-3) = 3`, `Abs(-3.5) = 3.5`, `Odd(3)`; `High` and `Low` of a builtin
    ordinal type (`High(Integer)`, `Low(Integer) = -2147483648`, `High(Byte)
    = 255`, `High(Cardinal) = 4294967295`, `High(Char) = #65535`,
    `High(AnsiChar) = #255`, `High(Boolean)`, `High(NativeInt) >
    2147483647` on Win64), of an enum (`High(TE) = e3`, `Low(TE) = e1`) and
    of a subrange (`High(TSub) = 9`); `MaxInt` and `MaxLongint`. Further
    (dcc64 37.0, 2026-11-13): a
    character subrange's bounds are characters (`High(TC) = 'z'`, `Low(TC) =
    'a'` with `TC = 'a'..'z'`); a static array type's are its first index's
    (`High(TA) = 7`, `Low(TA) = 2` with `TA = array[2..7] of Byte`; `array[TE]`
    gives `e3`, `array['c'..'f']` `'f'`, `array[1..3, 5..8]` 3); a short
    string type's are its length and 0 (`string[10]`: 10; `High(ShortString)
    = 255`). Of a VALUE they are its type's, although the value is no
    constant to `{$IF}`: a variable or a typed constant of an ordinal type
    (`High(VB) = 255` for `VB: Byte`, `High(VE) = e3`, `High(VS) = 9` for
    a `TSub` variable), of a static array (`High(VA) = 20` for `VA:
    array[10..20] of Byte`, a typed constant array the same) or of a short
    string (`High(VShort) = 10`), and a typed `Integer` constant's
    `High(CT) > 0` is True with `W1022 Comparison always evaluates to True`.
    A TRUE constant's are its own narrow type's (3.2.1): `High(CI) = 127`
    with `const CI = 5`. `High(string)` is `E2198 High cannot be applied
    to a long string`. A type named qualified is the same (`High(UQX.TC) =
    'e'`).
  - a hex or binary literal above `High(Int64)` is UInt64:
    `$FFFFFFFFFFFFFFFF > 0` and `$8000000000000000 > $7FFFFFFFFFFFFFFF` are
    True, `$FFFFFFFFFFFFFFFF = -1` False, and so for a 64-digit `%1000...`;
    `&1 = 1` (the `&` before a number is ignored, B.3).
  - integers fold in 64 bits, EXACTLY - not through a real: `9007199254740993
    = 9007199254740992` is False and `9223372036854775807 =
    9223372036854775806 + 1` True. A decimal above `High(Int64)` is a UInt64
    too (`18446744073709551615 = $FFFFFFFFFFFFFFFF`); past `High(UInt64)`, or
    with a fraction or an exponent, a number is a real, and a real operand
    makes the operation real: `9007199254740993 * 1.0 = 9007199254740992` is
    True on dcc64 (Double) and False on dcc32 (80-bit Extended). An
    operation is UNSIGNED - UInt64 arithmetic and result - when an operand
    is a UInt64 and the other no negative signed value (`$FFFFFFFFFFFFFFFF
    mod 10 = 5`, `High(UInt64) div 2 = High(Int64)`); a negative signed
    operand makes it signed over the UInt64's bits, with `W1073 Combining
    signed type and unsigned 64-bit type - treated as an unsigned type` all
    the same (`-1 + $FFFFFFFFFFFFFFFF = -2`, `$8000000000000000 * -1 <
    0`); `and` / `or` / `xor` with a UInt64 give a UInt64 (`(-1 and
    $FFFFFFFFFFFFFFFF) = $FFFFFFFFFFFFFFFF`, W1024). A comparison is by
    value whatever the types (`$FFFFFFFFFFFFFFFF > -1`). Unary minus of a
    UInt64 up to 2^63 is signed (`-9223372036854775808 = Low(Int64)`, no
    diagnostic). A result past its type's range is `E2099 Overflow in
    conversion or arithmetic operation` and the value wraps: `High(Int64) +
    1 < 0`, `$FFFFFFFFFFFFFFFF + 1 = 0` and `-$FFFFFFFFFFFFFFFF = 1` are True,
    each with the E2099. `shl` wraps without one (`High(Int64) shl 1 = -2`),
    `Abs(Low(Int64))` is `Low(Int64)` without one, and `UInt64(-1) =
    $FFFFFFFFFFFFFFFF`. A constant keeps a narrower type: `High(Integer) +
    1 > 0` is False with E2099 (an Integer overflow), `High(Cardinal) + 1 =
    4294967296` False with E2099 - every such shape is refused by dcc
    (probed dcc64 and dcc32 37.0, 2026-11-13).
  - `SizeOf` of a generic instantiation: `SizeOf(TPair<Byte, Int64>) = 16`
    with `TPair<K, V> = record Key: K; Value: V; end`, and a constant `C4 =
    SizeOf(TPair<Byte, Byte>)` reads 2; the layout is
    9.1.2's.
- *`Length` of a static array* is a constant in `{$IF}` even though the array
  is not: `Length(V)` of a `var V: array[0..7] of Byte` and of a typed
  constant array both evaluate exactly, although `V` alone, like any `var` or
  typed constant, does not resolve (above). The bounds are constant
  expressions of their own, evaluated in full - another constant, `SizeOf`,
  `Length`: `var VS: array[0..SizeOf(TR) - 1] of Byte` with `TR = record A, B:
  Integer; end` makes `{$IF Length(VS) = 8}` True, and `var VL: array[0..
  Length(VS) - 1] of Byte` makes `Length(VL)` 8 too. A name in a bound
  resolves by position like any other: `uses U2; var A: array[0..N] of Byte;
  const N = Length(A);`, with U2 declaring `N = 3`, binds the bound to U2's
  `N` (the own one is below it), so the own `N` is 4 and `{$IF N > 3}` is
  True (probed, dcc64 37.0, 2026-10-08). The index may be any ordinal type
  and the array type a named one: `array[TE]` of a three-value enum is 3,
  `array['a'..'e']` 5, `array[Boolean]` 2, `array[Byte]` 256 - an index
  type written qualified too: `array[UQX.TE]` 3, `array[UQX.TC]` over
  `TC = 'a'..'e'` 5, `array[System.Byte]` 256 (probed dcc64 37.0,
  2026-11-13) - a constant
  `A3: TArr` with `TArr = array[1..4] of Byte` 4, and `array[TE, 0..9]` its
  first dimension, 3. Length of an untyped string constant and of a string
  literal fold too: `const S = 'abc'` gives `Length(S) = 3`, and
  `Length('xy')` is 2. `Length(TArr)`, a type name, is E2029 (probed dcc64
  37.0, 2026-10-14).
- ⚠️ *`SizeOf` of an unresolvable type is `4`* - a real value, not an abort, so
  `{$IF SizeOf(TNoSuchType) <> 32}` is True while `{$IF SizeOf(TNoSuchType) = 32}`
  is False. `Declared(X)`/`Defined(X)` likewise answer a plain False and never
  abort, which is what makes the `{$IF not Declared(X)}` fallback idiom work at
  all. (dcc64 36.0 and 37.0 agree.)
- ⚠️ *`Declared(X)` asks whether an identifier is in scope at the directive* -
  and the scope is built from the token stream this very directive decides.
  It is the standard portability guard,
  `{$IF not declared(UInt64)} UInt64 = QWord; {$IFEND}`, and it is True
  wherever the name DOES exist, which is the normal case on a current
  compiler. A compiler-provided name (`Declared(AnsiChar)`,
  `Declared(UInt64)`) is declared in every unit, with no declaration read;
  any other name is answered from the unit's imports and from its own
  declarations above the directive:
  - the argument is a **designator, not an identifier**
    (`Declared(System.Embedded)`, in a platform header unit). The whole
    name is asked about, not its head `System`. It resolves by the
    qualifier rule above and never errs: `Declared(UC.QC)`, `Declared(System.TObject)`,
    `Declared(SysInit.HInstance)`, `Declared(System.SysUtils.Exception)`,
    `Declared(System.Length)` (an intrinsic, 1.2.4) and `Declared(UC.TE.e1)`
    are True; `Declared(SysUtils.Exception)` with `uses System.SysUtils` (a
    last segment does not qualify), `Declared(UC.Missing)` and
    `Declared(Nope.X)` are False. A unit's name is declared
    (`Declared(System.SysUtils)`, `Declared(UQ)` in UQ). The own unit's name
    answers by position like a bare name, from the unit-level declarations
    only: `Declared(UQ.Later)` above `const Later` is False, and in a routine
    declaring `const Loc`, `Declared(P3.Loc)` is False where `Declared(Loc)`
    is True (probed dcc64 37.0, 2026-10-14).
    A unit-qualified name is declared when EVERY segment after the unit
    resolves, member by member - a field too (`UCD.TR.F`), and neither
    `UCD.TE.e9` nor `UCD.TR.G`; the own unit's name the same, its head by
    position (`DQ4.TE4.g1` above `TE4` False, below it True,
    `DQ4.TO4.TIn.K` True, `DQ4.TE4.Nope` False). With NO unit in front, dcc
    reads only the head: `Head.Member` is `Declared(Head)` - the member is
    never looked at, so `TE.e9`, `TR.G`, `TObject.Nope` and a constant's
    `K2.Foo` are True wherever `TE`, `TR`, `TObject`, `K2` are declared (an
    import, or the own unit's declaration above the guard: `Declared(TL.x)`
    above `TL = (x)` is False) - and a longer name is False even when every
    part exists (`TO2.TIn.K` with a nested class `TIn` declaring `K`,
    `TE.e1.Foo`). Probed dcc64 37.0, 2026-11-13.
  - dcc answers the unit's own names BY POSITION, like
    constants above: a name declared textually ABOVE the directive and in
    scope there is declared - in the interface or the implementation, and a
    routine's LOCAL declaration inside that routine's body (`var temp:
    PItem;` then `{$IF Declared(temp)} temp := P; {$IFEND}` in the body)
    - while a name declared below, or inside its own `not Declared` guard,
    is not until after it (a Windows header's guards over its own earlier
    record types rely on the first half). Probed, dcc64 37.0.
  - The scope is the one in effect at the directive (probed 2026-09-27,
    dcc64 37.0): in a routine's body its locals, parameters, local
    constants, the routine's own name and - in a method - the class's
    fields are declared; a local of ANOTHER routine, earlier or later, is
    not, nor a local of a routine NESTED in this one; an inline `var` counts
    from its own declaration on. A forward declaration counts (`TFoo =
    class;` above, the full `TFoo` below: declared between them). The
    unit's own name and a name in its `uses` clause are declared. A
    generic's bare name is NOT: with only `TG<T>` declared,
    `Declared(TG)` is False - the same rule that makes a bare name skip a
    same-named generic (16.1.2).
  - "Above the directive" means in the token stream as the directives
    above it left it: an earlier guard adds or removes a declaration a
    later guard asks about. With `{$IF not Declared(KFlag)} type TRec =
    record end; {$IFEND}` and, below it, `{$IF Declared(TRec)}`, a unit
    whose import declares `KFlag` has no `TRec`, and the second guard is
    False. A guard reads only what lies above it, so the decisions settle
    top down.
  - "Above" is the order of the stream, includes spliced in: an `{$I}`
    BELOW the directive puts its text below it, however the includer's
    own lines run. `{$IF Declared(Foo)} {$DEFINE HAS_FOO} {$IFEND}` then
    `{$I foo.inc}` (which declares `Foo`) then `{$IFNDEF HAS_FOO} const
    Bar = 1; {$ENDIF}` compiles with `Bar` declared: the guard is False.
    The `not Declared(Foo)` form takes its text (probed, dcc64 37.0,
    2026-10-15).
  - A unit the taken branch imports (`{$IF Declared(KFlag)} uses
    UNew; {$IFEND}`) is an import like any other: its own imports are part
    of the closure, its identifiers are checked, and its own guards are
    decided the same way - dcc64 reports an undeclared identifier in UNew
    and binds an inherited member a class in the importer takes through
    UNew's ancestor from UNew's own import (probed, dcc64 37.0, 2026-10-15).
  - The same holds for a constant's VALUE in a `{$IF}`: the declaration read
    is the one in that stream, above the directive, else an
    import's. For example: `{$IF not Declared(CPP_ABI_ADJUST)} const
    CPP_ABI_ADJUST = 0; {$IFEND}` then `{$IF CPP_ABI_ADJUST > 0)}` - System
    declares `CPP_ABI_ADJUST = 3 * SizeOf(Pointer)` when it defines
    `CPP_ABI_SUPPORT` itself (`{$IF DEFINED(WIN64) or
    DEFINED(EXTERNALLINKER)}` in System.pas), so the guard drops the own 0
    and dcc64 takes the second branch with 24, dcc32 not (0). (probed, dcc32/dcc64
    37.0, 2026-09-30).
- *AST:* conditional structure is usually resolved away before the syntax tree;
  optionally retained as trivia for tooling.

### 1.3.3 Include files

| | |
|---|---|
| **Introduced** | Turbo Pascal / D1 |
| **Deprecated** | - |
| **Status** | ✅ Current |

`{$INCLUDE file}` / `{$I file}` splices another file's source at that point.

**Grammar**

```ebnf
IncludeDirective = "{$" ( "I" | "INCLUDE" ) FileRef "}" ;
FileRef          = QuotedString                          (* B.6.1: may hold blanks *)
                 | ?the characters up to the closing brace, no blank among them? ;
```

**Semantics & parsing notes**

- ⚠️ Textual inclusion happens **before parsing** - the included tokens become part
  of the current unit's stream. Track an include stack for accurate source
  positions/diagnostics. ⚠️ dcc has no insertion form:
  `{$I %DATE%}` names a file, and without one is `F1026 File not
  found: '%DATE%.pas'` (probed, dcc64 37.0, 2026-10-15). A missing include
  is F1026 and stops the compile.
- Beware include cycles; cap recursion. dcc's is `E2245 Recursive include
  file <path>`, fatal.
- *The name's form* (dcc64 37.0, 2026-11-29). At least one blank stands
  between `I` / `INCLUDE` and the name (`{$Iq02.inc}` is `E1030 Invalid
  compiler directive: 'Iq02'`; `{$I+}` / `{$I-}` are the IOCHECKS switch,
  1.3.1), and blanks around the name are not part of it. A name in quotes
  may hold blanks (`{$I 'my file.inc'}`); an unquoted one is everything up
  to the brace, a comma included (`{$I q.inc,R+}` is `F1026 File not found:
  'q.inc,R+'`). A name, quoted or not, followed by a blank and more text
  includes NOTHING and reports nothing: `{$I q.inc junk}`, `{$I 'q.inc'
  junk}`, `{$I my file.inc}` and `{$I nosuch.inc junk}` all compile as if
  the directive were not there.
- *No token crosses the boundary of an include* (dcc64 37.0, 2026-11-29): a
  comment the include leaves open is `E2057` at the include's end and the
  includer's `}` after the `{$I}` an `E2038 Illegal character`; a string
  left open is `E2052` there; an include ending in `12` followed by `34` in
  the includer is two numbers (`E2066`). Tokens themselves splice freely: an
  include ending in `Writeln('a'` and an includer going on with `, 'b');` is
  one statement.
- ⚠️ *A name with no extension gets `.pas`* - before it is looked for
  anywhere, quoted or not, `-I` included: `{$I inc2}` reads `inc2.pas` with a
  file named plain `inc2` beside it, `{$I inc3}` with only `inc3.inc` is
  `F1026 File not found: 'inc3.pas'`, and with only a bare `inc4` it is
  F1026 `'inc4.pas'` too - never the bare name, never `.inc`. A name with an
  extension of its own (`inc5.defs`) is read as written (probed, dcc64 37.0,
  2026-10-15).
- ⚠️ *Where the file is looked for - beside the UNIT, not beside the include
  that names it.* For an include named by the unit and for one named by an include, plain
  and with a subdirectory (`sub\inner.inc`), the order is: beside the unit (or program) being compiled,
  then the current directory, then `-I`, then the project file's directory -
  then F1026. Never beside the include file that names it, never on `-U`
  alone. So `inc\outer.inc` doing `{$I inner.inc}` reads the `inner.inc` next
  to the unit, not `inc\inner.inc`, and with only the latter present the unit
  does not compile. (dcc32 / dcc64 37.0, 2026-09-30.)
- ⚠️ *A conditional never crosses an include boundary.* dcc64 37.0 probed
  (2026-10-02): an include that opens `{$IFDEF}`/`{$IF}` and leaves it open
  is `E2280 Unterminated conditional directive` at the include (live or
  dead branch alike), even when the includer's `{$ENDIF}` follows; an
  include's `{$ENDIF}`/`{$IFEND}` does not close the includer's conditional
  (E2280 at the includer), and with no conditional open anywhere it is
  `E1030 Invalid compiler directive`; an include's `{$ELSE}`/`{$ELSEIF}`
  under the includer's live conditional skips the rest of the include and
  leaves the includer's text after it misread (E2029 further down). An
  include that opens and closes its own conditional is ordinary.

### 1.3.4 `{$PUSHOPT}` / `{$POPOPT}`

| | |
|---|---|
| **Introduced** | 13.0 Florence (2025) |
| **Deprecated** | - |
| **Status** | ✅ Current |

Save and restore the option state of 1.3.1 as a whole; the saved states form
a stack.

**Grammar**

```ebnf
PushOptDirective = "{$PUSHOPT}" ;
PopOptDirective  = "{$POPOPT}" ;      (* text after either word is not read *)
```

**Example**

```pascal
{$PUSHOPT}
{$OPTIMIZATION OFF}
// ... code compiled with optimization off ...
{$POPOPT}   // restore previous option state
```

**Semantics & parsing notes**

- `{$PUSHOPT}` saves the option state; `{$POPOPT}` restores the one saved
  last, and the pairs nest (`{$PUSHOPT}{$PUSHOPT}{$R+}{$POPOPT}{$Q+}{$POPOPT}`
  leaves R and Q as they were).
- *Saved and restored* (dcc64 37.0, 2026-11-29): every switch letter, the
  valued ones included (`{$ALIGN}`, `{$MINENUMSIZE}`); the long-named
  switches with no letter (`{$SCOPEDENUMS}`, `{$POINTERMATH}`,
  `{$LEGACYIFEND}` - 1.3.2); `{$TEXTBLOCK}` (B.6.3); the `{$RTTI}` setting
  (a class declared after `{$PUSHOPT}{$RTTI EXPLICIT FIELDS([])}{$POPOPT}`
  has its fields' RTTI again); and the hint and warning states (1.3.6).
  *Not saved:* conditional symbols - a `{$DEFINE}` made between the two is
  still defined after the `{$POPOPT}`.
- A `{$POPOPT}` with no snapshot is a warning, not an error: `W1078
  {$POPOPT} with no matching {$PUSHOPT} in <file>`, and the compile goes on
  (probed, dcc64 37.0, 2026-10-15). The opposite, a `{$PUSHOPT}` still open
  when the unit ends, is a warning too, reported at the end of the unit:
  `W1079 Previous {$PUSHOPT} on line 4 not restored`; the snapshot dies with
  the unit (its switches never reach an importer anyway, 1.3.1) - dcc64
  37.0, 2026-10-30.

### 1.3.5 Compiler-version symbols

| | |
|---|---|
| **Introduced** | `VERxxx` Turbo; `CompilerVersion`/`RTLVersion` consts Delphi 6+ |
| **Deprecated** | - |
| **Status** | ✅ Current |

Predefined symbols/constants used in `{$IF}`/`{$IFDEF}` to gate version-specific
code.

**Example**

```pascal
{$IF CompilerVersion >= 36}   // Delphi 12 Athens or later
  // use multiline string literals
{$IFEND}
```

**Semantics & parsing notes**

- `CompilerVersion` is a real constant (e.g. 36.0 = Athens, 37.0 = Florence);
  `VER360`-style symbols are auto-`{$DEFINE}`d - exactly ONE, the
  compiler's own: dcc64 37.0 defines `VER370` and neither `VER360` nor
  `VER371`. A point release keeps the number (the installed build, dcc64
  37.0.57242: `CompilerVersion = 37.0` and System's `RTLVersion = 37.0`
  hold, no `RTLVersion131`/`RTLVersion132` is declared), so "this version or
  later" is written `{$IF CompilerVersion >= 36}`, never as a list of
  `VERnnn` (dcc64 37.0, 2026-10-30). The pre-pass must seed these per
  target so `{$IF}` evaluates correctly.
- Cross-reference [Appendix A](A-version-history.md) for the version↔number map.

### 1.3.6 Hints, warnings & `{$MESSAGE}`

| | |
|---|---|
| **Introduced** | `{$WARNINGS}`/`{$HINTS}` D2; `{$WARN}`/`{$MESSAGE}` D6; `ERROR` state D2009; `{$PUSHOPT}` covers them 13.0 |
| **Deprecated** | - |
| **Status** | ✅ Current |

Which hints (`H`) and warnings (`W`) the compiler reports, and which of the
warnings it raises to errors. The messages themselves are listed in
[Appendix C](C-diagnostics.md); this section is the machinery every one of
them goes through.

**Grammar**

```ebnf
WarnDirective     = "{$WARN" WarnId ( "ON" | "OFF" | "ERROR" | "DEFAULT" ) "}" ;
WarningsDirective = "{$WARNINGS" ( "ON" | "OFF" | "ERROR" ) "}" ;
HintsDirective    = "{$HINTS" ( "ON" | "OFF" ) "}" ;
MessageDirective  = "{$MESSAGE" [ "HINT" | "WARN" | "ERROR" | "FATAL" ] StringLiteral "}" ;
WarnId            = ?a warning identifier of Appendix C: SYMBOL_DEPRECATED, ...? ;
```

**Semantics & parsing notes**

Everything below: dcc64 37.0 (dcc32 37.0 where said), 2026-11-27.

- *Three states, two levels.* There is one state for all hints (on / off),
  one for all warnings (on / off / error), and one per warning identifier
  (on / off / error). A warning is reported when the warnings state is not
  off AND its identifier's state is not off; it is reported as an ERROR when
  either of the two is `error`. So `{$WARNINGS OFF}` silences a warning its
  own `{$WARN X ON}` or `{$WARN X ERROR}` names (the per-id state is kept:
  after `{$WARNINGS ON}` the `ERROR` is back), `{$WARNINGS ON}` does not
  bring back one switched off by `{$WARN X OFF}`, and under
  `{$WARNINGS ERROR}` a `{$WARN X ON}` is still an error and a
  `{$WARN X OFF}` still silent (the same under dcc32). Hints and
  warnings are independent: a hint is reported under `{$WARNINGS OFF}`, a
  warning under `{$HINTS OFF}`, and `{$WARNINGS ERROR}` leaves a hint a hint.
- *A warning raised to an error keeps its number and changes its letter*:
  `E1000 Symbol 'Old' is deprecated`, `E1074`, `E1078`, `E1011`, `E1054`. It
  is an error in every respect - the unit does not compile (`F2063 Could not
  compile used unit` in its importer), and the compile goes on to the next
  message as after any error.
- *The forms.* The identifier and the state word are case-insensitive, any
  blanks separate them, `(*$WARN ...*)` is the same directive. There is no
  `+` / `-` form: `{$WARN X +}`, `{$WARN X+}`, `{$WARNINGS -}`, `{$HINTS +}`
  are `E1030 Invalid compiler directive: 'WARN'` (`'WARNINGS'`, `'HINTS'`),
  and so is a missing or unknown state word (`{$WARN X}`, `{$WARN X MAYBE}`,
  `{$WARN X TRUE}`, `{$HINTS}`, `{$HINTS ERROR}`, `{$WARNINGS DEFAULT}`,
  `{$HINTS DEFAULT}`). An unknown identifier is E1030 naming it:
  `{$WARN NO_SUCH_ID OFF}` - `E1030 Invalid compiler directive:
  'NO_SUCH_ID'`; a message number is not an identifier (`{$WARN 1000 OFF}`,
  `{$WARN W1000 OFF}`: E1030 `'1000'`, `'W1000'`); `{$WARN}` alone is E1030
  `''`. A directive E1030 rejects changes nothing. Text after the state
  word is ignored, a comma included: `{$WARN A OFF,B OFF}` switches A alone,
  `{$HINTS OFF,WARNINGS OFF}` the hints alone, `{$WARNINGS OFF junk}` is
  `{$WARNINGS OFF}`.
- *`DEFAULT` is the state the unit started in* for that identifier - the
  command line's, not the compiler's built-in one: under
  `-W-SYMBOL_DEPRECATED` a `{$WARN SYMBOL_DEPRECATED DEFAULT}` is off, under
  `-W^SYMBOL_DEPRECATED` an error.
- *Only warnings have identifiers* (Appendix C lists them with their
  numbers; the compiler's table runs `SYMBOL_DEPRECATED` = W1000 ...
  `MISSING_POPOPT` = W1079 in number order, then `XML_*` = W1201-W1208). A
  hint `H2xxx` has none and answers to `{$HINTS}` alone. Most identifiers
  start on; the ones off by default are listed in C.1 ("Defaults") - W1047
  is reported only after `{$WARN UNSAFE_CODE ON}` or `-W+UNSAFE_CODE`.
- *Scope: the unit, linearly* - exactly the option state of 1.3.1. A
  directive holds from where it is written to the end of the unit, through
  routine and class ends; one written in an include holds in the includer
  after it; one written in the program file does not reach
  the units it uses, whether before or after its `uses` (`{$WARN
  SYMBOL_DEPRECATED OFF}{$HINTS OFF}` at the top of the .dpr silence the
  .dpr's own messages only); a unit's last state does not reach the next
  unit compiled (UA ends in `{$WARNINGS OFF}{$HINTS OFF}`, UB reports).
  Every unit starts from the command line's state.
- *`{$PUSHOPT}` / `{$POPOPT}` (1.3.4) save and restore all three*: the hints
  state, the warnings state and every identifier's (`{$PUSHOPT}{$WARN X
  OFF}...{$POPOPT}`, the same with `{$WARNINGS OFF}`, with `{$HINTS OFF}`,
  and nested with `ERROR` outside and `OFF` inside).
- ⚠️ *Which position's state decides is per message.* The directive
  state is read where the compiler raises the message, and that is not the
  line the message names:

  | Message | Reported at | State read at |
  |---|---|---|
  | W1000 - W1003 (deprecated, library, platform, experimental symbol; the rule of the use is 2.5.2) | the name | the token AFTER the name: `{OFF} Old {ON};` and `{OFF}Old2{ON}(1)` warn, `Old {OFF}; {ON}`, `Old2{OFF}(1){ON}`, `X := Old {OFF} + 1 {ON}` and `V: TOld; {ON}` do not |
  | the same four, for a dispatched call's second message and a property's virtual accessor (2.5.2) | the `end` closing the routine | the token after that `end`: `C.V; {OFF} end {ON};` reports, `C.V; end {OFF};` does not, and an `{OFF} C.V; {ON}` around the call does not silence it |
  | the same four, for a class's method bound to an interface's (2.5.2) | the class's line, and the token ending the type section | that token, for both |
  | W1004 - W1007 (a `uses` entry of a unit with a hint directive, 1.2.1) | the token after the unit's name | the unit's name: `{OFF} U {ON},` is silent, `U {OFF}, {ON}` reports |
  | W1010 (a method hiding a virtual one, 12.2.3) | the method's name | the first token after the heading's `;` that is not `reintroduce`, `overload`, `virtual`, `dynamic`, `override`, `message`: `V5; {OFF} inline; {ON}` and `V; virtual; {OFF} abstract; {ON}` are silent, `V1; {OFF} virtual; {ON}` warns |
  | H2365, H2269 (an override's letter case, its visibility, 12.2.1) | the method's name; H2269 at the token after the binding directives when H2365 is said of the method too | the same token: `override; {OFF} final; {ON}` is silent, `{OFF} override {ON};` hints |
  | W1009 (a property hiding an inherited member, 13.1.1) | the `:` before the property's type | there: `property M3 {OFF} : {ON} Integer` is silent |
  | W1055 (`published` without RTTI, 13.2.1) | the first `published` of the class | the token after that word |
  | W1020 (constructing a class with an abstract method, 12.2.4) | the token after the call | that token: `TA.Create {OFF}; {ON}` is silent |
  | H2509 (a type parameter named like a container's, 16.2.1) | the inner type parameter | there |
  | W1029 (duplicate constructor, 11.3.1) | the line after the one the file ends on | the unit's final `end.` |
  | W1024 / W1073, W1023, W1021 / W1022 (combining, comparing signed and unsigned, a comparison a constant decides; 4.2.1, 4.5) | the token after the operator's right operand | the token after the right operand: `I + C {ON} > 0` and `I + {ON} C` warn, `I + C > 0 {ON} then` does not; `I > C {ON} then` warns, `I > C then {ON}` does not |
  | W1012, W1013, W1018, W1071, W1072 (a constant outside its target, a literal 0 for a pointer, a case label, a value its target does not hold; 2.6.1, 10.1.2, 5.3.2) | the token AFTER the constant or the value - the `;`, `,`, `)`, `:` or `do` that follows it | that token: `{OFF} I := 3000000000 {ON};` and `I := {OFF} 3000000000 {ON};` warn, `I := 3000000000 {OFF}; {ON}` does not; `P := 0 {OFF}; {ON}` does not; `if B > 255 {OFF} then {ON}` does not |
  | W1057, W1058 (an implicit string cast, 7.3.2), W1014, W1061, W1062, W1063, W1064 (a constant truncated or narrowed, 7.1.3, 2.2.3) | the token AFTER the converted expression - the source of an assignment, an argument, an element - so the line of the `;`, `,` or `)` that follows it; for the operands of `+` or a comparison (4.7) the token after the RIGHT operand, for both | that token: `{OFF} U := A {ON};` and `U := {OFF} A {ON};` warn, `U := A {OFF}; {ON}` does not; `P(A {OFF}, {ON} A2)` does not; `U := A {OFF} + {ON} U2;` warns, `U := A + U2 {OFF}; {ON}` does not; `if A = U {OFF} then {ON}` does not |
  | W1059, W1060, W1044 (a string cast, 4.10) | the token after the cast's `)` | that token: `string(A {OFF} ) {ON};` warns, `string(A) {OFF}; {ON}` does not |
  | W1050 (a WideChar in a set expression, 2.4.1) | the token after the right operand of `in`; a set type's after the type | that token: `C in ['a' {OFF} ] {ON} then` warns, `C in ['a'] {OFF} then {ON}` does not |
  | W1068 (a string's element written, 7.2.1) | the token after `:=` | that token: `U[1] {OFF} := {ON} 'a'` warns, `U[1] := {OFF} 'a' {ON};` does not, `U[1] := 'a' {OFF}; {ON}` warns |
  | W1074 (unknown custom attribute) | the attribute | the attribute's own name token: `{OFF} [ {ON} Zork]` warns, `[ {OFF} Zork {ON}]` does not |
  | W1035, W1036 (return value undefined, variable not initialized), H2077 (value never used) | the function's `end`, the use, the assignment | the token after the routine's final `end` - its `;`: `{$HINTS OFF}` around the assignment alone changes nothing, `{OFF} end; {ON}` silences, `{OFF} end {ON};` does not |
  | H2164 (variable never used, 3.3.1) | the variable's name; an inline variable's at the token ending its body | the token after the final `end` of the OUTERMOST routine: a nested routine's and an anonymous method's rows answer there too (`end {OFF} ; {ON}` after the nested routine alone does not silence its rows, after the outer one silences both); a unit's or program's own variables and its initialization / finalization parts at its closing `end`, a unit with no such part at the `.` after it (`{OFF} end {ON} .` reports for that unit and is silent for a program) |
  | H2219 (private symbol never used, 11.2.1) | the member's name | twice: at the NAME token (`{OFF} F6 {ON} : Integer` and `procedure {OFF} M1 {ON};` are silent; off around the type or the word `procedure` alone is not), and at the unit's final `.` - `end {OFF} .` silences all of them, `{OFF} end {ON} .` none |
  | W1011, W1078, W1079, `{$MESSAGE}` | the text, the directive, the end of the unit | there, with every directive before it applied - a directive that IS the text after the final `end.` is not read: `{$WARN GARBAGE ERROR} end.` then `{$WARN GARBAGE OFF} text` is E1011, `end.` then `{$WARNINGS OFF}` and `text` W1011 |

  The rule behind the first rows is the one-token lookahead of 1.3.1's
  "Read at": a message the parser raises when it has finished a construct
  sees the state as of the token after it; a message of the flow analysis
  that runs when a routine is complete sees the state after its `end`.
  Appendix C gives the position in the items that have one.
- *After the unit's first error the routine-end messages stop*: a W1035 or
  H2164 of a routine after an `E2003` is not reported - of the routine
  holding the error, of every later one and of the unit's own variables -
  the ones of the routines before it are; a parse-time warning (W1000),
  `{$MESSAGE}` and H2219 (decided where names are bound, 11.2.1) still
  are.
- *Command line.* `-H-` / `-H+` hints off / on; `-W-` / `-W+` warnings off
  / on, `-W^` all warnings are errors; `-W-ID` / `-W+ID` / `-W^ID` one
  identifier off / on / error, the identifier case-insensitive, an unknown
  one `F1030 Invalid compiler directive: 'NOSUCH'`. The two levels are the
  source's: after `-W-` a `-W+ID` reports nothing in either order. The
  command line is every unit's start state and a source directive overrides
  it from its position on: `{$WARNINGS ON}` under `-W-`, `{$WARN X ON}`
  under `-W-X` or `-W^X`.
- *The project file.* MSBuild's DCC task turns `DCC_Hints` = `false` into
  `-H-`, `DCC_Warnings` = `false` into `-W-` and `error` into `-W^`, and each
  `DCC_<ID>` = `error` into `-W^ID` and, for the other two values, only what
  differs from the identifier's default: `false` into `-W-ID` for one on by
  default, `true` into `-W+ID` for one off by default (`DCC_SYMBOL_DEPRECATED`
  = `true` and `DCC_UNSAFE_CODE` = `false` pass nothing). The default is the
  task's own table, which is wrong for one identifier:
  `COMBINING_SIGNED_UNSIGNED64` is on in the compiler and off in the table,
  so its `true` passes `-W+COMBINING_SIGNED_UNSIGNED64` and its `false`
  passes nothing - the property cannot switch W1073 off. The values are case-insensitive
  (`False`, `ERROR`); the `-W^` comes before the per-id switches. Which
  identifier has a property, the one property that is misnamed and the
  identifiers that have none are C.1's ("MSBuild properties"). Any
  other value fails the build before dcc runs (`DCC_Hints` = `junk`:
  MSB4030) - msbuild 37.0.
- *`{$MESSAGE}`.* With no kind word or with `HINT` it is `H1054 <text>`,
  with `WARN` `W1054 <text>`, with `ERROR` `E1054 <text>` (the compile goes
  on), with `FATAL` `F1054 <text>` (it stops). The kind word is
  case-insensitive and needs no blank before the quote (`{$MESSAGE
  WARN'x'}`); `WARNING` is `E1030 Invalid compiler directive: 'WARNING'`, a
  missing or unquoted text E1030 `'MESSAGE'`. The text is one string
  literal (`'it''s'` prints `it's`); what follows it is ignored (`'a' 'b'`
  and `'a' + 'b'` print `a`). Its identifier is `MESSAGE_DIRECTIVE`, which
  governs BOTH letters when off - `{$WARN MESSAGE_DIRECTIVE OFF}` silences
  the hint form too - while `ERROR` (and `{$WARNINGS ERROR}`) raises the
  `WARN` form alone to E1054 and leaves the hint a hint. The hint form
  also answers to `{$HINTS OFF}`, the `WARN` form to `{$WARNINGS OFF}`,
  each not to the other's.
- *W1074 switched off is W1025* - C.2.26.
