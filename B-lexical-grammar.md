# Appendix B - Lexical Structure & Shared Grammar Productions

This appendix is the **lexer specification** plus the canonical **shared
non-terminals** referenced by every chapter. When a chapter writes `Expression`,
`Designator`, `Ident`, `TypeRef`, `ConstExpr`, or `Block`, it means the
production defined here.

EBNF notation is per [README](README.md#ebnf-notation).

---

# Part 1 - Lexical structure (the lexer)

The lexer turns source text into a token stream, discarding whitespace and
comments. Object Pascal is **case-insensitive** for identifiers and reserved
words; the lexer should fold case for matching but preserve the original
spelling on identifier tokens (needed for diagnostics and `NameOf`, 13.0).

## B.1 Source text & encoding

- Source files are read as text, in the encoding the file's byte-order mark
  names: UTF-8 (`EF BB BF`), UTF-16 little-endian (`FF FE`) or UTF-16
  big-endian (`FE FF`). The mark is skipped.
- A file with NO mark is decoded in the compiler's code page - the
  system's ANSI code page, or the one `--codepage` names (7.3.2). Under a
  Western code page a byte `$E9` in a literal is U+00E9; a file saved as
  UTF-8 without a mark is read byte by byte, so an accented letter in it is
  two characters (`Ord('<e-acute>')` is `E2008 Incompatible types` - a
  two-character string) unless the compile runs with `--codepage:65001`. The
  value of every non-ASCII literal and the spelling of every non-ASCII
  identifier depend on it. (dcc64 37.0, 2026-11-29; without a mark dcc32
  alike.)
- The lexer of B.2 - B.7 works on the decoded text, as UTF-16 units.
- Line breaks: CRLF, LF, or CR each end a line. Track line/column for tokens.
- The lexer is otherwise byte/codepoint oriented; non-ASCII letters are permitted
  in identifiers per the rules in B.3.

## B.2 Whitespace & comments

Whitespace separates tokens and is otherwise
insignificant (**except inside multiline string literals**, B.6.3, and in
the places listed below). For dcc
every control character `#0`..`#31` is whitespace, not only space, tab and
line breaks - a stray `#$12` after a semicolon or an embedded `#0` compiles
silently (dcc64 35.0, 2026-09-16); `#$7F` is E2038 "Illegal character".
Nothing above `#$7F` is whitespace: NBSP (U+00A0), NEL (U+0085), U+2028 and
U+3000 are identifier characters (B.3) - `X:<NBSP>Integer` is `E2003
Undeclared identifier: '<NBSP>Integer'` (dcc64 37.0, 2026-10-14).

**Where whitespace IS significant.** Each is stated in the section it
cites; this list only gathers them:

- *Between two string elements* (B.6.1): `'a'#10` is one literal, `'a' #10`
  (a blank, a line break or a comment between) is E2066. A gap of zero
  between touching elements must stay zero.
- *Before a caret* (B.6.2): `'a'^M` is one literal, `'a' ^M` a dereference
  (E2017). The same gap rule.
- *After a caret* (B.6.2): dcc reads the ONE character after a `^` in
  operand position, whitespace included - `^` + blank is chr 96, `^` + CR is
  77. A gap right after such a caret must keep its first character.
- *Inside a multiline string* (B.6.3): one token, its lines and their
  indentation are its value; the closing `'''` line's indentation is part of
  it too.
- *After a `//` comment* (B.2.1): the line break ends it; a gap after one
  must keep a line break.
- *Between two tokens that would lex as one* (B.2.1, B.7): removing the
  whitespace between `<` `>`, `<` `=`, `>` `=`, `:` `=`, `.` `.`, `(` `.`,
  `.` `)`, `(` `*`, `/` `/`, `{` and the text after it, two words, a word and
  a number, or a number and a `.` changes the token stream. A gap
  may shrink to zero only when the two tokens re-lex unchanged.
  One fusion is taken back: a `>=` where the `>` closing type arguments or
  a declaration's type-parameter list is due (`TArr<Integer>= nil`,
  `V.AsType<T>=5`, `TFoo<T, U>= class`) is that `>` and an `=` (16.3.1;
  dcc64 37.0 compiles both spellings).

Nothing else - indentation, line breaks and spaces in a gap between two
tokens that lex apart, blank lines - is read as anything but a separator:
a unit wrapped and aligned another way compiles to the same code (dcc64
37.0, 2026-11-11). Line NUMBERS are read, in two places (dcc64 37.0,
2026-11-10):

