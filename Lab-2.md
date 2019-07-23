**Lab Assignment:** 2

**Team ID:** 10

**Team Members:**

1. Rahul Dhamerla - 7

2. Kruthika Basvankote Channappa - 1

3. Venkata Sai Kumar Seelapureddy - 27

**Assignment:**

•	**Facebook-Mutual Friend:** Implement Map Reduce algorithm for finding Facebook common friends problem and run the Map Reduce job on Apache Spark. Write a report including your algorithm and result screenshots..

•	**Spark Data Frames**: 

a.Create  a  Spark  DataFrame  using  one  of  datasetsandtry  to  use  all  different StructType.

b.Perform   10   intuitive   questions   in   Dataset   (e.g.:   pattern   recognition,   topic discussion, most important terms, etc.). Use your innovation to think out of box. 

c.Perform any 5 queries in Spark RDD’s and Spark Data Frames. Compare the results

•	**Spark Streaming Task:** Perform Word-Count on Twitter Streaming Data using Spark.

•       **Spark Graphx Task:** Perform the following tasks by choosing one of the datasets provided.

a.Perform Page Rank

b.State importance of using graphx on the chosen dataset

**Youtube Link:** 

[https://www.youtube.com/watch?v=GgFkjj2rYb4](link-1)

[https://www.youtube.com/watch?v=dJc5ZvoygdU](link-2)


**Approaches/Methods:**

**Task-1:**

**Approach:** First, take the input as discussed in the use case as "A -> B C D, B -> A C D E, C -> A B D E, D -> A B C E, E -> B C D" Then in map phase find the mutual friends of two people. Group them based on the mutual pair key and finally reduce them to get the mutual friends list.

Create a mapper class as shown in the code snippet below. Each line of the input file is split based on "". Then its length is computed = 2, where the first part is source or base user and the rest of the split is considered as list of friends of the user. Then the keys are prepared as (A,B) or (B,A) based on the integer values of A & B in the input.

Create a reducer class where the data is grouped based on the key values (A,B) or (B,C) and their list of friends as produced. Then finally reduced to find the mutual friends of (A,B).

A main method which acts as a driver to set mapper and reducer class which takes the input and produces the output.

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Module2/Lab-2/Screenshots/task-1/lab21CommonFriendsCode.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Module2/Lab-2/Screenshots/task-1/lab21CommonFriendsoutput.PNG)

**Task-2:**

**Approach:** We have considered fifa dataset and performed certain operation and queries on RDD and DataFrame and compared the results.

Initially, We load the fifa WorldCupMatches.csv and find the details regarding attendance, summary, semi-final games, 2014 worldcup.

We perform similar queries on both of them to find the query and syntax complexity. Also we write sql queries on the spark DataFrame to get the same results.

**Steps followed:**

1.Creating data frame

2.Changing StructType

3.Performing filter,groupby,crosstab,dropna etc

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Module2/Lab-2/Screenshots/task-2/1.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Module2/Lab-2/Screenshots/task-2/2.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Module2/Lab-2/Screenshots/task-2/3.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Module2/Lab-2/Screenshots/task-2/4.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Module2/Lab-2/Screenshots/task-2/5.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Module2/Lab-2/Screenshots/task-2/6.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Module2/Lab-2/Screenshots/task-2/7.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Module2/Lab-2/Screenshots/task-2/8.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Module2/Lab-2/Screenshots/task-2/9.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Module2/Lab-2/Screenshots/task-2/10.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Module2/Lab-2/Screenshots/task-2/11.PNG)

**1. Find the host country and the top 10 highest no. of total goals scored**

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Module2/Lab-2/Screenshots/task-2/12.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Module2/Lab-2/Screenshots/task-2/13.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Module2/Lab-2/Screenshots/task-2/14.PNG)

**2. Find the year where hosting country = winning country**

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Module2/Lab-2/Screenshots/task-2/15.PNG)

**3. Find the world cup matches details for the years ending in Zero**

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Module2/Lab-2/Screenshots/task-2/16.PNG)

**4. Find the statistics of world cup 2014**

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Module2/Lab-2/Screenshots/task-2/17.PNG)

**5. Find the years, details in which maximun(64) no. of matches were played**

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Module2/Lab-2/Screenshots/task-2/18.PNG)

**Task-3:**

