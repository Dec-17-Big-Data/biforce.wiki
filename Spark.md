![Biforce Brand](https://github.com/revaturelabs/biforce/blob/dev/images/biforce-brand.png)

# What is Spark?
>Apache Spark is a fast and general-purpose cluster computing system. It provides high-level APIs in Java, Scala, Python and R, and an optimized engine that supports general execution graphs. It also supports a rich set of higher-level tools including Spark SQL for SQL and structured data processing, MLlib for machine learning, GraphX for graph processing, and Spark Streaming. 
[Reference: Spark documentation](https://spark.apache.org/docs/latest/index.html)

# Why Spark?
* Speed
     - In-memory processing
* Real-time processing
* Machine Learning Capabilities
* Rich Libraries
     - SparkSQL: Help porting existing data loads into a Spark backend with minimal rewriting of the application stack. Only SQL syntax needed.

# Our Process
1. Load data into OLAP tool
2. Run SQL queries and filters in OLAP to quickly find indicators(Looking for areas where there was a large gap between pass/fail ratio)
3. Translate transformations and SQL code into Spark Application

# Indicators
Indicators represent analysis on a single battery.
>Those who scored similarly(+/- 10) on each of the first 3 test types(Verbal,Exam,Project) tests taken in periods 1, 2, and 3

## Steps to find indicator
1. Filter the sample data to contain only the batteries that passed, failed, or made it to late stage training.
2. Find those that scored similarly to the analyzed battery id (+/-10)
3. Divide the amount of people who scored similarly and failed by all those who scored similarly
4. Return the value as a percentage, as well as the amount of scored similarly and an explanation.
5. Perform a weighted average using all indicator values, to get a final percentage and sample size.


