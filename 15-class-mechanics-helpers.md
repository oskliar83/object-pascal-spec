# 15 - Class-Level Mechanics & Helpers

Members that belong to the class rather than an instance (class methods/vars/
properties, class constructors), metaclasses (`class of`), and the helper
mechanism (class & record helpers, including helpers for intrinsic types).

Builds on [ch.11](11-classes.md)/[ch.12](12-inheritance-polymorphism.md).

## Chapter grammar umbrella

```ebnf
ClassVarDecl   = "class" ( "var" | "threadvar" ) FieldList ;
ClassMethod    = "class" ( "procedure" | "function" | "constructor" | "destructor" )
                 Ident [ "(" FormalParams ")" ] [ ":" ResultType ] ";"
                 MethodDirectives ;                (* "static" is a TailDirective, 11.1.3;
                                                      the member itself is ch.11's MethodDecl *)
ClassProperty  = "class" "property" ... ;          (* as ch.13, class-scoped *)
ClassRefType   = "class" "of" TypeRef ;
TypeOfType     = "type" "of" ( TypeRef | "interface" ) ;  (* 15.2.2, type decl RHS only *)
HelperType     = ClassHelper | RecordHelper ;      (* 15.3.1, 15.3.2 *)
HelperBody     = { HelperMember } { Visibility { HelperMember } } ;
                 (* sections as in a class, 11.2.1 *)
HelperMember   = ClassVarDecl | "type" { TypeDecl } | "const" { ConstDecl }
               | MethodDecl | PropertyDecl ;       (* ch.11's ClassMember without the
                                                      instance field, the "var" section
                                                      and the resolution clause - 11.6 *)
```

---

## 15.1 Class methods & class data

### 15.1.1 Class methods

| | |
|---|---|
| **Introduced** | Delphi 1 |
| **Deprecated** | - |
| **Status** | ✅ Current |

A method called on the class itself; `Self` inside is the **class reference**
(metaclass), enabling polymorphic factory patterns.

**Example**

```pascal
type
  TShape = class
    class function Describe: string; virtual;
  end;
```

**Semantics & parsing notes**

- *No instance behind it:* a class method names no instance member of its
  class, bare or through `Self.` - a field is E2124, a property E2233, a
  method E2076: the first row of 11.3.1's table of instance members
  reached with no instance. It is called on the type (`TShape.Describe`)
  or through an instance (`Shape.Describe`). In a record a class method
  must be `static` (E2398, 11.6). dcc64 37.0, 2026-11-29.
- ⚠️ *`Self` is a class reference here*, not an instance - class methods may be
  `virtual` and dispatched via the metaclass (15.2). Distinguish from `static`
  class methods (15.1.4) which have no `Self`.
  Overload resolution reads it so: with `Reg(C: TFooClass)` beside `Reg(O:
  TFoo)`, `Reg(Self)` in `class function TFoo.Make` calls the first and in an
  instance method the second, in either declaration order; `RegC(Self)` against
  `RegC(C: TClass)` / `RegC(O: TObject)` takes TClass from a class method and
  TObject from an instance method - an instance is no class reference, so a
  `class of` parameter does not take it at all. In a nested routine or an
  anonymous method inside the class method, `Self` is still the class
  reference. dcc64 37.0, 2026-10-29.
- ⚠️ *The implementation repeats `class`, both ways.* `class procedure P;`
  implemented as `procedure TX.P;`, or `procedure Q;` as `class procedure
  TX.Q;`, is `E2037 Declaration of 'P' differs from previous declaration`
  plus `E2065` for the declaration left unsatisfied. So `class` is part of
  what pairs a declaration with its implementation: a class constructor
  and an instance constructor may share the name and the parameter list
  (`class constructor Create;` beside `constructor Create;`, 15.1.5), and
  only `class` tells their implementations apart. dcc64 37.0, 2026-10-11.
- *AST:* `MethodDecl { isClassMethod: true, … }`.

### 15.1.2 `class var`

| | |
|---|---|
| **Introduced** | Delphi 2006 |
| **Deprecated** | - |
| **Status** | ✅ Current |

Storage shared by all instances of the class (one copy per class).

**Example**

```pascal
type
  TCounter = class
    class var Total: Integer;
  end;
```

**Semantics & parsing notes**

- ⚠️ `class var` opens a sub-section: fields after it are class-level **until** the
  next section word or member that is not a field - a visibility specifier,
  `var`, `class var` / `class threadvar`, `type`, `const`, a method or a
  property. A field after a visibility specifier or `var` is an instance
  field again (`class var A: Integer; private B: Integer;` - `class property
  PB: Integer read B` is E2355, 15.1.3); after a method or a property a
  field needs a new section word (`class var A: Integer; procedure M; B:
  Integer;` is `E2169 Field definition not allowed after methods or
  properties`, rule 2 of 11.6). dcc64 37.0, 2026-11-29.
- ⚠️ *`class threadvar`* is the thread-local variant - one copy **per class per
  thread**. Same sub-section behaviour; it can directly follow a visibility
  specifier on one line (`private class threadvar`, `protected class
  threadvar`). No initializers, and in a struct no `=` is read at all:
  `class threadvar X: Integer = 5` is `E2029 ';' expected but '=' found`
  (unit-level `threadvar X: Integer = 5` is E2194, ch.03 §3.1.5). So are
  `class var X: Integer = 5`, a struct's `var X: Integer = 5` and a field's
  `X: Integer = 5` in a class, record or object (dcc64 37.0, 2026-12-11).
- ⚠️ `class` is what makes it a member: a BARE `threadvar` in a class, record or
  helper body is `E2029 'END' expected but 'THREADVAR' found` (dcc64 37.0,
  2026-09-30; rule 1 of 11.6), while a bare `var` opens an ordinary field
  section - in a class, a record and an `object`, not in a helper (11.6).
  The pair `class threadvar` is accepted wherever `class var` is - in a
  class, a record, a class helper and a record helper - and runs on the
  same way, mixing with `class var` sections in one body.
- *AST:* `FieldDecl { isClassVar: true, threadLocal?: true }`.

### 15.1.3 Class properties

| | |
|---|---|
| **Introduced** | Delphi 2006 |
| **Deprecated** | - |
| **Status** | ✅ Current |

A property at class level, backed by `class var`/class methods.

**Example**

```pascal
class property Instance: TFoo read GetInstance;
```

**Semantics & parsing notes**

- ⚠️ *Each accessor is a `class var` or a `static` class method.* A plain
  `class function GetV` (it has a `Self`), a `virtual` one, an instance
  method or an instance field as accessor is `E2355 Class property accessor
  must be a class field or class static method`, at each such accessor;
  an ancestor's class var and static class method serve a descendant's
  class property. A field written after `class var` in the same list IS a
  class var (`class var FV: Integer; FI: Integer;` - so `class property I
  read FI` compiles). `read FV write FV` over a `class var FV` and a
  `class function GetS: Integer; static;` compile. dcc64 37.0, 2026-11-21.
