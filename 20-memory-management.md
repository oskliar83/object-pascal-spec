# 20 - Memory Management

The language's memory model: storage regions, manual object lifetime, the set of
**managed types** with automatic lifetime, reference counting, weak/unsafe
references, and the historical mobile ARC era.

Mostly *semantics* (codegen), little new syntax.

---

## 20.1 Memory regions

### 20.1.1 Global, stack, and heap

| | |
|---|---|
| **Introduced** | Pascal (pre-1995) |
| **Deprecated** | - |
| **Status** | ✅ Current |

Globals (unit `var`) and typed constants live for program duration; a
`threadvar` (3.1.5) has one instance per thread; locals and value parameters
live on the **stack** - except the ones an anonymous method captures, which
live in a heap frame (17.3.1); objects, string and dynamic-array contents,
and `New`-allocated data live on the **heap**.

**Semantics & parsing notes**

- Determines lifetime/finalization codegen, not syntax. A declaration's
  storage follows from its scope (ch.03 3.3.1); when each kind of storage
  is initialized and finalized is 20.3.2.

---

## 20.2 Manual object lifetime

### 20.2.1 `Create` / `Free` ownership

| | |
|---|---|
| **Introduced** | Delphi 1; unified manual model **10.4 Sydney** (ARC removed) |
| **Deprecated** | - |
| **Status** | ✅ Current |

Class instances are **manually managed**: whoever creates an object is
responsible for freeing it (directly via `Free` or through an owner like
`TComponent`).

**Example**

```pascal
L := TStringList.Create;
try
  L.Add('x');
finally
  L.Free;
end;
```

**Semantics & parsing notes**

- ⚠️ *Current model (all platforms, 10.4+):* manual. The `try…finally`/`Free` idiom
  (ch.18) is the canonical pattern. Ownership (e.g. `TComponent.Owner`,
  `OwnsObjects`) is an RTL convention, not a language rule.
- The language does not enforce that a created object is freed.
- ⚠️ *`Free` cannot clear the caller's variable.* `Obj.Free` passes the
  object, not the variable: right after it `Obj` still holds the, now
  dangling, reference. A routine that is to clear the variable takes it by
  reference. The library's `FreeAndNil` does - since 10.4 as `procedure
  FreeAndNil(const [ref] Obj: TObject);`, before that with an untyped `var`
  parameter (`procedure FreeAndNil(var Obj)`) - and it sets the variable to
  nil FIRST and frees afterwards: a destructor reached through
  `FreeAndNil(G)` already sees `G = nil`, one reached through `G.Free` sees
  `G` still set (dcc64 37.0, 2026-10-30).
- A `const [ref]` parameter of a class type takes an argument of any
  descendant type, where a `var` parameter needs the identical type
  (`E2033`) - which is what lets `FreeAndNil` take any object variable.
  The rule is argument compatibility's: 6.2.3.
- *What the compiler itself relies on* is `TObject`: a constructor call
  allocates through the virtual `class function NewInstance: TObject` and
  a destructor call releases through the virtual `procedure FreeInstance`,
  each once per instance (a class overriding both sees every allocation
  and release of its instances - dcc32 37.0), so that construction through
  a class reference allocates the run-time class's size (15.2.1). The rest
  is the library's: `FreeAndNil`, the owner conventions, and
  `TObject.DisposeOf` - declared `deprecated 'Use Free instead'` (a call is
  the WARNING `W1000 Symbol 'DisposeOf' is deprecated: 'Use Free
  instead'`), its body `Free`, different from it only on the ARC compilers
  of 20.5.1 (dcc64 37.0, 2026-10-30).

---

## 20.3 Managed types (automatic lifetime)

### 20.3.1 The managed-type set

| | |
|---|---|
| **Introduced** | long strings, `Variant` Delphi 2 (1996); interfaces, `WideString` Delphi 3 (1997); dynamic arrays Delphi 4 (1998); `reference to` types Delphi 2009; **custom managed records 10.4 Sydney (2020)** |
| **Deprecated** | - |
| **Status** | ✅ Current |

