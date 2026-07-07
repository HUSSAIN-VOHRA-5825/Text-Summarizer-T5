# Text Summarizer using T5 Transformer

This project implements a text summarizer web application and includes a training notebook. It fine-tunes a Hugging Face **T5 (Text-to-Text Transfer Transformer)** model on the **SAMSum dataset** (dialogue summaries) and provides a fast web-based interface for summarizing new conversations.

---

## Project Structure

```text
Transformer/
│
├── TextSummarizerApp/          # Web Application folder
│   ├── app.py                  # FastAPI Backend API
│   ├── index.html              # Frontend UI (HTML + Tailwind/Modern UI styles)
│   ├── style.css               # Styling for the Frontend
│   └── saved_summary_model/    # Local directory to store model files (Excluded from Git)
│
├── results/                    # Directory for training checkpoint results (Excluded from Git)
├── saved_summary_model/        # Trained model files at root (Excluded from Git)
├── samsum-train.csv            # SAMSum training dataset (Excluded from Git)
├── samsum-validation.csv       # SAMSum validation dataset (Excluded from Git)
├── samsum-test.csv             # SAMSum test dataset (Excluded from Git)
├── text_summarizer.ipynb       # Jupyter Notebook for fine-tuning T5
├── .gitignore                  # Git ignore rules (excludes heavy models & datasets)
├── requirements.txt            # Python dependencies
└── README.md                   # Project documentation
```

---

## Installation & Setup

1. **Clone the repository**:
   ```bash
   git clone <your-repository-url>
   cd Transformer
   ```

2. **Set up a Virtual Environment (Optional but recommended)**:
   ```bash
   python -m venv venv
   # On Windows:
   venv\Scripts\activate
   # On macOS/Linux:
   source venv/bin/activate
   ```

3. **Install Dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

---

## Model Weights & Git Limit Notice

> [!IMPORTANT]
> The fine-tuned model weight file `model.safetensors` (~230 MB) exceeds GitHub's individual file upload limit of 100 MB. As a result, it is excluded from Git via `.gitignore`.
> 
> To run this application:
> - **Locally**: Ensure the fine-tuned model files (from `saved_summary_model/`) are copied or trained locally and placed inside the `TextSummarizerApp/saved_summary_model/` folder.
> - **Alternatively**: You can upload the model weights to the Hugging Face Model Hub, and load them in `app.py` via `from_pretrained("username/model-name")`.

---

## Running the Web Application

1. Navigate to the `TextSummarizerApp` directory:
   ```bash
   cd TextSummarizerApp
   ```

2. Start the FastAPI server using Uvicorn:
   ```bash
   python -m uvicorn app:app --reload
   ```

3. Open your browser and navigate to:
   [http://127.0.0.1:8000](http://127.0.0.1:8000)

4. Paste your conversation/dialogue in the text area and click **Summarize** to generate a summary.

---

## Model Training

The training workflow is located in `text_summarizer.ipynb`.
To run/tweak the training:
1. Make sure the dataset CSVs (`samsum-train.csv`, `samsum-validation.csv`) are in the root directory.
2. Launch Jupyter Notebook or VS Code to run `text_summarizer.ipynb`.
3. Running all cells will train the T5 model and output the trained files into `saved_summary_model/`.
