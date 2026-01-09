---
📌 About the Project
This project demonstrates an AI-Based Network Intrusion Detection System (NIDS) that identifies abnormal network traffic such as DDoS attacks. The system uses Machine Learning to analyze network traffic data and classify it as either normal (BENIGN) or malicious.
This project was implemented and executed as part of a Cyber Security with Generative AI Internship using a provided source code framework.
🎯 Problem Statement
Websites and servers may face service issues due to abnormal or suspicious traffic such as DDoS attacks. Detecting such traffic early is important to avoid downtime and performance issues.
🧩 Project Description
The system uses a Random Forest machine learning model trained on historical network traffic data.
To simulate live traffic, the application randomly selects records from the dataset and analyzes them using the trained model.
The results are displayed through a simple web dashboard. An optional AI feature is used to explain the prediction in simple terms.
👥 End Users
Network administrators
Cybersecurity analysts
Organizations hosting websites or servers
Students and learners (educational use)
🛠️ Technologies Used
Python
Machine Learning (Random Forest)
Streamlit (Web Interface)
Pandas, NumPy
Generative AI (Groq API – optional)
📂 Dataset
Publicly available network intrusion detection dataset
Contains labeled traffic data (BENIGN / DDoS)
Not included in this repository due to large file size
⚙️ How to Run the Project
Download or clone the repository
Open the project folder
Install dependencies:
Copy code
Bash
pip install -r requirements.txt
Run the application:
Copy code
Bash
python -m streamlit run app.py
Open the browser and visit:
Copy code

http://localhost:8501
📊 Output
Dataset loading confirmation
Model training with accuracy
Traffic classification result (BENIGN / DDoS)
Optional AI-based explanation
⚠️ Disclaimer
This project is developed for educational and learning purposes only.
It does not capture real-time network traffic and should not be used directly in real-world environments.
🙏 Acknowledgement
The base project framework was provided as part of a Cyber Security with Generative AI Internship.
The project was implemented, executed, tested, and documented for academic learning.
