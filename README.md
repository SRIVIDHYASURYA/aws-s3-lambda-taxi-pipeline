# Serverless Data Cleaning Pipeline on AWS

An event-driven pipeline: uploading a CSV to S3 automatically triggers a Lambda function that cleans the data and saves it to a second bucket.

## Architecture

```
CSV upload → S3 (raw bucket) → triggers → Lambda (Python) → S3 (clean bucket)
```

![Lambda trigger](images/trigger.png)

## How it works

1. A CSV file is uploaded to the **raw** S3 bucket.
2. The S3 event notification triggers the `taxi-cleaner` Lambda function.
3. Lambda reads the file, removes invalid rows, and writes `clean_<filename>` to the **clean** bucket.
4. The row counts are logged to CloudWatch.

![Raw bucket](images/raw-bucket.png)
![Clean bucket](images/clean-bucket.png)

## Cleaning rules

Rows are dropped when:
- fare amount is zero or negative
- trip distance is zero, negative, or over 100 miles
- passenger count is zero or negative
- drop-off time is not after pick-up time
- required numeric fields are missing or malformed

## Results

Tested on a 100,000-row sample of NYC Yellow Taxi data (January 2023):

| Metric | Value |
|---|---|
| Rows in | 100,000 |
| Rows kept | 95,633 |
| Invalid rows removed | 4,367 (4.4%) |

## Tech used

AWS S3, AWS Lambda, IAM, CloudWatch, Python 3.12 (boto3, csv)

## Setup

1. Create two S3 buckets in the same region (raw and clean).
2. Create a Lambda function (Python 3.12), paste `lambda_function.py`, and set `CLEAN_BUCKET` to your clean bucket name.
3. Set memory to 512 MB and timeout to 1 minute.
4. Give the Lambda execution role S3 access.
5. Add an S3 trigger on the raw bucket for `.csv` uploads.

## What I learned

- Event-driven design with S3 triggers
- IAM execution roles and permissions
- Debugging with CloudWatch logs and tuning Lambda memory and timeout

## Future improvements

- Restrict the IAM policy to only these two buckets (I used `AmazonS3FullAccess` for learning)
- Handle larger files with Parquet and AWS Glue or Athena
- Add automated tests and error alerts