- the `.dcu` records them - the line tables and the symbol references,
  which `-$D- -$L- -$Y-` remove, and each routine's line, which stays - so
  a unit whose lines move compiles to the same code and NOT to a
  byte-identical `.dcu`, whatever the switches; lines kept and columns
  moved (spaces inside a line, a token's case) leave it byte-identical;
- `Assert(C)` compiles its line into the code as a constant (4.11), so
  with `$C+` (the default) a moved `Assert` changes its routine's code,
  and under `-$C-` it does not.

### B.2.1 Comment forms

| | |
|---|---|
| **Introduced** | `{ }` and `(* *)` Pascal (pre-1995); `//` Delphi 2 |
| **Deprecated** | - |
| **Status** | ✅ Current |

Three comment syntaxes. `{ }` and `(* *)` are block comments; `//` runs to
end of line. Block comments **do not nest**: a comment ends at the first
closer of its OWN kind, and the other kind's delimiters inside it are plain
text - so `{ (* }` and `(* { *)` are complete comments, and one kind can
enclose a whole comment of the other, `{ (* *) }`.

**Grammar**

```ebnf
Comment      = LineComment | BraceComment | ParenStarComment ;
LineComment  = "//" { ?any char except line-break? } ;
BraceComment = "{" { ?any char except "}"? } "}" ;            (* unless a directive, B.2.2 *)
ParenStarComment = "(*" { ?any char? } "*)" ;
```

**Semantics & parsing notes**

- ⚠️ A `{` immediately followed by `$` is **not** a comment - it is a
  **compiler directive** (B.2.2). The lexer must peek the next char.
- Comments are tokens to *skip*, but a full-fidelity AST may attach them as
  trivia for tooling/formatting.
- *An unclosed block comment* runs to the end of the file: `E2057 Unexpected
  end of file in comment started on line N`, reported past the file's last
  line - a `{$` directive left open the same, in the same words
  (`{$DEFINE X` at the end of a file). A conditional directive left open
  whose branch is not taken is read by the skipper and gives no E2057:
  `{$IFDEF X` with `X` not defined is `E2280 Unterminated conditional
  directive` alone, `{$IFNDEF X` both (dcc64 37.0, 2026-12-18). A closer with no comment open
  is no comment: a stray `}` is `E2038 Illegal character in input file: '}'
  (#$7D)`, a stray `*)` the tokens `*` and `)`. The opener's `*` is not
  shared with a closer: `(*)` opens a comment (dcc64 37.0, 2026-11-29).
- ⚠️ *"Doc comments" (`///` and `{! … }`) are NOT a distinct grammar
  production* - dcc32 37.0: a `///`-prefixed line lexes as an
  ordinary `LineComment` (the extra `/`s are just more comment text, and the
  comment still runs to end-of-line exactly like `//`), and a `{!`-prefixed
  block lexes as an ordinary `BraceComment` - it ends at the very first
  unescaped `}` (no special `!}` terminator exists) and does **not** nest with
  an embedded `{`, the same non-nesting rule as any other `{ }` comment.
  When a stray `}` closes a `{! ...` comment early,
  the text that follows is parsed as real source and fails on ordinary
  syntax/illegal-character errors, not on anything doc-comment-specific.
  The IDE's Help-Insight display and the compiler's optional XML-doc-file
  generation both key off the `///`/`{!` *prefix* as a tooling convention
  layered on top of ordinary comment text - a lexer/parser implementing this
  grammar needs no new token or production for them, only (optionally) a
  downstream pass that re-scans skipped-comment trivia for the prefix.

### B.2.2 Compiler directives

| | |
|---|---|
| **Introduced** | Pascal (pre-1995); `{$PUSHOPT}`/`{$POPOPT}` 13.0 |
| **Deprecated** | - |
| **Status** | ✅ Current |

A comment whose first character is `$` is a compiler directive - it influences
compilation, conditional inclusion, and parsing itself.

**Grammar**

```ebnf
CompilerDirective = "{$" DirectiveBody "}" | "(*$" DirectiveBody "*)" ;
                (* not ch.06's Directive, a routine's *)
DirectiveBody = ?a directive's name or switch letter and its arguments, up to
                 the closer - the forms are chapter 1's (1.3)? ;
```

**Semantics & parsing notes**

- ⚠️ *Directives change the token stream.* The conditional directives
  include or exclude whole token ranges (1.3.2) and `{$INCLUDE}` / `{$I}`
  splices another file's tokens in (1.3.3) - both before parsing, so a
  directive is not an inert comment.
- *The `$` touches the opener and the name touches the `$`* (dcc64 37.0,
  2026-11-29): `{ $R+}` is a comment; `{$ R+}` and `{$}` are `E1030 Invalid
  compiler directive`. The two spellings are one directive: `(*$R+,Q+*)`
  sets both switches. A name the compiler does not know is E1030 in live
  text (1.3.1) and is not read in a skipped branch (1.3.2).
- The directives themselves - their forms, the catalogue, `{$PUSHOPT}` /
  `{$POPOPT}` (1.3.4) - are [chapter 1](01-program-structure.md)'s (1.3);
  this section is only how one is told from a comment.

## B.3 Identifiers & case rules

| | |
|---|---|
| **Introduced** | Pascal (pre-1995); `&`-escaping Delphi 2005-era |
| **Deprecated** | - |
| **Status** | ✅ Current |

**Grammar**

```ebnf
Ident      = [ "&" ] Name ;                  (* the ONE leading "&" escapes *)
Name       = { "&" } IdentStart { IdentChar } ;   (* further "&"s ARE the name *)
IdentStart = "A".."Z" | "a".."z" | "_"
           | ?any UTF-16 unit from $80 up that is no surrogate? ;
IdentChar  = IdentStart | "0".."9" ;
```

**Semantics & parsing notes**

- *Case-insensitive:* `Count`, `count`, `COUNT` are the same identifier. Fold case
  for symbol lookup; keep original spelling on the token.
- ⚠️ *Beyond ASCII too, by Windows' lower-case table - not by Unicode case
  folding* (dcc64 37.0, 2026-10-15). Two
  names are one exactly when `CharLowerBuffW` lowers them to the same text:
  A-umlaut and a-umlaut, a Cyrillic or Greek capital and its small letter,
  Y-diaeresis U+0178 and U+00FF, an all-capital digraph U+01C4 and U+01C6,
  fullwidth, circled and Roman-numeral letters with their small forms. NOT
  one name: the final sigma U+03C2 and sigma (or Sigma), dotted capital I
  U+0130 and `i`, dotless i U+0131 and `I`, the Kelvin sign and `k`, the long
  s U+017F and `s`, the micro sign and mu, the Angstrom and ohm signs and
  their letters, a title-case digraph U+01C5 and either other case, capital
  sharp s U+1E9E and U+00DF, and the case pairs Windows lacks (Cherokee
  U+13A0 / U+AB70, Georgian Mtavruli U+1C90 / U+10D0, U+2C7E / U+023F). No
  character from U+0080 up folds into ASCII. A unit named in `uses` folds the
  same way (`uses <a-umlaut>ber` finds `unit <A-umlaut>ber` and qualifies
  with it); conditional symbols almost so (1.3.7).
- ⚠️ *Only the FIRST `&` escapes; any further ones are part of the NAME.*
  `&&op_Equality` names `&op_Equality`, which is a **different** member from
  `op_Equality` - dcc32 37.0 accepts both in one record, and rejects
  `&op_Equality` beside `op_Equality` as a redeclaration. `&&&op_Equality` is
  accepted as a declaration too (naming `&&op_Equality`). It is the spelling
  of the compiler's internal operator names in source (`class function
  &&op_Equality(const left, right: TValue): Boolean; static`).
- ⚠️ *`&`-escape:* a leading `&` lets a **reserved word be used as an identifier**
  (e.g. `&begin`, `&type`). The `&` is not part of the name. Essential for
  interop and code generation.
- ⚠️ *The escape is per-OCCURRENCE, not per-declaration:* `&Foo` and `Foo` are
  one identifier, so the two spellings are freely interchangeable in **both**
  directions - dcc-verified: a parameter declared `var Message` may be written
  `&Message` in the body, one declared `var &Message` may be written `Message`,
  and the escape is not required merely because a *previous* mention used it:
  after `var Message: TWMKeyDown` one routine may write both
  `&Message.CmdType` and `Broadcast(Message)`.
- ⚠️ *`&` before a numeric literal is accepted and ignored* - `X := &1;`
  compiles (dcc64 37.0).
- ⚠️ *Every character above ASCII is an identifier character, letter or not*
  (dcc64 37.0, 2026-10-14): an em dash, the
  euro sign, U+00B2, U+3000, an Arabic-Indic digit, NBSP, NEL, U+2028 and
  U+FEFF start or continue a name, and a combining mark (U+0301, what an
  NFD-decomposed accented name holds) continues one - `var <U+2014>Q,
  <U+20AC>R, A<U+0301>B: Integer` compiles. A supplementary-plane character (a surrogate pair) is
  `E2038 Illegal character`. The leading character is still never an ASCII
  digit.
- *Every character of a name is significant* - no length was met at which
  two names fold into one: two variables with names of 301 characters that
  differ in the last one are two variables (dcc64 37.0, 2026-11-29).
- An `&` with neither a name nor a number after it is `E2372 Identifier
  expected` (dcc64 37.0, 2026-11-29).

## B.4 Reserved words, directives & predefined identifiers

Object Pascal words fall into **three lexical categories**, and getting the
split right is critical for the lexer:

| Category | Lexer emits | Can be a user identifier? | Who interprets |
|---|---|---|---|
| **Reserved words** (B.4.1) | keyword token | only with `&`-escape | parser (grammar) |
| **Directives** (B.4.2) | identifier token | yes, freely | parser (by position) |
| **Predefined identifiers** (B.4.3) | identifier token | yes (shadowing) | semantic resolution |

### B.4.1 Reserved words (always keywords - cannot be identifiers without `&`)

```
and        array      as         asm        begin      case       class
const      constructor destructor dispinterface div      do         downto
else       end        except     exports    file       finalization finally
for        function   goto       if         implementation in       inherited
initialization inline  interface  is         label      library    mod
nil        not        object     of         or         packed     procedure
program    property   raise      record     repeat     resourcestring set
shl        shr        string     then       threadvar  to         try
type       unit       until      uses       var        while      with       xor
```

> **Compound operators (13.0):** `is not` and `not in` are parsed as the existing
> reserved words `is`/`not`/`in` in sequence; the parser recognises the pairs at
> the relational-operator level (B.7), no new tokens are introduced.

### B.4.2 Directives (context-sensitive - legal as identifiers elsewhere)

```
absolute   abstract   align      assembler  at         automated  cdecl
contains   default    delayed    dependency deprecated dispid     dynamic
experimental export   external   far        final      forward    helper
implements index      local      message    name       near       nodefault
noreturn   on         operator   out        overload   override   package
pascal     platform   private    protected  public     published  read
readonly   reference  register   reintroduce requires  resident   safecall
sealed     static     stdcall    stored     strict     unsafe     varargs
virtual    winapi     write      writeonly
```

(`align` is the record suffix `end align N`, ch.09 §9.1; elsewhere it is a
plain name - `var align: Integer;` and a parameter `align` compile beside
`record A: Byte; end align 8` - dcc64 37.0, 2026-10-30.)

**Semantics & parsing notes**

- ⚠️ *Directives are NOT reserved.* `index`, `name`, `read`, `write`, `message`,
  `out`, etc. are valid variable/field names; they act as keywords **only in
  their grammatical position** (e.g. `read`/`write` inside a property
  declaration). The lexer emits them as plain identifiers; the **parser**
  interprets them contextually.
- ⚠️ *`on` is a directive, not reserved* - the exception-handler keyword
  (`except on E: EFoo do`, ch.18) is context-parsed; `var on: Boolean;` is legal.
  Same for *`at`* (`raise E at Addr`, ch.18 §18.3.1).
- ⚠️ *Dual status of `inline` and `library`:* both appear in the reserved-word
  list (B.4.1) **and** behave like directives - `inline` as a routine directive
  (ch.06 §6.4.1), `library` as a hint directive (ch.02 §2.5.2). They are still
  reserved (cannot be identifiers); the dual role only affects the parser's
  grammar positions, not the lexer.
- ⚠️ *The sharp edge is a directive word that NAMES THE NEXT DECLARATION.* After
  a declaration's terminating `;`, a parser still scanning for trailing
  directives sees an identifier that IS one, and the run swallows it. The
  disambiguator is the token AFTER the word: a real directive is followed by
  `;`, by another directive, or by its own argument - **never by `=` or `:`**.
  So in
  ```pascal
  type
    TFirst = class ... end;
    Unsafe = class ... end;     // a TYPE named Unsafe - real, and not rare
  const
    Alpha = 1;
    Index = 2;                  // a CONST named Index
  ```
  both `Unsafe` and `Index` open declarations.
  - The trap has a mirror worth knowing: `var X: procedure; cdecl = nil;` IS a
    directive followed by `=` - an initializer placed after the calling
    convention, in a typed constant too (`const C: procedure; cdecl = CP;`).
    What keeps it apart from the two above is WHERE dcc looks at all: a
    directive after a declaration's `;` exists only behind a procedural type
    that closes the declared type, and only a calling convention, `far` or
    `near` begins it - then dcc takes the word whatever follows it (`var V:
    procedure; stdcall: Integer;` is E2029; ch.06 §6.6.1). `Unsafe` and
    `Index` begin none, and nothing after a non-procedural declaration is a
    directive (dcc64 37.0).
- *`noreturn`* (13.0) is a new directive on procedure declarations;
  *`dependency`* modifies `external` declarations (ch.06 §6.7.1).

### B.4.3 Predefined (compiler-known) identifiers - the third category

| | |
|---|---|
| **Introduced** | Pascal/D1 core; extended over time (see per-feature tags) |
| **Deprecated** | - |
| **Status** | ✅ Current |

Beyond reserved words and directives there is a third lexical category: **plain
identifiers that the compiler knows specially**. The lexer must NOT tokenize
them as keywords - they are ordinary identifiers, can be **shadowed** by user
declarations, and bind to scope `System` unless overridden. The parser/semantic
layer gives them special treatment only *after* name resolution.

| Group | Names | Special treatment (where) |
|---|---|---|
| Implicit locals | `Result`, `Self` | injected into scope (§6.1.1, §11.3.3, §15.1.1) |
| Flow intrinsics | `Break`, `Continue`, `Exit` | flow statements (§5.6) |
| Type-argument intrinsics | `SizeOf`, `TypeInfo`, `Default`, `Low`, `High`, `GetTypeKind`, `IsManagedType` | accept a *type* where an expression is expected (§4.11) |
| By-ref intrinsics | `Inc`, `Dec`, `New`, `Dispose`, `GetMem`, `FreeMem`, `SetLength`, `SetString`, `Include`, `Exclude`, `Val` | first arg must be an lvalue (§4.11) |
| Special-grammar intrinsics | `Write`, `Writeln`, `Read`, `Readln`, `Str` (colon-formatted args §4.11.2), `Slice` (open-array args only §4.11), `NameOf` (identifier arg §4.11.1), `Assert` | non-standard argument grammar |
| Ordinary intrinsics | `Ord`, `Chr`, `Pred`, `Succ`, `Length`, `Assigned`, `Addr`, `Abs`, `Odd`, `Copy`, `Concat` - full catalog below | normal calls, compiler-folded |
| Predefined types | `Integer`, `Boolean`, `Char`, `Byte`, `Double`, `TObject`, `TClass`, `IInterface`, `Pointer`, `Variant`, … | type identifiers from `System` (ch.02); note `string`/`file`/`set` are *reserved words* instead |
| Compiler-only type | `OpenString` | legal **only** as a `var` parameter's type (classic open-string param); anywhere else dcc gives `E2005 'OpenString' is not a type identifier`. Not declared in `System.pas` at all |
| Predefined constants | `True`, `False`, `MaxInt`, `MaxLongint`, `CompilerVersion`, … | constant folding; `nil` is a *reserved word* instead. `MaxInt` and `MaxLongint` are `Integer`, `CompilerVersion` `Extended` (dcc64 prints `Double`): `S := MaxInt` is E2010, `var X := MaxInt; X.Bogus` E2018 (dcc32 / dcc64 37.0) |

#### The complete intrinsic catalog

**Behavior class** is how a call of the routine is read:
*plain* = ordinary call (compiler may fold), *type-arg* = accepts a type
identifier as an argument, *by-ref* = argument(s) must be lvalues,
*special* = non-standard argument grammar.

| Group | Intrinsics (introduced, when not original) |
|---|---|
| Flow (plain) | `Break` `Continue` `Exit` (`Exit(v)` 2009) `Halt` `RunError` |
| Ordinal & numeric (plain, const-foldable) | `Abs` `Chr` `Hi` `Lo` `MulDivInt64` `Odd` `Ord` `Pi` `Pred` `Round` `Sqr` `Succ` `Swap` `Trunc` |
| Ordinal (by-ref) | `Inc` `Dec` |
| Type queries (type-arg, compile-time const) | `SizeOf` `TypeInfo` `TypeHandle` ⚠️legacy `Default` (2009) `GetTypeKind` (XE7) `IsManagedType` (XE7) `IsConstValue` (XE7; takes a value, not a type) `HasWeakRef` (XE7) - the XE7 four fold `if`/`case` branches at compile time; what each takes, a type or a value: the table of 4.11 |
| Bounds (type-arg or value) | `High` `Low` |
| Memory (by-ref) | `New` `Dispose` `GetMem` `FreeMem` `ReallocMem` `Initialize` `Finalize` `FillChar` |
| Strings & dynamic arrays (by-ref where mutating) | `Length` `SetLength` `SetString` `Copy` `Concat` `Delete` `Insert` `Pos`❌(RTL, not intrinsic) - `Insert`/`Delete`/`Concat`/`Copy` work on **dynamic arrays since XE7** |
| Sets (by-ref) | `Include` `Exclude` |
| Pointers & addresses (plain) | `Addr` `Assigned` `Ptr` `ReturnAddress` (~XE2) `AddressOfReturnAddress` (~XE2) |
| Atomics (plain; XE3) | `AtomicIncrement` `AtomicDecrement` `AtomicExchange` `AtomicCmpExchange` `MemoryBarrier` - plus `AtomicCmpExchange128`, **64-bit targets only** (see the platform note) |
| Varargs (by-ref arg list; **every target but Win32**) | `VarArgStart` `VarArgEnd` `VarArgCopy` `VarArgGetValue` (type-arg) - see the note on targets |
| Special grammar | `Write` `WriteLn` `Read` `ReadLn` `Str` (colon-formatted args, §4.11.2; optional leading file var) `Val` (by-ref out params) `Slice` (open-array args only, §4.11) `Assert` `NameOf` (13.0, identifier arg §4.11.1) |
| Classic file I/O (by-ref file var) | `Append` `Assign`/`AssignFile` `BlockRead` `BlockWrite` `Close`/`CloseFile` `Eof` `Eoln` `Erase` `FilePos` `FileSize` `Rename` `Reset` `Rewrite` `Seek` `SeekEof` `SeekEoln` `SetTextBuf` `Truncate` - `Flush`❌(RTL, not intrinsic) |
| Directories | `GetDir` only - `ChDir` `MkDir` `RmDir`❌(RTL, not intrinsic) |
| Variants (plain) | `VarCast` `VarCopy` `VarClear` `VarArrayRedim` - NOT `VarCastOle`/`VarCopyNoInd`/`VarArrayGet`/`VarArrayPut` (see note) |
| Legacy (old `object` model) | `TypeOf` - the VMT pointer of an old-style `object` type or variable with virtual methods (`TypeOf(TObj)`, `TypeOf(O)`); of a class or a record `E2019 Object type required`. `Fail` - a statement of an old-style `object`'s constructor only; in a class's constructor and in a plain routine `E2078 Procedure FAIL only allowed in object constructor` (dcc64 37.0, 2026-11-29) |

**Semantics & parsing notes**

- ⚠️ *Shadowing is legal:* `var Exit: Integer;` compiles and hides the intrinsic
  in that scope - these names are identifiers, bound by the name resolution
  order (3.3.2). This is the key difference from B.4.1 words.
- ⚠️ *A USED unit's declaration hides the intrinsic too*, not only a local or
  same-unit one: the intrinsics live in the implicit `System` scope, and every
  unit in `uses` is searched before it (3.3.2). (dcc64 37.0: a unit
  declaring `procedure Low;` makes a bare `Low;` in its importer call that
  procedure; the same for `High(4)`, `Inc(I)`, `SizeOf`, `Ord`, `Copy`,
  `Assigned`, `Length` - also inside a method body when no member of that
  name is inherited - and for a TYPE, `type Text = Integer;` making
  `T: Text` an Integer. A member still outranks it: `R.Low`, and `Low` in
  `with W do` where W's class has a method Low. Between two used units
  declaring the name, the LAST `uses` entry wins.) The hiding is complete:
  `function Length(A: TObject): Integer; overload;` in the used unit makes
  `Length('abc')` an `E2250` (no overload matches) - the intrinsic is not
  among the candidates - and a C-runtime-style `function write(h: Integer; p:
  Pointer; c: Cardinal): Integer;` makes `Write('x')` an `E2010`.
  - A GENERIC type of the name hides nothing from a bare reference: arity is
    part of a type's identity (16.1.2). dcc64 37.0: with a
    used unit declaring `Pointer<T> = record` and `Integer<T>`, `var P: Pointer;` is the predefined untyped
    pointer and `Integer` the predefined integer type - the `Integer` inside
    `Pointer<Integer>` too - while `Pointer<Integer>` itself is the unit's
    generic. A plain `Pointer` declared in an EARLIER `uses` entry
    still wins over the later unit's generic for the bare name: the search
    goes on past a wrong-arity candidate, as 16.1.2 says for declarations.
- ⚠️ *Boundary cases:* `string`, `file`, `set`, `nil` look like predefined names
  but are **reserved words** (B.4.1); `Boolean`/`Integer`/`True` look like
  keywords but are **identifiers**.
- The intrinsics' special argument grammars are specified in the sections
  referenced above; this table is the index.
- ⚠️ *The routines of the implicit `System` scope are exactly this catalog
  beside what `System.pas` declares - no more, no less* (a type name the
  compiler provides with no declaration - `Real48`, `Comp`, `Extended80`,
  `OpenString` - is said to be one in the section of its type):
  - The whole classic file-I/O family above plus
    `GetMem`/`FreeMem`/`ReallocMem`, `Halt`, `GetDir`, `CompilerVersion`,
    the `Var*` four and the four `VarArg*` have **no declaration anywhere**
    - the compiler alone resolves them.
  - `Abort` is not in it: it looks like a flow intrinsic next to
    `Exit`/`Halt`, but it is an ordinary `System.SysUtils` routine, so code
    using it without that unit is an error.
- ⚠️ *The catalog is not the same on every target.* `AtomicCmpExchange128` and
  the four `VarArg*` routines resolve on a 64-bit target and are plain
  `E2003 Undeclared identifier` on Win32 (dcc 37.0, both ways). The 32-bit
  ARM target does NOT agree with Win32: dccaarm (Android32) knows the four
  `VarArg*` names (`E2029 '(' expected` on a bare use, as dcc64 answers)
  and rejects only `AtomicCmpExchange128` (E2003) - dccaarm 37.0,
  2026-10-12. So the VarArg gate is "not Win32", the 128-bit
  compare-and-swap's "64-bit".
- *What makes a name compiler-known:* in a unit whose `uses` clause is
  **empty**, a mention of the name (`procedure P; begin X end;`) is not
  `E2003`, and neither `System` nor `SysInit` declares it. `Abort`,
  `VarCastOle`, `MemAvail` need a unit (`E2003`); the ❌ names above
  (`Pos`, `Flush`, `ChDir`/`MkDir`/`RmDir`) resolve, but as `System`
  declarations.
- ⚠️ *`Flush`, `ChDir`, `MkDir`, `RmDir` are declarations - and still I/O
  checked like the file intrinsics.* A bare call binds System's routine, but
  under `{$I+}` dcc follows it with the I/O-result check it gives `Reset` or
  `Erase`; written `System.Flush(T)` the same routine is called with no
  check. dcc64 37.0, 2026-10-06: a unit calling `Flush(T)`,
  `ChDir(S)`, `ChDir(PC)`, `MkDir(S)` or `RmDir(S)` compiles to another
  `.dcu` than the `System.`-qualified spelling under `{$I+}`, to the same one
  under `{$I-}`; `IOResult` and `SetLineBreakStyle` compile alike both ways.
- `MemoryBarrier` (procedure), `MulDivInt64` (function), and `SetTextBuf`
  (procedure) are intrinsics too: all three resolve in a unit with an EMPTY
  uses clause (dcc64 37.0, 2026-08; a no-uses unit calling
  `MulDivInt64(10, 20, 5)` compiles).

## B.5 Numeric literals

### B.5.1 Integer literals (decimal, hex, binary, digit separator)

| | |
|---|---|
| **Introduced** | decimal & hex (`$`) Pascal (pre-1995); **binary (`%`) and digit separator (`_`) 11 Alexandria** |
| **Deprecated** | - |
| **Status** | ✅ Current |

**Grammar**

```ebnf
IntLiteral  = DecLiteral | HexLiteral | BinLiteral ;
DecLiteral  = Digit { "_" | Digit } ;
HexLiteral  = "$" { "_" | HexDigit } ;       (* no digit at all: the value 0 *)
BinLiteral  = "%" { "_" | BinDigit } ;
Digit       = "0".."9" ;
HexDigit    = Digit | "A".."F" | "a".."f" ;
BinDigit    = "0" | "1" ;
```

**Example**

```pascal
const
  Big  = 1_000_000;        // digit separator (11+)
  Mask = $FF_FF;           // hex + separator
  Bits = %1010_0001;       // binary literal (11+)
```

**Semantics & parsing notes**

- ⚠️ *Digit separator `_`* is ignored when computing the value, and dcc takes
  it anywhere after a prefix or a first digit - leading, trailing and doubled
  (dcc64 37.0, 2026-10-14): `1__0` (10),
  `1_` (1), `$_FF` and `$FF_` (255), `%_1` (1), `#_65` and `#$4_1` ('A'),
  `1_.5` (1.5). A decimal literal still starts with a digit - `_1` is an
  identifier.
- *A prefix with no digit is the number 0*: `Writeln($)`, `Writeln($_)`
  and `Writeln(%)` print 0, and `$ + 1` is 1. A literal ends at the first
  character that cannot continue it, whatever that is: `$FFx` is `$FF` and
  the name `x`, `$G` is `$` and `G`, `12ab` is `12` and `ab`, `%2` is `%`
  and `2` - each then an E2029 or `E2066 Missing operator or semicolon` of
  the parser, not a lexical error (dcc64 37.0, 2026-11-29).
- *Value type:* the literal's type is the first type of the integer ladder
  that holds it - the ladder and the type of an integer constant are
  2.2.1's. With overloads for all eight types, `P(1)` and `P(-1)` take
  ShortInt, `P(200)` Byte, `P(300)` and `P(-200)` SmallInt, `P(40000)`
  Word, `P(70000)` and `P(-40000)` Integer, `P(3000000000)` Cardinal,
  `P(5000000000)` and `P(-3000000000)` Int64, `P($FFFFFFFFFFFFFFFF)`
  UInt64, and `SizeOf` of the literal is that type's - 1, 1, 2, 2, 4, 4,
  8, 8 (3.2.1; dcc64 37.0, 2026-10-30).
  What an inline `var X := <literal>` infers is another rule (3.1.3).
- *Above `High(Int64)` in decimal or binary:* a `UInt64` constant as well -
  `9223372036854775808`, `18446744073709551615` and a binary 2^63 infer
  UInt64 (ch.03 sec. 3.1.3); one more, `18446744073709551616`, is `E2102
  Integer constant too large`. dcc64 37.0 (the decimal ones dcc32 alike),
  2026-11-05. The limit is the VALUE's, in every radix, at the literal: a
  hex `$10000000000000000` and a binary literal of 65 ones are E2102,
  while leading zeros cost nothing (`$00000000000000000001`,
  `000000000000000000000000001` compile) and a `_` separator is not a
  digit (`1_8446744073709551616` is E2102); a minus before the literal
  changes nothing (`-99999999999999999999` is E2102, then E2099), and a
  literal past High(UInt64) is read on as `High(UInt64)` after its
  E2102 (`GI := 18446744073709551616` is E2102 and W1012 for an Integer,
  an Int64 or a Cardinal, E2102 and E1012 for a Byte, E2102 alone for a
  UInt64 - as `18446744073709551615` is judged; dcc64 37.0,
  2026-12-15), and a
  constant declaration or a subrange bound reports it alike (`const C =
  99999999999999999999 + 1`, `0..99999999999999999999`). A real literal
  is no integer one (`99999999999999999999.0`, `99999999999999999999e0`
  compile). dcc64 37.0, 2026-12-02. In a `$IF` expression the literal is
  a real instead (1.3.8).
- *Hex above `High(Int64)`:* as a constant `$FFFFFFFFFFFFFFFF` is a `UInt64`
  (`Writeln` prints 18446744073709551615, `SizeOf` is 8), but as a **subrange
  bound** the same literal is the `Int64` of the same bits:
  `$FFFFFFFFFFFFFFFF..0` is `-1..0` and compiles, `0..$8000000000000000` is
  `E2011 Low bound exceeds high bound`. A unary minus over such a literal:
  `-$8000000000000000` is `Low(Int64)`, as a constant and as a bound;
  anything larger, `-$FFFFFFFFFFFFFFFF`, is `E2099 Overflow in conversion or
  arithmetic operation`. (dcc32/dcc64 37.0.)
- *AST:* `IntLit { value, radix, rawText }` (keep `rawText` for fidelity).

### B.5.2 Real (floating-point) literals

| | |
|---|---|
| **Introduced** | Pascal (pre-1995) |
| **Deprecated** | - |
| **Status** | ✅ Current |

**Grammar**

```ebnf
RealLiteral = Digits "." Digits [ Exponent ]
            | Digits Exponent
            | Digits "." ;            (* an EMPTY fraction takes no exponent *)
Digits      = Digit { "_" | Digit } ;
Exponent    = ( "e" | "E" ) [ "+" | "-" ] Digits ;
```

**Semantics & parsing notes**

- Must contain a `.` fraction **or** an exponent to be a real literal; otherwise
  it lexes as an integer.
- The fraction may be empty: `100.` is a real literal when the `.` is followed
  by nothing that can start another token - `100. - X` and `X := 1.;` compile
  (dcc64 35.0, 2026-09-16). `1..2` is still a range, and `100.e2`
  is member access on the integer `100` (E2018), not a real with an exponent
  - `1.e1` and `2.E1` the same, and `1._5`, whose fraction does not start
  with a digit (`1.5_` and `1.5_e1` are 1.5 and 15). An exponent needs a
  digit: `1e`, `1.5e` and `1e+` are `E2053 Syntax error in real number`
  (dcc64 37.0, 2026-11-29). A word the `e` begins is the literal's whole,
  a keyword included: `begin I := 2end.` leaves the block open (`'END'
  expected but end of file found`), and `I := 2else` with `I := Zork;` on
  the next line is E2053 then `E2066 Missing operator or semicolon`
  (dcc64 37.0, 2026-12-02). The E2053 hides nothing by itself: which other
  errors of its line are said is the rule of 10 columns (1.3.6) - `X := 1e
  Zork;` is the E2053 alone and `if I = 1 then I := 2else I := Zork;` the
  E2053 and `E2003 Undeclared identifier: 'Zork'`, the errors between
  standing beside the E2053, while `N := 1e + 2 +` + 18 blanks + `3` + 16
  blanks + `3;` is the E2053 and an E2066 (dcc64 37.0, 2026-12-20).
  Nor does the `.` stay with the number before a `)`: `.)` is the legacy
  alternate for `]` (B.7), so `(X * 100.)` lexes as `100` `.)` - E2029 "')'
  expected but ']' found" - where `(X * 100. )` compiles (dcc64 37.0). The same reading makes
  `A(.1.)`, `array(.0..3.)` and `(.1, 2.)` compile (dcc64 37.0, 2026-10-14).
- ⚠️ *Separators in the exponent:* after its first digit, as anywhere -
  `1e1_0` and `1e+1_0` are 1E10, `2E-0_1` is 0.2, `1e1__0_` 1E10; right after
  the `e` or its sign one is `E2053 Syntax error in real number` (`1e_1`,
  `1e+_1`). dcc64 37.0, 2026-10-14.
- Default type is `Extended` (which is `Double`-sized on Win64); see ch.02.
  The literals that are `Currency` instead are 3.1.3's rule.
- `$`/`%` prefixes are integer-only - no hex/binary floats.

## B.6 Character & string literals

### B.6.1 Quoted string & character literals

| | |
|---|---|
| **Introduced** | Pascal (pre-1995) |
| **Deprecated** | - |
| **Status** | ✅ Current |

**Grammar**

```ebnf
StringLiteral = StringElement { StringElement }        (* adjacency = concatenation *)
              | MultilineString ;                      (* stands alone, B.6.3 *)
StringElement = QuotedString | ControlChar ;
QuotedString  = "'" { ?any char except "'" and a line break? | "''" } "'" ;
ControlChar   = "#" { "_" } ( Digit { "_" | Digit }
                            | "$" { "_" } HexDigit { "_" | HexDigit } )
              | CaretChar ;                            (* e.g. #13  #$0A  ^M *)
```

**Example**

```pascal
S := 'It''s here';          // '' is an escaped single quote
Line := 'Hello'#13#10;      // string + control chars, concatenated by adjacency
C := 'A';                   // a 1-char string literal; Char if context demands
```

**Semantics & parsing notes**

- *Escaping:* the only in-string escape is `''` → a single `'`. There are no
  backslash escapes.
- *One line:* a quoted string closes on the line it opens on - a line break
  before the closing quote is `E2052 Unterminated string`; a text over
  several lines is B.6.3's literal. The unterminated literal is still a
  whole operand, ending at its line's end, and dcc reads on after it: `S :=
  'abc` followed by `def;` (or `S := 'x';`) on the next line is the E2052 and
  `E2066 Missing operator or semicolon` at `def` - no E2003 for it - and
  followed by a lone `;` the E2052 alone. A quote later on that line opens
  another literal, whose E2052 the rule of 10 columns (1.3.6) may
  hide: `def';` gives none (dcc64 37.0, 2026-12-18). A `#` needs its
  number: `#` alone and `#$` are `E2026 Constant expression expected` (dcc64 37.0, 2026-11-29).
- *Concatenation by adjacency:* consecutive string elements (`'..'`, `#n`,
  `^X`) that TOUCH form **one** literal, a single token.
  Nothing may stand between them, not even whitespace, a line break or a
  comment: `'a' #10`, `'a' 'b'`, `^M 'a'`, `'a'{x}'b'`, `#10 'a' {x} #13`
  and `'a'` newline `#10` are `E2066 Missing operator or semicolon`, while
  `'a'^M`, `#10^M` and `^M#10` are 2 characters and `'a'#10'b'` is 3. A
  caret separated from a preceding element is a dereference (B.6.2). A
  multiline literal (B.6.3) is not an element and joins nothing. dcc64
  37.0, 2026-10-31.
- ⚠️ *Char vs. string:* a single-character literal `'A'` has an ambiguous type
  resolved by context - `Char` where a `Char` is expected, otherwise a 1-length
  `string`. Carry this as a "char-or-string literal" until typing. Where the
  context asks for the literal's OWN type (`var C := 'A'`, `const C = 'A'`,
  3.1.3/3.2.1) it is `Char` exactly when the folded literal is one UTF-16
  unit - `'A'`, `''''`, `#65`, `#$41`, `^M` - and `string` otherwise: `''`,
  `'ab'`, `'a'#0`, and `#$1F600`, which is a surrogate pair (dcc 37.0).
