# 12 - Inheritance & Polymorphism

Single inheritance, the virtual-method model (`virtual`/`override`/`dynamic`/
`reintroduce`), abstract and sealed/final modifiers, message methods, and the
runtime type operators `is`/`as`.

Builds on [ch.11](11-classes.md). Operator semantics for `is`/`as` are in
[ch.04 §4.9](04-expressions-operators.md#49-type-test--type-cast-operators-is-as).

## Chapter grammar umbrella

```ebnf
(* the class head - "class" [ "abstract" | "sealed" ] [ Heritage ] - is
   ClassType's, ch.11 umbrella *)
MethodDirective = "virtual" | "dynamic" | "override" | "abstract" | "final"
                | "reintroduce" | "overload" | "message" ConstExpr
                | "static" | "inline" | CallConv | "noreturn" | HintDirective ;
                (* HintDirective: 2.5.2;
                   in a class, record, object or helper body they come in one
                   order - reintroduce, overload, one of virtual / dynamic /
                   override / message, the rest, abstract, final - 11.1.3 *)
```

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

- ⚠️ *Single inheritance only* for classes (multiple inheritance is achieved via
  interfaces, ch.14). The ancestor list `( Ancestor, IFoo, IBar )` has **at most
  one class** (first position) followed by interfaces.
- Omitted ancestor ⇒ `TObject`. Only the WHOLE list can be omitted: a list
  that starts with an interface is `E2021 Class type required`
  (`TFoo = class(IInterface)`, dcc64 37.0; the same body
  under `class(TObject, IInterface)` compiles) - the first entry of a
  class's heritage list is always its ancestor.
- *The list is one class, then interfaces, each once* (dcc64 37.0,
  2026-11-29). A first entry that is no class - an interface, `Integer`, a
  record, a `class of` type - is `E2021 Class type required`; the class
  being declared itself (`TC = class(TC)`) `E2086 Type 'TC' is not yet
  completely defined`; a second class (`class(TA, TB)`) `E2205 Interface
  type required`; an interface listed twice (`class(TA, IFoo, IFoo)`)
  `E2208 Interface 'IFoo' already implemented by 'TC'`.
- ⚠️ *An INHERITED member outranks a unit-level routine of the same name inside a
  method body* - including one in the method's OWN unit, and including one
  declared in the `implementation` section right next to it. dcc-verified on
  `FMX.Dialogs.Win`, which compiles: `TCustomFileDialog` declares a 1-parameter
  method `GetFileNames`, the implementation section declares a 4-parameter
  procedure of the same name, and `GetFileNames(FShellItems)` inside the
  descendant `TCustomFileOpenDialog.GetResults` means the METHOD.
  - *The same holds against a PREDEFINED name* - stated in
    11.4.1 ("A member - including an INHERITED one - outranks a
    compiler-PREDEFINED name"). Beyond that section's `Text`, it covers
    `property Word: string` (bare `Word` in a descendant's method is the
    property, not the type) and any member named `Real`, `Insert`, `Delete`,
    `Copy`, `Round`, ...
  - *And against a USED UNIT's name.* A dotted `uses` makes the unit reachable
    by its LAST segment, so `uses Some.Header` puts `Header` in scope as a unit
    - but a bare unit name is never a value, so in a class with a `Header`
    member the member wins.
- ⚠️ *A descendant's value is assignment-compatible with a variable of an
  ancestor's type, not the reverse* (2.6.1; dcc-verified, dcc32 37.0: with `TAnimal = class; TDog =
  class(TAnimal);` and `A: TAnimal; D: TDog;`, `A := D;` compiles, but
  `D := A;` fails as `E2010 Incompatible types: 'TDog' and 'TAnimal'`). A
  descendant-typed value can always be assigned or passed where the ancestor
  type is expected - it IS one - but the reverse needs an explicit checked
  (`as`) or unchecked (hard-cast) narrowing, since a variable's declared type
  is not proof of the object's actual runtime type. See §12.4.1.
- ⚠️ *The ancestor may be a NESTED type named through its outer one*, commonly
  from another unit: `TMemoTextSettings = class(TTextSettingsInfo.
  TCustomTextSettings)` (`FMX.Memo`).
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
  2026-10-15).
- ⚠️ *Bare `inherited`* (no name) calls the ancestor method of the **same name**,
  forwarding the **same arguments**. `inherited Foo(x)` names an explicit ancestor method.
- ⚠️ *Bare `inherited` takes selectors directly:* `inherited.AsExtended`
  (FMX.Grid.Style.pas) - a selector chain may follow the bare form.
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
- *Outside a method there is no `inherited`:* in a unit-level routine,
  bare or named, it is `E2075 This form of method call only allowed in
  methods of derived types`. A NAMED `inherited CP` in a `class ... static`
  method is E2075 too; the bare form there calls the ancestor's method of
  the name. dcc64 37.0, 2026-11-29.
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
  parameterless `Foo` overload beside it. Among the ancestor's
  overloads, those arguments pick the one called.
- ⚠️ *In a helper's method* (15.3.1) no helper is ever what `inherited`
  means - neither the helper itself nor its ancestor helpers. A named
  `inherited X` is the **extended type's own** X, declared there or
  inherited; a bare `inherited` is the method of the method's name in the
  extended type's **ancestor**. With `TH0 = class helper for TMid` declaring
  `St`, `TH = class helper(TH0) for TMid` declaring `St` and `Fin`, and TMid
  overriding TBase's virtual `St`: in TH.St, `inherited St` runs TMid.St and a
  bare `inherited` TBase.St; in TH.Fin a bare `inherited` runs TBase.Fin.
  Since a helper's method hides the
  extended type's method of the same name for every caller (15.3.3), this is
  how a helper "patches" a method and still calls the original.
- ⚠️ *In a `message` method* (12.3.1) a bare `inherited` calls the ancestor's
  handler for the **same message id**, whatever its name, and DefaultHandler
  when there is none - the name rule above does not apply there. The id is
  compared by VALUE: with `message MBase + 1` in TBase.WMFoo and in
  TMid.MyFoo, MyFoo's bare `inherited` runs WMFoo, and TMid.MyBar's (`MBase +
  2`, no ancestor handler) runs TBase.DefaultHandler (dcc64 37.0, 2026-10-30).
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

- ⚠️ *Signature match required:* `override` must match the SIGNATURE of the
  ancestor's `virtual`/`dynamic` method - what that comprises, and what it
  does not, is in the next two bullets; otherwise it is an error (use
  `reintroduce`/`overload` to deliberately diverge).
- ⚠️ *The `override` errors, by cause:*
  - no inherited method of that name: `E2137 Method 'Nope' not found in base
    class`;
  - one exists but differs in a parameter TYPE or the result type
    (`V(X: string)` over `V(X: Integer)`, `R: Byte` over `R: Integer`):
    `E2037 Declaration of 'V' differs from previous declaration`;
  - one exists but is not virtual: `E2170 Cannot override a non-virtual
    method`; it is `final`: `E2352 Cannot override a final method` (12.2.5);
  - redeclaring a virtual method with no directive is legal but warned:
    `W1010 Method 'Hid' hides virtual method of base type 'TA'` (12.2.3).
  NOT checked: parameter NAMES (`V(Y: Integer); override` over `V(X:
  Integer)` compiles), default values (`W(X: Integer = 2); override` over
  `= 1` compiles, and a call `A.W` takes the default of the STATIC type: 1
  through a `TA` variable, 2 through a `TB`, both running TB.W), and
  visibility (a `private` override of a `public` virtual compiles, and the
  base-typed call still dispatches to it). dcc64 37.0, 2026-10-30.
- ⚠️ *How dcc finds the method an `override` overrides:* by its SIGNATURE,
  among the declarations a CALL of the name would see from the direct
  ancestor (6.3.1) - nearest class first, on through every declaration
  that says `overload` (an `override` says what the method it overrides
  says), and ending at the first class that declares the name WITHOUT
  `overload`, whatever that declaration is. The signature is the head
  (procedure or function), class or instance, the parameter count, each
  parameter's mode (value, `const`, `var`, `out`) and type, the result and
  the calling convention (`procedure CC(X: Integer); override; stdcall;`
  over a `register` virtual is E2037).
  An override of one overload in between hides none of the others:
  TWinControl's `ChangeScale(M, D: Integer; isDpiChange: Boolean); override`
  leaves TControl's `ChangeScale(M, D: Integer); overload; dynamic` for
  TCalendar's `ChangeScale(M, D: Integer); override` (the VCL compiles). A
  `class constructor` / `class destructor` of the name takes no part:
  `destructor Destroy; override` beside a `class destructor Destroy` of an
  ancestor overrides TObject's. The first method of the signature decides:
  final is E2352, one with no `virtual`, `dynamic`, `override` or `message`
  E2170 (a `class ... static` method among them; a `message` method IS
  overridable - `procedure M(var Msg: Integer); override` over `message 5`
  compiles). With none of the signature, the declaration the search ended
  at decides. A VIRTUAL method (one declaration, not overloaded) differing
  in any of those parts is E2037 - class against instance (`procedure C;
  override` over `class procedure C; virtual`), one parameter mode against
  another, a parameter more, a procedure over a function. A method that is
  not virtual, a field, a constant or a nested type of the name is E2170;
  a property of the name, an overload set without the signature, and no
  declaration at all are `E2137 Method 'Ov' not found in base class`.
  dcc64 37.0, 2026-11-21.
  So a class in between that declares the name without `overload` ends the
  search for every class below it, whatever the ancestors above it hold.
  With `TA.Draw; virtual` and `TC = class(TB) procedure Draw; override;`:
  a `TB = class(TA)` declaring `procedure Draw(X: Integer);` (with
  `reintroduce` or without), `procedure Draw; reintroduce;`, a field
  `Draw: Integer`, `const Draw = 1` or `type Draw = Integer` makes TC's
  line E2170; `procedure Draw(X: Integer); virtual;` (with `reintroduce`
  or without) makes it E2037; a property `Draw` E2137; and `procedure
  Draw(X: Integer); overload;` leaves `TA.Draw` to be overridden. dcc64
  37.0, 2026-11-29.
- ⚠️ *`H2365 Override method TB.foo should match case of ancestor
  TA.Foo`:* an `override` whose name is spelled in another letter case
  than the method that INTRODUCED the slot - the declaration its chain of
  overrides ends in. An override takes that spelling for everything below
  it: with `TA.Foo; virtual`, `TB.foo; override` (the hint) and
  `TC.FOO; override`, TC's hint reads `ancestor TB.Foo`, `TC.Foo;
  override` over `TB.foo` is silent and `TD.foo` below it is `ancestor
  TC.Foo`. The class named is the nearest one declaring the method
  overridden (found by signature, above); a generic is named as declared
  (`TH.gm ... ancestor TG<T>.Gm`, `TI<T>.GM`), nothing takes a unit.
  Every `override` is checked - class methods, functions, constructors,
  destructors (`destroy; override`: `ancestor TObject.Destroy`), each
  overload, the override of a `message` method. Nothing else is: the
  heading of the implementation (`procedure TB.FOO`), an `inherited foo`
  call, a method implementing an interface's (`bar` for `IFoo.Bar`,
  `QUERYINTERFACE`), an accessor named in a property (`read GETX`; the
  accessor's own message, 2367 of C.4.12, was not reproduced). Reported at the line of the NAME; the hints state is
  read at the first token after the binding directives - `v4; {$HINTS OFF}
  override {$HINTS ON};` and `override {OFF}; {ON}` hint, `override;
  {OFF} final; {ON}` and `override; {OFF}` before the class's `end` do
  not (12.2.3 has the rule of that token). dcc64 37.0, 2026-11-27.
- ⚠️ *`H2269 Overriding virtual method 'TV.Pub' has lower visibility
  (protected) than base class 'TU' (public)`:* reported only for a class
  declared in the INTERFACE section of a unit - a class of a program or of
  an implementation section, overriding the same methods, is silent (which
  is why "visibility is not checked" above holds for a program). An
  `override` standing in a lower visibility LEVEL than the method it
  overrides, the nearest one: the levels are `strict private` / `private`,
  `strict protected` / `protected`, `public` / `published` - `strict
  protected` over `protected` and `public` over `published` are silent,
  `private` over `strict protected` is not. Raising the visibility is
  silent. The method overridden is found by signature, so an override of
  ANOTHER overload in a class between does not count (a `protected`
  `GetText: string; override` under a public `GetText(Buf, A, B);
  override` of the class above is judged against the `GetText` it
  overrides). *The wording is not the pair's:* the method's own class with
  its outer types (`TOu.TIn.Pub`, `TGD<T>.M`) and the SLOT's spelling
  (`procedure n; override`: `'TC.N'`); its section's own words
  (`strict protected`); as "base class" the class's DIRECT ancestor,
  whoever declares the method, named as W1010 names a type
  (`TG<Integer>`, 12.2.3) - `TC = class(TMid)` overriding `TA.M`
  through a `TMid` that does not declare M is `than base class
  'TMid'`; and in the last parentheses the visibility of the method
  overridden. The RTL's count: `destructor Destroy; override` in a
  `protected` section of a TPersistent is `than base class
  'TPersistent' (public)`. Reported at the line of the name - but, when
  H2365 is reported for the same method, at the line of the token after
  its binding directives (the next declaration's, the class's `end`).
  State as H2365. dcc64 37.0, 2026-11-27.
- A call through a base-typed reference dispatches to the most-derived `override`.
- ⚠️ *Which slot an `override` joins* (dcc64 37.0, probed 2026-10-10):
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
  `TO1.M; virtual` is late-bound through a `^TO1` (prints TO2's), and
  `procedure M; override;` there is not a directive - `override` reads as
  a field after a method: `E2037 Declaration of 'M' differs from previous
  declaration`, `E2169`.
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
  constructor, destructor, class or `static` method, a generic method;
  plain or with `virtual`, `dynamic`, `abstract`, `overload`,
  `message`, `inline` - is checked against the member its name finds in
  the ancestors. dcc64 37.0, 2026-11-27:
  - *The lookup is the member lookup from the ancestor* (3.3.2): nearest
    class first, a class helper in scope for a class before that class's
    own members (15.3.3), and only VISIBLE members - a `strict private`
    one, and a `private` one of another unit, are passed over and the
    search goes on above them (`TC.V` over a private non-virtual `TB.V`
    of another unit is W1010 for `TA`'s). A helper counts in full:
    a helper for TA declaring `M` - a method or a function
    of another shape - silences `TC = class(TA) procedure M;` over the
    virtual `TA.M`, for the classes declared after the helper, in its
    unit or one using it; a helper for a class in between applies only
    below that class.
  - *The nearest member found decides.* Not a method (a field, property,
    constant, nested type): silent. A method declared WITHOUT `overload`:
    W1010 when it is virtual - `virtual`, `dynamic` or `override`,
    `abstract` or `final` or neither - whatever the two parameter lists
    are (`P1(X: string)` over `P1(X: Integer); virtual`, a function over
    a procedure, a class method over an instance one); silent when it is
    not: a plain method, a `message` method, one declared `reintroduce`
    (the virtual above it is hidden already).
  - *A method declared WITH `overload`*: the overload set is searched, up
    the ancestry as a call would (through every `overload` declaration to
    the first one without, 6.3.1), for the declaration with the same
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
    overrides is - it need not repeat the word, and the RTL does not:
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
    an interface, a helper or a record (its operators too). In an `object` type a plain
    redeclaration of a virtual method is E2037 and a `virtual` one the
    override (12.2.1).
  - *The base type's name*: a plain class by its own name with its outer
    types and no unit (`TOuter.TIn`, `TObject`); an instance of a generic
    with its arguments written out and no blank (`TG<Integer>`,
    `TG2<string,TRec>`, `TG<TG<Integer>>`, `TG<TArray<Integer>>`, the
    open `TG<T>`), where the generic and each argument take their unit's
    name unless that is the unit being compiled or System:
    `a21u.TUG<a21u.TURec>`, `a21u.TUG<TRec>`, `a21u.TUG<T>`,
    `TG<a21u.TUOuter.TIn>`. An alias is named by what it stands for
    (`UnicodeString`: `string`).
  - *Reported at* the line of the method's name. *The state is read at
    the first token after the heading's
    `;` that is not `reintroduce`, `overload`, `virtual`, `dynamic`,
    `override` or `message`* (with its `;`) - the token dcc holds when
    those directives are done: `procedure V3 {OFF}; {ON}` and `V1; {OFF}
    virtual; {ON}` warn, `V5; {OFF} inline; {ON}`, `V3; virtual; {OFF}
    abstract; {ON}` and `V2; {OFF}` before the class's `end` do not.
- `W1009` is the same question for a PROPERTY declared over an inherited
  member that is not a property (13.1.1).
- ⚠️ *Plain redefinition of a NON-virtual ancestor method needs no keyword at
  all, and is static shadowing rather than late binding* (dcc-verified, dcc32
  37.0) - distinct from the `reintroduce`-for-hiding-a-virtual case above. If
  `TBase.Speak` is a plain (non-`virtual`/non-`dynamic`) method, a descendant
  `TDerived` may redeclare `procedure Speak;` with no directive whatsoever
  (not even `reintroduce`); the compiler emits no hint, because there is no
  virtual ancestor method to warn about hiding. The result is two entirely
  separate, statically-bound symbols: calling `Speak` through a
  `TBase`-typed variable that happens to hold a `TDerived` instance still
  runs `TBase.Speak`'s body (the call is resolved from the variable's
  *declared* type, at compile time); only a `TDerived`-typed variable (or a
  cast to `TDerived`) reaches `TDerived.Speak`. Contrast with `virtual`/
  `override` (§12.2.1), where a base-typed call dispatches to the
  most-derived override regardless of the variable's declared type.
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

- ⚠️ `abstract` requires `virtual`/`dynamic` (`procedure Ab; abstract;` is
  `E2167 Abstract methods must be virtual or dynamic`). Instantiating a class
  with an unoverridden abstract method is allowed to compile but raises
  `EAbstractError` at the call - a semantic/runtime note.
- ⚠️ *The `abstract` errors in detail.* Only `virtual`, `dynamic` or
  `override` make it legal - `message N; abstract;` is E2167 too, as is
  `static; abstract;` - and the error stands at the word (`procedure Ab2;`
  NEWLINE `abstract;` reports the second line). Such a method then wants a
  body like any other: `E2065 Unsatisfied forward or external declaration:
  'TA.Ab'` at its declaration - except that dcc reports none of those while
  the same class has a virtual or dynamic abstract method (another class's
  does not count). A BODY for an abstract method, legal or not, is `E2136 No
  definition for abstract method 'Ab' allowed` at the implementation's
  heading, and it satisfies nothing (`static; abstract;` with a body is
  E2167 + E2136 + E2065). dcc64 37.0, 2026-11-21.
- ⚠️ *`inherited` aimed at an abstract method:* a BARE `inherited` in the
  override is compiled to nothing - no call, no exception (the method goes
  on); a NAMED `inherited Ab` compiles and raises `EAbstractError` when it
  runs. dcc64 37.0, 2026-10-30.
- ⚠️ *The compile-time signal and the run-time signal are two different
  mechanisms, firing at two different sites* (dcc-verified, dcc32 37.0).
  Constructing an instance of a class with an unoverridden abstract method
  (`TBase.Create` where `TBase` declares `procedure Go; virtual; abstract;`
  and no descendant overrides it) compiles with `W1020 Constructing instance
  of 'TBase' containing abstract method 'TBase.Go'` - a **warning**, not an
  error, so the build still succeeds and the instance is created. Only
  actually *calling* the abstract method on such an instance raises
  `EAbstractError` (RTL runtime error 210 if unhandled) - the exception
  fires only if and when that method is invoked.
- ⚠️ *W1020 exactly* (`CONSTRUCTING_ABSTRACT`; dcc64 37.0, 2026-11-27):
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
    `'{d02}TGn<System.Integer>'` ... `'{d02}TGn<System.Integer>.Ab'`
    (11.2.1) - not W1010's form.
  - *Reported at the line of the token AFTER the call*, its arguments
    included, and the state is read at that token: `X := TA.Make(` ...
    `1));` is reported on the last line, `A := TA.Create {OFF}; {ON}`
    and `TA.Create {OFF}.Free {ON};` are silent, `A := TA. {OFF} Create
    {ON};` is not. Two calls on a line are two rows.
- ⚠️ *`abstract` as a class-level directive (`class abstract(Ancestor)` -
  the `ClassModifier` of the `ClassType` grammar, ch.11) is documentation only - it does NOT block
  instantiation, unlike C++/Java* (dcc-verified, dcc32 37.0: `TFoo = class
  abstract(TBase)` with zero actual abstract methods - `TFoo.Create` compiles
  with no warning at all and the instance works normally). It is orthogonal
  to the per-METHOD `virtual; abstract` combination above: marking the CLASS
  `abstract` signals intent to readers/tooling, but only an actual
  unoverridden `virtual; abstract` method triggers `W1020` at construction
  (previous bullet) - a class can be marked `abstract` and still be freely
  instantiated if it has no such method.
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
- ⚠️ *Where the class modifiers stand* (dcc-verified, dcc64 37.0,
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
  together`. After `record`, `interface` and `dispinterface` the word is a
  member's name: `record abstract: Integer; sealed: Byte; end` compiles,
  `record sealed end` is E2029 (a field with no type). A helper takes
  neither (`class sealed helper for T` and `class helper sealed for T`:
  E2029). `packed` comes before `class`: `packed class sealed` compiles,
  `class sealed packed` does not. Deriving from a sealed class is `E2353
  Cannot extend sealed class`.
- `final` needs a virtual slot: on a static method (`procedure NF; final;`)
  - and on a `message` one (`message 8; final;`) - it is `E2351
  Final methods must be virtual or dynamic`, at the word; overriding a
  `final` one is `E2352 Cannot override a final method`. dcc64 37.0,
  2026-10-30.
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
                (* "message" stands where a binding word does (11.1.3); after
                   it the tail directives - a calling convention, a hint
                   directive - and not inline (E2425), abstract (E2167) or
                   final (E2351) *)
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
  `message 1.5`). Two methods of ONE class with the same id are `E2140
  Duplicate message method index`; a descendant's method with an ancestor's
  id is the replacement above. dcc64 37.0, 2026-11-29.
