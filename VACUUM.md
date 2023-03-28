CREATE OR REPLACE FUNCTION monitor_autovacuum_io() RETURNS TABLE(
  relation_name TEXT,
  heap_blks_vacuumed BIGINT,
  heap_blks_total BIGINT,
  vacuum_ratio NUMERIC
) AS $$
BEGIN
  RETURN QUERY
    SELECT
      relname,
      heap_blks_vacuumed,
      heap_blks_total,
      CASE
        WHEN heap_blks_total > 0 THEN
          round(100.0 * heap_blks_vacuumed / heap_blks_total, 2)
        ELSE 0
      END AS vacuum_ratio
    FROM pg_stat_progress_vacuum
    JOIN pg_class ON pg_class.oid = pg_stat_progress_vacuum.relid
    WHERE command = 'VACUUM'
    AND phase1 = 'Scanning heap';
END;
$$ LANGUAGE plpgsql;