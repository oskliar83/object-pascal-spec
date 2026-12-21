# 02 - Fundamental & Simple Types

The type system underpins every later chapter. This chapter covers the
predefined simple types and the simple *user-defined* type forms (enumerations,
subranges, sets, aliases). Structured types have their own chapters: strings
[07](07-strings.md), arrays [08](08-arrays.md), records [09](09-records.md),
pointers [10](10-pointers-files.md), classes [11](11-classes.md).

Shared productions (`TypeRef`, `Ident`, `ConstExpr`) are in
[Appendix B](B-lexical-grammar.md).

## Chapter grammar umbrella

```ebnf
TypeSection = "type" TypeDecl { TypeDecl } ;
TypeDecl    = Ident [ GenericParams ] "=" TypeDef ";" ;
TypeDef     = "type" TypeName [ "(" ConstExpr ")" ]   (* a distinct type, 2.5.1; no hint *)
            | TypeOfType                              (* "type" "of" ..., 15.2.2; no hint *)
            | TypeSpec [ HintDirectives ] ;           (* before the ";"; which forms take one: 2.5.2 *)
TypeSpec    = TypeName                                (* an alias of a named type, 2.5.1 *)
            | EnumType | SubrangeType | SetType
            | StringType | StructuredType | PointerType
            | ProceduralType | ClassRefType ;
OrdinalType = TypeName | EnumType | SubrangeType ;    (* a TypeName naming an ordinal type *)
StructuredType = ArrayType | RecordType | FileType    (* ch.08, ch.09, 10.2.1 *)
               | ClassType | ObjectType               (* ch.11, 11.5 *)
               | InterfaceType | DispInterfaceType    (* ch.14 *)
               | HelperType ;                         (* ch.15 *)
(* TypeSpec is a TypeRef (B.11) and the forms that stand only on the right
   side of a type declaration: ClassType, ObjectType, InterfaceType,
   DispInterfaceType, HelperType, ClassRefType and the "reference to" form
   of ProceduralType. *)
```

> The predefined simple types (`Integer`, `Boolean`, `Char`, `Double`, ...) have
> no productions: they are identifiers `System` declares, written as a
> `TypeName` (B.11) and resolved like any other name.
>
> The leading **`type`** in `TypeDef` (`= type T`) creates a *distinct*
> type - see 2.5.1. The distinction is syntactic and is kept on the node.
>
> What follows that `type` is a name: `type 5`, `type 1..5`, `type (A, B)`,
> `type ^Integer`, `type array of Byte`, `type set of Byte`, `type record
> end`, `type class end`, `type procedure` and `type 'a'` are `E2029
> Identifier expected but X found` at the token after `type`; `string`,
> `file`, `&Integer`, a qualified name and `AnsiString(1252)` compile
> (`type string[10]` is `';' expected but '[' found`; dcc64 37.0, 2026-12-11).
>
> A `:` where `TypeDecl` wants its `=` (`type TTmp: Integer;`, a variable's
> form in a type section) is `E2029 '=' expected but ':' found` at the
> colon; the compiler skips to the `;` and reads the next declaration as a
> type again (dcc64 37.0, 2026-12-11).

---

## 2.1 Type categories

### 2.1.1 The type taxonomy

| | |
|---|---|
| **Introduced** | Pascal (pre-1995), extended over time |
| **Deprecated** | - |
| **Status** | ✅ Current |

Object Pascal types divide into: **simple** (ordinal, real), **string**,
**structured** (array, record, set, file, class, interface), **pointer**,
**procedural**, **variant**, and **generic** type parameters.

**Semantics & parsing notes**

- The taxonomy decides where a type may appear (e.g. only *ordinal* types
  are legal as `case` selectors, array index types, `set of` base, and
  `for` counters - a recurring constraint).
- ⚠️ *The constraint is per POSITION, not one predicate.* dcc32 37.0 uses three
  different codes and does not draw the line in the same place each time:

  | position | non-ordinal | `Variant` | sparse enum | `ByteBool`, `WordBool`, `LongBool` |
  |---|---|---|---|---|
  | array index type | `E2001 Ordinal type required` | **`E2001`** | ok | `E2100 Data type too large: exceeds 2 GB` |
  | `set of` base | `E2001` (plus `E2028`, §2.4.1) | **`E2001`** | ok | `E2028` (2.4.1) |
  | `case` selector | `E2001` | **accepted** | ok | ok (`case BB of False: ; True: ; end`) |
  | `for` counter | `E2032 For loop control variable must have ordinal type` | **`E2032`** | ok | ok; `for BB := False to True` is `H2135` (2.2.2) |
  | `if`/`while`/`until` | `E2012 Type of expression must be BOOLEAN` | **accepted** | n/a | ok |

  A `record` with an `Implicit` operator to an ordinal is *not* rescued in any of
  the first four - `array[TRec]`, `set of TRec` and `case R of` are `E2001`,
  `for R := 1 to 3` is `E2032` (dcc64 37.0, 2026-11-29); what a condition
  accepts beside a Boolean is 2.2.2's list.
  `array[Int64]` is `E2100 Data type too large`, and a 64-bit ordinal
  `set of` base is `E2001` rather than `E2028` - the code depends on the
  target's width (§2.4.1). The `*Bool` column: dcc64 37.0, 2026-12-21
  (`array[ByteBool] of Byte`, `array[WordBool]`, `array[LongBool]`; `set of
  WordBool`, `set of LongBool`).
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
| **Deprecated** | - |
| **Status** | ✅ Current |

Predefined integer types of fixed or platform-dependent width.

**The types** - predefined identifiers, not reserved words; no production
(a `TypeName`, B.11). dcc64 / dcc32 37.0, 2026-11-29 (`SizeOf`, `Low`, `High`):

| name | bytes | `Low` .. `High` | other names of the same type |
|---|---|---|---|
| `ShortInt` | 1 | -128 .. 127 | `Int8` |
| `SmallInt` | 2 | -32768 .. 32767 | `Int16` |
| `Integer` | 4 | -2147483648 .. 2147483647 | `Int32`, `FixedInt` |
| `Int64` | 8 | -9223372036854775808 .. 9223372036854775807 | |
| `Byte` | 1 | 0 .. 255 | `UInt8` |
| `Word` | 2 | 0 .. 65535 | `UInt16` |
| `Cardinal` | 4 | 0 .. 4294967295 | `UInt32`, `FixedUInt` |
| `UInt64` | 8 | 0 .. 18446744073709551615 | |
| `NativeInt` | 4 or 8 | `Integer`'s on a 32-bit target, `Int64`'s on a 64-bit one | it IS that type |
| `NativeUInt` | 4 or 8 | `Cardinal`'s or `UInt64`'s | it IS that type |
| `LongInt` | 4 or 8 | `Integer`'s on Windows and every 32-bit target; 64-bit on a 64-bit POSIX target | `Integer` where it is 4 bytes |
| `LongWord` | 4 or 8 | `Cardinal`'s, or 64-bit unsigned, by the same split | `Cardinal` where it is 4 bytes |

"The same type" is identity (2.6.1): `F(X: Integer)` beside `F(X: FixedInt)`
or `F(X: LongInt)`, and on Win64 `F(X: Int64)` beside `F(X: NativeInt)`, are
`E2004 Identifier redeclared`; on Win32 the last pair is two overloads.

**Example**

```pascal
var
  I: Integer;     // 32-bit signed
  B: Byte;        // 8-bit unsigned
  N: NativeInt;   // pointer-sized (32 or 64)
```

**Semantics & parsing notes**

- Integer type names are **predefined identifiers**, not keywords - they live in
  `System`, can be shadowed (B.4) and resolve as any name does (3.3.2).
- *The integer ladder.* Two rules pick "the first integer type that
  holds a value", both on one ladder: `ShortInt`, `Byte`, `SmallInt`,
  `Word`, `Integer`, `Cardinal`, `Int64`, `UInt64`. The type of an integer
  constant - a literal (B.5.1), a true constant, a fold - is the first of
  the whole ladder that holds its value, unless a cast or an intrinsic at
  its top fixes another (3.2.1); the host of an integer subrange is the
  first that holds both bounds, UInt64 never (2.2.5).
- ⚠️ *A constant on a signed step of the ladder is not the whole signed
  type.* A constant N >= 0 whose step is `ShortInt`, `SmallInt` or
  `Integer` (0 .. 127, 256 .. 32767, 65536 .. 2147483647) has the
  non-negative half of it - the anonymous subrange `0..127`, `0..32767`
  or `0..2147483647` - while one on an unsigned step is a `Byte`, a `Word`
  or a `Cardinal`, a negative one a `ShortInt`, `SmallInt`, `Integer` or
  `Int64`, and one from 4294967296 on an `Int64`. `SizeOf` and member
  access see the step (`SizeOf(100)` is 1, `C.ToString` of `const C = 100`
  binds TShortIntHelper - 3.2.1); the subrange shows where IDENTITY is
  asked:
  - a generic method infers it, and it is the type a variable declared
    with that subrange written in place has - `Max<T>(const A, B: T)`
    takes `(A7, 5)` for `var A7: 0..127`, `(A15, 300)` for a `0..32767`
    and `(A31, 70000)` for a `0..2147483647`, and refuses `(N7, 5)` for a
    named `TS7 = 0..127` or `(A8, 200)` with E2532 (16.5.1, which owns
    the inference; `TypeInfo` names the type `:2`);
  - `var X := 70000` IS a variable of the 32-bit one, not an `Integer`
    (3.1.3, which owns what an inline variable infers - a constant under
    32 bits gives an `Integer` there); a `for var` counter between two
    bounds that cannot be negative is of it too, whatever their size
    (5.5.1).

  dcc64 37.0, 2026-12-20 (dcc32 the same for the inferred variable).
