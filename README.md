
libpq `host_recheck_seconds` connection parameter
-------------------------------------------------

Add a new connection parameter, `host_recheck_seconds`, to avoid repeated connection attempts to hosts that have recently failed.

When a connection attempt fails for all addresses of a host, libpq records the failure timestamp in a status file in the system's temporary directory. Subsequent connection attempts skip the failed host until the specified interval has elapsed.

This allows applications using multiple connection hosts to avoid unnecessary connection delays caused by repeatedly attempting to connect to unavailable hosts.
The failure information is stored in files rather than in process memory, allowing it to be shared across independent client processes.

Connection parameter `host_recheck_seconds` controls the maximum time (in seconds) to remember that a connection to a host failed. If this option is set, a status file such as `libpq_status.dbhost-5432` is created when a connection fails, and this file is used to determine whether to skip the next connection attempt.

By default, the directory where status files are written is the OS's temporary file directory, but it can also be specified using the `LIBPQ_TMP` environment variable.

