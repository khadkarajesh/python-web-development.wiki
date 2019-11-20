_**Prerequisites**_ 

Must installed the Postgres on your local machine.

------
 
After successful installation of the Postgres, follow these steps:

Postgres consist of ```postgres``` as a default admin user with all privileges in the database. You can access that user by using the command in Postgres shell.

``` sql
sudo -u postgres psql
```

#### Create a database user 
``` sql
sudo -u postgres createuser <username>
```
#### Create Database
``` sql
sudo -u postgres createdb <dbname>
```
#### Set Password of User
``` sql
sudo -u postgres psql

psql=# alter user <username> with encrypted password '<password>';
```
#### Grant all privilages on database
``` sql
psql=# grant all privileges on database <dbname> to <username>;
```

