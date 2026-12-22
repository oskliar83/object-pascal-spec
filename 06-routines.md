# 06 - Procedures & Functions

Routine declarations, the full parameter-passing model (the part with the most
parser-relevant detail), overloading, inlining, calling conventions, procedural
types, and external/`noreturn` declarations.

Shared productions (`Block`, `TypeRef`, `Ident`, `ConstExpr`) → [Appendix
B](B-lexical-grammar.md). Anonymous methods → [ch.17](17-anonymous-methods.md).

## Chapter grammar umbrella

```ebnf
ProcedureDeclSection = ProcHeading { CallDirective } ";" { Directive [ ";" ] }
                       [ Block ";" | AsmBlock ";" ] ;
              (* no body after "forward" or "external", nor in a unit's
                 interface section; only a CallDirective (6.5.1) may stand
                 before the heading's ";", and the ";" after the LAST
                 directive of a run may be omitted (6.5.1). What may still
                 follow "forward" or an "external" clause: 6.5.1 *)
Directive   = CallDirective | ForwardOrExternal | "inline" | "noreturn"
            | "local" | HintDirectives ;       (* 6.1.2, 6.4.1, 6.8, 2.5.2; a
                 method's binding directives are ch.11 / ch.12's *)
ProcHeading = ( "procedure" | "function" ) ImplName
              [ "(" [ FormalParams ] ")" ]
              [ ":" ResultType ] ;
              (* ResultType: a function's only, and required in its
                 declaration (E2023 without); a header that completes an
                 earlier declaration may drop it with the parameter list
                 (6.1.2). A heading with no name is an anonymous method's
                 (17.2.1) or a procedural type's (6.6.1) *)
ImplName    = Ident [ HeadingTypeParams ] { "." Ident [ HeadingTypeParams ] } ;
HeadingTypeParams = "<" Ident { ( "," | ";" ) Ident } ">" ;
              (* implementation headers of generic types carry the type params
                 per segment: procedure TList<T>.Add / TDict<K,V>.TEnum.MoveNext.
                 The list repeats the declaration's parameter NAMES, "," and
                 ";" alike, and nothing else - a constraint or a type argument
                 there is E2029 "',', ';' or '>' expected" (16.3.5; dcc64 37.0,
                 2026-12-21). A declaring heading's own list is ch.16's *)
FormalParams = FormalParam { ";" FormalParam } ;
FormalParam  = [ AttributeGroup ] [ ParamModifier ]
               AttrName { "," AttrName }
               [ ":" ParamType ] [ "=" ConstExpr ] ;
               (* "=" ConstExpr: after ONE name, with a type, on a value or
                  "const" parameter only (6.2.5); no ":" ParamType: with a
                  ParamModifier only (6.2.7) *)
AttrName     = [ AttributeGroup ] Ident ;
               (* [Ref] may precede or follow the modifier, and may precede
                  EACH name in the list: "const [REF] CLSID, [REF] IID: TGUID"
                  - see §6.2.3 / ch.19 §19.3.3 *)
ParamModifier = "var" | "const" | "out" ;
```

---

## 6.1 Routine declaration

### 6.1.1 Procedures & functions

| | |
|---|---|
| **Introduced** | Pascal (pre-1995) |
| **Deprecated** | - |
| **Status** | ✅ Current |

`procedure` (no result) and `function` (returns a value via the implicit
`Result` variable or the routine name).

**Example**

```pascal
procedure Log(const Msg: string);
begin Writeln(Msg); end;

function Add(A, B: Integer): Integer;
begin Result := A + B; end;
```

**Semantics & parsing notes**

- ⚠️ *`Result` is an implicit local* in every function (since Delphi 2) -
  under `{$X+}`, the default: a body begun under `{$X-}` has none, and the
  name is the enclosing scope's or `E2003` (1.3.1's table). Assigning
  the **function name** (`Add := …`) is the classic-Pascal equivalent and still
  legal. `Exit(value)` also sets the result (ch.05 §5.6.3).
- *Where there is no `Result`* (dcc64 37.0, 2026-12-02): in a procedure,
  a constructor (a record's too) or a destructor and the main block,
  `Result` is `E2003 Undeclared identifier: 'Result'` - read, assigned
  or under `@` alike. A routine
  nested in a FUNCTION sees that function's `Result` (`function F:
  Integer; procedure N; begin Result := 1; end;` compiles); an anonymous
  method written in a function cannot capture it (`E2555 Cannot capture
  symbol 'Result'`, 17.1).
- ⚠️ *A function's own name in its body* is its result variable as an
  ASSIGNMENT'S TARGET alone - whole or in part (indexed, selected), from a
  routine nested in it too, a method's by its short name: `HexB[1] := C` in
  `function HexB(B: Byte): AnsiString`, `HexB[2] := C` in a function nested
  in HexB, `GA[0] := 1` for a static array result, `M[1] := 'x'` in `TC.M`
  compile. In every other position the name is a call (a recursion), in its
  own body as well: `Inc(GI)` and `Inc(GA[1])` in GI / GA are `E2064`,
  `V(GI)` for a `var` parameter `E2197`, `W(GI)` for a `var` open array
  `E2036`, `PY(Byte(GI))` for an open array E2036 (the cast changes a call's
  size, 6.2.6). dcc64 37.0, 2026-11-25.
- ⚠️ *Assigning `Result` does NOT terminate the function* - unlike C's `return`,
  it is an ordinary assignment to an ordinary local variable, and execution falls
  through to whatever statement follows. Only `Exit`/`Exit(value)` (ch.05 §5.6.3)
  or falling off the end of the block actually returns: a function that does
  `Result := 1;`, then more statements, then `Result := 2;`, with no `Exit` in
  between, runs them all and returns `2` - the last write, not the first - to
  its caller (dcc32 37.0).
- A function whose `Result` is never assigned returns an undefined value (managed
  types excepted) - a warning, not an error: `W1035 Return value of function
  'F' might be undefined` (its rule is 5.8.5; dcc64 37.0, 2026-11-29). A function declared with
  no result type is `E2023 Function needs result type` (`function F; begin
  end;` with no earlier declaration of `F`; dcc64 37.0, 2026-11-29). A
  heading that declares a routine always names its result: a method's in
  its class (`function F;` in a class body), an interface section's, a
  `forward` one and a procedural type's (`TF = function;`) are E2023 too,
  at the heading's `;`, and so is an `external` one that completes
  nothing. A method's implementation (`function TA.F;`), a body completing
  a `forward` or an interface declaration and an `external` heading in an
  implementation section completing an interface declaration (`function
  F; external 'k.dll';` under `function F: Integer;`) may drop it (6.1.2).
  The reverse, `procedure P:
  Integer` - a constructor's, a destructor's and a procedural type's
  `procedure: Integer` alike - is `E2025 Procedure cannot have a result
  type` at the `:`, the type read on. dcc64 37.0, 2026-12-02. A record's
  operators follow the same split by name: the lifecycle operators
  `Initialize`, `Finalize` and `Assign` are procedures, and one written
  with a result (`class operator Initialize(out R: TR): Integer;`) is E2025
  at the result type's first token; every other operator is a function, and
  one written with none (`class operator Add(A, B: TR);`) is E2023 at the
  heading's `;` (9.4.1; dcc64 37.0, 2026-12-15). Either leaves the heading whole: a
  method without a body is still `E2065 Unsatisfied forward or external
  declaration` beside it (`class operator Add(A, B: TV);` with no body
  is E2023 and E2065 at the same line; dcc64 37.0, 2026-12-15).
- *A routine of no type takes no method directive:* `procedure P;
  virtual;` is `E2070 Unknown directive: 'virtual'`, and so are
  `dynamic`, `override`, `reintroduce`, `abstract`, `final`, `static`,
  `message N` and `dispid N` there - at unit or program level and nested
  in a routine; the body after it is read. dcc64 37.0, 2026-12-02.
- *A word after a heading's `;` that is no directive* - `procedure P;
  fastcall;` - is `E2070 Unknown directive: 'fastcall'`, the routine
  read on (dcc64 37.0, 2026-12-15).
- *AST:* `Routine { kind, name, params[], resultType?, directives[], body? }`.
  The name of an implementation header is dotted (`ImplName`) and the header
  may drop both the parameter list and the result type (6.1.2), so `function
  A.B;` - the method `B` of class `A` - and `function A: B;` hold the same two
  identifiers (dcc64 37.0 compiles both). A tree that keeps the name segments
  and the result type as sibling nodes must mark the segments.

### 6.1.2 Forward declarations

| | |
|---|---|
| **Introduced** | Pascal (pre-1995) |
| **Deprecated** | - |
| **Status** | ✅ Current |

`forward` declares a routine's signature now and defines its body later in the
same unit - enabling mutual recursion.

**Grammar**

```ebnf
ForwardOrExternal = "forward" | ExternalDecl ;     (* a Directive of the
                    umbrella production: after the heading's ";" *)
```

**Semantics & parsing notes**

- ⚠️ *A declaration never completed is an error:* a `forward` with no later
  body in its scope, and a routine declared in a unit's interface section
  with no implementation, are `E2065 Unsatisfied forward or external
  declaration: 'Q'`. `forward` is no `CallDirective`: it stands after the
  heading's `;` (`function F: Integer forward;` is `E2070 Unknown directive:
  'forward'`), and its own `;` may be omitted before the next declaration
  (`procedure A; forward` + `procedure B; ...` compiles). dcc64 37.0,
  2026-11-29.
  The verdict is by name in the declaring scope (dcc32 37.0, 2026-12-11):
  - an interface routine is satisfied by any header of its name directly
    in the implementation section, an interface `forward` too; a `forward`
    in the implementation or in a routine's declarations by a later header
    of its name in the same scope;
  - a method of a class, record, object or helper declared at the unit's
    level, or nested in such types only, is satisfied by a header
    qualified with its type's name; an `abstract` or `external` one needs
    none. The message names the method by its type path, `'TOut.TIn.M'`;
    with a generic type on the path it gets the unit's name and the type's
    parameters, `'u.TG<T>.GM'`, and a generic method its own, `'M<X>'`;
  - with no implementation section nothing is reported. A syntax error
    does not stop the check: it runs at the unit's end over what the
    parser read after recovering, so a statement left open may swallow the
    headings after it (`if then;` in one body makes the next bodies'
    methods E2065), and a declaration may be read as something else
    (`R = record X: Integer end` with no `;` makes the next
    `T2 = class procedure B2; end;` no type - E2029 `';' expected but '='
    found` - and B2 is not reported). A declaration whose name is written
    nowhere after it is E2065 whatever the recovery: `procedure V;
    private;` in a class is E2029 and E2065 for V. dcc64 37.0, 2026-12-18;
  - an overload is satisfied by the header with its parameter types: one
    of a set left unimplemented beside an implemented one is E2065 too;
  - an error within the heading keeps the declaration, which still wants
    its body - a parameter's type undeclared (E2003), an operator's
    parameter count (E2517); a method declared twice with the same
    parameters (`E2252 Method 'M' with identical parameters already
    exists`) is two declarations, a body completes the first, and the
    second is E2065 whatever bodies the name has; so is a method named
    like a field of its type (`X: Integer; procedure X;` is E2004, a body
    `procedure T.X` the E2037, and the method E2065) - not a routine
    declared twice in a declaration list, which is the E2004 alone (6.1).
    Only a heading refused
    outright - a `class operator` in a class (E2123) - declares nothing
    to complete. dcc64 37.0, 2026-12-15.
- ⚠️ *A completion or a new declaration - the decision.* A header that follows
  a `forward` of its name in the same scope (a program, a unit's
  implementation section, a routine's own declarations), one in the
  implementation section for an interface routine - which is implicitly
  forward (ch.01) - and one qualified with a type's name are judged in three
  steps (dcc64 37.0, 2026-12-20, 2026-12-21; one program per shape):
  1. *Which declaration the header faces.* A header that writes a parameter
     list - an empty `()` too - or a result type faces the declaration of its
     name whose parameter TYPES are its own, slot by slot (the identity of
     6.3.2: with `TMyCard = Cardinal`, `P(A: TMyCard)` faces `P(A: Cardinal)`,
     and with `TMyCard = type Cardinal` it does not; the count alone decides
     nothing). A BARE header - no list and no result type - faces the name's
     one declaration, whatever its parameters, when the name is not
     overloaded, and the overload WITHOUT parameters when it is; a lone
     declaration that says `overload` is overloaded.
  2. *It faces none.* A QUALIFIED header opens no routine of its own: it is
     `E2037 Declaration of 'M' differs from previous declaration` at the
     heading, and the method it did not complete is `E2065` (the note
     above) - `procedure TC.P(A: string)` and `TC.P(A, B: Integer)` for a
     declared `P(A: Integer)`, `TC.P()` for it, a third `TC.M(A: Char)` beside
     two overloads, a bare `TC.M;` where no overload of M is parameterless. An
     UNQUALIFIED header is a new declaration, an overload of the name: without
     `overload` it is `E2254 Overloaded procedure 'P' must be marked with the
     'overload' directive` where the earlier declaration says the word and
     `E2267 Previous declaration of 'Q' was not marked with the 'overload'
     directive` where that lacks it too (`procedure Q(A: string)`, `Q(A, B:
     Integer)` and `Q()` after `procedure Q(A: Integer); forward;`; a bare
     `procedure P;` beside two overloads with parameters), and the declaration
     left open stays E2065 at its name. With the word it is the new overload:
     beside an interface `function P(A: Integer): Integer; overload;`,
     `function P: string; overload; begin ... end;` in the implementation
     compiles, and `P` / `P()` call it while `P(1)` calls the interface one;
     `P(A: string); overload;` beside `P(A: Integer); overload;` is a new
     overload of the same arity. Its body sees its own parameters alone.
  3. *It faces one.* The two headers are one routine, and what the completion
     writes repeats the declaration - anything else is `E2037` at its name:
     - each parameter's NAME, letter case aside (`procedure W(B: Integer)` for
       `W(A: Integer); forward;`, a method's `TC.M(B: Integer)`), and its mode
       (`Q(var A: Integer)` for `Q(A: Integer)`, `P(A: string)` for `P(const
       A: string)`). The grouping is free (`(A: Integer; B: Integer)` for `(A,
       B: Integer)`), and a type may be written by any of its names (`a: TI`
       for `A: Integer` with `TI = Integer`, a result `LongInt` for
       `Integer`);
     - the result type (`function Q: string` for `function Q: Integer`) and
       the word: a `procedure` completing a forward `function` is E2037; a
       method's heading with the other word, or with `class` where the
       declaration has none and the reverse, faces nothing (step 2: E2037 and
       E2065);
     - a default value: it may be omitted, never added or changed (6.2.5);
     - the calling convention: it may be omitted (`procedure U(A: Integer);
       stdcall; forward;` completed by `procedure U(A: Integer);`), never
       added or changed (`procedure V(A: Integer); stdcall;` for a plain
       forward, `stdcall` for `cdecl`; `register`, the default, may be
       written).

     A bare header repeats nothing, and its body sees the declaration's
     parameters by their names, and `Result`: `procedure TFoo.Bar;` for a
     class-declared `procedure Bar(AParam: Integer);` uses `AParam` freely, as
     the completion of a plain `forward` does - dropping the list is not
     having zero parameters. A function's header drops the list and the result
     type together or neither: `function S(A: Integer);` for a forward
     `function S(A: Integer): Integer` is E2023 (6.1.1), and `function S:
     Integer` is a header of zero parameters (step 1; E2267 there). Beside
     `procedure M(A: Integer); overload;` and `procedure M; overload;`, a bare
     `procedure TC.M;` is `M;` - `A` is not in its body, and a local named `A`
     compiles. Overloaded forwards (`procedure F(A: Integer); overload;
     forward;` beside `procedure F(A: string); overload; forward;`) are each
     completed by the header with their parameter types, in any order.
  - *The directives of a completing header.* A routine's completion may add
    `inline`, `overload`, `noreturn`, `assembler`, `export` and a hint
    directive (`deprecated`); a bare `procedure N; overload;` after `procedure
    N(A: Integer); forward;` still completes N. A METHOD's implementation
    heading takes `noreturn`, `deprecated`, `platform`, `assembler`, `export`
    and `register`, and refuses the directives of its declaration: `overload`
    and `inline` are `E1030 Invalid compiler directive: 'OVERLOAD'`
    (`'INLINE'`, 6.4.1) whether or not the declaration says them, `virtual`
    and `static` `E2070 Unknown directive`, and `forward` is E2004 with the
    E2065 (`procedure TC.A10; forward;`).
  - A `class operator` heading is paired with the operator, never with a
    method of its name (a record's `Add` method beside its `class operator
    Add`). See ch.11 §11.1.3 for the method-pairing rule this interacts with.
- *One body a method.* A second implementation of a method
  (`procedure TR.P; begin end;` twice) is `E2004 Identifier redeclared:
  'TR.P'` at the second heading, named with its qualifier; a `class
  operator` by the compiler's name of it (`'TV.&op_Addition'` for `Add`).
  dcc64 37.0, 2026-12-15.
- *AST:* link the forward header to its later body; one logical routine.

---

## 6.2 Parameters

> The parameter modifier determines **how the argument is bound** (by value, by
> reference, read-only) - central to both semantics and codegen. A parameter
> takes ONE modifier: `const var X` and `var const X` are `E2029 Identifier
> expected`; `const out X` reads `out` as the name (`E2029 ';', ')' or '='
> expected but identifier 'X' found`), `out const X` is `E2067 Missing
> parameter type` (`out` is a directive and a legal name, 6.2.4).
>
> Each `;` of the list is followed by a parameter: `procedure P(A:
> Integer;)` is `E2029 Identifier expected but ')' found` at the `)`
> (dcc64 37.0, 2026-12-02).

> ⚠️ **The order in which actual-parameter expressions are evaluated is
> unspecified by the language** - code must not rely on any particular order
> for side effects. The two compilers differ for one call: for
> `F(SideEffect(1), SideEffect(2), SideEffect(3))` of a `register` routine
> dcc32 evaluates the arguments right to left (`eval 3`, `eval 2`, `eval 1`)
> and dcc64 left to right (`eval 1`, `eval 2`, `eval 3`); the call itself
> receives them in their written positions on both. (dcc64 / dcc32 37.0,
> 2026-11-29.)

> ⚠️ **A routine's heading does not see the routine's own names** (the
> lookup rule: 3.3.2). The type
> slots of the heading - every parameter's type, a default value, the result
> type - are looked up OUTSIDE the routine: neither a parameter nor a local
> declaration hides a type there. `function F1(tfoo: Integer): TFoo`,
> `procedure F2(tfoo: Integer; Y: TFoo)`, `function F3(const tfoo: TFoo):
> TFoo`, a local `var tfoo: Integer` beside a result type `TFoo`, a
> `class operator Implicit(const foo: IFoo<T>): Foo<T>` whose parameter is
> spelled like the result type, and a `class function
> Bar.From<T>(...): Bar<T>` with a local `bar: TBar` all compile. Only the
> routine's own generic parameters (`M<U>(...): U`) are in reach there.
> (dcc64 37.0, 2026-10-08.)

- *A parameter named twice* (`procedure P(X: Integer; X: string)`, letter
  case aside: `(Abc, ABC: Integer)`) is `E2004 Identifier redeclared: 'X'`
  at the second name - in every heading that writes the list, a `forward`
  or a class's declaration and the implementation alike - and once more
  at the `begin` of a body that follows, the list declared again there
  (dcc64 37.0, 2026-12-15; one row a line, so not where the `begin`
  stands on the heading's line).

### 6.2.1 Value parameters

| | |
|---|---|
| **Introduced** | Pascal (pre-1995) |
| **Deprecated** | - |
| **Status** | ✅ Current |

No modifier - the argument is **copied**; modifications inside don't affect the
caller.

```pascal
procedure P(X: Integer);   // X is a local copy
```

**Semantics & parsing notes**

- For managed types (strings, dynamic arrays, interfaces), the copy is reference-
  counted, not a deep copy.

### 6.2.2 `var` (reference) parameters

| | |
|---|---|
| **Introduced** | Pascal (pre-1995) |
| **Deprecated** | - |
| **Status** | ✅ Current |

Pass by reference; the callee reads and writes the caller's variable.

```pascal
procedure Swap(var A, B: Integer);
```

**Semantics & parsing notes**

- ⚠️ *The argument is a VARIABLE of the parameter's identical type* - no
  implicit conversion, and an operand of class V (4.14, which owns the
  classification of operands). Whatever is no variable is `E2197 Constant
  object cannot be passed as var parameter`, a value with storage (class A) as
  much as a pure value (class T): against `procedure P(var X: Integer)`,
  `P(5)`, `P(A + B)`, `P(GetVal())` for a function, a typed constant under
  `{$J-}`, a `const` parameter passed on, `P((I))` and - critically - a
  **property**, even one with a `write` specifier that is read from a field
  (`P(Foo.Val)`): `Foo.Val := X` is a legal assignment, and still the property
  is no variable. An `out` parameter and an untyped `var` / `out` one (6.2.7)
  alike. dcc32 37.0; dcc64 37.0, 2026-12-20.
- ⚠️ *"Identical type" is type IDENTITY (2.6.1), checked for `var` and `out`
  alike* (dcc64 37.0): a mismatch is `E2033 Types of actual and formal var
  parameters must be identical: Integer and Byte`, also for an argument that
  would merely widen (`Byte`, `Cardinal` against `var X: Integer`), a
  DESCENDANT class against `var X: TB` (`TB and TD` - no polymorphism through
  `var`), a distinct type (`type Integer`), `AnsiString` against `var S:
  string`, and `out X: Integer` with a Byte. A weak alias (`TAl = Integer`) is
  the same type and passes. A VALUE typecast of a variable that keeps its size
  is a variable (4.14) and is how code adapts: `PB(TB(D))` and
  `PV(Integer(C))` for `C: Cardinal` compile. dcc64 37.0, 2026-10-30.
  - The message names the FORMAL type first, then the actual one (its own
    convention for a type's name: 2.6.4). What is one type under several names
    is 2.6.1's table; in E2033's terms the untyped Pointer and a typed pointer
    are two types either way (`Pointer and PByte`, `PByte and Pointer`), as
    are two typed pointers to one base, under `{$T+}` too (`PInteger and
    PInt2`, 10.1.5), `Variant and OleVariant`, `string and WideString`,
    `TArray<Integer> and array of Integer`; the predefined names of one type
    are one type - `var C: Cardinal` takes a LongWord, `var F: TextFile` a
    Text, `var P: PChar` a PWideChar, `var N: NativeInt` an Int64 on Win64 and
    an Integer on Win32 (the other is `Int64 and Integer` / `Integer and
    Int64`). dcc64 / dcc32 37.0, 2026-11-20.
  - ⚠️ *`var X: ShortString` is an OPEN STRING parameter under `{$P+}`,* the
    default (1.3.1): its type is System's `OpenString`, not ShortString - `var
    X: OpenString` beside it is `E2004`. Everything said of it follows from
    that identity: it takes a variable of ANY short string type (a
    `string[10]`), it declares beside a value `X: ShortString` as another
    parameter list (6.3.2), and it ranks as 6.3.6 says. Under `{$P-}` it is a
    ShortString parameter: a `string[10]` variable is `E2033 ... ShortString
    and TS10`, and the same pair of declarations is E2004. `out X:
    ShortString` is no open string under either state (E2033 for a
    `string[10]`; beside a value `X: ShortString` E2004), and `var X:
    OpenString` is one under both. dcc64 37.0, 2026-12-20, 2026-12-21.
- *`@X` as a `var` argument* (dcc64 37.0, 2026-11-20): `@P` of a
  procedural VARIABLE is the variable itself (4.8), so against `var P:
  Pointer` - or an untyped `var` - it is a
  variable: under `{$T-}` it compiles, under `{$T+}` it is `E2033 ...
  Pointer and Pointer`. That holds for a variable whose procedural type is
  written inline (`var PV: procedure(); cdecl`), a named one, and a TYPED
  CONSTANT of procedural type under `{$J+}`, which is a variable (1.3.1;
  a local `const P: procedure(); cdecl = nil;` passed as
  `Take(@P)` to `var X: Pointer`); under
  `{$J-}` that constant is `E2197`. `@X` of any other variable, an
  Integer typed constant, a routine (`@L`), and `Addr(V)` are values:
  `E2197` under every `$J` / `$T`.
- *In an overload set* a candidate whose `var` / `out` parameter the
  argument does not match - another type, or no variable - is not viable,
  and the call goes to another overload with no E2033 (6.3.4).

### 6.2.3 `const` parameters (and `const [Ref]`)

| | |
|---|---|
| **Introduced** | `const` Delphi 1; `[Ref]` attribute ~XE2 |
| **Deprecated** | - |
| **Status** | ✅ Current |

`const` = read-only parameter; the compiler may pass by reference for efficiency.
The `[Ref]` attribute forces by-reference passing. A `const` managed
parameter takes no reference (20.3.3).

```pascal
function Hash(const Data: TBytes): Cardinal;
procedure Draw(const [Ref] R: TRect);      // guaranteed by-reference
```

**Semantics & parsing notes**

- Inside the body a `const` parameter is a value with storage - an operand of
  class A (4.14): assigning to it is `E2064 Left side cannot be assigned to`,
  for `X := 1` and for a field of a `const` record parameter (`R.F := 1`)
  alike; passing it on to a `var` or `out` parameter is `E2197 Constant object
  cannot be passed as var parameter`; using it as a `for` counter is `E2064`
  too (5.5.1); an untyped `const` parameter and `@` take it (`CU(X)`, `@R.F`).
  `const [Ref]` alike. dcc64 37.0, 2026-10-30, 2026-12-21.
  - *What is part of it* (dcc64 37.0, 2026-11-20): the parameter itself of any
    type (`O := nil` for a class too), a field of a record one at any depth
    (`R.S.G`, `with R do F := 1`, `(R).F`), an element of a static array one,
    also as a record's field (`R.A[0]`), of a `const` open array (`A[0] := 1`;
    a VALUE open array's element is the callee's copy and writable), a
    character of a `const` string (`S[1] := 'a'`; a `ShortString`, an
    `AnsiString`, a `WideString` one too). A variable stays one behind a
    reference: a dynamic array's element (`D[0]`, `R.D[0]`), a class
    instance's field (`O.F`), a dereference (`P^`, a `const` PChar's `P[0]`)
    compile.
  - *A character of a string that is no variable is none either* (dcc64 37.0,
    2026-11-25): beside the `const` parameter's and its field's (`R.S[1]`), a
    function's result's (`GS[1]`), a parenthesized string's (`(S)[1]`), a true
    constant's and a typed one's under `{$J-}` (`KS[1] := 'a'`, 3.2.2) are
    E2064; a value or `var` string's is writable.
  - *The intrinsics that write* judge their operand as `:=` does (4.14 lists
    them and what each says to an operand of each class - a property is E2064
    for them, field-backed or not, 13.1.1): `Inc(X)`, `Dec(C, 2)` of a Char,
    `Inc(R.F)`, `Inc(A[0])`, `Inc(S[1])` of the `const` parameters above are
    E2064, and so is `Include(S, e1)` / `Exclude` for a `const` set parameter
    - of no set (`Include(X, 1)`) E2008 comes first. The other operands
      probed, each E2064 as the class says: `Inc(5)`, `Inc(nil)`, `Inc(a)` of
      an enumeration value, `Inc(K)`, `Inc(KT)` under `{$J-}`, `Inc(I + 1)`,
      `Inc((I))`, `Inc(F)` / `Inc(F())`, `Inc(Byte(I))` (`Inc(Cardinal(I))` of
      an Integer compiles), `Inc(CA[0])` and `Inc(CR.X)` of a typed constant,
      `Include([1], 2)`, a property (`Inc(O.X)`, `Dec(O.Y)`, `Inc(R.Idx[1])`,
      `Include(O.PS, 1)`, `with O do Inc(X)`). By the operand's TYPE (dcc64
      37.0, 2026-12-02): `Inc` / `Dec` of a variable of a real type (Currency
      and Comp too), of a string of any kind, of a dynamic array or of an
      interface is `E2064` as well; of a Variant it compiles; of a record or a
      class `E2015`, of a set, a static array, a file, a procedural type
      (`reference to` too) or a class reference `E2008`.
- `const [Ref]` guarantees reference passing (relevant for large records /
  interop). `[Ref]` is a compiler-recognized **parameter attribute**
  (ch.19 §19.3.3) and may be written **before or after** `const`
  (`[Ref] const X` / `const [Ref] X`, `const [Ref] ppResources:
  ID3D11Resource`).
- *A `const [Ref]` argument needs assignment compatibility, not type
  identity:* with `TDerived = class(TBase)` and `D: TDerived`, `P(D)`
  against `procedure P(const [ref] A: TBase)` compiles, while `Q(D)`
  against `procedure Q(var A: TBase)` is `E2033 Types of actual and formal
  var parameters must be identical: TBase and TDerived`. The parameter is
  read-only (`A := nil` in the body is `E2064 Left side cannot be assigned
  to`), which makes the wider argument safe; the contract is only the
  compiler's - a cast through the address (`TBase(Pointer(@A)^) := nil`)
  compiles and writes the caller's variable. dcc32 37.0; dcc64 37.0,
  2026-11-29.
- ⚠️ *Not Delphi:* another dialect's `constref` keyword, the equivalent of
  `const [Ref]`, is no word of the language. dcc reads it as a value
  parameter's
  NAME: `procedure P(constref X: Integer)` is one `E2067 Missing parameter
  type` (6.2.7), and `X` is still declared - `X := 1` in the body compiles
  (dcc64 37.0, 2026-11-20).

### 6.2.4 `out` parameters

| | |
|---|---|
| **Introduced** | Delphi 3 (COM-era) |
| **Deprecated** | - |
| **Status** | ✅ Current |

By-reference output parameter; the incoming value is not meant to be used. An
argument of a managed type is cleared before the callee's body runs (a string
variable holding `'kept'` reads as `''` there); one of an unmanaged type is
not touched - the callee reads the caller's value (an Integer holding 77
reads as 77; dcc64 37.0, 2026-11-29). A managed `out` argument is finalized
at the call site before the callee runs (20.3.3).

```pascal
procedure GetSize(out W, H: Integer);
```

**Semantics & parsing notes**

- `out` is a **directive** (B.4.2), keyword only in this position. Like `var`, the
  argument must be a variable of the identical type (6.2.2).
- ⚠️ *`out` is also a legal parameter NAME* (dcc64 37.0, 2026-10-01):
  `procedure P(out: Integer)` declares a value parameter named `out`, and
  `procedure Q(out out: Integer)` an `out` parameter named `out`. The word is
  the modifier exactly when a name or an attribute group follows it
  (`out [Ref] X` compiles, as `var [Ref] X` and `const [Ref] X` do). `var` and
  `const` are reserved words: `(var: Integer)` is E2029. One modifier per
  parameter, and what `const out X` / `out const X` read as: the head of
  6.2.

### 6.2.5 Default (optional) parameters

| | |
|---|---|
| **Introduced** | Delphi 4 |
| **Deprecated** | - |
| **Status** | ✅ Current |

A trailing value parameter may specify a default constant, making it optional.

```pascal
procedure Show(Msg: string; Modal: Boolean = True);
```

**Semantics & parsing notes**

- ⚠️ *Trailing-only rule:* once one parameter has a default, **all following**
  parameters must too. Defaults must be **constant expressions** and are only
  allowed on value/`const` parameters (not `var`/`out`). Enforce both: a
  parameter without a default after one with it is `E2238 Default value
  required for 'B'`, a default on a `var` or `out` parameter `E2239 Default
  parameter 'A' must be by-value or const`. An argument cannot be skipped
  to reach a later default: `E1(, 3)` is `E2029 Expression expected but ','
  found`. dcc64 37.0, 2026-10-30.
  - *Which types take a default, and which value* (dcc64 / dcc32 37.0,
    2026-11-20):

    | parameter type | default |
    |---|---|
    | an ordinal, an enumeration, Char, a real, a string, a set | a constant expression of the type (`['a'..'z']`, `[e1]` for a set), converted as an assignment's value: one of another kind is `E2010` at the value (`A: TE = 1` is `'TE' and 'Integer'`, `A: Integer = 'x'` `'Integer' and 'Char'`, `A: TE = f1` `'TE' and 'TF'`, `A: Byte = e1` `'Byte' and 'TE'`), one out of range `E1012` (dcc64 37.0, 2026-12-16) |
    | a pointer, a class, a class reference, an interface | `nil` (`A: IInterface = nil`) - the one constant such a type has |
    | PChar | `nil` only: a string or character constant is an address - `= 'abc'`, `= 'a'`, `= KS` of a true constant and a `PAnsiChar`'s `= 'abc'` are `E2026 Constant expression expected` (dcc64 37.0, 2026-12-15) |
    | a dynamic array | `nil` (`A: TArray<Integer> = nil`), or the EMPTY `[]`, which is its `nil`: `A: TArray<Integer> = []`, `A: TDA = []` and an alias of it, `const A: TStringDynArray = []`, `const A: TArray<TR> = []` for a record TR, `A: TG<Integer>.TArr = []`. A `[...]` with elements is E2026 whatever they are (`[1]`, `[1, 2, 3]`, `[X]` and `[XS]` for true constants X, XS), and so is a typed constant of the array type (`= DefArr`); `([])` in parentheses is `E2010 'TArray<Integer>' and 'Set'` |
    | a `Variant` / `OleVariant`, a record (`TGUID`, `TPoint`; also `R: TPoint2 = Origin` for a typed constant of the record type), a static array (`A: TArr3 = nil`), an `object` type, an open array (`array of Integer = nil`), an untyped parameter (`const A = nil`) | none: `E2268 Parameters of this type cannot have default values` |

  - *The checks* (dcc64 37.0, 2026-11-20, 2026-12-10, 2026-12-20). Every
    parameter list is checked on its own - a routine's, its `forward` or
    interface declaration and its implementation each (a body header that
    alone has the default gets its error and no E2037), a method's in the
    class and at its body, a procedural type's (`procedure(var A: Integer =
    0)`, `procedure(A: Variant = 1) of object`), a nested routine's, a method
    of a generic. A group of names with `= value` gets exactly ONE error, the
    first of these that applies:
    1. `E2268 Parameters of this type cannot have default values`, at the
       name, once for a list of names: the type takes no default (the table) -
       an untyped parameter of any mode too, whose `= value` is parsed
       whatever it is (`const A = 1 + 2`, `var A = nil`, `const A, B = nil`),
       and `A, B: Variant = 0`, `out A: Variant = 1`, `A: Variant = V` for a
       variable;
    2. the value's own error, at the value: `E2026 Constant expression
       expected` for one dcc does not fold to a constant (B.10), whatever the
       parameter's type - a variable (global, local of the routine around, a
       class var `TK.CV`, a field `R.F`), a typed constant under `$J-` and
       `$J+` alike, a resourcestring, a call of a declared function (`= F`, `=
       F(1)`), `@V`, an operator over one (`= V + 1`); `A: string = V` of an
       Integer `V` is E2026, not E2010, and so are `A: TObject = O`, `A: PChar
       = PC` - else the error the table gives a constant the type does not
       take (E2010, E1012, E2026). The list's own names are not in reach: `(A:
       Integer; B: Integer = A)` is `E2003 Undeclared identifier: 'A'`. A
       literal, a true constant, `nil`, a set or string constant and an
       intrinsic over constants (`SizeOf(Integer)`, `Ord('a')`, `High(Byte)`,
       `Length(K)`, `S + [3]`, `K + 'c'`) compile;
    3. `E2237 Parameter 'B' not allowed here due to default value`: the group
       has more than one name. The row names the LAST name, at it (`(A, B, C:
       Integer = 0)`: `'C'`), once per group (`(A, B: Integer = 0; D, E:
       Integer = 1)` gives `'B'` and `'E'`);
    4. `E2239 Default parameter 'A' must be by-value or const`: a `var`, `out`
       or `const [Ref]` parameter (`const [Ref] A: Integer = 0`).

    So the mode is judged last: `var A: Integer = 'x'` is the E2010 alone,
    `var A: Byte = 300` the E1012, `var A: TArray<Integer> = [1]`, `var A:
    Integer = V` and `var A, B: Integer = V` the E2026, `var A, B: Integer =
    0` and `out A, B: Integer = 0` E2237, `A, B: Byte = 300` E1012, `A, B:
    Integer = 'x'` E2010, `A, B: TArray<Integer> = [1]` and `A, B: Integer =
    V` E2026, `A, B: array of Integer = nil` E2268.
  - *Which group HAS a default,* for the trailing-only rule: exactly one that
    is ONE name of a value or plain `const` parameter with `= value`,
    whichever of the errors above it got. Every parameter after such a group
    that writes no `= value` is `E2238`, each named (`(A: Integer = 1; B:
    Integer; C: Integer)` gives two), an untyped one too (`(A: Integer = 1;
    const B)`), a `var` one too (`E2238 'C'`, not E2239). So `(V: Variant = 1;
    B: Integer)` is E2268 then E2238, `(const A = nil; B: Integer)` and
    `(const A = nil; const B)` the same, `(A: Integer = V; B: Integer)` E2026
    then E2238, `(A: Byte = 300; B: Integer)` E1012 then E2238, `(A: Integer =
    'x'; B: Integer)` E2010 then E2238 - while a group of two names, or a
    `var` / `out` / `const [Ref]` one, is no default and the parameter after
    it gets nothing: `(var A: Integer = 0; B: Integer)` is E2239 alone,
    `(const [Ref] A: Integer = 0; B: Integer)` too, `(out A = nil; B:
    Integer)`, `(var A = nil; var B)` and `(const A, B = nil; C: Integer)`
    E2268 alone, `(var A: Integer = V; B: Integer)` and `(A, B: Integer = V;
    C: Integer)` E2026 alone, `(A, B: Integer = 0; C: Integer)` E2237 alone,
    `(A, B: Byte = 300; C: Integer)` E1012 alone, and `(X: Integer = 1; A, B:
    Integer = 0; C: Integer)` E2237 then E2238 'C' - for X's default.
  - *A type parameter takes no default:* in a generic, `procedure M(A: T =
    1)`, `(A: T = V)` and, with a `class` constraint, `(A: T = nil)` are
    `E2268` at the name, whatever the value (dcc64 37.0, 2026-12-10).
  - *A default across a declaration and its completion* (a `forward` or
    interface declaration and the body's header; dcc64 37.0, 2026-11-29):
    the completing header may OMIT the default - the declaration's is
    used (`P(A: Integer = 1); forward;` completed as `P(A: Integer)`: `P;`
    passes 1) - or repeat it with the same VALUE, however spelled (`= 1`
    completed as `= 0 + 1` or as `= K1` for `const K1 = 1`, and the
    reverse, compile). Another value is `E2037 Declaration of 'P' differs
    from previous declaration` (`= 1` then `= 2`, `= 'a'` then `= 'b'`),
    and so is a default the completion adds where the declaration has
    none - the call without the argument is then `E2035`.
- ⚠️ *A default takes ONE name* (E2237, check 3 above; dcc64 37.0,
  2026-12-02). So `(A: T = X)` - one name, a type, a default - and `(A, T: X)`
  - two names and a type - are both valid and both three identifiers: a tree
  that keeps them as sibling nodes must mark where the names end (3.1.1).
- *The count against one routine.* More arguments than parameters is `E2034
  Too many actual parameters`, fewer than the parameters that have no default
  `E2035 Not enough actual parameters`, for a routine that is not overloaded -
  beside the arguments' own type errors, where the rule for rows of one line
  lets both show; an overload set says E2034 past its longest candidate alone
  and E2250 otherwise. The rule, with what counts as not overloaded (a System
  routine, a call through a procedural value), is 6.3.1's.
- In an overload set a parameter left to its default takes no part in the
  ranking, so two overloads may collide at the call alone (`E2251`, 6.3.5).
- ⚠️ *A trailing comma at the call site is accepted in ONE case*
  (dcc32 36.0 and 37.0, 2026-09-16; the DocWiki only
  states that empty slots such as `SomeFunction(,,X)` are illegal): `H(1, 2,)`
  compiles when the callee is not overloaded, every parameter is supplied,
  and the LAST parameter has a default - the empty slot reads as "the default,
  already given". Everything else is an error: a parameter
  still due gives `E2029 Expression expected but ')' found` (`G(True, 1,)`
  with two defaults), no default on the last parameter or an overloaded
  callee gives `E2034 Too many actual parameters` (`P(1, 2,)`, `H(1, 2,,)`),
  an empty slot anywhere else is E2029 (`H(,)`, `H(1,,2)`) while it
  stands within the parameter list, and E2034 once it stands past the last
  parameter of the set's longest routine: `K(1,, 2)` and `K(1,,)` for a
  one-parameter K, `H(1, 2,, 3)` and, over overloads of two parameters at
  most, `H2(1, 2,,)` are E2034, `H2(1,,)` E2029 (dcc64 37.0, 2026-12-16).
  An index list never takes it (`X[0,]` is E2029).

### 6.2.6 Open array & `array of const` parameters

| | |
|---|---|
| **Introduced** | open arrays Delphi 1; `array of const` Delphi 1/2 |
| **Deprecated** | - |
| **Status** | ✅ Current |

`array of T` as a parameter type accepts arrays of any length; `array of const`
accepts a heterogeneous list (variant-like `TVarRec`).

**Grammar**

```ebnf
ParamType  = ParamTName
           | "array" "of" ( ParamTName | "const" )  (* open array / array of const *) ;
ParamTName = TypeName | "string" | "file" ;         (* a type's NAME (B.11), never
                                                       a type expression *)
ResultType = TypeName | "string" ;
```

A parameter's type is a type IDENTIFIER (or one of the forms above), never a
type expression: `procedure P(A: 1..2)` is `E2029 Identifier expected but
number found`, `(A: eA..eB)` and `(A: K)` over an enum value or a constant
`E2005 '...' is not a type identifier` (a name that is no type, by the
position: 3.3.2). A function's result type and a
property's type take the same - `function F: 1..2` and `property X: 1..2`
are `E2029` - while a variable's, a field's or a type declaration's colon
takes any type, a subrange included (dcc64 37.0, 2026-10-15).
Every other type expression is `E2029` there as well: `set of Byte`,
`^Integer`, `string[10]`, `array[0..1] of Integer`, `procedure`, `record ...
end`, `class of TObject`, `type Integer` as a parameter's type; `array of
array of Integer` and `array of set of Byte` - an open array's element is a
name too; `set of Byte`, `string[10]` and `^Integer` as a result type. Such
a type is passed under a name declared for it.
A FILE type - the word `file`, `TextFile`, a named `TFI = file of Integer` -
is taken by a `var`, `const` or `out` parameter and as an open array's
element (`const A: array of file`); as a value parameter it is `E2002 File
type not allowed here` (`A: file`, `A: TextFile`, `A: TFI`), as a result
type `E2024 Invalid function result type`. `file of Integer` written in
place is no parameter type (`var A: file of Integer` is E2029; as a value
parameter the E2002 comes first). dcc64 37.0, 2026-11-29.

**Example**

```pascal
function Sum(const A: array of Integer): Integer;
procedure Log(const Fmt: string; const Args: array of const);
```

**Semantics & parsing notes**

- ⚠️ *`array of T` as a parameter ≠ a dynamic array type.* It is an **open array
  parameter** - distinct grammar and ABI (passes a pointer + high bound). Use
  `Low`/`High`/`Length` inside. Distinguish from a named dynamic-array type
  argument.
- `array of const` builds a `TVarRec` array; the literal `[a, 'b', 3]` at the call
  site is an open-array constructor, not a set.
- ⚠️ *What an `array of T` parameter accepts* (dcc64 37.0):
  - a static array, a dynamic array or an open-array parameter of element
    type `T` exactly - for `const`, value AND `var` open arrays (`PW(D)`,
    `PW(S)` compile against `var A: array of Integer`); a static `array[0..1]
    of Byte` for `array of Integer` is `E2010 Incompatible types: 'array of
    Integer' and 'array[0..1] of Byte'` - elements are not converted;
  - an open-array constructor `[1, 2]`, `[]`, `[I, B]` whose elements are
    assignment-compatible with `T` (`[1, 300]` for `array of Byte` is
    `E1012`); not for a `var` open array (`PW([1, 2])` is `E2197`);
  - ⚠️ a SINGLE VALUE of type `T`, as a one-element array: `P(I)` for an
    Integer `I` gives `Length(A) = 1`, `A[0] = I`, and through a `var` open
    array the callee writes `I` itself (`A[0] := 42` sets `I`); a record
    variable likewise, and a variable of an array type `T` for `array of T`
    (`Z(B)` for a `B: TBytes` and `Z(const A: array of TBytes)` gives
    `Length(A) = 1`). Which operands are single values goes by their class
    (4.14): a `var` / `out` open array takes a VARIABLE alone (class V); a
    value or `const` one a variable, a value with storage (class A) and, of
    the pure values, a CALL's value - the table below. "Of type T" is exact,
    for classes too: a TComponent VARIABLE for `array of TObject` is `E2010
    'array of TObject' and 'System.Classes.TComponent'` (the unit: 2.6.4), a Byte variable for `array of
    Integer` `'array of Integer' and 'Byte'`, as a `TArray<TComponent>` or an
    `array[0..1] of TComponent` is (`'array of TObject' and
    'TArray<TComponent>'`). Its rank in an overload set: 6.3.5 (class 2).
    dcc64 37.0, 2026-11-02;
  - NOT a `string` for `array of Char` (`E2010 'array of Char' and 'string'`).

  *What an argument that is no array gets, by the operand it is* (dcc64 /
  dcc32 37.0, 2026-11-25; the rows of classes A and of calls dcc64 37.0,
  2026-12-20, 2026-12-21, each case compiled alone):

  | the argument | for a value or `const` open array | for a `var` / `out` one |
  |---|---|---|
  | a variable of the element type (class V of 4.14: a name, a field, an element, a dereference, a size-keeping cast of one - `P(Integer(I))`, `P(+I)`) | a single value | a single value, written through |
  | a value with storage of the element type (class A): a typed constant under `{$J-}`, a `const` parameter, a parenthesized variable `(I)`, `(R).X`, a property read from a field, a cast that NARROWS a variable of 32 bits or less (`PY(Byte(I))`, `PE(TE(I))`, `PC(Char(I))`) | a single value (`P(KT)`, `P(CP)`, `P((I))`, `P(O.PF)`) | `E2197` (`W(KC)`, `W(CP)`, `W((I))`, `W(O.PF)`); a typed constant under `{$J+}` is a variable |
  | a CALL's value of the element type: a function's result, a property read by a getter, a record's own operator | a single value (`P(GI)`, `P(GI())`, `P(GA(1))`, `P(O.GetI)`, `P(O.PG)`, `PS(Copy(S, 1, 1))`, `PC(UpCase(C))`, `PD(Sqrt(D))`, `PR(R + R)` with `class operator Add`) | `E2036 Variable required` (`W(GI)`, `W(GI())`, `W(O.GetI)`, `W(O.PG)`, `WO(GI)`, `WR(R + R)`), a cast of one too (`W(Integer(GI))`) |
  | a field of a call's result (`GR().X`) | `E2036` | `E2197` |
  | a CONSTANT - any expression folded to a value, of any type, the element's or not: `P(5)`, `P(K + 1)`, `P(-5)`, `P(Ord('a'))`, an enumeration value, a string constant for `array of string`, `P(nil)`, `P('abc')` and `P(1.5)` for `array of Integer`, `PS(5)` for `array of string`, a folded intrinsic (`P(Low(AI))`, `P(SizeOf(I))`, `PE(High(TE))`) | `E2192 Constants cannot be used as open array arguments` | E2192 (`W(5)`) |
  | a CAST to the element type that is none of the above | a single value for a call's value of the cast's size (`P(Integer(GI))`); `E2036` when it WIDENS a variable (`P(Integer(E))`, `P(Integer(Wd))` of a Word), narrows a 64-bit one (`P(Integer(Q))`, `PY(Byte(Q))` of an Int64), changes a call's value's size (`PE(TE(GI))`, `PW(Word(GI))`, `PC(Char(GI))`, `PY(Byte(GI()))`), or casts an operator's or an intrinsic's value (`P(Integer(I * 2))`, `P(Integer(Succ(I)))`, `PE(TE(Ord(E)))`) | E2197 for one that changes a variable's size (`W(Integer(E))`) |
  | a cast to another type | a variable of that type: `P(Cardinal(I))` is `E2010 'array of Integer' and 'Cardinal'`, whatever it casts - a function's result, an operator's or an intrinsic's value (`P(Cardinal(GI))`, `P(Cardinal(I + 1))`, `P(Byte(Succ(I)))`, `P(TE(I))`) - but a constant's cast is a constant, E2192 (`P(Cardinal(5))`; dcc64 37.0, 2026-12-18) | |
  | a built-in OPERATOR's value | no rule was found, the cases: `E2036` for a string or Variant value of the element type (`PS(S + 'a')`, `PVr(V + 1)`, `PVr(-V)`, `PVr(I + V)`), for `not` of an integer of it - `not` keeps its operand's type (`PI(not I)`, `PY(not B)`, `PU(not U)`, `PQ(not Q)`) -, for a sign of an Int64 (`PQ(-Q)`; `PI(-I)` is E2010), a set operator (`PSe(S + S2)`), `OB as TC`, pointer arithmetic (`PB(P + 1)` of a PByte) and an if-expression (`PI(if B then I else I)`); `PCu(Cu * Cu)` of a Currency compiles as a single value; every other one `E2010 'array of T' and 'X'`, of the element type or not (`P(I + 1)`, `P(I * 2)`, `PD(D * 2)`, `PD(-D)`, `PQ(Q + Q)`, `PQ(Q shl 1)`, `PCu(Cu + Cu)`, `PB(not B)`, `PB(I > 1)`) | E2197 (`W(I + 1)`) |
  | an INTRINSIC's value | `E2036` for `Succ` / `Pred` of an enumeration value (`PE(Succ(E))`), `Chr(I)`, `Swap(I)` and `Sqr` of an integer; every other one E2010 (`PC(Succ(C))`, `P(Ord(E))`) | E2197 (`W(Succ(I))`, `WO(Abs(I))`) |
  | a variable of another type | `E2010 'array of T' and 'X'` naming it - an inline array by its shape (`'array[0..1] of Byte'`, `'array of Byte'`) | |

  A function's result of a dynamic array type is an array, no element: `W(GA)`
  for `GA: TArray<Integer>` compiles, and so does a dynamic array-typed
  property read by a getter; one read from a field is E2197 for a `var` open
  array (`W(O.AF)`; dcc64 37.0, 2026-12-20). One case stands apart:
  `PB(Boolean(I))` is E2036, though the cast narrows.

  *The type an E2010 names* - `'array of T' and 'X'` - is the value's type as
  the message NAMES it, which is not always the type it has (4.2.1): an
  integer operation's value is `'Integer'`, `'Int64'` where it is 8 bytes -
  `PY(B + B2)` and `PCard(C + C)` say 'Integer', `PU(U + U)` 'Int64', `PI(C +
  I)` 'Int64'; after `not` the operand's own type (`PI(not C)`: 'Cardinal'); a
  real one `'Double'` on dcc64 and `'Extended'` on dcc32 (`PD(D * 2)`, `PX(D *
  2)`, `PSg(Sg * Sg)`, `PR(D * 2)` for `array of Real`); a Boolean one
  `'Boolean'` (`PB(not B)`, `PVr(V = 1)`); a string or Variant one its type
  (`PI(S + 'a')`: 'string', `PI(V + 1)`: 'Variant', `PVr(O + 1)`:
  'OleVariant', `PC(Ch + Ch)`: 'string'); a Currency operation's value by
  4.2.1's table - `'Comp'` for `PCu(Cu + Cu)`, `PD(Cu + Cu)` and `PI(-Cu)`,
  'Double' for `PI(Cu * 2)`, 'Currency' for `PI(Cu * Cu)`. An intrinsic's
  value is named by the type it is given, which need not be the element's:
  `Succ` / `Pred` and `Abs` of an integer `Integer` - `Int64` for a 64-bit one
  (`PW(Succ(Wd))`, `PU(Abs(U))` of a Cardinal: `'array of Cardinal' and
  'Integer'`; `PQ(Succ(Q))` of a UInt64: `'Int64'`) -, of a character its type
  (`'AnsiChar'`), of a Boolean `Boolean`; `Ord` always `Integer` (of an Int64
  too); `Odd` `Boolean`; `Abs` / `Sqr` of a real `Double` (Win64, a Single or
  an Extended argument alike); `Round` / `Trunc` `Int64`; `Hi` / `Lo`
  `Integer`; `Length` of a string `Integer`, of a dynamic array and `High` of
  one `Int64` (Win64).

  *The report stands at the token after the argument,* and one token carries
  one report: in `P(1..3)` - no range - the constant `1` is `E2192` reported
  AT the `..`, and the syntax error that token is (`E2029 ')' expected but
  '..' found`) is not reported. So `P(1..J)`, `P(5 X)`, `P2(1..3, 1)` and a
  procedural variable's `V(1..3)` are E2192 too (with `P(5` and the `..` on
  the next line, at that line), while `P(I..J)`, `PI(1..3)` for `PI(I:
  Integer)` and an overloaded `PO(1..3)` are the E2029 at the `..`. The same
  holds for an argument's other verdicts: `P(I + 1 ..3)` is the E2010 of
  `P(I + 1)`, `PI('a' ..3)` its `E2010 'Integer' and 'Char'`. dcc64 37.0,
  2026-11-26.
