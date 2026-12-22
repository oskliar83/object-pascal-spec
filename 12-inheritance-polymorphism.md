# 12 - Inheritance & Polymorphism

Single inheritance, the virtual-method model (`virtual`/`override`/`dynamic`/
`reintroduce`), abstract and sealed/final modifiers, message methods, and the
runtime type operators `is`/`as`.

Builds on [ch.11](11-classes.md). The syntax and precedence of `is`/`as` are
[ch.04 §4.9](04-expressions-operators.md#49-type-test--type-cast-operators-is-as)'s;
their class operands are 12.4.1's, their interface operands 14.5.1's.

## Chapter grammar umbrella

The chapter's productions stand in their sections: `InheritedExpr` (12.1.2)
and `MessageMethod` (12.3.1). The class head - `"class" [ "abstract" |
"sealed" ] [ Heritage ]` - is `ClassType`'s (ch.11 umbrella); a method's
directives, their order and which goes with which are `MethodDirectives`'
(11.1.3), which kind of type takes which of them is the table of 11.6, and
the sections of 12.2 and 12.3 say what each directive means.

---

## 12.1 Inheritance

### 12.1.1 Single inheritance

| | |
|---|---|
| **Introduced** | Delphi 1 (1995) |
| **Deprecated** | - |
| **Status** | ✅ Current |

A class extends exactly one ancestor (default `TObject`), inheriting its members
and adding/overriding.

**Example**

```pascal
type
  TAnimal = class
    procedure Speak; virtual;
  end;
  TDog = class(TAnimal)        // single ancestor
    procedure Speak; override;
  end;
```

**Semantics & parsing notes**

- ⚠️ *The heritage list is one class, then interfaces, each once* - single
  inheritance; several interfaces are ch.14's (dcc64 37.0, 2026-11-29).
  Only the WHOLE list can be omitted, and the ancestor is then `TObject`
  (11.1.1); a written list starts with the ancestor. A first entry that is
  no class - an interface (`TFoo = class(IInterface)`; the same body under
  `class(TObject, IInterface)` compiles), `Integer`, a record, an `object`
  type, a `class of` type - is `E2021 Class type required` (the rule for
  every kind of type is the next bullet); a
  second class (`class(TA, TB)`) `E2205 Interface type required`; an
  interface listed twice (`class(TA, IFoo, IFoo)`) `E2208 Interface 'IFoo'
  already implemented by 'TC'`. The ancestor may be a NESTED type named
  through its outer one, of another unit too (`TMemoSettings =
  class(TSettingsInfo.TCustomSettings)`; 11.4.1).
  The list has no empty entry: `class()` and `class(TObject,)` are `E2029
  Identifier expected but ')' found` (dcc64 37.0, 2026-12-02).
  Each of these rows stands at the item it names, on that item's line when
  the list runs over several. A later item is an interface or a method
  reference type - `class(TInterfacedObject, TProc)` compiles and the class
  implements `TProc` (17.1.1) - but not a dispinterface (14.1.2) and not a
  type parameter under any constraint: `TG<T: class> = class(T)` is E2021,
  `TG<T: IFoo> = class(TInterfacedObject, T)` E2205. An alias of an
  interface is that interface (`IBar = IFoo; class(TInterfacedObject, IFoo,
  IBar)` is E2208 naming `IFoo`), a `type IFoo` copy another one (it
  compiles), and so are two instances of one generic interface with
  different arguments (`IG<Integer>, IG<string>` compile; `IG<Integer>`
  twice is E2208 naming `'IG<Integer>'`). dcc64 37.0, 2026-12-02.
- ⚠️ *The ancestor is of the type's own kind* - for every kind of type
  that has one (dcc64 37.0, 2026-12-20):

  | The type | Its ancestor | Anything else |
  |---|---|---|
  | a class | a class | `E2021 Class type required` |
  | an interface (14.1.1) | an interface | `E2205 Interface type required` |
  | an `object` (11.5) | an object type | `E2019 Object type required` |
  | a class helper (15.3.1) | a class helper, of the helped class or of an ancestor of it (E2294 otherwise) | `E2022 Class helper type required` |

  A record and a record helper take no ancestor at all - `record(TB)` is
  `E2029 'END' expected but '(' found` and `record helper(TH0) for TR` a
  syntax error too - and a dispinterface none either (E2228, 14.1.2;
  dcc64 37.0, 2026-12-21). Three facts hold for all four rows:
  - *the type itself* as its own ancestor is `E2086 Type 'TC' is not yet
    completely defined` (`TC = class(TC)`, `IA = interface(IA)`, `TO1 =
    object(TO1)`, `TH = class helper(TH) for TC`) - the incomplete type of
    3.3.2; a class left as a forward is incomplete the same way (11.1.1);
  - *an ancestor declared LATER in the section* is `E2003 Undeclared
    identifier` at the heritage, and its later declaration is then `E2004
    Identifier redeclared` - the error symbol of 3.3.2 (`TO2 =
    object(TLater) end; TLater = object end;`, an interface and a class
    alike); the idiom that follows from it is 11.1.1's;
  - *a `sealed` ancestor* is `E2353 Cannot extend sealed class 'TA'`
    (12.2.5), for an `object sealed` too, and through an alias.
- *In a method body an inherited member ranks with the class's own* -
  before the unit's declarations, the used units' and the predefined names
  (3.3.2, step 3): a bare `GetFileNames(X)` in a descendant's method
  is the ancestor's one-parameter method although the implementation
  section declares a four-parameter procedure of the name right beside it,
  and a bare `Word` is an inherited `property Word: string`, not the type.
- ⚠️ *A descendant's value is assignment-compatible with a variable of an
  ancestor's type, not the reverse* (2.6.1): with `TAnimal = class; TDog =
  class(TAnimal);` and `A: TAnimal; D: TDog;`, `A := D;` compiles and `D
  := A;` is `E2010 Incompatible types: 'TDog' and 'TAnimal'` - the reverse
  takes a checked `as` or an unchecked hard cast (12.4.1). dcc32 37.0.
- *AST:* `ClassType { ancestor, interfaces[] }`.

### 12.1.2 `inherited`

| | |
|---|---|
| **Introduced** | Delphi 1 |
| **Deprecated** | - |
| **Status** | ✅ Current |

Calls the ancestor's implementation of the current (or a named) method.

**Grammar**

```ebnf
InheritedExpr = "inherited" [ Ident ] { Selector } ;
                (* the Designator of B.8 whose head is "inherited"; the
                   arguments of a named call are its first Selector; a
                   statement or a value *)
```

**Example**

```pascal
procedure TDog.Speak;
begin
  inherited;            // calls TAnimal.Speak (same name & args)
  Writeln('Woof');
end;
```

**Semantics & parsing notes**

- ⚠️ *A named `inherited X` names a METHOD or a PROPERTY* of an ancestor:
  `inherited M;` and `Z := inherited P;` compile, while a field (`inherited
  F := 1`), a class var, a nested type (`SizeOf(inherited TN)`) or a class
  constant (`inherited K`) is `E2096 Method identifier expected` (dcc64 37.0,
  2026-10-15), at the name.
- ⚠️ *Bare `inherited`* (no name) calls the ancestor method of the **same name**,
  forwarding the **same arguments**. `inherited Foo(x)` names an explicit ancestor method.
- ⚠️ *Bare `inherited` takes selectors directly:* `inherited.AsExtended` -
  a selector chain may follow the bare form.
- ⚠️ *A bare `inherited` is a value:* the call of the method it names, typed
  by that method's result - `Result := inherited + 1` over an ancestor `V:
  Integer` returning 7 gives 8, and `I := inherited.X` reads the X of the
  record the ancestor's `G: TR` returns.
- *A bare `inherited` with no method to call* (dcc64 37.0, 2026-11-29).
  As a STATEMENT, where no ancestor has a method of the method's name,
  `inherited;` compiles to nothing - in a procedure, a function, a `class
  ... static` method, a record's method and a method of an
  `object` with no ancestor. As a VALUE the same `inherited` is an error:
  `Result := inherited + 1` is `E2008 Incompatible types`, `Result :=
  inherited` `E2010 Incompatible types: 'Integer' and 'procedure, untyped
  pointer or untyped parameter'`. Where the ancestor HAS a method of the
  name that does not take the method's parameters - `procedure P;` over the
  ancestor's `P(X: Integer)`, `function G(A: Integer)` over its `G` - the
  bare `inherited` is `E2008`, statement or value.
- *A named `inherited X` is looked up from the ancestor*, never in the
  class itself: `inherited Nope` is `E2003 Undeclared identifier: 'Nope'`,
  and so is `inherited Q(A)` when only the class itself declares `Q`; in a
  record's method and in an ancestor-less `object`'s every name is E2003.
  dcc64 37.0, 2026-11-29.
- ⚠️ *A named `inherited X` needs a `Self`:* in every routine that has
  none (the list of 11.3.3) it is `E2075 This form of method call only
  allowed in methods of derived types`, whatever `X` is, an undeclared
  name included - a `class ... static` method of a class, of a record and
  of a helper, a class constructor and a class destructor, a `class
  operator`, a routine nested in one of them. The BARE form is accepted
  in all of those: it calls the ancestor's method of the name, or compiles
  to nothing (above). In a unit-level routine there is no `inherited` at
  all: bare or named it is E2075. With a `Self` the name is looked up as
  above, and an instance member found in a class method is refused by its
  kind (`inherited M` there is E2076, `inherited P` E2233 - 11.3.1). dcc64
  37.0, 2026-11-29 (the static method of a class, the unit-level routine),
  2026-12-20 (the others; the class destructor and the nested routine
  2026-12-21).
- ⚠️ *Inside a nested routine* (or an anonymous method) of a method, a bare
  `inherited` still means the enclosing **method** - its name and its
  arguments, not the nested routine's. In `procedure TN.Fin; procedure Inner;
  begin inherited; end;` it calls TBase.Fin, though TBase declares an `Inner`
  too; in `function TN.W(A: Integer): Integer; function Sub(B: Integer):
  Integer; begin Result := inherited + B; end;` it passes W's `A` (W(4)
  is `40 + 1`).
- ⚠️ *The arguments a bare `inherited` passes are the method's DECLARED
  parameters*, which the implementation of a non-overloaded method may leave
  unwritten: `procedure TDer.Foo; begin inherited; end;` for a declared
  `procedure Foo(A: Integer);` calls TBase's `Foo(A: Integer)`, not the
  parameterless `Foo` overload beside it.
- ⚠️ *Which method a bare `inherited` calls:* the one of the method's own
  SIGNATURE in the set a call of the name would choose among, looked up from
  the ancestor (6.3.3). dcc64 37.0, 2026-12-21.
  - *The set* is the nearest ancestor level that declares the name - a helper
    of that ancestor in front of the type's own declarations (15.3.3) -,
    joined by the levels above while each says `overload`; an `override`
    says what it overrides says, a level without the directive joins and ends
    the walk. The level the set STARTS at is the nearest with a routine of
    the name the method's class can see - a wholly hidden level before it is
    passed over (the `inherited` of `TC.Same(X: Integer)` over another
    unit's `TB` with a private plain `Same(X: Integer)` runs TA's). Past
    that level no visibility is asked at all (6.3.3): a hidden level without
    `overload` ends the walk (`E2250` where TA's method of the signature
    lies behind it), and a hidden method of the SAME signature at a joined
    level is the one that is run - a private method of another unit's
    ancestor, called with no row (by the program's output; the access check
    a named call makes is not made here - a gap of the compiler, and what
    the program does). A field or a property of the name at a joined level
    is climbed through. With
    `TA.F(X: Integer): TRA; overload`, `TB = class(TA) F(S: string): TRB;
    overload` and `TC = class(TB)`, the `inherited` of `TC.F(X: Integer)`
    runs TA.F - TB's overload of the same parameter count is not it; with a
    second `TB.F(D: TObject)` overload alike, with TB's `F(S: string);
    override` of TA's other overload alike, and where TA's `F` carries no
    `overload` (it joins, and ends the walk). With TB's `F(S: string)` a
    plain declaration the walk ends there: `E2008`. `TH = class helper for
    TA` declaring `F(X: Integer)` is what `inherited` runs in a `TC =
    class(TA)`; the helper's `F(X: Integer); overload` beside TA's own
    `F(S: string); overload` alike; a helper's plain `F(S: string)` hides
    TA's own `F(X: Integer)` (`E2008`).
    *A set whose head is a helper's is `E2008` whatever it says:* with `TH
    = class helper for TA` declaring `K(S: string); overload` - or two
    overloads - beside TA's `K(X: Integer); overload`, the `inherited` of
    `TC.K(D: Double)` is E2008, where without the helper it is E2250; a
    helper of a level ABOVE the head (`TA.R(X: Integer); overload` over
    T0's `R` and T0's helper's `R(S: string); overload`) leaves it E2250.
    dcc64 37.0, 2026-12-21.
  - *The signature* is the one an `override` repeats (12.2.1): procedure or
    function, class or instance, the parameter count, each parameter's mode
    and type, the result type. Parameter names do not count and an alias is
    its type (`F(X: TInt)` for `TInt = Integer`). Nothing converts: over an
    ancestor's `F(D: Double)`, `F(const X: Integer)`, `F(X: Byte)`, `F(X:
    TInt2)` (`TInt2 = type Integer`), `F(O: TObject)` for a `TFoo`, `F(S:
    AnsiString)` for a `string`, `F(X: Integer; Y: Integer = 0)`, a result
    of another type, a procedure for a function and a class method for an
    instance one, the `inherited` of `F(X: Integer)` is `E2008 Incompatible
    types`, statement or value; where the set it was looked for in says
    `overload` the row is `E2250 There is no overloaded version of 'F' that
    can be called with these arguments` (`F(X: Double); overload` beside
    `F(S: string); overload` - the Double one is not chosen as a call
    `F(X)` would choose it). A generic ancestor's method is compared as
    instantiated: `TC = class(TG<Integer>)` with `F(X: Integer)` calls
    `TG<T>.F(X: T)`, and under `TG<string>` it is E2008 - E2250 where
    TG's `F` says `overload`. Every part of the signature is read in the
    instance: the result (`R(X: Integer): T`), a `var X: T`, a `const X:
    TArray<T>` against `TArray<Integer>`, and the arguments an ancestor
    in between passes on (`TP<K, V> = class(TG<V>)`, `TE =
    class(TP<string, Integer>)`: `Q(A: string; B: Integer)` is `TP.Q(A:
    K; B: V)`). A type parameter is the type it names and no other: in
    `TM<U> = class(TG<U>)` the `inherited` of `F(X: U)` calls
    `TG<T>.F(X: T)` and that of `G(X: Integer)` over `G(X: T);
    overload` is E2250; in `TN<U> = class(TG<Integer>)`, `F(X: U)` is
    E2008. dcc64 37.0, 2026-12-21.
    A constructor is a method here like any other: `Create(X: Integer)`
    over `TObject` or `Exception` with a bare `inherited` is E2008, over
    `TThread` or `TList<Integer>`, whose constructors say `overload`,
    E2250. In a class constructor and a class destructor the bare form
    calls nothing and is accepted, whatever the ancestors declare.
    dcc64 37.0, 2026-12-21.
  - *An ABSTRACT method of the signature* is found and not called: the
    statement `inherited;` compiles to nothing (a run prints the
    descendant's lines alone), and as a value it is the `E2010 ... and
    'procedure, untyped pointer or untyped parameter'` of a method that is
    not there. The value's rows are a procedure's in each position: E2010
    naming the target's type where it is assigned or passed (`Result :=
    inherited`, `D := inherited` for a Double, a Variant, a Pointer;
    `Take(inherited)`), `E2008` as an operand (`inherited + 1`,
    `inherited = 1`), `E2089 Invalid typecast` in `Integer(inherited)`
    and `E2018 Record, object or class type required` before a selector
    (`inherited.X`, `inherited.Free`). dcc64 37.0, 2026-12-21.
  - A NAMED `inherited F(1)` is a call: its arguments choose in the same
    set by the ranking of 6.3.5 (`inherited F(1)` reaches TA's `F(X:
    Integer)` over TB's `F(S: string); overload`, and with TB's plain it is
    `E2010 'string' and 'Integer'`).
- ⚠️ *In a helper's method* (15.3.1) no helper of the extended type is ever
  what `inherited` means - neither the helper itself nor its ancestor
  helpers. A named
  `inherited X` is the **extended type's own** X, declared there or
  inherited; a bare `inherited` is the method of the method's name in the
  extended type's **ancestor**. With `TH0 = class helper for TMid` declaring
  `St`, `TH = class helper(TH0) for TMid` declaring `St` and `Fin`, and TMid
  overriding TBase's virtual `St`: in TH.St, `inherited St` runs TMid.St and a
  bare `inherited` TBase.St; in TH.Fin a bare `inherited` runs TBase.Fin.
  Since a helper's method hides the
  extended type's method of the same name for every caller (15.3.3), this is
  how a helper "patches" a method and still calls the original.
  - *The bare form's set there is ONE level's* (dcc64 37.0, 2026-12-21):
    the nearest level above the extended type that declares the name - a
    helper of that ancestor in front of the ancestor's own methods, and
    then alone - with nothing joined from above, whatever says
    `overload`. With `THB = class helper for TBase` declaring `A(X:
    Integer)`, `TMid = class(TBase)` and `TH = class helper for TMid`,
    the `inherited` of `TH.A(X: Integer)` runs THB.A, not TBase.A (a run
    prints it); over THB's `G(S: string); overload` and TBase's `G(X:
    Integer)` the `inherited` of `TH.G(X: Integer)` is `E2008` - a
    class `TD = class(TBase)` reaches TBase's there; over `TBase.S(B:
    Boolean); overload` and `T0.S(X: Integer); overload` the
    `inherited` of `TH.S(X: Integer)` is `E2250`. The rows are the
    class's: E2008 over a plain set or a helper's, E2250 over the level's
    own overloaded one, nothing over an abstract method or where no
    level declares the name - and `Result := inherited` then is the E2010
    of a procedure, in a record helper too.
- ⚠️ *In a `message` method* (12.3.1) a bare `inherited` calls the ancestor's
  handler for the **same message id**, whatever its name, and DefaultHandler
  when there is none - the name rule above does not apply there. The id is
  compared by VALUE: with `message MBase + 1` in TBase.WMFoo and in
  TMid.MyFoo, MyFoo's bare `inherited` runs WMFoo, and TMid.MyBar's (`MBase +
  2`, no ancestor handler) runs TBase.DefaultHandler (dcc64 37.0, 2026-10-30).
  No signature is compared: over an ancestor's method of the name with
  other parameters (`WM2(var M: TMsg; X: Integer)`, a function `WM5`), a
  handler of the id under another name and another parameter type, the
  bare `inherited` of a `message` method compiles; a method that is not
  one (`Nm6(var M: TMsg; X: Integer)` over the ancestor's `Nm6(var M:
  TMsg); message 6`) follows the name rule - `E2008` (dcc64 37.0,
  2026-12-21).
- *Evidence:* dcc64 37.0, 2026-10-12, for the value, declared-arity, helper
  and nested-routine rules.
- `inherited` is a **reserved word** (§B.4.1) and may appear as the head of a
  `Designator` (§B.8).
- *AST:* `Inherited { methodName?, args? }`.

---

## 12.2 Virtual methods & polymorphism

### 12.2.1 `virtual` / `override`

| | |
|---|---|
| **Introduced** | Delphi 1 |
| **Deprecated** | - |
| **Status** | ✅ Current |

`virtual` enables late binding via the VMT; `override` replaces an inherited
virtual method while remaining polymorphic.

**Semantics & parsing notes**

- ⚠️ *What an `override` overrides* - the inherited virtual method of its
  own SIGNATURE, found as a call of the name finds its candidates (dcc64
  37.0, 2026-11-29). To diverge on purpose a class writes `reintroduce`
  or `overload` instead.
  1. *The signature* is the head (procedure or function), class or
     instance, the parameter count, each parameter's mode (value, `const`,
     `var`, `out`) and type, the result type and the calling convention.
     NOT part of it: parameter NAMES (`V(Y: Integer); override` over `V(X:
     Integer)` compiles), default values (`W(X: Integer = 2); override`
     over `= 1` compiles, and a call `A.W` takes the default of the STATIC
     type: 1 through a `TA` variable, 2 through a `TB`, both running TB.W),
     and visibility (a `private` override of a `public` virtual compiles,
     and the base-typed call still dispatches to it).
  2. *The candidates* are the declarations a CALL of the name would see
     from the direct ancestor - the walk of 6.3.3, which ends at the first
     class that declares the name WITHOUT `overload`, whatever that
     declaration is (an `override` says what the method it overrides
     says). An override
     of one overload in between hides none of the others: a middle class's
     `ChangeScale(M, D: Integer; isDpiChange: Boolean); override` leaves
     the root's `ChangeScale(M, D: Integer); overload; dynamic` for a
     descendant's `ChangeScale(M, D: Integer); override`. A `class
     constructor` / `class destructor` of the name takes no part:
     `destructor Destroy; override` beside a `class destructor Destroy` of
     an ancestor overrides TObject's. A declaration the class cannot SEE
     is no candidate: a `private` virtual method is overridden by a
     descendant of the same unit and is `E2137 Method 'PrivV' not found in
     base class` for one of another unit, a `strict private` one is E2137
     in its own unit too; `protected` and `strict protected` methods of
     another unit's ancestor are overridden (dcc64 37.0, 2026-12-21). The
     overrides of two overloads need no `overload` of their own:
     `procedure Ov(A: Integer); override; procedure Ov(const A: string);
     override;` over `Ov(A: Integer); overload; virtual;` and `Ov(const A:
     string); overload; virtual;` compiles, both written or one.
  3. *The first candidate of the signature decides.* Declared `virtual`,
     `dynamic`, `override` or `message N` (`procedure M(var Msg: Integer);
     override` over `message 5` compiles): it is overridden. `final`:
     `E2352 Cannot override a final method` (12.2.5). None of those words
     - a plain method, a `class ... static` one: `E2170 Cannot override a
     non-virtual method`.
  4. *With no candidate of the signature, the declaration the search ended
     at decides.* A virtual method, one declaration and not overloaded:
     `E2037 Declaration of 'V' differs from previous declaration`,
     whichever part of the signature differs - a parameter's type (`V(X:
     string)` over `V(X: Integer)`), the result (`R: Byte` over `R:
     Integer`), class against instance (`procedure C; override` over
     `class procedure C; virtual`), one parameter mode against another, a
     parameter more, a procedure over a function, the calling convention
     (`procedure CC(X: Integer); override; stdcall;` over a `register`
     virtual). An override that writes NO convention takes the virtual
     method's: `function QueryInterface(const IID: TGUID; out Obj): HResult;
     override;` over TComponent's `virtual; stdcall;` compiles (dcc64 37.0,
     the VCL's own TCustomForm). A method that is not virtual, a field, a constant or a
     nested type of the name: E2170. A property of the name, an overload
     set without the signature, and no declaration at all: `E2137 Method
     'Nope' not found in base class`.

  So a class in between that declares the name without `overload` ends the
  search for every class below it, whatever the ancestors above it hold.
  With `TA.Draw; virtual` and `TC = class(TB) procedure Draw; override;`:
  a `TB = class(TA)` declaring `procedure Draw(X: Integer);` (with
  `reintroduce` or without), `procedure Draw; reintroduce;`, a field
  `Draw: Integer`, `const Draw = 1` or `type Draw = Integer` makes TC's
  line E2170; `procedure Draw(X: Integer); virtual;` (with `reintroduce`
  or without) makes it E2037; a property `Draw` E2137; and `procedure
  Draw(X: Integer); overload;` leaves `TA.Draw` to be overridden.
- Redeclaring a virtual method with no directive is legal and warned:
  `W1010 Method 'Hid' hides virtual method of base type 'TA'` (12.2.3).
- *`H2365 Override method TB.foo should match case of ancestor TA.Foo`:*
  an `override` whose name is spelled in another letter case than the
  method that INTRODUCED the slot - the declaration its chain of overrides
  ends in. Every `override` is judged - class methods, functions,
  constructors, destructors (`destroy; override`: `ancestor
  TObject.Destroy`), each overload, the override of a `message` method -
  and nothing else: not the heading of the implementation (`procedure
  TB.FOO`), an `inherited foo` call, a method implementing an interface's
  (`bar` for `IFoo.Bar`, `QUERYINTERFACE`) or an accessor named in a
  property (`read GETX`; C.4.12). The message spells the slot as its
  introducer does and names the nearest class declaring the method
  overridden (step 3): with `TA.Foo; virtual`, `TB.foo; override` (the
  hint) and `TC.FOO; override`, TC's hint reads `ancestor TB.Foo`,
  `TC.Foo; override` over `TB.foo` is silent and `TD.foo` below it is
  `ancestor TC.Foo`. A generic is named as declared (`TH.gm ... ancestor
  TG<T>.Gm`, `TI<T>.GM`), nothing takes a unit. Position and state: 1.3.6.
  dcc64 37.0, 2026-11-27.
- *`H2269 Overriding virtual method 'TV.Pub' has lower visibility
  (protected) than base class 'TU' (public)`:* an `override` standing in a
  lower visibility LEVEL than the method it overrides (step 3 - an
  override of ANOTHER overload in a class between does not count), in a
  class declared in the INTERFACE section of a unit; a class of a program
  or of an implementation section is silent. The levels are `strict
  private` / `private`, `strict protected` / `protected`, `public` /
  `published`: `strict protected` over `protected` and `public` over
  `published` are silent, `private` over `strict protected` is not, and
  raising the visibility is silent. The message names the method's own
  class with its outer types (`TOu.TIn.Pub`, `TGD<T>.M`) and the SLOT's
  spelling (`procedure n; override`: `'TC.N'`); its section's own words
  (`strict protected`); as "base class" the class's DIRECT ancestor,
  whoever declares the method, named as W1010 names a type (`TG<Integer>`,
  12.2.3) - `TC = class(TMid)` overriding `TA.M` through a `TMid` that
  does not declare M is `than base class 'TMid'`, and `destructor Destroy;
  override` in a `protected` section of a TPersistent descendant `than
  base class 'TPersistent' (public)`; and last the visibility of the
  method overridden. Position and state: 1.3.6. dcc64 37.0, 2026-11-27.
- A call through a base-typed reference dispatches to the most-derived `override`.
- ⚠️ *Which slot an `override` joins* (dcc64 37.0, 2026-10-10):
  - a descendant that redeclares the name `virtual` (or `dynamic`) without
    `override` starts a NEW slot (W1010 `hides virtual method of base
    type`), and so does `reintroduce; virtual`: with `TA.Draw; virtual`,
    `TB = class(TA) Draw; virtual` and `TC = class(TB) Draw; override`, a
    `TA`-typed TC runs TA.Draw and a `TB`-typed one TC.Draw - TC overrides
    TB's slot, not TA's;
  - a redeclaration with no directive hides the slot for good below it:
    an `override` in its descendant is `E2170 Cannot override a non-virtual
    method` - one case of the rule above (the search ends at a declaration
    without `overload`);
  - `reintroduce; overload` with ANOTHER parameter list does not end the
    original slot: with `TF = class(TA) Draw(X: Integer); reintroduce;
    overload` and `TG = class(TF) Draw; override`, a `TA`-typed TG runs
    TG.Draw;
  - which of these a class does is decided per overload, by that
    declaration's own directives, never by its siblings'.
- ⚠️ *In an `object` type (11.5) a descendant's `virtual` IS the override*:
  `TO2 = object(TO1) procedure M; virtual; end` over
  `TO1.M; virtual` is late-bound through a `^TO1` (prints TO2's).
  `override` and `dynamic` are no directives there (11.6): after
  `procedure M;` the word reads as a field after a method, so over a
  virtual ancestor method `procedure M; override;` and `procedure M;
  dynamic;` are `E2037 Declaration of 'M' differs from previous
  declaration` - the method stands with no `virtual` - and then `E2169`.
  An `object`'s method over an ancestor's virtual one must say `virtual`
  again with the same signature: a plain redeclaration (with `reintroduce`
  too), or one with other parameters - `virtual`, `overload` or
  `reintroduce; overload` - is E2037 at the method (dcc64 37.0,
  2026-12-16; `dynamic`, `reintroduce` and `overload` 2026-12-20).
- *AST:* method `binding ∈ { static, virtual, dynamic }`, `isOverride`.

### 12.2.2 `dynamic`

| | |
|---|---|
| **Introduced** | Delphi 1 |
| **Deprecated** | - |
| **Status** | ✅ Current |

Like `virtual` but dispatched via a sparse dynamic-method table (smaller code,
slower calls) - semantically identical, an optimization trade-off.

**Semantics & parsing notes**

- Overridden with `override` just like `virtual`. The choice is performance/size,
  not behaviour.

### 12.2.3 `reintroduce`

| | |
|---|---|
| **Introduced** | Delphi 4 |
| **Deprecated** | - |
| **Status** | ✅ Current |

Suppresses the "method hides ancestor" warning when intentionally redeclaring a
name that exists in the ancestor (without overriding it).

**Example**

```pascal
function Create(X: Integer): TThing; reintroduce; overload;
```

**Semantics & parsing notes**

- `reintroduce` starts a **new** non-overriding member that shadows the inherited
  one; calls through a base reference still hit the ancestor version. Often paired
  with `overload`.
- `reintroduce` on a method that hides nothing (no ancestor member of that
  name) is accepted silently - no error, no hint (dcc64 37.0, 2026-10-30).
- ⚠️ *What it silences: `W1010 Method 'M' hides virtual method of
  base type 'TA'`* (`HIDDEN_VIRTUAL`). A METHOD declared in a class with
  neither `reintroduce` nor `override` - a procedure, function,
  constructor, destructor, class or `static` method, a generic method,
  whatever its other directives - is judged by the member its name finds
  in the ancestors. dcc64 37.0, 2026-11-27:
  - *The lookup is the member lookup from the ancestor* (3.3.2, after a
    dot): nearest class first, a class helper in scope for a class before
    that class's own members (15.3.3), members the class cannot see passed
    over (`TC.V` over a private non-virtual `TB.V` of another unit is
    W1010 for `TA`'s). A helper counts in full: a helper for TA declaring
    `M` - a method or a function of another shape - silences `TC =
    class(TA) procedure M;` over the virtual `TA.M`, for the classes
    declared after the helper, in its unit or one using it; a helper for a
    class in between applies only below that class.
  - *The nearest member found decides.* Not a method (a field, property,
    constant, nested type): silent. A method declared WITHOUT `overload`:
    W1010 when it is virtual - `virtual`, `dynamic` or `override`,
    `abstract` or `final` or neither - whatever the two parameter lists
    are (`P1(X: string)` over `P1(X: Integer); virtual`, a function over
    a procedure, a class method over an instance one); silent when it is
    not: a plain method, a `message` method, one declared `reintroduce`
    (the virtual above it is hidden already). So a plain method
    redeclared over a plain one needs no word and raises nothing: the two
    are separate, statically bound methods, and a call through an
    ancestor-typed variable runs the ancestor's whatever object it holds.
  - *A method declared WITH `overload`*: the overload set is searched, up
    the ancestry by the walk of 6.3.3, for the declaration with the same
    parameter TYPES - a mode, the result and class-ness do not count:
    `Y(const X: Integer)`, `function R(X: Integer): Integer` and `class
    procedure S(X: Integer)` match `(X: Integer)`. W1010 when that one is
    virtual; silent when it is not, and when none matches: `R(X: Char)`
    over `R(X: Integer); overload; virtual` is silent with or without its
    own `overload`, `TC.W(X: Char)` over `TB.W(X: string); overload` and
    `TA.W(X: Integer); virtual` too, while `TC.W(X: Integer)` is W1010
    for TA. The declaration's own `overload` changes nothing: over a
    virtual declared without `overload` it warns whatever its parameters.
    An `override` is "declared with `overload`" when the method it
    overrides is - it need not repeat the word:
    with `TA.E(X: Integer); overload; virtual` and `TB.E(X: Integer);
    override`, `TC = class(TB) procedure E(X: Char); overload;` is
    silent, `E(X: string); overload` is W1010 for TA's and `E(X:
    Integer); overload` for TB's; over `TB.G(X: Integer); override` of a
    `TA.G` declared without `overload`, `TC.G(X: Char); overload` is
    W1010 for TB.
  - One message per declaration (two overloads matching two virtual ones:
    two), naming the class that declares the hidden method - the nearest
    override's, not the introducer's - and the method as THAT declaration
    spells it: `procedure m;` over `M; virtual` is `Method 'M' hides`.
  - Not checked: a `class constructor` / `class destructor`, a method of
    an interface, a helper or a record (its operators too). In an `object`
    type the redeclaration is 12.2.1's (E2037, or the override).
  - *The base type's name* (the forms a message names a type in: 2.6.4,
    16.3.2): a plain class by its own name with its outer
    types and no unit (`TOuter.TIn`, `TObject`); an instance of a generic
    with its arguments written out and no blank (`TG<Integer>`,
    `TG2<string,TRec>`, `TG<TG<Integer>>`, `TG<TArray<Integer>>`, the
    open `TG<T>`), where the generic and each argument take their unit's
    name unless that is the unit being compiled or System:
    `Unit1.TUG<Unit1.TURec>`, `Unit1.TUG<TRec>`, `Unit1.TUG<T>`,
    `TG<Unit1.TUOuter.TIn>`. An alias is named by what it stands for
    (`UnicodeString`: `string`).
  - *Position and state:* at the method's name; the state is the one at
    the first token after the binding directives (1.3.6).
- `W1009` is the same question for a PROPERTY declared over an inherited
  member that is not a property (13.1.1).
- *AST:* `isReintroduce: true`.

### 12.2.4 `abstract` methods

| | |
|---|---|
| **Introduced** | Delphi 1 (`virtual; abstract`) |
| **Deprecated** | - |
| **Status** | ✅ Current |

A `virtual; abstract` method declares a contract with no body, for a descendant
to override; nothing forces the override (W1020 below).

**Example**

```pascal
procedure Speak; virtual; abstract;
```

**Semantics & parsing notes**

- ⚠️ *`abstract` needs a virtual slot* (rule 3 of 11.6, E2167): `message
  N; abstract;` and `static; abstract;` have none either. The error is at
  the word (`procedure Ab2;` NEWLINE `abstract;` reports the second line).
  Its place among the directives: 11.1.3.
- ⚠️ *An abstract method has no body.* One written for it, the `abstract`
  legal or not, is `E2136 No definition for abstract method 'Ab' allowed`
  at the implementation's heading, and it satisfies nothing. A method
  whose `abstract` was refused (E2167) wants a body like any other: `E2065
  Unsatisfied forward or external declaration: 'TA.Ab'` at its declaration
  - not reported while the same class has a virtual or dynamic abstract
  method (another class's does not count). `static; abstract;` with a body
  is E2167 + E2136 + E2065. dcc64 37.0, 2026-11-21.
- ⚠️ *Nothing forces the override, and a class with an abstract method can
  be constructed:* `TBase.Create`, where `TBase` declares `procedure Go;
  virtual; abstract;`, compiles with the warning `W1020 Constructing
  instance of 'TBase' containing abstract method 'TBase.Go'` and creates
  the instance; only CALLING the abstract method on it raises
  `EAbstractError` (run-time error 210 when unhandled). dcc32 37.0.
- ⚠️ *`inherited` aimed at an abstract method:* a BARE `inherited` in the
  override is compiled to nothing - no call, no exception (the method goes
  on); a NAMED `inherited Ab` compiles and raises `EAbstractError` when it
  runs. dcc64 37.0, 2026-10-30.
- *When W1020 is reported* (`CONSTRUCTING_ABSTRACT`; dcc64 37.0,
  2026-11-27):
  - *The call*: a constructor called through a TYPE's name - `TA.Create`,
    with arguments (`TA.Make(1)`), through the unit (`U.TA.Create`), an
    alias, a generic instance, in parentheses (`(TA).Create`), a nested
    class by its bare name inside its outer class - wherever an expression
    stands (an argument, `Exit(TA.Create)`, a `with`, an anonymous
    method, the class's own class function). Silent: a class reference
    (`C.Create`, `TAClass(TA).Create`, a typed constant of a metaclass),
    bare `Create` and `Self.Create` in a class method, `inherited
    Create`, `T.Create` on a type parameter, an instance's `A.Create`, a
    class function that is not a constructor.
  - *The methods*: every class from the one constructed up to the root, in
    that order, each one's abstract methods in declaration order. One is
    reported when the member its NAME finds from the class constructed -
    the nearest class declaring the name, a helper in scope before the
    class, visibility NOT considered, and of an overloaded name the FIRST
    declaration there - is an abstract method. So the test is the name's,
    not the slot's: an abstract method overridden by another abstract one
    is reported for both (`TC.Ab2` and `TA.Ab2`); one hidden by a
    property, by a `reintroduce`d plain method (a `strict private` one
    too), by a helper's method of the name, or by an overload set whose
    first declaration is not abstract, is NOT reported although nothing
    overrides it; an override of one of two abstract overloads silences
    both; two abstract overloads are two identical rows. A private abstract
    method of another unit's class is reported.
  - A `class abstract` takes no part (below).
  - *The names*: the class constructed and the abstract method's class, a
    plain one by its name with its outer types (`TOu.TIn`, `TOu.TIn.Ab`),
    an alias by what it names, an instance of a generic in E2362's form
    with the unit in braces and qualified arguments:
    `'{Unit1}TGn<System.Integer>'` ... `'{Unit1}TGn<System.Integer>.Ab'`
    (11.2.1) - not W1010's form.
  - *Position and state:* the token after the call, its arguments
    included (1.3.6); two calls on a line are two rows.
- ⚠️ *The class modifier `abstract`* (`class abstract(TBase)` - the
  `ClassModifier` of `ClassType`, ch.11; where it stands: 12.2.5) *states
  intent only and blocks nothing:* `TFoo.Create` on such a class with no
  abstract method compiles with no warning and the instance works. W1020
  comes from an abstract METHOD alone. dcc32 37.0.
- *AST:* `isAbstract: true` (no body).

### 12.2.5 `sealed` classes & `final` methods

| | |
|---|---|
| **Introduced** | Delphi 2006 |
| **Deprecated** | - |
| **Status** | ✅ Current |

`sealed` forbids subclassing a class; `final` forbids further overriding of a
virtual method.

**Example**

```pascal
type
  TLeaf = class sealed (TBase) end;

procedure DoIt; override; final;
```

**Semantics & parsing notes**

- `sealed`/`final` are **directives** (B.4.2). A class deriving from a
  `sealed` class and an `override` of a `final` method are errors (below).
- ⚠️ *Where the class modifiers stand* (dcc64 37.0,
  2026-09-30): `abstract` and `sealed` follow `class` or `object` (an
  object type takes both too) right after the word, before the ancestors -
  `class sealed(TBase)`, a member-less `class abstract;` (a complete
  class, not a forward - 11.1.1), `class sealed(TObject);` stopping at its
  ancestors. dcc takes the word there
  whatever follows it: `class` NEWLINE `abstract: Integer;` is E2029, not a
  field named `abstract`; after the ancestors a field may be named so
  (`class abstract(TObject) abstract: Integer; end` compiles). A repeat is
  one (`class abstract abstract` compiles to the `.dcu` of `class
  abstract`), both together are `E2383 ABSTRACT and SEALED cannot be used
  together`, at the second of the two words (`class sealed abstract`
  adds `E2540 Cannot seal abstract type 'TS'`; dcc64 37.0, 2026-12-02). After `record`, `interface` and `dispinterface` the word is a
  member's name: `record abstract: Integer; sealed: Byte; end` compiles,
  `record sealed end` is E2029 (a field with no type). A helper takes
  neither (`class sealed helper for T` and `class helper sealed for T`:
  E2029). `packed` comes before `class` (9.1.2). Deriving from a sealed
  class - or a sealed `object`, the message the same - is `E2353
  Cannot extend sealed class 'TA'`, through an alias of it too, at the
  token after the heritage list's `)` - the class body's first token, on
  its own line when the list ends a line. The name is the declared one
  (`'TOuter.TIn'` for a nested class, ``'TA`1'`` for a generic one). dcc64
  37.0, 2026-12-02.
