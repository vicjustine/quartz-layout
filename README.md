# quartz-layout

Validates a screen layout graph and reports diagnostics an editor can parse.

`layout.json` declares screens and the widgets each one uses. Screens form a
tree through `parent`, and the validator enforces four rules over it:

- a screen's `parent` must exist
- the tree may not nest deeper than three levels
- every widget a screen references must be declared in `widgets`
- a declared widget that no screen uses is reported as unused

## Diagnostic format

```
file:line:column:severity:code:message
```

Emitted on stdout, one per line, so an editor's problem matcher can turn each
into a Problems-panel entry pointing at the offending line.

## Running it

```
python validate.py
```

Exits non-zero when any rule is violated at error severity. `build.py` writes
`layout-summary.csv` and is intended to run only once validation is clean.
