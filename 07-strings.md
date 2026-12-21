# 07 - Strings & Characters

The string type family, their memory/lifetime model (managed, copy-on-write),
indexing rules (a version-sensitive trap), and string literals (defined in
[§B.6](B-lexical-grammar.md#b6-character--string-literals)).

## Chapter grammar umbrella

```ebnf
StringType         = "string" [ "[" ConstExpr "]" ] ;      (* string / short string, 7.1.1, 7.1.3 *)
CodePageStringType = "type" TypeName "(" ConstExpr ")" ;   (* TypeName is System's AnsiString, 7.1.2 *)
```

`string` is the one reserved word of the family. Every other string and
character-pointer type - `AnsiString`, `WideString`, `UnicodeString`,
`RawByteString`, `UTF8String`, `ShortString`, `PChar`, `PAnsiChar`,
`PWideChar` - is a predefined identifier of System
([B.4.3](B-lexical-grammar.md#b43-predefined-compiler-known-identifiers---the-third-category)),
an ordinary `TypeName` in the grammar: a declaration in scope hides it (`type
AnsiString = Integer; PChar = Byte;` compile, and a variable of that
`AnsiString` is 4 bytes), while `type string = Integer;` is `E2029 Identifier
expected but 'STRING' found` (dcc64 37.0, 2026-11-29).

---

## 7.1 String types

### 7.1.1 `string` / `UnicodeString`

| | |
|---|---|
| **Introduced** | `string` Pascal; **`string` = `UnicodeString` (UTF-16) since Delphi 2009** |
| **Deprecated** | - |
| **Status** | ✅ Current |

The default string type. Since 2009 it is `UnicodeString`: a managed, reference-
counted, copy-on-write sequence of `WideChar` (UTF-16 code units).

**Example**

```pascal
var S: string;          // UnicodeString
S := 'Привет';
```

**Semantics & parsing notes**

- ⚠️ *Version-sensitive aliasing:* before 2009 `string = AnsiString`; from 2009
  `string = UnicodeString` - as `Char` is `WideChar` since then (ch.02).
- *Managed type:* automatic lifetime; no manual free. Affects codegen
  (init/finalize), not parsing.
- `{$H-}` / `{$LONGSTRINGS OFF}` does not make `string` a short string: it
  stays `UnicodeString` (`SizeOf` 8 on Win64 - dcc64 37.0, 2026-11-29; the
  directive's row is in 1.3.1). A short string is written `string[N]` or
  `ShortString` (7.1.3).
- The string intrinsics - `Length`, `SetLength`, `Copy`, `Delete`, `Insert`,
  `Concat`, `SetString`, `Str`, `Val` - are listed in B.4.3 and typed in
  4.11.4.

### 7.1.2 `AnsiString` (with code page)

| | |
|---|---|
| **Introduced** | Delphi 2; **code-page parameter** Delphi 2009 |
| **Deprecated** | - |
| **Status** | ✅ Current |

A managed 1-byte-per-element string carrying a code page.

**Grammar**

```ebnf
CodePageStringType = "type" TypeName "(" ConstExpr ")" ;  (* only as a TypeDecl's right side *)
```

`AnsiString` itself is a predefined identifier, a `TypeName`. The `TypeName`
of the code-page form must resolve to System's `AnsiString`.

**Semantics & parsing notes**

- ⚠️ The code-page clause exists only in a NEW distinct type: `type T = type
  AnsiString(1251);` (and `type AnsiString(CP_UTF8 + 0)`, any constant
  expression), which is how System declares `UTF8String` and
  `RawByteString`. Everywhere else `AnsiString(` is a cast, and as a type it
  is an error: every type position reads the NAME `AnsiString` and then
  refuses the `(` with the message of what that position expects next
  (the positions that take a type name alone are 6.2.6's). `type T =
  AnsiString(1251);`, a field `F: AnsiString(1251)`, `var V:
  AnsiString(1251);`, a `threadvar`, a function's and a procedural type's
  result, a pointer's target (`^AnsiString(1252)`) and an array's element
  are `E2029 ';' expected but '(' found`; a parameter `const S:
  AnsiString(1251)`, an open array one too (`array of AnsiString(1251)`),
  `E2029 ';', ')' or '=' expected but '(' found`; a typed constant's type
  `E2029 '=' expected but '(' found`; a property's `E2128 INDEX, READ or
  WRITE clause expected, but '(' found`; a generic argument
  (`TArray<AnsiString(1251)>`) `E2029 ',' or '>' expected but '(' found`;
  and `var V: type AnsiString(1251);` is `E2029 Type expected but 'TYPE'
  found` (dcc64 37.0, 2026-12-02; the `threadvar`, the open array and the
  generic argument 2026-12-21). An INLINE `var V: AnsiString(1251);` in a
  body is read as the cast it looks like - `E2089 Invalid typecast`,
  followed by `F2084 Internal Error` (dcc64 / dcc32 37.0, 2026-12-21). A variable
  takes the code page through the named type (`StringCodePage(V)` is
  1251). dcc64 37.0, 2026-10-31.
- The code page is a Word: `type AnsiString(0)` and `type
  AnsiString(65535)` compile, `type AnsiString(-1)` and `type
  AnsiString(65536)` are `E1012 Constant expression violates subrange
  bounds` (dcc64 37.0, 2026-12-02). The declaration
  takes no hint directive: `T = type AnsiString(1251) deprecated;` is `E2029
  ';' expected but identifier 'deprecated' found` (dcc64 37.0, 2026-11-29).
- The name after `type` is looked up like any type name and must be System's
  `AnsiString`: `type System.AnsiString(1251)` and, with `TMy =
  System.AnsiString`, `type TMy(1252)` compile and carry their code page;
  any other type - `type Integer(5)`, `type UTF8String(1251)`, `type
  RawByteString(1251)`, and `type AnsiString(1251)` below a `type AnsiString
  = Integer` that hides System's - is `E2029 ';' expected but '(' found`
  (dcc64 37.0, 2026-11-29).
- `RawByteString` (7.1.5) is the code-page-agnostic variant.

### 7.1.3 `ShortString` / `string[N]`

| | |
|---|---|
| **Introduced** | Turbo Pascal / D1 |
| **Deprecated** | - (legacy) |
| **Status** | ⚠️ Legacy |

A fixed-capacity, length-prefixed 1-byte string of max length `N` (≤ 255).

**Example**

```pascal
type TName = string[20];   // ShortString of capacity 20
```

**Semantics & parsing notes**

- ⚠️ `string[N]` is a **distinct type form** - the `[N]` here is a *capacity*, not
  indexing. Not managed (value type, fixed size).
- *Where `string[N]` may be written:* as a declared type (`TS = string[10]`),
  as the type of a variable, a field or a typed constant, as an array's or a
  file's element type and as a generic argument in a type position
  (`TG<string[10]>`, `TArray<string[10]>`), a `threadvar`'s type too
  (dcc64 37.0, 2026-12-21). Nowhere else - the positions that take a type
  NAME alone (6.2.6) refuse the `[`, each with its own message, so name
  the type first: a parameter
  (`procedure P(S: string[10])`, a procedural type's and an open array's
  `array of string[10]` too) is `E2029 ';', ')'
  or '=' expected but '[' found`, a function result and a pointer's target
  (`^string[10]`, 10.1.1) `E2029 ';' expected but '[' found`, as is a
  distinct `type string[5]`; a property's type is `E2128 INDEX, READ or
  WRITE clause expected, but '[' found`, an inline `var L: string[5]`
  `E2016 Array type required`, and a cast `string[10](S)` `E2029 '('
  expected but '[' found` (dcc64 37.0, 2026-11-29 and 2026-12-15).
- `string` *without* `[N]` is the managed type (7.1.1). The presence of `[N]`
  changes the type entirely.
- Written inline - `Name: string[30]` in a packed record, a local variable
  `L: string[10]` - it is a `ShortString` like a named `TS =
  string[N]`: `F(L)` takes `F(const S: ShortString)` beside `F(I: Integer)`,
  and `L[1]` is an `AnsiChar` (dcc32 / dcc64 37.0, 2026-10-12).
- *The capacity is a constant expression:* `string[V]` of a variable and
  `string[TC]` of a typed constant are `E2026 Constant expression
  expected` (dcc64 37.0, 2026-12-15).
- *Capacity and the length byte* (dcc64 37.0): `string[256]` is `E2056
  String literals may have at most 255 elements`; `string[0]` is accepted
  (`SizeOf` 1, `High` 0). Element 0 is the length byte, an `AnsiChar`, read
  and written by index: after `S5 := 'abc'`, `Ord(S5[0]) = 3`, and `S5[0] :=
  #2` shortens it to `'ab'`. Hence `Low(S5) = 0` (a long string's `Low` is
  1), `High(S5) = 5` - the capacity, not the length - `SizeOf(S5) = 6`,
  `High(ShortString) = 255`. dcc64 37.0, 2026-10-30.
- *A constant longer than the capacity is truncated, with `W1014 String
  constant truncated to fit STRING[5]`,* at every conversion site (2.6.5) where a constant is converted
  to a `string[N]`: an assignment, a value or `const` argument, a default parameter
  value, `Result :=` and `Exit('...')`, a typed constant, an initialized
  variable, an element of a constant array and a field of a constant
  record. The constant is any constant expression - a literal, a true
  constant (`S := K5`), a folded `+` (`K3 + 'x'`, `'ab' + 'cd'`), escapes
  (`#65#66#67#68`) - and N the capacity of the target as declared (a
  variable's own `string[2]` written in place: `STRING[2]`; a record
  field's or an array element's too - `R1: TR = (S: 'abcdefgh')` for a
  field `S: string[5]`, a field of a variant part, of a nested record or
  of an `object`, `('a', 'abc')` for an `array[0..1] of string[2]`,
  `G[0] := 'abcd'`, `R.S := 'abcdefgh'`; dcc64 and dcc32 37.0,
  2026-11-30). Silent: a
  constant that fits, a cast `TS3('abcdef')`, `S + 'abcdef'` (no constant),
  a comparison. dcc64 and dcc32 37.0, 2026-11-28.

### 7.1.4 `WideString`

| | |
|---|---|
| **Introduced** | Delphi 3 |
| **Deprecated** | - (use `UnicodeString`) |
| **Status** | ⚠️ Legacy |

A COM `BSTR`-compatible UTF-16 string; **not** reference-counted/copy-on-write
(OLE-allocated). Use mainly for COM interop.

**Semantics & parsing notes**

- An element is a `Char`: `F(W[1])` takes `F(C: WideChar)` beside `F(C:
  AnsiChar)`. Indexing is 1-based and follows `{$ZEROBASEDSTRINGS}` like a
  `string`'s (7.2.1).
- It converts to and from `string` silently (7.3.2).
- dcc64 37.0, 2026-11-29.

### 7.1.5 `RawByteString`, `UTF8String`

| | |
|---|---|
| **Introduced** | Delphi 2009 |
| **Deprecated** | - |
| **Status** | ✅ Current |

`UTF8String` is an `AnsiString` with code page CP_UTF8; `RawByteString` is a
code-page-agnostic `AnsiString` used for byte-preserving parameter passing.

**Semantics & parsing notes**

- Both are DISTINCT types, declared by System in the code-page form of 7.1.2
  (`type AnsiString(65001)` and `type AnsiString($FFFF)`), not aliases of
  `AnsiString`: overloads on `AnsiString`, `UTF8String` and `RawByteString`
  coexist and each value takes its own (6.3.6 ranks the rest). dcc64 37.0,
  2026-11-29.
- An element is an `AnsiChar` (7.2.1); the conversions between them, and
  their warnings, are 7.3.2's.

### 7.1.6 `PChar` and pointer-to-char types

| | |
|---|---|
| **Introduced** | D1; `PChar = PWideChar` since 2009 |
| **Deprecated** | - |
| **Status** | ✅ Current |

Null-terminated string pointers for C/OS interop: `PChar` (= `PWideChar` since
2009), `PAnsiChar`, `PWideChar`.

**Semantics & parsing notes**

- A `PChar` converts to `string` implicitly; a `string` goes to `PChar` only
  by a cast (`PChar(S)`; 7.3.2). The character pointers have pointer
  arithmetic and indexing with no directive (10.1.4).
- The three are compiler-provided (no declaration in `System.pas`) and point at
  their character: `P^`, `P[I]` and `(P + 1)^` of a `PChar` or `PWideChar` are
  `Char`, of a `PAnsiChar` `AnsiChar`.
  `P + 1` and `1 + P` keep the pointer type (`F(P + 1)` takes `F(X: PChar)`
  beside `F(X: Pointer)`), and an element of an `array of PChar` indexes on:
  `AP[0][1]` is a `Char` (dcc32 / dcc64 37.0, 2026-10-12).

### 7.1.7 `UCS4Char` / `UCS4String`

| | |
|---|---|
| **Introduced** | Delphi (System unit, long-standing) |
| **Deprecated** | - |
| **Status** | ✅ Current |

Full 32-bit Unicode-codepoint types, for representing characters outside the
UTF-16 basic-multilingual-plane range as a single value instead of a surrogate
pair.

**Example**

```pascal
var
  C: UCS4Char;
  S: UCS4String;
begin
  C := UCS4Char($1F600);                      // one full codepoint (an emoji)
  S := UnicodeStringToUCS4String('Hello');    // string -> UCS4String
end;
```

**Semantics & parsing notes**

- Both are declared in `System` (no extra `uses` needed): `UCS4Char = Cardinal;`
  and `UCS4String = array of UCS4Char` - an ordinary **type alias** and an
  ordinary **dynamic array** type, not new reserved words or a distinct string
  form. `UnicodeStringToUCS4String('Hello')` returns a 6-element
  `UCS4String` - 5 codepoints plus a trailing `0` terminator - with
  `Cardinal(S[0]) = 72` (`'H'`), `Cardinal(S[1]) = 101` (`'e'`) (dcc32
  37.0).
- The conversion routines are System's too: `UnicodeStringToUCS4String`,
  `UCS4StringToUnicodeString`, `WideStringToUCS4String`,
  `UCS4StringToWideString`, `WideCharToUCS4String`, `PUCS4Chars`.
- Because `UCS4String` is a plain dynamic array, §8.2's dynamic-array rules
  (0-based, managed, `SetLength`/`Length`/`Copy`/`High`/`Low`) apply to it
  unchanged.

---

## 7.2 String indexing & character access

### 7.2.1 Element indexing and `{$ZEROBASEDSTRINGS}`

| | |
|---|---|
| **Introduced** | 1-based Pascal; **`{$ZEROBASEDSTRINGS}`** Delphi XE3/XE5 (mobile) |
| **Deprecated** | - |
| **Status** | ✅ Current (default OFF) |

`S[i]` accesses a character. Strings are **1-based** by default;
`{$ZEROBASEDSTRINGS ON}` makes the long strings **0-based**.

**Example**

```pascal
C := S[1];      // first char, default (1-based)
{$ZEROBASEDSTRINGS ON}
C := S[0];      // first char when zero-based
```

**Semantics & parsing notes**

- ⚠️ *Directive-dependent base index.* `{$ZEROBASEDSTRINGS ON|OFF}` is a
  positional switch, OFF by default on every target (dcc32, dcc64, dccosx64,
  dccosxarm64, dcciosarm64, dccaarm, dccaarm64 37.0: `S[0]` is E2157 with no
  directive). Under ON:
  - the index base and `Low` / `High` of every LONG string move - `string`,
    `AnsiString`, `WideString`: `S[0]`, `A[0]`, `W[0]` are the first
    character, `Low(S)` is 0 and `High(S)` `Length(S) - 1` (OFF: 1 and
    `Length(S)`);
  - a `ShortString` does not move (`SS[0]` is the length byte, `Low` 0,
    `High` the capacity), nor does a `PChar` (`P[0]`);
  - the intrinsics stay 1-based: `Copy(S, 1, 1)` is the first character and
    `Pos('a', 'abc')` is 1;
  - the constant-index check moves with the base: `S[-1]` is `E1012 Constant
    expression violates subrange bounds` and `S[0]` compiles (OFF: `S[0]`
    is E2157, below);
  - the state is read at the indexing expression (at `Low` / `High`): ON and
    OFF around single statements of one routine each decide their own.

  `Low(S)` / `High(S)` are the base-agnostic bounds. dcc64 / dcc32 37.0,
  2026-11-29.
- Indexing yields the string type's **character type**; assignable for
  mutable string types (triggers copy-on-write unique-ification). ⚠️ That is
  `Char` (WideChar) only for `string` / `UnicodeString` and `WideString`: an
  `AnsiString`, a `ShortString`, a `string[N]`, a code-page string
  (`RawByteString`, `UTF8String` - `type AnsiString(cp)`) and a distinct
  `type AnsiString` all index to **`AnsiChar`**, which no `Char` takes: `C
  := A[1]` and `C := Sh[1]` over a Char `C` are `E2010 Incompatible types:
  'Char' and 'AnsiChar'`, like `C := AC` (dcc64 37.0, 2026-12-16). It decides overloads: with
  `F(C: WideChar)` declared before `F(C: AnsiChar)`, `F(A[1])` of an
  AnsiString calls the AnsiChar one, `F(U[1])` of a string the WideChar one
  (dcc64 37.0, 2026-10-12); a PAnsiChar's
  `P[0]` and `P^` are AnsiChar too. A `for ... in` over a string
  walks the same character type (5.5.2 lists the kinds).
- ⚠️ *Some AnsiChar elements rank an `AnsiString` overload above the
  `AnsiChar` one* - an exception to an AnsiChar's order among overloads
  (6.3.6). `F(PA[0])` of a PAnsiChar, `F(S20[1])` of a `string[N]`,
  `F(Cy[1])` of a `type AnsiString(cp)` and `F(X)` of an inline `var X :=
  PA[0]` take `F(X: AnsiString)` over `F(X: AnsiChar)`: their order is
  UTF8String, RawByteString = AnsiString, AnsiChar, ShortString, string,
  WideString, Variant - an AnsiChar variable's with AnsiChar moved from
  first to below AnsiString. `F(PA^)`, `F(A[1])` of an AnsiString, `F(AC)`
  of an AnsiChar variable, `SS[1]` of a ShortString and `U8[1]` of a
  UTF8String take the AnsiChar one. With no AnsiString overload all of
  them take AnsiChar, and every one of them infers `AnsiChar`. dcc64 37.0,
  2026-11-13.
- *The index is an integer,* converted to the string's index type as 8.1.1
  has it for every indexed value. An index of another type - a real, a
  character, a Boolean, an enumeration, a string, a Variant - is `E2010`
  naming the type the index converts to and the index's own: `'Integer'` for
  a long string (`S[1.5]` is `E2010 Incompatible types: 'Integer' and
  'Double'`, `S['a']` `'Integer' and 'Char'`, `S[True]`, `S[E]` of an
  enumeration `'Integer' and 'TE'`, `S[V]` of a Variant, read or written),
  `'Integer'` for a `string[N]` whatever N (`string[255]` included, written
  in place or named), `'Byte'` for `ShortString` itself, an alias or a
  distinct `type ShortString` of it and an `OpenString` parameter, and
  `NativeInt` for a `PChar` / `PAnsiChar` - `'Int64'` under dcc64,
  `'Integer'` under dcc32 (a dynamic array's index is the same, 8.1). Every
  integer type is taken, `Int64`, `Cardinal`, `Byte` and a subrange
  included. dcc64 / dcc32 37.0, 2026-12-11.
- *A constant index is range-checked at compile time:* on a long string `S[0]`
  is `E2157 Element 0 inaccessible - use 'Length' or 'SetLength'` (under
  the default 1-based mode); a negative one is `E1012 Constant expression violates
  subrange bounds` under either mode - `S[-1]`, `S[-1] := 'a'`, `A[-1]` of an
  AnsiString, `W[-2]` of a WideString, `R[-1]` of a RawByteString (dcc64
  37.0, 2026-12-11); on a `string[5]` `S5[6]` is `E1012 Constant
  expression violates subrange bounds`, while `S5[0]` is legal - 7.1.3.
  dcc64 37.0, 2026-10-30. The range is 0..N for every short string, read or written:
  `S5[-1]`, `S5[6] := 'a'`, a named `TS5 = string[5]`'s `T5[6]`, a `const
  A: TS5` parameter's `A[7]`, and ShortString's 0..255 (`SS[256]` is
  E1012, `SS[255]` compiles). dcc64 37.0, 2026-11-26.
- *`W1068 Modifying strings in place may not be supported in the future`*
  (`IMMUTABLE_STRINGS`, off by default): an element of a LONG string as the
  target of a write - `S[I] := C` of a `string`, a `WideString`, an
  `AnsiString` or a code-page string (a field's, an array element's, a
  `var` parameter's, `Result[1]`), the element passed for a `var` / `out`
  parameter, `Inc(S[1])`. Silent: a short string's element, a `PChar`'s, a
  static array's, `PChar(S)[0] := C`, `Read(S[1])`. For the assignment the
  state is read at the token after `:=` (1.3.6). dcc64 and dcc32 37.0, 2026-11-28.
- ⚠️ *A helper member is an ordinary property, not indexing: the directive
  does not apply to it.* `S.Chars[I]` of the string helper (7.4.1) is 0-based
  under either state - `S[1]` under the default and `S.Chars[0]` name the
  same character - and read-only: `S.Chars[0] := 'X'` is `E2129 Cannot
  assign to a read-only property` (dcc32 37.0).

---

## 7.3 String operations

### 7.3.1 Concatenation, comparison, copy-on-write

| | |
|---|---|
| **Introduced** | Pascal/D1 |
| **Deprecated** | - |
| **Status** | ✅ Current |

`+` concatenates; relational operators compare ordinally; assignment shares the
buffer (reference-counted) until mutated (copy-on-write).

**Semantics & parsing notes**

- These are the operator semantics from ch.04 §4.7 applied to managed strings.
- *Copy-on-write* means writing through an index uniquifies the buffer - a runtime
  behaviour.
- ⚠️ *`SetLength` does NOT initialize the characters it adds to a string* -
  unlike the elements it adds to a dynamic array, which are zeroed (8.2.1):
  after `S := 'AB'; SetLength(S, 20)` the characters beyond the original 2
  are not reliably zero (dcc32 37.0).
- ⚠️ *A `const` string parameter takes no reference* (nor does a `var` or
  `const [ref]` one; the rule for every managed type is 20.3.3's): the
  parameter is valid only while the caller's reference is. When code the
  callee calls reassigns the caller's variable - dropping the buffer's only
  counted reference - a `procedure TestConst(const S: string)` may fail on
  its next use of `S` with `EInvalidPointer: Invalid pointer operation`,
  while the same routine with a value parameter `S: string` holds its own
  reference for the call (dcc32 37.0).

### 7.3.2 Implicit conversions between string, character and `PChar` types

| | |
|---|---|
| **Introduced** | Delphi 2009 (the Unicode string family and its warnings) |
| **Deprecated** | - |
| **Status** | ✅ Current |

Assignment between the string kinds converts implicitly, with a warning when
the code page changes; the character and pointer types are stricter.

**Semantics & parsing notes**

- *What converts.* Every string type converts to every other in an
  assignment (`:=`, likewise a value argument), with at most a warning -
  the next bullet; a character converts to a string. The character and
  pointer types do not convert so (dcc64 37.0, 2026-10-30):
  - a string goes to a character pointer only by a cast: `PChar :=
    string` and `PAnsiChar := AnsiString` are `E2010 Incompatible types:
    'PWideChar' and 'string'`. A literal goes to `PChar` / `PAnsiChar`
    silently - it is a null-terminated constant. The cast `PAnsiChar(S)`
    of a `string` is `W1044 Suspicious typecast of string to PAnsiChar`;
  - a string is no character: `Char := string` and `Char := 'ab'` are
    `E2010 Incompatible types: 'Char' and 'string'`. Only a constant of
    ONE character is a Char: the empty literal `''`, a true constant of
    two characters or none (`K = 'ab'`, `K = ''`) and every `+` -
    of constants too, whatever its length (`'a' + ''`, `'a' + #65`, `C +
    C` of two Char variables, `C + 'a'`, `S + S`) - are a string, each
    the same E2010 for a Char (dcc64 37.0, 2026-12-11);
  - two character VARIABLES never convert: `AnsiChar := Char` and `Char :=
    AnsiChar` are `E2010 Incompatible types: 'AnsiChar' and 'Char'`; a
    one-character constant fits either.
- A `var` parameter takes none of these: `AnsiString` for `var S: string` is
  `E2033` (6.2.2).
- Which of these conversions an overload set prefers - string over
  WideString over Variant over the Ansi kinds for a Unicode value, the
  Ansi kinds first for an Ansi one, PChar after WideString for a literal -
  is ranked in 6.3.6 (*Strings and characters*).
- ⚠️ *W1057 / W1058, the rule.* The pair reports a change of code page, so
  it is decided by the two types alone, never by a variable's value.
  Every value and every target is one of these
  classes: **Unicode** - `string` / `UnicodeString`, `WideString`, `Char`,
  `PChar`, a static array of `Char`; **1-byte** - a long string with a code
  page (`AnsiString`, a `type AnsiString(N)`, `UTF8String`,
  `RawByteString`, a distinct `type AnsiString`), a short string
  (`ShortString`, `string[N]`), `AnsiChar`, `PAnsiChar`, a static array of
  `AnsiChar`; a `Variant` / `OleVariant`. **A character subrange** is a
  value of the character type of its LOW bound, in every row below and as
  an operand (4.7) - a Char for `'a'..'z'`, `#32..#$FF`, `'a'..High(AnsiChar)`,
  `Chr(128)..Chr(255)`, `Low(Char)..High(Char)` and `KC..KZ` (`KC = 'a'`),
  an AnsiChar for `#$80..#$FF`, `#200..#250`, `Low(AnsiChar)..'z'`,
  `KA..KD` (`KA = AnsiChar('a')`), `Succ(KA)..KZ` and `Low(TSubH)..#$90` -
  so `A := Sub` for `TSub = 'a'..'z'` is `W1058 from 'TSub' to
  'AnsiString'` and `U := SubH` for `TSubH = #$80..#$FF` `W1057 from
  'TSubH' to 'string'`, `S := Sub` `from 'string' to 'ShortString'`, `A :=
  SubH` silent (dcc64 and dcc32 37.0, 2026-11-30). A conversion of a VALUE (not a
  constant - below) is reported so, and a pair no row lists is silent
  (Unicode to Unicode: `WideString := string`, `string := WideString`,
  `string := PChar`, `string := Char`):

  | target | source | rows |
  |---|---|---|
  | `string`, `WideString` | any 1-byte class | `W1057 Implicit string cast from '<source>' to 'string'` (`'WideString'`) |
  | a long 1-byte string | a Unicode class, a Variant | `W1058 Implicit string cast with potential data loss from '<source>' to '<target>'`; `W1057` when the target's code page is UTF-8 (65001), which holds every code point |
  | a long 1-byte string | a long 1-byte string of ANOTHER code page | two rows, the conversion goes through `string`: `W1057 from '<source>' to 'string'`, then `W1058 from 'string' to '<target>'` (`W1057` for a UTF-8 target) |
  | a long 1-byte string | a short string, `AnsiChar`, `PAnsiChar`, an `AnsiChar` array | silent, whatever the code page |
  | a short string | `string`, `WideString`, a Variant | `W1058 from '<source>' to 'ShortString'` |
  | a short string | `Char` | `W1058 from 'string' to 'ShortString'` - the Char goes through a string |
  | a short string | `PChar`; every 1-byte class, UTF-8 included | silent |
  | a Variant | anything | silent |

  **The code page** of `AnsiString` and of a distinct `type AnsiString` is
  the COMPILER's - `--codepage:N` (`DCC_CodePage`), with no switch the
  system's ANSI code page - so the same program differs by machine:
  `TCy := A` for `TCy = type AnsiString(1251)` is silent where the compiler
  code page is 1251 and the two rows elsewhere; under `--codepage:65001`
  `U8 := A` is silent and `A := C1252` two rows. `RawByteString` meets every
  code page, both ways. The same code page decodes a source file that has
  no byte-order mark (B.1).
  **The names.** A source is named by its own type - an alias by the type it
  names (`TMyAnsi = AnsiString`: `'AnsiString'`), a distinct type by its own
  name (`TS5 = string[5]`: `'TS5'`, `type string`: `'TDS'`, a character
  subrange `'TSub'` - one written in place at a variable or field by its
  character type, `'Char'` / `'AnsiChar'`), with its unit when another unit
  declares it
  (`'NU.TUnitAnsi'`; System's never), a `string[N]` written in place
  `'ShortString'`, `UnicodeString` `'string'`, `PChar` `'PWideChar'`,
  `WideChar` `'Char'`, a static array of Char `'Char'` and of AnsiChar
  `'AnsiChar'`. A TARGET is named by its kind where that is Unicode or
  short - `'string'` (a `type string` too), `'WideString'`,
  `'ShortString'` (a `TS5` too) - and by its own name where it is a long
  1-byte string (`'TCy'`, `'NU.TUnitCy'`, `'UTF8String'`).
  **The sites** are the conversion sites of 2.6.5, and all share the one
  matrix. As the string rows meet them: an assignment, a value or `const`
  argument (a `var` / `out` one converts nothing - E2033), an element of a
  `[...]` for an open array or a dynamic array (each element; `array of
  const` and `array of Variant` take theirs as they are), an operand of a
  record's own operator (`R + A`, `R = A` against a `string` parameter;
  dcc64 37.0, 2026-11-29), a function's `Result :=` and
  `Exit(V)`, a typed constant, an initialized variable, a field of a
  constant record or array, a default parameter value, an inline `var X: T
  := V`, a property written or read, a for-in element (`for U in
  TArray<AnsiString>`; `for U in A` is `'AnsiChar' to 'string'`), a generic
  instance's members by its arguments (`TList<AnsiString>.Add(U)`), an
  argument of an indexed property, and the leg of a user conversion
  (`RA := U` through `Implicit(const S: AnsiString)`). An overloaded call
  reports the conversions of the CHOSEN overload alone (6.3.4).
  **Operators** - 4.7. **Position** - 1.3.6: the row stands at the token after
  the converted expression, and the state is read there.
  dcc64 and dcc32 37.0, 2026-11-28.
  Four of these sites, in detail (dcc64 and dcc32 37.0, 2026-11-30):
  - *An array property's index arguments* convert to the property's index
    parameters as value arguments - `C.ByKey[U]` for `ByKey[const K:
    AnsiString]` is `W1058 from 'string' to 'AnsiString'`, read or written
    (`C.ByKey[U] := A`: the index's row, then the value's), through a
    default property (`C[U]`, `Dict[U]` for a `TDictionary<AnsiString,
    string>`), a class property, an interface's, an inherited or
    republished one, each of several parameters (`C.Two[I, U]`). The row
    stands at the token after its argument (the `]`, the `,`).
  - *A generic method called with its type arguments written* takes its
    parameters closed by them: `TG<Integer>.Make<AnsiString>(U)` for
    `Make<U>(const V: U)` is W1058 at the token after the argument.
  - *The elements of a `[...]` for a dynamic array* each convert to the
    array's element type - in an assignment (`TA := [U, A]`), an
    initializer, a `Result :=`, a property written, an argument for a
    dynamic array parameter (`PA([U])`; `L.AddRange([U])`), a nested
    `[...]` against the element's own element (`[[U], [A]]` for a
    `TArray<TArray<AnsiString>>`), under `+` (`TA + [U]`), in `Concat(TA,
    [U])` and `Insert([U], TA, 0)`. Their rows do NOT stand after each
    element: they stand where the constructor gets its type, and the state
    is read there - at the token after the `+` that first joins it to an
    array value (after the `]` for `TA + [U]`; after `TA` for `[U] + [U] +
    TA`, both constructors' rows), with no array value beside it at the
    token after the whole value (`TA := [U, A];` and `TA := [U] + [U];`:
    the `;`; `PA([U] + [U])`: the `)`), a nested one's with its outer
    one's, `Insert`'s at the token after its target. `TArray<T>.Create(A,
    B)` and a named array type's `TArr.Create(..)` are calls: each
    argument's row at the token after it. An open array's `[...]` reports
    after each element, as before; an `array of Variant`'s nothing.
  - *The leg of a user conversion* is the built-in conversion on the other
    side of the operator: for `RA := U` through `Implicit(const S:
    AnsiString): TRA` the value's to the operator's parameter (`W1058 from
    'string' to 'AnsiString'`; `RA := U8` both rows of two code pages, `RA
    := #$4E2D` the constant's W1058 + W1062), for `U := RA` through
    `Implicit(const R: TRA): AnsiString` the operator's result's to the
    target (`W1057 from 'AnsiString' to 'string'`) - at every site of this
    list (an argument `PRA(U)`, `PS(RA)`; a field; an initializer; a
    function's result read). A generic record's operators are read in its
    instance's frame (`NA := U` for a `TNul<AnsiString>`). A cast written
    through such an operator - an `Explicit` too - reports the same
    IMPLICIT rows, at the token after the `)`: `TRA(U)` W1058,
    `string(RA)` W1057 (not W1059). A record's own binary operator takes
    the operands as its arguments (`RO + U` for `Add(const L: TRO; const R:
    AnsiString)`: W1058; a record parameter takes a string through the
    record's `Implicit` - `RT = A` for `Equal(const L, R: TRT)`: W1057),
    at the token after the right operand. A record with no operator of
    that name beside a string value is the value its `Implicit` gives:
    `U + RA` and `U = RA` are `W1057 from 'AnsiString' to 'string'`, and
    beside a constant of two characters or more or `''` the constant is a
    `string` (`RS = 'abc'`: W1057); beside a character, a short string or
    a one-character constant it is `E2015 Operator not applicable to this
    operand type`.
- ⚠️ *Constants convert at compile time, and are judged by their
  characters.* A string or character constant - a literal, a true constant,
  a `+` of them, a constant cast (`AnsiString('abc')`, System's
  `sLineBreak`) - is no value of the table above: where it fits it is
  silent whatever its type (`U := AnsiChar('a')`, `A := 'abc'`,
  `S := sLineBreak`). What is reported is what the target cannot hold:

  | target | constant | rows |
  |---|---|---|
  | `AnsiString`, a `type AnsiString(N)` | holds a character the target's code page lacks (`#$4E2D`; `#$416` under 1252) | `W1058 from 'Char' to '<target>'` (`'string'` for two characters or more) and `W1062 Narrowing given wide string constant lost information` |
  | `UTF8String` | any | silent |
  | `RawByteString` | any character above `#$FF`, or a 1-byte constant of two characters or more | `W1058`, whatever it holds; `W1062` beside it when the compiler code page lacks a character |
  | a short string | a character the compiler code page lacks | `W1062` alone |
  | `AnsiChar` (an assignment, a case label, an element of a set constructor) | one it lacks as one byte | `W1061 Narrowing given WideChar constant (#$4E2D) to AnsiChar lost information` |
  | `PAnsiChar`, an array of `AnsiChar` | a character it lacks | `W1062` |

  A constant longer than a `string[N]` target is truncated: W1014 (7.1.3).
  A `#` escape in `#$80..#$FF` is an **AnsiChar** of the compiler code page
  (under `{$HIGHCHARUNICODE ON}` a WideChar, and then narrowed like any
  other; the directive is read at the escape's own token - `Cy := {$HIGHCHARUNICODE
  OFF} #$E9 {$HIGHCHARUNICODE ON};` is an AnsiChar - and a constant keeps
  what its literal was where it was declared). Written in hex with three
  digits or more it is a WideChar whatever the directive (`#$0E9`,
  `#$00E9`, `#$0080`: `TCy := #$00E9` is W1058 + W1062); a decimal one's
  leading zeros change nothing (`#0233`), nor does a digit separator
  (`#$E_9`). dcc64 and dcc32 37.0, 2026-11-30. Alone it is its byte in every 1-byte target (`TCy := #$E9` is
  silent), in a literal of two characters or more it is read through the
  compiler code page (`TCy := 'a'#$E9` under 1252: W1058 + W1062). A typed
  constant (`const K: AnsiString = 'x'`) and a `resourcestring` are
  variables of their type for all of this. dcc64 and dcc32 37.0, 2026-11-28.
- *A cast of a constant to a 1-byte type is a 1-byte constant.*
  `AnsiChar(#$81)`, `AnsiString(#$81'x')`, `ShortString(..)` and a true
  constant naming one (`const KC = AnsiChar(#$81)`) hold the argument's
  bytes - an argument that is wide, its characters in the compiler code
  page - and are judged where they go as the next bullet says, named by
  the cast's type. `AnsiChar(C)` of a character the code page does not
  hold as one byte narrows it in the cast: `W1061` at the token after the
  `)`, wherever the cast stands (`AC := AnsiChar(#$0100)`,
  `PW(AnsiChar(#$0100))`, `if U = AnsiChar(#$0100)`; `AnsiChar(#$00E9)`
  is silent under 1252 and W1061 under UTF-8), and the constant is then the
  LAST byte of the character in the code page: under `--codepage:65001`
  `W := AnsiChar(#$0100)` is W1061 and then `W1063 .. (#$80)`,
  `AnsiChar(#$00E9)` `(#$A9)`. dcc64 and dcc32 37.0, 2026-12-01.
- *A `+` of constants.* Two 1-byte constants make a 1-byte one (`#$81 +
  #$81`, `KH + KH`, `AnsiChar(#$81) + AnsiChar(#$81)` - two AnsiChar
  constants a ShortString constant: `R := #$81 + #$81` for a
  RawByteString is silent where the literal `#$81#$81` is W1058). A 1-byte
  constant beside any other (`'xy' + #$81`, `#$81 + 'xy'`, `'xy' +
  AnsiChar(#$81)`, a true constant declared so) makes a wide `string`
  constant, the 1-byte operand read through the compiler code page with no
  row: `U := 'xy' + #$81` and `A := 'xy' + #$81` for a Char array are
  silent under every code page, `R := 'xy' + #$81` is `W1058 from 'string'
  to 'RawByteString'`. dcc64 and dcc32 37.0, 2026-12-01.
- ⚠️ *A 1-byte constant that is no text of a multi-byte compiler code page
  stays 1-byte* (`--codepage:65001`, 932, 936, 950; in a single-byte code
  page nothing of this bullet is ever said). No text: under UTF-8 any
  sequence that is not UTF-8 (`#$E9`, `#$80#$80`, `#$81'x'`); under a
  double-byte page a lead byte with no trail byte of the page after it
  (`#$81` alone under 932; `#$81#$81`, `#$9F#$9F`, `#$A0#$A0` under
  950, where 932 reads each pair as one character) - a byte that is no lead
  byte is a character (`#$80`, `#$A0`, `#$FF` under 932). The constant -
  a literal, a cast of the bullet above, a `+` of two - is then widened
  where it goes:

  | where | row |
  |---|---|
  | a `string` / `WideString` (assigned, passed) | `W1057 Implicit string cast from 'AnsiChar' to 'string'` - `'AnsiString'` for two bytes or more, the cast's type for a cast (`'ShortString'`) |
  | a `WideChar` - assigned, passed, an element, a `case` label, an operand of a comparison on either side (`W = #$81`, `#$81 = W`, `W < #$81`) | `W1063 Widening given AnsiChar constant (#$81) to WideChar lost information` |
  | a static array of `Char` (assigned, passed; one byte too: `A := AnsiChar(#$81)`) | `W1064 Widening given AnsiString constant lost information` |
  | a 1-byte target; compared or joined with a string (`U = #$81`, `U + #$81`, `W + #$81`, `S = #$81#$81`) | none |

  Beside an AnsiChar in a `+` such a string constant keeps the value an
  AnsiString (`S := AC + #$81#$81` is silent under UTF-8 and `W1058 from
  'string'` under 1252). *The two character rows, W1061 and W1063, are given for a constant
  WRITTEN at the site alone:* one read through its NAME is silent at every
  site - `const KH = #$81`: `W := KH`, `PW(KH)`, `W = KH` and `case W of
  KH:` say nothing where `W := #$81` is W1063, and `const KW = #$4E2D`
  narrowed to an AnsiChar (assigned, passed, a case label, a set element,
  compared) nothing where the literal is `W1061` - while the string rows
  (W1057, W1058, W1062, W1064) judge the named constant like the literal
  (`U := KH` W1057, `A := KH` W1064). dcc64 and dcc32 37.0, 2026-11-28
  and 2026-12-01; the W1061 sites dcc64 37.0, 2026-12-20; the W1063 half
  again under `--codepage:65001` and `--codepage:932`, dcc64 37.0,
  2026-12-21.
- *A literal that a double-byte code page reads as one character is that
  character.* A literal of escapes and quoted text of one-byte
  characters, one of them `#$80`..`#$FF`, that is text of the page
  (`MultiByteToWideChar` with no invalid character) and reads as ONE
  character (`#$81#$40`, `#$81'x'`, `#$E9#$E9` under 932; `#$81#$78`,
  `#$C3#$A9` under 950) is a WideChar constant of that character: `W :=
  #$81#$40` is silent (no E2010), `AC := #$81#$40` is `W1061 Narrowing
  given WideChar constant (#$3000) to AnsiChar`, `R := #$81#$78` is
  `W1058 from 'Char' to 'RawByteString'`, and `case W of #$81#$40:` is a
  label. Where the pair is no text of the page (`#$81#$81` under 950) the
  literal stays a 1-byte string, named `'AnsiString'` in the E2010 of a
  character target (`'Char' and 'AnsiString'`). A literal of three
  characters or more, or one that is two characters (`#$C3#$A9` under
  932: two katakana), is a string. dcc64 and dcc32 37.0, 2026-12-01.
- *A `+` of constants is a string whatever its length.* `'' + #$81`,
  `#$81 + ''`, `'' + 'x'`, `'x' + ''` are strings of one character, no
  Char: `W := '' + 'x'` is `E2010 Incompatible types: 'Char' and
  'string'` (and `AC := '' + #$81` `'AnsiChar' and 'string'`, no W1061),
  `R := '' + #$81` is `W1058 from 'string' to 'RawByteString'`,
  `AC = '' + #$81` is silent. A
  lead byte that meets the first byte of the next operand across a `+`
  joins nothing: `#$81 + 'xy'`, `#$81 + 'x'`, `'a' + #$81 + 'x'` are
  the sums the bullet above describes under 932 and 950 alike (a 1440-pair
  matrix of contexts x constants, probed under 932, 950, 1252 and 65001,
  holds no exception to these rules). dcc64 and dcc32 37.0, 2026-12-01.
- *A cast of ONE character to a short string is no constant.*
  `ShortString('a')`, `ShortString(#65)`, `ShortString(#$4E2D)`,
  `ShortString(#$81'x')` (one character under 932), `ShortString(#$C3#$A9)`
  (under 65001 and 950) is a ShortString VALUE, not a folded constant:
  it says nothing of its own - no W1062 for a character the page lacks
  (`SS := ShortString(#$4E2D)` under 1252 is silent where `ShortString(
  #$4E2D'a')` is W1062) - and goes where a ShortString goes: `W1057
  Implicit string cast from 'ShortString' to 'string'` (or
  `'WideString'`) to a string, silent to an AnsiString, RawByteString,
  UTF8String, short string. A character that is an AnsiChar constant
  (`ShortString(#$A0)`) and any text of two characters or more
  (`ShortString('ab')`, `ShortString(#$C3#$A9#$C3#$A9)`) fold as the cast
  bullet above says. The cast of 1-byte bytes that are no text of the
  page (the table above) to a Char array is `W1064` only where the
  bytes but the last are no text either (`ShortString(#$81#$81)` under
  950), silent otherwise (`ShortString(#$E9)`,
  `ShortString('ab'#$81)`) - a decoding quirk, stated as probed.
  dcc64 and dcc32 37.0, 2026-12-01.
- *A named constant narrowed to an AnsiChar says nothing* - the rule of
  the constant read by its name, above (`const KW = #$4E2D; AC := KW`;
  dcc64 37.0, 2026-12-01).
- *A wide constant for a short string: W1062 twice.* dcc prints the
  row twice for a short string target - `SS := #$4E2D`, `SS := 'ab' +
  #$4E2D`, a `string[5]`, a `const S: ShortString` argument - and once
  for every other target (an AnsiString has `W1058` beside the one, a
  `PAnsiChar` and an array of `AnsiChar` the one alone). The repeat is
  dcc's own and is no second message (the two conversion steps it takes
  report the same loss), so a checker lists it once - unlike a repeat that
  counts a place or a class (W1008, 14.2.1; the rule is 1.3.6). dcc64 and
  dcc32 37.0, 2026-12-01.

### 7.3.3 Character arrays as strings

| | |
|---|---|
| **Introduced** | Pascal (pre-1995) |
| **Deprecated** | - |
| **Status** | ✅ Current |

A static array whose element is `Char` or `AnsiChar` (packed or not) is a
string value where one is read, and takes a string CONSTANT where it is
assigned.

**Example**

```pascal
var
  Buf: array[0..3] of Char;
  S: string;
  P: PChar;
begin
  Buf := 'abc';        // a constant of length 0..4
  S := Buf;            // the array read as a string
  P := Buf;            // zero-based only
  if Buf = 'abc' then ;
end;
```

**Semantics & parsing notes**

- *To the array, `:=`.* A ZERO-BASED array (`array[0..3] of Char`,
  `array[Boolean] of Char`) takes a string constant of any length from 0
  up to its own (`''`, `'a'`, `'abc'`, `'abcd'`); the elements past the
  constant's end are set to `#0`. A longer constant (`'abcde'`) is `E2010
  Incompatible types: 'array[0..3] of Char' and 'string'`. An array with
  another low bound (`array[1..4] of Char`, `array[5..8] of Char`, `packed
  array[1..4] of AnsiChar`) takes only a constant of EXACTLY its length:
  `'abc'` is E2010 (`... and 'string'`; a one-character constant is named
  `'Char'`). The constant is a literal, a true constant or a `+` of them.
- No string VALUE goes to a character array: `A := S` of a string variable
  and `A := P` of a `PChar` are E2010 (`'array[0..3] of Char' and 'string'`
  / `'PWideChar'`). An array of another element (`array[0..3] of Byte`)
  takes no string constant either, and neither does a DYNAMIC array of
  characters: `D := 'abc'` of a `TD = array of Char` is `E2010 'TD' and
  'string'` (dcc64 37.0, 2026-12-11).
- The constant's rule is the same in a typed constant's initializer: `B:
  array[1..5] of Char = 'ab'` is `E2010 'array[1..5] of Char' and
  'string'`, `= 'a'` its `... and 'Char'`, `A: array[0..4] of Char = ''`
  compiles (dcc64 37.0, 2026-12-11).
- *The array joined with a 1-byte string constant* - a cast (`A +
  AnsiString('ab')`), two AnsiChar constants joined (`#$81 + #$81 + A`), a
  constant that is no text of a multi-byte code page (7.3.2) - is an
  AnsiString with no row of its own: `S := A + AnsiString('ab')` is silent,
  `U := A + AnsiString('ab')` the assignment's `W1057 from 'AnsiString' to
  'string'`. Compared with one (`A = AnsiString('ab')`) it says nothing.
  dcc64 and dcc32 37.0, 2026-12-01.
- *From the array.* It is assigned to a long string (`S := A`, whatever its
  low bound) - not to a short one: `SS := A` of a ShortString and `S10 :=
  A1` of a `string[10]` are `E2008 Incompatible types` for a Char array
  (a short-string target refuses with E2008 always, 2.6.1),
  while an AnsiChar array goes (dcc64 37.0, 2026-12-17) - concatenated (`S + A`) and compared with a string, a literal or
  another character array (`A = 'abc'`, `A = S`; 8.1.1) - but not with
  everything a string meets: two `Char` arrays do not concatenate, and a
  `Char` array meets no character, short string or one-character constant
  (`E2008`). Which operands an array takes, the common type and the rows
  are 4.7's (*A static array of characters as an operand*). The
  conversion's warnings name the array by its character (7.3.2). `Copy` of
  the array is a string's - `string` for a Char array, `AnsiString` for an
  AnsiChar one (4.11.4).
- Only a zero-based array goes to the character pointer of its element (`P
  := A0`); `P := A1` of an `array[1..4] of Char` is `E2010 'PWideChar' and
  'array[1..4] of Char'`.
- The typed-constant form (`C: array[0..5] of AnsiChar = 'abc' + 'def'`,
  and why not in parentheses) is in 3.2.2; how a character array ranks
  among overloads (string, `PChar`, an open array) is in 6.3.6.
- dcc64 37.0, 2026-11-29.

---

## 7.4 String (record) helpers

### 7.4.1 `string` intrinsic helper methods

| | |
|---|---|
| **Introduced** | Delphi XE3 (record helper for `string`) |
| **Deprecated** | - |
| **Status** | ✅ Current |

The RTL ships a **record helper** for `string` giving method syntax
(`S.Length`, `S.ToUpper`, `S.Split`, …). This is a *library* helper but it is
enabled by the *language* feature "record helpers for intrinsic types" (ch.15).

**Example**

```pascal
if S.StartsWith('http') then
  Parts := S.Split(['/']);
```

**Semantics & parsing notes**

- Method-call syntax on a string value resolves through the active helper; which
  helper is active is owned by §15.3.3 (one per type, the last in scope).
  Syntactically `S.Method` is an ordinary `Designator` member access.
- The helper's members are ordinary members of a record helper (15.3.2):
  its indexed property `S.Chars[I]` is not string indexing (7.2.1).
- ⚠️ *The type name qualifies the helper's class members:* `string.Create(...)`
  and `string.Copy(...)` are `class function ... static` members of the
  helper - not a compiler-made form like a dynamic array's `T.Create(...)`
  (8.2.3). They resolve only while a helper declaring them is active;
  with none, `string.Create(...)` is `E2029 '(' expected but '.' found` -
  `string` is a reserved word, read as the `string(...)` typecast - and
  with System.SysUtils's helper active a member it does not declare
  (`string.Nope(...)`) is `E2018 Record, object or class type required`
  (dcc64 and dcc32 37.0, 2026-12-02; not E2671).
