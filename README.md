# Bank Marketing Campaign Data Cleaning Project

![Piggy Bank](piggy_bank.jpg)

## Overview

This project processes and cleans bank marketing campaign data to prepare it for PostgreSQL database storage. The raw marketing data is cleaned, reformatted, and split into three normalized CSV files optimized for relational database import and future campaign analysis.

## Business Context

Personal loans represent a significant revenue stream for banks, with typical UK two-year loan interest rates around 10%. In September 2022 alone, UK consumers borrowed approximately £1.5 billion, generating around £300 million in interest over two years. This project supports a bank's data infrastructure for analyzing marketing campaign effectiveness and planning future campaigns.

## Project Structure

```
├── bank_marketing.csv          # Raw marketing campaign data (41,190 records)
├── notebook.ipynb              # Data processing pipeline
├── piggy_bank.jpg             # Project banner image
├── final/                     # Processed output files
│   ├── client.csv            # Client demographic data
│   ├── campaign.csv          # Campaign interaction data
│   └── economics.csv         # Economic indicator data
└── README.md                 # Project documentation
```

## Data Processing Pipeline

### Input Data
- **Source**: `bank_marketing.csv`
- **Records**: 41,190 customer interactions
- **Columns**: 16 attributes including demographics, campaign details, and economic indicators

### Output Schema

The raw data is normalized into three related tables:

#### 1. `client.csv` - Customer Demographics
| Column | Type | Description | Transformations |
|--------|------|-------------|-----------------|
| `client_id` | integer | Unique client identifier | None |
| `age` | integer | Client age in years | None |
| `job` | object | Client occupation | Replace "." with "_" |
| `marital` | object | Marital status | None |
| `education` | object | Education level | Replace "." with "_", "unknown" → NaN |
| `credit_default` | bool | Credit default status | "yes" → True, else False |
| `mortgage` | bool | Mortgage status | "yes" → True, else False |

#### 2. `campaign.csv` - Campaign Interactions
| Column | Type | Description | Transformations |
|--------|------|-------------|-----------------|
| `client_id` | integer | Client identifier | None |
| `number_contacts` | integer | Current campaign contacts | None |
| `contact_duration` | integer | Last contact duration (seconds) | None |
| `previous_campaign_contacts` | integer | Previous campaign contacts | None |
| `previous_outcome` | bool | Previous campaign result | "success" → True, else False |
| `campaign_outcome` | bool | Current campaign result | "yes" → True, else False |
| `last_contact_date` | datetime | Last contact date | Constructed from day/month + year=2022 |

#### 3. `economics.csv` - Economic Indicators
| Column | Type | Description | Transformations |
|--------|------|-------------|-----------------|
| `client_id` | integer | Client identifier | None |
| `cons_price_idx` | float | Consumer Price Index | None |
| `euribor_three_months` | float | 3-month Euribor rate | None |

## Technical Implementation

### Dependencies
```python
import pandas as pd
import numpy as np
```

### Key Processing Steps

1. **Data Loading**: Read raw CSV with pandas
2. **Column Selection**: Extract relevant fields for each output table
3. **String Cleaning**: Standardize categorical values (replace periods with underscores)
4. **Data Type Conversion**: Convert categorical flags to boolean
5. **Date Construction**: Create proper datetime from day/month components
6. **Missing Value Handling**: Convert "unknown" values to NaN
7. **Output Generation**: Export cleaned data to structured CSV files

### Data Quality Features

- **Type Safety**: Enforced data types for all columns
- **Standardization**: Consistent formatting across categorical variables
- **Null Handling**: Explicit handling of unknown/missing values
- **Date Validation**: Proper datetime format construction
- **Boolean Conversion**: Standardized true/false representations

## Usage

### Running the Pipeline
Execute the Jupyter notebook `notebook.ipynb` to process the data:

1. Load the raw data from `bank_marketing.csv`
2. Apply transformation rules for each output table
3. Export cleaned data to the `final/` directory

### Output Files
After processing, three cleaned CSV files are generated:
- `final/client.csv` (41,190 records)
- `final/campaign.csv` (41,190 records) 
- `final/economics.csv` (41,190 records)

### PostgreSQL Integration
The output files are optimized for PostgreSQL import with:
- Consistent data types
- Proper null handling
- Standardized date formats
- Boolean representations compatible with PostgreSQL

## Data Characteristics

- **Scale**: 41,190 customer records
- **Completeness**: Handles missing values appropriately
- **Consistency**: Standardized categorical values
- **Integrity**: Maintains referential integrity via `client_id`

## Future Enhancements

- Add data validation checks
- Implement automated testing for data quality
- Create database schema definitions
- Add logging for processing steps
- Support for incremental data updates

## Requirements

- Python 3.x
- pandas
- numpy
- Jupyter Notebook environment

---

*This project supports data-driven marketing campaign analysis and customer insight generation for banking institutions.*