- `#n` gives the character with ordinal `n` (decimal or `$hex`, digit
  separators allowed: `#1_0`). A binary value is not accepted: `#%1000001`
  and `'a'#%1` are `E2026 Constant expression expected` (dcc64 37.0,
  2026-10-31). The number is taken modulo 2^32, and a value above
  `$10FFFF` is `E2038 Illegal character in input file: '?' (#$110000)`,
  naming the value in hexadecimal: `#$110000`, `#1114112`, `#$FFFFFFFF`,
  `#99999999999` (`#$4876E7FF`), in a literal of several elements too
  (`'a'#$110000'b'`); `#$10FFFF` compiles, and `#4294967361` is `'A'`
  (dcc64 37.0, 2026-12-18).
  `^X` caret notation (e.g. `^M` = `#13`) is the other string element, B.6.2.
- *AST:* `StrLit { segments[] }` or a folded constant value.

### B.6.2 Caret control characters

| | |
|---|---|
| **Introduced** | Pascal (pre-1995) |
| **Deprecated** | - |
| **Status** | ✅ Current (Turbo Pascal legacy) |

`^X` is a one-character string element: the caret followed by **exactly one**
source character, with nothing between them. It is a `StringElement` of
B.6.1 and folds with touching `'..'` and `#n` elements into one literal.

