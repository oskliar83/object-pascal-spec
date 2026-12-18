# 19 - RTTI & Attributes

Run-time type information and custom **attributes** - the latter being the only
part with real *syntax* (the `[Attr(...)]` annotations, told apart from
set/array constructors and GUIDs by position).

Shared productions (`TypeRef`, `Expression`) → [Appendix B](B-lexical-grammar.md).

## Chapter grammar umbrella

```ebnf
(* AttributeGroups, AttributeGroup, Attribute: 19.3.2 *)
RttiDirective  = "{$RTTI" RttiVisibilitySpec "}"
               | "{$M" ( "+" | "-" ) "}"
               | "{$TYPEINFO" ( "ON" | "OFF" ) "}" ;      (* the long form of $M, 19.1.1 *)
RttiVisibilitySpec = [ "EXPLICIT" | "INHERIT" ] { RttiClause } ;
                 (* not empty; each clause at most once *)
RttiClause     = ( "METHODS" | "FIELDS" | "PROPERTIES" ) "(" ConstExpr ")" ;
                 (* ConstExpr: a TVisibilityClasses constant *)
```

The mode word is optional and comes first; the clauses follow in any order,
each at most once, with nothing between them. `EXPLICIT` or `INHERIT` alone
is legal, and so is a clause with no mode word (`{$RTTI METHODS([vcPublic,
vcPublished])}`). Every other shape is `E1030 Invalid compiler directive:
'RTTI'`: a bare `{$RTTI}`, an unknown clause word, a repeated clause, a mode
word after a clause (`{$RTTI FIELDS([]) EXPLICIT}`), two mode words
(`EXPLICIT INHERIT`), a comma between clauses, a clause with no parentheses
(`FIELDS`) or with unbalanced parentheses (`FIELDS(([vcPublic])`). A bracket
left open before the directive's own closing brace (`FIELDS([vcPublic}`) is
`E2029 ']' expected but identifier '}' found` instead, and empty parentheses
(`FIELDS()`) `E2029 Expression expected but ')' found` (dcc64 37.0,
2026-12-01, probed as `{$RTTI FIELDS([vcPublic}` and `{$RTTI FIELDS()}`
at a program's head). The argument is an ordinary constant
expression of the set type, resolved like code - a set constructor
(`[vcPrivate..vcPublished]`, `[]`), a constant
(`FIELDS(DefaultFieldRttiVisibility)`, one declared above), an expression
(`[vcPublic] + [vcPrivate]`). An undeclared name in it is E2003
(`[vcBogus]`); a value of another type, there or inside the brackets
(`FIELDS(5)`, `FIELDS('x')`, `FIELDS([1])`), is `E2572 RTTI visibility set
constant expression of type System.TVisibilityClasses expected` - reported
beside the E2003 when a second element follows the undeclared one
(`[NoSuch1, NoSuch2]`) - and also when the argument is a bare undeclared name
(`FIELDS(NoSuchConst)`: `E2003 Undeclared identifier: 'NoSuchConst'` and the
E2572; dcc64 37.0, 2026-12-01, probed as `{$RTTI
FIELDS(NoSuchConst)}`). What the directive
means is in 19.2.1. dcc64 37.0, 2026-10-30, 2026-11-21.

---

## 19.1 Classic RTTI

### 19.1.1 `TObject` RTTI & `{$M}` published info

| | |
|---|---|
| **Introduced** | Delphi 1 (1995) |
| **Deprecated** | - |
| **Status** | ✅ Current |

Every object exposes `ClassType`, `ClassName`, `ClassParent`, `InheritsFrom`,
etc.; `published` members generate the classic RTTI used by streaming.

**Semantics & parsing notes**

- `{$M+}` / `{$TYPEINFO ON}` - one switch, two spellings - enables published
  RTTI for a class. The rule is per class: a class has it when it is
  declared in the `{$M+}` state or descends from a class that has it
  (`TPersistent` is declared so; with `{$M+} TBase = class end; {$M-} TDer =
  class(TBase) published ... end;` TDer's `published` section draws no
  W1055 - dcc64 37.0, 2026-11-29). A class declared under either spelling
  takes a `published` section without the `W1055 PUBLISHED caused RTTI
  ($M+) to be added to type` warning a plain class gets (dcc64 37.0,
  2026-10-30). What `published` does without `{$M+}` (W1055), the
  published-member type restrictions and the `{$M+}` default visibility are
  owned by §13.2.1.
- *Not parsing* beyond the directive; affects emitted metadata.

### 19.1.2 `TypeInfo` and types without type information

| | |
|---|---|
| **Introduced** | Delphi 1 (1995) |
| **Deprecated** | - |
| **Status** | ✅ Current |

The intrinsic `TypeInfo(T)` gives the address of the type's run-time
description; a type that has none cannot be asked.

**Example**

```pascal
type
  TColor = (Red, Green);          // has type information
  TFlag  = (fA = 1, fB = 3);      // assigned ordinals: none
var P: Pointer;
begin
  P := TypeInfo(TColor);
  P := TypeInfo(TFlag);           // E2134 Type 'TFlag' has no type info
```

**Semantics & parsing notes**

- The argument is a type name and the result is an untyped `Pointer`: ch.04
  4.11. One operand is read, and an operand that is no type - a variable, a
  literal, `nil`, a call, a set constructor (`TypeInfo(I)`, `TypeInfo(1)`,
  `TypeInfo(nil)`) - is `E2133 TYPEINFO standard function expects a type
  identifier`; what follows the one operand is a syntax error:
  `TypeInfo(1 + 2)` is `E2029 ')' expected but '+' found` and
  `TypeInfo(Integer, Integer)` `E2029 ')' expected but ',' found`, and
  `TypeInfo` with no parentheses is `E2029 '(' expected but ';' found`.
  `TypeInfo(string)` compiles (dcc64 37.0, 2026-12-01 and 2026-12-02, each
  probed as `PV := TypeInfo(...)` in a routine, `PV` a `Pointer`).
- *An enumeration with assigned ordinals has no type information:*
  `TypeInfo(TFlag)` for `TFlag = (fA = 1, fB = 3)` is `E2134 Type 'TFlag'
  has no type info`. Ordinary enumerations, subranges, sets, records, static
  arrays, procedural types, typed pointers and `Pointer`, the integer and
  real types all have it. dcc64 37.0, 2026-11-29. A set of such an
  enumeration has it too: `TypeInfo(TFS)` for `TFS = set of TFlag`
  compiles (kind `tkSet`, its `CompType` nil; dcc64 37.0, 2026-12-02).
- *What "assigned" means is the VALUES, not the `=`* (dcc64 37.0,
  2026-12-02): an enumeration has type information exactly when each
  value's ordinal is its position - 0, 1, 2, ... Written out to the same
  values it keeps it (`(a = 0, b = 1, c = 2)`, `(a, b = 1, c)`); any other
  ordinal loses it - a start above or below 0 (`(a = 1, b = 2)`,
  `(a = -1, b)`), a gap (`(a, b = 5)`, `(a = 0, b = 2)`), a reversed order
  (`(a = 1, b = 0)`): each is E2134.
- Published members need type information for their types; the restrictions
  that follow are owned by 13.2.1.

---

## 19.2 Extended RTTI

### 19.2.1 Extended RTTI & the `{$RTTI}` directive

| | |
|---|---|
| **Introduced** | Delphi 2010 |
| **Deprecated** | - |
| **Status** | ✅ Current |

The compiler emits a description of a type's fields, methods, properties
and attributes; the `{$RTTI}` directive controls which member visibilities
are described. Reading the description back at run time (`System.Rtti`) is
the library's.

**Example**

```pascal
{$RTTI EXPLICIT METHODS([vcPublic, vcPublished]) FIELDS([vcPrivate..vcPublished])}
```

**Semantics & parsing notes**

- ⚠️ The `{$RTTI …}` directive has a **structured argument grammar**
  (`EXPLICIT`/`INHERIT`, then `METHODS`/`FIELDS`/`PROPERTIES` with visibility
  sets); it decides the emitted metadata. The syntax is in the chapter
  umbrella.
- *What a directive governs* (dcc64 37.0, 2026-11-29). A unit has one
  current visibility set per member kind, at its start the defaults (next
  bullet), and a current mode, at its start `INHERIT`. A `{$RTTI}`
  directive replaces the sets it names, leaves the others as they are, and
  sets the mode when it has a mode word; it governs the types declared
  after it, to the end of the unit or the next directive, and nothing in
  another unit.
  - A **record** always takes the unit's current sets (it has no ancestor).
  - A **class** declared in the `EXPLICIT` mode takes the unit's current
    sets, whatever its ancestor has.
  - A **class** declared in the `INHERIT` mode takes its ANCESTOR's sets,
    wherever the ancestor was compiled, and the clauses of the directive
    add nothing to them: under `{$RTTI INHERIT METHODS([vcPrivate])}` a
    descendant of `TObject` still has RTTI for its public methods only, and
    a descendant of a class compiled under `{$RTTI EXPLICIT METHODS([])
    FIELDS([]) PROPERTIES([])}` has none for any member, in a unit with no
    directive as well.

  So `{$RTTI EXPLICIT METHODS([vcPrivate])}` followed later by `{$RTTI
  EXPLICIT FIELDS([vcPublic])}` leaves a type declared after the second
  with private methods and public fields: the second directive did not
  put METHODS back to its default.
- ⚠️ *The default sets differ by member kind:* with no `{$RTTI}` directive
  they are System's constants `DefaultFieldRttiVisibility =
  [vcPrivate..vcPublished]` and `DefaultMethodRttiVisibility =
  DefaultPropertyRttiVisibility = [vcPublic, vcPublished]`. A field is
  described at every visibility, a method or a property only when public
  or published: a `private` field is listed by `TRttiType.GetFields`, a
  `private` method and a `private` property are not listed by
  `GetMethods`/`GetProperties`. dcc32 37.0.
- ⚠️ *A `published` member always has extended RTTI, whatever the sets,*
  and the classic published RTTI (`{$M+}`, 19.1.1) does not depend on them
  either. Under `{$RTTI EXPLICIT METHODS([]) FIELDS([]) PROPERTIES([])}` a
  class's `published` field, property and method are still listed by
  `TRttiType.GetFields`/`GetProperties`/`GetMethods`, its `private` and
  `public` ones are not, and `GetTypeData(ClassInfo)^.PropCount` and
  `IsPublishedProp` report the `published` property as before. dcc32 37.0.
- ⚠️ *`{$RTTI}` cannot precede the `unit`/`program`/`library` header:* as
  the first line of a unit, before `unit Foo;`, it is `E2609 RTTI directive
  must be used after PROGRAM, UNIT or LIBRARY header`. dcc32 37.0.
- ⚠️ *A name in a clause is looked up where the directive stands*
  (dcc64 37.0, 2026-12-18): a constant above it (`const KV = [vcPublic,
  vcPrivate]; {$RTTI FIELDS(KV)}`), System's `DefaultFieldRttiVisibility`,
  qualified or not, a record's member constant `TRec.K` and an expression
  over them (`KV + [vcProtected]`) are read. A name not declared there is
  `E2003 Undeclared identifier` at the directive - a set element
  (`FIELDS([vcPublic, NoSuch3])`, `[vcPublic..NoSuch9]`) as well as the
  whole set (`FIELDS(NoSuchConst)`) - and a constant declared AFTER the
  directive is undeclared at it (`{$RTTI FIELDS(Later)}` NEWLINE `const
  Later = [vcPublic];`). One E2003 per directive, the first name's
  (`{$RTTI METHODS(NoSuch4) FIELDS(NoSuch5)}` and `FIELDS([NoSuch1,
  NoSuch2])` report the first alone).
  - What follows the E2003 is dcc's recovery, not a rule: `E2572 RTTI
    visibility set constant expression of type System.TVisibilityClasses
    expected` comes beside it or not by the spelling of the name
    (`METHODS(NoSuch4)` alone, `METHODS(NoSuchConst)` with it, the program
    otherwise the same), and dcc declares the undeclared name, so a
    constant of that name below is `E2004 Identifier redeclared: 'Later'`.
- `{$WeakLinkRTTI ON|OFF}` and `{$StrongLinkTypes ON|OFF}` are two further
  directives governing whether extended RTTI **survives smart-linking**:
  `$WeakLinkRTTI` lets the linker drop a type (and its RTTI) entirely when
  nothing in the program references it; `$StrongLinkTypes` forces the opposite
  - every type and its extended RTTI is linked in even if unreferenced.
  Both directives compile without error (`{$WeakLinkRTTI ON}
  {$StrongLinkTypes ON}` at the top of a program, dcc32 37.0); their effect
  on the linked output is not verified here.

---

## 19.3 Attributes

### 19.3.1 Attribute declarations

| | |
|---|---|
| **Introduced** | Delphi 2010 |
| **Deprecated** | - |
| **Status** | ✅ Current |

A custom attribute is a class descending from `TCustomAttribute`; instances are
attached to declarations and read back via extended RTTI.

**Example**

```pascal
type
  TableAttribute = class(TCustomAttribute)
    constructor Create(const AName: string);
  end;
```

**Semantics & parsing notes**

- An attribute class is an ordinary class; only its **usage** has special syntax
  (19.3.2). By convention the `Attribute` suffix may be omitted at the use site
  (`[Table('X')]` finds `TableAttribute`); the exact lookup order (suffixed
  name first) is in 19.3.4.

### 19.3.2 Applying attributes

| | |
|---|---|
| **Introduced** | Delphi 2010 |
| **Deprecated** | - |
| **Status** | ✅ Current |

Attributes are written in `[ ]` immediately **before the NAME** of the
declaration they annotate, inside its section. This section gives the
syntax and the positions. How the name is resolved is 19.3.4; how the
constructor is chosen and its arguments are checked, 19.3.5; which
declaration a group lands on and when it is left unattached (`E2289`),
19.3.6; what a bracket that names no attribute class yields, 19.3.7.

**Grammar**

```ebnf
AttributeGroups = AttributeGroup { AttributeGroup } ;
AttributeGroup  = "[" Attribute { "," Attribute } "]" ;
Attribute       = [ "Result" ":" ]                    (* the one target word *)
                  QualifiedIdent [ "(" [ ActualParams ] ")" ]
                | ?any other run of tokens up to "," or "]"? ;
                                                      (* W1074, dropped *)
```

`QualifiedIdent` (B.11), not `TypeRef`: an attribute class cannot be named
with type arguments. `[TA<Integer>]` is `E2029 ',' or ']' expected` after a
plain class `TA`; a generic class `TGA<T>` is not found by its bare name
(`[TGA<Integer>]` and `[TGA]` are W1074, dropped), and an alias of an
instance (`TGI = TGA<Integer>`, `[TGI]`) is `E2565 Cannot use parameterized
or instantiated type as custom attribute` at the name - an alias of that
alias too (`TGJ = TGI; [TGJ]`), and with arguments (`[TGI(1)]`), the
arguments not read (dcc64 37.0, 2026-12-02). Groups may follow one another
and all attach to the same declaration (`[A] [B] TX = class end;` and
`[A][B]` alike). dcc64 37.0, 2026-11-29.

**Example**

```pascal
type
  [Table('CUSTOMER')]
  TCustomer = class
    [Column('ID', [cpKey])]
    FId: Integer;
    procedure Save([Ref] const Data: TData);   // attribute on a parameter
  end;
```

**Semantics & parsing notes**

- ⚠️ **Position decides what a `[` is.** Where a declaration may start - a
  member, a type, a variable, a routine, a parameter, an enumeration
  element, a generic parameter, a variant-part field - a `[` opens an
  **attribute group**. Everywhere else it is what the context makes it: a
  set or array constructor in an expression (B.9), an index, array bounds,
  a short string's length, a property's parameter list. The one exception:
  the first bracket of an interface body is a **GUID** or the first
  member's attribute group, by what it names (14.1.1).
- ⚠️ *Where a group may stand* (dcc64 37.0, 2026-10-30). In each position
  the group is resolved and checked like any other (`[Zork]` there is
  W1074, `([TObject] g1)` on an enumeration value E2010):

  | Position | Form |
  |---|---|
  | a type | after the section word, before the name: `type [A] T = class end;` |
  | a field, method or property of a class, record or interface | `[A] FX: Integer;`, `[A] procedure M;` |
  | a unit-level or nested routine | `[A] procedure P;` |
  | a variable of a `var` section, unit-level or local | `var [A] L: Integer;`, `var X: Integer; [A] Y: Integer;` |
  | an inline variable (3.1.3) | `var [A] I := 1;` (`var [Zork] I: Integer := 1;` is W1074) |
  | a parameter | `procedure Save([Ref] const Data: TData)`; beside a mode word on either side (6.2.3) |
  | a function's result | the target form `[Result: A] function F: T` (19.3.6) |
  | a generic type parameter (§16) | before each name of a type, record, interface, procedural type or method parameter list: `TGen<[A] T>`, `TGen<K; [A] V: class>`, `TGen<T, [A] U>`, `procedure M<[A] T>` |
  | an enumeration value (2.2.4) | `TE = ([Tag] e1, [Tag, Tag] e2 = 5, e3)`; `([Zork] f1)` is W1074 |
  | a record's variant part (§9.1.3) | before a branch's field (`0: ([A] I: Integer; [A] [B] J: Byte)`); before a nested `case` (the group lands on that part's first field); before the tag (`case [A] Tag: Integer of` - RTTI shows A on Tag AND on the first field of the first branch); as the last thing of a branch (`0: (I: Integer; [A])` compiles, no E2289) |
  | a constant | none - `const [A] K = 1;` passes the group on (19.3.6) |
  | before a section word at unit or routine level | none - `[A] type T = class end;` is `E2289` (19.3.6) |

- ⚠️ *No attribute restricts its own targets:* an ordinary
  `TCustomAttribute` descendant applies to a type, a field, a method and a
  parameter alike, with no diagnostic. The language has no means to declare
  that an attribute class may annotate only certain kinds of declarations.
  dcc32 37.0.
- *An attribute is emitted with the RTTI of what it annotates:* a type's
  always, a member's when that member has extended RTTI (19.2.1).
  Resolution and checking do not depend on it. Under `{$RTTI EXPLICIT METHODS([]) FIELDS([])
  PROPERTIES([])}` a class's own attribute is still returned by
  `GetAttributes` while its public field and method (and their attributes)
  are gone (dcc64 37.0, 2026-10-30).
- A group's attributes are judged one by one (`[TA, 'x', TA(2)]` keeps both
  TAs), and so is a second GUID bracket after an interface's GUID (§14.1.1).
- *AST:* attach `attributes: [ { type, args[] } ]` to the annotated declaration node;
  an expression attribute is `Attribute { expr }`.

### 19.3.3 Compiler-recognized ("magic") attributes

| | |
|---|---|
| **Introduced** | `[Ref]` Delphi XE2 (version not confirmed); `[weak]`/`[unsafe]`/`[volatile]` XE4 (mobile ARC), **all compilers 10.1 Berlin** |
| **Deprecated** | - |
| **Status** | ✅ Current |

A small set of attributes use the ordinary attribute *syntax* but are interpreted
by the **compiler itself** (they change codegen, not just RTTI metadata).

**Example**

```pascal
procedure Draw(const [Ref] R: TRect);        // parameter: force by-reference
type
  TObj = class
    [Volatile] FRefCount: Integer;           // field: volatile access semantics
    [weak]     FParent: INode;               // field: weak (non-counted, zeroed)
    [unsafe]   FOwner: IOwner;               // field: raw non-counted reference
  end;
```

**Semantics & parsing notes**

- ⚠️ *Same grammar, special resolution:* these parse exactly like custom attributes
  (19.3.2) - including on **formal parameters** (ch.06 grammar). The
  compiler gives these names their meaning:
  - `[Ref]` (on `const` params) - force by-reference passing (FreePascal
    spells this `constref`; Delphi has no such word - `procedure
    P(constref X: Integer)` is `E2067 Missing parameter type`, see 6.2.3).
    `[Ref]` is also accepted on a value and a `var` parameter
    (`procedure P([Ref] X: Integer)`, `procedure P(var [Ref] X: Integer)`
    compile clean). dcc64 37.0, 2026-10-30.
  - `[Volatile]` (fields/vars) - every access is a real memory access; no register
    caching/reordering. `TObject.FRefCount` is declared with it.
  - `[weak]` / `[unsafe]` (fields, variables and parameters; `[Result:
    unsafe]` for a function's result) - reference-counting opt-outs; full
    semantics, the E2584 placement check included, in ch.20 20.6 (ch.14
    14.3.2 summarizes).
- *A magic attribute is recognized after ordinary attribute name
  resolution (19.3.4), by the class the name resolves to* -
  `System.WeakAttribute`, `UnsafeAttribute`, `VolatileAttribute`,
  `RefAttribute` - not by the name's spelling. A class of the same name
  found first is an ordinary attribute: with a program's own `WeakAttribute
  = class(TCustomAttribute)`, `[weak] FI: Integer` compiles with no E2584
  and has no weak semantics (`HasWeakRef` is False), while `[System.Weak]`
  and `[System.WeakAttribute]` on an interface field are the compiler's
  (`HasWeakRef` True). An alias names its class: `type TW =
  System.WeakAttribute;` then `[TW] F: Integer` is E2584 like `[weak]`.
  dcc64 37.0, 2026-11-29, 2026-12-02.
- *Related toolchain attributes:* `[HPPGEN('C++ decl')]` (emit a custom C++Builder
  header declaration) and
  `[Align(N)]` are likewise compiler-consumed. Ordinary attribute syntax; no
  grammar impact.
- *AST:* same attribute nodes; tag `magic: ref|volatile|weak|unsafe` after resolution.

### 19.3.4 Attribute name resolution

| | |
|---|---|
| **Introduced** | Delphi 2010 |
| **Deprecated** | - |
| **Status** | ✅ Current |

An attribute's name is looked up in the ordinary order (3.3.2, which owns
it) with two differences: the name with the suffix `Attribute` is tried
first, and outside a routine body the ancestors' members are left out of
the scope. What the lookup finds decides what the bracket is.

**Example**

```pascal
type
  TableAttribute = class(TCustomAttribute) end;
  Table          = class(TCustomAttribute) end;

  [Table]                 // TableAttribute: the suffixed name is tried first
  TCustomer = class end;

  [TObject]               // E2010: a type, but no attribute class
  TOrder = class end;

  [Zork]                  // W1074 Unknown custom attribute - dropped
  TItem = class end;
```

**Semantics & parsing notes**

- ⚠️ *The suffixed name is looked up FIRST, through the whole search order.*
  `[X]` means `XAttribute` wherever that name is found - the local scopes,
  the unit, the used units, `System` - and the bare `X` only when
  `XAttribute` is found nowhere. A nearer bare `X` does not win: with a used
  unit declaring `SetupAttribute`, `[Setup] procedure Setup;` in a class
  compiles (the method is not the attribute); a program's own `Bar =
  class(TCustomAttribute)` with `constructor Create(A, B: Integer)` loses to
  a used unit's `BarAttribute.Create(const S: string)` - `[Bar(1, 2)]` is
  `E2010 Incompatible types: 'string' and 'Integer'` and `[Foo('x')]` beside
  a local `Foo(A, B: Integer)` compiles. Both names in one unit: `[Baz('x')]`
  takes `BazAttribute(const S: string)` over `Baz(A, B: Integer)`. A name
  that already ends in `Attribute` is treated no differently: with
  `TableAttribute` and `TableAttributeAttribute` both declared,
  `[TableAttribute]` is `TableAttributeAttribute`. dcc64 37.0, 2026-11-29.
- *What the name finds decides, and whatever the suffixed name finds is
  final, a non-type too* (dcc64 37.0, 2026-11-14):

  | The lookup finds | The bracket is |
  |---|---|
  | a class descending from `TCustomAttribute` | an attribute; its arguments: 19.3.5 |
  | an alias of a generic instance | `E2565` (19.3.2) |
  | another type (`[TObject]`, `[Integer]`) | `E2010 Incompatible types: 'TObject' and 'TCustomAttribute'` |
  | any other declaration - a constant, a variable, a routine (`[C]`, `[F(1)]`) | `W1074 Unknown custom attribute: 'C'`, dropped (19.3.7) |
  | nothing (`[Undeclared]`) | `W1074 Unknown custom attribute`, dropped (19.3.7) |

  A `const QAttribute = 1` makes `[Q]` `W1074 Unknown custom attribute:
  'QAttribute'` beside a `Q = class(TCustomAttribute)`.
  "Another type" is any type of any kind, named by its own name: `[Byte]`,
  `[TE]`, `[TRec]`, `[IInterface]`, `[TClass]`, `[PInteger]`, `[Variant]`,
  a procedural type, a set, a dynamic array, a subrange, `[TGUID]`, before
  a record, an interface or a variable as before a class, and as the name
  an expression attribute starts with (`[Integer + 1]`, `[Integer * 2]`,
  `[Integer(5)]`, `[TE(0)]`): E2010 `'<type>' and 'TCustomAttribute'`.
  A reserved word is no name - `[string]` gives no error (dcc64 37.0,
  2026-12-18). The E2010 ends the `[...]` list: what follows in it is not
  read - `[TObject, Integer]`, `[TObject, TObject]` and `[Integer, Nope]`
  are the one E2010 at the first, no `E2003` for `Nope` (dcc64 37.0,
  2026-12-18).
- *A dotted name.* A unit-qualified name takes the suffix the same way, in
  that unit: `[UAt.Test(2)]` is `UAt.TestAttribute` (dcc64 37.0,
  2026-10-12). Only the FIRST segment decides between an unknown name and
  a lookup: `[Undeclared.X]`, and `[SysUtils.Undeclared]` under `uses
  System.SysUtils`, are W1074, but a unit qualifier is looked into -
  `[System.Undeclared]`, `[ThisUnit.Undeclared]` are E2003, the one case
  where an unknown attribute is an error - and the same bracket also draws
  `W1074 Unknown custom attribute: 'Undeclared'` on the line, the W1074
  naming the last segment (dcc64 37.0, 2026-12-01, probed as
  `type [System.Undeclared] T1 = class end;`, and `[pg.Undeclared]` in a
  program `pg`).
- ⚠️ *Outside a routine body an attribute sees no ancestor's member.* In a
  class's declaration and on the parameters of a method's implementation
  header, the class's OWN members are in scope (`[Qux]` for its nested
  `QuxAttribute`, `[K]` for its constant - W1074 `'K'`), but no ancestor's,
  in the same unit or another: `[Zed]` for an ancestor's nested
  `ZedAttribute`, or `[Foo]` where an ancestor has a method `Foo`, is W1074
  as an undeclared name, and `procedure TD.M([Foo(1)] A: Integer)` beside a
  used unit's `FooAttribute.Create(const S: string)` is that class's E2010.
  In the body (`var [Zed] L: Integer;`) the ancestors' members are in scope
  as for any name there. dcc64 37.0, 2026-11-13.
- *The ARGUMENTS are resolved in the same scope as the name* (dcc64 37.0,
  2026-11-29): in a class's declaration `[Tag(KO)]` reads the class's own
  constant `KO` when it is declared above the attribute (below it, `E2003
  Undeclared identifier: 'KO'`), an ancestor's constant `KB` is E2003
  there and must be qualified (`[Tag(TBase.KB)]`), and in a method's body
  `var [Tag(KB)] L: Integer;` finds it unqualified.
- ⚠️ *A member declared below the attribute is not in scope, and the
  outer declaration of its name is* (dcc64 37.0, 2026-12-18): with a
  unit-level `const KO = 7;`, a class declaring `[Tag(KO)] FX: Integer;`
  above its own `const KO = 1;` compiles and reads the unit's KO; with no
  outer declaration the name is `E2003 Undeclared identifier` - a
  constant below a field (`[Tag(KQ)] FY` above `const KQ = 1`), a nested
  type below (`[Tag(Ord(High(TE)))]` above `type TE = (a, b)`), a
  constant below a method whose parameter carries the attribute
  (`procedure M([Tag(KR)] A: Integer)` above `const KR = 1`), and a
  record's member likewise. The method's implementation header
  (`procedure T5.M([Tag(KR)] A: Integer)`) sees every member and
  compiles. The members of a body are declared one by one, in order, and
  an argument sees those above it.
  - Not an attribute rule: a field's array bound (`A: array[0..KP] of
    Integer` above the class's `const KP = 3`) and a field typed by a
    nested type declared below it are the same E2003 in dcc. A
    declaration inside a class or record body sees only the members
    above it (3.3.2).
- The name after a `Result:` target is looked up the same way; after any
  other target word nothing is looked up (19.3.6). A name in the first
  bracket of an interface body is looked up the same way too, and what it
  finds makes the bracket an attribute group or the GUID (14.1.1).
- *AST:* no node of its own; the resolved class is the `type` of the
  attribute node (19.3.2).

### 19.3.5 Attribute constructors and constant arguments

| | |
|---|---|
| **Introduced** | Delphi 2010 |
| **Deprecated** | - |
| **Status** | ✅ Current |

The parentheses after an attribute class are a call of its constructor
`Create`, resolved as any call is (6.3.1). Every argument must in addition
be a constant expression: the compiler evaluates the call to build the
attribute instance stored in the RTTI.

**Example**

```pascal
type
  TagAttribute = class(TCustomAttribute)
    constructor Create(I: Integer);
  end;
const CVal = 5;
var   GVar: Integer;
type
  [Tag(3)] [Tag(CVal)] [Tag(SizeOf(Integer))]   // constants
  T1 = class end;
  [Tag(GVar)]             // E2026 Constant expression expected
  T2 = class end;
  [Tag('x')]              // E2010 Incompatible types: 'Integer' and 'Char'
  T3 = class end;
  [Tag]                   // E2035 Not enough actual parameters
  T4 = class end;
```

**Semantics & parsing notes**

- *The candidates* are the class's `Create` and nothing else (dcc64 37.0,
  2026-11-14): the nearest class of the ancestry declaring a member
  `Create` gives the set, its ancestors' sets joining while the set says
  `overload` (as for any call, 6.3.3).
  - A plain `constructor Create(I: Integer)` hides an ancestor attribute's
    `Create(const S: string)` (`[THide('x')]` is E2010, `[THide]` E2035);
    one declared `overload` joins it (`[TJoin('x')]` compiles), and
    TObject's parameterless `Create` with it: `[TDbl]` and `[TDbl()]`
    against a lone `Create(D: Double)` are E2035, against one declared
    `overload` (`[TOv]`) they compile.
  - A class with no constructor of its own has TObject's: any argument is
    `E2034 Too many actual parameters`.
  - A `class constructor Create` is no candidate (`[TC(1)]` takes the
    instance one beside it); a constructor of another name is none
    either (`constructor Make(const S: string)` leaves TObject's: `[TMk('x')]`
    is E2034); a method named `Create` is `E2003 Undeclared identifier:
    'Create'`.
- ⚠️ *The checks come in a fixed order, and the first that fails is the
  attribute's one error* (dcc64 37.0, 2026-11-14). A name in an argument
  is resolved as in any expression (`[TA(Undeclared)]` is E2003; its scope
  is 19.3.4).
  1. *Types, when there is one candidate.* Each argument is converted to
     its parameter as a value is assigned (2.6.1), left to right; the
     first that does not convert is `E2010 Incompatible types: '<parameter
     type>' and '<argument type>'` at that argument. Every argument is
     judged, the later ones too; what shows is dcc's one error a line
     (19.3.7): `[T2('a', 'b')]` against `Create(A: Integer; const B:
     string)` reports the `'a'` alone, and `[T2('a',` NEWLINE `'b')]`
     against `Create(A, B: Integer)` an E2010 on each line; `[TVar(5,`
     NEWLINE `6)]` against `Create(var V: Integer)` is the E2197 and the
     E2034 (dcc64 37.0, 2026-12-18).
  2. *Count, when there is one candidate.* An argument past the last
     parameter is `E2034 Too many actual parameters` at that argument
     (`[Tag(1, 2)]` against `Create(const S: string)` is E2010 on the `1`,
     and an E2034 on the `2` when it stands on another line); a missing
     one is `E2035 Not enough actual parameters` at the `)` - at the token
     after the name when there are no parentheses (`[T2` NEWLINE `]`
     reports the `]`'s line).
  3. *Two candidates or more* (an `overload` set, TObject's `Create` among
     them): more arguments than any candidate takes is E2034 at the `)`
     (`[Tag(1, 2)]` against `Create(I: Integer)` / `Create(const S:
     string)`); otherwise no candidate taking them is `E2250 There is no
     overloaded version of 'Create' that can be called with these
     arguments` at the `)` (`[Tag(1.5)]` against the same two; `[TA(1,
     2)]` against `Create(A, B, C: Integer); overload;` / `Create(const S:
     string); overload;`). Too few for every candidate is the same E2250,
     not E2035: `[TJoin]` where `TJoin.Create(I: Integer); overload;`
     joins its ancestor's `Create(const S: string)` (dcc64 37.0,
     2026-12-02).
  4. *The constant test,* once the call fits: one `E2026 Constant
     expression expected` per attribute, at the `)`. A type error is
     reported instead of it: `[T2(GV, 2)]` with an Integer variable GV is
     the E2010 on the `2`, and `[TEn(TC)]` with a typed Integer constant
     for an enumeration parameter E2010, where `[TI(TC)]` is E2026.
  5. *Range.* A constant out of its parameter's range is the assignment's
     verdict: `[TB(300)]` for a Byte is `E1012 Constant expression
     violates subrange bounds`, `[TI(300000000000)]` for an Integer the
     warning W1012.
- ⚠️ *What is a constant here* (dcc64 37.0, 2026-11-20; dcc32 37.0):
  - *Accepted:* a literal (`[Tag(3)]`), a true constant (`[Tag(CVal)]`
    with `const CVal = 5;`), a real (`[TDbl(1.5)]`), a set constructor of
    constants, a constant string expression (`'a' + 'b'`),
    `SizeOf`/`Ord`/`High` folds, `TypeInfo(Integer)` for a `PTypeInfo`
    parameter, `nil` for a class-reference or pointer parameter
    (`[TPc(nil)]`), a class's name for a `TClass` parameter
    (`[ClassRef(TObject)]`, `[TC(TObject)]` - a class reference; a type
    that is no class, `[TC(Integer)]`, is `E2029 '(' expected but ')'
    found`), an interface name for a `const G: TGUID` parameter, and a
    member constant qualified by its type (`TRec.K`, `TK.KS`).
  - *E2026:* a variable (`[Tag(GVar)]`), a typed constant (`const TypedC:
    Integer = 5`), an address (`@GV`), a function's result
    (`[Tag(SomeFunc)]`), and every other member qualified by its type - a
    class or static function (`TRec.F`, `TK.G`, `TObject.ClassName`,
    `T01.ClassName`, `TK.ClassName()`), a class var (`TK.CV`), an
    expression over one (`'a' + TK.G`, `Length(TK.ClassName)`).
- ⚠️ *Parameter kinds that no constant, or only one kind of constant,
  fills* (dcc64 37.0, 2026-11-20):

  | Parameter | Argument | Verdict |
  |---|---|---|
  | open array `array of T` | a `[...]` whose elements convert to T, the empty `[]` too (`[1, 2]` for an `array of Integer`) | E2026 |
  | | a `[...]` with an element that does not convert (`[TArr(['x'])]`) | `E2010` first: `'Integer' and 'Char'` - at the first such element (`[1, 'x']`), `'Integer' and 'Double'` for `[1.5]`, `'string' and 'Integer'` for `[1]` to an `array of string` (dcc64 37.0, 2026-12-18) |
  | | a constant that is no `[...]` (`[TArr(CI)]`) | `E2192 Constants cannot be used as open array arguments` |
  | `array of const` | any `[...]` (`[TArc([1, 'a'])]`) | E2026 |
  | `var` | a variable of the parameter's type (`[TVar(GV)]`) | E2026 |
  | | a variable of another type | `E2033 Types of actual and formal var parameters must be identical: Integer and TEnum` - the parameter's type, then the argument's |
  | | a literal, a true constant, a typed constant | `E2197 Constant object cannot be passed as var parameter` |
  | | anything but a plain variable: an enumeration value, a routine named alone (`[TVar(SomeFunc)]`), an operator (`GV + 1`, `-GV`), an address (`@GV`), `nil`, a cast (`Integer(GE)`), a parenthesized variable (`(GV)`) | E2197 (dcc64 37.0, 2026-12-18) |
  | `out` | a variable | E2026 |
  | | a variable of another type, anything but a variable | as `var`: E2033 (`[TOut(GS)]`), E2197 (`[TOut(5)]`) |
  | untyped `const U` | a constant | `E2036 Variable required` |
  | | a variable | E2026 (dcc64 37.0, 2026-12-01: `[TUn(GV)]` for `constructor Create(const U)`) |
  | a record with `Implicit` operators | a string constant an operator takes (`[TVal('x')]` for a record converting from `string`) | compiles |
  | | any other constant an operator takes (`[TR(1)]` with `class operator Implicit(A: Integer)`; `[TVal(1)]`, `[TVal(TObject)]`) | E2026 |
  | | a constant no operator takes (`[TR('x')]`) | E2010 `'TR' and 'Char'` |
  | `Variant` | any scalar constant: a string, an integer, a real, a Boolean, a character, a true constant, an enumeration value, a constant expression (`[TVa('x')]`, `[TVa(1)]`, `[TVa(1.5)]`, `[TVa(True)]`, `[TVa(eA)]`) | compiles |
  | | a variable (`[TVa(GV)]`) | E2026 |
  | | `nil`, a class name, a `[...]` set constructor | `E2010 Incompatible types: 'Variant' and 'Pointer'` / `'class of TObject'` / `'Set'` (dcc64 37.0, 2026-12-01: `[TVa(nil)]`, `[TVa(TObject)]`, `[TVa([1])]`; the earlier row, E2026 for an integer, is withdrawn) |
  | | (what arrives) | a `Variant` argument compiles but its value does not reach the constructor: it receives Null (`'x'`, `1`, `True`, `#65`) or Empty (`1.5`, an enumeration value), or `GetAttributes` raises `EVariantBadVarTypeError` (`MaxInt`, `-1`, a true constant, `K * 2 + 1`) - dcc64 37.0, 2026-12-02 |
  | `PChar` | a string constant (`[TPc('abc')]`) | E2026 |

- The type names in the messages are the assignment's (2.6.1): `1.5` is
  `'Double'` on dcc64 and `'Extended'` on dcc32 (an Extended variable is
  `'Extended'` on both), `'a'` `'Char'`, a constant `CS = 'abc'`
  `'string'`, an enumeration value its type; a pointer type of another
  unit is written qualified (`'System.TypInfo.PTypeInfo' and 'Integer'`).
- *AST:* the arguments are the `args[]` of the attribute node (19.3.2).

### 19.3.6 What a group attaches to, and the `Result:` target

| | |
|---|---|
| **Introduced** | Delphi 2010 |
| **Deprecated** | - |
| **Status** | ✅ Current |

A group attaches to the next declaration that can carry attributes. What
cannot - a constant, a visibility or section word - passes the group on
inside a type's body and ends it elsewhere; a group that ends unattached
is `E2289 Unresolved custom attribute`. An attribute with the `Result:`
target attaches to a function's result and passes everything that is not
a function.

**Example**

```pascal
type
  TC = class
    [Tag] FX: Integer;               // FX
    [Result: Tag] FY: Integer;       // not FY: waits for a function (F)
    const [Tag] K = 1;               // not K: passed on ...
    procedure M;                     // ... to M
    [Tag] public procedure N;        // N, across the visibility word
    function F: Integer;             // its result takes the group of FY's line
    [Tag]
  end;                 // E2289 Unresolved custom attribute: TagAttribute
```

**Semantics & parsing notes**

- ⚠️ *The rule* (dcc64 37.0, 2026-11-20). A group belongs to the next NAME
  declared that can carry one - a type, a variable, a field, a routine, a
  method, a property (19.3.2). `var X: Integer; [A] Y: Integer;` annotates
  `Y`. Between the group and that name:
  - *A constant never takes a group.* `const [A] K = 1;` passes A on, past
    the other constants of its section too (`const [A] C = 1; D = 2;`).
  - *Inside a class or record body* a visibility word and a section word
    (`var`, `class var`, `const`, a nested `type`) are passed: `class var
    F: Integer; [A] procedure M;` gives `M` the attribute `A`, `const C =
    1; [A] [B] procedure M;` both; `private [A] public procedure M;` and
    `class var F: Integer; [A] public procedure M;` annotate `M`, `const C
    = 1; [A] strict private FX: Integer;` the field `FX`; `public const
    [A] K = 1; procedure M;` gives `M` the attribute, and `[B] const K =
    1; published procedure M2;` gives `M2` the attribute B (RTTI).
  - *At unit level and in a routine's declarations* a routine after the
    group takes it, nested or not - after a `var`, `const` or `type`
    section whose last declaration the group follows, and after a
    constant that passed it on (`const [A] C = 1; procedure P;`,
    `procedure P; const [A] LC = 2; procedure N; ...`). A section WORD
    there ends the group instead - `type`, `const`, `var`, and `label`,
    `resourcestring`, `threadvar` alike: `[A] type T1 = class end;`, `[A]
    const C = 1;`, `[A] var V: Integer;` after a type, a var or a routine
    alike, and in a routine `procedure P; const [A] LC = 2; var L:
    Integer; begin end;`, `procedure P; [A] const LC = 2;`, `type T0 =
    Integer; [A] var L: Integer;`.
- ⚠️ *Where an unattached group ends.* The E2289 is reported at the token
  that ends the group:

  | The group reaches | |
  |---|---|
  | the `end` of a class or an interface, nested or not | E2289 at that `end` |
  | the `end` of a record | not ended: the group goes on with the declarations after the record (`[Tag] end; var V: TR;` is E2289 at the `var`) |
  | a section word at unit level or in a routine's declarations | E2289 at the word |
  | `implementation` (after a unit's interface constant, for one) | E2289 |
  | a routine's `begin` | E2289 |
  | a unit's final `end`, a legacy `begin` initialization | E2289 |
  | a program's `begin`, a unit's `initialization` | no diagnostic: the group is dropped (`const C = 1; [A] begin end.`, `const [A] C = 1; begin end.`) |

  The message names the attribute's class as declared, without quotes
  (`E2289 Unresolved custom attribute: TagAttribute`); a group of several
  is one E2289 - `[Other, Tag]` before a class's `end` names
  `TagAttribute`. When dcc reports it at all is 19.3.7.
- The checks of 19.3.4 and 19.3.5 apply where the group lands (`var GX:
  Integer; [TNotAnAttr] procedure P;` is E2010), and an attribute that did
  not resolve to an attribute class is its own diagnostic alone, never an
  E2289 (`[Result: TObject] procedure P;` the E2010, `[Result: Zork]` the
  W1074).
- *A constant argument outside its parameter's range* is judged as a
  call's (2.6.1): `[TI1(300000000000)]` for an Integer parameter is
  `W1012 Constant expression violates subrange bounds`, `[TB1(300)]` and
  `[TB1(-1)]` for a Byte `E1012` (dcc64 37.0, 2026-12-15).
- ⚠️ *The target form* (dcc64 37.0, 2026-11-13): `[Result: Tag] function
  F` is F's result's attribute. The compiler itself reads one such
  attribute: `[Result: unsafe]` makes an interface result uncounted
  (20.6.1). The target is one attribute's, not the group's: `[Tag, Result:
  Other]` targets Other only (RTTI lists a result's attributes before the
  routine's own). The attribute is resolved and checked like any other
  (`[Result: Tag(Undeclared)]` is E2003, `[Result: TObject]` E2010).
  - `Result` is the one target word: `[Self: Tag]`, `[Foo: Tag]`, `[1:
    Tag]` are W1074 and the attribute is dropped with nothing in it looked
    up (`[Foo: Tag(Undeclared)]` compiles).
  - ⚠️ *Unless the word names a type.* The word is looked up as an
    attribute's name is - the suffixed name first (`[T: X]` finds a
    `TAttribute`) - and a type it finds is read as that attribute with no
    arguments, the `:` and what follows it then refused like any token
    after an attribute's name (`[TA + 1]` above): an attribute class with
    a parameterless constructor is `E2029 ',' or ']' expected but ':'
    found` (`[TA: X]`, `[TA: X(Undeclared)]`, System's `[Weak: X]`,
    `[Unsafe: X]`, `[Volatile: X]`, `[Ref: X]`, `[HPPGen: X]`); one whose
    constructor takes arguments is `E2035 Not enough actual parameters`
    (`[TACtor: 5]`), and `[Align: 16]` / `[Align : (16)]` /
    `[AlignAttribute: X]` are E2035 and `E2573 Illegal value for the
    ALIGN directive`, as `[Align]` is; another class is the name
    attribute's `E2010` (`[TObject: X]`). No W1074 then. A variable or
    any other declaration is the W1074 above (`[GV: X]`). dcc64 37.0,
    2026-12-15.
  - What may stand before the `:` (dcc64 and dcc32 37.0, 2026-12-01): any
    identifier (`[assembly: Zork]`, `[module: Zork]`, `[&unit: Zork]`),
    the reserved word `unit` and no other (`[unit: Zork]` is the W1074,
    `[type: Zork]` `E2029 ',' or ']' expected but 'TYPE' found`), and any
    expression, which is the dropped attribute of 19.3.7 with the `:` and
    what follows it unread: `[1: Zork]`, `['s': Zork]`, `[1.5: Zork]`,
    `[$FF: Zork]`, `[1 + 2: Zork]`, `[(1): Zork(Undeclared)]`. One W1074
    each. `unit` with no `:` after it is, like `Result`, `E2029 ':'
    expected but ']' found` and the W1074 (`[unit]`, `[unit Zork]`).
  - Behind a target other than `Result` nothing is read up to the
    attribute's `,` or `]`, parentheses matched: `[assembly: Zork(1, 2)]`
    is one W1074, `[module: Zork, Other]` two (the second is `Other`'s
    own), `[unit: Zork(Undeclared), unit: 1 + 2]` two, `[Zork: 1 + 2]`,
    `[Zork: Other: Third]` and `[unit: 'abc']` one each. At unit level as
    before a declaration (`program p; [assembly: Zork] type ...`).
  - `Result` - in any case, `&Result` too - with anything but `:` after it
    is `E2029 ':' expected but ']' found` at that token (`'('`, `','`,
    `'+'` alike: `[Result]`, `[Result(1)]`, `[Result, Tag]`, `[Result +
    1]`), and the attribute is dropped with W1074; a `.` after it is a
    second `E2029 ',' or ']' expected but '.' found`.
- ⚠️ *A `Result:` attribute follows the same walk, taking only a
  function* (dcc64 37.0, 2026-11-14) - a method, a `class function`, a
  unit-level function; a constructor does not take it. It is not E2289
  where it stands: before a field, a procedure, a property or a type it
  waits for the next function of the list (`[Result: Tag] FX: Integer;
  procedure P1; function F2: Integer;` gives F2 the attribute, no error),
  and is E2289 only when the list ends first. What it passes and where it
  ends:
  - In a class or an interface it passes fields, procedures,
    constructors, properties, visibility words and nested `const`
    sections, and goes into a nested class (`public type TIn = class
    function G: Integer; end;` takes it); a class type declared after it
    takes it into the class (`[Result: Tag] TZ = class X: Integer; end;`
    is E2289 at TZ's `end`). The ends of the table above hold: a class's
    or an interface's `end` ends it; a record's does not (`TR = record
    [Result: Tag] X: Integer; end; var V: TR;` is E2289 at the `var`;
    before a program's `begin` nothing is reported).
  - On a parameter it ends at once: E2289 at the last name of that
    parameter's declaration (`[Result: Tag] A,` NEWLINE `B: Integer` is
    reported on B's line, `[Result: Tag] A` NEWLINE `:` NEWLINE `Integer`
    on A's), a function's parameter as well as a procedure's.
  - Before a procedure, constructor or destructor with a body - a
    unit-level routine, a nested one, a method's implementation - it ends
    with that body: E2289 at the token after the routine's final `;` (the
    next declaration, or the program's `begin`; a function after it does
    not take it).
  - On a variable of a declaration list (a unit's, a program's, a
    routine's `var` section) it ends at once, at the variable's type:
    `var [Result: Tag] V:` NEWLINE `Integer;` is E2289 on the type's
    line, `[Result: Tag] A,` NEWLINE `B: Integer` on B's, whatever follows
    the section (dcc64 37.0, 2026-12-18), where a plain group would go on
    to the routine.
- *AST:* the target is a field of the attribute node (19.3.2); the node is
  attached to the declaration the group lands on.

### 19.3.7 Unknown attributes and the order of diagnostics

| | |
|---|---|
| **Introduced** | Delphi 2010 |
| **Deprecated** | - |
| **Status** | ✅ Current |

A bracket in an attribute position that names no type is no error: an
unknown name, the name of something that is no type, an expression - each
is dropped with the warning `W1074 Unknown custom attribute` and annotates
nothing. An attribute gives one diagnostic, the first of a fixed order.

**Example**

```pascal
type
  [Zork]            // W1074 Unknown custom attribute
  [1 + 2]           // W1074 - any expression is accepted, and dropped
  [MaxInt]          // W1074 Unknown custom attribute: 'MaxInt'
  T = class end;
```

**Semantics & parsing notes**

- ⚠️ *The order, per attribute* (dcc64 37.0, 2026-11-14) - the first step
  that reports is the attribute's diagnostic:
  1. *The target* (19.3.6): a target word other than `Result` - W1074,
     the rest unread; `Result` without its `:` - E2029.
  2. *What starts it.* Not a name: an expression - W1074, the names in it
     not looked up. A name: resolved, suffix first (19.3.4).
  3. *What the name finds* (19.3.4): no attribute class and no type -
     W1074, the tokens after the name skipped; another type - E2010; an
     alias of a generic instance - E2565; nothing behind a unit qualifier
     - E2003.
  4. *An attribute class:* its arguments (19.3.5), then the token after
     them, which must be `,` or `]` - E2029.
  5. *The attachment* (19.3.6): E2289.
- ⚠️ *An empty item is dropped as well* (dcc64 37.0, 2026-12-01, each shape
  probed alone as `type [,] T1 = class end;`): `[]`, `[TA,]`, `[,]`
  and `[TA,,TB]` compile with one `W1074 Unknown custom attribute` per empty
  item (`[,]` two) - the `TA` and `TB` beside it keep their meaning (RTTI
  lists them; rechecked 2026-12-02).

- ⚠️ *A dropped attribute is not evaluated* (dcc64 and dcc32 37.0,
  2026-12-01): nothing in it is folded or type-checked, so `[MaxInt + 1]`
  is no E2099, `[1 div 0]` and `[Zork(5 mod 0)]` no E2098, `['a' + 1]` no
  E2010, `[Zork(5 shr 1.5)]` no E2015 - one W1074 each and nothing else. An
  attribute that IS a class takes the same arguments to the usual rules:
  `[A(1 div 0)]` is E2098, `[A(MaxInt + 1)]` E2099, `[A(Undeclared)]`
  E2003, `[A('s')]` for an Integer parameter E2010. Probes: `warnbreadth`
  `t2_a1` - `t2_a6`, `t2_b1`, `t2_b2`.
- ⚠️ *Any expression is accepted as an attribute, and dropped* (dcc64
  37.0, 2026-10-02): `['abc']`, `[1 + 2]`, `[-X]`,
  `[nil]`, `[(TA)]`, `[(TA)(1)]`, `[[1]]`, `[1..2]`, `[inherited]` compile with
  `W1074 Unknown custom attribute` and annotate nothing, and the names in them
  are not looked up: `[(Undeclared)]`, `[-Undeclared]`, `['a' + Undeclared]`
  compile.
- ⚠️ *After a name that is no attribute class and no type the tokens are
  skipped up to the `,` or `]`, unchecked:* `[C + 1]`, `[C.X]`,
  `[C(Undeclared)]`, `[Undeclared + 1]`, even `[C + + ]` and `[C (]`
  compile (with the W1074), while `[C )]`, `[C begin]`, `[C;]` are E2029.
  A bracket in the skipped run does not end where it seems to: `[C[1]] F:
  Integer;` is `E2029 ',' or ']' expected but identifier 'F'
  found`. A word in the message is upper-cased (`but 'TO' found`). dcc64
  37.0, 2026-11-14.
- ⚠️ *An attribute class takes its arguments and nothing more:* `[TA +
  1]`, `[TA(1) + 1]`, `[TA(1).ClassName]`, `[TA[1]]`, `[TA<Integer>]`,
  `[TA = TA]` are E2029 `',' or ']' expected`, and a dotted name past the
  class is E2029 at the `.` (`[TA.ClassName]`, `[TA.Undeclared]`) - the
  class is read as the attribute even when a nested attribute class
  follows: `[TOuter.TInner]` is `E2010 Incompatible types: 'TOuter' and
  'TCustomAttribute'`, and no E2003 or W1074 is said of the rest
  (dcc64 / dcc32 37.0, 2026-12-02). The name is looked up
  suffix first as any attribute's (`[Tag + 1]` with only a `TagAttribute`
  is E2029); the arguments are judged before the token after them (`[TA(1)
  + 1]` for a TA with no constructor of its own is E2034), and an argument
  error is the line's one error: with `constructor Create(A: Integer)`,
  `[TA('a') + 1]` is the E2010 alone and `[TA(Zork) + 1]` the E2003 alone
  (dcc64 37.0, 2026-12-17). With no parentheses the name is a call of
  `Create` with no arguments, judged before the token after it: `[TI1 +
  1]`, `[TI1[1]]`, `[TI1 = TI1]` for a lone `Create(I: Integer)` are
  `E2035 Not enough actual parameters`, `[TJoin + 1]` and `[TJoin[1]]`
  for a set with no parameterless candidate `E2250` (19.3.5), and only a
  class whose `Create` takes no arguments - its own, or TObject's joining
  an `overload` set (`[TO1[1]]`) - reaches the E2029 (dcc64 37.0,
  2026-12-18). Another type is
  the E2010 whatever follows it (`[TObject + 1]`, `[Integer + 1]`). dcc64
  37.0, 2026-11-14.
- ⚠️ *The warning's text names what the name found, only when it found a
  declaration* (dcc64 37.0, 2026-11-13): `[C]`, `[C + 1]`, `[C.X]`,
  `[C(Undeclared)]`, `[F(1)]` are `W1074
  Unknown custom attribute: 'C'`, `[System.MaxInt]` `...: 'MaxInt'` (past a
  unit qualifier, the segment it qualifies), `[Q]` beside `const QAttribute
  = 2` `...: 'QAttribute'`; an undeclared name (`[Undeclared]`,
  `[Undeclared.X]`), an expression (`[1 + 2]`, `['abc']`) and a target
  other than Result (`[Foo: TA]`) are `W1074 Unknown custom attribute`, no
  name. With `{$WARN UNKNOWN_CUSTOM_ATTRIBUTE
  OFF}` the same attribute is reported as `W1025 Unsupported language
  feature: 'custom attribute'` instead (C.2.26) - every form of it, the
  expression, the string, the target word and the named one alike (dcc64
  and dcc32 37.0, 2026-12-01); where the setting is read is 1.3.6's table.
- ⚠️ *What dcc reports of several* (dcc64 37.0, 2026-11-20) is its
  reporting, not a rule of the attributes - alone in a compile each of
  these is reported:
  - At most one error per line: two failing attributes on one line show
    the first alone.
  - An E2289 only while the compile has reported NO error yet, so a
    source with several dangling groups shows the first alone. Any error
    before it hides it: an `E2003` in a declaration above
    (`var X: Undeclared;` NEWLINE `[TDbl(1)] type T4 = class end;` shows the
    E2003 alone), an attribute argument's `E2035` (`[TDbl] type T1 = ...`
    NEWLINE `[TDbl(1)] type T4 = ...`, also when the first group is taken by
    a var), and an error on the group's own line (`[TDbl] type T1 = class
    end;` is the E2035 alone, though its group dangles). An error AFTER it
    does not (`[TDbl(1)] type T4 = class end;` NEWLINE `var X: Undeclared;`
    shows both).
  - The argument errors of later groups are reported all the same.
- *AST:* an expression attribute is the `Attribute { expr }` node of
  19.3.2; a dropped attribute annotates nothing.

---

## 19.4 `TValue` & reflective invocation

### 19.4.1 `TValue`

| | |
|---|---|
| **Introduced** | Delphi 2010 |
| **Deprecated** | - |
| **Status** | ✅ Current |

`TValue` is a record of the run-time library (`System.Rtti`) that holds a
value of any type; the reflective property reads and method invocations
take and return it.

**Semantics & parsing notes**

- No syntax and no language rule of its own: to the compiler `TValue` is
  a record with conversion operators (as an attribute's parameter it
  follows the record row of 19.3.5). Everything else about it is the
  library's.

### 19.4.2 Virtual method interceptors

| | |
|---|---|
| **Introduced** | Delphi 2010 |
| **Deprecated** | - |
| **Status** | ✅ Current |

`TVirtualMethodInterceptor` is a class of the run-time library that
intercepts an instance's virtual calls at run time.

**Semantics & parsing notes**

- No syntax and no language rule: it is built on the metadata of 19.2.1
  and is the library's.
