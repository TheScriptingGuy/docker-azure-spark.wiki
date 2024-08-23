# Big Data System Principles

Big Data System or Big Data Platforms focus on certain principles.

* Services are distributed and horizontally scalable
* Each service is seperated and serves its own purpose
* Because a Big Data System consists of many Services a resource manager is recommended
* Based on Open-Source implementations
* JDBC/ANSI SQL and Scala play a important Role in the Open-Source implementations
* Processing Services are build in a Fault Tolerant way
* Serves API's on the most popular programming languages used by Data Savy Developers and Data Scientists

# Big Data System Architecture

Capturing the complete architecture of a Big Data System is hard to do. As there is a Service for pretty much every requirement that you have in a Data Platform. This project focuses on bringing the core of a Big Data System to one Docker Container. For this purpose the architecture below shows the Core of a Big Data System. 

![Big Data System Architecture](https://raw.githubusercontent.com/TheScriptingGuy/docker-azure-spark/main/docs/.attachments/Architecture/BigDataArchitecture.drawio.png)

## Datalake (HDFS)

In Big Data Systems we need a file system which serves the principles previously stated. Hadoop (HDFS) serves this purpose by giving us a distributed file system optimized for parallel reading, writing and allow for physical partitioning based on the folder. We can store any file format in de datalake and we can even store data in tabular formats such as Parquet and Delta. As HDFS is like a file drive, there is no relation between files directly. Everything is as unstructured as a regular file system. The only structure that can be applied is by creating a folder structure. Hence always a good Data Lake Architecture is required and the datalake needs to be layered like using the following layers:
* Raw
* Standardized
* Cleansed
* Application
* Sandbox

## Metastore Catalog

As our distributed file system or data lake does not give us any structure, this can make Big Data Systems hard to work with. Data Analysts, Data Engineers and Data Scientists to browse and get specific file paths in the data lake to find the data that they need. This is not scalable, in Big Data Systems there is a concept of Metastore Catalog. This Catalog looks and feels like a regular Database System which is filled with Tabular Objects. In the catalog also information about all columns and datatypes are stored for the Tabular Objects.The Tabular Objects are not stored in the physical storage of the metastore, but just contain the file links to the distributed file system. The Metastore Catalog serves the purpose to make data easily findable and accessible for Data Analysts, Data Engineers and Data Scientists. Databases, schemas, tables and views can be defined and used by services which can use the Metastore Catalog. A Metastore Catalog is considered as the 'glue' of a Big Data System which ties the different services together. Hive is a commonly used Metastore Catalog.

## Metastore_DB

The Metastore Catalog is a service that provides a interface to can provide other services with databases,schemas, tables and views. To serve other services with this information, the metadata of the catalog needs to be stored somewhere for the Metastore Catalog to access this. This metadata needs to be stored in a actual relational database where everything is stored in seperate tables. Such as a table for databases, a table for column information, a table for tables and a table for views. Apache Derby, Postgress or SQL Server are commonly used Metastore Databases.

## Batch/Stream Processing System

Centric in Big Data Systems is a service for processing both streaming and batch data. Services to process streaming and batch data follow the principles of a Big Data System Architecture: Distributed and Horizontally Scalable. Also the principle of serving API's with popular programming languages and ANSI SQL play a big part in this Processing Service. Examples of commonly used services are Apache Spark & Apache Flink.

## SQL/JDBC Interface

A Batch/Stream Processing is not usable by all Data Savvy people. Data Analysts and other Data Users still prefer a SQL interface to work with Data. Trying to achieve this with only a Datalake with tabular files can prove to be difficult. A Big Data System has a solution for this: A SQL/JDBC interface which works with the Metastore Database to provide Data Users a Relation Database Engine which they can use to Query, Execute and Insert ANSI SQL Statements against Tabular objects.