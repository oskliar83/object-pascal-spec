# 06 — Procedures & Functions

Routine declarations, the full parameter-passing model (the part with the most
parser-relevant detail), overloading, inlining, calling conventions, procedural
types, and external/`noreturn` declarations.

Shared productions (`Block`, `TypeRef`, `Ident`, `ConstExpr`) → [Appendix
B](B-lexical-grammar.md). Anonymous methods → [ch.17](17-anonymous-methods.md).

## Chapter grammar umbrella

```ebnf
ProcedureDeclSection = ProcHeading ";" [ Directives ]
                       ( Block ";" | AsmBlock ";" | ForwardOrExternal ) ;
ProcHeading = ( "procedure" | "function" ) [ ImplName ]
              [ "(" [ FormalParams ] ")" ]
              [ ":" ResultType ] ;             (* ResultType only for function *)
ImplName    = Ident [ GenericArgs ] { "." Ident [ GenericArgs ] } ;
              (* implementation headers of generic types carry the type params
                 per segment: procedure TList<T>.Add / TDict<K,V>.TEnum.MoveNext *)
FormalParams = FormalParam { ";" FormalParam } ;
FormalParam  = [ AttributeGroup ] [ ParamModifier ]
               AttrName { "," AttrName }
               [ ":" ParamType ] [ "=" ConstExpr ] ;
AttrName     = [ AttributeGroup ] Ident ;
               (* [Ref] may precede or follow the modifier, and may precede
                  EACH name in the list: "const [REF] CLSID, [REF] IID: TGUID"
                  (Datasnap.DSIntf.pas) — see §6.2.3 / ch.19 §19.3.3 *)
ParamModifier = "var" | "const" | "out" ;
```

---

## 6.1 Routine declaration

### 6.1.1 Procedures & functions

| | |
|---|---|
| **Introduced** | Pascal (pre-1995) |
| **Deprecated** | — |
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
  legal — the resolver must treat the routine name as an alias of `Result` inside
  the body. `Exit(value)` also sets it (ch.05 §5.6.3).
- ⚠️ *Assigning `Result` does NOT terminate the function* — unlike C's `return`,
  it is an ordinary assignment to an ordinary local variable, and execution falls
  through to whatever statement follows. Only `Exit`/`Exit(value)` (ch.05 §5.6.3)
  or falling off the end of the block actually returns. (dcc-verified, dcc32
  37.0: a function that does `Result := 1;` then more statements then
  `Result := 2;`, with no `Exit` in between, prints from both statements after
  each assignment and returns `2` — the last write, not the first — to its
  caller.)
- A function whose `Result` is never assigned returns an undefined value (managed
  types excepted) — a hint/warning, not a parse error.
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
| **Deprecated** | — |
| **Status** | ✅ Current |

`forward` declares a routine's signature now and defines its body later in the
same unit — enabling mutual recursion.

**Grammar**

```ebnf
ForwardOrExternal = "forward" ";" | ExternalDecl ;
```

**Semantics & parsing notes**

- The later definition may omit the parameter list (it is taken from the forward
  declaration). `interface`-section routine headers are implicitly forward (ch.01).
- ⚠️ *Applies equally to a QUALIFIED method implementation* — `procedure
  TFoo.Bar;` may drop the parameter list of a class-declared `procedure
  Bar(AParam: Integer);` exactly like a plain forward-declared global routine
  (dcc-verified: `Vcl.CheckLst.pas`'s `TCustomCheckListBox.ToggleClickCheck`
  is declared with `(Index: Integer)` and implemented as bare
  `ToggleClickCheck;`, using `Index` freely in the body). The resolver must
  pull the parameter NAMES (not just count) from the matched declaration into
  the implementation's own body scope in this case — omitting them is not
  the same as the routine having zero parameters. See ch.11 §11.1.3 for the
  method-pairing rule this interacts with.
- ⚠️ *An overloaded name's implementation repeats its parameter list*, so a bare
  header can only complete the overload WITHOUT parameters: beside `procedure
  M(A: Integer); overload;` and `procedure M; overload;`, a bare `procedure
  TC.M;` is `M;` - `A` is not in its body, and a local named `A` compiles.
  With no such overload the bare header is `E2037 Declaration of 'M' differs
  from previous declaration` (dcc64 37.0, probed 2026-09-27). A resolver that
  takes the overload chain's head instead gives the body another overload's
  parameters.
- ⚠️ *A bare header carrying `overload` is a NEW parameterless overload* beside
  a declaration that has parameters: with `function P(A: Integer): Integer;
  overload;` in the interface, `function P: string; overload; begin ... end;`
  in the implementation compiles, and `P` / `P()` call it while `P(1)` calls
  the interface one. Without the directive the same header is `E2254
  Overloaded procedure 'P' must be marked with the 'overload' directive`
  (dcc64 37.0, probed 2026-10-11). Only a declaration that is not overloaded
  may be completed by a bare header that drops its parameters.
- *A `forward` in the same scope is completed the same way* - in a program, a
  unit's implementation section and a routine's own declarations alike: the
  completion may drop the parameter list (the body sees the forward's
  parameters and `Result`), and the two headers are one routine. Overloaded
  forwards (`procedure F(A: Integer); overload; forward;` beside `procedure
  F(A: string); overload; forward;`) are each completed by the header with
  their parameter types, in any order (dcc64 37.0, probed 2026-10-11).
- *AST:* link the forward header to its later body; one logical routine.

---

## 6.2 Parameters

> The parameter modifier determines **how the argument is bound** (by value, by
> reference, read-only) — central to both semantics and codegen. The parser
> records the modifier; the type-checker enforces lvalue/const rules.

> ⚠️ **The order in which actual-parameter expressions are evaluated is
> unspecified by the language** — do not encode any particular order as a rule,
> and do not let a resolver/optimizer assume left-to-right evaluation is safe to
> rely on for side effects. (dcc-verified, dcc32 37.0 — implementation-defined,
> NOT a language guarantee: `F(SideEffect(1), SideEffect(2), SideEffect(3))`
> printed `eval 3`, `eval 2`, `eval 1` — i.e. the CURRENT compiler evaluates
> actual arguments **right-to-left** — before the call itself ran with the
> arguments in their written left-to-right positions (`1 2 3`). Treat this as
> one observed data point about today's dcc32, not a rule a conforming parser
> or resolver may depend on; a future compiler version or optimization level is
> free to evaluate in a different order.)

> ⚠️ **A routine's heading does not see the routine's own names.** The type
> slots of the heading - every parameter's type, a default value, the result
> type - are looked up OUTSIDE the routine: neither a parameter nor a local
> declaration hides a type there. `function F1(tfoo: Integer): TFoo`,
> `procedure F2(tfoo: Integer; Y: TFoo)`, `function F3(const tfoo: TFoo):
> TFoo`, a local `var tfoo: Integer` beside a result type `TFoo`, and
> spring4d's `class operator Implicit(const specification:
> ISpecification<T>): Specification<T>` and `class function
> Mock.From<T>(...): Mock<T>` with a local `mock: TMock` all compile. Only the
> routine's own generic parameters (`M<U>(...): U`) are in reach there.
> (dcc64 37.0, probed 2026-10-08.)

### 6.2.1 Value parameters

| | |
|---|---|
| **Introduced** | Pascal (pre-1995) |
| **Deprecated** | — |
| **Status** | ✅ Current |

No modifier — the argument is **copied**; modifications inside don't affect the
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
| **Deprecated** | — |
| **Status** | ✅ Current |

Pass by reference; the callee reads and writes the caller's variable.

```pascal
procedure Swap(var A, B: Integer);
```

**Semantics & parsing notes**

- ⚠️ The argument **must be an assignable lvalue** of the *exact* type (no implicit
  conversion) — enforce in the type-checker.
- ⚠️ *"Assignable lvalue" here is narrower than an assignment-statement LHS*
  (ch.05 §5.1.1): a genuine addressable variable/field/array-element/dereference
  qualifies, but a literal constant, an arbitrary expression, a function-call
  result, and — critically — a **property**, even one with a `write` specifier,
  do **not**. A property lowers to a setter *call*, which has no address to hand
  the callee, so it cannot bind to `var`/`out` even though `Foo.Val := X` is a
  perfectly legal assignment. (dcc-verified, dcc32 37.0, all four rejected
  identically against `procedure P(var X: Integer)`: `P(5)`, `P(A + B)`,
  `P(GetVal)` where `GetVal` is a function, and `P(Foo.Val)` where `Val` is a
  read/write property all report `E2197 Constant object cannot be passed as var
  parameter`.) A resolver must not reuse the assignment-LHS check for
  `var`/`out` argument binding. This is the one place the rule is stated;
  5.1.1 points here.
- ⚠️ *"Exact type" is type IDENTITY, checked for `var` and `out` alike*
  (dcc64 37.0): a mismatch is `E2033 Types of actual and formal var
  parameters must be identical: Integer and Byte`, also for an argument that
  would merely widen (`Byte`, `Cardinal` against `var X: Integer`), a
  DESCENDANT class against `var X: TB` (`TB and TD` - no polymorphism through
  `var`), a distinct type (`type Integer`), `AnsiString` against `var S:
  string`, and `out X: Integer` with a Byte. A weak alias (`TAl = Integer`) is
  the same type and passes. A VALUE typecast of a variable is an lvalue here
  and is how code adapts: `PB(TB(D))` and `PV(Integer(C))` for `C: Cardinal`
  compile. A `const` parameter passed on to a `var` one is `E2197`.
  dcc64 37.0, 2026-10-30 (spec audit g3, local/probe-park/spec-audit/g3
  Params.dpr).
  - The message names the FORMAL type first, then the actual one. The
    untyped Pointer and a typed pointer are two types either way (`Pointer
    and PByte`, `PByte and Pointer`), as are two typed pointers to one base,
    under `{$T+}` too (`PInteger and PInt2`, 10.1.2), `Variant and
    OleVariant`, `string and WideString`, `TArray<Integer> and array of
    Integer`; one builtin alias group is one type (`var C: Cardinal` takes
    a LongWord, `var F: TextFile` a Text, `var P: PChar` a PWideChar,
    `var N: NativeInt` an Int64 on Win64 and an Integer on Win32 - the
    other is `Int64 and Integer` / `Integer and Int64`), and `var S:
    ShortString` takes a `string[10]`. dcc64 / dcc32 37.0, 2026-11-20
    (PasTree local/probe-park/sa-compat V1.dpr).
- *`@X` as a `var` argument* (dcc64 37.0, 2026-11-20; PasTree local/p
  Q2, Q3): `@P` of a procedural VARIABLE is the variable itself (4.8,
  6.3.1), so against `var P: Pointer` - or an untyped `var` - it is a
  variable: under `{$T-}` it compiles, under `{$T+}` it is `E2033 ...
  Pointer and Pointer`. That holds for a variable whose procedural type is
  written inline (`var PV: procedure(); cdecl`), a named one, and a TYPED
  CONSTANT of procedural type under `{$J+}`, which is a variable (1.3.1;
  a local `const exec: procedure(); cdecl = nil;` passed as
  `CheckCallWand(@exec, ...)` with `var exec: pointer` - ImageEn); under
  `{$J-}` that constant is `E2197`. `@X` of any other variable, an
  Integer typed constant, a routine (`@L`), and `Addr(V)` are values:
  `E2197` under every `$J` / `$T`.
- *In an overload set* a candidate whose `var` / `out` parameter the
  argument does not match - another type, or no variable - is out, and the
  call goes to another overload with no E2033 (6.3.1, the parameter-modes
  bullet; dcc64 37.0, 2026-11-06).

### 6.2.3 `const` parameters (and `const [Ref]`)

| | |
|---|---|
| **Introduced** | `const` Delphi 1; `[Ref]` attribute ~XE2 |
| **Deprecated** | — |
| **Status** | ✅ Current |

`const` = read-only parameter; the compiler may pass by reference for efficiency.
The `[Ref]` attribute forces by-reference passing.

```pascal
function Hash(const Data: TBytes): Cardinal;
procedure Draw(const [Ref] R: TRect);      // guaranteed by-reference
```

**Semantics & parsing notes**

- Assigning to a `const` parameter inside the body is a **compile error**:
  `E2064 Left side cannot be assigned to`, for `X := 1` and for a field of a
  `const` record parameter (`R.F := 1`) alike; passing it on to a `var`
  parameter is `E2197 Constant object cannot be passed as var parameter`, and
  using it as a `for` counter is `E2064` too (5.5.1). dcc64 37.0, 2026-10-30
  (spec audit g3, local/probe-park/spec-audit/g3 Params.dpr, ForCtr.dpr).
  - *What is part of it* (dcc64 37.0, 2026-11-20; PasTree local/p P8): a
    `const` parameter is a value, as a call's result is (5.1.1): E2064 for
    the parameter itself of any type (`O := nil` for a class too), a field
    of a record one at any depth (`R.S.G`, `with R do F := 1`, `(R).F`),
    an element of a static array one, also as a record's field
    (`R.A[0]`), of a `const` open array (`A[0] := 1`; a VALUE open
    array's element is the callee's copy and writable), a character of a
    `const` string (`S[1] := 'a'`), `const [Ref]` alike, and `Inc(X)`. A
    variable stays one behind a reference: a dynamic array's element
    (`D[0]`, `R.D[0]`), a class instance's field (`O.F`), a dereference
    (`P^`) compile.
  - *Characters and the intrinsics that write* (dcc64 37.0, 2026-11-25;
    PasTree local/probe-park/sa7-params A1, B3, B4): a character of ANY
    string that is no variable is E2064 - of a `const` parameter (a
    `ShortString`, an `AnsiString`, a `WideString` one too), of a field of
    a `const` record (`R.S[1]`), of a function's result (`GS[1]`), of a
    parenthesized string (`(S)[1]`), of a true constant and of a typed one
    under `{$J-}` (`KS[1] := 'a'`, 3.2.2); a value or `var` string's is
    writable, and a `const` PChar's `P[0]` is a dereference (compiles).
    `Inc` / `Dec` write their first argument as an assignment does: E2064
    for a `const` parameter of an ordinal type (`Inc(X)`, `Dec(C, 2)` of a
    Char), a field of a `const` record (`Inc(R.F)`), an element of a
    `const` static or open array (`Inc(A[0])`), a character of a `const`
    string (`Inc(S[1])`), a constant (`Inc(K)`, `Inc(KT)` under `{$J-}`);
    `Include` / `Exclude` alike for a `const` set parameter (`Include(S,
    e1)`) - of no set (`Include(X, 1)`) E2008 comes first. dcc gives one
    E2064 row per line where two such writes share it (`Inc(X); Dec(C,
    2);`, `X := 1; X := 2;`), though not always (`KS[1] := 'a'; KT[1] :=
    'a';` gives two).
  - ⚠️ *A function's own name in its body* is its result variable as an
    ASSIGNMENT'S TARGET alone - whole or in part, from a routine nested in
    it too, a method's by its short name: `HexB[1] := C` in `function
    HexB(B: Byte): AnsiString`, `HexB[2] := C` in a function nested in
    HexB, `GA[0] := 1` for a static array result, `M[1] := 'x'` in `TC.M`
    compile. Anywhere else it is a call, in its own body as well: `Inc(GI)`
    and `Inc(GA[1])` in GI / GA are E2064, `V(GI)` for a `var` parameter
    E2197, `W(GI)` for a `var` open array E2036, `PY(Byte(GI))` for an
    open array E2036 (the cast changes a call's size). dcc64 37.0,
    2026-11-25 (PasTree local/probe-park/sa7-params C1; a client library
    unit's `HexB` was reported E2064 by PasTree 0.216.7).
- `const [Ref]` guarantees reference passing (relevant for large records /
  interop). `[Ref]` is a compiler-recognized **parameter attribute**
  (ch.19 §19.3.3) and may be written **before or after** `const`
  (`[Ref] const X` / `const [Ref] X`). The RTL uses it heavily in COM/DirectX
  headers (`const [Ref] ppResources: ID3D11Resource`).
- ⚠️ *Not Delphi:* FreePascal's `constref` keyword is the FPC equivalent of
  `const [Ref]` — it is **not accepted by the Delphi compiler** (the D13 sources
  contain it only inside `{$IFDEF FPC…}` branches, e.g. `System.Skia.pas`). A
  Delphi parser must reject it. dcc reads the word as a value parameter's
  NAME: `procedure P(constref X: Integer)` is one `E2067 Missing parameter
  type` (6.2.7), and `X` is still declared - `X := 1` in the body compiles
  (dcc64 37.0, 2026-11-20, PasTree spec audit g6 M1, local/probe-park/sa2-decl
  M5, M6).

### 6.2.4 `out` parameters

| | |
|---|---|
| **Introduced** | Delphi 3 (COM-era) |
| **Deprecated** | — |
| **Status** | ✅ Current |

By-reference output parameter; the incoming value is not used (managed types are
cleared on entry).

```pascal
procedure GetSize(out W, H: Integer);
```

**Semantics & parsing notes**

- `out` is a **directive** (B.4.2), keyword only in this position. Like `var`, the
  argument must be an lvalue.
- ⚠️ *`out` is also a legal parameter NAME* (dcc64 37.0, probed 2026-10-01):
  `procedure P(out: Integer)` declares a value parameter named `out`, and
  `procedure Q(out out: Integer)` an `out` parameter named `out`. The word is
  the modifier exactly when a name or an attribute group follows it
  (`out [Ref] X` compiles, as `var [Ref] X` and `const [Ref] X` do). `var` and
  `const` are reserved words: `(var: Integer)` is E2029.
- ⚠️ *One modifier per parameter:* `const var X` and `var const X` are `E2029
  Identifier expected`; `const out X` reads `out` as the name (`E2029 ';', ')'
  or '=' expected but identifier 'X' found`), `out const X` is `E2067 Missing
  parameter type`.

### 6.2.5 Default (optional) parameters

| | |
|---|---|
| **Introduced** | Delphi 4 |
| **Deprecated** | — |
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
  parameter 'A' must be by-value or const`. Which TYPES take a default
  (dcc64 37.0): ordinals, enumerations, Char, reals, strings, sets
  (`['a'..'z']`, `[e1]`), pointers, classes, class references and interfaces
  (`nil`); a `Variant` / `OleVariant`, a record (`TGUID`, `TPoint`), an
  untyped `const A = nil` and an open array `array of Integer = nil` are
  `E2268 Parameters of this type cannot have default values`; a dynamic
  array only `nil` (below). An argument cannot be skipped to reach a later
  default: `E1(, 3)` is `E2029 Expression expected but ',' found`. dcc64
  37.0, 2026-10-30 (spec audit g3, local/probe-park/spec-audit/g3
  Defaults.dpr, Defaults2.dpr, Defaults3.dpr).
  - *The checks, precisely* (dcc64 37.0, 2026-11-20; PasTree
    local/p P3-P5): every parameter list is checked on its own - a
    routine's, its `forward` or interface declaration and its
    implementation each, a method's in the class and at its body, a
    procedural type's (`procedure(var A: Integer = 0)`, `procedure(A:
    Variant = 1) of object`). Per parameter with a default, in this order:
    a type that takes none is `E2268` - also a static array (`A: TArr3 =
    nil`), an `object` type, and an untyped `var` / `out` one (`var A =
    nil`: E2268, not E2239); then a `var` / `out` one is `E2239`, and so
    is `const [Ref]` (`const [Ref] A: Integer = 0`); a `PChar` defaults to
    `nil` only (`= 'abc'` is `E2026`). Every parameter without a default
    after a default is `E2238`, each named (`(A: Integer = 1; B: Integer;
    C: Integer)` gives two), an untyped one too (`(A: Integer = 1; const
    B)`), a `var` one too (`E2238 'C'`, not E2239). A default that got
    E2268 or E2026 still counts as one for that rule (`(V: Variant = 1; B:
    Integer)` is E2268 then E2238); one that got E2239 does not (`(var A:
    Integer = 0; B: Integer)` is E2239 alone).
  - *An untyped parameter with a default* is parsed - `= value` after its
    names, whatever the value (`const A = 1 + 2`) - and rejected as E2268
    at its name, once for a name list (`const A, B = nil` is E2268 alone, no
    E2237), in a routine, its `forward` and its implementation, and a
    procedural type alike. It counts as a default for E2238 when it is
    `const` (`(const A = nil; B: Integer)`, `(const A = nil; const B)`:
    E2268 then E2238), not when it is `var` / `out` - the E2239 rule (`(out
    A = nil; B: Integer)`, `(var A = nil; var B)`: E2268 alone). A tree has
    no type to hang the value on: PasTree parses it and leaves it out of the
    tree. dcc64 37.0, 2026-11-22 (spec audit g3 Defaults.dpr line 7;
    local/probe-park/sa5-exprs p1, p2).
- ⚠️ *A default takes ONE name:* `procedure P(A, B: Integer = 0)` is `E2237
  Parameter 'B' not allowed here due to default value`, `const A, B` alike
  (dcc64 37.0). So `(A: T = X)` - one name, a type, a default - and `(A, T:
  X)` - two names and a type - are both valid and both three identifiers: a
  tree that keeps them as sibling nodes must mark where the names end (3.1.1).
- Interacts with overloading (6.3) — ambiguous calls are a semantic error.
- ⚠️ *A trailing comma at the call site is accepted in ONE case* (dcc-probed,
  dcc32 36.0 and 37.0 agree; UNDOCUMENTED - the Embarcadero docwiki only
  states that empty slots such as `SomeFunction(,,X)` are illegal, and no
  public source describes this form, checked 2026-09-16): `H(1, 2,)`
  compiles when the callee is not overloaded, every parameter is supplied,
  and the LAST parameter has a default - the empty slot reads as "the default, already given". Real code
  ships it (a client unit, ImageEn). Everything else is an error: a parameter
  still due gives `E2029 Expression expected but ')' found` (`G(True, 1,)`
  with two defaults), no default on the last parameter or an overloaded
  callee gives `E2034 Too many actual parameters` (`P(1, 2,)`, `H(1, 2,,)`),
  an empty slot anywhere else is E2029 (`H(,)`, `H(1,,2)`), and an index list
  never takes it (`X[0,]` is E2029). A tolerant parser should accept the
  trailing comma and leave the verdict to the arity check.
- ⚠️ *Dynamic-array and interface-typed parameters may default only to `nil`*
  - or, a dynamic array, to the EMPTY `[]`, which is its `nil`: `A:
  TArray<Integer> = []`, `A: TDA = []` and an alias of it, `const A:
  TStringDynArray = []`, `const A: TArray<TR> = []` for a record TR, `A:
  TG<Integer>.TArr = []` all compile; a `[...]` with elements is E2026
  whatever they are (`[1]`, `[X]` and `[XS]` for true constants X, XS),
  and `([])` in parentheses is `E2010 'TArray<Integer>' and 'Set'` (dcc64
  37.0, 2026-11-20; PasTree local/p Q1 - real code ships `= []`).
  For dynamic arrays, any other value — an array-literal constructor or a typed
  constant of the same array type — is rejected outright, because it is not
  accepted as a constant expression in this position. (dcc-verified, dcc32
  37.0: `A: TArray<Integer> = nil` compiles; `A: TArray<Integer> = DefArr` (a
  typed constant of the same array type) and `A: TArray<Integer> = [1, 2, 3]`
  (an array-literal default) both fail `E2026 Constant expression expected`.)
  For interfaces, `A: IInterface = nil` likewise compiles (dcc-verified) — a
  non-`nil` interface default was not separately probed, because an interface
  reference has no OTHER form of compile-time constant expression to write in
  the first place, so `nil` being the only option follows from that, not from
  an independently observed rejection.
- ⚠️ *Record-typed parameters cannot have a default value at all* — not even one
  naming a constant of the same record type. (dcc-verified, dcc32 37.0:
  `R: TPoint2 = Origin`, with `Origin` a typed constant of type `TPoint2`, is
  `E2268 Parameters of this type cannot have default values`.)

### 6.2.6 Open array & `array of const` parameters

| | |
|---|---|
| **Introduced** | open arrays Delphi 1; `array of const` Delphi 1/2 |
| **Deprecated** | — |
| **Status** | ✅ Current |

`array of T` as a parameter type accepts arrays of any length; `array of const`
accepts a heterogeneous list (variant-like `TVarRec`).

**Grammar**

```ebnf
ParamType = TypeRef
          | "array" "of" ( TypeRef | "const" )      (* open array / array of const *)
          | "string" | "file" ;                      (* untyped open string/file params *)
