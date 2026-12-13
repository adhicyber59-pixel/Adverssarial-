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
Dataset & FeaturesThe model is trained and evaluated on a balanced dataset of 10,000 network traffic samples (8,000 training / 2,000 testing) across 5 traffic classes (2,000 samples each):normal (Benign traffic)dos (Denial of Service)brute_force (Brute Force Authentication Attacks)port_scan (Network Reconnaissance / Port Scanning)data_exfiltration (Unauthorized Data Transfer)Engineered Flow Features (15)Packet & Byte Metrics: total_packets, total_bytes, packets_per_second, avg_packet_size_bytes, inbound_bytes, outbound_bytes, outbound_byte_ratioTiming Metrics: duration_s, mean_interarrival_s, active_time_s, idle_time_sProtocol & Connection Behavior: syn_count, destination_port_count, unique_destination_count, failed_auth_countModel PerformanceA Random Forest classifier was trained on the 15 flow features, achieving 100.00% baseline accuracy across all 2,000 test samples (400 per class):Traffic ClassPrecisionRecallF1-ScoreSupportBrute Force1.001.001.00400Data Exfiltration1.001.001.00400DoS1.001.001.00400Normal1.001.001.00400Port Scan1.001.001.00400How to Install & Run1. PrerequisitesEnsure you have Python 3.8+ installed on your system.2. Clone the RepositoryBashgit clone [https://github.com/adhicyber59-pixel/Adverssarial-.git](https://github.com/adhicyber59-pixel/Adverssarial-.git)
cd Adverssarial-
3. Install DependenciesBashpip install numpy pandas scikit-learn matplotlib seaborn jupyter
4. Run the NotebookStart Jupyter Notebook and open notebookf1ca03cf45.ipynb:Bashjupyter notebook notebookf1ca03cf45.ipynb
(Alternatively, you can upload notebookf1ca03cf45.ipynb directly to Google Colab or Kaggle to run it in the cloud.)DocumentationFor detailed explanations of the experimental setup, adversarial threat modeling, and visual analysis, see Network_Traffic_Attack_Detection_Report.docx.Author@adhicyber59-pixel
### How to save it right now:
1. Copy the Markdown block above.
2. Click inside the **`Enter file contents here`** editor box on your screen and paste it.
3. Click the green **`Commit changes...`** button in the top-right corner, then confirm the commit message in the popup.

<ElicitationsGroup message="Would you like to add anything else before committing?">
  <Elicitation label="Add adversarial attack/defense details" query="I also tested specific adversarial attacks or defenses in the notebook/report—let me tell you which ones so you can add them to the README."/>
  <Elicitation label="Generate a requirements.txt file" query="Create a requirements.txt file I can add to this repository as well."/>
</ElicitationsGroup>
