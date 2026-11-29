# 11 - Classes & Objects

The reference-type class model: declaration, fields, methods, visibility,
construction/destruction, `Self`, and nested members. Inheritance and
polymorphism are split into [ch.12](12-inheritance-polymorphism.md); properties
into [ch.13](13-properties-events.md); class-level (static) members and helpers
into [ch.15](15-class-mechanics-helpers.md).

Shared productions (`TypeRef`, `Ident`) → [Appendix B](B-lexical-grammar.md);
method bodies → [ch.06](06-routines.md).

## Chapter grammar umbrella

```ebnf
ClassType    = "class" [ ClassModifier ] [ Heritage ] [ ClassBody "end" ] ;
               (* "class" alone is the forward declaration; with a modifier or
                  a heritage and no body it is a complete class with no
                  members of its own - 11.1.1 *)
ClassModifier = "abstract" | "sealed" ;             (* 12.2.4, 12.2.5 *)
Heritage     = "(" Ancestor [ "," InterfaceList ] ")" ;   (* 12.1.1 *)
Ancestor     = TypeName ;                           (* a class - for an interface, an
                                                       object or a helper their own kind *)
InterfaceList = TypeName { "," TypeName } ;         (* 14.2.1 *)
ClassBody    = { ClassMember } { Visibility { ClassMember } } ;
               (* the members before the first section word: default
                  visibility, 11.2.1 *)
Visibility   = [ "strict" ] ( "private" | "protected" ) | "public" | "published"
             | "automated" ;   (* "strict" before another word: E2375, 11.2.1 *)
ClassMember  = FieldDecl ";"                        (* before the section's first method
                                                       or property, 11.1.2 *)
             | "var" { FieldDecl ";" }              (* starts a new field list *)
             | ClassVarDecl                         (* ch.15 *)
             | "type" { TypeDecl }                  (* 11.4.1 *)
             | "const" { ConstDecl }
             | MethodDecl
             | PropertyDecl                         (* ch.13; "class property": ch.15 *)
             | MethodResolution ;                   (* 14.2.2 *)
               (* each may carry attributes before it, ch.19 *)
MethodDecl   = [ "class" ] MethodHead ";" { MethodDirective ";" } ;
               (* "class operator": 9.3.1; "class constructor" / "class
                  destructor": ch.15; MethodDirective and its order: 11.1.3,
                  12 umbrella *)
MethodHead   = "procedure" Ident [ GenericParams ] [ "(" [ FormalParams ] ")" ]
             | "function" Ident [ GenericParams ] [ "(" [ FormalParams ] ")" ]
               ":" ResultType                       (* the result is not optional
                                                       here: E2023 *)
             | ( "constructor" | "destructor" ) Ident [ "(" [ FormalParams ] ")" ] ;
```

---

## 11.1 Class declaration

### 11.1.1 Class types

| | |
|---|---|
| **Introduced** | Delphi 1 (1995) |
| **Deprecated** | - |
| **Status** | ✅ Current |

A `class` is a heap-allocated **reference type**: variables hold references, not
values. All classes descend from `TObject`.

**Example**

```pascal
type
  TCustomer = class
    FName: string;
    procedure Greet;
  end;
```

**Semantics & parsing notes**

- ⚠️ *Reference semantics:* assignment copies the **reference**, not the object;
  two variables can alias one instance. Contrast records (ch.09, value types).
- ⚠️ *"All classes descend from `TObject`" includes classes with NO heritage
  clause* - `TFoo = class … end;` is `class(TObject)`. Consequence for name
  resolution: `TObject`'s members resolve **bare** inside such a class's own
  methods (`ClassName`, `Free`, `InitInstance` - the RTL does this
  constantly). Records and legacy `object` types have no implicit ancestor.
