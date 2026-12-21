# 09 - Records

Records: value-type aggregates that have grown methods, properties, operator
overloading, and (since 10.4) custom managed lifetime. This chapter holds the
**operator-overloading declaration** syntax referenced from ch.04, and the
**managed-record** operators.

Shared productions (`TypeRef`, `ConstExpr`, field/method decls) → [Appendix
B](B-lexical-grammar.md); method bodies follow [ch.06](06-routines.md).

## Chapter grammar umbrella

```ebnf
RecordType   = [ "packed" ] "record"
                 RecordBody
                 [ VariantPart ]                    (* last, 9.1.3 *)
               "end" [ "align" ConstExpr ] ;        (* 9.1.2 *)
RecordBody   = { RecordMember } { RecordVisibility { RecordMember } } ;
RecordVisibility = [ "strict" ] "private" | "public" ;  (* of a class's Visibility
                                                       (ch.11) private / public only, 9.2.1 *)
RecordMember = FieldDecl ";"                        (* before the section's first method or
                                                       property, 9.2.1; the ";" may be left
                                                       out before "end" *)
             | "var" { FieldDecl ";" }              (* starts a new field list *)
             | ClassVarDecl                         (* ch.15 *)
             | "type" { TypeDecl }
             | "const" { ConstDecl }
             | MethodDecl                           (* ch.11's; no virtual methods, 9.2.1 *)
             | PropertyDecl
             | OperatorDecl ;                       (* 9.3.1, 9.4.1 *)
FieldList    = FieldDecl { ";" FieldDecl } [ ";" ] ;   (* a variant branch's, 9.1.3 *)
FieldDecl    = IdentList ":" TypeRef ;
```

A record's body is a class's body ([ch.11](11-classes.md)) with these
differences: no heritage, no `protected` / `published` sections, operators,
a variant part as its last member, and the `align` clause after `end`.
Which members, method directives and section words a record takes, beside
the other kinds of type, is the table of 11.6.

---

## 9.1 Record types

### 9.1.1 Simple records

| | |
|---|---|
| **Introduced** | Pascal (pre-1995) |
| **Deprecated** | - |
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
- ⚠️ *A local record variable is not initialized* (3.1.2): its unmanaged
  fields hold whatever the stack held, its managed fields are initialized,
  and a global's fields read as zero. A record with an `Initialize`
  operator (9.4.1) is initialized wherever it is declared (dcc32 37.0).
- ⚠️ *A record type may be ANONYMOUS* - written directly in a declaration's type
  slot instead of being named, most often as an array element:

  ```pascal
  const
    TAB: packed array[0..1] of record
      offset, minimum: Cardinal;
    end = ((offset: 0; minimum: 16), (offset: 32; minimum: 48));
  ```

  Its fields are ordinary members: `with TAB[I] do offset` resolves. Like
  every type written in place it is a type of its own per declaration,
  shared by the names of one list (2.6.1): after `var R1: record X:
  Integer end; R2: record X: Integer end; R3, R4: record X: Integer end;`
  `R3 := R4` compiles and `R1 := R2` is `E2010 Incompatible types: ':1'
  and ':2'` - a record written in place is named by a number (2.6.4), and
  against a named `TR` it is `'TR' and ':1'` (dcc64 37.0, 2026-11-29).
- ⚠️ *A field missing its `;` before the next one is an error, not a run-on.*
  The `;` may only be left out before the `end` (`A: Integer end`); in
  `A: Integer` NEWLINE `B: Integer;` dcc reads `B` where a hint directive may
  stand after the type and reports `E1030 Invalid compiler directive: 'B'` - in
  a record, a class and a `var` section alike (dcc64 37.0, 2026-10-10).
- *Field names are unique, and a field is not of the record's own type:* a
  second field of one name (`record X: Integer; X: Byte; end`) is `E2004
  Identifier redeclared: 'X'`; `TR = record F: TR; end` is `E2086 Type 'TR'
  is not yet completely defined` - a record is incomplete up to the end of
  its declaration, and 3.3.2 says where that matters (wherever its size
  is needed) and where not (`^TR`, `array of TR`, a method's parameter or
  result, a `class var`). dcc64 37.0, 2026-11-29.
