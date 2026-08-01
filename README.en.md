# windows-test-gap

A written criterion for finding one specific class of defect: tests that fail
**only on Windows**, in the family of tools that read coding-agent transcripts.

It is not a tool, it is a criterion. The value is not in searching, it is in
knowing **where not to search**. Applied to four projects it produced two real
defects, one clean pass and one project already covered, and its last run
returned an empty list. That run is in here too.

The Italian version, which is the primary one, is [README.md](README.md).

## The defect it looks for

These tools read JSONL files under `~/.claude/projects` and similar paths, and
compute costs, tokens and sessions from them. Paths are the one thing that
changes shape between Linux and Windows, and almost none of these projects runs
its suite on Windows.

**The defect is almost always in the tests, not in the product.** That is the
most useful thing this criterion learned, and it holds for every case found so
far. A corollary that inverts the obvious reading:

> a production source containing `sys.platform` or a `try/except` around a POSIX
> API is code that is **aware** of the platform, so on average healthier. Finding
> it is not evidence against the product: it is a hint that the tests may not
> have been kept to the same standard.

## The criterion, which is joint

A candidate enters the list only if it satisfies **all** of these. The first two
are gates: fail one and you are out before reading a line of code.

1. **The project plausibly runs on Windows.** Decided by how it installs: a
   released binary, `pip`, `npm`, `cargo install`, a package. Not a shell plugin
   sourced from `.zshrc`, not something requiring `fzf` or `tmux`. A test failing
   on Windows in a project that does not run on Windows is not a defect, it is
   noise.
2. **The maintainer exists.** Last push, open pull requests, real activity. A
   perfect report on a repository nobody reads is not a contribution, it is a
   text file.
3. **No automation exercises the suite on Windows.** Distinguish carefully: a
   workflow that **builds** for Windows or publishes an `.exe` does not run the
   tests there. It has to run the suite.
4. **Its tests** do at least one of three things, with a citable line.

The three families behind the fourth condition:

- **A, paths treated as strings.** Path segments written with forward slashes
  inside a string literal, a single `join` carrying several components,
  comparisons between a path and a string literal, `str(path)` or
  `to_string_lossy` followed by a comparison.
- **B, APIs that do not exist on Windows.** `signal.pause`, `signal.SIGKILL`,
  `locale.nl_langinfo`, `os.fork`, `os.getuid`, and imports of `pwd`, `grp`,
  `fcntl`, `termios`, `resource`. **Worth double when the product wraps the same
  call** in a `try/except`: there the distance between what the program can do
  and what its tests assume is already measurable without running anything.
- **C, characters Windows forbids in filenames.** `: < > | ? * "` plus the
  reserved names (`CON`, `PRN`, `AUX`, `NUL`, `COM1`). The colon is the frequent
  one because it is convenient for timestamps, for example
  `2026-07-22T10:30:00.jsonl`. **Search for it inside the filename, not inside
  the path**, or you collect only noise: a colon in `C:\Users` is a drive letter
  and in `https://` is a scheme.

A project with **no test automation at all** passes the third condition
literally but is worth less: there is no matrix to extend, the automation would
have to be invented from scratch, which is a far larger ask. Flag it as such
instead of putting it on top.

## The signal that orders the list

The conditions say **who gets in**. This says **who goes first**, and it is the
most useful part:

> a documented history of Windows defects, **without** Windows automation.

Two calls and no judgement: the issues mentioning Windows, and the workflow that
runs the suite. If the Windows issues are **closed**, the maintainer repairs them
by hand; if on top of that no automation runs on Windows, those defects come back
because nothing intercepts them. And that is the argument to write in the report:
not "your test is broken", but "you have repaired N Windows defects after the
fact and there is nothing stopping the next one".

Strong bonus: a `windows-latest` line **commented out or removed** from a
workflow. Someone tried and gave up.

## Verifying a candidate

Without cloning and without running the suite. This is reading work.

1. **The automation.** Read **every** file in `.github/workflows/`, not the
   first, and establish which systems actually run the suite.
2. **The tests.** Find where they live, which is not always `tests/`. In Rust
   they live **inside `src/`**, in `#[cfg(test)]` modules: looking only in
   `tests/` misses entire projects. In TypeScript they often sit next to the
   source as `*.test.ts`.
3. **Who is already working on it.** Look at open pull requests **before** the
   code. "It is broken" and "someone is fixing it" are different questions, and
   the second one decides.

Only then, if it is worth it: fork, add a workflow with a `[ubuntu-latest,
windows-latest]` matrix and `fail-fast: false`, and run. **The matrix is not
decoration:** without the ubuntu control a Windows failure is uninterpretable,
because you cannot separate a broken platform from a broken suite.

## The record, holes included

Four projects verified with the matrix.

| project | outcome |
|---|---|
| [Piebald-AI/splitrail](https://github.com/Piebald-AI/splitrail) | one test fails only on Windows. A defect in the test, not in production |
| [Maciek-roboblog/Claude-Code-Usage-Monitor](https://github.com/Maciek-roboblog/Claude-Code-Usage-Monitor/issues/238) | 9 failures out of 731. Six were tests asserting on a POSIX API the program **had already worked around** |
| [junhoyeo/tokscale](https://github.com/junhoyeo/tokscale/issues/997) | 947 passed and 12 failed on Windows against 2461 passed and none failed on Ubuntu. **Three of the twelve were in the program**, not in its tests |
| [phuryn/claude-usage](https://github.com/phuryn/claude-usage) | **clean**, eight green jobs out of eight. No report filed |

Two defects out of four. The fourth is the case that explains the criterion best:
it is clean because its tests **never assert on a path treated as a string**, and
the only occurrence of the suspicious forms in the whole suite sits inside a
comment.

## Where the criterion runs out

The last application, on an already-swept niche, returned an **empty list**: no
unverified candidate satisfied every condition without violating at least one.

It is here because a method you only hear about when it hits is not a method. The
criterion has a rate, it has false positives, and it has a point where it stops
producing. All three are written down.

## Two errors of the method, measured rather than guessed

**Searching the three families cold samples, it does not enumerate.** Two
identical runs of the same screening produced two **nearly disjoint** lists, with
one project in common. That is why the ordering signal matters more than the
families: the families **confirm** a target, they do not find it.

**A well-written report can contain a wrong citation.** In a recent application,
four claims out of five held up when checked against the real source. The fifth
was the exclusion of the best candidate, dropped because an open pull request
appeared to be fixing portability already. Opening that pull request: it fixes
something else entirely, touches different files, and states in its own body that
the Windows failures are **pre-existing and untouched**. The exclusion was wrong
and the list was not as empty as it looked.

Without opening the cited document the error was invisible, because the report
was written very well. **Before believing a measurement, measure the
measurement.**

## License

MIT. The criterion is written to be copied and applied to other niches: its
structure (two gates, one condition on the code, one signal that orders) has
nothing Windows-specific about it.
