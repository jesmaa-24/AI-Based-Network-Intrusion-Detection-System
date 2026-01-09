# AI-Based Network Intrusion Detection System

## About
This project demonstrates an AI-based Network Intrusion Detection System that identifies abnormal network traffic such as DDoS attacks using Machine Learning.  
The project was implemented and executed as part of a Cyber Security with Generative AI Internship using a provided source code framework.

---

## Problem
Websites and servers may become unavailable due to abnormal or malicious traffic. Detecting such traffic helps in avoiding service disruption.

---

## Description
A Random Forest machine learning model is trained on historical network traffic data.  
The system simulates live traffic by randomly selecting records from the dataset and classifies them as BENIGN or DDoS.  
Results are displayed using a Streamlit-based web interface, with optional AI-based explanations.

---

## End Users
- Network administrators  
- Cybersecurity learners  
- Organizations (educational use)

---

## Technologies Used
- Python  
- Machine Learning (Random Forest)  
- Streamlit  
- Pandas, NumPy  
- Generative AI (Groq API – optional)

---

## Dataset
- Publicly available network intrusion detection dataset  
- Dataset not included due to large file size

---

## How to Run
```bash
pip install -r requirements.txt
python -m streamlit run app.py
