# Appendix C - Hints, Warnings & the Error-Code Index

Every hint (`H`) and warning (`W`) the Delphi 13 compiler can print: the
compiler's message table (the same numbers and texts in dcc32 and dcc64), its
table of `{$WARN}` identifiers, and the option table of the MSBuild task that
maps each identifier to a `DCC_` property.

The appendix owns the facts of a message: its number, its text and what
fills the slots, its identifier, its default, its class, whether the compiler
printed it and the position it is reported at. The RULE of a message - which
constructs raise it - belongs to the chapter section that governs the
construct: the item says in one sentence what the message reports, and its
**Governed by** row links the section where the rule is settled. A message
no chapter names - most of the off-by-default, build and
documentation-comment messages - has its whole statement in its item, and
the row names the section of the construct.

How the states are set (`{$WARNINGS}`, `{$HINTS}`, `{$WARN id
ON|OFF|ERROR|DEFAULT}`, `-W`, `-H`, the project properties) is
[1.3.6](01-program-structure.md). Errors are not catalogued one by one; C.5
indexes the error codes the chapters cite. C.6 collects what is open: the
messages not reproduced and the points not determined.

Every item marked `verified` was checked by compiling a test program with
dcc64 37.0 (dcc32 37.0 where an item says so), 2026-11-27, under six
settings: default, `-W-`, `-H-`, `-W+id`, `-W-id`, `-W^id`. An item marked
`not reproduced` gives the text of the compiler's message table; no program
made the compiler print it.

---

## C.1 The shape of the catalog

- **Numbers and letters.** A message has a number and a text. The number
  identifies it; the letter is the state it is printed in - `W` a warning,
  `H` a hint, `E` an error, `F` a fatal one - and a warning raised to an
  error keeps its number ([1.3.6](01-program-structure.md)). The table
  stores 101 texts with a neutral prefix: 1000-1079 and 1201-1208 (the
  warnings with an identifier) and a few of the 2xxx range.
- **Identifiers.** The compiler has 88 `{$WARN}` identifiers, in the order
  of the numbers: the n-th identifier governs message 1000+n (80 of them,
  1000-1079), the last eight (`XML_*`) govern 1201-1208. Every one of the
  88 is accepted by `{$WARN}`, the dead ones included; the directive's
  forms and what it rejects are 1.3.6's.
- **Hints have no identifier** and follow `{$HINTS}` alone (1.3.6); the one
  hint with an identifier is `H1054`, the plain `{$MESSAGE}` (C.2.55).
