# Ollama CLI Chatbot

A small Python command-line chatbot that talks to a local Ollama model (`phi3:mini`) and keeps conversation history.

## Requirements

- Python 3
- [Ollama](https://ollama.com) running locally
- The `phi3:mini` model: `ollama pull phi3:mini`
- Python package: `pip install -r requirements.txt`

## Run

```bash
python chatbot.py
```

Type `exit` or `quit` to stop.

## Status

Early prototype. Streaming-response handling still needs work.