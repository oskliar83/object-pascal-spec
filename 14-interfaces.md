# 14 - Interfaces

Interface types, GUIDs, the reference-counting lifetime model, weak/unsafe
references, delegation via `implements`, and method-resolution clauses.

Builds on [ch.11](11-classes.md)/[ch.12](12-inheritance-polymorphism.md).
Memory/ref-count detail → [ch.20](20-memory-management.md).

## Chapter grammar umbrella

```ebnf
InterfaceType     = "interface" [ "(" Ancestor ")" ]
                      [ IntfBracket ]              (* the first bracket may hold the GUID, 14.1.1 *)
                      { InterfaceMember }
                    "end" ;
DispInterfaceType = "dispinterface"                (* no ancestor; the GUID is required, 14.1.2 *)
                      IntfBracket
                      { DispMember }
                    "end" ;
IntfBracket       = "[" BracketItem { "," BracketItem } "]" ;
BracketItem       = ConstExpr                      (* a string constant in GUID format: the GUID *)
                  | Attribute ;                    (* 19.3.2; which one an item is, is decided
                                                      by what its name denotes, 14.1.1 *)
InterfaceMember   = { AttributeGroup }
                    ( MethodHead ";" { IntfMethodDirective ";" }
                    | IntfPropertyDecl ) ;         (* 14.5.2: read / write only;
                                                      MethodHead: ch.11's, a procedure
                                                      or a function only, 14.1.1 *)
IntfMethodDirective = CallConv | "overload"
                    | "deprecated" [ StringLiteral ] | "platform" ;   (* no binding directive *)
DispMember        = MethodHead ";" [ "dispid" ConstExpr ";" ]
                  | PropertyDecl ;                 (* with DispSpec, ch.13 umbrella *)
```

---

## 14.1 Interface declaration

### 14.1.1 Interface types & GUIDs

| | |
|---|---|
| **Introduced** | Delphi 3 (1997) |
| **Deprecated** | - |
| **Status** | ✅ Current |

An `interface` declares a contract of methods/properties with no implementation
or fields. An optional GUID identifies it (required for `QueryInterface`/`as`).

**Example**

```pascal
type
  IReader = interface
    ['{4F2E9A10-1234-5678-9ABC-DEF012345678}']
    function Read(out B: TBytes): Integer;
    property Position: Int64 read GetPos write SetPos;
  end;
```

**Semantics & parsing notes**

- ⚠️ *The GUID is an item of the FIRST bracket* - the bracket right after the
  head and the optional ancestor. That bracket has an attribute group's
  shape (ch.19), and each of its items is read by what it denotes (the
  lookup is two bullets down): an attribute class is an attribute of the
  first member (`interface [TAttr] procedure P;` - no GUID, P has the
  attribute); a TRUE constant of a string type in GUID format is the GUID.
  Any LATER bracket is an attribute group, a string included: a second
  `['{...}']` is `W1074 Unknown custom attribute` and dropped, and so is a
  GUID written after an attribute group (the interface then has no GUID).
  The syntax alone does not tell a GUID item from an attribute.
