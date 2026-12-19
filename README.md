
libpq `host_recheck_seconds` connection parameter
-------------------------------------------------

Add a new connection parameter, `host_recheck_seconds`, to avoid repeated connection attempts to hosts that have recently failed.

When a connection attempt fails for all addresses of a host, libpq records the failure timestamp in a status file in the system's temporary directory. Subsequent connection attempts skip the failed host until the specified interval has elapsed.

This allows applications using multiple connection hosts to avoid unnecessary connection delays caused by repeatedly attempting to connect to unavailable hosts.
The failure information is stored in files rather than in process memory, allowing it to be shared across independent client processes.

Description
===========

Connection parameter `host_recheck_seconds` controls the maximum time (in seconds) to remember that a connection to a host failed. If this option is set, a status file such as `libpq_status.dbhost-5432` is created when a connection fails, and this file is used to determine whether to skip the next connection attempt.

Connection failures resulting from a mismatch in `target_session_attrs` are
excluded from this caching.

By default, the directory where status files are written is the OS's temporary file directory, but it can also be specified using the `LIBPQ_TMP` environment variable.

Usage example
=============

The following shows the execution on host 10.0.2.15.
Assume that "downhost" is a stopped host. 
Only PostgreSQL on port 5432 is running, and an attempt is being made to connect using psql.

```
$ pg_ctl start -D /db/pgdata_5432
server started

$ LIBPQ_TMP=/var/lib/pgsql/tmp/libpq_tmp \
  /usr/pgsql-19-hrs/bin/psql \
  "host=127.0.0.1,downhost,10.0.2.15 port=5434,5433,5432 dbname=db1 connect_timeout=5 host_recheck_seconds=10 load_balance_hosts=random" \
  -c 'SELECT inet_server_addr(), inet_server_port();'
 inet_server_addr | inet_server_port
------------------+------------------
 10.0.2.15        |             5432
(1 row)

$ ls /var/lib/pgsql/tmp/libpq_tmp/
libpq_status.127.0.0.1-5434  libpq_status.downhost-5433

$ cat /var/lib/pgsql/tmp/libpq_tmp/libpq_status.downhost-5433 ; echo
1797577004459049

$ pg_ctl stop -D /db/pgdata_5432
waiting for server to shut down.... done
server stopped

$ LIBPQ_TMP=/var/lib/pgsql/tmp/libpq_tmp \
  LD_PRELOAD=/usr/pgsql-19-hrs/lib/libpq.so \
  psql \
  "host=127.0.0.1,downhost,10.0.2.15 port=5434,5433,5432 dbname=db1 connect_timeout=5 host_recheck_seconds=10 load_balance_hosts=random" \
  -c 'SELECT inet_server_addr(), inet_server_port();'
psql: error: connection to server at "127.0.0.1", port 5434 failed: Connection refused
        Is the server running on that host and accepting TCP/IP connections?
connection to server at "downhost" (192.168.56.102), port 5433 failed: Connection refused
        Is the server running on that host and accepting TCP/IP connections?
connection to server at "10.0.2.15", port 5432 failed: Connection refused
        Is the server running on that host and accepting TCP/IP connections?

$ ls /var/lib/pgsql/tmp/libpq_tmp/
libpq_status.downhost-5433    libpq_status.10.0.2.15-5432  
libpq_status.127.0.0.1-5434

$ LIBPQ_TMP=/var/lib/pgsql/tmp/libpq_tmp \
  LD_PRELOAD=/usr/pgsql-19-hrs/lib/libpq.so \
  psql \
  "host=127.0.0.1,192.downhost,10.0.2.15 port=5434,5433,5432 dbname=db1 connect_timeout=5 host_recheck_seconds=10 load_balance_hosts=random" \
  -c 'SELECT inet_server_addr(), inet_server_port();'
psql: error: Skip try to connect to host: 127.0.0.1
Skip try to connect to host: downhost
Skip try to connect to host: 10.0.2.15
```

