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
- ⚠️ *`FreeAndNil` nils the CALLER's variable; `Free` cannot.* `Obj.Free`
  dispatches to `Destroy`, which knows only `Self` - it has no way to reach back
  into the caller's variable and clear it, so `Obj` is still a (now-dangling)
  non-nil reference right after `Obj.Free;`. `FreeAndNil` closes that gap by
  taking the VARIABLE, not the object: since 10.4 its `System.SysUtils` signature
  is `procedure FreeAndNil(const [ref] Obj: TObject);` - a `const [ref]`
  parameter (ch.06 §6.2.3) - so the routine receives the caller's variable's
  ADDRESS and can zero it through that reference. ⚠️ It zeroes the variable
  FIRST and frees afterwards (`Temp := Obj; TObject(Pointer(@Obj)^) := nil;
  Temp.Free;` in System.SysUtils): a destructor reached through
  `FreeAndNil(G)` already sees `G = nil`, one reached through `G.Free` sees
  `G` still set (dcc64 37.0, 2026-10-30). Pre-10.4 it took
  an untyped `var` parameter (`procedure FreeAndNil(var Obj)`) instead; the `const [ref] TObject` form is what lets
  it accept any `TObject`-descended reference while still writing back to the
  exact variable passed (dcc-verified, dcc32 37.0: `Obj.Free;` leaves `Obj`
  non-nil; `FreeAndNil(Obj);` on a freshly-recreated object of the same variable
  leaves it `nil`). Relies on the same subclass-permissive `const [ref]`
  compatibility rule as the next bullet.
- `TObject.DisposeOf` - `Free`'s ARC-era sibling - is still declared, `inline`,
  and `deprecated 'Use Free instead'` (dcc-verified, dcc32 37.0; dcc64 37.0
  2026-10-30: a call is the WARNING `W1000 Symbol 'DisposeOf' is
  deprecated: 'Use Free instead'`, not a hint). Under the current (10.4+)
  manual model its body is simply `Free;` - it
  only differed from `Free` on the historical mobile-ARC compilers (§20.5),
  where it forced immediate disposal instead of waiting for the reference count
  to reach zero. Kept for source compatibility; on current compilers it has no
  behavior of its own.