- The typed-constant form of a record, `(X: 0; Y: 0)`, is in 3.2.2. The
  legacy `object` type, a record-like value type with inheritance, is in
  [ch.11, 11.5](11-classes.md#115-legacy-object-types); 9.1.2's layout
  applies to it unchanged.
- *AST:* `RecordType { fields[], members[], variantPart? }`.

### 9.1.2 `packed` records & alignment

| | |
|---|---|
| **Introduced** | `packed` Pascal; `{$ALIGN n}` Delphi-early |
| **Deprecated** | - |
| **Status** | ✅ Current |

`packed` removes field padding; `{$ALIGN}`/`{$A}` controls field alignment.
The section gives, in this order: where `packed` and `end align` are
written, how a record is laid out, the alignment cap, and the table of the
sizes and alignments of every type kind - the reference for `SizeOf` of any
type, not of records alone.

**Semantics & parsing notes**

*Syntax*

- `packed` is a **reserved word** prefix. Alignment affects layout/`SizeOf`, not
  parsing - but record-compatibility for interop depends on it.
- ⚠️ *Where `packed` may stand* (dcc64 37.0, 2026-09-30):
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
- ⚠️ *The `end align N` clause:* a record may end with `end align 16;`.
  `align` is a contextual word after the closing `end`, so the operand
  comes AFTER the member list; it is a constant expression (with `const
  CAl = 16`, `record A: Byte; end align CAl` is 16 bytes) and may be
  written conditionally: `end align {$IFDEF CPU64BITS} 16 {$ELSE} 8
  {$ENDIF};`. What the clause does is step 4 below.

*The layout of a record*

- ⚠️ *The layout rule,* which decides `{$IF SizeOf(TRec) = N}` (1.3.8).
  Four steps:

  1. each field starts at the next offset that is a multiple of
     `Min(the field's own alignment, the current CAP)`;
  2. the record's **own alignment** is the largest cap-clipped field
     alignment it contains;
  3. the record's `SizeOf` is the running offset rounded **up** to that own
     alignment - so trailing padding is real
     (`record A: Integer; B: Byte; end` is 8, not 5);
  4. an `end align N` clause REPLACES the own alignment of step 2 with N,
     raising or lowering it, before step 3 rounds - unless the record is
     `packed`, which wins (its own alignment stays 1). N is one of 1, 2, 4,
     8 or 16: `end align 32` is `E2573 Illegal value for the ALIGN directive
     (valid for one of 1, 2, 4, 8 or 16)`. Under `{$A8}` on Win64: `record
     A: Byte; end align 16` is 16, three Bytes `end align 2` are 4, `record
     A: Int64; end align 4` and `end align 1` stay 8 (no field is cut), and
     `packed record A: Byte; end align 8` is 1 (`packed record A: Byte;
     end align 16` too). Nested, such a record is
     placed by step 1 like any field, at `Min(N, the outer cap)`: the align-4
     Int64 record after a Byte sits at offset 4 (the outer record is 12),
     the align-16 Byte record after a Byte at offset 8 (the outer record is
     24). dcc64 37.0, 2026-10-31.

  A field's alignment is the table's below. A nested record contributes
  **its own** alignment, not its size, and that alignment was fixed at ITS
  declaration site - a 9-byte `$A1` record inside an `$A8` record sits at
  offset 1, giving 10.
- ⚠️ *The alignment CAP is a ceiling, not a forced alignment, and it is
  positional.* `{$A1|2|4|8|16}`, the long `{$ALIGN 1|2|4|8|16}`, and
  `{$A-}`/`{$A+}` (= 1 and 8) all set it, and a unit routinely brackets one
  type with it, so the value that matters is the one in effect **at the
  record's declaration**, not at the end of the file. `packed` is a cap of 1
  for that record only. Precisely, it is the cap in effect just AFTER
  `record`: a directive between `record` and the first member decides, in
  either direction, and one further into the body takes effect for the
  declarations after the record. Under `{$A8}`, `record {$A1} A: Byte; B:
  Integer; end` is 5, and so are `{$A1} record ...` and `record {$A1}
  procedure M; {$A8} var A: Byte; B: Integer; end`; `record A: Byte; {$A1}
  B: Integer; end`, `record procedure M; {$A1} var A: Byte; B: Integer;
  end` and `{$A1} record {$A8} A: Byte; B: Integer; end` are 8 (dcc64
  37.0, 2026-10-31).

  On the targets where no field's alignment exceeds 8 (Win32, Win64),
  `{$ALIGN 16}` produces layouts identical to `{$ALIGN 8}` - it raises a
  ceiling nothing reaches, and only 4, 2 and 1 change anything. On OSX64,
  where `Extended` aligns to 16, the two differ: `record A: Byte; E:
  Extended; end` is 32 under `{$A16}` - and with no directive, the cap being
  16 there by default - and 24 under `{$A8}` (dccosx64 37.0, 2026-11-29).
  `{$ALIGN 32}` is **not** valid (E1030).

  For `record A: Byte; B: Int64; end`: cap 16 or 8 → 16, cap 4 → 12,
  cap 2 → 10, cap 1 or `packed` → 9.
- ⚠️ *`class var` members contribute neither size nor alignment, and a record
  with no instance fields at all is **0** bytes:*
  `record class var Q: Integer; end` is 0. The section RUNS ON
  (15.1.2) - in `record class var Q: Integer; A: Byte; end` the `A` is a class
  var too, so that record is 0 bytes as well, and `TR.A := 2` compiles.
  Even a wide class var aligns nothing: `record A: Byte; class var Q: Int64;
  var B: Byte; end` is **2**.
- The layout of a variant part is in 9.1.3.

*Sizes and alignments of types*

- ⚠️ *The size and the alignment of each type kind,* since alignment is
  **not** derivable from size:

  | type | size | alignment |
  |---|---|---|
  | a scalar | its own | `Min(size, 8)` |
  | `Extended` | 10 (Win32) / 8 (Win64 and the ARM targets) / **16 (OSX64)** | 8; **16 on OSX64** (`record A: Byte; E: Extended end` is 32 there - dccosx64 37.0, 2026-10-12) |
  | `LongInt`, `LongWord` | 4; **8 on the 64-bit POSIX targets** (OSX64, OSXARM64, iOS, Android64) | its size |
  | `string`, `AnsiString`, `WideString`, a dynamic array, an interface, a **class reference**, `PChar` | 1 pointer | pointer |
  | `ShortString` | 256 | **1** |
  | `string[N]` | N+1 | 1 |
  | `Variant` / `OleVariant` | 16 (Win32) / 24 (Win64) | **8 on both** |
  | a procedural type | 1 pointer | pointer |
  | `procedure … of object` | 2 pointers | `Min(size, 8)` - **8 on Win32** |
  | a static array | element size × ∏ dimensions | its **element's** |
  | a subrange | 1, 2 or 4 - smallest that fits the range | = its size |
  | a **character** subrange (`'a'..'z'`, `#0..#127`) | **2** whatever the range | **1** when both bounds are character literals (`record B: Byte; L: 'a'..'z' end` is 3), 2 otherwise (`Low(Char)..High(Char)`) |
  | an enumeration, named or written in place | 2.2.4's, under the positional `{$Z}` state (`record A: Byte; F: (r0, r1); end` is 2, and 8 under `{$Z4}`) | = its size |
  | a set | 2.4.1's: the byte span of its base range, rounded by platform; a set of characters (`set of 'a'..'c'`, `set of Char`) is **32** whatever the range - the base is reduced to a byte char (W1050, 2.4.1) | **1** whatever the size (`record A: Byte; S: set of Byte; end` is 33) |
  | `file`, `file of T` | 592 (32-bit) / 616 (64-bit), 10.2.1 | pointer (`record A: Byte; F: file of Byte; end` is 596 on Win32) |
  | `Text`, `TextFile` | 730 (32-bit) / 754 (64-bit), 10.2.1 | pointer (`record A: Byte; T: TextFile end` is 736 / 768) |
  | a class type | the reference: `SizeOf(TObject)` is 4 / 8 (the instance size is `TObject.InstanceSize`) | pointer |
  | a nested record | its own | its own, fixed at ITS declaration |

  `Extended` is the one SCALAR whose alignment is not `Min(size, 8)`: 10
  bytes on Win32, aligned to 8, so `record A: Byte; B: Extended; end` is 24.
  `ShortString` is 256 bytes but byte-aligned, so
  `record A: Byte; S: ShortString; end` is **257** - clipping the size to 8
  would give 264. And a method pointer aligns as a scalar of its own size, so
  on Win32 `record A: Byte; M: TSomeMethod; end` is **16**, while the
  hand-written `record A: Byte; M: TMethod; end` - two `Pointer` fields, hence
  alignment 4 - is **12**. Same eight bytes of payload, different alignment.
  (Character subranges and sets: dcc64 37.0, 2026-10-14.)
- *No type reaches 2 GB:* a size of `High(Integer)` bytes is the largest, on
  dcc64 as on dcc32. `array[0..$7FFFFFFE] of Byte` compiles,
  `array[0..$7FFFFFFF] of Byte` and a record of two `array[0..$3FFFFFFF] of
  Byte` fields (exactly 2^31) are `E2100 Data type too large: exceeds 2 GB`.
- *Which type a field's name means.* A field's type is the one its name
  resolves to where the record is declared, in 3.3.2's order (dcc64 37.0,
  2026-11-13):
  - a later declaration does not reach back: a record in the interface
    whose field names a used unit's `TFoo = Byte` is laid out with it
    although the implementation declares a `TFoo = Int64` below;
  - a declaration in scope hides a builtin of the same name, in the unit
    itself or in a USED unit, System being searched after every used unit:
    with `Text = Byte` and `Single = Word`, `record A: Byte; T: Text end`
    is 2 and `record A: Byte; S: Single end` 4;
  - a routine's local type wins over the unit's (`TLoc = Byte` at unit
    level, `type TLoc = Int64; TRL = record A: Byte; L: TLoc end` in a
    routine: `SizeOf(TRL) = 16` there);
  - a nested type of an ANCESTOR is in scope in a descendant's nested
    record (`TDer = class(TBase) type TR = record A: Byte; N: TN end; end`
    with `TBase = class type TN = Int64; end`: 16; an object's ancestor the
    same).

  `SizeOf` of an instantiation takes a qualified head
  (`SizeOf(ULB.TPair<Byte, Byte>) = 2`) and a nested instantiation among
  its actuals (`SizeOf(TPair<Byte, TPair<Byte, Int64>>) = 24`).

