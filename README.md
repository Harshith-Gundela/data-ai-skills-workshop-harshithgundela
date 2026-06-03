# Data to AI for Public Sector - Skills Workshop

Submission repo for the Google Agent Platform Data to AI for Public Sector workshop.

## Setup

The notebooks read the GCP project ID from an env var. Copy `.env.example` to `.env` and fill in your project:

```
GOOGLE_CLOUD_PROJECT=your-project-id
```

Each notebook also assumes the BigQuery, Vertex AI, Pub/Sub, and Cloud Storage APIs are enabled, and that the running identity has Owner (or equivalent IAM) on the project.

## Challenges

### Challenge 1 - Fraud feature engineering
**Notebook:** [`challenge_1_fraud_features.ipynb`](challenge_1_fraud_features.ipynb)

Loads `fraud_data_raw.csv` from `gs://labs.roitraining.com/data-to-ai-workshop/` into BigQuery, then in a single `CREATE OR REPLACE TABLE` statement:
- one-hot encodes `Employment_Status` and `Device_Type`
- one-hot encodes age into 6 bins (18-24, 25-34, 35-44, 45-54, 55-64, 65+)
- adds `Income_to_Amount_Requested` ratio
- adds `Time_Since_Previous_Assistance` (days)
- casts every `BOOLEAN` column to `INT64` (0/1)

Output: `fraud_detection.fraud_training_data` (50,000 rows, 26 columns).

### Challenge 2 - BQML emergency response times
**Notebook:** [`challenge_2_response_times.ipynb`](challenge_2_response_times.ipynb)

Loads `emergency_calls_response_times.csv`, profiles the schema, then trains two BQML regression models on the data (excluding `call_id` and `call_timestamp`):
- `response_time_linear` (LINEAR_REG): MAE 1.76, R² 0.83
- `response_time_boosted` (BOOSTED_TREE_REGRESSOR, 50 iterations): MAE 1.86, R² 0.81

Then runs `ML.EVALUATE`, `ML.FEATURE_IMPORTANCE`, and `ML.PREDICT` on three synthetic calls plus a 20-row residuals table.

### Challenge 3 - Gemini weather reports
**Notebook:** [`challenge_3_weather_reports.ipynb`](challenge_3_weather_reports.ipynb)

Loads `weather_data.csv`, creates a BigQuery CLOUD_RESOURCE connection to Vertex AI, grants its service account `roles/aiplatform.user`, registers Gemini (`gemini-2.5-flash`) as a remote BQML model, and runs `ML.GENERATE_TEXT` over all 300 weather rows. The prompt asks for a headline, a 2-3 sentence summary, and an `Advisory:` line per row.

Output: `public_comms.weather_data_with_reports` (300 rows, each with a `weather_report` column).

### Challenge 4 - Pub/Sub streaming (bonus)
**Notebook:** [`challenge_4_streaming_events.ipynb`](challenge_4_streaming_events.ipynb)

Creates a Pub/Sub topic + pull subscription, starts a threaded consumer that parses JSON messages and streams them into BigQuery via `insert_rows_json`, publishes 200 synthetic events, queries the resulting table, and plots two matplotlib charts (events per type and events per minute).

Output: `streaming_demo.events` (200 rows, partitioned by `event_time`).

### Challenge 5 - Aero Alerts
**Notebook:** [`challenge_5_aero_alerts.ipynb`](challenge_5_aero_alerts.ipynb)

End-to-end pipeline for the FAA Aero Alerts case study:
1. Copies `airports.csv` from the workshop bucket into a project-owned GCS bucket, then loads it into BigQuery.
2. Filters to the 71 large US airports (OurAirports `type = 'large_airport'`, `iso_country = 'US'`).
3. Calls the National Weather Service API (`/points` -> `/forecast`) for each one with exponential backoff retry.
4. Hands each forecast to Gemini (`gemini-2.5-flash`) via the Vertex AI SDK with a system prompt that enforces a `HEADLINE / SUMMARY / ADVISORY` shape.
5. Writes the alerts to BigQuery.

Output: `aero_alerts.airport_alerts` (71 rows, all with full HEADLINE + SUMMARY + ADVISORY).

#### Looker Studio dashboard
- **Live dashboard:** <https://datastudio.google.com/reporting/061549a6-7135-4c8f-afba-5c15f5b83056>
- **PDF export:** [`Aero_Alerts_Dashboard.pdf`](Aero_Alerts_Dashboard.pdf)

#### Automation
The notebook is scheduled to refresh every 6 hours via a Colab Enterprise scheduled execution (`us-central1`, cron `0 */6 * * *`).

![Active schedule in Colab Enterprise](automation_proof.png)

The dashboard reads from `aero_alerts.airport_alerts` and contains:
- A table of all 71 airports with `airport_code`, `airport_name`, `alert`, `generated_at`.
- A drop-down filter control bound to `airport_code`.
- A Google Maps bubble chart plotting each airport using a `geo` calculated field (`CONCAT(CAST(lat AS TEXT), ", ", CAST(lon AS TEXT))`, semantic type Latitude/Longitude). Clicking a bubble cross-filters the table.

## Repo layout

```
.
|-- challenge_1_fraud_features.ipynb
|-- challenge_2_response_times.ipynb
|-- challenge_3_weather_reports.ipynb
|-- challenge_4_streaming_events.ipynb
|-- challenge_5_aero_alerts.ipynb
|-- Aero_Alerts_Dashboard.pdf
|-- automation_proof.png                  # Active Colab Enterprise schedule for Challenge 5
|-- datasets/                              # backup copies of the source CSVs
|   |-- airports.csv
|   |-- emergency_calls_response_times.csv
|   |-- fraud_data_raw.csv
|   `-- weather_data.csv
`-- .env.example
```
