# Lambda Architecture - Complaints Analysis System

## 🎯 Overview

A **100% Dockerized Lambda Architecture** implementation for real-time and batch processing of complaints data from 3 cities: London, New York, and Paris.

## 📊 Data

- **Source**: 30,000 complaints from CSV files
- **Cities**: London, New York, Paris
- **Fields**: created_date, complaint_type, descriptor, city, borough

## 🏗️ Architecture

```
CSV Files → Kafka Producer → Kafka Topic → Spark Streaming
                                               ├─► Speed Layer (Cassandra)
                                               └─► Batch Layer (HDFS)
                                                         ↓
                                              Dashboard (WebSocket)
                                                         ↓
                                                  Web Browser
```

See [ARCHITECTURE.txt](ARCHITECTURE.txt) for detailed component names.

## 🚀 Quick Start

```bash
# Start everything automatically
.\start-all-docker.ps1
```

Then open: http://localhost:3000/complaints.html

## 📦 Docker Services

- **zookeeper-iot**: Coordination service
- **kafka-iot**: Message broker
- **cassandra-iot**: Speed layer database
- **namenode**: HDFS name node
- **datanode**: HDFS data node
- **spark-master**: Spark processing
- **spark-worker-1**: Spark worker
- **kafka-producer**: CSV reader & producer
- **dashboard**: Web dashboard with WebSocket

## 📚 Documentation

- [GUIDE_COMPLET_DOCKER.md](GUIDE_COMPLET_DOCKER.md) - Complete guide with detailed instructions
- [ARCHITECTURE.txt](ARCHITECTURE.txt) - Architecture diagram with Docker names

## 🔍 Key Features

✅ 100% Dockerized (no localhost in containers)
✅ Parallel Speed + Batch layers
✅ Real-time dashboard with WebSocket
✅ 10-second micro-batch processing
✅ Complete data persistence (Cassandra + HDFS)

## 🌐 Access Points

| Service | URL |
|---------|-----|
| Dashboard | http://localhost:3000/complaints.html |
| Spark UI | http://localhost:4040 |
| Spark Master | http://localhost:8080 |
| HDFS | http://localhost:9870 |



