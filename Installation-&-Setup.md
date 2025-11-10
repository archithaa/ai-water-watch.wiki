# Installation & Setup

This page explains how to run **AI Water Watch** locally or inside **Google Cloud Shell**, along with required dependencies and environment configuration.

---

## 1. Clone the Repository

```bash
git clone https://github.com/archithaa/ai-water-watch.git
cd ai-water-watch
```
---
## 2. Install Dependencies
Option A — Local Machine

Make sure you have Python 3.8+ installed.
```bash
pip install -r requirements.txt
```

If streamlit_folium is missing (older environments):
```bash
pip install streamlit-folium
```

Option B — Google Cloud Shell (Recommended)

Cloud Shell includes Python & Google authentication automatically.
```bash
pip install -r requirements.txt
gcloud services enable aiplatform.googleapis.com
```

No API keys are needed as Cloud Shell uses the default service account.
---
## 3. Running the Dashboard
Local Run
```bash
streamlit run app.py
```
Cloud Shell Run (recommended for demo)
```bash
streamlit run app.py --server.port 8080 --server.enableCORS false --server.enableXsrfProtection false
```

Open the External URL printed in Cloud Shell to view the app.

## 4. Using Vertex AI / Gemini

This project uses the Gemini Python SDK, which automatically authenticates when:

* You are in Cloud Shell, or
* You have run:
```bash
gcloud auth application-default login
```

No manual token is required.

If running locally outside Cloud Shell, ensure:
```bash
gcloud auth application-default login
gcloud config set project ai-water-watch-477615
```
5. Optional: Regenerate Synthetic Data

If you want to produce a fresh dataset:
```bash
python generate_data.py
```

This updates water_5states_300rows.csv.
