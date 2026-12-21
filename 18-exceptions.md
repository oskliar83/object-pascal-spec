# 18 - Exceptions

Structured exception handling: `try…except`, `try…finally`, `raise`, exception
filters, re-raising, and nested/inner exceptions.

Shared productions (`StatementList`, `Expression`, `Block`) → [Appendix
B](B-lexical-grammar.md). These are the `TryStmt`/`RaiseStmt` deferred from
[ch.05](05-statements.md).

## Chapter grammar umbrella

```ebnf
TryStmt     = "try" StatementList ( ExceptPart | FinallyPart ) "end" ;
FinallyPart = "finally" StatementList ;
ExceptPart  = "except" ( StatementList
                       | HandlerList [ "else" StatementList ]
                       | "else" StatementList ) ;
HandlerList = ExceptionHandler { ";" ExceptionHandler } [ ";" ] ;
ExceptionHandler = "on" [ Ident ":" ] TypeName "do" Statement ;   (* a type NAME, not any TypeRef: 18.1.2 *)
RaiseStmt   = "raise" [ Expression [ "at" Expression ] ] ;
```

The `;` after the last handler is optional, before `end` and before `else`
alike; between two handlers it is required (`on A do X on B do Y` is
`E2066 Missing operator or semicolon`), and it is a single `;`, not a
statement separator around empty statements (`on E: Exception do ; ; end` is
`E2029 'END' expected but ';' found`). dcc64 37.0, 2026-10-30.

Here and in the rest of the chapter the first error of a malformed
statement is the rule; what dcc reports after it is its recovery (dcc64
37.0, 2026-11-22).

---

## 18.1 `try…except`

### 18.1.1 The `try…except` block

| | |
|---|---|
| **Introduced** | Delphi 1 (1995) |
| **Deprecated** | - |
| **Status** | ✅ Current |

Executes guarded statements; if an exception is raised, control transfers to the
`except` part.

**Example**

```pascal
try
  DoRisky;
except
  HandleAnything;     // catch-all form
end;
```

**Semantics & parsing notes**

- ⚠️ *Two `except` shapes:* either a bare `StatementList` (catch-all) **or** a list
  of `on … do` handlers (optionally with `else`). The first token after
  `except` decides: the contextual word `on` - a handler list; `else` - an
  empty handler list with an else part; anything else - a statement list.
  `on` is an ordinary identifier everywhere else (below).
- ⚠️ *The handler list may be empty before its `else`:* `except else S end`
  compiles and runs S for any exception - the catch-all again, written as an
  `else` with no handler before it (`except else end` too). A catch-all
  statement list cannot take an `else`: `except S; else T end` is `E2153 ';'
  not allowed before 'ELSE'`, also when S is an `if` without `else` - the
  list is a statement list of 5.3.1's rule -, and `except S else T end`
  is `E2029 'END' expected but 'ELSE' found` (dcc64 37.0, 2026-10-10).
- *A `try` with neither part* - `try S end` - is `E2125 EXCEPT or FINALLY
  expected` at the `end` (dcc64 37.0, 2026-12-01, probed as `try G := 1;
  end` in a routine body).
- ⚠️ *A `try` has exactly one of `except` and `finally`* - to have both,
  nest (`try try … finally … end except … end`). A second part is a block
  word that ends no construct of the statement list it stands in, and the
  rule for that is one for any statement list (dcc64 37.0, 2026-11-20): a
  `finally`, `except` or `until` there is `E2029 '<word>' expected but
  '<found>' found` at that word, `<word>` being what the list's own
  construct ends with - `END` after an `except` or `finally` part (an `on`
  handler list too) and inside a `begin`, `UNTIL` inside a `repeat`
  (5.5.4). `try S except T finally U end` is `E2029 'END' expected but
  'FINALLY' found`; `try S finally T except U end`, `try S except T except
  U end`, `try S except on E: X do T; finally U end` and `begin S; except
  T; end` are 'END' expected at the second word; `begin S; until C; end`
  is 'END' expected but 'UNTIL'.