**Grammar**

```ebnf
CaretChar = "^" ?any single character with ordinal < 128? ;
```

**Example**

```pascal
const
  CRLF  = ^M^J;              // #13#10 - two elements, one 2-char string
  Line  = 'ab'^M#10'cd';     // folds with the other element kinds, Length = 6
  Bell  = ^G;                // #7, type Char (one UTF-16 unit, B.6.1)
  Esc   = ^[;                // #27
  Tab   = ^i;                // #9  - lowercase is uppercased first
var
  C: Char;
begin
  case C of
    ^I:     ...;             // usable wherever a Char constant is
    ^M, ^J: ...;
  end;
  if C in [^A..^Z] then ...; // set of control characters
end;
```

**Semantics & parsing notes** (dcc64 37.0, 2026-11-29; dcc 35.0 and 36.0
identical)

- *Value:* `Ord(UpCase(X)) xor 64`. For the classic range this is the textbook
  "minus 64":

  | Source | Ordinal | | Source | Ordinal |
  |---|---|---|---|---|
  | `^A` .. `^Z`, `^a` .. `^z` | 1 .. 26 | | `^\` | 28 (FS) |
  | `^@` | 0 (NUL) | | `^]` | 29 (GS) |
  | `^[` | 27 (ESC) | | `^^` | 30 (RS) |
  | `^?` | 127 (DEL) | | `^_` | 31 (US) |

  ⚠️ dcc does not stop at that table. **Every** character with ordinal below
  128 is accepted after the caret and mapped by the same xor: `^1` = 113
  (`'q'`), `^!` = 97 (`'a'`), `^;` = 123, `^'` = 103 (the quote does **not**
  open a string), and even whitespace - `^` followed by a space is 96, by a
  tab is 73, by a CR is 77 (`'M'`). A caret starting a statement is such a
  character too: `^;` alone on its line is the character 123 with no `;`
  after it, `E2014 Statement expected, but expression of type 'Char'
  found` at the next token - the `end` of the next line (dcc64 37.0,
  2026-12-18). So `^ M` is the character 96 followed by a
  stray identifier `M` (E2029 `';' expected`), not `^M`.