- ⚠️ *The other way round, an INSTANCE property's accessor is an instance
  field or any method with a `Self`:* one reading a `class var` or a
  `static` class method is `E2356 Property accessor must be an instance
  field or method`, at the accessor - in a class, a record, a class helper
  and a record helper over their own class var, and in a descendant over
  an ancestor's; a plain (non-static) class method, a `virtual` one too,
  is accepted there. `stored` is not asked either way (13.1.1). dcc64
  37.0, 2026-12-16 and 2026-12-20.

### 15.1.4 `static` class methods

| | |
|---|---|
| **Introduced** | Delphi 2006 |
| **Deprecated** | - |
| **Status** | ✅ Current |

A class method with **no implicit `Self`** - a plain namespaced function.

**Example**

```pascal
class function Make: TFoo; static;
```

**Semantics & parsing notes**

- `static` (directive) removes the class-reference `Self`; such methods cannot be
  `virtual`. Required for class methods used as ordinary procedure references.
- *The procedural-type side of it:* with `TPr = procedure` and `TMe =
  procedure of object`, `P := TA.S` (static) and `M := TA.C` (plain class
  method - its `Self` is the class reference) compile; `P := TA.C` is `E2009
  Incompatible types: 'regular procedure and method pointer'` and `M := TA.S`
  `E2009 ... 'method pointer and regular procedure'`. dcc64 37.0,
  2026-10-30.
  The target's kind is named first. The same split holds for a record: its
  instance method is a method (`M := R.RM` compiles), its `static` class
  method plain (`P := TR.RS` compiles, `M := TR.RS` is E2009), and a
  unit-level routine to a method pointer is E2009 'method pointer and
  regular procedure'; an instance method of a class to a plain type
  (`P := A.I`) is E2009 'regular procedure and method pointer'. A
  `reference to` type takes all of them. dcc64 37.0, 2026-11-21.
- ⚠️ *Directives beside `static`* stand in the order every method
  declaration's directives follow (11.1.3), where `static` is one of the
  tail words: `overload`, `reintroduce` or a binding word written after it
  is no directive (`class procedure SP; static; overload;` is E2169, rule
  2 of 11.6; the order that compiles is `overload; static;`), while
  `inline`, a calling convention and a hint directive follow it freely.
  What `static` is refused with is 11.6's table, for every kind of type:
  `virtual; static;` is E2376, `static; abstract;` E2167, `static;
  final;` E2351. dcc64 37.0, 2026-10-30.
- ⚠️ *`static` on what it does not fit:* on an INSTANCE method (`procedure
  St; static;`) it is E2376 at the word (11.6), and beside `virtual`,
  `dynamic` or `override` E2376 again - `procedure N; virtual; static;`
  is two E2376 on one line. dcc then takes the instance method for a class
  method: its
  implementation `procedure TA.St;` is `E2037 Declaration of 'St' differs
  from previous declaration` (+ E2065), `class procedure TA.St;` is not.
  dcc64 37.0, 2026-11-21.

### 15.1.5 Class constructors & destructors

| | |
|---|---|
| **Introduced** | Delphi 2010 |
| **Deprecated** | - |
| **Status** | ✅ Current |

`class constructor`/`class destructor` run **once** automatically at unit
initialization/finalization - for class-level setup (not instance creation):
only for a class the program uses, and for a generic class once per
instance (the notes below).

**Example**

```pascal
type
  TCache = class
    class constructor Create;   // runs once, at startup
    class destructor Destroy;   // runs once, at shutdown
  end;
```

**Semantics & parsing notes**

- ⚠️ *Not callable explicitly, take no parameters, run automatically.* Distinct from
  instance constructors.
- ⚠️ *So it is never what a NAME denotes either:* a class constructor is
  no candidate for its name, in its own class or a helper's (15.3.2). With
  a private `class constructor Create` declared above a public
  parameterless `constructor Create`, `TFoo.Create` is the latter. Nor
  does one hide an INHERITED constructor - with a `class constructor
  Create` as a class's only own `Create`, `TDesc.Create(7)` is the
  ancestor's `constructor Create(A: Integer)` (dcc32 37.0).
- The name is not fixed: `class constructor Init;` compiles - what makes
  one is `class` together with `constructor` / `destructor`, not the name.
- ⚠️ *Ordering relative to the unit's own `initialization`/`finalization`,
  same unit* (dcc32 37.0): a class constructor runs BEFORE its
  unit's `initialization` section, and a class destructor runs AFTER that
  unit's `finalization` section. For a unit declaring both, the order
  across a whole program run is: class constructor → `initialization` →
  (program body) → `finalization` → class destructor.
- ⚠️ *Only for a class the program USES, and in declaration order* (dcc64
  37.0, 2026-10-30): a unit declaring `TUsed`, `TUnused` and `TSecond`, each
  with a class constructor that prints, and a program touching `TSecond`
  then `TUsed` prints `TUsed cctor`, `TSecond cctor`, `CUnit init`, `main`,
  `CUnit fin`, `TSecond cdtor`, `TUsed cdtor`. So the class constructors of a
  unit run in their DECLARATION order (not the order of first use), the
  destructors in reverse, and `TUnused`'s never runs - its code is not linked,
  while the unit's `initialization` always is.
- ⚠️ *A generic class's class constructor runs once PER INSTANCE of the
  generic, not once overall* - each instance is a type of its own (16.3.2)
  with its own `class var`s. With a class constructor that increments a
  `class var` counter and prints, a program using `TBox<Integer>` and
  `TBox<string>` prints the marker twice, and each instance's counter
  reads `1`, not `2` (dcc32 37.0).
- ⚠️ *At most one class constructor and one class destructor per class:*
  a class declaring both `class constructor Create` and `class constructor
  Foo` is `E2359 Multiple class constructors in class TTestClass: Create
  and Foo`; the limit holds for class destructors independently (dcc32
  37.0). Each later one is reported at its name and names the one just
  before it, with two blanks after the colon as dcc prints them (`class
  constructor A; class constructor B; class constructor C;` gives `TC:  A
  and B` and `TC:  B and C`); a visibility section between them, an
  `overload` or a record instead of a class change nothing, and a nested
  class is named through its outer one (`TC.TIn`). A descendant's class
  constructor is its own. Neither takes a parameter: `class constructor
  Create(A: Integer)` is `E2360 Class constructors cannot have parameters`
  (`Class destructors` for a destructor) at the first parameter, in the
  declaration; an empty `()` compiles. dcc64 37.0, 2026-12-02.
