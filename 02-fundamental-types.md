# 02 — Fundamental & Simple Types

The type system underpins every later chapter. This chapter covers the
predefined simple types and the simple *user-defined* type forms (enumerations,
subranges, sets, aliases). Structured types have their own chapters: strings
[07](07-strings.md), arrays [08](08-arrays.md), records [09](09-records.md),
pointers [10](10-pointers-files.md), classes [11](11-classes.md).

Shared productions (`TypeRef`, `Ident`, `ConstExpr`) are in
[Appendix B](B-lexical-grammar.md).

## Chapter grammar umbrella

```ebnf
TypeSection = "type" { TypeDecl } ;
TypeDecl    = Ident [ GenericParams ] "=" [ "type" ] TypeSpec ";" [ HintDirectives ] ;
TypeSpec    = SimpleType | StringType | StructuredType | PointerType
            | ProceduralType | "type" "of" TypeRef ;
SimpleType  = OrdinalType | RealType ;
OrdinalType = IntegerType | CharType | BoolType | EnumType | SubrangeType ;
```

> The optional leading **`type`** in `TypeDecl` (`= type T`) creates a *distinct*
> type — see 2.5.1. This is a parser-visible distinction, keep it on the node.

---

## 2.1 Type categories

### 2.1.1 The type taxonomy

| | |
|---|---|
| **Introduced** | Pascal (pre-1995), extended over time |
| **Deprecated** | — |
| **Status** | ✅ Current |

Object Pascal types divide into: **simple** (ordinal, real), **string**,
**structured** (array, record, set, file, class, interface), **pointer**,
**procedural**, **variant**, and **generic** type parameters.

**Semantics & parsing notes**

- The parser needs this taxonomy to validate where a type may appear (e.g. only
  *ordinal* types are legal as `case` selectors, array index types, `set of`
  base, and `for` counters — recurring constraint).
- ⚠️ *The constraint is per POSITION, not one predicate.* dcc32 37.0 uses three
  different codes and does not draw the line in the same place each time:

  | position | non-ordinal | `Variant` | sparse enum |
  |---|---|---|---|
  | array index type | `E2001 Ordinal type required` | **`E2001`** | ok |
  | `set of` base | `E2001` (plus `E2028`, §2.4.1) | **`E2001`** | ok |
  | `case` selector | `E2001` | **accepted** | ok |
  | `for` counter | `E2032 For loop control variable must have ordinal type` | **`E2032`** | ok |
  | `if`/`while`/`until` | `E2012 Type of expression must be BOOLEAN` | **accepted** | n/a |

  A `record` with an `Implicit` operator to an ordinal is *not* rescued in any of
  the first four (verified for `case`); in a condition, a record with `Implicit`
  to `Boolean` **is** accepted, so a checker must exempt records there and only
  there. `array[Int64]` is `E2100 Data type too large`, and a 64-bit ordinal
  `set of` base is `E2001` rather than `E2028` — see §2.4.1, where the answer
  turns out to depend on the target.
- *AST:* a single `TypeRef`/`TypeDecl` node with a discriminant for the category.

---

## 2.2 Ordinal types

Ordinal types have a discrete, ordered set of values with `Ord`, `Pred`, `Succ`,
`Low`, `High`, `Inc`, `Dec` defined. They are the only types allowed as set
bases, array indices and `for` counters, and - but for a `Variant` - as `case`
selectors; the per-position codes and exceptions are in the 2.1.1 table.

### 2.2.1 Integer types

| | |
|---|---|
| **Introduced** | core types Pascal/D1; `Int64` Delphi 4; `UInt64`/`NativeInt`/`NativeUInt` 2009-era; `FixedInt`/`FixedUInt` XE8; `NativeInt` **weak alias** 12 Athens |
| **Deprecated** | — |
| **Status** | ✅ Current |

Predefined integer types of fixed or platform-dependent width.

**Grammar**

```ebnf
IntegerType = "ShortInt" | "SmallInt" | "Integer" | "LongInt" | "Int64"
            | "Byte" | "Word" | "Cardinal" | "LongWord" | "UInt64"
            | "NativeInt" | "NativeUInt" | "FixedInt" | "FixedUInt"
            | "Int8" | "Int16" | "Int32" | "UInt8" | "UInt16" | "UInt32" ;
(* these are predefined identifiers, NOT reserved words *)
```

**Example**

```pascal
var
  I: Integer;     // 32-bit signed
  B: Byte;        // 8-bit unsigned
  N: NativeInt;   // pointer-sized (32 or 64)
```

**Semantics & parsing notes**

- Integer type names are **predefined identifiers**, not keywords — they live in
  `System` and can in principle be shadowed (B.4). The lexer emits them as
  identifiers; resolution is semantic.
