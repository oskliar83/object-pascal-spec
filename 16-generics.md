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
              | TypeName ;                                (* class / interface constraint or an
                                                             earlier parameter: a NAME (B.11),
                                                             not a type written in place *)
(* GenericArgs = "<" TypeRef { "," TypeRef } ">" is B.11's production; a type
   written in place stands only in a type position, 16.3.3 *)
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
  (`TMyList<T> = class(TList<T>)`). An `object` type is
  E2508 too (`TObjT<T> = object end;`); written `TO<T> = object` it is `E2029
  Identifier expected` at the name only because `TO` is the reserved word
  `to` (dcc64 37.0, 2026-12-01, g6 probe a16-object-generic). The row
  stands at the definition's first token - `TP` NEWLINE `<T>` NEWLINE `=`
  NEWLINE `^T;` reports the `^T` line, a subrange its low bound's line - and
  dcc's recovery then adds `E2029 Declaration expected but ';' found` after
  the definition for most kinds. A type declared in a routine takes no type
  parameters at all, of whatever kind: `E2594 Parameterized type can not be
  declared in procedure local scope` at the type's name (a method's
  implementation too). dcc64 37.0, 2026-12-02.
- ⚠️ *`<T, U>` is ONE parameter group carrying two names, not two groups* - the
  separator between groups is `;`, and `,` separates names **within** a group
  (`<T; U: class>` is two, `<T, U>` is one). After a `:` the `,` belongs
  to the CONSTRAINT list: `TG<T: class, U>` is one parameter `T` constrained by `class` and a type `U`, which is
  `E2003 Undeclared identifier: 'U'`; a second parameter after a constrained
  one needs `;` (`<T: class; U>`). dcc64 37.0, 2026-10-30.
- ⚠️ *Inside its own body the type is named WITH its parameters* - the
  (name, arity) identity of 16.1.2. In `TFoo<T>`, `Next: TFoo<T>` and
  `function Me: TFoo<T>` compile; a bare `TFoo` is the arity-0 reference
  of 16.3.1 like any other: `function Bare: TFoo;` in the body is `E2003
  Undeclared identifier: 'TFoo'`, and so is the implementation heading
  `function TFoo<T>.Bare: TFoo` (dcc64 37.0, 2026-12-16, in a program and
  in a unit), a variable `B: TG`, a result, `class of TH` nested in
  `TH<T>` or outside it (dcc64 37.0, 2026-11-29).
- ⚠️ *A generic RECORD has a size, and it is the body laid out with the
  parameters bound* - `SizeOf(TPair<Byte, Int64>)` is 16 by the ordinary rules
  of 9.1.2, with `TKey` and `TValue` replaced by the actuals. The parameters
  can appear anywhere a type can: a field, a static array's element, or the
  actual of a nested instantiation (`TOuter<T> = record V: TInner<T>; end`),
  and the substitution follows them there (16.3.4).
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
`TFoo<T>`, `TFoo<T1,T2>`): a generic type's identity is `(name, arity)`.

**Example**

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

**Semantics & parsing notes**

- ⚠️ *The rule:* a reference written with `n` type arguments - `n = 0` for
  a bare name - binds the nearest declaration of the name that HAS arity
  `n`. A declaration of another arity is passed over, in every scope the
  search crosses, so "the nearest declaration wins" and "the last `uses`
  entry wins" decide only among the declarations of the matching arity.
  dcc-verified. With none of that arity the reference is an E2003 whose
  text follows the position (16.3.1, rules 1 and 2). Where the rule
  shows:
  - *Across used units.* A generic declaration in the unit imported later
    does not end the search for a bare name - it goes on to a declaration
    of arity 0 - and the other way round; a unit importing both writes
    either.
  - *Across the sections of one unit.* With the generic in the interface
    and a plain class of the name in the implementation,

    ```pascal
    interface
    type
      TSomeProvider<T: TSomeControl> = class(TBaseProvider<T>) ... end;
    implementation
    type
      TSomeProvider = class(TSomeProvider<TSomeControl>);   // short name for
                                                            // the common case
    ```

    the plain class is the nearer declaration, yet its own heritage
    reference `TSomeProvider<TSomeControl>` names the generic.
  - *Down to the predefined names.* A unit may declare `Pointer<T> =
    record` beside the compiler's own `Pointer`: the bare name there is the
    predefined type, in no unit's scope at all - `Pointer(X) := nil` is its
    cast.
  - *Between two generic arities.* `TFoo<T>` and `TFoo<K,V>` are told apart
    by the COUNT alone, and a qualifier binds by it too: `TFoo<K,V>.PNode`
    is the nested type of the two-parameter declaration, also when
    `TFoo<T>` declares a `PNode` of its own.
  - *Inside an argument list.* The rule is about the reference, not the
    declaration: an identifier inside `<...>` is itself a bare reference -
    `TDict<Pointer, TList>` means the arity-0 `Pointer`.