- ⚠️ *A class constructor binds nothing:* `class constructor C; virtual;`,
  `dynamic;` and `override;` are each `E2534 Class constructor must not be
  virtual, dynamic nor message` at the directive (in a record too), and the
  `override` looks for no ancestor's method (no E2137). `message N` on it
  stops dcc64 37.0 with an internal error (F2084). A class destructor takes
  `virtual` and `dynamic` and compiles - but in a class helper `class
  destructor M; virtual;` is `E2291 Missing implementation of interface
  method $1TX.M@` at the helper's line (`dynamic` there compiles; a record
  helper's is the E2598 of 11.6; dcc64 37.0, 2026-12-20 and 2026-12-21).
  `static` on a constructor - a class
  one (in a class or a record) or an instance one - is `E2376 STATIC can
  only be used on non-virtual class methods` at the word; a class
  destructor takes it. dcc64 37.0, 2026-12-02, probed as `type TA = class
  class constructor C; virtual; end` with each directive, on a class
  destructor, and in `TR = record`.

---

## 15.2 Class references (metaclasses)

### 15.2.1 `class of` types

| | |
|---|---|
| **Introduced** | Delphi 1 |
| **Deprecated** | - |
| **Status** | ✅ Current |

A metaclass type whose values are **class references** (the class itself, not an
instance).

**Grammar**

```ebnf
ClassRefType = "class" "of" TypeRef ;
```

**Example**

```pascal
type
  TShapeClass = class of TShape;
var
  C: TShapeClass;
begin
  C := TCircle;
  Shape := C.Create;     // polymorphic construction via virtual constructor
end;
```

**Semantics & parsing notes**

- ⚠️ *What `class of` takes* (dcc64 37.0, 2026-12-02): a class, named - an
  alias of one and a forward-declared one included. Any other type is
  `E2021 Class type required` at it, on its own line when it stands on
  one: an interface, a record, `Integer`, an `object`, a class reference
  (`class of TC` with `TC = class of TObject`), a type parameter under any
  constraint (`TM = class of T` in `TG<T: class>`), and an instance of a
  generic class, which only an alias can name there (`TGI = TG<Integer>;
  TM = class of TGI`, `TL = TList<Integer>; class of TL`; written in place,
  `class of TG<Integer>` is `E2029 ';' expected but '<' found`). A word
  (`class of string`) is E2029. A class nested in a generic's own body is
  a class (`class of TIn` in `TG<T>` compiles). The name is unit-qualified
  only: `class of TOu.TN` is `E2029 ';' expected but '.' found`, `class of
  System.TObject` compiles (dcc64 37.0, 2026-12-11) - and `type of`
  (15.2.2) takes its name the same way.
