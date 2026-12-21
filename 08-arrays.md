# 08 - Arrays

Static, dynamic, and multidimensional arrays, open-array parameters (recap from
ch.06), and array constructors/operations. Dynamic arrays are managed,
reference-counted types.

Shared productions (`TypeRef`, `OrdinalType`, `ConstExpr`, `Expression`) →
[Appendix B](B-lexical-grammar.md).

## Chapter grammar umbrella

```ebnf
ArrayType   = [ "packed" ] "array" [ "[" IndexTypes "]" ] "of" TypeRef ;
IndexTypes  = IndexType { "," IndexType } ;
IndexType   = OrdinalType | SubrangeType ;       (* presence => static; absence => dynamic *)
(* `array of const` is no ArrayType: it is the open-array PARAMETER form alone
   (6.2.6); `array[1..3] of const` is `E2029 Type expected but 'CONST' found`. *)
```

---

## 8.1 Static arrays

### 8.1.1 Single-dimension static arrays

| | |
|---|---|
| **Introduced** | Pascal (pre-1995) |
| **Deprecated** | - |
| **Status** | ✅ Current |

A fixed-length array indexed by an ordinal/subrange type; the index type defines
both bounds and length.

**Grammar**

```ebnf
StaticArrayType = [ "packed" ] "array" "[" IndexTypes "]" "of" TypeRef ;
```

**Example**

```pascal
type
  TWeek = array[1..7] of string;
  TByEnum = array[TSuit] of Integer;   // indexed by an enum
```

**Semantics & parsing notes**

- ⚠️ *Index type must be ordinal* (integer subrange, char, enum, boolean). The
  bounds come from the index type's `Low`/`High` - not a separate length.