### 9.1.3 Variant records (`case` part)

| | |
|---|---|
| **Introduced** | Pascal (pre-1995) |
| **Deprecated** | - |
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

*The tag*

- ⚠️ *Distinct grammar from a `case` statement* - the variants list field groups in
  parentheses, not statements. The leading token is `case` inside a record body
  (vs. statement context). The tag field is optional (`case OrdinalType of` with no
  name).
- ⚠️ *A named tag is a REAL FIELD, not an annotation on the type.* `case Tag:
  T of` **declares** `Tag` as an ordinary field of the record: it occupies
  storage and is freely readable and assignable (`R.Tag := 1`), and naming
  the tag grows `SizeOf` by the tag type's width (12 vs 8 for the same
  record with an anonymous `case Integer of`). The tag's name is therefore
  a declaration, not a reference; it may be an *escaped* reserved word
  (`case &type: TKind of`).
- A named tag and an anonymous one both start with an identifier (the
  field's name, or the type's): the `:` after it is what tells them apart.
- *Line breaks do not matter:* `case` NEWLINE `Tag: Byte of`, and even `Tag`
  NEWLINE `: Byte`, is the tag. A variant part has at least one branch
  (`case T: Byte of end` is E2029), so a valid one always has a branch label's
  `:` at depth 0 after the tag type's `of` and before any `;` or `end` - the
  lookahead that tells a tag from a field typed below an unfinished `case`
  (`case` NEWLINE `Reserve: array[0..3] of Byte;` reaches its `;` first).
  The missing branch is `E2029 Expression expected but 'END' found`; a
  tag type that is a reserved word (`case string of`) is `E2029
  Identifier expected but 'STRING' found` (dcc64 37.0, 2026-12-15). Only a
  record has a variant part: in every other kind of body `case` ends the
  type (11.6, rule 1).
