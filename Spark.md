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

# Logistic regression model
[Logistic regression](http://vassarstats.net/logreg1.html)
1. Available data (With a status of 0 for 'Dropped' or 1 for 'Employed') was first split into 10 buckets.
2. A percentage chance of being dropped was found for each bucket.
3. 

## Applying the model
1. In order to make use of RDD methods, the following approach was used.
Given:
* Three independent drop chances, T1, T2, T3 and three coefficients of determination (r^2), ie r1, r2, r3.
* A battery can have multiple tests of any given type, ie T1_a, T1_b, T1_c, T2_a, T2_b...
* We want to weight each test by its r^2 value in the following form, where rs = r1+r1+r2+r3:
* Resultant_drop_chance = T1_a*r1/rs + T1_a*r1/rs + T2*r2/rs + T3*r3/rs
Solution:
* Multiply each test by its associated r^2
* Sum up these products with reduceBy
* Sum up the individual r^2's
* Divide the total by rs to get something like (T1_a*r1 + T1_a*r1 + T2*r2 + T3*r3)/rs for each battery.

## Control