- ⚠️ *Only the FIRST token decides the shape:* `except ; on E: Exception do
  ... end` is a catch-all statement list whose second statement starts with
  the identifier `on` - `E2003 Undeclared identifier: 'on'`, and with `on`
  declared `E2066 Missing operator or semicolon` at `E` (dcc64 37.0,
  2026-11-22).
- *AST:* `TryExceptStmt { body, handlers[], elseBody?, catchAll? }`.

### 18.1.2 `on E: EType do` exception filters

| | |
|---|---|
| **Introduced** | Delphi 1 |
| **Deprecated** | - |
| **Status** | ✅ Current |

Typed handlers selected by the exception's class; an optional identifier binds
the exception instance.

**Example**

```pascal
try
  Parse;
except
  on E: EConvertError do ShowMessage(E.Message);
  on E: EAccessViolation do Log(E);
else
  raise;              // unmatched: re-raise
end;
```

**Semantics & parsing notes**

- ⚠️ *Handler order matters:* handlers are tried top-to-bottom; a base-class handler
  placed before a derived one shadows it; semantics
  follow source order. dcc gives no diagnostic: `on E: Exception do A;
  on E: EAbort do B;` compiles clean and runs A for an EAbort (dcc64 37.0,
  2026-10-30).
- ⚠️ *The handler type must be a class type:* `on E: Integer`, an interface
  (`on E: IFoo`), a record and a class reference (`on E: TClass`) are each
  `E2021 Class type required`; any class is accepted, `TObject` included, and
  the `TypeRef` may be unit-qualified (`on E: System.SysUtils.Exception`) or a
  generic instance (`on E: EGen<Integer>`). dcc64 37.0, 2026-10-30.
  ⚠️ *The handler type is a type NAME* (`TypeName`, B.11), not any `TypeRef`:
  a keyword or a structured type spelled there is not read as a type -
  `on E: string`, `on E: file`, `on E: array of Integer`, `on E: ^Integer`,
  `on E: set of Byte`, `on E: record end`, `on E: (a, b)`, `on E: 1..2` and `on
  string do` are each `E2029 Identifier expected but 'STRING' found` (the
  keyword, `'^'`, `'('`, `number`, ... named at the offending token), a
  nested name that is no type (`on E: TObject.ClassName`) is `E2005
  'ClassName' is not a type identifier`, and a name declared as an array type
  (`TArr = array of Integer`, `on E: TArr`) is the ordinary `E2021`. dcc64
  37.0, 2026-12-01, each form probed alone as `try except on E: <form> do ;
  end` in a routine body.
  A handler without its `do` (`on E: Exception Zork1;`) is `E2029 'DO'
  expected but identifier 'Zork1' found`, and dcc reads nothing more of the
  `try` statement: no error inside the rest of its except part is reported
  (`Zork1` is not E2003), while the statements after its `end` are checked
  as usual (`Zork2;` after it is E2003). dcc64 37.0, 2026-12-17.
  ⚠️ A
  compiler defect, not part of the rule: a routine with `try except on X:
  EGen<Integer> do ; end` stops dcc64 37.0 with `F2084 Internal Error:
  G16451` (2026-11-21).
- *The handler variable's scope* (dcc64 37.0, 2026-11-29): `on E: T do S`
  declares `E`, of static type `T`, for the statement `S` alone. Each
  handler declares its own (two handlers of one `try` may both say `E`).
  It hides an outer declaration of the same name without a diagnostic, a
  local of the same routine included (`var E: Integer` beside `on E: EAbort
  do` compiles; an inline `var` there would be E2004, 3.3.1); after the
  `try` statement the name is the outer one again. It is not visible in
  the except part's `else` (`E2003 Undeclared identifier: 'E'`). The form
  without `Ident ":"` declares nothing; there and in a catch-all part the
  object is reached through `ExceptObject`. An anonymous method written
  in the handler may capture `E` (17.3.1) - it captures the variable, not
  the object, which is destroyed when the handler ends (18.3.2).
- The object `E` names is owned by the RTL and destroyed when the handler
  ends - do **not** `Free` it (18.3.2).
  `E` is an ordinary assignable variable: `E := nil` compiles (hint `H2077
  Value assigned to 'E' never used`, 5.8.1) and changes nothing the RTL does - a
  bare `raise` after it still re-raises the original exception (dcc64 37.0,
  2026-10-30).
