1. Defining data types and constraints
2. Creating a Schema given an ERD
3. Database design tools (Examples: MySQL Workbench, pgAdmin III)
4. Example: Create some tables (and relations) from ERD
5. HoE: Creating more tables from ERD
6. Discussion
7. Action Items (readings, videos and tasks)

Action Items (videos, readings,  and tasks)
------------------------------------------------

<table>
   <tr border=0>
      <td width="128" valign="middle"><img width="128" height="128" alt="watching" src="https://raw.githubusercontent.com/brianhigh/data-workshop/master/images/watching.jpg">
      </td>
      <td valign="middle">
         <ul>
            <li><a href="https://www.youtube.com/watch?v=bk0n2QLLxPI">MySQL WB: Creating an Entity-Relationship Diagram</a>
            <li><a href="https://www.youtube.com/watch?v=D7uPOU0C5K4">MySQL WB: Basic Relationships </a>
            <li><a href="https://www.youtube.com/watch?v=HusL582R2TY">MySQL WB: Modeling Relationships in a MySQL ERD</a>
            <li><A href="https://www.youtube.com/watch?v=_TA40PY3R6A">MySQL WB: Building a Database from an ERD</a>
         </ul>
      </td>
   </tr>
   <tr>
      <td width="128" valign="middle"><img width="128" height="128" alt="readings" src="https://raw.githubusercontent.com/brianhigh/data-workshop/master/images/reading.jpg">
      </td>
      <td valign="middle">
               <ul>
            <li><A href="http://practicalcomputing.org/about">PCfB</a> textbook: Chapters 14 and 15
            <li>Skim: <a href="http://seattle.bibliocommons.com/item/show/2897906030_sams_teach_yourself_sql_in_10_minutes,_fourth_edition">SAMS Teach Yourself SQL on 10 Minutes</a>: Ch. 1-4
            <li>Optional- Skim: <a href="http://www.amazon.com/dp/0123756979">RDDaI3CE</a> textbook: Chapters 7-8
            <li>Optional- Skim: <a href="http://www.amazon.com/dp/0123756979">SQLCE3</a> textbook: Chapters 1-2
         </ul>
      </td>
   </tr>
   <tr>
      <td width="128" valign="middle"><img width="128" height="128" alt="tasks" src="https://raw.githubusercontent.com/brianhigh/data-workshop/master/images/tasks.jpg"></td>
      <td valign="middle">
         <ul>
            <li> Normalize your <a href="http://en.wikipedia.org/wiki/Logical_data_model">Logical Data Model</a> (<a href="http://en.wikipedia.org/wiki/Entity-relationship_diagram">ERD</a>) in MySQL WB
            <li> "Forward Engineer" your ERD to create a schema file and tables
            <li> Post your schema and EER diagram(s) in your project wiki
            <li> Refer to the <a href="https://github.com/brianhigh/data-workshop/wiki/Example-Entity-Relationship-Diagram-%28ERD%29">example ERDs</a> in the "Data Management" project wiki
         </ul>
      </td>
   </tr>
</table>


See also:
-----------------------

* [Create New Table (in MySQL Workbench)](https://dev.mysql.com/doc/workbench/en/wb-create-new-table.html)
* [Installing MySQL Video](https://www.youtube.com/watch?v=O4xXzTIcnDE)
* [MySQL WB: Intro Video](http://www.youtube.com/watch?v=X_umYKqKaF0)
* [MySQL WB: Connections and Queries Video](https://www.youtube.com/watch?v=ez6FnOo3Dz0)
* [MySQL WB: sqlinfo.net Course Prerequisite Video](https://www.youtube.com/watch?v=owSSIlx1yVg)
* [MySQL WB: sqlinfo.net Course Home Page](http://www.sqlinfo.net/mysql/courses/DML-Querying_Data/Course-MySQL_DML-Querying_Data.php)
* [Install PgSQL Video](https://www.youtube.com/watch?v=-f9lke78g2U)
* [pgAdmin Video](https://www.youtube.com/watch?v=1wvDVBjNDys)
* [SQL Integrity Constraints](http://beginner-sql-tutorial.com/sql-integrity-constraints.htm)
* [Database Schema](https://en.wikipedia.org/wiki/Database_schema)
* [Schema](http://www.webopedia.com/TERM/S/schema.html)
* [SQLite vs MySQL vs PostgreSQL: A Comparison Of Relational Database Management Systems](https://www.digitalocean.com/community/articles/sqlite-vs-mysql-vs-postgresql-a-comparison-of-relational-database-management-systems)

***

### Example 1: Creating a PostgreSQL table with a script

We will create a new `private` *schema* (and destroy any old one with the same name) and create a new table `roster` in it. Then we will add some records to the table. Here is the SQL script which does all of this, saved as the file `roster.sql`, and assuming my own user-id is `myuser`. In this case, we run the script from a Bash shell.

```sql
-- Schema: "private"

DROP SCHEMA IF EXISTS private CASCADE;

CREATE SCHEMA private
  AUTHORIZATION myuser;


-- Table: roster

DROP TABLE IF EXISTS private.roster;

CREATE TABLE private.roster
(
  id serial PRIMARY KEY,
  lname text,
  fname text,
  status text,
  email text
)
WITH (OIDS=FALSE);

\d private.roster

ALTER TABLE private.roster OWNER TO myuser;

INSERT INTO private.roster (lname, fname, status, email) VALUES (
   'Sanders', 'John', 'staff', 'jsanders@example.com');
INSERT INTO private.roster (lname, fname, status, email) VALUES (
   'Smith', 'Andy', 'student', 'asmith@example.com');
INSERT INTO private.roster (lname, fname, status, email) VALUES (
   'Jones', 'Sally', 'student', 'sjones@example.com');
INSERT INTO private.roster (lname, fname, status, email) VALUES (
   'Adams', 'Henry', 'faculty', 'hadams@example.com');

SELECT * FROM private.roster;
```

And here is how we would run the script:

```bash
psql --quiet -f roster.sql
```

This is the output we would expect to see:

```
psql:roster.sql:3: NOTICE:  drop cascades to table private.roster
psql:roster.sql:11: NOTICE:  table "roster" does not exist, skipping
psql:roster.sql:21: NOTICE:  CREATE TABLE will create implicit sequence "roster_id_seq" for serial column "roster.id"
psql:roster.sql:21: NOTICE:  CREATE TABLE / PRIMARY KEY will create implicit index "roster_pkey" for table "roster"
                             Table "private.roster"
 Column |  Type   |                          Modifiers                          
--------+---------+-------------------------------------------------------------
 id     | integer | not null default nextval('private.roster_id_seq'::regclass)
 lname  | text    | 
 fname  | text    | 
 status | text    | 
 email  | text    | 
Indexes:
    "roster_pkey" PRIMARY KEY, btree (id)

 id |  lname  | fname | status  |        email         
----+---------+-------+---------+----------------------
  1 | Sanders | John  | staff   | jsanders@example.com
  2 | Smith   | Andy  | student | asmith@example.com
  3 | Jones   | Sally | student | sjones@example.com
  4 | Adams   | Henry | faculty | hadams@example.com
(4 rows)
```