- *Exactly one character:* `^Mx` is `^M` followed by the identifier `x`
  (E2029). The character after the caret is never the start of an identifier,
  number, string or comment - the lexer must take it raw, before any other
  token rule runs.
- *Ordinal 128 and above:* not a caret character. dcc parses the caret as a
  pointer dereference and fails with E2017 `Pointer type required`
  (`^Ж`, `^` + byte $80 or $FF).
- *Typing:* one element is `Char` (assignable to `Char` and `AnsiChar`,
  `SizeOf` = 2 as a constant); two or more elements are `string`, exactly as
  for `#n` (B.6.1 char-vs-string rule).
- *Caret vs. dereference vs. pointer type:* the meaning of `^` is decided by
  **position**, never by what follows it:
  - in **operand** position (start of an expression, after an operator or `(`,
    `[`, `,`, `:=`, a `case` label, a set element) a caret is a CaretChar;
  - **after** an operand (`P^`, `P^^A`) it is the postfix dereference (ch.10) -
    `P^^A` is `(P^)^` then `A`, hence E2017 when `P^` is not a pointer, and
    `X^M` with an integer `X` is the same error, not a concatenation. A string
    element counts as that operand once whitespace or a comment separates the
    caret from it: `'a' ^M`, `#10 ^M`, `^M ^J` and `^M{x}^J` are `E2017
    Pointer type required`, while the touching `'a'^M` is one literal (B.6.1;
    dcc64 37.0, 2026-10-31);
  - in a **type** position (`PM = ^M`, ch.10) it is the pointer-type
    constructor even when `M` is a single letter that would otherwise be `^M`.

  Three shapes the previous token alone does not decide (dcc64
  37.0, 2026-10-14): after a directive word
  that takes a constant the caret is a character - `property Esc: Char read
  FEsc default ^[;`, `default ^?`; after a reserved word used as a member
  (B.8) it is a dereference - `TC.Array^[0]` with `class var &Array: PA`; and
  after the `>` closing a generic call's type arguments it is a dereference
  too - `TH.GetP<Integer>^.F`, `TH.GetA<Integer>^[1]` - where after a
  comparison's `>` it is a character (`C > ^[`).
- *AST:* a `CaretChar` literal node carrying the raw two-character text; its
  value is `Chr(Ord(UpCase(c)) xor 64)`, or it folds into the enclosing
  `StrLit`.


### B.6.3 Multiline (triple-quoted) string literals

| | |
|---|---|
| **Introduced** | 12 Athens (2023) |
| **Deprecated** | - |
| **Status** | ✅ Current |

A string spanning multiple source lines, delimited by `'''` (or any larger
**odd** count of quotes), for embedding SQL/JSON/HTML/XML without escaping.

**Grammar**

```ebnf
MultilineString = QuoteRun LineBreak { ContentLine LineBreak } Indent QuoteRun ;
QuoteRun        = "'''" { "'" } ;   (* odd count >= 3; open and close counts must match *)
LineBreak       = ?CR LF, LF or CR (B.1)? ;
ContentLine     = ?the characters of one line? ;
Indent          = ?the blanks and tabs that begin the closing line? ;
```

**Example**

```pascal
const SQL =
  '''
  select *
  from Customer
  where Id = :Id
  ''';
```

**Semantics & parsing notes (indentation rules - important for the lexer):**

- *Opening:* the opening `'''` must be **followed by a line break**; content
  starts on the next line. Followed at once: a blank or a comment between
  the quotes and the line break is `E2052 Unterminated string` (dcc64 37.0,
  2026-11-29).
- *The line breaks inside the value are the `{$TEXTBLOCK}` setting's, not
  the source file's* (dcc64 37.0, 2026-11-29). `{$TEXTBLOCK NATIVE}`, the
  start state, gives the target's line break - CR LF on Windows, whether the
  file's own lines end in CR LF or in LF; `{$TEXTBLOCK CR}`, `LF` and `CRLF`
  give that sequence. A literal of the two lines `a` and `b` has Length 4 by
  default and 3 after `{$TEXTBLOCK LF}` or `{$TEXTBLOCK CR}`. The setting
  holds from the directive on and `{$PUSHOPT}` / `{$POPOPT}` save and
  restore it (1.3.4). Another word or none (`{$TEXTBLOCK BOGUS}`,
  `{$TEXTBLOCK}`) is `E1030 Invalid compiler directive: 'TEXTBLOCK'`; the
  word stands on the directive's first line and text after it is not read
  (1.3.1).
- *Never closed:* with no closing run the literal takes in the rest of the
  file, and dcc says nothing of the literal itself: the error is the one the
  file's end gives, `E2029 'END' expected but end of file found` in a body -
  no `E2052` (dcc64 37.0, 2026-12-18).
- *Closing:* the closing `'''` must be on a **line of its own**. dcc finds a
  run of the opening length anywhere in a content line, and one with text
  before it is `E2658 There should be no non-whitespace characters before
  the closing quotes of the text block` (content line `    ab'''`, then
  `E2052 Unterminated string` for the real closing line).
- ⚠️ *It joins nothing by adjacency* - it is a `StringLiteral` of its own,
  not a B.6.1 element: `'''`...`'''#65` and `'x' '''`...`'''` are `E2066
  Missing operator or semicolon` at the closing line, and a `'''` touching a
  preceding element (`#65'''`, `'x''''`) opens no multiline literal at all
  (`E2052 Unterminated string`). `'''`...`''' + #65` compiles (`3abA`).
  dcc64 37.0, 2026-10-31.