```

A parameter's type is a type IDENTIFIER (or one of the forms above), never a
type expression: `procedure P(A: 1..2)` is `E2029 Identifier expected but
number found`, `(A: eA..eB)` and `(A: K)` over an enum value or a constant
`E2005 '...' is not a type identifier`. A function's result type and a
property's type take the same - `function F: 1..2` and `property X: 1..2`
are `E2029` - while a variable's, a field's or a type declaration's colon
takes any type, a subrange included (dcc64 37.0, 2026-10-15, PasTree
local/probe-cc P5a-P5e).

**Example**

```pascal
function Sum(const A: array of Integer): Integer;
procedure Log(const Fmt: string; const Args: array of const);
```

**Semantics & parsing notes**

- ⚠️ *`array of T` as a parameter ≠ a dynamic array type.* It is an **open array
  parameter** — distinct grammar and ABI (passes a pointer + high bound). Use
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
  - ⚠️ a single VARIABLE of type `T`, as a one-element array: `P(I)` for an
    Integer `I` gives `Length(A) = 1`, `A[0] = I`, and through a `var` open
    array the callee writes `I` itself (`A[0] := 42` sets `I`); a record
    variable likewise. A constant there is `E2192 Constants cannot be used as
    open array arguments` (`P(5)`, `PS('abc')`, also the range `P(1..3)`), any
    other expression `E2010 'array of Integer' and 'Integer'` (`P(I + 1)`);
  - NOT a `string` for `array of Char` (`E2010 'array of Char' and 'string'`).

  *Which code a value that is no variable gets* (dcc64 37.0, 2026-11-20;
  PasTree local/p P1, P2, P6, P7): a CONSTANT - any expression dcc folds
  to a value, of any type, the element's or not: `P(K + 1)`, `P(-5)`,
  `P(Ord('a'))`, an enumeration value, a string constant for `array of
  string`, `P(nil)`, `P('abc')` and `P(1.5)` for `array of Integer`,
  `PS(5)` for `array of string` - is `E2192`, for a `var` open array too
  (`W(5)`); a typed constant is a variable (`P(KT)` compiles).
  `P(1..3)` is NO range: dcc judges an argument against its parameter at
  the token after it, so the constant `1` is `E2192` reported AT the `..`,
  and the syntax error that token is (`E2029 ')' expected but '..' found`)
  is not reported - one report a token. The rest is dcc's recovery: what
  follows on the line and in the block is skipped. So `P(1..J)`, `P(5
  X)`, `P2(1..3, 1)` and a procedural variable's `V(1..3)` are E2192 too
  (with `P(5` and the `..` on the next line, at that line), while
  `P(I..J)`, `PI(1..3)` for `PI(I: Integer)` and an overloaded `PO(1..3)`
  are the E2029 at the `..`. The same holds for an argument's other
  verdicts: `P(I + 1 ..3)` is the E2010 of `P(I + 1)`, `PI('a' ..3)` its
  `E2010 'Integer' and 'Char'`. dcc64 37.0, 2026-11-26 (PasTree
  local/sa10-2026-11/probes/r1 R1, S1-S11, T1-T6). A value of the element
  type that is an operator's is `E2010 'array of T' and 'T'` (`P(I * 2)`,
  `PD(D * 2)`, `PB(not B)`, `PB(I > 1)`), but `E2036 Variable required`
  for a string or a Variant one (`PS(S + 'a')`, `PVr(V + 1)`); a call is
  a variable here (`P(GI)`, `PS(Copy(S, 1, 1))` compile) except some casts
  and the intrinsics (`P(Integer(I * 2))` and `PE(Succ(E))` are E2036,
  `PC(Succ(C))` and `P(Ord(E))` E2010; *Calls as values* below). A
  variable of another type is `E2010 'array of T' and 'X'` naming it - an
  inline array by its shape (`'array[0..1] of Byte'`, `'array of
  Byte'`). Against a `var` open array a function's result is E2036
  (`W(GI)`).

  *An operator's value, precisely* (dcc64 / dcc32 37.0, 2026-11-25;
  PasTree local/sa8-2026-11 P2, R1, V1, M1, M2), for a value or `const`
  open array: `E2036` for a string or Variant value of the element type
  (`PS(S + 'a')`, `PVr(V + 1)`, `PVr(-V)`, `PVr(I + V)`) and for `not` of
  an integer of it - `not` keeps its operand's type (`PI(not I)`, `PY(not
  B)`, `PU(not U)`). Every other value is `E2010 'array of T' and 'X'`, of
  the element type or not, X the value's type as dcc NAMES it, which is
  not always the type it has (4.2.1): an integer operation's value is
  `'Integer'`, `'Int64'` where it is 8 bytes - `PY(B + B2)` and `PCard(C
  + C)` say 'Integer', `PU(U + U)` 'Int64', `PI(C + I)` 'Int64'; after
  `not` the operand's own type (`PI(not C)`: 'Cardinal'); a real one
  `'Double'` on dcc64 and `'Extended'` on dcc32 (`PD(D * 2)`, `PX(D *
  2)`, `PSg(Sg * Sg)`, `PR(D * 2)` for `array of Real`); a Boolean one
  `'Boolean'` (`PB(not B)`, `PVr(V = 1)`); a string or Variant one its
  type (`PI(S + 'a')`: 'string', `PI(V + 1)`: 'Variant', `PVr(O + 1)`:
  'OleVariant', `PC(Ch + Ch)`: 'string'). A Currency operation's value is
  named `'Comp'` (`PCu(Cu + Cu)`, `PD(Cu + Cu)`) - by 4.2.1's table, which
  names `PI(Cu * 2)` 'Double', `PI(Cu * Cu)` 'Currency', `PI(-Cu)` 'Comp'
  (local/sa9-2026-11 N6).

  *Calls as values* (dcc64 37.0, 2026-11-25; PasTree
  local/probe-park/sa7-params A3, B1, B2), for a value or `const` open
  array alike:
  - A FUNCTION'S RESULT is a variable (`P(GI)`, `P(O.GetI)`, `PS(Copy(S,
    1, 1))`, `PC(UpCase(C))`, `PD(Sqrt(D))` compile).
  - A CAST to the element type is one when its operand is a variable that
    it keeps or narrows (`P(Integer(I))`, `PY(Byte(I))`, `PE(TE(I))`,
    `PC(Char(I))`) or a function's result of the cast's size
    (`P(Integer(GI))`); it is E2036 when it WIDENS a variable
    (`P(Integer(E))`, `P(Integer(Wd))` of a Word), changes a function's
    result's size (`PE(TE(GI))`, `PW(Word(GI))`, `PC(Char(GI))`), or casts
    an operator's or an intrinsic's value (`P(Integer(I * 2))`,
    `P(Integer(Succ(I)))`, `PE(TE(Ord(E)))`). `PB(Boolean(I))` is E2036
    too, though it narrows. A cast to another type is a variable of that
    type: `P(Cardinal(I))` is `E2010 'array of Integer' and 'Cardinal'`.
  - An INTRINSIC'S value is no variable. E2036 for `Succ` / `Pred` of an
    enumeration value (`PE(Succ(E))`), `Chr(I)`, `Swap(I)` and `Sqr` of an
    integer; every other one tried is E2010 naming the type dcc gives the
    value, which need not be the element's: `Succ` / `Pred` and `Abs` of
    an integer `Integer` - `Int64` for a 64-bit one (`PW(Succ(Wd))`,
    `PU(Abs(U))` of a Cardinal: `'array of Cardinal' and 'Integer'`;
    `PQ(Succ(Q))` of a UInt64: `'Int64'`) -, of a character its type
    (`'AnsiChar'`), of a Boolean `Boolean`; `Ord` always `Integer` (of an
    Int64 too); `Odd` `Boolean`; `Abs` / `Sqr` of a real `Double` (Win64,
    a Single or an Extended argument alike); `Round` / `Trunc` `Int64`;
    `Hi` / `Lo` `Integer`; `Length` of a string `Integer`, of a dynamic
    array and `High` of one `Int64` (Win64). An intrinsic dcc folds is a
    constant (`P(Low(AI))`, `P(SizeOf(I))`, `PE(High(TE))`: E2192).
  - Against a `var` / `out` open array a function's result of the element
    type is E2036 (`W(GI)`, `W(O.GetI)`, `WO(GI)`), and so is a cast of one
    (`W(Integer(GI))`); a property, an operator's or an intrinsic's value,
    a typed constant under `{$J-}` and a cast that changes a variable's
    size are E2197, as for a typed `var` parameter (`W(O.PI)`, `W(I + 1)`,
    `W(Succ(I))`, `WO(Abs(I))`, `W(KC)`, `W(Integer(E))`). A function's
    result of a dynamic array type is an array, no element: `W(GA)` for
    `GA: TArray<Integer>` compiles.

  "Exactly" holds for classes too, and for the single variable: a
  `TArray<TComponent>` or an `array[0..1] of TComponent` for `array of
  TObject` is `E2010 'array of TObject' and 'TArray<TComponent>'`, and so is
  a TComponent VARIABLE (`'array of TObject' and 'TComponent'`), a Byte
  variable for `array of Integer` (`'array of Integer' and 'Byte'`). A
  variable of an array type `T` is the single element of `array of T`:
  `Z(B)` for a `B: TBytes` and `Z(const A: array of TBytes)` gives
  `Length(A) = 1`. dcc64 37.0, 2026-11-02 (PasTree
  local/compl-c1c2-2026-11/fc, cases B1-B5, G1).
- ⚠️ *Inside the callee an open array is no dynamic array:* `SetLength(A, 2)`
  is `E2008 Incompatible types`, `D := A` into a `TArray<Integer>` is `E2010
  'TArray<Integer>' and 'array of Integer'`, passing it to a dynamic-array
  parameter `E2010`, to an `array of const` `E2010 'array of TVarRec' and
  'array of Integer'`, and `A := nil` (a `var` open array) `E2010`. A `const`
  open array's element is not assignable (`A[0] := 1` is `E2064`), a VALUE
  open array's is (the callee's copy). Passing it on to another `array of
  T` parameter works. dcc64 37.0, 2026-10-30 (spec audit g3,
  local/probe-park/spec-audit/g3 OpenArr.dpr, OpenOne.dpr, OpenOne2.dpr).
  The messages name the target first and the open array as `array of T`
  (`array of TVarRec` for `array of const`): `E2010 'TSA' and 'array of
  Integer'` into a static array, `'Integer' and ...`, `'Variant' and ...`,
  `'TArray<TVarRec>' and 'array of TVarRec'`; to a `var` parameter of a
  dynamic array type `E2033 ... TDA and array of Integer`; `Copy(A)` is
  E2008 like SetLength - with any arguments (`Copy(A, 0)`, `Copy(A, 0,
  1)`), of a value, `const`, `var` or `array of const` open array - but an
  `array of Char` / `array of AnsiChar` is a string to Copy (`Copy(AC, 1,
  1)` compiles; `Copy(AC)` is `E2035 Not enough actual parameters`, as for
  a string; dcc64 37.0, 2026-11-25, PasTree local/probe-park/sa7-params
  A2, B3). A STRING target takes an `array of Char` (`S :=
  AC` compiles), and `@A` is a pointer. Assigned to, a `var` open array
  takes nothing: another open array is `E2008`, `[]` `E2010 'array of
  Integer' and 'Set'`, `nil` `'array of Integer' and 'Pointer'`. dcc64
  37.0, 2026-11-20 (PasTree local/p P9).
