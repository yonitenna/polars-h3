<!-- claude-projects-attribution: {"github_login":"yonitenna"} -->

Expressions with two inputs only use the first row when one input is a literal. For example, the distance from every cell to one fixed cell:

```python
lf.with_columns(d=plh3.grid_distance("cell", pl.lit(origin)))
```

| | Before | After |
|---|---|---|
| `collect(engine="streaming")` | `[0, 0, 0, 0]`, the first row's value repeated | `[0, 1, 2, 3]` |
| `collect()` | error: length 1 doesn't match the DataFrame height | `[0, 1, 2, 3]` |
| `select` on its own | one row, `[0]` | `[0, 1, 2, 3]` |

**Cause**

A literal reaches the plugin as a series of length 1, and the inputs were zipped to the shorter length.

**Fix**

A small `broadcast` helper repeats length-1 inputs to the common length. It is used by `grid_distance`, `grid_path_cells`, `are_neighbor_cells`, `cells_to_directed_edge`, `cell_to_local_ij`, `local_ij_to_cell`, `latlng_to_cell` and `child_pos_to_cell`. `grid_disk` and `grid_ring` now also accept a literal cell with a column of `k`. Inputs whose lengths really differ now raise an error instead of being cut to the shorter one.

This covers the same problem as the scalar broadcasting commit in #12, written for the batched code from #28. It does not change any `is_elementwise` flag.

**Tests**

`tests/test_broadcast.py` checks each function with a literal, on both engines, against h3-py. The full test suite, `cargo clippy`, `cargo fmt` and `ruff` pass.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