- ⚠️ *Indentation base:* the indentation (leading whitespace) of the **closing**
  `'''` defines the "ignored indentation". From every content line, that many
  leading whitespace columns are removed; extra indentation beyond it is kept.
- ⚠️ *Under-indent is an error:* no content line may be **less** indented than the
  closing `'''` → `E2657 Inconsistent indent characters`. The code names the rule
  better than "under-indented" does, because dcc32 37.0 compares the closing
  indentation **character by character** rather than by width, and stops at the
  end of a short line:

  | closing indent | content line | |
  |---|---|---|
  | 4 spaces | `··under` | `E2657` at the `u` |
  | 4 spaces | a single tab | `E2657` - same width would not save it |
  | 4 spaces | `··` (whitespace only) | **ok** - the line simply runs out |
  | 4 spaces | empty | **ok** |
  | 4 spaces | `·····⇥more` | **ok** - the first 4 match; the rest is free |
  | none (column 1) | anything | **ok** |

  So the rule is: *the closing line's indentation must be a character-wise prefix
  of every content line, as far as that line goes.* One report per offending
  line, not per literal, and the same for longer quote runs.
- *Trailing newline:* the line break immediately before the closing `'''` is
  **omitted** from the value; add a blank line to force a trailing newline.
- *Embedding quotes:* use a larger odd run (`'''''`) to embed a literal `'''`.
- *AST:* lower to the same `StrLit` node as B.6.1 after de-indentation; keep
  a flag/raw text if source fidelity is needed.

## B.7 Operators & punctuation tokens

Symbolic tokens the lexer produces:

```ebnf
Punct = ":=" | "+" | "-" | "*" | "/" | "=" | "<>" | "<" | ">" | "<=" | ">="
      | "(" | ")" | "[" | "]" | "." | ".." | "," | ":" | ";" | "^" | "@"
      | "(." | ".)"                  (* legacy alternates for "[" and "]" *) ;
```

Word operators are reserved words (B.4.1): `and or xor not div mod shl shr in is as`.

**Precedence & associativity** (highest → lowest; all binary operators are
**left-associative**):

| Level | Operators | Category |
|-------|-----------|----------|
| - | `.`  `[ ]`  `( )`  `^`(deref, postfix) | selectors of a Designator (B.8) - bind before every prefix operator (B.9) |
| 1 (highest) | `@`  `not`  unary `+`  unary `-` | prefix |
| 2 | `*`  `/`  `div`  `mod`  `and`  `shl`  `shr`  `as` | multiplicative |
| 3 | `+`  `-`  `or`  `xor` | additive |
| 4 (lowest) | `=`  `<>`  `<`  `>`  `<=`  `>=`  `in`  `is`  `is not`(13)  `not in`(13) | relational |

**Semantics & parsing notes**

- ⚠️ *Boolean operators bind tighter than relational.* `a > 0 and b > 0` parses as
  `a > (0 and b) > 0` → type error. The two tests are written `(a > 0) and (b > 0)`.
  This is the single most common precedence surprise; the parse tree follows the
  table strictly - do not special-case it (the one exception dcc makes is `is`
  with a type name on its right - next note).
- `as`/`is` are at multiplicative/relational levels respectively (see ch.12).
  ⚠️ One exception to the table: a TYPE NAME on the right of `is` ends that
  operand, and the result continues as the left operand of the following
  multiplicative/additive operators - `O is TFoo and C` is `(O is TFoo) and C`
  (see 04 §4.9, dcc64 37.0).
- *The inline `if`* (5.4.1) is outside it as well: it stands where a Factor
  does, and its `else` branch is a whole Expression - `1 + if B then 2 else
  3 * 10` is 3 when `B` holds (dcc64 37.0, 2026-11-29).
- `^` has three readings, decided by position - a caret character, the
  postfix dereference, the pointer-type constructor (B.6.2); the last is
  no expression operator.
