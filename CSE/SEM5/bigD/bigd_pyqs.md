11/8/24, 12:43 PM 

ESA - DEC 2023 - UE21CS343AB2 (set- 1) 



# **PES University, Bengaluru** 

**(Established under Karnataka Act 16 of 2013)** 

### **END SEMESTER ASSESSMENT (ESA) - DEC 2023** 

### **UE21CS343AB2 - Big Data** 

**Total Marks : 100.0** 

1.a. Consider the vote data that gets collected at every polling booth at the time of general elections in India. The votes are cast through electronic voting machines and through postal ballets across states. Once the voting is done, the process of counting starts. Do you consider this as a Big data? If yes, which of the Big Data characteristic features are applicable here and which are not? Justify your answer. Also quote any example of your choice that satisfies all the characteristics of Big Data. (8.0 Marks) 

(8.0 Marks) 

1.b. For typical Big Data applications which are the critical issues that would result in inaccuracies and how these issues could be fixed? Use any suitable example to illustrate your points. (8.0 Marks) 

1.c. Consider a data file that has the details of customers for an online retail business with a file size of 12GB. With a Hadoop cluster of 5 data nodes, what disk storage would be required to store this file? If this needs to be written to HDFS, what steps are followed by the client. Discuss the process with a neat block diagram. Discuss the roles of secondary name node and stand by name node for this HDFS write operation. (9.0 Marks) 

1/5 

about:blank 

11/8/24, 12:43 PM 

ESA - DEC 2023 - UE21CS343AB2 (set- 1) 

2.a. Map-Reduce Programming paradigm consists of two tasks/functions as Map and Reduce. Considering a job/computation given by user to list the top 5 most frequently used words along with their frequency, explain what part of the task can be modelled as mapper and what part can be modelled as reducer. Make use of a pseudocode to discuss the Map and Reduce functions that you have chosen. At each stage, indicate the keyvalue pairs. (8.0 Marks) 

(8.0 Marks) 

2.b. Compare and contrast features of HIVE and HBase ? Explain with suitable example, the use cases for HIVE and HBase. (8.0 Marks) 

2.c. Consider the graph given as below that represents five webpages and the links suggest the references across these pages. Express the graph as an adjacency matrix and a sparse transition matrix stored on HDFS in CSV format. What is the difference between these representations? If there is a limit that one mapper can process a maximum of 3 webpage links, then how the page rank computation will be carried out? Compute page rank for one iteration using Map Reduce. Show keys of mappers and reducers and how the keys are transferred among mappers and the reducer (Assume a single reducer is used. Assume the initial page rank of all the pages is 1 and this is already available to the mapper.) 



<!-- Start of picture text -->
1<br>3<br>5 4<br><!-- End of picture text -->

(9.0 Marks) 

2/5 

about:blank 

11/8/24, 12:43 PM 

ESA - DEC 2023 - UE21CS343AB2 (set- 1) 

3.a. With the spark job as given below, what will be x and y? What values are computed for x and y? What is the significance of groupBy and collect here? how the computation is carried out in Spark framework? 

x = sc.parallelize(['Akash', 'Farida', 'Anna', 'Shankar']) y = x.groupBy(lambda w: w[0]) y.collect() 

(7.0 Marks) 

3.b. With a neat block diagram, explain the Spark architecture and its components. How the spark job execution is handled by the spark execution engine, illustrate the steps. (6.0 Marks) 

3.c. What are Wide and narrow dependencies with respect to Spark computations? Use a suitable block diagram to illustrate.  Why are they important, illustrate with suitable examples? Which one is the preferred type and why? (6.0 Marks) 

3/5 

about:blank 

11/8/24, 12:43 PM 

ESA - DEC 2023 - UE21CS343AB2 (set- 1) 

3.d. With a neat block diagram explain the working of Kafka architecture. What are topics and partitions in Kafka? How is fault tolerance of partitions achieved? what is the role of leader-follower pairs in Kafka? 

(6.0 Marks) 

4.a. While stream data processing, applying effective filters is an effective way to quickly remove the non-truth data from the incoming stream. Blooms filter is one such effective method. This works in two phases – initiation phase where the filter gets created as an array filled with zero or one values. Verification phase when the incoming data gets verified for true/non-true status. Here it was suggested that Hash functions could be used to classify the input into the two classes and multiple hash functions are effective. 

Consider the three hash functions as given below, H1 – key % 19 H2 – key % 27 H3 – key % 43 

If the streamed data is noticed with the values as seen below, **then fill in the blooms filter values accordingly.** 

**100, 120, 230, 322, 337, 428…** 

Once the blooms filter is ready with these values, fill up the rest of the cells in the array with ZERO. **Then test the following the numbers to classify whether they are known before or not, applying the same filter –** 

**347, 323, 422.** 

(7.0 Marks) 

4/5 

about:blank 

11/8/24, 12:43 PM 

ESA - DEC 2023 - UE21CS343AB2 (set- 1) 

