# 17 - Anonymous Methods & Closures

Inline routine literals that capture their surrounding variables, and the
`reference to` type family that holds them.

Procedural types recap → [ch.06 §6.6](06-routines.md#66-procedural-types).

## Chapter grammar umbrella

```ebnf
AnonMethodType = "reference" "to" ProcSignature ;         (* the second form of
                                                             ProceduralType, 6.6.1 *)
AnonMethodExpr = ( "procedure" [ "(" [ FormalParams ] ")" ]
                 | "function" [ "(" [ FormalParams ] ")" ] ":" ResultType )
                                                          (* "()" is an empty list: `procedure()
                                                             begin end` compiles - dcc64 37.0,
                                                             2026-11-29 *)
                 { CallDirective }                        (* 6.5.1, but "overload" *)
                 Block ;                                  (* B.12: { DeclSection } "begin" .. "end";
                                                             a literal, used as an expression *)
```

---

## 17.1 `reference to` types

### 17.1.1 Anonymous-method reference types

| | |
|---|---|
| **Introduced** | Delphi 2009 |
| **Deprecated** | - |
| **Status** | ✅ Current |

A type that can hold an anonymous method, a standalone routine, or a method -
implemented as an auto-generated interface (hence reference-counted and
managed, 20.3.1).

**Example**

```pascal
type
  TProc1 = reference to procedure(X: Integer);
  TFunc1 = reference to function(const S: string): Integer;
```

**Semantics & parsing notes**

- ⚠️ *Only a type declaration's right side reads `reference to`.* Written
  anywhere else - a variable's (global, local, inline), a field's, a
  parameter's, a result's or a typed constant's type, an array's element,
  another reference type's result (`TQ = reference to function: reference to
  procedure`) - `reference` is an ordinary identifier: `E2003 Undeclared
  identifier: 'reference'`, and the routine heading dcc then reads after
  `to` wants its name - `E2029 Identifier expected but ';' found` (`'('`,
  `':'` after a parameter list or a result), `')' expected but 'PROCEDURE'
  found` in a parameter list, `';' expected but 'PROCEDURE' found` for an
  inline variable, `Declaration expected but '=' found` for a typed
  constant, each followed by recovery errors. A variable named `reference`
  is legal. Name the type: `type TP = reference to procedure; var R: TP`.
  dcc64 37.0, 2026-11-21.
- *`of object` cannot be added:* `TP = reference to procedure of object`
  is `E2029 ';' expected but 'OF' found` (dcc64 37.0, 2026-11-29).
- *The type's properties* (dcc64 37.0, 2026-11-29):
  - It is a managed type (20.3.1): a variable of it starts as `nil`, is
    released where an interface variable is (20.3.2), and `R := nil`
    releases the value it held.
  - `Assigned(R)` is the test for `nil`. In any other expression the name
    of a `reference to` variable is a CALL (the procedural-value rule,
    6.6.1): `R = nil`, `R <> nil` and `R = R2` call `R` - `E2035 Not
    enough actual parameters` for a reference with parameters, `E2015
    Operator not applicable to this operand type` for a `reference to
    function: Integer` compared with `nil`. Two references cannot be
    compared for identity.
  - For the same reason it does not assign to an `IInterface` variable
    (`U := R` and `IInterface(R)` call `R`: E2035), and the type has no
    GUID: `U as TR` is `E2232 Interface 'TR' has no interface
    identification`.
- ⚠️ Distinct from `of object` method pointers (ch.06): a `reference to` value is an
  **interface-backed closure** that can **capture local state**, is
  reference-counted, and is *not* a simple `(code, Self)` pair. Keep the kind on
  the type node - assignment compatibility differs.
- ⚠️ *Compiler-distinguished interface, not a structurally-equal one* (dcc-verified,
  dcc32 37.0): although a `reference to` value is implemented as a single-method
  interface with a hidden `Invoke` method, it is **not** assignment-compatible
  with a hand-declared single-method interface of the identical signature, even
  when that interface's method is itself named `Invoke`. Both directions fail:
  ```pascal
  type
    IMyCallback = interface function Invoke: Integer; end;
    TFuncInt    = reference to function: Integer;
  var
    Cb: IMyCallback; Fn: TFuncInt;
  begin
    Fn := function: Integer begin Result := 42; end;
    Cb := Fn;   // E2010 Incompatible types: 'TFuncInt' and 'IMyCallback'
  ```
  (and, symmetrically, assigning an `IMyCallback` instance to a `TFuncInt`
  variable gives `E2010 Incompatible types: 'TFuncInt' and 'IMyCallback'` as
  well). A `reference to` type is its own nominal kind - never the same type
  as a structurally matching user interface, although both are an interface
  with one method called `Invoke`.
  - *...yet a CLASS may list it as an interface.* `TMy = class(TInterfacedObject,
    TProc)` with a `procedure Invoke;` compiles, an instance assigns to a `TProc`
    variable, and `P()` (or bare `P;`) runs `TMy.Invoke`. Assign through a
    typed variable: `P := TMy.Create;` is `E2010 Incompatible types:
    'System.SysUtils.TProc' and 'TObject.Create'` - against a procedural
    target, `TMy.Create` is read as the constructor itself (a method
    reference), not called. dcc64 37.0, 2026-10-30.
- ⚠️ *What converts to a `reference to` type R, and what R converts to*
  (dcc64 37.0, 2026-11-29):

  | Source | Converts to R |
  |---|---|
  | an anonymous method literal (17.2.1) | yes |
  | a global routine; an overloaded name gives the overload of R's signature | yes |
  | an instance method `C.M`, a class method `TC.CM`, a static class method | yes |
  | an instantiated generic method `TG.GM<Integer>` | yes |
  | a variable of a plain procedural type or of an `of object` type | yes |
  | another `reference to` type of the same signature | yes |
  | an instance of a class that lists R as an interface (above) | yes |
  | a routine nested in the current one | `E2555` (17.3.1) |
  | an interface's method `I.M` | no - it is a call (`E2035` when M has parameters) |
  | a hand-declared interface | `E2010` (above) |

  The signatures match when the parameters agree one by one in type and in
  mode and the calling conventions are the same; no conversion is applied
  to a parameter. Against `R = reference to procedure(A: Integer)`, a
  routine taking `const A: Integer`, `var A: Integer` or `A: Int64`, or
  declared `stdcall`, is each `E2010 Incompatible types: 'R' and
  'Procedure'`. In the other direction nothing converts: a `reference to`
  value assigned to a plain procedural variable is `E2010 Incompatible
  types: 'TPlain' and 'R'`, to an `of object` variable E2010 too, and a
  literal converts to neither (17.2.1).

  In detail (dcc64 37.0, 2026-10-30): with `R: TProc<Integer>`, a global procedure `R := Glob`, an instance method
  `R := C.M`, a class method `R := TC.CM`, a static class method `R :=
  TC.SM`, and an `of object` variable `R := MP` all compile (signatures
  matching). The reverse, `MP := R`, is `E2010 Incompatible types: 'TMeth'
  and 'TProc<Integer>'`. Two `reference to` types of one signature are
  assignment-compatible - a TR1 (`reference to procedure(A: Integer)`)
  variable passes to a non-overloaded `H(A: TProc<Integer>)` and the reverse
  - but an overload set takes a `reference to` value for its own type alone:
  a lone `F(A: TProc<Integer>); overload;` is `E2250` for it (6.3.1, the
  procedural-types bullet; dcc64 37.0, 2026-11-06). A routine NESTED in the
  current one is refused with
  the capture error, `R := Nested` - `E2555 Cannot capture symbol 'Nested'`
  (17.3.1). The same for an argument to a `reference to` parameter
  (`Take(Nested)`) and a nested FUNCTION for a `TFunc<Integer>` (`F := NF`,
  where `I := NF` calls it); a routine nested two levels down, named in
  the routine it is nested in, too; where the E2555 is reported is stated
  in 17.3.1. Written in parentheses the nested
  routine is called (`TakeMy((B))` is `E2035 Not enough actual
  parameters`). dcc64 37.0, 2026-11-20.
- *AST:* `AnonMethodType { kind: proc|func, params[], resultType?,
  directives[] }` - `reference to procedure stdcall` keeps its convention,
  and only written into the type: no run after a `;` (6.6.1).

---

## 17.2 Anonymous method literals

### 17.2.1 Inline `procedure`/`function` literals

| | |
|---|---|
| **Introduced** | Delphi 2009 |
| **Deprecated** | - |
| **Status** | ✅ Current |

A `procedure`/`function` with a body but **no name**, used as an expression value.

**Example**

```pascal
var P: TProc1;
P := procedure(X: Integer)
     begin
       Writeln(X);
     end;
P(42);
```

**Semantics & parsing notes**

- ⚠️ *Headed expression with embedded `Block`:* the parser must, in **expression
  position**, recognise `procedure`/`function` followed by an optional param list,
  a result type (required for `function`), and a full `Block` - producing an
  **expression**, not a declaration. This dual role of the `procedure`/`function`
  keywords is a key parsing branch (declaration vs. literal) decided by context.
- ⚠️ *Closing parenthesis after `end`:* when an anonymous method is passed as a
  call argument, the call's closing `)` (and any following arguments) come
  **after** the literal's `end`. The parser must keep the argument-list nesting
  open across the whole embedded `Block` - a classic source of confusing syntax
  errors when hand-written parsers close the call too early.
- *The body is a `Block`, declarations included:* between the heading
  and `begin` a literal may declare `label`, `const`, `type` and `var`
  sections and nested routines, as a named routine does (`R :=
  procedure(A: Integer) const K = 2; var V: Integer; procedure Inner; begin
  end; begin V := A * K; Inner; end;`). dcc64 37.0, 2026-11-29.
- *What a literal cannot be* (dcc64 37.0, 2026-11-29): generic -
  `procedure<T> begin end` is `E2029 Declaration expected but '<' found`;
  written in assembler - `procedure(A: Integer) asm end` is `E2029
  Declaration expected but 'ASM' found`; a function with no result type -
  `function begin Result := 1; end` is `E2023 Function needs result type`;
  `inline` - `E1030 Invalid compiler directive: 'INLINE'`.
- *AST:* `AnonMethod { kind, params[], resultType?, directives[], body,
  captured[] }`.
- ⚠️ *Directives may stand before the body* - `function(ErrorCode: HResult;
  ...): HResult stdcall begin` (FMX.WebBrowser.Win.pas) - and the literal's
  type follows them (dcc64 37.0, 2026-09-27): the conventions, `far`,
  `near`, `export`, `assembler` and `varargs`; `overload` there crashes dcc
  (`F2084 Internal Error: E17608`), a hint is `E1030`, a `;` before them
  `E2029`. A `stdcall` literal assigned to a plain `reference to function`
  is `E2010 Incompatible types`, and a plain literal to a `reference to ...
  stdcall` alike. Written twice, the last convention wins (`procedure cdecl
  register begin end` is a register literal).
- ⚠️ *A literal converts to a `reference to` type ONLY* (dcc-verified, dcc32
  37.0). Neither an `of object` method pointer nor a plain procedural type
  accepts one, even with an identical signature, and a parameter is no
  different from a variable:
  ```pascal
  uses System.Classes;          // TNotifyEvent = procedure(Sender: TObject) of object
  type TPlain = procedure(A: Integer);
  var E: TNotifyEvent; P: TPlain;
  procedure Take(AEvent: TNotifyEvent); begin end;
  begin
    E := procedure(Sender: TObject) begin end;  // E2010 Incompatible types: 'TNotifyEvent' and 'Procedure'
    P := procedure(A: Integer) begin end;       // E2010 Incompatible types: 'TPlain' and 'Procedure'
    Take(procedure(Sender: TObject) begin end); // E2010 Incompatible types: 'TNotifyEvent' and 'Procedure'
  ```
  The target's signature must match the literal's: parameter count and
  procedure-vs-function, a generic reference type (`TProc<Integer>`) with its
  type arguments applied.
  - *Overload resolution follows from it (6.3.1):* a candidate whose parameter
    the literal cannot convert to is not a candidate at all, whichever order
    the overloads are declared in. With `Make(AEvent: TNotifyEvent = nil)` and
    `Make(AProc: TProc)`, `Make(procedure begin end)` calls the `TProc` one;
    with `Take(AProc: TProc)` and `Take(AProc: TProc<Integer>)`,
    `Take(procedure(X: Integer) begin end)` calls `TProc<Integer>` and
    `Take(procedure begin end)` calls `TProc`.
  - *The result type does not choose:* two `reference to` types differing
    only in their result (`TFn = reference to function(X: Integer):
    Integer`, `TPr = ...: string`) are E2250 for a literal of either result
    (`F4(function(X: Integer): string begin end)`), and beside an Integer
    overload `F9(X: TPr)` loses to `F9(X: Integer)` for a literal returning
    string (E2010 at the use of the Integer result) - an overload set that
    compiles never tells a literal's result type apart (dcc64 37.0,
    2026-11-13).
  - *Parentheses change nothing:* `Make((procedure begin end))` - the usual
    way a multi-line literal argument gets written - resolves exactly like the
    bare literal.
- ⚠️ *A literal as an inline `var`'s initializer types the variable by the
  literal's own signature* - an anonymous procedural type no declaration
  names. Inside a routine, `var F := function: TA begin ... end;` makes `F()`
  and the paren-less `F` calls of a parameterless function: `F().OnlyA` and
  `F.OnlyA` read TA's member, `F().Nope` and `F.Nope` are `E2003 Undeclared
  identifier: 'Nope'`. A literal invoked where it is written is no call:
  `X := (function: TA begin ... end)().B;` is `E2066 Missing operator or
  semicolon`. dcc64 37.0, 2026-10-30. Without the outer
  parentheses too: `Writeln(function: Integer begin Result := 7 end());` is
  `E2066` at the `(` after `end`, then `E2054 Illegal type in Write/Writeln
  statement` for the literal itself (dcc64 37.0).
- ⚠️ *A function returning a `reference to` value needs a double call to invoke
  the closure* (dcc-verified, dcc32 37.0) - the procedural-value rule of
  6.6.1 with a `reference to` target. Given
  `function GetShowMethod: TIntProc;` (`TIntProc = reference to procedure(N: Integer)`):
  - `GetShowMethod;` (bare, as a statement) compiles and **only runs
    `GetShowMethod`'s own body**; the closure it returns is evaluated and
    immediately discarded - never invoked.
  - `GetShowMethod(3);` fails with **E2034 "Too many actual parameters"** -
    `GetShowMethod` itself takes zero parameters, so `3` cannot bind to it.
  - `IP := GetShowMethod;` (assigning the bare call to an `IP: TIntProc`
    variable) fails with **E2010 "Incompatible types: 'TIntProc' and
    'Procedure'"** - dropping the parens makes the compiler try to treat
    `GetShowMethod` itself (a routine of type "function: TIntProc") as the
    value being assigned to `IP`, rather than calling it and assigning the
    *result*; that routine type is not `TIntProc`, hence the mismatch. The
    empty-parens call `IP := GetShowMethod();` is required to force
    call-then-assign semantics.
  - `GetShowMethod()(3);` - first `()` calls `GetShowMethod` and produces the
    closure value, the second `()` invokes that closure with argument `3`.
    This chained-call form compiles and runs correctly; it is the idiomatic
    one-liner alternative to a temporary variable.
  - A call expression whose *result type* is itself invokable, followed
    immediately by another argument list, is therefore a **second,
    independent call** on the intermediate result - not one call with the
    wrong arity.
  - ⚠️ By contrast, a *plain variable* of a parameterless `reference to
    procedure` type (not a function call) **does** invoke when referenced
    bare in statement position - `P;` calls the closure exactly like `P();`
    in dcc32 37.0 - but only a variable declared in a `var` SECTION (a
    routine local or a global) or a parameter. Bare, an INLINE variable
    (3.1.3) of that type is `E2014 Statement expected, but expression of
    type 'TProc' found` however it is declared - `var M: TProc := L; M;`,
    `var N: TProc; N := L; N;`, the inferred `var Q := L; Q;` - and so is a
    FIELD (`O.F;` with `F: TProc`); both need `()` (`M2();`, `O.F();`
    compile). dcc64 37.0, 2026-10-31. The ambiguity of a bare call is otherwise
    real only for the bare-call-of-a-function-with-a-procedural-result-type
    case documented above.

---

## 17.3 Variable capture (closures)

### 17.3.1 Capturing enclosing variables

| | |
|---|---|
| **Introduced** | Delphi 2009 |
| **Deprecated** | - |
| **Status** | ✅ Current |

An anonymous method captures the **variables** (not just values) of its enclosing
scope; their lifetime is extended to match the closure.

**Example**

```pascal
function MakeCounter: TFunc<Integer>;
var N: Integer;
begin
  N := 0;
  Result := function: Integer
            begin
              Inc(N);          // captures N by reference
              Result := N;
            end;
end;
```

**Semantics & parsing notes**

- ⚠️ *Capture is by reference to the variable*, not by value-copy: all closures
  sharing a captured variable see each other's mutations.
- *One capture frame per routine activation* (dcc64 37.0, 2026-11-29).
  Every captured name of the routine - a `var`-section local, an inline
  variable at any block depth, a loop variable (`for`, `for-in`), a value
  or plain `const` parameter, a class's `Self` - is a slot of one heap
  frame. There is no instance per iteration and none per block: an inline
  `var J` declared in a loop body and captured by a literal stored on each
  pass is ONE variable (three closures made around `J := I * 10` print
  `20 20 20`), and so is a `for S in` variable (`c c c`). All literals of
  the activation share the frame, and the frame lives while any of them
  does: a closure keeps every captured variable of the routine alive, not
  only the ones it names (with `P1` naming `A` and `P2` naming `B`, `A` is
  released when both closures are). A captured inline variable therefore
  outlives its block (3.3.1) - it is finalized with the frame; a variable
  no literal names is not in the frame and keeps its ordinary lifetime
  (20.3.2).
- ⚠️ *Loop-variable capture:* capturing a `for`-loop counter captures the
  single shared variable. dcc gives no warning: three literals `function:
  Integer begin Result := I; end` stored in `for I := 0 to 2` all read the
  one variable after the loop; its value there is not defined by the
  language (5.5.1) - `3 3 3` with dcc64 37.0 (2026-10-30).
- ⚠️ *What cannot be captured - `E2555 Cannot capture symbol 'X'`.* A
  literal captures only names whose storage the routine owns: locals, inline
  variables, value and plain `const` parameters, and the `Self` of a
  class's method - an instance method's (a reference) or a class method's
  (the class). A name that is another activation's storage is E2555: every
  by-reference parameter (`var`, `out`, untyped, `const [ref]`, an open
  array in any mode), the implicit `Self` of a record's or a legacy
  `object`'s method - a hidden `var` parameter, so any field or `Self`
  named in the literal is `E2555 Cannot capture symbol 'Self'` - the
  enclosing function's `Result` (below) and a routine nested in the
  enclosing one (17.1.1). The error is reported at the `end` of the
  TOP-LEVEL routine holding the literal or the reference (not at the name,
  nor at a nested routine's own `end`), and one per compilation: the next
  appears once the first is gone. dcc64 37.0, 2026-11-29.
  In detail (dcc64 37.0, 2026-10-30): every parameter passed by reference - `var` (also a
  `var S: string`, and when only its address `@V` is taken), `out`, an
  untyped `const U`, `const [ref] C`, and an open array `const A: array of
  Integer` - and a routine nested in the enclosing one (17.1.1). Value
  parameters and plain `const` parameters (`const C: Integer`, `const S:
  string`) are captured like locals, and a value parameter may be assigned in
  the literal. A NESTED routine (not a literal) uses the same `var`
  parameter freely; the restriction is the literal's, because its frame may
  outlive the call. An open array is refused in any mode - a value `A: array
  of Integer` and `const A: array of const` too; a literal nested in a
  literal refuses the outer routine's `var` parameter as the outer one does;
  a routine declared INSIDE the literal, and the literal's own `var`
  parameter, are its own.
- ⚠️ *Own scope, own `Result`:* an anonymous method body owns its locals and its
  OWN implicit `Result` (typed by the literal's result type). Two sibling
  literals may declare the same local name (dcc-verified:
  System.JSON.Serializers has two adjacent literals each with `var LSer`), and
  `Result :=` inside a `function: Boolean` literal binds to the LITERAL's
  Boolean result even when the enclosing function returns `string`
  (System.SysUtils TraverseDirectory callbacks). The enclosing routine's
  `Result` is NOT capturable (dcc E2555 "Cannot capture symbol 'Result'").
  Only the enclosing FUNCTION's implicit Result is hidden that way: inside a
  procedure, `Result` in a literal is whatever the name means there - a field,
  a property (`property Result: TList` of the method's class), a local - and
  the literal captures it like any other name (`P := procedure begin
  Result.Clear; end` compiles, `Result.Bogus` is `E2003`). dcc32 / dcc64
  37.0, 2026-10-13.
  A function literal's own `Result` follows the routine rule of 03 §3.1.3: a
  parameter named `Result` is `E2004`, reported where the literal's body
  starts - its first local declaration (`var X: Integer;` between the
  heading and `begin`; dcc64 37.0, 2026-11-13), else its `begin` -
  `F := function(Result: Integer): Integer begin end` fails. A procedure
  literal has no `Result` to collide with (`procedure(Result: Integer)`
  compiles), and neither does a procedural type's parameter list
  (`reference to function(Result: Integer): Integer`). dcc64 37.0,
  2026-10-25.
- The **capture set** - the capturable names (above) that any literal of
  the routine references - decides which variables live in the frame.
- *AST:* `captured[]` listing captured symbols on the `AnonMethod`.
