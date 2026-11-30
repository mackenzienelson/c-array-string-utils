# C Array & String Utilities

Array and C-string functions written from scratch in C, without `<string.h>`. Each one is a few lines, so most of the work is in the edge cases: empty and negative sizes, never reading past the end of a buffer, and avoiding integer overflow. Passes **20/20** of the course tests.

## Functions

| Function | Description |
|---|---|
| `find_all_matches(arr, n, target, results)` | Writes the index of every match into `results` and returns how many there were |
| `sum_positives(arr, n)` | Sum of the positive elements |
| `contains_prime(arr, n)` | True if any element is prime |
| `is_reverse_sorted(arr, n)` | True if the array never increases (empty counts as sorted) |
| `find_max(arr, n)` | Largest element, or 0 if the array is empty |
| `strlenm(s, max)` | Length of the string, or -1 if it's longer than `max` |
| `strcnt(s)` | Number of words (separated by space, tab, newline, or `-`) |
| `strfind(s, c)` | Index of the first `c`, or -1 (searching for `'\0'` returns the length) |

## Details Worth Noting

**Overflow-safe prime check.** Trial division usually stops when `d * d > n`, but for `unsigned int` values near the top of the range, `d * d` wraps around and the loop runs past where it should stop. This version uses `d <= n / d` instead, which can't overflow, and only checks odd divisors. It correctly identifies `4294967291`, the largest 32-bit prime.

**Bounded string length.** `strlenm` reads at most `max + 1` characters, which is exactly where the null terminator has to be for a valid string. If the string is too long, it stops and returns -1 instead of reading past the buffer, so a bad input can't cause an out-of-bounds read.

**Word counting.** `strcnt` counts words by noticing each time a word starts. Runs of separators, and separators at the start or end, are handled without special cases, so `"  a--b \t"` counts as 2.

## Testing

```bash
make check      # builds and runs the test driver
make valgrind   # the same tests under Valgrind
```

## Key Files

| File | Description |
|---|---|
| `arraylib.c` | Implementation (this project) |
| `arraylib.h` | API documentation and examples (provided by the course) |
| `driver.c` | Test driver (provided by the course) |

## Acknowledgments

Built for CMPSC 311 (Systems Programming) at Penn State. The header and test driver were provided by the course.