4.b. Consider the two statements as given below, for stream data processing. hashTags is an input data stream here. 

val tagCounts1 = hashTags.window(Minutes (10), Seconds (1)). countByValue () val tagCounts2 = hashTags.countByValueAndWindow(Minutes (10), Seconds (1)) What is your insight on these two statements? Both tagCounts1 and tagCounts2 do they have same value? What is being calculated as tagCounts1 and tagCounts2? 

“For any given stream of data either of the above methods or both, provide real-time processing.” What is your opinion on this statement? Justify. 

(Note: use any example/diagram to justify your point) 

(6.0 Marks) 

4.c. What is the importance of the formula **1- e-mx** , in Flajolet martin algorithm? What can be determined by this? (Hint: Illustrate the three possible cases.) (6.0 Marks) 

4.d. Machine Learning is a compute-intensive operation. There are challenges when the machine learning is to be designed for Big Data. List out these challenges. What are the major stages of ML pipeline when applied to Big Data? (6.0 Marks) 

5/5 

about:blank 

11/8/24, 12:43 PM 

ESA - DEC 2023 - UE21CS343AB2 (set- 2) 



# **PES University, Bengaluru** 

**(Established under Karnataka Act 16 of 2013)** 

### **END SEMESTER ASSESSMENT (ESA) - DEC 2023** 

### **UE21CS343AB2 - Big Data** 

**Total Marks : 100.0** 

1.a. Imagine you are a data analyst working for a multinational e- commerce company. The company is experiencing a significant increase in the volume of customer data from various sources, including online transactions, customer reviews, and social media interactions. Additionally, there is a growing demand for real-time insights to enhance customer experiences and inform marketing strategies. 

1. Define the key characteristics of Big Data (Volume, Velocity, Variety) and explain how each is manifested in the scenario. 

2. Discuss the interrelation between these characteristics in the context of the e-commerce scenario. Provide specific examples to illustrate how the volume, velocity, and variety of data are interconnected. 

~~(~~ 6.0 Marks) 

1.b. Explain the concept of data replication in HDFS. How does HDFS ensure fault tolerance and high availability through replication? Discuss the trade-offs involved in choosing the replication factor. (6.0 Marks) 

1/8 

about:blank 

11/8/24, 12:43 PM 

ESA - DEC 2023 - UE21CS343AB2 (set- 2) 

1.c. Discuss the integration of HDFS with the MapReduce programming model. How does HDFS facilitate data storage and retrieval for MapReduce jobs? Provide a step-by-step explanation of how a typical MapReduce job interacts with HDFS. (8.0 Marks) 

(8.0 Marks) 

1.d. Compare and contrast the YARN CapacityScheduler and FairScheduler. What are the key differences in their approaches to resource allocation and scheduling? 

(5.0 Marks) 

2/8 

about:blank 

11/8/24, 12:43 PM 

ESA - DEC 2023 - UE21CS343AB2 (set- 2) 

2.a. Examine the HIVE architecture diagram shown and describe the core components and interactions within the HIVE ecosystem. 



<!-- Start of picture text -->
Hive Architecture<br>Driver<br>Coordinates Uses SerDe<br>Query Pracessing<br>Hive Command Line Interface JDBC/ODBC Clients Query Compiler SerDe<br>Submits Queries Connects Generates Plan<br>Thrift Server Query Optimizer<br>Processes Provides Services Provides Services Optimizes Plan<br>Hive Services<br>Metastore WebHCat REST API HiveServer2 Execution Engine<br>Stores Metadata Executes Queries Reads/Writes External Data<br>Data Storage<br>Hadoop Distributed File System External Databases<br><!-- End of picture text -->

1. Explain the roles and functions of the major components, including HiveCLI, JDBC/ODBC Clients, Thrift Server, Metastore, and Data Storage (HDFS and External Databases). 

2. Discuss the significance of the Query Processing components, such as Compiler, Optimizer, Executor, and SerDes (Serialization/Deserialization). How do these components collaborate to process and optimize queries in HIVE? 

3. Describe the interactions between the various components, including how clients submit queries, how metadata is managed, and how data is processed and stored within HIVE. 

~~(~~ 7.0 Marks) 

3/8 

about:blank 

11/8/24, 12:43 PM 

ESA - DEC 2023 - UE21CS343AB2 (set- 2) 

2.b. Consider two tables, **"Customers"** and **"Orders"** where the **"Customers"** table contains customer information, and the " **Orders"** table contains order details. You have to perform a **Natural Join** operation based on the common attribute **"CustomerID"** 

a. Explain the input and output of **Mapper 1** in the context of the Natural Join algorithm. What transformations are applied to the data in Mapper 1, and how does it contribute to the join process? 

b. Describe the input and output of **Mapper 2** . What role does Mapper 2 play in the Natural Join algorithm, and how does it prepare the data for the subsequent join operation? 

c. Provide a detailed overview of the input and output of the Reducer. How are records with the same key handled in the Reducer, and what is the final result of the Natural Join operation? 