- ⚠️ *Platform-dependent widths:* `NativeInt`/`NativeUInt` are 32-bit on 32-bit
  targets and 64-bit on 64-bit targets. `LongInt`/`LongWord` are 32-bit on
  Windows and Android32 and **64-bit on every 64-bit POSIX target** (LP64:
  OSX64, OSXARM64, iOSDevice64, iOSSimARM64, Android64 - dccosx64,
  dccosxarm64, dcciosarm64, dcciossimarm64, dccaarm64 37.0, probed
  2026-10-12; Linux64 by Embarcadero's table). There they are types of their
  own - not Integer / Cardinal, and not Int64 / UInt64 either: `F(X: LongInt)`
  beside `F(X: Int64)` is two overloads, `G(Lg)` takes the LongInt one and
  `G(I64)` the Int64 one, a helper for Int64 is no LongInt's - and they
  compute as 64-bit operands (`Lg + I` is Int64, `Lw + I` UInt64, 4.2.1).
  With no overload of their own they rank by that width (6.3.1): beside
  `F(X: Integer)` and `F(X: Int64)` both `F(Lg)` and `F(Lw)` take the Int64
  one, beside `G(X: Cardinal)` and `G(X: UInt64)` `G(Lw)` the UInt64 one
  (dccosx64, dccosxarm64, dcciosarm64, dccaarm64 37.0, 2026-11-13). The
  RTL keys declarations on it (`$IF SizeOf(LongInt) = 8` in System,
  System.Types, System.Classes, System.SysUtils). `FixedInt`/`FixedUInt` are
  guaranteed 32-bit. A parser doesn't
  need the width, but a *semantic/type* layer does — record the nominal name and
  resolve width per target.
- ⚠️ *`Int8`/`Int16`/`Int32`/`UInt8`/`UInt16`/`UInt32` are real `System`-seeded
  aliases*, not book/documentation-only names — dcc-verified, dcc32 37.0:
  `System.pas` declares `Int8 = ShortInt`, `Int16 = SmallInt`, `Int32 = Integer`,
  `UInt8 = Byte`, `UInt16 = Word`, `UInt32 = Cardinal`, and all six resolve with
  **no `uses` clause at all** (`SizeOf` confirms 1/2/4/1/2/4 bytes respectively) —
  same implicit-`System`-seeding footing as `Integer`/`Byte` themselves (§1.2.4).
  They are C-interop-friendly spellings of existing types, not distinct types.
- ⚠️ *`LargeInt` exists but is NOT `System`-seeded* — dcc-verified, dcc32 37.0:
  a bare reference with no `uses` clause (and even `uses System.Types;`) is
  `E2003 Undeclared identifier`; it resolves only via `uses Winapi.ActiveX;`
  (`LargeInt = Int64`, unconditionally — `SizeOf` = 8 on this Win32 build).
  This contradicts a plausible-sounding claim that `LargeInt` is
  platform-width-dependent (32-bit on 32-bit targets): as declared and as
  probed here, it is a plain alias of `Int64` and does not vary with target
  width. Treat it as a Windows-interop alias requiring an explicit `uses`,
  not as a `System`-level integer type name.
- *Literal typing:* an integer literal takes the smallest predefined type holding
  it (see B.5.1) - the ladder starts at `ShortInt` for the constant's own type
  (3.2.1) and at `Integer` for what `var X := 5` infers (3.1.3).

### 2.2.2 Boolean types

| | |
|---|---|
| **Introduced** | `Boolean` Pascal; `ByteBool`/`WordBool`/`LongBool` D1 (interop) |
| **Deprecated** | — |
| **Status** | ✅ Current |

`Boolean` plus three interop variants of different sizes.

**Grammar**

```ebnf
BoolType = "Boolean" | "ByteBool" | "WordBool" | "LongBool" ;
```

**Semantics & parsing notes**

- `Boolean` has ordinal values `False=0`, `True=1`. The `*Bool` types treat any
  non-zero as `True` (interop with C/WinAPI) — relevant to constant folding, not
  parsing.
- Conditions in `if`/`while`/`until` guards require a Boolean type — no
  integer-to-Boolean coercion: `E2012 Type of expression must be BOOLEAN`, which
  dcc32 37.0 reports for an integer, real, char, enum, set, array, pointer,
  class, interface or procedural condition. Two things it accepts, and neither is
  guessable: a `Variant`, and a `record` with an `Implicit` operator to `Boolean`
  (the same record with `Implicit` to `Integer` is `E2012`). See the
  position table in §2.1.1.
- ⚠️ *`True` in a `*Bool` is ALL bits set, and a cast never normalizes a
  `Boolean`* (dcc64 37.0, run): after `BB := True`, `Byte(BB)` is 255,
  `Word(WB)` 65535, `Integer(LB)` -1, and so is the constant
  `Ord(LongBool(True))`; `Ord(ByteBool(5))` folds to 255. `Ord(BB)` is a
  `Byte` (4.11.4) holding 255, yet `I := Ord(BB)` into an Integer gives -1 -
  the value is sign-extended. `Boolean(5)` keeps 5: `Ord` prints 5 and
  `Bo = True` is FALSE, while `Writeln(Bo)` prints TRUE - a constant folder
  must not normalize a `Boolean` cast. `BB = True` with `BB := ByteBool(5)` is
  TRUE (a `*Bool` compares as nonzero).
- ⚠️ *Every Boolean operator yields `Boolean`, whatever `*Bool` operands it
  has*: `BB and BB`, `Bo and LB`, `LB xor LB`, `not WB`, `BB = Bo` infer
  `Boolean` (`GetTypeName` and `SizeOf` 1, dcc32 and dcc64). But as an
  overload argument a Boolean EXPRESSION - an operator result, a comparison,
  `not Bo`, the constant `True` - is no exact match for `Boolean`: with
  overloads for `Boolean`, `ByteBool`, `WordBool` and `LongBool`,
  `P(Bo and Bo2)`, `P(I > 0)`, `P(True)` are `E2251 Ambiguous overloaded call
  to 'P'`; only a VARIABLE (`P(Bo)`, `P(BB)`) picks its own overload.
  dcc64 37.0, 2026-10-30 (spec audit g2, local/probe-park/spec-audit/g2
  A3.dpr, C3.dpr, C4.dpr).

### 2.2.3 Character types

| | |
|---|---|
| **Introduced** | `AnsiChar`/`WideChar` D1/D2; **`Char` = `WideChar` since Delphi 2009** (was `AnsiChar` before) |
| **Deprecated** | — |
| **Status** | ✅ Current |

`Char` is the default character type — 2-byte `WideChar` (UTF-16 code unit) since
the 2009 Unicode migration.

**Grammar**

```ebnf
CharType = "Char" | "AnsiChar" | "WideChar" ;
```

**Semantics & parsing notes**

- `UCS2Char` and `UCS4Char` are System declarations, not compiler-provided
  character types: `UCS2Char = WideChar;` is an ordinary alias, and
  `UCS4Char = Cardinal;` is an INTEGER type (7.1.7). With `D: UCS2Char` and
  `C: UCS4Char`, `D := 'a'` compiles and `C := 'a'` is `E2010 Incompatible
  types: 'Cardinal' and 'Char'`. dcc64 37.0, 2026-10-31 (PasTree audit
  E1-45, local/probe-park/specfu/E1-45 U4.dpr).

- ⚠️ *Version-sensitive aliasing:* before Delphi 2009 `Char = AnsiChar` (1 byte);
  from 2009 `Char = WideChar` (2 bytes). A spec-accurate parser targeting multiple
  versions must resolve `Char` per target version.
- *A character constant for an `AnsiChar`* is narrowed at compile time:
  `W1061 Narrowing given WideChar constant (#$4E2D) to AnsiChar lost
  information` where the compiler's code page (7.3.2) does not hold it as
  one byte - an assignment, a typed constant, a field of a constant record,
  a `case` label over an AnsiChar selector, a comparison (`AC = #$100`), an
  element of a character set constructor, `A[1] := #$100`. The four hex
  digits are the character's. `#$80..#$FF` are AnsiChar constants already
  (WideChars under `{$HIGHCHARUNICODE ON}`, and then `#$E9` for an AnsiChar
  is W1061 where the code page lacks U+00E9); the other way,
  `W1063 Widening given AnsiChar constant (#$E9) to WideChar lost
  information`, is said only where the compiler code page is multi-byte and
  the byte no character of it (7.3.2). dcc64 and dcc32 37.0, 2026-11-28 (PasTree local/warnings/probe-b3 mx/lit, idxlit, litcmp, s07).
- A single-quote 1-char literal is `Char`-compatible (B.6.1) - in
  parentheses too, and an inline `if` whose branches are each such a
  literal or a Char value: `Ch := ('x')`, `Ch := if B then 'a' else 'b'`,
  `Ch := if B then 'a' else Ch` all compile (dcc64 37.0, 2026-10-12). Its
  overload behaviour is in 6.3.1.

### 2.2.4 Enumerated types

| | |
|---|---|
| **Introduced** | Pascal; **explicit ordinal values** D-early; **`{$SCOPEDENUMS}`** ~2009 |
| **Deprecated** | — |
| **Status** | ✅ Current |

A type defined by listing its named values; values are ordinals `0,1,2,…` unless
explicit values are assigned.

**Grammar**

```ebnf
EnumType   = "(" EnumElem { "," EnumElem } ")" ;
EnumElem   = { AttributeGroup } Ident [ "=" ConstExpr ] ;   (* 19.3.2 *)
```

**Example**

```pascal
type
  TSuit  = (Clubs, Diamonds, Hearts, Spades);
  TError = (errNone = 0, errIO = 10, errFatal = 99);  // explicit values
```

**Semantics & parsing notes**

- ⚠️ *An element may carry attribute groups* (dcc64 37.0, 2026-11-20, PasTree
  spec audit g6 A03, CB): `TE = ([Tag] e1, [Tag, Tag] e2 = 5, e3)` and an
  anonymous `var V: ([Tag] v1, v2)` compile, the groups standing before the
  element's name, any number of them (`[A][B(1)] e2`). They are checked as
  any group is (19.3.2): an unknown name is `W1074 Unknown custom attribute`,
  a class that is no `TCustomAttribute` `E2010`, an undeclared argument
  `E2003`. The ordinals do not change. A group with no element after it,
  `(e1, [Tag] )`, is one `E2029 Identifier expected but ')' found`.
- *Explicit values* make the enum *non-contiguous* (a "sparse" enum). A sparse enum
  is still an **ordinal type and usable everywhere one is** — as an array index, a
  `set of` base, a `case` selector and a `for` counter. (An earlier revision of
  this section claimed the opposite; dcc32 37.0 accepts
  `array[(spA = 0, spB = 10, spC = 99)] of Integer` and `set of` that type. What
  can still fail is the `set of` *cardinality* rule — an explicit value above 255
  is `E2028`, §2.4.1 — not sparseness.)
- ⚠️ *An explicit value is cut to its low 32 bits, silently.* dcc64 37.0
  compiles `(h0 = $100000005)`, `(e0 = -$8000000000000000)` and
  `(j0 = $80000000)` with no diagnostic, and `Ord` of them prints 5, 0 and
  -2147483648; `set of` the first two is legal, since their values ARE 5 and
  0. So a checker reads the value as the signed 32-bit integer of its low
  bits before applying the cardinality rule.
- ⚠️ *Scope of element names:* by default enum element identifiers are injected
  into the **enclosing scope** (so `Clubs` is directly visible). With
  `{$SCOPEDENUMS ON}` they must be qualified (`TSuit.Clubs`). This changes
  name resolution — the parser/semantic layer must honour the directive state at
  the type's declaration site.
  - An explicit ordinal may name an EARLIER value of the same enumeration
    bare even when the values are scoped: `{$SCOPEDENUMS ON} TE = (seA = 3,
    seB = seA + 2)` compiles (`TE.seA + 2` too). dcc32 / dcc64 37.0,
    2026-10-13 (PasTree audit B43, B4-12).
  - The state is **positional**, not per-unit: one unit routinely toggles it
    around a group of declarations, so "honour at the declaration site" means
    tracking WHERE each `{$SCOPEDENUMS}` directive sits in the token stream,
    not keeping a single flag.
  - `{$PUSHOPT}`/`{$POPOPT}` (1.3.4) save and restore it along with the
    letter switches. dcc-verified: `{$SCOPEDENUMS ON} … {$PUSHOPT}
    {$SCOPEDENUMS OFF} TOpen = (Gamma,…) {$POPOPT} TAfter = (Epsilon,…)` —
    bare `Gamma` compiles, bare `Epsilon` is E2003.
  - ⚠️ *An ANONYMOUS enum is exempt* — necessarily, since there is no enum type
    name to qualify its values with, and scoping them would leave them
    unreachable by any spelling. dcc-verified under `{$SCOPEDENUMS ON}`:
    `TNeededToDo = set of (SetChecked, CallClick)` still admits bare
    `Include(S, SetChecked)`, while a named enum's bare value in the same unit
    is `E2003`. Real code depends on it — that declaration is `FMX.StdCtrls`'
    `TCustomSwitch`, and the unit carries `{$SCOPEDENUMS ON}` at line 14.
  - ⚠️ *Ignoring the directive is worse than a missing diagnostic* — a leaked
    value can SHADOW a type visible through the implicit `System` scope or a
    used unit, silently corrupting resolution downstream: `System.Threading`
    (whole unit under `{$SCOPEDENUMS ON}`) declares `TLoopStateFlags =
    (Exception, …)`; injected, that `Exception` VALUE captures the heritage
    reference in `EAggregateException = class(Exception)`, and every
    inherited-member lookup below it fails.
- ⚠️ *"Enclosing scope" for a TYPE nested inside a class/record/interface is NOT
  that struct's own member scope — it is the struct's OWN enclosing scope,
  climbing past every level of nesting, all the way to the `interface`/
  `implementation` SECTION the outermost struct sits in.* Nesting an enum
  inside a class only namespaces the TYPE name (`TFoo.TInner`); it never
  namespaces the VALUES, no matter how many classes deep the enum sits, and
  regardless of `private`/`protected`/`public` on the enum or its container.
  dcc-verified:
  - A `private type TInner = (ivOne, ...)` nested in class `A` resolves
    `ivOne` bare inside a method of a completely UNRELATED class `B` in the
    same unit.
  - The same nested enum, declared in the `interface` section, resolves
    `ivOne` bare from a DIFFERENT unit that merely `uses` this one — even
    though the enum's own visibility is `private` (unit-private normally
    blocks cross-unit access to the TYPE name itself — `TA.TInner` from
    outside correctly gets `E2361 Cannot access private symbol` — but the
    literal VALUES leak regardless, as if injected at the interface section
    directly).
  - The same shape declared in the `implementation` section instead stays
    unit-local (no cross-unit leak) — ordinary implementation-section
    privacy, unaffected by the nesting quirk above.
  - A LOCAL nested type inside a routine body is the one case that stays
    properly scoped: its enum's values are NOT visible outside that routine
    (real E2003) — a routine is not a struct, so the climb never starts.
  - A GENERIC type is a struct like any other here: `TG<T> = class public
    type TE = (geA, geB); public F: (gaX, gaY); end` puts `geA` and `gaX` at
    the section too - bare in TG<T>'s own method bodies, in an unrelated
    class's methods, in the main block and in another unit that uses this
    one. The type's parameter list opens no namespace the values stay
    behind. dcc32 / dcc64 37.0, 2026-10-13 (PasTree audit B41, A3-04).
