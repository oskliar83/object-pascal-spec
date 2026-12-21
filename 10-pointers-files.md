# 10 - Pointers & File Types

Typed and untyped pointers (and the dual role of `^`), plus the legacy `file`
types. Pointer *operators* (`@`, `^`, pointer math) are in
[ch.04 §4.8](04-expressions-operators.md#48-pointer--address-operators).

Shared productions (`TypeRef`) → [Appendix B](B-lexical-grammar.md).

## Chapter grammar umbrella

```ebnf
PointerType = "^" ( TypeName | "string" | "file" ) ;   (* a NAME after "^", 10.1.1 *)
FileType    = [ "packed" ] "file" [ "of" TypeRef ] ;
```

---

## 10.1 Pointers

### 10.1.1 Typed pointers (`^T`)

| | |
|---|---|
| **Introduced** | Pascal (pre-1995) |
| **Deprecated** | - |
| **Status** | ✅ Current |

A pointer to a value of a specific type. Its production is `PointerType`
of the chapter umbrella.

**Example**

```pascal
type
  PInteger = ^Integer;
  PNode    = ^TNode;
  TNode    = record Next: PNode; Value: Integer; end;
```

**Semantics & parsing notes**

- ⚠️ *Prefix `^` is a type constructor* (`^T`), distinct from the **postfix** `^`
  dereference (`p^`, ch.04). The two are told apart by position: `^` before a
  type → pointer type; `^` after an expression → dereference.
- *Only a type NAME follows `^`* - a simple or qualified name, a generic
  instance included (`^Integer`, `^System.Integer`, `^TG<Integer>`) - or
  the word `string` or `file` (the untyped file). No structural type, no
  second `^` and no `string[N]`; name the type first. `^^Integer` is `E2029
  Identifier expected but '^' found`, and likewise `^array[0..1] of Byte`
  (`... but 'ARRAY' found`), `^record X: Integer; end` (`'RECORD'`), `^set
  of Byte` (`'SET'`), `^class`, `^interface`, `^procedure`, `^(a, b)` (`...
  but '(' found`) and `^1..5` (`... but number found`); `^string[10]` is
  `E2029 ';' expected but '[' found` and `^file of Integer` `E2029 ';'
  expected but 'OF' found`. dcc64 37.0, 2026-11-29.
- *Where `^T` may be written in place:* as a declared type and as the type
  of a variable, a field, an array element or a generic argument (`var P:
  ^Integer`, `array[0..1] of ^Integer`, `TG<^Integer>`). A parameter's type
  and a function's result take no `^`: `procedure F(P: ^Integer)` and
  `function F: ^Integer` are `E2029 Identifier expected but '^' found`
  (dcc64 37.0, 2026-11-29). Each `^T` written is a type of its own
  (10.1.5).
- ⚠️ *Forward type reference allowed:* `PNode = ^TNode` may reference `TNode`
  **before** it is declared, within the same `type` section: a pointer's
  target is bound when the section ends.
  The window is that ONE `type` section: a target declared in a later
  `type` section of the same block is `E2003 Undeclared identifier:
  'TNode'` at the pointer, and dcc then also reports the later declaration
  as `E2004 Identifier redeclared: 'TNode'`. A target that is never declared
  is `E2003` as well. The name may denote a type of any kind, a class
  included (`PFoo = ^TFoo; TFoo = class ... end;`). dcc64 37.0, 2026-10-30.
  The `E2004` is the error symbol of 3.3.2: the undeclared target is
  entered into the section's scope, so there a later pointer or
  class-reference target of the name - in the same section or a later
  one - reports no second E2003, a later declaration of the name of ANY
  kind is E2004 (a type, a variable, a constant, a routine, a routine
  nested in the routine whose type section holds the target; in a unit's
  interface, a declaration in the implementation section too), and a
  later use of it as a type (`var V: TG`, before or after that
  declaration) is `E2007 Constant or type identifier expected`. A name declared outside that
  scope is found as usual: `PC = ^TObject` binds System's `TObject`, and a
  `TObject` declared in a later section of the block is then no clash; a
  routine's local `PK = ^TK` is no clash with a `TK` the enclosing block
  declares after the routine. dcc64 37.0, 2026-11-20.
- ⚠️ *Implicit dereference: the `^` may be left out before `[` and before
  `.`.* For a pointer to a STATIC array `P[I]` means `P^[I]`, and for a
  pointer to a record or an `object` `P.Id` means `P^.Id`. The pointer is
  dereferenced before the element or the member is looked up, and the
  lookup is in the POINTEE: the element type is the array's, exactly as
  if the `^` had been written. The rule holds
  - whether the pointer type has a NAME of its own (`PSomeArray =
    ^TSomeArray`) or is written inline on the variable (`Stack:
    ^TStackArray`; `pField: ^TExtraField`, then `pField.FieldId`);
  - as an expression and as a `with` target, at an inner level of a chain
    (`AO[1][0]` over an array of pointers to arrays, 8.1.2), and composed
    (`P[I].Field`, `P^.rgrc[0]`);
  - with no directive. It is not `{$POINTERMATH}`, which gives indexing to
    the other typed pointers (`PInteger` ...; there `P[I]` is `(P + I)^`,
    4.8 and 10.1.4), and for a pointer to a static array it wins over that
    directive: over `PSA = ^TSA`, `TSA = array[0..3] of Byte`, `PS[1]` is a
    Byte under either setting (`SA := PS[1]` is `E2010 'TSA' and 'Byte'`,
    `PS[1][2]` is `E2016`). Nor is it part of the extended syntax: it
    holds under `{$X-}`;
  - for a STATIC array alone: a pointer to a dynamic array or to a string
    is not indexed in place. Over `PDA = ^TBA`, `TBA = array of Byte`,
    `PD[1]` is `E2016 Array type required` without `{$POINTERMATH}` and
    the pointee - a TBA - with it (4.8).

  dcc64 37.0, 2026-11-07.
- *AST:* `PointerType { targetType }`.

### 10.1.2 Untyped `Pointer`

| | |
|---|---|
| **Introduced** | Pascal/D1 |
| **Deprecated** | - |
| **Status** | ✅ Current |

`Pointer` is the generic untyped pointer; `nil` is the null pointer literal.

**Semantics & parsing notes**

- `Pointer` is assignment-compatible with any typed pointer in BOTH
  directions, no cast needed (`G := C` and `F := G` with `G: Pointer`, `C:
  PInteger`, `F: ^Byte` compile), and compares with every pointer. `nil`
  (reserved word, §B.4.1) is a literal
  valid for any pointer/class/interface/procedural type.
- *`U^` of an untyped `Pointer` is an untyped variable.* It has no type of
  its own: `I := U^` is `E2010 Incompatible types: 'Integer' and
  'procedure, untyped pointer or untyped parameter'` (so to every typed
  target, a pointer too, and E2008 to a ShortString; 2.6.1) and `U^ := 1` `E2015
  Operator not applicable to this operand type`. It is used under a cast
  (`Integer(U^)`), as the argument of an untyped `var` / `const` parameter
  (`Move(U^, I, 4)`, `FillChar(U^, 4, 0)`; 6.2.7) and under `@`. dcc64 37.0,
  2026-11-29.
- ⚠️ *A constant 0 is `nil`, with `W1013 Constant 0 converted to NIL`.*
  The rule (dcc64 37.0, 2026-12-20): EVERY integer constant expression of
  value 0 converts, except a lone constant NAME. So `0`, `(0)`, `$0`,
  `-0`, `0 + 0`, `1 - 1`, `300 - 300`, a cast (`Integer(0)`, `Byte(0)`,
  `NativeInt(0)`, `Int64(0)`), a folded intrinsic (`Low(Byte)`,
  `Ord(False)`, `SizeOf(I) - 4`) and an expression over a named constant
  (`K0 + 0`, `K0 * 1`, `+K0`, `K5 - 5`, `0 * K5`, `Integer(K0)`) are each
  W1013; the name alone - `K0` over `const K0 = 0`, in parentheses
  (`(K0)`) or qualified by its unit too - is `E2010 Incompatible types:
  'Pointer' and 'Integer'`, as an argument alike (`PP(K0)`), while a
  type's nested constant named through the type (`TT.KN`) converts
  (the unit-qualified and the nested name: 2026-12-21). The 0 goes to
  the untyped Pointer, to every typed pointer, to PChar and PAnsiChar and
  to a dynamic array (`D := 0`, 2026-12-21), at every conversion site
  (2.6.5) - `P := 0`, `PI := 0`, `PC := 0`, an argument (`PP(0, 0)`
  reports each), a result, an initializer, a parameter's default value -
  and each is W1013, at the token after the constant. Every integer that
  folds to another value (`5`, `-1`, `Integer(5)`, `Ord('a')`,
  `SizeOf(I)`, `High(Byte)`) is the E2010 (`NativeInt(5)` names `'Int64'`
  on Win64; dcc64 37.0, 2026-12-16), and so is what is no integer
  constant expression: a typed constant, `False`, an enumeration value,
  `0.0` (2026-12-21). `Pointer(0)` and `nil` say nothing; a class, a class
  reference, an interface and a procedural type take no 0 (2.6.1). dcc64 /
  dcc32 37.0, 2026-11-28. A comparison takes no such 0: `P = 0` is `E2015`
  (dcc64 37.0, 2026-11-29).
- *An in-place pointer type is named 'Pointer'* (2.6.4). `PD: ^Double` is
  reported as `'Pointer'` (never as a character pointer), and like a named
  typed pointer it takes no Integer, Double, record, class, string, Boolean,
  Variant, Char, PChar or other typed pointer: `PD := D` is `E2010
  Incompatible types: 'Pointer' and 'Double'`, `D := PD` `'Double' and
  'Pointer'`. Its comparisons follow 4.5's table: `PD = D` E2008, `PD = I`
  E2015, `PD = O` `E2010 'Pointer' and 'TObject'`, `PD = S` `E2010 'string'
  and 'Pointer'` (dcc64 37.0, 2026-12-16).
- `nil^` is `U^`: an untyped variable, `I := nil^` `E2010 Incompatible
  types: 'Integer' and 'procedure, untyped pointer or untyped parameter'`
  for every target (dcc64 37.0, 2026-12-16).
- An untyped `Pointer` has no `Inc` / `Dec` and no pointer arithmetic
  (10.1.4). When two TYPED pointers are one type, assign and compare is
  10.1.5.

### 10.1.3 Manual allocation intrinsics

| | |
|---|---|
| **Introduced** | Pascal/D1 |
| **Deprecated** | - |
| **Status** | ✅ Current |

`New`/`Dispose` (typed), `GetMem`/`FreeMem`/`ReallocMem` (raw) manage heap
storage for pointers.

**Example**

```pascal
var P: PNode;
begin
  New(P);
  try
    P^.Value := 1;
  finally
    Dispose(P);
  end;
end;
```

**Semantics & parsing notes**

- These are compiler intrinsics (ch.04 §4.11). `New`/`Dispose` also
  init/finalize managed fields of the pointed-to type. Detailed memory
  model → [ch.20](20-memory-management.md).
- ⚠️ *The first argument, by the routine* (dcc64 37.0, 2026-12-21; the
  operand classes and the families of intrinsic operands are 4.14's):
  - `New(P)` and `GetMem(P, N)` WRITE the pointer: `P` is a variable of a
    pointer type - a typed pointer, a `PChar`, for GetMem and for New
    also the untyped `Pointer` - and anything else that has the type is
    `E2064 Left side cannot be assigned to`: a `const` parameter, a typed
    constant, `(P)`, a function's result (`New(GP())`), `nil`, a property
    even with a `write` specifier (`New(C.PP)`), a cast of a variable to
    a type of another size (`GetMem(Pointer(I), 10)` and
    `New(PInteger(I))` of an Integer on Win64; `Pointer(NI)` of a
    NativeInt compiles - 4.10; dcc64 37.0, 2026-12-11). A field, a `var`
    parameter and a cast of the same size are variables;
  - `ReallocMem(P, N)` takes the pointer by reference: the cast of
    another size and the property are `E2197 Constant object cannot be
    passed as var parameter` there, as for a routine of the program's
    with a `var` parameter;
  - `Dispose(P)` and `FreeMem(P)` take a VALUE of a pointer type:
    `Dispose(GP())`, `Dispose(@N)`, `Dispose(nil)`, `Dispose(PB + 1)`, a
    `const` parameter and a typed constant compile;
  - an argument of no pointer type is `E2008 Incompatible types` for all
    of them (`New(N)` of an Integer, `New(S)` of a string, an object
    reference, a procedure value, `Dispose(5)`), a dynamic array for New
    `E2255 New not supported for dynamic arrays - use SetLength`;
  - *the function form* `New(PT)` takes a pointer TYPE's name and has
    that type as its value: `I := New(PI)`, `U := New(PI)` for an untyped
    Pointer and `N := New(PI)^` compile, `I := New(PO)` is `E2010
    Incompatible types: 'PI' and 'PO'`, `New(Integer)` E2008. It may
    stand as a statement (`New(PO);`). The procedure form has no value:
    `I := New(I)` is `E2010 Incompatible types: 'PI' and 'procedure,
    untyped pointer or untyped parameter'`.
- *The second argument* - `New(P, Init)`, `New(P, Init(5))`, `B :=
  New(PObj, Init)`, `Dispose(P, Done)`: a constructor or a destructor of
  the POINTEE, an `object` type or (for New) a record - is 11.5's, with
  the table of its errors.

### 10.1.4 What each pointer kind supports (comparison, `Inc`/`Dec`, arithmetic)

| | |
|---|---|
| **Introduced** | Pascal; `{$POINTERMATH}` Delphi 2009 |
| **Deprecated** | - |
| **Status** | ✅ Current |

The operator rules of §4.8 split by pointer kind: the same expression is
legal on one pointer and E2015 on the next.

**Semantics & parsing notes**

- `=` and `<>` work on every pointer (typed, untyped, `nil`), subject to the
  identity rule of 10.1.5.
- `Inc(P)` / `Dec(P)` / `Inc(P, N)` work on EVERY typed pointer with no
  directive, stepping by `SizeOf` of the pointee (`Inc(P)` on a `PInteger`
  advances 4 bytes, `Inc(P, 2); Dec(P)` a further 4). On an untyped
  `Pointer` they are `E2001 Ordinal type required`.
- `<`, `<=`, `>`, `>=`, `P + N`, `N + P`, `P - N` and `P - Q` need a pointer
  with pointer math: `PByte`, `PChar`/`PAnsiChar`/`PWideChar` always, any
  other typed pointer only under `{$POINTERMATH ON}`. Elsewhere each is
  `E2015 Operator not applicable to this operand type` (`P < Q` and `P - Q`
  over two `PInteger` with the directive off). With it, `P - Q` is the
  distance in ELEMENTS (3 for `@A[3] - @A[0]` over Integers; `B2 - B1` over
  `PByte` 4 bytes apart is 4) and `P + 2` advances `2 * SizeOf(pointee)`.
  An untyped `Pointer` never has pointer math: under `{$POINTERMATH ON}`
  too, `U < V` and `U + 1` are `E2015`.
- ⚠️ *Where pointer math comes from:* a typed pointer TYPE declared while
  `{$POINTERMATH ON}` is in effect has it everywhere, the directive off at
  the use included (System brackets `PByte = ^Byte` with it, which is the
  whole of PByte's privilege), and any typed pointer has it where the switch
  is ON at the operator. Of the predefined typed pointers only `PByte` and
  the character pointers have it on their own: `PWord`, `PShortInt`,
  `PInteger`, `PCardinal`, `PUInt64`, `PNativeInt`, `PDouble` do not (`W +
  1` is `E2015`). An ALIAS declared under the switch adds none (`PI4
  = PInteger` inside `{$POINTERMATH ON}`: `I4 + 1` is E2015), nor does a
  `^Char`, `^AnsiChar`, `^WideChar` or `^Byte` of one's own (`PC2 = ^Char`:
  `C2 + 1` is E2015) - only the predefined `PChar`, `PAnsiChar` and
  `PWideChar` have it by their kind.
- ⚠️ *Two pointers:* `<`, `<=`, `>`, `>=` and `-` need pointer math on BOTH
  (`PI1 - PInteger`, `PInteger < PI1` are E2015 with PI1 declared under the
  switch; `PByte - PI1` compiles, an `Int64`); `P + Q` is E2015 always, and
  so is `N - P`. An ordering against `nil` is E2015 for a typed pointer
  even with pointer math (`M < nil`). The character pointers are strings
  as well: `C < nil`, `C - nil`, `C > 'a'` and, against an untyped Pointer,
  `C - U`, `U - C`, `C < U` compile (`P - @Result[1]`), while `C + U` is
  E2015, and so are a
  typed pointer against an untyped one (`B - @X[0]`, `B < @X[0]`, `P - U`)
  and `@A[0] + 1` under `{$T-}`. dcc64 37.0, 2026-11-21.
- dcc64 37.0, 2026-10-30.

### 10.1.5 Pointer type identity and `{$T}`

| | |
|---|---|
| **Introduced** | Pascal (pre-1995) |
| **Deprecated** | - |
| **Status** | ✅ Current |

Which typed pointers are one type, which of them assign and compare, and
what `{$T+}` (`{$TYPEDADDRESS ON}`) changes.

**Example**

```pascal
type
  PInt2 = ^Integer;       // a type of its own, not System's PInteger
  PInt3 = PInteger;       // an alias: the same type
var
  C: PInteger;
  D: PInt2;
  E: PInt3;
  U: Pointer;
begin
  E := C;                 // one type
  U := D;                 // the untyped Pointer takes every pointer
  // C := D;              // E2010 'PInteger' and 'PInt2'; compiles under {$T+}
end;
```

**Semantics & parsing notes**

- ⚠️ *Typed pointers are NOMINAL under the default `{$T-}`:* every `^T`
  written in the source is its own type, as every type written in place is
  (2.6.1; arrays alike, 8.1.1). `PInt2 = ^Integer`
  and System's `PInteger` are `E2010 Incompatible types: 'PInteger' and
  'PInt2'` in assignment and in `=` alike; an
  alias `PInt3 = PInteger` is the same type. A `^T` written on a
  declaration is a type per declaration, shared by the names of one list:
  two variables declared as `A: ^Integer; X: ^Integer;` do not assign,
  `A, B: ^Integer;` do, and the fields of one record list (`F3, F4:
  ^Integer`) likewise. The predefined
  character pointers are nominal too: `PC = PA` of a PChar and a PAnsiChar
  is `E2010 'PWideChar' and 'PAnsiChar'` (dcc names PChar `PWideChar`),
  `PC = PB` with a PByte `'PWideChar' and 'PByte'`, `PB = IB` with an
  inline `^Byte` `'PByte' and 'Pointer'`; `PC = PW` of a PWideChar
  compiles (one type).
- *The message* is 2.6.4's: `E2010` naming both types, an anonymous one
  as `Pointer` (`'Pointer' and 'PInteger'` for `A := C`, `'PInteger' and
  'Pointer'` for `C := F` with `F: ^Byte`) - and so `E2008 Incompatible
  types` when BOTH are anonymous, the two names reading alike: two inline
  `^Integer`, `^Integer` against `^PInteger` or `^string`.
- *Comparison:* `=` and `<>` take what the
  assignment takes in either direction and report the same error with the
  operands in order (`A = C` is `'Pointer' and 'PInteger'`, `C = A`
  `'PInteger' and 'Pointer'`, `C <> D` `'PInteger' and 'PInt2'`); against
  the untyped Pointer or nil a comparison compiles (10.1.2).
- *Under `{$T+}`* (`{$TYPEDADDRESS ON}`) two pointers to ONE base type
  assign and compare, whether named or anonymous (all the pairs above
  compile). Pointers to two bases stay apart: `E2010` (`C := @B` with `B:
  Byte`), or `E2008` when both are anonymous - an inline `^Byte` against
  an inline `^Integer`, or against `@I` of an Integer (the `@` is an
  anonymous `^Integer` there, 4.8). A `var` parameter still needs the
  identical type (`E2033 Types of actual and formal var parameters must be
  identical: PInteger and PInt2`). dcc64 37.0, 2026-11-20.
- *A variable of a pointer type written in place* is of a type of its own
  against a `var` parameter: `Q5(PB)` with `PB: ^Byte` for `var X:
  Pointer` is `E2033 ... Pointer and Pointer` (the anonymous type named
  `Pointer`), `Q6(PB)` for `var X: PInteger` `PInteger and Pointer`.
  dcc64 37.0, 2026-12-16.
- ⚠️ *The `{$T}` state that decides is the one where the value is PASSED.*
  A procedure `F(A: PI2)` declared under `{$T+}` still refuses a `PI`
  under `{$T-}` at the call, and one declared under `{$T-}` takes it from a
  call under `{$T+}`. In an argument a typed pointer goes to the untyped
  Pointer and (under `{$T+}`) to the typed pointers of its base, to no
  class, number, string or Variant; only the predefined `PChar` /
  `PAnsiChar` are strings too (a `PC2 = ^Char` for string is E2010); a
  constant 0 goes to every pointer by the rule of 10.1.2 (every integer
  constant expression of value 0 but a lone constant name). The
  ranking of all of it is 6.3.6's (*Pointers*). dcc64 37.0, 2026-11-06.

---

## 10.2 File types

### 10.2.1 Typed, text, and untyped files

| | |
|---|---|
| **Introduced** | Pascal (pre-1995) |
| **Deprecated** | - (legacy I/O; prefer streams) |
| **Status** | ⚠️ Legacy |

Classic Pascal file types: `file of T` (typed records), `TextFile`/`Text` (line
text), and untyped `file`. The production is `FileType` of the chapter
umbrella.

**Example**

```pascal
var
  F: file of TRecord;   // typed file
  T: TextFile;          // text file
  U: file;              // untyped file
```

**Semantics & parsing notes**

- `file` is a **reserved word** (§B.4.1). `file of T` is a typed file; bare `file`
  is untyped. `Text`/`TextFile` are predefined types (not a `file` form), and
  one type: `T := T2` of a `Text` and a `TextFile` is the file assignment's
  E2015 below, no E2010.
- ⚠️ *A file is not a value:* it is not assigned, not passed by value and
  not returned, and a file type has no file and nothing managed as its
  element (dcc64 37.0, 2026-11-29).
  - *Assignment* TO a file is `E2015 Operator not applicable to
    this operand type` whatever the source - `A := B` between two
    `TextFile`s or two `file of Integer`, `T := '0'`, `T := nil`, an
    untyped `file` from a `Text` - where
    the assignment's own rule would say E2010; a record or a static array
    holding a file copies as a whole (`R1 := R2` compiles), and `T = T2` is
    E2008.
  - *Assignment FROM a file* to anything else is `E2010`, and a file type
    written in place is named by its kind, not its text (2.6.4): `'Text'`
    for `file of T` (and `Text`), `'file'` for an untyped `file` - `S := F`
    over `F: file of Integer` is `E2010 Incompatible types: 'string' and
    'Text'`, `O := U` over `U: file` `'TObject' and 'file'`; a named file
    type keeps its name (`I := FN` over `FN: TFI` is `'Integer' and
    'TFI'`), and a ShortString target is `E2008` as for every source
    (2.6.1; dcc64 37.0, 2026-12-16).
  - *A value parameter* of a file type (`procedure P(F:
    TextFile)`) is `E2002 File type not allowed here` in every header: a
    method's declaration and its implementation, a forward and its body,
    a procedural type's parameter list (`procedure(F: file)`); `out`,
    `var`, `const` and `const [ref]` compile.
  - *A `var` or `out` parameter* of a file type takes a file of its own
    kind only, by 6.2.2's identity: a `Text` / `TextFile` variable for a
    `Text` one (`Flush(FI)` of a `file of Integer` against System's
    `Flush(var t: Text)`), an untyped `file` for a `file` one, and for a
    typed one a variable of that very type - a `file of Integer` written
    in place is no `TFI = file of Integer` (`PI(FI)` is E2033 too). Any
    other argument is `E2033 Types of actual and formal var parameters
    must be identical`, a file passed for a `var` parameter of another
    type alike (`PN(T)` for `var X: Integer`) and a value of another type
    for a file (`PT(I)`). dcc names a typed file `Text` in the message
    (`'TFI and Text'` for a `file of Byte`). A `const` file parameter is
    6.2.3's conversion: `PC(U)` of an untyped file for `const F: Text` is
    `E2010 Incompatible types: 'Text' and 'file'`. dcc64 37.0, 2026-12-16.
  - *A file has no members:* `FI.Foo`, `FI.Mode`, `FU.X` and `FT.Y` -
    a typed file written in place or named, an untyped one, a Text - are
    `E2018 Record, object or class type required` at the name. dcc64 37.0,
    2026-12-16.
  - *A file result* is `E2024 Invalid
    function result type`, in every header alike (`function: Text`).
  - *The element type:* `file of file`, and `file of` a named file type,
    are E2002. The element is one of the unmanaged-only positions of
    20.3.1, which owns the rule: a managed element is `E2155 Type 'string'
    needs finalization - not allowed in file type` (`file of string`,
    `file of Variant`), one with a custom managed record (9.4.1) anywhere
    inside `E2652 Type 'TM' is managed record - not allowed in file
    type`, while `file of ShortString`, `file of TObject`, a record of a
    ShortString and an Integer, a method pointer and a record with an
    `[unsafe]` interface field compile. What is this position's own is
    the NAME: both messages name the ELEMENT type as it is written (the
    names of 2.6.4), never the part of it that is managed - unlike a
    variant part, which digs (9.1.3). `file of TH` for `TH = record S:
    string; end` is `Type 'TH'`, a record written in place its number
    (`file of record S: string; end`: `Type ':2'`), an array its text
    (`'array[0..1] of string'`, `'TStrs'` when named, `'array of
    Integer'`), `'IInterface'`, `'WideString'`, a `reference to` type
    its name; and E2652 likewise `'THM'` for a record holding a custom
    managed record, `'array[0..1] of TM'`, `':7'` for a record in place
    holding one beside a `string`, in either order - one row an element.
    dcc64 37.0, 2026-12-20.
  - ⚠️ *An instance of a generic type is no element:* `file of
    TArray<Integer>`, `file of TPair<Integer, Integer>`, `file of
    TList<Integer>` (a class), `file of TR<Integer>` for a record of no
    managed field, a type nested in an instance (`file of
    TG<Integer>.TN`, an enumeration too) and an alias of any of them (`TA =
    TArray<Integer>; file of TA`) are `E2002 File type not allowed here`,
    never E2155 - and so is a generic's own type parameter (`F: file of
    T` in `TG<T>`; dcc64 37.0, 2026-12-20). A type that only holds one is
    judged as usual: `file of
    record L: TList<Integer>; end`, `file of array[0..1] of TG<Byte>`, a
    class derived from `TList<Integer>` and a pointer to `TArray<Integer>`
    compile. dcc64 37.0, 2026-12-11.
- *Size.* `file` and `file of T` are the same size whatever `T` is - that
  of System's `TFileRec`, 592 bytes on Win32 and 616 on Win64; `Text` /
  `TextFile` are System's `TTextRec`, 730 / 754. Both records are declared
  **packed**, yet a file VARIABLE is pointer-aligned (`record A: Byte; F:
  file of Byte; end` is 596 on Win32, not 593): the packing describes the
  record's own field offsets, not where a file is placed (9.1.2).
- *The I/O intrinsics by file kind.* Files are operated on by `Assign`,
  `Reset`, `Rewrite`, `Read`, `Write` and their kin, typed by the file's
  kind (`F: file of Integer`, `T: Text`,
  `U: file`; dcc64 37.0, 2026-11-29):

  | | `file of T` | `Text` / `TextFile` | untyped `file` |
  |---|---|---|---|
  | `Read` / `Write` | VARIABLES of exactly `T`, one or more (`Read(F, I, J)`) | values of the printable types, with `:width` (4.11.2) | `E2010 Incompatible types: 'procedure, untyped pointer or untyped parameter' and 'Integer'` |
  | `Readln` / `Writeln` | `Writeln(F, I)` is `E2054 Illegal type in Write/Writeln statement` | yes | E2054 |
  | `Reset` / `Rewrite` | `Reset(F)`; a record size (`Reset(F, 1)`) is `E2034 Too many actual parameters` | `Reset(T)`; `Reset(T, 1)` is E2034 | `Reset(U)` and `Reset(U, RecSize)` |
  | `BlockRead` / `BlockWrite` | `E2008 Incompatible types` | E2008 | `BlockRead(U, Buf, Count)`, with a fourth `var` result argument too |

  For a typed file the argument is passed as a variable of the element
  type, and its operand class is asked (4.14): `Write` is of the address
  family - a variable and a value with storage go (a `const` parameter,
  a typed constant, `(I)`, `Byte(I)`), a pure value (`Write(F, 5)`,
  `Write(F, GI())`) is `E2036 Variable required` -, `Read` of the
  by-reference family (`Read(F, K)` of a `const` parameter, `Read(F,
  (I))`, `Read(F, KT)` of a typed constant and `Read(F, GI())` are
  `E2197`; its constants are below; dcc64 37.0, 2026-12-21). A variable
  of another type `E2010 Incompatible types: 'Integer' and 'Double'`, and a
  width (`Write(F, I:5)`) `E2029 ',' or ')' expected but ':' found`.

  *Of another type* is read by kind for `Write` (dcc64 37.0, 2026-12-11):
  two integers meet unless exactly one is 8 bytes (`Write(FI, B)`,
  `Write(FB, I)`, `Write(FCa, I)` and `Write(FU64, I64)` compile;
  `Write(FI, I64)` is `'Integer' and 'Int64'`, `Write(F64, I)` `'Int64' and
  'Integer'`), two reals meet (`Single`, `Extended`, `Currency` to a `file
  of Double`), two characters of one size (`Write(FC, AC)` of an AnsiChar
  is `'Char' and 'AnsiChar'`), one enumeration, one record (`'TR1' and
  'TR2'`), a short string to a short string's file (`string[20]` to a
  `file of ShortString`; a long string or a literal is `'ShortString' and
  'string'`). Two kinds apart are always the row, a constant's too:
  `Write(FD, 1)` `'Double' and 'Integer'`, `Write(FI, 'a')` `'Integer' and
  'Char'`, `Write(FC, 'ab')` `'Char' and 'string'`, `Write(FI, E)`,
  `Write(FI, Bo)` of a Boolean, `Write(FE, 0)` `'TE' and 'Integer'`. A
  constant of the element's own kind is E2036 whatever its size
  (`Write(FB, 300)`, `Write(FC, 'a')`, `Write(FE, ea)`). `Read` wants the
  element's storage besides: `Read(FI, B)` is `'Integer' and 'Byte'`,
  `Read(FCa, I)` `'Cardinal' and 'Integer'`, `Read(FD, Sg)` `'Double' and
  'Single'`; a distinct `type Integer` passes. Every argument is judged,
  one row each (`Write(FI, I, D)` reports `D`). An untyped `file` takes no
  value at all: one row a call, at its first value (`Write(U, I, J)`). A value with no text form written to
  a `Text` (a record) is E2054; to a typed file of it, it is what goes
  (`Write(FRec, R)` of a `file of TRec`, `Write(FE, E)` of a `file of TE`
  compile). Passed as a variable, an unassigned local
  written to a typed file is no read: `Write(F, I)` gives no `W1036`
  (5.8), which `Write(T, I)` to a `Text` and `Writeln(I)` do.

  The type is checked BEFORE the variable (dcc64 37.0, 2026-12-02): to a
  `file of Integer`, `Write(F, I + 1)`, `Write(F, K)` of a true constant
  and `Write(F, I, 5)` are E2036 while `Write(F, 'a')`, `Write(F, 1.5)`
  and `Write(F, Integer(D))` are E2010 / E2089 first, and `Write(F, KT)`
  of a typed constant compiles. `Read(F, 5)` of a typed file is E2008, as are
  `Read(F, K)` of a true constant and `Read(F, I + 1)` (dcc64 37.0,
  2026-12-16).
  `Read` / `Readln` of a `Text` (the console too) into what is no variable
  (`Read(T, 1)`, `Read(T, I + 1)`, `Readln(T, K)`, `Readln(5)`) is `E2064
  Left side cannot be assigned to` (a written operand, 4.14).
  `BlockWrite(U, 5, 1)` and
  `BlockWrite(U, I + 1, 1)` are E2036, `BlockRead(U, 5, 1)` E2197. `Str(I,
  S)`'s second argument is written as by `:=`: `Str(I, P)` of a PChar and
  `Str(I, S + S)` are E2064 (with W1057), `Str(I, 5)` and `Str(I, D)` of a
  Double E2008.
- *AST:* `FileType { elementType? }`.
