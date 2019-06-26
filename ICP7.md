**In class Programming:** 7

**Problem Statements:**

Write a document and include your CQL screen shots for the commands below.
Use the datasets provided to you in class and create a KEYSPACE with the name “test” or use appropriate KEYSPACE according to your choice. You have the flexibility to change data according to your requirements.

1.List the empno,ename,jobtitle,and hiredate of employee from the employee table.

2.List the name,salary of the employees who are clerks.

3.List the name,job,salary of every employee joined on ‘december 17,1980’

4.List name and annual salary of all the employees.

5.List the department name & deptno for departments having deptno.>=20

6.Display employees’ names, salary and manager values of those employees whose salary is 500 from EMP table using SELECT statement.
 

**Features:** 

1. Fault tolerant

2. No single point of failure.

3. Data replication and can be clustered into multiple data center

**Output:**

**query-1:**  This query displays the employee_id,lastname,jobtitle,and hiredate of employees from employee table

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/ICP7/Screenshots/query-1.PNG)

**query-2:** This Query fetches the lastname,salary of the employees who are clerks.

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/ICP7/Screenshots/query-2.PNG)

**query-3:** This Query fetches the lastname,job,salary of every employee joined on ‘march 21,1996'

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/ICP7/Screenshots/query-3.PNG)

**query-4:** This query fetches the lastname and annual salary of all the employees.

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/ICP7/Screenshots/query-4.PNG)

**query-5:** This query fetches the department and deptno for departments having deptno.>=20

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/ICP7/Screenshots/query-5.PNG)

**query-6:** This query fetches the employees' lastnames, salary and managerid of those employees whose salary is 50000 from employee table

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/ICP7/Screenshots/query-6.PNG)

**Configurations:**

1. Check whether java and python(version 2.7 is preferred) are installed on the system and check for the versions using command:

* Java -version 

* python --version

2. Download the latest Cassandra version from Apache Cassandra website and set the path accordingly.

3. Run cassandra.bat -f in command prompt(Admininstrator mode).

4. open another cmd and run "cqlsh" and create keyspace and execute the queries in CQL.


**Limitations:**

1. No Ad-hoc queries.

2. No aggregations.

3. unpredictable performance.

4. No Join and subquery support and there is no cursor support.

**References:**

1. https://wiki.apache.org/cassandra/

2. https://tutorialspoint.com/