**Approach:** We create a streaming context on a host and bind it to an available port and send the streaming context on it. Once the receiver starts listening to the same port, then the data is sent across. On this data we perform the word count to get the results.

Binding a stream using " s.bind((host, port))". Establish the connection "c, addr = s.accept() ". Now send the data as in "sendData(c)".

Inside on_Data() : separate the twitter text and encode them before sending - self.client_socket.send(msg['text'].encode('utf-8'))

**Twitter Streaming Class:**

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Module2/Lab-2/Screenshots/task-3/lab22TwitterStreamingCode1.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Module2/Lab-2/Screenshots/task-3/lab22TwitterStreamingCode2.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Module2/Lab-2/Screenshots/task-3/lab22TwitterStreamingoutput.PNG)


**Listening Class and WordCount:**

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Module2/Lab-2/Screenshots/task-3/lab22WordCountCode.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Module2/Lab-2/Screenshots/task-3/lab22WordCount.PNG)

Set the authentication credentials given below

1. consumer_key
2. consumer_secret
3. access_token
4. access_secret

auth = OAuthHandler(consumer_key, consumer_secret) auth.set_access_token(access_token, access_secret)

in send_data() : type the below code to get twitter streams. I have filtered the tweets based on 'fifa' auth = OAuthHandler(consumer_key, consumer_secret) auth.set_access_token(access_token, access_secret).

**Task-4:**

Select the appropriate columns and create vertices and edges with id and source, destination respectively. Create the Graph using those vertices and edges. Apply PageRank on both vertices and edges separately.

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Module2/Lab-2/Screenshots/task-4/1.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Module2/Lab-2/Screenshots/task-4/2.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Module2/Lab-2/Screenshots/task-4/3.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Big-Data-Programming/master/Module2/Lab-2/Screenshots/task-4/4.PNG)

**Configurations**

1. Install spark locally from the link : http://spark.apache.org/downloads.html

2. Download the winutils.exe file

3. Set path in the environment variables.

**Spark DataFrames:**

1. Download pycharm IDE and install all necessary packages like pyspark,numpy and pandas.

**Spark Streaming:**

Go https://joncraton.org/files/nc111nt.zip

• Unzip the files and use nc as password

• Go to environment variables

• Select Path and Add new path as you location to netcat folder.

• Open command line

• Type nc to check either netcat is working or not

**Spark GraphX:**

1. Download the jar file and place it in the project directory from the link: https://spark-packages.org/package/graphframes/graphframes

2. Update the same version in the build.sbt file

**Limitations:**

**Apache Spark:**

1. No support for real-time processing

2. Problem with small file, no dedicated File management system, Expensive.

**Spark DataFrames:**

1. The compiler is not able to catch errors as the code refers to data attribute names. Errors are detected during the run time after the creation of query plans.

2. It works better with Scala and very limited with Java.

**Spark Streaming** 

1. No Support for Real-time Processing

2. Problem arises with Small Files

3. Expensive

4. Latency

5. Manual Optimization

**Spark GraphX:**

1. Apache Spark GraphX is based on Spark’s RDD’s. RDDs are immutable.

2. Apache Spark GraphX is ment to execute graph statistical functions such as PageRank. It is not ment to store and query information such as names and addresses.

3. It doesn't support interactive web based user interface

**Contributions:** 

For the Lab Assignment-2, we 3 collaborated to complete 4 tasks. Initially for task-1, the logic implementation was done and it was divided among 2 people i.e; (Sai Kumar, Kruthika Channappa).

For task-2, Rahul Dhamerla worked on creation dataframes and implementation of queries. kruthika Channappa(30%) helped in writing queries on Spark RDD's.

For task-3,streaming and wordCount implementation was done by Rahul Dhamerla and Sai Kumar.

For task-4, by using Nashville-meetup dataset we have performed Page rank and showed the importance of using GraphX. This task was completed by Sai Kumar and Kruthika.

All 3 of us collaborated to complete the documentation.

**References**

1. https://spark.apache.org/docs/latest/graphx-programming-guide.html

2. https://www.edureka.co/blog/spark-graphx/

3. https://spark.apache.org/documentation.html

4. https://www.tutorialspoint.com/spark_sql/spark_sql_dataframes.html

5. https://github.com/rsanchez-wsu/jfiles/wiki/Windows-10-Telnet-&-NetCat

6. https://spark.apache.org/docs/2.2.0/streaming-programming-guide.html#overview


