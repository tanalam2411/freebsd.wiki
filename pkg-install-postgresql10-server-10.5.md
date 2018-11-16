```
root@:/usr/ports/databases/postgresql10-server # pkg install postgresql10-server-10.5
Updating FreeBSD repository catalogue...
FreeBSD repository is up to date.
All repositories are up to date.
The following 5 package(s) will be affected (of 0 checked):

New packages to be INSTALLED:
	postgresql10-server: 10.5
	icu: 62.1_2,1
	postgresql10-client: 10.5
	perl5: 5.26.2
	readline: 7.0.3_1

Number of packages to be installed: 5

The process will require 133 MiB more space.
30 MiB to be downloaded.

Proceed with this action? [y/N]: y
[1/5] Fetching postgresql10-server-10.5.txz: 100%    4 MiB 137.7kB/s    00:32    
[2/5] Fetching icu-62.1_2,1.txz: 100%    9 MiB 110.3kB/s    01:30    
[3/5] Fetching postgresql10-client-10.5.txz: 100%    3 MiB 131.9kB/s    00:20    
[4/5] Fetching perl5-5.26.2.txz: 100%   14 MiB 132.5kB/s    01:49    
[5/5] Fetching readline-7.0.3_1.txz: 100%  335 KiB 171.7kB/s    00:02    
Checking integrity... done (0 conflicting)
[1/5] Installing perl5-5.26.2...
[1/5] Extracting perl5-5.26.2: 100%
[2/5] Installing readline-7.0.3_1...
[2/5] Extracting readline-7.0.3_1: 100%
[3/5] Installing icu-62.1_2,1...
[3/5] Extracting icu-62.1_2,1: 100%
[4/5] Installing postgresql10-client-10.5...
[4/5] Extracting postgresql10-client-10.5: 100%
[5/5] Installing postgresql10-server-10.5...
===> Creating groups.
Creating group 'postgres' with gid '770'.
===> Creating users
Creating user 'postgres' with uid '770'.

  =========== BACKUP YOUR DATA! =============
  As always, backup your data before
  upgrading. If the upgrade leads to a higher
  minor revision (e.g. 8.3.x -> 8.4), a dump
  and restore of all databases is
  required. This is *NOT* done by the port!
  ===========================================
[5/5] Extracting postgresql10-server-10.5: 100%
Message from perl5-5.26.2:

The /usr/bin/perl symlink has been removed starting with Perl 5.20.
For shebangs, you should either use:

#!/usr/local/bin/perl

or

#!/usr/bin/env perl

The first one will only work if you have a /usr/local/bin/perl,
the second will work as long as perl is in PATH.
Message from postgresql10-client-10.5:

The PostgreSQL port has a collection of "side orders":

postgresql-docs
  For all of the html documentation

p5-Pg
  A perl5 API for client access to PostgreSQL databases.

postgresql-tcltk 
  If you want tcl/tk client support.

postgresql-jdbc
  For Java JDBC support.

postgresql-odbc
  For client access from unix applications using ODBC as access
  method. Not needed to access unix PostgreSQL servers from Win32
  using ODBC. See below.

ruby-postgres, py-psycopg2
  For client access to PostgreSQL databases using the ruby & python
  languages.

postgresql-plperl, postgresql-pltcl & postgresql-plruby
  For using perl5, tcl & ruby as procedural languages.

postgresql-contrib
  Lots of contributed utilities, postgresql functions and
  datatypes. There you find pg_standby, pgcrypto and many other cool
  things.

etc...
Message from postgresql10-server-10.5:

For procedural languages and postgresql functions, please note that
you might have to update them when updating the server.

If you have many tables and many clients running, consider raising
kern.maxfiles using sysctl(8), or reconfigure your kernel
appropriately.

The port is set up to use autovacuum for new databases, but you might
also want to vacuum and perhaps backup your database regularly. There
is a periodic script, /usr/local/etc/periodic/daily/502.pgsql, that
you may find useful. You can use it to backup and perform vacuum on all
databases nightly. Per default, it performs `vacuum analyze'. See the
script for instructions. For autovacuum settings, please review
~pgsql/data/postgresql.conf.

If you plan to access your PostgreSQL server using ODBC, please
consider running the SQL script /usr/local/share/postgresql/odbc.sql
to get the functions required for ODBC compliance.

Please note that if you use the rc script,
/usr/local/etc/rc.d/postgresql, to initialize the database, unicode
(UTF-8) will be used to store character data by default.  Set
postgresql_initdb_flags or use login.conf settings described below to
alter this behaviour. See the start rc script for more info.

To set limits, environment stuff like locale and collation and other
things, you can set up a class in /etc/login.conf before initializing
the database. Add something similar to this to /etc/login.conf:
---
postgres:\
	:lang=en_US.UTF-8:\
	:setenv=LC_COLLATE=C:\
	:tc=default:
---
and run `cap_mkdb /etc/login.conf'.
Then add 'postgresql_class="postgres"' to /etc/rc.conf.

======================================================================

To initialize the database, run

  /usr/local/etc/rc.d/postgresql initdb

You can then start PostgreSQL by running:

  /usr/local/etc/rc.d/postgresql start

For postmaster settings, see ~pgsql/data/postgresql.conf

NB. FreeBSD's PostgreSQL port logs to syslog by default
    See ~pgsql/data/postgresql.conf for more info

NB. If you're not using a checksumming filesystem like ZFS, you might
    wish to enable data checksumming. It can only be enabled during
    the initdb phase, by adding the "--data-checksums" flag to
    the postgres_initdb_flags rcvar.  Check the initdb(1) manpage
    for more info and make sure you understand the performance
    implications.

======================================================================

To run PostgreSQL at startup, add
'postgresql_enable="YES"' to /etc/rc.conf
root@:/usr/ports/databases/postgresql10-server # 
Makefile            files/              pkg-install-server  pkg-plist-contrib   pkg-plist-plpython  pkg-plist-server    
distinfo            pkg-descr           pkg-plist-client    pkg-plist-plperl    pkg-plist-pltcl   

```