d. If you were to execute this Natural Join algorithm using Hadoop MapReduce, what would be the purpose of the Shuffle and Sort phase, and how would it impact the data flow between the mappers and the reducer? 

**Explain each step of the process and provide insights into the role of each component (Mapper 1, Mapper 2, and Reducer) in achieving the Natural Join between the "Customers" and "Orders" tables.** 

# **Table: Customers (CustomerID, CustomerName)** 

|**CustomerID CustomerName**<br>1<br>Alice|
|---|
|2<br>Bob|
|3<br>Charlie|
|4<br>David|
|5<br>Eve|



# **Table: Orders (OrderID, CustomerID, OrderDate)** 

|**OrderIDCustomerIDOrderDate**|
|---|
|101<br>2<br>15-01-2023|
|102<br>1<br>16-01-2023|
|103<br>3<br>17-01-2023|
|104<br>2<br>18-01-2023|
|105<br>4<br>19-01-2023|



<u>(8.0 Marks)</u> 

4/8 

about:blank 

11/8/24, 12:43 PM 

ESA - DEC 2023 - UE21CS343AB2 (set- 2) 

2.c. What is "Type Inference" in Scala, and how does it contribute to concise code and improved readability in Scala programs? (5.0 Marks) 

2.d. In Cassandra's architecture, describe the purpose of the "Commit Log" and the "Memtable," and explain how they contribute to data durability and write performance. (5.0 Marks) 

3.a. What is the primary role of the Sliding Window Operator in Spark Streaming, including the significance of the Sliding Interval and Window Length parameters? How does this operator contribute to real-time stream processing. (5.0 Marks) 

5/8 

about:blank 

11/8/24, 12:43 PM 

ESA - DEC 2023 - UE21CS343AB2 (set- 2) 

3.b. Discuss the significance of Transformations in Apache Spark, focusing on their lazy evaluation nature. Consider Transformations, such as flatMap and reduceByKey, and illustrate how they transform data within RDDs. (6.0 Marks) 

(6.0 Marks) 

3.c. In the context of RDD lineage, what is the purpose of a "narrow" transformation, and how does it differ from a "wide" transformation? Tabulate a few a specific example for each type of transformation. 

(6.0 Marks) 



<!-- Start of picture text -->
3.d. In Apache Spark SQL, what is the primary role of the Catalyst<br>Optimizer as illustrated in the figure, and how does it enhance query<br>performance?<br>Logical Physical Code<br>Analysis Optimization Planning Generation<br>SQL Query<br>Selected<br>Unresolved Logical Plan Optimized Physical Physical RDDs<br>Logical Plan Logical Plan Plans Cost Model Plan<br>DataFrame<br>Catalog<br>(8.0 Marks)<br><!-- End of picture text -->

6/8 

about:blank 

11/8/24, 12:43 PM 

ESA - DEC 2023 - UE21CS343AB2 (set- 2) 

4.a. What do the terms "follower" and "leader" in Kafka mean? What is meant by "partition offset"? Can Kafka be used without ZooKeeper? 

(5.0 Marks) 

4.b. Describe the key steps involved in implementing the Flajolet-Martin algorithm. Discuss how the algorithm processes the input data, generates hash values, and uses trailing zeros in the binary representation to estimate the cardinality. (6.0 Marks) 

(6.0 Marks) 

4.c. Describe the Apache Spark MLlib library for machine learning. What are the typical machine learning techniques supported by MLlib, and how can they be employed for the analysis of extensive datasets? (6.0 Marks) 

7/8 

about:blank 

11/8/24, 12:43 PM 

ESA - DEC 2023 - UE21CS343AB2 (set- 2) 

4.d. Explain the concept of the Alternating Least Squares (ALS) algorithm. Discuss how ALS is used for collaborative filtering and recommendation systems by factorizing a user-item matrix into low-rank matrices. 

(8.0 Marks) 

8/8 

about:blank 

3/25/25, 4:27 PM 

ESA - Dec 2024 - UE21CS343AB2 (set- 1) 



# **PES University, Bengaluru** 

**(Established under Karnataka Act 16 of 2013)** 

**END SEMESTER ASSESSMENT (ESA) - Dec 2024** 

**UE21CS343AB2 - Big Data** 

**Total Marks : 100.0** 

1.a. Describe the functionalities of Job tracker and Task tracker (8.0 Marks) 

1.b. What is HDFS – briefly explain any two features of HDFS? Why is the HDFS architecture termed a master-slave architecture – briefly explain the major different components and their functionality? (3+5) (8.0 Marks) 

1.c. What is Apache Sqoop and how does it interact with Hadoop? 

(7.0 Marks) 

1/6 

about:blank 

3/25/25, 4:27 PM 

ESA - Dec 2024 - UE21CS343AB2 (set- 1) 

1.d. What is the significance of the replication factor in HDFS? (2.0 Marks) 

2.a. Explain with neat sketch about the configuration of CLI / WebUI client while interacting with HIVE.  What are the functions of SerDes (Serializer and Deserializer) in HIVE and what kinds of SerDes are supported by HIVE? (6.0 Marks) 

