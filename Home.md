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


