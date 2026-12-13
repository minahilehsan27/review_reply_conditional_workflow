# Review Reply Conditional Workflow

A small LangGraph learning project that classifies a customer review and routes it to a suitable response path. It demonstrates state, structured model output, and conditional edges in a Jupyter notebook.

## Workflow graph

![LangGraph conditional review workflow](assets/conditional_workflow.png)

The workflow first classifies the review as `positive` or `negative`:

- **Positive:** generate a warm thank-you response.
- **Negative:** diagnose the issue type, tone, and urgency, then generate an empathetic support response.

Both paths finish at `END`. The classifier and diagnosis use Pydantic schemas through LangChain structured output.

## Project files

```text
.
├── assets/
│   └── conditional_workflow.png
├── review_reply.ipynb
├── requirements.txt
├── .env.example
└── .gitignore
```

The notebook contains the workflow implementation and an example positive-review run. The graph image is exported from its rendered graph output.

## Run the notebook

You need Python, Jupyter support (for example, the VS Code Jupyter extension), and a [Groq API key](https://console.groq.com/keys).

In PowerShell, from the project directory:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
```

Add your key to `.env`:

```dotenv
GROQ_API_KEY=your_groq_api_key_here
```

Open `review_reply.ipynb` in VS Code, select the `.venv` Python interpreter as the notebook kernel, and run the cells in order. The notebook currently configures `openai/gpt-oss-120b` through Groq.

## What this project demonstrates

- Defining workflow state with `TypedDict`.
- Validating sentiment and diagnosis fields with Pydantic structured output.
- Routing from `find_sentiment` using `add_conditional_edges`.
- Handling positive and negative reviews with different node paths.
- Compiling and invoking a LangGraph workflow.

## Keep credentials private

Never commit `.env` or paste an API key into the notebook. The `.gitignore` excludes `.env`, virtual environments, and Python cache files; commit `.env.example` instead. Review `git status` before committing to confirm no credentials or other private data are staged.
