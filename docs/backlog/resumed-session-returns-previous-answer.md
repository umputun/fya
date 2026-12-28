---
worth: later
where: app/transcript/tail.go:NewTailer
added: 2026-12-27
---
# a resumed session can return the previous answer

`--resume` and `--continue` are forwarded to Claude, and the tailer reads the selected transcript from byte 0.
A resumed session's file already holds the earlier turns, so the first old terminal record can complete the new
turn: fya prints the previous answer and stops Claude. Fresh runs are not affected, they get a file of their own.

https://github.com/umputun/fya/pull/13 proposed to start at the file size taken right before typing and to drop
older records by timestamp. It was closed as stale with review points open: records with a missing or bad
timestamp still passed for `--fork-session` history, and any nonzero start offset hid the first parse error, also
when it fell on a line boundary.
