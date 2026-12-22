# 13 - Properties & Events

Properties (the encapsulation mechanism), their array/indexed/default forms,
streaming specifiers, and the method-pointer-based event model.

Builds on [ch.11](11-classes.md); method pointers recap [ch.06
§6.6](06-routines.md#66-procedural-types).

## Chapter grammar umbrella

```ebnf
PropertyDecl = "property" Ident [ PropArray ] [ ":" TypeRef ]
               [ "index" ConstExpr ]
               [ "read" Designator ] [ "write" Designator ]
               [ "stored" ( Ident | ConstExpr ) ]
               [ "default" ConstExpr | "nodefault" ]
               [ ImplementsClause ]                      (* "implements" TypeRef { "," TypeRef },
                                                            14.4.1 *)
               DispSpec ";"
               [ "default" ";" ] ;                       (* default array property, 13.1.4 *)
               (* with a type: "read" or "write" is required (E2128), except
                  in a dispinterface, whose property takes neither; without a
                  type: a redeclaration of an inherited property, which takes
                  any of the specifiers or none - 13.1.1 *)
PropArray    = "[" FormalParams "]" ;
DispSpec     = [ "readonly" | "writeonly" ] [ "dispid" ConstExpr ] ;
               (* dispinterface only, and there the property's only clauses
                  (14.1.2); empty everywhere else *)
```

The order of the clauses is enforced and each is written at most once
(13.1.1, which also has the table of the clauses a class, a record, a
helper, an interface and a dispinterface take). The array-default `default`
comes after the declaration's own `;` (13.1.4). No hint directive can follow
a property (13.1.1).

---

## 13.1 Properties

### 13.1.1 Property declaration

| | |
|---|---|
| **Introduced** | Delphi 1 (1995) |
| **Deprecated** | - |
| **Status** | ✅ Current |

A property exposes controlled access to state via `read`/`write` specifiers that
name a field, method, or (for class props) class member.

**Example**

```pascal
type
  TFoo = class
  private
    FValue: Integer;
    procedure SetValue(V: Integer);
  public
    property Value: Integer read FValue write SetValue;
  end;
```

**Semantics & parsing notes**

- ⚠️ *Properties are not storage.* `read`/`write` map to a field (direct) or a
  method (getter/setter). A read on a method-backed property lowers to a call; a
  write to a method lowers to a setter call; field-backed lowers to a field access.
- ⚠️ *Read-only (no `write`) and write-only (no `read`) are legal, and each
  has one error* (dcc64 37.0, 2026-10-30, 2026-11-20 and 2026-12-20):
  - a write-only property named anywhere but as the target of `:=` is
    `E2130 Cannot read a write-only property`, BEFORE any other check of
    the place: the source of an assignment, an operand (`O.WO = 1`, `O.WO
    + 1`), a `case` selector, a `for` bound, an index, an argument of any
    mode (`PV(O.WO)` for a `var` parameter is the E2130, not an E2197),
    `@O.WO`, `Inc(O.WO)`, `SizeOf(O.WO)`, `Writeln(O.WO)`, the statement
    `O.WO;`, an element of a write-only array property (`X := O.W[0]`),
    in a `with` body;
  - a read-only property as the target of `:=` or as a `for` counter (`for
    O.RO := 1 to 2 do`) is `E2129 Cannot assign to a read-only property` -
    an interface's too (`R.X := 1`), an array property's element (`O.A[0]
    := 1`, and `O[0] := 1` through it as the default), a class property
    (`TA.CRO := 1`), one named in a `with` body;
  - every other place that needs a variable refuses a property by the
    next bullet, read-only or not (`Inc(O.RO)` is E2064, `PV(O.RO)`
    E2197).

  Whether a property has a `read` / `write` is its declaration's, or - for
  a redeclaration without a type - the nearest one up the chain that names
  it (*Redeclaration* below). The verdict is the declaration's whatever
  unit declares it: a library class's or helper's property is judged as a
  unit's own - `S.Length := 5` and `S.Chars[1] := 'a'` through
  System.SysUtils' string helper, `L.Count := 1` of a `TStringList`,
  `D.RO := 2` through a redeclaration `property RO;` of another unit are
  each E2129, `I := B.WO` E2130 (dcc64 37.0, 2026-12-10).
- ⚠️ *A property is no variable,* writable or not: one read from a field is
  a value with storage, one read through a getter a plain value (the
  operand classes of 4.14, which has the verdict of every place that wants
  a variable). So `Inc(Obj.Prop)` and `O.RR.A := 1` (a field of a record
  property) are `E2064 Left side cannot be assigned to`, and passing it to
  a `procedure P(var X: Integer)` is `E2197 Constant object cannot be
  passed as var parameter` - where a field of the same type compiles. A
  `var` parameter of the property's own SETTER is another matter (13.1.6).
  dcc32 37.0; dcc64 37.0, 2026-11-20.
- ⚠️ *An accessor's name is a member lookup in the declaring type alone,
  at the property's own position* (dcc64 37.0, 2026-10-30 and 2026-12-20):
  `read` and `write` name one of the type's fields and methods declared
  ABOVE the property, then an INHERITED member visible from there
  (11.2.1), of another unit's ancestor too (`read GetWordBoolProp write
  SetWordBoolProp`, both an ancestor's) - and nothing outside the type,
  unlike a method BODY, which sees every member of its class and the
  unit's names.
  - *Not found is `E2168 Field or method identifier expected`*, one per
    `read`, `write` and `index ... read`, at the name (`read FP2 write
    SetP2` with both below is two): a member declared below the property
    (`property P: Integer read GetP;` followed by `function GetP:
    Integer;`, `property Q read FQ` above a later `private FQ: Integer`,
    in a descendant too), a unit's variable, routine or constant (`read G`
    of a global `G`; dcc64 37.0, 2026-12-02), and a member of an OUTER
    type - a nested class's `class property N1: Integer read OCV` over
    the outer class's `class var OCV`. `read;` / `write;` with no name
    takes the `;` for one: E2168 at the token after it.
  - *A helper's property* names the helper's own members and those of its
    ancestor helpers (15.3.1), never the extended type's: `property PX:
    Integer read X` and `read GetX` over the extended class's field and
    method are E2168.
  - A name the class declares only BELOW the property binds an ancestor's
    member of that name when one is visible, and compiles: an ancestor's
    virtual method overridden or reintroduced below (a list box descendant
    that reads `GetDragImages` above its own `override` of TControl's
    protected one), an ancestor's protected field redeclared below, an
    ancestor's `private` member of the SAME unit. With no visible
    inherited member of the name - an ancestor's `private` member of
    another unit, a `strict private` one in any unit - it is E2168. dcc64
    37.0, 2026-11-22.
  - *`stored` is the same lookup, and a name that is no member is read as
    a constant expression* in the scope of the type's declaration (3.3.2):
    a unit's constant and an outer type's constant compile (`stored
    GBool`, a nested class's `stored OK`); a unit's function or variable
    and an outer type's class var or static function are `E2026 Constant
    expression expected`; a function or a field declared below the
    property, like a name declared nowhere, is `E2003 Undeclared
    identifier: 'IsBelow'` - with or without `write` and `default`, in a
    `published` section too (dcc64 37.0, 2026-11-29).
  - Whether the member found must be an instance or a class one is
    15.1.3 (E2355, E2356); `stored` is not asked - an instance property's
    `stored CBool` over a `class var` and `stored SSt` over a `static`
    class function compile.
- ⚠️ *An accessor's signature follows from the property's declaration, one
  rule for every kind of property* (dcc64 37.0, 2026-11-29 and
  2026-12-20) - in a class, a record, an `object`, an interface, a helper
  and for a class property alike. With T the property's type, A its array
  parameters (13.1.2) and X one parameter for its `index` (13.1.3):

  | clause | what it names |
  |---|---|
  | `read` | a field of type T - also a field of a record field or a constant-indexed element of an array field (`read FRec.X`, `read FArr[1]`) -, or `function(A; X): T` |
  | `write` | such a field, or `procedure(A; X; V: T)`, V by value or `const` |
  | `stored` | a Boolean constant expression, a Boolean field, or `function(X): Boolean` - WITHOUT A |

  - *T is the IDENTICAL type* (an alias of it included), not an
    assignable one. A field of another type is E2010 naming the property's
    type and the field's: `property P: Integer` over a `Byte`, a `0..9` or
    a `string` field is `E2010 Incompatible types: 'Integer' and 'Byte'`
    (`'TSub'`, `'string'`), `property P: TB read FD` over a field of the
    descendant class TD `'TB' and 'TD'`; a `stored` field or function
    that is not Boolean is `'Boolean' and 'Integer'`. A getter of another
    result type is E2008: `GetByte: Byte` for an Integer property, `GetP:
    PChar` for a string one, `GD: TD` for a TB one.
  - *A method of any other shape is `E2008 Incompatible types`,* at the
    token after the accessor's name: a procedure named by `read`, a
    function named by `write`, a missing or an extra parameter (a getter
    without the X of an `index`, a getter with a parameter of an
    unindexed property, a parameterless getter of an array property), a
    setter whose V is of another type (`SB(V: Byte)` for an Integer
    property), a parameter of A that differs in type, MODE or written
    default (13.1.2), an X that is no Integer or enumeration (13.1.3), a
    `stored` function that takes A (`property P[I: Integer]: Integer read
    GA stored IsStA` over `IsStA(I: Integer): Boolean`; a parameterless
    `IsSt` compiles) or lacks X. A field where A is not empty is the same
    E2008 (13.1.2).
  - *A setter's V by `var` or `out` is E2282* (13.1.6).

  `default` and `nodefault`: 13.1.5; `implements`: 14.4.1.
- ⚠️ *Which clauses a property takes, by the type that declares it* (dcc64
  37.0, 2026-12-20; the record helper's and the dispinterface's
  `implements`, the record's rows of an instance property and the class
  helper's class property 2026-12-21):

  | | class, `object` | class property | record | record helper | class helper | interface | dispinterface |
  |---|---|---|---|---|---|---|---|
  | `read`, `write` | yes | yes | yes | yes | yes | yes | E2231 |
  | `index` | yes | yes | yes | yes | yes | E2207 | E2231 |
  | `stored` | yes | E1030 | E2463 | E2475 | yes | E2207 | E2182 |
  | `default` value, `nodefault` | yes | yes | E2463 | E2475 | yes | E2207 | E2231 |
  | `implements` (14.4.1) | class: yes; `object`: E2258 | E1030 | E2258 | E2258 | E2258 | E2258 | E2258, then dcc stops with an internal error (F2084) |
  | `readonly`, `writeonly` | E2029 | E2029 | E2029 | E2029 | E2029 | E2029 | yes |
  | `dispid` | E2183 | E2183 | E2183 | E2183 | E2183 | E2183 (a method takes one, 14.1.1) | yes |

  The texts: `E1030 Invalid compiler directive: 'stored'`
  (`'implements'`); `E2463 'stored' directive not allowed in record type`
  (`'default'`, `'nodefault'`); `E2475 'stored' directive not allowed in
  record helper type`; `E2207 'stored' clause not allowed in interface
  type` (`'index' clause`, `'default' clause`, `'nodefault' clause`);
  `E2231 'read' directive not allowed in dispinterface type` (`'write'`,
  `'index'`, `'default'`, `'nodefault'`), one per property, naming the
  first written; `E2182 'stored' clause not allowed in OLE automation
  section`; `E2258 Implements clause only allowed within class types`;
  `E2029 ';' expected but identifier 'readonly' found`; `E2183 Dispid
  clause only allowed in OLE automation section`. The class-property
  column holds in a class, an `object` and a class helper (whose
  `implements` stays the helper's E2258); in a record and a record helper
  a class property's `stored`, `default` and `nodefault` are the type's
  own E2463 / E2475.
- ⚠️ *The clauses come in the grammar's order, each at most once* (dcc64
  37.0, 2026-10-31, 2026-12-02 and 2026-12-20):
  - *Where `read` or `write` is due* - after the type, and after `index
    N` - any other token is E2128, worded by the token: an identifier is
    `E2128 READ or WRITE clause expected, but identifier 'stored' found`
    (`property P: Integer stored False;`, `default 1 read FI`, a second
    `index`, a hint word - `property P: Integer deprecated read FP;`), any
    other token `E2128 INDEX, READ or WRITE clause expected, but ';'
    found` (`property P: Integer;`, `property P: Integer index 1;`). So
    a property declared with a type needs `read` or `write` - `index`,
    `stored`, `default` or `nodefault` alone do not make one, in a
    descendant over an inherited property too (`property PI: string;`).
    `implements` there (`property A: IA implements IA read FA;`) is the
    E2128 and `E2261 Implements clause only allowed for readable
    property`, with `read` taken after it.
  - *After the last clause read the `;` is due* - after `implements`, a
    `,` or the `;`. A clause word out of its order, or written a second
    time, is `E2029 ';' expected but identifier '<word>' found` at the
    word: `write S read G`, `read G index 1`, `read FI read FI`, `read FI
    write FI read FI`, `default 5 stored False`, `nodefault stored
    False`, `default 5 nodefault`, `nodefault default 5`, `stored False
    stored True`; after `read FA implements IA` a `write`, `stored` or
    `default` is `E2029 ',' or ';' expected but identifier 'write'
    found`, the interface list read on. In a dispinterface `dispid 1
    readonly`, `readonly writeonly` and `dispid 7 dispid 8` are the same
    E2029 at the second word, `readonly dispid 1` compiles.
  - What follows the E2029 is dcc's recovery: the word is read as the
    next member's name (`read G index 1` adds `E2029 ',' or ':' expected
    but number found` at the `1`). Beside an accessor that fails its
    check - `read GI write SI index 1` with GI and SI indexed - an
    `E2008` stands at the token after each accessor's name; which of the
    rows of one line are printed is 1.3.6's rule for messages close
    together.
  - *The type is a type identifier* (6.2.6), so `property S: string[3]
    read FS;` is `E2128 ... but '[' found`; dcc's recovery keeps `string`
    as the type and reads the clauses, so with `FS: string[3]` it adds
    `E2010 Incompatible types: 'string' and 'ShortString'` - the row
    `property S: string read FS` gives alone, a consequence of the
    `E2128` (dcc64 37.0, 2026-12-18).
- *A clause with its operand missing* (dcc64 37.0, 2026-12-15): `stored;` and
  `default;` are `E2029 Expression expected but ';' found`,
  `implements;` `E2029 Identifier expected but ';' found`, an index list
  with no parameter (`property Items[]: ...`) `E2029 Identifier expected
  but ']' found`. A second `;` after a property (`read FX;;`) is no empty
  member: `E2029 'END' expected but ';' found`.
- `read`/`write`/`index`/`stored`/`default`/`nodefault`/`implements` are
  **directives** (B.4.2), keyword only inside a property declaration - elsewhere
  valid identifiers.
- ⚠️ *A property may be NAMED by any directive word* - including the specifier
  words themselves: `property default: string read FData;`,
  `property on: string ...`, `property index: ...` all compile.
  Only the parse position distinguishes the name from a specifier.
- ⚠️ *A property takes no hint directive, before or after its semicolon:*
  `property P: Integer read FP deprecated;` is `E2029 ';' expected but
  identifier 'deprecated' found` at the hint word, and so are `deprecated
  'm'`, `platform`, `experimental` and `read FP write FP deprecated;`;
  `library` is `E2029 ';' expected but 'LIBRARY' found`. After the
  semicolon, `property P: Integer read FP; deprecated;` reads `deprecated`
  as a field name: `E2169 Field definition not allowed after methods or
  properties` in a class and a record, `E2599 Field definition not allowed
  in helper type` in a helper and `E2209 Field declarations not allowed in
  interface type` in an interface; the reserved word `library` there starts
  no field: `E2029 'END' expected but 'LIBRARY' found`, in a class, a
  record, a helper and an interface alike. dcc64 37.0, 2026-10-31,
  2026-12-02 and 2026-12-11.
  A hint before any specifier is the E2128 of the clause order above.
- *A specifier word where the type or a value belongs:* `property X: read
  FX;` is `E2005 'Read' is not a type identifier` (`'Write'` alike), and
  `property X: Integer index read G;` `E2026 Constant expression expected`
  at `read` (dcc64 37.0, 2026-12-02).
- ⚠️ *Redeclaration.* A descendant may redeclare an inherited property **without a
  type**: `property Items;` (visibility only), `property Y read GetX;` (new
  accessor), `property X default 5;` (streaming specifier). All three are the
  SAME property - dcc resolves the redeclaration against the nearest inherited
  property of that name, and the redeclared form inherits its type. A
  redeclaration **with a type** (`property X: string read FS;`) is a NEW property
  that hides the inherited one, like an undecorated same-named method (12.2.3):
  a bare `property X;` below it refers to the hiding one (dcc64 37.0,
  2026-11-29).
  A typeless redeclaration needs the inherited property: a name no ancestor
  declares a property under is `E2147 Property 'Nope' does not exist in
  base class`. It may carry any one specifier alone - `property PRO write
  FI;`, `property PI index 3;`, `property PI nodefault;`, `property PRO
  stored False;` all compile - and what it does not write it keeps:
  `property P;` leaves an inherited read-only P read-only (`D.P := 1` is
  E2129), `property P2 write SetI;` makes it writable (`D.P2 := 5`
  compiles while `O.P2 := 5` through the ancestor is E2129). dcc64 37.0,
  2026-11-20 and 2026-11-29.
  Where an ancestor declares the name as something else - a method, a
  field - it is `E2174 'M' not previously declared as a PROPERTY` (dcc64
  37.0, 2026-12-16); an interface takes no redeclaration (E2206, 14.5.2).
- ⚠️ *`W1009 Redeclaration of 'M' hides a member in the base class`*
  (`HIDING_MEMBER`): a property declared WITH a type - a class property,
  an array or indexed one too - whose name finds in the ancestors, by the
  lookup W1010 uses (12.2.3: nearest ancestor first, a helper in scope
  before the class, a member the class cannot see passed over), a member
  that is NOT a property: a field, a
  class var, a constant, a nested type, a method of any kind, a
  constructor. A property found - in the ancestor or in its helper - is
  silent, and so is every other declaration over an inherited member: a
  field over a method, a method over a field (W1010 is for a virtual one
  only), a constant, class var or nested type over anything. Nothing but
  the identifier silences it - `reintroduce` is not a property's
  directive. In a class, an interface (`property N` in `IB =
  interface(IA)` over IA's method, over `QueryInterface`) and an
  `object` type; not in a helper. The name is the property's own
  spelling (`property meth` over `Meth`: `'meth'`). Position and state:
  the `:` before the property's type (1.3.6). dcc64 37.0, 2026-11-27.
- *AST:* `PropertyDecl { name, type, reader?, writer?, index?, … }`.

### 13.1.2 Array properties

| | |
|---|---|
| **Introduced** | Delphi 1 |
| **Deprecated** | - |
| **Status** | ✅ Current |

A property indexed by one or more parameters; access uses `[]`.

**Example**

```pascal
property Items[Index: Integer]: TItem read GetItem write SetItem;
```

**Semantics & parsing notes**

- ⚠️ The getter/setter take the index parameter(s); `Obj.Items[3]` lowers to
  `Obj.GetItem(3)` (read) / `Obj.SetItem(3, v)` (write). Array properties **cannot**
  be field-backed - `read`/`write` must be methods of the signature 13.1.1
  gives. dcc reports a field there (`read FArr`, even an array field) the
  same way as an accessor whose parameters do not match (`GetBad(I:
  string)` for `[I: Integer]`): `E2008 Incompatible types`. An array
  property cannot be `published` (`E2188 Published property 'Items' cannot
  be of type ARRAY`, 13.2.1). dcc64 37.0, 2026-10-30.
- *The parameters are compared with the accessor's in full* - type,
  MODE and default value. A parameter may be `var`, `out` or `const`
  (`property P[var I: Integer]: Integer read GetV` over `GetV(var I:
  Integer)` compiles, `[out I: Integer]` over `out` accessors too), but
  `[const I: Integer]` over `GetA(I: Integer)` and `[I: Integer]` over
  `GetC(const I: Integer)` are E2008 - in a record, an interface and a
  helper alike; `[I: Integer = 0]` is E2008 over `GetA(I: Integer)` and
  compiles over `GetD(I: Integer = 0)`. dcc64 37.0, 2026-11-29 and
  2026-12-20. The default value goes
  one way only: an accessor's default the property does not write is no
  mismatch (`ThemeForDPI[Element: TThemedElement; DPI: Integer]` over
  `GetThemeForDPI(Element: TThemedElement; DPI: Integer = 0)`, Vcl.Themes,
  compiles), and the two defaults need not be the same value (`[I: Integer
  = 1]` over `GetD(I: Integer = 0)` compiles). dcc64 37.0, 2026-12-17.
- *Of the streaming specifiers* (13.1.5) an array property takes `stored`
  and `nodefault` (`read GetA stored False;` compiles; a `stored` function
  takes none of the array parameters, 13.1.1); a value `default`
  is refused - `read GetA default 5;` is `E2010 Incompatible types:
  'Procedure' and 'Integer'`. dcc64 37.0, 2026-11-29.
- An array property is read only with its index: `I := R.Idx;` is `E2029
  '[' expected but ';' found` at the token after the name (dcc64 37.0,
  2026-12-18).
- The `[ ... ]` here is a parameter list in the *declaration*, but indexing at the
  *use* site (shares `Selector` `[ExprList]`, §B.8).
- ⚠️ *The index parameter's NAME is a placeholder with no scope of its
  own:* nothing can refer to it, the accessors included. `Obj.Items[3]`
  passes its index by POSITION (ch.06), so the name need not be the
  accessor's parameter name (`property ShortCuts[Index: Integer]` over
  `function GetShortCuts(I: Integer): TShortCut`).

### 13.1.3 Indexed properties (`index` directive)

| | |
|---|---|
| **Introduced** | Delphi 1 |
| **Deprecated** | - |
| **Status** | ✅ Current |

Multiple properties can share one getter/setter, distinguished by an `index`
constant passed to the accessor.

**Example**

```pascal
property Left:   Integer index 0 read GetCoord write SetCoord;
property Top:    Integer index 1 read GetCoord write SetCoord;
// GetCoord(Index: Integer): Integer;  SetCoord(Index, Value: Integer);
```

**Semantics & parsing notes**

- The `index N` constant is passed as an extra Integer-compatible argument.
  Distinct from *array* properties, but the two combine, and then its
  position matters: the index goes AFTER the array parameters and BEFORE a
  setter's value. With `property X[I: Integer]: Integer index 7 read Get
  write SetIt`, `O.X[1] := O.X[2] + 40` calls `Get(2, 7)` and `SetIt(1, 7,
  40)` - `function Get(I, Idx: Integer)`, `procedure SetIt(I, Idx, V:
  Integer)`. For a plain indexed property this reduces to "index first":
  `GetCoord(Index)`, `SetCoord(Index, Value)`.
- *The constant is an integer or an enumeration value, and its range is
  not checked:* `index 'a'` is `E2010 Incompatible types: 'Char' and
  'Integer'`, `index 1.5` `'Double' and 'Integer'`, `index True`
  `'Boolean' and 'Integer'` (over an enumeration accessor too), `index
  nil` `'Pointer' and 'Integer'`; `index 3000000000` and `index -1` over
  an Integer accessor and `index 5` over one of a two-value enumeration
  compile with no message. dcc64 37.0, 2026-12-20.
- The accessor's index parameter must be an `Integer` (`LongInt`) or an
  enumeration, whatever the constant: `index 300` over `GetP(Idx: Byte)` is
  `E2008 Incompatible types`, and so is `index 255` over a Byte, any index
  over a Word, Cardinal, SmallInt, ShortInt, Int64 (NativeInt on Win64), a
  Boolean, a string, a subrange (`0..9`) or a distinct `type Integer`;
  `index e1` over an Integer and `index 1` or another enumeration's value
  over a `TE` compile. dcc64 37.0, 2026-11-21.
- An `index` on a FIELD-backed property is accepted and ignored: `property
  P: Integer index 3 read FI write FI` compiles and reads/writes `FI`
  plainly (`O.P := 9` then `O.P` and `O.FI` are both 9). dcc64 37.0,
  2026-10-30.
- *The accessor's whole signature is checked by 13.1.1's rule, `E2008`
  for any mismatch:* a getter without the index parameter (`index 1 read
  GetBad`, `GetBad: Integer`), a getter whose result is not the property's
  identical type (`GetS(Index): string` and `GetE(Index): Byte` for an
  Integer property). An inherited getter of another
  unit, and an array property with an `index` (`Arr[const S: string]:
  Integer index 4 read GetA`, `GetA(const S: string; Index: Integer)`),
  compile. An overloaded accessor: `E2271 Property getters and setters
  cannot be overloaded` beside an `index` (`GetC(Index: Integer)` +
  `GetC(const S: string)`), while an array property's overloaded getter
  compiles - dcc picks by signature there, and two overloads that both
  fit the accessor's shape are `E2251` at the property (6.3.8). dcc64
  37.0, 2026-11-13 and 2026-12-22. An
  array property WITH an `index` and an overloaded accessor is `E2271`
  too (dcc64 37.0, 2026-12-17).

### 13.1.4 Default array property

| | |
|---|---|
| **Introduced** | Delphi 1 |
| **Deprecated** | - |
| **Status** | ✅ Current |

An array property may be marked `default`, allowing `Obj[i]` shorthand
for `Obj.Prop[i]`.

**Example**

```pascal
property Items[I: Integer]: TItem read GetItem; default;
// usage: MyList[0]  ==  MyList.Items[0]
```

**Semantics & parsing notes**

- ⚠️ *Trailing `default`* (after the specifiers) marks the **default array
  property** - distinct from the `default ConstExpr` *value* specifier (13.1.5).
  They are told apart by position/operand: bare `default;` after the
  declaration's own `;` = default array property; `default 0;` = default
  value. `read G default;` reads `default` as the value specifier with its
  expression missing - `E2029 Expression expected but ';' found`, and
  `A[0]` then is `E2149 Class does not have a default property` - while
  `read G; default;` compiles (dcc64 37.0, 2026-10-31). A bare
  `default;` on a non-array property is `E2132 Default property must be an
  array property` (dcc64 37.0, 2026-10-30) - unless the class already has a
  default array property, where it is `E2131 Class already has a default
  property` instead (dcc64 37.0, 2026-11-20).
- ⚠️ *`W1075 Overloading a similar index type by declaring an array property
  '%s'`* (id `OVERLOADING_ARRAY_PROPERTY`, on by default, no MSBuild
  property; dcc64 and dcc32 37.0, 2026-11-29): a class declares an array
  property with ONE index parameter under the NAME of an inherited array
  property with one index parameter, and the two index types are different
  whole-number types of the platform - by size or by sign: `Integer` over
  `NativeInt` on Win64 (`TList.Items` takes a NativeInt), `Int64` over
  `NativeInt` on Win32, `Cardinal` or `Byte` over `Integer` on both. The
  same type, a `string`, a Boolean, an enumeration against an integer, and
  another NAME are silent; `default` on either side changes nothing (a
  redeclared non-default `Items` warns too), and the ancestor's property is
  found through intermediate classes. The row stands at the token after
  the property's declaration (its `default;` included) - the next member or
  the class's `end` - and the setting is read there.
- `Obj[i]` on a class with a default array property lowers to the property access.
  ⚠️ *Including an INHERITED one* - the search walks the ancestor chain, so
  `Coll[I]` is legal on any `TCollection` descendant even though `Items` is
  declared on `TCollection` itself.
- ⚠️ *Overloaded default array properties:* a class may declare **several** array
  properties under the SAME name, each marked `default`, differing by index
  signature - indexing picks the overload by index type: `property
  Item[const Index: Integer]` and `property Item[const Index: string]`,
  both `default`, are an overload set, not an E2004.
  The boundary (dcc64 37.0, 2026-11-29): only a declaration marked
  `default;` may reuse the name of an array property the class already
  declares. Where the earlier one is `default` too, the two overload - by
  `O[..]` and by name, `O.Item[..]`, alike - and an index no overload takes
  is `E2250 There is no overloaded version of 'Item' that can be called
  with these arguments`. Where the earlier one is NOT `default`, the new
  one replaces it under the name: over `property A[I: Integer]: Integer
  read GetA;` then `property A[const S: string]: Integer read GetS;
  default;`, both `O[1]` and `O.A[1]` are `E2010 Incompatible types:
  'string' and 'Integer'`. A later declaration without `default;` -
  neither marked, or only the first - is `E2004 Identifier redeclared:
  'A'`, as two plain properties of one name are; a second default property
  under ANOTHER name is `E2131 Class already has a default property`, at
  its `default` word, in a record too (dcc64 37.0, 2026-12-16).
- *A typeless redeclaration can make the inherited property the default
  one:* `TDer = class(TBase) public property Items; default; end` over
  TBase's `protected property Items[I: Integer]: TItem read GetI;` makes
  `D[0]` a TItem (`D[0].Bogus` is `E2003`, `with D[0] do S := Name`
  compiles) - from TDer down. The redeclaration writes no parameter list and
  no type; its bare `default;` is the array-default specifier, not a value.
  dcc32 / dcc64 37.0, 2026-10-13.
- ⚠️ *One bracket, all the parameters:* a default property of several index
  parameters takes them in ONE bracket list, exactly as many as it declares -
  `S[C, R]` over `property At[C, R: Integer]: TCells ... default` is one call,
  `GetAt(C, R)`, and its type is `TCells`. This is NOT the array rule of 8.1.2
  (`M[i, j]` = `M[i][j]`): `S[1][2]` is `E2035 Not enough actual parameters`,
  `S[1, 2, 3]` `E2034 Too many actual parameters`, and the result is indexed
  with a bracket of its own - `N[1, 2][3]` over a `string` property is a
  `Char` (dcc64 37.0, 2026-09-30). The property named holds the same
  (`O.Cells[1]` E2035, `O.Cells[1, 2, 3]` E2034), and so does one index of
  two wherever the value goes (`I := A[1]` and `Writeln(A[1])` over
  `Cells[R, C]`: E2035). The row stands at the bracket. dcc64 37.0, 2026-12-16.
- ⚠️ *The comma list does not cross from an array into a default property:*
  over `A: array[0..3] of TCells`, `A[0, 1]` is `E2016 Array type required` -
  the array's normalisation (8.1.2) runs out at the element, which is not an
  array; `A[0][1]` is the form, the second bracket the property's. The same
  one level down: `G[0, 1, 2]` over `array[0..3, 0..3] of TCells` is E2016
  (dcc64 37.0, 2026-09-30). A record's default property the same (`AR[0,
  1]` over `array of TR`), a `TArray<TCells>` the same; the list DOES run on
  into what indexes by itself - a string, a `PChar`, an inner array:
  `AStr[0, 1]` over `array of string` is a Char, so is `PA[0, 1]` over
  `array of PAnsiChar`. dcc64 37.0, 2026-11-13.
- ⚠️ *A helper's default array property is the type's, and it wins:* a
  `class helper for TBase` declaring `property V[I: Integer]: TB read GetB;
  default;` makes `B[0]` a TB even though TBase declares its own default
  `Items[I: Integer]: TA` - on a TBase and on a descendant alike (`D[0].Y`
  compiles, `.X` would not) - and a record helper's makes `R[0]` legal on
  a record with none. The accessor must be the helper's own method (`read
  GetV` naming the extended class's method is E2168, 13.1.1; what a
  helper may declare is 11.6).
  It is the helper active at the site (15.3.3).
  dcc64 37.0, 2026-11-13.
- ⚠️ *An `object` may declare one, but not be indexed by it:* an old-style
  `object` with `property Items[I: Integer]: Integer read G; default;`
  compiles and `B.Items[0]` works, but `B[0]` on the object, or on a
  descendant object, is `E2016 Array type required` like any other
  `object` indexed. A class, an interface and a record take theirs
  (`R[0]`). dcc64 37.0, 2026-12-16.
- *A class default property is reached through the class name:* `class
  property Items[I: Integer]: TReg read G; default;` with a static `G` makes
  `TReg[0].Foo` compile. dcc64 37.0, 2026-10-31. An INSTANCE default
  property through the class name (`TA[1]`) is `E2233 Property 'Items'
  inaccessible here` - the property column of 11.3.1's table of instance
  members reached with no instance -, and an instance of a class with no
  default property indexed (`A[3]`) is `E2149 Class does not have a
  default property`. `default FX` naming a field of the type is `E2003
  Undeclared identifier: 'FX'` (a constant member is fine; the scope is
  3.3.2's). dcc64 37.0, 2026-12-16.
- *AST:* `isDefaultArrayProp: true`.

### 13.1.5 Streaming specifiers: `default`, `nodefault`, `stored`

| | |
|---|---|
| **Introduced** | Delphi 1 |
| **Deprecated** | - |
| **Status** | ✅ Current |

For `published` properties, these control component streaming (whether a value is
written to the .dfm).

**Example**

```pascal
property Width: Integer read FWidth write SetWidth default 100;
property Caption: string read FCaption write SetCaption stored FHasCaption;
```

**Semantics & parsing notes**

- ⚠️ `default ConstExpr` here is a **streaming hint** (don't store if equal to this
  value) - it does **not** initialize the field. A common misconception.
  It is limited to ordinal, pointer and small-set properties: `default 'x'`
  on a `string` and `default 1` on a `Double` are `E2146 Default values must
  be of ordinal, pointer or small set type` (dcc64 37.0, 2026-10-30). So are every real
  type (`Single`, `Extended`, `Currency`, `Comp`), every string
  (`WideString`) and a set of more than 32 elements (`set of Byte`; `set
  of 0..31` compiles); a Variant's `default 0` is `E2026 Constant
  expression expected`; `Int64`, an enumeration, Char, Boolean, Pointer,
  and a class or interface with `default nil` compile. dcc64 37.0,
  2026-11-20. A value of another kind is `E2010` naming the property's
  type and the value's: `default 'a'` for an Integer property is `'Integer'
  and 'Char'` (dcc64 37.0, 2026-11-29). A value outside the property's
  ordinal range is checked as an assigned constant (2.6.2): `default 300`
  for a Byte, `default -1` for a Word or a Cardinal, `default 128` for a
  ShortInt and `default 11` for a `1..10` are `E1012 Constant expression
  violates subrange bounds`, `default 3000000000` for an Integer `W1012`
  (dcc64 37.0, 2026-12-18).
- *`stored`* controls whether the value is persisted. Its operand is a
  Boolean constant expression (`stored True`, `stored 1 = 1`), a Boolean
  field, or a parameterless Boolean function - for a property with an
  `index`, a function taking that index (`index 2 read GetIdx stored
  IsStIdx` over `function IsStIdx(Index: Integer): Boolean`). How the
  name is looked up and what the function's signature must be, with the
  errors, is 13.1.1. dcc64 37.0, 2026-11-29.
- *`nodefault`* states that the property has no default value - what a
  property declared without `default` has anyway (in its RTTI the default
  reads `Low(Integer)`). Its use is in a redeclaration, where it removes
  an inherited `default`: over `property X: Integer read FI write FI
  default 5;`, a descendant's `property X nodefault;` has none again, while
  a bare `property X;` keeps 5. dcc64 37.0, 2026-11-29.
- *The order is `stored`, then `default` or `nodefault` - one of the
  two* (the clause order of 13.1.1); which types' properties take the
  three is 13.1.1's table.
- Only meaningful for `published` properties with RTTI.

### 13.1.6 Put-by-reference setters (`{$VARPROPSETTER}`)

| | |
|---|---|
| **Introduced** | Delphi 2009 (COM "put by ref" support) |
| **Deprecated** | - |
| **Status** | ✅ Current, but opt-in |

A property setter may take its value as a `var` parameter instead of a by-value
one, letting the setter observe/mutate the caller's variable as a side effect of
the assignment. This is disabled by default and gated behind the
`{$VARPROPSETTER ON}` compiler directive.

**Example**

```pascal
{$VARPROPSETTER ON}
type
  TMyIntegerClass = class
  private
    FNumber: Integer;
    function GetNumber: Integer;
    procedure SetNumber(var Value: Integer);   // var, not a plain by-value param
  public
    property Number: Integer read GetNumber write SetNumber;
  end;

procedure TMyIntegerClass.SetNumber(var Value: Integer);
begin
  Inc(Value);           // side-effect on the CALLER's variable
  FNumber := Value;
end;
```

**Semantics & parsing notes**

- ⚠️ *Without `{$VARPROPSETTER ON}`, a `var` setter parameter is a hard error* -
  `E2282 Property setters cannot take var parameters` (dcc32 37.0), at the
  `write` accessor's name (dcc64 37.0, 2026-12-16).
  With the directive on, the same declaration compiles. An `out` parameter
  is the same E2282; a `const` one is an ordinary setter (`procedure
  SetC(const V: Integer)` compiles; dcc64 37.0, 2026-11-29).
- ⚠️ *Only a variable is assignable once the setter takes `var`* - a constant (or
  any other non-addressable expression) on the right-hand side of the assignment
  is `E2036 Variable required`, exactly as for any other `var`
  parameter binding. `Mic.Number := 10;` fails; `Mic.Number := N;` (`N` a
  variable) succeeds.
  The same under `{$VARPROPSETTER OFF}`, where the declaration's E2282
  stands besides: `A.P := 1`, `A.P := N + 1`, `A.P := K` of a true
  constant, `A.Q[0] := 1` of an array property whose setter ends in `var V`,
  `with A do P := 2` are each E2036, and so is `A.P := B` of a Byte
  variable for a `var V: Integer`; a `const` setter takes anything that
  converts. dcc64 37.0, 2026-12-11.
- ⚠️ *The assignment may change its own right side:* `Inc(Value)` in the
  setter above changes the caller's `N`, so from `N := 10` the statement
  `Mic.Number := N;` written twice leaves `FNumber = 12`.
- The property itself stays no variable (13.1.1): the directive changes
  the setter's parameter, not what the property may be passed to.
- *AST:* no new grammar - the setter's parameter list already carries `var`/
  `const`/plain per the ordinary `FormalParams` production (ch.06); this is a
  semantic gate on an existing shape, keyed off the `{$VARPROPSETTER}` state.

---

## 13.2 `published` properties & RTTI

### 13.2.1 Published properties

| | |
|---|---|
| **Introduced** | Delphi 1 |
| **Deprecated** | - |
| **Status** | ✅ Current |

Properties in a `published` section generate RTTI and appear in the Object
Inspector / streaming system.

**Semantics & parsing notes**

The section owns three rules of the `published` section: which class has
RTTI and what a `published` section does to one that has none (W1055), the
default visibility that follows from it, and which member types may be
published.

- ⚠️ *A class has RTTI* when its own `{$M}` flag is on (below), when it
  has a `published` section itself, or when an ancestor has RTTI. Of the
  RTL, `TPersistent`'s descendants have it, `Exception`'s and
  `TInterfacedObject`'s do not.
- ⚠️ *A `published` section in a class without RTTI is no error:* the
  compiler turns `{$M+}` on for that class and warns `W1055 PUBLISHED
  caused RTTI ($M+) to be added to type '<Name>'`
  (`TYPEINFO_IMPLICITLY_ADDED`); the class then has RTTI like one declared
  under `{$M+}`, for its descendants too - its published property is
  reached through `TypInfo.GetPropValue`, and `T6 = class(T1)` with a
  `published` section of its own, under a T1 the warning was reported for,
  is silent. dcc64 37.0, 2026-11-27:
  - once per class, at its first `published` section word - an empty
    section too (position and state: 1.3.6). A record and an `object`
    cannot have the section (`E2184 PUBLISHED section valid only in class
    types`); a helper's is silent.
  - *The flag is the `{$M}` (`{$TYPEINFO}`) state at the first token
    after the word `class` - or at the second, when the first is an
    identifier* (a visibility word, `abstract`, `sealed`, a field's
    name: dcc reads one token further to tell them apart). `T = {$M+}
    class {$M-} published ...` and `{$M+} T {$M-} = class` warn, `T =
    class {$M+} procedure {$M-} X; published` does not, `T = class {$M+}
    published {$M-} procedure M;` warns and `T = class private {$M+} FX
    {$M-}: Integer; published` does not; with a heritage the token is the
    `(`: `class {$M+} ( {$M-} TObject)` has the flag, `class( {$M+}
    TObject {$M-} )` has not. Nothing later in the body counts (`{$M+}`
    before the class's `end` gives its descendants nothing). A forward
    declaration `T = class;` fixes the flag at its `;`, and the
    completing declaration does not read it again: forward under
    `{$M+}`, completed under `{$M-}` - silent; the reverse - W1055.
  - *A class of a compiled unit keeps the answer.* The `.dcu` records for
    each class whether it has RTTI - one flag, set alike for a class
    declared under `{$M+}` or `{$TYPEINFO ON}`, for a descendant of one
    and for a class a `published` section gave it to - so a program
    compiled against the `.dcu` gets the rows it gets from the source: of
    thirteen classes of a used unit (plain, flagged, descended from a
    flagged one once and twice, with a `published` section, descended from
    that, `sealed`, `abstract`, forward-declared under either state), a
    `published` section in a descendant warns for the five without RTTI
    and for none of the others, from source and from the `.dcu` alike
    (dcc64 and dcc32 37.0; the flag is the same in a unit compiled by dcc
    35 and 36; 2026-11-30).
  - *The name* is the type's with its outer types, a generic by its ARITY:
    `TOu.TN`, ``TG`1``, ``TG`2.TNG`1``.
- ⚠️ *Default visibility.* The members before a class's first section word
  are `published` when the class has RTTI, and `public` otherwise. It
  shows at compile time: `{$M+} TP = class F: Integer; end` is `E2217
  Published field 'F' not a class or interface type`, and so are `TQ =
  class(TP) G: Integer; end` declared after `{$M-}` and, after `T1 = class
  published procedure M; end`, `T2 = class(T1) F: Integer;`. And at run
  time: a property written there is found by `TypInfo.GetPropInfo` in a
  class with RTTI and not in the same class without. dcc64 37.0,
  2026-11-27.
- ⚠️ *The restriction is narrower than the classic "ordinal, string, set,
  class, method pointer" list.* dcc64 37.0 publishes properties of every
  ordinal and real type (`Int64`, `Char`, `Double`, `Currency`, `Extended`),
  every string type (`ShortString` too), sets of at most 4 bytes, classes,
  class references, interfaces (a `reference to` type too), method
  pointers, `Variant`, RECORDS and DYNAMIC arrays. It refuses, with `E2188
  Published property 'PP' cannot be of type POINTER`, a pointer
  (`Pointer`, `^Integer`), a plain procedural type (`... of type
  PROCEDURE`), a static array and an array property (`... of type
  ARRAY`) and an `object` (`... of type OBJECT`; dcc64 37.0, 2026-12-20);
  a set larger than 4 bytes is `E2187 Size of published set 'P6' is >4
  bytes` - `set of Byte`, `set of 0..32`, `set of 'a'..'z'`, where `set
  of 0..31` and `set of 24..39` publish (dcc64 37.0, 2026-12-20 and
  2026-12-21). An enumeration with assigned ordinals and a set of one
  publish, though `TypeInfo` refuses the enumeration (19.1.2). A
  published FIELD is narrower
  still: only a class or interface type, else `E2217 Published field 'F1'
  not a class or interface type`. Methods (class methods too) may be
  published. dcc64 37.0, 2026-10-30.
  Further: `PChar` and `PWideChar` are pointers (`... of type POINTER`),
  `TDateTime` and a record (`TGUID`) publish. E2217 is one per field
  declaration, at its first name (11.1.2), and holds for a class
  reference, a method pointer, a field after `var` and a `class var` alike.
  dcc64 37.0, 2026-11-21.
- Full RTTI model → [ch.19](19-rtti-attributes.md).

---

## 13.3 Events

### 13.3.1 Method pointers & events

| | |
|---|---|
| **Introduced** | Delphi 1 |
| **Deprecated** | - |
| **Status** | ✅ Current |

Events are **properties of a method-pointer type** (`procedure(...) of object`),
enabling the delegation/event-handler model.

**Example**

```pascal
type
  TNotifyEvent = procedure(Sender: TObject) of object;
  TButton = class
  private
    FOnClick: TNotifyEvent;
  published
    property OnClick: TNotifyEvent read FOnClick write FOnClick;
  end;
```

**Semantics & parsing notes**

- An event is just a property whose type is a **method pointer** (`of object`,
  ch.06 §6.6). Assigning a handler stores a `(code, Self)` pair.
- Calling `FOnClick(Self)` after an `Assigned(FOnClick)` check is the standard
  fire pattern.
- *Reading an event property: its value or a call.* The property
  changes nothing in the rule of a procedural value (6.6.1, "the name of a
  routine or of a procedural value in a value position calls it"). With
  `OnClick: TNotifyEvent`, `OnP: procedure of object` and `OnF: function:
  Integer of object` (dcc64 37.0, 2026-11-29):
  - the VALUE is read by `Assigned(O.OnClick)`, by an assignment to a
    variable or property of the method-pointer type (`N := O.OnClick`, `F
    := O.OnF`) and under `@` (`@O.OnClick = nil` compiles and tests it);
  - anywhere else the name is a CALL: `O.OnClick(Self)` and `O.OnP;` fire
    the event, `I := O.OnF` and `O.OnF = 5` call the handler and use its
    result. So a comparison with `nil` is no test for "unassigned":
    `O.OnClick = nil` and `O.OnClick <> nil` are `E2035 Not enough actual
    parameters` (as the statement `O.OnClick;` is), `O.OnP = nil` is
    `E2008`, `O.OnF = nil` `E2015`;
  - `O.OnClick := nil` clears it; assigning a method of another signature
    is the row 6.6.1's order of checks gives: a method of fewer or more
    parameters (`procedure M0`, `M2(S: TObject; I: Integer)`) or of
    another mode (`MV(var S: TObject)`) is `E2009 Incompatible types:
    'Parameter lists differ'`, one whose parameter is of another type
    (`MS(S: string)`) `E2010 Incompatible types: 'TObject' and 'string'`,
    a function `E2010 ... 'procedure, untyped pointer or untyped
    parameter' and 'Integer'`, a plain routine `E2009 ... 'method pointer
    and regular procedure'` (dcc64 37.0, 2026-12-21).
- Anonymous methods (`reference to`, ch.17) can also back events on newer designs,
  but the classic `of object` event is the RTTI/streaming-compatible form.
- *AST:* a `PropertyDecl` whose `type` is a method-pointer `ProceduralType`.
