# Streamlit MCP Client

A simple Streamlit web app that lets you query different MCP (Multi-Context Processor) servers for topic-related resources or codebase summaries using OpenAI and Hugging Face APIs.

---

## Features

- **User-friendly UI:** Enter a topic and select an MCP server.
- **Server options:** Choose between DeepWiki and HuggingFace MCP servers.
- **OpenAI integration:** Uses OpenAI's GPT models to generate responses.
- **API key management:** Loads API keys securely from a `.env` file.
- **Custom styling:** Clean, modern interface with custom CSS.

---

## Requirements

- Python 3.8+
- [Streamlit](https://streamlit.io/)
- [OpenAI Python SDK](https://github.com/openai/openai-python)
- [python-dotenv](https://github.com/theskumar/python-dotenv)

---

## Setup

1. **Clone this repository:**
    ```sh
    git clone <your-repo-url>
    cd MCP
    ```

2. **Create and activate a virtual environment (optional but recommended):**
    ```sh
    python -m venv venv
    venv\Scripts\activate
    ```

3. **Install dependencies:**
    ```sh
    pip install -r requirements.txt
    ```

4. **Create a `.env` file in the project root:**
    ```
    OPENAI_API_KEY=your_openai_api_key
    HF_API_KEY=your_huggingface_api_key
    ```

---

## Usage

1. **Run the Streamlit app:**
    ```sh
    streamlit run app.py
    ```

2. **In your browser:**
    - Enter a topic of interest.
    - Select an MCP server (DeepWiki or HuggingFace).
    - Click "Generate Response" to get resources or summaries.

---

## File Structure

```
.
├── app.py
├── requirements.txt
└── .env
```

---

## Notes

- **API Quota:** Make sure your OpenAI account has sufficient quota. If you see a 429 error, check your [OpenAI usage and billing](https://platform.openai.com/account/usage).
- **Customization:** You can further style the UI by editing the CSS in `app.py`.

---

## License

MIT License

---

## Acknowledgements

- [Streamlit](https://streamlit.io/)
- [OpenAI](https://openai.com/)
- [Hugging Face](https://huggingface.co/)