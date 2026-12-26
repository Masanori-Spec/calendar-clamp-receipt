# CalendarClampReceipt

[配布ZIPをダウンロード](./CalendarClampReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


Offline review tool for Java LocalDate month-end date arithmetic changes. A month addition can move the day to the last valid day; repeating one-month moves can produce a different result from one combined move. A period with years and months combines the month component before adding days. Complete-month query results can differ from a date reached by a clamped month addition. Review the exact synthetic before/after date, month-part clamp evidence and minimum permitted edit correction.

**Synthetic date-only data.** No live calendar, real personal data, finance/legal decision, reminders, billing, time of day, time zone, remote, network, account, arbitrary Java code or production edits. Java probe is fixed source invoking the public APIs. Python uses standard library only.

## Quick start

Python 3 standard library and OpenJDK **21.0.13.1** source-file launcher/compiler (verified Python 3.12.16, Linux). Unsupported Java version, missing launcher/compiler, timeout or model/native discrepancy HOLD. Unzip; fresh paths only.

    python3 -B calendar_clamp.py plan examples/01-month-end-clamp.json --out receipt.json --export replay
    python3 -B calendar_clamp.py check examples/01-month-end-clamp.json receipt.json
    python3 -B replay/replay.py replay/recipe.json --out-dir rerun

Plan/replay exit 0 certified, 3 HOLD, 2 input/I/O error. Check recomputes full receipt including valid HOLD. No overwrite. Success output standalone replay.py and CalendarProbe.java, recipe, trace, observations, final Java ISO date ASCII bytes (.date, no extra newline) and .calendar.json. Dates are synthetic values, not booking/billing rules.

## Observed boundaries

- 2023-01-31 plus one month -> 2023-02-28. Another plus one month -> 2023-03-28, whereas plus two months from January -> 2023-03-31. Reversing a clamped month is also not necessarily inverse. Explicit last-day adjustment can restore month end if desired; the tool does not infer that policy.
- 2024-02-29 plus a year -> 2025-02-28, then one month -> 2025-03-28. Period.of(1,1,0) -> 2025-03-29 because years/months combined first. Period.of(1,-12,0) has zero total month shift. Day component applied after month shift.
- plusMonths/plusYears and valid withMonth/withYear clamp when necessary. withDayOfMonth is strict. firstDayOfMonth/lastDayOfMonth explicitly change day and are not categorized as clamping.
- A period can fail at month portion (a later day component cannot rescue invalid intermediate date) or after a valid month portion (day addition exceeds LocalDate range). The immutable prior date remains unchanged on failure. The separate attempted month portion is recorded even when final period fails.
- 2023-01-31 to 2023-02-28 is zero complete MONTHS and 28 DAYS, though plusMonths(1) yields the target. Complete months truncate toward zero at incomplete end units, including reversed direction. Results are not financial proration or schedule rules.
- Proleptic Gregorian dates include year 0 and negative years and Java's full supported years -999999999..999999999. Year 1900 non-leap, 2000 leap, -400 and 0 leap. Epoch day is relative to 1970-01-01 as a date, not time or instant. ISO output has Java extended-year signs. Dates outside supported range raise DateTimeException in tested amount bounds.
- Expected API exception observation does not itself HOLD; the next site starts from prior date. Certification means selected observations equal the requested references, not every operation succeeded.

## Contract v1

- 1..48 **sequential** sites, each old and 1..5 distinct allowed choices. Choice 0 initial candidate. Each fixture creates a new LocalDate, then sequential actions; stage 0 initial date/properties.
- 1..6 fixtures each date and target as [year,month,day] (valid Gregorian date in Java supported range). target only used by until queries. probes <=16 unique nonempty 1..8 byte lowercase hex, non-overlapping matches in ASCII ISO output.
- Policy exact keys: first_day/last_day/months_until/days_until use op only; plus_months/plus_years/plus_days use amount in [-2000000000,2000000000]; plus_period has signed years,months,days in same range (Java int-safe, month total long-safe); with_year value -1000000000..1000000000, with_month -1..13, with_day -1..32, deliberately allowing boundary-invalid values. No arbitrary date parser, locale, units or computation.
- Native public APIs: LocalDate.of, plusMonths/plusYears/plusDays, plus(Period.of(...)), withYear/withMonth/withDayOfMonth, TemporalAdjusters.firstDayOfMonth/lastDayOfMonth, until(target,ChronoUnit.MONTHS/DAYS). Native snapshots include year/month/day, toString, toEpochDay, day-of-year/day-of-week (Monday=1), month length, leap, delta in epoch days, query result, typed exception.
- For month/year shifts and withMonth/withYear, month_part is the direct month/date-changing API result (or null on prefix failure). For plus_period, separately call plusYears(years) when months=0, otherwise plusMonths(12*years+months), then independently execute the real period API. month_part_error is that prefix's exception; clamp_days old day minus prefix day if prefix succeeds, else null. This is a separate API observation, not tracing inside Period implementation. clamp_total accumulates successful operation clamp losses only; failed final period may have a valid month_part but no accumulation. Other operations have month_part/clamp_days null.
- Views 1..60: id, fixture, stage, metric, target (old/candidate hard exact equality, soft secondary objective). At least one hard. count additionally declares a fixture probe. Metrics: state/status/output_hex/size/counts/count/date/iso/epoch_day/day_of_year/day_of_week/month_length/leap/month_part/month_part_error/clamp_days/clamp_total/delta_days/result/exception/error_count/diagnostic/unsafe_hex. result integer means query's complete months or days; otherwise null. error_count cumulative expected API exceptions. diagnostic is model/native observation status, separate from API exception.
- Model uses Gregorian leap/ordinal arithmetic, month clamp and bounded ordinal inversion. Every actual Java trace compared including initial cursorless date and every step. On mismatch mark native_mismatch, remaining stages blocked; unsupported runtime or error holds. Objective fewest changed sites vs choice 0, then fewest changed views including soft, then lexicographic index vector. Evaluate entire first feasible depth; any mismatch in it or references HOLD. Cap 1..10,000; incomplete proof HOLD. JSON limit 6 MB. Fixed JVM process reused within one CLI invocation but new LocalDate per fixture profile. Exits and shuts down; standalone replay starts its own.
- Scope Gregorian date-only LocalDate with bounded operations; no ZonedDateTime/DST, week-year grouping, non-ISO calendars, chronology reform dates, schedules, inference from history, timestamp durations, arbitrary long arithmetic or other Java versions.

## Tests and primary sources

    python3 -B tests/oracle.py
    python3 -B tests/matrix.py
    python3 -B tests/release.py
    sha256sum -c SHA256SUMS

Official [Java SE21 LocalDate](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/time/LocalDate.html), [Period](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/time/Period.html), [ChronoUnit](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/time/temporal/ChronoUnit.html). Existing Java supplies date arithmetic; added value is explicit intermediate clamp witness, independent Gregorian-cycle oracle, complete-month query differences and minimum policy-edit proof. ZonedShiftReceipt targets timezone/DST, WeekBucketReceipt week grouping, MonthProof rule inference; this tool audits a declared Java API sequence only. See VALIDATION.md and verification JSON. MIT including inherited notices; Java external, not bundled.
