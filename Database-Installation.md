domdb requires PostgreSQL, an open-source database engine. You can download it for your favorite platform here:

http://www.postgresql.org/download/

When you install PostgreSQL, the installer will ask you to create a root password. Make a note of this password, because you will need it later in the process.

You will need to follow [these instructions](http://www.thegeekstuff.com/2014/02/enable-remote-postgresql-connection/) to allow client computers to connect to your PostgreSQL service.

If you are running a firewall on your server, you will need to open TCP port 5432. Consult your firewall software's documentation to learn how to open ports.

Once you install PostgreSQL, it is useful to have a GUI-based tool for managing it. The PostgreSQL project provides one called PgAdmin III, which you can download here:

http://www.pgadmin.org/

Complete documentation for PgAdmin III can be found here:

http://www.pgadmin.org/docs/

# Configuring the database

To use domdb, you will need to create a database and a login role. You can do this in PgAdmin III, but you will first need to create a connection to the database. Use the login name `postgres` and the root password you set when you installed PostgreSQL:

http://www.pgadmin.org/docs/1.20/connect.html

Now connect to the database by double-clicking on it. Now create a login role. This will be used to connect the domdb CLI to the database, which is explained in 