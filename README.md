# Test Generator Pro: Tests That Catch Bugs, Proven

![logo](logo.png)

Most generated tests pass even when the code breaks. Test Generator Pro maps your module's branches, writes semantic tests, runs them — then breaks your code six ways on purpose and proves the suite turns red. 6/6 mutants killed or it tells you the gap.

This repository is a **showcase**: it shows real output from real runs. The full skill (script + instructions) is available on Agensi.

## Real proof (real subjects, measured)

Proof — a real module with a real oracle. Subject:
posixpath_normpath.mjs, a production port of CPython 3.15.2's
posixpath.normpath. The suite asserts semantic behavior — separator
collapsing, .. resolution, the POSIX double-slash rule, idempotence,
error paths — with every expected value verified against CPython
itself. Run: 22 passed, 0 failed. Then the proof step: six planted
breaks (flip ===, flip !==, negate condition, increment literal, swap
&&→||, return undefined) — 6/6 killed. During development the
mutation step caught a flaw in itself (a mutant that only edited a
comment); comment lines are now excluded. That is the difference
between tests that run and tests that catch bugs.

## Get the full skill

**→ [Mas Boy's creator profile on Agensi](https://www.agensi.io/r/MASBOY?to=/creators/masboyalexandria)** — $9.99; the direct listing link replaces this line the moment it goes live.

## Pair it with

Review Lite (free) flags the source files with no test siblings;
Test Generator Pro writes those missing suites and proves they catch
bugs. Pair with Code Review Pro for the full pre-merge gate: review
the diff, then prove the tests.

---

Disclosure: links to Agensi on this page are affiliate links — if you sign up through them, Mas Boy may earn a commission at no extra cost to you.
