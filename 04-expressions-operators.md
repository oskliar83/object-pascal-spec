# 04 - Expressions & Operators

The grammar of expressions and the precedence table are fixed in
[Appendix B](B-lexical-grammar.md) §B.7/§B.9; this chapter gives the **semantics**
of each operator group and the compiler-magic quasi-operators, whose
arguments have a syntax of their own.

## 4.1 Operator precedence (recap)

| | |
|---|---|
| **Introduced** | Pascal (pre-1995); `is not`/`not in` 13.0 |
| **Deprecated** | - |
| **Status** | ✅ Current |

Four precedence levels, all binary operators left-associative. Full table in
[§B.7](B-lexical-grammar.md#b7-operators--punctuation-tokens). Above all
four stand the selectors of a designator - `.`, `[ ]`, `( )` and the postfix
`^` - which bind before any prefix operator: `@P^` is `@(P^)`, `-P^` is
`-(P^)`, `not A[I]` is `not (A[I])`.

**Semantics & parsing notes**

- ⚠️ Restating the critical surprise: `not` (unary, level 1) and `and`/`or`
  (levels 2/3) bind **tighter than the relational operators** (level 4), so
  `a = b and c` parses as `a = (b and c)`. The AST follows the table; never
  special-case it - but for the ONE exception dcc makes: a type name on the
  right of `is` ends that operand, `O is TFoo and C` is `(O is TFoo) and C`
  (§4.9; dcc64 37.0, 2026-09-26).
- *AST:* `BinaryOp { op, left, right }`, `UnaryOp { op, operand }`.
- ⚠️ *Precedence governs GROUPING, not evaluation ORDER* - and for the actual
  arguments of a routine call, evaluation order is unspecified by the language.
  See ch.06 §6.2: for one call dcc32 evaluates the arguments right to left
  and dcc64 left to right.
- *The order of a binary operator's two operands is not specified either.*
  Both compilers evaluate them left to right as written where each operand
  is a call - `F('L') + F('R')`, `F('a') + F('b') * F('c')`, `F('a') -
  (F('b') + F('c'))` and `F('p') < F('q')` run L R, a b c, a b c, p q -
  which is an observation, not a guarantee. Only the short-circuit operators
  fix an order (4.3). dcc64 / dcc32 37.0, 2026-11-29.
- The inline `if` is a Factor whose `else` branch extends to the end of the
  enclosing expression; it stands outside the four levels (5.4.1).

### 4.1.1 Which operand pairs an operator takes, and the code a refused pair gets

| | |
|---|---|
| **Introduced** | Pascal (pre-1995) |
| **Deprecated** | - |
| **Status** | ✅ Current |

An operator whose operands it does not take is one of three errors: `E2015
Operator not applicable to this operand type`, `E2008 Incompatible types`,
or `E2010 Incompatible types: 'X' and 'Y'`. Which one depends on the CLASS
of each operand, not on the two types, and the rule below holds for every
pair of classes it names. The classes: integer, real, Boolean, character
(a Char, an AnsiChar, a one-character literal), long string (any string
type but ShortString, a literal of two characters or more), enumeration,
set, set constructor `[...]`, pointer (typed or untyped), character pointer
(`PChar`, `PAnsiChar`), `nil`, object (a class instance), class reference,
interface, dynamic array, static array, procedure (a parameterless
procedure or method, or a value of such a procedural type). *Text* is a
character, a long string or a character pointer.

The binary operators, in this order:

1. **A long string beside an operand that is not text** is `E2010`, naming
   the string's type first whatever the order, under every operator,
   `in` included: `S + O`, `O = S` and `St * S` are `E2010 Incompatible
   types: 'string' and 'TObject'` (`... and 'TS'`). A `[...]` is named
   `'Set'`, `nil` `'Pointer'`, a procedure `'procedure, untyped pointer or
   untyped parameter'`. A record beside a long string is the same E2010
   (`S + R`: `'string' and 'TRec'`) unless the record declares the operator
   or an `Implicit` (4.12); under `in` it is E2015.
2. **Else an object on either side** is `E2015` (`O + 1`, `O < O2`, `O and
   B`), but under `=` / `<>` beside `nil` it compiles, and beside another
   object or a pointer the answer is the two types' (4.5).
3. **Else a pointer, a character pointer or `nil`** (pointer arithmetic
   itself is 4.8):
   - under `+`: `nil` with an integer is `E2015`; a character pointer with
     a character compiles (`PC + 'a'`); with any other operand that is not
     a pointer or an integer `E2008` (`P + True`, `nil + E`);
   - under `-`: `E2015` with anything but a pointer, or an integer from a
     pointer (`nil - 1`, `P - D`);
   - compared: with an integer `E2015` (`P = 0`, `nil < I`); a character
     pointer with a character compiles; ordered against a class reference,
     an interface or a dynamic array `E2008`, equal to one the two types'
     answer (`nil` compiles); with anything else `E2008` (`P = 1.5`, `nil =
     E`);
   - under every other operator `E2015` (`P * 2`, `nil and B`);
   - two of them (`nil` beside `nil`, a pointer or a character pointer):
     under `+` always `E2015` (`nil + nil`, `nil + PC`, `P + Q`); under
     `-` and the four orderings `E2015` unless one of the two is a
     character pointer (`nil - P`, `nil < PI`, `P < Q` are E2015; `nil -
     PC` and `nil < PC` compile, as do two character pointers - 4.8);
     `=` and `<>` compile. dcc64 37.0, 2026-12-15.
4. **Else the pair the operator takes compiles, and any other** is
   `E2008` under `+` and the six comparisons, `E2015` under the rest. The
   pairs taken: `+ - * /` two numbers (and `+` two texts, two sets, two
   dynamic arrays); `div mod shl shr` two integers; `and or xor` two
   integers or two Booleans; the comparisons two numbers, two Booleans, two
   characters, two texts, and two values of one type. So `E + 1` and `E =
   1` are E2008, `E div 1` and `St and 1` E2015, `B = I` and `Ch = 1.5`
   E2008. Within one class: two static arrays compared are `E2015` (a row
   of a static array of arrays too: `A[0] = A[1]`, `A[0] = AB[1]` for
   `array[0..1, 0..2]` and `array[0..1] of array[0..2]`), two
   dynamic arrays ordered (`<` `>` `<=` `>=`) `E2015`; a dynamic array
   beside a static one (not of characters) is E2008 under all six
   comparisons (`D = SA`, `SB <> DB`, `SA >= D`, a two-dimensional one
   too; dcc64 37.0, 2026-12-17); two class
   references or two interfaces ordered `E2008`; a set ordered against a
   set or a `[...]` with `<` / `>` is `E2008` (4.6).
   A **file** (typed, untyped, `Text`) takes no pair, two files of one
   type none either: `FI = FI2`, `FT = FT`, `FI + 1`, `nil = FI` are E2008,
   `FI - FI2`, `FI and B`, `not FI`, `-FT`, `FI in St` and `I in FI` E2015;
   beside a long string it is rule 1's `E2010 'string' and 'Text'`.
   dcc64 37.0, 2026-12-15.
5. **`in`** with no set (or `[...]`) on the right is `E2015` whatever the
   left (`I in I`, `S in S`). With a set on the right, a left operand that
   is no ordinal (a real, a pointer, an object, an array, ...) is `E2015`;
   an ordinal of the wrong base is `E2010` naming the element and the base
   (4.6). Against a `[...]` each element (a range's low bound) must be of
   the left operand's kind - an integer, a character, a Boolean, the same
   enumeration: the first that is not is `E2010` at it, naming the left
   operand's type, then the element's, a character as `'AnsiChar'` (`N in
   ['a', 'b']` is `'Integer' and 'AnsiChar'`, `N in [C]` for a Char C too),
   an integer constant as `'Integer'` (`C in [1]`), a one-character literal
   on the left as `'Char'` (`'a' in [1]`); `E in [e1, f1]` names the two
   enumerations. dcc64 37.0, 2026-12-11.

The unary operators: `-` and `+` take a number, `not` an integer or a
Boolean; any other operand is `E2015` (`-E`, `not P`, `+St`, `not O`).

The pairs this rule does not decide, each its own:

- a **ShortString** beside a number or a Boolean is the E2008 / E2015 of
  rule 4, not a long string's E2010 (`SS + I` E2008, `I div SS` E2015,
  `SS = E` E2008); beside a number or Boolean CONSTANT it is `E2008` under
  every operator (`SS div 1`, `True * SS`);
- a **procedure compared** with `nil` or a number is `E2008` wherever the
  value goes (`Q = nil`, `Q <> 1`, a `procedure of object` M in `M =
  nil`); compared with another procedure (a procedural value, a declared
  parameterless procedure) it takes its code from where the value goes:
  `Z := Q = Q2` and `if Q = P then` are E2015, `var Z := Q = Q2` E2008,
  the same under `<>` and the orderings; under `in` E2015 in `var Z :=`,
  `E2010 'procedure, untyped pointer or untyped parameter' and 'Byte'` in
  `Z :=`. A procedure or a procedural value that takes parameters is read
  as a call missing them (`A.OnClick = nil` is `E2035 Not enough actual
  parameters`);
- a **function value** with no parameters is called (6.6.1), and its
  RESULT is the operand: `F = nil` for `F: function: Integer` is the integer-beside-
  `nil` E2015 of rule 3, `FS = nil` for a string function rule 1's `E2010
  'string' and 'Pointer'`, in every context. dcc64 37.0, 2026-12-15. A
  `function: Integer of object` and a `reference to function: Integer` are
  called alike: `F = nil`, `nil = F`, `F <> nil` are E2015, `F = 1` and `F +
  1` compile; one returning a Pointer or a class compares with `nil`. dcc32
  37.0, 2026-12-17;
- a **record written in place** (`R: record X: Integer end`) declares no
  operator: every operator over it is `E2015`, `nil = R`, `R = R2`, `R =
  1`, `R + 1`, `not R`, `R in [1]` and `Inc(R)` alike; beside a long
  string it is rule 1's E2010 (`S + R`: `'string' and ':1'`). dcc64 37.0,
  2026-12-16;
- a **`reference to`** value is a procedure of the bullets above, no
  interface, in a comparison: of a `reference to procedure`, `R1 = nil`,
  `R1 <> nil`, `R1 = P` of a pointer and `R1 = II` of an interface are
  `E2008`, `R1 = R2`, `R1 < R2` and `R1 = O` of an object `E2015`, `R1 +
  1` `E2008` - where two interfaces and an interface with `nil` compare
  (`II = I2`, `II = nil`; `II = P` is `E2010 'IInterface' and
  'Pointer'`, `II < I2` E2008). dcc64 37.0, 2026-12-20. A **Variant** has
  its own table (4.2.1);
- two **enumerations of different types** are `E2010 Incompatible types:
  'T1' and 'T2'` under all six comparisons, not rule 4's E2008 (a `type
  T3 = type T1` copy and a subrange of T1 compare with T1); two **objects**
  of unrelated classes, or two **interfaces** neither of which descends
  from the other, are `E2010` naming the two types under `=` and `<>`
  (`O = L` for a TObject descendant pair in no line:
  `'System.Classes.TList' and 'System.Classes.TComponent'` - a type of
  another unit is printed with its unit, 2.6.4). The row is at the
  operator. dcc64 37.0, 2026-12-16; the names 2026-12-20.

Evidence: a matrix of 52 operands (two or more of every class, a literal
and a constant of each scalar one) under the 18 binary operators and the 3
unary ones, in `var Z := L op R`, `ZB := L op R` (Boolean) and `ZI := L op
R` (Integer), one program per left operand and operator (dcc stops at 100
errors). 42,045 cells agree with the rule above, none disagree; the cells
it leaves open are the list just given and the two-type answers of 4.5 and
4.6. dcc64 37.0, 2026-12-02.

### 4.1.2 Which operand a selector takes

| | |
|---|---|
| **Introduced** | Pascal (pre-1995) |
| **Deprecated** | - |
| **Status** | ✅ Current |

A postfix selector over a value of a type it does not select from is an
error of its own, by the selector:

- **`X^`** takes a pointer of any kind (untyped `Pointer`, a typed one, a
  character pointer). Over any other value it is `E2017 Pointer type
  required`: an integer, a real, a Boolean, a character, a string of any
  kind, an enumeration, a set, an object, a class reference, an interface,
  a dynamic or static array, a record, a procedure or method value, a
  `reference to` value, a Variant (`I^`, `S^`, `O^`, `X^` over an
  interface, `P^^` over a `PInteger`). A procedure variable is not called
  by `^` - it has no value to call for - so `Q^` of a `Q: procedure` is
  E2017 too, whether its type is named or written in place (`var Q:
  procedure;`; dcc64 37.0, 2026-12-15).
- **`X[I]`** takes a string of any kind, a character pointer, an array,
  and a pointer to a static array (10.1.1); with `{$POINTERMATH ON}`, or
  a pointer type declared under it, any typed pointer (10.1.4). Over an
  integer, a real, a Boolean, a character, an enumeration, a set, the
  untyped `Pointer`, a typed pointer without pointer math, or a procedure,
  method or `reference to` value it is `E2016 Array type required`. Over a
  class, a class reference, an interface or a record it is the default
  property's (`E2149 Class does not have a default property` where there is
  none, 13.1.4). `X[I, J]` is `X[I][J]`: over a string or a character
  pointer the second index is a character's, `E2016` (`S[1, 2]`); past an
  array's dimensions (its element arrays' counted too) the next index is
  its element's (`A[0, 0]` over an `array of Integer` is E2016, `C[1, 1, 1,
  1]` over a three-dimensional one). `nil[0]` is E2016 as well. dcc64 37.0,
  2026-12-15.
- **`X.Name`** takes a record, an `object`, a class, an interface, a class
  reference, a Variant, and a pointer to a record, an `object`, a class, an
  interface or a class reference (10.1.1: `P._Release` over a
  `PInterface`, `P.ClassName` over a `^TClass`). Over any other value it
  is the member of the ACTIVE HELPER for that type (15.3), and where none
  is active `E2018 Record, object or class type required`: an integer, a
  real, a Boolean, a character, a
  string of any kind (`S.Length` without `System.SysUtils`; `M.Length` on
  `M: type string` even with it, 15.3), an enumeration, a set, a pointer to
  anything else (a `PVariant`, a pointer to a pointer), an array, a
  procedure value (`I.Method`, `'abc'.Length`).
  With a helper active and no such member it is `E2003`.
  The qualifier is judged at the dot, before the name: a number after the
  dot over such a value (`#65.5` is `#65`, `.`, `5`; `I.5` with `I:
  Integer`) is the `E2018` alone, the syntax error at the number one
  column on not printed (C.5; dcc64 37.0, 2026-12-18).

A function value is called before its selector applies (6.6.1; `FN.X` is
the result's member, `E2003` with `System.SysUtils` for a function of an
integer type). Evidence: 31 operands of every class as parameters of a
routine, under `X^`, `X[1]`, `X[1, 1]`, `X.F`, `X.Foo` and `X.Length`, with
and without `System.SysUtils` and `{$POINTERMATH ON}`. dcc64 37.0,
2026-12-02.

**`nil^`** is accepted: an untyped variable, passed to an untyped `var` or
`const` parameter (`W(nil^)`) or cast (`Word(nil^)`). It is not `E2017`.

**Which helpers a selector sees.** The helpers active for `X.Name` are the
ones in scope where the selector stands (15.3) - and, when `X` is a FIELD
(however its record or object is reached) or a GLOBAL VARIABLE NAMED
WITHOUT A UNIT QUALIFIER, in parentheses or cast to its own type too, also
the ones in scope in the interface of the unit that declares that field or
variable. With a unit `A` that uses a unit `B` holding a helper for
`Integer` and declares `TR = record F: Integer; end`, `X: Integer`,
`R: TR` and `Arr: array[0..1] of TR`, a unit `M` that uses only `A`
compiles `X.Hex`, `(X).Hex`, `Integer(X).Hex`, `R.F.Hex`, `LR.F.Hex` (a
local `LR: TR`), `with R do F.Hex`, `Arr[0].F.Hex`, `A.R.F.Hex`,
`Integer(R.F).Hex` and the field of a function result. It is `E2018` for a
unit-qualified global (`A.X.Hex`, `Integer(A.X).Hex`), a cast to another
type (`Byte(X).Hex`), an expression (`(X + 1).Hex`), an array element
(`Arr[0].Hex`), a dereference (`PX^.Hex`), a typed or untyped constant, a
property, a function result, and a parameter or a local variable of `M`
(`Integer(LI).Hex`). The reach is the declaring unit's interface alone: a
helper `A` sees only through its implementation `uses`, or through a third
unit, does not apply (helpers are not transitive through `uses`).
Evidence: three-unit programs over each of these shapes, dcc64 37.0,
2026-12-02.

**Inside an `asm` block** a selector is BASM's (`Address.vmtSelfPtr` is a
field offset of an operand, 6.10): none of the rules above judges it.

**After a refused `X.Name`.** dcc's recovery from `E2018` depends on where
the selector stands. At the top of an assignment (`I := D.F;`, `D.F := 1;`)
the next statement is checked as usual. As a call argument (`U(D.F)`,
`U([D.F])`, `F(D.F + 1)`) nothing more of that routine body is reported;
the next routine is. In a condition (`if D.F = 1 then`) dcc loses the
statement structure and reports rows a correct parse would not. Only the
first refused selector of a statement is therefore a rule; what follows it
in the same body is dcc's recovery. Evidence: the same selector before an
`I^` in each of those positions, dcc64 37.0, 2026-12-02.

**A reserved word where an operand is due.** `E2029 Expression expected but
'ARRAY' found` is given at the word, and dcc reads on after it: an `array`
followed by `[` reads the bracket as an operand, so `I := array[1..2];` is
that E2029 and then `E2010 Incompatible types: 'Integer' and 'Set'` for the
set constructor `[1..2]`, and a type argument `TG<array[1..2] of Char>` in
an expression has its next error at the `of`, not at the bracket (dcc64
37.0, 2026-12-17).

---

## 4.2 Arithmetic operators

| | |
|---|---|
| **Introduced** | Pascal (pre-1995) |
| **Deprecated** | - |
| **Status** | ✅ Current |

`+ - *` (numeric), `/` (real division, never an integer result), `div`
(integer division), `mod` (integer remainder), unary `+`/`-`.

**Example**

```pascal
Q := A div B;   R := A mod B;   F := A / B;   // F is floating-point
```

**Semantics & parsing notes**

- ⚠️ `/` on two integers **still produces a real** result: Extended, or on
  dcc64 Currency or Comp beside an operand of those types (4.2.1's
  Currency table). `div`/`mod` require integer operands: `D div 2` and
  `I mod D` are `E2015 Operator not applicable to this operand type`.
- ⚠️ *Which code a scalar mismatch gets depends on the pair, not the
  operator alone* - the rule is 4.1.1's (dcc64 37.0, 2026-10-30): a
  `string` beside a number or a Boolean is its rule 1 (`'ab' + 1`, `I xor
  S`, `D * S`: `E2010 Incompatible types: 'string' and 'Integer'`), any
  other mismatched pair its rule 4 (`I + True` E2008, `I - True` E2015).
  A one-character literal is a Char there, under every operator: `'a' +
  1`, `'a' + True`, `'a' + 1.5` and `1 = 'a'` are E2008, `1 - 'a'` and
  `'a' * 2` E2015, while `'ab' + 1` is the string's E2010. With a `PChar`
  the literal is no mismatch: `PC + 'a'` and `'a' + PC` are strings (`PC
  := PC + 'a'` is `E2010 Incompatible types: 'PWideChar' and 'string'`).
  dcc64 37.0, 2026-12-02.
- ⚠️ *`div` truncates toward zero and `mod` takes the DIVIDEND's sign*, at run
  time and when folded alike: `-7 div 2` is -3, `-7 mod 2` -1, `7 mod -2` 1
  (`A = (A div B) * B + A mod B`). A constant divisor of zero is `E2098
  Division by zero` (`const K = 1 div 0`). dcc64 37.0, 2026-10-30. Only
  an integer zero is: an enumeration value of ordinal 0 is no divisor of
  zero (`V div e0` with a Variant `V` compiles; 4.1.1, 2026-12-02). Nor is
  a zero beside a Variant dividend: `V div 0` and `V mod 0` compile, the
  Variant's operator divides at run time (dcc64 37.0, 2026-12-02).
- `+` is overloaded across numeric, string, set, and dynamic-array operands
  (resolved by operand type). For records, `+` may be user-overloaded (ch.09).
- Result types: 4.2.1.

### 4.2.1 Result type of an operator expression

| | |
|---|---|
| **Introduced** | Pascal (pre-1995); inference through `var X :=` 10.3 |
| **Deprecated** | - |
| **Status** | ✅ Current |

The type an operator expression has - what `var X := A op B` infers (3.1.3)
and what a member access on `(A op B)` is looked up on. Integer operators
are derived in six steps; the other operand classes follow, and the table
that closes the section gives one row per case.

One integer expression is asked three different questions, and the answers
may differ:

- the type the operation COMPUTES in - what decides overflow (`E2099` when
  folded) and the widening warnings W1024 / W1073 (step 3);
- the type of the RESULT - what `var X :=` infers; it carries a value range
  as well, which is what an overload reads (6.3.6) (step 4);
- how the expression ADAPTS as an operand of the next operator - a constant
  read by its value takes the other operand's type, a typed one does not
  (step 2).

**Semantics & parsing notes**

- ⚠️ *Integer operators, step 1: what is read of an operand.* Three facts,
  and nothing else of its type:
  - its HOST (2.2.5), the builtin type it is stored and computed as. A
    subrange inside Integer's range computes as an Integer (`Su + Su`
    Integer for a `0..9`); one past Integer's range computes in its base -
    Cardinal for a non-negative range, else Int64 (`0..3000000000` Cardinal;
    `-1..3000000000`, `0..5000000000` Int64). A distinct integer type
    computes in its base (2.5.1) and loses its name: `MI64 + MI64` and `MI64
    + 1` (`TMyI64 = type Int64`) Int64, `MC + MC` (`type Cardinal`)
    Cardinal, `MC + I` Int64, `MW + MW` Integer, `MI and MI`, `MI shl 2`,
    `-MI` Integer. A weak alias is its target (2.5.1): `B + 1` with `B:
    TBig`, `TBig = Int64` is `Int64`, as are `Abs(B)`, `Succ(B)` and
    `Sqr(B)` (4.11.4); `Swap` of a `TW = Word` is `Word`. `NativeInt` /
    `NativeUInt` are the target's 32- or 64-bit type;
  - whether it CAN BE NEGATIVE: a signed host whose range reaches below 0.
    A subrange with no negative value cannot (a `0..9`, a
    `0..2147483647`), and an operator's value is read by its result range
    (step 4): `B + B2`, `B * 2`, `W shr 1` cannot, `B - B2`, `I shr 1`, `I
    and $FF`, `Length(S)`, `Abs(I)` can;
  - whether it is a CONSTANT READ BY ITS VALUE (3.2.1) - a literal, a true
    constant naming one, an operator expression over such constants - or a
    TYPED one: a typecast or a typed intrinsic (`High(T)` is a T, `Length`
    an Integer). A typed constant mixes by its type whatever its value, as
    a variable does.
- ⚠️ *Step 2: a constant read by its value adapts to the other operand.* It
  takes the other operand's host when that holds its value, and then mixes
  with nothing: `C + 1`, `1 - C`, `C * 2`, `C div 2`, `C and $FF`, `C or
  1`, `C + K` (`const K = 5`) over a Cardinal are Cardinal, `B and $FF` and
  `B and K` over a Byte Byte, `C + 5` and `U64 + 3000000000` are silent.
  One that does not fit keeps the type of its value (the ladder of 3.2.1)
  and mixes as a variable of it: `C + (-1)` (a ShortInt that is negative:
  W1024), `C + KN` (`KN = -1`) and `C + 5000000000` are Int64, `I +
  3000000000` meets a Cardinal (W1024), `Sh or 128` a Byte (W1024). A value
  that needs 64 bits never adapts: `U64 + 4294967296`, `U64 +
  9223372036854775807` and `U64 + K5G` are a signed 64-bit operand beside a
  UInt64 (W1073), where `U64 + 4294967295` is silent. dcc64 / dcc32 37.0,
  2026-11-28.
  - *A typed constant does not adapt:* `C + Integer(5)`, `C + ShortInt(5)`,
    `C + High(Integer)`, `C + High(ShortInt)`, `C + Length('abc')`, `C +
    Ord(eB)`, `C + Abs(-5)` and `C + Low(Integer)` are Int64 with W1024, `C
    + Trunc(1.5)` Int64, `U64 + Int64(5)` W1073, while `C + Byte(5)`, `C +
    High(Byte)` and `C + Ord('A')` are Cardinal as an unsigned operand is.
    dcc64 37.0, 2026-11-02.
  - *A folded expression adapts by its VALUE,* as step 6 and 4.4 compute
    it, and so does a true constant naming one - an operator over a typed
    constant too: `C + (N + 1)` is Cardinal, and with `KB = 5`, `K2 = KB +
    300`, `K3 = KB - 300`, `KI = Integer(5)`, `C + (KB + 300)`, `C + K2`,
    `C + (KB shl 2)`, `C + (-8 shr 1)` (2147483644), `C + (KI * 2)`, `C +
    (High(Integer) - 1)`, `C + (High(Word) * 2)`, `C + (Byte(200) shl 1)`,
    `C + (not KC)` (`KC = 4294967295`: 0) are Cardinal, while `C + (KB -
    300)`, `C + K3`, `C + (not KB)` (-6), `C + (1 shl 31)` (-2147483648),
    `C + (2147483647 shl 1)` (-2), `C + (Low(Integer) + 1)` are Int64 with
    W1024. Only an expression whose computing type is 32 bits or narrower
    adapts - a typed operand inside included (`I + (Cardinal(5) * 2)`
    Integer, `B and (Cardinal(5) * 2)` and `B and (Integer(5) * 2)` Byte); a
    64-bit one keeps its type whatever its value: `I * (Int64(5) * 2)`, `C +
    (Int64(5) * 2)`, `B and (Int64(5) * 2)`, `I + (5000000000 -
    4999999990)` and `Part * TicksPerSecond` (`TicksPerSecond = 1000 *
    Int64(10000)`) are Int64, `I + (UInt64(5) * 2)` UInt64 (W1073). Beside
    a VARIABLE a constant named after a cast keeps the cast's type (`C +
    KI` is Int64). dcc64 37.0, 2026-11-05.
  - *A folded intrinsic call mixes by a row of its own,* not by the type
    it infers (4.11.4, "One constant call, three readings"). Beside a
    Cardinal `C`:
    - `Hi`, `Lo`, `Swap`, `Succ`, `Pred` of a constant adapt as a literal
      of its value does, a typecast argument too: `C + Hi(5)`, `C +
      Lo(-5)` (251), `C + Swap(ShortInt(5))`, `C + Swap(Integer(5))`, `C +
      Succ(4)`, `C + Succ(Integer(5))`, `C + Pred(Byte(5))`, `C +
      Lo(Length(KS))` are Cardinal - of a folded operator too: `C +
      Hi(K2)`, `C + Lo(KB - 300)` (217), `C + Swap(K3)` (55806), `C +
      Succ(KB + 300)`, `C + Succ(High(ShortInt))` (128) Cardinal, `C +
      Succ(KB - 300)`, `C + Pred(-KB)` Int64 (dcc64 37.0, 2026-11-05);
    - `SizeOf` adapts (`C + SizeOf(Integer)`, `C + SizeOf(I)` Cardinal),
      and so does `Sqr` of a constant (`C + Sqr(3)` Cardinal; dcc64 37.0,
      2026-11-13);
    - `High` / `Low` of an integer type is that type: `C + High(Byte)`, `C
      + High(Word)`, `C + Low(Byte)` Cardinal, `C + High(ShortInt)`, `C +
      Low(Integer)` Int64; `Length` and `Abs` keep their type (Integer);
    - `Ord` of a constant is Ord's row for the argument read as a VALUE
      (4.11.4's table, not its constant line): `Ord('A')`, `Ord(High(Ch))`,
      `Ord(Word(5))`, `Ord(KW)` (`KW = Word(7)`) Word, `Ord(Byte(5))` and
      `Ord(b200)` of a `(b0 = 0, b200 = 200)` Byte - Cardinal; `Ord(eB)` of
      a four-value enumeration, `Ord(Succ(eA))`, `Ord(High(TE))`,
      `Ord(True)` ShortInt, `Ord(Integer(5))` Integer - Int64 with W1024;
      `C + Ord(Low(Byte))` is Cardinal. An integer constant the argument is
      by value - a literal, a true constant, an operator over constants -
      is a ShortInt when the value is in -128..127 and otherwise adapts as
      a literal of its value: `C + Ord(5)`, `C + Ord(-5)`, `C + Ord(KB +
      0)`, `C + Ord(-300)` Int64, `B and Ord(5)` SmallInt (ShortInt with
      Byte), while `C + Ord(200)`, `C + Ord(300)`, `C + Ord(70000)`, `C +
      Ord(KB + 300)`, `C + Ord(High(Integer) - 1)` are Cardinal, `I +
      Ord(70000)` Integer, `W and Ord(300)` Word and `B and Ord(300)` the
      anonymous subrange `B and 300` is (dcc64 37.0, 2026-11-05).

    dcc64 37.0, 2026-11-03.
  - *A constant under a `-` written at the very LEFT of an operator, with
    no parentheses, does not adapt:* it is a typed operand - a signed one
    of the type of its value, whatever the value's sign, and an Int64 when
    the `-` is over a Cardinal or a 64-bit operand (step 3: `-C` is Int64).
    So `-1 + C`, `-0 + C`, `- -1 + C`, `-K5 * C` and `-Integer(5) + C` are
    W1024 where `0 + C` and `1 + C` are silent, `-2147483648 + C`,
    `-Cardinal(5) + C` and `-3000000000 + C` are silent (Int64 with
    Cardinal) where `C + (-2147483648)` is W1024, `-1 + U64` and
    `-2147483648 + U64` are W1073, and `-9223372036854775808 + Sh` is
    W1073 too - the literal is a UInt64 before its sign. Under `or` /
    `xor` a value narrower than Integer follows the comparison's reading
    (4.5): W1024 unless the other operand's host is Integer (`-1 or Sh`,
    `-1 or B`, `-129 or Sm`; not `-1 or I`). In parentheses, or as the
    value of a folded operator (`-1 * 2 + C`), it is read by its value
    again. A constant under `not` or `+` at the left that is read by its
    value mixes with nothing (`not 0 + C`, `not 5 + C`, `+1 + C` are silent,
    `C + (not 0)` W1024); one under a unary `+` elsewhere is an Integer of
    its one value (`C + (+200)` silent, `C + (+-1)` W1024). dcc64 / dcc32
    37.0, 2026-11-30.
  - *Two constants mix as two operands do,* each adapting to the other's
    type when it holds the value: `-1 + 4294967295`, `KN + KG` (`KG =
    3000000000`) and `-1 + Cardinal(5)` are W1024, `128 or -1` and `-1 xor
    High(Byte)` W1024 by the comparison's rule, `-1 + UInt64(5)` and
    `Int64(5) + UInt64(5)` W1073, `5 + 4294967295` and `Byte(5) + (-1)`
    nothing. dcc64 / dcc32 37.0, 2026-11-30.
- ⚠️ *Step 3: the type the operation computes in,* by operator family, over
  the operands as steps 1 and 2 leave them. Signedness, not width, decides
  a 32-bit mix; the result is never simply the wider operand's type.
  - `+ - * div mod`:
    1. a 64-bit operand present: UInt64 whenever an unsigned operand is
       64-bit, else Int64 (`I + I64` Int64, `U64 + I`, `I64 + U64`, `U64 +
       I64` UInt64; `XN3G + B` of a `-1..3000000000` and `X5G + B` of a
       `0..5000000000` Int64; `NI + I` is Integer on dcc32 and Int64 on
       dcc64);
    2. else a 4-byte unsigned host present: Cardinal when the other
       operand cannot be negative (`C + C`, `C - C`, `C + B`, `C + W`, `Su
       + C`, `C - Su`, `X300 * C`, `C div X300`, `X3G + B`, `X3G - B`, `X3G
       * 2`, `Su + X3G` of a `0..3000000000`), Int64 when it can - a signed
       operand of ANY width (`I + C`, `C + Sh`, `C + SI`, `XN5 + C` of a
       `-5..5`, `X3G + I`);
    3. else Integer, the narrow operands included (`B + B`, `Sh + Sh`, `B
       + Sh`, `W + I`, `I div B`; `Byte(200) + Byte(200)` is 400).
  - unary `-`: `-W`, `-Sh`, `-B` Integer, `-C` and `-X3G` Int64, `-U64`
    UInt64;
  - `not`: the operand's own type, the one operator that keeps it - `not
    B` is a Byte, `not I64` an Int64, `not MI` keeps the distinct `TMyI`;
  - `shl`, `shr`: the LEFT operand's type, at least Integer, whatever the
    count - `C shl 2` and `C shl I` Cardinal, `I shl I64` Integer, `B shl
    I64` Integer, `I64 shl 2` Int64, `X3G shl 1` Cardinal;
  - `and`, `or`, `xor` cover rather than widen: two narrow operands give
    the narrowest of ShortInt, Byte, SmallInt, Word, Integer holding both
    (`B and B` Byte, `B and W` Word, `Sh and B` SmallInt, `W or Sh`
    Integer, `B and -1` SmallInt, `Sh and 200` SmallInt); beside a 32-bit
    operand the result is Cardinal when an unsigned 32-bit operand is
    there and Integer otherwise (`C and I`, `C and Sh`, `C and -1`, `I and
    $FFFFFFFF`, `X3G and Su` Cardinal; `B and I` Integer) - but `or` /
    `xor` of a Cardinal with an operand that can be negative meet in Int64
    (`C or Sh`, `Sh or C`, `C xor I`, `C or I`, `C or -1`, `C or XN5` of a
    `-5..5`, `X3G or XN5`; `C or B`, `C or Su` of a `0..9` stay Cardinal;
    dcc64 37.0, 2026-11-13); beside a 64-bit one UInt64 or Int64 as under
    `+` (`I64 and C` Int64, `U64 and Sh` UInt64). A SUBRANGE operand covers
    by its own RANGE, in either order, and so does a constant by its
    value: the cover of two operands of 4 bytes or less is the first of
    ShortInt, Byte, SmallInt, Word, Integer, Cardinal that holds both
    ranges - `Su and Su2` and `Su or 5` are ShortInt, `Su and B` Byte (a
    ShortInt host with a Byte, which two builtins make a SmallInt), `W and
    Su` and `S510 and W` Word, `X3 and B` of a `0..300` and `XN and B` of a
    `-5..300` SmallInt, `R32k1 and Sh` of a `0..32768` and `S510 and I`
    Integer, `XG and B` of a `0..3000000000` Cardinal, and `X128 and
    X200`, `X200 and X128`, `X200 or X128`, `5 and X128`, `X128 and 5`,
    `X128 xor 5` (`0..128`, `0..200`) are all Byte; `Sh and 200` and `B
    and 300` are SmallInt, `W and -1` Integer, `Sh and KTB` of `KTB =
    Byte(5)` SmallInt (a typed constant by its type). Where no type of 32
    bits holds both, `and` is Cardinal (`C and Sh`, `XG and Sh`). 1,024
    pairs of types and 352 of a type with a constant under each of the
    three operators, dcc64 / dcc32 37.0, 2026-11-30.
- ⚠️ *Step 4: the result is the computing type with a value range.* The
  range shows where the result is read - in overload resolution (6.3.6), as
  an operand that can or cannot be negative (step 1), in a comparison
  (4.5):
  - over operands inside Integer's range, `+ * div mod` of operands that
    cannot be negative, and `shl` / `shr` of a left operand that cannot be
    negative whatever the count, are `0..High(Integer)`; a `-` or a signed
    operand gives all of Integer (`W - W`, `-B`, `Sh + Sh`, `Sh shl 2`);
    `and` / `or` / `xor` the hull of their operands' ranges, a hull inside
    `0..127` a ShortInt (6.3.6: `B and 300` takes F(SmallInt) over F(Word),
    `Su and Su2` of two `0..9` F(ShortInt) over F(Byte)). So `B + B` takes
    F(Cardinal) over F(Int64), and `C + (B + B2)`, `C + (B shl I)`, `C + (1
    shl I)`, `C + (Su * 2)`, `C xor (W div 3)`, `D or (PB^ shl 8)` are
    Cardinal while `C + (B - B2)`, `C + (Sh shl 2)`, `C + (I shr 1)`, `C or
    (I shl 2)`, `C or (B * I)` are Int64. A subrange operand still ranks by
    its own range as an overload argument (6.3.6). dcc64 37.0, 2026-11-13;
  - an *anonymous subrange* is such a result: an unnamed type of
    Integer's storage with a narrower known range. E2010 names it
    `Integer`; a variable inferred from it is 4 bytes and keeps the range
    (after `var X := B + B`, `F(X)` takes F(Cardinal) over F(Int64) as `F(B
    + B)` does), and it is not Integer itself - as the argument of a `var
    X: Integer` parameter it is `E2033 Types of actual and formal var
    parameters must be identical: Integer and signed 32-bit integer` (`var
    X := B + B`, `var X := B shl 2`). A result whose range is all of
    Integer is Integer itself and is accepted there: `Sh + Sh`, `W - W`,
    `-B`, `I + B`, `I div B`, `I shl 2`, `Sh shl 2`. dcc64 37.0,
    2026-11-29;
  - one cover of `and` / `or` / `xor` has no named type: where it is
    16-bit signed only for a subrange or constant that is not negative and
    passes 255 - `S510 and S510` and `S510 or S510` of a `0..510`, `X300
    and B` and `X300 xor B` of a `0..300`, `B and 300`, `B and $1FF` - the
    result is an anonymous 16-bit subrange: `var X :=` gives a 2-byte
    variable that is not SmallInt (as a `var X: SmallInt` argument `E2033
    ... SmallInt and signed 16-bit integer`) and E2010 names it `Integer`.
    dcc64 / dcc32 37.0, 2026-11-29;
  - overload resolution reads these types: `PB(B1 + B2)` takes `PB(X:
    Integer)` beside `PB(X: Byte)`, `PC(C + I)` takes `PC(X: Int64)` beside
    the Cardinal and Integer overloads (dcc64 37.0, 2026-10-12).
- ⚠️ *Step 5: what the mix reports - `W1024` and `W1073`* follow from steps
  1 - 3 (dcc64 / dcc32 37.0, 2026-11-28):
  - `+ - * div mod`: `W1024 Combining signed and unsigned types - widened
    both operands` where case 2 of step 3 widens to Int64 - a 4-byte
    unsigned host meets an operand of 4 bytes or less that can be negative
    (`C + I`, `C + Sh`, `XG * SN` of a `0..3000000000` and a `-5..5`; not
    `B + Sh`, `W + I` - they compute in Integer - and not `C + RMI` of a
    `0..2147483647`); `W1073 Combining signed type and unsigned 64-bit type
    - treated as an unsigned type` when a UInt64 meets an operand that can
    be negative or whose host is Int64 (`U64 + I`, `U64 + I64`, `U64 + X5G`
    of a `0..5000000000`; not `U64 + C`, `U64 + Su`). `NativeUInt` is the
    UInt64 of the 64-bit compiler and the Cardinal of the 32-bit one: `NU +
    I` and `NativeUInt(P) + I * 8` are W1073 for the first and W1024 for
    the second. An operand that is itself an operator mixes by the type it
    computes in (steps 1 - 3), and a constant beside an unsigned operand
    takes that operand's host however the constant is written: `C * 8`,
    `C * SizeOf(TRec)` and `W * K + SizeOf(TRec)` cannot be negative, so
    `U64 + C * SizeOf(TRec)`, `NativeUInt(@R^.F) + C * SizeOf(TRec)` and
    `KU64 + (W + SizeOf(TRec))` are silent, where `U64 + I * SizeOf(Double)`,
    `U64 + Sm * SizeOf(Pointer)` and `KU64 + (I + SizeOf(TRec))` are W1073
    (`I` an Integer, `Sm` a SmallInt, `C` a Cardinal, `W` a Word, `KU64` a
    constant typed NativeUInt). `Inc(U64, I)` and `Dec(U64, I)` say nothing
    (dcc64 / dcc32 37.0, 2026-11-29);
  - `or`, `xor`: W1024 by the COMPARISON's rule (4.5) - one host unsigned,
    the other operand able to be negative in a host no larger (`Sh or B`,
    `Sm xor W`, `I or C`; not `Sm or B`, `I or W`) - and nothing with a
    64-bit operand (`U64 or I` is silent);
  - `and`, `shl`, `shr`: never.

  Both rows stand at the token after the operator's RIGHT operand (1.3.6).
- ⚠️ *Step 6: a constant expression folds in the computing type and does
  not widen.* A result outside that type is `E2099 Overflow in conversion
  or arithmetic operation`, not a wider constant. The folded value is then
  read by its value again (3.2.1) where the computing type is 32 bits or
  narrower, and keeps the type where it is 64-bit.
  - *Integer and Cardinal.* `2147483647 + 1`, `MaxInt + 1`, `High(Integer)
    + 1`, `2147483647 * 2`, `100000 * 100000` and `Integer(5) * 1000000000`
    (Integer by step 3) fail, as do `4294967295 + 1`, `High(Cardinal) + 1`
    and `Cardinal(1) - 2` (Cardinal), `0 - 4294967295` (the 0 adapts to
    Cardinal), `65535 * 65537` (Word with Integer: Integer) and
    `High(Int64) + 1`. One 64-bit operand makes room: `Int64(2147483647) +
    1`, `2147483647 + Int64(1)` and `4294967295 + Int64(1)` fold to
    2147483648 and 4294967296, and `5000000000 + 1` is an Int64 already.
    Narrow operands compute in Integer as variables do (`Byte(200) +
    Byte(200)` is 400). `MaxInt` and `MaxLongint` are constants of
    `High(Integer)`. dcc64 and dcc32 37.0, 2026-10-30.
  - *Between two constants the one that adapts is the non-negative one:*
    beside a constant of Cardinal value a constant that is not negative
    computes in Cardinal - `$FFFFFFFF - 1`, `2 + 4294967293`, `4294967295
    div 2` and `3000000000 + 5` are Cardinal values (an inferred variable's
    SizeOf is 4), which is why `4294967295 + 1` and `0 - 4294967295`
    overflow - while `-1 + 4294967295` meets it in Int64 with `W1024
    Combining signed and unsigned types`. dcc64 37.0, 2026-11-21.
  - *With a UInt64 operand the fold follows W1073's rule.* Two UInt64
    operands, a UInt64 beside another unsigned operand, or beside a
    constant read by its value that is one of Cardinal's values (it
    adapts), compute in UInt64, and only a result outside `0 ..
    High(UInt64)` is E2099: `UInt64(High(Int64)) + 1`, `UInt64(High(Int64))
    * 2`, `UInt64(High(Int64)) * 2 + 1`, `UInt64(High(Int64)) +
    UInt64(High(Int64))`, `UInt64(High(Int64)) + High(Cardinal)`, `+
    4294967295`, `+ Byte(1)`, `Cardinal(5) + UInt64(High(Int64))`,
    `UInt64(-1) - 1` and `$8000000000000000 + 1` compile; `UInt64(High(Int64))
    * 2 + 2`, `UInt64(High(Int64)) * 3`, `High(UInt64) + 1`, `UInt64(-1) +
    1`, `UInt64(4294967296) * UInt64(4294967296)`, `UInt64(5) - 6`,
    `UInt64(0) - 1` and `7 - UInt64(8)` are E2099. Beside a signed operand
    or a constant that does not adapt - a negative one, one past
    High(Cardinal) - the pair is the W1073 mix and computes in Int64, the
    UInt64 operand read as one: `UInt64(High(Int64)) + High(Int64)`, `+
    Int64(1)`, `+ Integer(1)`, `+ High(ShortInt)`, `+ Length('abc')`, `+
    4294967296` and `High(Int64) + UInt64(1)` are W1073 with E2099, while
    `UInt64(5) + (-6)`, `UInt64(5) * (-1)`, `UInt64(5) - Integer(6)` and
    `UInt64(1) - 5000000000` fold to a negative Int64 with no E2099 - into a
    UInt64 target that value is E1012 (2.6.2), into an Int64 it compiles
    (`I64 := UInt64(5) + (-6)`). Unary `-` of a UInt64 constant is E2099
    (`-UInt64(5)`) except of 2^63, which is Low(Int64). `NativeUInt` is
    the target's: `NativeUInt(High(Int64)) + 1` compiles on Win64 and is
    E2099 on Win32, where the cast cuts to 32 bits. dcc64 and dcc32 37.0,
    2026-11-28.
  - *Named constants fold the same* (`KB = 5`, `KC = 4294967295`, `KMin =
    -2147483648`): `KC + KC`, `KC * 2`, `0 - KC`, `2147483647 + KB`, `KMin -
    1`, `-KMin` and `KMin div -1` (Integer), `-Low(Int64)` and `High(Int64) *
    2` are E2099, and `Byte(200) * Byte(200) * 100000` overflows its Integer
    too. `KMin * -1` is no test of the rule: dcc64 37.0 stops on it with
    `F2084 Internal Error`. dcc64 37.0, 2026-11-05.
  - *Division.* `div` / `mod` truncate (`KN div 3` -2, `KN mod 3` -2 for
    `KN = -8`; 4.2). `E2098 Division by zero` asks only that the DIVISOR
    fold to zero, written or folded: `KB div 0`, `KB mod (KB - 5)`, and
    `I div 0`, `I mod 0` and `I div (2 - 2)` of a variable `I` too; `/`
    never is (`I / 0`, `D / 0`, `1.0 / 0` compile). dcc64 37.0, 2026-11-21.
  - *`and` / `or` / `xor` of two constants never overflow.* `and` of a
    negative constant with one of Cardinal's range computes in Cardinal
    and reports nothing - `KN and KC` is 4294967288, `-1 and $FFFFFFFF`
    4294967295, `Cardinal(5) and KN` 0; `or` / `xor` of such a pair meet in
    Int64 with W1024 and stay Int64 - `KN or $80000000` is -8, `-1 xor KC`
    -4294967296 (dcc64 37.0, 2026-11-29). `not` and the shifts wrap in
    their operand's type with no E2099 (4.4).
  - *The type of the folded constant.* Where the computing type is 32 bits
    or narrower the value is typed again as a constant expression (3.2.1):
    Integer, then Cardinal, then Int64 - `4 and $7F`, `KS1 or KS4` (`KS1 = 1 shl 0`,
    `KS4 = 1 shl 4`), `not (KS1 or KS4)`, `SizeOf(Cardinal) and $7F`,
    `Cardinal($FFFFFFFF) and 1` Integer, `$FF000000 or 0`, `-1 and
    $FFFFFFFF` Cardinal (dcc64 37.0, 2026-11-13). So is any operator over
    typecast constants of 32 bits or less: `KC + 0`, `KC * 2`, `KC - 1` of
    `KC = Cardinal($200)`, `KB + KB` of `KB = Byte(5)`, `(Cardinal(1) shl
    31) - 1` are Integer, `KBig + 0` of `KBig = Cardinal($80000000)`
    Cardinal - so `Cardinal(1) - 2` is E2099 (computed in Cardinal) while
    `KC + 0` is an Integer (computed in Cardinal, then read as 512). A
    64-bit one keeps its type: `K64 + 0` Int64, `UInt64(5) + 0` UInt64,
    `(UInt64(1) shl 48) - 1` (and a constant initialized by it) UInt64.
    As an operand of the next operator the same constant adapts by its
    value (step 2): `C + (KS1 or KS4)` is Cardinal. dcc64 37.0, 2026-11-05.
  - *A 64-bit result is a value of its type for the NEXT operator of the
    same expression too* - it does not adapt by its value, as a typecast's
    does not. `UInt64(8) * 1024 * 1024 * 1024` multiplies in UInt64 three
    times and `Int64(8) * 1024 * 1024 * 1024` in Int64 (`8 * 1024 * 1024 *
    1024` is E2099: Integer throughout); so do `1024 * UInt64(8) * 1024 *
    1024`, `(Int64(8) div 1) * 1073741824`, `(UInt64(8) mod 5) * 1073741824
    * 4`, `(UInt64(8) shl 1) * 1073741824`, `(Int64(8) or 1) * 1073741824`,
    `(8 and Int64(15)) * 1073741824`, `(not Int64(8)) * 1073741824`,
    `(+Int64(8)) * 1073741824`, and `K64 * 1024 * 1024` of `K64 = Int64(8) *
    1024`. The other way round the type holds as well: `(UInt64(8) * 1) -
    9`, `(UInt64(8) or 1) - 10` and `(UInt64(8) shl 1) - 17` are E2099
    (computed in UInt64), `(UInt64(8) * 1) + High(Int64)` is W1073 with
    E2099, `(Int64(8) or 1) + High(Int64)` E2099. A shift is of its LEFT
    operand's type: `(8 shl Int64(1)) * 1073741824` is E2099. The result of
    the W1073 mix is an Int64: `(UInt64(5) * (-1)) * 4294967296` compiles.
    *Unary `-` alone reads its operand by value again:* `(-Int64(8)) *
    1073741824`, `(-(Int64(8) * 1)) * 1073741824` and `(- -Int64(8)) *
    1073741824` are E2099 (Integer -8), while `-Int64(8) * 1073741824`
    compiles - the sign before a term is the term's (`-(Int64(8) *
    1073741824)`, B.10). dcc64 37.0, 2026-11-30.
  - *The folded values* - one arithmetic for every place a constant
    expression is read: a `const`, a `{$IF}` condition (1.3.8), a case
    label, a bound. Read in `{$IF}`, dcc64 37.0, 2026-11-13 and dcc32 /
    dcc64 37.0, 2026-12-11; in a `const`, each value printed by a run,
    dcc64 and dcc32 37.0, 2026-12-21:
    - *64 bits are exact.* `9007199254740993 = 9007199254740992` is False
      and `9223372036854775807 = 9223372036854775806 + 1` True - no
      floating point is involved. A hex, binary or decimal literal above
      High(Int64) is a UInt64 (a 64-digit `%1000...` too; `&1 = 1`, B.3):
      `$FFFFFFFFFFFFFFFF > 0`, `$8000000000000000 > $7FFFFFFFFFFFFFFF` and
      `18446744073709551615 = $FFFFFFFFFFFFFFFF` are True,
      `$FFFFFFFFFFFFFFFF = -1` False, `$FFFFFFFFFFFFFFFF mod 10` is 5,
      `High(UInt64) div 2 = High(Int64)`. Beside a negative operand the
      UInt64 is read as an Int64 (W1073, step 5): `-1 +
      $FFFFFFFFFFFFFFFF` is -2 and `$8000000000000000 * -1` Low(Int64).
      `-1 and $FFFFFFFFFFFFFFFF` is the UInt64 18446744073709551615
      (W1024), and a comparison is by value whatever the two types
      (`$FFFFFFFFFFFFFFFF > -1` is True). `-9223372036854775808` is
      Low(Int64) with no diagnostic, `Abs(Low(Int64))` is Low(Int64)
      still, `UInt64(-1) = $FFFFFFFFFFFFFFFF`.
    - *32-bit values.* A value is typed by its value - Integer, else
      Cardinal, else Int64, else UInt64 - and two 32-bit operands compute
      in 32 bits: `MaxInt + 1`, `Integer(MaxInt) + 1` and `High(Cardinal)
      + 1` are E2099 (a cast or an intrinsic fixes its result's type, and
      a Byte operand still computes in 32 bits: `Byte(255) + 1` is 256).
      `High(Cardinal) + -1` is 4294967294 in Int64 (W1024, no E2099),
      `-High(Cardinal)` -4294967295 (an Int64) and `-MaxInt` an Integer,
      `Abs(Low(Integer))` Low(Integer) still; `not` works in its
      operand's type - `not 0` is -1 and `not $FFFFFFFF` 0.
    - *Shifts wrap and mask.* No shift is E2099: `High(Int64) shl 1` is
      -2, `1 shl 31` -2147483648; the count is taken modulo the operand's
      width - `1 shl 32` and `1 shl 33` are 1 and 2, `256 shr 33` 128,
      `Int64(1) shl 64` 1, `Int64(1) shl 65` 2. `shr` fills with zeros:
      `-1 shr 1` is 2147483647, `Int64(-1) shr 1` High(Int64).
    - *`Succ` / `Pred` and the division* overflow as `+` / `-` do:
      `Succ(High(Integer))`, `Pred(Low(Integer))`, `Succ(High(Cardinal))`,
      `Succ(High(Int64))`, `Succ(High(UInt64))`, `Low(Integer) div -1`,
      `Low(Integer) mod -1`, `Low(Int64) div -1` and `Low(Int64) mod -1`
      are E2099; `Succ(High(Byte))` is 256, `Succ(Byte(255))` and
      `Pred(Byte(0))` compile, `Pred(0)` is -1. A real `/` by zero folds
      to an infinity (`1 / 0` compiles; `1 / 0 > 1E300` is True). A
      `{$IF}` reports the same error and still takes a branch - which
      one is 1.3.8's.
    - *Casts.* `TSmall(2) = smC` for the third value of an enumeration,
      `Char(65) = 'A'`, `AnsiChar(66) = 'B'`, `Byte('A')` 65; a cast cuts
      to its type - `Int8(200)` is -56, `UInt16(-1)` 65535 - and the
      sized aliases cast as their types (`FixedInt(5) + UInt32(5)` is 10).
      A real cast to an integer type is `E2089` (`Integer(1.5)`; 4.10;
      in a `{$IF}`: 1.3.8).
    - *Intrinsics.* `Trunc` and `Round` give an Int64: `Trunc(1.5)` is 1
      and `Trunc(-1.5)` -1; `Round` is banker's rounding, to the even
      neighbour - `Round(0.5)` 0, `Round(1.5)` 2, `Round(2.5)`
      2, `Round(3.5)` 4, `Round(-2.5)` -2. `Lo` and `Hi` are bytes 0 and 1
      of the value, whatever its width: `Lo($1234)` $34, `Hi($1234)` $12,
      `Hi($123456789A)` $78, `Lo(-1)` and `Hi(-1)` 255. `Swap` exchanges
      those two bytes and drops the rest: `Swap($1234)` $3412,
      `Swap($12345678)` $7856, `Swap(-2)` $FEFF. `Sqr(3)` is 9, `Abs(-3.5)`
      3.5 (a real), `Odd(3)` True, `Chr(65)` 'A', `Pi` an Extended (`Pi >
      3`; `System.Pi` alike), `Concat('ab', 'cd')` 'abcd'. A
      unit-qualified intrinsic is the intrinsic (`System.SizeOf(Integer)`
      is 4). No fold - `E2026 Constant expression expected` in a
      `const` - for `Sqr` of a real, `Int`, `Frac`, `Sqrt`, `UpCase` and a
      user function (3.2.1 has the list); what a `{$IF}` makes of such a
      call is 1.3.8's.
    - *`High` / `Low` values* are their argument's type's: of a builtin
      ordinal type (`High(Char)` is #65535, `High(AnsiChar)` #255,
      `High(NativeInt) > 2147483647` on Win64), of an enumeration
      (`High(TE) = e3`), of a subrange - characters for a character one
      (`High(TSub)` 9; `High(TC)` 'z' and `Low(TC)` 'a' with `TC =
      'a'..'z'`), of a static array type its FIRST index's (`High(TA)` 7
      and `Low(TA)` 2 with `TA = array[2..7] of Byte`; `array[TE]` gives
      `e3`, `array['c'..'f']` 'f', `array[1..3, 5..8]` 3), of a short
      string type its length and 0 (`string[10]`: 10 and 0;
      `High(ShortString)` 255), a type named qualified the same
      (`High(System.Byte)`, `High(UQX.TC)`). Of a VALUE they are its
      type's, and constant although the value is not: `High(VB)` is 255
      for `VB: Byte`, `High(VE) = e3`, `High(VS)` 9 for a `TSub`
      variable, `High(VA)` 20 for `VA: array[10..20] of Byte` (a typed
      constant array the same), `High(VShort)` 10 (in a `{$IF}`:
      1.3.8); a TRUE constant's are its own narrow
      type's - `High(CI)` is 127 and `Low(CI)` 0 for `CI = 5` (3.1.3).
      `High(string)` is `E2198 High cannot be applied to a long string`.
    - *Others.* A string against a number is `E2008` (`'a' = 1`, `5 =
      'x'`, `{$IF SizeOf(Integer) + 'a' = 'x'}`); a `#` character is part
      of the string - `'a'#66'c'` is 'aBc'. A Boolean constant under
      `not` is its value inverted: with `CFlag = True` and `CNo = False`,
      `not CFlag`, `not (CFlag)` and `CNo or not CFlag` are False, `CNo =
      not CFlag` True. Two readings belong to `{$IF}` alone: an indexed
      string constant (1.3.8) and `Declared` of a unit name (1.3.9).
- ⚠️ *There is no Single or Double arithmetic.* Every real operation yields
  Extended - which on dcc64 is the 8-byte type, so `Sg + Sg` there is a
  Double-sized Extended - except dcc64's Currency and Comp results (next
  bullet). By identity the result is Extended on both targets: `O(D * 2)`
  beside `O(X: Double)` and `O(X: Extended)` takes the Extended one, `var Z
  := D * 2` is an Extended, and `R(Sg * Sg)` takes `R(X: Extended)` beside
  `R(X: Single)`. dcc64 / dcc32 37.0, 2026-11-25.
- ⚠️ *dcc64: Currency and Comp stay integral; a real CONSTANT is Currency
  only in additions.* This table is the one statement of the rule; dcc32
  answers Extended for every row (dcc32 / dcc64 37.0, 2026-10-31):

  | operands | dcc64 |
  |---|---|
  | a Currency VALUE under `+ - *` and unary `-`, whatever the other operand (`Cu + D`, `D + Cu`, `Cu * Cu`, `Cu + 1`, `Cu * 1.5`, `Cu + Cm`, `-Cu`) | `Currency` |
  | a Comp value with an integer or a Comp (`Cm + Cm`, `Cm * 2`, `Cm + I`, `-Cm`) | `Comp` |
  | a Comp value with a real (`Cm + D`, `Cm + 1.5`) | `Extended` |
  | two Currency-shaped real constants (3.1.3) added or subtracted (`1.5 + 1.5`, `1.5 - 1.5`, `KCur + KH`); a NAMED one with an integer (`KCur + 1`, `KCur - KI`, `KI + KCur`, `KCur + I`); `-1.5`, `-KCur` | `Currency` |
  | a real LITERAL with an integer (`1.5 + 1`, `1.5 + I`, `I - 1.5`, `K + 1.5`); any real constant multiplied (`1.5 * 1.5`, `KCur * 2`) or combined with a real variable (`D + 1.5`, `D * Half`, `KCur + D`) | `Extended` |
  | `/`: a Currency over an integer or a real variable, an integer over a Currency (`Cu / 2`, `Cu / I`, `Cu / D`, `Cu / Sg`, `I / Cu`, `2 / Cu`) | `Currency` |
  | `/`: `Cu / Cu`, `D / Cu`, `Cu / 1.5`, `Cm / 2`, `Cm / Cm` | `Extended` |
  | `/`: an integer over a Comp (`I / Cm`) | `Comp` |
- *The name a message prints for an operation's value is not its type.* The
  general names - `'Integer'` or `'Int64'` for an integer operation, the
  operand's type after `not`, `'Double'` (dcc64) or `'Extended'` (dcc32) for
  a real one, `'Boolean'` - are 6.2.6's: `P := D * 2` is `E2010 'Pointer'
  and 'Double'` on dcc64 though the value is an Extended. An Extended
  variable stays 'Extended' on both, `I / 2` and `1.5 * 2` are real
  operations, and a unary `+` keeps a real operand's name (`+Sg`: 'Single',
  `+Cu`: 'Currency'; `+B` of a Byte is 'Integer'). With a Currency or Comp
  operand dcc32 says `'Extended'` (`Cu * Cu` too) and dcc64 names the value
  by the first row of this table that applies, whatever its type (`var W :=
  Cu + Cu` is a Currency, named 'Comp'):

  | dcc64, a Currency or Comp operand | named |
  |---|---|
  | `/`; an operand of another real type (`Cu + D`, `Co * D`, `Cu * (Cu * 2)`, whose right operand is named 'Double') | `'Double'` |
  | `+` `-` beside a real constant (`Cu + 2.5`, `Co + 2.5`) | `'Double'` |
  | `+` `-` otherwise (`Cu + Cu`, `Cu - 1`, `Cu + I`, `Cu + Co`); unary `-` (`-Cu`, `-(Cu * Cu)`) | `'Comp'` |
  | `*` beside an integer: with a Currency (`Cu * 2`, `2 * Cu`, `(Cu + Cu) * 2`) | `'Double'` |
  | `*` beside an integer: with a Comp (`Co * 2`, `I * Co`) | `'Comp'` |
  | `*` otherwise, when an operand is a Comp (`Cu * Co`), the left is a real constant (`2.5 * Cu`, `KR * Cu`) or the left is itself an operation named 'Comp' (`(Cu + Cu) * Cu`, `(2.5 * Cu) * Cu`) | `'Comp'` |
  | `*` in the remaining cases (`Cu * Cu`, `Cu * 2.5`, `Cu * KR`, `Cu * (Cu + Cu)`, `(Cu * Cu) * 2.5`) | `'Currency'` |

  A value that is no operation keeps its type's name, except a true
  constant of a real value: `'Comp'` on both targets where the value is a
  Currency's (`P := KR` for `KR = 2.5`, `-0.5`, `2.0`), and the real
  operation's name where not (`KB = 1e300`: 'Double' / 'Extended'); a typed
  constant is its type (`'Extended'`), and so is an intrinsic's result
  (`Abs(Cu)`: dcc64 'Currency', dcc32 'Extended'). dcc64 / dcc32 37.0,
  2026-11-26.
- *Strings and characters under `+`* have the common type of 4.7, which
  owns the rule and its W1057 / W1058 rows.
- *A Variant operand makes a Variant operation:* with an integer, real,
  string, character, Boolean, enumeration or variant operand on the other
  side, every arithmetic, logical and shift operator and the unary `-`, `+`
  and `not` give the leftmost variant operand's type - `Variant`, or
  `OleVariant` for `O + V`, `O + 1`; a comparison is Boolean. The value
  converts back where it goes (`I := V + 1`, `S := V + 1`, `if V + 1 then`
  compile). dcc64 37.0, 2026-11-25.
  - ⚠️ *Beside a set or a pointer a Variant takes no operator* (dcc64 37.0,
    2026-11-26): under `+` and the six comparisons it is `E2008
    Incompatible types` (`V + St`, `St + V`, `V = St`, `V <= St`, `V + P`,
    `P = V`, `V < P`, `V = nil`, `V + [1]`, `V + @I`, `O + St`), under
    every other operator `E2015 Operator not applicable to this operand
    type` (`V * St`, `V - St`, `V and P`, `V xor St`, `V div St`, `V / St`,
    `V shl St`, `V - P`, `P - V`); `in` with a Variant on either side is
    E2015 whatever the other operand (`V in St`, `V in [1, 2]`, `I in V`,
    `e0 in V`, `V in V2`). A character pointer is a string's operand under
    `+` and a comparison (`PC + V`, `V + PA`, `V = PC`, `PC < V` compile)
    and E2015 under the rest (`V - PC`, `V * PC`). The operation has no
    type then - the error is the only one (`P := V in St` is the E2015
    alone, `(V + St) * 2` one E2008).
- An operand whose type is a record with overloaded operators takes the
  operator's declared result type (4.12).
- The inline `if` is typed by its own rule - the common type of its two
  branches, which is not `+`'s (5.4.1).

**Per-case table** (variables of each type; dcc32 and dcc64 37.0,
2026-09-25)

| Expression | dcc32 | dcc64 |
|---|---|---|
| `B + B`, `B * B` (Byte), `W * W` (Word), `B shl 2`, `Sub + Sub` (a subrange) | anonymous subrange (step 4) | same |
| `Sh + Sh` (ShortInt), `-B` | `Integer` | same |
| `not B` | `Byte` - `not` keeps its operand's type (`not I64` is `Int64`) | same |
| `I + C` (Integer, Cardinal) | `Int64` | same |
| `C + C` | `Cardinal` | same |
| `I + I64`, `U64 + I` | `Int64`, `UInt64` - the 64-bit operand's type | same |
| `NI + I` (NativeInt) | `Integer` | `Int64` |
| `I div B`, `I shl 2` | `Integer` - all of its range | same |
| `MyI + MyI` (`TMyI = type Integer`) | `Integer` - the distinct type is lost | same |
| `5000000000 + 1` | `Int64` - literals by value | same |
| `I / I` | `Extended` | same |
| `Sg + Sg`, `Sg + I`, `Sg * D`, `E + D`, `DT + 1` (TDateTime), `-Sg` | `Extended` - real arithmetic is Extended whatever the operands | same |
| `D + Cu`, `Cu + I`, `Cu + Cu`, `Cu * Cu`, `-Cu`, `1.5 + 1.5` | `Extended` | **`Currency`** (the Currency table above) |
| `1.5 + 1` | `Extended` | `Extended` |
| `+` over string and character operands | the common type of 4.7 | same |
| `St + [e1]`, `St - [e1]`, `St * [e1]` | `TES` - the set operand's type; `[e1] + St` is an anonymous set (4.6) | same |
| `P + 1` (PChar) | `PWideChar` - the pointer's type | same |
| `Arr + Arr`, `[S] + Arr`, `Arr + [S]` (`Arr: TArray<string>`), `Ints + [1]` | the array's type - `TArray<string>`, `TArray<Integer>` (dcc64, 2026-10-07) | same |
| `Names + [S]` (`TNames = array of string`) | `TNames` - a named array keeps its name | same |
| `[S] + [S]` | anonymous | same |
| `Names + Arr`, `Names + Other` (two array types of one element) | E2010 | same |
| `B > I`, `Bo and Bo` | `Boolean` | same |
| `BB and BB`, `Bo and LB`, `not WB`, `BB = Bo` (`ByteBool`, `LongBool`, `WordBool`) | `Boolean` (2.2.2; dcc64 37.0, 2026-10-30) | same |
| `P - Q` (two `PChar`, two `PAnsiChar`, two `PByte`) | `NativeInt` (`Integer`) - the distance in elements (`(P + 4) - P` is 4); needs pointer math: two `PInteger` under `{$POINTERMATH OFF}` are `E2015` (10.1.4) | `NativeInt` (`Int64`) |
| `Ch + 1`, `Ch + I` (Char with an integer) | `W1058 Implicit string cast with potential data loss from 'string' to 'ShortString'` and `E2008 Incompatible types` - no Char arithmetic (`Succ`, `Chr(Ord(Ch) + 1)`) | same |
| `V + 1`, `I + V`, `V * V`, `V / 2`, `V div 2`, `V shl 2`, `V and Bo`, `S + V`, `V + E` (an enumeration value), `-V`, `not V` | `Variant` - the operation is the Variant's | same |
| `O + V`, `O + 1`, `not O` (`O: OleVariant`); `V + O` | `OleVariant`; `Variant` - the leftmost variant operand's type | same |
| `V = 1`, `V > V` | `Boolean` | same |
| `V + St` (a set), `V + P` (a pointer); `V in St` | `W1058` and `E2008 Incompatible types`; `E2015` | same |
| `if C then A else B` | the common type of the branches (5.4.1) | same |

The `W1058` beside an operator error is the failed operator's, by its left
operand alone: an `E2010` or `E2008` on `+` or on a comparison (`= <> < >
<= >=`) whose LEFT operand is a `string` / `UnicodeString`, a `Char` /
`WideChar` (both said as `'string'`), a `WideString` or a `Variant` also
says `W1058 Implicit string cast with potential data loss from '<that
type>' to 'ShortString'`, on the same line. Not for `-`, `*` or another
operator, not beside `E2015`, not for an `AnsiString` / `UTF8String` /
`RawByteString` / `ShortString` / `AnsiChar` on the left, not for a
constant on the left - a literal or a true constant converts at compile
time (`'a' + I`, `'a' + nil` are the E2008 alone) (`Ch + 1`, `S +
St`, `S = P` with a set `St` and a pointer `P` say it; `1 + Ch`, `Ch * 2`,
`A + 1` with an AnsiString do not; dcc64 37.0, 2026-12-11, 11 left
types by 10 shapes). It is the OPERATOR's failure only: where the operator
applies and the statement around it is what fails - `C := C + C`, `C := S +
S` for a Char `C`, `E2010 Incompatible types: 'Char' and 'string'` - there
is no W1058 (dcc64 37.0, 2026-12-11). It is a row of the failure path: valid
code never has it.

---

## 4.3 Logical (Boolean) operators & short-circuit

| | |
|---|---|
| **Introduced** | Pascal (pre-1995) |
| **Deprecated** | - |
| **Status** | ✅ Current |

`and`, `or`, `xor`, `not` applied to **Boolean** operands.

**Semantics & parsing notes**

- ⚠️ *Same tokens as bitwise* (4.4) - the operand **type** disambiguates:
  Boolean operands ⇒ logical; integer operands ⇒ bitwise. The syntax and the
  `BinaryOp` node are the same; the operand types give the meaning. A
  Boolean with an integer is neither: `Bo and I` is `E2015 Operator not
  applicable to this operand type`. Any mix of `Boolean` and the `*Bool`
  types yields `Boolean` (2.2.2).
- *Short-circuit:* by default (`{$BOOLEVAL OFF}`, the modern default) `and`/`or`
  short-circuit (right operand not evaluated when the result is determined).
  `{$BOOLEVAL ON}` forces full evaluation - a directive-dependent **semantic**,
  important when operands have side effects. `{$B+}` / `{$B-}` are the short
  forms of `{$BOOLEVAL ON}` / `OFF`; the directive is local and may change from one
  statement to the next.
  - The left operand is evaluated first; under `{$B-}` the right one of
    `and` is skipped when the left is False and of `or` when it is True.
    A CONSTANT left operand that decides the result skips it as well
    (`False and F`, `True or F` do not call `F`); a constant on the right
    does not save the left (`F or True` calls `F`).
  - `xor` never short-circuits - both operands are always evaluated - and
    `not` evaluates its operand.
  - Under `{$B+}` both operands are evaluated in every case, a constant
    left operand included (`False and F` calls `F`).

  dcc64 / dcc32 37.0, 2026-11-29.

---

## 4.4 Bitwise operators

| | |
|---|---|
| **Introduced** | Pascal (pre-1995) |
| **Deprecated** | - |
| **Status** | ✅ Current |

`and`, `or`, `xor`, `not` (bitwise) and `shl`, `shr` (bit shifts) on integers.

**Example**

```pascal
Flags := Flags or $04;
Hi := Value shr 8;
```

**Semantics & parsing notes**

- Integer operands ⇒ bitwise semantics (see 4.3 disambiguation note).
- `shl`/`shr` are at the multiplicative level (§B.7).
- ⚠️ *`shr` is a LOGICAL shift and the count is taken modulo the width*, for
  a constant as for a variable. The
  width is the left operand's computing type (4.2.1 step 3: at least
  Integer):
  `-8 shr 1` is 2147483644 (`const KN = -8 shr 1` too), not -4; `1 shl 33`
  is 2 (`const KS = 1 shl 33` too), an Int64 `1 shl 65` 2, and `B shl 1`
  of a Byte 255 is 510. dcc64 and dcc32 37.0, 2026-10-30.
