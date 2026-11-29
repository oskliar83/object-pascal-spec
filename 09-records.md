# 09 — Records

Records: value-type aggregates that have grown methods, properties, operator
overloading, and (since 10.4) custom managed lifetime. This chapter holds the
**operator-overloading declaration** syntax referenced from ch.04, and the
**managed-record** operators.

Shared productions (`TypeRef`, `ConstExpr`, field/method decls) → [Appendix
B](B-lexical-grammar.md); method bodies follow [ch.06](06-routines.md).

## Chapter grammar umbrella

```ebnf
RecordType  = [ "packed" ] "record"
                [ FieldList ]
                { RecordMember }
                [ VariantPart ]
              "end" ;
FieldList   = FieldDecl { ";" FieldDecl } [ ";" ] ;
FieldDecl   = IdentList ":" TypeRef ;
RecordMember = MethodDecl | PropertyDecl | ConstDecl | TypeDecl
             | ClassVarDecl | OperatorDecl | Visibility ;
Visibility  = [ "strict" ] "private" | "public" ;   (* records: private/public only, 9.2.1 *)
```

---

## 9.1 Record types

### 9.1.1 Simple records

| | |
|---|---|
| **Introduced** | Pascal (pre-1995) |
| **Deprecated** | — |
| **Status** | ✅ Current |

A value-type aggregate of named fields.

**Example**

```pascal
type
  TPoint = record
    X, Y: Integer;
  end;
```

**Semantics & parsing notes**

- *Value semantics:* assignment copies all fields; no reference counting (unless it
  contains managed fields, which are individually managed).
- ⚠️ *Local (stack) record variables are NOT zero-initialized — unlike globals.*
  A global/unit-level record variable's fields read as zero before any
  assignment, because static/BSS storage is zero-filled by the loader. A
  **local** record variable has no such guarantee: its fields hold whatever was
  last on that stack slot. Confirmed (dcc-verified, dcc32 37.0): a global
  `TRec` read before assignment shows `0` for every field; a local `TRec` in a
  procedure called right after another procedure that fills its own same-shaped
  local with `$7F7F7F7F` reads back `2139062143` (`$7F7F7F7F`) for every
  field — genuine leftover garbage, not a fluke of a "clean" stack. A semantic
  layer must not assume a local record reads as zero pre-assignment; only a
  record with a managed `Initialize` operator (§9.4.1) gets a real init
  guarantee on the stack.
- ⚠️ *A record type may be ANONYMOUS* — written directly in a declaration's type
  slot instead of being named, most often as an array element:

  ```pascal
  const
    TAB: packed array[0..1] of record
      offset, minimum: Cardinal;
    end = ((offset: 0; minimum: 16), (offset: 32; minimum: 48));
  ```

  Its fields are ordinary members: `with TAB[I] do offset` resolves. The
  awkward part is for a semantic layer — a type with no name cannot be
  identified by name, so an implementation that keys types by `(unit, symbol)`
  needs a SYNTHETIC symbol created where the inline type is collected. Giving it
  only a member scope is not enough: everything that answers "what type is this
  expression?" answers with a symbol, and without one the array's element type
  simply does not exist. The synthetic symbol must stay unnamed and unbound, so
  nothing can resolve to it or be shadowed by it.
- ⚠️ *A field missing its `;` before the next one is an error, not a run-on.*
  The `;` may only be left out before the `end` (`A: Integer end`); in
  `A: Integer` NEWLINE `B: Integer;` dcc reads `B` where a hint directive may
  stand after the type and reports `E1030 Invalid compiler directive: 'B'` - in
  a record, a class and a `var` section alike (dcc64 37.0, probed 2026-10-10).
  A parser recovering from it keeps `B` as the next field.
- *AST:* `RecordType { fields[], members[], variantPart? }`.

### 9.1.2 `packed` records & alignment

| | |
|---|---|
| **Introduced** | `packed` Pascal; `{$ALIGN n}` Delphi-early |
| **Deprecated** | — |
| **Status** | ✅ Current |

`packed` removes field padding; `{$ALIGN}`/`{$A}` controls field alignment.

**Semantics & parsing notes**

- `packed` is a **reserved word** prefix. Alignment affects layout/`SizeOf`, not
  parsing — but record-compatibility for interop depends on it.
- ⚠️ *Where `packed` may stand* (dcc-verified, dcc64 37.0, 2026-09-30):
  before `record`, `array` (static and dynamic), `set of`, `file` (typed
  and untyped), `class` (a forward `packed class;` and `packed class of T`
  too) and `object` - as a declared type, a variable's, a field's, a typed
  constant's or an inline variable's type, and as an array's or a file's
  element type. Before anything else it is `E2006 PACKED not allowed
  here`: a type name (`packed TR`, `packed Integer`), `^T`, an enumeration,
  a subrange (also as a set's base, `set of packed 0..3`), `string` and
  `string[N]`, `interface`, a procedural type, a record helper, and a second
  `packed`. In a parameter's type it is `E2029 Identifier expected`, and
  after a distinct alias's `type` (`T = type packed record`) too. It comes
  before `class`, never after its modifiers: `packed class sealed`
  compiles, `class sealed packed` is E2029.
- ⚠️ *Semi-documented `end align N` clause:* a record may end with
  `end align 16;` — the RTL ships it with a conditional operand:
  `end align {$IFDEF CPU64BITS} 16 {$ELSE} 8 {$ENDIF};`
  (System.SysUtils.pas). The operand is a constant expression; a parser must
  accept `align` (contextual word) after the closing `end`.
  It SETS the record's own alignment to N (dcc64 37.0, probed 2026-10-10,
  `probe-b18` P3): with `const CAl = 16`, `record A: Byte; end align CAl` is
  16 bytes; it lowers as well as raises - `record A: Int64; end align 4`
  placed after a `Byte` in an outer record starts at offset 4 (the outer
  record is 12); and it is ignored under `packed` (`packed record A: Byte;
  end align 16` is 1). The operand comes AFTER the member list: a tool that
  reads a record's children must not take a trailing name there for a
  heritage entry (only an `object`'s or `class`'s `( ... )` before the
  members is one).
- ⚠️ *The layout rule itself,* needed by anything that answers
  `{$IF SizeOf(TRec) = N}` (1.3.2) without compiling. Three steps:

  1. each field starts at the next offset that is a multiple of
     `Min(the field's own alignment, the current CAP)`;
  2. the record's **own alignment** is the largest cap-clipped field
     alignment it contains;
  3. the record's `SizeOf` is the running offset rounded **up** to that own
     alignment — so trailing padding is real
     (`record A: Integer; B: Byte; end` is 8, not 5);
  4. an `end align N` clause REPLACES the own alignment of step 2 with N,
     raising or lowering it, before step 3 rounds - unless the record is
     `packed`, which wins (its own alignment stays 1). N is one of 1, 2, 4,
     8 or 16: `end align 32` is `E2573 Illegal value for the ALIGN directive
     (valid for one of 1, 2, 4, 8 or 16)`. Under `{$A8}` on Win64: `record
     A: Byte; end align 16` is 16, three Bytes `end align 2` are 4, `record
     A: Int64; end align 4` and `end align 1` stay 8 (no field is cut), and
     `packed record A: Byte; end align 8` is 1. Nested, such a record is
     placed by step 1 like any field, at `Min(N, the outer cap)`: the align-4
     Int64 record after a Byte sits at offset 4 (the outer record is 12),
     the align-16 Byte record after a Byte at offset 8 (the outer record is
     24). dcc64 37.0, 2026-10-31 (PasTree audit E1-47,
     local/probe-park/specfu/E1-47 Al.dpr prints `16 8 24 1 4 12 4 8 8`,
     A32.dpr).

  A scalar's alignment is `Min(its size, 8)`. `Extended` is the one type where
  size and alignment differ: 10 bytes on Win32, aligned to 8, so
  `record A: Byte; B: Extended; end` is 24. A nested record contributes **its
  own** alignment, not its size, and that alignment was fixed at ITS
  declaration site — a 9-byte `$A1` record inside an `$A8` record sits at
  offset 1, giving 10.

  No type reaches 2 GB: a size of `High(Integer)` bytes is the largest, on
  dcc64 as on dcc32. `array[0..$7FFFFFFE] of Byte` compiles,
  `array[0..$7FFFFFFF] of Byte` and a record of two `array[0..$3FFFFFFF] of
  Byte` fields (exactly 2^31) are `E2100 Data type too large: exceeds 2 GB`.
  So a layout walk can keep its running offset in an `Integer` once it
  refuses any step that would pass `High(Integer)` - such a type does not
  exist to be measured.
