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
               { DispSpec } ";"
               [ "default" ";" ] ;                       (* default array property, 13.1.4 *)
               (* with a type: "read" or "write" is required (E2128); without
                  one: a redeclaration of an inherited property, which takes
                  any of the specifiers or none - 13.1.1 *)
PropArray    = "[" FormalParams "]" ;
DispSpec     = "readonly" | "writeonly" | "dispid" ConstExpr ;  (* dispinterface only, 14.1.2 *)
```

The order is enforced, not a reading aid: `property Items[I: Integer]:
Integer write S read G; default;` is `E2029 ';' expected but identifier
'read' found`, and in a dispinterface `dispid 1 readonly` is `E2029 ';'
expected but identifier 'readonly' found` while `readonly dispid 1`
compiles. The array-default `default` comes after the declaration's own `;`:
`read G default;` reads `default` as the value specifier with its expression
missing - `E2029 Expression expected but ';' found`, and `A[0]` then is
`E2149 Class does not have a default property` - while `read G; default;`
compiles. No hint directive can follow a property (13.1.1). dcc64 37.0,
2026-10-31.

The rest of the order (dcc64 37.0, 2026-12-02): an `index` after `read` or
`write` is the same `E2029 ';' expected but identifier 'index' found` (`read
G index 1`); where the accessor then fails its check - `read GI write SI
index 1` with GI and SI indexed - dcc reports `E2008 Incompatible types` at
that token instead, the E2029 not shown. A second `index` before any `read`
or `write` is `E2128 READ or WRITE clause expected, but identifier 'index'
found`. `implements` in the E2128's place (`property A: IA implements IA
read FA;`) is the E2128, and `E2261 Implements clause only allowed for
readable property`, with `read` taken after it; after `read FA implements
IA` a `write` is `E2029 ',' or ';' expected but identifier 'write' found`,
the interface list read on. In a class `readonly` and `writeonly` are `E2029
';' expected but identifier 'readonly' found`, `dispid` `E2183 Dispid clause
only allowed in OLE automation section`.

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
- Read-only (no `write`) and write-only (no `read`) are legal. Using one the
  wrong way is `E2129 Cannot assign to a read-only property` / `E2130 Cannot
  read a write-only property` (dcc64 37.0, 2026-10-30). Whether a property has a
  `read` / `write` is its declaration's, or - for a redeclaration without a
  type (`property P;`, `property P2 write SetI;`) - the nearest one up the
  chain that names it: `property P;` keeps an inherited read-only P
  read-only (`D.P := 1` is E2129), `property P2 write SetI;` makes it
  writable (`D.P2 := 5` compiles while `O.P2 := 5` through the ancestor is
  E2129). E2129 at an assignment to the property, also an interface's
  (`R.X := 1`), an array property's element (`O.A[0] := 1`, and `O[0] := 1`
  through it as the default), one named in a `with` body; E2130 at any read
  - the source of an assignment, an operand (`O.WO = 1`, `O.WO + 1`), a
  value or `const` argument, an element of a write-only array property
  (`X := O.W[0]`), in a `with` body. dcc64 37.0, 2026-11-20. The verdict
  is the declaration's whatever unit declares it: a library class's or
  helper's property is judged as a unit's own - `S.Length := 5` and
  `S.Chars[1] := 'a'` through System.SysUtils' string helper,
  `L.Count := 1` of a `TStringList`, `D.RO := 2` through a redeclaration
  `property RO;` of another unit are each E2129, `I := B.WO` E2130 (dcc64
  37.0, 2026-12-10).
- ⚠️ *A property is no variable,* writable or not, field-backed or not:
  `Inc(Obj.Prop)` and `O.RR.A := 1` (a field of a record property) are
  `E2064 Left side cannot be assigned to`, and passing it to a `procedure
  P(var X: Integer)` is `E2197 Constant object cannot be passed as var
  parameter` - where a field of the same type compiles. A `var` parameter
  of the property's own SETTER is another matter (13.1.6). dcc32 37.0;
  dcc64 37.0, 2026-11-20.
- ⚠️ *A specifier is a member lookup at the property's own position:* the
  type's fields and methods declared ABOVE the property, then the
  INHERITED members visible from there (11.2.1), of another unit's
  ancestor too (`read GetWordBoolProp write SetWordBoolProp`, both an
  ancestor's) - never the unit's names (3.3.2), and unlike a method BODY,
  which sees every member of its class.
  - A name found nowhere above is `E2168 Field or method identifier
    expected`, one per `read`, `write` and `index ... read`, at the name
    (`read FP2 write SetP2` with both below is two): `property P: Integer
    read GetP;` followed by `function GetP: Integer;`, `property Q read
    FQ` above a later `private FQ: Integer`, in a descendant too. dcc64
    37.0, 2026-10-30. A name that is no member - a unit's variable,
    routine or constant (`read G` of a global `G`) - is the same E2168
    (dcc64 37.0, 2026-12-02).
  - A name the class declares only BELOW the property binds an ancestor's
    member of that name when one is visible, and compiles: an ancestor's
    virtual method overridden or reintroduced below (a list box descendant
    that reads `GetDragImages` above its own `override` of TControl's
    protected one), an ancestor's protected field redeclared below, an
    ancestor's `private` member of the SAME unit. With no visible
    inherited member of the name - an ancestor's `private` member of
    another unit, a `strict private` one in any unit - it is E2168. dcc64
    37.0, 2026-11-22.
  - `stored` is the same lookup with another error: a function or a field
    declared below the property, like a name declared nowhere, is `E2003
    Undeclared identifier: 'IsBelow'` - with or without `write` and
    `default`, in a `published` section too. dcc64 37.0, 2026-11-29.
- *A property declared with a type needs `read` or `write`:* `property
  P: Integer;` is `E2128 INDEX, READ or WRITE clause expected, but ';'
  found`, and `index`, `stored`, `default` or `nodefault` alone do not
  make one (`property P: Integer stored False;`: `E2128 READ or WRITE
  clause expected, but identifier 'stored' found`) - in a descendant over
  an inherited property too (`property PI: string;`).
  dcc64 37.0, 2026-11-29. A property's type is a type identifier, so
  `property S: string[3] read FS;` is `E2128 ... but '[' found`; dcc's
  recovery keeps `string` as the type and reads the clauses, so with `FS:
  string[3]` it adds `E2010 Incompatible types: 'string' and
  'ShortString'` - the row `property S: string read FS` gives alone, a
  consequence of the `E2128` (dcc64 37.0, 2026-12-18).
- *A clause with its operand missing* (dcc64 37.0, 2026-12-15): `stored;` and
  `default;` are `E2029 Expression expected but ';' found`,
  `implements;` `E2029 Identifier expected but ';' found`, an index list
  with no parameter (`property Items[]: ...`) `E2029 Identifier expected
  but ']' found`. A second `;` after a property (`read FX;;`) is no empty
  member: `E2029 'END' expected but ';' found`.
- *What `read` and `write` may name, and its type* (dcc64 37.0,
  2026-11-29):
  - a field, a field of a record field or a constant-indexed element of an
    array field - `read FRec.X write FRec.Y`, `read FArr[1] write FArr[2]`
    compile. Its type must be the property's: `property P: Integer read FB`
    over `FB: Byte` is `E2010 Incompatible types: 'Integer' and 'Byte'`
    (`'Integer' and 'string'` over a string field);
  - a getter, a parameterless function whose result is the property's
    type - `GetByte: Byte` for an Integer property is `E2008 Incompatible
    types`;
  - a setter, a procedure of one parameter of the property's type, by
    value or `const`; a `var` or `out` parameter is E2282 (13.1.6).
  Array and indexed properties add their parameters (13.1.2, 13.1.3);
  `stored`, `default` and `nodefault`: 13.1.5; `implements`: 14.4.1.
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
  A hint before any specifier is `E2128 READ or WRITE clause expected,
  but identifier 'deprecated' found` (`property P: Integer deprecated read
  FP;`) (dcc64 37.0, 2026-12-02).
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
  FI;` (an inherited read-only property becomes writable), `property PI
  index 3;`, `property PI nodefault;`, `property PRO stored False;` all
  compile. dcc64 37.0, 2026-11-29.
  Where an ancestor declares the name as something else - a method, a
  field - it is `E2174 'M' not previously declared as a PROPERTY`; in an
  interface, over an ancestor interface's property, `E2206 Property
  overrides not allowed in interface type` (dcc64 37.0, 2026-12-16).
  `read;` / `write;` with no name takes the `;` for one: `E2168
  Field or method identifier expected` at the token after it.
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
  be field-backed - `read`/`write` must be methods. dcc reports a field there
  (`read FArr`, even an array field) the same way as an accessor whose
  parameters do not match (`GetBad(I: string)` for `[I: Integer]`, a setter
  whose value parameter is the wrong type): `E2008 Incompatible types` at the
  property. An array property cannot be `published` (`E2188 Published
  property 'Items' cannot be of type ARRAY`, 13.2.1). dcc64 37.0,
  2026-10-30.
- *The parameters are compared with the accessor's in full* - type,
  MODE and default value. A parameter may be `var` or `const` (`property
  P[var I: Integer]: Integer read GetV` over `GetV(var I: Integer)`
  compiles), but `[const I: Integer]` over `GetA(I: Integer)` and `[I:
  Integer]` over `GetC(const I: Integer)` are `E2008 Incompatible types`;
  `[I: Integer = 0]` is E2008 over `GetA(I: Integer)` and compiles over
  `GetD(I: Integer = 0)`. dcc64 37.0, 2026-11-29. The default value goes
  one way only: an accessor's default the property does not write is no
  mismatch (`ThemeForDPI[Element: TThemedElement; DPI: Integer]` over
  `GetThemeForDPI(Element: TThemedElement; DPI: Integer = 0)`, Vcl.Themes,
  compiles), and the two defaults need not be the same value (`[I: Integer
  = 1]` over `GetD(I: Integer = 0)` compiles). dcc64 37.0, 2026-12-17.
- *Of the streaming specifiers* (13.1.5) an array property takes `stored`
  and `nodefault` (`read GetA stored False;` compiles); a value `default`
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
- *The accessor's whole signature is checked, `E2008` for any mismatch:* a
  getter without the index parameter (`index 1 read GetBad`, `GetBad:
  Integer`), a getter whose result is not the property's IDENTICAL type
  (`GetS(Index): string` for an Integer property; `GetE(Index): Byte` too -
  Byte is no Integer here; `GetP: PChar` for a string property), a
  FUNCTION named by `write` (`write GetC`). An inherited getter of another
  unit, and an array property with an `index` (`Arr[const S: string]:
  Integer index 4 read GetA`, `GetA(const S: string; Index: Integer)`),
  compile. An overloaded accessor: `E2271 Property getters and setters
  cannot be overloaded` beside an `index` (`GetC(Index: Integer)` +
  `GetC(const S: string)`), while an array property's overloaded getter
  compiles - dcc picks by signature there. dcc64 37.0, 2026-11-13. An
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

- *An `object` has no default array property in use:* `O[1]` over an
  `object` that declares `property Items[I: Integer] ... default;` is
  `E2016 Array type required` like any other `object` indexed (`O.Items[1]`
  compiles); a class, an interface and a record take theirs. dcc64 37.0,
  2026-12-16.

- ⚠️ *Trailing `default`* (after the specifiers) marks the **default array
  property** - distinct from the `default ConstExpr` *value* specifier (13.1.5).
  They are told apart by position/operand: bare `default;` = default array property;
  `default 0;` = default value. A bare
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
  under ANOTHER name is `E2131 Class already has a default property`.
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
  GetV` naming the extended class's method is `E2168 Field or method
  identifier expected`; what a helper may declare is the table of 15.3.1).
  It is the helper active at the site (15.3.3).
  dcc64 37.0, 2026-11-13.
- ⚠️ *An `object` may declare one, but not be indexed by it:* an old-style
  `object` with `property Items[I: Integer]: Integer read G; default;`
  compiles and `B.Items[0]` works, but `B[0]` on the object, or on a
  descendant object, is `E2016 Array type required`. A record's default
  array property does serve `R[0]`.
- *A class default property is reached through the class name:* `class
  property Items[I: Integer]: TReg read G; default;` with a static `G` makes
  `TReg[0].Foo` compile. dcc64 37.0, 2026-10-31. An INSTANCE default
  property through the class name (`TA[1]`) is `E2233 Property 'Items'
  inaccessible here`, and an instance of a class with no default property
  indexed (`A[3]`) is `E2149 Class does not have a default property`.
  A second `default;` array property under another name is E2131 at its
  `default` word, in a record too. `default FX` naming a field of the
  type is `E2003 Undeclared identifier: 'FX'` (a constant member is
  fine). dcc64 37.0, 2026-12-16.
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
  IsStIdx` over `function IsStIdx(Index: Integer): Boolean`). A function
  with a parameter of its own, or one lacking the index parameter, is
  `E2008 Incompatible types`; a field or a function that is not Boolean is
  `E2010 Incompatible types: 'Boolean' and 'Integer'`; a name not declared
  above the property is E2003 (13.1.1). dcc64 37.0, 2026-11-29.