A **managed type** is one whose values the compiler initializes, copies
and finalizes by itself. The set is defined here, once, and is one
predicate for every rule that asks: the compile-time intrinsic
`IsManagedType(T)` reports it (ch.04 §4.11), the `unmanaged` constraint
and the positions that take unmanaged types alone refuse it, and
`Initialize` / `Finalize` are silent on it (20.3.4).

**Semantics & parsing notes**

- ⚠️ *The definition* (dcc64 37.0, 2026-11-29). A type is managed when it
  is
  1. a long string - `string`, `AnsiString` and its code-paged kinds
     (`UTF8String`), `WideString`;
  2. `Variant` or `OleVariant`;
  3. a dynamic array;
  4. an interface;
  5. a `reference to` type (17.1.1);
  6. a record that declares any one of the `Initialize`, `Finalize` and
     `Assign` operators (ch.09 §9.4) - each alone is enough, no managed
     field needed;
  7. a record or a legacy `object` with an instance field of a managed
     type;
  8. a static array of a managed element.

  Every other type is not managed: the ordinal and real types, a set,
  `ShortString` and a sized `string[20]`, a pointer (`Pointer`, `PChar`),
  an object reference (`TObject`), a class reference (`TClass`), a plain
  procedural type and a method pointer, and a record, `object` or static
  array built of these alone (a record holding only a `ShortString`).
- *How the definition is applied:*
  - Lines 7 and 8 make managedness transitive, through any depth and
    through a field of an inline anonymous type (`Inner: record S: string
    end`, `A: array of Integer`, `A: array[0..1] of string`).
  - A type is judged by what it denotes: an alias of an instantiation
    (`TArray<Integer>`, `TStringDynArray`, `TGenDyn<Integer>` of
    `TGenDyn<T> = array of T`), a record field typed through one, and a
    distinct alias `type string` are managed; a distinct alias `type
    ShortString` is not.
  - Line 7 counts instance fields only: a record whose only managed member
    is a `class var` is not managed (the variable lives in global
    storage).
  - A field's attribute changes line 7 (20.6.1): an `[unsafe]` field does
    not count - a record whose only managed field is `[unsafe] I:
    IInterface`, or an `[unsafe]` `string`, is NOT managed; a `[weak] I:
    IInterface` field counts, and `HasWeakRef` is True for its record; a
    `[weak] O: TObject` field makes the record neither.
- *What follows from it:* a managed variable is initialized to nil and
  finalized by the compiler, at the points of 20.3.2; a call counts it by
  its parameter's mode (20.3.3).
- ⚠️ *The positions that take unmanaged types alone* refuse exactly this
  set, and a type with a custom managed record (line 6) anywhere inside
  it by a code of its own (dcc64 37.0, 2026-11-27, 2026-12-20 and
  2026-12-21):

  | Position | A managed type | A custom managed record inside | A type parameter |
  |---|---|---|---|
  | a field of a record's variant part (9.1.3) | `E2154 Type 'TH' needs finalization - not allowed in variant record` | `E2651 Type 'TM' is managed record - not allowed in variant record` | `E2569 Type parameter 'T' may need finalization - not allowed in variant record.  Consider using RECORD constraint` - unless it is constrained `record` or `unmanaged` (a `class` constraint does not help) |
  | a file's element (10.2.1) | `E2155 Type 'TH' needs finalization - not allowed in file type` | `E2652 Type 'THM' is managed record - not allowed in file type` | `E2002 File type not allowed here` under any constraint (`file of T`; a `file of Integer` in a generic compiles) |
  | a type argument for `T: unmanaged` (Delphi 13, 16.4.1) | `E2668 Type parameter 'T' must be a unmanaged type` | the same E2668 | by its own constraint list (16.4.1) |

  A class reference, a class, a pointer, a plain procedural type, a
  method pointer and ShortString pass all three, and so does a record
  that only an `[unsafe]` field or a `[weak]` object field would make
  managed; a record with a `[weak]` interface field is refused by all
  three. Which type of a nested one the message names is the position's
  own section's.