- ⚠️ *Inside the callee an open array is no dynamic array:* `SetLength(A, 2)`
  is `E2008 Incompatible types`, `D := A` into a `TArray<Integer>` is `E2010
  'TArray<Integer>' and 'array of Integer'`, passing it to a dynamic-array
  parameter `E2010`, to an `array of const` `E2010 'array of TVarRec' and
  'array of Integer'`, and `A := nil` (a `var` open array) `E2010`. A `const`
  open array's element is not assignable (`A[0] := 1` is `E2064`), a VALUE
  open array's is (the callee's copy). Passing it on to another `array of
  T` parameter works. dcc64 37.0, 2026-10-30.
  The messages name the target first and the open array as `array of T`
  (`array of TVarRec` for `array of const`): `E2010 'TSA' and 'array of
  Integer'` into a static array, `'Integer' and ...`, `'Variant' and ...`,
  `'TArray<TVarRec>' and 'array of TVarRec'`; to a `var` parameter of a
  dynamic array type `E2033 ... TDA and array of Integer`; `Copy(A)` is
  E2008 like SetLength - with any arguments (`Copy(A, 0)`, `Copy(A, 0,
  1)`), of a value, `const`, `var` or `array of const` open array - but an
  `array of Char` / `array of AnsiChar` is a string to Copy (`Copy(AC, 1,
  1)` compiles; `Copy(AC)` is `E2035 Not enough actual parameters`, as for
  a string; dcc64 37.0, 2026-11-25). A STRING target takes an `array of Char` (`S :=
  AC` compiles), and `@A` is a pointer. Assigned to, a `var` open array
  takes nothing: another open array is `E2008`, `[]` `E2010 'array of
  Integer' and 'Set'`, `nil` `'array of Integer' and 'Pointer'`. dcc64
  37.0, 2026-11-20.
- ⚠️ *A dynamic array is no argument for `array of const`:* `K(A)` for `A:
  TArray<string>` - or a `TStringDynArray`, its alias - is `E2010
  Incompatible types: 'array of TVarRec' and 'TArray<string>'`. So beside
  `J(const A: array of const)` declared first, `J(A)` calls `J(const A:
  array of string)`, and `string.Join(',', A)` calls the `array of string`
  overload of `Join`, not the `array of const` one declared above it (nor
  the `IEnumerator<string>` / `IEnumerable<string>` ones). dcc64 37.0,
  2026-11-02.
  - Precisely, `array of const` takes what an `array of TVarRec` takes,
    and besides an open-array constructor of elements a TVarRec holds
    (below): a `TArray<TVarRec>` (`Length(A)` its length), an
    `array[0..1] of TVarRec`, a single TVarRec VARIABLE (one element) and
    an `array of const` parameter passed on compile; a `TArray<Integer>`, a
    `TArray<Variant>`, an `array[0..1] of string`, a string variable and an
    Integer variable are each `E2010 'array of TVarRec' and '...'`. So
    `array of const` is an open array of System.TVarRec
    for every argument but a `[...]`, which 6.3.7 ranks element by element.
    dcc64 37.0, 2026-11-02.
  - *What a constructor for `array of const` may hold:* an element of any
    type a TVarRec has a slot for - an integer of any size, a Char or an
    AnsiChar, a Boolean, a float, Comp or Currency, a string of any kind
    (ShortString and WideString too), a PChar or a PAnsiChar, a pointer
    (`@M` too), an object, a class reference (a class name), an interface,
    a Variant, a dynamic array, `nil`. An enumeration (a variable or a
    constant), a record, a set, a static array and a method (`O.Go`) are
    `E2150 Bad argument type in variable type array constructor`. dcc64
    37.0, 2026-11-02.
- ⚠️ *An array whose type is written INLINE* - a local or a field `A:
  array of string`, an inline static `array[0..1] of string`, a typed
  constant of such a type, an open-array parameter passed on - is an array
  of its element for all of the above, though no type name stands for it:
  it takes `array of string`, so beside `J(const A: array of const)`
  declared first `J(A)` calls `J(const A: array of string)` for each of
  them, and is `E2010` for `array of const` (`'array of TVarRec' and 'array
  of string'`) and for a `TArray<string>` parameter (`'TArray<string>' and
  'array of string'`: an inline array type is a type of its own, 8.1.1),
  so beside `T(const A: TArray<string>)` declared first `T(A)` calls `T(const
  A: array of string)`. An `array of const` parameter passed on, a local
  `array of TVarRec` and a static TVarRec array take `array of const`.
  dcc64 37.0, 2026-11-02.

### 6.2.7 Untyped parameters

| | |
|---|---|
| **Introduced** | Pascal/Turbo |
| **Deprecated** | - |
| **Status** | ⚠️ Legacy |

A `var`/`const`/`out` parameter with **no type** accepts any type.

```pascal
procedure FillZero(var Buf; Count: Integer);
```

**Semantics & parsing notes**

- Only `var`/`const`/`out` parameters may be untyped (a bare value param needs a
  type). Inside, the parameter is typeless and usually reinterpreted via a cast or
  `absolute`.
- A LIST of untyped names is legal in every mode: `procedure P(out A, B; var
  C, D; const E, F);` compiles, while a value list without a type is `E2067
  Missing parameter type` (dcc64 37.0). Hence `(const A, B)` - two untyped
  names - beside `(const A: B)` - one name of type `B`.
  ⚠️ The E2067 is reported once per parameter (dcc64 37.0, 2026-11-20), wherever its names end
  without a `:` - at `)` (`(A)`, `(A, B)`, `(A: Integer; B)`), at `;` (`(A;
  B: Integer)`), in a procedural type alike (`procedure(A: Integer; B)`), or
  at a second name with no comma between (`(A B: Integer)`, `(constref X:
  Integer)`). That second name is read on as the list's next: it is declared
  with the type that follows, and nothing more is reported for the
  parameter.
- *The argument must be addressable, even for `const`* - the mode asks for an
  operand class of 4.14 (dcc64 37.0, 2026-10-30, 2026-11-07, 2026-12-20; each
  case below compiled alone 2026-12-21):
  - *An untyped `var` or `out` parameter takes a variable* (class V; the
    by-reference family of 4.14), as a typed one does (6.2.2), and everything
    else is `E2197 Constant object cannot be passed as var parameter`: a
    literal (`V(nil)`, `PO(5)` for `out`, `U('abc')`), an operator (`U(I +
    1)`), a call's value (`U(GI())`), a routine's bare name (`U(GI)`), a
    property (`U(O.PI)`), a typed constant under `{$J-}` (`V(KC)`).
  - *An untyped `const` parameter takes what `@` takes* (the address family of
    4.14) - a variable or a value with storage (classes V and A: a typed
    constant, a `const` parameter, `(I)`, a property read from a field, an
    element, a dereference, a cast that keeps the size - `Integer(C)` for a
    Cardinal, `TComponent(O)`
    - or narrows a variable of 32 bits or less - `Byte(I)` for an Integer) -
    and every pure value (class T) is `E2036 Variable required`: a literal of
    a number (`PCU(5)`, `PCU(1.5)`), `nil`, a one-character literal (`'a'`), a
    true constant that is no string (`K5` with `const K5 = 5`, `True`, an
    enumeration value), an operator (`I + 1`, `S + S`, `@X`), an
    if-expression, a cast that WIDENS (`Integer(B)` for a Byte), narrows a
    64-bit variable (`Integer(Q)` for an Int64) or converts (`PChar(S)`),
    `Addr(X)`, a property read by a getter, and a CALL's value - `UC(GI())`,
    `UC(GA(1))`, `UC(O.GetI)`, `UC(GR())`, `US(GS())`, a field of one
    (`UC(GR().X)`).
  - *Where it differs from `@`:* a string literal of other than one character
    (`PCU('abc')`, `PCU('')`), a string constant (`PCU(KS)`) and a constant
    `[...]` (`[1, 2]`, `[]`; one that is none, `[I]`, is E2036) are taken,
    though `@` refuses each (E2036); a resourcestring is refused (`UC(RS)` is
    E2036) though `@RS` compiles.
  - ⚠️ *A routine's bare NAME passes the routine, not its result:* `UC(GI)`
    for a `function GI: Integer` compiles and the callee receives the
    routine's code address (`@A = @GI` inside), a function with parameters and
    a procedure alike (`UC(GA)`, `UC(Pr)`) - the name is no call for an
    untyped parameter (6.6.1). With the call written, `UC(GI())` is the E2036
    above. A METHOD's name has no such address: `UC(O.GetI)` and `UC(O.M)` are
    E2036.
  - `@A[I]` of a dynamic array is taken where `@X` is E2036; of a string, a
    static array or a PChar (`@S[1]`, `@P[1]`) it is E2036 too.
- *In an overload set* an untyped parameter ranks just above the
  argument's Variant line (6.3.5), a value that is no variable makes an
  untyped `var` / `out` candidate not viable, and an untyped `const` one is
  E2036 after the choice (6.3.4).

---

## 6.3 Overloading

### 6.3.1 The `overload` directive

| | |
|---|---|
| **Introduced** | Delphi 4 |
| **Deprecated** | - |
| **Status** | ✅ Current |

Multiple routines may share a name if marked `overload` and distinguished by
parameter signature.

```pascal
function Area(R: TRect): Integer; overload;
function Area(C: TCircle): Double; overload;
```

**Semantics & parsing notes**

- `overload` is a **directive** (B.4.2) and a `CallDirective` (6.5.1): it
  stands before or after the heading's `;`. *Parser impact:* none beyond
  recording the directive; resolution is semantic.
- *What may be declared under one name* - which parameter lists are the same,
  `E2004` / `E2252` / `E2301` for two that are, `E2254` / `E2267` for a
  missing directive, a completion against a new overload - is 6.3.2.
