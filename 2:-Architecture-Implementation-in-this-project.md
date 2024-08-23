# Background 
Recommended is that you read the [generic Architecture of a Big Data System](https://github.com/TheScriptingGuy/docker-azure-spark/wiki/Background:-Big-Data-System-Architecture). This page describes the implemenation of the architecture to run a Big Data System locally.

# Implementation of the Data Architecture

![Implemented Architecture](https://raw.githubusercontent.com/TheScriptingGuy/docker-azure-spark/main/docs/.attachments/Architecture/ImplementedBigDataArchitecture.drawio.png)

# Metastore DB: Apache Derby

We use Apache Derby, which is a Relational Database with a small footprint. Its often run as a embedded database in memory, this Docker Image keeps a Derby Network Server up and running so more services can use the Metastore Catalog & Database and data in the metastore can be used across multiple sessions. The decision to use Apache Derby is because of its small footprint, and that is used by default by the Hive Metastore. Apache Derby runs on **jdbc:derby://localhost:1527/metastore_db;create=true** and is accessible with JDBC.

# Metastore Catalog: Hive

Hive is the default Metastore Catalog to go to when using Big Data Systems. Most Open-Source Big Data Services have a integration with Hive. Even Delta Lake, Iceberg and Hudi can refer the Hive Metastore. While Hive has some disadvantages such as no support for OpenJDK 11 or no High Availability Options, the integration of the Hive Metastore is so commonly used and referenced that its the best option. In the background of the Docker Container we start the Hive Metastore in the background. Hive metastore runs on thrift://localhost:9083

# Batch/Stream Processing Service: Apache Spark

The core of the Docker Container is the Batch/Stream Processing Service. Which is Apache Spark. There is a version of the Docker Container per Spark Major Version. Also requirements per Spark Major Versions such as Delta Lake Jars and Azure Storage Jars are included. Both the Python and Scala API's are available for programming the Batch and Stream Services.

# Python/Scala API's

Apache Spark come out of the box with Python and Scala Api's. However they are not able to be called by REST. Apache Livy solves this issue by providing a REST API. The Rest API is available at http://localhost:8998

# Interactive Spark Sessions: Jupyter Notebooks + Spark Magic

A modern way of using Big Data Systems is by introducing interactive sessions using notebooks. We use Jupyter Notebooks with VSCode Integration and Spark Integration using the SparkMagic Library. SparkMagic uses the Apache Livy REST API to do Spark API Calls.The SparkMagic Library introduces three kernels to work with:
* Pyspark kernel
* Scala kernel
* Spark (SQL) kernel

The Jupyter Service starts by default on http://localhost:8888. For more info how to use SparkMagic check on the [Spark Magic Repo](https://github.com/jupyter-incubator/sparkmagic).

# Local File System/ Azure Data Lake

The Data Lake or distributed file system can be used by Spark or the Metastore Catalog using Hadoop Binaries (HDFS). The Hadoop Binaries can read from the local file system.

# SQL/JDBC/Thrift Server: Apache Kyuubi

The last part of the Architecture implementation is a SQL Interface that can read/write Metastore tables and expose itself to JDBC/SQL clients such as DBeaver or Mysql. Apache Kyuubi runs on the Thrift url **jdbc:hive2://localhost:10009/default**;. Apache Kyuubi is configured to look at the Hive Metastore and use Spark for processing. This means that when you run a Spark SQL query on localhost:10009 Apache Kyuubi will send a request to Spark to execute the SQL for it. The big advantage is that you can connect with a regular database tool to your Metastore Catalog and manipulate data session independent data using SQL. All installed libraries on Spark will be supported in Apache Kyuubi. In this case Metastore Tables saved as Delta will be able to be read by Apache Kyuubi.