- The intrinsics that act on managed storage by hand (dcc64 37.0,
  2026-11-29): `Finalize(V)` releases the managed parts of `V` and leaves
  them nil (an interface variable is released at once and reads `nil`
  after it); `Initialize(V)` sets them to nil without releasing anything -
  for storage the compiler did not initialize (`GetMem`, 20.7.1);
  `V := Default(T)` is an ordinary assignment of T's zero value, so it
  releases what `V` held.

### 20.3.2 Initialization and finalization points

| | |
|---|---|
| **Introduced** | Delphi 2 (1996); inline variables 10.3 Rio (2018) |
| **Deprecated** | - |
| **Status** | ✅ Current |

Where the compiler initializes a managed value to nil and where it releases
it, by the storage the value lives in.

**Example**

```pascal
procedure Run;
var X: IInterface;                 // nil on entry
begin
  X := TThing.Create;
  begin
    var Y: IInterface := TThing.Create;
    MakeThing;                     // result unused: a temporary of this block
  end;                             // Y and the temporary are released here
end;                               // X is released here, also on an exception
```

**Semantics & parsing notes**

- *The points, by storage* (dcc64 / dcc32 37.0, 2026-11-29):

  | Storage | Initialized (nil) | Finalized |
  |---|---|---|
  | a routine's `var`-section local | on entry | at the routine's exit |
  | an inline variable (3.1.3) | at its declaration | at the `end` of the block that declares it |
  | an expression temporary (an unused or intermediate managed result) | - | at the `end` of the `begin .. end` block whose statement list holds the statement; in the routine's outermost block, at the routine's exit |
  | a value parameter | by the call (one more reference) | at the routine's exit |
  | a local an anonymous method captures (17.3.1) | on entry | with the capture frame, when the last closure of the activation is released |
  | an instance field | by the constructor's allocation | after the destructor's body, last-declared field first |
  | a unit's variable, a typed constant | at program start | after the unit's `finalization` section; units in the reverse of their initialization order, the program's own variables first |
  | a `threadvar` | per thread, at its start | NOT finalized |
  | `New(P)` storage | by `New` | by `Dispose` (20.7.1) |

- *A temporary lives to the end of its block, not of its statement:*
  after `MakeThing;` (a function returning an interface, result unused)
  the object is alive for the rest of the block. In a loop body written as
  a block it is released on every pass; in the routine's outermost block it
  lives until the routine returns - together with the `var`-section
  locals, after the last statement.
- *The exit is protected:* a routine with managed locals releases them
  when an exception leaves it too - the object a local interface holds is
  destroyed before the caller's handler runs. The compiler wraps the body
  in an implicit `try .. finally` for it.
- *A managed `threadvar` is never released by the compiler:* an
  interface stored in one, by the main thread or by another, is still
  referenced when the thread and the program end. Assign `nil` (or `''`)
  before the thread ends.
- *Order inside one storage:* instance fields are released last-declared
  first (`FA, FB: IInterface` gives `FB` then `FA`), after the destructor's
  body has run. A unit's `finalization` section runs with the unit's
  variables still set.

### 20.3.3 Managed values across calls

| | |
|---|---|
| **Introduced** | Delphi 2 (1996) |
| **Deprecated** | - |
| **Status** | ✅ Current |

What a call does to the reference count of a managed argument and where a
managed result is stored, by parameter mode.

**Example**

```pascal
procedure Keep(I: IInterface);          // counted: the callee holds a reference
procedure Look(const I: IInterface);    // not counted
procedure Fill(out I: IInterface);      // the argument is released before the call
function  Make: string;                 // Result is the caller's variable
```

