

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

<pre> Grant Create session privilige to newly created user 
<b> grant create session to testuser ; </pre>

<pre>   To create a table in database , for a new user we have to grant privilages to that new user (called creating schema)
<b> Grant create table to testuser ;  </b>   </pre>

<pre>
create view – Allows you to create views
create procedure – Gives the ability to create procedures, functions and packages
create sequence – The ability to make sequences
You can give many system privileges in one go. Grant these to data_owner by chaining them together like so:
<b> grant create view, create procedure, create sequence to data_owner; <b>
</pre>

CREATE A TABLE
<pre>5.)
  SQL > 


<pre> b). To create a table in database connect to database with db user (eg. here testuser)

  SQL > <b> create table TataMotors(modelname varchar2(200));  </b> </pre>