- ⚠️ *Folded, `not` and the shifts compute in the left operand's type and
  WRAP - no E2099.* The type is the constant's (3.2.1: a literal or a
  folded expression by its value, a typecast or a typed intrinsic its
  own), below 32 bits Integer, and the count is masked to that width,
  a negative count too (`1 shl -1` shifts by 31):
  - `not`: `not KB` (`KB = 5`) and `not Byte(5)`, `not Word(5)`, `not
    Integer(5)` are -6, `not 200` -201, `not 0` -1; a Cardinal one stays
    unsigned - `not Cardinal(5)` 4294967290, `not $80000000` 2147483647,
    `not 4294967295` 0; an Int64 one `not 5000000000` -5000000001. A folded
    operator over a cast is by value again: `not (Cardinal(2) - 1)` is -2.
  - `shl`: `1 shl 31` and `1 shl 63` are -2147483648, `2147483647 shl 1`
    -2, `$7FFFFFFF shl 4` -16, `-1 shl 31` -2147483648, `1 shl 32` 1;
    `Byte(200) shl 1` 400, `Byte(1) shl 40` 256, `Word(1) shl 20` 1048576
    (Integer); `KC shl 4` 4294967280 and `KC shl 1` 4294967294 (`KC =
    4294967295`, Cardinal); `Int64(1) shl 63` Low(Int64), `5000000000 shl
    65` 10000000000.
  - `shr`: `-8 shr 1` 2147483644, `-1 shr 28` 15, `ShortInt(-1) shr 1`
    and `Integer(-1) shr 1` 2147483647, `Cardinal(-1) shr 1` 2147483647,
    `Int64(-1) shr 1` High(Int64), `KB shr 33` 2, `5000000000 shr 64`
    5000000000.
  dcc64 37.0, 2026-11-05.

