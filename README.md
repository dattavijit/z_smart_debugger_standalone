# Z_SMART_DEBUGGER_STANDALONE (ABAP 7.50)

A copy of **Smart Debugger** by Yurii Sychov, changed to run on **ABAP 7.50**.

- Original project: https://github.com/ysichov/Smart-Debugger
- License: MIT (see `LICENSE`, copied from the original project)

## Changes from the original

- 7 `REPLACE ... PCRE` statements now use `REGEX` (PCRE needs ABAP 7.55).
- The lookbehind in the flow-link `REPLACE` is now a capture group, because POSIX regex has no lookbehind.

Checked with abaplint for 7.50 (syntax only). Do a syntax check on your own system before you use it.
