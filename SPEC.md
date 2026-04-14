# SonicWeave Interchange Format Specification

The `.swi` format (SonicWeave Interchange) is a data-only subset of the SonicWeave language designed for lossless, unambiguous transfer of microtonal tuning data between programs. It is intentionally narrow: where the full `.sw` DSL is a general-purpose programming environment with variables, functions, and control flow, `.swi` is a flat list of precisely-encoded intervals that any conforming parser can read without understanding the rest of the language.

> **Relationship to `.sw`:** Every valid `.swi` file is also valid SonicWeave source code. The reverse is not true — arbitrary `.sw` programs are not valid `.swi`. Conforming producers should generate only constructs described in this document; conforming consumers may accept the full SonicWeave expression grammar where it overlaps with this spec.

---

## Table of Contents

1. [Lexical Structure](#lexical-structure)
   1. [Character Encoding](#character-encoding)
   2. [Comments](#comments)
   3. [Whitespace and Blank Lines](#whitespace-and-blank-lines)
   4. [Statement Terminators](#statement-terminators)
2. [File Structure](#file-structure)
3. [Primitive Lexical Elements](#primitive-lexical-elements)
   1. [Strings](#strings)
   2. [Colors and `niente`](#colors-and-niente)
4. [Monzo Literals](#monzo-literals)
   1. [Basic Syntax](#basic-syntax)
   2. [Vector Components](#vector-components)
   3. [Basis Elements](#basis-elements)
5. [Encoding Rules](#encoding-rules)
   1. [Standard 23-Limit Rationals](#standard-23-limit-rationals)
      1. [Linear Interpretation](#linear-interpretation)
      2. [Logarithmic Interpretation](#logarithmic-interpretation)
   2. [Higher-Prime Rationals and Residuals](#higher-prime-rationals-and-residuals)
   3. [EDO Fractions](#edo-fractions)
   4. [Real (Irrational) Values](#real-irrational-values)
   5. [Absolute Pitches (Hz)](#absolute-pitches-hz)
   6. [Real Absolute Pitches](#real-absolute-pitches)
   7. [EDO Step Offsets](#edo-step-offsets)
   8. [Special Values: Zero, Negative, Infinity, NaN](#special-values-zero-negative-infinity-nan)
9. [Interval Entry Format](#interval-entry-format)
10. [Unison Frequency Declaration](#unison-frequency-declaration)
11. [Equave and Scale Repetition](#equave-and-scale-repetition)
12. [Canonical Form and Accepted Variants](#canonical-form-and-accepted-variants)
13. [Annotated Example](#annotated-example)
14. [Formal Grammar Summary](#formal-grammar-summary)

---

## Lexical Structure

### Character Encoding

`.swi` files are UTF-8 encoded. Line endings may be LF (`\n`), CR+LF (`\r\n`), or CR (`\r`).

### Comments

Comments use OCaml-style delimiters. Everything between `(*` and `*)` is ignored, including newlines. **Comments may be nested**, so `(*` inside a comment must be matched by a corresponding `*)` before the outer comment closes.

```ocaml
(* This is a single-line comment *)

(*
  This comment spans
  multiple lines.
  (* This nested comment is fine. *)
  Still part of the outer comment.
*)
```

### Whitespace and Blank Lines

Lines containing only whitespace (spaces, tabs) are silently ignored. Indentation and extra blank lines between entries are permitted anywhere.

### Statement Terminators

Each statement (title, unison frequency declaration, or interval entry) is terminated by a newline. A semicolon `;` may optionally appear at the end of a statement as an alternative terminator. This is useful for single-line or compact representations, but conventional multi-line files do not use semicolons.

```ocaml
"Title"; 1 = [1 3 1 1>@Hz.2.5.11; [1> "" white;
```

---

## File Structure

A `.swi` file has three parts, in this order:

1. **Scale title** — exactly one JSON string literal; mandatory, even if empty.
2. **Unison frequency declaration** — an optional `1 = <monzo>` statement.
3. **Interval list** — zero or more interval entries.

Comments and blank lines may appear anywhere between or around these parts.

```
file        ::= title unison? interval*
title       ::= json-string
unison      ::= "1" "=" monzo-literal
interval    ::= monzo-literal json-string color
```

> **Why is the title mandatory?** Untitled scales must still provide an empty string `""`. This keeps the format unambiguous: a parser can always locate the title at the first string literal without conditional logic.

---

## Primitive Lexical Elements

### Strings

Strings are JSON-encoded: they begin and end with a double-quote `"`. Any literal `"` inside a string must be escaped as `\"`, and a literal backslash as `\\`. Standard JSON escape sequences (`\n`, `\t`, `\uXXXX`, etc.) are all valid.

```ocaml
"Simple label"
"Label with \"quotes\" inside"
"Multi-line\nlabel"
""
```

Single-quoted strings (e.g., `'label'`) are legal SonicWeave but are **not part of the canonical interchange form**. Producers should always use double-quoted JSON strings.

### Colors and `niente`

An interval's color is one of the following:

| Form | Examples | Notes |
|---|---|---|
| `niente` | `niente` | Keyword meaning "no color" |
| Named CSS color | `red`, `white`, `black`, `cornflowerblue` | Any of the 148 standard CSS named colors |
| 3-digit hex | `#f02`, `#0ff` | Expands to 6-digit: `#ff0022`, `#00ffff` |
| 6-digit hex | `#ff0000`, `#aabbcc` | Standard RGB hex notation |
| `rgb()`/`rgba()` | `rgb(255 128 0)`, `rgba(255 50% 0 / 50%)` | Modern CSS syntax (no legacy commas) |
| `hsl()`/`hsla()` | `hsl(0deg 100% 50%)`, `hsla(-40deg 25% 70% / .5)` | Hue in degrees is optional |

> **Note on `rgb()`/`hsl()`:** SonicWeave uses the **modern** CSS color syntax: channel values are separated by spaces, not commas. The optional alpha channel follows a `/`. The `rgba()` and `hsla()` forms are accepted as aliases for `rgb()` and `hsl()` respectively.

Named colors are identifiers resolved at evaluation time from the standard CSS named color table. The token `niente` is a reserved keyword distinct from any color.

---

## Monzo Literals

The monzo literal is the **sole encoding vehicle** for all interval values in `.swi`. Every interval — whether a JI ratio, an EDO fraction, an absolute frequency, or a floating-point approximation — is expressed as a monzo.

### Basic Syntax

```
monzo  ::=  "[" components ">" ("@" basis)?
```

The `[` opens the vector, `>` (or the Unicode alternative `⟩`) closes it. Components are separated by whitespace or commas. The optional `@basis` suffix specifies the primes (or special symbols) that the components refer to.

```ocaml
[>                          (* empty monzo — rational unity, 1/1 *)
[-4 4 -1>                   (* plain 23-limit monzo — no basis needed *)
[-4 1>@2.29                 (* subgroup monzo — basis is explicit *)
[1 3 1 1>@Hz.2.5.11         (* absolute pitch with Hz echelon *)
[1981.7953553667824>@rc      (* real value in cents *)
```

When no `@` suffix is present, the components correspond to the **standard 23-limit basis** `[2, 3, 5, 7, 11, 13, 17, 19, 23]` in that order. Components beyond the ninth are an error; trailing zeros may be omitted.

### Vector Components

Each component represents an exponent and comes in three forms, which have distinct semantic meanings:

| Form | Syntax example | Meaning |
|---|---|---|
| **Integer** | `-4`, `1`, `0` | Exact integer exponent; value is algebraic |
| **Rational fraction** | `7/12`, `10/13`, `1/9007199254740991` | Exact rational exponent; value is algebraic (e.g., an EDO step) |
| **Real float** | `1200.`, `0.`, `1981.7953553667824` | Floating-point exponent; value is a real (irrational) approximation |

The distinction between integer/rational and float is **semantically significant**: integer and rational exponents describe algebraically exact values; a float component indicates that the value is not expressible as a finite product of rational prime powers and is stored as a real-number approximation.

> **Distinguishing floats from integers:** A float component always contains a decimal point `.`. A plain integer like `1` is exact; `1.` (with trailing dot) is a float. This matters especially for the `Hz` and `rc` basis elements.

Components may be separated by whitespace or by commas.

### Basis Elements

The `@basis` suffix is a dot-separated list of **basis elements**, one per component. The basis elements recognized in `.swi` are:

| Token | Meaning |
|---|---|
| `Hz` | Frequency dimension; the component is the exponent of Hz |
| `rc` | Real cents; the component is a floating-point value in cents |
| `inf` | IEEE infinity marker; see [Special Values](#special-values-zero-negative-infinity-nan) |
| `-1` | Negative sign marker; component must be `1` |
| `0` | Zero numerator marker; component must be `1` |
| `1°` | EDO step offset; the component is an integer step count |
| Any integer ≥ 2 | A prime (or non-prime factor); standard JI component |
| Empty string | Padding element with no value contribution (used for visual alignment) |

Basis elements are applied positionally: the first element matches the first component, the second matches the second, and so on. The basis and component lists must be the same length.

> **`s` (seconds) as a basis element:** The `s` token is a valid SonicWeave basis element for absolute values measured in seconds rather than Hz. Conforming producers should normalize durations to frequencies (Hz) in canonical output. Consumers should accept `s` but may convert it to Hz internally. This spec focuses on the `Hz`-normalized form.

---

## Encoding Rules

This section describes how each class of musical value maps to its canonical monzo representation. Understanding these rules is essential for both producing and parsing `.swi` files.

### Standard 23-Limit Rationals

A rational interval whose complete prime factorization involves only primes `{2, 3, 5, 7, 11, 13, 17, 19, 23}` is encoded as a **plain monzo** with no `@` suffix.

The nine components correspond to the exponents of `[2, 3, 5, 7, 11, 13, 17, 19, 23]` in that fixed order. Trailing zero components are omitted. All components are integers.

```ocaml
[>             (* 2^0 * 3^0 * ... = 1/1 *)
[1>            (* 2^1 = 2/1, the octave *)
[-4 4 -1>      (* 2^-4 * 3^4 * 5^-1 = 81/80 *)
[-4 0 0 0 0 0 0 0 1>   (* 2^-4 * 23^1 = 23/16 *)
```

The last example, `23/16`, uses 9 components because 23 is the ninth prime. Even though components 2–8 are zero, they must be present as placeholders so the ninth component `1` lands in the correct slot.

> **The 23-limit boundary:** If all prime factors of the ratio are ≤ 23, use a plain monzo. If any prime factor is > 23, use a subgroup monzo with an explicit `@` basis. The threshold of 23 corresponds to exactly 9 primes.

#### Linear Interpretation

A 23-limit monzo $\left[e_2, e_3, e_5, \ldots, e_{23} \right>$ denotes the real number (frequency ratio) obtained by raising each prime to its corresponding exponent and multiplying:

$$\prod_{p \in \{2,3,5,7,11,13,17,19,23\}} p^{e_p}$$

For example, $\left[-4\ 4\ -1\right>$ = $2^{-4} \cdot 3^4 \cdot 5^{-1} = \frac{81}{80} \approx 1.0125$.

#### Logarithmic Interpretation

Equivalently, the interval can be expressed in cents by taking the dot product of the exponent vector with the **JIP** (Just Intonation Point) — a row vector of the cents values of each prime:

$$\text{JIP} = \left\langle 1200.,\ 1901.955\ldots,\ 2786.314\ldots,\ 3368.826\ldots,\ \ldots,\ 5428.274\ldots \right]$$

where each entry is $1200 \cdot \log_2(p)$ for the corresponding prime $p$.

$$\text{cents} = \sum_{p \in \{2,3,\ldots,23\}} 1200 \cdot \log_2(p) \cdot e_p$$

For example, the 23-limit monzo $\left[-4\ 4\ -1\right>$ yields $-4 \times 1200 + 4 \times 1901.955 - 1 \times 2786.314 \approx 21.506$ cents (the syntonic comma).

> The linear and logarithmic interpretations are equivalent; use whichever is more convenient for the task. Most pitch-processing code works in cents (logarithmic); most ratio arithmetic works in the linear domain.

### Higher-Prime Rationals and Residuals

When a rational interval's prime factorization includes primes above 23, the monzo uses an explicit subgroup basis listing only the primes that actually appear, in ascending order.

```ocaml
[-4 1>@2.29          (* 2^-4 * 29^1 = 29/16 *)
[-1 1>@29.31         (* 29^-1 * 31^1 = 31/29 *)
[-9 1>@2.899         (* 2^-9 * 899^1 = 899/512; 899 is composite but that's OK *)
```

The basis elements are positive integers. They do not have to be prime — any integer ≥ 2 is permitted — but they should correspond to actual factors of the value. The ordering convention is ascending.

**Residual fractions** (when the numerator or denominator contains a factor that does not fit in the standard 9 primes and also not as a simple prime) are encoded similarly, with each factor getting its own slot. If a denominator factor is present, it receives a component of `-1`; if a denominator factor is larger than the numerator factor, the pair is reordered so the numerator comes first:

```ocaml
(* 9007199254740991/9007199254740990 — enormous but rational *)
[-1 -1 -1 -1 -1 1>@2.3.5.53.5664905191661.9007199254740991
```

### EDO Fractions

Equal temperament intervals that are rational fractions of an equave (e.g., `7\12`, the 12-TET fifth) are encoded with **fractional vector components** — the component is a ratio `n/d` rather than a plain integer.

```ocaml
[7/12>           (* 7 steps of 12-EDO: 2^(7/12) *)
[0 10/13>        (* 10 steps of 13-ED3: 3^(10/13) *)
```

The absence of an `@` means these use the standard basis: the first component is the exponent of 2, the second is the exponent of 3. A component `7/12` for the 2-slot means `2^(7/12)`.

> **Distinction from real values:** `7/12` is an exact rational exponent — the value is algebraically `2^(7/12)`, which is irrational as a frequency ratio but still exactly representable. This is different from a float component like `700.`, which is a floating-point approximation stored in cents.

Fractional components may also appear in subgroup monzos:

```ocaml
[-2 1/2>@2.29    (* 2^(-2) * 29^(1/2) = sqrt(29)/4 *)
[0 0 0 1/9007199254740991>   (* 7^(1/n) for enormous n *)
```

### Real (Irrational) Values

Values that cannot be expressed as any finite product of rational prime powers — including transcendental constants like π, and floating-point numbers that are not rational — are encoded in **real cents** using the `rc` basis element. The single component is a floating-point number representing the value in cents (1200 * log₂(ratio)).

```ocaml
[0.>@rc                       (* 1r — real unity; 0 real cents *)
[1200.>@rc                    (* 2r — real octave; 1200 real cents *)
[1981.7953553667824>@rc        (* π (pi) — pi * 1Hz in cents would be different *)
[246.80000000000007>@rc        (* some floating-point value in cents *)
```

The component is always a **float** (contains `.`). Even `0` real cents is written as `0.` to signal that the value is a real-domain approximation rather than the exact rational unity.

> **Why "real cents"?** The `rc` encoding avoids ambiguity: a component of `1200` (integer) would mean 2^1200, which is astronomically large. A component of `1200.` (float) is interpreted as 1200 cents = 2^(1200/1200) = 2. The decimal point is the semantic switch between exponent space and cents space.

### Absolute Pitches (Hz)

Absolute intervals (specific frequencies, not ratios) have `Hz` as the first basis element. The `Hz` component's exponent is a **positive integer `1`** for standard frequencies. Remaining basis elements and components encode the scalar part of the frequency in the usual prime-factorization form.

```ocaml
[1 3 1 1>@Hz.2.5.11    (* 1Hz * 2^3 * 5^1 * 11^1 = 440 Hz *)
```

Reading this: the value is `Hz^1 * 2^3 * 5^1 * 11^1`. Since `Hz` is cycles per second, and `440 = 8 × 5 × 11`, this represents exactly 440 Hz.

**Durations** (in seconds rather than Hz) have a `Hz` component of `-1`, meaning `Hz^(-1) = s`:

```ocaml
[-1 -2 -2>@Hz.2.5    (* Hz^-1 * 2^-2 * 5^-2 = (1/100) s = 10ms *)
```

> **Normalization note:** Canonical producers should express durations as periods (`Hz^(-1)` form) rather than using the `s` basis element directly. The relationship is `Hz^(-1) = 1 second × [rational scalar]`. Tools consuming `.swi` files may normalize periods to frequencies by inverting the Hz component.

**Normalizing an absolute value to a plain frequency:** Given a monzo with Hz component $e_\text{Hz}$, raise the entire value to the power $\frac{1}{e_\text{Hz}}$:

$$x_\text{normalized} = x^{1 / e_\text{Hz}}$$

This converts any absolute quantity (whether frequency with $e_\text{Hz} = 1$, duration with $e_\text{Hz} = -1$, or any other power) to a value in plain Hz. For example, a duration monzo with $e_\text{Hz} = -1$ becomes a frequency when raised to the $-1$ power.

> **Recommendation for runtimes:** After parsing all absolute intervals, normalize them to Hz using the formula above, then divide each by the unison frequency to obtain a dimensionless relative interval. This form — a plain ratio — is the most convenient for building a periodic scale, since it can be multiplied by the equave to repeat.

### Real Absolute Pitches

When the scalar part of a frequency is not a rational number, the `Hz` component is a **float** (containing `.`) and the `rc` basis element carries the scalar in real cents:

```ocaml
[1. 1981.7953553667824>@Hz.rc    (* π Hz ≈ 3.14159… Hz *)
```

The `Hz` component `1.` (float one) signals that this is a real-valued Hz quantity. The `rc` component carries the cents value of the scalar factor. This is the only case where `Hz` and `rc` appear together.

### EDO Step Offsets

Some intervals carry an additional **EDO step offset** — an abstract integer count of scale steps that is attached to the interval alongside its pitch value. This is used to preserve step information through tempering. The `1°` basis element, which is always **first** in the basis, carries this offset.

```ocaml
[5>@1°                        (* 5 pure abstract steps, no pitch value *)
[5 -1 1>@1°.3.5               (* 5 steps, pitch value 5/3 *)
[-3 -1 1>@1°.3.5              (* -3 steps, pitch value 5/3 — note signed step count *)
[1 1 2 1>@1°.Hz.3.37          (* 1 step + absolute pitch *)
```

The step count component is always an **integer**. If the interval has no JI value beyond its step count (pure tempering), the monzo contains only the `1°` slot:

```ocaml
[5>@1°    (* /P1 — abstract 5-step interval with no specific tuning *)
```

When both a step offset and pitch components are present, the `1°` slot and component come first, followed by the remaining basis elements and components in the usual encoding.

### Special Values: Zero, Negative, Infinity, NaN

The following special values are encoded using dedicated basis elements. These cover the full range of IEEE 754 floating-point special cases plus the rational zero.

#### Rational Zero

The rational number 0 (zero frequency ratio) uses the `0` basis element with component `1`:

```ocaml
[1>@0    (* rational 0 *)
```

#### Real Zero

The real number 0.0 is encoded as "1 divided by infinity" using the `inf` basis element with component `-1`:

```ocaml
[-1>@inf    (* real 0.0 — the value 1/∞ *)
```

#### Negative Rational Values

A negative rational value is encoded by prepending a `-1` basis element with component `1`, followed by the remaining encoding of the absolute value:

```ocaml
[1 1>@-1.2    (* -2 — negative rational: (-1)^1 * 2^1 *)
[1>@-1        (* -1 — negative rational unity *)
```

#### Negative Real Values

A negative real value similarly uses the `-1` prefix, then the `rc` encoding of the absolute value:

```ocaml
[1 1200.>@-1.rc    (* -2r — negative real version of the octave *)
```

#### Positive Infinity

Positive infinity uses the `inf` basis element with component `1`:

```ocaml
[1>@inf    (* +∞ *)
```

#### Negative Infinity

Negative infinity combines the `-1` prefix with the `inf` marker:

```ocaml
[1 1>@-1.inf    (* -∞ *)
```

For an absolute (Hz) negative infinity:

```ocaml
[1. 1 1>@Hz.-1.inf    (* -∞ Hz — the Hz component is float 1. *)
```

#### Not-a-Number (NaN)

NaN is the only value that combines `0` and `inf`. It uses both simultaneously:

```ocaml
[1 1>@0.inf    (* NaN — zero times infinity, indeterminate *)
```

> **NaN normalization:** When a NaN value carries an absolute (Hz) dimension, the Hz information is dropped and the result is normalized to the dimensionless `[1 1>@0.inf`. A conforming parser can treat all `[1 1>@0.inf` as NaN regardless of context.

> **NaN indicates user error.** The presence of a NaN in a scale almost always reflects an invalid computation in the source program (e.g., `asin(2)`, division of zero by zero). Runtimes consuming `.swi` files are expected to **output silence** for scale degrees that evaluate to NaN, rather than crashing or producing garbage output.

#### Summary Table

| Value | Encoding |
|---|---|
| Rational 0 | `[1>@0` |
| Real 0.0 | `[-1>@inf` |
| Rational -n/m | `[1 <encoding of n/m>>@-1.<basis>` |
| Real -x | `[1 <cents>.>@-1.rc` |
| +∞ | `[1>@inf` |
| -∞ | `[1 1>@-1.inf` |
| -∞ Hz | `[1. 1 1>@Hz.-1.inf` |
| NaN | `[1 1>@0.inf` |

---

## Interval Entry Format

Each entry in the interval list represents one degree of the scale. The **canonical form** is:

```
<monzo-literal> <json-string> <color>
```

All three fields are **mandatory** in canonical output, separated by single spaces, on a single line. The label and color are always present — even for unlabeled, uncolored intervals, which use `""` and `niente` respectively.

```ocaml
[-4 4 -1> "81/80" niente
[1> "P8" white
[7/12> "12-TET fifth" niente
[-13 10 0 -1> "Harrison's comma.\nIt is tempered out in \"septimal meantone\"" niente
[> "" niente
```

> **Label escaping:** Because labels are JSON strings, any special characters must be escaped. The example above shows a multi-line label (`\n`) and embedded quotes (`\"`). Consumers must decode the JSON string before using the label value.

---

## Unison Frequency Declaration

The optional unison frequency declaration sets the reference frequency for the scale — the frequency that corresponds to the interval `1/1`:

```ocaml
1 = <absolute-monzo>
```

The right-hand side must be an absolute monzo — one whose basis includes `Hz`. In canonical output this is always expressed as a rational Hz monzo (no `rc` in the basis):

```ocaml
1 = [1 1 1 1>@Hz.2.3.37    (* 1 Hz * 2 * 3 * 37 = 222 Hz *)
1 = [1 8>@Hz.2              (* 1 Hz * 2^8 = 256 Hz *)
1 = [1 3 1 1>@Hz.2.5.11    (* 440 Hz *)
```

> **What this means semantically:** The unison frequency declaration tells the consumer: "The interval `[>` (unity, 1/1) sounds at this frequency." All relative intervals in the file are then understood as **multiples of the unison frequency**. For example, an interval of `[-1 1> "3/2" niente` (the perfect fifth, ratio 3/2) sounds at `unison_frequency × 3/2`.

**Default when absent:** If the unison frequency declaration is missing, the runtime should supply a default. The standard default is **261.63 Hz** — middle C (MIDI note 60) in 12-tone equal temperament, derived from the convention that MIDI note 69 (A4) = 440 Hz. Expressed as a monzo:

```ocaml
1 = [1 -2 4 -2 0 0 0 1 1>@Hz.2.3.5.7.11.13.17.19.23
```

This evaluates to $\text{Hz} \cdot 2^{-2} \cdot 3^4 \cdot 5^{-2} \cdot 19 \cdot 23 = 261.625\ldots$ Hz. Runtimes may choose any musically reasonable default, but should document their choice.

The `1 =` form specifically assigns a frequency to the abstract unison. It is distinct from the more general pitch declaration syntax (`C4 = 440 Hz`) available in `.sw` — only `1 =` is part of the `.swi` subset.

---

## Equave and Scale Repetition

Microtonal scales are **periodic**: the pattern of intervals repeats at some fixed interval called the **equave** (also called the period or formal octave). In standard Western tuning the equave is 2/1 (the octave), but `.swi` supports any equave.

### The Last Entry Is the Equave

The **last interval entry** in the file defines the equave — the interval at which the scale repeats. Every subsequent repetition is obtained by multiplying (in the linear domain) or adding (in the logarithmic/cents domain) the equave:

```ocaml
"Tritave scale"

[0 1> "3/2" niente    (* first degree *)
[0 1> "the tritave 3/1" niente   (* equave — this is the last entry *)
```

In this example the equave is `[0 1>` = $3^1 = 3/1$ (the tritave). Given a unison frequency of 100 Hz, the scale repeats at 300 Hz, then 900 Hz, then 2700 Hz, and downward at 33.33… Hz, 11.11… Hz, and so on.

> The equave is not a special syntactic construct — it is simply the final entry in the interval list, interpreted by the consumer as the period of repetition. The convention is the same as in the Scala `.scl` format.

### Multiplicative (Linear) Repetition

In the frequency domain the scale repeats **multiplicatively**. If the unison frequency is $f_0$ and the equave ratio is $r$, then the pitch at scale degree $d$ in octave $n$ is:

$$f_{d,n} = f_0 \cdot r^n \cdot \text{interval}_d$$

where $\text{interval}_d$ is the linear value of the $d$-th interval entry.

### Additive (Logarithmic) Repetition

In the cents domain the scale repeats **additively**. If the equave is $C_\text{eq}$ cents, then the pitch at degree $d$ in octave $n$ is:

$$\text{cents}_{d,n} = n \cdot C_\text{eq} + \text{cents}_d$$

This is the more common representation in pitch-processing software.

### Absolute Equave Entries

If the last entry is an absolute pitch (its basis contains `Hz`) rather than a relative ratio, it must be **normalized and divided by the unison frequency** before being used as the repetition ratio:

$$r = \frac{f_\text{equave}}{f_0}$$

where $f_\text{equave}$ is obtained by applying the Hz normalization formula $x^{1/e_\text{Hz}}$ to the raw monzo value. This converts the absolute equave back into a dimensionless ratio suitable for multiplicative repetition.

---

## Canonical Form and Accepted Variants

**Canonical form** refers to the output produced by the SonicWeave runtime when converting a program to `.swi`. Conforming consumers must accept both canonical and variant forms.

### Canonical Output Always Uses

- `Hz` (uppercase) for frequency basis elements
- `rc` (not `r¢`) for real-cents basis elements
- `1°` (degree symbol) for step offset basis elements
- Double-quoted JSON strings for labels
- Ups and lifts are always `0` — the `^` and `v` prefix notation is never emitted

### Accepted Variants (for Consumers)

| Canonical | Accepted alias |
|---|---|
| `Hz` | `hz` (lowercase) |
| `rc` | `r¢` |
| `1°` | `deg` |

> **Ups and lifts:** The monzo literal grammar technically permits `^[...>` and `v[...>` prefix notation (ups and downs). In the context of `.swi`, these are always zero and are never emitted by a canonical producer. Consumers encountering non-zero ups/lifts in a `.swi` file may either reject them or interpret them according to the SonicWeave semantics (which requires a declared `ups` step size).

### Producer Obligations

A conforming `.swi` producer:

1. Emits a title string (even if `""`) before any other data.
2. Uses monzo literals (not fractions, cents, or FJS notation) for all intervals.
3. Always emits both label and color fields per interval entry.
4. Uses the canonical basis element tokens.
5. Does not emit computed expressions, variables, or function calls.
6. Emits a comment header such as `(* Created using ToolName version *)` (strongly recommended, not required).

### Consumer Obligations

A conforming `.swi` consumer:

1. Ignores comments and blank lines.
2. Reads the first string as the title, then optionally a `1 = ...` declaration, then interval entries.
3. Accepts both `""` and missing labels (where "missing" means only the monzo is present with no label/color — this is not canonical but may appear in hand-written files).
4. Accepts all color forms listed in the [Colors](#colors-and-niente) section.

---

## Annotated Example

The following is the canonical `.swi` output for a scale exercising the full range of representable values. Each entry is annotated with what value it represents.

```ocaml
(* Created using SonicWeave 0.4.0 *)

"Various values to test the .swi interchange format"

(* Reference: 1/1 = 1 Hz * 2 * 3 * 37 = 222 Hz *)
1 = [1 1 1 1>@Hz.2.3.37

[1>@0 "rational zero" black
(* The rational number 0. Basis element 0 with component 1. *)

[-1>@inf "real zero" rgb(1 1 1)
(* The real number 0.0, encoded as "1 / inf". *)

[> "rational unity" hsl(0deg 0% 100%)
(* 1/1 — the empty monzo, no prime factors. *)

[0.>@rc "real unity" #aaa
(* The real number 1.0. Zero real cents = 10^(0/1200) = 1. Note the float component 0. *)

[1>@-1 "negative rational unity" niente
(* The rational number -1. *)

[1 0.>@-1.rc "negative real unity" niente
(* The real number -1.0. The -1 prefix, then 0 real cents for the magnitude. *)

[-1 -1 -1 -1 -1 1>@2.3.5.53.5664905191661.9007199254740991 "" niente
(* A large rational close to 1, expressed using an explicit subgroup basis
   for the enormous prime factors. All components are exact integers. *)

[-13 10 0 -1> "Harrison's comma.\nIt is tempered out in \"septimal meantone\"" niente
(* A 7-limit comma: 2^-13 * 3^10 * 7^-1 = 59049/57344.
   Note the escaped newline and quotes in the JSON label. *)

[0 0 0 1/9007199254740991> "" niente
(* 7^(1/n) for an astronomically small exponent. Exact rational component. *)

[0 0 0 0 9007199254740991> "" niente
(* 11^n for an astronomically large exponent. Still exact. *)

[246.80000000000007>@rc "" niente
(* A floating-point value in real cents — not exactly representable as a JI ratio. *)

[7/12> "12-TET \"fifth\"" niente
(* 2^(7/12) — the 12-EDO fifth. Rational exponent, standard basis. *)

[0 10/13> "" niente
(* 3^(10/13) — 10 steps of 13-ED3. *)

[-4 0 0 0 0 0 0 0 1> "" niente
(* 23/16 — the ninth prime (23) needs all 9 standard components. *)

[-2 0 0 0 0 0 0 0 1/2> "" niente
(* sqrt(23/16) = (23/16)^(1/2). Rational exponent 1/2 for the 23-slot. *)

[-4 1>@2.29 "" niente
(* 29/16 — prime 29 exceeds the 23-limit, so explicit subgroup basis. *)

[-2 1/2>@2.29 "" niente
(* sqrt(29/16). Rational exponent in a subgroup monzo. *)

[1> "rational octave" red
(* 2^1 = 2/1. The plain integer component means this is the exact rational 2. *)

[1200.>@rc "real octave" #ff0000
(* The real number 2.0r. 1200 real cents = 2^(1200/1200) = 2.0 as a float. *)

[1981.7953553667824>@rc "pi" niente
(* π as a real-cents value. Not a rational number — float component. *)

[1. 1981.7953553667824>@Hz.rc "pi Hz" niente
(* π Hz. The Hz component is float 1. to signal a real-valued absolute pitch. *)

[-1 -2 -2>@Hz.2.5 "" niente
(* A duration: Hz^(-1) * 2^(-2) * 5^(-2) = (1/100) seconds = 10 ms. *)

[1 3 1 1>@Hz.2.5.11 "" niente
(* 440 Hz: Hz^1 * 2^3 * 5^1 * 11^1. *)

[1 1 2 1>@1°.Hz.3.37 "" niente
(* 1 step offset + absolute pitch. The 1° element always comes first. *)

[-5 1 5/2 1 1>@1°.Hz.2.3.37 "" niente
(* -5 steps + absolute pitch with fractional exponent components. *)

[1>@inf "infinity" niente
(* Positive infinity. *)

[1 1>@-1.inf "negative infinity" niente
(* Negative infinity: (-1)^1 * inf^1. *)

[1 1>@0.inf "not-a-number" niente
(* NaN: the unique combination of zero and infinity. *)
```

---

## Formal Grammar Summary

The following grammar uses a PEG-like notation. Terminals are in single quotes or regex character classes.

```
file            ::= title WS* (unison WS*)? (interval WS*)*

title           ::= json-string

unison          ::= '1' WS* '=' WS* monzo-literal EOS

interval        ::= monzo-literal WS+ json-string WS+ color EOS

monzo-literal   ::= '[' WS* components WS* ('>' | '⟩') ('@' subgroup-basis)?

components      ::= (vector-component (WS* ','? WS* vector-component)*)?

vector-component ::= sign? integer ('/' integer)?   (* integer or rational *)
                  |  sign? integer '.' [0-9]*       (* float with decimal point *)
                  |  sign? '.' [0-9]+               (* float starting with point *)

sign            ::= '+' | '-'

integer         ::= '0' | [1-9][0-9]*

subgroup-basis  ::= basis-element ('.' basis-element)*

basis-element   ::= 'Hz' | 'hz'                    (* frequency *)
                  | 'rc' | 'r¢'                    (* real cents *)
                  | 'inf'                           (* IEEE infinity *)
                  | '1°' | 'deg'                   (* EDO step offset *)
                  | 's'                             (* seconds (duration) *)
                  | sign? integer ('/' integer)?    (* prime or factor *)
                  | ''                              (* empty padding slot *)

json-string     ::= '"' json-char* '"'
json-char       ::= [^"\\\n] | '\\' escape-seq
escape-seq      ::= '"' | '\\' | '/' | 'b' | 'f' | 'n' | 'r' | 't' | 'u' hex{4}

color           ::= 'niente'
                  | '#' hex{3}                     (* 3-digit hex *)
                  | '#' hex{6}                     (* 6-digit hex *)
                  | named-color                    (* any CSS named color keyword *)
                  | 'rgb' 'a'? '(' css-channels ')'
                  | 'hsl' 'a'? '(' css-channels ')'

css-channels    ::= css-num '%'? WS+ css-num '%'? WS+ css-num '%'?
                    ('/' WS* css-num '%'?)?
css-num         ::= [+-]? [0-9]* '.'? [0-9]+

named-color     ::= (* any of the 148 CSS named colors, e.g. red, white, black *)

comment         ::= '(*' (comment | [^*] | '*' !')')* '*)'

WS              ::= [ \t\r\n] | comment
EOS             ::= ';'? (WS* '\n' | WS* EOF)
```

> **Note on `WS`:** Comments are treated as whitespace in the grammar — they may appear anywhere whitespace is allowed. The `EOS` (end-of-statement) rule allows an optional semicolon and handles both Unix and Windows line endings.