- *`nodefault`* states that the property has no default value - what a
  property declared without `default` has anyway (in its RTTI the default
  reads `Low(Integer)`). Its use is in a redeclaration, where it removes
  an inherited `default`: over `property X: Integer read FI write FI
  default 5;`, a descendant's `property X nodefault;` has none again, while
  a bare `property X;` keeps 5. dcc64 37.0, 2026-11-29.
- *The order is `stored`, then `default` or `nodefault` - one of the
  two:* `default 5 stored False`, `nodefault stored False` are `E2029 ';'
  expected but identifier 'stored' found`, `default 5 nodefault` and
  `nodefault default 5` the same at the second word. dcc64 37.0,
  2026-11-29.
- Only meaningful for `published` properties with RTTI.
- That a property takes no hint directive is 13.1.1's.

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
  every string type (`ShortString` too), sets, classes, class references,
  interfaces (a `reference to` type too), method pointers, `Variant`,
  RECORDS and DYNAMIC arrays. It refuses, with `E2188 Published property
  'PP' cannot be of type POINTER`, a pointer (`Pointer`, `^Integer`), a
  plain procedural type (`... of type PROCEDURE`), a static array and an
  array property (`... of type ARRAY`). A published FIELD is narrower
  still: only a class or interface type, else `E2217 Published field 'F1'
  not a class or interface type`. Methods (class methods too) may be
  published. dcc64 37.0, 2026-10-30.
  Further: `PChar` and `PWideChar` are pointers (`... of type POINTER`),
  `TDateTime` and a record (`TGUID`) publish. E2217 is one per declaration,
  at its first name (`G, G2: Integer` reports G), and holds for a class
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
  - `O.OnClick := nil` clears it; assigning a method of another parameter
    list is `E2009 Incompatible types: 'Parameter lists differ'`.
- Anonymous methods (`reference to`, ch.17) can also back events on newer designs,
  but the classic `of object` event is the RTTI/streaming-compatible form.
- *AST:* a `PropertyDecl` whose `type` is a method-pointer `ProceduralType`.
