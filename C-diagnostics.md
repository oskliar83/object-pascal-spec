# Appendix C - Hints, Warnings & the Error-Code Index

Every hint (`H`) and warning (`W`) the Delphi 13 compiler can print, taken
from the compiler itself: the message table of `dcc64370.dll` (the same
numbers and texts are in `dcc32370.dll`), the table of `{$WARN}`
identifiers in the same binary, and the option table of the MSBuild task that
maps each identifier to a `DCC_` property. Each item was then put to the
compiler; an item says what a handful of probes showed and lists what is
open. The full rule of a message belongs to the section that governs the
construct - the item links it - and is settled there, not here.

How the states are set (`{$WARNINGS}`, `{$HINTS}`, `{$WARN id
ON|OFF|ERROR|DEFAULT}`, `-W`, `-H`, the project properties) is
[1.3.6](01-program-structure.md). Errors are not catalogued one by one; C.5
indexes the error codes the chapters cite.

Provenance of every item: dcc64 37.0 (dcc32 37.0 where an item says so),
2026-11-27, PasTree local/warnings/catalog - `probes/*.txt` holds the
programs under the names an item cites, `results.tsv` the compiler's answers
for the six runs of each (default, `-W-`, `-H-`, `-W+id`, `-W-id`,
`-W^id`).

---

## C.1 The shape of the catalog

- **Numbers and letters.** A message has a number and a text; the letter is
  not part of the table for the messages whose severity can change. The table
  stores 101 texts with a neutral prefix: 1000-1079 and 1201-1208 (the
  warnings with an identifier) and a few of the 2xxx range. dcc prints `W`
  for a warning, `H` for a hint, `E` when the message is raised to an
  error and `F` when it is fatal - so `E1000` is W1000 under
  `{$WARN SYMBOL_DEPRECATED ERROR}`, with the same number and text. A tool
  comparing diagnostics must compare the number and treat the letter as the
  state.
- **Identifiers.** The binary holds 88 `{$WARN}` identifiers, in the order
  of the numbers: the n-th identifier governs message 1000+n (80 of them,
  1000-1079), the last eight (`XML_*`) govern 1201-1208. There is no other
  spelling: a number (`{$WARN 1000 ON}`, `{$WARN W1000 ON}`) and the
  MSBuild-only name `WIDENING_STRING_LOST` are `E1030`. Every one of the
  88 is accepted by `{$WARN}`, the dead ones included.
- **Hints have no identifier.** Every `H2xxx` is governed by `{$HINTS}`
  (`-H`) alone, and no warning setting touches it; the one hint with an
  identifier is `H1054`, the plain `{$MESSAGE}` (C.2.55).