- `else` (no type) catches anything unmatched.
- ⚠️ *except-`else` vs `if`-`else`:* the rule is 5.3.1's, a handler being
  a branch as a `case`'s is - `on E: EAbort do if A then B else C` runs C
  for an EAbort when A is False and lets any other exception propagate;
  the except part gets the `else` after a `;` or after the `if`'s own
  `else` branch (dcc64 37.0, 2026-09-26). After a statement that leaves
  no `if` open no `;` is needed: `on E: Exception do G := 1 else G := 2;
  end` is a handler and the except part's `else` (dcc64 37.0,
  2026-10-30).
- *AST:* `ExceptOn { varName?, excType, body }`.

---

## 18.2 `try…finally`

### 18.2.1 The `try…finally` block

| | |
|---|---|
| **Introduced** | Delphi 1 |
| **Deprecated** | - |
| **Status** | ✅ Current |

The `finally` part **always** runs - on normal completion, on exception, or on
early `Exit`/`Break`/`Continue` - for guaranteed cleanup.

**Example**

```pascal
Obj := TThing.Create;
try
  Obj.Use;
finally
  Obj.Free;           // runs no matter what
end;
```

**Semantics & parsing notes**

- ⚠️ `finally` does **not** swallow the exception - it runs, then the exception
  continues propagating unless the block itself raises/exits. Distinguish from
  `except`. An exception raised in the `finally` part replaces the one
  that was propagating: the first object is destroyed and the new one goes
  on (18.3.2).
- *What runs the `finally` part, and in what order* (dcc64 37.0,
  2026-11-29): leaving the guarded part by `Exit`, `Break`, `Continue`, an
  exception, or by falling off its end runs the `finally` part; of nested
  `try` statements the innermost first. `Exit(V)` stores V in `Result`
  BEFORE the `finally` parts run, and a `finally` part may read and change
  it: with `Exit(1)` inside two nested `try .. finally`, the inner part
  reads `Result = 1`, `Inc(Result, 10)` there makes the outer part read 11
  and the function return 11. `Exit`, `Break` and `Continue` are equally
  legal in an `except` part (the handled exception is destroyed first,
  18.3.2). `Halt` does not run a `finally` part: `try Halt(0); finally S;
  end` ends the program without running S (5.6.5).
- ⚠️ *No `Exit`, `Break` or `Continue` may leave a `finally` part:* each is
  `E2126 Cannot BREAK, CONTINUE or EXIT out of a FINALLY clause`, also when
  conditional (`finally if C then Exit; end`), also under a `with` whose
  target has no member of that name (`finally with TObject.Create do Exit;
  end`, dcc64 37.0, 2026-12-17) and also from a `try` nested
  inside the `finally` part (`finally try Exit; finally end; end`, `finally
  try Exit; except end; end`). Allowed: a `Break` of a loop that lies wholly
  inside the `finally` part, an `Exit` in an anonymous method written there
  or in a nested routine called from there, and all three in an `except`
  part. dcc64 37.0, 2026-10-30.
  ⚠️ *When the row is said* (dcc64 37.0, 2026-12-20, 2026-12-21). E2126
  is found on the code a body makes, where the body ends - one of the
  routine-end messages of 1.3.6:
  - *not once the compile has counted an error.* An error earlier in the
    text - in a routine above (`Zork;`), or in the same body, after the
    `try` too (`try .. finally Exit; end; G := 'x';` is the E2010 alone)
    - silences it, and of two bodies that each hold one the second says
    none. The errors found as the text is read - E2097, E2145, E2127,
    E2074, E2081 - are said after it all the same;
  - *in the one body that reports, a row for each LINE.* The row stands
    on the line of the `Exit` / `Break` / `Continue` and has no column:
    two on one line are one row however far apart they stand - in two
    `try` statements or in one `finally` part -, two on two lines of the
    body are two rows, of one `finally` part too;
  - *not in code the compiler removes.* `if False then try .. finally
    Exit; end`, the body of a `while False` or of a `for` over an empty
    constant range, and a `try` whose guarded part is empty or folds to
    nothing - `try finally Exit; end`, `try ; finally ...`, `try begin
    end; finally ...`, `try if False then G := 1; finally Exit; end` -
    compile clean. The statements after an `Exit` are not removed
    (`Exit; try G := 1; finally Exit; end;` is E2126). That is the
    compiler's behaviour; the rule itself has no such exception.
  "Leaving" is lexical: the search for the loop (Break, Continue) or the
  routine (Exit) passes the `finally` part; it ends at a routine - an
  anonymous method is one (17.2.1). Without a loop at all a `Break` there is E2097 instead
  (5.6). dcc64 37.0, 2026-11-21.
