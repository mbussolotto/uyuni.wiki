## Count open database connections

### Postgres (9.2)

To get the total count:

```sh
spacewalk-sql --select-mode - <<< "select current_query, waiting, xact_start, query_start, current_timestamp-query_start as time_running from pg_stat_activity;"
```

Note that this includes internal connections, eg. for `VACUUM` jobs.

Application connections can be divided in those made through TCP sockets and those made through Unix sockets.

### TCP socket connections

**TL;DR:**

```sh
netstat --numeric-ports | grep localhost:5432 | awk '{print $5}' | grep -v localhost:5432 | awk -F ':' '{print $2 "/tcp"}' | xargs fuser 2>/dev/null | tr ' ' '\n' | xargs -L 1 ps -o args --no-headers -p
```

 * get the active TCP connections to Postgres: `netstat --numeric-ports | grep localhost:5432`;
 * filter only the outgoing ones (being on localhost you will see both incoming and outgoing, so you basically have to discard one half of the lines): `awk '{print $5}' | grep -v localhost:5432`;
 * get the (unique, source) port numbers: `awk -F ':' '{print $2 "/tcp"}'`;
 * get the PIDs of processes using those ports: `xargs fuser 2>/dev/null | tr ' ' '\n'`;
 * get those PIDs full command line: `xargs -L 1 ps -o args --no-headers -p`.

Those should all be Java processes coming from Taskomatic, Tomcat or the search process. Each of those processes has a pool with 5 (minimum) to 20 (maximum) connections. See: `/usr/share/rhn/config-defaults/rhn_hibernate.conf`

### Unix socket connections

This is harder, as the kernel will not let you know who is using the socket besides Postgres itself. For reference:

```sh
fuser /tmp/.s.PGSQL.5432 2>/dev/null | tr ' ' '\n' | xargs -L 1 ps -o args --no-headers -p
```

Credits: http://unix.stackexchange.com/questions/16300/whos-got-the-other-end-of-this-unix-socketpair

2-3 of these are taken by jabberd and the rest by httpd (Python and Perl server-side components). Every `httpd` subprocess consumes one.

### Postgres 9.6

PID information is now available  in `pg_stat_activity` table. Also, some columns of the `pg_stat_activity` table have been changed/removed/added after postgres 9.2. 

For 9.6, similar information as mentioned above can be obtained using following query.

```sh
    spacewalk-sql --select-mode - <<< "select pid, query, state wait_event, wait_event_type xact_start, query_start, current_timestamp-query_start as time_running from pg_stat_activity;"
```

Note : After 9.2 `waiting` column has been replaced with two columns `wait_event` and `wait_event_type` while `current_query` has also been replaced with two columns `state` and `query`
