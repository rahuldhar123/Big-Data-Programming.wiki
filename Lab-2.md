**Lab Assignment:** 2

**Team ID:** 10

**Team Members:**

1. Rahul Dhamerla

2. Kruthika Basvankote Channappa

3. Venkata Sai Kumar Seelapureddy

**Assignment:**

•	**Facebook-Mutual Friend:** Implement Map Reduce algorithm for finding Facebook common friends’ problem and run the MapReduce job on Apache Hadoop. Show your implementation through map-reduce diagram as shown in Lesson Plan 2:Write a report including algorithm and result screenshots.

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

**Youtube Link:** 

**Approaches/Methods:**

**Usecase-1:** Assume the friends are stored as Person -> [List of Friends], our friends list is then

A -> B C D,

B -> A C D E,

C -> A B D E,

D -> A B C E,

E -> A B C D 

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

**Mapper:**

Made a mapper class as demonstrated as follows. Each line of the info record is divided based on "tab". The first part is the one with friends i.e the base user and the second part represents the list of friends which are separated by "," hence partitions=2.

**Reducer:**

In the reducer part, the data is processed in the key and value pairs i.e  base user and list of friends which is reduced to find the user and their mutual friends. Hadoop map reduce is very efficient in finding the common/mutual friends of two users when their list of friends are grouped together and filtered using reduce operation. A main method which is used to set mapper and reducer class which takes the input and produces the output.

**Input:**



**Output:**



**Usecase-2:**

**Input:**


**Output:**


**Usecase-3:**

**Hive:**

**Query-1:** 



**Query-2:** 





**Query-3:** 




**Query-4:** 



**Query-5:** 





**Query-6:** 





**Query-7:** 


**Query-8:** 





**Query-9:** 





**Query-10**: 





**Configurations**



**Limitations:**


**Contributions:** ( Querries numbers are according to the [Querries.txt](https://github.com/rahuldhar123/Big-Data-Programming/blob/master/Lab-1/Hive%20queries.txt) file)

Rahul Dhamerla-7:

1. Mapper part of MutualFriend task

2.Hive: 1,4,6

3.solr:2,4,5

Kruthika Channappa-1:

1. Reducer part of MutualFriend Task and MultipleOutput functionality in counting and summing

2.Hive: 2,5,10

3.solr: 1,3,6,8

Venkata Sai Kumar Seelapureddy-27:

1.Mapper (Mutltiple inputs) and reducer part of count and summing task

2.Hive: 1,3,6,9

3.solr: 7,9,10

**References**

1. https://hadoop.apache.org/docs/r1.2.1/mapred_tutorial.html

2. https://hive.apache.org/

3. https://lucene.apache.org/solr/guide/6_6/the-standard-query-parser.html