- ⚠️ *A dynamic array is no argument for `array of const`:* `K(A)` for `A:
  TArray<string>` - or a `TStringDynArray`, its alias - is `E2010
  Incompatible types: 'array of TVarRec' and 'TArray<string>'`. So beside
  `J(const A: array of const)` declared first, `J(A)` calls `J(const A:
  array of string)`, and `string.Join(',', A)` calls TStringHelper's `array
  of string` overload, not the `array of const` one declared above it (nor
  the `IEnumerator<string>` / `IEnumerable<string>` ones). dcc64 37.0,
  2026-11-02 (PasTree local/compl-c1c2-2026-11/probe8, probe9).
  - Precisely, `array of const` takes what an `array of TVarRec` takes,
    and besides an open-array constructor of elements a TVarRec holds
    (below): a `TArray<TVarRec>` (`Length(A)` its length), an
    `array[0..1] of TVarRec`, a single TVarRec VARIABLE (one element) and
    an `array of const` parameter passed on compile; a `TArray<Integer>`, a
    `TArray<Variant>`, an `array[0..1] of string`, a string variable and an
    Integer variable are each `E2010 'array of TVarRec' and '...'`. A
    resolver may score `array of const` as an open array of System.TVarRec
    for every argument but a `[...]`, which 6.3.1 ranks element by element.
    dcc64 37.0, 2026-11-02 (PasTree local/compl-c1c2-2026-11/fc, cases
    A1-A10).
  - *What a constructor for `array of const` may hold:* an element of any
    type a TVarRec has a slot for - an integer of any size, a Char or an
    AnsiChar, a Boolean, a float, Comp or Currency, a string of any kind
    (ShortString and WideString too), a PChar or a PAnsiChar, a pointer
    (`@M` too), an object, a class reference (a class name), an interface,
    a Variant, a dynamic array, `nil`. An enumeration (a variable or a
    constant), a record, a set, a static array and a method (`O.Go`) are
    `E2150 Bad argument type in variable type array constructor`. dcc64
    37.0, 2026-11-02 (PasTree local/compl-c1c2-2026-11/fd, fd2 B5-B10, fd3
    K1-K16).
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
  dcc64 37.0, 2026-11-02 (PasTree local/compl-c1c2-2026-11/fd, fd2 G1-G15,
  P1-P9).

### 6.2.7 Untyped parameters

| | |
|---|---|
| **Introduced** | Pascal/Turbo |
| **Deprecated** | — |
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
  ⚠️ Probed further (dcc64 37.0, 2026-11-20, PasTree local/probe-park/sa2-decl
  M2-M8): the E2067 is reported once per parameter, wherever its names end
  without a `:` - at `)` (`(A)`, `(A, B)`, `(A: Integer; B)`), at `;` (`(A;
  B: Integer)`), in a procedural type alike (`procedure(A: Integer; B)`), or
  at a second name with no comma between (`(A B: Integer)`, `(constref X:
  Integer)`). That second name is read on as the list's next: it is declared
  with the type that follows, and nothing more is reported for the
  parameter.
- *The argument must be addressable, even for `const`:* against `procedure
  PCU(const X)` a numeric constant, `nil`, a real literal or an expression
  (`PCU(5)`, `PCU(K)` with `const K = 5`, `PCU(nil)`, `PCU(1.5)`, `PCU(I +
  1)`) are `E2036 Variable required`, while a STRING literal or string
  constant (`PCU('abc')`, `PCU(KS)`) compiles. Against `var X` a literal is
  `E2197 Constant object cannot be passed as var parameter`. dcc64 37.0,
  2026-10-30 (spec audit g3, local/probe-park/spec-audit/g3 Params.dpr,
  UntypedC.dpr). Against an untyped `var` everything that is no variable
  is E2197 - a function's result (`U(GI)`), a property (`U(O.PI)`), an
  operator (`U(I + 1)`) - as against a typed one (6.2.2: `V(nil)`,
  `PO(5)` for `out`, a typed constant under `{$J-}` `V(KC)`). dcc64 37.0,
  2026-11-20 (PasTree local/p P6).
- *In an overload set* an untyped parameter ranks just above the
  argument's Variant line, a value that is no variable puts an untyped
  `var` / `out` one out, and an untyped `const` one is E2036 after the
  choice (6.3.1, the parameter-modes bullet; dcc64 37.0, 2026-11-06).

---

## 6.3 Overloading

### 6.3.1 The `overload` directive

| | |
|---|---|
| **Introduced** | Delphi 4 |
| **Deprecated** | — |
| **Status** | ✅ Current |

Multiple routines may share a name if marked `overload` and distinguished by
parameter signature.

```pascal
function Area(R: TRect): Integer; overload;
function Area(C: TCircle): Double; overload;
```

**Semantics & parsing notes**

- `overload` is a **directive**. Resolution picks the best match by argument types
  (with implicit-conversion ranking); ambiguity is a compile error. No
  candidate is `E2250 There is no overloaded version of 'F' that can be
  called with these arguments`; a tie is `E2251 Ambiguous overloaded call to
  'S'` (`S(1, 1)` against `S(X: Single; Y: Integer)` and `S(X: Integer; Y:
  Single)`).
- ⚠️ *An overload set takes less than an assignment:* a lone value
  parameter of a routine that is NOT overloaded converts exactly as an
  assignment does (2.6.1), but a candidate of an overload set - even the
  only one - refuses three of those conversions: a typed pointer or a PChar
  to a class reference (`TClass`), a PChar to a ShortString, an interface to
  the untyped Pointer (`E2250`). dcc64 37.0, 2026-11-06
  (local/type-conv-2026-11/m2 Set A vs n8 Set L: 6 of 2,870 pairs).
- ⚠️ *A default can make two declarations collide only at the call:*
  `V(X: Integer; Y: Integer = 0); overload;` beside `V(X: Integer);
  overload;` declares cleanly, `V(1, 2)` calls the first, and `V(1)` is
  `E2251`. dcc64 37.0, 2026-10-30 (spec audit g3,
  local/probe-park/spec-audit/g3 OvAmb.dpr, OvAmb2.dpr).
- ⚠️ *Numeric ranking, observed* (dcc64 and dcc32 37.0, each pair tried in
  both declaration orders with the same result; the whole ranking, every
  pair of the numeric and string types, is the next bullet):

  | overloads | argument | chosen |
  |---|---|---|
  | `Integer` / `Double` | `5`, an Integer, a Byte | Integer |
  | `Integer` / `Double` | `1.5` | Double |
  | `Byte` / `Word` | `5` | Byte |
  | `Byte` / `Word` | `300`, an Integer | Word |
  | `ShortInt` / `Byte` | `5`, `-5` | ShortInt |
  | `ShortInt` / `Byte` | `200`, an Integer | Byte |
  | `SmallInt` / `Word` | `5`, `-5`, a Byte | SmallInt |
  | `SmallInt` / `Word` | an Integer | Word |
  | `ShortInt` / `Word` | a Byte | Word |
  | `Int64` / `Cardinal` | an Integer | Int64 |
  | `Int64` / `Cardinal` | a Byte, a Word | Cardinal |
  | `Integer` / `Int64` | `5`, a Byte | Integer |
  | `Integer` / `Int64` | `5000000000` | Int64 |
  | `Int64` / `Double` | an Integer | Int64 |
  | `Int64` / `Double` | a Currency | Double |
  | `Single` / `Double` | `1.5`, an Int64 | Double |
  | `Single` / `Double` | an Integer, a Single | Single |
  | `Double` / `Extended` | `1.5` | Extended |
  | `Double` / `Extended` | an Integer | Double |
  | `Single` / `Extended` | an Integer, a Single | Single |
  | `Int64` / `Double` / `Single` | an Integer, a Word | Int64 |
  | `Integer` / `Variant` | `'x'`, `1.5` | Variant |
  | `TObject` / `TB` | a `TDD` (`TDD < TD < TB`) | TB |
  | `TObject` / `Pointer` | `nil` | Pointer |
  | `string` / `AnsiString` | an AnsiString | AnsiString |
  | `string` / `AnsiString` | `'abc'` | string |
  | `string` / `PChar` | `'abc'` | string |

  A real literal ranks as `Extended` (it takes `Extended` over `Double` on
  dcc64 as on dcc32). dcc64 / dcc32 37.0, 2026-10-30
  (spec audit g3, local/probe-park/spec-audit/g3 OvRank.dpr, OvRank2.dpr,
  OvAmb2.dpr).
- ⚠️ *Numbers, Variant and strings: the whole ranking, measured.* Every pair
  of the 14 types ShortInt, Byte, SmallInt, Word, Integer, Cardinal, Int64,
  UInt64, Single, Double, Extended, Currency, Comp, Variant and of the 11
  kinds string, AnsiString, WideString, ShortString, RawByteString,
  UTF8String, PChar, PAnsiChar, Char, AnsiChar, Variant, each pair declared
  in both orders, called with variables, literals, true and typed
  constants, casts and operators: no choice depends on the declaration
  order, and each argument's choices form one ranking (a tie is E2251). The
  rankings, best first (`=` a tie):
  - *an integer variable of 32 bits or less:* its own type; the integers
    that hold every value of it, and the 64-bit ones, by width, signed
    first at one width; Single = Currency = Comp; Double; Extended;
    Variant; then the integers that do not hold it, widest first, unsigned
    first at one width. A Byte takes SmallInt over Word over Integer; a
    ShortInt takes UInt64 over Single and Cardinal only after Variant; an
    Integer takes Single over Double.
  - *a 64-bit integer variable:* its own type; Comp; Variant; Extended =
    Currency; Double; Single; the other integers, widest first.
  - *a real variable:* its own type; the wider reals; Variant; the
    narrower ones - Single: Double, Extended, Variant, Currency = Comp;
    Double: Extended, Variant, Single = Currency = Comp; Extended: Variant,
    Double = Currency = Comp, Single; Currency: Variant, Extended = Comp,
    Double, Single; Comp: Variant, Extended = Currency, Double, Single.
    Currency and Comp do not take part in a strict order with the IEEE
    reals: for `5`, Single beats Double, yet Currency ties with both - no
    single number per type reproduces that; code that compiles never meets
    such a pair.
  - *a Variant:* Extended = Currency = Comp, Double, Single, UInt64, Int64,
    Cardinal, Integer, Word, SmallInt, Byte, ShortInt; WideString, string,
    the Ansi kinds, ShortString. A numeric parameter beside a string one is
    E2251 for a Variant argument.
  - *an integer CONSTANT* (a literal, a true constant) has no type of its
    own here: the integers holding its value in the order ShortInt, Byte,
    SmallInt, Word, Integer, Cardinal, Int64, UInt64; then the reals and
    Variant as for a 32-bit variable when the value lies in -2^31 ..
    2^32 - 1, else as for a 64-bit one; then the integers that do not hold
    it, widest first (Integer, Cardinal and Int64 compile with W1012, the
    narrower ones are E1012). `F(5)` takes F(ShortInt) over F(Byte) over
    F(Integer); `F(300)` F(SmallInt) over F(Word); `F(5000000000)`
    F(Int64) over F(UInt64) over F(Comp) over F(Double).
  - *a cast constant* (`Byte(5)`, `Int64(5)`): its type first, then the
    other integers by the value, then the reals and Variant by the size of
    the cast's type - `Int64(5)` takes ShortInt after Int64 and Comp
    before Single.
  - *an integer SUBRANGE value* (a variable of `1..10`, `-5..5`,
    `0..1000`) ranks by its RANGE as a constant ranks by its value: the
    integers holding the whole range in the order ShortInt, Byte,
    SmallInt, Word, Integer, Cardinal, Int64, UInt64 (UInt64 holds what
    Int64 holds, as for a signed variable); the reals and Variant as for a
    32-bit variable; an untyped parameter; a record's `Implicit`; then the
    integers not holding it, widest first. `1..10` takes ShortInt over
    Byte over SmallInt and an untyped `const` over Variant; `-5..5` takes
    UInt64 over Single, and Cardinal over Word over Byte only after
    Variant and `Implicit(A: Integer)`; `0..1000` takes SmallInt over
    Word, Byte over ShortInt last.
  - *a SUBRANGE parameter* ranks with the integers of its size (1, 2, 4 or
    8 bytes): one holding the argument's range (a constant's value) just
    above the best integer of its size that holds it, one not holding it
    just below the worst integer of its size that does not. A Byte takes
    its own type, `0..255`, `0..1000`, SmallInt, Word, ...; an Integer
    Cardinal, Word, SmallInt, `0..1000`, Byte = `0..255` (one range, a
    tie), ShortInt, `1..10`, `-5..5`, all lossy; `5` takes `-5..5` over
    `1..10` over ShortInt over Byte over `0..1000` over SmallInt.
  - *an enumeration or character subrange:* an enumeration value goes to
    its enumeration and to a subrange holding its range as a conversion
    that loses nothing, above an untyped parameter (`F(SE)` for an
    `e1..e2` value takes F(TE) over F(const A)); to a narrower subrange of
    its enumeration below Variant (`F(E)` takes F(Variant) over F(TESub)).
    A `'a'..'z'` value is a Char (strings as for a Char, no AnsiChar), and
    a `'a'..'z'` parameter takes a Char above every string (F(TSubC) over
    F(string)).
  - *a real literal* ranks as an Extended; a *true constant* whose value
    Currency holds exactly (`const K = 1.5`, `0.1`, `-2.5`, `2.0`; not
    `1.23456`, `1e30`) ranks as a Currency, on dcc32 as on dcc64 although
    dcc32 infers an Extended for it (3.1.3): `F(K)` takes F(Currency) over
    F(Extended), `F(1.5)` the reverse.
  - *an integer operator over variables* is ranked by the anonymous
    subrange dcc computes it in (4.2.1), as a subrange value is by its
    range: `+ - * div mod` and a sign over operands all inside Integer's
    range are `0..High(Integer)` when no operand can be negative and the
    operator is not `-`, `shl` / `shr` when the left operand cannot be (`B
    + B`, `B * 2`, `Su + 1`, `W shr 1`, `B div B2` take Integer, then
    Cardinal over Int64), Integer otherwise
    (`W - W`, `-B`, `B + I`: Int64 over Cardinal, as an Integer variable);
    `and` / `or` / `xor` are the HULL of their operands' ranges - a
    constant's is its value, a nested operator's the range read here -
    ranked by that range (`B and 300`, `S510 and S510` of a `0..510`, `Su
    and S510`: SmallInt over Word over Integer over Cardinal; `B and Su`,
    `X128 and 5`: as a Byte; `W and Su`: as a Word; `B and -1`, `SN and B`
    of a `-255..255`: as a SmallInt), but a hull inside `0..127` ranks as
    a ShortInt (`Su and Su2` of two `0..9`, `Su and 5`, `X100 and X100` of
    a `0..100`: ShortInt, SmallInt, Integer, Int64, then the unsigned
    ones) - though `var X :=` infers such an operator otherwise (4.2.1). No
    choice depends on the declaration order or the operands' order but
    `-1 and B`, which ranks as an Integer where `B and -1` ranks as a
    SmallInt. *Evidence:* dcc64 37.0, 2026-11-13, runtime output of
    PasTree's local/cov-exprs-2026-11 m1-m6: 117 operator arguments over
    Byte, Word, ShortInt, SmallInt, Integer, Cardinal and eleven subranges
    (`0..9` to `0..3000000000`, `-5..5`, `-255..255`) against every
    ordered pair of the eight integer types (6,552 calls). `CU * 2` of
    a Currency takes Extended over Currency, though `var X := CU * 2`
    infers a Currency and `F(CU * CU)` takes the Currency one.
  - *a Unicode string value* (string, WideString): its own type; string
    over WideString; Variant; AnsiString = UTF8String = RawByteString;
    ShortString. *A Char variable:* Char; then as a string.
  - *an Ansi string value:* AnsiString: UTF8String = RawByteString, string,
    WideString, Variant, ShortString; UTF8String: AnsiString =
    RawByteString, then the same; RawByteString: UTF8String, AnsiString,
    then the same; ShortString: UTF8String = RawByteString, AnsiString,
    string, WideString, Variant; AnsiChar: UTF8String = RawByteString,
    AnsiString, ShortString, string, WideString, Variant.
  - *PChar:* string, WideString, the Ansi kinds, ShortString; *PAnsiChar:*
    UTF8String = RawByteString, AnsiString, string, WideString, ShortString.
  - *a string literal or string constant* (`'abc'`, `''`, `#13#10`):
    string, WideString, PChar, Variant, PAnsiChar, the Ansi kinds,
    ShortString; *a one-character one* (`'a'`, `#0`): Char, string,
    WideString, AnsiChar = PChar, Variant, PAnsiChar, the Ansi kinds,
    ShortString.
  - *refused:* a Char and an AnsiChar variable never convert into each
    other; a PChar or PAnsiChar parameter takes no string variable; a
    Variant takes no PChar or PAnsiChar. In an overload SET a ShortString
    parameter refuses a PChar (E2250 beside AnsiChar, Char, Variant or
    PAnsiChar), though a lone ShortString parameter takes one.
  - *ShortString parameters:* `var X: ShortString` is an OPEN string
    (`{$P+}`, the default, read at the token after the parameter's type;
    6.2.2, 1.3.1 - under `{$P-}` it takes a ShortString alone, and a
    `string[10]` goes to a `const S: string` beside it): it takes a variable of any short string
    type - a `string[10]` above every conversion and below its own type
    `string[10]` - and a ShortString variable below the value, `const` and
    `out` ShortString candidates, which take it exactly (`var X:
    ShortString` beside `X: ShortString` compiles; 6.2.2's E2004 does not
    fire). An `out X: ShortString` takes no `string[10]`, a `var X:
    string[10]` no ShortString (E2250). A ShortString for a `string[10]`
    parameter may lose characters: it ranks below the other string kinds,
    Variant and an untyped parameter. A PAnsiChar - unlike a PChar - does
    reach a ShortString parameter in an overload set.
  - *the target:* dcc32 ranks alike except where its 10-byte Extended
    counts: a Currency or Comp takes Extended over Variant, and a Variant
    or a 64-bit integer Extended over Currency.
  - *Evidence:* dcc64 and dcc32 37.0, 2026-11-05, runtime output of PasTree's
    local/type-conv-2026-11/n1 (N1Fam.pas): 12,194 numeric and 2,530 string
    calls per compiler, 306 Variant calls across the two families, 2,366
    named and literal real constants, 1,191 calls of a lone parameter.
- *Character arrays and cast-typed character constants among string
  overloads.* A static array of characters goes to the string of its OWN
  character: beside `UpperCase(const S: string)` and System.AnsiStrings'
  `UpperCase(const S: AnsiString)` an `array[0..N] of Char` takes the
  `string` one (so do `Trim`, `ExcludeTrailingPathDelimiter`, `StrPas`), an
  array of `AnsiChar` the AnsiString one. A character constant typed by a
  cast - `AnsiChar('/')`, a constant declared so - takes the overload of its
  own type when nothing else decides (`G(KAC)` for `G(C: AnsiChar)` beside
  `G(C: Char)`), but another argument outvotes it: `F(U, KAC)` for a
  `string` U takes `F(const A: string; C: Char)` over `F(const A:
  AnsiString; C: AnsiChar)`, with two such constants too - it fits either
  character type as a literal does. (Seen through the conversions of the
  chosen overload, 7.3.2.) dcc64 and dcc32 37.0, 2026-11-28 (PasTree local/warnings/probe-b3 r02, r03, c01).
- ⚠️ Overload resolution interacts with **default parameters** and **distinct type
  aliases** (ch.02) — both can change which candidate wins.
- ⚠️ *One type under two predefined names is an EXACT match, not a merely
  compatible one.* `Integer` / `LongInt`, `Cardinal` / `LongWord`, `Char` /
  `WideChar`, `string` / `UnicodeString`, `PChar` / `PWideChar`, and
  `NativeInt` / `NativeUInt` with the integer of the target's pointer size
  (`Integer` / `Cardinal` on 32-bit, `Int64` / `UInt64` on 64-bit) are each
  one type. An argument spelled with one name picks the overload whose
  parameter is spelled with the other over a merely assignable sibling, in
  either declaration order: with `F(C: AnsiChar)` declared before
  `F(C: WideChar)`, `F(C)` for `C: Char` calls the WideChar one; `G(S)` for
  `S: string` the `UnicodeString` one beside `AnsiString`; `H(I)` for an
  Integer the `LongInt` one beside `Int64`; `P(PC)` for a PChar the PWideChar
  one; on Win64 `K(N)` for a NativeInt the `Int64` one beside `Integer` (on
  Win32 the `Integer` one). The RTL declares the 1-byte overload first in
  the common cases - `UpCase`, `Pos`, `CharInSet`, `StrLen`, `StrPas` - so a
  resolver that compares the names binds nearly every such call of a Unicode
  code base to the Ansi overload. A generic instantiated over the same
  arguments is one type wherever it is written: `TPairR<Integer, Integer>`
  in two units passes to a parameter of that type, beside an `Integer`
  overload.
- ⚠️ *A one-character literal is a `Char` constant:* 'a' (`#$41`, `Chr(65)`)
  takes `F(C: WideChar)` over `F(C: AnsiChar)`, and `F(const S: string)`
  over `F(C: AnsiChar)`, in either order - the Char parameter fits it best,
  a string parameter next, AnsiChar least. It stays one in parentheses and
  as both branches of an inline `if`: with `P(C: Char)` and `P(const S:
  string)`, `P(('x'))` and `P(if B then 'a' else 'b')` call the Char one.
  Adjacent pieces are ONE literal of their joint length (B.6.1): `P(#13#10)`
  and `P('a'#0)` call the string one.