---

## 4.5 Relational & equality operators

| | |
|---|---|
| **Introduced** | Pascal (pre-1995) |
| **Deprecated** | - |
| **Status** | ✅ Current |

`=`, `<>`, `<`, `>`, `<=`, `>=` - comparison yielding `Boolean`. For sets,
`<=`/`>=` mean subset/superset.

**Semantics & parsing notes**

- Lowest precedence (level 4) - hence the parenthesisation requirement around
  Boolean sub-expressions.
- Overloadable on records (`Equal`, `LessThan`, … operators, ch.09).
- ⚠️ *An overloaded comparison has its operator's result type, not
  Boolean.* A `class operator` may declare any result for `Equal`,
  `NotEqual`, `LessThan`, `LessThanOrEqual`, `GreaterThan`,
  `GreaterThanOrEqual` and `In` (9.3.2), and the expression is of that
  type: with `Equal(const A, B: TR): Integer`, `I := A = B` compiles and `if
  A = B then` is `E2012 Type of expression must be BOOLEAN`; `S := A < B`
  for a `LessThan: string`, `Length(A < B)` and `D := A >= 5` for a
  `GreaterThanOrEqual(const A: TR; B: Integer): Double` compile. A record
  that declares no comparison operator has no comparison: `P = P2` is
  `E2015 Operator not applicable to this operand type`. dcc64 37.0,
  2026-11-13.
