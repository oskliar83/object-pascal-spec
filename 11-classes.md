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
                                                       or property, 11.1.2; which members
                                                       and directives each kind of type
                                                       takes - class, record, object,
                                                       helper, interface: 11.6 *)
             | "var" { FieldDecl ";" }              (* starts a new field list *)
             | ClassVarDecl                         (* ch.15 *)
             | "type" { TypeDecl }                  (* 11.4.1 *)
             | "const" { ConstDecl }
             | MethodDecl
             | PropertyDecl                         (* ch.13; "class property": ch.15 *)
             | MethodResolution ;                   (* 14.2.2 *)
               (* each may carry attributes before it, ch.19 *)
MethodDecl   = [ "class" ] MethodHead ";" MethodDirectives ;
               (* "class operator": 9.3.1; "class constructor" / "class
                  destructor": ch.15; MethodDirectives - the directives and
                  their order: 11.1.3 *)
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
- ⚠️ *The implicit root.* A class with no heritage clause - `TFoo = class
  … end;` - is `class(TObject)`, so `TObject`'s members resolve **bare** in
  its own methods (`ClassName`, `Free`, `InitInstance`). Records and legacy
  `object` types have no implicit ancestor. The root is System's
  declaration, not the NAME `TObject`: a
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
  37.0, 2026-10-13. A forward repeated (`TA = class; TA = class;`) is E2004
  at the second, and the first is still the open one: a completion after
  them leaves `E2086` at it (dcc64 37.0, 2026-12-15).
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
  their own, as `class(TBase);` is - `TMessageBase = class abstract;` may be
  derived from at once, and a later `TD = class abstract ... end` beside
  `TD = class abstract;` is E2004.
- ⚠️ *The two short forms are a class's only.* A record, an object, a
  helper and an interface with an ancestor have neither a forward nor an
  ancestor-only declaration: `TR = record;`, `TO = object;`, `TO2 =
  object(TO1);`, `IB = interface(IA);`, `H = record helper for TR;`,
  `CH = class helper for TC;` are each `E2029 'END' expected but ';'
  found` at the `;`, where dcc ends the type (`IFoo = interface;` and
  `D = dispinterface;` with no ancestor are forwards, 14.1.1). dcc64 37.0,
  2026-12-02. When fields follow - `TR = record;` then `A: Integer;` and
  `end;` - that one E2029 is all: dcc reads them as the record's body
  (dcc64 37.0, 2026-12-02).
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
  compiles (where a type is incomplete inside its own declaration, for
  every kind of type: 3.3.2). dcc64 37.0, 2026-10-31. The rule decides a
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
- The `abstract` of `ClassModifier` does **not** block instantiation of the
  class (12.2.4); where the modifiers stand, and `sealed`: 12.2.5.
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
  found`). A word after a method that is no directive of the type's kind
  starts a field as well, and so does a directive out of its order (11.6,
  rule 2; 11.1.3). dcc64 37.0, 2026-11-21.
  A body left without its `end` meets the next type's head the same way:
  after a method or a property, `TB = class` under `TA = class procedure
  M;` is E2169 at `TB` (read as a field list); at the start of a body or
  after a field it is `E2029 'END' expected`. After an interface method the
  name is a directive (14.1.1). dcc64 37.0, 2026-12-02.
- ⚠️ *One error per field declaration, at its first name.* An error a field
  declaration earns as a declaration is reported once, at the first name
  of its list, whatever the number of names: `A1, A2: Integer;` in a
  `published` section is one `E2217 Published field 'A1' not a class or
  interface type` (13.2.1), `[weak] B1, B2: Integer;` one `E2584 Weak
  attribute only allowed on fields and variables of type class or
  interface: B1` (20.6.1), `C1, C2: Integer;` in a helper one `E2599 Field
  definition not allowed in helper type` (15.3.1), `procedure M; D1, D2:
  Integer;` one E2169 (dcc64 37.0, 2026-12-20). E2217, E2584 and E2599
  come again for every further declaration that earns them (`A1, A2:
  Integer; A3: Integer;` is two E2217, at `A1` and `A3`); E2169 alone is
  one per field LIST, as above. In a helper E2599 stands in E2169's place
  as well: a field after a method there is E2599, never E2169 (dcc64
  37.0, 2026-12-21); a helper's E2599 is raised for every identifier of
  the declaration and has `E2029 'END' expected` rows after it, of which
  the 10-column rule prints few - 15.3.1.
- A property's specifier sees only the fields and methods declared ABOVE
  the property, or inherited (`E2168`; `E2003` for `stored`) - the lookup
  is 13.1.1's.
- *AST:* `FieldDecl { names[], type, visibility }`.

### 11.1.3 Methods

| | |
|---|---|
| **Introduced** | Delphi 1 |
| **Deprecated** | - |
| **Status** | ✅ Current |

Procedures/functions bound to the class; the body is defined in the
`implementation` section, qualified by the class name. The directives after
the heading come in one order, and this section owns that order and which
directive goes with which; what each directive means is in its own section.

**Grammar**

```ebnf
MethodDirectives = [ "reintroduce" ";" ] [ "overload" ";" ]
                   [ BindingDirective ";" ]
                   { TailDirective ";" }
                   [ "abstract" ";" ] [ "final" ";" ] ;
                   (* in a class, record, object or helper body; an
                      interface's method (ch.14 umbrella) and a unit-level
                      routine (6.5.1) take their directives in any order.
                      Which of the words each kind of type takes: 11.6 *)
BindingDirective = "virtual" | "dynamic" | "override" | "message" ConstExpr ;
                   (* in an object: "virtual" [ ConstExpr ] alone - 11.5 *)
TailDirective    = "static" | "inline" | CallConv | "noreturn" | HintDirective ;
                   (* HintDirective: 2.5.2 *)
MethodDirective  = "virtual" | "dynamic" | "override" | "abstract" | "final"
                 | "reintroduce" | "overload" | "message" ConstExpr
                 | "static" | "inline" | CallConv | "noreturn" | HintDirective ;
                   (* any one of the words, where another chapter names
                      them without their order *)