- *A weak alias is its target's own type (2.5.1) here too:* with `TId =
  Integer`, `F(I)` for an Integer calls `F(A: TId)` beside `F(A: Int64)`;
  with `TMyRc = TRc`, an argument of type TMyRc calls `R(const A: TRc)`
  beside `R(const A: TPt)`. An argument spelled with the alias, or a
  parameter spelled with it, is an exact match, not a merely assignable one.
  An alias of an INSTANTIATION is that instantiation (16.3.1) and matches
  the same way, whichever overload is declared first: with `TCustListC =
  TList<TCust>` and `RPick(const S: string): TObj` declared before
  `RPick(const L: TList<TCust>): TCust`, `RPick(LC)` for `LC: TCustListC`,
  `RPick(TCustListC(nil))` and `RPick(LA)` for `LA` of a used unit's
  `TCustList = TList<TCust>` each call the TList one, as `RPick(LD)` for
  `LD: TList<TCust>` does; so does a used unit's family declared in that
  order. dcc64 37.0, 2026-11-02 (PasTree local/compl-c1c2-2026-11/probe4:
  `.created`, a field of TCust that TObj lacks, compiles after each call).
  An alias that a generic declares of an instantiation over its own
  parameter is closed over the instance it is read through: with `TItems =
  TArray<T>` in `TFbGen<T>`, `FbArr(G.Items)` for `G: TFbGen<TFbCust>` calls
  `FbArr(const A: TArray<TFbCust>)` beside `FbArr(const A: TArray<Integer>)`
  declared first. dcc64 37.0, 2026-11-02 (local/compl-c1c2-2026-11/probe6).
- ⚠️ *A procedural VALUE rejects a non-procedural parameter.* An
  anonymous-method literal and a procedure designator - `Noop`, a method
  `DoIt`, a generic method instantiated in place (`DoIt<Integer>`) - are
  values of procedural type and nothing else, so `Make(1, procedure begin
  end)` and `Make(1, Noop)` call `Make(A: Integer; P: TMyProc)` beside
  `Make(A: Integer; B: Boolean = False)`, and `Take(DoIt<Integer>)` calls
  `Take(P: TProcM)` (`procedure of object`) beside `Take(A: Integer; B:
  Boolean = False)`. A Variant parameter is no exception (`E2250` for `F(G0)`
  and `F(procedure begin end)` against F(Variant); local/type-conv-2026-11/n5
  Set A). A FUNCTION designator is different: in a value position it may be
  called (6.6.1), so it rejects nothing by itself - unless it has a
  parameter the caller must supply (`E2035`; the procedural-types bullet
  below).
- *A type qualifier does not filter the candidates - it judges the winner.*
  With a private `function Enter(Timeout: Integer)` and a public `class
  function Enter(Timeout: Int64)`, `TGen<Integer>.Enter(I)` for an Integer
  picks the instance overload (the exact match) and then fails, `E2076 This
  form of method call only allowed for class methods or constructor`
  (local/probe-b32 P3). So in code that compiles, a call through a type
  name - an instantiation `TGen<Integer>` as much as `TMonitor` - always
  lands on a class method or a constructor, and a resolver that cannot
  tell the arguments' types apart may drop the instance overloads of such a
  call: `TGen<Integer>.Enter(A)` with `A` of a generic parameter type calls
  `class function Enter(const AObject: TObject)` beside the private
  instance `Enter(Timeout: Cardinal)`.
- *Evidence (the bullets above from "It stays one"):* dcc64 37.0,
  2026-10-12, runtime output of PasTree's local/probe-b32 P1.dpr, the
  E2076 of P3.dpr, and T2.dpr (the generic-parameter argument) compiling.
- ⚠️ *An enumeration and another scalar never convert into each other, so
  such a candidate is OUT, not a weak fit.* `Seek(0, soCurrent)` against
  TStream's `Seek(Offset: Longint; Origin: Word)` and `Seek(const Offset:
  Int64; Origin: TSeekOrigin)` calls the TSeekOrigin one although the 0 is
  an exact Longint: the enum argument cannot reach the Word. The same holds
  for an integer, Boolean, Char or float argument against an enumeration
  parameter.
- *Evidence:* dcc32 and dcc64 37.0, 2026-10-12, runtime output of PasTree's
  local/probe-b31 O1.dpr (the names, the native pair on both targets, the
  generic record across units), O2.dpr (the literal) and O3.dpr (the
  enumeration).
- ⚠️ *A number, a Boolean, a character or an enumeration value never reaches
  a record parameter but through the record's conversion operator*, so a
  candidate wanting one is OUT however well its other parameters fit.
  `TextToFloat(PChar(S), E, fvExtended)` against SysUtils' `(Buffer:
  PWideChar; var Value; ValueType: TFloatValue)` and `(const S: string; var
  Value: Extended; const AFormatSettings: TFormatSettings)` calls the first,
  in either declaration order, although the second ranks the Extended
  variable exact against an untyped `var` and the PChar's conversion to
  string well. A string is not in the rule: a string constant converts to
  TGUID. dcc64 37.0, 2026-11-05 (PasTree local/type-conv-2026-11/n1, the
  corpus gate's TextToFloat call). Nor does a class instance, a pointer, a
  set or an interface VARIABLE reach a record without an `Implicit` that
  takes it (E2010 for each as a lone parameter; beside an overload that
  takes it, that one is chosen): `LBalloon.ShowHint(Self)` in a control
  calls TBalloonHint's ShowHint(Control: TControl), not the TPoint or TRect
  overload declared before it; `CalculatePopupWindowPosition(@P, @S, ...)`
  the PPoint / PSize overload. An interface TYPE NAME is not in the rule
  either: it converts to TGUID (`Supports(X, IFoo)`). dcc64 37.0,
  2026-11-05 (local/type-conv-2026-11/n2, P2.dpr and the corpus gate).
- ⚠️ *A user conversion (`class operator Implicit`, 9.3.1) ranks BETWEEN the
  built-in ones, at the line Variant draws.* Every row of the ranking above
  splits at Variant: what ranks above it keeps every value (an Integer to
  Int64, UInt64 or a real; a Byte to any wider integer or real; a string to
  WideString), what ranks below loses some (the narrower integers and
  Cardinal for an Integer; every real but Comp for an Int64; Double for an
  Extended or a real literal; the Ansi kinds for a Unicode string, a string
  literal or a one-character one; for a PChar or PAnsiChar, which Variant
  refuses, the kinds below WideString). Against that line, in this order:
  1. a built-in conversion that loses nothing - and one the ranking does not
     cover: a class to its ancestor, nil to a class or a pointer - wins over
     any user conversion: an Integer takes F(Double), F(Int64) and
     F(Variant) over F(TRi) with `Implicit(A: Integer): TRi`; a
     TMemoryStream F(TStream) over F(TRo) with `Implicit(A: TObject)`;
  2. a user conversion whose BUILT-IN PART loses nothing - the argument to
     the operator's parameter, or on the result side the operator's result
     to the parameter - wins over a lossy built-in one: an Integer takes
     F(TRi) over F(Byte) and F(ShortInt); a Byte F(TRb) (`Implicit(A:
     Byte)`) over F(ShortInt); an Int64 F(TRv) (`Implicit(const A:
     Variant)`) over F(Double) and F(Integer); a Variant F(TRv) over
     F(Double), F(Byte) and F(string); `'abc'` F(TRv) over F(AnsiString);
     `300` F(TRi) over F(Byte);
  3. a lossy built-in conversion wins over a user one through a lossy part:
     an Integer takes F(ShortInt) over F(TRb), an Int64 F(Byte) over F(TRi).

  Two user conversions through DIFFERENT operators compare by the level of
  their built-in part alone: the argument's own type (an integer constant:
  any integer of 32 bits or less that holds it); then the lossless
  conversions - the integers and the reals one level, an Ansi string's
  Ansi kinds above the Unicode ones, an AnsiChar's Ansi kinds, then
  ShortString, then the Unicode ones, a one-character literal's string and
  WideString above PChar and AnsiChar; then Variant; then every lossy one
  alike. A Byte for F(TRb) or F(TRi) takes TRb, for F(TRi) or F(TRd)
  (`Implicit(A: Double)`) is E2251; `5` for F(TRb) or F(TRi) is E2251, for
  F(TRi) or F(TRd) takes TRi; an Int64 for F(TRi) or F(TRd) is E2251, for
  F(TRv) or F(TRd) takes TRv; an AnsiString for F(TRs) (`string`) or
  F(TRu) (`UTF8String`) takes TRu. Through ONE operator the result's
  conversions rank as for a variable of the result's type: a record with
  `Implicit(A: R): Integer` takes F(Byte) over F(ShortInt), F(Int64) over
  F(Double), F(Integer) over F(Variant). With `Implicit(A: R): Integer`
  and `Implicit(A: R): string` it takes F(string) over F(Int64) (the exact
  result over a widened one), F(Integer) or F(string) is E2251, and a lone
  F(Variant) is E2250 (both results reach it). Among one record's own
  operators the argument picks as in a call: `Implicit(A: Integer)` and
  `Implicit(A: Double)` take an Int64 and a Variant through the Double one,
  a Byte through the Integer one. Two operators that both take the
  argument exactly are E2251: TB's `Implicit(A: TA): TB` against TC's
  `Implicit(A: TA): TC`, or TA's `Implicit(A: TA): TB` against TC's
  `Implicit(A: TA): TC`, for F(TB) / F(TC). No choice depends on the
  declaration order.
  The line weighs across a call's arguments too, for built-in conversions
  alone: a lossy conversion of one argument costs a candidate more than a
  lossless conversion of another where its rival is exact. `EnsureRange(S,
  -C.Height, 0)` for a Single S and a Single property (`-` makes it an
  Extended) calls the Extended overload over the Single one; `Add(LDate,
  0)` for an Int64 LDate calls `Add(const AArgument,
  AValue: Variant; ...)` over `Add(const AArgument, AValue: Double)`
  (dcc64 and dcc32 37.0, local/type-conv-2026-11/n2 P1.dpr, P4.dpr).
  *Evidence:* dcc64 37.0, 2026-11-05, runtime output of PasTree's
  local/type-conv-2026-11/n2: a record from the argument's own kind against
  each of the 24 numeric and string kinds (Set U, 1,440 calls), two
  records each from one kind (Set V, 16,560), a record from any kind
  against a built-in parameter of any other (Set W, 33,120: all but 74 as
  stated - those 74 the ShortString-refuses-PChar quirk above), and the
  structural cases (Sets X, Z: 1,982).
  *Implementation note (PasTree):* the line is `ConvThreshold`, the levels
  `CConvUserLevels` (generated from Set V), the tiers `CRankLossless` /
  `CRankUser` / `CRankLossy` (PasTree.Sema.Types).
- ⚠️ *Classes, interfaces and nil: what converts, and the ranking.* Each of
  these is a built-in conversion that loses nothing (tier 1 of the bullet
  above: it wins over every user conversion of the same value); among
  themselves, best first (`=` a tie, E2251):
  - *a class instance* goes to its own class; to its ancestors, the NEARER
    first (TObject last: with `T3 < T2 < T1 < TInterfacedObject`, an
    argument of T3 takes F(T2) over F(T1) over F(TObject)); then to the
    interfaces it implements - every class beats every interface, TObject
    included (`F(TObject)` over `F(IB)` for a T1 that lists IB) - an
    interface over its own ancestor (IB over IA over IInterface), two
    unrelated ones `=` however far up their classes list them (T4 lists IA,
    T2 lists IX: IA = IX for a T4); then to the untyped Pointer. It
    reaches an interface only when its class or an ancestor class LISTS
    that interface - not the listed one's ancestors (14.2.1): a T1 that
    lists IB is E2250 for F(IA), a class listing IA on a TObject base is
    E2250 for F(IInterface). It never reaches an unrelated class, a typed
    pointer (`PGUID`), Variant, TGUID or a class reference (TClass).
  - *an interface* goes to its own type; to its ancestors, the nearer first
    (an IC takes IB over IA over IInterface); then Variant = OleVariant. It
    never reaches a class (not even TObject), a pointer, a descendant or an
    unrelated interface, TGUID.
  - *an interface TYPE NAME* (`Supports(X, IFoo)`) is its GUID: it goes to
    TGUID, and through TGUID to a record whose `Implicit` takes one
    (TGUID over that), to nothing else - not to the interface itself, an
    ancestor, Pointer, string or Variant. A name of an interface with no GUID
    is `E2232 Interface 'INg' has no interface identification` in ANY
    argument position, whatever the parameter - even beside an overload
    taking TObject.
  - *nil* goes to Pointer; a typed pointer (PChar = PByte = PGUID); a plain
    or `of object` procedural type (=); a class, the deeper first (T1 over
    TInterfacedObject over TObject; two off one chain `=`); an interface or
    a `reference to` type (one), the deeper first (IA over IInterface, IA =
    TProcRef = IX); a class reference; a dynamic array (TBytes = TIntDyn).
    It never reaches Variant, OleVariant, a string or TGUID, nor a record
    but through an `Implicit` from a pointer, a class or an interface (a
    record whose `Implicit` takes a TGUID is E2250).
  - *an untyped Pointer variable* goes to Pointer; a typed pointer (=); a
    plain procedural type; a class - the deeper first, TClass between
    TObject and its descendants; it reaches no interface, no method pointer
    or `reference to` type.
  - *through `Implicit`* (9.3.1) the built-in part ranks as a level of its
    own: a class to its ancestor and a class to an interface are one level
    (`Implicit(A: TObject)` = `Implicit(A: IInterface)` for a T1), a class to
    Pointer below them; an interface to itself above an interface to its
    ancestor; nil to Pointer above nil to a class above nil to an interface
    (TRp over TRo over TRa = TRu). The built-in route always wins: a T1
    takes F(Pointer) over F(TRo).
  - *observed, not derived:* an instance of a GENERIC interface ranks
    unlike an ordinary one - for a TG listing IG<Integer>, F(IG<Integer>)
    = F(IInterface) and = F(TObject); for nil F(IG<Integer>) =
    F(IInterface). A strong alias `type IA` is a new interface whose
    ancestor is IA's ancestor: an IA variable does not reach it, and it does
    not reach IA.
  - *a heritage list must start with a class:* `TAOnly = class(IA)` is
    `E2021 Class type required`, so the first item of a class's list is its
    ancestor and the rest its interfaces.
  No choice depends on the declaration order. *Evidence:* dcc64 37.0,
  2026-11-06, runtime output of PasTree's local/type-conv-2026-11/n3: 24
  arguments against 27 parameter types alone (Set A, 648 calls), every pair
  of the types each takes in both orders (Set B, 1,502), nil, pointers,
  procedural types, dynamic arrays, generic interfaces, aliases and
  `implements` delegation (Sets C and D, 198 + 352).
  *Implementation note (PasTree):* `TSemaRefConv`, `RefConvRank`,
  `RefUserRank` (PasTree.Sema.Types); two unrelated interfaces, or two
  classes off one chain, rank by depth there - a tie in dcc, so no code
  that compiles meets the pair.
- ⚠️ *Sets: what converts, and the ranking.* A set parameter takes a set,
  a set constructor `[...]` (`[]` included) or a true constant whose value
  is one (`const KS = [e1, e2]`) - nothing else: no number, character,
  string, enumeration value, Variant, pointer, `nil`, array or class (E2250
  for each). A set goes nowhere else either: not to Variant, OleVariant, an
  array of any kind, TObject, IInterface, a number or a class reference -
  only to a set, to a record through an `Implicit` that takes it, and as the
  element of an open array of its own type (`array of TSE` takes a TSE). A
  `[...]` never reaches Variant either (E2250, `[]` included).
  - *Two set types meet* when their base types are of one ordinal family:
    the integers (`set of Byte`, `set of 0..5`, `set of 10..20`), the
    characters (`set of Char`, `set of AnsiChar`, `set of 'a'..'z'` - a set
    of Char is a set of AnsiChar, 2.4.1), Boolean, or ONE enumeration with
    its subranges and distinct copies (`set of TE`, `set of TESub` for `TESub
    = e1..e3`, `set of TEd` for `TEd = type TE`, a second `TSE2 = set of TE`,
    a distinct `type TSE`, an anonymous `set of TE`; System.Math passes a
    TArithmeticExceptionMask for a TFPUExceptionMask, `set of TFPUException`
    with `TFPUException = type TArithmeticException`).
    Sets of two enumerations do not meet (`set of TF` for a `set of TE`
    parameter is E2250), nor an integer set and a character set. The base's
    range does not matter: a `set of 0..5` value goes to `set of 10..20`.
  - *A set VALUE* (a variable, a typed constant, a function result, an
    expression) takes the overload of its own type (an alias is its own type)
    over any other that meets it, and every other that meets it is one
    conversion of one rank: a TSE2 for TSE / TSESub / TSEd is E2251, a
    `set of 0..5` for `set of Byte` / `set of 10..20` too, a `set of Char`
    for `set of AnsiChar` / `set of 'a'..'z'` too. Any of them beats a record
    through `Implicit` (a TSE2 takes F(TSE) over F(TRs) whose `Implicit`
    takes TSE).
  - *A `[...]` has no type of its own*: every set it fits ranks the same, so
    two sets of one family are always E2251 for it (`[e1]` for TSE /
    TSESub, `[5]` for `set of Byte` / `set of 0..5`, `['a']` for `set of
    Char` / `set of AnsiChar`, `[]` for ANY two sets, even of two
    enumerations). An element of another family puts the set out (`[f0]`
    takes F(TSF) beside F(TSE), `[5]` F(TSB) beside F(TSE)), and so does an
    integer constant outside 0..255 for an integer set (`[B, 300]` takes
    `array of Integer` beside `set of Byte`; alone, `[300]` for `set of Byte`
    is `E1012 Constant expression violates subrange bounds`). Any other
    constant outside the base's range is taken (`[5]` for `set of 10..20`,
    `[e0]` for `set of TESub`, `[#$100]` for `set of Char`).
  - *A `[...]` for a record* reaches it only through a `class operator
    Implicit` from a set type its elements fit (`[e1]` and `[]` for TRset
    = `Implicit(const A: TSE)`; `[1]` does not), as a user conversion: a
    set type, a dynamic array, an open array and an untyped `const`
    parameter each take the brackets over it. No `[...]` reaches TGUID, a
    record without such an operator, a record through an `Implicit` from a
    dynamic or a static array, or a static array (E2250).
  - *Against an array or `array of const`* (the open-array rows above), a
    `[...]` for a set ranks by its WORST element, read against the set's
    base type:
    - a value of the base type itself (a Byte variable for `set of Byte`, a
      TE variable for `set of TE`, an AnsiChar for any set of characters, a
      Boolean variable for `set of Boolean`) is exact: above `array of
      const` (`[B]` takes `set of Byte`, `[AC]` `set of Char`, `[BB]` `set
      of Boolean` over it), level with the open array and the dynamic array
      of that type (`[B]` for `set of Byte` / `array of Byte` and `set of
      Byte` / TArray<Byte> is E2251; `[E]` for TSE / `array of TE`, TSE /
      TArray<TE> too);
    - an integer or character constant the base's range holds, True, an
      enumeration value of the base type: below `array of const` and the
      open array of that type, above the dynamic array's exact constant
      (`[5]` takes `array of const` and `array of Byte` over `set of Byte`,
      `set of Byte` and `set of 0..5` over TArray<Byte>; `[True]` `array of
      Boolean` over `set of Boolean` over TArray<Boolean>; `['a']` `set of
      AnsiChar` over TArray<AnsiChar>);
    - anything else is a conversion: a wider or narrower variable (an
      Integer or a Word for `set of Byte`, a Byte for `set of 0..5`, a Char
      for `set of Char`, a TESub for `set of TE`, a TE value for `set of
      TESub`) or a constant outside the base's range (`[15]` for `set of
      0..5`). A set's widening ranks below the open array's and above the
      dynamic array's (`[ES]` takes `array of TE` over `set of TE` over
      TArray<TE>), its narrowing below the dynamic array's and above the
      open array's (`[I]` takes TArray<Byte> over `set of Byte` over `array
      of Byte`), and a constant outside the range below the dynamic array's
      exact constant (`[15]` takes TArray<Byte> over `set of 0..5`).
    Because a `[...]` ranks the same for every set it fits, the order is not
    one scale: `[B]` for `set of Byte` / `set of 0..5` is E2251, though the
    first ranks above TArray<Integer> and the second below it.
  - *A range* in the brackets (`[e1..e3]`, `['a'..'z']`) or parentheses
    around them (`([e1])`) make a set constructor no array takes; a true
    constant holding a `[...]` is a set too - `KS`, `KB = [1, 2]`, `KE = []`
    reach no open array, dynamic array or `array of const`. A `[...]` (or
    such a constant) beats a record through `Implicit` for every set it fits,
    `[]` too; to a `var` set parameter only the identical type goes (an alias
    included), E2033 otherwise.
  - *The type of a set expression* (4.6) is its operands' when they are of
    one type; of two set types it is the one whose base holds the other's
    (`vS05 * vSB` is a `set of Byte`, `vSESub + vSE` a TSE), the LEFT one
    when the bases are equal (`vSE * vSE2` a TSE, `vSE2 * vSE` a TSE2, `vSC +
    vSAC` a `set of Char`), and a new anonymous set when neither holds the
    other (`vS05 + vS1020` is E2251 for `set of 0..5` / `set of 10..20`); a
    `[...]` on the left gives the anonymous set too (`[e1] + vSE` is E2251
    for TSE / TSESub, `vSE + [e1]` takes TSE).
  - *observed, not derived:* beside `array of AnsiChar`, `[C]` for a Char C
    is E2250 although `set of Char` alone takes it.
  No choice depends on the declaration order. *Evidence:* dcc64 37.0,
  2026-11-06, PasTree's local/type-conv-2026-11/n4: 46 arguments (set
  variables of 14 set types, constructors of enumeration, integer,
  character and Boolean elements, ranges, true and typed constants, set
  expressions) against 27 parameter types alone (Set A, 1,242 calls), every
  pair of the types each takes in both orders (Set B, 1,872), set
  expressions, ranges against bases, more element and array kinds (Set C,
  171), non-set values for a set and a set for non-set types (Set D, 66).
  *Implementation note (PasTree):* `SetsMeet`, `SetCtorElemFit`,
  `SetCtorFit` (PasTree.Sema.Types) are the rule both scorers read; a set's
  widening and narrowing take their places among the arrays' conversions
  through the `CCtor*` ranks (the arrays bullet below).
- ⚠️ *Procedural types: what converts, and the ranking.* What a procedural
  parameter takes is decided by the signature (6.6.1): the same number of
  parameters, each of the same mode (value, `const`, `var`, `out`) and the
  same type, procedure or function alike with the same result type, and the
  same calling convention - a difference in any is `E2250` in an overload
  set (alone, `E2009 Incompatible types: 'Parameter lists differ'` /
  `'Calling conventions differ'`, `E2010` for a parameter's type). Parameter
  names and defaults do not count. Then the kinds:
  - *a routine's name* - a unit-level routine, a static class method - goes
    to a plain procedural type of its signature, every one alike (G1 for
    `TP1` / `TP1d = type TP1` is E2251), then to a `reference to` type of
    it, every one alike (`TR1` = `TProc<Integer>`); a method - an instance
    method, a non-static class method, through an instance or the type
    (`O.M1`, `TC.CM1`, `O.CM1`) - goes to an `of object` type of its
    signature, then to a `reference to` one; never plain to `of object` or
    the reverse (`E2009 'regular procedure and method pointer'`). A generic
    method instantiated in place (`O.GM<Integer>`, `TC.GS<Integer>`) ranks
    as any method. A routine's name reaches nothing else: not Pointer,
    Variant, TObject, IInterface, a record, `TMethod` (`E2035 Not enough
    actual parameters` for one with a parameter, `E2250` for one without).
  - *an overloaded name* goes wherever one of its overloads fits: GO with
    `GO(A: Integer)` and `GO(const S: string)` takes `TP1` and `TPs` alike
    (E2251 between them), each over a `reference to` type. *Observed, not
    derived:* a METHOD's set reaches a `reference to` type through its first
    overload alone - `O.MO` with `MO(A: Integer)` declared before `MO(const
    S: string)` goes to TR1 and TProc<Integer> but not to `reference to
    procedure(const S: string)` (E2250), while it reaches both `of object`
    types, and the unit-level GO reaches both `reference to` ones.
  - *a parameterless function's name* is also a call (6.6.1): GF0 (`function:
    Integer`) takes F(Integer) - its result's own type - over F(TF0) over
    F(TRF0) = F(TFunc<Integer>) over every conversion of the result
    (F(Int64), F(Byte), F(Double), F(Variant)): the result's exact type above
    the routine as a value, the value above the result's conversions. A
    function whose result is itself procedural is not called for a
    procedural parameter: GFP (`function: TP1`) takes F(TFP) for `TFP =
    function: TP1` and is `E2250` for F(TP1). A function with a parameter
    the caller must supply is no value (GF1 for F(Integer), F(Variant):
    `E2035`).
  - *a procedural variable* (a field, a property, a call's result alike)
    goes to its own type (a weak alias is it); then to a distinct plain or
    `of object` type of its signature (a TP1 for `TP1d = type TP1`, a TP1d
    for TP1, a TM1 for `TM1x = procedure(A: Integer) of object`); then to a
    `reference to` type of it. A variable of a parameterless function type is
    also a call: a TF0 takes F(TF0) over F(Integer) over F(TRF0) over F(Int64)
    and F(Double); a `reference to function: Integer` variable F(TRF0) over
    F(Integer) over F(Variant). One of a procedure type, or of one needing an
    argument, reaches no other parameter (Pointer, Variant, TObject, a record
    with an `Implicit` from its own type: E2035 / E2250).
  - *a `reference to` value* (a variable of such a type) reaches its OWN type
    alone in an overload set - even a lone overloaded parameter of another
    `reference to` type of its signature is E2250 (a TProc<Integer> for
    F(TR1), a TR1 for F(TProc<Integer>), TProc for TR0) - though an
    assignment and a parameter of a routine that is not overloaded take one
    (17.1.1).
  - *an anonymous method* goes to the `reference to` types of its signature
    alone, all alike (17.2.1), not to a distinct copy of a plain type
    either, nor to Variant.
  - *an untyped Pointer value* - a Pointer variable, and `@` of a routine, a
    procedural variable (`@vP1`, `@vM1`, `@vR1`: the routine's address) or
    an overloaded name under `{$T-}` - goes to Pointer, then a typed pointer
    (PByte), then every plain procedural type alike, whatever its signature
    or convention, then a class (TObject), then a record through an
    `Implicit` from a plain procedural type; never to an `of object` or
    `reference to` type, Variant, an interface, a number, TMethod. Under
    `{$T+}` `@G1` is a typed pointer that reaches Pointer and neither PByte
    nor TP1. `@O.M1` is `E2036 Variable required`.
  - *nil* (the order of the classes bullet above): a plain and an `of object`
    type tie (TP1 = TM1), both above TObject, above a `reference to` type,
    above IInterface; a generic `reference to` instance ties with IInterface
    (TProc<Integer> = IInterface, as an instance of a generic interface
    does). nil reaches no `TMethod` (a record without `Implicit`).
  - a `var` procedural parameter takes the identical type only, an alias
    included (E2033 for a `type TP1` copy, for another `of object` type of
    the signature, for another `reference to` type).
  - a nested routine is no value: E2094 for a plain parameter, `E2555
    Cannot capture symbol` for a `reference to` one.
  No choice depends on the declaration order. *Evidence:* dcc64 37.0,
  2026-11-06, runtime output of PasTree's local/type-conv-2026-11/n5: 48
  arguments (routine names, overloaded and generic ones, methods through an
  instance and a type, static and class methods, parameterless functions,
  anonymous methods, plain, method and reference variables, `@` forms, a
  Pointer variable, nil) against 33 parameter types alone (Set A, 1,584
  calls), every pair of the types each takes in both orders (Set B, 3,042),
  called results, distinct copies, `{$T+}`, nested and generic routines,
  `var` parameters and non-overloaded calls (Set C, 143).
  *Implementation note (PasTree):* `TSemaProcConv`, `ProcConvRank`,
  `ProcKindsMeet`, `ParamModeOf`, `DirectiveConvOf`, `RoutineProcKind`
  (PasTree.Sema.Types) are the rule both scorers read; a `reference to`
  value for another `reference to` type ranks there as the weakest
  procedural conversion rather than out, so a lone parameter of a routine
  that is not overloaded keeps its call.
- ⚠️ *Arrays: what converts, and the ranking.* An array type is NOMINAL
  (8.1.1): a typed array value - a variable, a field, a call's result -
  goes to its own type alone among the array types, and its own type is any
  name of it (a weak alias `TDAal = TDA`). Each of these is another type and
  `E2250` in an overload set (`E2010` alone): a second declaration with the
  same element (`TDA2 = array of Integer` for a TDA), a distinct copy
  (`TDAd = type TDA`), a static array of the same bounds and element (`TSA2
  = array[0..1] of Integer` for a TSA), a static array for a dynamic one and
  the reverse, an array of another element (`TArray<TComponent>` for
  `TArray<TObject>`, a TBytes for `TArray<Integer>`), and an array whose
  type is written inline (`var A: array of Integer`, `array[0..1] of
  Integer`, `array of array of Integer`), which no named type takes. The
  exception is the GENERIC instance: a dynamic array declared in a generic
  type and instantiated - `TArray<Integer>`, `TG<Integer>.TItems` for `TItems
  = TArray<T>`, and `TG<Integer>.TDyn` for `TDyn = array of T` alike - is one
  type with every other such instance of its element, so TArray<Integer>,
  TIntegerDynArray (System.Types, `TArray<Integer>`), TG<Integer>.TDyn and a
  TAI = TArray<Integer> are one type (two overloads of them are `E2004
  Identifier redeclared`, as an open array and a `var` open array of one
  element are), while TDA stays apart from all of them. A distinct copy of
  an instance is refused at its declaration (`type TArray<Integer>` is
  `E2574 Instantiated type can not be used for TYPE'd type declaration`).
  - *a dynamic array value* goes to its own type, then to an open array of
    its element (value, `const` and `var` alike - 6.2.6), to an open array
    of its own type as the single element (`array of TDA` for a TDA, `array
    of TArray<Integer>` for a TArray<Integer>: E2251 beside `array of
    Integer`) and to Pointer, then to Variant = OleVariant (any element: a
    `TArray<TObject>` compiles and raises EVariantTypeCastError at run
    time), then to a record through an `Implicit` from its type
    (`TRa.Implicit(const A: TArray<Integer>)`, below Variant); nothing else -
    no TObject, interface, number, string or set. An untyped parameter
    (6.2.7) ranks below Pointer and above Variant and the record.
    *Observed:* a value open array ties Pointer (E2251) while a `var` one
    is preferred to it.
  - *a static array value* goes to its own type, then to an open array of
    its element (every mode alike), then an untyped parameter, then a record
    through `Implicit` - never to Pointer or Variant. A static array of Char
    is a string too (4.2.1): `array[0..2] of Char` and `array[1..3] of
    Char` go to string and AnsiString, the zero-based one to PChar as well,
    `array[0..2] of AnsiChar` to string, AnsiString and PAnsiChar - each
    below `array of Char` (`array of AnsiChar`), string above PChar; none
    reaches Pointer, Variant or TArray<Char>. The pointer is the element's
    own and never the other's: between `F(P: PAnsiChar)` and `F(P:
    PWideChar)` an `array[0..9] of Char` takes the second and an `array
    [0..9] of AnsiChar` the first, whichever is declared first (`StrLen(Buf)`,
    `StrPas(Buf)` over a Char buffer are the PWideChar overloads - dcc64
    37.0, 2026-11-27, PasTree local/warnings/probe-b1 g01). A dynamic `TArray<Char>` is no
    string (`E2250` for string, PChar), though it goes to Pointer and
    Variant.
  - *a single VARIABLE of the element type* (6.2.6) ranks just below its
    own type and above every conversion of it: a Byte takes `array of Byte`
    over Integer, Variant and an untyped parameter; an Integer `array of
    Integer` over Int64, Double and Variant; a TObject `array of TObject`
    over Pointer; a string `array of string` over AnsiString, PChar and
    Variant; a Variant `array of Variant` over TArray<Integer> - and loses
    to the own type (`array of TObject` below TObject for a TObject). It
    must be of the element type exactly: a TComponent goes to no `array of
    TObject`, a Byte to no `array of Integer`. *Observed:* a TComponent for
    `array of TComponent` / TObject is E2251. Not only a variable: a
    property, a function's result, an element, a dereference, a cast are
    single values too, a literal and a true constant are not (the
    parameter-modes bullet below).
  - *Variant* goes to a dynamic array of any element (checked at run time:
    EVariantInvalidArgError), in an overload set at the rank of its
    narrowing conversions (E2251 beside Integer, Int64 and string), below
    OleVariant, IInterface and `array of Variant` (its single element),
    above a record through `Implicit` from the array; never to a static
    array, an open array other than `array of Variant`, Pointer or TObject.
  - *nil* goes to every dynamic array alike, last among the reference types
    (the classes bullet above: Pointer, PByte, TProc, TNotifyEvent, TClass,
    TObject and IInterface first), then a record through `Implicit`; never
    to a static array, an open array (`E2250`; an untyped `const`: `E2036`).
    A Pointer variable reaches no array (but the single element of `array
    of Pointer`: the pointers bullet below).
  - a `var` array parameter takes its own type (an alias) alone.
  No choice depends on the declaration order. *Evidence:* dcc64 37.0,
  2026-11-06, runtime output of PasTree's local/type-conv-2026-11/n6: 41
  arguments (named, aliased, distinct, generic and inline dynamic arrays,
  static arrays of one shape under several declarations, nested arrays, a
  TArray<TVarRec>, Integer, Byte, Variant, Pointer, TObject, string, set,
  TVarRec variables, nil) against 54 parameter types alone (Set A, 2,214
  calls), every pair of the types each takes in both orders (Set B, 3,764),
  static Char arrays, generic aliases, nested arrays and single elements
  beside conversions (Set C, 223). The `[...]` against arrays and sets is
  the open-array, dynamic-array and sets bullets above.
  *Implementation note (PasTree):* `ArrayArgFit` (PasTree.Sema.Types) is
  the rule both scorers read, through the one rule set's `ArrayIdentity` /
  `ArrayConv` (TSemaConvView, over each pass's facts); `OpenArrayArgFit`
  scores the open
  array and the single variable; `CtorElemFit` / `CtorValueFit` /
  `SetCtorFit` place a `[...]`'s conversions by kind on one scale
  (`CCtor*`); an untyped parameter's place is the parameter-modes bullet
  below. Not modelled: an inline array against a named array type,
  Pointer, Variant (no evidence),
  `[]` between two open arrays (dcc prefers one by an order of its own:
  `array of Int64` over `array of Integer`, `array of Integer` over
  `array of Double`).
- ⚠️ *Pointers: what converts, and the ranking.* A typed pointer type is
  nominal under the default `{$T-}` (10.1.2) in an argument too, and the
  `{$T}` state that counts is the one at the CALL, not at the declarations
  of the routine or the types. Best first (`=` a tie, E2251):
  - *a typed pointer value* (a variable, a function result, a cast `PI(P)`,
    `P + 1` of a PByte or a PChar) goes to its own type (a weak alias is it);
    then to the untyped Pointer; then to an untyped parameter; then to a
    record through `Implicit` - one from its exact type above one from
    Pointer (TRpi over TRp for a PI). It reaches no other typed pointer
    under `{$T-}` - not one of the same base (`PI2 = ^Integer` for a `PI =
    ^Integer`, System's PInteger), not a distinct copy `type PI`, not an
    inline `^Integer` - and no class, class reference, interface,
    procedural type, array (dynamic, static or `array of Pointer`),
    `array of const`, number, character, string, Variant (E2250). Under
    `{$T+}` at the call it goes to every typed pointer of its base as well,
    those all tied below its own type and above Pointer (PI > PI2 =
    PInteger = `type PI` > Pointer for a PI; PByte > PB for a PByte); a
    `var` parameter still wants the identical type. The character pointers
    PChar = PWideChar and PAnsiChar also go to the strings (the ranking of
    numbers and strings above): Pointer = string > WideString > an untyped
    parameter > a record (`Implicit(A: PChar)` over `Implicit(A:
    Pointer)`) > AnsiString for a PChar; Pointer = AnsiString > string for
    a PAnsiChar. No pointer type of the program's own is a string, even to
    a character (`PC2 = ^Char` for string: E2010), though under `{$T+}` it
    meets PChar as a pointer of its base.
  - *an untyped Pointer value* (a variable, a function result, a typed
    constant, a cast `Pointer(X)`): Pointer; every typed pointer (=, PChar
    and PAnsiChar included); the single element of `array of Pointer`; a
    plain procedural type (not for a
    function result: a function's name is its procedural value there,
    E2250); a class, the deeper first, a class reference between TObject
    and its descendants; an untyped parameter; a record through `Implicit`
    (from Pointer above one from a typed pointer). It reaches no interface,
    method pointer, `reference to` type, Variant, number or string.
  - *`@X` and `Addr(X)`* under `{$T-}` are untyped Pointer values that are
    no variables: as a Pointer variable, but no untyped `const` / `var`
    parameter (E2036), no `var` parameter, no `array of Pointer` element
    (`@P` of a procedural variable is the variable itself, 4.8, and takes
    them). `Addr(X)` stays untyped under `{$T+}`. Under `{$T+}` `@X` is a
    pointer to X's type (4.8): every typed pointer of that base (=) >
    Pointer > a record (`@I` for PI, PI2, PInteger; `@B` for PB, PByte;
    `@Ch` for PChar but not for string); `@` of a routine or of a
    procedural variable goes to Pointer alone (and a record's `Implicit`
    from Pointer). *Observed:* `@S[I]` of a STRING - not of a static Char
    array or a Char variable, which give their typed pointer - is a PChar
    (of an AnsiString or a ShortString a PAnsiChar) that also goes to its
    string kind, ABOVE its own pointer type: string > PChar > Pointer >
    AnsiString for a Unicode string, AnsiString > PAnsiChar > Pointer >
    string for an Ansi or short one; a record's `Implicit` from Pointer
    ranks above the other string kind, Pointer ties the own kind (E2251),
    an untyped `const` parameter refuses it (E2036). `@P[I]` of a PChar
    reaches Pointer alone among the pointers, and such a record.
  - *an integer constant 0 written as a literal or folded from literals*
    (`0`, `$0`, `0 + 0`) goes to every typed pointer (=) above Pointer,
    both below every number and Variant, above a record. A named constant
    of value 0 (`const K0 = 0`) is no such value (E2010), nor is any other
    integer: no number goes to a pointer, no pointer to a number (E2250).
  - *a string literal* goes to PChar and PAnsiChar (the ranking above) and
    to no other pointer, Pointer included; a string or character variable
    to no pointer at all.
  - *a class instance* goes to Pointer below its ancestors and interfaces
    (the classes bullet above), to no typed pointer; *a class reference* to
    the class references of its ancestors, the nearer first (a
    TComponentClass takes TPersistentClass over TClass), then to Pointer,
    then a record through `Implicit(A: Pointer)`; to no typed pointer,
    class, interface, procedural type, dynamic array, Variant or number.
    *An interface* reaches no pointer. *A dynamic array* goes to Pointer
    and to no typed pointer (the arrays bullet above).
  - *nil* (the classes bullet above): Pointer > every typed pointer (=) >
    the procedural types > classes > ...; through `Implicit` from Pointer
    above one from a typed pointer (TRp over TRpc).
  - *an untyped parameter* (`const A` / `var A`, 6.2.7): Pointer over it,
    it over `Implicit` from the pointer's own type - the parameter-modes
    bullet below; `0`, `K0`, `'a'`, nil, `@X`, `PChar(S)`, `P + 1` are E2036.
  No choice depends on the declaration order. *Evidence:* dcc64 37.0,
  2026-11-06, runtime output of PasTree's local/type-conv-2026-11/n7: 47
  arguments (typed pointers named, aliased, distinct, inline and of System,
  the character pointers, Pointer variables, `@` / `@@` / `Addr` forms,
  string and integer literals and constants, function results, nil,
  classes, a class reference, an interface, Variant, a dynamic array, a
  procedural variable) against 37 parameter types alone (Set A, 1,739
  calls), 22 of them under `{$T+}` (Set T, 814), 15 more argument forms
  (pointer arithmetic, casts, element addresses, named and folded
  constants; Set C, 717 with the `{$T+}` position cases), every pair of
  the types each takes in both orders (Set B, 14,788), user `^Char`
  pointers and the untyped parameter beside each kind (Set D, 122).
  *Implementation note (PasTree):* the ranks are `RefConvRank`'s
  `rcTyped*`, `rcClassRef*` rows and `CPtrRank*`, `ZeroPointerRank`
  (PasTree.Sema.Types); the one rule set's `RefConv` / `TypedPointersMeet`
  / `AddrArgFit` (TSemaConvView, over each pass's facts) decide the pair,
  `ArgCatRejects` the numbers, strings and Variant; `@S[I]` under `{$T+}`
  is CrossType's (the project pass). Not modelled: a record's `Implicit`
  reached from a literal 0 or under `{$T+}` from another typed pointer of
  its base, an inline `^T` variable (no type), `@S[I]` for the unit's own
  typer (it types `@X` as Pointer).
- ⚠️ *Parameter modes: an untyped parameter's place, and what a `var` /
  `out` parameter takes.* (6.2.2, 6.2.6, 6.2.7.)
  - *An untyped parameter* - `const A`, `var A` and `out A` alike - ranks
    just above the argument's Variant line: below every lossless built-in
    conversion of the argument except the one to Variant, above Variant and
    everything below it - the user conversions (`class operator Implicit`)
    and the lossy built-in ones. A Byte takes Integer, Word, Double, a
    distinct `type Integer` over it, it over Variant, OleVariant, ShortInt
    and a record's `Implicit(A: Integer)`; an Integer Int64, Single,
    Currency over it, it over Cardinal, Word, Byte and a subrange `1..10`; a
    Double Extended over it, it over Single and Currency; a Currency nothing
    but its own type over it (Extended loses digits); a string WideString
    over it, it over Variant, AnsiString and ShortString; a Char string and
    WideString over it, it over Variant and the Ansi kinds; a PChar, which
    Variant refuses, Pointer, string and WideString over it, it over a
    record and AnsiString; a string literal or string constant (`'abc'`,
    `KS`) PChar and WideString over it, it over Variant; a Variant its own
    type, IDispatch and IInterface over it, it over OleVariant and every
    number, string, enumeration and dynamic array (an OleVariant likewise
    over Variant); a class instance its ancestors, the interfaces its chain
    lists and Pointer over it, it over a record; an interface its ancestors
    over it, it over Variant; a class reference its ancestors' and Pointer
    over it; an untyped Pointer value every typed pointer, class, class
    reference and plain procedural type over it; a dynamic array its open
    array, the single element and Pointer over it, it over Variant; a set
    every set type its base meets over it (`set of TE` declared twice); a
    Boolean, an enumeration value, a static array, a procedural value its
    built-in conversions over it, it over Variant and a record. The `var`
    and `const` forms are the same candidate as far as the overload set
    goes: two routines differing only by the mode of an untyped parameter,
    or a typed `var X: T` beside a value `X: T`, are E2004 (a ShortString is
    an exception observed: `var X: ShortString` beside `X: ShortString`
    compiles and the value one is taken).
  - *What an untyped `const` parameter takes:* any value as far as the
    ranking goes, then E2036 for one that is no variable - `F(5)` beside
    `F(A: Variant)` is E2036, not a call of the Variant overload. So no code
    that compiles passes it a literal of a number (`5`, `1.5`), nil, a
    one-character literal (`'a'`), an operator (`I + 1`, `S + S`, `@X`), a
    true constant that is no string (`K5`, `True`, an enumeration value), a
    cast that WIDENS (`Integer(B)` for a Byte) or converts (`PChar(S)`),
    `Addr(X)`, a `[...]` that is no constant (`[I]`), a property read by a
    getter; it takes a variable, a typed constant, a function's result, a
    property read from a field, a string literal of other than one
    character, a string constant, a constant `[...]`, an element, a
    dereference, a cast that keeps the size (`Integer(C)` for a Cardinal,
    `TComponent(O)`) and one that narrows (`Byte(I)` for an Integer). A
    constant `[...]` ranks it below a set's, a dynamic array's and an open
    array's constructor fit and above a record's `Implicit` from a set type.
    *Observed:* `@A[I]` of a dynamic array is taken where `@X` is E2036; of
    a string, a static array or a PChar (`@S[1]`, `@P[1]`) it is E2036 too.
  - *A `var` or `out` parameter, typed or untyped,* takes a variable alone,
    and a typed one its own type alone (6.2.2: E2033 for a lone routine).
    In an overload set such a candidate is OUT - the call goes to another
    overload, no E2033 is reported: `F(B)` for a Byte beside `F(var A:
    Integer)` and `F(A: Variant)` calls the Variant one; `F(5)`, `F(KT)` (a
    typed constant), `F(Obj.Prop)` (a property, field-read or not), a
    literal, nil, a `[...]`, an operator, a true constant, a size-changing
    cast and (for an untyped parameter) a function's result reach no `var`
    candidate. A function's result for a typed `var` one is E2197 after the
    choice. The same type is the weak alias (`TIal = Integer`) and one type
    under two predefined names; a distinct copy (`type Integer`), a
    descendant class for `var A: TObject`, an AnsiString for `var A:
    string`, a dynamic array of another declaration (`TArray<Integer>` for a
    TDA), another set type, a record's `Implicit` are each out. A `var` open
    array takes what the value one takes - any array of its element, a
    single value of the element type - and, of the values that are no
    variable, a function's result and a property read by a getter (a
    dynamic array: TList<T>.Sort passes its `List` property to
    `TArray.Sort<T>(var Values: array of T; ...)`), not a property read
    from a field; a `[...]` reaches it, then E2197. SysUtils'
    `FormatBuf(Buffer^, ...)` for a Char calls the untyped `var Buffer`
    overload, not `var Buffer: UnicodeString`. With `V(var X: Double; D:
    Double)` declared before `V(var X: Single; D: Single)`, `V(SG, D)` for
    a Single SG and a Double D calls the Single one, although the Double
    argument's conversion to Single ranks low (dcc64 37.0, 2026-11-05).
  - *A single value of an open array's element type* (6.2.6) is a variable,
    a field, a parameter, a typed constant, a property, a function's result,
    an element, a dereference or a cast - not a literal, a true constant or
    an operator: `GI`, `A[0]`, `P^`, `Obj.Prop`, `Integer(C)` take `array of
    Integer` over an untyped parameter, `5`, `K5`, `I + 1` reach no `array
    of Integer`, nor does a procedure's name (`G1` of `procedure G1(A:
    Integer)`, E2250).
  No choice depends on the declaration order. *Evidence:* dcc64 37.0,
  2026-11-06, runtime output of PasTree's local/type-conv-2026-11/n8: 70
  arguments (39 variables of every kind, literals, true and typed
  constants, results, casts, fields, properties, elements, dereferences,
  operators) against 43 parameter types and the untyped `const`, `var`,
  `out` alone (Set L, 3,220 calls), each typed parameter beside an untyped
  `const` (both orders) and `var` (Set U, 9,030), `var` and `out` typed
  parameters alone (Set V, 3,827), a `var` parameter beside Variant and
  the modes against each other (Set W, 6,722), sets, interfaces, class
  references, procedural copies, a static Char array, a subrange and the
  FormatBuf shape (Set X, 150).
  *Implementation note (PasTree):* `UntypedParamRank` (PasTree.Sema.Types)
  places the untyped parameter on each scale - ConvRank's, where Variant
  ranks one below its line (`ConvThreshold`), and the reference scale
  (`CUntyped*`); `UntypedConstShapeRejects`, `ByRefShapeRejects` and
  `ByRefFitRejects` take out the values E2036 refuses after the choice and
  the candidates a `var` / `out` parameter puts out; `SingleElemShape` the
  open array's single value; `VariantIntfRank` a Variant's interfaces;
  `CSetConvRank` a set's other set types; `SubrangeArgConv` /
  `SubrangeParRawRank` a subrange's range, `OpenStringFit` the `var`
  ShortString. Not modelled: a subrange parameter ties the integer of its
  size dcc puts it half a step above or below, an enumeration value for a
  narrower subrange of its enumeration (no evidence, not below Variant), a
  static Char array's AnsiString (above an untyped parameter here), a
  size-changing cast and a property behind `Obj.Prop` for the unit's own
  typer (it binds members later), a size-changing cast to a pointer or a
  class (only casts between two scalars are told apart: a value typed wrong
  here would put out a call that compiles), a property read from a field
  for a `var` open array, a property read by a getter for an untyped
  `const` one; a literal, a true constant, an operator or a widening cast
  for an open array of its type is no evidence here, not out (only code
  that does not compile meets it). *Evidence for the subrange, ShortString,
  `[...]` and `@S[I]` rows:* dcc64 37.0, 2026-11-07, runtime output of
  PasTree's local/type-conv-2026-11/lane-d: subrange, enumeration and
  character subrange values against 22 numeric, string and record types
  (Set D, 1,507 calls), integer variables and constants against subrange
  parameters (Set P, 1,200), seven `[...]` against records, static and
  dynamic arrays, TGUID, sets and untyped (Set B, 952), ShortString and
  `string[10]` values against the modes (Set S, 728), `@S[I]`, `@P[I]`,
  `@C`, `@A[I]` under `{$T+}` and `{$T-}` (Set T, 770).
- ⚠️ *An overload declared only in the IMPLEMENTATION section joins the interface
  section's set for the same unit.* dcc-verified: a 3-parameter `Conv` in the
  interface and a 4-parameter `Conv` in the implementation, and both call shapes
  compile from inside that implementation.
  - The two are naturally separate SYMBOLS in separate scopes, and must stay so
    — chaining them would export the implementation-only overload to every
    importer, which is exactly what it is not. A resolver therefore has to
    consult BOTH chains whenever it reasons over "all the overloads of this
    name": a call inside the implementation resolves to the nearer head, and
    measuring it against that chain alone reports a perfectly good call to the
    interface overload as having the wrong number of arguments.
  - *Which header is a completion and which a new overload is decided by
    parameter TYPE IDENTITY and modes, not by count.* With `P(A: Integer);
    overload;` in the interface, `P(A: string); overload;` in the
    implementation is a new overload of the same arity. The types are
    compared as types: with `TMyCard = Cardinal`, `P(A: TMyCard); overload;`
    completes `P(A: Cardinal)` (System.SysUtils completes `StrLen(const Str:
    PAnsiChar)` with `StrLen(const Str: MarshaledAString)`), while with
    `TMyCard = type Cardinal` it is a new overload. A header matching no
    declaration needs `overload` - without it, `E2254 Overloaded procedure
    'P' must be marked with the 'overload' directive` - so a header without
    the directive is always a completion. The implementation repeats each
    parameter's mode (`P(const A: string)` completed as `P(A: string)` is
    E2037), and overloads cannot differ in the modes alone: `P(var A:
    Integer); overload;` beside `P(A: Integer); overload;` is E2037 at the
    second declaration (dcc64 37.0, all probed 2026-10-11).
- ⚠️ *Across an ANCESTOR — including an ancestor INTERFACE — the set spans the
  hierarchy only when the declarations carry `overload`.* dcc-verified both
  ways: with `IBase` declaring `Take(const A: TSpot)` and `IMore =
  interface(IBase)` declaring `Take(const A: TArray<TSpot>)`, `M.Take(S)`
  compiles when both are marked `overload` and is `E2010 Incompatible types`
  when neither is — the derived declaration simply HIDES the ancestor's, and
  the argument never gets a second candidate to fit.
  - Worth stating because the shape is common in layered interface libraries: a
    base interface declares the single-item method, the derived one adds the
    batch method, and only the `overload` directive keeps both callable through
    the derived reference. A resolver that merges the ancestry unconditionally
    accepts code dcc rejects; one that never merges it rejects code dcc
    accepts.
  - *How far the search climbs:* the nearest ancestor's set joins when the
    derived set says `overload`, and the walk goes on while each joined set
    says it too; a joined set WITHOUT `overload` still joins, but ends the
    walk. With `TA0.Take(D: Double); overload;`, `TB0 = class(TA0)
    Take(A: Integer);` and `TC0 = class(TB0) Take(const S: string);
    overload;`, `C0.Take(1)` calls TB0's and `C0.Take(1.5)` is `E2250`; mark
    TB0's `overload` and `C1.Take(1.5)` calls TA0's. (Across units the plain
    set does not even join - see the next bullet; the two rules differ.)
  - *An `override` hides nothing:* `TDer.Foo(X: Integer); override;` (no
    `overload`) beside TBase's `Foo(X: Integer); overload; virtual;` and
    `Foo(const S: string); overload; virtual;` leaves `D.Foo('s')` calling
    TBase's string overload; TMemoryStream's two `Write(const Buffer; ...);
    override;` leave TStream's TBytes `Write` overloads callable through a
    TMemoryStream. An override is the ancestor's method, so the search goes
    on as if the set said `overload`.
  - *Evidence:* dcc64 37.0, 2026-10-12, runtime output of local/probe-b33
    C1.dpr, the E2250 of C2.dpr, and O1.dpr.
  - *A class or record HELPER is a level of its own*, searched before the
    type it helps: its set marked `overload` merges with the type's own
    set and the walk goes on as above; at an ancestor level both the
    helper's and the type's set join and only the type's own directive
    ends the walk (§15.3.3).
- ⚠️ *Across UNITS, `overload` makes the bare name search on.* A bare name
  that finds a routine marked `overload` does not stop there: dcc goes on
  through the rest of the search order (1.2.3) and the routines of that name
  it meets join the set - with `procedure F(X: Integer); overload;` in the
  unit and `procedure F(D: Double); overload;` in a used unit, a bare
  `F(1.5)` in the unit calls the used unit's `F`; without `overload` on the
  unit's own `F` the same call is `E2010`, and the search stops at the first
  `F` found. Every declaration met on the way is RECORDED as used, whatever
  its kind and whether or not it is chosen: the unit's `.dcu` imports the
  used unit's unchosen overload, and a record type `F` of a used unit too,
  for a call that binds to the unit's own `F(Integer)` - a spelling
  qualified with the unit (`ThisUnit.F(1)`) looks in that unit alone and
  imports neither. Two used units' overloads merge the same way (`F(1)` and
  `F(1.5)` take one each). dcc64 37.0, probed 2026-10-02 and 2026-10-03.
  A resolver that stops at the first unit's routine misses the other units'
  overloads for overload resolution; a tool rewriting names must know that a
  qualified call can change the unit's import table even when it calls the
  same routine.
  - The search runs on into `System` and `SysInit` (§3.3.2 step 7) like any
    used unit: with `function Pos(C: Char; const S: string; X, Y: Integer):
    Integer; overload;` in a used unit - or in the program itself, which
    uses nothing - `Pos('ab', 'xabc')` and `Pos('ab', 'xabc', 2)` call
    System's `Pos(const SubStr, Str: string; Offset: Integer = 1)`.
  - A routine met further on joins only when it is overloaded ITSELF: a
    program's `ParamStr(A, B: Integer): string; overload;` leaves System's
    plain `ParamStr(Index: Integer)` out, so `ParamStr(1)` is `E2250 There
    is no overloaded version of 'ParamStr' that can be called with these
    arguments`; a program's `F(X: Integer); overload;` beside a used unit's
    plain `F(D: Double)` makes `F(1.5)` the same `E2250`. And a set found
    first without `overload` stops there: a used unit's plain `Pos(C: Char;
    ...4 parameters)` makes `Pos('ab', 'xabc')` `E2010`, System's `Pos`
    never considered. dcc64 37.0, probed 2026-10-12 (PasTree audit B25,
    `probe-b25` P3-P7).
  - *A set met further on without `overload` ENDS the search,* it is not
    merely skipped: with units QA (`F(I: Integer); overload;`), QB (plain
    `F(D: Double)`) and QC (`F(const S: string); overload;`), a program
    using QA, QB, QC - searched QC, QB, QA - finds `F(1)` `E2250`: QB's F
    does not join, and QA's beyond it is never reached; the same three
    with every F marked `overload` (G in the probe) give `G(1)` QA's and
    `G(1.5)` QB's. dcc64 37.0, 2026-10-12 (local/probe-b33 Q1).
  - An implementation-section overload is one set with the interface
    section's (the IMPLEMENTATION bullet above): a call written in the implementation, bound
    to the nearer implementation-only `Pick(const S: string; B: Integer =
    0)`, still calls the interface's `Pick(A: Integer)` for `Pick(1)`.
- ⚠️ *An overload set does not cross an enclosing ROUTINE or CLASS scope.*
  The search-on of the bullet above runs over unit-level sets only. A method
  of the class the body belongs to, or a routine nested in the caller's
  routine, hides a same-named unit-level set even when every declaration
  carries `overload`: with a global `procedure M(const S: string);
  overload;` and `TC = class procedure M(A: Integer); overload; procedure
  Go; end`, `M('x')` in `TC.Go` is `E2250 There is no overloaded version of
  'M' that can be called with these arguments`; a nested `procedure N(A:
  Integer); overload;` makes `N('x')` the same E2250 beside the global
  `N(const S: string); overload` (and `N(1)` there calls the nested one). At
  unit level the two merge: the program's own `Q(A: Integer); overload;`
  with a used unit's `Q(const S: string); overload;` takes `Q(1)` and
  `Q('x')` one each, and so do two used units' `R`; a used unit's `T`
  without `overload` stays out (`T('x')` E2250). A candidate set found in a
  method or a nested routine is closed. dcc64 37.0, 2026-10-31 (PasTree
  audit E1-32, local/probe-park/specfu/E1-32 H.dpr with `-DH1` / `-DH2`,
  U.dpr with `-DT2`, which prints `own.Q UA.Q UB.R UA.R own.T`).
- ⚠️ *An ordinal, float, Char or Boolean value never converts to an array,
  and a static array never to a dynamic one,* so such a candidate is OUT:
  `Q2(B[0], 1)` for a `B: TBytes` calls `Q2(const A; N: Integer)` beside
  `Q2(const A: TBytes; N: Integer)`; `P(1)` calls `P(X: Double)` beside `P(const A: array of Integer)`; a static
  array or a record argument for `Wr(const A: TBytes; ...)` beside an
  untyped `Wr(const A; ...)` calls the untyped one, while `Wr(B, 1)` for a
  TBytes calls the TBytes one. dcc64 37.0, 2026-10-12 (local/probe-b33 O1,
  W2).
- ⚠️ *Open-array parameters, observed* (dcc64 37.0, each pair in both
  declaration orders with the same result, except the `Int64` / `Integer`
  pair, tried with `Int64` first). What each accepts is 6.2.6 - of the
  typed arguments below, `array of const` accepts the TVarRec array alone -
  and among those that accept, a parameter of the argument's own type beats
  the open array:

  | overloads | argument | chosen |
  |---|---|---|
  | `array of const` / `array of string` | a `TArray<string>`, a `TStringDynArray`, an `array[0..1] of string`, a string variable | `array of string` |
  | `array of const` / `array of string` | a `TArray<TVarRec>` | `array of const` |
  | `array of const` / `array of string` | `['a', 'b']`, `['ab']`, `[S]` | `array of string` |
  | `array of const` / `array of string` | `[1, 'b']` | `array of const` |
  | `array of const` / `array of string` | `[]` | `E2251` |
  | `array of string` / `TArray<string>` | a `TArray<string>`, a `TStringDynArray` | `TArray<string>` |
  | `array of string` / `TArray<string>` | `['a', 'b']` | `array of string` |
  | `array of string` / `string` | a string variable | `string` |
  | `array of Int64` / `array of Integer` | a `TArray<Integer>` | `array of Integer` |
  | `array of Int64` / `array of Integer` | a `TArray<Byte>` | `E2250` |
  | `array of const` / `array of Variant` | a `TArray<Variant>` | `array of Variant` |
  | `array of const` / `array of Variant` | a `TArray<string>` | `E2250` |
  | `array of const` / `array of Variant` | `[1, 'b']` | `array of const` |

  The open-array-constructor rows follow the rule of the next bullet. dcc64
  37.0, 2026-11-02 (PasTree local/compl-c1c2-2026-11/fc, fc-results.txt:
  cases C1-C9, D1-D3, E1, F1-F2, H1-H3).
  *`[]` between two typed open arrays* takes the more GENERAL element:
  the wider integer, unsigned first at one width (`array of Int64` over
  `array of Cardinal` over `array of Integer` over `array of Word` over
  `array of SmallInt` over `array of Byte` over `array of ShortInt`; UInt64
  over Int64); any integer over any real; Double over Single (Double =
  Extended on Win64, Currency ties every real); string over WideString over
  PChar over AnsiString over ShortString, PChar over Pointer; an ancestor
  class over its descendant (TObject over TPersistent over TComponent), an
  interface the class implements over the class; an open array over a
  dynamic array of its element. Elements of two other families are E2251
  (`array of Integer` / `array of string`, a Boolean, an enumeration, a
  record, Variant against anything), and so is `array of const` against
  any typed one. *Observed, not derived:* AnsiChar takes `[]` over string
  and WideString, ShortString over AnsiChar, Char over AnsiString and
  ShortString, while Char ties string and AnsiChar ties AnsiString - no
  order of the element types reproduces the characters. dcc64 37.0,
  2026-11-07 (PasTree local/type-conv-2026-11/lane-d Set E: 28 element
  types, every pair in both orders, and each beside its TArray and `array
  of const`, 812 calls).
- ⚠️ *An open-array constructor against open-array overloads, derived*
  (dcc64 37.0; 42 overload pairs, each in both declaration orders, called
  with 48 constructors - 4,032 calls, not one answered by the order):
  - *Its WORST element decides.* Each element is ranked as it would be as a
    value argument for the element type (the numeric table above, the
    one-character rule), and the overload whose worst element ranks better
    wins; how many elements fit better, and their order, do not count. Over
    a Byte `B`, an Integer `I` and an Int64 `I64`, `[B, B, B, B, I]` takes
    `array of Integer` over `array of Byte` and `[I, I, I, I64]` `array of
    Int64` over `array of Integer`; `[C, ';']` takes `array of Char` over
    `array of string`, `[',', 'ab']` and `[', ', ',']` `array of string`.
    An element an overload's element type does not take leaves that
    overload out (`[1, 'b']` for `array of string`; `E2250` when none is
    left).
  - *`array of const` ranks every element it takes just below an exact
    match,* so `array of T` beats it only when EVERY element is exact for
    T, and loses to it as soon as one element needs a conversion. Exact for
    T: a value of type T itself, under any of its names (a LongInt for
    Integer); a string constant for string; a Char value - a variable, a
    constant, a one-character literal - for string as well as for Char; an
    AnsiChar for AnsiString; `nil` or a Pointer for Pointer. A conversion:
    an ordinal or float variable widened or narrowed (a Byte for Integer,
    an Integer for Int64 or Cardinal, a Single for Double), an integer
    constant for Int64 when it fits 32 bits, a real constant for any float
    type, an AnsiString variable for string and a string for AnsiString, an
    AnsiChar for Char and a Char for AnsiString, anything for Variant,
    `nil` for a class. So `string.Join(',', ['a', S])` calls
    TStringHelper's `array of string` overload, and `Join(',', [S, I])`,
    `Join(',', [S, AS])` over an AnsiString `AS` and `Join(',', [S, V])`
    over a Variant `V` its `array of const` one, declared first; `array of
    Variant` takes nothing from `array of const` but a constructor of
    Variants. `S.Split([','])`, `S.Split([C])` and `S.Split([Char(';'),
    Char('&')])` call TStringHelper's `array of Char` overload,
    `S.Split([', '])`, `S.Split([#13#10])` and `S.Split([sLineBreak])` its
    `array of string` one.
  - *Between the two the call is `E2251`:* the worst element is a constant
    T holds without being of T exactly - an integer constant for an integer
    type of at most 32 bits that holds it (`[1]`, `[300]` for Integer and
    Cardinal, `[1]`, `[200]` for Byte), for Int64 one beyond 32 bits, `True`
    for Boolean, an AnsiString constant for string (`sLineBreak`, which is
    `_AnsiStr(#13#10)`), a string or char constant, `nil` or a Pointer for
    PChar - or a PChar for string or Pointer, a Double for Extended, an
    instance for its ancestor class (a TComponent for `array of TObject`).
    `[]` too, between `array of const` and any typed one.
  - ⚠️ *Against a DYNAMIC-array parameter* - `TArray<T>`, a named `array
    of T` (`TIntDyn = array of Integer`), `TStringDynArray` - the
    constructor takes exactly the elements an open array of T takes (for 17
    element types and all 48 constructors of the matrix: the same `E2250`,
    `E1012` for `[300]` against Byte, `W1012` for `[5000000000]` against
    Integer; `TArray<TVarRec>` takes none but `[]`, unlike `array of
    const`), and is ranked by its worst element too, each element a step
    BELOW the open array of T's match for it:
    - *an exact element* - a variable of T (a typed constant is one), a
      typecast to T even of a constant (`[Integer(5)]`, a typed value as
      4.11.4 has it; PasTree local/const-intrinsics-2026-11), a string
      constant for string, a Char value for Char and for string, `nil` or a
      Pointer for Pointer, a nested constructor for a dynamic-array
      element: above `array of const`, below the open array of T. `['a',
      'b']`, `[C]`, `[S]` take `TArray<string>` over `array of const`, and
      `array of string` over `TArray<string>`; `[C]` and
      `['a']` take `TArray<Char>` over `array of string` (a Char value is
      still better for Char) and `array of Char` over `TArray<Char>`; `[I]`
      and `[TC]` for `TC: Integer = 5` take `TArray<Integer>` over `array
      of const`, `[nil]` and `[P]` `TArray<Pointer>`;
    - *an exact CONSTANT other than a string or a character* - an integer
      constant T holds, `True`, a true constant (`[N]`, `[N + 1]`,
      `[Low(Integer)]`), an enumeration value, a class name for a class
      reference: below `array of const` - `[1, 2]`, `[N]`, `[N, I]` take
      `array of const` over `TArray<Integer>`, `[True]` over
      `TArray<Boolean>`, `[TObject]` over `TArray<TClass>` - and above any
      conversion: `[1]` takes `TArray<Integer>` over `array of Int64` and
      over `TArray<Int64>`, `[1.5]` `TArray<Extended>` over `array of
      Double`;
    - *a conversion* - below both, and among conversions by kind: an open
      array's widening (a Byte for Integer or Int64, an Integer for Double,
      an AnsiString for string, a descendant for its ancestor, `nil` or a
      Pointer for a class) above a dynamic array's widening, then a
      conversion TO Variant (the open array's, then the dynamic array's),
      then a dynamic array's narrowing (an Int64 or a Cardinal for Integer,
      a Variant for any type, an Extended constant for Double or Single, a
      string for AnsiString), then an open array's narrowing. `[B]` takes
      `array of Int64` over `TArray<Integer>`, `[CMP]` `array of TObject`
      over `TArray<TObject>`; `[B]` takes `TArray<Integer>` over `array of
      Variant`, `[I]` `array of Variant` over `TArray<Variant>`; `[I64]`
      takes `array of Variant` over `TArray<Integer>` and `TArray<Variant>`
      over `TArray<Integer>`; `[I64]`, `[CA]`, `[V]` take `TArray<Integer>`
      over `array of Integer`, `[1.5]` `TArray<Double>` over `array of
      Double`, `[V]` `TArray<string>` over `array of string`.
    Two dynamic arrays rank on the same scale, and two of the same rank are
    `E2251`: `TIntDyn` beside `TArray<Integer>` for every constructor they
    take,
    `[B]` for `TArray<Integer>` / `TArray<Int64>`, `[1]` and `[200]` for
    `TArray<Integer>` / `TArray<Byte>`, `[I64]` for `TArray<Integer>` /
    `TArray<Double>`. A range in the brackets fits no dynamic array
    (`E2250`).
  - *A set parameter beside an open array* takes some constructors of
    elements both fit: `set of Byte` over `array of Integer` a Byte or a
    Cardinal variable, over `array of Byte` an Integer, a Word, a ShortInt
    or a SmallInt one; `TSysCharSet` over `array of Char` an AnsiChar,
    while `['a']` and `[C]` take `array of Char`. The rule is the sets
    bullet above (*Sets: what converts, and the ranking*): a set ranks a
    `[...]` by its worst element against its base type.
  - *In an argument the brackets are an open-array constructor:* a range in
    them is `E2029 ']' expected but '..' found` for a routine with one
    open-array parameter and fits no overload of a family (`Split(['a'..
    'c'])` is `E2250`); in parentheses they are a set (8.2.2) and fit no
    open array (`J((['a', 'b']))` is `E2250`), no `array of const` and no
    dynamic array (`D(([1, 2]))` for `D(const A: TArray<Integer>)` is
    `E2010 Incompatible types: 'TArray<Integer>' and 'Set'`) - beside a
    `set of Byte` overload `R(([1, 2]))` takes the set one whichever is
    declared first, while `R([1, 2])` takes `array of Integer`; the
    parentheses of a generic method's argument list (`TG.G<Integer>([1,
    2])`) are the call's own (dcc64 37.0, 2026-11-03, PasTree review of
    0.146.7-0.146.13); `['a'] + ['b']` as an argument is `E2029 ')'
    expected but '+' found`. The parameter's mode takes no part in the
    ranking: beside `const A: array of const`, `[I]` takes `var A: array
    of Integer` (or `out`) in either declaration order and is then `E2197
    Constant object cannot be passed as var parameter` (dcc64 37.0,
    2026-11-03).
  - *Evidence:* dcc64 37.0, 2026-11-02, PasTree local/compl-c1c2-2026-11/fd:
    the matrix (gen.ps1 and run.ps1 over families.txt and args.txt, giving
    results.tsv and matrix.txt), fd2 (B1-B4; J1-J12 and S1-S18 against
    copies of TStringHelper's Join and Split in the RTL's declaration order)
    and fd3 (W1-W6, R1-R4, N1-N13); the dynamic arrays,
    local/compl-c1c2-2026-11/fe: single.txt (39 parameter types, each alone,
    against the 48 constructors, single-results.tsv), families.txt (52
    overload pairs with a dynamic array, both declaration orders, results.tsv
    and matrix.txt) and families2.txt (true and typed constants, constant
    expressions, enumerations, class names, records, ranges, nested
    constructors, results2.tsv), 7,348 calls, not one answered by the order.
- ⚠️ *Several arguments: the argument of the largest difference decides -
  not a sum, not a count.* The rankings above order one argument's
  conversions. Between two candidates of a call with several arguments dcc
  compares them argument by argument, and each conversion has a CLASS, best
  first:

  | class | the conversion |
  |---|---|
  | 0 | the parameter's own type (a character literal for Char; a subrange value for its base); an integer constant, subrange value or integer operator for any integer of 32 bits or less holding it; a 64-bit constant for Int64, UInt64, Comp |
  | 1 | a class to an ancestor (the nearer above, inside the class) |
  | 2 | a character to a string of its width: Char / a character literal to string or WideString, AnsiChar / PAnsiChar to AnsiString, RawByteString, UTF8String; those three Ansi strings among each other |
  | 3 | another string kind of the same width: string to WideString and back, a string literal or a PChar to WideString / string, ShortString to or from the Ansi kinds, AnsiString to RawByteString, a character literal to AnsiChar or PChar, a string literal to PChar; Int64 / UInt64 to Comp |
  | 4 | an Ansi string or character to a Unicode string; every other conversion that loses nothing - the integers and IEEE reals widening |
  | 5 | to Variant |
  | 6 | from Variant; a record's `class operator Implicit` (9.3.1) |
  | 7 | one that may lose a value: a narrowing integer or real, Unicode to Ansi (a string literal to AnsiString too), any between Currency / Comp and a real (but a Currency or Comp to a 10-byte Extended on dcc32 is class 4) |

  On one argument two conversions of different classes differ by the WORSE
  one's class, whatever the better one is (`F(TDD, TDD)` against `F(X:
  TDD; Y: TB)` / `F(X: TD; Y: TDD)` is E2251: one exact-against-ancestor
  step each way, the depth not counted); two of one class by their place in
  the class - a step below every class step, and lower still in classes 5
  to 7, where it only orders the one argument. The argument of the largest
  difference decides; if arguments of that difference favour both
  candidates, the call is E2251. So one argument a class better outweighs
  any number a class worse, and two arguments do not outweigh one of the
  same difference: with `R3(const A, B: string; C: Char)` beside `R3(const
  A, B: AnsiString; C: AnsiChar)`, `R3(A, K, ' ')` for an AnsiString A and
  a typed constant `K: AnsiString` takes the AnsiString one (two class-4
  differences against the literal's class-3 AnsiChar), `R3(A, U, ' ')` for
  `U: string` the string one (Unicode to Ansi is class 7), `R3(A, 'abc',
  'x')` the string one; `T(const A: AnsiString; const B, C: WideString)`
  takes `T(A, U, U)` from `T(const A, B, C: string)` (one class-4 against
  two class-3); `T2(A, A, A)` between `T2(const A: AnsiString; const B, C:
  string)` and `T2(const A: string; const B, C: AnsiString)` is E2251 (one
  class-4 difference for the first, two for the second: the count does not
  matter). The
  ancestor's class sits below a character's to a string: `F(TDD, C)` for a
  Char C takes `F(X: TDD; Y: WideString)` over `F(X: TD; Y: string)`, and
  ties `F(X: TD; Y: WideString)` against `F(X: TObject; Y: string)`; nil to
  Pointer against nil to TObject outweighs a class-4 difference (its classes
  are not measured here, nor an interface's, a pointer's, a procedural
  value's, a set's or an array's). No outcome depends on the declaration
  order. *Evidence:* dcc64 37.0, 2026-11-14, runtime output of PasTree's
  local/ovl-probe/grid: every pair of string, AnsiString, WideString,
  ShortString, Char, AnsiChar, Variant, Integer, Byte, Int64, Double
  parameters against variables and literals of those types (16,485 decided
  two-argument trade-offs, where the first argument prefers one candidate
  and the second the other, and 4,098 E2251) - one consistent order of the
  differences, no contradiction - then a held-out sample over 24 parameter
  and 30 argument kinds (RawByteString, UTF8String, PChar, PAnsiChar, every
  integer, Single, Extended, Currency, Comp, `300`, `5000000000`, `1.5`;
  9,290 decided), and three-argument calls (P10), classes and Implicit
  (P11).
- ⚠️ *Return type is never part of overload resolution.* Two routines with
  identical parameter lists that differ only in result type are not distinct
  overloads — the second declaration collides with the first rather than
  extending an overload set. (dcc-verified, dcc32 37.0:
  `function F(X: Integer): Integer; overload;` followed by
  `function F(X: Integer): string; overload;` fails with
  `E2004 Identifier redeclared: 'F'` — the *same* diagnostic dcc32 gives for a
  plain non-overloaded re-declaration, not an overload-specific error; dcc64
  37.0 the same, 2026-10-30, spec audit g3 OvAmb.dpr.) A
  resolver's overload key must be the parameter-type signature only.
  - *What "the same parameters" is* (dcc64 37.0, 2026-11-22; PasTree
    local/probe-park/sa5-exprs o1-o3): the same count and, slot by slot,
    the same type - the MODE does not count: a value, `const`, `var` and
    `out` slot of one type are one slot (`P(X: Integer)` beside `P(out X:
    Integer)`, `P(var X)` beside `P(out X)`: E2004), two untyped slots are
    one (`Z(var X)` beside `Z(const X)`), an untyped one is never a typed
    one's. An alias is its target (`TI = Integer`, LongInt, a Win64
    NativeInt beside Int64: E2004); a distinct `type Integer` is another
    type and overloads. A procedure beside a function of the same
    parameters, and `function H: Integer` beside `function H: string`, are
    E2004 too. The report is at the later declaration, in a program, a unit
    section and a routine's own declarations alike; an implementation that
    completes an interface or `forward` declaration is no second one.
  - *Members* (dcc64 37.0, 2026-11-23; PasTree local/probe-park/sa6-small
    T1-T4): two members of one class, record, object, interface or helper
    with the same parameters by that slot rule are `E2252 Method 'M' with
    identical parameters already exists` at the later - whatever the
    results (`F(X: Integer): Integer` beside `F(X: Integer): string`, a
    procedure beside a function), a `class procedure` beside an instance
    one, a constructor beside a procedure, in different visibility
    sections, two `message` methods, and with or without `overload` on
    either (dcc adds `E2254 Overloaded procedure 'A' must be marked with
    the 'overload' directive` at the later, or `E2267 Previous declaration
    of 'C' was not marked with the 'overload' directive`, when one lacks
    it - the next bullet). Not twins: a generic method beside a plain one (`G<T>(X:
    Integer)`, `G(X: Integer)`), another count (`H(X; Y = 0)` beside
    `H(X)`), a class constructor or destructor beside an instance one
    (`class destructor Destroy` beside `destructor Destroy; override;`, the
    RTL's), and a twin in an ANCESTOR - that one is hidden (`W1010 Method
    'Z' hides virtual method of base type 'TB'` for a virtual one). Two
    `class operator`s of one name and parameters are E2252 too, whatever
    the results - except `Implicit` and `Explicit`, whose result is part of
    the identity: `Implicit(A: TR): Integer` beside `Implicit(A: TR):
    string` compiles, and with the same result it is `E2301 Method
    'Implicit' with identical parameters and result type already exists`.
    dcc places the E2252 after the heading: on the line of its last
    directive, or on the next line when none follows the `;`.
  - *Which declaration is reported without `overload`* (dcc64 37.0,
    2026-11-23; PasTree local/probe-park/sa6-small E1-E8), each at the
    later declaration, twins or not. MEMBERS of one struct are judged each
    on its own against the first: a later member without the directive is
    `E2254 Overloaded procedure 'A' must be marked with the 'overload'
    directive`, else, when the first lacks it, `E2267 Previous declaration
    of 'A' was not marked with the 'overload' directive` - `A(X: Integer);`
    then `A(X: string); overload;` and `A(X: Char); overload;` is E2267
    twice, three without the directive E2254 twice. The ROUTINES of a scope
    (a program, a unit section, a routine's own declarations) keep one
    state instead: until a declaration has said `overload` - the first, or
    one already reported - the next is E2267, after it a later one without
    the directive E2254, so `P(X: Integer);` then `P(X: string);
    overload;` and `P(X: Char); overload;` is one E2267, and three without
    it E2267 then E2254. A `forward` is a declaration like any (`V(X:
    Integer); forward;` beside `V(X: string); overload; forward;` is
    E2267), an implementation completing one is none. The implementation
    section continues the interface's declarations of the name: an
    interface `A(X: Integer); overload;` with `A(X: string)` added in the
    implementation is E2254 there, an interface `B(X: Integer)` with `B(X:
    string); overload;` E2267. A routine twin (the bullet above) is E2004
    alone, with or without the directive on either (`T(X: Integer)` twice:
    E2004, no E2267). A class constructor or destructor is no overload of
    an instance one (`class constructor Create` beside `constructor
    Create(X: Integer)` compiles); a generic method is one (`G<T>(X: T)`
    then `G(X: string)`: E2254). Overloads in an ancestor are not judged
    (6.3.1 above: they need the directive only to join).
    An `override` carries the directive of the method it overrides: with
    `S(X: Integer); overload; virtual;` in the ancestor, `S(X: Integer);
    override;` beside `S(X: string); override;` compiles (the RTL's
    stream and writer classes are full of it) and beside a plain `S(X:
    string);` is E2254; with a plain `virtual` ancestor the override is
    unmarked - `S(X: string); overload;` after it is E2267, before it the
    override is E2254 (local/probe-park/sa6-small E9).
- ⚠️ *An anonymous-method literal argument removes every candidate it cannot
  convert to* — an `of object` or plain procedural parameter, or a
  `reference to` of another signature — so `Make(TNotifyEvent)` beside
  `Make(TProc)` is not a tie for `Make(procedure begin end)`: dcc calls the
  `TProc` one in either declaration order. The rule and its probes are in
  [17.2.1](17-anonymous-methods.md#1721-inline-procedurefunction-literals).
- *Parser impact:* none beyond recording the directive; resolution is semantic.

---

## 6.4 Inlining

### 6.4.1 The `inline` directive

| | |
|---|---|
| **Introduced** | Delphi 2005 |
| **Deprecated** | — |
| **Status** | ✅ Current |

Requests the compiler expand the routine body at the call site.

```pascal
function Min(A, B: Integer): Integer; inline;
```

The `{$INLINE ON | OFF | AUTO}` compiler directive controls whether the `inline`
hint above is honored at each call site that is in scope when the directive is
active (it is a compile-time switch, not per-routine — its setting at the CALL
SITE governs, and it can be toggled between calls in the same file):

- `ON` (the default) — a call to a routine marked `inline` is expanded in place;
  a call to a routine WITHOUT the hint is compiled as a normal call.
- `OFF` — the `inline` hint is ignored everywhere it is in effect; every call
  compiles as a normal call, even to a routine marked `inline`.
- `AUTO` — the compiler may inline **even routines with no explicit `inline`
  hint**, at its own discretion, in addition to honoring explicit hints.

**Semantics & parsing notes**

- `inline` is a **directive** here (note: it is *also* a reserved word in some
  lists — Delphi treats it as a directive in this position). It is a *hint*; the
  compiler may decline.
- ⚠️ *`{$INLINE ON}` vs `{$INLINE OFF}` vs `{$INLINE AUTO}` are independently
  dcc-verified as producing different codegen*, not just accepted syntax.
  (dcc-verified, dcc32 37.0, single-call program `Writeln(Min(3, 5))`:
  under `{$INLINE ON}` with `Min` marked `inline`, generated code is 39000
  bytes; under `{$INLINE OFF}` with the SAME `inline`-marked `Min`, it is
  39016 bytes — 16 bytes more, i.e. the hint was ignored and a real `CALL` was
  emitted. Removing the `inline` marker entirely and compiling under
  `{$INLINE ON}` also yields 39016 bytes — confirming `ON` alone does not
  inline a routine that lacks the hint. Removing the marker but switching to
  `{$INLINE AUTO}` yields 39000 bytes again — the SAME size as the explicit
  `inline` + `ON` case — confirming `AUTO` inlined the call on its own
  initiative, with no `inline` directive present at all.) The exact byte counts
  are toolchain/version-specific; what is confirmed is the ON/OFF/AUTO
  *ordering* and that AUTO's extra behavior (inlining un-hinted routines) is
  real, not merely documented.
- ⚠️ *Cross-unit inlining requires the CALLER'S unit to transitively `uses` every
  unit the inline body itself references* — dcc32 does not pull in a hidden
  dependency just to honor the hint; instead it silently degrades to a normal
  (non-inlined) call and, with `{$HINTS ON}`, emits an explicit compiler Hint
  naming the missing unit. (dcc-verified, dcc32 37.0: unit `UnitA2` has
  `function CallsHelperInline: Integer; inline;` whose body calls `Helper`
  from `UnitB2` (which `UnitA2` itself `uses`); a program that `uses UnitA2`
  but NOT `UnitB2` compiles cleanly but with
  `Hint: H2443 Inline function 'CallsHelperInline' has not been expanded
  because unit 'UnitB2' is not specified in USES list`. Adding `UnitB2` to the
  program's own `uses` clause — nothing else changed — removes the hint and
  shrinks the generated code by 12 bytes, confirming the call really was
  expanded in place once the transitive dependency was visible to the
  CALLER's unit.) This is the mechanism, not a guess: the failure mode is
  graceful (a plain call, never an error) and self-reports via `H2443` whenever
  `{$HINTS ON}` (the default) is active.
- ⚠️ *What "every unit the inline body references" covers, and "transitively"
  does not hold.* (dcc-verified, dcc64 37.0, an inline routine in UnitX per
  case, a caller naming only UnitX.) The caller's OWN `uses` must name the
  unit: a caller that `uses` a UnitZ which `uses` UnitY still gets H2443 for
  UnitY. A unit is needed for: a routine the body calls; a variable or a
  typed constant it reads; a STRING true constant; a local variable's type;
  the routine's own parameter or result type (no other mention needed); a
  member reached through a value (`GetY.V`, V a field of UnitY's class,
  nothing of UnitY named); the declared type of what the body touches
  (`O := GetY`, GetY UnitX's own function returning UnitY's class); a unit of
  UnitX's IMPLEMENTATION `uses`; what an inline routine called by the body
  needs (nested expansion); the body of a property's inline getter when the
  caller reads the property. Not needed (constant-folded): an enum value
  (`Ord(eyB)`), an ordinal true constant, `SizeOf(TRecY)`, a cast of a
  constant (`NativeInt(TY(nil))`). Consequence for tooling: a `uses` entry no
  name of which the unit spells can still be required - dropping it compiles,
  with H2443 and different code.
- ⚠️ *`H2443` in full* (`Inline function '%s' has not been expanded because
  unit '%s' is not specified in USES list`; a hint: `{$HINTS}` alone; dcc64
  and dcc32 37.0, 2026-11-29, local/warnings/probe-b7 i01 - i05, q01, q02,
  r01, r02):
  - **One row per call**, naming ONE unit - the first the body needs that
    the calling unit's own `uses` (either section) does not list, in the
    order the body's text mentions them: `Result := GW + GV + GY` names
    GW's unit, `FV(GW)` FV's, `-GV + GW` GV's. A METHOD's own unit comes
    before anything of its body: a call `Obj.M` from a unit that does not
    list the class's unit names that unit, whatever the body is (`Result :=
    1` too). The units of the routine's parameter, result and local types
    come after the body's (`function F(O: TY): Integer; begin Result := GV;
    end` names GV's unit, with `Result := 7` TY's); a record's field read
    through a value is no mention in the order (`R.A := GW` with R of
    another unit's record type names GW's unit).
  - **The name** is the routine's as its implementation heading writes it:
    `F`, `TType.M`, a helper's `THelper.M`, a property's ACCESSOR
    (`THolder.GetVal` for a read of `Val`, `THolder.SetVal` for a write), an
    operator's internal name (`TRec.&op_Addition`, `TRec.&op_Implicit`). The
    unit is named as its heading declares it (`System.SysUtils`).
  - **Needed**: the unit of a routine, a variable, a typed constant, a
    string constant, a resource string, a class's field, a type named under
    `is` / `as` / `TypeInfo` / `Default`, a type before a member that is code
    or data (`TY.F`). **Not needed** (folded): an enumeration's value, an
    ordinal, real or set constant, a type inside `SizeOf` / `High` / `Low`,
    a cast of a constant, `Length` of a string constant. A unit named only
    as the unit of an ALIAS (`Winapi.Windows.TRect` for `System.Types.TRect`)
    is not the type's; a class-typed result's unit is not needed
    (`function GetControl: TBase; inline` from a unit that never lists
    TBase's), though `O := GetY` into a `TObject` variable needs GetY's
    result type's.
  - **A nested inline call** is judged where the outer body was compiled.
    Expanded there - its unit in the INTERFACE uses of the outer routine's
    unit (or the unit's own routine, implemented earlier) and its own needs
    met there - it leaves the outer body with ITS body's needs (`KD` calling
    `MInlSelf`, whose body calls `MPlain`, needs MPlain's unit; one whose
    body is `Result := 5` needs nothing, so a caller of `Min(A, B)` wrapped
    in an inline routine needs no `System.Math` when the wrapper's unit
    lists it in its interface). Not expanded there - H2445, or H2443 inside
    that unit - the call stays and the outer routine needs the nested one's
    unit.
  - **Said for every inline routine** dcc could expand at all: a recursive
    one, one with `try`, loops, a `var` parameter, managed parameters and
    results, a local buffer. Not for a GENERIC one (a method of a generic
    type, a generic method) and not for a member of a generic type's
    instance named in a body (`FItems.Count` of a `TList<T>` field asks for
    no `System.Generics.Collections`). `inline` is refused outright for a
    virtual or dynamic method (`E2425`), a constructor or destructor
    (`E2442`), an open array parameter (`E2439`), an `asm` body (`E2426`), a
    body calling its nested routine (`E2501`) or naming an
    implementation-only symbol from an interface routine (`E2441`).
  - **`{$INLINE}` and the project's switch.** `--inline:off` (MSBuild's
    `DCC_Inlining=off` - the Debug default of many projects) silences both
    hints everywhere, and no source directive brings them back. `{$INLINE
    OFF}` silences them where it is in effect at the token the hints state
    is read at (below), not at the call: `{$INLINE OFF} X := F; {$INLINE
    ON}` reports, `{$INLINE OFF} end;` does not; `AUTO` is `ON`. A routine
    whose IMPLEMENTATION was read under `{$INLINE OFF}` is no inline routine
    for its callers (no hint, a plain call); one only DECLARED under it
    still is.
  - **Where.** A message of the pass that runs when a routine is complete,
    like the flow analysis's (5.8.7): the row stands on the first line of
    the statement the call is in (the `if` / `for` / `while` / `case` /
    `repeat` line for a call in its heading or its `until`, the argument's
    line for `Exit(F)`, the value's line for an inline `var X := F`), the
    setting is read at the token after the final `end` of the OUTERMOST
    routine, nothing is said after the unit's first error, and a call in
    the branch a constant `if` drops is not reported (one in a `while
    False` body is, and one after `Exit`). Three shapes put the row
    elsewhere and are not modelled by the tools: a multi-line assignment
    that is the first statement of its body (at the call), `with X do
    <one statement>` calling X's method (at the `with`).
  - **Uses cycles.** Whether the body was there when the call was read
    depends on the order the two units were compiled in: when the inline
    routine's unit uses the calling unit back (through any chain,
    implementation uses included), dcc is silent in one order and hints in
    the other (JclStrings calling a JclSysUtils getter: silent; the same
    call from a third unit: H2445). Nothing sure can be said of such a pair.
- ⚠️ *`H2445` in full* (`... because its unit '%s' is specified in USES
  statement of IMPLEMENTATION section and current function is inline
  function or being inline function`; probe-b7 i04, i05, r01, r02): a call,
  in the body of a routine that is itself `inline` - by its declaration or
  by its implementation heading alone, a method too - of an inline routine
  (a property's inline accessor included) whose unit the calling unit lists
  in its IMPLEMENTATION uses only. One row per call, at the line of the
  calling routine's final `end` (a call under `and` / `or` was seen at its
  statement's line instead). It comes before H2443: the callee's own needs
  are not looked at. A non-inline caller in the same unit expands the call
  and is silent; with the unit in the interface uses there is no H2445.
  Under the settings H2443 is under.
- The book additionally states inlining never crosses a CIRCULAR unit reference
  (ch.4 of the audited book, ~p.118); this was not independently probed here —
  no clean two-unit circular-`uses` repro was built — so treat it as
  book-stated, not dcc-verified.

---

## 6.5 Calling conventions

### 6.5.1 Convention directives

| | |
|---|---|
| **Introduced** | Delphi 1+ (`register` default); `winapi` later alias |
| **Deprecated** | — |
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

- All are **directives** (B.4.2). `register` is the Delphi default; `winapi` maps to
  the platform's native API convention (`stdcall` on Win32, etc.). `fastcall` is
  not one: `procedure P fastcall;` is `E2070 Unknown directive: 'fastcall'`
  (dcc64 37.0).
- ⚠️ *Where no `;` separates, only a `CallDirective` may stand* (dcc64 37.0,
  probed 2026-09-27 with every directive word in each position): before a
  routine heading's `;` (`function F(...): Bool stdcall;`, `procedure M
  overload;`), in a procedural type (6.6.1) and before an anonymous method's
  body (17.2.1). The conventions, the legacy `far` and `near`, `varargs`,
  `export`, `assembler`, and `overload` but in an anonymous method (there dcc
  crashes: `F2084 Internal Error: E17608`). A hint there is `E1030 Invalid
  compiler directive` (`procedure P deprecated;`, `function F: Integer
  inline;` alike), any other directive `E2070 Unknown directive` (`procedure M
  virtual;`). Several may run together - `function printf(Fmt: PAnsiChar):
  Integer cdecl varargs; external 'msvcrt.dll';` - and the heading's `;` must
  follow the run (`procedure P stdcall` + `begin` is E2029). After that `;` the
  full directive list applies as usual.
- Several conventions may be written - `procedure cdecl register begin ...
  end`, `procedure of object stdcall; cdecl` - and the LAST one is the
  routine's or the type's: assignment compatibility follows it (`E2009
  Incompatible types: 'Calling conventions differ'`, `E2010` for a literal).
- The shapes of the "where no `;` separates" bullet all ship in the RTL: `function F(...): Bool
  stdcall;` (System.SysUtils.pas), `function(...): HResult stdcall begin` in an
  anonymous method (Vcl.Edge.pas), `...; cdecl varargs;` after one `;`
  (System.Curl.pas).
- ⚠️ *The semicolon after the LAST directive in a run is OPTIONAL* (dcc-verified):
  `procedure A; stdcall` followed directly by the next declaration compiles, as
  do `procedure P; platform deprecated` + `procedure`/`begin`, and
  `function F; external shell32 name 'X'` + newline + the next `function`.
  A parser must treat any following declaration keyword (or body `begin`) as a
  valid terminator for a directive run and for the `external` clause -
  `resourcestring` included: `function GetTick: Cardinal; external
  'kernel32.dll' name 'GetTickCount'` + newline + `resourcestring` compiles in
  both sections (dcc64 37.0, probed 2026-10-10). A `[` is not one: dcc reads a
  following `[..]` as an index of the clause's last expression.
- `safecall` additionally wraps the routine in HRESULT/exception marshalling (COM).
- Mostly codegen, but the parser must accept them in the directive list after a
  heading.

---

## 6.6 Procedural types

### 6.6.1 Procedure/function pointer types

| | |
|---|---|
| **Introduced** | Pascal/D1; `of object` D1; `reference to` Delphi 2009 |
| **Deprecated** | — |
| **Status** | ✅ Current |

Types whose values are routines: plain pointers, method pointers (`of object`),
and closures (`reference to`, ch.17).

**Grammar**

```ebnf
ProceduralType = [ "reference" "to" ] ( "procedure" | "function" )
                 [ "(" [ FormalParams ] ")" ] [ ":" ResultType ]
                 { CallDirective } [ "of" "object" { CallDirective } ] ;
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
  interface-backed closure that can capture locals). Keep the kind on the type
  node — assignment compatibility differs across them.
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
  6.3.1's procedural-types bullet. dcc64 37.0, 2026-11-06 (PasTree
  local/type-conv-2026-11/n5).