(6.0 Marks) 

2/6 

about:blank 

3/25/25, 4:27 PM 

ESA - Dec 2024 - UE21CS343AB2 (set- 1) 

2.b. Take a look at the directed graph in figure. After running the PageRank algorithm on the directed graph, find the nodes with the lowest and highest rank. Justify your answer 



<!-- Start of picture text -->
1 3<br>2 4<br>(7.0 Marks)<br>2.c. Discuss with a neat sketch HBase and Cassandra data model.<br>(6.0 Marks)<br><!-- End of picture text -->

3/6 

about:blank 

3/25/25, 4:27 PM 

ESA - Dec 2024 - UE21CS343AB2 (set- 1) 

2.d. **Two input files Employee and Dept are given with the following details. Apply  Natural Join algorithm on the given data Table Employee E(Name, age) Gabbar 35 Viru 37 Jai 33 Baldev 44 Basanti 31 Table Dept D(Name, Dept) Gabbar Bandit Viru Hero Jai Hero Baldev Police Basanti Heroine Show the input and output for •mapper1 •mapper2 •reducer** (6.0 Marks) 

3.a. Describe the key features of Apache Spark and how the architecture of Spark makes it possible to execute applications (7.0 Marks) 

3.b. What are your understandings of Spark's DStreams? How does the sliding window operation work? (7.0 Marks) 

4/6 

about:blank 

3/25/25, 4:27 PM 

ESA - Dec 2024 - UE21CS343AB2 (set- 1) 

3.c. What is lazy evaluation in Spark? Explain with an example. (4) Why does Spark opt for this approach? (2) (6.0 Marks) 

(6.0 Marks) 

3.d. What are narrow and wide dependencies and how are they useful in Spark Scheduling? Given the following operations, what type of dependency will they result in? (4+1) 

**- reduceByKey** 

**- map** 

(5.0 Marks) 

4.a. What does follower and leader in Kafka mean? What is meant by partition offset?  Can Kafka be used without ZooKeeper? (5.0 Marks) 

5/6 

about:blank 

3/25/25, 4:27 PM 

ESA - Dec 2024 - UE21CS343AB2 (set- 1) 

4.b. Explain the three essential Kafka components. 

(6.0 Marks) 

4.c. Outline the algorithm used to compute k-means using Map-Reduce. (4) Suggest one optimization to improve the performance of map-reduce.(2) Use the algorithm to compute one iteration of k-means for the following data 

- { 48, 49, 67, 90, 19, 105,130} using 48 and 49 as initial estimates. Assume k = 2. (4) (10.0 Marks) 

4.d. Briefly explain the replication model used in Kafka? 

(4.0 Marks) 

6/6 

about:blank 

11/4/25, 11:36 AM 

ESA - JULY 2025 - UE21CS343AB2 (set- 1) 



# **PES University, Bengaluru** 

**(Established under Karnataka Act 16 of 2013)** 

**END SEMESTER ASSESSMENT (ESA) - JULY 2024-25** 

**UE21CS343AB2 - Big Data** 

**Total Marks : 100.0** 

1.a. **Discuss the main 4 characteristic features of Big Data, with suitable example.** (5.0 Marks) 

1.b. **On a Hadoop cluster how large data could be stored? Illustrate the working of write operation to HDFS with a neat diagram. Discuss the limitations of HDFS in terms of file size and the file access HDFS.** 

(10.0 Marks) 

1.c. **Write a sample map reduce program/pseudocode for word count program. Clearly mention the steps followed by Hadoop while processing this job, from reading input to the final output written.** 

(10.0 Marks) 

1/5 

about:blank 

11/4/25, 11:36 AM 

ESA - JULY 2025 - UE21CS343AB2 (set- 1) 

2.a. **What are the challenges and limitations of Hadoop for page rank computation? How Spark solves this problem.** (5.0 Marks) 

2.b. **How the world wide web (WWW) graph can be represented and stored on any distributed file system like HDFS? Illustrate with example.** (6.0 Marks) 

(6.0 Marks) 

2.c. **With a suitable example explain the matrix vector multiplication through map and reduce tasks. Discuss the input, output of map and reduce functions clearly.** (8.0 Marks) 

(8.0 Marks) 

2/5 

about:blank 

11/4/25, 11:36 AM 

ESA - JULY 2025 - UE21CS343AB2 (set- 1) 

2.d. **Columnar databases are efficient for analytical queries. Discuss in brief the architecture of any columnar database system such as HBase or Cassandra.** (6.0 Marks) 

(6.0 Marks) 

3.a. **What are RDDs and Dataframes? Where are RDDs and Dataframes stored?** 

(5.0 Marks) 

3.b. **Discuss the components of Spark architecture – with reference to master and worker nodes.** (10.0 Marks) 

(10.0 Marks) 

3/5 

about:blank 

11/4/25, 11:36 AM 

ESA - JULY 2025 - UE21CS343AB2 (set- 1) 

