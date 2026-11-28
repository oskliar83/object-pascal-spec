# 07 — Strings & Characters

The string type family, their memory/lifetime model (managed, copy-on-write),
indexing rules (a version-sensitive trap), and string literals (defined in
[§B.6](B-lexical-grammar.md#b6-character--string-literals)).

## Chapter grammar umbrella

```ebnf
StringType = "string" [ "[" ConstExpr "]" ]      (* generic string / ShortString *)
           | "AnsiString"                        (* a code page only via `type AnsiString(N)`, 7.1.2 *)
           | "WideString" | "UnicodeString" | "RawByteString" | "UTF8String"
           | "ShortString" ;
PCharType  = "PChar" | "PAnsiChar" | "PWideChar" ;
```

---

## 7.1 String types

### 7.1.1 `string` / `UnicodeString`

| | |
|---|---|
| **Introduced** | `string` Pascal; **`string` = `UnicodeString` (UTF-16) since Delphi 2009** |
| **Deprecated** | — |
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
  `string = UnicodeString`. Resolve `string` per target version (mirrors the
  `Char` situation, ch.02).
- *Managed type:* automatic lifetime; no manual free. Affects codegen
  (init/finalize), not parsing.

### 7.1.2 `AnsiString` (with code page)

| | |
|---|---|
| **Introduced** | Delphi 2; **code-page parameter** Delphi 2009 |
| **Deprecated** | — |
| **Status** | ✅ Current |

A managed 1-byte-per-element string carrying a code page.

**Grammar**

```ebnf
AnsiStringType     = "AnsiString" ;
CodePageStringType = "type" "AnsiString" "(" ConstExpr ")" ;  (* only as a TypeDecl's right side *)
```

**Semantics & parsing notes**

- ⚠️ The code-page clause exists only in a NEW distinct type: `type T = type
  AnsiString(1251);` (and `type AnsiString(CP_UTF8 + 0)`, any constant
  expression), which is how System declares `UTF8String` and
  `RawByteString`. Everywhere else `AnsiString(` is a cast, and as a type it
  is an error: `type T = AnsiString(1251);`, a field `F: AnsiString(1251)`
  and `var V: AnsiString(1251);` are `E2029 ';' expected but '(' found`, a
  parameter `const S: AnsiString(1251)` `E2029 ';', ')' or '=' expected but
  '(' found`, and `var V: type AnsiString(1251);` `E2029 Type expected but
  'TYPE' found`. A variable takes the code page through the named type
  (`StringCodePage(V)` is 1251). dcc64 37.0, 2026-10-31 (PasTree audit
  E1-07, local/probe-park/specfu/E1-07 Q1-Q8).
- `RawByteString` (7.1.5) is the code-page-agnostic variant.

### 7.1.3 `ShortString` / `string[N]`

| | |
|---|---|
| **Introduced** | Turbo Pascal / D1 |
| **Deprecated** | — (legacy) |
| **Status** | ⚠️ Legacy |

A fixed-capacity, length-prefixed 1-byte string of max length `N` (≤ 255).

**Example**

```pascal
type TName = string[20];   // ShortString of capacity 20
```

**Semantics & parsing notes**

- ⚠️ `string[N]` is a **distinct type form** — the `[N]` here is a *capacity*, not
  indexing. Only allowed in a type position. Not managed (value type, fixed size).
- `string` *without* `[N]` is the managed type (7.1.1). The presence of `[N]`
  changes the type entirely — the parser must branch on it.
- Written inline - `Name: string[30]` in a packed record, a local `L:
  string[10]`, a parameter - it is a `ShortString` like a named `TS =
  string[N]`: `F(L)` takes `F(const S: ShortString)` beside `F(I: Integer)`,
  and `L[1]` is an `AnsiChar` (dcc32 / dcc64 37.0, 2026-10-12).
- *Capacity and the length byte* (dcc64 37.0): `string[256]` is `E2056
  String literals may have at most 255 elements`; `string[0]` is accepted
  (`SizeOf` 1, `High` 0). Element 0 is the length byte, an `AnsiChar`, read
  and written by index: after `S5 := 'abc'`, `Ord(S5[0]) = 3`, and `S5[0] :=
  #2` shortens it to `'ab'`. Hence `Low(S5) = 0` (a long string's `Low` is
  1), `High(S5) = 5` - the capacity, not the length - `SizeOf(S5) = 6`,
  `High(ShortString) = 255`. A literal longer than the capacity is truncated
  with `W1014 String constant truncated to fit STRING[5]`. dcc64 37.0,
  2026-10-30 (spec audit g3, local/probe-park/spec-audit/g3 ShortS.dpr,
  StrConv.dpr).
- *W1014, where.* Wherever a constant is converted to a `string[N]` (7.3.2's
  sites): an assignment, a value or `const` argument, a default parameter
  value, `Result :=` and `Exit('...')`, a typed constant, an initialized
  variable, an element of a constant array and a field of a constant
  record. The constant is any constant expression - a literal, a true
  constant (`S := K5`), a folded `+` (`K3 + 'x'`, `'ab' + 'cd'`), escapes
  (`#65#66#67#68`) - and N the capacity of the target as declared (a
  variable's own `string[2]` written in place: `STRING[2]`). Silent: a
  constant that fits, a cast `TS3('abcdef')`, `S + 'abcdef'` (no constant),
  a comparison. dcc64 and dcc32 37.0, 2026-11-28 (PasTree local/warnings/probe-b3 s09, s06).

### 7.1.4 `WideString`

| | |
|---|---|
| **Introduced** | Delphi 3 |
| **Deprecated** | — (use `UnicodeString`) |
| **Status** | ⚠️ Legacy |

A COM `BSTR`-compatible UTF-16 string; **not** reference-counted/copy-on-write
(OLE-allocated). Use mainly for COM interop.

### 7.1.5 `RawByteString`, `UTF8String`

| | |
|---|---|
| **Introduced** | Delphi 2009 |
| **Deprecated** | — |
| **Status** | ✅ Current |

`UTF8String` is an `AnsiString` with code page CP_UTF8; `RawByteString` is a
code-page-agnostic `AnsiString` used for byte-preserving parameter passing.

### 7.1.6 `PChar` and pointer-to-char types

| | |
|---|---|
| **Introduced** | D1; `PChar = PWideChar` since 2009 |
| **Deprecated** | — |
| **Status** | ✅ Current |

Null-terminated string pointers for C/OS interop: `PChar` (= `PWideChar` since
2009), `PAnsiChar`, `PWideChar`.

**Semantics & parsing notes**

- A `string` ↔ `PChar` conversion is allowed via cast and is a frequent interop
  pattern; `PAnsiChar`/`PWideChar` also enable pointer math (`{$POINTERMATH}`,
  ch.04).
- The three are compiler-provided (no declaration in `System.pas`) and point at
  their character: `P^`, `P[I]` and `(P + 1)^` of a `PChar` or `PWideChar` are
  `Char`, of a `PAnsiChar` `AnsiChar` - indexing needs no `{$POINTERMATH}`.
  `P + 1` and `1 + P` keep the pointer type (`F(P + 1)` takes `F(X: PChar)`
  beside `F(X: Pointer)`), and an element of an `array of PChar` indexes on:
  `AP[0][1]` is a `Char` (dcc32 / dcc64 37.0, 2026-10-12).

### 7.1.7 `UCS4Char` / `UCS4String`

| | |
|---|---|
| **Introduced** | Delphi (System unit, long-standing) |
| **Deprecated** | — |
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
  and `UCS4String = array of UCS4Char` — an ordinary **type alias** and an
  ordinary **dynamic array** type, not new reserved words or a distinct string
  form. Confirmed real and usable (dcc-verified, dcc32 37.0): declaring
  variables of both types and assigning them compiles and runs;
  `UnicodeStringToUCS4String('Hello')` (System unit) returns a 6-element
  `UCS4String` — 5 codepoints plus a trailing `0` terminator — with
  `Cardinal(S[0]) = 72` (`'H'`), `Cardinal(S[1]) = 101` (`'e'`).
- Conversion helpers live in `System`: `UnicodeStringToUCS4String`,
  `UCS4StringToUnicodeString`, `WideStringToUCS4String`,
  `UCS4StringToWideString`, `WideCharToUCS4String`, `PUCS4Chars`.
- Because `UCS4String` is a plain dynamic array, §8.2's dynamic-array rules
  (0-based, managed, `SetLength`/`Length`/`Copy`/`High`/`Low`) apply to it
  unchanged — there is no special-cased "UCS4 string" semantics to track.

---

## 7.2 String indexing & character access

### 7.2.1 Element indexing and `{$ZEROBASEDSTRINGS}`

| | |
|---|---|
| **Introduced** | 1-based Pascal; **`{$ZEROBASEDSTRINGS}`** Delphi XE3/XE5 (mobile) |
| **Deprecated** | — |
| **Status** | 🧪 Platform-historical |

`S[i]` accesses a character. Strings are **1-based** by default on desktop, but a
directive (and the mobile NextGen compilers) made them **0-based**.

**Example**

```pascal
C := S[1];      // first char, default (1-based)
{$ZEROBASEDSTRINGS ON}
C := S[0];      // first char when zero-based
```

**Semantics & parsing notes**

- ⚠️ *Directive-dependent base index.* `S[i]` semantics depend on
  `{$ZEROBASEDSTRINGS}` state at that source position. A spec-accurate
  type/bounds layer must track this directive. Prefer `Low(S)`/`High(S)` to stay
  base-agnostic.
- Indexing yields the string type's **character type**; assignable for
  mutable string types (triggers copy-on-write unique-ification). ⚠️ That is
  `Char` (WideChar) only for `string` / `UnicodeString` and `WideString`: an
  `AnsiString`, a `ShortString`, a `string[N]`, a code-page string
  (`RawByteString`, `UTF8String` - `type AnsiString(cp)`) and a distinct
  `type AnsiString` all index to **`AnsiChar`**. It decides overloads: with
  `F(C: WideChar)` declared before `F(C: AnsiChar)`, `F(A[1])` of an
  AnsiString calls the AnsiChar one, `F(U[1])` of a string the WideChar one
  (dcc64 37.0, 2026-10-12, PasTree's local/probe-b31 S1.dpr); a PAnsiChar's
  `P[0]` and `P^` are AnsiChar too.
  ⚠️ dcc's overload choice has one oddity here: beside an `AnsiString`
  overload, `F(PA[0])` of a PAnsiChar, `F(S20[1])` of a `string[N]`, `F(Cy[1])`
  of a `type AnsiString(cp)` and `F(X)` of an inline `var X := PA[0]` take
  `F(X: AnsiString)` over `F(X: AnsiChar)`, while `F(PA^)`, `F(A[1])` of an
  AnsiString and `F(AC)` of an AnsiChar variable take the AnsiChar one; their
  full order is UTF8String, RawByteString = AnsiString, AnsiChar,
  ShortString, string, WideString, Variant (an AnsiChar variable's with
  AnsiChar moved from first to below AnsiString; `SS[1]` of a ShortString
  and `U8[1]` of a UTF8String rank as an AnsiChar variable - dcc64 37.0,
  2026-11-13, PasTree local/cov-exprs-2026-11 m8); with
  no AnsiString overload all of them take AnsiChar, and every one of them
  infers `AnsiChar` (dcc64 37.0, 2026-10-12). A `for ... in` over a string
  walks the same character type (5.5.2 lists the kinds).
- *A constant index is range-checked at compile time:* on a long string `S[0]`
  is `E2157 Element 0 inaccessible - use 'Length' or 'SetLength'` (under
  the default 1-based mode); on a `string[5]` `S5[6]` is `E1012 Constant
  expression violates subrange bounds`, while `S5[0]` is legal - 7.1.3.
  dcc64 37.0, 2026-10-30 (spec audit g3, local/probe-park/spec-audit/g3
  ShortS.dpr). The range is 0..N for every short string, read or written:
  `S5[-1]`, `S5[6] := 'a'`, a named `TS5 = string[5]`'s `T5[6]`, a `const
  A: TS5` parameter's `A[7]`, and ShortString's 0..255 (`SS[256]` is
  E1012, `SS[255]` compiles). dcc64 37.0, 2026-11-26 (PasTree
  local/sa10-2026-11/probes/e E4).
- *`W1068 Modifying strings in place may not be supported in the future`*
  (`IMMUTABLE_STRINGS`, off by default): an element of a LONG string as the
  target of a write - `S[I] := C` of a `string`, a `WideString`, an
  `AnsiString` or a code-page string (a field's, an array element's, a
  `var` parameter's, `Result[1]`), the element passed for a `var` / `out`
  parameter, `Inc(S[1])`. Silent: a short string's element, a `PChar`'s, a
  static array's, `PChar(S)[0] := C`, `Read(S[1])`. For the assignment the
  state is read at the token after `:=` (1.3.6). dcc64 and dcc32 37.0, 2026-11-28 (PasTree local/warnings/probe-b3 s08, p03).
- ⚠️ *`S.Chars[i]` (the record-helper property, §7.4.1) is a separate, ALWAYS
  0-based, read-only path — unaffected by `{$ZEROBASEDSTRINGS}`.* `S[1]` under
  the default directive and `S.Chars[0]` name the same character; flip
  `{$ZEROBASEDSTRINGS ON}` and `S[0]` now names it too, but `S.Chars[0]` still
  does — it never moves. Do not let a bounds/index layer that tracks the
  directive for `S[i]` also apply it to `.Chars[i]`; the two indexing paths are
  independent. See §7.4.1 for the read-only confirmation.

---

## 7.3 String operations

### 7.3.1 Concatenation, comparison, copy-on-write

| | |
|---|---|
| **Introduced** | Pascal/D1 |
| **Deprecated** | — |
| **Status** | ✅ Current |

`+` concatenates; relational operators compare ordinally; assignment shares the
buffer (reference-counted) until mutated (copy-on-write).

**Semantics & parsing notes**

- These are the operator semantics from ch.04 §4.7 applied to managed strings.
- *Copy-on-write* means writing through an index uniquifies the buffer — a runtime
  behaviour, transparent to the parser.
- ⚠️ *`SetLength` on `string` does NOT zero-fill new characters* — the opposite
  of the dynamic-array guarantee (§8.2.1). Growing a string's length can expose
  leftover heap garbage in the newly-added positions. Confirmed (dcc-verified,
  dcc32 37.0): after freeing a 50-char buffer (dropping its last reference,
  `S := ''`) to dirty the allocator, then `S := 'AB'; SetLength(S, 20)`, the
  bytes beyond the original 2 characters were **not** reliably zero — one
  position read back `90` (`'Z'`, a leftover byte from the freed buffer)
  rather than `0`. Code that needs zeroed character storage after `SetLength`
  must zero it explicitly (e.g. `FillChar`) — do not port the array guarantee
  over to strings.
- ⚠️ *A `const string` parameter is NOT reference-counted — it borrows the
  caller's buffer without taking a reference, which can dangle.* Unlike a
  by-value `string` parameter (which increments the buffer's ref-count for the
  duration of the call, so the buffer survives even if the caller reassigns its
  variable), a `const` (and likewise `var` / `const [ref]`) `string` parameter
  is passed as a raw pointer to the caller's existing data with no ref-count
  bump. If the callee calls back into code that reassigns/frees the caller's
  original variable — dropping what was, for a `const` parameter, the buffer's
  *only* counted reference — the buffer can be freed while the `const`
  parameter still refers to it. Reproduced as an outright crash (dcc-verified,
  dcc32 37.0): a `procedure TestConst(const S: string)` captures `PChar(S)`,
  then calls a helper that reassigns the caller's global string variable
  (dropping the last other reference to `S`'s buffer) and churns the allocator
  with a burst of same-size allocations; the very next use of `S` inside
  `TestConst` raises `EInvalidPointer: Invalid pointer operation`. The same
  test with the parameter changed to plain `S: string` (by value) does **not**
  crash — the callee's own copy kept its own reference alive throughout. This
  is a genuine language-level hazard, not merely a book claim: `const string`
  buys performance (no ref-count traffic) at the cost of the callee being
  unable to outlive a caller-side mutation during the call.

### 7.3.2 Implicit conversions between string, character and `PChar` types

| | |
|---|---|
| **Introduced** | Delphi 2009 (the Unicode string family and its warnings) |
| **Deprecated** | - |
| **Status** | ✅ Current |

Assignment between the string kinds converts implicitly, with a warning when
the code page changes; the character and pointer types are stricter.

**Semantics & parsing notes**

- *Assignment matrix* (`:=`, likewise a value argument; dcc64 37.0):

  | target := source | verdict |
  |---|---|
  | `AnsiString`, `RawByteString`, `ShortString` := `string` | `W1058 Implicit string cast with potential data loss from 'string' to 'AnsiString'` |
  | `string` := `AnsiString` / `UTF8String` / `ShortString` | `W1057 Implicit string cast from 'AnsiString' to 'string'` |
  | `UTF8String` := `string` | `W1057` (no data loss: UTF-8 holds every code point) |
  | `AnsiString` := `UTF8String` | both: `W1057` to `string`, then `W1058` to `AnsiString` - the conversion goes THROUGH `string` |
  | `WideString` := `string`, `string` := `WideString` | silent |
  | `string` := `PChar`; `AnsiString` := `PChar` | silent; `W1058` (from `PWideChar`) |
  | `PChar` := `string`; `PAnsiChar` := `AnsiString` | `E2010 Incompatible types: 'PWideChar' and 'string'` - only a cast converts |
  | `PChar` / `PAnsiChar` := a literal | silent: a literal is a null-terminated constant |
  | `PAnsiChar(S)` of a `string` | `W1044 Suspicious typecast of string to PAnsiChar` |
  | `string` := `Char`; `string` := `AnsiChar` | silent; `W1057 Implicit string cast from 'AnsiChar' to 'string'` |
  | `Char` := `string`, `Char` := `'ab'` | `E2010 Incompatible types: 'Char' and 'string'` |
  | `AnsiChar` := `Char`, `Char` := `AnsiChar` (variables) | `E2010 Incompatible types: 'AnsiChar' and 'Char'` - two character VARIABLES never convert; a one-character constant fits either |
  | `string[5]` := a longer literal | `W1014 String constant truncated to fit STRING[5]` |
  | `string` := a static array of `AnsiChar`; `AnsiString` := a static array of `Char` | `W1057 Implicit string cast from 'AnsiChar' to 'string'`; `W1058 ... from 'Char' to 'AnsiString'` - an array is named by its character |
  | `ShortString` := `PChar` | silent (a `Char` is `W1058 ... from 'string' to 'ShortString'`) |

- A `var` parameter takes none of these: `AnsiString` for `var S: string` is
  `E2033` (6.2.2).
- Which of these conversions an overload set prefers - string over
  WideString over Variant over the Ansi kinds for a Unicode value, the
  Ansi kinds first for an Ansi one, PChar after WideString for a literal -
  is ranked in 6.3.1 (*Numbers, Variant and strings*).
- *For a checker:* the W1057/W1058 pair is the code-page change, so it is
  decided by the two types alone (never by a variable's value); none of the
  string-to-string rows above is an error, while every character or pointer
  mismatch above is a hard `E2010`. The bullets below are the whole rule.
- ⚠️ *W1057 / W1058, the rule.* Every value and every target is one of these
  classes: **Unicode** - `string` / `UnicodeString`, `WideString`, `Char`,
  `PChar`, a static array of `Char`; **1-byte** - a long string with a code
  page (`AnsiString`, a `type AnsiString(N)`, `UTF8String`,
  `RawByteString`, a distinct `type AnsiString`), a short string
  (`ShortString`, `string[N]`), `AnsiChar`, `PAnsiChar`, a static array of
  `AnsiChar`; a `Variant` / `OleVariant`. A conversion of a VALUE (not a
  constant - below) is reported so:

  | target | source | rows |
  |---|---|---|
  | `string`, `WideString` | any 1-byte class | `W1057 from '<source>' to 'string'` (`'WideString'`) |
  | a long 1-byte string | a Unicode class, a Variant | `W1058 from '<source>' to '<target>'`; `W1057` when the target's code page is UTF-8 (65001) |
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
  code page, both ways. A tool that knows no code page must take the
  system's, as dcc does.
  **The names.** A source is named by its own type - an alias by the type it
  names (`TMyAnsi = AnsiString`: `'AnsiString'`), a distinct type by its own
  name (`TS5 = string[5]`: `'TS5'`, `type string`: `'TDS'`, a character
  subrange `'TSub'`), with its unit when another unit declares it
  (`'NU.TUnitAnsi'`; System's never), a `string[N]` written in place
  `'ShortString'`, `UnicodeString` `'string'`, `PChar` `'PWideChar'`,
  `WideChar` `'Char'`, a static array of Char `'Char'` and of AnsiChar
  `'AnsiChar'`. A TARGET is named by its kind where that is Unicode or
  short - `'string'` (a `type string` too), `'WideString'`,
  `'ShortString'` (a `TS5` too) - and by its own name where it is a long
  1-byte string (`'TCy'`, `'NU.TUnitCy'`, `'UTF8String'`).
  **The sites** all share the one matrix: an assignment, a value or `const`
  argument (a `var` / `out` one converts nothing - E2033), an element of a
  `[...]` for an open array (each element; `array of const` and `array of
  Variant` take theirs as they are), a function's `Result :=` and
  `Exit(V)`, a typed constant, an initialized variable, a field of a
  constant record or array, a default parameter value, an inline `var X: T
  := V`, a property written or read, a for-in element (`for U in
  TArray<AnsiString>`; `for U in A` is `'AnsiChar' to 'string'`), a generic
  instance's members by its arguments (`TList<AnsiString>.Add(U)`), an
  argument of an indexed property, and the leg of a user conversion
  (`RA := U` through `Implicit(const S: AnsiString)`). An overloaded call
  reports the conversions of the CHOSEN overload alone (6.3.1).
  **Operators** - 4.7. **Position** - 1.3.6: the row stands at the token after
  the converted expression, and the state is read there.
  dcc64 and dcc32 37.0, 2026-11-28 (PasTree local/warnings/probe-b3: mx/assign, valarg,
  constarg, openarr, result, exit, inl, tconst, defpar - 484 pairs each, one
  matrix; n01, s01 - s06, c01, p01, p02; the client-free library units of
  gate-b3/real).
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
  | a `string[N]` | longer than N | `W1014 String constant truncated to fit STRING[N]` (7.1.3) |

  A `#` escape in `#$80..#$FF` is an **AnsiChar** of the compiler code page
  (under `{$HIGHCHARUNICODE ON}` a WideChar, and then narrowed like any
  other): alone it is its byte in every 1-byte target (`TCy := #$E9` is
  silent), in a literal of two characters or more it is read through the
  compiler code page (`TCy := 'a'#$E9` under 1252: W1058 + W1062). In a
  **multi-byte** compiler code page (`--codepage:65001`, 932) such a
  constant that is no text of it - a lone lead byte, `#$E9` - stays 1-byte:
  `U := #$E9` is `W1057 from 'AnsiChar' to 'string'`, `C := #$E9`
  `W1063 Widening given AnsiChar constant (#$E9) to WideChar lost
  information`, a Char array `W1064 Widening given AnsiString constant lost
  information`; in a single-byte code page neither is ever said. A typed
  constant (`const K: AnsiString = 'x'`) and a `resourcestring` are
  variables of their type for all of this. dcc64 and dcc32 37.0, 2026-11-28 (PasTree local/warnings/probe-b3: mx/lit, litarg, tconst, ivar, defpar under code pages
  1252, 1251, 932, 65001 and `{$HIGHCHARUNICODE ON}`; r01, r04, s06, s07).
- dcc64 37.0, 2026-10-30 (spec audit g3, local/probe-park/spec-audit/g3
  StrConv.dpr).

---

## 7.4 String (record) helpers

### 7.4.1 `string` intrinsic helper methods

| | |
|---|---|
| **Introduced** | Delphi XE3 (record helper for `string`) |
| **Deprecated** | — |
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
- *Parser impact:* `S.Method` is an ordinary `Designator` member access; the
  resolver routes it to the helper.
- ⚠️ *`S.Chars[i]` is a read-only, unconditionally 0-based property* of the
  helper (`TStringHelper.GetChars`, a getter-only property — there is no
  setter). Confirmed both halves (dcc-verified, dcc32 37.0): `S := 'ABC';
  S.Chars[0]` reads `'A'` regardless of whether `{$ZEROBASEDSTRINGS}` is `ON`
  or `OFF` at that point (contrast §7.2.1's directive-sensitive `S[i]`), and
  `S.Chars[0] := 'X'` is rejected with `E2129 Cannot assign to a read-only
  property` — there is no mutation path through `.Chars`.
- ⚠️ *`string.Create(...)` / `string.Copy(...)` pseudo-constructors* exist,
  parallel to the dynamic-array `T.Create(...)` pattern (§8.2.3) — but unlike
  that array form, these are **not** compiler-synthesised magic. They are
  ordinary `class function ... static` members of `TStringHelper`
  (`Create(C: Char; Count: Integer): string`, `Create(const Value: array of
  Char...)`, `Copy(const Str: string): string`), so — like `.Chars` above and
  every other helper method — they only resolve when `System.SysUtils` (where
  `TStringHelper` lives) is in scope; without it, `string.Create(...)` is
  `E2671 Record, object, class type, or type helper required`, the exact
  error a bare `string.Create` gets with no helper active at all. Confirmed
  with `System.SysUtils` in `uses` (dcc-verified, dcc32 37.0):
  `string.Create('X', 5)` yields `'XXXXX'` (5 copies of the character);
  `string.Copy(S1)` yields a value equal to `S1` (`S1 = S2` is `True`) — the
  book's point being it forces a genuine copy rather than an aliasing
  assignment, though since `string` assignment is already copy-on-write, this
  mainly documents intent at the call site rather than changing observable
  behaviour before the first write.