- `final` needs a virtual slot (rule 3 of 11.6, E2351, at the word): a
  statically bound method (`procedure NF; final;`) and a `message` one
  (`message 8; final;`) have none; overriding a
  `final` one is `E2352 Cannot override a final method`. Its place among
  the directives - last, and never beside `abstract` (E2371, at the
  `final` word): 11.1.3.
  dcc64 37.0, 2026-10-30.
- *AST:* `isSealed` on class, `isFinal` on method.

---

## 12.3 Message methods

### 12.3.1 `message` methods

| | |
|---|---|
| **Introduced** | Delphi 1 |
| **Deprecated** | - |
| **Status** | ✅ Current |

A method dispatched by an integer message id (Windows messaging / custom).

**Grammar**

```ebnf
MessageMethod = "procedure" Ident "(" ( "var" | "out" ) Ident [ ":" TypeRef ] ")" ";"
                [ "reintroduce" ";" ] [ "overload" ";" ]
                "message" ConstExpr ";" { MethodDirective ";" } ;
                (* the method's MethodDirectives (11.1.3) with "message" as
                   their binding word; a calling convention or a hint
                   directive may follow it, not inline (E2425), abstract
                   (E2167) or final (E2351) *)
```

**Example**

```pascal
procedure WMSize(var Msg: TWMSize); message WM_SIZE;
```

