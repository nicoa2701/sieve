<div align="center">

# roue12

**A segmented prime sieve — mod-30 wheel, five sweep stages, OpenMP**

[![CI](https://github.com/nicoa2701/sieve/actions/workflows/ci.yml/badge.svg)](https://github.com/nicoa2701/sieve/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/license-BSD--2--Clause-blue.svg)](LICENSE)
[![Language](https://img.shields.io/badge/language-C11-00599C.svg)](main12.c)
[![Parallel](https://img.shields.io/badge/parallel-OpenMP-orange.svg)](#parallelism)
[![Dependencies](https://img.shields.io/badge/dependencies-none-success.svg)](#quick-start)

*Counts the primes below a bound, or inside an arbitrary interval, up to 2⁶⁴ − 1.*

**English** · [Français](LISEZMOI.md)

</div>

---

```console
$ ./roue12 1e12
Found 37607912018 primes up to 1000000000000 using 16 threads, segment 2048 KiB in 8.961s
```

> **π(10¹⁵) = 29,844,570,422,669** — counted in 5 h 12 min on a Ryzen 7 9700X.

---

## Quick start

```bash
make            # -O3 -march=native -fopenmp
./roue12 1e12   # count primes up to 10¹²
```

No dependency beyond libc and OpenMP. `make` reports the compiler and the SIMD
tier picked for the pre-sieve; `make simd` shows the detection in detail.

The compiler is the first of `gcc-16`, `gcc-15`, `gcc-13` that is installed,
falling back to the system `cc`. An explicit `CC` always wins — `make CC=clang` — and the
search list is itself overridable: `make CC_PREFERRED="gcc-14 gcc-13"`.

```bash
./roue12 1e13 -d 1e11   # count inside [10¹³, 10¹³ + 10¹¹]
./roue12 1e12 -v        # show the sizing actually chosen
./roue12 1e12 -e        # start at once, without waiting for a quiet machine
make check              # 130 validation checks
make sanitize           # ASan + UBSan, both SINK_TAIL variants
```

---

## Benchmark results

### Provenance

| | |
|:--|:--|
| **Commit** | [`6818449`](../../commit/6818449) |
| **Date** | 2026-09-14, 18:36 → 18:41 (UTC) — 10¹⁴: 16:12 → 16:37 — 10¹⁵: 10:50 → 16:02 |
| **CPU** | AMD Ryzen 7 9700X — 8 cores / 16 threads |
| **Threads used** | 16 |


| Limit | π(N) | Time | Growth / decade |
|:--|--:|--:|--:|
| 10¹¹ | 4,118,054,813 | 0.698 s | — |
| 10¹² | 37,607,912,018 | 8.794 s | ×12.60 |
| 10¹³ | 346,065,536,839 | 113.0 s | ×12.85 |
| 10¹⁴ | 3,204,941,750,802 | 1,507.7 s | ×13.35 |
| 10¹⁵ | 29,844,570,422,669 | 18,709.5 s | ×12.41 |

The five limits come from the same binary, which carries the code of
[`6818449`](../../commit/6818449) — the later commits only touch the
documentation: 10¹⁵ from 10:50 to 16:02, 10¹⁴ from 16:12 to 16:37, then 10¹³
to 10¹¹ back to back from 18:36 to 18:41.

The growth factor stays between **×12.4 and ×13.4 per decade** across the five
limits: a stable overhead above the ×10 of the range itself, with
no cliff as the working set outgrows each successive cache level.

The five limits land at **+0.1%, +0.0%, −0.5%, −0.9% and −1.3%** of the
[`e49cff4`](../../commit/e49cff4) figures measured on 2026-09-07. One change
separates the two: [`6818449`](../../commit/6818449) makes a bucket entry test
once instead of looping when its wheel step covers the window, since it can
then mark at most once — −1.3% on the interleaved [10¹⁵, +10¹²] window.

It only acts on primes routed to the buckets, above 5,242,880 with a 2048 KiB
segment, so from about 2.75·10¹³ on. 10¹¹ and 10¹² land on their previous
figures; at 10¹³, where the change does not run, −0.5% is the band of a single
pass. Beyond, the gain follows the share of the interval sieved in the bucket
regime: 72% at 10¹⁴, 97% at 10¹⁵. Three passes of the same code at 10¹⁵
average 18,781.4 s, −0.95% of `e49cff4`, spread over 0.94% — one pass of
either commit does not settle the amplitude.

Against the [`5dbf4d5`](../../commit/5dbf4d5) figures of 2026-09-03, before the
three sieving fixes of 2026-09-07 ([`aa56b2c`](../../commit/aa56b2c),
[`7c3ddfc`](../../commit/7c3ddfc), [`f6435c1`](../../commit/f6435c1)), the
five limits stand at −2.4%, −3.6%, −2.7%, −1.2% and −2.9%.

All five counts reproduce the known values of the prime-counting function π(N).

<details>
<summary><b>Benchmark methodology</b></summary>

<br>

For the numbers above to mean anything, and for anyone reproducing them:

- run on an otherwise idle system;
- keep the same thread count and segment configuration between runs;
- let the CPU cool between long measurements;
- avoid background workloads;
- record CPU frequency and thermal throttling when testing very large limits.

Long runs such as 10¹⁴ and 10¹⁵ are especially sensitive to sustained CPU
frequency and cooling. The full protocol, and the current campaign with its
ablation of every stage at three limits, are in [`MESURES.md`](MESURES.md).

The table above is a single pass per limit, with no systematic cooldown —
which a 113 s or 1,508 s measurement tolerates far better than a few-hundred-
millisecond one, where the campaign records up to 10% spread between
independent series.

</details>

---

## How it works

### A mod-30 wheel — one byte per 30 integers

Multiples of 2, 3 and 5 are never represented at all. Only the eight residues
coprime to 30 can be prime, so a single byte carries a whole span of 30
integers, one bit per residue:

| bit | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|:--|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| **residue mod 30** | 1 | 7 | 11 | 13 | 17 | 19 | 23 | 29 |

That is 73 % of the integers eliminated before the sieve even starts — one byte
per 30 integers, against one byte per 16 for an odd-only sieve.

For a prime `p`, one **turn** of the wheel spans 30p integers, exactly `p`
bytes, and crosses off exactly 8 multiples — one per residue class. The byte
offsets of those 8 multiples inside a turn are identical from turn to turn, so
a turn compiles to a fixed unrolled sequence of 8 masked writes and a `+p`
step. The mask depends only on the residue class of `p` and that of the
multiple, which is a precomputed 8×8 table.

### Segmented sieving

The range is never materialised. It is walked in segments sized at run time
from the caches actually detected on the machine, and each thread owns its own
segment bitset. Only the base primes up to √N are shared.

### Pre-sieve

The primes up to 113 are never sieved. Their combined pattern is periodic, so
it is precomputed once: the primes are split into groups whose period — the
product of the group's primes — fits in cache, and each segment is *initialised*
by `AND`-ing those tables together, four per pass, rather than filled with ones
and then swept. AVX-512 intrinsics when the target has them, vectorisable
portable C otherwise.

### Five sweep stages

Crossing off the multiples of `p` is dominated by cache behaviour, and that
depends on the size of its turn (`p` bytes) relative to the working set. Each
prime is therefore routed to the stage matching its stride:

```mermaid
flowchart LR
    P["prime p<br/><i>turn = p bytes</i>"] --> D{turn size}
    D -->|≤ L1 block| A["<b>L1 block</b><br/><code>-b</code>"]
    D -->|≤ L2 chunk| B["<b>L2 chunk</b><br/><code>-B</code>"]
    D -->|≤ L2 slab| C["<b>L2 slab</b><br/><code>-S</code>"]
    D -->|≤ segment| E["<b>Direct band</b><br/><code>-J</code>"]
    D -->|> segment| F["<b>Buckets</b><br/><code>-K</code>"]
```

| Stage | Flag | Applies to |
|:--|:-:|:--|
| **L1 block** | `-b` | small primes; the segment is swept block by block so the working set stays in L1 |
| **L2 chunk** | `-B` | turn larger than a block, still fitting an L2-sized chunk |
| **L2 slab** | `-S` | a fourth stage, between the chunk and the full segment |
| **Direct band** | `-J` | one straight pass over the whole segment |
| **Buckets** | `-K` | large primes, which touch any given window at most once |

Every stage switches off with `0` — which is how each one's individual
contribution gets measured. `-v` reports the sizes chosen and how many primes
landed in each stage:

```console
$ ./roue12 1e12 -d 1e8 -v
Found 3618282 primes between 1000000000000 and 1000100000000
Wheel: 30
Threads: 8
Segment: 1024 KiB bitset (par thread, plafond L3 par thread (plaque))
Candidates/segment: 8388608
L1 block: 16 KiB, 1870 prime(s) blocked, p <= 16381
L2 chunk: 32 KiB, 1612 prime(s), p <= 32749
L2 slab: 128 KiB, 8739 prime(s), p <= 131071
Seaux: fenetre 32 KiB, 64 anneau(x), p > 2621440, marche roue 210
Presieve: primes <= 113 (27), 12 tables fused, 3 passe(s), 67 KiB
Chunks: 4 of 1 segment(s)
Time: 0.019025 s
```

<sub>Sizing shown for a 4-core i5-9300HF, not the benchmark machine. Verbose
output is in French.</sub>

### Buckets, for the large primes

Past a certain size, a prime marks so rarely that walking the whole segment for
it is pure cache miss. Such a prime is filed instead into the bucket of the
**window** where it will next mark. Emptying a window then walks only the primes
that actually have work there: each resumes where it left off, marks while it
stays inside the window, and is refiled into the window it lands in.

Buckets are fixed-size blocks recycled through a ring, so the steady state
allocates nothing, and the walk uses a mod-210 wheel — consecutive marks are
reached without recomputing a division.

### Parallelism

OpenMP over chunks of segments, which threads steal from one another — eight
chunks per thread by default, so one slow chunk cannot strand a core. Each
thread carries its own segment, its own cursors and its own bucket ring;
nothing is shared on the write path. The final count is a popcount over the
bitset.

**The thread count follows the work.** Every thread pays a setup — its
creation, its segment bitset, its cursors, its bucket ring — so one is spawned
per 10⁷ integers to sieve and no more. An interval narrower than 2·10⁷ integers
runs on a single thread, which is 40 % faster than spawning sixteen for one
chunk; from
1.6·10⁸ every logical CPU is used. `-v` reports the count and says when it was
reduced.

---

## Usage

```
roue12 [LOW] HIGH [-d DIST] [-s KiB] [-b KiB] [-m N] [-B KiB]
       [-S KiB] [-L N] [-K KiB] [-J N] [-t THREADS] [-c SEGMENTS]
       [-p PMAX] [-Q N] [-e] [-v] [-h]
```

One number counts the primes up to `HIGH`. Two numbers count the interval
`[LOW, HIGH]`, both bounds included. `-d DIST` follows the primesieve
convention — `roue12 1e13 -d 1e11`. **Cost follows the width of the interval**,
plus the pre-sieve of the primes up to √HIGH.

The bound is 2⁶⁴ − 1. roue12 is not tuned for the top of the range: every
chunk reactivates all the base primes there, 203 million below 2³². And past
4.6·10¹⁸ the buckets are required — `-K 0`, `-p` below 7 or an oversized `-J`
are refused, since a prime above 2³¹ would overflow its cursor.

**Past 10¹⁰ numbers, roue12 waits for a quiet machine before starting**:
temperature low or steady, fans no longer slowing down, turbo actually
available — 120 s at most, then it starts anyway. Some laptops stop their fans
when cold and hold turbo off until they spin again: a warmup of 20 s at most
gets them going. If turbo is locked
(`intel_pstate/no_turbo`), it turns it back on through `sudo`, which may ask for
the password; a refusal by the BIOS, common right after power-on, is retried for
about 4 minutes. Frequency, temperature and fans are reported before and after
the run, on standard error. The wait is not part of the time shown. Fan speed
comes from the `hyper-ventilateurs` command; without it, fans are reported as
unreadable and the wait does without them. `-e` skips all of this and starts immediately.

<details>
<summary><b>All options</b></summary>

<br>

| Flag | Meaning |
|:-:|:--|
| `-d DIST` | interval given as a width: `[START, START + DIST]` |
| `-s KiB` | bitset size per thread — default amortised over the primes of the middle band, capped at L3-per-thread |
| `-b KiB` | L1 blocking; default two thirds of the L1 data cache, split across the threads sharing it |
| `-m N` | number of primes taking the blocked path (0 = automatic) |
| `-B KiB` | L2 chunk; default a quarter of the L2 per thread |
| `-S KiB` | slab, the fourth stage; default the L2 per thread. Switches itself off when it would empty the middle band |
| `-L N` | slab band, in slabs (default 1; widening it measured as a loss) |
| `-K KiB` | bucket window; default the L2 chunk, rounded to the power of two paving the segment |
| `-J N` | bucket boundary, in windows (0 = automatic: 2.5 segments) |
| `-t N` | thread count. Default: the work available divided by a thread's minimum share (10⁷ integers, or √HIGH/5 past 2.5·10¹⁵), capped at every logical CPU — an interval narrower than 2·10⁷ integers runs on a single thread. An explicit value is honoured as given |
| `-c SEG` | segments per chunk, the unit threads steal (default: 8 chunks per thread) |
| `-p PMAX` | pre-sieve bound (default 113, 0 to disable) |
| `-Q N` | prefetch distance when draining buckets, in entries (default 32) |
| `-e` | immediate start: no wait, no turbo unlock, no machine state. No effect up to 10¹⁰ numbers, where the start is always immediate |
| `-v` | detailed summary instead of the single line |
| `-h` | help |

Each of the five stages switches off with `0`.

</details>

---

## Library

The same file also builds as a library. Along with the program, `make`
produces `libroue12.a` — `main12.c` compiled without its command line — and [`roue12.h`](roue12.h)
declares five functions under the names and signatures of the `crible`
library: a program written against `crible.h` links to roue12 without
changing a line of source.

| Function | Purpose |
|:--|:--|
| `crible_count_primes` | number of primes in `[start, stop]`, in parallel |
| `crible_count_points` | counts at several increasing points in a single sieve, on the calling thread |
| `crible_foreach_seg` | walks the primes in order, in batches, on the calling thread |
| `crible_set_threads`, `crible_get_threads` | thread cap for `crible_count_primes` |

```bash
make lib                              # libroue12.a alone
cc prog.c libroue12.a -fopenmp -lm    # linking
```

What differs from `crible`:

- the upper bound is the same, 2⁶⁴ − 1, but it weighs: at the top of the
  range the 203 million primes below 2³² are needed, 813 MB kept;
- `crible_foreach_seg` walks primes only, not k-tuplets, and treats
  `segment_bytes` as a floor: roue12 picks its own segment;
- the two calling-thread functions never spawn a thread, whatever segment is
  requested.

The base primes are kept from one call to the next and shared between
threads — a single table, 23 MB to sieve up to 10¹⁶, 813 MB up to 2⁶⁴ − 1.
Every function is thread-safe except `crible_set_threads`.

---

## Validation

```bash
make check         # 130 checks, 0 failures
make check-api     # the library: 17,150 checks, 0 failures
make check-crible  # the same calls linked to crible, identical results
make check-arith   # the arithmetic of the top of the range, on 128 bits
make check-haut    # 10¹⁹ and the neighbourhood of 2⁶⁴: 1.6 GB, several seconds
make sanitize      # ASan + UBSan, both SINK_TAIL variants
```

`make check` replays π(10ⁿ) against the known values, edge cases, high
intervals, 60 random intervals against an independent reference, consistency
across fourteen stage configurations, and one regression test per fixed defect.
The protocol is frozen in [`check.sh`](check.sh) and is rerunnable.

`make check-api` checks the five library functions against a naive sieve, the
known values of π, and Miller-Rabin at high bounds, including simultaneous
calls from several threads; the program is [`test_api.c`](test_api.c).
`make check-crible` links that same program to a `libcrible.a` —
`CRIBLE_LIB=path`, which this repository does not build — and requires
identical results from both libraries.

The top of the range has two checks of its own. `make check-arith` compares
against a 128-bit reference the two activation computations that brush 2⁶⁴ —
the ceiling of `low / p` and the byte of the first multiple — without sieving,
so in a second on any machine. `make check-haut` sieves for real: the known
values at 10¹⁸, 10¹⁹ and below 2⁶⁴, windows against Miller-Rabin up to the last
integer, and the refusal of bucket-less settings. It needs every prime below
2³², 813 MB kept and about 1.6 GB while they are built: `make check` and
`make check-api` stop at 10¹⁸ to stay light.

The build is warning-free under `-Wall -Wextra`, including without `-fopenmp`,
with `-DRECOMPUTE_TURN=1`, and as a library (`-DROUE12_LIB`).

---

## Documentation

| File | Contents |
|:--|:--|
| [`MESURES.md`](MESURES.md) | the current measurement campaign, rewritten with each new one |
| [`BUG.md`](BUG.md) | every defect found, with its diagnosis and fix |
| [`HISTORIQUE.md`](HISTORIQUE.md) | chronological account of the work |

> These three files are written in French.

---

## License

BSD 2-Clause — see [`LICENSE`](LICENSE).
