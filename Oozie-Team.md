![Biforce Brand](https://github.com/revaturelabs/biforce/blob/dev/images/biforce-brand.png)

## Goals
### Main
* Schedule and automate entire application
### Iteration
* Create workflow library for OLAP and Warehouse ETL
* Create master workflows for setup and execution of Sqoop jobs
* Migrate from development environment to EMR

## Preparation
In the main Oozie folder, there is a shell script named setup.sh that will create required HDFS directories as well as move necessary files to help get set up quickly for testing. For further information, comments have been written in the script itself.
> **Script Usage Procedure**
> 1. Ensure the oozie folder is inside the environment in which you wish to use it.
> 2. Navigate into the Oozie folder
> 3. From the CLI, type the command `dos2unix setup.sh` to ensure that the script's internal formatting is set to Linux/Unix instead of Windows.
> 3. From the CLI, type the command `sh setup.sh` to run the script.
> 4. Once the script is done, follow the manual steps that must be done at the end of it.
>
>**WARNING:**
> * If editing setup.sh outside of the testing environment, make sure to run 'dos2unix' before trying to run the script again.
> * Be careful when moving or removing files from the Oozie folder, as the setup script expects them to be in their current location in order to successfully run.

## Implementation
For clarification on any Oozie concepts, please refer to [The Apache oozie User Guide](https://oozie.apache.org/docs/4.3.1/WorkflowFunctionalSpec.html).

Sqoop jobs from ETL have been converted into Oozie workflows and make up the Oozie library. In each workflow, the Sqoop command has been broken down into its individual arguments using the `<arg></arg>` tags instead of `<command></command>` tags to ensure that there are no unwanted parsing errors.

Furthermore, secure connection arguments, such as username, passwords, and connection strings have been moved to the biforce-setup.properties file, which is found in the setup sub-directory.

### Setup
This section of the library is meant to be run only once to create Sqoop import jobs on the Sqoop metastore. This section should be run after running the setup script previously mentioned.
> **WARNING:** Running the setup workflows will delete and re-create any existing Sqoop jobs on the metastore. This will wipe any preexisting metadata, such as values needed for incremental append.
#### OLAP


#### Warehouse

### Execution
### Missing Implementation

# Purpose of Oozie
The reason we decided to use Oozie was to automate: the ETL process, transferring the data into S3, and connecting remotely to EMR to run the spark job. By doing this we will stream-line the process so as more data is gathered, minimal effort will be required of the user to process the data. We also decided to incorporate Oozie coordinators so the entire workflow can be scheduled at any desired interval.

# Set-up (ETL)

1) Before running the spark workflow, the mySQL JDBC connection driver must be installed.
https://www.cloudera.com/documentation/enterprise/5-14-x/topics/cdhigsqoopinstallation.html#topic13
https://www.cloudera.com/documentation/enterprise/5-14-x/topics/cdhooziesqoopjdbc.html
Above are the general instructions, make sure the mysql JDBC driver is placed in hortonwork hdfs's /user/oozie/libext

2) Change the hortonPass parameter in job.properties file equal to the password for root user in your mySQL.

3) Change 'mySQLPW' in sqoop-job.txt to mySQL password for root user in mySQL

4) Run sqoop-job.txt on command to add sqoop job for join command

5) use -copyFromLocal command to migrate workflow.xml to directory of choice; Here we have it set to /user/root/HData

6) Run the following command while in the local directory that contains job.properties:

```
oozie job -oozie http://sandbox-hdp.hortonworks.com:11000/oozie -D oozie.wf.application.path /user/root/HData/workflow.xml  -config job.properties -run
```

# Set-up (Spark)
This oozie workflow was ran on Hortonworks.                                                                                                                             
In order to view the hadoop jobhistory logs, you may want to login as root.                                                                                            
For Spark2 compatability: https://docs.hortonworks.com/HDPDocuments/HDP2/HDP-2.6.0/bkspark-component-guide/content/choozie-spark-action.html#spark-config-oozie-spark2
                                                                                                                                                                     
* Make a directory in HDFS (HData) that will hold your workflow and the input for your spark action.
                                                                                                                                                                       
```
hdfs dfs -mkdir /user/root/HData                                                                                                                                        
hdfs dfs -copyFromLocal workflow.xml HData/                                                                                               
hdfs dfs -copyFromLocal all-bible HData/                                                                                                                                
```
* Make a directory in HDFS at the same location as the workflow.xml.
* Note: it must be named "lib".
                                                                                                                                                                        
```
hdfs dfs -mkdir /user/root/HData/lib                                                                                                                                    
hdfs dfs -copyFromLocal WordCountSpark.jar HData/lib                                                                                                                    
```                                                                                                                                                                    
* Use the following to run the oozie workflow:                                                                                                                                   
```
oozie job -oozie http://sandbox-hdp.hortonworks.com:11000/oozie -config <local path of job.properties> -run                                                             
```
# Oozie Coordinators

* Make a directory in HDFS (CData) that will hold your coordinator
                                                                                                                                                                       
```
hdfs dfs -mkdir /user/root/CData                                                                                                                                        
hdfs dfs -copyFromLocal coordinator.xml CData/                                                                                                                        
```
* Change the application path in your job.properties file to point to the coordinator instead of the workflow.
* Use the same line as above to run the coordinator job.
                                                                                                                                                                        
```
oozie job -oozie http://sandbox-hdp.hortonworks.com:11000/oozie -config <local path of job.properties> -run                                                             
```

## Results and Future Iterations
* Fully automated ETL process of the workflow
* Spark action runs locally on Hortonworks
* Documentation and code for a working Oozie coordinator
* Future: fully automate the entire process from Caliber to Redshift
