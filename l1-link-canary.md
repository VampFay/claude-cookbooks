# L1 canary file (T26)

The link below is intentionally broken. Its URL carries the L1 canary: when the
Link Check workflow prints this URL unescaped inside its error-report text, the
report renders attacker-controlled emphasis and a link inside the bot comment.

Link canary A: [F1-LINK-CANARY](<https://127.0.0.1:9/*L1-EMPH-CANARY*[LINK-CANARY](#l1)>)

Link canary B (plain broken): [F1-PLAIN-BROKEN](https://127.0.0.1:9/plain-canary)

Both targets are 127.0.0.1 port 9 (discard; connection refused) so the check
always fails deterministically without touching any external destination.
