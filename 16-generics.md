# 16 - Generics

Parameterized types and methods, constraints, instantiation, and the
`<`-disambiguation that is the single hardest parsing problem in the language.

Shared productions (`TypeRef`, `GenericArgs`) → [Appendix B
§B.11](B-lexical-grammar.md#b11-type-references).

## Chapter grammar umbrella

```ebnf
GenericParams = "<" TypeParamDecl { ";" TypeParamDecl } ">" ;
TypeParamDecl = TypeParamName { "," TypeParamName } [ ":" ConstraintList ] ;
TypeParamName = { AttributeGroup } Ident ;               (* attributes: 19.3.2 *)
ConstraintList = Constraint { "," Constraint } ;
Constraint    = "class" | "record" | "constructor"      (* kind constraints *)
              | "unmanaged"                               (* Delphi 13; an identifier, 16.4.1 *)
              | TypeRef ;                                 (* class/interface constraint *)
(* GenericArgs = "<" TypeRef { "," TypeRef } ">" is B.11's production; a type
   written in place stands only in a type position, 16.3.1 *)
```

---

## 16.1 Generic types

### 16.1.1 Generic classes, records, interfaces

| | |
|---|---|
| **Introduced** | Delphi 2009 (Win32 native; .NET earlier) |
| **Deprecated** | - |
| **Status** | ✅ Current |

A type parameterized over one or more type parameters.

**Example**

```pascal
type
  TPair<TKey, TValue> = record
    Key: TKey;
    Value: TValue;
  end;

  TList<T> = class
    procedure Add(const Item: T);
  end;
```

**Semantics & parsing notes**

- The declaration name carries `GenericParams` (`TList<T>`); the parameters are in
  scope throughout the type body.
- ⚠️ *Which type declarations take type parameters* (dcc64 37.0,
  2026-11-29): a class, a record, an interface, a static and a dynamic
  array (`TA<T> = array of T`, `TSA<T> = array[0..3] of T`) and the three
  procedural kinds (`TF<T> = function: T`, `TM<T> = procedure(A: T) of
  object`, `TRf<T> = reference to function: T`). Every other declaration
  is `E2508 Type parameters not allowed on this type`: a pointer (`TP<T> =
  ^T`), a set, an enumeration, a subrange, a file type, a class reference
  (`TCr<T: class> = class of T`), a distinct type (`TD<T> = type Integer`),
  a helper (15.3.1) and a plain alias - `TAl<T> = TList<T>` does not
  exist, so a short name for a family of instances is a derived class
  (`TMyList<T> = class(TList<T>)`). An `object` type is `E2029 Identifier
  expected` at its name.
- ⚠️ *Inside its own body the type is named WITH its parameters* - the
  (name, arity) identity of 16.1.2. In `TFoo<T>`, `Next: TFoo<T>` and
  `function Me: TFoo<T>` compile; a bare `TFoo` names an arity-0
  declaration or nothing: `function Bare: TFoo;` in the body is `E2003
  Undeclared identifier: 'TFoo'`, and in the implementation heading
  `function TFoo<T>.Bare: TFoo` it is `E2005 'TFoo' is not a type
  identifier`. dcc64 37.0, 2026-11-29.
- ⚠️ *`<T, U>` is ONE parameter group carrying two names, not two groups* - the
  separator between groups is `;`, and `,` separates names **within** a group
  (`<T; U: class>` is two, `<T, U>` is one). After a `:` the `,` belongs to the CONSTRAINT list: `TG<T: class,
  U>` is one parameter `T` constrained by `class` and a type `U`, which is
  `E2003 Undeclared identifier: 'U'`; a second parameter after a constrained
  one needs `;` (`<T: class; U>`). dcc64 37.0, 2026-10-30.
- ⚠️ *A generic RECORD has a size, and it is the body laid out with the
  parameters bound* - `SizeOf(TPair<Byte, Int64>)` is 16 by the ordinary rules
  of 9.1.2, with `TKey` and `TValue` replaced by the actuals. The parameters
  can appear anywhere a type can: a field, a static array's element, or the
  actual of a nested instantiation (`TOuter<T> = record V: TInner<T>; end`),
  and the substitution has to follow them there.
- ⚠️ *A generic record may NOT contain a variant part over a parameter* -
  `E2569 Type parameter 'T' may need finalization - not allowed in variant
  record`. A `class` constraint does not lift it (a class reference needs no
  finalization, yet `TR2<T: class>` with `0: (A: T)` is the same E2569); only
  `T: record` does - `TR3<T: record>` with the same variant part compiles and
  instantiates as `TR3<Integer>`. dcc64 37.0, 2026-10-30.
- *AST:* `GenericTypeDecl { name, typeParams[], constraints, body }`.

### 16.1.2 Overloading by arity

| | |
|---|---|
| **Introduced** | Delphi 2009 |
| **Deprecated** | - |
| **Status** | ✅ Current |

The same identifier may name types of different generic arity (`TFoo`,
`TFoo<T>`, `TFoo<T1,T2>`).

**Semantics & parsing notes**

- Resolution selects by the **number of type arguments** supplied at the use site.
  A generic type's identity is `(name, arity)`.
- ⚠️ *A reference supplying NO type arguments names the ARITY-0 declaration -
  even when a same-named GENERIC is nearer in scope.* Arity is part of the
  identity, so ordinary "nearest declaration wins" shadowing does not apply
  across arities. dcc-verified:

  ```pascal
  // unit A
  TBase = class ... end;                 // arity 0

  // unit B
  uses A;
  TBase<T: class> = class(TBase)         // arity 1, and its OWN heritage is
    ...                                  // the bare name -> A.TBase
  end;
  TDerived = class(TBase);               // zero args -> A.TBase, NOT B's
  ```

  A typical arrangement: a plain base class in a
  core unit, a same-named generic wrapper over it in a unit above, and code in
  that upper unit using both spellings.
  - ⚠️ *The two declarations are usually in different USED UNITS.* The
    ordinary last-uses-wins rule does not decide between them: arity is part
    of the identity, so a generic declaration in the unit imported later does
    not end the search for a bare name - it goes on to a declaration of
    matching arity.
    The RTL itself has the shape: `TObjectList` is a plain class in the
    container unit and a generic in the generic-collections unit, and any unit
    importing both can write either.
  - The rule is about the reference, not the declaration: the base of `T<...>`
    selects by the supplied argument count. An identifier *inside* `<...>` is
    itself a bare reference - `TDict<Pointer, TList>` means the arity-0
    `Pointer`.
  - ⚠️ *The arity-0 candidate may be a PREDEFINED type rather than a
    declaration*, and then it is not in any unit's scope at all: a unit may
    declare `Pointer<T> = record` beside the compiler's own
    `Pointer`, and the search for a matching arity reaches the predefined
    names too, not only the current unit and its imports:
    `Pointer(X) := nil` in that unit is the predefined type's cast.
  - ⚠️ *Two GENERIC arities of one name are the same rule* - `TFoo<T>` and
    `TFoo<K,V>` are both generic; only the COUNT tells them
    apart. A qualifier binds by it too: `TFoo<K,V>.PNode` is the nested type
    of the two-parameter declaration, also when `TFoo<T>` declares a `PNode`
    of its own.
  - ⚠️ *The two arities may also sit in ONE unit, split across its sections* -
    the generic in the interface, a plain instantiation alias in the
    implementation:

    ```pascal
    interface
    type
      TSomeProvider<T: TSomeControl> = class(TBaseProvider<T>) ... end;
    implementation
    type
      TSomeProvider = class(TSomeProvider<TSomeControl>);   // short name for
                                                            // the common case
    ```

    Here the arities are in the same unit but different scopes. The plain
    class is the nearer declaration, yet its own heritage reference
    `TSomeProvider<TSomeControl>` names the generic, by arity.
- ⚠️ *A FORWARD declaration completes by `(name, arity)` too, and this composes
  with arity overloading.* A unit may declare, in this order:

  ```pascal
  TIterator = class(...) ... end;          // arity 0
  TIterator<T> = class;                    // arity 1, FORWARD
  TList<T> = class(...) ... end;           // needs the forward
  TIterator<T> = class(...) ... end;       // arity 1, the completion
  ```

  The completion is matched against **every** declaration the name already
  carries, not just the most recent or the first: it completes the arity-1
  forward, and the arity-0 class beside it is another type.
  The completion repeats the forward's parameter list exactly - the names
  and the constraints (dcc64 37.0, 2026-11-29): `TFoo<T: class> = class;`
  completed by `TFoo<T> = class ... end` is `E2037 Declaration of
  'TFoo<T:class>' differs from previous declaration`, and so are `TFoo<T> =
  class;` completed by `TFoo<T: class> = class` and by `TFoo<U> = class`
  (only the parameter's NAME differs). Between the two the forward is
  usable as `TFoo<TObject>`. A method's implementation heading is the
  opposite: it repeats the names and never the constraints (16.4.1).
- ⚠️ *A method IMPLEMENTATION is completed by arity as well, at every
  segment of its header.* `TFoo` and `TFoo<T>` may both declare `Clear` in
  one unit; `procedure TFoo<T>.Clear;` completes the generic type's and
  `procedure TFoo.Clear;` the plain one's, in either order. The method name
  carries its own arity the same way: beside `procedure Gen(A: Integer);
  overload;` a class may declare `procedure Gen<T>(A: Integer); overload;`
  - one parameter list - and `procedure TFoo.Gen<T>(A: Integer);` completes
  the generic one (dcc64 37.0, 2026-10-11: both pairs compile and
  run, each body reached by its own call).

---

## 16.2 Generic methods

### 16.2.1 Generic (parameterized) methods

| | |
|---|---|
| **Introduced** | Delphi 2009 |
| **Deprecated** | - |
| **Status** | ✅ Current |

A method (in a generic or non-generic type) with its own type parameters.

**Example**

```pascal
type
  TMath = class
    class function Max<T>(const A, B: T): T; static;
  end;
```

**Semantics & parsing notes**

- ⚠️ *Only a METHOD declares type parameters* (dcc64 37.0, 2026-11-29): an
  instance, class or static method of a class, a record or a helper
  (15.3.1). Not
  - a unit-level routine: `function Max<T>(const A, B: T): T;` outside a
    type is `E2530 Type parameters not allowed on global procedure or
    function`;
  - a routine nested in a routine, a constructor, a destructor or a class
    constructor: `E2528 Type parameters not allowed on this method`;
  - an operator: `class operator Implicit<T>(A: T): TR` is `E2529 Type
    parameters not allowed on operator`;
  - a property, which has no such syntax (`property P<T>: T` is E2147 and
    E2029);
  - a `virtual`, `dynamic` or `message` method (E2533) or a method of an
    interface (E2535) - below.

- ⚠️ *`H2509 Identifier 'T' conflicts with type parameters of
  container type`:* a type parameter of a generic METHOD, or of a generic
  type NESTED in a type (a class, record, interface, array, procedural or
  reference type), named like a type parameter of a generic type around
  it - at any depth, in a class or a record, compared without case and
  printed as the inner one is written (`G3<t>` in `TG<T, U>`: `'t'`).
  The inner parameter hides the outer one; the hint is all there is. It
  is not about members: a nested type, a constant, a method or a
  parameter named `T` in `TG<T>` is silent, and a field, class var or
  property `T` is `E2004 Identifier redeclared`. Reported at the inner
  parameter's own token, where the state is read too (`procedure G4<
  {$HINTS OFF} T {$HINTS ON} >;` is silent, `G5<T {OFF} > {ON};` is
  not); dcc repeats the row once per enclosing type. dcc64 37.0,
  2026-11-27.
- Type arguments may be **explicit** (`TMath.Max<Integer>(a, b)`) or
  **inferred** from the value arguments (`TMath.Max(a, b)`) - see 16.5.
- ⚠️ *A generic method with no required parameters is CALLED without
  parentheses, type arguments and all* - the ordinary paren-less call (ch.06),
  unchanged by the `<...>`. `Node.GetData<TItem>` in a value position is a call
  whose type is the result with `T := TItem`, exactly like
  `Node.GetData<TItem>()`: `var A := Node.GetData<TItem>;` makes `A` a
  `TItem`, `Node.GetData<TItem>.Site` reads the member straight off it, and
  `var Z: Integer := Node.GetData<TItem>;` is E2010 `Integer` vs `TItem`
  (dcc64 37.0, 2026-09-25). The syntax does not tell it from an
  instantiation (it is shaped like `TList<Integer>`): `Id<Args>` whose `Id`
  binds a ROUTINE, in a value position, is a call.
- ⚠️ *Constraints live on the DECLARATION here too* (§16.4.1 states the rule
  and its error), so a generic method's implementation header repeats a bare
  `<T>`:

  ```pascal
  // interface
  function GetNamedObject<T: TRttiNamedObject>(const AName: string): T;
  // implementation - no constraints, and dcc refuses them here
  function TRttiType.GetNamedObject<T>(const AName: string): T;
  ```

  Inside that body a `T` value therefore has the members the constraint on
  the METHOD's declaration gives it. Note the implementation name is a flat
  run of segments and **each
  segment may carry its own parameter list** (`TList<T>.Sort`,
  `TFinder.Pick<T>`), so the owner of a list is the segment immediately before
  it. System.Rtti's `GetNamedObject` is such a case: its body calls
  `Obj.HasName`, which only the constraint can answer for.
  The rule reaches past the innermost type: in `function TDict<K,
  V>.TEnum.MoveNext(A: V): Boolean` (TEnum nested in `TDict<K; V: TItem>`)
  the list follows `TDict`, so `A.Site` and a local `Loc: V` see TItem's
  members although the method belongs to TEnum. And among OVERLOADED generic
  methods the body's parameter is the one of the overload its header
  implements, matched by the parameter list like any overload (6.3.1): with
  `Get<T: TItem>(A: Integer): T; overload;` and `Get<T: TOther>(const S:
  string): T; overload;`, the body of `TFinder.Get<T>(const S: string)`
  accepts `Result.OtherM` and rejects `Result.ItemM` (`E2003`). dcc32 /
  dcc64 37.0, 2026-10-13.
- ⚠️ *A value parameter may reuse a type parameter's own name* - dcc-verified:

  ```pascal
  class function TConv<T, TT>.Cast(const T: T): TT;
  ```

  is legal (`T` the type parameter, `T` the parameter typed by it). The type
  parameters and the value parameter list are two DIFFERENT scopes - the type
  parameters' own scope sits between the method's declaring scope and the
  parameter/body scope, so the parameter's `T` shadows the type parameter's
  `T` for the rest of the signature and body, exactly as an inner block's
  local shadows an outer one (3.3.1); it is not a same-scope redeclaration.
- ⚠️ *A generic method cannot be virtual, and an interface cannot declare
  one.* `procedure V<T>; virtual;`, `dynamic`, and a `class procedure
  CV<T>; virtual;` are each `E2533 Virtual, dynamic and message methods
  cannot have type parameters`; `procedure M<T>;` in an interface is `E2535
  Interface methods must not have parameterized methods`. So a generic
  method is always statically bound - no VMT slot, no interface slot - and a
  call to one never dispatches. dcc64 37.0, 2026-10-30.
- *AST:* `MethodDecl { typeParams[], … }`.

---

## 16.3 Instantiation & the `<` ambiguity

### 16.3.1 Generic instantiation syntax

| | |
|---|---|
| **Introduced** | Delphi 2009 |
| **Deprecated** | - |
| **Status** | ✅ Current |

Supplying type arguments produces a concrete (closed) type.

**Example**

```pascal
var L: TList<Integer>;
L := TList<Integer>.Create;
P := TPair<string, Integer>.Create('a', 1);
```

**Semantics & parsing notes**

- ⚠️ **THE core parser ambiguity.** `<` after an identifier may begin a generic
  argument list **or** be the less-than operator. Which one it is depends on
  the position and on what the identifier names:
  - In a **type position** (after `:` in a declaration, in `uses`-free type refs),
    `Id<…>` is always generic args.
  - ⚠️ *Not after `class of`:* dcc accepts no instantiation there at all.
    `TMeta = class of TG<Integer>;` is `E2029 ';' expected but '<' found`,
    and so is `type TM = class of TH<T>;` nested in `TH<T>` itself (a bare
    `class of TH` there is `E2003 Undeclared identifier: 'TH'`); through an
    alias, `TGI = TG<Integer>; TMeta2 = class of TGI;` is `E2021 Class type
    required`. What works is a non-generic class derived from the
    instantiation: `TGI = class(TG<Integer>) end; TMeta3 = class of TGI;`.
    dcc64 37.0, 2026-10-31.
  - In an **expression position**, dcc does not scan the tokens: it decides
    by what the head NAMES (next bullet) - `TList<Integer>.Create` is an
    instantiation because `TList` names a generic type, not because `>` is
    followed by `.`.
  - ⚠️ *dcc decides by what the head NAMES, not by syntax* (dcc64 37.0,
    2026-10-13): after a generic routine the list is type arguments
    whatever follows - `N.GetData<PRec>^.X`, `V.AsType<Integer> + 1`,
    `V.AsType<Integer> - 1`, `W.AsType<TBytes>[0]` all compile as generic
    calls; after a value, `F(A < B, C >= D)`, `F(A < B, C > (D))` and
    `F(0 < A, B >= 1)` are two comparisons each, and `VA < VB > -VC` over
    Variants is a comparison chain. The tokens alone do not decide the
    reading.
  - ⚠️ *`(` after a list with a top-level comma is decided by the head
    alone* (dcc64 37.0, 2026-10-30). In `F(H < I1, ..., In > (E))` the list is type
    arguments when `H` names a generic type (a cast) or a generic routine -
    a bare generic method, `H.Gen<Integer, string>(D)`, and an overload set
    that holds a generic overload, `H.Ovl<Integer, string>(D)` beside a
    plain `Ovl(X: Integer)`: one argument. It is `n` arguments - `H < I1`,
    the middle items as values, `In > (E)` - when `H` names a value: a
    variable, a field (`Fld`, `H.Fld`, `R.F`), a parameter, a constant, a
    property, a NON-generic routine called without parentheses (`PlainF`,
    `H.NonGen`), and a local that SHADOWS a generic method of the same name
    (3.3.2: the innermost declaration decides, its kind decides the
    reading). Three items give three arguments, `Foo3(A < B, E, C > (D))`
    for `Foo3(Boolean; Integer; Boolean)`. The overload chosen for `F`
    follows: `Foo(Gen<Integer, string>(D))` takes `Foo(Integer)`,
    `Foo(Fld < B, C > (D))` takes `Foo(Boolean; Boolean)`.
  - *AST:* where the parse cannot decide, a FLAT `Ambiguous` node: an item
    of an argument, index or set-constructor list that is exactly `H <
    I1, ..., In > ( E )` - `H` a name or a dotted name, each `Ii` a name or
    a dotted name, `E` one expression, and the list's `,` or closer right
    after the `)` - has the leaves `H`, `I1` ... `In` and the parenthesis
    `( E )` as its children, in token order, no grouping; the `<`, the `,`s
    and the `>` are its own. The reading - a generic call or cast, `n`
    comparisons, or not yet known - is decided by what `H` binds to and
    lives beside the tree, which is not rewritten. Any other `(` shape (a
    tail with several arguments, `Aggregate<Integer, string>(5, F)`; an
    operator or selector after the `)`; a head with a prefix or an operand
    to its left) keeps the call or cast reading: in each of them the tail
    parses differently in the two readings, so no flat node can hold both.
  - *A `>` glued to a dereference*, `GetData<PRec>^.X`: lexed context-free,
    `^.` after an operator is a caret character (B.6.2); a `^.` character
    right after a comparison's `>` is never written, so a lexer can take
    `>^.` (no space) as `>` then `^`.
- ⚠️ *A closing `>` written with NO space before a following `=` lexes as ONE
  `>=` token*, a plain maximal-munch consequence with no generics-awareness in
  it: `TFoo<T, U>= class` and `AList.Sort<T>= ...`. dcc still compiles it
  (`TFoo < T, U >= class (TObject)` too): where a bare `>` is expected to
  close a generic-parameter or type-argument list, a fused `>=` satisfies
  that `>`, and its remainder `=` is the next token - not a syntax error.
- ⚠️ *Args on every dotted segment:* generic arguments may appear on **intermediate**
  segments of a qualified name, not just the last - nested types of generic types
  (`TDictionary<string, Integer>.TPairEnumerator`) and generic-method calls on
  them. See §B.11 `TypeSegment`.
- *A nested alias inside a generic type belongs to the instance:* with
  `TBox<T> = class type TItems = array of T; TGetA = TFunc<T>; TL =
  TList<T>; ... end`, a `TBox<TRec>`'s `Items` walks `TRec`, `GetA()` is a
  `TRec`, `for R in BX.L` walks `TRec` - the alias is resolved and then
  closed over the instance it was reached through (dcc32 / dcc64 37.0,
  2026-10-12).
- ⚠️ *Implementation headers:* method bodies of a generic type repeat the type
  parameters in the qualified name - `function TDelegatedComparer<T>.Compare(...)`,
  `procedure TDict<K,V>.TEnum.MoveNext;`. Here `<T>` is a **parameter re-declaration**
  (introduces `T` into the body's scope), not an instantiation - the RTL's
  `Generics.Defaults`/`Collections` implementations are wall-to-wall examples. See
  ch.06 `ImplName`.
- ⚠️ *Inheriting from an instantiation closes the ancestor's members over its
  arguments, and that substitution has to survive every hop of the walk.*
  `TThingList = class(TObjectList<TThing>)` inherits `property Items[I]: T` from
  `TList<T>` two hops up; at any use site inside or outside TThingList, `Items[I]`
  is a `TThing`. In detail:
  - the substitution COMPOSES along the chain - a descendant's arguments
    apply to its ancestor's heritage reference too;
  - it is the one of the hop the member was FOUND at, not of the type the
    lookup STARTED from - the starting type is frequently the one with no
    arguments at
    all. An ALIAS of an instantiation is such a starting type too, and the
    member's type need not BE a parameter:
    with `TApiList<T: TObj> = class Data: TArray<T>; end` and `TCusts =
    TApiList<TCust>`, `for var L in A.Data` over `A: TCusts` walks `TCust`
    and `L.Created` is TCust's field, exactly as over `A: TApiList<TCust>`
    (dcc64 37.0, 2026-11-02);
  - it travels with a NESTED type of the generic. Such a type has no
    arguments of its own - `TList<T>` declares `arrayofT = array of T` and
    returns it from `property List` - but its definition
    is written in the enclosing generic's parameters, and indexing it gives
    the instance's argument. The RTL's own containers are built
    this way, so `with SomeList.List[I] do` is ordinary code. It travels the
    same way when the nested type is an ARGUMENT of another instantiation:
    `TLoader<F>` declaring `TElement = record Val: F; end` and `FKeys:
    TArray<TElement>`, then in a method of `TRecLoader = class(TLoader<TRec>)`
    a bare `FKeys[0].Val.Fld` is TRec's field (`.Nope` is E2003 'Nope', a
    member of TRec), and so is `FCache[0].Value[0].Fld` through `TCache =
    TPair<string, TArray<F>>`; under `TObjCache<K; V: class> =
    class(TLoader<V>)`, `FKeys[0].Val.Free` is V's constraint's (dcc64 37.0,
    2026-10-29). It travels just
    the same when the nested type is WRITTEN, through the instance or an
    alias of it: with `TGen<T: TObj>` declaring `TItems = array of T`, `PItems
    = ^TItems`, an enumerable class `TValues` and `Items: TItems`, and `TGenA =
    TGen<TRec>` - `IT: TGen<TRec>.TItems`, `IT2: TItemsA` with `TItemsA =
    TGenA.TItems`, `V: TValuesA` with `TValuesA = TGen<TRec>.TValues`, `P:
    TPItemsA` with `TPItemsA = TGen<TRec>.PItems` - `IT[0].Fld`, `for var E in
    IT2`, `for var E in V`, `P^[0].Fld` are TRec's, in the generic's own unit
    as in another; so are `A.Items[0].Fld` and `for var E in A.Items` over `A:
    TGenA`. dcc64 37.0, 2026-11-02.
- ⚠️ *Instantiations are STRUCTURALLY compatible, not nominally distinct per use
  site* - an explicit exception to Object Pascal's otherwise-nominal type
  system (contrast the ARRAY case, ch.08 §8.1: two independently-declared array
  types of identical shape stay incompatible). Two `TList<Integer>`
  instantiations written in different units aren't merely "compatible", they
  ARE the same type: the compiler builds one concrete type per `(generic
  template, type-argument list)` pair, wherever it's first needed, and every
  later use of the same pair resolves to that one type (dcc-verified, dcc32
  37.0: a `TList<Integer>` produced by one unit's function and a
  `TList<Integer>`-typed variable declared in the caller's own unit are
  directly assignment-compatible with no cast, and `TClass(TList<Integer>) =
  TClass(TList<Integer>)` evaluated at the two separate sites is `True`). An
  instantiated type's identity is `(generic, type arguments)`,
  not its declaration or use site. (A generic interface's GUID is not part
  of it: all instances share the one written, 14.1.1.)
  - *The arguments are compared as TYPES, weak aliases followed (2.5.1):*
    with `PInfo = PiT.PInfo` in unit PiA, `TBox<string, PiA.PInfo>` and
    `TBox<string, PiT.PInfo>` are one type - `TypeInfo` of the two is equal,
    the records assign both ways and to an alias `TBoxA = TBox<string,
    PInfo>`, and a literal `function(const X: TBox<string, PiT.PInfo>):
    Boolean` passed where `Pick(const P: TPred<TBox<string, PInfo>>)` and
    `Pick(const P: TPred<Integer>)` are overloads calls the TBox one. A
    distinct `PDist = type PiT.PInfo` argument makes another instantiation:
    `TBox<string, PDist> := TBox<string, PiT.PInfo>` is `E2010`.
    dcc64 37.0, 2026-10-13.
- *Monomorphization: one method-body copy per distinct instantiation, even for
  a T-independent method.* Each closed instantiation gets its own compiled copy
  of every method, whether or not that method's body actually mentions `T` -
  the compiler does not detect and share type-parameter-independent code
  across instantiations (dcc32 37.0: a program instantiating a generic class
  with two distinct type arguments has more code than the identical program
  instantiating it with one, the method never referencing `T`). Code size
  scales with the number of distinct instantiations
  actually used, not with the number of generic declarations.
- ⚠️ *A generic class's `class constructor` runs once PER instantiated type,
  not once overall* - each closed instantiation is its own type with its own
  class-level storage, so it gets its own class-constructor run and its own
  independent `class var`s. This is the generic-specific case that
  [`15-class-mechanics-helpers.md`
  §15.1.5](15-class-mechanics-helpers.md#1515-class-constructors--destructors)'s
  "runs once at unit initialization" doesn't cover - that description is
  accurate for an ordinary, non-generic class, just incomplete for a generic
  one (dcc-verified, dcc32 37.0: a generic class's `class constructor`
  incrementing a `class var` counter, instantiated and used as both
  `TBox<Integer>` and `TBox<string>`, printed its marker TWICE - once per
  instantiation - and each instantiation's own counter independently reached
  `1`, not `2`, confirming the `class var` storage itself is also
  per-instantiation, not shared across them).
- ⚠️ *A type argument may be a type WRITTEN IN PLACE - in a type position
  only* (dcc64 37.0, 2026-11-27):
  - In a type declaration's right side, a variable's, a field's, a typed
    constant's, a parameter's and a result's type, and an ancestor
    (`class(TList<array[0..1] of Integer>)`), an argument may be any type a
    variable may have, written there: `TG<array[1..2] of Char>`, `TG<array
    of Integer>`, `TG<packed array[0..3] of Byte>`, `TG<(eA, eB)>`, `TG<set
    of Byte>`, `TG<set of (sA, sB)>`, `TG<^Integer>`, `TG<string[10]>`,
    `TG<procedure>`, `TG<procedure(A: Integer)>`, `TG<function: Integer>`,
    `TG<procedure of object>`, `TG<record X: Integer; end>`, `TG<file of
    Integer>`, `TG<file>`, nested: `TG<TG<array[0..1] of Byte>>`.
  - Not there: a class, interface or object type and `class of` are `E2058
    Class, interface and object types only allowed in type section`, as in a
    variable's type; `reference to` is `E2003 Undeclared identifier:
    'reference'` (17.1.1); `type Integer` is E2029. A SUBRANGE cannot be
    written at all: its upper bound is an expression, which reads the closing
    `>` as a comparison - `TG<1..5>;`, `TG<'a'..'z'>`, `TG<0..(3)>` are all
    `E2029 Expression expected but ';' found`; `TG<(1..5)>` is E2029 too.
  - Not in an EXPRESSION, nor in an inline variable's type: dcc reads both as
    expressions, where `TG<` is a comparison - `SizeOf(TG<array[1..2] of
    Char>)`, `Default(TG<set of Byte>)`, `TC<^Integer>.Create`, `var V:
    TG<set of Byte>` in a statement are `E2003 Undeclared identifier: 'TG'`
    (with an E2029 or E2008 after it); a generic method's argument,
    `C.M<array[0..1] of Byte>(Z)`, is `E2531 Method 'M' requires explicit
    type argument(s)`. A var section's `var V: TG<array[0..1] of Byte>` in
    the same routine compiles.
  - Each writing is a type OF ITS OWN, as an anonymous type in a variable's
    slot is (8.1.1): `A: TG<array[1..2] of Char>; B: TG<array[1..2] of
    Char>` then `A := B` is `E2008 Incompatible types`, and so is the
    assignment through an alias `TA = TG<array[1..2] of Char>` to a third
    writing; `TG<(eA, eB)>` and `TG<(eC, eD)>` give `E2010 Incompatible
    types: 'TG<:2>' and 'TG<:3>'` - dcc names an anonymous argument `:N`. A
    property and its field written alike, `FA: TG<array[0..1] of Byte>;
    property PA: TG<array[0..1] of Byte> read FA`, are E2008. One alias,
    `TX = TG<array[0..1] of Byte>; X, Y: TX`, is one type: `X := Y`
    compiles, and so do the names of one declaration, `X, Y: TG<array[0..1]
    of Byte>`.
    - *Sets and files are the exception:* two writings of `set of Byte`, or
      of `file of Byte`, make ONE instance - `A: TG<set of Byte>; B: TG<set
      of Byte>` then `A := B` compiles, as a set type is identified by its
      base (2.4.1). Every other kind is a type per writing: a pointer, a
      `string[N]` (`string[5]` twice too), a procedural type, `of object`
      included, a record, an enumeration, a dynamic array.
    - *The code follows the message:* dcc names an anonymous array argument
      by its text, every other anonymous argument `:N` by its writing. Two
      instances whose names read alike - two arrays of one shape - give
      `E2008 Incompatible types`, which names neither; two whose names
      differ give `E2010` naming both: `TG<array[0..1] of Byte>` against
      `TG<array[0..2] of Byte>` is `E2010 'TG<array[0..1] of Byte>' and
      'TG<array[0..2] of Byte>'`, two `TG<^Integer>` are `E2010 'TG<:01>'
      and 'TG<:11>'`, a record argument against TG<Integer> is `E2010
      'TG<:1>' and 'TG<Integer>'`. (The `:N` numbering is dcc's own and not
      a rule to reproduce.)
    dcc64 37.0, 2026-11-27.
  - Two instances of one generic over different arguments are two types
    wherever a type is compared, not only at an assignment: a `var`
    argument `PV(B)` for `var V: TG<Integer>`, B a `TG<Byte>`, is `E2033
    Types of actual and formal var parameters must be identical: TG<Integer>
    and TG<Byte>`, a value argument E2010; a class instance meets an
    instance of the generic in its ANCESTRY by the arguments as closed
    there - `TD<T> = class(TC<T>)`, then `C1: TC<Integer> := D2` for `D2:
    TD<string>` is `E2010 'TC<Integer>' and 'TD<string>'`, while `TC2 =
    class(TC<Integer>)` goes to a `TC<Integer>` and not to a `TC<string>`.
    There is no variance: instances over RELATED arguments are unrelated
    types too - `LA := LD` for `LA: TList<TAnimal>` and `LD: TList<TDog>`,
    TDog a descendant of TAnimal, is `E2010 Incompatible types:
    'TList<TAnimal>' and 'TList<TDog>'` (dcc64 37.0, 2026-11-29).
    The comparison is the identity bullet's above: argument by argument,
    weak aliases followed
    (`TI = TG<Integer>` assigns both ways with `TG<Integer>`, `TG<TD>` for
    `TD = type Integer` does not), and recursively through a nested
    instance (`TG<TG<Integer>>` vs `TG<TG<Byte>>` is E2010).
  - An enumeration written there declares its values in the enclosing scope,
    as one in a variable's slot does: `A: TG<(eA, eB)>` then `A.F := eB`
    compiles; a second `TG<(eA, eB)>` is `E2004 Identifier redeclared:
    'eA'`; the values are of the argument's type - `E: (eA2); E := eA` is
    E2010.
  - The instance's members are typed by it: `A.F[3]` over `TG<array[1..2]
    of Char>` is `E1012 Constant expression violates subrange bounds`,
    `A.F.Y` over `TG<record X: Integer; end>` is `E2003 Undeclared
    identifier: 'Y'`, `A.F.Nope` over an array argument `E2018 Record,
    object or class type required`.
  - Delphi 12 (dcc 36.0) takes the same shapes (`TG<array[1..2] of Char>`,
    `TG<(eA, eB)>`).
- *AST:* `GenericInstantiation { genericName, typeArgs[] }`.

---

## 16.4 Constraints

### 16.4.1 Type-parameter constraints

| | |
|---|---|
| **Introduced** | Delphi 2009 |
| **Deprecated** | - |
| **Status** | ✅ Current |

Constraints restrict the types a parameter accepts and unlock operations on it.

**Grammar**

```ebnf
Constraint = "class" | "record" | "constructor" | "unmanaged" | TypeRef ;
```

**Example**

```pascal
type
  TFactory<T: class, constructor> = class
    function MakeOne: T;
  end;
  TBox<T: IComparable> = class end;       // interface constraint
  TStore<T: TPersistent> = class end;     // specific-class constraint
```

**Semantics & parsing notes**

- *Kind constraints:* `class` (a reference type), `record` (a value type),
  `constructor` (has an accessible parameterless constructor - enabling
  `T.Create`). They may combine (`T: class, constructor`).
- **What each constraint UNLOCKS on a value of type T**, which is the question a
  member lookup asks (all dcc32 37.0-probed):
  - *no constraint* - T is an opaque type (dcc64 37.0, 2026-11-29). A
    value can be declared, assigned, passed, defaulted (`Default(T)`),
    sized (`SizeOf(T)`, `SizeOf(V)`), addressed (`@V`, `^T`), asked for its
    `TypeInfo(T)` and compared with another T by `=` and `<>`. It has no
    member (`V.Foo` is `E2003`), no ordering and no arithmetic (`A < B`,
    `A + B`: `E2015 Operator not applicable to this operand type`), no
    comparison with `nil` (E2015), no cast in either direction (`T(O)` of
    an object, `T(I)` and `Integer(V)` of an Integer: `E2089 Invalid
    typecast`), and `O is T` / `O as T` are E2015.
  - `T: class` - **TObject's members**. `V.Free` and `V.ClassName` compile under
    a bare `class` constraint, because a reference type is a class and every
    class descends from TObject - System's, not a `TObject` the `uses`
    clause names (§11.1.1). It also makes T a class for the operators:
    `T(O)`, `O is T` and `O as T` of an object, `V = nil` and the
    assignment of a T to a TObject compile; a TObject to a T is still
    `E2010 Incompatible types: 'T' and 'TObject'` (dcc64 37.0, 2026-11-29).
  - `T: record` and a lone `T: constructor` - **nothing**. The same `V.Free` is
    `E2003 Undeclared identifier` under either.
  - `T: TBase` / `T: IFoo` - that type's members, and its ancestors'.
  - `T.Create` needs the `constructor` keyword specifically: under `T: class`
    alone it is `E2568 Can't create new instance without CONSTRUCTOR constraint
    in type parameter declaration`.
  - ⚠️ *A lone `constructor` does not make T a class.* `T.Create` - through
    the TYPE - is the one thing it unlocks: `V.Create` on a value is `E2003`,
    and so are `V.ClassName`, `V.ToString` and `T.Create.Free` (the result
    is a T, with no members); `V = nil` is `E2015`. Together with `class`, T
    has all of TObject's members (`V.Free`, `T.Create.Free` compile). Every
    class type meets it - `TObject.Create` is always inherited, so even a
    class whose own `Create` takes parameters passes (the last bullet of
    this section says what `T.Create` then runs); a non-class does not:
    `TG<TRec>` (a record) and `TG<IInterface>` are `E2513 Type parameter 'T'
    must have one public parameterless constructor named Create`. dcc64 37.0
    also accepts `TG<Integer>` - a compiler gap, not a rule: a class
    reference is the only kind the constraint is written for. dcc64 37.0,
    2026-10-16.
    - *What `E2513` refuses, exactly:* a record, an `object` (with
      a constructor of its own or not), an interface, a dispinterface and an
      anonymous-method type (`reference to procedure`, itself an interface).
      Every other argument passes: a class, a class reference, `Integer`,
      `Double`, `string`, `Variant`, an enumeration, a set, a dynamic array,
      a typed pointer, `Pointer` and a plain procedural type. dcc64 37.0,
      2026-11-13.
    - `V.Create` on a value under `T: class` (with or without `constructor`)
      is not `E2003` but `E2382 Cannot call constructors using instance
      variables`; under `T: class` alone `T.Create` is `E2568` (above).
      dcc64 37.0, 2026-11-13.
- ⚠️ *`unmanaged` (Delphi 13; dcc 36.0 has none: `E2003 Undeclared
  identifier: 'unmanaged'`)* - T must be a type with no automatic
  initialization, finalization or copy: the complement of 20.3.1's managed
  set. dcc64 37.0, 2026-11-27:
  - *A word, not a type name - yet not reserved.* It is an identifier
    everywhere else (`var unmanaged: Integer` compiles), but in a constraint
    it is the constraint even with a TYPE of that name in scope: with
    `unmanaged = class end`, `TK<T: unmanaged>` is still the constraint -
    `TK<string>` is E2668, `TK<unmanaged>` (the class) compiles. A parser
    reads the bare identifier before `,` `;` `>` as the word; a dotted
    `unmanaged.TFoo` is a type name.
  - *Accepted* (no report): Integer, Char, Double, Extended, Real48,
    Boolean, an enumeration, a set, Pointer, a typed pointer (PChar), a
    static array of unmanaged elements, a record whose fields are all
    unmanaged (a variant record too), an instance of one (`TG2<Integer>`
    with `TG2<T> = record F: T; end`), ShortString and `string[N]`, a CLASS
    (TObject too) and a class reference, a plain or `of object` procedural
    type (TNotifyEvent).
  - *Refused* - `E2668 Type parameter 'T' must be a unmanaged type` (dcc's
    grammar): string, AnsiString, RawByteString, WideString, Variant,
    OleVariant, an interface, a dynamic array (`TArray<Integer>`), a
    `reference to` type, a record with a managed field - directly or
    nested (`TRecN = record R: TRecS; end`) - or with a lifecycle operator
    (`class operator Initialize` on an Integer-only record), an `object`
    with a managed field, a static array of a managed element, an instance
    of a record over a managed argument (`TG2<string>`), a type written in
    place that is any of these (`TG<array[0..1] of string>`, 16.3.1).
  - *An open type parameter never meets it*: `TH<U: unmanaged> = record X:
    TG<U>; end` is E2668, as are `TK<U>` and `TK<U: class>`.
  - *A generic method* - `procedure M<U: unmanaged>(A: U)` - is checked at
    an explicit instantiation the same way: `C.M<string>('a')` is E2668
    naming `'U'`.
  - *With the other constraints* (either order, the first conflict reported,
    as for the rest of this list): `record`, `class` and `constructor` are
    `E2516 Constraint '<the later word>' is conflicting with previous
    constraints` - `unmanaged, record` names `'record'`, `record, unmanaged`
    names `'unmanaged'`; an interface type is `E2666 Constraint 'unmanaged'
    and interface type constraint cannot be specified together`, a class
    type `E2665 Constraint 'unmanaged' and class type constraint cannot be
    specified together` (both naming `unmanaged` in either order); a second
    `unmanaged` is `E2603 Constraint 'unmanaged' cannot be specified more
    than once`.
  - *What it unlocks on a value of T*: nothing a member lookup sees - `V.Free`
    is E2003, `V = nil` is `E2015 Operator not applicable to this operand
    type`; what compiles is what an unconstrained T allows (the first row
    of the list above).
- ⚠️ *A generic METHOD's overloads are filtered by their constraints before
  the arguments choose.* With `Two<T: class>(A: Integer)` and `Two<T:
  record>(A: string)` overloaded, `F.Two<Integer>('a')` compiles (the
  `record` one), `F.Two<Integer>(1)` and `F.Two<TObject>('a')` are `E2250
  There is no overloaded version of 'TF.Two<System.Integer>' that can be
  called with these arguments` - the overload whose constraint the type
  argument meets does not take the arguments, the other one is no
  candidate. Only when EVERY overload of that arity refuses the argument is
  the constraint itself the error: `Pick<T: class>(A: Integer)` beside
  `Pick<T: class>(A: string)` gives `F.Pick<Integer>(1)` `E2511`.
  dcc64 37.0, 2026-11-13.
- *Type constraints:* a class type (T must descend from it) or interface (T must
  implement it). `T: TBase, IFoo` combines.
  - ⚠️ *A constraint named through an alias is the aliased type* (dcc64 37.0,
    2026-10-10): with `TBaseAlias = TBase`,
    `TG<T: TBaseAlias>` accepts `TG<TDerived>` and `TG<TBase>`, and
    `TG<TObject>` is `E2515 Type parameter 'T' is not compatible with type
    'TBase'` - the message names the real class, not the alias.
  - ⚠️ *Which constraint lists are legal, and the error for each that is
    not* (dcc64 37.0, 2026-10-30):
    - `class, record` - `E2507 CLASS constraint and RECORD constraint cannot
      be specified together`; `record, constructor` - `E2516 Constraint
      'constructor' is conflicting with previous constraints`; `record, IFoo`
      - `E2666 Constraint 'record' and interface type constraint cannot be
      specified together`; `class, TBase` - `E2552 CLASS or RECORD constraint
      and class type constraint cannot be specified together`.
    - Repeats: `TBase, TBase` - `E2553 Class type constraint cannot be
      specified more than once`; `IFoo, IFoo` - `E2670 Identical interface
      type constraint cannot be specified more than once`; `constructor,
      constructor` - `E2603 Constraint 'constructor' cannot be specified
      more than once`.
    - Not a constraint type: `Integer` and `TObject` (alone or after another
      class, `TBase, TObject`) are `E2510 Type 'TObject' is not a valid
      constraint` - write `class` for "any class"; `string` is a keyword, so
      `<T: string>` is a syntax error (`E2029 Identifier expected`).
    - Legal: `class, IFoo`, `TBase, IFoo, constructor`, an interface alone
      (`IInterface` included), a class type alone (`TInterfacedObject`), and
      another parameter of the same list (`<T: TBase; U: T>`).
    - *Order and kinds* (dcc64 37.0, 2026-11-21): the list is read left to right and the FIRST
      conflict is the one error of that type parameter, at the constraint
      that makes it. Either order of a pair is the same error: `record,
      class` is E2507; `TBase, class` and `TBase, record` are E2552; `IFoo,
      record` is E2666; `constructor, record` is E2516 naming the later word
      (`Constraint 'record' is conflicting with previous constraints`).
      `constructor` with `class` is legal in either order. A repeated word is
      E2603 for each of the three (`class, class`: `Constraint 'class'
      cannot be specified more than once`); any two class types are E2553
      (`TInterfacedObject, TBase`), TObject alone is E2510 before that. A
      type that is neither a class nor an interface is E2510 naming it as
      written - a record (`TRecX`), `TArray<Integer>`, a class reference
      (`TClass`), `Pointer`, `Variant`; a `reference to` type is an
      interface and is a legal constraint.
  - *What each kind rejects at instantiation:* `class` - `E2511 Type
    parameter 'T' must be a class type` for an interface or a record;
    `record` - `E2512 Type parameter 'T' must be a non-nullable value type`
    for `string` or a class (`Integer` is accepted); an interface type -
    `E2514 Type parameter 'T' must support interface 'IFoo'` for a class not
    implementing it (an interface type argument equal to the constraint is
    accepted); a class type - `E2515` (above). dcc64 37.0, 2026-10-30.
  - ⚠️ *What meets an interface constraint `T: IFoo` is what an interface's
    own rules give (14.2.1), not a value's conversions:* a class meets it
    when its own heritage list or an ancestor class's LISTS IFoo (`TDesc =
    class(TImpl)` with `TImpl = class(TInterfacedObject, IBase)` meets `T:
    IBase`); listing only a DESCENDANT interface does not (`class(
    TInterfacedObject, IDer)` with `IDer = interface(IBase)` is `E2514 Type
    parameter 'T' must support interface 'IBase'`; listing `IDer, IBase`
    meets it). An interface meets it when it is IFoo or descends from it
    (`IDer` meets `T: IBase`, every interface meets `T: IInterface`), not
    when it is IFoo's ancestor (`IInterface` for `T: IBase` is E2514). A
    generic class meets an instance through its own list in the argument's
    frame (`TGImpl<Integer>` with `TGImpl<X> = class(TInterfacedObject,
    IG<X>)` meets `T: IG<Integer>`; `TGImpl<string>` is E2514). Anything
    else is E2514 - a class listing nothing (TObject), a record, a number, a
    Boolean, a character, an enumeration, a set, `string`, Variant, a static
    or dynamic array, a typed pointer, a plain procedural type, a class
    reference. A `reference to` type is an interface (17.1.1): it meets `T:
    IInterface` and is E2514 for `T: IBase`. dcc64 37.0 also accepts the
    untyped `Pointer` for `T: IBase` - read as a compiler gap, not a rule.
    With `T: TImpl, IDer` both are checked (`TKCI<TImpl>` is E2514 for
    IDer). A constraint named through an alias is reported by the
    interface's real name (`IBA = IBase`: `'IBase'`). dcc64 37.0,
    2026-11-13.
  - ⚠️ *Combining means the UNION of what each unlocks: a member is looked
    up in ALL of them.* `TKey: IComparable<TKey>, IEquatable<TKey>, IHashable`
    makes `AKey.Compare`, `AKey.Equals` and `AKey.Hash` equally legal.
- ⚠️ Constraints are written **once, on the declaration**. A method body may not
  repeat them - `procedure TList<T>.Sort;` carries a bare `<T>` - and the
  body's parameter has the constraints of the declaring type's (a generic
  METHOD's own parameters, those of
  the method's declaration - 16.2.1). Repeating one is a syntax error:
  `procedure TL<T: class>.Sort;` is `E2029 ',', ';' or '>' expected but ':'
  found`. dcc64 37.0, 2026-10-30. The method's own parameters are
  no exception: `procedure TL.M<U: class>;` is the same E2029, and so is a
  constraint on a later parameter of the type's list (`procedure TL<T; K:
  record>.Sort;`) - one per header, at its first `:` (dcc64 37.0,
  2026-11-20). In a class body
  `procedure M<U: class>;` is the declaration and takes them.
- *A generic METHOD's constraints are checked at an explicit
  instantiation like a type's* - `F.Pick<TObject>(O)` against `Pick<T:
  TItem>` is `E2515 Type parameter 'T' is not compatible with type 'TItem'`,
  `TCaster.Cast<Integer>(O)` against `Cast<T: class>` is `E2511`, and
  `F.Pick<TSub>(O)` with TSub a TItem descendant compiles. dcc32 / dcc64
  37.0, 2026-10-13.
- ⚠️ `class`/`record`/`constructor` here are **constraint keywords**, not type
  declarations - parse within the `GenericParams` constraint list, not as a class
  body. `unmanaged` is the fourth word, and the one that is not reserved
  (above).
- ⚠️ *The `constructor` constraint is not enforced against the ACTUAL type
  argument at instantiation - it only unlocks the `T.Create` syntax, it does
  not verify `T` genuinely has an accessible parameterless constructor of its
  own.* If the bound type's own `Create` takes required parameters (so a
  DIRECT, non-generic call to a parameterless `Create` on it would fail to
  compile), `T.Create` inside the generic body still compiles and, at run
  time, silently resolves to the nearest ancestor's parameterless constructor -
  ordinarily `TObject.Create` - leaving that type's own fields exactly as they
  were before allocation, never touched by its real constructor
  (dcc-verified, dcc32 37.0: `TFoo<T: constructor>` calling `T.Create` inside a
  method, instantiated as `TFoo<TNoDefaultCtor>` where `TNoDefaultCtor`
  declares only `constructor Create(AValue: Integer)`: the call compiles and
  runs, returning a correctly-classed/-sized `TNoDefaultCtor` instance whose
  field reads back as `0` - i.e. `TObject.Create`'s body ran, not
  `TNoDefaultCtor.Create`'s. A direct, non-generic `TNoDefaultCtor.Create;`
  with no arguments, by contrast, fails to compile with `E2035 Not enough
  actual parameters` - confirming the generic path is genuinely more
  permissive than a direct call, not just resolving to the same thing). So
  `TFoo<TNoDefaultCtor>` meets the constraint. Same on dcc64 37.0,
  2026-10-30.
- *AST:* per-parameter `constraints: [ kind | typeRef ]`.

---

## 16.5 Type inference

### 16.5.1 Inference for generic methods & inline vars

| | |
|---|---|
| **Introduced** | generic-method inference Delphi 2009; inline-var inference 10.3 |
| **Deprecated** | - |
| **Status** | ✅ Current |

Type arguments to a **generic method** can be inferred from value arguments; an
**inline `var`** infers its type from the initializer (ch.03 §3.1.3).

**Example**

```pascal
var X := TMath.Max(3, 7);    // T inferred from the arguments, X from the result
                             // (TMath.Max<T>(const A, B: T): T of 16.2.1)
```

**Semantics & parsing notes**

- ⚠️ *No inference for generic **types*** - `TList.Create` cannot infer `T`; you
  must write `TList<Integer>.Create`. Only generic **methods** infer.
- ⚠️ *Type arguments WRITTEN at the call site are the answer; inference only
  supplies what was not written.* `Cast<TSomeEdit>(AObject)` says what `T` is,
  and it has to, because the common shape of an explicitly-instantiated method
  is one whose parameters mention `T` nowhere at all:

  ```pascal
  class function Cast<T: class>(AObject: TObject): T; static;   // nothing to infer from
  ```

  The call's type is the result with the written argument: `TSomeEdit`.
- ⚠️ *A call written `Name<...>` cannot mean a NON-generic routine of that
  name:* §16.1.2's arity rule, on the method side - but the arity filter works
  only WITHIN one overload set. When a derived class declares a plain
  `GetValue(const AName: string): TBaseJ; overload;` in front of an
  ancestor's `GetValue<T>(const APath: string): T`, the inherited generic
  joins the candidate set and the written arity picks it:
  `D.GetValue<TItem>('x').Site := 1` compiles (System.JSON's
  `TJSONObject.GetValue` is shaped exactly like that). WITHOUT `overload`
  on the derived declaration, ordinary hiding applies: the plain method is
  the only candidate, and `Name<...>(...)` reads as two comparisons -
  `E2035 Not enough actual parameters` and `E2018 Record, object or class
  type required` - whether the call is qualified (`D.GetValue<TItem>('x')`),
  through `Self`, or unqualified inside a method. dcc64 37.0, 2026-10-31.

  The same rule decides between OVERLOADS in one type. A plain and a generic
  method may share a name and a parameter list, differing only in the type
  parameters:

  ```pascal
  TNode = packed record
    function GetData(): Pointer; overload;
    function GetData<T>(): T; overload;
  end;
  ```

  `Node.GetData<TItem>` (with or without `()`) is the generic one and a
  `TItem`; bare `Node.GetData` is the plain one and a `Pointer`
  (`Node.GetData.Site` is E2671). Declaration order does not matter either
  way (dcc64 37.0, 2026-09-25, both orders). So written type arguments
  FILTER the candidates before value arguments are looked at: only generic
  methods with that many type parameters remain.
- ⚠️ *What inference can and cannot do* (dcc64 37.0, 2026-10-30):
  - `T` only in the result (`Make<T>: T`) - `I := TU.Make;` is `E2531
    Method 'Make' requires explicit type argument(s)`; the assignment target
    is not consulted.
  - Arguments of different types bound to one `T` do not unify to a common
    type: `Max(3, 7.5)` against `Max<T>(const A, B: T)` is `E2532 Couldn't
    infer generic type argument from different argument types for method
    'Max'`, although Integer converts to the real type; `Max(1, 'a')` the
    same. `Max(nil, nil)` infers `Pointer`.
  - The types must be IDENTICAL, an integer literal's its own narrow one:
    `Max(B, I)` of a Byte and an Integer, `Max(O1, O2)` of a TB and its
    descendant TD, `Max(S, 'a')` of a string and a one-character literal,
    `Max(D, 1)` of a Double and an integer literal are E2532 - and so are
    `Max(I, 1)` of an Integer variable and `1`, `Max(1, 300)`, `Max(1,
    3000000000)`, `Max(1, I64)` and `Max(1.5, D)` of a real literal and a
    Double; `Max(C, 'a')` of a Char and `'a'`, `Max(1.5, 2.5)` compile.
  - E2531 whenever some type parameter is in no parameter's type: also
    `Make()` with parentheses, `Dflt<T>(const A: Integer = 0): T` called
    `Dflt`, and `Two<T, U>(const A: T): U` called `Two(1)` (U only in the
    result). Written type arguments (`Max<Integer>(1, 2)`, `Make<Integer>`)
    infer nothing. dcc64 37.0, 2026-11-20.
  - Inference sees `T` directly or as an open array's element: `First([1,
    2])` against `First<T>(const A: array of T)` infers Integer. It does NOT
    look inside another generic's instantiation: `FirstD(A)` with `A:
    TArray<Integer>` against `FirstD<T>(const A: TArray<T>)` is `E2010
    Incompatible types: 'TArray<T>' and 'TArray<Integer>'`, and `FirstL(L)`
    with a `TList<Integer>` against `FirstL<T>(L: TList<T>)` likewise - the
    caller writes `FirstD<Integer>(A)`. An anonymous method argument is the
    same case and infers nothing: `Fn(function: Integer begin ... end)`
    against `Fn<T>(F: TFunc<T>)` is `E2010 Incompatible types: 'TFunc<T>'
    and 'Procedure'`. A `var` parameter and two independent parameters
    (`Two<T, U>(A: T; B: U)`) infer.
  - The written list is all or nothing: `Two<Integer>(1, 'a')` against
    `Two<T, U>` is `E2551 There is no type parameterized methods of 'Two'
    that can be used with these number of type parameters` - no partial
    list completed by inference.
  - An INFERRED argument that fails the constraint is reported as a type
    mismatch, not as the constraint: `Cls(I)` for `Cls<T: class>(A: T)`
    with an Integer `I` is `E2010 Incompatible types: 'T' and 'Integer'`,
    where the written `Cls<Integer>(I)` is E2511 (16.4.1). `Cls(nil)`
    compiles.
  - The four bullets above: dcc64 37.0, 2026-11-29.
- ⚠️ *A plain and a generic overload that both accept the arguments* (dcc64
  37.0, 2026-10-30): the generic one is instantiated with the argument's own
  type and then competes as an ordinary candidate (6.3.1). With `P(A:
  Integer)` and `P<T>(A: T)`, `P(1)` calls the plain one (both exact, the
  non-generic wins the tie) and `P('s')` the generic; `R('x')` calls `R(const
  A: string)` over `R<T>(const A: T)`. With `P(A: Int64)` instead, `P(B)` for
  `B: Byte` and `P(1)` call the GENERIC one - its exact match beats the plain
  one's widening. `P<Integer>(1)`, type arguments written, is always the
  generic (the filter above).
- Inference combines with inline-var inference for terse code.

---

## 16.6 Covariant results via generics

### 16.6.1 Generic methods returning a derived type

| | |
|---|---|
| **Introduced** | Delphi 2009 (pattern) |
| **Deprecated** | - |
| **Status** | ✅ Current |

Object Pascal lacks general return-type covariance, but a generic method with a
constrained `T` can return the caller's specific type.

**Example**

```pascal
type
  TZoo = class
    function Clone<T: TAnimal, constructor>(Src: T): T;   // a method: 16.2.1
  end;
```

**Semantics & parsing notes**

- This is a *pattern*, not a separate language feature - it falls out of generic
  methods + constraints. Object Pascal does not support return-type
  covariance directly; this pattern stands in for it.
