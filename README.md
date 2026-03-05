# sentiment-analysis-node
# 📊 Distributed Sentiment Analysis Node

## Project Overview
This repository contains the monitoring and health-check infrastructure for a distributed sentiment analysis project. The goal is to collect real-time financial headers from decentralized data sources to track market volatility and sentiment.

## Architecture
The system is deployed as a series of lightweight research nodes on Hugging Face Spaces. These nodes perform background data aggregation and provide a Gradio-based dashboard for live status updates.

## Components
* **Research Nodes:** Gradio/Python applications hosted on cloud containers.
* **Health Check:** A GitHub Action that monitors node availability and prevents session timeouts to ensure continuous data collection.
* **Analytics Engine:** Custom Ubuntu-based containers optimized for low-latency header processing.

## Status
- **Node 01:** Active
- **Health Check Frequency:** 4 Hours
- **License:** Apache 2.0