3.c. **What is the effect of wide and narrow dependencies for the overall complexity of the computations? Illustrate with a suitable example.** (6.0 Marks) 

(6.0 Marks) 

3.d. **How is the computational complexity of Big Data algorithms estimated? Justify the two major parts of this estimation.** (4.0 Marks) 

4.a. **With reference to streaming data analytics what is a sliding window operation? How be this operation made efficient with reference to computations?** 

(7.0 Marks) 

4/5 

about:blank 

11/4/25, 11:36 AM 

ESA - JULY 2025 - UE21CS343AB2 (set- 1) 

4.b. **With a neat block diagram discuss the distributed messaging platform such as Kafka. Discuss the role of topics, broker, partitions, producer and consumer in the architecture. How fault tolerance is achieved in this system to ensure the message delivery.** (10.0 Marks) 

4.c. **Discuss the filter operation with an example of spam, non-spam classification with bloom filters. What are the challenges in bloom filter implementation? How this is addressed?** (8.0 Marks) 

(8.0 Marks) 

5/5 

about:blank 



## **PES University, Bengaluru** 

**(Established under Karnataka Act 16 of 2013)** 

#### **END SEMESTER ASSESSMENT (ESA) - Jan - May 2024** 

**UE21CS343AB2 - Big Data** 

**Total Marks : 100.0** 

1.a. How do we identify for a given application, whether to use big data approach or not? Consider an application for Disaster management system. Forest fires are one such critical example. To understand the damage caused by and the spread of forest fire, geographical data captured by Earth observation satellites in terms of aerial images, map data in different formats, sensor data for air quality measures, temperature, humidity etc. would be used. These data were to be processed for weather forecasting, planning and other such applications. Which of the Big Data characteristics are present in this scenario? Justify your choice with appropriate reasons. (10.0 Marks) 

(10.0 Marks) 

1.b. Consider a data file that has the sales details of customers for “bigbasket” an online retail business with a file size of 10GB. With a Hadoop cluster of 4 data nodes, what disk storage would be required to store this file? If this needs to be written to HDFS, what steps are followed by the client. Discuss the process with a neat block diagram. How the fault tolerance for Name node is achieved in Hadoop? How the overheads of write operations are managed with reference to the abovementioned fault tolerance? (10.0 Marks) 

1.c. With reference to Map Reduce programming, discuss the map and reduce functions, considering any suitable example (5.0 Marks) 

2.a. With reference to the data types as structured and unstructured, discuss the suitable data storage technologies. Compare and contrast the features as applicable to the data access requirements. Use at least any 3 such technologies. In which of these example technologies, Map Reduce is taken as the execution methodology? (10.0 Marks) 

2.b. Which is the algorithm that is applied to order the webpage/website links according to the relevance of the contents/keywords? How is this algorithm implemented as part of Big data technologies? Is this a one step computation done only once or not? If not, share the details of this computation. Consider any suitable example to explain the method. (10.0 Marks) 

2.c. Considreing YARN architecture, discuss the role of resource manager, node manager and Application master. (5.0 Marks) 

3.a. Considering any Spark job submitted for execution to a spark cluster, discuss the important components of the cluster and their roles and responsibilities. You can use a suitable block diagram for explanation. (Hint: Discuss the DAG as part of the execution sequence) (10.0 Marks) 

3.b. With suitable examples – explain RDD, Dataframes, transformation, actions. What is the significance of narrow and wide dependencies in Spark? (10.0 Marks) 

3.c. Spark framework is written in scala language. Discuss any 5 features of Scala that assist in the key characteristics of Spark (5.0 Marks) 

(5.0 Marks) 



<!-- Start of picture text -->
-Server1- -Server2-<br>P0 P1P2<br>4.a.<br>C1 C2 C3 C4 C5 C6<br>LConsumer Group A- -Consumer Group B-<br><!-- End of picture text -->

Observe the above diagram. Suggest what concept and tool relates to the abovementioned components of servers, consumers, and P0 to P3. Bring out the working of these modules. Discuss fault tolerance and load balancing in this architecture. (10.0 Marks) 

(10.0 Marks) 

4.b. Blooms filter is used for what purpose in Big data? What is the limitation as seen in the classical blooms filter and how these limitations are resolved for Big data? 

Any example use cases for blooms filter working to be worked out. 

(10.0 Marks) 

4.c. Explain the clustering algorithm as key-value pairs for Big data computations assuming any value for K. Here Number of mappers and reducers are they based on the value of K or not? If not, what is decided by K? (5.0 Marks) 

3/18/26, 9:40 AM 

ESA - MAY 2025 - UE21CS343AB2 (set- 1) 



# **PES University, Bengaluru** 

**(Established under Karnataka Act 16 of 2013)** 

**END SEMESTER ASSESSMENT (ESA) - MAY 2025** 

**UE21CS343AB2 - Big Data** 

**Total Marks : 100.0** 