- ⚠️ *A FORWARD declaration is completed by the declaration of the same
  name and arity.* A unit may declare, in this order:

  ```pascal
  TIterator = class(...) ... end;          // arity 0
  TIterator<T> = class;                    // arity 1, FORWARD
  TList<T> = class(...) ... end;           // needs the forward
  TIterator<T> = class(...) ... end;       // arity 1, the completion
  ```

  The completion is matched against **every** declaration the name already
  carries, not just the most recent or the first: it completes the arity-1
  forward, and the arity-0 class beside it is another type.
  The completion repeats the forward's parameter list, names and
  constraints, by the rule of 16.3.5 (`E2037` when it differs); between
  the two the forward is usable as `TFoo<TObject>` (dcc64 37.0,
  2026-11-29).
  Two COMPLETE declarations of one generic class or interface follow the
  same test: with lists that agree by that rule the second is `E2004
  Identifier redeclared: 'TA`1'` (the name with its arity), with lists
  that differ `E2037 Declaration of 'TC<T>' differs from previous
  declaration`, naming the FIRST declaration's list (`TC<T> = class end;
  TC<T: class> = class end;`; `H1<T: IFoo, IBar>` then `H1<T: IBar,
  IFoo>`). A generic record has no forward, and its second declaration is
  `E2004 Identifier redeclared: 'TB'` either way. dcc64 37.0, 2026-12-02
  and 2026-12-21.
- ⚠️ *A method IMPLEMENTATION is paired by arity as well, at every
  segment of its heading* (16.3.5). `TFoo` and `TFoo<T>` may both declare
  `Clear` in one unit; `procedure TFoo<T>.Clear;` completes the generic
  type's and `procedure TFoo.Clear;` the plain one's, in either order. The
  method name carries its own arity the same way: beside `procedure Gen(A:
  Integer); overload;` a class may declare `procedure Gen<T>(A: Integer);
  overload;` - one parameter list - and `procedure TFoo.Gen<T>(A:
  Integer);` completes the generic one (dcc64 37.0, 2026-10-11: both pairs
  compile and run, each body reached by its own call).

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

  These rows stand at the `<` (dcc64 37.0, 2026-12-02). Which headings
  report: a unit-level routine's every heading - an interface or `forward`
  one and its implementation, an `external` one -; a nested routine's (a
  method's implementation nests too); a constructor's and destructor's
  declaration, and a CLASS constructor's or destructor's implementation as
  well - an instance one's implementation (`constructor TC.Create<T>`)
  reports nothing more; an operator's declaration, its implementation
  being `E2393 Invalid operator declaration`. What the refused list's
  names then read as is dcc's recovery, by the heading's shape (dcc64
  37.0, 2026-12-16): `procedure PP<T>(A: T)` reports nothing more,
  `function QQ<T>(const A, B: T): Integer` and a result `: T` are `E2005
  'T' is not a type identifier`, `function Max<T>(const A, B: T): T; begin
  Result := A; end` is `E2003 Undeclared identifier: 'T'` - not a rule.
  - *A method implementation's qualifier* names the type with its
    declaration's arity and parameter names (16.3.5). A count no type of
    the name has (`procedure TFoo<T, U>.Clear` for `TFoo<T>`, `procedure
    TK<K>.Put(const A: K)` for `TK<K, V>`) reads as a unit-level routine
    with type parameters: E2530 at the qualifier's `<` (its names then
    read as above - `TK<K>.Put(const A: K)` adds E2003 `'K'`). dcc64 37.0,
    2026-12-16.
  - a property, which has no such syntax (`property P<T>: T` is E2147 and
    E2029). dcc reads `property P` as a redeclaration (E2147), passes the
    `<...>` and a `: T` after it and takes the next word for a directive:
    `property P<T>: Integer read FX;` is E2147 and `E1030 Invalid compiler
    directive: 'read'`, `property P<T>: Integer;` E2147 alone; the rest is
    its recovery (dcc64 37.0, 2026-12-18);
  - a `virtual`, `dynamic` or `message` method, or a method of an
    interface: `procedure V<T>; virtual;`, `dynamic`, and a `class
    procedure CV<T>; virtual;` are each `E2533 Virtual, dynamic and message
    methods cannot have type parameters`; `procedure M<T>;` in an interface
    is `E2535 Interface methods must not have parameterized methods`. So a
    generic method is always statically bound - no VMT slot, no interface
    slot - and a call to one never dispatches. dcc64 37.0, 2026-10-30.
- *The call* writes the type arguments (`TMath.Max<Integer>(a, b)`) or
  leaves them to inference (`TMath.Max(a, b)`); a call with no value
  argument needs no parentheses, type arguments and all. The rules of the
  call are 16.5.1.
- ⚠️ *The type parameters are a scope of their own*, between the method's
  declaring scope and the scope of its value parameters and body.
  - A value parameter may therefore reuse a type parameter's name -
    dcc-verified:

    ```pascal
    class function TConv<T, TT>.Cast(const T: T): TT;
    ```

    is legal (`T` the type parameter, `T` the parameter typed by it): the
    parameter's `T` shadows the type parameter's `T` for the rest of the
    signature and the body, as an inner block's local shadows an outer one
    (3.3.1); it is not a same-scope redeclaration.
  - A type parameter named like one of a generic type AROUND it hides that
    one, with `H2509 Identifier 'T' conflicts with type parameters of
    container type`. Judged are the type parameters of a generic method
    and of a generic type NESTED in a type (a class, record, interface,
    array, procedural or reference type), against the generic types around
    them at any depth, a class or a record; the names are compared without
    case and printed as the inner one is written (`G3<t>` in `TG<T, U>`:
    `'t'`), one row per enclosing type. Members are not judged: a nested
    type, a constant, a method or a parameter named `T` in `TG<T>` is
    silent, and a field, class var or property `T` is `E2004 Identifier
    redeclared`. The row stands at the inner parameter's own token, where
    its state is read (1.3.6). dcc64 37.0, 2026-11-27.
- *The implementation heading* repeats the method's type parameters by
  name and without their constraints; whose constraints a `T` of the body
  has is 16.3.5.
- *AST:* `MethodDecl { typeParams[], … }`.

---

## 16.3 Instantiation & the `<` ambiguity

### 16.3.1 Generic instantiation syntax

| | |
|---|---|
| **Introduced** | Delphi 2009 |
| **Deprecated** | - |
| **Status** | ✅ Current |

Supplying type arguments produces a concrete (closed) type - an instance of
the generic. This section is the syntax and the reading of `<`; which
instances are one type is 16.3.2, an argument written as a type in place
16.3.3, the members of an instance 16.3.4.

**Example**

```pascal
var L: TList<Integer>;
L := TList<Integer>.Create;
P := TPair<string, Integer>.Create('a', 1);
```

**Semantics & parsing notes**

- Each `,` of a type argument list is followed by a type: `TG<Integer, >`
  is `E2029 Type expected but '>' found` at the `>` (dcc64 37.0, 2026-12-02).
  An empty list is one `<>` token, and it is no list: after a type name it
  is `E2029 ';' expected but '<>' found`, a generic name or not -
  `F: TPlain<>;`, `E: TG                 <>;`. The name before it is read
  bare and looked up first, so when that lookup is an error the syntax
  error within 10 columns of it is not printed (1.3.6): `C: TG<>;` after
  `B: TG` (whose E2003 entered `TG` as an error symbol, 3.3.2) is `E2007
  Constant or type identifier expected` alone, and with no such `B`, `C:
  TG<>;` and `C: TNone<>;` are the E2003 of the name alone (dcc64 37.0,
  2026-12-18 and 2026-12-20).
- ⚠️ **What `<` after a name means.** It opens a list of type arguments or
  is the less-than operator. The position and what the name DENOTES decide
  - never the tokens that follow the list (dcc64 37.0, 2026-11-29):
  1. *In a type position* - the type of a variable, field, parameter or
     result, the right side of a type declaration, an ancestor list - a
     name followed by `<` always opens type arguments, and `Name<n
     arguments>` binds the declaration of arity `n` (16.1.2). With none
     of that arity it is `E2003 Undeclared identifier: 'Name<,>'` - the
     name, `<`, a comma per argument past the first, `>` - at the list's
     `>`, whatever `Name` is: `'TBox<,>'` for `TBox<Integer, Integer>`
     beside `TBox<T>`, `'TBox<,,>'` for three, `'TPair<>'` for
     `TPair<Integer>` beside `TPair<A, B>`, `'TPlain<>'` for a plain
     class, `'Integer<>'` - in a variable's and a parameter's type, an
     ancestor and a type declaration alike, each use its own row: no
     error symbol is entered for it (3.3.2). dcc64 37.0, 2026-12-11 and
     2026-12-20.
  2. *In an expression* the name before the `<` - bare, or the member
     after a dot - is found as any name is, with no arity (3.3.2: the
     innermost declaration of the name decides), and its kind decides the
     reading:
     - *a type* - type arguments, when the list is one of type names
       (rule 3) and a generic declaration of the name with exactly that
       many parameters is in reach; the count then selects the
       declaration (16.1.2), so `TFoo<Integer>.Create` compiles with a
       plain `TFoo` nearer than `TFoo<T>`. Otherwise there is no list,
       and the head is the bare name of arity 0: an operand when one is
       declared - `TPlain<Integer>.Mk`, and `TBoth<Integer, Integer>.Mk`
       beside `TBoth` and `TBoth<T>`, are `E2029 '(' expected but '>'
       found` (`but ',' found`) - and E2003 with the BARE name when none
       is: `TBox<Integer, Integer>.Mk` beside `TBox<T>` alone is `E2003
       Undeclared identifier: 'TBox'`, `TTwo<Integer>.Mk` beside `TTwo<A,
       B>` `'TTwo'` - never the `'TBox<,>'` of a type position. An inline
       variable's type is read as an expression (16.3.3), so `var W:
       TBox<Integer, Integer>;` in a statement is the E2003 of `'TBox'`
       too (dcc64 37.0, 2026-12-20 and 2026-12-21);
     - *a routine* - type arguments, when its overload set holds a generic
       routine: a bare generic method, `H.Gen<Integer, string>(D)`, and
       `H.Ovl<Integer, string>(D)` beside a plain `Ovl(X: Integer)`. A
       routine with no generic overload is called without parentheses
       and its result compared (`PlainF`, `H.NonGen`); which methods are
       in the set when a descendant redeclares the name is 16.5.1;
     - *a value* - a variable, a field (`Fld`, `H.Fld`, `R.F`), a
       parameter, a constant, a property - the operator. A local that
       hides a generic type or a generic method of the same name is a
       value.
  3. *The list is a list of type names closed by the matching `>`.* When
     what follows the `<` is not one - a value among the items, a type
     written in place (16.3.3) - there are no type arguments and the head
     is read bare: `TFoo < I, I > (D)` for a generic `TFoo<T>` and two
     variables is `E2003 Undeclared identifier: 'TFoo'`, the same over a
     generic method `E2531 Method 'Gen' requires explicit type
     argument(s)`.
  4. *What follows the list changes nothing:* after a generic routine the
     list is type arguments whatever comes next - `N.GetData<PRec>^.X`,
     `V.AsType<Integer> + 1`, `V.AsType<Integer> - 1`,
     `W.AsType<TBytes>[0]` all compile as generic calls, and
     `TList<Integer>.Create` is an instantiation because `TList` names a
     generic type, not because `>` is followed by `.`;
     after a value, `F(A < B, C >= D)`, `F(A < B, C > (D))` and `F(0 < A,
     B >= 1)` are two comparisons each, and `VA < VB > -VC` over Variants
     is a comparison chain.

  The shape that the two readings share token for token is an argument
  `H < I1, ..., In > (E)`. In `F(H < I1, ..., In > (E))` it is ONE
  argument - a cast when `H` is a generic type, a call when it is a
  generic routine - and `n` arguments - `H < I1`, the middle items as
  values, `In > (E)` - when `H` is a value or a routine with no generic
  overload. Three items give three arguments, `Foo3(A < B, E, C >
  (D))` for `Foo3(Boolean; Integer; Boolean)`. The overload chosen for `F`
  follows the reading: `Foo(Gen<Integer, string>(D))` takes
  `Foo(Integer)`, `Foo(Fld < B, C > (D))` takes `Foo(Boolean; Boolean)`.
- *Parsing note.* Rule 1 is applied from the tokens: a type position is
  known from the syntax, and so are the two places where `<` opens type
  PARAMETERS - a declaration's own name (`TList<T> = class`, `procedure
  M<T>`) and an implementation heading (16.3.5). In an expression the
  reading is known only when the head is bound; a tree built before that
  keeps the one shape that is well formed both ways undecided:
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
    right after a comparison's `>` is never written, so `>^.` (no space)
    is `>` then `^`.
- ⚠️ *A `>=` where the closing `>` is expected is that `>` and an `=`*
  (B.2) - after a type-parameter list as after type arguments: `TFoo<T,
  U>= class`, `TFoo < T, U >= class (TObject)` and `AList.Sort<T>= ...`
  compile.
- ⚠️ *No instantiation after `class of`.* `TMeta = class of TG<Integer>;`
  is `E2029 ';' expected but '<' found`, and so is `type TM = class of
  TH<T>;` nested in `TH<T>` itself (a bare `class of TH` there is `E2003
  Undeclared identifier: 'TH'`, 16.1.1); through an alias, `TGI =
  TG<Integer>; TMeta2 = class of TGI;` is `E2021 Class type required`.
  What compiles is a non-generic class derived from the instance: `TGI =
  class(TG<Integer>) end; TMeta3 = class of TGI;`. dcc64 37.0, 2026-10-31.
- ⚠️ *Arguments on every dotted segment:* type arguments may stand on
  **intermediate** segments of a qualified name, not just the last - nested
  types of generic types (`TDictionary<string, Integer>.TPairEnumerator`)
  and generic-method calls on them (B.11, `TypeSegment`).
- *AST:* `GenericInstantiation { genericName, typeArgs[] }`.

### 16.3.2 Instance identity and compatibility

| | |
|---|---|
| **Introduced** | Delphi 2009 |
| **Deprecated** | - |
| **Status** | ✅ Current |

An instance is identified by its generic and its type arguments: the same
pair written anywhere is ONE type, and two different argument lists make two
unrelated types.

**Example**

```pascal
var
  A, B: TList<Integer>;     // one type, wherever each is declared
  LA: TList<TAnimal>;
  LD: TList<TDog>;          // TDog = class(TAnimal)
begin
  A := B;                   // the same type
  LA := LD;                 // E2010 - no variance
