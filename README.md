# 🧠 EQ AI: Emotional Intelligence and Decision Engine

**Objective:** A professional grade, local first AI system designed to predict emotional states from messy journal reflections and biological signals, providing real time actionable mental health guidance.

## 🛠️ Setup Instructions

This project runs entirely on local hardware to ensure absolute user privacy. No external APIs are required to run this at all.

1. **Environment:** Python 3.8 and above (Tested on 3.13)
2. **Install Dependencies:**
   ```bash
   pip install pandas numpy scikit_learn xgboost sentence_transformers
   ```

**Model Assets:** The all MiniLM L6 v2 transformer will automatically download to your local cache on the very first run.

### 💡 The Approach: Hybrid Feature Fusion

Standard sentiment analysis often fails on short or contradictory inputs (for example, saying "I am fine" while feeling stressed). My approach uses a concept called Multi Modal Reasoning:

* **Linguistic Signal:** Semantic embeddings with 384 dimensions capture the true vibe of the text.
* **Contextual Signal:** Sleep, stress, and energy levels act as the ground truth to anchor the prediction.

### ⚙️ Feature Engineering

To handle messy real world data smoothly, I implemented the following techniques:

* **Semantic Vectorization:** I used SentenceTransformer to transform unstructured reflections into beautiful mathematical maps.
* **Standardization:** I applied StandardScaler to biological signals so that sleep hours (zero to ten) and duration (zero to sixty) perfectly share the same scale for our model.
* **Imputation:** I used median imputation for missing numerical values to ensure the system is up and running smoothly all the time.

### 🤖 Model Choice: XGBoost (The Why)

I chose XGBoost for both classification, dealing with the emotional state, and regression, measuring the intensity. There are three great strategic reasons for this:

* **Efficiency:** It is extremely lightweight and perfect for mobile or edge deployment.
* **Robustness:** It natively handles tabular data and random noise much better compared to deep neural networks.
* **Explainability:** It allows us to analyze feature importance. This ensures we can easily justify exactly why the AI recommended a highly specific action to the user.

### 🚀 How to Run

1. Place your `train.csv` and `test.csv` files right in the root directory.
2. Open up your Notebook file.
3. Run all the cells! The pipeline will happily take care of the rest:
   * Vectorizing the text and scaling the metadata.
   * Training both the state and intensity models.
   * Running the decision engine to map out actions and timing.
   * Generating the final `predictions.csv` file for you.

### 🎯 Evaluation Highlights

* **Uncertainty Handling:** Included an exact uncertain flag with a threshold to absolutely prevent confident but wrong advice.
* **Decision Logic:** The system dynamically maps over nine different actions, like Yoga, Deep Work, or Box Breathing, checking the time of day and user energy levels.
* **Privacy First:** The system is completely offline. Absolutely no data will ever leave your local environment!