**Semantics & parsing notes**

- *By mode* (dcc64 / dcc32 37.0, 2026-11-29):
  - *value:* the callee takes a reference of its own for the call (an
    interface's count is one higher inside, a string's too) and releases it
    at its exit. It may assign the parameter.
  - *`const`:* no reference is taken - the count inside the callee is the
    caller's. The callee does not keep the value alive: it is valid only
    while the caller's reference is.
  - *`var`:* the caller's variable itself; no count changes.
  - *`out`:* the caller's variable is FINALIZED at the call site, before
    the callee runs: an interface it held is released (its object may be
    destroyed before the first statement of the callee), a string reads
    `''` inside.
  - *`[unsafe]` on a value parameter:* no reference is taken (20.6.1).
- *A managed result is a variable of the caller, passed by reference.*
  `Result` is not initialized on entry: with `function Acc: string; begin
  Result := Result + 'x'; end;`, `for I := 1 to 3 do S := Acc;` leaves `S`
  = `'xxx'` - each call found the previous value in `Result`. Assign
  `Result` before reading it.
- An unused managed result is a temporary of the calling block (20.3.2).

### 20.3.4 `Initialize` / `Finalize` of a value that needs none

| | |
|---|---|
| **Introduced** | Pascal (pre-1995) |
| **Deprecated** | - |
| **Status** | ✅ Current |

`Initialize(V [, Count])` and `Finalize(V [, Count])` set up and tear down
the managed parts of a variable the compiler does not manage itself (memory
from `GetMem`). Applied to a value with nothing managed in it they generate
no code, and the compiler says so - two hints, `{$HINTS}` alone (dcc64 and
dcc32 37.0, 2026-11-29):

- **`H2243 Expression needs no Initialize/Finalize`** - the argument's type is
  not managed (20.3.1) and is no pointer: every type of 20.3.1's "not
  managed" list but the pointers - a file, and a record whose only
  managed member is a `class var`, an `[unsafe]` field or a `[weak]` field
  of an OBJECT reference (dcc64 37.0, 2026-12-20) included -, and besides
  an untyped `var` parameter, an untyped pointer's `P^`, an
  open array parameter of such elements and `array of const`. An element
  is judged like a variable of its type, an array type written in place
  included: `AA[0]` and `AA[0][1]` of an `array[0..3] of array[0..1] of
  Integer`, `AB[0]` (one index of two dimensions) and `AB[0, 1]`, a
  character `S[1]` of a string; an element that is a pointer is H2244
  (`AP[0]`), and so is `GP.F` of a `TG<Pointer>` (dcc64 and dcc32 37.0,
  2026-11-30).
- **`H2244 Pointer expression needs no Initialize/Finalize - need ^
  operator?`** - the argument IS a pointer: `Pointer`, `PChar`, `^string`,
  `^TRec`, `^TProcedure`. `Finalize(P^)` is then judged by the pointee.
