# 🚗 Smart City Kafka Streaming System

A real-time data engineering pipeline that simulates smart city vehicle telemetry and IoT data streaming from London to Birmingham. This project demonstrates end-to-end data flow using Apache Kafka, Apache Spark, and AWS cloud services.

## 📋 Table of Contents
- [Overview](#overview)
- [Architecture](#architecture)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Data Flow](#data-flow)
- [AWS Services](#aws-services)
- [Future Enhancements](#future-enhancements)
- [Acknowledgments](#acknowledgments)
- [License](#license)

## 🎯 Overview

This project simulates a smart city data infrastructure that processes real-time vehicle telemetry data including:
- GPS coordinates and vehicle tracking
- Weather conditions
- Traffic patterns and incidents
- Emergency events

The system ingests, processes, stores, and analyzes this data using a modern data engineering stack, providing insights into urban mobility patterns.

## 🏗️ Architecture

<img width="1586" height="571" alt="image" src="https://github.com/user-attachments/assets/bffb3d1e-a768-4450-aa6c-6d58f59fcb1d" />


The pipeline follows a lambda architecture pattern with real-time streaming and batch processing capabilities:

1. **Data Generation** → Simulated IoT sensors generate vehicle telemetry
2. **Streaming Layer** → Kafka ingests and distributes data streams
3. **Processing Layer** → PySpark processes data in real-time
4. **Storage Layer** → AWS S3 stores raw and processed data
5. **Catalog Layer** → AWS Glue catalogs data for discovery
6. **Analytics Layer** → Amazon Redshift enables BI and analytics

## ✨ Features

- **Real-time Data Streaming**: Continuous ingestion of vehicle and IoT data
- **Distributed Processing**: Scalable PySpark jobs for data transformation
- **Cloud-Native Architecture**: Leverages AWS managed services
- **Containerized Deployment**: Docker-based setup for easy deployment
- **Data Lake & Warehouse**: S3 for storage, Redshift for analytics
- **Schema Evolution**: AWS Glue Data Catalog for metadata management

## 🛠️ Tech Stack

### Streaming & Processing
- **Apache Kafka**: Distributed event streaming platform
- **Apache Zookeeper**: Coordination service for Kafka
- **Apache Spark (PySpark)**: Real-time data processing engine

### Cloud Services (AWS)
- **Amazon S3**: Scalable object storage
- **AWS Glue**: Data catalog and ETL service
- **Amazon Redshift**: Cloud data warehouse
- **IAM**: Identity and access management

### Infrastructure
- **Docker**: Containerization platform
- **Docker Compose**: Multi-container orchestration
- **Python**: Primary programming language

## 📦 Prerequisites

Before running this project, ensure you have:

- Python 3.8+
- Docker & Docker Compose
- AWS Account with appropriate permissions
- AWS CLI configured
- Git

## 🚀 Installation

### 1. Clone the Repository
```bash
git clone https://github.com/sangu1402/smart-city-kafka-streaming.git
cd smart-city-kafka-streaming
```

### 2. Set Up Python Environment
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### 3. Configure AWS Credentials
```bash
aws configure
```
Enter your AWS Access Key ID, Secret Access Key, and default region.

### 4. Update Configuration
Edit the configuration file with your settings:
```bash
cp config/config.example.py config/config.py
# Edit config.py with your AWS details
```

### 5. Start Docker Containers
```bash
docker-compose up -d
```

This will start:
- Zookeeper (port 2181)
- Kafka Broker (port 9092)
- Spark Master & Workers

## 💻 Usage

### 1. Start Data Generation
```bash
python src/data_generator.py
```

### 2. Run Kafka Producer
```bash
python src/kafka_producer.py
```

### 3. Run Spark Streaming Job
```bash
spark-submit --packages org.apache.spark:spark-sql-kafka-0-10_2.12:3.3.0 \
  src/spark_streaming.py
```

### 4. Monitor Kafka Topics
```bash
docker exec -it kafka kafka-console-consumer \
  --bootstrap-server localhost:9092 \
  --topic vehicle-data \
  --from-beginning
```

### 5. Query Data in Redshift
Connect to your Redshift cluster and run analytics queries on the processed data.

## 📁 Project Structure
```
smart-city-kafka-streaming/
│
├── config/
│   ├── config.py              # Configuration settings
│   └── config.example.py      # Example configuration
│
├── src/
│   ├── data_generator.py      # Simulates IoT sensor data
│   ├── kafka_producer.py      # Produces data to Kafka topics
│   ├── spark_streaming.py     # PySpark streaming job
│   ├── s3_uploader.py         # Uploads data to S3
│   └── utils/
│       ├── kafka_utils.py     # Kafka helper functions
│       └── aws_utils.py       # AWS helper functions
│
├── docker/
│   ├── docker-compose.yml     # Docker services configuration
│   └── Dockerfile             # Custom Docker images
│
├── notebooks/
│   └── data_analysis.ipynb    # Exploratory data analysis
│
├── glue_jobs/
│   └── etl_script.py          # AWS Glue ETL script
│
├── redshift/
│   └── create_tables.sql      # Redshift table schemas
│
├── requirements.txt           # Python dependencies
├── README.md                  # Project documentation
└── .gitignore                 # Git ignore file
```

## 🔄 Data Flow

1. **Data Generation**: Python scripts simulate vehicle movements, weather conditions, traffic incidents, and emergency events
2. **Kafka Ingestion**: Multiple Kafka topics receive different data streams
3. **Stream Processing**: PySpark reads from Kafka, transforms data, and performs real-time aggregations
4. **Data Storage**: Processed data is written to S3 in Parquet format
5. **Cataloging**: AWS Glue crawlers discover and catalog data schemas
6. **Data Warehousing**: AWS Glue ETL jobs load data into Redshift
7. **Analytics**: BI tools query Redshift for insights and visualizations

## ☁️ AWS Services

### Amazon S3
- **Bucket Structure**:
  - `raw/` - Raw streaming data
  - `processed/` - Transformed data
  - `aggregated/` - Aggregated metrics

### AWS Glue
- Data Catalog for schema management
- Crawlers for automatic schema discovery
- ETL jobs for data transformation

### Amazon Redshift
- Tables for analytical queries
- Optimized for OLAP workloads
- Integration with BI tools

## 🔮 Future Enhancements

- [ ] Add Apache Airflow for workflow orchestration
- [ ] Implement real-time dashboards with Grafana
- [ ] Add machine learning models for predictive analytics
- [ ] Integrate Apache Flink for complex event processing
- [ ] Add data quality checks with Great Expectations
- [ ] Implement CI/CD pipeline with GitHub Actions
- [ ] Add Terraform for infrastructure as code
- [ ] Integrate Kubernetes for container orchestration

## 🙏 Acknowledgments

This project was inspired by **Yusuf Ganiyu's** comprehensive tutorial on building real-time data pipelines. Special thanks for the educational content that made this implementation possible.

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

Project Link: [https://github.com/yourusername/smart-city-kafka-streaming](https://github.com/sangu1402/smart-city-kafka-streaming)

---

⭐ If you found this project helpful, please consider giving it a star!
