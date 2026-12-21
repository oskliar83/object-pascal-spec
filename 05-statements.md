# 05 - Statements & Control Flow

Statements are the executable units inside a routine body, between `begin` and
`end`. Shared non-terminals
(`Expression`, `Designator`, `Ident`, `ConstExpr`, `TypeRef`…) are defined in
[Appendix B](B-lexical-grammar.md) and referenced by name here.

> Related: expressions & operators → [04](04-expressions-operators.md);
> `try`/`raise` → [18-exceptions.md](18-exceptions.md).

## Chapter grammar umbrella

```ebnf
Statement           = { LabelId ":" } ( SimpleStatement | StructuredStatement ) ;
                      (* any number of labels: `L: M: end` compiles - 5.6.4 *)
StatementList       = Statement { ";" Statement } ;

SimpleStatement     = Assignment | CallStatement | GotoStmt
                    | RaiseStmt                          (* ch.18 *)
                    | InlineVarStmt | InlineConstStmt    (* 10.3; 3.1.3 *)
                    | (* empty *) ;
StructuredStatement = CompoundStmt | IfStmt | CaseStmt
                    | ForStmt | ForInStmt | WhileStmt | RepeatStmt
                    | WithStmt | TryStmt                 (* TryStmt → ch.18 *)
                    | AsmStmt ;                          (* inline assembly → ch.06 §6.10 *)
(* InlineVarStmt and InlineConstStmt are 3.1.3's productions. *)
```

> **Parser note:** the `;` is a statement **separator**, not a terminator, so an
> *empty statement* is legal (e.g. a `;` right before `end`).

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
  Zork` is the E2066 alone. dcc64 37.0, 2026-11-20.
  A statement's keyword after its expression - `then`, `of`, `to`, `do` -
  is missing by the same rule, a name counting as inside parentheses:
  `if X = 1 begin end`, `case X 1: ;`, `for X := 1 10 do` and `while X =
  1 begin end` are E2066, `if X = 1 X := 2` and `while X = 1 X := 2`
  `E2029 'THEN' expected but identifier 'X' found` ('DO') (dcc64 37.0, 2026-12-02).
  So are an inline if's `then` and `else` (5.4.1): `I := if B 1
  else 2` and `I := if B then 1 2` are E2066, `I := if B J else 2` is
  `E2029 'THEN' expected but identifier 'J' found`. So is the `;` after a
  constant's, resource string's or initialized variable's value, a name
  counting as inside parentheses: `const A = 1` then `begin`, a number or a
  string is E2066, then a name, `const`, `var`, `type` or `procedure` is
  `E2029 ';' expected but ... found`. After a typed constant's `( ... )`
  aggregate the value is closed and any follower is `';' expected`; so is a
  variable with no value, where a name is `E1030` (dcc64 37.0, 2026-12-11).
  A value missing altogether is its one row at the follower, with no
  `;` row after it: `const C =` then `implementation` is `E2029 Expression
  expected but 'IMPLEMENTATION' found`, `const C: Integer =` then `var`
  E2026, a routine's `var V: Integer =` then `begin` E2195 (dcc64 37.0,
  2026-12-11).
  The end of the file with constructs still open - a routine's `begin`
  and a `case`, a nested block - says `'END' expected but end of file
  found` once, however many want their `end`, then `';' expected` (dcc64
  37.0, 2026-12-12).
  The row stands on the line after the file's last one - the empty line
  a final line break opens counts as the last - wherever the last token
  is (dcc64 37.0, 2026-12-15).
  An `end.` that closes a block other than the program's - a routine's
  `begin` with the program's `end.` still owed - is `E2018 Record, object
  or class type required` at the `.`, and the text after it is read on
  as the block's followers (dcc64 37.0, 2026-12-15).
- *An error ends the construct.* dcc reads a statement or a declaration
  left to right and leaves it at its first error; what the rest would
  report is not said:
  - an assignment's `E2010` is decided once its value is read, so another
    error in the statement is the row alone: `A := (1, 2, 3)` is the
    E2029, `I := CJ[0]` (CJ a constant too short) the E1012, `B := P + 1`
    the E2015, `S := TU.Max(1, 'a')` the E2532. An `E2010` of an argument
    is said only when the other error stands after it;
  - no name is looked up at the token a syntax error stands at, nor after
    that error in the same type, constant, variable or routine
    declaration (`exports ;`, `record helper P;`), nor in a record
    constant's field position (`const C: R = (X 1)`: `X` is read as a
    field name and the row is `':' expected`) - no E2003 there. A type's
    placement rows go with them: `record helper for array of Integer end`
    is the E2029 alone, no `E2599` (15.3.1);
  - a class whose method resolution clause did not parse is not checked
    against its interfaces: no `E2291`.
  A program's missing `.` is not such an end: after `begin end;` the
  error is `E2029 '.' expected but ';' found` and dcc reads on - the
  declarations and the block below it are checked as before (`begin
  end; begin Zork; end.` adds the E2003 of `Zork`).
  dcc64 37.0, 2026-12-02.

---

## 5.1 Simple statements

### 5.1.1 Assignment statement (`:=`)

| | |
|---|---|
| **Introduced** | Pascal (pre-1995) |
| **Deprecated** | - |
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
  is the only assignment operator.
- ⚠️ *`=` written for `:=`.* A statement that is a comparison whose left
  side could be assigned (a name, a member, an element, a dereference) is
  `E2029 ':=' expected but '=' found` at the `=`: `N = 1;` (dcc64 37.0,
  2026-12-11).
- *LHS class:* the `Designator` must be a variable - an operand of class V
  of 4.14 (a name, a field, an element, a dereference, a cast that keeps
  the variable) - or a **property with a `write` specifier**. Every other
  operand - a literal, an operator's or a call's value, anything in
  parentheses (`(P)^ := 1` is a dereference and compiles), a constant, a
  cast that is no variable cast - is `E2064 Left side cannot be assigned
  to`: the classes are 4.14's, stated there once for `:=`, the intrinsics
  that write their operand (`Inc`, `Dec`, `Include`, `Exclude`, `Read`),
  `var` / `out` arguments, `@` and the `for` counter. A property with no
  `write` is `E2129` (13.1.1). What is the statement's own (dcc64 37.0,
  2026-12-02):
  - a routine named on the left is no call and no variable: a function
    outside its own body (`F := 1` in another routine, from a nested
    routine of another one too), a procedure (`P := 1`, `P := nil`) and a
    method (`R.M := nil`) are E2064, and so is an enumeration value (`a :=
    b`). A function's own name in its body, a nested routine's included,
    is its result (6.1.1);
  - a type name is a syntax error first (`Integer := 1`: `E2029 '('
    expected but ':=' found`);
  - a second `:=` in one statement (`I := J := 1`) is `E2064 Left side
    cannot be assigned to`, the rest of the statement skipped (dcc64 37.0,
    2026-12-15).
- *Property dispatch:* if the LHS resolves to a property, the assignment is
  the setter call or the field store its `write` clause names. So the
  class a `:=` takes is not the class a `var` parameter takes: a property
  with a `write` specifier is a valid `:=` LHS and `E2197` as a `var`
  argument (4.14).
- *Type rule:* RHS must be assignment-compatible with the LHS type (implicit
  conversions per ch.04; otherwise error, `E2010`). The relation
  is 2.6.1's: the conversion a lone value parameter of a routine that is
  not overloaded takes, the value's own rules (literals, constants, a
  called function, `@X`) on top - `Result :=`, a function's name, a `for`
  counter's bounds and a `for-in` variable alike.
- *AST:* `Assign { target: Designator, value: Expression }`.

### 5.1.2 Procedure / method call statement

| | |
|---|---|
| **Introduced** | Pascal (pre-1995) |
| **Deprecated** | - |
| **Status** | ✅ Current |

Invokes a procedure, function (discarding the result), or method as a statement.

**Grammar**

```ebnf
CallStatement = Designator ;
(* A Designator (B.8) whose last selector is a call "(" [ ActualParams ] ")",
   or one with no call selector that names a routine - the call without
   parentheses, below. The "inherited" head is included: `inherited;`,
   `inherited Foo(1);` (12.1.2). *)
ActualParams  = Expression { "," Expression } ;   (* B.8's ExprList in a call selector *)
```

**Example**

```pascal
DoWork(Input, 10);
Application.Run;        // zero-arg: parentheses optional
Obj.Method;
```

**Semantics & parsing notes**

- ⚠️ *Key ambiguity - call vs. reference:* because a zero-arg call needs **no
  parentheses**, a bare `Designator` that names a routine is **ambiguous**
  between *calling* it and *referencing it as a procedural value*. Resolution is
  **context-sensitive**: in a context expecting a procedural/method-pointer type
  (assignment to a `procedure of object` var, `@`-free event hookup) it is a
  *reference*; otherwise it is a *call*. The syntax does not tell the two
  apart; the expected type does.
- *`@Foo`* is never a call: it is the routine's address (4.8).
- *An expression that is no call is no statement* (dcc64 37.0,
  2026-12-02): a variable, a field, a constant, a literal, an operator, a
  dereference or an element written as a statement - `I;`, `C;` of an
  object reference, `1 + 2;`, `-I;`, `not B;`, `'abc';`, `@P0;`, `nil;`,
  `PI^;`, `S[1];`, `A[0];` - is `E2014 Statement expected, but expression
  of type 'Integer' found`, naming the expression's type (`'string'` for a
  string literal, `'Char'` for a one-character one - `'a';`, `#65;`,
  `^A;` -, `'Pointer'` for `@P0` and `nil`, `'Char'` for `S[1]`,
  `'Variant'` / `'OleVariant'` for a Variant variable), whatever `{$X}`
  says (a FUNCTION called as a statement is `{$X-}`'s business, 1.3.1).
  Not so: a Variant's element (`V[0];` is a late-bound call and
  compiles), a relational operator at the top - `I = 1;` is the parser's
  `E2029 ':=' expected but '=' found`, an assignment mistyped (5.1.1) -
  and a variable of a procedural type, which is its call: `P;` for a
  plain, an `of object`, a `reference to` or a function type - a global,
  a local, a parameter, a field, an array's element. Two shapes of it are
  E2014 all the same: an INLINE variable of any procedural type, and a
  field of a `reference to` type named through a qualifier (17.2.1, which
  owns the rule; dcc64 / dcc32 37.0, 2026-12-21).
- *AST:* `Call { callee, args[] }` used in statement position
  (`ExprStmt`). Record whether parentheses were present (empty arg list vs.
  no arg list) - relevant for the reference-vs-call decision.

---

## 5.2 Compound & structured statements

### 5.2.1 The `begin … end` block

