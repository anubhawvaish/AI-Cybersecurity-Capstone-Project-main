# 🛡️ AI-Based Cybersecurity Threat Detection and Risk Assessment System

## 📌 Project Overview

This project is an AI-based cybersecurity system designed to identify potential cyber threats, analyze suspicious activities, and assess security risks using machine learning and rule-based techniques.

The system combines three detection approaches:
- Rule-Based Threat Detection
- Decision Tree Classification
- Artificial Neural Network

It also includes risk assessment, privacy masking, recommended security actions, and human review for suspicious or conflicting predictions.

## 🎯 Project Objectives

- Detect phishing and other suspicious cyber messages.
- Analyze login activities to identify unusual behaviour.
- Classify activities as Normal or Suspicious.
- Calculate risk levels based on multiple warning indicators.
- Compare predictions from different detection models.
- Protect sensitive information through data masking.
- Recommend appropriate security actions.
- Identify cases requiring human verification.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Google Colab | Development environment |
| Pandas | Dataset handling |
| NumPy | Numerical operations |
| Scikit-learn | Decision Tree and model evaluation |
| TensorFlow / Keras | Neural Network |
| Matplotlib / Seaborn | Data visualization |
| GitHub | Project version control |

## 📂 Project Structure

```text
AI-Cybersecurity-Capstone-Project/
│
├── AI_Cybersecurity_Capstone.ipynb
│
├── cyber_messages.csv
├── login_activity.csv
│
├── final_cybersecurity_results.csv
├── feature_importance.csv
├── risk_distribution.csv
│
└── README.md
```

## 📊 Datasets

Two synthetic datasets were created for this project.

### 1. Cyber Messages Dataset
- Total records: 300
- Message ID
- Message text
- Threat category
- Classification label
- Email
- IP address
- Account ID

Threat categories include:
- Safe
- Phishing
- Malware
- Ransomware

### 2. Login Activity Dataset
- Total records: 300
- Login ID
- Failed login attempts
- Login hour
- New device indicator
- Download size (MB)
- Classification label

The datasets are synthetic and intended for academic demonstration and model testing.

## 🤖 Machine Learning Models

### 1. Rule-Based Detection
Uses predefined cybersecurity keywords and rules to identify potentially malicious messages.

### 2. Decision Tree Classifier
Classifies login activity into Normal and Suspicious categories using activity-related features.

### 3. Artificial Neural Network
Uses a neural network to learn patterns from login activity and predict suspicious behaviour.

## ⚙️ System Features

- Cyber threat detection
- Phishing message identification
- Login activity monitoring
- Rule-based classification
- Decision Tree prediction
- Neural Network prediction
- Multi-model prediction comparison
- Risk assessment (Low, Medium, High)
- Human review mechanism
- Privacy masking of email, IP and account information
- Recommended security actions
- Model performance evaluation
- Confusion matrix and visualizations
- Feature importance analysis

## 📈 Model Performance

The following results were obtained during testing on the synthetic datasets.

| Model | Accuracy |
|---|---:|
| Rule-Based Detection | 97.33% |
| Decision Tree | 100.00% |
| Neural Network | 94.67% |

**Note:** These results represent performance on the generated synthetic data. They should not be interpreted as real-world cybersecurity detection accuracy.

## 🔍 Five Testing Scenarios

The integrated cybersecurity assistant was tested using five scenarios:

| Scenario | Risk Level | Human Review |
|---|---|---|
| Normal Activity | Low | No |
| Phishing Message | Medium | Yes |
| Suspicious Login | High | Yes |
| Large Download | Medium | Yes |
| Conflicting Results | Medium | Yes |

## 🔄 System Workflow

1. Generate and load cybersecurity datasets.
2. Perform data preprocessing and cleaning.
3. Analyze cyber messages using rule-based detection.
4. Train the Decision Tree classifier.
5. Train the Artificial Neural Network.
6. Generate predictions from different models.
7. Compare predictions and identify conflicts.
8. Calculate the overall risk level.
9. Mask sensitive information.
10. Generate recommended security actions.
11. Trigger human review when required.
12. Save the final results as CSV files.

## 🚀 How to Run the Project

1. Open [Google Colab](https://colab.research.google.com/).
2. Upload the project `.ipynb` notebook.
3. Upload the two dataset CSV files if they are not already available.
4. Execute the notebook cells in sequential order.
5. Observe model training and evaluation results.
6. Run the five testing scenarios.
7. View the final cybersecurity risk assessment.

## 📁 Output Files

- `final_cybersecurity_results.csv` – Final scenario predictions.
- `feature_importance.csv` – Feature importance results.
- `risk_distribution.csv` – Risk distribution results.

## 🔮 Future Scope

- Integration with real-time network monitoring.
- Detection using real-world cybersecurity datasets.
- Advanced deep learning models.
- Real-time phishing URL detection.
- Automated security alerts.
- Integration with Security Information and Event Management (SIEM) systems.
- Improved model explainability.

## ⚠️ Disclaimer

This project is developed for academic and educational purposes. It uses synthetic datasets and is not intended to replace professional cybersecurity monitoring systems.

## 👨‍💻 Project Information

**Project:** AI-Based Cybersecurity Threat Detection and Risk Assessment System

**Domain:** Artificial Intelligence and Cybersecurity

**Development Platform:** Google Colab

**Language:** Python

---

⭐ If you find this project useful, consider giving the repository a star!
