### Start databases on QA

* Postgres: sudo /etc/init.d/posgresql-9.0 start
* H2: (/data/h2/bin as Jenkins user) java -cp h2*.jar org.h2.tools.Server -tcp &
* Oracle: lsnrctl start (with your own user, lsntctl status to see the status of the Oracle listener)

### Enable XA transactions on postgres

By default, xa is not enabled on postgres. To enable XA:
* Find postgresql.conf. At the time of writing it was found at '/var/lib/pgsql/9.0/data/postgresql.conf'. Use 'find . -name postgresql.conf' from the root if somewhere else
* Set 'max_prepared_transactions' to some value (we chose 10)
* /etc/init.d/posgresql-9.0 stop
* /etc/init.d/posgresql-9.0 start

On new jenkins box:

pg_ctl stop -D /var/lib/pgsql/data
waiting for server to shut down....................... done
server stopped

pg_ctl start -D /var/lib/pgsql/data
server starting

pg_ctl status -D /var/lib/pgsql/data
pg_ctl: server is running (PID: 5395)
/usr/bin/postgres "-D" "/var/lib/pgsql/data"

