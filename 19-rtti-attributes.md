# 19 - RTTI & Attributes

Run-time type information and custom **attributes** - the latter being the only
part with real *syntax* (the `[Attr(...)]` annotations the parser must handle and
not confuse with set/array constructors or GUIDs).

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
(`FIELDS`) or with unbalanced ones. The argument is an ordinary constant
expression of the set type, resolved like code - a set constructor
(`[vcPrivate..vcPublished]`, `[]`), a constant
(`FIELDS(DefaultFieldRttiVisibility)`, one declared above), an expression
(`[vcPublic] + [vcPrivate]`). An undeclared name in it is E2003
(`[vcBogus]`); a value of another type, there or inside the brackets
(`FIELDS(5)`, `FIELDS('x')`, `FIELDS([1])`), is `E2572 RTTI visibility set
constant expression of type System.TVisibilityClasses expected` - reported
beside the E2003 when a second element follows the undeclared one
(`[NoSuch1, NoSuch2]`). What the directive means is in 19.2.1. dcc64 37.0,
2026-10-30, 2026-11-21.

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

- `{$M+}`/`{$TYPEINFO ON}` enables published RTTI for a class. The rule is
  per class: a class has it when it is declared in the `{$M+}` state or
  descends from a class that has it (`TPersistent` is declared so; with
  `{$M+} TBase = class end; {$M-} TDer = class(TBase) published ... end;`
  TDer's `published` section draws no W1055 - dcc64 37.0, 2026-11-29).
  Directive state at the class declaration governs what RTTI is emitted. `{$TYPEINFO ON}` is the same switch: a
  class declared under it takes a `published` section without the `W1055
  PUBLISHED caused RTTI ($M+) to be added to type` warning a plain class
  gets (dcc64 37.0, 2026-10-30). What
  `published` does without `{$M+}` (W1055), the published-member type
  restrictions and the `{$M+}` default visibility are owned by §13.2.1.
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

- The argument is a type name (`E2133` otherwise) and the result is an
  untyped `Pointer`: ch.04 4.11.
- *An enumeration with assigned ordinals has no type information:*
  `TypeInfo(TFlag)` for `TFlag = (fA = 1, fB = 3)` is `E2134 Type 'TFlag'
  has no type info`. Ordinary enumerations, subranges, sets, records, static
  arrays, procedural types, typed pointers and `Pointer`, the integer and
  real types all have it. dcc64 37.0, 2026-11-29.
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

Rich run-time reflection over types, fields, methods, properties, and attributes
(the `System.Rtti` unit). The `{$RTTI}` directive controls which member
visibilities emit extended RTTI.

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
- Drives `TRttiContext`/`TRttiType` reflection; mostly an RTL concern.
- ⚠️ *Default visibility differs by member kind* (dcc-verified, dcc32 37.0): with
  no `{$RTTI}` override, a `private` **field** is still visible via
  `TRttiType.GetFields` in extended RTTI, but a `private` **method** and a
  `private` **property** are NOT visible via `GetMethods`/`GetProperties`. This
  matches the documented system defaults
  `DefaultFieldRttiVisibility = [vcPrivate..vcPublished]` (all four
  visibilities) vs. `DefaultMethodRttiVisibility = DefaultPropertyRttiVisibility
  = [vcPublic, vcPublished]` (public/published only) - fields are RTTI'd at
  every visibility level by default, methods and properties are not.
- ⚠️ *`{$RTTI}` cannot precede the `unit`/`program`/`library` header*
  (dcc-verified, dcc32 37.0): placing `{$RTTI …}` as the first line of a unit,
  before the `unit Foo;` clause, fails with **`E2609 RTTI directive must be
  used after PROGRAM, UNIT or LIBRARY header`** (plus a knock-on "undeclared
  identifier" for the visibility-set constants, since the compiler hasn't
  processed the `System` unit's declarations yet at that point). The directive
  must always come after the header.
- ⚠️ *Extended RTTI restriction and classic `published`/`{$M+}` RTTI are
  independent - and `published` members bypass the `{$RTTI}` visibility sets
  entirely* (dcc-verified, dcc32 37.0). Fully disabling extended RTTI with
  `{$RTTI EXPLICIT METHODS([]) FIELDS([]) PROPERTIES([])}` on a class that also
  has `published` members under `{$M+}`:
  - Classic RTTI is untouched: `GetTypeData(ClassInfo)^.PropCount` and
    `IsPublishedProp` still report the `published` property normally.
  - A `private`/`public` (non-`published`) field/method/property IS correctly
    hidden from `TRttiContext` by the empty visibility sets, as expected.
  - However, a `published` field, `published` property, AND `published`
    method **all still show up via `TRttiType.GetFields`/`GetProperties`/
    `GetMethods`** despite the empty `FIELDS([])`/`PROPERTIES([])`/
    `METHODS([])` sets - i.e. `published` members are exempt from the
    `{$RTTI}` visibility-set restriction even inside the *extended* RTTI API,
    not only in the classic one: a `published` member always has extended
    RTTI, independent of the class's `{$RTTI}` settings.
- `{$WeakLinkRTTI ON|OFF}` and `{$StrongLinkTypes ON|OFF}` are two further
  directives governing whether extended RTTI **survives smart-linking**:
  `$WeakLinkRTTI` lets the linker drop a type (and its RTTI) entirely when
  nothing in the program references it; `$StrongLinkTypes` forces the opposite
  - every type and its extended RTTI is linked in even if unreferenced, which
  can noticeably increase program size on some projects.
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
  name first) is in 19.3.2.

### 19.3.2 Applying attributes

| | |
|---|---|
| **Introduced** | Delphi 2010 |
| **Deprecated** | - |
| **Status** | ✅ Current |

Attributes are written in `[ ]` immediately **before the NAME** of the
declaration they annotate, inside its section: a type, a field, a method or
routine, a property, a parameter, a generic type parameter, an enumeration
element (2.2.4), a variable (global, local or inline), a field or the tag
of a record's variant part. A constant takes none. Before a section keyword
at unit or routine level a group is `E2289` - `[A] type T = class end;` is
an error, `type [A] T = class end;` the form (the notes below give each
position).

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
or instantiated type as custom attribute`. Groups may follow one another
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
- ⚠️ *A target before an attribute* (dcc64 37.0, 2026-10-14): `[Result: Tag]
  function F` is F's result's attribute. The compiler itself reads one such
  attribute: `[Result: unsafe]` makes an interface result uncounted (20.6.1).
  The target is one attribute's, not the group's:
  `[Tag, Result: Other]` targets Other only (RTTI lists a result's
  attributes before the routine's own). It compiles on a method and on a
  unit-level function; before a procedure, a field, a property, a type or a
  parameter it is `E2289 Unresolved custom attribute`. The attribute is
  resolved and checked like any other (`[Result: Tag(Undeclared)]` is
  E2003, `[Result: TObject]` E2010). `Result` is the one target word:
  `[Self: Tag]`, `[Foo: Tag]`, `[1: Tag]` are W1074 and the attribute is
  dropped with nothing in it looked up (`[Foo: Tag(Undeclared)]` compiles),
  and `[Result]` alone is `E2029 ':' expected`.
  ⚠️ *A malformed target* (dcc64 37.0, 2026-11-13): `Result` - any case, `&Result`
  too - with anything but `:` after it is `E2029 ':' expected but ']'
  found` at that token (`'('`, `','`, `'+'` alike: `[Result(1)]`, `[Result,
  Tag]`, `[Result + 1]`), and the attribute is dropped with W1074; a `.`
  after it is a second `E2029 ',' or ']' expected but '.' found`.
  A `Result:` attribute is not E2289 where it stands: it waits for the next
  FUNCTION of the member list and lands there, across fields, procedures
  and properties (`[Result: Tag] FX: Integer; procedure P1; function F2:
  Integer;` gives F2 the attribute, no error); `class function` and a
  unit-level function take it too. Only when no function comes before the
  list ends is it `E2289 Unresolved custom attribute: TagAttribute` (the
  class's name as declared, no quotes), reported where the list ends.
  ⚠️ dcc reports an E2289 only while the compile has reported NO error yet
  (dcc64 37.0, 2026-11-20), so a source with several shows the first
  alone. Any error before it hides it, not only an E2289: an `E2003` in a declaration above
  (`var X: Undeclared;` NEWLINE `[TDbl(1)] type T4 = class end;` shows the
  E2003 alone), an attribute argument's `E2035` (`[TDbl] type T1 = ...`
  NEWLINE `[TDbl(1)] type T4 = ...`, also when the first group is taken by
  a var), and an error on the group's own line (`[TDbl] type T1 = class
  end;` is the E2035 alone, though its group dangles). An error AFTER it
  does not (`[TDbl(1)] type T4 = class end;` NEWLINE `var X: Undeclared;`
  shows both). The argument errors of later groups are reported all the
  same. So a source with several dangling groups reads as legal past the
  first - alone in a compile each is E2289.
  ⚠️ *Where the list ends* (dcc64 37.0, 2026-11-14):
  - On a parameter it ends at once: E2289 at the last name of that
    parameter's declaration (`[Result: Tag] A,` NEWLINE `B: Integer` is
    reported on B's line, `[Result: Tag] A` NEWLINE `:` NEWLINE `Integer`
    on A's), a function's parameter as well as a procedure's.
  - In a class or an interface it goes on across fields, procedures,
    constructors, properties, visibility words and nested `const` sections
    to the next `function` or `class function` (a constructor does not take
    it), and into a nested class (`public type TIn = class function G:
    Integer; end;` takes it); the `end` of a class or an interface, nested
    or not, ends it - E2289 at that `end`. A record's `end` does not: a
    `Result:` attribute in a record with no function after it goes on past
    the record (`TR = record [Result: Tag] X: Integer; end; var V: TR;`
    is E2289 at the `var`; before a program's `begin` nothing is reported).
  - Before a procedure, constructor or destructor with a body - a
    unit-level routine, a nested one, a method's implementation - it ends
    with that body: E2289 at the token after the routine's final `;` (the
    next declaration, or the program's `begin`; a function after it does
    not take it).
  - A `var` section's end ends it (`var [Result: Tag] V: Integer;`
    NEWLINE `function F: Integer;` is E2289 at `function`); a type
    declaration of a class takes it into the class (`[Result: Tag] TZ =
    class X: Integer; end;` is E2289 at TZ's `end`).
  - An attribute that did not resolve to an attribute class is its own
    error alone (`[Result: TObject] procedure P;` the E2010, `[Result: Zork]`
    the W1074) - no E2289.
  - A plain group with no member after it before a class's `end` is E2289
    at that `end`; `[Other, Tag]` there is one E2289, naming
    `TagAttribute` - one a compile, as above. In a record the group goes
    on past the `end` (`[Tag] end; var V: TR;` is E2289 at the `var`).
- ⚠️ *Positions besides a declaration's head* (dcc64 37.0,
  2026-10-14), each checked like any other
  (`[Zork]` there is W1074):
  - *A generic type parameter* (§16): before each name of a type, record,
    interface, procedural type or method parameter list - `TGen<[A] T>`,
    `TGen<K; [A] V: class>`, `TGen<T, [A] U>`, `procedure M<[A] T>`.
  - *A record's variant part* (§9.1.3): before a branch's field
    (`0: ([A] I: Integer; [A] [B] J: Byte)`), before a nested `case` (the
    group lands on that part's first field), before the tag
    (`case [A] Tag: Integer of` - RTTI shows A on Tag AND on the first
    field of the first branch), and as the last thing of a branch
    (`0: (I: Integer; [A])` compiles, no E2289).
  - *An enumeration value:* `TE = ([Tag] e1, [Tag, Tag] e2 = 5, e3)`
    compiles; the group is resolved like any other (`([Zork] f1)` is W1074,
    `([TObject] g1)` E2010).
  - *A local variable and an inline variable:* `var [A] L: Integer;` in a
    routine's declarations, and `var [A] I := 1;` and `var [Zork] I:
    Integer := 1;` (W1074) in a statement list, compile.

  dcc64 37.0, 2026-10-30.
- The attribute's name is resolved to a `TCustomAttribute` descendant; the
  `( … )` arguments must match one of its constructors (evaluated to build the
  attribute instance in RTTI). The match is ordinary constructor overload
  resolution with the ordinary errors: `[Tag(1.5)]` against `Create(I:
  Integer)` / `Create(const S: string)` is `E2250 There is no overloaded
  version of 'Create' that can be called with these arguments`, `[Tag(1,
  2)]` and arguments to a class with no constructor of its own are `E2034 Too
  many actual parameters`, and `[TDbl]` / `[TDbl()]` against a lone
  `Create(D: Double)` are `E2035 Not enough actual parameters` - but when the
  constructor is declared `overload`, TObject's parameterless `Create` joins
  the set and `[TOv]` compiles. dcc64 37.0, 2026-10-30.
  ⚠️ *The set, the order of the checks and where each is reported* (dcc64
  37.0, 2026-11-14):
  - The set is the class's `Create` and nothing else: the nearest class of
    the ancestry declaring a member `Create` gives it, its ancestors' sets
    joining while the set says `overload` (as for any call, 6.3.1) - a plain
    `constructor Create(I: Integer)` hides an ancestor attribute's
    `Create(const S: string)` (`[THide('x')]` is E2010, `[THide]` E2035),
    one declared `overload` joins it (`[TJoin('x')]` compiles). A
    `class constructor Create` is no candidate (`[TC(1)]` takes the
    instance one beside it); a constructor of another name is none
    either (`constructor Make(const S: string)` leaves TObject's: `[TMk('x')]`
    is E2034); a method named `Create` is `E2003 Undeclared identifier:
    'Create'`.
  - One candidate: each argument is converted to its parameter as a value
    is assigned (2.6.1), left to right; the first that does not convert is
    `E2010 Incompatible types: '<parameter type>' and '<argument type>'` at
    that argument and the later arguments are not converted
    (`[T2('a', 'b')]` against `Create(A: Integer; const B: string)` reports
    the `'a'` alone). The count is checked after the types: an argument
    past the last parameter is `E2034 Too many actual parameters` at that
    argument (`[Tag(1, 2)]` against `Create(const S: string)` is E2010 on the
    `1`, and an E2034 on the `2` when it stands on another line), a missing
    one `E2035 Not enough actual parameters` at the `)` - at the token after
    the name when there are no parentheses (`[T2` NEWLINE `]` reports the
    `]`'s line).
  - Two candidates or more (an `overload` set, TObject's `Create` among
    them): more arguments than any candidate takes is E2034 at the `)`;
    otherwise no candidate taking them is E2250 at the `)` (`[TA(1, 2)]`
    against `Create(A, B, C: Integer); overload;` / `Create(const S:
    string); overload;`).
  - The constant test comes after the call fits: one `E2026 Constant
    expression expected` per attribute, at the `)` - for a variable, a typed
    constant, a function's result, `@X`, a string constant for a `PChar`
    parameter (`[TPc('abc')]`; `[TPc(nil)]` compiles). A type error before it
    is reported instead: `[T2(GV, 2)]` with an Integer variable GV is the
    E2010 on the `2`, and `[TEn(TC)]` with a typed Integer constant for an
    enumeration parameter E2010, where `[TI(TC)]` is E2026.
  - A record or Variant parameter takes no constant but by the compiler's
    own rule, a string constant alone accepted: a record with `class operator Implicit(A: Integer)` - `[TR(1)]`
    is E2026, `[TR('x')]` E2010 `'TR' and 'Char'`; a Variant - `[TVa(1)]` is
    E2026, `[TVa('x')]` compiles; System.Rtti's TValue - `[TVal('x')]`
    compiles, `[TVal(1)]` and `[TVal(TObject)]` are E2026. An untyped `const U` parameter is
    `E2036 Variable required`. A type name for a `TClass` parameter is a
    class reference (`[TC(TObject)]`), but `[TC(Integer)]` is `E2029 '('
    expected but ')' found`.
  - A constant out of a parameter's range is the assignment's verdict:
    `[TB(300)]` for a Byte is `E1012 Constant expression violates subrange
    bounds`, `[TI(300000000000)]` for an Integer the warning W1012.
  - The type names are the assignment's (2.6.1): `1.5` is `'Double'` on
    dcc64 and `'Extended'` on dcc32 (an Extended variable is `'Extended'` on
    both), `'a'` `'Char'`, a constant `CS = 'abc'` `'string'`, an
    enumeration value its type; a pointer type of another unit is written
    qualified (`'System.TypInfo.PTypeInfo' and 'Integer'`).
  - dcc reports at most one error per line: two failing attributes on one
    line show the first alone.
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
  takes `BazAttribute(const S: string)` over `Baz(A, B: Integer)`. Whatever
  the suffixed name finds decides, a non-type too: a `const QAttribute = 1`
  makes `[Q]` `W1074 Unknown custom attribute: 'QAttribute'` beside a `Q =
  class(TCustomAttribute)`. A unit-qualified name takes the suffix the same
  way in that unit: `[UAt.Test(2)]` is `UAt.TestAttribute`. dcc64 37.0,
  2026-10-12. A name that already ends in `Attribute` is treated no
  differently: with `TableAttribute` and `TableAttributeAttribute` both
  declared, `[TableAttribute]` is `TableAttributeAttribute` (dcc64 37.0,
  2026-11-29).
  ⚠️ *Outside a routine body an attribute sees no ancestor's member.* In a
  class's declaration and on the parameters of a method's implementation
  header, the class's OWN members are in scope (`[Qux]` for its nested
  `QuxAttribute`, `[K]` for its constant - W1074 `'K'`), but no ancestor's,
  in the same unit or another: `[Zed]` for an ancestor's nested
  `ZedAttribute`, or `[Foo]` where an ancestor has a method `Foo`, is W1074
  as an undeclared name, and `procedure TD.M([Foo(1)] A: Integer)` beside a
  used unit's `FooAttribute.Create(const S: string)` is that class's E2010.
  In the body (`var [Zed] L: Integer;`) the ancestors' members are in scope
  as for any name there. dcc64 37.0, 2026-11-13.
  The ARGUMENTS are resolved in the same scope as the name (dcc64 37.0,
  2026-11-29): in a class's declaration `[Tag(KO)]` reads the class's own
  constant `KO` when it is declared above the attribute (below it, `E2003
  Undeclared identifier: 'KO'`), an ancestor's constant `KB` is E2003
  there and must be qualified (`[Tag(TBase.KB)]`), and in a method's body
  `var [Tag(KB)] L: Integer;` finds it unqualified.
- *An attribute is emitted with the RTTI of what it annotates:* a type's
  always, a member's when that member has extended RTTI (19.2.1).
  Resolution and checking do not depend on it. Under `{$RTTI EXPLICIT METHODS([]) FIELDS([])
  PROPERTIES([])}` a class's own attribute is still returned by
  `GetAttributes` while its public field and method (and their attributes)
  are gone (dcc64 37.0, 2026-10-30).
- ⚠️ *Constructor arguments must be compile-time constant expressions*
  (dcc-verified, dcc32 37.0), because they are resolved at compile time to
  build the attribute instance in RTTI. With an attribute whose
  constructor takes an `Integer`:
  - a literal (`[Tag(3)]`) - OK.
  - a `const` symbol (`[Tag(CVal)]` with `const CVal = 5;`) - OK.
  - a plain variable (`[Tag(GVar)]`) - **`E2026 Constant expression expected`**.
  - a function-call result (`[Tag(SomeFunc)]`) - **`E2026 Constant expression
    expected`** (same error as the variable case).
  - a class-reference argument (constructor parameter typed `TClass`, applied
    as `[ClassRef(TObject)]`) - OK: class references are among the
    allowed constant-expression kinds alongside ordinals/strings/sets.
  - Also accepted (dcc64 37.0, 2026-10-30): a real (`[TDbl(1.5)]`), a set
    constructor of constants, a constant string expression (`'a' + 'b'`),
    `SizeOf`/`Ord`/`High` folds, `TypeInfo(Integer)` for a `PTypeInfo`
    parameter, `nil` for a class-reference or pointer parameter, and an
    interface name for a `const G: TGUID` parameter. Each `E2026 Constant
    expression expected`: a typed constant (`const TypedC: Integer = 5`),
    an address (`@GV`), an open-array constructor `[1, 2]` for an `array of
    Integer` parameter, a variable for a `var` parameter (`[TVar(GV)]`),
    and a class method call (`T01.ClassName`).
  - The parameter kinds a constant can never fill, and the members (dcc64
    37.0, 2026-11-20):
    - an open array (`array of T`): any `[...]` whose elements convert to
      T is E2026, the empty `[]` too; an element that does not convert is
      `E2010` first (`[TArr(['x'])]`: `'Integer' and 'Char'`); a constant
      that is no `[...]` (`[TArr(CI)]`) is `E2192 Constants cannot be used
      as open array arguments`. `array of const`: any `[...]` is E2026
      (`[TArc([1, 'a'])]`).
    - a `var` parameter: a variable of the parameter's type is E2026, of
      another type `E2033 Types of actual and formal var parameters must be
      identical`; a literal, a true constant or a typed constant is `E2197
      Constant object cannot be passed as var parameter`. An `out`
      parameter's variable is E2026 as well.
    - a member qualified by its type: a class or static function
      (`TRec.F`, `TK.G`, `TObject.ClassName`, `TK.ClassName()`), a class
      var (`TK.CV`), and an expression over one (`'a' + TK.G`,
      `Length(TK.ClassName)`) are E2026; a member constant (`TRec.K`,
      `TK.KS`) is a constant.
- ⚠️ *No `AttributeUsage`-style target restriction exists* (dcc-verified,
  dcc32 37.0): an ordinary `TCustomAttribute` descendant with no special
  marker or metadata compiles cleanly when applied to four different
  target kinds - a type, a field, a method, and a formal parameter - in the
  same program, with no restriction-related error or warning from any of the
  four placements. Object Pascal has no language mechanism (unlike .NET's
  `AttributeUsageAttribute`) to declare that a given attribute class may only
  be attached to certain kinds of declarations.
- ⚠️ *A group annotates the next member, whatever ends before it*
  (dcc-verified, dcc64 37.0, 2026-09-30): after a `var`,
  `const` or `type` section - at unit level, in a routine's declarations,
  and in a class or record body after a `var`, `class var`, `const` or
  nested `type` section - a group followed by no name of that section is
  the attribute of the routine, method or property after it:
  `class var F: Integer; [A] procedure M;` gives `M` the attribute `A`, and
  so does `const C = 1; [A] [B] procedure M;` (both). It crosses a
  visibility word: `private [A] public procedure M;` and
  `class var F: Integer; [A] public procedure M;` annotate `M`, and
  `const C = 1; [A] strict private FX: Integer;` annotates the field `FX`.
  A group before a name of the section is that declaration's
  (`var X: Integer; [A] Y: Integer;`) - except a constant's, below. A
  group with no member after it - before
  a class's `end`, before `implementation`, before a routine's `begin` - is
  `E2289 Unresolved custom attribute`. The ancestry check still applies
  where the group lands: `var GX: Integer; [TNotAnAttr] procedure P;` is
  E2010.
  - ⚠️ *A constant never takes a group:* `const [A] K = 1;` passes A on
    like any other group - in a class, `public const [A] K = 1; procedure
    M;` gives `M` the attribute (RTTI) - and with nothing after it the group
    is E2289: before a class's `end`, before a routine's `begin`, before
    `implementation` after a unit's interface constant.
  - ⚠️ *Before a section WORD at unit or program level a group is E2289:*
    `[A] type T1 = class end;`, `[A] const C = 1;`, `[A] var V: Integer;`,
    after a type, a var or a routine alike. Inside a class the word is
    crossed as above (`[B] const K = 1; published procedure M2;` gives `M2`
    the attribute B, RTTI).
  - ⚠️ *A program's main block is the exception:* a dangling group before a
    program's `begin` (`const C = 1; [A] begin end.`, `const [A] C = 1;
    begin end.`) compiles with no diagnostic.
  - ⚠️ *A routine's declarations and a unit's implementation* (dcc64 37.0,
    2026-11-20): a routine's declarations behave as a
    unit's - a section word ends the group there too (`procedure P; const
    [A] LC = 2; var L: Integer; begin end;`, `procedure P; [A] const LC =
    2;`, `type T0 = Integer; [A] var L: Integer;`), and so does `label`,
    `resourcestring` and `threadvar` as any section word; a group left after
    `const [A] C = 1; D = 2;` goes on past the other constants of its
    section. The routine after it takes it, nested or not (`procedure P;
    const [A] LC = 2; procedure N; ...`, `const [A] C = 1; procedure P;`). In
    a unit's implementation the unit's `end` ends it (E2289 at `end`) and
    so does a legacy `begin` initialization, while `initialization` takes it
    with no diagnostic, as a program's `begin` does. The E2289 is reported
    at the token that ends the group: the section word, the `begin`,
    `implementation` or `end`.

  dcc64 37.0, 2026-10-30.
- ⚠️ *Any expression is accepted as an attribute, and dropped* (dcc-verified,
  dcc64 37.0, 2026-10-02): `['abc']`, `[1 + 2]`, `[-X]`,
  `[nil]`, `[(TA)]`, `[(TA)(1)]`, `[[1]]`, `[1..2]`, `[inherited]` compile with
  `W1074 Unknown custom attribute` and annotate nothing, and the names in them
  are not looked up: `[(Undeclared)]`, `[-Undeclared]`, `['a' + Undeclared]`
  compile. A NAME is resolved first: an attribute class takes its arguments and
  nothing more (`[TA + 1]`, `[TA(1) + 1]`, `[TA(1).ClassName]`, `[TA[1]]`,
  `[TA<Integer>]`, `[TA = TA]` are E2029 `',' or ']' expected`), its arguments
  checked (`[TA(Undeclared)]` is E2003); another type is E2010 (`[TObject]`,
  `[Integer]`); any other name - a constant, a variable, a function, an
  undeclared one - is W1074 `Unknown custom attribute: 'C'` (`[C]`, `[F(1)]`,
  `[Undeclared]`), and the tokens after it are skipped up to the `,` or `]`
  unchecked: `[C + 1]`, `[C.X]`, `[C(Undeclared)]`, `[Undeclared + 1]`, even
  `[C + + ]` and `[C (]` compile, while `[C )]`, `[C begin]`, `[C;]` are E2029.
  ⚠️ In detail (dcc64 37.0, 2026-11-14):
  the name is looked up suffix first as any attribute's (`[Tag + 1]` with
  only a `TagAttribute` is E2029); another type is `E2010 Incompatible
  types: 'TObject' and 'TCustomAttribute'` (`[TObject + 1]`, `[Integer +
  1]`); an attribute class's arguments are judged before the token after
  them (`[TA(1) + 1]` for a TA with no constructor of its own is E2034); a
  dotted name past an attribute class is E2029 at the `.`
  (`[TA.ClassName]`); and after a name that is no attribute class a
  bracket in the skipped run does not end where it seems to: `[C[1]] F:
  Integer;` is `E2029 ',' or ']' expected but identifier 'F'
  found`. A word in the message is upper-cased (`but 'TO' found`).
  Only the FIRST segment of a dotted name decides it: `[Undeclared.X]` and
  `[SysUtils.Undeclared]` under `uses System.SysUtils` are W1074, but a unit
  qualifier is looked into - `[System.Undeclared]`, `[ThisUnit.Undeclared]` are
  E2003.
  ⚠️ The warning's text names what the name found, only when it found a
  declaration: `[C]`, `[C + 1]`, `[C.X]`, `[C(Undeclared)]` are `W1074
  Unknown custom attribute: 'C'`, `[System.MaxInt]` `...: 'MaxInt'` (past a
  unit qualifier, the segment it qualifies), `[Q]` beside `const QAttribute
  = 2` `...: 'QAttribute'`; an undeclared name (`[Undeclared]`,
  `[Undeclared.X]`), an expression (`[1 + 2]`, `['abc']`) and a target
  other than Result (`[Foo: TA]`) are `W1074 Unknown custom attribute`, no
  name (dcc64 37.0, 2026-11-13). With `{$WARN UNKNOWN_CUSTOM_ATTRIBUTE
  OFF}` the same attribute is reported as `W1025 Unsupported language
  feature: 'custom attribute'` instead (C.2.26); it is an error only
  behind a unit qualifier (E2003, above).
  A group's attributes are judged one by one (`[TA, 'x', TA(2)]` keeps both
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
    caching/reordering. The RTL marks e.g. `TObject.FRefCount` with it.
  - `[weak]` / `[unsafe]` (fields, variables and parameters; `[Result:
    unsafe]` for a function's result) - reference-counting opt-outs; full
    semantics, the E2584 placement check included, in ch.20 20.6 (ch.14
    14.3.2 summarizes).
- *A magic attribute is recognized after ordinary attribute name
  resolution (19.3.2), by the class the name resolves to* -
  `System.WeakAttribute`, `UnsafeAttribute`, `VolatileAttribute`,
  `RefAttribute` - not by the name's spelling. A class of the same name
  found first is an ordinary attribute: with a program's own `WeakAttribute
  = class(TCustomAttribute)`, `[weak] FI: Integer` compiles with no E2584
  and has no weak semantics (`HasWeakRef` is False), while `[System.Weak]`
  and `[System.WeakAttribute]` on an interface field are the compiler's
  (`HasWeakRef` True). dcc64 37.0, 2026-11-29.
- *Related toolchain attributes:* `[HPPGEN('C++ decl')]` (emit a custom C++Builder
  header declaration) and
  `[Align(N)]` are likewise compiler-consumed. Ordinary attribute syntax; no
  grammar impact.
- *AST:* same attribute nodes; tag `magic: ref|volatile|weak|unsafe` after resolution.

---

## 19.4 `TValue` & reflective invocation

### 19.4.1 `TValue`

| | |
|---|---|
| **Introduced** | Delphi 2010 |
| **Deprecated** | - |
| **Status** | ✅ Current |

`TValue` (RTL record) is a type-erased container holding a value of any type,
used by reflective property reads and method invocation.

**Semantics & parsing notes**

- Purely an RTL type (no syntax): the reflective `Invoke`/`GetValue` APIs
  return and accept `TValue`.

### 19.4.2 Virtual method interceptors

| | |
|---|---|
| **Introduced** | Delphi 2010 |
| **Deprecated** | - |
| **Status** | ✅ Current |

`TVirtualMethodInterceptor` (RTL) allows intercepting virtual calls at runtime via
RTTI - an RTL facility built on the metadata above, no language syntax.