- ⚠️ *Virtual-constructor pattern:* calling a `virtual` constructor through a
  `class of` reference instantiates the **actual** class - the language's
  polymorphic factory. A constructor may be called on a metaclass value.
  - ⚠️ *Virtuality picks the constructor BODY, not the allocated class*
    (dcc32 37.0): `TObject.NewInstance` - the method that
    actually allocates and sizes the instance - is itself virtual and always
    dispatches on the metaclass value's RUNTIME class, regardless of whether
    `Create` is declared `virtual`. Calling `GetDerivedClass.Create` through a
    reference statically typed `class of TBase`, with a **non-virtual**
    `Create`, still allocates a correctly-sized instance of the derived class
    (`Obj is TDerived` is `True`, `Obj.InstanceSize` matches `TDerived`'s, not
    `TBase`'s) - it just runs `TBase.Create`'s code on it, statically bound,
    because `Create` itself never dispatches. Declaring `Create` `virtual` (and
    overriding it) is what makes the DERIVED class's *initialization code* run
    instead - the correct-class allocation was never in question either way.
- ⚠️ *A class TYPE NAME in a value position is a class reference, not an
  instance - overload resolution included:* `Reg(TFoo)` calls `Reg(C:
  TFooClass)` beside `Reg(O: TFoo)` in either declaration order, while
  `Reg(TFoo.Create)` - a constructor call, parentheses or not - calls the
  instance one; `Put(TFoo.Create)` beside `Put(A: Integer)` calls `Put(A:
  TFoo)`. dcc64 37.0, 2026-10-12.
  Assigned, the name is a value of type `class of <name>`: it goes to a
  class reference whose class is that class or an ancestor of it, and to
  any other one is `E2010 Incompatible types: '<reference type>' and 'class
  of <name>'` - with `TBC = class of TB`, `B := TA` (TA the ancestor) is
  `'TBC' and 'class of TA'`, `A := TObject` for `class of TA` `'TAC' and
  'class of TObject'`, and a `type of` a class (15.2.2) the same (dcc64
  37.0, 2026-12-15, g6 s1521_classref_incompatible).
- ⚠️ *The metaclass value may be any EXPRESSION, not just a variable or a type
  name* - most often a function result, which is how the factory is usually
  written:

  ```pascal
  with GetPainterClass.Create(Canvas, Self) do   // GetPainterClass: TPainterClass
    try
      MainPaint;                                 // member of the REFERENCED class
    finally
      Free;
    end;
  ```

  The call's type is the class the qualifier's type refers to: a qualifier of
  type `class of T` yields `T`, through any alias of the reference type
  (`TPainterClass = class of TPainter`).
- `TObject`'s `ClassName`/`ClassParent`/`InheritsFrom` are class methods and can
  be called directly on a metaclass value or class-reference expression. ⚠️
  *`ClassType` is NOT one of them* (dcc32 37.0: `TFoo.ClassType`
  where `TFoo` is a class reference, not an instance, fails with `E2076 This
  form of method call only allowed for class methods or constructor`) - it's
  an ordinary (instance) method, valid on an object instance
  (`Inst.ClassType`) but not on the class itself.
- ⚠️ *An instance member through a class-reference VALUE is found, then
  refused - each kind with its own code* (the first row of 11.3.1's
  table): with `C: class of TBase`, `C.F` (a field) is E2124, `C.P` (a
  property) E2233, `C.M` and `C.Free` E2076; the same through `with C
  do`. A class var, class method, class property, constructor, constant
  and TObject's `ClassName` compile, and `C.Create.M` is the instance's M.
  The member IS found (no `E2003`): the lookup does not pass over
  instance members. dcc64 37.0, 2026-11-13.
- *AST:* `ClassOf { baseClass }`.

### 15.2.2 `type of` types (undocumented)

| | |
|---|---|
| **Introduced** | Delphi 8 for .NET (a relic of the CLR compiler); the native compiler accepts it by XE at the latest, Delphi 7 does not |
| **Deprecated** | - |
| **Status** | ⚠️ UNDOCUMENTED - not in the docwiki; dcc64 37.0 |

A type whose values reference a TYPE rather than an instance - `class of`'s
shape, but over any named type and over interfaces, which `class of` refuses
(`TC = class of IInterface` does not compile). On .NET it carried a
`RuntimeTypeHandle`; the .NET RTL declared
`TInterfaceRef = type of interface` so that `Supports` could take any
interface type as a parameter. On the native compilers it survives as a
pointer-sized type the compiler still accepts.

**Grammar**

```ebnf
TypeOfType = "type" "of" ( TypeRef | "interface" ) ;
```

Only as the WHOLE right side of a type declaration: `TypeDecl = Ident "="
TypeOfType ";"`.

**Example**

```pascal
type
  TC1 = class of TForm1;
  TC2 = type of TForm1;         // new
  // TC3 = class of IInterface; // E2029 - does not compile
  TC4 = type of IInterface;     // new
  TIntfRef = type of interface; // any interface type (the .NET RTL's form)
```

**Semantics & parsing notes** (dcc64 37.0)

- *Where it may appear:* only after `=` in a type declaration, local and
  nested type sections included. `var V: type of TObject` is
  `E2029 Type expected but 'TYPE' found`; `packed type of TObject` is
  `E2006 PACKED not allowed here` (dcc64 37.0, 2026-12-15);
  `type type of` is `E2029`. The declaration takes no hint directive (`T =
  type of TFoo platform;` is `E2029 ';' expected but identifier 'platform'
  found`; dcc64 37.0, 2026-11-29).
- *The operand is a type NAME:* a class, interface, record, enumeration,
  procedural type, dynamic-array alias (`TBytes`), simple type (`Integer`,
  `Pointer`) or dotted (`System.TObject`) - unit-qualified only, as in
  `class of` (15.2.1): a nested type's name after `of` (`type of
  TOuter.TNested`) is `E2029 ';' expected but '.' found` at the dot (dcc64
  37.0, 2026-11-29, 2026-12-18). Like `class of`, the operand may be
  declared LATER in the same type section, with no forward declaration - and
  that holds for a record as well as a class (`TFooType = type of TFoo;`
  directly above the class, then `TFooType(FClassRef).Create(...)`).
  A later `type` section does not count (`E2003`). Rejected: a keyword type
  (`string`, `class`, `record`, `object`, `dispinterface` - `E2029 Identifier
  expected`), a type constructor (`array of Integer`), generic arguments
  (`TList<Integer>` - `';' expected but '<'`), and a class-reference type
  (`type of TComponentClass` - `E2110 Type expected`). The one keyword
  accepted is `interface`.
- *Over a class it behaves as `class of`:* `TC2 := TForm1`, assignment both
  ways with a `class of` variable of the same class, assignment to `TClass`,
  `V.ClassName`, `V.Create(...)` and `O is V` all compile and work;
  `V := TObject` against `type of TComponent` is `E2010 Incompatible types:
  'T' and 'class of TObject'`. It is still a distinct type for overloading:
  `F(C: TComponentClass)` and `F(C: T)` coexist.
- *Over anything else its value is the target's `PTypeInfo`:* a type NAME
  assigned to it compiles to that type's RTTI pointer
  (`V := Cardinal; Pointer(V) = TypeInfo(Cardinal)` is `True`). Which names
  are accepted follows the RTTI type KIND for simple types and identity for
  declared ones:

  | `type of` | accepts | rejects (`E2010`) |
  |---|---|---|
  | `Integer` | `Integer`, `Cardinal`, `Byte`, `Word`, a subrange `0..5` | `Int64`, `NativeInt` on Win64 (= `Int64`), `Boolean`, `Char`, `Double` |
  | `Int64` | `Int64`, `UInt64` | `Integer` |
  | `Double` | `Single` | |
  | `TE` (enum) / `TR` (record) | itself | another enum / record |
  | `Pointer` | `PInteger` | |

  The name is accepted only as the right side of an assignment (a `Result :=`
  included): as an argument, in a comparison, parenthesised or as a typed
  constant's value it reads as a typecast (`E2029 '(' expected`). Besides
  names: `SizeOf` is a pointer, `nil` and an untyped `Pointer` assign both
  ways, and `TypeInfo(X)` is accepted for ANY X, not just the operand.
  Members are not reachable: over a record `V.X` is `E2124 Instance member
  'X' inaccessible here` - the lookup is class-side, as through a class
  reference (11.3.1).
- *A class target holds the class (VMT) pointer, NOT its `PTypeInfo`:*
  `C := TComponent; Pointer(C) = Pointer(TComponent)` is `True` and
  `= TypeInfo(TComponent)` is `False` - the same value a `class of` holds.
- *An interface NAME is never a value:* `V := IA` against `type of
  interface`, `type of IInterface` or `type of IA` is `E2010 Incompatible
  types: 'T' and 'TGUID'` (a GUID-less interface: `E2232 ... no interface
  identification`) - the name reads as its GUID (14.1.1). Only
  `TypeInfo(IA)` or `nil` fill such a variable.
- *Compatibility is structural by target:* two `type of Integer` types assign
  to each other; `type of Integer` and `type of string`, or `type of interface`
  and `type of IInterface`, do not (`E2010`).
- ⚠️ *`O is V` over an interface target compiles and is meaningless:* with
  `V: type of interface` holding `TypeInfo(IInterface)`, `TComponent.Create(nil)
  is V` is `False` - the value is compared as if it were a class. Only the
  class-target form has working `is`.
- `TypeInfo(T)` of the `type of` type itself compiles.
- *AST:* `ClassOf { target }`, flagged as the `type of` form; no child for
  `type of interface`. Resolvers treat it as a class reference to the target,
  which is exact for classes and harmless otherwise.

---

## 15.3 Helpers

### 15.3.1 Class helpers

| | |
|---|---|
| **Introduced** | Delphi 2005/2006 |
| **Deprecated** | - |
| **Status** | ✅ Current |

A `class helper` injects additional methods/properties into an existing class
**without** subclassing it.

**Grammar**

```ebnf
ClassHelper = "class" "helper" [ "(" Ancestor ")" ] "for" TypeRef
                HelperBody                         (* chapter umbrella *)
              "end" ;
```

**Example**

```pascal
type
  TStringsHelper = class helper for TStrings
    function Join(const Sep: string): string;
  end;
```

**Semantics & parsing notes**

- ⚠️ *`helper` is a directive:* it makes a helper when `for` follows it,
  and after `class` also when `(` follows - `class helper for T`, `class
  helper(TBase) for T`. `record helper (` is a record whose first field is
  named `helper` (`E2029 ',' or ':' expected but '(' found`, dcc64 37.0,
  2026-11-29): a record helper has no ancestor (15.3.2). A first
  field named Helper is a field: `TR = record Helper: Integer; end`, `TC =
  class Helper: TObject; end` and `TO = object helper: Integer; end` compile
  (dcc64 37.0, 2026-10-13), and an `object` takes no helper at all.
- ⚠️ *What a helper may declare* is the two helper columns of 11.6's
  table, read with its rules 1 - 3: everything a class or a record
  declares - methods, constructors, class constructors and destructors,
  properties, `class var` and `class threadvar`, nested `type` and `const`
  sections, generic methods (16.2.1), visibility sections - but no
  instance storage, no destructor, and for a record helper nothing
  virtual. What the table does not hold (dcc64 37.0, 2026-11-29):
  - *The helper's own messages:* an instance field is `E2599 Field
    definition not allowed in helper type` at its first name (11.1.2;
    what follows it is the note below), also for a field after a method
    (rule 2: no E2169 there) -; a
    destructor `E2295 A class helper cannot introduce a destructor`, in a
    record helper too; in a record helper `virtual`, `dynamic` and
    `message` are `E2598 Virtual methods not allowed in record helper
    types` and `override` `E2475 'override' directive not allowed in
    record helper type`, where a class helper accepts the first three
    with no report and answers `override` with `E2137 Method 'V' not
    found in base class`.
  - *`abstract`* is E2167 without `virtual` (rule 3); with it, in a
    class helper, the method can be neither left out nor written:
    `procedure M; virtual; abstract;` with no body is `E2065 Unsatisfied
    forward or external declaration: 'TH.M'` at the declaration, and
    with a body `E2136 No definition for abstract method 'M' allowed` at
    the body and the E2065 as well (dcc64 37.0, 2026-12-21).
  - *What dcc raises for a field.* A helper's body has no field
    production: EVERY identifier standing where a member starts is an
    E2599 at that identifier, and each token after it that starts no
    member - the `,`, the `:`, the `;` - is `E2029 'END' expected but
    'X' found`, skipped; the type's name is the next "identifier", and the
    body goes on at the member after the `;` with nothing lost. Which of
    them print is the 10-column rule's (1.3.6): `F: Integer;` is the
    E2599 alone, `C1, C2: Integer;` the E2599 at `C1` and `E2029 'END'
    expected but ';' found`, `LongFieldNameHere: Integer;` the E2599
    and `E2029 'END' expected but ':' found`, and a declaration written
    with a name on each line an E2599 on each (`C1,` / `C2:` /
    `Integer;` is three). The same in a record helper and after a
    method (dcc64 37.0, 2026-12-21).
  - *`overload`* is taken by both (15.3.3).
  - *A property's accessor is a member of the HELPER* or of its ancestor
    helpers, never of the extended type (E2168; the lookup is 13.1.1's):
    a method, and for a class property a class var or a static method
    (15.1.3).
  - *A method resolution clause* (14.2.2) is `E2003 Undeclared
    identifier` at the interface name, as in a record (dcc64 37.0,
    2026-12-21).
  - *A helper is never generic* - `TH<T> = class helper for TFoo` and
    `TH<T> = record helper for Integer` are `E2508 Type parameters not
    allowed on this type` - and cannot be declared inside a generic type:
    `E2589 Helper type can not be declared in parameterized type context`.
- ⚠️ *`Self` in a helper's method is a value of the EXTENDED type*, not of the
  helper (which is no value type at all) - and in a class helper's `class`
  method the class reference of the extended class (15.1.1: `RegC(Self)`
  there takes `RegC(C: TClass)`, dcc64 37.0):
  `var S := Self` in a `class helper
  for TList` method is a TList, `Self.Names[I]` reads the class's property and
  `Self.Tag` in a `record helper for TRec` the record's field; the helper's own
  members are still reached through it (`Self.Own`), as through any value of
  that type while the helper is active. `inherited` in a helper's method skips
  every helper: a named one is the extended type's member, a bare one its
  ancestor's method (12.1.2) (dcc64 37.0, 2026-10-08).
- ⚠️ *A class helper may INHERIT from another helper* - that is the
  optional `( Ancestor )` of the grammar, and it names a HELPER of the same
  `T`, declared above (no cycles), not the extended type. The ancestor
  helper's members apply to the extended type as well: a member is looked
  up in the helper, then in the helper's own ancestors, and only then in
  the `for` target (dcc32 37.0). An ancestor that is no helper - the
  extended class itself, TObject, a record - is `E2022 Class helper type
  required`, at the ancestor: the helper's row of 12.1.1's rule that an
  ancestor is of the type's own kind, which also has the helper naming
  itself (E2086). A helper ancestor whose type the new
  helper's class does not descend from is `E2294 A class helper that
  descends from 'TH1' can only help classes that are descendents 'TFoo'`,
  at the token after the `for` target: `class helper(TH1) for TObject`
  with TH1 a helper for TFoo, and over a record helper's record alike
  (`class helper(TRH) for TFoo`); a helper for a DESCENDANT of TFoo
  compiles (dcc64 37.0, 2026-12-16).
- ⚠️ *A helper's methods see the extended type as any other code at that
  place does:* its `strict private` members are unreachable (`E2003`)
  even from a helper in the SAME unit, its `private` members from a helper
  in ANOTHER unit; a helper in the type's own unit reads a plain `private`
  field, as `private` is unit-scoped (dcc32 37.0). The rule dates from
  Delphi 10.1 Berlin: earlier compilers let a helper reach both across the
  boundary.
- *AST:* `HelperType { kind: class, ancestor?, forType, members[] }`.

### 15.3.2 Record helpers (incl. intrinsic types)

| | |
|---|---|
| **Introduced** | record helpers Delphi 2006; **helpers for intrinsic types** XE3 |
| **Deprecated** | - |
| **Status** | ✅ Current |

`record helper for T` adds methods to a record - or, since XE3, to **intrinsic
types** (`Integer`, `string`, `Boolean`, …), which is how `S.Length`/`I.ToString`
work.

**Grammar**

```ebnf
RecordHelper = "record" "helper" "for" TypeRef
                 HelperBody                        (* chapter umbrella *)
               "end" ;
```

**Example**

```pascal
type
  TIntHelper = record helper for Integer
    function ToString: string;
  end;
// usage: 42.ToString
```

**Semantics & parsing notes**

- What a record helper may declare, its `Self` and its access to the
  extended type's private members are 15.3.1's, for both kinds of helper;
  a record helper has no ancestor.
- ⚠️ *Which types a helper extends* (dcc64 37.0, 2026-11-29). The target is
  a type NAME (an instance of a generic included, below): `record helper
  for array of Integer` is `E2029 Identifier expected but 'ARRAY' found`.
  - `record helper for` takes a record, a simple type (integer, character,
    Boolean, real), an enumeration, a subrange, a set, a string type
    (`ShortString` included), a named dynamic array, a typed pointer,
    `Pointer` and `Variant`. It is `E2474 Record type required` over a
    class, an interface, a class reference, a procedural type, a `reference
    to` type, an `object` type and a STATIC array.
  - `class helper for` takes a class; over a record, an interface or a
    class reference it is `E2021 Class type required`.

  So an interface, a class reference, a procedural type, an `object` and a
  static array have no helper of either kind. Neither has a helper: `record
  helper for H1` is E2474 and `class helper for H1` E2021 over a class
  helper H1; and a class helper takes no simple type either (`class helper
  for Integer`: E2021). A file type takes a record helper (`record helper
  for TextFile` compiles). Each row stands at the token after the target -
  on the next line when the target ends one (`record helper for TA`
  NEWLINE `procedure X;` is E2474 at the `procedure` line). dcc64 37.0,
  2026-12-02.
- ⚠️ *A member that is not found after a dot is `E2003` or `E2018` by the
  type before the dot, not by the kind of helper* (dcc64 37.0, 2026-12-20
  and 2026-12-21):
  - *after a value* it is `E2003 Undeclared identifier: 'Nope'` when the
    value's type has members of its own - a class, a record, an `object`,
    an interface, a class reference, a pointer to a record (`PR.Nope`) -
    OR a helper is active for it (an enumeration, an `Integer`, a named
    dynamic array with a helper); with neither it is `E2018 Record,
    object or class type required`: an enumeration, a set, a real, a
    string, an Integer of another type than the helper's, a
    `TArray<Byte>`, a static array, a procedural or `reference to` value,
    a file, `Pointer` and a pointer to no record;
  - *after a type name* a helper does not count: E2003 for a class, a
    class reference type, a record, an `object` and an enumeration (with
    a helper or without one), E2018 for every other type - `Integer.Nope` beside an active
    `record helper for Integer` too, a set, a real, an interface (below),
    a `reference to` type, a static array -, and a dynamic array's name
    is `E2412 CREATE expected` (its `Create` constructor is the one
    member).

  A Variant takes any name (4.11.3).
- ⚠️ Method-call syntax on a value of an intrinsic type (`42.ToString`,
  `S.ToUpper`) resolves through the active helper. Syntactically it is an
  ordinary `Designator` member access on a literal/expression.
  An integer LITERAL takes the helper of its own type, the narrowest of
  ShortInt, Byte, SmallInt, Word, Integer, Cardinal, Int64 that holds it -
  not Integer's: beside a helper for Integer alone `5.Twice` and `(5).Twice`
  are `E2018`, `40000.A4` too (a Word); beside one for ShortInt `5.A1`
  compiles and `5.A4` is `E2003` (dcc64 37.0, 2026-12-16).
- ⚠️ *The target is a TYPE, not a name*, and a helper applies to exactly
  that type under each of its names:
  - *The names of one intrinsic type.* A `record helper for Cardinal`
    applies to values declared `Cardinal`, `LongWord` and `UInt32` alike;
    on an `Integer` it is `E2003` where an `Integer` helper is active
    (`System.SysUtils`'s) and `E2018 Record, object or class type required`
    where none is; `Integer.Tw` written on the type name is E2018 either
    way (dcc64 and dcc32 37.0, 2026-12-01 and 2026-12-02, g6 probe
    a15-e2671; not `E2671`). An interface type named as the qualifier has
    no class side either: `IDoer.Create`, `IDoer.Foo` and its own
    `IDoer.DoIt` are E2018 (dcc32 37.0, 2026-12-11). Same for
    `Integer`/`LongInt`/`Int32`, `Char`/`WideChar` and
    `string`/`UnicodeString` (all dcc32 37.0), and `PChar`/`PWideChar`:
    of a `record helper for PWideChar` and a later `record helper for
    PChar`, the later is the active one for a value of either name (dcc64
    37.0). Overload resolution takes the same identity (6.3.5). A plain
    alias (`UInt32 = Cardinal`) is the type it names.
  - *`NativeInt`/`NativeUInt` are the integer of their size* - a weak
    alias on every target (`WEAK_NATIVEINT`, 1.3.7). On dcc32 a `record
    helper for Integer` is a `NativeInt` value's and one for `NativeUInt`
    a `Cardinal`'s; on dcc64 the same with `Int64`/`UInt64`, and the other
    size's helper is `E2003` (`E2018` where the type has no helper at
    all). dcc32/dcc64 37.0, 2026-09-29.
  - *`T = type Base` is a DISTINCT type* (2.5.1), both ways: a helper for
    `T` is not a helper for `Base` and does not hide `Base`'s helper
    (beside a helper for `TMask = type string`, `SomeString.Substring` is
    still the `string` helper's), and `Base`'s helper is not `T`'s -
    `M.Length` on `M: TMy = type string` with no helper of its own is
    `E2018` although a helper for `string` is active, and in a method of
    a helper for such a `T` a bare `Length(Self)` is `System.Length`. A
    class helper's method, by contrast, does reach the members of a helper
    for an ANCESTOR of its extended class (bare `Z` in a helper for `TD`
    runs a helper for `TB`'s `Z` ahead of a unit-level `Z`). dcc64 37.0,
    2026-10-08.
  - *An instance of a generic, and then only that one.* `class helper for
    TList<Integer>` (or for an alias `TIntList = TList<Integer>`) applies
    to a TList<Integer> value and not to a TList<string> one (`LS.SumI` is
    `E2003`); helpers for TList<Integer> and for TList<string> are both
    active, each for its own instance - they are two types (16.3.2), not
    one type with two helpers.
  - *A nested type, however it is named:* `record helper for
    TOuter.TInner`, or for `TAl = TOuter.TInner`, written in another unit
    than TOuter, applies to a value declared `TOuter.TInner` there
    (`GR.Ext`).

  The last two: dcc64 37.0, 2026-10-12.
- *A helper's `class constructor`* runs once, like any (15.1.5), and is
  never what a name denotes: `TFoo.Create(1)` beside a `class helper for
  TFoo` declaring `class constructor Create` is TFoo's own constructor -
  the helper does not hide it. dcc64 37.0, 2026-10-12.

### 15.3.3 Helper scope-resolution rule

| | |
|---|---|
| **Introduced** | Delphi 2006 |
| **Deprecated** | - |
| **Status** | ✅ Current |

**At most one helper is active for a given type at any point** - the one most
recently in scope (latest `uses` / nearest declaration) wins; others are hidden.
Which helpers are in scope at a point, and whose point counts, is 15.3.4.

**Semantics & parsing notes**

- ⚠️ *Helpers do not accumulate*, unlike overloads. If two units both
  declare a helper for `TStrings`, only the last-in-scope one's methods
  are visible: a single helper is active per type per source position
  (`uses`-order dependent, 1.2.1).
- ⚠️ *"One per type" means per TYPE in the ancestry, not per value.* With
  `TBH = class helper for TB` (`Own`, `X`) and `TDH = class helper for TD`
  (`Y`), `TD = class(TB)`: on a `TD` value `D.Y` is TDH's and `D.X` still
  TBH's - the descendant's helper does not hide the ancestor's, because they
  help different types - and `D.Own` and `B.Own` are TBH's `Own`, not TB's
  own method of that name: the active helper is searched before the type it
  helps (the full order is 3.3.2). dcc64 37.0, 2026-10-30.
- ⚠️ *A hidden helper answers no name at all, not even one the active helper
  lacks* - that name is the type's own. With `TQH0 = record helper for TQ`
  declaring `Baz` and a later `TQH1` declaring only `Bar`, `Q.Baz` is
  `TQ.Baz`; with a used unit declaring `TRH0` (a `Baz`) beside the type, a
  program's own `TRH` (no `Baz`) leaves `R.Baz` the record's; and with two
  helpers in one unit, `R.One` of the earlier one is `E2003` below the later.
  dcc64 37.0, 2026-10-12.
- ⚠️ *A helper's method marked `overload` joins the helped type's overload
  set; one without it hides that set.* The helper stands as one more level
  in front of its type in the walk a derived class's set makes over its
  ancestors (6.3.3, "Across an ANCESTOR"); the helper's own ancestry is
  not a level. dcc64 37.0, 2026-11-06:
  - *The first set found decides.* A helper's set without `overload` is the
    whole set: with TC's `M(I: Integer); overload;` and a helper's plain
    `M(const S: string)`, `C.M('x')` calls the helper's and `C.M(1)` is
    `E2010`; the same when the first `M` found is an ANCESTOR's helper's
    (`D.M(1)`, TD declaring no `M`, TB's helper's plain `M(string)` beside
    TB's `M(Integer)`). With `overload` on the helper's set, `C.M(1)` calls
    TC's and `C.M('x')` the helper's - for a record helper and a record, for
    `class` and `static` methods, for a helper's class method beside the
    type's instance method, for a bare call inside the type's method or the
    helper's, and for a function's result alike.
  - *The walk then goes on by 6.3.3's rule*, the type's OWN set deciding:
    a type's set without `overload` joins and ends the walk (a helper's `M(
    string)` overload, TC's plain `M(Integer)`, TB's `M(Double)` overload:
    `C.M(1)` is TC's, `C.M(1.5)` `E2250`), with none of its own the walk
    climbs (a helper for TC, TC declaring no `M`: TB's overloads join,
    `overload` or not on TB's nearest set), and with `overload` on each it
    reaches every ancestor's.
  - *At an ancestor level the walk reaches, that level's helper set and the
    type's own set both join*, whatever the helper's directive, and only the
    type's own directive ends the walk: with TD's `M(D: Double); overload;`,
    TBH (a helper for TB) with a plain `M(const S: string)`, TB's `M(I:
    Integer); overload;` and TA's `M(B: Boolean); overload;`, `D.M('x')`,
    `D.M(1)`, `D.M(True)` call TBH's, TB's and TA's; TB's `M` without
    `overload` makes `D.M(True)` `E2250`; a level whose helper alone has an
    `M` does not end the walk.
  - ⚠️ *An ancestor level's helper is the one active where the type
    directly below that level is DECLARED*, not the one active at the call
    (dcc64 37.0, 2026-12-17). The example above holds with TBH declared
    above `TD = class(TB)`; declared below it, TBH joins nothing and
    `D.M('x')` is `E2250`, though TBH is active at the call. The type
    directly below counts, not the nearest one declaring the name: with
    TA's `M(Boolean)`, `TB = class(TA)` declaring no `M`, a helper for TA
    with `M(string); overload;` declared between TB and `TC = class(TB)`
    (`M(Double); overload;`), `C.M('x')` is `E2250`; declared above TB it
    joins. So does a bare `HO;` in a method of TC over TC's `HO(X:
    Integer); overload;` and a helper for TC's ancestor with `HO;
    overload;`: `E2250` with the helper below TC. The head itself is found
    at the call (3.3.2), so there the helper active at the call answers: a
    class declaring no `M` (`TE = class(TB)`) takes `E.M('x')` from a
    helper for TB declared anywhere above the call, then TB's and TA's
    sets as above.
  - *One ranking over the merged set*, no preference for the helper: a Byte
    takes TC's `M(Integer)` over the helper's `M(Int64)` and the helper's
    `N(Integer)` over TC's `N(Int64)`. Two candidates of the same signature
    are not ambiguous - the helper's is called, as a derived class's
    declaration is over an ancestor's.
  - *A helper's own ancestry is not a level.* `TCH2 = class helper(TCH1) for
    TC` declaring an `M` hides TCH1's `M`, `overload` or not: with TCH1's
    `M(string)`, TCH2's `M(Double)` and TC's `M(Integer)`, all `overload`,
    `C.M(1)` and `C.M(1.5)` compile and `C.M('x')` is `E2250`. TCH1's `M` is
    the helper's set only when TCH2 declares none (it then merges with TC's).
  - A type-qualified call whose best candidate is an instance method is
    `E2076`, as for any set (6.3.4) - the candidate is not passed over.

### 15.3.4 Where a helper is active (activation scope)

| | |
|---|---|
| **Introduced** | Delphi 2006 (with helpers) |
| **Deprecated** | - |
| **Status** | ✅ Current |

15.3.3 says *which* helper wins when several are in scope. This section says
which helpers are in scope at a position, and which position is asked. The
answer is not the helper type's own name visibility: a helper is active in the
**whole enclosing non-structured scope** from its declaration on, however
deeply the helper type is nested inside other types and whatever visibility
section it sits in. What bounds it is the **interface/implementation split**.

This is the same shape as the nested-enum element-name injection rule
([ch.02](02-fundamental-types.md) §2.2.4) - nesting namespaces the TYPE NAME
only (see [ch.11](11-classes.md) §11.4.1); the EFFECT lands at the enclosing
scope.

**Example**

```pascal
unit A;
interface
type
  TMatrix = record m11: Single; end;

  TOwner = class
  strict private                                  // visibility is irrelevant
    type
      TMatrixHelper = record helper for TMatrix
        const Identity = 42;
      end;
  end;

procedure P;

implementation

procedure P;
var
  M: TMatrix;
begin
  Writeln(TMatrix.Identity);   // OK - active at unit scope, and `TOwner` is
end;                           // never named (its own name is strict private)

end.
```

**Semantics & parsing notes**

*The helpers in scope at a position*

- ⚠️ *The set* is every helper for the type declared in this unit ABOVE
  the position - in either section - plus every interface-section helper
  of every used unit. It is resolved to ONE (15.3.3):
  - *the unit's own helper declared last above the position;* a later one
    hides an earlier one from its declaration on, not backwards. With `TH1
    = class helper for T` (XA) in the interface, `Test`'s body, and then
    `TH2 = class helper for T` (XB) in the implementation, `O.XA` compiles
    in Test and `O.XB` there is `E2003`, while after TH2 (`Test2`) `O.XB`
    compiles and `O.XA` is `E2003`;
  - *with no own helper above the position, the helper of the unit used
    last.* An own helper beats a used unit's whichever `uses` clause brings
    that one, also when the own one sits in the interface and the other
    comes with the implementation `uses`: with UP2's interface `TH1` (XA)
    and UHX's `THX` (XX) used in UP2's implementation, `O.XA` compiles in
    UP2's body and `O.XX` is `E2003`. A unit with no helper of its own
    above a body takes the implementation `uses`' helper there (`TR.KI`
    compiles), up to an implementation-section helper of its own, below
    which `TR.KI` is `E2003`.

  dcc64 37.0, 2026-11-29.
- ⚠️ *Nesting does not confine a helper.* A helper declared as a nested type
  inside another class is active throughout the enclosing scope, exactly as if
  it had been declared there directly. Only its own TYPE NAME is namespaced
  (`TOwner.TMatrixHelper`) - and nothing ever has to spell that name for the
  helper to apply: its members are found bare inside the extended type's
  methods and qualified as `T.Member` alike, in this unit and in a unit
  that merely `uses` it (dcc32 37.0).
- ⚠️ *Visibility does not gate activation.* A `strict private` nested helper
  still applies outside its owner class - one nested in an
  implementation-section class too, in its own unit (dcc32 37.0).
  Visibility governs access to the helper type's NAME, never whether the
  helper is in scope for its target type.
- The **interface/implementation** split is the real boundary, same as for any
  other declaration (ch.01 §1.2.1): a helper declared in the interface section
  is active in every unit that `uses` this one; a helper declared in (or nested
  inside a type declared in) the **implementation** section stays unit-local -
  for an importer it is no helper, a member of that name is the type's own
  (`F.Info` there is the class's own `Info`) and one only the helper
  declares is `E2003`.
- *An included file declares its helper at the `{$I}`:* with the include
  before a body its `KN` applies there, after it `KN` is `E2003`.

*The position that is asked*

- ⚠️ *The set is taken at the token that NAMES the member, in any section
  and any construct* - one test for every shape (dcc64 37.0, 2026-11-29):
  - in the interface: `const C = TR.KA;`, a routine heading's default
    `A: Integer = TR.KA` and a method's in a class declared above the own
    `TRH` (`KA`) are each `E2003`, the same below it compile; a used unit's
    helper applies above the own one (`const C0 = TR.KO` with UO's `KO`)
    and is hidden below it (`TR.KO` there is `E2003`);
  - in the initialization section as in a body: below an own helper `TBH`
    (`KB`) and a helper an `{$I}` declares below it (`KN`), `TR.KN`
    compiles there and `TR.KB`, like the implementation `uses`' `TR.KI`,
    is `E2003`;
  - a bare name in a method of the extended type counts the method BODY's
    position, not the declaration's: `XB` in `TQ.M1` implemented above `TH2`
    is `E2003`, `A1` in `TV.Own` implemented below `TVH2` too;
  - a helper for an ANCESTOR declared below a body does not apply in it
    (`D.XD`, `TBH = class helper for TB`, `D: TD`, `TD = class(TB)`);
  - `TH2 = class helper(TH1) for TQ` below a body leaves TH1 the active
    helper above it, and below it `Q.XA` still compiles through TH2's
    ancestry;
  - a `with`: `with R do S := Bump` above `TQRH = record helper for TQR`
    (`Bump: string`) binds the unit's `function Bump: Integer` (`E2010`),
    below it the helper's;
  - a variable of the unit itself carries nothing of its own: `GW.K`,
    `GR.W.K` and a parameter `A` of a heading, all declared above `TWH`,
    compile in a body below it.
- ⚠️ *The exception - a variable or field of ANOTHER unit carries the
  helper of its declaration.* The helper consulted for `Base.M` is chosen
  by what `Base` is (dcc64 37.0, 2026-11-29):
  - *A variable, or a field of a record or class, declared in ANOTHER unit*
    (the field through any base: `GR.F.M`, `GH.FE.M`, `GetR.E.M`) carries
    the helper active for its type AT ITS DECLARATION there, when one is -
    ahead of the referring unit's own. The position is the declaration's
    own, not the end of that unit's interface: with UD declaring `TV`,
    `TVH1` (`A1`), `var GV: TV`, a record `TR` with a field `F: TV` and
    `var GR: TR`, then `TVH2` (`A2`) and `var GV2: TV`, a program using UD
    compiles `GV.A1`, `GR.F.A1` and `GV2.A2`, while `GV.A2`, `GR.F.A2` and
    `GV2.A1` are `E2003`; a helper of the program's own (`A3`) changes
    none of it, and `GV.A3` is `E2003`. A program's own helper for `string`
    does not reach a `string` variable of a unit that sees another helper
    for `string` (`GS.Foo` is `E2003`, that helper's `GS.Length` compiles).
  - *What is active at that declaration is the declaring unit's own set
    there* (the first bullet of this section, applied in that unit): its
    helpers above the declaration and the interface helpers of the units
    its INTERFACE uses, the last one winning. With UW2 using UU2 (`TE` and
    its helper, `IsA`) and UK2 (another helper for TE, `KOnly`), a program
    using only UW2 compiles `GW.KOnly` and `GRW.F.KOnly` while `GW.IsA` is
    `E2003`; with UW3 using UK2 only in its implementation, `GW3.IsA`
    compiles and `GW3.KOnly` is `E2003`. The referring unit need not use
    the helper's unit at all. An implementation-section helper of the
    declaring unit is never carried (`GE.IsB` is `E2003`).
  - *A variable or field declared where NO helper for the type is active
    carries none* and takes the referring position's: UH's `GW` and
    `GR.W`, declared above its `TWH`, answer a program's `TWH2.K2` and not
    `TWH.K` (`E2003`), and `GW2` below it the reverse.
  - *Every other base is judged at the token `M`*, by the rule above: a
    local, a variable or field of the unit itself (declared above or below
    its helper), a function's or a method's result (`GetE().IsA`,
    `GetE.IsA`, `(GetE).IsA`, `GH.ME.IsA`), a typed constant (`CE.IsA`), an
    array element (`GA[0].IsA`), a dereference (`GP^.IsA`), a property
    (`GH.PE.IsA`), an inline `var` inferred from a result, a type name.
    With UD above and the program's `TVH3` (`A3`), `GetV.A3` compiles and
    `GetV.A2` is `E2003`; without `TVH3`, `GetV.A2` compiles - TVH2 is the
    last helper UD's interface brings. Where no helper is active at the
    token the member is not found, E2003 or E2018 by the base's type
    (15.3.2): `GetFoo2.H2` of a class is E2003.
  - *A `with` target is judged as the same expression before a dot:* `with
    GV do ... A1` compiles and `A2`, `A3` are `E2003`; `with GetV do ...
    A3` compiles.
  - *Parentheses and a value cast keep the carry* - in part. With A's
    interface using B (`record helper for Integer` with `Hex`, one for
    `Word` with `HexW`) and declaring `X: Integer`, a record `TR` with `F:
    Integer` and `R: TR`, a program using only A compiles `(X).Hex`,
    `Integer(X).Hex`, `(Integer(X)).Hex`, `TMyInt(X).Hex` (A's alias),
    `Integer(Integer(X)).Hex`, `Integer(R.F).Hex` and, for a local `LR: TR`,
    `Integer(LR.F).Hex`; `Word(X).HexW` there is `E2018`, and so are
    `I.Hex` for the program's own `I: Integer` and `Integer(5).Hex`. Which
    helper a cast to ANOTHER type carries is not settled (dcc64 37.0,
    2026-12-11): PasTree gives no member verdict through parentheses or a
    cast of a name.

  A class helper of the type's own unit is hidden by a used unit's helper
  as a record helper is.
- *AST:* no shape change - a nested `HelperType` is an ordinary nested
  `TypeDecl`. The rule is purely a name-resolution one: the collector must
  inject helper members at the nearest enclosing non-structured scope, not at
  the scope the declaration lexically sits in.
