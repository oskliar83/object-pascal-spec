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
                    (* DispInterfaceType, DispMember: 14.1.2 *)
IntfBracket       = "[" BracketItem { "," BracketItem } "]" ;
BracketItem       = ConstExpr                      (* a string constant in GUID format: the GUID *)
                  | Attribute ;                    (* 19.3.2; which one an item is, is decided
                                                      by what its name denotes, 14.1.1 *)
InterfaceMember   = { AttributeGroup }
                    ( MethodHead ";" [ "library" ";" ]
                        { IntfMethodDirective ";" }
                    | IntfPropertyDecl ) ;         (* 14.5.2: read / write only;
                                                      MethodHead: ch.11's, a procedure
                                                      or a function only, 14.1.1 *)
IntfMethodDirective = CallConv | "overload" | "noreturn" | "dispid" ConstExpr
                    | "deprecated" [ StringLiteral ] | "platform"
                    | "experimental" ;             (* no binding directive; the hint
                                                      "library" only first, 14.1.1 *)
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

- ⚠️ *The GUID is an item of the FIRST bracket* - the bracket right after
  the head and the optional ancestor. That bracket has an attribute
  group's shape (ch.19): the syntax alone does not tell a GUID item from
  an attribute, and each item is read by what it DENOTES (dcc64 37.0,
  2026-11-29 and 2026-12-20).
  1. *An item that starts with a name is looked up as an attribute's name
     is* (19.3.4): `[X]` and `[U.X]` take the `XAttribute` suffix first,
     through the whole search order, the bare `X` only when that finds
     nothing. The suffix wins over a nearer constant: with `const S =
     '{...}'` and `SAttribute` in one unit `[S]` is the attribute, and so
     is `[Q]` with a local `const Q` and a used unit's `QAttribute`. The
     names are looked up AROUND the type, not in it: with a unit `const S
     = '{...}'` and `IFoo = interface [S] function S: Integer; end`, the
     GUID is the constant's - the interface's own member `S` does not
     hide it.
  2. *What the item is* - the table of 19.3.4 with one change: what an
     attribute group drops with W1074 as a true constant, an expression
     or an undeclared name is here an ordinary constant expression, and
     its value must be a string in GUID format.

     | The item | is |
     |---|---|
     | a name that finds an attribute class | an attribute of the first member, and no GUID: `interface [TAttr] procedure P;` (P has the attribute), `[Mark]`, `[MarkAttribute]`, `[U.Mk]` (U's MkAttribute). Its arguments are checked (`[Mark(1)]` for a class with no constructor of its own: E2034, 19.3.5); with no member after it, `interface [Tag] end` is `E2289 Unresolved custom attribute: TagAttribute` at the `end`, as any group nothing takes (19.3.6; dcc64 37.0, 2026-12-18) |
     | a name that finds another type | `E2010 Incompatible types: 'TBox' and 'TCustomAttribute'` (`[Integer]`); only the first segment decides, as in an attribute: `[TBox.K]` is that E2010 while `[(TBox.K)]` is the GUID |
     | a name that finds a TYPED constant, a variable or a routine, whatever its type | `W1074 Unknown custom attribute: 'GV'`, the item is dropped and gives no GUID: `[GT]` with `const GT: TGUID = '{...}'`, `[TS]` with `const TS: string = '{...}'`, `[System.SysUtils.EmptyStr]`, a variable `[GV]`, a function `[Fn]` |
     | anything else: a true constant's name, a literal, an expression, an undeclared name | a constant expression, with its errors as anywhere: `[NoSuchX]` and `[(Undeclared)]` are E2003, `[Unknown1 + 1]` E2003 and E2026, `[S[1]]` E2026, `['abc' + 1]` the operator's `E2010 Incompatible types: 'string' and 'Integer'` - where an attribute group drops the same text with W1074 (19.3.7) |

     - *A string value is the GUID:* a literal, a named constant (`const
       SID_IFoo = '{...}';` then `IFoo = interface [SID_IFoo]`), a
       qualified one `[U.SID]`, a concatenation `['{...-' + '...}']`,
       `[SID + '']`, a parenthesized `[(SID)]` and `[(TBox.K)]` (a
       record's constant). A string not in GUID format is `E2204
       Improper GUID syntax` - the form is 8-4-4-4-12 hexadecimal digits,
       the braces optional (`['00000000-0000-0000-0000-000000000001']`
       compiles, `['{1234}']` is E2204; dcc64 37.0, 2026-12-16).
     - *A value of another type* is `E2010 Incompatible types: 'Integer'
       and 'AnsiString'`, the value's type named first: `[K]` for `K =
       5`, `K = 300` or `K = -1`, `[1 + 2]`, `[-5]` and `[C + 1]`
       'Integer', `K = Byte(5)` 'Byte', `K = 5000000000` 'Int64', `K =
       True` and `[True]` 'Boolean', an enumeration's value its type,
       `[nil]` 'Pointer', `[1.5]` 'Double' and `[K]` for `K = 1.5`
       'Comp'; and `K = 3000000000` 'Integer' too, though a Cardinal
       elsewhere (dcc64 37.0, 2026-12-18 and 2026-12-20).
     - *A reserved word is no item:* `[string]` is `E2029 '(' expected
       but ']' found` (dcc64 37.0, 2026-12-20).
  3. *The items of a comma list are judged one by one, and the GUID ends
     the list.* A constant after a dropped item is still the GUID: `[GT,
     S]` is W1074 for GT and S's GUID, after an ancestor too
     (`interface(I7) [GT, S]`); `[Mark, S]` compiles, Mark the attribute.
     A comma after the GUID is `E2029 ',' or ']' expected but ',' found`
     (`[S, GT]`, `[S, S2]`, `[S, Mark]`, `['{...}', 'x']`).
  4. *Any LATER bracket is an attribute group*, a string or a true
     constant in it included: a second `['{...}']` is W1074 and dropped,
     and so is a GUID written after an attribute group; `[GT] [S]` is
     W1074 `'GT'` and W1074 `'S'`. The interface then has no GUID (`E2232`
     where one is needed).
  5. *An empty first bracket* (`IFoo = interface [] ...`) is `E2029
     Expression expected but ']' found` (dcc64 37.0, 2026-12-15).
- ⚠️ *What the body takes* is the interface column of 11.6's table, read
  with its rules 1 and 2: procedures, functions and properties, all
  public, with no body, no field and no section (dcc64 37.0, 2026-10-30,
  2026-11-29 and 2026-12-02).
  - *A reserved word that starts no member ends the type* (rule 1): `class`,
    `constructor`, `destructor`, `const`, `type`, `var`, `class var`,
    `resourcestring` and `inline` are `E2029 'END' expected but 'CLASS'
    found` at the word, and what follows is read at the level outside
    the interface: `class procedure St; static;` is then E2070 for
    `static`, and `constructor Create;` or `class constructor Create;` a
    constructor of no type, `E2003 Undeclared identifier: 'Create'`
    (11.3.1; dcc64 37.0, 2026-12-18). A generic method is E2535 (16.2.1).
  - *A visibility word* is `E2210 'private' directive not allowed in in
    interface type` (sic), in a dispinterface too - but after `strict`,
    which is read as a field's name: `strict private` is the E2209 and
    then `Fatal: E2226 Compilation terminated; too many errors` (11.6);
    *a field* is `E2209
    Field declarations not allowed in interface type` where a member may
    start - at the start of the body or after a property.
  - *After a method's `;` every identifier is read as a directive of
    that method* (rule 2), so a field there is `E2070 Unknown directive:
    'F'` (`procedure P; F: Integer;`) - unless the name is itself a
    directive: `procedure P; stdcall: Integer;` is `E2029 ';' expected
    but ':' found` (dcc64 37.0, 2026-12-01, probe
    g5/c11_vis_interface_strict_name; the directive name 2026-12-02).
  - *The directives a method takes* (dcc64 37.0, 2026-12-20 and
    2026-12-21): a calling convention (`register`, `pascal`, `cdecl`,
    `stdcall`, `safecall`, `winapi`), `overload`, `noreturn`, `dispid N`
    and the hints `deprecated`, `platform` and `experimental` - in any
    order, a word repeated or two conventions included (`overload;
    overload;`, `stdcall; cdecl;`, `noreturn; noreturn;` compile; a
    second `deprecated` is E1030 as anywhere, 2.5.2). The hint `library`
    is taken only as the FIRST directive (`procedure P; library;
    platform;` compiles); after another one the reserved word ends the
    type by rule 1 (`procedure P; platform; library;`: `E2029 'END' expected
    but 'LIBRARY' found`), where a class's method takes it in any place.
    Every other word is `E2070 Unknown directive: 'virtual'`: the binding
    ones (`virtual`, `dynamic`, `abstract`, `static`, `reintroduce`,
    `override`, `final`, `message N`), and `forward`, `external`,
    `export`, `assembler`, `varargs`, `far`, `near`, `local`, `unsafe`,
    `delayed`, `name`, `default`, `nodefault`.
  - Properties list only accessor method names (14.5.2).
- *The ancestor* is one interface; the rule for every kind of type, with
  a type naming itself (`IA = interface(IA)`: E2086) and an ancestor
  declared later, is 12.1.1's. An ancestor of another kind is `E2205
  Interface type required` at it (dcc64 37.0, 2026-11-29) -
  `interface(TObject)`, a record, `Integer`, a dispinterface and a type
  parameter (`IG<T: IFoo> = interface(T)`); a method reference type is an
  interface and may be the ancestor (`IFoo = interface(TRef)` compiles).
  `interface(IA, IB)` is `E2029 ')' expected but ',' found` at the comma
  (several interfaces are a class's, 14.2); `IB = interface(IA);` has no
  short form (11.1.1). dcc64 37.0, 2026-12-02.
- ⚠️ *What needs the GUID:* `Intf as INoGuid` and `Supports(X, INoGuid)` are
  `E2232 Interface 'INoGuid' has no interface identification` - a GUID-less
  interface can be reached only statically (assignment from an implementing
  class or a descendant interface) or by a hard cast `INoGuid(I)`, which
  compiles. dcc64 37.0, 2026-10-30. An interface with an empty body (`INoGuid = interface
  end`) has no GUID of its own either - its ancestor IInterface's is not
  inherited: `Supports(O, INoGuid)` is E2232 (dcc64 37.0, 2026-12-17).
- ⚠️ *An interface TYPE NAME as a value is its GUID:* `Supports(X, IFoo)`
  passes IFoo to `const IID: TGUID`. It converts to TGUID and, through it,
  to a record whose `Implicit` takes a TGUID - to nothing else, not to the
  interface type itself or IInterface (an interface VARIABLE converts to
  neither TGUID nor such a record). The name of an interface without a GUID
  is `E2232` in every argument position, even where the overload set offers
  a TObject or a Pointer parameter (the ranking is 6.3.6). dcc64 37.0,
  2026-11-06.
- ⚠️ *A generic interface's GUID is shared by all its instances.* With
  `IGen<T> = interface ['{...}']`, `IGen<Integer>` and `IGen<string>` are
  two types (16.3.2) with ONE GUID, and `as`, `Supports` and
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
DispInterfaceType = "dispinterface"                (* no ancestor; the GUID is required *)
                      IntfBracket                  (* chapter umbrella *)
                      { DispMember }
                    "end" ;
DispMember        = MethodHead ";" [ "dispid" ConstExpr ";" ]
                  | PropertyDecl ;                 (* its DispSpec clauses alone,
                                                      ch.13 umbrella *)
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
  directives. Windows/COM only. A property takes at most one of `readonly`
  and `writeonly`, then at most one `dispid` (the `DispSpec` of the 13
  grammar umbrella) - and needs none: `property D1: Integer;` compiles,
  and so does an array property marked `default` (`property D6[I:
  Integer]: Integer dispid 6; default;`, then `D[1]`). Reading a
  `writeonly` property is E2130 (13.1.1). dcc64 37.0, 2026-12-20.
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
    (at the type as written - a parameter's, a result's, a property's;
    dcc64 37.0, 2026-12-16)
    (`'TObject'`);
  - it is no interface for a class or an interface to build on: a class
    listing it (`class(TInterfacedObject, IDisp)`) and `interface(IDisp)`
    are `E2205 Interface type required`;
  - a use of its name is `W1002 Symbol 'IDisp' is specific to a platform`.

  Where each stands (dcc64 37.0, 2026-12-02, probed as `IDisp =
  dispinterface ... end` with each member below): E2229 at the token after
  the word `dispinterface` - after its `(...)` when one is written - the
  first member's or the `end`, on whatever line; E2228 at the ancestor list,
  then E2229 as well when the GUID is missing too. E2230 is one per method,
  for any directive but `dispid` - `overload`, `safecall`, `virtual`, a
  hint directive (`deprecated`) - before or after the `dispid`. A property's
  `read` or `write` is `E2231 'read' directive not allowed in dispinterface
  type` (`'write'`), one per property, naming the first written (`read GetX
  write SetX` gives the `'read'` row); the other clauses of a class's
  property are refused too, by the dispinterface column of 13.1.1's table.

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
- ⚠️ *How a method is matched* (dcc64 37.0, 2026-11-29): an interface method
  is implemented by the class's method of the same name whose parameter
  types and modes, result type, routine kind and calling convention are
  the interface method's; among the class's overloads of the name the one
  with that signature is taken. Any interface method left unmatched is
  `E2291 Missing implementation of interface method IFoo.A`, one error per
  method, reported at the class.
  - *Compared:* a parameter's mode (`procedure B(S: string)` does not
    implement `B(const S: string)`), the calling convention (the
    interface's `procedure S; stdcall;` against the class's `procedure S;`
    is E2291) and the result type (`function A(X: Integer): Int64` does
    not implement `function A(X: Integer): Integer`).
  - *Not compared:* parameter NAMES, which alias spells a type (`A(Y:
    TMyInt): LongInt` with `TMyInt = Integer` implements `A(X: Integer):
    Integer`), a default value (`A(X: Integer = 5)`) and visibility (a
    `strict private` method implements, and runs through the interface).
  - *The calling convention by its meaning:* an explicit `register` is the
    default, `winapi` is `stdcall` (both pair), `safecall` against
    `stdcall` is E2291. A `const [ref] X: Integer` is not `const X:
    Integer` (E2291). The class's methods of the name are its own set: a
    method `A(X: string)` NOT marked `overload` hides an ancestor's
    matching `A(X: Integer)` from the matching (E2291), with `overload` the
    ancestor's answers (dcc64 / dcc32 37.0, 2026-12-11). Not for the
    methods of an interface the ANCESTOR class already implements: with
    `IB = interface(IA)`, `TA = class(TInterfacedObject, IA)` and `TB =
    class(TA, IB)`, `TB`'s `S(F: string; X: Integer)` (IB's) leaves `IA.S(X:
    Integer)` to `TA.S` and compiles, while over a `TC` that does not
    implement IA the same class is `E2291 Missing implementation of
    interface method IA.S` (dcc64 37.0, 2026-12-11).
  - ⚠️ *`Integer` and `HRESULT` stand for each other, with a warning.* A
    class method whose signature is the interface method's but for
    `Integer` where the other has `HRESULT` - in the result, in a value,
    `const`, `var` or `out` parameter, in an open array's element, in any
    number of places and either direction - implements it, and the class
    is reported `W1008 Integer and HRESULT interchanged` (`HRESULT_COMPAT`,
    on by default): once for each place interchanged - each parameter and
    the result count alone, so `B(X, Y: Integer; const Z: Integer):
    Integer` against the HRESULT forms is four rows - of each method bound
    so, at the class's line and once more at the line of the token ending
    the type section; the end token carries the rows of EVERY class of the
    section, so two such classes of one section stand twice there (the
    same row repeated, one per class and place - each copy a message of
    its own, listed as often as dcc prints it, 1.3.6; dcc64 and dcc32 37.0,
    2026-12-01). Both under
    the state at that token (a class under `{$WARN HRESULT_COMPAT OFF}` is
    reported when the section's end is past the `ON`). The section is the
    OUTERMOST one for a class nested in a class or a record; a generic
    class - `TD<T> = class(TInterfacedObject, II<T>)` with `A(X: T):
    Integer` against `A(X: T): HRESULT`, or over `II<Integer>`, or over a
    plain interface -, a class nested in a generic type and a generic class
    nested in a plain one are reported at the class's line alone (1.3.6;
    dcc64 and dcc32 37.0, 2026-12-01). `Integer` is the
    type under any of its names (`Longint`, `Int32`, `FixedInt`, an alias;
    `NativeInt` under dcc32, where it is `Integer`, and not under dcc64),
    `HRESULT` likewise (`TMyHR = HRESULT`). Nothing else is interchanged:
    `Cardinal` (`LongWord`), `Int64`, `SmallInt`, `LongBool`, a subrange, an
    enumeration, a distinct `type Integer` or `type HRESULT`, `^HRESULT`
    against `PInteger` and `TArray<HRESULT>` against `TArray<Integer>` are
    E2291. Among the class's overloads of the name the FIRST declared that
    fits - exactly or with the interchange - is the one bound: `A(X:
    Integer)` declared before `A(X: HRESULT)` warns for an interface's
    `A(X: HRESULT)`, the two in the other order do not. An inherited
    method and one named by a resolution clause count alike; a method of
    an ancestor interface is asked of the class that lists the descendant.
    Where the pair differs in something else too - another parameter's
    type, the calling convention - the warning is printed and E2291 with
    it. dcc64 and dcc32 37.0, 2026-11-30.
  - *What is asked for:* every method of every listed interface AND of
    its ancestor interfaces - listing `IDer = interface(IBase)` asks for
    `IBase.A` too, and `class(TObject, IBase)` asks for IInterface's
    `QueryInterface`, `_AddRef` and `_Release`, three errors. The message
    names the interface that declares the method, a listed one as the list
    writes it: `IGen<Integer>.G`, `IBase.A` for a method of IDer's
    ancestor.
  - *What answers:* a method of the class, a method INHERITED from an
    ancestor that lists no interface and that the class can SEE - `public`,
    `protected` or `strict protected` of an ancestor in another unit
    answers, its `private` or `strict private` method does not (E2291), as
    a call of the name from the class would not find it (dcc64 37.0,
    2026-12-21: `TImp = class(TBase, IFoo)` with nothing of its own, TBase
    in another unit declaring `procedure A;` in each of the four sections)
    - a method of a class helper for
    the class (`TH = class helper for T7 procedure A; end` makes `T7 =
    class(TInterfacedObject, IBase)` legal) and an abstract method; not a
    `class` method, a field of the name, or a class declared `class
    abstract` with no method.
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
    and each other is 6.3.6. dcc64 37.0, 2026-11-06.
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

- The clause stands in the class's member list and is told from a method
  declaration by its dotted name followed by `=`.
- ⚠️ *Generic interface on the LHS:* the interface name may carry **type
  arguments** - `function IEnumerable<string>.GetEnumerator =
  GetEnumeratorStr;`, and `IEnumerable<T>` in a generic class
  (dcc-verified). The `<...>` here is a type-argument REFERENCE to the
  implemented interface - it declares no type parameters, unlike the `<T>`
  of a method's implementation heading (`TList<T>.Add`, 16.3.5).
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
    member. That `E2003` - and the one for a target no member of the class
    is named - stands at the CLASS: the line of its `class` word, not the
    clause's (the targets are matched when the class is complete; dcc64
    37.0, 2026-12-11), while an unknown interface or interface method on
    the left side is reported at the clause;
  - the clause's `procedure` / `function` word is the interface method's:
    `procedure IFoo.A = A2;` for a function `A` is `E2211 Declaration of 'A'
    differs from declaration in interface 'IFoo'`;
  - the name is a plain identifier: `= TFoo.A2` is E2211 and `=
    A2<Integer>` is `E2029 ';' expected but '<' found`;
  - an interface the class delegates by `implements` (14.4.1) takes no
    clause: `E2264 Cannot have method resolutions for interface 'IFoo'`,
    reported twice - at the class's `end` and at the line of its `class`
    word - not at the clause (dcc64 37.0, 2026-12-16);
  - one interface method named by two clauses (`procedure IFoo.A = A1;`
    and `procedure IFoo.A = A2;`) is `E2004 Identifier redeclared` at the
    second; a clause in a RECORD (`procedure IFoo.A = B;`) is `E2003
    Undeclared identifier` at the interface name - a record implements no
    interface (dcc64 37.0, 2026-12-16);
  - where the INTERFACE overloads the method, the clause is for the FIRST
    one it declares, alone: with `OM(X: Integer)` declared before
    `OM(const S: string)`, `procedure IOv.OM = Impl;` binds `OM(X:
    Integer)` to `Impl(X: Integer)` and leaves `OM(const S: string)` to
    the class's own `OM(const S: string)` - an `Impl(const S: string)`
    beside it binds nothing, and a class whose `Impl` has only the second
    one's parameters is `E2003 Undeclared identifier: 'Impl'`. With the
    interface's two declarations the other way round the second pair is
    bound. What that leaves unused is said in 11.2.2 (dcc64 37.0,
    2026-12-21);
- ⚠️ *The class-method name is NOT always checked* (dcc32 37.0,
  2026-09-16; undocumented): when an inherited member already satisfies the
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

- *What the language does* is call `_AddRef` when a reference is taken and
  `_Release` when one is dropped - at an assignment, and at scope exit for
  an interface variable. Which calls and scopes take and release a
  reference is 20.3.2 and 20.3.3; the model is 20.4.1.
- ⚠️ *What the calls do is the implementing class's business:* `_AddRef`
  and `_Release` are ordinary methods, and the class's ancestry decides
  whether they count anything. An object of a class whose two methods do
  nothing (and return `-1`), assigned to an interface variable that then
  goes out of scope or is set to `nil`, is **not** destroyed - `ClassName`
  is still readable on it and its owner must free it; a `TInterfacedObject`
  descendant under the same test IS destroyed at that point (dcc32 37.0).
  So "reachable only through an interface variable" does not imply "freed
  by reference counting".
- ⚠️ *Mixing object and interface references to the same instance is
  dangerous* - the count can drop to zero while an object reference still
  exists.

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
  (faster, dangling-risk). On an OBJECT reference `[weak]` is accepted and
  does nothing (`W.O = nil` is FALSE after `O.Free`); zeroing there existed
  only under mobile ARC (XE4 - 10.3, 20.5.1). The rules - the other
  positions, placement and `E2584`, `HasWeakRef` - are 20.6.1's. dcc64
  37.0, 2026-10-30.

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
- ⚠️ *The delegation does not manage the delegate.* A delegate OBJECT has
  the lifetime of its outer object, which frees it in its destructor
  through a plain object field - never an interface field. It keeps no
  reference count of its own and passes `QueryInterface`, `_AddRef` and
  `_Release` on to the outer object (the base class written for the role
  is System's `TAggregatedObject`, constructed with the outer object as
  its controller, not `TInterfacedObject`). A method of the delegated
  interface called through the outer object runs the delegate's code, and
  the interface is still the OUTER object's: `(OuterIntf as TObject) =
  Outer`. dcc32 37.0.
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
  type`; outside a class's instance property the clause is refused by the
  `implements` row of 13.1.1's table (a `class property`: E1030; an
  interface's, a record's, an `object`'s and a helper's property: E2258).
  `write` beside `read` is allowed. dcc64 37.0, 2026-11-29.
  An item that is no interface - a class (`property I: TObject read FI
  implements TObject`) - is `E2205 Interface type required` at it, on its
  own line when the clause runs over several; a method reference type is
  an interface here too (`property R: TRef read FR implements TRef` with
  `TRef = reference to procedure` compiles), and on a property of another
  type the E2259 above comes first. dcc64 37.0, 2026-12-02.
  E2259 and E2258 stand at the `implements` word, and a refused clause
  delegates nothing: the interface's methods are then the class's own to
  implement (E2291 for one missing). dcc64 37.0, 2026-12-16.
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
  A method that neither the outer class nor the property's class has by
  its name is E2291 at the outer class: `property D: TImpl read FD
  implements IFoo` with a `TImpl` that has no `A`, and `property I:
  TObject read FI implements IA, IB` one row per method of each (dcc64
  37.0, 2026-12-15).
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

- *`X as IFace` asks at run time* - it performs `QueryInterface` and may
  raise; `Supports(X, IFace)` is the non-raising test. Both take an
  interface on the left as well as an object: with `F: IFoo` on an object
  that also implements `IBar`, `(F as IBar).Bar` runs, and so does
  `Supports(F, IBar, B)` (dcc32 37.0).
- ⚠️ *`is` never takes an INTERFACE on its right* - only a class. `F is
  IBar` for that `F` is a compile-time error, not a run-time `False`:
  `E2015 Operator not applicable to this operand type` (dcc32 37.0). The
  same with an OBJECT on the left: `X is IG` is E2015 for `X: TImplG`
  whose class lists IG, and for a `TInterfacedObject` or `TObject` variable
  alike (dcc64 37.0, 2026-10-30). The test for the pair is `Supports(X,
  IG)`.
- ⚠️ *What `as` needs on its two sides* (dcc64 37.0, 2026-11-21):
  - on the left, an object whose STATIC class implements some interface
    (it then has `QueryInterface`): `IO as IG` with `IO: TInterfacedObject`
    and `C as IG` with `C: TComponent` compile, while a `TObject` variable
    or a class with no interface in its chain is E2015;
  - on the right, a GUID only where the query is needed: a class that
    lists a GUID-less interface converts to it statically (`Self as
    INoGuid` in a method of such a class), and so does a `reference to`
    value cast to the interface it is (`TComparison<T>(...) as
    IComparer<T>`); from another interface it is E2232 (`I as INoGuid`).
- ⚠️ *An interface reference casts back to its object* - for an interface
  backed by an object of this language (not a COM server, which has none
  to recover). The three forms refer to the SAME object: `IntfVar is
  TMyClass`, `IntfVar as TMyClass` (raises on failure) and the hard cast
  `TMyClass(IntfVar)` (`nil` on failure) - `TTestImpl(Intf) = Original`
  for `Original := TObject(Intf)`, and a method only the class declares is
  reached through `TTestImpl(Intf)` and `Intf as TTestImpl`. The target
  need not be the object's exact class: a BASE class of it succeeds by the
  ordinary class rules (`TTestBase(Intf)` for an ancestor `TTestBase` of
  `TTestImpl`, and `AsBase is TTestImpl` is `True` on the result). dcc32
  37.0.
- ⚠️ *A hard cast TO an interface type never queries* (dcc64 37.0,
  2026-11-29):
  - interface to interface, `IBar(F)`: the reference is reinterpreted, with
    no `QueryInterface` and no GUID needed. With `F: IFoo` on an object
    implementing both, `IBar(F).BarM` RUNS `FooM` - the method in the same
    slot of the other interface - where `(F as IBar).BarM` runs `BarM`;
  - object to interface, `IBar(O)`: the conversion an assignment makes,
    legal only when O's static class implements the interface (14.2.1);
    otherwise `E2010 Incompatible types: 'IBar' and 'TOnlyFoo'`, for a class
    listing another interface and for one listing none. So `I(T)` of a
    `TObject` is E2010 'I' and 'TObject', and `I(O3)` of a class listing
    only a DESCENDANT `I2` of I is E2010 'I' and 'C3' (as `X := O3` is);
    a class whose ancestor lists I casts, and `IInterface(O)` of any
    `TInterfacedObject` descendant. Not an object: a class reference, an
    untyped Pointer and `nil` cast without a check, an Integer is `E2089`
    (dcc64 37.0, 2026-12-18).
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
  declared above the property* - the lookup and the signature rule of
  13.1.1, with only methods to find: a name that is neither, or a method
  declared below it, is `E2168 Field or method identifier expected`; an
  inherited accessor is found. A read-only, a write-only and a read / write
  property compile, and so does an array property marked `default`.
- *No other specifier:* `stored`, `index`, a `default` value and
  `nodefault` are E2207, `implements` E2258 - the interface column of
  13.1.1's table.
- *The type is required:* a redeclaration without one, `property X;` in a
  descendant interface, is `E2206 Property overrides not allowed in
  interface type`.
- A property of a `dispinterface` is another form: no accessors, `readonly`
  / `writeonly` / `dispid` (14.1.2).
- An attribute group may precede a property, as a method (19.3.2).
- dcc64 37.0, 2026-11-29.
- *AST:* `PropertyDecl` among the `InterfaceType`'s `members[]`.
