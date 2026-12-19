# GCP Streaming Pipeline with Terraform, Pub/Sub, Dataflow & GCS

An end-to-end streaming data pipeline on **Google Cloud Platform** combining **Terraform** for automated infrastructure provisioning (GCS bucket, Pub/Sub topic & subscription, Cloud Scheduler publisher) and **Apache Beam / Cloud Dataflow** to stream windowed messages from Pub/Sub into Google Cloud Storage.

## Project Structure

```text
.
├── main.tf                      # Enables GCP APIs and provisions GCS, Pub/Sub, and Cloud Scheduler
├── variables.tf                 # Input variables (project_id, region, schedule, message)
├── outputs.tf                   # Outputs created bucket, Pub/Sub topic, and scheduler job names
├── terraform.tfvars.example     # Example Terraform variable values
└── streaming-app/
    ├── PubSubToGCS.py           # Apache Beam streaming pipeline (Pub/Sub -> FixedWindows -> GCS)
    ├── PubSubToGCS_test.py      # Pipeline unit/integration test
    ├── requirements.txt         # Runtime dependencies (apache-beam[gcp])
    └── requirements-test.txt    # Test dependencies (pytest)
```

## Prerequisites

- [Google Cloud SDK (`gcloud`)](https://cloud.google.com/sdk/docs/install) authenticated (`gcloud auth application-default login`)
- [Terraform](https://developer.hashicorp.com/terraform/downloads) (`>= 1.0`)
- Python 3.9+

## Quick Start

### 1. Configure Project & Terraform Variables

```bash
git clone https://github.com/AHMEDBEL529/gcp-streaming-with-dataflow-pub-sub.git
cd gcp-streaming-with-dataflow-pub-sub

PROJECT_ID=$(gcloud config get-value project)
REGION="us-central1"
gcloud config set compute/region "$REGION"

cp terraform.tfvars.example terraform.tfvars
# Update project_id and region in terraform.tfvars (gitignored)
```

### 2. Provision Infrastructure with Terraform

```bash
terraform init
terraform plan
terraform apply
```

### 3. Export Outputs

```bash
export BUCKET_NAME=$(terraform output -raw bucket_name)
export PUBSUB_TOPIC_NAME=$(terraform output -raw pubsub_topic_name)
```

### 4. Install Python Dependencies & Launch Dataflow Pipeline

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r streaming-app/requirements.txt

python streaming-app/PubSubToGCS.py \
  --project="$PROJECT_ID" \
  --region="$REGION" \
  --input_topic="projects/${PROJECT_ID}/topics/${PUBSUB_TOPIC_NAME}" \
  --output_path="gs://${BUCKET_NAME}/samples/output" \
  --runner=DataflowRunner \
  --window_size=2 \
  --num_shards=2 \
  --temp_location="gs://${BUCKET_NAME}/temp"
```

## Clean Up

Stop the running Dataflow streaming job in the GCP Console (or via `gcloud dataflow jobs cancel`), then destroy the Terraform-managed resources:

```bash
terraform destroy
```
