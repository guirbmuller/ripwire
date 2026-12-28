### Fixed — Lua goto contributes to essential complexity

The metrics walk recognizes standalone Lua labels. A jump past a decision to
the end of a loop or out of it can now add to essential complexity. Duplicate
label names still leave the jump unresolved. Cyclomatic and cognitive complexity
keep their existing values.