- **MSBuild properties.** 77 identifiers have a property, named `DCC_` plus
  the identifier - with one exception, `DCC_WIDENING_STRING_LOST` for
  `CVT_WIDENING_STRING_LOST`. Eleven have none and can be set only in
  source or through `DCC_AdditionalSwitches`: `RLINK_WARNING`,
  `NON_PORTABLE_TYPECAST` and `UNSAFE_VOID_POINTER` (present in the
  build task's option table, absent from `CodeGear.Delphi.Targets`), and
  `LOST_EXTENDED_PRECISION`, `LNKDFM_NOTFOUND`, `MOBILE_DELPHI`,
  `OVERLOADING_ARRAY_PROPERTY`, `POINTER_CAST_NARROWER`,
  `POINTER_CAST_MIGRATION`, `POPOPT_WITH_NO_MATCHING`,
  `MISSING_POPOPT` (absent from both).
- **Defaults.** Probed where the message could be produced: a message that
  appears with no setting is on; one that appears only under `-W+id` is
  off. Off by default: W1046, W1047, W1048, W1059, W1060, W1066, W1068,
  W1071, W1072, W1076, W1077. The MSBuild option table agrees with the probes
  except for `COMBINING_SIGNED_UNSIGNED64` (W1073): the table says
  `false`, the compiler reports it with no setting.
- **Numbers that are errors.** Five numbers of the warning range are errors
  that no setting lowers: `E1012` (the narrow-target half of 1012),
  `E1025` under C++ output, `E1026`/`F1026`, `E1030` and `E1038`.
  Their identifiers exist and are accepted.
- **Classes.** `source` - decidable from the source text by a parser and an
  analyzer; `flow` - needs the compiler's data-flow analysis of a routine
  body; `codegen/linker/build` - depends on the build (packages, object and
  resource files, options) and is not decidable from one module's source;
  `obsolete` - not emitted by dcc 37.0 for Windows (leftovers of the .NET,
  POSIX-hosted and ARC compilers, or shapes that are errors or silent now).
- **Not in dcc 37.0.** W1080 (the `noreturn` warning of 13.1,
  [Appendix A](A-version-history.md)) is not in the 37.0 message table.

Counts: 130 table entries - 88 with an identifier (1000-1079, 1201-1208) and
42 of the 2xxx range (8 of those are errors or I/O failures, C.4); by class 82
source, 4 flow, 25 codegen/linker/build, 19 obsolete; 71 reproduced as a hint
or warning, 4 only as errors, 55 not reproduced.

---

## C.2 Warnings with an identifier (1000-1079)

### C.2.1 W1000 Symbol '%s' is deprecated%s

| | |
|---|---|
| **Text** | `Symbol '%s' is deprecated%s` |
| **`$WARN` id** | `SYMBOL_DEPRECATED` (`DCC_SYMBOL_DEPRECATED`) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [2.5.2](02-fundamental-types.md), [6.5.1](06-routines.md) |

A use of a symbol declared with the `deprecated` hint directive. One message
per use, at the use; a `deprecated 'text'` appends `: 'text'`. A type alias
declared deprecated warns at each use of the alias, the declaration of a
variable of it included.

```pascal
procedure F; deprecated 'use H';
begin end;
begin
  F;   // W1000 Symbol 'F' is deprecated: 'use H'
end.
```

The whole rule - which uses, the members of a deprecated type, the
declaring unit, the places that silence it, overloads, the second message of
a dispatched call - is [2.5.2](02-fundamental-types.md).

Open: nothing in the rule; a deprecated class operator, a `for ... in`
enumerator and a name in a `{$IF}` are reported by dcc and listed there as
not reproduced by PasTree.

*Probes:* w1000, zsrc.

### C.2.2 W1001 Symbol '%s' is specific to a library

| | |
|---|---|
| **Text** | `Symbol '%s' is specific to a library` |
| **`$WARN` id** | `SYMBOL_LIBRARY` (`DCC_SYMBOL_LIBRARY`) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [2.5.2](02-fundamental-types.md), [6.5.1](06-routines.md) |

A use of a symbol declared with the `library` hint directive. The directive is
the DECLARATION's where it follows a type (`T = procedure library;` marks T).
`procedure F; library;` does not parse (E2029) - a standalone routine's
heading does not take the word (it opens a library), while a METHOD's
does (`procedure LibM; virtual; library;`), and so do a type, a field, a
constant and a variable (`LibK = 1 library;`, `LibV: Integer library;`,
`end library;`). The rule of the use is [2.5.2](02-fundamental-types.md).

```pascal
type T = procedure library;
var X: T;   // W1001 Symbol 'T' is specific to a library
```


*Probes:* y1001, w1001, x1001b.

### C.2.3 W1002 Symbol '%s' is specific to a platform

| | |
|---|---|
| **Text** | `Symbol '%s' is specific to a platform` |
| **`$WARN` id** | `SYMBOL_PLATFORM` (`DCC_SYMBOL_PLATFORM`) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [2.5.2](02-fundamental-types.md), [6.5.1](06-routines.md) |

A use of a symbol declared with the `platform` hint directive.

```pascal
procedure F; platform;
begin end;
begin
  F;   // W1002 Symbol 'F' is specific to a platform
end.
```

The RTL carries many (`faReadOnly`, `GetMemoryManagerState`, `external ...
index` reports `Symbol 'INDEX'`), so this is the id projects switch off most
often. Every target compiler reports it alike. The rule of the use is
[2.5.2](02-fundamental-types.md).

*Probes:* w1002.

### C.2.4 W1003 Symbol '%s' is experimental

| | |
|---|---|
| **Text** | `Symbol '%s' is experimental` |
| **`$WARN` id** | `SYMBOL_EXPERIMENTAL` (`DCC_SYMBOL_EXPERIMENTAL`) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [2.5.2](02-fundamental-types.md), [6.5.1](06-routines.md) |

A use of a symbol declared with the `experimental` hint directive; the rule
of the use is [2.5.2](02-fundamental-types.md).

```pascal
procedure F; experimental;
begin end;
begin
  F;   // W1003 Symbol 'F' is experimental
end.
```

*Probes:* w1003.

### C.2.5 W1004 Unit '%s' is specific to a library

| | |
|---|---|
| **Text** | `Unit '%s' is specific to a library` |
| **`$WARN` id** | `UNIT_LIBRARY` (`DCC_UNIT_LIBRARY`) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [1.1.2](01-program-structure.md), [1.2.1](01-program-structure.md) |

A `uses` entry naming a unit whose heading carries `library`. Reported at the
entry, for every entry of every using module; the rule - which entries, the
name printed, the line and the state read - is
[1.2.1](01-program-structure.md).

```pascal
unit u library;   // in u.pas
uses u;           // W1004 Unit 'u' is specific to a library
```

*Probes:* w1004.

### C.2.6 W1005 Unit '%s' is specific to a platform

| | |
|---|---|
| **Text** | `Unit '%s' is specific to a platform` |
| **`$WARN` id** | `UNIT_PLATFORM` (`DCC_UNIT_PLATFORM`) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [1.1.2](01-program-structure.md), [1.2.1](01-program-structure.md) |

A `uses` entry naming a unit whose heading carries `platform`
([1.2.1](01-program-structure.md)).

```pascal
unit u platform;
uses u;   // W1005 Unit 'u' is specific to a platform
```

*Probes:* w1005.

### C.2.7 W1006 Unit '%s' is deprecated

| | |
|---|---|
| **Text** | `Unit '%s' is deprecated` |
| **`$WARN` id** | `UNIT_DEPRECATED` (`DCC_UNIT_DEPRECATED`) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [1.1.2](01-program-structure.md), [1.2.1](01-program-structure.md) |

A `uses` entry naming a unit whose heading carries `deprecated`.

```pascal
unit u deprecated;
uses u;   // W1006 Unit 'u' is deprecated
```

A `deprecated 'text'` on the heading is accepted and never printed. The
rule is [1.2.1](01-program-structure.md).

*Probes:* w1006.

### C.2.8 W1007 Unit '%s' is experimental

| | |
|---|---|
| **Text** | `Unit '%s' is experimental` |
| **`$WARN` id** | `UNIT_EXPERIMENTAL` (`DCC_UNIT_EXPERIMENTAL`) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [1.1.2](01-program-structure.md), [1.2.1](01-program-structure.md) |

A `uses` entry naming a unit whose heading carries `experimental`
([1.2.1](01-program-structure.md)).

```pascal
unit u experimental;
uses u;   // W1007 Unit 'u' is experimental
```

*Probes:* w1007.

### C.2.9 W1008 Integer and HRESULT interchanged

| | |
|---|---|
| **Text** | `Integer and HRESULT interchanged` |
| **`$WARN` id** | `HRESULT_COMPAT` (`DCC_HRESULT_COMPAT`) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [14.2.1](14-interfaces.md), [6.5.1](06-routines.md) |

A class method offered for an interface method where one is `safecall`
returning T and the other `stdcall` returning `HRESULT` with the result as an
`out` parameter. In the probed shape the warning stands at the class header
TOGETHER with `E2291 Missing implementation of interface method`, so it never
appeared alone. Assigning between `Integer` and `HRESULT` values is silent;
routines of the two result types through procedural types are E2010.

```pascal
type
  II = interface
    function A: Integer; safecall;
  end;
  TC = class(TInterfacedObject, II)   // W1008 + E2291
    function A(out R: Integer): HRESULT; stdcall;
  end;
```

Open: a shape that compiles with W1008 alone.

*Probes:* w1008a, y1008b.

### C.2.10 W1009 Redeclaration of '%s' hides a member in the base class

| | |
|---|---|
| **Text** | `Redeclaration of '%s' hides a member in the base class` |
| **`$WARN` id** | `HIDING_MEMBER` (`DCC_HIDING_MEMBER`) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [13.1.1](13-properties-events.md), [12.2.3](12-inheritance-polymorphism.md) |

A PROPERTY declared with a type whose name finds a visible inherited member
that is not a property - a field, class var, constant, nested type or method.
Every other pair is silent. The rule, the lookup (a helper in scope first,
invisible members passed over) and the position are
[13.1.1](13-properties-events.md).

```pascal
type
  TA = class
    procedure M;
  end;
  TB = class(TA)
    property M: Integer read F;   // W1009 Redeclaration of 'M' hides a member in the base class
  end;
```

*Probes:* w1009a, y1009b; PasTree probe-b2 b01-b07.

### C.2.11 W1010 Method '%s' hides virtual method of base type '%s'

| | |
|---|---|
| **Text** | `Method '%s' hides virtual method of base type '%s'` |
| **`$WARN` id** | `HIDDEN_VIRTUAL` (`DCC_HIDDEN_VIRTUAL`) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [12.2.3](12-inheritance-polymorphism.md), [12.2.1](12-inheritance-polymorphism.md) |

A method declared without `override` or `reintroduce` whose name finds, as
the nearest visible member of the ancestors, a virtual or dynamic method - by
name alone when that method is not overloaded, by its parameter types when it
is. The second slot names the class declaring it. The whole rule - helpers,
visibility, overloads, the type's name, the position - is
[12.2.3](12-inheritance-polymorphism.md).

```pascal
type
  TA = class
    procedure M; virtual;
  end;
  TB = class(TA)
    procedure M;   // W1010 Method 'M' hides virtual method of base type 'TA'
  end;
```

*Probes:* w1010; PasTree probe-b2 a01-a24.

### C.2.12 W1011 Text after final 'END.' - ignored by compiler

| | |
|---|---|
| **Text** | `Text after final 'END.' - ignored by compiler` |
| **`$WARN` id** | `GARBAGE` (`DCC_GARBAGE`) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [1.1.1](01-program-structure.md), [1.1.2](01-program-structure.md) |

Any token after the final `end.` of a module. Comments and directives are not
text.

```pascal
begin
end.
garbage   // W1011 Text after final 'END.' - ignored by compiler
```

The rule is stated in full in 1.1.1.

*Probes:* w1011.

### C.2.13 W1012 Constant expression violates subrange bounds

| | |
|---|---|
| **Text** | `Constant expression violates subrange bounds` |
| **`$WARN` id** | `BOUNDS_ERROR` (`DCC_BOUNDS_ERROR`) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [2.6.1](02-fundamental-types.md), [5.3.2](05-statements.md) |

A constant outside its ordinal target that dcc lets through: by the
constant's own size and the target's host - a 64-bit constant into a target
of 4 bytes or more that is no UInt64 (`I := 5000000000`, `C :=
-2147483649`, `C := Int64(-1)`), a Cardinal value into a signed target
that holds it read as an Integer (`I := 3000000000`, `Sh := $FFFFFFFF`).
Every other constant outside its target is the ERROR `E1012` with the same
text, which no setting changes: `-W-BOUNDS_ERROR` and `{$WARNINGS OFF}`
leave it standing. The id governs only the warning. A `case` label over a
64-bit selector is W1012 when it lies outside Integer (5.3.2).

```pascal
var I: Integer;
begin
  I := 3000000000;   // W1012 Constant expression violates subrange bounds
end.
```

2.6.1 states the split and the sites (the same at every place a constant
goes to a target); the row stands at the token after the constant.

Not settled: a constant expression folded with a UInt64 intermediate
(`dI64 := 18446744073709551615 + 0` is W1012 in dcc - the folding's own).

*Probes:* x1012w, w1012a, w1012b; probe-b4 lit, litarg, tconst, litcase, p1,
p2, n3.

### C.2.14 W1013 Constant 0 converted to NIL

| | |
|---|---|
| **Text** | `Constant 0 converted to NIL` |
| **`$WARN` id** | `ZERO_NIL_COMPAT` (`DCC_ZERO_NIL_COMPAT`) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [10.1.2](10-pointers-files.md), [2.6.1](02-fundamental-types.md) |

An integer constant written with literals alone that folds to 0, where a
pointer is expected: assigned to a `Pointer`, a typed pointer or a `PChar`,
or passed for such a parameter. For a class, an interface or a
procedural-type target it is E2010, and so is a named constant `K0 = 0`; in
a comparison (`P = 0`) E2015.

```pascal
var Q: Pointer;
begin
  Q := 0;   // W1013 Constant 0 converted to NIL
end.
```

10.1.2 states the rule; the row stands at the token after the constant.

*Probes:* w1013a; probe-b4 lit, litarg, n3, p1, p2.

### C.2.15 W1014 String constant truncated to fit STRING[%ld]

| | |
|---|---|
| **Text** | `String constant truncated to fit STRING[%ld]` |
| **`$WARN` id** | `STRING_CONST_TRUNCED` (`DCC_STRING_CONST_TRUNCED`) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [7.1.3](07-strings.md) |

A string constant longer than the `string[N]` it initializes or is assigned
to. The slot is N. 7.1.3 lists the sites (every place a constant converts to
the type) and what counts as the constant (a folded `+`, a true constant).

```pascal
var S: string[3];
begin
  S := 'abcdef';   // W1014 String constant truncated to fit STRING[3]
end.
```

*Probes:* w1014.

### C.2.16 W1015 FOR-Loop variable '%s' cannot be passed as var parameter

| | |
|---|---|
| **Text** | `FOR-Loop variable '%s' cannot be passed as var parameter` |
| **`$WARN` id** | `FOR_LOOP_VAR_VARPAR` (`DCC_FOR_LOOP_VAR_VARPAR`) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [5.5.1](05-statements.md), [6.2.2](06-routines.md) |

The control variable of an enclosing `for` or `for ... in` loop passed as a
`var`, `out` or untyped `var` argument inside the loop body - to any kind of
callee, a value of a procedural type and the compiler's own `FillChar`,
`Move`, `Val`, `BlockRead` / `BlockWrite`, `Initialize` / `Finalize`
included. One row per argument, at the token after it, where the setting is
read. The whole rule is 5.5.1's.

```pascal
for I := 1 to 3 do
  Q(I);   // Q(var X: Integer): W1015 FOR-Loop variable 'I' cannot be passed as var parameter
```

5.5.1 lists what is an error instead (assignment to the counter, E2081; the
counter for a `var` parameter of an OVERLOADED routine, E2250).

*Probes:* w1015; local/warnings/probe-b5 f01, g01, h01, h02.

### C.2.17 W1016 Typed constant '%s' passed as var parameter

| | |
|---|---|
| **Text** | `Typed constant '%s' passed as var parameter` |
| **`$WARN` id** | `TYPED_CONST_VARPAR` (`DCC_TYPED_CONST_VARPAR`) |
| **Default** | on per the MSBuild option table - not probed |
| **Class** | obsolete |
| **Repro** | not reproduced |
| **Governed by** | [3.2.2](03-variables-constants.md) |

Not emitted by dcc 37.0: under `{$J-}` a typed constant as a `var` argument is
`E2197`, under `{$J+}` it is silent.

*Probes:* w1016a, w1016b.

### C.2.18 W1017 Assignment to typed constant '%s'

| | |
|---|---|
| **Text** | `Assignment to typed constant '%s'` |
| **`$WARN` id** | `ASG_TO_TYPED_CONST` (`DCC_ASG_TO_TYPED_CONST`) |
| **Default** | on per the MSBuild option table - not probed |
| **Class** | obsolete |
| **Repro** | not reproduced |
| **Governed by** | [3.2.2](03-variables-constants.md) |

Not emitted by dcc 37.0: under `{$J-}` an assignment to a typed constant is
`E2064`, under `{$J+}` it is silent.

*Probes:* w1017a.

### C.2.19 W1018 Case label outside of range of case expression

| | |
|---|---|
| **Text** | `Case label outside of range of case expression` |
| **`$WARN` id** | `CASE_LABEL_RANGE` (`DCC_CASE_LABEL_RANGE`) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [5.3.2](05-statements.md) |

A case label outside a selector that is a SUBRANGE (`case R of 20:` for
`R: 1..10`; an enumeration value outside an enumeration subrange). It
comes beside `E1012` on the same line, so that program does not compile; a
label outside a whole `Byte` selector is E1012 alone. The one shape that
compiles: a 64-bit label over a subrange of a 4-byte host, W1012 for its
size and W1018 when its low 32 bits lie outside the subrange.

```pascal
type TX = 0..3000000000;
var X: TX;
begin
  case X of
    9223372036854775807: ;   // W1012 and W1018 Case label outside of range of case expression
  end;
end.
```

*Probes:* x1018b, w1018; probe-b4 litcase, litcaser, x18.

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
the setting. The row and the setting: the token after the counter. The whole
rule is 5.5.1's.

```pascal
var G: Integer;
procedure R;
begin
  for G := 1 to 3 do ;   // W1019 For loop control variable must be simple local variable
end;
```

*Probes:* w1019; local/warnings/probe-b5 f02, g02.

### C.2.21 W1020 Constructing instance of '%s' containing abstract method '%s.%s'

| | |
|---|---|
| **Text** | `Constructing instance of '%s' containing abstract method '%s.%s'` |
| **`$WARN` id** | `CONSTRUCTING_ABSTRACT` (`DCC_CONSTRUCTING_ABSTRACT`) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [12.2.4](12-inheritance-polymorphism.md), [11.3.1](11-classes.md) |

A constructor call through a class NAME - not a class reference, `inherited`,
`Self` or a type parameter - one row per abstract method the class's NAME
lookup still finds abstract. Slots: the class constructed, then the class and
method that are abstract. Reported at the token after the call. The rule is
[12.2.4](12-inheritance-polymorphism.md).

```pascal
type
  TA = class
    procedure M; virtual; abstract;
  end;
begin
  TA.Create.Free;   // W1020 Constructing instance of 'TA' containing abstract method 'TA.M'
end.
```

*Probes:* w1020; PasTree probe-b2 d01-d06.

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
value of the operand's host type: `B > 255`, `B < 0`, `B = 300` for a
Byte, `C < 0` for a Cardinal, `I > MaxInt`. The host, not the subrange
(`Su > 9` of a `0..9` is silent, `Su > 127` warns); never with a 64-bit
operand, an enumeration, a character or a Boolean.

```pascal
var B: Byte;
begin
  if B > 255 then ;   // W1021 Comparison always evaluates to False
end.
```

4.5 states the rule (the host's values, the constant on either side, typed
constants, operators' values); the row stands at the token after the right
operand.

Not settled: two constants compared, and a constant written with a sign at
the very left of the comparison.

*Probes:* w1021; probe-b4 lcmp_*, rcmp_*, bcmp_lt, a1, n3.

### C.2.23 W1022 Comparison always evaluates to True

| | |
|---|---|
| **Text** | `Comparison always evaluates to True` |
| **`$WARN` id** | `COMPARISON_TRUE` (`DCC_COMPARISON_TRUE`) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [4.5](04-expressions-operators.md) |

The same test deciding True: `B >= 0`, `B <= 255`, `B <> 300`, `C >= 0`,
`I >= Low(Integer)`, `X3 >= 0` of a `0..300`.

```pascal
var C: Cardinal;
begin
  if C >= 0 then ;   // W1022 Comparison always evaluates to True
end.
```

*Probes:* w1022; probe-b4 lcmp_*, rcmp_*, a1, n3.

### C.2.24 W1023 Comparing signed and unsigned types - widened both operands

| | |
|---|---|
| **Text** | `Comparing signed and unsigned types - widened both operands` |
| **`$WARN` id** | `COMPARING_SIGNED_UNSIGNED` (`DCC_COMPARING_SIGNED_UNSIGNED`) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [4.5](04-expressions-operators.md), [4.2.1](04-expressions-operators.md) |

A comparison (any of the six) whose operands are an unsigned host and an
operand that can be negative in a host no larger: `Integer` with
`Cardinal`, but also `ShortInt` with `Byte`, `SmallInt` with `Word`,
`SmallInt` with `Cardinal` - not `SmallInt` with `Byte` or `Integer`
with `Word`, and nothing with a 64-bit operand.

```pascal
var I: Integer; C: Cardinal;
begin
  if I > C then ;   // W1023 Comparing signed and unsigned types - widened both operands
end.
```

4.5 states the rule: subranges by their host, operators by what they
compute in, constants that adapt, NativeInt / NativeUInt per target. The
row stands at the token after the right operand.

*Probes:* w1023; probe-b4 cmp_* (43 types against each other, six
operators, dcc64 and dcc32), lcmp_*, rcmp_*, n1.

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
less that can be negative (the result is Int64); `or` / `xor` over an
unsigned host and an operand that can be negative in a host no larger (the
comparison's rule: `Sh or B` too). `and` and the shifts never.

```pascal
var I: Integer; C: Cardinal; L: Int64;
begin
  L := I + C;   // W1024 Combining signed and unsigned types - widened both operands
end.
```

4.2.1 states the rule and the result types; the row stands at the token
after the right operand.

Not settled: two constants folded (`-1 + 4294967295` is W1024).

*Probes:* w1024; probe-b4 op_*, lop_*, rop_*, n1.

### C.2.26 W1025 Unsupported language feature: '%s'

| | |
|---|---|
| **Text** | `Unsupported language feature: '%s'` |
| **`$WARN` id** | `UNSUPPORTED_CONSTRUCT` (`DCC_UNSUPPORTED_CONSTRUCT`) |
| **Default** | an error in every probed shape; the id changes nothing |
| **Class** | source |
| **Repro** | verified as an error only |
| **Governed by** | [19.3.2](19-rtti-attributes.md), [6.7.1](06-routines.md) |

Two shapes met. (a) With UNKNOWN_CUSTOM_ATTRIBUTE switched OFF an unresolved
attribute is reported as `W1025 Unsupported language feature: 'custom
attribute'` instead of W1074 - so switching W1074 off does not silence the
line. (b) Under C++ output (`-JPHNE`) `external 'k.dll' index 5` is the ERROR
`E1025 Unsupported language feature: 'import of DLL symbol by ordinal'`, which
the id does not govern.

```pascal
{$WARN UNKNOWN_CUSTOM_ATTRIBUTE OFF}
type
  [Foo]   // W1025 Unsupported language feature: 'custom attribute'
  TA = class end;
```

Open: the other feature names dcc reports under C++ output.

*Probes:* w1074, w1025a.

### C.2.27 W1026 File not found: '%s'

| | |
|---|---|
| **Text** | `File not found: '%s'` |
| **`$WARN` id** | `FILE_OPEN` (`DCC_FILE_OPEN`) |
| **Default** | an error in every probed shape; the id changes nothing |
| **Class** | codegen/linker/build |
| **Repro** | verified as an error only |
| **Governed by** | [1.3.1](01-program-structure.md), [1.3.3](01-program-structure.md) |

A file named by a directive that is not found. Never a warning in the probes:
`{$R nofile.res}` and `{$L nofile.obj}` are `E1026`, `{$I nofile.inc}` is
`F1026`; the id changes none of them.

```pascal
{$R nofile.res}   // E1026 File not found: 'nofile.res'
```

*Probes:* w1026a..d, w1067.

### C.2.28 F1027 Unit not found: '%s' or binary equivalents (%s)

| | |
|---|---|
| **Text** | `Unit not found: '%s' or binary equivalents (%s)` |
| **`$WARN` id** | `FILE_OPEN_UNITSRC` (`DCC_FILE_OPEN_UNITSRC`) |
| **Default** | on per the MSBuild option table - not probed |
| **Class** | codegen/linker/build |
| **Repro** | not reproduced |
| **Governed by** | [1.2.1](01-program-structure.md) |

The id FILE_OPEN_UNITSRC has no warning text: number 1027 is `F1027 Unit not
found: '%s' or binary equivalents (%s)`, raised for a missing System unit; a
missing unit of a `uses` clause is `F2613`.

*Probes:* w1027, w1039.

### C.2.29 W1028 Bad global symbol definition: '%s' in object file '%s'

| | |
|---|---|
| **Text** | `Bad global symbol definition: '%s' in object file '%s'` |
| **`$WARN` id** | `BAD_GLOBAL_SYMBOL` (`DCC_BAD_GLOBAL_SYMBOL`) |
| **Default** | on per the MSBuild option table - not probed |
| **Class** | codegen/linker/build |
| **Repro** | not reproduced |
| **Governed by** | [6.7.1](06-routines.md) |

An object file linked with `{$L}` defines a global symbol badly. Linker-side;
not probed.

### C.2.30 W1029 Duplicate %s '%s' with identical parameters will be inaccessible from ...

| | |
|---|---|
| **Text** | `Duplicate %s '%s' with identical parameters will be inaccessible from C++` |
| **`$WARN` id** | `DUPLICATE_CTOR_DTOR` (`DCC_DUPLICATE_CTOR_DTOR`) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [11.3.1](11-classes.md) |

Two constructors of one class or record with identical parameter lists and
different names, or a second destructor, in a type of a unit's INTERFACE
section. dcc64 reports it with or without C++ output; dcc32 and the
compilers of the other platforms under C++ output alone (the first probes
sat in a program, which is silent everywhere). Reported when the unit is
complete, on the line after the file's last. The rule is
[11.3.1](11-classes.md).

```pascal
unit U;
interface
type
  TA = class
    constructor Create(A: Integer);
    constructor CreateB(A: Integer);   // W1029 Duplicate constructor 'TA.CreateB' with identical parameters will be inaccessible from C++
  end;
```

Under `-JPHNE` dcc repeats the line five times.

*Probes:* w1029, w1029b; PasTree probe-b2 g01-g05.

### C.2.31 W1030 Invalid compiler directive: '%s'

| | |
|---|---|
| **Text** | `Invalid compiler directive: '%s'` |
| **`$WARN` id** | `INVALID_DIRECTIVE` (`DCC_INVALID_DIRECTIVE`) |
| **Default** | an error in every probed shape; the id changes nothing |
| **Class** | source |
| **Repro** | verified as an error only |
| **Governed by** | [1.3.1](01-program-structure.md), [1.3.2](01-program-structure.md) |

An unknown directive name, an invalid directive argument, an unknown `{$WARN}`
identifier, a hint directive in a wrong position. An ERROR (`E1030`) in every
probed shape; the id INVALID_DIRECTIVE is accepted by `{$WARN}` and changes
nothing.

```pascal
{$FOOBAR}   // E1030 Invalid compiler directive: 'FOOBAR'
```

The chapters cite E1030 at each directive; see the index in C.5.

*Probes:* w1030a, w1030b, x1030c, zids.

### C.2.32 W1031 Package '%s' will not be written to disk because -J option is enabled

| | |
|---|---|
| **Text** | `Package '%s' will not be written to disk because -J option is enabled` |
| **`$WARN` id** | `PACKAGE_NO_LINK` (`DCC_PACKAGE_NO_LINK`) |
| **Default** | on per the MSBuild option table - not probed |
| **Class** | codegen/linker/build |
| **Repro** | not reproduced |
| **Governed by** | [1.1.3](01-program-structure.md) |

A package compiled with `-J`. Not reproduced (`dcc64 -JPHNE pk.dpk` is
silent).

*Probes:* w1031.

### C.2.33 W1032 Exported package threadvar '%s.%s' cannot be used outside of this pack...

| | |
|---|---|
| **Text** | `Exported package threadvar '%s.%s' cannot be used outside of this package` |
| **`$WARN` id** | `PACKAGED_THREADVAR` (`DCC_PACKAGED_THREADVAR`) |
| **Default** | on |
| **Class** | codegen/linker/build |
| **Repro** | verified |
| **Governed by** | [3.1.5](03-variables-constants.md), [1.1.3](01-program-structure.md) |

A `threadvar` declared in the interface of a unit contained in a package.
Reported at the end of the package source.

```pascal
unit u;
interface
threadvar T: Integer;   // in package pk: W1032 Exported package threadvar 'u.T' cannot be used outside of this package
```

*Probes:* w1032.

### C.2.34 W1033 Unit '%s' implicitly imported into package '%s'

| | |
|---|---|
| **Text** | `Unit '%s' implicitly imported into package '%s'` |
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

*Probes:* w1033.

### C.2.35 W1034 $HPPEMIT '%s' ignored

| | |
|---|---|
| **Text** | `$HPPEMIT '%s' ignored` |
| **`$WARN` id** | `HPPEMIT_IGNORED` (`DCC_HPPEMIT_IGNORED`) |
| **Default** | on per the MSBuild option table - not probed |
| **Class** | codegen/linker/build |
| **Repro** | not reproduced |
| **Governed by** | [1.3.1](01-program-structure.md) |

`{$HPPEMIT}` where it cannot be honoured. Not reproduced (programs, libraries,
implementation sections, routine bodies, with and without `-JPHNE`).

*Probes:* w1034a, w1034b, y1034.

### C.2.36 W1035 Return value of function '%s' might be undefined

| | |
|---|---|
| **Text** | `Return value of function '%s' might be undefined` |
| **`$WARN` id** | `NO_RETVAL` (`DCC_NO_RETVAL`) |
| **Default** | on |
| **Class** | flow |
| **Repro** | verified |
| **Governed by** | [5.8.5](05-statements.md), [6.8](06-routines.md) |

A function with a way to an exit - its end, an `Exit` with no value - on
which `Result` (or the function name) is not assigned, or that reads
`Result` before assigning it. Reported at the token after the function's
closing `end`. The rule is [5.8](05-statements.md): which result types
(the simple ones; never a string, a record, a method pointer), which ways
count (not one ending in `raise` or a `noreturn` call), a `case` over
every value of an enumeration (it still warns).

```pascal
function G(B: Boolean): Integer;
begin
  if B then Result := 1;
end;   // W1035 Return value of function 'G' might be undefined
```

*Probes:* w1035; PasTree local/warnings/probe-b8 c01, a04, a06.

### C.2.37 W1036 Variable '%s' might not have been initialized

| | |
|---|---|
| **Text** | `Variable '%s' might not have been initialized` |
| **`$WARN` id** | `USE_BEFORE_DEF` (`DCC_USE_BEFORE_DEF`) |
| **Default** | on |
| **Class** | flow |
| **Repro** | verified |
| **Governed by** | [5.8.4](05-statements.md), [5.8.1](05-statements.md) |

A read of a variable on a way where it has not been assigned. One row per
variable, at the line its first such reading statement begins on. The rule
is [5.8](05-statements.md): the variables judged (locals of a simple type;
a unit's or program's variable used in one initialization / finalization /
main part only; never one whose address is taken anywhere in the body), the
ways through `if` / `case` / loops / `try`, the row at the routine's
`end` line for a `case` over every value of an enumeration.

```pascal
procedure Q;
var I, J: Integer;
begin
  J := I;   // W1036 Variable 'I' might not have been initialized
end;
```

*Probes:* w1036; PasTree local/warnings/probe-b8 a01 - a06, f01, f02.

### C.2.38 W1037 FOR-Loop variable '%s' may be undefined after loop

| | |
|---|---|
| **Text** | `FOR-Loop variable '%s' may be undefined after loop` |
| **`$WARN` id** | `FOR_LOOP_VAR_UNDEF` (`DCC_FOR_LOOP_VAR_UNDEF`) |
| **Default** | on |
| **Class** | flow |
| **Repro** | verified |
| **Governed by** | [5.8.6](05-statements.md), [5.5.1](05-statements.md) |

A read of a `for` control variable after its loop, with no assignment in
between and no `Break` in the loop's body ([5.8.6](05-statements.md): an
`Exit`, a `Continue` and an inner loop's `Break` do not silence it; the
element variable of a `for .. in` takes W1036 instead).

```pascal
for I := 1 to 3 do ;
Writeln(I);   // W1037 FOR-Loop variable 'I' may be undefined after loop
```

*Probes:* PasTree local/warnings/probe-b8 a03, a05 W07 - W21.

*Probes:* w1037.

### C.2.39 E1038 Unit identifier '%s' does not match file name

| | |
|---|---|
| **Text** | `Unit identifier '%s' does not match file name` |
| **`$WARN` id** | `UNIT_NAME_MISMATCH` (`DCC_UNIT_NAME_MISMATCH`) |
| **Default** | an error in every probed shape; the id changes nothing |
| **Class** | source |
| **Repro** | verified as an error only |
| **Governed by** | [1.1.2](01-program-structure.md) |

Number 1038 is the ERROR `E1038 Unit identifier '%s' does not match file
name`; the id UNIT_NAME_MISMATCH changes nothing. A case difference between
the name and the file is silent. A `uses foo in 'u.pas'` whose file declares
another unit is `F2085 Unit name mismatch`.

```pascal
unit other;   // in u.pas: E1038 Unit identifier 'other' does not match file name
```

*Probes:* w1038, w1038b, h2085.

### C.2.40 W1039 No configuration files found

| | |
|---|---|
| **Text** | `No configuration files found` |
| **`$WARN` id** | `NO_CFG_FILE_FOUND` (`DCC_NO_CFG_FILE_FOUND`) |
| **Default** | on per the MSBuild option table - not probed |
| **Class** | codegen/linker/build |
| **Repro** | not reproduced |
| **Governed by** | [1.3.1](01-program-structure.md) |

No configuration file found. Not reproduced (`--no-config` only loses the
library path).

*Probes:* w1039, x1039b.

### C.2.41 W1040 Implicit use of Variants unit

| | |
|---|---|
| **Text** | `Implicit use of Variants unit` |
| **`$WARN` id** | `IMPLICIT_VARIANTS` (`DCC_IMPLICIT_VARIANTS`) |
| **Default** | on per the MSBuild option table - not probed |
| **Class** | obsolete |
| **Repro** | not reproduced |
| **Governed by** | [2.6.1](02-fundamental-types.md) |

Not emitted by dcc 37.0: Variant operations compile silently without
`Variants` in the uses clause.

*Probes:* w1040, x1040b.

### C.2.42 W1041 Error converting Unicode char to locale charset. String truncated. Is ...

| | |
|---|---|
| **Text** | `Error converting Unicode char to locale charset. String truncated. Is your LANG environment variable set correctly?` |
| **`$WARN` id** | `UNICODE_TO_LOCALE` (`DCC_UNICODE_TO_LOCALE`) |
| **Default** | on per the MSBuild option table - not probed |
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
| **Default** | on per the MSBuild option table - not probed |
| **Class** | obsolete |
| **Repro** | not reproduced |
| **Governed by** | [B.1](B-lexical-grammar.md) |

As 1041, the opposite direction.

### C.2.44 W1043 Imagebase $%X is not a multiple of 64k. Rounding down to $%X

| | |
|---|---|
| **Text** | `Imagebase $%X is not a multiple of 64k.  Rounding down to $%X` |
| **`$WARN` id** | `IMAGEBASE_MULTIPLE` (`DCC_IMAGEBASE_MULTIPLE`) |
| **Default** | on per the MSBuild option table - not probed |
| **Class** | codegen/linker/build |
| **Repro** | not reproduced |
| **Governed by** | [1.3.1](01-program-structure.md) |

An image base that is not a multiple of 64K. Not reproduced: `{$IMAGEBASE
$00401234}` and `-K00401234` are silent on dcc32 and dcc64.

*Probes:* w1043a, w1043b, x1043c.

### C.2.45 W1044 Suspicious typecast of %s to %s

| | |
|---|---|
| **Text** | `Suspicious typecast of %s to %s` |
| **`$WARN` id** | `SUSPICIOUS_TYPECAST` (`DCC_SUSPICIOUS_TYPECAST`) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [7.3.2](07-strings.md), [4.10](04-expressions-operators.md) |

A cast of a string to the pointer type of the OTHER character width:
`PAnsiChar(UnicodeString)`, `PWideChar(AnsiString)`, `PAnsiChar(WideString)`.
The slots are the source type and the cast's type as written (`string`,
`PWideChar` for `PChar`).

```pascal
var S: string; X: PAnsiChar;
begin
  X := PAnsiChar(S);   // W1044 Suspicious typecast of string to PAnsiChar
end.
```

*Probes:* w1044.

### C.2.46 W1045 Property declaration references ancestor private '%s.%s'

| | |
|---|---|
| **Text** | `Property declaration references ancestor private '%s.%s'` |
| **`$WARN` id** | `PRIVATE_PROPACCESSOR` (`DCC_PRIVATE_PROPACCESSOR`) |
| **Default** | on per the MSBuild option table - not probed |
| **Class** | obsolete |
| **Repro** | not reproduced |
| **Governed by** | [13.1.1](13-properties-events.md), [11.2.1](11-classes.md) |

Not emitted by dcc 37.0: a property naming an ancestor's private member from
another unit, or a strict private one, is `E2168`.

*Probes:* w1045a, w1045b.

### C.2.47 W1046 Unsafe type '%s%s%s'

| | |
|---|---|
| **Text** | `Unsafe type '%s%s%s'` |
| **`$WARN` id** | `UNSAFE_TYPE` (`DCC_UNSAFE_TYPE`) |
| **Default** | off |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [9.1.3](09-records.md), [10.1.1](10-pointers-files.md) |

Off by default (a leftover of the .NET compiler). With the id on: a
declaration of a type the managed world called unsafe. Probed: a variant
record (`Unsafe type 'TR'`). Pointer types, `PChar`, `file of`, `Real48` and
old-style objects declared in the same probe were silent.

```pascal
{$WARN UNSAFE_TYPE ON}
type
  TR = record   // W1046 Unsafe type 'TR'
    case Integer of
      0: (A: Integer);
      1: (B: Single);
  end;
```

Every record with a variant part and nothing else that was probed: the
name is the type's, ``TG`1`` for a generic one, `<anonymous record>` for one
written in place. At the `case`, where the setting is read (9.1.3).

*Probes:* w1046; local/warnings/probe-b7 n02, p01.

### C.2.48 W1047 Unsafe code '%s'

| | |
|---|---|
| **Text** | `Unsafe code '%s'` |
| **`$WARN` id** | `UNSAFE_CODE` (`DCC_UNSAFE_CODE`) |
| **Default** | off |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [4.8](04-expressions-operators.md), [10.1.3](10-pointers-files.md), [6.10](06-routines.md) |

Off by default. With the id on: each use of a construct from a fixed list,
named in the slot - `absolute`, `ASM`, `@ operator`, `^ operator`, `GetMem`,
`FreeMem`, `Addr`, `String index to var param`. `Inc` of a pointer, `Move`,
`FillChar`, `New` and `Dispose` were silent.

```pascal
{$WARN UNSAFE_CODE ON}
P := @I;   // W1047 Unsafe code '@ operator'
```

More of the list (local/warnings/probe-b7 n01, n02): `ReallocMem` and `Ptr`
are named too; `@` of a routine (`@Proc`, `@TCls.ClassName`), an implicit
dereference (`PR.A`, `PC[1]`), `New` / `Dispose`, `Inc` / `Dec` of a
pointer, `Move` / `FillChar` of a plain variable and a `PChar(S)` cast are
silent. `String index to var param` is an element of a LONG string for a
`var`, `out`, untyped `var` or untyped `const` parameter (`FillChar(S[1],
..)`, `Move(S[1], ..)`); a ShortString's element and a `const` Char
parameter are silent. Where each is read: `absolute` at that word, `ASM`
at the `asm`, `@` at the token after its operand, `^` at the token after
it, the routines at the token after their name, the string index at the
token after the argument. Two `^` in one statement gave ONE row - the
rule of the repeats was not found, and the message is not implemented in
PasTree.

*Probes:* w1047; local/warnings/probe-b7 n01, n02.

### C.2.49 W1048 Unsafe typecast of '%s' to '%s'

| | |
|---|---|
| **Text** | `Unsafe typecast of '%s' to '%s'` |
| **`$WARN` id** | `UNSAFE_CAST` (`DCC_UNSAFE_CAST`) |
| **Default** | off |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [4.10](04-expressions-operators.md), [12.4.1](12-inheritance-polymorphism.md) |

Off by default. With the id on: a hard cast between a class INSTANCE and a
pointer, a class reference or a whole number of a pointer's size
(`NativeInt(O)`, `TObject(P)`, `Pointer(O)`, `TClass(O)`), and a cast to
an unrelated class. Casts along one line of descent and a class reference
against a pointer are silent. A type of another unit is named with its
unit (`'System.Classes.TStrings'`), which no other cast warning does. The
rule, the naming and the rows with no cast written are 4.10's.

```pascal
{$WARN UNSAFE_CAST ON}
P := Pointer(O);   // W1048 Unsafe typecast of 'TObject' to 'Pointer'
P := Pointer(SL);  // W1048 Unsafe typecast of 'System.Classes.TStrings' to 'Pointer'
```

*Probes:* w1048; local/warnings/probe-b7 k01, k02, k03, p01.

### C.2.50 W1049 value '%s' for option %s was truncated

| | |
|---|---|
| **Text** | `value '%s' for option %s was truncated` |
| **`$WARN` id** | `OPTION_TRUNCATED` (`DCC_OPTION_TRUNCATED`) |
| **Default** | on per the MSBuild option table - not probed |
| **Class** | codegen/linker/build |
| **Repro** | not reproduced |
| **Governed by** | [1.3.1](01-program-structure.md) |

A directive or option value that is truncated. Not reproduced (stack sizes, PE
versions and flags, a long description).

*Probes:* w1049a, w1049b, y1049.

### C.2.51 W1050 WideChar reduced to byte char in set expressions. Consider using 'Char...

| | |
|---|---|
| **Text** | `WideChar reduced to byte char in set expressions.  Consider using 'CharInSet' function in 'SysUtils' unit.` |
| **`$WARN` id** | `WIDECHAR_REDUCED` (`DCC_WIDECHAR_REDUCED`) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [2.4](02-fundamental-types.md), [4.6](04-expressions-operators.md) |

A set whose base is `Char`/`WideChar` or a subrange of it: a `set of Char`
type, or a set constructor of character elements as the right operand of `in`
with a `Char` left operand. 2.4 states the rule.

```pascal
var C: Char;
begin
  if C in ['a'..'z'] then ;   // W1050 WideChar reduced to byte char in set expressions.  Consider using 'CharInSet' function in 'SysUtils' unit.
end.
```

*Probes:* w1050.

### C.2.52 W1051 Duplicate symbol names in namespace. Using '%s.%s' found in %s. Ignori...

| | |
|---|---|
| **Text** | `Duplicate symbol names in namespace.  Using '%s.%s' found in %s.  Ignoring duplicate in %s` |
| **`$WARN` id** | `DUPLICATES_IGNORED` (`DCC_DUPLICATES_IGNORED`) |
| **Default** | on per the MSBuild option table - not probed |
| **Class** | obsolete |
| **Repro** | not reproduced |
| **Governed by** | [1.2.2](01-program-structure.md) |

.NET compiler only.

### C.2.53 W1052 Can't find System.Runtime.CompilerServices.RunClassConstructor. Unit i...

| | |
|---|---|
| **Text** | `Can't find System.Runtime.CompilerServices.RunClassConstructor.  Unit initialization order will not follow uses clause order` |
| **`$WARN` id** | `UNIT_INIT_SEQ` (`DCC_UNIT_INIT_SEQ`) |
| **Default** | on per the MSBuild option table - not probed |
| **Class** | obsolete |
| **Repro** | not reproduced |
| **Governed by** | [1.2.4](01-program-structure.md) |

.NET compiler only.

### C.2.54 W1053 Local PInvoke code has not been made because external routine '%s' in ...

| | |
|---|---|
| **Text** | `Local PInvoke code has not been made because external routine '%s' in package '%s' is defined using package local types in its custom attributes` |
| **`$WARN` id** | `LOCAL_PINVOKE` (`DCC_LOCAL_PINVOKE`) |
| **Default** | on per the MSBuild option table - not probed |
| **Class** | obsolete |
| **Repro** | not reproduced |
| **Governed by** | [6.7.1](06-routines.md) |

.NET compiler only.

### C.2.55 W1054 %s

| | |
|---|---|
| **Text** | `%s` |
| **`$WARN` id** | `MESSAGE_DIRECTIVE` (`DCC_MESSAGE_DIRECTIVE`) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [1.3.6](01-program-structure.md) |

The text of `{$MESSAGE}`. The number is 1054 for every kind and the letter
follows the kind: `{$MESSAGE 't'}` and `{$MESSAGE HINT 't'}` are `H1054` (a
HINT with a 1xxx number), `WARN` is `W1054`, `ERROR` `E1054`, `FATAL` `F1054`.
MESSAGE_DIRECTIVE OFF removes both the hint and the warning; MESSAGE_DIRECTIVE
ERROR raises the warning only; `-H-` removes the hint, `-W-` the warning.

```pascal
{$MESSAGE WARN 'a warning'}   // W1054 a warning
{$MESSAGE 'plain'}            // H1054 plain
```

1.3.6 states the directive.

*Probes:* w1054, w1054f.

### C.2.56 W1055 PUBLISHED caused RTTI ($M+) to be added to type '%s'

| | |
|---|---|
| **Text** | `PUBLISHED caused RTTI ($M+) to be added to type '%s'` |
| **`$WARN` id** | `TYPEINFO_IMPLICITLY_ADDED` (`DCC_TYPEINFO_IMPLICITLY_ADDED`) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [13.2.1](13-properties-events.md), [19.1.1](19-rtti-attributes.md) |

A class with a `published` section whose `{$M}` flag is off and whose
ancestors have no RTTI either. Reported once, at the first `published`.
[13.2.1](13-properties-events.md) states the rule, the token whose `{$M}`
state is the class's flag, and the name (a generic by its arity).

```pascal
type
  TA = class
  published          // W1055 PUBLISHED caused RTTI ($M+) to be added to type 'TA'
    procedure M;
  end;
```

*Probes:* w1055; PasTree probe-b2 c01-c09.

### C.2.57 W1056 %s%s%s

| | |
|---|---|
| **Text** | `%s%s%s` |
| **`$WARN` id** | `RLINK_WARNING` (no MSBuild property) |
| **Default** | on per the MSBuild option table - not probed |
| **Class** | codegen/linker/build |
| **Repro** | not reproduced |
| **Governed by** | [1.3.1](01-program-structure.md) |

The id RLINK_WARNING and the format `%s%s%s` exist, but the resource linker's
complaint about a duplicate resource arrived in the probe as a HINT numbered
2161: `H2161 Warning: Duplicate resource:  Type 10 (RCDATA), ID FOO; ...`.
`-W-RLINK_WARNING` does not remove it; `-H-` does.

See H2161 in C.3.

*Probes:* w1056a.

### C.2.58 W1057 Implicit string cast from '%s' to '%s'

| | |
|---|---|
| **Text** | `Implicit string cast from '%s' to '%s'` |
| **`$WARN` id** | `IMPLICIT_STRING_CAST` (`DCC_IMPLICIT_STRING_CAST`) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [7.3.2](07-strings.md) |

An implicit conversion from an `AnsiString` (any code page, `ShortString`,
`AnsiChar` data) to a UTF-16 string type where an expression of the wider type
is expected: assignment, argument, operand. The slots are the two type names
as dcc names them (`string` for UnicodeString; a `type AnsiString(N)` by its
own name).

```pascal
var A: AnsiString; S: string;
begin
  S := A;   // W1057 Implicit string cast from 'AnsiString' to 'string'
end.
```

7.3.2 states the rule - the classes, the matrix, the names, the sites, the
compiler code page two 1-byte strings are compared by, constants - and 4.7
the operands of `+` and of a comparison; the row stands at the token after
the converted expression (1.3.6). Open: the operands of a record's own
operators and the elements of a `[...]` for a dynamic array were probed (they
convert like arguments) but not every intrinsic was (`Insert`, `Str`,
`Val`, `Concat` are in 7.3.2's probes).

*Probes:* w1057.

### C.2.59 W1058 Implicit string cast with potential data loss from '%s' to '%s'

| | |
|---|---|
| **Text** | `Implicit string cast with potential data loss from '%s' to '%s'` |
| **`$WARN` id** | `IMPLICIT_STRING_CAST_LOSS` (`DCC_IMPLICIT_STRING_CAST_LOSS`) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [7.3.2](07-strings.md) |

The opposite direction, which can lose data: a UTF-16 string to an AnsiString
type.

```pascal
var A: AnsiString; S: string;
begin
  A := S;   // W1058 Implicit string cast with potential data loss from 'string' to 'AnsiString'
end.
```

Also reported for a wide constant narrowed to an AnsiString, beside W1062
(7.3.2's constant table). A UTF-8 target is W1057, not this.

*Probes:* w1058.

### C.2.60 W1059 Explicit string cast from '%s' to '%s'

| | |
|---|---|
| **Text** | `Explicit string cast from '%s' to '%s'` |
| **`$WARN` id** | `EXPLICIT_STRING_CAST` (`DCC_EXPLICIT_STRING_CAST`) |
| **Default** | off |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [7.3.2](07-strings.md), [4.10](04-expressions-operators.md) |

Off by default. With the id on: an explicit cast `string(A)` of an AnsiString.
4.10 has the cast's own matrix (a 1-byte string to another is silent).

```pascal
{$WARN EXPLICIT_STRING_CAST ON}
S := string(A);   // W1059 Explicit string cast from 'AnsiString' to 'string'
```

*Probes:* w1059.

### C.2.61 W1060 Explicit string cast with potential data loss from '%s' to '%s'

| | |
|---|---|
| **Text** | `Explicit string cast with potential data loss from '%s' to '%s'` |
| **`$WARN` id** | `EXPLICIT_STRING_CAST_LOSS` (`DCC_EXPLICIT_STRING_CAST_LOSS`) |
| **Default** | off |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [7.3.2](07-strings.md), [4.10](04-expressions-operators.md) |

Off by default. With the id on: an explicit cast `AnsiString(S)` of a UTF-16
string.

```pascal
{$WARN EXPLICIT_STRING_CAST_LOSS ON}
A := AnsiString(S);   // W1060 Explicit string cast with potential data loss from 'string' to 'AnsiString'
```

*Probes:* w1060.

### C.2.62 W1061 Narrowing given WideChar constant (#$%04X) to AnsiChar lost informatio...

| | |
|---|---|
| **Text** | `Narrowing given WideChar constant (#$%04X) to AnsiChar lost information` |
| **`$WARN` id** | `CVT_WCHAR_TO_ACHAR` (`DCC_CVT_WCHAR_TO_ACHAR`) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [2.2.3](02-fundamental-types.md), [7.3.2](07-strings.md) |

A character constant above the AnsiChar range (or one the active code page
cannot represent) where an `AnsiChar` is expected: assignment, typed constant,
case label over an AnsiChar selector.

```pascal
var C: AnsiChar;
begin
  C := #$4E2D;   // W1061 Narrowing given WideChar constant (#$4E2D) to AnsiChar lost information
end.
```

The verdict depends on the compiler host's ANSI code page (or `--codepage`):
2.2.3, 7.3.2.

*Probes:* w1061, x1018b.

### C.2.63 W1062 Narrowing given wide string constant lost information

| | |
|---|---|
| **Text** | `Narrowing given wide string constant lost information` |
| **`$WARN` id** | `CVT_NARROWING_STRING_LOST` (`DCC_CVT_NARROWING_STRING_LOST`) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [7.3.2](07-strings.md) |

A string constant with characters the target code page cannot represent, where
an AnsiString is expected. Comes with W1058 on the same line.

```pascal
var A: AnsiString;
begin
  A := #$4E2D#$4E2E;   // W1058 and W1062 Narrowing given wide string constant lost information
end.
```

Code-page dependent like W1061. Alone (no W1058) for a short string, a
PAnsiChar, an array of AnsiChar, an explicit cast and a constant operand of
`+` or a comparison (7.3.2, 4.7).

*Probes:* w1062.

### C.2.64 W1063 Widening given AnsiChar constant (#$%02X) to WideChar lost information

| | |
|---|---|
| **Text** | `Widening given AnsiChar constant (#$%02X) to WideChar lost information` |
| **`$WARN` id** | `CVT_ACHAR_TO_WCHAR` (`DCC_CVT_ACHAR_TO_WCHAR`) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [2.2.3](02-fundamental-types.md), [7.3.2](07-strings.md) |

An `AnsiChar` constant that is not a valid character of the source code page,
widened to a `WideChar`. Reproduced only with a multi-byte compiler code page (`--codepage:932`,
`65001`): a lone lead byte `#$E9` for a `Char` warns; under a single-byte
code page the same program is silent (7.3.2).

```pascal
var W: WideChar;
begin
  W := AnsiChar(#$81);   // --codepage:932: W1063 Widening given AnsiChar constant (#$81) to WideChar lost information
end.
```

*Probes:* y1063b, w1063, y1063.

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
compiler code page, for a static array of `Char` - `SCA := #$E9` under
`--codepage:932` or `65001` (the same constant for a `string` is W1057
from `'AnsiChar'`). Never in a single-byte code page.

The MSBuild property drops the prefix: `DCC_WIDENING_STRING_LOST` for the id
`CVT_WIDENING_STRING_LOST`.

*Probes:* w1064, y1064.

### C.2.66 W1065 Typecast of %s to %s is non-portable; code may run differently on 32bi...

| | |
|---|---|
| **Text** | `Typecast of %s to %s is non-portable; code may run differently on 32bit and 64bit platforms` |
| **`$WARN` id** | `NON_PORTABLE_TYPECAST` (no MSBuild property) |
| **Default** | on per the MSBuild option table - not probed |
| **Class** | obsolete |
| **Repro** | not reproduced |
| **Governed by** | [4.10](04-expressions-operators.md) |

Not emitted by dcc 37.0 in the probed pointer and integer casts on either
target; W1076 and W1077 report these casts.

*Probes:* w1065a, w1065b.

### C.2.67 W1066 Lost Extended floating point precision. Reduced to Double

| | |
|---|---|
| **Text** | `Lost Extended floating point precision. Reduced to Double` |
| **`$WARN` id** | `LOST_EXTENDED_PRECISION` (no MSBuild property) |
| **Default** | off |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [2.3.1](02-fundamental-types.md) |

Off by default. On targets where `Extended` is `Double` (Win64): a real
constant, typed or true, or a constant operand of an Extended expression,
written with more precision than Double holds.

```pascal
{$WARN LOST_EXTENDED_PRECISION ON}
const E: Extended = 1.234567890123456789012345;   // dcc64: W1066 Lost Extended floating point precision. Reduced to Double
```

More (local/warnings/probe-b7 n01): dcc64 alone - dcc32, where Extended has
its 80 bits, is silent. Reported for a typed constant of type `Double` too
and for a true constant; `1.234567890123456789012345` and `1.0E300` warn,
`0.1`, `1.5`, `1/3` and an Integer value do not - so the test is not "the
literal is inexact in Double". The rule was not found, and the message is
not implemented in PasTree.

*Probes:* w1066; local/warnings/probe-b7 n01.

### C.2.68 W1067 Unable to load DLL %s

| | |
|---|---|
| **Text** | `Unable to load DLL %s` |
| **`$WARN` id** | `LNKDFM_NOTFOUND` (no MSBuild property) |
| **Default** | not probed |
| **Class** | codegen/linker/build |
| **Repro** | not reproduced |
| **Governed by** | [1.3.1](01-program-structure.md) |

The id LNKDFM_NOTFOUND with the text `Unable to load DLL %s`. Not reproduced;
a missing `{$R x.dfm}` is E1026.

*Probes:* w1067.

### C.2.69 W1068 Modifying strings in place may not be supported in the future

| | |
|---|---|
| **Text** | `Modifying strings in place may not be supported in the future` |
| **`$WARN` id** | `IMMUTABLE_STRINGS` (`DCC_IMMUTABLE_STRINGS`) |
| **Default** | off |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [7.2](07-strings.md) |

Off by default. With the id on: an assignment to a character of a string
through an index, the element for a `var` parameter, `Inc(S[1])` - long
strings only (7.2.1).

```pascal
{$WARN IMMUTABLE_STRINGS ON}
S[1] := 'c';   // W1068 Modifying strings in place may not be supported in the future
```

*Probes:* w1068.

### C.2.70 W1069 %s

| | |
|---|---|
| **Text** | `%s` |
| **`$WARN` id** | `MOBILE_DELPHI` (no MSBuild property) |
| **Default** | not probed |
| **Class** | obsolete |
| **Repro** | not reproduced |
| **Governed by** | [1.3.6](01-program-structure.md) |

The id MOBILE_DELPHI with a free-text format; belongs to the retired mobile
(ARC) compilers.

*Probes:* w1069.

### C.2.71 W1070 Use of untyped pointer can disrupt instance reference counts

| | |
|---|---|
| **Text** | `Use of untyped pointer can disrupt instance reference counts` |
| **`$WARN` id** | `UNSAFE_VOID_POINTER` (no MSBuild property) |
| **Default** | off per the MSBuild option table - not probed |
| **Class** | obsolete |
| **Repro** | not reproduced |
| **Governed by** | [20.6.1](20-memory-management.md) |

ARC compilers only (object references cast to untyped pointers). Silent on
dcc64 37.0 with the id on.

*Probes:* w1070.

### C.2.72 W1071 Implicit integer cast with potential data loss from '%s' to '%s'

| | |
|---|---|
| **Text** | `Implicit integer cast with potential data loss from '%s' to '%s'` |
| **`$WARN` id** | `IMPLICIT_INTEGER_CAST_LOSS` (`DCC_IMPLICIT_INTEGER_CAST_LOSS`) |
| **Default** | off |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [2.6.1](02-fundamental-types.md) |

Off by default. With the id on: a value going to an integer target that
does not hold its range, from a host NO LARGER than the target's -
`Integer` to `Cardinal` and back, `Int64` to `UInt64` and back, `Byte`
to `ShortInt`, `ShortInt` to `UInt64`, a ShortInt to a `0..9` - at an
assignment, an argument, a result, an initializer, a `for` bound. Also an
enumeration's value for a subrange of it.

```pascal
{$WARN IMPLICIT_INTEGER_CAST_LOSS ON}
C := I;   // W1071 Implicit integer cast with potential data loss from 'Integer' to 'Cardinal'
```

2.6.1 states the rule, the sites and the names. Despite the name the
narrowing case is W1072.

*Probes:* w1071, y1071; probe-b4 assign, valarg, result, forv, opl_*, n2.

### C.2.73 W1072 Implicit conversion may lose significant digits from '%s' to '%s'

| | |
|---|---|
| **Text** | `Implicit conversion may lose significant digits from '%s' to '%s'` |
| **`$WARN` id** | `IMPLICIT_CONVERSION_LOSS` (`DCC_IMPLICIT_CONVERSION_LOSS`) |
| **Default** | off |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [2.6.1](02-fundamental-types.md) |

Off by default. With the id on: a value going to an integer target that
does not hold its range, from a host LARGER than the target's - `Integer`
to `Byte`, `Int64` to `Integer`, `Cardinal` to `Word`, `UInt64` to
`Cardinal`. An operator's value is named by what it computes in: `B := I +
1` reports `from 'signed 32-bit integer' to 'Byte'`, and so does `B := I
and $FF` (no mask is read). Integer to real and real to narrower real
conversions are silent.

```pascal
{$WARN IMPLICIT_CONVERSION_LOSS ON}
B := I;   // W1072 Implicit conversion may lose significant digits from 'Integer' to 'Byte'
```

2.6.1 states the rule, the sites and the names.

*Probes:* y1072, w1072, y1072c; probe-b4 assign, valarg, result, opl_*, n2.

### C.2.74 W1073 Combining signed type and unsigned 64-bit type - treated as an unsigne...

| | |
|---|---|
| **Text** | `Combining signed type and unsigned 64-bit type - treated as an unsigned type` |
| **`$WARN` id** | `COMBINING_SIGNED_UNSIGNED64` (`DCC_COMBINING_SIGNED_UNSIGNED64`) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [4.2.1](04-expressions-operators.md) |

`+ - * div mod` over a `UInt64` and an operand that can be negative or
whose host is Int64: the result is unsigned. Not `or` / `xor` / `and`, and
not a comparison. On by default in the compiler, although the MSBuild
option table gives `false` as its default.

```pascal
var L: Int64; U: UInt64;
begin
  U := L + U;   // W1073 Combining signed type and unsigned 64-bit type - treated as an unsigned type
end.
```

4.2.1 states the rule (a constant that needs 64 bits is a signed operand:
`U + 4294967296` warns) and the result type; the row stands at the token
after the right operand.

*Probes:* w1073; probe-b4 op_*, opu_*, lop_*, rop_*, n1.

### C.2.75 W1074 Unknown custom attribute%s%s%s

| | |
|---|---|
| **Text** | `Unknown custom attribute%s%s%s` |
| **`$WARN` id** | `UNKNOWN_CUSTOM_ATTRIBUTE` (`DCC_UNKNOWN_CUSTOM_ATTRIBUTE`) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [19.3.2](19-rtti-attributes.md) |

An attribute whose name resolves to no attribute class. The attribute is
dropped. 19.3.2 states the rule and the forms of the text (`: 'Name'` or
nothing). With the id OFF the same line is W1025.

```pascal
type
  [Foo]   // W1074 Unknown custom attribute
  TA = class end;
```

Emitted by PasTree today.

*Probes:* w1074.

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
Win64, where the RTL's takes a NativeInt. The catalog's probes overloaded
within one class and saw nothing; the shape came from a real project. The
rule is 13.1.4's.

```pascal
type
  TMyList = class(TList)
    function Get(Index: Integer): TObject;
    property Items[Index: Integer]: TObject read Get; default;
  end;   // dcc64: W1075 Overloading a similar index type by declaring an array property 'Items'
```

*Probes:* w1075, y1075, z1075, z1075b (silent); local/warnings/probe-b7 j01.

### C.2.77 W1076 Typecasting between pointer and narrower integer types: from '%s' to '...

| | |
|---|---|
| **Text** | `Typecasting between pointer and narrower integer types: from '%s' to '%s'` |
| **`$WARN` id** | `POINTER_CAST_NARROWER` (no MSBuild property) |
| **Default** | off |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [4.10](04-expressions-operators.md), [10.1.2](10-pointers-files.md) |

Off by default; no MSBuild property. With the id on: a cast between a pointer
(a class, a class reference, a dynamic array) and an ordinal NARROWER than a
pointer on the target, either direction - on Win64 `Integer(P)`,
`Cardinal(O)`, `Pointer(I)`, `Word(P)`, `Char(P)`; on Win32 `Word(P)`,
`Byte(P)`. A constant is silent. The rule and the names are 4.10's.

```pascal
{$WARN POINTER_CAST_NARROWER ON}
I := Integer(P);   // dcc64: W1076 Typecasting between pointer and narrower integer types: from 'Pointer' to 'Integer'
```

*Probes:* w1076, w1076b; local/warnings/probe-b7 k01.

### C.2.78 W1077 Typecasting between pointer and 32-bit integer types can cause problem...

| | |
|---|---|
| **Text** | `Typecasting between pointer and 32-bit integer types can cause problems on 64-bit target: from '%s' to '%s'` |
| **`$WARN` id** | `POINTER_CAST_MIGRATION` (no MSBuild property) |
| **Default** | off |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [4.10](04-expressions-operators.md), [10.1.2](10-pointers-files.md) |

Off by default; no MSBuild property. With the id on, on a 32-bit target only:
a cast between a pointer and a 32-bit integer type, either direction. Silent
on Win64, where W1076 covers the shape.

```pascal
{$WARN POINTER_CAST_MIGRATION ON}
I := Integer(P);   // dcc32: W1077 Typecasting between pointer and 32-bit integer types can cause problems on 64-bit target: from 'Pointer' to 'Integer'
```

The rule is 4.10's.

*Probes:* w1077, w1077b; local/warnings/probe-b7 k01.

### C.2.79 W1078 {$POPOPT} with no matching {$PUSHOPT} in %s

| | |
|---|---|
| **Text** | `{$POPOPT} with no matching {$PUSHOPT} in %s` |
| **`$WARN` id** | `POPOPT_WITH_NO_MATCHING` (no MSBuild property) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [1.3.4](01-program-structure.md) |

`{$POPOPT}` with no open `{$PUSHOPT}`. 1.3.4 states the rule.

```pascal
{$POPOPT}   // W1078 {$POPOPT} with no matching {$PUSHOPT} in <file>
```

Emitted by PasTree today.

*Probes:* w1078.

### C.2.80 W1079 Previous {$PUSHOPT} on line %ld not restored

| | |
|---|---|
| **Text** | `Previous {$PUSHOPT} on line %ld not restored` |
| **`$WARN` id** | `MISSING_POPOPT` (no MSBuild property) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [1.3.4](01-program-structure.md) |

A `{$PUSHOPT}` still open at the end of a file - the unit's or an include
file's own -, one row a file, naming the line of the innermost one. 1.3.4
states the rule.

```pascal
{$PUSHOPT}   // at the end of the file: W1079 Previous {$PUSHOPT} on line 2 not restored
```

*Probes:* w1079; local/warnings/probe-b7 m01, p01.

---

## C.3 Documentation-comment warnings (1201-1208)

Produced only when XML documentation is generated (`--doc`,
`DCC_OutputXMLDocumentation`), once per symbol and at the end of the module.

### C.3.1 W1201 XML comment on '%s' has badly formed XML -- 'Whitespace is not allowed...

| | |
|---|---|
| **Text** | `XML comment on '%s' has badly formed XML -- 'Whitespace is not allowed at this location.'` |
| **`$WARN` id** | `XML_WHITESPACE_NOT_ALLOWED` (`DCC_XML_WHITESPACE_NOT_ALLOWED`) |
| **Default** | on per the MSBuild option table - not probed |
| **Class** | source |
| **Repro** | not reproduced |
| **Governed by** | [B.2.1](B-lexical-grammar.md) |

Documentation comments (`///`), checked only under `--doc`. Not reproduced:
spaces inside a tag were reported as W1205.

*Probes:* xml1201, zxml, zxmlu.

### C.3.2 W1202 XML comment on '%s' has badly formed XML -- 'Reference to undefined en...

| | |
|---|---|
| **Text** | `XML comment on '%s' has badly formed XML -- 'Reference to undefined entity '%s'.'` |
| **`$WARN` id** | `XML_UNKNOWN_ENTITY` (`DCC_XML_UNKNOWN_ENTITY`) |
| **Default** | on per the MSBuild option table - not probed |
| **Class** | source |
| **Repro** | not reproduced |
| **Governed by** | [B.2.1](B-lexical-grammar.md) |

Not reproduced: `&foo;` in a `///` comment was silent under `--doc`.

*Probes:* xml1202, zxml.

### C.3.3 W1203 XML comment on '%s' has badly formed XML -- 'A name was started with a...

| | |
|---|---|
| **Text** | `XML comment on '%s' has badly formed XML -- 'A name was started with an invalid character.'` |
| **`$WARN` id** | `XML_INVALID_NAME_START` (`DCC_XML_INVALID_NAME_START`) |
| **Default** | on per the MSBuild option table - not probed |
| **Class** | source |
| **Repro** | not reproduced |
| **Governed by** | [B.2.1](B-lexical-grammar.md) |

Not reproduced: `<1a>` was silent.

*Probes:* xml1203, zxml.

### C.3.4 W1204 XML comment on '%s' has badly formed XML -- 'A name contained an inval...

| | |
|---|---|
| **Text** | `XML comment on '%s' has badly formed XML -- 'A name contained an invalid character.'` |
| **`$WARN` id** | `XML_INVALID_NAME` (`DCC_XML_INVALID_NAME`) |
| **Default** | on per the MSBuild option table - not probed |
| **Class** | source |
| **Repro** | not reproduced |
| **Governed by** | [B.2.1](B-lexical-grammar.md) |

Not reproduced: `<a$b>` was reported as W1205.

*Probes:* xml1204, zxml.

### C.3.5 W1205 XML comment on '%s' has badly formed XML -- 'The character '%c' was ex...

| | |
|---|---|
| **Text** | `XML comment on '%s' has badly formed XML -- 'The character '%c' was expected.'` |
| **`$WARN` id** | `XML_EXPECTED_CHARACTER` (`DCC_XML_EXPECTED_CHARACTER`) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [B.2.1](B-lexical-grammar.md) |

Under `--doc`: a `///` comment that is not well-formed XML where a specific
character was expected. Reported once per symbol, at the END of the module,
naming the symbol.

```pascal
/// <a$b>x</a$b>
procedure Q4;   // --doc: W1205 XML comment on 'Q4' has badly formed XML -- 'The character '>' was expected.'
```

Without `--doc` no XML message is produced at all.

*Probes:* xml1204, zxml, zxmlu.

### C.3.6 W1206 XML comment on '%s' has cref attribute '%s' that could not be resolved

| | |
|---|---|
| **Text** | `XML comment on '%s' has cref attribute '%s' that could not be resolved` |
| **`$WARN` id** | `XML_CREF_NO_RESOLVE` (`DCC_XML_CREF_NO_RESOLVE`) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [B.2.1](B-lexical-grammar.md) |

Under `--doc`: a `cref` attribute naming nothing that resolves.

```pascal
/// <summary>x <see cref="Nope"/></summary>
procedure Q;   // --doc: W1206 XML comment on 'Q' has cref attribute 'Nope' that could not be resolved
```

*Probes:* xml1206.

### C.3.7 W1207 XML comment on '%s' has a param tag for '%s', but there is no paramete...

| | |
|---|---|
| **Text** | `XML comment on '%s' has a param tag for '%s', but there is no parameter by that name` |
| **`$WARN` id** | `XML_NO_PARM` (`DCC_XML_NO_PARM`) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [B.2.1](B-lexical-grammar.md), [6.2](06-routines.md) |

Under `--doc`: a `<param name="Z">` tag on a routine with no parameter Z.

```pascal
/// <param name="Z">x</param>
procedure Q(A: Integer);   // --doc: W1207 ... has a param tag for 'Z', but there is no parameter by that name
```

Comes with W1208 for each real parameter.

*Probes:* xml1207.

### C.3.8 W1208 Parameter '%s' has no matching param tag in the XML comment for '%s' (...

| | |
|---|---|
| **Text** | `Parameter '%s' has no matching param tag in the XML comment for '%s' (but other parameters do)` |
| **`$WARN` id** | `XML_NO_MATCHING_PARM` (`DCC_XML_NO_MATCHING_PARM`) |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [B.2.1](B-lexical-grammar.md), [6.2](06-routines.md) |

Under `--doc`: a parameter without a `<param>` tag on a routine whose comment
has at least one `<param>` tag.

```pascal
/// <param name="A">x</param>
procedure Q(A, B: Integer);   // --doc: W1208 Parameter 'B' has no matching param tag in the XML comment for 'Q' (but other parameters do)
```

*Probes:* xml1208.

---

## C.4 Hints and the neutral messages of the 2xxx range

The hints (`H`), and the 2xxx texts the table stores with a neutral prefix
(shown as `x`) that were not seen printed. Five more neutral texts are I/O
and file-format failures, not hints or warnings, and have no item: 2041
`Read error on '%s'`, 2042 `Write error on '%s'`, 2043 `Close error on
'%s'`, 2044 `Chmod error on '%s'`, 2141 `Bad file format: '%s'`. Three
printed as errors in the probes: 2085 (`F2085 Unit name mismatch`, C.2.39),
2162 (`%s: %s`, not seen) and 2618 (`E2618`, the `Assign` operator's second
parameter, [9.4.1](09-records.md)).

### C.4.1 H2077 Value assigned to '%s' never used

| | |
|---|---|
| **Text** | `Value assigned to '%s' never used` |
| **`$WARN` id** | none - `{$HINTS}` only |
| **Default** | on |
| **Class** | flow |
| **Repro** | verified |
| **Governed by** | [5.8.3](05-statements.md), [3.3.1](03-variables-constants.md) |

A store to a local variable, a value parameter or Result whose value no way
reads before the next store or the end of the body. One row per dead store,
at the line it begins on; Result is named by the function. The rule is
[5.8](05-statements.md): the variables judged (simple types only; program
and unit variables used in one part), the cascade through a removed store's
right side and where it stops, the in-place stores (`Inc(V)`, `V := V +
X`) that do not read their own variable, the stores in code no way
reaches.

```pascal
procedure Q;
var I: Integer;
begin
  I := 1;   // H2077 Value assigned to 'I' never used
end;
```

*Probes:* h2077; PasTree local/warnings/probe-b8 b01 - b05, a07.

### C.4.2 H2135 FOR or WHILE loop executes zero times - deleted

| | |
|---|---|
| **Text** | `FOR or WHILE loop executes zero times - deleted` |
| **`$WARN` id** | none - `{$HINTS}` only |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [5.5.1](05-statements.md), [5.5.3](05-statements.md) |

A `for` loop whose constant bounds give no iteration (`1 to 0`, `5 downto 6`,
any constant expressions of any ordinal type), or a `while` loop whose
condition folds to False. The statement is removed. Two messages under one
number: the `for` loop's is said as the loop is read - at its `do`, under
the setting there, in dead code, in a generic and after an error too
(5.5.1); the `while` loop's with the flow analysis - at the `while`, under
the setting after the outermost routine's `end`, not in code already
removed, not in a generic routine, not after the unit's first error (5.5.3).

```pascal
for I := 1 to 0 do Writeln;   // H2135 FOR or WHILE loop executes zero times - deleted
```

*Probes:* h2135; local/warnings/probe-b5 f03, g03, g03b, g03e.

### C.4.3 H2161 %s

| | |
|---|---|
| **Text** | `%s` |
| **`$WARN` id** | none - `{$HINTS}` only |
| **Default** | on |
| **Class** | codegen/linker/build |
| **Repro** | verified |
| **Governed by** | [1.3.1](01-program-structure.md) |

A free-text hint. Seen carrying the resource linker's warning for two `{$R}`
files defining the same resource: `H2161 Warning: Duplicate resource:  Type 10
(RCDATA), ID FOO; File ... resource kept; file ... resource discarded.` No
position.

*Probes:* w1056a.

### C.4.4 H2164 Variable '%s' is declared but never used in '%s'

| | |
|---|---|
| **Text** | `Variable '%s' is declared but never used in '%s'` |
| **`$WARN` id** | none - `{$HINTS}` only |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [3.3.1](03-variables-constants.md), [1.3.6](01-program-structure.md) |

A variable of a routine, of a unit's implementation section or of a program
that the generated code never names. The rule - which variables, what is a
use after the compiler's folding, the routine's name in the second slot, the
position, dcc32's limit of 31 - is 3.3.1; the token whose state decides is
1.3.6's. A variable that is only assigned takes H2077 instead; one read
before any assignment W1036.

```pascal
procedure Q;
var I: Integer;   // H2164 Variable 'I' is declared but never used in 'Q'
    J: Integer;   // H2164 too: SizeOf is answered by the compiler
begin
  Writeln(SizeOf(J));
end;
```

*Probes:* h2164; PasTree local/warnings/probe-b6 (a, b, c, e, g, i, k, n, s,
v, wi, asm32).

### C.4.5 H2218 Published method '%s' contains an unpublishable type

| | |
|---|---|
| **Text** | `Published method '%s' contains an unpublishable type` |
| **`$WARN` id** | none - `{$HINTS}` only |
| **Default** | on |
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

*Probes:* h2218, z2218; PasTree probe-b2 h02, h03, h05, h06, h08.

### C.4.6 H2219 Private symbol '%s' declared but never used

| | |
|---|---|
| **Text** | `Private symbol '%s' declared but never used` |
| **`$WARN` id** | none - `{$HINTS}` only |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [11.2.1](11-classes.md), [1.3.6](01-program-structure.md) |

A field, class variable, method or property of a `private` or `strict
private` section - of a class, record, object or helper - that no name in
the unit is bound to. Nested constants and types, class constructors,
message methods and overrides are never reported; a method an interface of
the class names, and a private member whose name a descendant in the unit
declares a method or property under, count as used. The rule and the name
printed for a generic method are 11.2.1; the two tokens whose state decides
are 1.3.6's.

```pascal
type
  TA = class
  private
    F: Integer;   // H2219 Private symbol 'F' declared but never used
    G: Integer;   // silent: read by P, itself reported
    property P: Integer read G;   // H2219 Private symbol 'P' ...
  end;
```

*Probes:* h2219; PasTree local/warnings/probe-b6 (h01-h04, s01-s05, e01,
e02).

### C.4.7 H2235 Package '%s' does not use or export '%s.%s'

| | |
|---|---|
| **Text** | `Package '%s' does not use or export '%s.%s'` |
| **`$WARN` id** | none - `{$HINTS}` only |
| **Default** | on |
| **Class** | codegen/linker/build |
| **Repro** | not reproduced |
| **Governed by** | [1.1.3](01-program-structure.md) |

A package that requires a package it uses nothing of. Not reproduced.

*Probes:* h2235.

### C.4.8 H2243 Expression needs no Initialize/Finalize

| | |
|---|---|
| **Text** | `Expression needs no Initialize/Finalize` |
| **`$WARN` id** | none - `{$HINTS}` only |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [10.1.3](10-pointers-files.md), [9.4.1](09-records.md) |

`Initialize` or `Finalize` applied to a value whose type holds nothing
managed and is no pointer (an Integer, a class reference, a procedural type,
a record of plain fields, an untyped `var` parameter). Silent for everything
of a type parameter inside a generic. At the token after the call, where the
setting is read. The rule is 20.3.2's.

```pascal
var I: Integer;
begin
  Finalize(I);   // H2243 Expression needs no Initialize/Finalize
end.
```

The message table carries this number with the neutral prefix; dcc prints it
as a hint.

*Probes:* h2243.

### C.4.9 H2244 Pointer expression needs no Initialize/Finalize - need ^ operator?

| | |
|---|---|
| **Text** | `Pointer expression needs no Initialize/Finalize - need ^ operator?` |
| **`$WARN` id** | none - `{$HINTS}` only |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [10.1.3](10-pointers-files.md) |

`Initialize` or `Finalize` applied to a POINTER - typed or not, `PChar`
included (the pointee was probably meant); not to a `^T` of a type parameter.
The rule is 20.3.2's.

```pascal
var P: ^string;
begin
  Finalize(P);   // H2244 Pointer expression needs no Initialize/Finalize - need ^ operator?
end.
```

*Probes:* h2243.

### C.4.10 H2269 Overriding virtual method '%s.%s' has lower visibility (%s) than base ...

| | |
|---|---|
| **Text** | `Overriding virtual method '%s.%s' has lower visibility (%s) than base class '%s' (%s)` |
| **`$WARN` id** | none - `{$HINTS}` only |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [12.2.1](12-inheritance-polymorphism.md), [11.2.1](11-classes.md) |

An `override` in a lower visibility level than the method it overrides - for
a class of a unit's INTERFACE section only; the first probes sat in a program
and in implementation sections, which are silent. Three levels: private,
protected, public (each with its `strict` / `published` twin). The "base
class" of the text is the class's direct ancestor, not the method's
declarer. The rule is [12.2.1](12-inheritance-polymorphism.md).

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

*Probes:* h2269, z2269; PasTree probe-b2 h01, h04, h07.

### C.4.11 H2365 Override method %s.%s should match case of ancestor %s.%s

| | |
|---|---|
| **Text** | `Override method %s.%s should match case of ancestor %s.%s` |
| **`$WARN` id** | none - `{$HINTS}` only |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [12.2.1](12-inheritance-polymorphism.md), [B.3](B-lexical-grammar.md) |

An `override` whose name differs in letter case from the method that
introduced the slot; the ancestor named is the nearest declaring class, with
the introducer's spelling. The rule is
[12.2.1](12-inheritance-polymorphism.md).

```pascal
type
  TA = class procedure Foo; virtual; end;
  TB = class(TA)
    procedure foo; override;   // H2365 Override method TB.foo should match case of ancestor TA.Foo
  end;
```

A property accessor named in another case (`read getx` for `GetX`), an
implementation heading, an `inherited` call and an interface's method
implemented in another case are silent - 2367 was not reproduced.

*Probes:* h2365; PasTree probe-b2 e01-e03.

### C.4.12 x2367 Case of property accessor method %s.%s should be %s.%s

| | |
|---|---|
| **Text** | `Case of property accessor method %s.%s should be %s.%s` |
| **`$WARN` id** | none - `{$HINTS}` only |
| **Default** | not a hint or warning in the probes |
| **Class** | obsolete |
| **Repro** | not reproduced |
| **Governed by** | [13.1.1](13-properties-events.md) |

Not reproduced (see H2365).

*Probes:* h2365.

### C.4.13 H2368 Visibility of property accessor method %s should match property %s.%s

| | |
|---|---|
| **Text** | `Visibility of property accessor method %s should match property %s.%s` |
| **`$WARN` id** | none - `{$HINTS}` only |
| **Default** | on |
| **Class** | obsolete |
| **Repro** | not reproduced |
| **Governed by** | [13.1.1](13-properties-events.md) |

A leftover of the .NET compiler (CLS rules). Not reproduced.

*Probes:* h2365.

### C.4.14 H2369 Property accessor %s should be %s

| | |
|---|---|
| **Text** | `Property accessor %s should be %s` |
| **`$WARN` id** | none - `{$HINTS}` only |
| **Default** | on |
| **Class** | obsolete |
| **Repro** | not reproduced |
| **Governed by** | [13.1.1](13-properties-events.md) |

As 2368.

### C.4.15 H2384 CLS: overriding virtual method '%s.%s' visibility (%s) must match base...

| | |
|---|---|
| **Text** | `CLS: overriding virtual method '%s.%s' visibility (%s) must match base class '%s' (%s)` |
| **`$WARN` id** | none - `{$HINTS}` only |
| **Default** | on |
| **Class** | obsolete |
| **Repro** | not reproduced |
| **Governed by** | [12.2.1](12-inheritance-polymorphism.md) |

.NET compiler only (CLS).

### C.4.16 x2421 Imported identifier '%s' conflicts with '%s' in '%s'

| | |
|---|---|
| **Text** | `Imported identifier '%s' conflicts with '%s' in '%s'` |
| **`$WARN` id** | none - `{$HINTS}` only |
| **Default** | not a hint or warning in the probes |
| **Class** | obsolete |
| **Repro** | not reproduced |
| **Governed by** | [1.2.3](01-program-structure.md) |

Not reproduced: one name exported by two used units is resolved silently
(3.3.2).

*Probes:* h2421.

### C.4.17 H2440 Inline method visibility is not lower or same visibility of accessed m...

| | |
|---|---|
| **Text** | `Inline method visibility is not lower or same visibility of accessed member '%s.%s'` |
| **`$WARN` id** | none - `{$HINTS}` only |
| **Default** | on |
| **Class** | source |
| **Repro** | not reproduced |
| **Governed by** | [6.4.1](06-routines.md), [11.2.1](11-classes.md) |

Not reproduced: public inline methods reading private and strict private
members, called from another unit, compiled silently.

*Probes:* h2440.

### C.4.18 H2443 Inline function '%s' has not been expanded because unit '%s' is not sp...

| | |
|---|---|
| **Text** | `Inline function '%s' has not been expanded because unit '%s' is not specified in USES list` |
| **`$WARN` id** | none - `{$HINTS}` only |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [6.4.1](06-routines.md) |

A call of an inline routine that is not expanded because its body needs a unit
the calling module does not use. 6.4.1 states the rule. Reported at the call,
naming the routine and the missing unit.

```pascal
uses u1;        // u1.F is inline and its body calls u2.G
begin
  Writeln(F);   // H2443 Inline function 'F' has not been expanded because unit 'u2' is not specified in USES list
end.
```

Decidable from the uses lists and the callee's body where the body is in
sight and nothing of it is in doubt: one unit is named, the first missing
in the order of the body's text; `--inline:off` (`DCC_Inlining=off`) and a
`{$INLINE OFF}` in effect at the routine's end silence it; a pair of units
that use each other is compiled in an order no rule here fixes. 6.4.1
states all of it.

*Probes:* h2443, h2578, z2456; local/warnings/probe-b7 i01 - i05, q01, q02,
r01, r02.

### C.4.19 H2444 Inline function '%s' has not been expanded because accessed member '%s...

| | |
|---|---|
| **Text** | `Inline function '%s' has not been expanded because accessed member '%s' is inaccessible` |
| **`$WARN` id** | none - `{$HINTS}` only |
| **Default** | on |
| **Class** | source |
| **Repro** | not reproduced |
| **Governed by** | [6.4.1](06-routines.md) |

Not reproduced (see 2440).

*Probes:* h2440.

### C.4.20 H2445 Inline function '%s' has not been expanded because its unit '%s' is sp...

| | |
|---|---|
| **Text** | `Inline function '%s' has not been expanded because its unit '%s' is specified in USES statement of IMPLEMENTATION section and current function is inline function or being inline function` |
| **`$WARN` id** | none - `{$HINTS}` only |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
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

*Probes:* h2445; local/warnings/probe-b7 i04, i05, r01, r02.

### C.4.21 H2456 Inline function '%s' has not been expanded because contained unit '%s'...

| | |
|---|---|
| **Text** | `Inline function '%s' has not been expanded because contained unit '%s' uses compiling unit '%s'` |
| **`$WARN` id** | none - `{$HINTS}` only |
| **Default** | on |
| **Class** | source |
| **Repro** | not reproduced |
| **Governed by** | [6.4.1](06-routines.md) |

An inline call across a circular unit reference. Not reproduced (the circular
shapes probed gave H2443).

*Probes:* h2456, z2456.

### C.4.22 H2457 Inline function '%s' has not been expanded because contained unit '%s'...

| | |
|---|---|
| **Text** | `Inline function '%s' has not been expanded because contained unit '%s' uses compiling unit '%s' indirectly` |
| **`$WARN` id** | none - `{$HINTS}` only |
| **Default** | on |
| **Class** | source |
| **Repro** | not reproduced |
| **Governed by** | [6.4.1](06-routines.md) |

As 2456 through an indirect cycle. Not reproduced.

*Probes:* h2457, z2457.

### C.4.23 H2472 Only methods of descendant types may access protected member %s (will ...

| | |
|---|---|
| **Text** | `Only methods of descendant types may access protected member %s (will be promoted to error E2362/E2363)` |
| **`$WARN` id** | none - `{$HINTS}` only |
| **Default** | on |
| **Class** | obsolete |
| **Repro** | not reproduced |
| **Governed by** | [11.2.1](11-classes.md) |

A transition hint of an old release; the access is `E2362` in dcc 37.0.

*Probes:* h2472.

### C.4.24 H2505 'Self' is uninitialized. An inherited constructor must be called befor...

| | |
|---|---|
| **Text** | `'Self' is uninitialized. An inherited constructor must be called before entering a try block` |
| **`$WARN` id** | none - `{$HINTS}` only |
| **Default** | on |
| **Class** | obsolete |
| **Repro** | not reproduced |
| **Governed by** | [11.3.1](11-classes.md) |

.NET compiler only. Silent in dcc 37.0.

*Probes:* h2505, z2505.

### C.4.25 H2509 Identifier '%s' conflicts with type parameters of container type

| | |
|---|---|
| **Text** | `Identifier '%s' conflicts with type parameters of container type` |
| **`$WARN` id** | none - `{$HINTS}` only |
| **Default** | on |
| **Class** | source |
| **Repro** | verified |
| **Governed by** | [16.2.1](16-generics.md), [16.1.1](16-generics.md) |

A TYPE PARAMETER of a generic method or of a nested generic type named like a
type parameter of a generic type around it. Not a member: a nested type,
constant, method or parameter named T is silent, a field or property T is
`E2004` (the first reading of the probe took the hint of `procedure
M<T>` for the nested `type T` above it). The rule is
[16.2.1](16-generics.md).

```pascal
type
  TG<T> = class
    procedure M<T>(X: T);   // H2509 Identifier 'T' conflicts with type parameters of container type
  end;
```

*Probes:* h2509; PasTree probe-b2 f01-f05.

### C.4.26 x2566 Field '%s.%s' contains Unicode string data but has odd offset

| | |
|---|---|
| **Text** | `Field '%s.%s' contains Unicode string data but has odd offset` |
| **`$WARN` id** | none - `{$HINTS}` only |
| **Default** | not a hint or warning in the probes |
| **Class** | codegen/linker/build |
| **Repro** | not reproduced |
| **Governed by** | [9.1.3](09-records.md) |

Resource and layout checks of string data. Not reproduced (packed records with
strings and Char arrays at odd offsets).

*Probes:* h2566.

### C.4.27 x2567 Type '%s' contains Unicode string data but %s

| | |
|---|---|
| **Text** | `Type '%s' contains Unicode string data but %s` |
| **`$WARN` id** | none - `{$HINTS}` only |
| **Default** | not a hint or warning in the probes |
| **Class** | codegen/linker/build |
| **Repro** | not reproduced |
| **Governed by** | [9.1.3](09-records.md) |

As 2566.

*Probes:* h2566.

### C.4.28 H2578 Inline function declared in interface section must not use symbol '%s'...

| | |
|---|---|
| **Text** | `Inline function declared in interface section must not use symbol '%s' declared in unit '%s' because this unit is not specified in USES statement of INTERFACE section` |
| **`$WARN` id** | none - `{$HINTS}` only |
| **Default** | on |
| **Class** | source |
| **Repro** | not reproduced |
| **Governed by** | [6.4.1](06-routines.md) |

An inline routine of an interface section using a symbol of a unit named only
in the implementation `uses`. Not reproduced: the shape gave H2443 at the
caller.

*Probes:* h2578.

### C.4.29 H2586 Legacy '$IFEND' directive found. Consider changing to '$ENDIF' or enab...

| | |
|---|---|
| **Text** | `Legacy '$IFEND' directive found. Consider changing to '$ENDIF' or enable $LEGACYIFEND` |
| **`$WARN` id** | none - `{$HINTS}` only |
| **Default** | on |
| **Class** | source |
| **Repro** | not reproduced |
| **Governed by** | [1.3.2](01-program-structure.md) |

A `{$IFEND}` closing a `{$IF}`. Not reproduced: `{$IF}...{$IFEND}` is silent
in dcc 37.0 in either `{$LEGACYIFEND}` state.

*Probes:* h2586, z2586.

### C.4.30 H2593 Code has no effect. Compiler generated temporary variable is cleared i...

| | |
|---|---|
| **Text** | `Code has no effect. Compiler generated temporary variable is cleared instead` |
| **`$WARN` id** | none - `{$HINTS}` only |
| **Default** | on |
| **Class** | source |
| **Repro** | not reproduced |
| **Governed by** | [5.1.1](05-statements.md) |

A statement that modifies a compiler temporary. Not reproduced: the candidate
shapes were E2064 or E2197.

*Probes:* h2593, z2593.

### C.4.31 H2596 %s

| | |
|---|---|
| **Text** | `%s` |
| **`$WARN` id** | none - `{$HINTS}` only |
| **Default** | on |
| **Class** | codegen/linker/build |
| **Repro** | not reproduced |
| **Governed by** | [1.3.1](01-program-structure.md) |

A free-text hint (output of an external linker on non-Windows targets).

### C.4.32 H2620 %s%s%s%s%s

| | |
|---|---|
| **Text** | `%s%s%s%s%s` |
| **`$WARN` id** | none - `{$HINTS}` only |
| **Default** | on |
| **Class** | codegen/linker/build |
| **Repro** | not reproduced |
| **Governed by** | [1.3.1](01-program-structure.md) |

A free-text hint of five slots; its source was not found.

### C.4.33 H2655 Inactive macro start

| | |
|---|---|
| **Text** | `Inactive macro start` |
| **`$WARN` id** | none - `{$HINTS}` only |
| **Default** | on |
| **Class** | source |
| **Repro** | not reproduced |
| **Governed by** | [1.3.2](01-program-structure.md) |

Not reproduced; `{$REGION}` in inactive code was silent.

*Probes:* h2655.

### C.4.34 H2656 Inactive macro end

| | |
|---|---|
| **Text** | `Inactive macro end` |
| **`$WARN` id** | none - `{$HINTS}` only |
| **Default** | on |
| **Class** | source |
| **Repro** | not reproduced |
| **Governed by** | [1.3.2](01-program-structure.md) |

As 2655.

*Probes:* h2655.

---

## C.5 Index of the error codes the chapters cite

Generated from the chapters: each `E`/`F` code and the sections whose text
names it. The rule is in the section; this table only finds it.

| Code | Sections |
|---|---|
| E1000 | [1.3.6](01-program-structure.md) |
| E1011 | [1.3.6](01-program-structure.md) |
| E1012 | [2.6.1](02-fundamental-types.md), [4.6](04-expressions-operators.md), [4.10](04-expressions-operators.md), [5.3.2](05-statements.md), [5.5.1](05-statements.md), [6.2.6](06-routines.md), [6.3.1](06-routines.md), [7.2.1](07-strings.md), [8.1.1](08-arrays.md), [9.1.3](09-records.md), [9.3.1](09-records.md), [16.3.1](16-generics.md), [19.3.2](19-rtti-attributes.md), [B.10](B-lexical-grammar.md) |
| E1019 | [5.5.1](05-statements.md), [5.5.2](05-statements.md) |
| E1025 | [1.3.6](01-program-structure.md), [6.10](06-routines.md) |
| F1026 | [1.2.1](01-program-structure.md), [1.3.3](01-program-structure.md) |
| F1027 | [1.1.2](01-program-structure.md), [1.2.2](01-program-structure.md) |
| E1030 | [1.3.2](01-program-structure.md), [1.3.3](01-program-structure.md), [1.3.6](01-program-structure.md), [6.5.1](06-routines.md), [6.6.1](06-routines.md), [6.7.1](06-routines.md), [9.1.1](09-records.md), [9.1.2](09-records.md), [17.2.1](17-anonymous-methods.md) |
| F1030 | [1.3.6](01-program-structure.md) |
| E1038 | [1.1.2](01-program-structure.md) |
| E1054 | [1.3.6](01-program-structure.md) |
| F1054 | [1.3.6](01-program-structure.md) |
| E1074 | [1.3.6](01-program-structure.md) |
| E1078 | [1.3.6](01-program-structure.md) |
| E2001 | [2.1.1](02-fundamental-types.md), [2.4.1](02-fundamental-types.md), [5.3.2](05-statements.md), [10.1.4](10-pointers-files.md) |
| E2002 | [10.2.1](10-pointers-files.md) |
| E2003 | [1.1.1](01-program-structure.md), [1.2.1](01-program-structure.md), [1.2.2](01-program-structure.md), [1.2.3](01-program-structure.md), [1.3.1](01-program-structure.md), [1.3.2](01-program-structure.md), [1.3.6](01-program-structure.md), [2.2.1](02-fundamental-types.md), [2.2.4](02-fundamental-types.md), [3.1.3](03-variables-constants.md), [3.2.1](03-variables-constants.md), [3.2.2](03-variables-constants.md), [3.3.2](03-variables-constants.md), [4.8](04-expressions-operators.md), [4.11.3](04-expressions-operators.md), [5.2.1](05-statements.md), [5.5.2](05-statements.md), [5.6.4](05-statements.md), [5.7](05-statements.md), [6.1.1](06-routines.md), [6.6.1](06-routines.md), [6.7.1](06-routines.md), [6.10](06-routines.md), [9.1.3](09-records.md), [9.3.1](09-records.md), [10.1.1](10-pointers-files.md), [11.1.1](11-classes.md), [11.1.2](11-classes.md), [11.1.3](11-classes.md), [11.4.1](11-classes.md), [11.5](11-classes.md), [12.1.1](12-inheritance-polymorphism.md), [13.1.4](13-properties-events.md), [14.1.1](14-interfaces.md), [14.1.2](14-interfaces.md), [14.2.2](14-interfaces.md), [15.2.1](15-class-mechanics-helpers.md), [15.2.2](15-class-mechanics-helpers.md), [15.3.1](15-class-mechanics-helpers.md), [15.3.2](15-class-mechanics-helpers.md), [15.3.3](15-class-mechanics-helpers.md), [15.3.4](15-class-mechanics-helpers.md), [16.1.1](16-generics.md), [16.2.1](16-generics.md), [16.3.1](16-generics.md), [16.4.1](16-generics.md), [17.1.1](17-anonymous-methods.md), [17.2.1](17-anonymous-methods.md), [17.3.1](17-anonymous-methods.md), [18.1.1](18-exceptions.md), [18.3.1](18-exceptions.md), [19.3.2](19-rtti-attributes.md), [20.7.1](20-memory-management.md), [B.2](B-lexical-grammar.md), [B.4.3](B-lexical-grammar.md), [B.11](B-lexical-grammar.md) |
| E2004 | [1.1.1](01-program-structure.md), [1.1.2](01-program-structure.md), [1.2.1](01-program-structure.md), [1.2.4](01-program-structure.md), [1.3.1](01-program-structure.md), [2.2.4](02-fundamental-types.md), [2.2.5](02-fundamental-types.md), [3.1.3](03-variables-constants.md), [3.3.1](03-variables-constants.md), [3.3.2](03-variables-constants.md), [5.2.1](05-statements.md), [5.5.1](05-statements.md), [6.3.1](06-routines.md), [8.1.1](08-arrays.md), [9.1.3](09-records.md), [9.3.1](09-records.md), [10.1.1](10-pointers-files.md), [11.1.1](11-classes.md), [13.1.4](13-properties-events.md), [14.2.2](14-interfaces.md), [16.3.1](16-generics.md), [17.3.1](17-anonymous-methods.md) |
| E2005 | [6.2.6](06-routines.md), [B.4.3](B-lexical-grammar.md) |
| E2006 | [9.1.2](09-records.md), [15.2.2](15-class-mechanics-helpers.md) |
| E2007 | [3.3.2](03-variables-constants.md), [10.1.1](10-pointers-files.md), [11.4.1](11-classes.md) |
| E2008 | [1.3.2](01-program-structure.md), [4.2](04-expressions-operators.md), [4.2.1](04-expressions-operators.md), [4.5](04-expressions-operators.md), [4.6](04-expressions-operators.md), [4.9](04-expressions-operators.md), [4.11.4](04-expressions-operators.md), [5.1.2](05-statements.md), [5.5.2](05-statements.md), [6.2.3](06-routines.md), [6.2.6](06-routines.md), [8.1.1](08-arrays.md), [8.2.2](08-arrays.md), [10.1.2](10-pointers-files.md), [10.2.1](10-pointers-files.md), [13.1.2](13-properties-events.md), [13.1.3](13-properties-events.md), [16.3.1](16-generics.md) |
| E2009 | [6.3.1](06-routines.md), [6.5.1](06-routines.md), [6.6.1](06-routines.md), [6.9](06-routines.md), [15.1.4](15-class-mechanics-helpers.md) |
| E2010 | [1.3.1](01-program-structure.md), [2.2.3](02-fundamental-types.md), [2.2.4](02-fundamental-types.md), [2.2.5](02-fundamental-types.md), [2.6.1](02-fundamental-types.md), [3.2.2](03-variables-constants.md), [3.2.3](03-variables-constants.md), [3.3.2](03-variables-constants.md), [4.2](04-expressions-operators.md), [4.2.1](04-expressions-operators.md), [4.5](04-expressions-operators.md), [4.8](04-expressions-operators.md), [4.9](04-expressions-operators.md), [4.11.3](04-expressions-operators.md), [4.11.4](04-expressions-operators.md), [5.1.1](05-statements.md), [5.3.2](05-statements.md), [5.4.1](05-statements.md), [5.5.1](05-statements.md), [5.5.2](05-statements.md), [5.7](05-statements.md), [6.2.5](06-routines.md), [6.2.6](06-routines.md), [6.3.1](06-routines.md), [6.5.1](06-routines.md), [6.6.1](06-routines.md), [6.9](06-routines.md), [7.3.2](07-strings.md), [8.1.1](08-arrays.md), [8.2.2](08-arrays.md), [9.1.3](09-records.md), [9.3.1](09-records.md), [10.1.2](10-pointers-files.md), [10.2.1](10-pointers-files.md), [12.1.1](12-inheritance-polymorphism.md), [12.4.1](12-inheritance-polymorphism.md), [14.1.1](14-interfaces.md), [14.2.1](14-interfaces.md), [14.4.1](14-interfaces.md), [15.2.2](15-class-mechanics-helpers.md), [15.3.3](15-class-mechanics-helpers.md), [15.3.4](15-class-mechanics-helpers.md), [16.2.1](16-generics.md), [16.3.1](16-generics.md), [16.5.1](16-generics.md), [17.1.1](17-anonymous-methods.md), [17.2.1](17-anonymous-methods.md), [17.3.1](17-anonymous-methods.md), [19.3.2](19-rtti-attributes.md), [B.4.3](B-lexical-grammar.md) |
| E2011 | [5.3.2](05-statements.md), [B.5.1](B-lexical-grammar.md) |
| E2012 | [1.3.2](01-program-structure.md), [2.1.1](02-fundamental-types.md), [2.2.2](02-fundamental-types.md), [2.2.5](02-fundamental-types.md), [4.5](04-expressions-operators.md), [5.3.1](05-statements.md), [5.4.1](05-statements.md) |
| E2014 | [1.3.1](01-program-structure.md), [3.1.3](03-variables-constants.md), [17.2.1](17-anonymous-methods.md) |
| E2015 | [1.3.2](01-program-structure.md), [4.2](04-expressions-operators.md), [4.2.1](04-expressions-operators.md), [4.3](04-expressions-operators.md), [4.5](04-expressions-operators.md), [4.6](04-expressions-operators.md), [4.9](04-expressions-operators.md), [8.1.1](08-arrays.md), [9.3.1](09-records.md), [10.1.2](10-pointers-files.md), [10.1.4](10-pointers-files.md), [10.2.1](10-pointers-files.md), [12.4.1](12-inheritance-polymorphism.md), [14.5.1](14-interfaces.md), [16.4.1](16-generics.md), [B.9](B-lexical-grammar.md) |
| E2016 | [4.8](04-expressions-operators.md), [4.11](04-expressions-operators.md), [4.11.4](04-expressions-operators.md), [8.3.1](08-arrays.md), [13.1.4](13-properties-events.md) |
| E2017 | [18.3.1](18-exceptions.md), [B.2](B-lexical-grammar.md), [B.6.2](B-lexical-grammar.md) |
| E2018 | [1.2.3](01-program-structure.md), [2.3.1](02-fundamental-types.md), [3.3.2](03-variables-constants.md), [4.8](04-expressions-operators.md), [4.11.4](04-expressions-operators.md), [5.5.2](05-statements.md), [5.7](05-statements.md), [8.1.2](08-arrays.md), [15.3.2](15-class-mechanics-helpers.md), [15.3.4](15-class-mechanics-helpers.md), [16.3.1](16-generics.md), [16.5.1](16-generics.md), [B.4.3](B-lexical-grammar.md), [B.5.2](B-lexical-grammar.md) |
| E2021 | [6.3.1](06-routines.md), [12.1.1](12-inheritance-polymorphism.md), [14.2.1](14-interfaces.md), [16.3.1](16-generics.md), [18.1.2](18-exceptions.md), [18.3.1](18-exceptions.md) |
| E2024 | [10.2.1](10-pointers-files.md) |
| E2025 | [5.6](05-statements.md), [5.6.3](05-statements.md) |
| E2026 | [3.1.3](03-variables-constants.md), [3.2.1](03-variables-constants.md), [3.2.2](03-variables-constants.md), [3.2.3](03-variables-constants.md), [4.10](04-expressions-operators.md), [5.3.2](05-statements.md), [5.4.1](05-statements.md), [6.2.5](06-routines.md), [9.1.3](09-records.md), [13.1.5](13-properties-events.md), [14.1.1](14-interfaces.md), [19.3.2](19-rtti-attributes.md), [B.6.1](B-lexical-grammar.md), [B.10](B-lexical-grammar.md) |
| E2027 | [9.1.3](09-records.md) |
| E2028 | [2.1.1](02-fundamental-types.md), [2.2.4](02-fundamental-types.md), [2.4.1](02-fundamental-types.md) |
| E2029 | [1.1.1](01-program-structure.md), [1.1.2](01-program-structure.md), [1.1.3](01-program-structure.md), [1.2.1](01-program-structure.md), [1.2.3](01-program-structure.md), [1.3.2](01-program-structure.md), [1.3.3](01-program-structure.md), [2.2.4](02-fundamental-types.md), [2.2.5](02-fundamental-types.md), [3.1.3](03-variables-constants.md), [3.3.2](03-variables-constants.md), [5.5.2](05-statements.md), [5.5.4](05-statements.md), [5.6.3](05-statements.md), [5.6.4](05-statements.md), [5.7](05-statements.md), [6.2.4](06-routines.md), [6.2.5](06-routines.md), [6.2.6](06-routines.md), [6.3.1](06-routines.md), [6.5.1](06-routines.md), [6.6.1](06-routines.md), [6.10](06-routines.md), [7.1.2](07-strings.md), [8.2.3](08-arrays.md), [9.1.2](09-records.md), [9.1.3](09-records.md), [9.3.1](09-records.md), [11.1.2](11-classes.md), [11.1.3](11-classes.md), [11.2.1](11-classes.md), [12.2.5](12-inheritance-polymorphism.md), [13.1.5](13-properties-events.md), [14.1.1](14-interfaces.md), [15.1.2](15-class-mechanics-helpers.md), [15.2.2](15-class-mechanics-helpers.md), [15.3.1](15-class-mechanics-helpers.md), [16.3.1](16-generics.md), [16.4.1](16-generics.md), [17.1.1](17-anonymous-methods.md), [17.2.1](17-anonymous-methods.md), [18.1.1](18-exceptions.md), [19.3.2](19-rtti-attributes.md), [B.4.2](B-lexical-grammar.md), [B.4.3](B-lexical-grammar.md), [B.5.2](B-lexical-grammar.md), [B.6.2](B-lexical-grammar.md), [B.8](B-lexical-grammar.md), [B.12](B-lexical-grammar.md) |
| E2030 | [5.3.2](05-statements.md) |
| E2032 | [2.1.1](02-fundamental-types.md), [5.5.1](05-statements.md) |
| E2033 | [1.3.1](01-program-structure.md), [2.3.1](02-fundamental-types.md), [6.2.2](06-routines.md), [6.2.6](06-routines.md), [6.3.1](06-routines.md), [6.6.1](06-routines.md), [7.3.2](07-strings.md), [10.1.2](10-pointers-files.md), [16.3.1](16-generics.md), [19.3.2](19-rtti-attributes.md), [20.2.1](20-memory-management.md) |
| E2034 | [6.2.5](06-routines.md), [13.1.4](13-properties-events.md), [17.2.1](17-anonymous-methods.md), [19.3.2](19-rtti-attributes.md) |
| E2035 | [1.2.3](01-program-structure.md), [2.6.1](02-fundamental-types.md), [3.1.3](03-variables-constants.md), [4.11.4](04-expressions-operators.md), [5.6](05-statements.md), [6.2.6](06-routines.md), [6.3.1](06-routines.md), [6.6.1](06-routines.md), [12.1.1](12-inheritance-polymorphism.md), [13.1.4](13-properties-events.md), [16.4.1](16-generics.md), [16.5.1](16-generics.md), [17.1.1](17-anonymous-methods.md), [19.3.2](19-rtti-attributes.md) |
| E2036 | [4.8](04-expressions-operators.md), [6.2.3](06-routines.md), [6.2.6](06-routines.md), [6.2.7](06-routines.md), [6.3.1](06-routines.md), [13.1.6](13-properties-events.md), [19.3.2](19-rtti-attributes.md) |
| E2037 | [1.1.2](01-program-structure.md), [3.3.2](03-variables-constants.md), [6.1.2](06-routines.md), [6.3.1](06-routines.md), [9.3.1](09-records.md), [11.1.3](11-classes.md), [12.2.1](12-inheritance-polymorphism.md), [15.1.1](15-class-mechanics-helpers.md), [15.1.4](15-class-mechanics-helpers.md) |
| E2038 | [B.2](B-lexical-grammar.md), [B.3](B-lexical-grammar.md) |
| F2047 | [1.2.1](01-program-structure.md) |
| E2052 | [1.1.1](01-program-structure.md), [B.6.3](B-lexical-grammar.md) |
| E2053 | [B.5.2](B-lexical-grammar.md) |
| E2054 | [4.8](04-expressions-operators.md), [4.11.2](04-expressions-operators.md), [17.2.1](17-anonymous-methods.md) |
| E2056 | [7.1.3](07-strings.md) |
| E2058 | [9.3.1](09-records.md), [11.1.3](11-classes.md), [16.3.1](16-generics.md) |
| F2063 | [1.1.2](01-program-structure.md), [1.2.1](01-program-structure.md), [1.3.6](01-program-structure.md) |
| E2064 | [3.2.2](03-variables-constants.md), [4.8](04-expressions-operators.md), [4.10](04-expressions-operators.md), [5.5.1](05-statements.md), [5.7](05-statements.md), [6.2.3](06-routines.md), [6.2.6](06-routines.md), [9.2.1](09-records.md), [13.1.1](13-properties-events.md), [20.2.1](20-memory-management.md) |
| E2065 | [1.3.1](01-program-structure.md), [1.3.2](01-program-structure.md), [3.3.2](03-variables-constants.md), [6.7.1](06-routines.md), [11.1.3](11-classes.md), [12.2.4](12-inheritance-polymorphism.md), [15.1.1](15-class-mechanics-helpers.md), [15.1.4](15-class-mechanics-helpers.md) |
| E2066 | [4.11.2](04-expressions-operators.md), [4.11.3](04-expressions-operators.md), [5.6.3](05-statements.md), [17.2.1](17-anonymous-methods.md), [18.1.1](18-exceptions.md), [18.3.1](18-exceptions.md), [B.2](B-lexical-grammar.md), [B.6.1](B-lexical-grammar.md), [B.6.3](B-lexical-grammar.md), [B.8](B-lexical-grammar.md) |
| E2067 | [1.1.3](01-program-structure.md), [6.2.3](06-routines.md), [6.2.4](06-routines.md), [6.2.7](06-routines.md), [19.3.3](19-rtti-attributes.md) |
| E2070 | [6.5.1](06-routines.md), [6.6.1](06-routines.md), [6.7.1](06-routines.md), [9.3.1](09-records.md), [11.1.3](11-classes.md) |
| E2073 | [5.6.4](05-statements.md), [18.1.1](18-exceptions.md) |
| E2074 | [5.6.4](05-statements.md) |
| E2076 | [4.8](04-expressions-operators.md), [6.3.1](06-routines.md), [15.2.1](15-class-mechanics-helpers.md), [15.3.3](15-class-mechanics-helpers.md), [B.8](B-lexical-grammar.md) |
| E2080 | [11.5](11-classes.md), [20.7.1](20-memory-management.md) |
| E2081 | [5.5.1](05-statements.md), [5.5.2](05-statements.md), [5.7](05-statements.md) |
| F2084 | [1.2.1](01-program-structure.md), [2.5.1](02-fundamental-types.md), [3.2.1](03-variables-constants.md), [4.2.1](04-expressions-operators.md), [5.5.2](05-statements.md), [5.6.4](05-statements.md), [6.5.1](06-routines.md), [9.1.3](09-records.md), [16.3.1](16-generics.md), [17.2.1](17-anonymous-methods.md), [18.1.2](18-exceptions.md) |
| E2086 | [1.1.2](01-program-structure.md), [2.5.1](02-fundamental-types.md), [9.3.1](09-records.md), [11.1.1](11-classes.md) |
| E2088 | [3.1.4](03-variables-constants.md) |
| E2089 | [3.2.1](03-variables-constants.md), [4.10](04-expressions-operators.md), [9.3.1](09-records.md) |
| F2092 | [1.2.1](01-program-structure.md) |
| E2094 | [6.3.1](06-routines.md), [6.9](06-routines.md) |
| E2096 | [12.1.2](12-inheritance-polymorphism.md) |
| E2097 | [5.6](05-statements.md), [18.2.1](18-exceptions.md) |
| E2098 | [4.2](04-expressions-operators.md), [4.2.1](04-expressions-operators.md), [B.10](B-lexical-grammar.md) |
| E2099 | [1.3.2](01-program-structure.md), [3.1.3](03-variables-constants.md), [4.2.1](04-expressions-operators.md), [4.4](04-expressions-operators.md), [B.5.1](B-lexical-grammar.md), [B.10](B-lexical-grammar.md) |
| E2100 | [2.1.1](02-fundamental-types.md), [9.1.2](09-records.md) |
| E2102 | [3.1.3](03-variables-constants.md), [B.5.1](B-lexical-grammar.md) |
| E2110 | [15.2.2](15-class-mechanics-helpers.md) |
| E2123 | [9.3.1](09-records.md) |
| E2124 | [3.3.2](03-variables-constants.md), [4.8](04-expressions-operators.md), [11.4.1](11-classes.md), [15.2.1](15-class-mechanics-helpers.md), [15.2.2](15-class-mechanics-helpers.md) |
| E2126 | [5.6](05-statements.md), [5.6.3](05-statements.md), [18.2.1](18-exceptions.md) |
| E2127 | [5.6.4](05-statements.md), [18.2.1](18-exceptions.md) |
| E2129 | [7.4.1](07-strings.md), [13.1.1](13-properties-events.md) |
| E2130 | [13.1.1](13-properties-events.md) |
| E2131 | [13.1.4](13-properties-events.md) |
| E2132 | [13.1.4](13-properties-events.md) |
| E2136 | [12.2.4](12-inheritance-polymorphism.md) |
| E2137 | [12.2.1](12-inheritance-polymorphism.md) |
| E2138 | [12.3.1](12-inheritance-polymorphism.md) |
| E2145 | [18.3.1](18-exceptions.md) |
| E2146 | [13.1.5](13-properties-events.md) |
| E2150 | [6.2.6](06-routines.md) |
| E2153 | [18.1.1](18-exceptions.md) |
| E2154 | [9.1.3](09-records.md) |
| E2155 | [10.2.1](10-pointers-files.md) |
| E2157 | [1.3.1](01-program-structure.md), [7.2.1](07-strings.md) |
| E2166 | [4.11.3](04-expressions-operators.md) |
| E2167 | [12.2.4](12-inheritance-polymorphism.md), [15.1.4](15-class-mechanics-helpers.md) |
| E2168 | [11.1.2](11-classes.md), [13.1.1](13-properties-events.md), [13.1.4](13-properties-events.md) |
| E2169 | [11.1.2](11-classes.md), [11.1.3](11-classes.md), [11.5](11-classes.md), [12.2.1](12-inheritance-polymorphism.md), [13.1.5](13-properties-events.md), [15.1.4](15-class-mechanics-helpers.md), [15.3.1](15-class-mechanics-helpers.md) |
| E2170 | [12.2.1](12-inheritance-polymorphism.md) |
| E2184 | [9.2.1](09-records.md) |
| E2188 | [11.2.1](11-classes.md), [13.1.2](13-properties-events.md), [13.2.1](13-properties-events.md) |
| E2189 | [3.1.5](03-variables-constants.md), [B.12](B-lexical-grammar.md) |
| E2191 | [1.1.3](01-program-structure.md), [B.12](B-lexical-grammar.md) |
| E2192 | [6.2.6](06-routines.md), [8.3.1](08-arrays.md), [19.3.2](19-rtti-attributes.md) |
| E2193 | [4.11](04-expressions-operators.md), [8.3.1](08-arrays.md) |
| E2194 | [2.2.5](02-fundamental-types.md), [3.1.5](03-variables-constants.md) |
| E2195 | [2.2.5](02-fundamental-types.md), [3.1.2](03-variables-constants.md) |
| E2196 | [3.1.2](03-variables-constants.md), [3.1.3](03-variables-constants.md) |
| E2197 | [1.3.1](01-program-structure.md), [4.8](04-expressions-operators.md), [5.1.1](05-statements.md), [5.7](05-statements.md), [6.2.2](06-routines.md), [6.2.3](06-routines.md), [6.2.6](06-routines.md), [6.2.7](06-routines.md), [6.3.1](06-routines.md), [13.1.1](13-properties-events.md), [19.3.2](19-rtti-attributes.md) |
| E2198 | [1.3.2](01-program-structure.md), [4.11.4](04-expressions-operators.md) |
| E2202 | [1.1.3](01-program-structure.md) |
| E2204 | [14.1.1](14-interfaces.md) |
| E2209 | [14.1.1](14-interfaces.md) |
| E2210 | [14.1.1](14-interfaces.md) |
| E2217 | [1.3.1](01-program-structure.md), [11.2.1](11-classes.md), [13.2.1](13-properties-events.md) |
| E2228 | [14.1.2](14-interfaces.md) |
| E2232 | [2.6.1](02-fundamental-types.md), [6.3.1](06-routines.md), [14.1.1](14-interfaces.md), [14.5.1](14-interfaces.md), [15.2.2](15-class-mechanics-helpers.md) |
| E2233 | [15.2.1](15-class-mechanics-helpers.md) |
| E2237 | [6.2.5](06-routines.md) |
| E2238 | [6.2.5](06-routines.md) |
| E2239 | [6.2.5](06-routines.md) |
| E2245 | [1.3.3](01-program-structure.md) |
| E2250 | [1.3.1](01-program-structure.md), [3.3.2](03-variables-constants.md), [5.6](05-statements.md), [6.3.1](06-routines.md), [6.6.1](06-routines.md), [9.3.1](09-records.md), [14.2.1](14-interfaces.md), [15.3.3](15-class-mechanics-helpers.md), [16.4.1](16-generics.md), [17.1.1](17-anonymous-methods.md), [17.2.1](17-anonymous-methods.md), [19.3.2](19-rtti-attributes.md), [B.4.3](B-lexical-grammar.md) |
| E2251 | [2.2.2](02-fundamental-types.md), [6.3.1](06-routines.md), [6.6.1](06-routines.md), [9.3.1](09-records.md) |
| E2252 | [6.3.1](06-routines.md), [9.3.1](09-records.md) |
| E2254 | [1.3.1](01-program-structure.md), [6.1.2](06-routines.md), [6.3.1](06-routines.md) |
| E2257 | [14.4.1](14-interfaces.md) |
| E2261 | [14.4.1](14-interfaces.md) |
| E2265 | [14.4.1](14-interfaces.md) |
| E2267 | [1.1.2](01-program-structure.md), [6.3.1](06-routines.md) |
| E2268 | [6.2.5](06-routines.md) |
| E2271 | [13.1.3](13-properties-events.md) |
| E2276 | [1.1.3](01-program-structure.md) |
| E2280 | [1.1.1](01-program-structure.md), [1.3.3](01-program-structure.md), [6.10](06-routines.md) |
| E2282 | [13.1.6](13-properties-events.md) |
| E2289 | [19.3.2](19-rtti-attributes.md) |
| E2291 | [14.2.1](14-interfaces.md), [14.2.2](14-interfaces.md), [14.4.1](14-interfaces.md) |
| E2295 | [9.2.1](09-records.md) |
| E2301 | [6.3.1](06-routines.md) |
| E2351 | [12.2.5](12-inheritance-polymorphism.md), [15.1.4](15-class-mechanics-helpers.md) |
| E2352 | [12.2.1](12-inheritance-polymorphism.md), [12.2.5](12-inheritance-polymorphism.md) |
| E2353 | [12.2.5](12-inheritance-polymorphism.md) |
| E2355 | [15.1.3](15-class-mechanics-helpers.md) |
| E2356 | [15.1.3](15-class-mechanics-helpers.md) |
| E2359 | [15.1.5](15-class-mechanics-helpers.md) |
| E2361 | [2.2.4](02-fundamental-types.md), [3.3.2](03-variables-constants.md), [11.2.1](11-classes.md) |
| E2362 | [11.2.1](11-classes.md) |
| E2371 | [11.1.3](11-classes.md) |
| E2375 | [9.2.1](09-records.md), [11.2.1](11-classes.md) |
| E2376 | [11.1.3](11-classes.md), [15.1.4](15-class-mechanics-helpers.md) |
| E2382 | [6.6.1](06-routines.md), [16.4.1](16-generics.md) |
| E2383 | [12.2.5](12-inheritance-polymorphism.md) |
| E2393 | [9.3.1](09-records.md) |
| E2394 | [9.2.1](09-records.md), [9.2.2](09-records.md) |
| E2398 | [9.2.1](09-records.md) |
| E2430 | [5.5.2](05-statements.md) |
| E2431 | [5.5.2](05-statements.md) |
| E2461 | [3.2.2](03-variables-constants.md) |
| E2465 | [9.2.1](09-records.md) |
| E2471 | [9.2.1](09-records.md), [9.2.2](09-records.md) |
| E2507 | [16.4.1](16-generics.md) |
| E2510 | [16.4.1](16-generics.md) |
| E2511 | [16.4.1](16-generics.md) |
| E2512 | [16.4.1](16-generics.md) |
| E2513 | [16.4.1](16-generics.md) |
| E2514 | [16.4.1](16-generics.md) |
| E2515 | [16.4.1](16-generics.md) |
| E2516 | [16.4.1](16-generics.md) |
| E2517 | [9.3.1](09-records.md) |
| E2531 | [16.3.1](16-generics.md), [16.5.1](16-generics.md) |
| E2532 | [16.5.1](16-generics.md) |
| E2533 | [16.2.1](16-generics.md) |
| E2535 | [16.2.1](16-generics.md) |
| E2552 | [16.4.1](16-generics.md) |
| E2553 | [16.4.1](16-generics.md) |
| E2555 | [6.3.1](06-routines.md), [6.9](06-routines.md), [17.1.1](17-anonymous-methods.md), [17.3.1](17-anonymous-methods.md) |
| E2568 | [16.4.1](16-generics.md) |
| E2569 | [9.1.3](09-records.md), [16.1.1](16-generics.md) |
| E2573 | [9.1.2](09-records.md) |
| E2574 | [6.3.1](06-routines.md), [8.1.1](08-arrays.md) |
| E2584 | [14.3.2](14-interfaces.md), [19.3.3](19-rtti-attributes.md), [20.6.1](20-memory-management.md) |
| E2599 | [11.1.2](11-classes.md), [11.1.3](11-classes.md), [15.3.1](15-class-mechanics-helpers.md) |
| E2601 | [11.5](11-classes.md), [20.7.1](20-memory-management.md) |
| E2603 | [16.4.1](16-generics.md) |
| E2609 | [19.2.1](19-rtti-attributes.md) |
| F2613 | [1.2.2](01-program-structure.md) |
| E2616 | [9.3.1](09-records.md), [9.4.1](09-records.md) |
| E2617 | [9.4.1](09-records.md) |
| E2618 | [9.4.1](09-records.md) |
| E2624 | [5.5.2](05-statements.md) |
| E2640 | [9.3.1](09-records.md), [9.4.1](09-records.md) |
| E2641 | [9.3.1](09-records.md), [9.4.1](09-records.md) |
| E2644 | [9.4.1](09-records.md) |
| E2645 | [9.4.1](09-records.md) |
| E2651 | [9.1.3](09-records.md), [9.4.1](09-records.md) |
| E2657 | [B.6.3](B-lexical-grammar.md) |
| E2658 | [B.6.3](B-lexical-grammar.md) |
| E2665 | [16.4.1](16-generics.md) |
| E2666 | [16.4.1](16-generics.md) |
| E2668 | [16.4.1](16-generics.md), [20.3.1](20-memory-management.md) |
| E2670 | [16.4.1](16-generics.md) |
| E2671 | [3.2.1](03-variables-constants.md), [7.4.1](07-strings.md), [8.2.3](08-arrays.md), [15.3.2](15-class-mechanics-helpers.md), [16.5.1](16-generics.md) |