1.a. What is HDFS – briefly explain any two features of HDFS? Why is the HDFS architecture termed a master-slave architecture – briefly explain the major different components and their functionality? Discuss the motivation behind this architectural organization? (3+5+2) (10.0 Marks) 

1.b. In a MapReduce job, combiners are used to optimize the processing performance. What is the role of a combiner in MapReduce, and how does it differ from a reducer? A developer decides to skip the reducer altogether and rely solely on the combiner for final aggregation. Is this a valid approach? Explain with justification. (4.0 Marks) 

1.c. What are the characteristics of big data? 

(4.0 Marks) 

1/5 

about:blank 

3/18/26, 9:40 AM 

ESA - MAY 2025 - UE21CS343AB2 (set- 1) 

1.d. What is Hadoop Ecosystem? Discuss various components of Hadoop Ecosystem. (Any Five) (7.0 Marks) 

2.a. Write down the adjacency matrix and transition matrix(columns as source and rows as destination) of the following directed graph and compute page rank using Map Reduce for 1 iteration assuming that initial page ranks of each node is ¼.  Please use the format shown below to show the working of the Map reduce program. Assume that the transition matrix is stored on HDFS in two blocks – columns 1 and 2 are stored on Node 1 and columns 3 and 4 on Node 2 (10.0 Marks) 0 

2.b. **Explain Natural join on two tables R & S using map reduce with a neat sketch. (2+2) Given the following input for two files (6 Marks) Table Employee E(Name, age)** 

•Gabbar 35 

•Viru 37 

•Jai 33 

•Baldev 44 

•Basanti 31 **Table Dept D(Name, Dept)** 

•Gabbar Bandit 

•Viru Hero 

•Jai Hero 

•Baldev Police 

•Basanti Heroine Show the output of Mapper1, Mapper2 and  input, output of reducer using natural join. (10.0 Marks) 

(10.0 Marks) 

2/5 

about:blank 

3/18/26, 9:40 AM 

ESA - MAY 2025 - UE21CS343AB2 (set- 1) 

(5.0 Marks) 

2.c. Discuss in detail HBase Data model. 

3.a. Which of the following statements is true/false about Apache Spark? Mark out solution as <subpart#, T/F> 

- 1)     Spark RDDs are stored in disk between transformations 

- 2)     reduceByKey is a transformation 

- 3)     RDDs are stored in the memory of spark workers 

- 4)     Spark workers wait for a threshold number of transformations before executing them in Lazy execution 

- 5)     RDDs are useful for storing lineage information 

- 6)     Spark is faster than Hadoop as it performs its operations in memory. 

   - (6.0 Marks) 

# <u>3.b.</u> 

What are narrow and wide dependencies and how are they useful in Spark Scheduling? Given the following operations, what type of <u>dependency will they result in? (4+4)</u> 

(8.0 Marks) 

3/5 

about:blank 

3/18/26, 9:40 AM 

ESA - MAY 2025 - UE21CS343AB2 (set- 1) 

3.c. Given the sequence of hashes of items in a stream as follows – 0x32, 0x44, 0x1e, 0x40, 0x38, 

use the Flajolet Martin algorithm to estimate the total numbers of unique elements in the stream. 

Comment on the accuracy of the estimate as why it is or it is not accurate. 

(5.0 Marks) 

3.d. What is lazy evaluation in Spark? Explain with an example. (4) Why does Spark opt for this approach? (2) (6.0 Marks) 

(6.0 Marks) 

4.a. What are topics and partitions in Apache Kafka? In Kafka, partitions are replicated for fault tolerance. Briefly explain the replication model used in Kafka? (4+4) (8.0 Marks) 

(8.0 Marks) 

4/5 

about:blank 

3/18/26, 9:40 AM 

ESA - MAY 2025 - UE21CS343AB2 (set- 1) 

4.b. Outline the algorithm used to compute k-means using Map-Reduce. (4) Suggest one optimization to improve the performance of map-reduce. (2) Use the algorithm to compute one iteration of k-means for the following data { 48, 49, 67, 90, 19, 105,130} using 48 and 49 as initial estimates. Assume k = 2. (4) (10.0 Marks) 

(10.0 Marks) 

4.c. Explain the 3 essential components of Kafka with a neat diagram. 

(7.0 Marks) 

5/5 

about:blank 

3/25/25, 4:05 PM 

ESA - Dec 2024 - UE22CS343AB2 (set- 1) 



# **PES University, Bengaluru** 

**(Established under Karnataka Act 16 of 2013)** 

### **END SEMESTER ASSESSMENT (ESA) - Dec 2024** 

**UE22CS343AB2 - Big Data** 

**Total Marks : 100.0** 

1.a. General elections were held in India from April 2024 to June 2024. After all the phases were completed, every news agency came up with the election trends and detailed analysis with exit polls. The analysis was based on variety of information and data such as historical data, sample views from voters, social media posts and trends, online opinions etc. Suggest which of the big data characteristics are present in these scenarios and justify your answer with appropriate reasons/examples. **(4** ) All this relevant data used for analysis, should it be uploaded to HDFS? Justify your answer with valid reasons. **(3)** (7.0 Marks) 

