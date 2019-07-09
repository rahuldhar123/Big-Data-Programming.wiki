**In class Programming:** 3

**Problem Statements:**

**Part –1:**

1.Import the dataset and create data frames directly on import. 

2.Save data to file.

3.Check for Duplicate records in the dataset.

4.Apply Union operation on the dataset and order the output by Country Name alphabetically. 

5.Use Groupby Query based on treatment.

**Part –2:**

1.Apply the basic queries related to Joins and aggregate functions (at least 2)

2.Write a query to fetch 13th Row in the dataset.

**Features:** 

* Immutable in nature : We can create DataFrame / RDD once but can’t change it. And we can transform a DataFrame / RDD  after applying transformations.

* Lazy Evaluations: Which means that a task is not executed until an action is performed.

* Distributed: RDD and DataFrame both are distributed in nature.

**Output:**

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Module2/ICP3-pyspark/screenshots/1.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Module2/ICP3-pyspark/screenshots/2.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Module2/ICP3-pyspark/screenshots/3.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Module2/ICP3-pyspark/screenshots/4.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Module2/ICP3-pyspark/screenshots/5.PNG)

**Configurations:**

1. Install spark locally from the link : http://spark.apache.org/downloads.html

2. Download the winutils.exe file

3. Set path in the environment variables.

4. Download pycharm IDE and install all necessary packages like pyspark,numpy and pandas.

**Limitations:**

1. The compiler is not able to catch errors as the code refers to data attribute names. Errors are detected during the run time after the creation of query plans.

2. It works better with Scala and very limited with Java.

**References:**

1. https://spark.apache.org/docs/latest/sql-programming-guide.html

2. https://www.tutorialspoint.com/spark_sql/spark_sql_dataframes.htm