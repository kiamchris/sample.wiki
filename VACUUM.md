CREATE OR REPLACE FUNCTION autovacuum_io_monitor()
RETURNS TABLE (relname text, heap_blks_read bigint, heap_blks_hit bigint, idx_blks_read bigint, idx_blks_hit bigint) AS $$
DECLARE
  record record;
BEGIN
  FOR record IN
    SELECT relname FROM pg_stat_all_tables WHERE schemaname='public' AND (relkind='r' OR relkind='i')
  LOOP
    RETURN QUERY
      SELECT record.relname,
             pg_prewarm.readdirect(heap.relfilenode, 0, heap.relpages),
             pg_prewarm.readdirect(heap.relfilenode, 0, 0),
             pg_prewarm.readdirect(index.relfilenode, 0, index.relpages),
             pg_prewarm.readdirect(index.relfilenode, 0, 0)
      FROM pg_class AS heap
      JOIN pg_index ON pg_index.indrelid = heap.oid
      JOIN pg_class AS index ON index.oid = pg_index.indexrelid
      WHERE heap.relname = record.relname;
  END LOOP;
END;
$$ LANGUAGE plpgsql;
