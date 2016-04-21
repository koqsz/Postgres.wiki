# Server Optimize:

shared buffer = 6G **<-- virt.machine memory size*0,25**

temp_buffer = 32M

max_connection = 200

max_prepared_transactions = 200

work_mem = 64M **<--- total mem / max.connections, but min. 16 MB**

maintenance_work_mem=1GB

random_page_cost= 3.0

effective_cache_size=13G **<---mem * 0,75**

fsync=off


# Check Autovacuum:

SELECT relname,last_autovacuum,last_autoanalyze from pg_stat_user_tables order by last_autovacuum;


# Db size on storage

SELECT d.datname AS Name,  pg_catalog.pg_get_userbyid(d.datdba) AS Owner,
CASE WHEN pg_catalog.has_database_privilege(d.datname, 'CONNECT')
    THEN pg_catalog.pg_size_pretty(pg_catalog.pg_database_size(d.datname))
    ELSE 'No Access'
END AS Size
FROM pg_catalog.pg_database d
ORDER BY
CASE WHEN pg_catalog.has_database_privilege(d.datname, 'CONNECT')
    THEN pg_catalog.pg_database_size(d.datname)
    ELSE NULL
END DESC -- nulls first
LIMIT 20;

