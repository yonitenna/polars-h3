<!-- claude-projects-attribution: {"github_login":"yonitenna"} -->

`average_hexagon_edge_length` returns values about 13% too short, and both average functions round or fail when the resolution column is an integer column.

| Call | Before | After (same as h3-py) |
|---|---|---|
| `average_hexagon_edge_length`, resolution 5 | 8.544 km | 9.854 km |
| `average_hexagon_edge_length`, resolution 15, `"m"` | 0.0 | 0.584 m |
| `average_hexagon_area`, resolution 15, `"m^2"` | 0.0 | 0.895 m² |
| `average_hexagon_area`, `Int32` or `UInt8` column | error | works |

**Cause**

- The edge length table holds the values from H3 v3. H3 v4 corrected them.
- `Expr.replace` keeps the input dtype, so the averages were cast to the integer type of the resolution column.

**Fix**

- Update the table to the H3 v4 values.
- Use `replace_strict` with `return_dtype=pl.Float64`. A resolution outside 0 to 15 now gives `null`; before, the resolution itself was returned as if it were a length or an area.

**Tests**

Four existing expectations used the old edge lengths and are updated. A new test compares both functions with h3-py at all 16 resolutions, for `UInt8`, `UInt32` and `Int64` columns. The full test suite and `ruff` pass.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
