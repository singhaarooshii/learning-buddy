# AI Learning Buddy 🎓

A simple Streamlit app powered by Google's Gemini API. Pick a topic, choose an
activity (explanation, real-life example, quiz, or open Q&A), and get an
AI-generated response.

## Features

- **Explain Concept** — beginner-friendly explanation of any topic
- **Real-Life Example** — a simple real-world example
- **Generate Quiz** — 5 multiple-choice questions with answers
- **Ask Anything** — free-form question to the model

## Setup

### 1. Clone the repo

```bash
git clone https://github.com/<your-username>/ai-learning-buddy.git
cd ai-learning-buddy
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Get a Gemini API key

Grab a free key from [Google AI Studio](https://aistudio.google.com/app/apikey).

### 4. Set your API key

Copy the example env file and add your key:

```bash
cp .env.example .env
# then edit .env and paste your key
```

Then export it before running (or use a tool like `python-dotenv` / your
shell's `.env` loading):

```bash
export GEMINI_API_KEY=your-gemini-api-key-here   # macOS/Linux
set GEMINI_API_KEY=your-gemini-api-key-here       # Windows (cmd)
```

### 5. Run the app

```bash
streamlit run app.py
```

The app will open at `http://localhost:8501`.

## Running in Google Colab

If you'd rather run this from Colab instead of locally:

```python
!pip install -q streamlit pyngrok google-generativeai

import os
os.environ["GEMINI_API_KEY"] = "your-key-here"  # or use Colab's secrets manager

!nohup streamlit run app.py --server.port 8501 &

from pyngrok import ngrok
ngrok.set_auth_token("your-ngrok-token-here")
public_url = ngrok.connect(8501)
print(public_url)
```

⚠️ Never commit API keys or auth tokens to this repo — use environment
variables or Colab's built-in Secrets manager instead.

## Tech Stack

- [Streamlit](https://streamlit.io/) — UI
- [Google Generative AI SDK](https://ai.google.dev/) — Gemini 2.5 Flash model
- [pyngrok](https://pyngrok.readthedocs.io/) — optional, for tunneling out of Colab

## License

MIT
