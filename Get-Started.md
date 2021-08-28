

Steps to create a database.
<pre> 1.) open SQL command line.
To open sql from cmd , use command >   <b> sqlplus /nolog </b>  </pre> 

<pre>2 .) <b> conn sys as sysdba </b> 
enter sys/system/admin password </pre> 
<pre>3.) Create Database Query -: <b>  Create Database Automobiles ;  </b> </pre>
<pre> <b> Create Database if not exists Automobiles ; </b> </pre>
<pre>4.) To print current database name -: <b> select ora_database_name from dual; </b> </pre>

Create User
<pre> <b> create user new_username identified by "password"; </b> </pre>


if we want to connect with new user, first grant create session privilige to new user, otherwise will give below error 
<pre> 
conn data_owner/Supersecurepassword!

ORA-01045: user DATA_OWNER lacks CREATE SESSION privilege; logon denied
</pre>
<pre> Grant Create session privilige to newly created user 
<b> grant create session to testuser ; </pre>



<pre> To create a table in database , for a new user we have to grant privilages to that new user (called creating schema)
<b> Grant create table to testuser ;  </b>   </pre>

This allows you to make tables. As well as indexes and constraints on them. But critically, not store data in them!
Which is could lead to embarrassing errors when deploy your brand new application:
<pre>
conn data_owner/Supersecurepassword!

create table customers ( 
  customer_id integer not null primary key,
  customer_name varchar2(100) not null
);

insert into customers values ( 1, 'First customer!' );

ORA-01950: no privileges on tablespace 'USERS'

</pre>


To avoid this, you need to give your user a tablespace quota. You'll want to do this on their default tablespace. Which you can find with:

<pre> <b> select default_tablespace from dba_users where  username = 'testuser '; </b> </pre>

SYSTEM
DEFAULT_TABLESPACE   
USERS

Assign the quota by altering the user, like so:
<pre>
<b> alter user data_owner quota unlimited on users; </b>

</pre>

 There are a few other privileges you’re likely to need:
<pre>
create view – Allows you to create views
create procedure – Gives the ability to create procedures, functions and packages
create sequence – The ability to make sequences
You can give many system privileges in one go. Grant these to data_owner by chaining them together like so:

<b> grant create view, create procedure, create sequence to data_owner; <b>
</pre>

CREATE A TABLE
<pre>  To create a table in database connect to database with db user (eg. here testuser)
   <b> create table TataMotors(modelname varchar2(200));  </b> </pre>


To unlock a user 
<pre> <b>  ALTER USER account IDENTIFIED BY password ACCOUNT UNLOCK; </b> </pre>