- *The declaration's own limits* (dcc64 37.0, 2026-11-29):
  - a low bound above the high one is `E2011 Low bound exceeds high bound`
    (`array[5..1] of Byte`), and so is `array[0..-1] of Byte` - there is no
    empty static array;
  - the whole array stays below 2 GB: `array[Integer] of Byte` is `E2100
    Data type too large: exceeds 2 GB` (the limit is every type's, 9.1.2);
  - `packed` may stand before `array`, static or dynamic (`packed
    array[0..3] of Byte`, `packed array of Byte`); where else it may stand
    is 9.1.2;
  - the element is a type: `array[1..3] of const` is `E2029 Type expected
    but 'CONST' found` (`of const` belongs to an open-array parameter,
    6.2.6);
  - an initializer lists exactly as many elements as the array has: `K:
    array[0..2] of Integer = (1, 2)` is `E2072 Number of elements (2)
    differs from declaration (3)`, and `(1, 2, 3)` for `array[0..1]` the
    reverse (the aggregate form is 3.2.2's). Each dimension counts on its
    own (`((1, 2), (3))` for `array[0..1, 0..1]` is `E2072 ... (1) ...
    (2)`), one value in parentheses is a list of one (`(1)` and `(1 +
    1)` for `array[0..1]` are E2072 of 1, for `array[0..0]` they
    compile), and the count is told at the closing parenthesis, after the
    elements: an element of another type (`('a', 2, 3)`, `('abc')` for an
    `array[0..2] of Char`) is `E2010` and an element outside its range
    `E1012` instead, with no E2072 for that list. A record's E2083 inside
    the list does not stop it. dcc64 37.0, 2026-12-02;
  - an array of characters is also a string in assignment and comparison:
    7.3.3.
- *An index converts to the index type as an assigned value does* - the
  one rule for everything that is indexed, a string and a pointer
  included. A value of another type is `E2010 Incompatible types` naming
  the INDEX TYPE first, then the index's own type; a constant outside the
  bounds is `E1012 Constant expression violates subrange bounds`
  (2.6.2). The index type, as the message prints it (dcc64 / dcc32 37.0,
  2026-12-20 and 2026-12-21):

  | indexed value | index type | examples |
  |---|---|---|
  | a static array, each dimension; a typed pointer to one | the dimension's declared index type | `S[1.5]` over `array[1..3]`: `'Integer' and 'Double'`; `AE[0]` over `array[TE]`: `'TE' and 'Integer'`, another enumeration `'TE' and 'TF'`; `AC[1]` over `array['a'..'c']`: `'Char' and 'Integer'`; `AB[1]` over `array[Boolean]`: `'Boolean' and 'Integer'`; `M[0, 1]` over `array[0..1, TE]`: `'TE' and 'Integer'`; `PS['a']`: `'Integer' and 'Char'`. Constants: `S[0]`, `S[4]` over `array[1..3]`, `SC['z']` over `array['a'..'c']`, `M[2, e1]` are E1012 |
  | a dynamic array; a pointer under pointer math; `PChar` / `PAnsiChar` | `NativeInt` - printed `'Int64'` by dcc64, `'Integer'` by dcc32 | `D['a']`: `'Int64' and 'Char'`; `D[e1]`, `D[True]`, `D[S]` of a string, `PI['a']`, `PC[Ch]` alike; `D[-1]` is E1012 |
  | a long string of any kind (`string`, `AnsiString`, `WideString`, `UTF8String`); a `string[N]` | `'Integer'` | 7.2.1, which owns the strings' constant checks (E2157, the range 0..N) |
  | `ShortString` itself, an `OpenString` parameter | `'Byte'` | `SS[Ch]`: `'Byte' and 'Char'`; `SS[300]` E1012 |
  | an open array parameter | an integer, printed as `'.'` | `A['a']`: `E2010 Incompatible types: '.' and 'Char'`, `A[1.5]` `'.' and 'Double'`; `A[-1]` E1012 |

  Every integer type indexes an integer-indexed value, `Int64` and
  `Cardinal` included (`S[I64]` compiles). No user conversion is tried: a
  Variant index is refused everywhere (`D[V]`: `'Int64' and 'Variant'`,
  `SA[V]`, `S[V]`: `'Integer' and 'Variant'`), and so is a record whose
  `Implicit` gives an Integer (`SA[R]`: `'Integer' and 'TR'`). Two limits
  of "as an assigned value": an `array[AnsiChar]` indexed by a `Char`
  variable is `'AnsiChar' and 'Char'` while an `array['a'..'c']` (of
  `Char`) takes an `AnsiChar` variable; and `nil` as an index (`D[nil]`,
  `SA[nil]`) is the `E2010` (`'Int64'` / `'Integer' and 'Pointer'`)
  followed by `F2084 Internal Error`.
  *A constant* there includes `Low`, `High` and `Length` of a static
  array - a variable's, a field's or a type's, the one indexed or another
  - which fold to its first dimension's bounds and count, and `SizeOf` of
  one: `A[High(A) + 1]`, `A[Low(A) - 1]`, `A[(High(A)) + 1]`, `A[1 +
  High(A)]`, `A[Length(A)]` and `A[SizeOf(A)]` over `array[0..3]`, `A[High(B)
  + 1]` with `B: array[1..3]`, `M[High(M) + 1, 0]` of a two-dimensional
  `M` are E1012; `B[Length(B)]` over `array[1..3]` is 3 and compiles. dcc64
  37.0, 2026-12-11. `SizeOf` of any variable, field or type folds the same
  way (`A[SizeOf(A)]` over `array[0..9] of Integer` is 40, E1012). A typed
  POINTER to a static array indexes the array it points to, with the same
  check: `A[4] := 1` for `A: PA`, `PA = ^array[0..3] of Byte`, is E1012 -
  under `{$POINTERMATH ON}` and `{$X-}` too. dcc64 37.0, 2026-12-17.
- Static arrays are **value types** (copied on assignment, no reference counting).
- ⚠️ *Array types are NOMINAL, not structural* (2.6.1). Two array types
  declared separately are distinct whatever their shape:
  `T1 = array[1..5] of Integer; T2 = array[1..5] of Integer;` then `V1 := V2`
  is `E2010 Incompatible types: 'T1' and 'T2'` (dcc32 37.0). They are one
  type only when one is declared as the other (`T2 = T1;`, an alias); an
  open-array parameter takes either (6.2.6).
- ⚠️ *An array type written in place is a type per DECLARATION, shared by
  the names of one list* (2.6.1): `var S1: array[0..1] of Integer;
  S2: array[0..1] of Integer;` makes `S1 := S2` `E2008 Incompatible
  types`, while `var S3, S4: array[0..1] of Integer;` makes `S3 := S4`
  compile. It holds for dynamic arrays (`A1 := A2` E2008 for two
  `array of Integer` declarations, `A3 := A4` fine for one), for the
  fields of a record (`F1: array of Integer; F2: array of Integer;` make
  `R.F1 := R.F2` `E2008`), and for a
  named type against one written in place (`T1 := S1` with `T1: TSA` is
  `E2010 'TSA' and 'array[0..1] of Integer'`).
- *A generic instance is the exception,* which makes `TArray<T>` the
  interchange type: every
  `TArray<Integer>` is one type wherever it is written (16.3.2), but it is
  still not an `array of Integer` (`A1 := G1` is `E2010 'array of
  Integer' and 'TArray<Integer>'`) nor a named `TDA = array of Integer`.
  So is every dynamic array declared in a generic type and instantiated:
  `TG<Integer>.TDyn` for `TDyn = array of T` inside `TG<T>` is
  TArray<Integer> (an overload pair of them is `E2004`), and no distinct
  copy of an instance can be declared (`type TArray<Integer>` is `E2574
  Instantiated type can not be used for TYPE'd type declaration`). What
  each converts to in a call is 6.3.6 (*Arrays*). dcc64 37.0, 2026-11-06.
- *The message* follows 2.6.4 - E2008 is the E2010 whose two printed names
  read alike: a mismatch is `E2008 Incompatible types` (no names) when
  BOTH types are written in place and dcc names them alike (`S1 := S2`, two
  `array[0..1] of Integer`; `array[Boolean]` against `array[0..1]` too,
  dcc64 37.0, 2026-12-20), and `E2010` naming both otherwise - two written
  in place of other shapes included (`array[0..1] of Integer` and
  `array[0..2] of Integer`, `array of Integer` and `array of Byte`, a static
  against a dynamic one; dcc64 37.0, 2026-12-11). An
  array type written in place is named by its shape: `array of Integer`,
  `array[0..2] of Integer` for `array[0..N-1]` with `N = 3` - the bounds
  are always the index type's ordinal values (`array[TE]` of a
  two-value enumeration is `array[0..1]`, `array[Byte]` `array[0..255]`,
  `array['a'..'c']` `array[97..99]`, `array[Boolean]` `array[0..1]`) -
  and a multidimensional one as nested arrays (`array[0..1, 2..3] of
  Integer` is `array[0..1] of array[2..3] of Integer`, the text of the
  nested declaration too; `array of array of Integer`, `array of TSA`).
- *Comparison* - the codes by operand class are 4.1.1's and 4.5's. `=` /
  `<>` between two static arrays is `E2015 Operator
  not applicable to this operand type`, even of one type - unless one of
  them is an array of a character and the two have the same SIZE in
  bytes, whatever their types and bounds: `C1 = C2` of two `array[0..3]
  of Char` types, of an `array[0..3]` and an `array[1..4] of Char`, of two
  `array[0..3] of AnsiChar` compile (7.3.3), and so do an `array[0..3] of
  Char` against an `array[0..7] of AnsiChar`, an `array[0..7] of Byte` or
  an `array[0..3] of Word`, and `<` between them; another size is E2015
  (`array[0..3] of Char` against `array[0..7] of Char` or `array[0..3] of
  AnsiChar`, `array[0..3]` against `array[0..7] of AnsiChar`), and so are
  two arrays with no character among them (`array[0..7] of Byte` against
  `array[0..3] of Word`). dcc64 / dcc32 37.0, 2026-11-30.
  Between two dynamic arrays of ONE type it compiles and compares the
  references: after `A := [1, 2]; B := [1, 2]`, `A = B` is False, and
  after `B := A` True. Of
  two types it is the assignment's error with the operands in order:
  `D1 = D2` is `E2010 'TDA' and 'TDA2'`, `A1 = G1` `E2010 'array of
  Integer' and 'TArray<Integer>'`, two written in place `E2008`.
- *A static array takes no constructor by assignment:* `T1 := [1, 2]` is
  `E2010 'TSA' and 'Set'` (a dynamic array takes it, 8.2.2) - and so are
  `T1 := []`, `C1 := ['a']` of an `array[0..3] of Char`, a field `R.F :=
  [1]`, and a static array written in place (`'array[0..1] of Integer' and
  'Set'`). dcc64 37.0, 2026-10-30 and 2026-11-20 (this bullet and the
  three before it).
- *AST:* `StaticArrayType { indexTypes[], elementType }`.

### 8.1.2 Multidimensional static arrays

| | |
|---|---|
| **Introduced** | Pascal (pre-1995) |
| **Deprecated** | - |
| **Status** | ✅ Current |

Multiple index types, or arrays of arrays (equivalent forms).

**Example**

```pascal
type
  TMatrix = array[1..3, 1..3] of Double;   // == array[1..3] of array[1..3] of Double
```

**Semantics & parsing notes**

- The brackets hold one index type at least, and each `,` is followed by
  one: `array[] of Integer` and `array[0..1, ] of Integer` are `E2029 Type
  expected but ']' found` at the `]` (with `E2100 Data type too large` on
  the same line), `array[0..1, , 0..1]` is `E2029 Type expected but ','
  found` (dcc64 37.0, 2026-12-02).
- `array[A, B] of T` is **sugar** for `array[A] of array[B] of T`: the two
  spellings are one type.
- Element access `M[i, j]` is likewise `M[i][j]`.
- ⚠️ *So a chain is indexed from its ROOT.* Over `TJag = array of array of
  TRec` or `TM = array[0..1, 0..1] of TRec`, `J[1][2]` and `M[1][1]` are
  `TRec` like `J[1, 2]`, and the value between, `J[1]` or `M[1]`, is an
  anonymous row: `J[1].X` is `E2018 Record, object or class type required`,
  and `M[A] := M[B]` over a two-dimensional array copies a row.
  Low / High / Length of an indexed value read the INNER array: `High(M[0])`
  over `M: array of array[TE] of Integer` is `TE`, `Low(G[1])` over `G:
  array[0..3] of array[TE] of Integer` `TE`, `Length(M[0])` `Integer` (the
  inner array is static). A pointer to an array at an inner level is
  dereferenced before `[` as at the root (10.1.1): `AO[1][0]` and `AO[1, 0]`
  over `AO: array[0..3] of PObjs`, `PObjs = ^TObjs`, are `TObjs`' element
  (dcc32 / dcc64 37.0, 2026-10-12).
- ⚠️ *A row is its declaration's own unnamed type* (2.6.1; which of E2008
  and E2010 a mismatch prints is 2.6.4's rule of the two names). The inner array of
  `array of array of T` or `array[A] of array[B] of T` is declared once, in
  that declaration: two rows of ONE declaration are compatible
  (`J[0] := J[1]`), a row of another declaration with the same text is not -
  `J[0] := K[0]` is `E2008 Incompatible types`, and a row against a NAMED
  array type of the same text is `E2010 Incompatible types: 'TD' and 'array
  of Integer'` either way round. "One type" above is the spelling, not the
  identity: two named two-dimensional types of one text are two types (`A
  := C` over `T2 = array[0..1, 0..2] of Integer; T2c = array[0..1, 0..2] of
  Integer` is `E2010 Incompatible types: 'T2' and 'T2c'`), and a row of the
  comma form against a row of another declaration is E2008 (dcc64 37.0,
  2026-12-16). The identity is the declaration AND the depth: the comma
  form's row against the nested form's of the same text (`A[0] := B[1]`
  over `T2b = array[0..1] of array[0..2] of Integer`), against a variable
  of an array written in place (`X := A[1]`, `A[1] := X` over `X:
  array[0..2] of Integer`), and a row of a three-dimensional type (`C[0,
  1]`, `C[0][1]`) against a row of a two-dimensional one are each E2008;
  `A[0] := A2[1]` of two variables of one type compiles (dcc64 37.0,
  2026-12-17).
- *A row against a value of no array type is E2010 naming the row by its
  text*, in the comma form as in the nested one: over `T2 = array[0..1,
  0..2] of Integer`, `I := A[0]` is `'Integer' and 'array[0..2] of
  Integer'`, `A[I] := 0` `'array[0..2] of Integer' and 'Integer'`, `S :=
  A[1]`, `P := A[1]`, `V := A[1]` and `A[1] := nil` name 'string',
  'Pointer', 'Variant' and 'Pointer' beside it, and `[1, 2, 3]` is 'Set';
  a row of a three-dimensional type names what is left (`C[1, 1] := 1`
  over `array[0..1, 0..1, 0..1] of Byte`: `'array[0..1] of Byte' and
  'Integer'`, `I := C[0]`: `'Integer' and 'array[0..1] of array[0..1] of
  Byte'`). A row of characters is a character array (7.3.3): `S :=
  CC[1]`, `PC := CC[1]` and `CC[0] := 'ab'` compile over `array[0..1,
  0..2] of Char`, while `CC[0] := Ch` and `CC[0] := S` are E2010 'array[0..2]
  of Char' and 'Char' / 'string' (dcc64 37.0, 2026-12-18).

---

## 8.2 Dynamic arrays

### 8.2.1 Dynamic array types

| | |
|---|---|
| **Introduced** | Delphi 4 |
| **Deprecated** | - |
| **Status** | ✅ Current |

An `array of T` **without** an index type: a managed, reference-counted,
heap-allocated, resizable, **0-based** array.

**Grammar**

```ebnf
DynamicArrayType = [ "packed" ] "array" "of" TypeRef ;     (* no "[" IndexTypes "]" *)
```

**Example**

```pascal
var A: array of Integer;
begin
  SetLength(A, 5);     // length set at runtime; A[0]..A[4]
  A[0] := 1;
end;
```

**Semantics & parsing notes**

- ⚠️ *Presence/absence of `[IndexTypes]` is the whole distinction* between a static
  (value, fixed, custom-based) and a dynamic (managed, runtime, 0-based) array.
- *Always 0-based:* `Low(A) = 0`, `High(A) = Length(A)-1`. Independent of
  `{$ZEROBASEDSTRINGS}` (that affects strings only).
- *Managed, and a shared reference:* lifetime is automatic. Assignment copies
  the REFERENCE: both variables then name one block, and an element write
  through either is seen through the other - there is no copy-on-write,
  unlike a string (7.3.1). After `A := [1, 2, 3]; B := A; B[0] := 99;`,
  `A[0]` is 99. `SetLength(B, N)` always leaves `B` with a block of its own
  (the same length included: after `SetLength(B, 3); B[1] := 77`, `A[1]` is
  still 2), and `Copy(A)` returns a new block. dcc64 37.0, 2026-11-29. The
  reference counting itself is 20.4.1's.
- *The empty array is `nil`:* `A := nil` compiles and leaves `Length(A)` 0,
  `A = nil` True and `Assigned(A)` False; `A := []` and `SetLength(A, 0)`
  leave `A = nil` True as well. dcc64 37.0, 2026-11-29.
- *Self-reference:* a record may hold a dynamic array of ITSELF (`TR = record
  Kids: array of TR; X: Integer; end` compiles, `SizeOf(TR)` 16 on Win64),
  while an array of itself, `TA = array of TA`, is `E2086 Type 'TA' is not
  yet completely defined` (the rule of a type inside its own declaration
  is 3.3.2's). dcc64 37.0, 2026-11-29.
- `SetLength`, `Length`, `Copy`, `High`, `Low` are the intrinsics (ch.04 §4.11).
- ⚠️ *`SetLength` zero-fills the elements it adds* and keeps the existing
  ones: `SetLength(A, 10)` on an untouched `array of Integer` reads `A[9] =
  0`, and after filling `A[0..9]`, `SetLength(A, 20)` leaves `A[0]..A[9]`
  as they were and `A[10]..A[19]` 0 (dcc32 37.0). A string's new
  characters are NOT initialized (7.3.1).
- ⚠️ *The element type may be another dynamic array, and §8.1.2's indexing sugar
  applies there too.* `array of array of T` is the jagged/2-D dynamic
  array - `SetLength(A, 2, 3)` takes one length per dimension - and both
  `A[0][1]` and the comma form `A[1, 2]` compile; the
  `M[i, j]` ≡ `M[i][j]` equivalence and the root-first indexing rule are
  8.1.2's and cover the dynamic form (`TJag`) as well. An inline `array of
  array of T` has the element type `array of T`.
- *AST:* `DynamicArrayType { elementType }`.

### 8.2.2 Dynamic array concatenation & literal init

| | |
|---|---|
| **Introduced** | Delphi XE7 |
| **Deprecated** | - |
| **Status** | ✅ Current |

`+` concatenates dynamic arrays; array values may be initialised with a
constructor literal `[…]`.

**Example**

```pascal
A := [1, 2, 3];        // dynamic array literal (XE7+)
B := A + [4, 5];       // concatenation (XE7+)
```

**Semantics & parsing notes**

- ⚠️ The `[1, 2, 3]` literal is an **array constructor** in a dynamic-array
  context, sharing syntax with set constructors (§B.9): the syntax is one,
  and the target **type** tells a set from an array.
- ⚠️ *The target type does not reach into parentheses* (dcc64 37.0,
  2026-09-26). With `A: TArray<Integer>`, `A := [X] + A` and `A := [X, X]`
  compile, but `A := ([X] + A)` and `F(([X] + A))` (a `TArray<Integer>`
  parameter) are `E2008 Incompatible types`, and `A := ([X, X])` is `E2010
  'TArray<Integer>' and 'Set'`: inside parentheses the constructor is typed
  on its own and reads as a set. A constructor after an array operand is
  typed by that operand, parenthesized or not: `A + [X]` and `(A + [X])`
  concatenate alike. An inline `if` passes no target type to its branches
  either (05 §5.4.1).
- *Each element converts to the element type as a value assigned* - an
  element of a constructor is a conversion site (2.6.5), with every
  diagnostic of one:
  `D := [1.5]` for an `array of Integer` is `E2010 Incompatible types:
  'Integer' and 'Double'`, `D := [1, 'a']` `'Integer' and 'Char'`, `S :=
  [1]` for an `array of string` `'string' and 'Integer'`, `D := [I,
  True]` `'Integer' and 'Boolean'`, `V := [nil]` for an `array of Variant`
  `'Variant' and 'Pointer'`. The same for a `[...]` passed for a dynamic
  array parameter and for an open array one (6.2.6: `P([1.5])` with `P(const
  A: array of Integer)`), and for an inner `[...]` of an array of arrays
  (`DD := [[1], ['a']]`). One row a constructor - its first element that
  does not convert - and it stands at the token after the `]` (`D := [1,
  'a',` / `2.5];` is reported on the second line). What converts in an
  assignment is taken: `[1, 2.5, I]` for an `array of Double`, `['a', #65]`
  for an `array of string`, `[1, 'a', 2.5, True]` for an `array of
  Variant`, `[nil, TC.Create]` for an `array of TObject`, `[1, 2]` for an
  array of a record with `Implicit` from Integer. dcc64 37.0, 2026-12-11.
  A constructor beside a dynamic array in `+`, either side, is typed by that
  array whatever the target: `S + [1]` and `[1] + S` over an `array of
  string` are `'string' and 'Integer'`, `D + [I] + ['x']` 'Integer' and
  'Char' (dcc64 37.0, 2026-12-18).
- *The operands of `+` and of the dynamic-array intrinsics are dynamic
  arrays of ONE type* (dcc64 37.0, 2026-11-21):
  - two dynamic array types are one only through an alias (`D
    + TIA2` with `TIA2 = TArray<Integer>`, `TBytes + TArray<Byte>` compile);
    two types are `E2010` naming both - `D + DS` over
    `TArray<string>` is `'TArray<Integer>' and 'TArray<string>'`, `TIA =
    array of Integer` against `TArray<Integer>` `'TArray<Integer>' and
    'TIA'`;
  - a static array on either side of `+` is `E2008 Incompatible types`
    (`D + S`, `S + D`, `S + S2`; also from a for-in, 5.5.2);
  - a scalar operand is E2008 - an element is not an array (`D + 1`:
    write `D + [1]`; `DS + 'a'` over `TArray<string>`, where `'a'` is a
    character; `D + nil`) - but a LONG STRING, which is rule 1 of 4.1.1:
    `DS + S` and `DS + 'ab'` are `E2010 Incompatible types: 'string' and
    'TArray<string>'`, `D + S`, `S + D` and `D = S` `'string' and
    'TArray<Integer>'` (dcc64 37.0, 2026-12-20);
  - the intrinsics alike: `Copy(S, 0, 2)` and `SetLength(S, 2)` of a
    static array are E2008, and so is a static array of no characters as
    `Insert`'s array, `Delete`'s and any of `Concat`'s (`Concat(D, S)`),
    while `Copy` of an `array[..] of Char` is a string's Copy and compiles;
  - `Concat(D, D2, [1])` and `[1] + [2]` assigned to a `TArray<Integer>`
    compile.
- *`Copy` has three forms for a dynamic array:* `Copy(A)` is the whole
  array, `Copy(A, I)` the elements from index `I` to the end, `Copy(A, I,
  N)` at most `N` from `I`; each returns a new block (8.2.1). dcc64 37.0,
  2026-11-29.
- *An inline variable inferred from a constructor* - `var X := [1, 2]` - is
  of an anonymous `array of Integer`, which is not compatible with
  `TArray<Integer>`; a constructor whose element type cannot be inferred is
  E2623 / E2624. The rule is 3.1.3's.
- *A typed constant or an initialized variable of a dynamic array type takes
  the constructor:* `const K: TArray<Integer> = [1, 2, 3]`, `K2: array of
  Integer = [1]`, `var G: TArray<Integer> = [1, 2, 3]`, and `[]` or `nil` for
  the empty one. The parenthesized aggregate of a static array (3.2.2) is
  not its form: `K: TD = (1, 2)` for `TD = array of Integer` is `E2029 ')'
  expected but ',' found`. dcc64 37.0, 2026-11-29.
- *AST:* `ArrayLiteral { elements[] }` (or shared `BracketConstructor`).
- `Insert(Item, DynArray, Index)` and `Delete(DynArray, Index, Count)` are
  intrinsics that change a **dynamic array** in place, taking the array
  variable by `var` like `SetLength`: `Insert` puts a value (or an
  open-array/slice of values) at `Index`, shifting later
  elements up and growing the array; `Delete` removes `Count` elements
  starting at `Index`, shifting later elements down. `Insert(99, A, 2)` on
  `[1,2,3,4,5]`
  yields `[1,2,99,3,4,5]`; `Delete(A, 0, 2)` on that result yields `[99,3,4,5]`,
  `Length(A) = 4` (dcc32 37.0). `Insert`'s item, when it is no array,
  converts to the element type as a value assigned does: `Insert(B, D, 0)`
  of a Byte, `Insert(I, DD, 0)` into an `array of Double`, `Insert(Ch, S,
  0)` and `Insert('ab', S, 0)` into an `array of string`, `Insert(nil, DO,
  0)` compile; one that does not is `E2010 '<item>' and '<array type>'` -
  `Insert('a', D, 0)` for `TD = array of Integer` is 'Char' and 'TD',
  `Insert(1.5, D, 0)` 'Double' and 'TD', `Insert(Str, D, 0)` 'string' and
  'TD'; a static array item is named by its shape (`'array[0..1] of
  Integer' and 'TD'`), a `[...]` of other elements 'Literal list' and 'TD',
  a constant out of range E1012 (`Insert(300, DB, 0)`). dcc64 37.0,
  2026-12-18.

---

### 8.2.3 The dynamic-array pseudo-constructor `T.Create(...)`

| | |
|---|---|
| **Introduced** | Delphi 2009 |
| **Deprecated** | - |
| **Status** | ✅ Current |

A **dynamic array type** may be written with a `Create` pseudo-constructor that
builds a value from its arguments. It is spelled like a class constructor, but
no `Create` is declared anywhere - the compiler makes it up for the type.

**Example**

```pascal
type
  TMyArr = array of Byte;
var
  A: TMyArr;
begin
  A := TMyArr.Create($20, $20);       // two elements
  A := TMyArr.Create();               // legal, and empty
  A := TArray<Integer>.Create(1, 2);  // an instantiated generic, likewise
```

**Semantics & parsing notes**

- The qualifier must be the **TYPE**. `A.Create(1, 2)` through a *variable* of
  that type is `E2018 Record, object or class type required` (dcc64 and
  dcc32 37.0, 2026-12-02, System.SysUtils used or not; not E2671) - the
  same error a **static** array gets:
  `TStat = array[0..1] of Byte; TStat.Create(1, 2)` is rejected.
- `Create` is no member: the form belongs to the type itself, and its
  result type is the array type, as a constructor's is its class.
- Any OTHER name after the type is `E2412 CREATE expected` - `TD.Foo`,
  `TD.Bar(1)`, `TArray<Integer>.Foo` - not E2003 or E2018: after a dynamic
  array TYPE the compiler expects the pseudo-constructor. A record helper
  for the type comes first: its `class function Make` makes `TD.Make`
  compile, and a name the helper does not declare is still E2412 (dcc64
  37.0, 2026-12-11).
- The parentheses are part of the form: a paren-less `A := TBytes.Create;` is
  `E2029 '(' expected but ';' found` (dcc64 37.0, 2026-10-12), so the
  type belongs to the CALL - `var B := TBytes.Create($EF, $BB)` is a TBytes,
  `TMyArr.Create(R)[0].Fld` reaches the element.
- An alias of a dynamic array type has the form too: `TBytes` is
  `TArray<Byte>` is `array of T` (`TBytes.Create($EF, $BB, $BF)`,
  `TArray<TGUID>.Create(...)`).
- Each argument is converted to the ELEMENT type as by an assignment
  (5.2.1): `TD.Create(1, 'a')` over `TD = array of Integer` is `E2010
  Incompatible types: 'Integer' and 'Char'` at the `'a'`, `TDD.Create(D)`
  over `TDD = array of array of Integer` and `D: TD` is `E2010 Incompatible
  types: 'array of Integer' and 'TD'` (the element is the declaration's
  unnamed row, 8.1.2). dcc64 37.0, 2026-12-16.

---

## 8.3 Open array parameters (recap)

### 8.3.1 Open arrays & `array of const`

| | |
|---|---|
| **Introduced** | Delphi 1 |
| **Deprecated** | - |
| **Status** | ✅ Current |

`array of T` / `array of const` as a **parameter type** - see
[ch.06 §6.2.6](06-routines.md#626-open-array--array-of-const-parameters).

**Semantics & parsing notes**

- ⚠️ An `array of T` *parameter* is an **open array**, not
  a dynamic-array-typed parameter - different ABI. The open-array constructor
  `[a, b, c]` at the call site is an open-array value, not a set/dynamic array.
- An array type is not written in place as a function result or as a
  static-array parameter - those positions take a type's NAME (6.2.6):
  `function F: array of Integer` is `E2029
  Identifier expected but 'ARRAY' found`, and `procedure P(A: array[0..1] of
  Integer)` `E2029 'OF' expected but '[' found` - name the type first (dcc64
  37.0, 2026-11-29).
- `Slice(A, Count)` builds an open-array value covering the **first `Count`
  elements** of a static array or an open-array parameter `A`, for passing a
  partial array where an open-array parameter is expected - without copying and
  without a `[…]` constructor at the call site: given `S: array[0..9] of
  Integer` and
  `procedure P(const Arr: array of Integer)`, `P(Slice(S, 3))` compiles and `Arr`
  inside `P` has `Length(Arr) = 3` covering `S[0]..S[2]` (dcc32 37.0). ⚠️ NOT
  of a dynamic
  array: `P(Slice(D, 3))` with `D: TArray<Integer>` is `E2016 Array type
  required` (dcc64 37.0, 2026-10-30), and so is every other first argument that
  is no array - a string, a `ShortString`, a number, a pointer, a record
  (`Slice(I, 2)`, `Slice(S, 2)`, `Slice(P, 2)`); a static array of characters
  is an array here. One argument is `E2035 Not enough actual parameters`
  (`Slice(SA)`), three the parser's `E2029 ')' expected but ',' found`
  (dcc64 37.0, 2026-12-16). The count converts to the platform's integer -
  `Int64` on Win64, `Integer` on Win32 - as a value assigned does:
  `Slice(SA, 'a')` is `E2010 Incompatible types: 'Int64' and 'Char'` under
  dcc64 and `'Integer' and 'Char'` under dcc32, `Slice(SA, 1.5)` 'Int64' and
  'Double', `Slice(SA, Str)` 'Int64' and 'string' (dcc 37.0, 2026-12-18).
  Where `Slice` may stand at all is 4.11's rule
  (`E2193`); `Slice` is an intrinsic, not a declared symbol.
- What else an open-array parameter accepts - a single variable as a
  one-element array, constants (`E2192`), the rules inside the callee - is
  6.2.6.
