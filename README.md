# 🌸 AI Skill Assessment Platform

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10-blue?style=for-the-badge&logo=python" />
  <img src="https://img.shields.io/badge/Streamlit-Framework-red?style=for-the-badge&logo=streamlit" />
  <img src="https://img.shields.io/badge/Supabase-Database-green?style=for-the-badge&logo=supabase" />
  <img src="https://img.shields.io/badge/AI-Powered-purple?style=for-the-badge" />
</p>

---

# 📌 Overview

The **AI Skill Assessment Platform** helps students evaluate their placement readiness through AI-driven analytics and personalized recommendations.

Students often prepare randomly without understanding:
- their strengths,
- weak areas,
- readiness level,
- or improvement roadmap.

This platform solves that problem using:
- Skill Assessments
- Readiness Analysis
- AI Recommendations
- Dashboard Analytics
- Personalized Learning Suggestions

---

# 🎯 Problem Statement

Students often:

- ❌ Practice without a structured roadmap
- ❌ Do not know their weak areas
- ❌ Lack personalized guidance
- ❌ Cannot measure placement readiness

Our platform provides:

- ✅ Skill-based assessments
- ✅ AI-driven analysis
- ✅ Readiness scoring
- ✅ Personalized recommendations
- ✅ Improvement roadmaps

---

# 🚀 Features

## ✅ Coding Assessment Module
Evaluates:
- Problem-solving skills
- Programming ability
- Coding performance

---

## ✅ Aptitude Test Module
Analyzes:
- Quantitative aptitude
- Logical reasoning
- Verbal ability

---

## ✅ Domain Knowledge Evaluation
Measures understanding of:
- Core technical subjects
- Domain-specific concepts

---

## ✅ Communication Skill Assessment
Evaluates:
- Communication-related metrics
- Overall interaction performance

---

## ✅ Placement Readiness Score
Generates:
- Overall readiness percentage
- Performance-based insights

---

## ✅ Skill Gap Analysis
Identifies:
- Weak areas
- Missing skills
- Improvement priorities

---

## ✅ AI-Based Recommendations
Provides:
- Personalized suggestions
- Learning guidance
- Preparation roadmap

---

## ✅ Dashboard & Analytics
Displays:
- Charts
- Performance analytics
- Readiness reports
- Visual insights

---

# 🧠 AI / Analytics Component

The platform uses:

- 📊 Scoring Analysis
- 📈 Dataset-driven Evaluation
- 🤖 Performance Pattern Analysis
- 🧠 Recommendation Logic

to generate:

- Personalized learning suggestions
- Skill gap analysis
- Readiness insights
- Improvement strategies

---

# 💻 Tech Stack

| Category | Technologies |
|----------|--------------|
| Frontend | Streamlit |
| Backend | Python |
| Database | Supabase |
| ML/Analytics | Pandas, NumPy, Scikit-learn |
| Visualization | Charts & Dashboards |

---

# ⚙️ System Workflow

```text
1. Student logs into platform
        ↓
2. Student completes assessments
        ↓
3. Responses stored in database
        ↓
4. AI engine analyzes performance
        ↓
5. System generates:
      • Skill Scores
      • Readiness %
      • Skill Gap Analysis
      • Recommendations
        ↓
6. Dashboard displays analytics
```

---

# 📊 Modules

- 🔐 User Authentication
- 💻 Coding Test Module
- 🧠 Aptitude Assessment
- 🗣️ Communication Analysis
- 📚 Domain Knowledge Testing
- 🤖 AI Recommendation Engine
- 📈 Analytics Dashboard

---

# 🌱 Future Scope

- 🤖 AI Interview Assistant
- 📄 Resume Analyzer
- 🏢 Recruiter Dashboard
- 🎯 Personalized Career Guidance
- 📊 College Placement Analytics
- ⏱️ Real-time Performance Tracking

---

# 🎯 Goal

Help students:

- ✅ Understand placement readiness
- ✅ Identify weak areas
- ✅ Improve systematically
- ✅ Prepare smarter using AI guidance

---

# 📷 Sample Output

- 📊 Skill Scores
- 📈 Readiness Percentage
- 📉 Performance Charts
- ⚠️ Weak Area Detection
- 🎯 Personalized Suggestions

---

# 🛠️ Installation & Setup

## 1️⃣ Clone Repository

```bash
git clone https://github.com/your-team/student-skill-gap-analyzer.git
cd student-skill-gap-analyzer
```

---

## 2️⃣ Create Virtual Environment

### 🔹 Linux / Mac

```bash
python3 -m venv venv
source venv/bin/activate
```

### 🔹 Windows

```bash
venv\Scripts\activate
```

---

## 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 4️⃣ Configure Environment Variables

Create a `.env` file:

```env
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_KEY=your-anon-key
```

---

## 5️⃣ Set Up Database

Run the SQL schema inside the **Supabase SQL Editor**.

```sql
# Copy contents from:
database/schema.sql

# Run inside Supabase dashboard
```

---

## 6️⃣ Generate Datasets

```bash
python data/create_datasets.py
```

---

## 7️⃣ Seed Database

```bash
python database/seed_data.py
```

---

## 8️⃣ Train ML Model

```bash
python -m ml.placement_model
```

---

## 9️⃣ Run the Application

```bash
streamlit run app.py
```

Open in browser:

```text
http://localhost:8501
```

---

# 📁 Project Structure

```bash
STUDENT_SKILL_GAP_ANALYSER/
│
├── app.py
├── requirements.txt
├── .env
├── .gitignore
│
├── config/
│   ├── __init__.py
│   └── supabase_client.py
│
├── data/
│   ├── create_datasets.py
│   ├── job_roles.csv
│   ├── skill_topics.csv
│   ├── skills.csv
│   ├── student_applications.csv
│   ├── student_skill_scores.csv
│   └── students.csv
│
├── database/
│   ├── schema.sql
│   └── seed_data.py
│
├── ml/
│   ├── __init__.py
│   ├── gap_engine.py
│   ├── placement_model.py
│   ├── recommender.py
│   ├── scoring.py
│   ├── similarity.py
│   ├── placement_model.pkl
│   └── scaler.pkl
│
├── pages/
│   ├── 1_Login.py
│   ├── 2_Profile.py
│   ├── 3_Skills.py
│   ├── 4_Credentials.py
│   ├── 5_Gap_Analysis.py
│   ├── 6_Roadmap.py
│   ├── 7_Tracker.py
│   └── 8_Progress.py
│
├── utils/
│   ├── __init__.py
│   ├── auth.py
│   ├── college_tier.py
│   ├── domain_relevance.py
│   └── helpers.py
│
└── venv/
```

---

# 🤝 Contributors

- Team Members
- Developers
- AI/ML Contributors

---

# 📜 License

This project is developed for:

- Educational Purposes
- Placement Assistance
- Skill Development

---
