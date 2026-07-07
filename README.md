# Text Summarizer using T5

This project fine-tunes a **T5 Transformer** model on the **SAMSum dataset** (dialogue summaries) and provides a **FastAPI** web interface to summarize new conversations.

---

## Setup & Installation

1. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

2. **Note on Model Weights**:
   The model weights (`model.safetensors` ~230 MB) exceed GitHub's 100MB limit and are ignored. Ensure you copy your trained model files into `TextSummarizerApp/saved_summary_model/` before running.

---

## Running the Web App

1. Navigate to the app directory:
   ```bash
   cd TextSummarizerApp
   ```

2. Start the server:
   ```bash
   python -m uvicorn app:app --reload
   ```

3. Open [http://127.0.0.1:8000](http://127.0.0.1:8000) in your browser.

---

## Training the Model

Run all cells in the Jupyter notebook `text_summarizer.ipynb` to retrain the model. Ensure the dataset CSVs (`samsum-train.csv`, `samsum-validation.csv`) are in the root directory.