**Semantics & parsing notes**

- `message` is a **directive** taking a constant message id; the single
  by-reference parameter receives the message record. Dispatched dynamically by id, not by name.
- ⚠️ *The shape is enforced:* an instance `procedure` with exactly ONE
  parameter passed by reference - `var`, typed (`var Msg: TWMSize`, `var
  Msg: Integer`) or untyped (`var Msg`), or `out` (`out Msg: Integer`, `out
  Msg`; dcc64 37.0, 2026-11-29). A value or `const` parameter, two
  parameters, none, a `function` or a
  `class procedure` are each `E2138 Invalid message parameter list`. A
  handler for the same id in a descendant needs no `override` and may have
  another name (TB's `M3` for id 100 replaces TA's `M2` under `Dispatch`;
  its bare `inherited` reaches `M2`, 12.1.2). dcc64 37.0, 2026-10-30.
- *The id* is an integer constant expression in 1 .. 49151 (`$BFFF`).
  Outside the range - 0, -1, 49152, 65535, 65536, 70000 - it is `E2139
  Illegal message method index`; a constant of another type is `E2010
  Incompatible types: 'string' and 'Integer'` (`'Double' and 'Integer'` for
  `message 1.5`) - the value's type named first, as a value would name it:
  `message 'x'` and `message KC` of a one-character constant are 'Char' and
  'Integer', `message True` 'Boolean' and 'Integer', `message nil`
  'Pointer' and 'Integer', an enumeration value its type (`'TE' and
  'Integer'`; dcc64 37.0, 2026-12-18). Two methods of ONE class with the same id are `E2140
  Duplicate message method index`; a descendant's method with an ancestor's
  id is the replacement above. dcc64 37.0, 2026-11-29. The id is a constant
  expression - `message 2 + 3` is id 5, `message K` a true constant's
  value (`K = 70000`: E2139), a variable or a typed constant `E2026
  Constant expression expected` (`message V`, `message TC`: one row a
  line, 2026-12-15) - and both rows stand at its last token
  (`message` / `0` / `+` / `0` over four lines: the row on the last). Each
  later method of the class with an id an earlier one has is E2140 - the
  first stays, a third is a second row - whatever visibility section stands
  between them. dcc64 37.0, 2026-12-02, probed as `TA = class procedure
  H1(var M: TMsg); message 0; ... end` with ids 0, $C000, 2 + 3, 5 three
  times, -1, K, and a descendant's 5.