- ⚠️ *An injected value is a declaration of the scope it is injected into*,
  and it clashes there like any name - `E2004` (dcc64 37.0, probed 2026-09-27):
  with a `var`, `const`, `type`, routine or `label` of the same name declared
  before or after it (`type TE = (G, H); var G: Integer;` fails, and so does
  the reverse order), with another enum's value (`TA = (G, H); TB = (G, K)`),
  with the enum's own type name (`type G = (G, H)`), and across the two
  sections of a unit (§1.1.2). A nested type's enum clashes at the section the
  climb above ends in: its value against a unit-level `var`, not against a
  field or method of its own class. What compiles: a scoped enum's values, a
  used unit's name, a generic type of the value's name (its arity is part of
  it), and anything in a nested scope - a routine's parameter or local, a
  field of a class.
- ⚠️ *Default storage size follows the ordinal RANGE, not the element count* —
  dcc-verified, dcc32 37.0, via `SizeOf` on a variable of each enum type:

  | shape | ordinal range | `SizeOf` |
  |---|---|---|
  | 3 named elements, no explicit values | `0..2` | **1 byte** |
  | 256 named elements, no explicit values | `0..255` | **1 byte** (boundary — still ok) |
  | 257 named elements, no explicit values | `0..256` | **2 bytes** |
  | 2 named elements, explicit value up to 300 (`spA = 0, spB = 300`) | `0..300` | **2 bytes** |
  | 1 element with an explicit `65535` | `0..65535` | **2 bytes** (boundary) |
  | 1 element with an explicit `65536` or `70000` | `0..65536` | **4 bytes** |
  | `(z1 = -1, z2)`, `(u1 = -1, u2 = 127)`, `(s1 = -128, s2 = 127)` | signed, fits ShortInt | **1 byte** |
  | `(w1 = -129, w2)`, `(v1 = -1, v2 = 200)`, `(r1 = -1, r2 = 32767)` | signed, fits SmallInt | **2 bytes** |
  | `(t1 = -32769, t2)`, `(q1 = -1, q2 = 32768)` | signed, beyond SmallInt | **4 bytes** |
  | any of the above under `{$Z4}`/`{$MINENUMSIZE 4}` | — | **4 bytes** |

  So the size is the smallest of 1, 2 or 4 bytes whose range holds the
  type's `Low..High`, however those are reached - by element count or by
  an explicit value. When `Low >= 0` that is the UNSIGNED range: **1 byte**
  while the maximum is `≤255`, **2 bytes** up to `65535`, **4 bytes** above
  it, and the lower bound itself does not matter (`(c1 = 5, c2 = 9)` and
  `(o1 = 1, o2 = 256)` are 1 and 2 bytes). When `Low < 0` it is the SIGNED
  range: ShortInt, SmallInt, then 4 bytes - `(v1 = -1, v2 = 200)` is 2 bytes
  although 200 would fit a byte unsigned. dcc64 37.0, 2026-10-31 (PasTree
  audit E1-50, local/probe-park/specfu/E1-50 BB.dpr prints `1222414 12412`).
  On top of
  that, `{$Z2}`/`{$Z4}`/`{$MINENUMSIZE n}` (§1.3.1) raises the result to a
  floor — a directive-state fact the type-layout pass must consult per
  declaration site, the same positional tracking as `{$SCOPEDENUMS}` above.
  An implicit element after an explicit one continues from it, so
  `(g1, g2 = 300)` spans `0..300` and takes 2 bytes.
- *AST:* `EnumType { elements: [ { name, explicitValue? } ], scoped: bool }`.

### 2.2.5 Subrange types

| | |
|---|---|
| **Introduced** | Pascal (pre-1995) |
| **Deprecated** | — |
| **Status** | ✅ Current |

A type restricted to a contiguous sub-range of an existing ordinal type.

**Grammar**

```ebnf
SubrangeType = ConstExpr ".." ConstExpr ;
```

**Example**

```pascal
type
  TDigit = 0..9;
  TUpper = 'A'..'Z';
```

**Semantics & parsing notes**

- ⚠️ *Parser ambiguity with sets/case:* `lo..hi` ranges appear in subrange types,
  set constructors (B.9), `case` labels, and array bounds. The `..` token is the
  marker; the surrounding context determines the production.
- ⚠️ *A `(` at the start of a subrange TYPE opens an enumerated type* (2.2.4),
  in every type position (dcc64 37.0, probed 2026-09-26): a type declaration
  `T = (-1)..1`, the type of a var, field, typed constant or inline var, an
  array index in any dimension (`array[(-1)..1]`, `array[0..1, (N - 1)..N]`),
  `set of (0)..7`, `array of (-1)..1` - all `E2029 Identifier expected` or,
  with a name inside, `E2004 Identifier redeclared` (`(N - 1)..N` declares N
  as an enumeration value). A lower bound that must be parenthesized is
  written with a leading factor, `T = 1 * (N - 1)..N`; a `(` later in the
  type is harmless (`0..(N - 1)`). In EXPRESSION positions a range takes the
  parenthesis: `case` labels `(-1)..1:`, variant-part labels `(-1): (...)`,
  set elements `[(-1)..1]`.
- *A bound that is an expression* (`N + 1..20`, `Ord('a')..Ord('z')`,
  `Succ(N)..High(Byte)`, `Low(Byte)..100`, `SizeOf(Integer)..10`,
  `Length('abc')..10`, `Chr(65)..Chr(90)`, `N * 100..N * 1000`) makes a
  subrange of its value's ordinal type, folded as a constant: an argument
  of it ranks by that range as any subrange's (6.3.1: a `6..20` takes
  F(ShortInt) over F(Byte) over F(SmallInt), the `Chr` one F(Char) over
  F(string)). dcc64 37.0, 2026-11-13 (PasTree local/cov-exprs-2026-11 m7).
