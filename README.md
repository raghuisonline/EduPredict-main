# 🚀 EduPredict-X+

AI-powered Academic Risk Intelligence System

## 🌍 Live Demo
👉 https://edu-predict-jet.vercel.app

---

## 🧠 Overview

EduPredict-X+ is a full-stack AI system that identifies at-risk students and generates intelligent, personalized intervention strategies by combining machine learning with a generative AI assistant. It's built for educators who want data-driven, early warning signals instead of finding out a student is struggling after it's too late.

The system works on two fronts:

1. **Academic risk scoring** — attendance, assignment completion, quiz scores, mid-semester marks, and engagement are fed into an XGBoost classifier to flag students as Low / Medium / High risk.
2. **Wellbeing-aware GPA modeling** — a separate regression pipeline (`ml_analysis.py`) explores how sleep, stress, physical activity, screen time, nutrition, and mental wellbeing correlate with GPA, testing Linear Regression, Random Forest, Gradient Boosting, and XGBoost. Stress level and mental wellbeing come out as the two strongest predictors, ahead of sleep, nutrition, activity, and screen time.

On top of the predictions, an AI assistant (Groq-hosted LLaMA 3.1) turns raw risk scores into plain-language, actionable intervention suggestions for teachers.

---

## ✨ Features

- 🤖 **AI Assistant** — LLM-powered (Groq API) chat that turns risk data into intervention recommendations
- 📊 **Student Risk Prediction Engine** — XGBoost classifier over attendance, assignments, quizzes, mid-sems, and engagement
- 🧬 **Wellbeing → GPA modeling** — regression analysis linking sleep, stress, activity, nutrition, and screen time to academic outcomes
- 📈 **Interactive Dashboard & Analytics** — visual overview of student risk across a cohort
- 🧠 **Real-time Intervention Suggestions** — natural-language guidance, not just a risk label
- ⚡ **Fast, scalable full-stack architecture** — React frontend, Node/Express backend, cleanly separated ML layer

---

## 🛠️ Tech Stack

| Layer        | Technology                              |
|--------------|------------------------------------------|
| Frontend     | React.js                                 |
| Backend      | Node.js + Express                        |
| ML / Modeling| Python, scikit-learn, XGBoost, pandas    |
| AI / LLM     | Groq API (LLaMA 3.1)                     |
| Deployment   | Vercel (frontend) + Render (backend)     |

---

## ⚙️ How It Works

1. Student data (academic + behavioral/wellbeing) is loaded and preprocessed with `MinMaxScaler`.
2. `train_model.py` trains an XGBoost classifier to predict Low / Medium / High academic risk; `ml_analysis.py` benchmarks multiple regressors for GPA prediction from wellbeing features.
3. The Express backend (`backend/server.js`, `backend/model.js`) exposes prediction and chat endpoints, including a `/api/chat` route that proxies to the Groq LLM API.
4. The AI Assistant turns model outputs into personalized intervention strategies.
5. Everything is visualized in a React dashboard for educators.

---

## 📁 Project Structure

```
EduPredict-main/
├── 01_students_master.csv        # Wellbeing + GPA dataset
├── student_data.csv              # Academic risk dataset
├── train_model.py                # XGBoost risk classifier training
├── ml_analysis.py                # Multi-model GPA regression analysis
├── test_model.py                 # Model testing
├── feature_importance.csv        # Wellbeing feature importance (GPA model)
├── ml_results_table3.csv         # Model comparison (MAE / R² / CV-MAE)
└── edupredict/
    ├── backend/
    │   ├── server.js             # Express API + Groq LLM proxy
    │   └── model.js              # Rule-based risk scoring
    ├── src/                      # React frontend
    └── public/
```

---

## 📊 Model Results (GPA regression, wellbeing features)

| Model              | MAE    | R²     | CV-MAE |
|--------------------|--------|--------|--------|
| Linear Regression   | 0.7053 | 0.6824 | 0.637  |
| Random Forest        | 0.76   | 0.6271 | 0.6742 |
| Gradient Boosting     | 0.7779 | 0.6089 | 0.6852 |
| XGBoost              | 0.7676 | 0.6184 | 0.6809 |

Top predictive features: **stress level**, **mental wellbeing**, and **sleep** — together accounting for the majority of feature importance.

---

## 🚀 Getting Started

**Frontend**
```bash
cd edupredict
npm install
npm start
```

**Backend**
```bash
cd edupredict/backend
npm install
# add GROQ_API_KEY to a .env file
node server.js
```

**ML pipeline**
```bash
pip install pandas scikit-learn xgboost joblib
python train_model.py
python ml_analysis.py
```

---

## 🤝 Contributing

Issues and pull requests are welcome — whether that's improving the ML models, hardening the backend, or extending the dashboard. See open issues for ideas, or suggest your own.

---

## 👩‍💻 Author

Prajakta Singhal
BTech CSE (AIML)

---

⭐ If you like this project, feel free to give it a star!