- *Other directives:* `message N` stands where a binding word does, by the
  order and the table of 11.1.3 - `reintroduce;` and `overload;` before
  it, a calling convention or a hint directive after it (`message 8;
  stdcall;`, `message 9; deprecated;` compile), no `inline` (E2425),
  `abstract` (E2167) or `final` (E2351). A class and a class helper take
  it; a record, a record helper, an `object` and an interface do not
  (11.6). dcc64 37.0, 2026-11-29.
- *AST:* `MethodDecl { …, messageId }`.

---

## 12.4 Runtime type tests & casts

### 12.4.1 `is`, `as`, and hard casts

| | |
|---|---|
| **Introduced** | Delphi 1; `is not` 13.0 |
| **Deprecated** | - |
| **Status** | ✅ Current |

`is` tests the runtime type; `as` performs a checked downcast; `TClass(obj)` is an
unchecked hard cast. This section owns the operators' CLASS operands; an
interface on either side is 14.5.1's, the syntax and precedence 4.9's.

**Example**

```pascal
if Sender is TButton then
  TButton(Sender).Caption := 'X';     // hard cast (unchecked)
Lbl := Sender as TLabel;              // checked: raises EInvalidCast on mismatch
```

**Semantics & parsing notes**

- *The operands.* The left operand is an OBJECT value (or an interface
  value, 14.5.1); the right operand a class - a class type's name or any
  expression yielding a class reference (4.9). By the left operand `X` and
  the class `T` on the right (dcc64 37.0, 2026-11-29):

  | Left operand | `X is T` | `X as T` | `T(X)` |
  |---|---|---|---|
  | an object whose static class is T, an ancestor or a descendant of T | True when the object's run-time class is T or descends from it | the same reference typed T; `EInvalidCast` when the test fails | the reference typed T, unchecked |
  | an object of a class unrelated to T | `E2010 Incompatible types: 'TDog' and 'TCat'` | E2010 | compiles, unchecked |
  | `nil` in an object variable | False | `nil`, no exception | `nil` |
  | a class-reference value (`C is TA`, `C as TAClass` for `C: class of TA`) | `E2015 Operator not applicable to this operand type` | E2015 | - |
  | an interface value | tested against the implementing object | that object, or an exception | that object, or `nil` (14.5.1) |

  With an INTERFACE on the right, `X is IFoo` is E2015 for every left
  operand and `X as IFoo` a query - both 14.5.1's.

  Any other left operand is `E2015 Operator not applicable to this operand
  type` under `is`, `is not` and `as`, whatever the right: a number, a
  string, an enumeration, a pointer, the literal `nil`, a class-reference
  value, a record, a Variant, an array, a procedure value that takes no
  parameters (`I is TObject`, `nil is TObject`, `R as TObj`, `V is TObj`).
  The E2015 is the expression's only row: `O := P as TObject` for a
  Pointer, an Integer, a class reference or a Variant `P` says no
  assignment E2010 besides (dcc64 37.0, 2026-12-16).
  A procedure or method value that takes parameters is read as a call
  missing them: `N is TObject` for a `TNotifyEvent` is `E2035 Not enough
  actual parameters`. Beside an object or an
  interface the right operand must be a class, an interface or a class
  reference: a type of any other kind (`O is Integer`, `O as TRec`, `O is
  TE`) and a value of no class-reference type (`O is O2` for an object
  `O2`, `O is 5`) are E2015. A class-reference TYPE on the right stands for
  its class: `O is TClass` compiles and `D is TCatClass` is the E2010 of
  sibling classes. dcc64 37.0, 2026-12-02 (15 left operands, one of every
  kind, against 12 right forms under `is`, `as` and `is not`).
- ⚠️ *Statically unrelated classes are a COMPILE-time error, not a False:*
  with sibling classes `TDog` and `TCat` and `D: TDog`, `D is TCat` and `D
  as TCat` are E2010 - the target must be a descendant or an ancestor of
  the operand's static class - while the hard cast `TCat(D)` compiles. An
  interface operand takes any class target (`I is TDog`, `I as TObject`
  compile); `O is IInterface` on an object is E2015. dcc64 37.0,
  2026-10-30.
- *The hard cast `T(X)` does not check* - undefined behaviour when the
  object is no T (4.10).
- `is not` (13.0) negates the test (4.9.1).
- *AST:* `IsExpr`, `AsExpr`, `TypeCastExpr` (ch.04 §4.10).
