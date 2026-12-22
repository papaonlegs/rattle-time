# rattle-time

Civil dates and times for [Rattle](https://github.com/anthropics/rattle), with
no dependencies beyond `std`. It converts epoch seconds to and from a proleptic
Gregorian date and time in UTC, formats and strictly parses RFC 3339 timestamps
(`2026-12-21T19:41:13Z`), and gives the day of the week, leap years and month
lengths.

Rattle's standard library has no civil-date handling, so any Rattle program
that writes a log timestamp, checks a token's expiry or reads a date from a
file has to write this itself.

Written in **plain Rattle**, not the Rust dialect, and marked `#![total]` and
`#![never_panics]`. The compiler proves that every function terminates and that
none of them can panic: no overflow, no index out of range, no checked cast
that doesn't fit. What the functions compute is checked by differential tests
against CPython's `datetime`. See
[what is proven](#what-is-proven-and-what-is-only-tested) for exactly what each
covers.

## Scope: UTC only

- **UTC only. There is no timezone database.** This crate doesn't know about
  time zones, daylight saving or the IANA tz data, and it never will. To show a
  local time at a fixed offset, add the offset in seconds to the epoch yourself
  (for example `secs.checked_add(offset)`) and format the result. The output
  still ends in `Z`, so label it yourself if it isn't UTC.
- **No leap seconds.** Every day has exactly 86 400 seconds, as in POSIX time.
  `23:59:60` is refused by the parser, and `is_valid` rejects a `second` of 60.
- **Seconds only.** There are no fractional seconds.

## Supported range

| | Epoch seconds | RFC 3339 |
|---|---|---|
| First (`MIN_EPOCH`) | `-62167219200` | `0000-01-01T00:00:00Z` |
| Last (`MAX_EPOCH`) | `253402300799` | `9999-12-31T23:59:59Z` |

Both ends are inclusive. These are exactly the years that RFC 3339's four-digit
year can write. Every function returns `None` outside this range. It never wraps,
clamps or saturates.

- **Negative epochs** (before 1970) are handled exactly, all the way to year 0.
  Seconds are floored, not truncated toward zero, so `-1` is
  `1969-12-31T23:59:59Z`.
- **Year 0** is the proleptic Gregorian year before year 1 (1 BC), and it is a
  leap year. Python's `datetime` stops at year 1, so the tests check year 0 by
  hand.
- `is_leap_year` and `days_in_month` accept any `u32` year, because the rule
  doesn't depend on the range.

## Install

Rattle has no package registry yet, so depend on this crate the way Bazel modules do.
In your `MODULE.bazel`:

```starlark
bazel_dep(name = "rattle_time", version = "0.1.1")
git_override(
    module_name = "rattle_time",
    remote = "https://github.com/papaonlegs/rattle-time.git",
    commit = "<pin a commit>",
)
```

Then in the `BUILD.bazel` of the crate that uses it:

```starlark
load("@rattle//bazel:rules.bzl", "rattle_library")

rattle_library(
    name = "my_crate",
    deps = [
        "@rattle//library/std",
        "@rattle_time//:rattle_time",
    ],
)
```

Vendoring `src/lib.rt` into your own crate works just as well.

## Use

```rattle
use rattle_time::{format_rfc3339, from_epoch, parse_rfc3339, weekday, Weekday};

let stamp = format_rfc3339(1797882073);              // Some([u8; 20]): "2026-12-21T19:41:13Z"
let secs = parse_rfc3339("2026-12-21T19:41:13Z".as_bytes());   // Some(1797882073)
let dt = from_epoch(-1);                             // Some(DateTime { year: 1969, month: 12, day: 31,
                                                     //     hour: 23, minute: 59, second: 59 })
let day = weekday(0);                                // Some(Weekday::Thursday)
let bad = parse_rfc3339("2023-02-29T00:00:00Z".as_bytes());    // None: 2023 is not a leap year
```

### API

```rattle
pub const MIN_EPOCH: i64 = -62_167_219_200;   // 0000-01-01T00:00:00Z
pub const MAX_EPOCH: i64 = 253_402_300_799;   // 9999-12-31T23:59:59Z
pub const MAX_YEAR: u32 = 9999;
pub const RFC3339_LEN: usize = 20;

#[derive(Drop, Debug, PartialEq, Eq)]
pub struct DateTime { pub year: u32, pub month: u32, pub day: u32,
                      pub hour: u32, pub minute: u32, pub second: u32 }
#[derive(Drop, Debug, PartialEq, Eq)]
pub enum Weekday { Monday, Tuesday, Wednesday, Thursday, Friday, Saturday, Sunday }

// Epoch seconds <-> civil date and time
pub fn from_epoch(secs: i64) -> Option<DateTime>
pub fn to_epoch(dt: &DateTime) -> Option<i64>
pub fn days_from_civil(year: u32, month: u32, day: u32) -> Option<i64>   // days since 1970-01-01

// RFC 3339 / ISO 8601, the form YYYY-MM-DDTHH:MM:SSZ only
pub fn format_rfc3339(secs: i64) -> Option<[u8; 20]>
pub fn format(dt: &DateTime) -> Option<[u8; 20]>
pub fn parse_rfc3339(s: &[u8]) -> Option<i64>
pub fn parse(s: &[u8]) -> Option<DateTime>

// Calendar facts
pub fn weekday(secs: i64) -> Option<Weekday>
pub fn weekday_of_date(year: u32, month: u32, day: u32) -> Option<Weekday>
pub fn iso_number(day: &Weekday) -> u32                    // Monday = 1 ... Sunday = 7
pub fn is_leap_year(year: u32) -> bool
pub fn days_in_month(year: u32, month: u32) -> Option<u32> // None unless 1 <= month <= 12
pub fn is_valid(dt: &DateTime) -> bool
```

The fields of `DateTime` are public, so a value can hold anything. Every function
that takes one validates it first, and returns `None` for a date that doesn't
exist (such as `2023-02-29` or `2024-04-31`) or that is out of range. It never
rolls the date forward.

### Strict parsing

`parse` and `parse_rfc3339` accept exactly one form, `YYYY-MM-DDTHH:MM:SSZ`,
which is 20 bytes. They refuse:

- any other length, including trailing garbage, whitespace or a newline;
- anything but an ASCII digit where a digit goes, so no signs and no five-digit
  years;
- any separator other than `-`, `T`, `:` and a final `Z`, all upper case (the
  lower-case `t` and `z` that RFC 3339 §5.6 permits are refused);
- numeric offsets, even `+00:00`, since this crate is UTC only;
- fractional seconds;
- month 0 or 13 and above, day 0 or past the month's end (with the leap rule
  applied, so `1900-02-29` and `2100-02-29` fail and `2000-02-29` passes), hour
  24, minute 60, and second 60.

Every string `format` writes, `parse` reads back to the same value.

## Correctness

The test binary checks itself. It prints a line per group and **exits non-zero**
on any mismatch:

```bash
bazel run //tests/cases:cases -- $PWD/tests/cases/vectors.txt
```

| Group | Cases | Oracle |
|---|---|---|
| Differential, epochs | 4 219 epochs, 1 593 of them negative. Each is checked through `from_epoch`, `to_epoch`, `format_rfc3339`, `parse_rfc3339`, `weekday` and `weekday_of_date`. | CPython `datetime` |
| Differential, years | 521 years. Each is checked through `is_leap_year` and `days_in_month` for all 12 months. | CPython `calendar` |
| Range ends and year 0 | `MIN_EPOCH`/`MAX_EPOCH` both ways, the first second past each end, `i64::MIN`/`MAX`, year 10000, year `u32::MAX`, 0000-02-29, 0000-12-31, weekday of 0000-01-01 | by hand |
| Strict-parse rejections | 28 malformed inputs. Each sits next to a positive control that differs only in the rejected detail and must parse to a known epoch. | by hand, epochs from CPython |

The vectors in `tests/cases/vectors.txt` come from
`tests/cases/gen_vectors.py`, with a fixed seed so the file can be regenerated.
They cover the whole range that Python can represent (years 1 to 9999) and
weight it toward the places where calendar code usually breaks:

- negative epochs, both near 1970 and centuries before it;
- Feb 28, Feb 29 and Mar 1 for about 180 years, including 1600, 1700, 1800,
  1900, 2000, 2100 and 2400, so the 100-year and 400-year rules are both tested
  in each direction;
- Dec 31 23:59:59 and Jan 1 00:00:00 for about 280 years;
- the first and last second of every month in about 30 chosen years;
- the 32-bit boundaries `±2^31` and `2^32`.

The harness is plain Rattle too (since 0.1.1). Every check is a `#[total]`
function that writes into a report buffer, so the build proves the checks
can't panic or hang whatever `vectors.txt` holds; a malformed vector line is
reported as a failure rather than aborting. Only `main`, which reads the file
and prints, is `#[unconfined] #[partial]`. These planted bugs were each caught
(exit 1) and then reverted:

- dropping the 400-year exception from `is_leap_year`: thousands of
  differential failures;
- letting `parse` accept a lower-case `z`: `reject lower-case z` fails.

## What is proven, and what is only tested

The crate root carries:

```rattle
#![total]
#![never_panics]
#![targets("x86_64-linux")]
```

A Rattle build fails unless every proof obligation is discharged, so these marks
are checked, not just asserted.

> **On the two marks.** Rattle's reference defines `#[total]` as "it doesn't
> panic, and it ends", so `#![total]` already includes `#![never_panics]`.
> There is one guarantee here, not two. `#![never_panics]` is kept to state the
> intent, since it is the narrower claim and the one a reader most often looks for.

**Proven by the compiler:**

- **Every function terminates.** Each loop has a decreasing measure in
  `proofs/Invariants.antt`.
- **Nothing here can panic.** There is no integer overflow, no index out of range
  and no checked `as` cast that doesn't fit. Each of those was a goal that had
  to be discharged before the build would pass.
- **Memory safety**, as everywhere in Rattle.

Some of these goals took real work:

- `days * 86_400` in `to_epoch` can't overflow for *any* `DateTime`, not just
  valid ones. `days_from_year0` carries `ensures { result ≤ 366 * year + 372 + day }`,
  which its loop invariants establish.
- `from_epoch` passes `days ≤ 3652424` to `civil_from_days`, and the solver
  derives it from the range check. An earlier draft stated the bound as
  3 652 058, which is wrong because that counts 9 999 years, not 10 000. The
  prover refused it and gave the counterexample
  `secs = 253370678400` (`9999-01-01`).
- Both the build and the tests catch breakage. Deleting the
  `ensures { result ≤ 31 }` on `month_len` makes the build fail with an open
  `loop-m-preserved` goal. Dropping the 400-year leap exception makes the
  differential test fail and exit 1.

The arithmetic is unsigned and counts from 0000-01-01, so division floors for
negative epochs without any signed-division reasoning. Whole 400-year eras are
removed by subtraction in a loop, at most 24 passes for any valid date, rather
than by division. The years within an era and the months within a year are
also counted off in loops, at most 399 and 11 passes. So each bound the solver
needs is a linear sum.

**Not covered:**

- **Stack overflow**, which no Rattle contract rules out. Nothing here recurses,
  and nothing allocates: results are `Option`s of fixed-size values.

**Tested, not proven:**

- **That the calendar is right.** That `from_epoch` returns the correct date,
  and that `parse` and `format` are inverses, is shown by the tests above, not
  by a proof against a specification of the Gregorian calendar. Such a spec, and
  a proof that `to_epoch ∘ from_epoch` is the identity on the range, would be the
  natural next step.

### No preconditions on the public API

None of the public functions has a `requires`. Bad input, whether out of range,
not a real date or malformed text, returns `None`. A `requires` on a library's
entry point would push a proof obligation onto every caller. Three private
helpers have one, and no caller outside the crate ever sees them:

- `civil_from_days` has `requires { days ≤ 3652424 }`, which its only caller,
  `from_epoch`, proves from the range check.
- `digit_at` and `two_at` have index bounds, which `parse` proves after checking
  that the input is exactly 20 bytes long.

## Licence

MIT.