- *Which operands the six operators take* (dcc64 / dcc32 37.0, 2026-11-29).
  Numbers compare with numbers, text with text (4.7), and:

  | operands | `=` `<>` | `<` `>` `<=` `>=` | owner |
  |---|---|---|---|
  | two enumeration values of one type, two Booleans, two characters | yes | yes, by ordinal value (`E < e1`, `Bo < True`) | 2.2 |
  | an enumeration or a Boolean with an integer (`E = 1`, `Bo = 1`) | `E2008` | `E2008` | |
  | two sets | yes | `<=` `>=` only; `<` `>` `E2008` | 4.6 |
  | two objects, one's class descending from the other's; an object with `nil` or an untyped `Pointer` | yes - the references are compared | `E2015` | 12.4.1 |
  | two objects of unrelated classes; an object with a typed pointer | `E2010` (`'TC' and 'TU'`) | | |
  | two interfaces, one descending from the other; an interface with `nil` | yes | `E2008` | 14.5.1 |
  | two unrelated interfaces; an interface with a `Pointer` | `E2010` (`'IA' and 'IU'`) | | |
  | an interface with an object | `E2015` | | |
  | two class references, one's class descending from the other's (`C1 = C2`, `C1 = TD`); with `nil` or a `Pointer` | yes | `E2008` | 15.2.1 |
  | class references of unrelated classes (`C1 = TU`) | `E2010` (`'TCC' and 'class of TU'`) | | |
  | two dynamic arrays; one with `nil` or a `Pointer` | yes - the references are compared, not the elements | two dynamic arrays `E2015` (`D1 < D2`); one against `nil` or a `Pointer`, either side, `E2008` (`D1 < nil`, `P < D1`; dcc64 37.0, 2026-12-20) | 8.2 |
  | two static arrays | `E2015` | `E2015` | 8.1 |
  | two records | `E2015` unless the record declares the operator (above) | the same | 9.3.2 |
  | two pointers | yes for two of one type and for any pointer with `Pointer` or `nil`; `PInteger = PByte` is `E2010` | only with pointer math: `PB < PB2`, `PC1 < PC2` compile, `PI1 < PI2` and `P < Q` of two `Pointer` are `E2015` | 10.1.4 |
  | two method pointers (`M1 = M2`), two `reference to` values (`R1 = R2`) | `E2015` | `E2015` | 6.6, 17.1 |

  A procedural operand is CALLED first where it can be called without
  arguments (6.6.1), and the comparison is of the results: with `G1, G2:
  function: Integer` holding two different functions that both return 7,
  `G1 = G2` is True and `G1 = 7` compiles; `RF1 = RF2` of two `reference to
  function: Integer` alike. A PROCEDURE has no result, so `F1 = F2` of two
  `procedure` variables is `E2015`, and `F1 = nil`, `M1 = nil` and `R1 =
  nil` are `E2008`. `@` is the way to compare the addresses: `@F1 = @F2`,
  `@G1 = @G2` (False above), `@F1 = nil`, `@M1 = @M2`, `@M1 = nil` compile
  (`@F1 < @F2` is `E2015`); `Assigned(R1)` tests a `reference to` value.
- *Mismatched scalars* take the codes of 4.1.1: `I = S` and `S = I` are
  its rule 1 (`E2010 Incompatible types: 'string' and 'Integer'`; `AnS <
  D` is `'AnsiString' and 'Double'`, `S = B` `'string' and 'Boolean'`, `S
  = E` `'string' and 'TE'` for an enumeration), a Char with an integer
  its rule 4 (`C = I`: `E2008`), while `C = 'ab'`, `S = C`, `PC = S` of a
  PChar and `S = V` of a Variant compile. dcc64 37.0, 2026-11-21.
- *What a refused `=` / `<>` between two reference operands prints* - two
  objects, class references, interfaces or pointers - is the row the
  assignment `Left := Right` would get, the same code and the same two
  names (2.6.4). Two limits: the pairs taken are the table's, not the
  assignment's (`C := PI` of a `PInteger` to a `TClass` compiles, `C =
  PI` is `E2010 Incompatible types: 'TClass' and 'PInteger'`), and two
  sets under `=` name their BASES (`':3' and 'Byte'`, `'Byte' and
  'AnsiChar'`) where `:=` names the set types. dcc64 37.0, 2026-12-20.
- ⚠️ *`W1023 Comparing signed and unsigned types - widened both operands`:
  one host unsigned, the other operand able to be negative in a host NO
  LARGER* - under all six operators alike, and for operands of every width
  up to 32 bits, not the 32-bit pair alone. The widening is real: `-1 <
  Cardinal(1)` is TRUE. Hosts are 2.2.5's:
  `Sh < B`, `Sh < W`, `Sm < W`, `Sm < C`, `I < C`, `SN < B` of a
  `-5..5`, `RN255 < W` of a `-1..255` are W1023; `Sm < B`, `I < B`, `I <
  W` are silent (the signed host holds the unsigned one), and so is every
  subrange that cannot be negative in a signed host (`Su < C` of a
  `0..9`, `X3 < W` of a `0..300`, `RMI < C` of a `0..2147483647`).
  A 64-bit operand on either side silences the comparison altogether -
  no W1023 and no W1021 / W1022 (`I64 < U64`, `U64 < 0`, `I < U64`, `B <
  5000000000` say nothing; on Win32 `NI < NU` is `I < C`). The operands
  are read as 4.2.1 reads them: an operator's value by its result range
  (step 4) - `(B + B2) < C` is silent and `(B - B2) < C`, `(I shr 1) <
  C`, `(I and $FF) < C`, `Length(S) < C`, `Ord(Ch) < Sm` (a Word) are
  W1023 - and a constant as it adapts (step 2): `B < -1` (a ShortInt),
  `Sh < 128` (a Byte), `Sm < 32768` (a Word), `I < 3000000000` (a
  Cardinal) are W1023, `Sh < 256` and `B < -129` (a SmallInt) are not,
  and a typed one mixes by its type (`C < Integer(5)`, `Sh <
  High(Byte)`).
- ⚠️ *`W1021 Comparison always evaluates to False` / `W1022 Comparison
  always evaluates to True`: the constant decides the comparison for every
  value of the other operand's HOST* (2.2.5) - not of its subrange, and
  whether or not the constant itself lies in the range: `B >= 0` and `B
  <= 255` are W1022, `B < 0`, `B > 255`, `B = 256`, `C < 0` of a Cardinal
  W1021, `B <> 256`
  W1022, `I > MaxInt` W1021, `Su > 9` of a `0..9` silent and `Su > 127`
  W1021. One correction to the host's values: a subrange with no negative
  value in a SmallInt or Integer host starts at 0 (`X3 >= 0` of a
  `0..300` is W1022, `X3 > 32767` W1021, `K1 < 0` of a `1000..2000`
  W1021), while one in a ShortInt host keeps -128 .. 127 (`Su >= 0` is
  silent); an operator's value follows (`(B + B2) >= 0` W1022, `(B and
  $F) > 255` W1021, `Length(S) >= 0` and `Abs(I) < 0` silent). The
  constant may stand on either side (`0 <= B`, `256 > B`) and may be
  typed (`B < Integer(-1)` is W1021); an enumeration, a character and a
  Boolean are never judged (`E >= e0`, `Ch >= #0` are silent). With a
  W1023 on the same comparison both are reported (`B < -1`: W1021 and
  W1023). All three rows stand at the token after the right operand
  (1.3.6). dcc64 / dcc32 37.0, 2026-11-28.