end;
```

**Semantics & parsing notes**

- ⚠️ *The identity is `(generic, type arguments)`, not the place the
  instance is written* - where the language otherwise compares types by
  their declaration (contrast the array case, 8.1: two separately declared
  array types of one shape stay incompatible). Two `TList<Integer>`
  written in different units are the same type: a `TList<Integer>` one
  unit's function returns assigns to a `TList<Integer>` variable of the
  caller's unit with no cast, and `TClass(TList<Integer>) =
  TClass(TList<Integer>)` evaluated at the two sites is `True` (dcc32
  37.0). An alias of an instance is that instance: `TI = TG<Integer>`
  assigns both ways with `TG<Integer>`.
- *The arguments are compared as TYPES, one by one, weak aliases followed
  (2.5.1) and nested instances compared the same way:*
  with `PInfo = PiT.PInfo` in unit PiA, `TBox<string, PiA.PInfo>` and
  `TBox<string, PiT.PInfo>` are one type - `TypeInfo` of the two is equal,
  the records assign both ways and to an alias `TBoxA = TBox<string,
  PInfo>`, and a literal `function(const X: TBox<string, PiT.PInfo>):
  Boolean` passed where `Pick(const P: TPred<TBox<string, PInfo>>)` and
  `Pick(const P: TPred<Integer>)` are overloads calls the TBox one. A
  distinct type is another argument: with `PDist = type PiT.PInfo`,
  `TBox<string, PDist> := TBox<string, PiT.PInfo>` is `E2010`, and `TG<TD>`
  for `TD = type Integer` does not assign to `TG<Integer>`; `TG<TG<Integer>>`
  against `TG<TG<Byte>>` is E2010. dcc64 37.0, 2026-10-13.
- ⚠️ *Instances over different arguments are different types wherever a
  type is compared*, not only at an assignment (dcc64 37.0, 2026-11-29):
  - a `var` argument `PV(B)` for `var V: TG<Integer>`, B a `TG<Byte>`, is
    `E2033 Types of actual and formal var parameters must be identical:
    TG<Integer> and TG<Byte>`, a value argument E2010;
  - a class instance meets an instance of the generic in its ANCESTRY by
    the arguments as closed there - `TD<T> = class(TC<T>)`, then `C1:
    TC<Integer> := D2` for `D2: TD<string>` is `E2010 'TC<Integer>' and
    'TD<string>'`, while `TC2 = class(TC<Integer>)` goes to a
    `TC<Integer>` and not to a `TC<string>`;
  - there is no variance: instances over RELATED arguments are unrelated
    too - `LA := LD` for `LA: TList<TAnimal>` and `LD: TList<TDog>`, TDog
    a descendant of TAnimal, is `E2010 Incompatible types:
    'TList<TAnimal>' and 'TList<TDog>'`.
- *An argument written as a type in place* is a type per writing - but
  for a subrange, a set and a file type -, so the instances over two
  writings differ (16.3.3).
- *A generic interface's GUID is not part of the identity:* all its
  instances share the one written (14.1.1).
- ⚠️ *Each instance is a type with its own class-level storage and code:*
  its own `class var`s, its own run of the class constructor (15.1.5), and
  its own compiled copy of every method - of one that never mentions `T`
  too (dcc32 37.0: a program using a generic class over two arguments has
  more code than the same program using it over one). Code size follows
  the number of distinct instances used.
- ⚠️ *An instance is made where it is first written.* Written first in a
  bound of a type declaration - an array's index, a subrange's end -
  inside a constant expression (`SizeOf(TG<Integer>)`,
  `IsManagedType(TG<string>)`), it is not complete yet: `type TChk =
  array[1..SizeOf(TGenDyn<Integer>)] of Byte;` is `E2086 Type
  'TGenDyn<T>' is not yet completely defined` (3.3.2), the generic named
  with its parameters, at the name. Written before - an alias `TDI =
  TGenDyn<Integer>`, an element type `array[0..1] of TGR<Word>`, even
  such a bound that failed - the instance is complete and the bound
  compiles; so does a bound in a `const` or `var` section. dcc64 37.0,
  2026-12-18.
- ⚠️ *How a message names a generic.* Five forms, by what the message is
  about; in all of them parameters and arguments are joined by a comma
  with NO space. How an argument type is itself named - an alias by the
  type it denotes, a type written in place by `:N` or by its shape - is
  2.6.4. dcc64 37.0, 2026-12-20 and 2026-12-21.

  | Form | Text | Messages |
  |---|---|---|
  | the declaration | the name with its parameter names: `'TL<T>'`, `'TK<K,V>'`, `'Same<T>'`. A constrained group carries its constraints and a `;` closes it (`'TFoo<T:class>'`, `'F5<T;U:class>'`, `'G9<A,B:class;C>'`, `'M<T:record>'`; `<A; B>` with no constraint is `'G7<A,B>'`), a constraint type outside System with its unit (`'W3<T:System.Classes.TComponent>'`, `'W3<T:IInterface>'`) | E2037 (16.3.5), E2086 (above), E2252 (16.4.1); E2065, which names a method by its type - `'TC.M<T:record>'` - and puts the unit first when the type is generic (`'p33.TC<A,B>.K'`); the routine of H2164 / H2077 and the member of H2219, whose forms are 3.3.3's and 11.2.2's |
  | the arity | the name, a backquote and the number of parameters: ``'TA`1'`` | E2004 of a class or interface declared twice (16.1.2; a generic record's is the bare `'TB'`); W1000 - W1003 of a marked generic type (2.5.3); W1046, W1055 (C.2.47, C.2.56) |
  | an arity nothing has | `'TBox<,>'`: a comma per argument past the first | E2003 in a type position (16.3.1) |
  | an instance | the name with its arguments, each named as 2.6.4 names a type and bare of its unit: `'TG<Integer>'` (for an alias `TMyInt` too), `'TPair<Integer,TRec>'`, `'TPair<Integer,TPair<Byte,Byte>>'`, `'TG<:1>'`, `'TG<array[0..1] of Byte>'` | E2010 and E2033 (above); two instances whose texts read alike are E2008 (16.3.3) |
  | an instantiated method | the owner's path and the method with its WRITTEN type arguments, each by its real name with its unit: `'TF.Two<System.Integer>'` - for an alias `TMyInt = Integer` too -, `'TF.TIn.Two<System.Integer>'` for a nested class's method, `'TF.Cn<P.TRec>'`, `'TF.Two<System.Classes.TComponent>'`, `'TF.Cn<System.string>'`, `'TF.Cn<System.TArray<System.Integer>>'`, `NativeInt` on Win64 `'System.Int64'`, two arguments `'TF.TIn.Two<System.Integer,System.TObject>'`. A generic owner is written as its instance, the same way, behind its unit in braces: `'{p08}TG<System.Integer>.CM<p08.TRec>'` | E2250 of a call that writes type arguments (16.5.1); one that infers them names the bare routine, `'Inf'` |

### 16.3.3 Type arguments written in place

| | |
|---|---|
| **Introduced** | not later than Delphi 12 (dcc 36.0 takes the same shapes: `TG<array[1..2] of Char>`, `TG<(eA, eB)>`) |
| **Deprecated** | - |
| **Status** | ✅ Current |

A type argument may be a type WRITTEN there instead of a type's name - in a
type position only. The production is B.11's `GenericArgs`.

**Example**

```pascal
type
  TG<T> = record F: T; end;
var
  A: TG<array[1..2] of Char>;
  B: TG<set of Byte>;
```

**Semantics & parsing notes** (dcc64 37.0, 2026-11-27)

- *Where:* in a type declaration's right side, a variable's, a field's, a
  typed constant's, a parameter's and a result's type, and an ancestor
  (`class(TList<array[0..1] of Integer>)`), an argument may be any type a
  variable may have, written there: `TG<array[1..2] of Char>`, `TG<array
  of Integer>`, `TG<packed array[0..3] of Byte>`, `TG<(eA, eB)>`, `TG<set
  of Byte>`, `TG<set of (sA, sB)>`, `TG<^Integer>`, `TG<string[10]>`,
  `TG<procedure>`, `TG<procedure(A: Integer)>`, `TG<function: Integer>`,
  `TG<procedure of object>`, `TG<record X: Integer; end>`, `TG<file of
  Integer>`, `TG<file>`, nested: `TG<TG<array[0..1] of Byte>>`.
