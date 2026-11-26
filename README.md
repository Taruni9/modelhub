# ModelHub: Cloud-Based ML Model Serving & Lifecycle Platform

[![Live Demo](https://img.shields.io/badge/Live_Demo-modelhub--silk.vercel.app-6366f1?style=for-the-badge&logo=vercel)](https://modelhub-silk.vercel.app)
[![API Docs](https://img.shields.io/badge/REST_API-Swagger_UI-009688?style=for-the-badge&logo=fastapi)](https://modelhub-backend.onrender.com/docs)
[![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python)](https://python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115+-009688?style=for-the-badge&logo=fastapi)](https://fastapi.tiangolo.com)
[![React](https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react)](https://react.dev)
[![Vite](https://img.shields.io/badge/Vite-5+-646CFF?style=for-the-badge&logo=vite)](https://vitejs.dev)
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-1.5+-F7931E?style=for-the-badge&logo=scikit-learn)](https://scikit-learn.org)

> **ModelHub** is a unified, cloud-native machine learning serving and lifecycle management platform designed to eliminate the friction between training models in local environments and serving them as high-throughput, production-ready REST APIs.

Developed as part of **Design Thinking & Product Innovation (Batch 12)** at **Gayatri Vidya Parishad College of Engineering for Women (GVPW)**, ModelHub solves fragmented workflows by automating dataset inspection, preprocessing, model training, versioned registry tracking, and dynamic real-time inference.

---

## 📑 Table of Contents

- [Live Deployments](#-live-deployments)
- [Design Thinking Context](#-design-thinking-context)
- [Key Features](#-key-features)
- [System Architecture](#-system-architecture)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Local Development Setup](#-local-development-setup)
- [API Endpoints Reference](#-api-endpoints-reference)
- [Model Verification & Test Scenarios](#-model-verification--test-scenarios)
- [Project Team & Guidance](#-project-team--guidance)

---

## 🌐 Live Deployments

| Component | Platform | URL | Status |
|---|---|---|---|
| **Frontend Web Console** | **Vercel** | [modelhub-silk.vercel.app](https://modelhub-silk.vercel.app) | ![Active](https://img.shields.io/badge/Status-Live-success) |
| **Backend REST API** | **Render** | `https://modelhub-backend.onrender.com` | ![Active](https://img.shields.io/badge/Status-Live-success) |
| **API Documentation** | **Swagger / OpenAPI** | [Interactive Swagger UI](https://modelhub-backend.onrender.com/docs) | ![Docs](https://img.shields.io/badge/Docs-Swagger-blue) |

---

## 💡 Design Thinking Context

ModelHub was conceptualized and refined across the 5 stages of Stanford's Design Thinking framework:

```
[Empathize] ───► [Define] ───► [Ideate] ───► [Prototype] ───► [Test & Iterate]
```

1. **Empathize**: Surveyed student ML developers and researchers ($n = 6$). Key pain points identified:
   - Manual preprocessing is tedious and error-prone (rated **4.67 / 5** difficulty).
   - Writing custom REST API wrapper servers is complex (rated **4.50 / 5** friction).
   - Version tracking across local folders causes breaking dependency mismatches (**4.33 / 5**).
2. **Define**: *"Students and ML developers need an all-in-one platform to inspect raw CSVs, auto-preprocess features, train models, manage versions, and execute real-time REST predictions without DevOps barriers."*
3. **Ideate**: Explored alternatives (Jupyter notebooks, manual Flask scripts, enterprise cloud MLOps). Selected a lightweight, zero-credit-card decoupled web architecture (React + FastAPI).
4. **Prototype**: Implemented a 4-layer modular system with automated Scikit-Learn pipelines, stateless JWT authorization, and dynamic schema-driven inference forms.
5. **Test**: Tested with Iris classification and House Price regression datasets. A/B testing revealed a **54% reduction in inference decision time** (19s vs 41s) and a **92% task success rate**.

---

## ✨ Key Features

### 1. 🔐 User Authentication & Multi-Tenant Isolation
- Complete user registration and login workflows.
- Salted cryptographic password hashing with **PBKDF2-SHA256**.
- Stateless **JWT (JSON Web Tokens)** Bearer authorization protecting all endpoints.
- Strict multi-tenancy: users can only manage their own datasets, registered models, and prediction logs.

### 2. 📊 Automated CSV Inspection & Preprocessing
- Upload raw `.csv` datasets and get instant schema inspection (row counts, column types, missing values, and unique counts).
- Heuristic target column auto-suggestion based on column naming patterns.
- Automated data transformations:
  - Missing value imputation (`SimpleImputer` using median/mean strategy).
  - Categorical feature encoding (`OneHotEncoder` / `LabelEncoder`).
  - Feature scaling (`StandardScaler`).

### 3. 🤖 In-Browser Training Engine
- Train models directly from uploaded CSV datasets without writing code:
  - **Classification**: Logistic Regression, Random Forest Classifier.
  - **Regression**: Linear Regression, Random Forest Regressor.
- Returns industry-standard evaluation metrics:
  - Classification: **Accuracy**, **F1-Score**, Precision, Recall.
  - Regression: **R² Score**, **RMSE** (Root Mean Squared Error), **MAE** (Mean Absolute Error).

### 4. 📦 Pre-Trained Model Registration
- Upload existing `.joblib` or `.pkl` pre-trained model artifacts.
- Define JSON input schemas specifying expected feature names and types.
- Automatic version incrementing (`v1.0.0`, `v1.0.1`, etc.).

### 5. ⚡ Dynamic Real-Time Prediction UI
- The UI dynamically generates form fields matching the exact feature schema of the selected model.
- Instant client-side validation prevents malformed payloads.
- Sub-second inference execution via backend REST API.

### 6. 📈 Model Registry & Analytics
- Centralized model inventory with status indicators (Active / Archived).
- Complete prediction audit history: records timestamp, input feature vector, and predicted output.
- Recharts-powered analytics dashboard showing inference volume and model usage breakdown.

---

## 🏗️ System Architecture

ModelHub uses a decoupled, four-tier architecture designed for scalability, zero-cost cloud deployment, and clean separation of concerns:

```
┌────────────────────────────────────────────────────────────────────────┐
│               LAYER 1: PRESENTATION & CLIENT INTERFACE                 │
│               React 18 + Vite SPA  •  Deployed on Vercel CDN           │
│  [User Auth]  │  [CSV Inspector]  │  [Dynamic Form]  │  [Analytics]    │
└───────────────────────────────────┬────────────────────────────────────┘
                                    │ HTTPS + JWT Bearer Tokens
┌───────────────────────────────────▼────────────────────────────────────┐
│              LAYER 2: APPLICATION SERVICES & REST API                  │
│              FastAPI (Python 3.12)  •  Deployed on Render              │
│   • /api/auth       : Registration, Login & JWT Token Issuance         │
│   • /api/datasets   : CSV Parsing, Data Profiling & Automated Training │
│   • /api/models     : Model Upload, Dynamic Inference & Analytics Logs │
└───────────────────────────────────┬────────────────────────────────────┘
                                    │ Memory / In-Process Pipeline
┌───────────────────────────────────▼────────────────────────────────────┐
│            LAYER 3: MACHINE LEARNING & PREPROCESSING ENGINE            │
│               Scikit-Learn Pipelines  •  Pandas Dataframes             │
│   • Preprocessors : SimpleImputer, StandardScaler, OneHotEncoder       │
│   • Algorithms    : Random Forest, Logistic / Linear Regression        │
│   • Evaluators    : Accuracy, F1-Score, RMSE, MAE, R²                  │
└───────────────────────────────────┬────────────────────────────────────┘
                                    │ SQLAlchemy ORM & Joblib I/O
┌───────────────────────────────────▼────────────────────────────────────┐
│               LAYER 4: PERSISTENCE & CLOUD STORAGE                     │
│   • SQLite Database (`ml_platform.db`) via SQLAlchemy ORM              │
│   • Model Artifact Storage: Compressed `.joblib` serialized pipelines  │
│   • Cloud Extensibility: AWS S3 backend adapter ready (boto3)          │
└────────────────────────────────────────────────────────────────────────┘
```

---

## 🛠️ Tech Stack

### Frontend
- **Framework**: React 18 with Vite
- **Styling**: Modern Responsive CSS & Tailwind Utility Classes
- **Data Visualization**: Recharts (Interactive usage and metrics charts)
- **Icons**: Lucide React
- **HTTP Client**: Axios (with automated JWT Bearer request interceptors)
- **Hosting**: Vercel Global Edge CDN

### Backend & API
- **Framework**: FastAPI (Asynchronous high-concurrency Python REST API)
- **ASGI Server**: Uvicorn
- **Data Validation**: Pydantic v2
- **Authentication**: PyJWT / Python-Jose with PBKDF2 password hashing (Passlib)
- **Hosting**: Render Cloud Web Services

### Machine Learning & Data Processing
- **Core ML**: Scikit-Learn (Pipelines, Estimators, Metrics)
- **Data Manipulation**: Pandas & NumPy
- **Serialization**: Joblib
- **Cloud Storage SDK**: Boto3 (AWS S3 ready)

### Database & ORM
- **Database**: SQLite (Zero-configuration file DB)
- **ORM**: SQLAlchemy 2.0 (Declarative models with automatic schema migrations)

---

## 📁 Project Structure

```
dpti/
├── backend/
│   ├── app/
│   │   ├── api/
│   │   │   ├── auth.py             # User signup, login & JWT token verification
│   │   │   ├── datasets.py         # CSV file inspection and automated training
│   │   │   └── models.py           # Model registration, inference, and analytics
│   │   ├── services/
│   │   │   ├── model_service.py    # Scikit-learn pipeline builder & prediction runner
│   │   │   └── storage_service.py  # Local & AWS S3 artifact management
│   │   ├── config.py               # Environment configuration and secrets
│   │   ├── database.py             # SQLAlchemy engine & session factory
│   │   ├── main.py                 # FastAPI application factory & CORS configuration
│   │   ├── models.py               # ORM models (User, ModelArtifact, PredictionRecord)
│   │   └── schemas.py              # Pydantic request/response schemas
│   ├── uploads/                    # Persisted .joblib model artifact files
│   ├── ml_platform.db              # SQLite application database
│   └── requirements.txt            # Python dependencies
│
├── frontend/
│   ├── src/
│   │   ├── assets/                 # Brand assets and images
│   │   ├── App.jsx                 # Single-page application & routing state
│   │   ├── main.jsx                # React root mount
│   │   ├── App.css                 # Application styles
│   │   └── index.css               # Base layout & font configurations
│   ├── package.json                # Frontend package dependencies
│   ├── vite.config.js              # Vite bundler configuration
│   └── vercel.json                 # Vercel SPA routing rewrites
│
├── sample_models/                  # Ready-to-test sample ML models
│   ├── iris_classifier.joblib      # Multi-class Iris flower classifier
│   ├── salary_predictor.joblib     # Linear experience-to-salary regressor
│   └── diabetes_regressor.joblib   # Diabetes progression regressor
│
├── render.yaml                     # Infrastructure-as-code for Render cloud deploy
├── DEPLOYMENT_GUIDE.md             # Step-by-step zero-cost cloud deployment guide
└── README.md                       # Project documentation
```

---

## 🚀 Local Development Setup

Follow these steps to run ModelHub locally on your machine:

### Prerequisites
- **Python**: Version 3.10 or higher
- **Node.js**: Version 18.0 or higher
- **Git**

### 1. Clone the Repository
```bash
git clone https://github.com/Taruni9/modelhub.git
cd modelhub
```

### 2. Backend Setup
```bash
# Navigate to backend directory
cd backend

# Create and activate a Python virtual environment
python -m venv venv

# On Windows:
venv\Scripts\activate
# On macOS/Linux:
# source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Start the FastAPI development server
uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```
Backend will be live at `http://127.0.0.1:8000`.  
Interactive API documentation will be available at `http://127.0.0.1:8000/docs`.

### 3. Frontend Setup
Open a new terminal window:
```bash
# Navigate to frontend directory
cd frontend

# Install dependencies
npm install

# Start the Vite development server
npm run dev
```
Frontend will be live at `http://localhost:5173`.

---

## 📡 API Endpoints Reference

All endpoints (except auth registration/login) require the `Authorization: Bearer <JWT_TOKEN>` header.

### Authentication
- `POST /api/auth/register` — Create a new user account.
- `POST /api/auth/login` — Authenticate and receive a JWT access token.
- `GET /api/auth/me` — Retrieve current authenticated user profile.

### Datasets & Automated Training
- `POST /api/datasets/inspect` — Upload CSV to get summary statistics and column profiles.
- `POST /api/datasets/train` — Upload CSV, choose task (`classification` or `regression`) and train a Scikit-Learn pipeline.

### Model Registry & Serving
- `GET /api/models` — List all registered models owned by the authenticated user.
- `POST /api/models/upload` — Upload an existing `.joblib` model artifact with schema definition.
- `GET /api/models/{model_id}` — Get model details, metrics, and expected schema.
- `POST /api/models/{model_id}/predict` — Run real-time inference on input features.
- `GET /api/models/{model_id}/predictions` — Retrieve historical prediction records.
- `GET /api/models/analytics/summary` — Aggregate analytics (total models, inference calls, success rate).

---

## 🧪 Model Verification & Test Scenarios

The platform was verified against multiple benchmark machine learning tasks:

| Test Scenario | Input Data | Target | Model Type | Observed Metrics | Result |
|---|---|---|---|---|---|
| **Iris Flower Classification** | 4 numeric features (`sepal_length`, `sepal_width`, `petal_length`, `petal_width`) | `species` | Random Forest Classifier | Accuracy: **100%**, F1: **1.00** | ✅ Passed |
| **House Price Regression** | 1 feature (`area = 1500`) | `price` | Linear Regression Pipeline | $R^2 = 0.9375$, $\text{RMSE} = 4.4965$ | ✅ Predicted **59.08** |
| **Categorical Preprocessing** | Unseen categorical string values in CSV | Various | `OneHotEncoder` Pipeline | Zero runtime errors; clean automated imputation | ✅ Passed |
| **Multi-Tenant Security** | Cross-user model query without JWT token | N/A | REST Security Dependency | `401 Unauthorized` / Strict user isolation | ✅ Enforced |

---

## 👥 Project Team & Guidance

Developed by **Batch - 12**, Department of Computer Science & Engineering, **Gayatri Vidya Parishad College of Engineering for Women (GVPW)**:

| Name | Roll Number | Role |
|---|---|---|
| **J. Taruni** | `323103210087` | Full-Stack Architecture, ML Pipeline Integration & Cloud Deployment |
| **K. Thanmaya** | `323103210098` | Dataset Preprocessing Engine & API Development |
| **K. Meghana** | `323103210096` | Model Registry, Schema Validation & Database Architecture |
| **K. Kaveri** | `323103210108` | Frontend UI/UX, Dynamic Forms & A/B Testing |

### Guided By:
**Dr. G. Sankara Rao**, Associate Professor  
Department of Computer Science & Engineering  
Gayatri Vidya Parishad College of Engineering for Women, Visakhapatnam

---

## 📄 License
This project is open-source and available under the [MIT License](LICENSE).