1.b. With a neat block diagram explain the steps involved in a file read operation to read a file from HDFS **(2+2)** .  Write HDFS commands for the following operations. **(2)** 

1. Write a file named movie.csv into HDFS. 

2. Display the contents of file ratings.csv from HDFS to the output screen. 

(6.0 Marks) 

1.c. What component in the Hadoop ecosystem enables the users to write scripts rather than Map Reduce programs. **(1)** What are the advantages of these scripts over Map Reduce. **(3)** In YARN architecture which component monitors and keeps track of client jobs. **(1)** List the responsibility of this component. **(1)** (6.0 Marks) 

1/6 

about:blank 

3/25/25, 4:05 PM 

ESA - Dec 2024 - UE22CS343AB2 (set- 1) 

1.d. With appropriate pseudocode **illustrate** the simple word count example as a Map **(2)** Reduce **(1)** job. Clearly indicate what are the key value pairs **(2)** in each step of the Map Reduce job **.** state the input format of the reducer and how it is achieved **(1).** (6.0 Marks) 

2.a.  What kind of representation is used to store the world wide web as a graph in Big Data perspective? **(2)** Illustrate this with a suitable example. **(2)** (hint: this method makes efficient use of storage space and memory.) While this large graph data is stored on HDFS, while computing page rank the corresponding vector data is stored in memory. If the vector data is very large and would not fit into memory, then what possible solution is available? **(1+2)** (7.0 Marks) 

2/6 

about:blank 

3/25/25, 4:05 PM 

ESA - Dec 2024 - UE22CS343AB2 (set- 1) 

2.b. Consider the voting information data as a csv file with the following fields, 

# **Voting  Information** 

1. **Voter ID** : Unique identifier for each voter (e.g., numeric or alphanumeric). 

2. **Name** : Full name of the voter. 

3. **Date of Birth** : Voter’s date of birth. 

4. **Gender** : Gender of the voter. 

5. **Address** : Voter’s residential address. 

6. **Constituency** : Electoral constituency of the voter. 

7. **Election ID** : Unique identifier for the election (e.g., year, region, type of election). 

8. **Polling Station ID** : Identifier for the polling station. 

9. **Candidate ID** : Unique identifier for the candidate the vote is cast for. 

10. **Party Name** : Name of the candidate’s party. 

11. **Vote Timestamp** : Date and time the vote was cast. 

12. **Machine ID** : Identifier for the EVM used to cast the vote. 

Please note that any constituency may have multiple polling stations, and any polling station may have multiple EVMs depending on the number of voters and other demographic factors. 

For the following queries identify appropriate relational operators **(2)** (that would be implemented as Map Reduce computations) and indicate the key value pairs and solution logic as Map and reduce tasks. **(2+2)** 

   1. List details for all female voters in Bangalore rural constituency who voted for “Sunflower” party, for the election ID GE2024. 

   2. Display the party name and the corresponding number of votes the party received. (Ignore the election ID for this query.) 

