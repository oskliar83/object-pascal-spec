# 03 - Variables & Constants

Declarations of mutable and immutable storage, including the modern **inline
variable** form and its type inference, which materially affects scope
resolution inside a block.

Shared productions (`TypeRef`, `Expression`, `ConstExpr`, `Block`) → [Appendix
B](B-lexical-grammar.md).

## Chapter grammar umbrella

```ebnf
VarSection = "var" VarDecl { VarDecl }
           | "threadvar" ThreadVarDecl { ThreadVarDecl } ;
VarDecl    = IdentList ":" TypeRef VarTail ";" ;
VarTail    = [ HintDirectives ] [ "=" TypedConstValue [ HintDirectives ] ]   (* hints before the value, after it, or both *)
           | "absolute" AbsoluteTarget ;                  (* overlay, 3.1.4; no hint *)
ThreadVarDecl = IdentList ":" TypeRef [ HintDirectives ] ";" ;   (* no value, no absolute - 3.1.5 *)

ConstSection  = "const" ConstDecl { ConstDecl }
              | "resourcestring" ResStringDecl { ResStringDecl } ;
ConstDecl     = Ident "=" ConstExpr [ HintDirectives ] ";"                      (* true constant, 3.2.1 *)
              | Ident ":" TypeRef "=" TypedConstValue [ HintDirectives ] ";" ;  (* typed constant, 3.2.2 *)
ResStringDecl = Ident "=" ConstExpr [ HintDirectives ] ";" ;                    (* never typed, 3.2.3 *)

TypedConstValue = ConstExpr
                | "(" TypedConstValue { "," TypedConstValue } ")"       (* a static array, a level per dimension *)
                | "(" [ FieldInit { ";" FieldInit } [ ";" ] ] ")" ;     (* a record *)
FieldInit       = Ident ":" TypedConstValue ;
(* what a "(" opens is decided by the declared type - the forms per type: 3.2.2 *)
```

A hint directive on a variable or a constant comes BEFORE the declaration's
`;`. These compile: `W: Integer = 5 deprecated;`, `W2: Integer deprecated =
6;`, `W3: Integer deprecated;`, `K = 5 platform;`, `K2: Integer = 5
deprecated 'y';` and a resourcestring `S1 = 'a' deprecated;`. After the
`;` a hint word starts the next declaration: `var W: Integer = 5;
deprecated;` is `E2029 ',' or ':' expected but ';' found`, `const K = 5;
platform;` is `E2029 '=' expected but ';' found`. A variable takes hints
on both sides of its value at once - `W: Integer platform = 6 deprecated;`,
`deprecated = 6 platform`, `platform = 6 platform`, `platform library = 6
experimental` compile - and only `deprecated` written twice is refused, as
everywhere (`Integer deprecated = 6 deprecated` - `E1030 Invalid compiler
directive: 'DEPRECATED'`, 2.5.2; dcc64 37.0, 2026-12-20). Refused too: a
hint before `absolute`
(`E1030 Invalid compiler directive: 'absolute'`) or after `absolute X`
(`E2029 ';' expected but identifier 'deprecated' found`), and a hint
between a typed constant's type and its `=` (`E2029 '=' expected but
identifier 'deprecated' found`) - unlike a variable's. dcc64 37.0,
2026-10-31.

---

## 3.1 Variables

### 3.1.1 Variable declaration (`var` section)

| | |
|---|---|
| **Introduced** | Pascal (pre-1995) |
| **Deprecated** | - |
| **Status** | ✅ Current |

Declares one or more named, typed storage locations.

**Grammar**

```ebnf
VarDecl = IdentList ":" TypeRef VarTail ";" ;   (* VarTail - value, hint, absolute: the chapter umbrella *)
```

**Example**

```pascal
var
  X, Y: Integer;
  Name: string;
```

**Semantics & parsing notes**

- Multiple identifiers share one type (`X, Y: Integer`).
- A `var` section may appear at unit level, in a routine `Block`, and in a class
  (as fields, ch.11). Declaration sections may **interleave** with `const`/`type`
  in any order (B.12).
- ⚠️ *A statement in a routine's `var` section* - the `begin` forgotten,
  `procedure Tmp; var A: Integer; A := 1; end;` - is read as a declaration:
  `A` again is `E2004 Identifier redeclared: 'A'` at it (another name is
  `E2029 ',' or ':' expected but ':=' found`), and that one row is all the
  compiler says of the routine; no missing `begin`, no `;` after the `end`.
  The next routine is read as before (dcc32 37.0, 2026-12-11).
- *AST:* one `VarDecl { names[], type, init? }` (or split per name). A tree
  that keeps the names, the type and the initializer as bare sibling nodes
  must record where the names end: `P, T: C` and `P: T = C` (3.1.2) are both
  three identifiers, and so are a parameter's `(A, T: X)` and `(A: T = X)`
  (6.2). Only the separators tell them apart, so without the mark every
  consumer of the tree has to re-read the tokens.

### 3.1.2 Initialized (global) variables

| | |
|---|---|
| **Introduced** | Delphi 2 (global init) |
| **Deprecated** | - |
| **Status** | ✅ Current |

A variable of a unit, program or library may be given an initial value with
`=` and a constant value. Only legal for a **single** identifier (not an
`IdentList`), and not for a routine's local. (An inline variable's `:=
Expression` is another construct - 3.1.3.)

**Example**

```pascal
var
  Counter: Integer = 0;
  Greeting: string = 'Hi';
```

**Semantics & parsing notes**

- The initializer must be a **constant expression**, or for a structured
  type the aggregate of them - the value forms are a typed constant's, type
  by type, with the same errors (3.2.2, which owns the table).
- ⚠️ *Who may not be initialized* - this note owns the three errors. Only
  one identifier may be initialized - `var A, B: Integer = 0;` is
  `E2196 Cannot initialize multiple variables` (dcc64 37.0), an inline
  `var X, Y := 5;` alike (3.1.3). A routine's
  local `var` section takes no initializer at all, for one name as for several:
  `E2195 Cannot initialize local variables`. A `threadvar` takes none:
  `E2194 Cannot initialize thread local variables` (3.1.5). Both rows of
  a `var` section stand at the value's
  first token (`var A, B: Integer = 0;` - E2196 at the `0`; `procedure P; var V:
  Integer = 5;` - E2195 at the `5`). A value that is no single token runs
  on: dcc reads the next line's names into it (`E2066`, `E2014` on the
  next statement), a recovery cascade of the one error. dcc64 37.0,
  2026-12-15.
- *A hint directive may sit BETWEEN the type and the initializer*
  (`Default8087CW: Word platform = $033F;`) or after the value - the
  positions are the chapter umbrella's.
- ⚠️ *Procedural-type variables put the calling convention after the `;`, and
  may still carry an initializer after it:*
  `FreeMethods: procedure; cdecl = nil;`. The directives are the procedural type's (6.6.1)
  and the initializer is the variable's - a name in it is a reference like any
  other. A typed constant (`const C: procedure; cdecl = CP;`), an inline const
  and an inline var (`var P: procedure; stdcall := SP;`) take the same shape
  (dcc64 37.0).
- Uninitialized globals are zero-filled; uninitialized **locals** are *not*,
  those of a managed type excepted (their lifetime: 3.3.1).

### 3.1.3 Inline variables & type inference

| | |
|---|---|
| **Introduced** | 10.3 Rio (2018) |
| **Deprecated** | - |
| **Status** | ✅ Current |

A `var` (or `const`) declaration that appears **as a statement inside a block**,
scoped from its point of declaration. With an initializer and no type, the type
is **inferred**.

**Grammar**

```ebnf
InlineVarStmt   = "var" { AttributeGroup } IdentList [ ":" TypeRef ] [ ":=" Expression ] ;
InlineConstStmt = "const" { AttributeGroup } Ident [ ":" TypeRef ] "=" Expression ;
(* Both are statements (ch.05, SimpleStatement): the ";" after one is
   StatementList's separator. One name per inline constant: `const A, B = 1;`
   is `E2029 '=' expected but ',' found` (dcc64 37.0, 2026-11-29).
   note ':=' for the variable, an executable initializer, vs '=' for a section ConstExpr.
   AttributeGroup (ch.19 §19.3.2): `var [A] I := 1;` compiles - dcc64 37.0,
   2026-10-30 - and so does `const [A] K = 1;` (dcc64 37.0, 2026-11-29).
   Multiple names are legal: `var V, S: string;`.
   TypeRef is the FULL B.11 production, structural forms included - see the
   notes below.
   dcc also reads one as an OPERAND with no value, wherever an expression
   starts: `(var X := 1);` alone compiles (H2077 for X), and X is declared
   from there on; `I := (var X := 1);`, `I := var X := 1;` and `I := (const
   X = 1);` are `E2010 Incompatible types: 'Integer' and 'procedure, untyped
   pointer or untyped parameter'`, `1 + (var X := 1)` is E2008, `P(var X :=
   1)` to a value parameter is E2010, to an untyped const parameter E2036,
   and `if (var X := 1) then` is E2012 (dcc64 37.0, 2026-12-18). The
   E2010 names whatever the target is - `V := (var A := 1)` 'Variant',
   `Pt := (var C := 1)` 'Pointer', `O := (const E = 1)` 'TObject' - and
   the variable is initialized by its value: `(var X := 1); I := X;`
   compiles with no W1036, `(var Y := 1);` with nothing after it is H2077
   for Y (dcc64 37.0, 2026-12-20). A declaration of no value is the only
   thing it can be: no program uses it to compute. *)
```

**Example**

```pascal
begin
  var I: Integer := 0;
  var Name := Edit1.Text;     // inferred as string
  for var K := 1 to 10 do ... // inline counter (see 05 §5.5.1)
