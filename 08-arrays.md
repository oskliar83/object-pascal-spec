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
    reverse (the aggregate form is 3.2.2's);
  - an array of characters is also a string in assignment and comparison:
    7.3.3.
- *An index expression is checked against the index type* (dcc64 37.0): a
  constant outside the bounds is an ERROR, `E1012 Constant expression
  violates subrange bounds` (`S[0]`, `S[4]` over `array[1..3]`,
  `SC['z']` over `array['a'..'c']`); another enumeration or an integer for
  an enumeration index is `E2010 Incompatible types: 'TE' and 'TF'` / `'TE'
  and 'Integer'`; a real is `E2010` (`'Integer' and 'Double'`). Any integer
  type indexes an integer-indexed array (`S[I64]` compiles). A DYNAMIC
  array's index type is `NativeInt`: a Char index is `E2010 'Int64' and
  'Char'` on dcc64, `'Integer' and 'Char'` on dcc32, and a negative constant
  (`D[-1]`) is `E1012` too. dcc64 / dcc32 37.0, 2026-10-30.
- Static arrays are **value types** (copied on assignment, no reference counting).
- ⚠️ *Array compatibility is NOMINAL, not structural.* Two independently-declared
  array types with identical shape and element type are still two distinct,
  mutually incompatible types - direct assignment between them is rejected:
  `T1 = array[1..5] of Integer; T2 = array[1..5] of Integer;` then `V1 := V2`
  (both static, no cast, no `type ... = type ...` equivalence declaration) is
  `E2010 Incompatible types: 'T1' and 'T2'` (dcc-verified, dcc32 37.0). A
  resolver must key array-type identity by the declared type symbol, never by
  a structural shape comparison (index bounds + element type) - two shapes that
  print identically are still not the same type unless one is declared as the
  other (`T2 = T1;`, a true alias) or the check is a subtype-in-context case
  like an open-array parameter.
  - ⚠️ *An ANONYMOUS array type is created per declaration, and the names of
    one declaration share it* (dcc64 37.0): `var S1: array[0..1] of Integer;
    S2: array[0..1] of Integer;` makes `S1 := S2` `E2008 Incompatible
    types`, while `var S3, S4: array[0..1] of Integer;` makes `S3 := S4`
    compile. The same holds for dynamic arrays (`A1 := A2` E2008 for two
    `array of Integer` declarations, `A3 := A4` fine for one) and for a
    named type against an anonymous one (`T1 := S1` with `T1: TSA` is `E2010
    'TSA' and 'array[0..1] of Integer'`). A generic instance is the
    exception that makes `TArray<T>` the interchange type: every
    `TArray<Integer>` is one type wherever it is written (16.3.1), but it is
    still not an `array of Integer` (`A1 := G1` is `E2010 'array of
    Integer' and 'TArray<Integer>'`) nor a named `TDA = array of Integer`.
    So is every dynamic array declared in a generic type and instantiated:
    `TG<Integer>.TDyn` for `TDyn = array of T` inside `TG<T>` is
    TArray<Integer> (an overload pair of them is `E2004`), and no distinct
    copy of an instance can be declared (`type TArray<Integer>` is `E2574
    Instantiated type can not be used for TYPE'd type declaration`). What
    each converts to in a call is 6.3.1 (*Arrays*). dcc64 37.0, 2026-11-06.
  - *Comparison:* `=` / `<>` between two static arrays is `E2015 Operator
    not applicable to this operand type`, even of one type - unless both
    are arrays of a character, which compare as strings whatever their
    types and bounds (`C1 = C2` of two `array[0..3] of Char` types, of two
    `array[1..3] of Char`, of two `array[0..3] of AnsiChar` compile);
    between two dynamic arrays of ONE type it compiles (it compares the references), of
    two types it is the assignment's error with the operands in order:
    `D1 = D2` is `E2010 'TDA' and 'TDA2'`, `A1 = G1` `E2010 'array of
    Integer' and 'TArray<Integer>'`, two anonymous ones `E2008`. At run
    time `A := [1, 2]; B := [1, 2]` gives `A = B` False, and after `B := A`
    True.
  - *The message:* dcc reports `E2008 Incompatible types` (no names) when
    BOTH types are anonymous, and `E2010` naming both otherwise. An
    anonymous array is named by its shape: `array of Integer`,
    `array[0..2] of Integer` for `array[0..N-1]` with `N = 3` - the bounds
    are always the index type's ordinal values (`array[TE]` of a
    two-value enumeration is `array[0..1]`, `array[Byte]` `array[0..255]`,
    `array['a'..'c']` `array[97..99]`, `array[Boolean]` `array[0..1]`) -
    and a multidimensional one as nested arrays (`array[0..1, 2..3] of
    Integer` is `array[0..1] of array[2..3] of Integer`, the text of the
    nested declaration too; `array of array of Integer`, `array of TSA`).
    The fields of a record follow the variables' rule: `F1: array of
    Integer; F2: array of Integer;` make `R.F1 := R.F2` `E2008`.
  - A static array takes no constructor by assignment: `T1 := [1, 2]` is
    `E2010 'TSA' and 'Set'` (a dynamic array takes it, 8.2.2) - and so are
    `T1 := []`, `C1 := ['a']` of an `array[0..3] of Char`, a field `R.F :=
    [1]`, and an anonymous static array (`'array[0..1] of Integer' and
    'Set'`).
  - dcc64 37.0, 2026-10-30 and 2026-11-20.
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

- `array[A, B] of T` is **sugar** for `array[A] of array[B] of T`; the parser may
  normalise to nested single-dimension nodes or keep the index list.
- Element access `M[i, j]` likewise normalises to `M[i][j]`.
- ⚠️ *So a chain is indexed from its ROOT.* Over `TJag = array of array of
  TRec` or `TM = array[0..1, 0..1] of TRec`, `J[1][2]` and `M[1][1]` are
  `TRec` like `J[1, 2]`, and the value between, `J[1]` or `M[1]`, is an
  anonymous row: `J[1].X` is `E2018 Record, object or class type required`,
  and `FStdDash[A] := FStdDash[B]` over a two-dimensional array copies a row.
  Low / High / Length of an indexed value read the INNER array: `High(M[0])`
  over `M: array of array[TE] of Integer` is `TE`, `Low(G[1])` over `G:
  array[0..3] of array[TE] of Integer` `TE`, `Length(M[0])` `Integer` (the
  inner array is static). A pointer to an array at an inner level is
  dereferenced before `[` as at the root (4.8): `AO[1][0]` and `AO[1, 0]`
  over `AO: array[0..3] of PObjs`, `PObjs = ^TObjs`, are `TObjs`' element
  (dcc32 / dcc64 37.0, 2026-10-12).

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
  The parser branches on it.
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
  yet completely defined`. dcc64 37.0, 2026-11-29.
- `SetLength`, `Length`, `Copy`, `High`, `Low` are the intrinsics (ch.04 §4.11).
- ⚠️ *`SetLength` zero-fills newly-added elements.* Growing a dynamic array with
  `SetLength` initialises every **new** slot to zero/nil/empty - never garbage -
  while every **pre-existing** slot keeps its old value untouched. Confirmed
  both halves (dcc-verified, dcc32 37.0): `SetLength(A, 10)` on a never-touched
  `array of Integer` reads `A[9] = 0`; populating `A[0..9]` then
  `SetLength(A, 20)` leaves `A[0]..A[9]` at their old values while `A[10]..A[19]`
  read `0`. A semantic/codegen layer can rely on this - it is a real guarantee,
  not an implementation accident - but note it does **not** carry over to
  `string` (ch.07 §7.3.1): growing a string's length is NOT zero-filled.
- ⚠️ *The element type may be another dynamic array, and §8.1.2's indexing sugar
  applies there too.* `array of array of T` is the idiomatic jagged/2-D dynamic
  array - `SetLength(A, 2, 3)` takes one length per dimension - and both
  `A[0][1]` and the comma form `A[1, 2]` compile (dcc-verified); the
  `M[i, j]` ≡ `M[i][j]` normalisation and the root-first indexing rule are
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
  context, sharing syntax with set constructors (§B.9). The target **type**
  disambiguates set vs. array - the type-checker decides; the parser keeps a
  generic "bracket constructor" node.
- ⚠️ *The target type does not reach into parentheses* (dcc64 37.0,
  2026-09-26). With `A: TArray<Integer>`, `A := [X] + A` and `A := [X, X]`
  compile, but `A := ([X] + A)` and `F(([X] + A))` (a `TArray<Integer>`
  parameter) are `E2008 Incompatible types`, and `A := ([X, X])` is `E2010
  'TArray<Integer>' and 'Set'`: inside parentheses the constructor is typed
  on its own and reads as a set. A constructor after an array operand is
  typed by that operand, parenthesized or not: `A + [X]` and `(A + [X])`
  concatenate alike. An inline `if` passes no target type to its branches
  either (05 §5.4.1).
- *Operands of `+` and the dynamic-array intrinsics must be dynamic arrays of
  one element type* (dcc64 37.0): `D + S` with a static `S` is `E2008
  Incompatible types` (also from a for-in, 5.5.2), `D + DS` over
  `TArray<string>` `E2010 'TArray<Integer>' and 'TArray<string>'`, `D + 1`
  `E2008` (an element is not an array - write `D + [1]`); `Copy(S, 0, 2)`
  and `SetLength(S, 2)` of a static array are `E2008`. `Concat(D, D2, [1])`
  and `[1] + [2]` assigned to a `TArray<Integer>` compile. The rest of the
  rule: a static array on either side of `+` is E2008 (`S +
  D`, `S + S2`); two dynamic array types are one only through an alias (`D
  + TIA2` with `TIA2 = TArray<Integer>`, `TBytes + TArray<Byte>` compile;
  `TIA = array of Integer` against `TArray<Integer>` is `E2010
  'TArray<Integer>' and 'TIA'`); a scalar operand is E2008 whatever its type
  (`DS + 'a'` over `TArray<string>`, `D + nil`); a static array of no
  characters is E2008 as `Insert`'s array, `Delete`'s and any of `Concat`'s
  (`Concat(D, S)`), while `Copy` of an `array[..] of Char` is a string's
  Copy and compiles. dcc64 37.0, 2026-10-30 and 2026-11-21.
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
  intrinsics that mutate a **dynamic array** in place - inserting a value (or,
  for `Insert`, an open-array/slice of values) at `Index`, shifting later
  elements up, growing the array by one; and removing `Count` elements starting
  at `Index`, shifting later elements down, shrinking the array - analogous to
  their `string`/`TList` namesakes but operating directly on the array variable
  (taken by `var`, like `SetLength`). Confirmed on a `TArray<Integer>`-style
  dynamic array (dcc-verified, dcc32 37.0): `Insert(99, A, 2)` on `[1,2,3,4,5]`
  yields `[1,2,99,3,4,5]`; `Delete(A, 0, 2)` on that result yields `[99,3,4,5]`,
  `Length(A) = 4`.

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

The RTL leans on it: `TBytes.Create($EF, $BB, $BF)` (System.SysUtils),
`TCharArray.Create('*', '?')` (System.IOUtils), `TArray<TGUID>.Create(...)`
(System.Win.Sensors).

**Semantics & parsing notes**

- The qualifier must be the **TYPE**. `A.Create(1, 2)` through a *variable* of
  that type is `E2671 Record, object, class type, or type helper required`
  (dcc32 37.0) - the same error a **static** array gets:
  `TStat = array[0..1] of Byte; TStat.Create(1, 2)` is rejected.
- There is no member to resolve, so a name resolver must special-case the form
  rather than look `Create` up: the result type is the array type itself,
  exactly as a real constructor yields its class.
- The parentheses are part of the form: a paren-less `A := TBytes.Create;` is
  `E2029 '(' expected but ';' found` (dcc64 37.0, 2026-10-12), so the
  type belongs to the CALL - `var B := TBytes.Create($EF, $BB)` is a TBytes,
  `TMyArr.Create(R)[0].Fld` reaches the element.
- Aliases hide it - `TBytes` is `TArray<Byte>` is `array of T` - so "is this a
  dynamic array" has to follow the alias chain, not read one node.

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

- ⚠️ Repeat of the key trap: an `array of T` *parameter* is an **open array**, not
  a dynamic-array-typed parameter - different ABI. The open-array constructor
  `[a, b, c]` at the call site is an open-array value, not a set/dynamic array.
- An array type is not written in place as a function result or as a
  static-array parameter: `function F: array of Integer` is `E2029
  Identifier expected but 'ARRAY' found`, and `procedure P(A: array[0..1] of
  Integer)` `E2029 'OF' expected but '[' found` - name the type first (dcc64
  37.0, 2026-11-29).
- `Slice(A, Count)` builds an open-array value covering the **first `Count`
  elements** of a static array or an open-array parameter `A`, for passing a
  partial array where an open-array parameter is expected - without copying and
  without needing a `[…]` constructor at the call site. Confirmed (dcc-verified,
  dcc32 37.0): given `S: array[0..9] of Integer` and a routine
  `procedure P(const Arr: array of Integer)`, `P(Slice(S, 3))` compiles and `Arr`
  inside `P` has `Length(Arr) = 3` covering `S[0]..S[2]`. ⚠️ NOT of a dynamic
  array: `P(Slice(D, 3))` with `D: TArray<Integer>` is `E2016 Array type
  required` (dcc64 37.0, 2026-10-30). Where `Slice` may stand at all is 4.11's rule
  (`E2193`); `Slice` is an intrinsic, not a declared symbol.
- What else an open-array parameter accepts - a single variable as a
  one-element array, constants (`E2192`), the rules inside the callee - is
  6.2.6.