- ⚠️ *The alignment CAP is a ceiling, not a forced alignment, and it is
  positional.* `{$A1|2|4|8|16}`, the long `{$ALIGN 1|2|4|8|16}`, and
  `{$A-}`/`{$A+}` (= 1 and 8) all set it, and a unit routinely brackets one
  type with it, so the value that matters is the one in effect **at the
  record's declaration**, not at the end of the file. `packed` is a cap of 1
  for that record only. Precisely, it is the cap in effect just AFTER
  `record`: under `{$A8}`, `record {$A1} A: Byte; B: Integer; end` is 5, and
  so is `{$A1} record ...`, while a directive further into the body changes
  nothing - `record A: Byte; {$A1} B: Integer; end` is 8, and `record
  {$A1} procedure M; {$A8} var A: Byte; B: Integer; end` is 5: such a
  directive takes effect for the declarations after the record (dcc64 37.0,
  2026-10-14, PasTree local/probe-b60 P1). Re-probed: `record procedure M;
  {$A1} var A: Byte; B: Integer; end` is 8, and `{$A1} record {$A8} A:
  Byte; B: Integer; end` is 8 - a directive between `record` and the first
  member decides, in either direction (dcc64 37.0, 2026-10-31, PasTree audit
  E1-47, local/probe-park/specfu/E1-47 A5.dpr prints `5 8 8 8`).

  Because no builtin's natural alignment exceeds 8, `{$ALIGN 16}` produces
  layouts identical to `{$ALIGN 8}` — it raises a ceiling nothing reaches.
  Only 4, 2 and 1 change anything. `{$ALIGN 32}` is **not** valid (E1030);
  FastMM4 ships one, but inside an `{$IFDEF FPC}` branch.

  Measured for `record A: Byte; B: Int64; end`: cap 16 or 8 → 16, cap 4 → 12,
  cap 2 → 10, cap 1 or `packed` → 9. (All of 9.1.2's numbers here come from
  compiling ~56 record and type shapes for Win32 and Win64 and printing
  `SizeOf` at run time.)
- ⚠️ *What each field kind contributes,* since alignment is **not** derivable
  from size:

  | field type | size | alignment |
  |---|---|---|
  | a scalar | its own | `Min(size, 8)` |
  | `Extended` | 10 (Win32) / 8 (Win64 and the ARM targets) / **16 (OSX64)** | 8; **16 on OSX64** (`record A: Byte; E: Extended end` is 32 there - dccosx64 37.0, 2026-10-12) |
  | `LongInt`, `LongWord` | 4; **8 on the 64-bit POSIX targets** (OSX64, OSXARM64, iOS, Android64) | its size |
  | `Text`, `TextFile` (`TTextRec`) | 730 (32-bit) / 754 (64-bit) | pointer (`record A: Byte; T: TextFile end` is 736 / 768) |
  | `string`, `AnsiString`, `WideString`, a dynamic array, an interface, a **class reference**, `PChar` | 1 pointer | pointer |
  | `ShortString` | 256 | **1** |
  | `string[N]` | N+1 | 1 |
  | `Variant` / `OleVariant` | 16 (Win32) / 24 (Win64) | **8 on both** |
  | a procedural type | 1 pointer | pointer |
  | `procedure … of object` | 2 pointers | `Min(size, 8)` — **8 on Win32** |
  | a static array | element size × ∏ dimensions | its **element's** |
  | a subrange | 1, 2 or 4 — smallest that fits the range | = its size |
  | a **character** subrange (`'a'..'z'`, `#0..#127`) | **2** whatever the range | **1** when both bounds are character literals (`record B: Byte; L: 'a'..'z' end` is 3), 2 otherwise (`Low(Char)..High(Char)`) |
  | a set of characters (`set of 'a'..'c'`, `set of Char`) | **32** whatever the range - the base is reduced to a byte char (W1050, 2.4.1) | 1 |
  | a nested record | its own | its own, fixed at ITS declaration |

  A field's type is the one its name resolves to where the record is
  declared (3.3.2): a record in the interface whose field names a used
  unit's `TFoo = Byte` is laid out with it although the implementation
  declares a `TFoo = Int64` below, and a declaration in scope hides a
  builtin of the same name - with `Text = Byte` and `Single = Word` in the
  unit, `record A: Byte; T: Text end` is 2 and `record A: Byte; S: Single
  end` 4. (Character subranges, sets, the cap and these two: dcc64 37.0,
  2026-10-14, PasTree local/probe-b60 P1-P3.) The name resolves in the
  record's REAL scope, 3.3.2's order (dcc64 37.0, 2026-11-13, PasTree
  local/probe-cov-preproc L1, L2): a type of a USED unit named like a
  builtin wins over the builtin, System being searched after every used
  unit (`Single = Word` and `Text = Byte` in a used unit make the same two
  records 4 and 2); a routine's local type wins over the unit's (`TLoc =
  Byte` at unit level, `type TLoc = Int64; TRL = record A: Byte; L: TLoc
  end` in a routine: `SizeOf(TRL) = 16` there); a nested type of an
  ANCESTOR is in scope in a descendant's nested record (`TDer =
  class(TBase) type TR = record A: Byte; N: TN end; end` with `TBase = class
  type TN = Int64; end`: 16; an object's ancestor the same). `SizeOf` of an
  instantiation takes a qualified head (`SizeOf(ULB.TPair<Byte, Byte>) = 2`)
  and a nested instantiation among its actuals (`SizeOf(TPair<Byte,
  TPair<Byte, Int64>>) = 24`).

  Two of those rows are traps. `ShortString` is 256 bytes but byte-aligned, so
  `record A: Byte; S: ShortString; end` is **257** — clipping the size to 8
  would give 264. And a method pointer aligns as a scalar of its own size, so
  on Win32 `record A: Byte; M: TSomeMethod; end` is **16**, while the
  hand-written `record A: Byte; M: TMethod; end` — two `Pointer` fields, hence
  alignment 4 — is **12**. Same eight bytes of payload, different alignment.
- ⚠️ *`SizeOf` of a CLASS type is the reference, not the instance* —
  `SizeOf(TObject)` is 4/8. The instance size is `TObject.InstanceSize`.
- ⚠️ *`class var` members contribute neither size nor alignment, and a record
  with no instance fields at all is **0** bytes.* Both matter to a layout
  pass, and the second is a real answer rather than a degenerate one:
  `record class var Q: Integer; end` is 0. Remember that the section RUNS ON
  (15.1.2) — in `record class var Q: Integer; A: Byte; end` the `A` is a class
  var too, so that record is 0 bytes as well, and `TR.A := 2` compiles.
  Even a wide class var aligns nothing: `record A: Byte; class var Q: Int64;
  var B: Byte; end` is **2**.
- ⚠️ *A field's type may be an INLINE anonymous enum* — `record A: Byte;
  F: (r0, r1); end` — sized by the ordinary enum rule (2.2.4) including the
  positional `{$Z}` state, so the same record under `{$Z4}` is 8 rather
  than 2.
- ⚠️ *A set's size is the byte SPAN of its base range — and the rounding is
  platform-dependent.* The span is `Hi div 8 − Lo div 8 + 1`, so the base's
  lower bound matters: `set of 8..15` is **1** byte, `set of 0..8` is **2**.
  While that span still fits in a machine word it is rounded up to a power of
  two; above it, it is exact. So span 3 → 4 everywhere, but spans 5, 6 and 7
  are 5, 6 and 7 on **Win32** and all **8** on **Win64**. `set of Byte` is 32,
  `set of 100..200` is 14, and a set is always **byte-aligned** whatever its
  size (`record A: Byte; S: set of Byte; end` is 33).
- ⚠️ *`file` and `file of T` are the same size whatever `T` is* — they are
  `System.TFileRec` (592 bytes on Win32, 616 on Win64 in 13.x; `Text` /
  `TextFile` are `TTextRec`, 730 / 754). Do not hard-code those: the RTL
  declares both records, and the declaration carries the comment that it "must
  match the size the compiler generates". Both are declared **packed**, so
  laying them out gives an alignment of 1 — but a file VARIABLE is
  **pointer-aligned** anyway (`record A: Byte; F: file of Byte; end` is 596 on
  Win32, not 593). The packing describes the record's own field offsets, not
  where the compiler places a file.

### 9.1.3 Variant records (`case` part)

| | |
|---|---|
| **Introduced** | Pascal (pre-1995) |
| **Deprecated** | — |
| **Status** | ✅ Current |

A record may end with a `case` part: overlapping fields sharing storage (a union),
optionally tagged.

**Grammar**

```ebnf
VariantPart   = "case" [ Ident ":" ] OrdinalType "of" VariantField { ";" VariantField } ;
VariantField  = ConstExpr { "," ConstExpr } ":" "(" [ FieldList ] [ VariantPart ] ")" ;
(* a variant branch may itself end with a nested variant part *)
(* an AttributeGroup may stand before the tag, before each field of a branch
   and before a nested part (19.3.2) *)
