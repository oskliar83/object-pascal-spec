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
  identifier: 'reference'` (the E2029 rows dcc adds after it are its
  recovery). A variable named `reference` is legal. Name the type: `type
  TP = reference to procedure; var R: TP`. dcc64 37.0, 2026-11-21.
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
  reference-counted, and is *not* a simple `(code, Self)` pair. The kind is
  part of the type: what converts to it and from it is the table below.
- ⚠️ *Its own kind of type, not an interface of the same shape:* although
  a `reference to` value is implemented as an interface with one hidden
  method `Invoke`, it is **not** assignment-compatible with a hand-declared
  interface of the identical signature, even one whose method is itself
  named `Invoke` - in either direction (dcc32 37.0):
  ```pascal
  type
    IMyCallback = interface function Invoke: Integer; end;
    TFuncInt    = reference to function: Integer;
  var
    Cb: IMyCallback; Fn: TFuncInt;
  begin
    Fn := function: Integer begin Result := 42; end;
    Cb := Fn;   // E2010 Incompatible types: 'TFuncInt' and 'IMyCallback'
    Fn := Cb;   // E2010 Incompatible types: 'TFuncInt' and 'IMyCallback'
  ```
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
  | a variable of a plain procedural type or of an `of object` type (`R := MP`) | yes |
  | another `reference to` type of the same signature | yes, both ways |
  | an instance of a class that lists R as an interface (above) | yes |
  | a routine nested in the current one | `E2555` (17.3.1) |
  | an interface's method `I.M` | no - it is a call (`E2035` when M has parameters) |
  | a hand-declared interface | `E2010` (above) |

  With `R: TProc<Integer>`: `R := Glob`, `R := C.M`, `R := TC.CM`, `R :=
  TC.SM`.
  - *The signatures match* when the parameters agree one by one in type
    and in mode and the calling conventions are the same; no conversion is
    applied to a parameter. Against `R = reference to procedure(A:
    Integer)`, a routine taking `const A: Integer`, `var A: Integer` or `A:
    Int64`, or declared `stdcall`, is each `E2010 Incompatible types: 'R'
    and 'Procedure'`. So is any other difference (dcc64 / dcc32 37.0,
    2026-12-15): a parameter more or fewer, a function for a procedure, a
    result of another type, an `out` parameter, `cdecl`; `register` written
    out is the default and matches. A method, of either kind and named
    through an instance or a class, is `'Procedure of object'` instead
    (`Y := O.M`, `Y := TC.CM`: `E2010 Incompatible types: 'RF' and
    'Procedure of object'`). A function named is the routine even when its
    result is of the target's type (`P := GetProc` for a `function
    GetProc: TProc`, `TFunc<Integer>` likewise - 17.2.1, *Call or value*).
    An interface's method is the exception: it is called and its result
    assigned (`X := Intf.Get` with `function Get: R` compiles; the same
    through a class instance is E2010 'Procedure of object'; dcc64 37.0,
    2026-12-15).
  - *In the other direction nothing converts:* a `reference to` value
    assigned to a plain procedural variable is `E2010 Incompatible types:
    'TPlain' and 'R'`, to an `of object` variable E2010 too (`MP := R` is
    `E2010 Incompatible types: 'TMeth' and 'TProc<Integer>'`), and a
    literal converts to neither (17.2.1).
  - *Two `reference to` types of one signature* are assignment-compatible
    - a TR1 (`reference to procedure(A: Integer)`) variable passes to a
    non-overloaded `H(A: TProc<Integer>)` and the reverse - but an overload
    set takes a `reference to` value for its own type alone: a lone `F(A:
    TProc<Integer>); overload;` is `E2250` for it (6.3.4; dcc64 37.0, 2026-11-06).
  - *A nested routine* is refused with the capture error wherever it would
    convert (6.9; the row's place is 17.3.1's; dcc64 37.0, 2026-11-20):
    `R := Nested` is `E2555 Cannot capture symbol 'Nested'`, and so is an
    argument to a `reference to` parameter (`Take(Nested)`), a nested
    FUNCTION for a `TFunc<Integer>`
    (`F := NF`, where `I := NF` calls it), and a routine nested two levels
    down, named in the routine it is nested in. Written in parentheses the
    nested routine is called (`TakeMy((B))` is `E2035 Not enough actual
    parameters`).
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

- ⚠️ *Declaration or literal is told apart by position:* in **expression
  position** `procedure`/`function` followed by an optional parameter
  list, a result type (required for `function`) and a full `Block` is an
  **expression**; where a declaration may stand the same words begin a
  routine.
- ⚠️ *Closing parenthesis after `end`:* when an anonymous method is passed as a
  call argument, the call's closing `)` (and any following arguments) come
  **after** the literal's `end` - the argument list stays open across the
  whole embedded `Block`.
- *The body is a `Block`, declarations included:* between the heading
  and `begin` a literal may declare `label`, `const`, `type` and `var`
  sections and nested routines, as a named routine does (`R :=
  procedure(A: Integer) const K = 2; var V: Integer; procedure Inner; begin
  end; begin V := A * K; Inner; end;`). dcc64 37.0, 2026-11-29.
- ⚠️ *An anonymous method's body is a routine.* Whatever a statement looks
  for "in the innermost routine" ends at the literal, exactly as at a
  nested routine (dcc64 37.0, 2026-11-21 - 2026-12-20):
  - the loop of a `Break` / `Continue`: `for ... do P := procedure begin
    Break end` is `E2097` (5.6);
  - the result of `Exit(V)` - `E2025` in a procedure literal written in a
    function (5.6.3) - and the function `Result` means: the literal's
    own (17.3.1);
  - the `finally` part an `Exit` may not leave: an `Exit` in a literal
    written in a `finally` part is legal (18.2.1);
  - the locality of a `for` counter: the enclosing routine's local is
    `E1019` there, the literal's own local compiles (5.5.1);
  - the label table: a `goto` to a label of the enclosing routine is
    `E2093 Label 'L' is not declared in current procedure`, that label
    set in the literal `E2003` (and the outer `goto`'s `E2074`), a
    literal's own `label` section serves its body (5.6.4);
  - the body the flow analysis judges, and the routine H2164 names
    (5.8.1, 3.3.3).

  Two things pass through it, and no more: NAMES - the enclosing scopes
  stay visible, a `with` around the literal included (5.7), and what is
  named is captured (17.3.1) - and the bare `raise`, for which a literal
  is no boundary unless it declares a routine (18.3.1).
- *What a literal cannot be* (dcc64 37.0, 2026-11-29): generic -
  `procedure<T> begin end` is `E2029 Declaration expected but '<' found`;
  written in assembler - `procedure(A: Integer) asm end` is `E2029
  Declaration expected but 'ASM' found`; a function with no result type -
  `function begin Result := 1; end` is `E2023 Function needs result type`;
  `inline` - `E1030 Invalid compiler directive: 'INLINE'`.
- *A statement where the declarations stand* (dcc64 37.0, 2026-12-18): a
  token in the literal's declaration part that starts no declaration -
  the `;` of `Q := procedure; N := 1;`, the `N` after `procedure(P);` - is
  one `E2029 Declaration expected but ... found` (the message beside the
  last one, 1.3.6, may hide it: after `procedure(P)`'s `E2067` the `;` is
  one column on), and the recovery is B.12's: dcc reads on silently to
  the next section word (`var`, `const`, `type`, `label`, a routine's
  head) or `begin`, where it resumes. An `end` met first is a second
  `E2029 Declaration expected but 'END' found` and `E2226 Compilation
  terminated; too many errors` - the compile stops there. So `Q :=
  procedure(P); N := NativeInt(Q);` NEWLINE `end.` is the `E2067`, the
  `E2029` at `end` and the `E2226`.
- *AST:* `AnonMethod { kind, params[], resultType?, directives[], body,
  captured[] }`.
- ⚠️ *Directives may stand before the body* - `function(ErrorCode: HResult;
  ...): HResult stdcall begin` - and the literal's
  type follows them (dcc64 37.0, 2026-09-27): the conventions, `far`,
  `near`, `export`, `assembler` and `varargs`; `overload` is not among them
  (it stops dcc with `F2084 Internal Error: E17608`), a hint is `E1030`, a
  `;` before them
  `E2029`. A `stdcall` literal assigned to a plain `reference to function`
  is `E2010 Incompatible types`, and a plain literal to a `reference to ...
  stdcall` alike. Written twice, the last convention wins (`procedure cdecl
  register begin end` is a register literal).
- ⚠️ *A literal converts to a `reference to` type ONLY* (dcc32 37.0).
  Neither an `of object` method pointer nor a plain procedural type
  accepts one, even with an identical signature, and a parameter is no
  different from a variable:
  ```pascal
  uses System.Classes;          // TNotifyEvent = procedure(Sender: TObject) of object
  type TPlain = procedure(A: Integer);
  var E: TNotifyEvent; P: TPlain;
  procedure Take(AEvent: TNotifyEvent); begin end;
  begin
    E := procedure(Sender: TObject) begin end;  // E2010 Incompatible types: 'System.Classes.TNotifyEvent' and 'Procedure'
    P := procedure(A: Integer) begin end;       // E2010 Incompatible types: 'TPlain' and 'Procedure'
    Take(procedure(Sender: TObject) begin end); // E2010 Incompatible types: 'System.Classes.TNotifyEvent' and 'Procedure'
  ```
  The target's signature must match the literal's: parameter count and
  procedure-vs-function, a generic reference type (`TProc<Integer>`) with its
  type arguments applied.
  - *What a mismatch says* (dcc64 / dcc32 37.0, 2026-12-15): `E2010
    Incompatible types: '<target>' and 'Procedure'`, for a function literal
    too, on every difference 17.1.1 lists for a routine: a parameter's
    type or mode (`procedure(const A: Integer)`, `procedure(var A:
    Integer)` for `reference to procedure(A: Integer)`), the count, the
    result (`function(A: Integer): Int64` for one returning Integer), a
    convention written on one side only (`register` is none).
    An ordinal, real or string target is the same (`I := procedure begin
    end`: `'Integer' and 'Procedure'`). A `function` with no result type
    is `E2023` alone.
  - ⚠️ *Said only before the first error.* Once the compile has counted an
    error, no literal's conversion is judged again: `I := 'x'; X :=
    procedure(A: string) begin end;` is the first E2010 alone, and of two
    mismatched literals only the first is said - in another routine, in a
    literal's own body (a nested literal) alike - while other errors after
    a literal's go on being said (1.3.6).
  - *Overload resolution follows from it (6.3.4):* a candidate whose parameter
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
- ⚠️ *Call or value: the procedural-value rule of 6.6.1, with a `reference
  to` target* (dcc32 37.0). A routine's bare name facing a procedural
  target is the routine itself, not its call. Given `function
  GetShowMethod: TIntProc;` (`TIntProc = reference to procedure(N:
  Integer)`):
  - `GetShowMethod;` as a statement runs `GetShowMethod` alone; the
    closure it returns is discarded, not invoked.
  - `GetShowMethod(3);` is `E2034 Too many actual parameters` - the
    argument is `GetShowMethod`'s, which takes none.
  - `IP := GetShowMethod;` with `IP: TIntProc` is `E2010 Incompatible
    types: 'TIntProc' and 'Procedure'`: the routine itself is the value
    offered, and its type is not `TIntProc`. `IP := GetShowMethod();`
    calls it and assigns the result.
  - `GetShowMethod()(3);` calls the function and then the closure: an
    argument list after a call whose result is invokable is a second call,
    on that result.
  - ⚠️ A VARIABLE of a parameterless `reference to procedure` type is
    called by its bare name as a statement - `P;` as `P();` - when it is
    declared in a `var` SECTION (a routine's local or a global) or is a
    parameter. Bare, an INLINE variable (3.1.3) of that type is `E2014
    Statement expected, but expression of type 'TProc' found` however it
    is declared - `var M: TProc := L; M;`, `var N: TProc; N := L; N;`, the
    inferred `var Q := L; Q;` - and so is a FIELD (`O.F;` with `F:
    TProc`); both need `()` (`M2();`, `O.F();` compile). dcc64 37.0,
    2026-10-31. The inline variable is E2014 of a plain `procedure` type
    too (`var N: TP0; N;`), of an `of object` and of a function type
    alike. The field is E2014 only named through a qualifier - `Self.R;`
    too, a record's field as a class's - and only of a `reference to`
    type: inside a method the bare `R;` is called, `with Obj do R;` too,
    and `Obj.F;` / `Obj.M;` of a plain, an `of object` or a function type
    compile, as an array's element (`A[0];`) and a dereference (`PP^;`)
    of a plain type do. dcc32 37.0, 2026-12-17; dcc64 / dcc32 37.0,
    2026-12-21. This is the rule 5.1.2 refers to.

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
- ⚠️ *What cannot be captured - `E2555 Cannot capture symbol 'X'`.* The
  list is closed (dcc64 37.0, 2026-11-29, 2026-12-20):
  - every by-reference parameter of an enclosing routine - `var`, `out`,
    untyped, `const [ref]`, an open array in any mode -, named in the
    literal or reached in it through a `with` around it (`with R do P :=
    procedure begin I := X; end` over a `var R: TRec` is E2555 for `'R'`);
  - the implicit `Self` of a record's or a legacy `object`'s method - a
    hidden `var` parameter, so any field or `Self` named in the literal
    is `E2555 Cannot capture symbol 'Self'`;
  - the enclosing function's `Result` (below);
  - a routine nested in the enclosing one, used as a `reference to` value
    (17.1.1, 6.9).

  Every other name is captured: locals (one declared `absolute` too),
  inline variables, value and plain `const` parameters, and the `Self` of
  a class's method - an instance method's (a reference) or a class
  method's (the class). Whose routine the storage belongs to does not
  matter: a literal written in a NESTED routine reads and writes the
  outer routine's locals and value parameters (`procedure Outer; var L:
  Integer; procedure Inner; begin P := procedure begin L := 1; end; end;`
  compiles), and so does a routine declared inside a literal; a `with`
  over a local record, a function's result or a dereference is captured
  with its target.
  - *Where and when the row is said* (dcc64 37.0, 2026-12-20, 2026-12-21).
    E2555 is one of the messages 1.3.6 lists as not said once the compile
    has counted an error - any error, an earlier E2555 included: an
    `E2003` in a routine above silences it.
    - A refused NAME written in the literal - a by-reference parameter,
      `Result`, a `Self` - is judged when the literal has been read, and
      each occurrence of it in that literal is a row at the name (`V :=
      1;` / `W := 2;` / `V := 3;` on three lines are three rows; two on
      one line are two when more than 10 columns apart, the second being
      a message beside the last one otherwise - `V := 1; W := 2;` is the
      row for `V` alone). The literal read to its end first takes them,
      a literal nested in a literal before the outer one; no later
      literal of the compile adds any.
    - A capture that writes no refused name - a bare member of a record's
      or an object's method (its implicit Self), a by-reference parameter
      reached through `with`, a nested routine used as a value - is
      judged where the TOP-LEVEL routine ends: one row at the line of
      that routine's `end` (not at a nested routine's own `end`, and one
      for two literals that both name a member) - again only when no
      error stands before it, a row at a name in the same routine
      included.

    It is found in code a fold removes too (`if False then P := procedure
    begin V := 1; end;`), unlike E2126 (18.2.1).
  - *A record's or an object's `Self`:* a field, a property or a method of
    the type named bare in the literal (`F := 1`, a call `N;`) is the row at
    the method's `end`; a `Self` written in the literal (`Self.F := 1`) is
    the row at that `Self` instead, like `Result` below (dcc64 37.0,
    2026-12-16, probed as `procedure TRec.M; var X: R; begin X := procedure
    begin ... end; end` for a record and an `object`).
  - *By reference* counts whatever the type and however the parameter is
    used: a `var S: string`, a `var` parameter of which only the address
    `@V` is taken, an untyped `const U`, `const [ref] C`; an open array in
    every mode - `const A: array of Integer`, a value `A: array of Integer`
    and `const A: array of const`. Plain `const` parameters (`const C:
    Integer`, `const S: string`) are captured like locals, and a value
    parameter may be assigned in the literal.
  - *The restriction is the literal's,* because its frame may outlive the
    call: a NESTED routine (not a literal) uses the same `var` parameter
    freely. A literal nested in a literal refuses the outer routine's
    `var` parameter as the outer one does; a routine declared INSIDE the
    literal, and the literal's own `var` parameter, are its own.
- ⚠️ *Own scope, own `Result`:* an anonymous method body owns its locals and its
  OWN implicit `Result` (typed by the literal's result type). Two sibling
  literals may declare the same local name (two adjacent literals each
  with `var LSer`), and
  `Result :=` inside a `function: Boolean` literal binds to the LITERAL's
  Boolean result even when the enclosing function returns `string`. The
  enclosing routine's
  `Result` is NOT capturable (`E2555 Cannot capture symbol 'Result'`).
  That row stands at the name: every `Result`
  of the FIRST procedure literal naming it is one (`procedure begin Result
  := 1; Result := 2; end` gives two rows on its line, a read `Writeln(` /
  `Result)` over two lines the row on the second), and a later literal of
  the same function adds none (dcc64 37.0, 2026-12-02, probed as `function
  Q: Integer; var X: R; begin X := procedure begin ... end; ... end` with
  R a `reference to procedure`). A `function: Integer` literal's `Result`
  is its own and compiles.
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