```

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
- ⚠️ *Every directive's `;` is written in a type's body.* Where a unit-level
  routine may leave out the `;` after its last directive (6.1.2, 2.5.2), a
  method of a class, record, object, helper or interface may not: `procedure
  A; virtual` followed by the next member is `E2029 ';' expected but
  'PROCEDURE' found` - and so after `overload`, `deprecated`, `stdcall`,
  `inline` or `virtual; abstract`, before a `property`, a section word, a
  field (`';' expected but identifier 'F' found`, no E2169) or the `end`
  (dcc32 / dcc64 37.0, 2026-12-11).
- ⚠️ *A body cut short at `implementation`.* A class whose `end` is missing
  ends at the section word: `TTmp = class X: Integer;` followed by more
  types and the `implementation` reads the types as its fields (`',' or ':'
  expected but '='`) and stops at `'END' expected but 'IMPLEMENTATION'
  found`; the routine bodies after it are read as written, with nothing
  reported inside them (dcc64 37.0, 2026-12-11).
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
  (9.3.1). dcc64 37.0, 2026-11-23.
- ⚠️ *The qualifier is a type of this unit.* The first
  segment must name a class, record, object or helper type of this module
  visible where the header stands - by its declared name or by a plain
  alias of it (below) - at its written arity; otherwise `procedure
  X` is a plain procedure and the `.` is `E2029 ';' expected but '.'
  found`: an undeclared X (`procedure Zork.Foo`), another unit's type
  (`procedure TObject.Foo`), a nested type without its outer one
  (`procedure TI.IX` for `TOu.TI`), a generic without its parameters
  (`procedure TG.Foo` for `TG<T>`). That is the word `procedure`: the same
  header as a `function` is `E2023 Function needs result type`, as `class
  procedure` or `constructor` `E2003 Undeclared identifier: 'Zork'`, and a
  first segment naming no type - a variable, the program's own name - is
  `E2004 Identifier redeclared`. dcc64 37.0, 2026-12-11.
- *An alias qualifies as its target.* `TA = TC; TB = TA;` then
  `procedure TA.M` and `procedure TB.N` are the bodies of TC's M and N: the
  declarations are satisfied, no E2065 (6.1.2), and a member TC does not
  declare is the E2003 above. dcc64 37.0, 2026-12-11. A method body of an
  INTERFACE (`procedure IFoo.P; begin end;`) is `E2004 Identifier
  redeclared: 'IFoo'` at the dot (dcc64 37.0, 2026-12-16).
- The qualified body MAY omit the parameter list when it matches the
  declared header exactly - the rule of a forward-declared routine (6.1.2).
- ⚠️ *The order.* In a class, record, object or helper body the directives
  stand as `MethodDirectives` gives them: `reintroduce`, then `overload`,
  then at most ONE binding word (`virtual`, `dynamic`, `override`, `message
  N`), then the tail words (`static`, `inline`, a calling convention,
  `noreturn`, a hint directive) in any order among themselves, then
  `abstract`, then `final`. A word written after its place is not read as
  a directive: it starts a FIELD, `E2169 Field definition not allowed after
  methods or properties` at the word (`E2599 Field definition not allowed
  in helper type` in a helper) - rule 2 of 11.6. So are
  - a word of an earlier group after a later one: `overload; reintroduce;`,
    `virtual; overload;`, `override; overload;`, `override; reintroduce;`,
    `stdcall; virtual;`, `static; virtual;`, `inline; virtual;`,
    `deprecated; overload;`, `virtual; message 5;`;
  - a second binding word (`virtual; dynamic;`) and `overload` twice;
  - any directive word after `abstract` or `final`: `abstract; stdcall;`,
    `abstract; deprecated;`, `abstract; noreturn;`, `final; stdcall;`,
    `final; static;`, `final; abstract;`, either word twice. A RESERVED word
    there cannot start a field (`abstract; inline;`, `final; inline;`,
    `abstract; library;`): `E2029 'END' expected but 'INLINE' found`.

  Only the directives before the misplaced word are checked (`class
  procedure SP; static; virtual;` is the E2169 alone, no E2376), and what
  the compiler reports after the E2169 is its recovery from a field with no
  type, not a rule. In order, and compiling: `reintroduce; override;`,
  `virtual; stdcall; abstract;`, `virtual; noreturn; abstract;`, `virtual;
  deprecated; final;`. `varargs` is no directive in a type's body at all
  (E2169 after `cdecl;`; 11.6). An INTERFACE's method takes its directives in any
  order (`procedure M; stdcall; overload;` compiles), and so does a
  unit-level routine (`function F: Integer; inline; overload;`, `procedure
  P; deprecated; overload;`). Every ordered pair of reintroduce, overload,
  virtual, dynamic, override, message, static, final, abstract, inline,
  stdcall, deprecated, platform, experimental, noreturn, in an instance and
  a class method: dcc64 37.0, 2026-11-29.
- *Which directive goes with which* (dcc64 37.0, 2026-11-29):

  | Directive | Needs | Refused | Means |
  |---|---|---|---|
  | `reintroduce` | nothing - accepted where it hides nothing, and before `override` | - | 12.2.3 |
  | `overload` | nothing | - | 6.3.1 |
  | `virtual`, `dynamic` | - | by the kind of type: 11.6 | 12.2.1, 12.2.2 |
  | `override` | an inherited virtual method of its signature (E2137, E2037, E2170, E2352 - 12.2.1) | by the kind of type: 11.6 | 12.2.1 |
  | `message N` | an instance procedure of one by-reference parameter (E2138), an id in range and not repeated (E2139, E2140) | by the kind of type: 11.6 | 12.3.1 |
  | `static` | a class method | on an instance method, and after `virtual`, `dynamic` or `override`: `E2376 STATIC can only be used on non-virtual class methods` | 15.1.4 |
  | `inline` | - | after a binding word: `E2425 Inline methods must not be virtual nor dynamic` | 6.4.1 |
  | a calling convention, `noreturn`, a hint directive | - | - | 6.5.1, 6.8, 2.5.2 |
  | `abstract` | `virtual`, `dynamic` or `override` before it, else `E2167 Abstract methods must be virtual or dynamic` | with `final`: `E2371 ABSTRACT and FINAL cannot be used together` | 12.2.4 |
  | `final` | `virtual`, `dynamic` or `override` before it, else `E2351 Final methods must be virtual or dynamic` | with `abstract`: E2371 | 12.2.5 |

  `message N` is a binding word for the order and for `inline` (`message 8;
  inline;` is E2425 like `virtual; inline;`, `dynamic; inline;`, `override;
  inline;` and a class method's `virtual; inline;`), and no virtual slot
  for `abstract` and `final`: `message N; abstract;` is E2167, `message 8;
  final;` E2351, as `static; abstract;` and `static; final;` are.
  `abstract; virtual;` is E2167 at `abstract` - the word before it decides.
  `override; abstract;` and `virtual; final;` on the introducing
  declaration compile.
- *By the kind of method.* A class method takes `virtual`, `dynamic`,
  `override` and `abstract` like an instance method (`class procedure N;
  virtual; abstract;` compiles), `static` in their place, and no `message`
  (E2138). A constructor may be `virtual` and `abstract` (`constructor
  Create; virtual; abstract;` compiles). What a record's, an `object`'s, a
  helper's and an interface's method takes of all this is the table of
  11.6; a class constructor and a class destructor: 15.1.5.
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

The notes go in this order: the section words and where they are read,
which sections a type takes, what each section grants (the terms, two
principles, one table and its cases), the errors, `automated`. The hint for
a private member nothing uses is 11.2.2.

- ⚠️ *The section words are DIRECTIVES, not reserved words* (B.4.2): only
  inside the body of a class, a record, an object or a class or record
  helper do `private`, `protected`, `public`, `published`, `automated` and
  `strict` open a section (a helper's sections: dcc64 37.0, 2026-12-20). At unit
  or routine level they are ordinary names - `type Strict = Boolean;
  Automated = Byte; var Public: Integer; const Private = 2;` and a
  routine's `var Published, Protected: Integer;` compile, and another
  unit's `Public := Get` uses them. dcc64 37.0, 2026-10-13.
- ⚠️ *Inside a body the reading is positional.* At **member-start**
  position a bare `private`/`protected`/`public`/`published` is ALWAYS a
  section marker - `protected: string;` does not declare a field (E2029).
  In identifier-list **continuation** the same words are ordinary names:
  `on, protected, sealed, abstract: string;` compiles. Every NON-visibility
  directive word is a valid field name even at list start (`default, index:
  Integer;` compiles) - except `strict`, which at member start is always
  the prefix of `private` or `protected`: `strict: Integer;` is `E2375
  PRIVATE or PROTECTED expected` at the start of a class body, after
  `public`, and in a record, and so are `strict public`, `strict published`
  and `strict automated`. One E2375 per such marker, on its line, in a
  class, a record and an `object` alike; the second word still opens its
  section and the members under it raise nothing more. In a list
  continuation `strict` is an ordinary name (`a1, strict: Integer;`
  compiles), and a line break or a comment inside the marker changes
  nothing (`strict` newline `private`, `strict {c} protected`). dcc64 37.0,
  2026-11-29. `class` before a word that starts no class member (`class
  X: Integer;`) is `E2123 PROCEDURE, FUNCTION, PROPERTY, or VAR
  expected` at that word, and a class body left open where a `begin`
  follows is `E2029 'END' expected but 'BEGIN' found` at the `begin`
  (dcc64 37.0, 2026-12-02).
- *Which sections a type takes* is in the table of 11.6: a class all of
  them, an `object` no `published` and no `automated`, a record `[strict]
  private` and `public` alone, a helper all but `automated`, an interface
  none. The refusals read `E2184 PROTECTED section valid only in class
  types` (`PUBLISHED`, `AUTOMATED` in its place) at the word (dcc64 37.0,
  2026-11-29). An interface or a dispinterface has no sections at
  all: a section word at the start of its body is `E2210 'public' directive
  not allowed in in interface type` (sic); after a method the word is read
  as that method's directive (`E2070 Unknown directive: 'private'`), and
  so is `strict` (`procedure P; strict: Integer;` is `E2070 Unknown
  directive: 'strict'`); at the start of the body or after a property
  `strict` is a field's name, `E2209` (14.1.1) - `strict: Integer;` and
  `strict private` alike. dcc64 37.0, 2026-12-01
  (probe g5/c11_vis_interface_strict_name; `strict private`: 2026-12-21).
- *Members before the first section word* are `public` - `published` in a
  class that has RTTI (`{$M+}`; the rule is 13.2.1's).
- *The terms of an access.* A member M is declared in a type D, and D in a
  unit UD. An access is written at a SITE - a method, a unit-level routine,
  a declaration - and reaches M through a RECEIVER: the static type of the
  expression before the dot (`X.M`) or the type named there (`TX.M`); for
  a bare name, `Self.M` and `inherited M` the receiver is the type whose
  method the site is in.
- ⚠️ *Two principles.*
  1. *The unit is a friend.* A member of a section without `strict` is
     accessible from **all code of UD**, whatever the site and the
     receiver; there is no `friend` declaration. `strict` takes exactly
     that away.
  2. *Outside UD a `protected` member is judged by the receiver.* It is
     accessible through a class declared in the SITE's own unit - which
     the class the site is in normally is. That the site's class descends
     from D grants nothing by itself for a value; descent counts for
     `strict protected` and for an access through a type's name.
- *What each section grants:*

  | M's section | M is accessible when | Otherwise |
  |---|---|---|
  | `public`, `published`, `automated` | always - wherever D is | - |
  | `private` | the site is in UD | E2361 |
  | `strict private` | the site is in D's own declaration or methods, or in a type nested in D | E2361 |
  | `protected` | the site is in UD; or the receiver is a value of a class declared in the site's unit; or the receiver is a type's name and the site is in a method of a class descending from D | E2362 |
  | `strict protected` | the site is in a method of a class C that is D or descends from it, and the receiver is C itself - a bare name, `Self.`, `inherited`, a value `X: C` - or a type's name | E2362 |

  `E2361 Cannot access private symbol`, `E2362 Cannot access protected
  symbol`. `published` and `automated` differ from `public` in what is
  generated for the member (13.2.1; `automated` below), not in access. A
  nested type or constant is a member under these rules too (11.4.1).
- *The cases of `strict private`* (dcc32 37.0). "In D" includes what is
  nested in D and not what D is nested in: with `FVal` strict private in
  `TOuter`, a method of the nested `TOuter.TInner` compiles `A.FVal := 1`
  for `A: TOuter`, while TOuter reading the nested class's strict private
  member is `E2361 Cannot access private symbol TOuter.TInner.FIn`. A
  descendant has no access, in D's unit either.
- *The cases of `protected`* - TA in unit UA with a protected `P` and a
  protected class method `CP`, `TB = class(TA)` in unit UB (dcc64 37.0,
  2026-11-13):
  - *through a value.* In TB's method `Self.P`, a bare `P` and `X.P` for
    `X: TB` compile - the receiver is TB, a class of UB - and so does `X.P`
    for `X: TB` in the method of an unrelated class `TZ` of UB. `E2362`:
    `X: TA`; a sibling `X: TC2`, `class(TA)` of a third unit; `X: TE` where
    `TE = class(TB)` is declared in another unit; a value typed by a TYPE
    PARAMETER, which is no class of the unit (in `TOwnList<T: class>`'s own
    method `V.GetDisposed`, TObject's protected, on `V: T`, though `V.Free`
    compiles); a class-reference value (`C.CP`, `C: class of TA`).
  - *the empty descendant.* The rule makes a base class's protected
    members reachable from any unit that declares a descendant of it: with
    `TAccess = class(TA);` in the using unit, `TAccess(Obj).P` compiles for
    an `Obj: TA` - an unchecked cast (12.4.1) to a class of the site's
    unit.
  - *through a type's name* (a class method, a class var). In TB's method
    `TA.CP` compiles, and so does `TB2.SCP` for a strict protected class
    method of TA named through a descendant of TB. `E2362`: `TA2.CQ` of an
    unrelated TA2, and `TA.CP` in the method of a class that does not
    descend from TA.
- *The cases of `strict protected`* - `SP` strict protected in TA (dcc64
  37.0, 2026-11-13). In TB's method `Self.SP` and `X.SP` for `X: TB`
  compile. `E2362`: `X: TA`; `X: TB2`, TB2 = `class(TB)` declared in TB's
  own unit; a sibling `TC3 = class(TA)` of that unit; and every site
  outside a descendant, an unrelated class of the declaring unit included
  (`TSP.SX` from `TSU` beside it).
- ⚠️ *Exception: a GENERIC class's plain `protected` is not checked in a
  method body.* With `TNodeG<T> = class protected FX: Integer; end;` in
  another unit, a **method** of any class - unrelated, non-generic - may
  read and write `N.FX` on a `TNodeG<Integer>` or an open `TNodeG<T>`
  value; the same access from a unit-level routine or a program's main
  block is `E2362`. So a generic list's methods may assign the protected
  link fields of its generic node class, with no descent between the two.
  Only that cell is lenient: a generic's `strict protected` is refused in
  method bodies too, and a non-generic class's `protected` everywhere the
  table says. "A method body" is lexical: a record's method, a `class ...
  static` method, a routine nested in a method and an anonymous method
  written in one all count; an anonymous method in a program's main block
  does not. dcc32 / dcc64 37.0, 2026-10-15.
- *A member the table refuses is passed over, not reported, while the name
  has another member the site may reach* - the visibility exception of
  3.3.2, which holds after a dot as for a bare name. A qualified access then
  binds the other one and compiles: another overload of the set (a
  protected constructor beside public overloads of it), an ancestor's
  member behind a descendant's protected one of the name (`G.Equals(X)`
  reaches TObject's public `Equals` past a protected `Equals` of G's class;
  a public property past a descendant's protected redeclaration), the
  introducing declaration of an override that stands in a protected
  section, reached from the unit declaring the virtual. `E2361` / `E2362`
  is reported only when no such member exists. A `with` target's member the
  site cannot reach is passed over the same way (5.7): `with X2 do Q := 1`
  in TB's method, `X2: TA2` with a protected `Q`, writes the method's local
  `Q` and compiles. dcc64 37.0, 2026-11-13.
- *The name in E2361 and E2362* is the member's with its declaring type and
  every type around it: `TOuter.TInner.TDeep.FD`, `TPlain.FP`, `TR.FR` for
  a record; a plain type takes no unit (`TA.P`). An instance of a generic -
  the RECEIVER's, the type of the expression before the dot - is written
  with its unit in braces and every argument with its unit, an instance
  among the arguments without braces, the list without spaces:
  `{Unit1}TG<System.Integer>.FG`, `{Unit1}TG<System.string>.FG`,
  `{Unit1}TH<System.Byte>.TN.FN` for a type nested in one,
  `{UA}TG<UB.TLoc>.FG`, `{UA}TG<UA.TG<System.Integer>>.FG`,
  `{UA}TG<System.TArray<System.Integer>>.FG`,
  `{UA}TH<System.Byte,UB.TLoc>.FH`, `{UA}TG<UB.TOuter.TIn>.FG` for a nested
  argument type, `{UA}TG<System.Integer>.GP` in E2362 - the forms of a
  generic's name in messages are 16.3.2's. dcc64 37.0,
  2026-11-13.
- *What a `published` section may hold* - a field of a class or interface
  type only (`E2217`), no property of a pointer, plain procedural or array
  type (`E2188`) - and `W1055` for the section in a class without RTTI are
  13.2.1's. See also ch.19.
- ⚠️ *Legacy fifth visibility - `automated`:* a class's section for OLE
  Automation members (like `published` but generating Automation dispatch
  info). Its members are accessible like `public` ones, from another unit
  too. The word is a directive (B.4.2) and the section is deprecated: `W1000
  Symbol 'AUTOMATED' is deprecated` at the word, for each such section. It
  takes methods (a class method too), not fields - a field is `E2175 Field
  definition not allowed in OLE automation section` - and only a class has
  it (11.6); `strict automated` is E2375. dcc64 37.0, 2026-11-29
  (the warning and the access: dcc32 too). What the word is in a record
  and in a helper - a field's name - is 11.6's.
- *AST:* tag each member with `{ visibility, strict }`.

### 11.2.2 The unused private member hint (H2219)

| | |
|---|---|
| **Introduced** | Delphi 1 |
| **Deprecated** | - |
| **Status** | ✅ Current |

`H2219 Private symbol '%s' declared but never used`: a member of a
`private` or `strict private` section that no name in its unit is bound to.
Unlike H2164 (3.3.3) it is decided where names are BOUND, not on generated
code.

**Example**

```pascal
type
  TA = class
  private
    F: Integer;                  // H2219 Private symbol 'F' declared ...
    G: Integer;                  // silent: P's specifier names it
    property P: Integer read G;  // H2219 - nothing names P
  end;