- *Characters that are no token.* `#`, `$`, `%`, `&` and `'` never stand as
  tokens of their own: they begin a character, a number, an escaped name
  and a string (B.3, B.5, B.6). A character nothing begins with - `?`, `!`,
  `\`, a backquote, `~`, `|`, `"`, a `}` outside a comment - is `E2038
  Illegal character in input file: '?' (#$3F)` (dcc64 37.0, 2026-11-29).
  The character is read as if it were not there. It hides nothing by
  itself: which other errors of its line are said is the rule of 10
  columns (1.3.6) - `N := 1 ? 2;` and `A = "x";` are one E2038 each, the
  errors behind the character standing beside it, and an error on the next
  line is reported as usual (dcc64 37.0, 2026-12-15), while `N := 1 ?`
  with the `2;` 20 columns on is the E2038 and `E2066 Missing operator or
  semicolon`, and a second `?` 11 or more columns after the first a second
  E2038 (dcc64 37.0, 2026-12-20).

---

# Part 2 - Shared grammar productions

These are the canonical non-terminals other chapters reference. Detailed
semantics live in the cited chapters; here we fix the *syntax* and the *names*.

## B.8 Identifiers, names, and designators

```ebnf
IdentList      = Ident { "," Ident } ;
QualifiedIdent = Ident { "." Ident } ;                 (* unit.scope.name *)

Designator     = ( Ident [ GenericArgs ] | Literal | "inherited" [ Ident ]
                 | "(" Expression ")"                   (* parenthesized head *)
                 | ( "string" | "file" ) "(" Expression ")" )
                                 (* a cast by a reserved-word type: 4.10's
                                    TypeCast with these two CastTypes *)
                 { Selector } ;
Selector       = "." MemberName [ GenericArgs ]         (* member access; args → 16.3 *)
               | "[" ExprList "]"                       (* index / array prop *)
               | "(" [ ExprList ] ")"                   (* call *)
               | "^" ;                                  (* pointer dereference *)
MemberName     = Ident                                  (* "&"-escaped words included, B.3 *)
               | ?any reserved word? ;                  (* only after a TYPE, notes; `string`
                                 and `file` after the qualifier System too, 1.2.3 *)
ExprList       = Expression { "," Expression } ;
```

**Semantics & parsing notes**

- A `Designator` covers variable references, field/method access, array
  indexing, calls, and dereference in one left-to-right chain; what each
  `Selector` is - a field, a method call, a default array property - is
  decided by what the part before it names.
- *Every head takes selectors like a name.*
  - A parenthesized expression: `(O as TFoo).Bar`, `(P)^`, `(S)[1]`, `('ab'
    + 'c').Length`, `(I + 1).ToString`, and an anonymous method called in
    place, `(function: Integer begin Result := 7 end)()`, all compile;
    without the parentheses the call is `E2066 Missing operator or
    semicolon` (dcc64 37.0, 2026-10-30).
  - A literal - a helper's members bind to it: `'.amazonaws.com'.Length`,
    `42.ToString`, `nil^`, a caret character too (`^A.IsLetter`,
    `^[.IsControl`; dcc64 37.0).
  - `inherited` alone: `inherited.Foo`.
- *An index list has an index:* `A[]` and `X[0, ]` are `E2029 Expression
  expected but ']' found`; so is a set constructor's `[1, ]` (B.9),
  whose `[]` alone is the empty set (dcc64 37.0, 2026-12-11).
- *A call needs a routine or a procedural value before its `(`.* A
  variable, constant, parameter, field, property or enumeration value of
  any other type (an integer, a string, a set, a record, an object, an
  interface, a Variant, an array) read as a call head is a complete operand
  followed by `(`: `I(1)`, `O.F()`, `S := S(B)` (S a set variable), `var
  Length: Integer; Length := Length('abc')` are `E2066 Missing operator or
  semicolon` at the `(`. A procedure, method or reference type is called
  (`P(1)`); a type name is a cast (4.10). dcc64 37.0, 2026-12-11.
  - A cast to `string` or `file`. The two are reserved words, so the cast
    is no Ident followed by a call but a head of its own: `string(P)[1]`,
    `string(P).Length`, `AssignFile(file(G), 'x')` compile (dcc64 37.0,
    2026-11-29). A cast by a NAMED type is an Ident with a call Selector
    (B.9).
- ⚠️ *After a TYPE name a reserved word is a member name*, with no `&`:
  with `TAnimationType = (&In, ...)` a use is written `TAnimationType.In`.
  Only after a type: with SCOPEDENUMS ON, `TE.In`, `TE.Type` (scoped
  enumeration values), `TC.Array := 1` (a class var) and `TC.Type` (a
  static class function) compile, and `TC.Begin` of an instance method is
  read and then `E2076 This form of method call only allowed for class
  methods or constructor`; after a VALUE - a record or an instance - the
  word is `E2029 Identifier expected but 'IN' found`: `R.In`, `R.Type`,
  `R.End`, `C.Type`, `C.Do`, `C.Array`, `C.Begin`. The `&` escape works
  after a value (`R.&In`, `C.&Do`, `C.&Type`). The same holds for a dotted
  name in a TYPE position (B.11): `TS = TE.In..TE.Mid`,
  `array[TE.Begin..TE.Case] of Integer`, `V: TE.In..TE.Mid` and
  `TArray<TC.Type>` (a nested `&Type`) compile. `asm` there is a name, not
  a block: `L := TLang.Asm;` and `TC.Asm()`, with `TLang = (&Pascal, &Asm,
  &End)` and `class function &Asm`, compile and run the statements after
  them (dcc64 37.0, 2026-10-31).
- The **call-vs-reference** ambiguity (see [05](05-statements.md) §5.1.2) lives
  here: a trailing `(...)` is an explicit call; its **absence** is resolved by
  context.

## B.9 Expressions

```ebnf
Expression   = SimpleExpr { RelOp SimpleExpr } ;        (* left-associative chain *)
(* Comparisons chain left to right, like every binary operator (B.7):
   `1 = 1 = True`, `I > 1 = True` and `2 > 1 in [True]` print TRUE, and
   `1 < 2 < True` prints FALSE - it is `(1 < 2) < True`. dcc64 37.0,
   2026-10-31. *)
RelOp        = "=" | "<>" | "<" | ">" | "<=" | ">=" | "in" | "is"
             | "is" "not" | "not" "in" ;                (* compound forms 13.0 *)
SimpleExpr   = Term { AddOp Term } ;
AddOp        = "+" | "-" | "or" | "xor" ;
Term         = Factor { MulOp Factor } ;
MulOp        = "*" | "/" | "div" | "mod" | "and" | "shl" | "shr" | "as" ;
Factor       = Designator              (* incl. a literal, "(" Expression ")" and a cast, B.8 *)
             | AnonMethodExpr                            (* ch.17 *)
             | "not" Factor
             | "@" Factor
             | ( "+" | "-" ) Factor                       (* unary sign, level 1 *)
             | SetConstructor
             | InlineIfExpr ;                            (* 13.0; see 05 §5.4.1 *)
Literal      = IntLiteral | RealLiteral | StringLiteral | "nil" ;
SetConstructor = "[" [ SetElement { "," SetElement } ] "]" ;
SetElement   = Expression [ ".." Expression ] ;
```

**Semantics & parsing notes**

- This grammar **encodes the B.7 precedence** structurally (relational → additive
  → multiplicative → factor). Implementations using precedence-climbing/Pratt
  parsing must reproduce the same four levels and left-associativity.
- The unary sign lives in `Factor`, not in `SimpleExpr`: `Writeln(-1 and 2)`
  prints `2`, i.e. `(-1) and 2` - unary minus binds at level 1, above
  `and` (dcc64-verified 2026-08).
- The selectors of a `Designator` bind before a prefix operator, a literal's
  included (dcc64 37.0, 2026-09-26): `-2.ToString` is `-(2.ToString)`
  (`E2015`, not the string `'-2'` - write `(-2).ToString`), `-I.Plus1` is
  `-(I.Plus1)`; `-P^` is `-(P^)`, `not P^` is `not (P^)` and `@P^` is
  `@(P^)` (dcc64 37.0, 2026-11-29); `not 5 = 7` is `(not 5) = 7` (False),
  `not` taking only its Factor.
- ⚠️ `is` departs from this grammar when its right operand is a type name: see
  §B.7 and 04 §4.9.
- `[ ... ]` is overloaded: a **set constructor** in expression position vs.
  **indexing** in a `Selector`. Position disambiguates.
- *Cast vs. call:* a type cast (4.10) has no production of its own here.
  `TypeName(Expr)` is a `Designator` - a name and a call `Selector` - and is
  a cast when the name is a type's, a call otherwise; the symbol's kind
  decides. The casts to `string` and `file` are the Designator head of B.8.
  No other type syntax casts: `^T(X)` and `array[0..3] of Byte(X)` are
  E2029 (4.10). Because a type name heads a cast, a type that is no class
  or interface, written as a value, is `E2029 '(' expected` at the token
  after it, and a cast holds one argument (4.10); an intrinsic that takes
  an argument cannot stand without its parentheses, and the type-taking
  ones read a designator (4.11).
- `InlineIfExpr` enters here, giving `if..then..else` an expression role.

## B.10 Constant expressions

```ebnf
ConstExpr = Expression ;   (* must be evaluable at compile time *)
```

**Semantics & parsing notes**

- Syntactically identical to `Expression`; the **constraint** (compile-time
  constant) is enforced semantically. Used for case labels, array bounds, enum
  values, default parameters, and `const` declarations.
- What counts as constant is owned elsewhere: what folds and how a folded
  constant is read - 3.2.1 (a typed constant is not one: `E2026`, 3.2.2);
  the type a fold computes in, its overflow (`E2099`) and division by zero
  (`E2098`) - 4.2.1, `not` and the shifts 4.4; a constant out of its
  target's range (`E1012` / `W1012`) - 2.6.2; the `{$IF}` expression, a
  constant expression with its own name lookup - 1.3.8.

## B.11 Type references

```ebnf
TypeRef    = TypeName                                   (* named/aliased type, incl. generics *)
           | "^" ( TypeName | "string" | "file" )       (* PointerType, 10.1.1 *)
           | "string" [ "[" ConstExpr "]" ]             (* StringType, ch.07; "[N]"
                                                           only where 7.1.3 lists *)
           | ArrayType | RecordType | FileType          (* ch.08, ch.09, 10.2.1; each
                                                           with its own "packed" *)
           | SetType                                    (* 2.4.1 *)
           | EnumType | SubrangeType                    (* 2.2.4, 2.2.5 *)
           | ProceduralType ;                           (* 6.6.1 - but not its
                                                           "reference to" form *)
(* A NAME follows "^" - qualified, nested or generic - or `string` or
   `file`: ^^Integer, ^array[0..1] of Byte, ^record ... end, ^(a, b), ^1..5,
   ^set of Byte, ^procedure and ^string[10] are E2029 - name the type first.
   The types a TypeRef does not take stand only on the right side of a type
   declaration (TypeDef, ch.02): a class, object or interface type and
   "class of" (E2058 Class, interface and object types only allowed in type
   section), "reference to" (E2003 'reference') and "type" T (E2029).
   "packed" before an enumeration, a subrange, a procedural type, a pointer
   or a name is E2006 PACKED not allowed here. dcc64 37.0, 2026-11-29. *)
TypeName    = TypeSegment { "." ( TypeSegment | ?reserved word? ) } ;
TypeSegment = Ident [ GenericArgs ] ;
(* A reserved word is a segment after the first, as it is a MemberName
   (B.8): TC.Type, TC.Array and TC.Type.In for nested types declared &Type,
   &Array, &In; TE.In..TE.Mid; System.string and System.file (1.2.3). The
   head is an Ident: `var D: Type;` beside a type &Type is E2029 Type
   expected but 'TYPE' found. dcc64 37.0, 2026-11-29. *)
(* ⚠️ GenericArgs may appear on EVERY dotted segment, not just the last:
   TDictionary<K,V>.TPairEnumerator, TObjectList<T>.TEnumerator. *)
GenericArgs = "<" TypeRef { "," TypeRef } ">" ;
(* A structural TypeRef - `TG<array[1..2] of Char>`, `TG<(eA, eB)>` - only in
   a type position; in an expression and an inline var's type an argument is
   a TypeName. No class-like type anywhere, and a type whose text ends in an
   expression - a subrange, or a set, an array or a file of one - not as the LAST
   argument, where the expression takes the ">": TP<1..5, Integer> compiles,
   TP<Integer, 1..5> and TG<set of 0..7> are E2029 (16.3.3; dcc64 37.0,
   2026-12-20). *)
```

**Semantics & parsing notes**

- ⚠️ *`<` after a name* opens a list of type arguments or is the less-than
  operator. In an expression the reading is decided by what the name
  denotes, never by the tokens after the list (16.3.1); only a type
  position, a declaration's name and an implementation heading are decided
  from the tokens.
- In a structured type's declaration its fields, methods and properties are
  not in scope (3.3.2), so a member may be named like its own type:
  `Params: Params`. There is no kind filter: a routine's local variable
  `TFoo` hides a unit type `TFoo` in a type position (`E2007` in a
  variable's type; the error of a name that is no type, by position:
  3.3.2).
- Structural type bodies (`record … end`, `array[…] of …`, `set of …`) are
  defined in their chapters (B.13 names them); `TypeRef` is the umbrella
  reference. Where a position narrows it further - a parameter's type, a
  function's result, a type argument - the position's own section says so.

## B.12 Block (declarations + body)

```ebnf
Block         = { DeclSection } CompoundStmt ;
DeclSection   = LabelDeclSection                       (* 5.6.4 *)
              | ConstSection | TypeSection | VarSection
              | ProcedureDeclSection                   (* ch.06 *)
              | ExportsClause ;                        (* global level only, 1.1.3 *)
(* ConstSection - "const" and "resourcestring" - and VarSection - "var" and
   "threadvar" - are ch.03's productions, TypeSection is ch.02's. *)
```

**Semantics & parsing notes**

- A routine body is a `Block`. Declaration sections may repeat and interleave
  (`const` … `var` … `const` …) in modern Object Pascal - do not require a fixed
  order.
- *A section keyword needs at least one declaration*: `var` followed by `const`, `type` followed by
  `begin`, `resourcestring` followed by `threadvar` are each `E2029
  Identifier expected but 'CONST' found` (resp. `'BEGIN'`, `'THREADVAR'`) -
  at the program level, in a routine's block (`var` then `begin`) and in a
  unit's sections (`var` then `implementation`, `const` then `end.`) alike
  (dcc64 37.0, 2026-10-30 and 2026-11-20). ⚠️ Inside a class or a record it
  is narrower: a `var` and a `class var` may stand empty (before `end`, a
  method, anything), and a `const` or a `type` may be ended at once by a
  visibility word (`const public`, `type strict private` compile), while
  before anything else - `end`, `procedure`, `class var` - they are the
  same `E2029 Identifier expected`.
- Not every section is legal in every block: in a routine's block
  `threadvar` is `E2189 Thread local variables cannot be local to a
  function` and `exports` is `E2191 EXPORTS allowed only at global scope`,
  while a local `resourcestring` compiles. dcc64 37.0, 2026-10-30.
- *A block has no empty declaration, and what begins no declaration is one
  error.* Where a declaration may stand - after the program heading
  (`program M; ;`), between a routine heading and its body (`procedure P; ;
  begin`), after a routine's `end;` or a declaration's `;` (`end;;`, `var
  X: Integer;;`, `procedure P; forward;;`), in a unit's sections - a `;`,
  and any other token that begins no declaration there (a number, a
  bracket, a second `uses` - 1.2.1 -, the word `program` - 1.1.1), is
  `E2029 Declaration expected but ';' found` at that token (dcc64 37.0,
  dcc32 37.0 and 35.0, 2026-12-02). An identifier where a `const`, `var` or
  `type` section is still open is read as its next declaration and gets
  that declaration's error instead: `const A = 1; foo bar` is `E2029 '='
  expected but identifier 'bar' found`. A statement list is different:
  `begin ;; end` holds empty statements and compiles (5.1).
- ⚠️ *Declaration-expected recovery* (dcc64 37.0, 2026-12-20 and
  2026-12-21). After `Declaration expected` dcc says nothing and declares
  nothing until a word that starts a declaration or ends the
  declarations:

  ```
  const  resourcestring  var  threadvar  type  label  exports
  procedure  function  constructor  destructor
  begin  asm  end  implementation  initialization  finalization
  ```

  From that word it reads on as if the text between were not there. What
  the skipping takes:
  - *the rest of the section the stray token cut*: `var X: Integer;; Y:
    Integer;` leaves `Y` undeclared (`E2003` where it is used), on one line
    or with the `;` on a line of its own, and a run of `;` is one row
    (`var X: Integer;;;`); `procedure P; forward;; procedure P; begin
    end;` resumes at the second `procedure`;
  - *a whole `uses` clause*, its units neither loaded nor reported -
    `program M; ; uses System.SysUtils, Nope; begin Writeln(IntToStr(1));
    end.` is the E2029 and `E2003 Undeclared identifier: 'IntToStr'`, no
    F2613 for `Nope` - after `program M; ;`, `library L; ;`, `interface ;`
    and `implementation ;` (dcc64 37.0, 2026-12-11), and so the clause
    that is itself the stray token (1.2.1);
  - *the words `program`, `library`, `unit` and `interface`* with the
    heading they begin (1.1.1), *an attribute* (`[Zork] var V: Integer;`
    resumes at `var`, with no W1074), and *`class`* before `procedure`
    (the routine is read from `procedure`);
  - *any other tokens* - names, numbers, brackets, however many lines of
    them.

  The skipped text is still lexed and preprocessed: a comment is a
  comment, a directive is read (`{$MESSAGE 'm'}` prints, an `{$IFDEF}`
  branch not taken hides its words), and an illegal character is its
  `E2038`. The word that ends the skipping is read as it stands there, in
  the block the error stands in. `begin` and `asm` open that block's
  body: the routine's own after a stray token between its heading or its
  declarations and its body (`procedure P; ; begin end;;` is two rows, one
  for each place a `;` strays), the MAIN block at the program level (`junk
  begin end; var V: Integer;` is `E2029 '.' expected but ';' found`).
  `end.` ends the module (W1011 for what follows); `implementation` in a
  program and `finalization` with no `initialization` are a second
  `Declaration expected`; and no word is matched with another - an `end`
  of a skipped `record ... end` is the `end` that stops.
- *In a class, record, interface or object body* a stray `;` (`F:
  Integer;;`, `procedure M;;`, a section word with a `;` after it,
  `public;`) is `E2029 'END' expected but ';' found`, and there dcc does
  read on as if the `;` - or a run of them, on one line or several - were
  not there: `record F: Integer;; G: Integer; end` and the same in a class
  declare `G` (dcc64 37.0, dcc32 37.0 and 35.0, 2026-12-02; dcc64 37.0,
  2026-12-20).
- *Inline `var`/`const`* (10.3+) appear **inside** `CompoundStmt` as statements,
  not in `DeclSection` - see ch.03; they change scope-resolution within the block.
- `CompoundStmt`, `StatementList`, and all statement productions are defined in
  [05-statements.md](05-statements.md).

## B.13 Non-terminals owned by the chapters

Every non-terminal the grammar uses is defined once: in B.3 - B.12 above,
or in the chapter that owns the construct - the section this table names.
A chapter's grammar umbrella may repeat a production of one of its own
sections; the section is the owner.

| Defined in | Non-terminals |
|---|---|
| ch.01, chapter grammar | `SourceFile`, `Unit` |
| 1.1.1 | `Program`, `ProgramBody` |
| 1.1.2 | `ImplDecl`, `ImplementationSection`, `InitSection`, `InterfaceDecl`, `InterfaceSection` |
| 1.1.3 | `ContainsClause`, `ContainsEntry`, `ExportEntry`, `ExportsClause`, `Library`, `Package`, `RequiresClause` |
| 1.2.1 | `UsesClause`, `UsesEntry` |
| 1.3.1 | `LongOption`, `LongSwitch`, `SwitchDirective`, `SwitchGroup`, `SwitchItem`, `SwitchLetter`, `Value` |
| 1.3.2 | `CondCompile` |
| 1.3.3 | `FileRef`, `IncludeDirective` |
| 1.3.4 | `PopOptDirective`, `PushOptDirective` |
| 1.3.6 | `HintsDirective`, `MessageDirective`, `WarnDirective`, `WarnId`, `WarningsDirective` |
| ch.02, chapter grammar | `OrdinalType`, `StructuredType`, `TypeDecl`, `TypeDef`, `TypeSection`, `TypeSpec` |
| 2.2.4 | `EnumElem`, `EnumType` |
| 2.2.5 | `SubrangeType` |
| 2.4.1 | `SetType` |
| 2.5.1 | `DistinctType` |
| 2.5.2 | `HintDirective`, `HintDirectives` |
| ch.03, chapter grammar | `ConstDecl`, `ConstSection`, `FieldInit`, `TypedConstValue`, `VarSection`, `VarTail` |
| 3.1.1 | `VarDecl` |
| 3.1.3 | `InlineConstStmt`, `InlineVarStmt` |
| 3.1.4 | `AbsoluteTarget`, `AbsoluteVar` |
| 3.1.5 | `ThreadVarDecl`, `ThreadVarSection` |
| 3.2.1 | `TrueConstDecl` |
| 3.2.2 | `TypedConstDecl` |
| 3.2.3 | `ResStringDecl`, `ResourceStringSection` |
| 4.10 | `CastType`, `TypeCast` |
| 4.11.1 | `NameOfArg`, `NameOfCall` |
| 4.11.2 | `WriteArg` |
| 4.11.3 | `NamedArg` |
| ch.05, chapter grammar | `SimpleStatement`, `Statement`, `StatementList`, `StructuredStatement` |
| 5.1.1 | `Assignment` |
| 5.1.2 | `ActualParams`, `CallStatement` |
| 5.2.1 | `CompoundStmt` |
| 5.3.1 | `IfStmt` |
| 5.3.2 | `CaseLabel`, `CaseLabels`, `CaseSelector`, `CaseStmt` |
| 5.4.1 | `InlineIfExpr` |
| 5.5.1 | `ForStmt` |
| 5.5.2 | `ForInStmt` |
| 5.5.3 | `WhileStmt` |
| 5.5.4 | `RepeatStmt` |
| 5.6.4 | `GotoStmt`, `LabelDeclSection`, `LabelId` |
| 5.7 | `WithStmt` |
| ch.06, chapter grammar | `AttrName`, `Directive`, `FormalParam`, `FormalParams`, `HeadingTypeParams`, `ImplName`, `ParamModifier`, `ProcHeading`, `ProcedureDeclSection` |
| 6.1.2 | `ForwardOrExternal` |
| 6.2.6 | `ParamTName`, `ParamType`, `ResultType` |
| 6.5.1 | `CallConv`, `CallDirective` |
| 6.6.1 | `DeclaredProcType`, `DirStart`, `ProcSignature`, `ProceduralType` |
| 6.7.1 | `ExternalDecl` |
| 6.8 | `NoReturnDirective` |
| 6.10 | `AsmBlock`, `AsmStmt` |
| ch.07, chapter grammar | `StringType` |
| 7.1.2 | `CodePageStringType` |
| ch.08, chapter grammar | `ArrayType`, `IndexType`, `IndexTypes` |
| 8.1.1 | `StaticArrayType` |
| 8.2.1 | `DynamicArrayType` |
| ch.09, chapter grammar | `FieldDecl`, `FieldList`, `RecordBody`, `RecordMember`, `RecordType`, `RecordVisibility` |
| 9.1.3 | `VariantField`, `VariantPart` |
| 9.3.1 | `OperatorDecl`, `OperatorName` |
| 9.4.1 | `ManagedOp` |
| ch.10, chapter grammar | `FileType`, `PointerType` |
| ch.11, chapter grammar | `Ancestor`, `ClassBody`, `ClassMember`, `ClassModifier`, `ClassType`, `Heritage`, `InterfaceList`, `MethodDecl`, `MethodHead`, `Visibility` |
| 11.1.3 | `BindingDirective`, `MethodDirective`, `MethodDirectives`, `TailDirective` |
| 11.5 | `ObjectType` |
| 12.1.2 | `InheritedExpr` |
| 12.3.1 | `MessageMethod` |
| ch.13, chapter grammar | `DispSpec`, `PropArray`, `PropertyDecl` |
| ch.14, chapter grammar | `BracketItem`, `InterfaceMember`, `InterfaceType`, `IntfBracket`, `IntfMethodDirective` |
| 14.1.2 | `DispInterfaceType`, `DispMember` |
| 14.2.2 | `MethodResolution` |
| 14.4.1 | `ImplementsClause` |
| 14.5.2 | `IntfPropertyDecl` |
| ch.15, chapter grammar | `ClassMethod`, `ClassProperty`, `ClassVarDecl`, `HelperBody`, `HelperMember`, `HelperType` |
| 15.2.1 | `ClassRefType` |
| 15.2.2 | `TypeOfType` |
| 15.3.1 | `ClassHelper` |
| 15.3.2 | `RecordHelper` |
| ch.16, chapter grammar | `Constraint`, `ConstraintList`, `GenericParams`, `TypeParamDecl`, `TypeParamName` |
| ch.17, chapter grammar | `AnonMethodExpr`, `AnonMethodType` |
| ch.18, chapter grammar | `ExceptPart`, `ExceptionHandler`, `FinallyPart`, `HandlerList`, `RaiseStmt`, `TryStmt` |
| ch.19, chapter grammar | `RttiClause`, `RttiDirective`, `RttiVisibilitySpec` |
| 19.3.2 | `Attribute`, `AttributeGroup`, `AttributeGroups` |