- *What cannot be written there:* a class, interface or object type and
  `class of` are `E2058 Class, interface and object types only allowed in
  type section`, as in a variable's type; `reference to` is `E2003
  Undeclared identifier: 'reference'` (17.1.1); `type Integer` is E2029.
- ⚠️ *A type whose text ends in an expression cannot be the LAST argument
  of a list* - a subrange, or a `set of`, `array ... of`, `file of` one:
  the upper bound is an expression, which reads the closing `>` as a
  comparison. `TG<1..5>;`, `TG<'a'..'z'>`, `TG<0..(3)>`, `TG<1..5 >`,
  `TG<set of 0..7>`, `TG<array[0..1] of 0..7>`, `TG<array of 1..5>`,
  `TG<file of 1..5>`, `TP<Integer, 1..5>`, `TP<Byte, eA..eB>` and
  `TP<1..5, 2..6>` are all `E2029 Expression expected but ';' found`.
  Before a `,` the same types are arguments: `TP<1..5, Integer>`,
  `TP<'a'..'z', Byte>`, `TP<eA..eB, Byte>`, `TP<-5..5, Byte>`,
  `TP<1..K5, Byte>`, `TP<1..SizeOf(Integer), Byte>`, `TP<set of 1..5,
  Integer>`, `TP<array[0..1] of 1..5, Byte>`, `TP<file of 1..5, Byte>`
  compile, and so does the subrange inside a closed text -
  `TG<TP<1..5, Byte>>`, `TG<record X: 1..5; end>`. `TG<(1..5)>` is E2029
  in any place (`Identifier expected but number found`: the `(` opens an
  enumeration). dcc64 37.0, 2026-12-20 and 2026-12-21.
- *Not in an EXPRESSION, nor in an inline variable's type* - both are
  read as expressions, where a list that is not type names is no
  type-argument list (16.3.1, rule 3): `SizeOf(TG<array[1..2] of Char>)`,
  `Default(TG<set of Byte>)`, `TC<^Integer>.Create`, `var V: TG<set of
  Byte>` in a statement are `E2003 Undeclared identifier: 'TG'` (with an
  E2029 or E2008 after it); a generic method's argument, `C.M<array[0..1]
  of Byte>(Z)`, is `E2531 Method 'M' requires explicit type argument(s)`.
  A var section's `var V: TG<array[0..1] of Byte>` in the same routine
  compiles.
- ⚠️ *Each writing is a type OF ITS OWN*, as a type written in a
  variable's slot is (2.6.1): an array, a dynamic array, a record, an
  enumeration, a pointer, a procedural type, `of object` included, and a
  `string[N]` (`string[5]` twice too). `A: TG<array[1..2] of Char>; B:
  TG<array[1..2] of Char>` then `A := B` is an error, and so is the
  assignment through an alias `TA = TG<array[1..2] of Char>` to a third
  writing, and a property against its field written alike (`FA:
  TG<array[0..1] of Byte>; property PA: TG<array[0..1] of Byte> read
  FA`). One alias, `TX = TG<array[0..1] of Byte>; X, Y: TX`, is one type:
  `X := Y` compiles, and so do the names of one declaration, `X, Y:
  TG<array[0..1] of Byte>`.
  - *A subrange, a set and a file type are the exception:* two writings
    of the SAME one make one instance - `A: TG<set of Byte>; B: TG<set of
    Byte>` then `A := B` compiles, and so do two `TG<file of Byte>`, two
    `TG<file>`, two `TP<1..5, Byte>` (`TP<1..2+3, Byte>` too: the bounds
    count, not their text), two `TP<eA..eB, Byte>`, two `TP<'a'..'z',
    Byte>`. The same type under a NAME is another argument, and so is
    another writing of the same values: with `TByteSet = set of Byte`,
    `TG<set of Byte>` against `TG<TByteSet>` is `E2010 Incompatible
    types: 'TG<:1>' and 'TG<TByteSet>'`; `TG<file of Byte>` against
    `TG<TFB>`, `TP<1..5, Byte>` against `TP<TSub, Byte>` for `TSub =
    1..5` (`'TP<:2,Byte>' and 'TP<TSub,Byte>'`), against `TP<1..6, Byte>`,
    `TP<Byte, Byte>` and `TP<Integer, Byte>`, and `TP<set of Byte, Byte>`
    against `TP<set of 0..255, Byte>` are E2010 too. This holds for a
    type ARGUMENT alone: anywhere else each writing of a subrange, a set
    or a file type is a type of its own as well (2.6.1). dcc64 37.0,
    2026-12-20 and 2026-12-21.
  - *Which code:* the instances are named as 16.3.2's table says, and
    two whose printed names read alike are `E2008 Incompatible types`,
    two whose names differ E2010 naming both (2.6.4). An array argument
    is printed by its shape, so two writings of one shape are E2008 -
    `TG<array[1..2] of Char>` twice, against `TG<array[1..2] of
    WideChar>` (an alias is printed as what it denotes), two `TG<array of
    Integer>`, `TG<array[0..1, 0..1] of Byte>` against `TG<array[0..1] of
    array[0..1] of Byte>` - while `TG<array[0..1] of Byte>` against
    `TG<array[0..2] of Byte>` is `E2010 'TG<array[0..1] of Byte>' and
    'TG<array[0..2] of Byte>'` and `TG<array of Integer>` against
    `TG<TArray<Integer>>` `E2010 'TG<array of Integer>' and
    'TG<TArray<Integer>>'`. Every other anonymous argument is printed
    `:N` by its writing, so it is E2010: `TG<(eA, eB)>` and `TG<(eC,
    eD)>` give `'TG<:2>' and 'TG<:3>'`, two `TG<^Integer>` `'TG<:01>' and
    'TG<:11>'`, two `TG<string[5]>` `'TG<:61>' and 'TG<:12>'`, a record
    argument against TG<Integer> `'TG<:1>' and 'TG<Integer>'`,
    `TG<procedure>` against `TG<TProc>` `'TG<:81>' and 'TG<TProc>'`. (The
    `:N` numbering is dcc's own and not a rule to reproduce.)
- *An enumeration written there declares its values in the enclosing
  scope*, as one in a variable's slot does: `A: TG<(eA, eB)>` then `A.F :=
  eB` compiles; a second `TG<(eA, eB)>` is `E2004 Identifier redeclared:
  'eA'`; the values are of the argument's type - `E: (eA2); E := eA` is
  E2010.
- *The instance's members are typed by the argument* (16.3.4): `A.F[3]`
  over `TG<array[1..2] of Char>` is `E1012 Constant expression violates
  subrange bounds`, `A.F.Y` over `TG<record X: Integer; end>` is `E2003
  Undeclared identifier: 'Y'`, `A.F.Nope` over an array argument `E2018
  Record, object or class type required`.

### 16.3.4 Members seen through an instance

| | |
|---|---|
| **Introduced** | Delphi 2009 |
| **Deprecated** | - |
| **Status** | ✅ Current |

A member reached through an instance has its declared type with the
generic's parameters replaced by the instance's arguments.

**Example**

```pascal
type
  TThingList = class(TObjectList<TThing>);   // Items[I]: T is declared in
var                                          // TList<T>, two classes up
  L: TThingList;
begin
  L.Items[0].ThingMember;                    // Items[I] is a TThing
end;
```

**Semantics & parsing notes**

- ⚠️ *The rule:* the substitution is the one of the step the member was
  FOUND at, and it composes along the whole path to it - through an
  ancestor that is an instance, through an alias of an instance, and
  through a nested type of the generic. In the example `Items[I]` is a
  `TThing` at any use inside or outside TThingList. Where it shows:
  - *Along the ancestry* the substitution COMPOSES - a descendant's
    arguments apply to its ancestor's heritage reference too - and it is
    the one of the class the member was found in, not of the type the
    lookup STARTED from, which often has no arguments at all.
  - *An ALIAS of an instance* is such a starting type too, and the
    member's type need not BE a parameter: with `TApiList<T: TObj> = class
    Data: TArray<T>; end` and `TCusts = TApiList<TCust>`, `for var L in
    A.Data` over `A: TCusts` walks `TCust` and `L.Created` is TCust's
    field, exactly as over `A: TApiList<TCust>` (dcc64 37.0, 2026-11-02).
  - *A NESTED type of the generic* has no arguments of its own, but its
    definition is written in the enclosing generic's parameters: with a
    generic declaring `TItems = array of T` and `property List: TItems`,
    indexing `L.List` gives the instance's argument, and `with L.List[I]
    do` opens its members. The same when the nested type is an
    ARGUMENT of another instantiation: `TLoader<F>` declaring `TElement =
    record Val: F; end` and `FKeys: TArray<TElement>`, then in a method of
    `TRecLoader = class(TLoader<TRec>)` a bare `FKeys[0].Val.Fld` is TRec's
    field (`.Nope` is E2003 'Nope', a member of TRec), and so is
    `FCache[0].Value[0].Fld` through `TCache = TPair<string, TArray<F>>`;
    under `TObjCache<K; V: class> = class(TLoader<V>)`, `FKeys[0].Val.Free`
    is V's constraint's (dcc64 37.0, 2026-10-29).
  - *A nested type WRITTEN through the instance or an alias of it:* with
    `TGen<T: TObj>` declaring `TItems = array of T`, `PItems = ^TItems`, an
    enumerable class `TValues` and `Items: TItems`, and `TGenA =
    TGen<TRec>` - `IT: TGen<TRec>.TItems`, `IT2: TItemsA` with `TItemsA =
    TGenA.TItems`, `V: TValuesA` with `TValuesA = TGen<TRec>.TValues`, `P:
    TPItemsA` with `TPItemsA = TGen<TRec>.PItems` - `IT[0].Fld`, `for var E
    in IT2`, `for var E in V`, `P^[0].Fld` are TRec's, in the generic's own
    unit as in another; so are `A.Items[0].Fld` and `for var E in A.Items`
    over `A: TGenA`. dcc64 37.0, 2026-11-02.
  - *A nested alias inside the generic* is resolved and then closed over
    the instance it was reached through: with `TBox<T> = class type TItems
    = array of T; TGetA = TFunc<T>; TL = TList<T>; ... end`, a
    `TBox<TRec>`'s `Items` walks `TRec`, `GetA()` is a `TRec`, `for R in
    BX.L` walks `TRec` (dcc32 / dcc64 37.0, 2026-10-12).
- A generic record's fields are laid out the same way (16.1.1); a member
  typed by an argument written in place is 16.3.3.

### 16.3.5 Implementation headings of generic types and methods

| | |
|---|---|
| **Introduced** | Delphi 2009 |
| **Deprecated** | - |
| **Status** | ✅ Current |

The implementation of a method of a generic type, or of a generic method,
repeats the type parameters in its qualified name. The production is ch.06's
`ImplName`.

**Example**

```pascal
function TDelegatedComparer<T>.Compare(const Left, Right: T): Integer;
procedure TDict<K,V>.TEnum.MoveNext;
function TFinder.Pick<T>(const AName: string): T;
```

**Semantics & parsing notes**

- ⚠️ *`<T>` in a heading DECLARES, it does not instantiate:* it brings the
  parameter into the body's scope under the name written there.
- ⚠️ *Each segment of the name may carry its own list* (`TList<T>.Sort`,
  `TFinder.Pick<T>`), and a list belongs to the segment right before it:
  a `T` of the body is the parameter of that segment's declaration and has
  the members that declaration's constraint gives it. The heading itself
  writes no constraint (rule 3 below):

  ```pascal
  // interface
  function Find<T: TNamedItem>(const AName: string): T;
  // implementation - no constraints, and dcc refuses them here
  function TCatalog.Find<T>(const AName: string): T;
  ```

  The body may call `Result.HasName`, which only the constraint on the
  METHOD's declaration answers for. The rule reaches past the innermost
  type: in `function TDict<K, V>.TEnum.MoveNext(A: V): Boolean` (TEnum
  nested in `TDict<K; V: TItem>`) the list follows `TDict`, so `A.Site`
  and a local `Loc: V` see TItem's members although the method belongs to
  TEnum.
- *Among OVERLOADED generic methods* the body's parameter is the one of
  the overload its heading implements, matched by the parameter list like
  any overload (6.3.2): with `Get<T: TItem>(A: Integer): T; overload;` and
  `Get<T: TOther>(const S: string): T; overload;`, the body of
  `TFinder.Get<T>(const S: string)` accepts `Result.OtherM` and rejects
  `Result.ItemM` (`E2003`). dcc32 / dcc64 37.0, 2026-10-13.
- ⚠️ **A repeated type-parameter list** - the one rule for every list
  that repeats a declaration's: each segment's list of an implementation
  heading, and the list of a forward type declaration's completion
  (16.1.2). dcc64 37.0, 2026-12-20 and 2026-12-21, where no other marker
  stands.
  1. *The list is matched with the declaration of that name and COUNT*
     (16.1.2). A type segment whose count no type of the name has is no
     qualifier at all - the heading reads as a unit-level routine with
     type parameters, E2530 (16.2.1); a method segment of a count the
     method does not have is E2037 (`procedure TC<A, B>.L<X, Y>` for
     `L<T>`, `N<T>` for `N<T, U>`, `O<T>` for a plain `O`: `'L<T>'`,
     `'N<T,U>'`, `'O'`).
  2. *The names repeat the declaration's, position by position, letter
     case aside;* `,` and `;` are interchangeable between them (`<T, U>`
     repeated as `<T; U>`, `procedure TC<A; B>.G<T; U>` for `TC<A,
     B>.G<T, U>`, `TC<a, b>.H<t, u>`). Another name, or the same names in
     another order, is `E2037 Declaration of 'X<..>' differs from
     previous declaration`, where X is the declaration of THAT segment,
     named with its own list (16.3.2): `procedure TBox<U>.Put(const A:
     U)` for `TBox<T>` is E2037 `'TBox<T>'`, `function TL<X>.Get: X` for
     `TL<T>` `'TL<T>'`, `TC<B, A>.K` and `TC<A, Integer>.K` for `TC<A, B>`
     `'TC<A,B>'`, `TTools.Same<U>` for a declared `Same<T>` `'Same<T>'`
     (dcc32 37.0, 2026-12-11), `TFoo<T> = class;` completed by `TFoo<U> =
     class`. After it dcc's recovery leaves the routine unentered: E2003
     for `U`, `X` and `Result` in it and `E2065` for the method left
     unimplemented (dcc64 37.0, 2026-12-16). Every method of a type
     repeats the type's list, so one heading spelling `TBox<U>` breaks
     while the others still compile: a type parameter is ONE name across
     the declaration and every heading that repeats its list, as a value
     parameter is across a routine's two headers (6.1.2).
  3. *An implementation heading writes the names and nothing else* - its
     production is ch.06's `HeadingTypeParams`. A constraint there is
     `E2029 ',', ';' or '>' expected but ':' found` - `procedure TL<T:
     class>.Sort;` (dcc64 37.0, 2026-10-30), a generic method's own
     parameters (`procedure TL.M<U: class>;`), a constraint on a later
     parameter of the type's list (`procedure TL<T; K: record>.Sort;`) -
     one error per heading, at its first `:` (dcc64 37.0, 2026-11-20). A
     type in place of a name is a name that differs (rule 2), and one
     that is no identifier `E2029 Identifier expected but 'ARRAY' found`
     before the E2037 (`TC<A, array of Byte>.K`). The body's parameter
     has the constraints of its declaration (above).
  4. *A forward's completion repeats the constraints of every parameter*
     (dcc64 37.0, 2026-11-29): `TFoo<T: class> = class;` completed by
     `TFoo<T> = class ... end` is `E2037 Declaration of 'TFoo<T:class>'
     differs from previous declaration`, and so is `TFoo<T> = class;`
     completed by `TFoo<T: class> = class`. What is compared is each
     parameter's constraints, not the text of the list: the words
     `class`, `record` and `constructor` in any place among them
     (`<T: class, constructor>` completed by `<T: constructor, class>`,
     `<T: class, constructor, IFoo>` by `<T: IFoo, constructor, class>`,
     `<T: TBase, constructor>` by `<T: constructor, TBase>`), a type
     through an alias (`<T: TBase>` by `<T: TBA>` for `TBA = TBase`), and
     the grouping free where each parameter keeps its own (`<T: class; U:
     class>` by `<T, U: class>`; `<T; U: class>` by `<T, U: class>` is
     E2037 `'F5<T;U:class>'`). The TYPE constraints of one parameter
     compare in their order: `<T: IFoo, IBar>` completed by `<T: IBar,
     IFoo>`, and `<T: TBase, IFoo>` by `<T: IFoo, TBase>`, are E2037.
  5. *A heading with no parameter list at all* is the bare heading of
     6.1.2 and needs no type-parameter list either: `procedure TD.W2;`
     completes `procedure W2<T>;`, and `procedure TC<A, B>.M2;` a
     `M2<T>` of `TC<A, B>`, with the declaration's `T` in the body's
     scope (`var V: T` compiles). With a parameter list the method's own
     list is required: `procedure TD.W4(X: Integer)` for `W4<T>(X:
     Integer)` is E2037 `'W4<T>'`.

---

## 16.4 Constraints

### 16.4.1 Type-parameter constraints

| | |
|---|---|
| **Introduced** | Delphi 2009 |
| **Deprecated** | - |
| **Status** | ✅ Current |

Constraints restrict the types a parameter accepts and unlock operations on
it. The production is the chapter umbrella's `Constraint`.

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

*The constraints*

- *Four words:* `class` (a reference type), `record` (a value type),
  `constructor` (`T.Create` may be written) and `unmanaged` (a type with no
  automatic initialization, finalization or copy - the complement of
  20.3.1's managed set; Delphi 13 - dcc 36.0 has none: `E2003 Undeclared
  identifier: 'unmanaged'`). *Two kinds of type:* a class type (T must
  descend from it) and an interface type (T must implement it). A type
  constraint is a type's NAME, qualified or not (`<T: q.TBase>`); a type
  written in place is a syntax error - `<T: array of Integer>`, `<T:
  ^Integer>`, `<T: set of Byte>`, `<T: procedure>` are `E2029 Identifier
  expected but 'ARRAY' found`, naming the token found - and a name of
  neither kind is E2510 (below). dcc64 37.0, 2026-12-21.
- *A type constraint may be an EARLIER parameter of the list:* `<T: TBase;
  U: T>`, `<T; U: T>`. A later one is not in scope yet - `<T: U; U:
  TBase>` is `E2003 Undeclared identifier: 'U'` -, and the parameter
  itself or one of its own group is `E2510 Type 'T' is not a valid
  constraint` (`<T: T>`, `<T, U: T>`). U's argument must then meet T's
  ARGUMENT as a constraint: the identical type always does
  (`T1<Integer, Integer>`, `T1<string, string>` for `T1<T; U: T>`), a
  class for its ancestor (`<TBase, TDer>`) and an interface for its
  ancestor (`<IA, IB>`); anything else is `E2515 Type parameter 'U' is
  not compatible with type 'Integer'`, naming T's argument (`T1<Integer,
  Byte>`, `<TDer, TBase>`: `'TDer'`), or for an interface E2514
  (`<IB, IA>`: `'IB'`; `<IA, TImp>` for a class listing only IB: `'IA'`,
  as below). dcc64 37.0, 2026-12-20 and 2026-12-21.
- ⚠️ `class`, `record` and `constructor` in a constraint list are
  constraint words, not the start of a type declaration. `unmanaged` is
  the fourth word and the one that is NOT reserved: it is an identifier
  everywhere else (`var unmanaged: Integer` compiles), but in a constraint
  it is the constraint even with a TYPE of that name in scope - with
  `unmanaged = class end`, `TK<T: unmanaged>` is still the constraint
  (`TK<string>` is E2668, `TK<unmanaged>`, the class, compiles). The bare
  identifier before `,` `;` `>` is the word; a dotted `unmanaged.TFoo` is
  a type name. dcc64 37.0, 2026-11-27.
- ⚠️ *A constraint named through an alias is the aliased type* (dcc64 37.0,
  2026-10-10): with `TBaseAlias = TBase`, `TG<T: TBaseAlias>` accepts
  `TG<TDerived>` and `TG<TBase>`, and `TG<TObject>` is `E2515 Type
  parameter 'T' is not compatible with type 'TBase'` - the message names
  the real class, not the alias.
- ⚠️ Constraints are written **once, on the declaration** - in a class
  body `procedure M<U: class>;` is the declaration and takes them. An
  implementation heading carries the bare names and refuses a constraint;
  a forward type declaration's completion repeats them: both are 16.3.5.
- ⚠️ *Constraints are not part of a method's signature* (6.3.2): two
  overloads that differ only in their constraints, or in a type
  parameter's name, are one declaration twice. `M<T: class>(A: T)` beside
  `M<T: record>(A: T)` is `E2252 Method 'M<T:record>' with identical
  parameters already exists`, and so are `N<T: class>(A: Integer)` beside
  `N<U: class>(A: Integer)` (`'N<U:class>'`), `W3<T: class>(A: Integer)`
  beside `W3<T: TComponent>(A: Integer)` and `R<T: class>: T` beside
  `R<T: record>: Integer`. The NUMBER of type parameters is part of it
  (16.1.2). So constraints filter the overloads of a call (16.5.1) and
  never tell two declarations apart. dcc64 37.0, 2026-12-20.

*Which constraint lists are legal* (dcc64 37.0, 2026-11-27)

- The list is read left to right, and the FIRST constraint that conflicts
  with one before it is the one error of that type parameter, reported at
  that constraint. A pair conflicts in either order:

  | | `class` | `record` | `constructor` | `unmanaged` | a class type | an interface type |
  |---|---|---|---|---|---|---|
  | `class` | E2603 | E2507 | legal | E2516 | E2552 | legal |
  | `record` | E2507 | E2603 | E2516 | E2516 | E2552 | E2666 |
  | `constructor` | legal | E2516 | E2603 | E2516 | legal | legal |
  | `unmanaged` | E2516 | E2516 | E2516 | E2603 | E2665 | E2666 |
  | a class type | E2552 | E2552 | legal | E2665 | E2553 | legal |
  | an interface type | legal | E2666 | legal | E2666 | legal | E2670 for the same interface, else legal |

  | Code | Text | What it names |
  |---|---|---|
  | E2507 | `CLASS constraint and RECORD constraint cannot be specified together` | |
  | E2516 | `Constraint 'constructor' is conflicting with previous constraints` | the LATER word of the pair: `constructor, record` and `unmanaged, record` name `'record'`, `record, unmanaged` names `'unmanaged'` |
  | E2552 | `CLASS or RECORD constraint and class type constraint cannot be specified together` | |
  | E2553 | `Class type constraint cannot be specified more than once` | any two class types: `TBase, TBase`, `TInterfacedObject, TBase` |
  | E2603 | `Constraint 'constructor' cannot be specified more than once` | the repeated word (`class, class`: `'class'`) |
  | E2665 | `Constraint 'unmanaged' and class type constraint cannot be specified together` | `unmanaged`, in either order |
  | E2666 | `Constraint 'record' and interface type constraint cannot be specified together` | `record` or `unmanaged`, in either order |
  | E2670 | `Identical interface type constraint cannot be specified more than once` | |
- *A constraint that conflicts with more than one before it* takes its
  message by a fixed priority of the earlier ones, whatever their order
  (dcc64 37.0, 2026-12-20 and 2026-12-21). For a later `record`: `class`
  (E2507), then a class type (E2552), then `constructor` (E2516), then an
  interface (E2666) - `class, IFoo, record` and `IFoo, class, record` are
  E2507, `constructor, class, record` E2507, `TBase, IFoo, record` and
  `IFoo, TBase, record` E2552, `IFoo, constructor, record` and
  `constructor, IFoo, record` E2516. For a later `unmanaged`: a class
  type (E2665: `TBase, IFoo, unmanaged`, `IFoo, TBase, unmanaged`) and
  `class` or `constructor` (E2516 naming `'unmanaged'`: `class, IFoo,
  unmanaged`, `IFoo, class, unmanaged`, `constructor, IFoo, unmanaged`,
  `IFoo, constructor, unmanaged`) come before an interface (E2666).
- So legal are `class, constructor` in either order, `class, IFoo`,
  `TBase, IFoo, constructor`, several different interfaces, an interface
  alone (`IInterface` included) and a class type alone
  (`TInterfacedObject`).
- *Not a constraint type:* a type that is neither a class nor an interface
  is `E2510 Type 'TObject' is not a valid constraint`, naming it as
  written - `Integer`, a record (`TRecX`), `TArray<Integer>`, a class
  reference (`TClass`), `Pointer`, `Variant` - and so is `TObject` itself,
  alone or after another class (`TBase, TObject`: E2510, not E2553); "any
  class" is written `class`. `string` is a reserved word, so `<T: string>`
  is a syntax error (`E2029 Identifier expected`). A `reference to` type
  is an interface and is a legal constraint.

*What a type argument must be* (dcc64 37.0, 2026-11-27)

- | constraint | refused | accepted |
  |---|---|---|
  | `class` | `E2511 Type parameter 'T' must be a class type`: an interface, a record, a class reference (`TClass`), `string`, `Pointer`, `Integer`, a dynamic array, a plain or `reference to` procedural type | a class |
  | `record` | `E2512 Type parameter 'T' must be a non-nullable value type`: `string`, AnsiString, WideString, ShortString, Variant, a class, a class reference, an interface, a dynamic and a STATIC array, every pointer (`Pointer`, `PChar`, a typed one), a plain, `of object` or `reference to` procedural type | a record, an `object`, every integer, character and Boolean type, an enumeration, a real type (Double, Currency), a set |
  | `constructor` | `E2513 Type parameter 'T' must have one public parameterless constructor named Create`: a record, an `object` (with a constructor of its own or not), an interface, a dispinterface, an anonymous-method type (`reference to procedure`, itself an interface) | everything else: a class - whatever constructors it declares, below - a class reference, `Integer`, `Double`, `string`, `Variant`, an enumeration, a set, a dynamic array, a typed pointer, `Pointer`, a plain procedural type |
  | a class type | `E2515 Type parameter 'T' is not compatible with type 'TBase'`: a class that does not descend from it (TObject), an interface, a record, an `object`, a number, a Boolean, a character, an enumeration, a set, any string (ShortString too), Variant, a static or dynamic array, a typed pointer (PChar), a plain or `reference to` procedural type, `TClass` | the class and its descendants |
  | an interface type | `E2514 Type parameter 'T' must support interface 'IFoo'` | what implements it - below |
  | `unmanaged` | `E2668 Type parameter 'T' must be a unmanaged type` (dcc's grammar) | below |

  A class reference is the only kind `constructor` is written for; that
  the non-class types of its row pass is a compiler gap, not a rule. For
  a class type `T: TBase`, dcc64 37.0 also accepts the untyped `Pointer`
  and a class reference to TBase (`TCR = class of TBase`), while `TClass`
  is E2515 - read as compiler gaps, not rules (dcc64 37.0, 2026-12-16).
  The `class` and `record` rows: dcc64 37.0, 2026-12-20.
- ⚠️ *`constructor` asks nothing of the class's own constructors.* Every
  class meets it, since `TObject.Create` is always inherited, and
  `T.Create` in the generic's body is bound to a parameterless `Create`,
  not to the argument's: for `TNoDefaultCtor` declaring only `constructor
  Create(AValue: Integer)` and `TFoo<T: constructor>` calling `T.Create`
  in a method, `TFoo<TNoDefaultCtor>` compiles and its `T.Create` runs
  the nearest ancestor's parameterless constructor - ordinarily
  `TObject.Create` - returning an instance of the right class
  whose field reads `0`; the class's own constructor never runs. The
  direct `TNoDefaultCtor.Create;` is `E2035 Not enough actual parameters`.
  dcc32 37.0; dcc64 37.0, 2026-10-30.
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
- ⚠️ *What meets `unmanaged`* is exactly what 20.3.1 defines as not
  managed - the constraint and `IsManagedType` are one predicate; every
  managed type is E2668. So a class, a class reference, a pointer,
  a plain or `of object` procedural type, ShortString and a record,
  `object` or static array built of unmanaged parts pass, and a string, a
  Variant, an interface, a dynamic array, a `reference to` type, a record
  with a lifecycle operator and whatever holds one of these do not; a
  file type passes (`file of Byte`, `TextFile`). The
  rule reaches through an instance and a type written in place:
  `TG2<Integer>` with `TG2<T> = record F: T; end` passes, `TG2<string>`
  and `TG<array[0..1] of string>` (16.3.3) are E2668. dcc64 37.0,
  2026-11-27 and 2026-12-20.
- ⚠️ *An argument that is itself an OPEN type parameter `U`* meets a
  constraint by what U's own constraint list carries (dcc64 / dcc32 37.0,
  2026-12-20):
  - *a word* must be written on U: `record`, `constructor` and
    `unmanaged` are implied by nothing - `TG<U>` for `TG<T: constructor>`
    is E2513 under `U: class`, `U: record`, `U: TBase` and no constraint,
    for `TG<T: unmanaged>` E2668 under `U: record`, `U: TBase`, `U:
    class` and none, for `TG<T: record>` E2512 under `U: unmanaged` -
    and `class` alone is implied by a class type (`U: TBase` meets `T:
    class`; `U: IBase` and no constraint are E2511). `U: unmanaged` meets
    `T: unmanaged`: `TH<U: unmanaged> = record X: TG<U>; end` compiles,
    in a field, a local variable and a call `Q<U>(A)` of a generic method
    alike;
  - *a class or interface type* is met through U's own, as the closed
    type would meet it: `U: TDer` meets `T: TBase` and `U: TBase` is
    E2515 for `T: TDer`; `U: IDer` and `U: IBase` meet `T: IBase`, `U:
    IBase` meets `T: IInterface`, a class constraint that lists the
    interface meets it (`U: TImp` for `TImp = class(TInterfacedObject,
    IBase)`) and one listing only a descendant interface is E2514; `U:
    class` is E2515 for `T: TBase` and E2514 for `T: IInterface`. A
    parameter constrained by another (`<U: TBase; V: U>`) meets what that
    one meets.

*What a constraint unlocks on T*

- What a value `V` of type T, and T itself, can do follows from what the
  constraint list makes T (dcc32 37.0; dcc64 37.0, 2026-11-29, 2026-12-16
  and 2026-12-20):

  | T is | under | members | what else compiles | what does not |
  |---|---|---|---|---|
  | an opaque type | no constraint, `record`, `unmanaged`, `constructor` alone | none: `V.Foo`, `V.Free` are `E2003` (`T.ClassName` under no constraint too) | a value is declared, assigned, passed, defaulted (`Default(T)`), sized (`SizeOf(T)`, `SizeOf(V)`), addressed (`@V`, `^T`), asked for its `TypeInfo(T)` and compared with another T by `=` and `<>`. With `constructor`: `T.Create`, through the TYPE - its result is a T, so `V.Create`, `V.ClassName`, `V.ToString` and `T.Create.Free` are E2003 | every other operator (`E2015 Operator not applicable to this operand type`), `V = nil` (E2015), a cast in either direction (`E2089 Invalid typecast`), `O is T`, `O as T` (E2015) - the paragraph below |
  | a class | `class` | TObject's - `V.Free`, `V.ClassName`, `T.ClassName` | `T(O)`, `O is T` and `O as T` of an object, `V = nil`, `V := nil`, a T assigned to a TObject. With `constructor` too: `T.Create`, `T.Create.Free` | a TObject to a T (`E2010 Incompatible types: 'T' and 'TObject'`); `V = O` and `O = V` of a TObject (E2015); `T.Create` (`E2568 Can't create new instance without CONSTRUCTOR constraint in type parameter declaration`); `V.Create` (`E2382 Cannot call constructors using instance variables`) |
  | the class type | `TBase` | TBase's and its ancestors', and through T its class-level ones: a class method, virtual or static (`T.CP`, `T.SP`), a class var, a constant and a nested type (`T.CV`, `T.KK`, `T.TN`), `T.ClassName`, `T.InstanceSize` | the `class` row; a VIRTUAL constructor of TBase through T with no `constructor` (`T.Create`, `T.Make(1)`); with `constructor`, a static one too (`T.Plain(1)`) | a TBase to a T (`V := X`: `E2010 'T' and 'TBase'`); `V = X` and `V < X` of a TBase (E2015); a constructor of TBase that is not virtual, with no `constructor` (E2568) |
  | the interface type | `IFoo` | IFoo's and its ancestors' (`V.M`, `V._AddRef`) | `V = nil`, `V := nil`; a T assigned to an IFoo or to an ancestor interface (`Y := V` of an IInterface); the cast `T(I)` of an interface; an IFoo assigned TO a T (`V := F`) - and a DESCENDANT interface of IFoo as well (`V := F2` of an `IFoo2 = interface(IFoo)`) | an IInterface or an unrelated interface to a T (`E2010 'T' and 'IInterface'`), a T to an unrelated interface (`E2010 'IBar' and 'T'`); `I as T`, `I is T`, `O is T`, `V = X` of an IFoo and `V = I` (E2015) |

  `V := F` under `T: IFoo` is a hole in dcc's check, not a rule to build
  on: T's argument may be a descendant interface, or a class, which the
  IFoo value is not, and dcc takes the assignment all the same (dcc64
  37.0, 2026-12-20).

  A static constructor is reached through T only when the group carries
  `constructor`: `T.Create` under `T: TBaseItem` and under `T: class` are
  both E2568 (dcc32 37.0, 2026-12-11). A virtual one of the class-type
  constraint is called through T without it - `T.Create(1)` under `T: TB`
  for `constructor Create(A: Integer); virtual;` compiles, `T.Plain(1)` of
  a static constructor of TB beside it is E2568 (dcc64 37.0, 2026-12-16):
  the class reference T dispatches the virtual constructor as a `class of
  TB` value would.

  The operator and cast cells of the first row (dcc64 37.0, 2026-12-16):
  every binary operator but `=` and `<>` is E2015 at it, whatever the
  other operand (`A < B`, `A + B`, `A * B`, `A > I` and `I <= A` of an
  Integer, `A div 2`, `A in [1]`), and so are unary `not`, `-` and `+`
  and `A = nil` / `nil <> A`. A cast to or from T is E2089 under none and
  a lone `constructor` (`T(O)` of an object, `T(I)` and `Integer(A)` of
  an Integer, `TObject(V)`); under `record` and `unmanaged` dcc takes
  `T(O)` and `TObject(A)` - read as a compiler gap, not a rule. A value
  of another type assigned to a T is `E2010 Incompatible types: 'T' and
  'TObject'` under none, `class` and a class type alike (`V := B` of a
  TBase under `T: TBase`, `V := I` of an Integer, `V := nil` under none:
  `'T' and 'Pointer'`); under `record` dcc takes `V := I` - a compiler
  gap again.

  Under `class` the members are those of System's TObject, not of a
  `TObject` the `uses` clause names (11.1.1): a reference type is a class
  and every class descends from it.
- ⚠️ *Combining means the UNION of what each unlocks: a member is looked
  up in ALL of them.* `TKey: IComparable<TKey>, IEquatable<TKey>, IHashable`
  makes `AKey.Compare`, `AKey.Equals` and `AKey.Hash` equally legal;
  under `T: IFoo, IBar` a T assigns to an IFoo and to an IBar.

*Generic methods*

- A generic METHOD's constraints are checked where it is called: at an
  explicit instantiation like a type's, among overloads as a silent
  filter. The call is 16.5.1 (step 5).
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
- ⚠️ **The call of a generic method, in the order dcc decides it.** Each
  step works on what the one before left.
  1. *The set* is the methods the name denotes by the hiding rule of
     6.3.3 - the type arguments choose only WITHIN it. When a derived
     class declares a plain `GetValue(const AName: string): TBaseJ;
     overload;` in front of an ancestor's `GetValue<T>(const APath:
     string): T`, the inherited generic joins the set and the written
     count picks it: `D.GetValue<TItem>('x').Site := 1` compiles. WITHOUT
     `overload` on the derived declaration, ordinary hiding applies and
     the plain method is the whole set (dcc64 37.0, 2026-10-31). An
     `override` with no `overload` is no such hider: it is the ancestor's
     virtual method, in the ancestor's overload set, so beside a
     `GetValue(...); overload; virtual;` and a `GetValue<T>(...);
     overload;` a descendant's `GetValue(...); override;` leaves
     `GetValue<TItem>('x')` the generic call, bare in a method and
     qualified (dcc64 37.0, 2026-12-20; the shape of a styled-control
     library's `FindStyleResource<T>`).
  2. *A set with no generic method: `<` is "less than"* (16.3.1, rule
     2), and `Name<...>(...)` reads as two comparisons - for the hiding
     `GetValue` of step 1 `E2035 Not enough actual parameters` and `E2018
     Record, object or class type required`, whether the call is
     qualified (`D.GetValue<TItem>('x')`), through `Self`, or unqualified
     inside a method (dcc64 37.0, 2026-10-31). The E2035 is the plain
     method called without parentheses: it stands whatever follows the
     `)` - `D.GetValue<TItem>('x');`, `B := D.GetValue<TItem>('x')`, `if
     D.GetValue<TItem>('x') then` - whenever every method of the hiding
     set requires an argument (a defaulted second parameter changes
     nothing). A plain `GetValue: TObject` with no parameters is called
     and compared instead: `B := D3.GetValue<TItem>('x')` is `E2015
     Operator not applicable to this operand type`, and with an Integer
     result `E2008 Incompatible types`. What dcc says after the E2035
     follows the comparisons and is not one rule:
     `D.GetValue<TItem>('x').Site := 1` adds the E2018 of `('x').Site`,
     while `D.GetValue<TItem>(1).Site := 1` adds `E2066 Missing operator
     or semicolon`, though `I := (1).Site` alone is E2018 (dcc64 37.0,
     2026-12-20).
  3. *Type arguments WRITTEN are the answer, and they filter before the
     value arguments are looked at:* only the generic methods of the set
     with that many type parameters remain - 16.1.2's arity rule, on the
     method side - and with none of that count the call is `E2551 There
     is no type parameterized methods of 'Two' that can be used with
     these number of type parameters` (`Two<Integer>(1, 'a')` against
     `Two<T, U>`; `N<Integer, Integer>(1)`): the written list is all or
     nothing, no partial list completed by inference, and it infers
     nothing (`Max<Integer>(1, 2)`, `Make<Integer>`). The set filtered is
     the call's (6.3.3), no wider: an ancestor's generic method past a
     level that ends the walk is not reached - `B.Get<Integer>(1)` over
     `TB.Get(X: Integer); overload`, `TM.Get(S: string)` (plain) and
     `TA.Get<T>(X: Integer); overload` is `E2250`; over `TB.Get<T, U>(X:
     Integer)` without `overload` and `TA.Get<T>(X: Integer)` it is E2551
     (with `overload` on both it calls TA's); an `override` of a plain
     overload in between hides nothing. The E2551 is the same over an
     overloaded set: `TB.Hid<T, U>(X: Integer); overload`, a plain
     `TM.Hid(S: string)` and `TA.Hid<T>(X: Integer)` behind it, and a
     written count no method of a set joined all the way has
     (`Tre<Integer, Integer, Integer>(1)`). The E2250 is the name called
     alone and compared (step 2) in a set that says `overload` and has no
     routine callable with no arguments; it stands in every position -
     `B.Get<Integer>(1);`, `if B.Get<Integer>(1) then`,
     `Take(B.Get<Integer>(1))`, the bare `Get<Integer>(1)` in a
     descendant's method and under `with B do` - and what the comparisons
     add after it (an E2010 of the Boolean they give, E2014 for the
     statement) is not one rule. A set that ends at a level without
     `overload` still JOINS that level: `B.Pl<Integer>(1)` over `TB.Pl(X:
     Integer); overload` and a plain `TA.Pl<T>(X: Integer)` calls TA's.
     dcc64 37.0, 2026-12-21. It has to be
     written where the parameters mention `T` nowhere at all:

     ```pascal
     class function Cast<T: class>(AObject: TObject): T; static;   // nothing to infer from
     ```

     `Cast<TSomeEdit>(AObject)` says what `T` is, and the call's type is
     the result with the written argument: `TSomeEdit`. A plain and a
     generic method may share a name and a parameter list, differing only
     in the type parameters:

     ```pascal
     TNode = packed record
       function GetData(): Pointer; overload;
       function GetData<T>(): T; overload;
     end;
     ```

     `Node.GetData<TItem>` (with or without `()`) is the generic one and
     a `TItem`; bare `Node.GetData` is the plain one and a `Pointer`
     (`Node.GetData.Site` is E2018 - dcc64 and dcc32 37.0, 2026-12-02).
     Declaration order does not matter either way (dcc64 37.0,
     2026-09-25, both orders).
  4. *Type arguments not written are inferred,* for each generic method
     of the set, from the value arguments (dcc64 37.0, 2026-11-29):
     - *Every type parameter must stand in some parameter's type.* With
       `T` only in the result (`Make<T>: T`), `I := TU.Make;` is `E2531
       Method 'Make' requires explicit type argument(s)` - the assignment
       target is not consulted; also `Make()` with parentheses,
       `Dflt<T>(const A: Integer = 0): T` called `Dflt`, and `Two<T,
       U>(const A: T): U` called `Two(1)` (U only in the result).
     - *The arguments bound to one `T` must be of IDENTICAL types* - they
       do not unify to a common type, and a constant has its own narrow
       one: `Max(3, 7.5)` against `Max<T>(const A, B: T)` is `E2532
       Couldn't infer generic type argument from different argument types
       for method 'Max'`, although Integer converts to the real type;
       `Max(1, 'a')` the same. `Max(B, I)` of a Byte and an Integer,
       `Max(O1, O2)` of a TB and its descendant TD, `Max(S, 'a')` of a
       string and a one-character literal, `Max(D, 1)` of a Double and an
       integer literal are E2532 - and so are `Max(I, 1)` of an Integer
       variable and `1`, `Max(1, 300)`, `Max(1, 3000000000)`, `Max(1,
       I64)` and `Max(1.5, D)` of a real literal and a Double; `Max(C,
       'a')` of a Char and `'a'`, `Max(1.5, 2.5)` compile.
     - *The type a constant gives `T`* is the constant's own type (2.2.1;
       dcc32 and dcc64 37.0, 2026-12-16 and 2026-12-20). A negative
       integer constant has its smallest signed type; one from 0 up has
       the smaller of its smallest signed and its smallest unsigned type
       and, where the two are of one size below 8 bytes, the subrange
       `0..High` of the signed one, written in place: `0..127` for 5,
       Byte for 200, `0..32767` for 300, Word for 40000,
       `0..2147483647` for 70000, Cardinal for 3000000000, Int64 past
       that. So `Max(B, 200)`, `Max(B, 255)`, `Max(SI, -1)`, `Max(SM,
       -200)`, `Max(W, 40000)`, `Max(I, -100000)`, `Max(C, 3000000000)`,
       `Max(I64, 5000000000)` compile, and `Max(B, 1)`, `Max(SI, 1)`,
       `Max(W, 300)`, `Max(SM, 300)`, `Max(I, 100000)` are E2532; two
       constants infer only within one such type (`Max(200, 128)`,
       `Max(-200, -300)`, `Max(300, 400)`, `Max(5, 100)` compile,
       `Max(200, 300)`, `Max(5, 300)` and `Max(-1, 5)` are E2532). Those
       subranges are the types of variables declared with the same
       subrange in place - as a type argument two writings of one
       subrange are one type (16.3.3), though each writing is a type of
       its own everywhere else (2.6.1): for `var A7: 0..127`, `Max(A7, 5)`
       compiles, and so do `Max(A15, 300)` for `0..32767`, `Max(A31,
       70000)` for `0..2147483647` and `Max(A7, X7)` of two such
       variables, while a named `TS7 = 0..127`, `1..127`, `0..126`,
       `0..255` against 200 and `0..32767` against 5 are E2532. A true
       constant is typed like its literal, an operator over constants
       like its value (`Max(I, 1+1)` is E2532), a cast as its type
       (`Max(I, Integer(1))` compiles). A real literal is an Extended:
       `Max(1.5, E)` of an Extended compiles, against a Double it is
       E2532 - on Win64 too, where Extended has Double's size. A
       one-character literal is a Char, `#200` an AnsiChar (`Max(AC,
       #200)` compiles, `Max(C, #200)` and `Max(AC, 'a')` are E2532), a
       longer literal and `''` a string (`Max(S, 'ab')`, `Max(S, '')`,
       `Max('ab', 'cd')` compile; `Max('a', 'cd')` and `Max(AS1, 'ab')`
       of an AnsiString are E2532), `True` a Boolean, an enumeration's
       value its type, and `nil` a Pointer: `Max(nil, nil)` and `Max(P,
       nil)` infer `Pointer`, `Max(O, nil)` of an object and `Max(PI,
       nil)` of a typed pointer are E2532.
     - *Inference sees `T` directly or as an open array's element, and
       does NOT look inside an instance of another generic:* `First([1,
       2])` against `First<T>(const A: array of T)` infers Integer;
       `FirstD(A)` with `A: TArray<Integer>` against `FirstD<T>(const A:
       TArray<T>)` is `E2010 Incompatible types: 'TArray<T>' and
       'TArray<Integer>'`, and `FirstL(L)` with a `TList<Integer>`
       against `FirstL<T>(L: TList<T>)` likewise - the caller writes
       `FirstD<Integer>(A)`. An anonymous method argument is the same
       case and infers nothing: `Fn(function: Integer begin ... end)`
       against `Fn<T>(F: TFunc<T>)` is `E2010 Incompatible types:
       'TFunc<T>' and 'Procedure'`. A `var` parameter and two independent
       parameters (`Two<T, U>(A: T; B: U)`) infer.
     - ⚠️ *Among overloads a failed inference is NOT a silent filter,* as
       a failed constraint is (step 5): the generic method stays in the
       ranking, and its E2531 or E2532 is the call's error unless another
       overload beats it (dcc64 37.0, 2026-12-20 and 2026-12-21). One
       that cannot infer at all (E2531) is ranked by its value parameters
       like any method: beside `X<T>(A: Integer)`, `X(I)` of an Integer
       calls a plain `X(A: Integer)` - the tie goes to the plain one,
       step 6 - and is E2531 beside a plain `X(A: Int64)` or `X(A:
       Double)`; `X(C)` of a Char beside `X(A: string)` calls the plain
       one. One whose arguments differ (E2532) is beaten only by an
       overload that takes the arguments nearly as they are: beside
       `Q<T>(A, B: T)` the plain `Q(A: Integer; B: Double)` takes `Q(I,
       D)` and `Q(1, D)`, while `Q(1, 2.5)`, `Q(I, 2.5)`, `Q(B, D)` of a
       Byte and `Q(I, SG)` of a Single are E2532 - the plain method
       accepts every one of them. Seen to keep the call silent, as the
       other overload's conversion of an argument `T` failed on: its own
       type; a Char, a character literal, a PChar or a WideString to
       `string`, a string to WideString, a string literal to PChar; a
       class to an ancestor class or to an interface it implements; a
       typed pointer to `Pointer` and back; LongBool to Boolean; Double
       to Extended (dcc64); a dynamic array to an open array, a set
       constructor to its set, a routine to a procedural type; an integer
       constant to a type of 32 bits or less that holds it (5 to Byte or
       Integer), a 64-bit one to Int64, a real literal to Extended. Seen
       to leave E2532: an integer or real to a wider or narrower one
       (Byte to Word, Integer or Int64; Integer to Double; Single or
       Extended to Double; Double to Single; a subrange variable to
       Integer and an Integer to a subrange; 5 to Int64; 2.5 to Double),
       Double to Currency and back, an Ansi or short string to `string`,
       a string to AnsiString, AnsiChar to Char, an Integer or a string to Variant, a
       Variant to OleVariant, a class to `Pointer`, `nil` to a class -
       and every argument the other overload does not take at all (`R(1,
       2.5)` with no taker is E2532, not E2250). That is close to the
       line between classes 2 and 3 of 6.3.5, but for the subrange; where
       exactly dcc ranks the failed candidate is not determined (C.6). A
       second GENERIC overload is such a taker too - beside `R<T>(A, B:
       T)`, `R<T>(A: T; B: string)` takes `R(B, St)`, while `P(I, B)`
       beside `P<T>(A: T; B: Int64)` is E2532 -, and an argument both
       overloads convert alike does not count (`X(I, St, B)` of a Byte
       beside `X<T>(A, B: T; C: Integer)` and `X(A: Integer; B: string;
       C: Integer)` compiles).
  5. *Constraints remove overloads, silently.* An overload whose
     constraint the type argument - written or inferred - does not meet
     is no candidate (dcc64 37.0, 2026-11-13 and 2026-12-20). With
     `Two<T: class>(A: Integer)` and `Two<T: record>(A: string)`
     overloaded, `F.Two<Integer>('a')` compiles (the `record` one),
     `F.Two<Integer>(1)` and `F.Two<TObject>('a')` are `E2250 There is no
     overloaded version of 'TF.Two<System.Integer>' that can be called
     with these arguments` - the overload whose constraint the type
     argument meets does not take the arguments, the other one is no
     candidate. The message names the method as 16.3.2's last row says.
     - *Every constraint kind filters.* A `constructor`, an interface and
       a class-type constraint remove an overload exactly as `class` and
       `record` do: beside an overload `<T: record>(A: string)`,
       `Cn<TRec>(1)` against `Cn<T: constructor>(A: Integer)`,
       `It<Integer>(1)` against `It<T: IInterface>(A: Integer)` and
       `Kt<Integer>(1)` against `Kt<T: TComponent>(A: Integer)` are all
       E2250. A removed overload loses even the better fit: with `M<T:
       class>(A: Integer): string` and `M<T: record>(A: Int64): Integer`,
       `S := M<Integer>(1)` takes the Int64 one (E2010 `'string' and
       'Integer'`), and `N<TObject>(1)` over `N<T: record>(A: Integer)`
       and `N<T: class>(A: Int64)` the Int64 one too. A plain overload
       beside a removed generic one is called: `Q6(I)` beside `Q6<T:
       class>(A: T)` and `Q6(A: Integer)`, `Q7(I)` beside a plain `Q7(A:
       Int64)`.
     - *Inferred type arguments filter alike:* with `Inf<T: class>(A: T;
       B: Integer)` and `Inf<T: record>(A: T; B: string)`, `Inf(O, 'a')`
       for a TObject `O` and `Inf(R, 1)` for a record `R` are E2250 - not
       the `record` overload's E2512, which takes the arguments; and when
       no overload's constraint is met (`Inf(1, 1)` over `<T: class>` and
       `<T: TComponent>`) it is E2250 as well. That message names the
       bare routine, `'Inf'`.
     - *The constraint itself is the error only when EVERY generic
       method of the written count fails it:* the one method of a name -
       `F.Pick<TObject>(O)` against `Pick<T: TItem>` is `E2515 Type
       parameter 'T' is not compatible with type 'TItem'`,
       `TCaster.Cast<Integer>(O)` against `Cast<T: class>` `E2511`,
       `C.M<string>('a')` against `procedure M<U: unmanaged>(A: U)` E2668
       naming `'U'`, where `F.Pick<TSub>(O)` with TSub a TItem descendant
       compiles (dcc64 37.0, 2026-11-27) - and overloads that all refuse:
       `Pick<T: class>(A: Integer)` beside `Pick<T: class>(A: string)`
       gives `F.Pick<Integer>(1)` E2511, whatever the value arguments.
       The one method's INFERRED argument that fails is a type mismatch
       instead: `Cls(I)` for `Cls<T: class>(A: T)` with an Integer `I` is
       `E2010 Incompatible types: 'T' and 'Integer'`, where the written
       `Cls<Integer>(I)` is E2511; `Cls(nil)` compiles.
     - *WHICH overload's constraint is reported when all fail* is dcc's
       visiting order and not a rule to rely on (dcc64 37.0, 2026-12-20
       and 2026-12-21). dcc goes through the classes from the one the
       call is made on up its ancestry, in each class through the first
       declared method of the name and then the others from the last
       declared back to the second, and reports the last overload of the
       written count it met. So it is, in the most distant ancestor that
       declares one, the earliest declared overload of that count that is
       not the first method of the name there - the second declared one
       of two (`Kt<TObject>(1)`, TComponent first and record second, is
       `E2512`; `W<Integer>(1)` over `W<T: class>(A: Integer)` and `W<T:
       TComponent>(A: string)` is `E2515` naming `'TComponent'`;
       `V<Integer>(1)` over `V<T: TComponent>(A: Integer)` and `V<T:
       class>(A: string)` is `E2511`), and still the second of three or
       four: `W3<Integer>(1)` over `W3<T: class>`, `W3<T: TComponent>`,
       `W3<T: IInterface>` is E2515 `'TComponent'`, and over the three
       declared in the opposite order too. A plain method or one of
       another count declared first takes the first place (`N(A:
       Integer)`, `N<T: class>`, `N<T: TComponent>`, `N<T: IInterface>`:
       E2511; `K<T: class>`, `K<T, U>`, `K<T: IInterface>`, `K<T:
       TComponent>`: E2514), and up an ancestry of three classes with
       three overloads each the report is the root class's second (its
       only one, when it declares one).
  6. *The survivors are ranked together with the plain methods* (6.3.5;
     dcc64 37.0, 2026-10-30): a generic one is instantiated with the
     argument's own type and then competes as an ordinary candidate. With
     `P(A: Integer)` and `P<T>(A: T)`, `P(1)` calls the plain one (both
     exact, the non-generic wins the tie) and `P('s')` the generic;
     `R('x')` calls `R(const A: string)` over `R<T>(const A: T)`. With
     `P(A: Int64)` instead, `P(B)` for `B: Byte` and `P(1)` call the
     GENERIC one - its exact match beats the plain one's widening.
     `P<Integer>(1)`, type arguments written, is always the generic
     (step 3).