- ⚠️ *Two constants compared: each is the constant for the other read as
  a value of its own type.* The comparison is folded, and both readings
  are still made - so one line may carry two W1021 / W1022 and a W1023:
  - the type of a constant read by its value is the type of its value
    (3.2.1's ladder: ShortInt, Byte, SmallInt, Word, Integer, Cardinal),
    with the correction above - one that is not negative in a SmallInt or
    Integer type starts at 0; a typed constant has its type (`Integer(5)`,
    `High(Byte)`, `Ord('A')` a Word, `Length('abc')` an Integer); `SizeOf`
    is an Integer that is not negative;
  - `0 < 128` is one W1022 (every ShortInt is below 128; `0 < V` of a Byte
    is not decided), `128 < 0` two W1021, `K5 < 300` of `K5 = 5` W1022,
    `127 < 0` W1021, `0 < 127` nothing, `-1 < 256` two W1022 (every
    ShortInt is below 256 and -1 is below every value of `0..32767`),
    `127 < SizeOf(Integer)` nothing and `-1 < SizeOf(Integer)` W1022;
  - W1023 by the two types as the rule above mixes them, a constant read
    by its value negative only when its value is: `128 < -1` is two W1021
    and a W1023 (Byte with ShortInt), `256 < -1` two W1021 alone, `0 < 128`
    no W1023, `Cardinal(5) < -1` W1021 and W1023;
  - a constant of a 64-bit type or value on either side silences all three
    (`0 < 4294967296`, `-2147483649 < 0`, `Int64(5) < 300`).

  The same pairs under the other five operators follow the one rule (`0 =
  128`: W1021; `128 >= 0`: two W1022). 5,776 pairs under each operator,
  dcc64 / dcc32 37.0, 2026-11-30.
- ⚠️ *A constant under a `-` written at the very left of the comparison*,
  with no parentheses, is not read by its value (4.2.1, step 2): it is a
  typed operand, computed in Integer. Its type is the type of its value;
  where that is narrower than Integer BOTH operands are widened unless the
  other's host is Integer itself - `-1 < Sh`, `-1 < Sm`, `-129 < B`, `-0 <
  C`, `- -1 < W`, `-K5 < X3` of a `0..300`, `-Integer(5) < Sh` and
  `-High(Byte) < Sm` are W1023, `-1 < I`, `-1 < RNW` of a `-1..65535` and
  `-1 < R64k1` of a `0..65536` are not; a value of Integer's own
  (`-32769 < Sh`) mixes as an Integer does (W1023 beside a Cardinal
  alone). W1021 / W1022 are by its value as ever (`-1 < B`: W1022 and
  W1023; `-129 < Sh`: W1022 and W1023). Over a Cardinal or a 64-bit
  operand the `-` computes in Int64 and the comparison says nothing
  (`-2147483648 < B`, `-Cardinal(5) < B`, `-Int64(5) < B`) - under `=` and
  `<>` it is reported all the same (`-2147483648 = B`: W1021 and W1023).
  In parentheses the constant is read by its value again (`(-1) < Sh` is
  silent), and so is a folded operator (`-1 * 2 < Sh`, `-1 + 0 < Sh`). A
  constant under `not` or `+` at the left mixes with nothing where it is
  read by its value (`not 0 < B`, `not 5 < C`, `+200 < Sh` are the W1022 /
  W1021 of the value alone). A constant under a unary `+` anywhere else is
  an Integer of that one value - it takes no narrower host and is negative
  only by its value (`(+200) < Sh` and `Sh < +200` are W1021 / W1022 with
  no W1023, `B < +-1` W1021 alone, `C < +-1` W1021 and W1023). dcc64 /
  dcc32 37.0, 2026-11-30.

---

## 4.6 Set operators

| | |
|---|---|
| **Introduced** | Pascal (pre-1995) |
| **Deprecated** | - |
| **Status** | ✅ Current |

`+` union, `-` difference, `*` intersection, `in` membership, and
`=`/`<>`/`<=`/`>=` set relations.

**Example**

```pascal
if C in ['a'..'z'] then ...;
Both := S1 * S2;
```

**Semantics & parsing notes**

- `in` is a relational-level operator; its RHS is a set value or set constructor
  `[ … ]` (§B.9 `SetConstructor`).
- *The RHS of `in` is a full simple expression* - no type-name exception as
  for `is` (§4.9): `X in S + [3]` is `X in (S + [3])`, and `X in S and C` /
  `X in [1, 2] and C` are `X in (S and C)` - `E2015` (dcc64 37.0,
  2026-09-26). Write `(X in S) and C`.
- *The RHS of `in` is a set whose base the left operand converts to.* A
  set of another enumeration is `E2010 Incompatible types: 'TE' and 'TO2'`;
  a scalar, a procedure or any other non-set value is `E2015 Operator not
  applicable to this operand type`. An Integer in a `set of Byte` and an
  enumeration in a function's set result compile. dcc32 37.0, 2026-12-11.
- *A product of two constructors right of `+`, `-` or `in`* is `E2015`
  when neither holds a range and it stands unparenthesized: `S + [1] *
  [2]`, `[3] + [1] * [2]` and `I in [1] * [2]` are E2015 at the outer
  operator, `S + [1..2] * [2]` and `S + ([1] * [2])` compile. dcc64 37.0,
  2026-12-16.
- *A record on the left of `in [...]`* is `E2015` at `in` unless its type
  declares an `Implicit` FROM the record (then the elements are `E2001
  Ordinal type required`) or an `In` operator whose right operand is no
  record - an `Implicit` into it (`Implicit(A: Integer): TV`) changes
  nothing: the constructor makes no set of records, so `V in [V2]` beside
  `class operator In(const A, B: TV)` is E2015 while `V in V2` compiles
  (9.3.3). dcc64 37.0, 2026-12-16.
- `not in` (13.0) is the negated membership test, parsed as the `not`+`in` pair at
  relational level.
- *The type of `+`, `-`, `*` over two sets* is the operands' when they are of
  one type, else the one whose base holds the other's (`S05 * SB` is a `set
  of Byte`), the left one when the bases are equal, a new anonymous set
  when neither holds the other or the left operand is a `[...]` - what
  decides an overload call it is passed to (6.3.6, *Sets*; dcc64 37.0,
  2026-11-06).
  - *Bases that do not meet* (2.4.1) are `E2010` naming both bases: `S1 +
    S2` over `set of T1` and `set of T2` is `'T1'` and `'T2'`; against a
    `[...]` the constructor's elements name the other side - `SB +
    ['a']` with `SB: set of Byte` is `'Byte'` and `'AnsiChar'` (a
    character in a constructor is an AnsiChar). The same holds for a set
    variable on the right of `in` (`X in S`: X's type and S's base) and
    for `Include` / `Exclude` (the set's base and the element's type).
    dcc64 37.0, 2026-12-15.
- *The set relations are `=`, `<>`, `<=`, `>=` only:* `S1 < S2` and `S1 > S2`
  are `E2008 Incompatible types` (not E2015).
- *`in` with a left operand outside the set's range is simply False* - no
  diagnostic, no wrap-around: `300 in [1, 2]`, `-1 in S` and, with `I :=
  300`, `I in S` of a `set of Byte` holding 0..255 are all FALSE (300 is not
  read as 44). The constructor's own elements are range-checked instead:
  `I in [1, 300]` is `E1012 Constant expression violates subrange bounds`.
  dcc64 and dcc32 37.0, 2026-10-30.

---

## 4.7 String operators

| | |
|---|---|
| **Introduced** | Pascal/D1 |
| **Deprecated** | - |
| **Status** | ✅ Current |

`+` concatenation; relational operators for lexicographic comparison.

**Semantics & parsing notes**

- `+` on string operands concatenates; mixed `Char`/`string` is allowed.
- ⚠️ *The common type, and what converting to it reports* (W1057 / W1058,
  7.3.2's classes; the same for `+` and for a comparison). Both operands are
  brought to one string type; each operand that is not of it converts, with
  7.3.2's row, and the value of a `+` then converts to whatever it is
  assigned or passed to as a value of that type:

  | operands | common type | rows |
  |---|---|---|
  | both Unicode (`string`, `Char`, `PChar`, `WideString`) | `string`; `WideString` only for two WideStrings | none |
  | one Unicode, one 1-byte | `WideString` beside a WideString, else `string` | the 1-byte operand: `W1057 from '<its name>' to 'string'` (`'WideString'`) |
  | two short values whose capacities sum to 254 or less (`string[N]`, `AnsiChar` as 1) | `ShortString` | none |
  | two 1-byte operands otherwise | anything short (`ShortString`, `string[N]`, `AnsiChar`, `PAnsiChar`) first becomes an `AnsiString`, silently; then the LEFT operand's type | none |
  | ... of two code pages (7.3.2; `RawByteString` meets every one) | `string` | both operands: `W1057 from '<name>' to 'string'`, the promoted one named `'AnsiString'` |
  | a Variant beside anything but a pointer | the Variant | none |
  | a `Char` beside a `PAnsiChar` | `AnsiString` | the Char: `W1058 from 'string' to 'ShortString'` |
  | a Variant beside a `PChar` / `PAnsiChar` | `AnsiString` | the Variant: `W1058 from 'Variant' to 'ShortString'`; in a concatenation a PChar too: `W1058 from 'string' to 'AnsiString'` |

  So `U := A + A2` is one row (the AnsiString value to `string`), `U := A +
  U8` two (each operand to `string`), `A := A2 + U` two (`'AnsiString' to
  'string'`, then `'string' to 'AnsiString'` with potential data loss) and
  `if A = U` one. A chain is read pair by pair, left to right. Two pointers
  compared are addresses, no text.
  **A constant operand** takes the other operand's string type and reports
  only what that cannot hold - `A + #$4E2D` is `W1062` and stays an
  AnsiString, `AC = #$100` `W1061` - with these of its own: beside an
  `AnsiChar` a plain literal makes the value a `string` with no row
  (`AC + 'ab'`, `AC + #13#10`), an AnsiChar constant a `ShortString`
  (`AC + #$E9`, `AC + AnsiChar('a')`, and two of them joined: `K1 + K2 + AC`
  for `K1 = #255`); beside a `PAnsiChar` one character makes an AnsiString
  and a longer literal a `string`; beside a short string the value is a
  ShortString while the capacity and the literal's length sum to 254 or less.
  *The sum is 254, not 255* (dcc64 / dcc32 37.0, 2026-11-30): `string[250] +
  string[4]`, `string[253] + AC` and `string[253] + 'x'` are ShortStrings,
  while `string[250] + string[5]`, `string[254] + AC`, `string[127] +
  string[128]`, `string[254] + 'x'` and `ShortString + 'x'` are AnsiStrings
  (assigned to a `string` each reports `W1057` from the type named).
  **A static array of characters as an operand** (7.3.3) has rows of its
  own - the same for `+` and for a comparison, for a named array type and
  one written in place, for a variable, a field and a field through a
  dereference (`S + P^.Buf`):

  | array of | beside | common type | rows |
  |---|---|---|---|
  | `AnsiChar` | `string`, `WideString` | that string | the array: `W1057 from 'AnsiChar' to 'string'` (`'WideString'`) |
  | `AnsiChar` | a long 1-byte string | the array is a short value (row 4 of the table above): an `AnsiString`, then the LEFT operand's type; two code pages meet in `string` with both rows, the array named `'AnsiString'` | none otherwise |
  | `AnsiChar`, of 255 elements or fewer | a short string, an `AnsiChar`, another such array | the array is a short value of its LENGTH: a `ShortString` while the two sum to 254 or less (`array[0..252] of AnsiChar` + AC), else an `AnsiString` | none |
  | `AnsiChar` | a `Char` | `AnsiString` - the array is read as its pointer | the Char: `W1058 from 'string' to 'ShortString'` |
  | `AnsiChar` | a Variant | `AnsiString` | the Variant: `W1058 from 'Variant' to 'ShortString'` |
  | `Char` | `string`, `WideString` | `string`; `WideString` beside a WideString | none |
  | `Char` | a long 1-byte string | the array narrows to an `AnsiString`, which then meets the other operand as a short value does | the array's row FIRST, whichever side it stands on: `W1058 from 'Char' to 'AnsiString'`; then the rows of the pair (`CA + U8`: also `'AnsiString' to 'string'` and `'UTF8String' to 'string'`) |
  | either | a constant of two characters or more, `''` | `string` | none - `A := Buf + 'xy'` is the value's `W1058 from 'string' to 'AnsiString'` |
  | `AnsiChar`, of 255 elements or fewer | a constant of one character (`'x'`, `#$E9`, `AnsiChar('a')`, a true constant) | a `ShortString` up to 253 elements, an `AnsiString` for 254 and 255 | none |

  So `S := S + P^.IPAddress` for a field `IPAddress: array[0..15] of
  AnsiChar` is one row (`'AnsiChar' to 'string'`), `S := Buf1 + Buf2` of two
  AnsiChar arrays one (`'ShortString' to 'string'`, the value's), `A := A +
  WBuf` of a Char array one (`'Char' to 'AnsiString'`), and a chain is read
  pair by pair like any other (`U + AA + AA`: two rows).
  Every other pair does not compile: `E2008 Incompatible types` for a
  Char array beside a short string, a `Char`, an `AnsiChar`, a Variant, a
  one-character constant or another character array (`WBuf1 + WBuf2`,
  `WBuf = 'x'`, `WBuf + ABuf`), and for an AnsiChar array of 256 elements
  or more beside anything short or a one-character constant; `E2015` for
  `+` between a zero-based array and a `PChar` / `PAnsiChar` - compared,
  the two are addresses, no text. An AnsiChar array with another low
  bound is no pointer and takes `+` with one (`A1 + PC` is a ShortString,
  `A1 + PA` an AnsiString). Two arrays compared: 8.1.1 (two Char arrays of
  one type compare, `A = A2`; joined they are E2008, `A + A2`; dcc64 37.0,
  2026-12-17). Two character CONSTANTS joined are a string constant, which
  a Char array takes (`A = AnsiChar(#$81) + AnsiChar(#$81)`, `A = 'a' +
  'b'` compile), two AnsiChar variables joined are not (`A = C + C` is
  E2008), two WideChar variables are (`A = W + W` compiles); dcc32 37.0,
  2026-12-17. dcc64 and dcc32
  37.0, 2026-11-30 (a matrix of 1,808 accepted statements, 1,101 rejected).
  **Position:** every row of an operator stands at the token after its RIGHT
  operand, where the state is read too (1.3.6): `U := A {OFF} + {ON} U2;`
  still warns.
  dcc64 and dcc32 37.0, 2026-11-28.
- Comparison is ordinal by code unit (case-sensitive); locale-aware comparison is
  an RTL concern, not a language operator.

---

## 4.8 Pointer & address operators

| | |
|---|---|
| **Introduced** | `@`/`^` Pascal; pointer math via `{$POINTERMATH}` Delphi 2009 |
| **Deprecated** | - |
| **Status** | ✅ Current |

`@` (address-of), `^` (dereference, postfix), and - under `{$POINTERMATH ON}` -
`+`/`-`/indexing on typed pointers.

**Example**

```pascal
P := @X;        // address-of
V := P^;        // dereference
Inc(P);         // steps by SizeOf(P^) on any typed pointer, no directive needed (§10.1.4)
```

**Semantics & parsing notes**

- ⚠️ `^` is **both** a prefix type-constructor (`^T` = pointer-to-T, 10.1.1) and
  a **postfix** dereference (`p^`); the position tells the two apart.
  `U^` of an untyped `Pointer` is an untyped variable, with no type of its
  own - 10.1.2.
- *The type of `@X` depends on `{$TYPEDADDRESS}`,* read where the `@`
  stands. Under the default `{$T-}` `@I` is the untyped `Pointer`: `PB :=
  @I` with `PB: PByte` compiles, and `var Z := @I; Writeln(Z^)` is `E2054
  Illegal type in Write/Writeln statement`. Under `{$T+}` it is a
  `^Integer`: `PB := @I` is `E2010 Incompatible types: 'PByte' and
  'Pointer'` (the anonymous pointer type is named `Pointer`), while `var X
  := @I` then takes `PI := X` and `X^ + 1`. dcc64 37.0, 2026-10-30.
  - *What takes it under `{$T+}`* is what takes a typed pointer of X's
    type (10.1.5), in an assignment as in a lone value parameter: `PI :=
    @I`, `PI2 := @I` (a second `^Integer`), `PI := @A[0]`, `PI :=
    @DA[0]`, `PRec := @R`, `PI := @R.Y`, `PI := @PI^`, `PChar := @S[1]`
    and `Pointer := @F` compile, while `PB := @I`, `PI := @Obj`, `PB :=
    @S[1]` and - for a typed target - `@` of a function, a procedure or a
    procedural variable (`PI := @F`, `PB := @Pr`, `PB := @PP`) are `E2010
    Incompatible types: 'PB' and 'Pointer'`; parentheses (`PB := (@I)`)
    change nothing (dcc64 37.0, 2026-11-13). How two typed pointer
    variables meet is 10.1.5's, the ranking of an `@X` argument 6.3.6's
    (*Pointers*).
  - `@` of a ROUTINE or of a procedural variable under `{$T+}` goes to
    the untyped Pointer alone as an argument (no typed pointer takes it,
    while under `{$T-}` every one does), and `Addr(X)` is the untyped
    Pointer whatever the switch; `@S[1]` of a string is a PChar there,
    `@P[1]` of a PChar a pointer reaching Pointer alone (dcc64 37.0,
    2026-11-06).
  - A member through the inferred pointer is the pointee's, by the
    implicit dereference (10.1.1): under `{$T+}`, with `R: TRec`, `var P
    := @R; P.Y := 1; P^.Y := 2;` compile and `P.Nope` / `P^.Nope` are
    `E2003 Undeclared identifier: 'Nope'`; under `{$T-}` `Q.Nope` is
    `E2018 Record, object or class type required` (dcc64 37.0,
    2026-10-30).
- ⚠️ *`@@` double address-of:* for a **procedural variable**, `@P` yields
  the routine address stored in it, while `@@P` yields the address **of the
  variable itself**. Grammatically it is just `@` applied twice (`"@"
  Factor` recursion) - no new token (`LPARAM(@@Hook)`). `@(@P)` is the same
  address as `@@P` (dcc64 37.0, 2026-09-26).
- ⚠️ *`@P` of a procedural variable is a DESIGNATOR, and parentheses make it a
  value* (dcc64 37.0, 2026-09-26): `@P := GetProcAddress(...)` assigns
  the variable and `(@P) := ...` is `E2064 Left
  side cannot be assigned to`; `F(@P)` passes the variable to a `var Pointer`
  parameter and `F((@P))` is `E2197 Constant object cannot be passed as var
  parameter`. The operand of `@` does not take parentheses either where it
  names a routine: `@(Proc)` and `@(F)` are `E2036 Variable required`,
  `@(TFoo.M)` `E2076`; of a variable, field, element or dereference they
  change nothing (`@(R.F)`, `@(A[1])`, `@(P^)` give the addresses of `@R.F`,
  `@A[1]`, `@P^`).
- ⚠️ *What `@` takes no address of* - `E2036 Variable required`. The
  operand of `@` is a position of the address family of 4.14: a variable
  (V) and a value with storage (A) have an address - `@(I)`, `@(O)`,
  `@PR^`, a typed constant `@KT` - and a value (T) has none: a literal
  (`@5`, `@'abc'`, `@nil`, `@True`), a true constant of any type, an
  enumeration value, an operator's value (`@(I + 1)`, `@-I`), a
  function's result (`@F()`); a resourcestring takes one, and an operator
  that refuses its operands is its own error alone (`@(-S)` and
  `Addr(-S)` of a string are E2015, `@(S - I)` E2010; dcc64 37.0,
  2026-12-03). What 4.14 does not decide (dcc64 37.0, 2026-12-02): `@@I`
  of a variable that is not procedural; `@Write` / `@Writeln` / `@Read` /
  `@Readln` / `@Exit` / `@Halt` (the other intrinsics are E2029 / E2008);
  `@(PP)` of a procedural variable in parentheses. A METHOD through an
  instance is a closure, no address: `@O.M`, `@O.CM` of a class method,
  `@R.M` of a record's, `@CR.CM` through a class reference, and a bare
  `@M` / `@Self.M` / `@CM` inside an instance method (`PM := @M`,
  `Take(@M)`, `Addr(O.M)`, `{$T+}` alike) - through the TYPE they compile
  (`@TC.M`, `@TC.CM`, `@TR.M`), and so does a `static` method through an
  instance (`@R.CS`). Inside a CLASS method that is no `static` one, whose
  Self is a class reference, a bare `@CM` of a class method and `@Self.CM`
  are that `E2036` too, in a routine nested in it as well, while `@SM` of
  a static one and `@TC.CM` compile; inside a `static` class method (no
  Self) `@CM` compiles, and so does, in a record's static class method,
  `@CM` of another (dcc64 37.0, 2026-12-02). Inside a class method `@M`
  of an instance method and `@CR.M` are `E2124 Instance member 'M'
  inaccessible here`. `@@PP` compiles.
- *Extent:* `@` reaches over the whole selector chain after it - `@R.F` is
  `@(R.F)`, `@A[1]` is `@(A[1])`, `@P^` is `@(P^)`.
- ⚠️ *`@` takes an INSTANCE method's address through the CLASS name, no
  instance involved* (dcc32 37.0): `P := @TBaseCF.IP;` compiles for a
  plain (non-class) method `procedure IP;` and yields the code pointer
  (assignable to `Pointer`). Outside an address-of, the same designator is
  `E2124 Instance member 'IP' inaccessible here` - the `@` context is what
  legalizes it. Tables of `@TClass.Method` entries (a hand-built vtable)
  rest on it.
- *Pointer arithmetic, comparison and `Inc` / `Dec`* - which pointer
  kinds have them, and where `{$POINTERMATH ON}` gives them - are 10.1.4's.
  What the INDEX of a pointer with pointer math is typed as:
  - ⚠️ *`P[I]` there is `(P + I)^`: its type is the POINTEE, whatever that
    is* - a scalar (`PChByte(A)[1]` is a Byte), and a RECORD as well: with
    `{$POINTERMATH ON} PRec = ^TRec`, `P[N].Fld` is a field of TRec
    (dcc64 37.0, 2026-10-08).
  - ⚠️ *A DYNAMIC array is such a pointee too; only a STATIC array is
    indexed in place of its pointer.* Over `PDA = ^TBA`, `TBA = array of
    Byte`, `PD[1]` is a TBA - `BA := PD[1]` and `B := PD[1][2]` compile, `B
    := PD[1]` is `E2010 Incompatible types: 'Byte' and 'TBA'` - and so is a
    string's pointer (`PStr[1]` is a string, `C := PStr[1]` is `E2010
    'Char' and 'string'`). Over `PSA = ^TSA`, `TSA = array[0..3] of Byte`,
    `PS[1]` is a Byte under either setting (`SA := PS[1]` is `E2010 'TSA'
    and 'Byte'`, `PS[1][2]` is `E2016`) - the implicit dereference below
    wins over the directive. Without the directive the first three are
    `E2016 Array type required`. dcc64 37.0, 2026-11-07.
  - *The character pointers* point at their character with no directive
    (7.1.6), and a helper for that character type applies to `P^` and
    `P[I]`: `P^.IsDig`, `W^.IsDig`, `A^.Code` and `P[1].IsDig` against
    `record helper for Char` / `for AnsiChar` compile (dcc64 37.0,
    2026-10-08).
- *The implicit dereference is another rule, with no directive involved:*
  for a pointer to a static array the `^` may be left out before `[`, and
  for a pointer to a record before `.` (`PLine = ^TLine; TLine =
  array[Word] of TQuad`: `P[I]` is `P^[I]` with POINTERMATH off) - 10.1.1.

---

## 4.9 Type-test & type-cast operators (`is`, `as`)

| | |
|---|---|
| **Introduced** | Delphi 1 (with classes) |
| **Deprecated** | - |
| **Status** | ✅ Current |

`is` tests an object's runtime class (Boolean); `as` performs a checked
downcast (raises on failure) or an interface query. Full treatment in
[ch.12](12-inheritance-polymorphism.md) §12.4.1 (classes) and
[ch.14](14-interfaces.md) §14.5.1 (interfaces).

**Example**

```pascal
if Obj is TButton then
  (Obj as TButton).Caption := 'OK';
```

**Semantics & parsing notes**

- `is` is relational-level; `as` is multiplicative-level (§B.7).
- *The operands* are class or interface references, checked at compile
  time and at run time. What each side may be and what is refused - two
  unrelated classes, a class-reference value on the left, `nil` - is
  12.4.1's; an interface on either side, the right of `is` included, is
  14.5.1's.
- ⚠️ *The right operand of `is` may be any CLASS-REFERENCE EXPRESSION, not
  only a type name* (dcc32 37.0): with `CV: TPlainClass` (a `class of`
  variable) and `function GC: TPlainClass`, both `Obj is CV` and `Obj is GC`
  compile - the test is then against the class the expression yields at run
  time (`if FModel is DefineModelClass then`, where `DefineModelClass` is a
  virtual CLASS FUNCTION returning a metaclass). The right operand is an expression, of
  which a type name is one form.
- ⚠️ *A TYPE NAME on the right of `is` is taken alone, and the result goes
  on* (dcc64 37.0, 2026-09-26). The precedence table says `O is TFoo and C`
  is `O is (TFoo and C)`; dcc compiles it as **`(O is TFoo) and C`** (`if
  Obj is TFoo and (...) then`). The type name - a class, an alias of one, a
  metaclass type, qualified (`System.TObject`, `TFoo.TInner`), generic
  (`TBox<Integer>`, `TBox<Integer>.TInner`), `&`-escaped - ends the right
  operand, and the `is` result then continues as the LEFT operand of the
  multiplicative and additive operators that follow: `O is TFoo or C and D`
  is `(O is TFoo) or (C and D)`, `O is TFoo + 1` is `(O is TFoo) + 1`
  (`E2008`), `O is TFoo and C = D` is `((O is TFoo) and C) = D` (with `O` no
  TFoo, `C` True and `D` False it is True, where `(O is TFoo) and (C = D)`
  would be False); `is not` alike. Any other right operand follows the
  table: with a metaclass variable `CV`, a function `GC`, an element `A[0]`,
  `ClassType`, a typed constant, a cast `TFooClass(CV)` or even a
  PARENTHESIZED type name `(TFoo)`, `O is X and C` is `O is (X and C)` -
  `E2015`, while `O is X` alone compiles for each. The LEFT operand is never
  affected: `C and O is TFoo` is `(C and O) is TFoo` (`E2015`), and `in` has
  no such rule (4.6).
- ⚠️ *The table's grouping on the right of `is` also COMPILES* where an
  overloaded operator yields a class reference (dcc64 37.0,
  2026-09-26): with `R: TRec` and `class operator LogicalAnd(const A: TRec;
  B: Boolean): TClass`, `O is R and C` is `O is (R and C)` and compiles
  (`O is R` alone is `E2015`); so do `O is R + 1` over an `Add` operator,
  `O is GetRec and C` (a parameterless function returning a TRec), `O is (R)
  and C` and `O is RA[0] and C`.
  - *Parsing:* the right operand of `is` is read as a FACTOR.
    When that factor is NAME-SHAPED - an identifier, a dotted chain, type
    arguments - take it for the type name: build the `is` node, then
    continue the term and simple-expression loops with it as their left
    operand. Any other factor (a parenthesis, a call, an index, a literal)
    is a value: continue ITS term and simple-expression loops as the right
    operand, the table's grouping. That is exact on valid code but for one
    shape the syntax cannot tell apart: a name-shaped VALUE whose overloaded
    operator yields a class reference (`O is R and C` above) - telling a
    type name from a value takes name resolution.

### 4.9.1 `is not` operator

| | |
|---|---|
| **Introduced** | 13.0 Florence (2025) |
| **Deprecated** | - |
| **Status** | ✅ Current |

Negated type test - `X is not T` ≡ `not (X is T)`, but reads better and avoids the
precedence parentheses.

**Example**

```pascal
if Obj is not TButton then Exit;
```

**Semantics & parsing notes**

- Parsed as the `is`+`not` token pair at relational level (no new token, §B.4.1).
- ⚠️ §4.9's type-name rule holds here too: `O is not TFoo and C` is `(O is not
  TFoo) and C` (dcc64 37.0, 2026-09-26).
- *A left operand `as` does not take* is the row before the value is
  assigned: `B := P as TObject` for an untyped Pointer P and a Boolean B is
  `E2015`, not an E2010 for the assignment (dcc64 37.0, 2026-12-16).
- A second `not` is a unary `not` over the type name: `O is not not
  TObject` is `E2015` at `is`. dcc64 37.0, 2026-12-16.
- *AST:* `BinaryOp { op: isNot, left, right }` - one node for the compound
  relational operator of B.9 (`not in` alike: `op: notIn`), not a `UnaryOp`
  over an `is`.

---

## 4.10 Type casts

| | |
|---|---|
| **Introduced** | Pascal/D1 |
| **Deprecated** | - |
| **Status** | ✅ Current |

`TypeName(Expr)` - a value cast (a conversion, or a reinterpretation of the
operand's bits) or, over a variable of the same size, a variable cast.

**Grammar**

```ebnf
TypeCast = CastType "(" Expression ")" ;
CastType = TypeName | "string" | "file" ;   (* TypeName: B.11 - qualified, nested, generic *)
(* In the shared grammar a cast is no Factor of its own: the TypeName form
   is a Designator - a name and a call Selector, a cast because the name is
   a type's - and the `string` / `file` forms are the Designator head B.8
   writes out (B.9, "Cast vs. call"). TypeCast names the construct here.
   A cast is a designator head and takes selectors like a name (B.8):
   string(P)[1], TFoo(Obj).Bar, TList<Integer>(Obj).Count, PRec(P)^.X.
   No other type syntax is a cast: ^TRec(P) is E2029, array[0..3] of Byte(I)
   E2029. *)
```

**Example**

```pascal
B := Byte(I);
Ch := Char(65);
Btn := TButton(Sender);     // unchecked reference cast
```

**Semantics & parsing notes**

- ⚠️ *Cast vs. call ambiguity:* `Foo(x)` is a **type cast** iff `Foo` names a type,
  otherwise a **call**. The parser cannot tell syntactically - defer to symbol
  resolution.
- *The head:* the type is a type name - qualified (`System.Integer(X)`),
  nested or instantiated (`TList<Integer>(Obj)`) - or one of the reserved
  words `string` and `file`; the cast then takes selectors as any designator
  does (`string(P)[1]`, `TFoo(Obj).X := 1`). dcc64 37.0, 2026-11-29.
- *Two kinds.* A **variable cast** is a cast applied to a variable, to a
  type of the SAME size, where no conversion is involved; it is itself a
  variable (class V of 4.14) - it stands on the left of `:=`, takes a
  field or an index that is assigned (`TRec4(I).A := 1`, `TRec4(Arr4).A
  := 1`, `TRec8(D).A := 1`), and is passed to a `var` parameter
  (`VP(Cardinal(I))` and `VP(Cardinal(Rec4))` for `var X: Cardinal`).
  Every other cast is a **value cast**, and no variable: of an expression
  (`VP(Cardinal(I + 1))`) or to a type of another size (`VB(Byte(I))` for
  `var X: Byte`, `VP(Cardinal(B))`). dcc64 / dcc32 37.0, 2026-11-29. A
  cast never raises its operand's class: a same-size cast keeps it, a
  narrowing cast of a variable is a value with storage, every other cast
  a value, and each position answers by the tables of 4.14 (`E2064` on
  the left of `:=`, `E2197` for `var`).
- *What a value cast accepts: three tests in order, and `E2089 Invalid
  typecast` when none holds* (dcc64 and dcc32 37.0, 2026-12-21: every pair
  of 58 types, the operand a variable and a function's result; the same
  on both targets but for the sizes):
  1. *A conversion exists.* An integer to a real (`Double(I)`,
     `Single(I)`, `Extended(I64)`, `Currency(I)`); a real to a real
     (`Single(D)`, `Double(Sg)`, `Double(Ex)`, `Currency(D)`,
     `Double(Cu)`); a character, a string of any kind, a static array of
     characters or a character pointer to a string type, long or short
     (`string(C)`, `string(AC)`, `WideString(C)`, `ShortString(C)`,
     `ShortString(S)`, `string(SS)`, `AnsiString(SS)`, `string(A)`); a
     string, long or short, to a character pointer (`PChar(S)`,
     `PChar(SS)`, `PAnsiChar(SS)`, `PWideChar(SS)`); a Variant by its
     rows below. The value converts.
  2. *Both are scalars* - an integer, a character, a Boolean, an
     enumeration, a pointer, a class reference, an object or a dynamic
     array: accepted whatever the two sizes, the bits cut or extended.
     `Byte(I)`, `Int64(I)`, `TE(I)`, `Integer(E)`, `Boolean(I)`,
     `Char(I)`, `Char(E)`, `TE(Bo)`, `Pointer(I)`, `PInteger(I)`,
     `Integer(P)` and `Integer(Obj)` (the low 32 bits on Win64),
     `NativeInt(P)`, `TObject(P)`, `TObject(I)`, `TFoo(Obj)`,
     `PInteger(Obj)`, `TClass(P)`, `Pointer(Cls)`, `Pointer(DynArr)`,
     `TArray<Integer>(P)`, `NativeInt(Cls)`, `Byte(DynArr)`. A procedural
     type (a `procedure` or `function` type; no method pointer, no
     `reference to`) is a TARGET of every scalar too: `TProc0(P)`,
     `TProc0(I)`, `TProc0(B)` of a Byte, `TProc0(Ch)`, `TProc0(Obj)`.
  3. *The two types have the SAME size*, whatever their kinds - a record, a
     static array, a set, a short string, a long string, an interface, a
     real, a `reference to` type, a method pointer: the bits are
     reinterpreted, an expression's too. `TRec4(I)`, `Integer(Rec4)`,
     `TRec4(I + 1)`, `TRec8(I64)`, `Int64(Rec8)`, `Int64(Arr8)`,
     `TArr4(I)`, `TArr8(Rec8)`, `TRec8(D)`, `Double(Rec8)`, `TRec4(Sg)`,
     `Byte(S8)` and `TS8(B)` of a `set of 0..7`, `TA256(SS)` of a
     ShortString, `Integer(S3)` and `Single(S3)` of a `string[3]`;
     `NativeInt(S)`, `Int64(S)`, `UInt64(II)` and `string(I64)` on Win64,
     `Integer(S)` on Win32; `Pointer(S)`, `string(P)`, `TObject(S)`,
     `TClass(S)`, `string(II)`, `TRec8(S)`, `TS64(S)`, `Pointer(Rec8)`,
     `string(Rec8)`, `Currency(S64)` of a `set of 0..63`; `Double(S)`,
     `Currency(S)`, `Double(P)`, `Double(Obj)`, `Pointer(D)` on Win64;
     `Single(LB)` of a LongBool, `LongBool(Sg)`, `TE4(Sg)` and
     `Single(E4)` of a 4-byte enumeration; `TRef(P)` of a `reference to`
     type, `TRec16(M)` and `TMeth(Rec16)` of a method pointer on Win64.
     ONE pair is refused at equal sizes: a real to an INTEGER type, a
     subrange of one included (next bullets) - `Integer(Sg)`,
     `Cardinal(Sg)`, `Int64(D)`, `Int64(Cu)`.

  Whatever passes none of them is `E2089`: `Integer(S)`, `Byte(SA)`,
  `Cardinal(S)`, `Char(S)`, `AnsiChar(S)`, `Boolean(S)`, `LongBool(S)`,
  `TE(S)`, `Integer(II)`, `string(I)`, `string(B)`, `AnsiString(I)`,
  `string(Bo)`, `string(E)`, `IInterface(I)` on Win64; `Single(S)`,
  `Single(II)`, `Single(P)`, `Single(Obj)` there, `Extended(S)` on
  Win32; `Double(C)`, `Double(AC)`, `Single(E)` of a 1-byte enumeration,
  `Currency(Bo)`, `Double(BB)`, `Double(LB)`, `Boolean(D)`, `Char(D)`;
  `Integer(SS)`, `Word(SS)`, `Char(SS)`, `AnsiChar(SS)`, `Boolean(SS)`,
  `Double(SS)`, `Currency(SS)`, `Pointer(SS)`, `TObject(SS)`,
  `TClass(SS)` of a 256-byte ShortString, `ShortString(I)`,
  `ShortString(D)`, `ShortString(P)`; `TRec4(Rec8)`, `TRec4(I64)`,
  `TArr4(Arr8)`, `Byte(Rec8)`, `TRec8(Arr4).A`, `Byte(St)` and
  `Integer(St)` of a `set of Byte`, `Word(S8)`, `TS8(I)`, `TS8(C)`,
  `TRec8(C)`, `TRec8(Bo)`, `TArr8(I)`, `string(Rec4)`, `Pointer(Rec4)`,
  `TS8(S)`, `TA256(S)`; a method pointer against `Pointer`, both ways
  (`TMeth(P)`, `Pointer(M)`: two pointers wide); `TRef(I)` of an Integer
  on Win64. dcc64 / dcc32 37.0, 2026-11-29 for the examples.

  What the three tests do not decide:

  | source -> target | result |
  |---|---|
  | a Variant -> | a character, a pointer, an object or a class reference `E2089` (`Char(V)`, `AnsiChar(V)`, `WideChar(V)`, `Pointer(V)`, `PChar(V)`, `PAnsiChar(V)`, `TObject(V)`, `TClass(V)`); a record, static array or set by its size (24 bytes on Win64: `TR24(V)` compiles, `TR8(V)`, `TS8(V)`, `TS64(V)`, `TA8(V)` are E2089); an integer, a Boolean, an enumeration, a real, a string or an interface converts (`Integer(V)`, `Boolean(V)`, `TE(V)`, `Single(V)`, `Currency(V)`, `string(V)`, `IInterface(V)`). dcc64 / dcc32 37.0, 2026-11-29 |
  | -> a Variant | `E2089` from a pointer, an object or a class reference (`Variant(P)`, `Variant(PC)` of a PChar, `Variant(O)`, `Variant(C)` of a TClass, `OleVariant(O)`) and from a record, static array or set of another size (`Variant(R4)`, `Variant(A16)`, `Variant(S)` of a `set of Byte` on Win64); a dynamic array, an interface, a character and an enumeration convert (`Variant(D)`, `Variant(II)`, `Variant(Ch)`, `Variant(E)`). dcc64 37.0, 2026-12-11 |
  | a procedural VARIABLE named as the operand - a `procedure` variable, a method pointer, a `reference to` variable | where it cannot be called (below) it goes only to a procedural type or a `reference to` type (`TRef(F)`, `TProc0(R)`, `TProc0(M)`; a method pointer to `TProc0` and its own type alone) and to a record, static array, set or short string of its size (`TRec8(F)`, `TRec8(R)`, `TRec16(M)` on Win64); to a scalar, a string, an interface or a real it is `E2089` at equal sizes too: `Pointer(F)`, `Int64(F)`, `Pointer(R)` on Win64, and on Win32, where a method pointer is 8 bytes, `Int64(M)`, `UInt64(M)`, `Double(M)`, `Currency(M)`, `Comp(M)`. The other way the size rule holds (`TMeth(I64)`, `TMeth(D)` compile on Win32). dcc64 / dcc32 37.0, 2026-12-21 |
  | a procedural value that is a call's RESULT (`T(FP())`) | a pointer-sized scalar by the three tests: `Int64(FP())`, `Integer(FP())`, `string(FP())` compile. A method-pointer result cast to an integer narrower than itself ends in `F2084 Internal Error`. dcc64 / dcc32 37.0, 2026-12-21 |
  | an interface | 14.5.1 |

  A procedural operand is called first where it can be (6.6.1): `Pointer(G)`
  and `Integer(G)` of a `G: function: Integer` cast the RESULT, `Pointer(F)`
  of a `procedure` variable and `Pointer(R)` of a `reference to procedure`
  are `E2089` (there is no result); `Pointer(@F)` and `Pointer(@Proc)` are
  the addresses.
- ⚠️ A variable cast needs a type of the SAME size as the variable:
  `Cardinal(I)`, `Integer(C)`, `SmallInt(W)`, `Byte(Bo)` (a Boolean) compile
  on the left of `:=`, while `Byte(I) := 1`, `Word(I) := 1`, `Integer(I64)
  := 1` and `Int64(I) := 1` are `E2064 Left side cannot be assigned to`;
  `Int64(D) := 1` over a Double is `E2089 Invalid typecast`, and `Double(I64)
  := 1.5` `E2064` - an integer to a real type is a conversion, never a
  variable cast. dcc64 37.0, 2026-10-31; the last 2026-11-29. The rule
  holds over the pointer-sized kinds too, so it follows the platform:
  `Pointer(NI)` of a NativeInt, `NativeInt(P)`, `TObject(P)`, `Pointer(O)`
  of an object and `Pointer(S)` of a string compile, `Pointer(I)` of an
  Integer is E2064 on Win64. A cast of what is no variable is no variable
  (4.14), and `Inc` / `Dec` take the same casts (`Inc(Cardinal(I))`
  compiles, `Inc(Byte(I))` is E2064; 6.2.3). dcc64 37.0, 2026-12-02. A real to a real on the left
  is a variable cast between the SAME type only, whatever the sizes:
  `Currency(D)`, `Double(Cu)`, `Comp(D)`, `Double(Cm)`, `Comp(Cu)` and
  `Currency(Cm)` are `E2064`; `Double(D)`, `TD(D)` and `Double(T)` of a
  `TD = type Double` and `Extended(D)` / `Double(E)` on Win64 (one type
  there, 2.3.1) compile, the last two `E2064` on Win32. `Real` is `Double`
  (`Real(D)`, `Double(R)` compile, `Real(R48)` and `Real48(R)` are
  `E2064`) except under `{$REALCOMPATIBILITY ON}` (next bullet). A record
  of another size is `E2089` on the left too (`Integer(R) := 1` of a
  16-byte record). dcc64 and dcc32 37.0, 2026-12-02.
- ⚠️ *Sizes the declarations do not show.* Every size rule above compares
  the layout dcc gives, and three inputs of it sit outside the field list
  (dcc64 and dcc32 37.0, 2026-12-02):
  - `[Align(N)]` on a RECORD type raises its alignment, and its size rounds
    up to it: `[Align(16)] TRA = record A: Integer; end` is 16 bytes
    (`TA16(R)` and `TRA(A16)` compile, `TA4(R)`, `Integer(R)` are
    `E2089`), `[Align(8)]` over the same is 8 (`Int64(R)`, `TR(I64)`
    compile); a smaller N changes nothing (`[Align(2)]` leaves it 4), a
    record holding one - as a field or an array element - grows with it
    (`record X: TRA end` and `array[0..0] of TRA` are 16), and on a FIELD
    it aligns that field (`record [Align(8)] A: Integer; end` is 8). On an
    array type it is ignored: `[Align(8)] TA = array[0..3] of Byte` stays
    4 bytes (`Integer(A)` compiles, `TA8(A)` is `E2089`).
  - `{$REALCOMPATIBILITY ON}` where a variable is declared makes its
    `Real` the 6-byte Real48: `TA6(R)` compiles and `TA8(R)` is `E2089`,
    `Real(R48) := 1.5` and `Real48(R) := 2.5` compile while `Double(R)`
    and `Real(D)` are `E2064`; a `Real` declared after `{$REALCOMPATIBILITY
    OFF}` is `Double` again (`Double(R2) := 1` compiles beside `Double(R)
    := 1` `E2064`).
  - A variable of a type written in place counts by its size as one of a
    named type: `Byte(T)` of a `T: set of 0..15` (2 bytes) and `Word(U)`
    of a `U: set of Byte` are `E2089`, `Byte(S)` of a `set of 0..7`
    compiles; so does an in-place record or array. A static array of
    characters converts to a string (`string(A)`, `ShortString(A)`), and
    to anything else it is a block by its size: `PChar(A)` of an
    `array[0..9] of Char` (20 bytes) is `E2089` on Win64, of an
    `array[0..3] of Char` (8 bytes) it compiles; the other way `TC20(S)`
    of a string is `E2089`. dcc64 37.0, 2026-12-17.
  - `{$A}` / `{$ALIGN}` and `packed` cap the field alignment (9.1.2):
    `{$A4} TR = record B: Byte; D: Double; end` is 12 bytes. `{$OLDTYPELAYOUT
    ON}` changes no record size: Byte followed by Double, Extended, Int64,
    Currency, Pointer, Comp, Real48, a Variant, a set, a nested record, a
    variant part, an `object` and an array of such records measure the same
    either way on both targets.
- *Numeric casts go one way:* an integer to a real type converts (`Double(I)`
  compiles), a real to an integer type is `E2089 Invalid typecast`
  (`Integer(D)` - use `Trunc`/`Round`). An integer cast of an out-of-range
  CONSTANT truncates silently - `B := Byte(300)` compiles with no E1012
  (2.6.2). dcc64 and dcc32 37.0, 2026-10-30. Every value cast of a
  real to an INTEGER type is that E2089, whatever the sizes: `Int64(D)` of
  a Double, `Integer(Sg)` of a Single, `Int64(Cu)` of a Currency,
  `Int64(Cm)` of a Comp, `Byte(1.5)` (dcc64 37.0, 2026-11-21). To a
  Boolean, a character or an enumeration a real goes by the size test
  alone: `Boolean(D)`, `Char(D)` and `TE(D)` of a 1-byte enumeration are
  E2089, `LongBool(Sg)` and `TE4(Sg)` compile (dcc64 / dcc32 37.0,
  2026-12-21).
- ⚠️ *A cast of a constant is a constant* (`const X = Byte(300)`,
  `Pointer(0)`, `TObj(nil)` compile) - but a string or character constant
  cast to a pointer type is an address, `PChar('abc')` and `PChar(KC)` are
  E2026 - and it is a value of the cast's TYPE where a constant would be read
  by its value: `F(Integer(5))` takes `F(X: Integer)` beside `F(X:
  ShortInt)`, `[Integer(5)]` takes `TArray<Integer>` over `array of const`
  (3.2.1; dcc64 37.0, 2026-11-02).
- ⚠️ *A literal cast to a string or a record.* An integer or real literal
  cast to a string type is `E2089` (`string(5)`, `TS(5)` of a `TS = type
  string`, `SS(5)` of a ShortString alias, `ShortString(1.5)`); a
  character or string literal converts. ANY literal cast to a record is
  `E2089`, of the record's size too (`TR4(5)` and `TR4(-5)` for a 4-byte
  record, `TR1('a')`, `TR4(#65)`), unless the record declares an
  `Implicit` or `Explicit` operator taking the literal's kind: `TV(5)`
  with `Implicit(A: Integer): TV` compiles while `TV('a')` beside it is
  `E2089`, `TD(5)` with `Implicit(A: Double)` and `TW('a')` with
  `Explicit(A: string)` compile. `AnsiString(65001)` in a type
  declaration is the code-page string type (7.1.2), no cast; in a
  variable's type (`var S: AnsiString(437)`) it is `E2029 ';' expected but
  '(' found`, no cast either - a position that takes a type name alone
  (6.2.6, 7.1.2). dcc64 37.0, 2026-12-17.
- *Casts between pointers and whole numbers, and their warnings* - all three
  off by default (dcc64 and dcc32 37.0, 2026-11-29):
  - `W1076 Typecasting between pointer and narrower integer types: from
    '%s' to '%s'` (`POINTER_CAST_NARROWER`): a pointer (typed or not,
    `PChar`), a class instance, a class reference or a dynamic array cast to
    an ordinal NARROWER than a pointer, or such an ordinal cast to one of
    them - on Win64 anything under 8 bytes (`Integer(P)`, `Pointer(I)`,
    `TObject(I)`, `Char(P)`, an enumeration), on Win32 anything under 4
    (`Word(P)`, `Pointer(B)`).
  - `W1077 Typecasting between pointer and 32-bit integer types can cause
    problems on 64-bit target: from '%s' to '%s'`
    (`POINTER_CAST_MIGRATION`): the same with a 4-byte ordinal on a 32-bit
    target - `Integer(P)`, `Pointer(Cardinal)`, and `NativeInt(P)` there
    (named `Integer`). Never on Win64, where the 4-byte ones are W1076's
    and the 8-byte ones nothing.
  - `W1048 Unsafe typecast of '%s' to '%s'` (`UNSAFE_CAST`): a class
    INSTANCE cast to or from a pointer (`Pointer(O)`, `TObject(P)`,
    `PInteger(O)`), a class reference (`TClass(O)`, `TObject(CR)`) or a
    whole number of a pointer's size (`NativeInt(O)`; `Int64(O)` on Win64,
    `Integer(O)` on Win32 - beside its W1077 there). A cast between two
    classes of one line of descent, a class reference against a pointer,
    an interface and a string are silent; a cast to an UNRELATED class is
    reported (`TStrings(Foo)`). The same message is given where no cast of
    these kinds is written: a class instance passed or assigned where a
    `Pointer` is taken (`List.Add(Obj)`: `'TObj' to 'Pointer'`), a cast to
    a record type (`TVarData(V)`, `TMethod(Event)`, `LongRec(I)`), a cast
    of an untyped parameter or `P^` (`'procedure, untyped pointer or
    untyped parameter' to 'T'`).
    This message names a type with its UNIT, by the rule of 2.6.4 that
    E2010 follows too, when the type is declared
    in another unit than the one compiled and than System -
    `'Pointer' to 'System.Classes.TStrings'`, `'UnitA.TFoo' to 'Pointer'`,
    the unit's name as its heading spells it, an alias named by what it
    stands for - and a nested type through its owner (`'TOuter.TInner'`,
    `'UnitA.TFoo.TNest'`); a type of the compiled unit, a System type
    (`TObject`, `TClass`) and a builtin stay bare, and so does a generic
    instance, whatever unit declares the generic (`'TGen<Integer>'`,
    `'TList<string>'`, `'TDictionary<Integer,string>'` - the arguments with
    no space). W1076 and W1077 name the same types with no unit, a nested
    one still through its owner (`from 'Integer' to 'TFoo'`, `'TFoo.TNest'`,
    a nested pointer type `'TOwn.PRec'`). An operator's value is
    `'Integer'` or `'Int64'` here by its size, signed or not (`TObject(Ca +
    1)` with a Cardinal on Win32: `'Integer'`; `TObject(U64 + 1)` on Win64:
    `'Int64'`), where W1076 / W1077 say `'signed 32-bit integer'` /
    `'unsigned 32-bit integer'`; `not X` is no operator's value in any of
    the three - it is named by the type of X (`TObject(not Ca)`:
    `'Cardinal'`).
  - *An enumeration* has the size its values need (1, 2 or 4 bytes), raised
    to the `{$Z}` / `{$MINENUMSIZE}` state at its declaration (2.2.4), and
    that size chooses the message: on Win32 `TE(P)` and `Pointer(E)` are
    W1076 for a 1- or 2-byte enumeration and W1077 for a 4-byte one (`{$Z4}`
    before the type, a value above 65535), and a 4-byte one against a class
    is W1048 beside its W1077 (`TObject(E4)`: `'TE4' to 'TObject'`); on
    Win64 every enumeration is narrower than a pointer (W1076). A SUBRANGE
    of an enumeration has the size its own bounds need - neither `{$Z}`
    where it is declared nor its base's size reaches it (`{$Z4} TSub =
    a1..b1` and a subrange of a 4-byte enumeration are W1076 on Win32).
  - *A class's NAME as the value* (`NativeInt(TFoo)`, `Integer(TOwn.TIn)`,
    `Integer(TGen<Integer>)`) is a class reference, named `'class of
    TFoo'` (`'class of TOwn.TIn'`, `'class of TGen<Integer>'`): W1076 /
    W1077 against an ordinal by the ordinal's size, nothing against a
    pointer or a class reference (`Pointer(TFoo)`, `TClass(TFoo)`), and
    W1048 against a class - there with the class's unit inside the name
    (`TObject(TFoo)`: `'class of UnitA.TFoo' to 'TObject'`). `Self` in a
    CLASS method is the same class reference (`Integer(Self)`: `'class of
    TOwn'`); in an instance method it is the instance (`Pointer(Self)`:
    W1048 `'TOwn' to 'Pointer'`).
  - *A cast written through an instantiation* (`TArray<Integer>(I)`,
    `TGen<Integer>(P)`, `TList<string>(I)`) is judged as the cast to that
    type: W1076 / W1077 for the dynamic array and the class against a
    narrower ordinal, W1048 for the class.
  A constant is none of them (`Pointer(1)`, `Integer(nil)`, `TObject(0)`),
  nor is `Boolean(P)`. The names in the messages: a builtin integer by its
  size and sign (`NativeInt` is `Int64` or `Integer`, `LongWord`
  `Cardinal`), `PChar` as `PWideChar`, a distinct type, an enumeration and a
  subrange by their own name, an operator's value by what it computes in
  (`Pointer(I + 1)`: `'signed 32-bit integer'`). The row stands at the token
  after the cast and the setting is read there: `Integer(P) {OFF} ; {ON}` is
  silent. dcc64 and dcc32 37.0, 2026-11-30 for the enumeration sizes, the
  class's name, `Self`, the instantiations and `not`.
- *String casts and their warnings.* A cast between the string classes of
  7.3.2 is the conversion made explicit, and reports nothing unless asked:
  `EXPLICIT_STRING_CAST` (W1059) and `EXPLICIT_STRING_CAST_LOSS` (W1060) are
  off by default. With them on, the cast's own matrix - narrower than the
  implicit one:

  | cast | of | row |
  |---|---|---|
  | `string(X)`, `WideString(X)` | a long or short 1-byte string, `AnsiChar`, `PAnsiChar` | `W1059 Explicit string cast from '<source>' to 'string'` |
  | `AnsiString(X)`, a `type AnsiString(N)`, `RawByteString(X)` | `string`, `WideString`, `Char`, `PChar`, a Variant | `W1060 Explicit string cast with potential data loss from '<source>' to '<the type>'` |
  | `UTF8String(X)` | the same | `W1059` - UTF-8 loses nothing |
  | `ShortString(X)`, `TS5(X)` | the same (a `PChar` too, silent when implicit) | `W1060`, the type named as written (`'TS5'`) |
  | `Variant(X)`, `OleVariant(X)` | a 1-byte string, `AnsiChar` | `W1059 ... to 'Variant'` |
  | a 1-byte string type | another 1-byte string, whatever the code pages | silent - a cast re-labels, it does not convert |
  | any | a static array of characters | silent |

  The value of a cast is of the cast's type and converts on as one:
  `A := UTF8String(A2)` is the implicit pair of 7.3.2 (`'UTF8String' to
  'string'`, `'string' to 'AnsiString'`). A cast of a CONSTANT is a
  constant: `AnsiString(#$4E2D)` is `W1062` alone.
  `W1044 Suspicious typecast of <source> to <pointer>` (names unquoted) is
  a string cast to the pointer of the OTHER character width: `PChar(X)` of a
  long 1-byte string (`AnsiString`, a code-page string, `RawByteString`,
  `UTF8String`: `... of TCy to PWideChar`), `PAnsiChar(X)` of a `string` or
  a `WideString` - an operator's value too (`PAnsiChar(U + U2)`). Silent:
  a short string either way, the matching width, a pointer, `Pointer(S)`,
  a constant. All three are reported at the token after the cast's `)`,
  where the state is read (1.3.6). dcc64 and dcc32 37.0, 2026-11-28.
- *A type name is read as a cast's head, and a cast has one argument*
  (dcc64 37.0, 2026-12-11). The name of a type that is no class and no
  interface - an ordinal, a real, a string, a record, an array, a set, a
  pointer, a procedural type, a class-reference type, an `object`, a file,
  `Variant`, an alias or a distinct type of any of them - written where a
  value is read is `E2029 '(' expected but X found`, X the token after the
  name as dcc quotes it: `I := T;` (`';'`), `T := 1` (`':='`), `B := T = T`
  (`'='`), `T + 1` (`'+'`), `(T)` (`')'`), `@T`, `P(T)` and `Ord(T)`,
  `Length(T)`, `Succ(T)`, `Assigned(T)` (`')'`), `T;` as a statement, `if T
  then` (`'THEN'`), `with TRec do` (`'DO'`), `const C = T;`, an attribute
  class's argument (`[TC(Integer)]`, `[TI(TR)]`; a dropped attribute's
  arguments are not read, 19.3.7; dcc64 37.0, 2026-12-18). One row a
  statement: dcc reads on as a cast, and the rows after it are its recovery
  (`T + 1 = T`, the next line's `E2066` / `E2036` / `E2014`). Not an error:
  a class name (a class reference, `E2010` against another type), an
  interface name (its GUID; `E2232` without one), the right side of `is` /
  `as` (`E2015` for these types), a type assigned to a `type of` variable
  (15.2.2), and an argument of the intrinsics that take a type (4.11). The
  parentheses take one expression: `T()` is `E2029 Expression expected but
  ')' found`, `T(A, B)` `E2029 ')' expected but ',' found` at the comma -
  a class's cast too (`TObject(X, Y)`).
- *AST:* `TypeCastExpr { targetType, expr }`.

---

## 4.11 Compiler-intrinsic quasi-operators

| | |
|---|---|
| **Introduced** | Pascal (pre-1995); `Default` 2009; `GetTypeKind`, `IsManagedType`, `HasWeakRef`, `IsConstValue` XE7 |
| **Deprecated** | - |
| **Status** | ✅ Current |

Built-in routines treated specially by the compiler (some accept **types** as
arguments, which ordinary functions cannot); their argument grammar differs
from that of a normal call.

> The **complete intrinsic catalog** (grouped by argument form, with
> version tags) is
> [Appendix B §B.4.3](B-lexical-grammar.md#the-complete-intrinsic-catalog).
> This section covers only the grammar-relevant forms.

**Examples & forms**

```pascal
Inc(X);  Dec(X, 2);            // mutate ordinal/pointer in place
Length(S);  SetLength(A, 10);  // dynamic length
SizeOf(TRec);                  // takes a TYPE
Default(TMyRecord);            // zero value of a TYPE (2009+)
Ord(c);  Chr(n);  Pred(x);  Succ(x);
Low(A);  High(A);              // bounds; accept type or value
Assigned(P);  Addr(X);
TypeInfo(TMyEnum);             // takes a TYPE -> PTypeInfo
```

**Semantics & parsing notes**

- ⚠️ *Type-or-value arguments:* these intrinsics accept a **type** where the
  grammar otherwise expects an expression - a type name, or a reserved-word
  type (`SizeOf(string)`, `SizeOf(file)`, `TypeInfo(string)`): the
  argument is read as a `TypeRef` there, and the name binds to the type.
  Which of them take a value as well (dcc64 / dcc32 37.0, 2026-11-29):

  | intrinsic | a type | a value |
  |---|---|---|
  | `SizeOf`, `GetTypeKind`, `IsManagedType`, `HasWeakRef` | yes | a designator - a variable, a field (`SizeOf(R.X)`), a call (`SizeOf(F)`, `SizeOf(F())`: the result's type, nothing is called), a parenthesised one (`SizeOf((I))`), a literal (`SizeOf(5)`, `GetTypeKind(5)`); an operator expression is the E2029 of the next bullet (`GetTypeKind(I + 1)`, `IsManagedType(I + 1)`) |
  | `Low`, `High` | an ordinal, array or short-string type (4.11.4; `High(TRec)` is `E2008`) | the same designators (`High(I)`, `High(A)`, `High(5)`); `High(I + 1)` is that E2029 |
  | `TypeInfo`, `TypeHandle` | yes | no: `E2133 TYPEINFO standard function expects a type identifier` for both |
  | `Default` | yes | no: `E2537 DEFAULT standard function expects a type identifier` |
  | `IsConstValue` | no: `IsConstValue(TRec)` is `E2029 '(' expected but ')' found` | any expression (`IsConstValue(I + 1)`) |
  | `Length` | no: `Length(TRec)` is that E2029 | a string or an array |

  `New` and `Dispose` take a pointer type in the function form (`P :=
  New(PRec)`). Every other intrinsic reads a type name as a cast's head
  (4.10): `Succ(Integer)`, `Assigned(TRec)`, `Initialize(TRec)` are `E2029
  '(' expected but ')' found`.
- *The designator of the type-taking intrinsics:* `SizeOf`, `TypeInfo`,
  `TypeHandle`, `Default`, `High`, `Low`, `GetTypeKind`, `IsManagedType`,
  `HasWeakRef`, `NameOf` and `TypeOf` read a designator (or a type) and
  then expect `)`: a binary operator after it is `E2029 ')' expected but
  'op' found` at the operator, whatever the operand (`SizeOf(I + 1)`,
  `TypeInfo(1 + 2)`, `High(I * 2 + 1)` at the `*`, `SizeOf(B and B)` at
  `'AND'`, `Default(I < 1)`, `SizeOf(I in [1])`, `SizeOf(Integer + 1)`).
  A parenthesis or a prefix operator first (`SizeOf((I + 1))`, `SizeOf(-I)`,
  `SizeOf(not B)`) is an expression: accepted by `SizeOf` and the like,
  `E2133` / `E2537` / `E2019` / `E2372` for the others. dcc64 37.0,
  2026-12-11.
- *An intrinsic is no value:* one that takes an argument cannot be named
  without its parentheses - `E2029 '(' expected but X found` at the token
  after it, as a statement (`New;`, `Str;`), a value (`I := SizeOf;`, `if
  Assigned then`), an argument (`P(Abs)`, `SizeOf(Abs)`) or under `@`
  (`@Concat`). Every intrinsic of B.4.3 that takes an argument, but
  `Write` / `Read` (a bare statement compiles) and `Slice` (`E2193`); only
  `NameOf` takes such a name (`NameOf(Abs)`). Those that take none or an
  optional one (`Writeln`, `Halt`, `Exit`, `Eof`, `Pi`) are values or
  statements as they stand. dcc64 37.0, 2026-12-11.
- *No empty list:* an intrinsic of the list below written with `()` is
  `E2029 Expression expected but ')' found` at the `)` - one with an
  optional argument too (`Halt()`, `Length()`, `SizeOf()`, `NameOf()`,
  `Inc()`, `Copy()`); `Exit()` compiles (dcc64 37.0, 2026-12-11).
- *The most arguments:* a comma after an intrinsic's last argument is
  `E2029 ')' expected but ',' found` at that comma (`Halt(1, 2)`,
  `Length(A, 1)`, `SizeOf(I, I)`, `Swap(A, B)`, `Inc(I, I, I)`). The
  bound, by intrinsic: one - `Abs`, `Addr`, `Assigned`, `Chr`, `Default`,
  `GetTypeKind`, `Halt`, `HasWeakRef`, `Hi`, `High`, `IsConstValue`,
  `IsManagedType`, `Length`, `Lo`, `Low`, `NameOf`, `Odd`, `Ord`, `Pred`,
  `Round`, `RunError`, `SizeOf`, `Sqr`, `Succ`, `Swap`, `Trunc`,
  `TypeHandle`, `TypeInfo`, `TypeOf`, `VarClear`, `Exit`; two -
  `AtomicDecrement`, `AtomicExchange`, `AtomicIncrement`, `Dec`,
  `Finalize`, `FreeMem`, `GetMem`, `Inc`, `Initialize`, `Ptr`,
  `ReallocMem`, `Seek`, `Slice`, `VarArrayRedim`, `VarCopy`; three -
  `Copy`, `Delete`, `FillChar`, `Insert`, `SetString`, `SetTextBuf`,
  `Val`, `VarCast`; four - `AtomicCmpExchange128`, `BlockRead`,
  `BlockWrite`, `MulDivInt64`. `SetLength` takes one more than the dynamic
  dimensions of its array (`SetLength(D, 5, 6)` of an `array of Integer`
  is that E2029; of an `array of array of Integer` it compiles), a
  string's two. dcc64 37.0, 2026-12-11, one argument a line.
- ⚠️ *`var`-mutating intrinsics:* `Inc`/`Dec`/`SetLength`/`New` and the
  like write their first argument - it must be a variable; which
  intrinsic asks for which operand class, and the code a refused one
  gets, is 4.14's table (`Dispose` and `FreeMem` take a value).
- These are identifiers in `System`, not keywords; the compiler knows each by
  name. The AST may keep them as `CallExpr` and tag `intrinsic: true`.
- ⚠️ *`Slice(A, Count)`:* valid **only** as an actual argument to an open-array
  parameter (ch.06 §6.2.6) - it passes the first `Count` elements of `A`. In
  any other expression position it is `E2193 Slice standard function only
  allowed as open array argument`.
- ⚠️ *An argument of an INTRINSIC is never such a position*, even when that
  intrinsic's parameter is itself an open array - so the rule is narrower than
  "an open-array argument". `Insert(const Values: array of T; var Dest; Index)`
  is the decisive case and dcc32 37.0 rejects `Insert(Slice(A, 3), D, 0)`;
  `Concat(Slice(A, 3), D)` and `Writeln(Slice(A, 3))` go the same way, as does
  `Slice(Slice(A, 5), 3)`. Read it as: the position must be an argument of an
  ordinary *call*.
- *What `A` and `Count` may be* is 8.3.1's: a static array or an open-array
  parameter - a dynamic array (`Slice(D, 3)` with `D: array of Integer`)
  is `E2016 Array type required`, even in a perfectly good argument
  position.
- ⚠️ *`Assert` reports the line of the token AFTER its call*, not the line of
  the call: the line is a constant argument of `System._Assert` in the code,
  taken when the parser stands on the next token. `if C then` / `Assert(X)` /
  `else` on three lines reports the `else`'s line, `Assert(X)` with its `;`
  on the next line that line. So a reformatting that only moves the token
  after an `Assert` - an `end` put right behind the `)`, a line break before
  a `;` - changes the compiled code (dcc64 and dcc32 37.0,
  2026-09-27).

### 4.11.1 `NameOf` intrinsic

| | |
|---|---|
| **Introduced** | 13.0 Florence (2025) |
| **Deprecated** | - |
| **Status** | ✅ Current |

`NameOf(Name)` is the name of a declaration as a string constant.

**Grammar**

```ebnf
NameOfCall = "NameOf" "(" NameOfArg ")" ;
NameOfArg  = TypeName | "string" | "file" ;   (* a name, qualified or generic; B.11 *)
```

**Example**

```pascal
var Count: Integer;
...
Writeln(NameOf(Count));              // 'Count'
Writeln(NameOf(TCustomer.Save));     // 'Save' - a method through its class
Writeln(NameOf(TList<Integer>));     // 'TList'
```

**Semantics & parsing notes**

- *The argument is a name that is resolved and not evaluated* - never an
  expression. Accepted (dcc64 37.0, 2026-11-29):
  - a variable, a parameter, a local, a true constant, an enumeration value
    (`NameOf(eB)`), a routine (`NameOf(Proc)`), an intrinsic
    (`NameOf(Writeln)`), `Self`;
  - a type: `NameOf(Integer)`, `NameOf(string)`, the reserved word `file`
    (`NameOf(file)` is `'file'`; dcc64 37.0, 2026-12-20), a nested type through its
    outer one (`NameOf(TFoo.TInner)`,
    `NameOf(TDictionary<string, Integer>.TPairEnumerator)`), an instantiated
    generic (`NameOf(TList<Integer>)`), and a type parameter inside its
    generic (`NameOf(T)` is `'T'`, whatever the instantiation);
  - a unit-qualified name (`NameOf(System.SysUtils.IntToStr)`,
    `NameOf(Prog.I)`);
  - through a TYPE name: an instance method (`NameOf(TFoo.Save)`), a class
    variable (`NameOf(TFoo.CV)`), a nested type; and, bare inside a method
    of the class, a class variable or a class constant (`NameOf(CV)`,
    `NameOf(KC)`);
  - a `static` class method, of a class or a record, however it is
    reached - through the type (`NameOf(TC.CF)`, `NameOf(TR.Make)`),
    through a value (`NameOf(C.CF)`, `NameOf(R.Make)`) or bare in a class
    method (`NameOf(CF)`) - and a class variable through a value
    (`NameOf(C.CV)`): neither takes a `Self`, so each names itself like a
    unit-level routine or variable (dcc64 37.0, 2026-12-02).
- *Rejected:*
  - `E2372 Identifier expected` for every instance member and every method
    reached through a value or bare inside a method - a field or property
    through a variable (`NameOf(R.F)`, `NameOf(Obj.Name)`,
    `NameOf(List.Count)`), a method through one (`NameOf(C.F)`, a class
    method's `NameOf(C.CM)` too), through `Self.` (`NameOf(Self.F)`), or
    bare (`NameOf(F)`, `NameOf(Save)`, `NameOf(Name)` in a method of the
    class); for a CLASS method that is not `static`, bare or through the
    type (`NameOf(CM)`, `NameOf(TFoo.CM)`); for a class constant
    and an enumeration value through the type (`NameOf(TFoo.KC)`,
    `NameOf(TE.eA)`); for an index (`NameOf(A[2])`) and a literal
    (`NameOf(5)`);
  - `E2096 Method identifier expected` for an instance FIELD through the
    type (`NameOf(TFoo.F)`, of a class or a record);
  - `E2233 Property 'Name' inaccessible here` for a property through the
    type (`NameOf(TFoo.Name)`);
  - `E2029 '.' expected but ')' found` for a bare unit name
    (`NameOf(System.SysUtils)`), `E2029 ')' expected but '+' found` for an
    operator expression (`NameOf(I + 1)`), `E2003` for an undeclared name.
- *The result is the LAST segment, in its DECLARED spelling* - not as
  written at the call: `NameOf(count)` of `var Count` is `'Count'`,
  `NameOf(SYSTEM.sysutils.inttostr)` `'IntToStr'`, `NameOf(INTEGER)`
  `'Integer'`, `NameOf(String)` `'string'`. Type arguments are dropped
  (`NameOf(TList<Integer>)` is `'TList'`). It is a constant expression of
  type `string`: `const K = NameOf(Count);` compiles.
- Intrinsic identifier, not a reserved word.
- *AST:* `NameOfExpr { ref }` → folds to a string literal.

### 4.11.2 Formatted arguments of `Write`/`Writeln`/`Str`

| | |
|---|---|
| **Introduced** | Pascal (pre-1995) |
| **Deprecated** | - |
| **Status** | ✅ Current |

Inside calls to the `Write`, `Writeln`, and `Str` intrinsics - and **only**
there - an argument may carry width/precision specifiers using `:`.

**Grammar**

```ebnf
WriteArg = Expression [ ":" Expression [ ":" Expression ] ] ;
(* valid only in the argument lists of Write / Writeln / Str *)
```

**Example**

```pascal
Writeln(X:10:2);        // width 10, 2 decimals
Write(F, Name:20);      // field width 20
Str(Val:0, S);          // width 0: no padding
```

**Semantics & parsing notes**

- ⚠️ *Context-restricted grammar:* the `:width[:precision]` suffix is **not** part
  of the general expression grammar - it is legal only in these intrinsics'
  argument lists, that is where the callee resolves to `Write`/`Writeln`/`Str`.
- ⚠️ Don't confuse with other `:` uses (declarations, case labels) - here it
  appears *inside* an actual-parameter list.
- `:precision` is only meaningful for floating-point values - and only
  allowed there (dcc64 37.0, 2026-12-02): `Writeln(I:5:2)` of an integer,
  a string, a Char or a Boolean is `E2054 Illegal type in Write/Writeln
  statement`, `Str(I:5:2, S)` `E2034 Too many actual parameters`. A
  `Variant` takes a width (`Writeln(V:5)`, `Write(V:8)`, `Str(V:3, S)`
  compile) and no precision (`Writeln(V:5:2)` is E2054). The
  width and the precision are integers: `Writeln(S:D)`, `(S:'a')`,
  `(I:1.5)`, `(D:1:1.5)`, `(D:B)`, `(D:C)` and `Str(I:D, S)` are `E2008
  Incompatible types`.
- *Outside these calls* the `:` is `E2029 ')' expected but ':' found`
  (`F(I:5)`). A third part is `Str`'s E2034 too (`Str(D:5:2:1, S)`)
  (dcc64 37.0, 2026-12-15).
- Additionally, `Write`/`Writeln`/`Read`/`Readln` accept an optional leading file
  variable - their arity/typing is fully compiler-magical.
- *What prints:* integers, reals (Currency too), Booleans, characters,
  strings, a PChar, a static array of Char and a Variant. An enumeration
  (`Writeln(E)`, `Write(E)`, `Writeln(F, E)` to a file), a set, a record, an
  object, a class reference, a procedural value, `Pointer`, any other typed
  pointer and an untyped `P^` are each `E2054 Illegal type in Write/Writeln
  statement`. dcc64 37.0, 2026-11-21. So are `nil` (`Write(FT, nil)`) and a
  static array of no character (`Write(FT, Ar)` of an `array[0..3] of
  Integer`); and `Writeln` to a typed or an untyped file (`Writeln(FI, 1)`
  of a `file of Integer`), where `Write` writes the file's element (10.2.1).
  dcc64 37.0, 2026-12-15.
  - *A procedural value* is called first when it is a function that takes
    no argument, and its RESULT is what prints - a `reference to` one too:
    `Writeln(F)` for `F: reference to function: Integer` and for `G:
    function: Integer` compile. A procedure's is E2054 - `P: procedure`,
    `M: procedure of object`, `Q: reference to procedure`. An anonymous
    method literal is E2054 whatever its result, in parentheses or not
    (`Writeln(function: Integer begin Result := 7 end)`, `Write((function:
    ...))`, `Writeln(1, procedure begin end)`), and after the E2066 of a
    literal called where it is written (17.2.1). dcc64 37.0, 2026-11-22.
- *AST:* `FormattedArg { value, width?, precision? }` within the intrinsic call node.

---

### 4.11.3 OLE-automation named arguments

| | |
|---|---|
| **Introduced** | Delphi 2 (Variant/dispatch calls) |
| **Deprecated** | - |
| **Status** | ⚠️ Legacy (COM automation) |

In a call on a **`Variant`/`OleVariant`** an argument may be written `Name
:= Expression` - an argument form of a late-bound call, placed here beside
the other context-restricted argument form (4.11.2). The name is a *dispatch
parameter name* passed to the automation server; it is not an identifier in
the program.

This is **not** general named-parameter syntax - Object Pascal has none. It
belongs to Automation alone, and the compiler says so itself: the ordering
diagnostic is `E2166 Unnamed arguments must precede named arguments in OLE
Automation call`.

**Grammar**

```ebnf
NamedArg = Ident ":=" Expression ;
(* valid only in an argument/index list of a Variant-typed call *)
```

**Example**

```pascal
var Excel: Variant;
...
Excel.ActiveWorkbook.Charts[1].SeriesCollection.Add(
  Source := Excel.Worksheets[1].Range['B1:B20']);
```

**Semantics & parsing notes**

- ⚠️ *This is a second context-restricted argument form, and it collides with the
  assignment statement.* The `:=` here belongs to the argument, not to a
  statement whose target would be the whole call: it is part of the argument
  rule, exactly like `:width` above.
- ⚠️ *The two sides are checked differently* (dcc 37.0):
  - the NAME is not resolved at all - `V.Add(Nonexistent := 1)` compiles;
  - the VALUE is an ordinary expression, fully checked - `V.Add(Source :=
    Undeclared1)` is `E2003` on `Undeclared1`.
- ⚠️ *The gate is the STATIC TYPE of the callee being `Variant`/`OleVariant` -
  not "dispatch", and not the parameter name matching* (dcc 37.0); the
  dispinterface result is the surprising one:

  | callee | `Foo(A := 1)` |
  |---|---|
  | `Variant` / `OleVariant` member | ✅ compiles |
  | global routine whose parameter really IS named `A` | ❌ `E2003` on `A` |
  | method of a class | ❌ `E2003` on `A` |
  | ordinary (early-bound) interface | ❌ `E2003` on `A` |
  | statically typed `dispinterface` | ❌ `E2003` on `A` |

  A `dispinterface` call is late-BOUND at run time but its signature is known at
  compile time, so the named form is rejected there just like a class method's.
  Outside a Variant call the name is read as an EXPRESSION and the `:=` after
  it is what fails: `P(A := 1)` is `E2003` on `A` only when nothing in reach
  declares `A`; with a variable `X` in scope `P(X := 1)` is `E2029 ')' expected
  but ':=' found` at the `:=` (dcc64 37.0, 2026-12-18). Either way dcc reports
  nothing more in that routine body - its next error is in the next routine.
- *The name is consumed even when it collides with a real variable.* With
  `Source: string` in scope, `V.Add(Source := 1)` compiles - as an assignment it
  would be `E2010 Incompatible types`. So the name is never an ordinary
  reference, and never an assignment target.
- *Named arguments must FOLLOW the positional ones.* `V.Add(1, Source := 2)` is
  fine; `V.Add(Source := 2, 1)` is `E2166`.
- *Also valid in an INDEX list*, for a Variant's indexed property:
  `V.Range[Source := 1] := 5` compiles.
- Only a bare identifier may appear on the left - nothing dotted or indexed.
- *Calling the Variant ITSELF is not this form:* `V(Source := 1)` is a syntax
  error (`E2066`). It is a member call or nothing.
- *AST:* `NamedArg { name, value }` within the call or index node.

### 4.11.4 Result types of the value-returning intrinsics

| | |
|---|---|
| **Introduced** | Pascal/D1 core; per-name tags as in B.4.3 |
| **Deprecated** | - |
| **Status** | ✅ Current |

The type given below is the type dcc USES: the overload a call of the result
picks among one overload per builtin type (`F(Ord(AC)).R_Byte` compiles only
when `F(X: Byte)` was chosen), and the type `var X := Intrinsic(...)` infers
(3.1.3) - the two agree on every row (dcc32 and dcc64 37.0, 2026-10-12). ⚠️
The E2010 text of a direct assignment does not name it (4.2.1: the name a
message prints): `R := Ord(AC)` and `R := Succ(C)` both say `Integer` for a
`Byte` and a `Cardinal`. Where the two compilers differ, both answers are
given.

⚠️ *A constant argument folds.* `Ord`, `Hi`, `Lo` and `Swap` of a literal, a
true constant or an enumeration value are `Integer`: `Ord('A')`, `Ord(5)`,
`Ord(e1)`, `Ord(True)`, `Ord(KC)` (`const KC = 'A'`), `Hi(KI)`, `Swap(KW)`
(`const KW = Word(7)`) - a typed constant is a variable here (`Ord(KW)` of
`const KW: Word = 5` is `Word`). So are they of ANY argument that folds
(3.2.1's list): an intrinsic over constants (`Ord(High(Char))`,
`Ord(Chr(65))`, `Ord(Succ('a'))`, `Ord(Low(TE))`, `Hi(High(Word))`,
`Lo(Length(KS))`, `Hi(Sqr(N))`, `Hi(Default(Word))`), a typecast
(`Ord(Byte(5))`, `Swap(Byte(5))`), an operator (`Hi(N * 300)`), and `High`,
`Low`, `SizeOf` or `Length` of a value its type alone gives (`Ord(High(Ch))`
of a Char variable, `Hi(High(B))`, `Hi(High(SS))` of a ShortString,
`Hi(SizeOf(I))`, `Hi(Length(SA))` of a static array, `Hi(Low(S))`) - while
`Hi(Length(S))`, `Hi(High(S))` of a string, `Hi(Length(DA))` of a dynamic
array and `Ord(Byte(I))` of a variable keep the argument's row (Word, Word,
Word, Byte); `Ord(SizeOf(T))` is SizeOf's anonymous 32-bit subrange. dcc32
and dcc64 37.0 alike, 2026-11-02. `Succ` / `Pred` of one keep the argument's
type (`Succ(KE)` the enumeration, `Succ('a')` `Char`). As an overload
argument a constant result is a constant VALUE: `F(Ord(5))` and
`F(High(Byte))` take the narrowest overload holding the value (3.1.3), as
any constant does - `Default(T)` and `Ptr(X)` excepted, which are values of
their type (3.2.1). Beside another integer operand one mixes by a row of its
own, not as an Integer (4.2.1 step 2). `SizeOf` of a constant `Hi` or `Swap`
goes by the VALUE, as of any constant (3.2.1) - `SizeOf(Hi($1234))` and
`SizeOf(Hi($FF00))` are 1, `SizeOf(Swap($1234))` and `SizeOf(Swap(255))` 2,
`SizeOf(Swap($FF00))` and `SizeOf(Swap(0))` 1 - while `SizeOf(Lo(K))` is 1
only for a constant whose own type is 16 bits wide (`Lo($1234)`, `Lo(300)`,
`Lo(-200)`, `Lo(Word(5))`) and 2 for every other one, whatever the value
(`Lo(5)`, `Lo(255)`, `Lo(-128)`, `Lo(Byte(5))`, `Lo($12345678)`,
`Lo(Int64(5))`; a named `KL = Lo($12345678)` is 2 bytes too); of a variable
each is its row's type (`SizeOf(Lo(B))`, `SizeOf(Hi(I64))` 2). dcc64 37.0,
2026-12-21.

*One constant call, three readings.* The rows of this section answer the
first question only; a folded call is read differently in the other two
positions (the three questions of 4.2.1; the third column is its step 2),
and the readings do not follow from one another:

| call | `var X :=` infers | as an overload argument | as an operand beside a Cardinal `C` |
|---|---|---|---|
| `High(Byte)` | `Integer` (the step rule) | by value: `F(Byte)` | as a Byte: `C + High(Byte)` Cardinal |
| `High(ShortInt)` | `Integer` | by value: `F(ShortInt)` | as a ShortInt: Int64, W1024 |
| `SizeOf(I)` | an anonymous subrange (4 bytes; not `Integer` itself, 4.2.1) | by value: `F(ShortInt)` | adapts as a literal: Cardinal |
| `Ord('A')` | `Integer` | by value: `F(ShortInt)` | as a Word: Cardinal |
| `Ord(eB)` | `Integer` | by value: `F(ShortInt)` | as a ShortInt: Int64, W1024 |
| `Length('abc')` | `Integer` | by value: `F(ShortInt)` | as an Integer: Int64, W1024 |

(`F` overloaded over ShortInt, Byte, SmallInt, Word, Integer, Cardinal and
Int64; dcc64 37.0, 2026-11-29.)

**Fixed result, whatever the argument**

| Intrinsic | Result | Notes |
|---|---|---|
| `Chr(X)` | `Char` | |
| `SizeOf(T\|X)`, `FilePos(F)`, `FileSize(F)` | `Integer` | `SizeOf` as an anonymous subrange of it (the table above) |
| `Hi(X)`, `Lo(X)` | `Word` | of any width (`Hi(B)`, `Hi(I64)`); of a constant `Integer` |
| `NameOf(X)` | `string` | |
| `Trunc(X)`, `Round(X)` | `Int64` | of a `Single` too; `Trunc(I64)` of an integer is `E2008`, `Round(I)` is accepted |
| `MulDivInt64` | `Int64` | |
| `Assigned`, `Odd`, `IsManagedType`, `IsConstValue`, `HasWeakRef`, `Eof`, `Eoln`, `SeekEof`, `SeekEoln`, `AtomicCmpExchange128` | `Boolean` | |
| `Pi` | `Extended` | dcc64 prints it as `Double`, which is what `Extended` IS on a 64-bit target; `var X := Pi` reads `Extended` on both |
| `Addr(X)`, `Ptr(N)`, `ReturnAddress`, `AddressOfReturnAddress`, `TypeInfo(T)`, `TypeHandle(T)` | `Pointer` | the untyped pointer, not `^T` or `PTypeInfo` |
| `GetTypeKind(T\|X)` | `System.TTypeKind` | |
| `Length(X)` | `Integer`; `NativeInt` for a **dynamic array** | so `Length(DynArr)` is `Int64` on dcc64 and `Integer` on dcc32; a string, static array, `ShortString` or `Variant` is `Integer` on both |

**`Ord(X)`**

- A builtin integer up to 32 bits keeps its type: `Ord(B)` `Byte`, `Ord(Sh)`
  `ShortInt`, `Ord(W)` `Word`, `Ord(SI)` `SmallInt`, `Ord(I)` `Integer`,
  `Ord(C)` `Cardinal`; a 64-bit one is `Integer` (`Ord(I64)`, `Ord(U64)`,
  and `Ord(NI)` / `Ord(NU)` on dcc64 - `Ord(NU)` is `Cardinal` on dcc32,
  where NativeUInt is Cardinal).
- `Char` / `WideChar` `Word`, `AnsiChar` `Byte`; `Boolean` `ShortInt`,
  `ByteBool` `Byte`, `WordBool` `Word`, `LongBool` `Integer`.
- An enumeration, or a subrange of any ordinal, is the NARROWEST of
  `ShortInt`, `Byte`, `SmallInt`, `Word`, `Integer`, `Cardinal` holding its
  ordinal range, signed first: a four-value enumeration, `False..True`,
  `1..10`, `-5..5` and `'a'..'z'` `ShortInt`; `0..200` `Byte`; `0..1000`
  and `#0..#$3000` `SmallInt`; `0..60000` `Word`; `0..70000` `Integer`.
- A constant: `Integer` (above).

**The ordinal step rule** (shared by `Pred`, `Succ`, `Low`, `High`):

- `Byte`, `ShortInt`, `Word`, `SmallInt`, an integer subrange: **`Integer`**
  - `Pred(B)` of a `Byte` is an `Integer`, `Succ` of a `0..200` too.
- A 32- or 64-bit builtin keeps its type: `Succ(C)` and `High(Cardinal)` are
  `Cardinal`, `Succ(U64)` and `High(UInt64)` `UInt64`, `Succ(NI)`
  `NativeInt`, `High(NativeUInt)` `NativeUInt` (so `Int64` / `UInt64` on
  dcc64, `Integer` / `Cardinal` on dcc32).
- An enum, `Char`, `AnsiChar`, `WideChar`, `Boolean`: **the argument's own
  type** - `Pred(E)` is the enum, `Succ(AC)` an `AnsiChar`; a subrange of
  one is its BASE type: `Pred(CS)` of a `'a'..'z'` is `Char`, `Succ(ES)` and
  `High(TES)` of an `e1..e2` the enumeration (E2010 prints `Enumeration`;
  `F(High(TES))` takes `F(X: TE)`).
- A subrange OVER an `Int64` range (`1..5000000000`): `Int64`.

`Abs` of an integer widens instead: `Byte` .. `Cardinal` `Integer` (`Abs(C)`
is `Integer`), `Int64` and `UInt64` `Int64`, `NativeInt` / `NativeUInt`
`NativeInt`.

**`Low`/`High` of a non-ordinal**

| Argument | `Low` | `High` |
|---|---|---|
| static array | index type, by the step rule above: `array[2..5]` and `array[Word]` give `Integer`, `array[TEnum]` gives `TEnum`, and so does an enumeration-value range `array[eA..eC]` or a named enumeration subrange `array[TES]` (dcc64, 2026-10-12: `P(High(A))` takes `P(X: TEnum)` beside `P(X: Integer)`), `array['a'..'z']` and `array[TCS]` of a `TCS = 'a'..'z'` give `Char` (2026-10-12), `array[Boolean]` gives `Boolean` | same |
| dynamic array (value or type) | `Integer` | `NativeInt` (`Int64` on dcc64) |
| `string`, `AnsiString`, `WideString`, `ShortString` values | `Integer` | `Integer` |
| the long-string TYPE itself (`High(string)`) | `Integer` | `E2198 High cannot be applied to a long string` - every long-string type, by any name: `AnsiString`, `WideString`, `UnicodeString`, `RawByteString`, `UTF8String`, `System.string`, an alias `TS = string` and a distinct `type string`, in a constant's value too (`const C = High(string)`); `High(ShortString)` and `High(S)` of a variable compile (dcc64 37.0, 2026-12-02) |
| a set type or value | `E2008` | `E2008` |

**Argument-dependent**

| Intrinsic | Rule (dcc32 / dcc64 where they differ) |
|---|---|
| `Abs(X)` | integer: the widening note under the step rule (`Abs(Byte)` = `Integer`, `Abs(UInt64)` = `Int64`, `Abs(NativeUInt)` = `NativeInt`). Real: **`Extended` on dcc32 for every real type**; on dcc64 `Currency` stays `Currency` and `Comp` stays `Comp` (as their arithmetic does there, 4.2.1), every other real is `Extended` (printed `Double`). `Abs(2.5)` is a real. `Abs(Variant)` is a real |
| `Sqr(X)` | integer: `Integer` for anything up to 32-bit SIGNED, but a 32-bit **unsigned stays `Cardinal`**, and the 64-bit ones keep their signedness (`Int64`, `UInt64`, `NativeInt`, `NativeUInt`). Real: `Extended` for every real, **`Currency` and `Comp` included** (unlike `Abs`), and so is `Sqr(Variant)` (dcc32 / dcc64, 2026-10-12) |
| `Swap(X)` | a 16- or 32-bit integer keeps its type (`Word`, `SmallInt`, `Integer`, `Cardinal`); `Byte` and `ShortInt` give `SmallInt` (2026-10-12), `Int64` and a constant `Integer` |
| `Copy(S, I, N)` / `Copy(A, I, N)` | the FIRST argument's type: `AnsiString` stays `AnsiString`, `ShortString` stays `ShortString`, a string literal is `string`, a dynamic array (incl. `TArray<T>`) stays that array type; `Copy(A)` with no range and `Copy(A, I)` with no count work for a dynamic array (8.2.2), and `Copy(S)` is `E2035` for a string; a static array of characters is a string to Copy and gives one - `string` for an `array[..] of Char`, `AnsiString` for one of `AnsiChar`, whatever the low bound, named or written in place (`St := Copy(ABuf, 0, 2)` is `W1057 from 'AnsiString' to 'string'`, `D := Copy(Buf, 0, 2)` for a `TArray<Integer>` D `E2010 'TArray<Integer>' and 'string'`; dcc64 / dcc32 37.0, 2026-11-30); any other static array is `E2008`, the one error of its statement |
| `Concat(A, B, ...)` | the `+` of its arguments folded left to right: strings and characters by the common type of 4.7 (`Concat(A, 'x')` and two ShortStrings `AnsiString`, two AnsiChars `ShortString`, `Concat(A, U8)` of two code pages `string`), dynamic arrays of one type that type (4.2.1). dcc32 / dcc64, 2026-10-12 |
| `Default(T)` | `T` for a record, an ordinal, a real, a string, a STATIC array. **`Pointer` for every reference type** - class, interface, dynamic array, procedural/method/reference type, class reference, pointer: `var X := Default(TObj); X.Free` is `E2018 Record, object or class type required` and `var A := Default(TDynI); A[0]` is `E2016` |
| `AtomicIncrement`/`AtomicDecrement`/`AtomicExchange`/`AtomicCmpExchange` | the first argument's type (`Integer`, `Cardinal`, `Int64`, `UInt64`, `NativeInt`, `Pointer`); an object reference is `E2008` |

**Semantics & parsing notes**

- ⚠️ *The rows decide the next assignment and the overload a call binds:*
  `I64 := Trunc(D)` is fine, `var N := Ord(I64)` is an `Integer`;
  `IntToHex(Ord(Ch))` is the `UInt16` overload, `Ord(Ch).ToHexString`
  TWordHelper's.
- ⚠️ *`Length(DynArr)` is the one platform-dependent `Length`.* It shows in
  `var L := Length(A)` on dcc64: `L` is an `Int64`, and comparing it to an
  `Integer` counter is a widening, not an error.

### 4.11.5 Which argument an intrinsic takes, and the count of its arguments

| | |
|---|---|
| **Introduced** | Pascal/D1 core; per-name tags as in B.4.3 |
| **Deprecated** | - |
| **Status** | ✅ Current |

An intrinsic's argument is judged by the CLASS of its type, not by a
conversion to a parameter type: each slot below takes the classes its row
lists, and a value of EVERY other class - a record and a procedural value
included - is `E2008 Incompatible types`, the one row of the call, at the
first argument that fails, before the count of the arguments is looked at
(`Str(S)` is E2008, `Str(I)` E2035). The third column holds the only
refusals that are not that E2008. dcc64 37.0, 2026-12-11, a matrix of 43
operands (each builtin class, a variable, a literal, `nil`, `@I`, a set
constructor, a file of each kind) under every slot below; the complement
re-run with a record, the three procedural kinds and named constants,
dcc64 37.0, 2026-12-21.

| slot | takes | refused with another code than E2008 |
|---|---|---|
| `Ord`, `Succ`, `Pred` | an integer, a character, a Boolean, an enumeration (a subrange of one); a one-character literal is a Char, `Ord('ab')` a string | - |
| `Odd`, `Chr`, `Ptr`, `Halt`, `Hi`, `Lo`, `Swap`; the count of `Inc` / `Dec`; the length of `SetLength`, the index and count of `Copy` / `Delete`, `Insert`'s index, `FillChar`'s count, `Seek`'s position, `BlockRead` / `BlockWrite`'s count, `SetString`'s length, `SetTextBuf`'s size | an integer - no character, Boolean or enumeration (`Chr('a')`, `Odd(E)`), no real, no Variant | - |
| `Abs`, `Sqr` | an integer, a real, a Variant | - |
| `Round`, `Trunc` | a real, a Variant, an integer up to 32 bits (`Round(I)`; an `Int64` is E2008, 4.11.4) | a record, an object or an interface is `E2015` |
| `Low`, `High` - a value or a type | an ordinal, a string, an array (`High(Double)`, `High(TRec)`, `High(V)` of a Variant are E2008) | - |
| `Length` | a string, a character, an array, a character pointer (`PChar`), a Variant | - |
| `Assigned` | a pointer, an object, a class reference, an interface, a procedural value, a dynamic array, `nil`, a constructor (`Assigned([1])`) | a named constant is `E2036 Variable required` (a literal is E2008: `Assigned(5)`) |
| `Concat` | what `+` joins as text or as dynamic arrays (4.1.1, 4.7): a string, a character, a character pointer or character array beside one of them (`Concat(S, CA)`, `Concat(PC, Ch)`), a dynamic array, a Variant | the arguments are judged in pairs as the operands of `+`, with its codes: `Concat(I, S)` and `Concat(S, I)` are `E2010 Incompatible types: 'string' and 'Integer'`, two pointers, `nil` or objects `E2015` (`Concat(P, P)`, `Concat(O, O)`, `Concat(PC, PC)`). A pair `+` would ADD is E2008 here: numbers (`Concat(1, 2)`, `Concat(D, D)`), sets (`Concat(St, St)`), and so are two static character arrays (`Concat(CA, CA)`). `Concat(PC, 1)` is the pointer arithmetic of `PC + 1` (dcc64 37.0, 2026-12-21) |
| the string of `SetLength` / `Delete`, `Insert`'s destination, the source of `Copy` | a string, a dynamic array (`Copy` also a character, a character pointer, a character array, a Variant); a `ShortString` variable is a string here; a static array of no characters is E2008 (8.2.2) | to `SetLength` / `Delete` / `Insert` a character, a character pointer, a character array or a Variant variable is `E2197`, and so is any string argument that is no variable (the by-reference family of 4.14): a literal, a true constant, a typed constant under `{$J-}`, an expression, a call (`Delete('abc', 1, 1)`, `Insert(S, S + S, 1)`, `SetLength(C, 1)` for `const C = 'ab'`; dcc64 37.0, 2026-12-15) |
| `Str`'s value | an integer, a real, a Variant | - |
| `Str`'s destination | a string, a character array | a character, a character pointer, a Variant or a string literal is `E2064` |
| `SetString`'s string | a long string (a `ShortString` is E2008) | a character, a character pointer, a character array, a Variant or a literal is `E2197` |
| `Val`'s source, `AssignFile` / `Assign` / `Rename`'s name | a string, a character, a character pointer, a character array, a Variant | - |
| `Val`'s variable | an integer, a real | a numeric literal or constant is `E2064` (`Val(S, 5, Code)`; dcc64 37.0, 2026-12-21) |
| `Val`'s code | an `Integer` (a `Byte` or a subrange of one is `E2008` too) | - |
| `SetString`'s buffer | a character pointer, a character array, `nil` - no string (`SetString(S, 'a', 1)`), no character, no untyped or other typed pointer | - |
| `Include` / `Exclude`'s set | a set | a record, an object or an interface `E2015`; a constructor `E2064` (`Include([1], 1)`; dcc64 37.0, 2026-12-21) |
| `Include` / `Exclude`'s element, `FillChar`'s value | an ordinal | to `Include` / `Exclude` an ordinal that is no element of the set's base is `E2010` (`Include(St, 'a')` of a `set of Byte`: `'Byte' and 'Char'`) |
| `Inc` / `Dec`'s variable | an ordinal, a typed pointer, a Variant; E2008 for a set, a class reference, a static array, a procedural variable, a file | a real, a string, an interface, a dynamic array, and what is no variable (4.14) `E2064`; the untyped `Pointer` `E2001`; a record or an object `E2015`, unless its type declares the `Inc` / `Dec` operator, or `Add` / `Subtract` that takes an integer on the right (an integer parameter, or any beside an `Implicit`: `Dec(V)` over `Subtract(TV, TV)` and `Implicit(Integer)` compiles, `Inc(V)` over `Add(TV, TV)` alone is E2015); a record written in place always (dcc64 37.0, 2026-12-16) |
| the file of `AssignFile`, `Assign`, `Reset`, `Rewrite`, `Close`, `CloseFile`, `Eof`, `FilePos`, `FileSize`, `Erase`, `Rename` | any file | - |
| the file of `Append`, `Eoln`, `SeekEof`, `SeekEoln`, `SetTextBuf`, and the first argument of `Readln` when it is a file | a Text | `Readln(F, I)` of an UNTYPED file is `E2010 Incompatible types: 'procedure, untyped pointer or untyped parameter' and 'Integer'` (of a typed file E2008); a first argument that is no file is a variable to read - `E2055 Illegal type in Read/Readln statement` for a type `Read` does not take (a Boolean, an enumeration, a pointer, a set, an array, an object, a record), `E2064` for what is no variable (dcc64 37.0, 2026-12-21) |
| the file of `Seek`, `Truncate`, `BlockRead`, `BlockWrite` | a typed or untyped file - no Text | - |

A procedural value is called first where a function's value is read
(6.6.1; `Ord(Fn)` of a `function: Integer` compiles), so it is judged by
its result. Which of the variable slots asks for a variable, and with
which code, is 4.14's table of families.

**The count.** Too many arguments to an intrinsic is the parser's
`E2029 ')' expected but ',' found` at the comma, by the bounds of 4.11
(`Ord(I, I)`, `SetLength(S, 1, 2)`, `Copy(S, 1, 1, 1)`); too few is `E2035 Not enough actual parameters`, once
the arguments given passed: `SetLength(S)` and `Copy(S)` of a string (of a
dynamic array `Copy(A)` is the whole array and `SetLength(A)` is `E2246`),
`Delete(S, 1)`, `Insert(S, S)`, `FillChar(A, 1)`, `Str(I)`, `Val(S, I)`,
`SetString(S, P)`, `Include(St)`, `Exclude(St)`, `AssignFile(F)`, `Seek(F)`,
`Rename(F)`, `BlockRead(F, B)`, `BlockWrite(F, B)`, `SetTextBuf(T)`; `Move(A,
B)` alike, a routine `System` declares. Two shapes are `E2034 Too many actual
parameters`: a precision on a value of no real type in `Str(I:5:2, S)`
(4.11.2), and a record size given to `Reset` / `Rewrite` of a Text or a typed
file (`Reset(T, 1)`; an untyped file takes it).

- ⚠️ *`Str`'s E2034 ends the routine body.* dcc says nothing more in the body
  after it: `Str(I:5:2, S); Str(S, S);` is the one E2034, where `Str(S, S)`
  alone is E2008. dcc64 37.0, 2026-12-11. The body is the routine's
  outermost `begin`..`end` (a program's or an initialization section's
  alike): nothing after the E2034 up to its `end` is said - no E2008 of a
  later statement, no W1057 of a later `Str`, and no row of the end of the
  routine (W1035, H2077, W1036). dcc64 37.0, 2026-12-15.
- *`Str`'s ShortString goes to the destination's type.* `Str` makes a
  `ShortString` and assigns it: a `string` destination is
  `W1057 Implicit string cast from 'ShortString' to 'string'` at the
  token after it, and so is a `Char` or a `PChar` (`PWideChar`)
  destination - the W1057 first, then that destination's `E2064`; an
  `AnsiChar` or a `PAnsiChar` one is the E2064 alone, an `AnsiString`
  or a ShortString silent. A value refused by a precision (`Str(I:5:2, S)`,
  above) or by a third part (`Str(D:5:2:1, S)`, whatever the value's
  type) reports no W1057; `Str(D:5:2, S)` into a `string` keeps it. dcc64
  37.0, 2026-12-15 and 2026-12-16.

---

## 4.12 Operator overloading (cross-reference)

| | |
|---|---|
| **Introduced** | Delphi 2006 (records only) |
| **Deprecated** | - |
| **Status** | ✅ Current |

User-defined operators are declared on **records** (and managed records), not
classes. The operator *use* grammar is unchanged (the operators above); only
resolution changes. Declaration syntax (`class operator Add(...)`, `Implicit`,
`Equal`, etc.) is in [ch.09](09-records.md); which operator name stands
for which operator symbol is the table of 9.3.1.

**Semantics & parsing notes**

- When an operator's operands are record types, resolution searches for a matching
  `class operator` (incl. `Implicit`/`Explicit` conversions). Otherwise built-in
  semantics apply.
- *Syntax:* nothing changes at the operator site - same `BinaryOp`/`UnaryOp`;
  the operand types select the overload.

---

## 4.13 Conditional expression (cross-reference)

| | |
|---|---|
| **Introduced** | 13.0 Florence (2025) |
| **Deprecated** | - |
| **Status** | ✅ Current |

`if C then A else B` as an expression - a Factor that stands outside the
four precedence levels (4.1). Its grammar, extent, evaluation and the
common type of its branches are 5.4.1's.

**Semantics & parsing notes**

- The type is not an operator's: integers meet in the narrowest type
  covering both, an integer with a real is `E2010`, and no target type
  reaches the branches (5.4.1).

---

## 4.14 Operand classes: variable, value with storage, value

| | |
|---|---|
| **Introduced** | Pascal/D1 |
| **Deprecated** | - |
| **Status** | ✅ Current |

Every position that needs more than a value - the left side of `:=`, a
`var` / `out` parameter, the operand of `@`, an untyped `const` parameter,
the variable argument of an intrinsic - asks one question of its operand:
which of three CLASSES the expression belongs to. The class is a property
of the expression's form, decided before its type is looked at, and each
position answers a class with one diagnostic. This section owns the
classes, the three families of positions and what each says; the other
sections name their position's family and keep only what it adds.

**Semantics & parsing notes**

- *The three classes* (dcc64 and dcc32 37.0, 2026-12-21; one answer on
  both targets):

  | class | what belongs to it |
  |---|---|
  | **V** - a variable | a variable of any storage (global, local, inline `var`, `threadvar`, class `var`, `absolute`); a value, `var` or `out` parameter; `Result`; `Self`; a typed constant under `{$J+}`; a field, an array element or a string element of a V (`R.X`, `A[0]`, `S[1]`); a field of an object, however the object is reached (`O.FI`, `GO().FI`); ANY dereference (`P^`, `GP()^`, `GP()^.X`, `(P)^`, `nil^`, `PChar(S)[0]`); a field named through `with` over a V; a cast of a V to a type of the SAME size (`Cardinal(I)`, `TRec4(I)`, `TRec4(I).A`, `PInteger(P)`; the size conditions are 4.10's); unary `+` over a V, any number of times (`+I`, `+ +I`) |
  | **A** - a value with storage | a typed constant under `{$J-}` and a `const` parameter, their fields and elements; a V in parentheses (`(I)`, `((I))`, `(R).X`, `(A[0])`); a property that reads a FIELD (`O.PF`) and a field of such a record property (`O.PR.X`); a field named through `with` over an A or over a call's result (`with GR() do X`); a same-size cast of an A (`Cardinal(KT)`, `Cardinal((I))`); a NARROWING cast of a V or an A between scalar kinds (`Byte(I)`, `Word(C)`, `AnsiChar(I)`, `TEnum(I)`, `Integer(P)` on Win64) - unless the source is a 64-bit integer or the target a Boolean type, which give a T (`Byte(I64)`, `Boolean(I)`, `WordBool(I)`) |
  | **T** - a value | everything else: a literal, a true constant, an enumeration value; an operator's value, unary `-` and `not` included; an if-expression; a call's value (`GI()`, a method, an intrinsic - `Succ(I)`, `Copy(S, 1, 1)`, `Addr(I)`); `@I`; a field of a call's record result (`GR().X`, `TR.Create(1).X`); a property read by a GETTER (`O.PG`), a field of such a record property, an indexed property (`O.Items[0]`, `O[0]`); a widening or converting cast (`Integer(B)`, `Int64(I)`, `Double(I)`); a cast of a T (`Integer(I + 1)`, `Byte(GI())`, `Cardinal(GI())`) |

- *The three families of positions, and what each says to a class*:

  | family | positions | V | A | T |
  |---|---|---|---|---|
  | **write** | the left side of `:=` - a PART of it too (`X.F := 1`, `S[1] := 'x'`); the variable of `Inc`, `Dec`, `Read`, `Readln`, `Include`, `Exclude`, `New`, `GetMem`; the destination of `Str`; the value of `Val`; the counter of `for`, which takes fewer V and answers most others with E1019 - its own table, 5.5.1 | accepted | `E2064 Left side cannot be assigned to` | `E2064` |
  | **by reference** | a `var` or `out` parameter, typed or untyped; an element of a `var` open array; the variable of `SetLength`, `SetString`, `Delete`, `ReallocMem`, `Initialize`, `Finalize`, `FillChar`; the destination of `Insert` and `Move`; the buffer of `BlockRead` and the result count of `BlockRead` / `BlockWrite`; the code of `Val` | accepted | `E2197 Constant object cannot be passed as var parameter` | `E2197` |
  | **address** | the operand of `@` and of `Addr`; an untyped `const` parameter; the source of `Move`; the buffer of `BlockWrite`; the target of `AtomicIncrement`, `AtomicDecrement`, `AtomicExchange`, `AtomicCmpExchange` | accepted | accepted | `E2036 Variable required` |

  A typed `const` parameter, a value parameter, `Dispose` and `FreeMem`
  take a value and ask nothing. An element of a `const` or value open
  array is the address family for an A (it is passed as a one-element
  array) and has its own answers for a T (6.2.6): a literal or a true
  constant is `E2192 Constants cannot be used as open array arguments`, a
  call's value is accepted. An element of a `var` open array answers a T
  by its form: a call's value `E2036`, a literal or a true constant
  `E2192`, any other `E2197`.
- *The class is judged before the type.* Where the operand is not of the
  class the position needs, that is the one error, whatever its type: with
  `procedure VI(var X: Integer)`, `VI(1.5)`, `VI(S + S)`, `VI(GS())` and
  `VI('abc')` are `E2197`, and `5 := 'x'`, `GS() := 5` are `E2064`; a
  VARIABLE of another type is the type's error (`VI(D)`: `E2033 Types of
  actual and formal var parameters must be identical`). An operator that
  refuses its own operands is reported by the operator alone, the same in
  every position: `@(-S)`, `UC(-S)`, `VU(-S)` and `-S := 'a'` of a string
  are `E2015` (4.1.1). dcc64 37.0, 2026-12-21.
- *A property* is no V. The write family takes one by its `write`
  specifier: `O.P := 1` compiles whatever P reads, an indexed one too
  (`O.Items[0] := 1`), and a property with no `write` is `E2129 Cannot
  assign to a read-only property` (13.1.1). Every other write position
  (`Inc(O.P)`), the by-reference family and the address family judge the
  READ: a property that reads a field is an A (`@O.PF` and an untyped
  `const` take it, `var` is `E2197`), one that reads through a getter and
  every indexed one a T (`@O.PG` is `E2036`). dcc64 / dcc32 37.0,
  2026-12-21.
- *A dereference makes a V of anything:* `P^ := 1` compiles through a
  `const` parameter, a typed constant, a function's result (`GP()^ := 1`)
  and an active loop variable - the pointer is read, its target written.
- ⚠️ *Where the address family is not one family* - the two operand kinds
  on which `@` / `Addr` and the untyped `const` positions part (dcc64 /
  dcc32 37.0, 2026-12-21):

  | operand | `@`, `Addr` | untyped `const`, `Move` source, `BlockWrite` buffer |
  |---|---|---|
  | a string literal of other than one character (`'abc'`, `''`), a string true constant, a constant `[...]` (`[1, 2]`, a set constant) | `E2036` | accepted - the constant has storage |
  | a resourcestring | `@RS` accepted, `Addr(RS)` `E2036` | `E2036` - it is read by a call |

  Every other T is `E2036` in both columns: a one-character literal
  (`'a'`), a character constant, a number (`5`, `1.5`), `nil`, an
  enumeration value, a constructor holding a variable (`[I]`). A
  resourcestring acts as a call's value in the open array positions too
  (`var` element `E2036`, `const` element accepted).
- ⚠️ *A function's NAME with no parentheses is the routine in the address
  family, not its result:* with `function GI: Integer`, `@GI`, `Addr(GI)`,
  `UC(GI)` for an untyped `const`, `Move(GI, ...)` and `BlockWrite(F, GI,
  ...)` compile and pass the routine's address, while `@GI()` and
  `UC(GI())` are the `E2036` of a call's value. Everywhere else the name is
  the call (6.6.1): `GI := 1` outside the function `E2064`, a `var`
  parameter `E2197`, `AtomicIncrement(GI)` `E2036`. dcc64 / dcc32 37.0,
  2026-12-21.
- ⚠️ *An active loop variable* - a `for` counter or a for-in variable
  inside its loop's body - is a V with the write taken away (dcc64 /
  dcc32 37.0, 2026-12-21):

  | loop variable | write family | by-reference family | address family |
  |---|---|---|---|
  | of an ordinal type (`for` counter, for-in variable) | `E2081 Assignment to FOR-Loop variable '%s'` - a nested `for` over the same counter too | `W1015 FOR-Loop variable '%s' cannot be passed as var parameter`, a warning | accepted, silent |
  | a for-in variable of another type (string, set, pointer, record), and a FIELD of a for-in record variable | `E2081` | `E2197` | accepted |

  An inline constant (`const LC = 5;` in a body, typed or not) is an A to
  the write and address families, and in an untyped `var` position it
  gets that `W1015 FOR-Loop variable 'LC' cannot be passed as var
  parameter`.
- *Parentheses lower a V to an A and change no other class:* `(I) := 1`
  is `E2064` and `VI((I))` `E2197`, while `@(I)` and an untyped `const`
  take it; the selectors after the parentheses apply to what is inside,
  so `(R).X` is an A and `(P)^` a V. Unary `+` is the one operator that
  keeps a V: `+I := 5`, `VI(+I)`, `Inc(+I)`, `+D := 1.5` compile (dcc64
  37.0, 2026-12-20), while `-I`, `not I` and `I + 0` are T.
- *What the classes do not decide* stays with its section: a procedural
  variable under `@` and `@@`, routines and methods as operands of `@`
  (4.8); which sizes make a cast a variable cast (4.10); the TYPE a
  by-reference argument must have (6.2.2, 2.6.5); an overload set, where
  a non-V argument only removes the `var` candidates (6.3.4); the
  type-specific refusals of the intrinsic slots (4.11.5).
