![Biforce Brand](https://github.com/revaturelabs/biforce/blob/dev/images/biforce-brand.png)
## Goals
### Main
* Retrieve and transform data from Caliber for Spark analytics and OLAP
* Retrieve and transform data from Caliber for storage in data warehouse
### Iteration
* Implement warehousing process
* Implement incremental importing
* Implement Hive instead of MySQL database as ODS for transformation of Spark input data

## Implementation
For clarification on any topic, please visit [The Apache Sqoop User Guide](https://sqoop.apache.org/docs/1.4.1-incubating/SqoopUserGuide.html).
### Incremental Imports
In order to achieve incremental importing, Sqoop jobs were saved onto a metastore. We used a postgreSQL EC2 instance from AWS as a remote metastore, which allowed for testing creation, deletion, and execution of saved jobs from different machines.

> **WARNING:** The Sqoop metastore currently does not allow for concurrent writing, which means that creation or execution of saved Sqoop jobs will result in failure. Keep this in mind when testing from multiple machines or when creating Oozie workflows that run actions in parallel.

> **Known Issue:** The current iteration of incremental impport only uses the `append` mode of the `--incremental` flag. This means that the jobs only retrieve new entries from Caliber, not any updated ones (for example, when a trainee status changes).

### OLAP vs Warehouse
OLAP refers to data being used for the Spark job, which is what is used in reports. Warehouse refers to data that will be transferred directly into the data warehouse from Caliber.

The schema being used in transforming data for Spark Analytics (OLAP) was the same as Caliber, but the introduction of the data warehouse required that we follow its different schema as well. In order to do this, two groups of Sqoop import jobs were created: OLAP and Warehouse.

> **WARNING:** The Sqoop import jobs require that a password alias titled `caliber.password.alias` be created inside `/user/root/caliber.password.jceks` in HDFS.

#### OLAP ETL
This process was changed from the previous iteration to use Hive instead of a MySQL database to transform data.

Pros
* Reduces the number of steps to load and transform data
* Automatic schema creation

Cons
* Uses MapReduce when performing transformation (which can be useful if dealing with large amounts of data)


#### Warehouse ETL








## Responsibilities

The ETL responsibilities consisted of two major processes. The first process is extract specific data from Caliber, preform simple transformations, and load a single table to HDFS for the Spark team. The second process is to extract all the data from Caliber and load it straight into the S3 bucket which will get transferred to RedShift. 

Process 1:
Sqoop importing tables from Caliber Database into Hive filtering only specific columns for the Spark Team. Performing a complex query on the data to join the results into one usable table for the Spark team. Then using a Hive action to export the final table back in HDFS. This entire process also needed to be automated in Oozie. The process is as follows:

1. Create a database and table in Hive to hold the data.
2. Import data from Caliber.
3. Join data from Caliber into a single table.
4. Export final table to HDFS.

Process 2:
Scoop importing all tables from Caliber into the designates S3 bucket. Exporting this information to RedShift for the OLAP team. The process is as follows:
***