end;
```

**Semantics & parsing notes**

- ⚠️ *Two different initializer tokens:* a classic section `VarDecl` uses `= ConstExpr`
  (constant, compile-time); an inline `var` statement uses `:= Expression` (runtime,
  any expression). The two are told apart by position: a statement position
  is the inline form. ⚠️ *Neither type nor value:* `var Q;` is `E2029 ':'
  expected but ';' found`, `const C;` and a typed `const C: Integer;` with
  no value `E2029 '=' expected but ';' found` (dcc64 37.0, 2026-12-11).
- ⚠️ *Only one name may be initialized:* `var X, Y := 5;` is `E2196 Cannot
  initialize multiple variables` (dcc 37.0), and so is the typed
  `var X, Y: Integer := 5;` (dcc64 37.0), the row at the `:=` (3.1.2 owns
  the error). An inline `const` declares ONE name (the grammar above).
- ⚠️ *The `:` slot takes full structural type syntax, not just named type
  references:* `var A: array[0..1] of Byte;` and `var S: set of Byte;` both
  compile inside a `begin`/`end` block (dcc64, 2026-08). The `TypeRef`
  in the grammar above therefore means the complete B.11 production
  (`array`/`set`/`record`/`^`/`string[N]` bodies included), not merely
  `TypeName`.
- ⚠️ *Inline `const` keeps the `=` token but drops the constant-expression
  requirement.* An inline `const` (a `const` declaration appearing as a
  statement inside a block) is written `const Ident [: TypeRef] = Expression;`
  - still `=`, not `:=` (`const X := Expr;` is
  `E2029 '=' expected but ':=' found`) - but unlike a section-level
  `ConstDecl` (B.10/3.2.1), the right-hand side may be **any** expression, not
  just one evaluable at compile time. dcc32 37.0 accepts, inside a routine
  body, both `const X = SomeFunc;` (a function call) and
  `const Y: Integer = GVar + 1;` (an expression over a plain variable), and
  both run at the declaration's position, taking whatever value the
  expression has there. The identical declaration at unit/section scope is
  rejected: `E2026 Constant expression expected`. Type inference for an
  untyped inline `const` follows the same rule as inline `var` - the static
  type of the initializer expression, not a narrowed constant-folded type.
- *An inline `const` is a read-only local variable, never a constant
  expression* - whatever its initializer. After `const K = 5;` in a block,
  `case G of K: ; end` and `var A: array[0..K] of Byte;` are each `E2026
  Constant expression expected`. Its type is the inline variable's: `K` is
  an Integer (4 bytes, `K.MaxValue` 2147483647, `F(K)` takes `F(Integer)`
  beside `F(ShortInt)`) where the section constant `KS = 5` is a ShortInt
  (3.2.1); `const C = 'a'` a Char; `const R = 1.5` a Currency under dcc64
  and an Extended under dcc32. dcc64 / dcc32 37.0, 2026-11-29.
- *Type inference:* with `:=` and no `: TypeRef`, the type is the static type of the
  initializer expression - but for an integer, a real and a literal, whose
  rules are the next notes. `var X := 1` ⇒ `Integer`.
- ⚠️ *What an INTEGER initializer infers* - four cases, the first that
  fits (dcc64 37.0, 2026-12-20 and 2026-12-21; dcc32 the same):
  1. *A constant whose own type is Cardinal, Int64 or UInt64* - by its
     value or by a cast (2.2.1, 4.2.1) - keeps it: `2147483648`,
     `Cardinal(100000)` a Cardinal, `4294967296`, `Int64(5) + 1` an Int64
     (the literals are listed below).
  2. *A constant from 65536 to 2147483647, and `SizeOf(...)` whatever its
     value,* infers an ANONYMOUS SUBRANGE `0..2147483647`, not Integer:
     `65536`, `$10000`, `2147483647`, `(100000)`, `+100000`, a named `K =
     100000`, a fold of that value however its operands are typed (`65535
     + 1`, `1073741824 + 0`, `High(Integer) - 1`, `High(Word) + 1`,
     `Integer(100000) + 0`, `Cardinal(100000) + 1`, `Succ(100000)`,
     `Ord(100000)`, `Length('abc') + 100000`, `KS * 100000`),
     `SizeOf(Integer)` and a constant named from it (`KSz =
     SizeOf(Integer)`). An inline `const E = 100000` is of it too, and so
     is a variable inferred from E. Unless a cast or an intrinsic standing
     ALONE fixes Integer: `Integer(100000)`, `High(Integer)`, `MaxInt`,
     `Abs(-100000)` are Integers.
  3. *Every other integer constant is an Integer* - a value up to 65535
     (`65535`, `65536 - 1`, `KS + 0`, `SizeOf(Integer) * 1`, `SizeOf(B) +
     1`), a negative one (`-65536`, `-2147483647`), `Length('abc')`,
     `Ord('a')`, `Default(Integer)`, `Low(TSub)`, and a constant typed
     narrower than Integer (`Word(40000)`, `Word(5)` - the next note).
  4. *A value that is no constant keeps its static type,* an operator's
     being what 4.2.1 computes with the range 2.6.3 reads: `-B`, `B - B`,
     `Succ(B)` and `High(B)` of a Byte are Integers, `B and W` and
     `Hi(W)` Words, `not B` and `Ord(B)` Bytes, `Trunc(D)` an Int64 - and
     `B + B`, `B * 2`, `B + 1`, `B + 100000`, `B div 2`, `B shl 2` and `W
     * W`, whose values cannot be negative, the anonymous `0..2147483647`
     of case 2.

  The anonymous subrange is a 4-byte type of its own: `Low(X)` is 0,
  `High(X)` 2147483647, `X := -1` is `E1012`, a `var A: Integer` parameter
  refuses X (`E2033 ...: Integer and signed 32-bit integer`, 2.6.4), and
  TypeInfo names it `:2`; `Inc(X, -200000)` and `X := X - 200000` compile,
  `X.ToString` compiles, and among `F(Integer)`, `F(Cardinal)` and
  `F(Int64)` X takes `F(Integer)`. So `var b := 65536; b := -1;` is an
  error where `var a := 65535; a := -1;` compiles. A `for var` counter:
  5.5.1; generic inference from such a value: 16.5.1.
- ⚠️ *An integer CONSTANT narrower than Integer infers an Integer.* A
  typecast of a constant, `Low` / `High` of a type, a subrange cast, an
  operator over them and a true constant typed so (3.2.1) all fix a type of
  their own for member access, yet `var X := Byte(5)`, `var X := Word(5) +
  1`, `var X := Low(Byte)`, `var X := TSub(5)` (`TSub = 1..10`) and `var X
  := KB` over `const KB = Byte(5)` are Integers: `X := 300` compiles, and
  `High(X)` is 2147483647. `Cardinal(5)` stays a Cardinal (`X := -1` is
  E1012), `Int64(5)` an Int64, `UInt64(5)` a UInt64; `Default(T)` of an
  integer type is such a constant (`var X := Default(Word)` and
  `Default(ShortInt)` are Integers, `Default(Cardinal)` a Cardinal - dcc32 /
  dcc64 37.0, 2026-12-11); a cast of a variable
  keeps its type (`var F := Byte(V)` is a Byte, `F := 300` E1012); an
  enumeration and a Boolean cast keep theirs (`TE(1)`, `ByteBool(1)`).
  dcc64 37.0, 2026-12-02.
- ⚠️ *A REAL value infers an Extended, whatever real type it has.* `var X
  := D` over a Double, a Single, a Real, a typed constant `KD: Double`, a
  field, an element `Arr[0]` of an `array of Single`, a function result
  (`Now`, a TDateTime), `Double(I)`, `(D)`, `Default(Double)`, `Si + Si`
  and `if C then D else Si` are all Extendeds: `TypeInfo` names Extended,
  SizeOf is 10 under dcc32. Under dcc64, where Extended is Double-sized
  (2.3.1), TypeInfo still names Extended - a type of its own there,
  `TypeInfo(Double) <> TypeInfo(Extended)` - with SizeOf 8; a Currency and
  a Comp keep their own types there (`var X := Cu`, `Cu * 2`,
  `Default(Currency)` are Currencies, `var X := Co` a Comp), while dcc32
  infers an Extended from them too. An inline `const` the same (`const C =
  D` is an Extended). dcc32 / dcc64 37.0, 2026-12-11.
- ⚠️ *What a LITERAL initializer infers* (dcc32 and dcc64 37.0):
  - an integer literal takes the first type of the integer ladder (2.2.1)
    from `Integer` on - `Integer`, `Cardinal`, `Int64`, `UInt64` - that
    holds its value **after the sign is applied**, the Integer step being
    the Integer or the anonymous `0..2147483647` of the note above
    (`65536` to `2147483647`): `2147483648` and `$FFFFFFFF` ⇒ Cardinal,
    `4294967296` ⇒ Int64,
    `18446744073709551615` ⇒ UInt64; `-2147483648` ⇒ Integer,
    `-2147483649` ⇒ Int64. Anything above `High(Int64)` is UInt64 in every
    radix: `9223372036854775808`, `$8000000000000000` and a binary 2^63 ⇒
    UInt64, while `-9223372036854775808` ⇒ Int64 (the sign applies first).
    Past the ends dcc rejects the literal: `18446744073709551616` is `E2102
    Integer constant too large`, `-9223372036854775809` and
    `-18446744073709551615` are `E2099 Overflow in conversion or arithmetic
    operation`. A folded constant expression takes its OPERATOR's type
    (4.2.1), not the narrowest type of its value: `5000000000 + 1` ⇒ Int64,
    but `9223372036854775808 - 1` ⇒ UInt64 although its value fits Int64,
    and `18446744073709551615 div 2` ⇒ UInt64. A named true constant carries
    the type it was inferred with (`const CBig = 5000000000; var X := CBig`
    ⇒ Int64; `const K = 18446744073709551615; var X := K` ⇒ UInt64).
  - a UInt64 literal is a UInt64 VALUE to every operator and overload
    choice - only UInt64 holds it, so no constant reading narrows it: `I +
    18446744073709551615`, `I64 + 9223372036854775808` (both W1073), `B +
    9223372036854775808` and `C + 18446744073709551615` ⇒ UInt64;
    `F(18446744073709551615)` and `F(9223372036854775808)` take `F(X:
    UInt64)` over `F(X: Integer)`, and with `C(X: Double)` declared before
    `C(X: Int64)` the call `C(18446744073709551615)` takes `C(Double)` while
    `C(5000000000)` takes `C(Int64)`. dcc64 37.0, 2026-11-05 (the inferred
    types and both C calls dcc32 37.0 alike).
  - a real literal is `Extended` on Win32. **On Win64 a real literal written
    without an exponent, with at most four fractional digits and inside
    Currency's range is `Currency`**: `1.5`, `0.1`, `2.0`, `1.50`, `-1.5`,
    `1.5 + 1.5` and `922337203685477.5807` ⇒ Currency, while `3.14159`,
    `1.50000`, `1e3`, `1.5e0`, `922337203685478.0` and `A / 2` ⇒ Extended.
    `X.ToString` compiles either way, but `X.Exponent` - an Extended's
    member - is E2003 on Win64. The split follows
    `Extended`'s size (2.3.1), not the pointer's: `var X := 1.5` is a
    Currency wherever Extended is 8 bytes - Win64, Android (32- and
    64-bit), OSXARM64, iOS - and an Extended where it is wider - Win32 and
    OSX64 (dcc32, dcc64, dccaarm, dccaarm64, dccosx64, dccosxarm64,
    dcciosarm64 37.0, 2026-11-29).
  - a string literal denoting exactly one UTF-16 unit is `Char` (`'a'`,
    `''''`, `#65`, `#$41`, `^M`); anything else is `string` (`''`, `'ab'`,
    `'a'#0`, `#$1F600` - a surrogate pair).
  - `True` ⇒ Boolean; `@X` ⇒ Pointer under the default `{$T-}`, a typed
    `^T` under `{$TYPEDADDRESS ON}` (4.8); `nil` is a `Pointer` (`var P :=
    nil`, then `P := @I` and `PI := P` for a PInteger compile); a bare
    class name ⇒ an anonymous class-reference type.
  - `[...]` of plain elements is an anonymous DYNAMIC ARRAY, not a set
    (8.2.2): after `var X := [1, 2, 3]`, `SizeOf(X)` is a pointer's,
    `Length(X)` is 3 and `2 in X` is `E2015 Operator not applicable to this
    operand type`; the same for `[ea, eb]`, `['a', 'b']`, `[True]`. The
    element type is the elements' common one by the rules above (`[1, 2]`
    an `array of Integer`, `[1, 5000000000]` of Int64, `['a', 'bc']` of
    string); elements of two kinds (`[1, 'a']`, `[1.5, 2]`) are `E2624
    Couldn't infer dynamic array element type from different element
    types`, and `[]` is `E2623 Couldn't infer dynamic array element type`.
    Both errors belong to an INFERRED element type only (dcc64 37.0,
    2026-12-17): `var X := [..]`, an inline `const K = [..]` and `for var
    E in [..]` (5.5.2); `for R in [1.5, 2]` over a declared `R: Double`
    compiles. The kinds that never meet in one constructor: the integers,
    the reals (Currency and Comp each a kind of their own), the characters
    and strings together (`['a', 'bc']` is fine), Boolean, an enumeration,
    Variant, a class, an interface, a pointer with `nil`; two different
    enumerations are E2010 instead. An initializer that names a PROCEDURE
    called - `var Y := P0()`, `var Y := Q(1)` where overload resolution
    picks a procedure, a bare `Writeln` - is `E2639 Couldn't infer variable
    type from procedure result`; a procedure's bare name (`var Y := P0`), a
    method's (`O.M`, `TC.CM`) gives a procedural variable and compiles.
    The type is the variable's own: `X := [5]` compiles, a `TArray<Integer>`
    does not take X (`E2010 Incompatible types: 'TArray<Integer>' and
    'array of Integer'`). A constructor with a RANGE element is a set:
    `var S := [1..3]` and `[1, 2..3]` have `SizeOf` 1 and `2 in S`
    compiles. So is a variable initialized from a section-level set
    constant (`const KS = [1, 2]; var S := KS`, 3.2.1) - while an inline
    `const KA = [1, 2, 3]` is the dynamic array again. dcc64 / dcc32 37.0,
    2026-11-29.
  - an anonymous method is a method reference of an anonymous type: `var Q
    := procedure begin ... end;` compiles and `Q()` calls it (dcc64 37.0,
    2026-11-29).
- ⚠️ *A routine name as the initializer is a CALL when the routine needs no
  arguments* (6.6.1 - parameterless, or every parameter defaulted): `var N :=
  GF.Add` with `Add: TStringList; overload` beside `Add(A: Integer): Integer;
  overload` infers TStringList. A routine that still requires an argument is
  `E2035 Not enough actual parameters`, not a procedural value. A
  parameterless PROCEDURE is not called: `var X := Foo` (`procedure Foo`)
  compiles, does not run Foo, and gives X a type the compiler names
  `Procedure` (`SizeOf(X)` is 8 on Win64) that cannot be called - `X;` is
  `E2014 Statement expected, but expression of type 'Procedure' found`.
  dcc64 37.0, 2026-11-09.
- *A `+` over string constants has the type the operator gives its
  operands' types* (4.7), written in place or as a true constant's value
  (`KL = 'lit' + sLineBreak; var X := KL` - the constant's type is the
  variable's). A literal is a Unicode operand - but one `#$80`..`#$FF`
  escape, an AnsiChar (7.3.2) - and nothing folds to a short string:

  | operands | type | examples |
  |---|---|---|
  | one of them Unicode (a literal, a Char, a `string`) | `string` | `'a' + sLineBreak`, `AnsiString('a') + 'b'`, `KA + 'x'`, `KAC + #13`, `KS + 'x'`, `#$E9 + 'a'` |
  | a ShortString constant beside any 1-byte one; two AnsiChars | `AnsiString`, whatever the other's code page | `KS + KS`, `KS + KAC`, `KAC + KAC`, `#$E9 + #$EA`, `KS + KU8`, `KCy + KS` |
  | a long 1-byte string beside an AnsiChar or another long one | the LEFT operand's type, the AnsiChar read as an `AnsiString`; where the two code pages differ, `string` (`RawByteString` meets every one) | `KA + KA`, `KA + #$E9` AnsiString; `KU8 + KU8` UTF8String; `KR + KA` RawByteString; `KDA + KAC` the distinct `TDA`; `KU8 + KA`, `KU8 + KAC`, `KAC + KU8` `string` under code page 1252 |

  (`KA = AnsiString('abc')`, `KAC = AnsiChar('a')`, `KS =
  ShortString('abc')`, `KU8 = UTF8String('abc')`, `KCy = TCy('abc')` for
  `TCy = type AnsiString(1251)`, `KR` a RawByteString, `KDA` a `type
  AnsiString`.) The code page is the compiler's (7.3.2): `KCy + KA` is a
  `TCy` under `--codepage:1251` and a `string` under 1252. A chain is read
  pair by pair, left to right: `KS + KS + KU8` is an AnsiString beside a
  UTF8String - a `string` under 1252. Under a multi-byte compiler code
  page a literal of `#$80`..`#$FF` escapes that is no text of it is an
  AnsiString operand (`'a'#$E9 + #$EA` under 65001).
  A constant alone keeps its type: `var X := sLineBreak`, `var X := KA`
  and `var X := AnsiString('a')` are AnsiStrings, `var X := KAC` and `var X
  := #$E9` AnsiChars, `var X := #$7F` and `var X := #$00E9` Chars (seen
  through 7.3.2's W1057 / W1058 at `U := X`, `A := X`). dcc64 and dcc32
  37.0, 2026-11-30 (probes under code pages 1252, 1251 and 65001).
- *Scope and redeclaration:* an inline variable is visible from the end of
  its declaration to the end of its block, a `for var` counter in its loop
  statement alone, and neither may take a name its body already holds
  (`E2004`) - 3.3.1, which owns the rules of bodies and blocks.
- *AST:* `InlineVar { names[], type?, init?, pos }` as a statement node. With
  the type and the initializer both optional, the identifiers alone do not
  fix the shape: `var X: K` and `var X := K` are two identifiers each, `var
  X, Y: K` and `var X: Y := K` three. A tree that keeps them as sibling nodes
  must record the names, and whether a single node after them is the type or
  the initializer.

### 3.1.4 `absolute` variables (overlay)

| | |
|---|---|
| **Introduced** | Pascal/Turbo (pre-1995) |
| **Deprecated** | - |
| **Status** | ⚠️ Legacy |

Declares a variable that occupies the **same memory** as another variable (a
typed reinterpretation overlay).

**Grammar**

```ebnf
AbsoluteVar    = IdentList ":" TypeRef "absolute" AbsoluteTarget ";" ;
AbsoluteTarget = Expression ;
(* of an Expression only a designator at offset 0 of a variable: its head a
   variable, a parameter, Self, Result or a typed constant - unit-qualified,
   in parentheses, behind a unary "+" or in a value cast - then field
   selectors and constant indexes whose offsets sum to 0. Never an address.
   The notes below. *)
```

**Example**

```pascal
var
  I: Integer;
  B: array[0..3] of Byte absolute I;   // B overlays I's bytes
```

**Semantics & parsing notes**

- `absolute` is a **directive** (B.4.2), keyword only in this position.
- No initializer allowed on an `absolute` variable.
- ⚠️ *The target is a designator AT OFFSET 0 of a variable - no address
  form on dcc32/dcc64.* The Turbo Pascal `absolute $0040:$0049` /
  `ConstExpr` address is gone: `absolute $400` and `absolute 0` are `E2088
  Variable name expected`. The target is (dcc64 37.0, 2026-12-20 and
  2026-12-21):
  - *a head* - a global or local variable (unit-qualified too: `absolute
    ab1.G`, `absolute System.ExitCode`), a parameter of any mode (`var L:
    Byte absolute A;` over a value, `const`, `var` or `out` parameter
    `A`), `Self`, `Result`, a typed constant, another `absolute` variable;
  - *wrapped,* if at all, in parentheses (`absolute (((G)))`), a unary
    `+` (`absolute +G`, `+ + G`) or a value cast (`absolute Integer(G)`);
  - *followed* by field selectors and constant indexes whose offsets sum
    to ZERO: a record's first field (`absolute R.F1`, `N.S.X`, `(N.S)`,
    `(R).H`), each field of a variant part that starts the record (`V.A`,
    `V.B`, `V.C`), the first element (`Arr[0]`, `Arr[K]` of a constant K,
    `Arr[1 - 1]`, `A1[1]` of an `array[1..3]`, `A2[0, 0]`, `A2[0][0]`,
    `RA[0].H`, `RR.R.H[0]`, `TA[0]` of a typed constant), `S[0]` of a
    ShortString, the first field of an `object` variable (`Ob.F`) and, in
    an `object`'s method, of Self (a bare `F`, `Self.F`), the first field
    of a record parameter or result (`A.H`, `Result.H`).

  Several names may share one target (`var Z1, Z2: Byte absolute G;`).
  Everything else is `E2088`:
  - a nonzero offset - `R.F2`, `V.D` past the variant's start, `Arr[1]`,
    `A1[2]`, `A2[0, 1]`, `R.H[1]`, `RA[1].H`, `S[1]`, `TA[1]`, `Ob.G`,
    `Self.G`, `A.F2`, a typed record constant's `TK.Z` - and an index that
    is no constant (`Arr[I]`);
  - a dereference, written or implied: `P^`, `P^.H`, `D[0]` of a dynamic
    array, a class instance's field (`O.F`, and in a class's method a bare
    `F` or `Self.F`);
  - a class variable; an expression (`absolute G + 1`, `G + 0`, `-G`, `not
    G`, `@G`); an initializer after the target (`absolute G = 3`);
  - a name that is no variable: a routine (`absolute Pr`, nested `absolute
    Q` in `Q` itself - a function's own name too), a true constant
    (`absolute K` for `const K = 5`), a resourcestring, an enumeration
    value, a `threadvar`, and a name the declaration itself declares (`var
    B: Integer absolute B;`, `var A, B: Integer absolute A;`).

  A member that does not exist is the member's error (`absolute G.Foo`:
  `E2018`). A type name alone or `Addr` is read as the start of a cast or
  a call: `E2029 '(' expected but ';' found`. An inline variable takes no
  overlay: `var M: Byte absolute I;` in a block is `E2066 Missing operator
  or semicolon`. (A plain variable, a parameter, a typed constant and the
  names that are no variable: dcc64 and dcc32 37.0, 2026-10-30, dcc64
  37.0, 2026-12-15.)
- *AST:* `VarDecl { …, absolute: target }`.

### 3.1.5 `threadvar`

| | |
|---|---|
| **Introduced** | Delphi 2/3 |
| **Deprecated** | - |
| **Status** | ✅ Current |

Declares a variable with **thread-local storage** - each thread gets its own copy.

**Grammar**

```ebnf
ThreadVarSection = "threadvar" ThreadVarDecl { ThreadVarDecl } ;
ThreadVarDecl    = IdentList ":" TypeRef [ HintDirectives ] ";" ;
```

**Semantics & parsing notes**

- `threadvar` is a **reserved word** (B.4.1), used only at unit level (not inside
  routines, and not inside a type body on its own - there only `class threadvar`
  is a member, §15.1.2).
- ⚠️ No initializer is allowed (thread-local storage is zero-initialized per
  thread): `threadvar T: Integer = 5;` is `E2194
  Cannot initialize thread local variables`; a `threadvar` section in a
  routine is `E2189 Thread local variables cannot be local to a function`.
  dcc64 37.0, 2026-10-30.
- *What it does take* (dcc64 / dcc32 37.0, 2026-11-29): several names
  (`threadvar A, B: Integer;`), a managed type (`string`, an interface, a
  dynamic array, `Variant`) and a hint directive (`threadvar T: Integer
  platform;` - a use is W1002). No overlay: `threadvar T: Integer absolute
  G;` is `E2190 Thread local variables cannot be ABSOLUTE`.
- *AST:* mark the `VarDecl` with `storage = threadlocal`.

---

## 3.2 Constants

### 3.2.1 True constants

| | |
|---|---|
| **Introduced** | Pascal (pre-1995) |
| **Deprecated** | - |
| **Status** | ✅ Current |

A named compile-time constant with no explicit type - the type is taken from the
constant expression.

**Grammar**

```ebnf
TrueConstDecl = Ident "=" ConstExpr [ HintDirectives ] ";" ;
```

**Example**

```pascal
const
  Max = 100;            // sized by value - see below; `var X := Max` is Integer
  Pi  = 3.14159;        // Extended
  Hi  = 'Hello';        // string
```

**Semantics & parsing notes**

- The RHS must be a constant expression (B.10) - `E2026 Constant expression
  expected` otherwise. No address is a true constant: `const A = @V`, `@Proc`
  and `Addr(V)` are E2026 (dcc64 37.0, 2026-12-02) - a typed constant of
  a pointer type takes one (table below). What folds (dcc64 37.0, 2026-11-02, each as
  `const X = <expr>;`):
  - a literal, `nil`, `True` / `False`, an enumeration value, a true
    constant; an operator over constants (`N + 1`, `not N`, `N shl 2`, `N =
    5`, `N in [1..5]`, `KS + 'x'`, `KC + KC`, `KSet + [eC]`) and a set
    constructor of constants (`[N, 1]`, `[1..N]`). Not a typed constant or a
    variable (3.2.2), an address (`@I`, `@TC`, `Addr(I)`), an inline `if`
    (5.4.1).
  - a typecast of a constant, to any type: `Integer(5)`, `Byte(300)`,
    `Word(-1)`, `Cardinal(-1)`, `TEn(1)`, `TSub(3)`, `Double(1.5)`,
    `Currency(1)`, `string('a')`, `AnsiString('a')`, `Pointer(0)`,
    `PChar(nil)`, `PChar(N)`, `TObj(nil)`, `TClass(nil)`, `Integer('A')`,
    `Integer(eB)`, `Byte(SizeOf(TRec))` - but a string or character
    constant cast to a pointer type, which is an address: `PChar('abc')`,
    `PChar('a')`, `PChar(KS)`, `PChar(KC)`, `PAnsiChar('abc')` are E2026
    (`Pointer('abc')` E2089). A cast of a variable is not one
    (`Integer(B)`, `Integer(TC)`).
  - an INTRINSIC, under one of two conditions (dcc64 37.0, 2026-11-02
    and 2026-12-20):
    - *(a) all its arguments are constants* - `Ord`, `Chr`, `Succ`,
      `Pred`, `Abs`, `Odd`, `Hi`, `Lo`, `Swap`, `Trunc`, `Round`,
      `Concat`, `Ptr`, `MulDivInt64`, `Sqr` of an integer, and `Length` of
      a string constant (`'abc'`, `KS`, `KC`, `KS + 'x'`, `NameOf(I)`),
      nested as deep as written (`Ord(High(Char))`, `Chr(Ord('a') + 1)`,
      `Ord(Succ('a'))`, `Round(Pi)`, `Ptr($1000)`, `Abs(-1.5)`,
      `Succ(ea)`, `Chr(65) + 'b'`, `Length(Concat('a', 'b'))`, `Sqr(2) +
      Sqr(Int64(3))`). A variable or a typed constant is no constant
      argument: `Ord(Ch)`, `Ord(TCC)`, `Succ(TC)`, `Trunc(D)`, `Abs(I)`
      are E2026;
    - *(b) its answer follows from the static TYPE of its argument alone*
      - then the argument is a type's name or ANY designator, which is
      not evaluated: a variable, a typed or true constant, a field, an
      element, a dereference (`SizeOf(DA[0])` of a dynamic array,
      `High(P^.A)`, `High(DR[5].I)`, `Length(DR[0].A)`). `SizeOf` of
      anything but an open-array parameter; `Low` of anything (`Low(S)`,
      `Low(KS)`, `Low(DA)`, `Low(SS)`, a typed string constant's, an open
      array's); `High` of a type - an ordinal, a static array,
      `ShortString` (255), a named `string[10]` (10, its `Low` 0), a
      dynamic-array TYPE (-1, its `Low` 0) - or of a value whose type
      gives it: an ordinal variable or typed constant (`High(I)`,
      `High(E)`, `High(TC)`, `High(N)`), a static array, a short string
      (`High(SS)`, a field `High(R.S)`, a typed constant's, a `string[10]`
      parameter); `Length` of a static array VALUE (a variable, a typed
      constant, a record field `Length(R.A)`, `Length(P^.A)`); `Pi`,
      `GetTypeKind(T)` and `GetTypeKind(I)`, `IsManagedType`,
      `System.HasWeakRef`, `IsConstValue` (of a variable too:
      `IsConstValue(I)` is a False constant), `NameOf`; `Default(T)` of an
      ordinal, real, string, pointer, class, class reference, interface,
      set or dynamic-array type.
  - what the two conditions do not give - `E2026` unless a code is said:
    - `Sqr` of a real constant (`Sqr(1.5)`, `Sqr(KR)`);
    - `High` of a long string, a string constant included (`High(S)`,
      `High(KS)`, a typed string constant's), of a dynamic array or an
      open array; of a real variable or a record TYPE it is `E2008`
      (`High(D)`, `High(TR)`), and of a `string[5]` written in place in
      the call E2008 with `E2029`;
    - `Length` of a string VARIABLE, a short one included (`Length(SS)`,
      `Length(R.S)`, a typed constant's - the length is the value's, not
      the type's), of a typed string constant, of a dynamic or an open
      array; of a TYPE - a static array's, a record's, a dynamic array's
      (`Length(TArr)`) - `E2029 '(' expected but ')' found`;
    - `SizeOf` of an expression: `SizeOf(R + 1)` is `E2029 ')' expected
      but '+' found`;
    - `Default(T)` of a record, a static array and a Variant;
    - an element of a string constant (`KS[1]`, `KS[5]` past its end
      alike, `Length(KS[1])`; dcc64 37.0, 2026-12-15);
    - `Copy`, `Assigned` (`Assigned(nil)` too), `TypeInfo`, `TypeHandle`,
      `ReturnAddress`, `AddressOfReturnAddress`, and the System routines
      that are no intrinsics - `UpCase`, `Int`, `Frac`, `Sqrt`, `Exp`,
      `Ln`, `Sin`, `Cos`, `ArcTan`, `StringOfChar`, `Pos`.

  The values an integer fold, a cast and an intrinsic give are 4.2.1's;
  what a `{$IF}` makes of an expression that does not fold, 1.3.8's.
- *`SizeOf` of a constant follows the constant's own type* (below; dcc32 /
  dcc64 37.0, 2026-12-11 and 2026-12-21): an integer the smallest type
  holding the value, by the integer ladder of 2.2.1 - `SizeOf(127)` 1,
  `SizeOf(255)` 1, `SizeOf(32767)` 2, `SizeOf(65535)` 2,
  `SizeOf(2147483647)` 4, `SizeOf(4294967295)` 4,
  `SizeOf(9223372036854775807)` 8, `SizeOf(18446744073709551615)` 8; so
  `SizeOf(5)` is 1, `SizeOf(-300)` 2, `SizeOf(40000)`
  2, `SizeOf(3000000000)` 4, `SizeOf(5000000000)` 8; a string of one
  character a Char (2), a longer one a pointer (`SizeOf('abc')` is 4 on
  Win32, 8 on Win64); `SizeOf(True)` 1; a real literal and `Pi` an
  Extended (`SizeOf(1.5)`, `SizeOf(1.23456)`, `SizeOf(Pi)`: 10 on Win32, 8
  on Win64), while a NAMED constant written as a Currency value (`R =
  1.5`) is 8 on both. A typed constant or a variable gives its declared
  type's size (`SizeOf(CArr)` is 12 for `CArr: array[0..2] of Integer`),
  and a generic instantiation its layout's (`SizeOf(TPair<Byte, Int64>)`
  is 16 with `TPair<K, V> = record Key: K; Value: V; end`, a constant `C4
  = SizeOf(TPair<Byte, Byte>)` 2 - 9.1.2). One folded intrinsic does not
  follow its value: `SizeOf(Lo(5))` is 2 (4.11.4).
- *`Length` of a static array is a constant although the array is not*
  (dcc64 37.0, 2026-11-13): of a `var V: array[0..7] of Byte` and of a
  typed constant array, a named array type's too (`A3: TArr` with `TArr =
  array[1..4] of Byte`: 4); the index of any ordinal type, written
  qualified or not (`array[TE]` of a three-value enumeration 3,
  `array['a'..'e']` 5, `array[Boolean]` 2, `array[Byte]` 256,
  `array[UQX.TE]` 3, `array[UQX.TC]` over `TC = 'a'..'e'` 5,
  `array[System.Byte]` 256); of `array[TE, 0..9]` the first dimension, 3.
  The bounds are constant expressions of their own, evaluated in full:
  `var VS: array[0..SizeOf(TR) - 1] of Byte` with `TR = record A, B:
  Integer; end` has `Length(VS)` 8, and `var VL: array[0..Length(VS) - 1]
  of Byte` `Length(VL)` 8 too. A name in a bound resolves by position
  like any other (3.3.2): `uses U2; var A: array[0..N] of Byte; const N =
  Length(A);`, with U2 declaring `N = 3`, binds the bound to U2's `N` (the
  own one is below it), so the own `N` is 4.
- *A set constant reads as a set in a constant expression* (`const CSet =
  [1, 3]`; dcc64 37.0, 2026-11-13 and 2026-12-21): `3 in CSet` is True,
  and `=`, `<>`, `<=`, `>=`, `+`, `-` and `*` take set operands and fold
  (`CSet + [5] = [1, 3, 5]`, `[1] <= CSet`); `SizeOf(CSet)` is 1.
- ⚠️ *A folded constant is read by its VALUE - unless a type is written at
  its top.* As an overload argument it takes the narrowest parameter that
  holds the value, and as a `[...]` element it ranks below `array of const`
  (6.3.6, 6.3.7): among one overload per integer type `FI(Low(Byte))`,
  `FI(SizeOf(I))`, `FI(Trunc(1.5))`, `FI(Ord('A'))` take the ShortInt one
  and `FI(High(Word))` the Word one; `[Low(Integer)]`, `[High(Byte)]`,
  `[SizeOf(I)]`, `[Length(KS)]`, `[Ord('A')]`, `[N + 1]`, `[Integer(5) *
  2]`, `[True]`, `[1.5]` take `array of const` over every `TArray<T>`. A
  typecast, `Default(T)`, `Ptr(X)` and `nil` are values of their type
  instead, as a variable of that type is: `FI(Integer(5))` takes the
  Integer overload and `FI(Byte(300))` the Byte one, `[Integer(5)]` and
  `[Default(Integer)]` take `TArray<Integer>`, `[Double(1.5)]`
  `TArray<Double>`, `[nil]`, `[Ptr(0)]` and `[Default(TObj)]`
  `TArray<Pointer>`; parentheses change nothing (`[(Integer(5))]`), and an
  operator over a cast is by value again (`[Integer(5) * 2]`). A true
  constant is read as its value is: `const KTI = Integer(5)`, `KTB =
  Byte(5)`, `KTD = Default(Integer)`, `KTP = Ptr(0)` and `KNil = nil` are
  typed (`[KTI]` takes `TArray<Integer>`, `FI(KTB)` the Byte overload),
  `KTH = High(Integer)` is by value (`[KTH]` takes `array of const`). dcc64
  37.0, 2026-11-02 (the declaration order of the overloads decides nothing).
- *Constant type: three questions with three answers.* (1) The constant's
  OWN type - what `SizeOf(C)` and a member access `C.M` see: by its value
  for a literal and an operator over constants, by the typecast or the
  intrinsic written at its top where there is one (the notes below).
  (2) How an overload or a `[...]` reads it as an argument: by its value,
  unless its top is a typecast, `Default`, `Ptr` or `nil` (the note above)
  - an intrinsic's result type does not count there, so `Ord('A')` is a
  Word for (1) and takes the ShortInt overload for (2). (3) What an inline
  `var X := C` infers, by the literal rules of 3.1.3: `100` ⇒ Integer,
  `5000000000` ⇒ Int64, `'a'` ⇒ Char, `'abc'` ⇒ string, `1.5` ⇒ Extended on
  Win32 / Currency on Win64 (dcc 37.0).
- ⚠️ *A true constant HAS a type for member access:* `const CI = 100;`
  then `CI.ToString`, and `const CS = 'abc';` then `CS.Length`, both compile
  (dcc 37.0) - the helper is looked up on the constant's type.
  Hint directives after the value change nothing: `CDep = 'abc' deprecated;`,
  `CPlat = 'xyz' platform;`, `CNum = 5 deprecated 'x';` are typed like the
  unhinted constant (`CDep.Bogus` is `E2003`, `var L := CDep` is a string).
  dcc32 / dcc64 37.0, 2026-10-13.
- ⚠️ *An initializer that is an OPERATOR over other constants has a type
  too,* by the operator rules of 4.2.1: `const KindA = 'S'; KindB = 'T';
  Kinds = KindA + KindB;` is a `string`, and `Kinds.CountChar(C)` binds to
  TStringHelper.
- ⚠️ *The constant's own type is narrower than what `var X := C` infers*
  (dcc32 and dcc64 37.0, 2026-09-25; the type shows in the record helper
  a member access binds to):
  - an integer constant is typed by its VALUE: the first type of the
    integer ladder (2.2.1) that holds it. `0`, `127`, `-128` find TShortIntHelper; `128`, `255`
    TByteHelper; `256`, `32767`, `-129` TSmallIntHelper; `32768`, `65535`
    TWordHelper; `65536`, `-32769`, `2147483647` TIntegerHelper;
    `2147483648` TCardinalHelper; `4294967296` TInt64Helper. A FOLDED
    expression follows the same rule (`C + 1`, `C div 3`, `(C + 1) * 2`,
    `not C`, a class member constant `TFoo.K`). `SizeOf(C)` of `const C =
    100` is 1, and a generic argument `C` infers an anonymous subrange
    (`GetTypeName` prints `:2`).
  - a typecast, or an intrinsic whose result has a type of its own (`High`
    / `Low` of a type, `Length`, `SizeOf`, `Trunc`, `Round`, `Ord` of a
    character), fixes the OWN type instead of the value:
    `Byte(5)` is a Byte, `Integer(100)` an Integer, `High(Byte)` a Byte,
    `High(Integer)` an Integer, `Length('abc')` and `SizeOf(T)` an Integer,
    `Trunc`/`Round` an Int64, `Ord('A')` and `Ord(High(Char))` a Word; but
    `Ord(E)` of an enum value is by value again (a ShortInt). A folded
    expression OVER such a constant is by value: `Byte(5) + Byte(5)` is a
    ShortInt, and `not Byte(5)` folds to -6, a ShortInt - where `not B` over
    a Byte VARIABLE is a Byte (4.2.1).
  - a real literal written like a Currency (no exponent, at most four
    fractional digits, in range) is a **Currency constant on both
    compilers**: `const R = 1.5;` binds TCurrencyHelper, and `SizeOf(R)` is
    8 on dcc32 too (an Extended is 10 there), while `var X := R` is Extended
    on dcc32 (3.1.3). A folded `R + 1` is Extended on dcc32 and Currency on
    dcc64; `R + R2` over two such constants is Currency on both; `R / 2` and
    `3.14159 + R` are Extended.
  - a REAL typecast does not survive: `Double(1.5)` and `Single(2)` are
    Extended constants (TExtendedHelper), not Double and Single.
  - a typecast to a user SUBRANGE type (`TSub(3)` with `TSub = 1..10`) keeps
    the subrange inside its own unit - no helper applies, `C.MaxValue` is
    `E2018 Record, object or class type required` (System.SysUtils used or
    not; dcc64 and dcc32 37.0, 2026-12-02 - not E2671, which no probe
    produces), as for a variable of a subrange type - but read from ANOTHER unit
    the same constant binds by value (TShortIntHelper).
  - `var X := C` widens: an integer constant narrower than 32 bits gives an
    Integer (a constant from 65536 to 2147483647 and a `SizeOf` constant
    give the anonymous subrange `0..2147483647` instead - 3.1.3, which
    owns the inference), and `const R = 1.5` gives an Extended on dcc32. "The
    constant's type" and "the type of a variable initialized from it" are
    two answers. The constant's own type decides which sibling helper a
    member binds to - and so, for a member one sibling lacks (`Exponent` is
    not on TCurrencyHelper), whether it binds at all.
- ⚠️ *An equality comparison is a constant expression:* `const B = S =
  'abc';` is a Boolean constant - not a
  declaration whose initializer is missing, followed by the next declaration
  `S = 'abc';`.
- A set constructor (`const S = [1, 2]`, `[meA, meB]`) and `nil` give an
  ANONYMOUS type. In a `const` section the constructor is a SET, with or
  without a range element: `SizeOf(S)` is 1, `2 in S` compiles and `var X
  := S` is a set - where the same `[1, 2]` initializing an inline `var` or
  an inline `const` is a dynamic array (3.1.3; dcc64 / dcc32 37.0,
  2026-11-29). A constant `[]` passed to a generic method, or used as the
  initializer of an inline `var`, crashes dcc 37.0 with `F2084 Internal
  Error` on both compilers.
- *AST:* `ConstDecl { name, value, inferredType }`.

### 3.2.2 Typed constants (& writeable-constants directive)

| | |
|---|---|
| **Introduced** | Pascal/Turbo; `{$J}` / `{$WRITEABLECONST}` toggle Delphi-early |
| **Deprecated** | - |
| **Status** | ✅ Current |

A constant declared **with an explicit type**. Crucially, a typed constant is
actually an *initialized static variable*: it may be writeable depending on the
`{$WRITEABLECONST}` / `{$J}` directive.

**Grammar**

```ebnf
TypedConstDecl = Ident ":" TypeRef "=" TypedConstValue [ HintDirectives ] ";" ;
(* TypedConstValue - a ConstExpr or a parenthesised aggregate: the chapter umbrella *)
```

**Example**

```pascal
const
  Origin: TPoint = (X: 0; Y: 0);     // structured typed constant
  Counter: Integer = 0;              // writeable iff {$J+}
```

**Semantics & parsing notes**

- In an aggregate an array constant's elements are separated by `,` and a
  record constant's fields (`Name: Value`) by `;`: `(1; 2)` for an array is
  `E2029 ')' expected but ';' found`, `(A: 1, B: 2)` for a record `E2029
  ')' expected but ',' found`. A `,` is followed by an element - `(1, 2,
  )` is `E2029 Expression expected but ')' found` at the `)` - while a
  record's last field may keep its `;`: `(A: 1; B: 2;)` compiles. `()`
  compiles for a record type (no field given) and is `E2029 Expression
  expected but ')' found` for an array type, an inner array's `()` too
  (`((1, 2), ())`) (dcc64 37.0, 2026-12-02).
  A record's value without its label stops dcc where the label was due:
  a name alone is `E2029 ':' expected but X found` after the name (`(X)`,
  `(X, 2)`), anything else `E2029 ')' expected but X found` at its first
  token (`(1, 2)`, `(1)`, `(X: 1; 2)` at the `2`). A dynamic array's `(1,
  2)` is told at the first `,` (dcc64 37.0, 2026-12-11).
- ⚠️ *Typed constant ≠ true constant.* It has an address and storage. Under
  `{$J+}` (`{$WRITEABLECONST ON}`; the default is `{$J-}`) it can be assigned to at runtime - a
  directive-dependent semantic, so the directive state at the declaration matters.
  Under `{$J-}` an assignment is `E2064 Left side cannot be assigned to`,
  as one to a true constant always is (`K := 1`; dcc64 37.0, 2026-11-21).
  The state is read at the first token of the constant's TYPE, and makes it
  a variable for a `var` parameter too: `F(TC)` binds `F(var A: Integer)`
  over `F(A: Int64)` for a `{$J+}` TC, the Int64 one for a `{$J-}` one
  (1.3.1's table; dcc64 37.0, 2026-11-13).
- ⚠️ *A typed constant is NOT a constant expression* (B.10): with `const KT:
  Integer = 5;`, `K3 = KT + 1`, another typed constant's value (`K3: Integer
  = KT`), an array bound (`array[0..KT]`), an initialized variable's value
  (`G: Integer = KT`) and a `case` label `KT:` are each `E2026 Constant
  expression expected`. What reads only its type or address folds:
  `SizeOf(KT)`, `High(KT)` and `K2: Pointer = @KT` compile. dcc64 and dcc32
  37.0, 2026-10-30.
- *The value's form, by the declared type* - a typed constant's and an
  initialized variable's (3.1.2) alike (dcc64 / dcc32 37.0, 2026-11-29):

  | declared type | value | refused |
  |---|---|---|
  | ordinal, real, string, short string | a constant expression of an assignable type (2.6.1) | `E2010`; no constant: `E2026` |
  | set | a constant `[...]` | |
  | static array | `(v, v, ...)`, one value an element, nested a level per dimension; an array of characters also a string constant (below; 7.3.3) | another count: `E2072 Number of elements (1) differs from declaration (2)` (8.1.1); a variable as an element, at any depth (`(1, V)`, `((X: V))`): `E2026` at it - and then no `E2072` for the count of the list it stands in (`(1, V, 3)` for `array[0..1]` is `E2026` alone), while another list's count is still told (`((1, 2, 3), (V, 1))`: both); `[1, 2]`: `E2010 ... and 'Set'`; record-style labels (`(False: 1; True: 2)` for `array[Boolean] of Integer`): the first label is read as the first element - `E2010 Incompatible types: 'Integer' and 'Boolean'` at it, then `E2029 '..' expected but ')' found`; `(0: 'a'; 1: 'b')` for `array[0..1] of string` is the `E2010` alone, an element of the element type (`array[Boolean] of Boolean`) is `E2029 ')' expected but ':' found`, a label of an index type declared in the brackets (`array[(x, y)] of string = (x: 'a'; ...)`) names that anonymous type `':1'` (dcc64 37.0, 2026-12-18); the first label is judged as any first element is - `(Zz: 1; ...)` is `E2003 Undeclared identifier: 'Zz'`, `(V: 1; ...)` with a variable V `E2026`, each followed by the same `E2029 '..' expected`, and so at any depth (a record field's array `(A: (False: 1; True: 2))`, an inner list `((False: 1; ...), ...)`); an element whose constant is a list of its own is not read so: `(X: 1)` for an `array[0..0]` of a record is `E2029 '(' expected but identifier 'X' found`, for an `array[0..0] of array[0..0] of Integer` `E2003` for X (dcc64 37.0, 2026-12-20) |
  | record | `(F: v; G: v)` - fields in declaration order, any of them omitted (zero), a `;` allowed after the last, `()` for none | out of order or twice: `E2083 Order of fields in record constant differs from declaration`, at the label out of place, whose value is then not judged (`(Y: 1; X: V)` is `E2083` alone; a variable before it or at a later label is still `E2026`: `(X: V; Y: 2; X: 3)`, `(Y: 1; X: 2; Z: V)`, and a later list's count `E2072`) - and so are two fields of two branches of one variant part (`(A: 5; B: 1)` for `case Boolean of True: (A: Integer); False: (B: Byte)`), the tag field included in the order; unnamed `(1, 2)`: `E2029` |
  | dynamic array | `[v, v]` of constants, `[]`, `nil` (8.2.2) | `(1, 2)`: `E2029 ')' expected but ',' found`; an element that is no constant: `E2026` |
  | pointer | `nil`, `@Variable`, a pointer-typed constant expression (`Pointer(0)`); a `PChar` also a string constant | |
  | class, interface | `nil` (`TObject(nil)`) | a class name: `E2010`; a variable, a constructor's call (`O: TObject = TObject.Create`, a variable's initializer too): `E2026` |
  | class reference | a class's name | |
  | procedural | `nil`, a routine's NAME (a static class method's `TFoo.M` too) | `@Name`: `E2026` |
  | method pointer, `reference to` | `nil` | `Obj.Method`: `E2026`; a routine for a `reference to`: `E2010` |
  | `Variant`, `file`, `Text` | none | `E2071 This type cannot be initialized` |

  - *`E2071 This type cannot be initialized` is said at a VALUE written
    for a slot of `Variant`, `OleVariant`, `Text` or a `file` type, at
    any depth of the aggregate* (dcc64 37.0, 2026-12-17 and 2026-12-20):
    a typed constant or an initialized global of such a type (`V:
    OleVariant = 1`), an element of an `array[..] of Variant` (`(1, 2)`,
    nested `((1))`), a record's field (`(I: 1; V: 1)`, `(R: (V: 1))`). A
    declaration that writes no such value compiles: a record with a
    Variant or a file field whose label is left out (`(I: 1)`, `()`), an
    array of such records, an `array of Variant` initialized `nil` or
    `[]` (`[1]` there is `E2026`), and an inline `var V: Variant := 1`.

  - *Each element and each field converts as a typed constant's value of
    its type would* (dcc64 37.0, 2026-12-15): `(1, 'x')` for an `array[0..1]
    of Integer` and `(X: 'a')` for an Integer field are `E2010 Incompatible
    types: 'Integer' and 'Char'` - the type test comes first, a range
    check (`E1012`) only for a value of the right type. A scalar where a
    nested list is owed - the flat `(1, 2, 3, 4)` for an `array[0..1,
    0..1] of Integer` - is `E2010` naming the dimensions still open
    (`'array[0..1] of Integer' and 'Integer'`), once for the line. A
    string constant too long for an array of characters is `E2010
    'array[0..1] of Char' and 'string'`: the array type written in place is
    a type of its own (8.1.1), named by its text.
- ⚠️ *A record aggregate's `Field` names are NOT ordinary identifier
  references* - resolved structurally against the declared type's own
  fields, not by scope lookup (a field name is generally declared nowhere
  a scope lookup reaches: `UtilWindowClass: TWndClass = (style: 0;
  lpfnWndProc: ...)`). Applies equally to a `var` with an initializer
  (3.1.2), not just `const` - the same aggregate grammar. A nested aggregate
  (record-typed field) resolves against THAT field's own type, recursively.
  ⚠️ An array aggregate's elements have no names of their own, but each
  ELEMENT of an array of records is a record aggregate whose labels resolve
  against the element type - one aggregate level per dimension, the same
  whether the array type is written inline (`array[0..1] of TRec`), named
  (`TArr = array[0..1] of TRec`), multi-dimensional (`array[0..1, 0..0] of
  TRec = (((A: 1)), ((A: 3)))`), nested (`array of array of TRec`), of an
  anonymous record (`array[0..1] of record P, Q: Integer; end`), the type of
  a record field (`Inner: array[0..1] of TRec`), or a record type from
  another unit; a label naming no field of the element type is E2003, for a
  `const` and for an initialized `var` alike (dcc64 37.0, 2026-10-15). A
  set aggregate has no labels.
  ⚠️ A label naming a member of the record that is no instance field - a
  method, a property, a member constant, a `class var` - is `E2461
  Identifier 'P' is not an instance field`; a variant part's fields and its
  tag are fields. dcc does not report a label that fails (E2003 or E2461)
  right after another failed label of the same declaration, in source order
  with no good label between: `(A: 1; Zz: 2; Yy: 3)` reports only `Zz`,
  `(Zz: 1; A: 2; Yy: 3)` both, `((A: 1; Zz: 1), (Yy: 1))` only `Zz` (the
  next element's first label still follows the failed one),
  `(R: (Zz: 1); Yy: 3)` only `Zz`, `(R: (Ww: 1); S: (Vv: 1))` both (`S` is
  good), `(M: 1; Yy: 3)` only the E2461; each declaration starts afresh
  (dcc64 37.0, 2026-11-13).
- ⚠️ *String-literal → `TGUID` magic:* a typed constant (or initialized variable)
  of type `TGUID` may be initialized from a **GUID string literal** -
  `const IID_IFoo: TGUID = '{00000000-…-000046}';` - an implicit conversion
  that exists *only* in constant-initializer position: in a statement or an
  inline variable the same literal is `E2010` (2.6.1). The syntax is an
  ordinary string initializer. A field or element of a structured typed
  constant takes one alike, the empty string included
  (`(ClassID: '{...}'; EventIID: '')` for a record of `TGUID` fields,
  `array[0..1] of TGUID = ('{...}', '')`; dcc64 37.0, 2026-12-15).
- ⚠️ *A string expression initializes an array of `Char`/`AnsiChar` - but
  not in parentheses.* `C: array[0..5] of AnsiChar = 'abc' + 'def';` compiles
  (the string fills the array, a concatenation of literals and string
  constants included); `= ('abc' + 'def')` is E2010 "Incompatible types:
  'AnsiChar' and 'string'": a `(` at the start of a structured type's value
  opens the aggregate, and the parenthesized string becomes its only
  ELEMENT. The same in every value position - a typed constant's, an
  initialized variable's, an aggregate element's (`array[0..1] of
  array[0..2] of AnsiChar = (('ab' + 'c'), 'def')` fails), a record
  constant's field value. For a scalar value (`Integer = (1 + 2)`, a string,
  a set, a `Byte` element) the parentheses are an ordinary expression. So
  the aggregate and a parenthesized expression are told apart only by the
  declared type (dcc64 37.0).
- *AST:* `TypedConstDecl { name, type, value, writeable }`.

### 3.2.3 `resourcestring`

| | |
|---|---|
| **Introduced** | Delphi 3 |
| **Deprecated** | - |
| **Status** | ✅ Current |

String constants stored in a localizable resource table.

**Grammar**

```ebnf
ResourceStringSection = "resourcestring" ResStringDecl { ResStringDecl } ;
ResStringDecl         = Ident "=" ConstExpr [ HintDirectives ] ";" ;
```

**Example**

```pascal
resourcestring
  SHello = 'Hello, world';
  SError = 'Operation failed: %s';
```

**Semantics & parsing notes**

- `resourcestring` is a **reserved word** (B.4.1). The RHS must be a **string**
  constant expression (string literals + constant concatenation only).
- Behaves like a read-only `string` constant at use sites; differs only in storage
  and localizability.
- *No type is written:* `resourcestring RS: string = 'a';` is `E2029 '='
  expected but ':' found`. A hint directive is taken before the `;` (`S1 =
  'a' deprecated;`, the chapter umbrella). dcc64 37.0, 2026-11-29.
- *Not a member:* a `resourcestring` section inside a class or record is
  `E2029 'END' expected but 'RESOURCESTRING' found`, the type ended there
  (dcc64 37.0, 2026-12-15).
- *Always a `string`, whatever the literal:* `SComma = ','` is no Char as a
  true constant of one character would be - `R1.Substring(0)` compiles, `var
  V := R1` infers a string, and `F(R1)` takes F(string) over F(Char). dcc32 /
  dcc64 37.0, 2026-10-13.
- *A resourcestring is no constant itself:* a non-string value (`R1 = 5`) is
  `E2010 Incompatible types: 'string' and 'Integer'`; a value naming another
  resourcestring (`R3 = 'x' + R2`) is `E2026 Constant expression expected`,
  while one over a true string constant (`R4 = KS + 'z'`) compiles. A
  `resourcestring` section is legal in a routine's declaration part too.
  dcc64 37.0, 2026-10-30. Nor does it fold inside a constant expression (3.2.1): `var V
  := Hi(Length(RS))` is a Word, as for a string variable, where `Hi(Length(
  KS))` of a true string constant is an Integer (4.11.4) - dcc64 37.0,
  2026-11-03.
- ⚠️ *Where a constant is wanted, a resourcestring is none:* a parameter's
  default (`P(A: string = RS)`), an attribute's argument (`[Tag(RS)]`), a
  true constant's value (`const C = RS`, `RS + 'x'`, `Length(RS)`) are
  `E2026 Constant expression expected`. A typed constant or an initialized
  variable takes one named alone, but not an expression over it (`C:
  string = RS + 'x'`, `V: Integer = Length(RS)`: E2026; dcc64 37.0,
  2026-12-11) - and by its TARGET, the constant's and the variable's alike,
  a field's and an element's as the whole value's (dcc64 37.0, 2026-12-20
  and 2026-12-21):

  | target of `= RS` | verdict |
  |---|---|
  | `string`, `WideString`; a record's field, an array's element (`(RS)`), `array of string = [RS]`, `TArray<string>` | compiles |
  | `AnsiString`, `RawByteString`; `UTF8String` | compiles with W1058; with W1057 (7.3.2) |
  | `ShortString`, `string[5]`, `Char`, `array[0..3] of Char` | `E2026` |
  | `PChar`, `PAnsiChar` | `E2010 Incompatible types: 'PWideChar' and 'string'`, `'PAnsiChar' and 'string'` - the next note |
  | `Variant` | `E2071` (3.2.2) |
  | `PResStringRec`, `Pointer`, from `@RS` | compiles: the address is a constant |

  A typed string constant named so (`C: string = KT`) is E2026 for every
  target (3.2.2).
- *Converted, a resourcestring is a `string` value, never a literal:* a
  string literal's rules (2.2.3, 7.3.2: `'abc'` for a PChar, `'a'` for a
  Char) do not reach it - `P := R1` for a PChar is `E2010 Incompatible
  types: 'PWideChar' and 'string'`, `PA := R1` 'PAnsiChar' and 'string',
  `C := R1` 'Char' and 'string' even for a one-character `R1 = 'a'`, as
  `P := KT` of a typed constant `KT: string = 'x'` is; `P := K` of a true
  constant compiles, `A := R1`, `SS := R1`, `V := R1` and `P := PChar(R1)`
  compile. dcc64 37.0, 2026-12-18.
- *AST:* `ResourceStringDecl { name, value }`.

---

## 3.3 Scope, lifetime & visibility

### 3.3.1 Scope and lifetime rules

| | |
|---|---|
| **Introduced** | Pascal; block-scoped inline vars 10.3 |
| **Deprecated** | - |
| **Status** | ✅ Current |

Where a name is visible and how long its storage lives.

**Semantics & parsing notes**

- *Classic locals* (section `var` in a routine) are visible throughout the whole
  routine body and live for the call's duration.
- ⚠️ *Inline locals* (3.1.3) are visible only **from their declaration to
  the end of the enclosing block** - not the whole routine. This is a
  block-scope rule absent from classic Pascal: what a name means depends
  on where in the block the reference stands. Shadowing an outer name
  with a later inline `var` is legal only across bodies - a global, a
  field, an outer routine's local; a name of the inline var's own body (a
  parameter, a local, an enclosing block's inline var, in the module's
  body any module-level name) is `E2004` (the redeclaration rule below).
- ⚠️ *For-header exception:* a `for var K := ...` counter / `for var E in ...`
  element is scoped to **the loop statement itself**, NOT to the enclosing block -
  two sibling loops may reuse the same name without a redeclaration error
  (two consecutive `for var LWord in ...` loops compile).
  See 05 §5.5.1/§5.5.2.
- ⚠️ *No redeclaration within one body:* an inline `var`/`const` or a `for var`
  counter may not take a name its body already holds - `E2004 Identifier
  redeclared` (dcc64 37.0, 2026-09-27). A routine's body holds its
  parameters, its locals, `Result` and the inline declarations of its
  enclosing blocks that are still in scope: `procedure P(G: Integer); begin
  var G := 1; end;` fails, and so does `begin var G := 1; begin var G := 2;
  end; end`. An implementation's body holds what its declaration and its kind
  bring as well: the parameters and `Result` a header that omits them leaves
  to the declaration, `Self` in a method with one (an instance method, a
  constructor, a non-static `class procedure` or `class function`, a
  record's or a helper's method - not a `class ... static` one, a class
  constructor or destructor, or a class operator; among overloads, the one
  the header completes decides), and the method's OWN type parameters
  (`procedure TC.M<T>`), not its class's (`procedure TG<T>.M` may declare a
  `T`). These hold against an ordinary local too: `var Self`, `var Result`,
  `var T`, or a `var G` beside a declared `(G: Integer)` the header omitted,
  are `E2004` - and a parameter named `Result` in a function, `Self`, or like
  the method's type parameter - its own header's or, when the header omits
  the list, the declaration's - is `E2004` once per body: the first such
  parameter that is `Self` or a type parameter, in parameter order, else the
  one named `Result` (`G<T>(T, Self: Integer)` reports `T`, `M<T>(Result,
  Self, T: Integer)` `Self`). It is reported where the body starts - the
  first token after the heading, the first local declaration when there is
  one, else `begin` - and a bodiless declaration (`virtual; abstract`)
  reports nothing (dcc64 37.0, 2026-11-13). The routine's own name is not its body's: `var F
  := 1` in function `F` compiles. The module's own body - the initialization
  section, the legacy `begin` form, a program's or library's main block -
  holds every module-level
  name, the interface's and the implementation's alike, at any block depth
  (`unit U; interface var G: Integer; implementation initialization begin var
  G := 1; end; end.` fails). The finalization section is a body of its own:
  its inline vars may take a module-level name. An anonymous method and a
  nested routine start a new body too. An `on E: T do` variable may hide an
  outer name, but an inline declaration inside that handler may not take `E`.
  What an inline declaration MAY hide: a name of an enclosing BODY (a global
  from a routine, a field from a method, an outer routine's local from a
  nested routine, a module-level name from the finalization section), a used
  unit's name, a generic type's name (its arity is part of it) and a name
  whose block has ended (what a block is: the note *Every statement list*
  below).
- ⚠️ *What is read of a redeclared declaration.* After the `E2004` at a
  name, dcc skips what the declaration would have declared it AS (dcc64
  37.0, 2026-12-11): a variable's or a field's TYPE (`var A: Integer; A:
  TNope;`, `var C, C: TNope;`, a class's second `F: TNope`) and a type
  declaration's whole right side (`type B = Integer; type B = record F:
  TNope; end;`) give the `E2004` alone - no `E2003` for `TNope`; a typed
  variable's initializer is still read (`D: TNope = Nope` is `E2004` and
  `E2003` for `Nope`). A redeclared inline variable reads neither its type
  nor its value (`E2004`, then `E2622 Type identifier expected`). A
  routine named like a variable (`var A: Integer; procedure A(X: TNope);
  begin Nope2; end;`) skips its parameters' types but compiles its body
  (`E2004`, `E2003` for `Nope2`). Not this order: a constant's value is
  read BEFORE its name is entered (`var A; const A = Nope + 1` is the
  `E2003` alone), a method named like a field (`F: Integer; procedure F(X:
  TNope)`) is `E2003` for `TNope` and `E2065`, and a parameter named twice
  (`P(A: Integer; A: TNope)`) is the `E2003` alone. A variable redeclared
  with a type that resolves is then used AS the later declaration: `var
  PR: ^Pointer; Pr: PInteger; ... PR^ := P` is `E2004` and `E2010
  Incompatible types: 'Integer' and 'Pointer'`, `var I: Integer; I:
  string; ... I := 5` is `E2010 'string' and 'Integer'` (dcc64 37.0,
  2026-12-18). A checker that keeps the first declaration may leave such
  a use unjudged; it is a consequence of the `E2004`.
- ⚠️ *When a declared name enters scope* - before or after the parts of
  its own declaration (dcc64 37.0, 2026-12-20; the first and third rows'
  variables 2026-12-17 and dcc32 / dcc64 37.0, 2026-10-13):

  | the name is in scope | declarations | so |
  |---|---|---|
  | before its own TYPE is read | a `var` section's variable, a `threadvar`, a typed constant, a function's own name | `var TY: TY;` and `const TX: TX = 5;` are `E2007`, `function TQ: TQ;` `E2005` - the name found is the one being declared, no type (3.3.2's table) |
  | before its own VALUE is read | a typed constant, an initialized variable, a resourcestring | `const T: Integer = T` is `E2026`, `var V: Integer = SizeOf(V)` compiles, `resourcestring R1 = R1 + 'x'` is `E2026` |
  | past its WHOLE declaration | a true constant, an inline `var` / `const`, a `for var` counter | `const A = A + 1` is `E2003 Undeclared identifier: 'A'` (a local `const B = B + 1` binds the outer B); `var G: Integer := G.Count;` reads a global `G: TStringList`, `var X: Integer := X.Length;` a global string X, `var Parent := Parent as TForm` the inherited property |
  | never, for the declaration it stands in | a field, a parameter | `record TZ: TZ; end` and `procedure P(TW: TW)` compile: the type is the outer `TZ` / `TW` (3.3.2: a type's declaration does not see its fields, a heading not its parameters) |

  A type's own name inside its declaration is 3.3.2's (*A type inside its
  own declaration*).
- *Every statement list and every position of a sole statement is a
  block* (dcc32 / dcc64 37.0, 2026-10-13; dcc64 37.0, 2026-12-20): an
  inline declaration is in scope from its end to the end of the innermost
  one, and is `E2004` against any name of the same body still in scope
  (the note above). Statement lists: `begin ... end`, a `repeat` body -
  whose `until` is outside it (`repeat var A := 1; until A > 0` is `E2003`
  for A) - the `try`, `except` and `finally` parts, a `case` statement's
  `else` part. Sole statements: `if B then var A := 1;`, `case N of 1: var
  C := 2; end;`, `while B do var D := 3;`, an `else` branch, a `with`
  body, an `on E: T do var F := 1` - each scopes the variable to that
  statement, and a later `var A` in the enclosing block is no
  redeclaration. A `for var K` counter is in scope in its loop alone, and
  is one name of the body there: `var K` inside the loop's own body, or a
  `for var K` after a `var K` still in scope, is `E2004`. The initialization section (and a unit's legacy `begin`)
  is a block as well: its inline var is visible from its declaration on, so
  `var GHidden := 5` there, hiding a used unit's GHidden, leaves the routines
  above the section reading the used unit's. dcc32 / dcc64 37.0, 2026-10-13.
- ⚠️ *A managed-type inline/block-scoped local's LIFETIME, not just its
  visibility, ends at the enclosing sub-block* - it is finalized when that
  inner `begin … end` exits, not when the routine returns (dcc32 37.0):
  an interface-typed inline `var` declared inside a nested
  `begin … end` inside a procedure runs its destructor (via
  `_Release`/`Destroy`) immediately at that inner block's `end`, before any
  code following the block runs - while an ordinary (non-inline,
  routine-top-level) local of the same managed type declared in the same
  procedure is finalized only at the routine's own exit, after the nested
  block has already finished. The same early-finalization timing applies to
  compiler-generated temporaries holding intermediate expression results
  inside the sub-block. A managed local declared inside a
  nested block is finalized at the end of the innermost enclosing
  `CompoundStmt` the declaration is scoped to (as with the for-header
  exception above: scope AND lifetime both follow the narrowest enclosing block).
  An inline variable an anonymous method captures lives in the routine's
  capture frame, not in its block: it is one variable for all iterations
  and is finalized with the frame (17.3.1).
- *Globals* (unit `var`) live for program duration; `interface`-section vars are
  visible to importing units, `implementation`-section vars are unit-private (ch.01).
- *Resolution order* for an unqualified identifier: §3.3.2 - the whole
  order in one place.
- *A variable never used* is hint `H2164` - its rule is 3.3.3.
- *AST:* no dedicated node; scope tables are built from declaration nodes.

### 3.3.2 Name resolution order

| | |
|---|---|
| **Introduced** | Pascal; with, helpers, nested types and generics added their steps later |
| **Deprecated** | - |
| **Status** | ✅ Current |

Which declaration an identifier means. The rules for single constructs
live in their chapters; this section is the order they fit into: the
principles, the order of the scopes for a name in a routine body (steps 1
to 7), the scopes each other place consults, the complete list of
exceptions, and then each rule's detail. (What a binding reports when the
declaration carries a hint directive is 2.5.3: the use is the binding,
after overload resolution.) dcc64 37.0 throughout; a rule checked on a
later day carries its date.

**Principles**

- **First hit.** The scopes form a chain, innermost first, and the FIRST
  scope that declares the name decides. The search does not go on to find
  a "better" candidate - a wrong kind, a wrong type or a wrong argument
  list in the scope that declares the name is an error there (`E2010`,
  `E2250`, `E2029`), not a reason to look further. `E2003 Undeclared
  identifier` only when the whole chain misses. The cases in which a
  candidate is passed over or the search goes on are a closed list
  (*Exceptions* below).
- **Position counts.** A declaration exists from its declaration on. One
  written below the reference is not there yet and hides nothing: the
  search goes on outward. The one thing position never limits is a
  structured type's members - a method body sees all of them, wherever
  they are declared (*Position in detail* below). Whether a declaration's
  own type and value already see its name - a true constant's do not, a
  typed constant's and a variable's do - is 3.3.1's table.
- **A routine's heading is looked up outside the routine** (§6.2): the
  parameter types, defaults and result type see neither the routine's
  parameters nor its locals - only its own generic parameters.
- **A qualifier's head is an ordinary bare name** (§1.2.3): `A.B` looks up
  `A` by this same order - a member, a local, a with target's member named
  like a unit hides the unit there - and only then `B` in what `A` is
  (*Qualified names* below).
- **A `class constructor` or `class destructor` is no name a lookup finds**
  (§15): in a method of a class with `class destructor Finalize`,
  `Finalize(S)` is the intrinsic, and `Zap(S)` for `class destructor Zap` is
  `E2003 Undeclared identifier`. dcc64 37.0, 2026-12-11.

**The order, for a name in a routine body** - from the innermost:

1. **`with` targets**, the innermost `with` first and, in `with A, B do`,
   `B` before `A` (§5.7). A target member outranks EVERYTHING below,
   locals, parameters, an inline `var` declared in the body itself,
   `Result` and `Self` included. A target after the first is itself looked
   up inside the targets before it.
2. **The routine's own block, then the enclosing routines' blocks
   outward**: inline vars (from their declaration), locals, local
   constants and types, parameters, `Result` in a function (a field named
   `Result` in the method's class does not hide it: `Result := 5` in
   `function TK.R: Integer` compiles beside a `Result: string` field -
   2026-10-07), nested routines. A nested routine sees its enclosing
   routine's locals ahead of Self's members (an enclosing method's local
   `V` over the field `Self.V`).
   The block holds as well (dcc64 / dcc32 37.0, 2026-11-29): its LABELS -
   a `label L` hides a unit variable `L` in the routine and in its nested
   routines (`L := 5` is `E2029 ':' expected but ':=' found`) and clashes
   with a local or an inline variable of the body (`E2004`); `Self` in a
   method and a generic method's own type parameters (a local of either
   name is `E2004`, 3.3.1). ⚠️ So a MEMBER named `Self` does not hide
   it: beside a class's `property Self[I: Integer]: TItem read GetItem;
   default;` (the type's own or an ancestor's, of another unit too), a bare
   `Self` in the class's method - and in a routine nested in it - is the
   instance: `TH.Create(Self, Self[0])` for `constructor Create(AOwner:
   TColl; AItem: TItem)` compiles, `I := Self` for an `I: TItem` is `E2010
   Incompatible types: 'TItem' and 'TColl'` (dcc64 37.0, 2026-12-18).
   An anonymous method's block is a routine
   block of its own: its parameters and inline variables may hide the
   enclosing routine's names. An `on E: T do` handler declares `E` for its
   statement only, and it may hide a local of the same routine (18.1.2); a
   `for var` counter belongs to its statement too (3.3.1).
   The routine's OWN name is not in its block. It is found where the
   routine is declared - step 4 for a unit-level routine, the enclosing
   block for a nested one, step 3 for a method - so a parameter or a local
   of that name hides it (`function F(F: Integer): Integer`, `function F:
   Integer; var F: Integer;` compile) and so does a `with` target's member
   (`with R do F := 7` in function `F` stores to `R.F`). In a function the
   name on the left of `:=` is the result (`Len := 5` in `function
   TKid.Len`).
3. **In a method - and in a routine nested in one - Self's type**: the
   active class or record HELPER for the type first (§15.3.3: a helper's
   `Own` over the class's own `Own`), then the type's own members, then
   its ancestors' up to TObject (an `object`'s up to its last written
   ancestor - it has no implicit root, §11.5), each ancestor's helpers by
   §15.3.3. A heritage-less class's implicit root is `System.TObject`
   itself, not whatever `TObject` the `uses` clause names (§11.1.1).
   ⚠️ The members - the ANCESTORS' included - come before the unit scope,
   whatever the unit declares (2026-10-06): an inherited routine, field or
   method outranks a routine, a constant or a function of the method's own
   unit (`Kind = 0` with an inherited `Kind: Integer` beside a unit
   constant `Kind = 'x'` compiles), `ToString` in a method reaches
   TObject's over a unit constant `toString`, and a nested class's
   ancestor's member outranks the OUTER type's own member of the name.
4. **The unit's own declarations**: unit level of the implementation and
   the interface, enum values of its enumerations (and of nested ones -
   §2.2.4). A program's own name is a declaration of this step: `program
   P; var P: Integer;` is `E2004`, and `P.L` names its variable `L`
   (dcc64 / dcc32 37.0, 2026-11-29; a unit's: 1.1.2). A LOCAL variable of the
   same name is no clash and the heading's name is no use of it: `program
   P; procedure A; var P: PChar; begin end;` is `H2164` for it (dcc64 /
   dcc32 37.0, 2026-12-01).
5. **In a method of a NESTED type, the outer types' members**, the
   innermost outer type first (in `TA.TB.TC.M` a bare `N` is `TB.N` over
   `TA.N`), each with its ancestry - its own member or an ancestor's, of
   this unit or another. They come after the unit's own declarations and
   before the used units (2026-10-07): in `TOuter.TInner.M`, TInner's
   ancestry lacking the name, a bare name is the unit's own routine,
   constant or implementation-section constant over an instance method,
   class method or constant of TOuter (`const KO = 3` in TOuter loses to
   the unit's `KO = 30`); with no unit declaration of the name, TOuter's
   member outranks a used unit's routine and a System declaration
   (`MaxInt = 7` in TOuter is 7).
   Step 4 counts only what the unit has declared ABOVE the reference: a
   unit constant or routine declared below the method does not hide the
   outer member (`KA` is TOuter's with the unit's `KA` after the method),
   while one declared between the outer type and the method does - in the
   method's `var` section too (`L: TX` is the unit's `TX = Integer`
   declared after TOuter, not `TOuter.TX = string`).
   A GENERIC type's own type parameters rank at this step as well, not
   with the type's members in step 3: in a method body of `TGen<T>`, a
   unit-level type `T` declared above the body is what `T` means (*In a
   structured type's declaration* below). A generic METHOD's own type
   parameters do not - they are of step 2: with a unit `U = Int64` above,
   `TK.Sz<U>`'s `var L: U` and `Sz2<U>(A: U)`'s `A` are the parameter (2
   bytes for `Sz<Word>`).
6. **The used units**, in the reverse of the order they entered the unit:
   in the plain case the implementation section's `uses` before the
   interface section's (`F` of a unit in the implementation `uses` over
   `F` of one in the interface `uses` - 2026-10-07), and in each clause
   the LAST entry first; the exact order is *Step 6 in detail* below. An
   undotted entry's unit name is an identifier of this step and hides a
   routine of that name in a used unit (§1.2.3: `uses Log` makes
   `Log('a')` `E2029`); a dotted entry declares no identifier. Being of
   this step, a used unit's name clashes with nothing the module declares
   and is hidden by it: after `uses U;` a program's `var U: Integer;` or
   `procedure U;` compiles (dcc64 / dcc32 37.0, 2026-11-29).
   A missing entry is fatal (F2613, 1.2.2), so no binding to an EARLIER
   entry is ever judged beside it: the missing one, coming later, could
   hide it (2026-12-02).
7. **`System`, then `SysInit`** (§1.2.4) - the predefined names and the
   intrinsics are `System`'s, so EVERY step above hides them (B.4: a local
   `Length`, a used unit's `procedure Low;`, a type `Text = Integer` of a
   used unit). The flow intrinsics' limits (5.6) follow the binding: a used
   unit's `Break` is a call, `System.Break` the intrinsic.
   A type slot is no exception: with a used unit's `text = PAnsiChar`, a
   parameter or variable written `key: text` is a PAnsiChar - `Q(nil)`,
   `T := nil` compile - in that unit and in every unit calling it, which
   need not use the declaring unit (dcc64 37.0, 2026-12-11).

**The scopes each place consults.** The steps are the order's; "so far"
is the position principle.

| the name stands in | scopes, in order |
|---|---|
| a routine's body - its statements and local declarations | 1 (inside a `with`), 2, 3 (a method, a routine nested in one), 4, 5 (a nested type's method; a generic type's parameters), 6, 7 |
| a declaration at unit level | 4 so far, 6, 7 |
| a structured type's declaration - a field's type, a member constant's value, a method's parameter and result types and defaults, a property's type and its `index` / `default` values, a variant part's labels | 4 so far; the type's own nested types, constants and generic parameters so far; for a nested type the outer types' the same way, with their ancestry; 6; 7. Never the type's fields, methods and properties, never its own ancestors' members |
| a routine's heading | the routine's own generic parameters, then the scopes of the place it is written in - never its parameters or locals. A method's implementation heading: as its declaration in the type, read at the heading's own position |
| a property's `read` / `write` names | the declaring type's members declared ABOVE the property and its ancestors' members (a helper: its helper ancestors'), nothing else - a unit's variable, an undeclared name and a member declared below are each `E2168 Field or method identifier expected` (13.1.1, which owns the rule) |
| a property's `stored` name | the same member lookup; a name it does not find is read as a constant expression in the scopes of a structured type's declaration (the row above) - a true constant compiles, a variable or a function is `E2026`, an undeclared name or a member declared below `E2003` (13.1.1) |
| a resolution clause's target | the type's own methods, declared above or below the clause, and its ancestors', nothing else - a unit-level routine or an undeclared name is `E2003`, reported at the class's heading |
| an attribute's name and arguments | the order of the place it stands in, the name tried with the `Attribute` suffix first; in a type's body that place is the row *a structured type's declaration* - the type's nested constants and types declared above, never its fields, never its ancestors' members (19.3.4) |
| an operand of an `asm` body | the BASM reserved words, then the order from the routine the body belongs to |
| after a dot | what the left side denotes, nothing else |
| after `inherited` | the ancestry of the method's class, nothing else |
| the last segment of a method's implementation heading | the qualifying type's own body |

**Exceptions - the complete list.** A candidate is passed over, or the
search goes on past the scope that declares the name; the chain is not
reordered, the last one excepted.

- *Generic arity.* A TYPE of another generic arity than the reference is
  written with is passed over (§16.1.2: a bare `TFoo` passes over
  `TFoo<T>`, `TFoo<Integer>` over a plain `TFoo`, and a bare `Pointer`
  over a used unit's `Pointer<T>` to the predefined type - B.4). Where `H
  < I1, I2 > (E)` may be either type arguments or two comparisons
  (§16.3.1), the head is first found with no arity at all: the first
  declaration of the name decides the reading - a value (a local
  shadowing a generic method included) makes comparisons and no filter
  applies; a type with a generic declaration of the name in reach, or a
  routine whose overload set holds a generic one, makes type arguments
  (16.3.1), and the filter then applies as to any written arity.
- ⚠️ *Visibility.* A MEMBER the code cannot see (private of another unit,
  strict private outside its type) is passed over, not reported: the walk
  goes on up the ancestry, then on to the unit (step 3). A descendant in
  another unit calling bare `Foo`, where the direct ancestor's `Foo` is
  `private`, runs the grandancestor's public `Foo`; with none, the unit's
  or a used unit's `Foo` - never E2361. A `strict private` member is
  passed over in a descendant of the same unit too (plain `private` is
  seen there - ch.11's friend rule). An overload set is passed over only
  when none of it is visible: of a set that leads with a private overload
  a descendant's call takes the protected one. 2026-10-06. How a
  QUALIFIED access ends under the same filter - which other member binds,
  and when E2361 / E2362 is reported - is 11.2.1's.
- *`overload`.* In a UNIT scope the search goes on through the used units
  and merges their overloads of the name (§6.3.3). In a MEMBER scope a
  helper's routine set marked `overload` merges with the type's own set
  and the walk goes on through the ancestors' sets and their helpers' by
  §6.3.3; a set without `overload` hides them (§15.3.3). It never goes on
  from a MEMBER's overload set to the unit's routines: `Pick(5)` against
  an inherited `Pick(A: Boolean); overload` beside a unit-level `Pick(A:
  Integer); overload` is E2250, the ancestor in the same unit or another
  (2026-10-06).
- *An attribute's name* is looked up twice, with the `Attribute` suffix
  first (*Names looked up by another rule* below).
- ⚠️ *Lookup history, in a method of a nested type* - the one place where
  the order itself gives way. When the unit has already written the name
  BARE earlier, outside the nested type's methods, and it resolved there
  to a used unit's declaration or to an intrinsic, the nested method's
  bare name is that declaration too, past the outer type's member (step
  5). `SS(nil)` (a routine of a used unit) in a routine above
  `TOuter.TInner.M` makes M's bare `SS` that routine, where without it
  `SS` is TOuter's inherited instance method and E2124; the same earlier
  use written `UO.SS` qualified, or placed AFTER M, changes nothing.
  `Default(X)` is the same with the intrinsic against an outer class
  property `Default`, and so is a CLASS method of the outer type's
  ancestor - which compiles either way, so the difference shows at run
  time: `LaCS` is the ancestor's class function (7) in a nested method
  with no earlier bare use, a used unit's `function LaCS: Word` (1000)
  after `LaCS;` in a routine above; `Length('abc')` the ancestor's `class
  function Length` before a bare `Length('ab')` in a routine, the
  intrinsic (3) after it. So a unit may compile only because of an
  earlier bare call: with an instance method of the name in the outer
  type's ancestry, the earlier calls written qualified make the nested
  method's bare call E2124. dcc64 37.0, 2026-10-08.
- *Nothing else.* A wrong KIND is not passed over: a routine's local
  variable `TFoo` hides the unit's type `TFoo` in a type position too
  (`var TFoo: Byte; X: TFoo;` is `E2007 Constant or type identifier
  expected`; dcc64 37.0, 2026-11-29) - what looks like a kind filter in a
  structured type's declaration (`Params: Params`) is its fields not
  being in scope there. What the name that is no type then says depends
  on the position and on its kind alone (dcc32 37.0, 2026-12-11; dcc64
  37.0, 2026-12-20 - six kinds in seventeen positions):

  | the position | a true constant, an enumeration value | a variable, a typed constant, a routine, an error symbol (below) |
  |---|---|---|
  | the full type syntax: an alias `T = X`, an array's element, `array of X`, `set of X`, `file of X`, a field, a `var` section's variable, a typed constant | `E2029 '..' expected but ';' found` - the name opens a subrange (2.2.5): `V: Limit;`. A typed constant's `C: ev1 = 0` is `E2008`, the low bound taking the `=` | `E2007 Constant or type identifier expected` |
  | an array's index, `array[X]` | `E2029 '..' expected but ']' found` | `E2007`, then `E2100` |
  | a type's name alone (6.2.6): `^X`, `class of X`, `class(X)`, a distinct `type X`, a parameter, an open array's element, a result type, a property's type, a procedural type's parameters | `E2005 'X' is not a type identifier` (`Q(B: Limit)`) | `E2005` (`P(B: G)`) |
  | an inline variable, `var I: X` | `E2622 Type identifier expected` (`var V: Limit;`) | `E2622` (`var T2: T;` after `var T := 5;`, `var V: TC;`); a routine there is the compiler's internal error (dcc64 37.0, 2026-12-11) |

  `^X` and `class of X` are completed at the end of their type section
  and report there. An undeclared name is `E2003` at its first use and of
  the right column from then on (the error symbol, *Position in detail*).
  In a method's `var` section the class's members come first: a field or
  a property of the class - its own, or an inherited one it sees - hides
  the type of that name, `F: Text` beside an inherited `property Text`
  and `G: Byte` beside a field `Byte` are `E2007` as `H: Real` beside a
  method `Real` is (dcc64 37.0, 2026-12-16).
- *A var section's own name is in scope at its type.* `var TFoo: TFoo;`
  in a unit's, a program's or a routine's `var` (or `threadvar`) section
  is `E2007 Constant or type identifier expected` at the type, though
  `TFoo` names a type of the unit or of a used unit (`var TX: uA.TX;`
  alike, the qualified name too): the variable is declared before its type
  is read (3.3.1's table, which has the other kinds of declaration - a
  field, a `class var`, an inline `var` and a parameter are not); a name
  already declared in the section is `E2004` alone; in
  a nested type the error is the nested shape's (`var TFoo: ^TFoo;` is
  `E2005 'TFoo' is not a type identifier`). dcc64 37.0, 2026-12-15.
  So a field's type naming a member of its own type is looked up outside
  the type: with no type of the name, or with one declared later (a
  field takes no forward type, 11.1), it is `E2003 Undeclared identifier` -
  `TR = record R1: Integer; R2: R1; end`, `A = class B: B; end; B = class
  end;` (then `E2004 Identifier redeclared: 'B'` at the later type, dcc's
  recovery having declared the name). dcc64 37.0, 2026-12-18.
  And an INSTANCE member reached where there is no
  instance (an outer type's, step 5) is `E2124 Instance member 'F'
  inaccessible here`, not passed over - in an instance method of a nested
  type too (`FX` of TOuter in `TOuter.TIn.M`; a nested class cannot
  descend from its outer one, E2086). dcc64 37.0, 2026-12-16.

**Position in detail**

- *What exists from its declaration on:* an inline `var` (§3.3.1); what a
  conditional's `Declared()` sees (§1.3.9: only what lies above it); the
  declarations of either section of a unit and a routine's own - a
  routine body naming an implementation-section variable, type or routine
  declared below it is `E2003`, and so is a nested routine naming a local
  of its enclosing routine declared after it (`procedure A; procedure B;
  begin L := 1; end; var L: Integer; ...` - dcc64 37.0, 2026-10-15). In a
  nested type's method the answer can also depend on what the unit wrote
  BEFORE (the lookup history above).
- *An undeclared name is entered as an error symbol.* The name an `E2003`
  reports is entered into the scope of the routine the use stands in -
  outside a routine body, of the program or unit (a unit's interface and
  implementation are one scope here). A later use of it in that scope is
  no second E2003, and a later declaration of it there is `E2004
  Identifier redeclared`: a local section's type after a variable that
  named it, an inline `var` or `for var` anywhere later in the body (a
  nested block's too), a constant after another that named it, an
  implementation declaration of a name the interface used. A declaration
  outside that scope is none: a global after the routine, an outer
  routine's local after a nested routine that used it. The E2004 stands
  at the token after the declaration's `=` or `:` - the type or the value
  - so the rule of errors close together (appendix C) can hide it: `type
  A = B;    B = Integer;` on one line is the E2003 alone (`Integer` 10
  columns after the `B` of the E2003), with one space more both.
  dcc64 37.0, 2026-12-02. A member name after a dot that is `E2018 Record,
  object or class type required` - `I.Twice`, `5.Twice`, `S.Foo` over a
  value of no structured type - is entered the same way: a later bare
  `Twice` in that routine (or the program's block) is no E2003. A missing
  member of a record (`R.Foo`, an E2003 after the dot) enters nothing: a
  bare `Foo` after it is its own E2003. dcc64 37.0, 2026-12-11.
  A routine's HEADING - its parameters, defaults and result type - and a
  structured type's declaration are no scope of their own here: the
  name is entered around them, in the scope the routine or the type is
  declared in (dcc64 37.0, 2026-12-18). `procedure P(X: TP);` then a
  global `type TP` is `E2004`, and so is `type A = class B: B; end; B =
  class end;` (the `B` of the field enters the program's scope) or a
  class's `F: TX` above its own `type TX` with a global `TX = Word` later
  in the section; the type's own `TX` below the field is none.
- *The entered name is no type* (dcc64 37.0, 2026-12-18). It is the right column of the table above. Met again where
  a type is read - the scope it was entered into, or one around the use,
  reached first - it is `E2007 Constant or type identifier expected` as a
  variable's, a field's, a typed constant's or an array's element type
  (`var W0: TW; var W1: array of TW; const K1: TW = 0;`, a local `var L:
  TW` of a routine below), and `E2005 'TW' is not a type identifier` as a
  parameter's type (an open array's element too), a result type or a
  property's type. As a value, a pointer's target or an argument of
  `SizeOf` nothing more is said. A declaration found `E2004` keeps the
  error symbol: `var V: TQ; type TQ = Integer; var V2: TQ;` is `E2007`
  at V2. And where the module's declarations come first - a type's own
  declaration and a method heading (the lookup history above) - the error
  symbol is found before the type's nested type of the name: with `F:
  TN3` above T3's `type TN3`, `procedure T3.P(X: TN3)` is `E2005`. So is
  `C: TG<>` after `B: TG` (the bare `TG` of a generic `TG<T>` was the
  E2003): `E2007` (16.3.1).
- *Within one `type` section* the same holds - `TA = record X: TB; end;
  TB = Integer;`, `array[0..K]` above `const K`, `class(TD)` above `TD`
  are each `E2003` - with three exceptions, each completed in that
  section: a pointer's target (`PB = ^TB` above `TB`, §10.1.1), a class
  reference's (`TDClass = class of TD` above `TD = class`), and a class or
  interface named after its forward `TFoo = class;` (§11.1.1).
- ⚠️ *A type inside its own declaration* is `E2086 Type 'T' is not yet
  completely defined` wherever the use needs the type COMPLETE (dcc64
  37.0, 2026-12-20 and 2026-12-21):
  - *A record and an `object` are incomplete up to their `end`.* Refused,
    each needing the size: an instance field of the type (`TR = record F:
    TR; end`, `TO1 = object F: TO1; end`), a variant part's field, a
    static array of it as a field or a `class var` (`class var A:
    array[0..1] of TR`), a nested static array type or a nested record's
    field of it, `SizeOf(TR)` in a member constant, a typed constant, a
    parameter's default or an array bound (`set of 0..SizeOf(TR)` too),
    and itself as the ancestor (`TO1 = object(TO1)`). Accepted, none
    needing the size: `^TR`, `array of TR`, `file of TR`, a method's
    parameter and result, a procedural field (`procedure(X: TR)`), a
    `class var X: TR`, a property's type, the nested types `PR = ^TR`, `TD
    = array of TR`, `TF = file of TR`, `TS = procedure(A: TR)`, and an
    instance of a generic CLASS (`F: TGC<TR>`); an instance of a generic
    RECORD is `E2564 Undefined type 'TR'` (`F: TG<TR>`).
  - *A class and an interface are complete for everything but their
    ancestor list.* A field of the class's own type, a static array of
    it, `SizeOf(TC)` and a nested record's field of it compile - each a
    reference. E2086 only: `TC = class(TC)`, `II = interface(II)`, a
    nested `class(TC)` of its outer class, and a helper of itself (`TH =
    class helper(TH) for TC`).
  - *Every other type is incomplete to its `;`:* `TA = array[0..1] of
    TA`, `TA = array of TA`, `TP = ^TP`, `TS = set of TS`, `TF = function:
    TF`, `TX = TX` and `TX = type TX` are E2086 (the alias: 2.5.1, with
    its one exception, the nested re-export); `TCR = class of TCR` is
    `E2021 Class type required`.
- *A declaration below the reference hides nothing:* a USED unit's,
  System's or an enclosing routine's declaration of the name is what the
  reference means - never an error, never the declaration below. With a
  used unit's `TX = Int64`, `KX = 10`, `function FX: Int64` and `var GV`,
  and the unit's own `TX = Byte`, `KX = 1`, `FX(const S: string)` and an
  enclosing routine's `var GV` written after the reference: a method's
  implementation heading (`procedure TK.M(A: TX)` above the
  implementation's `TX`), its `var` section, a nested routine's `var`
  section and statements, a statement's `SizeOf(TX)`, `FX`, `KX`, a
  nested routine's `GV` above its enclosing routine's local, a field `F:
  TX` and a constant `C = KX` above the section's or a later section's
  declaration all take the used unit's; below the declaration the unit's
  own (dcc64 37.0, 2026-11-07). So a class reference type declared in the
  implementation below the method headings that name a used unit's class
  reference of the same name leaves those headings the used unit's.
- *The three exceptions are completed in their section AHEAD of a used
  unit's name:* `PX = ^TX; TBC = class of TBase; TX = Byte; TBase = class
  ... end` make `PX` a pointer to the section's Byte and `TBC` its TBase
  (assigning the used unit's `TBase` to it is `E2010`), and after `TBase =
  class;` a field `B: TBase` is the section's class. Above the forward
  `TFoo = class;` the section's TFoo is not there yet: `TA = class P:
  TFoo; end; TFoo = class; TFoo = class ... end` takes a used unit's
  TFoo, or is `E2003` with nothing else to find.
- *A forward counts at a member list that declares its name:* after
  `I = interface;` a method of a structured type named `I` (an interface
  of a type library writes `function CalculatedFields(out RHS:
  CalculatedFields): HResult;`) leaves every parameter and result type
  `I` of that member list the interface, the member ahead of it or behind
  it alike - the type's own methods are never in reach there (table
  below), and the forward makes the section's `I` visible from the
  forward on, though it is completed further down. `T = class; C1 =
  class function T(out R: T): Integer; procedure Q(X: T); end; T = class
  end` compiles, the implementation headings `function C1.T(out R: T)`
  too (dcc64 37.0, 2026-12-16).
- ⚠️ *An implementation heading is read at its own position, and must
  still denote its declaration's types:* `E2037 Declaration of 'M'
  differs from previous declaration` at the heading's line (then `E2065
  Unsatisfied forward or external declaration` at each declaration) when
  a declaration made between the two changes what a name of the heading
  means (dcc64 37.0, 2026-11-13). With a used unit's `TX = Int64`, a
  class's `M(A: TX)` and `Q(const S: string; A: TX)`, and the
  implementation's `TX = Byte` above `procedure TK.M(A: TX)` and
  `procedure TK.Q(const S: UnicodeString; A: TX)`, each heading is
  `E2037`, while `N(A: UX.TX)` and `O(A: Int64; B: LongInt)` for `O(A:
  TX; B: Integer)` pair - the identity is the type's, through plain
  aliases (2.6.1). The same for a name the type's own declaration bound:
  a unit-level `TX = Int64` declared between `TOuter = class type TX =
  Byte; procedure P(A: TX); end` and `procedure TOuter.P(A: TX)` - after
  TOuter in the interface, or in the implementation - makes the
  implementation's `A` the unit's Int64 against the declaration's Byte:
  `E2037 Declaration of 'P' differs from previous declaration`.

**Step 6 in detail: the order of the used units**

- ⚠️ *The used units are searched in the reverse of the order they
  ENTERED the unit's import table - and the interface section can enter
  an implementation entry's unit early.* The order of entering: the
  interface entries as written, then the units the interface's
  declarations enter, then the implementation entries not entered yet, as
  written. A unit enters early when the interface section BUILDS a type
  out of one of its types - the type named reached through another unit's
  plain aliases, its DECLARING unit entering. An implementation entry
  naming such a unit keeps that early place: every implementation entry
  not entered early outranks it, the interface entries do not; two
  entered early rank in the reverse of the order they were first named.
  The plain case of step 6 is its corollary. dcc64 37.0, 2026-11-14 (an
  external routine and an ordinary one alike).
- *The shapes.* uA and WinB both declare `function F` and `const K`;
  uMid's interface uses WinB and declares `TRecM = TRecB`, `TProcM =
  TProcB` (WinB's record and procedural type). A unit whose interface
  uses uMid and whose implementation uses `uA, WinB` binds `F` and `K` to
  WinB's - and to uA's when its interface declares any of: `TX = class F:
  TRecM; end`; a method `function G: TProcM` or `procedure P(A: TRecM)`
  or a property of the type in a class; `TR = record F: TRecM; end`;
  `array[0..1] of TRecM`; `^TRecM`; `set of` an aliased enum; `class of`
  an aliased class; `class(TClsM)`; `procedure(A: TRecM)`;
  `TArray<TRecM>`; `type TRecM`; a class's nested type built so; a typed
  constant `C: TRecM = (...)`; a variable of an inline type (`var V:
  array of TRecM`, `var V: record F: TRecM; end`). Nothing enters with a
  plain alias `TRecN = TRecM`, a variable of a named type `var V: TRecM`,
  a unit-level routine's heading (`function G: TRecM`, `procedure Q(const
  A: array of TRecM)`), an interface type's methods, or a class of uMid's
  own whose field is a WinB type (`class(TM)` over uMid's `TM = class F:
  TRecB; end` - the type named is uMid's). With WinC's `TRecC` aliased
  too, `TR = record C: TRecMC; B: TRecM; end` (WinC's first) and `uses
  WinB, WinC` bind WinB's - the reverse of the clause.
- *Entering makes nothing visible:* with WinB unlisted, `WinB.K` stays
  `E2003`.

**In a structured type's declaration** - a field's type, a class
constant's value, a method's parameter and result types, and the same
heading repeated on the method's implementation - the chain is steps 4 to
7 with the TYPE's own nested types and constants (and its generic
parameters) in step 5's place: after the unit's declarations made so far,
not before them as in a method body. dcc64 37.0, 2026-10-07:

- *The type contributes its nested TYPES and CONSTANTS only - its
  fields, methods and properties are not in scope in its own declaration*
  (dcc64 37.0, 2026-11-29). They hide nothing: `TRec = record Integer:
  Byte; X: Integer; end` compiles and `X` is System's Integer, and so do
  `TC = class F: Byte; property Word: Byte read F; function G: Word; end`
  and a class with `function Word: Byte; function G: Word;`. And they
  cannot be named: `Y: Byte; const K = Y;`, `F: Byte; G:
  array[0..SizeOf(F)] of Byte;`, `class var V: Integer; const K =
  SizeOf(V);`, a record's `X: Byte; const K = SizeOf(X);` and a property's
  `index N` over a static class function `N` are each `E2003`. A nested
  constant or type IS in scope, from its declaration on (`const K1 = 5; K2
  = K1 + 1; var A: array[0..K2] of Byte;` compiles; with `K2` declared
  below `A`, `E2003`), and hides a used unit's and System's: `TC = class
  const Integer = 5; var X: Integer; end` is `E2029 '..' expected but ';'
  found`. This is why a member may be named like its own type (`Params:
  Params`, B.11). "From its declaration on" holds for every name of the
  body (dcc64 37.0, 2026-12-18): a field's type or array bound, a
  constant's value, a method's parameter, default and result types, a
  `message` constant, a property's `index` and `default` values, and a
  nested type's field naming a member of the outer type - each above the
  member it names is `E2003` (`A: array[0..KP]` above `const KP`, `F: TN`
  or `procedure P(X: TN)` above `type TN`, `property PS: Integer read FS
  default KS` above `const KS`), and an outer declaration of the name made
  before the type is what it means - a forward `Country = class;` above
  the type counts, its completion below it does not matter (`FCountry:
  Country;` above `property Country: Country` compiles and names the
  class). Not a member LOOKUP: a property's
  `read` / `write` naming a member below is `E2168` and `stored` follows
  §11.1.2, and a method resolution clause may name a method declared
  below it (`procedure I1.Foo = Bar;` above `procedure Bar;` compiles).
  Inside ONE `type` section of the body a pointer's target and a forward
  `TFw = class;` are completed in that section as at unit level (`type PN
  = ^TN; TN = record end;` compiles); a `type` word between them starts a
  new section, and `type PN = ^TN6; type TN6 = record end;` is `E2003`
  for TN6. A variant part's branch LABELS (§9.1.3) follow it too:
  a label `A` with a tag field `A` and no constant `A` around is `E2003`
  (dcc64 37.0, 2026-11-25).
- *The unit's declarations made so far come first:* with a unit-level
  `TX = Int64` and `KX = 10` above `TOuter = class type TX = Byte; const
  KX = 1; C = KX; var F: TX; procedure P(A: TX); end`, `F` is an Int64,
  `C` is 10 and `P`'s `A` an Int64 (declaration and implementation
  heading alike), while a local `L: TX` in a method BODY of TOuter is the
  Byte; without the unit's declarations all are TOuter's. Records alike
  (`TR = record type TX = Byte; var F: TX; end` below a unit `TX =
  Int64`: `F` is 8 bytes), and so are a parameter's DEFAULT value
  (`function D(A: Integer = KX)` is 10), a property's TYPE (`property PP:
  TX read FF` is an Int64; an ancestor's `TY` there is `E2003`) and the
  values of its `index` and `default` specifiers (`index KX`, `default
  KX` are 10).
- *The used units and System come after:* with a used unit's `TX =
  Int64` and `KX = 10`, TOuter's own `TX = Byte`, `KX = 1` and even a
  nested `Integer = Word` are what its field types and constants name.
- *A generic type's parameters rank with its nested types:* a unit-level
  `T = Int64` declared above `TGen<T> = class F: T; end` makes `F` an
  Int64 for `TGen<Word>` - in the method bodies as well (`var L: T` is 8
  bytes), so a type parameter named like a unit type declared above the
  generic is that unit type everywhere in it. "So far" is literal: with
  the unit's `T = Int64` declared BELOW TGen, `F` is the parameter (2
  bytes for `TGen<Word>`) and a method body written below that
  declaration still takes the unit's `T` (8 bytes).
- *A nested type's declaration the same:* `TInner = class F: TX; end`
  inside TOuter takes the unit's `TX` declared above TOuter, TOuter's `TX`
  when the unit's is declared after TOuter.
- *The type's ANCESTORS' members are not visible from its own
  declaration at all:* in `TDer = class(TBase)`, a field `G: TX` or a
  constant `C = KB` naming TBase's nested type or constant is `E2003`
  (the method body sees them - step 3). A USED unit's declaration is then
  what such a name means: `G: TY` and `const C = KB` in `TDer =
  class(TBase)` take a used unit's `TY = Int64` and `KB = 70` over
  TBase's `TY = Byte` and `KB = 7`, whichever order the `uses` lists them
  in. A type NESTED in TDer does see them - an outer type's ancestry
  ranks before the used units (§11.4.1: `TSub = class F: TX; end` inside
  TDer is TBase's `TX`, and `TDer.TSub`'s `S: TY` is TBase's Byte with
  the used unit's `TY = Int64` beside it).
- *Member lookups inside a declaration.* The names of a property's
  ACCESSORS - `read`, `write`, `stored` - are looked up among the type's
  own members above the property and its ancestors' members, and for
  `read` / `write` nowhere else (`property P: Integer read F` is the field
  `F` with a unit variable `F` declared above the type; `read FB` naming
  an ancestor's field compiles; a unit variable alone, with no such
  member, is `E2168`); `stored` then reads a name that is no member as a
  constant expression (`stored KT`, `stored KI = 5`, `stored not KT` over
  unit constants compile, a unit variable or function is `E2026`) -
  13.1.1 owns both. The target of a method resolution clause is a method
  of the type or of an ancestor alone (`function IGet.Get = GetIt;` names
  an inherited `GetIt`; a unit-level procedure is `E2003`). Nothing else
  in a declaration finds the members. dcc64 37.0, 2026-12-21.

**Qualified names**

- *The head.* The head identifier is looked up by the ordinary order;
  when nothing nearer than the unit level takes it, the LONGEST dotted
  prefix that spells a unit qualifier - a `uses` entry as written,
  `System`, `SysInit`, the unit's own name - is the unit, and the rest
  are members (dcc64 37.0, 2026-11-29: units `A` and `A.B` both used, in
  either order - `A.B.C` is `A.B`'s). A MEMBER of the method's class
  hides a unit only inside a routine's BODY (its declarations and
  statements); in a type's declaration and in a routine heading - a
  method's implementation heading included - the head is still the unit.
  With an inherited property `uA` and a unit `uA` declaring `TX`, a field
  `F: uA.TX` and `procedure TKid.M(A: uA.TX)` compile, while `var L:
  uA.TX` in M's var section is `E2007` and `uA.TX.XF` in its statements
  `E2018` (dcc64 37.0, 2026-10-13). A head spelling the unit's OWN name
  makes `B` a unit-level declaration of either section made so far, never
  a member of the enclosing type (§1.2.3). How the head ranks a unit's
  name against the declarations of the module is 1.2.3's: one of the
  module's own takes the head and the unit is not tried after it (`var
  System: Integer;` makes `System.SysUtils.IntToStr` `E2003 Undeclared
  identifier: 'SysUtils'`; in a unit `NS.U` with its own `var NS`,
  `NS.U.X` is `E2018`), while a USED unit's variable `Ns2` does not hide
  the unit `Ns2.Uu` (dcc64 37.0, 2026-12-20).
- *After a dot* (`A.B`), `B` is looked up in what `A` denotes, by the
  same first-hit rule: a unit's interface (plus the intrinsics for
  `System`, plus the implementation for the unit naming itself - §1.2.3);
  a type's or an instance's members - the type's active helper first
  (which one is active, and at whose position that is asked: 15.3.4),
  then the type, then its ancestry - with the same visibility filter; an
  enum type's values. A `{$IF}` designator follows the same rule, the own
  unit's name by position (§1.3.8).

**Names looked up by another rule**

- ⚠️ *An attribute's name takes the `Attribute` suffix first* (§19.3.4):
  `[X]` is `XAttribute` wherever the whole order finds it, the bare `X`
  only when it finds none. The suffix is tried first also for a name that
  already ends in `Attribute`. An attribute's arguments are resolved in
  the same scope as its name: in a type's member list the type's own
  nested constants and types declared above - no field (`[Tag(SizeOf(FX))]`
  over a field or a `class var` above is `E2003`), no ancestor's member -
  and a member declared below is skipped and the outer declaration of
  its name found: a unit's `KL = 100` wins over the type's `const KL = 7`
  written below the attribute (19.3.4; dcc64 37.0, 2026-12-20 and
  2026-12-21). A name in
  a `{$RTTI}` clause is looked up where the directive stands (19.2.1). A
  name in the first
  bracket of an interface body is looked up the same way, and what it
  finds makes it the first member's attribute or the GUID (§14.1.1, dcc64
  37.0, 2026-10-14); so is the name after a `Result:` target (`[Result:
  Tag]`), while after any other target word nothing is looked up.
- *The name after `inherited`* (12.1.2) is looked up in the ancestry of
  the method's class alone, the class's own members skipped - and nothing
  beyond it: with no ancestor member `Foo`, `inherited Foo` is `E2003`
  though the class itself and a used unit each declare a `Foo` (dcc64 /
  dcc32 37.0, 2026-11-29).
- *A method implementation heading's last segment* is not looked up along
  the order: it names a member of the qualifying type's OWN body, or is
  `E2003` (11.1.3).
- *A parameter's default value* is looked up by the order from the scope
  AROUND the routine: the list's own parameters are not in it (`(A:
  Integer; B: Integer = A)` is `E2003 Undeclared identifier: 'A'`), and
  a variable it finds is no constant - E2026 (§6.2.5). dcc64 37.0,
  2026-12-10.
- *Inside an asm body* (§6.10) an operand's Pascal name is looked up by
  the order from the routine the body belongs to - its locals and
  parameters, Self's members in a method (`CALL InternalHandler`), the
  unit, the used units - after the BASM reserved words, which always win.
  An operand's `A.B` is the one place where "after a dot" does not end in
  an error: `B` is `A`'s member when `A`'s type has one, and otherwise
  the name `B` by the order (§6.10).

**What a unit can reach of a unit it does not use.** The order finds a
UNIT-LEVEL declaration of a unit U - a routine, variable, constant, type,
a bare enum value - only through U itself: U in a `uses` clause (step 6)
or U = `System`/`SysInit` (step 7). A MEMBER of U's types - and an enum
value written after its type - is reached through whatever names the
type, and the type travels through other units' interfaces. dcc64 37.0,
2026-10-18, a program C using only V, whose INTERFACE uses U (`TFoo =
class procedure M; end`, `TCol = (cRed, cBlue)`, `function NewFoo:
TFoo`):

- compile: `var X := GetFoo; X.M`, `with GetFoo do M`,
  `GetList.First.M` through V's `TFooList = TList<TFoo>`, V's class
  helper for TFoo, `TBar.Create.M` through V's `TBar = class(TFoo)`,
  `TFooAlias.Create.M` through V's `TFooAlias = TFoo`,
  `TColAlias.cRed` through V's `TColAlias = TCol` - an enum value
  qualified by an alias of its type is U's value with U unlisted;
- through a second hop too: W's interface uses only V and declares
  `function GetW: TFooAlias`; a program using only W compiles `GetW.M`;
- E2003: the bare `NewFoo` and `uU.NewFoo` (a unit qualifier is a
  `uses` entry's identifier, §1.2.3), the bare `cRed`;
- through a unit V2 that uses U only in its IMPLEMENTATION nothing of U
  is reachable - its interface cannot name U's types: `GetObj.M` on its
  `TObject` result is E2003, `(GetObj as TFoo)` E2003 on `TFoo`.

### 3.3.3 Unused variables (H2164)

| | |
|---|---|
| **Introduced** | Pascal (pre-1995) |
| **Deprecated** | - |
| **Status** | ✅ Current |

`H2164 Variable '%s' is declared but never used in '%s'` (appendix
[C.4.4](C-diagnostics.md)) is said of a variable that the code generated
for its routine never names. The question is not "is the name written
anywhere" but "does the generated code name the variable", after the
compiler has folded what it folds.

**Example**

```pascal
procedure P;
var
  A, B: Integer;
begin
  B := SizeOf(A);   // SizeOf is answered by the compiler: no use of A
  Writeln(B);
end;                // H2164 Variable 'A' is declared but never used in 'P'
```

**Semantics & parsing notes** (dcc64 / dcc32 37.0, 2026-11-28)

- **Which variables.** A routine's `var` section, an inline `var` (3.1.3),
  a unit's `implementation`-section `var`, a program's or library's `var`.
  Never: a parameter, `Result`, a unit's `interface`
  variable, a `threadvar` (3.1.5), a typed constant, a variable declared
  `absolute` (3.1.4 - and its target counts as used by that declaration
  alone: `X: Integer; Y: Integer absolute X;` with no statement is silent
  for both; of a list of names only the FIRST is declared so for this
  hint - `B, C, D: Integer absolute A` is H2164 for C and D - and a target
  written as a field or an element at offset 0 (3.1.4), `B: Integer absolute V.X`, `C: Byte absolute A[0]`, is no use of V or A), an initialized variable of a unit or program (3.1.2:
  data; a hint directive after the type is no initializer - a program's
  `V: Integer deprecated;` is judged: `V := 1;` alone is H2077 beside the
  W1000, dcc64 37.0, 2026-12-11), a `for` loop's own inline counter or element, an `on E:`
  handler's variable, a variable of a record type that declares
  `Initialize`, `Finalize` or `Assign` (9.4.1: its storage is set up by
  code). An inline `var` is judged only when it has NO initializer
  (with one it is assigned - `H2077`) and its type is not managed: `var S:
  string;`, an interface, a dynamic array, a `Variant`, a method
  reference, a record or array holding one are silent, where the same
  declaration in a `var` section is reported (the inline form is
  initialized at its statement, which is code naming it).
- **What is a use.** Any occurrence in code that is generated: a read, a
  write (`V := 1` alone is `H2077 Value assigned to 'V' never used`, never
  H2164 - the border between the two messages is "named in generated code
  at all"; what H2077, W1035, W1036 and W1037 then say of a variable that
  is named is the flow analysis of the body,
  [5.8](05-statements.md)), `@V`, a `var` / `out` / `const` / untyped argument, a field or
  method reached through it, the control variable of a `for`, a name in an
  `asm` statement, a use in a nested routine or an anonymous method even
  when that routine is never called, a use only inside a
  routine that is itself never called.
- **What is not.** (a) An argument of an intrinsic the compiler answers
  itself: `SizeOf(V)` with any designator (`SizeOf(V.X)`, `SizeOf(V[0])`,
  `SizeOf(P^)`), `Low(V)` for every type - of a field or an element of it
  too, at any index (`Low(V.F)`, `Low(V[0])`, `Low(V[I])`) -, `High(V)` and
  `Length(V)` where the answer is a constant - a static array, a
  `ShortString`'s `High`, an ordinal, and so an element of a static array of
  static arrays (`High(V[0])`) - but not for a dynamic array or a long
  string, where they read the variable (dcc64 and dcc32 37.0, the
  designator forms 2026-12-02); `IsManagedType(V)`, `GetTypeKind(V)`, `NameOf(V)`,
  `{$IF Declared(V)}`. (b) Code a
  constant condition removes: the branch `if False then` / `if True then
  .. else` does not take, a `while False do` body, a `for` over an empty
  constant range (`H2135`), the operand a constant `and` / `or` never
  reaches (`if False and (V = 1)`, `if True or V`), and the condition
  itself; the constant may be a literal, a true constant, `not`, a
  comparison of constants (`SizeOf(Char) = 1`, `1 > 2`), a `case` over a
  constant selector. Every constant condition is folded, whatever types it
  (dcc64 and dcc32 37.0, 2026-11-30): a comparison of enumeration values
  (`ea > eb`, `Low(TE) <> ea`, `High(TE) < Low(TE)`, `TE(1) < TE(0)`,
  `Succ(ea) = ea`), of characters (`'a' = 'b'`, `Chr(65) = 'B'`), of
  Booleans (`KF = True`), of strings - literals and true constants (`'abc'
  = 'abd'`, `KS = ''`) -, of reals (`1.5 > 2.5`), of `nil` with `nil`;
  `Assigned(nil)`; a cast to a Boolean type (`Boolean(0)`, `ByteBool(0)`,
  a type declared as one); `Odd(2)`; `Trunc(1.5) = 2`; `ea in [eb]`;
  `High(V) < 0` of an ordinal variable; `SizeOf` of any type or variable
  (`SizeOf(TRec) = 4`, `SizeOf(R) = 0`, `SizeOf(TE) > 4`). A `case` over
  a constant selector - an integer, an enumeration value, a character, a
  Boolean, a true constant, `SizeOf(Char)` - is the branch it takes: the
  first whose labels (ranges too) hold the value, else the `else` part,
  and with neither nothing at all; a name in the other branches is not
  used, and one read in the taken branch is judged as if it stood there
  alone (`case 1 of 1: Writeln(A); 2: Writeln(B); end` - W1036 for A,
  H2164 for B). The inline counter of a loop that is removed - `for var J
  := 1 to 0 do`, `if False then for var J := 1 to 2 do Writeln(J)` - is
  H2164 too, typed or not; so is every inline variable declared in
  removed code, with an initializer and of a managed type alike (`if True
  then Writeln(1) else var X := 1;`, `if False then var S := 'a';`, `if
  False then var O := TObject.Create;`, `while False do var X := 1.5;`;
  dcc64 37.0, 2026-12-15); the row stands where an inline variable's
  does. Code after `Exit`
  is NOT removed (`Exit; V := 1` is H2077). (c) `Assert(V = 0)` under
  `{$C-}` - `System.Assert` alike; the state is read at the token after
  the call, and an `if V = 0 then Assert(..)` still reads V in its
  condition -, `Initialize(V)` / `Finalize(V)` of a type that needs none
  (`H2243`, `H2244`: a number, a Boolean, a character, an enumeration, a
  set, a pointer, a record or a static array of such - `Initialize(V)`
  after `V := 1` leaves the store with no H2077). The call is deleted
  whole, whatever designator it is given: `Finalize(GI.F)` over a
  `TG<Integer>`, `Finalize(AA[0])`, `Finalize(S[1])`, `Initialize(Q^)`,
  `Finalize(PInteger(Q)^)` (a cast and a `^`, a field or an element in
  between alike) leave GI, AA, S and Q unused, and nothing in the argument is read -
  after `I := 0; Finalize(AB[I, 1])` the store to I is H2077 (dcc64 and
  dcc32 37.0, 2026-11-30). A unit's or program's own variable is the one
  exception: named by such a call in a routine, a method, a nested
  routine, an anonymous method or the finalization part - itself, a field
  or an element of it, not what a `^` in the designator points at - it is
  used (`var GP: PChar; procedure T; begin Finalize(GP); end;` is H2244
  and no H2164; `Initialize(GI)`, `Finalize(GR.A)`, `Finalize(GA[0])`
  alike, while `Initialize(GQ^)`, `Finalize(PInteger(GE)^)` and
  `Finalize(GC.P^)` leave GQ, GE and GC unused; a cast with no `^` after
  it, `Initialize(PInteger(GA))`, is the variable itself), and named so in the initialization part or the main block it
  is not, like a local (dcc64 and dcc32 37.0, 2026-12-01). (d) A
  declaration - the initializer of a variable or a typed constant, a true
  constant's value, a declared type (`N = Length(A)`, `B: array[0..
  Length(A) - 1] of Byte` leave A unused) - is data, not code:
  `var A: Integer; P: PInteger = @A;`, `const Q: PInteger = @V;`, `(@V)`
  in an array constant and `(P: @W)` in a record constant leave A, V and W
  unused (dcc64 37.0, 2026-12-02). (e) The target of a `with` whose body reads no
  member through it: `with V do GX := 1`, `with V do ;` - a `with` over
  a variable computes nothing by itself, a variable of a class type
  included. Which target a bare name goes through is 5.7's lookup: the
  LAST target whose type has a member of that name, so in `with V, W do
  X := 1` over two records of one type V is not used, in `with V, W do
  F := 1` the target F is no member of is not, and a name no target has
  is Self's or an outer `with`'s (`with V do F := 1` in a method whose
  class declares F: V is not used); a `with` nested in the body comes
  first (`with V do with W do X := 1`). A member named where the compiler
  answers itself is no read: `SizeOf(X)`, `Low(X)`, `High(X)` of an
  ordinal member, a branch a constant condition removes, `Assert` under
  `{$C-}`; neither is a `class var` of the target's type. A field of a
  record and an element at constant indexes compute nothing either:
  `with V.R do GX := 1`, `with V[0] do`, `with V[K1] do`, `with V[0,
  1] do`, `with V[0].R do` leave V unused, and so does a later target
  named through an earlier one when nothing goes through it (`with V, R do
  GX := 1`, `with V do with R do GX := 1` - while `with V, R do X := 1`
  uses V). A target that computes - `with V[I] do`, `with P^ do`, a
  dynamic array's `V[0]`, a field or property reached through an
  instance - names its variable (no H2164), but with no member read
  through it nothing of it is evaluated: `I := 0; with V[I] do GX := 1`
  is H2077 for the store to I, and an unassigned `P` in `with P^ do GX
  := 1` is no W1036 (dcc64 and dcc32 37.0, 2026-11-30; 62 shapes). (f)
  Text in a branch `{$IFDEF}` drops. (g) A qualifier that needs no
  instance: a member that belongs to the type and not to the value -
  a class variable (`O.CV := 1`), a `static` class method (`O.SM`), a
  member constant (`O.K`), a class property over them (`O.CP := 1`) -
  reads nothing of the variable it is named through, so with only such
  uses O is H2164, a record's alike (`R.CV`, `R.SM`, `R.K`), and so
  through `with O do SM` and in `SizeOf(O.F)`. A NON-static class method
  takes the instance for its Self and reads the variable (`O.CM`, `with
  O do CM` - W1036 for an unassigned O, as for `O.M`, `O.F` and `@O.F`).
  The same reading decides W1036: 5.8.4. dcc64 37.0, 2026-12-21.
- **Routines written in assembler** (`procedure P; var V: Integer; asm ..
  end;`, 6.10) report nothing; a Pascal body with an `asm` statement
  reports the locals the statement does not name (dcc32).
- **Where and under what name.** The row stands at the variable's name;
  an inline variable's at the token that ends its body - the `end` of the
  routine or anonymous method, a program's final `end`, for a unit's
  initialization part the word `finalization` (or the final `end`), for
  the finalization part the final `end` - several rows on that one line,
  in declaration order. The second `%s` is the routine: its own
  name for a standalone or nested routine (`Inner`, never `Outer.Inner`);
  `TType.Method` with every enclosing type for a method (`TObj.TInner.IM`;
  an operator by its name, `TRec.Implicit`; a class constructor
  `TGen2<A,B>.Create`); a generic method with its parameters and no space
  (`TObj.CG<U,W>`) - and with the CONSTRAINTS its declaration in the type
  writes, in H2219's form (11.2.2): `TU.M1<T:class>`,
  `TU.M2<T:TBase;U:record>`, `TU.M5<T:System.Classes.TComponent>`, where
  the implementation heading says only `TU.M1<T>` - while a generic
  TYPE's parameters are names alone (`TG<T: class>` is `Unit1.TG<T>.GM`);
  the unit's name first when a TYPE of the path is generic
  (`Unit1.TGen<T>.GM`, `Unit1.TGen<T>.TInner.IG<Q>`,
  `Unit1.TG<T>.GN<U:record>`); an anonymous method `Routine.[N]`, N its
  ordinal among the anonymous methods of the same body, a nested one
  `Routine.[2][0]`, and where the method or its type is generic the unit
  first, each generic type by its arity and every type parameter of the
  path after the method's name: `Unit1.TGen`1.GM<T>.[0]`,
  `Unit1.TGen2`2.GM<A,B>.[0]`, `Unit1.TU.M1<T>.[0]`; the unit's or program's
  name for their own variables and for the initialization part or main
  block; the literal `Finalization` for a finalization part.
- **Settings.** Read once per routine, at the token after the final `end`
  of the OUTERMOST routine - a nested routine's and an anonymous method's
  rows answer to the state after the enclosing routine's `end`, not their
  own; for a unit's own variables and its
  initialization / finalization parts at the unit's closing `end` when it
  has such a part, else at the `.` after it; for a program's variables
  and main block at its closing `end`. A `{$HINTS OFF}`
  around the declaration alone changes nothing.
- **After an error.** dcc stops saying H2164 once the unit has an error:
  routines that end before the first error are reported, the
  routine holding it and every later one are not, nor the unit's own
  variables. A unit that failed also ends the program's
  compilation (`F2063`), so nothing is said of the program's routines.
  A warning raised to an error is such an error, and where it is a
  routine-end row itself its own routine is still reported - with one
  H2164 per line (1.3.6, "After an error the compiler says less").
- **Object files.** A unit variable an object file linked with `{$L}`
  names is used by that file; nothing in the source shows it (a unit
  whose tables are read only by its object files gets no row).
- ⚠️ **dcc32's limit.** The 32-bit compiler says H2164 of at most the
  first 31 variables its code generator numbers in a routine, and again
  from the 128th on - `var V1..V300: Integer` unused reports V1-V31 and
  V128-V300. The numbers go first to what is used and may live
  in a register - `Self` (two for a constructor, none for a `static`
  method), every parameter, a function's `Result` unless it is a record,
  each used local of a simple type (ordinal, pointer, class, floating
  point) whose address is not taken and that is not passed by reference -
  and then to the unused locals in declaration order, whatever their type;
  a used string, record, array, interface, variant does not take one.
  The code generator's own temporaries are
  numbered with the used ones: one for the bound of a `for` that is no
  literal (shared by every such loop of the routine), one for anonymous
  methods, one per `with` target that is no plain variable, one per
  default array property reached by `[ ]` whose getter is expanded
  inline (`L[I]` of a `TList<T>`), one per `Length` / `High` of a string
  or dynamic array and one more from the second on; a non-inline call, a
  `case`, a `try`, a string concatenation, an interface temporary take
  none. The list of temporaries is not complete: dcc32 can be silent about
  an unused variable the count above still places under 31. dcc64 has no
  such limit. The limit is the 32-bit compiler's own and no rule of the
  language: a variable past it is unused all the same - dcc32 says nothing
  that dcc64 lacks, and dcc64 says of the same source every row dcc32
  leaves out. The limit of the flow analysis (5.8.1) is of the same kind.
