**In Class programming:** 4

**Problem Statements:**

1.Create Hive Tables and Perform Queries for Use Case based on Petrol Data. See the Slides for details.

2.Create Hive Tables and Perform Queries for Use Case based on Olympics Data. See the Slides for details.

3.Split the Petrol or Olympics Data and perform a meaningful Join Operation on the Data.

4.Use where clause as condition in both Data.

**Features:** 

1. Two input files are passed separately and retrieved using command " hadoop jar /home/cloudera/IdeaProjects/MatrixMultiplication/out/artifacts/MatrixMultiplication_jar/MatrixMultiplication.jar/ MatrixMultiplication /ICP3/input/* /ICP3/output2/

**Input:**

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/ICP3/Screenshots/M%20Input.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/ICP3/Screenshots/N%20input.PNG)

**Output:**

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/ICP3/Screenshots/Output.PNG)

**Configurations:**
1. create the project and add the JAR files to it using the following steps:
    * create new java project > file > ProjectStructure > modules > Dependencies > Add external libraries> usr> lib> hadoop>(All hadoop libraries)
    * Add external libraries> usr> lib> hadoop>client>(All hadoop libraries)>finish
2. export the project as a jar file using the following steps:
    * file > ProjectStructure > Artifacts > Add Jar file.

**Limitations:**

*  It can perform matrix multiplication for limited matrix count.

**References:**

1.https://hadoop.apache.org/docs/r1.2.1/mapred_tutorial.html

