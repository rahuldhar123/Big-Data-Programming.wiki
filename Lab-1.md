**Lab Assignment:** 1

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

**Youtube Link:** [video link](https://youtu.be/9vutNFeX_fQ)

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

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Lab-1/Mutual%20Friend/mapper.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Lab-1/Mutual%20Friend/reducer.PNG)

**Output:**

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Lab-1/Mutual%20Friend/output/Output.PNG)

**Usecase-2:**

**Input:**

In the mapper class, the Strings are split into tokens and forwarded to reducer in sorted key-value pairs.


![](https://github.com/rahuldhar123/Big-Data-Programming/blob/master/Lab-1/Screenshots/Count%20and%20Sum/mapper.PNG?raw=true)

In the reducer class, aggregation is done on the unique key value pairs and written into individual output files for each key-value pairs. MultipleOutput is used for this.

![](https://github.com/rahuldhar123/Big-Data-Programming/blob/master/Lab-1/Screenshots/Count%20and%20Sum/reducer.PNG?raw=true)

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Lab-1/Screenshots/Count%20and%20Sum/Lab1TermCountInput1.JPG)


 
![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Lab-1/Screenshots/Count%20and%20Sum/Lab1TermCountInput2.JPG)

**Output:**

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Lab-1/Screenshots/Count%20and%20Sum/Lab1TermCount1.JPG)

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Lab-1/Screenshots/Count%20and%20Sum/Lab1TermCountOutput.JPG)

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Lab-1/Screenshots/Count%20and%20Sum/Lab1TermCountOutDir.JPG)

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Lab-1/Screenshots/Count%20and%20Sum/Lab1TermCountOutputhue.JPG)

**Usecase-3:**

**Hive:**

**Query-1:** **Tiny Super-Hero:Marvel**

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Lab-1/Screenshots/Hive/Tinysuperheroes.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Lab-1/Screenshots/Hive/Tinysuperheroes_op.PNG)

There are 64 tiny super heroes. 

**Query-2:** **Heaviest Super-Hero**

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Lab-1/Screenshots/Hive/heaviest%20superhero.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Lab-1/Screenshots/Hive/heaviest%20superhero_op.PNG)

Heaviest hero is sasquatch  with weight of 900kgs!!


**Query-3:** **Top 10 Super Hero Publishers**

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Lab-1/Screenshots/Hive/toppublisher.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Lab-1/Screenshots/Hive/toppublisher_op.PNG)

Marvel Comics tops the list of top super hero publishers!!


**Query-4:** **Good vs Bad DC Comics comparision**

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Lab-1/Screenshots/Hive/DC_gvsb_ip.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Lab-1/Screenshots/Hive/DC_goodVsbad.PNG)

**Query-5:** **Trending Race**

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Lab-1/Screenshots/Hive/trendingrace_ip.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Lab-1/Screenshots/Hive/trendingrace.PNG)

Human Race tops the trending race super hero list!!.


**Query-6:** **Good Bald Super Heroes**

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Lab-1/Screenshots/Hive/nohair_ip.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Lab-1/Screenshots/Hive/nohair_op.PNG)

Clearly, most Bald super heroes are good :-D !!.


**Query-7:** **White Super Hero**

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Lab-1/Screenshots/Hive/white_ip.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Lab-1/Screenshots/Hive/whitesh.PNG)

**Query-8:** **Male-female Count**

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Lab-1/Screenshots/Hive/malevsfemale_ip.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Lab-1/Screenshots/Hive/malevsfemale.PNG)

Clearly, there are more female super heroes characters to be created by Marvel Comics!!

**Query-9:** **Super Hero Eye Color**

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Lab-1/Screenshots/Hive/eyecol_ip.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Lab-1/Screenshots/Hive/eyecolor_op.PNG)

Most trending eye color is Blue.

**Query-10**: **Average Height and Weight of Super-Hero**

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Lab-1/Screenshots/Hive/avg_ip.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Lab-1/Screenshots/Hive/avg.PNG)

**2. SOLR:**

**Query-1:** **Facet - Gender count**

This query shows the Gender Wise Count.

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Lab-1/Screenshots/SOLR/Facet-male%2Bfemale.PNG)

**Query-2:** **Marvel Comics Female Superheroes**

This query lists all the female marvel comics superheroes.

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Lab-1/Screenshots/SOLR/Marvel%2Bfemale.PNG)

**Query-3:** **Black SuperHeroes count**

This query lists all the black marvel superheroes.

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Lab-1/Screenshots/SOLR/blacksuperheroes.PNG)

**Query-4:** **Height Range of superheroes from 100-200**

This query list all the superheroes with height range from 100 to 200.

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Lab-1/Screenshots/SOLR/height%20range.PNG)

**Query-5:** **DC Comics suoerheroes in Human race**

This query lists all the DC comics superheroes.

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Lab-1/Screenshots/SOLR/human%2BDCComics.PNG)

**Query-6:** **Filter on name:Iron**

This query lists the superheroes with their name containing Iron.

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Lab-1/Screenshots/SOLR/like_iron.PNG)

**Query-7:** **Marvel Comics-female weight in descending order**

This query lists the weights of female superheroes in descending order.

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Lab-1/Screenshots/SOLR/marvel%2Bfemale%2Bweight%2Bdesc.PNG)

**Query-8:** **Marvel Comics-Male weight in descending order**

This query lists the weights of male superheroes in descending order.

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Lab-1/Screenshots/SOLR/marvel%2Bmale%2Bweight%2Bdesc.PNG)

**Query-9:** **Proximity Search-Beetle **

This query gives proximity search for the word beetle with proximity 2.

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Lab-1/Screenshots/SOLR/proximitysearch%2Bbeetle(2ndposition).PNG)

**Query-10:** **Human race with yellow eyecolor**

This query lists the comics human characters with yellow eye color.

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Lab-1/Screenshots/SOLR/yellow%2Bhuman.PNG)

**Configurations**

**Hadoop Configurations**

1.create the project and add the JAR files to it using the following steps:

*create new java project > Add external libraries> usr> lib> hadoop>(All hadoop libraries)

*Add external libraries> usr> lib> hadoop>client>(All hadoop libraries)>finish.

2.Export the project as a jar file using the following steps:

*RightClick on projectName>Export>java>jar file>browse>finish.

**Hive Configurations**

3.Launch Cloudera Manager Express using the command in terminal 
"/sudo/home/cloudera/cloudera-manager --Express --force"

4.Open Cloudera manager from the web browser and start all the services.(Check for the green circles behind all services)

5.start writing HIVE commands.

**SOLR Configurations**

6.To generate a template instance directory, run the following command:

  solrctl instancedir --generate <Directory Location>

7. After you completing the configuration, you can make it available to Solr by running the following command, which 
  uploads the contents of the instance directory to Zoo-Keeper:

solrctl instancedir --create <collection_name>

8.Create a collection using the following command:

$ solrctl collection --create <collection_name>


**Limitations:**

**Hive:**

1. Query Manipulations are not flexible using hive.

2. Nulls and NULL values handling is complicated

**SOLR:**

1. Reconfiguration if the master is lost.

2. Complicated load balance and management.

3. Cloudera Search supports one instance of the Apache Solr service on each host in a cluster. Using multiple Solr instances on a host is not supported.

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

