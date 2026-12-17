# AWS Data Engineering Project: YouTube trending data ETL with S3, Glue, Lambda, Athena and QuickSight

**A serverless AWS data pipeline for the Kaggle "Trending YouTube Video Statistics" dataset. Raw CSV and JSON land in S3, a Lambda function and Glue ETL jobs clean them into partitioned Parquet, a second Glue job joins them into an analytics table, Athena queries it, and QuickSight shows which categories and regions win.**

![Architecture](Youtube_Analysis_Architecture_Digaram.drawio.png)

---

## What this project does

Business questions: which content performs best in which region, which categories get the most engagement, and how likes, dislikes and comments relate to views.

1. **Ingest:** `Amazon_S3_CLI_copy_commands.sh` uploads the JSON category files to `raw_statistics_reference_data/` and each region's CSV to `raw_statistics/region=<xx>/` (Hive-style partitions) in the raw bucket.
2. **Catalog:** a Glue crawler catalogs the raw data into database `de_youtube_raw`, and Athena explores it.
3. **JSON → Parquet (Lambda):** `lambda_function.py.py` is triggered by S3 uploads, flattens the `items` array with `pandas.json_normalize`, and writes Parquet to the cleansed bucket via AWS Data Wrangler, registering the Glue table.
4. **CSV → Parquet (Glue):** `Glue_Job_csv_raw_to_cleaned_version.py.py` reads `raw_statistics` (push-down predicate on regions `ca`, `gb`, `us`), applies the schema mapping, drops null fields and writes Parquet partitioned by region.
5. **Join (Glue):** `Glue_ETL_Job_parquet_cleaned_to_analytics_version.py.py` joins statistics and reference data on `category_id = id`, runs a Glue Data Quality ruleset, and writes the analytics table.
6. **Analyse:** Athena on the analytics table and a QuickSight dashboard. CloudWatch keeps the Lambda and Glue logs.

## Architecture

```mermaid
flowchart TB
    K["Kaggle CSV + JSON<br/>10 regions"] -->|aws s3 cp| RAW[("S3 raw<br/>raw_statistics/region=xx<br/>raw_statistics_reference_data")]
    RAW --> CR["Glue crawler<br/>de_youtube_raw"]
    RAW -->|S3 trigger| L["Lambda<br/>JSON → Parquet<br/>(awswrangler)"]
    RAW --> G1["Glue job<br/>CSV → Parquet by region"]
    L --> CL[("S3 cleansed<br/>de_youtube_cleansed")]
    G1 --> CL
    CL --> G2["Glue job<br/>join category_id = id<br/>+ data quality"]
    G2 --> AN[("S3 analytics")]
    AN --> ATH["Athena"] --> QS["QuickSight dashboard"]
    L & G1 & G2 -.-> CW["CloudWatch logs"]
```

## Prerequisites

- An AWS account (free tier covers most of it; Glue and QuickSight have small costs) and the AWS CLI configured.
- The dataset: [Trending YouTube Video Statistics](https://www.kaggle.com/datasets/datasnaek/youtube-new). A copy is also in `Data/` (about 515 MB).
- IAM roles: one for Lambda (S3 read/write, Glue catalog) and one for Glue (S3 and Glue service role).

## Setup and run order

```bash
git clone https://github.com/deept-agl/Youtube-data-ETL-Analysis-using-AWS.git
cd Youtube-data-ETL-Analysis-using-AWS/Data
```

| # | Step | What happens |
|---|---|---|
| 1 | Create 3 buckets in one region: raw, cleansed and analytics. The scripts use `data-youtube-raw-useast1-devdata`, `data-youtube-cleansed-useast1-devdata` and `data-youtube-analytical-useast1-devdata`; bucket names are global, so pick your own and replace them in every script. | Storage layers. |
| 2 | Run the commands in `../Amazon_S3_CLI_copy_commands.sh` from the `Data` folder. | Raw files in S3 with `region=` partitions. |
| 3 | Glue: create databases `de_youtube_raw`, `de_youtube_cleansed`, `de_youtube_analytics`, and a crawler on the raw paths. | Raw tables in the catalog. |
| 4 | Lambda: create a Python function from `lambda_function.py.py` with the **AWSSDKPandas** layer. Set environment variables `s3_cleansed_layer`, `glue_catalog_db_name`, `glue_catalog_table_name` and `write_data_operation` (`append`). Add an S3 trigger on the reference-data prefix for `.json`. | JSON becomes the cleansed reference table. |
| 5 | Glue job 1 from `Glue_Job_csv_raw_to_cleaned_version.py.py`. | Cleansed statistics in Parquet, partitioned by region. |
| 6 | Glue job 2 from `Glue_ETL_Job_parquet_cleaned_to_analytics_version.py.py`. | Joined analytics table. |
| 7 | Athena queries, then connect QuickSight to Athena and build visuals. | Dashboard. |

No credentials go in the code: Lambda and Glue use their IAM roles.

## Expected output

- Cleansed tables you can query in Athena (`SELECT * FROM de_youtube_cleansed.raw_statistics LIMIT 10`).
- An analytics table with category titles next to views, likes, dislikes and comments per video and region.
- A QuickSight dashboard like [`Snippets/Youtube_Analytics_Dashboard.png`](Snippets/Youtube_Analytics_Dashboard.png).

## Troubleshooting

| Problem | Fix |
|---|---|
| Lambda: `No module named awswrangler` | Add the AWS-managed **AWSSDKPandas** layer for your Python version. |
| Lambda times out or runs out of memory | Raise the timeout to about 3 minutes and memory to 512 MB or more. |
| Athena `HIVE_BAD_DATA` on JSON | The raw JSON has nested arrays. Query the cleansed Parquet table instead, which the Lambda flattened. |
| Glue job 1 only processes 3 regions | That's the `push_down_predicate` (`ca`, `gb`, `us`). Remove or widen it for all regions. |
| Join returns nothing | `category_id` and `id` types must match. Cast both to `bigint` in the cleansed layer. |

## Cleanup

Delete the QuickSight dataset and dashboard, the Glue jobs, crawler and databases, the Lambda function and its trigger, empty and delete the 3 buckets, and remove the IAM roles.

## What you'll learn

- Raw / cleansed / analytics layers on S3 with Hive-style partitions
- Event-driven processing with S3 + Lambda
- Glue crawlers, the Data Catalog and Glue ETL jobs
- Querying with Athena and visualising with QuickSight
## More from DeeptiBuilds

I build real Snowflake, data engineering and Gen AI projects every week and share the code here.

[![YouTube](https://img.shields.io/badge/YouTube-@DeeptiBuilds-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@DeeptiBuilds)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Deepti%20Agrawal-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/deeptiagrawal29)
[![Medium](https://img.shields.io/badge/Medium-Articles-000000?style=for-the-badge&logo=medium&logoColor=white)](https://medium.com/@deepti.agl2912)

If this helped, a ⭐ on the repo helps other people find it.
