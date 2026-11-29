# 05 — Statements & Control Flow

Statements are the executable units inside a routine body, between `begin` and
`end`. This chapter is the **exemplar** for the whole reference: it shows the
parser-oriented per-feature template (see
[README](README.md#per-feature-template)). Shared non-terminals
(`Expression`, `Designator`, `Ident`, `ConstExpr`, `TypeRef`…) are defined in
[Appendix B](B-lexical-grammar.md) and referenced by name here.

> Related: expressions & operators → [04](04-expressions-operators.md);
> `try`/`raise` → [18-exceptions.md](18-exceptions.md).

## Chapter grammar umbrella

```ebnf
Statement           = [ LabelId ":" ] ( SimpleStatement | StructuredStatement ) ;
StatementList       = Statement { ";" Statement } ;

SimpleStatement     = Assignment | CallStatement | GotoStmt | (* empty *) ;
StructuredStatement = CompoundStmt | IfStmt | CaseStmt
                    | ForStmt | ForInStmt | WhileStmt | RepeatStmt
                    | WithStmt | TryStmt | RaiseStmt     (* TryStmt/RaiseStmt → ch.18 *)
                    | AsmStmt ;                          (* inline assembly → ch.06 §6.10 *)
```

> **Parser note:** the `;` is a statement **separator**, not a terminator, so an
> *empty statement* is legal (e.g. a `;` right before `end`). The AST builder
> should silently drop empty statements.

- ⚠️ *A missing separator is `E2066` or `E2029` by the token that follows.*
  Where a statement - or an operand inside `( )` or an argument list - is
  complete and neither `;`, `)` nor an operator follows, dcc reports `E2066
  Missing operator or semicolon` when the next token is a literal (number,
  string, `#13`), `nil`, `(` or one of `begin`, `if`, `for`, `while`,
  `repeat`, `case`, `with`, `raise`, `goto` - or an identifier, but only
  outside parentheses: `G := 1 G := 2`, `Foo Bar`, `G := 1 (2)`, `S := 'a'
  'b'`, `G := (1 2)`, `Writeln(1 2)`, `Foo(1, 2 nil)`, `G := 1 begin end`
  are E2066, while `Foo(1, G M4)`, `Foo(1, &4M4)` and `G := (1 G)` are
  `E2029 ')' expected but identifier 'M4' found`. Any other token is `E2029
  X expected but Y found`: `G := 1 )`, `G := 1 @G`, `G := 1 not G` ('IN'
  expected), `G := 1 var`, `G := 1 try`, `G := 1 inherited`, `G := 1 do`
  ('END' expected).
  One position is reported once (`G := (1 2)` misses `)` and `;` at the same
  `2`: one E2066). An undeclared identifier ends dcc's reading of its
  statement: `G := Zork G` and `Zork G` are the E2003 alone, while `G := 1
  Zork` is the E2066 alone. dcc64 37.0, 2026-11-20 (local/probe-park/sa2-stmt
  S1-S42, A1-A20).

---

## 5.1 Simple statements

### 5.1.1 Assignment statement (`:=`)

| | |
|---|---|
| **Introduced** | Pascal (pre-1995) |
| **Deprecated** | — |
| **Status** | ✅ Current |

Assigns the value of an expression to a variable, field, property, or
dereferenced pointer.

**Grammar**

```ebnf
Assignment = Designator ":=" Expression ;
```

**Example**

```pascal
X := 42;
Edit1.Text := 'Hello';
PNode^.Value := 1;
```

**Semantics & parsing notes**

- *No compound assignment:* Object Pascal has **no** `+=`, `-=`, `++`, etc. `:=`
  is the only assignment operator. Do not add those to the grammar.
- *LHS class:* the `Designator` must be assignable — a variable, `var`/`out`
  parameter, field, indexed/array element, dereference, or a **property with a
  write specifier**. Assigning to a read-only property is a semantic error.
- *Property dispatch:* if the LHS resolves to a property, lower to the setter
  call/field-store named by its `write` clause — the AST should record that the
  target is a property so later passes can expand it.
- ⚠️ *This "assignable" class is NOT the same set that qualifies as a `var`-parameter
  argument*: a property with a `write` specifier is a valid `:=` LHS but is
  `E2197` as a `var` argument. The rule and its probe live in 6.2.2; do not
  reuse one "assignable designator" check for both contexts.
- *Type rule:* RHS must be assignment-compatible with the LHS type (implicit
  conversions per ch.04; otherwise error, `E2010`). The relation, measured,
  is 2.6.1's: the conversion a lone value parameter of a routine that is
  not overloaded takes, the value's own rules (literals, constants, a
  called function, `@X`) on top - `Result :=`, a function's name, a `for`
  counter's bounds and a `for-in` variable alike.
- *AST:* `Assign { target: Designator, value: Expression }`.

### 5.1.2 Procedure / method call statement

| | |
|---|---|
| **Introduced** | Pascal (pre-1995) |
| **Deprecated** | — |
| **Status** | ✅ Current |

Invokes a procedure, function (discarding the result), or method as a statement.

**Grammar**

```ebnf
CallStatement = Designator [ "(" [ ActualParams ] ")" ] ;
ActualParams  = Expression { "," Expression } ;
```

**Example**

```pascal
DoWork(Input, 10);
Application.Run;        // zero-arg: parentheses optional
Obj.Method;
```

**Semantics & parsing notes**

- ⚠️ *Key ambiguity — call vs. reference:* because a zero-arg call needs **no
  parentheses**, a bare `Designator` that names a routine is **ambiguous**
  between *calling* it and *referencing it as a procedural value*. Resolution is
  **context-sensitive**: in a context expecting a procedural/method-pointer type
  (assignment to a `procedure of object` var, `@`-free event hookup) it is a
  *reference*; otherwise it is a *call*. The parser must defer this to semantic
  analysis with the operand type known.
- *`@` operator:* `@Foo` / `Foo` distinctions interact with the typed-`@` mode
  `{$T}` / `{$TYPEDADDRESS}` (under `{$T+}`, `PB := @I` with `PB: ^Byte`, `I:
  Integer` is `E2008 Incompatible types`) - note for ch.04. dcc64 37.0,
  2026-10-30 (spec audit g3, local/probe-park/spec-audit/g3 TypedAt.dpr).
- *AST:* `Call { callee, args[] }` used in statement position
  (`ExprStmt`). Record whether parentheses were present (empty arg list vs.
  no arg list) — relevant for the reference-vs-call decision.

---

## 5.2 Compound & structured statements

### 5.2.1 The `begin … end` block

| | |
|---|---|
| **Introduced** | Pascal (pre-1995) |
| **Deprecated** | — |
| **Status** | ✅ Current |

Groups several statements into one, wherever a single statement is expected.

**Grammar**

```ebnf
CompoundStmt = "begin" [ StatementList ] "end" ;
```

**Example**

```pascal
begin
  Prepare;
  Execute;
end;
```

**Semantics & parsing notes**

- *Scope:* a compound statement declares nothing by itself, but it IS the scope
  of the **inline `var`/`const` declarations** (10.3+) written in it: such a
  name is visible from its declaration to the compound's `end` and no further -
  used after the block it is E2003 (undeclared); two sibling blocks may each
  declare the same name; a nested block may not redeclare a name an enclosing
  block of the routine declared (E2004) (see also 5.5.1; dcc64 37.0, probed
  2026-09-26). The full rule - what a body holds and what an inline
  declaration may hide - is 3.1.3's; this is its statement-side summary.
- *Finalization:* a managed inline variable is finalized at the end of its
  block. So is the temporary holding a call statement's DISCARDED managed
  result (`S;` for a function returning a string, an interface, a dynamic array
  or a record with managed fields): at the end of the statement list the call
  stands in - a routine's own block: its epilogue; as the body of an `if`, a
  loop, a `case` branch, a `with` or an exception handler, at the end of that
  statement. A `begin`/`end` around such a call therefore moves the
  finalization up to the call; around any other statement it changes nothing in
  the code (dcc64 37.0, probed 2026-09-26: a runtime destructor trace, and
  byte-identical `.dcu` files for every other shape).
- *Empty body:* `begin end` is legal.
- *AST:* `Block { statements[] }`.

---

## 5.3 Conditional statements

### 5.3.1 `if … then … else` (statement)

| | |
|---|---|
| **Introduced** | Pascal (pre-1995) |
| **Deprecated** | — |
| **Status** | ✅ Current |

Executes a branch based on a Boolean expression.

**Grammar**

```ebnf
IfStmt = "if" Expression "then" Statement [ "else" Statement ] ;
```

**Example**

```pascal
if Score >= 50 then
  ShowMessage('Pass')
else
  ShowMessage('Fail');
```

**Semantics & parsing notes**

- ⚠️ *Dangling `else`:* the grammar is ambiguous; resolve with the standard rule —
  an `else` binds to the **nearest** preceding `if` that has no `else`.
  The rule holds where a `case` or an `except` part could take the `else` too:
  in `case X of 1: if A then B else C end` and in `except on E: T do if A then
  B else C end` the `else` is the `if`'s - C runs for X = 1 when A is False,
  resp. for an exception of type T - and a second `else` goes on to the case or
  the except part; after a `;` (`1: if A then B; else C`) it is theirs (dcc64
  37.0, probed 2026-09-26 at run time and by wrapping each branch in
  `begin`/`end`: byte-identical `.dcu`).
- ⚠️ *No `;` before `else`:* a semicolon after the `then`-branch terminates the
  `if` statement, leaving `else` orphaned → syntax error. The parser must treat a
  `;` immediately before `else` as an error (common mistake worth a clear
  diagnostic).
- *Type rule:* the condition must be `Boolean` (Object Pascal does not coerce
  integers to Boolean here): `E2012 Type of expression must be BOOLEAN`. The
  same rule holds for `while`, `until` and an inline `if`'s condition; what is
  accepted besides Boolean (any `ByteBool`/`WordBool`/`LongBool`, a
  `Variant`, a record with `Implicit` to Boolean) is stated once in 2.1.1 /
  2.2.2. dcc64 37.0, 2026-10-30 (spec audit g3, local/probe-park/spec-audit/g3
  CondTy.dpr).
- *AST:* `IfStmt { cond, thenStmt, elseStmt? }`. Distinct node from the inline-`if`
  *expression* (5.4.1).

### 5.3.2 `case … of`

| | |
|---|---|
| **Introduced** | Pascal (pre-1995) |
| **Deprecated** | — |
| **Status** | ✅ Current |

Selects one branch by matching an ordinal selector against constant labels/ranges.

**Grammar**

```ebnf
CaseStmt     = "case" Expression "of"
                 CaseSelector { ";" CaseSelector } [ ";" ]
                 [ "else" StatementList [ ";" ] ]
               "end" ;
CaseSelector = CaseLabels ":" Statement ;
CaseLabels   = CaseLabel { "," CaseLabel } ;
CaseLabel    = ConstExpr [ ".." ConstExpr ] ;
```

**Example**

```pascal
case KeyChar of
  'a'..'z', 'A'..'Z': HandleLetter;
  '0'..'9':           HandleDigit;
else
  HandleOther;
end;
```

**Semantics & parsing notes**

- ⚠️ *Selector type:* must be an **ordinal** type (integer, `Char`, enumerated,
  `Boolean`). **Strings and floats are NOT allowed** — do not parse string case
  labels (unlike C#/Pascal dialects that allow them). Enforce in semantic check.
  A string or real selector is `E2001 Ordinal type required`; a `Variant`
  selector is accepted (2.1.1's position table) and matches `V := '2'`
  against the label `2` at run time.
- *Labels:* each `CaseLabel` must be a **compile-time constant** (or constant
  range `a..b`); ranges and label sets must not overlap and must fit the selector
  type. Overlap is a compile error. The codes (dcc64 37.0):
  - a repeated value or an overlapping range (`1: ; 1:` or `1..5: ; 3..7:`)
    is `E2030 Duplicate case label`;
  - a reversed range `5..1` is `E2011 Low bound exceeds high bound`;
  - a typed constant (`const TC: Integer = 3`) is `E2026 Constant expression
    expected`;
  - a label of another type is `E2010` (`case E of 1:` over an enumeration:
    `'TE' and 'Integer'`; `case C of 'ab':` over a Char: `'Char' and
    'string'`);
  - a label outside the selector's range is `E1012 Constant expression
    violates subrange bounds` (`case B of 300:` over a Byte, `case W of -1:`
    over a Word) - an ERROR, except over an `Int64` / `UInt64` selector,
    where a label beyond 32 bits is only `W1012` (next bullet).
- ⚠️ *A 64-bit selector is compared on its low 32 bits only.* `case I64 of
  5000000000: ...` warns `W1012 Constant expression violates subrange
  bounds`, and at run time the label matches both `I64 = 5000000000` and
  `I64 = 705032704` (its low 32 bits); `case I64 of 3:` matches `I64 =
  4294967299`. A Cardinal selector with a label `4000000000` is exact and
  silent. Same on dcc32. A constant folder must truncate the selector and
  the labels to 32 bits for an Int64 / UInt64 case, not compare full values.
  dcc64 / dcc32 37.0, 2026-10-30 (spec audit g3,
  local/probe-park/spec-audit/g3 CaseLbl.dpr, CaseI64.dpr, CaseI64b.dpr).
- ⚠️ *A label against the selector, in full* (dcc64 / dcc32 37.0, 2026-11-28 (PasTree local/warnings/probe-b4
  litcase, litcaser, x18). A label is judged as the same constant assigned
  to the selector's type is (2.6.1: E1012 or W1012 by the constant's size
  and the selector's host), with two differences. Over a selector of a
  64-bit host - Int64, UInt64, a `0..5000000000` - the label is checked
  against INTEGER, never the selector: one outside -2147483648 ..
  2147483647 is `W1012`, a negative label over a UInt64 says nothing, and
  nothing is an error. And `W1018 Case label outside of range of case
  expression` is added where the selector is a SUBRANGE: beside the E1012
  of a label outside it (`case R of 20:` for `1..10`, `case ES of e3:`
  for an enumeration's `e1..e2`, `5..20:` alike - not over a whole Byte
  or ShortInt, which is the E1012 alone), and beside the W1012 of a 64-bit
  label over a subrange of a 4-byte host when the label cut to 32 bits
  lies outside it (`case XG of 9223372036854775807:` for a
  `0..3000000000`: its low 32 bits are 4294967295; `4294967296` cuts to
  0 and is the W1012 alone). Both rows stand at the token after the label.
- *`else` vs `otherwise`:* the standard keyword is `else`; some dialects accept
  `otherwise` — Delphi uses `else`.
- ⚠️ *case-`else` vs `if`-`else`:* an `else` right after a branch whose
  statement is an `if` without `else` is that `if`'s (5.3.1); the case gets
  one only after a `;` or after the `if`'s own `else` branch. A nested `case`
  takes the `else` before the outer one does.
- *AST:* `CaseStmt { selector, branches: [ { labels[], body } ], elseBranch? }`.
  Keep label ranges as `{ lo, hi }` pairs.

---

## 5.4 Conditional expressions

### 5.4.1 Inline `if` expression (ternary operator)

| | |
|---|---|
| **Introduced** | 13.0 Florence (2025) |
| **Deprecated** | — |
| **Status** | ✅ Current |

An **expression** that yields one of two values based on a condition — the
Object Pascal equivalent of `?:`.

**Grammar**

```ebnf
InlineIfExpr = "if" Expression "then" Expression "else" Expression ;
```

**Example**

```pascal
var Max := if A > B then A else B;
Caption := if Connected then 'Online' else 'Offline';
```

**Semantics & parsing notes**

- ⚠️ *Statement vs. expression:* the leading token `if` is shared with the
  `if`-*statement* (5.3.1). Disambiguate by **parse context** — in an expression
  position (RHS of `:=`, actual parameter, etc.) parse `InlineIfExpr`; in
  statement position parse `IfStmt`.
- *Mandatory `else`:* unlike the statement form, `else` is **required** (an
  expression must always produce a value) → no dangling-`else` problem here.
- *Condition:* the `if`-statement's rule (5.3.1): `I := if I then 1 else 2`
  with an Integer `I`, or a string condition, is `E2012 Type of expression
  must be BOOLEAN`; a `ByteBool`, a `Variant`, a parameterless `reference to
  function: Boolean` (called) and a record with an `Implicit` to Boolean are
  accepted. dcc64 37.0, 2026-11-20 (local/probe-park/sa-decl IF1.dpr; spec
  audit g3 CondTy.dpr line 10).
- *Type rule:* the branches must meet in a common type by the concrete rules
  below - NOT merely be assignable to one: both `1` and `2.5` are assignable
  to Double, yet `D := if C then 1 else 2.5` is `E2010 Incompatible types:
  'Integer' and 'Double'` and `D := if C then 2.5 else 1` `E2010 ... 'Double'
  and 'Integer'` - the refusal is symmetric and the Double target does not
  help; the same for variables (`if C then I else D`, `if C then D else I`)
  and for an integer with a Char or string (`if C then 1 else 'x'`, `if C
  then Ch else 1`). dcc64 37.0, 2026-10-31 (PasTree audit E1-42,
  local/probe-park/specfu/E1-42 E5.dpr). The common type is the type of the
  whole expression. What it is (dcc32 / dcc64 37.0, probed 2026-10-12
  through `var X := if ...`): one type stays itself, a distinct one too (`if C then MI else
  MI` is `TMyI`); integers meet in the narrowest type covering both, a
  constant adapting as in 4.2.1 - `if C then B else W` Word, `B else Sh`
  SmallInt, `C else I` and `C else Sh` Int64, `1 else C` Cardinal, `1 else
  I64` Int64, `I64 else U64` UInt64, `MW else W` Word; two reals Extended
  (`Sg else D`), Currency on dcc64 with a Currency value (`Cu else D`);
  text string when a side is string, Char or a literal (`'a' else 'bc'`, `A
  else 'x'`, `'x' else A` - the literal does NOT take the AnsiString's type
  here, unlike `+`), except that a Char value with a one-character literal
  stays Char (`Ch else 'x'`; `Ch else 'xy'` is string), and WideString
  beside WideString (`A else WS`); `nil` takes the other branch (`nil else
  Ob2` TO2, `Ob1 else nil` TO1, `nil else nil` Pointer); two classes the
  ancestor, in either order (`Ob2 else Ob1` and `Ob1 else Ob2` are TO1), and
  two neither descending from the other their nearest common ancestor
  (`C1 else C2` of two TB descendants TB, a TB grandchild with a TB child
  TB, unrelated classes TObject; dcc64 37.0, 2026-11-13); a
  set constructor the other branch's set type (`St else [e1]` TES). An
  integer THEN branch with a real ELSE branch is `E2010` (`if C then 1 else
  2.5`), and so is a Currency branch with an integer one; with two VARIABLES
  an Integer and a Double are `E2010` in either order (`if B then I else D`,
  `if B then D else I`, assigned or inferred; dcc64 37.0, 2026-11-13).
- *Evaluation:* short-circuit — only the selected branch is evaluated (contrast
  with the `IfThen` RTL functions, which evaluate both arguments).
- ⚠️ *Extent and precedence* (dcc64 37.0, probed 2026-09-26 - the grammar
  above is exactly what dcc does): the inline `if` is a **Factor** - it may
  stand as any operand (`X := 1 + if C then 10 else 20` compiles, `-if C then
  1 else 2` too) - and each of its three parts is a full `Expression`, so the
  `else` branch runs to the end of the enclosing expression: `if C then 1
  else 2 + 3` is `if C then 1 else (2 + 3)` (C true gives 1, not 4), `100 -
  if C then 10 else 20 - 5` is `100 - (if C then 10 else (20 - 5))`, `-if C
  then 1 else 2 + 3` is `-(if C then 1 else (2 + 3))`, and a relational
  operator is taken too: `B := if C then 1 else 2 = 2` is `E2010 'Integer'
  and 'Boolean'` (the `else` branch is `2 = 2`). Only parentheses end it
  early: `(if C then 1 else 2) + 3`. Nested forms need none: `if C1 then if
  C2 then 1 else 2 else 3`, `if C1 then 1 else if C2 then 2 else 3`.
- ⚠️ *Not a constant expression:* `const K = if True then 1 else 2;` is
  `E2026 Constant expression expected`.
- ⚠️ *No target type reaches the branches:* with `A: TArray<Integer>`, `A :=
  if C then [1] else [2]` is `E2010` (the constructors read as sets), and so
  is `A := if C then A + [X] else A`; array-valued branches without a
  constructor work (`if C then A else A2`, `if C then A + A2 else A2`).
- *AST:* `InlineIf { cond, thenExpr, elseExpr }`.

---

## 5.5 Loops

### 5.5.1 `for … to` / `downto`

| | |
|---|---|
| **Introduced** | Pascal (pre-1995) · inline `var` counter 10.3 |
| **Deprecated** | — |
| **Status** | ✅ Current |

Counted loop over an ordinal range.

**Grammar**

```ebnf
ForStmt = "for" ( "var" Ident [ ":" TypeRef ] | Designator ) ":=" Expression
          ( "to" | "downto" ) Expression "do" Statement ;
```

(A designator other than a plain name is accepted by the grammar and
rejected semantically - see *What may be the counter* below.)

**Example**

```pascal
for I := 1 to 10 do
  Sum := Sum + I;

for var J := High(A) downto Low(A) do   // inline counter, 10.3+
  Process(A[J]);
```

**Semantics & parsing notes**

- *Counter type:* must be an **ordinal** type. With inline `var` (10.3+) the type
  is **inferred** from BOTH bounds; an explicit `: TypeRef` is allowed.
  Integer bounds meet as the operands of `+` do (4.2.1): at least Integer,
  a constant bound taking the other bound's type when it fits, a 32-bit
  signed / unsigned mix Int64 - `B to B`, `B to W`, `Sh to B`, `2 to 9`,
  `B to 10` are Integer; `C to C` and `0 to C` Cardinal; `C to I`, `I to C`,
  `-1 to C`, `0 to I64`, `0 to 5000000000` Int64; `U64 to 0` UInt64; `0 to
  High(DynArr)` and `NI to 0` Int64 on dcc64 and Integer on dcc32; a distinct
  `MI to MI` (`type Integer`) Integer. A Char, enumeration or Boolean counter
  is its bounds' type (`Ch to 'z'` Char, `e0 to e2` the enumeration) - dcc32
  and dcc64 37.0, probed 2026-10-12.
- ⚠️ *What may be the counter* (dcc64 37.0): a local variable of the routine,
  or a VALUE parameter (`procedure P(N: Integer); begin for N := ...` compiles).
  dcc parses a full designator after `for` and rejects the wrong ones
  semantically, so `for R.F := ...` is not a syntax error:
  - `E1019 For loop control variable must be simple local variable` for a
    field (`R.F`, a method's own field `FI`), an array element (`A[0]`), a
    `var` parameter and an enclosing routine's local used from a nested
    routine;
  - `E2064 Left side cannot be assigned to` for a `const` parameter;
  - `E2032 For loop control variable must have ordinal type` for a real
    counter;
  - a unit/program-level variable is only `W1019` (same text) inside a
    routine, and silent as the counter of a loop in the main program block -
    the whole rule is *W1019* below.
  More shapes, same rule (local/probe-park/sa2-stmt F1.dpr, 2026-11-20):
  "local" means the INNERMOST routine, and an anonymous method is a routine
  of its own - an enclosing routine's local captured by a literal is
  `E1019`; `Result` and the routine's own locals and value parameters
  compile; `E1019` also for a class var (from a method or a class method),
  a `with` target's field (`with LR do for F := ...`), `P^`, `O.FI`, a
  typed constant, an `out` and an untyped `var` parameter; a
  program-qualified global (`for Prog.G := ...`) is the global, `W1019`.
  The bounds must be assignment-compatible with the counter: `for L := 0 to
  300` over a Byte `L` is `E1012` (over an Integer `to 3000000000` is only
  `W1012`, 2.6.1's rule; dcc64 37.0, 2026-11-21, local/probe-park/sa4-const
  P1), `for L := 0 to 'a'` over an Integer `E2010`. The same location rules hold for a `for ... in` element variable
  (5.5.2). dcc64 37.0, 2026-10-30 (spec audit g3,
  local/probe-park/spec-audit/g3 ForCtr.dpr).
- *Bounds evaluated once:* both bounds are computed **before** the first
  iteration and not re-evaluated — model this in lowering (don't re-emit the
  limit expression per iteration).
- ⚠️ *Counter is read-only in the body:* assigning to the loop variable inside the
  body is a compile error; its value **after** normal completion is undefined.
  Reading it after the loop warns `W1037 FOR-Loop variable 'I' may be
  undefined after loop` - but not when the loop body contains a `Break`
  (`for I := 0 to 3 do if I = 2 then Break; Writeln(I)` is silent). dcc64 37.0, 2026-10-30
  (spec audit g3, local/probe-park/spec-audit/g3 ForAfter.dpr). The whole
  rule - what silences it, where the row stands - is 5.8.6.
  - *What counts as a write* - each `E2081 Assignment to FOR-Loop variable
    'I'`: `I := ...`; `Inc(I)` / `Dec(I, 2)`, bare or `System.Inc(I)`; a
    nested `for I := ...` (`to` or `downto`) or `for I in ...` on the same
    counter; any argument of `Read` / `ReadLn` (`ReadLn(I)`, `Read(F, I)`,
    `ReadLn(C, I)`); the value argument of `Val(S, I, Code)`. The same holds
    for an inline `for var K` counter (`for var K := 0 to 9 do for K := 0 to
    1 do`). Passing the counter to a `var` or `out` parameter, to an untyped
    `var` one (`FillChar(I, 4, 0)`) or as `Val`'s `Code` is only `W1015
    FOR-Loop variable 'I' cannot be passed as var parameter`; `@I` is
    accepted. dcc reports a nested `downto` loop inside a `to` loop twice, on
    the same line; once is enough for a tool. dcc64 37.0, 2026-10-29 (PasTree
    audit E3-15, local/probe-m-b/e315 fc.dpr, fc2.dpr, fc3.dpr).
- ⚠️ *`W1019 For loop control variable must be simple local variable`* (id
  `FOR_VARIABLE`; dcc64 and dcc32 37.0, 2026-11-29, local/warnings/probe-b5
  f02, g02): the counter of a `for` or `for ... in` loop is a variable of the
  unit's or the program's own - declared in its interface, its
  implementation or the program's declaration part, named bare or through
  the unit's name (`for U.G := ...`) - and the loop stands where the
  variable is no local: in a routine, a method, a class method, a nested
  routine, an anonymous method (one written in the main block or in an
  initialization part too) and anywhere in a unit's `finalization` part. A
  loop written directly in a program's main block or in a unit's
  `initialization` part is silent: there the variable is the "local". The
  error cases stay errors whatever the setting: a variable of ANOTHER unit
  (`for OtherUnit.G`, or bare through `uses`) is `E1019` everywhere, the
  main block included, and so are a `threadvar` and a routine's variable
  declared `absolute` (over a global or over a local).
  The row stands at the token after the counter (the `:=` or `in`; its line
  when the heading is written over several), and the setting is read there:
  `for G {OFF} := {ON} 1 to 3` is silent, off around the name or around
  any later token is not.
- ⚠️ *`W1015 FOR-Loop variable '%s' cannot be passed as var parameter`* (id
  `FOR_LOOP_VAR_VARPAR`; probe-b5 f01, g01, h01, h02): inside the body of a
  `for` or `for ... in` loop its counter - a local, an inline `for var`
  counter, a W1019 global alike, of any ordinal type - is an argument for a
  `var`, `out` or untyped `var` parameter. ONE ROW PER ARGUMENT: `P2(I, I)`
  is two rows, `P3(I, J, K)` inside three nested loops three, `PVal(FV(I) +
  FV(I))` two. What counts:
  - every kind of callee: a routine, a method (`O.M(I)`, bare inside a
    method, through `with`), a class method, a constructor, an interface's
    method, `inherited M(I)`, a generic method with its type argument
    written or inferred, a value of a procedural, method or `reference to`
    type (a variable, a field, a property), a library routine
    (`InterlockedIncrement(I)`);
  - the compiler's own routines that take the variable by reference:
    `FillChar(I, ..)`, `Move(.., I, ..)` (the destination; the source is
    `const`), `Val(S, V, I)` (the code; the value `V` is E2081),
    `BlockRead(F, I, ..)`, the result count `BlockRead(F, B, N, I)` and
    `BlockWrite(F, B, N, I)`, `Initialize(I)` / `Finalize(I)`. Silent: the
    `Atomic*` intrinsics, `Str(I, S)`, `Insert` / `Delete` / `SetLength`
    (the counter is a value there), `Swap(I)`;
  - the counter in parentheses or in a value cast is the counter:
    `PV((I))`, `PV(Integer(I))`, `PU(Byte(I))`;
  - a counter of any ENCLOSING loop, from an inner loop's body and from an
    anonymous method written in the body.
  Silent: a `const`, `const [Ref]` or untyped `const` parameter, `@I` and
  `Addr(I)`, `PV(PInteger(@I)^)`, the counter after its loop, a loop's
  counter passed where the loop is not around the call. The name printed is
  the declaration's spelling. The row stands at the token after the
  argument (the `,` or `)`), and the setting is read there, per argument:
  `P2(I {OFF} , {ON} J)` reports J alone, `PV(I {OFF} ) {ON}` nothing.
  Among OVERLOADS the counter is no argument for a `var` / `out` parameter
  at all: `TryStrToInt(S, I)`, `TInterlocked.Increment(I)` are `E2250`
  (dcc64 prints the W1015 beside it, dcc32 not always).
- ⚠️ *`H2135 FOR or WHILE loop executes zero times - deleted`, the `for`
  half* (a hint: `{$HINTS}` alone; probe-b5 f03, g03): both bounds are
  constant expressions and the range is empty - `1 to 0`, `5 downto 6`, and
  every constant dcc folds: true constants (`K1 to K0`), operators (`K to K
  - 1`, `10 div 3 to 10 mod 3`, `1 shl 2 to 1 shl 1`), `SizeOf`, `Ord`,
  `Chr`, `Succ` / `Pred`, `Abs`, `Length` of a literal, `High` / `Low` of a
  type, casts (`Byte(1) to Byte(0)`, `TE(1) to TE(0)`), enumeration values
  (`ec to ea`), characters (`'b' to 'a'`), Booleans (`True to False`), for a
  counter of any ordinal type and for an inline one. `1 to 1` runs; a
  typed constant or a variable as a bound is no constant; `for X in []` is
  silent. It is said as the loop is READ, so also in code another fold
  removes (`if False then for I := 1 to 0`), in a generic routine, in a
  routine never called, in a nested zero loop (`for .. 1 to 0 do for .. 1
  to 0` is two rows), and after an earlier error of the unit. The row
  stands at the `do` (the token after the upper bound), and the setting is
  read there: `for I := 1 to 0 {OFF} do {ON}` is silent. The loop is
  removed: a variable named only in it is H2164's (3.3.1). The `while`
  half is 5.5.3's.
- ⚠️ *Scope of inline counter:* limited to **the loop statement** — an exception
  to the general to-end-of-enclosing-block rule of 03 §3.1.3. Sibling loops may
  reuse the same counter name; a resolver that declares the counter into the
  enclosing block scope produces false E2004 redeclarations (dcc-verified).
- *AST:* `ForStmt { counter, inlineDecl?, startExpr, limitExpr, dir: to|downto, body }`.

### 5.5.2 `for … in` (for-in loop)

| | |
|---|---|
| **Introduced** | 2005 · inline `var` element 10.3 |
| **Deprecated** | — |
| **Status** | ✅ Current |

Iterates over the elements of a collection.

**Grammar**

```ebnf
ForInStmt = "for" ( "var" Ident [ ":" TypeRef ] | Designator ) "in" Expression
            "do" Statement ;
```

**Example**

```pascal
for C in 'Pascal' do Write(C);
for var Item in MyList do Process(Item);
```

**Semantics & parsing notes**

- *Iterable resolution (the important bit):* the `in`-expression is valid if it is
  a string, static/dynamic array, or set - **or** a class, record or
  interface satisfying the **enumerator pattern**: it exposes `function
  GetEnumerator` returning a type with `function MoveNext: Boolean` and a
  `property Current`. The loop element type = the type of `Current`. The
  parser emits a `ForInStmt`; **semantic analysis** resolves `GetEnumerator`
  and the element type.
- ⚠️ *A helper's `GetEnumerator` counts for a class or a record only*
  (Delphi has no interface helpers):
  - a class helper's hides the class's own (15.3.3) - over `TList0` with its
    own Integer enumerator, `for var E in L do E.OnlyFoo` walks the helper's
    `TFoo`; a record helper serves a record that has none;
  - a string, an array or a set iterates natively and the helper is ignored:
    with a helper GetEnumerator on `string`, `TArray<Integer>` and `set of
    TEn`, the elements are still Char (`E.OnlyFoo` is `E2018`), Integer and
    TEn (`E2003 Undeclared identifier: 'OnlyFoo'`);
  - anything else is `E2430` even with a helper whose GetEnumerator fits:
    `Integer`, `Double`, an enum, a typed pointer - though the helper itself
    is active (`N.GetEnumerator.Current.OnlyFoo` compiles);
  - a record with BOTH its own GetEnumerator and a record helper's stops
    dcc64 with `F2084 Internal Error: AV00B366C3(009F0000)-R0000000C-0` -
    code that compiles never has one.
  dcc64 37.0, 2026-10-31 (PasTree audit E1-43,
  local/probe-park/specfu/E1-43 C1-C11).
- ⚠️ *The pattern is checked member by member, and stricter than "has these
  names"* (dcc64 37.0). Each failure is `E2431 for-in statement cannot
  operate on collection type 'X' because 'Y' does not contain a member for
  'M', or it is inaccessible`:
  - `Current` must be a PROPERTY: an enumerator with a function `Current`
    (and a `GetCurrent`), or a record with a FIELD `Current`, fails for
    `'Current'`;
  - `MoveNext` must be a function returning `Boolean`: one returning Integer
    fails for `'MoveNext'`, as does an enumerator without it;
  - ⚠️ the members must be PUBLIC, whatever the loop's position - NOT
    "accessible" in the ordinary 11.x sense: a `private`, `strict private` or
    `protected` `GetEnumerator` fails for `'GetEnumerator'` in the declaring
    unit too, and even in the class's own method (`for X in Self do`), while
    a direct `H.GetEnumerator` call of the protected one in the same unit
    compiles; a `private`
    `MoveNext` of the enumerator fails for `'MoveNext'`. A type with no
    `GetEnumerator` (`TObject`) fails the same way.
  What passes (dcc64 37.0, 2026-11-21, PasTree's local/probe-park/sa4-flow
  L1): a GetEnumerator inherited from a public ancestor method, one of an
  interface, an enumerator nested in the collection's class, a `MoveNext:
  LongBool` (a Boolean type, not Boolean itself), a generic class's nested
  enumerator, and the RTL's collections (TList<T>, TDictionary<K,V> and its
  Keys / Values, TStrings, TObjectList<T>, TCollection, TComponent,
  TQueue<T>, TEnumerable<T>, TJSONArray, `TRttiContext.GetTypes`). A record
  helper whose GetEnumerator returns a record nested in a class
  (`TBase.TEn`), over a record that has none, stops dcc64 with `F2084
  Internal Error: AV00E166C3(00CD0000)-R0000000C-0` at the `end.` after the
  loop.
  A collection that is no candidate at all - an `Integer`, `nil` (typed
  `Pointer`) - is `E2430 for-in statement cannot operate on collection type
  'Integer'`; a TYPE written as the collection (`for X in TArray<Integer>
  do`) is `E2029 '(' expected but 'DO' found`. Every scalar and pointer is
  such a non-candidate, named by its type: Char, Boolean, Variant, Double,
  an enumeration, `PChar` ('PWideChar'), `PInteger`, `Pointer`, `(nil)`
  (dcc64 37.0, 2026-11-20, local/probe-park/sa2-stmt C1.dpr). A `GetEnumerator` that is a
  PROCEDURE crashes dcc (`F2084 Internal Error: AV...`) - code that compiles
  never has one.
- *The element variable* follows the 5.5.1 counter's location rules (`E1019`
  for a field or a `var` parameter, `W1019` for a global in a routine) and is
  read-only in the body (`X := 5` and `Inc(X)` are `E2081`). `Current` need
  only be ASSIGNMENT-compatible with it: a Byte or Int64 variable over a
  `TArray<Integer>`, a `string` variable over a string's Chars and a Byte
  over a `set of Byte` all compile; a `string` over a `TArray<Integer>` is
  `E2010 Incompatible types: 'string' and 'Integer'`. A dereferenced pointer
  (`for X in P^`) is an ordinary collection expression. One exception to
  the assignment relation: a set of characters (`set of AnsiChar`, `set of
  Char`, `set of 'a'..'z'`, a `['a'..'c']` constructor) walks byte
  characters ANY character variable takes - `for C in S` of a Char or a
  WideChar over a `set of AnsiChar` and `for A in SC` of an AnsiChar over a
  `set of Char` compile (Data.DB's TField.IsValidChar walks its `set of
  AnsiChar` ValidChars with a Char), while the same Char over an `array of
  AnsiChar` or an AnsiString is `E2010 Incompatible types: 'Char' and
  'AnsiChar'` (dcc32 / dcc64 37.0, 2026-11-07, PasTree
  local/type-conv-2026-11/wide-mig/probe). dcc64 37.0,
  2026-10-30 (spec audit g3, local/probe-park/spec-audit/g3 ForInEn.dpr,
  ForInPriv.dpr, ForInPriv2.dpr, ForInPriv3.dpr, ForInVar.dpr, Flow.dpr).
- A string walks its character type (7.2.1): `Char` over `string`,
  `UnicodeString` and `WideString`, `AnsiChar` over `AnsiString`,
  `ShortString`, `string[N]` (named or inline), `RawByteString`, `UTF8String`
  and any `type AnsiString(cp)` (dcc32 / dcc64 37.0, 2026-10-12).
- *Element type of an untyped `for var E in` over a collection with no named
  type* (dcc64 37.0, 2026-10-07, read off `TypeInfo` of the element):
  - `[a, b]` with no range is an **open array constructor**: `['.pas', '.inc']`
    walks `string`, `['a', 'b']` `Char`, `['a', 'bc']` and `['bc', 'a']`
    `string`, `[1, 2]` and `[1, 2, 300]` `Integer`, `[1, 3000000000]` `Int64`,
    `[B]` over a Byte `Byte`, `[AList]` the list's class, `[True]` `Boolean`;
    `[B, W]` over a Byte and a Word an anonymous subrange (`:2`); `[1.5, 2]`
    is E2624 (no common element type);
  - a range makes it a **set constructor**, and the loop walks its base type:
    `['a'..'c']` `AnsiChar` (a set of Char is a set of AnsiChar), an enum
    range the enum;
  - `+` joins arrays: `[ADir] + APaths`, `APaths + [ADir]`, `APaths + APaths`
    and `[ADir] + ['q']` over `APaths: TArray<string>` all walk `string`. A
    static array does not join a dynamic one (`CArr + APaths` is E2008).
- *Distinguish from 5.5.1* by the `in` keyword vs. `:=`.
- ⚠️ *Scope of inline element:* same rule as the 5.5.1 counter — the `for var E`
  element is scoped to **the loop statement**, not the enclosing block; sibling
  for-in loops may reuse the element name (dcc-verified: two consecutive
  `for var LWord in ...` loops over different arrays).
- *AST:* `ForInStmt { elementVar, inlineDecl?, collection, body }`.

### 5.5.3 `while … do`

| | |
|---|---|
| **Introduced** | Pascal (pre-1995) |
| **Deprecated** | — |
| **Status** | ✅ Current |

Pre-tested loop; body may run zero times.

**Grammar**

```ebnf
WhileStmt = "while" Expression "do" Statement ;
```

**Example**

```pascal
while not Eof(F) do
  ReadLn(F, Line);
```

**Semantics & parsing notes**

- *Condition* must be `Boolean`, tested **before** each iteration.
- ⚠️ *`H2135 FOR or WHILE loop executes zero times - deleted`, the `while`
  half* (dcc64 and dcc32 37.0, 2026-11-29, local/warnings/probe-b5 f03, g03,
  g03b, g03e): the condition folds to False - `while False`, a true
  constant, `not True`, a comparison of constants (`1 > 2`, `SizeOf(Char) =
  1`, `'a' = 'b'`, `ea > eb`, `nil <> nil`), `Assigned(nil)`, `Boolean(0)`,
  an `or` of two such, and an `and` with such an operand: the LEFT one
  whatever stands right of it (`False and F` - the call is never made),
  the RIGHT one only after an operand that computes nothing (`B and
  False`, `B and B and False`; `F and False` with a call is no constant). A
  typed constant is none; `repeat .. until True` and `if False then` have
  no such hint. Unlike the `for` half this one belongs to the pass that
  removes dead code, with the flow analysis's manners (5.8.7): not for a
  loop in code a fold has already removed (`if False then while False`,
  the body of a zero loop - `while False do while False` and `for .. 1 to
  0 do while False` are one row -, the branch of a `case` over a constant
  selector that is not taken); not in a generic routine or a method of a
  generic type; not after the unit's first error (the routines that end
  before it still report). A loop after an `Exit`, a `raise` or a noreturn
  call in its own statement list is reported, and so is one in a body with
  labels or with more than 31 variables. The row stands at the `while`,
  and the setting is the body's: read at the token after the final `end`
  of the OUTERMOST routine (a main block's and an initialization part's at
  the unit's closing `end`), so `{$HINTS OFF} while False do ; {$HINTS
  ON}` reports and `{OFF} end; {ON}` silences.
- *AST:* `WhileStmt { cond, body }`.

### 5.5.4 `repeat … until`

| | |
|---|---|
| **Introduced** | Pascal (pre-1995) |
| **Deprecated** | — |
| **Status** | ✅ Current |

Post-tested loop; body runs at least once.

**Grammar**

```ebnf
RepeatStmt = "repeat" [ StatementList ] "until" Expression ;
```

**Example**

```pascal
repeat
  Attempt;
until Succeeded or (Tries >= MaxTries);
```

**Semantics & parsing notes**

- *Self-bracketing:* `repeat`/`until` delimit a **statement list** directly — no
  `begin/end` is needed (unlike `while`/`for`, whose body is a single
  `Statement`). The grammar reflects this asymmetry.
- *Condition* is `Boolean`, tested **after** the body; loop ends when it is `True`.
- *AST:* `RepeatStmt { body: statements[], cond }`.
- A `finally` or `except` in the body is `E2029 'UNTIL' expected but
  'FINALLY' found` at that word - the rule for a stray block word in any
  statement list is 18.1's (dcc64 37.0, 2026-11-20, PasTree
  local/probe-park/sa-parser T4, T7).

---

## 5.6 Flow-control statements

> ⚠️ **Lexical fact for all of 5.6.1–5.6.3 (and 5.6.5, `Halt`):** `Break`,
> `Continue`, and `Exit` are
> **standard (intrinsic) procedures declared in `System`, not reserved words.**
> They parse as ordinary `CallStatement`s. Their loop/routine-control meaning is
> applied during semantic analysis, which also rejects `Break`/`Continue` outside
> a loop. Consequence: they can be shadowed by a user identifier, and the lexer
> must **not** tokenise them as keywords. Verified at run time: with a program's
> own `procedure Break;` a `Break` in a `for` body calls it and the loop runs
> on; with `procedure Exit(N: Integer)` `Exit(5)` in a function calls it and
> the function goes on; `System.Break` / `System.Exit` reach the intrinsics
> past such a declaration (and past a variable named `Break`). dcc64 37.0,
> 2026-10-30 (spec audit g3, local/probe-park/spec-audit/g3 Shadow.dpr,
> ShadowL.dpr).
>
> The limits are the intrinsics', after 3.3.2 lookup: a QUALIFIED
> `System.Exit(1)` in a procedure is E2025, `System.Break` /
> `System.Continue` outside a loop E2097, `System.Exit(2)` in a `finally`
> of a function E2126 - exactly as the bare forms. A USED unit's own
> `procedure Break` / `procedure Exit(X: Integer)` hides the intrinsic like
> a program's (the `uses` are searched before System): `Break` outside a
> loop is then a plain call, and a bare `Exit;` is that procedure called
> without its argument, `E2035 Not enough actual parameters` (6.6.1: a call
> statement of a set with nothing callable without arguments) - and with
> `overload` on that `Exit(X: Integer)` the intrinsic does not join the set:
> a bare `Exit;` is `E2250` (sa6-small X1, X2); `QU.Break`
> names the unit's. A variable `Break` in a used unit (`Break := 1`) is a
> variable. dcc64 37.0, 2026-11-23 (PasTree local/probe-park/sa6-small
> Q1-Q4).
>
> Codes and limits (dcc64 37.0, 2026-10-30, Flow.dpr): `Break` / `Continue`
> outside a loop is `E2097 BREAK or CONTINUE outside of loop` - and an
> anonymous method's body is outside the loop it is written in
> (`for ... do P := procedure begin Break end` is E2097). Leaving a
> `finally` part with any of the three is `E2126` - the rule, and its
> empty-guarded-part exception, are 18's; from an `except` part all three
> are allowed (FinBrk.dpr). A `Break` in a `finally` part with no loop
> around it at all is E2097, not E2126; a loop is found through `case`,
> `with`, `if` and compound statements (`for ... do case I of 0: Break; else
> Continue end`, `for ... do with O do Break` compile) - dcc64 37.0,
> 2026-11-21 (PasTree's local/probe-park/sa4-flow P2, P8).

### 5.6.1 `Break`

| | |
|---|---|
| **Introduced** | Pascal (pre-1995) |
| **Deprecated** | — |
| **Status** | ✅ Current |

Exits the innermost enclosing `for`/`while`/`repeat` loop.

**Grammar**

```ebnf
(* no dedicated production — parsed as CallStatement "Break" *)
```

**Example**

```pascal
for I := 0 to Count - 1 do
  if Items[I] = Target then Break;
```

**Semantics & parsing notes**

- *Binds to* the innermost loop; error if used outside any loop.
- *AST:* may stay `Call("Break")` until a lowering pass rewrites it to
  `BreakStmt { targetLoop }`.

### 5.6.2 `Continue`

| | |
|---|---|
| **Introduced** | Pascal (pre-1995) |
| **Deprecated** | — |
| **Status** | ✅ Current |

Skips to the next iteration of the innermost enclosing loop.

**Grammar**

```ebnf
(* parsed as CallStatement "Continue" *)
```

**Example**

```pascal
for I := 0 to Count - 1 do
begin
  if Items[I] = nil then Continue;
  Process(Items[I]);
end;
```

**Semantics & parsing notes**

- Same intrinsic/shadowing rules as `Break`. `AST: ContinueStmt { targetLoop }`
  after lowering.

### 5.6.3 `Exit` / `Exit(value)`

| | |
|---|---|
| **Introduced** | `Exit` Pascal (pre-1995) · `Exit(value)` 2009 |
| **Deprecated** | — |
| **Status** | ✅ Current |

Leaves the current routine immediately; the `Exit(value)` form also sets the
function result.

**Grammar**

```ebnf
(* parsed as CallStatement: "Exit" [ "(" Expression ")" ] *)
```

**Example**

```pascal
function Find(const S: string): Integer;
begin
  for var I := 0 to High(Data) do
    if Data[I] = S then Exit(I);   // sets Result := I and returns
  Result := -1;
end;
```

**Semantics & parsing notes**

- *`Exit(value)`* is only legal inside a **function** and assigns `Result` before
  returning; in a procedure the parenthesised form is an error: `Exit(1)`
  there is `E2025 Procedure cannot have a result type` - but an EMPTY `Exit()`
  compiles in a procedure, as a plain `Exit`. `Exit(1, 2)` is `E2029 ')'
  expected but ',' found`; a bare `Exit` in a function is fine. dcc64 37.0,
  2026-10-30 (spec audit g3, local/probe-park/spec-audit/g3 Flow.dpr).
  The E2029 is the parser's, at the first comma: one per call however many
  arguments follow (`Exit(1, 2, 3)`, `Exit((1), 2)`, `System.Exit(1, 2)`
  alike), and it replaces the later checks - `Exit(1, 2)` in a `finally`
  of a function is that E2029, not E2126. In a PROCEDURE the same call is
  E2025 alone, no E2029. `Exit(1 2)` (no comma) is E2066 alone. With the
  program's own `procedure Exit(A, B: Integer)` in scope `Exit(1, 2)` is an
  ordinary call and compiles (the rule is the intrinsic's, after 3.3.2
  lookup). dcc64 37.0, 2026-11-22 (PasTree local/probe-park/sa5-cascade
  E1-E4).
  "A procedure" is every block with no result: a constructor, a destructor,
  an anonymous procedure, a nested procedure inside a function (the
  INNERMOST routine decides), a program's main block and a unit's
  initialization section - `Exit(1)` in each is E2025; in a class function
  or an anonymous function it compiles. dcc64 37.0, 2026-11-21 (PasTree's
  local/probe-park/sa4-flow P1, P6, P7, P11).
- Intrinsic, not a keyword (see the 5.6 note).
- *AST:* `ExitStmt { value? }`.

### 5.6.4 `goto` and labels

| | |
|---|---|
| **Introduced** | Pascal (pre-1995) |
| **Deprecated** | — |
| **Status** | ⚠️ Legacy |

Unconditional jump to a declared label.

**Grammar**

```ebnf
LabelDeclSection = "label" LabelId { "," LabelId } ";" ;
GotoStmt         = "goto" LabelId ;
LabelId          = Ident | ?digit-sequence? ;   (* numeric labels are legal & historic *)
```

**Example**

```pascal
label Done;
begin
  if Error then goto Done;
  // ...
  Done:
    Cleanup;
end;
```

**Semantics & parsing notes**

- *`goto` and `label` ARE reserved words* (unlike Break/Continue/Exit).
- *Label declaration:* every target label must be declared in a `label` section of
  the same block; numeric labels (digit sequences) are permitted. A label number is read as written, hex included: `label $A; goto $A;` compiles (dcc64 37.0, probed 2026-10-01, x-f16 L04) while `label 010` and `goto 10` are different labels (E2003) - the label is its text, not its value. Any number of digits is accepted (`99999`); a negative or real number is E2029, two labels without a comma too (E2029), a label set twice E2073, a label declared and used but never set E2074.
- *Jump restrictions:* never **out of / into** a procedure or function. Into a
  structured statement dcc is more permissive than standard Pascal, and not
  uniformly (dcc64 37.0, probed 2026-09-26): a `goto` INTO a compound
  statement, a `while` or `for` body or a `case` branch compiles and runs (into
  a `for` body the counter is undefined - W1036 only); one into or out of a
  `try` statement, a `for-in` whose enumerator has a destructor, or a block
  that declares an inline variable is E2127; one into either branch of an `if`
  - with or without an `else`, the target in a compound or not - stops the
  compiler with an internal error (F2084 `IRBB366`). Enforce what dcc enforces
  in semantic analysis; a label on a statement in an `if` branch that a `goto`
  outside it targets is code dcc cannot compile.
- *A `goto` target is looked up as a label only:* inside `with R do goto Done`
  over a record with a field `Done`, the jump goes to the routine's label
  `Done` (dcc32 / dcc64 37.0, 2026-10-13; PasTree audit B44, B4-17), and
  with no label `Done` declared the same `goto Done` is `E2003 Undeclared
  identifier: 'Done'` - the field is never a candidate (dcc64 37.0,
  2026-10-31, PasTree audit E1-30, local/probe-park/specfu/E1-30 L1.dpr
  prints `at label 5`, L2.dpr). A
  labeled STATEMENT `Done:` in such a body is different - dcc reads the name
  through the with scope there and fails.
- *AST:* `LabelDecl`, `LabeledStmt { label, stmt }`, `GotoStmt { label }`.

### 5.6.5 `Halt`

| | |
|---|---|
| **Introduced** | Pascal/Turbo (pre-1995) |
| **Deprecated** | — |
| **Status** | ✅ Current |

Terminates the **entire program** immediately — not just the current
routine or loop.

**Grammar**

```ebnf
(* parsed as CallStatement: "Halt" [ "(" Expression ")" ] *)
```

**Example**

```pascal
Writeln('working...');
if Fatal then Halt(3);   // process exits now, with exit code 3
Writeln('never reached');
```

**Semantics & parsing notes**

- Intrinsic (declared in `System`), not a reserved word — same shadowing rule as
  the 5.6 note above (Appendix B lists it alongside `Break`/`Continue`/`Exit` in
  the plain-flow intrinsic family).
- `Halt` optionally takes one `Integer` argument used as the process exit code
  (defaults to 0 when omitted).
- ⚠️ *`Halt` bypasses `finally` blocks but NOT unit finalization* - it does
  **not** unwind the call stack the way a raised exception or a normal return
  would, but it does shut the program down in order: every used unit's
  `finalization` section still runs. (dcc-verified, dcc32 37.0: `Halt(3)` called
  inside a `try…finally` prints the text before the call, but neither the
  `finally` block's `Writeln` nor any statement after the call executes; the
  spawned process's exit code was observed to be exactly `3`. dcc64 37.0,
  2026-10-30: the same program using a unit whose `finalization` writes a
  line prints that line after `before Halt`, and nothing from the `finally`
  part - spec audit g3, local/probe-park/spec-audit/g3 HaltFin.dpr,
  HaltFinU.pas.)
- *Distinguish from `Exit`:* `Exit` leaves only the current routine and still runs
  enclosing `finally` blocks on the way out; `Halt` leaves the whole program,
  runs none of the pending `finally` blocks, and runs the units'
  finalization.
- *AST:* may stay `Call("Halt")` until a lowering pass rewrites it to
  `HaltStmt { exitCode? }`.

---

## 5.7 The `with` statement

| | |
|---|---|
| **Introduced** | Pascal (pre-1995) |
| **Deprecated** | — (officially discouraged by the style guide) |
| **Status** | ⚠️ Legacy |

Opens a scope in which the members of one or more records/objects are accessible
without qualification.

**Grammar**

```ebnf
WithStmt = "with" Designator { "," Designator } "do" Statement ;
```

**Example**

```pascal
with Customer do
begin
  Name := 'Acme';
  Balance := 0;     // resolves against Customer unless shadowed
end;
```

**Semantics & parsing notes**

- ⚠️ *Name-resolution hazard (the whole reason to track this carefully):* inside
  the body, an unqualified identifier is resolved **first** against the members of
  the `with` targets, **then** against the enclosing scope. With multiple targets
  `with A, B do`, resolution goes **right-to-left** (the last/innermost target
  wins). This silently shadows locals/fields and is the classic `with` bug.
- ⚠️ *A target member the code cannot SEE is passed over* (3.3.2's visibility
  filter): a `private` member of a class declared in another unit, a `strict
  private` one outside its class, and the lookup goes on in the declaring
  class's ancestor, then in the next target, then in the enclosing scopes.
  dcc64 37.0, 2026-11-06 (PasTree local/type-conv-2026-11/n4 W1.dpr): with
  `TCv = class(TBase) private State: Integer; strict private Hid: Integer;
  end` in unit WA and `TBase` declaring a public `State: string`, `with C do
  Writeln(State)` in another unit prints TBase's string, and `Hid` there is
  the enclosing routine's parameter. The VCL relies on it: `with Canvas do
  ... ColorToBorderColor(..., State)` in a TCustomColorBox method of
  Vcl.ExtCtrls passes the method's `State` parameter, not TCanvas's private
  `State` field of Vcl.Graphics.
- ⚠️ *A target member outranks EVERYTHING else in scope* — "first" above is
  absolute, not merely "before the unit scope". dcc-verified: a member wins
  over an enclosing class's own field, a routine local, a **parameter**, a
  unit-level global, an **inline `var` declared inside the with body itself**
  (`with GR do begin var Shared: Integer; Shared := 42; end` is an error when
  `GR.Shared` is a `string` — the member still won), and even the implicit
  **`Result`** and **`Self`**: inside `function F: Integer`, `with R do Result
  := 'x'` compiles when `R.Result` is a `string`, so the member — not the
  function's return slot — is what that name means.
  - *Implementation consequence, and the one that is easy to get half-right:* a
    member hit is not a fallback for names the resolver failed to bind, so an
    EARLIER binding must be **overridden**, not merely gap-filled. This applies
    to every target, not only to the hard ones — a resolver that opens the scope
    and then leaves already-resolved names alone (the natural shape, since most
    passes only fill in what is still unbound) silently keeps the wrong answer
    for exactly the collisions this rule exists to describe. The failure is not
    a missing `E2003`: the name binds to something of the WRONG TYPE, so it
    surfaces later and elsewhere as a bogus `E2010 Incompatible types`.
  - *The override covers INHERITED members, and that is where a two-tier
    resolver leaks:* a target whose type is declared in the current unit but
    descends from a class in another one (`TMy = class(TControl)`, or any class
    with no clause at all — the implicit `TObject`) is only HALF open to a
    same-unit pass. Its own members are in scope; the inherited ones are not, so
    `with C do Name := 'x'` with `C: TMy` and a local `Name: Integer` keeps the
    local — and a pass that revisits only the bodies whose target it could NOT
    type never comes back to this one. dcc-verified: the line compiles, `Name`
    is `TControl.Name`, in a plain body, a `with R, C do` mixed with a same-unit
    record, and inside an anonymous method declared in the body. A record has no
    inherited tier, but it is not closed either: a record helper declared in
    ANOTHER unit adds members, and they outrank a same-unit declaration of the
    same name - with `UHelp`'s `record helper for TRec` declaring `function
    Bump: string` and a unit-level `function Bump: Integer` beside the body,
    `with R do S := Bump` compiles and prints `helper` (the control `S :=
    Tag` is `E2010`). A pass that sees only the same unit binds Bump to the
    local function. dcc64 37.0, 2026-10-31 (PasTree audit E1-30,
    local/probe-park/specfu/E1-30 W8.dpr, `-DCTRL`; W4.dpr re-confirms the
    nested-declaration list below: a nested block's inline var, a `for var`
    counter, an anonymous method's parameter and its own `var` local, and an
    `on X: Exception do` variable all lose to the member, E2010).
    The record may be the unit's OWN, too: UMain declaring `TRec`,
    `function Bump: Integer` and, in its implementation `uses`, UHelp -
    which uses UMain and declares the helper - compiles `with R do S :=
    Bump` in UMain's body, the helper's (an import cycle is the only way a
    unit's own type gets another unit's helper; the control `with R do I :=
    Bump` is `E2010`). Which helper that is follows the position rule of
    15.3.4. dcc64 37.0, 2026-11-14 (PasTree audit E3-13, local/probe-park/fu-helper W).
  - *The member outranks a declaration NESTED in the body as well*, not only
    the body's own inline var: a nested block's inline var, an anonymous
    method's parameter or local, an `on E: T do` variable, a `for var`
    counter. `with P do begin var X: string := 'a'; X := 5; end` (P.X an
    Integer) compiles and writes P.X; inside a `for Tag := ...` loop, `with C
    do Tag := 7` writes C's inherited Tag, so it is no `E2081` - while `with
    C do K := 7` over a target without K still is. dcc32 / dcc64 37.0,
    2026-10-13 (PasTree audit B44: E3-06, B4-13).
  - *Not every name in the body is looked up there:* the dispatch name of a
    named argument (`Ov.Add(Source := X)`, 4.10.1) is the OLE call's, never a
    member or an enclosing name - `with L do Ov.Add(Nonexistent := 1)`
    compiles - and a `goto` target is a label (5.6.4). dcc32 / dcc64 37.0,
    2026-10-13 (PasTree audit B44: A4-02, B4-17).
  - *A name NO target has resolves as it would outside the `with`* - and in a
    method body that means Self's members, inherited ones included, before a
    unit-level declaration of the method's unit, a predefined name or a used
    unit's declaration (the chain of §3.3.2). dcc-verified, dcc64 37.0: in
    `TEd = class(TCtl)`
    (TCtl in another unit, with a property `Text`, a public field `Kind` and
    a protected `Insert(const S: string)`), the body `with FCanvas do begin
    S := Text; Insert('x'); Kind := 7 end` - FCanvas's class having none of
    the three, declared in TCtl's unit or in TEd's own - reads TCtl.Text
    (not the predefined file type `Text`), calls TCtl.Insert past a
    unit-level `procedure Insert(A: Integer; B: string)` of TEd's unit, and
    assigns TCtl.Kind past a unit-level `const Kind = '...'`. The trap is the
    two-tier one again: a resolver that handles with bodies apart from
    method bodies and only fills in names it could not bind keeps the outer
    binding (`with Canvas do ... Text` in a control's `Paint` is the VCL's
    own shape).
- ⚠️ *A target after the first is resolved INSIDE the targets before it.* This
  is the point of the multi-target form and not merely a shorthand for several
  independent targets: target *k* is looked up in the scope opened by targets
  1..*k*-1, then the enclosing scope. The RTL relies on it heavily —
  `with DIB, dsbm, dsbmih do` (`Vcl.Graphics`) works only because `dsbm` is a
  field of `DIB` and `dsbmih` a field of `dsbm`, and `with
  TDragDockObject(ADragObject), FDockRect do` (`Vcl.Controls`) only because
  `FDockRect` is a field of the cast. A resolver that binds every target in the
  ENCLOSING scope leaves the later ones undeclared, and with them every member
  reached through them in the body.
- ⚠️ *The override rule two bullets up applies to a later TARGET too, not only to
  body names.* Target *k* resolving inside targets 1..*k*-1 means a member hit
  there OUTRANKS whatever else the name denotes — dcc-verified: with a global
  `mid: string` in scope, `with O, mid do W := 7` compiles and means `O.mid`
  (`W` exists only on the field's type). The spelling that catches
  implementations is a target name that also names a **used unit**: `with
  ZStream, ZLIB do` (`Vcl.Imaging.pngimage`) against `System.ZLib`, where `ZLIB`
  is a field of `ZStream`. A bare unit name is not a legal target at all, so a
  resolver that binds it as one and then treats that target as already resolved
  never opens the second scope, and every member of it (`next_out`,
  `avail_out`) becomes a false `E2003`.
- *Parser/AST guidance:* **do not** flatten `with` during parsing — keep
  `WithStmt { targets: Designator[], body }` so a later name-resolution pass can
  rewrite each unqualified member access to an explicit `target.member`. Multiple
  targets desugar to nested single-target `with`s (right-to-left) — which is
  also the cleanest way to state the two rules above together: the nesting gives
  both the right-to-left body precedence and the "target sees the earlier
  targets" scoping, because an inner `with`'s target sits inside the outer
  `with`'s body.
- *Targets* must be record/object/interface-typed designators. Anything else is
  `E2018 Record, object or class type required` — and note the follow-on, because
  it is what a resolver will see first: dcc then reports every member in the body
  as `E2003 Undeclared identifier` as well, since the scope never opened.
  dcc-verified on `with V.rgrc do` where `rgrc` is an `array of TRect` — indexing
  it (`V.rgrc[0]`) is what makes the target legal.
- A designator here includes the forms that reach a structured value indirectly,
  all dcc-verified as with targets: a dereference (`P^`), an index (`Arr[I]`), a
  member chain (`P^.rgrc[0]`), an `as` cast, a *constructor call* — which yields
  its CLASS, not a result type, in both the paren-less (`TFoo.Create`) and
  argumented (`TFoo.Create(Self)`) spellings — and indexing a class through its
  **default array property**, including one it merely INHERITS (`TCollection.
  Items`, so `with Coll[I] do` is legal on any TCollection descendant).
  Two of those forms hide an extra step for a resolver, both from `Vcl`:
  - the dereference may be of a pointer type written INLINE on the variable's own
    declaration — `PExtLogPen: ^TExtLogPen` as a local, then `with Result,
    PExtLogPen^ do` (`Vcl.Graphics.GetPenData`). No pointer type *symbol* exists
    anywhere in that shape, so the pointee is reachable only from the
    declaration's type node — the same trap as an inline `array[...] of T`.
  - the cast may name a NESTED type through its outer one, in another unit:
    `with TScrollBarStyleHook.TScrollWindow(FMDIScrollSizeBox) do SizeBox := True`
    (`Vcl.Forms` over a nested class of `Vcl.StdCtrls`).
- *The full list of accepted target forms*, all dcc-verified on 37.0 — worth
  enumerating because a resolver needs a case per form and a missing one costs
  the whole body, not one name:

  | form | example | notes |
  |---|---|---|
  | variable / field / parameter | `with Rec.Field do` | |
  | property | `with Canvas do` | including an INHERITED one, and a bare redeclaration (`property Items;`), which has no type of its own — 13.1.4 |
  | parameterless function call | `with GetRecord do` | the RESULT type; if the name is OVERLOADED, the arity-0 overload — see below |
  | constructor call | `with TFoo.Create do` | the CLASS; both spellings |
  | typecast | `with TVarData(X) do` | the cast's TYPE, not the callee's |
  | `as` cast | `with Obj as TSub do` | |
  | dereference | `with P^ do` | the POINTEE, chasing alias chains |
  | index | `with Arr[I] do` | element type, or a default array property; a comma list peels ONE LEVEL PER INDEX — `with M[I, J] do` over `TMatrix = array of TRow; TRow = array of TRec` opens TRec, not TRow (dcc-verified; a resolver that peels once per bracket pair opens the row and every member is `E2003`) |
  | `inherited Name` | `with inherited Canvas do` | 12.1.2 — the member is looked up from the ANCESTOR of the enclosing method's class, never from the class itself (`Vcl.ExtCtrls`) |
  | class reference | `with C do` where `C: class of TBase` | exposes TBase's class vars and class methods (15.2.1) |
  | bare class TYPE NAME | `with TBase do Tick` | same reach as the class reference — legal, and easy to miss because the target resolves to a TYPE rather than a value |
  | interface-typed designator | `with I do Go` | |
  | parenthesised designator | `with (R) do` | see the caveat below |
  | function call WITH arguments | `with GetRec(I) do` | the RESULT type of the overload the ARGUMENTS select (6.3.1) — not of the nearest declaration of the name; a constructor with arguments is still the CLASS |
  | generic METHOD, type arguments written | `with TGH.CreateControlWith<TImage>(Owner, Parent) do WrapMode := ...` | the result type with the written arguments substituted — `T` is TImage here (16.5.1); when they are not written they are inferred from the arguments the same way (an FMX grid library, 4 sites) |
  | generic CLASS instantiation as the qualifier | `with TFmxObjectFactory<TLayout>.CreateWithParent(P) do StyleName := ...` | a static class function's `T` result closed over the instantiation — TLayout (same library, 20 sites in one style builder) |
  | member chain through an OUTER target | `with Col do with Footers.Add do` | `Footers` is a member of the outer target, resolved by the outer with scope; the inner target types from there — including when `Footers` also names a used unit (see the qualifier rule below) |

- ⚠️ *A call target is subject to OVERLOAD RESOLUTION, against an empty argument
  list.* The syntax provides no arguments, so the target selects the arity-0
  overload (6.3.1) — and it may be the one the class does NOT declare. A UI
  automation library writes exactly that: the class overrides `function
  GetScreenBounds(out ABounds: TRect): Boolean` and inherits a parameterless
  `function GetScreenBounds: TRect` from two classes up, then says
  `with GetScreenBounds do X := (Left + Right) div 2`. A resolver that types the
  target by finding "the member of that name" — the natural implementation,
  since the *nearest* member is what every other reference wants — types the
  target as `Boolean` and reports every name in the body undeclared. Overload
  selection cannot be skipped here just because there is no argument list to
  parse; the empty list is what selects.
- ⚠️ *Two negatives, both easy to implement by accident:*
  - *The implicit pointer dereference does NOT extend to a with target.* Object
    Pascal lets `P.Field` stand for `P^.Field`, and a resolver that reuses its
    member-access walk for the target inherits that hop — but dcc rejects
    `with P do` outright with `E2018`, followed by `E2003` on every member in
    the body. The `^` is mandatory here. Being more permissive costs no false
    positive, only a missed diagnostic, which is why it survives unnoticed.
  - *Parentheses demote the target to a VALUE.* `with (R) do X := 1` opens the
    scope (no `E2018`) but reports `E2064 Left side cannot be assigned to` — the
    members are readable and not assignable. A resolver that treats `(R)` as
    transparent will silently accept writes dcc refuses.
  - *Which targets those are, probed.* The opening rule is by the target's
    TYPE: a record, an `object`, a class, an interface, a class reference
    (and a bare class type name) open; a pointer without `^`, a dynamic or
    static array, a `Variant`, a procedural type - an anonymous-method type
    such as `TProc` too - and every simple type are `E2018`, even with a
    helper for that type in scope: under `System.SysUtils`, `with S do
    Writeln(Length)` (S a string) is `E2018` plus `E2029` on the intrinsic
    `Length`, and `with I do Writeln(ToString)` `E2018` plus `E2003`
    `ToString` - the helper does not open. A record type NAME is no target
    (`with TRec do` is a syntax error, `E2029`).
  - *The write rule is the qualifier's, not the with's:* a with target is the
    implicit qualifier of the names it supplies, and dcc refuses exactly the
    writes it refuses through an explicit one - a write into a part of a
    VALUE that is no variable, `E2064`. A value is a parenthesised
    expression, a call's result (`GetR.X := 1`, `with GetR do X := 1`, a
    paren-less method `R.Me.X := 1`), and a property's value however it is
    read - `O.PR.X := 1` and `with O.PR do X := 1` are `E2064` with
    `property PR: TRec read FR write FR` as with a getter, and so is `O[0].X
    := 1` through a default array property; a field of one of those is a
    value too (`(R).Sub.Y := 1`, `with (R), Sub do Y := 1`), and so is an
    element of a static array value (`(SA)[0].X := 1`, `GetSA[0] := 1`).
    The part written is a field, or a property whose `write` names a field
    (`with (R) do PX := 1`, PX `read X write X`: `E2064`); a property with a
    setter METHOD is a call on the value and compiles (`with (R) do Z :=
    1`). Not values: a cast of a variable (`TRec(R).X := 1` compiles), a
    selection through a class, an interface or a dereference (`(O).R.X :=
    1` compiles; `with (P^) do X := 1` is `E2064` all the same - the
    parenthesis around the dereferenced record is the value),
    a dynamic array's element (`with (R) do DA[0] := 1` compiles), and a
    `class var` named through a value (`with GetR do CV := 1` compiles). A
    value passed to a `var` parameter is `E2197 Constant object cannot be
    passed as var parameter` instead (`Inc2(GetR.X)`), while the intrinsic
    `Inc(X)` in `with (R) do` says `E2064`. dcc64 37.0, 2026-11-13 (PasTree
    cov-members probes, statements in one program).
- ⚠️ *The target's type is very often declared in ANOTHER unit* — in practice
  that is the common case, not the exception (`with LTZ.StandardDate do`,
  where the field's type comes from `Winapi.Windows` —
  `System.DateUtils.pas`). An implementation that opens the with scope by
  *joining* the target type's member scope therefore only covers same-unit
  targets, since a scope reference is meaningful only inside its own unit's
  model; cross-unit members have to be bound the same way any other
  cross-unit reference is. Getting this wrong makes every member of such a
  body read as an undeclared identifier (464 of them across the D13 RTL).
- ⚠️ *A target designator is evaluated in the ENCLOSING scope, not its own
  with scope* — the scope covers the body only. `with A.B do` resolves `A`
  and `B` outside, so an identifier inside a target expression must not be
  looked up among the target's own members.
- *Full precedence order for an unqualified name in the body:* innermost
  `with` before outer ones; within one `with`, targets right-to-left; then —
  because the with scope is opened *inside* the enclosing body — the
  enclosing method's own and inherited members; then used units; then the
  implicit `System`/`SysInit` units.
- ⚠️ *The override rule holds in QUALIFIER position too, against a used UNIT's
  name.* An undotted `uses` entry is a name in the outermost scope (1.2.3),
  and a with member outranks it exactly as it outranks a global. In a unit
  that uses `Lib.Footers`, `with Col do with Footers.Add do AggregateFunction
  := ...` compiles and means `Col.Footers.Add` (dcc64 37.0, probed 2026-09-19
  with a three-unit fixture; the real shape is a grid library's column dialog
  over its `...DataGrid.Footers` unit) - there not even by outranking: a
  dotted entry's last segment is no name at all (1.2.3, probed 2026-10-01).
  A resolver that decides "`Footers.X` is unit-qualified" by TEXT - matching
  the used units' last segments before it has looked at the with scope -
  never types the inner target, and the body is `E2003` again. The same text match is
  right for `System.Footers.X`, where the unit is a LONGER prefix and no
  member is asked about: only the bare head of the chain is subject to the
  with scope.
- ⚠️ *Implementation guidance, from the shapes above having been fixed one at
  a time:* the target's type is **the expression typer's answer**, and a
  resolver must not keep a SECOND typer for with targets. Every hand-kept
  target dispatch fell behind the expression typer by exactly the forms the
  next corpus used - the cast to a nested type, the class-reference
  constructor, `inherited Name`, the overload selected by arguments, the
  generic method with written arguments, the generic instantiation as a
  qualifier - and each miss cost a whole body of false `E2003`, never one
  name. What the with position ADDS to the expression typer is small and
  stated above: a bare type name or class reference opens the CLASS scope, a
  bare overloaded name selects the arity-0 overload, parentheses demote the
  target to a value, the implicit pointer dereference does not apply. Those
  are rules about the position; the typing itself is the ordinary one.
- The target forms are the table above (each was a real false-E2003 source in
  the D13 RTL: the typecast `with TVarData(ParamValues[I]) do` in
  `System.ObjAuto.pas` - a cast and a call look alike, decide by what the name
  resolves to - and the dereference `with LVarData^ do` through `PAlias =
  PVarData = ^TVarData` in `System.Variants.pas`). The forms compose: `with
  FindVarData(V)^ do` is call, pointer result, dereference
  (`System.Variants.pas`).
- ⚠️ *The with scope carries the target type's HELPER members too.* dcc-verified:
  with `TRecHelper = record helper for TRec`, `with R do Bump` calls the
  HELPER's method unqualified, and 15.3.3's rules apply unchanged (a helper
  member hides the type's own of the same name). So the scope a `with` opens is
  not "the type's member scope" but "whatever a member lookup on that type
  would find" — helpers, inherited members and implicit `TObject` included.
- ⚠️ *The with scope reaches INTO an anonymous method declared in the body.*
  dcc-verified: `with R do P := procedure begin Writeln(X) end` binds `X` to
  `R.X` and captures it. An implementation that splices the with scope in by
  reparenting must therefore not stop at the first nested scope boundary — the
  closure's own scope needs its parent link rerouted as well.
- *A member's type must be closed over the target's instantiation frame.* When
  the target is a generic instance, the member's DECLARED type is written in the
  open parameters: `FThreads: TThreadList<TWorker>` makes `LockList`'s declared
  `TList<T>` mean `TList<TWorker>`, so `with FThreads.LockList do` must
  substitute before looking anything up inside it. Skipping this finds the right
  member NAMES with wrong element types. A bare FIELD or PROPERTY of the target
  is closed the same way as its methods: over `D: TGen<TRec>` with `First: T;
  Data: TArray<T>`, `with D do X := First.Fld`, `with D do Y := Data[0].Fld`
  and `with D do for var E in Data do` read TRec's members, the generic
  declared in the same unit or in another (dcc64 37.0, 2026-11-02, PasTree
  local/alias-audit-2026-11).
- *AST:* `WithStmt { targets: Designator[], body }`.

---

## 5.8 Flow analysis of a body

When a routine's body is complete the compiler follows the values of its
simple variables through it and says three things: a value stored that
nothing reads (`H2077`), a variable read that some way to the read never
assigned (`W1036`; a function's Result at an exit is `W1035`), a `for`
loop's counter read after the loop (`W1037`). They are one analysis with one
set of variables, one notion of a statement's ways out and one place where
its settings are read. dcc64 / dcc32 37.0, 2026-11-28/29, PasTree
local/warnings/probe-b8 (the probes named below; both compilers give the
same rows unless said); appendix [C.2.36 - C.2.38, C.4.1](C-diagnostics.md).

**Example**

```pascal
function Pick(B: Boolean; N: Integer): Integer;
var
  I, Sum, Last: Integer;
begin
  Sum := 0;                 // H2077 Value assigned to 'Sum' never used
  if B then
    Last := N;
  Sum := Last;              // W1036 Variable 'Last' might not have been initialized
  for I := 0 to N do
    Inc(Sum, I);
  if I > Sum then           // W1037 FOR-Loop variable 'I' may be undefined after loop
    Result := Sum;
end;                        // W1035 Return value of function 'Pick' might be undefined
```

### 5.8.1 The bodies and the variables

- *A body* is a routine's, an anonymous method's (each on its own - a nested
  routine and an anonymous method are bodies of their own, a05 W30 - W32), a
  unit's initialization part, its finalization part, a program's main block
  (a06).
- *Judged* are the variables the code generator may keep in a register:
  - a local variable (`var` section or inline, 3.1.3) and a **value**
    parameter of an ordinal type (integer of any size, Boolean, character,
    enumeration, subrange), a real type (`Single` .. `Extended`, `Currency`,
    `Comp`, `Real48`), a pointer (`PChar` too), a class, a class reference,
    a procedural type; a method pointer for W1036 alone (a01 K28 - no H2077,
    b01 H34, and no W1035 for a method-pointer Result, c01 R23);
  - a function's Result of such a type; it is named by the function in the
    messages - `'F'`, `'TCls.M'`, `'Unit.TGen<T>.M'`, `'Outer.[0]'` for an
    anonymous function - exactly as H2164 names the routine (3.3.1);
  - an inline `var X := E` and an inline `const` (their declaration is the
    store: `var W := 5;` never read is `H2077 Value assigned to 'W' never
    used` at the declaration - `var S := 'a'` declares a Char; b02 T17, b03
    U45 - U49);
  - a variable of a unit's `implementation` section, or of a program, **every
    name of which stands in that one body** - an initialization part or the
    main block; one a routine names, or two parts, is never judged (a03 G2,
    a06 Impl1 - Impl4), and neither is one named in the **finalization** part
    alone (`finalization U1 := U1;` is silent where the same line in the
    initialization part is H2077 - t01u; the RTL's own idiom, Vcl.Controls);
  - the variable of an `on E: T do` handler takes H2077 (a05 W33).
- *Never judged*: a set, a record, a static array, a string of any kind, an
  interface, a `Variant`, a dynamic array, a method reference, a file (a01);
  a `var`, `out` or `const` parameter; a variable declared `absolute` and its
  target (a03 Q44, Q45); a `threadvar`.
- ⚠️ *A variable whose address is taken anywhere in the body is not judged
  at all - not even its uses before that point*: `@V`, an argument for a
  `var`, `out`, untyped or `const [Ref]` parameter, `FillChar(V, ..)`,
  `Move`, the error position of `Val` (a02 P10 - P18: `Use(V); ByVar(V);` is
  silent about the first line). The same holds for
  - a variable named in a nested routine or an anonymous method, a function's
    Result included (a03 Q18 - Q21, c01 R70, R71);
  - a variable cast to a record or an array type (`LongRec(V).Lo := X`,
    `Int64Rec(Result).Hi := Y` - the cast names its memory), and a real cast
    through another real type's name (`Double(V)` over a `TDateTime`, a01
    K45);
  - a variable assigned to a property whose setter takes its value by
    reference (`procedure Set_Weight(var Param1: Single)`, as an imported
    type library declares it): the assignment passes the variable;
  - the Self of a helper method called on it (`I.SetBit(3)`).
- ⚠️ *Only 31 variables of a body are judged* - by both compilers (k01, k02;
  H2164's limit, 3.3.1, is dcc32's alone). The numbers go to what the code
  generator may keep in a register, heaviest first (a name inside a loop
  counts more; `C_heavy40`: a variable named three times is judged, the 31st
  of those named once is not), parameters before locals at the same weight,
  then declaration order. One number each: Self of a method (named or not),
  every named parameter (a `var` one too), every named local of a judged
  type, an inline variable, a `for` counter, the `E` of an `on` clause, a
  Result some statement names; one more for a `for` whose bound is no
  literal, one for a `with` over an expression, two for a `for .. in` over
  a dynamic array. A string, a record and a variable whose address is taken
  take none. A Result no statement names is numbered last: `function F:
  Integer; var V1 .. V31: Integer; begin V1 := 1; ..; V31 := 31 end` reports
  31 dead stores and no W1035, with 30 variables both. There is no second
  range (H2164's resumes at the 128th). The code generator's temporaries
  for casts, `is` and string operations are numbered too and are not all
  probed: a routine with 22 simple locals, Self and two parameters had lost
  locals to them.
  The limit is the compiler's own and no rule of the language: what dcc
  does not say of a variable past it is as true as what it says of one
  among the 31. Compile the same body with the other variables taken out -
  their declarations and their statements blanked, a window of 12 at a
  time, every line number kept - and dcc says the row: over the three
  matrices the whole programs give 457, 657 and 272 rows and the windows
  add 409, 300 and 1 (the `F_res31` above gets its W1035), the same for
  both compilers. **PasTree does not keep the limit**: every variable of
  every body is judged, whatever the body's size, and it reports the union
  (866, 957, 273 rows). This is a deliberate departure from parity - a row
  dcc lacks only because of the limit is wanted, not a difference - and a
  comparison with dcc's output has to prove such a row the same way, by
  cutting the body down until the variable is among the judged.
- *A body with a label, or with an `asm` statement, is analyzed too* (the
  32-bit compiler; b02 T42 - T44); a routine written in assembler is not.

### 5.8.2 How a statement is left

- *Sequence, `if`, `case`.* Both arms of an `if` are ways; a `case` with no
  `else` has the way of a selector that matches no label.
  - ⚠️ *A `case` whose labels list every value* has no such way when they
    cover everything the selector's storage holds - `False` and `True` of a
    Boolean, `0 .. 255` of a Byte, the whole range of a Char, a ShortInt, a
    Word, an Integer (a04 S21, S22, a05 W02 - W06). When they cover every
    value of an **enumeration or a subrange** the compiler reads the
    statement twice: first as complete - W1036 says nothing at the read -
    and then as open, and what the second reading adds is reported **at the
    line of the routine's final `end`**, not at the read (a04 S18 - S30, a05
    W01: `case E of eA: W := 1; eB: W := 2; end; Use(W);` is `W1036
    Variable 'W' ...` at `end;`). W1035 takes the second reading alone: a
    function whose every enumeration value assigns Result still warns (S31).
- *A constant condition is folded first* (3.3.1's folding): `if True`, `if
  False`, `while False` (the loop is no code), a `for` over an empty constant
  range (`H2135`), `while True` (left by its `Break`s alone).
- *Loops.* A `while` and a `for` whose bounds are not both constants may run
  zero times; a `repeat` runs once; a `for` over constant bounds that hold a
  value (`1 to 3`, `3 downto 1`, `0 to High(StaticArray)`) and a `for .. in`
  over a static array run at least once (a03 Q28 - Q32).
- *`Break`, `Continue`* leave to the loop's end and head; what follows them
  in the same statement list is not reached.
  ⚠️ One reading is dcc's own: in `repeat if C then Continue; Result := 1;
  Exit; until D; Result := 3;` the store after the loop is reported dead -
  the `Continue` of a `repeat` is not read as a way to its `until` (b06 G11;
  the code does reach it, 5.6.2).
- *`raise`, `Halt`, `RunError`, a call of a `noreturn` routine (6.8.1 -
  `Abort`, `RaiseLastOSError`, `System.Error`, a user's), `Assert(False)`*
  under `{$C+}`: nothing follows. An overloaded noreturn routine named with
  no arguments (`RaiseLastOSError;`) is one when every overload is.
  ⚠️ *Inside a `try` statement a noreturn CALL ends the flow only where it
  is a statement of the try block itself* (`try Fatal; finally .. end`).
  Nested deeper - the branch of an `if` - the code after the statement it
  sits in is read as reached: `try if C then Result := 1 else Fatal;
  finally .. end; end;` is W1035, a `Result := 0` before that `try` is not
  a dead store, and a variable assigned in the other branch is W1036 at the
  routine's `end` line (t01 E01, E02, E05 - E07, E13; the RTL's own
  Datasnap.Provider relies on it). A `raise` statement in the same place
  does end it (E03, E04).
- ⚠️ *`Exit` leaves the body - but the statements after it in its own list
  are read as code it runs into*: in `V := 1; Exit; Use(V);` the store is
  not dead, and in `Exit; Use(W);` the read of the never-assigned `W` is
  W1036 (a03 Q01, Q02, a04 S09, S10), while after `if C then Exit else
  Exit;` nothing is said (Q08). Inside a loop such a read is reported at the
  routine's `end` line (S11).
- *`try .. finally`.* The finally part runs on every way out of the block:
  after it, to the enclosing handler, to where an `Exit` / `Break` /
  `Continue` leads.
- *`try .. except`.* A handler is entered from any point of the block. An
  `on` list with no `else` lets other exceptions pass to the enclosing
  handler.
- *`goto`.* Followed as written (a02 P60, P61); a read reached only so is
  reported at the `end` line.

### 5.8.3 `H2077 Value assigned to '%s' never used`

- *A store* is an assignment to the bare variable (`V := E`, Result by
  `Result := E` or the function's own name), `Inc(V)` / `Dec(V)`, the
  variables of `Read` / `Readln`, `New(V)`, `GetMem(V, N)`, the value of
  `Val(S, V, Code)` (a07 V01 - V07), an inline declaration with a value. A
  `for` statement's own assignment of its counter is never reported, but it
  ends the store before it (`I := 0; for I := ..` - b01 H64, b02 T50 - T53).
  A write through the variable (`V.X := 1`, `P^ := 1`) reads it.
- *It is dead when no way from it reads the variable before the next store
  or the body's end.* At the end only Result is read - and only when the end
  is reached: in `Abort; Result := 0; end;` the store is dead, in `if Ok
  then Result := 1 else begin RaiseLastOSError; Result := 0; end; end;` it
  is not (a07 D01 - D14; the end follows the `if`).
- *One row per dead store*, at the line the statement begins on (a06 M03,
  M04, M15, M16), stores in loops and in code no way reaches included (a04
  S13 - S16).
- ⚠️ *The cascade.* A dead store whose right side makes **no call** is
  removed whole, and the names in it are no reads: `W := 1; V := W;` with
  `V` never read reports both, and W1036 says nothing of an unassigned `W`
  there (a04 S01 - S05, b03 U01 - U09). A right side with a call stays, and
  so do its reads (`V := Fn1(W)` - b02 T01). No call: a field, a property
  read from a field, a dereference, an index, a cast between simple types,
  `Ord Chr Odd Succ Pred Sqr Lo Hi Swap Length Assigned SizeOf High Low`,
  `Abs` of an integer, `in`, the integer and real operators. A call: a
  routine, a method, a property's getter, a constructor, `as`, `Sqrt Sin Cos
  Int Frac`, an inline `if`. By platform: `Trunc`, `Round`, `is` and a
  64-bit `* div mod shl shr` are calls for the 32-bit compiler alone (b03
  U11 - U44).
- ⚠️ *Inside a loop the cascade stops at the back edge*: what a plain
  liveness leaves alive over the loop stays alive. `W := 0; while C do begin
  V := W; W := W + 1; end;` reports `V := W` alone (b03 U07, U10, b02 T02),
  two variables that read each other around a loop are both alive (a04 S06,
  b02 T03); within one iteration the cascade holds (U03).
- ⚠️ *A store made in place does not read its own variable* unless the
  variable is read afterwards: `Inc(V)` / `Dec(V)`, `V := V op X` with `V`
  the left operand of `+ - * div mod shl shr and or xor` or the right one
  of `+ * and or xor`, `V := Succ(V)` / `Pred(V)` - for an integer of at
  most 32 bits, a character, a pointer, `X` not naming `V`. `V := 0; while
  C do V := V + 1;` reports both lines (b01 H14, b05 Y01 - Y08, Y25 - Y29).
  Every other self-reading store reads: `V := F(V)`, `N := N.Parent`, `V :=
  1 - V`, `V := -V`, `V := V + V`, `V := Abs(V) + 1`, an Int64, a real, a
  Boolean, an enumeration (b04, b05 Y09 - Y24) - in a loop none of them is
  dead. `V := V` is dead, and with optimization off (`{$O-}`) its read of
  `V` stays.
- *`try`.* A store in a block is read by its handler and its finally part
  (`V := 1; try V := 2; Cond; V := 3; except Use(V); end` reports nothing,
  the store before the `try` included - b01 H18 - H20); the ways are
  otherwise exact (`V := 1; try V := 2; finally Cond; end; Use(V);` reports
  `V := 1` - b02 T06 - T16). An `Exit` inside `try .. finally` reads Result
  where it stands: `Result := False; try .. Exit; .. finally Result := X;
  end` does not report the first store.
  ⚠️ *A `try .. except` with `on` clauses and no `else`, inside a loop*,
  keeps the stores before it alive: `F := False; repeat try F := Cond;
  except on EAccessViolation do F := True; end; until F;` reports nothing,
  where the same statement outside a loop, or with a bare `except`, makes
  the first store dead (t02 X01 - X07; found in a library's state machine).

### 5.8.4 `W1036 Variable '%s' might not have been initialized`

- *A read on a way that has no store before it.* A local starts unassigned;
  a parameter does not. An inline variable is unassigned from its
  declaration. Reads: any use of the value - in an expression, as a `const`
  or value argument, `V.Member`, `V^`, `with V do` (a class or pointer),
  `Dispose(V)`, `FreeMem(V)`, a `for` bound, the amount of `Inc`.
- *One row per variable*: its first such read in the text (a02 P01, P04),
  at the line its statement begins on (a06 M01 - M12: a `case` at its
  selector's line, `Exit(V)` at the argument's, `until` at the condition's).
- *Not a read*: a name inside `SizeOf`, `TypeInfo`, `Low`, `High` (3.3.1's
  list) at any depth (`SizeOf(P^)`), a name in the right side of a dead
  store that is removed (5.8.3), the variable of an in-place store nothing
  reads (`Inc(V);` alone is H2077 only - b01 H22).
- *`try`.* A handler and a finally part start from what was assigned
  **before the `try`**; after `try .. finally` what both the block and the
  part assigned is assigned; after `try .. except` what the block and every
  handler that completes assigned (a02 P19 - P25, a03 Q10 - Q17, Q53, Q55).
- *After `for .. in`* the element variable is as it was before the loop:
  reading it is W1036 when it was unassigned (a05 W15, W34).

### 5.8.5 `W1035 Return value of function '%s' might be undefined`

- *Result not assigned on a way to an exit* - the body's end or an `Exit`
  with no value - **or read before it is assigned** (`Use(Result)`,
  `Result := Result + 1`, `Inc(Result)` are W1035, never W1036 - c01 R41 -
  R44). `Exit(E)` assigns it. A way that ends in `raise` or a noreturn call
  is no exit (R34 - R38), nor is a loop for ever (R62, R65).
- *One row*, at the first such place in source order (n01, n02): an `Exit`
  reached with Result unassigned is reported at the `Exit` itself - its own
  line in `if C then` / `Exit;` on two lines, in an `else` branch, a `case`
  arm, a loop, an `except` part, and inside a `try .. finally` too (G01 -
  G20) - whatever follows it, another such `Exit`, a read or the end; a
  read of Result at the line its statement begins on (G02; after an earlier
  `Exit` the row stays at the Exit - G03, G19); the body's end, when no
  `Exit` and no read came first, at the token **after** the final `end`
  (its `;` - a06 M17, G10). An `Exit` after `Result` was assigned on every
  way, and an `Exit(E)`, are no such place (G01, G14). A nested and an
  anonymous function report at their own (`P18.[0]`). The earlier text of
  this rule - always after the final `end` - came from probes that held a
  function on one line.
- *Never*: a constructor, a procedure; a function with an `asm` body,
  `external`, `forward`, `abstract`.

### 5.8.6 `W1037 FOR-Loop variable '%s' may be undefined after loop`

- *A read of a `for .. to / downto` counter after its loop with no store in
  between*, when the body holds no `Break` of that loop (a `Break` leaves
  the counter defined - 5.5.1; an `Exit`, a `Continue`, a `raise` and an
  inner loop's `Break` do not count - a05 W07 - W14). One row, at the first
  read. `Inc(I)` after the loop is not reported and leaves the counter
  undefined for the next read (W17).
- *Where the loop is one of two ways to the read* the row stands at the
  `for` line (W19, W20); a read inside a later loop, or after a body with
  `Continue`, is reported twice (W11, W12, W16, W21).

### 5.8.7 Where, and under what settings

- *The settings are read once per body, at the token after the final `end`
  of the OUTERMOST routine* (1.3.6): `{$HINTS OFF}` / `{$WARN USE_BEFORE_DEF
  OFF}` around a statement change nothing, around the routine's `end ;`
  they silence it, a nested routine's rows answer to the outer one's (a05
  W41 - W47). The identifiers are `NO_RETVAL`, `USE_BEFORE_DEF`,
  `FOR_LOOP_VAR_UNDEF`; H2077 answers to `{$HINTS}`. With an identifier
  raised to an error (`DCC_USE_BEFORE_DEF` = `error`) a project that builds
  has none.
- *After the unit's first error none is said* (1.3.6).
- *Optimization (`{$O-}`) does not turn them off* (a05 W38 - W40, o01 - o04);
  it changes one row (`V := V`, 5.8.3).

**Semantics & parsing notes**

- *AST:* none - the analysis reads the statement tree.
- *Implementing it:* sets of at most 32 variables; a backward walk for
  H2077 (a plain liveness to a fixpoint over each loop, then one pass that
  drops the reads of removed stores), a forward walk for the rest (the set
  of variables assigned on every way; a loop's head starts from the state
  before it). Where a fact is not certain - a call whose callee is not
  settled, a condition that may be a constant - say nothing of the variables
  it touches: a false row is worse than a missing one.
