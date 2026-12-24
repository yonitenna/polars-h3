<!-- claude-projects-attribution: {"github_login":"yonitenna"} -->

`get_resolution`, `int_to_str` and `str_to_int` return `null` for valid directed edges and vertexes. The docs for `get_resolution` say it accepts them, and `int_to_str` is the natural way to print the integers that `origin_to_directed_edges` and `cell_to_vertexes` return.

```python
df = pl.DataFrame({"edge": ["115283473fffffff"]})
df.select(plh3.get_resolution("edge"))   # null, h3-py gives 5
```

**Cause**

All three parse their input as a cell only.

**Fix**

Accept any valid H3 index: cell, directed edge or vertex. Anything else still gives `null`.

`get_resolution` also declared `UInt8` but produced `UInt32`, so a lazy query's schema disagreed with its result. The declared type is now `UInt32`, which matches the docs and the actual output.

**Tests**

New tests round-trip cells, edges and vertexes, pentagons included, against h3-py at resolutions 0, 5 and 15, and check the lazy schema. The full test suite, `cargo clippy`, `cargo fmt` and `ruff` pass.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
