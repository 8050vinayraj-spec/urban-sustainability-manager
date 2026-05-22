🌱 AI‑Driven Urban Sustainability Manager
📖 Overview
The AI‑Driven Urban Sustainability Manager is a Django‑based web application that integrates pollution prediction, harvesting activity tracking, and renewable resource management into a unified sustainability dashboard.
It leverages machine learning models to predict environmental impacts while recording eco‑friendly practices such as tree planting, crop harvesting, and renewable installations (solar, rainwater harvesting, biogas).

✨ Features
Pollution Prediction: Pre‑trained ML model predicts temperature impact based on PM2.5, CO₂, and population density.

Harvesting Activity Tracking: Logs activities like tree planting, crop harvesting, and maintenance.

Renewable Resource Management: Tracks renewable installations with type, capacity, and installation date.

Interactive Dashboard: Visualizes pollution predictions, harvesting activities, and renewable resources using Chart.js.

Dataset Upload: Allows CSV uploads for pollution datasets.

🛠️ Tech Stack
Backend: Django 6.0.5

Frontend: HTML, CSS, Chart.js

Machine Learning: scikit‑learn, pandas, joblib

Database: SQLite (default, can be extended to PostgreSQL/MySQL)

📂 Project Structure
Code
urban-sustainability-manager/
├── manage.py
├── greenoptimizer/
│   ├── settings.py
│   ├── urls.py
├── dashboard/
│   ├── models.py
│   ├── views.py
│   ├── urls.py
│   ├── forms.py
│   ├── templates/dashboard/
│   │   ├── base.html
│   │   ├── dashboard.html
│   │   ├── upload.html
│   │   └── sustainability.html
│   ├── static/dashboard/css/style.css
│   ├── static/dashboard/js/charts.js
│   └── ml/
│       ├── train_model.py
│       ├── predictor.py
│       └── saved_model.pkl
├── datasets/pollution_data.csv
├── requirements.txt
└── README.md
🚀 Installation & Setup
Clone the repository:

bash
git clone https://github.com/yourusername/urban-sustainability-manager.git
cd urban-sustainability-manager
Create and activate a virtual environment:

bash
python -m venv env
source env/bin/activate   # Linux/Mac
env\Scripts\activate      # Windows
Install dependencies:

bash
pip install -r requirements.txt
Run migrations:

bash
python manage.py makemigrations
python manage.py migrate
Train the ML model:

bash
python dashboard/ml/train_model.py
Start the server:

bash
python manage.py runserver
Open in browser: http://127.0.0.1:8000/

📊 Sample Dataset
csv
area,pm25,co2,temperature,population_density
Whitefield,85,410,34,12000
Koramangala,70,390,33,15000
Indiranagar,60,350,32,10000
MG Road,95,450,36,18000
Electronic City,80,400,35,16000
🌟 Advantages
Provides a holistic sustainability view (pollution + harvesting + renewables).

Supports urban planners and policymakers with actionable insights.

Encourages community engagement in eco‑friendly activities.

Scalable to multiple cities and datasets.

Strong academic and professional showcase of AI + web integration.

📌 Future Roadmap
Integration with IoT sensors for real‑time pollution and renewable resource monitoring.

Advanced ML models (Random Forest, Gradient Boosting) for improved prediction accuracy.

Role‑based access (admin, researcher, citizen).

API endpoints for external data integration.

👨‍🎓 Academic Contribution
This project demonstrates the integration of AI, sustainability, and web technologies in solving real‑world challenges. It is designed for MCA submission and placement portfolios, showcasing skills in:

Django web development

Machine learning integration

Database modeling

Professional documentation