- `goto` into or out of a `try` statement is E2127, reported at the label
  (see 5.6.4; dcc64 37.0, 2026-10-30): `E2127 'GOTO
  L1' leads into or out of TRY statement, FOR-IN statement whose enumerator
  has destructor, or a block containing local variable` - the goto named,
  at the label's line. "Into or out of" is per PART: a goto and its label in
  the same guarded part (`try goto L3; L3: ; finally end`) compile; a goto
  in the guarded part to a label after the statement, or one in front of
  the try to a label in its guarded part, do not.
- *AST:* `TryFinallyStmt { body, finallyBody }`.

---

## 18.3 `raise`

### 18.3.1 Raising and re-raising

| | |
|---|---|
| **Introduced** | Delphi 1 (1995) |
| **Deprecated** | - |
| **Status** | ✅ Current |

`raise E` throws an exception object; a **bare** `raise` inside a handler
re-raises the current exception.

**Grammar** - `RaiseStmt`, in the chapter grammar umbrella.

**Example**

```pascal
raise EMyError.Create('boom');     // raise new
// inside an except handler:
raise;                              // re-raise current (preserves stack/origin)
raise E at ReturnAddress;           // raise at a specific address
```

**Semantics & parsing notes**

- ⚠️ *Bare `raise`* is only valid **inside an exception handler** - it re-throws the
  in-flight exception, preserving its original stack trace. Outside a handler it is
  an error: `E2145 Re-raising an exception only allowed in exception handler`.
- ⚠️ *"Inside a handler" is lexical:* a bare `raise` is legal when, going
  outward from it, the first boundary met is an `except` part - its
  `on … do` statements, its `else` branch or its catch-all list. The
  boundaries are each part of a `try` statement (the guarded part, a
  `finally` part, an `except` part) and the body of a named routine, from
  wherever it is called. The body of an anonymous method is none - unless
  the literal declares a routine: then its whole body is a boundary as a
  routine's is, for the literals written inside it too (`var`, `const` and
  `type` sections do not make it one). dcc64 37.0, 2026-10-29.

  ```pascal
  try except try finally raise; end; end;   // E2145 - first: `finally`
  try finally try except raise; end; end;   // legal - first: `except`
  try except try raise; except end; end;    // E2145 - first: guarded part
  try try except raise; end; finally end;   // legal
  try except G := procedure begin raise; end; end;                 // legal
  try except G := procedure var V: Integer; begin raise; end; end; // legal
  try except G := procedure
    procedure N; begin raise; end;                                 // E2145
  begin N; raise; end; end;                                        // E2145
  try except G := procedure
    procedure N; begin end;
  begin G := procedure begin raise; end; end; end;                 // E2145
  try except G := procedure
    procedure N; begin end;
  begin try N; except raise; end; end; end;                        // legal
  ```
- `raise` **transfers ownership** of the exception object to the RTL - do not free
  the raised instance; who destroys it, and when, is 18.3.2.
- ⚠️ *The raised expression must be a class INSTANCE:* `raise 5`, an
  interface, a record, a class reference (the common slip `raise Exception;`)
  and `raise nil` are each `E2021 Class type required`; any object is
  accepted, a `TObject` variable or `raise TObject.Create` included (18.4.1).
