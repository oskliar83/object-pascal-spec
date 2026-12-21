# Appendix A - Object Pascal Version History

Source-of-truth table for the **Introduced** / **Deprecated** tags used
throughout this reference. "Key language additions" lists only *language &
compiler* milestones - not RTL/VCL/IDE.

> The rows follow the "What's New" pages of each release. A cell marked
> `[n]` has a note below the table.

| Version | Codename | Year | Key language / compiler additions |
|---------|----------|------|-----------------------------------|
| Turbo / Wirth Pascal | - | pre-1995 | Core Pascal: types, records, sets, pointers, `for`/`while`/`repeat`, units, `with`, `goto` |
| Delphi 1 | - | 1995 | Object Pascal: classes (`TObject` model), exceptions, properties, RTTI (classic), 16-bit |
| Delphi 2 | - | 1996 | 32-bit; long (`AnsiString`) strings; `Variant`; `Currency` |
| Delphi 3 | - | 1997 | **Interfaces** (`IInterface`/reference counting); packages; method resolution clauses |
| Delphi 4 | - | 1998 | **Dynamic arrays**; **method overloading**; **default parameters**; `Int64` |
| Delphi 5 | - | 1999 | (minor language changes) |
| Delphi 6 | - | 2001 | `Variant` improvements; cross-platform (Kylix) groundwork; `{$IF}` / `{$ELSEIF}` expressions with `Defined` and `Declared`, `CompilerVersion` / `RTLVersion` (1.3.2, 1.3.5, 1.3.8, 1.3.9); `{$WARN}`, `{$MESSAGE}` (1.3.6) |
| Delphi 7 | - | 2002 | Compiler warnings/hints maturity; `deprecated`/`platform`/`library` hint directives `[7]` |
| Delphi 8 | - | 2003 | .NET compiler (language extensions for .NET; later dropped) |
| Delphi 2005 | - | 2004 | **Inline functions** (`inline`); **`for-in` loop**; nested types/constants; multi-unit namespaces groundwork |
| Delphi 2006 | (BDS) | 2005 | **Records with methods**; **operator overloading** (on records) `[1]`; **class helpers**; **strict private/protected**; **`sealed`/`final`/`abstract`** classes; class `var` |
| Delphi 2007 | - | 2007 | (minor; Unicode prep) |
| Delphi 2009 | - | 2008 | **Generics** (Win32 native); **anonymous methods**; **Unicode `string` = `UnicodeString`**; `AnsiString` with codepage; `Default(T)` (4.11); `{$POINTERMATH}` (4.8, 10.1.4) |
| Delphi 2010 | - | 2009 | **Extended RTTI**; **custom attributes**; **class constructors/destructors**; `delayed` external |
| Delphi XE | - | 2010 | Regular-expressions RTL (lib); language stable |
| Delphi XE2 | - | 2011 | **64-bit Windows compiler**; FireMonkey; `PByte`-style pointer math contexts; initial macOS compiler `[6]`; `const [Ref]` parameters `[8]` |
| Delphi XE3 | - | 2012 | **Record helpers for intrinsic types** (string, Integer, Double, …) `[2]` |
| Delphi XE4 | - | 2013 | **Mobile (iOS) ARM compiler**; **ARC** (automatic reference counting) for objects on mobile 🧪 `[4]`; `String` immutability rules on mobile |
| Delphi XE5 | - | 2013 | Android ARM compiler |
| Delphi XE6 | - | 2014 | (minor) |
| Delphi XE7 | - | 2014 | **Dynamic array** `+` concatenation & literal init for managed types; the compile-time intrinsics `GetTypeKind`, `IsManagedType`, `HasWeakRef`, `IsConstValue` (4.11) |
| Delphi XE8 | - | 2015 | `FixedInt`/`FixedUInt`; extended type helpers reach; first ARM 64-bit compiler, targeting iOS `[6]` |
| Delphi 10.0 | Seattle | 2015 | (minor) |
| Delphi 10.1 | Berlin | 2016 | **`[weak]`/`[unsafe]`/`[volatile]` attributes on ALL compilers** (previously mobile/ARC-only) `[3]`; `UTF8String`/`RawByteString` restored on mobile |
| Delphi 10.2 | Tokyo | 2017 | **Linux (x64) compiler**; (minor language) |
| Delphi 10.3 | Rio | 2018 | **Inline variables** (`var x := …` in a block) + **type inference**; mobile ARC **deprecated** (path to removal) 🧪 |
| Delphi 10.4 | Sydney | 2020 | **Custom managed records** (record `operator Initialize/Finalize/Assign`); **ARC removed** - unified manual memory model on all platforms |
| Delphi 11 | Alexandria | 2021 | **Binary literals** (`%1010`); **digit separator** (`1_000_000`); native macOS ARM64 (Apple M1) codegen `[6]` |
| Delphi 12 | Athens | 2023 | **Multiline / long string literals** (triple-quote `'''`); weak type alias for `NativeInt`; NaN comparison handling; disabling FP exceptions across platforms |
| Delphi 13 | Florence | 2025 | **Inline `if` (ternary) operator**; **`unmanaged` generic constraint** (16.4.1); **`NameOf`** intrinsic; **`{$PUSHOPT}`/`{$POPOPT}`** directives; **`is not` / `not in`** operators; **`noreturn`** directive; implicit `Self` in record `Initialize`/`Finalize` operators; 64-bit IDE (not language) |
| Delphi 13.1 | Florence | 2026 | **Arm64EC compiler** (Windows-on-Arm, LLVM 20) - *no new syntax* `[5]`; compiler fixes: AnsiChar/ShortString overload regression, ternary-`if` type-compatibility improvements; new warning W1080 (`noreturn` proc with return path) |

