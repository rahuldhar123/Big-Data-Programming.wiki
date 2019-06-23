**Lab Assignment:** 1

**Team ID:** 10

**Team Members:**

1. Rahul Dhamerla

2. Kruthika Channappa

3. Venkata Sai Kumar Seelapureddy

**Assignment:**

•	**Hadoop Map-Reduce Algorithm:** Implement Map Reduce algorithm for finding Facebook common friends’ problem and run the MapReduce job on Apache Hadoop. Show your implementation through map-reduce diagram as shown in Lesson Plan 2:Write a report including algorithm and result screenshots.

•	**Use Case: Counting and Summing:** There is a number of documents where each document is a set of terms. It is required to calculate a total number of occurrences of each term in all documents. Alternatively, it can be an arbitrary function of the terms. For instance, there is a log file where each record contains a response time and it is required to calculate an average response time. Implement Map-Reduce algorithm.

•	**Considering one of the given use cases:**

1.	**Hive Use-case:**

     a. Create a Hive Table including Complex Data Types

     b. Use built-in functions in your queries

     c. Perform 10 intuitive questions in Dataset (e.g.: pattern recognition, topic discussion, most important terms, etc.). Use your innovation to think out of box.

2.	**Solr Use-case:**

     a.	create a Solr Collection including our own Field Types

     b.	Perform 10 intuitive questions in Dataset (e.g.: pattern recognition, topic discussion, most important terms, etc.). Use your innovation to think out of box. Implement at least 5 nested queries among the 10. 

     c.	Record the time execution for the queries.

**Approaches/Methods:**

**Usecase-1:**Assume the friends are stored as Person -> [List of Friends], our friends list is then
A -> B C D,
B -> A C D E,
C -> A B D E,
D -> A B C E, E -> A B C D 
The result after reduction is:
(A B) -> (C D),
(A C) -> (B D),
(A D) -> (B C),
(B C) -> (A D E),
(B D) -> (A C E),
(B E) -> (C D),
(C D) -> (A B E),
(C E) -> (B D),
(D E) -> (B C).

•	When D visits B's profile, we can quickly look up (B D) and see that they have three friends in common, (A C E).

**Input:**
![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Lab-1/Mutual%20Friend/mapper.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Lab-1/Mutual%20Friend/reducer.PNG)

**Output:**

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Lab-1/Mutual%20Friend/output/Output.PNG)

Usecase-2:

**Input:**

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Lab-1/Screenshots/Count%20and%20Sum/Lab1TermCountInput1.JPG)

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Lab-1/Screenshots/Count%20and%20Sum/Lab1TermCountInput2.JPG)

**Output:**

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Lab-1/Screenshots/Count%20and%20Sum/Lab1TermCount1.JPG)

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Lab-1/Screenshots/Count%20and%20Sum/Lab1TermCountOutput.JPG)

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Lab-1/Screenshots/Count%20and%20Sum/Lab1TermCountOutDir.JPG)

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Lab-1/Screenshots/Count%20and%20Sum/Lab1TermCountOutputhue.JPG)