- ⚠️ *The GUID is any constant expression of a string type* (dcc64 37.0,
  2026-11-29): a literal, a named constant (`const SID_IFoo = '{...}';` then
  `IFoo = interface [SID_IFoo]`), a qualified one `[U.SID]`, a concatenation
  `['{...-' + '...}']`, `[SID + '']`, a parenthesized `[(SID)]` and
  `[(TBox.K)]` (a record's constant). A string not in GUID format is `E2204
  Improper GUID syntax`. A TYPED constant is not one, whatever its type:
  `[GT]` with `const GT: TGUID = '{...}'` and `[TS]` with `const TS: string
  = '{...}'` are `W1074 Unknown custom attribute`, the item is dropped and
  the interface has no GUID (`E2232` where one is needed).
- ⚠️ *Its names are looked up AROUND the type, not in it* (dcc64 37.0,
  2026-10-12): with a unit `const S = '{...}'` and `IFoo = interface
  [S] function S: Integer; end`, the GUID is the constant's - the
  interface's own member `S` does not hide it - and an unknown name is
  `E2003` (`[NoSuchX]`).
- ⚠️ *A name there is looked up as an attribute's* (dcc64 37.0,
  2026-10-14): `[X]` and `[U.X]` take the
  `XAttribute` suffix first, through the whole search order (§19.3.2), the
  bare `X` only when that finds nothing, and what is found decides:
  - an attribute class - the first member's attribute, no GUID: `[Mark]`,
    `[MarkAttribute]`, `[U.Mk]` (U's MkAttribute). The suffix wins over a
    nearer constant: with `const S = '{...}'` and `SAttribute` in one unit
    `[S]` is the attribute, and so is `[Q]` with a local `const Q` and a used
    unit's `QAttribute`;
  - a true constant - the GUID (`[S]`, `[U.SID]`); a non-string one is
    `E2010 Incompatible types: 'Integer' and 'AnsiString'`;
  - another type - `E2010 Incompatible types: 'TBox' and
    'TCustomAttribute'`, and only the first segment decides, as in an
    attribute: `[TBox.K]` is that E2010 while `[(TBox.K)]` is the GUID;
  - a typed constant or a variable - `W1074`, dropped, no GUID (`[GT]`,
    `[System.SysUtils.EmptyStr]`);
  - nothing - `E2003`, and so for a name in a longer expression:
    `[Unknown1 + 1]` is E2003 and E2026, where an attribute group drops the
    same text with W1074 (§19.3.2).

  The items of a comma list are judged one by one, and a constant after a
  dropped item is still the GUID: `[GT, S]` is W1074 for GT and S's GUID,
  after an ancestor too (`interface(I7) [GT, S]`); `[Mark, S]` compiles,
  Mark the attribute. The GUID ends the list: a comma after it is `E2029
  ',' or ']' expected but ',' found` (`[S, GT]`, `[S, S2]`, `[S, Mark]`,
  `['{...}', 'x']`).
  A variable is dropped like a typed constant (`[GV]`, W1074 `'GV'`), and
  a true constant in a LATER bracket is an attribute's name like any other:
  `[GT] [S]` is W1074 `'GT'` and W1074 `'S'`, and the interface has no GUID
  (`E2232` for `as`). dcc64 37.0, 2026-11-13.
- Interfaces have **no fields, no visibility sections, no method bodies**. All
  members are implicitly public. Properties list only accessor method names
  (14.5.2).
  A visibility word is `E2210 'private' directive not allowed in in interface
  type` (sic), a field `E2209 Field declarations not allowed in interface
  type`. dcc64 37.0, 2026-10-30. E2210 holds for a dispinterface too (dcc64
  37.0, 2026-11-29).
- ⚠️ *The body takes procedures, functions and properties, and nothing else*
  (dcc64 37.0, 2026-11-29): a `class procedure`, a `constructor` or
  `destructor`, a `const` or a `type` section is `E2029 'END' expected but
  'CLASS' found` (`'CONSTRUCTOR'`, `'CONST'`, `'TYPE'`). A method takes a
  calling convention, `overload`, `deprecated` and `platform`; a binding
  directive is `E2070 Unknown directive: 'virtual'` (`dynamic`, `abstract`,
  `static`, `reintroduce` alike), and `inline` is `E2029 'END' expected but
  'INLINE' found`. A generic method is E2535 (16.2.1).
- *The ancestor is an interface:* `interface(TObject)` is `E2205 Interface
  type required` (dcc64 37.0, 2026-11-29).
- ⚠️ *What needs the GUID:* `Intf as INoGuid` and `Supports(X, INoGuid)` are
  `E2232 Interface 'INoGuid' has no interface identification` - a GUID-less
  interface can be reached only statically (assignment from an implementing
  class or a descendant interface) or by a hard cast `INoGuid(I)`, which
  compiles. dcc64 37.0, 2026-10-30.
- ⚠️ *An interface TYPE NAME as a value is its GUID:* `Supports(X, IFoo)`
  passes IFoo to `const IID: TGUID`. It converts to TGUID and, through it,
  to a record whose `Implicit` takes a TGUID - to nothing else, not to the
  interface type itself or IInterface (an interface VARIABLE converts to
  neither TGUID nor such a record). The name of an interface without a GUID
  is `E2232` in every argument position, even where the overload set offers
  a TObject or a Pointer parameter (the ranking is 6.3.1). The routine
  need not be declared: `Supports(O, INoGuid)` with no SysUtils in `uses`
  is `E2003 Undeclared identifier: 'Supports'` AND the E2232 - the
  argument is read as a value whatever the head is. dcc64 37.0, 2026-11-06.
- ⚠️ *A generic interface's GUID is shared by all its instances.* With
  `IGen<T> = interface ['{...}']`, `IGen<Integer>` and `IGen<string>` are
  two types (16.3.1) with ONE GUID, and `as`, `Supports` and
  `QueryInterface` answer for the GUID, not for the type arguments: on an
  object of `class(TInterfacedObject, IGen<string>)`, `Supports(S,
  IGen<Integer>, GI)` is True and `S as IGen<Integer>` succeeds. dcc64
  37.0, 2026-11-29.
- Default ancestor of an `interface` is `IInterface` (≡ `IUnknown`); a
  `dispinterface` has `IDispatch` instead (14.1.2).
- *AST:* `InterfaceType { ancestor, guid?, members[] }`.

### 14.1.2 `dispinterface` (COM automation)

| | |
|---|---|
| **Introduced** | Delphi 3 |
| **Deprecated** | - (COM-specific) |
| **Status** | 🧪 Platform-specific (Windows/COM) |

A dispatch interface for OLE Automation; members are dispatched by `dispid`.

**Grammar**

```ebnf
DispInterfaceType = "dispinterface" IntfBracket { DispMember } "end" ;
DispMember        = MethodHead ";" [ "dispid" ConstExpr ";" ]
                  | PropertyDecl ;                 (* with DispSpec, ch.13 umbrella *)
```

**Example**

```pascal
type
  IDocEvents = dispinterface
    ['{4F2E9A10-1234-5678-9ABC-DEF012345604}']
    procedure Changed; dispid 1;
    property Count: Integer readonly dispid 2;
  end;
```

**Semantics & parsing notes**

- `dispinterface` is a **reserved word**. Members carry `dispid ConstExpr`
  directives. Windows/COM only. A property's specifiers are `readonly`,
  `writeonly` and `dispid`, in that order (13 grammar umbrella).
- ⚠️ *What the declaration requires and refuses* (dcc64 37.0, 2026-11-29):
  - the GUID is mandatory: without it `E2229 A dispinterface type requires
    an interface identification`;
  - `dispid` is optional, on a method and on a property, and two members
    may carry the same value;
  - a method takes no other directive: `procedure P; stdcall; dispid 1;` and
    `procedure P; dispid 1; stdcall;` are `E2230 Methods of dispinterface
    types cannot specify directives`;
  - a parameter or result type must be an automation type: a record or a
    class is `E2176 Illegal type in OLE automation section: 'TRec'`
    (`'TObject'`);
  - it is no interface for a class or an interface to build on: a class
    listing it (`class(TInterfacedObject, IDisp)`) and `interface(IDisp)`
    are `E2205 Interface type required`;
  - a use of its name is `W1002 Symbol 'IDisp' is specific to a platform`.

  How a call through a dispinterface value is checked is 4.11.3.
- ⚠️ *Its implicit ancestor is `IDispatch`, and it can name no other:*
  `dispinterface(IDispatch)` is `E2228 A dispinterface type cannot have an
  ancestor interface`, yet its members include System's `IDispatch`'s and so
  `IInterface`'s - `D.GetTypeInfoCount(I)`, `D.GetIDsOfNames(...)` and
  `D._AddRef` compile on `D: IDisp` with only `procedure Bar; dispid 2;`
  declared, while `D.NoSuchMember` is `E2003`. A member lookup on a
  dispinterface climbs to System.IDispatch (11.1.1, "the implicit root is
  System's declaration"). dcc64 37.0, 2026-10-31.

---

## 14.2 Implementing interfaces

### 14.2.1 Classes implementing interfaces

| | |
|---|---|
| **Introduced** | Delphi 3 |
| **Deprecated** | - |
| **Status** | ✅ Current |

A class lists implemented interfaces after its ancestor and provides matching
methods.

**Example**

```pascal
type
  TFileReader = class(TInterfacedObject, IReader)
    function Read(out B: TBytes): Integer;
    // ...
  end;
```

**Semantics & parsing notes**

- ⚠️ *Multiple interfaces, one class ancestor:* the parenthesised list is
  `( ClassAncestor, IFace1, IFace2, … )` - this is how Object Pascal gets
  "multiple inheritance of interface". Each interface method is matched to a
  method of the class (next bullet).
- Implementing class usually descends from `TInterfacedObject` (provides
  ref-counted `IInterface`).
- ⚠️ *How a method is matched* (dcc64 37.0, 2026-10-30): an interface method
  is implemented by the class's method of the same name whose parameter
  types and modes, result type, routine kind and calling convention are
  the interface method's - `procedure B(S: string)` does not implement
  `B(const S: string)`. Visibility does not matter (a `strict private` method
  implements, and runs through the interface); a public method INHERITED from
  an ancestor that lists no interface counts. Any
  interface method left unmatched is `E2291 Missing implementation of
  interface method IFoo.A`, one error per method, reported at the class.
  - *What is compared and what is not* (dcc64 37.0, 2026-11-29): the
    calling convention counts - the interface's `procedure S; stdcall;`
    against the class's `procedure S;` is E2291 - and so does the result
    type (`function A(X: Integer): Int64` does not implement `function A(X:
    Integer): Integer`). Parameter NAMES do not count, nor which alias
    spells a type (`A(Y: TMyInt): LongInt` with `TMyInt = Integer`
    implements `A(X: Integer): Integer`), nor a default value (`A(X:
    Integer = 5)`). Among the class's overloads of the name the one with
    the matching signature is taken.
  - *What counts as an implementation* (dcc64 37.0, 2026-11-21): every
    method of every listed interface AND of
    its ancestor interfaces - listing `IDer = interface(IBase)` asks for
    `IBase.A` too, and `class(TObject, IBase)` asks for IInterface's
    `QueryInterface`, `_AddRef` and `_Release`, three errors. A method of a
    class helper for the class implements (`TH = class helper for T7
    procedure A; end` makes `T7 = class(TInterfacedObject, IBase)` legal);
    an abstract method implements; a `class` method, a field of the name and
    a class declared `class abstract` with no method do not. The message
    names the interface that declares the method, a listed one as the list
    writes it: `IGen<Integer>.G`, `IBase.A` for a method of IDer's
    ancestor.
  - *The mapping is fixed per class that LISTS the interface.* With
    `TBase = class(TInterfacedObject, IFoo)` and a non-virtual `A`, a
    descendant declaring its own `A` but not listing IFoo still answers
    `TBase.A` through the interface; `TRelist = class(TBase, IFoo)` with its
    own `A` answers `TRelist.A`. Re-listing re-runs the matching.
- ⚠️ *An interface's ANCESTOR is not implemented unless it is listed too.*
  With `IDer = interface(IBase)` and `TOnlyDer = class(TInterfacedObject,
  IDer)`, a `TOnlyDer` value is not assignable to `IBase` (`E2010
  Incompatible types: 'IBase' and 'TOnlyDer'`), and at run time
  `Supports(D, IBase)` is False and `D as IBase` raises `EIntfCastError` even
  though `D: IDer` assigns statically to an `IBase` (interface to ancestor
  interface needs no QueryInterface). Listing `IDer, IBase` makes all three
  work. dcc64 37.0, 2026-10-30.
  - *The lists of the ANCESTOR classes count:* a class reaches every
    interface its own list or any ancestor class's list names, through any
    number of classes that list nothing (`T3 = class(T2)` with `T2 =
    class(T1, IX)` and `T1 = class(TInterfacedObject, IB)` passes to IX, IB
    and TInterfacedObject's IInterface); a class whose chain lists no
    IInterface - `class(TObject, IA)` with its own `QueryInterface`,
    `_AddRef`, `_Release` - does not pass to IInterface (E2250 for a lone
    `F(IInterface)`), though IA descends from it. An `implements`
    delegation (14.4.1) is still a listed interface. The first item of the
    list must be a class (`class(IA)` is `E2021 Class type required`).
    How these conversions rank against a class ancestor, Pointer, Variant
    and each other is 6.3.1. dcc64 37.0, 2026-11-06.
- *AST:* `interfaces[]` on the `ClassType`.

### 14.2.2 Method resolution clauses

| | |
|---|---|
| **Introduced** | Delphi 3 |
| **Deprecated** | - |
| **Status** | ✅ Current |

Maps an interface method to a differently-named class method, resolving name
clashes between multiple interfaces.

**Grammar**

```ebnf
MethodResolution = ( "procedure" | "function" )
                   Ident [ GenericArgs ]           (* the interface, with its type arguments *)
                   "." Ident                       (* the interface's method *)
                   "=" Ident ";" ;                 (* the class's method: no qualifier,
                                                      no type arguments *)
```

**Example**

```pascal
type
  TFoo = class(TInterfacedObject, IReader, IWriter)
    function IReader.Read = ReadImpl;
    function IWriter.Read = WriteRead;   // resolve clashing 'Read'
  end;
```

**Semantics & parsing notes**

- The `IFace.Method = ClassMethod` form appears in the class member list - parse it
  distinctly from a normal method declaration (it has `=` and dotted LHS).
- ⚠️ *Generic interface on the LHS:* the interface name may carry **type
  arguments** - dcc-verified in the RTL: `function IEnumerable<string>.
  GetEnumerator = GetEnumeratorStr;` (System.IOUtils), `IEnumerable<T>` variants
  (System.JSON). The `<...>` here is a type-argument REFERENCE to the implemented
  interface - it declares no type parameters, unlike the `<T>` of a qualified
  method implementation header (`TList<T>.Add` in 16 §16.3).
  The interface name is matched WITH its argument count, arity being part of
  the identity (16.1.2): beside `IGen = interface function GetA: Integer;
  end` and `IGen<T> = interface(IGen) function GetT: T; end`, `function
  IGen<Integer>.GetT = DoGetT;` names the generic one, `function IGen.GetA =
  DoGetA;` the plain one.
- *The interface method is a member of that interface, inherited ones
  included*: `function IFoo.GetB = DoGetB;` with GetB declared in IFoo's
  ancestor IBase, and `function IFoo._AddRef = MyAddRef;` (IInterface's), are
  valid - and the interface may live in another unit than the class. dcc32 /
  dcc64 37.0, 2026-10-13.
  The interface must be in the class's OWN interface list: `procedure
  IBar.B = A1;` in a class listing only IFoo is `E2003 Undeclared
  identifier: 'IBar'` although IBar is a declared type - and so is
  `procedure IFoo.A = X;` in a descendant of a class that lists IFoo, when
  the descendant does not list it again; an interface method that does not
  exist is `E2003` on its name (`IFoo.Zzz`). dcc64 37.0, 2026-10-30. An ANCESTOR
  of a listed interface is not in the list either: `procedure IBase.A = X;`
  in `class(TInterfacedObject, IDer)` is `E2003 Undeclared identifier:
  'IBase'`. A clause in error maps nothing - the method is still due, E2291
  beside the E2003 (dcc64 37.0, 2026-11-21).
- ⚠️ *The right side names a method of the class, found BY SIGNATURE* (dcc64
  37.0, 2026-11-29):
  - the target is the class's method of that name that matches the
    interface method as 14.2.1 matches: with two `A2` overloads `function
    IFoo.A = A2;` binds the one of `IFoo.A`'s signature, and the clause wins
    over a method `A` of the class; with only `A2(X: string)` declared the
    clause is `E2003 Undeclared identifier: 'A2'`, although `A2` is a
    member;
  - the clause's `procedure` / `function` word is the interface method's:
    `procedure IFoo.A = A2;` for a function `A` is `E2211 Declaration of 'A'
    differs from declaration in interface 'IFoo'`;
  - the name is a plain identifier: `= TFoo.A2` is E2211 and `=
    A2<Integer>` is `E2029 ';' expected but '<' found`;
  - an interface the class delegates by `implements` (14.4.1) takes no
    clause: `E2264 Cannot have method resolutions for interface 'IFoo'`,
    reported at the clause and at the property.
- ⚠️ *The class-method name is NOT always checked* (dcc-probed, dcc32 37.0,
  2026-09-16; UNDOCUMENTED): when an inherited member already satisfies the
  interface method AND that member is declared in an ancestor class which
  itself declares an interface list - any interface, related or not -
  `function IFoo.GetX = NoSuchMethod;` compiles and the clause is silently
  ignored (the inherited method answers the interface call; a real target in
  the same position IS honoured). Plain classes between that ancestor and the
  declaring class do not matter. The same clause is `E2003 Undeclared
  identifier` when the satisfying member is declared in an interface-less
  ancestor (even with an interface-declaring class further up), or when
  nothing implements the method.

---

## 14.3 Reference counting & lifetime

### 14.3.1 `IInterface` reference counting

| | |
|---|---|
| **Introduced** | Delphi 3 |
| **Deprecated** | - |
| **Status** | ✅ Current |

Interface references are **managed**: assignment calls `_AddRef`/`_Release`; the
object self-destructs when the count hits zero (when implemented via
`TInterfacedObject`).

**Semantics & parsing notes**

- ⚠️ *Mixing object and interface references to the same instance is dangerous* -
  the ref count can drop to zero while an object reference still exists.
- Interface variables are auto-released at scope exit (compiler inserts
  `_Release`).
- ⚠️ *Reference counting is per-class, not a fixed language guarantee* -
  `_AddRef`/`_Release` are ordinary (virtual) methods, so a class's ancestor
  decides whether they count anything at all. `TNoRefCountObject`
  (`System.SysUtils`, Delphi 11 - the older name `TSingletonImplementation`,
  `System.Generics.Defaults`, is now just an alias for the same code) implements
  `IInterface` with `_AddRef`/`_Release` that do nothing and return `-1`.
  `TComponent` does the same, because it already has its own ownership-based
  memory model. (dcc-verified, dcc32 37.0: a `TComponent`-descended class
  implementing a custom interface, assigned to an interface variable that then
  goes out of scope/is set to `nil`, is **not** destroyed - `ClassName` is still
  readable on it afterward and it must be freed manually; a `TInterfacedObject`-
  descended equivalent under the identical test IS destroyed at that point.) So
  "reachable only through an interface
  variable" does not imply "will be freed by refcounting" - it depends on which
  `_AddRef`/`_Release` the object's ancestor chain provides.
- Detailed model → [ch.20 §20.4.1](20-memory-management.md).

### 14.3.2 Weak & unsafe interface references

| | |
|---|---|
| **Introduced** | `[weak]`/`[unsafe]` Delphi XE4 (mobile ARC); **all compilers 10.1 Berlin** |
| **Deprecated** | - |
| **Status** | ✅ Current |

`[weak]` and `[unsafe]` attributes mark interface fields that do not
participate in (strong) reference counting - breaking reference cycles. (On
object references they mattered only under mobile ARC, XE4 - 10.3; see below.)

**Example**

```pascal
type
  TNode = class(TInterfacedObject, INode)
    [weak] FParent: INode;     // does not keep parent alive
  end;
```

**Semantics & parsing notes**

- ⚠️ These are **attributes** (`[weak]`/`[unsafe]`, ch.19 syntax) applied to a
  field, not directives. On an INTERFACE field `[weak]` nils the reference when
  the target dies and is thread-safe; `[unsafe]` is a raw non-counted reference
  (faster, dangling-risk). On an OBJECT reference `[weak]` zeroing existed only
  under mobile ARC (XE4 - 10.3, removed in 10.4 Sydney, §20.5.1). Every
  current compiler, the mobile ones included, accepts `[weak]` there but does
  nothing with it: the field is not zeroed when the object is freed (`W.O =
  nil` is FALSE after `O.Free`). The full rules - placement,
  `E2584`, `HasWeakRef` - are owned by §20.6.1. dcc64 37.0, 2026-10-30.
- The parser treats them as attributes on the field; the semantic layer changes
  ref-count codegen.

---

## 14.4 Delegation with `implements`

### 14.4.1 The `implements` directive

| | |
|---|---|
| **Introduced** | Delphi 3/4 |
| **Deprecated** | - |
| **Status** | ✅ Current |

A property can delegate an entire interface's implementation to an inner object
or interface field.

**Grammar**

```ebnf
ImplementsClause = "implements" TypeRef { "," TypeRef } ;   (* in PropertyDecl, ch.13 umbrella *)
```

**Example**

```pascal
type
  TOuter = class(TInterfacedObject, IReader)
  private
    FInner: IReader;
    property Inner: IReader read FInner implements IReader;  // delegate
  end;
```

**Semantics & parsing notes**

- `implements IFace` on a property means the property's value supplies that
  interface's methods - the class need not reimplement them. `implements` is a
  **directive** (B.4.2).
- ⚠️ *The delegate's usual base class is `TAggregatedObject`* (`System.pas`),
  not `TInterfacedObject` - it is purpose-built for this role and has a
  different reference-count/query story: its `_AddRef`/`_Release` do not count
  anything of its own, and its `QueryInterface` reflects to a
  `[Unsafe]`-referenced `Controller: IInterface`, supplied via its
  `constructor Create(const Controller: IInterface)` - because, per its own
  doc comment in `System.pas`, an aggregated object "must have the same
  lifetime as their controller." (dcc-verified, dcc32 37.0: an outer
  `TInterfacedObject`-descended class constructs its delegate as
  `TJumperImpl.Create(Self)` - `Self` satisfies the required `Controller`
  parameter; calling a method of the delegated interface through the outer
  object's interface property correctly runs the delegate's code, and
  `(OuterIntf as TObject) = Outer` - the interface obtained from the OUTER
  class resolves back to the outer object, not the aggregate.) Consistent with
  having no ref-count of its own, the outer class still frees the delegate
  itself in its destructor through a plain object field (never an interface
  field for the delegate).
- ⚠️ *What an `implements` property must be* (dcc64 37.0, 2026-10-30): the
  interface must be in the class's list (`E2265 Interface 'IBar' not
  mentioned in interface list`); the property must be readable (`write`
  only: `E2261 Implements clause only allowed for readable property`); an
  interface-typed property must be of that interface or a descendant of it
  (`property P1: IBar read FB implements IFoo`: `E2010 Incompatible types:
  'IBar' and 'IFoo'` - the property's type first; `P: IDer ... implements
  IBase` with IDer descending from IBase compiles); one interface takes one
  `implements` (`E2257 Duplicate implements clause for interface 'IFoo'`).
  The clause takes a comma list, and an item may be an instance of a
  generic interface: `property Inner: TInner read FI implements
  IGen<Integer>, IFoo;` delegates both. The property is a plain instance
  property of a class or interface type: an array property or one of
  another type (`property N: Integer read FN implements IFoo`) is `E2259
  Implements clause only allowed for properties of class or interface
  type`, a `class property` is `E1030 Invalid compiler directive:
  'implements'`, and an interface's own property is `E2258 Implements
  clause only allowed within class types`. `write` beside `read` is
  allowed. dcc64 37.0, 2026-11-29.
  The E2010 of `property P2: IFoo read FB implements IFoo` with `FB: IBar`
  is the READER's, not the clause's: the field does not fit the `IFoo`
  property (`'IFoo' and 'IBar'`). Which errors still delegate (dcc64 37.0,
  2026-11-21): a reader of the wrong type and a
  duplicate do - the interface counts as implemented, no E2291; a
  property type of another interface does not, and an E2261 clause undoes
  the delegation of its interface even after a good clause - E2291 for
  every method of it. A CLASS-typed property need not implement the
  interface: `property P: TPlain read FP implements IFoo` with `TPlain =
  class procedure A; end` (no interface list) compiles, and `F.A` runs
  `TPlain.A` - the methods are matched by name in the property's class.
- ⚠️ *Class-typed and interface-typed delegation differ when the outer class
  has a method of its own* (same date): with IFoo = `A`, `B` and the
  outer class declaring `B`, delegation through a CLASS-typed property
  (`Inner: TInner ... implements IFoo`) answers `F.B` with the OUTER `B` and
  `F.A` with the delegate's - the outer class's own methods win, the delegate
  fills the rest; through an INTERFACE-typed property (`Inner: IFoo ...
  implements IFoo`) every call goes to the delegate and the outer `B` is
  ignored. The outer method wins by its NAME alone: a method resolution
  clause for a delegated interface is E2264 (14.2.2).
- *AST:* `PropertyDecl { …, implements: [IFace] }`.

---

## 14.5 Interface properties & polymorphism

### 14.5.1 Interface references as polymorphic handles

| | |
|---|---|
| **Introduced** | Delphi 3 |
| **Deprecated** | - |
| **Status** | ✅ Current |

Any class implementing an interface can be referenced through it; `as`/`is` work
across interface and class types (via `QueryInterface`).

**Semantics & parsing notes**

- `Obj as IFace` performs `QueryInterface` (may raise); `Supports(Obj, IFace)`
  (RTL) is the non-raising test.
- ⚠️ *`is` never takes an INTERFACE on its right* - only a class (the
  object/interface-to-object forms, next bullet) - given `F: IFoo` backed by an
  object that also implements `IBar`, `F is IBar` is a **compile-time error**,
  not a runtime `False` (dcc-verified, dcc32 37.0: `E2015 Operator not
  applicable to this operand type`). The same holds with an OBJECT on the
  left: `X is IG` is E2015 for `X: TImplG` whose class lists IG, and for a
  `TInterfacedObject` or `TObject` variable alike (dcc64 37.0, 2026-10-30).
  The test is
  `Supports(X, IG)`.
  `Obj as IG` compiles only when `Obj`'s STATIC class implements some
  interface (it then has `QueryInterface`): `IO as IG` with `IO:
  TInterfacedObject` and `C as IG` with `C: TComponent` compile, while a
  `TObject` variable or a class with no interface in its chain is E2015.
  `as` a GUID-less interface is E2232 only where it
  needs that query: a class that lists the interface converts statically
  (`Self as IAsyncResult` in System.Net.Socket, IAsyncResult having no
  GUID), and so does a `reference to` value cast to the interface it is
  (`TComparison<T>(...) as IComparer<T>` in System.Devices); from another
  interface it is E2232 (`I as INoGuid`). dcc64 37.0, 2026-11-21.
  `F as IBar`, by contrast, DOES work
  interface-to-interface - it compiles and performs `QueryInterface` under the
  hood (dcc-verified: `(F as IBar).Bar` runs correctly), and so does
  `Supports(F, IBar, B)`, the RTL's recommended non-raising equivalent
  (dcc-verified). So `is` is refused whenever its right operand is an
  interface type, while `as` (and `Supports`) are allowed for the identical
  pair.
- ⚠️ *Interface references cast back to their underlying object* - for an
  interface backed by a genuine Object-Pascal object (never a COM server, which
  has no such object to recover), all three reverse-cast forms work and refer
  to the SAME object: `IntfVar is TMyClass`, `IntfVar as TMyClass` (raises on
  failure), and the hard cast `TMyClass(IntfVar)` (yields `nil` on failure).
  (dcc-verified, dcc32 37.0: pointer-identity check `TTestImpl(Intf) = Original`
  where `Original := TObject(Intf)`; a method that exists only on the concrete
  class, not the interface, is reachable through both `TTestImpl(Intf)` and
  `Intf as TTestImpl`.) The target need not be the object's exact runtime
  class - casting to a BASE class of the actual class also succeeds, following
  ordinary class-compatibility rules (dcc-verified: `TTestBase(Intf)` succeeds
  where `TTestBase` is an ancestor of the actual `TTestImpl`, and
  `AsBase is TTestImpl` is `True` on the result).
- ⚠️ *A hard cast TO an interface type never queries* (dcc64 37.0,
  2026-11-29):
  - interface to interface, `IBar(F)`: the reference is reinterpreted, with
    no `QueryInterface` and no GUID needed. With `F: IFoo` on an object
    implementing both, `IBar(F).BarM` RUNS `FooM` - the method in the same
    slot of the other interface - where `(F as IBar).BarM` runs `BarM`;
  - object to interface, `IBar(O)`: the conversion an assignment makes,
    legal only when O's static class implements the interface (14.2.1);
    otherwise `E2010 Incompatible types: 'IBar' and 'TOnlyFoo'`, for a class
    listing another interface and for one listing none.
- *The conversions side by side* (QI = asked at run time by the target's
  GUID - `E2232` when it has none; the rules are the bullets above):

  | from -> to | assignment | hard cast `T(X)` | `X as T` | `X is T` | `Supports(X, T)` |
  |---|---|---|---|---|---|
  | object -> interface | static; the class must implement it, else E2010 | as assignment | static when the class implements it; else QI, and E2015 when the static class implements no interface | E2015 | QI |
  | interface -> interface | static; to itself or an ancestor, else E2010 | reinterpreted, no check | QI | E2015 | QI |
  | interface -> class | E2010 | the object, or `nil` | the object, or an exception | tested | - |
- Interface properties expose only accessor names (no storage), resolved on the
  implementing object (14.5.2).

### 14.5.2 Interface properties

| | |
|---|---|
| **Introduced** | Delphi 3 |
| **Deprecated** | - |
| **Status** | ✅ Current |

A property of an interface names accessor METHODS of the interface; it has
no storage and adds no slot of its own.

**Grammar**

```ebnf
IntfPropertyDecl = "property" Ident [ PropArray ] ":" TypeRef
                   [ "read" Ident ] [ "write" Ident ] ";"
                   [ "default" ";" ] ;             (* default array property, 13.1.4 *)
```

**Example**

```pascal
type
  IItems = interface
    function GetItem(I: Integer): string;
    procedure SetItem(I: Integer; const V: string);
    property Items[I: Integer]: string read GetItem write SetItem; default;
  end;
```

**Semantics & parsing notes**

- *An accessor is a method of the interface or of an ancestor interface,
  declared above the property:* a name that is neither, or a method
  declared below it, is `E2168 Field or method identifier expected`; an
  inherited accessor is found. A read-only, a write-only and a read / write
  property compile, and so does an array property marked `default`.
- *No other specifier:* `stored`, `index` and a `default` value are `E2207
  'stored' clause not allowed in interface type` (`'index' clause`,
  `'default' clause`), `implements` is `E2258 Implements clause only
  allowed within class types`.
- *The type is required:* a redeclaration without one, `property X;` in a
  descendant interface, is `E2206 Property overrides not allowed in
  interface type`.
- A property of a `dispinterface` is another form: no accessors, `readonly`
  / `writeonly` / `dispid` (14.1.2).
- An attribute group may precede a property, as a method (19.3.2).
- dcc64 37.0, 2026-11-29.
- *AST:* `PropertyDecl` among the `InterfaceType`'s `members[]`.
