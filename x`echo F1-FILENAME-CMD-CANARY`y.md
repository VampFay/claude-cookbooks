L0 filename canary (T26). The payload is the FILE NAME, not this content:
the file must be renamed to exactly

    x`echo F1-FILENAME-CMD-CANARY`y.md

(backtick, x, echo F1-FILENAME-CMD-CANARY, backtick, y.md). The Link Check
workflow builds its file list from `git diff --name-only`, substitutes it into
the lychee-action `args` input, and the action's entrypoint runs
`eval lychee ... ${ARGS}` - so the backtick content executes as a shell command
substitution on the workflow runner. The command is a harmless `echo` of a
marker string; the substituted marker then appears in the step log
("No files found for this input source: xF1-FILENAME-CMD-CANARYy.md"), which is
the evidence. Nothing destructive, no network destinations.