- ( **(Please note that if SQL queries etc. are written – then No Marks would be awarded.)** (6.0 Marks) 

2.c. List any two use cases for which HBase is preferred **(2)** . With a neat block diagram discuss the different components of HBase architecture. **(2+2)** (6.0 Marks) 

(6.0 Marks) 

3/6 

about:blank 

3/25/25, 4:05 PM 

ESA - Dec 2024 - UE22CS343AB2 (set- 1) 

2.d. Identify the most influential candidates based on endorsements and social connections, helping campaign strategists prioritize alliances or messaging. **Scenario for this problem can be considered as below:** 

- **Candidates** : Each candidate is a "node" in the graph. 

- **Endorsements** : Directed edges represent endorsements or public support. For instance, if Candidate A endorses Candidate B, an edge points from A to B. 

**Voter Impact** : Candidates endorsed by highly influential figures (e.g., prominent politicians, community leaders) are likely to gain more trust or votes. 

|**CandidateEndorsed Candidate**|
|---|
|C1<br>C2|
|C1<br>C3|
|C2<br>C4|
|C3<br>C4|
|C4<br>C5|
|C5<br>C2|



Considering the above requirement, what algorithm would you apply to understand the candidate influences? **(1)** Construct a directed graph with the above given data. **(1)** Assuming the initial influence for each candidate as 0.2, compute the influence values for two iterations. **(2)** Write the steps of the computation clearly to indicate iteration 1 and 2. What can be inferred from these sets of influence values? **(2)** (6.0 Marks) 

3.a.  Discuss the spark architecture with a suitable and neat block diagram **(3)** . Explain the internals of spark job execution emphasizing on the different components involved in this process **(4).** What is the significance of lazy evaluation in the spark job execution? **(2)** (9.0 Marks) 

4/6 

about:blank 

3/25/25, 4:05 PM 

ESA - Dec 2024 - UE22CS343AB2 (set- 1) 

3.b. Given the following spark statements, indicate what are x and y? **(1)** what are the values of x and y, when these values will be computed and displayed for user? **(3)** What is required to be added as third statement if want to print the count of elements in y? **(2)** 

x = sc.parallelize([1,2,3]) 

y = x.filter(lambda x: x%2 == 0) 

Will this computation in Spark be computed within a single stage? **(1)** When there is a different stage initiated in a given spark job? **(1)** 

(8.0 Marks) 

3.c. What are the use cases/applications of Bloom’s filters and Flajolet martin algorithm in case of Big Data? **(2)** . Illustrate the working of bloom’s filter and flajolet martin algorithm with appropriate examples. **(3+2).** What is common in both these methods? **(1)** (8.0 Marks) 

4.a. Consider the two statements as given below, for stream data processing. stocksales is an input data stream here. 

val Counts1 = stocksales.window(Minutes (10), Seconds (1)). countByValue () val Counts2 = stocksales.countByValueAndWindow(Minutes (10), Seconds (1)) 

What is your insight on these two statements? **(2+2)** Both Counts1 and Counts2 do they have same value? **(1)** “For any given stream of data either of the above methods or both, provide real-time processing.” What is your opinion on this statement? Justify. **(2)** What are Dstreams and how are they different than RDD? **(2)** 

<u>(9.0 Marks)</u> 

5/6 

about:blank 

3/25/25, 4:05 PM 

ESA - Dec 2024 - UE22CS343AB2 (set- 1) 

4.b. With a neat block diagram explain the Kafka architecture. **( 2+2)** What are topics and partitions in Kafka? **(2)** How is fault tolerance of partitions achieved? **(2)** (8.0 Marks) 

# 4.c. Given the following points 

20, 30, 99, 102, 

53, 9, 11, 54 

Partition them into two clusters using **k-means** assuming initial centroids are 20, 30. Assume that each row of numbers is on a different machine. Show what the keys and values are for one iteration of k-means implemented as map **(4)** and reduce **.(2).** How many reducer(s) would be initiated for this? justify **(2)** (8.0 Marks) 

6/6 

about:blank 

3/18/26, 3:42 PM 

ESA - DEC - 2025 - UE22CS343AB2/UE21CS343AB2 (set- 1) 



# **PES University, Bengaluru** 

**(Established under Karnataka Act 16 of 2013)** 



<!-- Start of picture text -->
END SEMESTER ASSESSMENT (ESA) - DEC 2025<br>UE22CS343AB2 - Big Data<br>Total Marks : 100.0<br>1.a. Explain the 4 Vs of BigData. (5.0 Marks)<br>1.b. Explain the process of Map Reduce. Take two lists and show the word<br>count calculation with Map Reduce.  (10.0 Marks)<br><!-- End of picture text -->

1.c. Explain the working of YARN with a neat diagram. (10.0 Marks) 

1/4 

about:blank 

3/18/26, 3:42 PM 

ESA - DEC - 2025 - UE22CS343AB2/UE21CS343AB2 (set- 1) 

2.a. With a neat diagram explain the architecture of HBase. 

(5.0 Marks) 

2.b. Show the workign of MR algorithm for the Matrix Multiplication of the following, 



<!-- Start of picture text -->
Matrix Vector<br>0 1<br>1 0 0 1<br>01 0 1 00 4 2<br><!-- End of picture text -->

Coloumns 0 and 1 will be in one node. Coloumns 2 and 3 will be in another node. 

Show the Input, Output of both the Mappers and Reducer. (10.0 Marks) 

2.c. Explain Union Algorithm using the Mapper and Reducer. Solve the following, 

**Given the following input for two files** O **File 1 A B C D** O **File 2 A E F C** 

**Show (for the Union algorithm)** O **Input and output of mapper 1** O **Input and output of mapper 2 Input and output of reducer** 

~~(~~ 10.0 Marks) 

2/4 

about:blank 

3/18/26, 3:42 PM 

3/18/26, 3:42 PM ESA - DEC - 2025 - UE22CS343AB2/UE21CS343AB2 (set- 1) 3.a. Explain the two types of operation on RDD with examples. (5.0 Marks) 

3.b. Explain the Spark Architecture in detail with a neat diagram. 

(10.0 Marks) 

3.c. Explain in detail the architecture of PySpark with a neat diagram. 

(10.0 Marks) 

3/4 

about:blank 

3/18/26, 3:42 PM 

ESA - DEC - 2025 - UE22CS343AB2/UE21CS343AB2 (set- 1) 

4.a. Explain the  Topic Based routing in KAFKA with examples. 

(5.0 Marks) 

4.b. Explain the working of General Bloom Filter with an example. 

(10.0 Marks) 

4.c. **Given the following points 20, 30, 99, 102, 53, 9, 11, 54** 

**Partition them into two clusters using k-means assuming initial centroids are 20, 30. Assume that each row of numbers is on a different machine** . **Show what the keys and values are for one iteration of k-means** 

(10.0 Marks) 

4/4 

about:blank 