```

**Example**

```pascal
type
  TShape = record
    case Kind: (skCircle, skRect) of
      skCircle: (Radius: Double);
      skRect:   (W, H: Double);
  end;
```

**Semantics & parsing notes**

- ⚠️ *Distinct grammar from a `case` statement* — the variants list field groups in
  parentheses, not statements. The leading token is `case` inside a record body
  (vs. statement context). The tag field is optional (`case OrdinalType of` with no
  name).
- *Variant labels are constant EXPRESSIONS:* `-1: (A: Integer)`, `1 + 1: (B:
  Byte)` and a parenthesized `(-1): (...)` all compile (dcc64 37.0, probed
  2026-09-26) - a `(` opening a label is no enumerated type, unlike one
  opening a subrange TYPE (2.2.5). A label that is no constant (a
  variable, a type name) is `E2026 Constant expression expected`, one of
  another type than the tag `E2010 Incompatible types: 'Integer' and
  'Char'`, and a value an earlier branch already has `E2027 Duplicate tag
  value` (`0:` twice, a constant `C = 0` after `0:`) - dcc64 37.0,
  2026-11-25, PasTree local/probe-park/sa7-rvar Y1, G2.
  ⚠️ *The labels in full* (dcc64 37.0, 2026-11-25, PasTree
  local/sa8-2026-11 L1-L8), as a case statement's (5.3.2) but with codes
  of their own. One error a label, in this order: `E2026` for a label no
  constant - a variable, a typed constant (`KT: Integer = 3`), a type name
  (`TObject:`), `A + 1` over a variable; `E2010 'Tag' and 'Label'`, the tag
  type first, for one of another type (`'Integer' and 'Char'` for `'a'`,
  `'Integer' and 'Double'` for `1.5`, `'Integer' and 'TE'` for an
  enumeration value or `Low(TE)`, `'TE' and 'Integer'`, `'TE' and 'TE2'`,
  `'TE' and 'Boolean'`, `'Char' and 'string'` for `'bc'`, `'Char' and
  'Integer'` for `65`, `'Boolean' and 'Integer'`, `'Byte' and 'string'`
  for `'y' + 'z'`); `E1012 Constant expression violates subrange bounds`
  for one outside the tag's range (`300`, `-1` for a Byte, `10` for `case
  T: 0..9 of`, `a0` for an enumeration subrange `a1..a2`, `65536` for a
  Word); `E2027` for a value an earlier label of the same part took - in
  the same branch too (`0, 1:` after `0:`), by value (`K = 1`, `Ord('a')`
  after `97`, `Integer(5)` after `5`, `TE(1)` after `e1`), and not across
  a nested part, whose values are its own. A cast and an intrinsic dcc
  folds are constants (`Ord('a'):`, `SizeOf(Integer):`, `High(Byte):`).
  ⚠️ Probed further (dcc64 37.0, 2026-11-26, PasTree local/sa9-2026-11
  L9, L10): a cast to an enumeration or a subrange keeps its argument's
  value - `TE(1)` after `e1` and `e2` after `TE(2)` are E2027, `TE(5)` is
  E1012 for `(e0, e1, e2)`, `1` after `TS(1)` is E2027 for `TS = 1..5`,
  `e1` after `TES(1)` for `TES = e1..e2`; a cast to a whole
  integer type cuts (`Byte(300)` then `44` E2027, `Byte(256)` then `0`).
  A tag of an INLINE subrange type has the range its bounds give, as a
  named one: `4` and `-1` are E1012 for `case T: 0..3 of`, `e0` for `case
  T: e1..e2 of`, `'d'` for `case T: 'a'..'c' of` (whose labels are Chars:
  `1:` is `E2010 'Char' and 'Integer'`).
  - *What a refused label leaves:* dcc goes on with the value 0 for one it
    refused as E2026 or E2010 (`'bc':` then `#0:` is E2027; `A:` then `0:`
    too); an E1012 one of a whole 1- or 2-byte integer type keeps its value
    cut to the type (`300:` then `44:` for a Byte, `200:` then `-56:` for a
    ShortInt, `65536:` then `0:` for a Word), one of a subrange keeps
    nothing (`10:` twice for `0..9` is E1012 twice).
  - *A 32- or 64-bit tag:* the labels are kept on 32 bits. An Int64 or a
    64-bit NativeInt tag takes Integer's range (`$80000000:` and
    `$FFFFFFFF:` are E1012, kept as `-2147483648` and `-1`, so a later
    `-2147483648:` is E2027); a Cardinal or UInt64 tag refuses `-1` and
    `$80000000` (E1012) but a later `$FFFFFFFF:` after `-1:` is E2027 -
    dcc's own reading, which a checker need not follow past Integer's
    range.
  - *Where:* each error stands at the token after the label (the `,` or
    the `:`), which shows when a label ends a line (`0` NEWLINE `: (...)`
    reports on the `:`'s line).
  - A label is no range: `0..3:` is a syntax error (`E2029 '=' expected
    but ')' found` after an E2027 for its `0`), and so is an anonymous
    subrange tag (`case 0..9 of` is `E2029 Identifier expected but number
    found`) - a NAMED one (`case T: 0..9 of`) compiles. An AnsiChar tag
    takes `#$263A:` with `W1061`.
- ⚠️ *A named tag is a REAL FIELD, not an annotation on the type.* `case Tag:
  T of` **declares** `Tag` as an ordinary field of the record: it occupies
  storage and is freely readable and assignable (`R.Tag := 1`). dcc-verified
  both ways — the assignment compiles, and naming the tag grows `SizeOf` by
  the tag type's width (12 vs 8 for the same record with an anonymous `case
  Integer of`). A semantic layer must therefore DECLARE the name; treating it
  as a reference makes it read as an undeclared identifier (real bug, found
  on `System.Curl.pas`'s `case data: Integer of` and 7 more RTL tag names,
  one of them an *escaped* reserved word: `case &type: POINTER_INPUT_TYPE of`
  in `Winapi.Windows`).
- ⚠️ *Whether the tag is named cannot be decided from the node kind* — an
  anonymous `case Integer of` also leads with a plain identifier (the type
  name). The `:` after it is the only discriminator.
- ⚠️ *The tag type is a full `OrdinalType`, not merely a type NAME:* besides a
  named reference it may be an **inline anonymous enum** — as in the example
  above, `case Kind: (skCircle, skRect) of` — or a **subrange** (`case Tag:
  0..9 of`). A parser that accepts only a type name here fails on the `(` and
  then desynchronises: the branch LABELS get read as field names and
  `(Radius: Double)` as an enum type.
- ⚠️ *The grammar takes ANY type there; the check comes later, at the labels*
  (dcc64 37.0, probed 2026-09-28): `case T: Double of 0: (...)` and `case S:
  set of Byte of [1]: (...)` compile (the set tag is a real 32-byte field),
  `case A: array[0..1] of Byte of 0:` is E2010 at the label, and a pointer,
  file, string or procedural tag crashes the compiler (F2084 internal error).
  So an `of` inside the tag type is no end of it: `set of Byte of` is one tag
  type and its `of`. A `(` opening it is an enum, as everywhere a type starts
  (`case T: (1)..(5) of` is E2029).
- *Line breaks do not matter:* `case` NEWLINE `Tag: Byte of`, and even `Tag`
  NEWLINE `: Byte`, is the tag. A variant part has at least one branch
  (`case T: Byte of end` is E2029), so a valid one always has a branch label's
  `:` at depth 0 after the tag type's `of` and before any `;` or `end` - the
  lookahead that tells a tag from a field typed below an unfinished `case`
  (`case` NEWLINE `Reserve: array[0..3] of Byte;` reaches its `;` first).
- ⚠️ *The variant part is LAST, and nothing managed may stand in it.* A
  field after the part (`case Integer of 0: (I: Integer); A: Integer; end`)
  is read as a further branch label: `E2003 Undeclared identifier: 'A'`.
  ⚠️ Probed further (dcc64 37.0, 2026-11-20, PasTree local/probe-park/sa2-decl
  V1-V6): the branch then lacks its `(`, and the second error lands on the
  record's `end`, by what the branch still wants there: `A: Integer;` then
  `end` is `E2029 Type expected but 'END' found`; more fields after it
  (`A: Integer; B: Byte; end`) give `')' expected but 'END' found`; no `;`
  (`A: Integer end`) `',' or ':' expected but 'END' found`, and a `string`
  type (`A: string;`, `A, B: string;`) `')' expected but 'END' found`.
  ⚠️ The line's own errors, probed further (dcc64 37.0, 2026-11-25,
  PasTree local/probe-park/sa7-rvar V1-V17, W1-W7, X1-X8, Z1-Z7, T1-T9,
  U1-U2): its names up to the `:` are LABELS, constant expressions looked
  up from where the record is declared - its own fields, the tag among
  them, are not in scope (`case A: Integer of ... A: Integer;` is `E2003
  Undeclared identifier: 'A'`, and no E2004 against the tag). dcc raises,
  in source order, E2003 at each undeclared label (a variable is `E2026
  Constant expression expected`, a constant of another type E2010, like
  any branch label), `E2029 '(' expected but identifier 'Integer' found`
  at the token after the `:`, and - where the type ends in a name
  (`Integer`, `^Integer`, `set of Byte`, `TObject`) and a `;` follows -
  `E2029 ',' or ':' expected but ';' found` at that `;`. It SHOWS each
  only when the last error shown stands on another line or more than 10
  columns before it - the general rule below. So `A: Integer;` with `A`
  undeclared is the E2003 alone (the `;` is 10 columns on), `A: Integer ;`
  and `A, B: Integer;` add the `;` error, `A, B, C, D: Integer;` the `(`
  error instead (12 columns on), `A, 1, 2, 3, B: Integer;` a second E2003;
  with `const A = 1`, `A: Integer;` is the `(` error alone. The fields of
  the line declare nothing - no E2004, no E2154 for `A: string;` - and
  their types are not resolved (`A: TTypo;` is E2003 at `A` alone).
  ⚠️ The labels of such a line are judged as the part's own, with its
  values (dcc64 37.0, 2026-11-26, PasTree local/sa9-2026-11 S1-S14), each
  error at the token after the label and under the 10 columns: after `0:
  (...)`, `A: Integer;` with `const A = 0` is `E2027` alone (the `(` error
  two columns on is dropped), `X: Integer;` for a variable `E2026`, `C:
  Integer;` for a Char constant `E2010 'Integer' and 'Char'`, `A:
  Integer;` with `const A = 300` under a Byte tag `E1012` - and so under
  an inline subrange tag (`case T: 0..3 of` with `A = 7`); `A, B:
  Integer;` with `A` and `B` both 1 is E2027 for `B` (at the `:`), `A, B,
  A: Integer;` E2027 for the second `A`, `A, X:` E2026 for `X`. `C,
  D: Integer;` with `C` a Char constant and `D` undeclared shows the E2010
  (at the `,`), drops D's E2003 and the `(` error, and shows the `;`
  error 12 columns after it.
  ⚠️ *dcc drops an error 10 columns or fewer after the last one it showed
  on the same line*, whatever the errors are: `X := Y + Z;` with all three
  undeclared is one E2003 at `X`; `X1 := Y1 +       Z1;` shows `X1` and
  `Z1` (17 columns apart) but not `Y1`; `P(Q, R);` shows `P` alone
  (sa7-rvar G1). An error on the next line is shown however close its
  column (T4). A label line split over lines (`A` NEWLINE `: Integer;`)
  also shows `E2027 Duplicate tag value` at the `:` - the undeclared
  label's value repeats the `0` branch's - which on one line falls inside
  the 10 columns. Before any branch (`case T: Byte of` NEWLINE `A: Integer;`)
  the same text is one more such label for dcc. Both are also what the
  author types the next field into, so a tolerant tree may keep `A` a
  field, as long as the diagnostics are dcc's.
  A branch field that needs finalization is refused per kind: `E2154 Type
  'string' needs finalization - not allowed in variant record` (also an
  interface, a `Variant`, a dynamic array, a record holding one), and a
  custom managed record (9.4) gets its own code, `E2651 Type 'TM' is
  managed record - not allowed in variant record`. A class reference is
  fine (`0: (O: TObject)`). dcc64 37.0, 2026-10-30 (spec audit g4,
  local/probe-park/spec-audit/g4 RVar.dpr, RVar2.dpr, RVar3.dpr).
  Probed further (dcc64 37.0, 2026-11-21, PasTree
  local/probe-park/sa4-records C1, C2), one report per field declaration
  (`0: (A, B: string)` is one), at its line, at every nesting depth:
  - E2651 wins wherever a custom managed record is reached: a record
    holding one as a field (`THM = record M: TM end`; with a `string`
    beside it, before or after), and an array of either, names that
    record (`array[0..1] of TM` is 'TM').
  - The type NAMED in E2154 is found by digging: a static array, inline or
    named (`TStrs = array[0..1] of string`, nested `array[..] of
    array[..] of string`), names its innermost element ('string', a
    record 'TH'); an inline `record S: string; end` names its field's
    type ('string'); anything else is named as written - a named record
    holding a string ('TH'), 'TArray<Integer>', 'array of Integer',
    'WideString', 'AnsiString', 'OleVariant', a `reference to` type
    ('TRef').
  - Not refused: `[unsafe] U: IInterface` (not counted, as 20.3.1 has it
    for managedness), a method pointer, `ShortString`, `PChar`, a
    `TClass`.
  - A generic record's field of an unconstrained parameter `T` is
    `E2569 Type parameter 'T' may need finalization - not allowed in
    variant record. Consider using RECORD constraint`, at the declaration
    (16.4.1's family).
- Branch fields belong to the **enclosing record**, not to a sub-scope — every
  branch's fields, at every nesting depth, are members of the same record and
  must collect into its one member scope.
- All variant branches **overlay the same memory** (a union); no runtime checking.
- ⚠️ *The layout rules,* measured by printing real field OFFSETS (inferring
  them from `SizeOf` alone is not enough to separate these three):

  1. a NAMED tag is placed with **its own** alignment but does **not** raise
     the record's alignment. `record A: Byte; case T: Int64 of 0: (X: Byte); end`
     puts `T` at 8 and `X` at 16 and is **17** bytes — an odd size, so nothing
     rounded it. An anonymous tag occupies nothing at all.
  2. every branch starts at the **same** offset, aligned to the largest
     alignment among the fields declared **directly at that level** — a nested
     variant's fields do not count. That is the whole difference between
     `case … of 0: (P: Byte; Q: Int64)` — both at one level, so the part starts
     at 8 and the record is 24 — and
     `case … of 0: (X: Byte; case … of 0: (Q: Int64))`, where `X` alone is at
     this level, so the part starts at 1, the NESTED part starts at 8, and the
     record is 16.
  3. the part's extent is the furthest any branch reaches, and the record's
     size is then rounded up to its own alignment as usual.
- *`W1046 Unsafe type '%s'`* (id `UNSAFE_TYPE`, off by default - a leftover
  of the .NET compiler; dcc64 and dcc32 37.0, 2026-11-29,
  local/warnings/probe-b7 n02, p01): with the identifier on, every record
  with a variant part - named, `packed`, generic, a field's or a variable's
  type written in place, in either section of a unit. The name is the
  type's, ``TG`1`` for a generic one by its arity, `<anonymous record>` for
  one written in place. The row stands at the `case`, and the setting is
  read at that token: `{OFF} case {ON}` is silent, off anywhere else is
  not.
- *AST:* `VariantPart { tagField?, tagType, branches: [ { labels[], fields[] } ] }`.

---

## 9.2 Records with methods

### 9.2.1 Methods, properties, class members

| | |
|---|---|
| **Introduced** | Delphi 2006 |
| **Deprecated** | — |
| **Status** | ✅ Current |

Records may declare methods, properties, `class var`/`class` methods, nested
types/constants, and visibility sections — much like classes, but as a value type.

**Example**

```pascal
type
  TVec = record
    X, Y: Double;
    function Length: Double;
    class function Zero: TVec; static;
  end;
```

**Semantics & parsing notes**

- ⚠️ *No inheritance:* records have **no ancestor**, no `virtual`/`override`, and
  visibility is limited to `[strict] private` / `public` (no `protected`/
  `published`). Reject inheritance/virtual on records.
  The section words are still recognised there, so the errors are specific:
  `protected`, `strict protected` and `published` are `E2184 PROTECTED
  section valid only in class types` (`... PUBLISHED section ...`), and
  `strict public` is `E2375 PRIVATE or PROTECTED expected` - `strict` takes
  only `private` or `protected`, in a class too (11.2.1).
- ⚠️ *A class method of a record must be `static`:* `class function Make:
  TR3;` without `static` is `E2398 Class methods in record types must be
  static` (a record has no metaclass to pass as `Self`). A record cannot
  declare a destructor either: `E2465 A record cannot introduce a
  destructor`.
  Probed further (dcc64 37.0, 2026-11-21, PasTree
  local/probe-park/sa4-records B2, B3, E1): `class constructor` and
  `class destructor` compile in a record (generic too), as do `class
  var`, `class property` and `class function F: Integer; static;
  inline;`. A RECORD HELPER (15.3) takes `protected` and `published`
  sections without a word, but its own `class function M: Integer;` is
  E2398 and its constructors follow 9.2.2 (E2394, E2471); a destructor
  there is `E2295 A class helper cannot introduce a destructor`. The
  section errors are at the section word's line; `protected` after a
  `strict private` section is E2184 as anywhere.
- *`const` protects the fields, not the methods:* on a `const R: TR`
  parameter, `R.X := 1` and a write through a property (`R.PX := 1`) are
  `E2064 Left side cannot be assigned to`, but `R.Bump` - a method that
  increments `X` - compiles, and so does `Get.Bump` on a function result.
  Whether the caller sees the change depends on how `const` passed the
  record: the 4-byte `TR` of the probe reached the callee as a copy on
  Win64 - the callee prints 2, the caller still reads 1. A checker must not
  flag the method call.
- dcc64 37.0, 2026-10-30 (spec audit g4, local/probe-park/spec-audit/g4
  RVis.dpr, RVis2.dpr, RCtor.dpr, RConst.dpr).
- `Self` inside a record method is the record instance (by reference for `var`-like
  methods).
- *AST:* same member nodes as classes, on a `RecordType`.

### 9.2.2 Record constructors

| | |
|---|---|
| **Introduced** | Delphi 2006 (parameterized only) |
| **Deprecated** | — |
| **Status** | ✅ Current |

Records may have **parameterized** constructors.

**Example**

```pascal
type
  TVec = record
    X, Y: Double;
    constructor Create(AX, AY: Double);
  end;
```

**Semantics & parsing notes**

- ⚠️ *No parameterless record constructor* is allowed (classic rule) — initial
  value comes from zero-fill or a custom managed `Initialize` operator (9.4). The
  parser should reject `constructor Create;` with no parameters on a record.
  dcc: `E2394 Parameterless constructors not allowed on record types`; a
  constructor whose parameters ALL have defaults (`constructor Create(A:
  Integer = 0)`) is refused too, as `E2471 Possibly parameterless
  constructors not allowed on record types` - the test is "callable with no
  arguments" (`TR2.Create`). dcc64 37.0, 2026-10-30 (spec
  audit g4, local/probe-park/spec-audit/g4 RCtor.dpr).
  One parameter without a default is enough, wherever it stands: `Create(A:
  Integer; B: Integer = 0)`, `Create(const A: array of Integer)`,
  `Create(var A: Integer)` and `Create(out A: string)` all compile, each
  an overload beside the others; `overload` does not excuse a
  parameterless one (dcc64 37.0, 2026-11-21, PasTree
  local/probe-park/sa4-records B2, B3). A `class constructor` is no
  instance constructor and takes none.
- A record constructor does not allocate (value type); it initialises an instance.

---

## 9.3 Operator overloading

### 9.3.1 `class operator` declarations

| | |
|---|---|
| **Introduced** | Delphi 2006 |
| **Deprecated** | — |
| **Status** | ✅ Current |

Records (not classes) may overload operators via `class operator` methods with
fixed names.

**Grammar**

```ebnf
OperatorDecl = "class" "operator" OperatorName "(" FormalParams ")" [ ":" ResultType ] ";" ;
OperatorName = "Implicit" | "Explicit" | "Negative" | "Positive" | "Inc" | "Dec"
             | "LogicalNot" | "Trunc" | "Round"
             | "Add" | "Subtract" | "Multiply" | "Divide" | "IntDivide" | "Modulus"
             | "LeftShift" | "RightShift" | "LogicalAnd" | "LogicalOr" | "LogicalXor"
             | "BitwiseAnd" | "BitwiseOr" | "BitwiseXor"
             | "Equal" | "NotEqual" | "GreaterThan" | "GreaterThanOrEqual"
             | "LessThan" | "LessThanOrEqual" | "In"
             | "Include" | "Exclude"
             | "Initialize" | "Finalize" | "Assign" ;  (* 9.4 *)
```

**Example**

```pascal
type
  TVec = record
    X, Y: Double;
    class operator Add(const A, B: TVec): TVec;
    class operator Implicit(const A: TVec): string;
    class operator Equal(const A, B: TVec): Boolean;
  end;
```

**Semantics & parsing notes**

- ⚠️ Operators are declared `class operator <Name>` with **named** operators
  (`Add`, `Equal`, `Implicit`…), not the symbolic tokens. Each maps to a
  symbolic/relational operator or conversion. The **use site** (ch.04) is
  unchanged; resolution dispatches to the matching `class operator`.
- ⚠️ *Operator names may be reserved words:* `class operator In(...)` and its
  implementation header `class operator TFontStyleExt.In(...)` ship in
  FMX.Graphics.pas — the name position after `operator` (and after `.` in the
  qualified form) must accept keywords.
- ⚠️ *An operator name is not a member name:* `class operator Negative`
  beside `property Negative: Boolean read IsNegative` compiles (RudysBigNumbers'
  `Velthuis.BigIntegers.BigInteger` ships exactly that pair), and so does a
  field, a method (`function Negative: Boolean`, `procedure Negative`) or a
  nested constant of the operator's name, declared before or after the
  operator. The two are neither a redeclaration (no E2004) nor overloads of
  each other (no E2252), and member access (`A.Negative`, `R.Negative`)
  reaches the non-operator member. The operator itself is unreachable by
  name: with no other member so named, `R.Negative(A)` is `E2003 Undeclared
  identifier: 'Negative'` - operators are reached only through their operator
  token or conversion. Between themselves operators still overload as
  routines do: a second `class operator Negative(const V: R): R` with
  identical parameters is E2252. (dcc64 37.0, probed 2026-09-24.) Nor does
  a BARE name in the record's own methods reach an operator: with `class
  operator Round` and `class operator Inc` declared, `Result := Round(V)`
  and `Inc(I)`, `Inc(I, 2)` in a method of the record call System's
  (`Round(3.7)` gives 4, the integer is incremented), although the method
  body's scope chain passes the record's members before System (dcc64
  37.0, 2026-10-12, local/probe-b34 P1).
  *Implementation note:* a resolver that files operators in the member name
  table must not let one clash with, chain onto, or shadow a same-named
  member - the member owns the name.
- *At the use site* the candidates for `A op B` are the operators of the
  matching name declared by EITHER operand's type: `A + B2` over a `TA` and a
  `TB2` calls `TB2.Add(const A: TA; const B: TB2): TB2` when only TB2 declares
  one, and `F * V` (a Single and a record) finds the record's
  `Multiply(const F: Single; const V: TVec)`. Among overloads the operands
  choose as in a call - a Byte operand takes `Add(TC, Integer)` over `Add(TC,
  Double)`, a Single the Double one - and overloads may differ in result type
  (`Multiply(TVec, TVec): Single` beside `Multiply(TVec, Single): TVec`). The
  expression's type is the chosen operator's result type, so `(B - A).Len` is a
  member access on that result. `and`/`or`/`xor` map to `LogicalAnd`/
  `BitwiseAnd` (etc.; which one when both exist: next bullet), unary
  `-`/`+`/`not` to `Negative`/`Positive`/
  `LogicalNot`. (dcc64 37.0, probed 2026-10-08.)
  An operand converts to an operator's parameter exactly as an argument
  does, ranked alike (6.3.1): beside `Add(TC, Integer): TC` and `Add(TC,
  Double): string` a Byte or an Integer takes the Integer one, a Single or a
  Double the Double one; beside `Multiply(TC, Int64)` and `Multiply(TC,
  Single)` an Integer or a Byte takes Int64, a Double the (lossy) Single
  one. A user conversion reaches an operand too - `C - I` calls
  `Subtract(const A: TC; B: TS)` through TS's `Implicit(A: Integer): TS` -
  and an `Explicit` never does: with only `Explicit(A: Integer): TE`,
  `C - I` against `Subtract(const A: TC; B: TE)` is `E2015 Operator not
  applicable to this operand type`. dcc64 37.0, 2026-11-07 (PasTree
  local/type-conv-2026-11/mig4/probes op1, op2).
  *Implementation note (PasTree):* RecordOperatorX scores each operand by
  its type with the call's rule (ArgFitCanon, ranked; no node, so a literal
  operand ranks as a variable of its type); the result is typed only when
  the best-scoring candidates agree on it - an unknown operand or a real
  tie between results leaves the expression untyped rather than guessed.
- ⚠️ *`and`/`or`/`xor` have TWO operator names each, and the `Bitwise` one
  wins.* `A and B` calls `LogicalAnd` when the record declares only that,
  `BitwiseAnd` when it declares only that, and `BitwiseAnd` when it declares
  both (likewise `or` -> `LogicalOr`/`BitwiseOr`, `xor` ->
  `LogicalXor`/`BitwiseXor`; printed at run time). Unary `not` has only
  `LogicalNot`: `class operator BitwiseNot` is no operator name. dcc64 37.0,
  2026-10-30 (spec audit g4, local/probe-park/spec-audit/g4 RAnd.dpr,
  RAnd2.dpr, RNot.dpr).
- *Declaration errors:* a name not in `OperatorName` (`class operator
  Foo(...)`, `BitwiseNot`) is `E2393 Invalid operator declaration`; a known
  name with the wrong arity is `E2517 Operator 'Add' must take 2
  parameter(s)` (`Negative` ... 1), and the operator is then unusable
  (`R + R`: `E2015`).
  In a CLASS (dcc64, a desktop target) `class operator` is not even
  recognised: `E2123 PROCEDURE, FUNCTION, PROPERTY, or VAR expected` - the
  "records only" rule of ch.04 §4.12 is a syntax rule there. dcc64 37.0,
  2026-10-30 (spec audit g4, local/probe-park/spec-audit/g4 ROpCls.dpr,
  ROpAr.dpr).
  The arity is fixed per name (dcc64 37.0, 2026-11-21, PasTree
  local/probe-park/sa4-records A1, A2, B1): ONE parameter for `Implicit`,
  `Explicit`, `Negative`, `Positive`, `Inc`, `Dec`, `LogicalNot`, `Trunc`
  and `Round`; TWO for every binary name, `In`, `Include` and `Exclude`
  among them (`Include` and `Exclude` are operator names, though missing
  from most lists). The lifecycle operators have codes of their own
  instead of E2517: `Initialize` with more than one parameter is `E2640
  Initialize operator only allowed in record type and takes one out
  parameter`, `Finalize` `E2641 ... takes one var parameter`, `Assign`
  with other than two `E2616 Assign operator only allowed in record type
  and takes two parameters` (their modes: 9.4.1). Every check is on the
  declaration, at its line; the result type is not checked here.
  An implementation header `class operator TR.Foo(...)` of a record whose
  last segment is no operator name is E2393 too, at the heading (D2: with
  no declaration). An invalid name in the record's declaration also
  throws dcc's reading of the rest of the record off - E2029 / E2058 /
  E2086 follow on that and the next lines, their wording changing with
  the shape (`';' expected but ':' found` at the result type, `Identifier
  expected but 'CONST' found` at a `const` parameter), and the record's
  later operator headings are E2393 for want of their declarations (D3);
  a checker reports the E2393 and need not imitate that recovery.
  The cascade follows no rule a checker could state: the same record with
  `BitwiseNot(A: TN): TN` gives `',' or ')' expected but ':' found` and
  `Type expected but 'END' found`, with `Foo(const A: TN): TN` E2086 and
  `';' expected but 'END' found`, with `Foo(A, B: TN): Integer` `';'
  expected but ':' found`, and `Foo(A: TN): TN` followed by `procedure M;`
  `E2070 Unknown directive: 'M'` and then `E2004 Identifier redeclared:
  'TN'` at `procedure TN.M` (dcc64 37.0, 2026-11-22, PasTree
  local/probe-park/sa5-cascade O1, O2, O6, O7). The same holds after the
  E2123 in a class: dcc reads `Add(A, B: TC): TC;` as a field list (`','
  or ':' expected but '(' found`, then at the `;`, then `Type expected but
  'END' found` at the class's `end`, O5), and in ROpCls its reading of the
  next record and of `class operator TC.Add ... begin ... end;` (taken as
  the program's main block, `'.' expected but ';' found`) is that
  cascade's. A class that declares no operator at all is a different case:
  `class operator TC.Add(...)` below `TC = class end` is `E2003 Undeclared
  identifier: 'Add'` (and `'Result'` in its body), as any method heading
  with no declaration (O3; the rule is 11.1.3's). So is `class operator
  TR.Subtract` for a record declaring operators but not that one, and
  `class operator TS.Implicit` for a record with none (sa6-small O1, O2);
  a header of a declared operator with another parameter list is E2037.
  `class operator` is refused (E2123) in a class, a class helper and an
  `object` alike; a RECORD helper declares one without complaint (E1).
- ⚠️ *Only the operand records' own operators apply.* An operator with a
  record operand is `E2015 Operator not applicable to this operand type`
  unless a `class operator` of an operand's record takes the operands: a
  record with no operator of the token's name is E2015 for every operator
  - `Q + Q`, `Q * 2`, `not Q`, `Q = Q` (no built-in record equality), a
  Variant operand too (`V + Q`); an `Implicit` to a type that has the
  operator built in is NOT used (`I + 1`, `I + I`, `-I`, `I > 1` for a
  record whose only operator is `Implicit(A: TI): Integer`; likewise to
  Double, Boolean and Variant: `D + RD`, `B and RB`, `V + RV`) - except to
  a STRING type against a string operand: with `Implicit(A: TS): string`,
  `S + RS`, `RS + S`, `'ab' + RS`, `RS = 'ab'` and `RS < S` compile, while
  against a Char (`'a' + RS`, `RS = 'a'`) and between two such records (`RS
  + RS`) it is E2015 (PasTree local/probe-park/sa5-exprs r5; real code
  writes `'... ' + R + ' ...'` for a response record); a declared
  operator the operands do not fit is E2015 as well (`A + A` beside
  `Add(A: TA; B: Integer)`, while `A + 1` compiles). A RECORD HELPER's
  `class operator` counts as the record's own: `Q + Q` compiles with
  `record helper for TQ` declaring `Add(A, B: TQ)`. dcc64 37.0, 2026-11-22
  (spec audit g4 ROpAr.dpr; PasTree local/probe-park/sa5-exprs r2-r4).
  PasTree reports the cases where no operand record declares an operator
  of the name and arity, no helper is active for it and it declares no
  `Implicit`; not a misfit or a Variant operand.
- `Implicit`/`Explicit` define conversions to/from other types — they drive
  implicit/explicit cast resolution.
- ⚠️ *`Implicit` converts by its SIGNATURE, through one operator; `Explicit`
  never converts implicitly.* An `Implicit(A: Q): R` declared by the wanted
  type or by the value's type converts a value that goes to Q by a BUILT-IN
  conversion, and R to the wanted type by one:
  - `Implicit(A: Integer): TRi` takes an Integer, a Byte, a Word, an Int64
    (narrowing), `5`, `300` and a Variant - not a Single, a Double, `1.5`, a
    string, a Char or nil; `Implicit(A: Byte)` takes the integers and a
    Variant, and `300` is E1012; `Implicit(A: Double)` every integer, real
    and Variant; `Implicit(const A: Variant)` every number and string, not
    nil;
    `Implicit(A: string)` a string, an AnsiString, a Char, a literal and a
    Variant; `Implicit(A: Pointer)` nil, a pointer, `@I` and a class
    instance; `Implicit(A: TStream)` a descendant and nil;
  - on the result side `Implicit(A: R): Integer` reaches an Integer, Int64,
    Byte, ShortInt, Double or Variant parameter, not a string one;
  - never a CHAIN: TB's `Implicit(A: TA): TB` and TD's `Implicit(A: TB): TD`
    leave `F(RA)` for F(TD) E2010, and so do a result side followed by a
    parameter side (TA's `Implicit(A: TA): Integer`, TRd's `Implicit(A:
    Double)`) and a generic record's two (a TNul<Byte> is no
    TNul<Integer>, though Byte -> Integer is built in);
  - a record with only `Explicit(A: Integer): TRe` takes no argument at all
    (E2250 for every one), and `Explicit(A: TA): Integer` leaves `F(RA)` for
    F(Integer) E2010;
  - a generic record's operators work in its instance: `TNul<T>` with
    `Implicit(A: T): TNul<T>` takes an Integer and a Byte for TNul<Integer>,
    not a Double or `'x'`; F(TNul<Integer>) or F(TNul<string>) takes the
    first for an Integer, the second for a string or a Char, and is E2251
    for a Variant.
  How such a conversion ranks against the built-in ones and against
  another user conversion is 6.3.1. dcc64 37.0, 2026-11-05 (PasTree
  local/type-conv-2026-11/n2, Sets X and Z).
  *Implementation note (PasTree):* the one conversion rule set
  (TSemaConvView.UserConv - the project's UserConvX and the unit typer
  alike) reads the operators this way; `HasImplicitOperator` counts
  `Implicit` only.
- ⚠️ *A failed user conversion says nothing about operators.* Where one
  value goes to one type - an assignment, an initialized variable or typed
  constant, a lone parameter of a routine that is not overloaded - every
  failure is `E2010 Incompatible types: 'Dst' and 'Src'`, the record named
  as any type: an `Explicit` that would take the value (`B := 5` and `PB(5)`
  beside TB's `Explicit(A: Integer): TB`: 'TB' and 'Integer'), a chain
  (`C := A` through TB to TC: 'TC' and 'TA'; `S := F1` beside TF1's
  `Implicit(A: TF1): Integer`: 'string' and 'TF1'; `Q := 5` through TN's
  `Implicit(V: Integer): TN` to TQ's `Implicit(V: TN): TQ`: 'TQ' and
  'Integer'), a value no operator takes (`D := S` beside `Implicit(A:
  Integer): TD`: 'TD' and 'string'; `K := 1.5` beside Implicit(Cardinal)
  and Implicit(Integer): 'TK' and 'Double'), the reverse direction (`A :=
  B`: 'TA' and 'TB'). Two operators of one record that both convert do not
  tie for such a value: dcc takes one (TK's Implicit(Cardinal) and
  Implicit(Integer) for a Byte, a Word, an Int64, a ShortInt; TL's
  Implicit(Single) and Implicit(Double) for an Integer, an Extended, a
  Currency; TM's `Implicit(V: TM): Integer` and `: Int64` to an Int64, a
  Double, a Byte; TW's `: Byte` and `: ShortInt` to an Integer, a SmallInt,
  a Variant) - but TR's `Implicit(V: TR): string` and `: Integer` to a
  Variant is `E2010 'Variant' and 'TR'`, as an assignment and as a lone
  argument: the tie is reported as an incompatibility. In an overload set
  the same failures are the set's: no candidate a value reaches is `E2250
  There is no overloaded version of 'PO' that can be called with these
  arguments` (PO(TB) / PO(string) for an Integer and for nil; PO(TX) /
  PO(Integer) for a TS whose only operator is `Implicit(V: TS): string`,
  which reaches neither - as an assignment `X := TS` is 'TX' and 'TS'), two
  candidates reached each through an `Implicit` of the value's or their own
  is `E2251 Ambiguous overloaded call to 'PT'` (PT(TB) / PT(TG) for a TA
  both declare `Implicit(const A: TA)`; PQ(TX2) / PQ(TX3) for a TP2 that
  TP2's own `Implicit: TX2` and TX3's `Implicit(TP2)` reach). A cast to a
  record with neither operator for the value is `E2089 Invalid typecast`
  (`TX(5)`, `TK(S)`). dcc reports the line; every report above is the
  statement's only one. dcc64 37.0, 2026-11-07 (PasTree
  local/type-conv-2026-11/diag p1 c01-c20, p2 d01-d17, p3 e01-e12).
  *Implementation note (PasTree):* the project's E2010 keeps dcc's wording
  and adds a second line, TSemaDiag.Note, built by ConvNoteX when a record
  is on either side: the `Explicit` that would take the value ("converts
  ... by an explicit cast only (class operator TB.Explicit(Integer):
  TB)"), the operator a chain would need ("conversion operators do not
  chain: ..."), else the types the record converts from or to, or that it
  declares no `Implicit`. E2250 is reported where the whole verdict is
  typed reliably - a unit's own set of plain routines, no member set, no
  generic, untyped, `var` / `out` or array parameter, every parameter and
  argument of a known category, every argument a plain typed value - with
  the candidates in the note. E2251 is reported in the same subset where
  the selection's two best candidates tie on fits above no evidence (`F(I)`
  for an Integer beside F(Single) and F(Currency), 6.3.1's Single =
  Currency), the tied pair in the note: with 6.3.1's leftovers ranked
  (PasTree local/type-conv-2026-11/lane-d), the subset holds no tie on the
  two large corpora that compile, after the known-category rule took out
  20 ties over a distinct `type UINT_PTR` (HWND) read as no category.
- *`nil` reaches a record through `Implicit`:* with `class operator
  Implicit(Value: Pointer): TPtrRec` (or a class parameter - the RTL's
  TResourceValue has `Implicit(const Value: TStream)`), `Q := nil` compiles
  and runs the operator; a record without one rejects it, `E2010
  Incompatible types: 'TPlain' and 'Pointer'` - dcc names the literal's
  type `Pointer` (dcc64 37.0, 2026-10-12).
- ⚠️ *`Implicit`/`Explicit` may overload by RESULT TYPE ALONE* — a deliberate
  exception to the general routine-overloading rule (ch.06) that two overloads
  cannot differ only by return type. Two `class operator Implicit` declarations
  on the same record, with the same parameter list but different result types
  (e.g. `Implicit(A: TFoo): Integer` and `Implicit(A: TFoo): string`), both
  compile and each fires at its own cast site (dcc-verified, dcc32 37.0):
  `I := F` (target `Integer`) dispatches to the `Integer`-returning overload,
  `S := F` (target `string`) dispatches to the `string`-returning overload. The
  exception holds because the disambiguator is not the call signature but the
  **cast target type** at the use site — the same reason overload resolution
  works at all for a conversion operator. A resolver for these two operator
  kinds must therefore key candidate lookup by (param types, result type)
  jointly, unlike ordinary routine overloads which key on parameters only.
- *AST:* `OperatorDecl { opName, params[], resultType }` as a record member.

---

## 9.4 Custom managed records

### 9.4.1 `Initialize` / `Finalize` / `Assign` operators

| | |
|---|---|
| **Introduced** | 10.4 Sydney (2020) |
| **Deprecated** | — |
| **Status** | ✅ Current |

A record can define lifetime hooks run automatically when an instance is
created, destroyed, or copied — enabling RAII-style value types (smart pointers,
scope guards).

**Grammar**

```ebnf
ManagedOp = "class" "operator" "Initialize" [ "(" "out" Ident ":" TypeRef ")" ] ";"
          | "class" "operator" "Finalize"   [ "(" "var" Ident ":" TypeRef ")" ] ";"
          | "class" "operator" "Assign"
              "(" "var" Ident ":" TypeRef ";"
                  ( "const" "[" "Ref" "]" | "var" ) Ident ":" TypeRef ")" ";" ;
(* pre-13.0: explicit param required; 13.0: optional (implicit Self).
   The RTL uses the "out" form: class operator Initialize(out Dest: TLightweightMREW).
   The modes are fixed (dcc64 37.0, 2026-10-30, spec audit g4 RMgd.dpr, RMgd2.dpr):
   Initialize(var ...) is E2644 "The parameter of Initialize operator must be a out
   parameter of the container type", Finalize(out ...) E2645 (... "must be a var
   parameter"), and an Assign source passed plain "const" or by value is E2618
   "Second parameter of Assign operator must be a const[Ref] or var parameter of
   the container type".
   Probed further (dcc64 37.0, 2026-11-21, PasTree local/probe-park/sa4-records
   B1, B2): Initialize's one parameter must be `out` AND of the record's own
   type - `const`, by value and `out A: Integer` are all E2644; Finalize's
   `var` likewise (E2645 for const, by value, `var A: Integer`). Assign's first
   parameter must be `var` of the record (`out` or `const` there is E2617
   "First parameter of Assign operator must be a var parameter of the container
   type", and so is `var A: Integer`); its second `var` or `const [Ref]` of the
   record (by value, plain `const` and `var B: Integer` are E2618);
   `Assign(out A; var B)` is the E2617 alone. A generic record names itself
   with its parameters (`Initialize(out A: TG<T>)` compiles). The counts are
   9.3.1's E2640 / E2641 / E2616. *)
```

**Example**

```pascal
type
  TGuard = record
    FHandle: THandle;
    class operator Initialize(out G: TGuard);   // run on allocation (out, not var: E2644)
    class operator Finalize(var G: TGuard);      // run on deallocation
    class operator Assign(var Dest: TGuard; const [ref] Src: TGuard);  // run on copy
  end;
```

**Semantics & parsing notes**

- ⚠️ A record with **any** of these operators becomes a **managed type** — it gets
  automatic init/finalize/copy codegen and may no longer be a valid `case`/variant
  field (`E2651`, 9.1.3) or used where unmanaged layout is required. The
  type-checker must track "is managed".
- `Initialize` runs on every instance creation (locals, fields, array elements);
  `Finalize` on destruction; `Assign` replaces the default field-copy.
- ⚠️ *Parameter-passing matrix — which operators fire on a call.* Probed with a
  `TMgd` record whose `Initialize`/`Finalize`/`Assign` each print a marker
  (dcc-verified, dcc32 37.0):
  - **By value** (`procedure P(M: TMgd)`): the callee's local parameter slot
    gets `Initialize`, then `Assign` copies the caller's argument into it —
    `M` inside `P` is a genuine independent copy — and `Finalize` runs on that
    local slot when `P` returns. A by-value managed-record parameter is exactly
    as expensive as a local variable built by assignment.
  - **`const`, `var`, and `const [ref]`** (`procedure P(const M: TMgd)` /
    `var` / `const [ref]`): **none** of the three operators fire. All three
    pass a reference to the caller's own instance — no copy is made, so there
    is nothing to `Initialize`, `Assign`, or later `Finalize` on the callee's
    side.
  - **Function result of a managed-record type:** the function's hidden
    `Result` variable gets `Initialize` on entry (like any local of that type);
    on `Dest := SomeFunc`, the returned value is copied into `Dest` via
    `Assign`, and the temporary `Result` is then `Finalize`d — i.e. a
    managed-record-returning function call is, on the assignment side,
    indistinguishable from a by-value parameter pass: `Initialize` (for the
    temporary) + `Assign` (into the receiver) + `Finalize` (of the temporary).
  - A semantic/codegen layer must therefore treat "is this parameter mode
    copying" as the single switch that decides whether the three operators are
    even inserted: by-value and function-result positions copy (all three
    operators may run); `const`/`var`/`const [ref]` never copy (none run).
- ⚠️ *Managed records auto-finalize on exception unwind* — no `try-finally`
  needed. A local managed-record variable that has already had `Initialize`
  run, in a procedure that then raises before reaching its own end, still gets
  `Finalize` called on unwind, before the exception reaches its handler
  (dcc-verified, dcc32 37.0: a local `TMgd` created, then `raise
  Exception.Create(...)` immediately after — the `Finalize` marker prints
  *before* the `except` block's own output). The compiler emits the same
  implicit cleanup a `try-finally` would, scoped to every managed local in the
  unwound frames; no explicit `try-finally` is required to guarantee it, unlike
  a plain (unmanaged) object reference which leaks if not freed in a
  `finally`.
- *AST:* tag the `RecordType` `managed: true` and keep the three operator nodes.

### 9.4.2 Implicit `Self` in `Initialize`/`Finalize` (13.0)

| | |
|---|---|
| **Introduced** | 13.0 Florence (2025) |
| **Deprecated** | — |
| **Status** | ✅ Current |

From 13.0 the `Initialize`/`Finalize` operators may omit the explicit
`var Self`-style parameter; an implicit `Self` is provided.

**Example**

```pascal
type
  TGuard = record
    class operator Initialize;   // 13.0: implicit Self, no explicit param
    class operator Finalize;
  end;
```

**Semantics & parsing notes**

- ⚠️ *Version-gated grammar:* before 13.0 the explicit parameter
  (`(out X: TGuard)` for `Initialize`, `(var X: TGuard)` for `Finalize`, 9.4.1)
  was **required**; from 13.0 it is **optional** and a `Self` is implied. The
  parser must accept both arities for these two operators on the target version,
  and bind `Self` to the instance when the parameter is absent.
- Applies only to `Initialize`/`Finalize` (not `Assign`, which needs its two
  explicit parameters).
- In the parameterless form the body reaches the instance by bare field
  names (the implicit `Self`): `class operator Initialize; begin X := 5; end` sets
  the local's `X` (a later `Writeln(A.X)` prints 5) and the parameterless
  `Finalize` reads it back - the implementation header is
  `class operator T1.Initialize;` with no list. dcc64 37.0, 2026-10-30 (spec
  audit g4, local/probe-park/spec-audit/g4 RMgd.dpr).
