# Adversarial Machine Learning: Network Traffic Attack Detection

A machine learning project focused on classifying network traffic, detecting cyberattacks, and analyzing model robustness against adversarial perturbations.

## Overview

Modern Network Intrusion Detection Systems (NIDS) rely on machine learning classifiers to identify malicious network flows. However, these models can be vulnerable to adversarial evasion techniques—subtle modifications to traffic features designed to bypass detection. 

This repository contains the end-to-end machine learning pipeline implemented in Jupyter Notebook alongside a comprehensive technical report detailing the methodology, experiments, and findings.

## Repository Structure

```text
Adverssarial-/
├── notebookf1ca03cf45.ipynb                      # Data analysis, Random Forest model training, and evaluation
└── Network_Traffic_Attack_Detection_Report.docx  # Full project documentation, methodology, and analysis
```
Dataset & Features

The model is trained and evaluated on a balanced dataset of 10,000 network traffic samples (8,000 training / 2,000 testing) across 5 traffic classes (2,000 samples each):

⚪ **normal** (Benign traffic)

⚪ **dos** (Denial of Service)

⚪ **brute_force** (Brute Force Authentication Attacks)

⚪ **port_scan** (Network Reconnaissance / Port Scanning)

⚪ **data_exfiltration** (Unauthorized Data Transfer)

Engineered Flow Features (15)
⚪   Packet & Byte Metrics: **total_packets, total_bytes, packets_per_second, avg_packet_size_bytes, inbound_bytes, outbound_bytes, outbound_byte_ratio**
⚪   Timing Metrics: **duration_s, mean_interarrival_s, active_time_s, idle_time_s**
⚪   Protocol & Connection Behavior:**syn_count, destination_port_count, unique_destination_count, failed_auth_count**

## Model Performance

A **Random Forest** classifier was trained on the 15 flow features, achieving **100.00% baseline accuracy** across all 2,000 test samples (400 per class):

| Traffic Class | Precision | Recall | F1-Score | Support |
| :--- | :---: | :---: | :---: | :---: |
| **Brute Force** | 1.00 | 1.00 | 1.00 | 400 |
| **Data Exfiltration** | 1.00 | 1.00 | 1.00 | 400 |
| **DoS** | 1.00 | 1.00 | 1.00 | 400 |
| **Normal** | 1.00 | 1.00 | 1.00 | 400 |
| **Port Scan** | 1.00 | 1.00 | 1.00 | 400 |

## How to Install & Run

### 1. Prerequisites
Ensure you have **Python 3.8+** installed on your system.

### 2. Clone the Repository
bash 
``git clone [https://github.com/adhicyber59-pixel/Adverssarial-.git](https://github.com/adhicyber59-pixel/Adverssarial-.git)
cd Adverssarial-``

### 3. Install Dependencies
bash
pip install numpy pandas scikit-learn matplotlib seaborn jupyter``

### 4. Run the Notebook
Start Jupyter Notebook and open `notebookf1ca03cf45.ipynb`:
bash
``jupyter notebook notebookf1ca03cf45.ipynb``
*(Alternatively, you can upload `notebookf1ca03cf45.ipynb` directly to Google Colab or Kaggle to run it in the cloud.)*

## Documentation

For detailed explanations of the experimental setup, adversarial threat modeling, and visual analysis, see [`Network_Traffic_Attack_Detection_Report.docx`](./Network_Traffic_Attack_Detection_Report.docx).

## Author

* **[@adhicyber59-pixel](https://github.com/adhicyber59-pixel)**
