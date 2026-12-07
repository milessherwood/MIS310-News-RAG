# MIS 310 — News RAG / AI Summarizer

This repository contains my Week 11 two-API retrieval-augmented generation (RAG) assignment for MIS 310 at Central Connecticut State University.

## Project Overview

The Python application asks the user for a news topic, retrieves related articles using NewsAPI, and sends the retrieved content to an AI model through OpenRouter to generate an evidence-based summary.

## Features

- Accepts a news topic from the user.
- Retrieves news articles using the NewsAPI service.
- Extracts titles, descriptions, and source names from responses.
- Generates a summary using OpenRouter.
- Asks the model to rely on the retrieved articles and identify sources.
- Handles common network, API, and response errors.

## Technologies Used

- Python
- Requests library
- NewsAPI
- OpenRouter API
- JSON API responses

## How to Run

1. Download `Miles_Sherwood_Week11_RAG_Updated.py`.
2. Install the required library with `python -m pip install -r requirements.txt`.
3. Obtain your own NewsAPI and OpenRouter API keys.
4. In your local copy of the Python file, replace `YOUR_NEWSAPI_KEY` and `YOUR_OPENROUTER_API_KEY` with your own keys.
5. Run `python Miles_Sherwood_Week11_RAG_Updated.py` and enter a topic.

**Security:** Never commit or share a copy of the file containing your real API keys. The public repository includes placeholders only.

## What I Learned

This assignment helped me understand API requests and responses, using two services together, grounding AI output in retrieved information, and handling errors when working with web APIs.

## Acknowledgment

Based on the course's Week 11 two-API RAG starter exercise.