| | |
|---|---|
| **Introduced** | Pascal (pre-1995) |
| **Deprecated** | - |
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
  block of the routine declared (E2004) (see also 5.5.1; dcc64 37.0,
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
  the code (dcc64 37.0, 2026-09-26).
- *Empty body:* `begin end` is legal.
- *AST:* `Block { statements[] }`.

---

## 5.3 Conditional statements

### 5.3.1 `if … then … else` (statement)

| | |
|---|---|
| **Introduced** | Pascal (pre-1995) |
| **Deprecated** | - |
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

- ⚠️ *Whose `else` it is, and the `;` before it* - one rule for the `if`,
  the `case` (5.3.2) and the `except` part (18.1.1, 18.1.2):
  1. an `else` belongs to the **nearest** `if` still open - one with no
     `else` yet and no `;` after its `then` branch;
  2. a `;` closes every statement open at it, up to the nearest statement
     list or branch around them. Where that is a branch of a `case` or an
     `on` handler, the `else` after the `;` is that `case`'s or that
     `except` part's; where it is a statement list - a `begin`, a
     `repeat`, a `try` block, a routine's body, a catch-all `except` list
     - it is `E2153 ';' not allowed before 'ELSE'`.

  So in `case X of 1: if A then B else C end` and in `except on E: T do
  if A then B else C end` the `else` is the `if`'s - C runs for X = 1
  when A is False, resp. for an exception of type T - and a second `else`
  goes on to the case or the except part (dcc64 37.0, 2026-09-26); `if A
  then X; else Y` is E2153, while `case I of 1: if A then X; else Y end`
  and `case I of 1: while A do if B then X; else Y end` compile, the
  `else` being the case's; inside a compound statement of the branch (`1:
  begin if A then X; else Y end`) and in a `repeat` list (`repeat if A
  then X; else Y until B`) it is E2153 (dcc64 / dcc32 37.0, 2026-11-29).
  The statements closed may be of any kind and depth: `1: with O do if A
  then X; else Y`, `1: for I := 1 to 2 do if A then X; else Y`, `1: if A
  then X else if B then Y; else X`, `1: if A then case I of 2: X end;
  else Y` and `1: repeat X until A; else Y` give the `else` to the case,
  `on E: Exception do while A do if B then X; else Y end` and `on E:
  Exception do case I of 1: if A then X; else Y end; else X end` to the
  except part (the inner `else` to the inner case); `1: try if A then X;
  else Y finally end` and `if A then case I of 1: X; end; else Y` are
  E2153 (dcc64 37.0, 2026-12-20).
- *Type rule:* the condition must be `Boolean` (Object Pascal does not coerce
  integers to Boolean here): `E2012 Type of expression must be BOOLEAN`. The
  same rule holds for `while`, `until` and an inline `if`'s condition; what is
  accepted besides Boolean (any `ByteBool`/`WordBool`/`LongBool`, a
  `Variant`, a record with `Implicit` to Boolean, a record with `class
  operator True` - 9.3.2) is stated once in 2.1.1 /
  2.2.2. dcc64 37.0, 2026-10-30.
- *AST:* `IfStmt { cond, thenStmt, elseStmt? }`. Distinct node from the inline-`if`
  *expression* (5.4.1).

### 5.3.2 `case … of`

| | |
|---|---|
| **Introduced** | Pascal (pre-1995) |
| **Deprecated** | - |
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

- *At least one branch; the `else` part may be empty.* `case I of end` is
  `E2029 Expression expected but 'END' found` and `case I of else S end`
  `E2029 Expression expected but 'ELSE' found`, at the word, while `case
  I of 1: ; else end` and `case I of 1: S; else ; end` compile; the
  `else` part is a statement list (`else S1; S2; end`). A branch ends
  with one `;` at most - the separator: a second, where the next label or
  `else` / `end` was due, starts a branch and is `E2029 Expression
  expected but ';' found` (`1: ;; else`, `1: I := 1;; 2: ;`). dcc64 /
  dcc32 37.0, 2026-11-29; dcc64 37.0, 2026-12-11.
- A selector missing where `of` was due (`case ; end;`) is that one row,
  `E2029 Expression expected but ';' found`: no `'OF' expected` beside
  it, and the `;` starts no arm (dcc64 37.0, 2026-12-12).
- ⚠️ *Selector type:* must be an **ordinal** type (integer, `Char`, enumerated,
  `Boolean`). **Strings and floats are NOT allowed** - there are no string case
  labels.
  A string or real selector is `E2001 Ordinal type required`; a `Variant`
  selector is accepted (2.1.1's position table) and matches `V := '2'`
  against the label `2` at run time.
  A constant of ONE character is a Char selector: `case 'a' of`, `case #65
  of`, `case ^A of`, `case ('a') of` and `case KCh of` for `const KCh =
  'a'` compile; `case 'ab' of`, `case '' of`, a string constant and a
  string variable are E2001 (dcc64 and dcc32 37.0, 2026-11-30). The
  constant is judged by its value, wherever it is declared: `const KS =
  'ab'`, `KE = ''`, `KP = ('ab')`, `KC = 'a' + 'b'`, `KH = #65#66`, a
  local or an inline one, another unit's named bare or as `Unit1.KS` are
  all E2001; `KA = #65` and `KQ = ''''` (one apostrophe) are characters,
  and so is another unit's `UK1 = 'a'`. A constant
  selector leaves the one branch it takes (3.3.3).
  The labels under a selector that is no ordinal are still judged for
  constancy: `case S of R1:` with `S: string` and `R1` a resourcestring,
  or `case S of I:` with `I` a variable, is E2001 at the selector and
  E2026 at the label (dcc64 37.0, 2026-12-18).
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
  silent. Same on dcc32. dcc64 / dcc32 37.0, 2026-10-30.
- ⚠️ *A label against the selector, in full* (dcc64 / dcc32 37.0, 2026-11-28).
  A label is judged as the same constant assigned
  to the selector's type is (2.6.2: E1012 or W1012 by the constant's size
  and the selector's host), with two differences. Over a selector of a
  64-bit host - Int64, UInt64, a `0..5000000000` - the label is checked
  against INTEGER, never the selector: one outside -2147483648 ..
  2147483647 is `W1012`, a negative label over a UInt64 says nothing, and
  nothing is an error. And `W1018 Case label outside of range of case
  expression` is added where the selector is a SUBRANGE (not over a whole
  Byte or ShortInt, which is the E1012 alone; an enumeration's `e1..e2`
  with a label `e3` alike): beside the E1012 or W1012 of a label that,
  CUT TO THE SELECTOR'S HOST - its 1, 2 or 4 bytes, read with the host's
  sign (2.6.1) - lies outside the subrange. So for a `1..10` (a ShortInt)
  `20:`, `300:` (44) and `-20:` are E1012 + W1018 while `266:`,
  `65546:` and `4294967306:` (each 10) are the E1012 alone; for a
  `0..200` (a Byte) `300:` (44) and `100001:` (161) are the E1012 alone
  and `4294968296:` (232) has both; for a `0..100000` (an Integer)
  `5000000000:` (705032704) has both and `4294967296:` (0),
  `4294967297:` and `4295067296:` (100000) the E1012 alone; for a
  `0..3000000000` (a Cardinal) `9223372036854775807:` is W1012 + W1018
  (4294967295) and `4294967296:` the W1012 alone. Each bound of a label
  range is judged so: `5..20:` and `266..267:` (10, 11) for the `1..10`
  are E1012 + W1018, `20..30:` both rows twice, `261..266:` (5, 10) one
  E1012 - the high bound's E1012 right after the low bound's is the same
  row and is said once. Both rows stand at the token after the label. Where
  the label sits in the routine changes nothing (a method, a second
  `case`); the W1018 beside a W1012 is not said in a routine that holds an
  error. dcc64 / dcc32 37.0, 2026-12-01.
- *`else`, not `otherwise`:* the keyword of the default branch is `else`.
- ⚠️ *case-`else` vs `if`-`else`:* the rule is 5.3.1's - an `else` right
  after a branch that leaves an `if` open is that `if`'s; the case gets
  it after a `;` or after the `if`'s own `else` branch. A nested `case`
  takes the `else` before the outer one does.
- *AST:* `CaseStmt { selector, branches: [ { labels[], body } ], elseBranch? }`.
  Keep label ranges as `{ lo, hi }` pairs.

---

## 5.4 Conditional expressions

### 5.4.1 Inline `if` expression (ternary operator)

| | |
|---|---|
| **Introduced** | 13.0 Florence (2025) |
| **Deprecated** | - |
| **Status** | ✅ Current |

An **expression** that yields one of two values based on a condition - the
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
  `if`-*statement* (5.3.1). Disambiguate by **parse context** - in an expression
  position (RHS of `:=`, actual parameter, etc.) parse `InlineIfExpr`; in
  statement position parse `IfStmt`.
- *Mandatory `else`:* unlike the statement form, `else` is **required** (an
  expression must always produce a value) → no dangling-`else` problem here.
- *Condition:* the `if`-statement's rule (5.3.1): `I := if I then 1 else 2`
  with an Integer `I`, or a string condition, is `E2012 Type of expression
  must be BOOLEAN`; a `ByteBool`, a `Variant`, a parameterless `reference to
  function: Boolean` (called, 6.6.1) and a record with an `Implicit` to Boolean are
  accepted. dcc64 37.0, 2026-11-20.
- *Type rule:* the branches must meet in a common type, which is the type
  of the whole expression - NOT merely be assignable to one target, and no
  target type helps: both `1` and `2.5` are assignable to Double, yet `D
  := if C then 1 else 2.5` is `E2010 Incompatible types: 'Integer' and
  'Double'` and `D := if C then 2.5 else 1` `E2010 ... 'Double' and
  'Integer'`. The common type by branch pair (dcc32 / dcc64 37.0,
  2026-11-13):

  | branches | common type |
  |---|---|
  | one type | itself, a distinct one too (`if C then MI else MI` is `TMyI`) |
  | two integers | the narrowest type covering both RANGES: a variable's or a typed constant's (`Byte(1)`) is its type's; an untyped constant's (a literal, a folded operator, a true constant) is the range of the constant's own type, which is 2.2.1's - a negative value the narrowest signed type's, a non-negative one the in-place `0..127`, `0..32767` or `0..2147483647`, or Byte / Word / Cardinal for the values between. `if C then B else W` Word, `B else Sh` SmallInt, `C else I` and `C else Sh` Int64, `1 else C` Cardinal, `1 else I64` Int64, `I64 else U64` UInt64, `MW else W` Word; two constants too: `1 else 2` a ShortInt (an anonymous `0..127`, SizeOf 1, `F(X)` takes `F(ShortInt)`), `1 else -2` ShortInt, `200 else 2` and `255 else 0` Byte, `-1 else 200` SmallInt, `1 else 300` SmallInt (`0..32767`), `40000 else 0` Word, `1 else 70000` Integer (`0..2147483647`), `-40000 else 0` Integer, `3000000000 else 0` Cardinal; `B else 300` SmallInt, `W else -1` Integer, `C else -1` Int64, `Byte(1) else 2` Byte, `Default(Word) else 1` Word. The same for an inline `var` or `const` inferred from one: a ShortInt, not the type a literal alone infers (3.1.3). dcc32 / dcc64 37.0, 2026-12-11 (TypeInfo, SizeOf, Low / High and the overload taken) |
  | two reals | Extended (`Sg else D`); Currency on dcc64 with a Currency value (`Cu else D`) |
  | text | `string` when a side is a string, a Char or a literal (`'a' else 'bc'`, `A else 'x'`, `'x' else A` - the literal does NOT take the AnsiString's type here, unlike `+`); a Char value with a one-character literal stays Char (`Ch else 'x'`; `Ch else 'xy'` is string); WideString beside a WideString (`A else WS`) |
  | `nil` | the other branch's type (`nil else Ob2` TO2, `Ob1 else nil` TO1); `nil else nil` Pointer |
  | two classes | the ancestor, in either order (`Ob2 else Ob1` and `Ob1 else Ob2` are TO1); of two neither descending from the other their nearest common ancestor (`C1 else C2` of two TB descendants TB, a TB grandchild with a TB child TB, unrelated classes TObject) |
  | a set constructor | the other branch's set type (`St else [e1]` TES); two set constructors a set, which no target type makes an array (`D := if C then [1] else [2]` and `D := if C then [] else []` are `E2010 'TD' and 'Set'`), and beside a dynamic array no common type (`D else [1]` 'TD' and 'Set', `[1] else D` 'Set' and 'TD'; dcc64 37.0, 2026-12-16) |
  | an integer with a real; an integer with a Char or a string; a Currency with an integer | `E2010`, in either order, constants and variables alike, assigned or inferred (`if C then I else D`, `if C then D else I`, `if C then 1 else 'x'`, `if C then Ch else 1`) |
  | a Boolean, an enumeration, a Variant or a pointer with an integer; a Boolean or a real with a Char; two enumerations of other types | `E2010` the same (`I else B` 'Integer' and 'Boolean', `E else I` 'TE' and 'Integer', `E else F` 'TE' and 'TF', `B else Ch`, `D else Ch`, `I else V`, `I else P`, `I else nil` 'Integer' and 'Pointer'); a real with a Currency meets |

  The `E2010` names the THEN branch's value first, a literal by dcc's name
  for it (`1` 'Integer', `1.5` 'Double' under dcc64, `'x'` 'Char'), and
  stands at the token after the `else` branch - the `;` on the next line
  when the statement ends there. dcc64 37.0, 2026-12-11.
- *Evaluation:* short-circuit - only the selected branch is evaluated (contrast
  with the `IfThen` RTL functions, which evaluate both arguments).
- ⚠️ *Extent and precedence* (dcc64 37.0, 2026-09-26): the inline `if` is
  a **Factor** - it may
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
| **Deprecated** | - |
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
  Integer bounds meet as the operands of `+` do (4.2.1): at least 32 bits,
  a constant bound taking the other bound's type when it fits, a 32-bit
  signed / unsigned mix Int64 - `B to B`, `B to W`, `Sh to B`, `2 to 9`,
  `B to 10` are 4 bytes wide and take `F(Integer)`; `C to C` and `0 to C`
  Cardinal; `C to I`, `I to C`,
  `-1 to C`, `0 to I64`, `0 to 5000000000` Int64; `U64 to 0` UInt64; `0 to
  High(DynArr)` and `NI to 0` Int64 on dcc64 and Integer on dcc32; a distinct
  `MI to MI` (`type Integer`) Integer. A Char, enumeration or Boolean counter
  is its bounds' type (`Ch to 'z'` Char, `e0 to e2` the enumeration) - dcc32
  and dcc64 37.0, 2026-10-12.
- ⚠️ *The 32-bit inferred counter is an Integer or the anonymous
  `0..2147483647`* of 3.1.3 (a constant's own type: 2.2.1), by the RANGES
  of the two bounds, as their sum's type would be. When neither bound can
  be negative - a non-negative untyped constant of any size, a Byte or a
  Word value - the counter is the anonymous subrange (`Low(I)` is 0, and
  `T(I)` for a `var A: Integer` parameter is `E2033 Types of actual and
  formal var parameters must be identical: Integer and signed 32-bit
  integer` after its W1015): `1 to 10`, `2 to 9`, `0 to 0`, `5 downto 0`,
  `0 to 300`, `1 to 65535`, `1 to 100000`, `100000 to 100001`, `100000
  downto 99999`, `0 to -1 + 5`, `0 to SizeOf(Integer)`, `Low(Byte) to
  High(Byte)`, `B to B`, `B to W`, `B to 10`, `1 to B`, `B to 100000`.
  When a bound can be negative the counter is an Integer (`Low(I)` is
  -2147483648, `T(I)` compiles): a negative constant (`-1 to 10`, `-1 to
  100000`, `100000 downto -1`, a named `KN = -1`), a signed variable (`Sh
  to B`, `Sm to W`, `1 to N`, `100000 downto N`), and a constant whose own
  type is Integer (`Integer(0) to 5`, `0 to High(Integer)`, `0 to MaxInt`,
  `0 to Length('abc')`). dcc64 37.0, 2026-12-21.
- ⚠️ *What may be the counter* (dcc64 37.0). dcc parses a full designator
  after `for` and judges it semantically, so `for R.F := ...` is not a
  syntax error. The verdict by what the designator names:

  | the counter names | verdict |
  |---|---|
  | a variable of the INNERMOST routine - of its `var` section or an inline one -, its value parameter (`procedure P(N: Integer); begin for N := ...`), its `Result`; under a cast that keeps the variable (`for Integer(I) := ...`) or a unary `+` too - the operand of class V of 4.14 | compiles |
  | a variable of the unit's or the program's own, bare or qualified (`for Prog.G := ...`) | `W1019` in a routine, nothing in the main block - *W1019* below |
  | a `const` parameter | `E2064 Left side cannot be assigned to` |
  | a read-only property (`for O.RO := ...`, bare in a method too) | `E2129 Cannot assign to a read-only property` (13.1.1), and in a routine a `W1019` row after it |
  | a true constant (`const C = 1`, a real's or a string's as well) | `E1019` |
  | an enumeration's value | `E1019` and `E2064` |
  | anything else | `E1019 For loop control variable must be simple local variable` |

  "Anything else" is every other designator: a field (`R.F`, `O.FI`, a
  method's own field `FI`, a `with` target's field - `with LR do for F :=
  ...`), an array element (`A[0]`), `P^`, a class var (from a method or a
  class method), a `var`, an `out` and an untyped `var` parameter, a
  typed constant (a writable one under `{$J+}` too), a property with a
  `write` clause (by a field or by a setter, a write-only one), the
  function's own name (`function F: Integer; begin for F := ...` - where
  `for Result := ...` compiles), a parenthesised name (`for (I) := ...`),
  a cast that is no variable cast (`for Byte(I) := ...` over an Integer),
  a variable declared `absolute`, a `threadvar`, another unit's variable
  (*W1019* below) and a local of an ENCLOSING routine - named from a
  nested routine or from an anonymous method, which is a routine of its
  own (17.2.1). The table holds for a `for ... in` element variable as
  well (5.5.2): `for N in [1, 2]` over a `const` parameter is E2064, `for
  O.RO in A` is the E1019 of "anything else". dcc64 37.0, 2026-10-30,
  2026-11-20, 2026-12-20; the casts, the `+`, the read-only property and
  the `threadvar` 2026-12-21.
- *Type errors:* `E2032 For loop control variable
  must have ordinal type` for a real counter, and for an untyped inline
  counter (`for var Z := 1 to 2.5`) whose type would come from a bound
  that is no ordinal - a real, a string, a pointer, a Variant, a
  procedure's value - on EITHER side (dcc64 37.0, 2026-12-17). The bounds
  must be assignment-compatible with the counter: `for L := 0 to 300`
  over a Byte `L` is `E1012` (over an Integer `to 3000000000` is only
  `W1012`, 2.6.2's rule; dcc64 37.0, 2026-11-21), `for L := 0 to 'a'`
  over an Integer `E2010`.
- *Bounds evaluated once:* both bounds are computed **before** the first
  iteration and not re-evaluated.
- *Zero iterations:* the body does not run when the start is past the limit
  (greater for `to`, less for `downto`); `for I := 1 to 1 do` runs once.
  Constant bounds that say so remove the loop - *H2135* below.
- ⚠️ *Counter is read-only in the body:* its value **after** normal
  completion is undefined - reading it there is `W1037` (5.8.6). In the
  body the active counter is judged by the family of the operand it
  stands as (4.14):
  - *written* - each `E2081 Assignment to FOR-Loop variable 'I'`: `I :=
    ...`; `Inc(I)` / `Dec(I, 2)`, bare or `System.Inc(I)`; a nested `for
    I := ...` (`to` or `downto`) or `for I in ...` on the same counter;
    any argument of `Read` / `ReadLn` (`ReadLn(I)`, `Read(F, I)`,
    `ReadLn(C, I)`); the value argument of `Val(S, I, Code)`. The counter
    under a cast that keeps the variable is the counter (`Integer(I) :=
    2`, and `X := 2` in the body of `for Integer(X) := ...`; dcc64 37.0,
    2026-12-21). The same holds for an inline `for var K` counter (`for
    var K := 0 to 9 do for K := 0 to 1 do`). dcc64 37.0, 2026-10-29;
  - *passed by reference* - `W1015`, a warning only (below);
  - `@I` and a `const` argument are accepted.
- ⚠️ *`W1019 For loop control variable must be simple local variable`* (id
  `FOR_VARIABLE`; dcc64 and dcc32 37.0, 2026-11-29): the counter of a `for`
  or `for ... in` loop is a variable of the unit's or the program's own -
  declared in its interface, its implementation or the program's
  declaration part, named bare or through the unit's name (`for U.G :=
  ...`) - and the loop stands where the variable is no local: in a routine,
  a method, a class method, a nested routine, an anonymous method (one
  written in the main block or in an initialization part too) and anywhere
  in a unit's `finalization` part. A loop written directly in a program's
  main block or in a unit's `initialization` part is silent: there the
  variable is the "local". The error cases stay errors whatever the
  setting: a variable of ANOTHER unit (`for OtherUnit.G`, or bare through
  `uses`) is `E1019` everywhere, the main block included, and so are a
  `threadvar` and a routine's variable declared `absolute` (over a global
  or over a local).
  The row stands at the token after the counter (the `:=` or `in`; its line
  when the heading is written over several), and the setting is read there:
  `for G {OFF} := {ON} 1 to 3` is silent, off around the name or around
  any later token is not.
- ⚠️ *`W1015 FOR-Loop variable '%s' cannot be passed as var parameter`* (id
  `FOR_LOOP_VAR_VARPAR`; dcc64 and dcc32 37.0, 2026-11-29): inside the body
  of a `for` or `for ... in` loop its counter - a local, an inline `for var`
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
  - the compiler's own routines that take the variable by reference -
    the by-reference family of 4.14, each position of it an ordinal
    variable can stand in: `FillChar(I, ..)`, `Move(.., I, ..)` (the
    destination), `Val(S, V, I)` (the code; the value `V` is the write
    family's E2081), `BlockRead(F, I, ..)`, the result count
    `BlockRead(F, B, N, I)` and `BlockWrite(F, B, N, I)`,
    `Initialize(I)` / `Finalize(I)`. The counter in the ADDRESS family
    is silent, as 4.14's row says - `@I`, `Addr(I)`, an untyped
    `const`, the source of `Move(I, ..)`, the buffer of `BlockWrite(F,
    I, ..)`, the `Atomic*` intrinsics - and so is the counter where an
    intrinsic reads a VALUE: `Str(I, S)`, the index and the count of
    `Insert` / `Delete`, the length of `SetLength`, `Swap(I)`,
    `Seek(F, I)` (dcc64 37.0, 2026-12-21);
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
  half* (a hint: `{$HINTS}` alone; dcc64 and dcc32 37.0, 2026-11-29): both
  bounds are constant expressions and the range is empty - `1 to 0`, `5
  downto 6`, and every constant the compiler folds: true constants (`K1 to
  K0`), operators (`K to K - 1`, `10 div 3 to 10 mod 3`, `1 shl 2 to 1 shl
  1`), `SizeOf`, `Ord`, `Chr`, `Succ` / `Pred`, `Abs`, `Length` of a
  literal, `High` / `Low` of a type, casts (`Byte(1) to Byte(0)`, `TE(1) to
  TE(0)`), enumeration values (`ec to ea`), characters (`'b' to 'a'`),
  Booleans (`True to False`), for a counter of any ordinal type and for an
  inline one. `SizeOf` is of any type or variable - `SizeOf(TE) + 1 to
  SizeOf(TE)` for an enumeration, `SizeOf(TRec) to SizeOf(TPacked)` - and
  a true constant declared with one is a constant like any other (`KQ =
  SizeOf(TRec) div 4`, `KQ + 1 to KQ`; dcc64 and dcc32 37.0, 2026-11-30).
  `1 to 1` runs; a typed constant or a variable as a bound is
  no constant; `for X in []` is silent. It is said as the loop is READ, so
  also in code another fold removes (`if False then for I := 1 to 0`), in a
  generic routine, in a routine never called, in a nested zero loop (`for
  .. 1 to 0 do for .. 1 to 0` is two rows), and after an earlier error of
  the unit. The row stands at the `do` (the token after the upper bound),
  and the setting is read there: `for I := 1 to 0 {OFF} do {ON}` is silent.
  The loop is removed: a variable named only in it is H2164's (3.3.3). The
  `while` half is 5.5.3's.
- ⚠️ *Scope of inline counter:* limited to **the loop statement** - an exception
  to the general to-end-of-enclosing-block rule of 03 §3.1.3. Sibling loops may
  reuse the same counter name.
- *AST:* `ForStmt { counter, inlineDecl?, startExpr, limitExpr, dir: to|downto, body }`.

### 5.5.2 `for … in` (for-in loop)

| | |
|---|---|
| **Introduced** | 2005 · inline `var` element 10.3 |
| **Deprecated** | - |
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
  `property Current`. The loop element type = the type of `Current`.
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
  - a record with BOTH its own GetEnumerator and a record helper's does
    not compile (dcc64 37.0 stops with `F2084 Internal Error`).
  dcc64 37.0, 2026-10-31.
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
  What passes (dcc64 37.0, 2026-11-21): a GetEnumerator inherited from a
  public ancestor method, one of an interface, an enumerator nested in the
  collection's class, a `MoveNext: LongBool` (a Boolean type, not Boolean
  itself) and a generic class's nested enumerator. A record helper whose
  GetEnumerator returns a record nested in a class (`TBase.TEn`), over a
  record that has none, does not compile (dcc64 37.0: `F2084 Internal
  Error`). A collection that is no candidate at all - an `Integer`, `nil`
  (typed `Pointer`) - is `E2430 for-in statement cannot operate on
  collection type 'Integer'` (a variable of a pointer type written in
  place, `P: ^Integer`, names 'Pointer' - dcc64 37.0, 2026-12-17); a TYPE written as the collection (`for X in
  TArray<Integer> do`) is `E2029 '(' expected but 'DO' found`. Every scalar
  and pointer is such a non-candidate, named by its type: Char, Boolean,
  Variant, Double, an enumeration, `PChar` ('PWideChar'), `PInteger`,
  `Pointer`, `(nil)` (dcc64 37.0, 2026-11-20). A `GetEnumerator` that is a
  PROCEDURE does not compile either (`F2084 Internal Error`).
- *The element variable* follows the 5.5.1 counter's table (`E1019`
  for a field or a `var` parameter, `W1019` for a global in a routine) and is
  read-only in the body (`X := 5` and `Inc(X)` are `E2081`), by 5.5.1's
  two families. It may be of any type, and for one that is no ordinal the
  by-reference family is an error where the ordinal counter has W1015
  (dcc64 37.0, 2026-12-20, over static arrays of pointers, strings,
  records, sets, objects and dynamic arrays):
  - *written* - `E2081`: the variable or a part of it as a `:=` target
    (`S := S + 'a'`, `S[1] := 'x'`, `R.X := 1`, `with R do X := 1`),
    `New(P)`, `GetMem(P, 4)`, `Include(T, 1)` / `Exclude(T, 1)`, `Str(5,
    S)`, `Readln(S)`;
  - *passed by reference* - `E2197 Constant object cannot be passed as
    var parameter`: an argument for a `var`, `out` or untyped `var`
    parameter (a field of it too, `BI(R.X)`), `SetLength(S, 3)` (a string
    or a dynamic array), `Insert('a', S, 1)`, `Delete(S, 1, 1)`,
    `SetString(S, ..)`, `ReallocMem(P, 4)`, `Initialize(R)`,
    `Finalize(S)`, `FillChar(R, ..)`. An ordinal element variable is
    W1015 there (`BI(I)`, `Initialize(I)`);
  - *accepted*: a write THROUGH the variable (`P^ := 1`, `O.F := 1`, `D[0]
    := 2` over a dynamic array), `Dispose(P)`, `FreeMem(P)`, `@R`.

  `Current` need
  only be ASSIGNMENT-compatible with it: a Byte or Int64 variable over a
  `TArray<Integer>`, a `string` variable over a string's Chars and a Byte
  over a `set of Byte` all compile; a `string` over a `TArray<Integer>` is
  `E2010 Incompatible types: 'string' and 'Integer'`. A dereferenced pointer
  (`for X in P^`) is an ordinary collection expression. One exception to
  the assignment relation: a set of characters (`set of AnsiChar`, `set of
  Char`, `set of 'a'..'z'`, a `['a'..'c']` constructor) walks byte
  characters ANY character variable takes - `for C in S` of a Char or a
  WideChar over a `set of AnsiChar` and `for A in SC` of an AnsiChar over a
  `set of Char` compile, while the same Char over an `array of
  AnsiChar` or an AnsiString is `E2010 Incompatible types: 'Char' and
  'AnsiChar'` (dcc32 / dcc64 37.0, 2026-11-07). dcc64 37.0,
  2026-10-30.
- A string walks its character type (7.2.1): `Char` over `string`,
  `UnicodeString` and `WideString`, `AnsiChar` over `AnsiString`,
  `ShortString`, `string[N]` (named or inline), `RawByteString`, `UTF8String`
  and any `type AnsiString(cp)` (dcc32 / dcc64 37.0, 2026-10-12).
- *An array of arrays walks its elements by level kind.* A DYNAMIC array
  walks its elements, rows included: `for E in J` over `J: array of array
  of Integer` gives the row (`I` as the variable is `E2010 Incompatible
  types: 'Integer' and 'array of Integer'`). A STATIC array descends
  through every static level, named or in place, and stops at a dynamic
  one: over `array[0..1] of array[0..2] of Integer`, over a two-dimensional
  `TM` and over `array[0..1] of TRow` with `TRow = array[0..2] of Integer`
  the element is `Integer`; over `array[0..1] of TDRow` with `TDRow = array
  of Integer` it is `TDRow` (dcc64 37.0, 2026-12-16).
- *Element type of an untyped `for var E in` over a collection with no named
  type* (dcc64 37.0, 2026-10-07):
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
- *A declared counter over a `[...]` with no range:* each element converts to
  the counter as a value assigned does (2.6.1), and the first that does not
  is `E2010 '<counter>' and '<element>'` - `for I in ['a']` and `for I in
  [1, 'a']` over an Integer are 'Integer' and 'Char', `for Ch in [1]`
  'Char' and 'Integer', `for E in [e1, 5]` 'TE' and 'Integer', `for I in
  [1.5]` 'Integer' and 'Double'; `for D in [1, 2]` over a Double, `for S in
  ['a', 'bc']`, `for I in [B]` and `for I in [I64]` compile, and a constant
  out of a Byte counter's range is E1012 (`for B in [1, 300]`). A range
  makes the set constructor above: `for I in ['a'..'c']` is 'Integer' and
  'AnsiChar'. dcc64 37.0, 2026-12-18.
- *Distinguish from 5.5.1* by the `in` keyword vs. `:=`.
- ⚠️ *Scope of inline element:* same rule as the 5.5.1 counter - the `for var E`
  element is scoped to **the loop statement**, not the enclosing block; sibling
  for-in loops may reuse the element name.
- *AST:* `ForInStmt { elementVar, inlineDecl?, collection, body }`.

### 5.5.3 `while … do`

| | |
|---|---|
| **Introduced** | Pascal (pre-1995) |
| **Deprecated** | - |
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
  half* (dcc64 and dcc32 37.0, 2026-11-29): the condition folds to False - `while False`, a true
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
  generic type; not after the unit's first error (5.8.7). A loop after an
  `Exit`, a `raise` or a noreturn call in its own statement list is
  reported, and so is one in a body with labels or with more than 31
  variables. The row stands at the `while`, and the setting is the
  body's, read where 5.8.7 says: `{$HINTS OFF} while False do ; {$HINTS
  ON}` reports and `{OFF} end; {ON}` silences.
- *AST:* `WhileStmt { cond, body }`.

### 5.5.4 `repeat … until`

| | |
|---|---|
| **Introduced** | Pascal (pre-1995) |
| **Deprecated** | - |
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

- *Self-bracketing:* `repeat`/`until` delimit a **statement list** directly - no
  `begin/end` is needed (unlike `while`/`for`, whose body is a single
  `Statement`). The grammar reflects this asymmetry.
- *Condition* is `Boolean`, tested **after** the body; loop ends when it is `True`.
- *AST:* `RepeatStmt { body: statements[], cond }`.
- A `finally` or `except` in the body is `E2029 'UNTIL' expected but
  'FINALLY' found` at that word - the rule for a stray block word in any
  statement list is 18.1's (dcc64 37.0, 2026-11-20).

---

## 5.6 Flow-control statements

`Break`, `Continue`, `Exit` and `Halt` (5.6.5) are **standard procedures
of `System`, not reserved words**: the lexer gives an identifier, the
statement is an ordinary `CallStatement`, and the loop or routine it acts
on is that of the intrinsic the name binds to. The rules the first three
share:

- ⚠️ *The name is found by the ordinary lookup (3.3.2), and any declaration
  found first replaces the intrinsic.* With a program's own `procedure
  Break;` a `Break` in a `for` body calls it and the loop runs on; with
  `procedure Exit(N: Integer)` `Exit(5)` in a function calls it and the
  function goes on; a variable named `Break`, the program's or a used
  unit's, is a variable (`Break := 1`).
  A USED unit's own `procedure Break` / `procedure Exit(X: Integer)` hides
  the intrinsic like a program's (the `uses` are searched before System):
  `Break` outside a loop is then a plain call, and a bare `Exit;` is that
  procedure called without its argument, `E2035 Not enough actual
  parameters` (6.6.1: a call statement of a set with nothing callable
  without arguments) - and with `overload` on that `Exit(X: Integer)` the
  intrinsic does not join the set: a bare `Exit;` is `E2250`. `System.Break`
  / `System.Exit` reach the intrinsics past such a declaration, a variable
  included; `QU.Break` names the unit's. dcc64 37.0, 2026-11-23.
- *The limits are the intrinsic's, bare or qualified* (`System.Exit(1)`,
  `System.Break`, `System.Continue` exactly as the bare forms):
  - `Break` / `Continue` outside a loop is `E2097 BREAK or CONTINUE outside
    of loop` - the loop is looked for in the innermost routine, and an
    anonymous method is one (17.2.1): `for ... do P := procedure begin
    Break end` is E2097;
  - `Exit(value)` where the innermost routine has no result is `E2025`
    (5.6.3);
  - leaving a `finally` part with any of the three is `E2126`
    (`System.Exit(2)` in a `finally` of a function too) - the rule, and
    when the row is said, are 18.2.1's; from an `except` part all three
    are allowed. A `Break` in a `finally` part with no loop around it at
    all is E2097, not E2126.

  dcc64 37.0, 2026-11-23.
- *A loop is found through* `case`, `with`, `if` and compound statements
  (`for ... do case I of 0: Break; else Continue end`, `for ... do with O
  do Break` compile). dcc64 37.0, 2026-11-21.

### 5.6.1 `Break`

| | |
|---|---|
| **Introduced** | Pascal (pre-1995) |
| **Deprecated** | - |
| **Status** | ✅ Current |

Exits the innermost enclosing `for`/`while`/`repeat` loop.

**Grammar**

```ebnf
(* no dedicated production - parsed as CallStatement "Break" *)
```

**Example**

```pascal
for I := 0 to Count - 1 do
  if Items[I] = Target then Break;
```

**Semantics & parsing notes**

- *Binds to* the innermost loop; outside any loop it is `E2097` (5.6).
- *AST:* `Call` with the callee Break - an ordinary call node; the loop it
  leaves is found in semantic analysis.

### 5.6.2 `Continue`

| | |
|---|---|
| **Introduced** | Pascal (pre-1995) |
| **Deprecated** | - |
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

- Lookup and limits: 5.6 (`E2097` outside a loop).
- *`Continue` transfers to the loop's test,* not to its top: in a `for` to
  the counter's step and bound test, in a `for-in` to the next `MoveNext`,
  in a `while` to the condition, and in a `repeat` to the `until` condition,
  which is evaluated and may end the loop (`repeat Inc(I); Continue until
  Done(I)` evaluates `Done` after every pass). dcc64 / dcc32 37.0,
  2026-11-29.
- *AST:* `Call` with the callee Continue, as for Break (5.6.1).

### 5.6.3 `Exit` / `Exit(value)`

| | |
|---|---|
| **Introduced** | `Exit` Pascal (pre-1995) · `Exit(value)` 2009 |
| **Deprecated** | - |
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
  2026-10-30.
  The E2029 is the parser's, at the first comma: one per call however many
  arguments follow (`Exit(1, 2, 3)`, `Exit((1), 2)`, `System.Exit(1, 2)`
  alike), and it replaces the later checks - `Exit(1, 2)` in a `finally`
  of a function is that E2029, not E2126. In a PROCEDURE the same call is
  E2025 alone, no E2029. `Exit(1 2)` (no comma) is E2066 alone. With the
  program's own `procedure Exit(A, B: Integer)` in scope `Exit(1, 2)` is an
  ordinary call and compiles (the rule is the intrinsic's, after 3.3.2
  lookup). dcc64 37.0, 2026-11-22.
  "A procedure" is every block with no result: a constructor, a destructor,
  an anonymous procedure, a nested procedure inside a function (the
  INNERMOST routine decides), a program's main block and a unit's
  initialization section - `Exit(1)` in each is E2025; in a class function
  or an anonymous function it compiles. dcc64 37.0, 2026-11-21.
- Lookup, and the `finally` limit: 5.6.
- *AST:* `Call` with the callee Exit and at most one argument, as for
  Break (5.6.1): the name is bound by lookup (5.6), so no statement node
  of its own - a program's `procedure Exit` makes the same text an
  ordinary call.

### 5.6.4 `goto` and labels

| | |
|---|---|
| **Introduced** | Pascal (pre-1995) |
| **Deprecated** | - |
| **Status** | ⚠️ Legacy |

Unconditional jump to a declared label.

**Grammar**

```ebnf
LabelDeclSection = "label" LabelId { "," LabelId } ";" ;
GotoStmt         = "goto" LabelId ;
LabelId          = Ident | IntLiteral ;   (* a number is a label by its spelling, not its value *)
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

- A label's name where an expression stands starts a labelled statement:
  `L: P := @L;` is `E2029 ':' expected but ';' found`, `I := L + 1`
  `':' expected but '+' found`, at the token after the name (dcc64 37.0,
  2026-12-18); what follows is dcc's recovery. An `asm` block's `L:` and
  its jump operands are the assembler's, not expressions.
- `label ;` and `label A, ;` are `E2029 Identifier or number expected but
  ';' found`; two labels with no `,` between them, `label A B;` or `label 1
  2;`, are `E2029 ',' or ';' expected but identifier found` (`number
  found`) at the second (dcc64 37.0, 2026-12-02). The second is still
  declared (`label L1 L2; begin goto L2; end` is the E2029 and `E2074
  Label declared and referenced, but not set: 'L2'`), but one that repeats
  a label of the list before it is no second declaration: `label L1 L1;`
  is the E2029 alone, while `label L1, L1;` is `E2004 Identifier
  redeclared: 'L1'` (dcc64 37.0, 2026-12-11).
- *`goto` and `label` ARE reserved words* (unlike Break/Continue/Exit).
- *Label declaration:* every target label must be declared in a `label`
  section of the same block. A label is an identifier or an integer literal
  of any form - decimal, hex (`label $A; goto $A;`) or binary (`label %101`),
  with any number of digits (`99999`). dcc64 37.0, 2026-11-29.
  - A numeric label is its SPELLING, not its value: `010` and `10` are two
    labels that one `label 10, 010;` declares side by side, and `goto 10`
    with only `label 010` declared, or `goto 05` for a label `5`, is
    `E2003 Undeclared identifier`. The spelling is compared without regard
    to letter case and to digit separators: `$a` is `$A`, and `1_0` is `10`
    (`label 10, 1_0;` is `E2004 Identifier redeclared: '10'`). dcc64 37.0,
    2026-11-29.
  - A negative or real number is `E2029`; two labels without a comma too.
  - A label set twice is `E2073 Label already defined: 'A'`, at the
    second setting - a nested one too (`A: begin A: ; end`).
  - A label declared and used but never set is `E2074 Label declared and
    referenced, but not set: 'A'`, at the label's declaration; declared
    and never used it is nothing. A label set inside an `asm` block of the
    same routine (`asm L: nop end`, before or after the `goto L`) is set:
    no E2074; an `asm` block of another routine does not count (dcc32
    37.0, 2026-12-02).
  - The table is the ROUTINE's (or the main block's): a `goto` in a nested
    routine to a label of the routine around it is `E2093 Label 'A' is not
    declared in current procedure`, at the `goto`; a label of the outer
    routine set in the nested one is `E2003 Undeclared identifier: 'A'`
    there, and the outer routine's `goto A` then `E2074`. dcc64 37.0,
    2026-12-02 (one program per case). An anonymous method is such a
    routine (17.2.1): a `goto L` in a literal to a label of the routine
    it is written in is the E2093, that label set in the literal the
    E2003 and the E2074, and a literal's own `label` section serves its
    own body (`procedure label L; begin goto L; L: ; end` compiles;
    dcc64 37.0, 2026-12-20).
- *A label's statement may be the empty one* wherever a statement list or
  a statement ends: `L:` directly before `end` (of a block, a `case`, an
  `except` part, the program's `end.`), `until`, `else` (`if C then L:
  else`, a `case` branch `1: L: else`), `except`, `finally`, another label
  (`L: M: end`), after `do` (`while C do L: end`, `on E do L:`), and last
  in a unit's `initialization` part, before `finalization` or `end.` -
  each compiles with no row (dcc64 37.0, 2026-12-10, one program per
  shape). The `finalization` part has no label table of the unit's (1.1.2).
- *Jump restrictions:* never **out of / into** a procedure or function. Into a
  structured statement dcc is more permissive than standard Pascal, and not
  uniformly (dcc64 37.0, 2026-09-26): a `goto` INTO a compound
  statement, a `while` or `for` body or a `case` branch compiles and runs (into
  a `for` body the counter is undefined - W1036 only); one into or out of a
  `try` statement, a `for-in` whose enumerator has a destructor, or a block
  that declares an inline variable of a MANAGED type (a string, a dynamic
  array, an interface, a Variant, a record with a managed field - `var X:
  string;`, `var X := G` for a string `G`; the jump out of the block or into
  it alike) is E2127; a block whose inline variables are not managed (an
  Integer, a class instance, a `ShortString`) is no obstacle, and neither is
  `var X := 'a'`, a Char (a one-character literal infers `Char`; `var X :=
  'ab'` is a string and E2127). The jump compiles; a read after a jump INTO
  the block is W1036. `Exit` and `Break` are not jumps of this kind (dcc64
  37.0, 2026-12-01, probed as `procedure Q; label L1; begin begin var X:
  string; goto L1; end; L1: ; end` with the block's variable varied - typed,
  inferred (`var X := G`, `var X := G + 'a'`), a dynamic array, an Integer,
  an instance, a `ShortString`, `'a'`, `'ab'` -, the label moved into the
  block, and `Exit` / `Break` in place of the `goto`; rechecked 2026-12-02).
  One into either branch of an `if`
  - with or without an `else`, the target in a compound or not - does not
  compile (dcc64 37.0 stops with F2084 Internal Error).
- *A `goto` target is looked up as a label only:* inside `with R do goto Done`
  over a record with a field `Done`, the jump goes to the routine's label
  `Done` (dcc32 / dcc64 37.0, 2026-10-13), and
  with no label `Done` declared the same `goto Done` is `E2003 Undeclared
  identifier: 'Done'` - the field is never a candidate (dcc64 37.0,
  2026-10-31). A
  labeled STATEMENT `Done:` in such a body is different - dcc reads the name
  through the with scope there and fails.
- *AST:* `LabelDecl`, `LabeledStmt { label, stmt }`, `GotoStmt { label }`.

### 5.6.5 `Halt`

| | |
|---|---|
| **Introduced** | Pascal/Turbo (pre-1995) |
| **Deprecated** | - |
| **Status** | ✅ Current |

Terminates the **entire program** immediately - not just the current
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

- Intrinsic (declared in `System`), not a reserved word - found by lookup
  as the other three are (5.6; B.4.3).
- `Halt` optionally takes one `Integer` argument used as the process exit code
  (defaults to 0 when omitted).
- ⚠️ *`Halt` bypasses `finally` blocks but NOT unit finalization* - it does
  **not** unwind the call stack the way a raised exception or a normal return
  would, but it does shut the program down in order: every used unit's
  `finalization` section still runs. With `Halt(3)` called inside a `try` /
  `finally` statement, neither the `finally` part nor any statement after
  the call executes, a used unit's `finalization` section does, and the
  process exit code is 3 (dcc32 37.0; dcc64 37.0, 2026-10-30). The
  `finally` part's own rule is 18.2.1's.
- *Distinguish from `Exit`:* `Exit` leaves only the current routine and still runs
  enclosing `finally` blocks on the way out; `Halt` leaves the whole program,
  runs none of the pending `finally` blocks, and runs the units'
  finalization.
- *AST:* `Call` with the callee Halt, as for Break (5.6.1).

---

## 5.7 The `with` statement

| | |
|---|---|
| **Introduced** | Pascal (pre-1995) |
| **Deprecated** | - |
| **Status** | ⚠️ Legacy |

Opens a scope in which the members of one or more records/objects are accessible
without qualification.

**Grammar**

```ebnf
WithStmt = "with" Expression { "," Expression } "do" Statement ;
(* A target is parsed as a full expression - `with Obj as TSub do`, `with
   R1 + R2 do` over a record's Add operator compile; an operator the
   operands do not have is E2015 (`with not R do`), not a syntax error. What
   a target must be is semantic: the notes below. *)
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

- ⚠️ *The scope.* `with T1, ..., Tn do S` is `with T1 do with T2 do ... S`
  (`with A, B do S` is `with A do with B do S`). A `with` opens, around its
  body only, one scope nested INSIDE every scope that encloses the
  statement; its names are exactly what a member lookup on the target's type
  finds from that place in the code. A name found there is the member; a
  name not found there resolves as it would outside the `with` (3.3.2). What
  follows from that:
  - *A target member outranks EVERYTHING else in scope* - an enclosing
    class's own field, a routine local, a **parameter**, a unit-level
    global, an **inline `var` declared inside the with body itself**
    (`with GR do begin var Shared: Integer; Shared := 42; end` is an error
    when `GR.Shared` is a `string` - the member still won), and even the
    implicit **`Result`** and **`Self`**: inside `function F: Integer`,
    `with R do Result := 'x'` compiles when `R.Result` is a `string`, so
    the member - not the function's return slot - is what that name means.
    This silently shadows locals and fields, the classic `with` bug.
  - *A declaration NESTED in the body is outranked as well:* a nested
    block's inline var, an anonymous method's parameter or local, an `on
    E: T do` variable, a `for var` counter. `with P do begin var X: string
    := 'a'; X := 5; end` (P.X an Integer) compiles and writes P.X; inside a
    `for Tag := ...` loop, `with C do Tag := 7` writes C's inherited Tag,
    so it is no `E2081` - while `with C do K := 7` over a target without K
    still is. dcc32 / dcc64 37.0, 2026-10-13.
  - *So is a used UNIT's name, in qualifier position.* An undotted `uses`
    entry is a name in the outermost scope (1.2.3), and a with member
    outranks it exactly as it outranks a global. In a unit that uses
    `Lib.Footers`, `with Col do with Footers.Add do Value := ...` compiles
    and means `Col.Footers.Add` (dcc64 37.0, 2026-09-19) - there not even
    by outranking: a dotted entry's last segment is no name at all (1.2.3,
    2026-10-01). `System.Footers.X` is unit-qualified all the same: there
    the unit is a LONGER prefix and no member is asked about - only the
    bare head of the chain is subject to the with scope.
  - *The names are a member lookup's, all of them:*
    - inherited members, the implicit `TObject`'s included: with `TMy =
      class(TControl)` declared in the current unit, `C: TMy` and a local
      `Name: Integer`, `with C do Name := 'x'` compiles and `Name` is
      `TControl.Name` - in a plain body, in a `with R, C do` mixed with a
      same-unit record, and inside an anonymous method declared in the
      body (dcc64 37.0, 2026-10-31);
    - the type's HELPER members, by 15.3.3's rules unchanged (a helper
      member hides the type's own of the same name): with `TRecHelper =
      record helper for TRec`, `with R do Bump` calls the helper's method.
      A helper declared in ANOTHER unit counts, and its members outrank a
      same-unit declaration of the same name: with `UHelp`'s `record
      helper for TRec` declaring `function Bump: string` and a unit-level
      `function Bump: Integer` beside the body, `with R do S := Bump`
      compiles and prints `helper` (the control `S := Tag` is `E2010`;
      dcc64 37.0, 2026-10-31). The record may be the unit's OWN, too:
      UMain declaring `TRec`, `function Bump: Integer` and, in its
      implementation `uses`, UHelp - which uses UMain and declares the
      helper - compiles `with R do S := Bump` in UMain's body, the
      helper's (the control `with R do I := Bump` is `E2010`). Which
      helper that is follows the position rule of 15.3.4. dcc64 37.0,
      2026-11-14;
    - only the members the code can SEE (3.3.2's visibility filter): a
      `private` member of a class declared in another unit, or a `strict
      private` one outside its class, is passed over, and the lookup goes
      on in the declaring class's ancestor, then in the next target, then
      in the enclosing scopes. With `TCv = class(TBase) private State:
      Integer; strict private Hid: Integer; end` in unit WA and `TBase`
      declaring a public `State: string`, `with C do Writeln(State)` in
      another unit prints TBase's string, and `Hid` there is the enclosing
      routine's parameter (dcc64 37.0, 2026-11-06);
    - closed over the target's instantiation when it is a generic
      instance: `FThreads: TThreadList<TWorker>` makes `LockList`'s
      declared `TList<T>` mean `TList<TWorker>`, so `with FThreads.LockList
      do` opens `TList<TWorker>`. A bare FIELD or PROPERTY of the target is
      closed the same way as its methods: over `D: TGen<TRec>` with `First:
      T; Data: TArray<T>`, `with D do X := First.Fld`, `with D do Y :=
      Data[0].Fld` and `with D do for var E in Data do` read TRec's
      members, the generic declared in the same unit or in another (dcc64
      37.0, 2026-11-02);
    - whatever unit declares the target's type (`with Zone.StandardDate
      do`, the field's type coming from a unit the body's unit does not
      name).
  - *Several targets nest:* the last target's members win in the body
    (right to left), and a target after the first is resolved INSIDE the
    targets before it, then in the enclosing scope - `with A, B, C do`
    where `B` is a field of `A` and `C` a field of `B`, `with TFoo(X),
    FRect do` where `FRect` is a field of the cast's type. A member found
    there outranks whatever else the name denotes: with a global `mid:
    string` in scope, `with O, mid do W := 7` compiles and means `O.mid`
    (`W` exists only on the field's type), and a later target that also
    names a used unit is the earlier target's field. A bare unit name is
    not a legal target at all.
  - *The scope covers the body only.* A target is evaluated in the
    enclosing scope (and in the earlier targets'), not in its own: `with
    A.B do` resolves `A` and `B` outside.
  - *The scope reaches INTO an anonymous method declared in the body:*
    `with R do P := procedure begin Writeln(X) end` binds `X` to `R.X` and
    captures it.
  - *What follows a target's member after a dot is looked up as anywhere* -
    in the member's own type, and a name that type lacks is `E2003
    Undeclared identifier`, whatever the target is. With `Data: TRA` (a
    record with a field `FA` and no `FB`) a member of the target, `with O do
    I := Data.FB` is E2003 for a class instance `O`, a descendant's and an
    RTL class's descendant's instance, a record, an interface (`Data` a
    property), a function's result (`with MakeO do`), an array's element
    (`with A[0] do`), a constructor's call (`with TDer.Create do`), for the
    last of two targets (`with O, R do`), in a nested `with` and in a
    `begin`-`end` body; `Data.FB := 1` as a target, `PD.FB` through a
    property, `GetD.FB` through a method called with no arguments and
    `Data.FA.Nope` after a field of a simple type alike. dcc64 37.0,
    2026-12-21.
  - *A name NO target has resolves as it would outside the `with`* - in a
    method body that means Self's members, inherited ones included, before
    a unit-level declaration of the method's unit, a predefined name or a
    used unit's declaration (3.3.2). In `TEd = class(TCtl)` (TCtl in
    another unit, with a property `Text`, a public field `Kind` and a
    protected `Insert(const S: string)`), the body `with FCanvas do begin
    S := Text; Insert('x'); Kind := 7 end` - FCanvas's class having none
    of the three, declared in TCtl's unit or in TEd's own - reads
    TCtl.Text (not the predefined file type `Text`), calls TCtl.Insert
    past a unit-level `procedure Insert(A: Integer; B: string)` of TEd's
    unit, and assigns TCtl.Kind past a unit-level `const Kind = '...'`
    (dcc64 37.0).
- ⚠️ *The target is an expression, typed as any expression is* - the forms
  of the table below, the cast to a nested type, the class-reference
  constructor, `inherited Name`, the overload selected by arguments, the
  generic method with written arguments and the generic instantiation as a
  qualifier included. Four rules belong to the with position:
  1. *Only a record, an `object`, a class, an interface or a class
     reference opens a scope.* A target of any other type is `E2018
     Record, object or class type required`, and the members named in
     the body are then `E2003 Undeclared identifier` as well, the scope
     never having opened - each NAME once per routine, at its first use
     (`with P do` over `P: PRec`, `X := 1; X := 2` is one row; `X := 1; Y
     := 2` two). E2018 stands at the `do`, and a first use on that line at
     most 10 columns after it is dropped as a message beside the last one
     (1.3.6): `with P do X := 1;`, `with P do I := X;` (`I` an Integer)
     and `with 5 do X := 1;` are E2018 alone, while `with P do
     Writeln(X);` is two rows, and so is `with P do` followed by `X := 1`
     moved one column further than 10 (dcc64 37.0, 2026-12-01, probed as
     the shapes quoted here and `with P do begin X := 1; Y := 2; end;`, `P`
     a `PRec` and the members undeclared; the column rule 2026-12-02).
     The targets: a literal and `nil` (`with 5 do`, `with nil
     do`), a dynamic or static array (`with V.rgrc do` where `rgrc` is an
     `array of TRect` - indexing it, `V.rgrc[0]`, is what makes the target
     legal), a `Variant`, a procedure type - `procedure`, `procedure of
     object`, an anonymous-method type such as `TProc` - and every simple
     type, even with a helper for
     that type in scope: under `System.SysUtils`, `with S do
     Writeln(Length)` (S a string) is `E2018` plus `E2029` on the
     intrinsic `Length`, and `with I do Writeln(ToString)` `E2018` plus
     `E2003` `ToString` - the helper does not open.
     A value of a FUNCTION type is no such target: it is called (6.6.1),
     and its result is the target - `with F do Free` over `F: function: TObject`
     compiles, and so do the `of object` and `reference to` forms, the
     type named or written in place, and `with FR do I := X` over a
     function returning a record. A result of a simple type is E2018 as
     that type is (`function: Integer`), and a function type with
     parameters is `E2035 Not enough actual parameters` at the target,
     its body then read in the result's scope (dcc64 37.0, 2026-12-02).
  2. *A bare class TYPE NAME or a class reference opens the CLASS scope* -
     the class variables and class methods (15.2.1). A record type NAME
     is no target (`with TRec do` is a syntax error, `E2029`).
  3. *A bare overloaded routine name selects the arity-0 overload* (6.3.3):
     the syntax provides no arguments, and the empty list is what selects
     - it may be an overload the class does NOT declare. In a class that
     overrides `function Bounds(out R: TRect): Boolean` and inherits a
     parameterless `function Bounds: TRect` from two classes up, `with
     Bounds do X := (Left + Right) div 2` opens the TRect, not the nearest
     member's `Boolean`.
  4. *The implicit pointer dereference does NOT apply.* `P.Field` stands
     for `P^.Field` (10.1.1), but `with P do` is `E2018`, followed by
     `E2003` on every member in the body. The `^` is mandatory here.
- ⚠️ *The write rule is the qualifier's, not the with's:* a with target is
  the implicit qualifier of the names it supplies, and exactly the writes
  refused through an explicit qualifier are refused through it - a write
  into a part of an operand that is no variable (the classes of 4.14),
  `E2064 Left side cannot be assigned to`. Parentheses make a target such
  a value: `with (R) do X := 1` opens the scope (no `E2018`) and is
  `E2064` - the members are readable and not assignable. So do a call's
  result (`GetR.X := 1`, `with GetR do X := 1`, a paren-less method
  `R.Me.X := 1`) and a property's value however it is read - `O.PR.X :=
  1` and `with O.PR do X := 1` are `E2064` with `property PR: TRec read
  FR write FR` as with a getter, and so is `O[0].X := 1` through a
  default array property; a field of one of those is a value too
  (`(R).Sub.Y := 1`, `with (R), Sub do Y := 1`), and so is an element of
  a static array value (`(SA)[0].X := 1`, `GetSA[0] := 1`).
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
  `Inc(X)` in `with (R) do` says `E2064` - 4.14's two columns. dcc64
  37.0, 2026-11-13.
- *Two names in the body are never looked up in the with scope:* the
  dispatch name of a named argument (`Ov.Add(Source := X)`, 4.11.3) is the
  OLE call's, never a member or an enclosing name - `with L do
  Ov.Add(Nonexistent := 1)` compiles - and a `goto` target is a label
  (5.6.4). dcc32 / dcc64 37.0, 2026-10-13.
- *The target forms* (dcc 37.0); they compose - `with FindData(V)^ do` is
  call, pointer result, dereference:

  | form | example | notes |
  |---|---|---|
  | variable / field / parameter | `with Rec.Field do` | |
  | property | `with Canvas do` | including an INHERITED one, and a bare redeclaration (`property Items;`), which has no type of its own - 13.1.4 |
  | parameterless function call | `with GetRecord do` | the RESULT type; if the name is OVERLOADED, the arity-0 overload (rule 3) |
  | constructor call | `with TFoo.Create do` | the CLASS, not a result type; both spellings (`TFoo.Create`, `TFoo.Create(Self)`) |
  | typecast | `with TVarData(X) do` | the cast's TYPE, not the callee's - a cast and a call look alike, what the name resolves to decides; the type may be a NESTED one named through its outer type, of another unit too (`with TOuter.TInner(X) do`) |
  | `as` cast | `with Obj as TSub do` | |
  | dereference | `with P^ do` | the POINTEE, chasing alias chains (`PAlias = PRec = ^TRec`); the pointer type may be written INLINE on the variable's own declaration (`P: ^TRec`) |
  | index | `with Arr[I] do` | element type, or a default array property, one the class merely INHERITS included (`with Coll[I] do`); a comma list peels ONE LEVEL PER INDEX - `with M[I, J] do` over `TMatrix = array of TRow; TRow = array of TRec` opens TRec, not TRow |
  | member chain | `with P^.rgrc[0] do` | each selector as in any expression |
  | `inherited Name` | `with inherited Canvas do` | 12.1.2 - the member is looked up from the ANCESTOR of the enclosing method's class, never from the class itself |
  | class reference | `with C do` where `C: class of TBase` | exposes TBase's class vars and class methods (rule 2) |
  | bare class TYPE NAME | `with TBase do Tick` | same reach as the class reference - legal, though the target is a TYPE rather than a value |
  | interface-typed designator | `with I do Go` | |
  | parenthesised designator | `with (R) do` | a value: the write rule above |
  | function call WITH arguments | `with GetRec(I) do` | the RESULT type of the overload the ARGUMENTS select (6.3.5) - not of the nearest declaration of the name; a constructor with arguments is still the CLASS |
  | generic METHOD, type arguments written | `with TFactory.Make<TImage>(Owner) do WrapMode := ...` | the result type with the written arguments substituted - `T` is TImage here (16.5.1); when they are not written they are inferred from the arguments the same way |
  | generic CLASS instantiation as the qualifier | `with TFactory<TLayout>.Make(P) do StyleName := ...` | a static class function's `T` result closed over the instantiation - TLayout |
  | member chain through an OUTER target | `with Col do with Footers.Add do` | `Footers` is a member of the outer target, resolved by the outer with scope; the inner target types from there - including when `Footers` also names a used unit (the qualifier rule above) |
- *AST:* `WithStmt { targets: Designator[], body }`.

---

## 5.8 Flow analysis of a body

When a routine's body is complete the compiler follows the values of its
simple variables through it and reports three things: a value stored that
nothing reads (`H2077`, 5.8.3), a variable read that some way to the read
never assigned (`W1036`, 5.8.4; a function's Result at an exit is `W1035`,
5.8.5), a `for` loop's counter read after the loop (`W1037`, 5.8.6). They
are one analysis: one set of variables (5.8.1), one notion of a statement's
ways out (5.8.2), one place where its settings are read (5.8.7). Both
compilers give the same rows unless said (dcc64 / dcc32 37.0, 2026-11-29);
the messages' items are appendix
[C.2.36 - C.2.38 and C.4.1](C-diagnostics.md).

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

| | |
|---|---|
| **Introduced** | Pascal (pre-1995) |
| **Deprecated** | - |
| **Status** | ✅ Current |

Which bodies are analyzed and which of their variables are judged. Every
message of 5.8 is said of a judged variable only; of any other the analysis
says nothing.

**Example**

```pascal
procedure P;
var
  A, B: Integer;
  S: string;
begin
  S := 'x';        // a string is never judged: no H2077
  Use(A);          // W1036 Variable 'A' might not have been initialized
  Use(B);          // silent: the address of B is taken below
  ByVar(B);        // procedure ByVar(var X: Integer)
end;
```

**Semantics & parsing notes** (dcc64 / dcc32 37.0, 2026-11-29)

- *A body* is a routine's, an anonymous method's (each on its own - a nested
  routine and an anonymous method are bodies of their own), a unit's
  initialization part, its finalization part, a program's main block.
- *Judged* are the variables of a simple type:
  - a local variable (`var` section or inline, 3.1.3) and a **value**
    parameter of an ordinal type (integer of any size, Boolean, character,
    enumeration, subrange), a real type (`Single` .. `Extended`, `Currency`,
    `Comp`, `Real48`), a pointer (`PChar` too), a class, a class reference,
    a procedural type; a method pointer for W1036 alone (no H2077 for it,
    and no W1035 for a method-pointer Result);
  - a function's Result of such a type; it is named by the function in the
    messages - `'F'`, `'TCls.M'`, `'Unit1.TGen<T>.M'`, `'Outer.[0]'` for an
    anonymous function - exactly as H2164 names the routine (3.3.3);
  - an inline `var X := E` and an inline `const` (their declaration is the
    store: `var W := 5;` never read is `H2077 Value assigned to 'W' never
    used` at the declaration - `var S := 'a'` declares a Char; `var X :=
    P` over a procedure `P`, with parameters or none, holds the
    procedure and is judged the same way - H2077 when never read, dcc64
    37.0, 2026-12-16 - where `var X := F` calls the function);
  - a variable, a value parameter and a Result **of a type parameter's
    type** (`procedure TGen<T>.M(A: T); var W: T;`), in the generic's own
    body and whatever the constraint (none, `class`, `record`,
    `constructor`, an interface) - a method's own type parameter alike:
    `A := W;` with nothing after it is H2077, `F := W;` over an unassigned
    `W` is W1036, a function that never assigns its `T` Result is W1035;
  - a variable of a unit's `implementation` section, or of a program, **every
    name of which stands in that one body** - an initialization part or the
    main block; one a routine names, or two parts name, is never judged, and
    neither is one named in the **finalization** part alone (`finalization
    U1 := U1;` is silent where the same line in the initialization part is
    H2077);
  - the variable of an `on E: T do` handler: assigned where its handler
    starts, a class reference like any other after that (`on E: Exception
    do E := nil;` is H2077, `E := nil; Use(E.Message);` is not);
  - the `Self` of a method of a class or a class helper - a `procedure`
    or a `function`, a `class` one too - a value parameter like any
    other: `procedure C.M; begin Self := nil; end;` is `H2077 Value
    assigned to 'Self' never used`, and `Self := nil; Self := nil;` is
    a row each. Not the Self of a constructor or a destructor, nor of a
    method of a record, an object or a record helper (dcc64 37.0,
    2026-12-18). Nothing is special about it: its stores and reads are
    every variable's (5.8.2 - 5.8.4), and what reads it is the qualifier
    rule of 5.8.4, Self being the qualifier of every member named alone
    - a member of an ancestor declared in another unit included (`Name`,
    `Owner`, `Free`) - and of `inherited`, with a name or alone. So
    `Self := nil; Self := C.Create; Use(F);` reports the first store,
    `X := Self; Self := nil; X.F := 1;` the store, a class helper's
    `Self := nil;` too; a member through another object (`GO.F`, `C.K`,
    `with GO do F`) reads no Self; the cascade of 5.8.3 takes the reads
    of Self with a dead store (`Self := GO; V := F;` with `V` unread
    reports both stores, `V := F; Use(F2)` keeps the first); and a nested
    routine or an anonymous method that names Self, a member or
    `inherited` leaves Self not judged at all, as any variable named in
    one (`N; Self := nil;` with `N` naming `F` is silent), while one that
    names none of them is a call like any other (`Self := nil; N;` is
    H2077). Probed on 85 bodies (dcc64 37.0, 2026-12-20).
- *Never judged*: a set, a record, a static array, a string of any kind, an
  interface, a `Variant`, a dynamic array, a method reference, a file; a
  `var`, `out` or `const` parameter; a variable declared `absolute` and its
  target; a `threadvar`.
- ⚠️ *A variable whose address is taken anywhere in the body is not judged
  at all - not even its uses before that point*: `@V`, an argument for a
  `var`, `out`, untyped or `const [Ref]` parameter (`Use(V); ByVar(V);`
  is silent about the first line), and the operand of an intrinsic of
  the by-reference or of the address family of 4.14 - `FillChar(V, ..)`,
  `Move` (its source and its destination), the error position of `Val`,
  the buffer and the result count of `BlockRead`, `AtomicIncrement(V)` /
  `AtomicExchange(V, ..)`, `Initialize(V)` / `Finalize(V)` of the
  variable itself (dcc64 37.0, 2026-12-20). The same holds for
  - a variable named in a nested routine or an anonymous method, a function's
    Result included;
  - a variable cast to a record or an array type (`LongRec(V).Lo := X`,
    `Int64Rec(Result).Hi := Y` - the cast names its memory);
  - a real cast through **another name of its own representation**:
    `Double(V)` over a `TDateTime`, a `Real` or a `TDate`, `TDateTime(V)`
    over a `Double` - and `Extended(V)` over a `Double` or the reverse for
    the 64-bit compiler, whose Extended is a Double. A cast through the
    variable's own type's name (an alias of it too) or to another
    representation - `Double(V)` over a `Comp`, a `Real48`, a `Single`, a
    `Currency` - is a conversion of its value: a read like any other (81
    pairs, both compilers);
  - a variable that is no character and no pointer to characters cast to a
    string type (`string(P)` over a `Pointer`, a `PByte`, a class, a
    NativeInt). Over a `Char`, an `AnsiChar`, a `PChar`, a `PAnsiChar` or a
    `PWideChar` the cast to any string type is a conversion - a read;
  - a variable assigned to a property whose setter takes its value by
    reference (`procedure Set_Weight(var Param1: Single)`, as an imported
    type library may declare it): the assignment passes the variable;
  - the Self of a helper method called on it (`I.SetBit(3)`).
- ⚠️ *Only 31 variables of a body are judged* - by both compilers (H2164's
  limit, 3.3.3, is dcc32's alone). The compiler numbers the variables of a
  body and judges the first 31: the most used first (a name inside a loop
  counts more; a variable named three times is judged where the 31st of
  those named once is not), parameters before locals at the same use, then
  declaration order. One number each: Self of a method (named or not),
  every named parameter (a `var` one too), every named local of a judged
  type, an inline variable, a `for` counter, the `E` of an `on` clause, a
  Result some statement names; one more for a `for` whose bound is no
  literal, one for a `with` over an expression, two for a `for .. in` over
  a dynamic array. A string, a record and a variable whose address is taken
  take none. A Result no statement names is numbered last: `function F:
  Integer; var V1 .. V31: Integer; begin V1 := 1; ..; V31 := 31 end` reports
  31 dead stores and no W1035; with 30 variables it reports both. There is
  no second range (H2164's resumes at the 128th). The compiler's own
  temporaries for casts, `is` and string operations take numbers too.
  Not determined: the full list of those temporaries - in a body within a
  few variables of the limit a simple local may not be judged.
  The limit is the compiler's own and no rule of the language: what is not
  said of a variable past it is as true as what is said of one among the
  31. The same body compiled with the other variables taken out - every
  line kept - gets the row: the function above, cut down to its Result and
  a few of its locals, gets its W1035 (both compilers).
- *A body with a label is analyzed too* (both compilers; the jumps are
  followed, 5.8.2), *and so is one with an `asm` statement* (the 32-bit
  compiler; the 64-bit one takes no `asm` statement in a body); a
  routine written in assembler is not. The `asm` statement is read as one
  that falls through, whatever it holds (a `jmp`, a `ret`), and **a
  variable it names is not judged at all** - `mov eax, V`, `mov V, 1`, `lea
  eax, W`, `mov eax, offset V`, Result by `mov Result, 1` or `mov @Result,
  1`. A function whose `asm` statement loads its value with no name of
  Result (`mov eax, 1`) is W1035.
- *AST:* none - the analysis reads the statement tree of the body.

### 5.8.2 How a statement is left

| | |
|---|---|
| **Introduced** | Pascal (pre-1995) |
| **Deprecated** | - |
| **Status** | ✅ Current |

The ways out of each statement as the analysis reads them. Where its
reading differs from what the code does, the note is marked ⚠️.

**Example**

```pascal
type
  TE = (eA, eB);

procedure P(E: TE);
var
  W: Integer;
begin
  case E of
    eA: W := 1;
    eB: W := 2;
  end;
  Use(W);
end;               // W1036 Variable 'W' might not have been initialized
```

**Semantics & parsing notes** (dcc64 / dcc32 37.0, 2026-11-29)

- ⚠️ *The body is read twice.* The first reading is of the statements as
  they are written, the second of the code they make; they differ on four
  constructs (dcc64 37.0, 2026-12-20):

  | construct | first reading | second reading |
  |---|---|---|
  | a `case` whose labels list every value of an enumeration or a subrange | complete | has the way of a selector that matches no label |
  | a noreturn call, `Halt` or an assertion that always fails, nested in a statement of a try block | ends the flow | returns |
  | an `Exit` in the list of a `while` over a run-time condition | ends the flow | the statements after it are read |
  | `goto` | ends the flow; a label takes what runs into it | followed as written |

  W1036 and W1035 take the first reading, whose rows stand at the read
  (5.8.4) or at the `Exit` (5.8.5); the second reading adds a row only
  for a variable that has none yet - one row a variable in all -, at the
  line of the routine's final `end` (a main block's at its `end.` line),
  and a W1035 after the `end`, only when the first reading found no
  place. **H2077 takes the second reading alone**: `W := 0; case E of eA:
  W := 1; eB: W := 2; end; Use(W);` reports no dead store, where its
  Boolean twin (`case B of False: .. True: ..`) reports `W := 0`. The
  notes below say where a construct is one of the four.
- *Over these ways the messages are the two classic flow problems.* H2077:
  no way from the store reaches a read of the variable before another
  store or the body's end - liveness, computed backward. W1036: some way
  to the read holds no store - "maybe unassigned", computed forward. 26
  bodies that are no example of this chapter were predicted so, 26 of 26
  (dcc64 37.0, 2026-12-20); 5.8.3 and 5.8.4 say where the compiler
  departs from it.
- *What ends a statement list,* and what is said of the statements after
  it in the same list (dcc64 37.0, 2026-12-20):

  | the list goes on after | a read of an unassigned variable there | a store before it that only those statements read |
  |---|---|---|
  | a bare `Exit;` | W1036 at the read | alive |
  | `Exit(E)` | W1036 at the read | dead: H2077 |
  | `raise`, a noreturn call, `Halt`, `Break`, `Continue`, `goto` | nothing | dead: H2077 |

  (`V := 1; Exit; Use(V);` reports nothing, `Exit; Use(W);` W1036 for a
  never-assigned `W`, `V := 1; Exit(2); Use(V);` and `V := 1; Abort;
  Use(V);` the store.) After `if C then Exit else Exit;` nothing is said.
- *Sequence, `if`, `case`.* Both arms of an `if` are ways; a `case` with no
  `else` has the way of a selector that matches no label.
  - ⚠️ *A `case` whose labels list every value* has no such way when they
    cover everything the selector's storage holds - `False` and `True` of a
    Boolean, `0 .. 255` of a Byte, the whole range of a Char, a ShortInt, a
    Word, an Integer. When they cover every value of an **enumeration or a
    subrange** it is the table's first row: W1036 says nothing at the
    read, and the open way is reported **at the line of the routine's
    final `end`** (`case E of eA: W := 1; eB: W := 2; end; Use(W);` is
    `W1036 Variable 'W' ...` at `end;`); a function whose every
    enumeration value assigns Result still warns W1035.
- *A constant condition is folded first* (the folding of 3.3.3): `if True`,
  `if False`, `while False` (the loop is no code), a `for` over an empty
  constant range (`H2135`), `while True` (left by its `Break`s alone).
- *Loops.* A `while` and a `for` whose bounds are not both constants may run
  zero times; a `repeat` runs once; a `for` over constant bounds that hold a
  value (`1 to 3`, `3 downto 1`, `0 to High(StaticArray)`) and a `for .. in`
  over a static array run at least once. A `for .. in` over anything else -
  a dynamic array, a string, a set, a class or record with an enumerator -
  may run no time.
- *`Break`, `Continue`* leave to the loop's end and head; what follows them
  in the same statement list is not reached.
  ⚠️ *A `repeat` whose body never reaches its `until`* - a statement of
  its own list is an `Exit`, a `raise` or a call that does not return, and
  it holds no `Break` - is read as a loop that never completes, a
  `Continue` in it or not: the body's end is not a place Result is read or
  found unassigned. In `Result := 0; repeat if C then Continue; Result :=
  1; Exit; until D; Result := 3;` both outer stores are dead and no W1035
  is said with neither of them, although the `Continue` does reach the
  `until` (5.6.2). For every other variable the statements after the loop
  are read as the code runs them (`V := 0; repeat if C then Continue; V :=
  1; Exit; until D; Use(V);` keeps the first store, and an unassigned `V`
  there is W1036 at the read), and such a store of Result keeps the reads
  of its right side (`Result := V` after the loop is dead, the store of
  `V` before it is not).
- *`raise`, `Halt`, `RunError`, a call of a `noreturn` routine (6.8 -
  `Abort`, `RaiseLastOSError`, `System.Error`, a user's)*: nothing
  follows. An overloaded noreturn routine named with no arguments
  (`RaiseLastOSError;`) is one when every overload is; `Halt` and
  `RunError` written through the unit's name (`System.RunError(N)`) are
  the same.
  ⚠️ *Inside a `try` statement a noreturn CALL ends the flow only where it
  is a statement of the try block itself* (`try Fatal; finally .. end`).
  Nested deeper - the branch of an `if` or a `case`, the body of a loop; a
  plain `begin .. end` of the try block is the block itself - it is the
  table's second row: `try if C then Result := 1 else Fatal; finally ..
  end; end;` is W1035, a `Result := 0` before that `try` is not a dead
  store, and a variable assigned in the other branch is W1036 at the
  routine's `end` line, while a variable none of the ways assigned is
  reported at its read's own line (the first reading's row). A `raise`
  statement in the same place does end the flow. `Halt` and a failing
  assertion follow the call's rule. In a handler or a finally part
  nothing is added: `finally if C then V := 1 else Fatal; Use(V); end`
  says nothing.
- ⚠️ *An assertion that always fails* - `Assert(False)`, `Assert(False,
  'text')`, `System.Assert(False)`, a condition that is a constant False
  (`Assert(KF)`, `Assert(1 > 2)`) - is such a call **only with assertions
  on and optimization on**: then `Result := 0; Assert(False); end;` reports
  the store (H2077), `Assert(False); end;` in a function reports no W1035,
  a variable first read after it is not W1036, and inside a `try` it
  follows the rule of the noreturn call above.
  - The assertions switch (`{$C}` / `{$ASSERTIONS}`) is read at the
    **token after the call**: `Assert(False, 'x') {$C-} ; {$C+}` is off,
    `Assert(False, 'x' {$C-} ) {$C+} ;` is on. With assertions off the
    statement is no code.
  - The optimization switch (`{$O}` / `{$OPTIMIZATION}`) is read where
    the body's settings are (5.8.7) - at the token after the final `end`
    of the outermost routine: `{$O-}` around the statement or before the
    routine's `begin` changes nothing, `end {$O-} ;` turns it off, a
    nested routine answers to the outer one's `end`. With optimization
    off the assertion is a call like any other and the statements after it
    are reached: `function F: Integer; begin Assert(False); end;` is
    W1035, a variable read after the assertion is W1036, and `Result := 0;
    Assert(False);` reports nothing: a project compiled with optimization
    off reads every such assertion as an ordinary call.
  - An assertion whose condition is not a constant is a call like any
    other.
- ⚠️ *`Exit` leaves the body - but the statements after it in its own list
  are read as code it runs into*, by the table above: for W1036 after
  either form, for H2077 after a bare `Exit;` alone.
  ⚠️ *One exception: the FIRST statement of a try block.* An `Exit(E)` or a
  `Halt` that opens the block of a `try .. finally` or `try .. except` (alone
  or inside a leading `begin .. end` of it) lets the statements after it in
  its list read the stores made before the `try`: `B := 1; try Exit(0);
  Use(B); finally end;` reports nothing for `B`, and so with `except`. The
  flow does not go on past the statement - `B := 1; try Exit(0); finally
  end; Use(B);` reports the store. Not when the statement is not the first
  (`try Use(2); Exit(0); Use(B); finally ... end` reports `B`), nor for a
  `Halt` before an empty finally part (`try Halt; Use(B); finally end`
  reports `B`; with a statement in the part it does not), nor for a
  `raise`. dcc32 37.0, 2026-12-11.
  *Inside a loop the innermost loop decides*, whatever encloses it (120
  probed bodies):
  - a `repeat`, a `for .. to` / `downto`, a `for .. in` over a static
    array, a `while True`: as outside a loop - the statements after the
    `Exit` in its list are read on, a read of an unassigned variable is
    W1036 at its own line, the `Exit` is W1035's place at its own line;
  - a `while` over a run-time condition, the `Exit` in the loop's own list
    or in a block, a try block or a `with` of it: the statements after it
    are read **in the second reading** alone (the third row of the
    readings' table) - W1036 at the routine's `end` line
    (`while C do begin Exit; Use(W); end`), and the `Exit` itself is
    W1035's place only there (`while C do begin Use(1); Exit; Result := 1;
    end; Result := 2;` is W1035 after the `end`). What those statements
    assign goes on to the loop's condition and past the loop, not into
    its body again: `Exit; Use(W); W := 1;` reports the store, `Exit;
    Result := 1;` before the body's end does not, and neither does
    `Exit(False); Dec(I);` under `while I >= 0 do`. With a `Break` in the loop's body, or under an `if` or a `case`
    of the loop, the statements are read on at their own line;
  - a `for .. in` over a dynamic array reports such a read at the `for`
    line.
- *`try .. finally`.* The finally part runs on every way out of the block:
  after it, to the enclosing handler, to where an `Exit` / `Break` /
  `Continue` leads.
- *`try .. except`.* A handler is entered from any point of the block. An
  `on` list with no `else` lets other exceptions pass to the enclosing
  handler.
  ⚠️ *An `on` list with no `else`, inside a loop, is not read exactly*
  (dcc64 / dcc32 37.0, 2026-12-21, about 100 bodies; the mechanism is not
  derived - what follows is as far as the probes go). The value a
  variable has at the top of the loop's body is read as reaching the
  statements after the `try` statement, past the stores its block and
  its handlers make:
  - *H2077* - a store whose value reaches the top of the body, one before
    the loop or one at the body's end, stays alive when the variable is
    read after the `try` statement (in the loop, in its test, after the
    loop), though the block and every handler store it: `F := False;
    repeat try F := Cond; except on EAccessViolation do F := True; end;
    until F;` reports nothing;
  - *W1036* - a variable unassigned before the loop is reported at that
    read though the block and every handler assign it: `repeat try V :=
    1; except on E: EAbort do V := 2; end; Use(V); until C;` is W1036 at
    `Use(V)`.

  A store in the body before the `try` is judged as anywhere else
  (`repeat F := False; try .. end; UseB(F); until C;` reports it, and no
  W1036 follows such a store), and so is one between the `try` and the
  read. All of these hold where it happens:
  - the loop is a `repeat`, a `while` (`while True` too), a `for` with a
    bound that is no constant (either one), or a `for .. in` over a
    dynamic array, a string, a set or an enumerator. A `for` over two
    constant bounds (`1 to 3`, `1 to 1`, `3 downto 1`, `'a' to 'c'`, `0
    to High(StaticArray)`) and a `for .. in` over a static array are
    read exactly - unless one of the first kind stands around it or
    between it and the `try` (`repeat for I := 1 to 3 do begin try ..`
    and `for I := 1 to 3 do repeat try ..` are both read so; a store
    between the two loops is then judged by the loop of the first kind:
    `repeat F := False; for I := 1 to 3 do ..` reports it, `for J := 1
    to 3 do begin F := False; repeat ..` does not). A loop a `goto`
    makes is none;
  - the `try` statement stands anywhere in the body: in a block, under
    an `if`, in the block of another `try` of the body;
  - a handler can complete. Where every handler ends in a `raise`, an
    `Exit`, a `Break`, a `Continue` or a noreturn call the statement is
    read exactly; a handler that raises under a condition, or one that
    raises beside one that completes, changes nothing;
  - the list the `try` stands in does not end in an unconditional
    `Break` or `Continue` (an `Exit` there, or a `Break` under an `if`,
    changes nothing).

  With an `else` part, with a bare `except` and for `try .. finally`
  the statement is read exactly, as all of them are outside a loop.
- *`goto`.* Followed as written (70 probed bodies).
  - *H2077*: a store is read by whatever the code reaches from it through
    the jumps - `V := 1; if C then goto L; V := 2; L: Use(V);` reports
    nothing, `V := 1; goto L; L: V := 2;` both, a jump back is a loop
    (`V := 0; L: V := V + 1; if C then goto L;` reports both lines, as the
    in-place store of a loop). The statements after a `goto` are not read
    as code it runs into (`V := 1; goto L; Use(V); L:` reports the store -
    unlike an `Exit`), and the cascade (5.8.3) does not cross a jump: `W :=
    1; goto L; L: V := W;` reports the second store alone.
  - *W1036 / W1035*: the first reading ends the flow at a `goto`; a label
    takes what runs into it. A jump to the statement that follows anyway
    is no jump - `goto L; L: Use(V);`, and a `goto L` that ends each branch
    of the `if` before `L:` - so a read there is reported at its own line.
    The second reading follows the jumps: what a jump brings unassigned to
    its label is reported at the routine's `end` line - `if C then goto L;
    V := 1; L: Use(V);`, `goto L; V := 1; L: Use(V);`.
  - ⚠️ A label that only a jump BACK reaches (`goto M; L: Use(V); Exit; M:
    if C then V := 1; goto L;`) is read in the first reading with what the
    jump brings: the row stands at the read.
  - ⚠️ *A label nothing runs into, after a jump* (dcc64 37.0, 2026-12-18,
    30 bodies). Where the flow before a label ended at a jump - a `goto`,
    a `Break`, a `Continue`, a `while True` no `Break` leaves, an `if`
    whose every branch ends so - the first reading takes the label with
    what the jumps to it bring, and counts as assigned what was stored
    where the flow ended and in the statements after it that nothing
    reaches. A read there is reported at its own line when that leaves
    the variable unassigned: `if C then goto L; goto M; L: Use(B); M:`,
    `while True do begin if C then goto L; end; L: Use(B);`, `if C then
    goto L; goto L; Use(1); L: Use(B);`, `while C do begin if C then goto
    L; Break; L: Use(B); end` (`Continue` alike), `if C then goto L; if C
    then begin B := True; goto M; end else goto M; L: Use(B);` (stored on
    one branch only). Where the stores do assign it, the first reading is
    silent and the second reports at the `end` line: `if C then goto L;
    B := True; goto M; L: Use(B);` (with H2077 for the store), `goto L;
    B := False; L: Use(B);`, `if C then goto L; B := True; while True do
    ; L: Use(B);`. A `raise`, `Halt` and `Exit` are no such jump: `if C
    then goto L; raise E; L: Use(B);` and the same with `Halt(1)` report
    at the `end` line. A jump into a loop's body is read by the loop's
    test after the body (5.8.4): `goto L; while B do begin L: Use(1);
    end;` is W1036 at the `while` line, `goto L; repeat L: Use(1); until
    B;` at the `until` line, and `goto L; while B do begin L: B := False;
    end;` is silent.
  - ⚠️ *The goto that ends the flow, to a later label.* Where the flow
    ends at a `goto M` of a statement list (alone, or the last statement
    of a block in it) and `M` is a label later in that list, the first
    reading brings to `M` what the goto leaves unassigned - less what is
    stored after it where no way reaches, as above - however `M` is
    reached: run into from an earlier label, after a bare `Exit`, by
    jumps alone. A read of such a variable from `M` on, before a store,
    is W1036 - **at the first read of the variable in the text after the
    goto**, whatever that read finds: `if C then begin B := True; goto L;
    end; goto M; L: Use(B); M: Use(B);` is W1036 at `L:`'s line (where B
    is assigned), `.. goto M; L: Use(1); M: Use(B);` at `M:`'s, `.. goto
    M; Use(B); L: Use(1); M: Use(B);` at the read no way reaches, `L:
    Use(B); B := False; Use(B); M: Use(B);` at `L:`'s line. One row per
    variable, each at its own first read (`L: Use(B); Use(E); M: Use(E);
    Use(B);` - `B` at `L:`'s line, `E` at the next). Nothing is said of a
    variable stored at `M` before any read, nor of one read only before
    `M` (`L: Use(E); M: Use(B);` - `B` alone, at `M:`'s line), nor of a
    read before the goto. A jump under an `if` (`if D then goto M;`) does
    not end the flow: what it brings is the second reading's, at the
    `end` line. (dcc64 37.0, 2026-12-20, 32 bodies.)
  - A `goto` out of a `for` loop is no `Break` for W1037 (5.8.6).
  - An `Exit` right before a label: after a bare `Exit;` the label is
    read on with what the Exit left (`if C then begin V := 1; goto L; end;
    Exit; L: Use(V);` is W1036 at the read); after `Exit(E)` it is not
    where a jump reaches the label too (the same body with `Exit(-2)` says
    nothing), and it is where none does (`Exit(1); L: Use(W); .. goto L`).

### 5.8.3 `H2077 Value assigned to '%s' never used`

| | |
|---|---|
| **Introduced** | Pascal (pre-1995) |
| **Deprecated** | - |
| **Status** | ✅ Current |

A store to a judged variable (5.8.1) whose value no way (5.8.2) reads
before the next store or the end of the body.

**Example**

```pascal
procedure P;
var
  V, W: Integer;
begin
  W := 1;          // H2077 Value assigned to 'W' never used
  V := W;          // H2077 Value assigned to 'V' never used
end;
```

**Semantics & parsing notes** (dcc64 / dcc32 37.0, 2026-11-29)

- *A store* is an assignment to the bare variable (`V := E`, Result by
  `Result := E` or the function's own name), an inline declaration with
  a value, and the operand an intrinsic WRITES (the family of 4.14):
  `Inc(V)` / `Dec(V)`, the variables of `Read` / `Readln`, `New(V)`,
  `GetMem(V, N)`, the value of `Val(S, V, Code)`. An operand an intrinsic
  takes by reference is no store: the variable is not judged (5.8.1). A `for`
  statement's own assignment of its counter is never reported, but it ends
  the store before it (`I := 0; for I := ..`). A write through the variable
  (`V.X := 1`, `P^ := 1`) reads it.
- *It is dead when no way from it reads the variable before the next store
  or the body's end.* At the end only Result is read - and only when the end
  is reached: in `Abort; Result := 0; end;` the store is dead, in `if Ok
  then Result := 1 else begin RaiseLastOSError; Result := 0; end; end;` it
  is not (the end follows the `if`).
- *One row per dead store*, at the line the statement begins on, stores in
  loops and in code no way reaches included.
- ⚠️ *The cascade.* A dead store whose right side makes **no call** is
  removed whole, and the names in it are no reads: `W := 1; V := W;` with
  `V` never read reports both, and W1036 says nothing of an unassigned `W`
  there. A right side with a call stays, and so do its reads (`V :=
  Fn1(W)`). No call: a field, a property read from a field, a dereference,
  an index, a cast between simple types, `Ord Chr Odd Succ Pred Sqr Lo Hi
  Swap Assigned SizeOf High Low`, `Length` of a string or an array, `Abs`
  of an integer, `in`, the
  integer and real operators, a call of an `inline` routine whose body
  makes none once it is expanded in place (`V := Inl(W)` for `function
  Inl(A: Integer): Integer; inline; begin Result := A + 1; end`) - but an
  argument whose value the expanded body TESTS is read all the same: a
  test (an `if` or `while` condition, a `case` selector, a `for` bound,
  an `until`) is not removed with the store, nor what it is computed from,
  through the body's variables and `Result` (`Result := A; if Result > 5
  then Dec(Result);`, `case A of`, `for K := 1 to A do`, `while Result > 5
  do` keep the read of an unassigned `W` in a dead `V := Inl(W)`; `Result
  := A; if G > 5 then Inc(Result);` and `for K := 1 to 3 do Result :=
  Result + K;` do not). `System.UpCase` tests its argument (`C :=
  UpCase(C)` over an unassigned Char or AnsiChar is H2077 and W1036;
  dcc64 / dcc32 37.0, 2026-12-15) -, an
  inline `if` whose condition and branches make none (`V := if B then 1
  else 2` dead drops the read of an unassigned `B`; `if B then Random(2)
  else J` keeps the reads of `B` and `J`), and `as` / `is` whose left
  operand's class already is the class named on the right or descends
  from it (`O as TObject` and `O is TObject` over a TObject, `S as TCls`
  over a descendant TSub). A call: a routine, a method, a property's
  getter, a constructor, a cast of an object to an interface (`X :=
  I(O)` dead keeps the read of an unassigned `O`; dcc64 37.0, 2026-12-15),
  `Sqrt Sin Cos Int Frac`, `Length` of a `PChar` /
  `PAnsiChar` or of a character (`I := Length(P)` dead keeps the read of
  an unassigned `P`), a downcast `as` (`O as
  TCls` over a TObject) and an `as` over a class reference value (`O as
  C`). A pointer cast to a dynamic array reads the pointer like
  any cast (`D := TArray<Integer>(P)`), and `var P := nil` declares a
  Pointer judged like any other. By platform: `Trunc`, `Round`, the downcast `is` and `is` over a
  class reference value, and a 64-bit `* div mod shl shr` are calls for
  the 32-bit compiler alone. Not modelled, an oddity of the 64-bit
  compiler: the difference of a pointer to 1-byte elements and itself
  keeps its read (`I := PA - PA` over a `PAnsiChar`, `PB - PB` over a
  `PByte` are W1036 for the pointer; `PC - PC` over a `PChar` and `PA -
  QA` are not; dcc64 37.0, 2026-12-15). (dcc64 / dcc32 37.0, 2026-12-02: `procedure
  Q; var O: TObject; begin O := O as TObject; end` is H2077 alone, `var
  O: TObject; C: TCls; begin C := O as TCls; end` H2077 and W1036 for
  `O`.)
- ⚠️ *Inside a loop the cascade stops at the back edge* (and at a `goto`,
  5.8.2): what is alive around the loop stays alive. `W := 0; while C do begin V := W; W := W +
  1; end;` reports `V := W` alone, two variables that read each other
  around a loop are both alive; within one iteration the cascade holds.
- ⚠️ *A store made in place does not read its own variable* unless the
  variable is read afterwards: `Inc(V)` / `Dec(V)` of any ordinal or
  pointer - an integer of any size (Int64 too), a character, an
  enumeration, a Boolean, a subrange -; `V := V op X` with `V` the left
  operand of `+ - * div mod shl shr and or xor` or the right one of `+ *
  and or xor`, `V := Succ(V)` / `Pred(V)` - for an integer of at most 32
  bits, a character, a pointer, `X` not naming `V`. `V := 0; while C do V
  := V + 1;` reports both lines, so does `E := eA; Inc(E);`. Every other
  self-reading store reads: `V := F(V)`, `N := N.Parent`, `V := 1 - V`, `V
  := -V`, `V := V + V`, `V := Abs(V) + 1`, `V := V + 1` over an Int64, a
  real, a Boolean, an enumeration - in a loop none of them is dead.
  - Under the checking switches, read at the statement's own first token
    (`{$R+} V := V + 1; {$R-}` is checked): with range checks on
    (`{$R+}`), `Inc` / `Dec` of an enumeration, a Boolean or a subrange
    reads its variable, and its own store is not reported either (`{$R+}
    S := 1; Inc(S);` over a `0..9` says nothing); `Inc` / `Dec` of an
    integer or a character stays in place. A variable of 1 or 2 bytes - a
    Byte, a Word, a ShortInt, a SmallInt - is read by `V := V op X` with
    `+ - * div mod shl shr` and by `V := Succ(V)` / `Pred(V)` under `{$R+}`,
    and by `+ - *` and `Succ` / `Pred` under overflow checks (`{$Q+}`);
    `and or xor` stay in place under both, `shl` under `{$Q+}`. A
    character's `Succ` / `Pred` reads under `{$R+}` alone. A 32-bit or
    larger integer stays in place under both (dcc64 / dcc32 37.0,
    2026-12-11).
- ⚠️ *A store that makes a run-time check is code*, as one with a call is:
  its right side stays and its names are read (`I := 1; Y := I + 1;` under
  `{$R+}` reports the second store alone). The checks: under `{$Q+}` an
  integer `+`, `-`, `*`, a unary `-` and `Succ` / `Pred` anywhere in the
  right side (`I := 1; J := I * 2;`, `J := -I`, an Int64 alike); under
  `{$R+}` a value stored into an ordinal variable whose range does not
  hold the value's type - an Integer into a Byte, a subrange or a
  Cardinal, `Y + 1` into a Byte (the sum is an Integer), `I and 255` into
  a Byte -, and `Succ` / `Pred` of any ordinal. No check: a constant (it
  is checked when compiled), a value of the variable's own type (`Y2 :=
  Y`), an explicit cast (`E := TE(I)`, `Ch := Char(I)`), a wider target
  (`I := Y + 1`). Read at the statement, as above (dcc64 37.0,
  2026-12-11).
- ⚠️ *A part computed again later keeps the store* (the optimizer's common
  subexpressions). A dead store whose right side makes no call is removed
  whole - unless a later statement computes a part of that right side
  again: then the part is computed where it first stands, the store's
  right side stays and its names are read there, `W1036` at its line
  (`I := A + B; J := A + B;` with `A`, `B` unassigned and both stores
  dead: `W1036` for `A` and `B` at the first line - the same right side
  with nothing after it says nothing; `I := A + B; Writeln(A + B);` says
  them at the first line, not at the `Writeln`). A part is
  - an operation (`A + B`, `A div B`, `-A`, `not C`, `B in S`), an
    intrinsic (`Abs(A)`, `Ord(Ch)`) or a cast - two casts of one value to
    types of one size are one part (`Int64(P)` and `UInt64(P)`,
    `PInteger(P)` and `PIntegerArray(P)`); it is found anywhere in the
    later expression (`A + B` in `A + B + K`, in `(A + B) * K`), written
    the same way (`B + A` is another);
  - a membership test `B in S` with a set variable `S` - the set itself
    no judged variable: `B not in S` computes it too (`Z := B in S; Z :=
    B not in S;`, `Z := not (B in S); Z := B in S;` - W1036 for `B` at
    the first line), while a constant set (`B in [1, 2]`) shares nothing
    (dcc64 37.0, 2026-12-16). A store of `S` before the two tests or after
    them changes nothing (`S := [1]`, `Include(S, 3)`, `P := @S; P^ :=
    [1]` first; `S := [1]` last); one between them is: `Z := B in S; S :=
    [2]; Z := B not in S;` and `Include(S, 2)` between share nothing
    (dcc64 37.0, 2026-12-18). Once the body takes the set's address
    (`P := @S`, before the tests or between them), a store through ANY
    pointer between them shares nothing - `P^ := [2]`, `Q^ := 1` through
    a pointer to another variable - and so does any call: `Foo`, `Mod1(P^)`,
    `Writeln(P^ = [])`. A store of a plain variable between them (`G :=
    2`) still shares, and so does a body that takes only another set's
    address (`P := @T`) (dcc64 37.0, 2026-12-18, 11 bodies);
  - the pointer a dereference or a class's member goes through: `Q^` and
    `Q^ + 1`, `P^.X` and `P.X` and a later `P^.X := 1`, `O.F` twice -
    not `Q^` and `PIntegerArray(Q)^[1]` (the second is a cast of `Q`);
  - a variable widened by its operator: a variable of 1 or 2 bytes as an
    operand of an integer operator (`Y + 1` and `Y + 2` over a Byte), or
    compared with a value it cannot hold (`Y = 300` and `Y <> 300`; `Y >
    5` and `Y < 3` share nothing); a 32-bit variable beside a 64-bit
    operand or a 32-bit one of the other sign (`I < C` and `I = C` with
    an Integer and a Cardinal, `C + D` and `E + D` with an Int64 `E`).
    The widening of an assignment is another (`I := Y + 1; J := Y;`
    share nothing, `I := Y; J := Y;` do);
  - not a bare name or a constant: `I := A; J := A;` and `I := A + 1; J
    := A + 2;` over an Integer share nothing;
  - not a comparison as a value (`B := I > 0; B := (I > 0) = (I < 5);`
    share nothing; `J := Succ(I) * 2; K := Succ(I) * 3;` do);
  - not one that reads the store's own target: `I := Sqr(I); L :=
    Sqr(I);` share nothing (the second reads the new I).
  A later store into 1 or 2 bytes computes its right side in that width
  and shares no part of a 32-bit computation (`I := B shl 8; W := B shl 8;`
  with a Byte `B` and a Word `W`, `I := Ord(C) - 1; C := Chr(Ord(C) + 1);`
  with a Char `C`) - the pointer it reads through it does share. `Abs`
  and `Sqr` are not narrowed: they are computed in 32 bits for any
  store and stay shared (`I := Abs(B); W := Abs(B);`, `I := Sqr(B); W :=
  Sqr(B);`, `I := Abs(I2); W := Abs(I2);`, the `Abs(B)` of `I := Abs(B)
  + 1; W := Abs(B) + 1;` - W1036 at the first line; `Succ(B)`, `B + 1`,
  `-B` share nothing; dcc64 37.0, 2026-12-15). The
  pointer a store goes through directly is loaded for the store: `C := P^;
  P^ := 'a';` shares nothing (W1036 for `P` at the second line alone),
  where `X := P^.X; P^.X := 1;` shares `P`.
  Later: in the statements after the store in its own list, in a block or
  a branch of an `if` among them too, not in a condition (`if A + B > 0`
  shares nothing); a call between does not matter (`I := A + B; Writeln;
  J := A + B;`, a program's variables too), a store of one of the part's
  variables between ends it (`Inc(A)`, `A := 1`). A store inside an `if`
  branch is not kept by a part after the `if`. Inside a loop, or with the
  part in a loop after the store, the rows are said at the routine's `end`
  line (`while C do I := A + B; J := A + B;` - W1036 for `A` and `B` at
  `end`). With optimization off nothing is removed anyway. (dcc64 37.0,
  2026-12-11, 60 probed bodies.) The operand may stand under parentheses, a
  unary `+`, and a cast to **its own type or to a whole number type of
  more bytes** (`V := Integer(V) + 1`, `V := Int64(V) + 1` and `V :=
  NativeInt(V) + 1` over an Integer, `Word(V) + 1` over a ShortInt, `PByte(V)
  + 1` over a PByte); a cast to the same size with the other sign
  (`Cardinal(V)` over an Integer), to fewer bytes, or to a type declared
  `type Integer` of the same size is a read. `Succ` / `Pred` take the
  variable's own type alone. `V := V` is dead, and its read goes with it;
  with optimization off (`{$O-}`) the read stays - `V := 1; V := V;`
  reports both lines, with `{$O-}` the second alone, and a `V := V` over
  an unassigned `V` is then W1036 too.
- ⚠️ *With optimization off the cascade is off*: no right side is removed,
  every name in a dead store is read. `W := 1; V := W;` reports the second
  line alone, `V := W` over an unassigned `W` is H2077 and W1036, and so
  for `V := Byte(V)` and `V := -V` after `V := 1`. A store made in place
  still does not read its own variable (`V := 0; V := V + W;` reports both
  lines and keeps `W`).
- *`try`.* A store in a block is read by its handler and its finally part
  (`V := 1; try V := 2; Cond; V := 3; except Use(V); end` reports nothing,
  the store before the `try` included); the ways are otherwise exact (`V :=
  1; try V := 2; finally Cond; end; Use(V);` reports `V := 1`). An `Exit`
  inside `try .. finally` reads Result where it stands: `Result := False;
  try .. Exit; .. finally Result := X; end` does not report the first
  store.
  ⚠️ A `try .. except` with `on` clauses and no `else`, inside a loop,
  may keep a store before the loop alive - the conditions are 5.8.2's.

### 5.8.4 `W1036 Variable '%s' might not have been initialized`

| | |
|---|---|
| **Introduced** | Pascal (pre-1995) |
| **Deprecated** | - |
| **Status** | ✅ Current |

A read of a judged variable (5.8.1) on a way (5.8.2) that has no store
before it.

**Example**

```pascal
procedure P;
var
  V: Integer;
begin
  try
    V := Compute;
  except
    Use(V);        // W1036 Variable 'V' might not have been initialized
  end;
end;
```

**Semantics & parsing notes** (dcc64 / dcc32 37.0, 2026-11-29)

- *A read on a way that has no store before it.* A local starts unassigned;
  a parameter does not. An inline variable is unassigned from its
  declaration. Reads: any use of the value - in an expression, as a `const`
  or value argument, `V^`, `Dispose(V)`, `FreeMem(V)`, a `for` bound, the
  amount of `Inc`, the number of `Str(V, S)` - and `V` as a qualifier,
  by the next rule.
- *A qualifier reads its variable only where the member needs an
  instance.* `V.` - written, the implicit `Self` of a member named alone
  in a method (5.8.1), or supplied by `with V do` - is a read of `V` for
  a field, a property (by a field or a getter), an event field, a method
  and a class method that is not `static` (it reads the instance as its
  class: `O.CM`, `ClassName`) - as a store's target too (`V.F := 1`,
  `Inc(V.F)`) and under `@` (`@V.F`). It is none for a constant, a class
  variable, a `static` class method, nor for a member inside `SizeOf` or
  `High` (`Use(O.K)`, `O.CV := 1`, `O.SM`, `SizeOf(O.F)` over an
  unassigned `O` say no W1036 - and `O`, named nowhere else, is H2164's,
  3.3.3). `with V do` by itself reads nothing: `with O do Foo;` over an
  unassigned `O` is `H2164 Variable 'O' is declared but never used`, no
  W1036, where `with O do F := 1;` is the W1036 (dcc64 37.0,
  2026-12-20).
- *One row per variable*: its first such read in the text, at the line its
  statement begins on (a `case` at its selector's line, `Exit(V)` at the
  argument's, `until` at the condition's); at the line of the routine's
  final `end` in the cases 5.8.2 names, and at the first read after the
  goto that ends the flow where 5.8.2 says so.
- *A `while` test is read again after the body* - the back edge. What the
  body leaves unassigned on a way back to the test is a read at the
  `while` line, in either reading of 5.8.2: `goto L; while B do begin L:
  Use(1); end;` and `goto L; while B do begin B := False; L: Use(1);
  end;` are W1036 there (dcc64 37.0, 2026-12-18).
- *Not a read*: a name inside `SizeOf`, `TypeInfo`, `Low`, `High` (the
  list of 3.3.3) at any depth (`SizeOf(P^)`), a name in the argument of an
  `Initialize` / `Finalize` the compiler deletes (3.3.3 (c): `Initialize(Q^)`,
  `Finalize(PInteger(Q)^)` - no W1036 at the call, and a later `X := Q^` is
  the first read, W1036 there; dcc64 and dcc32 37.0, 2026-12-01. The
  variable itself as the argument, `Initialize(Q)`, is neither a read nor
  a store - it leaves `Q` not judged at all, 5.8.1: `Use(Q^);
  Initialize(Q);` says no W1036 and `Q := nil; Initialize(Q);` no H2077;
  dcc64 37.0, 2026-12-20), a name in the right side of a
  dead store that is removed (5.8.3), the variable of an in-place store
  nothing reads (`Inc(V);` alone is H2077 only).
- *A variable alone for an open array parameter* (`const`, value or
  `var` - `P(I)` for `P(const A: array of Integer)`) is passed by its
  address as a one-element array (§8): it is no read and, like `@V`,
  leaves the variable unjudged - `P(I); Writeln(I)` over an unassigned
  `I` says nothing, nor does `I := 1; P(I); I := 2` (no H2077). The
  constructor `P([I])` and `PC([I])` for `array of const` read `I`
  (W1036). dcc64 37.0, 2026-12-16.
- *An in-place store over an unassigned variable* (`V := V + 1`,
  `Inc(V)`) is not where the row is said, and it leaves the variable
  unassigned: `V := V + 1; Writeln(V);` and `Inc(V); Writeln(V);` report
  the `Writeln` line (dcc64 37.0, 2026-12-02).
- *`try`.* A handler and a finally part start from what was assigned
  **before the `try`**; after `try .. finally` what both the block and the
  part assigned is assigned; after `try .. except` what the block and every
  handler that completes assigned.
- *After a `for .. in`* that may run no time (5.8.2) the element variable
  is, like what the body assigned, as it was before the loop: reading it
  is W1036 when it was unassigned. Over a static array both are assigned.

### 5.8.5 `W1035 Return value of function '%s' might be undefined`

| | |
|---|---|
| **Introduced** | Pascal (pre-1995) |
| **Deprecated** | - |
| **Status** | ✅ Current |

A function's Result of a judged type (5.8.1) that some way to an exit does
not assign, or that is read before it is assigned.

**Example**

```pascal
function F(N: Integer): Integer;
begin
  if N > 0 then
    Exit(N);                // assigns Result
  if N = 0 then
    raise EArgumentException.Create('zero');   // no exit
end;   // W1035 Return value of function 'F' might be undefined
```

**Semantics & parsing notes** (dcc64 / dcc32 37.0, 2026-11-29)

- *Result not assigned on a way to an exit* - the body's end or an `Exit`
  with no value - **or read before it is assigned** (`Use(Result)`,
  `Result := Result + 1`, `Inc(Result)` are W1035, never W1036). `Exit(E)`
  assigns it. A way that ends in `raise` or a noreturn call (6.8) is no
  exit, nor is a loop for ever.
- *One row*, at the first such place in source order: an `Exit` reached
  with Result unassigned is reported at the `Exit` itself - its own line in
  `if C then` / `Exit;` on two lines, in an `else` branch, a `case` arm, a
  loop, an `except` part - whatever
  follows it, another such `Exit`, a read or the end; a read of Result at
  the line its statement begins on (after an earlier `Exit` the row stays
  at the Exit); the body's end, when no `Exit` and no read came first, at
  the token **after** the final `end` (its `;`). An `Exit` after `Result`
  was assigned on every way, and an `Exit(E)`, are no such place. A nested
  and an anonymous function report at their own. A place the second
  reading alone finds (5.8.2's table) is reported after the `end`, and
  only when the first reading found none.
- ⚠️ *An `Exit` inside a `try .. finally`* with Result unassigned is such
  a place too - **unless a finally part on its way out assigns Result on
  every way**: `try if C then Exit; Result := 1; finally Result := 2; end;`
  reports no W1035 (and the store in the block is H2077), the same with the
  assignment in the part of an enclosing `try .. finally`, or inside a
  `try` nested in the part. A part that assigns Result under a condition
  does not answer the Exit, and a part that ends in `raise` leaves no exit
  at all. An `Exit` in an `except` part, or in the block of a `try ..
  except` nested in a `try .. finally`, follows the same rule. A read of
  Result earlier in the block takes the row (`try Use(Result); if C then
  Exit; ..`); a read in the finally part after an unanswered Exit leaves it
  at the Exit.
  A `Break` is read differently: `for I := 0 to 3 do try if C then Break;
  finally Result := 1; end;` reports W1035 at the body's end - the part's
  assignment is not taken along the Break.
- *Never*: a constructor, a procedure; a function with an `asm` body,
  `external`, `forward`, `abstract`.

### 5.8.6 `W1037 FOR-Loop variable '%s' may be undefined after loop`

| | |
|---|---|
| **Introduced** | Pascal (pre-1995) |
| **Deprecated** | - |
| **Status** | ✅ Current |

A read of a `for .. to` / `downto` counter (5.5.1) after its loop: the
counter's value after normal completion is undefined.

**Example**

```pascal
for I := 0 to 3 do
  Work(I);
Writeln(I);        // W1037 FOR-Loop variable 'I' may be undefined after loop

for I := 0 to 3 do
  if I = 2 then Break;
Writeln(I);        // silent: the body holds a Break
```

**Semantics & parsing notes** (dcc64 / dcc32 37.0, 2026-11-29)

- *A read of the counter after its loop with no store in between*, when
  the body holds no `Break` of that loop - a `Break` leaves the counter
  defined (`for I := 0 to 3 do if I = 2 then Break; Writeln(I)` is silent);
  an `Exit`, a `Continue`, a `raise` and an inner loop's `Break` do not
  count. One row, at the first read. `Inc(I)` after the loop is not
  reported and leaves the counter undefined for the next read.
- *The counter is undefined on SOME way to the read*: `for I := 0 to 3 do
  ; if C then I := 1; Use(I);` is reported.
- *Where the row stands.* At the read while the read is inside the
  statement that holds the loop - the loop's own list, at any depth (`for
  ..; if C then I := 1; Use(I);`, `for ..; while C do Use(I);`). Once the
  flow has left that statement - the loop was the branch of an `if` or a
  `case`, the body of another loop, a statement of a try block - at the
  line of the `for` (`if C then for I := 0 to 3 do ; Use(I);` - and W1036
  at the read too when no other way assigned `I`). Two loops that reach
  the read so are a row each, at their own lines.
- A read inside a later loop, after a body with `Continue`, or of a loop
  inside a `while`, is reported twice.
- *`Result` as the counter.* Leaving the function reads it: an `Exit`
  where it is undefined is the read, its row at the `Exit` by the rule
  above, and the function's end is one too - outside every statement, so
  at the `for` line (`function F: Integer; begin for Result := 1 to 2 do
  ; end;` is W1037 at the loop, no W1035). A store after the loop, or
  `Exit(E)`, defines it; a `Break` in the body leaves it defined (dcc64
  and dcc32 37.0, 2026-12-02).
- *A loop the fold removes is no loop here:* after `for I := 3 to 1 do ;`
  (H2135, 5.5.1) a `Use(I)` is not W1037 - the counter was never assigned,
  and the read is W1036 (dcc64 37.0, 2026-12-20).
- The element variable of a `for .. in` takes W1036 instead (5.8.4).

### 5.8.7 Where, and under what settings

| | |
|---|---|
| **Introduced** | Pascal (pre-1995) |
| **Deprecated** | - |
| **Status** | ✅ Current |

Where the directive state that decides the four messages is read; the
lines they are reported at are in each message's section and in the table
of 1.3.6.

**Example**

```pascal
procedure P;
var
  V: Integer;
begin
  {$HINTS OFF}
  V := 1;          // H2077 all the same: the state is read after the end
  {$HINTS ON}
end;
```

**Semantics & parsing notes** (dcc64 / dcc32 37.0, 2026-11-29)

- *The settings are read once per body, at the token after the final `end`
  of the OUTERMOST routine* (1.3.6; a main block's and an initialization
  part's at the unit's closing `end`): `{$HINTS OFF}` / `{$WARN USE_BEFORE_DEF
  OFF}` around a statement change nothing, around the routine's `end ;`
  they silence it, a nested routine's rows answer to the outer one's. The
  identifiers are `NO_RETVAL`, `USE_BEFORE_DEF`, `FOR_LOOP_VAR_UNDEF`;
  H2077 answers to `{$HINTS}`. An identifier raised to an error (`{$WARN
  USE_BEFORE_DEF ERROR}`, `DCC_USE_BEFORE_DEF` = `error`) makes each such
  row an error (1.3.6).
- *After the unit's first error none is said* - of the bodies that end
  after it; the bodies that end before it still report. One of these rows
  raised to an error is that error for the bodies after its own. The rule
  is 1.3.6's, for every message found at a body's end (E2126 and E2555
  among them - 18.2.1, 17.3.1).
- *Optimization (`{$O-}`) does not turn them off*; it changes three
  readings: the cascade and `V := V` (5.8.3 - with it off no right side of
  a dead store is removed) and the assertion that always fails (5.8.2).
  The switch is read at the same token as the settings above.
