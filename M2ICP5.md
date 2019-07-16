**In class Programming:** 5

**Problem Statements:**

1.Import the dataset as a csv file and create data frames directly on import than create graph out of the data frame created.

2.Concatenate chunks into list & convert to DataFrame.

3.Remove duplicates.

4.Name Columns

5.Output DataFrame

6.Create vertices

7.Show some vertices

8.Show some edges

9.Vertex in-Degree

10.Vertex out-Degree

11.Apply the motif findings

**Bonus:**

1.Vertex degree

2.what are the most common destinations in the dataset from location to location.

3. what is the station with the highest ratio of in degrees but fewest out degrees. As in, what station acts as almost a pure trip sink. A station where trips end at but rarely start from.

4.Save graphs generated to a file.


**Features:** 

1. Speed: GraphX competes on performance with the fastest graph systems while retaining Spark's flexibility, fault tolerance, and ease of use.

2. Community: Graph X is developed as part of the Apache Spark project. It thus gets tested and updated with each Spark release.

3. Algorithms

4. Flexibility

**Output:**

**Part-1:**

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Module2/ICP5/screenshots/7.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Module2/ICP5/screenshots/8.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Module2/ICP5/screenshots/9.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Module2/ICP5/screenshots/10.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Module2/ICP5/screenshots/11.PNG)

**Bonus**

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Module2/ICP5/screenshots/bonus-1.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Module2/ICP5/screenshots/Bonus-2.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Module2/ICP5/screenshots/Bonus-3.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Module2/ICP5/screenshots/bonus_4.PNG)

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