- ⚠️ *The tag type is a full `OrdinalType`, not merely a type NAME:* besides a
  named reference it may be an **inline anonymous enum** - as in the example
  above, `case Kind: (skCircle, skRect) of` - or a **subrange** (`case Tag:
  0..9 of`); a subrange needs the tag's name (`case 0..9 of` is `E2029
  Identifier expected but number found`).
- ⚠️ *The grammar takes ANY type there; the check comes later, at the labels*
  (dcc64 37.0, 2026-09-28): `case T: Double of 0: (...)` and `case S:
  set of Byte of [1]: (...)` compile (the set tag is a real 32-byte field),
  `case A: array[0..1] of Byte of 0:` is E2010 at the label, and a pointer,
  file, string or procedural tag is not usable (dcc stops with F2084).
  So an `of` inside the tag type is no end of it: `set of Byte of` is one tag
  type and its `of`. A `(` opening it is an enum, as everywhere a type starts
  (`case T: (1)..(5) of` is E2029).

*The labels*

- *A branch label is a constant expression of the tag type, and each value
  labels one branch.* `-1: (A: Integer)`, `1 + 1: (B: Byte)` and a
  parenthesized `(-1): (...)` compile - a `(` opening a label is no
  enumerated type, unlike one opening a subrange TYPE (2.2.5) - and so do a
  cast and an intrinsic that fold (`Ord('a'):`, `SizeOf(Integer):`,
  `High(Byte):`). Each label is judged as a case statement's (5.3.2), with
  codes of its own - one error a label, the first of these that applies
  (dcc64 37.0, 2026-11-26):
  1. *not a constant:* `E2026 Constant expression expected` - a variable, a
     typed constant (`KT: Integer = 3`), a type name (`TObject:`), `A + 1`
     over a variable;
  2. *not of the tag's type:* `E2010 Incompatible types: '<tag>' and
     '<label>'`, the tag type first - `'Integer' and 'Char'` for `'a'`,
     `'Integer' and 'Double'` for `1.5`, `'Integer' and 'TE'` for an
     enumeration value or `Low(TE)`, `'TE' and 'Integer'`, `'TE' and 'TE2'`,
     `'TE' and 'Boolean'`, `'Char' and 'string'` for `'bc'`, `'Char' and
     'Integer'` for `65` (and for `1:` under `case T: 'a'..'c' of`),
     `'Boolean' and 'Integer'`, `'Byte' and 'string'` for `'y' + 'z'`;
  3. *outside the tag's range:* `E1012 Constant expression violates subrange
     bounds` - `300`, `-1` for a Byte, `65536` for a Word, `10` for `case
     T: 0..9 of`, `a0` for an enumeration subrange `a1..a2`. A tag of a
     subrange written in place has the range its bounds give, as a named
     one: `4` and `-1` for `case T: 0..3 of`, `e0` for `case T: e1..e2 of`,
     `'d'` for `case T: 'a'..'c' of`;
  4. *a value an earlier label of the same part has:* `E2027 Duplicate tag
     value` - in another branch or the same one (`0:` twice, `0, 1:` after
     `0:`), and by VALUE (a constant `C = 0` after `0:`, `K = 1`,
     `Ord('a')` after `97`, `Integer(5)` after `5`). A nested part's
     values are its own.

  Each error stands at the token after the label (the `,` or the `:`),
  which shows when a label ends a line (`0` NEWLINE `: (...)` reports on
  the `:`'s line).
  - *The value of a cast:* a cast to an enumeration or a subrange keeps its
    argument's value - `TE(1)` after `e1` and `e2` after `TE(2)` are E2027,
    `TE(5)` is E1012 for `(e0, e1, e2)`, `1` after `TS(1)` is E2027 for `TS
    = 1..5`, `e1` after `TES(1)` for `TES = e1..e2`; a cast to a whole
    integer type cuts (`Byte(300)` then `44` E2027, `Byte(256)` then `0`).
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
    the 32-bit reading again.
  - A label is no range: `0..3:` is a syntax error (`E2029 '=' expected
    but ')' found` after an E2027 for its `0`). An AnsiChar tag takes
    `#$263A:` with `W1061`.

*The fields*

- Branch fields belong to the **enclosing record**, not to a sub-scope - every
  branch's fields, at every nesting depth, are members of the same record,
  in its one member scope.
- All variant branches **overlay the same memory** (a union); no runtime checking.
- ⚠️ *The variant part is LAST.* A field written after it (`case Integer of
  0: (I: Integer); A: Integer; end`) is read as one more branch: its names
  up to the `:` are LABELS - constant expressions looked up from where the
  record is declared, the record's own fields, the tag among them, not
  being in scope (`case A: Integer of ... A: Integer;` is `E2003 Undeclared
  identifier: 'A'`, and no E2004 against the tag) - judged as the part's
  own labels, with its values, by the rule above (`A: Integer;` with `const
  A = 0` after `0: (...)` is E2027, with a variable `X` E2026, with a Char
  constant `E2010 'Integer' and 'Char'`, with `const A = 300` under a Byte
  tag E1012). The branch then lacks its `(`: `E2029 '(' expected but
  identifier 'Integer' found` at the token after the `:`. The fields of
  such a line declare nothing - no E2004, no E2154 for `A: string;` - and
  their types are not resolved (`A: TTypo;` is E2003 at `A` alone). Before
  any branch (`case T: Byte of` NEWLINE `A: Integer;`) the same text is one
  more such label line. Not every one of a line's errors is printed
  (the 10-column rule, 1.3.6): `A: Integer;` with `A` undeclared shows
  the E2003 alone, and with `const A = 1` the `(` error alone. dcc64 37.0,
  2026-11-26.
- ⚠️ *Nothing managed may stand in a variant part* - one of the
  unmanaged-only positions of 20.3.1, which owns the rule: the position
  refuses exactly the managed types of 20.3.1 with `E2154 Type 'string'
  needs finalization - not allowed in variant record`, a type with a
  custom managed record (9.4) anywhere inside with `E2651 Type 'TM' is
  managed record - not allowed in variant record`, and a generic record's
  field of an unconstrained parameter `T` with `E2569 Type parameter 'T'
  may need finalization - not allowed in variant record. Consider using
  RECORD constraint` (16.4.1's family). So an interface, a `Variant`, a
  dynamic array and a record holding one are refused, and a class
  reference (`0: (O: TObject)`), `[unsafe] U: IInterface`, a method
  pointer, `ShortString`, `PChar` and a `TClass` are taken. What is this
  position's own is the count of the reports and the type they NAME
  (dcc64 37.0, 2026-11-21):
  - *One report per field declaration* (`0: (A, B: string)` is one), at
    its line, at every nesting depth. A NAMED record holding both a custom
    managed record and a `string` (`THMS = record S: string; M: TM end`,
    in either order) is one E2651.
  - *The type named is found by digging:* a static array, inline or named
    (`TStrs = array[0..1] of string`, nested `array[..] of array[..] of
    string`), names its innermost element (`'string'`, a record `'TH'`, a
    custom managed record `'TM'`); anything else is named as written - a
    named record (`'TH'` for one holding a string, `'THM'` for one holding
    a custom managed record), `'TArray<Integer>'`, `'array of Integer'`,
    `'WideString'`, `'AnsiString'`, `'OleVariant'`, a `reference to` type
    (`'TRef'`).
  - *A record written in place is dug into field by field:* each of ITS
    field declarations is judged as a branch field's and reported by
    itself, so `0: (A: record S: string; end)` names `'string'`, `A:
    record S: string; T: string; end` is two E2154, and one holding both
    kinds is two rows, not one E2651 - `A: record M: TM; S: string; end`
    is `E2651 Type 'TM' ...` and `E2154 Type 'string' ...`. An E2651 that
    is not the first row of such a record names the record in place
    instead of the managed one: `V14 = record case Integer of 0: (A:
    record S: string; M: TM; end); end` is `E2154 Type 'string' ...` and
    `E2651 Type ':V14.:1' is managed record ...` (dcc64 37.0, 2026-12-20;
    `record M: TM; N: TM; end` - `'TM'`, then `':V.:1'` - 2026-12-21).
- ⚠️ *The layout rules:*

  1. a NAMED tag is placed with **its own** alignment but does **not** raise
     the record's alignment. `record A: Byte; case T: Int64 of 0: (X: Byte); end`
     puts `T` at 8 and `X` at 16 and is **17** bytes - an odd size, so nothing
     rounded it. An anonymous tag occupies nothing at all.
  2. every branch starts at the **same** offset, aligned to the largest
     alignment among the fields declared **directly at that level** - a nested
     variant's fields do not count. That is the whole difference between
     `case … of 0: (P: Byte; Q: Int64)` - both at one level, so the part starts
     at 8 and the record is 24 - and
     `case … of 0: (X: Byte; case … of 0: (Q: Int64))`, where `X` alone is at
     this level, so the part starts at 1, the NESTED part starts at 8, and the
     record is 16.
  3. the part's extent is the furthest any branch reaches, and the record's
     size is then rounded up to its own alignment as usual.
- *`W1046 Unsafe type '%s'`* (id `UNSAFE_TYPE`, off by default - a leftover
  of the .NET compiler; dcc64 and dcc32 37.0, 2026-11-29): with the
  identifier on, every record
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
| **Deprecated** | - |
| **Status** | ✅ Current |

Records may declare methods, properties, `class var`/`class` methods, nested
types/constants, and visibility sections - much like classes, but as a value type.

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

- ⚠️ *No inheritance, and what follows from it* - the record column of
  11.6's table. Records have **no ancestor**: a heritage list (`TR =
  record(TB) ... end`) is `E2029 'END' expected but '(' found`. So a
  record's method takes no binding directive (`virtual`, `dynamic`,
  `message`: E2379; `override`: E1025; `reintroduce` is accepted and means
  nothing - dcc64 37.0, 2026-11-29), a record has no destructor (E2465),
  and its sections are `[strict] private` and `public` alone: the other
  section words are still recognised, so their errors are specific
  (E2184, E2375), at the section word's line, and `protected` after a
  `strict private` section is E2184 as anywhere. `automated` is no
  section word in a record but a field's name (11.6).
- ⚠️ *A class method of a record must be `static`* (E2398): a record has
  no metaclass to pass as `Self`. `class constructor` and `class
  destructor` compile in a record (generic too), as do `class var`,
  `class property` and `class function F: Integer; static; inline;`. A
  RECORD HELPER (15.3) follows the record in this - its own `class
  function M: Integer;` is E2398, its constructors follow 9.2.2 (E2394,
  E2471) - and differs in its sections and its destructor's code (11.6;
  15.3.1). dcc64 37.0, 2026-11-21.
- *`const` protects the fields, not the methods:* on a `const R: TR`
  parameter, `R.X := 1` and a write through a property (`R.PX := 1`) are
  `E2064 Left side cannot be assigned to`, but `R.Bump` - a method that
  increments `X` - compiles, and so does `Get.Bump` on a function result.
  Whether the caller sees the change depends on how `const` passed the
  record: a 4-byte `TR` reaches the callee as a copy on
  Win64 - the callee sees 2, the caller still reads 1. dcc64 37.0,
  2026-10-30.
- `Self` inside a record method is the instance the method was called on,
  by reference: a method that writes a field changes that instance (on a
  `const` parameter, the caller's record or its copy - the bullet above).
- *Fields come before the methods and properties of their section,* by
  the rule of a class (11.1.2, E2169; `record procedure M; A: Integer;
  end`). The variant part is no field list in this: it may follow
  methods directly (`record procedure M; case Integer of 0: (I: Integer);
  end`), a section word or `var`, and nothing follows it (9.1.3). dcc64
  37.0, 2026-11-29.
- *AST:* same member nodes as classes, on a `RecordType`.

### 9.2.2 Record constructors

| | |
|---|---|
| **Introduced** | Delphi 2006 (parameterized only) |
| **Deprecated** | - |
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

- ⚠️ *No constructor callable with no arguments.* A record's initial value
  comes from zero-fill or a custom managed `Initialize` operator (9.4), so
  `constructor Create;` is `E2394 Parameterless constructors not allowed on
  record types`, and a
  constructor whose parameters ALL have defaults (`constructor Create(A:
  Integer = 0)`) is refused too, as `E2471 Possibly parameterless
  constructors not allowed on record types` - the test is "callable with no
  arguments" (`TR2.Create`). dcc64 37.0, 2026-10-30.
  One parameter without a default is enough, wherever it stands: `Create(A:
  Integer; B: Integer = 0)`, `Create(const A: array of Integer)`,
  `Create(var A: Integer)` and `Create(out A: string)` all compile, each
  an overload beside the others; `overload` does not excuse a
  parameterless one (dcc64 37.0, 2026-11-21). A `class constructor` is no
  instance constructor and takes none.
- A record constructor does not allocate (value type); it initialises an instance.

---

## 9.3 Operator overloading

### 9.3.1 `class operator` declarations

| | |
|---|---|
| **Introduced** | Delphi 2006 |
| **Deprecated** | - |
| **Status** | ✅ Current |

Records (not classes) may overload operators via `class operator` methods with
fixed names. This section is the declaration; how an expression finds and
calls an operator is 9.3.2, and the conversion operators `Implicit` /
`Explicit` are 9.3.3.

**Grammar**

```ebnf
OperatorDecl = "class" "operator" OperatorName "(" FormalParams ")" [ ":" ResultType ] ";"
               MethodDirectives ;   (* 11.1.3's, in its order, with no
                                       binding directive - below *)
OperatorName = "Implicit" | "Explicit" | "Negative" | "Positive" | "Inc" | "Dec"
             | "LogicalNot" | "Trunc" | "Round"
             | "True" | "False" | "OnesComplement"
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
  (`Add`, `Equal`, `Implicit`…), not the symbolic tokens. The name fixes the
  number of parameters and what reaches the operator - a symbolic or
  relational operator, an intrinsic or a conversion (dcc64 37.0,
  2026-11-29):

  | name | parameters | reached by |
  |---|---|---|
  | `Implicit` | 1 | an implicit conversion to or from the record (9.3.3) |
  | `Explicit` | 1 | a cast, `T(X)` (9.3.3) |
  | `Negative`, `Positive` | 1 | unary `-`, unary `+` |
  | `LogicalNot` | 1 | `not` |
  | `Inc`, `Dec` | 1 | the intrinsics `Inc(X)`, `Dec(X)` |
  | `Trunc`, `Round` | 1 | the intrinsics `Trunc(X)`, `Round(X)` |
  | `True` | 1 | the record where a Boolean is required (9.3.2) |
  | `False`, `OnesComplement` | 1 | nothing: accepted names with no use site (9.3.2) |
  | `Add`, `Subtract`, `Multiply`, `Divide` | 2 | `+`, `-`, `*`, `/` |
  | `IntDivide`, `Modulus` | 2 | `div`, `mod` |
  | `LeftShift`, `RightShift` | 2 | `shl`, `shr` |
  | `LogicalAnd` / `BitwiseAnd`, `LogicalOr` / `BitwiseOr`, `LogicalXor` / `BitwiseXor` | 2 | `and`, `or`, `xor` (the `Bitwise` name first, 9.3.2) |
  | `Equal`, `NotEqual` | 2 | `=`, `<>` |
  | `GreaterThan`, `GreaterThanOrEqual`, `LessThan`, `LessThanOrEqual` | 2 | `>`, `>=`, `<`, `<=` |
  | `In` | 2 | `in` (`1 in A` calls `In(const A: Integer; const B: TA)`) |
  | `Include`, `Exclude` | 2 | the intrinsics `Include(X, E)`, `Exclude(X, E)` |
  | `Initialize`, `Finalize`, `Assign` | 9.4.1 | the record's lifetime |

- ⚠️ *Operator names may be reserved words:* `class operator In(...)`, and
  its implementation header `class operator TR.In(...)` - the name position
  after `operator` (and after `.` in the qualified form) takes keywords.
- ⚠️ *An operator name is not a member name:* `class operator Negative`
  beside `property Negative: Boolean read IsNegative` compiles, and so does a
  field, a method (`function Negative: Boolean`, `procedure Negative`) or a
  nested constant of the operator's name, declared before or after the
  operator. The two are neither a redeclaration (no E2004) nor overloads of
  each other (no E2252), and member access (`A.Negative`, `R.Negative`)
  reaches the non-operator member. The operator itself is unreachable by
  name: with no other member so named, `R.Negative(A)` is `E2003 Undeclared
  identifier: 'Negative'` - operators are reached only through their operator
  token or conversion. Between themselves operators still overload as
  routines do: a second `class operator Negative(const V: R): R` with
  identical parameters is E2252. (dcc64 37.0, 2026-09-24.) Nor does
  a BARE name in the record's own methods reach an operator: with `class
  operator Round` and `class operator Inc` declared, `Result := Round(V)`
  and `Inc(I)`, `Inc(I, 2)` in a method of the record call System's
  (`Round(3.7)` gives 4, the integer is incremented), although the method
  body's scope chain passes the record's members before System (dcc64
  37.0, 2026-10-12).
- *Declaration errors.* Every check is on the declaration, at its line.
  - *The name:* one not in `OperatorName` (`class operator Foo(...)`,
    `BitwiseNot` - unary `not` has `LogicalNot` alone) is `E2393 Invalid
    operator declaration`. An implementation header `class operator
    TR.Foo(...)` of a record whose last segment is no operator name is
    E2393 too, at the heading (with no declaration). dcc64 37.0,
    2026-10-30.
  - *The parameter count* is the table's: another count is `E2517 Operator
    'Add' must take 2 parameter(s)` (`Negative` ... 1), and the operator is
    then unusable (`R + R`: `E2015`). `Include` and `Exclude` are operator
    names and take two, `True`, `False` and `OnesComplement` one. The
    lifecycle operators have codes of their own instead of E2517:
    `Initialize` with more than one parameter is `E2640 Initialize
    operator only allowed in record type and takes one out parameter`,
    `Finalize` `E2641 ... takes one var parameter`, `Assign` with other
    than two `E2616 Assign operator only allowed in record type and takes
    two parameters` (their modes: 9.4.1). dcc64 37.0, 2026-11-21.
  - *The record itself must take part* (dcc64 37.0, 2026-11-29): an operator
    takes its own record at least once among its parameters - `class operator
    Add(A, B: Integer): Integer` in `TD` is `E2518 Operator 'Add' must take
    least one 'TD' type in parameters`, a unary `Negative(A: Integer):
    Integer` too; a conversion has it as the parameter or as the result -
    `class operator Implicit(A: Integer): string` in `TE` is `E2521 Operator
    'Implicit' must take one 'TE' type in parameter or result type`
    (`Explicit` alike). A generic record's own type is the open `TG<T>`:
    `Add(const A, B: TG<T>): TG<T>` compiles, while an operator over one
    instance, `Add(const A, B: TG<Integer>): TG<Integer>` or `Implicit(A:
    Integer): TG<Integer>`, is E2518 / E2521 naming `'TG<T>'`.
  - *The result type* is free (a comparison may return an Integer, `Add` a
    string) except for: `Inc`, `Dec`, `Include` and `Exclude`, whose result is
    the first parameter's type - `class operator Inc(const A: TA): Integer` is
    `E2519 First parameter type of operator 'Inc' and result type must be
    identical`; `True` and `False`, which return Boolean (another type is
    E2520); and a missing result (`class operator Equal(const A, B: TA);`),
    which is `E2023 Function needs result type`.
  - *The implementation heading* follows a method's (11.1.3): one with no
    declaration is `E2003 Undeclared identifier: 'Add'` (and `'Result'` in
    its body) - `class operator TC.Add(...)` below `TC = class end`,
    `class operator TR.Subtract` for a record declaring operators but not
    that one, `class operator TS.Implicit` for a record with none; a
    header of a declared operator with another parameter list is E2037.
  - *The directives* are a method's (11.1.3), in a method's order:
    `reintroduce`, `overload`, `static`, `inline`, a calling convention,
    `noreturn` and a hint directive compile after the heading (`class
    operator Implicit(A: Integer): TX; overload; inline;`), and one out
    of its order starts a field as after any method (`inline; overload;`:
    E2169). A binding directive is refused with a code of its own:
    `virtual`, `dynamic`, `override` and `message` on an operator are
    `E1030 Invalid compiler directive: 'virtual'`; `abstract` and `final`
    are E2167 / E2351 (11.6, rule 3); `forward` and `varargs` are no
    directives in a type's body (E2169). dcc64 37.0, 2026-12-20
    (`dynamic`, `override`, `message`, `abstract`, `final`, `varargs`:
    2026-12-21).
  - *Records only.* In a CLASS `class operator` is not recognised: `E2123
    PROCEDURE, FUNCTION, PROPERTY, or VAR expected` - the "records only"
    rule of ch.04 §4.12 is a syntax rule there (dcc64, a desktop target).
    A record and a record helper declare operators; a class, a class
    helper and an `object` do not (11.6).
  - After an E2393 in a record's declaration, or the E2123 in a class,
    dcc's reading of the rest of the type is unreliable: E2029, E2058,
    E2070, E2086 and E2004 rows follow on that and the next lines, their
    wording changing with the shape of the declaration. Only the first
    error is the rule (dcc64 37.0, 2026-11-22).
- *AST:* `OperatorDecl { opName, params[], resultType }` as a record member.

### 9.3.2 Operators at the use site

| | |
|---|---|
| **Introduced** | Delphi 2006 |
| **Deprecated** | - |
| **Status** | ✅ Current |

An operator token - or one of the intrinsics `Inc`, `Dec`, `Trunc`, `Round`,
`Include`, `Exclude` - applied to a record operand calls the `class
operator` of the token's name (9.3.1's table) that an operand's record
declares. The use site (ch.04) is written as for any type.

**Example**

```pascal
type
  TVec = record
    X, Y: Double;
    class operator Add(const A, B: TVec): TVec;
    class operator Multiply(const F: Single; const V: TVec): TVec;
    class operator Equal(const A, B: TVec): Boolean;
  end;
var
  A, B: TVec;
  F: Single;
begin
  A := A + B;          // TVec.Add
  A := F * B;          // TVec.Multiply: the record is the second operand
  if A = B then ;      // TVec.Equal; A <> B is E2015 - no NotEqual
end;
```

**Semantics & parsing notes**

- ⚠️ *Operator resolution is overload resolution.* The CANDIDATES for `A
  op B` - or `op A`, or the intrinsic's arguments - are the class
  operators of the token's name (9.3.1's table) declared by the record of
  ANY operand and by the record helpers in scope for it; which of them
  are viable, how they rank and when they tie is a call's (6.3.4 -
  6.3.6), with the operands as the arguments. No viable candidate is
  `E2015 Operator not applicable to this operand type`; a tie is E2251,
  which names the set as the word `operator` and the operator's NAME:
  `if A = V then` for a Variant `V` beside `Equal(TA, Integer)` and
  `Equal(TA, string)` is `E2251 Ambiguous overloaded call to 'operator
  Equal'`. dcc64 37.0, 2026-12-20.
  - *Either operand's record:* `A + B2` over a `TA` and a `TB2` calls
    `TB2.Add(const A: TA; const B: TB2): TB2` when only TB2 declares one,
    and `F * V` (a Single and a record) finds the record's `Multiply(const
    F: Single; const V: TVec)`. A RECORD HELPER's `class operator` is a
    candidate like the record's own: `Q + Q` compiles with `record helper
    for TQ` declaring `Add(A, B: TQ)` (dcc64 37.0, 2026-11-22).
  - *As a call chooses:* twelve operand lists picked the operator that a
    call of procedures with the same parameter lists picks - an Int64
    beside `(TA, Integer)` and `(TA, Cardinal)` the Cardinal one; `5`
    and `-5` beside `(TA, Byte)` and `(TA, ShortInt)` the ShortInt one, a
    Word and `200` the Byte one; `nil` beside `(TP, Pointer)` and `(TP,
    TObject)` the Pointer one; beside `(TA, Single)`, `(TA, Int64)` and
    `(TA, string)` a `5` the Int64 one, a Currency, an Extended and `1.5`
    the Single one, a Char and `'x'` the string one (dcc64 37.0,
    2026-12-20, each run beside the call).
  - ⚠️ *One departure - a helper's operator is preferred.* With IDENTICAL
    parameter lists a record helper's operator wins, with no E2251:
    against its own record's (`A * A` runs the helper's `Multiply(TA,
    TA)`, not TA's) and against the OTHER operand's record's (`A + B2`
    and `B2 + A` run the `Add` of TA's helper, not TB2's own; `A + B`
    runs the `Add` of TB's helper, not TA's own). By name a helper hides
    nothing: beside the helper's `Multiply(TA, Integer)`, `A * A` still
    calls the record's `Multiply(TA, TA)`. dcc64 37.0, 2026-12-20.
- *Each token is served by its own name alone; nothing is derived from a
  sibling.* With only `Equal`, `A <> B` is `E2015 Operator not applicable
  to this operand type`; with only `LessThan`, `A > B` is E2015; with only
  `Add`, `A - B`, `Inc(A)` and `Dec(A)` are E2015; with only `Include`,
  `Exclude(A, 1)` is E2015 (dcc64 37.0, 2026-11-29).
- ⚠️ *`and`/`or`/`xor` have TWO operator names each, and the `Bitwise` one
  wins.* `A and B` calls `LogicalAnd` when the record declares only that,
  `BitwiseAnd` when it declares only that, and `BitwiseAnd` when it declares
  both (likewise `or` -> `LogicalOr`/`BitwiseOr`, `xor` ->
  `LogicalXor`/`BitwiseXor`). Unary `not` has only `LogicalNot`. dcc64
  37.0, 2026-10-30.
- *More of the same rule* (dcc64 37.0, 2026-11-07): beside `Add(TC,
  Integer): TC` and `Add(TC, Double): string` a Byte or an Integer takes
  the Integer one, a Single or a Double the Double one; beside
  `Multiply(TC, Int64)` and `Multiply(TC, Single)` an Integer or a Byte
  takes Int64, a Double the (lossy) Single one. Overloads may differ in
  result type (`Multiply(TVec, TVec): Single` beside `Multiply(TVec,
  Single): TVec`). A user conversion reaches an operand as it reaches an
  argument - `C - I` calls `Subtract(const A: TC; B: TS)` through TS's
  `Implicit(A: Integer): TS` - and an `Explicit` never does: with only
  `Explicit(A: Integer): TE`, `C - I` against `Subtract(const A: TC; B:
  TE)` is E2015.
- *The expression's type is the chosen operator's declared result,
  comparisons included:* `(B - A).Len` is a member access on that result,
  and a comparison operator need not return Boolean - with `class operator
  Equal(const A, B: TA): Integer`, `Writeln(A = B)` prints the Integer
  (dcc64 37.0, 2026-11-29).
- *The intrinsic names take a RECORD operand to the operator:* `Trunc(A)`
  and `Round(A)` are the operator's result, whatever it is: with `class
  operator Trunc(A: TV): TV` `A := Trunc(A)` compiles and `I := Trunc(A)`
  is `E2010 'Integer' and 'TV'`; with `Round(A: TV): Integer` `A :=
  Round(A)` is `E2010 'TV' and 'Integer'`; a record declaring neither is
  E2015 there (dcc64 37.0, 2026-12-18). `Inc(A)`, `Dec(A)`,
  `Include(A, E)` and `Exclude(A, E)` call the operator and store its
  result back into `A`; so their result type must be the first
  parameter's (9.3.1, E2519). The two-argument `Inc(A, 2)` / `Dec(A, 2)`
  reach no operator: E2015 (dcc64 37.0, 2026-11-29).
- *`True`* lets the record stand where a Boolean value is required: with
  `class operator True(const A: TA): Boolean` declared, `if A then`,
  `while A do`, `repeat ... until A`, an inline `if A then 1 else 2`,
  `B := A` for a Boolean `B`, a Boolean argument, `Assert(A)` and
  `Boolean(A)` compile and call it. It is no operand of a Boolean
  operator: `A and B`, `A or B`, `not A` and `A and True` stay E2015.
  `False` is accepted as a declaration and never called: with `False`
  alone `if A then` is `E2012 Type of expression must be BOOLEAN`.
  `OnesComplement` is accepted and never called either: `not A` with it
  alone is E2015, and beside `LogicalNot` `not` calls `LogicalNot` (dcc64
  37.0, 2026-11-29).
- ⚠️ *Only the operand records' own operators apply* - the candidate set
  above has nothing else in it (dcc64 37.0, 2026-11-22):
  - a record with no operator of the token's name is E2015 for every
    operator - `Q + Q`, `Q * 2`, `not Q`, `Q = Q` (no built-in record
    equality), a Variant operand too (`V + Q`);
  - a declared operator the operands do not fit is E2015 as well (`A + A`
    beside `Add(A: TA; B: Integer)`, while `A + 1` compiles);
  - an `Implicit` to a type that has the operator built in is NOT used
    (`I + 1`, `I + I`, `-I`, `I > 1` for a record whose only operator is
    `Implicit(A: TI): Integer`; likewise to Double, Boolean and Variant:
    `D + RD`, `B and RB`, `V + RV`) - except to a STRING type against a
    string operand: with `Implicit(A: TS): string`, `S + RS`, `RS + S`,
    `'ab' + RS`, `RS = 'ab'` and `RS < S` compile, while against a Char
    (`'a' + RS`, `RS = 'a'`) and between two such records (`RS + RS`) it
    is E2015.

### 9.3.3 Conversion operators `Implicit` / `Explicit`

| | |
|---|---|
| **Introduced** | Delphi 2006 |
| **Deprecated** | - |
| **Status** | ✅ Current |

`Implicit` and `Explicit` define conversions between the record and other
types. `Implicit` converts wherever a value goes to a target - an
assignment, an argument, an operand (9.3.2); `Explicit` is reached by a
cast alone.

**Example**

```pascal
type
  TMeters = record
    V: Double;
    class operator Implicit(A: Double): TMeters;
    class operator Explicit(const A: TMeters): Integer;
  end;
var
  M: TMeters;
  I: Integer;
begin
  M := 2.5;            // Implicit(Double): TMeters
  I := Integer(M);     // Explicit; I := M is E2010
end;
```

**Semantics & parsing notes**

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
  another user conversion is 6.3.5. dcc64 37.0, 2026-11-05.
- ⚠️ *Where `Implicit` is NOT applied.* It converts at a conversion site
  (2.6.5), not where a position judges its operand by the operand's own
  type. With `TI` declaring `Implicit(const A: TI): Integer` and `R: TI`
  (dcc64 37.0, 2026-12-20):
  - not applied: an array's or a string's index (`A[R]`, `S[R]`: `E2010
    Incompatible types: 'Integer' and 'TI'`), a `case` selector (`case R
    of`: `E2001 Ordinal type required`), a set constructor's element
    (`[R]`: E2001), `Writeln(R)` - and `Writeln(St)` of a record with an
    `Implicit` to string - (`E2054 Illegal type in Write/Writeln
    statement`), `High(R)` (E2008), a branch of an if-expression (`if
    True then R else 2`: `E2010 'TI' and 'Integer'`);
  - applied: the bounds of a `for` (`for I := R to 3`), the condition of
    `if` and `while` (an `Implicit` to Boolean; an if-expression's too),
    an intrinsic's value argument (`SetLength(D, R)`, `Inc(I, R)`,
    `Copy(S, R, 1)`, `Ord(R)`, `Succ(R)`, `Length(St)`, `Str(R, S)`,
    `Val(St, I, Code)`), the left operand of `in`, a cast (`Integer(R)`,
    `string(St)`), an element assigned (`A[1] := R`), `Result := R` and
    `Exit(R)`.
- *`nil` reaches a record through `Implicit`:* with `class operator
  Implicit(Value: Pointer): TPtrRec` (or a class parameter, `Implicit(const
  Value: TStream)`), `Q := nil` compiles
  and runs the operator; a record without one rejects it, `E2010
  Incompatible types: 'TPlain' and 'Pointer'` - dcc names the literal's
  type `Pointer` (dcc64 37.0, 2026-10-12).
- ⚠️ *`Implicit`/`Explicit` may overload by RESULT TYPE ALONE* - an
  exception to the routine-overloading rule (ch.06) that two overloads
  cannot differ only by return type. Two `class operator Implicit` declarations
  on the same record, with the same parameter list but different result types
  (e.g. `Implicit(A: TFoo): Integer` and `Implicit(A: TFoo): string`), both
  compile and each fires at its own site (dcc32 37.0):
  `I := F` (target `Integer`) calls the `Integer`-returning overload,
  `S := F` (target `string`) the `string`-returning one. What tells them
  apart is the **target type** at the use site, so the candidates of these
  two operators are distinguished by parameter types and result type
  together, where ordinary overloads are distinguished by parameters alone.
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
  statement's only one. dcc64 37.0, 2026-11-07.

---

## 9.4 Custom managed records

### 9.4.1 `Initialize` / `Finalize` / `Assign` operators

| | |
|---|---|
| **Introduced** | 10.4 Sydney (2020) |
| **Deprecated** | - |
| **Status** | ✅ Current |

A record can define lifetime hooks run automatically when an instance is
created, destroyed, or copied - enabling RAII-style value types (smart pointers,
scope guards).

**Grammar**

```ebnf
ManagedOp = "class" "operator" "Initialize" [ "(" "out" Ident ":" TypeRef ")" ] ";"
          | "class" "operator" "Finalize"   [ "(" "var" Ident ":" TypeRef ")" ] ";"
          | "class" "operator" "Assign"
              "(" "var" Ident ":" TypeRef ";"
                  ( "const" "[" "Ref" "]" | "var" ) Ident ":" TypeRef ")" ";" ;
(* pre-13.0: explicit param required; 13.0: optional (implicit Self), 9.4.2 *)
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

- ⚠️ A record with **any** of these operators becomes a **managed type** - it gets
  automatic init/finalize/copy codegen and is refused at the
  unmanaged-only positions, each with its "managed record" code (the
  table of 20.3.1): a field of a variant part (E2651, 9.1.3), the element
  of a file type (E2652, 10.2.1), the argument of an `unmanaged`
  constraint (E2668, 16.4.1) - dcc64 37.0, 2026-11-29.
- `Initialize` runs on every instance creation (locals, fields, array elements);
  `Finalize` on destruction; `Assign` replaces the default field-copy.
- *The parameters' modes and types are fixed* (dcc64 37.0, 2026-11-21):
  - `Initialize` takes one `out` parameter of the record's own type:
    `var`, `const`, by value and `out A: Integer` are all `E2644 The
    parameter of Initialize operator must be a out parameter of the
    container type`;
  - `Finalize` takes one `var` parameter of it: `out`, `const`, by value
    and `var A: Integer` are E2645 (`... must be a var parameter ...`);
  - `Assign` takes a `var` parameter of the record (`out` or `const` there,
    and `var A: Integer`, is `E2617 First parameter of Assign operator must
    be a var parameter of the container type`), then a `var` or `const
    [Ref]` one of the record (by value, plain `const` and `var B: Integer`
    are `E2618 Second parameter of Assign operator must be a const[Ref] or
    var parameter of the container type`); `Assign(out A; var B)` is the
    E2617 alone.

  A generic record names itself with its parameters (`Initialize(out A:
  TG<T>)` compiles). The counts are 9.3.1's E2640 / E2641 / E2616.
- ⚠️ *Which operators run on a call,* for a
  managed record `TMgd` (dcc32 37.0):
  - **By value** (`procedure P(M: TMgd)`): the callee's local parameter slot
    gets `Initialize`, then `Assign` copies the caller's argument into it -
    `M` inside `P` is a genuine independent copy - and `Finalize` runs on that
    local slot when `P` returns. A by-value managed-record parameter is exactly
    as expensive as a local variable built by assignment.
  - **`const`, `var`, and `const [ref]`** (`procedure P(const M: TMgd)` /
    `var` / `const [ref]`): **none** of the three operators run. All three
    pass a reference to the caller's own instance - no copy is made, so there
    is nothing to `Initialize`, `Assign`, or later `Finalize` on the callee's
    side.
  - **Function result of a managed-record type:** the function's hidden
    `Result` variable gets `Initialize` on entry (like any local of that type);
    on `Dest := SomeFunc`, the returned value is copied into `Dest` via
    `Assign`, and the temporary `Result` is then `Finalize`d - as for a
    by-value parameter: `Initialize` (for the
    temporary) + `Assign` (into the receiver) + `Finalize` (of the temporary).

  So whether the position COPIES is what decides: by-value and
  function-result positions copy (all three operators may run);
  `const`/`var`/`const [ref]` never copy (none run).
- ⚠️ *Managed records are finalized on exception unwind* - no `try-finally`
  needed. A local managed-record variable that has already had `Initialize`
  run, in a procedure that then raises before reaching its own end, still gets
  `Finalize` called on unwind, before the exception reaches its handler
  (dcc32 37.0: a local `TMgd` created, then `raise
  Exception.Create(...)` immediately after - `Finalize` runs
  *before* the `except` block) - the implicit cleanup a `try-finally` would
  give, for every managed local in the unwound frames.
- *AST:* tag the `RecordType` `managed: true` and keep the three operator nodes.

### 9.4.2 Implicit `Self` in `Initialize`/`Finalize` (13.0)

| | |
|---|---|
| **Introduced** | 13.0 Florence (2025) |
| **Deprecated** | - |
| **Status** | ✅ Current |

From 13.0 the `Initialize`/`Finalize` operators may omit their parameter;
an implicit `Self` is provided.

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
  was **required**; from 13.0 it is **optional**, and with the parameter
  absent `Self` is the instance. On the two
  earlier compilers `class operator Initialize;` is `E2640 Initialize
  operator only allowed in record type and takes one out parameter`,
  `class operator Finalize;` `E2641`, and a bare field name in the body
  `E2124 Instance member 'X' inaccessible here` (dcc64 36.0 and 35.0,
  2026-11-29); dcc64 37.0 compiles all three.
- Applies only to `Initialize`/`Finalize` (not `Assign`, which needs its two
  explicit parameters).
- In the parameterless form the body reaches the instance by bare field
  names (the implicit `Self`): `class operator Initialize; begin X := 5; end` sets
  the local's `X` (a later `Writeln(A.X)` prints 5) and the parameterless
  `Finalize` reads it back - the implementation header is
  `class operator T1.Initialize;` with no list. dcc64 37.0, 2026-10-30.
