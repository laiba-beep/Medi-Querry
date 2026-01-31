

# 🧠 Medi-Query

### Symptom-Based Disease Prediction System

**Medi-Query** is an AI-powered medical decision support system that predicts **possible diseases and their risk percentages** based on user-described symptoms.

This project combines **Machine Learning**, **Natural Language Processing (Biomedical NER)**, and a **Streamlit web interface**.

---

## 🚀 Features

* 🩺 Users describe symptoms in plain English
* 🧠 Biomedical Named Entity Recognition extracts medical symptoms
* 📊 A trained ML model predicts possible diseases
* 📈 Displays top disease predictions with probability (%)
* 🌐 Clean and interactive Streamlit-based UI

---

## 🧱 Project Structure

```
Medi-Query/
│
├── app/
│   ├── main.py              # Streamlit UI entry point
│   ├── services/
│   │   ├── ner.py           # Biomedical NER logic
│   │   ├── predictor.py    # Disease prediction logic
│   │   └── __init__.py
│   └── utils/
│
├── models/
│   ├── disease_model.pkl   # Trained RandomForest model
│   ├── symptom_list.pkl    # List of all symptoms
│   └── mlb.pkl             # MultiLabelBinarizer
│
├── data/
├── training/
├── requirements.txt
└── README.md
```

---

## 🤖 Models Used

### 🔹 Machine Learning

* **RandomForestClassifier**
* **MultiLabelBinarizer**
* Dataset: *Disease Prediction Using Symptoms (Kaggle)*

  * 41 diseases
  * 131 symptoms

### 🔹 NLP (Named Entity Recognition)

* **Model:** `d4data/biomedical-ner-all`
* Platform: **HuggingFace Transformers**
* Purpose: Extract medical symptoms from free-text user input

---

## 🛠️ Requirements

* **Python 3.11 (Required)**
* Operating System: Windows (recommended)

### 📦 Python Dependencies

```
numpy==1.26.4
scikit-learn==1.8.0
joblib==1.5.3
torch==2.1.2+cpu
transformers==4.57.3
streamlit==1.52.2
```

---

## ⚙️ Installation & Setup

### 1️⃣ Navigate to the project directory

```bash
cd Medi-Query
```

---

### 2️⃣ Create a virtual environment

```bash
python -m venv venv
```

---

### 3️⃣ Activate the virtual environment

**Windows:**

```bash
venv\Scripts\activate
```

---

### 4️⃣ Install dependencies

```bash
pip install -r requirements.txt
```

---

### 5️⃣ Run the application

```bash
streamlit run app\main.py
```

The application will open automatically in your browser at:

```
http://localhost:8501
```

---

## 🧪 Example Usage

**User Input:**

```
I have fever, headache, and nausea
```

**System Output:**

* Extracted Symptoms: `fever, headache, nausea`
* Predicted Diseases:

  * Malaria — 28%
  * Dengue — 19%
  * Flu — 15%
  * Typhoid — 10%

---

## ⚠️ Known Limitation

* The NER model sometimes extracts symptom names that do not exactly match the dataset symptom labels

  * Example:

    * `vomit` ≠ `vomiting`
    * `flue` ≠ `flu`
* Because of this, some predictions may appear similar across different inputs

🔧 **Future Improvement:** Implement a symptom normalization / mapping layer.

---

## 🎓 Academic Disclaimer

⚠️ This system is developed **for educational and research purposes only**.
It is **not intended for real medical diagnosis**.

---

## 👨‍💻 Authors / Contributors

* Project Name: **Medi-Query**
* Technologies Used:

  * Python
  * Scikit-Learn
  * HuggingFace Transformers
  * Streamlit

---

## 🔁 How to Run Again (After Restart)

```bash
cd Medi-Query
venv\Scripts\activate
streamlit run app\main.py
```

---

## 📌 Final Notes

To run this project on another system:

* Share the project folder (excluding `venv`)
* Ensure Python 3.11 is installed
* Follow the setup instructions above

---