- **Silent** - a managed type (20.3.1; a record with a `[weak]` INTERFACE
  field is one) - and everything of a TYPE PARAMETER inside a generic:
  `F: T`, `L: T`
  under any constraint, `P: ^T` (not even H2244), `array[..] of T`. A
  value of a plain type in a generic routine is still told (`I: Integer`),
  and so is a field of a closed instance from outside (`TG<Integer>`'s `F:
  T` is H2243, `TG<string>`'s silent).

The designator may be anything - a local, a global, a parameter of any mode,
a field (`R.A`, a method's own, through `with`), an element, `P^`, a cast
(`TRec(P^)`), `Result`; the count argument changes nothing; `System.Finalize`
is the same intrinsic. The row stands at the token after the call's `)` and
the setting is read there: `Finalize(I) {OFF} ; {ON}` is silent, off anywhere
inside the parentheses is not. A for loop's counter as the argument is W1015
as well (5.5.1). Both are said as the call is read - in dead code and after
an earlier error too.

---

## 20.4 Reference counting

### 20.4.1 Interface & string/array reference counting

| | |
|---|---|
| **Introduced** | long strings Delphi 2 (1996); interfaces Delphi 3 (1997); dynamic arrays Delphi 4 (1998) |
| **Deprecated** | - |
| **Status** | ✅ Current |

Long strings and dynamic arrays are reference-counted blocks; **interface**
references call `_AddRef`/`_Release`, destroying the object at count zero (when
implemented via `TInterfacedObject`).

**Semantics & parsing notes**

- *Strings are copy-on-write, dynamic arrays are not* (dcc64 37.0,
  2026-11-29):
  - A long string (`string`, `AnsiString` and its kinds) is
    reference-counted and copy-on-write: `S2 := S1` shares the buffer, and
    a write through an index (`S2[1] := 'b'`) first makes `S2`'s buffer
    unique - `S1` is unchanged.
  - A dynamic array is reference-counted only: `B := A` shares the block
    and an element write is seen through every reference - after `B[0] :=
    99`, `A[0]` reads 99. Only `SetLength` (and `Copy`) give a unique
    block.
  - A `WideString` is not reference-counted: each assignment copies (after
    `W2 := W1` the two do not share a buffer; 7.1.4).
- *When a reference is taken and released* - the `_AddRef` / `_Release`
  calls of an interface, the counts of a string and a dynamic array - is
  stated once, by storage and by parameter mode: 20.3.2 (an interface
  local is released at its scope's exit) and 20.3.3.
- ⚠️ *Object-vs-interface aliasing hazard* (ch.14 §14.3.1): holding both an object
  reference and interface references to the same instance can free it prematurely.

---

## 20.5 Historical: mobile ARC

### 20.5.1 Automatic Reference Counting (XE4 - 10.3)

| | |
|---|---|
| **Introduced** | Delphi XE4 (iOS) |
| **Deprecated** | 10.3 Rio (deprecated) / **removed 10.4 Sydney** |
| **Status** | ❌ Removed (🧪 historical) |

On the mobile/NextGen compilers, **objects** were reference-counted (ARC) like
interfaces: an object was destroyed when its last reference went, `Free` only
set the variable to nil, a `[weak]` reference was zeroed when its object was
destroyed, and `[weak]`/`[unsafe]` broke cycles.

**Semantics & parsing notes**

- ⚠️ *Removed in 10.4* - all platforms returned to the manual model. Object
  ARC is **historical**. Code written
  for ARC (relying on auto-free) may leak under the unified model.
- `[weak]`/`[unsafe]` (20.6) survived; with object references no longer
  counted, only their effect on interface references remains (20.6.1).

---

## 20.6 Weak & unsafe references

### 20.6.1 `[weak]` and `[unsafe]` attributes

| | |
|---|---|
| **Introduced** | Delphi XE4 (mobile ARC); **all compilers 10.1 Berlin**; retained after ARC removal (10.4) |
| **Deprecated** | - |
| **Status** | ✅ Current |

Attributes that opt a reference out of strong reference counting, to break
cycles or avoid keeping a target alive. `[weak]`: a field, variable or
parameter of an interface type (effective) or a class type (accepted,
inert). `[unsafe]`: a field, variable or parameter of a managed type - the
compiler emits no lifetime code for it - and a function's result, written
`[Result: unsafe]`.

**Example**

```pascal
type
  TNode = class(TInterfacedObject, INode)
    [weak]   FParent: INode;    // zeroed when parent dies; thread-safe
    [unsafe] FOwner:  IOwner;   // raw, non-counted (dangling risk)
  end;