- ⚠️ *Where the upper bound ends* (dcc64 37.0, probed 2026-09-27). Both
  bounds are whole expressions (`ConstExpr`), relational operators included -
  `T = False..1 < 2` and `T = False..1 = 1` are valid, with the bounds
  `1 < 2` and `1 = 1`. The one exception is the declared type of a variable
  of a `var`/`threadvar` section and of a typed constant (a class's or
  record's `const` too), where `=` introduces the initializer: there a
  top-level `=` ends the upper bound of the subrange that closes the type -
  directly, or as the element of `set of` or of an array - so
  `const A: 0..31 = 5;`, `var V: 0..31 = 7;` and
  `const S: set of 0..31 = [1, 2];` are initialized declarations. Only `=`:
  `const A: False..1 < 2 = True;` has the bound `1 < 2` and the value
  `True`. The lower bound still takes `=` (`const A: 1 = 1..True = True;`
  compiles), so does an array index inside its brackets
  (`const A: array[False..1 = 1] of Integer = (1, 2);`), and so do the
  fields of a record or class, a `class var` and a `var` section in a record
  or class body - fields, where no initializer can follow. A local
  variable's `=` is taken for the initializer and refused as such (`E2195
  Cannot initialize local variables`), as is a thread variable's (E2194).
- Bounds must be compile-time constants of the same ordinal base type.
- *The base type is the bounds' type, whatever spells them* (dcc64 37.0,
  probed 2026-10-12): an enumeration value (`TWork = dMon..dTue`) makes an
  enumeration subrange and a constant (`const N = 5; TNeg = -N..N`) an
  integer one, exactly as literals do. Overload resolution sees it -
  `P(W)` with `W: TWork` takes `P(X: TDay)` beside `P(X: Integer)`,
  `Q(V)` with `V: TNeg` takes `Q(X: Int64)` beside `Q(X: string)` -
  and so does a condition: `if W then` is `E2012`. `Pred` / `Succ` / `Low` /
  `High` of an enumeration or Char subrange give the BASE type (`Succ(W)` is
  `TDay`; dcc's E2010 prints `Enumeration`, but `P(High(TES))` takes
  `P(X: TE)` - dcc64 37.0, 2026-10-30, spec audit g2 D1.dpr); of an integer
  subrange `Integer` - the step rule of 4.11.4, which owns these result types.
- ⚠️ *The HOST of an integer subrange* is the first of ShortInt, Byte,
  SmallInt, Word, Integer, Cardinal, Int64 that holds its bounds: `0..127`
  a ShortInt, `0..128` and `0..255` a Byte, `0..256` and `-1..255` a
  SmallInt, `0..32768` a Word, `0..65536` and `-1..65535` an Integer,
  `0..3000000000` a Cardinal, `0..5000000000` an Int64. The host gives the
  variable its size and its signedness, and the sign and range warnings
  read it, not the base type: beside an operand of another sign a subrange
  mixes as its host does (4.2.1, 4.5: a `0..128` is unsigned as a Byte is,
  a `0..300` is neither unsigned nor able to be negative and never mixes),
  a comparison with a constant is decided against the HOST's values (4.5),
  and a value going to it is measured by the host's size and the
  subrange's own bounds (2.6.1, W1071 / W1072). A builtin type is its own
  host; `NativeInt` / `NativeUInt` are Integer / Cardinal on Win32 and
  Int64 / UInt64 on Win64, and every rule that reads a host differs between
  the two compilers there and nowhere else. dcc64 / dcc32 37.0, 2026-11-28 (PasTree local/warnings/probe-b4
  cmp_*, op_*, assign: 43 operand types against each other under every
  operator, on both compilers).
- *AST:* `Subrange { lo, hi, baseType }`.

---

## 2.3 Real (floating-point) types

### 2.3.1 Predefined real types

| | |
|---|---|
| **Introduced** | Pascal/D1; `Real` redefined to `Double` (D2+); `Real48` = legacy 6-byte |
| **Deprecated** | `Real48` discouraged |
| **Status** | ✅ Current |

Floating-point and fixed-scaled numeric types.

**Grammar**

```ebnf
RealType = "Real" | "Single" | "Double" | "Extended" | "Comp" | "Currency" | "Real48" ;
```

**Semantics & parsing notes**

- ⚠️ *`Extended` is platform-dependent:* 10 bytes on Win32, **16 bytes aligned to
  16 on OSX64** (macOS Intel; Linux64 the same by Embarcadero's table, not
  probed), and **8 bytes (`Double`'s size, not `Double`) on Win64 and every ARM target** (OSXARM64,
  iOS, Android) - dcc32 / dcc64 / dccosx64 / dccosxarm64 / dcciosarm64 /
  dccaarm / dccaarm64 37.0, probed 2026-10-12 (`SizeOf(Extended)` and
  `record A: Byte; E: Extended end`: 10 / 24, 8 / 16, 16 / 32). System.pas
  and System.Math key on it (EXTENDEDIS16BYTES). Code relying on 80-bit precision is not portable —
  a semantic layer must resolve `Extended` per target.
- ⚠️ *`Real` has `Double`'s representation but is a type of its own, and so
  is `Extended` on Win64:* a `var D: Double` parameter refuses a Real
  argument (`E2033 Types of actual and formal var parameters must be
  identical: Double and Real`), a `var E: Extended` one refuses a Double
  (`E2033 ... Extended and Double`), `R.ToString` finds no Double helper
  (`E2018 Record, object or class type required`), and `O(X: Real)` and
  `O(X: Double)` are two overloads, not a duplicate. This is unlike a true
  alias: `LongInt` to a `var Integer` and `WideChar` to a `var Char`
  compile. A type layer must not put Real into Double's identity group.
  dcc64 37.0, 2026-10-31 (PasTree audit E1-44,
  local/probe-park/specfu/E1-44 RL.dpr, `-DBAD` for the errors, RO.dpr).
- `Currency` is a 64-bit integer scaled by 10 000 (4 decimal places) — exact
  decimal arithmetic for money; not a binary float.
- `Comp` is a legacy 64-bit integer-valued float; avoid in new code.
- ⚠️ *`Real48` and `Comp` are COMPILER-PROVIDED, not declared in `System.pas`* —
  so a semantic layer must seed both names itself, and a grep of the RTL source
  will mislead you into thinking otherwise: `System.pas` mentions `Real48` only
  in a `NODEFINE` directive (a C++ header-generation hint) and inside comments.
  dcc resolves both in a unit with no `uses` clause, and long-lived code still
  uses them. Same family of trap as the
  intrinsic ROUTINES in B.4.3, several of which appear in the source only as
  record FIELDS.
- ⚠️ *`Extended80` is compiler-provided too* - the 10-byte x87 storage type,
  `NODEFINE Extended80` its only mention in `System.pas`, known to every
  target (dcc32, dcc64, dccaarm, dccaarm64, dcciosarm64, dccosx64,
  dccosxarm64 37.0, 2026-10-12). `SizeOf(Extended80)` is 10 aligned to 8
  (`record A: Byte; E: Extended80 end` is 24), except where `Extended` is the
  16-byte type (OSX64: 16 aligned to 16, it IS `Extended`) and on OSXARM64,
  where its 10 bytes align to 16 (the record is 32). It is a real type of its
  own on Win64 - `E := D` of an `Extended` (`Double`) compiles.
- Real literals (B.5.2) default to `Extended`/`Double` - except that one
  written like a Currency (no exponent, at most four fractional digits) is a
  `Currency` constant on both compilers and infers `Currency` on Win64 (3.1.3,
  3.2.1).

---

## 2.4 Set types

### 2.4.1 `set of` ordinal

| | |
|---|---|
| **Introduced** | Pascal (pre-1995) |
| **Deprecated** | — |
| **Status** | ✅ Current |

A bitset over the values of a small ordinal base type.

**Grammar**

```ebnf
SetType = "set" "of" OrdinalType ;
```

**Example**

```pascal
type
  TSuits = set of TSuit;
var
  Hand: TSuits;
begin
  Hand := [Clubs, Spades];
  if Clubs in Hand then ...;
end;
```

**Semantics & parsing notes**

- ⚠️ *Base-type limit:* the base ordinal type must have **no more than 256
  possible values**, and ordinal values must be in `0..255`. Both failures share
  one code — `E2028 Sets may have at most 256 elements` — including a negative
  lower bound: `set of -5..5` is `E2028`, not a separate range message. So are
  `set of Word`, `set of Integer`, `set of 0..256` and an enum with an explicit
  value above 255. `set of Byte` and `set of 0..255` are the legal boundary.
  A non-ordinal base is `E2001` (§2.1.1). Three exceptions to the above, all
  probed against dcc 37.0:

  - `set of Char` / `set of WideChar` is only a **warning**
    (`W1050 WideChar reduced to byte char in set expressions`), not an error.
  - a **64-bit ordinal** base is `E2001 Ordinal type required`, not `E2028` —
    `Int64` and `UInt64` on every target, and `NativeInt`/`NativeUInt` **only
    where the target makes them 64-bit**: the same `set of NativeInt` is `E2028`
    under `dcc32` and `E2001` under `dcc64`. So the code follows the WIDTH, not
    the spelling, and a checker needs the target to answer.
    A **subrange** with literal bounds follows the same width rule: its host
    type is 64-bit, and the base `E2001`, when the bounds fit neither
    `Integer` nor `Cardinal` together - `set of 0..$FFFFFFFF` and
    `set of -2147483648..0` are `E2028`; `set of 0..$100000000`,
    `set of -1..$FFFFFFFF` and `set of -2147483649..0` are `E2001`, and so is
    `set of -$8000000000000000..0` (a hex bound above `High(Int64)` reads as
    its `Int64` bits, B.5.1). Probed on dcc32 and dcc64 37.0, the same
    answers.
  - the `*Bool` interop types are `E2028` — including `ByteBool`, which is a
    single byte. `set of Boolean` is fine, so this is about the type and not
    about its size.
  - a **Char subrange** base is reduced to a byte char like `set of Char`
    and is never `E2028`, however far its bounds reach: `set of 'a'..#$100`,
    `set of #0..#300` and `set of #$410..#$42F` (directly or through a
    named `TCyr = #$410..#$42F`) are `W1050`; so is `set of 'a'..'z'`.
    The integer rule holds for every integer spelling: `set of
    0..%111111111` (binary, 511) is `E2028` like `set of 0..511`. Probed
    on dcc32 and dcc64 37.0, 2026-10-12, the same answers.
- *W1050, where.* `WideChar reduced to byte char in set expressions` is
  said (a) of a set TYPE whose base is `Char` / `WideChar`, a subrange of it
  or of character literals - `set of Char`, `set of TSub` for `TSub =
  'a'..'z'`, a variable's `set of Char` written in place - at the type; and
  (b) of `X in S` whose LEFT operand is a WideChar value: a `Char` variable,
  `U[1]` of a string, `Char(AC)`, a character literal (`'a' in [C]`) -
  whatever the right operand is (a constructor, a `set of AnsiChar`
  variable or constant, `['a'..'z'] + ['0'..'9']`), an empty `[]` excepted.
  Silent: an `AnsiChar` on the left (`AC in [C]`, `A[1] in [...]`,
  `AnsiChar(C) in [...]`), `Ord(C) in [1, 2]`, a constructor assigned
  (`S := ['a', C]`), `case C of`. A constant element of the constructor
  that is no byte character is `W1061` (2.2.3) whatever the left operand:
  `AC in [#$4E2D]`. Reported at the token after the right operand (1.3.6).
  dcc64 and dcc32 37.0, 2026-11-28 (PasTree local/warnings/probe-b3 s07, p03).
- Set *values* are written with the set-constructor `[ … ]` (B.9), which collides
  syntactically with array indexing — disambiguated by position.
- Operators: `+` (union), `-` (difference), `*` (intersection), `in`,
  `=`/`<>`/`<=`/`>=` (subset/superset). See ch.04.
- *Compatibility:* two set types are assignment-compatible when their base
  types are of one ordinal family - the integers (`set of Byte`, `set of
  0..5`, `set of 10..20` all meet), the characters (`set of Char` is a set
  of AnsiChar and meets `set of AnsiChar` and `set of 'a'..'z'`), Boolean,
  or one enumeration with its subranges and distinct copies (`type TE`); the
  bases' ranges do not matter.
  Sets of two enumerations, or an integer and a character set, do not
  meet. A set converts to nothing but a set (and a record through its
  `Implicit`) - no Variant, no array - and a `[...]` converts to no Variant.
  How a set argument and a `[...]` rank among overloads, and the type of a
  set expression, are 6.3.1 (*Sets*). dcc64 37.0, 2026-11-06.
- *AST:* `SetType { baseType }`.

---

## 2.5 User-defined simple types & aliases

### 2.5.1 Type aliases — weak vs. distinct

| | |
|---|---|
| **Introduced** | Pascal; distinct-type `type T = type Base` D-early; **`NativeInt` as weak alias** 12 Athens |
| **Deprecated** | — |
| **Status** | ✅ Current |

`type T = Base` introduces a **weak alias** (same type identity for assignment;
shares RTTI). `type T = type Base` introduces a **distinct type** (separate type
identity and RTTI, still assignment-compatible with the base in most contexts).

**Grammar**

```ebnf
(* the optional leading "type" in TypeDecl marks a distinct type *)
TypeDecl = Ident "=" [ "type" ] TypeSpec ";" ;
```

**Example**

```pascal
type
  TMyInt  = Integer;        // weak alias — same type as Integer
  TFooId  = type Integer;   // distinct type — own RTTI, own overload identity
```

**Semantics & parsing notes**

- ⚠️ *Keep the `type` marker on the AST.* The distinct-vs-weak choice affects
  **overload resolution** (a distinct type can select a different overload),
  **RTTI** (distinct types get their own type info), and implicit conversions.
- The leading `type` here is the reserved word `type` used as a *modifier*, not a
  section header — distinguish by position (inside a `TypeDecl` RHS).
- ⚠️ *`X = X` is the RE-EXPORT idiom of a NESTED type over a same-unit `X`.*
  Inside a class or record, the right side of `type X = X;` means the
  enclosing unit's `X` declared earlier in the SAME unit. dcc32 37.0-probed:
  with a unit-level `TMode` enum, a class declaring `public type TMode =
  TMode;` compiles, and `THost.TMode.AllLocal` is that enum's value. FMX
  re-exports two types through classes this way, each over a type of its
  own unit (`TOverlayMode = TOverlayMode deprecated ...` in
  FMX.MultiView.Types, `TItemAppearanceObjectsClass =
  TItemAppearanceObjectsClass` in FMX.ListView.Appearances).

  Everywhere else the right side finds the symbol being declared, and the
  declaration is `E2086 Type 'X' is not yet completely defined`:
  - at unit level, even when a used unit declares `X` - `uses ra; type TRec
    = TRec; TMode = TMode;` is E2086 for the record and for the enum alike,
    in the interface and in the implementation section;
  - nested in a class, when the outer `X` comes from a USED unit - `public
    type TMode = TMode;` over `ra`'s TMode is E2086, and dcc64 then stops
    with `F2084 Internal Error: AV00A11FB3(009F0000)-R00000010-0`.
  dcc64 37.0, 2026-10-31 (PasTree audit E1-35,
  local/probe-park/specfu/E1-35: R.dpr / rb.pas and R3.dpr / rd.pas for the
  unit level, R2, R4, R5 for the nested used-unit case, R6.dpr / rf.pas
  for the same-unit case that compiles).

  A resolver that binds the right side AFTER declaring the left gets a type
  whose definition is itself: no error, and every member reached through it
  silently missing. In the re-export case the lookup has to exclude the
  symbol being declared.
- *AST:* `TypeAlias { name, baseType, distinct: bool }`.

### 2.5.2 Hint directives on type declarations

| | |
|---|---|
| **Introduced** | `deprecated`/`platform`/`library` Delphi 6/7; `experimental` later |
| **Deprecated** | — (these *produce* deprecation) |
| **Status** | ✅ Current |

Declarations may carry hint directives that the compiler reports on use -
types, and every other declaration that takes one; this section holds the
rule of the use for all of them.

**Grammar**

```ebnf
HintDirectives = { "deprecated" [ StringLiteral ] | "platform" | "library" | "experimental" } ;
```

**Example**

```pascal
type
  TOld = Integer deprecated 'use TNew';
```

**Semantics & parsing notes**

- These are **directives** (B.4.2), legal as identifiers elsewhere; here they
  trail a declaration. `deprecated` may take an optional message string.
- Relevant to this reference's own **Deprecated** field: this is the mechanism by
  which the compiler marks something deprecated.
- *AST:* attach `hints[]` to the declaration node.

Everything below is the rule of the four warnings a hint directive causes -
W1000 (`deprecated`), W1001 (`library`), W1002 (`platform`), W1003
(`experimental`), [C.2.1-C.2.4](C-diagnostics.md) - and applies to every
declaration that takes one, not to types alone (variables and constants 3.1,
routines 6.5.1, fields and methods 11.x, a unit's heading 1.2.1). Probed,
dcc64 37.0 (dcc32, dccosx64, dccaarm64 where said), 2026-11-27, PasTree
local/warnings/probe-b1 (`src/*.txt`, a probe's name in brackets).

- *What is marked.* The symbol the directive is written on. Several
  directives mark it with each (`procedure P; deprecated; platform;`,
  `platform deprecated 'x'` with no `;` between, `C = 1 platform deprecated`):
  a use reports one message per directive, in the order of the numbers. A
  word repeated is accepted for `platform` (`platform; platform;` - one
  message) and refused for `deprecated` (`deprecated 'a'; deprecated 'b'` -
  `E1030 Invalid compiler directive: 'DEPRECATED'`). An enumeration VALUE
  takes none (`(eA deprecated, eB)` is E2029), a property takes none
  (13.1.5). After a hint directive a method takes no other directive but
  `abstract`: `virtual; deprecated; abstract;` compiles, `deprecated;
  virtual;` and `virtual; abstract; deprecated;` are `E2169 Field definition
  not allowed after methods or properties` (the word is read as the next
  field) [c04, c07, c08, c09, c06, c03].
- *The members of a marked type are marked with it* - for a class, an
  interface, an `object`, a class helper and a record helper: `C.M`, `C.F`,
  `C.Prop`, `TOld.ClassProc`, `TOld.NestedConst`, `Intf.M` report the MEMBER
  (`W1000 Symbol 'M' is deprecated`, without the type's text). Not for a
  record: `R.F`, `R.M` and `TRec.Const` of a `record ... end deprecated`
  report nothing for the member. Only the members the type declares itself -
  an inherited one reached through it is the ancestor's (`TOld.Create`,
  `C.BaseMethod` are silent for the member) - and one level: a type nested
  in the marked type is marked (`TOld.TNested` reports `TNested`), the
  nested type's own members are not. A class that already has a member
  marked with the directive cannot take it: `end deprecated;` after a
  `procedure N; deprecated;` member is E1030. An alias of a marked type is
  a symbol of its own and is not marked (`TAlias = TOld;` reports `TOld` at
  that line and nothing where `TAlias` is used); its members still are,
  being the class's (`TAlias.OwnProc`). An enumeration's values are not
  marked by the type (`oeA` of a deprecated enumeration is silent, `TOldEnum.oeA`
  reports the type) [a03, b01, c01, e08, a05, a15, e06].
- *An implementation heading's directive.* A standalone routine's
  implementation heading may write one the interface declaration does not
  (`procedure C; platform;` in the implementation): the symbol is marked
  from that heading on - a use above it in the unit is silent, a use below
  it and every importer's reports - and joins the declaration's own
  (`deprecated` in the interface, `platform` on the heading: both). A
  `deprecated 'text'` on both keeps the interface's text. A METHOD's
  implementation heading (`procedure TC.M; deprecated;`) does not mark the
  method - `C.M` is silent everywhere - and only silences its own body, see
  the context rule [c10, c13, g03, a12].
- *A use is every place the name is bound* (3.3.2), read after overload
  resolution - the routine a call's arguments chose, the one of a
  procedural target's signature for a name with no call (`P := Ov`, `P :=
  @Ov`), the one a call with no argument takes for a bare `Ov;`. In a type
  position (a variable's, field's, parameter's or result's type, an
  ancestor, `class of`, `^T`, `set of`, `array of`, an alias's right side, a
  generic argument or constraint, an `on` handler's type, an attribute -
  with or without its `Attribute` suffix, reported by the class's name), in
  an expression (a call, a value, `@P`, a cast, `is` / `as`, `SizeOf`,
  `TypeInfo`, `Low`, `NameOf`, `absolute V`, an `exports` entry), in a
  constant expression (a constant's value, an array bound, a subrange, a
  case label, a default parameter value, a property's `index` / `default`,
  an attribute's argument, a record constant's field label for a marked
  field), in a property's `read` / `write` / `stored` specifier (at the
  property's declaration - a use of the PROPERTY then says nothing about
  its accessors, and neither does an implicit default-property index),
  after `inherited` (named or bare), and for the INTERFACE's method named
  in a resolution clause (`function I.M = Impl;` reports a marked `I.M`).
  A `with` changes nothing. A generic type is named with its arity
  (`'TOldG`1'`); `TG<TOld>` reports `TOld` [a01, a02, a05, a10, b05, c05,
  e06, u07, a04].
- ⚠️ *The declaration's own name is no use, and in the declaring unit a
  directive holds from the END of its declaration.* A class naming itself
  in its members, a forward class used before its completion (`TFwd =
  class;` ... `F: TFwd;` ... `TFwd = class ... end deprecated;`), a
  routine's heading: silent. After the declaration the unit's own uses
  report like anyone's, the name segments of an implementation heading
  excepted (`procedure TOld.M(A: TOld)` reports the parameter's type, not
  the qualifier). One exception to the order: the target of a pointer type
  declared BEFORE the marked type (`PF = ^TFwd2;` above `TFwd2 = class ...
  end deprecated`) is reported - dcc resolves it at the end of the type
  section [a03, a12].
- ⚠️ *A type named through its unit is reported in a type position and not
  in an expression.* `var X: U.TOld;`, `class(U.TOldC)`, `array of U.TOld`,
  `on U.EOld do`, `[U.OldAttribute]` report; `U.TOld(I)`, `C is U.TOldC`,
  `SizeOf(U.TOld)`, `TypeInfo(U.TOld)`, `U.TOldC.Create`,
  `TList<U.TOld>.Create` and the `U.TOldC` of `U.TOldC.Make` do not (the
  member `Make` still does). A routine, a variable or a constant named
  through its unit reports as without it. This is the compiler's gap, not a
  rule to rely on [c01, e01, e02].
- ⚠️ *The place silences its own kind.* A message of a kind is not reported
  inside the body - local declarations and statements, nested routines and
  anonymous methods included, the heading excluded - of
  - a standalone (unit-level or nested) routine marked with that kind:
    `OldA` calling `OldB`, or itself;
  - a method of a type marked with that kind (a record counts here), and a
    method whose own IMPLEMENTATION heading writes the directive;
  and nowhere in a unit whose heading carries the kind (1.2.1). The
  directive on a method's declaration in the class does NOT silence its
  body: `procedure TC.OldM` (declared `deprecated` in a class that is not)
  reports the `OldF` it reads and its own recursive call. The kinds are
  independent - a `deprecated` routine reports the `platform` symbols it
  uses, and the reverse [a03, b02, c02, g03, u05].
- ⚠️ *Messages dcc raises where no name stands.* They are the uses the
  compiler makes itself; each is at parity only as far as stated.
  - *A dispatched call is reported a second time.* A call of a marked
    `virtual` / `dynamic` instance method - not a class method, not a
    constructor, not after `inherited`, not one declared `overload` - is
    reported at the name and once more at the line of the `end` closing the
    routine, anonymous method or main block it stands in, one message per
    call. A property read or written through such an accessor is silent at
    the use and reported there too (`C.P := C.P + 1` over a virtual
    deprecated `GetP` / `SetP`: both at the `end`). That second message
    answers to the state after the `end` (1.3.6), not to the one at the call
    [a02, a15, c03, e03, c14, g02].
  - *An `override` of a marked method is reported at the override's name* -
    `procedure V1; override;` over `procedure V1; virtual; deprecated;`, the
    text included - unless the ancestor declares the method `overload`
    (then no override of the set reports, whichever it overrides). The
    override itself is not marked: a call through the descendant is silent
    [a02, a15, e06, g02].
  - *A class's method bound to an interface's.* A class that lists an
    interface binds each of the interface's methods (the base interfaces'
    too) to a method of its own or of an ancestor, by name and signature or
    by a resolution clause; when that method is marked it is reported at
    the class's line, and once more at the line of the token ending the
    type section (not for an `overload`). Both answer to the state at that
    token - a class under `{$WARN SYMBOL_DEPRECATED OFF}` is reported when
    the section's end is past the `ON`. A descendant does not repeat its
    ancestor's interfaces. The interface's own marked method implemented by
    an unmarked one reports nothing [f01, e07, a02].
  - *Not at parity in PasTree* (docs/coverage.md): a marked class operator
    (`A + B`, an `Implicit` / `Explicit` conversion - dcc names it
    `'&op_Addition'`, `'&op_Implicit'`, ...), the `GetEnumerator` /
    `MoveNext` / `Current` of a `for ... in`, a name in a `{$IF}`
    expression (`{$IF Declared(OldProc)}` reports), and the abstract method
    W1020 names (`TC.Create` over a marked abstract method reports it)
    [b04, a16, c11, c12].
- *Where and under which state.* The message stands on the line of the
  name. dcc prints a use in a type position, a member named through its
  type (`TC.OldClassM`) and an operator twice - the same line and text; a
  tool compares rows, not counts. The state read is the token after the
  name (1.3.6). The state at the DECLARATION is irrelevant: a symbol
  declared under `{$WARN SYMBOL_DEPRECATED OFF}` or `ERROR` warns where it
  is used like any other. The text is `Symbol '<name>' is deprecated`, with
  `: '<text>'` when the directive writes one - the literal's value (`'it''s'`
  prints `it's`), an empty one included (`deprecated ''` prints `: ''`); the
  name is the bare declared name, never qualified. Every target compiler
  reports `platform` alike - dcc32, dcc64, dccosx64, dccaarm64 [a11, a13,
  c04, e01].
- *From a compiled unit.* A `.dcu` carries the directives of every symbol,
  of the unit heading, the members' share of their type's, and one written
  on an implementation heading alone: a program compiled against the `.dcu`
  gets the rows it gets from the source. One loss: `deprecated ''` is
  stored as `deprecated`, and dcc itself then prints no text [b07, c04
  with the sources removed, local/warnings/probe-b1/dcuonly.sh].

---

## 2.6 Type identity & compatibility

### 2.6.1 Identity, compatibility, assignment-compatibility

| | |
|---|---|
| **Introduced** | Pascal (pre-1995) |
| **Deprecated** | — |
| **Status** | ✅ Current |

Three distinct relations the semantic layer must implement: **type identity**
(same declared type), **compatibility** (operable together), and
**assignment-compatibility** (RHS may be assigned to LHS).

**Semantics & parsing notes**

- *Not a parsing concern but a semantics one* — listed so the type-checker built on
  this AST has a defined contract:
  - Two named types are identical only if they originate from the **same
    declaration** (structural equivalence is *not* used for named types). This is
    why `type T = type Integer` differs from `Integer`.
  - Subrange types are compatible with their base and with every other
    subrange of the same base - overlap is not required: with `TA = 1..5`
    and `TB = 10..20`, `A := B` of two variables compiles with no diagnostic
    (spec audit g2 A4.dpr).
  - ⚠️ *Numeric narrowing needs NO cast* (dcc-verified, dcc32 37.0): assigning a
    wider ordinal to a narrower one (`SmallInt := Int64Var`) is plain assignment-
    compatible, not a type error. A *variable* source silently truncates (or
    raises `ERangeError` under `{$RANGECHECKS ON}`). ch.04's `TypeName(Expr)`
    cast exists for explicit intent / reference reinterpretation, never as a
    requirement for a narrowing assignment to compile. Real to integer is no
    narrowing: `I := D` is `E2010 Incompatible types: 'Integer' and 'Double'`
    (`Trunc`/`Round`).
  - ⚠️ *A CONSTANT source out of the target's range is an ERROR unless the
    target is a 32- or 64-bit integer.* (This note used to call it a warning
    throughout.) `E1012 Constant expression violates subrange bounds`: `B :=
    300` (Byte), `Sh := 200`, `W := 70000`, `W := -1`, `B := 255 + 1`, a
    user subrange (`A := 0`, `A := 10` for `1..5`, an enumeration subrange's
    `E := e3`), a constant argument (`PB(300)` for `X: Byte`), and any
    NEGATIVE constant into an unsigned 32/64-bit (`C := -1`, `U64 := -1`).
    Only a too-large or too-small value into `Integer`, `Cardinal` or `Int64`
    is `W1012` and compiles: `I := 3000000000`, `I := $FFFFFFFF`, `I :=
    -2147483649`, `I := 5000000000`, `C := 5000000000`, `I64 :=
    18446744073709551615`, a named `const KC = 3000000000` alike (the
    exact split is the next note's). A cast
    silences both (`B := Byte(300)` compiles, truncating), and a non-constant
    operand anywhere does too (`B := A + 300`). dcc64 and dcc32 37.0,
    2026-10-30 (spec audit g2, local/probe-park/spec-audit/g2 A5.dpr, A6.dpr,
    A9.dpr).
    The rule is one for every place a constant goes to an ordinal target:
    an assignment, an initialized declaration (`var X: Byte := 300`, `const
    K: Byte = 300`, `var G: Byte = 256`), a routine's argument, a `for`
    bound (`for I := 0 to 3000000000` over an Integer is W1012, as the
    assignment is), an element of a `[...]` against an open array's or a
    dynamic array's element type (`PB([1, 300])`, `DA := [1, 256]` for an
    `array of Byte`), an index (8.1) and a `case` label (5.3.2). A `[...]`
    read as a SET takes integer elements from 0 to 255 whatever the set's
    base: `S := [256]` and `I in [1, 300]` are E1012, while `S := [11]` for
    a `set of 1..10` compiles. An inferred variable has the literal's type:
    after `var Y := 3000000000` (a Cardinal) `Y := -1` is E1012, after `var
    Q := 300` (an Integer) `Q := -1` compiles. dcc64 37.0, 2026-11-21
    (local/probe-park/sa4-const R1, R2, R5, P1; spec audit g1 LitVar).
    The same rule, same verdicts (E1012, W1012 for a 32/64-bit target), at
    the places that are assignments in all but name: a parameter's DEFAULT
    value (`B: Byte = 300`, `S: TSub = 9` for `1..5`, `C: Cardinal = -1`;
    `I: Integer = 3000000000` is W1012), the value of `Exit(V)` in a
    function against its result (`Exit(300)` for a Byte, `Exit(-1)` for a
    Cardinal), each element and field of an aggregate `(...)` initializer
    at any depth (`(1, 300)` for an `array[0..1] of Byte`, `((1, 2), (3,
    256))`, `(B: 300)`, `(R: (S: 6))`, an `array[TE] of TSub = (1, 2, 8)`)
    - one report a line, as everywhere: `(1, 300, 2, 400)` on one line is
    one E1012, the same table over two lines two - a short string's index
    (7.1.3) and a `[...]` for a set whose type is written in place (`W:
    set of Byte = [1, 256]`, `W := [0, 300]`). dcc64 37.0, 2026-11-26
    (PasTree local/sa10-2026-11/probes/e E1-E5). A constant folded from a
    cast (`TSub(3) + 10`) or from `Low` / `High` of a static array variable
    (`A[Low(A) - 1]`) is checked alike (E2 lines 27-28), and so is a
    constant argument of an overloaded routine against the parameter of
    the overload chosen (`PO(300)` for `PO(B: Byte)` beside `PO(S:
    string)`, E1 line 25).
  - ⚠️ *E1012 or W1012: by the constant's own size and the target's host*
    (2.2.5), which the note above states only for the common cases. A
    constant outside the target's range is judged so (dcc64 / dcc32 37.0, 2026-11-28 (PasTree local/warnings/probe-b4
    lit, lit0, litarg, litconstarg, tconst, ivar, defpar, litinl, litres,
    litexit, litfor, litopen: 76 constants into 43 targets at each site, the
    same verdicts at every one and on both compilers):
    - a constant whose own type is 64-bit - its value is below
      -2147483648 or above 4294967295, or a cast or an intrinsic says so
      (`Int64(-1)`, `Trunc(X)`, `High(Int64)`) - is `E1012` for a target
      whose host is under 4 bytes and for a UInt64 (a negative value), and
      `W1012` for every other target: `C := -2147483649`, `C :=
      Int64(-1)` and `X5G := Int64(-1)` of a `0..5000000000` are W1012,
      `B := 5000000000` and `U64 := Int64(-1)` E1012. A UInt64 value above
      High(Int64) is W1012 for an Int64 (`I64 := $FFFFFFFFFFFFFFFF`) -
      except 9223372036854775808, which goes to an Int64 unsaid;
    - a constant of 32 bits or less is `E1012`, but for one case: a
      CARDINAL value (2147483648 .. 4294967295) going to a target of a
      SIGNED host that holds the value read as an Integer is `W1012` -
      `I := $FFFFFFFF`, `I := 3000000000`, and also `Sh := $FFFFFFFF`,
      `Sm := 4294967295` and `SN := $FFFFFFFF` of a `-5..5` (-1 fits
      them), while `Sh := $80000000`, `B := $FFFFFFFF`, `Su :=
      $FFFFFFFF` of a `0..9` and `RMI := 2147483648` of a
      `0..2147483647` are E1012.
    The W1012 stands at the token after the constant (the `;`, `,`, `)`,
    `:` or `do` that follows it), where its state is read (1.3.6).
  - ⚠️ *A value for an integer target that does not hold its range is
    silent by default and `W1071` / `W1072` on request*
    (`IMPLICIT_INTEGER_CAST_LOSS`, `IMPLICIT_CONVERSION_LOSS`, both off).
    The source's values - a variable's type, a subrange's own bounds, an
    operator's by what it computes in (4.2.1: `B + B2` is 0 ..
    High(Integer), `Sh + Sh` all of Integer, `B + C` a Cardinal) - are
    measured against the target's: held, nothing; else `W1072 Implicit
    conversion may lose significant digits` when the source's host is
    LARGER than the target's, and `W1071 Implicit integer cast with
    potential data loss` when it is not (`Sh := B`, `C := I`, `U64 :=
    Sh`, `I64 := U64`, `Su := Sh` for a `0..9`, `X3 := W` for a
    `0..300`: W1071; `B := I`, `Sh := Sm`, `C := I64`, `Su := Sm`:
    W1072). `Sh := Su`, `I := RMI`, `C := B + B2` are silent. The same at
    every place a value goes to a target: an assignment, a value or
    `const` argument, an element for an open array, `Result :=`,
    `Exit(V)`, an initialized inline variable, both bounds of a `for`,
    a field, a property's setter - not an index, a cast, `Inc` / `Dec`,
    `SetLength`, `Copy`. A constant never (its range is E1012 / W1012's);
    a typed constant is a variable. An enumeration's value for a subrange
    of it is W1071 alike (`ES := E`, `ES := Succ(ES)`).
    The names: a type by its own name, a builtin by its canonical one
    (`NativeInt` is 'Int64' or 'Integer', `DWORD` 'Cardinal'); the value
    of an operator, and of `Length`, `High`, `Ord`, `Abs`, `Succ`,
    `Pred`, `Trunc`, `Round`, `Sqr`, `Hi`, `Lo`, by what it computes
    in - 'signed 32-bit integer', 'unsigned 32-bit integer', 'signed 64-bit
    integer', 'unsigned 64-bit integer', and for `Ord` of a character or
    an enumeration 'unsigned 16-bit integer', 'signed 8-bit integer'; `not
    X` keeps X's name. One quirk: the value of `+ - * div mod or xor`
    over a UInt64 and a signed operand (the W1073 mix of 4.2.1) reports
    no loss at all (`B := Sh + U64` is the W1073 alone). dcc64 / dcc32 37.0, 2026-11-28 (PasTree local/warnings/probe-b4
    assign, valarg, constarg, result, exit, inl, openarr, forv, opl_*, n2).
    The row stands at the token after the value.
  - ⚠️ *Assignment-compatibility IS the implicit conversion of a lone value
    parameter of a routine that is not overloaded.* `d := v` and `F(v)`
    against `procedure F(A: T)` compile for the same pairs - 2,870 of
    2,870 (70 values - variables of 39 types, literals, constants, results,
    casts, fields, properties, elements, operators - against 41 types), so
    6.3.1's conversions are this relation's, and a candidate of an overload
    set takes LESS than it (6.3.1: a typed pointer or a PChar to a class
    reference, a PChar to a ShortString, an interface to the untyped
    Pointer reach no overload). `Result :=`, a function's own name, `Exit(X)`,
    a `for` counter and its bounds and a `for-in` variable from its element
    (`for B in DA` of a Byte over `array of Integer` compiles, `for I in SE`
    of an Integer over a `set of TE` and `for AC in S` of an AnsiChar over a
    string are `E2010`) are this relation too - except that a set of
    characters walks byte characters any character variable takes (5.5.2:
    `for C in S` of a Char over a `set of AnsiChar` compiles). Its edges,
    observed:
    - between two types: a Char and an AnsiChar VARIABLE convert neither way
      (`E2010`), a WideChar is Char; an enumeration and its subranges, and
      two subranges of one, convert whatever their ranges (`E := ES`, `ES :=
      ES2` for `ES = e1..e2`, `ES2 = e2..e3`); a Variant goes to no
      character, pointer, class, class reference, procedural type, set,
      static array or record without `Implicit` (`E2010`), to IInterface /
      IUnknown alone among the interfaces (a cast checked at run time; `IA :=
      V` is `E2010`); `Integer := LongBool`, `Int64 := Currency`, `NativeInt
      := Pointer`, `TClass := Obj`, `TObject := ClassRef`, an array or a
      procedural type from a class, an interface or a class reference, a set
      or a record from a class are `E2010`; ANY pointer - the untyped one, a typed one, PChar, PPointer -
      goes to every class reference (`TClass := PI`, `TComponentClass :=
      PI`) but a typed one to no class (`TObject := PI` is `E2010`, `TObject
      := Ptr` compiles); an interface to the untyped Pointer (`Ptr := Intf`),
      to no typed pointer; a typed pointer type is nominal under `{$T-}`
      (`PI := PI2`, `PInteger := PI` are `E2010`) and meets those of its base
      under `{$T+}` at the statement (10.1.2); a procedural value goes to
      procedural types alone - `Pointer := P0` of a parameterless procedure
      variable and `Variant := RP0` of a `reference to` one are `E2010`, while
      a parameterless FUNCTION value is called (`I := F0` compiles, `Ptr :=
      F0` is `E2010 'Pointer' and 'Integer'`, `Ptr := G1` of a procedure
      needing an argument `E2035`); a `reference to` value goes to another
      `reference to` type of its signature, a plain or method value to a
      `reference to` one, a distinct copy `type TP1` and TP1 both ways; a
      `reference to` type is an interface, so an instance of a class that
      lists it goes to it (`R := Impl`, `R := TImpl.Create()` for `TImpl =
      class(TInterfacedObject, TRefF)`; the paren-less `R := TImpl.Create`
      is the constructor's method reference, `E2010`), a class, interface or
      class reference that does not to no procedural type;
    - for any target that is no procedural type, a constructor named through
      a class without parentheses is CALLED, its value the class constructed
      (5.7): `A := TB.Create` for `A: TA` is `E2010 'TA' and 'TB'` as `A :=
      TB.Create()` is, and `H := TC2.Create` for `H: TC<string>`, `TC2 =
      class(TC<Integer>)`, `E2010 'TC<string>' and 'TC2'` (dcc64 37.0,
      2026-11-27, PasTree local/probe-park/gaps G5, G6) - unlike a
      procedure named alone, which is its address;
    - by the value: a one-character literal goes to Char, WideChar and
      AnsiChar (`AC := 'a'`, `C := Chr(65)`), a longer one to no character
      (`C := 'ab'`, `C := #13#10` are `E2010`); a string literal or a true
      string constant to PChar / PAnsiChar (`PC := KS`; a TYPED one is
      `E2010`) and to a static array of Char it does not overflow (`CA :=
      'ab'` and `CA := 'abcd'` for `array[0..3] of Char`; longer literals not
      probed); an integer constant 0 -
      a literal or folded from literals - to every pointer (`P := 0`, `PI :=
      0`, `PC := 0`, `P := 0 + 0`), never to a class or a procedural type,
      and a named `K0 = 0` to none (`E2010`); `@X` under `{$T-}` to every
      typed pointer, under `{$T+}` to those of X's type alone (`PByte := @I`
      is `E2010` there); a TYPE NAME is a class reference (`TClass :=
      TComponent`, `Pointer := TComponent` compile, `TObject := TComponent`
      and `Variant := TComponent` are `E2010`), an interface's its GUID where
      it has one (`G := IA` without one is `E2232`); a string literal goes to
      a TGUID only as a typed constant or an initialized global (`var G:
      TGUID = '{...}'`), not in a statement or an inline variable (`E2010`).
    dcc64 37.0, 2026-11-06 (local/type-conv-2026-11/m2: Set A 2,870
    assignments, Set N the same as calls of a routine that is not
    overloaded, Sets X and Y 377 shapes).
  - *The declarations that take a value take what the assignment takes,*
    and dcc reports the same `E2010 Incompatible types: 'Dst' and 'Src'` at
    the value: an initialized variable (`var GS: string = 5`, `var GI:
    Integer = 1.5` - 'Integer' and 'Double'), a typed constant (`const CBo:
    Boolean = 1`), an inline variable with a type (`var LI: Integer :=
    'x'` - 'Integer' and 'Char'); `var GD: Double = 5`, `const CE: TE =
    e2`, `const CSE: TSE = [e1]`, `var GPC: PChar = 'abc'`, `var GP:
    Pointer = nil` compile. A `for` loop reports one `E2010` for its counter
    whichever bounds fail (`for C := 0 to 10` of a Char: one, 'Char' and
    'Integer'); a `for-in` reports the variable against the element
    ('Byte' and 'Char' for `for B in S`). dcc64 37.0, 2026-11-07 (PasTree
    local/type-conv-2026-11/diag/fix DgBad, DgOkP).
    *Implementation note (PasTree):* the project's cross pass checks all of
    these through the assignment's one test (CrossType's CheckAssigns over
    XConvX) and withholds a verdict over a side typed too loosely to judge
    (an overload choice's result, an open generic, a type declared below
    the statement); an inline variable with no type is inferred and never
    checked; an aggregate `(...)` is not judged.
- *AST:* no node; this drives the type-checker pass.