```

**Semantics & parsing notes**

- *The rule.* A member is used when a name anywhere in the unit binds to
  it; the code holding the name need not run, nor survive: a use inside an
  unused private method counts, the method's own recursive call counts
  (`procedure TA.Recur; begin Recur; end;` is silent), a use in `if False
  then` and inside `SizeOf(F)` counts - none of 3.3.3's folding applies.
  The binding may stand in the member's own type's methods, in another
  type's or a unit-level routine's (`A.FUsedByOther`, a non-strict private
  member being accessible to the whole unit - 11.2.1), in the
  initialization part, in a property's `read` / `write` / `stored`
  specifier (so a field read only by an unused private property is silent
  while the property is reported), in a method resolution clause
  (`procedure I.M = Impl`), in a record constant's field list (`(FA: 1)`),
  in `@TA.M`, in the assignment of an event handler. Overloads are judged
  one by one: `OvB(1)` uses `OvB(A: Integer)` and leaves `OvB(A: string)`
  reported. dcc64 / dcc32 37.0, 2026-11-28.
- *Which overload a use is of* (dcc64 37.0, 2026-12-21). Each position
  uses one method of the set, and the others stay reported:
  - a call: the one its arguments choose, in the whole candidate set of
    6.3.3 - so `D.M(1)` that takes the ancestor's `M(X: Integer)` leaves
    every private `M` of the descendant reported, and a call that takes a
    helper's or a used unit's overload uses none of the class's;
  - the name alone where a value is read or as a statement: the overload
    a call with no argument takes. That is the statement `O.M;`,
    `inherited K;` and every value position of 6.6.1's list - `X := O.F`
    for a target of any type that is not procedural (`Q := R.Z` for a
    class reference, `P := O.GP` for a pointer), a typed inline variable,
    a condition, an index, an operand, a `for .. in` collection, a `[...]`
    element, an argument whose parameter takes a value, an intrinsic's
    argument, a `with` target, a qualifier (`O.E.Free`). Positions that
    list does not name, each a call as well: a comparison with `nil` (`if
    O.F = nil`), a name in parentheses (`X := (O.W)`; `PI := (O.N)` is
    `E2010`, the parentheses make it a call), a value cast (`Byte(O.C)`),
    an argument of a call through a procedural variable (`PV(O.K)`), a
    formatted `Writeln(O.Y:5)`, and `Exit(M)` whatever the result's type -
    in a function that returns a method pointer `Exit(M)` is `E2010` for a
    procedure `M`, where `Result := M` assigns it;
  - the name where a method pointer or a plain procedural value is due:
    the one whose signature is the type's, looked for in the set 6.3.3
    gives a procedural target - the name's own level alone where it
    declares one statically bound method of the name, the call's joined
    set otherwise. So with one `M(S: string); overload` in the class and
    only the ancestor's `M(X: Integer)` fitting, `PI := O.M` is the row
    6.6.1 gives for the level's first declared method (`E2010 Incompatible
    types: 'Integer' and 'string'`; `E2009 'Parameter lists differ'` over
    a parameterless one), and with two overloads in the class the
    ancestor's is the one taken (dcc64 37.0, 2026-12-22). The positions
    are an assignment (`PI := O.M`), a typed inline variable (`var P: TPI
    := O.N`), a function's result (`Result := O.N`), an argument
    (`Take(O.M)`), and an element of an open array constructor passed to
    an `array of TPI` parameter (`TakeArr([O.N])` - where `A := [O.M]` for
    a dynamic array variable is a call, `E2010` for a procedure). The
    argument of an OVERLOADED routine is the same: the routine's overload
    is chosen first and its parameter's type picks the method -
    `TakeOv(O.M)` with `TakeOv(P: TPI)` and `TakeOv(P: TPS)` uses `M(X:
    Integer)` (and is `E2251` when the set has a method for each), with
    `TakeMix(P: TPI)` and `TakeMix(X: Integer)` the method pointer's
    overload is taken, and so it is beside an overload that takes a method
    reference (`TThread.Queue(nil, Upd)` uses `Upd;`). A function with no
    parameters assigned to a `function: Integer of object` variable is the
    value itself (`FI := O.F` uses `F`);
  - `@T.M`: the FIRST declared method of the set, whatever the target's
    type (`QI := @T1.C` for a `procedure(X: Integer)` uses `C;` declared
    first and leaves `C(X: Integer)` reported). `@O.M` on an instance and a
    bare `@N` inside a method are `E2036 Variable required` for an
    overloaded method;
  - a property's `read` / `write`: the accessor of the specifier's shape
    (13.1.3) - a function of the index parameters, a procedure of them and
    the value, of two such setters the one whose value is of the
    property's type;
  - an interface the class lists: the method of the interface method's
    parameters alone (`IM(X: Integer)` of the interface uses `IM(X:
    Integer)` and leaves `IM(const S: string)` reported);
  - a method resolution clause `procedure I.RM = Impl` (14.2.2): the
    `Impl` of `RM`'s parameters, every other `Impl` staying reported - the
    one found in an ancestor too (`Impl` of a private section of an
    ancestor in the same unit). The clause takes the interface method away
    from the class's method of its own name: a private `RM` of the class,
    or of an ancestor that lists no interface of its own with it, is
    reported, overloaded or not. Where the INTERFACE overloads `RM`, the
    clause binds the FIRST `RM` the interface declares and no other
    (14.2.2): with `OM(X: Integer)` declared before `OM(const S: string)`,
    `procedure I.OM = Impl` uses `Impl(X: Integer)`, leaves `Impl(const S:
    string)` and the class's own `OM(X: Integer)` reported and keeps
    `OM(const S: string)` in use for the second, whatever the order of
    `Impl`'s declarations. A clause
    written for a derived interface (`procedure IDer.BM = Impl`, `BM`
    declared in `IBase`) binds the inherited method for `IDer`; the same
    class listing `IBase` too still answers `IBase.BM` with its own `BM`.
    One name may serve several clauses, each using the overload of its
    method's parameters;
  - a bare `inherited;`: the ancestor's method of the enclosing method's
    own parameters.
  ⚠️ Three positions use NONE of the set, every overload staying reported
  where nothing else uses it (a method that is alone but says `overload`
  counts as a set; one that is not overloaded is used by all three):
  - `Addr(T.K)`, for an instance method and for a static class method;
  - the name where a METHOD REFERENCE is due - `R := O.M` for `R` of a
    `reference to` type, `R := M` inside the class, a typed inline
    variable (`var R: TRI := O.M`), a function's result (`Result := O.M`),
    an argument of a routine that is not overloaded (`TakeRef(O.M)`) or
    whose overloads all take method references (`TakeOvR(O.M)`), a
    `reference to function: Integer` beside a function with no parameters
    (`RF := O.F`). Only the FIRST declared method of the set is looked at:
    with `M;` declared before `M(X: Integer)`, `R := O.M` for a `reference
    to procedure(X: Integer)` is `E2010 Incompatible types: 'TRI' and
    'Procedure of object'`, and `TakeOvR(O.M)` is `E2250`;
  - the function's own name assigned to as its result: `H := 1` in the
    body of an overloaded `H` uses neither `H` (in a function that is not
    overloaded the assignment alone keeps it from being reported).
  The argument of an overloaded routine is no such position by itself
  (above): it uses none only when a method reference is what the chosen
  overload takes.
- *Which members are judged.* Of a `private` or `strict private` section
  of a class, a record, an `object`, a class or record helper, generic or
  not, in either section of a unit or in a program: a field (each name of
  `F7, F8: Integer` by itself), a `class var`, a method of any kind -
  instance, class, `static`, constructor, destructor, `virtual`, `dynamic`,
  `abstract` - a property, a class property. Never: a nested constant or
  type (their own private members are judged in turn), a `class
  constructor` / `class destructor`, a method with a `message` directive,
  an `override` (`procedure AfterConstruction; override;` in a private
  section is H2269's alone, 12.2.1), the `Initialize` / `Finalize`
  operators; a member of a `protected` or wider section, and an
  interface's.
- *Uses that are not a name bound to the member:*
  - a method that implements an interface the class lists - or that a
    DESCENDANT declared in the unit lists, the method being found from
    there - is used by that list;
  - a member of a `private` section whose name a descendant in the same
    unit declares a METHOD or a PROPERTY under is used by that
    declaration, which looks the name up in the ancestors (the lookup of
    W1010, 12.2.3). So a private virtual method overridden below is
    silent, and so is `procedure M1;` or a field `FC` under a descendant's
    `procedure M1;` / `procedure FC;` / `property M1..`. Not a method
    declared `overload`: it is judged by its own uses whatever the
    descendants declare - `procedure M(X: Integer); overload; virtual;`
    overridden below and never called is reported, where the same method
    without `overload` is silent (dcc64 37.0, 2026-12-21). A descendant's
    FIELD of the name makes no such lookup, and a `strict private` member
    is not found by it: both stay reported; a same-named member of an
    unrelated class or of a helper changes nothing;
  - a class operator applied through its symbol (`R := 5`, `R + R`, `R =
    R2`) is used; one never applied is reported (`Implicit`, `Assign`).
    Each operator is judged alone (dcc64 and dcc32 37.0, 2026-11-30): of
    two `Implicit` overloads the one no conversion takes is reported, of
    `Explicit(Integer): T` and `Explicit(T): Integer` the one `T(5)`
    does not call; `NotEqual` is not used by `=`, `Positive` not by
    `-R`, `Dec` not by `Inc(R)`. An application inside a body of the
    type's own counts (`X + X` in its `Implicit`). `Initialize` and
    `Finalize` are never reported. A `strict private` operator is no
    operator outside its type - `I - I` there is `E2015 Operator not
    applicable to this operand type` - and unapplied inside it is
    reported.
- ⚠️ *Not uses:* a default array property reached by `[ ]` alone
  (`Self[I]` with `property Items[..]; default;` private is still `H2219
  .. 'Items'`); an attribute on the member; the implementation heading of
  the method itself.
- *The name in the message* is the member's; a generic method's with its
  type parameters and their constraints, no spaces: `G1<U>`, `G5<U,V>`,
  `G2<U:class>`, `G5<U,V:TA>`, `G4<U:constructor;V:record>`, `class` /
  `record` and `constructor` before the types (`G6<U:constructor,TBase>`
  for `<U: TBase, constructor>`), a constraint type of another unit
  qualified by that unit - the unit System itself apart
  (`GetList<T:Lib.Schema.TObj>`, `M5<T:System.Classes.TComponent>`,
  `G8<U:IInterface>`). H2164 names a generic method the same way (3.3.3).
- *Where it is reported, and the hint state:* at the member's name; the
  two tokens whose state decides, and that the hint is still reported
  after the unit's first error, are 1.3.6's.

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

- *A constructor is a method of a type:* its heading outside a structured
  type with a name of one segment - `constructor Create;`, `class
  constructor Create;`, `destructor Destroy;` at a unit's or a routine's
  level, or in an interface, which ends at its word (14.1) - names no
  type's method: `E2003 Undeclared identifier: 'Create'` at the name
  (dcc64 37.0, 2026-12-18).
- ⚠️ *Dual nature:* called on a **class** (`TCustomer.Create`) it allocates + runs
  the body + returns the instance; called on an **instance** - `inherited
  Create` in a descendant's constructor, or `A.Create` on an existing object -
  it only runs the body (no allocation): `A := TA.Create; A.Create;` runs the
  body twice on one object (dcc64 37.0, 2026-11-29).
- ⚠️ *An instance member reached with no instance.* Where a name finds an
  instance member - a field, a property, an instance method, a destructor
  - and there is no instance to apply it to, the member is FOUND (no
  E2003) and then refused by its kind, the same in every class-level
  context, for a class, a record and a helper alike (dcc64 37.0,
  2026-12-20):

  | Reached through | Field | Property | Method |
  |---|---|---|---|
  | a class-level routine - a class method (a bare name or `Self.X`), a `static` method of a class or a record, a class constructor, a class operator, a helper's class method, static or not; a class-reference value (`C.X`, `with C do X`); `inherited X` in a class method | `E2124 Instance member 'F' inaccessible here` | `E2233 Property 'P' inaccessible here` | `E2076 This form of method call only allowed for class methods or constructor` |
  | a type's name and a dot (`TC.X`, `TR.X`) | `E2096 Method identifier expected` | E2233 | E2076 |
  | scope alone, with no receiver: a member of an OUTER type named in a nested type's method, instance or class (11.4.1); `with TC do X` over a type's name | E2124 | E2124 | E2124 |

  A property is refused whatever its specifier is - read from a field or
  through a getter - and a constructor, a class method, a class var, a
  class property, a constant and a nested type are the type's own and
  compile in all three rows.
  - *Through the type's name* the row holds wherever the name stands - a
    plain routine, a method of the type itself, of a descendant (`TC.M` in
    `TD.X` is no inherited call) or of an unrelated class - and wherever
    the member is read: a field also inside `SizeOf(TR.X)`, `High(TR.A)`,
    `Length(TR.S)`, `Integer(TC.F)` and under `@TR.X` (through a
    class-reference value `SizeOf(C.F)` is the E2124 of the first row), a
    property inside `SizeOf(TR.PX)`, a method as a statement, a call, an
    operand (`TC.G + 1`, `if TC.G = 0`) and a value assigned to an
    Integer, a Variant or a Pointer (`Pt := TC.M`); a destructor is a
    method here (`TA.Destroy`). A method's ADDRESS is no call (`@TC.M`,
    `Addr(TC.M)` compile: 4.8), and a method pointer assigned from it is
    `E2010 Incompatible types: 'Procedure of object' and 'Procedure'`
    (6.6). dcc64 37.0, 2026-12-02.
  - *An old-style `object` differs* (11.5): `TAncestor.M` in a
    descendant's method is the inherited call and compiles, and any
    method through the type's name outside one is E2075, a class method
    too; its instance field through the type is E2096 all the same.
- ⚠️ *Where a constructor named through Self is E2382* (dcc64 37.0,
  2026-12-02): a constructor of the class, an ancestor's or a record's,
  named bare (`Create;`, `Create(1);`, `X := Create;`), as `Self.Create`
  or under `with Self do`, is `E2382 Cannot call constructors using
  instance variables` in an instance method that is no
  constructor - a procedure, a function, a destructor - and in a routine
  nested in a constructor or an anonymous method written in one, since
  neither is the constructor's own body. In the constructor's own body it
  is the call that runs the constructor on the object (`Create(1)` in
  `constructor Create;` compiles), and in a class method it builds a new
  object (`class procedure CM; begin Create; end` compiles) - but not in a
  `static` one, which has no class (`class function Make: TC; static;
  begin Result := Create; end` is E2382). `inherited Create` in a plain
  method compiles, and so does `O.Create` for another variable `O` of the
  class. A routine of the name that is no constructor (`procedure
  Create(X: Integer); overload;` beside an ancestor's constructor, called
  as `Create(1)`) is a plain call. Probed as `type TC = class constructor
  Create; procedure M; end` with each body above, and `TR = record`.
  The name need not be called: its address (`P := @Create`, `@Self.Create`),
  a method pointer assigned (`F := Create` for `F: function: TC of
  object`) and `NameOf(Create)` are E2382 too. Under `with` the name goes
  to the target that has it, the last listed first: `with Self do Create`
  and `with Self, R do Create` (R a record with no `Create`) are E2382,
  `with Self do Create` in a constructor's own body or a class method
  compiles. A record's `static` class method is E2382 alike (`class
  function Make: TR; static; begin Result := Create(1); end`), and so is a
  routine nested in any static one. The one place a bare constructor
  name is no call through Self is the second argument of `New` and
  `Dispose` (11.5): `New(Next, Init)`, `Next := New(PNode, Init)` and
  `New(Result, Init(1))` name the constructor of the pointer's `object`
  type, in an `object`'s own method as in a class's, and compile even when
  the method's own type has a constructor of the name (dcc64 37.0,
  2026-12-02, probed as `type TNode = object Next: PNode; constructor
  Init; procedure Grow; end` with `procedure TNode.Grow; begin New(Next,
  Init); end`, `TC = class FP: POb; procedure M; end` with `New(FP,
  Init)` and `New(Self.FP, Init)`, and each `with` and `static` body
  above). Which constructor a name with no arguments calls is the
  overload walk of 6.3.3.
- Fields are zero-filled **before** the constructor body runs. If the constructor
  raises, the **destructor is called automatically** on the partially built object
  (ch.18 interaction).
- ⚠️ *`W1029 Duplicate constructor 'TA.CreateB' with identical
  parameters will be inaccessible from C++`* (`DUPLICATE_CTOR_DTOR`) is
  reported by dcc64 WITHOUT C++ output - for the types of a unit's
  interface section. The one message of this group the compilers differ
  in: dcc32, dccosx64, dccaarm64, dcciosarm64 and dccosxarm64 are silent
  on the same units and say it under C++ output alone (dcc32 `-JPHNE`,
  every row twice). For dcc32 that is: any `-J` switch that asks for
  object files or headers - `-J`, `-JP`, `-JPH`, `-JPHN`, `-JPHNE`,
  `-JPE`, `-JH`, `-JHNE` give dcc64's rows on every unit tried - but not
  `-JL`, the package form, which leaves a unit compiled on its own
  silent; and the units a PACKAGE contains, with no switch at all
  (`package P; contains U;` compiled by dcc32 reports U's rows). In a
  project file the switch is `DCC_CBuilderOutput`, whose value is the
  switch's letters (`JPHNE`; `All` is `-JL`, `None` none). dcc32 and
  dcc64 37.0, 2026-11-30. A class or a record (a nested one as `TOu.TIn.N2`), not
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
  program's types, the implementation section's, a generic's. A virtual
  constructor, an overloaded one and a `reintroduce`d one are compared
  like any other (`CreateBase(AOwner: TComponent; ASave: Boolean = True)`
  and `Create(AOwner: TComponent; AShow: Boolean); reintroduce; overload`
  are a pair; a `const X: string` and a `const X: JsonString` of an alias
  too). The rows come when the unit is complete - where, and that the
  state is the one at the unit's final `.`: 1.3.6. Under `-JPHNE` dcc64
  prints every row five times. dcc64 37.0 and the compilers named,
  2026-11-27.
- ⚠️ *Calling `inherited Create` is OPTIONAL:* a descendant's constructor
  that never calls it compiles with no error or hint; the ancestor
  constructor's body then does not run, and what it would have set stays
  zero-filled (12.1.2 is the mechanism). dcc32 37.0.
- ⚠️ *The word `constructor` marks the method, not the name `Create`:*
  with `TFoo = class(TObject) constructor Init; end;` both `TFoo.Init` and
  the inherited `TObject.Create` construct a TFoo - `Init` neither hides
  nor replaces `Create`; only a constructor named `Create` of the class's
  own does. dcc32 37.0.
- *`AfterConstruction` and `BeforeDestruction`,* virtual methods of
  `TObject`, are called after the outermost constructor returns and before
  the outermost destructor starts (18.6.1).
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
    refused by the table of 11.3.1 (`E2124 Instance member 'FX'
    inaccessible here` for a field); a `class ... static`
    method has none (`E2003 Undeclared identifier: 'Self'`); an `object`'s
    class method has the instance (11.5);
  - a record's method: the record itself, as a variable - `Self :=
    Default(TR)` compiles and changes the caller's record;
  - a helper's method: the value of the extended type (15.3.1);
  - a routine nested in a method, and an anonymous method written in one:
    the enclosing method's `Self`;
  - a unit-level routine: no `Self` - the name is undeclared there (E2003)
    and free to declare (`procedure P(Self: Integer)` compiles); so are
    the main block, a routine nested in a unit-level one, a `class
    operator` with parameters (`Self.X` in a record's `Initialize(out
    Dest: TM)` or `Assign`: E2003 - a parameterless `class operator
    Initialize;` / `Finalize;` has the record as its `Self`, 9.4.2), a
    class constructor and a class destructor, any class method of a record
    (static by rule: one written without `static` is E2398 and has no
    `Self` either) and, inside `with O do`, a target with no member `Self`
    (dcc64 37.0, 2026-12-02; the operators, class constructors and record
    class methods 2026-12-15).
- *`Self` as a value converts as a value of its type* (2.6.1): in a class's
  instance method it is the class - `C := Self` and `OnlyC(Self)` for a
  `TFooClass = class of TFoo` are `E2010 Incompatible types: 'TFooClass'
  and 'TFoo'`, `S := Self` E2010 'string' and 'TFoo'; in a helper's method
  the extended type (`S := Self` in a helper for Integer: 'string' and
  'Integer'); in a record's method the record. In a class method it is a
  class reference dcc names `class of TFoo` (`I := Self`: 'Integer' and
  'class of TFoo'; `GC := Self` compiles). The same in a nested routine and
  an anonymous method. dcc64 37.0, 2026-12-18.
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
  across units: with `TInner` declaring nested `TDeep` and `TSub =
  class(TInner)` declaring nothing, `class(TBase.TSub.TDeep)` compiles - a
  heritage clause may name its ancestor so.
  This is the qualified counterpart of the bare-name reach described below.
- A nested CLASS's own methods are implemented with the FULL qualified chain,
  one segment per nesting level: `procedure TGrid.TCell.Method;` (not just
  `TCell.Method;`) - each segment is resolved inside the PREVIOUS segment's member
  scope (`TGrid` at unit scope, `TCell` inside `TGrid`'s scope), not all at
  unit scope: a nested class's own name is invisible outside its outer
  class. See `06-routines.md` `ImplName` (arbitrary dotted chain) and
  16.3.5 (each segment carries its own type parameters) for the same rule
  under generics.
- ⚠️ *The DECLARATION of a nested type sees the members of every class it is
  nested in - and of each of those classes' ANCESTORS.* The same reach as the
  method-body rule below, one step earlier: it applies to the heritage clause
  itself. With `TBase` declaring nested `TInner` and a const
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
  37.0, 2026-10-07). The NESTING is what opens the ancestry: TDer's own
  declaration does not see TBase's members at all (`E2003` - §3.3.2,
  "Outside a routine body").
- ⚠️ *The body of such a method sees the members of EVERY qualifier segment -
  and of each segment's ANCESTORS.* Not just the innermost class's own
  inheritance chain: a method `TOuter.TState32.TFlag32.ShouldExit` may use
  `TFlagSet`, a private nested type of `TState` - the ancestor of the
  MIDDLE segment (`TState32 = class sealed(TState)`). Precedence stays
  innermost-first: the inner
  segment's own ancestry is searched before the outer segments', and the
  outer segments come only after the unit's own declarations made so far
  (§3.3.2, step 5: the unit's `KO = 30` over the outer type's `KO = 3`;
  dcc64 37.0, 2026-10-07).
  One refinement (dcc32 37.0): the OUTER segments contribute name
  VISIBILITY, not a `Self` - an outer segment's (or its ancestor's) CLASS
  function/var/const is callable bare from the nested method's body, while
  its INSTANCE members - fields, properties and methods alike - resolve
  but fail with `E2124 Instance member 'F' inaccessible here` (there is no
  enclosing-class instance to call them on; the third row of 11.3.1's table).
  The class-side case reaches across units: a nested class's method calls
  bare a class function of the OUTER class's ancestor declared in another
  unit.
- A member, an inherited one included, hides a predefined name of System
  in the whole method body, declarations included (3.3.2, steps 3
  and 7): with an inherited `property Text: string`, `Text.IsEmpty` in a
  descendant's method is the property, and `var F: Text;` there is `E2007`
  - the property hides the file type (10.2.1) in a type position too, and
  is no type there (3.3.2). dcc32 37.0.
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
ObjectType = "object" [ ClassModifier ] [ Heritage ] ClassBody "end" ;
             (* ClassModifier, Heritage, ClassBody: the chapter umbrella. The
                heritage is read as a class's - the ancestor, an object
                type, then interfaces. Which members, method directives and
                sections an object takes of a class's: 11.6 *)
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
- ⚠️ *The body is a class's, less what the table of 11.6 takes away:*
  fields precede methods (E2169, 11.1.2); unlike a record, a **variant
  part is not allowed at all** - a `case` ends the type, `E2029 'END'
  expected but 'CASE' found`; there is no `published` and no `automated`
  section (E2184) and no `class operator` (E2123); and of the binding
  directives an object's method takes `virtual` alone (below).
- ⚠️ *No implicit root, and a heritage read as a class's.* An `object`
  with no heritage has no ancestor at all - not `TObject`, which a `class`
  gets (11.1.1): with `TO1 = object A: Integer; end`, `O.ClassName` and
  `O.Free` are `E2003 Undeclared identifier` (dcc64 37.0, 2026-10-10). The
  first entry of a heritage is the ancestor, an object type (`E2019
  Object type required` for anything else, 12.1.1); a later entry is read
  as an interface the object implements: `object(TO1, TO1)` and
  `object(TO1, Integer)` are `E2205 Interface type required`, and `TO2 =
  object(TO1, IInterface) X: Integer; end` is three `E2291 Missing
  implementation of interface method IInterface.QueryInterface`
  (`_AddRef`, `_Release`) - with the three methods declared it compiles
  (dcc64 37.0, 2026-12-20; E2205 and the compiling form 2026-12-21). The
  modifiers `abstract` and `sealed` stand as in a class (12.2.5). An
  object type takes no type parameters: `TG<T> = object end` is `E2508
  Type parameters not allowed on this type` (dcc64 37.0, 2026-12-20).
- ⚠️ *`virtual` is the one binding directive.* A descendant object
  overrides by saying `virtual` again (12.2.1). `override` and `dynamic`
  are no directives in an object: `procedure M; override;` and `procedure
  D; dynamic;` read the word as a field after a method - E2169, then
  `E2029 Type expected but 'END' found` where the body ends - and
  `message` is none either: `procedure Ms(var X: Integer); message 5;` is
  a syntax error (`E2029 Expression expected but 'END' found` when the
  body ends there, `E2070 Unknown directive: 'Q'` at a `procedure Q;`
  after it). The other directives are a class's, in a class's order:
  `reintroduce`, `overload`, `static`, `inline`, a calling convention, a
  hint directive, `abstract`, `final` (`virtual; final;` on a descendant's
  method compiles). dcc64 37.0, 2026-12-20.
  `virtual` may carry a number - Turbo Pascal's indexed virtual method:
  `procedure M; virtual 5;` compiles in an object, on a class method and a
  destructor too, with any integer constant expression (`virtual 1 + 1`,
  `virtual -1`, two methods with one number); `virtual 'a'` is `E2010
  Incompatible types: 'Char' and 'Integer'`, and in a CLASS `virtual 5` is
  `E2029 ';' expected but number found`. An object's constructor is not
  virtual: `constructor Init; virtual;` is `E2062 Virtual constructors are
  not allowed`. dcc64 37.0, 2026-12-20 (the forms of the number and E2062:
  2026-12-21).
- ⚠️ *A class method of an object has the INSTANCE as its `Self`.* In
  `class procedure TO1.CP`, `I := Self` is `E2010 Incompatible types:
  'Integer' and 'TO1'`, and a bare field or instance method compiles
  (`F := 1`, `M`); only a `class ... static` method has no `Self` (`F :=
  1` there is E2124, 11.3.1). So an object's class method is called on an
  instance (`O.CP`), and through the type's name - `TO1.CP`, a static
  `TO1.CS` and a class function's value alike - it is `E2075 This form of
  method call only allowed in methods of derived types` outside the
  methods of a descendant, where `TO1.CP` and `TO1.M` are the inherited
  call. dcc64 37.0, 2026-12-20 (the static method and the descendant:
  2026-12-21).
- *Everything else about the ancestry is a class's* (12.1.1, 12.1.2, 13.1.1;
  dcc64 37.0 compiles all of it): `inherited Val.A` in `TO2 = object(TO1)` types the ancestor's
  `Val`; `with Get do` in a TO2 method, where TO2's own `Get(A: Integer)`
  is an `overload` of TO1's parameterless `Get: TR1`, opens TR1; and a bare
  `property X;` redeclaration in `TDerObj = object(TBaseObj)` is the
  ancestor's property with its type (`D.X.Foo`, `with D.X do`).
- *The extended `New` / `Dispose`* (Turbo Pascal's): `New(P, Init)`,
  `New(P, InitN(5))`, the function form `B := New(PBaseObj, Init)` and
  `Dispose(P, Done)` run a constructor (for Dispose, a destructor) of the
  POINTEE of `P`; the first argument is 10.1.3's. The second argument is
  read as a NAME - an identifier, then its own argument list - and looked
  up in the pointee's members alone: its ancestry included, in another
  unit too, and never in the caller's scope (with a global `procedure
  Init` declared, `New(B, Init)` still runs `TBaseObj.Init`; dcc32 / dcc64
  37.0, 2026-10-13). What it finds decides, at the second argument, in the
  procedure and the function form alike (dcc64 37.0, 2026-12-21):

  | The pointee | `New`: a constructor | a member that is none | no member | `Dispose`: a destructor | a member that is none | no member |
  |---|---|---|---|---|---|---|
  | an `object` | compiles | E2079 | E2601 | compiles | E2080 | E2602 |
  | a record | compiles (`New(R, Init(1))`) | E2079 | E2601 | E2019 | E2019 | E2019 |
  | anything else - a class, an Integer | E2467 | E2467 | E2467 | E2019 | E2019 | E2019 |

  `E2079 Procedure NEW needs constructor` (a plain method, a destructor,
  a field), `E2080 Procedure DISPOSE needs destructor` (a constructor, a
  plain method, a field), `E2601 Procedure NEW needs constructor
  identifier of 'TDerived', but undeclared identifier 'Nope1' found`,
  `E2602 Procedure DISPOSE needs destructor identifier of 'TO1', but
  undeclared identifier 'Nope' found`, `E2467 Record or object type
  required` - New's alone - and `E2019 Object type required`, which is
  Dispose's answer for every pointee that is no object, whatever the
  second argument names.
  - *The function form* takes a pointer TYPE as its first argument, and
    its value has that pointer type (`SizeOf(New(PBaseObj, Init)^)` is the
    object's size); a descendant's pointer type works there too (`B :=
    New(PDerived, InitA(9))`). dcc64 37.0, 2026-10-31.
  - *Anything but a name* as the second argument is a syntax error
    whatever P points to: `New(P, 1)`, `New(P, nil)`, `New(P, (1))`,
    `New(P, -1)`, `New(P, @I)` and `P := New(PR, 'a')` are `E2029
    Identifier expected but X found`, `Dispose(P, 1)` and `Dispose(P,
    'a')` `E2029 ')' expected but X found`, at that argument. Both take
    two arguments at most: `New(O, Init, 1)` and `Dispose(O, Done, 1)` are
    `')' expected but ',' found` (dcc64 37.0, 2026-12-11).
  - The second argument is the pointee's member even inside a method whose
    own type has a constructor of the name: `New(Next, Init)` in an
    `object`'s method and `New(FP, Init)` in a class's are no call through
    Self (11.3.1, E2382). Which members the pointee has is known only from
    its whole ancestry: with an ancestor in a unit that cannot be read, dcc
    stops at that unit (F2613) and judges no second argument.
- *AST:* `ObjectType { … }` (value-type OOP node).

---

## 11.6 Members and method directives by kind of type

| | |
|---|---|
| **Introduced** | Delphi 1; records with methods and helpers Delphi 2006 |
| **Deprecated** | - |
| **Status** | ✅ Current |

A class, a record, an `object`, a class helper, a record helper and an
interface have one body grammar - `ClassBody` of the chapter umbrella - and
each kind takes its own selection of the members, the method directives and
the section words. Three rules and one table give the selection; the
sections of each construct keep what the table does not decide.

**Semantics & parsing notes**

- ⚠️ *Rule 1 - a reserved word that starts no member of the kind ends the
  type:* `E2029 'END' expected but 'X' found` at the word, and what dcc
  says after it is its recovery. So for `resourcestring`, `label`,
  `threadvar`, `inherited`, `initialization`, `exports` and `if` in every
  kind of body, at its start or after a member; for `case` everywhere but
  in a record, where it opens the variant part (9.1.3); for `var` in a
  helper and an interface; for `class`, `type`, `const`, `constructor` and
  `destructor` in an interface. A reserved word that is a directive is no
  exception where no directive is read: `abstract; inline;` in a class
  (11.1.3) and `procedure M; inline;` in an interface are `'END' expected
  but 'INLINE' found`. dcc64 37.0, 2026-12-20.
- ⚠️ *Rule 2 - after a method's `;` only the NEXT directive of the kind's
  `MethodDirectives` (11.1.3) is read as a directive.* Any other
  identifier - an unknown word, a directive the kind does not take, a
  directive out of its order - starts the next member, and a member that
  starts with an identifier is a field: `E2169 Field definition not
  allowed after methods or properties` in a class, a record and an object,
  `E2599 Field definition not allowed in helper type` in a helper (`procedure
  M; Foo;`). A section word there opens its section. An INTERFACE has no
  order and no fields after a method: every identifier after the `;` is
  read as a directive, `E2070 Unknown directive: 'Foo'`. dcc64 37.0,
  2026-12-20.
- ⚠️ *Rule 3 - `abstract` and `final` need `virtual`, `dynamic` or
  `override` before them in every kind:* without one they are `E2167
  Abstract methods must be virtual or dynamic` and `E2351 Final methods
  must be virtual or dynamic` - in a record and a helper too, where the
  binding word itself is refused, and on a `class operator`. dcc64 37.0,
  2026-12-20.
- *The table.* `ok` - the member or the word is taken; a code - the error,
  at the member's line; R1 and R2 - the word is not read at all and the
  rule above gives the error (dcc64 37.0, 2026-12-21: every cell compiled
  as one declaration of its own):

  | Member or word | class | record | `object` | class helper | record helper | interface |
  |---|---|---|---|---|---|---|
  | an instance field | ok | ok | ok | E2599 | E2599 | E2209 |
  | a `var` section | ok | ok | ok | R1 | R1 | R1 |
  | `class var`, `type`, `const` | ok | ok | ok | ok | ok | R1 |
  | a property | ok | ok | ok | ok | ok | ok |
  | a generic method | ok | ok | ok | ok | ok | E2535 |
  | a variant part | R1 | ok, as the last member | R1 | R1 | R1 | R1 |
  | a class method that has a `Self` (no `static`) | ok | E2398 | ok - `Self` is the instance (11.5) | ok | E2398 | R1 |
  | `static` on an instance method | E2376 | E2376 | E2376 | E2376 | E2376 | E2070 |
  | a constructor with no parameters | ok | E2394 | ok | ok | E2394 | R1 |
  | a destructor | ok | E2465 | ok | E2295 | E2295 | R1 |
  | `class constructor`, `class destructor` | ok | ok | ok | ok | ok | R1 |
  | `class operator` | E2123 | ok | E2123 | E2123 | ok | R1 |
  | `virtual` | ok | E2379 | ok, also `virtual N` (11.5) | ok | E2598 | E2070 |
  | `dynamic` | ok | E2379 | R2 | ok | E2598 | E2070 |
  | `override` | ok, or 12.2.1's E2137 / E2170 / E2037 / E2352 | E1025 | R2 | as a class | E2475 | E2070 |
  | `message N` | ok | E2379 | a syntax error (11.5) | ok | E2598 | E2070 |
  | `abstract`, `final` with no binding word | E2167, E2351 | the same | the same | the same | the same | E2070 |
  | `virtual; inline` | E2425 | E2379 | E2425 | E2425 | E2598 | E2070 |
  | `reintroduce`, `overload`, `inline`, a calling convention, `noreturn`, a hint directive | ok | ok | ok | ok | ok | 14.1.1 |
  | `varargs`, `forward`, `external`, `assembler` | R2 | R2 | R2 | R2 | R2 | E2070 |
  | `private`, `strict private`, `public` | ok | ok | ok | ok | ok | E2210; `strict private`: E2209, then Fatal E2226 |
  | `protected`, `strict protected` | ok | E2184 | ok | ok | ok | E2210; `strict protected`: E2209, then Fatal E2226 |
  | `published` | ok | E2184 | E2184 | ok | ok | E2210 |
  | `automated` | ok, W1000 (11.2.1) | a field's name | E2184 | a field's name: E2599 | a field's name: E2599 | E2210 |
  | `strict public` (and `strict` before any other word, 11.2.1) | E2375 | E2375 | E2375 | E2375 | E2375 | a field: E2209, then Fatal E2226 |

- *The messages of the table:* `E2209 Field declarations not allowed in
  interface type`; `E2535 Interface methods must not have parameterized
  methods`; `E2398 Class methods in record types must be static`; `E2376
  STATIC can only be used on non-virtual class methods`; `E2394
  Parameterless constructors not allowed on record types` (and E2471,
  9.2.2); `E2465 A record cannot introduce a destructor`; `E2295 A class
  helper cannot introduce a destructor` - a record helper's too; `E2123
  PROCEDURE, FUNCTION, PROPERTY, or VAR expected` at the word `operator`;
  `E2379 Virtual methods not allowed in record types`; `E2598 Virtual
  methods not allowed in record helper types`; `E1025 Unsupported language
  feature: 'override'`; `E2475 'override' directive not allowed in record
  helper type`; `E2425 Inline methods must not be virtual nor dynamic`;
  `E2184 PROTECTED section valid only in class types` (`PUBLISHED`,
  `AUTOMATED`); `E2210 'public' directive not allowed in in interface
  type` (sic); `E2375 PRIVATE or PROTECTED expected`.
- *What the cells leave out:*
  - a record takes `virtual N` no better than `virtual` (E2379), and after
    its E2379 or a record helper's E2598 an `abstract` or `final` is not
    read as a directive (`virtual; abstract;` in a record: E2379, then the
    syntax errors of a field with no type);
  - `automated` in a record is `E2169 Field definition not allowed after
    methods or properties` on the word's line - at the start of the body,
    after a field or before a method alike, as a field's name too
    (`record automated: Integer; end`) - and dcc then stops: `Fatal: E2226
    Compilation terminated; too many errors`;
  - an interface reads `strict` as a field's name: `strict private`,
    `strict protected` and `strict public` there are E2209, not E2210,
    and dcc then stops with `Fatal: E2226 Compilation terminated; too
    many errors` (11.2.1; dcc64 37.0, 2026-12-21); after a method
    every section word is that method's unknown directive (rule 2);
  - a record helper takes no ancestor, and what else a helper adds or
    refuses - the sections' meaning, what a field raises - is 15.3.1's
    (`class destructor ...; virtual;` in a class helper is the E2291 of
    15.1.5); an interface's own directives are
    14.1.1's.
- *AST:* none of its own - the member nodes of each kind.