- ⚠️ *Writing the NAME of a procedural value in a value position CALLS it* — the
  classic Pascal rule, and the one that decides what `.Member` after it means.
  With `ValueFunc: TFunc<IValue>` (that is, `reference to function: IValue`),
  `ValueFunc.GetValue` means `ValueFunc().GetValue`, so `GetValue` is IValue's
  member and not the closure's — `System.Bindings.Outputs` does exactly this.
  `@ValueFunc` is how the value itself is named instead.

  The same rule applies to an OVERLOADED routine's bare name: it means the
  overload that needs no arguments, and that overload may be an ancestor's
  when the declarations carry `overload` (6.3.1). dcc 37.0: `TLab = class
  ... constructor Create(const A, B: string); overload; end;` then
  `var L := TLab.Create;` compiles and calls `TObject.Create`; without the
  `overload` directive the derived declaration hides the ancestor's and the
  same line is `E2035 Not enough actual parameters`. An all-defaulted
  redeclaration (`function GetOffset(AInclude: Boolean = True): TRect;`)
  is itself callable by name and is the one chosen over an ancestor's
  parameterless `GetOffset: TPoint`.

  The rule holds for a UNIT-LEVEL routine as for a method, wherever the
  bare name is a value - a member qualifier, a `with` target, an inline
  initializer: with `function GetRec(I: Integer): TR1; overload;` declared
  before `function GetRec: TR2; overload;`, `K := GetRec.R2` and `with
  GetRec do K := R2` take the parameterless one. An all-defaulted overload
  is chosen whatever its place in the set: `Get(A, B: Integer): TR2;
  overload;` declared before `Get(A: Integer = 1): TR1; overload;` leaves
  `O.Get.R1` meaning the second. (A parameterless and an all-defaulted
  overload of one name make the bare name `E2251 Ambiguous overloaded
  call`, P2.) dcc64 37.0, 2026-10-12 (local/probe-b34 P1, P2).

  "A value position" is every place the name can only be CALLED, not the
  three above alone: a call statement (`G;`, `Obj.M;`, `TFoo.L;`), an
  operand of an operator (`C.F + H`, `H = 0` - two function names compare
  their results), the value of an assignment (`I := H`, `Result :=
  TFoo.Create`), an argument for a parameter that is not procedural
  (`TakeI(H)` with `TakeI(A: Integer)`). In each the parameterless overload
  runs, wherever the set declares it - `G(A: Integer); overload;` before
  `G; overload;` and a protected `M(Y: Integer); overload; virtual;` before
  a public `M; overload;` alike. Only a PROCEDURAL target selects by its
  signature instead: `P := G` with `P: procedure(A: Integer)` takes
  `G(A: Integer)`, `P0 := G` with `P0: procedure` takes `G`, `F0 := H` with
  `F0: function: Integer` takes `H`, and so does a procedural parameter
  (`TakeP(G)` with `TakeP(P: TPI)`). dcc64 37.0, 2026-11-14
  (PasTree's local/ovl-probe P7: runtime output of every call).
  A set with no routine callable without arguments makes the call
  statement an error: a plain `procedure Foo(X: Integer)` of a used unit,
  or the program's own `Own(A, B: Integer)`, called as `Foo;` is `E2035
  Not enough actual parameters` - in a method body and for a method
  (`M;`) the same - and an overloaded set (`Bar(X: Integer); overload;`
  of a used unit beside nothing parameterless, an implementation-only
  `Baz;` overload the program cannot see) is `E2250 There is no
  overloaded version of 'Bar' that can be called with these arguments`.
  An all-defaulted routine (`Def(X: Integer = 0)`) is called, a
  procedural variable `V;` too. dcc64 37.0, 2026-11-23 (PasTree
  local/probe-park/sa6-small X1-X3).
  Which set: the one the call names, as for a call with arguments (6.3.1).
  A METHOD - `M;`, `Self.M;`, `C.M;`, `TC.CM;` for a class method, `with C
  do M;`, `inherited M;` (not a bare `inherited;`, which passes the
  method's own parameters) - takes its class's routines of the name and,
  while they say `overload`, the ancestors' (an `override` says what the
  method it overrides says): `BO;` in a class declaring `BO(X: Double);
  overload;` over an ancestor's `BO(X: Integer)` / `BO(S: string)`
  overloads is E2250, a plain `P(X: Integer)` hides the ancestor's `P;`
  (E2035), and a routine of the name in a class helper active for the
  class or an ancestor joins the set (`HO;` beside the helper's `HO;
  overload;` compiles). A NESTED routine's set is its own scope's: an
  overloaded nested `NO(X: Integer)` does not reach the program's `NO;
  overload;` nor the enclosing routine's `NO` (E2250), and a method's
  overloaded set does not reach a unit-level routine of the name either
  (`G0;` beside a unit-level `G0;` is E2250). The message names the routine
  as declared (`s1;` reports `'S1'`). A constructor named bare in a method
  (`Create;`) is `E2382 Cannot call constructors using instance variables`
  instead; `TC.Create;` with `Create(X: Integer)` is E2035. dcc64 37.0,
  2026-11-26 (PasTree local/sa10-2026-11/probes/b B1-B3).
  The member after such a qualifier is looked up in the RESULT's type, never
  among the routine's own parameters or locals: with `function Make(Text:
  Integer = 0): TL;` and `function Current: TL; var Count: Integer;`, `S :=
  Make.Text` and `S := Current.Count` read TL's string fields (`Make.Bad2` is
  `E2003`). dcc32 / dcc64 37.0, 2026-10-13 (PasTree audit B41, A4-03;
  local/probe-b41 G16).

  The type need not be named. Written inline in a declaration's type slot -
  `var F: function: TCls`, a record field, an array's element `array[0..1]
  of function: TCls`, an inline `var L: function: TCls := nil` - it is called
  by its name and through `()` exactly as a named `TG = function: TCls` is:
  `F.Nope`, `F().Nope`, `R.F.Nope`, `A[0]().Nope` and `L.Nope` are each
  `E2003 Undeclared identifier: 'Nope'`, a member of TCls, and the
  all-defaulted rule below holds the same (`M: function(X: Integer = 0):
  TCls`, `M.Nope`). dcc64 37.0, 2026-10-29 (PasTree audit B3-38,
  local/probe-park/b338 IP.dpr).

  Two shapes are NOT called this way, and a resolver needs both to stop it: a
  procedural type with a parameter the CALLER must supply, and a `procedure`
  type, which has no result to take a member from. The same
  rule seen from the other side is why a guard may be procedural — `if
  AShouldStop then` on a `reference to function: Boolean` is legal because the
  guard's type is the RESULT (ch.05).
  - ⚠️ *"Must supply" and not "declares none":* a parameter with a DEFAULT is
    supplied by the compiler, so a type whose parameters are all defaulted is
    called by writing its name like any other. dcc-verified in both directions
    on `TF = function(A: Integer = 0): TStyler` — `F.Color` compiles, and the
    same line against `function(A: Integer): TStyler` is `E2035 Not enough
    actual parameters`. A resolver that tests for the PRESENCE of a parameter
    list therefore stops one shape too early; the test is whether any parameter
    lacks a default. (Component libraries reach for this deliberately: a global
    `function(AControl: TControl = nil): TStyleServices` reads as a value at
    every call site that wants the default.)
- `of object` and `reference to` use the directives/reserved words `object` and
  `reference`; `reference` is a directive (B.4.2). `reference to` is a type
  declaration's alone: `var V: reference to procedure;` is `E2003 Undeclared
  identifier: 'reference'` (dcc64 37.0).
- ⚠️ *The directives stand in two places* (dcc64 37.0, probed 2026-09-27):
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
  stdcall` are one type (the same `E2009 Calling conventions differ` against a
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
| **Introduced** | `external` D1; `delayed` Delphi XE2; `varargs` D-early |
| **Deprecated** | — |
| **Status** | ✅ Current |

Binds a routine to an external library function instead of a Pascal body.

**Grammar**

```ebnf
ExternalDecl = "external" [ ConstExpr ]            (* library name *)
               { "name" ConstExpr | "index" ConstExpr  (* each at most once, *)
               | "dependency" ConstExpr { "," ConstExpr }  (* in any order *)
               | "delayed" } ";" ;
```

**Example**

```pascal
function MessageBox(hWnd: HWND; lpText, lpCaption: PChar; uType: UINT): Integer;
  stdcall; external 'user32.dll' name 'MessageBoxW';
```

**Semantics & parsing notes**

- An `external` routine has **no `Block`** — the body is the OS/library symbol.
- `name`/`index` (directives) select the imported symbol; `delayed` defers load
  until first call. `varargs` (with `cdecl`) allows C-style variadic calls.
- ⚠️ *A `delayed` import's DLL/symbol lookup happens at the FIRST CALL, not at
  process load* — if the library or symbol cannot be resolved at that point,
  dcc32 raises `EExternalException` right there (an ordinary, catchable
  exception), rather than failing to load the executable at all. (dcc-verified,
  dcc32 37.0: `procedure NoSuchProc; external 'NoSuchLib_ZZZ.dll' name
  'NoSuchSymbolZZZ' delayed;` compiles cleanly — with a `W1002` warning that
  `delayed` is platform-specific — and calling `NoSuchProc` for the first time
  raises `EExternalException` with message `External exception C06D007E`,
  caught by an ordinary `except on E: Exception` handler around the call.)
- `dependency` (directive) lists additional libraries the import needs at link
  time — used mainly by the mobile/posix toolchains
  (`external libc name 'dlopen' dependency 'dl'`).
- *Clauses (dcc64 37.0 and the Android / macOS compilers, probed):* `name` and `index` may both be given, and the clauses
  may come in ANY order - `external 'k' index 3 name 'Q'`, `external 'k' delayed name 'Q'` and `external 'k' name 'Q'
  delayed` all compile. Each clause is accepted ONCE: a repeated `name`, `index` or `delayed` is E1030. The library
  expression is the first expression after `external` unless that word is `name`: `external name 'Q'` has no
  library (it parses; E2065 is the separate "unsatisfied forward or external declaration"), while `external index 3` and
  `external delayed` read `index` / `delayed` as the library's EXPRESSION - an undeclared identifier, E2003. `dependency` is accepted
  by the non-Windows compilers only (Win64: E2070 unknown directive) and `delayed` by the Windows ones only (the Android and
  macOS compilers: E2070); a list of values follows `dependency`, comma-separated, before or after `name`.
- ⚠️ *`external` may COMPLETE a declaration.* An interface-section routine is completed in the implementation by a
  header carrying `external` - the shape of every DLL import unit - and so is a class's method: `function TFoo.Bar(A:
  Integer): Cardinal; stdcall; external 'kernel32.dll' name 'GetTickCount';`. The completing header may omit the
  parameter list as a forward's completion may (6.1.2): `function Tick3; external ...` and `function TQ.Baz; external
  ...` both compile (dcc64 37.0, probed 2026-10-11). Such an implementation has no body, so "the header with a body" is
  not the test for "the implementation half of a pair": a qualified header, or one carrying `external`, is one too.
- *AST:* `Routine { …, external: { lib?, symbol?, index?, dependency[]?, delayed } }`.

---

## 6.8 The `noreturn` directive

| | |
|---|---|
| **Introduced** | 13.0 Florence (2025) |
| **Deprecated** | — |
| **Status** | ✅ Current |

Marks a routine that never returns to its caller (always raises/halts), enabling
better flow analysis.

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
  2026-10-30 (spec audit g3, local/probe-park/spec-audit/g3 NoRet.dpr).
- *What the flow analysis makes of it* (5.8.2, 5.8.3; dcc64 / dcc32 37.0,
  2026-11-29, PasTree local/warnings/probe-b8 a03, a07): after the call
  nothing is reached - no W1036 for what follows, no W1035 for a way that
  ends in it - and a store before it is dead unless a handler reads it. An
  overloaded noreturn routine named without arguments (`RaiseLastOSError;`)
  is one when every overload carries the directive. The RTL's own: `Abort`,
  `RaiseLastOSError`, `OutOfMemoryError`, `ConvertError`, `System.Error`,
  `RunErrorAt`, `ErrorAt`, `EndThread`, `VarCastError`, `VarInvalidOp`
  and the intrinsics `Halt`, `RunError`.
- *AST:* flag `noReturn: true` on the routine node.

---

## 6.9 Nested routines

| | |
|---|---|
| **Introduced** | Pascal (pre-1995) |
| **Deprecated** | — |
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

- Nested routines create a lexical scope chain — the resolver must allow `Inner`
  to see `Outer`'s locals (captured via a static link / frame pointer).
- ⚠️ *A nested routine is no value of a plain procedural type:* `G := Inner`
  with `G: procedure` and `Take(Inner)` against `Take(P: TP)` are `E2094
  Local procedure/function 'Inner' assigned to procedure variable`. A
  `reference to` type does not take it either - `R := Inner` with `R:
  TProc` and `TakeR(Inner)` are `E2555 Cannot capture symbol 'Inner'` (17.3.1;
  corrected 2026-11-21: NestP2 had shown them silent only because its
  earlier E2094 hides them, see below). One door stays open: `@Inner` is
  accepted even for the plain type (`G := @Inner`, `Take(@Inner)`, `Ptr :=
  @Inner` compile without a diagnostic). dcc64 37.0, 2026-10-30
  (spec audit g3, local/probe-park/spec-audit/g3 NestP.dpr, NestP2.dpr).
  The same E2094 for a nested FUNCTION against a function type (`F := NF`
  with `F: function: Integer`). A nested function whose RESULT is the
  procedure type is no candidate (`G := InnerF` with `function InnerF: TP`
  is `E2010 Incompatible types: 'procedure, untyped pointer or untyped
  parameter' and 'TP'`), and against an `of object` type a nested routine
  is `E2009 Incompatible types: 'method pointer and regular procedure'`.
  Each E2094 is reported (two routines, two rows); an E2555 is not
  reported once an E2094 stands before it (NestP2 reports its line 7
  alone, while the same `R := Inner` with `R: TProc` alone is E2555).
  dcc64 37.0, 2026-11-21 (PasTree's local/probe-park/sa4-flow N1, N2, P3,
  P10).
- ⚠️ *A deprecated FIRST overload of a nested set warns at every call of
  the set.* With nested `N(A, B: IFoo); overload; deprecated 'X';` declared
  before nested `N(const A, B: string); overload;`, `N(S, S)` runs the
  string one and still reports `W1000 Symbol 'N' is deprecated: 'X'`; the
  same pair at unit level, or as methods, warns only where the deprecated
  overload is chosen, and a nested set whose deprecated overload is the
  second warns only there too. So a W1000 at a call of a nested overload set
  is no evidence of which overload the call binds (6.3.1 decides that).
  dcc64 37.0, 2026-11-14 (PasTree's local/ovl-probe P1, P2).
- *AST:* nested `Routine` within the parent's declaration sections.

---

## 6.10 Inline assembly (`asm … end`)

| | |
|---|---|
| **Introduced** | Turbo Pascal / Delphi 1; x64 support XE2; not supported on ARM targets 🧪 |
| **Deprecated** | — |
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
  **not Object Pascal** — it is BASM (built-in assembler) with its own lexical
  rules: `@@Label:` local labels, register names, `$`-hex and Intel-style `0FFh`
  hex, `//` and `{ }` comments still valid. A parser should treat the body as an
  opaque token stream: scan for the closing `end` at nesting level 0, honouring
  string/comment boundaries. Do **not** try to parse it as Pascal.
- ⚠️ *Closing-`end` detection must treat `@` as a word character:* BASM labels
  may be NAMED `END` — `JS @@END` / `@@END:` ship in Vcl.Graphics.pas — so the
  scan for the closing `end` must require the preceding character to be neither
  an identifier character **nor `@`**. BASM also accepts double-quoted strings
  (`CMP AL,"'"`, System.SysUtils.pas).
- ⚠️ *Conditional compilation decides where the body ends - a lexer alone
  cannot.* Only LIVE text switches the mode: a live `asm` opens it, a live
  `end` closes it; an `asm` or `end` in a skipped branch does neither
  (`function R: Cardinal; {$IFDEF FPC} asm {$ENDIF}` followed by a real
  `asm ... end;` compiles, and so does an `end` inside a skipped branch of an
  asm body). Skipped text is always scanned as Pascal, inside an asm body
  too: `{$IFDEF NEVER} cmp al, "{" {$ENDIF}` there opens a `{` comment that
  swallows the `$ENDIF` (`E2280 Unterminated conditional directive`), and so
  does a skipped `"'"` (a Pascal string to the end of the line), while a
  skipped `'x{'` is a string. The mode runs on through `{$I}`: an include
  inside an asm body is BASM text (`"'"` there compiles), and an `end` in the
  included file closes the includer's body (dcc32 37.0, probed 2026-09-29).
- Pascal names in BASM operands are bound by the name resolution order
  (§3.3.2) from the routine the body belongs to, and a name nothing declares
  is `E2003` (dcc32 / dcc64 37.0, 2026-11-14 - every binding below shown by
  a `deprecated` declaration's `W1000`, PasTree local/probe-asm P1-P6):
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
    `TSmallBlockType([EBX]).BlockTypeLocked` (GETMEM.INC); in
    `TTypeInfo.Name[ECX+1].TTypeData.PropCount` (System.TypInfo)
    `TTypeData` is no member of `Name`'s type, so it is the type, and
    `PropCount` its field. After `[EAX].` or `+` the name starts afresh:
    `[EAX].TFoo.FBar` looks `TFoo` up, and `[EAX].FBar` finds Self's field
    `FBar`, or a global.
- Platform-gated: x86/x64 only; ARM/ARM64 compilers reject `asm` (RTL guards these
  blocks with `{$IFDEF}`s — 53 uses in RTL 13 sources). The old `assembler`
  directive on headings is accepted and ignored (legacy).
- ⚠️ *Win64 takes asm only as a whole routine body:* `procedure P; begin asm
  NOP end; end;` is `E1025 Unsupported language feature: 'ASM'` and then
  `E2029 ';' expected but 'ASM' found` under dcc64, which compiles
  `procedure P; asm NOP end;`; dcc32 compiles both. A parser may accept the
  statement form everywhere (it is Win32 code), but a Win64 analysis that
  reports nothing for it is more lenient than the compiler. dcc32 / dcc64
  37.0, 2026-10-31 (PasTree audit E1-09, local/probe-park/specfu/E1-09
  A1.dpr, A2.dpr).
- *AST:* `AsmStmt { rawTokens / sourceRange }` as a statement node or routine body.