- ⚠️ *`const [ref]` on an object parameter is SUBCLASS-permissive; `var` is
  not.* `const [ref]` only requires the ARGUMENT's static type to be
  assignment-compatible with the parameter's declared type - a `TDerived`
  argument satisfies `const [ref] A: TBase`, the same covariance as an ordinary
  object-reference assignment (12.1.1). A `var` parameter requires the
  argument's type to match EXACTLY (dcc-verified, dcc32 37.0: with
  `TDerived = class(TBase)` and a `TDerived`-typed variable `D`,
  `P(D)` against `procedure P(const [ref] A: TBase)` compiles clean, while
  `Q(D)` against `procedure Q(var A: TBase)` fails with `E2033 Types of actual
  and formal var parameters must be identical: TBase and TDerived`). This
  complements - doesn't duplicate - [`06-routines.md`
  §6.2.3](06-routines.md#623-const-parameters-and-const-ref)'s `const [Ref]`
  coverage: that section is about HOW the argument is passed (by address, for
  efficiency); this is about WHICH argument types are accepted. `const
  [ref]`'s read-only contract is what makes the exact-type restriction
  unnecessary - the callee cannot assign the parameter (`A := nil` in the
  body is `E2064 Left side cannot be assigned to`), so accepting a
  wider/more-derived reference is safe - while `var`'s read/write contract
  cannot be relaxed the same way. The contract is only the compiler's: a
  cast through the address (`TBase(Pointer(@A)^) := nil`) compiles, and is
  exactly how `FreeAndNil` writes back (dcc64 37.0, 2026-10-30). This is precisely why
  `FreeAndNil` (above)
  can be declared `const [ref] Obj: TObject` and still accept any
  `TObject`-descended variable.
- *`NewInstance`/`FreeInstance`: the allocation hooks under `Create`/`Free`.*
  `Create` and `Free`/`Destroy` don't allocate/release raw storage themselves -
  they call `TObject`'s own virtual hooks: `class function NewInstance:
  TObject; virtual;` and `procedure FreeInstance; virtual;`. Overriding either
  lets a class intercept every instance's allocation (a live-instance counter,
  a custom allocator/pool, …) (dcc-verified, dcc32 37.0: overriding both,
  incrementing/decrementing a counter and calling `inherited` in each, shows
  `NewInstance` firing once per `Create` and `FreeInstance` firing once per
  `Free`/`Destroy` - the counter tracks exactly the outstanding pairs).
  Cross-reference: `NewInstance`'s virtuality is also what makes `class
  of`-based polymorphic construction allocate the RUNTIME-correct size
  regardless of which constructor body executes - see
  [`15-class-mechanics-helpers.md`
  §15.2.1](15-class-mechanics-helpers.md#1521-class-of-types) for that specific
  constructor-dispatch consequence; this bullet is the general allocation-hook
  mechanism underneath it.

---

## 20.3 Managed types (automatic lifetime)

### 20.3.1 The managed-type set

| | |
|---|---|
| **Introduced** | long strings, `Variant` Delphi 2 (1996); interfaces, `WideString` Delphi 3 (1997); dynamic arrays Delphi 4 (1998); `reference to` types Delphi 2009; **custom managed records 10.4 Sydney (2020)** |
| **Deprecated** | - |
| **Status** | ✅ Current |

Some types have **compiler-managed** lifetime - the compiler inserts
initialization, finalization, and copy logic automatically: long **strings**,
**dynamic arrays**, **interfaces**, **`Variant`**, **anonymous-method references**,
and **custom managed records** (ch.09 §9.4).

The generic constraint `unmanaged` (Delphi 13, ch.16 §16.4.1) is the
complement of this set: a type argument it refuses (`E2668`) is exactly a
managed type - a class reference, a class, a pointer, a plain procedural type
and ShortString pass (dcc64 37.0, 2026-11-27).

**Semantics & parsing notes**

- ⚠️ *"Is this type managed?"* is a core type-system query: managed fields force the
  enclosing record/array to also get finalize codegen; managed types are
  zero-/nil-initialized on entry and finalized on scope exit (the exact
  points: 20.3.2). Managedness is transitive.
- ⚠️ *The exact set, as the compiler's own `IsManagedType(T)` reports it*
  (dcc64 37.0, 2026-10-30): managed - `string`, `AnsiString` and its
  code-paged kinds (`UTF8String`), `WideString`,
  `Variant`, `OleVariant`, a dynamic array, an interface, a `reference to`
  type, a record with a managed field, a record that declares any one of
  the `Initialize`, `Finalize` and `Assign` operators (no managed field
  needed; each alone is enough - dcc64 37.0, 2026-11-29), a static array
  of a managed element;
  NOT managed - `ShortString` (and a record holding only one), an object
  reference (`TObject`), a class reference (`TClass`), `Pointer`. A field's attribute changes the answer:
  a record whose only field is `[unsafe] I: IInterface` is NOT managed, one
  with `[weak] I: IInterface` is (and `HasWeakRef` is True for it), one with
  `[weak] O: TObject` is neither (see 20.6.1). `IsManagedType` and
  `HasWeakRef` are the compile-time intrinsics that report it (ch.04 §4.11).
- *More of the same set* (dcc64 37.0, 2026-10-30):
  - NOT managed: a sized short string `string[20]`, and a record or static
    array built on one; a distinct alias `type ShortString`; a record whose
    only managed member is a `class var` (it lives in global storage); a
    record whose only managed field is `[unsafe]` - an interface or a
    `string` alike.
  - Managed: an alias of an instantiation (`TArray<Integer>`,
    `TStringDynArray`, `TGenDyn<Integer>` of `TGenDyn<T> = array of T`) and
    a record field typed through one; an old-style `object` with a managed
    field; a record that declares only `class operator Assign`; a field of
    an inline anonymous type (`Inner: record S: string end`, `A: array of
    Integer`, `A: array[0..1] of string`); a distinct alias `type string`.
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
- Which calls and scopes take and release a reference: 20.3.2 and 20.3.3.
- ⚠️ *Object-vs-interface aliasing hazard* (ch.14 §14.3.1): holding both an object
  reference and interface references to the same instance can free it prematurely.
- The compiler inserts `_Release` calls at scope exit for interface locals
  (20.3.2).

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
  field. The compiler changes ref-count codegen: `[weak]` registers for
  zeroing, `[unsafe]` does nothing on assign/release.
- ⚠️ *Placement check:* `[weak]` is only allowed on a field or variable of a
  class or interface type - `[weak] FI: Integer;` and `[weak] FA:
  TArray<TObject>;` are `E2584 Weak attribute only allowed on fields and
  variables of type class or interface: FI`. It is accepted on a local
  variable (`var [weak] O: TObject;`) and on a parameter (`const [weak] I:
  IInterface`). `[unsafe]` has no such check (`[unsafe] FS: string;`
  compiles). dcc64 37.0, 2026-10-30.
- *What `[unsafe]` does, by position* (dcc64 37.0, 2026-11-29):
  - *A field:* no lifetime code - the field does not make its record
    managed, a string as well as an interface (20.3.1).
  - *A local variable:* `var [unsafe] U: IInterface; U := GI;` takes no
    reference (the count stays), and neither does a `[weak]` local; a plain
    local takes one.
  - *A value parameter:* `procedure P([unsafe] I: IInterface)` takes no
    reference for the call (20.3.3).
  - *A function's result:* `[Result: unsafe] function F: IInterface` (the
    target form of 19.3.2) returns an uncounted reference - calling it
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
- *Why, and since when:* zeroing an OBJECT reference was an ARC feature. The
  RTL guards it with `{$IFDEF WEAKINSTREF}` (`_InstWeakClear` and friends in
  System.pas) and the interface case with `WEAKINTFREF`. On every 37.0
  compiler - dcc32, dcc64, dccaarm, dccaarm64, dcciosarm64, dccosx64,
  dccosxarm64 - `WEAKINTFREF` is defined and neither `AUTOREFCOUNT` nor
  `WEAKINSTREF` is, so the mobile targets behave like Win32/Win64 here; dcc64
  22.0 (11) and 23.0 (12) show the same defines. Object ARC, and with it
  object `[weak]` zeroing, ended in 10.4 Sydney (§20.5.1); from then on
  Embarcadero documents weak references as available only for interface
  references. dcc 37.0 / 23.0 / 22.0, 2026-10-30.
- *Consequence:* code that still guards on `AUTOREFCOUNT`,
  `NEXTGEN` or `WEAKINSTREF` takes its `{$ELSE}` branch on every current
  target.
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

Low-level allocation for pointers - recap of [ch.10 §10.1.3](10-pointers-files.md#1013-manual-allocation-intrinsics).

**Semantics & parsing notes**

- ⚠️ `New`/`Dispose` are managed-aware (init/finalize the pointed-to type's managed
  fields); `GetMem`/`FreeMem` are **raw** (no init/finalize) - mixing them with
  managed types leaks/corrupts.
- These are by-reference intrinsics (ch.04 §4.11); first argument must be an lvalue
  pointer - except in `New`'s function form, `P := New(PObj, Init)`, whose
  first argument is a pointer TYPE.
- ⚠️ *A second argument names a member, not a variable in scope:* for a
  pointer to a legacy `object`, `New(P, Init(1))`, `P := New(PObj,
  Init(2))` and `Dispose(P, Done)` call a constructor or destructor of the
  pointee type, and `Init` / `Done` are looked up in that type's members
  (its ancestry included), not as ordinary expressions in the caller's
  scope. The full rule,
  with its errors (E2601, E2080), is in [ch.11
  §11.5](11-classes.md#115-legacy-object-types). dcc64 37.0, 2026-10-31.