- ⚠️ *A generic method with no required parameters is CALLED without
  parentheses, type arguments and all* - the ordinary paren-less call
  (ch.06), unchanged by the `<...>`. For a record declaring `GetData<T>:
  T`, `Node.GetData<TItem>` in a value position is a call whose type is
  the result with `T := TItem`, exactly like `Node.GetData<TItem>()`: `var
  A := Node.GetData<TItem>;` makes `A` a `TItem`,
  `Node.GetData<TItem>.Site` reads the member straight off it, and `var Z:
  Integer := Node.GetData<TItem>;` is E2010 `Integer` vs `TItem` (dcc64
  37.0, 2026-09-25). It is shaped like an instantiation (`TList<Integer>`)
  and told from one by what the name denotes (16.3.1): `Id<Args>` whose
  `Id` is a ROUTINE, in a value position, is a call.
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
  covariance directly; this pattern stands in for it; instances of a
  generic type are not covariant either (16.3.2).
- *The result is the type argument, and converts as a value of it* (2.6.1),
  the paren-less call alike: with `class function Make<T: TAnimal,
  constructor>: T`, `D := TFactory.Make<TDog>` and `A :=
  TFactory.Make<TDog>` compile, `D := TFactory.Make<TAnimal>` is `E2010
  Incompatible types: 'TDog' and 'TAnimal'` - as is `D :=
  TFactory.Make<TAnimal>()`. dcc64 37.0, 2026-12-18.
