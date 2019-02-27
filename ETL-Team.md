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
For the purpose of this page, OLAP refers to data being used for the Spark job, which is what is used in reports. Warehouse refers to data that will be transferred directly into the data warehouse from Caliber.

The schema being used in transforming data for Spark Analytics (OLAP) was the same as Caliber, but the introduction of the data warehouse required that we follow its different schema as well. In order to do this, two groups of Sqoop import jobs were created: OLAP and Warehouse.

> **WARNING:** The Sqoop import jobs require that a password alias titled `caliber.password.alias` be created inside `/user/root/caliber.password.jceks` in HDFS.

#### OLAP ETL
This process was changed from the previous iteration to use Hive instead of a MySQL database to transform data.

Pros
* Reduces the number of steps to load and transform data
* Automatic schema creation

Cons
* Uses MapReduce when performing transformation (which can be useful if dealing with large amounts of data)

> **Procedure**
> 1. Create database and Spark table in Hive using commands: 
> 	```SQL
>     CREATE DATABASE IF NOT EXISTS BIFORCE_STAGING;
>     USE BIFORCE_STAGING;
> 	CREATE TABLE IF NOT EXISTS SPARK_DATA (ROWNUM INT, TEST_TYPE INT, RAW_SCORE DECIMAL(3, 0), SCORE DECIMAL(5, 2), TEST_PERIOD INT, TEST_CATEGORY INT, TRAINER_ID INT, BATCH_ID INT, GROUP_TYPE STRING, BATTERY_ID INT, BATTERY_STATUS INT);
> 	```
> 2.  Create encrypted password to connect to Caliber. You will be prompted to enter the password when you run the below command: 
> 	```
> 	hadoop credential create caliber.password.alias -provider jceks://hdfs/user/root/caliber.password.jceks
> 	```
> 3. Run sqoop jobs on local terminal to import selected Caliber tables into Hive. The connection, username, and password may vary.
> 	```
> 	sqoop import -Dhadoop.security.credential.provider.path=jceks://hdfs/user/root/caliber.password.jceks --connect jdbc:oracle:thin:@caliber-snap.cgbbs6xdwjwh.us-west-2.rds.amazonaws.com:1521/orcl --username caliber --password-alias caliber.password.alias --table CALIBER_TRAINEE --hive-import --hive-table biforce_staging.caliber_trainee --hive-drop-import-delims
> 	sqoop import -Dhadoop.security.credential.provider.path=jceks://hdfs/user/root/caliber.password.jceks --connect jdbc:oracle:thin:@caliber-snap.cgbbs6xdwjwh.us-west-2.rds.amazonaws.com:1521/orcl --username caliber --password-alias caliber.password.alias --table CALIBER_TRAINER --hive-import --hive-table biforce_staging.caliber_trainer --hive-drop-import-delims
> 	sqoop import -Dhadoop.security.credential.provider.path=jceks://hdfs/user/root/caliber.password.jceks --connect jdbc:oracle:thin:@caliber-snap.cgbbs6xdwjwh.us-west-2.rds.amazonaws.com:1521/orcl --username caliber --password-alias caliber.password.alias --table CALIBER_BATCH --hive-import --hive-table biforce_staging.caliber_batch --hive-drop-import-delims
> 	sqoop import -Dhadoop.security.credential.provider.path=jceks://hdfs/user/root/caliber.password.jceks --connect jdbc:oracle:thin:@caliber-snap.cgbbs6xdwjwh.us-west-2.rds.amazonaws.com:1521/orcl --username caliber --password-alias caliber.password.alias --table CALIBER_NOTE --hive-import --hive-table biforce_staging.caliber_note --hive-drop-import-delims
> 	sqoop import -Dhadoop.security.credential.provider.path=jceks://hdfs/user/root/caliber.password.jceks --connect jdbc:oracle:thin:@caliber-snap.cgbbs6xdwjwh.us-west-2.rds.amazonaws.com:1521/orcl --username caliber --password-alias caliber.password.alias --table CALIBER_GRADE --hive-import --hive-table biforce_staging.caliber_grade --hive-drop-import-delims
> 	sqoop import -Dhadoop.security.credential.provider.path=jceks://hdfs/user/root/caliber.password.jceks --connect jdbc:oracle:thin:@caliber-snap.cgbbs6xdwjwh.us-west-2.rds.amazonaws.com:1521/orcl --username caliber --password-alias caliber.password.alias --table CALIBER_ASSESSMENT --hive-import --hive-table biforce_staging.caliber_assessment --hive-drop-import-delims
> 	sqoop import -Dhadoop.security.credential.provider.path=jceks://hdfs/user/root/caliber.password.jceks --connect jdbc:oracle:thin:@caliber-snap.cgbbs6xdwjwh.us-west-2.rds.amazonaws.com:1521/orcl --username caliber --password-alias caliber.password.alias --table CALIBER_CATEGORY --hive-import --hive-table biforce_staging.caliber_category --hive-drop-import-delims
> 	sqoop import -Dhadoop.security.credential.provider.path=jceks://hdfs/user/root/caliber.password.jceks --connect jdbc:oracle:thin:@caliber-snap.cgbbs6xdwjwh.us-west-2.rds.amazonaws.com:1521/orcl --username caliber --password-alias caliber.password.alias --table CALIBER_ADDRESS --hive-import --hive-table biforce_staging.caliber_address --hive-drop-import-delims
> 	```
> 4. Create a Hive query to join all tables into one workable table for Spark Team.
> 	```SQL
> 	INSERT OVERWRITE TABLE SPARK_DATA
>         SELECT ROW_NUMBER() OVER (), Q.* FROM
>         (SELECT
> 	        CASE
> 	            WHEN UPPER(CALIBER_ASSESSMENT.ASSESSMENT_TYPE) = 'VERBAL' THEN 1
> 	            WHEN UPPER(CALIBER_ASSESSMENT.ASSESSMENT_TYPE) = 'EXAM' THEN 2
> 	            WHEN UPPER(CALIBER_ASSESSMENT.ASSESSMENT_TYPE) = 'PROJECT' THEN 3
> 	            WHEN UPPER(CALIBER_ASSESSMENT.ASSESSMENT_TYPE) = 'OTHER' THEN 4
> 	        ELSE 0 END AS TYPE,
>                 CALIBER_ASSESSMENT.RAW_SCORE,
>                 CALIBER_GRADE.SCORE,
>                 CALIBER_ASSESSMENT.WEEK_NUMBER,
>                 CALIBER_ASSESSMENT.ASSESSMENT_CATEGORY,
>                 CALIBER_BATCH.TRAINER_ID,
>                 CALIBER_BATCH.BATCH_ID,
>                 CALIBER_BATCH.SKILL_TYPE,
>                 CALIBER_GRADE.TRAINEE_ID,
> 	        CASE
> 	            WHEN UPPER(CALIBER_TRAINEE.TRAINING_STATUS) = 'DROPPED' THEN 0
> 	            WHEN UPPER(CALIBER_TRAINEE.TRAINING_STATUS) = 'EMPLOYED' THEN 1
> 	            WHEN UPPER(CALIBER_TRAINEE.TRAINING_STATUS) = 'TRAINING' THEN 2
> 	            WHEN UPPER(CALIBER_TRAINEE.TRAINING_STATUS) = 'SIGNED' THEN 3
> 	            WHEN UPPER(CALIBER_TRAINEE.TRAINING_STATUS) = 'CONFIRMED' THEN 4
> 	            WHEN UPPER(CALIBER_TRAINEE.TRAINING_STATUS) = 'MARKETING' THEN 5
>                 ELSE 6 END AS TRAINING_STATUS
>                 FROM CALIBER_ASSESSMENT, CALIBER_BATCH, CALIBER_GRADE, CALIBER_TRAINEE
>                 WHERE CALIBER_ASSESSMENT.ASSESSMENT_ID = CALIBER_GRADE.ASSESSMENT_ID
>                 AND CALIBER_ASSESSMENT.BATCH_ID = CALIBER_BATCH.BATCH_ID
>                 AND CALIBER_GRADE.TRAINEE_ID = CALIBER_TRAINEE.TRAINEE_ID
>                 UNION ALL
>                 SELECT
>                 CASE 
> 	            WHEN UPPER(CALIBER_NOTE.NOTE_TYPE) = 'TRAINEE' THEN 5 
> 	            WHEN UPPER(CALIBER_NOTE.NOTE_TYPE) = 'QC_TRAINEE' THEN 6
> 	            WHEN UPPER(CALIBER_NOTE.NOTE_TYPE) = 'BATCH' THEN 7
> 	            WHEN UPPER(CALIBER_NOTE.NOTE_TYPE) = 'QC_BATCH' THEN 8
> 	        ELSE 0 END AS TYPE,
>                 100 AS RAW_SCORE,
>                 CASE
>                     WHEN UPPER(CALIBER_NOTE.QC_STATUS) = 'POOR' THEN 65 
>                     WHEN UPPER(CALIBER_NOTE.QC_STATUS) = 'AVERAGE' THEN 75
>                     WHEN UPPER(CALIBER_NOTE.QC_STATUS) = 'GOOD' THEN 85
>                     WHEN UPPER(CALIBER_NOTE.QC_STATUS) = 'SUPERSTAR' THEN 95
>                 ELSE 0 END AS SCORE,
>                 CALIBER_NOTE.WEEK_NUMBER,
>                 0 AS ASSESSMENT_CATEGORY,
>                 CALIBER_BATCH.TRAINER_ID,
>                 CALIBER_BATCH.BATCH_ID,
>                 CALIBER_BATCH.SKILL_TYPE,
>                 CALIBER_TRAINEE.TRAINEE_ID,
> 	        CASE
> 	            WHEN UPPER(CALIBER_TRAINEE.TRAINING_STATUS) = 'DROPPED' THEN 0
> 	            WHEN UPPER(CALIBER_TRAINEE.TRAINING_STATUS) = 'EMPLOYED' THEN 1
> 	            WHEN UPPER(CALIBER_TRAINEE.TRAINING_STATUS) = 'TRAINING' THEN 2
> 	            WHEN UPPER(CALIBER_TRAINEE.TRAINING_STATUS) = 'SIGNED' THEN 3
> 	            WHEN UPPER(CALIBER_TRAINEE.TRAINING_STATUS) = 'CONFIRMED' THEN 4
> 	            WHEN UPPER(CALIBER_TRAINEE.TRAINING_STATUS) = 'MARKETING' THEN 5
>                 ELSE 6 END AS TRAINING_STATUS
>                 FROM CALIBER_NOTE, CALIBER_BATCH, CALIBER_TRAINEE
>                 WHERE CALIBER_NOTE.TRAINEE_ID = CALIBER_TRAINEE.TRAINEE_ID
>                 AND CALIBER_BATCH.BATCH_ID = CALIBER_TRAINEE.BATCH_ID
>                 AND CALIBER_NOTE.QC_STATUS IS NOT NULL) Q;
> 	```
> 5. Run command below in Hive to export the Spark table to HDFS for Spark team to use. Note the directory path.
> 	```
> 	insert overwrite directory 'user/hadoop/biforce/Spark_Data' row format delimited fields terminated by ',' select * from spark_data; 
> 	```
> 6. Refer to ETL-Oozie workflow to pull Spark table into S3.
> The final result should be a single table that is given to the Spark team for analysis.
#### Warehouse ETL
