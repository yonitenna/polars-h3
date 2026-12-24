<!-- claude-projects-attribution: {"github_login":"yonitenna"} -->

`grid_ring` hangs, panics or returns an empty list when the ring touches a pentagon, and `grid_path_cells` can silently skip a cell. Every resolution has 12 pentagons, so ordinary worldwide data can hit this, and one such row blocks the whole query.

```python
pentagon = h3.get_pentagons(7)[0]
pl.DataFrame({"c": [pentagon]}).select(plh3.grid_ring("c", 1))                     # [] instead of 5 cells
pl.DataFrame({"c": h3.grid_ring(pentagon, 1)}).select(plh3.grid_ring("c", 2))      # never returns

df = pl.DataFrame({"a": ["8862000001fffff"], "b": ["8862000039fffff"]})
df.select(plh3.grid_path_cells("a", "b"))   # [a, b], although a and b are not neighbors
```

**Cause**

- `grid_ring` calls h3o's `grid_ring_fast` and flattens away its failure marker (`None`). After a pentagon the iterator can repeat that marker forever, or panic.
- `grid_path_cells` drops steps that h3o fails to resolve (`filter_map(Result::ok)`).

**Fix**

- `grid_ring` stops at the first failure and falls back to the safe traversal, the same way `grid_disk` already does. Rings away from pentagons still use the fast path.
- `grid_path_cells` returns `null` when any step cannot be resolved, instead of a path with a gap. h3-py does find a path for these pairs; h3o cannot.

**Tests**

One expectation in `test_large_batches.py` pinned the empty ring around a pentagon, as the behavior that the batching work in #28 preserved. It now expects the five neighbors, as h3-py gives. If the empty result was intended, please say so.

New tests compare `grid_ring` with h3-py for every cell within 3 steps of all 12 pentagons (resolutions 0, 1, 5 and 9, k from 0 to 4), and check that every returned path is contiguous. The full test suite, `cargo clippy`, `cargo fmt` and `ruff` pass.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