- `at Address` overrides the reported raise location (diagnostics). The
  address must be of a pointer type (`at 5` is `E2017 Pointer type
  required`; `at P`, `at @P`, `at ReturnAddress` compile). `at` is a clause
  word only after an exception expression: in `raise at P;` it is read as the
  operand, an identifier (`E2003 Undeclared identifier: 'at'`); where `at`
  names a variable, `P` is a stray operand - `E2066 Missing operator or
  semicolon` (chapter 05's missing-separator rule) - and `raise at at P`
  compiles (dcc64 37.0, 2026-11-20).
- *AST:* `RaiseStmt { exception?, atAddr? }` (no `exception` ⇒ re-raise).

### 18.3.2 Exception object ownership

| | |
|---|---|
| **Introduced** | Delphi 1 (1995) |
| **Deprecated** | - |
| **Status** | ✅ Current |

From `raise` on, the exception object belongs to the run-time library; the
way the handler is left decides when it is destroyed.

**Example**

```pascal
try
  DoRisky;
except
  on E: EMyError do
  begin
    Log(E.Message);
    raise;                       // the same object goes on, not destroyed
  end;
  on E: Exception do
    raise EWrapped.Create('x');  // E is destroyed, the new object goes on
end;
```

**Semantics & parsing notes**

- *How the handler is left decides* (dcc64 37.0, 2026-11-29). The rule is
  the same for all three forms of the except part - an `on` handler, the
  catch-all statement list and the `else` part:
  - *Normally* (the handler's statement ends): the object is destroyed,
    then the statement after the `try` runs.
  - *By a bare `raise`:* the object is passed on undestroyed; the next
    handler receives the same object and it is destroyed when that one ends.
  - *By raising another object* (`raise EOther.Create(..)`): the handled
    object is destroyed first, then the new exception propagates. Nothing
    links the two - the new object's `InnerException` is nil (18.5.1).
  - *By `Exit`, `Break` or `Continue`:* the object is destroyed, then the
    jump is made.
- *`raise E` of the object being handled is an error of the program the
  compiler accepts:* `on E: EMyError do raise E;` compiles with no
  diagnostic. The handler is left by a raise that is not the bare one, so
  the object is destroyed - and the same, now freed, object propagates: the
  outer handler reads freed memory (an empty `Message`, then runtime error
  216 at its second destruction). Write the bare `raise`.
- *Keeping the object:* `AcquireExceptionObject` (System) returns the
  object being handled and detaches it - the handler's end no longer
  destroys it, `ExceptObject` is nil from then on, and the caller owns the
  object and must free it. It is the one way an exception object outlives
  its handler; a reference kept any other way - a variable assigned from
  `E`, an anonymous method that captured `E` (18.1.2) - dangles.
- *In a `finally` part* an exception raised while another is propagating
  replaces it: the first object is destroyed before the new one reaches a
  handler (18.2.1).
- *AST:* no syntax of its own; the forms are `RaiseStmt` (18.3.1).

---

## 18.4 Exception hierarchy

### 18.4.1 The `Exception` base class

| | |
|---|---|
| **Introduced** | Delphi 1 |
| **Deprecated** | - |
| **Status** | ✅ Current |

Any object can be raised and any class can be an `on` type (`E2021`
otherwise, 18.1.2 and 18.3.1). `Exception` (System.SysUtils) is the
conventional root: the RTL converts hardware and operating-system faults to
its descendants, and only its descendants carry `Message` and
`InnerException`; `on E: Exception` catches the broadest meaningful set.

**Semantics & parsing notes**

- A language-contract class (like `TObject`): the `on` filter type is normally an
  `Exception` descendant. An object of another class is raised and caught
  like any other, by a handler of its own class: `raise TObject.Create` compiles, is not caught by
  `on E: Exception`, and is caught by `on E: TObject` and by the except
  part's `else` (dcc64 37.0, 2026-10-30).
- *Not parsing* - a convention for the types of `on … do` handlers.

---

## 18.5 Nested & inner exceptions

### 18.5.1 Inner-exception chaining

| | |
|---|---|
| **Introduced** | Delphi 2009 |
| **Deprecated** | - |
| **Status** | ✅ Current |

A plain `raise` of a new exception inside a handler REPLACES the handled one:
the original is destroyed and nothing links the two (18.3.2). Chaining is an
RTL service: raised through `Exception.RaiseOuterException` /
`ThrowOuterException`, the new exception keeps the original as its **inner
exception** (`Exception.InnerException`).

**Example**

```pascal
try
  LowLevel;
except
  Exception.RaiseOuterException(EHighLevel.Create('wrapped'));
end;
```

**Semantics & parsing notes**

- *The language's part is the replacing* (18.3.2): the compiler only
  checks, lexically, that a bare `raise` stands in a handler (E2145,
  18.3.1). A plain `raise EOther.Create('second')` in a handler leaves
  `InnerException = nil` on the new object (dcc64 37.0, 2026-11-29).
- *The rest is the library's,* reached by ordinary calls and member
  access: the per-thread list of the exceptions being handled, by which a
  nested `try` and a bare `raise` find the current one; the chain itself -
  `InnerException` is the exception before, `BaseException` the FIRST one
  of the chain (the same object while the chain has one link, another from
  two on); and `Exception.ToString`, which joins the messages of the whole
  chain, outermost first, one a line (dcc32 37.0).
- *AST:* not new syntax - `BaseException`/`ToString` are RTL members reached
  through ordinary member access on an `Exception`-typed expression.

### 18.5.2 Intercepting a raise: `Exception.RaisingException`

| | |
|---|---|
| **Introduced** | Delphi 2009 (alongside inner-exception chaining) |
| **Deprecated** | - |
| **Status** | ✅ Current |

`Exception.RaisingException(P: PExceptionRecord)` is a virtual method of
the library's `Exception` class, called on the object after it is
constructed and before the search for a handler starts.

**Semantics & parsing notes**

- No syntax and no compiler rule: `raise` hands the object to the run-time
  library (18.3.2), and what the library then does for an `Exception` -
  this call, and in its base implementation the inner-exception link of
  18.5.1, which an override that does not call `inherited` leaves unset -
  is the library's. A constructor does not call it; a `raise` does, before
  any handler runs (dcc32 37.0).

---

## 18.6 Exceptions during construction & destruction

### 18.6.1 A failing `Create` still runs `Destroy` (and the pseudo-hooks)

| | |
|---|---|
| **Introduced** | Delphi 1 |
| **Deprecated** | - |
| **Status** | ✅ Current |

A constructor call that creates an instance is guarded by the compiler: if
an exception leaves the constructor, the destructor `Destroy` is called on
the **partially initialized** instance and the exception then goes on. The
guard covers `AfterConstruction` too: if it raises, `BeforeDestruction`
and `Destroy` still run.

**Example**

```pascal
constructor TObjectWithList.Create(Value: Integer);
begin
  if Value < 0 then
    raise Exception.Create('Negative value not allowed');  // FStringList never set
  FStringList := TStringList.Create;
end;

destructor TObjectWithList.Destroy;
begin
  FStringList.Free;                  // reached with FStringList = nil, too:
                                     // Free checks for nil (11.3.2)
  inherited;
end;
```

**Semantics & parsing notes**

- *`Destroy` runs on an instance whose constructor did not finish:* the
  fields the constructor had assigned are set, the others still hold what
  the allocation gave them - nil (a constructor that sets one field,
  raises, and would have set a second: the destructor is entered with the
  first set and the second unset). A destructor therefore cannot assume
  that the constructor ran to its end. dcc32 37.0.
- *The assignment never completes:* in `Obj := TFoo.Create` with a
  constructor that raises, `Obj` is not assigned and the instance is
  already destroyed - there is nothing for the caller to free. Hence the
  idiom of 20.2.1 creates the object before the `try`, not inside it.
- ⚠️ *`AfterConstruction` and `BeforeDestruction`* (virtual methods of
  `TObject`, called after the outermost constructor and before the
  outermost destructor) are inside the same guard:
  when an override of `AfterConstruction` raises, `BeforeDestruction` and
  `Destroy` both run on the object and the exception then leaves the
  constructor call. dcc32 37.0.
- The call of `Destroy` is not written at the call site and is no part of
  the constructor's body: it belongs to the constructor CALL.
- *AST:* not new syntax - no parser impact; this is a runtime/codegen guarantee
  attached to every constructor call.