```

**Semantics & parsing notes**

- These are **attributes** (ch.19 syntax), parsed as `[weak]`/`[unsafe]` before the
  field, and recognized by the class the name resolves to (19.3.3). The
  compiler changes ref-count codegen: `[weak]` registers for zeroing,
  `[unsafe]` does nothing on assign/release.
- ⚠️ *Placement check:* where `[weak]` lands on a field or a variable, the
  declared type must be a class or an interface, else `E2584 Weak
  attribute only allowed on fields and variables of type class or
  interface: FI` at the name (dcc64 37.0, 2026-10-30, 2026-12-02 and
  2026-12-20). `[unsafe]` has no such check (`[unsafe] FS: string;`
  compiles).
  - *Checked:* a field of a class or a record, one of a variant part and
    one a passed-on group lands on (`const [weak] K = 1; var F1:
    Integer;` reports F1, 19.3.6) included, a `class var`, a `var`-section
    variable and a routine's local (`var [weak] O: TObject;` compiles).
  - *Not checked* - the attribute compiles on any type: an inline
    variable (`var [weak] O: Integer := 0`), a parameter of any mode
    (`const [weak] I: Integer`), a `threadvar` and a `class threadvar`, a
    routine or a method (`[weak] procedure M;`), a type (`[weak] T2 =
    Integer;`) and a result (`[Result: weak] function F1: Integer`).
  - *What passes* is judged by the declared type's kind: a class - an
    instance of a generic one too -, an interface, a dispinterface and a
    `reference to` type (an interface). Every other kind is E2584: an
    integer, a real, a Boolean, an enumeration, a set, a string, a
    `Variant`, a pointer, a record, an `object`, a dynamic array
    (`TArray<TObject>` too), a class reference (`TClass`, a `type of`
    type), a procedural type and a method pointer. A type written in
    place is judged the same way (`[weak] D: (a1, a2);`, `[weak] E: set
    of Byte;`, `[weak] G: ^Integer;`); for a procedural type written in
    place (`[weak] A: procedure;`) the row stands at the token after the
    first `;` that follows the type - the next declaration's line, or the
    calling convention's (`[weak] A: procedure; stdcall;`) - dcc64 37.0,
    2026-12-17.
  - *A type parameter is judged by its constraint* - a type's, a
    method's (`procedure TC.M<T>; var [weak] L: T;`) and a generic type's
    as its method body sees it (`procedure TG<T>.M; var [weak] L: T;`)
    alike: it passes when a constraint makes it a class or an interface -
    `class` (with `constructor` too), a class type, an interface - and is
    E2584 when it has none of them: no constraint, `record`, `unmanaged`,
    or `constructor` alone. A constraint dcc refuses (`T: TObject`, E2510)
    counts as none (dcc64 37.0, 2026-12-02).
  - *One row per field declaration, at its first name* (11.1.2): of
    `[weak] FA, FB: Integer;` only FA is reported, though the attribute
    applies to all (`[weak] FA, FB: IInterface` zeroes both); two
    declarations on one line are each checked.
- *What `[unsafe]` does, by position* (dcc64 37.0, 2026-11-29):
  - *A field:* no lifetime code - the field does not make its record
    managed (20.3.1).
  - *A local variable:* `var [unsafe] U: IInterface; U := GI;` takes no
    reference (the count stays), and neither does a `[weak]` local; a plain
    local takes one.
  - *A value parameter:* `procedure P([unsafe] I: IInterface)` takes no
    reference for the call (20.3.3).
  - *A function's result:* `[Result: unsafe] function F: IInterface` (the
    target form of 19.3.6) returns an uncounted reference - calling it
    leaves no temporary holding the object, where a plain function's unused
    result holds one to the end of the block (20.3.2). Written without the
    target, `[unsafe] function F: IInterface` compiles and changes nothing:
    the result is counted as a plain function's.
- ⚠️ *On an object reference `[weak]` is accepted and does nothing* (dcc32 and dcc64
  37.0, 2026-10-30): after
  `O.Free` a `[weak] FW: TObject` field still holds the dangling pointer,
  exactly like a plain or `[unsafe]` field, and `HasWeakRef` of a record
  whose field is `[weak] O: TObject` is False. A `[weak] FI: IInterface`
  field IS zeroed when the last strong reference goes. The zeroing rule
  above is therefore an interface-reference rule on the current (non-ARC)
  compilers.
- *Why, and since when:* zeroing an OBJECT reference was an ARC feature
  and ended with it in 10.4 Sydney (§20.5.1). Of the conditional symbols
  that tell the cases apart, every 37.0 compiler, the mobile targets
  included, defines `WEAKINTFREF` (weak interface references) and neither
  `WEAKINSTREF` (weak object references) nor `AUTOREFCOUNT`; code that
  still guards on `AUTOREFCOUNT`, `NEXTGEN` or `WEAKINSTREF` takes its
  `{$ELSE}` branch on every current target. dcc 37.0 / 23.0 / 22.0,
  2026-10-30.
- *AST:* attribute on the `FieldDecl`; analyzer flags strong reference cycles that
  these resolve.

---

## 20.7 Raw heap intrinsics

### 20.7.1 `New`/`Dispose`/`GetMem`/`FreeMem`

| | |
|---|---|
| **Introduced** | Pascal (pre-1995) |
| **Deprecated** | - |
| **Status** | ✅ Current |

Low-level allocation for pointers. The rules of the arguments are owned
elsewhere: the first argument by [ch.10
§10.1.3](10-pointers-files.md#1013-manual-allocation-intrinsics), the
second argument of `New` / `Dispose` by [ch.11
§11.5](11-classes.md#115-legacy-object-types).

**Semantics & parsing notes**

- ⚠️ `New`/`Dispose` are managed-aware (init/finalize the pointed-to type's managed
  fields); `GetMem`/`FreeMem` are **raw** (no init/finalize) - mixing them with
  managed types leaks/corrupts.
- *The first argument* (10.1.3): a variable of a pointer type, which
  `New` and `GetMem` write and `ReallocMem` takes by reference - anything
  else of the type, `nil` included, is E2064 for the first two and E2197
  for `ReallocMem` (the operand classes of 4.14); a pointer VALUE for
  `Dispose` and `FreeMem` (`Dispose(nil)` and `FreeMem(nil)` compile); a
  pointer TYPE in `New`'s function form, `P := New(PObj, Init)`. An
  argument of no pointer type is E2008, `New` of a dynamic array E2255.
- *The size* of `GetMem`, `FreeMem` and `ReallocMem` is an integer: one
  that is none (`'a'`, `1.5`) is `E2008 Incompatible types`; `GetMem(P)`
  and `ReallocMem(P)` without one are `E2035 Not enough actual
  parameters`, a third argument `E2029 ')' expected but ',' found`. dcc64
  37.0, 2026-12-02 (one program per case).
- ⚠️ *A second argument of `New` / `Dispose` names a member of the
  pointee, not a variable in scope* (`New(P, Init(1))`, `Dispose(P,
  Done)`): the lookup and the table of its errors by the pointee's kind -
  an `object`, a record, anything else - are 11.5's. Decided before the
  pointee is asked (dcc64 37.0, 2026-12-10, one program per case):
  - a first argument of no pointer type - an ordinal, an instance, a
    class reference, a literal - is the E2008 above whatever the second
    argument names (`New(I, Nope)` is the E2008 alone);
  - `nil` and the untyped `Pointer` have no pointee: `E2467 Record or
    object type required` for `New` - where the one-argument `New(nil)`
    is E2064 - and `E2019 Object type required` for `Dispose`; the
    function form takes the same verdict by its type (`New(Pointer,
    Init)`, like `New(PInteger, Init)`, is E2467);
  - a pointer to an object pointer is no object pointer: `Dispose(PP,
    Done)` over `PP: ^PO1` is E2019.

  Each is the statement's one row.
