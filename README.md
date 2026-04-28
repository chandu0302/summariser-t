# Text Summarizer

A simple web-based text summarization app built with **FastAPI** and **Hugging Face Transformers**.

## Project structure

- `app.py` — FastAPI application and summarization logic
- `index.html` — user interface for submitting text and viewing summaries
- `saved_summary_model/` — local T5 model files used for generation

## Requirements

- Python 3.9+
- `fastapi`
- `uvicorn`
- `transformers`
- `torch`
- `jinja2`

## Installation

1. Create and activate a virtual environment:

```bash
python -m venv venv
venv\Scripts\activate
```

2. Install dependencies:

```bash
pip install fastapi uvicorn transformers torch jinja2
```

3. Ensure the `saved_summary_model/` folder exists with the model files:
- `config.json`
- `generation_config.json`
- `model.safetensors`
- `tokenizer_config.json`
- `tokenizer.json`

## Run the app

From the project directory:

```bash
uvicorn app:app --reload
```

Then open:

```text
http://127.0.0.1:8000
```

## Usage

- Enter or paste text into the textarea
- Click **Summarize**
- The generated summary appears below **Content Summary**

## Notes

- The app uses the local `saved_summary_model` directory for both the tokenizer and the model.
- The app chooses GPU (`cuda`) or Apple Silicon (`mps`) if available, otherwise it uses CPU.