## Notes on contentious version tags

1. **Operator overloading**: introduced for *records* in Delphi 2006;
   classes do not support operator overloading.
2. **Record helpers for intrinsic types**: **XE3** - `TStringHelper`,
   `42.ToString` etc. date from XE3.
3. **`[weak]`/`[unsafe]`/`[volatile]`**: introduced with mobile ARC (XE4-era),
   extended to **all compilers in 10.1 Berlin**; survived ARC removal.
4. **ARC** (🧪): lived only on the mobile/NextGen compilers (XE4 → 10.3),
   fully **removed in 10.4**. Treat all ARC-specific syntax as historical.
5. **Delphi 13.1**: Arm64EC is a new target, not new syntax. A point
   release keeps the version number - 13.1 is `CompilerVersion = 37.0`,
   `RTLVersion = 37.0` and `VER370` - so `{$IF}` cannot tell it from 13.0
   (1.3.5).
6. **Platform compilers**: the first macOS compiler (Intel) is dated XE2, the
   first ARM 64-bit compiler (iOS) XE8, and the macOS ARM64 compiler
   Delphi 11. These three versions are not confirmed. The 37.0 toolchain has
   the ARM64 iOS and ARM64 macOS targets.
7. **Tags the chapters give with a span.** Three tags are a span of two
   releases in the chapters, and the table's row is one end of it; which
   release it was is not confirmed for any of them: the hint directives
   (2.5.2, 2.5.3: "Delphi 6/7" - the `{$WARN}` directive that governs
   their warnings is dated Delphi 6 in 1.3.6; the row here is Delphi 7),
   nested types and constants (11.4.1: "Delphi 2005/2006"; the row here
   is Delphi 2005) and class helpers (15.3.1: "Delphi 2005/2006"; the row
   here is Delphi 2006).
8. **`const [Ref]`**: dated "about XE2" in 6.2.3 and 19.3.3; the version
   is not confirmed.

Not Delphi: `constref` is FreePascal's equivalent of Delphi's `const
[Ref]`; dcc does not know the word (6.2.3). The `unmanaged` constraint of
the Delphi 13 row is absent from dcc 36.0 (16.4.1).
