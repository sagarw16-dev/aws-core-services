# AWS Core Services - Hands-on L11 Exercise

## Overview

This repository documents the Hands-on L11 exercise using AWS Core Services: Amazon S3, AWS Glue, Amazon CloudWatch, and Amazon Athena. The goal was to load an e-commerce sales dataset into S3, run a Glue crawler to discover schema, and then query the resulting data using Athena.

## Dataset

- **Source**: Kaggle - Unlock Profits with E-Commerce Sales Data
- **URL**: https://www.kaggle.com/datasets/thedevastator/unlock-profits-with-e-commerce-sales-data
- **File format**: CSV

## AWS Services Used

- **Amazon S3**: Raw data storage and output/processed storage
- **AWS IAM**: Role creation for Glue crawler access to S3 and Glue
- **AWS Glue**: Crawler creation and schema discovery
- **Amazon CloudWatch**: Monitoring Glue crawler execution status
- **Amazon Athena**: Running SQL queries against the crawled Glue data catalog

## Workflow

1. Configure Amazon S3 buckets to load raw data and store processed data
2. Create an IAM role with necessary S3 and Glue permissions for the crawler
3. Create and configure a Glue crawler in Glue Studio to auto-load the raw data into tables
4. Run the Glue crawler and monitor its execution status in CloudWatch
5. Open the Athena editor and query the crawled database

## Task Descriptions

### Task 1: Configure Amazon S3 Buckets
Two S3 buckets were created: one for storing the raw CSV dataset and another for output files from Glue and Athena operations. The raw bucket was configured to allow public read access for data ingestion, while the output bucket was set up for private access to store processed results. The e-commerce sales CSV file was uploaded to the raw bucket, ensuring the data was accessible for the Glue crawler.

### Task 2: Create IAM Role
An IAM role was established with specific permissions for S3 read/write access and Glue service operations. This role was attached to the Glue crawler to enable secure access to the S3 buckets without using root credentials. The role included policies for `AmazonS3FullAccess` and `AWSGlueServiceRole`, ensuring the crawler could read raw data and write metadata to the Glue catalog.

### Task 3: Create Glue Crawler
In AWS Glue Studio, a crawler was configured to scan the raw S3 bucket containing the CSV file. The crawler was set to detect the schema automatically, create a database table in the Glue Data Catalog, and classify the data format. Parameters included the S3 data source path, IAM role assignment, and output database name. This step prepared the data for querying by generating the necessary metadata.

### Task 4: Run Crawler and Monitor with CloudWatch
The Glue crawler was executed, and its progress was monitored using Amazon CloudWatch logs. CloudWatch provided real-time insights into the crawler's status, including start time, processing stages, and any errors encountered. Successful completion was confirmed through log entries showing schema discovery and table creation in the Glue catalog.

### Task 5: Query with Athena
Using Amazon Athena, the crawled database was queried to validate the data and extract insights. Five specific SQL queries were run against the Glue-generated table, each with a `LIMIT 10` clause for result preview. Queries covered table exploration, category analysis, fulfillment metrics, sales trends, and top-selling SKUs.

## Athena Queries Executed

All queries were executed with `LIMIT 10` for preview results:

- **Query 1** — Basic Table Exploration: Retrieve the first 10 records from the crawled table
- **Query 2** — Orders by Product Category: Return the count of orders per product category
- **Query 3** — Revenue and Quantity by Fulfillment Method: Show total orders, units sold, and revenue per fulfillment method, excluding cancelled and pending orders, sorted by revenue
- **Query 4** — Monthly Sales Trend: Calculate total orders and total revenue per month, excluding cancelled and pending orders, sorted chronologically
- **Query 5** — Top 5 Best-Selling SKUs per Category: Return the top five SKUs by revenue for each category, including total units sold and rank, excluding cancelled, pending, and zero-quantity orders

## Repository Contents

This repository includes:

- **README.md**: Comprehensive documentation of the exercise and approach
- **iamrole.png**: IAM role creation with S3 and Glue permissions
- **gluecrawler.png**: AWS Glue crawler configuration and execution
- **cloudwatchlogs.png**: CloudWatch logs monitoring Glue crawler status
- **query1.png through query5.png**: Athena SQL queries executed
- **result1.png through result5.png**: Athena query result screenshots

## Key Takeaways

- Demonstrates end-to-end data ingestion, schema discovery, and querying using AWS managed services
- Shows the integration between S3 for storage, Glue for metadata discovery, CloudWatch for monitoring, and Athena for querying
- Provides visual confirmation of each stage of the workflow through screenshots
- Illustrates best practices for IAM role configuration and secure data access patterns