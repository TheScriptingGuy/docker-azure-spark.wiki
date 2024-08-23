# Big Data System Principles

Big Data System or Big Data Platforms focus on certain principles.

* Services are distributed and horizontally scalable
* Each service is seperated and serves its own purpose
* Because a Big Data System consists of many Services a resource manager is recommended
* Based on Open-Source implementations
* JDBC and Scala play a important Role in the Open-Source implementations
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

As our distributed file system or data lake does not give us any structure, this can make Big Data Systems hard to work with. Data Analysts, Data Engineers and Data Scientists to browse and get specific file paths in the data lake to find the data that they need.


## Metastore_DB





## SQL/JDBC Interface

## Batch/Stream Processing System