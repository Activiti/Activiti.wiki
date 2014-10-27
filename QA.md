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