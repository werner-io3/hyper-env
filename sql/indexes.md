# Index notes

- Composite indexes follow leftmost prefix rule.
- Partial indexes cut write overhead on sparse status columns.
- Run `EXPLAIN (ANALYZE, BUFFERS)` before adding covering columns.