- *Other directives:* `reintroduce;` and `overload;` come before `message`,
  a calling convention or a hint directive after it (`message 8; stdcall;`,
  `message 9; deprecated;` compile); `inline` is E2425 (11.1.3), `abstract`
  E2167 (12.2.4), `final` E2351 (12.2.5). A record's method takes no
  `message` (E2379, 11.1.3). dcc64 37.0, 2026-11-29.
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
unchecked hard cast.

**Example**

```pascal
if Sender is TButton then
  TButton(Sender).Caption := 'X';     // hard cast (unchecked)
Lbl := Sender as TLabel;              // checked: raises EInvalidCast on mismatch
```

**Semantics & parsing notes**

- *`as`* raises `EInvalidCast` if the object is not of the target type; the **hard
  cast** `TType(obj)` does not check - undefined behaviour on mismatch.
- The left operand is an object or an interface value; for interfaces `as`
  also does `QueryInterface` (14.5.1). A CLASS-REFERENCE value is no
  operand: `C is TA` and `C as TAClass` for `C: class of TA` are `E2015
  Operator not applicable to this operand type` (dcc64 37.0, 2026-11-29).
- *A nil reference:* `O is TA` is False and `O as TA` is nil - no
  exception (dcc64 37.0, 2026-11-29).
- `is not` (13.0) negates the test (ch.04 §4.9.1).
- ⚠️ *Statically unrelated classes are a COMPILE-time error, not a False:*
  with sibling classes `TDog` and `TCat`, `D is TCat` and `D as TCat` (for
  `D: TDog`) are `E2010 Incompatible types: 'TDog' and 'TCat'` - the test
  needs the target to be a descendant (or ancestor) of the operand's static
  type; the hard cast `TCat(D)` compiles. An interface operand takes a class
  target (`I is TDog`, `I as TObject` compile), but a class operand cannot
  be tested against an interface TYPE with `is` (`O is IInterface`: `E2015
  Operator not applicable to this operand type`). dcc64 37.0, 2026-10-30.
- *AST:* `IsExpr`, `AsExpr`, `TypeCastExpr` (ch.04 §4.10).
