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
  (dcc64 37.0, 2026-10-02): plain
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
  'UNIT' expected but 'INTERFACE' found`, `X unit U;` is `E2029 'UNIT'
  expected but identifier 'X' found`, and `unit;` is `E1038` (1.1.2).
- ⚠️ *A file that starts at an identifier is a program of that name* (dcc64
  37.0, 2026-12-21): the identifier alone - dotted and `&`-escaped too - is
  the heading, with no `program`, no parameter list and no `;`. `X begin
  end.`, `X.Y begin end.` and `X uses System.SysUtils; begin
  Writeln(IntToStr(1)); end.` compile; `X var V: Integer; begin end.` is
  `H2164 Variable 'V' is declared but never used in 'X'`, `X var X:
  Integer;` is `E2004`, and `X.V` names the variable `V`. What follows the
  name is the program's text: `X;` is `E2029 Declaration expected but ';'
  found`, `X (A, B);` the same at the `(`.
- *Text before the heading word hides the heading* (dcc64 37.0, 2026-12-20
  and 2026-12-21). The file's first token decides what the file is, so a
  `program` or `library` after another token is no heading but a word where
  a declaration is expected: `X program P; begin end.` is `E2029
  Declaration expected but 'PROGRAM' found` at the `program` (`X` is the
  program's name, above), `interface program P;` the same at `interface`,
  `; program P;` at the `;`, `1 program P;` at the number. The heading is
  then part of what the recovery skips (B.12): `X program P; var P:
  Integer;` is no `E2004`, and a `uses` clause behind such a heading is
  skipped with it - its units are not loaded, and a name of theirs is
  `E2003`.
- ⚠️ The file ends with `end.` - the trailing **`.`** terminates the compilation
  unit; tokens after it are ignored. Not even lexed for errors: a change
  note after `end.` with an apostrophe (`don't`) is no E2052, only `W1011
  Text after final 'END.' - ignored by compiler` - in a unit as in a
  program (dcc64 37.0, 2026-10-15).
  What counts as text, and where the warning stands (dcc64 37.0,
  2026-11-13): spaces, line breaks,
  any control character (`#26` too) and `//` comments are not text - `end.
  // done` and a file of such lines after `end.` give no W1011. Anything
  else is: a word, a number, a `.`, a quote, a directive (`{$R+}`, a dead
  `{$IFDEF NOPE}x{$ENDIF}`), and also a `{ }` or `(* *)` comment alone. The
  warning is on the line where that FIRST element ends - a comment over
  lines 4 to 6 warns on 6, one left unclosed on the file's last line, a
  word on its own line; what follows it does not matter.
- ⚠️ *What follows the final `end.` is a conditional branch not taken*
  (1.3.2) that nothing closes: it is read by the skipper of 1.3.2 and by
  nothing else (dcc64 and dcc32 37.0, 2026-12-01; dcc64 37.0, 2026-12-20).
  So the conditional directives there are matched, an `{$IF}` / `{$ELSEIF}`
  expression is evaluated for its errors, a closer is checked against
  `{$LEGACYIFEND}`, and no other directive is read, on the line of the
  `end.` as on a later one - all as 1.3.2 says of a skipped branch. What
  that gives here:
  - *The conditionals.* A balanced `{$IFDEF X} ... {$ELSE} ... {$ENDIF}`
    reports nothing and nothing in either branch is read. `{$IF 1}{$ENDIF}`
    there is `E2012`, `{$IF System.Nope > 1}` `E2003`, `{$IFDEF}` `E2173`,
    while `{$IF Zork > 1}` - a bare name that does not resolve - is no
    error; under `{$LEGACYIFEND ON}` an `{$IF True}{$ENDIF}` there is the
    `E2029 $IFEND expected` of 1.3.2. An `{$ENDIF}` or `{$ELSE}` with
    nothing open is `E1030 Invalid compiler directive: '$ENDIF'`
    (`'$ELSE'`), printed before the W1011 of the same line, and the
    skipping goes on; an `{$IFDEF}` or `{$IFOPT}` left open there is W1011
    and then `E2280 Unterminated conditional directive`, reported at that
    directive, as is one opened before the `end.` and never closed (two of
    them: two rows, the inner first).
  - *Every other directive.* `{$MESSAGE 'x'}` prints nothing - the `ERROR`
    and `FATAL` kinds too; `{$I nosuch.inc}` is no F1026; `{$WARN NOSUCH
    OFF}` no E1030 and a valid `{$WARN}` changes no state (after
    `{$PUSHOPT}`, `end {$WARN MISSING_POPOPT OFF} . {$WARN MISSING_POPOPT
    ON}` is silent, and `end.` then `{$WARN MISSING_POPOPT OFF}` warns);
    `{$L nosuch.obj}` no error; `{$POPOPT}` no W1078, and neither it nor a
    `{$PUSHOPT}` counts for W1079 (`{$PUSHOPT} begin end.` and then
    `{$POPOPT}` is W1079, 1.3.4). A directive between the `end` and its `.`
    is before the end and is read (`end {$MESSAGE 'x'} .` prints x).
  - *Where the skipping ends:* where the OUTERMOST conditional open at the
    `end.` is closed - at its `{$ENDIF}` / `{$IFEND}`, its `{$ELSE}` and
    `{$ELSEIF}` branches skipped with the rest - or, with none open, at the
    end of the file that holds the `end.`. `{$IFDEF MSWINDOWS} end. {$ELSE}
    end. {$ENDIF}` and then `{$MESSAGE 'x'}` prints x, and a `{$PUSHOPT}`
    there is W1079; with two conditionals open at the `end.` a directive
    between the two `{$ENDIF}`s is not read, one after the second is.
    Behind that point directives are read up to the first token of text,
    and none after it (`{$ENDIF}`, `foo`, `{$MESSAGE 'x'}` prints nothing);
    a `{$I nosuch.inc}` there is no F1026.
  - *An `end.` an include file supplies* ends the reading of that include
    alone: the rest of the include is skipped as above, and its includer is
    read on as source - a directive after the `{$I}` is read (`{$MESSAGE
    'y'}` prints y, `{$POPOPT}` is W1078, `{$PUSHOPT}` W1079, a further
    `{$I}` is opened), a comment there is a comment, and the first token
    there is the text W1011 names when the include's own rest held none:
    `{$I wend.inc}` with `begin end.` in `wend.inc`, then `foo` on the
    program's line 3, warns on line 3 of the program; with a `{$MESSAGE
    'x'}` after the `end.` in `wend.inc` the W1011 is the include's line
    and the program's `foo` gives no second one. One W1011 a module.
  - *The first token of text ends the reading of the file that holds it,
    whichever file that is* (dcc64 and dcc32 37.0, 2026-12-01): the rest of
    that file is not read for directives (an `{$I}` in it opens nothing),
    and the files above it go on being read as source, in full. With the
    `end.` in `wend.inc` and its rest blank, `{$I tail.inc}` after it in
    the program and `{$MESSAGE 'one'}`, `foo`, `{$MESSAGE 'two'}` in
    `tail.inc`: `one` prints, W1011 stands at `foo`, `two` does not, and
    the program's `{$MESSAGE}` after the `{$I}` prints; a `foo` in the
    program itself ends the program's reading (a later `{$I}` is not
    opened, a later `{$MESSAGE}` not printed). When the include holding the
    `end.` has an element of its own behind it (a directive counts: W1011
    stands there), that is where the text is - nothing is cut in the
    files that follow, `tail.inc` is read to its end. Directives read
    before the text token in a nested include count as read (`{$I
    tail2.inc}` before the `foo`: its `{$MESSAGE}` prints, and the file
    that opened it is cut at its own `foo`). Probes: `warnbreadth`
    `t2_i1` - `t2_i4`, `t2_j1` - `t2_j3`.
  - *An `end.` that does not end the module* - after a routine's body
    (`E2029 ';' expected but '.' found`), inside a statement, after a
    record type, after a unit's `interface` with no `implementation` - is
    that error, and the text after it is read as ever (a `{$MESSAGE}` there
    prints).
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
  importers); names in `implementation` are unit-private - two nested
  scopes for lookup (3.3.2).
- ⚠️ *...but one scope for redeclaration.* An `implementation` declaration that
  takes an `interface` name is `E2004 Identifier redeclared` - a `var` beside an
  interface `var`, a `type` beside a `const`, a routine beside a `type`, a
  `label`, an enumeration value on either side (dcc64 37.0, 2026-09-27).
  Three kinds of pair compile: a routine's implementation or an overload the
  implementation adds (their mismatches are `E2037`/`E2267`) - but a second
  implementation-section routine with the parameter types of an interface
  routine already implemented is `E2004` at it, with `overload` or not
  (`function F(A: Integer)` declared and implemented, then `function F(B:
  Integer)` again; `F(const S: string)` there is `E2267`; dcc32 37.0,
  2026-12-11), a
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
  column do not matter), under `-$D- -$L-` the files are identical
  (dcc64/dcc32 37.0, 2026-09-29).
- *The `finalization` part is a block of its own for labels.* A `label`
  section of the implementation reaches the `initialization` part (and the
  bare `begin`), where its labels are set and jumped to as in a routine; in
  the `finalization` part they are not declared: `L:` there is `E2003
  Undeclared identifier: 'L'`, `goto L` `E2093 Label 'L' is not declared in
  current procedure` - the rows of a label of an outer routine used in a
  nested one (5.6.4). A label may stand last in the `initialization` part,
  its statement the empty one before `finalization` (5.6.4). dcc64 37.0,
  2026-12-10.
- ⚠️ *The unit's declared name must match its file name* (dotted names too:
  `unit MyProject.Unit1;` must live in `MyProject.Unit1.pas`) -
  dcc32 37.0: a file `Foo.pas` containing `unit Bar;` fails with
  `E1038 Unit identifier 'Bar' does not match file name`, and any program that
  `uses` it fails to build at all (`F2063 Could not compile used unit`). It
  does NOT apply to a program, a library or a package: `program
  Zed;` in `Q.dpr` builds `Q.exe`, `library Zed;` in `Q.dpr` builds `Q.dll`,
  and `package Zed;` in `Q.dpk` builds `Q.bpl` beside `Zed.dcp` (the `.dcp`
  takes the package's name, which a `requires` clause names) - dcc64 37.0,
  2026-10-11. A rename of such a header obliges no file rename.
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
  of the unit's own names (`U.P` in U's initialization; what it reaches:
  1.2.3). dcc64 37.0, 2026-09-27. This is the other side of §1.2.1's hiding
  rule: a declaration may hide a USED unit's name, never its own module's.
  A dotted module name is hidden like a used unit's, by a declaration of
  its HEAD: after `var NS` in `unit NS.U`, `NS.U.X` is `E2018` (1.2.3).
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
- *Entry clauses (dcc64 37.0, 2026-10-01):* `index`, `name` and `resident` come in THAT order only, each at most once - `Q name 'a' index 3`, `Q resident name 'a'`, a repeated `name` / `index` / `resident` are all E2029 (", or ; expected"). `name` and `index` take any constant expression (`name 'a' + 'b'`, a named constant); an overload is picked by a parameter list - `P(A: Integer) name 'a'` (parameter NAMES are required: `P(Integer)` is E2067) - and the same routine may be exported twice under two names. An entry may be a bare `Q;`.
- ⚠️ *A library may omit the main `begin`-block entirely:*
  `library X; ... exports Foo name 'Test'; end.`;
  so may a program (1.1.1).
- ⚠️ *Where `exports` may stand, and what it names* (dcc64 37.0,
  2026-10-30): at the global level of a library, of a unit - its interface
  or its implementation section, the entries taking effect when the unit
  is linked into a library: an `ExportsClause` is a declaration, not a
  part of the library file alone - and of a PROGRAM too (`program P;
  procedure Q; ... exports Q; begin end.` compiles); inside a routine it is `E2191 EXPORTS allowed only at global
  scope`. An entry is a routine's name, unit-qualified if wanted (`exports
  UExp.Q name 'q1';` compiles); a class's static class method is not
  exportable - `exports TK.S` is `E2276 Identifier 'TK' cannot be exported`.
- `requires`/`contains` are package-only clauses: `requires` names other
  PACKAGES, not units (their `.dcp` files are, transitively, where a unit
  with no source and no `.dcu` is found - 1.2.2), dotted names
  included - `requires rtl, Nope.Sub.Pkg;` parses and fails only on the
  lookup (`E2202 Required package 'Nope.Sub.Pkg' not found`, reported as
  Fatal), while a string there is `E2029 Identifier expected but string
  constant found` (dcc64 37.0, 2026-10-30); `contains` names
  units and - like a program's `uses` - may bind each to a source path with
  `in 'path'` (`System.SysUtils in 'sys\System.SysUtils.pas'`,
  dcc-verified), so a package's `contains` list is its units as a program's
  `uses` is.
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

- ⚠️ *The order of the entries counts:* when the same identifier is exported
  by several used units, the **last unit in the `uses` list wins** (3.3.2,
  step 6 of the chain).
- *Interface vs. implementation uses - circularity:* a cycle made only of
  INTERFACE `uses` is fatal, `F2047 Circular unit reference to 'UC1'`
  (UC1's interface uses UC2, UC2's interface uses UC1); the same cycle
  closed through an `implementation` uses compiles (UC3's interface uses
  UC4, UC4's implementation uses UC3). dcc64 37.0, 2026-10-30. It is reported
  once, at the entry that closes the cycle in compile order - from `program
  Circ; uses UC1;` that is UC2's `uses UC1` (`UC2.pas(3)`), not UC1's `uses
  UC2`. A unit naming itself is F2092 (below), not this.
- *The compile order.* Units are compiled depth-first, in the order of the
  `uses` entries as the text gives them - a package's `contains` entries
  are its `uses` entries here: for each unit its interface `uses`, then its
  text up to `implementation`, then the implementation's `uses`, then the
  rest. A unit is compiled when its entry is first reached; one already
  begun or done is not begun again, so a cycle ends where it closes. What
  an error (1.3.6) and a `{$MESSAGE FATAL}` (1.3.6) cut off is stated in
  this order (dcc64 and dcc32 37.0, 2026-12-01).
- *One clause per section, right after its header:* a second `uses`, and a
  `uses` after a declaration (`program P; const A = 1; uses X;`), is `E2029
  Declaration expected but 'USES' found` (dcc64 37.0, 2026-10-30) in a
  program and in a unit's interface and implementation alike (2026-11-20).
  ⚠️ It is the one error the clause gives: `uses` resumes no declarations,
  so the recovery of B.12 skips the clause - over as many lines as it
  takes - and its units are not loaded: `uses NoSuchUnit;` there is no
  F2613, and a name of a unit listed only there is `E2003 Undeclared
  identifier` (`uses System.Classes;` after a constant, then `var L:
  TList;`).
- *Only ANOTHER unit can be used.* A unit naming itself is `F2092 Program or
  unit 'Unit1' recursively uses itself`; a program file found under the name
  is compiled as a unit and fails (`E2029 'UNIT' expected but 'PROGRAM'
  found`); `System` and `SysInit` are `E2004`, units named twice (below) -
  dcc64 37.0, 2026-10-13. The name decides, compared without case: a
  unit's `uses` naming it in either section (`uses SysUtils, U` in `unit
  u`, a dotted `a.b` in `unit a.b`), with an `in` path too, and a program
  naming its own name (`program pg; uses pg;`, `program u; uses u in
  'u.pas'` although `u.pas` is a unit) are each F2092 at the item, which
  names the module as its header spells it. dcc64 37.0, 2026-12-02.
- ⚠️ *The interface section sees its own `uses` only.* A name in the
  interface resolves through the interface clause even when an
  implementation-used unit, listed later, declares it too: with
  `interface uses UA; var G: TFoo; H: TGen<Integer>; type TD =
  class(TFoo)` and `implementation uses UB`, both units declaring `TFoo`
  and `TGen<T>`, `G`, `H` and `TD`'s ancestor are UA's. In the
  implementation both clauses are visible, the implementation's first
  (§3.3.2 step 6).
- A unit named twice - in both clauses, or twice in one - is `E2004
  Identifier redeclared` at the second entry. dcc64 37.0, 2026-10-12.
  The UNIT decides, not the spelling: under `-NSSystem`, `uses
  System.SysUtils, SysUtils;` and `uses SysUtils, System.SysUtils;` are both
  `E2004 Identifier redeclared: 'System.SysUtils'` - the message names the
  unit as resolved (1.2.2), whichever entry is the second - and `uses
  System;` / `uses SysInit;` is the same case, the implicit entry of 1.2.4
  being the first (dcc64 37.0, 2026-12-20). A unit reached a second time
  through an ALIAS (`-A`, 1.2.2) is no clash: under
  `-AFoo=System.SysUtils`, `uses System.SysUtils, Foo;` compiles in either
  order, while `uses Foo, Foo;` is `E2004 Identifier redeclared: 'Foo'`
  (dcc64 37.0, 2026-12-21).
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
  identifier at all (1.2.3), so a declaration spelled like it hides nothing:
  `uses System.SysUtils; type SysUtils = Integer;` compiles and
  `System.SysUtils.TBytes` still works (2026-10-12); a declaration spelled
  like its HEAD hides the whole qualifier (1.2.3). The module's OWN name is
  the exception - redeclaring it is E2004 (§1.1.2).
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
    state AT the name (1.3.6).
  - *A unit carrying a kind is silent about that kind inside*: no W1006 for
    the deprecated units a deprecated unit uses, no W1000 for the deprecated
    symbols it uses (2.5.3); the other kinds report.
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
- *Unit scope names* (a project setting, `-NS`) let `Classes` resolve to
  `System.Classes` implicitly: configuration, not syntax - the clause holds
  the name as written.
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
the pinned `Acme.Forms` is not reached (dcc64 37.0, 2026-10-10).

A name no step resolves is fatal: `F2613 Unit 'X' not found.`, from a
program's `uses` and from a unit's alike. `F1027 Unit not found: 'System' or
binary equivalents (.dcu)` is said of `System` alone, when the search path
does not hold it (dcc64 / dcc32 37.0, 2026-11-29). The fatal error ends
the compile: nothing after it is reported, not even an error a unit EARLIER
in the clause would explain - `uses U1, U2;` with `U2` missing and `U1`
declaring `var Refresh: Integer` prints F2613 alone for a statement
`Refresh;`, since `U2`, the later unit, would decide what `Refresh` is
(3.3.2: the last unit of the clause wins). A tool that reads on past a
missing unit has no verdict that rests on a name's binding (dcc64 37.0,
2026-12-02).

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

- ⚠️ *Which leading segments are the unit.* `A.B.C` could be unit `A.B`
  member `C`, unit `A` member `B` member `C`, or the unit `A.B.C`; the
  syntax does not tell, so the dotted name is kept as written until names
  are resolved. The rule is the name resolution order's (3.3.2, step 4):
  the HEAD identifier is looked up like any other name, and when nothing
  nearer than the unit level takes it, the LONGEST dotted prefix that
  spells a unit qualifier (next note) is the unit and the rest are members.
  With units `A` (a record variable `B` with a field `C`) and `A.B` (a
  constant `C`) both used, in either order, `A.B.C` is the constant; with
  `A` alone used it is the field; and a local variable `A` takes the name
  from both (dcc64 37.0, 2026-11-29).
  So every name that outranks a used unit hides it as a qualifier's head -
  not only a local or a declaration of the unit itself: in a method's body,
  a member of the class or of an ancestor declared in ANOTHER unit (`TDer =
  class(TBase)`, TBase with a method `QLib2`: `QLib2.GV` in TDer's method
  is `E2018 Record, object or class type required`, the same text compiles
  in a plain routine of the unit); in a `with` body, a target's member
  (5.7: `with B do QLib2.GV` is E2018); and the head of a DOTTED entry too
  - with `uses Winapi.Windows`, a field named `Winapi` makes
  `Winapi.Windows.GetCurrentProcess` in the class's method E2018 (dcc64
  37.0, 2026-10-03).
  The head of a dotted unit name - a used unit's or the module's own -
  stands between step 4 and step 6 of that order (dcc64 37.0, 2026-12-20):
  a declaration of the module itself takes it (`unit NS.U; ... var NS:
  Integer;` makes `NS.U.X` in that unit `E2018`; a program's `var Ns2`
  beside `uses Ns2.Uu` makes `Ns2.Uu.X` E2018), an identifier a used unit
  exports does not, in either order of the entries: with `UHide` declaring
  `var Ns2`, `uses Ns2.Uu, UHide` and `uses UHide, Ns2.Uu` both compile
  `Ns2.Uu.X`, and a bare `Ns2` there is the qualifier (`Ns2 := 1` is `E2029
  '.' expected but ':=' found`). With `System` for a head, `uses
  System.SysUtils; var System: Integer;` makes
  `System.SysUtils.IntToStr(1)` `E2003 Undeclared identifier: 'SysUtils'`.
- ⚠️ *A unit qualifies by the name WRITTEN in the `uses` entry - whole, never
  its last segment.* An undotted entry is an identifier in the outermost scope:
  with `uses Log` (resolved by `-NS Ns` to `Ns.Log`), `Log.Tail` qualifies and
  `Log('a')` is E2029 - the unit name hides the unit's own routine `Log`. A
  dotted entry declares no single identifier at all: with `uses Ns.Log`,
  `Log('a')` calls the routine and `Log.Tail` is E2035 (the routine, called
  short of its argument); with `uses Ns.Other`, `Other.F` and a bare `Other` are
  E2003; with `uses System.SysUtils`, `SysUtils.IntToStr` is E2003, under
  `-NSSystem` too; in unit
  `Ns.Own`, `Own.G` is E2003 while `Ns.Own.G` compiles. A namespace-resolved
  entry does not qualify by its resolved name either: `uses B.C` resolved by
  `-NS A` to `A.B.C` takes `B.C.T`, and `A.B.C.T` is E2003 - except under
  `System`, which is a unit itself: with `uses SysUtils`, `System.SysUtils.
  IntToStr` compiles. dcc64 37.0, 2026-11-29.
- ⚠️ *A unit qualifier is never a value or a type.* A name the order
  resolves to a unit qualifier - an undotted `uses` entry, a dotted entry
  written whole (`System.SysUtils` with `uses System.SysUtils`) or its
  leading segments (`Ns` with `uses Ns.Uu`), `System`, `SysInit`, the
  module's own name - and not followed by a dot is `E2029 '.' expected but
  X found` at the token after it, wherever it stands: `X := U;`, `U(1)`,
  `Writeln(U)`, `SysInit + 1`, `if P then` (the program's name), `with U
  do`, `NameOf(System)`, `SizeOf(System)`, a variable's type `Y: U`, a
  parameter default `= System`, a typed constant's value, a `case` label
  (dcc64 37.0, 2026-12-11). A dotted entry's LAST segment alone is no
  qualifier: with `uses Ns.Uu`, a bare `Uu` is `E2003`.
- ⚠️ *What a unit qualifier reaches* (dcc64 37.0, 2026-11-13): the unit's
  interface, and a missing member is
  `E2003 Undeclared identifier` on the MEMBER - `System.Missing`,
  `ThisUnit.Missing`, `System.SysUtils.Missing`, a type `System.TMissing`, an
  ancestor `class(System.TMissing)`, a call `System.Missing(1)` - in a
  method body, a type declaration and a with body alike, once the name is
  the unit's: `UPr.Missing2` in a class with no member named UPr,
  `F: UPr.TMissing` in a class, `with R2 do UPr.Missing3` over a record with
  no such field are each E2003, while an inherited field `UPr` (in a
  method's body) or a with target's (in its body) takes the name, so
  `UPr.Count` is that field's. Beyond the interface:
  - *`System` qualifies the compiler-provided names too*, though nothing
    declares them: every intrinsic (`System.Length(S)`, `System.SizeOf(I)`,
    `System.Write(1)`, `System.Exit`, `System.Halt`, `System.Delete(S, 1,
    1)`, `System.Inc(N)`), the predefined types (`System.Integer(1)`,
    `System.Pointer(nil)`) and the keyword types (`System.string`,
    `System.file`). It is the way to the intrinsic past a member of the
    same name (`System.Delete` inside a class with its own `Delete`).
  - *A unit qualifying itself reaches its implementation's declarations
    made so far* as well as its interface's, and never a member of the
    enclosing type (`ThisUnit.ImplVar` from a routine below the variable
    compiles): `Xq.Own.QoHash(1, 2)` in a method of a class with its own
    `QoHash` calls an implementation-only routine, `Xq.Own.QoVer` reads an
    implementation constant past a same-named static method (dcc64 37.0,
    2026-10-08).

### 1.2.4 Implicit units (`System`, `SysInit`)

| | |
|---|---|
| **Introduced** | Turbo Pascal (`System`); `SysInit` early 32-bit Delphi |
| **Deprecated** | - |
| **Status** | ✅ Current |

Every unit's interface scope is seeded with **two** units it never names in a
`uses` clause: `System` and `SysInit`.

**Semantics & parsing notes**

- `System` declares the predefined names (`TObject`, `Integer`,
  `sLineBreak`, ...); `SysInit` is used the same way, for a smaller set of
  startup globals - `HInstance`, `ModuleIsLib`, `ModuleIsPackage`,
  `DllProc`. A unit with an **empty** `uses` clause, or none at all, compiles
  a body that reads `HInstance` or `ModuleIsLib` (dcc-verified).
- Neither can be named in a `uses` clause: `uses System;` and `uses
  SysInit;` are each `E2004 Identifier redeclared` - a unit named twice
  (1.2.1). Neither of the two is seeded with itself; `SysInit`, with no `uses` clause of its own, gets
  `System` as every unit does.
- Both are last-resort scopes: a name that no local scope and no `uses`
  entry declares is looked up in `System` first, then in `SysInit`, before
  it is undeclared - a plain reference and an inherited-member lookup
  inside a method body alike (3.3.2).
- Both names also QUALIFY with no `uses` entry: `SysInit.HInstance` is
  written exactly like `System.TObject`, and reaches the variable where a
  with target's field `hInstance` hides the bare name. The qualifier is no
  symbol of the unit: `SysInit` there is a unit name, like `System` and the
  unit's own name. What the `System` qualifier reaches - the unit's
  interface and the compiler-provided names - is 1.2.3's.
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

- Many switches change the **semantics** of the text after them:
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
  - *A long form takes one option and needs its word.* `{$RANGECHECKS}`,
    `{$RANGECHECKS +}` and `{$RANGECHECKS+}` are `E1030 Invalid compiler
    directive: 'RANGECHECKS'`, and so is a word the option does not take
    (`{$MINENUMSIZE ON}`, `{$APPTYPE BOGUS}`); what each takes is the table
    of the long directives below. No second option follows in the same
    braces: `{$RANGECHECKS ON,Q+}` and `{$RANGECHECKS OFF, OVERFLOWCHECKS
    OFF}` change R alone (nothing is read after the last argument, below).
  - *An unknown directive is an error, not a comment*: `{$FOOBAR}` in live
    text is `E1030 Invalid compiler directive: 'FOOBAR'`; in a skipped
    branch it is not read (1.3.2). The name is the whole identifier
    (`{$RANGECHECKSX ON}`: `'RANGECHECKSX'`, `{$IFOPTX}`: `'IFOPTX'`), and
    a long form's E1030 quotes the name as written (`{$WeakLinkRTTI
    MAYBE}`: `'WeakLinkRTTI'`). A directive with no name quotes a `$` and
    the character after it: `{$}` is `'$}'`, `{$ R+}` and `{$ }` `'$ '`,
    `{$1}` `'$1'`, `{$+}` `'$+'`, `{$_X}` `'$_'`; in a group, `{$R+,,Q+}`
    is `'$,'`, `{$R+,1}` `'$1'` and `{$R+,Q+,}` `'$}'` (dcc64 37.0,
    2026-12-02).
  - ⚠️ *The arguments stand on the directive's first line* (dcc64 37.0,
    2026-12-20; the directives of 1.3.6: dcc64 and dcc32 37.0, 2026-12-01).
    What a later line of the same braces holds is no argument, and the
    directive is judged by its first line alone: `{$DEFINE` NEWLINE `FOO}`
    and `{$IFDEF` NEWLINE `BAR}` are E2173 (1.3.2), `{$IFOPT` NEWLINE `R-}`
    is E1030 `'$IFOPT'`, `{$I` NEWLINE `q.inc}` E1030, `{$M 16384,` NEWLINE
    `1048576}` E1030 `'$M'`, and `{$RANGECHECKS`, `{$APPTYPE`, `{$ALIGN`,
    `{$IMAGEBASE`, `{$EXTERNALSYM`, `{$DESCRIPTION` and `{$TEXTBLOCK` with
    their argument on the next line are each E1030 naming the directive;
    `{$WARN}`, `{$WARNINGS}`, `{$HINTS}` and `{$MESSAGE}` the same (what
    they quote and leave behind: 1.3.6). A group cut by a line break keeps
    what its first line set: `{$R+` NEWLINE `,Q+}` sets R alone. A
    directive with no argument is complete on its first line (`{$PUSHOPT`
    NEWLINE `}`, `{$ELSE` NEWLINE `x}`, `{$ENDIF` NEWLINE `y}`). The
    exceptions are the directives that read an EXPRESSION, which goes on
    over the lines: `{$IF}` / `{$ELSEIF}` (`{$IF` NEWLINE `True}` is taken,
    `{$IF True and` NEWLINE `False}` is not, `{$IF Defined(` NEWLINE
    `MSWINDOWS)}` is; 1.3.8) and `{$SETPEFLAGS}` / `{$SETPEOPTFLAGS}`
    (`{$SETPEFLAGS` NEWLINE `1}` compiles; dcc64 37.0, 2026-12-21).
  - *Nothing is read after the last argument* (dcc64 37.0, 2026-12-20):
    the text between a directive's last argument and its closing brace -
    words, a comma and a further switch - is not read and is no error.
    `{$RANGECHECKS ON junk}`, `{$APPTYPE CONSOLE junk}`, `{$ALIGN 4 junk}`,
    `{$MINENUMSIZE 4 junk}`, `{$SCOPEDENUMS ON junk}`, `{$IMAGEBASE $400000
    junk}`, `{$DESCRIPTION 'x' junk}`, `{$M+ junk}`, `{$TEXTBLOCK LF junk}`,
    `{$INLINE AUTO junk}`, `{$DEBUGINFO 1 junk}`, `{$EXTERNALSYM X junk}`,
    `{$HPPEMIT 'x' junk}`, `{$SETPEFLAGS 1 junk}`, `{$LIBSUFFIX 'x' junk}`,
    `{$E dll junk}` and `{$UNDEF FOO junk}` compile, and `{$POINTERMATH
    ON,R+}` leaves R as it was. The conditional directives' cases are
    1.3.2's, `{$WARN}`'s and `{$MESSAGE}`'s 1.3.6's. A number is cut the
    same way - only its leading digits are read (`{$ALIGN 4X}`,
    `{$MINENUMSIZE 1X}` compile). Three exceptions:
    - a switch group is read to its end: a comma with no blank goes on
      (`{$R+,Q+}`), and what is no item there is E1030 (above); the unread
      text begins at the first other character after an item (`{$R+ ,Q+}`,
      `{$R+junk}`);
    - `{$RTTI}` reads its whole text: `{$RTTI EXPLICIT FIELDS([]) junk}` is
      `E1030 Invalid compiler directive: 'RTTI'` (19.2.1);
    - a file name followed by a blank and more text is no name, and the
      directive does nothing and reports nothing: `{$I q.inc junk}` includes
      no file (1.3.3), and `{$I nosuch.inc junk}`, `{$L nosuch.obj junk}`
      and `{$R nosuch.res junk}` - `{$INCLUDE}`, `{$LINK}` and `{$RESOURCE}`
      alike - are no error, where `{$L nosuch.obj}` and `{$R nosuch.res}`
      are `E1026 File not found`.
  - *A letter alone or with a blank.* `{$B}`, `{$E}` and `{$Z}` compile;
    every other letter alone is E1030 (`{$C}`: `'$C'`; `{$A}`, `{$D}`,
    `{$Y}` quote the closing brace too: `'$A}'`). With a blank after it a
    letter is accepted and changes nothing (`{$B +}`, `{$C ON}`), but for
    `A`, `Y` and `Z`, whatever follows the blank (`'$A '`, `'$Y '`, `'$Z '`;
    a digit is quoted too, `{$A 16}`: `'$A 1'`); for `D`, anything but the
    quoted text of its description (`{$D 'x'}` compiles; `{$D BOGUS}` is
    `'$A '` and `{$D +}` `'$Z '`); and for `M`, whose parameter form is a
    number, decimal or hexadecimal, of at least 1024, and after a comma a
    second one no smaller than the first; what follows is not read
    (`{$M 16384,1048576}`, `{$M $4000,$100000}`, `{$M 1024}`,
    `{$M 16384 1048576}`, `{$M 16384,1048576,1}` compile; `{$M 1}`,
    `{$M 1023}`, `{$M $10,$20}`, `{$M 16384,16383}`, `{$M 65520,0,655360}`,
    `{$M 16384,}`, `{$M ,1}`, `{$M 16384,X}`, `{$M *}`, `{$M +}` and
    `{$M BOGUS}` are `'$M'`). A group's last item that is
    a lone letter quotes it: `{$Q+,R}` is `'$R'`. A letter glued to a letter
    is a name (`{$BX}`: `'BX'`), glued to a digit E1030 unless the letter
    table gives that digit (`{$C1}`: `'$C1'`) (dcc64 37.0, 2026-12-02).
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

  A long form outside this table moves no letter - the per-directive check
  is under the table of the long directives, below.
- ⚠️ *Where each switch is read.* A switch that changes a name or a type is
  read at one position of the construct it governs, not at its
  declaration's in general (dcc64 37.0, 2026-11-13):

  | Switch | What it changes | Read at |
  |---|---|---|
  | `{$T}` / `{$TYPEDADDRESS}` | `@X` is a `^T` of X's type, two typed pointers of one base meet (4.8, 10.1.5) | the `@`; for two pointer variables the statement |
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
- ⚠️ *A long form of the letter table moves the letter `{$IFOPT}` reads*,
  the ones without a letter of their own in the docs' table too:
  `{$TYPEINFO ON}` is `M+`,
  `{$DEFINITIONINFO ON}` is `{$YD}` and reads as `Y+` (its `OFF` as `Y-`),
  `{$STACKCHECKS ON}` is `S+`. The forms with a digit or a letter: `{$D0}`
  is `D-`, `{$D1}` and `{$D2}` are `D+`, `{$YD}` is `Y+`; `{$A4}` is `A+`,
  `{$A1}` `A-`, `{$Z2}` `Z+`. A group goes on after `{$D1,R+}` (R+), but
  not after `{$YD,R+}` - the R+ is dropped (dcc64 37.0, 2026-10-15).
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
  applied in order, an include's at its `{$I}` (dcc64 37.0, 2026-10-15).
  The hint and warning states (1.3.6) and the conditional symbols (1.3.7)
  are scoped the same way.
- ⚠️ *The start state* - what `{$IFOPT}` sees before any directive - is the
  table's with no configuration (`N+` included, though `$N` governs
  nothing). The command line's `-$` switches change it for every unit, by
  the in-file forms above: `-$D0` is `D-`, `-$D1` `D+`, `-$YD` `Y+`, `-$A4`
  `A+` with the cap 4, `-$Z2` `Z+`. A project file reaches the compiler as
  exactly such switches - `DCC_Optimize=false` becomes `-$O-`,
  `DCC_DebugInformation=0` `-$D0`, `DCC_SymbolReferenceInfo=1` `-$YD`,
  `DCC_Alignment=4` `-$A4` - so a Release configuration takes the `{$IFOPT
  D-}` branches (dcc64 37.0 and msbuild, 2026-10-15).

**The long directives** - every directive with a name, by family, with the
argument each takes (dcc64 37.0, 2026-12-02; the rows that say so
2026-12-20 and 2026-12-21). The ones with no effect on the token stream are
still directives the compiler knows; a name it does not know is E1030 (the
forms, above). An argument of another class than the directive's is E1030
naming the directive, and changes nothing; where the argument stands and
what may follow it are the two rules of the forms. The classes:

- *switch* - `ON` or `OFF`, in any case; a number, a quoted `'ON'`, a
  sign, `AUTO` or nothing is E1030;
- *optional switch* - `ON`, `OFF`, nothing, or a sign or text that is no
  word or number (`{$RUNONLY +}`); a word or a number other than `ON` /
  `OFF` is E1030;
- *number*, *quoted text*, *identifier* (`E2003` for one not declared),
  *one word* of those listed, *anything* (never an error).

| Family | Directives, by argument | Effect |
|---|---|---|
| Switches with a letter | *switch:* the long forms of the letter table; `DEBUGINFO` takes the numbers 0, 1 and 2 too, exactly (`{$DEBUGINFO 3}`, `{$DEBUGINFO 1X}` and `{$DEBUGINFO 01}` are E1030), `ALIGN` the numbers 1, 2, 4, 8, 16 too, decimal or hexadecimal (`{$ALIGN $10}`), `METHODINFO` reads as `M` (the letter table). *number:* `MINENUMSIZE`, 1, 2 or 4 alone | the option state of this section, each moving its letter (`{$X+}` / `{$X-}`, long `{$OPTIMIZATION ON}`); saved and restored by `{$PUSHOPT}` / `{$POPOPT}` (1.3.4) |
| Language switches with no letter | *switch:* `SCOPEDENUMS` (ch.02), `POINTERMATH` (ch.04, ch.10), `ZEROBASEDSTRINGS` (7.2.1: the index base and `Low` / `High` of `string`, `AnsiString`, `WideString`; read at the indexing expression; default OFF), `HIGHCHARUNICODE`, `LEGACYIFEND` (1.3.2); `INLINE` takes `AUTO` too. *one word:* `TEXTBLOCK` `NATIVE`, `CR`, `LF` or `CRLF` (B.6.3) | part of the option state |
| Conditionals | `{$IFDEF}` `{$IFNDEF}` `{$IF}` `{$IFOPT}` `{$ELSE}` `{$ELSEIF}` `{$ENDIF}` `{$IFEND}` `{$DEFINE}` `{$UNDEF}` - their forms: 1.3.2 | include/exclude token ranges (1.3.2, 1.3.7 - 1.3.9) |
| Inclusion & linking | a file name (1.3.3): `{$I file}` / `{$INCLUDE}`, `{$L file.obj}` / `{$LINK}`, `{$R res}` / `{$RESOURCE}` | splice source / link object files / bind resources |
| Warnings & messages | `{$WARN ident ON\|OFF\|ERROR\|DEFAULT}`, `{$WARNINGS ON\|OFF\|ERROR}`, `{$HINTS ON\|OFF}`, `{$MESSAGE HINT\|WARN\|ERROR\|FATAL 'txt'}` - their forms: 1.3.6 | diagnostics control (1.3.6) |
| Packaging | *optional switch:* `WEAKPACKAGEUNIT` (2026-12-20), `DENYPACKAGEUNIT`, `DESIGNONLY`, `RUNONLY`. *switch:* `IMPLICITBUILD`. *quoted text:* `LIBPREFIX`, `LIBSUFFIX`, `LIBVERSION`, `DESCRIPTION` (an E1030 of `LIBPREFIX` and `LIBSUFFIX` quotes the word found, `''` for none) | package/BPL behaviour. `DESIGNONLY` and `RUNONLY` are `E2224 $DESIGNONLY and $RUNONLY only allowed in package unit` elsewhere; `{$WEAKPACKAGEUNIT ON}` in a program `P` is `E2221 $WEAKPACKAGEUNIT 'P' cannot have initialization or finalization code` (2026-12-21) |
| C++Builder interop | *quoted text:* `HPPEMIT` (its E1030 quotes the word found, `''` for none). *identifier:* `EXTERNALSYM`, `NODEFINE`, `OBJTYPENAME` - of a name that is no type, `{$OBJTYPENAME P}` for the program `P`, `E2560 $OBJTYPENAME not allowed for 'P'; only global and non-alias type symbol` (2026-12-20) | .hpp header generation only - safe to skip |
| IDE-only | *anything:* `REGION`, `ENDREGION` (`{$REGION 'x'}`) | code folding; no compile effect |
| RTTI & layout | `{$RTTI}` (ch.19; its whole text is read), and of the first row `{$M}` / `TYPEINFO`, `METHODINFO`, `ALIGN`, `MINENUMSIZE` | metadata & memory layout |
| Output/binary | *one word:* `APPTYPE` `CONSOLE` or `GUI`. *number:* `IMAGEBASE`, `MINSTACKSIZE`, `MAXSTACKSIZE`. *an integer constant expression* (2026-12-20): `SETPEFLAGS`, `SETPEOPTFLAGS` - `{$SETPEFLAGS K + 1}` with a constant `K` compiles, `{$SETPEFLAGS Zork}` is `E2003`, `{$SETPEFLAGS}` `E2003 Undeclared identifier: '}'`, `{$SETPEFLAGS 'a'}` and `{$SETPEFLAGS 1.5}` `E2013 Type of expression must be INTEGER`. *anything but nothing* (2026-12-21): `SETPEOSVERSION`, `SETPESUBSYSVERSION` - `6.0`, `6`, a word and a quoted text compile, none is E1030. *quoted text:* `SOPREFIX`, `SOSUFFIX`, `SOVERSION`, and `SONAME`, which on Windows is `W1002 Symbol 'SONAME' is specific to a platform` whatever follows it (2026-12-20). *anything:* `{$E ext}` / `EXTENSION` | executable/library output shaping (the `SO` four: Linux) |
| Codegen misc | *switch:* `EXCESSPRECISION` (x64 floats), `STRONGLINKTYPES`, `WEAKLINKRTTI`, `OBJEXPORTALL`. *optional switch:* `VARPROPSETTER` (COM Variant setters). *identifier:* `NOINCLUDE` | target-specific codegen |
| Others the compiler accepts | *switch:* `AUTOBOX`, `COMPATIBLELITERALS`, `DYNAMICBASE`, `EXTENDEDCOMPATIBILITY`, `FINITEFLOAT`, `HIGHENTROPYVA`, `LARGEADDRESSAWARE`, `NATIVE_CPP_INTERFACES`, `NXCOMPAT`, `OLDTYPELAYOUT`, `REALCOMPATIBILITY`, `STRINGCHECKS`, `TSAWARE`, `ALLOWBIND`, `ALLOWISOLATION`, and `UNSAFECODE` (W1002 beside it, any form). *optional switch:* `DUPLICATEENABLE`. *number:* `CODEALIGN`, `RESOURCERESERVE`, `OBJPRIORITY`, `MAXPAGESIZE`, `LINE`. *anything:* `OLDOBJWARN`, `YD` (what follows `YD` is not read) | no rule in this reference |

Only the first row's directives move a letter `{$IFOPT}` reads: each
*switch* and *optional switch* directive of the other rows, `ON` and `OFF`,
leaves all 26 letters as they were (`HINTS` and `WARNINGS` too; dcc64 37.0,
2026-12-21).

### 1.3.2 Conditional compilation

| | |
|---|---|
| **Introduced** | Turbo Pascal; `{$IF}`/`{$ELSEIF}` expression form Delphi 6/2009 |
| **Deprecated** | - |
| **Status** | ✅ Current |

Includes or excludes regions of source by a conditional symbol (1.3.7), a
switch's state (1.3.1) or a constant expression (1.3.8). This section is the
directives' structure: the chain, its closers, what is read in a branch not
taken, and the errors.

**Grammar**

```ebnf
CondCompile = "{$IFDEF" Ident "}"  | "{$IFNDEF" Ident "}"
            | "{$IF" ConstExpr "}" | "{$ELSEIF" ConstExpr "}"
            | "{$IFOPT" SwitchLetter ( "+" | "-" ) "}"      (* test a switch state *)
            | "{$ELSE}" | "{$ENDIF}" | "{$IFEND}"
            | "{$DEFINE" Ident "}" | "{$UNDEF" Ident "}" ;
(* Both spellings of B.2.2, names case-insensitive (1.3.1). Text between
   the last argument and the closing brace is not read (1.3.1; notes
   below). In the ConstExpr, Defined "(" Ident ")" tests a conditional
   symbol (1.3.7) and Declared "(" Designator ")" a declaration (1.3.9). *)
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

- ⚠️ *The directives are applied before parsing.* The text of a branch that
  is not taken gives no tokens - it is not parsed, unbalanced constructs
  included; it is still scanned for where it ends (below).
- *The chain.* An opener tests one condition: `{$IFDEF X}` that the symbol
  `X` is defined and `{$IFNDEF X}` that it is not (1.3.7), `{$IFOPT}` a
  switch's state, `{$IF}` an expression (1.3.8); `{$ELSEIF}` tests another
  expression. The first branch whose condition holds is taken and no later
  one; an `{$ELSE}` branch is taken when no earlier branch of its chain was.
  A chain may hold several `{$ELSE}`: `{$IF}…{$ELSE}…{$ELSE
  OTHERCPU}…{$ENDIF}` compiles, and each `{$ELSE}` is taken by that same
  rule - but an `{$ELSEIF}` after an `{$ELSE}` is an error (below).
  Conditionals nest, 32 deep.
- `{$IFOPT X+}` / `{$IFOPT X-}` tests the state of a switch (`{$IFOPT R-}`:
  range checking is off) - the option state of 1.3.1 at the directive. It
  takes one letter and its sign: a long name (`{$IFOPT RANGECHECKS+}`), a
  blank before the sign, a digit the letter table does not give (below) and
  a missing sign are each `E1030 Invalid
  compiler directive: '$IFOPT'` (dcc64 37.0, 2026-11-29). What follows the
  sign is not read (1.3.1): `{$IFOPT R-,Q+}` and
  `{$IFOPT R-xyz}` test `R-` alone, and `{$IFOPT R+,Q-}` is no error - not
  a group (dcc64 37.0, 2026-12-01 and 2026-12-02, probes `ifopt-group`,
  `ifopt-trailing`). The digits of the letter table compile in place of the
  sign - `A` and any digit (`{$IFOPT A0}`, `{$IFOPT A8}`, `{$IFOPT A16}`),
  `D` and 0, 1 or 2, `Z` and 1, 2 or 4 (`{$IFOPT D16}` and `{$IFOPT Z16}`
  read their first digit), and `YD` - with what follows them unread
  (`{$IFOPT Z4,R+}`, `{$IFOPT A16X}`); another letter and a digit
  (`{$IFOPT C1}`), another digit (`{$IFOPT Z3}`, `{$IFOPT D4}`) or another
  letter after `A` (`{$IFOPT AD}`) is `'$IFOPT'`. Such a test is taken when
  the option's value is the one written. `A` reads all its digits and
  compares them with the alignment (`{$A-}` / `{$ALIGN OFF}` is 1, `{$A+}`
  8): at the start `{$IFOPT A8}` is taken and `{$IFOPT A0}` is not, under
  `{$A4}` `{$IFOPT A4}` is taken and `{$IFOPT A8}` is not, under `{$A16}`
  `{$IFOPT A16}` is taken and `{$IFOPT A1}` is not, under `{$ALIGN OFF}`
  `{$IFOPT A1}` is taken and `{$IFOPT A8}` is not. `Z` reads one digit and
  compares it with the minimum enum size: at the start `{$IFOPT Z1}` is
  taken and `{$IFOPT Z4}` is not, under `{$Z4}` `{$IFOPT Z4}` is taken and
  `{$IFOPT Z1}` is not, under `{$Z1}` `{$IFOPT Z16}` is taken. `D` reads one
  digit and compares it with the debug level - 0 under `{$D-}`, 1 under
  `{$D1}`, 2 under `{$D+}` / `{$D2}` / `{$DEBUGINFO ON}`: at the start
  `{$IFOPT D2}` is taken and `{$IFOPT D1}` is not, under `{$D1}` the other
  way round, under `{$D-}` `{$IFOPT D0}` is taken. `YD` is taken when `Y`
  is on and was not set by `{$Y+}` / `{$REFERENCEINFO ON}`: at the start and
  under `{$YD}` / `{$DEFINITIONINFO ON}` it is taken, under `{$Y+}` it is
  not (dcc32 / dcc64 37.0, 2026-12-11, the full matrix of every form under
  every value).
- *What the last argument is* - the text after it is not read (1.3.1; dcc
  35.0 and 37.0): of `{$IFDEF}`, `{$IFNDEF}`, `{$DEFINE}` and `{$UNDEF}`
  the **leading identifier** (`{$ifdef CPU386)}` tests `CPU386`, `{$DEFINE
  FOO BAR}` defines only `FOO`, `{$UNDEF FOO)}` undefines `FOO`); of
  `{$IFOPT}` its letter and sign (above); of `{$IF}` and `{$ELSEIF}` the
  first complete expression (1.3.8). `{$ELSE}`, `{$ENDIF}` and `{$IFEND}`
  have none, so their text is a comment: `{$ENDIF OTHERCPU}`, `{$ELSE
  !CPUX86}`.
- ⚠️ *The closers and `{$LEGACYIFEND}`* (dcc64 37.0, 2026-11-13). In the
  default mode `{$ENDIF}` and `{$IFEND}` are interchangeable both ways:
  either closes an `{$IF}`, and `{$IFDEF}` / `{$IFNDEF}` closed by `{$IFEND}`
  compiles too. Under `{$LEGACYIFEND ON}` - the pairing of the older
  compilers - each opener takes its own: `{$IF}...{$ENDIF}` is `E2029 $IFEND
  expected but $ENDIF found`, `{$IFDEF}...{$IFEND}` is `E2029 $ENDIF expected
  but $IFEND found`.
  - The mode is read at the CLOSER, not at the opener: `{$IF
    True}{$LEGACYIFEND ON}{$ENDIF}` is E2029 and `{$LEGACYIFEND ON}{$IF
    True}{$LEGACYIFEND OFF}{$ENDIF}` compiles. It is part of the option
    state (1.3.1; saved by `{$PUSHOPT}`, 1.3.4).
  - An `{$ELSEIF}` makes any chain an `$IF` one: `{$IFDEF X}{$ELSEIF
    Y}{$IFEND}` compiles and `{$IFDEF X}{$ELSEIF Y}{$ENDIF}` is E2029; an
    `{$ELSE}` changes nothing, and `{$IFOPT}` takes `{$ENDIF}` like
    `{$IFDEF}`.
  - The wrong closer still closes (a further `{$IFEND}` after it is `E1030
    Invalid compiler directive: '$IFEND'`), a False `{$IF}` is checked the
    same, and each E2029 is reported and the compile goes on to the next.
  - A closer inside a branch not taken is checked (`{$IFDEF NOPE}{$IF
    True}{$ENDIF}{$ENDIF}` is E2029 on the inner one), while a
    `{$LEGACYIFEND ON}` there does nothing.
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
    An opener nests; a closer is checked against `{$LEGACYIFEND}` (above);
    an `{$IF}` / `{$ELSEIF}` expression is still evaluated for its errors -
    `{$IF 1}` there is E2012, `{$IF System.Nope > 1}` E2003, an `{$ELSEIF
    1}` after a taken branch E2012 - while an unresolvable bare name
    reports nothing; `{$IFDEF}` with no symbol is E2173. Every other
    directive, known or unknown, is not read: a skipped `{$FOOBAR}`, `{$I
    nosuch.inc}`, `{$MESSAGE FATAL 'x'}` or `{$DEFINE}` reports nothing.
    The text behind a module's final `end.` is read this way too (1.1.1).
- *Errors of the structure* (dcc64 37.0, 2026-11-29):
  - a conditional still open at the end of the unit, or of an include:
    `E2280 Unterminated conditional directive`, fatal, reported at the
    directive that opened it - one row for each one still open, the inner
    first (`{$IFNDEF X}` on line 3, `{$IFDEF Y}` on line 4: the rows of line
    4, then line 3; dcc64 and dcc32 37.0, 2026-12-01) - not at the end of
    the file, and in the text behind the final `end.` (1.1.1) as anywhere.
    The compiler stops there: the errors the open conditional would cause
    after it (`"." expected`) are not printed. A conditional never
    crosses an include's boundary, in either direction (1.3.3);
  - `{$ELSE}`, `{$ELSEIF}`, `{$ENDIF}` or `{$IFEND}` with no conditional
    open: `E1030 Invalid compiler directive: '$ELSE'` (`'$ELSEIF'`,
    `'$ENDIF'`, `'$IFEND'`). An `{$ELSEIF}`'s expression is judged first:
    `{$ELSEIF 1}` with none open is `E2012` alone, `{$ELSEIF True}` the
    E1030 (dcc64 37.0, 2026-12-20);
  - `{$ELSEIF}` after the `{$ELSE}` of its chain: `E2029 $IFEND expected but
    $ELSEIF found` for an `{$IFDEF}`, `{$IFNDEF}` or `{$IFOPT}` chain,
    `E2029 $ENDIF expected but $ELSEIF found` for an `{$IF}` chain - one
    opened by `{$IF}` or made one by an earlier `{$ELSEIF}` (`{$IFDEF
    X}{$ELSEIF False}{$ELSE}{$ELSEIF True}` says `$ENDIF`); under
    `{$LEGACYIFEND ON}` both say `$IFEND`. A second `{$ELSE}` is accepted
    (dcc64 37.0, 2026-12-01 and 2026-12-02, probes `elseif-after-else-if`,
    `elseif-after-else-ifdef`);
  - `{$IFDEF}`, `{$IFNDEF}`, `{$DEFINE}` or `{$UNDEF}` with no symbol on
    its first line (1.3.1): `E2173 Missing or invalid conditional symbol in
    '$IFDEF' directive` (`'$IFNDEF'`, `'$DEFINE'`, `'$UNDEF'`; dcc64 37.0,
    2026-12-21 for `{$IFNDEF}`);
  - the 33rd conditional nested in 32 open ones, of any kind and in live or
    skipped text: `E2279 Too many nested conditional directives`;
  - a directive's name ends at a blank or at a character no name holds:
    `{$IFDEFNOPE}` is `E1030 Invalid compiler directive: 'IFDEFNOPE'`, while
    `{$IF(1=1)}` and `{$ELSEIF(1=1)}` compile;
  - an expression that is no Boolean constant is E2012 (1.3.8), a malformed
    `Defined` E2029 (1.3.7).
- *Where the rest is:* the symbols, their names and where they come from -
  1.3.7; the `{$IF}` expression, what a name in it resolves to and the
  verdict of one that does not - 1.3.8; `Declared` - 1.3.9; the start state
  of the switches - 1.3.1.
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
  of the current unit's stream, and a position inside them is the include
  file's own. ⚠️ There is no insertion form:
  `{$I %DATE%}` names a file, and without one is `F1026 File not
  found: '%DATE%.pas'` (dcc64 37.0, 2026-10-15). A missing include
  is F1026 and stops the compile.
- An include that includes itself, directly or through another, is `E2245
  Recursive include file <path>`, fatal.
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
  extension of its own (`inc5.defs`) is read as written (dcc64 37.0,
  2026-10-15).
- ⚠️ *Where the file is looked for - beside the UNIT, not beside the include
  that names it.* For an include named by the unit and for one named by an include, plain
  and with a subdirectory (`sub\inner.inc`), the order is: beside the unit (or program) being compiled,
  then the current directory, then `-I`, then the project file's directory -
  then F1026. Never beside the include file that names it, never on `-U`
  alone. So `inc\outer.inc` doing `{$I inner.inc}` reads the `inner.inc` next
  to the unit, not `inc\inner.inc`, and with only the latter present the unit
  does not compile. (dcc32 / dcc64 37.0, 2026-09-30.)
- ⚠️ *A conditional never crosses an include boundary* (dcc64 37.0,
  2026-10-02): an include that opens `{$IFDEF}`/`{$IF}` and leaves it open
  is `E2280 Unterminated conditional directive` at the include (live or
  dead branch alike), even when the includer's `{$ENDIF}` follows; an
  include's `{$ENDIF}`/`{$IFEND}` does not close the includer's conditional
  (E2280 at the includer), and with no conditional open anywhere it is
  `E1030 Invalid compiler directive`; an include's `{$ELSE}`/`{$ELSEIF}`
  under the includer's live conditional skips the rest of the include, and
  the includer's text after it is misread. An include that opens and closes
  its own conditional is ordinary.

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
PopOptDirective  = "{$POPOPT}" ;      (* text after either word is not read, 1.3.1 *)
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
  (dcc64 37.0, 2026-10-15). The opposite, a `{$PUSHOPT}` still open
  when the unit ends, is a warning too, reported at the end of the unit:
  `W1079 Previous {$PUSHOPT} on line 4 not restored`; the snapshot dies with
  the unit (its switches never reach an importer anyway, 1.3.1) - dcc64
  37.0, 2026-10-30. In full (id `MISSING_POPOPT`, on by default; dcc64 and
  dcc32 37.0, 2026-11-29): ONE row per file that ends with a snapshot open,
  naming the line of the innermost one - an include file that pushed more
  than it popped gets a row of its own at its end, though its includer may
  pop right after, and the unit a row naming the line of the directive
  wherever it is written (in the include: that file's line number).
  Neither directive is read behind the final `end.` (1.1.1). The row
  stands one line past the file's last line (two past, for the unit's main
  file), and the setting is the one in effect at the file's
  end, of the directives that are read: `{$WARN MISSING_POPOPT OFF}`
  anywhere before the final `.` silences, the same directive after it does
  not, `ERROR` makes it `E1079`. No W1079 after a `{$MESSAGE FATAL}`
  (1.3.6).
- ⚠️ *A `{$POPOPT}` matches a snapshot saved since its own file began*
  (dcc64 and dcc32 37.0, 2026-12-01) - by the file itself or by a file it
  included. One that finds only its includer's snapshot is W1078 naming the
  include file, and restores that snapshot all the same:

  ```pascal
  // p.dpr                 // inc.inc
  {$R-}                    {$POPOPT}   // W1078 ... in inc.inc; R is off again
  {$PUSHOPT}
  {$R+}
  {$I inc.inc}
  {$POPOPT}                // W1078 ... in p.dpr: the snapshot is gone
  ```

  - The includer's snapshot is consumed: its own `{$POPOPT}` after the
    include is a second W1078, and with no such `{$POPOPT}` the unit ends
    with no W1079. Two includes deep the same holds at each level (`b.inc`
    pops `a.inc`'s snapshot, `a.inc` the program's: three W1078, one a
    file).
  - The row answers to the state BEFORE the restore: with
    `POPOPT_WITH_NO_MATCHING` on outside the `{$PUSHOPT}` and off inside,
    the include's `{$POPOPT}` is silent; off outside and on inside, it
    warns; `ERROR` outside and on inside, it is a warning.
  - The other direction is free: a snapshot an include leaves open (W1079
    at its end) is its includer's to restore, with no W1078 - after an
    include of two `{$PUSHOPT}`s the includer's third `{$POPOPT}` is the
    first W1078.
  - A snapshot the include saves after such a pop is its own again:
    `{$POPOPT}` `{$PUSHOPT}` in the include is W1078, then W1079 at the
    include's end, and the includer's first `{$POPOPT}` restores it;
    `{$POPOPT}` `{$PUSHOPT}` `{$POPOPT}` `{$POPOPT}` after two snapshots of
    the includer is W1078 at the first and at the last.

### 1.3.5 Compiler-version symbols

| | |
|---|---|
| **Introduced** | `VERxxx` Turbo; `CompilerVersion`/`RTLVersion` consts Delphi 6+ |
| **Deprecated** | - |
| **Status** | ✅ Current |

The predefined conditional symbol `VERnnn` (1.3.7) and the constants
`CompilerVersion` and `RTLVersion` (1.3.8), which gate version-specific
code.

**Example**

```pascal
{$IF CompilerVersion >= 36}   // Delphi 12 Athens or later
  // use multiline string literals
{$IFEND}
```

**Semantics & parsing notes**

- `CompilerVersion` is a real constant (36.0 = Athens, 37.0 = Florence),
  the compiler's own value; `RTLVersion` is a constant `System` declares.
- Of the `VERnnn` symbols exactly ONE is defined, the compiler's own: dcc64
  37.0 defines `VER370` and neither `VER360` nor `VER371`. A point release
  keeps the number (build 37.0.57242: `CompilerVersion = 37.0` and
  `RTLVersion = 37.0` hold, no `RTLVersion131` / `RTLVersion132` is
  declared), so "this version or later" is written `{$IF CompilerVersion >=
  36}`, never as a list of `VERnnn` (dcc64 37.0, 2026-10-30).
- The version↔number map is [Appendix A](A-version-history.md).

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
MessageDirective  = "{$MESSAGE" [ "HINT" | "WARN" | "ERROR" | "FATAL" ] QuotedString "}" ;
                    (* one quoted string of B.6.1 - no "#n" or "^X" element, notes *)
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
  `''`. A directive E1030 rejects changes nothing - but for `{$HINTS}`,
  which switches the hints OFF when it is refused: after `{$HINTS}`,
  `{$HINTS ERROR}`, `{$HINTS +}`, `{$HINTS DEFAULT}` or `{$HINTS MAYBE}` a
  `{$MESSAGE 'h'}` prints nothing and an unused variable gives no H2164
  (`{$HINTS ON}` brings them back), while a refused `{$WARNINGS}` leaves
  the warnings and a refused `{$WARN}` its identifier as they were (dcc64
  and dcc32 37.0, 2026-12-01). Text after the state word is not read
  (1.3.1), a comma included: `{$WARN A OFF,B OFF}` switches A alone,
  `{$HINTS OFF,WARNINGS OFF}` the hints alone, `{$WARNINGS OFF junk}` is
  `{$WARNINGS OFF}` and `{$HINTS ON junk}` `{$HINTS ON}`.
- ⚠️ *The first-line rule (1.3.1) here* (dcc64 and dcc32 37.0, 2026-12-01):
  the identifier, the state word, the kind word and the text are read on
  the line the directive begins on. `{$WARN` NEWLINE `SYMBOL_DEPRECATED
  OFF}` is E1030 `''` and `{$WARN SYMBOL_DEPRECATED` NEWLINE `OFF}` E1030
  `'WARN'`, the warning still reported; `{$WARNINGS` NEWLINE `OFF}` is E1030
  `'WARNINGS'`; `{$HINTS` NEWLINE `OFF}` and `{$HINTS` NEWLINE `ON}` are
  E1030 `'HINTS'`, hints off after either; `{$MESSAGE` NEWLINE `'x'}` is
  E1030 `''`, `{$MESSAGE HINT` NEWLINE `'x'}` E1030 `'MESSAGE'`.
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
- *Scope: the unit, linearly* - the three states are part of the option
  state of 1.3.1 and are scoped as it is: `{$WARN SYMBOL_DEPRECATED
  OFF}{$HINTS OFF}` at the top of the program file, before or after its
  `uses`, silence the program file's own messages only, and after a unit
  ending in `{$WARNINGS OFF}{$HINTS OFF}` the next unit compiled reports.
  Every unit starts from the command line's state. `{$PUSHOPT}` /
  `{$POPOPT}` (1.3.4) save and restore all three - the hints state, the
  warnings state and every identifier's, nested too (`ERROR` outside,
  `OFF` inside).
- ⚠️ *Which position's state decides.* The state is read where the compiler
  raises the message - at the token it has reached then - and that is not,
  in general, the line the message names. Three classes:
  - *A message about a construct* - a name, an operand, a heading - is
    raised when the construct is complete, with one token of lookahead (the
    "Read at" of 1.3.1): the state is the one at the token AFTER the
    construct, so a directive between the construct and that token counts
    and one after that token does not.
  - *A message about a routine's body as a whole* (W1035, W1036, W1037,
    H2077, H2164, and the second message of a dispatched call, 2.5.3) is
    raised when the routine is complete: the state is the one at the token
    after its final `end` - the outermost routine's for H2164 and for the
    four of the flow analysis (5.8.7).
  - *A message about the unit as a whole* (W1029, W1079, the second reading
    of H2219) answers to the state at the unit's final `end.`

  Read AT a token of the construct, not after it: W1004 - W1007 at the
  unit's name, W1074 at the attribute's name, W1009 at the `:`, H2509 at
  the type parameter, H2219 at the member's name, W1055 at the word
  `published`, and a member named after a `.` on a value at its own name.

  ⚠️ *Past the token after: `>`, and `<` after a name.* In two places the
  compiler has read further than the token after the construct when it
  raises the message, and the directives it passed count (dcc64 and dcc32
  37.0, 2026-12-01):
  - *A message raised when a binary operator is complete* - W1024 / W1073
    of a sum or a product, W1000 - W1003 of a class operator - whose next
    token is a `>` answers to the state at the token AFTER the `>`: `I + C
    {OFF} > {ON} 0` warns, `I + C > {OFF} 0 {ON} then` does not (`I2` in
    `I + C > I2 + 1`, the `(` in `I + C > (I2)`). Not before `>=`, `=`,
    `<>`, `<=`, `in` (`I + C {OFF} >= {ON} 0` is silent), and not a
    NAME's message: `OldV {OFF} > {ON} 0` is silent.
  - *After `name <` the compiler tries a type-argument list*, and what it
    read while trying stays read: a message raised at that `<` - the
    name's own, or an operator's whose right operand ends in the name -
    answers to the state where the attempt stops: the token after the `<`,
    and, when that token is a name, the one after it. `OldV < {OFF} 0
    {ON}` and `OldV < I2 {OFF} then {ON}` are silent, `OldV {OFF} < {ON}
    I2` warns; the stop is the `+` in `OldV < I2 + 1`, the `(` in `OldV <
    Fn(1)`, the `.` in `OldV < Rc.F`, the `,` in `P(OldV < I2, B)`, the
    `)` in `(OldV < I2)`. `I + C < I2 then` reads its W1024 at the
    `then`; `I + C * 2 < I2`, where no name stands before the `<`, at the
    `<` itself. Not before `<=` and `<>`. A list that IS one is read to
    its end: a name with type arguments answers at their closing `>`
    (`TOld<Integer {OFF} > {ON}` is silent, in a declaration's type, a
    cast and before `.Make` alike; `TPair<Integer, Byte>` at its `>`).
  The row stands where it would without this - at the name, or at the
  token after the right operand - on that token's line.

  What the construct is, per message. A message about a construct is
  REPORTED at the token after the construct as well - that default is
  C.1's, and Appendix C's items give a position only where it is another
  one. So the *Reported at* column is filled where the position is not
  that token, and a `-` stands for the default:

  | Message | Reported at | State read at |
  |---|---|---|
  | W1000 - W1003 (deprecated, library, platform, experimental symbol; the rule of the use is 2.5.3) | the name | the token AFTER the name: `{OFF} Old {ON};` and `{OFF}Old2{ON}(1)` warn, `Old {OFF}; {ON}`, `Old2{OFF}(1){ON}`, `X := Old {OFF} + 1 {ON}` and `V: TOld; {ON}` do not. A member named after a `.` on a VALUE - an instance, a record, a pointer (dereferenced or not), a class reference, an interface, a call's result, a cast, an indexed element: `C.M`, `R.F`, `P^.F`, `CR.CM`, `MakeC.M`, `TC(G).M`, `Arr[0].M`, a field, a method, a class variable, a constant, a helper's method alike - is read AT its own name: `C . {OFF} V {ON} ;` is silent, `C . V {OFF} ; {ON}` and `C . VF {OFF} + {ON} 1` warn. A member named through a type or a unit (`TC.CM`, `TC.OldCreate`, `TR.S`, `U.OldP`, `U.TQ.CV`) and a bare name - inside a `with` too - at the token after. Before a `<`: above |
  | the same four, for a dispatched call's second message and a property's virtual accessor (2.5.3) | the `end` closing the routine | the token after that `end`: `C.V; {OFF} end {ON};` reports, `C.V; end {OFF};` does not, and an `{OFF} C.V; {ON}` around the call does not silence it |
  | the same four, for a class's method bound to an interface's (2.5.3) | the class's line, and the token ending the type section - for a class nested in a class or a record, at any depth, the OUTERMOST section (the token after the outer type's `;`, or after the last type declared beside it). A generic class, a class nested in a generic type and a generic class nested in a plain one: the class's line alone | that token, for both - of the outermost section for a nested class, and for the single row of a generic one |
  | the same four, for a class operator an expression applies and for a conversion operator (2.5.3) | - | the token AFTER the expression - an operator's after its right operand (a conversion of one of its operands there too), an assignment's value's, an argument's, a condition's; a cast's and `Inc` / `Dec` / `Round` / `Trunc`'s after the `)`: `A {OFF} + {ON} B;` and `A + {OFF} B {ON};` warn, `A + B {OFF}; {ON}` does not; `{OFF} A := {ON} 5;` warns, `A := 5 {OFF}; {ON}` does not. An operator before `>`, or before `<` after a name: one token further, above (`A + B > {OFF} A {ON} then` and `A + B < A {OFF} then {ON}` are silent) |
  | the same four, for the methods a `for ... in` loop calls (2.5.3) | -; a virtual one once more at the `end` closing the routine | the token after the collection - the `do`: `for I in {OFF} C {ON} do` warns, `for I in C {OFF} do {ON}` does not |
  | the same four, for a name in a `{$IF}` / `{$ELSEIF}` expression (2.5.3) | the name, inside the directive | the directive: `{OFF}` on the line above silences it, `{$IF OldK = 5} {OFF}` does not |
  | the same four, for an abstract method of a class constructed (2.5.3) | - (before the method's W1020) | the token after the call: `TA.Create {OFF}; {ON}` is silent, `TA {OFF} .Create {ON};` warns |
  | W1004 - W1007 (a `uses` entry of a unit with a hint directive, 1.2.1) | - (the token after the unit's name) | the unit's name: `{OFF} U {ON},` is silent, `U {OFF}, {ON}` reports |
  | W1010 (a method hiding a virtual one, 12.2.3) | the method's name | the first token after the heading's `;` that is not `reintroduce`, `overload`, `virtual`, `dynamic`, `override`, `message`: `V5; {OFF} inline; {ON}` and `V; virtual; {OFF} abstract; {ON}` are silent, `V1; {OFF} virtual; {ON}` warns |
  | H2365, H2269 (an override's letter case, its visibility, 12.2.1) | the method's name; H2269 at the token after the binding directives when H2365 is said of the method too | the same token: `override; {OFF} final; {ON}` is silent, `{OFF} override {ON};` hints |
  | W1009 (a property hiding an inherited member, 13.1.1) | the `:` before the property's type | there: `property M3 {OFF} : {ON} Integer` is silent |
  | W1055 (`published` without RTTI, 13.2.1) | the first `published` of the class | AT that word: `public A: Integer; {OFF} published {ON} F: TObject` is silent, `published {OFF} F {ON}` warns - after a member, a visibility word (an empty section too), the heritage's `)`, an attribute. Only when the word stands directly after `class` is it the token after the word (`class published {OFF} F {ON}` is silent, `class {OFF} published {ON} F` warns; an empty section's `end`, a `public` that follows) |
  | W1020 (constructing a class with an abstract method, 12.2.4) | - | the token after the call: `TA.Create {OFF}; {ON}` is silent |
  | H2509 (a type parameter named like a container's, 16.2.1) | the inner type parameter | there |
  | W1029 (duplicate constructor, 11.3.1) | the line after the one the file ends on | the unit's final `.`: `end {OFF} . {ON}` and `end {OFF} .` are silent, `{OFF} end {ON} .` reports - with an initialization part too. A directive after the `.` is not read: `end . {OFF}` reports, `{OFF} end . {ON}` is silent |
  | W1024 / W1073, W1023, W1021 / W1022 (combining, comparing signed and unsigned, a comparison a constant decides; 4.2.1, 4.5) | - | the token after the right operand - the `;`, the `)`, the next operator (`J := I + C {OFF} + {ON} 1` is silent; `=`, `>=`, `<=`, `<>`, `in`, `of`, `do`, `,`, `]` alike): `I + {ON} C` warns, `I > C {ON} then` warns, `I > C then {ON}` does not. A sum before `>`, or before `<` after a name, answers one token further, above: `I + C {ON} > 0` and `I + C > {ON} 0` warn, `I + C > 0 {ON} then` does not |
  | W1012, W1013, W1018, W1071, W1072 (a constant outside its target, a literal 0 for a pointer, a case label, a value its target does not hold; 2.6.2, 10.1.2, 5.3.2, 2.6.3) | - | the token AFTER the constant or the value - the `;`, `,`, `)`, `:` or `do` that follows it: `{OFF} I := 3000000000 {ON};` and `I := {OFF} 3000000000 {ON};` warn, `I := 3000000000 {OFF}; {ON}` does not; `P := 0 {OFF}; {ON}` does not; `if B > 255 {OFF} then {ON}` does not |
  | W1057, W1058 (an implicit string cast, 7.3.2), W1014, W1061, W1062, W1063, W1064 (a constant truncated or narrowed, 7.1.3, 2.2.3) | - | the token AFTER the converted expression - the source of an assignment, an argument, an element - so the line of the `;`, `,` or `)` that follows it; for the operands of `+` or a comparison (4.7) the token after the RIGHT operand, for both: `{OFF} U := A {ON};` and `U := {OFF} A {ON};` warn, `U := A {OFF}; {ON}` does not; `P(A {OFF}, {ON} A2)` does not; `U := A {OFF} + {ON} U2;` warns, `U := A + U2 {OFF}; {ON}` does not; `if A = U {OFF} then {ON}` does not. A `+` before `>`, or before `<` after a name, answers one token further, above: `if A + U {ON} > U2` and `if A + U > {ON} U2` warn, `if A + U > U2 {ON} then` does not (dcc64 and dcc32 37.0, 2026-12-01) |
  | W1059, W1060, W1044 (a string cast, 4.10) | - | the token after the cast's `)`: `string(A {OFF} ) {ON};` warns, `string(A) {OFF}; {ON}` does not |
  | W1050 (a WideChar in a set expression, 2.4.1) | - | the token after the right operand of `in`; a set type's after the type: `C in ['a' {OFF} ] {ON} then` warns, `C in ['a'] {OFF} then {ON}` does not |
  | W1068 (a string's element written, 7.2.1) | the token after `:=` | that token: `U[1] {OFF} := {ON} 'a'` warns, `U[1] := {OFF} 'a' {ON};` does not, `U[1] := 'a' {OFF}; {ON}` warns |
  | W1074 (unknown custom attribute) | the attribute | the attribute's own name token: `{OFF} [ {ON} Zork]` warns, `[ {OFF} Zork {ON}]` does not; an expression's first token (`[ {OFF} 1 {ON} + 2]` and `[ {OFF} Zork {ON} + 1]` do not warn, `[1 {OFF} + {ON} 2]` and `[1 + 2 {OFF} ] {ON}` do); past a target word, the token after its `:` (`[ {OFF} assembly {ON} : Zork]` and `[assembly {OFF} : {ON} Zork]` warn, `[assembly: {OFF} Zork {ON} ]` does not) |
  | W1035, W1036, W1037 (return value undefined, variable not initialized, `for` counter after its loop), H2077 (value never used) - the flow analysis of a body, 5.8 | W1035 at the first place Result is found unassigned (5.8.5): an `Exit`, a read, or the token after the function's own `end`; W1036 / W1037 at the line the reading statement begins on (a `case` at its selector, `Exit(V)` at the argument) - or at the routine's `end` line for the second reading of a complete `case` (5.8.2); H2077 at the line the store begins on | the token after the final `end` of the OUTERMOST routine, as H2164: `{$HINTS OFF}` around the assignment alone changes nothing, `{OFF} end; {ON}` silences, `{OFF} end {ON};` does not, and a nested routine's rows answer at the outer routine's end |
  | H2164 (variable never used, 3.3.3) | the variable's name; an inline variable's at the token ending its body | the token after the final `end` of the OUTERMOST routine: a nested routine's and an anonymous method's rows answer there too (`end {OFF} ; {ON}` after the nested routine alone does not silence its rows, after the outer one silences both); a unit's or program's own variables and its initialization / finalization parts at its closing `end`, a unit with no such part at the `.` after it (`{OFF} end {ON} .` reports for that unit and is silent for a program) |
  | H2219 (private symbol never used, 11.2.2) | the member's name | twice: at the NAME token (`{OFF} F6 {ON} : Integer` and `procedure {OFF} M1 {ON};` are silent; off around the type or the word `procedure` alone is not), and at the unit's final `.` - `end {OFF} .` silences all of them, `{OFF} end {ON} .` none |
  | W1019 (a unit's variable as a `for` counter, 5.5.1) | - | the token after the counter - the `:=` or `in`: `for G {OFF} := {ON} 1 to 3` is silent |
  | W1015 (a `for` counter for a `var` parameter, 5.5.1) | - | the token after the argument - the `,` or `)`, per argument: `P2(I {OFF} , {ON} J)` reports J alone |
  | H2135 (a loop that runs zero times): the `for` (5.5.1) | - | the `do`: `for I := 1 to 0 {OFF} do {ON}` is silent |
  | H2135: the `while` (5.5.3) | the `while` | the token after the final `end` of the OUTERMOST routine, as the flow analysis's rows |
  | H2243, H2244 (`Initialize` / `Finalize` with nothing to do, 20.3.4) | - | the token after the call's `)`: `Finalize(I) {OFF} ; {ON}` is silent |
  | H2443, H2445 (a call of an inline routine that is not expanded, 6.4.1) | H2443 on the line of the call's statement - its first, but for the first statement of a list and the statement a `with` takes (6.4.1) -, H2445 on the line of the calling routine's final `end`, or on the statement's line for a call under a short-circuit `and` / `or` | the token after the final `end` of the OUTERMOST routine, as the flow analysis's rows - and `{$INLINE OFF}` is read at that same token |
  | W1075 (an array property over an inherited one, 13.1.4) | - | the token after the property's declaration: `default; {OFF} end {ON};` is silent |
  | W1076, W1077, W1048 (pointer / whole-number casts, 4.10) | - | the token after the cast |
  | W1046 (a variant record, 9.1.3) | the `case` | that token |
  | W1079 (a `{$PUSHOPT}` left open, 1.3.4) | past the file's last line | the state at the file's end, of the directives read: the unit's at its final `.` (`end {OFF} . {ON}` is silent) |
  | W1011, W1078, W1079, `{$MESSAGE}` | the text, the directive, the end of the unit | there, with every directive before it applied - a directive that IS the text after the final `end.` is not read (1.1.1): `{$WARN GARBAGE ERROR} end.` then `{$WARN GARBAGE OFF} text` is E1011, `end.` then `{$WARNINGS OFF}` and `text` W1011. A W1078 that restores its includer's snapshot (1.3.4): the state before the restore |

- *A row printed twice is one message unless each copy counts something.*
  dcc prints some rows - the same file, line, number and text - more than
  once. Where each copy stands for a thing of its own - another place, or
  another class, reported at a shared line (W1008 at the end of a type
  section, once per class and per place interchanged, 14.2.1) - the copies
  are separate messages, and a checker lists each of them. Where the copies
  are one finding said again by the compiler's own steps - a wide constant
  for a short string, narrowed by two conversions that report the same loss
  (W1062, 7.3.2) - they are one message, listed once. The count of rows a
  checker lists is the count of messages, not of printed lines.
- *After an error the compiler says less* (dcc64 / dcc32 37.0, 2026-12-01).
  It counts the errors of the whole compile - the compiler's own (`E2003`,
  `E2010`, ...) and a warning raised to an error (`{$WARN X ERROR}`,
  `{$WARNINGS ERROR}`, `-W^X`, `DCC_X` = `error`) alike; every rule below
  holds after an `E2003` as after an `E1000`. From the first one on:
  - *No routine-end message of a body judged later.* The messages of 5.8
    (W1035, W1036, W1037, H2077), H2164, the `while` half of H2135 and
    H2443 / H2445 are said where a body ends, the bodies in the order of
    their ends - a nested routine and an anonymous method before the
    routine around them, the unit's own variables last. A body that ends
    after the first error is not judged: after an `E2003` the routine
    holding it, every later one and the unit's own variables say nothing,
    the routines before it do (one that ends on the error's line before
    the error too). A body whose judging has begun is finished: when one
    of its own rows is the error - `function F1: Integer; begin end;
    function F2: Integer; begin end;` under `-W^NO_RETVAL` is `E1035` for
    F1 and nothing for F2 - its other rows are still said (`E1036`, then
    W1035 and H2164 of the same function), and every body after it is
    silent: the nested routines after a nested one, the routine around
    it, the unit's variables. One ERROR is of this kind: `E2126 Cannot
    BREAK, CONTINUE or EXIT out of a FINALLY clause` (18.2.1) is found as
    a body's code is made, so two of one body are both said and the E2126
    of a body that ends after the first error is not - `procedure A1`
    and `procedure A2`, each with a `finally Exit; end`, are one E2126,
    A1's; the errors found where the text is read (E2097, E2145, E2074,
    E2081) are said in every body (dcc64 37.0, 2026-12-20).
  - *No anonymous method literal's conversion, and no capture error*: the
    literal's `E2010 Incompatible types: '<target>' and 'Procedure'`
    (17.2.1) is said only while no error is counted (dcc64 / dcc32 37.0,
    2026-12-15), and so is `E2555 Cannot capture symbol` (17.3.1) - which
    is an error itself, so a compile says one: of two literals of one body
    that capture a `var` parameter the first is reported, after an `E2003`
    above it none, and an `E2003` behind it in the same body is still said
    (dcc64 37.0, 2026-12-20 and 2026-12-21, for a parameter passed by
    reference). E2555 is no routine-end message, but for the captures
    that write no refused name - a nested routine used as a value, an
    implicit `Self` - which 17.3.1 places at the top-level routine's
    `end`: there an `E2003` later in the same body silences it too (`P :=
    Inner; Zork;` is the E2003 alone; dcc64 37.0, 2026-12-21).
  - *No message of a pass at the end of a section or of the unit*: the
    second W1008 (14.2.1, said where the type section ends) and W1029
    (11.3.1, said at the unit's end) are not said once an error is
    counted - of several W1029 raised to errors the first is said. What is
    said where the text is read goes on: W1000 - W1003, W1009, W1010,
    W1012, W1015, W1019, W1023, the first W1008 (at the class), the `for`
    half of H2135, H2243, `{$MESSAGE}`; and so does H2219 (decided where
    names are bound, 11.2.2).
  - ⚠️ *A message beside the last one is not said* - the rule of 10
    columns, one rule for every kind of message. A message of the kind
    (error, warning, hint) of the message said last, on its line and at
    most 10 columns after it, is dropped. For errors it holds from the
    first one - an error always has an error before it to stand beside -
    and for warnings and hints once an error is counted: `X := Y + Z;`
    with all three names undeclared is one `E2003`, at `X`; `X1 := Y1 +
    Z1;` with `Z1` 17 columns after `X1` prints the errors of `X1` and
    `Z1` and not the one of `Y1`; `P(Q, R);` prints `P` alone; `A := U1; A
    := 'x';` is `E2003` alone; with W1000 raised `Old; Old;` is one
    `E1000`, and two when the second `Old` stands 11 columns after the
    first; after an error anywhere above `B:=I<C; B:=I<C;` is one W1023,
    where a compile with no error says two. The errors a section lists for
    one line are the ones the compiler RAISES; which of them it prints
    follows from their columns (dcc64 37.0, 2026-11-25).
    - *Any error is one of them, a lexical or a syntax error too*: `I :=
      Zb;I:=1   1;` prints the E2003 of `Zb` alone (the `E2066 Missing
      operator or semicolon` at the second `1` is 10 columns after it), `I
      := Zd;I:=1    1;` prints both (11 columns); `N := 1 ? 2;` is the
      `E2038` of the `?` alone and `N := 1 ?` + 20 blanks + `2;` the E2038
      and the E2066 (dcc64 37.0, 2026-12-20). Nothing else about a line is
      remembered: a further error of that line more than 10 columns on is
      said, and an error on the next line is said however close its
      column.
    - *A message of another kind between the two brings the second back*,
      for errors as for warnings: `Z1;Old;Z2;` with `Z1` and `Z2`
      undeclared and `Old` deprecated is `E2003`, W1000, `E2003`, where
      `Z3;Z4;` is one E2003 (dcc64 37.0, 2026-12-20); `E1023`, W1000,
      `E1023` on one line are three rows.
    - *The column is the compiler's own for the message* - mostly the token
      its state is read at (the table above): W1000 at the name's first
      character, W1023 at the `;` after the comparison (`B:=I<C;` + 9
      spaces + `Old1;` is W1023 alone, with 10 spaces both rows - the
      W1000 stands 10, then 11 columns past the `;`). Not every message
      has such a column: W1009 and W1010 of one `type` section are one
      message however far apart their text stands (a W1010 after a W1009
      of the same line is dropped at 40 columns), and a W1010 is also
      dropped after a W1000 at column 8 of its line (`var V: OldT; type TB
      = class(TA) procedure V1; end;`, the class up to 8 spaces further
      right) yet said after one at column 20 (`procedure Z; begin Old1;
      end; type ...`) - no position of the text accounts for both, so a
      column cannot be stated for W1010 (dcc64 / dcc32 37.0, `type TB =
      class(TA) property N1: Integer read F; procedure V1; end;` with `TA`
      declaring `N1` and a virtual `V1`: W1009 alone). The rows about a
      variable have none: two `E1036` of one line are one row however far
      apart the reads, two H2164 of one line after an error are one, while
      W1035 stands at its `end` (`E1036` and `E1035` of a one-line function
      are both said); two `E2126` of one line are one row too (18.2.1). A
      body's rows come in this order: H2077, W1037 from the last variable
      to the first, W1036, W1035, H2164. So under `-W^` a case label out
      of range is `E1012` alone - its `E1018` stands at the same place -,
      and under `-W^BOUNDS_ERROR` it is `E1012` and W1018.
    - *Where an error is raised decides whether it is beside another*:
      the cases that turn on the order in which dcc reads a declaration -
      a name checked after its declaration is read, a type looked up as it
      is read - are C.5's.
  - *The next unit to compile ends the compile.* In the compile order of
    1.2.1, a `uses` entry reached after an error that names a unit not
    compiled yet - not one compiled already, not one still being compiled
    (a circular implementation `uses` goes on), not one found as a
    `.dcu` - is `F2063 Could not compile used unit` at that entry, and
    nothing of the importer follows; of `package P; requires rtl; contains U1, U2;`
    with an `E2003` in U1, U2 is never compiled and F2063 stands at the
    package's entry, as for a program (dcc64 and dcc32 37.0, 2026-12-02).
    That unit is compiled
    first and its own messages are said, with the three rules above
    applying to it from its first line (no routine-end message, no end
    pass, no message beside the last one); its own first entry of a unit
    not compiled yet ends the compile the same way, and so on down. A
    unit left at such an entry never reaches its end, where H2219 is
    decided: it says none (`UC` with a private field nothing reads and
    `uses UD` past the error is silent about it, where it is said when
    `UC` has no such entry). So
    with W1006 raised `uses UH1, UH2;` over two deprecated units is
    `E1006` for UH1 and F2063 at UH2; with UH1 the last entry the unit
    goes on.
  - *A unit that failed ends the compile too.* A unit whose compile ended
    with an error is F2063 at its importer's entry, as ever, and the
    importer says nothing from that entry on: of `program p; uses UA, UB;`
    with an `E2003` in UA, UB is never compiled - none of its messages
    are said, the routine-end ones nor any other - and the program's own
    are not said. A unit compiled before the error is complete; one
    compiled after it (a `uses` entry past the error, or the next in
    order) says what the rules above leave: a unit `UD` reached through
    `UB` (error) - `UC` - `UD` says its W1000, not its W1035, and `UB`
    and `UC` nothing after the entry that led down (probes: `UA` with the
    error in its body, `UB` clean after it; `UB` with the error in its
    interface and `implementation uses UC`, `UC` with `uses UD`; the same
    with `UC` already compiled - then `UB` goes on to its end, the
    routine-end messages left out).
  - *What a syntax error skips is not read.* The text from the token a
    syntax error stands at is skipped up to where the parser resumes, and
    nothing in it is said: `type T = file[0..1] of Byte;` is the two
    `E2029` at the `[` and no `W1074` for a `[0..1]` read as an attribute
    (dcc64 37.0, 2026-12-11). An error inside the brackets is past the
    attribute's start: `[type: Zork] procedure PP;` is `W1074` and the
    `E2029` at `type`, both.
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
  WARN'x'}`); where the kind word or the quote is due, another word is E1030 quoting it
  (`{$MESSAGE WARNING 'x'}`: `'WARNING'`, `{$MESSAGE abc}`: `'abc'`,
  `{$MESSAGE 123}`: `'123'`) and anything else, or nothing, E1030 `''`
  (`{$MESSAGE}`, `{$MESSAGE #65'b'}`, `{$MESSAGE ^M}`); after a kind word a
  missing or unquoted text is E1030 `'MESSAGE'` (`{$MESSAGE HINT}`,
  `{$MESSAGE HINT abc}`, `{$MESSAGE WARN #65}`; dcc64 37.0, 2026-12-20 and
  2026-12-21). The text is ONE quoted string (`'it''s'` prints `it's`),
  not a literal of several elements, and what follows it is not read
  (1.3.1): `'a' 'b'`, `'a' + 'b'` and `'a'#66` print `a`. Its identifier is `MESSAGE_DIRECTIVE`, which
  governs BOTH letters when off - `{$WARN MESSAGE_DIRECTIVE OFF}` silences
  the hint form too - while `ERROR` (and `{$WARNINGS ERROR}`) raises the
  `WARN` form alone to E1054 and leaves the hint a hint. The hint form
  also answers to `{$HINTS OFF}`, the `WARN` form to `{$WARNINGS OFF}`,
  each not to the other's. The `ERROR` and `FATAL` kinds answer to none of
  the three: under `{$WARN MESSAGE_DIRECTIVE OFF}`, or `{$HINTS OFF}` with
  `{$WARNINGS OFF}`, `{$MESSAGE ERROR 'x'}` is E1054 and `{$MESSAGE FATAL
  'x'}` F1054.
- ⚠️ *`{$MESSAGE FATAL}` ends the compile where it stands* (dcc64 and dcc32
  37.0, 2026-12-01). Nothing behind it is reported: no later `{$MESSAGE}`,
  in the file, in the includer of the file that holds it or in a unit
  compiled later; no W1000 of a later use; no W1078; no W1079 for a
  `{$PUSHOPT}` open before it; no H2219 (said at the unit's end, 11.2.2).
  What was reported before it stands - the `{$MESSAGE}`s above it, the
  H2164 of a routine complete before it. One in a branch not taken or
  behind the final `end.` (1.1.1) is not read and ends nothing.
- ⚠️ *A `{$MESSAGE FATAL}` in a used unit ends the whole compilation* (dcc64
  and dcc32 37.0, 2026-12-01). In the compile order of 1.2.1 - depth first,
  each unit's interface `uses`, its interface, its implementation's `uses`,
  the rest - the fatal ends all of it where it is met, and of every unit:
  - *not begun yet* says nothing at all - not a `{$MESSAGE}`, not an H2164:
    with `uses A, B, C` and the fatal in B, C is silent, and so is the
    program's text behind its `uses`;
  - *begun and waiting for the unit that held the fatal* says what stands
    before the `uses` entry that led down and nothing at or after it: with
    the fatal in B, `A`'s interface `uses B` leaves the whole of A silent
    after that entry (no `{$MESSAGE}` of its interface, none of its
    implementation), `A`'s implementation `uses B` leaves A's interface
    said and its implementation not;
  - *a unit compiled before* keeps every row, its H2164 included;
  - *the unit with the fatal* ends where the directive stands, as above.
  A unit the fatal's unit used first and a unit compiled earlier through
  another route keep their rows (`uses B, A, C` with the fatal in A, which
  uses B: B's rows all stand). Of two fatals the first in this order stops
  it. Probes: `warnbreadth` `t2_f1` - `t2_f8`.
- ⚠️ *The text ends with its line* (dcc64 and dcc32 37.0, 2026-12-01). A
  literal the directive's first line does not close is `E2052 Unterminated
  string` at the directive, and the message is still said with the text up
  to the line's end: `{$MESSAGE 'one` NEWLINE `two'}` is E2052 and `H1054
  one`, `{$MESSAGE 'abc''` NEWLINE `def'}` prints `abc'`, and a literal on
  the second line does not replace it (`'abc` NEWLINE `'def'}` prints
  `abc`). The E2052 is said whatever the settings (`MESSAGE_DIRECTIVE`
  off, hints off: the E2052 alone). With the `ERROR` kind, or a `WARN` one
  raised to an error, the line shows the E2052 alone - the E1054 is an
  error beside the last one (above); with `FATAL` both the E2052 and the
  F1054. A literal that the directive's
  own closing brace cuts short on the same line is no error: `{$MESSAGE
  'abc}` and `(*$MESSAGE 'abc*)` print `abc`, `{$MESSAGE 'ab}c'}` prints
  `ab` and leaves `c'}` as source text.
- *W1074 switched off is W1025* - C.2.26.
- *E2065 is said when the unit's text ends:* an unsatisfied forward or
  external declaration is reported at its declaration but found only at
  the end, so it is not the first error the rows after it are cut by
  (the hints, warnings and E1xxx rows a compile stops printing after its
  first error): a W/H or E1xxx row past an E2065's line still shows when
  no other error precedes it. dcc64 37.0, 2026-12-16.

### 1.3.7 Conditional symbols

| | |
|---|---|
| **Introduced** | Turbo Pascal; `Defined()` Delphi 6 |
| **Deprecated** | - |
| **Status** | ✅ Current |

A conditional symbol is a name that is defined or not; it has no value.
`{$IFDEF}` / `{$IFNDEF}` and `Defined(X)` in an `{$IF}` expression test it,
`{$DEFINE}` / `{$UNDEF}` change it (the directives' forms: 1.3.2).

**Example**

```pascal
{$DEFINE TRACE}
{$IF Defined(TRACE) and not Defined(RELEASE)}
  Writeln('trace');
{$IFEND}
{$UNDEF TRACE}
```

**Semantics & parsing notes**

- ⚠️ *The name is an identifier (B.3), case-insensitive beyond ASCII too*
  (dcc64 37.0, 2026-10-15): `{$DEFINE <A-umlaut>X}` makes `{$IFDEF
  <a-umlaut>x}` true, and Cyrillic and Greek capitals match their small
  letters. The fold is the identifiers' (B.3), except that a symbol name
  folds MORE: a title-case digraph (U+01C5 DZ with caron, U+01C8, U+01CB,
  U+01F2) matches its upper- and lower-case forms, the final sigma U+03C2
  matches U+03A3, U+03F5 matches U+0395, U+1FBE matches U+0399, and the
  ohm, Angstrom and capital sharp s signs (U+2126, U+212B, U+1E9E) match
  U+03C9, U+00E5 and U+00DF - none of which is one identifier. The Kelvin
  sign and the long s still match neither `k` nor `s`.
- *`Defined` takes one identifier in parentheses* and answers True or
  False, never an error for an unknown name: `Defined(A.B)` is `E2029 ')'
  expected but '.' found`, `Defined(1X)` and `Defined()` `E2029 Identifier
  expected`, `Defined NOPE` `E2029 '(' expected` (dcc64 37.0, 2026-11-29).
- *Where a symbol comes from:* the compiler's built-in set for the target,
  the one version symbol (1.3.5), the project's options, the program's
  application type (`CONSOLE`, below), and the `{$DEFINE}`s of the unit
  itself.
- ⚠️ *`{$DEFINE}` / `{$UNDEF}` are local to the unit being compiled*, and
  hold from the directive on, in preprocessing order like a switch (1.3.1):
  every unit starts from the project's symbols. Unlike a switch a symbol is
  not saved by `{$PUSHOPT}` (1.3.4), and a `{$DEFINE}` in a branch not taken
  is not read (1.3.2).
- ⚠️ *The built-in set is the compiler's* (dcc 37.0 with `--no-config`,
  2026-09-29). Every target defines `CONDITIONALEXPRESSIONS`, `UNICODE`,
  `VER370`, `DCC`, `NATIVECODE`, `MANAGED_RECORD`, `WEAKREF`, `WEAKINTFREF`
  and `WEAK_NATIVEINT`; then:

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
  defines `ANDROID32` (not `ANDROID32ARM`), both macOS targets define `OSX`
  and `OSX64` (the Arm one too), and `UNDERSCOREIMPORTNAME` is dcc32's
  alone. The library's own branches follow the set: `System.SysUtils`
  declares `TNativeIntHelper` / `TNativeUIntHelper` only `{$IF not
  defined(WEAK_NATIVEINT)}`, so there are none (15.3.2). Not determined: the
  sets of the Linux64 and WinArm64 compilers.
- ⚠️ *Where `CONSOLE` comes from.* It is no target's built-in: it is defined
  in every unit compiled with a program whose last live `{$APPTYPE CONSOLE}`
  stands before its `uses` clause (after it, the units are already compiled;
  a later `{$APPTYPE GUI}` before `uses` takes it back), but not in the
  program's own text. `-CC` (a `.dproj`'s `DCC_ConsoleTarget`) defines it in
  the program's text and in the units, unless the program's `{$APPTYPE GUI}`
  before `uses` takes it from the units; `-CG` is the same as nothing (dcc64
  37.0, 2026-10-15).

### 1.3.8 The `{$IF}` expression

| | |
|---|---|
| **Introduced** | Delphi 6 |
| **Deprecated** | - |
| **Status** | ✅ Current |

The expression of `{$IF}` and `{$ELSEIF}` is a constant expression (B.10,
3.2.1) evaluated at the directive's position, with the differences this
section lists: what a name resolves to, the verdict of a name that does not
resolve, and two values a declaration does not give.

**Example**

```pascal
{$IF (CompilerVersion >= 36) and Defined(MSWINDOWS) and (SizeOf(Pointer) = 8)}
  // ...
{$IFEND}
```

**Semantics & parsing notes**

- *The rule.* The expression is folded as 3.2.1 and 4.2.1 fold a constant -
  the operators (strings concatenate and compare, `and` / `or` / `xor` /
  `not` are bitwise on integers, `in` over a set constructor), the
  typecasts, the intrinsics (`Ord`, `Chr`, `Succ`, `Pred`, `Abs`, `Odd`,
  `High`, `Low`, `Length`, `SizeOf`), the types they compute in, their
  errors and warnings. Beside a constant's operands it takes `Defined(X)`
  (1.3.7), `Declared(X)` (1.3.9) and the compiler's `CompilerVersion`
  (1.3.5). Its result is a Boolean: a constant of another type is `E2012
  Type of expression must be BOOLEAN` (`{$IF 1}`, `{$IF 1 + 1}`, `{$IF
  1.5}`, `{$IF 'a'}`; dcc64 37.0, 2026-11-29).
- *The first complete expression decides; what follows it is not read*:
  `{$IF SizeOf(Extended) >= 10)}` (a stray `)`) compiles, `{$IF Defined(A)
  Defined(B) and Defined(C)}` (a missing `and`) is `Defined(A)`, `{$IF 0 >
  0)}` is False, `{$IF Defined(X) any words}` is `Defined(X)`, `{$IF
  SizeOf(Pointer) = 8 SizeOf(Integer) = 2}` is the first comparison. An
  operator left without its right operand is not such text: `{$IF not
  Defined(X) or}` is E2015 (dcc64 37.0), reported at the next token, after
  which the directive swallows the first `{$ELSE}` or `{$ENDIF}` that
  follows, the text up to the next one skipped: with only its own
  `{$ENDIF}` it stays open - the fatal `E2280 Unterminated conditional
  directive`; with an `{$ELSE}` branch both branches are skipped and the
  code after `{$ENDIF}` compiles (dcc64 37.0, 2026-12-01 and 2026-12-02,
  probe `if-trailing-or`).
- ⚠️ *A name resolves by position, and only to an untyped constant.* The
  expression is evaluated against the declarations **as of that point in
  the file**, in the scope in effect at the directive (as `Declared` is,
  1.3.9): the unit's and its imports' constants and enumeration values
  (`{$IF Ord(soBeginning) = STREAM_SEEK_SET}`), and a constant is usable
  only when it is declared *textually above* the directive. All three of
  these are UNRESOLVED although the name exists in the unit:

  ```pascal
  {$IF LateConst = 7}   // <- does NOT see the line below
  const LateConst = 0;
  ```

  the same directive in the *interface* over a constant in the
  *implementation*, and a routine's local constant read OUTSIDE that
  routine. A routine's `const LC = 5` IS resolved in the routine's own body
  and in a routine nested in it (`{$IF LC < 3}` takes the `{$ELSE}` branch
  in both, `{$IF LC = 5}` the true branch), and only an unrelated routine
  after it reads LC as unresolved (the abort to True below, like the control
  `{$IF NOPE < 3}`). A `var`, a **typed** constant (`const C: Integer = 7`),
  a function and a type name do not resolve either (dcc64 37.0, 2026-10-31).
- *"Above" is the token stream as the directives above left it* (1.3.9
  states it for declarations; a constant's VALUE is read the same way): the
  declaration read is the one in that stream above the directive, else an
  import's. With `{$IF not Declared(CPP_ABI_ADJUST)} const CPP_ABI_ADJUST =
  0; {$IFEND}` then `{$IF CPP_ABI_ADJUST > 0)}` - `System` declares
  `CPP_ABI_ADJUST = 3 * SizeOf(Pointer)` under `{$IF DEFINED(WIN64) or
  DEFINED(EXTERNALLINKER)}` - the guard drops the own 0 on dcc64, which
  takes the second branch with 24; dcc32 does not (0) (dcc32 / dcc64 37.0,
  2026-09-30).
- ⚠️ *A qualifier is a unit's name exactly as in code (1.2.3)* - the name
  the `uses` clause WROTE, whole, or `System`, `SysInit`, or the unit's own
  - and the name may go on through a type: `{$IF Ns.QBase.QC = 5}` with
  `uses Ns.QBase` (three parts), `{$IF Ord(UC.TE.e3) = 2}`, `{$IF
  System.SysUtils.MinDateTime < 0}`, `{$IF UConst.QC > 1}`, `{$IF
  System.MaxInt > 1}`. A qualified name whose unit is known and whose member
  is not is a hard **E2003**, not a verdict. The unit's OWN name reaches the
  implementation's declarations too (1.2.3), by position like a bare name:
  in unit UQ, `{$IF UQ.IC > 1}` over an implementation `const IC = 5` above
  it is True, and `{$IF P3.Late > 1}` above `const Late` is E2003.
  `System.CompilerVersion` is the compiler's value like the bare name,
  `System.RTLVersion` System's constant (dcc64 37.0, 2026-10-14).
- ⚠️ *An unresolvable name does not evaluate to False - the verdict depends
  on where it sits, and one case ABORTS the whole expression:*

  | shape | verdict |
  |---|---|
  | arithmetic or a bitwise operator with a number, the result compared with a number (`X+1=1`, `X * 2 = 4`, `X + 1.5 = 1`, `X mod 2 = 0`, `X / 2 = 1`, `1 shl X = 2`, `X shl 1 = 2`, `-X = 0`, `+X = 1`, `X div 2 = 0`, `X and 1 = 1`, `X or 1 = 1`, `X xor 1 = 0`, `not X = 1`, `(X) + 1 = 1`) | **True** |
  | relational vs a numeric literal or constant, integer or real, either side (`X>1`, `1=X`, `X>KnownConst`, `X=$10`, `X = 1.5`, `X = 1 + 1`, `X = (1)`, `(X) = 1`; `X = -1` too, beside a `W1021 Comparison always evaluates to False`) | **True** |
  | `X in [1,2]`, `X in [1..3]`, `X in ['a']`, `1 in [X]` | **True** |
  | a cast or an intrinsic over it (`Byte(X) = 1`, `Integer(X) <> 0`, `Ord(X) = 1`, `Odd(X)`, `Abs(X) = 1`, `High(X) > 1`) | **True** |
  | unresolvable vs unresolvable (`X > Y`, `X <> X`, `X + Y = 1`) | **True** |
  | bare boolean (`X`, `(X)`) | **False** |
  | `not X`, `not not X`, `not (X >= '1.0')`, `(not X) = False` | **False** |
  | vs a string literal or constant (`X >= '1.0'`, `'1.0' <= X`, `X = KS`, `KS = X`, `X = 'a' + 'b'`), and string arithmetic (`X + 'a' = 'b'`, `'a' + X = 'b'`, `X + KS = 'b'`) | **False** |
  | vs a char literal or constant (`X = 'a'`, `X = #65`, `X = KC`) | **False** |
  | vs a Boolean literal, or a Boolean constant on the right (`X = True`, `X = False`, `not (X = True)`, `X = KB`) | **False** |
  | vs an enumeration value (`X = ea`), vs a set (`X = [1]`), `X in []` | **False** |
  | vs the result of an intrinsic (`X = SizeOf(Integer)`, `X = Ord('a')`, `X = High(Boolean)`, `X < Chr(65)`; `X = Low(Integer)` beside a W1021) | **False** |
  | any **dotted** name whose prefix is unknown, in EVERY shape - arithmetic and `not` included (`A.B`, `A.B > 1`, `A.B < 5`, `A.B = 0`, `A.B + 1 = 1`, `not A.B`, `A.B in [1]`, `A.B.C > 1`) | **False** |

  So the name aborts to True where a NUMBER written or named stands on
  the other side - of the comparison, or of an arithmetic operator whose
  result is compared with one - and is the error token of the False cases
  beside anything else; the rows are what was compiled, and the row of an
  intrinsic's result is not explained by that sentence (dcc64 37.0,
  2026-12-20 and 2026-12-21). Some shapes are errors as well as a verdict: `X = nil`
  is `E2015` and False; `KB = X`, a Boolean constant on the LEFT, `X + 1 =
  'a'` and `Ord(X) = 'a'` are `E2008` and False; `X - KS = 1` is E2015 and
  True; a bare `-X` and `X and X` are `E2012` and False.
  "Unresolvable" covers more than a name declared nowhere: a `var` and a
  typed constant are the same to `{$IF}` - `V > 1`, `TC <> 7` and `TC = 7`
  (with `const TC: Integer = 7`) all abort True, while the untyped `UC <> 7`
  is False; `{$IF V}` bare is E2012 (dcc64 37.0, 2026-10-14) - for an
  `Integer` `V`. A `Boolean` var (`ByteBool`, `LongBool` and an alias
  alike) aborts True under every operator - `not V`, `V = True`, `V and
  False`, `V or False` - except where a short circuit skips it (`False and
  V` is False), and `V > 1` is E2008. Where it is the value itself it reads
  True bare (`{$IF V}`) but False in parentheses (`(V)`, `((V))`); `True and
  V` and `False or V` are `V` itself, so True, while `True and (V)` and
  `False or (V)` are False, and `not (V)` and `(V) and True` abort True. A
  typed `Boolean` constant's `not TB`, `TB = False` and `TB or False` abort
  True too; bare `TB` - and `(TB)`, `False or TB`, `True and TB` alike -
  depends on where it is declared, not on its value: False when it is the
  first typed constant of the program or unit, True after another one
  (`const A: Integer = 1; TB: Boolean = False;` - an earlier `const`
  section counts too). That position rule is the directive's own module's:
  a typed `Boolean` constant of another unit reads True bare and in
  parentheses, whatever its value or place there (`TB`, `(TB)`, `U.TB` of
  a `TB: Boolean = True` and `TC`, `(TC)` of a `TC: Boolean = False`, the
  first typed constant of its unit: all taken), while a variable of another
  unit reads as a local one, True bare and False in parentheses. dcc64
  37.0, 2026-12-01 and 2026-12-02, probes `if-bare-int-var`, `if-bare-boolean-var`, `if-typed-bool-const`,
  `expr-boolean-var-shapes`, `expr-boolean-typed-const-by-position`.

  The True cases are an **abort**, not a value: the verdict goes to the top
  of the directive and the rest of the expression is discarded. All four of
  these take the TRUE branch -

  ```pascal
  {$IF not (X > 1)}        {$IF not not (X > 1)}
  {$IF ((X > 1))}          {$IF (X > 1) and False}
  ```

  so `X > 1` and `not (X > 1)` are True *simultaneously*. Short-circuit
  still protects, because the expression is evaluated strictly left to
  right and the name is never reached: `{$IF False and (X > 1)}`, `{$IF
  Defined(NOPE) and (X > 1)}` and `{$IF Declared(X) and (X > 1)}` are all
  False, and `{$IF True or (X > 1)}` is True.

  The False cases are not a value either: they are an error token, which
  stays one under `not` (the inner False is not inverted), is silently
  dropped at the top of the directive and is a hard **E2015 Operator not
  applicable** the moment it has to feed `and` / `or`: `{$IF X >= '1.0'}`
  compiles and is False, `{$IF (X >= '1.0') and True}` does not compile.
  The bare name is such a token as it is read, and no short circuit skips
  it: `{$IF X and True}`, `{$IF X or True}`, `{$IF True or X}` and `{$IF
  False and X}` are each E2015, the branch not taken (dcc64 37.0,
  2026-12-20).
- ⚠️ *`SizeOf` of an unresolvable type is `4`* - a real value, not an abort,
  so `{$IF SizeOf(TNoSuchType) <> 32}` is True while `{$IF
  SizeOf(TNoSuchType) = 32}` is False. `Declared(X)` and `Defined(X)`
  likewise answer a plain False and never abort, which is what makes the
  `{$IF not Declared(X)}` fallback work (dcc64 36.0 and 37.0).
- *Two values a declaration does not give* (dcc64 37.0, 2026-11-29; dcc64
  and dcc32 37.0, 2026-11-13 for the second):
  - a decimal literal past `High(UInt64)` is a real here - `{$IF
    18446744073709551616 > 0}` is True - where a declaration's is `E2102`
    (B.5.1). A real operand makes the operation real, in the target's
    precision: `9007199254740993 * 1.0 = 9007199254740992` is True on dcc64
    (Double) and False on dcc32 (80-bit Extended);
  - a fold that overflows reports its `E2099 Overflow in conversion or
    arithmetic operation` (4.2.1) and the directive still takes a branch,
    by the wrapped value: `High(Int64) + 1 < 0`, `$FFFFFFFFFFFFFFFF + 1 = 0`
    and `-$FFFFFFFFFFFFFFFF = 1` are True, `High(Integer) + 1 > 0` (an
    Integer overflow) and `High(Cardinal) + 1 = 4294967296` False, each
    with the E2099.
- *The fold itself is 3.2.1's and 4.2.1's*: which intrinsics fold and what
  `High`, `Low`, `Length` and `SizeOf` answer, a set constant's operators
  (3.2.1), the integer types a fold computes in, its overflow, the casts
  and the intrinsics' values (4.2.1). A directive shows the values a
  `const` declaration of the same expression has (dcc64 37.0, 2026-11-13
  and 2026-12-20). What differs here:
  - *What does not fold is an unresolved name, not an error.* `Sqr` of a
    real, `Int`, `Frac`, `Sqrt`, `UpCase` and a user function are `E2026
    Constant expression expected` in a declaration (`const A = Int(1.5)`;
    dcc64 37.0, 2026-12-21); here they read as an unresolved name - an
    abort to True against a number (`Int(1.5) = 1`, `Int(1.5) = 7`,
    `Sqrt(4) = 2` all taken), False against a string (`Int(1.5) = 'x'`,
    with an `E2008`).
  - *An intrinsic that answers from its argument's type takes a name that
    does not resolve here* - a variable, a typed constant: `High(VB) = 255`
    for `VB: Byte`, `High(VE) = e3`, `High(VS) = 9` for a variable of a
    subrange `TSub`, `High(VA) = 20` for `VA: array[10..20] of Byte` (a
    typed constant array the same), `High(VShort) = 10`, `Length(V)` of a
    static array variable or typed constant, `SizeOf(CArr) = 12` for
    `CArr: array[0..2] of Integer`; a typed `Integer` constant's `High(CT)
    > 0` is True with `W1022 Comparison always evaluates to True`.
  - *An indexed string constant is no value*: `CStr[1] = 'a'` reads False in
    every shape (`<>`, `not (...)`; against a number it is E2008), where a
    typed constant array's element aborts like the array.
  - *A Boolean constant under `not`* is its value inverted, unlike an
    unresolved name's: with `const CFlag = True; CNo = False`, `not CFlag`,
    `not (CFlag)` and `CNo or not CFlag` are False, `CNo = not CFlag` True.
  - *An error of the fold does not stop the directive* - it is reported
    and a branch is still taken: by the wrapped value after `E2099` (the
    bullet above; `MaxInt + 1 > MaxInt` is False, `(MaxInt + 1) < 0` and
    `High(Cardinal) + 1 = 0` True), by 0 after `E2098 Division by zero`
    (`1 div 0 = 0` is True) and after the E2099 of a `div` or `mod` by
    -1 (`Low(Integer) div -1 = 0`, `Low(Integer) div -1 - 1 = -1`,
    `Low(Integer) mod -1 = 0` and `Low(Int64) div -1 = 0` are True), and
    the THEN branch whatever the condition after the `E2089 Invalid
    typecast` of a real cast to an integer type (`Integer(1.5) = 1`,
    `Integer(1.5) = 2`, `Integer(1.5) > 100` and `not (Integer(1.5) =
    1)` are all taken; dcc64 37.0, 2026-12-21).
  - (dcc32 / dcc64 37.0, 2026-12-11, probes `expr-bool-const-not` to
    `expr-real-div-zero`, `expr-div-minus-one-e2099` and
    `expr-sizeof-int-literals`.)

### 1.3.9 `Declared()`

| | |
|---|---|
| **Introduced** | Delphi 6 |
| **Deprecated** | - |
| **Status** | ✅ Current |

`Declared(D)`, in an `{$IF}` expression (1.3.8), is True when the designator
`D` resolves at the directive's position, and False - never an error -
when it does not.

**Example**

```pascal
{$IF not Declared(UInt64)}
type UInt64 = QWord;
{$IFEND}
```

**Semantics & parsing notes**

- ⚠️ *The rule.* A name is declared at a directive when the scope in effect
  there holds it: a compiler-provided name (`Declared(AnsiChar)`,
  `Declared(UInt64)`) in every unit, with no declaration read; an imported
  name always; a name of the unit itself from its declaration on, by
  POSITION, in the token stream as the directives above left it. So the
  guard is True wherever the name does exist, which is the normal case.
- *The scope is the one in effect at the directive* (dcc64 37.0,
  2026-09-27): in a routine's body its locals, parameters, local constants,
  the routine's own name and - in a method - the class's fields are
  declared; a local of ANOTHER routine, earlier or later, is not, nor a
  local of a routine NESTED in this one; an inline `var` counts from its
  own declaration on. A forward declaration counts (`TFoo = class;` above,
  the full `TFoo` below: declared between them). The unit's own name and a
  name in its `uses` clause are declared. A generic's bare name is NOT:
  with only `TG<T>` declared, `Declared(TG)` is False - the rule that makes
  a bare name skip a same-named generic (16.1.2).
- *By position* (dcc64 37.0): a name declared textually ABOVE the directive
  and in scope there is declared - in the interface or the implementation,
  and a routine's LOCAL declaration inside that routine's body (`var temp:
  PItem;` then `{$IF Declared(temp)} temp := P; {$IFEND}` in the body) -
  while a name declared below, or inside its own `not Declared` guard, is
  not until after it.
- *"Above" is the token stream as the directives above it left it:* an
  earlier guard adds or removes a declaration a later guard asks about.
  With `{$IF not Declared(KFlag)} type TRec = record end; {$IFEND}` and,
  below it, `{$IF Declared(TRec)}`, a unit whose import declares `KFlag`
  has no `TRec`, and the second guard is False. A guard reads only what
  lies above it, so the decisions settle top down. Includes are spliced
  in: an `{$I}` BELOW the directive puts its text below it, however the
  includer's own lines run. `{$IF Declared(Foo)} {$DEFINE HAS_FOO} {$IFEND}`
  then `{$I foo.inc}` (which declares `Foo`) then `{$IFNDEF HAS_FOO} const
  Bar = 1; {$ENDIF}` compiles with `Bar` declared: the guard is False. The
  `not Declared(Foo)` form takes its text (dcc64 37.0, 2026-10-15).
- *A unit the taken branch imports* (`{$IF Declared(KFlag)} uses UNew;
  {$IFEND}`) is an import like any other: its own imports are part of the
  closure, its identifiers are checked - an undeclared identifier in UNew
  is reported - its own guards are decided the same way, and a class of the
  importer takes an inherited member through UNew's ancestor from UNew's
  own import (dcc64 37.0, 2026-10-15).
- *The argument is a designator, not an identifier*
  (`Declared(System.Embedded)`): the whole name is asked about, not its
  head. Three cases (dcc64 37.0, 2026-11-13):
  - *A unit in front* - the qualifier of 1.3.8. The name is declared when
    EVERY segment after the unit resolves, member by member:
    `Declared(UC.QC)`, `Declared(System.TObject)`,
    `Declared(SysInit.HInstance)`, `Declared(System.SysUtils.Exception)`,
    `Declared(System.Length)` (an intrinsic, 1.2.3), `Declared(UC.TE.e1)`
    and a field's `UCD.TR.F` are True; `Declared(SysUtils.Exception)` with
    `uses System.SysUtils` (a last segment does not qualify),
    `Declared(UC.Missing)`, `Declared(Nope.X)`, `UCD.TE.e9` and `UCD.TR.G`
    are False. A unit's name alone is declared
    (`Declared(System.SysUtils)`, `Declared(UQ)` in UQ, and `Declared(System)`
    and `Declared(SysInit)`, which no `uses` clause names; dcc32 / dcc64
    37.0, 2026-12-11).
  - *The own unit's name in front* answers by position like a bare name,
    from the unit-level declarations only: `Declared(UQ.Later)` above
    `const Later` is False; in a routine declaring `const Loc`,
    `Declared(P3.Loc)` is False where `Declared(Loc)` is True; `DQ4.TE4.g1`
    above `TE4` is False and below it True, `DQ4.TO4.TIn.K` True,
    `DQ4.TE4.Nope` False.
  - *No unit in front:* only the head is read - `Head.Member` is
    `Declared(Head)`, and the member is never looked at, so `TE.e9`,
    `TR.G`, `TObject.Nope` and a constant's `K2.Foo` are True wherever
    `TE`, `TR`, `TObject`, `K2` are declared (an import, or the own unit's
    declaration above the guard: `Declared(TL.x)` above `TL = (x)` is
    False) - and a longer name is False even when every part exists
    (`TO2.TIn.K` with a nested class `TIn` declaring `K`, `TE.e1.Foo`).

---

## 1.4 Compiler limits

### 1.4.1 Nesting depth

| | |
|---|---|
| **Introduced** | - |
| **Deprecated** | - |
| **Status** | ✅ Current |

The grammar puts no bound on how deeply a construct nests, but the compiler
does: it reads and checks nested text recursively, and past a certain depth
its own stack runs out. The compile then stops with
`F2084 Internal Error: GPFC00000FD-...` (`C00000FD` is the stack-overflow
exception) at the construct, and nothing after it is compiled. There is no
message that names the limit, and no directive or switch moves it.

**Example**

```pascal
I := I + I + I + ... ;     { about 25,500 terms: F2084 }
I := ((((... I ...))));    { about 2,800 parentheses (dcc64): F2084 }
```

**Semantics & parsing notes**

- *The limits measured.* The last size that compiles, by bisection over
  generated programs (`I`, `S`, `PR` variables of a program; dcc64 / dcc32
  37.0, 2026-12-02; the failing size one step above each gives F2084):

  | shape | dcc64 | dcc32 |
  |---|---|---|
  | a left-deep operator chain: `I + I + ...`, `S + 'a' + ...` | 25,477 | 25,477 |
  | a member chain `PR.B.B. ... .B.C[0]` (`B: PRec` in a record) | 25,477 | 25,477 |
  | nested parentheses `( ( ... I ... ) )`, a unary chain `- - ... I` | 2,783 | 3,174 |
  | nested calls `F(F( ... I ... ))` | 1,563 | 1,709 |
  | nested `begin ... end` | 2,637 | 2,978 |
  | nested `if I = 0 then if ...` | 2,490 | 2,490 |
  | nested `with R do with R do ...` | 2,344 | 2,637 |
  | nested `while I = 0 do while ...` | 2,442 | 2,734 |
  | nested `try ... finally end`, `try ... except on E: TObject do ... end` | 2,490 | 2,783 |
  | `case` nested in the `else` of a `case` | 1,270 | 1,270 |
  | an `else if` chain, `if ... then ... else if ... then ...` (arms) | 18,059 | 14,154 |

  The numbers count the operators, links or nesting levels written. They
  are the compiler's resources, not a rule of the language: they differ
  between the two compilers, and a shape that costs more per level (a call
  over a parenthesis) gives out earlier.
- *A constant chain folds.* `1 + 1 + ... + 1` of literal operands shows no
  limit at 100,000 terms (dcc64 37.0, 2026-12-02): it is folded as it is
  read, and the chain never grows. A chain of string literals,
  `S := 'a' + 'a' + ...` - the shape a long text takes, since one literal
  holds 255 characters at most - compiles at 53,198 terms on both compilers
  and stops one step above with `F2046 Out of memory`, not a stack
  overflow. A variable anywhere in the chain (`I + I + ...`, `S + 'a' +
  ...`) keeps the tree, and the first row applies.
- *An `else if` chain is not nesting either, nearly.* Each `if` after an
  `else` is the else branch of the one before, so the chain is a nest in
  form; the compiler reads it some seven times deeper than nested `if`
  statements (the last row).
- *Text deeper than the limit is not compilable Object Pascal* - no program
  that the compiler accepts holds it. A tool that reads the language owes
  such text a diagnostic and may draw its own line lower, as long as it stays
  above the depths real source reaches: across some 3,100 units of
  application, library and runtime source, the longest operator chain is
  118 operands and the deepest expression tree 122 levels.
- *A chain of declarations is not nesting.* `t1 = Low(t0)..High(t0);
  t2 = Low(t1)..High(t1); ...` compiles at 100,000 declarations (dcc64
  37.0, 2026-12-02): each declaration is complete when it is read, and the
  next one only looks the previous one up.
