Credit Card Fraud Detection (Anomaly-Based)
📌 Overview
This project implements anomaly detection techniques to identify fraudulent credit card transactions. Instead of relying only on historical fraud labels, the system learns normal transaction behavior and flags unusual activity.

⚙️ Features
Detect anomalies in transaction datasets

Support for multiple ML models (Isolation Forest, Autoencoder, etc.)

Real-time detection pipeline

Evaluation with precision, recall, and F1-score

🛠️ Installation
Clone the repository and install dependencies:

bash
git clone https://github.com/your-username/credit-card-fraud-detection.git
cd credit-card-fraud-detection
pip install -r requirements.txt
🚀 Usage
1. Train Model
bash
python train.py --data transactions.csv --model isolation_forest
2. Run Detection
bash
python detect.py --data new_transactions.csv --model isolation_forest
3. Evaluate Performance
bash
python evaluate.py --data test.csv --model isolation_forest
📂 Project Structure
Code
├── data/              # Dataset files
├── models/            # ML models
├── scripts/           # Training and detection scripts
├── results/           # Evaluation outputs
├── train.py           # Training script
├── detect.py          # Detection script
├── evaluate.py        # Evaluation script
├── requirements.txt   # Dependencies
└── README.md          # Project documentation
🌍 Applications
Banking fraud detection

Online shopping security

Insurance fraud prevention
