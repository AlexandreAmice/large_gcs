# Test Strategy

The contact graph serialization tests cover compatibility with checked-in Shao
contact graph artifacts. In particular, `cg_trichal4` includes stale serialized
face-face contact modes whose normals no longer satisfy the current constructor
invariants. The regression test verifies that loading skips those stale modes,
filters dependent contact sets, and still produces a graph with source and
target vertices.

These tests stub optional plotting modules so serialization behavior can be
validated in minimal benchmark environments without installing visualization
dependencies.
