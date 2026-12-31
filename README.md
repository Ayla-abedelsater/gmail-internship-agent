# Gmail Internship Monitor

A personal AI-powered agent that monitors a Gmail inbox, evaluates internship emails, matches opportunities against a user-provided skills profile, applies Gmail labels, and presents results in a Streamlit dashboard.

## Features

- Periodically checks Gmail for new messages using browser automation.
- Classifies opportunities against a customizable profile using semantic retrieval (RAG).
- Uses an LLM provider when configured, with a rule-based fallback.
- Flags potentially suspicious internship messages.
- Applies labels in Gmail, including AI/ML, Research, Software Engineering, Embedded Systems, DevOps, and Scam Risk.
- Provides a Streamlit dashboard with email summaries, matching evidence, risk indicators, and history Q&A.

## Architecture

- `gmail_agent.py`: monitoring orchestrator and history management.
- `read_emails.py`, `apply_labels.py`: Gmail reading and labeling workflows.
- `classifier.py`, `cv_match.py`, `scam_scorer.py`, `llm.py`: classification, semantic matching, risk signals, and LLM integration.
- `streamlit_app.py`: dashboard.
- `plan.txt`: local candidate-profile input. Replace the template with your own information before running.

## Requirements

- Python 3.11+
- Google Chrome
- A Gmail account
- An optional LLM provider credential (Anthropic or OpenAI) for LLM-based classification and chat

## Setup (Windows)

```powershell
git clone https://github.com/Ayla-abedelsater/gmail-internship-agent.git
cd gmail-internship-agent

python -m venv venv
venv\Scripts\activate
python -m pip install -r requirements.txt
python -m playwright install chromium
```

Set one provider credential in your environment if you want the LLM path:

```powershell
$env:ANTHROPIC_API_KEY = "your-key"
# or
$env:OPENAI_API_KEY = "your-key"
```

Do not commit API keys, browser profiles, Gmail data, or local environment files.

## Configure your profile

Edit `plan.txt` and replace the template with your own skills, interests, preferred internship types, and project experience. Avoid adding private information that is not needed for matching.

## Run

Start the dashboard:

```powershell
python -m streamlit run streamlit_app.py
```

Open the local URL printed by Streamlit (usually `http://localhost:8501`) and use the sidebar to start and stop the agent.

You can also run the monitor directly:

```powershell
python -u gmail_agent.py
```

## Privacy and security

- Gmail access is performed locally through the browser session; sign in manually.
- Keep API credentials in environment variables.
- Runtime email history and account configuration are local files and are excluded by `.gitignore`.
- Review permissions and behavior before using the agent with a personal inbox.

## Limitations

- Gmail's interface may change and require updates to browser selectors.
- LLM output can be incorrect; review classifications before relying on them.
- Scam indicators are informational and are not a guarantee that a message is safe or fraudulent.

## Developer

Developed by **Ayla Abedelsater**.

