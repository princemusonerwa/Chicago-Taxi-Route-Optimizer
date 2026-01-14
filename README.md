# Chicago Taxi Route Optimizer

A big data analytics project that helps taxi drivers optimize their routes by recommending the most profitable neighborhood to drive to next, based on historical trip data, real-time travel times, and predictive revenue modeling.

## Project Overview

This system analyzes millions of Chicago taxi trip records to predict revenue potential across different neighborhoods. By combining historical patterns with real-time travel time data, it recommends the optimal destination that maximizes revenue per hour for taxi drivers.

## Project Structure

### Core Files

- **`Big_Data_Final.py`** - Main optimization using PySpark
  - Processes large-scale taxi trip data
  - Calculates revenue potential metrics
  - Integrates with Google Maps API for travel times
  - Generates neighborhood recommendations

- **`data_processing.ipynb`** - Data preprocessing pipeline
  - Cleans and validates taxi trip data
  - Performs spatial joins with Chicago neighborhoods
  - Converts data to Parquet format for efficient storage
  - Uploads processed data to AWS S3

- **`download_s3.py`** - Data acquisition script
  - Downloads taxi trip data from BigQuery public dataset
  - Handles batch processing for large datasets
  - Saves data in CSV format

## Architecture

### Data Pipeline

1. **Data Acquisition** (`download_s3.py`)
   - Queries BigQuery for Chicago taxi trips (2020-2023)
   - Downloads in batches of 100,000 rows
   - Saves to local CSV file

2. **Data Processing** (`data_processing.ipynb`)
   - Cleans data (removes nulls, duplicates)
   - Performs spatial join with neighborhood boundaries
   - Converts to Parquet format
   - Uploads to S3: `s3://mbd-dataset/chicago_taxi_trips.parquet`

3. **Optimization Engine** (`Big_Data_Final.py`)
   - Loads processed data from S3
   - Calculates neighborhood centroids
   - Computes travel times via Google Maps API
   - Analyzes historical patterns with weighted averages
   - Generates revenue-optimized recommendations

### Optimization Algorithm

The system uses a weighted historical analysis approach:

- **Past 4 weeks** (20% weight) - Recent trends
- **Same month, previous years** (40% weight) - Seasonal patterns
- **Same day, previous years** (40% weight) - Day-specific patterns

**Key Metrics Calculated:**
- Average rides per minute per neighborhood
- Average revenue paid per minute per neighborhood
- Revenue potential = (rides/min) × (revenue/min)

**Final Recommendation Formula:**
```
Final Potential = Revenue Potential × (60 - Travel Time in minutes)
```

This prioritizes neighborhoods with high revenue potential that are also quickly accessible.

## Prerequisites

### Required Services & APIs

- **Google Cloud Platform**
  - BigQuery access (for data download)
  - Service account credentials JSON file
  - Google Maps API key (for travel time calculations)

- **AWS S3**
  - S3 bucket access
  - AWS credentials (access key ID and secret access key)

### Dependencies

Install all required Python packages using:

```bash
pip install -r requirements.txt