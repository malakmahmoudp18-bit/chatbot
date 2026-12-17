# Vodafone Business Navigation Assistant

## Project Overview
A Python-based chatbot prototype developed during the Vodafone Promo Engine internship.

The chatbot helps users navigate the Vodafone Business platform by answering questions using a predefined Knowledge Base.

## Technologies Used
- Python
- Ollama
- Qwen 2.5 (7B)
- JSON
- VS Code

## How It Works
1. The user submits a question through the chatbot.
2. Python retrieves the Knowledge Base.
3. The question and relevant knowledge are sent to the locally running Ollama model.
4. The model generates a response based strictly on the available Knowledge Base.
5. If the requested information is unavailable, the chatbot provides a predefined fallback response.

## Requirements
- Python
- Ollama
- Qwen 2.5 (7B)

## Running the Project
1. Install the required Python dependencies.
2. Install Ollama and download the Qwen 2.5 (7B) model.
3. Start the Ollama service.
4. Run `AgentTest.py`.

## Note
This is a prototype developed for internship purposes.