- **MSBuild properties.** How a property becomes a switch is 1.3.6's; which
  identifier has one is each item's **`$WARN` id** row. 77 identifiers have
  a property, named `DCC_` plus the identifier - with one exception,
  `DCC_WIDENING_STRING_LOST` for `CVT_WIDENING_STRING_LOST`
  (`DCC_CVT_WIDENING_STRING_LOST` is ignored). Eleven have none and can be
  set only in source or through `DCC_AdditionalSwitches`: `RLINK_WARNING`,
  `NON_PORTABLE_TYPECAST` and `UNSAFE_VOID_POINTER` (present in the
  build task's option table, absent from `CodeGear.Delphi.Targets`), and
  `LOST_EXTENDED_PRECISION`, `LNKDFM_NOTFOUND`, `MOBILE_DELPHI`,
  `OVERLOADING_ARRAY_PROPERTY`, `POINTER_CAST_NARROWER`,
  `POINTER_CAST_MIGRATION`, `POPOPT_WITH_NO_MATCHING`,
  `MISSING_POPOPT` (absent from both).
- **Defaults.** Stated for the messages that could be produced: one that
  appears with no setting is on; one that appears only under `-W+id` is
  off. Off by default: W1046, W1047, W1048, W1059, W1060, W1066, W1068,
  W1071, W1072, W1076, W1077. W1070 is off in the MSBuild option table and
  was never printed. The option table agrees with the compiler for every
  message printed except W1073 (C.2.74).
- **Numbers that are errors.** Seven numbers of the warning range are
  printed as errors that no setting lowers: `E1012` (the narrow-target half
  of 1012, C.2.13), `E1019` (a `for` counter that is no simple variable,
  C.2.20), `E1025` under C++ output (C.2.26), `E1026` / `F1026`,
  `F1027`, `E1030` (`F1030` on the command line) and `E1038`. 1012,
  1019 and 1025 are warnings in their other shapes; the other four are never
  anything but errors - their identifiers exist, are accepted and change
  nothing.
- **Parts of an item.** Every item has the same parts in the same order.
  The heading gives the letter, the number and the text; the letter is the
  one dcc prints with no setting - `W` or `H`, `E` / `F` for a number
  printed only as an error; a number never printed keeps `W` (it has an
  identifier) or `H`, and `x` where the table's text has the neutral
  prefix. Then the table:

  | Row | Holds |
  |---|---|
  | **Text** | the message as the table stores it, with `%s`, `%ld`, `%X` for its slots |
  | **Slots** | what fills the slots, in order; present where the sentence and the example do not show it |
  | **`$WARN` id** | the identifier and, in parentheses, its MSBuild property or `no MSBuild property`; for a hint, `none` |
  | **Default** | `on` or `off` where the message was printed; `on` / `off per the MSBuild option table` - that table's value for a message never printed; `not determined` - never printed, and no value in the table; `an error; the id changes nothing` for a number printed only as an error |
  | **Class** | `source`, `flow`, `codegen/linker/build` or `obsolete` (below) |
  | **Repro** | `verified` (printed as a hint or warning), `verified as an error only`, or `not reproduced` |
  | **Reported at** | the position the message is printed with; present where it is not the default one (**Position**, below) |
  | **Governed by** | the section that states the rule; for a message whose rule is the item's own, the section of the construct |

  Under the table: one sentence saying what the message reports, an
  example, and then only what no chapter states. A sentence starting "Not
  reproduced:" says what was tried; a last line starting "Not determined:"
  names what is open, and C.6 lists all of those.
- **Classes.** `source` - decidable from the module's source and its uses
  closure, given the target and the options (some need `--doc` or the
  compiler's code page); `flow` - needs the compiler's data-flow analysis of a
  routine body; `codegen/linker/build` - depends on the build (packages,
  object and resource files, the linker) and is not decidable from one
  module's source; `obsolete` - not emitted by dcc 37.0 for Windows
  (leftovers of the .NET, POSIX-hosted and ARC compilers, or shapes that are
  errors or silent now).
- **Position.** A message about a construct stands at the token AFTER the
  construct, on that token's line - a statement's last constant is
  reported on the line of the `;` that follows it. An item whose message
  stands there has no **Reported at** row. The constructs:

  | The token after | Messages |
  |---|---|
  | the constant | W1012, W1013, W1014, W1018 (the label), W1061 - W1064 |
  | the value | W1071, W1072 |
  | the converted expression | W1057, W1058 |
  | an operator's right operand | W1021 - W1024, W1073; W1050 (of `in`; for a set type, the token after the type) |
  | the cast, with its `)` | W1044, W1048, W1059, W1060, W1076, W1077 |
  | the call, with its `)` | W1020, H2243, H2244 |
  | the argument - the `,` or `)` | W1015 |
  | the `for` counter - the `:=` or `in` | W1019 |
  | the unit's name in a `uses` clause | W1004 - W1007 |
  | the property's declaration | W1075 |

  A row is present where the position is another one: the NAME the
  message is about (W1000 - W1003, W1010, H2164, H2219, H2365, H2269); a
  word or token of the construct itself (W1009 the `:`, W1046 the `case`,
  W1055 `published`, W1066 the literal, W1068 the token after `:=`, W1074
  the attribute, H2135 the `do` or the `while`, H2509 the inner
  parameter, W1054 and W1078 the directive); a statement's line, for the
  rows of the flow analysis and of inlining (W1035 - W1037, H2077, H2443,
  H2445); the end of a section or of the module, for the messages of a
  pass made there (W1008, W1029, W1032, W1079, W1205 - W1208), and
  W1011's text. W1047 has a position per construct (C.2.48). Which
  token's directive STATE decides whether a message is said is another
  question: 1.3.6's table. For the printed messages named in neither
  list - W1025, W1033 and the numbers printed only as errors - no
  position was recorded (C.6).
- **Not in dcc 37.0.** W1080 (the `noreturn` warning of 13.1,
  [Appendix A](A-version-history.md)) is not in the 37.0 message table.

Counts: 130 numbers - 88 with an identifier (1000-1079, 1201-1208) and 42 of
the 2xxx range. 122 have an item (80 in C.2, 8 in C.3, 34 in C.4); the other
8 are the I/O texts and the error numbers named at the head of C.4. Of the
122, by class: 81 source, 4 flow, 18 codegen/linker/build, 19 obsolete; by
**Repro**: 72 printed as a hint or warning, 4 only as errors, 46 not
reproduced.

---

## C.2 Warnings with an identifier (1000-1079)

### C.2.1 W1000 Symbol '%s' is deprecated%s

| | |
|---|---|
| **Text** | `Symbol '%s' is deprecated%s` |
| **Slots** | the symbol; then `: 'text'` of a `deprecated 'text'`, or nothing |
| **`$WARN` id** | `SYMBOL_DEPRECATED` (`DCC_SYMBOL_DEPRECATED`) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Reported at** | the name; the other uses of 2.5.3 below |
| **Governed by** | [2.5.3](02-fundamental-types.md), [2.5.2](02-fundamental-types.md) |

A use of a symbol declared with the `deprecated` hint directive, one message
per use (2.5.3).

```pascal
procedure F; deprecated 'use H';
begin end;
begin
  F;   // W1000 Symbol 'F' is deprecated: 'use H'
end.
```

Where the four symbol messages W1000 - W1003 stand for the uses that write
no name at the place (the uses are 2.5.3's):

| Use | Reported at |
|---|---|
| a dispatched call's second message; a property's virtual accessor | the `end` closing the routine |
| a class's method bound to an interface's | the class's line, and the token ending the type section - for a class nested in a class or a record, at any depth, the OUTERMOST section (the token after the outer type's `;`, or after the last type declared beside it). A generic class, a class nested in a generic type and a generic class nested in a plain one: the class's line alone |
| a class operator an expression applies; a conversion operator | the token AFTER the expression: an operator's after its right operand (a conversion of one of its operands there too), an assignment's value's, an argument's, a condition's; a cast's and `Inc` / `Dec` / `Round` / `Trunc`'s after the `)` |
| the methods a `for ... in` loop calls | the token after the collection - the `do`; a virtual one once more at the `end` closing the routine |
| a name in a `{$IF}` / `{$ELSEIF}` expression | the name, inside the directive |
| an abstract method of a class constructed | the token after the call, before the method's W1020 |

### C.2.2 W1001 Symbol '%s' is specific to a library

| | |
|---|---|
| **Text** | `Symbol '%s' is specific to a library` |
| **`$WARN` id** | `SYMBOL_LIBRARY` (`DCC_SYMBOL_LIBRARY`) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Reported at** | as W1000 (C.2.1) |
| **Governed by** | [2.5.3](02-fundamental-types.md), [6.6.1](06-routines.md) |

A use of a symbol declared with the `library` hint directive (2.5.3).

```pascal
type T = procedure library;
var X: T;   // W1001 Symbol 'T' is specific to a library
```

Where the word `library` is the hint directive, and the one heading that
does not take it, is 2.5.2's.

### C.2.3 W1002 Symbol '%s' is specific to a platform

| | |
|---|---|
| **Text** | `Symbol '%s' is specific to a platform` |
| **`$WARN` id** | `SYMBOL_PLATFORM` (`DCC_SYMBOL_PLATFORM`) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Reported at** | as W1000 (C.2.1) |
| **Governed by** | [2.5.3](02-fundamental-types.md), [6.6.1](06-routines.md), [6.7.1](06-routines.md) |

A use of a symbol declared with the `platform` hint directive (2.5.3). Every
target compiler reports it alike.

```pascal
procedure F; platform;
begin end;
begin
  F;   // W1002 Symbol 'F' is specific to a platform
end.
```

An `external ... index` clause reports `Symbol 'INDEX'` (6.7.1).

### C.2.4 W1003 Symbol '%s' is experimental

| | |
|---|---|
| **Text** | `Symbol '%s' is experimental` |
| **`$WARN` id** | `SYMBOL_EXPERIMENTAL` (`DCC_SYMBOL_EXPERIMENTAL`) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Reported at** | as W1000 (C.2.1) |
| **Governed by** | [2.5.3](02-fundamental-types.md), [2.5.2](02-fundamental-types.md) |

A use of a symbol declared with the `experimental` hint directive (2.5.3).

```pascal
procedure F; experimental;
begin end;
begin
  F;   // W1003 Symbol 'F' is experimental
end.
```

### C.2.5 W1004 Unit '%s' is specific to a library

| | |
|---|---|
| **Text** | `Unit '%s' is specific to a library` |
| **Slots** | the unit's name as its own heading spells it |
| **`$WARN` id** | `UNIT_LIBRARY` (`DCC_UNIT_LIBRARY`) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [1.2.1](01-program-structure.md) |

A `uses` entry naming a unit whose heading carries `library` (1.2.1).

```pascal
unit u library;   // in u.pas
uses u;           // W1004 Unit 'u' is specific to a library
```

### C.2.6 W1005 Unit '%s' is specific to a platform

| | |
|---|---|
| **Text** | `Unit '%s' is specific to a platform` |
| **Slots** | the unit's name as its own heading spells it |
| **`$WARN` id** | `UNIT_PLATFORM` (`DCC_UNIT_PLATFORM`) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [1.2.1](01-program-structure.md) |

A `uses` entry naming a unit whose heading carries `platform` (1.2.1).

```pascal
unit u platform;
uses u;   // W1005 Unit 'u' is specific to a platform
```

### C.2.7 W1006 Unit '%s' is deprecated

| | |
|---|---|
| **Text** | `Unit '%s' is deprecated` |
| **Slots** | the unit's name as its own heading spells it |
| **`$WARN` id** | `UNIT_DEPRECATED` (`DCC_UNIT_DEPRECATED`) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [1.2.1](01-program-structure.md) |

A `uses` entry naming a unit whose heading carries `deprecated` (1.2.1).

```pascal
unit u deprecated;
uses u;   // W1006 Unit 'u' is deprecated
```

### C.2.8 W1007 Unit '%s' is experimental

| | |
|---|---|
| **Text** | `Unit '%s' is experimental` |
| **Slots** | the unit's name as its own heading spells it |
| **`$WARN` id** | `UNIT_EXPERIMENTAL` (`DCC_UNIT_EXPERIMENTAL`) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [1.2.1](01-program-structure.md) |

A `uses` entry naming a unit whose heading carries `experimental` (1.2.1).

```pascal
unit u experimental;
uses u;   // W1007 Unit 'u' is experimental
```

### C.2.9 W1008 Integer and HRESULT interchanged

| | |
|---|---|
| **Text** | `Integer and HRESULT interchanged` |
| **`$WARN` id** | `HRESULT_COMPAT` (`DCC_HRESULT_COMPAT`) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Reported at** | the class's line, and the line of the token ending the type section |
| **Governed by** | [14.2.1](14-interfaces.md) |

A class's method that implements an interface's method with `Integer` and
`HRESULT` standing for each other in the result or in a parameter: the class
compiles, the method is bound, and the binding is reported (14.2.1 has the
rule: which types count, the overload taken, the two rows).

```pascal
type
  II = interface
    function A: HRESULT; stdcall;
  end;
  TC = class(TInterfacedObject, II)   // W1008 Integer and HRESULT interchanged
    function A: Integer; stdcall;
  end;
```

The warning also comes TOGETHER with `E2291 Missing implementation of
interface method` for a pair the compiler does not bind: one method
`safecall` returning T and the other `stdcall` returning `HRESULT` with the
result as an `out` parameter (either direction; a `safecall` procedure
against a `stdcall` function returning `HRESULT` with no `out` parameter is
E2291 alone), and an interchange beside a place that differs otherwise or a
calling convention that differs. Assigning between `Integer` and `HRESULT`
values is silent; routines of the two result types through procedural types
are E2010 (dcc64 and dcc32 37.0, 2026-11-30).

### C.2.10 W1009 Redeclaration of '%s' hides a member in the base class

| | |
|---|---|
| **Text** | `Redeclaration of '%s' hides a member in the base class` |
| **`$WARN` id** | `HIDING_MEMBER` (`DCC_HIDING_MEMBER`) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Reported at** | the `:` before the property's type |
| **Governed by** | [13.1.1](13-properties-events.md), [12.2.3](12-inheritance-polymorphism.md) |

A property declared with a type, whose name finds a visible inherited member
that is not a property - a field, class variable, constant, nested type or
method; every other pair is silent (13.1.1).

```pascal
type
  TA = class
    procedure M;
  end;
  TB = class(TA)
    property M: Integer read F;   // W1009 Redeclaration of 'M' hides a member in the base class
  end;
```

### C.2.11 W1010 Method '%s' hides virtual method of base type '%s'

| | |
|---|---|
| **Text** | `Method '%s' hides virtual method of base type '%s'` |
| **Slots** | the method; the class declaring the virtual method |
| **`$WARN` id** | `HIDDEN_VIRTUAL` (`DCC_HIDDEN_VIRTUAL`) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Reported at** | the method's name |
| **Governed by** | [12.2.3](12-inheritance-polymorphism.md), [12.2.1](12-inheritance-polymorphism.md), [13.1.1](13-properties-events.md) |

A method declared without `override` or `reintroduce` whose name finds, as
the nearest visible member of the ancestors, a virtual or dynamic method
(12.2.3).

```pascal
type
  TA = class
    procedure M; virtual;
  end;
  TB = class(TA)
    procedure M;   // W1010 Method 'M' hides virtual method of base type 'TA'
  end;
```

### C.2.12 W1011 Text after final 'END.' - ignored by compiler

| | |
|---|---|
| **Text** | `Text after final 'END.' - ignored by compiler` |
| **`$WARN` id** | `GARBAGE` (`DCC_GARBAGE`) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Reported at** | the line on which the first element of the text ends |
| **Governed by** | [1.1.1](01-program-structure.md) |

Text after the final `end.` of a module - anything but blanks, control
characters and `//` comments (1.1.1).

```pascal
begin
end.
garbage   // W1011 Text after final 'END.' - ignored by compiler
```

### C.2.13 W1012 Constant expression violates subrange bounds

| | |
|---|---|
| **Text** | `Constant expression violates subrange bounds` |
| **`$WARN` id** | `BOUNDS_ERROR` (`DCC_BOUNDS_ERROR`) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [2.6.2](02-fundamental-types.md), [2.2.5](02-fundamental-types.md), [5.3.2](05-statements.md), [5.5.1](05-statements.md), [13.1.5](13-properties-events.md), [2.6.5](02-fundamental-types.md) |

A constant outside its ordinal target that dcc lets through. Every other
such constant is the error `E1012` with the same text, which the id does not
govern: `-W-BOUNDS_ERROR` and `{$WARNINGS OFF}` leave it standing. Which of
the two a constant is - by its own size and the target's host - and the
sites are 2.6.2's; a `case` label's 5.3.2's.

```pascal
var I: Integer;
begin
  I := 3000000000;   // W1012 Constant expression violates subrange bounds
end.
```

A folded constant is judged as the value and type its fold gives (2.6.2).

### C.2.14 W1013 Constant 0 converted to NIL

| | |
|---|---|
| **Text** | `Constant 0 converted to NIL` |
| **`$WARN` id** | `ZERO_NIL_COMPAT` (`DCC_ZERO_NIL_COMPAT`) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [10.1.2](10-pointers-files.md) |

An integer constant expression of the value 0, other than a constant's name
standing alone, where a pointer is expected (10.1.2): `K0 + 0`, `K0 * 1`
and `Integer(0)` warn like `0`, the bare `K0` is `E2010 Incompatible types:
'Pointer' and 'Integer'` (dcc64 37.0, 2026-12-20).

```pascal
var Q: Pointer;
begin
  Q := 0;   // W1013 Constant 0 converted to NIL
end.
```

In a comparison (`P = 0`) the constant is E2015 (10.1.2).

### C.2.15 W1014 String constant truncated to fit STRING[%ld]

| | |
|---|---|
| **Text** | `String constant truncated to fit STRING[%ld]` |
| **Slots** | N |
| **`$WARN` id** | `STRING_CONST_TRUNCED` (`DCC_STRING_CONST_TRUNCED`) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [7.1.3](07-strings.md), [2.6.5](02-fundamental-types.md) |

A string constant longer than the `string[N]` it is converted to (7.1.3).

```pascal
var S: string[3];
begin
  S := 'abcdef';   // W1014 String constant truncated to fit STRING[3]
end.
```

### C.2.16 W1015 FOR-Loop variable '%s' cannot be passed as var parameter

| | |
|---|---|
| **Text** | `FOR-Loop variable '%s' cannot be passed as var parameter` |
| **`$WARN` id** | `FOR_LOOP_VAR_VARPAR` (`DCC_FOR_LOOP_VAR_VARPAR`) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [5.5.1](05-statements.md), [5.5.2](05-statements.md), [4.14](04-expressions-operators.md) |

The control variable of an enclosing `for` or `for ... in` loop passed as a
`var`, `out` or untyped `var` argument inside the loop body - to any kind of
callee, the compiler's own routines that take it by reference included. One
row per argument, at the token after it (5.5.1).

```pascal
for I := 1 to 3 do
  Q(I);   // Q(var X: Integer): W1015 FOR-Loop variable 'I' cannot be passed as var parameter
```

Among overloads the same argument is the error E2250 (5.5.1).

### C.2.17 W1016 Typed constant '%s' passed as var parameter

| | |
|---|---|
| **Text** | `Typed constant '%s' passed as var parameter` |
| **`$WARN` id** | `TYPED_CONST_VARPAR` (`DCC_TYPED_CONST_VARPAR`) |
| **Default** | on per the MSBuild option table |
| **Class** | obsolete |
| **Repro** | not reproduced |
| **Governed by** | [3.2.2](03-variables-constants.md) |

Not emitted by dcc 37.0: under `{$J-}` a typed constant as a `var` argument is
`E2197`, under `{$J+}` it is silent.

### C.2.18 W1017 Assignment to typed constant '%s'

| | |
|---|---|
| **Text** | `Assignment to typed constant '%s'` |
| **`$WARN` id** | `ASG_TO_TYPED_CONST` (`DCC_ASG_TO_TYPED_CONST`) |
| **Default** | on per the MSBuild option table |
| **Class** | obsolete |
| **Repro** | not reproduced |
| **Governed by** | [3.2.2](03-variables-constants.md) |

Not emitted by dcc 37.0: under `{$J-}` an assignment to a typed constant is
`E2064`, under `{$J+}` it is silent.

### C.2.19 W1018 Case label outside of range of case expression

| | |
|---|---|
| **Text** | `Case label outside of range of case expression` |
| **`$WARN` id** | `CASE_LABEL_RANGE` (`DCC_CASE_LABEL_RANGE`) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [5.3.2](05-statements.md) |

A case label that, cut to the bytes of the selector's host, lies outside a
selector that is a subrange - beside the E1012 or W1012 the label takes for
its value (5.3.2). The one shape that compiles is a 64-bit label over a
subrange of a 4-byte host.

```pascal
type TX = 0..3000000000;
var X: TX;
begin
  case X of
    9223372036854775807: ;   // W1012 and W1018 Case label outside of range of case expression
  end;
end.
```

### C.2.20 W1019 For loop control variable must be simple local variable

| | |
|---|---|
| **Text** | `For loop control variable must be simple local variable` |
| **`$WARN` id** | `FOR_VARIABLE` (`DCC_FOR_VARIABLE`) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [5.5.1](05-statements.md) |

A `for` or `for ... in` loop whose control variable is a variable of the
unit or the program itself, standing in a routine, a method, an anonymous
method or a unit's `finalization` part. The same loop directly in the main
block or in an `initialization` part is silent. A counter that is not a
simple variable at all is the error `E1019` with the same text - and so is a
variable of ANOTHER unit, a `threadvar` and an `absolute` variable, whatever
the setting. At the token after the counter (5.5.1).

```pascal
var G: Integer;
procedure R;
begin
  for G := 1 to 3 do ;   // W1019 For loop control variable must be simple local variable
end;
```

### C.2.21 W1020 Constructing instance of '%s' containing abstract method '%s.%s'

| | |
|---|---|
| **Text** | `Constructing instance of '%s' containing abstract method '%s.%s'` |
| **Slots** | the class constructed; the class and the method that are abstract |
| **`$WARN` id** | `CONSTRUCTING_ABSTRACT` (`DCC_CONSTRUCTING_ABSTRACT`) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [12.2.4](12-inheritance-polymorphism.md) |

A constructor call through a class name - not a class reference,
`inherited`, `Self` or a type parameter - one message per abstract method
the class's name lookup still finds abstract (12.2.4).

```pascal
type
  TA = class
    procedure M; virtual; abstract;
  end;
begin
  TA.Create.Free;   // W1020 Constructing instance of 'TA' containing abstract method 'TA.M'
end.
```

### C.2.22 W1021 Comparison always evaluates to False

| | |
|---|---|
| **Text** | `Comparison always evaluates to False` |
| **`$WARN` id** | `COMPARISON_FALSE` (`DCC_COMPARISON_FALSE`) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [4.5](04-expressions-operators.md) |

A comparison of an integer operand with a constant that is False for every
value of the operand's host type (4.5).

```pascal
var B: Byte;
begin
  if B > 255 then ;   // W1021 Comparison always evaluates to False
end.
```

Not determined: the rule for two constants compared and for a constant
written with a sign at the very left of the comparison (4.5 gives one shape
of each).

### C.2.23 W1022 Comparison always evaluates to True

| | |
|---|---|
| **Text** | `Comparison always evaluates to True` |
| **`$WARN` id** | `COMPARISON_TRUE` (`DCC_COMPARISON_TRUE`) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [4.5](04-expressions-operators.md) |

A comparison of an integer operand with a constant that is True for every
value of the operand's host type (4.5).

```pascal
var C: Cardinal;
begin
  if C >= 0 then ;   // W1022 Comparison always evaluates to True
end.
```

### C.2.24 W1023 Comparing signed and unsigned types - widened both operands

| | |
|---|---|
| **Text** | `Comparing signed and unsigned types - widened both operands` |
| **`$WARN` id** | `COMPARING_SIGNED_UNSIGNED` (`DCC_COMPARING_SIGNED_UNSIGNED`) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [4.5](04-expressions-operators.md) |

A comparison whose operands are an unsigned host and an operand that can be
negative in a host no larger (4.5).

```pascal
var I: Integer; C: Cardinal;
begin
  if I > C then ;   // W1023 Comparing signed and unsigned types - widened both operands
end.
```

### C.2.25 W1024 Combining signed and unsigned types - widened both operands

| | |
|---|---|
| **Text** | `Combining signed and unsigned types - widened both operands` |
| **`$WARN` id** | `COMBINING_SIGNED_UNSIGNED` (`DCC_COMBINING_SIGNED_UNSIGNED`) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [4.2.1](04-expressions-operators.md) |

`+ - * div mod` over a 4-byte unsigned host and an operand of 4 bytes or
less that can be negative, and `or` / `xor` over the pairs W1023 names
(4.2.1).

```pascal
var I: Integer; C: Cardinal; L: Int64;
begin
  L := I + C;   // W1024 Combining signed and unsigned types - widened both operands
end.
```

Not determined: the rule for two constants folded (4.2.1 gives `-1 +
4294967295`, which is W1024).

### C.2.26 W1025 Unsupported language feature: '%s'

| | |
|---|---|
| **Text** | `Unsupported language feature: '%s'` |
| **`$WARN` id** | `UNSUPPORTED_CONSTRUCT` (`DCC_UNSUPPORTED_CONSTRUCT`) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [1.3.6](01-program-structure.md) |

A construct the compiler names and does not support. (a) With
UNKNOWN_CUSTOM_ATTRIBUTE switched OFF an unresolved attribute is the WARNING
`W1025 Unsupported language feature: 'custom attribute'` in place of W1074 -
so switching W1074 off does not silence the line. The id governs it:
`-W-UNSUPPORTED_CONSTRUCT` and `-W-` silence it, `-W^UNSUPPORTED_CONSTRUCT`
makes it `E1025` (dcc64 37.0, 2026-11-29). (b) The ERROR `E1025`, which the
id does not govern: under C++ output (`-JPHNE`) `external 'k.dll' index 5` is
`E1025 Unsupported language feature: 'import of DLL symbol by ordinal'`, and
under dcc64 an `asm` statement inside a `begin` block is `E1025 ... 'ASM'`
(6.10).

```pascal
{$WARN UNKNOWN_CUSTOM_ATTRIBUTE OFF}
type
  [Foo]   // W1025 Unsupported language feature: 'custom attribute'
  TA = class end;
```

Not determined: the other feature names dcc reports under C++ output.

### C.2.27 E1026 File not found: '%s'

| | |
|---|---|
| **Text** | `File not found: '%s'` |
| **`$WARN` id** | `FILE_OPEN` (`DCC_FILE_OPEN`) |
| **Default** | an error; the id changes nothing |
| **Class** | codegen/linker/build |
| **Repro** | verified as an error only |
| **Governed by** | [1.3.3](01-program-structure.md), [1.2.1](01-program-structure.md) |

A file named by a directive that is not found. Not reproduced as a warning:
`{$R nofile.res}` and `{$L nofile.obj}` are `E1026`, `{$I nofile.inc}` is
`F1026`; the id changes none of them.

```pascal
{$R nofile.res}   // E1026 File not found: 'nofile.res'
```

### C.2.28 F1027 Unit not found: '%s' or binary equivalents (%s)

| | |
|---|---|
| **Text** | `Unit not found: '%s' or binary equivalents (%s)` |
| **`$WARN` id** | `FILE_OPEN_UNITSRC` (`DCC_FILE_OPEN_UNITSRC`) |
| **Default** | an error; the id changes nothing |
| **Class** | codegen/linker/build |
| **Repro** | verified as an error only |
| **Governed by** | [1.1.2](01-program-structure.md), [1.2.2](01-program-structure.md) |

The id FILE_OPEN_UNITSRC has no warning text: number 1027 is the fatal
`F1027`, raised when the System unit is not found - `F1027 Unit not found:
'System' or binary equivalents (.dcu)` at the module's first line, for a
compile with no library path (`--no-config`). `-W-FILE_OPEN_UNITSRC` and
`-W-` leave it standing (dcc64 37.0, 2026-11-29). A missing unit of a
`uses` clause is `F2613` (1.2.2).

### C.2.29 W1028 Bad global symbol definition: '%s' in object file '%s'

| | |
|---|---|
| **Text** | `Bad global symbol definition: '%s' in object file '%s'` |
| **`$WARN` id** | `BAD_GLOBAL_SYMBOL` (`DCC_BAD_GLOBAL_SYMBOL`) |
| **Default** | on per the MSBuild option table |
| **Class** | codegen/linker/build |
| **Repro** | not reproduced |
| **Governed by** | [6.7.1](06-routines.md) |

An object file linked with `{$L}` defines a global symbol badly. Linker-side.

### C.2.30 W1029 Duplicate %s '%s' with identical parameters will be inaccessible from ...

| | |
|---|---|
| **Text** | `Duplicate %s '%s' with identical parameters will be inaccessible from C++` |
| **Slots** | `constructor` or `destructor`; the type and the member |
| **`$WARN` id** | `DUPLICATE_CTOR_DTOR` (`DCC_DUPLICATE_CTOR_DTOR`) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Reported at** | the line after the file's last, when the unit is complete |
| **Governed by** | [11.3.1](11-classes.md) |

Two constructors of one class or record with identical parameter lists under
different names, or a second destructor, in a type of a unit's interface
section - reported by dcc64 with or without C++ output, by the other
compilers under C++ output (a `-J` switch other than `-JL`) and for the
units of a package (11.3.1).

```pascal
unit U;
interface
type
  TA = class
    constructor Create(A: Integer);
    constructor CreateB(A: Integer);   // W1029 Duplicate constructor 'TA.CreateB' with identical parameters will be inaccessible from C++
  end;
```

### C.2.31 E1030 Invalid compiler directive: '%s'

| | |
|---|---|
| **Text** | `Invalid compiler directive: '%s'` |
| **`$WARN` id** | `INVALID_DIRECTIVE` (`DCC_INVALID_DIRECTIVE`) |
| **Default** | an error; the id changes nothing |
| **Class** | source |
| **Repro** | verified as an error only |
| **Governed by** | [1.3.6](01-program-structure.md), [1.3.2](01-program-structure.md), [1.3.3](01-program-structure.md) |

An unknown directive name, an invalid directive argument, an unknown `{$WARN}`
identifier, a hint directive in a wrong position. An ERROR (`E1030`) in each
of these shapes; the id INVALID_DIRECTIVE is accepted by `{$WARN}` and changes
nothing. An unknown identifier after `-W` on the command line is the fatal
`F1030` (1.3.6).

```pascal
{$FOOBAR}   // E1030 Invalid compiler directive: 'FOOBAR'
```

The chapters cite E1030 at each directive; see the index in C.5.

### C.2.32 W1031 Package '%s' will not be written to disk because -J option is enabled

| | |
|---|---|
| **Text** | `Package '%s' will not be written to disk because -J option is enabled` |
| **`$WARN` id** | `PACKAGE_NO_LINK` (`DCC_PACKAGE_NO_LINK`) |
| **Default** | on per the MSBuild option table |
| **Class** | codegen/linker/build |
| **Repro** | not reproduced |
| **Governed by** | [1.1.3](01-program-structure.md) |

A package compiled with `-J`. Not reproduced: `dcc64 -JPHNE pk.dpk` is
silent.

### C.2.33 W1032 Exported package threadvar '%s.%s' cannot be used outside of this pack...

| | |
|---|---|
| **Text** | `Exported package threadvar '%s.%s' cannot be used outside of this package` |
| **Slots** | the unit and the variable |
| **`$WARN` id** | `PACKAGED_THREADVAR` (`DCC_PACKAGED_THREADVAR`) |
| **Default** | on |
| **Class** | codegen/linker/build |
| **Repro** | verified |
| **Reported at** | the end of the package source |
| **Governed by** | [3.1.5](03-variables-constants.md), [1.1.3](01-program-structure.md) |

A `threadvar` declared in the interface of a unit contained in a package.

```pascal
unit u;
interface
threadvar T: Integer;   // in package pk: W1032 Exported package threadvar 'u.T' cannot be used outside of this package
```

### C.2.34 W1033 Unit '%s' implicitly imported into package '%s'

| | |
|---|---|
| **Text** | `Unit '%s' implicitly imported into package '%s'` |
| **Slots** | the unit; the package |
| **`$WARN` id** | `IMPLICIT_IMPORT` (`DCC_IMPLICIT_IMPORT`) |
| **Default** | on |
| **Class** | codegen/linker/build |
| **Repro** | verified |
| **Governed by** | [1.1.3](01-program-structure.md) |

A unit used by a unit of a package that neither the `contains` clause nor a
required package provides. Decidable from the package source and the uses
closure.

```pascal
package pk;
contains u;   // u uses v: W1033 Unit 'v' implicitly imported into package 'pk'
end.
```

### C.2.35 W1034 $HPPEMIT '%s' ignored

| | |
|---|---|
| **Text** | `$HPPEMIT '%s' ignored` |
| **`$WARN` id** | `HPPEMIT_IGNORED` (`DCC_HPPEMIT_IGNORED`) |
| **Default** | on per the MSBuild option table |
| **Class** | codegen/linker/build |
| **Repro** | not reproduced |
| **Governed by** | [1.3.1](01-program-structure.md) |

`{$HPPEMIT}` where it cannot be honoured. Not reproduced: tried in programs,
libraries, implementation sections and routine bodies, with and without
`-JPHNE`.

### C.2.36 W1035 Return value of function '%s' might be undefined

| | |
|---|---|
| **Text** | `Return value of function '%s' might be undefined` |
| **Slots** | the function |
| **`$WARN` id** | `NO_RETVAL` (`DCC_NO_RETVAL`) |
| **Default** | on |
| **Class** | flow |
| **Repro** | verified |
| **Reported at** | the first place Result is found unassigned: an `Exit`, a read, or the token after the function's closing `end` |
| **Governed by** | [5.8.5](05-statements.md), [5.8.1](05-statements.md), [5.8.2](05-statements.md), [6.8](06-routines.md) |

A function with a way to an exit - its end, an `Exit` with no value - on
which `Result` (or the function name) is not assigned, or that reads
`Result` before assigning it (5.8.5).

```pascal
function G(B: Boolean): Integer;
begin
  if B then Result := 1;
end;   // W1035 Return value of function 'G' might be undefined
```

### C.2.37 W1036 Variable '%s' might not have been initialized

| | |
|---|---|
| **Text** | `Variable '%s' might not have been initialized` |
| **Slots** | the variable |
| **`$WARN` id** | `USE_BEFORE_DEF` (`DCC_USE_BEFORE_DEF`) |
| **Default** | on |
| **Class** | flow |
| **Repro** | verified |
| **Reported at** | the line the first such reading statement begins on - a `case` at its selector, `Exit(V)` at the argument; the routine's `end` line in the cases of 5.8.2 |
| **Governed by** | [5.8.4](05-statements.md), [5.8.1](05-statements.md), [5.8.2](05-statements.md), [5.8.3](05-statements.md) |

A read of a variable on a way where it has not been assigned, one row per
variable (5.8.4; the variables judged are 5.8.1's).

```pascal
procedure Q;
var I, J: Integer;
begin
  J := I;   // W1036 Variable 'I' might not have been initialized
end;
```

### C.2.38 W1037 FOR-Loop variable '%s' may be undefined after loop

| | |
|---|---|
| **Text** | `FOR-Loop variable '%s' may be undefined after loop` |
| **Slots** | the variable |
| **`$WARN` id** | `FOR_LOOP_VAR_UNDEF` (`DCC_FOR_LOOP_VAR_UNDEF`) |
| **Default** | on |
| **Class** | flow |
| **Repro** | verified |
| **Reported at** | the line the first such reading statement begins on |
| **Governed by** | [5.8.6](05-statements.md), [5.5.1](05-statements.md) |

A read of a `for` control variable after its loop, with no assignment in
between and no `Break` in the loop's body (5.8.6).

```pascal
for I := 1 to 3 do ;
Writeln(I);   // W1037 FOR-Loop variable 'I' may be undefined after loop
```

### C.2.39 E1038 Unit identifier '%s' does not match file name

| | |
|---|---|
| **Text** | `Unit identifier '%s' does not match file name` |
| **`$WARN` id** | `UNIT_NAME_MISMATCH` (`DCC_UNIT_NAME_MISMATCH`) |
| **Default** | an error; the id changes nothing |
| **Class** | source |
| **Repro** | verified as an error only |
| **Governed by** | [1.1.2](01-program-structure.md) |

A file whose unit identifier differs from the file's name: the error
`E1038`, which the id UNIT_NAME_MISMATCH does not govern (1.1.2). A case
difference between the name and the file is silent. A file that agrees with
its own name and not with the name of the `uses ... in` clause naming it is
`F2085` (1.2.1).

```pascal
unit other;   // in u.pas: E1038 Unit identifier 'other' does not match file name
```

### C.2.40 W1039 No configuration files found

| | |
|---|---|
| **Text** | `No configuration files found` |
| **`$WARN` id** | `NO_CFG_FILE_FOUND` (`DCC_NO_CFG_FILE_FOUND`) |
| **Default** | on per the MSBuild option table |
| **Class** | codegen/linker/build |
| **Repro** | not reproduced |
| **Governed by** | [1.3.1](01-program-structure.md) |

No configuration file found. Not reproduced: `--no-config` only loses the
library path.

### C.2.41 W1040 Implicit use of Variants unit

| | |
|---|---|
| **Text** | `Implicit use of Variants unit` |
| **`$WARN` id** | `IMPLICIT_VARIANTS` (`DCC_IMPLICIT_VARIANTS`) |
| **Default** | on per the MSBuild option table |
| **Class** | obsolete |
| **Repro** | not reproduced |
| **Governed by** | [2.6.1](02-fundamental-types.md) |

Not emitted by dcc 37.0: Variant operations compile silently without
`Variants` in the uses clause.

### C.2.42 W1041 Error converting Unicode char to locale charset. String truncated. Is ...

| | |
|---|---|
| **Text** | `Error converting Unicode char to locale charset. String truncated. Is your LANG environment variable set correctly?` |
| **`$WARN` id** | `UNICODE_TO_LOCALE` (`DCC_UNICODE_TO_LOCALE`) |
| **Default** | on per the MSBuild option table |
| **Class** | obsolete |
| **Repro** | not reproduced |
| **Governed by** | [B.1](B-lexical-grammar.md) |

A POSIX-host conversion failure of the compiler itself. Not applicable to the
Windows-hosted compilers.

### C.2.43 W1042 Error converting locale string '%s' to Unicode. String truncated. Is y...

| | |
|---|---|
| **Text** | `Error converting locale string '%s' to Unicode. String truncated. Is your LANG environment variable set correctly?` |
| **`$WARN` id** | `LOCALE_TO_UNICODE` (`DCC_LOCALE_TO_UNICODE`) |
| **Default** | on per the MSBuild option table |
| **Class** | obsolete |
| **Repro** | not reproduced |
| **Governed by** | [B.1](B-lexical-grammar.md) |

As 1041, the opposite direction.

### C.2.44 W1043 Imagebase $%X is not a multiple of 64k. Rounding down to $%X

| | |
|---|---|
| **Text** | `Imagebase $%X is not a multiple of 64k.  Rounding down to $%X` |
| **`$WARN` id** | `IMAGEBASE_MULTIPLE` (`DCC_IMAGEBASE_MULTIPLE`) |
| **Default** | on per the MSBuild option table |
| **Class** | codegen/linker/build |
| **Repro** | not reproduced |
| **Governed by** | [1.3.1](01-program-structure.md) |

An image base that is not a multiple of 64K. Not reproduced: `{$IMAGEBASE
$00401234}` and `-K00401234` are silent on dcc32 and dcc64.

### C.2.45 W1044 Suspicious typecast of %s to %s

| | |
|---|---|
| **Text** | `Suspicious typecast of %s to %s` |
| **Slots** | the source type and the cast's type as written, unquoted (`PWideChar` for `PChar`) |
| **`$WARN` id** | `SUSPICIOUS_TYPECAST` (`DCC_SUSPICIOUS_TYPECAST`) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [7.3.2](07-strings.md), [4.10](04-expressions-operators.md) |

A cast of a string to the pointer type of the other character width (4.10).

```pascal
var S: string; X: PAnsiChar;
begin
  X := PAnsiChar(S);   // W1044 Suspicious typecast of string to PAnsiChar
end.
```

### C.2.46 W1045 Property declaration references ancestor private '%s.%s'

| | |
|---|---|
| **Text** | `Property declaration references ancestor private '%s.%s'` |
| **`$WARN` id** | `PRIVATE_PROPACCESSOR` (`DCC_PRIVATE_PROPACCESSOR`) |
| **Default** | on per the MSBuild option table |
| **Class** | obsolete |
| **Repro** | not reproduced |
| **Governed by** | [13.1.1](13-properties-events.md), [11.2.1](11-classes.md) |

Not emitted by dcc 37.0: a property naming an ancestor's private member from
another unit, or a strict private one, is `E2168`.

### C.2.47 W1046 Unsafe type '%s%s%s'

| | |
|---|---|
| **Text** | `Unsafe type '%s%s%s'` |
| **`$WARN` id** | `UNSAFE_TYPE` (`DCC_UNSAFE_TYPE`) |
| **Default** | off |
| **Class** | source |
| **Repro** | verified |
| **Reported at** | the `case` |
| **Governed by** | [9.1.3](09-records.md) |

A declaration of a type the .NET compiler called unsafe. Reported: a variant
record (`Unsafe type 'TR'`). Pointer types, `PChar`, `file of`, `Real48` and
old-style objects are silent.

```pascal
{$WARN UNSAFE_TYPE ON}
type
  TR = record   // W1046 Unsafe type 'TR'
    case Integer of
      0: (A: Integer);
      1: (B: Single);
  end;
```

Every record with a variant part: the name is the type's, ``TG`1`` for a
generic one, `<anonymous record>` for one written in place. At the `case`
(9.1.3). Not determined: whether any other type is reported.

### C.2.48 W1047 Unsafe code '%s'

| | |
|---|---|
| **Text** | `Unsafe code '%s'` |
| **Slots** | the construct's name, from the list below |
| **`$WARN` id** | `UNSAFE_CODE` (`DCC_UNSAFE_CODE`) |
| **Default** | off |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | the item itself; the constructs are those of [4.8](04-expressions-operators.md), [10.1.3](10-pointers-files.md), [6.10](06-routines.md) |

A use of a construct from a fixed list, named in the slot. The rule is this
item's (dcc64 and dcc32 37.0, 2026-11-29 and 2026-11-30):

```pascal
{$WARN UNSAFE_CODE ON}
P := @I;   // W1047 Unsafe code '@ operator'
```

| Slot | Reported for | At | Silent |
|---|---|---|---|
| `absolute` | an `absolute` variable | that word | |
| `ASM` | an `asm` body; an `asm` statement inside a `begin` block on dcc32 - dcc64 refuses the statement itself (`E1025 Unsupported language feature: 'ASM'`) | the `asm` | |
| `@ operator` | `@` of every operand that is not a routine's name - a variable, a field, `Self`, an element, a dereference -, in a typed constant's or an initialized variable's value too (`const P: Pointer = @G;`); `@@V` of a procedural variable, one row | the token after the operand | `@Proc`, `@TC.Method` and `@V` of a variable of a procedural type, also inside `Assigned(@V)` and `@V = nil` |
| `^ operator` | a dereference wherever `^` is written, under `SizeOf` and as a `with` target too | the token after the `^` | an implicit dereference (`P.A`, `PR.A`, `PC[1]`) |
| `Addr` | whatever its operand (`Addr(Proc)` too) | the token after the name | |
| `Ptr`, `GetMem`, `ReallocMem`, `FreeMem`, `BlockRead`, `BlockWrite` | a call | the token after the name | |
| `String index to var param` | an element `S[I]` of a LONG string (`string`, `AnsiString`, `UnicodeString`, `WideString`, `RawByteString`, `UTF8String`; a field of such a type too: `R.S[1]`, `C.FS[1]`) that is assigned (`S[1] := 'a'`); passed for a `var`, an `out`, an untyped `var` or an untyped `const` parameter, `Inc(S[1])`, `FillChar(S[1], ..)` and `Move(S[1], ..)` included; or the operand of `@` or `Addr` - `PC := @S[1]` is the `@` row and this one, `Addr(S[1])` the `Addr` row and this one | an assignment: the token after the `:=`, under the state there (`S[1] {OFF} := {ON} 'a'` warns, `S[1] := {OFF} 'a' {ON};` does not); an argument: the token after it | the element read (`Ch := S[1]`, `Integer(S[1])`), passed by value or for a typed `const` parameter, `Read(S[1])`; a ShortString's element; a `PChar`'s (`@PC[1]` is the `@` alone) |

Silent beside these: `Inc` / `Dec` of a pointer, pointer arithmetic and
`P[I]`, a pointer cast (`PChar(S)`), `Move` and `FillChar` of a plain
variable, `New`, `Dispose`, an argument for an untyped parameter, a variant
record's field.

*Every use is one row.* `I := P^ + P^;` is two rows of one line and one
text, `P^ := Q^ + 1` two, `X := @R^.A` one for the `^` and one for the `@`,
`PP^^` two; a statement spread over lines reports each use on its own line
(the `^` of `I := P^ +` and of the `P^;` below it). Nothing is counted once
per statement or per variable. The state is read where the row stands, use
by use: `@RP^ {OFF} . {ON} A;` silences the `^` and keeps the `@`.

### C.2.49 W1048 Unsafe typecast of '%s' to '%s'

| | |
|---|---|
| **Text** | `Unsafe typecast of '%s' to '%s'` |
| **Slots** | the source's type; the cast's type |
| **`$WARN` id** | `UNSAFE_CAST` (`DCC_UNSAFE_CAST`) |
| **Default** | off |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [4.10](04-expressions-operators.md) |

A hard cast between a class INSTANCE and a pointer, a class reference or a
whole number of a pointer's size (`NativeInt(O)`, `TObject(P)`,
`Pointer(O)`, `TClass(O)`), and a cast to an unrelated class; a cast along
one line of descent is silent. A type of another unit is named with its
unit, which no other cast warning does. 4.10 states the rule, the naming
and the cases with no cast written.

```pascal
{$WARN UNSAFE_CAST ON}
P := Pointer(O);   // W1048 Unsafe typecast of 'TObject' to 'Pointer'
P := Pointer(SL);  // W1048 Unsafe typecast of 'System.Classes.TStrings' to 'Pointer'
```

### C.2.50 W1049 value '%s' for option %s was truncated

| | |
|---|---|
| **Text** | `value '%s' for option %s was truncated` |
| **`$WARN` id** | `OPTION_TRUNCATED` (`DCC_OPTION_TRUNCATED`) |
| **Default** | on per the MSBuild option table |
| **Class** | codegen/linker/build |
| **Repro** | not reproduced |
| **Governed by** | [1.3.1](01-program-structure.md) |

A directive or option value that is truncated. Not reproduced: tried with
stack sizes, PE versions and flags, a long description.

### C.2.51 W1050 WideChar reduced to byte char in set expressions. Consider using 'Char...

| | |
|---|---|
| **Text** | `WideChar reduced to byte char in set expressions.  Consider using 'CharInSet' function in 'SysUtils' unit.` |
| **`$WARN` id** | `WIDECHAR_REDUCED` (`DCC_WIDECHAR_REDUCED`) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [2.4.1](02-fundamental-types.md) |

A set type whose base is `Char` / `WideChar` or a subrange of it, and an
`in` whose left operand is a WideChar value (2.4.1).

```pascal
var C: Char;
begin
  if C in ['a'..'z'] then ;   // W1050 WideChar reduced to byte char in set expressions.  Consider using 'CharInSet' function in 'SysUtils' unit.
end.
```

### C.2.52 W1051 Duplicate symbol names in namespace. Using '%s.%s' found in %s. Ignori...

| | |
|---|---|
| **Text** | `Duplicate symbol names in namespace.  Using '%s.%s' found in %s.  Ignoring duplicate in %s` |
| **`$WARN` id** | `DUPLICATES_IGNORED` (`DCC_DUPLICATES_IGNORED`) |
| **Default** | on per the MSBuild option table |
| **Class** | obsolete |
| **Repro** | not reproduced |
| **Governed by** | [1.2.2](01-program-structure.md) |

.NET compiler only.

### C.2.53 W1052 Can't find System.Runtime.CompilerServices.RunClassConstructor. Unit i...

| | |
|---|---|
| **Text** | `Can't find System.Runtime.CompilerServices.RunClassConstructor.  Unit initialization order will not follow uses clause order` |
| **`$WARN` id** | `UNIT_INIT_SEQ` (`DCC_UNIT_INIT_SEQ`) |
| **Default** | on per the MSBuild option table |
| **Class** | obsolete |
| **Repro** | not reproduced |
| **Governed by** | [1.2.4](01-program-structure.md) |

.NET compiler only.

### C.2.54 W1053 Local PInvoke code has not been made because external routine '%s' in ...

| | |
|---|---|
| **Text** | `Local PInvoke code has not been made because external routine '%s' in package '%s' is defined using package local types in its custom attributes` |
| **`$WARN` id** | `LOCAL_PINVOKE` (`DCC_LOCAL_PINVOKE`) |
| **Default** | on per the MSBuild option table |
| **Class** | obsolete |
| **Repro** | not reproduced |
| **Governed by** | [6.7.1](06-routines.md) |

.NET compiler only.

### C.2.55 W1054 %s

| | |
|---|---|
| **Text** | `%s` |
| **Slots** | the directive's text |
| **`$WARN` id** | `MESSAGE_DIRECTIVE` (`DCC_MESSAGE_DIRECTIVE`) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Reported at** | the directive |
| **Governed by** | [1.3.6](01-program-structure.md) |

The text of `{$MESSAGE}` (1.3.6). The number is 1054 for every kind of the
directive and the letter follows the kind - `H1054` is the one hint with a
1xxx number and an identifier. The text ends with the directive's line
(`E2052` beside it when the literal is not closed there), the `FATAL` kind
ends the compile, and none is read behind the final `end.` (1.1.1).

```pascal
{$MESSAGE WARN 'a warning'}   // W1054 a warning
{$MESSAGE 'plain'}            // H1054 plain
```

### C.2.56 W1055 PUBLISHED caused RTTI ($M+) to be added to type '%s'

| | |
|---|---|
| **Text** | `PUBLISHED caused RTTI ($M+) to be added to type '%s'` |
| **Slots** | the class, a generic by its arity |
| **`$WARN` id** | `TYPEINFO_IMPLICITLY_ADDED` (`DCC_TYPEINFO_IMPLICITLY_ADDED`) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Reported at** | the first `published` of the class |
| **Governed by** | [13.2.1](13-properties-events.md), [19.1.1](19-rtti-attributes.md) |

A class with a `published` section whose `{$M}` flag is off and whose
ancestors have no RTTI either, once per class (13.2.1).

```pascal
type
  TA = class
  published          // W1055 PUBLISHED caused RTTI ($M+) to be added to type 'TA'
    procedure M;
  end;
```

### C.2.57 W1056 %s%s%s

| | |
|---|---|
| **Text** | `%s%s%s` |
| **`$WARN` id** | `RLINK_WARNING` (no MSBuild property) |
| **Default** | on per the MSBuild option table |
| **Class** | codegen/linker/build |
| **Repro** | not reproduced |
| **Governed by** | [1.3.1](01-program-structure.md) |

The id RLINK_WARNING and the format `%s%s%s` exist, but the resource linker's
complaint about a duplicate resource is printed as a HINT numbered
2161: `H2161 Warning: Duplicate resource:  Type 10 (RCDATA), ID FOO; ...`.
`-W-RLINK_WARNING` does not remove it; `-H-` does.

See H2161 (C.4.3).

### C.2.58 W1057 Implicit string cast from '%s' to '%s'

| | |
|---|---|
| **Text** | `Implicit string cast from '%s' to '%s'` |
| **Slots** | the source's and the target's type, as 7.3.2 names them |
| **`$WARN` id** | `IMPLICIT_STRING_CAST` (`DCC_IMPLICIT_STRING_CAST`) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Reported at** | for an operand of `+` or of a comparison, the token after the RIGHT operand, for both operands |
| **Governed by** | [7.3.2](07-strings.md), [4.7](04-expressions-operators.md), [4.2.1](04-expressions-operators.md), [4.11.5](04-expressions-operators.md), [2.6.5](02-fundamental-types.md) |

An implicit conversion of a 1-byte string value - an `AnsiString` of any
code page, a short string, `AnsiChar` data - to a UTF-16 string type
(7.3.2; the operands of `+` and of a comparison 4.7).

```pascal
var A: AnsiString; S: string;
begin
  S := A;   // W1057 Implicit string cast from 'AnsiString' to 'string'
end.
```

Not determined: the intrinsics other than those 7.3.2 lists (`Insert`,
`Str`, `Val`, `Concat`).

### C.2.59 W1058 Implicit string cast with potential data loss from '%s' to '%s'

| | |
|---|---|
| **Text** | `Implicit string cast with potential data loss from '%s' to '%s'` |
| **Slots** | the source's and the target's type, as 7.3.2 names them |
| **`$WARN` id** | `IMPLICIT_STRING_CAST_LOSS` (`DCC_IMPLICIT_STRING_CAST_LOSS`) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Reported at** | as W1057 |
| **Governed by** | [7.3.2](07-strings.md), [4.7](04-expressions-operators.md), [4.2.1](04-expressions-operators.md), [2.6.5](02-fundamental-types.md) |

An implicit conversion of a UTF-16 string value to a 1-byte string type,
which can lose data (7.3.2).

```pascal
var A: AnsiString; S: string;
begin
  A := S;   // W1058 Implicit string cast with potential data loss from 'string' to 'AnsiString'
end.
```

### C.2.60 W1059 Explicit string cast from '%s' to '%s'

| | |
|---|---|
| **Text** | `Explicit string cast from '%s' to '%s'` |
| **Slots** | the source's type; the cast's type |
| **`$WARN` id** | `EXPLICIT_STRING_CAST` (`DCC_EXPLICIT_STRING_CAST`) |
| **Default** | off |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [4.10](04-expressions-operators.md) |

An explicit cast of a 1-byte string to a UTF-16 string type (4.10).

```pascal
{$WARN EXPLICIT_STRING_CAST ON}
S := string(A);   // W1059 Explicit string cast from 'AnsiString' to 'string'
```

### C.2.61 W1060 Explicit string cast with potential data loss from '%s' to '%s'

| | |
|---|---|
| **Text** | `Explicit string cast with potential data loss from '%s' to '%s'` |
| **Slots** | the source's type; the cast's type |
| **`$WARN` id** | `EXPLICIT_STRING_CAST_LOSS` (`DCC_EXPLICIT_STRING_CAST_LOSS`) |
| **Default** | off |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [4.10](04-expressions-operators.md) |

An explicit cast of a UTF-16 string to a 1-byte string type (4.10).

```pascal
{$WARN EXPLICIT_STRING_CAST_LOSS ON}
A := AnsiString(S);   // W1060 Explicit string cast with potential data loss from 'string' to 'AnsiString'
```

### C.2.62 W1061 Narrowing given WideChar constant (#$%04X) to AnsiChar lost informatio...

| | |
|---|---|
| **Text** | `Narrowing given WideChar constant (#$%04X) to AnsiChar lost information` |
| **Slots** | the character's four hex digits |
| **`$WARN` id** | `CVT_WCHAR_TO_ACHAR` (`DCC_CVT_WCHAR_TO_ACHAR`) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [2.2.3](02-fundamental-types.md), [7.3.2](07-strings.md) |

A character constant the compiler's code page does not hold as one byte,
where an `AnsiChar` is expected - a cast `AnsiChar(#$0100)` too, at the
token after its `)` (2.2.3, 7.3.2).

```pascal
var C: AnsiChar;
begin
  C := #$4E2D;   // W1061 Narrowing given WideChar constant (#$4E2D) to AnsiChar lost information
end.
```

### C.2.63 W1062 Narrowing given wide string constant lost information

| | |
|---|---|
| **Text** | `Narrowing given wide string constant lost information` |
| **`$WARN` id** | `CVT_NARROWING_STRING_LOST` (`DCC_CVT_NARROWING_STRING_LOST`) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [7.3.2](07-strings.md) |

A string constant with characters the target's code page lacks, where a
1-byte string is expected - beside W1058 for a long string, alone elsewhere
(7.3.2, 4.7).

```pascal
var A: AnsiString;
begin
  A := #$4E2D#$4E2E;   // W1058 and W1062 Narrowing given wide string constant lost information
end.
```

### C.2.64 W1063 Widening given AnsiChar constant (#$%02X) to WideChar lost information

| | |
|---|---|
| **Text** | `Widening given AnsiChar constant (#$%02X) to WideChar lost information` |
| **Slots** | the byte's two hex digits |
| **`$WARN` id** | `CVT_ACHAR_TO_WCHAR` (`DCC_CVT_ACHAR_TO_WCHAR`) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [2.2.3](02-fundamental-types.md), [7.3.2](07-strings.md) |

An `AnsiChar` constant - a literal or a cast, not one read through its
name - that is no character of a multi-byte compiler code page
(`--codepage:932`, `65001`), widened to a `WideChar`: assigned, passed,
a `case` label, an operand of a comparison (`W = #$81`); never under a
single-byte code page (2.2.3, 7.3.2).

```pascal
var W: WideChar;
begin
  W := AnsiChar(#$81);   // --codepage:932: W1063 Widening given AnsiChar constant (#$81) to WideChar lost information
end.
```

### C.2.65 W1064 Widening given AnsiString constant lost information

| | |
|---|---|
| **Text** | `Widening given AnsiString constant lost information` |
| **`$WARN` id** | `CVT_WIDENING_STRING_LOST` (`DCC_WIDENING_STRING_LOST`) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [7.3.2](07-strings.md) |

The string form of W1063: a 1-byte constant that is no text of a multi-byte
compiler code page - a literal (`#$9F#$9F` under 950), a cast
(`AnsiString(#$81'x')` under UTF-8) - for a static array of `Char`; a
`+` of it with a constant that is not 1-byte is a wide string and silent;
never under a single-byte code page (7.3.2).

### C.2.66 W1065 Typecast of %s to %s is non-portable; code may run differently on 32bi...

| | |
|---|---|
| **Text** | `Typecast of %s to %s is non-portable; code may run differently on 32bit and 64bit platforms` |
| **`$WARN` id** | `NON_PORTABLE_TYPECAST` (no MSBuild property) |
| **Default** | on per the MSBuild option table |
| **Class** | obsolete |
| **Repro** | not reproduced |
| **Governed by** | [4.10](04-expressions-operators.md) |

Not emitted by dcc 37.0 for pointer and integer casts on either
target; W1076 and W1077 report these casts.

### C.2.67 W1066 Lost Extended floating point precision. Reduced to Double

| | |
|---|---|
| **Text** | `Lost Extended floating point precision. Reduced to Double` |
| **`$WARN` id** | `LOST_EXTENDED_PRECISION` (no MSBuild property) |
| **Default** | off |
| **Class** | source |
| **Repro** | verified |
| **Reported at** | the literal |
| **Governed by** | [2.3.1](02-fundamental-types.md) |

On a target where `Extended` is `Double` (Win64): a real literal written
with more precision than Double holds, whatever it is written for - a
constant, typed or true, a value assigned to a `Single` or a `Double`, an
argument, an operand of a comparison (`S := 1.23456`, `I :=
Trunc(2.71828)`, `if D > 1.00001`; dcc64 37.0, 2026-12-20).

```pascal
{$WARN LOST_EXTENDED_PRECISION ON}
const E: Extended = 1.234567890123456789012345;   // dcc64: W1066 Lost Extended floating point precision. Reduced to Double
```

dcc64 alone: dcc32, where Extended has its 80 bits, is silent. Reported for
a typed constant of type `Double` too and for a true constant;
`1.234567890123456789012345` and `1.0E300` warn, `0.1`, `1.5`, `1/3` and an
Integer value do not (dcc64 and dcc32 37.0, 2026-11-29).

*The test* (2.3.1): the literal's value, rounded to an Extended's 64-bit
mantissa, is not a value a Double holds - and the literal is not of the
Currency kind, which the compiler keeps as an exact decimal (3.1.3). One
row for every such literal of the compiled text.

### C.2.68 W1067 Unable to load DLL %s

| | |
|---|---|
| **Text** | `Unable to load DLL %s` |
| **`$WARN` id** | `LNKDFM_NOTFOUND` (no MSBuild property) |
| **Default** | not determined |
| **Class** | codegen/linker/build |
| **Repro** | not reproduced |
| **Governed by** | [1.3.1](01-program-structure.md) |

The id LNKDFM_NOTFOUND with the text `Unable to load DLL %s`. Not reproduced:
a missing `{$R x.dfm}` is E1026.

### C.2.69 W1068 Modifying strings in place may not be supported in the future

| | |
|---|---|
| **Text** | `Modifying strings in place may not be supported in the future` |
| **`$WARN` id** | `IMMUTABLE_STRINGS` (`DCC_IMMUTABLE_STRINGS`) |
| **Default** | off |
| **Class** | source |
| **Repro** | verified |
| **Reported at** | the token after `:=` |
| **Governed by** | [7.2.1](07-strings.md) |

A write to an element of a long string - an assignment through an index, the
element for a `var` parameter, `Inc(S[1])` (7.2.1).

```pascal
{$WARN IMMUTABLE_STRINGS ON}
S[1] := 'c';   // W1068 Modifying strings in place may not be supported in the future
```

### C.2.70 W1069 %s

| | |
|---|---|
| **Text** | `%s` |
| **`$WARN` id** | `MOBILE_DELPHI` (no MSBuild property) |
| **Default** | not determined |
| **Class** | obsolete |
| **Repro** | not reproduced |
| **Governed by** | [1.3.6](01-program-structure.md) |

The id MOBILE_DELPHI with a free-text format; belongs to the retired mobile
(ARC) compilers.

### C.2.71 W1070 Use of untyped pointer can disrupt instance reference counts

| | |
|---|---|
| **Text** | `Use of untyped pointer can disrupt instance reference counts` |
| **`$WARN` id** | `UNSAFE_VOID_POINTER` (no MSBuild property) |
| **Default** | off per the MSBuild option table |
| **Class** | obsolete |
| **Repro** | not reproduced |
| **Governed by** | [20.6.1](20-memory-management.md) |

ARC compilers only (object references cast to untyped pointers). Silent on
dcc64 37.0 with the id on.

### C.2.72 W1071 Implicit integer cast with potential data loss from '%s' to '%s'

| | |
|---|---|
| **Text** | `Implicit integer cast with potential data loss from '%s' to '%s'` |
| **Slots** | the source's and the target's type, as 2.6.3 names them |
| **`$WARN` id** | `IMPLICIT_INTEGER_CAST_LOSS` (`DCC_IMPLICIT_INTEGER_CAST_LOSS`) |
| **Default** | off |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [2.6.3](02-fundamental-types.md), [2.6.5](02-fundamental-types.md) |

A value going to an integer target that does not hold its range, from a host
no larger than the target's; also an enumeration's value for a subrange of
it (2.6.3).

```pascal
{$WARN IMPLICIT_INTEGER_CAST_LOSS ON}
C := I;   // W1071 Implicit integer cast with potential data loss from 'Integer' to 'Cardinal'
```

### C.2.73 W1072 Implicit conversion may lose significant digits from '%s' to '%s'

| | |
|---|---|
| **Text** | `Implicit conversion may lose significant digits from '%s' to '%s'` |
| **Slots** | the source's and the target's type, as 2.6.3 names them |
| **`$WARN` id** | `IMPLICIT_CONVERSION_LOSS` (`DCC_IMPLICIT_CONVERSION_LOSS`) |
| **Default** | off |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [2.6.3](02-fundamental-types.md), [2.6.5](02-fundamental-types.md) |

A value going to an integer target that does not hold its range, from a host
larger than the target's (2.6.3).

```pascal
{$WARN IMPLICIT_CONVERSION_LOSS ON}
B := I;   // W1072 Implicit conversion may lose significant digits from 'Integer' to 'Byte'
```

An operator's value is named by what it computes in: `B := I + 1` reports
`from 'signed 32-bit integer' to 'Byte'`. What is not judged is 2.6.3's.

### C.2.74 W1073 Combining signed type and unsigned 64-bit type - treated as an unsigne...

| | |
|---|---|
| **Text** | `Combining signed type and unsigned 64-bit type - treated as an unsigned type` |
| **`$WARN` id** | `COMBINING_SIGNED_UNSIGNED64` (`DCC_COMBINING_SIGNED_UNSIGNED64`) |
| **Default** | on (off in the MSBuild option table, 1.3.6) |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [4.2.1](04-expressions-operators.md) |

`+ - * div mod` over a `UInt64` and an operand that can be negative or whose
host is Int64 (4.2.1).

```pascal
var L: Int64; U: UInt64;
begin
  U := L + U;   // W1073 Combining signed type and unsigned 64-bit type - treated as an unsigned type
end.
```

### C.2.75 W1074 Unknown custom attribute%s%s%s

| | |
|---|---|
| **Text** | `Unknown custom attribute%s%s%s` |
| **Slots** | `: 'Name'`, or nothing (19.3.7) |
| **`$WARN` id** | `UNKNOWN_CUSTOM_ATTRIBUTE` (`DCC_UNKNOWN_CUSTOM_ATTRIBUTE`) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Reported at** | the attribute |
| **Governed by** | [19.3.7](19-rtti-attributes.md), [19.3.2](19-rtti-attributes.md), [19.3.4](19-rtti-attributes.md), [19.3.6](19-rtti-attributes.md), [14.1.1](14-interfaces.md) |

An attribute whose name resolves to no attribute class; the attribute is
dropped (19.3.7). With the id off the same line is W1025 (C.2.26).

```pascal
type
  [Foo]   // W1074 Unknown custom attribute
  TA = class end;
```

### C.2.76 W1075 Overloading a similar index type by declaring an array property '%s'

| | |
|---|---|
| **Text** | `Overloading a similar index type by declaring an array property '%s'` |
| **`$WARN` id** | `OVERLOADING_ARRAY_PROPERTY` (no MSBuild property) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [13.1.4](13-properties-events.md) |

An array property declared under the name of an INHERITED array property
whose one index is another whole-number type (by size or sign on the
platform): `property Items[Index: Integer]` in a `TList` descendant on
Win64, where `TList.Items` takes a NativeInt. Two such properties declared
in ONE class are silent. 13.1.4 states the rule.

```pascal
type
  TMyList = class(TList)
    function Get(Index: Integer): TObject;
    property Items[Index: Integer]: TObject read Get; default;
  end;   // dcc64: W1075 Overloading a similar index type by declaring an array property 'Items'
```

### C.2.77 W1076 Typecasting between pointer and narrower integer types: from '%s' to '...

| | |
|---|---|
| **Text** | `Typecasting between pointer and narrower integer types: from '%s' to '%s'` |
| **Slots** | the source's type; the cast's type |
| **`$WARN` id** | `POINTER_CAST_NARROWER` (no MSBuild property) |
| **Default** | off |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [4.10](04-expressions-operators.md) |

A cast between a pointer (a class, a class reference, a dynamic array) and
an ordinal NARROWER than a pointer on the target, either direction - on
Win64 `Integer(P)`, `Cardinal(O)`, `Pointer(I)`, `Word(P)`, `Char(P)`; on
Win32 `Word(P)`, `Byte(P)`. A constant is silent. 4.10 states the rule and
the names.

```pascal
{$WARN POINTER_CAST_NARROWER ON}
I := Integer(P);   // dcc64: W1076 Typecasting between pointer and narrower integer types: from 'Pointer' to 'Integer'
```

### C.2.78 W1077 Typecasting between pointer and 32-bit integer types can cause problem...

| | |
|---|---|
| **Text** | `Typecasting between pointer and 32-bit integer types can cause problems on 64-bit target: from '%s' to '%s'` |
| **Slots** | the source's type; the cast's type |
| **`$WARN` id** | `POINTER_CAST_MIGRATION` (no MSBuild property) |
| **Default** | off |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [4.10](04-expressions-operators.md) |

On a 32-bit target only: a cast between a pointer and a 32-bit integer type,
either direction. Silent on Win64, where W1076 covers the shape.

```pascal
{$WARN POINTER_CAST_MIGRATION ON}
I := Integer(P);   // dcc32: W1077 Typecasting between pointer and 32-bit integer types can cause problems on 64-bit target: from 'Pointer' to 'Integer'
```

### C.2.79 W1078 {$POPOPT} with no matching {$PUSHOPT} in %s

| | |
|---|---|
| **Text** | `{$POPOPT} with no matching {$PUSHOPT} in %s` |
| **Slots** | the file |
| **`$WARN` id** | `POPOPT_WITH_NO_MATCHING` (no MSBuild property) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Reported at** | the directive |
| **Governed by** | [1.3.4](01-program-structure.md) |

`{$POPOPT}` with no `{$PUSHOPT}` open since its own file began - in an
include file, one that restores its includer's snapshot is this warning
too, and restores it. 1.3.4 states the rule.

```pascal
{$POPOPT}   // W1078 {$POPOPT} with no matching {$PUSHOPT} in <file>
```

### C.2.80 W1079 Previous {$PUSHOPT} on line %ld not restored

| | |
|---|---|
| **Text** | `Previous {$PUSHOPT} on line %ld not restored` |
| **Slots** | the line of the `{$PUSHOPT}` |
| **`$WARN` id** | `MISSING_POPOPT` (no MSBuild property) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Reported at** | the end of the file |
| **Governed by** | [1.3.4](01-program-structure.md) |

A `{$PUSHOPT}` still open at the end of a file - the unit's or an include
file's own -, one row a file, naming the line of the innermost one. 1.3.4
states the rule.

```pascal
{$PUSHOPT}   // at the end of the file: W1079 Previous {$PUSHOPT} on line 2 not restored
```

---

## C.3 Documentation-comment warnings (1201-1208)

Produced only when XML documentation is generated (`--doc`,
`DCC_OutputXMLDocumentation`), once per symbol and at the end of the module.
The documentation format itself - the tags, and which declaration a `///`
block belongs to - is not specified in this reference; the items give the
texts and the shapes that printed them.

### C.3.1 W1201 XML comment on '%s' has badly formed XML -- 'Whitespace is not allowed...

| | |
|---|---|
| **Text** | `XML comment on '%s' has badly formed XML -- 'Whitespace is not allowed at this location.'` |
| **`$WARN` id** | `XML_WHITESPACE_NOT_ALLOWED` (`DCC_XML_WHITESPACE_NOT_ALLOWED`) |
| **Default** | on per the MSBuild option table |
| **Class** | source |
| **Repro** | not reproduced |
| **Governed by** | [B.2.1](B-lexical-grammar.md) |

Not reproduced: spaces inside a tag were reported as W1205.

### C.3.2 W1202 XML comment on '%s' has badly formed XML -- 'Reference to undefined en...

| | |
|---|---|
| **Text** | `XML comment on '%s' has badly formed XML -- 'Reference to undefined entity '%s'.'` |
| **`$WARN` id** | `XML_UNKNOWN_ENTITY` (`DCC_XML_UNKNOWN_ENTITY`) |
| **Default** | on per the MSBuild option table |
| **Class** | source |
| **Repro** | not reproduced |
| **Governed by** | [B.2.1](B-lexical-grammar.md) |

Not reproduced: `&foo;` in a `///` comment was silent under `--doc`.

### C.3.3 W1203 XML comment on '%s' has badly formed XML -- 'A name was started with a...

| | |
|---|---|
| **Text** | `XML comment on '%s' has badly formed XML -- 'A name was started with an invalid character.'` |
| **`$WARN` id** | `XML_INVALID_NAME_START` (`DCC_XML_INVALID_NAME_START`) |
| **Default** | on per the MSBuild option table |
| **Class** | source |
| **Repro** | not reproduced |
| **Governed by** | [B.2.1](B-lexical-grammar.md) |

Not reproduced: `<1a>` was silent.

### C.3.4 W1204 XML comment on '%s' has badly formed XML -- 'A name contained an inval...

| | |
|---|---|
| **Text** | `XML comment on '%s' has badly formed XML -- 'A name contained an invalid character.'` |
| **`$WARN` id** | `XML_INVALID_NAME` (`DCC_XML_INVALID_NAME`) |
| **Default** | on per the MSBuild option table |
| **Class** | source |
| **Repro** | not reproduced |
| **Governed by** | [B.2.1](B-lexical-grammar.md) |

Not reproduced: `<a$b>` was reported as W1205.

### C.3.5 W1205 XML comment on '%s' has badly formed XML -- 'The character '%c' was ex...

| | |
|---|---|
| **Text** | `XML comment on '%s' has badly formed XML -- 'The character '%c' was expected.'` |
| **Slots** | the symbol; the character expected |
| **`$WARN` id** | `XML_EXPECTED_CHARACTER` (`DCC_XML_EXPECTED_CHARACTER`) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Reported at** | the end of the module, once per symbol |
| **Governed by** | [B.2.1](B-lexical-grammar.md) |

Under `--doc`: a `///` comment that is not well-formed XML where a specific
character was expected.

```pascal
/// <a$b>x</a$b>
procedure Q4;   // --doc: W1205 XML comment on 'Q4' has badly formed XML -- 'The character '>' was expected.'
```

### C.3.6 W1206 XML comment on '%s' has cref attribute '%s' that could not be resolved

| | |
|---|---|
| **Text** | `XML comment on '%s' has cref attribute '%s' that could not be resolved` |
| **Slots** | the symbol; the attribute's value |
| **`$WARN` id** | `XML_CREF_NO_RESOLVE` (`DCC_XML_CREF_NO_RESOLVE`) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Reported at** | the end of the module, once per symbol |
| **Governed by** | [B.2.1](B-lexical-grammar.md) |

Under `--doc`: a `cref` attribute naming nothing that resolves.

```pascal
/// <summary>x <see cref="Nope"/></summary>
procedure Q;   // --doc: W1206 XML comment on 'Q' has cref attribute 'Nope' that could not be resolved
```

### C.3.7 W1207 XML comment on '%s' has a param tag for '%s', but there is no paramete...

| | |
|---|---|
| **Text** | `XML comment on '%s' has a param tag for '%s', but there is no parameter by that name` |
| **Slots** | the symbol; the tag's name |
| **`$WARN` id** | `XML_NO_PARM` (`DCC_XML_NO_PARM`) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Reported at** | the end of the module, once per symbol |
| **Governed by** | [B.2.1](B-lexical-grammar.md), [6.2](06-routines.md) |

Under `--doc`: a `<param name="Z">` tag on a routine with no parameter Z.

```pascal
/// <param name="Z">x</param>
procedure Q(A: Integer);   // --doc: W1207 ... has a param tag for 'Z', but there is no parameter by that name
```

Comes with W1208 for each real parameter.

### C.3.8 W1208 Parameter '%s' has no matching param tag in the XML comment for '%s' (...

| | |
|---|---|
| **Text** | `Parameter '%s' has no matching param tag in the XML comment for '%s' (but other parameters do)` |
| **Slots** | the parameter; the symbol |
| **`$WARN` id** | `XML_NO_MATCHING_PARM` (`DCC_XML_NO_MATCHING_PARM`) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Reported at** | the end of the module, once per symbol |
| **Governed by** | [B.2.1](B-lexical-grammar.md), [6.2](06-routines.md) |

Under `--doc`: a parameter without a `<param>` tag on a routine whose comment
has at least one `<param>` tag.

```pascal
/// <param name="A">x</param>
procedure Q(A, B: Integer);   // --doc: W1208 Parameter 'B' has no matching param tag in the XML comment for 'Q' (but other parameters do)
```

---

## C.4 Hints and the neutral messages of the 2xxx range

The hints (`H`), and the 2xxx texts the table stores with a neutral prefix
(shown as `x`) that were not seen printed. Five more neutral texts are I/O
and file-format failures, not hints or warnings, and have no item: 2041
`Read error on '%s'`, 2042 `Write error on '%s'`, 2043 `Close error on
'%s'`, 2044 `Chmod error on '%s'`, 2141 `Bad file format: '%s'`. Two
are printed as errors: 2085 (`F2085 Unit name mismatch: '%s' '%s'`, C.2.39)
and 2618 (`E2618`, the `Assign` operator's second parameter,
[9.4.1](09-records.md)). 2162 (`%s: %s`) was not seen printed.

### C.4.1 H2077 Value assigned to '%s' never used

| | |
|---|---|
| **Text** | `Value assigned to '%s' never used` |
| **Slots** | the variable |
| **`$WARN` id** | none |
| **Default** | on |
| **Class** | flow |
| **Repro** | verified |
| **Reported at** | the line the store begins on |
| **Governed by** | [5.8.3](05-statements.md), [5.8.1](05-statements.md), [5.8.2](05-statements.md), [3.3.3](03-variables-constants.md) |

A store to a local variable, a value parameter or `Result` whose value no
way reads before the next store or the end of the body, one row per dead
store; `Result` is named by the function (5.8.3).

```pascal
procedure Q;
var I: Integer;
begin
  I := 1;   // H2077 Value assigned to 'I' never used
end;
```

### C.4.2 H2135 FOR or WHILE loop executes zero times - deleted

| | |
|---|---|
| **Text** | `FOR or WHILE loop executes zero times - deleted` |
| **`$WARN` id** | none |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Reported at** | the `for` loop's: its `do`; the `while` loop's: the `while` |
| **Governed by** | [5.5.1](05-statements.md), [5.5.3](05-statements.md), [3.3.3](03-variables-constants.md) |

A `for` loop whose constant bounds give no iteration (`1 to 0`, `5 downto 6`,
any constant expressions of any ordinal type), or a `while` loop whose
condition folds to False. The statement is removed; a variable its body
names is not used there (3.3.3). Two messages under one number: the `for`
loop's is said as the loop is read - at its `do`, in dead code, in a generic
and after an error too (5.5.1); the `while` loop's with the flow analysis -
at the `while`, not in code already removed, not in a generic routine, not
after the unit's first error (5.5.3).

```pascal
for I := 1 to 0 do Writeln;   // H2135 FOR or WHILE loop executes zero times - deleted
```

### C.4.3 H2161 %s

| | |
|---|---|
| **Text** | `%s` |
| **`$WARN` id** | none |
| **Default** | on |
| **Class** | codegen/linker/build |
| **Repro** | verified |
| **Reported at** | no position |
| **Governed by** | [1.3.1](01-program-structure.md) |

A free-text hint. Seen carrying the resource linker's warning for two `{$R}`
files defining the same resource: `H2161 Warning: Duplicate resource:  Type 10
(RCDATA), ID FOO; File ... resource kept; file ... resource discarded.`

### C.4.4 H2164 Variable '%s' is declared but never used in '%s'

| | |
|---|---|
| **Text** | `Variable '%s' is declared but never used in '%s'` |
| **Slots** | the variable; the routine, named as 3.3.3 says |
| **`$WARN` id** | none |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Reported at** | the variable's name; an inline variable's at the token ending its body |
| **Governed by** | [3.3.3](03-variables-constants.md), [1.3.6](01-program-structure.md) |

A variable of a routine, of a unit's implementation section or of a program
that the generated code never names (3.3.3).

```pascal
procedure Q;
var I: Integer;   // H2164 Variable 'I' is declared but never used in 'Q'
    J: Integer;   // H2164 too: SizeOf is answered by the compiler
begin
  Writeln(SizeOf(J));
end;
```

### C.4.5 H2218 Published method '%s' contains an unpublishable type

| | |
|---|---|
| **Text** | `Published method '%s' contains an unpublishable type` |
| **`$WARN` id** | none |
| **Default** | not determined |
| **Class** | source |
| **Repro** | not reproduced |
| **Governed by** | [13.2.1](13-properties-events.md) |

A published method with a parameter or result type RTTI cannot describe. Not
reproduced. Tried, in a program and in a unit's interface section, under
`{$M+}`, `{$METHODINFO ON}`, an explicit `{$RTTI}` and `-JPHNE`:
parameters of Real48, Comp, Extended, a record pointer, `Pointer`,
`PPointer`, `PAnsiChar`, an untyped `var` / `const` / `out`, `array of
const`, an open array, a plain procedural type, a metaclass, a set, an
`object`, `TArray<Integer>`; results of `Pointer`, a static array, a
record; `stdcall`, `cdecl`, `safecall`, `pascal`. A file parameter is
`E2002`, an `object` under C++ output `E1025`.

### C.4.6 H2219 Private symbol '%s' declared but never used

| | |
|---|---|
| **Text** | `Private symbol '%s' declared but never used` |
| **`$WARN` id** | none |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Reported at** | the member's name |
| **Governed by** | [11.2.2](11-classes.md), [1.3.6](01-program-structure.md) |

A field, class variable, method or property of a `private` or `strict
private` section that no name in the unit is bound to (11.2.2).

```pascal
type
  TA = class
  private
    F: Integer;   // H2219 Private symbol 'F' declared but never used
    G: Integer;   // silent: read by P, itself reported
    property P: Integer read G;   // H2219 Private symbol 'P' ...
  end;
```

### C.4.7 H2235 Package '%s' does not use or export '%s.%s'

| | |
|---|---|
| **Text** | `Package '%s' does not use or export '%s.%s'` |
| **`$WARN` id** | none |
| **Default** | not determined |
| **Class** | codegen/linker/build |
| **Repro** | not reproduced |
| **Governed by** | [1.1.3](01-program-structure.md) |

A package that requires a package it uses nothing of. Not reproduced.

### C.4.8 H2243 Expression needs no Initialize/Finalize

| | |
|---|---|
| **Text** | `Expression needs no Initialize/Finalize` |
| **`$WARN` id** | none |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [20.3.4](20-memory-management.md) |

`Initialize` or `Finalize` applied to a value whose type holds nothing
managed and is no pointer (an Integer, a class reference, a procedural type,
a record of plain fields, an untyped `var` parameter). Silent for everything
of a type parameter inside a generic. At the token after the call (20.3.4).

```pascal
var I: Integer;
begin
  Finalize(I);   // H2243 Expression needs no Initialize/Finalize
end.
```

The message table carries this number with the neutral prefix; dcc prints it
as a hint.

### C.4.9 H2244 Pointer expression needs no Initialize/Finalize - need ^ operator?

| | |
|---|---|
| **Text** | `Pointer expression needs no Initialize/Finalize - need ^ operator?` |
| **`$WARN` id** | none |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [20.3.4](20-memory-management.md) |

`Initialize` or `Finalize` applied to a POINTER - typed or not, `PChar`
included (the pointee was probably meant); not to a `^T` of a type parameter
(20.3.4).

```pascal
var P: ^string;
begin
  Finalize(P);   // H2244 Pointer expression needs no Initialize/Finalize - need ^ operator?
end.
```

### C.4.10 H2269 Overriding virtual method '%s.%s' has lower visibility (%s) than base ...

| | |
|---|---|
| **Text** | `Overriding virtual method '%s.%s' has lower visibility (%s) than base class '%s' (%s)` |
| **Slots** | the overriding method; its visibility; the class's direct ancestor; the visibility of the method overridden |
| **`$WARN` id** | none |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Reported at** | the method's name; the token after its binding directives when H2365 is said of the method too |
| **Governed by** | [12.2.1](12-inheritance-polymorphism.md) |

An `override` in a lower visibility level than the method it overrides, in a
class of a unit's interface section (12.2.1).

```pascal
unit U;
interface
type
  TA = class
  public
    procedure M; virtual;
  end;
  TB = class(TA)
  protected
    procedure M; override;   // H2269 Overriding virtual method 'TB.M' has lower visibility (protected) than base class 'TA' (public)
  end;
```

### C.4.11 H2365 Override method %s.%s should match case of ancestor %s.%s

| | |
|---|---|
| **Text** | `Override method %s.%s should match case of ancestor %s.%s` |
| **Slots** | the override as written; the nearest declaring class, with the introducer's spelling |
| **`$WARN` id** | none |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Reported at** | the method's name |
| **Governed by** | [12.2.1](12-inheritance-polymorphism.md) |

An `override` whose name differs in letter case from the method that
introduced the slot (12.2.1).

```pascal
type
  TA = class procedure Foo; virtual; end;
  TB = class(TA)
    procedure foo; override;   // H2365 Override method TB.foo should match case of ancestor TA.Foo
  end;
```

### C.4.12 x2367 Case of property accessor method %s.%s should be %s.%s

| | |
|---|---|
| **Text** | `Case of property accessor method %s.%s should be %s.%s` |
| **`$WARN` id** | none |
| **Default** | not determined |
| **Class** | obsolete |
| **Repro** | not reproduced |
| **Governed by** | [13.1.1](13-properties-events.md) |

Not reproduced: an accessor named in another letter case in a property is
silent (12.2.1).

### C.4.13 H2368 Visibility of property accessor method %s should match property %s.%s

| | |
|---|---|
| **Text** | `Visibility of property accessor method %s should match property %s.%s` |
| **`$WARN` id** | none |
| **Default** | not determined |
| **Class** | obsolete |
| **Repro** | not reproduced |
| **Governed by** | [13.1.1](13-properties-events.md) |

.NET compiler only (CLS rules).

### C.4.14 H2369 Property accessor %s should be %s

| | |
|---|---|
| **Text** | `Property accessor %s should be %s` |
| **`$WARN` id** | none |
| **Default** | not determined |
| **Class** | obsolete |
| **Repro** | not reproduced |
| **Governed by** | [13.1.1](13-properties-events.md) |

As 2368.

### C.4.15 H2384 CLS: overriding virtual method '%s.%s' visibility (%s) must match base...

| | |
|---|---|
| **Text** | `CLS: overriding virtual method '%s.%s' visibility (%s) must match base class '%s' (%s)` |
| **`$WARN` id** | none |
| **Default** | not determined |
| **Class** | obsolete |
| **Repro** | not reproduced |
| **Governed by** | [12.2.1](12-inheritance-polymorphism.md) |

.NET compiler only (CLS).

### C.4.16 x2421 Imported identifier '%s' conflicts with '%s' in '%s'

| | |
|---|---|
| **Text** | `Imported identifier '%s' conflicts with '%s' in '%s'` |
| **`$WARN` id** | none |
| **Default** | not determined |
| **Class** | obsolete |
| **Repro** | not reproduced |
| **Governed by** | [1.2.3](01-program-structure.md) |

Not reproduced: one name exported by two used units is resolved silently
(3.3.2).

### C.4.17 H2440 Inline method visibility is not lower or same visibility of accessed m...

| | |
|---|---|
| **Text** | `Inline method visibility is not lower or same visibility of accessed member '%s.%s'` |
| **`$WARN` id** | none |
| **Default** | not determined |
| **Class** | source |
| **Repro** | not reproduced |
| **Governed by** | [6.4.1](06-routines.md), [11.2.1](11-classes.md) |

Not reproduced: public inline methods reading private and strict private
members, called from another unit, compiled silently.

### C.4.18 H2443 Inline function '%s' has not been expanded because unit '%s' is not sp...

| | |
|---|---|
| **Text** | `Inline function '%s' has not been expanded because unit '%s' is not specified in USES list` |
| **Slots** | the routine; the missing unit |
| **`$WARN` id** | none |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Reported at** | the line of the call's statement - its first line, but for the first statement of a list and the statement a `with` takes (6.4.1) |
| **Governed by** | [6.4.1](06-routines.md) |

A call of an inline routine that is not expanded because its body needs a
unit the calling module does not use (6.4.1).

```pascal
uses u1;        // u1.F is inline and its body calls u2.G
begin
  Writeln(F);   // H2443 Inline function 'F' has not been expanded because unit 'u2' is not specified in USES list
end.
```

One row per call, naming the first missing unit in the order of the body's
text; `--inline:off` and a `{$INLINE OFF}` in effect at the routine's end
silence it (6.4.1).

### C.4.19 H2444 Inline function '%s' has not been expanded because accessed member '%s...

| | |
|---|---|
| **Text** | `Inline function '%s' has not been expanded because accessed member '%s' is inaccessible` |
| **`$WARN` id** | none |
| **Default** | not determined |
| **Class** | source |
| **Repro** | not reproduced |
| **Governed by** | [6.4.1](06-routines.md) |

Not reproduced: see H2440 (C.4.17).

### C.4.20 H2445 Inline function '%s' has not been expanded because its unit '%s' is sp...

| | |
|---|---|
| **Text** | `Inline function '%s' has not been expanded because its unit '%s' is specified in USES statement of IMPLEMENTATION section and current function is inline function or being inline function` |
| **Slots** | the routine; its unit |
| **`$WARN` id** | none |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Reported at** | the line of the calling routine's final `end`; the statement's line for a call under a short-circuit `and` / `or` |
| **Governed by** | [6.4.1](06-routines.md) |

A call, inside an INLINE routine, of an inline routine whose unit is named
only in the implementation `uses` of the calling unit. One row per call, on
the line of the calling routine's final `end`; it comes before H2443, under
the same settings (6.4.1).

```pascal
unit u1;
interface
function H: Integer; inline;
implementation
uses u2;         // u2.G is inline
function H: Integer;
begin
  Result := G;   // H2445 Inline function 'G' has not been expanded because its unit 'u2' is specified in USES statement of IMPLEMENTATION section and current function is inline function or being inline function
end;
```

### C.4.21 H2456 Inline function '%s' has not been expanded because contained unit '%s'...

| | |
|---|---|
| **Text** | `Inline function '%s' has not been expanded because contained unit '%s' uses compiling unit '%s'` |
| **`$WARN` id** | none |
| **Default** | not determined |
| **Class** | source |
| **Repro** | not reproduced |
| **Governed by** | [6.4.1](06-routines.md) |

An inline call across a circular unit reference. Not reproduced: the circular
shapes tried gave H2443.

### C.4.22 H2457 Inline function '%s' has not been expanded because contained unit '%s'...

| | |
|---|---|
| **Text** | `Inline function '%s' has not been expanded because contained unit '%s' uses compiling unit '%s' indirectly` |
| **`$WARN` id** | none |
| **Default** | not determined |
| **Class** | source |
| **Repro** | not reproduced |
| **Governed by** | [6.4.1](06-routines.md) |

As H2456, through an indirect cycle.

### C.4.23 H2472 Only methods of descendant types may access protected member %s (will ...

| | |
|---|---|
| **Text** | `Only methods of descendant types may access protected member %s (will be promoted to error E2362/E2363)` |
| **`$WARN` id** | none |
| **Default** | not determined |
| **Class** | obsolete |
| **Repro** | not reproduced |
| **Governed by** | [11.2.1](11-classes.md) |

A transition hint of an old release; the access is `E2362` in dcc 37.0.

### C.4.24 H2505 'Self' is uninitialized. An inherited constructor must be called befor...

| | |
|---|---|
| **Text** | `'Self' is uninitialized. An inherited constructor must be called before entering a try block` |
| **`$WARN` id** | none |
| **Default** | not determined |
| **Class** | obsolete |
| **Repro** | not reproduced |
| **Governed by** | [11.3.1](11-classes.md) |

.NET compiler only. Silent in dcc 37.0.

### C.4.25 H2509 Identifier '%s' conflicts with type parameters of container type

| | |
|---|---|
| **Text** | `Identifier '%s' conflicts with type parameters of container type` |
| **Slots** | the inner type parameter as written |
| **`$WARN` id** | none |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Reported at** | the inner type parameter |
| **Governed by** | [16.2.1](16-generics.md) |

A type parameter of a generic method or of a nested generic type named like
a type parameter of a generic type around it (16.2.1).

```pascal
type
  TG<T> = class
    procedure M<T>(X: T);   // H2509 Identifier 'T' conflicts with type parameters of container type
  end;
```

### C.4.26 x2566 Field '%s.%s' contains Unicode string data but has odd offset

| | |
|---|---|
| **Text** | `Field '%s.%s' contains Unicode string data but has odd offset` |
| **`$WARN` id** | none |
| **Default** | not determined |
| **Class** | codegen/linker/build |
| **Repro** | not reproduced |
| **Governed by** | [9.1.3](09-records.md) |

Resource and layout checks of string data. Not reproduced: tried with packed
records holding strings and Char arrays at odd offsets.

### C.4.27 x2567 Type '%s' contains Unicode string data but %s

| | |
|---|---|
| **Text** | `Type '%s' contains Unicode string data but %s` |
| **`$WARN` id** | none |
| **Default** | not determined |
| **Class** | codegen/linker/build |
| **Repro** | not reproduced |
| **Governed by** | [9.1.3](09-records.md) |

As 2566.

### C.4.28 H2578 Inline function declared in interface section must not use symbol '%s'...

| | |
|---|---|
| **Text** | `Inline function declared in interface section must not use symbol '%s' declared in unit '%s' because this unit is not specified in USES statement of INTERFACE section` |
| **`$WARN` id** | none |
| **Default** | not determined |
| **Class** | source |
| **Repro** | not reproduced |
| **Governed by** | [6.4.1](06-routines.md) |

An inline routine of an interface section using a symbol of a unit named only
in the implementation `uses`. Not reproduced: the shape gave H2443 at the
caller.

### C.4.29 H2586 Legacy '$IFEND' directive found. Consider changing to '$ENDIF' or enab...

| | |
|---|---|
| **Text** | `Legacy '$IFEND' directive found. Consider changing to '$ENDIF' or enable $LEGACYIFEND` |
| **`$WARN` id** | none |
| **Default** | not determined |
| **Class** | source |
| **Repro** | not reproduced |
| **Governed by** | [1.3.2](01-program-structure.md) |

A `{$IFEND}` closing a `{$IF}`. Not reproduced: `{$IF}...{$IFEND}` is silent
in dcc 37.0 in either `{$LEGACYIFEND}` state.

### C.4.30 H2593 Code has no effect. Compiler generated temporary variable is cleared i...

| | |
|---|---|
| **Text** | `Code has no effect. Compiler generated temporary variable is cleared instead` |
| **`$WARN` id** | none |
| **Default** | not determined |
| **Class** | source |
| **Repro** | not reproduced |
| **Governed by** | [5.1.1](05-statements.md) |

A statement that modifies a compiler temporary. Not reproduced: the candidate
shapes were E2064 or E2197.

### C.4.31 H2596 %s

| | |
|---|---|
| **Text** | `%s` |
| **`$WARN` id** | none |
| **Default** | not determined |
| **Class** | codegen/linker/build |
| **Repro** | not reproduced |
| **Governed by** | [1.3.1](01-program-structure.md) |

A free-text hint (output of an external linker on non-Windows targets).

### C.4.32 H2620 %s%s%s%s%s

| | |
|---|---|
| **Text** | `%s%s%s%s%s` |
| **`$WARN` id** | none |
| **Default** | not determined |
| **Class** | codegen/linker/build |
| **Repro** | not reproduced |
| **Governed by** | [1.3.1](01-program-structure.md) |

A free-text hint of five slots. Not determined: what prints it.

### C.4.33 H2655 Inactive macro start

| | |
|---|---|
| **Text** | `Inactive macro start` |
| **`$WARN` id** | none |
| **Default** | not determined |
| **Class** | source |
| **Repro** | not reproduced |
| **Governed by** | [1.3.2](01-program-structure.md) |

Not reproduced: `{$REGION}` in inactive code was silent.

### C.4.34 H2656 Inactive macro end

| | |
|---|---|
| **Text** | `Inactive macro end` |
| **`$WARN` id** | none |
| **Default** | not determined |
| **Class** | source |
| **Repro** | not reproduced |
| **Governed by** | [1.3.2](01-program-structure.md) |

As 2655.

---

## C.5 Index of the error codes the chapters cite

Each `E`/`F` code and the sections whose text names it, in the order of the
chapters. The rule is in the section; this table only finds it. A bare
chapter number is the chapter's opening grammar section; a code that only an
item of this appendix names is cited by the item. A warning raised to an
error (`E1000`) and the `ERROR` / `FATAL` kinds of `{$MESSAGE}` (`E1054`,
`F1054`) are not error codes and have no row; the numbers of the warning
range that are errors (C.1) have one.

**Which errors of a line are printed.** dcc does not print an error that
stands 10 columns or fewer after the last error it printed on the same
line. That is the rule of 1.3.6 ("A message beside the last one is not
said"), stated there once for every kind of message; a syntax error is
dropped by it like any other. So the errors a section lists for one line
are the ones the compiler RAISES, and which of them it prints follows from
their columns. What is not that rule, and decides what it applies to:

- *When a name's error is raised.* In a statement, where the name is read.
  In a declaration the names are checked after the declaration is read (5,
  "An error ends the construct"), so there a name's error does not hide a
  syntax error the declaration's text puts after it (dcc64 37.0,
  2026-12-17) - except the type a declaration names: a variable's, a
  field's or a parameter's type, a routine's result, a type declaration's
  right side, an array's element type is looked up as it is read. `V1:
  TNone5 5;` is the E2003 of `TNone5` alone, `V2: TNone6            5;`
  adds `E2029 ';' expected but number found`; the same for `F: TNone1 5;`
  in a record, `TA = TNone3 5;`, `array of TNone7 5`, `procedure Q1(X:
  TNone1 5)` and `function Q3: TNone3 5` (dcc64 37.0, 2026-12-20); the
  empty type-argument list `C: TG<>;` is such a case (16.3.1).
- *An enumerated type's value is declared as it is read,* so `type T = (B,
  N)..9;` with a constant `N` above is the `E2004` of `N` alone, while
  `(N)` followed by 13 blanks and `..9` adds `E2029 ';' expected but '..'
  found` (dcc64 37.0, 2026-12-18). That holds for a list closed by its
  `)`: one with an operator inside, as in `type TD = (N - 1)..(N * 2);`,
  dcc reads as an expression, and its `E2029 '=' expected but '*' found`
  at the `*` is printed beside the `E2004` of `N` (dcc64 37.0).
- *An error the parser finds at a construct's end* is raised there: `S :=
  'a' ^M 'b';` raises the `E2017` of the caret and an `E2066` at `M`, one
  column after it and so not printed (dcc64 37.0, 2026-12-18).
- *Where dcc stops.* An `end` where the module's `end.` belongs, with no
  `.` after it: `procedure X; external 'a.dll'; begin end;` reads `begin
  end` as the main block and says `E2029 '.' expected but ';' found`, and
  nothing of the text behind it (a `begin end.` on the next line) is
  reported (dcc64 37.0, 2026-12-18). So is an unterminated conditional
  directive: `program pg; {$IFDEF X` with `begin end.` after it is `E2280`
  alone, nothing for the main block the dead text leaves missing (dcc64
  37.0, 2026-12-18).

| Code | Sections |
|---|---|
| E1012 | [1.3.6](01-program-structure.md), [2.2.5](02-fundamental-types.md), [2.6.2](02-fundamental-types.md), [2.6.5](02-fundamental-types.md), [3.1.3](03-variables-constants.md), [3.2.2](03-variables-constants.md), [4.2.1](04-expressions-operators.md), [4.6](04-expressions-operators.md), [4.10](04-expressions-operators.md), [5](05-statements.md), [5.3.2](05-statements.md), [5.5.1](05-statements.md), [5.5.2](05-statements.md), [6.2.5](06-routines.md), [6.2.6](06-routines.md), [6.3.4](06-routines.md), [6.3.6](06-routines.md), [6.3.7](06-routines.md), [7.1.2](07-strings.md), [7.2.1](07-strings.md), [8.1.1](08-arrays.md), [8.2.2](08-arrays.md), [9.1.3](09-records.md), [9.3.3](09-records.md), [13.1.5](13-properties-events.md), [16.3.3](16-generics.md), [19.3.5](19-rtti-attributes.md), [B.5.1](B-lexical-grammar.md), [B.10](B-lexical-grammar.md) |
| E1019 | [4.14](04-expressions-operators.md), [5.5.1](05-statements.md), [5.5.2](05-statements.md), [17.2.1](17-anonymous-methods.md) |
| E1025 | [6.10](06-routines.md), [9.2.1](09-records.md), [11.6](11-classes.md) |
| E1026 | [1.3.1](01-program-structure.md) |
| F1026 | [1.1.1](01-program-structure.md), [1.3.1](01-program-structure.md), [1.3.3](01-program-structure.md) |
| F1027 | [1.2.2](01-program-structure.md) |
| E1030 | [1.1.1](01-program-structure.md), [1.3.1](01-program-structure.md), [1.3.2](01-program-structure.md), [1.3.3](01-program-structure.md), [1.3.6](01-program-structure.md), [2.5.2](02-fundamental-types.md), [2.5.3](02-fundamental-types.md), [3](03-variables-constants.md), [5](05-statements.md), [6.1.2](06-routines.md), [6.4.1](06-routines.md), [6.5.1](06-routines.md), [6.6.1](06-routines.md), [6.7.1](06-routines.md), [6.8](06-routines.md), [9.1.1](09-records.md), [9.1.2](09-records.md), [9.3.1](09-records.md), [13.1.1](13-properties-events.md), [14.1.1](14-interfaces.md), [14.4.1](14-interfaces.md), [16.2.1](16-generics.md), [17.2.1](17-anonymous-methods.md), [19](19-rtti-attributes.md), [B.2.2](B-lexical-grammar.md), [B.6.3](B-lexical-grammar.md) |
| F1030 | [1.3.6](01-program-structure.md) |
| E1038 | [1.1.1](01-program-structure.md), [1.1.2](01-program-structure.md), [1.2.1](01-program-structure.md) |
| E2001 | [2.1.1](02-fundamental-types.md), [2.4.1](02-fundamental-types.md), [4.6](04-expressions-operators.md), [4.11.5](04-expressions-operators.md), [5.3.2](05-statements.md), [9.3.3](09-records.md), [10.1.4](10-pointers-files.md) |
| E2002 | [6.2.6](06-routines.md), [10.2.1](10-pointers-files.md), [20.3.1](20-memory-management.md) |
| E2003 | [1.1.1](01-program-structure.md), [1.1.2](01-program-structure.md), [1.2.1](01-program-structure.md), [1.2.2](01-program-structure.md), [1.2.3](01-program-structure.md), [1.3.1](01-program-structure.md), [1.3.2](01-program-structure.md), [1.3.6](01-program-structure.md), [1.3.8](01-program-structure.md), [2.2.1](02-fundamental-types.md), [2.2.4](02-fundamental-types.md), [2.6.4](02-fundamental-types.md), [3.1.3](03-variables-constants.md), [3.2.1](03-variables-constants.md), [3.2.2](03-variables-constants.md), [3.3.1](03-variables-constants.md), [3.3.2](03-variables-constants.md), [4.1.2](04-expressions-operators.md), [4.8](04-expressions-operators.md), [4.11.1](04-expressions-operators.md), [4.11.3](04-expressions-operators.md), [5](05-statements.md), [5.2.1](05-statements.md), [5.5.2](05-statements.md), [5.6.4](05-statements.md), [5.7](05-statements.md), [6.1.1](06-routines.md), [6.1.2](06-routines.md), [6.2.5](06-routines.md), [6.3.3](06-routines.md), [6.6.1](06-routines.md), [6.7.1](06-routines.md), [6.10](06-routines.md), [8.2.3](08-arrays.md), [9.1.3](09-records.md), [9.3.1](09-records.md), [10.1.1](10-pointers-files.md), [11.1.1](11-classes.md), [11.1.2](11-classes.md), [11.1.3](11-classes.md), [11.3.1](11-classes.md), [11.3.3](11-classes.md), [11.4.1](11-classes.md), [11.5](11-classes.md), [12.1.1](12-inheritance-polymorphism.md), [12.1.2](12-inheritance-polymorphism.md), [13.1.1](13-properties-events.md), [13.1.4](13-properties-events.md), [14.1.1](14-interfaces.md), [14.1.2](14-interfaces.md), [14.2.2](14-interfaces.md), [15.2.1](15-class-mechanics-helpers.md), [15.2.2](15-class-mechanics-helpers.md), [15.3.1](15-class-mechanics-helpers.md), [15.3.2](15-class-mechanics-helpers.md), [15.3.3](15-class-mechanics-helpers.md), [15.3.4](15-class-mechanics-helpers.md), [16.1.1](16-generics.md), [16.1.2](16-generics.md), [16.2.1](16-generics.md), [16.3.1](16-generics.md), [16.3.2](16-generics.md), [16.3.3](16-generics.md), [16.3.4](16-generics.md), [16.3.5](16-generics.md), [16.4.1](16-generics.md), [17.1.1](17-anonymous-methods.md), [17.2.1](17-anonymous-methods.md), [17.3.1](17-anonymous-methods.md), [18.1.1](18-exceptions.md), [18.1.2](18-exceptions.md), [18.3.1](18-exceptions.md), [19](19-rtti-attributes.md), [19.2.1](19-rtti-attributes.md), [19.3.4](19-rtti-attributes.md), [19.3.5](19-rtti-attributes.md), [19.3.6](19-rtti-attributes.md), [19.3.7](19-rtti-attributes.md), [B.2](B-lexical-grammar.md), [B.4.3](B-lexical-grammar.md), [B.5.2](B-lexical-grammar.md), [B.6.1](B-lexical-grammar.md), [B.11](B-lexical-grammar.md), [B.12](B-lexical-grammar.md) |
| E2004 | [1.1.1](01-program-structure.md), [1.1.2](01-program-structure.md), [1.2.1](01-program-structure.md), [1.2.4](01-program-structure.md), [1.3.1](01-program-structure.md), [2.2.1](02-fundamental-types.md), [2.2.4](02-fundamental-types.md), [2.2.5](02-fundamental-types.md), [2.6.1](02-fundamental-types.md), [3.1.1](03-variables-constants.md), [3.1.3](03-variables-constants.md), [3.3.1](03-variables-constants.md), [3.3.2](03-variables-constants.md), [5.2.1](05-statements.md), [5.6.4](05-statements.md), [6.1.2](06-routines.md), [6.2](06-routines.md), [6.2.2](06-routines.md), [6.3.1](06-routines.md), [6.3.2](06-routines.md), [6.3.8](06-routines.md), [6.5.1](06-routines.md), [8.1.1](08-arrays.md), [9.1.1](09-records.md), [9.1.3](09-records.md), [9.3.1](09-records.md), [10.1.1](10-pointers-files.md), [11.1.1](11-classes.md), [11.1.3](11-classes.md), [11.3.3](11-classes.md), [12.1.1](12-inheritance-polymorphism.md), [13.1.4](13-properties-events.md), [14.2.2](14-interfaces.md), [16.1.2](16-generics.md), [16.2.1](16-generics.md), [16.3.2](16-generics.md), [16.3.3](16-generics.md), [17.3.1](17-anonymous-methods.md), [18.1.2](18-exceptions.md), [19.2.1](19-rtti-attributes.md) |
| E2005 | [3.3.1](03-variables-constants.md), [3.3.2](03-variables-constants.md), [6.2.6](06-routines.md), [13.1.1](13-properties-events.md), [16.2.1](16-generics.md), [18.1.2](18-exceptions.md), [B.4.3](B-lexical-grammar.md) |
| E2006 | [9.1.2](09-records.md), [15.2.2](15-class-mechanics-helpers.md), [B.11](B-lexical-grammar.md) |
| E2007 | [3.3.1](03-variables-constants.md), [3.3.2](03-variables-constants.md), [10.1.1](10-pointers-files.md), [11.4.1](11-classes.md), [16.3.1](16-generics.md), [B.11](B-lexical-grammar.md) |
| E2008 | [1.3.8](01-program-structure.md), [2.4.1](02-fundamental-types.md), [2.6.1](02-fundamental-types.md), [2.6.4](02-fundamental-types.md), [2.6.5](02-fundamental-types.md), [3.1.3](03-variables-constants.md), [3.2.1](03-variables-constants.md), [3.3.2](03-variables-constants.md), [4.1.1](04-expressions-operators.md), [4.2](04-expressions-operators.md), [4.2.1](04-expressions-operators.md), [4.5](04-expressions-operators.md), [4.6](04-expressions-operators.md), [4.7](04-expressions-operators.md), [4.8](04-expressions-operators.md), [4.9](04-expressions-operators.md), [4.11](04-expressions-operators.md), [4.11.2](04-expressions-operators.md), [4.11.4](04-expressions-operators.md), [4.11.5](04-expressions-operators.md), [5.5.2](05-statements.md), [6.2.3](06-routines.md), [6.2.6](06-routines.md), [6.6.1](06-routines.md), [7.3.3](07-strings.md), [8.1.1](08-arrays.md), [8.1.2](08-arrays.md), [8.2.2](08-arrays.md), [9.3.3](09-records.md), [10.1.2](10-pointers-files.md), [10.1.3](10-pointers-files.md), [10.1.5](10-pointers-files.md), [10.2.1](10-pointers-files.md), [12.1.2](12-inheritance-polymorphism.md), [13.1.1](13-properties-events.md), [13.1.2](13-properties-events.md), [13.1.3](13-properties-events.md), [13.3.1](13-properties-events.md), [16.3.2](16-generics.md), [16.3.3](16-generics.md), [16.5.1](16-generics.md), [20.7.1](20-memory-management.md), [B.1](B-lexical-grammar.md) |
| E2009 | [6.3.6](06-routines.md), [6.5.1](06-routines.md), [6.6.1](06-routines.md), [6.9](06-routines.md), [11.2.2](11-classes.md), [13.3.1](13-properties-events.md), [15.1.4](15-class-mechanics-helpers.md) |
| E2010 | [1.3.1](01-program-structure.md), [1.3.6](01-program-structure.md), [2.2.3](02-fundamental-types.md), [2.2.4](02-fundamental-types.md), [2.2.5](02-fundamental-types.md), [2.4.1](02-fundamental-types.md), [2.5.1](02-fundamental-types.md), [2.6.1](02-fundamental-types.md), [2.6.4](02-fundamental-types.md), [2.6.5](02-fundamental-types.md), [3.1.3](03-variables-constants.md), [3.2.2](03-variables-constants.md), [3.2.3](03-variables-constants.md), [3.3.1](03-variables-constants.md), [3.3.2](03-variables-constants.md), [4.1.1](04-expressions-operators.md), [4.1.2](04-expressions-operators.md), [4.2](04-expressions-operators.md), [4.2.1](04-expressions-operators.md), [4.5](04-expressions-operators.md), [4.6](04-expressions-operators.md), [4.8](04-expressions-operators.md), [4.9.1](04-expressions-operators.md), [4.10](04-expressions-operators.md), [4.11.3](04-expressions-operators.md), [4.11.4](04-expressions-operators.md), [4.11.5](04-expressions-operators.md), [4.13](04-expressions-operators.md), [5](05-statements.md), [5.1.1](05-statements.md), [5.3.2](05-statements.md), [5.4.1](05-statements.md), [5.5.1](05-statements.md), [5.5.2](05-statements.md), [5.7](05-statements.md), [6.2.5](06-routines.md), [6.2.6](06-routines.md), [6.3.1](06-routines.md), [6.3.3](06-routines.md), [6.3.4](06-routines.md), [6.3.6](06-routines.md), [6.3.7](06-routines.md), [6.5.1](06-routines.md), [6.6.1](06-routines.md), [6.9](06-routines.md), [7.2.1](07-strings.md), [7.3.2](07-strings.md), [7.3.3](07-strings.md), [8.1.1](08-arrays.md), [8.1.2](08-arrays.md), [8.2.2](08-arrays.md), [8.2.3](08-arrays.md), [8.3.1](08-arrays.md), [9.1.1](09-records.md), [9.1.3](09-records.md), [9.3.2](09-records.md), [9.3.3](09-records.md), [10.1.1](10-pointers-files.md), [10.1.2](10-pointers-files.md), [10.1.3](10-pointers-files.md), [10.1.5](10-pointers-files.md), [10.2.1](10-pointers-files.md), [11.2.2](11-classes.md), [11.3.1](11-classes.md), [11.3.3](11-classes.md), [11.5](11-classes.md), [12.1.1](12-inheritance-polymorphism.md), [12.1.2](12-inheritance-polymorphism.md), [12.3.1](12-inheritance-polymorphism.md), [12.4.1](12-inheritance-polymorphism.md), [13.1.1](13-properties-events.md), [13.1.2](13-properties-events.md), [13.1.3](13-properties-events.md), [13.1.4](13-properties-events.md), [13.1.5](13-properties-events.md), [13.3.1](13-properties-events.md), [14.1.1](14-interfaces.md), [14.2.1](14-interfaces.md), [14.4.1](14-interfaces.md), [14.5.1](14-interfaces.md), [15.2.1](15-class-mechanics-helpers.md), [15.2.2](15-class-mechanics-helpers.md), [15.3.3](15-class-mechanics-helpers.md), [15.3.4](15-class-mechanics-helpers.md), [16.3.2](16-generics.md), [16.3.3](16-generics.md), [16.4.1](16-generics.md), [16.5.1](16-generics.md), [16.6.1](16-generics.md), [17.1.1](17-anonymous-methods.md), [17.2.1](17-anonymous-methods.md), [18.2.1](18-exceptions.md), [19.3.2](19-rtti-attributes.md), [19.3.4](19-rtti-attributes.md), [19.3.5](19-rtti-attributes.md), [19.3.6](19-rtti-attributes.md), [19.3.7](19-rtti-attributes.md), [B.4.3](B-lexical-grammar.md) |
| E2011 | [2.2.5](02-fundamental-types.md), [5.3.2](05-statements.md), [8.1.1](08-arrays.md), [B.5.1](B-lexical-grammar.md) |
| E2012 | [1.1.1](01-program-structure.md), [1.3.2](01-program-structure.md), [1.3.8](01-program-structure.md), [2.1.1](02-fundamental-types.md), [2.2.2](02-fundamental-types.md), [2.2.5](02-fundamental-types.md), [3.1.3](03-variables-constants.md), [4.5](04-expressions-operators.md), [5.3.1](05-statements.md), [5.4.1](05-statements.md), [9.3.2](09-records.md) |
| E2013 | [1.3.1](01-program-structure.md) |
| E2014 | [1.3.1](01-program-structure.md), [3.1.2](03-variables-constants.md), [3.1.3](03-variables-constants.md), [4.10](04-expressions-operators.md), [5.1.2](05-statements.md), [16.5.1](16-generics.md), [17.2.1](17-anonymous-methods.md), [B.6.2](B-lexical-grammar.md) |
| E2015 | [1.3.8](01-program-structure.md), [2.4.1](02-fundamental-types.md), [2.6.1](02-fundamental-types.md), [2.6.5](02-fundamental-types.md), [3.1.3](03-variables-constants.md), [4.1.1](04-expressions-operators.md), [4.2](04-expressions-operators.md), [4.2.1](04-expressions-operators.md), [4.3](04-expressions-operators.md), [4.5](04-expressions-operators.md), [4.6](04-expressions-operators.md), [4.7](04-expressions-operators.md), [4.8](04-expressions-operators.md), [4.9](04-expressions-operators.md), [4.9.1](04-expressions-operators.md), [4.10](04-expressions-operators.md), [4.11.5](04-expressions-operators.md), [4.14](04-expressions-operators.md), [5](05-statements.md), [5.7](05-statements.md), [6.2.3](06-routines.md), [6.6.1](06-routines.md), [7.3.2](07-strings.md), [8.1.1](08-arrays.md), [9.3.1](09-records.md), [9.3.2](09-records.md), [10.1.2](10-pointers-files.md), [10.1.4](10-pointers-files.md), [10.2.1](10-pointers-files.md), [11.2.2](11-classes.md), [12.4.1](12-inheritance-polymorphism.md), [13.3.1](13-properties-events.md), [14.5.1](14-interfaces.md), [16.4.1](16-generics.md), [16.5.1](16-generics.md), [17.1.1](17-anonymous-methods.md), [19.3.7](19-rtti-attributes.md), [B.9](B-lexical-grammar.md) |
| E2016 | [4.1.2](04-expressions-operators.md), [4.8](04-expressions-operators.md), [4.11](04-expressions-operators.md), [4.11.4](04-expressions-operators.md), [7.1.3](07-strings.md), [8.3.1](08-arrays.md), [10.1.1](10-pointers-files.md), [13.1.4](13-properties-events.md) |
| E2017 | [4.1.2](04-expressions-operators.md), [18.3.1](18-exceptions.md), [B.2](B-lexical-grammar.md), [B.6.2](B-lexical-grammar.md) |
| E2018 | [1.1.2](01-program-structure.md), [1.2.3](01-program-structure.md), [2.3.1](02-fundamental-types.md), [3.1.4](03-variables-constants.md), [3.2.1](03-variables-constants.md), [3.3.2](03-variables-constants.md), [4.1.2](04-expressions-operators.md), [4.8](04-expressions-operators.md), [4.11.4](04-expressions-operators.md), [5](05-statements.md), [5.5.2](05-statements.md), [5.7](05-statements.md), [7.4.1](07-strings.md), [8.1.2](08-arrays.md), [8.2.3](08-arrays.md), [10.2.1](10-pointers-files.md), [12.1.2](12-inheritance-polymorphism.md), [15.3.2](15-class-mechanics-helpers.md), [15.3.4](15-class-mechanics-helpers.md), [16.3.3](16-generics.md), [16.5.1](16-generics.md), [B.4.3](B-lexical-grammar.md), [B.5.2](B-lexical-grammar.md) |
| E2019 | [4.11](04-expressions-operators.md), [11.5](11-classes.md), [12.1.1](12-inheritance-polymorphism.md), [20.7.1](20-memory-management.md), [B.4.3](B-lexical-grammar.md) |
| E2021 | [3.3.2](03-variables-constants.md), [12.1.1](12-inheritance-polymorphism.md), [14.2.1](14-interfaces.md), [15.2.1](15-class-mechanics-helpers.md), [15.3.2](15-class-mechanics-helpers.md), [16.3.1](16-generics.md), [18.1.2](18-exceptions.md), [18.3.1](18-exceptions.md), [18.4.1](18-exceptions.md) |
| E2022 | [12.1.1](12-inheritance-polymorphism.md), [15.3.1](15-class-mechanics-helpers.md) |
| E2023 | [6](06-routines.md), [6.1.1](06-routines.md), [6.1.2](06-routines.md), [9.3.1](09-records.md), [11](11-classes.md), [11.1.3](11-classes.md), [17.2.1](17-anonymous-methods.md) |
| E2024 | [6.2.6](06-routines.md), [10.2.1](10-pointers-files.md) |
| E2025 | [5.6](05-statements.md), [5.6.3](05-statements.md), [6.1.1](06-routines.md), [17.2.1](17-anonymous-methods.md) |
| E2026 | [1.3.8](01-program-structure.md), [2.2.4](02-fundamental-types.md), [2.2.5](02-fundamental-types.md), [3.1.3](03-variables-constants.md), [3.2.1](03-variables-constants.md), [3.2.2](03-variables-constants.md), [3.2.3](03-variables-constants.md), [3.3.1](03-variables-constants.md), [3.3.2](03-variables-constants.md), [4.2.1](04-expressions-operators.md), [4.10](04-expressions-operators.md), [5](05-statements.md), [5.3.2](05-statements.md), [5.4.1](05-statements.md), [6.2.5](06-routines.md), [7.1.3](07-strings.md), [9.1.3](09-records.md), [12.3.1](12-inheritance-polymorphism.md), [13.1.1](13-properties-events.md), [13.1.5](13-properties-events.md), [14.1.1](14-interfaces.md), [19.3.5](19-rtti-attributes.md), [B.6.1](B-lexical-grammar.md), [B.10](B-lexical-grammar.md) |
| E2027 | [9.1.3](09-records.md) |
| E2028 | [2.1.1](02-fundamental-types.md), [2.2.4](02-fundamental-types.md), [2.4.1](02-fundamental-types.md) |
| E2029 | [1.1.1](01-program-structure.md), [1.1.2](01-program-structure.md), [1.1.3](01-program-structure.md), [1.2.1](01-program-structure.md), [1.2.3](01-program-structure.md), [1.3.2](01-program-structure.md), [1.3.6](01-program-structure.md), [1.3.7](01-program-structure.md), [2](02-fundamental-types.md), [2.2.4](02-fundamental-types.md), [2.2.5](02-fundamental-types.md), [2.5.1](02-fundamental-types.md), [2.5.2](02-fundamental-types.md), [2.5.3](02-fundamental-types.md), [3](03-variables-constants.md), [3.1.1](03-variables-constants.md), [3.1.3](03-variables-constants.md), [3.1.4](03-variables-constants.md), [3.2.1](03-variables-constants.md), [3.2.2](03-variables-constants.md), [3.2.3](03-variables-constants.md), [3.3.2](03-variables-constants.md), [4.1.2](04-expressions-operators.md), [4.8](04-expressions-operators.md), [4.10](04-expressions-operators.md), [4.11](04-expressions-operators.md), [4.11.1](04-expressions-operators.md), [4.11.2](04-expressions-operators.md), [4.11.3](04-expressions-operators.md), [4.11.5](04-expressions-operators.md), [5](05-statements.md), [5.1.1](05-statements.md), [5.1.2](05-statements.md), [5.3.2](05-statements.md), [5.5.2](05-statements.md), [5.5.4](05-statements.md), [5.6.3](05-statements.md), [5.6.4](05-statements.md), [5.7](05-statements.md), [6](06-routines.md), [6.1.2](06-routines.md), [6.2](06-routines.md), [6.2.4](06-routines.md), [6.2.5](06-routines.md), [6.2.6](06-routines.md), [6.3.7](06-routines.md), [6.4.1](06-routines.md), [6.5.1](06-routines.md), [6.6.1](06-routines.md), [6.7.1](06-routines.md), [6.8](06-routines.md), [6.10](06-routines.md), [7](07-strings.md), [7.1.2](07-strings.md), [7.1.3](07-strings.md), [7.4.1](07-strings.md), [8](08-arrays.md), [8.1.1](08-arrays.md), [8.1.2](08-arrays.md), [8.2.2](08-arrays.md), [8.2.3](08-arrays.md), [8.3.1](08-arrays.md), [9.1.2](09-records.md), [9.1.3](09-records.md), [9.2.1](09-records.md), [9.3.1](09-records.md), [10.1.1](10-pointers-files.md), [10.2.1](10-pointers-files.md), [11.1.1](11-classes.md), [11.1.2](11-classes.md), [11.1.3](11-classes.md), [11.2.1](11-classes.md), [11.5](11-classes.md), [11.6](11-classes.md), [12.1.1](12-inheritance-polymorphism.md), [12.2.5](12-inheritance-polymorphism.md), [13.1.1](13-properties-events.md), [13.1.2](13-properties-events.md), [13.1.4](13-properties-events.md), [14.1.1](14-interfaces.md), [14.2.2](14-interfaces.md), [15.1.2](15-class-mechanics-helpers.md), [15.2.1](15-class-mechanics-helpers.md), [15.2.2](15-class-mechanics-helpers.md), [15.3.1](15-class-mechanics-helpers.md), [15.3.2](15-class-mechanics-helpers.md), [16.1.1](16-generics.md), [16.2.1](16-generics.md), [16.3.1](16-generics.md), [16.3.3](16-generics.md), [16.3.5](16-generics.md), [16.4.1](16-generics.md), [17.1.1](17-anonymous-methods.md), [17.2.1](17-anonymous-methods.md), [18](18-exceptions.md), [18.1.1](18-exceptions.md), [18.1.2](18-exceptions.md), [19](19-rtti-attributes.md), [19.1.2](19-rtti-attributes.md), [19.3.2](19-rtti-attributes.md), [19.3.4](19-rtti-attributes.md), [19.3.5](19-rtti-attributes.md), [19.3.6](19-rtti-attributes.md), [19.3.7](19-rtti-attributes.md), [20.7.1](20-memory-management.md), [B.4.2](B-lexical-grammar.md), [B.4.3](B-lexical-grammar.md), [B.5.1](B-lexical-grammar.md), [B.5.2](B-lexical-grammar.md), [B.6.2](B-lexical-grammar.md), [B.6.3](B-lexical-grammar.md), [B.8](B-lexical-grammar.md), [B.9](B-lexical-grammar.md), [B.11](B-lexical-grammar.md), [B.12](B-lexical-grammar.md) |
| E2030 | [5.3.2](05-statements.md) |
| E2032 | [2.1.1](02-fundamental-types.md), [5.5.1](05-statements.md) |
| E2033 | [1.3.1](01-program-structure.md), [2.2.5](02-fundamental-types.md), [2.3.1](02-fundamental-types.md), [2.5.1](02-fundamental-types.md), [2.6.1](02-fundamental-types.md), [2.6.4](02-fundamental-types.md), [3.1.3](03-variables-constants.md), [4.2.1](04-expressions-operators.md), [4.14](04-expressions-operators.md), [5.5.1](05-statements.md), [6.2.2](06-routines.md), [6.2.3](06-routines.md), [6.2.6](06-routines.md), [6.3.1](06-routines.md), [6.3.3](06-routines.md), [6.3.4](06-routines.md), [6.6.1](06-routines.md), [7.3.2](07-strings.md), [10.1.5](10-pointers-files.md), [10.2.1](10-pointers-files.md), [16.3.2](16-generics.md), [19.3.5](19-rtti-attributes.md), [20.2.1](20-memory-management.md) |
| E2034 | [4.11.2](04-expressions-operators.md), [4.11.5](04-expressions-operators.md), [6.2.5](06-routines.md), [6.3.1](06-routines.md), [6.3.3](06-routines.md), [6.3.4](06-routines.md), [10.2.1](10-pointers-files.md), [13.1.4](13-properties-events.md), [14.1.1](14-interfaces.md), [17.2.1](17-anonymous-methods.md), [19.3.5](19-rtti-attributes.md), [19.3.7](19-rtti-attributes.md) |
| E2035 | [1.2.3](01-program-structure.md), [2.6.1](02-fundamental-types.md), [3.1.3](03-variables-constants.md), [4.1.1](04-expressions-operators.md), [4.11.4](04-expressions-operators.md), [4.11.5](04-expressions-operators.md), [5.6](05-statements.md), [5.7](05-statements.md), [6.2.5](06-routines.md), [6.2.6](06-routines.md), [6.3.1](06-routines.md), [6.3.3](06-routines.md), [6.3.4](06-routines.md), [6.3.6](06-routines.md), [6.6.1](06-routines.md), [8.3.1](08-arrays.md), [12.4.1](12-inheritance-polymorphism.md), [13.1.4](13-properties-events.md), [13.3.1](13-properties-events.md), [16.4.1](16-generics.md), [16.5.1](16-generics.md), [17.1.1](17-anonymous-methods.md), [19.3.5](19-rtti-attributes.md), [19.3.6](19-rtti-attributes.md), [19.3.7](19-rtti-attributes.md), [20.7.1](20-memory-management.md) |
| E2036 | [3.1.3](03-variables-constants.md), [4.8](04-expressions-operators.md), [4.10](04-expressions-operators.md), [4.11.5](04-expressions-operators.md), [4.14](04-expressions-operators.md), [6.1.1](06-routines.md), [6.2.6](06-routines.md), [6.2.7](06-routines.md), [6.3.1](06-routines.md), [6.3.4](06-routines.md), [6.3.6](06-routines.md), [6.3.7](06-routines.md), [6.6.1](06-routines.md), [10.2.1](10-pointers-files.md), [11.2.2](11-classes.md), [13.1.6](13-properties-events.md), [19.3.5](19-rtti-attributes.md) |
| E2037 | [1.1.2](01-program-structure.md), [2.6.1](02-fundamental-types.md), [3.3.2](03-variables-constants.md), [6.1.2](06-routines.md), [6.2.5](06-routines.md), [6.3.2](06-routines.md), [6.5.1](06-routines.md), [6.8](06-routines.md), [9.3.1](09-records.md), [11.1.3](11-classes.md), [11.6](11-classes.md), [12.2.1](12-inheritance-polymorphism.md), [12.2.3](12-inheritance-polymorphism.md), [15.1.1](15-class-mechanics-helpers.md), [15.1.4](15-class-mechanics-helpers.md), [16.1.2](16-generics.md), [16.3.2](16-generics.md), [16.3.5](16-generics.md) |
| E2038 | [1.3.3](01-program-structure.md), [1.3.6](01-program-structure.md), [B.2](B-lexical-grammar.md), [B.2.1](B-lexical-grammar.md), [B.3](B-lexical-grammar.md), [B.6.1](B-lexical-grammar.md), [B.7](B-lexical-grammar.md), [B.12](B-lexical-grammar.md) |
| F2046 | [1.4.1](01-program-structure.md) |
| F2047 | [1.2.1](01-program-structure.md) |
| E2049 | [1.1.2](01-program-structure.md) |
| E2052 | [1.1.1](01-program-structure.md), [1.3.2](01-program-structure.md), [1.3.3](01-program-structure.md), [1.3.6](01-program-structure.md), [B.6.1](B-lexical-grammar.md), [B.6.3](B-lexical-grammar.md) |
| E2053 | [B.5.2](B-lexical-grammar.md) |
| E2054 | [4.8](04-expressions-operators.md), [4.11.2](04-expressions-operators.md), [9.3.3](09-records.md), [10.2.1](10-pointers-files.md), [17.2.1](17-anonymous-methods.md) |
| E2055 | [4.11.5](04-expressions-operators.md) |
| E2056 | [7.1.3](07-strings.md) |
| E2057 | [1.3.3](01-program-structure.md), [B.2.1](B-lexical-grammar.md) |
| E2058 | [9.3.1](09-records.md), [16.3.3](16-generics.md), [B.11](B-lexical-grammar.md) |
| E2062 | [11.5](11-classes.md) |
| F2063 | [1.1.2](01-program-structure.md), [1.2.1](01-program-structure.md), [1.3.6](01-program-structure.md), [3.3.3](03-variables-constants.md) |
| E2064 | [3.2.2](03-variables-constants.md), [4.8](04-expressions-operators.md), [4.10](04-expressions-operators.md), [4.11.5](04-expressions-operators.md), [4.14](04-expressions-operators.md), [5.1.1](05-statements.md), [5.5.1](05-statements.md), [5.7](05-statements.md), [6.1.1](06-routines.md), [6.2.3](06-routines.md), [6.2.6](06-routines.md), [9.2.1](09-records.md), [10.1.3](10-pointers-files.md), [10.2.1](10-pointers-files.md), [13.1.1](13-properties-events.md), [20.7.1](20-memory-management.md) |
| E2065 | [1.3.1](01-program-structure.md), [1.3.6](01-program-structure.md), [3.3.1](03-variables-constants.md), [3.3.2](03-variables-constants.md), [6.1.1](06-routines.md), [6.1.2](06-routines.md), [6.5.1](06-routines.md), [6.7.1](06-routines.md), [11.1.3](11-classes.md), [12.2.4](12-inheritance-polymorphism.md), [15.1.1](15-class-mechanics-helpers.md), [15.1.4](15-class-mechanics-helpers.md), [15.3.1](15-class-mechanics-helpers.md), [16.3.2](16-generics.md), [16.3.5](16-generics.md) |
| E2066 | [1.3.3](01-program-structure.md), [1.3.6](01-program-structure.md), [3.1.2](03-variables-constants.md), [3.1.4](03-variables-constants.md), [4.10](04-expressions-operators.md), [4.11.2](04-expressions-operators.md), [4.11.3](04-expressions-operators.md), [5](05-statements.md), [5.6.3](05-statements.md), [6.6.1](06-routines.md), [16.5.1](16-generics.md), [17.2.1](17-anonymous-methods.md), [18](18-exceptions.md), [18.1.1](18-exceptions.md), [18.3.1](18-exceptions.md), [B.2](B-lexical-grammar.md), [B.5.1](B-lexical-grammar.md), [B.5.2](B-lexical-grammar.md), [B.6.1](B-lexical-grammar.md), [B.6.3](B-lexical-grammar.md), [B.7](B-lexical-grammar.md), [B.8](B-lexical-grammar.md) |
| E2067 | [1.1.3](01-program-structure.md), [6.2](06-routines.md), [6.2.3](06-routines.md), [6.2.7](06-routines.md), [17.2.1](17-anonymous-methods.md), [19.3.3](19-rtti-attributes.md) |
| E2070 | [6.1.1](06-routines.md), [6.1.2](06-routines.md), [6.5.1](06-routines.md), [6.6.1](06-routines.md), [6.7.1](06-routines.md), [9.3.1](09-records.md), [11.2.1](11-classes.md), [11.5](11-classes.md), [11.6](11-classes.md), [14.1.1](14-interfaces.md) |
| E2071 | [3.2.2](03-variables-constants.md), [3.2.3](03-variables-constants.md) |
| E2072 | [3.2.2](03-variables-constants.md), [8.1.1](08-arrays.md) |
| E2073 | [5.6.4](05-statements.md) |
| E2074 | [1.3.6](01-program-structure.md), [5.6.4](05-statements.md), [17.2.1](17-anonymous-methods.md), [18.2.1](18-exceptions.md) |
| E2075 | [11.3.1](11-classes.md), [11.5](11-classes.md), [12.1.2](12-inheritance-polymorphism.md) |
| E2076 | [4.8](04-expressions-operators.md), [6.3.4](06-routines.md), [11.3.1](11-classes.md), [12.1.2](12-inheritance-polymorphism.md), [15.1.1](15-class-mechanics-helpers.md), [15.2.1](15-class-mechanics-helpers.md), [15.3.3](15-class-mechanics-helpers.md), [B.8](B-lexical-grammar.md) |
| E2078 | [B.4.3](B-lexical-grammar.md) |
| E2079 | [11.5](11-classes.md) |
| E2080 | [11.5](11-classes.md) |
| E2081 | [1.3.6](01-program-structure.md), [4.14](04-expressions-operators.md), [5.5.1](05-statements.md), [5.5.2](05-statements.md), [5.7](05-statements.md), [18.2.1](18-exceptions.md) |
| E2083 | [3.2.2](03-variables-constants.md), [8.1.1](08-arrays.md) |
| F2084 | [1.4.1](01-program-structure.md), [3.2.1](03-variables-constants.md), [4.2.1](04-expressions-operators.md), [4.10](04-expressions-operators.md), [5.5.2](05-statements.md), [5.6.4](05-statements.md), [6.5.1](06-routines.md), [7.1.2](07-strings.md), [8.1.1](08-arrays.md), [9.1.3](09-records.md), [13.1.1](13-properties-events.md), [15.1.5](15-class-mechanics-helpers.md), [17.2.1](17-anonymous-methods.md), [18.1.2](18-exceptions.md) |
| F2085 | [1.2.1](01-program-structure.md) |
| E2086 | [1.1.2](01-program-structure.md), [2.5.1](02-fundamental-types.md), [3.3.2](03-variables-constants.md), [8.2.1](08-arrays.md), [9.1.1](09-records.md), [9.3.1](09-records.md), [11.1.1](11-classes.md), [12.1.1](12-inheritance-polymorphism.md), [14.1.1](14-interfaces.md), [15.3.1](15-class-mechanics-helpers.md), [16.3.2](16-generics.md) |
| E2088 | [3.1.4](03-variables-constants.md) |
| E2089 | [1.3.8](01-program-structure.md), [3.2.1](03-variables-constants.md), [4.2.1](04-expressions-operators.md), [4.10](04-expressions-operators.md), [7.1.2](07-strings.md), [9.3.3](09-records.md), [10.2.1](10-pointers-files.md), [12.1.2](12-inheritance-polymorphism.md), [14.5.1](14-interfaces.md), [16.4.1](16-generics.md) |
| F2092 | [1.2.1](01-program-structure.md) |
| E2093 | [1.1.2](01-program-structure.md), [5.6.4](05-statements.md), [17.2.1](17-anonymous-methods.md) |
| E2094 | [6.3.6](06-routines.md), [6.9](06-routines.md) |
| E2096 | [4.11.1](04-expressions-operators.md), [11.3.1](11-classes.md), [12.1.2](12-inheritance-polymorphism.md) |
| E2097 | [1.3.6](01-program-structure.md), [5.6](05-statements.md), [5.6.1](05-statements.md), [5.6.2](05-statements.md), [17.2.1](17-anonymous-methods.md), [18.2.1](18-exceptions.md) |
| E2098 | [1.3.8](01-program-structure.md), [4.2](04-expressions-operators.md), [4.2.1](04-expressions-operators.md), [19.3.7](19-rtti-attributes.md), [B.10](B-lexical-grammar.md) |
| E2099 | [1.3.8](01-program-structure.md), [3.1.3](03-variables-constants.md), [4.2.1](04-expressions-operators.md), [4.4](04-expressions-operators.md), [19.3.7](19-rtti-attributes.md), [B.5.1](B-lexical-grammar.md), [B.10](B-lexical-grammar.md) |
| E2100 | [2.1.1](02-fundamental-types.md), [3.3.2](03-variables-constants.md), [8.1.1](08-arrays.md), [8.1.2](08-arrays.md), [9.1.2](09-records.md) |
| E2102 | [1.3.8](01-program-structure.md), [3.1.3](03-variables-constants.md), [B.5.1](B-lexical-grammar.md) |
| E2110 | [15.2.2](15-class-mechanics-helpers.md) |
| E2123 | [6.1.2](06-routines.md), [9.3.1](09-records.md), [11.2.1](11-classes.md), [11.5](11-classes.md), [11.6](11-classes.md) |
| E2124 | [3.3.2](03-variables-constants.md), [4.8](04-expressions-operators.md), [9.4.2](09-records.md), [11.3.1](11-classes.md), [11.3.3](11-classes.md), [11.4.1](11-classes.md), [11.5](11-classes.md), [15.1.1](15-class-mechanics-helpers.md), [15.2.1](15-class-mechanics-helpers.md), [15.2.2](15-class-mechanics-helpers.md) |
| E2125 | [18.1.1](18-exceptions.md) |
| E2126 | [1.3.6](01-program-structure.md), [5.6](05-statements.md), [5.6.3](05-statements.md), [5.8.7](05-statements.md), [17.3.1](17-anonymous-methods.md), [18.2.1](18-exceptions.md) |
| E2127 | [5.6.4](05-statements.md), [18.2.1](18-exceptions.md) |
| E2128 | [7.1.2](07-strings.md), [7.1.3](07-strings.md), [13](13-properties-events.md), [13.1.1](13-properties-events.md) |
| E2129 | [4.14](04-expressions-operators.md), [5.1.1](05-statements.md), [5.5.1](05-statements.md), [7.2.1](07-strings.md), [13.1.1](13-properties-events.md) |
| E2130 | [13.1.1](13-properties-events.md), [14.1.2](14-interfaces.md) |
| E2131 | [13.1.4](13-properties-events.md) |
| E2132 | [13.1.4](13-properties-events.md) |
| E2133 | [4.11](04-expressions-operators.md), [19.1.2](19-rtti-attributes.md) |
| E2134 | [19.1.2](19-rtti-attributes.md) |
| E2136 | [12.2.4](12-inheritance-polymorphism.md), [15.3.1](15-class-mechanics-helpers.md) |
| E2137 | [11.1.3](11-classes.md), [11.6](11-classes.md), [12.2.1](12-inheritance-polymorphism.md), [15.1.5](15-class-mechanics-helpers.md), [15.3.1](15-class-mechanics-helpers.md) |
| E2138 | [11.1.3](11-classes.md), [12.3.1](12-inheritance-polymorphism.md) |
| E2139 | [11.1.3](11-classes.md), [12.3.1](12-inheritance-polymorphism.md) |
| E2140 | [11.1.3](11-classes.md), [12.3.1](12-inheritance-polymorphism.md) |
| E2145 | [1.3.6](01-program-structure.md), [18.2.1](18-exceptions.md), [18.3.1](18-exceptions.md), [18.5.1](18-exceptions.md) |
| E2146 | [13.1.5](13-properties-events.md) |
| E2147 | [13.1.1](13-properties-events.md), [16.2.1](16-generics.md) |
| E2149 | [4.1.2](04-expressions-operators.md), [13.1.4](13-properties-events.md) |
| E2150 | [6.2.6](06-routines.md), [6.3.7](06-routines.md) |
| E2153 | [5.3.1](05-statements.md), [18.1.1](18-exceptions.md) |
| E2154 | [9.1.3](09-records.md), [20.3.1](20-memory-management.md) |
| E2155 | [10.2.1](10-pointers-files.md), [20.3.1](20-memory-management.md) |
| E2157 | [1.3.1](01-program-structure.md), [7.2.1](07-strings.md), [8.1.1](08-arrays.md) |
| E2166 | [4.11.3](04-expressions-operators.md) |
| E2167 | [9.3.1](09-records.md), [11.1.3](11-classes.md), [11.6](11-classes.md), [12.2.4](12-inheritance-polymorphism.md), [12.3.1](12-inheritance-polymorphism.md), [15.1.4](15-class-mechanics-helpers.md), [15.3.1](15-class-mechanics-helpers.md) |
| E2168 | [3.3.2](03-variables-constants.md), [11.1.2](11-classes.md), [13.1.1](13-properties-events.md), [13.1.4](13-properties-events.md), [14.5.2](14-interfaces.md), [15.3.1](15-class-mechanics-helpers.md) |
| E2169 | [2.5.3](02-fundamental-types.md), [6.4.1](06-routines.md), [9.2.1](09-records.md), [9.3.1](09-records.md), [11.1.2](11-classes.md), [11.1.3](11-classes.md), [11.5](11-classes.md), [11.6](11-classes.md), [12.2.1](12-inheritance-polymorphism.md), [13.1.1](13-properties-events.md), [15.1.2](15-class-mechanics-helpers.md), [15.1.4](15-class-mechanics-helpers.md), [15.3.1](15-class-mechanics-helpers.md) |
| E2170 | [11.1.3](11-classes.md), [11.6](11-classes.md), [12.2.1](12-inheritance-polymorphism.md) |
| E2173 | [1.1.1](01-program-structure.md), [1.3.1](01-program-structure.md), [1.3.2](01-program-structure.md) |
| E2174 | [13.1.1](13-properties-events.md) |
| E2175 | [11.2.1](11-classes.md) |
| E2176 | [14.1.2](14-interfaces.md) |
| E2182 | [13.1.1](13-properties-events.md) |
| E2183 | [13.1.1](13-properties-events.md) |
| E2184 | [9.2.1](09-records.md), [11.2.1](11-classes.md), [11.5](11-classes.md), [11.6](11-classes.md), [13.2.1](13-properties-events.md) |
| E2187 | [13.2.1](13-properties-events.md) |
| E2188 | [11.2.1](11-classes.md), [13.1.2](13-properties-events.md), [13.2.1](13-properties-events.md) |
| E2189 | [3.1.5](03-variables-constants.md), [B.12](B-lexical-grammar.md) |
| E2190 | [3.1.5](03-variables-constants.md) |
| E2191 | [1.1.3](01-program-structure.md), [B.12](B-lexical-grammar.md) |
| E2192 | [4.14](04-expressions-operators.md), [6.2.6](06-routines.md), [8.3.1](08-arrays.md), [19.3.5](19-rtti-attributes.md) |
| E2193 | [4.11](04-expressions-operators.md), [8.3.1](08-arrays.md) |
| E2194 | [2.2.5](02-fundamental-types.md), [3.1.2](03-variables-constants.md), [3.1.5](03-variables-constants.md), [15.1.2](15-class-mechanics-helpers.md) |
| E2195 | [2.2.5](02-fundamental-types.md), [3.1.2](03-variables-constants.md), [5](05-statements.md) |
| E2196 | [3.1.2](03-variables-constants.md), [3.1.3](03-variables-constants.md) |
| E2197 | [1.3.1](01-program-structure.md), [4.8](04-expressions-operators.md), [4.10](04-expressions-operators.md), [4.11.5](04-expressions-operators.md), [4.14](04-expressions-operators.md), [5.1.1](05-statements.md), [5.5.2](05-statements.md), [5.7](05-statements.md), [6.1.1](06-routines.md), [6.2.2](06-routines.md), [6.2.3](06-routines.md), [6.2.6](06-routines.md), [6.2.7](06-routines.md), [6.3.1](06-routines.md), [6.3.4](06-routines.md), [6.3.6](06-routines.md), [6.3.7](06-routines.md), [6.6.1](06-routines.md), [10.1.3](10-pointers-files.md), [10.2.1](10-pointers-files.md), [13.1.1](13-properties-events.md), [19.3.5](19-rtti-attributes.md), [20.7.1](20-memory-management.md) |
| E2198 | [4.2.1](04-expressions-operators.md), [4.11.4](04-expressions-operators.md) |
| E2202 | [1.1.3](01-program-structure.md) |
| E2204 | [14.1.1](14-interfaces.md) |
| E2205 | [11.5](11-classes.md), [12.1.1](12-inheritance-polymorphism.md), [14.1.1](14-interfaces.md), [14.1.2](14-interfaces.md), [14.4.1](14-interfaces.md) |
| E2206 | [13.1.1](13-properties-events.md), [14.5.2](14-interfaces.md) |
| E2207 | [13.1.1](13-properties-events.md), [14.5.2](14-interfaces.md) |
| E2208 | [12.1.1](12-inheritance-polymorphism.md) |
| E2209 | [11.2.1](11-classes.md), [11.6](11-classes.md), [13.1.1](13-properties-events.md), [14.1.1](14-interfaces.md) |
| E2210 | [11.2.1](11-classes.md), [11.6](11-classes.md), [14.1.1](14-interfaces.md) |
| E2211 | [14.2.2](14-interfaces.md) |
| E2217 | [1.3.1](01-program-structure.md), [11.1.2](11-classes.md), [11.2.1](11-classes.md), [13.2.1](13-properties-events.md) |
| E2221 | [1.3.1](01-program-structure.md) |
| E2224 | [1.3.1](01-program-structure.md) |
| E2226 | [11.6](11-classes.md), [14.1.1](14-interfaces.md), [17.2.1](17-anonymous-methods.md) |
| E2228 | [12.1.1](12-inheritance-polymorphism.md), [14.1.2](14-interfaces.md) |
| E2229 | [14.1.2](14-interfaces.md) |
| E2230 | [14.1.2](14-interfaces.md) |
| E2231 | [13.1.1](13-properties-events.md), [14.1.2](14-interfaces.md) |
| E2232 | [2.6.1](02-fundamental-types.md), [4.10](04-expressions-operators.md), [6.3.4](06-routines.md), [6.3.6](06-routines.md), [14.1.1](14-interfaces.md), [14.5.1](14-interfaces.md), [15.2.2](15-class-mechanics-helpers.md), [17.1.1](17-anonymous-methods.md) |
| E2233 | [4.11.1](04-expressions-operators.md), [11.3.1](11-classes.md), [12.1.2](12-inheritance-polymorphism.md), [13.1.4](13-properties-events.md), [15.1.1](15-class-mechanics-helpers.md), [15.2.1](15-class-mechanics-helpers.md) |
| E2237 | [6.2.5](06-routines.md) |
| E2238 | [6.2.5](06-routines.md) |
| E2239 | [6.2.5](06-routines.md) |
| E2245 | [1.3.3](01-program-structure.md) |
| E2246 | [4.11.5](04-expressions-operators.md) |
| E2250 | [1.3.1](01-program-structure.md), [3.3.2](03-variables-constants.md), [5.5.1](05-statements.md), [5.6](05-statements.md), [6.2.5](06-routines.md), [6.3.1](06-routines.md), [6.3.3](06-routines.md), [6.3.4](06-routines.md), [6.3.5](06-routines.md), [6.3.6](06-routines.md), [6.3.7](06-routines.md), [6.3.8](06-routines.md), [6.6.1](06-routines.md), [9.3.3](09-records.md), [11.2.2](11-classes.md), [12.1.2](12-inheritance-polymorphism.md), [13.1.4](13-properties-events.md), [14.2.1](14-interfaces.md), [15.3.3](15-class-mechanics-helpers.md), [16.3.2](16-generics.md), [16.5.1](16-generics.md), [17.1.1](17-anonymous-methods.md), [17.2.1](17-anonymous-methods.md), [19.3.5](19-rtti-attributes.md), [19.3.7](19-rtti-attributes.md), [B.4.3](B-lexical-grammar.md) |
| E2251 | [2.2.2](02-fundamental-types.md), [2.5.1](02-fundamental-types.md), [6.2.5](06-routines.md), [6.3.1](06-routines.md), [6.3.3](06-routines.md), [6.3.5](06-routines.md), [6.3.6](06-routines.md), [6.3.7](06-routines.md), [6.3.8](06-routines.md), [6.6.1](06-routines.md), [9.3.2](09-records.md), [9.3.3](09-records.md), [11.2.2](11-classes.md), [13.1.3](13-properties-events.md) |
| E2252 | [6.1.2](06-routines.md), [6.3.1](06-routines.md), [6.3.2](06-routines.md), [9.3.1](09-records.md), [16.3.2](16-generics.md), [16.4.1](16-generics.md) |
| E2254 | [1.3.1](01-program-structure.md), [6.1.2](06-routines.md), [6.3.1](06-routines.md), [6.3.2](06-routines.md) |
| E2255 | [10.1.3](10-pointers-files.md), [20.7.1](20-memory-management.md) |
| E2257 | [14.4.1](14-interfaces.md) |
| E2258 | [13.1.1](13-properties-events.md), [14.4.1](14-interfaces.md), [14.5.2](14-interfaces.md) |
| E2259 | [14.4.1](14-interfaces.md) |
| E2261 | [13.1.1](13-properties-events.md), [14.4.1](14-interfaces.md) |
| E2264 | [14.2.2](14-interfaces.md), [14.4.1](14-interfaces.md) |
| E2265 | [14.4.1](14-interfaces.md) |
| E2267 | [1.1.2](01-program-structure.md), [6.1.2](06-routines.md), [6.3.1](06-routines.md), [6.3.2](06-routines.md) |
| E2268 | [6.2.5](06-routines.md) |
| E2271 | [13.1.3](13-properties-events.md) |
| E2276 | [1.1.3](01-program-structure.md) |
| E2279 | [1.3.2](01-program-structure.md) |
| E2280 | [1.1.1](01-program-structure.md), [1.3.2](01-program-structure.md), [1.3.3](01-program-structure.md), [1.3.8](01-program-structure.md), [6.10](06-routines.md), [B.2.1](B-lexical-grammar.md) |
| E2282 | [13.1.1](13-properties-events.md), [13.1.6](13-properties-events.md) |
| E2289 | [14.1.1](14-interfaces.md), [19.3.2](19-rtti-attributes.md), [19.3.6](19-rtti-attributes.md), [19.3.7](19-rtti-attributes.md) |
| E2291 | [5](05-statements.md), [11.5](11-classes.md), [11.6](11-classes.md), [14.2.1](14-interfaces.md), [14.2.2](14-interfaces.md), [14.4.1](14-interfaces.md), [15.1.5](15-class-mechanics-helpers.md) |
| E2294 | [12.1.1](12-inheritance-polymorphism.md), [15.3.1](15-class-mechanics-helpers.md) |
| E2295 | [11.6](11-classes.md), [15.3.1](15-class-mechanics-helpers.md) |
| E2301 | [6.3.1](06-routines.md), [6.3.2](06-routines.md) |
| E2351 | [9.3.1](09-records.md), [11.1.3](11-classes.md), [11.6](11-classes.md), [12.2.5](12-inheritance-polymorphism.md), [12.3.1](12-inheritance-polymorphism.md), [15.1.4](15-class-mechanics-helpers.md) |
| E2352 | [11.1.3](11-classes.md), [11.6](11-classes.md), [12.2.1](12-inheritance-polymorphism.md), [12.2.5](12-inheritance-polymorphism.md) |
| E2353 | [12.1.1](12-inheritance-polymorphism.md), [12.2.5](12-inheritance-polymorphism.md) |
| E2355 | [13.1.1](13-properties-events.md), [15.1.2](15-class-mechanics-helpers.md), [15.1.3](15-class-mechanics-helpers.md) |
| E2356 | [13.1.1](13-properties-events.md), [15.1.3](15-class-mechanics-helpers.md) |
| E2359 | [15.1.5](15-class-mechanics-helpers.md) |
| E2360 | [15.1.5](15-class-mechanics-helpers.md) |
| E2361 | [2.2.4](02-fundamental-types.md), [3.3.2](03-variables-constants.md), [6.3.3](06-routines.md), [11.2.1](11-classes.md) |
| E2362 | [3.3.2](03-variables-constants.md), [11.2.1](11-classes.md), [12.2.4](12-inheritance-polymorphism.md) |
| E2363 | C.4.23 |
| E2371 | [11.1.3](11-classes.md), [12.2.5](12-inheritance-polymorphism.md) |
| E2372 | [4.11](04-expressions-operators.md), [4.11.1](04-expressions-operators.md), [B.3](B-lexical-grammar.md) |
| E2375 | [9.2.1](09-records.md), [11](11-classes.md), [11.2.1](11-classes.md), [11.6](11-classes.md) |
| E2376 | [11.1.3](11-classes.md), [11.6](11-classes.md), [15.1.4](15-class-mechanics-helpers.md), [15.1.5](15-class-mechanics-helpers.md) |
| E2379 | [9.2.1](09-records.md), [11.6](11-classes.md) |
| E2382 | [6.3.3](06-routines.md), [11.3.1](11-classes.md), [11.5](11-classes.md), [16.4.1](16-generics.md) |
| E2383 | [12.2.5](12-inheritance-polymorphism.md) |
| E2393 | [9.3.1](09-records.md), [16.2.1](16-generics.md) |
| E2394 | [9.2.1](09-records.md), [9.2.2](09-records.md), [11.6](11-classes.md) |
| E2398 | [9.2.1](09-records.md), [11.3.3](11-classes.md), [11.6](11-classes.md), [15.1.1](15-class-mechanics-helpers.md) |
| E2412 | [8.2.3](08-arrays.md), [15.3.2](15-class-mechanics-helpers.md) |
| E2425 | [6.4.1](06-routines.md), [11.1.3](11-classes.md), [11.6](11-classes.md), [12.3.1](12-inheritance-polymorphism.md) |
| E2426 | [6.4.1](06-routines.md) |
| E2430 | [5.5.2](05-statements.md) |
| E2431 | [5.5.2](05-statements.md) |
| E2439 | [6.4.1](06-routines.md) |
| E2441 | [6.4.1](06-routines.md) |
| E2442 | [6.4.1](06-routines.md) |
| E2461 | [3.2.2](03-variables-constants.md) |
| E2463 | [13.1.1](13-properties-events.md) |
| E2465 | [9.2.1](09-records.md), [11.6](11-classes.md) |
| E2467 | [11.5](11-classes.md), [20.7.1](20-memory-management.md) |
| E2471 | [9.2.1](09-records.md), [9.2.2](09-records.md), [11.6](11-classes.md) |
| E2474 | [15.3.2](15-class-mechanics-helpers.md) |
| E2475 | [11.6](11-classes.md), [13.1.1](13-properties-events.md), [15.3.1](15-class-mechanics-helpers.md) |
| E2494 | [6.3.3](06-routines.md) |
| E2501 | [6.4.1](06-routines.md) |
| E2507 | [16.4.1](16-generics.md) |
| E2508 | [11.5](11-classes.md), [15.3.1](15-class-mechanics-helpers.md), [16.1.1](16-generics.md) |
| E2510 | [16.4.1](16-generics.md), [20.6.1](20-memory-management.md) |
| E2511 | [16.4.1](16-generics.md), [16.5.1](16-generics.md) |
| E2512 | [16.4.1](16-generics.md), [16.5.1](16-generics.md) |
| E2513 | [16.4.1](16-generics.md) |
| E2514 | [16.4.1](16-generics.md), [16.5.1](16-generics.md) |
| E2515 | [16.4.1](16-generics.md), [16.5.1](16-generics.md) |
| E2516 | [16.4.1](16-generics.md) |
| E2517 | [6.1.2](06-routines.md), [9.3.1](09-records.md) |
| E2518 | [9.3.1](09-records.md) |
| E2519 | [9.3.1](09-records.md), [9.3.2](09-records.md) |
| E2520 | [9.3.1](09-records.md) |
| E2521 | [9.3.1](09-records.md) |
| E2528 | [16.2.1](16-generics.md) |
| E2529 | [16.2.1](16-generics.md) |
| E2530 | [16.2.1](16-generics.md), [16.3.5](16-generics.md) |
| E2531 | [16.3.1](16-generics.md), [16.3.3](16-generics.md), [16.5.1](16-generics.md) |
| E2532 | [2.2.1](02-fundamental-types.md), [5](05-statements.md), [16.5.1](16-generics.md) |
| E2533 | [16.2.1](16-generics.md) |
| E2534 | [15.1.5](15-class-mechanics-helpers.md) |
| E2535 | [11.6](11-classes.md), [14.1.1](14-interfaces.md), [16.2.1](16-generics.md) |
| E2537 | [4.11](04-expressions-operators.md) |
| E2540 | [12.2.5](12-inheritance-polymorphism.md) |
| E2551 | [16.5.1](16-generics.md) |
| E2552 | [16.4.1](16-generics.md) |
| E2553 | [16.4.1](16-generics.md) |
| E2555 | [1.3.6](01-program-structure.md), [5.8.7](05-statements.md), [6.1.1](06-routines.md), [6.3.6](06-routines.md), [6.9](06-routines.md), [17.1.1](17-anonymous-methods.md), [17.3.1](17-anonymous-methods.md) |
| E2560 | [1.3.1](01-program-structure.md) |
| E2564 | [3.3.2](03-variables-constants.md) |
| E2565 | [19.3.2](19-rtti-attributes.md), [19.3.4](19-rtti-attributes.md), [19.3.7](19-rtti-attributes.md) |
| E2568 | [16.4.1](16-generics.md) |
| E2569 | [9.1.3](09-records.md), [16.1.1](16-generics.md), [20.3.1](20-memory-management.md) |
| E2572 | [19](19-rtti-attributes.md), [19.2.1](19-rtti-attributes.md) |
| E2573 | [9.1.2](09-records.md), [19.3.6](19-rtti-attributes.md) |
| E2574 | [2.5.1](02-fundamental-types.md), [8.1.1](08-arrays.md) |
| E2584 | [11.1.2](11-classes.md), [14.3.2](14-interfaces.md), [19.3.3](19-rtti-attributes.md), [20.6.1](20-memory-management.md) |
| E2589 | [15.3.1](15-class-mechanics-helpers.md) |
| E2594 | [16.1.1](16-generics.md) |
| E2598 | [11.6](11-classes.md), [15.1.5](15-class-mechanics-helpers.md), [15.3.1](15-class-mechanics-helpers.md) |
| E2599 | [5](05-statements.md), [11.1.2](11-classes.md), [11.1.3](11-classes.md), [11.6](11-classes.md), [13.1.1](13-properties-events.md), [15.3.1](15-class-mechanics-helpers.md) |
| E2601 | [11.5](11-classes.md) |
| E2602 | [11.5](11-classes.md) |
| E2603 | [16.4.1](16-generics.md) |
| E2607 | [6.3.3](06-routines.md) |
| E2609 | [19.2.1](19-rtti-attributes.md) |
| F2613 | [1.2.1](01-program-structure.md), [1.2.2](01-program-structure.md), [3.3.2](03-variables-constants.md), [11.5](11-classes.md), [B.12](B-lexical-grammar.md) |
| E2616 | [9.3.1](09-records.md), [9.4.1](09-records.md) |
| E2617 | [9.4.1](09-records.md) |
| E2618 | [9.4.1](09-records.md) |
| E2622 | [3.3.1](03-variables-constants.md), [3.3.2](03-variables-constants.md) |
| E2623 | [3.1.3](03-variables-constants.md), [8.2.2](08-arrays.md) |
| E2624 | [3.1.3](03-variables-constants.md), [5.5.2](05-statements.md), [8.2.2](08-arrays.md) |
| E2625 | [6.3.3](06-routines.md) |
| E2639 | [3.1.3](03-variables-constants.md) |
| E2640 | [9.3.1](09-records.md), [9.4.1](09-records.md), [9.4.2](09-records.md) |
| E2641 | [9.3.1](09-records.md), [9.4.1](09-records.md), [9.4.2](09-records.md) |
| E2644 | [9.4.1](09-records.md) |
| E2645 | [9.4.1](09-records.md) |
| E2651 | [9.1.3](09-records.md), [9.4.1](09-records.md), [20.3.1](20-memory-management.md) |
| E2652 | [9.4.1](09-records.md), [10.2.1](10-pointers-files.md), [20.3.1](20-memory-management.md) |
| E2657 | [B.6.3](B-lexical-grammar.md) |
| E2658 | [B.6.3](B-lexical-grammar.md) |
| E2665 | [16.4.1](16-generics.md) |
| E2666 | [16.4.1](16-generics.md) |
| E2668 | [9.4.1](09-records.md), [16.4.1](16-generics.md), [16.5.1](16-generics.md), [20.3.1](20-memory-management.md) |
| E2670 | [16.4.1](16-generics.md) |
| E2671 | [3.2.1](03-variables-constants.md), [7.4.1](07-strings.md), [8.2.3](08-arrays.md), [15.3.2](15-class-mechanics-helpers.md) |

---

## C.6 Open points

What the items leave open, in one place; the item has the detail. A message
1000+n is item C.2.(n+1), a message 1200+n item C.3.n; the items of the 2xxx
range are named.

**Messages never printed as a hint or warning** - the 4 printed only as
errors and the 46 not reproduced:

| Group | Messages | What is open |
|---|---|---|
| The number is an error, never a warning | 1026, 1027, 1030, 1038 | nothing: the identifier is accepted and changes nothing |
| Messages of other compilers (.NET, ARC, POSIX-hosted), class `obsolete` | W1041, W1042, W1051, W1052, W1053, W1069, W1070, H2368 (C.4.13), H2369 (C.4.14), H2384 (C.4.15), H2505 (C.4.24) | nothing for dcc32 and dcc64 37.0 |
| The shape is an error or silent in dcc 37.0, class `obsolete` | W1016, W1017, W1040, W1045, W1065, 2367 (C.4.12), 2421 (C.4.16), H2472 (C.4.23) | nothing: the item says what the compiler does instead |
| Build and linker messages | W1028, W1031, W1034, W1039, W1043, W1049, W1056, W1067, H2235 (C.4.7), H2596 (C.4.31), H2620 (C.4.32), 2566 (C.4.26), 2567 (C.4.27) | the condition that prints each |
| Source-class messages whose shape was not found | W1201, W1202, W1203, W1204, H2218 (C.4.5), H2440 (C.4.17), H2444 (C.4.19), H2456 (C.4.21), H2457 (C.4.22), H2578 (C.4.28), H2586 (C.4.29), H2593 (C.4.30), H2655 (C.4.33), H2656 (C.4.34) | the shape that prints each; the item says what was tried |

The text 2162 (`%s: %s`), which has no item, was not seen printed either.

**Points not determined in the messages that were printed:**

| Message | Item | Not determined |
|---|---|---|
| W1021, W1022 | C.2.22 | two constants compared; a constant written with a sign at the very left of the comparison |
| W1024 | C.2.25 | two constants folded |
| W1025 | C.2.26 | the feature names under C++ output other than the one listed |
| W1046 | C.2.47 | whether any type but a variant record is reported; the three slots of the text |
| W1047 | C.2.48 | whether the list of construct names is complete |
| W1057 | C.2.58 | the intrinsics other than those 7.3.2 lists |

**Points not determined for an error code:**

| Code | Section | Not determined |
|---|---|---|
| E2532 | 16.5.1 | where dcc ranks a generic overload whose type arguments do not infer against the other overloads - the conversions seen on each side of the line are listed there |
| E2511 - E2515, E2668 | 16.5.1 | nothing as to the code; WHICH overload's constraint is named when all fail is dcc's visiting order, recorded there and not a rule |

The position is recorded for every printed message - by its **Reported
at** row or by the default of C.1 - but W1025 (C.2.26), W1033 (C.2.34) and
the four numbers printed only as errors.
