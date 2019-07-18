**In class Programming:** 6

**Problem Statements:**

1.Import the dataset as a csv file and create data frames directly on import than create graph out of the data frame created.

2.Triangle Count

3.Find Shortest Paths w.r.t. Landmarks

4.Apply Page Rank algorithm on the dataset.

5.Save graphs generated to a file.

**Bonus:**

1.Apply Label Propagation Algorithm

2.Apply BFS algorithm

**Features:** 

1. Speed: GraphX competes on performance with the fastest graph systems while retaining Spark's flexibility, fault tolerance, and ease of use.

2. Community: Graph X is developed as part of the Apache Spark project. It thus gets tested and updated with each Spark release.

3. Algorithms

4. Flexibility

**Output:**

**Part-1:**

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Module2/ICP6/Screenshots/1.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Module2/ICP6/Screenshots/2.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Module2/ICP6/Screenshots/3.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Module2/ICP6/Screenshots/4.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Module2/ICP6/Screenshots/4.1.PNG)


**Bonus**

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Module2/ICP6/Screenshots/bonus-1.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Module2/ICP6/Screenshots/Bonus-2.PNG)

**Configurations:**

• Download the jar file and place it in the project directory from the link: https://spark-packages.org/package/graphframes/graphframes

• Update the same version in the build.sbt file

**Limitations:**

1. Apache Spark GraphX is based on Spark’s RDD’s. RDDs are immutable.

2. Apache Spark GraphX is ment to execute graph statistical functions such as PageRank. It is not ment to store and query information such as names and addresses.

3. It doesn't support interactive web based user interface

**References:**

• https://spark.apache.org/docs/latest/graphx-programming-guide.html

•http://www.sparktutorials.net/Analyzing+Flight+Data%3A+A+Gentle+Introduction+to+GraphX+in+Sparkhttp://www.sparktutorials.net/Analyzing+Flight+Data%3A+A+Gentle+Introduction+to+GraphX+in+Spark

•https://mapr.com/blog/how-get-started-using-apache-spark-graphx-scala/

•https://www.edureka.co/blog/spark-graphx/

•https://graphframes.github.io/user-guide.html

•https://databricks.com/blog/2016/03/03/introducing-graphframes.html



