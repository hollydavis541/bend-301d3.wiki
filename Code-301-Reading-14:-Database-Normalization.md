**What is database normalization?**

A set of best practices for ensuring that each table in a database serves a single purpose and that information is not redundant across tables. 

**Anomaly types**
- **Insertion:** If your table is dealing with more than one topic, you can get into a situation where you cannot complete a row because you do not yet have information for part of that row. For instance, if you want to add a new course offering to your table (Code 401), but your row also requires a student name, if you don't have any enrollees yet you cannot complete that row. Courses and students need to be in 2 separate tables. 
- **Deletion:** Using the example above, if you had student and course information in a single table, if you remove the student, you will also lose the course information (if there are no other students in that course that are listed in that table).
- **Update:** Again using the example above, if the single table has the instructor listed for the course and the instructor for the course changes, if this is all combined into one table (students and courses), then the instructor name will need to be updated multiple times throughout the table. Whereas if you have a separate course table, you only need to update the instructor name once on that table. 

**Normalization Forms**
- **1NF:** each column should only have one value in it and all of the columns should have unique names
- **2NF:** should meet 1NF requirements plus all the columns should be dependent on the table's primary key
- **3NF:** should meet 1NF and 2NF requirements plus all of the columns should not be "transitively dependent" on the primary key meaning that a column value should not rely upon another column through a second intermediate column ([source](https://www.essentialsql.com/get-ready-to-learn-sql-11-database-third-normal-form-explained-in-simple-english/)). 

**Additional Resources**
- Example of applying 1NF: https://www.1keydata.com/database-normalization/first-normal-form-1nf.php
- Example of applying 2NF: https://www.1keydata.com/database-normalization/second-normal-form-2nf.php
- Example of applying 3NF: https://www.1keydata.com/database-normalization/third-normal-form-3nf.php
- Examples and videos: https://www.studytonight.com/dbms/database-normalization.php