- *A call of an overloaded name is resolved in three steps:* the declarations
  that are candidates (6.3.3: the scope's own, the ancestors' and the used
  units' while `overload` is said); of those the viable ones, every argument
  of the call converting to its parameter (6.3.4); of those the best by the
  ranking rule (6.3.5), with the order inside each type family in 6.3.6 and a
  `[...]` argument in 6.3.7. With no viable candidate the call is `E2250 There
  is no overloaded version of 'F' that can be called with these arguments`;
  with no single best one `E2251 Ambiguous overloaded call to 'S'` (`S(1, 1)`
  against `S(X: Single; Y: Integer)` and `S(X: Integer; Y: Single)`).
  - ⚠️ *The argument count against the arguments' types - which error a call
    gets* (this note owns the rule; dcc64 37.0, 2026-12-11, 2026-12-16,
    2026-12-20, 2026-12-21):
    - *A routine that is NOT overloaded* - a unit-level routine, a nested one,
      one named through its unit, a method whose name says no `overload` (its
      set is its own declaration then, 6.3.3), a routine System declares that
      nothing nearer hides (3.3.2 step 7), and a VALUE of a procedural type (a
      variable, a field, a parameter, an element of an array of them), counted
      against the type's parameters. dcc raises a row for every argument that
      HAS a parameter and does not fit it, and then one for the count; what is
      printed of them is 1.3.6's rule for rows of one line (a row within 10
      columns of the last one printed is not said):
      - *the arguments:* a value or `const` argument that does not convert to
        its parameter as an assignment's value would (2.6.1) is `E2010
        Incompatible types: '<parameter type>' and '<argument type>'`, the
        argument named as an assignment's value is (`'Char'` for a
        one-character literal, `'Double'` for a real one on dcc64, `'Pointer'`
        for `nil`); a `var` / `out` argument is `E2033` or `E2197` (6.2.2), an
        untyped one `E2197` or `E2036` (6.2.7) - each at the token after its
        argument;
      - *the count:* MORE arguments than parameters is `E2034 Too many actual
        parameters`, on the line of the first extra argument - the extra ones
        are not judged (`P3(1, 2, 3, 'x')` of `P3(A, B, C: Integer)`) - and
        FEWER than the parameters that have no default `E2035 Not enough
        actual parameters`, at the `)`: `R.SetX(1, 2)` for `procedure SetX(AX:
        Integer)`, `R.GetX(1)` for a parameterless `function GetX`, `inherited
        P(A, 2)`, `O.M(1)` for `M(A, B: Integer; C: Integer = 0)`; `Move(A,
        B)` against `Move(const Source; var Dest; Count: NativeInt)` is E2035,
        `Move(A, B, 1, 2)` and `IOResult(1)` E2034, with no `uses` clause or
        with one; `V(1, 2)` and `A[1](1, 2)` for `procedure(X: Integer)` are
        E2034, `V()` and `A[1]()` E2035.

      So a call written compactly shows the type row alone, the count's row
      falling within 10 columns of it: `P2('a')` of `P2(X, Y: Integer)` (the
      E2010 and the E2035 both stand at the `)`), `P3('a', 2, 3, 4)`, `P3(1,
      2, 'x', 4)`, `O.SetX('a', 2)`, `O.M('a')`, `O.M('a', 'b', 3, 4)`, `PV(B,
      1, 2)` for a Byte and `var A: Integer` (E2033), `V('a', 2)`. Written
      wide, or over two lines, the same calls show both: `P3('a',` + 26 blanks
      + `2, 3, 4)` is the E2010 and the E2034 at one line, `P3('a',` + newline
      + `2)` the E2010 and, on the next line, the E2035; `PV(5,` + blanks +
      `1, 2)` E2197 and E2034. A method, a record method and a routine of
      another unit alike (`R.SetX('a')`, `AllocMem('a')`: `'Int64' and
      'Char'`). A `cdecl varargs` procedural type takes extra arguments like a
      varargs routine: `G(1, 2, 'x')` for `function(A: Integer): Integer;
      cdecl varargs` compiles.
    - *An overload set* - a lone routine that says `overload` is one. MORE
      arguments than its LONGEST candidate has parameters is the one E2034,
      the types not looked at: `Ovl(1, 2)` and `Ovl('a', 2)` over two
      one-parameter overloads, `O2('a', 2, 3, 4)` over `O2(A: Integer)` and
      `O2(A, B, C: Integer)`, `PO(1, 2)` for a lone overloaded `PO(A:
      Integer)` - no E2250. Every other call no candidate takes is `E2250`,
      whatever fails - a type (`PO('a')`), a count between two candidates'
      (`O2(1, 2)`), FEWER arguments than every candidate requires: `TK.F([1])`
      over `F(const A: string; const B: array of const)` and `F(const A:
      string; const B: array of const; const C: TFormatSettings)`,
      `S.Join(1)`, `P;` and `R.M;` over a one- and a two-parameter overload,
      `S.Replace('a')` of the string helper's two- and three-parameter
      `Replace`, `S.Format([1])` and `S.Format(1)` (TStringHelper declares one
      `Format`, with `overload`) - E2250, not E2035. Named with no arguments
      where a VALUE is due (`S := S.Substring`, `I := K.M` over `M(X:
      Integer)` and `M(X, Y: Integer)`, `I := S.IndexOf`), a set with no
      member callable so is E2250 too; one with one (`I := K.N`, `S :=
      S.Trim`) is its call (6.6.1).
- The result type is no part of an overload's identity (6.3.2) and none of the
  choice; a parameter left to its default takes no part in the ranking
  (6.3.5); a distinct type (`type Integer`, 2.5.1) is another type - a
  parameter list of its own and a conversion away from its base.
- ⚠️ *The call's value is the chosen overload's result,* judged where it goes
  as any value is (2.6.1): with `G(A: Integer): Integer` and `G(A: string):
  Integer`, `S := G(1)` for a string `S` is `E2010 Incompatible types:
  'string' and 'Integer'`; `I := UpCase('a')` is `'Integer' and 'Char'` (the
  WideChar overload of System's two, named Char); `E := FB(1)` over `FB(A:
  Byte): Byte` and `FB(A: Integer): Integer` names `'Byte'` and `E :=
  FB(300)` `'Integer'` - an integer literal takes the smallest parameter type
  that holds it (6.3.6). A method of a set named without arguments is its
  parameterless member's call (6.3.3): `Z := K.Two` over `Two: string` and
  `Two(A: Integer): Integer` is `'Integer' and 'string'`, `S := S.ToInteger`
  of the string helper `'string' and 'Integer'`; with type arguments written
  the generic member of that arity (16.5.1). A character literal past ASCII
  goes by the code page: over `FA(A: AnsiChar): AnsiChar` and `FA(A:
  WideChar): WideChar`, `FA('a')` takes the WideChar overload and `FA(#200)`
  the AnsiChar one. dcc64 37.0, 2026-12-18.
- *Generic methods in a set:* a generic method's overloads are filtered by
  their constraints before the ranking (16.5.1, step 5), and a plain and a generic
  overload that both accept the arguments are settled by 16.5.1.

### 6.3.2 Declaring overloads

| | |
|---|---|
| **Introduced** | Delphi 4 |
| **Deprecated** | - |
| **Status** | ✅ Current |

Declarations of one name in one scope may stand together when their parameter
lists differ and each says `overload`.

**Example**

```pascal
procedure P(A: Integer); overload;
procedure P(A: string); overload;            // another type: an overload
procedure P(A: Integer; B: Byte); overload;  // another count: an overload
// each of these beside the first is E2004 - the same parameters:
//   procedure P(const A: Integer); overload;    the mode does not count
//   function  P(A: Integer): string; overload;  nor does the result
//   procedure P(A: LongInt); overload;          one type under two names
```

**Semantics & parsing notes**

- ⚠️ *What "the same parameters" is:* the same count and, slot by slot, the
  identical type (2.6.1; what counts as one type in a call: 6.3.5).
  - The MODE does not count: a value, `const`, `var` and `out` slot of one
    type are one slot (`P(X: Integer)` beside `P(out X: Integer)`, `P(var A:
    Integer)` beside `P(A: Integer)`, `const A` beside a value `A`, `P(var X)`
    beside `P(out X)`), two untyped slots are one (`Z(var X)` beside `Z(const
    X)`), an untyped one is never a typed one's, and an open array and a `var`
    open array of one element are one.
  - One type under two names is one type (2.6.1's table): an alias is its
    target (`TI = Integer`, LongInt, a Win64 NativeInt beside Int64); a
    dynamic array instantiated from a generic is one type with every other
    such instance of its element (`TArray<Integer>`, `TG<Integer>.TItems` for
    `TItems = TArray<T>`, `TG<Integer>.TDyn` for `TDyn = array of T`, `TAI =
    TArray<Integer>`; 8.1.1). A distinct `type Integer` is another type and
    overloads.
  - The RESULT never counts: a procedure beside a function of the same
    parameters, and `function H: Integer` beside `function H: string`, have
    the same parameters. An overload's identity is its parameter types alone.
  - Another count is another list, also where defaults make calls of the two
    collide (6.3.5).
  - `var X: ShortString` under `{$P+}` is of the type OpenString (6.2.2), so
    beside a value `X: ShortString` it is another list and compiles (under
    `{$P-}`: E2004), and a ShortString variable takes the value one (6.3.6).
  - A generic method's CONSTRAINTS are no part of its parameter list: `M<T:
    class>(A: T)` beside `M<T: record>(A: T)` is `E2252 Method 'M<T:record>'
    with identical parameters already exists` (16.4.1); another count of type
    parameters is another method (`M<T>` beside `M<T, U>`). dcc64 37.0,
    2026-12-20, 2026-12-21.

  dcc64 37.0, 2026-11-29.
- ⚠️ *Two ROUTINES of a scope with the same parameters* are `E2004 Identifier
  redeclared: 'F'` at the later declaration - the diagnostic of any
  redeclaration, with or without `overload` on either (`T(X: Integer)` twice:
  E2004, no E2267) -, in a program, a unit section and a routine's own
  declarations alike: `function F(X: Integer): Integer; overload;` followed by
  `function F(X: Integer): string; overload;` (dcc32 / dcc64 37.0,
  2026-10-30). An implementation that completes an interface or `forward`
  declaration is no second one. `E2037` joins the E2004 only where the first
  of the pair is a `forward` still open: the second `forward` is then read as
  its completion with another mode - `E2037 Declaration of 'P' differs from
  previous declaration` and the E2004 at one line - and the second body is
  E2004 again (dcc64 37.0, 2026-11-29). Two `forward`s of one parameter
  list are E2004 at the second whether or not they say `overload`, and the
  body after them completes the first (`procedure Q; forward; procedure Q;
  forward; procedure Q; begin end;` is the one E2004, no E2267; dcc64 37.0,
  2026-12-11).
- ⚠️ *Two MEMBERS* of one class, record, object, interface or helper with the
  same parameters are `E2252 Method 'M' with identical parameters already
  exists` at the later - whatever the results (`F(X: Integer): Integer` beside
  `F(X: Integer): string`, a procedure beside a function), a `class procedure`
  beside an instance one, a constructor beside a procedure, in different
  visibility sections, two `message` methods, and with or without `overload`
  on either (an E2254 or E2267 is added when one lacks it - the next note).
  Not the same: a generic method beside a plain one (`G<T>(X: Integer)`, `G(X:
  Integer)`), another count (`H(X; Y = 0)` beside `H(X)`), a class constructor
  or destructor beside an instance one (`class destructor Destroy` beside
  `destructor Destroy; override;`), and a twin in an ANCESTOR - that one is
  hidden (`W1010 Method 'Z' hides virtual method of base type 'TB'` for a
  virtual one). Two `class operator`s of one name and parameters are E2252
  too, whatever the results - except `Implicit` and `Explicit`, whose result
  is part of the identity: `Implicit(A: TR): Integer` beside `Implicit(A: TR):
  string` compiles, and with the same result it is `E2301 Method 'Implicit'
  with identical parameters and result type already exists`. The E2252 is
  placed after the heading: on the line of its last directive, or on the next
  line when none follows the `;`. dcc64 37.0, 2026-11-23.
- ⚠️ *Which declaration is reported without `overload`,* each at the later
  declaration, the parameters the same or not (dcc64 37.0, 2026-11-23):
  - MEMBERS of one struct are judged each on its own against the first: a
    later member without the directive is `E2254 Overloaded procedure 'A' must
    be marked with the 'overload' directive`, else, when the first lacks it,
    `E2267 Previous declaration of 'A' was not marked with the 'overload'
    directive` - `A(X: Integer);` then `A(X: string); overload;` and `A(X:
    Char); overload;` is E2267 twice, three without the directive E2254 twice.
  - The ROUTINES of a scope (a program, a unit section, a routine's own
    declarations) keep one state instead: until a declaration has said
    `overload` - the first, or one already reported - the next is E2267, after
    it a later one without the directive E2254, so `P(X: Integer);` then `P(X:
    string); overload;` and `P(X: Char); overload;` is one E2267, and three
    without it E2267 then E2254. A `forward` is a declaration like any (`V(X:
    Integer); forward;` beside `V(X: string); overload; forward;` is E2267),
    an implementation completing one is none. The implementation section
    continues the interface's declarations of the name: an interface `A(X:
    Integer); overload;` with `A(X: string)` added in the implementation is
    E2254 there, an interface `B(X: Integer)` with `B(X: string); overload;`
    E2267.
  - A class constructor or destructor is no overload of an instance one
    (`class constructor Create` beside `constructor Create(X: Integer)`
    compiles); a generic method is one (`G<T>(X: T)` then `G(X: string)`:
    E2254). Overloads in an ancestor are not judged: they need the directive
    only to join the set (6.3.3).
  - An `override` carries the directive of the method it overrides: with `S(X:
    Integer); overload; virtual;` in the ancestor, `S(X: Integer); override;`
    beside `S(X: string); override;` compiles and beside a plain `S(X:
    string);` is E2254; with a plain `virtual` ancestor the override is
    unmarked - `S(X: string); overload;` after it is E2267, before it the
    override is E2254.
- ⚠️ *A completion or a new overload:* a header in the implementation section,
  or after a `forward`, completes the earlier declaration whose parameters are
  the same and is a new overload - which needs `overload` - when there is
  none; the decision, and what a completion must repeat, is 6.1.2's.

### 6.3.3 The candidate set of a call

| | |
|---|---|
| **Introduced** | Delphi 4 |
| **Deprecated** | - |
| **Status** | ✅ Current |

The declarations a call of an overloaded name chooses among: those of the
scope where the name is found, joined by the ancestors' and the used units'
for as long as `overload` is said.

**Example**

```pascal
type
  TA0 = class procedure Take(D: Double); overload; end;
  TB0 = class(TA0) procedure Take(A: Integer); end;            // no overload
  TC0 = class(TB0) procedure Take(const S: string); overload; end;
...
C0.Take(1);     // TB0's: its set joins TC0's, and ends the walk
C0.Take(1.5);   // E2250: TA0's Take is never reached
```

**Semantics & parsing notes**

- *The set starts where the name is found* (3.3.2): the declarations of the
  name in that scope - a routine's own declarations, a class with its helpers,
  a unit - and it grows by the three rules below. A declaration without
  `overload` found first is the whole set: it hides the rest, and an argument
  it does not take is `E2010`, not E2250.
  - *The rows of such a call* - an `E2010` or `E2033` for each argument its
    parameter does not take, and `E2034` / `E2035` for the count - are
    6.3.1's. A routine that says `overload` is a set even alone: `PO('a')` is
    `E2250`.
  - *A unit's own routine without `overload` is measured alone,* whatever a
    used unit declares under the name: with `procedure Foo(X: Integer);` and
    `procedure Bar(X: Integer);` in the program and `Foo(A, B: Integer);
    overload;` and `Bar(const S, T: string); overload;` in a used unit,
    `Foo(1, 2)` is `E2034 Too many actual parameters` and a bare `Bar;` is
    `E2035` - not the E2250 of a set; the program's `Baz(X: Integer);
    overload;` beside the unit's `Baz(A, B: Integer); overload;` takes
    `Baz(1, 2)`. dcc64 37.0, 2026-12-21.
  - *A name written with no arguments chooses in the same set* (6.6.1): with
    `TA.Data: TRA`, `TB = class(TA) Data(const S: string = ''): TRB` (no
    `overload`) and `TC = class(TB) Data(I: Integer): TRC; overload`, the
    target of `with C.Data do` is TB's `Data` - TA's parameterless one is
    hidden, and a field of TRA named in the body is `E2003`. An `override`
    level lets the walk go on: `TW.Data(I: Integer); override` over TV's
    overloaded `Data: TRA` and `Data(I: Integer)` leaves `with W.Data do`
    TV's parameterless one. A level the site cannot see hides nothing
    (3.3.2): a descendant's PRIVATE `Update(ACol, ARow: Integer);
    reintroduce;` and `Data(I: Integer): TRC` leave `G.Update;` and `with
    G.Data do` in another unit the ancestor's parameterless ones, and
    `G.Update(1, 2)` there is `E2034`. dcc64 37.0, 2026-12-21.
  - *A call written with its arguments chooses in the visible set alike*
    (11.2.1), after a dot, under `with` and for a bare name in a descendant:
    over TBase's `Update`, `Data: TRA`, `Take(const S: string)`, `Prot` and
    `Ov(const S: string); overload;` and TGrid's private `Update(ACol, ARow:
    Integer); reintroduce;`, `Data(I: Integer): TRC`, `Take(I: Integer)`,
    `Ov(I: Integer); overload;` and protected `Prot(I: Integer)`, another
    unit's `G.Update(1, 2)` and `G.Data(1).FC` are `E2034`, `G.Take(1)` is
    `E2010 'string' and 'Integer'` (`G.Take('x')` compiles), `G.Ov(1)` is
    `E2250` - the private overload is no candidate - and `G.Prot(1)` is
    `E2034` where `G.Prot;` compiles: a protected level the site cannot
    reach through G hides nothing either. In a descendant's method there
    the private levels are passed over the same way and the protected one
    is seen: `Prot(1)` compiles and `Prot;` is `E2035`. A `strict private`
    `Take(I: Integer)` is passed over in its own unit outside the class:
    `L.Take(1)` is `E2010`. Never `E2361` while a visible set exists. dcc64
    37.0, 2026-12-21.
  - ⚠️ *Passing a level over is the lookup's rule, for the level the set
    STARTS at* (3.3.2) - the nearest level with a member of the name the site
    can see. *Past that level every level joins and its directive counts,
    seen or not;* what the site cannot see is only no candidate. Over
    `TA.Take(D: Double): TRD; overload`, another unit's `TB = class(TA)`
    with a PRIVATE `Take(I: Integer): TRI` and `TC = class(TB) Take(const S:
    string): TRS; overload`:
    - TB's `Take` WITHOUT `overload` ends the walk though no call there can
      name it: `C.Take(1.5)` is `E2250`, TA's never reached. The same for a
      `strict private` level in the site's own unit, for a `protected` one
      reached through an instance in a foreign unit, for the name written
      with no arguments (`C.Par` over a hidden plain `Par(I: Integer)` and
      TA's parameterless `Par; overload` is `E2250`) and for a bare
      `inherited` (12.1.2).
    - TB's `Take` WITH `overload` joins and lets the walk go on, and is no
      candidate: `C.Take(1)` calls TA's `Double` one (the result is TRD) -
      silently. A level holding both a visible and a hidden overload is
      judged member by member: `Mix(I: Integer)` private beside a public
      `Mix(const S: string)` leaves `M.Mix(1)` to the ancestor's `Double`.
      A protected overload is a candidate in a descendant's method and
      through an instance of a class this unit declares, and none elsewhere.
    - Where NO visible candidate takes the arguments and a hidden one
      would, the rows are `E2625 Private member 'TB.Take' is inaccessible
      here` - said of a protected member too - and after it `E2010
      Incompatible types` measured against the set's first routine; with
      the count wrong as well, `E2034`, `E2494 Related method` and the
      E2010.
    - A member of the name that is NOT a routine - a field, a property -
      at a level past the first is climbed through, seen or hidden: under
      `TC.Fld(const S: string); overload`, TB's `Fld: Integer` leaves
      `C.Fld(1.5)` calling TA's `Fld(D: Double)`; a property `Prp` alike.
    dcc64 37.0, 2026-12-21.
- ⚠️ *An overload declared only in the IMPLEMENTATION section joins the
  interface section's set of the unit.* With a 3-parameter `Conv` in the
  interface and a 4-parameter `Conv` in the implementation, both call shapes
  compile inside that implementation; a call there bound to the nearer
  implementation-only `Pick(const S: string; B: Integer = 0)` still calls the
  interface's `Pick(A: Integer)` for `Pick(1)`. The implementation-only
  overload is not exported: an importer of the unit sees the interface
  section's overloads alone.
- ⚠️ *Across an ANCESTOR - an ancestor INTERFACE included - the set spans the
  hierarchy only while the declarations carry `overload`.* With `IBase`
  declaring `Take(const A: TSpot)` and `IMore = interface(IBase)` declaring
  `Take(const A: TArray<TSpot>)`, `M.Take(S)` compiles when both are marked
  `overload` and is `E2010 Incompatible types` when neither is - the derived
  declaration then hides the ancestor's.
  - *How far the search climbs:* the nearest ancestor's set joins when the
    derived set says `overload`, and the walk goes on while each joined set
    says it too; a joined set WITHOUT `overload` still joins, but ends the
    walk. With `TA0.Take(D: Double); overload;`, `TB0 = class(TA0) Take(A:
    Integer);` and `TC0 = class(TB0) Take(const S: string); overload;`,
    `C0.Take(1)` calls TB0's and `C0.Take(1.5)` is `E2250`; mark TB0's
    `overload` and `C1.Take(1.5)` calls TA0's. (Across units a set without
    `overload` does not even join - the next note; the two rules differ.)
  - *An `override` hides nothing:* `TDer.Foo(X: Integer); override;` (no
    `overload`) beside TBase's `Foo(X: Integer); overload; virtual;` and
    `Foo(const S: string); overload; virtual;` leaves `D.Foo('s')` calling
    TBase's string overload. An override is the ancestor's method, so the
    search goes on as if the set said `overload`. dcc64 37.0, 2026-10-12.
  - *A class or record HELPER is a level of its own*, searched before the type
    it helps: its set marked `overload` merges with the type's own set and the
    walk goes on as above; at an ancestor level both the helper's and the
    type's set join and only the type's own directive ends the walk - the
    helper active where the type directly below that level is declared, not
    the one active at the call (15.3.3).
    - *The three positions of a helper,* each over `TA.Take(D: Double): TRA;
      overload;`: `TB1 = class(TA1) Take(const S: string): TRB; overload;`
      with `TB1H = class helper for TB1 Take(const K: TKey): TRH; overload;`
      takes `B1.Take(KV)`, `B1.Take('s')` and `B1.Take(1.5)` one each - the
      helper's set found first, the type's, the ancestor's; `TA2H = class
      helper for TA2 Take(const K: TKey): TRH;` (no `overload`) declared
      above `TB2 = class(TA2) Take(const S: string): TRB; overload;` still
      joins at its level - `B2.Take(KV)` is the helper's, `B2.Take(1.5)`
      TA2's; and the same plain helper in front of the type the call names
      is the whole set - `A4.Take(1.5)` with `TA4H = class helper for TA4
      Take(const K: TKey): TRH;` is `E2010 Incompatible types: 'TKey' and
      'Double'`, TA4's own `Take(D: Double)` hidden. A helper a later unit
      declares for an ancestor is active for a call through that ancestor
      (`A1.Take('c')` takes the program's `TA1H.Take(C: Char); overload;`)
      and joins no set walking up through a type declared above it
      (`B1.Take('c')` stays TB1's string overload). dcc64 37.0, 2026-12-21.
- ⚠️ *Across UNITS, `overload` makes the bare name search on.* A bare name
  that finds a routine marked `overload` does not stop there: the search goes
  on through the rest of the search order (1.2.3) and the routines of that
  name it meets join the set - with `procedure F(X: Integer); overload;` in
  the unit and `procedure F(D: Double); overload;` in a used unit, a bare
  `F(1.5)` in the unit calls the used unit's `F`; without `overload` on the
  unit's own `F` the same call is `E2010`, and the search stops at the first
  `F` found. Two used units' overloads merge the same way (`F(1)` and `F(1.5)`
  take one each). Every declaration met on the way counts as used, whatever
  its kind and whether or not it is chosen: the compiled unit imports the used
  unit's unchosen overload, and a record type `F` of a used unit too, for a
  call that binds to the unit's own `F(Integer)`; a spelling qualified with
  the unit (`ThisUnit.F(1)`) looks in that unit alone and imports neither.
  dcc64 37.0, 2026-10-03.
  - A USED unit's name as the qualifier alike: with `UF(D: Double): TRA;
    overload;` in OvB, `UF(const S: string): TRB; overload;` in OvC and
    `UF(const K: TKey): TRC; overload;` in the program using OvB, OvC, the
    bare `UF(1.5)`, `UF('s')` and `UF(KV)` take one each, `OvB.UF(1.5)` is
    OvB's and `OvB.UF('s')` is `E2250` - OvC's and the program's sets are
    not searched. dcc64 37.0, 2026-12-21.
  - The search runs on into `System` and `SysInit` (3.3.2 step 7) like any
    used unit: with `function Pos(C: Char; const S: string; X, Y: Integer):
    Integer; overload;` in a used unit - or in the program itself, which uses
    nothing - `Pos('ab', 'xabc')` and `Pos('ab', 'xabc', 2)` call System's
    `Pos(const SubStr, Str: string; Offset: Integer = 1)`.
  - A routine met further on joins only when it is overloaded ITSELF: a
    program's `ParamStr(A, B: Integer): string; overload;` leaves System's
    plain `ParamStr(Index: Integer)` out, so `ParamStr(1)` is E2250; a
    program's `F(X: Integer); overload;` beside a used unit's plain `F(D:
    Double)` makes `F(1.5)` the same E2250. And a set found first without
    `overload` stops there: a used unit's plain `Pos(C: Char; ...4
    parameters)` makes `Pos('ab', 'xabc')` `E2010`, System's `Pos` never
    considered.
  - *A set met further on without `overload` ENDS the search,* it is not
    merely skipped: with units QA (`F(I: Integer); overload;`), QB (plain
    `F(D: Double)`) and QC (`F(const S: string); overload;`), a program using
    QA, QB, QC - searched QC, QB, QA - finds `F(1)` E2250: QB's F does not
    join, and QA's beyond it is never reached; the same three units with a
    routine G marked `overload` in each give `G(1)` QA's and `G(1.5)` QB's.
    dcc64 37.0, 2026-10-12.
  - *So does a declaration of another kind:* a variable, a type or a constant
    of the name in a unit on the way ends the search like a plain routine.
    With QA (`F(X: Integer); overload;`), QB (`var F: function(X: Integer):
    Integer;`, or `type F = record end;`, or `const F = 5;`) and QC (`F(X:
    Integer); overload;` and `F(const S: string); overload;`), a program
    using QC, QB, QA has QA's F alone: `F(1)` compiles - no tie with QC's
    `F(X: Integer)` (6.3.8) - and `F('s')` is E2250. dcc64 37.0, 2026-12-22.
- ⚠️ *An overload set does not cross an enclosing ROUTINE or CLASS scope.* The
  search-on of the note above runs over unit-level sets only. A method of the
  class the body belongs to, or a routine nested in the caller's routine,
  hides a same-named unit-level set even when every declaration carries
  `overload`: with a global `procedure M(const S: string); overload;` and `TC
  = class procedure M(A: Integer); overload; procedure Go; end`, `M('x')` in
  `TC.Go` is E2250; a nested `procedure N(A: Integer); overload;` makes
  `N('x')` the same E2250 beside the global `N(const S: string); overload`
  (and `N(1)` there calls the nested one). At unit level the two merge: the
  program's own `Q(A: Integer); overload;` with a used unit's `Q(const S:
  string); overload;` takes `Q(1)` and `Q('x')` one each, and so do two used
  units' `R`; a used unit's `T` without `overload` stays out (`T('x')` E2250).
  A candidate set found in a method or a nested routine is closed. dcc64 37.0,
  2026-10-31.
- ⚠️ *The bare name is a call with no arguments, of the same set.* Where a
  routine's name stands alone in a value position (6.6.1 lists them), an
  overloaded name means the overload callable without arguments - the
  parameterless one or one whose parameters all have defaults -, wherever the
  set declares it; a parameterless and an all-defaulted overload of one name
  make the bare name `E2251`. dcc64 37.0, 2026-11-26.
  - It is found by the rules above, so it may be an ancestor's while the
    declarations carry `overload`: after `TLab = class ... constructor
    Create(const A, B: string); overload; end;`, `var L := TLab.Create;`
    compiles and calls `TObject.Create`; without the directive the derived
    declaration hides the ancestor's and the same line is `E2035 Not enough
    actual parameters`. An all-defaulted redeclaration (`function
    GetOffset(AInclude: Boolean = True): TRect;`) is itself callable by name
    and is the one chosen over an ancestor's parameterless `GetOffset:
    TPoint`.
  - A unit-level routine alike, wherever the bare name is a value - a member
    qualifier, a `with` target, an inline initializer: with `function
    GetRec(I: Integer): TR1; overload;` declared before `function GetRec: TR2;
    overload;`, `K := GetRec.R2` and `with GetRec do K := R2` take the
    parameterless one; `Get(A, B: Integer): TR2; overload;` declared before
    `Get(A: Integer = 1): TR1; overload;` leaves `O.Get.R1` meaning the
    second; `G(A: Integer); overload;` before `G; overload;`, and a protected
    `M(Y: Integer); overload; virtual;` before a public `M; overload;`, call
    the parameterless one as a statement, an operand, an assigned value and a
    non-procedural argument.
  - Only a PROCEDURAL target selects by its signature instead: `P := G` with
    `P: procedure(A: Integer)` takes `G(A: Integer)`, `P0 := G` with `P0:
    procedure` takes `G`, `F0 := H` with `F0: function: Integer` takes `H`,
    and so does a procedural parameter (`TakeP(G)` with `TakeP(P: TPI)`; the
    ranking: 6.3.6).
    A `reference to` target selects the same way (`R := G` with `R:
    reference to function(const S: string): Integer` takes `G(const S:
    string)`), a method's set for an `of object` target too (`M := O.M`);
    for a method's set and a `reference to` target only the first overload
    is reached (6.3.6, *Procedural values*). ⚠️ *A level that declares ONE
    method of the name, bound statically, is the whole set for a
    procedural target:* the ancestors' overloads do not join it, though
    `overload` is said all the way. With `TBase.M(X: Integer); overload`
    and `TDer = class(TBase) M(S: string); overload`, `MI := D.M` for
    `MI: procedure(X: Integer) of object` is `E2010 'Integer' and
    'string'`, `TakeMI(D.M)` the same, and an overloaded callee finds
    nothing (`OvM(D.M)` over OvM(TMI) / OvM(string): E2250) - while a
    call `D.M(1)` reaches TBase's. A class's static method (`PI := TD.C`)
    and a helper's lone method in front of the class's own (`MI := B.V`
    over a helper's `V(S: string); overload` and TB's virtual `V(X:
    Integer)`) alike. Any other level is the call's set (6.3.3): with a
    SECOND overload in TDer (`P3(X: Integer)` and `P3(D: Double)`, both
    static), or TDer's one method `virtual` or `dynamic`, `MB := B.P3`
    takes TBase's `P3(B: Boolean); overload`; and an `override` is in the
    set it overrides in - `TD.Q(X: Integer); override` alone in TD gives
    `MD := D.Q`, `MS := D.Q` and `MB := D.Q` the overloads of TB, TC and
    TA. Where no method of the set has the target's signature the row is
    the one the FIRST declared gives alone: over `R(S: string)` and `R(D:
    Double)` E2010 `'Integer' and 'string'`, over `C(X: Integer): string`
    for a function target `'Integer' and 'string'` of the results, a
    procedure for a function `'Integer' and 'procedure, untyped pointer
    or untyped parameter'`, `D(X: Integer)` for a `var X` target or a
    `stdcall` one E2009; with `A(S, T: string)` first it is E2010
    `'Integer' and 'string'` though the counts differ, with `E(X, Y:
    Integer)` or a parameterless `H` first E2009. dcc64 37.0, 2026-12-21.
    The name with no arguments
    follows the method, not the value: `I := D.F` and `TakeI(D.F)` call an
    ancestor's parameterless `F` past TDer's `F(S: string); overload`, but
    as an argument of an OVERLOADED callee the same `D.F` is measured by
    TDer's set alone (`OvI(D.F)` over OvI(Integer) / OvI(TPB): E2250). A
    UNIT-level name selects across the used units' sets in every one of
    these positions: with the program's `G(S: string); overload;` and a
    used unit's `G(X: Integer); overload;`, `PI := G`, `TakePI(G)` and
    `Ov2(G)` over Ov2(TPI) / Ov2(TPB) take the unit's, and `OvI(H)` calls
    its parameterless `H`; a used unit's routine without `overload` does
    not join (`PI := Plain` beside the program's `Plain(S: string);
    overload`: E2010). dcc64 37.0, 2026-12-21. ⚠️ *`@` selects nothing:*
    `P := @G` takes the FIRST declared overload of a unit-level set whatever
    `P`'s signature - with `G(A: Integer)` declared before `G(const S:
    string)`, `PS := @G` for a `PS: function(const S: string): Integer`
    compiles and `PS('x')` runs `G(A: Integer)` (`@G` is an untyped
    Pointer, 4.8), and a `deprecated` second overload gives no W1000 there
    where `PS := G` gives it. A set that spans units - the program's own
    `G(A: Char); overload;` beside a used unit's - makes `@G` `E2607 Cannot
    take an address of overloaded procedures`, while `P := G` still selects
    across it. dcc32 37.0, 2026-12-11.
  - A set with nothing callable without arguments makes the bare name an
    error: `E2035` for a routine that is not overloaded (a used unit's plain
    `procedure Foo(X: Integer)`, or the program's own `Own(A, B: Integer)`,
    called as `Foo;` - in a method body and for a method `M;` the same),
    `E2250` for an overloaded set (`Bar(X: Integer); overload;` of a used unit
    beside nothing parameterless, an implementation-only `Baz;` overload the
    program cannot see). An all-defaulted routine (`Def(X: Integer = 0)`) is
    called.
  - *Which set:* a METHOD - `M;`, `Self.M;`, `C.M;`, `TC.CM;` for a class
    method, `with C do M;`, `inherited M;` (not a bare `inherited;`, which
    passes the method's own parameters) - takes its class's routines of the
    name and, while they say `overload`, the ancestors' (an `override` says
    what the method it overrides says): `BO;` in a class declaring `BO(X:
    Double); overload;` over an ancestor's `BO(X: Integer)` / `BO(S: string)`
    overloads is E2250, a plain `P(X: Integer)` hides the ancestor's `P;`
    (E2035), and a routine of the name in a class helper active for the class
    or an ancestor joins the set (`HO;` beside the helper's `HO; overload;`
    compiles) - an ancestor's helper only when it is declared above the type
    directly below that ancestor (15.3.3). A NESTED routine's set is its own scope's: an overloaded nested
    `NO(X: Integer)` does not reach the program's `NO; overload;` nor the
    enclosing routine's `NO` (E2250), and a method's overloaded set does not
    reach a unit-level routine of the name either (`G0;` beside a unit-level
    `G0;` is E2250). The message names the routine as declared (`s1;` reports
    `'S1'`). A constructor named bare in a method (`Create;`) is `E2382 Cannot
    call constructors using instance variables` instead; `TC.Create;` with
    `Create(X: Integer)` is E2035.
  - *A bare name's set starts where the lookup found the name* (3.3.2), which
    is not always the class the code is written in. With a pair `Data(I:
    Integer): TRB; overload;` / `Data: TRA; overload;` in the type found:
    under `with O do` it is O's set, whatever `Data` the method's own class
    declares (`with O do I := Data.FA` compiles in a class whose own
    parameterless `Data` returns TRB, and `Data.FB` there is `E2003`); in a
    method of a class nested in TOuter it is TOuter's class methods'; in a
    method of a class helper for TC it is TC's; through a `class(TGen<TRA>)`
    it is TGen<T>'s, the parameterless `Data: T` read as TRA. A routine
    nested in the method is its own scope's set: beside a nested `Data(I:
    Integer)`, `Data.FA` is `E2035` though the class declares a parameterless
    `Data`. dcc64 37.0, 2026-12-21.
  - *A helper's set is the first level* (15.3.3): a class helper's `function
    Data(I: Integer): TRB; overload;` merges with the helped class's `Data:
    TRA`, so `Data.FA` in the helper's method and `C.Data.FA` outside both
    read TRA's field; the same helper routine without `overload` is the whole
    set - `Data.FA` and `D.Data.FA` are `E2035`. dcc64 37.0, 2026-12-21.
  - *A constructor named through its class with no arguments* takes the
    set of THAT class, walked up as above: with `TN = class constructor
    Create(AValue: Integer); end`, `TN.Create;`, `N := TN.Create`, and through
    a class reference `C: TAC` (`TAC = class of TA`, `TA.Create(X:
    Integer); virtual`) `C.Create;` and `O := C.Create` are all `E2035 Not
    enough actual parameters` - TN's `Create` hides TObject's parameterless
    one. A level declaring only a `class constructor Create` hides nothing
    (15.1.5): `TA.Create;` then calls TObject's. An overloaded set with no
    parameterless member is E2250, one with one compiles (`TG = class(TB)
    constructor Create(S: string); overload; end`, TB with `Create;
    overload; virtual;`: `TG.Create` compiles). dcc32 37.0, 2026-12-17.
  - *A constructor named through Self* - bare, as `Self.Create` or under `with
    Self do`, called or not - is `E2382 Cannot call constructors using
    instance variables` wherever the body is no constructor's own and no class
    method's; where exactly, and the second argument of `New` / `Dispose` that
    is no such call, is 11.3.1's.

### 6.3.4 Viability: every argument must convert

| | |
|---|---|
| **Introduced** | Delphi 4 |
| **Deprecated** | - |
| **Status** | ✅ Current |

A candidate takes part in the ranking only when the call can be made to it:
the argument count fits and every argument converts to its parameter.

**Example**

```pascal
function Seek(Offset: Longint; Origin: Word): Longint; overload;
function Seek(const Offset: Int64; Origin: TSeekOrigin): Int64; overload;
...
Seek(0, soCurrent);  // the second: an enumeration value reaches no Word,
                     // though the 0 is an exact Longint for the first
```

**Semantics & parsing notes**

- ⚠️ *The rule.* A candidate is viable when the call writes no more arguments
  than it has parameters, every parameter left without one has a default
  (6.2.5), and EVERY argument converts to its parameter:
  - to a value or `const` parameter by assignment compatibility (2.6.1), less
    the four conversions of the next note. For a routine that is not
    overloaded an argument that does not convert is the assignment's own error
    at it - `Show(N, 2)` for `Show(const S: string; Count: Integer)` is `E2010
    Incompatible types: 'string' and 'Integer'` (dcc32 / dcc64 37.0,
    2026-12-11); with a set of overloads the call is `E2250`. Which of the two
    a call with the wrong COUNT of arguments gets, and when the count's own
    E2034 stands instead: 6.3.1;
  - to a `var` or `out` parameter as a variable of the identical type (6.2.2),
    to an untyped `var` / `out` one as any variable; an untyped `const`
    parameter takes any argument here (6.2.7). A variable of another type
    leaves the candidate out, the type's category as well as its name: over
    `P(var S: string)` / `P(var D: Double)`, `P(I)` with an Integer and `P(C)`
    with a Char are E2250, and so is `Q(I, 1)` over `Q(var S: string; I:
    Integer)` / `Q(const S: string)`; System's `UniqueString`, a set of `var`
    string parameters, is E2250 for an Integer (dcc64 37.0, 2026-12-18). What
    is no variable: the note on `var` candidates below;
  - to an open-array parameter as 6.2.6 lists - an array of its element, an
    open-array constructor (6.3.7), a single value of the element type.

  A candidate that is not viable is removed before the ranking, however well
  its other arguments fit and whichever is declared first, and none of the
  errors it would give alone (`E2010`, `E2033`) is reported: the call goes to
  another candidate, or is `E2250` when none is left.
- ⚠️ *An overload set takes less than an assignment:* a lone value parameter
  of a routine that is NOT overloaded converts exactly as an assignment does
  (2.6.1), but a candidate of an overload set - even the only one - refuses
  four of those conversions (`E2250`):
  - a typed pointer or a PChar to a class reference (`TClass`);
  - a PChar to a ShortString - beside AnsiChar, Char, Variant or PAnsiChar,
    and for a lone overloaded `H(S: ShortString)`; a PAnsiChar does reach a
    ShortString parameter;
  - an interface to the untyped Pointer;
  - a `reference to` value to another `reference to` type of its signature (a
    `TProc<Integer>` variable for a lone overloaded `F(P: TR1)` with `TR1 =
    reference to procedure(A: Integer)`, a TR1 for `F(TProc<Integer>)`, TProc
    for TR0; 17.1.1).

  dcc64 37.0, 2026-11-29.
- *Where the removal decides.* Each of these is the rule above met where a
  candidate looks like a weak fit and is none:
  - *An enumeration and another scalar never convert into each other.* In the
    example the enumeration argument cannot reach the Word; the same holds for
    an integer, Boolean, Char or float argument against an enumeration
    parameter. dcc32 / dcc64 37.0, 2026-10-12.
  - *A number, a Boolean, a character or an enumeration value never reaches a
    record parameter but through the record's conversion operator.*
    `TextToFloat(PChar(S), E, fvExtended)` against `(Buffer: PWideChar; var
    Value; ValueType: TFloatValue)` and `(const S: string; var Value:
    Extended; const AFormatSettings: TFormatSettings)` calls the first, though
    the second ranks the Extended variable exact against an untyped `var` and
    the PChar's conversion to string well. Nor does a class instance, a
    pointer, a set or an interface VARIABLE reach a record without an
    `Implicit` that takes it (`E2010` for each as a lone parameter):
    `ShowHint(Self)` in a control calls `ShowHint(Control: TControl)`, not the
    TPoint or TRect overload declared before it, and `(@P, @S, ...)` a PPoint
    / PSize overload. A string constant and an interface TYPE NAME are not in
    the rule: each converts to TGUID (`Supports(X, IFoo)`). dcc64 37.0,
    2026-11-05.
  - *An ordinal, float, Char or Boolean value never converts to an array, and
    a static array never to a dynamic one:* `Q2(B[0], 1)` for a `B: TBytes`
    calls `Q2(const A; N: Integer)` beside `Q2(const A: TBytes; N: Integer)`;
    `P(1)` calls `P(X: Double)` beside `P(const A: array of Integer)`; a
    static array or a record argument for `Wr(const A: TBytes; ...)` beside an
    untyped `Wr(const A; ...)` calls the untyped one, while `Wr(B, 1)` for a
    TBytes calls the TBytes one. dcc64 37.0, 2026-10-12.
  - *A procedural VALUE reaches procedural parameters alone.* An
    anonymous-method literal and a procedure designator - `Noop`, a method
    `DoIt`, a generic method instantiated in place (`DoIt<Integer>`) - are
    values of procedural type and nothing else, so `Make(1, procedure begin
    end)` and `Make(1, Noop)` call `Make(A: Integer; P: TMyProc)` beside
    `Make(A: Integer; B: Boolean = False)`, and `Take(DoIt<Integer>)` calls
    `Take(P: TProcM)` (`procedure of object`) beside `Take(A: Integer; B:
    Boolean = False)`. A Variant parameter is no exception (`E2250` for
    `F(G0)` and `F(procedure begin end)` against F(Variant)). A FUNCTION
    designator is different: in a value position it may be called (6.6.1), so
    it removes nothing by itself - unless it has a parameter the caller must
    supply (`E2035`; 6.3.6, *Procedural values*).
  - *An anonymous-method literal* reaches the `reference to` types of its
    signature alone (17.2.1, which owns the rule) - no `of object` or plain
    procedural parameter, no `reference to` of another signature:
    `Make(TNotifyEvent)` beside `Make(TProc)` is no tie for `Make(procedure
    begin end)`, which calls the `TProc` one.
  - *A `var` or `out` candidate and an argument that is no variable* (the
    operand classes: 4.14; dcc64 37.0, 2026-11-06, 2026-12-20, each cell
    compiled alone and run 2026-12-21). Beside `F(A: Variant)`:

    | the argument | `var` / `out` of its type | untyped `var` / `out` | `var` open array of its type |
    |---|---|---|---|
    | a variable (class V: `I`, `Integer(C)` of a Cardinal, `+I`) | viable, called | viable, called | viable, called |
    | a CALL's value of the identical type: a function's result (`GI()`, `GI`, `O.GetI`), a property read by a getter, a cast of one that keeps its size (`Integer(GI())`) | VIABLE - it ranks as the variable would and wins - and then refused after the choice: `E2197` | not viable: the Variant one is called | viable, then `E2036`; one of a dynamic array type is an array and compiles (`GA()`, a getter's `O.AG`) |
    | any other operand that is no variable - a value with storage (class A: a typed constant `KT`, a `const` parameter, `(I)`, `(R).X`, a property read from a field, of a dynamic array type too - `O.AF`, `(DA)`) or a pure value (a literal, nil, a true constant, an operator, an intrinsic, a size-changing cast - `Integer(B)`, `Byte(GI())` -, a field of a call's result) | not viable | not viable | not viable; a `[...]` is ranked whatever the mode and refused after the choice (below) |
    | a variable, or a call's value, of another type (a Byte `B`, `GB()`) | not viable | a variable: viable; a call's value: not | not viable |

    So `F(B)` for a Byte beside `F(var A: Integer)` and `F(A: Variant)` calls
    the Variant one, as `F(5)`, `F(KT)` and `F(Obj.Prop)` for a property read
    from a field do, while `F(GI())` and `F(Obj.Prop)` for a property read by
    a getter are E2197. A `var` open array takes what the value one takes that
    is a variable - any array of its element, a single variable of the element
    type (6.2.6) - and a dynamic array-typed `List` property read by a getter
    (passed to `Sort<T>(var Values: array of T; ...)`), not one read from a
    field.
  - *The identical type of a `var` candidate* (2.6.1's table; 6.2.2) includes
    a weak alias (`TIal = Integer`) and one type under two predefined names; a
    distinct copy (`type Integer`), a descendant class for `var A: TObject`,
    an AnsiString for `var A: string`, a dynamic array of another declaration
    (`TArray<Integer>` for a TDA), another set, array, procedural or pointer
    type of the same shape (a `type TP1` copy, another `of object` or
    `reference to` type of the signature, a typed pointer of the same base
    under `{$T+}` too), a record's `Implicit` are each out. An `out X:
    ShortString` takes no `string[10]`, a `var X: string[10]` no ShortString
    (E2250; a `var X: ShortString` is an open string and takes both - 6.2.2).
    `FormatBuf(Buffer^, ...)` for a Char calls an untyped `var Buffer`
    overload, not `var Buffer: UnicodeString`. With `V(var X: Double; D:
    Double)` declared before `V(var X: Single; D: Single)`, `V(SG, D)` for a
    Single SG and a Double D calls the Single one, although the Double
    argument's conversion to Single ranks low. dcc64 37.0, 2026-11-06.
  - *The `{$T}` state that counts* for a typed pointer argument (10.1.5) is
    the one at the CALL, not at the declarations of the routine or of the
    types.
- *Checks made after the choice* judge the winner alone and never send the
  call to another candidate:
  - an untyped `const` parameter is `E2036` for an argument it does not take -
    a pure value (6.2.7): `F(5)` beside `F(A: Variant)` is E2036, not a call
    of the Variant overload;
  - a call's value for a typed `var` / `out` parameter is `E2197` and for a
    `var` open array `E2036` (the note on `var` candidates above), and a
    `[...]` for a `var` or `out` open array E2197 too, which the ranking gives
    it whatever the mode: beside `const A: array of const`, `[I]` takes `var
    A: array of Integer` in either declaration order and is then `E2197
    Constant object cannot be passed as var parameter` (dcc64 37.0,
    2026-11-03);
  - a constant argument out of the chosen parameter's range is E1012 / W1012
    (2.6.2);
  - *a type qualifier does not filter the candidates:* with a private
    `function Enter(Timeout: Integer)` and a public `class function
    Enter(Timeout: Int64)`, `TGen<Integer>.Enter(I)` for an Integer picks the
    instance overload (the exact match) and then fails, `E2076 This form of
    method call only allowed for class methods or constructor` (15.1.1). So in
    code that compiles a call through a type name - an instantiation as much
    as a plain class - lands on a class method or a constructor:
    `TGen<Integer>.Enter(A)` with `A` of a generic parameter type calls `class
    function Enter(const AObject: TObject)` beside the private instance
    `Enter(Timeout: Cardinal)`. dcc64 37.0, 2026-10-12.
- The name of an interface with no GUID is `E2232 Interface 'INg' has no
  interface identification` in ANY argument position, whatever the parameter -
  even beside an overload taking TObject (dcc64 37.0, 2026-11-06).

### 6.3.5 The ranking rule

| | |
|---|---|
| **Introduced** | Delphi 4 |
| **Deprecated** | - |
| **Status** | ✅ Current |

Among the viable candidates the call goes to the one whose arguments convert
best: each conversion has a class, the candidates are compared argument by
argument, and the argument of the largest difference decides.

**Example**

```pascal
procedure R3(const A, B: string; C: Char); overload;
procedure R3(const A, B: AnsiString; C: AnsiChar); overload;
var A: AnsiString; U: string;
const K: AnsiString = 'k';
...
R3(A, K, ' ');     // the AnsiString one: two class-3 differences against
                   // the literal's class-2 AnsiChar
R3(A, U, ' ');     // the string one: Unicode to Ansi is class 6
R3(A, 'abc', 'x'); // the string one
```

**Semantics & parsing notes**

- ⚠️ *Each conversion of an argument to a parameter has a CLASS,* best first:

  | class | the conversion |
  |---|---|
  | 0 | the parameter's own type (a character literal for Char; a subrange value for its base); an integer constant, subrange value or integer operator for any integer of 32 bits or less holding it; a 64-bit constant for Int64, UInt64, Comp |
  | 1 | a character to a string of its width: Char / a character literal to string or WideString, AnsiChar / PAnsiChar to AnsiString, RawByteString, UTF8String; those three Ansi strings among each other |
  | 2 | another string kind of the same width: string to WideString and back, a string literal to WideString or PChar, a PChar to string or WideString, ShortString to or from the Ansi kinds, AnsiString to RawByteString, a character literal to AnsiChar or PChar; Int64 / UInt64 to Comp; a class to an ancestor (the nearer above, inside the class); a single value as the one element of an open array of its type (6.2.6) |
  | 3 | an Ansi string or character to a Unicode string; every other conversion that loses nothing - the integers and IEEE reals widening; last in the class, an untyped parameter (6.2.7) |
  | 4 | to Variant |
  | 5 | a record's `class operator Implicit` (9.3.3) through a built-in part of classes 0 to 4 - for a Variant argument, one whose parameter is a Variant |
  | 5a | from Variant - to a number, a string, an enumeration or a dynamic array alike |
  | 6 | one that may lose a value: a narrowing integer or real, Unicode to Ansi (a string literal to AnsiString too), any between Currency / Comp and a real (but a Currency or Comp to a 10-byte Extended on dcc32 is class 3) |
  | 6a | a record's `class operator Implicit` through a built-in part FROM Variant (a Variant through `Implicit(A: Integer)`) |
  | 7 | a record's `class operator Implicit` through a built-in part of class 6 (an Integer through `Implicit(A: Byte)`) |

  Inside a class the conversions have places - the order of the argument's row
  in 6.3.6. The classes of nil's, an interface's, a pointer's, a procedural
  value's, a set's and a dynamic array's conversions are not placed on this
  scale (nil to Pointer against nil to TObject outweighs a class-3
  difference); their order on one argument is 6.3.6's. dcc64 37.0, 2026-11-29.
- ⚠️ *The comparison: the argument of the largest difference decides - not a
  sum, not a count.* Two candidates are compared argument by argument. On one
  argument two conversions of different classes differ by the WORSE one's
  class, whatever the better one is (`F(TDD, TDD)` against `F(X: TDD; Y: TB)`
  / `F(X: TD; Y: TDD)` is E2251: one exact-against-ancestor step each way, the
  depth not counted); two of one class by their place in the class - a step
  below every class step, and lower still in classes 4 to 6, where it only
  orders the one argument. The argument of the largest difference decides; if
  arguments of that difference favour both candidates, the call is E2251. So
  one argument a class better outweighs any number a class worse, and two
  arguments do not outweigh one of the same difference: beside the example's
  calls, `T(const A: AnsiString; const B, C: WideString)` takes `T(A, U, U)`
  from `T(const A, B, C: string)` (one class-3 against two class-2), and
  `T2(A, A, A)` between `T2(const A: AnsiString; const B, C: string)` and
  `T2(const A: string; const B, C: AnsiString)` is E2251 (one class-3
  difference for the first, two for the second: the count does not matter). A
  lossy conversion of one argument costs more than a lossless one of another:
  `EnsureRange(S, -C.Height, 0)` for a Single S and a Single property (`-`
  makes it an Extended) calls the Extended overload over the Single one, and
  `Add(LDate, 0)` for an Int64 LDate calls `Add(const AArgument, AValue:
  Variant; ...)` over `Add(const AArgument, AValue: Double)` (dcc64 / dcc32
  37.0, 2026-11-05). With one argument the rule is the row of 6.3.6: the best
  target, a tie E2251. dcc64 37.0, 2026-11-14.
- *The places of five conversions on the scale,* each against a second
  argument (dcc64 37.0, 2026-11-29):
  - *a class to an ancestor is class 2.* It outweighs a character's to its
    string (class 1): `H(DD, C)` for a TDD and a Char takes `H(X: TDD; Y:
    string)` over `H(X: TD; Y: Char)`, and with an AnsiChar `H(X: TDD; Y:
    AnsiString)` over `H(X: TD; Y: AnsiChar)`. It ties the other class-2
    conversions: `H(DD, S)` between `H(X: TDD; Y: WideString)` and `H(X: TD;
    Y: string)` is E2251, `H(DD, P)` for a PChar between `H(X: TDD; Y:
    string)` and `H(X: TD; Y: PChar)` too. It is outweighed by class 3: `H(DD,
    I)` takes `H(X: TD; Y: Integer)` over `H(X: TDD; Y: Int64)`. Inside one
    class the places only order the one argument: `F(TDD, C)` for a Char takes
    `F(X: TDD; Y: WideString)` over `F(X: TD; Y: string)`, and `F(X: TD; Y:
    WideString)` against `F(X: TObject; Y: string)` is E2251.
  - *the single element of an open array is class 2.* With `F(const A: array
    of Integer; B: ...)` beside `F(A: Integer; B: ...)` and an Integer for A:
    E2251 against an ancestor step on B (a TDD for TDD / TD, for TDD /
    TObject) and against string to WideString; the open-array candidate loses
    to a character's string on B (a Char for Char / string, an AnsiChar for
    AnsiChar / AnsiString) and wins against Integer to Int64 and against
    Variant on B.
  - *an untyped parameter is the last of class 3.* `G(const A; B: Integer)`
    beside `G(A: Integer; B: Int64)` for two Integers is E2251; beside `G(A:
    Integer; B: Variant)` and `G(A: Integer; B: Byte)` the untyped candidate
    is called; beside `G(A: Int64; B: Int64)` the untyped one too (untyped
    below Int64 on A is a place, Integer to Int64 on B a class).
  - *a user conversion through a lossy part is class 7.* With `Implicit(A:
    Byte): TRb` and two Integers, `U(X: ShortInt; Y: ...)` is called over
    `U(X: TRb; Y: Integer)` whatever its Y costs - Int64 (class 3), Variant
    (class 4) or Byte (class 6).
  - *from Variant is a class of its own, 5a, between a user conversion and a
    lossy one* (dcc64 37.0, 2026-12-20, 2026-12-21). For a Variant V and an
    Integer I, `G(X: Double; Y: Integer)` is called over `G(X: Variant; Y:
    Byte)` - Y's class 6 outweighs X's 5a - and `G(X: Variant; Y: TRi)` with
    `Implicit(A: Integer): TRi` over `G(X: Double; Y: Integer)` - X's 5a
    outweighs Y's class 5; a string, an enumeration, a ShortInt or a
    `TArray<Integer>` in Double's place alike, and `G(X: Variant; Y: Variant)`
    and `G(X: Variant; Y: Int64)` are called over it too. A record whose
    `Implicit` takes the Variant ITSELF is class 5: `F(X: TRv; Y: Integer)`
    against `F(X: Variant; Y: TRi)` is E2251 (a class-5 difference each way),
    and it loses to `F(X: Variant; Y: Variant)`. One whose `Implicit` takes
    another type is reached through a from-Variant part, class 6a: `F(X: TRi;
    Y: Integer)` loses to `F(X: Variant; Y: Byte)` and to `F(X: Double; Y:
    Byte)`, and wins over `F(X: Variant; Y: TRb)` with `Implicit(A: Byte):
    TRb` (class 7 on Y).
- ⚠️ *Class 0 is type identity (2.6.1), not the spelling.* One type under two
  names is an exact match and beats a merely assignable sibling, whichever is
  declared first:
  - *the predefined names of one type:* `Integer` / `LongInt`, `Cardinal` /
    `LongWord`, `Char` / `WideChar`, `string` / `UnicodeString`, `PChar` /
    `PWideChar`, `TextFile` / `Text`, and `NativeInt` / `NativeUInt` with the
    integer of the target's pointer size (`Integer` / `Cardinal` on 32-bit,
    `Int64` / `UInt64` on 64-bit). With `F(C: AnsiChar)` declared before `F(C:
    WideChar)`, `F(C)` for `C: Char` calls the WideChar one; `G(S)` for `S:
    string` the `UnicodeString` one beside `AnsiString`; `H(I)` for an Integer
    the `LongInt` one beside `Int64`; `P(PC)` for a PChar the PWideChar one;
    on Win64 `K(N)` for a NativeInt the `Int64` one beside `Integer` (on Win32
    the `Integer` one). dcc32 / dcc64 37.0, 2026-10-12.
  - *a weak alias is its target (2.5.1):* with `TId = Integer`, `F(I)` for an
    Integer calls `F(A: TId)` beside `F(A: Int64)`; with `TMyRc = TRc`, an
    argument of type TMyRc calls `R(const A: TRc)` beside `R(const A: TPt)` -
    an argument spelled with the alias, or a parameter spelled with it.
  - *an instantiation is one type wherever it is written (16.3.2),* and an
    alias of it is that instantiation: `TPairR<Integer, Integer>` in two units
    passes to a parameter of that type, beside an `Integer` overload; with
    `TCustListC = TList<TCust>` and `RPick(const S: string): TObj` declared
    before `RPick(const L: TList<TCust>): TCust`, `RPick(LC)` for `LC:
    TCustListC`, `RPick(TCustListC(nil))` and `RPick(LA)` for `LA` of a used
    unit's `TCustList = TList<TCust>` each call the TList one, as `RPick(LD)`
    for `LD: TList<TCust>` does; so does a used unit's family declared in that
    order. An alias that a generic declares of an instantiation over its own
    parameter is closed over the instance it is read through: with `TItems =
    TArray<T>` in `TFbGen<T>`, `FbArr(G.Items)` for `G: TFbGen<TFbCust>` calls
    `FbArr(const A: TArray<TFbCust>)` beside `FbArr(const A: TArray<Integer>)`
    declared first. dcc64 37.0, 2026-11-02.
- ⚠️ *The Variant line, and where a user conversion ranks.* Class 4 draws a
  line in every row of 6.3.6 - the place where Variant stands in the row:
  classes 0 to 3 above it ("lossless" below), class 6 under it ("lossy"). It
  mostly coincides with the loss of a value: what ranks above it keeps every
  value (an Integer to Int64 or a real; a Byte to any wider integer or real; a
  string to WideString), what ranks below may lose one (the narrower integers
  and Cardinal for an Integer; every real but Comp for an Int64; Double for an
  Extended or a real literal; the Ansi kinds for a Unicode string, a string
  literal or a one-character one; for a PChar or PAnsiChar, which Variant
  refuses, the kinds below WideString). Not in every row: UInt64 stands above
  the line for a signed integer of 32 bits or less though it holds no negative
  value, and Extended below it for an Int64 on dcc32 too, whose 10-byte
  Extended holds every Int64 (an Int64 takes Variant over Extended on both
  compilers; dcc64 / dcc32 37.0, 2026-11-29). A user conversion (`class
  operator Implicit`, 9.3.3) ranks at that line, by its BUILT-IN PART - the
  argument to the operator's parameter, or on the result side the operator's
  result to the parameter:
  1. a built-in conversion of classes 0 to 4 - and those of the families the
     scale does not place: a class to its ancestor or to an interface, nil to
     a class or a pointer - wins over any user conversion: an Integer takes
     F(Double), F(Int64) and F(Variant) over F(TRi) with `Implicit(A:
     Integer): TRi`; a TMemoryStream F(TStream) over F(TRo) with `Implicit(A:
     TObject)`; a class instance F(Pointer) over F(TRo);
  2. a user conversion whose built-in part is lossless (class 5) wins over a
     conversion from Variant (class 5a) and over a lossy built-in one: an
     Integer takes F(TRi) over F(Byte) and F(ShortInt);
     a Byte F(TRb) (`Implicit(A: Byte)`) over F(ShortInt); an Int64 F(TRv)
     (`Implicit(const A: Variant)`) over F(Double) and F(Integer); a Variant
     F(TRv) over F(Double), F(Byte) and F(string); `'abc'` F(TRv) over
     F(AnsiString); `300` F(TRi) over F(Byte);
  3. a lossy built-in conversion wins over a user one through a lossy part
     (class 7): an Integer takes F(ShortInt) over F(TRb), an Int64 F(Byte)
     over F(TRi); and every built-in conversion of a Variant wins over a user
     one through a part from Variant (class 6a): a Variant takes F(ShortInt)
     and F(Double) over F(TRi) (dcc64 37.0, 2026-12-21).

  Two user conversions through DIFFERENT operators compare by the level of
  their built-in part alone: the argument's own type (an integer constant: any
  integer of 32 bits or less that holds it); then the lossless conversions -
  the integers and the reals one level, an Ansi string's Ansi kinds above the
  Unicode ones, an AnsiChar's Ansi kinds, then ShortString, then the Unicode
  ones, a one-character literal's string and WideString above PChar and
  AnsiChar; then Variant; then every lossy one alike. A Byte for F(TRb) or
  F(TRi) takes TRb, for F(TRi) or F(TRd) (`Implicit(A: Double)`) is E2251; `5`
  for F(TRb) or F(TRi) is E2251, for F(TRi) or F(TRd) takes TRi; an Int64 for
  F(TRi) or F(TRd) is E2251, for F(TRv) or F(TRd) takes TRv; an AnsiString for
  F(TRs) (`string`) or F(TRu) (`UTF8String`) takes TRu. The levels of the
  reference types' built-in parts are in 6.3.6.

  Through ONE operator the result's conversions rank as for a variable of the
  result's type: a record with `Implicit(A: R): Integer` takes F(Byte) over
  F(ShortInt), F(Int64) over F(Double), F(Integer) over F(Variant). With
  `Implicit(A: R): Integer` and `Implicit(A: R): string` it takes F(string)
  over F(Int64) (the exact result over a widened one), F(Integer) or F(string)
  is E2251, and a lone F(Variant) is E2250 (both results reach it). Among one
  record's own operators the argument picks as in a call: `Implicit(A:
  Integer)` and `Implicit(A: Double)` take an Int64 and a Variant through the
  Double one, a Byte through the Integer one. Two operators that both take the
  argument exactly are E2251: TB's `Implicit(A: TA): TB` against TC's
  `Implicit(A: TA): TC`, or TA's `Implicit(A: TA): TB` against TC's
  `Implicit(A: TA): TC`, for F(TB) / F(TC). dcc64 / dcc32 37.0, 2026-11-05.
- ⚠️ *An untyped parameter* - `const A`, `var A` and `out A` alike - is the
  last of class 3: it ranks just above the argument's Variant line, below
  every lossless built-in conversion of the argument except the one to
  Variant, above Variant and everything under it - the user conversions and
  the lossy built-in ones. A Byte takes Integer, Word, Double, a distinct
  `type Integer` over it, it over Variant, OleVariant, ShortInt and a record's
  `Implicit(A: Integer)`; an Integer Int64, Single, Currency over it, it over
  Cardinal, Word, Byte and a subrange `1..10`; a Double Extended over it, it
  over Single and Currency; a Currency nothing but its own type over it. The
  rows of 6.3.6 that hold no Variant name its place (*untyped*). Which
  arguments it takes after the choice: 6.3.4. dcc64 37.0, 2026-11-06.
- ⚠️ *Under the line the nearer LEVEL of a joined set wins.* Where the
  candidates come from different levels of one type's ancestry (6.3.3) - a
  descendant and its ancestor, a helper standing in front of its type - and
  two of them differ by class 6 conversions alone, the one of the nearer
  level is called, with no ranking between the two conversions: for a
  Variant `V`, `D.M(V)` over the descendant's `M(X: Integer)` and the
  ancestor's `M(D: Double)` or `M(const S: string)` is the descendant's
  (within ONE level Double is chosen over Integer and a number against a
  string is `E2251`), and the other way round the descendant's `M(D:
  Double)` or `M(const S: string)` is taken over the ancestor's `M(X:
  Integer)`; a helper's `M(X: Integer)` is taken over its class's `M(const
  S: string)`; `O.M(1)` over the descendant's `M(const R: TR2)` and the
  ancestor's `M(const R: TR1)`, each record converting the Integer by its
  own `Implicit`, is the descendant's. Only class 6 ties so: an argument
  ranked above the line still decides (`(V, N)` for an Integer `N` takes
  the ancestor's `M(const S: string; X: Integer)` over the descendant's
  `M(X: Integer; Y: Int64)`), `(1, 1)` over `M(A: Integer; B: Double)` and
  `M(A: Double; B: Integer)` is `E2251` across two levels as within one,
  and so is `M(5)` over a descendant's `M(X: Single)` and an ancestor's
  `M(X: Currency)`. Units are no levels: a unit's own `F(X: Integer)`
  beside a used unit's `F(const S: string)` is `E2251` for `F(V)`, and the
  used unit's `F(D: Double)` wins over the own Integer one. dcc64 37.0,
  2026-12-21.
- ⚠️ *A parameter the call leaves to its default takes no part in the
  ranking* - the candidates compare by the arguments written alone. `D(I)` for
  an Integer takes `D(X: Integer; Y: Integer = 0)` over `D(X: Int64)`, and
  `D(X: Integer)` over `D(X: Int64; Y: Integer = 0)`. So a default can make
  two declarations collide only at the call: `V(X: Integer; Y: Integer = 0);
  overload;` beside `V(X: Integer); overload;` declares cleanly, `V(1, 2)`
  calls the first, and `V(1)` is `E2251`. dcc64 37.0, 2026-11-29.
- ⚠️ *The declaration order never decides* - every pair of 6.3.6 and 6.3.7
  gives one outcome in both orders, and each argument's choices form one
  ranking. What does depend on an order, or on something outside the ranking:
  - the order of an operator's OPERANDS in one case: `-1 and B` ranks as an
    Integer where `B and -1` ranks as a SmallInt (6.3.6, *Numbers*);
  - a METHOD's overloaded name reaches a `reference to` type through its first
    overload alone (6.3.6, *Procedural values*);
  - `[]` between two typed open arrays is decided by the element types, by an
    order of its own (6.3.7);
  - a W1000 for a deprecated overload of a NESTED set follows the first
    declaration, not the choice (6.9).

### 6.3.6 The ranking within each type family

| | |
|---|---|
| **Introduced** | Delphi 4 |
| **Deprecated** | - |
| **Status** | ✅ Current |

What the ranking rule (6.3.5) does not derive: for each kind of argument, the
parameter types it reaches in an overload set and their order.

**Example**

| overloads | argument: the overload chosen |
|---|---|
| `Integer` / `Double` | `5`, an Integer, a Byte: Integer; `1.5`: Double |
| `Byte` / `Word` | `5`: Byte; `300`, an Integer: Word |
| `ShortInt` / `Byte` | `5`, `-5`: ShortInt; `200`, an Integer: Byte |
| `SmallInt` / `Word` | `5`, `-5`, a Byte: SmallInt; an Integer: Word |
| `ShortInt` / `Word` | a Byte: Word |
| `Int64` / `Cardinal` | an Integer: Int64; a Byte, a Word: Cardinal |
| `Integer` / `Int64` | `5`, a Byte: Integer; `5000000000`: Int64 |
| `Int64` / `Double` | an Integer: Int64; a Currency: Double |
| `Single` / `Double` | `1.5`, an Int64: Double; an Integer, a Single: Single |
| `Double` / `Extended` | `1.5`: Extended; an Integer: Double |
| `Single` / `Extended` | an Integer, a Single: Single |
| `Int64` / `Double` / `Single` | an Integer, a Word: Int64 |
| `Integer` / `Variant` | `'x'`, `1.5`: Variant |
| `TObject` / `TB` | a `TDD` (`TDD < TD < TB`): TB |
| `TObject` / `Pointer` | `nil`: Pointer |
| `string` / `AnsiString` | an AnsiString: AnsiString; `'abc'`: string |
| `string` / `PChar` | `'abc'`: string |

**Semantics & parsing notes**

- *Reading the rows.* A row lists the targets of one kind of argument, best
  first: `;` (or `>`) separates ranks, `=` joins targets that tie (`E2251`
  between them). *untyped* is an untyped parameter (6.2.7) and *Implicit* a
  record through a `class operator Implicit` that takes the argument (9.3.3);
  where a row holds Variant their places follow from 6.3.5 (the untyped
  parameter just above it, `Implicit` just under it) and are not repeated. A
  row is closed: a parameter type it does not name is not reached, and a
  candidate wanting it is not viable (6.3.4). Which conversions exist at all
  is assignment compatibility's (2.6.1) less the four an overload candidate
  refuses; the rows add the order. The rows hold for variables, literals,
  true and typed constants, casts and operators alike, and in either order
  of the declarations; the place of a class on the scale of 6.3.5 is given
  where it is known.
- ⚠️ *Numbers, Booleans and Variant* (dcc64 and dcc32 37.0, 2026-11-05; the
  types ShortInt, Byte, SmallInt, Word, Integer, Cardinal, Int64, UInt64,
  Single, Double, Extended, Currency, Comp, Variant):

  | argument | targets, best first |
  |---|---|
  | an integer variable of 32 bits or less | its own type; the integers that hold every value of it, the narrowest first, signed first at one width - UInt64 counts as holding every integer of 32 bits or less, a signed one too, and comes last of them, after Int64; Single = Currency = Comp; Double; Extended; Variant; the integers that do not hold it, widest first, unsigned first at one width |
  | a 64-bit integer variable | its own type; Comp; Variant; Extended = Currency; Double; Single; the other integers, widest first |
  | a real variable: its own type, the wider reals, Variant, the narrower ones | Single: Double; Extended; Variant; Currency = Comp. Double: Extended; Variant; Single = Currency = Comp. Extended: Variant; Double = Currency = Comp; Single. Currency: Variant; Extended = Comp; Double; Single. Comp: Variant; Extended = Currency; Double; Single |
  | a Boolean kind (Boolean, ByteBool, WordBool, LongBool) | its own type; every other Boolean kind (=); Variant - and no number |
  | a Variant | its own type; IDispatch, IInterface and `array of Variant` (its single element), their order among themselves not determined; *untyped*; OleVariant; a record whose `Implicit` takes a Variant (class 5 of 6.3.5); then, from Variant (class 5a): the numbers in the order Extended = Currency = Comp, Double, Single, UInt64, Int64, Cardinal, Integer, Word, SmallInt, Byte, ShortInt; the strings in the order WideString, string, the Ansi kinds, ShortString; an enumeration; a dynamic array of any element; last, a record whose `Implicit` takes another type the Variant converts to (class 6a) |

  - A Byte takes SmallInt over Word over Integer; a ShortInt takes UInt64 over
    Single and Cardinal only after Variant; an Integer takes Single over
    Double. Currency and Comp do not take part in a strict order with the IEEE
    reals: for `5`, Single beats Double, yet Currency ties with both.
  - *A Variant's two scales do not meet:* a numeric parameter beside a string
    one is E2251 for a Variant argument, and so is a dynamic array beside
    Integer, Int64 or string - a dynamic array ranks with the Variant's
    narrowing conversions, above a record through `Implicit` from the array.
    The conversion to a dynamic array is checked at run time
    (EVariantInvalidArgError). A Variant reaches no static array, no open
    array other than `array of Variant`, no Pointer or TObject. An OleVariant
    ranks likewise, Variant in OleVariant's place.
  - *The Boolean kinds:* E2251 for a ByteBool between Boolean / LongBool, for
    a Boolean or a WordBool between ByteBool / LongBool, for a Boolean or a
    LongBool between ByteBool / WordBool; a LongBool takes Boolean over
    Variant; beside Integer a Boolean takes Variant. The constants `True` /
    `False` and a Boolean operator's value over two kinds (`Bo and LB`) have
    no kind of their own - `True` is E2251 for Boolean / LongBool and for
    ByteBool / LongBool, `Bo and LB` for Boolean / LongBool -, unlike a
    one-character literal, which is a Char. dcc64 37.0, 2026-11-29.
  - *an integer CONSTANT* (a literal, a true constant) has no type of its own
    here: the integers holding its value in the order ShortInt, Byte,
    SmallInt, Word, Integer, Cardinal, Int64, UInt64; then the reals and
    Variant as for a 32-bit variable when the value lies in -2^31 .. 2^32 - 1,
    else as for a 64-bit one; then the integers that do not hold it, widest
    first (Integer, Cardinal and Int64 compile with W1012, the narrower ones
    are E1012). `F(5)` takes F(ShortInt) over F(Byte) over F(Integer);
    `F(300)` F(SmallInt) over F(Word); `F(5000000000)` F(Int64) over F(UInt64)
    over F(Comp) over F(Double).
  - *a cast constant* (`Byte(5)`, `Int64(5)`): its type first, then the other
    integers by the value, then the reals and Variant by the size of the
    cast's type - `Int64(5)` takes ShortInt after Int64 and Comp before
    Single.
  - *an integer SUBRANGE value* (a variable of `1..10`, `-5..5`, `0..1000`)
    ranks by its RANGE as a constant ranks by its value: the integers holding
    the whole range in the order ShortInt, Byte, SmallInt, Word, Integer,
    Cardinal, Int64, UInt64 (UInt64 holds what Int64 holds, as for a signed
    variable); the reals as for a 32-bit variable; an untyped parameter;
    Variant; a record's `Implicit`; then the integers not holding it, widest
    first (the order of those four: dcc64 37.0, 2026-11-29). `1..10` takes
    ShortInt over Byte
    over SmallInt and an untyped `const` over Variant; `-5..5` takes UInt64
    over Single, and Cardinal over Word over Byte only after Variant and
    `Implicit(A: Integer)`; `0..1000` takes SmallInt over Word, Byte over
    ShortInt last.
  - *a SUBRANGE parameter* ranks with the integers of its size (1, 2, 4 or 8
    bytes): one holding the argument's range (a constant's value) just above
    the best integer of its size that holds it, one not holding it just below
    the worst integer of its size that does not. A Byte takes its own type,
    `0..255`, `0..1000`, SmallInt, Word, ...; an Integer Cardinal, Word,
    SmallInt, `0..1000`, Byte = `0..255` (one range, a tie), ShortInt,
    `1..10`, `-5..5`, all lossy; `5` takes `-5..5` over `1..10` over ShortInt
    over Byte over `0..1000` over SmallInt.
  - *an enumeration or character subrange:* an enumeration value goes to its
    enumeration and to a subrange holding its range as a conversion that loses
    nothing, above an untyped parameter (`F(SE)` for an `e1..e2` value takes
    F(TE) over F(const A)); to a narrower subrange of its enumeration below
    Variant (`F(E)` takes F(Variant) over F(TESub)). A `'a'..'z'` value is a
    Char (strings as for a Char, no AnsiChar), and a `'a'..'z'` parameter
    takes a Char above every string (F(TSubC) over F(string)).
  - *a real literal* ranks as an Extended (it takes Extended over Double on
    dcc64 as on dcc32); a *true constant* whose value Currency holds exactly
    (`const K = 1.5`, `0.1`, `-2.5`, `2.0`; not `1.23456`, `1e30`) ranks as a
    Currency, on dcc32 as on dcc64 although dcc32 infers an Extended for it
    (3.1.3): `F(K)` takes F(Currency) over F(Extended), `F(1.5)` the reverse.
  - *an integer operator over variables* is ranked by the anonymous subrange
    it is computed in (4.2.1), as a subrange value is by its range: `+ - * div
    mod` and a sign over operands all inside Integer's range are
    `0..High(Integer)` when no operand can be negative and the operator is not
    `-`, `shl` / `shr` when the left operand cannot be (`B + B`, `B * 2`,
    `Su + 1`, `W shr 1`, `B div B2` take Integer, then Cardinal over Int64),
    Integer otherwise (`W - W`, `-B`, `B + I`: Int64 over Cardinal, as an
    Integer variable); `and` / `or` / `xor` are the HULL of their operands'
    ranges - a constant's is its value, a nested operator's the range read
    here - ranked by that range (`B and 300`, `S510 and S510` of a `0..510`,
    `Su and S510`: SmallInt over Word over Integer over Cardinal; `B and Su`,
    `X128 and 5`: as a Byte; `W and Su`: as a Word; `B and -1`, `SN and B` of
    a `-255..255`: as a SmallInt), but a hull inside `0..127` ranks as a
    ShortInt (`Su and Su2` of two `0..9`, `Su and 5`, `X100 and X100` of a
    `0..100`: ShortInt, SmallInt, Integer, Int64, then the unsigned ones) -
    though `var X :=` infers such an operator otherwise (4.2.1). The operands'
    order does not count but for `-1 and B`, which ranks as an Integer where
    `B and -1` ranks as a SmallInt (dcc64 37.0, 2026-11-13). `CU * 2` of a
    Currency takes Extended over Currency, though `var X := CU * 2` infers a
    Currency and `F(CU * CU)` takes the Currency one.
  - *the target:* dcc32 ranks alike except where its 10-byte Extended counts:
    a Currency or Comp takes Extended over Variant, and a Variant or a 64-bit
    integer Extended over Currency.
- ⚠️ *Strings and characters* (dcc64 and dcc32 37.0, 2026-11-05; the kinds
  string, AnsiString, WideString, ShortString, RawByteString, UTF8String,
  PChar, PAnsiChar, Char, AnsiChar, Variant):

  | argument | targets, best first |
  |---|---|
  | a Unicode string value (string, WideString) | its own type; string over WideString; Variant; AnsiString = UTF8String = RawByteString; ShortString |
  | a Char variable | Char; then as a string |
  | an AnsiString | AnsiString; UTF8String = RawByteString; string; WideString; Variant; ShortString |
  | a UTF8String | UTF8String; AnsiString = RawByteString; string; WideString; Variant; ShortString |
  | a RawByteString | RawByteString; UTF8String; AnsiString; string; WideString; Variant; ShortString |
  | a ShortString | ShortString; UTF8String = RawByteString; AnsiString; string; WideString; Variant |
  | an AnsiChar | AnsiChar; UTF8String = RawByteString; AnsiString; ShortString; string; WideString; Variant |
  | an AnsiChar element `PA[0]` of a PAnsiChar, `S20[1]` of a `string[N]`, `Cy[1]` of a `type AnsiString(cp)`, and an inline variable inferred from one | UTF8String; RawByteString = AnsiString; AnsiChar; ShortString; string; WideString; Variant (7.2.1) |
  | a PChar | PChar; Pointer = string; WideString; *untyped*; *Implicit* - from PChar above from Pointer; AnsiString = UTF8String = RawByteString |
  | a PAnsiChar | PAnsiChar; UTF8String = RawByteString; Pointer = AnsiString; string; WideString; ShortString |
  | a string literal or string constant (`'abc'`, `''`, `#13#10`) | string; WideString; PChar; *untyped*; Variant; PAnsiChar; the Ansi kinds; ShortString |
  | a one-character literal (`'a'`, `#0`) | Char; string; WideString; AnsiChar = PChar; Variant; PAnsiChar; the Ansi kinds; ShortString |

  - *Not reached:* a Char and an AnsiChar variable never convert into each
    other; a PChar or PAnsiChar parameter takes no string variable; a Variant
    takes no PChar or PAnsiChar; a ShortString parameter no PChar (6.3.4). No
    pointer type of the program's own is a string, even one to a character
    (`PC2 = ^Char` for string: E2010), though under `{$T+}` it meets PChar as
    a pointer of its base. dcc64 37.0, 2026-11-29.
  - ⚠️ *A one-character literal is a `Char` constant:* 'a' (`#$41`, `Chr(65)`)
    takes `F(C: WideChar)` over `F(C: AnsiChar)`, and `F(const S: string)`
    over `F(C: AnsiChar)`. It stays one in parentheses and as both branches of
    an inline `if`: with `P(C: Char)` and `P(const S: string)`, `P(('x'))` and
    `P(if B then 'a' else 'b')` call the Char one. Adjacent pieces are ONE
    literal of their joint length (B.6.1): `P(#13#10)` and `P('a'#0)` call the
    string one. dcc32 / dcc64 37.0, 2026-10-12.
  - *A character constant typed by a cast* - `AnsiChar('/')`, a constant
    declared so - takes the overload of its own type when nothing else decides
    (`G(KAC)` for `G(C: AnsiChar)` beside `G(C: Char)`), but another argument
    outvotes it: `F(U, KAC)` for a `string` U takes `F(const A: string; C:
    Char)` over `F(const A: AnsiString; C: AnsiChar)`, with two such constants
    too - it fits either character type as a literal does. The conversions
    reported are those of the chosen overload (7.3.2). dcc64 / dcc32 37.0,
    2026-11-28.
  - *A static array of characters is a string too* (7.3.3) and goes to the
    string of its OWN character: `array[0..2] of Char` and `array[1..3] of
    Char` go to string and AnsiString, the zero-based one to PChar as well,
    `array[0..2] of AnsiChar` to string, AnsiString and PAnsiChar - each below
    `array of Char` (`array of AnsiChar`), string above PChar; none reaches
    Pointer, Variant or TArray<Char>. Beside `UpperCase(const S: string)` and
    `UpperCase(const S: AnsiString)` an `array[0..N] of Char` takes the
    `string` one, an array of `AnsiChar` the AnsiString one. The pointer is
    the element's own and never the other's: between `F(P: PAnsiChar)` and
    `F(P: PWideChar)` an `array[0..9] of Char` takes the second and an
    `array[0..9] of AnsiChar` the first (`StrLen(Buf)` over a Char buffer is
    the PWideChar overload). A dynamic `TArray<Char>` is no string (`E2250`
    for string, PChar), though it goes to Pointer and Variant. dcc64 / dcc32
    37.0, 2026-11-28.
    An array type WRITTEN IN PLACE ranks as a named one - the argument is a
    value of that unnamed type (2.6.1): for `var Buf: array[0..200] of Char`
    `P.GetPrinter(Buf, Buf, Buf, H)` takes `GetPrinter(ADevice, ADriver,
    APort: PChar; var AMode: THandle)` over the `var ... string` overload
    (and reports its `deprecated`), `Q(Buf)` takes `Q(P: PChar)` beside
    `Q(var S: string)` and `T(const S: string; N: Integer)` beside `T(P:
    PChar; N: Integer)`; a field declared so (`FBuf: array[0..9] of Char`,
    `R.IP`) alike. No array takes an Integer: `W(X)` of an `array[0..1] of Integer` beside `W(P: PChar)`
    and `W(I: Integer)` is `E2250`, and so is an `array[0..15] of AnsiChar`
    there. Across two units the same holds: with System.SysUtils and
    System.AnsiStrings both used, `StrPas(WBuf)` and
    `ExcludeTrailingPathDelimiter(WBuf)` of a Char buffer call SysUtils'
    (PWideChar / string) overloads, while
    `StrPas(ABuf)` and `StrLen(ABuf)` of an AnsiChar buffer are `E2251
    Ambiguous overloaded call` - both units declare the PAnsiChar one.
    dcc64 / dcc32 37.0, 2026-11-30.
  - *ShortString parameters.* `var X: ShortString` is of the type OpenString
    (6.2.2; `{$P+}`, the default, read at the token after the parameter's type
    - under `{$P-}` it takes a ShortString alone, and a `string[10]` goes to a
    `const S: string` beside it): it takes a variable of any short string type
    - a `string[10]` above every conversion and below its own type
    `string[10]` - and a ShortString variable below the value, `const` and
    `out` ShortString candidates, which take it exactly. A ShortString for a
    `string[10]` parameter may lose characters: it ranks below the other
    string kinds, Variant and an untyped parameter. dcc64 37.0, 2026-11-07.
- ⚠️ *Records* (dcc64 37.0, 2026-11-29). A record argument goes to its own
  type; then to an untyped parameter; then to a record through a `class
  operator Implicit` that takes it - and to nothing else: a Variant parameter
  refuses it (`E2010 'Variant' and 'TR'` for a lone one; beside it the
  `Implicit` candidate is called). What reaches a record parameter is a record
  of its type and what its `Implicit` operators take (6.3.4; the order among
  user conversions: 6.3.5).
- ⚠️ *Classes, interfaces, class references and nil* (dcc64 37.0, 2026-11-06;
  nil 2026-11-29). Each conversion here is a built-in one that wins over every
  user conversion of the same value:

  | argument | targets, best first |
  |---|---|
  | a class instance | its own class; its ancestors, the NEARER first, TObject last; the interfaces it implements, an interface over its own ancestor, two unrelated ones `=`; the untyped Pointer; *untyped*; *Implicit* |
  | an interface | its own type; its ancestors, the nearer first; *untyped*; Variant = OleVariant |
  | an interface TYPE NAME | TGUID; a record whose `Implicit` takes a TGUID |
  | a class reference | its own type; the class references of its ancestors, the nearer first; Pointer; *untyped*; a record through `Implicit(A: Pointer)` |
  | nil | Pointer; a typed pointer (PChar = PByte = PGUID); a plain or `of object` procedural type (=); a class, the deeper first, two off one chain `=`; an interface or a `reference to` type, the deeper first; a class reference; a dynamic array (TBytes = TIntDyn); *Implicit*, by the level of its built-in part |

  - *A class instance:* with `T3 < T2 < T1 < TInterfacedObject`, an argument
    of T3 takes F(T2) over F(T1) over F(TObject). Every class beats every
    interface, TObject included (`F(TObject)` over `F(IB)` for a T1 that lists
    IB); IB over IA over IInterface; two unrelated interfaces tie however far
    up its classes list them (T4 lists IA, T2 lists IX: IA = IX for a T4). It
    reaches an interface only when its class or an ancestor class LISTS that
    interface - not the listed one's ancestors (14.2.1): a T1 that lists IB is
    E2250 for F(IA), a class listing IA on a TObject base is E2250 for
    F(IInterface). It reaches no unrelated class, typed pointer (`PGUID`),
    Variant, TGUID or class reference (TClass).
  - *An interface:* an IC takes IB over IA over IInterface. It reaches no
    class (not even TObject), no pointer, no descendant or unrelated
    interface, no TGUID.
  - *An interface type name* (`Supports(X, IFoo)`) is its GUID: TGUID over a
    record through it, and nothing else - not the interface itself, an
    ancestor, Pointer, string or Variant (one with no GUID: E2232, 6.3.4).
  - *A class reference:* a TComponentClass takes TPersistentClass over TClass.
    It reaches no typed pointer, class, interface, procedural type, dynamic
    array, Variant or number.
  - *nil:* T1 over TInterfacedObject over TObject; IA over IInterface, IA =
    TProcRef = IX; a plain and an `of object` type tie (TP1 = TM1), both above
    TObject, above a `reference to` type, above IInterface; TObject, TProc and
    IInterface each above TClass, TClass above TBytes; through `Implicit`, TRp
    (from Pointer) over TRpc (from a typed pointer), and TRp over TRo (from a
    class) over TRa = TRu (from interfaces). nil reaches no Variant,
    OleVariant, string, TGUID, static array or open array (`E2250`; an untyped
    `const`: `E2036`), nor a record but through an `Implicit` from a pointer,
    a class or an interface (a record whose `Implicit` takes a TGUID, and
    `TMethod`, are E2250).
  - *Through `Implicit`* the built-in part ranks as a level of its own: a
    class to its ancestor and a class to an interface are one level
    (`Implicit(A: TObject)` = `Implicit(A: IInterface)` for a T1), a class to
    Pointer below them; an interface to itself above an interface to its
    ancestor.
  - *Anomalies:* an instance of a GENERIC interface ranks unlike an ordinary
    one - for a TG listing IG<Integer>, F(IG<Integer>) = F(IInterface) and =
    F(TObject); for nil F(IG<Integer>) = F(IInterface), and a generic
    `reference to` instance ties with IInterface too (TProc<Integer> =
    IInterface). A distinct `type IA` is a new interface whose ancestor is
    IA's ancestor: an IA variable does not reach it, and it does not reach IA.
- ⚠️ *Pointers* (dcc64 37.0, 2026-11-06). A typed pointer type is nominal
  under the default `{$T-}` (10.1.5) in an argument too:

  | argument | targets, best first |
  |---|---|
  | a typed pointer value (a variable, a function result, a cast `PI(P)`, `P + 1` of a PByte or a PChar) | its own type (a weak alias is it); under `{$T+}` at the call every typed pointer of its base (=); the untyped Pointer; *untyped*; *Implicit* - one from its exact type above one from Pointer (TRpi over TRp for a PI) |
  | an untyped Pointer value (a variable, a function result, a typed constant, a cast `Pointer(X)`) | Pointer; every typed pointer (=, PChar and PAnsiChar included); the single element of `array of Pointer`; every plain procedural type alike, whatever its signature or convention; a class, the deeper first, a class reference between TObject and its descendants; *untyped*; *Implicit* - from Pointer above one from a typed pointer, and one from a plain procedural type |
  | an integer constant expression of value 0, of 32 bits or less, that is not a lone constant name (`0`, `$0`, `0 + 0`, `K0 + 0`, `K5 - 5`, `-K0`, `Low(Byte)`, `Ord(False)`, `Byte(0)`; 10.1.2) | every number; Variant; every typed pointer (=); Pointer; *Implicit* |
  | `@X` under `{$T+}` | every typed pointer of X's type (=); Pointer; *Implicit* |

  - *A typed pointer* under `{$T-}` reaches no other typed pointer - not one
    of the same base (`PI2 = ^Integer` for a `PI = ^Integer`, System's
    PInteger), not a distinct copy `type PI`, not an inline `^Integer` - and
    no class, class reference, interface, procedural type, array (dynamic,
    static or `array of Pointer`), `array of const`, number, character,
    string, Variant (E2250). Under `{$T+}`: PI > PI2 = PInteger = `type PI` >
    Pointer for a PI; PByte > PB for a PByte. The character pointers also go
    to the strings (*Strings and characters* above).
  - *An untyped Pointer value* reaches no interface, method pointer,
    `reference to` type, Variant, number, string, `TMethod` or array. A
    function RESULT of type Pointer reaches no procedural type (a function's
    name is its procedural value there, E2250).
  - *`@X` and `Addr(X)`* under `{$T-}` are untyped Pointer values that are no
    variables: as a Pointer variable, but no untyped `const` / `var` parameter
    (E2036), no `var` parameter, no `array of Pointer` element. `@` of a
    routine, of a procedural variable (`@vP1`, `@vM1`, `@vR1`: the routine's
    address) or of an overloaded name is one too; `@P` of a procedural
    variable is also the variable itself (4.8) and takes the parameters a
    variable takes. `Addr(X)` stays untyped under `{$T+}`. Under `{$T+}` `@X`
    is a pointer to X's type (4.8): `@I` for PI, PI2, PInteger; `@B` for PB,
    PByte; `@Ch` for PChar but not for string; `@` of a routine or of a
    procedural variable goes to Pointer alone (and a record's `Implicit` from
    Pointer) - `@G1` reaches neither PByte nor TP1. `@O.M1` is `E2036 Variable
    required`.
  - *Anomaly:* `@S[I]` of a STRING - not of a static Char array or a Char
    variable, which give their typed pointer - is a PChar (of an AnsiString or
    a ShortString a PAnsiChar) that also goes to its string kind, ABOVE its
    own pointer type: string > PChar > Pointer > AnsiString for a Unicode
    string, AnsiString > PAnsiChar > Pointer > string for an Ansi or short
    one; a record's `Implicit` from Pointer ranks above the other string kind,
    Pointer ties the own kind (E2251), an untyped `const` parameter refuses it
    (E2036). `@P[I]` of a PChar reaches Pointer alone among the pointers, and
    such a record. `@A[I]` of a dynamic array is taken by an untyped `const`
    where `@X` is E2036 (dcc64 37.0, 2026-11-07).
  - *The constant 0* ranks its pointers below every number and Variant, above
    a record, and reaches them with `W1013 Constant 0 converted to NIL`
    (10.1.2, which owns what such a constant is): every integer constant
    expression of value 0 - `0`, `K0 + 0`, `K5 - 5`, `K0 * 1`, `+K0`, `-K0`,
    `Low(Byte)`, `Ord(False)`, `Byte(0)`, `Integer(0)`, `SizeOf(I) - 4` - but
    a lone constant name, bare or in parentheses: `F(K0)` and `F((K0))` for
    `const K0 = 0` are `E2010 Incompatible types: 'Pointer' and 'Integer'`, in
    an overload set too (naming the first pointer candidate), and a 64-bit one
    (`Int64(0)`) is E2250. No other integer is such a value: no number goes to
    a pointer, no pointer to a number (E2250). dcc64 37.0, 2026-12-20,
    2026-12-21.
  - *A string literal* goes to PChar and PAnsiChar (*Strings and characters*)
    and to no other pointer, Pointer included; a string or character variable
    to no pointer at all. *An interface* reaches no pointer; *a dynamic array*
    Pointer and no typed pointer (*Arrays*).
  - For an untyped parameter `0`, `K0`, `'a'`, nil, `@X`, `PChar(S)`, `P + 1`
    are pure values (class T of 4.14): E2036 for a `const` one, E2197 for a
    `var` one (6.2.7; dcc64 37.0, 2026-12-21).
- ⚠️ *Procedural values* (dcc64 37.0, 2026-11-06). What a procedural parameter
  takes is decided by the signature (6.6.1); a difference in any part of it is
  `E2250` in an overload set (alone, `E2009 Incompatible types: 'Parameter
  lists differ'` / `'Calling conventions differ'`, `E2010` for a parameter's
  type). Parameter names and defaults do not count. Then the kinds:

  | argument | targets, best first |
  |---|---|
  | a routine's name - a unit-level routine, a static class method | every plain procedural type of its signature (=); every `reference to` type of it (=) |
  | a method's name - an instance method, a non-static class method, through an instance or the type (`O.M1`, `TC.CM1`, `O.CM1`) | every `of object` type of its signature (=); every `reference to` type of it (=) |
  | a parameterless function's name | the result's own type; the function's procedural type; a `reference to` type of it (=); the result's conversions |
  | a procedural variable (a field, a property, a call's result alike) | its own type (a weak alias is it); a distinct plain or `of object` type of its signature; a `reference to` type of it |
  | a `reference to` value | its OWN type alone (6.3.4) |
  | an anonymous method | the `reference to` types of its signature (=) (17.2.1) |

  - *A routine's name:* G1 for `TP1` / `TP1d = type TP1` is E2251, and `TR1` =
    `TProc<Integer>`; never plain to `of object` or the reverse (`E2009
    'regular procedure and method pointer'`). A generic method instantiated in
    place (`O.GM<Integer>`, `TC.GS<Integer>`) ranks as any method. A routine's
    name reaches nothing else: not Pointer, Variant, TObject, IInterface, a
    record, `TMethod` (`E2035 Not enough actual parameters` for one with a
    parameter, `E2250` for one without), nor the single element of an open
    array (`G1` of `procedure G1(A: Integer)` for `array of Integer`: E2250).
  - *An overloaded name* goes wherever one of its overloads fits: GO with
    `GO(A: Integer)` and `GO(const S: string)` takes `TP1` and `TPs` alike
    (E2251 between them), each over a `reference to` type. *Anomaly:* a
    METHOD's set reaches a `reference to` type through its first overload
    alone - `O.MO` with `MO(A: Integer)` declared before `MO(const S: string)`
    goes to TR1 and TProc<Integer> but not to `reference to procedure(const S:
    string)` (E2250), while it reaches both `of object` types, and the
    unit-level GO reaches both `reference to` ones.
  - *A parameterless function's name* is also a call (6.6.1): GF0 (`function:
    Integer`) takes F(Integer) over F(TF0) over F(TRF0) = F(TFunc<Integer>)
    over every conversion of the result (F(Int64), F(Byte), F(Double),
    F(Variant)): the result's exact type above the routine as a value, the
    value above the result's conversions. A function whose result is itself
    procedural is not called for a procedural parameter: GFP (`function: TP1`)
    takes F(TFP) for `TFP = function: TP1` and is `E2250` for F(TP1). A
    function with a parameter the caller must supply is no value (GF1 for
    F(Integer), F(Variant): `E2035`).
  - *A procedural variable:* a TP1 for `TP1d = type TP1`, a TP1d for TP1, a
    TM1 for `TM1x = procedure(A: Integer) of object`. A variable of a
    parameterless function type is also a call: a TF0 takes F(TF0) over
    F(Integer) over F(TRF0) over F(Int64) and F(Double); a `reference to
    function: Integer` variable F(TRF0) over F(Integer) over F(Variant). One
    of a procedure type, or of one needing an argument, reaches no other
    parameter (Pointer, Variant, TObject, a record with an `Implicit` from its
    own type: E2035 / E2250).
  - *An anonymous method* goes to no distinct copy of a plain type either, nor
    to Variant. *A nested routine* is no value: E2094 for a plain parameter,
    `E2555 Cannot capture symbol` for a `reference to` one (6.9).
  - An untyped parameter ranks under a procedural value's built-in
    conversions, above Variant and a record.
- ⚠️ *Sets* (dcc64 37.0, 2026-11-06). A set parameter takes a set, a set
  constructor `[...]` (`[]` included; 6.3.7) or a true constant whose value is
  one (`const KS = [e1, e2]`) - nothing else: no number, character, string,
  enumeration value, Variant, pointer, `nil`, array or class (E2250 for each).
  A set VALUE (a variable, a typed constant, a function result, an expression)
  goes to: its own type (an alias is its own type); every other set type that
  meets it (=; `set of TE` declared twice); *untyped*; *Implicit* - and as the
  single element to an open array of its own type (`array of TSE` takes a
  TSE); not to Variant, OleVariant, an array of any kind, TObject, IInterface,
  a number or a class reference.
  - *Two set types meet* when their base types are of one ordinal family: the
    integers (`set of Byte`, `set of 0..5`, `set of 10..20`), the characters
    (`set of Char`, `set of AnsiChar`, `set of 'a'..'z'` - a set of Char is a
    set of AnsiChar, 2.4.1), Boolean, or ONE enumeration with its subranges
    and distinct copies (`set of TE`, `set of TESub` for `TESub = e1..e3`,
    `set of TEd` for `TEd = type TE`, a second `TSE2 = set of TE`, a distinct
    `type TSE`, an anonymous `set of TE`). Sets of two enumerations do not
    meet (`set of TF` for a `set of TE` parameter is E2250), nor an integer
    set and a character set. The base's range does not matter: a `set of 0..5`
    value goes to `set of 10..20`.
  - *One rank for all that meet:* a TSE2 for TSE / TSESub / TSEd is E2251, a
    `set of 0..5` for `set of Byte` / `set of 10..20` too, a `set of Char` for
    `set of AnsiChar` / `set of 'a'..'z'` too. Any of them beats a record
    through `Implicit` (a TSE2 takes F(TSE) over F(TRs) whose `Implicit` takes
    TSE).
  - *A set expression* is ranked by its type (4.6): `vS05 * vSB` is a `set of
    Byte`, `vSESub + vSE` a TSE, `vSE * vSE2` a TSE, `vSE2 * vSE` a TSE2,
    `vSC + vSAC` a `set of Char`; the anonymous set of two bases neither of
    which holds the other, or of a `[...]` on the left, has no type among the
    candidates' - `vS05 + vS1020` is E2251 for `set of 0..5` / `set of
    10..20`, `[e1] + vSE` is E2251 for TSE / TSESub, while `vSE + [e1]` takes
    TSE.
- ⚠️ *Arrays* (dcc64 37.0, 2026-11-06). An array type is NOMINAL (8.1.1): a
  typed array value - a variable, a field, a call's result - goes to its own
  type alone among the array types, under any name of it (a weak alias `TDAal
  = TDA`; the generic instances of one element are one type). Each of these is
  another type and `E2250` in an overload set (`E2010` alone): a second
  declaration with the same element (`TDA2 = array of Integer` for a TDA), a
  distinct copy (`TDAd = type TDA`), a static array of the same bounds and
  element (`TSA2 = array[0..1] of Integer` for a TSA), a static array for a
  dynamic one and the reverse, an array of another element
  (`TArray<TComponent>` for `TArray<TObject>`, a TBytes for
  `TArray<Integer>`), a TDA for `TArray<Integer>`, and an array whose type is
  written inline (`var A: array of Integer`, `array[0..1] of Integer`, `array
  of array of Integer`), which no named type takes.

  | argument | targets, best first |
  |---|---|
  | a dynamic array value | its own type; an open array of its element (value, `const` and `var` alike - 6.2.6) = an open array of its own type, as the single element = Pointer; *untyped*; Variant = OleVariant; *Implicit* from its type |
  | a static array value | its own type; an open array of its element (every mode alike); *untyped*; *Implicit* |
  | a single value of the element type (6.2.6) | its own type; `array of` its type (class 2, 6.3.5); every heavier conversion of it |

  - *A dynamic array:* `array of TDA` for a TDA and `array of TArray<Integer>`
    for a TArray<Integer> are E2251 beside `array of Integer`. It goes to
    Variant with any element (a `TArray<TObject>` compiles and raises
    EVariantTypeCastError at run time), to a record through an `Implicit` from
    its type (`TRa.Implicit(const A: TArray<Integer>)`) below Variant, and to
    nothing else - no TObject, interface, number, string, set or typed
    pointer. *Anomaly:* a value open array ties Pointer (E2251) while a `var`
    one is preferred to it.
  - *A static array* never goes to Pointer or Variant; one of characters is a
    string too (*Strings and characters*).
  - *A single value:* a Byte takes `array of Byte` over Integer, Variant and
    an untyped parameter; an Integer `array of Integer` over Int64, Double and
    Variant; a TObject `array of TObject` over Pointer; a string `array of
    string` over AnsiString, PChar and Variant; a Variant `array of Variant`
    over TArray<Integer>; `GI`, `A[0]`, `P^`, `Obj.Prop`, `Integer(C)` take
    `array of Integer` over an untyped parameter - and each loses to its own
    type (`array of TObject` below TObject for a TObject, `array of string`
    below `string` for a string variable). A TComponent for `array of
    TComponent` / TObject is E2251, and so is a string for `array of string` /
    WideString; a character's conversion to a string of its width is lighter
    (class 1): a Char takes `string` over `array of Char`, an AnsiChar
    `AnsiString` over `array of AnsiChar` (dcc64 37.0, 2026-11-29). It must be
    of the element type exactly: a TComponent goes to no `array of TObject`, a
    Byte to no `array of Integer`; `5`, `K5`, `I + 1` reach no `array of
    Integer` (which values are single values: 6.2.6).
  - *A typed array among open-array parameters* takes the one of its element
    alone - elements are not converted, and `array of const` takes an array of
    TVarRec alone (6.2.6): beside `array of const`, `array of string` takes a
    `TArray<string>`, a `TStringDynArray`, an `array[0..1] of string` and a
    string variable, and `array of const` a `TArray<TVarRec>`; `array of
    Integer` beside `array of Int64` takes a `TArray<Integer>`, and a
    `TArray<Byte>` is `E2250` for the pair; `array of Variant` beside `array
    of const` takes a `TArray<Variant>`, and a `TArray<string>` is E2250. A
    parameter of the argument's own type beats the open array
    (`TArray<string>` over `array of string` for a `TArray<string>` or a
    `TStringDynArray`). dcc64 37.0, 2026-11-02.
  - nil and Variant for a dynamic-array parameter: the rows of nil and of
    Variant above. A Pointer variable reaches no array but as the single
    element of `array of Pointer`.
  - A `[...]` against arrays and sets: 6.3.7.

### 6.3.7 `[...]` arguments: open-array constructors and sets

| | |
|---|---|
| **Introduced** | Delphi 4 |
| **Deprecated** | - |
| **Status** | ✅ Current |

A bracketed list has no type of its own: it is an open-array constructor, a
dynamic array's value or a set, by the parameter it is ranked against - and it
is ranked by its worst element.

**Example**

| overloads | argument: the overload chosen |
|---|---|
| `array of const` / `array of string` | `['a', 'b']`, `['ab']`, `[S]`: `array of string`; `[1, 'b']`: `array of const`; `[]`: `E2251` |
| `array of string` / `TArray<string>` | `['a', 'b']`: `array of string` |
| `array of const` / `array of Variant` | `[1, 'b']`: `array of const` |
| `array of Integer` / `set of Byte` | `[1, 2]`: `array of Integer`; `([1, 2])`: the set |

**Semantics & parsing notes**

- ⚠️ *In an argument the brackets are an open-array constructor:* a range in
  them is `E2029 ']' expected but '..' found` for a routine with one
  open-array parameter and fits no array overload of a family
  (`Split(['a'..'c'])` is `E2250`; a set parameter takes it); in parentheses
  they are a set (8.2.2) and fit no open array (`J((['a', 'b']))` is `E2250`),
  no `array of const` and no dynamic array (`D(([1, 2]))` for `D(const A:
  TArray<Integer>)` is `E2010 Incompatible types: 'TArray<Integer>' and
  'Set'`) - beside a `set of Byte` overload `R(([1, 2]))` takes the set one
  whichever is declared first, while `R([1, 2])` takes `array of Integer`; the
  parentheses of a generic method's argument list (`TG.G<Integer>([1, 2])`)
  are the call's own; `['a'] + ['b']` as an argument is `E2029 ')' expected
  but '+' found`. A true constant holding a `[...]` is a set too - `KS`, `KB =
  [1, 2]`, `KE = []` reach no open array, dynamic array or `array of const`.
  The parameter's mode takes no part in the ranking (a `var` open array chosen
  for a `[...]`: E2197, 6.3.4). dcc64 37.0, 2026-11-03.
- ⚠️ *Its WORST element decides.* Each element is ranked as it would be as a
  value argument for the parameter's element type (6.3.5, 6.3.6), and the
  candidate whose worst element ranks better wins; how many elements fit
  better, and their order, do not count. Over a Byte `B`, an Integer `I` and
  an Int64 `I64`, `[B, B, B, B, I]` takes `array of Integer` over `array of
  Byte` and `[I, I, I, I64]` `array of Int64` over `array of Integer`; `[C,
  ';']` takes `array of Char` over `array of string`, `[',', 'ab']` and `[',
  ', ',']` `array of string`. An element a candidate's element type does not
  take leaves that candidate out (`[1, 'b']` for `array of string`; `E2250`
  when none is left); a constant element out of the chosen element type's
  range is E1012 (`[1, 300]` for `array of Byte`, 2.6.2). dcc64 37.0,
  2026-11-02.
- ⚠️ *The scale of one element.* What an element is worth depends on the KIND
  of the parameter it is read against - an open array of T, `array of const`,
  a dynamic array of T (`TArray<T>`, a named `array of T` such as `TIntDyn =
  array of Integer`, `TStringDynArray`) or a set of T - and the candidate
  whose worst element stands higher wins. Best first, in the terms of the
  notes below:

  | rank | `array of T` | `array of const` | dynamic array of T | set of T |
  |---|---|---|---|---|
  | 1 | an exact element | | | an exact element - level with rank 1 AND rank 2 |
  | 2 | | | an exact element | |
  | 3 | a held constant | every element it takes (6.2.6) | | |
  | 4 | | | | a constant the base's range holds |
  | 5 | | | an exact constant | |
  | 6 | a widening | | | |
  | 7 | | | | a widening |
  | 8 | | | a widening | |
  | 9 | a conversion to Variant | | | |
  | 10 | | | a conversion to Variant | |
  | 11 | | | a narrowing | |
  | 12 | | | | a narrowing |
  | 13 | a narrowing | | | |

  An open array and `array of const` on rank 3 are `E2251`, and so are two
  dynamic arrays on one rank. Every pair of neighbouring ranks was compiled
  and run as a pair of overloads, in both orders of declaration (dcc64 37.0,
  2026-12-21), over a Byte `B`, an Integer `I`, a Word `W` and `S5: 0..5`:
  `[I]` takes `array of Integer` over `TArray<Integer>` over `array of const`
  over `array of Int64` over `TArray<Int64>` over `array of Variant` over
  `TArray<Variant>` over `TArray<Byte>` over `set of Byte` over `array of
  Byte` (every pair of the ten; `[W]` `array of Integer` over
  `TArray<Integer>` and on as `[I]` from `array of Variant`); `[5]` takes
  `array of Byte` = `array of const` over `set of Byte` over `TArray<Byte>`
  over `array of Int64` over `TArray<Int64>`; `[S5]` takes `array of const`
  over `array of Byte` over `array of Integer` over `set of Byte` over
  `TArray<Byte>` = `TArray<Integer>`; `[I, 5]` is E2251 for `array of Integer`
  / `array of const`, which both beat `TArray<Integer>`, which beats `array of
  Int64`. What the scale does not order is in the notes on sets below.
  - *An exact element* (ranks 1 and 2):
    - for an open array, a value of type T itself, under any of its names (a
      LongInt for Integer); a string constant for string; a Char value - a
      variable, a constant, a one-character literal - for string as well as
      for Char; an AnsiChar for AnsiString; `nil` or a Pointer for Pointer;
    - for a dynamic array, a variable of T (a typed constant is one), a
      typecast to T even of a constant (`[Integer(5)]`, a typed value as
      4.11.4 has it), a string constant for string, a Char value for Char and
      for string, `nil` or a Pointer for Pointer, a nested constructor for a
      dynamic-array element. `['a', 'b']`, `[C]`, `[S]` take `TArray<string>`
      over `array of const`, and `array of string` over `TArray<string>`;
      `[C]` and `['a']` take `TArray<Char>` over `array of string` (a Char
      value is still better for Char) and `array of Char` over `TArray<Char>`;
      `[I]` and `[TC]` for `TC: Integer = 5` take `TArray<Integer>` over
      `array of const`, `[nil]` and `[P]` `TArray<Pointer>`;
    - for a set, a value of the base type itself (a Byte variable for `set of
      Byte`, a TE variable for `set of TE`, an AnsiChar for any set of
      characters, a Boolean variable for `set of Boolean`): above `array of
      const` (`[B]` takes `set of Byte`, `[AC]` `set of Char`, `[BB]` `set of
      Boolean` over it), level with the open array and the dynamic array of
      that type (`[B]` for `set of Byte` / `array of Byte` and `set of Byte` /
      TArray<Byte> is E2251; `[E]` for TSE / `array of TE`, TSE / TArray<TE>
      too) - though the open array beats the dynamic one, so the set's exact
      element has no single place on the scale;
    - an ENUMERATION VALUE is exact for all three, constant though it is:
      `[e1]` takes `array of TE` over `TArray<TE>`, and is E2251 for `set of
      TE` beside either (`array of const` takes no enumeration - `E2150`,
      6.2.6). dcc64 37.0, 2026-12-21.
  - *`array of const` ranks every element it takes on rank 3,* just below an
    exact match, so `array of T` beats it only when EVERY element is exact for
    T, and loses to it as soon as one element needs a conversion.
    - *A held constant - the open array's rank 3, `E2251` beside `array of
      const`:* the worst element is a constant T holds without being of T
      exactly - an integer constant for an integer type of at most 32 bits
      that holds it (`[1]`, `[300]` for Integer and Cardinal, `[1]`, `[200]`
      for Byte), for Int64 one beyond 32 bits, `True` for Boolean, an
      AnsiString constant for string (`sLineBreak`, which is
      `_AnsiStr(#13#10)`), a string or char constant, `nil` or a Pointer for
      PChar - or a PChar for string or Pointer, a Double for Extended, an
      instance for its ancestor class (a TComponent for `array of TObject`).
      `[]` too, between `array of const` and any typed one.
    - *Below it for an open array* (ranks 6, 9 and 13): an ordinal or float
      variable widened or narrowed (a Byte for Integer, an Integer for Int64
      or Cardinal, a Single for Double), an integer constant for Int64 when it
      fits 32 bits, a real constant for any float type, an AnsiString variable
      for string and a string for AnsiString, an AnsiChar for Char and a Char
      for AnsiString, anything for Variant, `nil` for a class.
    - So `string.Join(',', ['a', S])` calls the `array of string` overload of
      `Join`, and `Join(',', [S, I])`, `Join(',', [S, AS])` over an AnsiString
      `AS` and `Join(',', [S, V])` over a Variant `V` the `array of const`
      one, declared first; `array of Variant` takes nothing from `array of
      const` but a constructor of Variants. `S.Split([','])`, `S.Split([C])`
      and `S.Split([Char(';'), Char('&')])` call the `array of Char` overload
      of `Split`, `S.Split([', '])`, `S.Split([#13#10])` and
      `S.Split([sLineBreak])` the `array of string` one.

    dcc64 37.0, 2026-11-02.
  - *A constant of a set and of a dynamic array* (ranks 4 and 5), each below
    `array of const` and above every conversion:
    - for a set, an integer or character constant the base's range holds, or
      `True`: below `array of const` and the open array of that type, above
      the dynamic array's exact constant (`[5]` takes `array of const` and
      `array of Byte` over `set of Byte`, `set of Byte` and `set of 0..5` over
      TArray<Byte>; `[True]` `array of Boolean` over `set of Boolean` over
      TArray<Boolean>; `['a']` `set of AnsiChar` over TArray<AnsiChar>);
    - for a dynamic array, an exact CONSTANT other than a string, a character
      or an enumeration value - an integer constant T holds, `True`, a true
      constant (`[N]`, `[N + 1]`, `[Low(Integer)]`), a class name for a class
      reference: `[1, 2]`, `[N]`, `[N, I]` take `array of const` over
      `TArray<Integer>`, `[True]` over `TArray<Boolean>`, `[TObject]` over
      `TArray<TClass>`; `[1]` takes `TArray<Integer>` over `array of Int64`
      and over `TArray<Int64>`, `[1.5]` `TArray<Extended>` over `array of
      Double`.
  - *The conversions* (ranks 6 to 13):
    - *a widening* - a Byte for Integer or Int64, an Integer for Double, an
      AnsiString for string, a descendant for its ancestor, `nil` or a Pointer
      for a class; for a set, a variable of a subrange of the base (a TESub
      for `set of TE`, `S5` for `set of Byte`). The open array's stands above
      the set's, the set's above the dynamic array's: `[B]` takes `array of
      Int64` over `TArray<Integer>`, `[CMP]` `array of TObject` over
      `TArray<TObject>`, `[ES]` `array of TE` over `set of TE` over
      TArray<TE>;
    - *a conversion TO Variant,* the open array's, then the dynamic array's:
      `[B]` takes `TArray<Integer>` over `array of Variant`, `[I]` `array of
      Variant` over `TArray<Variant>`;
    - *a narrowing* - for a dynamic array an Int64 or a Cardinal for Integer,
      a Variant for any type, an Extended constant for Double or Single, a
      string for AnsiString; for a set a wider variable (an Integer or a Word
      for `set of Byte`, a Byte for `set of 0..5`, a TE value for `set of
      TESub`). The dynamic array's stands above the set's, the set's above the
      open array's: `[I64]` takes `array of Variant` over `TArray<Integer>`
      and `TArray<Variant>` over `TArray<Integer>`; `[I64]`, `[CA]`, `[V]`
      take `TArray<Integer>` over `array of Integer`, `[1.5]` `TArray<Double>`
      over `array of Double`, `[V]` `TArray<string>` over `array of string`;
      `[I]` takes TArray<Byte> over `set of Byte` over `array of Byte`, `[B]`
      `TArray<ShortInt>` over `set of 0..5` over `array of ShortInt`, `[E]`
      `TArray<TESub>` over `set of TESub` over `array of TESub` (the last two
      dcc64 37.0, 2026-12-21);
    - *a constant outside the base's range, for a set* (`[15]` for `set of
      0..5`, `[e0]` for `set of TESub`) stands below a dynamic array's
      conversion to Variant: `[15]` takes TArray<Byte>, `array of Int64`,
      `TArray<Int64>`, `array of Variant` and `TArray<Variant>` over `set of
      0..5` (dcc64 37.0, 2026-12-21); its place among the narrowings was not
      determined. A Char for `set of Char` stands as low: `[C]` takes `array
      of const`, `array of Variant` and `TArray<Variant>` over it (dcc64 37.0,
      2026-12-20, 2026-12-21).
- ⚠️ *Against a DYNAMIC-array parameter* the constructor takes exactly the
  elements an open array of T takes (the same `E2250`, `E1012` for `[300]`
  against Byte, `W1012` for `[5000000000]` against Integer; `TArray<TVarRec>`
  takes none but `[]`, unlike `array of const`), each element a step BELOW the
  open array of T's match for it, as the scale has it. Two dynamic arrays of
  the same rank are `E2251`: `TIntDyn` beside `TArray<Integer>` for every
  constructor they take, `[B]` for `TArray<Integer>` / `TArray<Int64>`, `[1]`
  and `[200]` for `TArray<Integer>` / `TArray<Byte>`, `[I64]` for
  `TArray<Integer>` / `TArray<Double>`. A range in the brackets fits no
  dynamic array (`E2250`). dcc64 37.0, 2026-11-02.
- ⚠️ *Against a SET parameter* (6.3.6, *Sets*; dcc64 37.0, 2026-11-06):
  - *Every set a `[...]` fits ranks the same*, so two sets of one family are
    always E2251 for it (`[e1]` for TSE / TSESub, `[5]` for `set of Byte` /
    `set of 0..5`, `['a']` for `set of Char` / `set of AnsiChar`, `[]` for ANY
    two sets, even of two enumerations). An element of another family puts the
    set out (`[f0]` takes F(TSF) beside F(TSE), `[5]` F(TSB) beside F(TSE)),
    and so does an integer constant outside 0..255 for an integer set (`[B,
    300]` takes `array of Integer` beside `set of Byte`; alone, `[300]` for
    `set of Byte` is `E1012 Constant expression violates subrange bounds`).
    Any other constant outside the base's range is taken (`[5]` for `set of
    10..20`, `[e0]` for `set of TESub`, `[#$100]` for `set of Char`). A range
    in the brackets (`[e1..e3]`, `['a'..'z']`) or parentheses around them
    (`([e1])`) make a set constructor no array takes.
  - *Against an array or `array of const`* a `[...]` for a set ranks by its
    WORST element, read against the set's base type, on the scale above. So a
    set takes some constructors of elements both it and an open array fit:
    `set of Byte` over `array of Integer` a Byte or a Cardinal variable, over
    `array of Byte` an Integer, a Word, a ShortInt or a SmallInt one;
    `TSysCharSet` over `array of Char` an AnsiChar, while `['a']` and `[C]`
    take `array of Char`. Because a `[...]` ranks the same for every set it
    fits, the order is not one scale: `[B]` for `set of Byte` / `set of 0..5`
    is E2251, though the first ranks above TArray<Integer> and the second
    below it.
  - *Anomaly:* beside `array of AnsiChar` or `TArray<AnsiChar>`, `[C]` for a
    Char C is E2250 although `set of Char` alone takes it (the dynamic array:
    dcc64 37.0, 2026-12-21).
- *What else a `[...]` reaches.* A record only through a `class operator
  Implicit` from a set type its elements fit (`[e1]` and `[]` for TRset =
  `Implicit(const A: TSE)`; `[1]` does not), as a user conversion: a set type,
  a dynamic array, an open array and an untyped `const` parameter each take
  the brackets over it, `[]` too. An untyped `const` parameter takes a
  constant `[...]` (one that is none, `[I]`, is E2036 - 6.2.7), ranked below a
  set's, a dynamic array's and an open array's fit for it and above the
  record. No `[...]` reaches Variant (E2250, `[]` included), TGUID, a record
  without such an operator, a record through an `Implicit` from a dynamic or a
  static array, or a static array (E2250). To a `var` set parameter only a
  variable of the identical type goes. dcc64 37.0, 2026-11-07.
- ⚠️ *`[]` between two typed open arrays* is not decided by the ranking: it
  takes the more GENERAL element - the wider integer, unsigned first at one
  width (`array of Int64` over `array of Cardinal` over `array of Integer`
  over `array of Word` over `array of SmallInt` over `array of Byte` over
  `array of ShortInt`; UInt64 over Int64); any integer over any real; Double
  over Single (Double = Extended on Win64, Currency ties every real); string
  over WideString over PChar over AnsiString over ShortString, PChar over
  Pointer; an ancestor class over its descendant (TObject over TPersistent
  over TComponent), an interface the class implements over the class; an open
  array over a dynamic array of its element. Elements of two other families
  are E2251 (`array of Integer` / `array of string`, a Boolean, an
  enumeration, a record, Variant against anything), and so is `array of const`
  against any typed one. *Anomaly:* AnsiChar takes `[]` over string and
  WideString, ShortString over AnsiChar, Char over AnsiString and ShortString,
  while Char ties string and AnsiChar ties AnsiString - no order of the
  element types reproduces the characters. dcc64 37.0, 2026-11-07.

### 6.3.8 Ambiguous calls: E2251

| | |
|---|---|
| **Introduced** | Delphi 4 |
| **Deprecated** | - |
| **Status** | ✅ Current |

A call whose ranking (6.3.5 - 6.3.7) leaves two or more candidates best alike
is an error, never a silent choice by the declaration order; the few ties
that ARE broken silently are broken by the level a candidate comes from.

**Example**

```pascal
procedure S(A: Integer; B: Double); overload;
procedure S(A: Double; B: Integer); overload;
procedure D(X: Integer); overload;
procedure D(X: Integer; Y: Integer = 0); overload;
type
  TA = class
    procedure Q(X: Integer); overload;
    procedure N(X: Integer; Y: Double); overload;
  end;
  TB = class(TA)
    procedure Q(X: Integer; Y: Integer = 0); overload;
    procedure N(X: Double; Y: Integer); overload;
  end;
...
S(1, 1);     // E2251 Ambiguous overloaded call to 'S'
D(1);        // E2251: the default takes no part in the ranking
B.Q(1);      // TB.Q: the nearer level, the same parameter type
B.N(1, 1);   // E2251: the levels do not order a crisscross
```

**Semantics & parsing notes**

- ⚠️ *The rule.* After the candidates that are not viable are removed (6.3.4)
  each pair of the rest is compared argument by argument (6.3.5). A candidate
  that no other one beats, beside another such one, makes the call `E2251
  Ambiguous overloaded call to '%s'`. Two candidates tie when
  - *they convert every written argument alike* - the same parameter types
    with different defaults behind them (`D(1)` above; `D3(1)` over `D3(A:
    Integer; B: Integer = 0)` / `D3(A: Integer; B: string = '')`; `D6(1)` and
    `D6(1, 2)` over `D6(X: Integer; Y: Integer = 0; Z: Integer = 0)` / `D6(X:
    Integer; Y: Integer = 0)`, where `D6(1, 2, 3)` has one candidate), or two
    targets a row of 6.3.6 / 6.3.7 joins with `=`: an Integer for Single /
    Currency and for Double / Currency, `1.5` for Single / Currency, `True`
    for Boolean / LongBool, `nil` for two classes that are no ancestor of one
    another, two interfaces, two dynamic arrays, a plain and an `of object`
    procedural type, PChar / PAnsiChar, an instance for two unrelated
    interfaces its class implements (the value of `TA.Create` alike), `'abc'`
    or a string for AnsiString / RawByteString and for AnsiString /
    UTF8String, `'x'` for AnsiChar / PChar, `[]` for two sets, a set and a
    dynamic or an open array, two dynamic arrays (`[1, 2]` for `array of
    Integer` / `array of Byte` types too), an open array of Integer
    and one of string, `array of const` and any other array (`[1]` too), a
    Variant for a number and a string, a string and an enumeration, a Boolean
    and an Integer, Double and Currency or TDateTime, a dynamic array and an
    Integer, `1` or `'a'` for Variant / OleVariant;
  - *the arguments of the largest difference favour both* (the crisscross of
    6.3.5): `S(1, 1)`; `X(I, I)` over `X(A: Integer; B: Int64)` / `X(A: Int64;
    B: Integer)`; `Z4(I, I)` over `Z4(A: Integer; B: Double)` / `Z4(A: Int64;
    B: Integer)`; `X5(C, C)` for a `TC < TB < TA` over `X5(A: TB; B: TA)` /
    `X5(A: TA; B: TB)` and `Z1(C, C)` over `Z1(A: TB; B: TObject)` / `Z1(A:
    TA; B: TB)` (the depth of an ancestor step is not counted across
    arguments); `X6(I, I, I)` over `X6(A: Integer; B, C: Double)` / `X6(A:
    Double; B, C: Integer)` (one argument against two: the count is not
    counted either); `X2(1, 1)` over `X2(A: TRi; B: Integer)` / `X2(A:
    Integer; B: TRi)` with `Implicit(A: Integer): TRi`.

  No tie: one candidate better on some argument and worse on none - `X8(I,
  I)` with a third `X8(A, B: Integer)` beside the crossing pair, `Y2(I, C)`
  over `Y2(A: Integer; B: string)` / `Y2(A: Int64; B: Char)` (class 3 against
  class 1), `I6(1)` over Int64 / UInt64, `BS(I)` over Byte / ShortInt: every
  row of 6.3.6 that separates two targets by `;` separates them here. dcc64
  37.0, 2026-12-22.
- *Three candidates.* A third candidate better than both ends the tie (`X8`
  above); one that ties with them joins it: `T3(I, I, I)` over `T3(A:
  Integer; B, C: Int64)`, `T3(A: Int64; B: Integer; C: Int64)`, `T3(A, B:
  Int64; C: Integer)`, and `E3(1)` over `E3(X: Integer)`, `E3(X: Integer; Y:
  Integer = 0)`, `E3(X: Integer; const S: string = '')`, name all three; a
  third one worse than the pair is not named (`N3(I, I)` with `N3(A, B:
  Byte)` beside the crossing pair names two).
- ⚠️ *No written argument is a tie of everything callable so.* `D4;` and
  `D4()` over `D4` / `D4(X: Integer = 0)`, `D5` over `D5(X: Integer = 0)` /
  `D5(X: string = '')`, a function's `I := D7`, `I := D7()` and `I := D7 +
  1` over `D7` / `D7(X: Integer = 0)` are each E2251.
- ⚠️ *The levels of one type's joined set (6.3.3) break one tie alone: the
  same parameter types.* Where two candidates of DIFFERENT levels - a
  descendant's and an ancestor's, a helper's and its type's - take every
  written argument by the same parameter type, the nearer level's is called
  and the farther one is hidden, as a method of the same whole parameter
  list would be: `B.Q(1)` in the example runs `TB.Q`, and so does `B.Q2(1)`
  for TB's `Q2(X: Integer)` over TA's `Q2(X: Integer; Y: Integer = 0)`,
  `B.Q3(1)` for TB's `Q3(X: Integer; const S: string = '')` over TA's
  `Q3(X: Integer; Y: Integer = 0)`, `B.Q6(1, 1.5)` for TB's `Q6(X: Integer;
  Y: Double; Z: Integer = 0)` over TA's `Q6(X: Integer; Y: Double)`,
  `C.Q9(1)` for a grandchild's `Q9(X: Integer; const S: string = '')` over
  TA's `Q9(X: Integer)` and `Q9(X: Integer; Y: Integer = 0)`, and `A.Q1(1)`
  runs a class helper's `Q1(X: Integer; const S: string = '')` over the
  class's `Q1(X: Integer)` (each run, dcc64 37.0, 2026-12-22). A call that
  writes no argument is the same case, no parameter type being apart:
  `TB.Create` and `TB.Create()` over TB's `Create(X: Integer = 0)` and TA's
  `Create` construct through TB's, `B.Foo` over TB's `Foo(X: Integer = 0)`
  and TA's `Foo` runs TB's, `B.Bar` over TB's `Bar` and TA's `Bar(X: Integer
  = 0)` TB's - where one level holding both is E2251 (the note above). Two
  candidates of ONE level tie as ever, whatever the other levels hold:
  `B.R6(1)` over TB's `R6(X: Integer; const S: string = '')` and `R6(X:
  Integer; D: Double = 0)` is E2251, `A.R3(1)` over TA's `R3(X: Integer)` /
  `R3(X: Integer; Y: Integer = 0)` too, though `B.R3(1)` with TB's `R3(X:
  Integer; const S: string = '')` in front of them compiles. And a tie of
  DIFFERENT parameter types is a tie across levels as within one: `B.N(1,
  1)` in the example, `B.R1(1)` over TB's `R1(X: Currency)` and TA's `R1(X:
  Single)`, a helper's `N(X: Double; Y: Integer)` against its class's `N(X:
  Integer; Y: Double)`, `TB.Make(1, 1)` over a constructor of each level,
  `K.K(1)` over an interface's `K(X: Currency)` and its ancestor's `K(X:
  Single)`. The other tie the levels break is 6.3.5's: two candidates
  apart by class 6 conversions alone.
- ⚠️ *Units are no levels.* The unit-level sets that join (6.3.3) tie like
  one set, the same parameter types included: `UF(1)` over the program's
  `UF(X: Integer); overload;` and a used unit's `UF(X: Integer);
  overload;` is E2251, as are `U3(I)` over two used units' `U3(X: Integer)`,
  `W1(1)` over the program's `W1(X: Integer; Y: Integer = 0)` and a used
  unit's `W1(X: Integer)`, and `UN(1, 1)` over a crisscross of two units. A
  call through the unit's name ties within that unit's set (`U.U4(I)` over
  its `U4(X: Integer)` / `U4(X: Integer; Y: Integer = 0)`).
- *Where it is reported.* Every kind of routine alike - a unit-level
  routine, a method, a class method (through the type, a class reference or
  an instance), a constructor (`TA.Create(1)`, `A.Create(1)`), a record's
  method and its helper's, an interface's method, a call in a `with`, through
  `Self`, bare in a method, and `inherited V(1, 1)`. Beyond a call statement:
  - a PROPERTY whose accessor names an overloaded method two overloads of
    which fit the accessor's shape is E2251 at the property's declaration,
    naming the accessor: `property I[X: Integer]: Integer read GetI;` over
    `GetI(X: Integer)` / `GetI(X: Integer; Y: Integer = 0)`. An accessor
    whose overloads differ by a parameter type is picked by the property's
    index type and never ties (`property D[X: Single]` over `GetD(X: Single)`
    / `GetD(X: Currency)`);
  - an overloaded routine passed for a procedural parameter of an overloaded
    callee is E2251 at the call when it has an overload for each: `T(F)` over
    `T(P: TP1)` / `T(P: TP2)` with `F(X: Integer)` and `F(X: Double)` (6.3.6,
    *Procedural values*), as `T(nil)` is.
    An assignment never ties: `P1 := G` over `G(X: Integer)` / `G(X: Integer;
    Y: Integer = 0)` takes the overload of the target's exact signature;
  - a generic method: `TG.B(I)` over `B<T>(X: T)` / `B<T>(X: T; Y: Integer =
    0)`, `TG.C(I, I)` over `C<T>(X: T; Y: Integer)` / `C<T>(X: Integer; Y:
    T)`, `TG.G(O)` over `G<T: class>(X: T)` / `G<T>(X: T; Y: Integer = 0)`,
    and each with the type argument written. A plain method beside a generic
    one of the same instantiated parameters does not tie - the plain one is
    called (`TG.A(I)` over `A(X: Integer)` / `A<T>(X: T)`; 16.5.1).
- *The message.* `%s` is the routine's bare name - `'S'`, `'Create'`, `'N'`
  for a method, no type in front - except for a call with written type
  arguments, named as its E2250 is: `'TG.B<System.Integer>'`. dcc32 / dcc64
  print the tied candidates under it, one `Related method:` row each with
  the declaration's file and line - two rows, or all of a wider tie -, a
  method qualified by its type (`procedure TH.N(Double; Integer);`,
  `constructor TA.Create(Integer);`, `class procedure TG.B<T>(T; Integer);`),
  the nearer level's first (of two units' the used unit's before the
  program's own; three in no declared order); they are no errors of their
  own. The command-line
  compilers give the call's line and no column.
- *What can never tie.* Two declarations whose parameter lists differ by the
  parameters' modes alone (`X: Integer` beside `var X: Integer`, `const X`,
  `out X`; an untyped `var X` beside an untyped `const X`) are the second
  one's `E2004 Identifier redeclared` (6.3.2), and no call of the name is
  reported after it.

---

## 6.4 Inlining

### 6.4.1 The `inline` directive

| | |
|---|---|
| **Introduced** | Delphi 2005 |
| **Deprecated** | - |
| **Status** | ✅ Current |

Requests the compiler expand the routine body at the call site.

```pascal
function Min(A, B: Integer): Integer; inline;
```

The `{$INLINE ON | OFF | AUTO}` compiler directive controls whether the `inline`
hint above is honored at each call site that is in scope when the directive is
active (it is a compile-time switch, not per-routine - its setting at the CALL
SITE governs, and it can be toggled between calls in the same file):

- `ON` (the default) - a call to a routine marked `inline` is expanded in place;
  a call to a routine WITHOUT the hint is compiled as a normal call.
- `OFF` - the `inline` hint is ignored everywhere it is in effect; every call
  compiles as a normal call, even to a routine marked `inline`.
- `AUTO` - the compiler may inline **even routines with no explicit `inline`
  hint**, at its own discretion, in addition to honoring explicit hints.

**Semantics & parsing notes**

- `inline` is a **reserved word** (B.4.1) used as a routine directive: `var
  inline: Integer;` is `E2029 Identifier expected but 'INLINE' found` (dcc64
  37.0, 2026-11-29). It stands after the heading's `;` (before it, E1030 -
  6.5.1). It is a *hint*; the compiler may decline.

- ⚠️ *What else cannot be `inline`* (dcc64 37.0, 2026-12-02), each its own
  code:
  - a virtual, dynamic, overriding or message method: `E2425 Inline
    methods must not be virtual nor dynamic` (11.1.3) - the binding word written
    BEFORE `inline` (after it, `virtual` is no directive of the method: a
    field after methods, E2169);
  - a constructor or a destructor, a class one too: `E2442 Inline
    directive not allowed in constructor or destructor` (an overriding
    destructor is E2425 instead);
  - a routine with an open array parameter, `array of const` included:
    `E2439 Inline function must not have open array argument` - a unit
    routine, a nested one, a method, a `forward` heading or the
    implementation of one;
  - a method's IMPLEMENTATION heading takes no `inline` at all: `procedure
    TC.M; inline;` is `E1030 Invalid compiler directive: 'INLINE'`, whether
    or not the declaration says it (the declaration's `inline` is what
    counts).

  E2425 and E2442 stand at the routine's name, E2439 and E1030 at the word
  `inline`. After `abstract` the word is the parser's `E2029 'END' expected
  but 'INLINE' found`.
- ⚠️ *The three settings change the code generated,* not just what is accepted
  (dcc32 37.0, a program with the one call `Writeln(Min(3, 5))`): a `Min`
  marked `inline` is expanded in place under `{$INLINE ON}` and called under
  `{$INLINE OFF}`; a `Min` without the directive is called under `ON` and
  expanded under `{$INLINE AUTO}` exactly as `inline` + `ON` does.
- ⚠️ *A call is expanded only where the CALLER'S unit itself `uses` every unit
  the inline body refers to.* Where one is missing the call compiles as a
  normal call - never an error - and, under `{$HINTS ON}` (the default), a
  hint names the unit: with `function CallsHelperInline: Integer; inline;` in
  UnitA2, whose body calls `Helper` of UnitB2, a program that uses UnitA2 and
  not UnitB2 gets `H2443 Inline function 'CallsHelperInline' has not been
  expanded because unit 'UnitB2' is not specified in USES list`; adding UnitB2
  to the program's own `uses` clause removes the hint and the call is expanded
  (dcc32 37.0).
  - The caller's OWN `uses` must name the unit: a caller that `uses` a UnitZ
    which `uses` UnitY still gets H2443 for UnitY.
  - A unit is needed for: a routine the body calls; a variable or a typed
    constant it reads; a STRING true constant; a local variable's type; the
    routine's own parameter or result type (no other mention needed); the
    declared types the body passes through with no name of theirs written -
    the result and parameter types of every routine it calls, the type of
    every field and property it reads or writes (*H2443 in full*); a unit
    of UnitX's IMPLEMENTATION `uses`; what an inline routine called by the
    body needs (nested expansion); the body of a property's inline getter
    when the caller reads the property.
  - Not needed (constant-folded): an enum value (`Ord(eyB)`), an ordinal true
    constant, `SizeOf(TRecY)`, a cast of a constant (`NativeInt(TY(nil))`).
  - Consequence: a `uses` entry no name of which the unit spells can still be
    required - dropping it compiles, with H2443 and different code.

  dcc64 37.0, an inline routine in UnitX per case, a caller naming only UnitX.
- ⚠️ *`H2443` in full* (`Inline function '%s' has not been expanded because
  unit '%s' is not specified in USES list`; a hint: `{$HINTS}` alone; dcc64
  and dcc32 37.0, 2026-11-29):
  - **One row per call**, naming ONE unit - the first the body needs that
    the calling unit's own `uses` (either section) does not list, in the
    order the body's text mentions them: `Result := GW + GV + GY` names
    GW's unit, `FV(GW)` FV's, `-GV + GW` GV's. A METHOD's own unit comes
    before anything of its body: a call `Obj.M` from a unit that does not
    list the class's unit names that unit, whatever the body is (`Result :=
    1` too). The units of the routine's OWN types come after the body's
    names - its parameters' in their order, then its result's, then its
    locals' in theirs (`function F(O: TY): Integer; begin Result := GV;
    end` names GV's unit, with `Result := 7` TY's; `function F(A: TRecW):
    TEnV` names TRecW's unit, `function F: TEnV; var L: TRecW` TEnV's). A
    type of ANY kind counts - an enumeration, a set, a record, a static or
    dynamic array, a pointer, an interface, a class, a class reference, a
    procedural type, a subrange, a distinct `type string` / `type Integer`
    / `type Double`, a short string - and the unit is the one that DECLARES
    the type; an alias of a builtin (`TAlias = Integer`) asks for nothing
    (17 kinds of type, each as a parameter by value, `const` and `var`, as
    a result and as a local; dcc64 and dcc32 37.0, 2026-11-30).
  - **The types a body passes through** come last, in the order of its
    text, with no name of theirs written in the body: the RESULT type and
    every PARAMETER type of a routine it calls - the inline routine's own
    unit's plain routine too, a call whose value is dropped too (`G :=
    GetY`, `Take(G)`, `GetY;`, `Take([eyA])` with a set parameter) - and
    the type of a FIELD or property it reads or writes (`R.F := R2.F`,
    `Result := FRes^.Font.Style`). `Result := Ord(GetEnV) + GW` and `Result
    := GW + Ord(GetEnV)` both name GW's unit; `TakeEnV(G); TakeRecW(R)`
    names TEnV's unit and the reverse order TRecW's; a local's type comes
    before a called routine's parameter type. NOT a need: the unit of the
    record or class a field BELONGS to (`V.A`, `P^.A`, `Obj.V` with V, P
    and Obj variables of the inline routine's own unit - a field is an
    offset), a record-typed field a member is selected from at once
    (`V.FRec.A`), a variable of another unit's type that is copied,
    compared, indexed or passed to `Ord` / `Length` (`G2 := G`, `G = G2`,
    `GDyn[0]`). A value COMPUTED in such a type, or a literal stored into
    it, does need the unit - `GSet := []`, `GSet := GSet + G2`, `GCls :=
    nil`, `GDyn := nil`, `GInt := 1` (a distinct integer), `GSub := I` (a
    subrange), `GStr + S`, `Succ(GEn)`, and the copy of an enumeration
    variable (`G2En := GEn`) - while `GPtr := nil`, `GIntf := nil`, `GSub
    := 1` and `GStr := 'a'` do not. A routine reached through a value needs
    the unit of the value's class wherever the routine is declared
    (`Obj.Free`, `ClassRef.Create`).
  - **The name** is the routine's as its implementation heading writes it:
    `F`, `TType.M`, a helper's `THelper.M`, a property's ACCESSOR
    (`THolder.GetVal` for a read of `Val`, `THolder.SetVal` for a write), an
    operator's internal name (`TRec.&op_Addition`, `TRec.&op_Implicit`). The
    unit is named as its heading declares it (`System.SysUtils`).
    The internal names (an inline `class operator` of each kind, one use
    each; dcc64 and dcc32 37.0, 2026-11-30): Add `&op_Addition`, Subtract
    `&op_Subtraction`, Multiply `&op_Multiply`, Divide `&op_Division`,
    IntDivide `&op_IntDivide`, Modulus `&op_Modulus`, LeftShift
    `&op_LeftShift`, RightShift `&op_RightShift`, BitwiseAnd
    `&op_BitwiseAnd`, BitwiseOr `&op_BitwiseOr`, BitwiseXor
    `&op_BitwiseXOR`, Negative `&op_UnaryNegation`, Positive
    `&op_UnaryPlus`, LogicalNot `&op_LogicalNot`, Equal `&op_Equality`,
    NotEqual `&op_Inequality`, LessThan `&op_LessThan`, LessThanOrEqual
    `&op_LessThanOrEqual`, GreaterThan `&op_GreaterThan`,
    GreaterThanOrEqual `&op_GreaterThanOrEqual`, In `&op_In`, Implicit
    `&op_Implicit`, Explicit `&op_Explicit`, Inc `&op_Increment`, Dec
    `&op_Decrement`, Trunc `&op_Trunc`, Round `&op_Round`, LogicalAnd
    `&op_LogicalAnd`, LogicalOr `&op_LogicalOr`, LogicalXor
    `&op_ExclusiveOr` (the last three as the hint-directive warnings
    print them, 2.5.3). An operator
    is a call like any other: one row for each operator the expression
    applies (`R + R + R2` two rows; `R + 1` with `Add(TRec, TRec)` alone
    two - the `Implicit` that converts the 1 and the `Add`), at the
    statement's line.
  - **Needed**, beside the list above: a resource string, a type named
    under `is` / `as` / `TypeInfo` / `Default`, a type before a member that
    is code or data (`TY.F`). **Not needed** beside it: a real or set
    constant, a type inside `High` / `Low`, `Length` of a string constant.
    A unit named only as the unit of an ALIAS (`Winapi.Windows.TRect` for
    `System.Types.TRect`) is not the type's.
  - **A nested inline call** is judged where the outer body was compiled.
    Expanded there - its unit in the INTERFACE uses of the outer routine's
    unit (or the unit's own routine, implemented earlier) and its own needs
    met there - it leaves the outer body with ITS body's needs (an outer
    routine calling an inline `MInlSelf`, whose body calls `MPlain`, needs
    MPlain's unit; one whose body is `Result := 5` needs nothing, so a
    caller of `Min(A, B)` wrapped in an inline routine needs no
    `System.Math` when the wrapper's unit lists it in its interface). Not
    expanded there - H2445, or H2443 inside that unit - the call stays and
    the outer routine needs the nested one's unit.
  - **Said for every inline routine** the compiler could expand at all: a
    recursive one, one with `try`, loops, a `var` parameter, managed
    parameters and results, a local buffer. Not for a GENERIC one (a method of
    a generic type, a generic method) and not for a member of a generic type's
    instance named in a body (`FItems.Count` of a `TList<T>` field asks for no
    `System.Generics.Collections`). `inline` is refused outright for the
    routines of the list above (`E2425`, `E2442`, `E2439`), an `asm` body
    (`E2426`), a body calling its nested routine (`E2501`) or naming an
    implementation-only symbol from an interface routine (`E2441`).
  - **`{$INLINE}` and the project's switch.** `--inline:off` (MSBuild's
    `DCC_Inlining=off`) silences both hints everywhere, and no source
    directive brings them back. `{$INLINE OFF}` silences them where it is
    in effect at the token the hints state is read at (below), not at the
    call: `{$INLINE OFF} X := F; {$INLINE ON}` reports, `{$INLINE OFF}
    end;` does not; `AUTO` is `ON`. A routine whose IMPLEMENTATION was read
    under `{$INLINE OFF}` is no inline routine for its callers (no hint, a
    plain call); one only DECLARED under it still is.
  - **Where.** A message of the pass that runs when a routine is complete,
    like the flow analysis's (5.8.7): the row stands on the first line of
    the statement the call is in (the `if` / `for` / `while` / `case` /
    `repeat` line for a call in its heading or its `until`, the argument's
    line for `Exit(F)`, the value's line for an inline `var X := F`), the
    setting is read at the token after the final `end` of the OUTERMOST
    routine, nothing is said after the unit's first error, and a call in
    the branch a constant `if` drops is not reported (one in a `while
    False` body is, and one after `Exit`).
  - **The line of an assignment and of a call statement** is not always
    its first (dcc64 and dcc32 37.0, 2026-11-30; 130 statements). It IS
    the statement's first line when something stands before the statement
    in its list, and when the statement is the one a `then`, `else`, `do`
    of `for` / `while`, a case arm or an `on` takes (a begin block of ONE
    statement there is that statement). Two places differ:
    - The FIRST statement of a list that has no line yet - a list of two
      statements or more (a routine's body, the main block, a begin block
      wherever it stands, the lists of `repeat`, `finally`, `except` and a
      case's `else`), the block of a `try` and an initialization section,
      of one statement too: an assignment stands at the first line of its
      RIGHT side (`I := <newline> F;` at F's line, `I <newline> :=
      <newline> F` too, `I := 1 + <newline> F` at its own), `Inc(I,
      <newline> F)` / `Dec` at their second argument's line; a call
      statement, `Writeln` and `if` at their own. The one statement of a
      routine's body, of a `finally` / `except` list, of a `repeat` and of
      a finalization section has its own line.
    - The statement a `with` takes - directly, or as the one statement of
      its begin block - stands at the line of the `with` (the outermost,
      for `with A do with B do`): `with H do <newline> L := M;`, `with H do
      <newline> P;`, `with H do <newline> Inc(L, M);`, and for a call of no
      member of H too. `Write` / `Writeln`, `Exit(F)` and a structured
      statement there keep their own line. When the `with` is itself the
      first statement of a list with no line yet, the statement stands at
      its own first line (`begin with H do <newline> L := <newline> M;
      Writeln(L) end`: the `L :=` line). The first statement of a begin
      block of two or more under a `with` follows the first rule.
- ⚠️ *`H2445` in full* (`... because its unit '%s' is specified in USES
  statement of IMPLEMENTATION section and current function is inline
  function or being inline function`; dcc64 and dcc32 37.0, 2026-11-29): a
  call, in the body of a routine that is itself `inline` - by its
  declaration or by its implementation heading alone, a method too - of an
  inline routine (a property's inline accessor included) whose unit the
  calling unit lists in its IMPLEMENTATION uses only. One row per call, at
  the line of the calling routine's final `end` - but a call under a
  short-circuit `and` / `or` stands at its STATEMENT's line, the line H2443
  would have (`Result := BF and BG`, `Result := (BI > 0) and (BI < 5)`,
  `Foo(BF and BG)`, `Exit(BF and BG)`, `while BF and BG do`, `until BF or
  BG` at the `repeat`, `not (BF and BG)`; in `Ord(BF and BG) + BI` BF and BG
  at the statement and BI at the end). An `if` with no `else` whose
  condition IS an `and` is the exception: its two operands are conditions
  of their own and their calls stand at the end again (`if BF and BG then`:
  both at the end; `if (BF and BG) and BH then`: BF and BG at the `if`, BH
  at the end; `if BF and (BG or BH) then`: BF at the end). With an `else`,
  under an `or` and under any other operator over the `and` (`not (..)`,
  `(..) = True`, an argument) the `if` line stands. A bitwise `and`, `xor`
  and `not` alone change nothing, nor does `and` / `or` under `{$B+}` -
  read at the token after the operator's operands (`Result := BF and
  BG{$B+};` at the end). It comes before H2443: the callee's own needs are
  not looked at (dcc64 and dcc32 37.0, 2026-11-30 for the lines). A non-inline caller in the same unit expands the
  call and is silent; with the unit in the interface uses there is no
  H2445. Under the settings H2443 is under.
- ⚠️ *Units that use each other.* Whether the inline body was there when
  the call was read depends on the order the two units were compiled in:
  when the inline routine's unit uses the calling unit back (through any
  chain, implementation uses included), the compiler expands the call and
  is silent in one order and gives H2443 or H2445 in the other. H2456 and
  H2457 (Appendix C, C.4.21, C.4.22), whose texts name this case, were not
  seen (dcc64 and dcc32 37.0, 2026-11-29).

---

## 6.5 Calling conventions

### 6.5.1 Convention directives

| | |
|---|---|
| **Introduced** | Delphi 1+ (`register` default); `winapi` later alias |
| **Deprecated** | - |
| **Status** | ✅ Current |

Directives controlling argument passing/cleanup ABI.

**Grammar**

```ebnf
CallConv      = "register" | "stdcall" | "cdecl" | "pascal" | "safecall" | "winapi" ;
CallDirective = CallConv | "far" | "near" | "varargs" | "overload"
              | "export" | "assembler" ;
              (* what may stand where no ";" separates: before a heading's ";",
                 in a procedural type (6.6.1), before an anonymous method's body
                 (17.2.1, without "overload") *)
```

**Semantics & parsing notes**

- All are **directives** (B.4.2). `register` is the Delphi default; `winapi`
  maps to the platform's native API convention (`stdcall` on Win32, etc.).
  `fastcall` is not one: `procedure P fastcall;` is `E2070 Unknown directive:
  'fastcall'`, as after the `;` (6.1.1; dcc64 37.0).
- ⚠️ *Where no `;` separates, only a `CallDirective` may stand* (dcc64 37.0,
  2026-09-27): before a routine heading's `;` (`function F(...): Bool
  stdcall;`, `procedure M overload;`), in a procedural type (6.6.1) and before
  an anonymous method's body (17.2.1). The conventions, the legacy `far` and
  `near`, `varargs`, `export`, `assembler`, and `overload` but in an anonymous
  method (there dcc crashes: `F2084 Internal Error: E17608`). A hint there is
  `E1030 Invalid compiler directive` (`procedure P deprecated;`, `function F:
  Integer inline;` alike, and `noreturn`, `unsafe`, `platform`, `experimental`
  and `local`), `library` `E2029 ';' expected but 'LIBRARY' found`, any other
  directive `E2070 Unknown directive` (`procedure M virtual;`, `procedure P
  forward;`, `static`, `final`, `external`, `abstract`, `delayed`, `message`)
  (dcc64 37.0, 2026-12-02, 2026-12-20). Several may run together - `function
  printf(Fmt: PAnsiChar): Integer cdecl varargs; external 'msvcrt.dll';` - and
  the heading's `;` must follow the run (`procedure P stdcall` + `begin` is
  E2029). After that `;` the full directive list applies as usual.
- ⚠️ *`forward` and an `external` clause CLOSE the signature* - the umbrella
  production takes any run of directives, and dcc refuses some after these two
  (dcc64 37.0, 2026-12-20, 2026-12-21, each heading compiled alone):
  - *Inside the `external` clause,* before its `;`, nothing but its own
    clauses (6.7.1) may follow: `procedure E; external 'a.dll' stdcall;` is
    `E2070 Unknown directive: 'stdcall'`, a hint there too (`'deprecated'`) -
    `inline` alone compiles (`external 'a.dll' inline;`).
  - *After `forward;` or `external ...;`* the heading is a declaration made,
    and what would change its signature is `E2037 Declaration of 'E' differs
    from previous declaration`: a calling convention other than the one it has
    (`forward; stdcall;`, `forward; cdecl;`, `external 'a.dll'; stdcall;`;
    `forward; register;` and `stdcall; forward; stdcall;` compile), `varargs`
    after an `external` clause (`external 'a.dll'; cdecl; varargs;`, while
    `cdecl; external 'a.dll'; varargs;` compiles), and `noreturn` after an
    `external` clause (after `forward;` it compiles, 6.8). After `forward;`
    stand `deprecated`, `platform`, `inline`, `overload`, `local`,
    `assembler`, `export`, `near` and `varargs`; after an `external` clause
    `deprecated`, `overload` and `inline` (the others not probed).
  - *The two together:* `forward; external 'a.dll';` compiles - the clause
    completes the forward (6.7.1) - while `external 'a.dll'; forward;` is
    `E2004 Identifier redeclared: 'E'` with `E2065`, and `forward; forward;`
    E2004.
  - *`local`* is a directive of the list, accepted after the heading's `;`
    (`procedure E; local;`); `experimental` stands there as a hint (2.5.2),
    `unsafe` is `E1030 Invalid compiler directive: 'UNSAFE'`, and `library` is
    no directive of a routine: `procedure D; library;` is `E2029 Declaration
    expected but 'LIBRARY' found` (B.12).
- Several conventions may be written - `procedure cdecl register begin ...
  end`, `procedure of object stdcall; cdecl` - and the LAST one is the
  routine's or the type's: assignment compatibility follows it (`E2009
  Incompatible types: 'Calling conventions differ'`, `E2010` for a literal).
  The same shapes: `function(...): HResult stdcall begin` in an anonymous
  method, `...; cdecl varargs;` after one `;`.
- ⚠️ *The semicolon after the LAST directive in a run is OPTIONAL:*
  `procedure A; stdcall` followed directly by the next declaration compiles, as
  do `procedure P; platform deprecated` + `procedure`/`begin`, and
  `function F; external shell32 name 'X'` + newline + the next `function`.
  Any following declaration keyword (or body `begin`) is a
  valid terminator for a directive run and for the `external` clause -
  `resourcestring` included: `function GetTick: Cardinal; external
  'kernel32.dll' name 'GetTickCount'` + newline + `resourcestring` compiles in
  both sections (dcc64 37.0, 2026-10-10). A `[` is not one: dcc reads a
  following `[..]` as an index of the clause's last expression.
- `safecall` additionally wraps the routine in HRESULT/exception marshalling (COM).
- On Win64 the conventions share one ABI, and the directive is still part of
  the routine's signature and of a procedural type: a `stdcall` routine does
  not go to a `register` procedural type there either (`E2009 ... 'Calling
  conventions differ'`, 6.6.1).

---

## 6.6 Procedural types

### 6.6.1 Procedure/function pointer types

| | |
|---|---|
| **Introduced** | Pascal/D1; `of object` D1; `reference to` Delphi 2009 |
| **Deprecated** | - |
| **Status** | ✅ Current |

Types whose values are routines: plain pointers, method pointers (`of object`),
and closures (`reference to`, ch.17).

**Grammar**

```ebnf
ProceduralType = ProcSignature [ "of" "object" { CallDirective } ]
               | "reference" "to" ProcSignature ;
                 (* never both: "reference to procedure of object" is E2029 *)
ProcSignature  = ( "procedure" | "function" )
                 [ "(" [ FormalParams ] ")" ] [ ":" ResultType ]
                 { CallDirective } ;
DeclaredProcType = ProceduralType [ ";" DirStart { CallDirective } ] ;
DirStart       = CallConv | "far" | "near" ;
                 (* DeclaredProcType: where the procedural type closes a
                    declaration's type - a type declaration, a variable of
                    any section, a field, a typed or inline constant, an
                    inline var - directly or as an array's element; never
                    after "reference to". "reference to" only in a type
                    declaration. *)
```

**Example**

```pascal
type
  TNotify   = procedure(Sender: TObject) of object;   // method pointer
  TComparer = reference to function(A, B: Integer): Integer;  // closure
  TThunk    = procedure;                                // plain pointer
```

**Semantics & parsing notes**

- ⚠️ Three distinct runtime shapes: a **plain** pointer (code address), a **method
  pointer** (`of object` = code + `Self`, 8/16 bytes), and a **reference** (an
  interface-backed closure that can capture locals). The kind is part of the
  type: assignment compatibility differs across them.
- *Parentheses after a value that is not procedural call nothing:* after a
  variable, a parameter, a field or a constant of such a type - `N(1)`, `N()`,
  `S(1)`, `K(1)`, `V(1)` for a Variant, a record, a set or a pointer -, as a
  statement or a value, they are `E2066 Missing operator or semicolon`. A
  routine's name where a value is due is called, with or without them (the
  note on the name alone, below). dcc32 37.0, 2026-12-11.
- ⚠️ *Compatibility is by signature and kind, not by name.* A routine, a
  method or a procedural value goes to a procedural type whose signature
  matches its own: the same number of parameters, each of the same mode and
  type, the same procedure / function kind and result type, the same
  calling convention - the convention counts on Win64 too, where the
  conventions share one ABI (`E2009 Incompatible types: 'Calling
  conventions differ'` for a `stdcall` routine and a register type, `'Parameter
  lists differ'` for `const A: Integer` against `A: Integer`). Two plain
  types of one signature are compatible whatever their names - a distinct
  copy `TP1d = type TP1` included - and so are two `of object` ones; a plain
  value never goes to `of object` or back (`E2009 'regular procedure and
  method pointer'`); a plain or method value goes to a `reference to` type of
  its signature, never the reverse (17.1.1). A `var` parameter wants the
  identical type (E2033). The ranking among them for an overloaded call is
  6.3.6 (*Procedural values*). dcc64 37.0, 2026-11-06.
  - *Which row a mismatch gives* - the checks run in one order and the first
    that fails is the row, at the assignment's or the argument's line (a typed
    constant's value alike: `const C: procedure = Pr` for a `Pr(X: Integer)`
    is E2009 'Parameter lists differ', dcc64 37.0, 2026-12-16):
    1. the CONVENTION: `E2009 'Calling conventions differ'`;
    2. the RESULT: a function for a procedure type, a procedure for a function
       type, or two results not identical are `E2010` naming the two results,
       with `'procedure, untyped pointer or untyped parameter'` for a
       procedure's none (`FP := P0` is `E2010 Incompatible types: 'Integer'
       and 'procedure, untyped pointer or untyped parameter'`, `PP := F0` the
       reverse, `FS := FI` `'string' and 'Integer'`);
    3. the KIND: `E2009 'method pointer and regular procedure'` for a plain
       value to `of object`, `'regular procedure and method pointer'` the
       other way;
    4. the parameters, pair by pair in their order, and in a pair the MODE
       before the type: another mode is `E2009 'Parameter lists differ'`,
       another type `E2010` naming the target's parameter type and the value's
       (`'Integer' and 'string'`);
    5. the COUNT, when every pair the two lists share has matched: `E2009
       'Parameter lists differ'`.

    So `P := O.MF` for a `stdcall` function method and a plain register
    procedure type is 'Calling conventions differ', and with the conventions
    alike the E2010 of the two results; `P := O.M2` for a method of two
    parameters 'regular procedure and method pointer'; `PSv := PS2` for
    `procedure(A: Integer)` and `PS2(A, B: string)` is `E2010 'Integer' and
    'string'`, not the count's row, while `P := Q1` for `Q1(A: Integer; B:
    string)` is 'Parameter lists differ'; for a target `procedure(A, B:
    Integer)`, `Q2(var A: Integer; B: string)` is 'Parameter lists differ' and
    `Q3(A: string; var B: Integer)` the E2010; `P := Q5` for `Q5(const A:
    string)` and `P := Q7` for `Q7(var A: string)` are 'Parameter lists
    differ'. A procedural variable as the value, an argument for a procedural
    parameter and an `of object` pair alike (`P := Ps`, `TakeP(Ps)`, `M :=
    O.MS`). dcc64 / dcc32 37.0, 2026-12-20; dcc64 37.0, 2026-12-21.

    *An OVERLOADED name* is the routine of the target's signature (6.3.3).
    Where no routine of its set has it, the row is the one the FIRST
    declared routine of the nearest level gives, judged as a lone routine's
    by the order above: with `A1(I: Integer)` declared before `A1(const S:
    string)`, `PS := A1` for a `procedure(S: string)` is `E2010 'string' and
    'Integer'`, and the two declared the other way round (`A2`) `E2009
    'Parameter lists differ'` - the first one's `const`; `A3(B: Boolean; C:
    Char)` first gives `'string' and 'Boolean'` (the pair before the
    count), and for a `procedure` with no parameters 'Parameter lists
    differ'; a function first (`function A4(I: Integer): string` before
    `procedure A4(B: Boolean)`) gives the results' row - `PS := A4` is
    `E2010 'procedure, untyped pointer or untyped parameter' and 'string'`,
    `FI := A4` for a `function(I: Integer): Integer` `'Integer' and
    'string'` -, a `stdcall` one first 'Calling conventions differ'. An
    argument for a procedural parameter and an inline variable's value
    alike (`Take(A1)`, `var X: TPS := A1`). ⚠️ A METHOD's set is here the
    one 6.3.3 gives a procedural target - its class's own where that level
    declares one statically bound method of the name, the call's joined
    set otherwise; the row is the nearest level's first declared one's
    either way. With `M(I: Integer)`, `M(const S: string)` and `M(B:
    Boolean; C: Char)` overloaded in TC and `M(D: Double); overload;` in
    TD = class(TC), `MB := D.M` for a `procedure(B: Boolean; C: Char) of
    object` is `E2010 'Boolean' and 'Double'` - TC's fitting method is not
    taken - while `MD := D.M` compiles and `MS := C.M` for a `procedure(S:
    string) of object` is `'string' and 'Integer'`. A set of the other kind
    gives the kind's row (`MS := A1` is `E2009 'method pointer and regular
    procedure'`, `PS := C.M` the reverse), and a `reference to` target
    `E2010 '<target>' and 'Procedure'` (`'Procedure of object'` for a
    method's set). dcc64 37.0, 2026-12-21.

    An INSTANCE
    method named through its TYPE is a plain routine without its `Self`:
    to an `of object` or a `reference to` target of its own parameter
    list it is `E2010 '<target>' and 'Procedure'` (`PM := TC.M` is
    `'Procedure of object' and 'Procedure'` for an in-place target, `FM :=
    TC.F` `'TFM' and 'Procedure'`, `Rf := TC.M` `'TRef' and 'Procedure'`),
    to one of another list the E2009 above; a CLASS or a static method so
    named compiles. ⚠️ A CONSTRUCTOR named through its class with no
    arguments, facing a `reference to` target, is the routine too, and no
    `reference to` type takes it, whatever its parameters and the target's
    signature: `P := TA.Create` for `P: TProc` (`TFunc<TObject>` alike) is
    `E2010 '<target>' and '<constructor>'`, the constructor named
    `'Procedure'` when the compiled unit declares it and by its qualified
    name otherwise, `System.` left out: `'System.Classes.TStringList.Create'`,
    `'System.Classes.TComponent.Create'`, and `'TObject.Create'` for a class
    that declares none (`TList.Create`, a `TInterfacedObject` descendant
    listing `TProc` itself). With parentheses it is the call (`P :=
    TMy.Create()` for such a descendant compiles). dcc64 37.0, 2026-12-18,
    in a program and in a unit. An in-place procedural type is named `'Procedure'`
    (procedure or function alike) or `'Procedure of object'` in these rows
    (`P := [1]` over `P: procedure` is `E2010 Incompatible types:
    'Procedure' and 'Set'`, `P := 3` `'Procedure' and 'Integer'`). dcc64
    37.0, 2026-12-16. A `reference to` side follows 17.1.1.
  - *`@` of a routine or of a procedural variable* is the untyped
    `Pointer` of `@X` (10.1.5), not the routine: under `{$T-}` it goes to
    a Pointer, a class, a class reference and a PLAIN procedural type, and
    to an `of object` or `reference to` type, a scalar, a string, a record
    or a Variant it is `E2010 '<target>' and 'Pointer'` (`PM := @P0`, `Rf
    := @P0`, `I := @P0`); under `{$T+}` the object and the plain
    procedural type join them (`P := @P0` is `E2010 'Procedure' and
    'Pointer'`) and a Pointer and a class reference still take it. `Addr(P0)`
    is untyped under both. dcc64 37.0, 2026-12-16.
  - *A target that is not procedural* calls the value, and judges its result
    (the note below).
- ⚠️ *A routine's name with no argument list, and a value of a procedural
  type, is CALLED with no arguments wherever a value is READ* (this note owns
  the rule) - the classic Pascal rule, and the one that decides what `.Member`
  after it means. With `ValueFunc: TFunc<IValue>` (that is, `reference to
  function: IValue`), `ValueFunc.GetValue` means `ValueFunc().GetValue`, so
  `GetValue` is IValue's member and not the closure's. `@ValueFunc` is how the
  value itself is named instead.
  - *Where it is called* - every position that reads a value: a call statement
    (`G;`, `Obj.M;`, `TFoo.L;`, a procedural variable's `V;`), a member
    qualifier, a `with` target, an inline initializer, an operand of an
    operator (`C.F + H`, `-G`, `not FB`, `G in [1, 2]`, `H = 0` - two function
    names compare their results, and `G = G2` of two variables calls both),
    the value of an assignment to anything that is not procedural (`I := H`,
    `Result := TFoo.Create`), an argument for a parameter that is not
    procedural (`TakeI(H)` with `TakeI(A: Integer)`), an intrinsic's argument
    (`Ord(G)`, `Abs(G)`, `Length(FS)`, `Inc(I, G)`, `SetLength(D, G)`,
    `Copy(FS, G, RI)`, `Str(G, S)`), an element of a `[...]`, what an index or
    a `^` applies to (`FS[1]`, `FA[0]`, `FP^.X`) and the operand of a cast to
    a type that is not procedural - `Integer(G)`, `Pointer(G)` and
    `NativeInt(G)` cast the RESULT (dcc64 37.0, 2026-11-14, 2026-12-20;
    counted calls 2026-12-21). The value a statement reads is one too: the
    condition of an `if`, a `while`, a `repeat` and an if-expression, the
    selector of a `case`, both bounds of a `for`, an index (and a
    parenthesized operand, a set element, the left side of `in`). With
    `function Ex: Boolean; overload; virtual;` and `function Ex(P: Integer):
    Boolean; overload; virtual;` in TBase and only `function Ex(P: Integer):
    Boolean; override;` in TDer, `if D.Ex then`, `while D.Ex do`, `repeat
    until D.Ex` and `I := if D.Ex then 1 else 2` each run TBase's
    parameterless `Ex` for a `D: TDer`; the same with an Integer pair `Num`
    for `case D.Num of`, `for I := D.Num to D.Num`, `A[D.Num]`, `(D.Num)`,
    `[D.Num]` and `D.Num in S` (a VCL dialog's `if Dlg.Execute then`, where
    the class overrides `Execute(ParentWnd: HWND)` alone, is the shape). A
    traced run, dcc64 37.0, 2026-11-30.
  - *Where it is NOT called* - the whole list (dcc64 37.0, 2026-12-21, a
    counted run per position):
    - a PROCEDURAL target takes the routine or the value itself, by its
      signature (the note above): an assignment to a procedural or `reference
      to` type (`P := G`, `N2 := A.OnClick`, `R := A.OnClick`), an argument
      for a procedural parameter (`TakeP(G)`), a typed constant's value, a
      cast to a procedural type (`TFI(G)`); an overloaded name selects by the
      target (6.3.3);
    - under `@` and `Addr` (4.8) and in `Assigned` - of a variable;
      `Assigned(GI)` of a routine's name is `E2036 Variable required`;
    - as an argument for an UNTYPED parameter: a procedural variable is passed
      itself; a routine's name passes the routine in the address family of
      4.14 - an untyped `const`, as under `@` (6.2.7; the source of `Move` and
      the buffer of `BlockWrite` alike, 4.14) - and for an untyped `var` it is
      the call, whose value is E2197;
    - in `NameOf`;
    - an intrinsic that reads only its operand's TYPE evaluates nothing, and
      the type it reads is the call's RESULT's: `SizeOf(G)` for a `G:
      function: Integer` is 4, not a pointer's size, and `High(G)` is
      `High(Integer)`.
  - *A value that needs arguments* is, where it would be called, a call
    missing them: `E2035 Not enough actual parameters`, at the name. So for a
    function requiring some (`N := Tw`, `S := Tw`, a Variant or a Pointer
    target, `Tw + 1`, `Tw > 0`; `F := Tw` for a matching procedural `F` takes
    its address) and for a variable, a field, a parameter or a property of a
    procedural type whose first parameter has no default (`N: TNotifyEvent`,
    `P: procedure(X: Integer)`, `OnQuery: function(Sender: TObject): Boolean
    of object`): the statement `N;` / `A.OnClick;`, every operand (`N is
    TObject`, `P = nil`, `A.OnClick = nil`, `A.OnQuery = True`, `not
    A.OnQuery`), the value of an assignment to anything that is not procedural
    (`B := A.OnQuery`, `I := P`, `Ptr := N` for a Pointer, `V := N` for a
    Variant) and an argument of `Writeln`. A constructor named through its
    type gives a value as a function does: `R := TR.Create` and `C :=
    TC.Create` for `Create(A: Integer)` are E2035, as `TR.Create;` is. dcc32
    37.0, 2026-12-11; dcc64 37.0, 2026-12-16.
    - *The value of an inline declaration is such a position*, typed or not,
      variable or constant: `var A := Tw`, `var B: Integer := Tw`, `const K =
      Tw`, `const K: Integer = Tw`, `var V: Variant := Tw`, `var P: Pointer
      := Tw`, `var M := O.M` and `var C := TC.CM` for methods requiring an
      argument are all E2035 (an untyped declaration infers no procedural
      type from a FUNCTION that needs arguments; ⚠️ a PROCEDURE named is
      taken, and the declaration is of its procedural type - `var H := Pr`
      for a `Pr(X: Integer)`, after which `H(1)` calls it, `const K = Pr`,
      `var M := O.MI` for a procedure method and `var N := P0` compile, an
      overloaded procedure set being the call all the same: `var C :=
      OvProc` is E2250), and so are `var F :=
      TN.Create`, `var F: TN := TN.Create` and `var D := C.Create` through a
      class reference - `E2250` where the constructor's set says `overload`
      and has nothing parameterless (6.3.3: `Create(AOwner; X); reintroduce;
      overload` over `Create(AOwner); override` over a plain virtual
      `Create(AOwner)` never reaches TObject's). A procedural type takes the
      routine: `var V: TFn := Tw`, `const K: TFn = Tw`, `var V: TMeth :=
      O.M`, `var V: TRef := Tw` compile. dcc64 37.0, 2026-12-21.
    - *So is an argument whose parameter takes a value*, by value or `const`:
      `Take(TN.Create)`, `TakeI(Tw)`, `O.Meth(TN.Create)`, `TakeI(O.M)`,
      `TakeI((Tw))`, a later argument (`TakeD(1, TN.Create)`), an argument
      of a nested call (`TakeI(Fi(Tw))`), an element of an open array
      constructor (`TakeA([Tw])`), an index of an array property
      (`O.Items[Tw]`), and a `Pointer`, `Variant`, `TObject` or `TMethod`
      parameter alike are E2035 (E2250 for an overloaded constructor set);
      the callee being overloaded changes nothing (`Ov(Tw)` over `Ov(I:
      Integer)` / `Ov(S: string)`: E2035; a method's set through its
      ancestors alike). NOT a value position: a
      procedural parameter (`TakeFn(Tw)`, an alias of the type, `of object`
      with `O.M`, `reference to` with either), an untyped `const` parameter
      (`TakeU(Tw)` compiles) and a `var` one (`E2197`). dcc64 37.0,
      2026-12-21.
      - *An overloaded callee with a procedural overload* takes the routine
        by it: `Mix(Tw)` over Mix(Integer) / Mix(TFn) and `O.Go(O.MF)` over
        Go(Integer) / Go(TFnM) compile, a `reference to` overload alike.
        The rule, by the parameters the set's routines have at the
        argument's place, whatever their parameter counts:
        - every one takes a value there - `var` counts - and the name is
          the call: E2035 (`Ov(Tw)`, `M5(Tw)` over M5(Integer) /
          M5(Pointer), `M3(Tw)` over M3(var I: Integer) / M3(S: string),
          `M6(Tw)` over M6(Integer) / M6(S: string; F: TPS));
        - one of them is procedural or untyped there, and the name stays
          the routine; a routine of the set takes it when its parameter
          count fits the call and that parameter is of the name's signature
          or an untyped `const` (`M4(Tw)` over M4(Integer) / M4(const A),
          `M8(Tw)` over M8(F: TPS) / M8(F: TFn; S: string = '') compile),
          and where none does the row is the set's `E2250`: `M1(Tw)` and
          `M1(Pr)` over M1(Integer) / M1(F: TPS) for a `TPS = procedure(S:
          string)`, `M1(O.MI)` (a method for a plain type), `M2(Tw)` over
          M2(F: TFn; I: Integer) / M2(I: Integer) - the fitting signature
          is in a routine of two parameters -, `M6(1, Tw)`, `TQ.Queue(nil,
          O.MI)` over two procedural overloads of other signatures and
          `MixU(Tw)` over MixU(Integer) / MixU(const A; B: Integer).
        dcc64 37.0, 2026-12-21.
      - *The other argument shapes:* every element of a `[...]` - for an
        open array, a dynamic array, `array of const` and a set (`TakeA([1,
        Tw])`, `TakeD([Tw])`, `TakeC([Tw])`: E2035; an `array of TFn`
        PARAMETER takes the routine); an index of an array, a string and an
        array property, the default one too (`A[Tw]`, `S[Tw]`,
        `O.Items[Tw]`, `O[Tw]`, `O.ByTwo[Tw, 'a']`: E2035; an index
        parameter of a procedural type takes the routine).
      - *A `[...]` that is no argument reads every element as a value,
        whatever takes the constructor:* `S := [Tw]`, `S := [1..Tw]`, `S :=
        S + [Tw]`, `D := [Tw]`, `D := [1, Tw]` and `D := D + [Tw]` for a
        `TArray<Integer>`, `I in [Tw]`, `for I in [Tw]`, `var X := [Tw]`,
        `var Y: TArray<Integer> := [Tw]` are E2035 - and so is `FA := [Tw]`
        for a `TArray<TFn>`, which `TakeFA([Tw])` passes. ⚠️ A FUNCTION's
        name is so read; a PROCEDURE named there is taken, as in an untyped
        inline declaration: `PA := [Pr]` for a `TArray<procedure(X:
        Integer)>`, `PP := [P0]` for a `TArray<TProc>`, `MA := [O.MI]`,
        `PA := PA + [Pr]`, `var Y := [Pr]` and `for var P in [Pr]` compile
        (and `FA := [@Tw]` passes the function). dcc64 37.0, 2026-12-21.
      - *A type parameter infers no procedural type from a routine that needs
        arguments:* `G.Put(Tw)` for `Put<T>(const V: T)` is E2035, as
        `G.Put<Integer>(Tw)`, `G.Put(O.MF)` and `G.Put(O.MI)` for a
        procedure method are; `G.Put(O.F0)` calls the parameterless one and
        `G.Put<TFn>(Tw)` passes the routine. A
        CLASS's type parameter is its argument: `B.Add(Tw)` and `B[Tw]` for
        a `TBox<TFn>` take the routine, for a `TBox<Integer>` they are
        E2035.
      - *A procedure CALLED as such an argument* gives no value: `TakeI(Pr(1))`
        and `TakeI(P0)` are `E2010 'Integer' and 'procedure, untyped pointer
        or untyped parameter'`; into an overloaded callee no routine takes
        it - `Ov(Pr(1))`, `M1(Pr(1))`, and a parameterless procedure named,
        `M1(P0)`, `M5(P0)`, are E2250 - but an untyped parameter: `M4(P0)`
        compiles, and `M4(Pr(1))` is `E2036 Variable required`.
    - *So is every argument of an intrinsic, a `var` one too:* `Str(Tw,
      S)`, `Str(I, Tw)`, `Val(Tw, I, C)`, `Val(S, Tw, C)`, `Length(Tw)`,
      `SetLength(D, Tw)`, `SetLength(Tw, 1)`, `Copy(S, Tw, 1)`, `Delete(S,
      Tw, 1)`, `Insert(Tw, S, 1)`, `Concat(Tw, S)`, `Include(S, Tw)`,
      `Exclude(S, Tw)`, `Ord` / `Chr` / `Odd` / `Sqr` / `Succ` / `Pred` /
      `Round` / `Trunc` / `Hi` / `Lo` / `Swap` / `Abs(Tw)`, `Inc(Tw)`,
      `Inc(I, Tw)`, `Dec(I, Tw)`, `Halt(Tw)`, `RunError(Tw)`, `Assert(TwB)`,
      `Ptr(Tw)`, `GetMem(P, Tw)`, `FreeMem(TwP)`, `New(TwP)`,
      `Dispose(TwP)`, `SetString(S, TwP, 1)`, the `Atomic*` operands,
      `Write` / `Writeln` / `Read` / `Readln(Tw)`, `Exit(Tw)` in a function,
      and the ones that read a type alone - `SizeOf(Tw)`, `High(Tw)`,
      `Low(Tw)`, `TypeInfo(Tw)`, `Default(Tw)` - are E2035. The exceptions
      are the ones of the list above: `Addr(Tw)` and `NameOf(Tw)` compile,
      `Assigned(Tw)` is E2036, the untyped source of `Move(Tw, I, 1)` takes
      the routine, and an untyped `var` is `E2197` (`Move(I, Tw, 1)`,
      `Initialize(Tw)`, `Finalize(Tw)`). dcc64 37.0, 2026-12-21. (⚠️ After
      the E2035 of `Include(Tw, 1)` dcc64 37.0 reports no further error of
      the routine.)
    - *And a condition, a selector and a unary operator's operand:* `if TwB
      then`, `while TwB do`, `repeat until TwB`, `if TwB then 1 else 2` as
      an expression, `case Tw of` and `-Tw` are E2035. dcc64 37.0,
      2026-12-21.
    - *A procedure that needs arguments is the same call:* `I := Pr`,
      `TakeI(Pr)`, `Pr + 1`, `with Pr do`, `for I := Pr to 3` for a `Pr(X:
      Integer)` are E2035, not the E2010 of a procedure's missing value; so
      are `Exit(Pr)`, `if Pr then`, `while Pr do`, `case Pr of`, `-Pr`,
      `A[Pr]`, `BI.Add(Pr)` for a `TBox<Integer>`, `Ov(Pr)` for an
      `Ov(Integer)` / `Ov(string)` set, and an intrinsic's operand
      (`Writeln(Pr)`, `Abs(Pr)`, `Inc(I, Pr)`, `Str(Pr, S)`, `SizeOf(Pr)`,
      `High(Pr)`, `Ord(Pr)`, `SetLength(Pr, 1)`, `Delete(Pr, 1, 1)`). ⚠️ Three
      string intrinsics weigh the procedure as a value first: `Length(Pr)`
      and `Copy(Pr, 1, 1)` are `E2008`, `Concat(Pr, S)` is `E2010
      Incompatible types: 'string' and 'Procedure'`. dcc64 37.0, 2026-12-21.
    - *And a `with` target and a `for` loop's bounds:* `with TN.Create do`
      (any target of the list), `for I := Tw to 3`, `for I := 1 to Tw`, an
      inline counter typed or not - E2035, E2250 as above. dcc64 37.0,
      2026-12-21.
    - *And the qualifier of a member access:* `D.Data.FA`, `D.Data.M;`,
      `Self.Data.FA` and a bare `Data.FA` / `Data.M;` in a method, over a
      lone `Data(I: Integer): TRA`, are E2035; so are a unit-level
      `Lone.FA` / `Lone.M;`, a constructor's (`TN.Create.Free` over
      `Create(X: Integer)`) and a PROCEDURE's - `D.Proc.FA` and `LoneP.FA`
      are the E2035 of the call, not an error about a value. A set that says
      `overload` and has nothing parameterless is `E2250` in each of the
      forms (`G.Data.FA`, `Data.M;`, `Ov.FA`), a plain redeclaration over an
      ancestor's parameterless overload E2035 (`F.Data.FA`), and one with an
      all-defaulted routine or an ancestor's parameterless overload still in
      the set compiles (`Def.FA`, `E.Data.FA`). The call's error is the only
      row: the member after it is not looked up (`D.Data.Nope` is E2035,
      `G.Data.Nope` E2250, no E2003). dcc64 37.0, 2026-12-21.
  - *A procedure has no value to give:* named, or as a variable of a procedure
    type, where a value is read it is called and leaves nothing - `E2010
    '<target>' and 'procedure, untyped pointer or untyped parameter'`, naming
    the target's type: `I := P0`, `P := PV` for a `Pointer`, `O := P0` for a
    `TObject`, `S := C.M` for a string, and with its arguments written `N :=
    Pr(1)` (a Variant or a Pointer target too); `P := @P0` takes the address.
    A procedure needing an argument is `E2035`.
    A function is called and its result judged (`P := FV` for a function
    variable returning Integer is `'Pointer' and 'Integer'`). Probes `I := P0;
    FP := P0; PP := F0; FS := FI; P2 := P1; PM := P0; P := PV; PM := TC.M`,
    dcc64 37.0, 2026-12-11. Every parameterless function kind alike - plain,
    `of object`, `reference to` - a field's too, and an interface target is no
    exception, though a `reference to` type is an interface: `Cb := Fn` with
    `Fn: reference to function: Integer` is `E2010 'IMyCallback' and
    'Integer'`, `II := Fn` 'IInterface' and 'Integer', `S := R.F` 'string' and
    'Integer'; `V := FP` for a Variant compiles (dcc64 37.0, 2026-12-18).
  - *An OVERLOADED name* there is a call with no arguments of its set: the
    overload callable without arguments, found as for any call. The rule is
    6.3.3's, with the errors of a name that has nothing so callable (`E2035`,
    `E2250`, `E2251`) and the overload a procedural target selects.
    Every value position alike - with a unit-level `OvI(X: Integer)` /
    `OvI(S: string)`, functions, `I := OvI`, `OvI + 1`, `if OvI > 0`,
    `while OvI > 0`, `case OvI of`, `TakeI(OvI)`, `with OvI do`, `for I :=
    OvI to 3`, `for I := 1 to OvI`, `for I := 3 downto OvI`, an inline
    counter's bounds, `for I in OvI`, `var A := OvI`, `var B: Integer :=
    OvI`, `const K = OvI`, `const L: Integer = OvI`, a `Variant` and a
    `Pointer` inline variable and the qualifier `OvR.FA` are each `E2250
    There is no overloaded version of 'OvI' that can be called with these
    arguments`; a set of PROCEDURES alike (`with OvProc do`, `for I :=
    OvProc to 3`, `var C := OvProc`), and a method's set named bare in its
    class (`with Fun do`, `for var K := Fun to 3`). A set with a
    parameterless or an all-defaulted routine compiles (`for I := OvP to 3`,
    `var D := OvD`), and a procedural target takes the routine of its
    signature (`F := OvI`, `TakeF(OvI)`, `var G: TFI := OvI`). dcc64 37.0,
    2026-12-21.
  - *The member after such a qualifier* is looked up in the RESULT's type,
    never among the routine's own parameters or locals: with `function
    Make(Text: Integer = 0): TL;` and `function Current: TL; var Count:
    Integer;`, `S := Make.Text` and `S := Current.Count` read TL's string
    fields (`Make.Bad2` is `E2003`). dcc32 / dcc64 37.0, 2026-10-13.
  - *The type need not be named.* Written inline in a declaration's type
    slot - `var F: function: TCls`, a record field, an array's element
    `array[0..1] of function: TCls`, an inline `var L: function: TCls :=
    nil` - it is called by its name and through `()` exactly as a named `TG =
    function: TCls` is: `F.Nope`, `F().Nope`, `R.F.Nope`, `A[0]().Nope` and
    `L.Nope` are each `E2003 Undeclared identifier: 'Nope'`, a member of TCls,
    and the all-defaulted rule below holds the same (`M: function(X: Integer =
    0): TCls`, `M.Nope`). dcc64 37.0, 2026-10-29.
  - *Two shapes are NOT called this way:* a procedural type with a parameter
    the CALLER must supply, and a `procedure` type, which has no result to
    take a member from. The same rule seen from the other side is why a guard
    may be procedural - `if AShouldStop then` on a `reference to function:
    Boolean` is legal because the guard's type is the RESULT (ch.05).
  - ⚠️ *"Must supply" and not "declares none":* a parameter with a DEFAULT is
    supplied by the compiler, so a type whose parameters are all defaulted is
    called by writing its name like any other: with `TF = function(A: Integer
    = 0): TStyler`, `F.Color` compiles, and the same line against `function(A:
    Integer): TStyler` is `E2035 Not enough actual parameters`. What counts is
    whether any parameter lacks a default, not whether a parameter list is
    present. (A global `function(AControl: TControl = nil): TStyleServices` so
    reads as a value at every call site that wants the default.) dcc-verified.
- `of`, `object` and `to` are reserved words (B.4.1); `reference` is a
  directive (B.4.2), a word with this meaning before `to` in a type
  declaration alone: `var V: reference to procedure;` is `E2003 Undeclared
  identifier: 'reference'` (dcc64 37.0). The two forms do not combine:
  `reference to procedure of object` is `E2029 ';' expected but 'OF' found`
  (dcc64 37.0, 2026-11-29).
- *Testing a procedural variable for a value:* `Assigned(P)` (4.11), for a
  plain, an `of object` and a function type alike, or `@P = nil` (`@P` is
  the variable's value, 4.8; `@P = @F` compares two). The bare name does
  not serve: `P = nil` for a `procedure` variable is `E2008 Incompatible
  types`, and for a `function: Integer` variable the name is a call (the
  note above) - `F = 0` compares its result, `F = nil` is `E2015
  Operator not applicable to this operand type`. dcc64 37.0, 2026-11-29.
- ⚠️ *The directives stand in two places* (dcc64 37.0, 2026-09-27):
  - written into the type, before and after `of object`: `procedure stdcall`,
    `function(A: Integer): Integer cdecl`, `procedure stdcall of object`,
    `reference to procedure stdcall` - any `CallDirective` (6.5.1);
  - after a `;`, where the type closes a declaration's type: `TFn =
    function(...): X; stdcall;`, `P: procedure; cdecl = nil;` (the initializer
    after the directives is the variable's), `A: array[0..1] of procedure;
    stdcall;` (the element's), `F: procedure; stdcall end` as a record's last
    field, `(F: procedure; stdcall)` in a variant part, `class var F:
    procedure; stdcall;`, `const C: procedure; cdecl = CP;`, and inline `var
    P: procedure; stdcall := SP;` / `const C: procedure; cdecl = CP;`.
  Either way the directives are the TYPE's: `procedure; stdcall` and `procedure
  stdcall` are one type (the same `E2009 Incompatible types: 'Calling conventions differ'` against a
  register routine), so a tree keeps them on the type node, the `;` of the
  second form included.
- ⚠️ *The run after the `;` is exactly one, and a convention, `far` or `near`
  starts it - whatever follows.* After `var P: procedure;` in a block, `pascal;`
  is P's convention and a routine named `pascal` is NOT called; `var V:
  procedure; stdcall: Integer;` is `E2029 ';' expected but ':' found`, and
  `register := 1` after it is P's initializer (`E2010`). `varargs`, `overload`,
  `export` and `assembler` start no run (`var V: procedure; varargs: Integer;`
  declares a variable `varargs`; after `var P: procedure;` the statement
  `varargs;` calls a routine) but may continue one (`; cdecl varargs`). A
  second run is the next declaration: `var V: procedure; stdcall; cdecl:
  Integer;` declares `cdecl`, and `...; stdcall; cdecl;` is E2029. The run
  ends where the declaration goes on - `;`, the `=` of a variable's or a
  constant's initializer, an inline var's `:=`, a field list's `end` or `)`,
  a statement list's end - and not at `case` or a visibility word (`F:
  procedure; stdcall private` takes `private` for a directive: E2070). No run
  after `reference to procedure;` (E2029), a type alias (`T = TP; stdcall;`)
  or any other type.
- ⚠️ *A hint after the type is the DECLARATION's:* `T = procedure library;`
  warns `W1001 Symbol 'T' is specific to a library`, `var V: procedure
  library;` of V. Written inside a directive run a hint is `E1030 Invalid
  compiler directive` (`procedure deprecated`, `procedure; cdecl platform`,
  `procedure stdcall library`); after an initializer it is the variable's as
  anywhere (`P: procedure; cdecl = nil platform;`, W1002). A typed constant
  takes no hint before its `=` (`const C: Integer platform = 1;` is E2029).

---

## 6.7 External declarations

### 6.7.1 `external` (and `name`, `index`, `delayed`, `varargs`)

| | |
|---|---|
| **Introduced** | `external` D1; `delayed` Delphi 2010; `varargs` D-early |
| **Deprecated** | - |
| **Status** | ✅ Current |

Binds a routine to an external library function instead of a Pascal body.

**Grammar**

```ebnf
ExternalDecl = "external" [ ConstExpr ]            (* library name *)
               { "name" ConstExpr | "index" ConstExpr  (* each at most once, *)
               | "dependency" ConstExpr { "," ConstExpr }  (* in any order *)
               | "delayed" } ;
               (* a Directive of the umbrella production: its ";" may be
                  omitted before the next declaration (6.5.1) *)
```

**Example**

```pascal
function MessageBox(hWnd: HWND; lpText, lpCaption: PChar; uType: UINT): Integer;
  stdcall; external 'user32.dll' name 'MessageBoxW';
```

**Semantics & parsing notes**

- An `external` routine has **no `Block`** - the body is the OS/library symbol.
- *`external` with no library and no `name`* (`procedure X; external;`)
  imports nothing: it leaves the routine to an object file linked into the
  unit (`{$L}` / `{$LINK}`), and with none that defines it is `E2065
  Unsatisfied forward or external declaration: 'X'` (dcc64 37.0,
  2026-11-29).
- `name`/`index` (directives) select the imported symbol; `delayed` defers load
  until first call. `varargs` (with `cdecl`) allows C-style variadic calls.
- ⚠️ *A `delayed` import is looked up at the FIRST CALL, not at process load:*
  a library or symbol that cannot be resolved then is a run-time exception at
  that call - `EExternalException`, an ordinary, catchable one - rather than
  an executable that fails to load. `procedure NoSuchProc; external
  'NoSuchLib_ZZZ.dll' name 'NoSuchSymbolZZZ' delayed;` compiles - with a
  `W1002` warning that `delayed` is platform-specific - and its first call
  raises `External exception C06D007E` (a Win32 program, dcc32 37.0).
- *An `index` clause is platform-specific:* `procedure F; external 'x.dll'
  index 5;` is `W1002 Symbol 'INDEX' is specific to a platform` at the
  word `index`, once per clause written (a repeated clause too), and
  `delayed` is `W1002 Symbol 'DELAYED' is specific to a platform` at its
  word; `{$WARN SYMBOL_PLATFORM OFF}` silences both, and a `name` clause
  says nothing (dcc64 37.0, 2026-11-29, 2026-12-02).

- `dependency` (directive) lists additional libraries the import needs at link
  time - used mainly by the mobile/posix toolchains (`external libc name
  'dlopen' dependency 'dl'`).
- *Clauses:* `name` and `index` may both be given, and the clauses may come in
  ANY order - `external 'k' index 3 name 'Q'`, `external 'k' delayed name 'Q'`
  and `external 'k' name 'Q' delayed` all compile. Each clause is accepted
  ONCE: a repeated `name`, `index` or `delayed` (`external 'a.dll' name 'Q'
  name 'R'`) is `E1030 Invalid compiler directive: 'EXTERNAL'` (dcc64 37.0,
  2026-12-15). The library expression is the first expression after `external`
  unless that word is `name`: `external name 'Q'` has no library (it parses;
  the E2065 of the note above is a separate matter), while `external index 3`
  and `external delayed` read `index` / `delayed` as the library's EXPRESSION
  - an undeclared identifier, E2003. `dependency` is accepted by the
  non-Windows compilers only (Win64: `external 'a.dll' dependency 'b.dll'` is
  `E2070 Unknown directive: 'dependency'` and `E2029 Declaration expected but
  string constant found` at the value, the rest of the heading skipped as B.12
  has it - dcc64 37.0, 2026-12-18) and `delayed` by the Windows ones only (the
  Android and macOS compilers: E2070); a list of values follows `dependency`,
  comma-separated, before or after `name`. dcc64 37.0 and the Android / macOS
  compilers.
- ⚠️ *`external` may COMPLETE a declaration.* An interface-section routine is
  completed in the implementation by a header carrying `external` - the shape
  of every DLL import unit - and so is a class's method: `function TFoo.Bar(A:
  Integer): Cardinal; stdcall; external 'kernel32.dll' name 'GetTickCount';`.
  The completing header may omit the parameter list as a forward's completion
  may (6.1.2): `function Tick3; external ...` and `function TQ.Baz; external
  ...` both compile (dcc64 37.0, 2026-10-11). Such an implementation has no
  body, so "the header with a body" is not what marks the implementation half
  of a pair: a qualified header, or one carrying `external`, is one too.
- *AST:* `Routine { …, external: { lib?, symbol?, index?, dependency[]?, delayed } }`.

---

## 6.8 The `noreturn` directive

| | |
|---|---|
| **Introduced** | 13.0 Florence (2025) |
| **Deprecated** | - |
| **Status** | ✅ Current |

Marks a routine that never returns to its caller (always raises/halts), enabling
better flow analysis.

**Grammar**

```ebnf
NoReturnDirective = "noreturn" ;     (* a Directive of the umbrella production,
                                        after the heading's ";" *)
```

**Example**

```pascal
procedure Fatal(const Msg: string); noreturn;
```

**Semantics & parsing notes**

- `noreturn` is a **directive** (B.4.2, new in 13.0) in the routine's directive
  list. Tells the flow analyser that code after a call to it is unreachable, and
  suppresses "function might not return a value" warnings on paths that end in it.
  Verified: `if X > 0 then Exit(1); Fatal('x');` in a function gives no
  warning, the same body without the `Fatal` call `W1035 Return value of
  function 'G' might be undefined`. ⚠️ The directive is TRUSTED, not
  checked: a `procedure Bad; noreturn;` whose body is empty, and so returns,
  compiles without a diagnostic, and a FUNCTION may carry it too. dcc64 37.0,
  2026-10-30.
- ⚠️ *Where it stands* (dcc64 37.0, 2026-11-29): after the heading's `;`, as
  any directive of the list - on a routine, a method (with `virtual`, with
  `class ... static`, in an interface), before or after `forward` (after an
  `external` clause's `;` it is E2037 - 6.5.1), on the completion alone when
  the `forward` lacks it, and written twice (`noreturn; noreturn;` compiles).
  It is no `CallDirective` (6.5.1): before the heading's `;` it is `E1030
  Invalid compiler directive: 'NORETURN'` (`procedure X noreturn;`), and so in
  a procedural type (`var V: procedure noreturn;`) and before an anonymous
  method's body (`procedure noreturn begin ... end`); a procedural type takes
  it after its `;` neither (`TN = procedure; noreturn;` is E2029).
- *What carries the mark is the declaration the call names:* a call through
  a procedural variable holding a `noreturn` routine is read as returning
  (W1035 after it), and so is a call of an `override` that does not repeat
  the directive, though the virtual method it overrides has it; the virtual
  method called through its own class is not. dcc64 37.0, 2026-11-29.
- *What the flow analysis makes of it* (5.8.2; dcc64 / dcc32 37.0,
  2026-11-29): after the call nothing is reached - no W1036 for what
  follows, no W1035 for a way that ends in it (5.8.5) - and a store before
  it is dead unless a handler reads it (5.8.3). An overloaded noreturn
  routine named without arguments (`RaiseLastOSError;`) is one when every
  overload carries the directive. The RTL's own: `Abort`,
  `RaiseLastOSError`, `OutOfMemoryError`, `ConvertError`, `System.Error`,
  `RunErrorAt`, `ErrorAt`, `EndThread`, `VarCastError`, `VarInvalidOp`
  and the intrinsics `Halt`, `RunError`.
- *AST:* flag `noReturn: true` on the routine node.

---

## 6.9 Nested routines

| | |
|---|---|
| **Introduced** | Pascal (pre-1995) |
| **Deprecated** | - |
| **Status** | ✅ Current |

A routine may be declared inside another routine's `Block`, with access to the
enclosing routine's locals.

```pascal
procedure Outer;
  procedure Inner;          // nested
  begin ... end;
begin Inner; end;
```

**Semantics & parsing notes**

- Nested routines create a lexical scope chain - `Inner`
  sees `Outer`'s locals (captured via a static link / frame pointer).
- Two sibling nested routines that call each other need a `forward`, which
  a routine's own declarations take as a unit's do (6.1.2).
- ⚠️ *A nested routine is no value of a plain procedural type:* `G := Inner`
  with `G: procedure` and `Take(Inner)` against `Take(P: TP)` are `E2094 Local
  procedure/function 'Inner' assigned to procedure variable`. A `reference to`
  type does not take it either - `R := Inner` with `R: TProc` and
  `TakeR(Inner)` are `E2555 Cannot capture symbol 'Inner'` (this note owns the
  rule; what else is E2555 and where the message stands: 17.3.1). One door
  stays open: `@Inner` is accepted even for the plain type (`G := @Inner`,
  `Take(@Inner)`, `Ptr := @Inner` compile without a diagnostic). dcc64 37.0,
  2026-10-30. The same E2094 for a nested FUNCTION against a function type (`F
  := NF` with `F: function: Integer`). A nested function whose RESULT is the
  procedure type is no candidate (`G := InnerF` with `function InnerF: TP` is
  `E2010 Incompatible types: 'procedure, untyped pointer or untyped parameter'
  and 'TP'`), and against an `of object` type a nested routine is `E2009
  Incompatible types: 'method pointer and regular procedure'`. Each E2094 is
  reported (two routines, two rows); the E2555 is one of the messages 1.3.6
  lists as not said once the compile has counted an error, so it is missing
  after an E2094 (the same `R := Inner` with `R: TProc` alone is E2555). dcc64
  37.0, 2026-11-21.
- ⚠️ *A deprecated FIRST overload of a nested set warns at every call of
  the set.* With nested `N(A, B: IFoo); overload; deprecated 'X';` declared
  before nested `N(const A, B: string); overload;`, `N(S, S)` runs the
  string one and still reports `W1000 Symbol 'N' is deprecated: 'X'`; the
  same pair at unit level, or as methods, warns only where the deprecated
  overload is chosen, and a nested set whose deprecated overload is the
  second warns only there too. So a W1000 at a call of a nested overload set
  is no evidence of which overload the call binds (6.3.5 decides that).
  dcc64 37.0, 2026-11-14.
- *AST:* nested `Routine` within the parent's declaration sections.

---

## 6.10 Inline assembly (`asm … end`)

| | |
|---|---|
| **Introduced** | Turbo Pascal / Delphi 1; x64 support XE2; not supported on ARM targets 🧪 |
| **Deprecated** | - |
| **Status** | ✅ Current (Intel targets only) |

Embeds assembler instructions, either as a **statement** inside a normal body
(Win32 only) or as the **entire routine body** (replacing `begin…end`).

**Grammar**

```ebnf
AsmStmt  = AsmBlock ;                       (* as a statement inside a Block *)
AsmBlock = "asm" { ?assembler token? } "end" ;
(* a routine body may be an AsmBlock instead of a begin..end Block; the
   'assembler' directive on the heading is legacy/optional *)
```

**Example**

```pascal
function GetSP: NativeUInt;
asm                       // asm as the whole routine body
  MOV RAX, RSP
end;

procedure P;
begin
  asm                     // asm as a statement - Win32 only
    NOP
  end;
end;
```

**Semantics & parsing notes**

- ⚠️ *Lexer mode switch:* the content between `asm` and its matching `end` is
  **not Object Pascal** - it is BASM (built-in assembler) with its own lexical
  rules: `@@Label:` local labels, register names, `$`-hex and Intel-style `0FFh`
  hex, `//` and `{ }` comments still valid. To the Pascal grammar the body
  is an opaque token stream that ends at the closing `end` outside strings
  and comments.
- ⚠️ *In finding the closing `end`, `@` is a word character:* BASM labels
  may be NAMED `END` (`JS @@END` / `@@END:`), so the closing `end` is one
  preceded by neither an identifier character **nor `@`**. BASM also accepts
  double-quoted strings (`CMP AL,"'"`).
- ⚠️ *Conditional compilation decides where the body ends - a lexer alone
  cannot.* Only LIVE text switches the mode: a live `asm` opens it, a live
  `end` closes it; an `asm` or `end` in a skipped branch does neither
  (`function R: Cardinal; {$IFDEF FPC} asm {$ENDIF}` followed by a real
  `asm ... end;` compiles, and so does an `end` inside a skipped branch of an
  asm body). Skipped text is always scanned as Pascal tokens (1.3.2, which
  owns the rule), inside an asm body too: `{$IFDEF NEVER} cmp al, "{"
  {$ENDIF}` there opens a `{` comment that
  swallows the `$ENDIF` (`E2280 Unterminated conditional directive`), and so
  does a skipped `"'"` (a Pascal string to the end of the line), while a
  skipped `'x{'` is a string. The mode runs on through `{$I}`: an include
  inside an asm body is BASM text (`"'"` there compiles), and an `end` in the
  included file closes the includer's body (dcc32 37.0, 2026-09-29).
- Pascal names in BASM operands are bound by the name resolution order
  (§3.3.2) from the routine the body belongs to, and a name nothing declares
  is `E2003` (dcc32 / dcc64 37.0, 2026-11-14):
  - **The first word of an instruction is the mnemonic, never a name** -
    after a line break, a `;` or a label (`L1:`, `@@L:`), and the word after
    a prefix (`LOCK`, `REP`) too: `NOP` beside a variable `NOP` is the
    instruction, while `MOV EAX,NOP` reads the variable. A word there
    followed by `:` is a label, and a Pascal `label` is a name.
  - **BASM reserved words win over Pascal names in operands.** `var EBX:
    Integer` beside `MOV EAX,EBX` is the register (`H2164` - never used),
    `type DWORD = ...` beside `DWORD PTR [EDX]` is the size. Reserved on both
    targets: the 8/16/32-bit registers (`AL`..`EDX`, `SI`, `DI`, `BP`, `SP`,
    `ESI`..`ESP`), the segment registers, `ST`, `MM0`-`MM7`, `XMM0`-`XMM7`,
    `YMM0`-`YMM7`, `ZMM0`-`ZMM7`, `K0`-`K7`, `CR0`-`CR4`, `DR0`-`DR7`, the
    sizes `BYTE WORD DWORD QWORD TBYTE FWORD DQWORD OWORD`, the operators
    `PTR OFFSET TYPE HIGH LOW SMALL LARGE VMTOFFSET DMTINDEX AND OR XOR NOT
    MOD SHL SHR` and `DB DW DD DQ`. dcc64 only: `RAX`..`RSP`, `R8`-`R15`
    (and their `D`/`W`/`B` parts), `SIL DIL SPL BPL RIP`, `XMM8`-`XMM31`,
    `YMM8`-`YMM31`, `ZMM8`-`ZMM31`, `CR8` - dcc32 binds a Pascal `R8` or
    `RAX`. Names, not reserved, in an operand on both: `EIP`, `MMWORD`,
    `XMMWORD`, `YMMWORD`, `ZMMWORD`, `EFLAGS`, `NEAR`, `FAR`, `SHORT`,
    `LOCK`, `REP`, `CR7`, `DR8`, `MM8`.
  - **Not names:** a word starting with `@` (a local label, `@Result`,
    `System.@LStrClr`), `$` or a digit (a number).
  - **Dotted operands.** `TFoo.FBar` is `TFoo`'s field (its offset);
    `U.Name` a unit's (it binds, but dcc gives no `W1000` for a
    unit-qualified name in asm); `VMTOFFSET TFoo.M`, `DMTINDEX TFoo.M` the
    method. In `A.B`, `B` is `A`'s member when `A`'s type has one, and
    otherwise the name `B` looked up on its own - its value added:
    `GRec.TMy` (a type), `Addr.COff` (a constant), and when `A` is
    undeclared (`Nope.UVar`: `E2003` for `Nope`, `UVar` still bound). A
    bracket group between them changes nothing: in `TBlk[ECX].Next` beside
    a global `Next`, `Next` is `TBlk`'s field, and so in the cast
    `TSmallBlockType([EBX]).BlockTypeLocked`; in
    `TTypeInfo.Name[ECX+1].TTypeData.PropCount`
    `TTypeData` is no member of `Name`'s type, so it is the type, and
    `PropCount` its field. After `[EAX].` or `+` the name starts afresh:
    `[EAX].TFoo.FBar` looks `TFoo` up, and `[EAX].FBar` finds Self's field
    `FBar`, or a global.
- Platform-gated: x86/x64 only; ARM/ARM64 compilers reject `asm`. The old
  `assembler`
  directive on headings is accepted and ignored (legacy).
- ⚠️ *Win64 takes asm only as a whole routine body:* `procedure P; begin asm
  NOP end; end;` is `E1025 Unsupported language feature: 'ASM'` and then
  `E2029 ';' expected but 'ASM' found` under dcc64, which compiles
  `procedure P; asm NOP end;`; dcc32 compiles both. dcc32 / dcc64
  37.0, 2026-10-31.
- *AST:* `AsmStmt { rawTokens / sourceRange }` as a statement node or routine body.