- ⚠️ *Platform-dependent widths:* `NativeInt`/`NativeUInt` are 32-bit on 32-bit
  targets and 64-bit on 64-bit targets. `LongInt`/`LongWord` are 32-bit on
  Windows and Android32 and **64-bit on every 64-bit POSIX target** (LP64:
  OSX64, OSXARM64, iOSDevice64, iOSSimARM64, Android64 - dccosx64,
  dccosxarm64, dcciosarm64, dcciossimarm64, dccaarm64 37.0, 2026-10-12;
  Linux64 by Embarcadero's table). There they are types of their
  own - not Integer / Cardinal, and not Int64 / UInt64 either: `F(X: LongInt)`
  beside `F(X: Int64)` is two overloads, `G(Lg)` takes the LongInt one and
  `G(I64)` the Int64 one, a helper for Int64 is no LongInt's - and they
  compute as 64-bit operands (`Lg + I` is Int64, `Lw + I` UInt64, 4.2.1).
  With no overload of their own they rank by that width (6.3.6): beside
  `F(X: Integer)` and `F(X: Int64)` both `F(Lg)` and `F(Lw)` take the Int64
  one, beside `G(X: Cardinal)` and `G(X: UInt64)` `G(Lw)` the UInt64 one
  (dccosx64, dccosxarm64, dcciosarm64, dccaarm64 37.0, 2026-11-13). A
  conditional tells the two apart (`$IF SizeOf(LongInt) = 8`).
  `FixedInt`/`FixedUInt` are guaranteed 32-bit. The width is the
  target's: such a type is known by its name and sized per target.
- ⚠️ *The sized names `Int8` .. `UInt32` of the table are aliases `System`
  declares* (dcc32 37.0): all six resolve with **no `uses` clause at all**,
  on the footing of `Integer`/`Byte` themselves (§1.2.4).
- ⚠️ *`LargeInt` is no predefined name* (dcc32 37.0): a bare reference
  with no `uses` clause is `E2003 Undeclared identifier`. It is a library
  unit's plain alias, `LargeInt = Int64` - 8 bytes on every target - and
  needs that unit in the `uses` clause.
- *`NativeInt` / `NativeUInt` are aliases from 12 Athens* (the table's
  rows): `F(X: Integer)` beside `F(X: NativeInt)` is `E2004` under dcc32
  36.0 and 37.0. Before 12 they were types of their own: dcc32 35.0 compiles
  the pair as two overloads.

### 2.2.2 Boolean types

| | |
|---|---|
| **Introduced** | `Boolean` Pascal; `ByteBool`/`WordBool`/`LongBool` D1 (interop) |
| **Deprecated** | - |
| **Status** | ✅ Current |

`Boolean` plus three interop variants of different sizes.

**The types** - predefined identifiers, no production: `Boolean` and
`ByteBool` are 1 byte, `WordBool` 2, `LongBool` 4 (dcc64 / dcc32 37.0,
2026-11-29).

**Semantics & parsing notes**

- `Boolean` has ordinal values `False=0`, `True=1`. The `*Bool` types treat any
  non-zero as `True` (interop with C/WinAPI) - relevant to constant folding, not
  parsing.
- *`Boolean` is an ordinal type like an enumeration of two values:* `False <
  True`, `Low(Boolean)` is False and `High(Boolean)` True, `Succ(False)` is
  True and `Pred(True)` False, `for B := False to True` and `case B of False:
  ...; True: ...; end` compile, and `False..True` is a subrange (2.2.5). The
  step is not range-checked at compile time: `B := Succ(True)` compiles, and
  `Ord(Succ(True))` is 2. dcc64 37.0, 2026-11-29.
- ⚠️ *A `*Bool` type is an ordinal over its whole storage, with `True` at
  the far end.* `Ord(Low(T))` .. `Ord(High(T))` fold to 0 .. 255 for
  `ByteBool`, 0 .. 65535 for `WordBool` and -2147483648 .. 2147483647 for
  `LongBool`, which is why none of them is an array index or a set base
  (2.1.1's table). `True` is all bits set (below), -1 where the loop
  counts: `for BB := False to True do` runs zero times (`H2135`, for a
  `WordBool` and a `LongBool` alike) and `for BB := True to False do`
  twice; `Succ(BB)` and `Inc(LB)` compile. dcc64 37.0, 2026-12-20 and
  2026-12-21.
- Conditions in `if`/`while`/`until` guards require a Boolean type - no
  integer-to-Boolean coercion: `E2012 Type of expression must be BOOLEAN`, which
  dcc32 37.0 reports for an integer, real, char, enum, set, array, pointer
  (`nil` itself too, dcc64 37.0, 2026-12-02), class, interface or procedural
  condition. It accepts three things that are
  no Boolean: a `Variant`, a `record` with an `Implicit` operator to `Boolean`
  (the same record with `Implicit` to `Integer` is `E2012`), and a record
  with `class operator True` (9.3.2). See the
  position table in §2.1.1.
- ⚠️ *`True` in a `*Bool` is ALL bits set, and a cast never normalizes a
  `Boolean`* (dcc64 37.0, run): after `BB := True`, `Byte(BB)` is 255,
  `Word(WB)` 65535, `Integer(LB)` -1, and so is the constant
  `Ord(LongBool(True))`; `Ord(ByteBool(5))` folds to 255. `Ord(BB)` is a
  `Byte` (4.11.4) holding 255, yet `I := Ord(BB)` into an Integer gives -1 -
  the value is sign-extended. `Boolean(5)` keeps 5: `Ord` prints 5 and
  `Bo = True` is FALSE, while `Writeln(Bo)` prints TRUE - the cast to
  `Boolean` is not normalized, folded or not. `BB = True` with `BB := ByteBool(5)` is
  TRUE (a `*Bool` compares as nonzero).
- ⚠️ *Every Boolean operator yields `Boolean`, whatever `*Bool` operands it
  has*: `BB and BB`, `Bo and LB`, `LB xor LB`, `not WB`, `BB = Bo` infer
  `Boolean` (`GetTypeName` and `SizeOf` 1, dcc32 and dcc64). But as an
  overload argument a Boolean EXPRESSION - an operator result, a comparison,
  `not Bo`, the constant `True` - is no exact match for `Boolean`: with
  overloads for `Boolean`, `ByteBool`, `WordBool` and `LongBool`,
  `P(Bo and Bo2)`, `P(I > 0)`, `P(True)` are `E2251 Ambiguous overloaded call
  to 'P'`; only a VARIABLE (`P(Bo)`, `P(BB)`) picks its own overload.
  dcc64 37.0, 2026-10-30. Two overloads suffice (`P(B: Boolean)` and
  `P(B: ByteBool)`), and so does a true constant (`const CB = True`,
  `P(CB)`); a typed constant (`CT: Boolean = True`), a function's result
  (`P(G)`), a cast (`P(Boolean(I))`) and a parenthesised variable (`P((Bo))`)
  are exact. Another parameter that differs decides (`S(True, 1)` over
  `S(B: Boolean; X: Integer)` and `S(B: LongBool; X: string)` compiles);
  one that is the same does not (`R(True, 1)` over `R(B: Boolean; X:
  Integer)` and `R(B: LongBool; X: Integer)` is E2251). A Boolean overload
  beside an Integer one takes the expression (`Q(True)`). dcc32 37.0,
  2026-12-17.

### 2.2.3 Character types

| | |
|---|---|
| **Introduced** | `AnsiChar`/`WideChar` D1/D2; **`Char` = `WideChar` since Delphi 2009** (was `AnsiChar` before) |
| **Deprecated** | - |
| **Status** | ✅ Current |

`Char` is the default character type - 2-byte `WideChar` (UTF-16 code unit) since
the 2009 Unicode migration.

**The types** - predefined identifiers, no production: `AnsiChar` is 1 byte
(`#0..#255`), `WideChar` 2 bytes (`#0..#$FFFF`), and `Char` is `WideChar`
(dcc64 / dcc32 37.0, 2026-11-29).

**Semantics & parsing notes**

- `UCS2Char` and `UCS4Char` are System declarations, not compiler-provided
  character types: `UCS2Char = WideChar;` is an ordinary alias, and
  `UCS4Char = Cardinal;` is an INTEGER type (7.1.7). With `D: UCS2Char` and
  `C: UCS4Char`, `D := 'a'` compiles and `C := 'a'` is `E2010 Incompatible
  types: 'Cardinal' and 'Char'`. dcc64 37.0, 2026-10-31.
- *`WideChar` is named `'Char'` in a message,* as every plain alias is
  named by what it stands for (2.6.4): `W := AC` over `W: WideChar` (or
  `UCS2Char`) is `E2010 Incompatible types: 'Char' and 'AnsiChar'` (dcc64
  37.0, 2026-12-16).
- ⚠️ *Version-sensitive aliasing:* before Delphi 2009 `Char = AnsiChar` (1 byte);
  from 2009 `Char = WideChar` (2 bytes): `Char` is resolved per compiler
  version.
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
  the byte no character of it (7.3.2) - an assignment, an argument, a
  `case` label, a comparison (`W = #$81`), not for a constant read through
  its name. A cast `AnsiChar(C)` of a constant narrows it in the cast
  (`AC := AnsiChar(#$0100)`: W1061 at the token after the `)`) and is an
  AnsiChar constant of the byte left (7.3.2). dcc64 and dcc32 37.0,
  2026-11-28 and 2026-12-01.
- A single-quote 1-char literal is `Char`-compatible (B.6.1) - in
  parentheses too, and an inline `if` whose branches are each such a
  literal or a Char value: `Ch := ('x')`, `Ch := if B then 'a' else 'b'`,
  `Ch := if B then 'a' else Ch` all compile (dcc64 37.0, 2026-10-12). Its
  overload behaviour is in 6.3.6.

### 2.2.4 Enumerated types

| | |
|---|---|
| **Introduced** | Pascal; **explicit ordinal values** D-early; **`{$SCOPEDENUMS}`** ~2009 |
| **Deprecated** | - |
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

- An enumerated type has one element at least, and each `,` is followed by
  one: `type E = ();` and `(a, b, )` are `E2029 Identifier expected but
  ')' found` at the `)`, `(a, , b)` is `E2029 Identifier expected but ','
  found` (dcc64 37.0, 2026-12-02).
- ⚠️ *An element may carry attribute groups* (dcc64 37.0, 2026-11-20): `TE = ([Tag] e1, [Tag, Tag] e2 = 5, e3)` and an
  anonymous `var V: ([Tag] v1, v2)` compile, the groups standing before the
  element's name, any number of them (`[A][B(1)] e2`). They are checked as
  any group is (19.3.4, 19.3.5): an unknown name is `W1074 Unknown custom
  attribute` (19.3.7), a class that is no `TCustomAttribute` `E2010`, an
  undeclared argument `E2003`. The ordinals do not change. A group with no element after it,
  `(e1, [Tag] )`, is one `E2029 Identifier expected but ')' found`.
- *An explicit value is a constant expression* (B.10): another element
  (`(ea = 1, eb = ea + 2)`) and a true constant are; a variable or a
  typed constant is `E2026 Constant expression expected` (`(a = V)`, `(b =
  TC)`; dcc64 37.0, 2026-12-15).
- *Explicit values* make the enum *non-contiguous* (a "sparse" enum). A sparse enum
  is still an **ordinal type and usable everywhere one is** - as an array index, a
  `set of` base, a `case` selector and a `for` counter. (dcc32 37.0 accepts
  `array[(spA = 0, spB = 10, spC = 99)] of Integer` and `set of` that type. What
  can still fail is the `set of` *cardinality* rule - an explicit value above 255
  is `E2028`, §2.4.1 - not sparseness.)
- ⚠️ *An explicit value is cut to its low 32 bits, with a warning.* dcc64
  37.0 compiles `(h0 = $100000005)`, `(e0 = -$8000000000000000)` and
  `(j0 = $80000000)` with no error, and `Ord` of them prints 5, 0 and
  -2147483648; `set of` the first two is legal, since their values ARE 5 and
  0. The value is the signed 32-bit integer of its low bits, and the
  cardinality rule applies to that.
  Each such value is `W1012 Constant expression violates subrange bounds`
  ([C.2.13](C-diagnostics.md); dcc64 and dcc32 37.0, 2026-11-30): a value
  outside `-2147483648..2147483647`, by the value alone whatever types it -
  `$80000000`, `$A0000001`, `$FFFFFFFF`, `3000000000`, `-2147483649`,
  `Cardinal($80000000)`, `Int64($80000000)`, `High(Cardinal)`,
  `High(Int64)`, `$FFFFFFFFFFFFFFFF`, a true constant naming one - and
  never an error. `$7FFFFFFF`, `-1`, `-2147483648`, `Int64(5)` and
  `Cardinal(5)` say nothing, and neither does an element with no value that
  follows `2147483647` (`(s0 = 2147483647, s1)`). One row for each such
  element of the list; it stands at the token after the value, as every
  W1012 (2.6.2).
- *An explicit value is an integer* (dcc64 37.0, 2026-12-15): a constant
  of any other type is `E2010 Incompatible types: 'Integer' and <its
  type>` - `(a = 'x')` and `(a = 'a')` name `'Char'`, `(a = 1.5)`
  `'Double'`, and a value of another enumeration (`T2 = (a = y)` with `y`
  of `T1`) `'T1'`. A value that is no constant is `E2026` instead.
- ⚠️ *Scope of element names:* by default enum element identifiers are injected
  into the **enclosing scope** (so `Clubs` is directly visible). With
  `{$SCOPEDENUMS ON}` they must be qualified (`TSuit.Clubs`). The directive
  state at the type's declaration site decides.
  - An explicit ordinal may name an EARLIER value of the same enumeration
    bare even when the values are scoped: `{$SCOPEDENUMS ON} TE = (seA = 3,
    seB = seA + 2)` compiles (`TE.seA + 2` too). dcc32 / dcc64 37.0,
    2026-10-13.
  - The state is **positional**, not per-unit: one unit routinely toggles it
    around a group of declarations, so the state is that of each
    `{$SCOPEDENUMS}` directive's place in the token stream, not one flag
    of the unit.
  - `{$PUSHOPT}`/`{$POPOPT}` (1.3.4) save and restore it along with the
    letter switches: after `{$SCOPEDENUMS ON} … {$PUSHOPT}
    {$SCOPEDENUMS OFF} TOpen = (Gamma,…) {$POPOPT} TAfter = (Epsilon,…)` -
    bare `Gamma` compiles, bare `Epsilon` is E2003.
  - ⚠️ *An ANONYMOUS enum is exempt* - necessarily, since there is no enum type
    name to qualify its values with, and scoping them would leave them
    unreachable by any spelling. Under `{$SCOPEDENUMS ON}`
    `TNeededToDo = set of (SetChecked, CallClick)` still admits bare
    `Include(S, SetChecked)`, while a named enum's bare value in the same unit
    is `E2003`.
  - ⚠️ *A scoped value hides nothing* - not a type visible through the
    implicit `System` scope or a used unit either: under `{$SCOPEDENUMS
    ON}`, below `TLoopStateFlags = (Exception, …)` the `Exception` of
    `EAggregateException = class(Exception)` is still the class.
- ⚠️ *"Enclosing scope" for a TYPE nested inside a class/record/interface is NOT
  that struct's own member scope - it is the struct's OWN enclosing scope,
  climbing past every level of nesting, all the way to the `interface`/
  `implementation` SECTION the outermost struct sits in.* Nesting an enum
  inside a class only namespaces the TYPE name (`TFoo.TInner`); it never
  namespaces the VALUES, no matter how many classes deep the enum sits, and
  regardless of `private`/`protected`/`public` on the enum or its container:
  - A `private type TInner = (ivOne, ...)` nested in class `A` resolves
    `ivOne` bare inside a method of a completely UNRELATED class `B` in the
    same unit.
  - The same nested enum, declared in the `interface` section, resolves
    `ivOne` bare from a DIFFERENT unit that merely `uses` this one - even
    though the enum's own visibility is `private` (unit-private normally
    blocks cross-unit access to the TYPE name itself - `TA.TInner` from
    outside correctly gets `E2361 Cannot access private symbol` - but the
    literal VALUES leak regardless, as if injected at the interface section
    directly).
  - The same shape declared in the `implementation` section instead stays
    unit-local (no cross-unit leak) - ordinary implementation-section
    privacy, unaffected by the nesting quirk above.
  - A LOCAL nested type inside a routine body is the one case that stays
    properly scoped: its enum's values are NOT visible outside that routine
    (real E2003) - a routine is not a struct, so the climb never starts.
  - A GENERIC type is a struct like any other here: `TG<T> = class public
    type TE = (geA, geB); public F: (gaX, gaY); end` puts `geA` and `gaX` at
    the section too - bare in TG<T>'s own method bodies, in an unrelated
    class's methods, in the main block and in another unit that uses this
    one. The type's parameter list opens no namespace the values stay
    behind. dcc32 / dcc64 37.0, 2026-10-13.
- ⚠️ *An injected value is a declaration of the scope it is injected into*,
  and it clashes there like any name - `E2004` (dcc64 37.0, 2026-09-27):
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
- ⚠️ *Storage size follows the ordinal RANGE, not the element count:*
  `SizeOf` of an enumeration is the storage of the subrange `Low..High` of
  its ordinals (2.2.5) - 1, 2 or 4 bytes, an explicit value being a 32-bit
  one (above) - raised to the floor that `{$Z2}`/`{$Z4}`/`{$MINENUMSIZE n}`
  (§1.3.1) sets, read per declaration site, positional like
  `{$SCOPEDENUMS}` above (under `{$Z4}` every enumeration is 4 bytes).
  However `Low..High` is reached - by element count or by an explicit
  value:
  - `Low >= 0`, the UNSIGNED range: 1 byte while the maximum is at most
    255 (3 elements; 256 elements, the boundary), 2 bytes up to 65535
    (257 elements; `(spA = 0, spB = 300)`; an explicit `65535`), 4 bytes
    above it (an explicit `65536` or `70000`). The lower bound itself does
    not matter: `(c1 = 5, c2 = 9)` and `(o1 = 1, o2 = 256)` are 1 and 2
    bytes.
  - `Low < 0`, the SIGNED range: `(z1 = -1, z2)`, `(u1 = -1, u2 = 127)`
    and `(s1 = -128, s2 = 127)` are 1 byte; `(w1 = -129, w2)`, `(v1 = -1,
    v2 = 200)` - although 200 would fit a byte unsigned - and `(r1 = -1,
    r2 = 32767)` 2 bytes; `(t1 = -32769, t2)` and `(q1 = -1, q2 = 32768)`
    4 bytes.

  An implicit element after an explicit one continues from it, so
  `(g1, g2 = 300)` spans `0..300` and takes 2 bytes. dcc32 37.0 and dcc64
  37.0, 2026-10-31; an enumeration beside the subrange of its bounds
  (`(a1 = -128, a2 = 128)` and `-128..128` 2 bytes, `(d1 = -1, d2 =
  65535)` and `-1..65535` 4, three more pairs) dcc64 37.0, 2026-12-20.
- *AST:* `EnumType { elements: [ { name, explicitValue? } ], scoped: bool }`.

### 2.2.5 Subrange types

| | |
|---|---|
| **Introduced** | Pascal (pre-1995) |
| **Deprecated** | - |
| **Status** | ✅ Current |

A type restricted to a contiguous sub-range of an existing ordinal type.

**Grammar**

```ebnf
SubrangeType = ConstExpr ".." ConstExpr ;
(* the first ConstExpr does not begin with "(" - there a "(" opens an EnumType;
   in the type of a variable or a typed constant a top-level "=" ends the
   second one. Both in the notes below. *)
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
  in every type position (dcc64 37.0, 2026-09-26): a type declaration
  `T = (-1)..1`, the type of a var, field, typed constant or inline var, an
  array index in any dimension (`array[(-1)..1]`, `array[0..1, (N - 1)..N]`),
  `set of (0)..7`, `array of (-1)..1` - all `E2029 Identifier expected` or,
  with a name inside, `E2004 Identifier redeclared` (`(N - 1)..N` declares N
  as an enumeration value). A lower bound that must be parenthesized is
  written with a leading factor, `T = 1 * (N - 1)..N`; a `(` later in the
  type is harmless (`0..(N - 1)`). In EXPRESSION positions a range takes the
  parenthesis: `case` labels `(-1)..1:`, variant-part labels `(-1): (...)`,
  set elements `[(-1)..1]`.
- *A subrange written in place is a type as a named one is* (`var B: 1..5;
  E: ea..eb`): its range is checked - `case E of ec:` is E1012 with W1018,
  `B := 7` E1012 - a `var Integer` parameter refuses it (`E2033 ...:
  Integer and 1..5`), and a message names it by its kind (2.6.4: `S := B`
  is `E2010 'string' and 'Integer'`). dcc64 37.0, 2026-12-18.
- *A bound that is an expression* (`N + 1..20`, `Ord('a')..Ord('z')`,
  `Succ(N)..High(Byte)`, `Low(Byte)..100`, `SizeOf(Integer)..10`,
  `Length('abc')..10`, `Chr(65)..Chr(90)`, `N * 100..N * 1000`) makes a
  subrange of its value's ordinal type, folded as a constant: an argument
  of it ranks by that range as any subrange's (6.3.6: a `6..20` takes
  F(ShortInt) over F(Byte) over F(SmallInt), the `Chr` one F(Char) over
  F(string)). dcc64 37.0, 2026-11-13.
- ⚠️ *Where the upper bound ends* (dcc64 37.0, 2026-09-27). Both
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
  variable's `=` is taken for the initializer and refused as such, as is a
  thread variable's (E2195, E2194 - 3.1.2).
- Bounds must be compile-time constants of the same ordinal base type
  (dcc64 37.0, 2026-11-29): a bound that is no constant (`0..N` of a
  variable N) is `E2026 Constant expression expected`; bounds of two
  ordinal types (`0..'a'`) are `E2010 Incompatible types: 'Int64' and
  'Char'` - the low bound is named by its family (an integer `'Int64'`, a
  character `'Char'`, an enumeration value its type), the high one by its
  value's own type (`'a'..5` is `'Char'` and `'Integer'`, `a..5` `'TE'`
  and `'Integer'`, `0..1.5` `'Int64'` and `'Double'`, `'a'..'zz'` `'Char'`
  and `'string'`; dcc64 37.0, 2026-12-15); a real bound (`1.0..2.0`) is `E2029 Type expected but real
  constant found`; a type that starts as a constant and has no `..`
  (`type T = 5;`, `var X: -1;`) is `E2029 '..' expected but ';' found`
  (dcc64 37.0, 2026-12-15); a low bound above the high one (`5..1`) is `E2011 Low
  bound exceeds high bound`. A low bound headed by the NAME of a type is
  that type, read whole: the `(` of `TI(0)..TI(9)` (TI an alias of
  Integer), `Byte(0)..9`, `TE(0)..TE(1)` and `var X: Integer(0)..9` is
  `E2029 ';' expected but '(' found`, in an array's index `']' expected`;
  a routine's call (`Ord(0)..9`, `Low(Byte)..9`, `SizeOf(Integer)..9`) and
  a cast in the high bound (`K..Integer(9)`) compile (dcc64 37.0,
  2026-12-18). So is a type's name before a `.`: a member constant
  (`TFoo.K..10` of a class, `TR.Lo..5` of a record, a variable's type
  `TFoo.K`) is `E2029 '..' expected but identifier 'K' found` and a
  helper's (`Integer.MaxValue - 1..Integer.MaxValue`, `Byte.MaxValue..300`)
  `E2029 ';' expected but '.' found`. The one exception is a scoped
  enumeration's value, `TE.a..TE.b`, a subrange in a type declaration, a
  variable's type, an array's index and a `set of` alike. A bound that
  only CONTAINS the type's name is an expression as any:
  `-TFoo.K..TFoo.K`, `System.MaxInt - 5..System.MaxInt` (dcc64 37.0,
  2026-12-20). One value is a subrange (`5..5`, `'a'..'a'`).
  An integer bound is read as an Int64, so a high bound above High(Int64)
  (`0..18446744073709551615`, `0..$FFFFFFFFFFFFFFFF`) is `W1012` and then
  `E2011` - no subrange has UInt64 for its host; dcc keeps the type with
  its empty range, so `D := 1` for a `D` of it is E1012 too (the cascade
  of the E2011, dcc64 37.0, 2026-12-18). The bound is the Int64 of
  the same bits: `-5..$FFFFFFFFFFFFFFFF` is `-5..-1`, W1012 alone. 2^63
  itself (`0..9223372036854775808`, `0..$8000000000000000`) is Low(Int64)
  and E2011 with no W1012; every value above it, a named constant's too
  (`const K = 18446744073709551615; T = 0..K`), takes the W1012 (dcc64
  37.0, 2026-12-02). The low bound is compared with the high one by the
  same rule wherever the bounds come from - a literal, a constant, an
  enumeration value, `Ord(IsManagedType(T))` (20.3.1): `array[1..Ord(
  IsManagedType(Integer))]` is E2011, the test the managed-type probes
  rest on.
- *The base type is the bounds' type, whatever spells them* (dcc64 37.0,
  2026-10-12): an enumeration value (`TWork = dMon..dTue`) makes an
  enumeration subrange and a constant (`const N = 5; TNeg = -N..N`) an
  integer one, exactly as literals do. Overload resolution sees it -
  `P(W)` with `W: TWork` takes `P(X: TDay)` beside `P(X: Integer)`,
  `Q(V)` with `V: TNeg` takes `Q(X: Int64)` beside `Q(X: string)` -
  and so does a condition: `if W then` is `E2012`. `Pred` / `Succ` / `Low` /
  `High` of an enumeration or Char subrange give the BASE type (`Succ(W)` is
  `TDay`; dcc's E2010 prints `Enumeration`, but `P(High(TES))` takes
  `P(X: TE)` - dcc64 37.0, 2026-10-30); of an integer
  subrange `Integer` - the step rule of 4.11.4, which owns these result types.
- ⚠️ *The HOST of an integer subrange* is the first type of the integer
  ladder (2.2.1) that holds its bounds, Int64 the last: `0..127`
  a ShortInt, `0..128` and `0..255` a Byte, `0..256` and `-1..255` a
  SmallInt, `0..32768` a Word, `0..65536` and `-1..65535` an Integer,
  `0..3000000000` a Cardinal, `0..5000000000` an Int64. The host gives the
  variable its size, its alignment and its signedness - `SizeOf` of a
  subrange is its host's, 1, 2, 4 or 8 bytes: `0..255` and `-128..127` are
  1 byte, `0..65535` 2, `0..4294967295` and `-2147483648..2147483647` 4,
  and a range past 32 bits - `0..4294967296`, `-1..4294967295`,
  `-2147483649..0` - 8 (`record B: Byte; S: 0..4294967296; end` is 16
  under both compilers; dcc32 / dcc64 37.0, 2026-12-11); an enumeration's
  size is that of the subrange of its ordinals (2.2.4) - and the sign and
  range warnings
  read it, not the base type: beside an operand of another sign a subrange
  mixes as its host does (4.2.1, 4.5: a `0..128` is unsigned as a Byte is,
  a `0..300` is neither unsigned nor able to be negative and never mixes),
  a comparison with a constant is decided against the HOST's values (4.5),
  and a value going to it is measured by the host's size and the
  subrange's own bounds (2.6.3, W1071 / W1072). A builtin type is its own
  host; `NativeInt` / `NativeUInt` are Integer / Cardinal on Win32 and
  Int64 / UInt64 on Win64, and every rule that reads a host differs between
  the two compilers there and nowhere else. dcc64 / dcc32 37.0, 2026-11-28.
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

**The types** - predefined identifiers, no production (`SizeOf`, dcc64 /
dcc32 37.0, 2026-11-29; `Extended` on the other targets in the first note):

| name | bytes | kind |
|---|---|---|
| `Single` | 4 | binary floating point |
| `Double` | 8 | binary floating point |
| `Real` | 8 | `Double`'s representation, a type of its own |
| `Extended` | 10 on Win32, 8 on Win64 | binary floating point, by target |
| `Extended80` | 10 | the x87 storage type |
| `Real48` | 6 | legacy floating point |
| `Comp` | 8 | 64-bit integer-valued |
| `Currency` | 8 | 64-bit integer scaled by 10 000 |

**Semantics & parsing notes**

- ⚠️ *`Extended` is platform-dependent:* 10 bytes on Win32, **16 bytes aligned to
  16 on OSX64** (macOS Intel; for Linux64 the documentation gives the
  same), and **8 bytes (`Double`'s size, not `Double`) on Win64 and every ARM target** (OSXARM64,
  iOS, Android) - dcc32 / dcc64 / dccosx64 / dccosxarm64 / dcciosarm64 /
  dccaarm / dccaarm64 37.0, 2026-10-12 (`SizeOf(Extended)` and
  `record A: Byte; E: Extended end`: 10 / 24, 8 / 16, 16 / 32). Code
  relying on 80-bit precision is not portable: `Extended` is resolved per
  target.
- ⚠️ *`Real` has `Double`'s representation but is a type of its own, and so
  is `Extended` on Win64:* a `var D: Double` parameter refuses a Real
  argument (`E2033 Types of actual and formal var parameters must be
  identical: Double and Real`), a `var E: Extended` one refuses a Double
  (`E2033 ... Extended and Double`), `R.ToString` finds no Double helper
  (`E2018 Record, object or class type required`), and `O(X: Real)` and
  `O(X: Double)` are two overloads, not a duplicate. This is unlike a true
  alias: `LongInt` to a `var Integer` and `WideChar` to a `var Char`
  compile. Real is not of Double's identity (2.6.1). dcc64 37.0,
  2026-10-31.
- `Currency` is a 64-bit integer scaled by 10 000 (4 decimal places) - exact
  decimal arithmetic for money; not a binary float.
- `Comp` is a legacy 64-bit integer-valued float; avoid in new code.
- ⚠️ *`Real48` and `Comp` are COMPILER-PROVIDED, not declarations of
  `System`:* both resolve in a unit with no `uses` clause, as the intrinsic
  ROUTINES of B.4.3 do.
- ⚠️ *`Extended80` is compiler-provided too* - the 10-byte x87 storage type,
  known to every target (dcc32, dcc64, dccaarm, dccaarm64, dcciosarm64, dccosx64,
  dccosxarm64 37.0, 2026-10-12). `SizeOf(Extended80)` is 10 aligned to 8
  (`record A: Byte; E: Extended80 end` is 24), except where `Extended` is the
  16-byte type (OSX64: 16 aligned to 16, it IS `Extended`) and on OSXARM64,
  where its 10 bytes align to 16 (the record is 32). It is a real type of its
  own on Win64 - `E := D` of an `Extended` (`Double`) compiles.
- A real literal (B.5.2) is an `Extended` constant - `Extended` being 8
  bytes where the target makes it so, and still not `Double` - except that
  one written like a Currency (no exponent, at most four fractional digits)
  is a `Currency` constant under dcc32 and dcc64 alike (3.2.1) and infers
  `Currency` wherever `Extended` is 8 bytes (3.1.3).
- ⚠️ *`W1066 Lost Extended floating point precision. Reduced to Double`*
  (`LOST_EXTENDED_PRECISION`, off by default) is the 64-bit compiler's
  message for a real literal whose value an 8-byte `Extended` does not
  hold: the compiler reads the literal as an 80-bit value - its decimal
  value rounded to 64 bits of mantissa - and warns when that value is not
  exactly a `Double`. So an exactly representable value is silent however
  it is written (`1.5`, `0.25`, `2E22`, `1E20`, `9007199254740992.0`,
  `18446744073709551616.0`), and every other one warns: `1.23456`,
  `3.14159`, `1.0E-1`, `9E22`, `1E23`, `9007199254740993.0`, a literal past
  a Double's range (`1.0E4932`) or below it (`4.9E-324`). The one exception
  is the literal held as a Currency (above): no exponent, at most four
  digits after the point AS WRITTEN and a value up to
  `922337203685477.5807` - `0.1`, `0.3`, `1.2345` and `100000.3` are
  silent, `1.0E-1`, `0.10000`, `1.23456` and `922337203685477.5808` warn.
  It is said of the LITERAL, at its own line and under the state at it,
  wherever it stands and whatever takes it - a true or typed constant of
  any real type (`Single`, `Currency` and `Comp` too), a default parameter
  value, an argument, an operand, `Round(1.23456)`, `Writeln(1.23456)` - once
  for each literal (`1.23456 + 2.34567` twice); a named constant used later
  says nothing. dcc32, whose `Extended` has its 80 bits, is silent. 906
  literals - digit counts, exponents, powers of two and their neighbours,
  the edges of Currency's range, 700 drawn at random - against dcc64 37.0,
  2026-11-30.

---

## 2.4 Set types

### 2.4.1 `set of` ordinal

| | |
|---|---|
| **Introduced** | Pascal (pre-1995) |
| **Deprecated** | - |
| **Status** | ✅ Current |

A bitset over the values of a small ordinal base type.

**Grammar**

```ebnf
SetType = [ "packed" ] "set" "of" OrdinalType ;   (* "packed" changes nothing: `packed set
                                                     of Byte` compiles - dcc64 37.0, 2026-11-29 *)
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

- ⚠️ *Base-type limit:* every value of the base ordinal type must lie in
  **`0..255`**, else `E2028 Sets may have at most 256 elements`. What
  `set of B` says is the first row that fits B (dcc32 and dcc64 37.0, the
  same answers but for NativeInt / NativeUInt; the character and binary
  rows 2026-10-12):

  | the base B | `set of B` |
  |---|---|
  | no ordinal type | `E2001 Ordinal type required` (§2.1.1) |
  | a character type, or a subrange of characters | accepted, never `E2028` however far the bounds reach - with `W1050 WideChar reduced to byte char in set expressions` when the characters are WideChar (next note) |
  | an integer type or subrange whose host (2.2.5) is 64-bit | `E2001`, not `E2028` |
  | a `*Bool` interop type | `E2028` |
  | any other ordinal | accepted when its values lie in `0..255`, else `E2028` |

  - The last row refuses a base too large and a negative lower bound
    alike: `set of -5..5` is `E2028`, not a separate range message. So are
    `set of Word`, `set of Integer`, `set of 0..256` and an enum with an
    explicit value above 255. `set of Byte` and `set of 0..255` are the
    legal boundary. It holds for every integer spelling: `set of
    0..%111111111` (binary, 511) is `E2028` like `set of 0..511`.
  - The character row: `set of Char` / `set of WideChar` is only the
    warning. A character subrange is of its low bound's type (7.3.2: `set
    of #$80..#$FF` is a set of AnsiChar, with no warning), and one of
    WideChar is reduced to a byte char like `set of Char`: `set of
    'a'..#$100`, `set of #0..#300` and `set of #$410..#$42F` (directly or
    through a named `TCyr = #$410..#$42F`) are `W1050`; so is `set of
    'a'..'z'`.
  - The 64-bit row follows the WIDTH, not the spelling: `Int64` and
    `UInt64` on every target, and `NativeInt`/`NativeUInt` **only where
    the target makes them 64-bit** - the same `set of NativeInt` is `E2028`
    under `dcc32` and `E2001` under `dcc64`. A subrange's host is 64-bit
    when its bounds fit neither `Integer` nor `Cardinal` together - `set of
    0..$FFFFFFFF` and `set of -2147483648..0` are `E2028`; `set of
    0..$100000000`, `set of -1..$FFFFFFFF` and `set of -2147483649..0` are
    `E2001`, and so is `set of -$8000000000000000..0` (a hex bound above
    `High(Int64)` reads as its `Int64` bits, B.5.1).
  - The `*Bool` row includes `ByteBool`, a single byte whose ordinals are
    `0..255` (2.2.2); `set of Boolean` is fine, so this is about the type
    and not about its size.
- *W1050, where.* `WideChar reduced to byte char in set expressions` is
  said (a) of a set TYPE whose base is `Char` / `WideChar`, a subrange of it
  or of character literals - `set of Char`, `set of TSub` for `TSub =
  'a'..'z'`, a variable's `set of Char` written in place - at the type; and
  (b) of `X in S` whose LEFT operand is a WideChar value: a `Char` variable,
  `U[1]` of a string, `Char(AC)`, a character literal (`'a' in [C]`) -
  whatever the right operand is (a constructor, a `set of AnsiChar`
  variable or constant, `['a'..'z'] + ['0'..'9']`), an empty `[]` excepted,
  and a right operand that is no set of characters: `C in S` over a
  string is `E2015` and `C in B` over a `set of Byte` (named or written
  in place) `E2010`, each with no W1050 (dcc64 37.0, 2026-12-11).
  Silent: an `AnsiChar` on the left (`AC in [C]`, `A[1] in [...]`,
  `AnsiChar(C) in [...]`), `Ord(C) in [1, 2]`, a constructor assigned
  (`S := ['a', C]`), `case C of`. A constant element of the constructor
  that is no byte character is `W1061` (2.2.3) whatever the left operand:
  `AC in [#$4E2D]`. Reported at the token after the right operand (1.3.6).
  dcc64 and dcc32 37.0, 2026-11-28.
- Set *values* are written with the set-constructor `[ … ]` (B.9), which collides
  syntactically with array indexing - disambiguated by position.
- Operators: `+` (union), `-` (difference), `*` (intersection), `in`,
  `=`/`<>`/`<=`/`>=` (subset/superset). See ch.04. There is no strict
  subset: `S1 < S2` and `S1 > S2` are `E2008 Incompatible types` (dcc64
  37.0, 2026-11-29).
- *Size.* A set stores one bit per value from the base's `Low div 8 * 8` up
  to its `High`: `High div 8 - Low div 8 + 1` bytes over the base type's
  ordinal range, so `set of 0..7`, `set of 8..15` and `set of 250..255` are
  1 byte, `set of 7..8` 2, `set of 100..200` 14, `set of Byte` 32. Three
  bytes are stored as 4 (`set of 0..16`, `set of 7..16`, `set of 9..30`),
  and under dcc64 five, six and seven as 8 (`set of 0..32` is 8 bytes
  there, 5 under dcc32; `set of 0..47` 8 and 6; `set of 0..55` 8 and 7);
  nine and more are kept (`set of 0..64` is 9 on both). An enumeration
  counts by its values (17 of them: 4 bytes; 33: 8 or 5), `set of Boolean`
  is 1 byte, and a set of characters is 32 bytes whatever the subrange
  (`set of Char`, `set of 'a'..'z'` - the base is the byte characters).
  A set is aligned to one byte whatever its size: `record A: Byte; S: set
  of Byte; end` is 33 bytes (9.1.2). dcc64 / dcc32 37.0, 2026-11-29.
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
  set expression, are 6.3.6 (*Sets*) and 6.3.7. dcc64 37.0, 2026-11-06.
- *What the incompatibility says* (dcc64 37.0, 2026-12-15). A set type
  written in place (`var S: set of TE`, `const C: set of Byte = 5`) is a
  type of its own that dcc names `'Set'` (2.6.4): `C` above is `E2010
  Incompatible types: 'Set' and 'Integer'`, and two in-place sets whose
  bases do not meet are `E2008 Incompatible types` - the two names read
  alike (2.6.4). A
  `[...]` is read element by element:
  - all its elements of one family that the target's base misses (`S :=
    ['a']` for a `set of TE`): `E2008` when the target's set type is
    written in place, `E2010 Incompatible types: 'TS' and 'Set'` when it
    is named `TS` - and so for an argument (`P(['a'])`);
  - an element of another family after an enumeration value (`[a, 'x']`,
    `[a, y]` with `y` of `T2`): `E2010` naming the first element's type and
    the offending one's (`'T1'` and `'T2'`);
  - a `[...]` initializing a static array typed constant is `'Set'` too
    (8.1.1).
- *AST:* `SetType { baseType }`.

---

## 2.5 User-defined simple types & aliases

### 2.5.1 Type aliases - weak vs. distinct

| | |
|---|---|
| **Introduced** | Pascal; distinct-type `type T = type Base` D-early; **`NativeInt` as weak alias** 12 Athens |
| **Deprecated** | - |
| **Status** | ✅ Current |

`type T = Base` introduces a **weak alias** (same type identity for assignment;
shares RTTI). `type T = type Base` introduces a **distinct type** (separate type
identity and RTTI; what it still converts to and from depends on the kind of
`Base` - the notes below).

**Grammar**

```ebnf
(* TypeDecl and TypeDef are the chapter umbrella's. An alias is the TypeName
   of TypeSpec; a distinct type is TypeDef's first alternative: *)
DistinctType = "type" TypeName [ "(" ConstExpr ")" ] ;   (* (N): a code page, 7.1.2 *)
(* "type" "of" TypeName is another construct - a type reference, 15.2.2 *)
```

**Example**

```pascal
type
  TMyInt  = Integer;        // weak alias - same type as Integer
  TFooId  = type Integer;   // distinct type - own RTTI, own overload identity
```

**Semantics & parsing notes**

- ⚠️ *Keep the `type` marker on the AST.* The distinct-vs-weak choice affects
  **overload resolution** (a distinct type can select a different overload),
  **RTTI** (distinct types get their own type info), and implicit conversions.
- The leading `type` here is the reserved word `type` used as a *modifier*, not a
  section header - distinguish by position (inside a `TypeDecl` RHS).
- *After `type` stands a type's NAME, not a type written in place*
  (dcc64 37.0, 2026-11-29). `type Integer`, `type Double`, `type string`,
  `type ShortString`, `type Pointer`, `type Variant`, `type TEnum`, `type
  TRec`, `type TObject`, `type IInterface`, a qualified `type
  System.Integer` and a nested `type TOuter.TNested` compile, and so does a
  string's code page, `type AnsiString(1251)` (7.1.2). A structural type is
  `E2029 Identifier expected but '...' found` - `type array[0..1] of
  Integer`, `type procedure`, `type (a, b)`, `type 1..5`, `type set of
  Byte`, `type ^Integer`, `type class of TObject` - `type string[5]` is
  `E2029 ';' expected but '[' found`, and an instantiated generic (`type
  TArray<Integer>`, `type TG<Integer>`) is `E2574 Instantiated type can not
  be used for TYPE'd type declaration`. A declaration with a leading `type`
  takes no hint directive: `TI = type Integer deprecated;` is `E2029 ';'
  expected but identifier 'deprecated' found` (2.5.2).
- *What a distinct type converts to and from depends on its kind:* `type
  Base` is a new NAME, so it meets its base exactly where the row of its
  kind in 2.6.1 goes by family or by signature, and not where that row
  goes by the type's own name. With `TI = type Integer`, `TD = type
  Double`, `TS = type string`, `TE2 = type TE` of an enumeration, `TP =
  type Pointer`, `TR = type TRec`, `TC = type TObject`, `TPI = type
  PInteger` (dcc64 37.0, 2026-11-29; the kinds marked * 2026-12-20):
  - a type of a family or a signature assigns BOTH ways with its base
    (`J := I; I := J`, `E2 := E; E := E2`, `E2 := ea`) and computes with it
    (`I + J`, `I = J`): an integer, a real, Currency*, a string
    (AnsiString*, WideString*, ShortString*, a named `string[5]`*), Char*,
    Boolean*, an enumeration, a set* (sets of an enumeration and of its
    distinct copy meet too, 2.4.1), the untyped Pointer, a procedural
    type*, a method pointer*, a `reference to` type*, a class reference*,
    Variant*;
  - a nominal type assigns NEITHER way - a record, a class, an interface*,
    a static array*, a dynamic array*, a typed pointer (PChar* too):
    `R2 := R` is `E2010 Incompatible types: 'TR' and 'TRec'`, `Oc := Ob`
    `E2010 'TC' and 'TObject'`, `Ob := Oc` `E2010 'TObject' and 'TC'`,
    `PI := PI2` `E2010 'PInteger' and 'TPI'`, an interface `E2010
    'IInterface' and 'DIn'`. A distinct class is the same class at run time
    (`TC.ClassName` is 'TObject') and its members are the base's: `Oc :=
    TC.Create` is `E2010 'TC' and 'TObject'`;
  - a `var` or `out` parameter needs identity (2.6.1), which no distinct
    type has with its base: `V(J)` for `var X: Integer` is `E2033 Types of
    actual and formal var parameters must be identical: Integer and TI`;
  - among overloads the two are two types: `O(X: Integer)` beside `O(X:
    TI)` is no duplicate, `O(I)` and `O(J)` take their own, an enumeration
    value takes the enumeration's (`H(ea)` is `H(X: TE)`), and an integer
    LITERAL prefers neither - `O(5)` is `E2251 Ambiguous overloaded call
    to 'O'`;
  - `TypeInfo(TI)` is not `TypeInfo(Integer)`.
- `T = type of TypeName` is not a distinct type but a type REFERENCE,
  `class of`'s shape over any named type - 15.2.2.
- ⚠️ *`X = X` is the RE-EXPORT idiom of a NESTED type over a same-unit `X`.*
  Inside a class or record, the right side of `type X = X;` means the
  enclosing unit's `X` declared earlier in the SAME unit (dcc32 37.0):
  with a unit-level `TMode` enum, a class declaring `public type TMode =
  TMode;` compiles, and `THost.TMode.AllLocal` is that enum's value; a
  hint directive may follow (`TOverlayMode = TOverlayMode deprecated ...`).

  Everywhere else the right side finds the symbol being declared, and the
  declaration is `E2086 Type 'X' is not yet completely defined` (the rule
  of a type inside its own declaration, 3.3.2):
  - at unit level, even when a used unit declares `X` - `uses ra; type TRec
    = TRec; TMode = TMode;` is E2086 for the record and for the enum alike,
    in the interface and in the implementation section;
  - nested in a class, when the outer `X` comes from a USED unit - `public
    type TMode = TMode;` over `ra`'s TMode is E2086.
  dcc64 37.0, 2026-10-31.
- *AST:* `TypeAlias { name, baseType, distinct: bool }`.

### 2.5.2 Hint directives on type declarations

| | |
|---|---|
| **Introduced** | `deprecated`/`platform`/`library` Delphi 6/7; `experimental` later |
| **Deprecated** | - (these *produce* deprecation) |
| **Status** | ✅ Current |

Declarations may carry hint directives that the compiler reports on use -
types, and every other declaration that takes one. This section is the
directive and the type declarations that take it; the rule of the use, for
all of them, is 2.5.3.

**Grammar**

```ebnf
HintDirectives = { HintDirective } ;
HintDirective  = "deprecated" [ StringLiteral ] | "platform" | "library" | "experimental" ;
```

The hints may repeat - `platform platform`, `deprecated platform` - but
`deprecated` stands once: a second one is `E1030 Invalid compiler directive:
'DEPRECATED'` at it, after a type, a variable, a constant and a routine
alike (`procedure P; deprecated; deprecated;`) (dcc64 37.0, 2026-12-02).

Which type declarations take a hint is the table in the notes below.

After a type declaration and its hints dcc reads on for more hints, so the
next declaration with this one's `;` missing - `T = Integer` NEWLINE `U =
Byte;` - is `E1030 Invalid compiler directive: 'U'` at its name; a
variable's (`X: Integer` NEWLINE `Y: Byte;`, 3.1.1) and a field's (9.1.1)
alike, a constant's `E2029 ';' expected but identifier 'D' found`. Any
name is read so, a directive's too (`F: Integer stdcall;`, `X: Integer
cdecl Y: Byte;` are E1030 at `stdcall`, `cdecl`) - except `absolute`,
known after a variable only: after a field's or a type's type it is
`E2029 ';' expected but identifier 'absolute' found`. dcc64 37.0,
2026-12-02.

**Example**

```pascal
type
  TOld = Integer deprecated 'use TNew';
```

**Semantics & parsing notes**

- These are **directives** (B.4.2), legal as identifiers elsewhere; here they
  trail a declaration. `deprecated` may take an optional message string.
- *On a type declaration the directive stands before the `;`, and not
  every type takes one* (dcc64 37.0, 2026-11-29). After the `;` the word
  starts the next declaration: `TD = Integer; deprecated;` is `E2029 '='
  expected but ';' found`. By the right side of the declaration:

  | the right side | a hint before the `;` |
  |---|---|
  | a type's name (`Integer`, `string`, `PInteger`, `TArray<Byte>`, `TOuter.TNested`), `string[5]`, an enumeration, a subrange, `set of`, `file of` | taken, several in any order (`platform deprecated 'a' library experimental`); marks the type |
  | a record, class, interface, dispinterface, `object` or helper - a class completing a forward declaration included | taken after the `end`, alike |
  | a procedural type - `procedure`, `function`, `of object`, `reference to` | `library` first, right after the heading (and `of object`), then any hints; all of them mark the type |
  | a type that ends in a type it NAMES: `^T`, `class of T`, a distinct `type T`, a type reference `type of T`, a static or dynamic array | none: `E2029 ';' expected but identifier 'deprecated' found` at the hint (`';' expected but 'LIBRARY' found` for `library`) |

  - *The procedural row* (dcc64 37.0, 2026-12-20 and 2026-12-21): `T =
    procedure library;`, `T = procedure library deprecated 'x';`,
    `function: Integer library platform`, `procedure(A: Integer) of object
    library experimental`, `reference to procedure library deprecated 'm'`
    and `procedure library library` compile, and a use of the type gets
    one warning for each hint (W1001 with W1000, W1002 or W1003; 6.6.1).
    Any other hint where `library` is due is `E1030 Invalid compiler
    directive: 'DEPRECATED'`, naming it - `procedure deprecated`, `procedure
    platform`, `procedure experimental`, `function: Integer deprecated`,
    `procedure of object deprecated`, `reference to procedure deprecated`,
    `procedure platform library` - and so is one after a calling
    convention (`procedure stdcall library`, `procedure; stdcall
    library;`) and a calling convention after the hints (`procedure
    library stdcall` is `E1030 Invalid compiler directive: 'stdcall'`);
    `procedure library; stdcall;` has ended at its first `;` (`E2029 '='
    expected`). A variable of a procedural type written in place follows
    its type: `V: procedure library;` compiles, `V: procedure
    deprecated;` is E1030, and after an initializer the hint is the
    variable's (`V: procedure = nil deprecated;`).
  - *The last row* reads the hint where the type it ends in was already
    read, so what follows a NAME there is refused - `P = ^Integer
    deprecated;`, `A = array of Integer deprecated;`, `A = array of set of
    Byte deprecated;`, `T = type Integer platform;`, `T = type of TFoo
    platform;`, `C = class of TObject library;`. An element written as a
    record takes one after its `end` and marks nothing by it: `A =
    array[0..1] of record end deprecated;` compiles and a use of A is
    silent, as a field `F: record end deprecated;` is (dcc64 37.0,
    2026-12-20). The same types take a hint as a VARIABLE's type, where
    the hint is the variable's: `var P: ^Integer deprecated;` (dcc64 37.0,
    2026-12-02).
- *`library` is a reserved word (B.4.2), and the directive wherever a
  directive is due but one place:* after a type, on a method's heading
  (`procedure M; virtual; library;`), a field, a constant and a variable
  (`K = 1 library;`, `V: Integer library;`, `end library;`). A standalone
  routine's heading does not take it: `procedure F; library;` is `E2029
  Declaration expected but 'LIBRARY' found` (dcc64 37.0, 2026-11-29).
- Relevant to this reference's own **Deprecated** field: this is the mechanism by
  which the compiler marks something deprecated.
- *Where a marked declaration is reported* - the four warnings W1000 -
  W1003 and what counts as a use - is 2.5.3, for a type and for every
  other declaration that takes a directive.
- *AST:* attach `hints[]` to the declaration node.

### 2.5.3 Hint directives: where a marked declaration is reported

| | |
|---|---|
| **Introduced** | `deprecated`/`platform`/`library` Delphi 6/7; `experimental` later |
| **Deprecated** | - |
| **Status** | ✅ Current |

A use of a declaration that carries a hint directive (2.5.2) is reported
with one of four warnings - W1000 (`deprecated`), W1001 (`library`), W1002
(`platform`), W1003 (`experimental`), [C.2.1-C.2.4](C-diagnostics.md).
The rule is one for every declaration that takes a directive, not for
types alone (variables and constants 3.1, routines 6.5.1, fields and
methods 11.x, a unit's heading 1.2.1).

**Example**

```pascal
procedure OldProc; deprecated 'use NewProc';
begin
  OldProc;           // no message: the routine's own body
end;

begin
  OldProc;           // W1000 Symbol 'OldProc' is deprecated: 'use NewProc'
end.
```

**Semantics & parsing notes** (dcc64 37.0 - dcc32, dccosx64, dccaarm64
where said - 2026-11-27)

- *What is marked.* The symbol the directive is written on. Several
  directives mark it with each (`procedure P; deprecated; platform;`,
  `platform deprecated 'x'` with no `;` between, `C = 1 platform deprecated`):
  a use reports one message per directive, in the order of the numbers. A
  word repeated is accepted for `platform` (`platform; platform;` - one
  message) and refused for `deprecated` (`deprecated 'a'; deprecated 'b'`
  is the E1030 of 2.5.2). An enumeration VALUE
  takes none (`(eA deprecated, eB)` is E2029), a property takes none
  (13.1.1). On a method the hint directive is one of the tail directives of
  the heading, and its place among the others is 11.1.3's: `virtual;
  deprecated; abstract;` compiles, `deprecated; virtual;` and `virtual;
  abstract; deprecated;` are E2169. A directive refused where it stands -
  after a type that takes none (2.5.2's table: `TP = ^TFoo deprecated;`)
  - marks nothing: a use of the type reports no W1000 / W1001 / W1002 /
  W1003. dcc64 37.0, 2026-12-15.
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
  reports the type).
- *An implementation heading's directive.* A standalone routine's
  implementation heading may write one the interface declaration does not
  (`procedure C; platform;` in the implementation): the symbol is marked
  from that heading on - a use above it in the unit is silent, a use below
  it and every importer's reports - and joins the declaration's own
  (`deprecated` in the interface, `platform` on the heading: both). A
  `deprecated 'text'` on both keeps the interface's text. A METHOD's
  implementation heading (`procedure TC.M; deprecated;`) does not mark the
  method - `C.M` is silent everywhere - and only silences its own body, see
  the context rule.
- *A use is every place the name is bound* (3.3.2), read after overload
  resolution - the routine a call's arguments chose, the one of a
  procedural target's signature for a name with no call (`P := Ov`), the
  first declared overload for `P := @Ov` (6.3.3), the one a call with no
  argument takes for a bare `Ov;`. The choice is made in the whole set of
  6.3.3, level by level (dcc64 37.0, 2026-12-21): `inherited M;` with no
  argument list is the ancestors' `M` with no parameter, not the first one
  declared there (`M(X: Integer); overload; deprecated;` before `M;
  overload; platform;` gives W1002); a bare `inherited;` is the ancestor
  method of the enclosing method's own parameters, looked for past a level
  that declares the name with other parameters only (`TC.M(const S:
  string); override;` over TB's `M(X: Integer); override;` uses TA's `M(const
  S: string)` and reports its mark). In a type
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
  (`'TOldG`1'`); `TG<TOld>` reports `TOld`.
- *Trivia after the name moves nothing:* the row stands on the line the
  name is written on, whatever follows it - a comment, a line break, a
  directive (`OldProc` alone on its line, its `;` three lines below). A
  unit's W1004 - W1007 is the one that follows the token AFTER the name
  (1.2.1): `U { c }` on one line and its `,` on the next reports at the
  `,`. dcc64 and dcc32 37.0, 2026-11-30.
- ⚠️ *The declaration's own name is no use, and in the declaring unit a
  directive holds from the END of its declaration.* A class naming itself
  in its members, a forward class used before its completion (`TFwd =
  class;` ... `F: TFwd;` ... `TFwd = class ... end deprecated;`), a
  routine's heading: silent. After the declaration the unit's own uses
  report like anyone's, the name segments of an implementation heading
  excepted (`procedure TOld.M(A: TOld)` reports the parameter's type, not
  the qualifier). A member's OWN directive holds from the end of the
  member's declaration, its type's share from the end of the type's: in
  `TE = class function GetCur: Integer; platform; property Cur: Integer
  read GetCur; end deprecated;` the property's `read GetCur` is `W1002
  Symbol 'GetCur' is specific to a platform` and no W1000 (dcc64 and dcc32
  37.0, 2026-11-30). One exception to the order: the target of a pointer type
  declared BEFORE the marked type (`PF = ^TFwd2;` above `TFwd2 = class ...
  end deprecated`) is reported - dcc resolves it at the end of the type
  section.
- ⚠️ *A type named through its unit is reported in a type position and not
  in an expression.* `var X: U.TOld;`, `class(U.TOldC)`, `array of U.TOld`,
  `on U.EOld do`, `[U.OldAttribute]` report; `U.TOld(I)`, `C is U.TOldC`,
  `SizeOf(U.TOld)`, `TypeInfo(U.TOld)`, `U.TOldC.Create`,
  `TList<U.TOld>.Create` and the `U.TOldC` of `U.TOldC.Make` do not (the
  member `Make` still does). A routine, a variable or a constant named
  through its unit reports as without it. This is the compiler's gap, not a
  rule to rely on.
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
  uses, and the reverse.
- ⚠️ *Messages dcc raises where no name stands.* They are the uses the
  compiler makes itself.
  - *A dispatched call is reported a second time.* A call of a marked
    `virtual` / `dynamic` instance method - not a class method, not a
    constructor, not after `inherited`, not one declared `overload` - is
    reported at the name and once more at the line of the `end` closing the
    routine, anonymous method or main block it stands in, one message per
    call. A property read or written through such an accessor is silent at
    the use and reported there too (`C.P := C.P + 1` over a virtual
    deprecated `GetP` / `SetP`: both at the `end`). That second message
    answers to the state after the `end` (1.3.6), not to the one at the call.
  - *An `override` of a marked method is reported at the override's name* -
    `procedure V1; override;` over `procedure V1; virtual; deprecated;`, the
    text included - unless the ancestor declares the method `overload`
    (then no override of the set reports, whichever it overrides). The
    override itself is not marked: a call through the descendant is silent.
  - *A class's method bound to an interface's.* A class that lists an
    interface binds each of the interface's methods (the base interfaces'
    too) to a method of its own or of an ancestor, by name and signature or
    by a resolution clause; when that method is marked it is reported at
    the class's line, and once more at the line of the token ending the
    type section (not for an `overload`). Both answer to the state at that
    token - a class under `{$WARN SYMBOL_DEPRECATED OFF}` is reported when
    the section's end is past the `ON`. A class nested in a type is bound
    when the outermost type section is complete - its second row and the
    state are that section's end; a generic class, and a class inside a
    generic type, is reported at its own line alone (1.3.6). A descendant does not repeat its
    ancestor's interfaces. The interface's own marked method implemented by
    an unmarked one reports nothing.
  - *A class operator the compiler applies* (9.3.1) is a use of it, named
    by its internal name (`W1000 Symbol '&op_Addition' is deprecated`; the
    names are listed in 6.4.1):
    - an operator over a record - `A + B`, `-A`, `not A`, `A = B`, `A in
      B`, each of the binary and unary operators - reports the operator
      the operands choose, as a call's arguments choose an overload: of
      `Multiply(TR, TR)`, `Multiply(TR, Integer)` and `Multiply(Integer,
      TR)` marked differently, `A * B`, `A * 2` and `2 * A` report each
      its own. A conversion that takes an operand to the operator's
      parameter is reported with it (`A + 1` under `Add(TR, TR)`: the
      `Add` and the `Implicit` of the 1);
    - `Inc(A)`, `Dec(A)`, `Round(A)`, `Trunc(A)` over a record with that
      operator (`&op_Increment`, `&op_Decrement`, `&op_Round`,
      `&op_Trunc`);
    - a value that goes where another type is wanted through an
      `Implicit` operator: every conversion site (2.6.5 - the right side
      of an assignment, `Exit(V)`, an argument, each element of `[a, b]`,
      an initializer and the rest of its list), a `for` loop's bounds,
      and the condition of `if`, `while` and `repeat` (an `Implicit` to
      Boolean). Among several, the one
      from exactly the value's type to exactly the wanted one, else the
      one a built-in conversion completes (`M := 'x'` takes
      `Implicit(string)`, `M := 1.5` `Implicit(Double)`);
    - a cast `T(V)`: the `Explicit` operator when one takes V to T, else
      the `Implicit` one (`Integer(A)` with `Implicit(TR): Integer` alone
      reports that).
    The operators of a marked RECORD are not marked by it (as its other
    members are not). The place silences its own kind as for a name, and
    in the declaring unit an operator holds from the end of its
    declaration: the record's own methods report it. Every row stands on
    the line of the token AFTER the expression and answers to the state
    there (1.3.6), and is printed twice.
  - *A `for ... in` loop* (5.5.2) uses the collection's `GetEnumerator`,
    the enumerator's `MoveNext`, its `Current` property and the method that
    property reads, and reports each one that is marked - `Current` itself
    when its type marks it, `GetCurrent` by its own name - at the line of
    the token after the collection (the `do`), under the state there. Of
    overloads the one with no parameter is the one used - an ancestor's
    where the type's own set has none (a derived enumerator's
    `MoveNext(X: Integer); overload; deprecated;` is not the loop's, the
    ancestor's `MoveNext` is; an ancestor's deprecated `GetEnumerator`
    beside the descendant's `GetEnumerator(X: Integer); overload;` is
    reported; dcc64 37.0, 2026-12-21); a helper's
    `GetEnumerator`, an interface's and a record's count alike; a
    `virtual` one is reported once more at the `end` of the body, as any
    dispatched call. `GetEnumerator` and `MoveNext` are printed twice, the
    read of `Current` once. A loop over an array, a string or a set uses
    none.
  - *A name inside a `{$IF}` or `{$ELSEIF}` expression* is a use of what
    it finds - a constant compared (`{$IF OldK = 5}`), the argument of
    `Declared`, `SizeOf`, `High` - with no short circuit (`{$IF True or
    (OldK = 5)}` reports), in an `{$ELSEIF}` after a branch already taken,
    and in a directive inside a region another condition skips. At the
    name's own line, under the state at the directive (`{$IF OldK = 5}
    {$WARN SYMBOL_DEPRECATED OFF}` reports); a routine body that silences
    the kind silences it here. One exception: `Declared(U.Name)` with a
    unit qualifier says nothing (`{$IF U.OldK = 5}` reports).
  - *The abstract methods of a class constructed* (W1020, 12.2.4): each
    one that is marked is reported before its own W1020 row, at the same
    token - the one after the call - and under the state there, whatever
    the state of W1020 is (`{$WARN CONSTRUCTING_ABSTRACT OFF}` leaves the
    W1000). The method is the one the class's own lookup finds: a
    descendant that overrides it reports nothing for it.
  dcc64 and dcc32 37.0, 2026-11-30 - the same rows from both.
- *Where and under which state.* The message stands on the line of the
  name and answers to the state at the token after the name - a member
  named after a `.` on a value (`C.M`, `R.F`) to the state at its own
  name (1.3.6, which owns the positions - those of the second messages
  above too). dcc
  prints a use in a type position, a member named through its type
  (`TC.OldClassM`), an operator and a conversion twice - the same line and
  text. The
  state at the DECLARATION is irrelevant: a symbol
  declared under `{$WARN SYMBOL_DEPRECATED OFF}` or `ERROR` warns where it
  is used like any other. The text is `Symbol '<name>' is deprecated`, with
  `: '<text>'` when the directive writes one - the literal's value (`'it''s'`
  prints `it's`), an empty one included (`deprecated ''` prints `: ''`); the
  name is the bare declared name, never qualified. Every target compiler
  reports `platform` alike - dcc32, dcc64, dccosx64, dccaarm64.
- *From a compiled unit.* A `.dcu` carries the directives of every symbol,
  of the unit heading, the members' share of their type's, and one written
  on an implementation heading alone: a program compiled against the `.dcu`
  gets the rows it gets from the source - those of the operators, the
  conversions, the for-in loops and the `{$IF}` names too. One loss: `deprecated ''` is
  stored as `deprecated`, and dcc itself then prints no text.

---

## 2.6 Type identity & compatibility

### 2.6.1 Identity, compatibility, assignment-compatibility

| | |
|---|---|
| **Introduced** | Pascal (pre-1995) |
| **Deprecated** | - |
| **Status** | ✅ Current |

Three relations between types. **Identity**: two types are one type.
**Compatibility**: two operands may meet in one operator - stated with each
operator (ch.04). **Assignment-compatibility**: a value of one type may go
to a place of another - the relation of every site that takes a value, and
the subject of this section. A constant's range against its target is 2.6.2,
the two warnings of a lossy integer conversion 2.6.3.

**Semantics & parsing notes**

- *Identity is by declaration, never by shape* (dcc64 37.0, 2026-11-29):
  - A type declaration makes one type, and two NAMED types are identical
    only when they come from the same declaration: two named types of one
    shape (`TA`, `TB`) are `E2010 'TA' and 'TB'`.
  - An alias `T = Base` is `Base` itself, as a predefined type's other
    names are that type; `T = type Base` is a new type (2.5.1) - this is
    why `type T = type Integer` differs from `Integer`. Which names are
    one type is the table of the next note.
  - A type written in place - an UNNAMED type - is a type of its own each
    time it is written, whatever its kind, and one type for the names of
    one declaration list: after `var X1: array[0..1] of Integer; X2:
    array[0..1] of Integer;` `X1 := X2` is `E2008 Incompatible types`,
    after `var Y1, Y2: array[0..1] of Integer;` `Y1 := Y2` compiles.
    Identity shows it for every kind - under `{$T+}`, `var Q := @U1; Q :=
    @U2` is refused for two writings of `1..5`, of `0..127`, of `set of
    Byte`, of `file of Byte`, of `array[0..1] of Byte`, of `record ...
    end` and of `string[5]`, and for an in-place `0..255` beside a Byte,
    and compiles for `U1, U2: 1..5` of one list; a `var` parameter of a
    named type refuses the same type written in place (`E2033 ...: TSub
    and 1..5`, `TSet and Set`, `TF and Text`, `TPI and Pointer`, `TProc
    and Procedure`, `TArr and array[0..1] of Byte`, `TDyn and array of
    Integer`, `TE and :2`, `TUniq and :4`), as it refuses another named
    type of its shape (`TSub and TSub2`, `TSet and TSet2`, `TF and TF2`).
    What ASSIGNS is the kind's row below, not identity: two subranges, two
    sets and two procedural types written in place assign; two
    enumerations (`E2010 ':1' and ':2'`), two records (`E2010 ':1' and
    ':2'`; against a named one `'TR' and ':1'` - 9.1.1), two static
    arrays, two dynamic arrays and - under `{$T-}` - two pointers (each
    `E2008`, their two names reading alike, 2.6.4) do not, and two files
    never assign (`E2015`). dcc64 37.0, 2026-12-21. Inside a generic
    instantiation two writings of one type argument may be one type -
    16.3.3, 16.5.1.
  - One exception to identity: a `var` / `out` parameter of a short string
    type takes a variable of ANY short string type of its declared length
    - `var A: TS5` for `TS5 = string[5]` takes a `string[5]` written in
    place, another named `TS5b = string[5]` and a distinct `type TS5`; a
    `string[7]` or a ShortString is `E2033 ...: TS5 and ShortString`, and
    under `{$V-}` any length passes. The types stay distinct elsewhere:
    under `{$T+}` `P5 := @N5b` for a `^TS5` is E2010. A `var X:
    ShortString` is the open string of 6.2.2. dcc64 37.0, 2026-12-21.
  - A record or an enumeration written in place converts to nothing but
    its own type: against a Variant, a pointer, `nil`, an ordinal, a
    named record of its shape or another one written in place each is
    E2010 naming it by its number - `V := R` is `'Variant' and ':1'`, `R
    := nil` `':1' and 'Pointer'`, `I := R` `'Integer' and ':1'`; after
    `E: (eA, eB)`, `E := nil` is `':1' and 'Pointer'`, `I := eA` `'Integer'
    and ':1'` and `T := eA` over a named `TE` `'TE' and ':1'` - its values
    are of its type, and a string indexed by one (`S[eA]`) is `'Integer'
    and ':1'` (dcc64 37.0, 2026-12-18; the number is 2.6.4's).
  - Two instantiations of a generic with identical arguments are one type
    (16.3.2).
  - One representation is not one type: `Real` and `Double`, and
    `Extended` and `Double` where both are 8 bytes, are two types each
    (2.3.1).
  - Identity is asked of a `var` / `out` parameter's argument (`E2033`,
    6.2.2), of two declarations of one routine name - identical parameter
    types make a duplicate, not an overload (`E2004`, 2.2.1) - and of an
    implementation heading against its declaration (`E2037`, 3.3.2).
    Every other site asks assignment-compatibility.
- *One type under several names* (dcc64 / dcc32 37.0, 2026-12-21: a
  `var` parameter of the first name takes a variable of each other one;
  a message prints the first name, 2.6.4):

  | one type | its names |
  |---|---|
  | `Integer` | `LongInt`, `Int32`, `FixedInt` |
  | `Cardinal` | `LongWord`, `UInt32`, `FixedUInt`, `UCS4Char` |
  | `ShortInt`, `Byte`, `SmallInt`, `Word` | `Int8`, `UInt8`, `Int16`, `UInt16` |
  | `Int64` / `UInt64` on Win64, `Integer` / `Cardinal` on Win32 | `NativeInt` / `NativeUInt` (2.2.1): a `var N: Int64` takes a NativeInt under dcc64 and is `E2033 ...: Int64 and Integer` under dcc32 |
  | `Char` | `WideChar`, `UCS2Char` |
  | `AnsiChar` | `UTF8Char` |
  | `string` | `UnicodeString` |
  | `PWideChar` | `PChar` |
  | `Text` | `TextFile` |
  | `IInterface` | `IUnknown` |
  | any type `Base` | each alias `T = Base`, and an alias of an alias |
  | a generic instance | each writing of it with identical arguments, an argument's alias included (`TList<Integer>`, `TList<TAl>` - 16.3.2) |
  | System's `OpenString` | the type of a `var X: ShortString` parameter under `{$P+}` (6.2.2) |

  NOT one type: a distinct `type Base` and its base (2.5.1); `Real` and
  `Double`, `Extended` and `Double` where both are 8 bytes (2.3.1);
  `Boolean` and `ByteBool` (2.2.2); two typed pointers to one base, `PI1 =
  ^Integer` and `PI2 = ^Integer` - `E2033 ...: PI1 and PI2` under `{$T+}`
  as under `{$T-}`, although under `{$T+}` they assign (10.1.5).
- ⚠️ *Three values go by their own rule, not by a type* - on the right of
  `:=` (dcc64 37.0, 2026-12-02):
  - `@X` (of a variable) goes to a pointer, an object, a class reference
    and a plain procedural type under `{$T-}`, the default; to an ordinal,
    a real, a long string, a set, a record, a static or dynamic array, an
    interface, a Variant, a method pointer or a `reference to` type it is
    `E2010 Incompatible types: 'T' and 'Pointer'` (`I := @J`, `S := @J`,
    `V := @J`, `M := @J`; NativeInt is named `'Int64'`, a UnicodeString
    `'string'`). Under `{$T+}` at the `@` the value is a typed pointer
    (4.8), which an object and a plain procedural type do not take either:
    `O := @I` is `E2010 'TObject' and 'Pointer'`, `PP := @I` `E2010
    'TProcP' and 'Pointer'`, while a class reference still does (`C :=
    @I`, `CC := @I` of a `class of TObject` compile);
  - `[...]` goes to a set and a dynamic array (8.2.2); to anything else, a
    pointer, a class and a procedural type included, `E2010 'T' and 'Set'`
    (`I := [1]`, `P := [1]`, `SA := [1]` of a static array);
  - `U^` of an untyped Pointer goes nowhere: `E2010 'T' and 'procedure,
    untyped pointer or untyped parameter'`, a pointer target too (10.1.1).

  To a ShortString each of the three is `E2008 Incompatible types` - the
  next note.
- ⚠️ *Every refusal into a short-string target is `E2008 Incompatible
  types`, never E2010* - a ShortString, a `string[N]` named or written in
  place, a variable, a field or a value parameter of one: an integer, a
  real, a Boolean, a pointer, `nil`, a record, a class instance, a set, an
  array static or dynamic, the three values above. A short string as
  the SOURCE is the ordinary `E2010 Incompatible types: '<target>' and
  'ShortString'` (`I := SS`). dcc64 37.0, 2026-12-20, 2026-12-21.
- ⚠️ *Assignment-compatibility IS the implicit conversion of a lone value
  parameter of a routine that is not overloaded.* `d := v` and `F(v)`
  against `procedure F(A: T)` compile for the same pairs, so 6.3.4's
  conversions are this relation's, and a candidate of an overload set
  takes LESS than it: four conversions an assignment makes reach no
  overload - a typed pointer or a PChar to a class reference, a PChar to a
  ShortString, an interface to the untyped Pointer, a `reference to` value
  to another `reference to` type of its signature (6.3.4, which owns the
  list; 6.3.6 ranks the conversions by their source). dcc64 37.0, 2026-11-06.
- *Every conversion site (2.6.5, which owns the list) asks this relation,*
  and a refusal is the same `E2010 Incompatible types: 'Dst' and 'Src'`
  at the value, the two types named as 2.6.4 says, or `E2008 Incompatible
  types` when the two names read alike (dcc64 37.0, 2026-11-07). At some
  of the sites:
  - a declaration with a value - an initialized variable (`var GS: string
    = 5`, `var GI: Integer = 1.5` - 'Integer' and 'Double'), a typed
    constant (`const CBo: Boolean = 1`), an inline variable with a type
    (`var LI: Integer := 'x'` - 'Integer' and 'Char'); `var GD: Double =
    5`, `const CE: TE = e2`, `const CSE: TSE = [e1]`, `var GPC: PChar =
    'abc'`, `var GP: Pointer = nil` compile;
  - a `for` counter from its bounds - one `E2010` for the counter
    whichever bounds fail (`for C := 0 to 10` of a Char: one, 'Char' and
    'Integer');
  - a `for-in` variable from its element, the variable reported against
    the element ('Byte' and 'Char' for `for B in S`): `for B in DA` of a
    Byte over `array of Integer` compiles, `for I in SE` of an Integer
    over a `set of TE` and `for AC in S` of an AnsiChar over a string are
    `E2010` - except that a set of characters walks byte characters any
    character variable takes (5.5.2: `for C in S` of a Char over a `set of
    AnsiChar` compiles).
- *What a target takes, by its kind.* Beside a value of its own type
  (identity) a target takes the sources of its row; every refusal is
  `E2010` unless a code is given. How the same conversions rank when
  several overloads take the argument is 6.3.5, 6.3.6. dcc64 37.0, 2026-11-06
  (rows with a later check say so):

  | target | takes | refuses |
  |---|---|---|
  | integer type or subrange | every integer type and subrange, whatever the two widths and ranges - narrowing needs no cast (`SmallInt := Int64Var`, the note below), and two subranges need not overlap (`A := B` for `TA = 1..5`, `TB = 10..20`, no diagnostic) | a real (`I := D` is `E2010 Incompatible types: 'Integer' and 'Double'` - `Trunc` / `Round`); a Boolean (`Integer := LongBool`); `Int64 := Currency`; a pointer (`NativeInt := Pointer`); a character (`var LI: Integer := 'x'`) |
  | real type | an integer (`var GD: Double = 5`) | |
  | Boolean type | | an integer (`const CBo: Boolean = 1`) |
  | character type | a one-character literal or constant, for Char, WideChar and AnsiChar alike (`AC := 'a'`, `C := Chr(65)`); WideChar is Char | a longer literal (`C := 'ab'`, `C := #13#10`); a Char VARIABLE for an AnsiChar and an AnsiChar one for a Char; a Variant |
  | enumeration or a subrange of one | the enumeration and each of its subranges, whatever their ranges (`E := ES`, `ES := ES2` for `ES = e1..e2`, `ES2 = e2..e3`) | every other scalar (6.3.4) |
  | set | a set whose base is of the same ordinal family, and a `[...]` (2.4.1, which owns the rule) | a class instance; a Variant |
  | string type | the conversions of 7.3.2 | an integer (`var GS: string = 5`) |
  | `PChar` / `PAnsiChar` | a string literal or a TRUE string constant (`PC := KS`) | a typed string constant |
  | untyped `Pointer` | every pointer; an interface (`Ptr := Intf`); a type's NAME, being a class reference (`Pointer := TComponent`); `nil`; the constant 0 and `@X` (pointer rows below) | a procedural value (`Pointer := P0` of a parameterless procedure variable); a Variant; `Ptr := F0` of a parameterless function, which is called (`E2010 'Pointer' and 'Integer'`); `Ptr := G1` of a procedure that needs an argument (`E2035`) |
  | typed pointer | `nil`; the untyped Pointer; the integer constant 0 written as a literal or folded from literals (`P := 0`, `PI := 0`, `PC := 0`, `P := 0 + 0` - every pointer takes it); `@X` - under `{$T-}` for every typed pointer, under `{$T+}` for those of X's type alone (`PByte := @I` is `E2010` there) | another typed pointer type, which is nominal under `{$T-}` (`PI := PI2`, `PInteger := PI`) and meets those of its base type under `{$T+}` at the statement (10.1.5); a named constant `K0 = 0`; an interface; a Variant |
  | class | an instance of the class or of a descendant (12.1.1); the untyped Pointer (`TObject := Ptr`) | a typed pointer (`TObject := PI`); a class reference or a type's name (`TObject := ClassRef`, `TObject := TComponent`); the constant 0; a Variant |
  | class reference | a class's NAME (`TClass := TComponent`); ANY pointer - the untyped one, a typed one, PChar, PPointer (`TClass := PI`, `TComponentClass := PI`) | an instance (`TClass := Obj`); a Variant |
  | interface | an instance of a class that lists it (14.2.1); for `IInterface` / `IUnknown` alone a Variant, a cast checked at run time | a Variant for any other interface (`IA := V`) |
  | procedural type (plain, `of object`) | a routine or method of its signature, `nil` (6.6.1) | a class instance, an interface, a class reference; the constant 0; a Variant |
  | `reference to` type | a `reference to` value of another type of its signature; a plain or a method value; a distinct copy `type TP1` and TP1 both ways; and, the type being an interface (17.1.1), an instance of a class that lists it (`R := Impl`, `R := TImpl.Create()` for `TImpl = class(TInterfacedObject, TRefF)`) | the paren-less `R := TImpl.Create` - there the constructor's method reference; a class instance, interface or class reference that does not list it |
  | static array | its own type alone; an array of characters a string literal or true string constant by its length - up to the array's for a zero-based one (`CA := 'ab'`, `CA := 'abcd'` for `array[0..3] of Char`; `CA := 'abcde'` is `E2010`), exactly the array's for another low bound (7.3.3, which owns the rule; dcc64 37.0, 2026-11-29) | a class instance, an interface, a class reference; a Variant |
  | record | its own type; what a `class operator Implicit` of it takes (9.3.3); a `TGUID` an interface type's name where the interface has a GUID (`G := IA` without one is `E2232`) and, in a typed constant or an initialized variable only, a string literal (`var G: TGUID = '{...}'`; in a statement or an inline variable `E2010` - 3.2.2) | without such an operator a class instance, a Variant, a set |
  | `Variant` | the values 6.3.6 lists | a type's name (`Variant := TComponent`: `E2010 Incompatible types: 'Variant' and 'class of System.Classes.TComponent'`); `nil` (`'Variant' and 'Pointer'`); a `reference to` value (`Variant := RP0`); a set and a `[...]` (2.4.1; `'Variant' and 'Set'`) - for an attribute's Variant parameter alike (`[TVa(nil)]`, `[TVa(TObject)]`, `[TVa([1])]`; dcc64 37.0, 2026-12-15) |

  A distinct type `type Base` meets its base where its row goes by family
  or signature, and not where it goes by the type's own name (2.5.1).
- ⚠️ *Numeric narrowing needs NO cast* (dcc32 37.0): assigning a wider
  ordinal to a narrower one (`SmallInt := Int64Var`) is plain assignment,
  not a type error. A *variable* source silently truncates (or raises
  `ERangeError` under `{$RANGECHECKS ON}`); a CONSTANT source out of range
  is judged at compile time (2.6.2), and the silent loss can be asked for
  as a warning (2.6.3). The `TypeName(Expr)` cast of ch.04 states intent
  or reinterprets; no narrowing assignment needs it to compile.
- ⚠️ *A name that is called gives its result, not itself* - the source is
  then the result's type:
  - a parameterless FUNCTION value is called (6.6.1): `I := F0` compiles;
  - for any target that is no procedural type, a constructor named
    through a class without parentheses is called, its value the class
    constructed (5.7): `A := TB.Create` for `A: TA` is `E2010 'TA' and
    'TB'` as `A := TB.Create()` is, and `H := TC2.Create` for `H:
    TC<string>`, `TC2 = class(TC<Integer>)`, `E2010 'TC<string>' and
    'TC2'` (dcc64 37.0, 2026-11-27) - unlike a procedure named alone,
    which is its address.
- *AST:* no node; this drives the type-checker pass.

### 2.6.2 A constant for an ordinal target (E1012, W1012)

| | |
|---|---|
| **Introduced** | Pascal (pre-1995) |
| **Deprecated** | - |
| **Status** | ✅ Current |

A constant that goes to an ordinal target is checked against the target's
range at compile time: outside it the constant is an error, `E1012 Constant
expression violates subrange bounds`, or the warning `W1012` of the same
text ([C.2.13](C-diagnostics.md)).

**Example**

```pascal
var B: Byte; I: Integer;
begin
  B := 300;          // E1012
  I := 3000000000;   // W1012, compiled
  B := Byte(300);    // no message - a cast
end.
```

**Semantics & parsing notes**

- *What is checked.* A constant expression - a literal, a named constant
  (`const KC = 3000000000` alike), a folded operator (`B := 255 + 1`), one
  folded from a cast (`TSub(3) + 10`) or from `Low` / `High` of a static
  array variable (`A[Low(A) - 1]`) - against the range of the target it
  goes to. A cast TO THE TARGET'S type silences the check (`B := Byte(300)`
  compiles, truncating), and a non-constant operand anywhere does too (`B
  := A + 300`). A constant typed by a cast to another type, or by an
  intrinsic, is judged by the value the cast leaves, as a constant read by
  its value is: `B := Word(300)`, `B := KW` of `KW = Word(300)`, `Sh :=
  Byte(200)`, `B := Integer(-1)`, `W := Integer(70000)`, `C := Integer(-1)`,
  `Sm := Word(40000)`, `B := High(Word)`, `B := Low(ShortInt)` and `B :=
  Int64(300)` are E1012, `I := Cardinal(3000000000)`, `I :=
  High(Cardinal)` and `I := Int64(3000000000)` W1012, while `B :=
  Byte(Word(300))`, `Sh := Byte(100)`, `W := Word(-1)` (65535), `B :=
  Word(300) - 100` and `U64 := UInt64(-1)` compile with no message (dcc64 /
  dcc32 37.0, 2026-11-30). A folded expression is judged by the value and the type its fold
  gives (4.2.1): `I64 := 18446744073709551615 + 0` is W1012 like the
  literal alone, `I := 3000000000 + 0` like `I := 3000000000` (dcc64 37.0,
  2026-11-29).
- ⚠️ *E1012 or W1012: by the constant's own size and the target's host*
  (2.2.5). A constant outside the target's range is judged in this order
  (dcc64 / dcc32 37.0, 2026-11-28; the same verdicts at every site and on
  both compilers):
  1. A constant whose own type is 64-bit - its value is below -2147483648
     or above 4294967295, or a cast or an intrinsic says so (`Int64(-1)`,
     `Trunc(X)`, `High(Int64)`) - is `E1012` for a target whose host is
     under 4 bytes (`B := 5000000000`, a Word alike) and for a UInt64 (a
     negative value, `U64 := Int64(-1)`), and `W1012` for the whole types
     `Integer`, `Cardinal` and `Int64`: `I := -2147483649`, `I :=
     5000000000`, `C := 5000000000`, `C := -2147483649`, `C := Int64(-1)`
     and `I64 := 18446744073709551615`. A UInt64 value above High(Int64)
     is W1012 for an Int64 (`I64 := $FFFFFFFFFFFFFFFF`) - except
     9223372036854775808, which goes to an Int64 with no message.
     ⚠️ For a SUBRANGE whose host is 4 or 8 bytes the verdict follows
     neither the constant nor the host, and for some ranges it VARIES
     BETWEEN RUNS of dcc over one source. With `V := 5000000000` (and
     `Int64(-2)`, `7000000000` alike), 25 runs of each, dcc64 37.0,
     2026-12-21:
     - always `E1012`: `0..65536`, `-1..65535`, `-2147483648..5`,
       `2147483647..2147483647`, `90000000..2147483647`,
       `100000000..3000000000`, `3000000000..4000000000`,
       `5000000000..6000000000`;
     - always `W1012`: `0..2147483647`, `5..2147483647`, `0..2147483646`,
       `-5..2147483647`, `-2147483647..2147483647`,
       `-2147483648..2147483646`, `0..3000000000`, `0..5000000000`
       (`X5G := Int64(-1)` of it too);
     - one or the other, by the run: `0..30000000` (21 runs E1012, 4
       W1012), `0..50000000` (18 to 20 E1012), `40000000..70000000` (4
       E1012, 21 W1012); dcc32 switches alike.

     So only the two fixed groups can be relied on, and a range not listed
     here is to be probed more than once.
  2. A constant of 32 bits or less is `E1012` - `B := 300` (Byte), `Sh :=
     200`, `W := 70000`, `W := -1`, `C := -1`, `U64 := -1`, a user
     subrange (`A := 0`, `A := 10` for `1..5`, an enumeration subrange's
     `E := e3`) - but for one case: a CARDINAL value (2147483648 ..
     4294967295) going to a target of a SIGNED host that holds the value
     read as an Integer is `W1012` - `I := $FFFFFFFF`, `I := 3000000000`,
     and also `Sh := $FFFFFFFF`, `Sm := 4294967295` and `SN := $FFFFFFFF`
     of a `-5..5` (-1 fits them), while `Sh := $80000000`, `B :=
     $FFFFFFFF`, `Su := $FFFFFFFF` of a `0..9` and `RMI := 2147483648` of
     a `0..2147483647` are E1012.

  The W1012 stands at the token after the constant (the `;`, `,`, `)`,
  `:` or `do` that follows it), where its state is read (1.3.6). Two
  reports of one line are told apart by 1.3.6's column rule as any two
  messages are: `X := 300; Y := 400;` is one E1012, the same statements
  spaced well apart, and `(1, 300, 2,` with `400)` far to the right, two
  (dcc64 37.0, 2026-12-21).
- *Where it applies* - at every conversion site (2.6.5) whose target is
  ordinal, with the same verdicts, and at three places that are no
  conversion site: an index (8.1), a short string's index (7.1.3) and a
  `case` label (5.3.2). At some of the sites (dcc64 37.0, 2026-11-26):
  - an initialized declaration (`var X: Byte := 300`, `const K: Byte =
    300`, `var G: Byte = 256`); the value of `Exit(V)` in a function
    against its result (`Exit(300)` for a Byte, `Exit(-1)` for a
    Cardinal);
  - a routine's argument (`PB(300)` for `X: Byte`) - of an overloaded
    routine against the parameter of the overload chosen (`PO(300)` for
    `PO(B: Byte)` beside `PO(S: string)`) - and a parameter's DEFAULT
    value (`B: Byte = 300`, `S: TSub = 9` for `1..5`, `C: Cardinal = -1`;
    `I: Integer = 3000000000` is W1012);
  - a `for` bound (`for I := 0 to 3000000000` over an Integer is W1012, as
    the assignment is);
  - an element of a `[...]` against an open array's or a dynamic array's
    element type (`PB([1, 300])`, `DA := [1, 256]` for an `array of
    Byte`); each element and field of an aggregate `(...)` initializer at
    any depth (`(1, 300)` for an `array[0..1] of Byte`, `((1, 2), (3,
    256))`, `(B: 300)`, `(R: (S: 6))`, an `array[TE] of TSub = (1, 2,
    8)`).

  An intrinsic's slot that is judged by its class is no site: `Include(S,
  300)`, `Exclude(S, 256)` and `300 in S` for a `set of Byte`, and
  `FillChar(A, 4, 300)`, compile with no message (dcc64 37.0, 2026-12-20).
- *A `[...]` read as a SET* takes integer elements from 0 to 255 whatever
  the set's base: `S := [256]` and `I in [1, 300]` are E1012, while `S :=
  [11]` for a `set of 1..10` compiles; the same for a set whose type is
  written in place (`W: set of Byte = [1, 256]`, `W := [0, 300]`).
- *An inferred variable has the type 3.1.3 infers, which for an integer
  constant is not always a whole builtin type:* after `var Y :=
  3000000000` (a Cardinal) `Y := -1` is E1012, after `var Q := 300` (an
  Integer) `Q := -1` compiles, and after `var Z := 100000` (the anonymous
  `0..2147483647`) `Z := -1` is E1012 (dcc64 37.0, 2026-12-20).

### 2.6.3 An integer value its target may not hold (W1071, W1072)

| | |
|---|---|
| **Introduced** | Pascal (pre-1995) |
| **Deprecated** | - |
| **Status** | ✅ Current |

An integer VALUE - not a constant - going to an integer target that does
not hold its range compiles silently (2.6.1); two warnings, both off by
default, report it: `W1071 Implicit integer cast with potential data loss`
(`IMPLICIT_INTEGER_CAST_LOSS`) and `W1072 Implicit conversion may lose
significant digits` (`IMPLICIT_CONVERSION_LOSS`),
[C.2.72 - C.2.73](C-diagnostics.md).

**Example**

```pascal
{$WARN IMPLICIT_INTEGER_CAST_LOSS ON}
{$WARN IMPLICIT_CONVERSION_LOSS ON}
var B: Byte; Sh: ShortInt; I: Integer;
begin
  B := I;    // W1072 - from a larger host
  Sh := B;   // W1071 - a host of the same size
end.
```

**Semantics & parsing notes**

- *The rule* (dcc64 / dcc32 37.0, 2026-11-28). The source's values - a
  variable's type, a subrange's own bounds, an operator's by what it
  computes in (4.2.1: `B + B2` is 0 .. High(Integer), `Sh + Sh` all of
  Integer, `B + C` a Cardinal) - are measured against the target's: held,
  nothing; else `W1072` when the source's host (2.2.5) is LARGER than the
  target's, and `W1071` when it is not (`Sh := B`, `C := I`, `U64 := Sh`,
  `I64 := U64`, `Su := Sh` for a `0..9`, `X3 := W` for a `0..300`: W1071;
  `B := I`, `Sh := Sm`, `C := I64`, `Su := Sm`: W1072). `Sh := Su`, `I :=
  RMI`, `C := B + B2` are silent. An enumeration's value for a subrange
  of it is W1071 alike (`ES := E`, `ES := Succ(ES)`).
- *Where.* At every conversion site (2.6.5) that takes a value which is
  no constant - an assignment, a value or `const` argument, an element
  for an open array, `Result :=`, `Exit(V)`, an initialized inline
  variable, a field, a property's setter and the rest of that list - and
  at both bounds of a `for`. Not at an index, a cast, `Inc` / `Dec`,
  `SetLength`, `Copy`, nor in an intrinsic's slot judged by its class
  (`Include(S, I)`, `I in S`, `FillChar(A, I, I)`). An element of a set
  constructor IS a site, its target named 'unsigned 8-bit integer': `S :=
  [I]`, `[1..I]` and `B in [I]` are W1072, `S + [Sh]` W1071 (dcc64 37.0,
  2026-12-20). A constant never (its range is 2.6.2's); a typed
  constant is a variable. The row stands at the token after the value
  (1.3.6). The ELEMENT of a for-in over an array or a set is such a value
  for the loop variable, named by the element's type: `for B in AI` of an
  `array of Integer` is W1072 from 'Integer', `for Sh in AB` and `for Sh
  in SetB` of a `set of Byte` W1071 from 'Byte', `for U64 in AI` W1071,
  `for ES in AE` of an enumeration's array for a subrange of it W1071
  from 'TE' to 'TES'; `for I64 in AI` and `for B in ASu` of an `array of
  0..9` are silent (dcc64 / dcc32 37.0, 2026-11-30).
- *The names in the message* are 2.6.4's, quoted and never with a unit:
  a type by its own name, a builtin by its canonical one (`NativeInt` is
  'Int64' or 'Integer', `DWORD` 'Cardinal'), a subrange written in place
  by its range (`'0..9'`);
  the value of an operator, and of `Length`, `High`, `Ord`, `Abs`, `Succ`,
  `Pred`, `Trunc`, `Round`, `Sqr`, `Hi`, `Lo`, by what it computes in -
  'signed 32-bit integer', 'unsigned 32-bit integer', 'signed 64-bit
  integer', 'unsigned 64-bit integer', and for `Ord` of a character or an
  enumeration 'unsigned 16-bit integer', 'signed 8-bit integer'; `not X`
  keeps X's name. `Swap(X)` of a 2- or 4-byte X is a value of X's own
  type and named so (`B := Swap(W)` W1072 from 'Word', `B := Swap(I)`
  from 'Integer', `Sm := Swap(W)` W1071 from 'Word', `I := Swap(C)` W1071
  from 'Cardinal'); of a Byte it is a 'signed 16-bit integer', and `I :=
  Swap(I64)` says nothing (dcc64 / dcc32 37.0, 2026-11-30).
- *The value of `and` / `or` / `xor`* is of the cover type 4.2.1 gives
  (step 3) and named by it - 'signed 8-bit integer', 'unsigned 8-bit
  integer', 'signed 16-bit integer', 'unsigned 16-bit integer' beside the
  four above. Its values are the cover's, but a SmallInt or an Integer
  cover of operands that cannot be negative starts at 0, while a ShortInt
  cover keeps -128 .. 127: `B := Su and Sh` and `B := Su and Su2` of two
  `0..9` are W1071 from 'signed 8-bit integer', `B := B and 300` W1072
  from 'signed 16-bit integer' where `W := B and 300` and `C := Su or W`
  are silent, `Sm := W xor Su` W1071 from 'unsigned 16-bit integer', `I :=
  C or Sh` W1072 from 'signed 64-bit integer' beside its W1024. 3,072
  pairs of operand types under each operator into six targets, dcc64 /
  dcc32 37.0, 2026-11-30.
- *One exception:* the value of `+ - * div mod or xor` over a UInt64 and a
  signed operand (the W1073 mix of 4.2.1) reports no loss at all (`B := Sh
  + U64` is the W1073 alone).
- *No mask is read, and only integers are judged:* `B := I and $FF` is
  W1072 like `B := I + 1`; an integer going to a real and a real going to
  a narrower real (`D := I`, `S := I64`, `S := D`) report nothing (dcc64
  37.0, 2026-11-29).

### 2.6.4 How a message names a type

| | |
|---|---|
| **Introduced** | Pascal (pre-1995) |
| **Deprecated** | - |
| **Status** | ✅ Current |

A diagnostic that names a type prints a name dcc makes for it, not the
text the source wrote. `E2010 Incompatible types: '%s' and '%s'` and the
warnings of a conversion or a cast share one convention; `E2033` has its
own.

**Example**

```pascal
var
  N: NativeInt; W: WideChar; B: 1..5; St: set of Byte; S: string;
  A1, A2: ^Integer; A3: ^Byte;
begin
  S := N;      // E2010 Incompatible types: 'string' and 'Int64' (dcc64)
  N := W;      // E2010 Incompatible types: 'Int64' and 'Char'
  S := B;      // E2010 Incompatible types: 'string' and 'Integer'
  N := St;     // E2010 Incompatible types: 'Int64' and 'Set'
  A1 := A3;    // E2008 Incompatible types - both are 'Pointer'
end.
```

**Semantics & parsing notes** (dcc64 37.0, 2026-12-20 and 2026-12-21,
unless a note gives another date)

- *The name of a type in E2010.*
  - A NAMED type, a distinct `type Base` too, is printed by its own name;
    a type nested in another through its owner (`'TLo.TLi'`, `'TGO<Integer>.TGI'`),
    a type local to a routine bare (`'TLR'`), a type parameter by its
    name (`'T'`).
  - An ALIAS, and each other name of one type (2.6.1's table), is
    printed by what it denotes: `TUAl = Integer` is 'Integer', an alias
    of another unit's record that record (`'ud.TUniq'`), `NativeInt`
    'Int64' and `NativeUInt` 'UInt64' (under dcc32 'Integer' and
    'Cardinal'), `WideChar` and `UCS2Char` 'Char', `PChar` 'PWideChar',
    `UnicodeString` 'string', `LongInt` and `FixedInt` 'Integer',
    `LongWord`, `UInt32` and `UCS4Char` 'Cardinal', `Int8` 'ShortInt',
    `UTF8Char` 'AnsiChar', `TextFile` 'Text', `IUnknown` 'IInterface'.
    So `I := W` of a WideChar is `E2010 'Integer' and 'Char'`.
  - A type WRITTEN IN PLACE is printed by its kind:

    | written in place | printed |
    |---|---|
    | an integer subrange | `'Integer'` (`1..5`), or `'Int64'` when its host is 64-bit (`0..5000000000`) |
    | a character subrange; `False..True`; a subrange of an enumeration | `'Char'`; `'Boolean'`; `'Enumeration'` |
    | an enumeration, a record | `':N'`, a number (below) |
    | `set of` | `'Set'` |
    | `^T` | `'Pointer'` |
    | `procedure` / `function`; `of object` | `'Procedure'`; `'Procedure of object'` |
    | `string[N]` | `'ShortString'` |
    | `file of T`; an untyped `file` | `'Text'`; `'file'` |
    | a static array | its text, the index as a range of ordinals and `packed` dropped: `'array[0..1] of Byte'`; `array[Byte]` is `'array[0..255] of ...'`, an index of three enumeration values or of `Boolean` `array[0..2]` / `array[0..1]`, of `'a'..'c'` `array[97..99]`; two dimensions nested, `'array[0..1] of array[2..3] of Byte'` |
    | a dynamic array | its text: `'array of Integer'`, `'array of TE'` |

    An array's element written in place is printed by its own row:
    `'array[1..2] of Pointer'`, `of Set`, `of Procedure`, `of Text`, `of
    ShortString`, `of :7`, `'array of :5'`.
  - A VALUE that is no variable of a type has a name of its own: a
    `[...]` is `'Set'`, `nil` and `@X` `'Pointer'` (2.6.1), a type's name
    used as a value `'class of T'` (`I := TComponent` is `'Integer' and
    'class of System.Classes.TComponent'`), a real literal `'Double'`
    (dcc64), a string literal `'string'` or, of one character, `'Char'`,
    an integer constant `'Integer'` (`O := 3000000000` too). The
    value of a parameterless function variable is its result's (it is
    called - 6.6.1).
  - A generic instance is the name with its arguments, bare of any unit
    (`'TUG<Integer>'`, `'TUG<TList>'`, `'TArray<TUniq>'`, inside the
    generic `'TOwnG<T>'`); its other forms are 16.3.2's.
- *The unit.* A type of a unit other than the one being compiled and
  other than System is printed with its unit: `'ud.TUniq'`,
  `'System.Classes.TList'`, `'un.TOut.TIn'`, an enumeration or record
  written in place there `'ud.:3'`. The types of the module compiled - a
  program, or a unit's interface and implementation alike - and System's
  are bare (`'TObject'`, `'IInterface'`, `'TGUID'`, `'TDateTime'`,
  `'TClass'`). A System type is qualified only when a declaration in scope
  hides its name: with a `type Pointer = record ...` of one's own, System's
  is `'System.Pointer'`. Two types of one name from two units are told
  apart by it: `E2010 'ua.TFoo' and 'ub.TFoo'`. The same rule inside a
  unit as inside a program.
- ⚠️ *`E2008 Incompatible types` is E2010 with nothing to tell apart:*
  when the two printed names read alike, dcc prints E2008 and names
  neither, whatever the kinds and whether named or written in place. So
  two arrays of one shape written in place, two dynamic arrays, two sets,
  two pointers written in place (`^Integer` against `^Byte`, both
  'Pointer'), `array[Boolean] of T` against `array[0..1] of T`, a
  routine's local type against a unit-level one of the same name (an
  enumeration, a record, an array, a pointer), and one's own `type Pointer
  = record` against a `^Integer` are E2008, while two records written in
  place have two numbers and are `E2010 ':5' and ':6'`. The other E2008 is
  a short-string target's (2.6.1).
- *The number `:N`.* A record, an enumeration and a dynamic array written
  in place are counted in the order written, by their owner - a routine,
  a named type (named `:TR.:1`), else the module - and the digits are
  printed reversed (the tenth `:01`, the twelfth `:21`). Static arrays,
  sets and pointers written in place are not counted (an enumeration
  written in a `set of` is). In a program the count is exact; in a unit
  dcc's own count does not follow it (probed: `:1`, `:6`, `:2` for the
  first, third and fourth records of a unit's interface and
  implementation). dcc64 37.0, 2026-12-18.
- *`E2033 Types of actual and formal var parameters must be identical: F
  and A`* has its own convention: no quotes, the formal type first, and
  never a unit (`Integer and TUniq`, `TList and TComponent`). A nested
  type is printed through its owner (`TOut.TIn`), a routine's local type
  with its whole path - module, routine, type (`nh.Loc.TLR`, written in
  place `nh.Loc.:1`). An alias is printed by what it denotes as above
  (`Int64`, `Char`, `PWideChar`, `string`). Written in place:
  - an integer subrange by its RANGE - `1..5`, `-5..5`, `0..5000000000`,
    `0..9223372036854775807` - but one whose range is a builtin type's, or
    runs from 0 to a signed type's maximum, by the words of that type:
    `0..127` and `-128..127` `signed 8-bit integer`, `0..255` `unsigned
    8-bit integer`, `0..32767` and `-32768..32767` `signed 16-bit
    integer`, `0..65535` `unsigned 16-bit integer`, `0..2147483647` and
    `-2147483648..2147483647` `signed 32-bit integer`, `0..4294967295`
    `unsigned 32-bit integer`, the whole of Int64 `signed 64-bit integer`;
  - a subrange of an enumeration as `ea..ea of TE` - dcc prints the low
    bound's name for both bounds (`eb..ed` is `eb..eb of TE`); a character
    subrange by its ordinals and `AnsiChar` whatever its characters
    (`'a'..'z'` is `97..122 of AnsiChar`, `#$100..#$200` `256..512 of
    AnsiChar`); `False..False` `0..0 of Boolean`, `False..True` `Boolean`;
  - the other kinds as in E2010 without the quotes: `:2`, `Set`,
    `Pointer`, `Procedure`, `Procedure of object`, `ShortString`, `Text`,
    an array by its text.
- *The other messages.* The warnings of a cast and of a string conversion
  name their types exactly as E2010 does, units included: `W1048 Unsafe
  typecast of 'un.TOut.TInC' to 'Pointer'` (4.10), `W1057` / `W1058`
  `from 'string' to 'uw.TUCy'` (7.3.2), a type of the module compiled bare
  (`'TLCy'`). `W1071` / `W1072` (2.6.3) quote the names and never write a
  unit (`'Integer' to 'TUSub'`); a subrange written in place is its range
  (`'0..9'`), the value of an operator or an intrinsic the words of what
  it computes in (`'signed 32-bit integer'`), a set constructor's element
  target `'unsigned 8-bit integer'`. A message that names a SYMBOL - `E2003`,
  `W1000`, `H2164` - prints the declared name alone.

### 2.6.5 Conversion sites

| | |
|---|---|
| **Introduced** | Pascal (pre-1995) |
| **Deprecated** | - |
| **Status** | ✅ Current |

A **conversion site** is a place where a value goes to a target of a
declared type. Every rule about a value against its target is asked at
every site, with the same verdict: assignment-compatibility (`E2010` /
`E2008`, 2.6.1), a constant's range (`E1012` / `W1012`, 2.6.2), an integer
value its target may not hold (`W1071` / `W1072`, 2.6.3), a string
constant longer than a short string (`W1014`, 7.1.3), a string conversion
between code pages (`W1057` / `W1058`, 7.3.2), and a record's `Implicit`
operator applied (9.3.3; the `W1000` of a marked one, 2.5.3).

**Example**

```pascal
type TPair = record A, B: Byte; end;
function F(X: Byte = 300): Byte;      // E1012 - a default value
const P: TPair = (A: 1; B: 300);      // E1012 - a field of a record constant
var D: TArray<Byte>;
begin
  D := [1, 300];                      // E1012 - an element of [...]
  F(300);                             // E1012 - an argument
  Exit(300);                          // E1012 - a function's result
end;
```

**Semantics & parsing notes**

- *The sites* (dcc64 37.0, 2026-12-21: each one probed with `300` for a
  Byte, `'abcdef'` for a `string[2]`, an Integer variable for a Byte, a
  `string` for an AnsiString, `True` for an Integer and a deprecated
  `Implicit`):
  - *an assignment* - to a variable, a field, an array's element, `P^`, a
    field reached through `with`, a property (backed by a field or by a
    setter), an indexed property; `Result :=`, a function's own name,
    `Exit(V)`;
  - *a declaration with a value* - a typed constant, an initialized
    variable, an inline `var X: T := V` and `const Y: T = V`, a
    parameter's default value, and each element and field of an aggregate
    `(...)` constant at any depth;
  - *an argument* of a value or `const` parameter - of a routine, a
    method, a call through a procedural variable, a constructor
    (`TDT.Create(V)`), a method of a generic instance (`TList<T>.Add(V)`)
    - and an argument of an indexed property's index; of an overloaded
    routine against the parameter of the overload chosen;
  - *an element of a `[...]`* against the element type it is read for -
    an open array parameter, a dynamic array parameter, `D := [V]`, `D +
    [V]`, `Concat(D, [V])`, `for G in [V]` - and the element given to
    `Insert(V, D, 0)`;
  - *a value given to a user conversion* - `RO := V` and `RO + V` for a
    record whose `Implicit` (or operator) takes a T: V goes to T. One
    conversion only: a value that would need two user conversions in a
    row is E2010, and a
    record operator's operand of a wrong type is `E2015 Operator not
    applicable to this operand type` in E2010's place.
- *What is no site.* A position that judges its operand by the operand's
  class or kind and not against a declared type: an intrinsic's slot
  (`Include(S, 300)`, `Exclude(S, 256)`, `Include(S, I)`, `300 in S`, `I
  in S`, `FillChar(A, I, I)` - no E1012, no W1072), a cast's operand
  (4.10), a `var` / `out` argument (identity, 6.2.2), an operand of a
  built-in operator (ch.04).
- *Sites of some of the rules only:*
  - an index (8.1.1), a short string's index (7.1.3) and a `case` label
    (5.3.2) check a constant's range (2.6.2) and report no W1071 / W1072;
  - both bounds of a `for` check the range, report W1071 / W1072 and take
    an `Implicit`; the counter is judged once against its bounds (2.6.1);
  - the element of a `for-in` over an array or a set goes to the loop
    variable (2.6.1, 2.6.3);
  - an element of a set constructor is a site whose target is the byte
    range - E1012 outside `0..255` (2.6.2), W1071 / W1072 to 'unsigned
    8-bit integer' (2.6.3);
  - a condition takes an `Implicit` to Boolean (2.5.3).
- *Where the message stands:* at the token after the value, under the
  state read there (1.3.6).