- ⚠️ *The implicit root is System's declaration, not the NAME `TObject`.* A
  heritage-less class descends from `System.TObject`, a heritage-less
  interface from `System.IInterface`, a dispinterface from `System.IDispatch`,
  and a value of a `T: class` parameter has `System.TObject`'s members
  (§16.4.1) - whatever the `uses` clause brings into scope under those names.
  With a used unit declaring `TObject = class(System.TObject) procedure
  OnlyOnFake; end` (and `IInterface` / `IDispatch` likewise), `TBar = class
  end` then `B.OnlyOnFake` is `E2003`, and so are a bare `OnlyOnFake` in
  `TBar`'s method, `I.OnlyOnFakeI` on `IBar = interface end`, `D.OnlyOnFakeD`
  on a dispinterface (its `GetTypeInfoCount` compiles - System's IDispatch)
  and `V.OnlyOnFake` on `V: T` under `T: class`; written `class(TObject)`,
  the name resolves normally and the call compiles. So the root is looked
  up in System directly, never through the declaring unit's `uses`.
  dcc64 37.0, 2026-10-16.
- A class declared `class;` with no member block is a **forward declaration**
  (completed later in the same type section) - used for mutually referencing
  classes. `class(TParent);` is NOT one: it is a complete class with no members
  of its own (`TE = class(TObject);` alone compiles and `TE.Create` works,
  and `TE = class(TBase, IFoo);` with an interface list is complete too -
  dcc64 37.0, 2026-10-31), and
  a later `TE = class(TObject) X: Integer; end` is `E2004 Identifier
  redeclared` - as is a second complete declaration of any type in one scope
  (`TX = Integer; TX = string;`) and a forward completed twice. dcc32 / dcc64
  37.0, 2026-10-13.
  The completion must come in the SAME `type` section: a forward left open
  at the end of its section (a class or an interface alike) is `E2086 Type
  'TC' is not yet completely defined` at the forward, and a completion in a
  following `type` section is then a second declaration, `E2004 Identifier
  redeclared: 'TA'`. dcc64 37.0, 2026-10-30. The same holds for a nested
  type's forward: the `type` word of a struct starts a new section, with or
  without a visibility word before it (`public type TIn = class; private
  type TIn = class end;` is E2086 + E2004), and the name is printed with its
  outer type, `E2086 Type 'TOuter.TIn' ...`. Where dcc reports a type's
  E2004: at the token after its `=` (`TX =` NEWLINE `Byte;` on Byte's line,
  a record's on `record`'s), and for a class, an object or an interface at
  the token after the head word, which dcc reads to tell a forward from a
  body - an empty `TA = class` NEWLINE `end;` on the `end` line. dcc64 37.0,
  2026-11-21. `class abstract;`
  and `class sealed;` are no forwards: complete classes with no members of
  their own, as `class(TBase);` is - System.Messaging declares `TMessageBase
  = class abstract;` and derives from it at once, and a later `TD = class
  abstract ... end` beside `TD = class abstract;` is E2004.
- ⚠️ *A heritage clause cannot name a type declared LATER in the same `type`
  section* - like an ordinary type or const reference (`TA = record X: TB;
  end; TB = Integer;` is `E2003` too: there is no free forward reference
  within one `type` block, §3.3.2 "position counts"; dcc64 37.0, 2026-10-15)
  and unlike a pointer target (10.1.1, its
  own explicit exception), `class(X)` needs `X` already declared above it; the sole
  way to name one below is to COMPLETE it first: a forward declaration
  (`TFoo = class;`) makes the name visible below it for a field, a
  parameter or a pointer, but a heritage clause needs the complete type -
  `TBar = class(TFoo) end;` or `TBar = class(TFoo);` written between the
  forward and its completion is `E2086 Type 'TFoo' is not yet completely
  defined`, while `TBar = class F: TFoo; procedure P(A: TFoo); end;` there
  compiles. dcc64 37.0, 2026-10-31. The rule decides a
  compatibility-shim idiom:

  ```pascal
  TMyIniFile = class(TIniFile) ... end;   // TIniFile: the IMPORTED one
  TIniFile = TMyIniFile;                  // re-points the NAME below it
  ```

  The ancestor is the imported `TIniFile`, never the alias two lines down:
  a name declared later in the section is no candidate, and the lookup goes
  on to the used units.
  A NESTED type's heritage goes on outward the same way: in `TOuter = class
  type TA = class(TB) ... end; TB = class ... end; end` with a unit-level TB
  declared before TOuter, the later sibling is passed over and TA derives from
  that outer TB - a declaration of this same unit, which the lookup reaches by
  going on outward past the struct. dcc32 / dcc64 37.0, 2026-10-13.
- The `abstract` of `ClassModifier` in the grammar above is the
  class-level `abstract` directive - it does **not** block instantiation of the class. See
  [ch.12 §12.2.4](12-inheritance-polymorphism.md#1224-abstract-methods) for
  the compile-time warning that DOES fire, and only when an actual
  unoverridden `virtual; abstract` method is present.
- *AST:* `ClassType { ancestor?, interfaces[], sections[], isForward }`.

### 11.1.2 Fields

| | |
|---|---|
| **Introduced** | Delphi 1 |
| **Deprecated** | - |
| **Status** | ✅ Current |

Instance data members. Each instance gets its own copy; fields are zero-
initialized on construction.

**Semantics & parsing notes**

- ⚠️ *Ordering rule:* within one visibility section, fields precede methods
  and properties - the compiler enforces it. A field after a method or a
  property is `E2169 Field definition not allowed after methods or
  properties`, in a class, a record (9.2) and an `object` (11.5) alike. A
  new visibility section (`public`, even repeating the current one) or an
  explicit `var` / `class var` starts a new field list, so `procedure M;
  var F3: Integer;` and `procedure M; public F2: Integer;` compile. Class
  fields (`class var`) → ch.15. dcc64 37.0, 2026-10-30.
  The error is ONE per field list, at its first name (an attribute group
  before it, `[Weak] G: TObject`, changes nothing): `procedure M; F, G:
  Integer; H: Integer;` is a single E2169, and the fields after it read on;
  a method or a property after them makes the next field list another one.
  A `class operator` counts as a method. A nested `type` or `const` section
  takes what follows it as its own declarations, so a field after one needs
  a `var` anyway (`type TX = Integer; F: TX;` is `E2029 '=' expected but ':'
  found`). In a helper every field list is `E2599` instead (15.3.1), after a
  method too. A method directive out of order starts a field as well
  (11.1.3). dcc64 37.0, 2026-11-21.
- ⚠️ *A property specifier sees only what is declared ABOVE it* (or
  inherited): `property P: Integer read GetP;` followed by `function GetP:
  Integer;`, or `property Q read FQ` above a later `private FQ: Integer`, is
  `E2168 Field or method identifier expected` - unlike a method BODY, which
  sees every member of its class. dcc64 37.0, 2026-10-30.
  Each of `read`, `write` and `index ... read` is one E2168 at its name
  (`read FP2 write SetP2` with both below is two), in a descendant too.
  But the specifier is a lookup at its own position: the class's members
  declared above it, then the INHERITED members visible from there. A name
  the class declares only below therefore binds an ancestor's member of
  that name when one is visible, and compiles: an ancestor's virtual method
  overridden or reintroduced below (a list box descendant that reads
  `GetDragImages` above its own `override` of TControl's protected one), an
  ancestor's protected field redeclared below, an ancestor's `private`
  member of the SAME unit. It is E2168 when no visible inherited member has
  the name: an ancestor's `private` member of another unit, a `strict
  private` one in any unit. dcc64 37.0, 2026-11-22.
  `stored` is the same lookup with another error: a function or a field
  declared below the property, like a name declared nowhere, is `E2003
  Undeclared identifier: 'IsBelow'` - with or without `write` and
  `default`, in a `published` section too. dcc64 37.0, 2026-11-29.
- *AST:* `FieldDecl { names[], type, visibility }`.

### 11.1.3 Methods

| | |
|---|---|
| **Introduced** | Delphi 1 |
| **Deprecated** | - |
| **Status** | ✅ Current |

Procedures/functions bound to the class; the body is defined in the
`implementation` section, qualified by the class name.

**Example**

```pascal
procedure TCustomer.Greet;
begin
  Writeln('Hello, ', FName);
end;
```

**Semantics & parsing notes**

- The in-class declaration is a header; the body uses `TClass.Method` qualification
  in `implementation`.
- ⚠️ *The header pairs with a member the type declares ITSELF.* With no
  member of the name in the qualifying type's own body, `procedure TC.M`
  is `E2003 Undeclared identifier: 'M'` at the name - also when an
  ancestor declares `M` (`procedure TC.M` for TB's virtual M, `constructor
  TC.Create` for TObject's), and through an alias (`TA = TC; procedure
  TA.X`). A field or a property of the name is `E2037 Declaration of 'F'
  differs from previous declaration`. Classes, records, objects, class and
  record helpers, generic types (`TG<T>.GX`) and nested types
  (`TOu.TI.IX`, and `TOu.IX` for a member of the nested TI only) alike; a
  `class operator TR.Add` is the same rule against the record's operators
  (9.3.1). The body after such a header has no `Result` either - dcc's
  E2003 there is the cascade. dcc64 37.0, 2026-11-23.
- The qualified body MAY omit the parameter list when it matches the
  declared header exactly - same rule as a forward-declared global routine,
  see ch.06 §6.1.2 (dcc-verified in the RTL).
- Method directives (`virtual`, `override`, `overload`, `abstract`, `reintroduce`,
  `static`, `dynamic`, `message`, `inline`, …) follow the header - see ch.12/15.
- ⚠️ *The directives of a method declaration come in one order.* In a class,
  record, object or helper body dcc reads them in four groups: `reintroduce`,
  then `overload`, then ONE binding word (`virtual`, `dynamic`, `override`,
  `message N`), then the rest (`static`, `inline`, a calling convention,
  `noreturn`, a hint directive), which follow in any order; `abstract` and
  then `final` end the list (below). A word of an earlier group after a later one - `virtual; overload;`,
  `stdcall; virtual;`, `static; virtual;`, `deprecated; overload;`,
  `virtual; message 5;`, a binding word or `overload` twice - is no directive
  there: it starts a FIELD, and dcc reports `E2169 Field definition not
  allowed after methods or properties` at the word (`E2599 Field definition
  not allowed in helper type` in a helper). Read as a field, the word then
  wants its type: at an `end` right after its `;` that is `E2029 Type
  expected but 'END' found`, after `reintroduce;` also `',' or ':' expected
  but ';' found` at the `;`, after `message N;` nothing (and in a helper
  nothing either); a member after it is read as the field's type, and the
  errors run on into that member's line (`procedure Q` read as a procedural
  type, `E2070 Unknown directive: 'Q'`). A `class procedure` member after
  it is read as an anonymous CLASS type for the field: `E2058 Class,
  interface and object types only allowed in type section` at its `class`
  (as `F: class procedure X; end;` written out, which is E2058 and E2065
  ':TA.:1.X'), and that type takes the members up to the next `end` - its
  own `virtual;` after `static;` is the field rule again (E2169), its
  methods are `:TA.:1.SA` (E2065, an implementation `TA.SA` E2003 'SA').
  The outer class then has no `end`: the implementations below are read in
  its body (`class procedure TA.SP;` `E2003 Undeclared identifier: 'TA'`,
  then `'.' expected but ';' found`), and the methods whose implementations
  were swallowed are E2065 (with one more `end;`
  the outer class closes and `TA.SP` binds; dcc64 37.0, 2026-11-22).
  That is dcc's recovery, not a rule of
  the class body. The heading's checks see only the
  directives before the word (`class procedure SP; static; virtual;` is the
  E2169 alone, no E2376). `abstract` and `final` end the list: nothing
  follows `final`, and after `abstract` only `final` is read - a pair that
  is `E2371 ABSTRACT and FINAL cannot be used together`. A directive word
  after either (`abstract; stdcall;`, `abstract; deprecated;`, `abstract;
  noreturn;`, `final; stdcall;`, `final; static;`, `final; abstract;`,
  either word twice) starts a field, E2169 as above; a reserved word there
  (`abstract; inline;`, `final; inline;`, `abstract; library;`, after
  `virtual`, `dynamic` or `override` alike) is `E2029 'END' expected but
  'INLINE' found`. Before them the tail is free: `virtual; stdcall;
  abstract;`, `virtual; noreturn; abstract;` and `virtual; deprecated;
  final;` compile (dcc64 37.0, 2026-11-29). An INTERFACE's method takes the words in any order
  (`procedure M; stdcall; overload;` compiles), and so does a unit-level
  routine (`function F: Integer; inline; overload;`, `procedure P;
  deprecated; overload;`). dcc64 37.0, 2026-11-21: every ordered pair of
  reintroduce, overload, virtual, dynamic, override, message, static, final,
  abstract, inline, stdcall, deprecated, platform, experimental, noreturn,
  in an instance and a class method.
  `varargs` is no directive in a class body at all (E2169 after `cdecl;`).
- *`inline` excludes a binding word:* a method that is `virtual`,
  `dynamic`, `override` or a `message` method cannot be `inline` -
  `virtual; inline;`, `dynamic; inline;`, `override; inline;`, `message 8;
  inline;`, a class method's `virtual; inline;` are each `E2425 Inline
  methods must not be virtual nor dynamic`. (`inline; virtual;` is the order
  error above.) A method with no binding word takes it. dcc64 37.0,
  2026-11-29.
- *A record's method takes no binding word:* `virtual`, `dynamic` and
  `message N` there are `E2379 Virtual methods not allowed in record
  types`, `override` is `E1025 Unsupported language feature: 'override'`.
  dcc64 37.0, 2026-11-29.
- *AST:* `MethodDecl` header + linked body `Routine`.

---

## 11.2 Visibility

### 11.2.1 `private` / `protected` / `public` / `published` (+ `strict`)

| | |
|---|---|
| **Introduced** | basic D1; **`strict`** Delphi 2006; `published` D1 (RTTI) |
| **Deprecated** | `automated` (W1000) |
| **Status** | ✅ Current |

Visibility sections control member access. `strict` tightens `private`/
`protected` to true per-class encapsulation.

**Example**

```pascal
type
  TFoo = class
  strict private
    FSecret: Integer;       // not even same-unit code can touch it
  private
    FInternal: Integer;     // same-unit "friend" access
  protected
    procedure DoIt; virtual;
  public
    constructor Create;
  published
    property Value: Integer read FInternal;   // RTTI-visible
  end;
```

**Semantics & parsing notes**

- ⚠️ *The section words are DIRECTIVES, not reserved words* (dcc64 37.0,
  probed 2026-10-13): only inside a class, record or object body
  do `private`, `protected`, `public`, `published`, `automated` and `strict`
  open a section. At unit or routine level they are ordinary names - `type
  Strict = Boolean; Automated = Byte; var Public: Integer; const Private =
  2;` and a routine's `var Published, Protected: Integer;` compile, and
  another unit's `Public := Get` uses them.
- *Which sections a type takes* (dcc64 37.0, 2026-11-29):

  | | `private`, `strict private`, `public` | `protected`, `strict protected` | `published` | `automated` |
  |---|---|---|---|---|
  | class | yes | yes | yes | yes, deprecated (W1000) |
  | `object` | yes | yes | E2184 | E2184 |
  | record | yes | E2184 | E2184 | E2169 |
  | interface, dispinterface | E2210 | E2210 | E2210 | E2210 |

  `E2184 PROTECTED section valid only in class types` (`PUBLISHED`,
  `AUTOMATED` in its place) at the word. An interface has no sections at
  all: a section word at the start of its body is `E2210 'public' directive
  not allowed in in interface type` (sic); after a method the word is read
  as that method's directive (`E2070 Unknown directive: 'private'`), and
  `strict` as a field's name (E2209, 14.1.1). In a record `automated` is
  `E2169 Field definition not allowed after methods or properties` at the
  word, as a field's name too (`record automated: Integer; end`).
- ⚠️ *Unit-level "friend" rule:* plain `private`/`protected` members are visible to
  **all code in the same unit** (Object Pascal has no separate `friend`). `strict
  private`/`strict protected` (2006+) restrict to the class / class+descendants.
- ⚠️ *`strict private` reaches into NESTED types, and the relation is asymmetric*
  (dcc32 37.0-probed both ways). A type nested in the declaring class may read
  its enclosing class's `strict private` members:

  ```pascal
  TOuter = class
  strict private
    FVal: Integer;
  public type
    TInner = class
      procedure Poke(const A: TOuter);
    end;
  end;

  procedure TOuter.TInner.Poke(const A: TOuter);
  begin
    A.FVal := 1;              // OK - a nested type is inside the declaring class
  end;
  ```

  The other direction is refused: an enclosing class reading a NESTED class's
  `strict private` member is `E2361 Cannot access private symbol
  TOuter.TInner.FIn`. So "inside the declaring type" includes what is nested in
  it, and not what it is nested in. `System.JSON.Builders` depends on the legal
  direction (`TJSONCollectionBuilder.TBaseCollection` reads the outer class's
  `FJSONWriter`).

  The message names the declaring type with every type around it:
  `TOuter.TInner.TDeep.FD`, `TPlain.FP`, `TR.FR` for a record. A generic
  instance is spelled with its unit in braces and its arguments qualified:
  `{PV4}TG<System.Integer>.FG`, `{PV4}TG<System.string>.FG`, and a type
  nested in one `{PV4}TH<System.Byte>.TN.FN`. dcc64 37.0, 2026-10-29.
  The instance is the
  RECEIVER's - the base expression's type - and every argument is written
  with its unit, an instance among them without braces, the list without
  spaces: `{UA}TG<UB.TLoc>.FG`, `{UA}TG<UA.TG<System.Integer>>.FG`,
  `{UA}TG<System.TArray<System.Integer>>.FG`, `{UA}TH<System.Byte,UB.TLoc>.FH`,
  `{UA}TG<UB.TOuter.TIn>.FG` for a nested argument type; `E2362` spells the
  type the same way (`{UA}TG<System.Integer>.GP`). A plain type has no unit
  (`TA.P`). dcc64 37.0, 2026-11-13.
- ⚠️ *`published` generates RTTI:* on a class neither compiled with `{$M+}`
  nor descended from one, a `published` section is NOT an error - dcc adds
  `{$M+}` itself and warns `W1055` (13.2.1). Which member types may be
  published (a published FIELD must be a class or interface, `E2217`; a
  property must not be a pointer, a plain procedural type or an array,
  `E2188`) → 13.2.1. See also ch.19.
- ⚠️ *Default visibility.* Members before the first section word are
  `public` - or `published` when the class is compiled under `{$M+}` or
  descends from a class that was. The second is observable at compile time:
  `{$M+} TP = class F: Integer; end` is `E2217 Published field 'F' not a
  class or interface type`, and so is `TQ = class(TP) G: Integer; end`
  declared after `{$M-}`. dcc64 37.0, 2026-10-30. Run-time evidence: 13.2.1.
  "Compiled under" is one token's state, and a class that took a
  `published` section without it (W1055) counts for its descendants like
  one that was: both rules are 13.2.1's.
- `strict` is a **directive** (B.4.2) preceding `private`/`protected` - only
  those: `strict public`, `strict published` and `strict automated` are
  `E2375 PRIVATE or PROTECTED expected` (dcc64 37.0, 2026-10-30; `strict
  automated` and an `object`'s `strict public` 2026-11-29). One error per such marker, on
  its line, in a class and a record alike; the second word still opens its
  section and the members under it raise nothing more (dcc64 37.0,
  2026-11-20).
- ⚠️ *The "protected hack" is a direct consequence of the same-unit rule
  above* (dcc-verified, dcc32 37.0). Given `TTest` declared in unit `UTest`
  with a `protected` field, code in a *different* unit cannot reach that
  field directly - but declaring an empty descendant in the accessing unit,
  `TAccessHack = class(TTest);`, and hard-casting an existing `TTest`
  instance to it makes it reachable: `TAccessHack(SomeTestInstance).
  FProtectedField` compiles and works. The reason is exactly the rule above
  applied twice over: `TAccessHack` inherits the field, is declared in the
  SAME unit as the accessing code (so the unit-level friend rule grants
  access), and has an identical memory layout to `TTest` (it adds no
  members), so the cast is safe in practice even though it is an unchecked
  hard cast. This pattern is pervasive in the RTL/VCL source for reaching a
  base class's protected members from a sibling unit without adding a public
  accessor.
- ⚠️ *Plain `protected` has no descendant rule beyond the friend rule - what
  counts is the type of the expression it is reached through.* In a method of
  `TB = class(TA)` declared in unit UB, TA's protected `P` (unit UA) is legal
  as `Self.P`, bare `P`, or `X.P` for `X: TB` - all of type TB, a class of
  UB - and `E2362 Cannot access protected symbol` for `X: TA`, for a sibling
  `X: TC2` (`class(TA)` in a third unit) and even for `X: TE` where `TE =
  class(TB)` is declared in another unit. The other way round, code of UB that
  descends from nothing reaches `X.P` for `X: TB` (a class of UB): the method
  of an unrelated `TZ` compiles it. `strict protected` is the one with a
  descendant rule: in TB's method `Self.SP` and `X.SP` for `X: TB` compile,
  `X.SP` for `X: TA` is `E2362`. A value typed by a TYPE PARAMETER is no
  class of the unit either: in `TOwnList<T: class>`'s own method, `V.
  GetDisposed` (TObject's protected) on `V: T` is `E2362`, though `V.Free`
  compiles. dcc64 37.0, 2026-10-15.
  - *Through the TYPE itself* (`TA.CP`, a class method, a class var) the
    descendant rule does apply: in TB's method `TA.CP` compiles (TA in
    another unit), so does `TB2.SCP` for a strict protected class method of
    TA reached through a descendant of TB; `TA2.CQ` of an unrelated TA2 is
    `E2362`, and so is `TA.CP` in the method of a class that does not
    descend from TA. Through a CLASS REFERENCE value (`C.CP`, `C: class of
    TA`) it is the value rule again: `E2362`.
  - *`strict protected` through a value is legal only through the accessing
    class itself*: in TB's method `X.SP` is `E2362` for `X: TB2` too, TB2 =
    `class(TB)` declared in TB's own unit, and for a sibling `TC3 =
    class(TA)` of that unit; `Self.SP` compiles. Outside a descendant -
    an unrelated class of the declaring unit included - it is always
    `E2362` (`TSP.SX` from `TSU` beside it).
  - *A `with` target's protected member the code cannot reach is passed over*
    like a private one (5.7): `with X2 do Q := 1` in TB's method, `X2: TA2`
    with a protected `Q`, writes the method's local `Q` and compiles.
  - *A refused member is passed over to a visible namesake, qualified access
    too*: the access binds the other one and compiles - another overload of
    the set (GDI+'s `TGPGraphicsPath.Create(...)`, protected beside public
    overloads), an ancestor's (`G.Equals(X)` on a TGraphic reaches
    TObject's public Equals past TGraphic's protected one; `F.ClientWidth`
    on a TCustomForm reaches TControl's public property past the form's
    protected redeclaration), the introducing declaration of an override
    (`TPlatformGpsStatus.GetGpsStatusImplementer` from System.Sensors, the
    unit declaring the virtual). `E2361` / `E2362` only when no such
    namesake exists.
  dcc64 37.0, 2026-11-13.
- ⚠️ *A GENERIC class's plain `protected` is enforced only OUTSIDE method
  bodies* (dcc32 37.0-probed, four ways). Given `TNodeG<T> = class protected
  FX: Integer; end;` in unit A: a **method** of any class - unrelated,
  non-generic, in another unit - may read/write `N.FX` on a `TNodeG<Integer>`
  (or open `TNodeG<T>`) value, while the SAME access from a unit-level
  routine or a program's main block is `E2362 Cannot access protected
  symbol`. The other three cells of the matrix behave normally: `strict
  protected` of a generic is refused even from method bodies, and a
  NON-generic class's `protected` is refused from methods and unit-level
  code alike. So the leniency needs exactly (generic target) × (method-body
  accessor). So a generic list's methods may assign the protected link
  fields of its generic node class, declared in another unit with no
  descent relation. Whether
  this is intended or a visibility-check gap, it is the compiler's
  observable behavior. "A method body" is lexical: a record's method,
  a `class ... static` method, a routine nested in a method and an anonymous
  method written in one all count; an anonymous method in a program's main
  block does not (`E2362`), nor does a unit-level routine (dcc64 37.0,
  2026-10-15).
- ⚠️ *Legacy fifth visibility - `automated`:* a class's section for OLE
  Automation members (like `published` but generating Automation dispatch
  info). Its members are accessible like `public` ones, from another unit
  too. The word is a directive (B.4.2) and the section is deprecated: `W1000
  Symbol 'AUTOMATED' is deprecated` at the word, for each such section. It
  takes methods (a class method too), not fields - a field is `E2175 Field
  definition not allowed in OLE automation section` - and only a class has
  it (the table above); `strict automated` is E2375. dcc64 37.0, 2026-11-29
  (the warning and the access: dcc32 too).
- ⚠️ *Visibility words vs. member names (dcc-verified):* at **member-start**
  position, a bare `private`/`protected`/`public`/`published` is ALWAYS a
  section marker - `protected: string;` does not declare a field (E2029). But
  in identifier-list **continuation** the same words are ordinary names:
  `on, protected, sealed, abstract: string;` compiles. Every NON-visibility
  directive word is a valid field name even at list start
  (`default, index: Integer;` compiles) - except `strict`, which at member
  start is always the visibility prefix and must be followed by `private`
  or `protected`: `strict: Integer;` is `E2375 PRIVATE or PROTECTED
  expected` at the start of a class body, after `public`, and in a record.
  In a list continuation it is an ordinary name (`a1, strict: Integer;`
  compiles), and a line break or a comment inside the marker changes
  nothing (`strict` newline `private`, `strict {c} protected`). dcc64 37.0,
  2026-10-31.
  Disambiguation is purely positional.
- *A private member never used - `H2219 Private symbol '%s' declared but
  never used`* (dcc64 / dcc32 37.0, 2026-11-28). Unlike
  H2164 (3.3.1) this is decided where names are BOUND, not on generated
  code: a member is used when any name in the unit resolves to it.
  - **Which members.** Of a `private` or `strict private` section of a
    class, a record, an `object`, a class or record helper, generic or not,
    in either section of a unit or in a program: a field (each name of `F7,
    F8: Integer` by itself), a `class var`, a method of any kind - instance,
    class, `static`, constructor, destructor, `virtual`, `dynamic`,
    `abstract` - a property, a class property. Never: a nested constant
    or type (their own private members are judged in turn), a `class
    constructor` / `class destructor`, a method with a `message` directive,
    an `override` (`procedure AfterConstruction; override;` in a
    private section is H2269's alone), the `Initialize` / `Finalize`
    operators; `protected` and wider members, and an interface's.
  - **What is a use.** A name bound to the member anywhere in the unit: in
    its own type's methods, in another type's or a unit-level routine's
    (`A.FUsedByOther`, a non-strict private member being visible to the
    whole unit), in the initialization part, in a property's `read` /
    `write` / `stored` specifier (so a field read only by an unused private
    property is silent while the property is reported), in a method
    resolution clause (`procedure I.M = Impl`), in a record constant's
    field list (`(FA: 1)`), in `@TA.M`, as an event handler assigned. The
    code need not run or even survive: a use inside an unused private
    method counts, the method's own recursive call counts (`procedure
    TA.Recur; begin Recur; end;` is silent), a use in `if False then` and
    inside `SizeOf(F)` counts - none of 3.3.1's folding applies.
  - **Uses with no name.** (a) A method that implements an interface the
    class lists - or that a DESCENDANT declared in the unit lists, the
    method being found from there - is used by that list.
    (b) A member of a `private` section whose name a descendant in
    the same unit declares a METHOD or a PROPERTY under is used by that
    declaration: the compiler looks the name up in the ancestors (the
    lookup behind W1010, 12.2.3) and finds it. So a private virtual method
    overridden below is silent, and so is `procedure M1;` or a field `FC`
    under a descendant's `procedure M1;` / `procedure FC;` / `property
    M1..`. A descendant's FIELD of the same name does not look up, and a
    `strict private` member is not found: both stay reported; a same-named
    member of an unrelated class or of a helper changes nothing. (c) A
    class operator used through its operator symbol (`R := 5`, `R + R`, `R
    = R2`) is used; one never applied is reported (`Implicit`, `Assign`).
  - ⚠️ **Not uses.** A default array property reached by `[ ]` alone
    (`Self[I]` with `property Items[..]; default;` private is still
    `H2219 .. 'Items'`); an attribute on the member; the implementation
    heading of the method itself.
  - **Overloads** are judged one by one: `OvB(1)` uses `OvB(A: Integer)`
    and leaves `OvB(A: string)` reported.
  - **The name in the message** is the member's; a generic method's with
    its type parameters and their constraints, no spaces: `G1<U>`,
    `G5<U,V>`, `G2<U:class>`, `G5<U,V:TA>`, `G4<U:constructor;V:record>`,
    `class` / `record` and `constructor` before the types
    (`G6<U:constructor,TBase>` for `<U: TBase, constructor>`), a constraint
    type of another unit qualified by that unit - the unit System itself
    apart (`GetList<T:Lib.Schema.TObj>`, `M5<T:System.Classes.TComponent>`,
    `G8<U:IInterface>`). H2164 names a generic method the same
    way (3.3.1).
  - **Where and settings.** At the member's name. The state is read twice:
    at the NAME token (`{OFF} F6 {ON} : Integer` and `procedure {OFF} M1
    {ON};` are silent; off around the type, the `;` or the word `procedure`
    alone is not), and at the unit's final `.` - `end {OFF} .` silences
    every H2219 of the unit, `{OFF} end {ON} .` and `end. {OFF}` do not.
  - **After an error** H2219 is still said, of every member - it is not a
    routine-end message.
- *AST:* tag each member with `{ visibility, strict }`.

---

## 11.3 Construction, destruction & `Self`

### 11.3.1 Constructors

| | |
|---|---|
| **Introduced** | Delphi 1 |
| **Deprecated** | - |
| **Status** | ✅ Current |

`constructor` methods allocate (when called on a class reference) and initialize
an instance. Conventionally named `Create`; multiple overloads allowed.

**Example**

```pascal
constructor TCustomer.Create(const AName: string);
begin
  inherited Create;
  FName := AName;
end;
```

**Semantics & parsing notes**

- ⚠️ *Dual nature:* called on a **class** (`TCustomer.Create`) it allocates + runs
  the body + returns the instance; called on an **instance** - `inherited
  Create` in a descendant's constructor, or `A.Create` on an existing object -
  it only runs the body (no allocation): `A := TA.Create; A.Create;` runs the
  body twice on one object (dcc64 37.0, 2026-11-29).
- *Through the type's name only a constructor or a class method is
  called:* an instance method or a destructor there (`TA.M`, `TA.Destroy`)
  is `E2076 This form of method call only allowed for class methods or
  constructor` (dcc64 37.0, 2026-11-29).
- Fields are zero-filled **before** the constructor body runs. If the constructor
  raises, the **destructor is called automatically** on the partially built object
  (ch.18 interaction).
- ⚠️ *`W1029 Duplicate constructor 'TA.CreateB' with identical
  parameters will be inaccessible from C++`* (`DUPLICATE_CTOR_DTOR`) is
  reported by dcc64 WITHOUT C++ output - for the types of a unit's
  interface section. The one message of this group the compilers differ
  in: dcc32, dccosx64, dccaarm64, dcciosarm64 and dccosxarm64 are silent
  on the same units and say it under C++ output alone (dcc32 `-JPHNE`,
  every row twice). A class or a record (a nested one as `TOu.TIn.N2`), not
  generic, a constructor of which has the parameter list of an EARLIER
  constructor of the same type under another name: the same count, and
  parameter by parameter the same type - by identity, `Longint` is
  `Integer`, two open arrays of one element type are one - and the same
  mode (value, `const`, `var` and `out` are four). Parameter names and
  default values do not count (`C7(A: Integer; B: Integer = 0)` and
  `C8(A, B: Integer)`), nor does visibility (two private ones). Every
  later one is reported; an inherited constructor, a `class constructor`
  and the overloads of one name take no part. Destructors likewise: every
  destructor of the type after its first is `Duplicate destructor`
  (`destructor Destroy; override` after a `destructor Done`). Silent: a
  program's types, the implementation section's, a generic's. The rows
  come when the unit is complete: all on one line, the line after the
  one the file ends on (a file of 25 lines ending in a line break: line
  27), and the state is read at the unit's final `end.` - a `{$WARN
  DUPLICATE_CTOR_DTOR OFF}` that still holds there silences them, one
  around the declarations or the implementations alone does not. Under
  `-JPHNE` dcc64 prints every row five times. A virtual constructor, an
  overloaded one and a `reintroduce`d one are compared like any other
  (`CreateBase(AOwner: TComponent; ASave: Boolean = True)` and
  `Create(AOwner: TComponent; AShow: Boolean); reintroduce; overload` are
  a pair; a `const X: string` and a `const X: JsonString` of an alias
  too). dcc64 37.0 and the compilers named, 2026-11-27.
- ⚠️ *Calling `inherited Create` is OPTIONAL for constructors, not compulsory*
  (dcc-verified, dcc32 37.0: a descendant constructor that never calls
  `inherited Create` compiles cleanly, with no error or hint, and runs
  normally). Unlike C++/C#/Java, where invoking the base-class constructor is
  implicit and effectively required, Object Pascal leaves the call to the
  programmer. Omitting it does not fail to compile - it simply means the
  ancestor constructor's body never executes, so any state that body would
  have set up (beyond the automatic zero-fill of fields) stays at its
  zero-initialized default. This is the same `inherited` mechanism documented
  generally for methods (§12.1.2), but the compiler does not enforce the call
  specifically for constructors; good practice still calls it (see `Destroy`,
  §11.3.2, where the pattern is followed).
- ⚠️ *A constructor may be named anything - the `constructor` keyword marks
  the method, not the identifier `Create`* (dcc-verified, dcc32 37.0:
  `TFoo = class(TObject) constructor Init; end;` - both the custom `TFoo.Init`
  AND the inherited `TObject.Create` are valid, independently callable
  constructors on `TFoo`; declaring `Init` neither hides nor replaces
  `Create`). A custom-named constructor is *additive*, not a replacement: to
  actually prevent callers from reaching the inherited default construction
  path, a class must declare its OWN constructor named `Create`.
- *AST:* `MethodDecl { kind: constructor, … }`.

### 11.3.2 Destructors & `Free`

| | |
|---|---|
| **Introduced** | Delphi 1 |
| **Deprecated** | - |
| **Status** | ✅ Current |

A `destructor` finalizes and deallocates; a class overrides `Destroy`,
`TObject`'s virtual destructor. Code calls
`Free` (a `TObject` method that nil-checks then calls `Destroy`).

**Example**

```pascal
destructor TCustomer.Destroy;
begin
  FOwned.Free;
  inherited;          // inherited Destroy
end;
```

**Semantics & parsing notes**

- ⚠️ *Manual lifetime* (post-10.4, on all platforms): the creator is responsible for
  `Free`. The historic mobile **ARC** model (XE4-10.3) auto-freed - see
  [ch.20](20-memory-management.md). Treat ARC as historical 🧪.
- `Destroy` should be declared `override`; `Free` is not virtual (it dispatches to
  `Destroy`). The `override` is not enforced: `destructor Destroy;` without
  it compiles with W1010 - a new method that hides TObject's (12.2.3), not
  the one `Free` dispatches to. A destructor may have another name and
  parameters (`destructor Done(X: Integer);` compiles). dcc64 37.0,
  2026-11-29.
- *AST:* `MethodDecl { kind: destructor, … }`.

### 11.3.3 The `Self` identifier

| | |
|---|---|
| **Introduced** | Delphi 1 |
| **Deprecated** | - |
| **Status** | ✅ Current |

Inside an instance method, `Self` is the current instance; inside a class method,
`Self` is the class reference (ch.15).

**Semantics & parsing notes**

- `Self` is an **implicit parameter**, not a reserved word - but the compiler
  injects it. Unqualified member names resolve against `Self` implicitly.
- *What `Self` is, by the routine it stands in* (dcc64 37.0, 2026-11-29):
  - a class's instance method: the instance;
  - a class method: the class reference - an instance member through it is
    `E2124 Instance member 'FX' inaccessible here`; a `class ... static`
    method has none (`E2003 Undeclared identifier: 'Self'`);
  - a record's method: the record itself, as a variable - `Self :=
    Default(TR)` compiles and changes the caller's record;
  - a helper's method: the value of the extended type (15.3.1);
  - a routine nested in a method, and an anonymous method written in one:
    the enclosing method's `Self`;
  - a unit-level routine: no `Self` - the name is undeclared there (E2003)
    and free to declare (`procedure P(Self: Integer)` compiles).
- *`Self` cannot be redeclared in a method, and can be assigned:* a local
  `var Self` or a parameter named `Self` in a method is `E2004 Identifier
  redeclared: 'Self'`; `Self := nil` compiles in a class's instance method
  and in a class method. dcc64 37.0, 2026-11-29.
- *AST:* member accesses may be normalised to `Self.member` during resolution.

---

## 11.4 Nested types & constants

### 11.4.1 Nested type/const declarations

| | |
|---|---|
| **Introduced** | Delphi 2005/2006 |
| **Deprecated** | - |
| **Status** | ✅ Current |

A class may declare nested types, constants, and class vars, scoped to and
qualified by the class.

**Example**

```pascal
type
  TGrid = class
  public
    type TCell = record Row, Col: Integer; end;
    const MaxRows = 100;
  end;

var C: TGrid.TCell;     // qualified access
```

**Semantics & parsing notes**

- Nested types are referenced `OuterClass.NestedType`; they obey the enclosing
  class's visibility section.
- ⚠️ *The QUALIFIER need not be the class that declares the nested type - it may
  merely INHERIT it.* A nested type is a member like any other, so
  `TDesc.TNested` resolves through `TDesc`'s ancestors, at any nesting depth and
  across units. dcc-verified: with `TInner` declaring nested `TDeep` and
  `TSub = class(TInner)` declaring nothing, `class(TBase.TSub.TDeep)` compiles.
  This is the qualified counterpart of the bare-name reach described below.
- A nested CLASS's own methods are implemented with the FULL qualified chain,
  one segment per nesting level: `procedure TGrid.TCell.Method;` (not just
  `TCell.Method;`) - each segment is resolved inside the PREVIOUS segment's member
  scope (`TGrid` at unit scope, `TCell` inside `TGrid`'s scope), not all at
  unit scope: a nested class's own name is invisible outside its outer
  class. See `06-routines.md` `ImplName` (arbitrary dotted chain) and
  16.2.1 (each segment carries its own type parameters) for the same rule
  under generics.
- ⚠️ *The DECLARATION of a nested type sees the members of every class it is
  nested in - and of each of those classes' ANCESTORS.* The same reach as the
  method-body rule below, one step earlier: it applies to the heritage clause
  itself. dcc-verified - with `TBase` declaring nested `TInner` and a const
  `MaxRows`, and `TDesc = class(TMid)` where `TMid = class(TBase)`, this
  compiles:

  ```pascal
  TDesc = class(TMid)
  public type
    TSub = class(TInner)                    // grandparent's nested type, bare
      A: array[0..MaxRows] of Integer;      // grandparent's const, bare
    end;
  end;
  ```

  The outer classes' members, their ancestors' included, rank there AFTER the
  unit's own declarations made so far and BEFORE the used units: `S: TY` in
  `TDer.TSub` is TBase's nested `TY` with a used unit's `TY` beside it (dcc64
  37.0, probed 2026-10-07). The NESTING is what opens the ancestry: TDer's own
  declaration does not see TBase's members at all (`E2003` - §3.3.2,
  "Outside a routine body").
- ⚠️ *The body of such a method sees the members of EVERY qualifier segment -
  and of each segment's ANCESTORS.* Not just the innermost class's own
  inheritance chain: `TParallel.TLoopState32.TLoopStateFlag32.ShouldExit`
  (`System.Threading.pas`) freely uses `TLoopStateFlagSet`, a private nested
  type of `TLoopState` - the ancestor of the MIDDLE segment (`TLoopState32 =
  class sealed(TLoopState)`). Precedence stays innermost-first: the inner
  segment's own ancestry is searched before the outer segments', and the
  outer segments come only after the unit's own declarations made so far
  (§3.3.2, step 5: the unit's `KO = 30` over the outer type's `KO = 3`;
  dcc64 37.0, probed 2026-10-07).
  One refinement (dcc32 37.0-probed): the OUTER segments contribute name
  VISIBILITY, not a `Self` - an outer segment's (or its ancestor's) CLASS
  function/var/const is callable bare from the nested method's body, while
  its INSTANCE members resolve but fail with `E2124 Instance member
  'F' inaccessible here` (there is no enclosing-class instance to call them on).
  FMX uses the class-side case bare -
  `TWinGestureEngine.TRealTimeStylus.CustomStylusDataAdded` calls
  `IsGesture(...)`, a class function of `TGestureEngine`, the OUTER class's
  cross-unit ancestor (`FMX.Gestures.Win`).
- ⚠️ *A member - including an INHERITED one - outranks a compiler-PREDEFINED
  name.* The implicit System scope is the outermost one, so a class member of
  the same name shadows it throughout the method body, in **every** position.
  dcc32 37.0-probed with `Text`, which is a predefined file type (ch.10 §10.2.1):

  ```pascal
  TBase = class
    property Text: string read FText;
  end;
  TDesc = class(TBase)
    function Use: Boolean;
    procedure Decl;
  end;

  function TDesc.Use: Boolean;
  begin
    Result := Text.IsEmpty;   // OK - the inherited PROPERTY, not the file type
  end;

  procedure TDesc.Decl;
  var
    F: Text;                  // E2007 - the property shadows the type here too
  ...
  ```

  FMX's canvas units rely on the first form (`TTextLayout.Text`, used bare in
  descendants across units).
- *AST:* nested `TypeDecl`/`ConstDecl` as class members.

---

## 11.5 Legacy `object` types

| | |
|---|---|
| **Introduced** | Turbo Pascal / D1 |
| **Deprecated** | - (superseded by `class`) |
| **Status** | ⚠️ Legacy |

The old Turbo-Pascal `object` type: a **value-type** OOP construct predating
`class`.

**Grammar**

```ebnf
ObjectType = "object" [ ClassModifier ] [ "(" Ancestor ")" ] ClassBody "end" ;
             (* ClassModifier, ClassBody: the chapter umbrella; of the section
                words an object takes no "published" and no "automated" -
                11.2.1 *)
```

**Semantics & parsing notes**

- `object` is a **reserved word**. Unlike `class`, `object` instances are value
  types (stack/inline), support inheritance and virtual methods but not interfaces/
  RTTI in the modern sense. Retained for backward compatibility; avoid in new code.
- Distinguish from `of object` (method-pointer suffix, ch.06) - different context.
- ⚠️ *Being a value type, it has a LAYOUT* (9.1.2 applies to it unchanged), plus
  one rule of its own: declaring a **virtual** member appends a VMT pointer
  **after** the fields, pointer-aligned - and that pointer does **not** raise
  the type's own alignment. So `object A: Integer; procedure P; virtual; end`
  is 16 bytes on Win64 while still aligning to 4, and a `Byte` before such a
  field gives 20, not 24. A derived object whose ancestor already has a VMT
  does **not** get a second one (that one, plus `C: Byte`, is 20). Fields of a
  derived object start where the ancestor's storage ended. An `object end` is
  0 bytes.
- ⚠️ *Two syntax restrictions:* fields must precede methods (`E2169 Field
  definition not allowed after methods or properties` - the same rule as a
  class's and a record's, 11.1.2), and, unlike a record, a **variant part is
  not allowed at all** - `case … of` inside an `object` is a syntax error.
- ⚠️ *No implicit root.* An `object` with no `( Ancestor )` has no ancestor
  at all - not `TObject`, which a `class` gets (12.1.1): with `TO1 = object
  A: Integer; end`, `O.ClassName` and `O.Free` are `E2003 Undeclared
  identifier` (dcc64 37.0, probed 2026-10-10).
- *Except overriding:* a descendant object overrides with `virtual`, and
  `override` is not a directive in an object (12.2.1).
- *Everything else about the ancestry is a class's* (12.1.1, 12.1.2, 13.1.1;
  dcc64 37.0 compiles all of it): `inherited Val.A` in `TO2 = object(TO1)` types the ancestor's
  `Val`; `with Get do` in a TO2 method, where TO2's own `Get(A: Integer)`
  is an `overload` of TO1's parameterless `Get: TR1`, opens TR1; and a bare
  `property X;` redeclaration in `TDerObj = object(TBaseObj)` is the
  ancestor's property with its type (`D.X.Foo`, `with D.X do`).
- *The extended `New` / `Dispose`* (Turbo Pascal's): with `P` a pointer to an
  object type, `New(P, Init)`, `New(P, InitN(5))`, the function form `B :=
  New(PBaseObj, Init)` and `Dispose(P, Done)` run a constructor (or, for
  Dispose, a destructor) of the POINTEE, and the second argument is looked up
  in that object type's members - its ancestry included, in another unit too,
  and never in the caller's scope. A name that is no constructor there is
  `E2601 Procedure NEW needs constructor identifier of 'TDerived', but
  undeclared identifier 'Nope1' found`. dcc32 / dcc64 37.0, 2026-10-13.
  A global routine of the same
  name does not take part: with a global `procedure Init` declared, `New(B,
  Init)` still runs `TBaseObj.Init`. The function form takes a pointer TYPE
  as its first argument, not an lvalue, and its value has that pointer
  type (`SizeOf(New(PBaseObj, Init)^)` is the object's size); a descendant's
  pointer type works there too (`B := New(PDerived, InitA(9))`). A second
  argument to Dispose that is not a destructor is `E2080 Procedure DISPOSE
  needs destructor`, and the two-argument form on a pointer to a record is
  `E2601 Procedure NEW needs constructor identifier of 'TRec', but
  undeclared identifier 'Init' found`. dcc64 37.0, 2026-10-31.
- *AST:* `ObjectType { … }` (value-type OOP node).
