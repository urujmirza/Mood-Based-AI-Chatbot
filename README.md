# Mood-Based AI Chatbot

An interactive AI chatbot that generates responses based on user-selected AI personalities using Mistral AI, LangChain, and Streamlit.

## Project Overview

This project demonstrates the development of a personality-driven conversational AI application using a Large Language Model (LLM) and prompt engineering.

The chatbot allows users to interact with different AI personalities while maintaining conversation history for context-aware responses.

## Features

- Multiple AI personalities
- Personality-based response generation
- Context-aware conversations
- Conversation history management
- Command-line chatbot
- Interactive Streamlit interface
- Reset chat functionality
- Environment-based API key configuration

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Mistral AI | LLM-based response generation |
| LangChain | LLM integration and message handling |
| Streamlit | Interactive user interface |
| Python-dotenv | Environment variable management |
| Prompt Engineering | AI personality customization |
| Session State | Conversation history management |

## Model Configuration

- Model: Mistral Small (`mistral-small-2506`)
- Temperature: 0.9
- Prompting: Personality-specific system prompts
- Conversation context: SystemMessage, HumanMessage and AIMessage

## AI Personalities

### Streamlit Application

- Angry Mode: Generates aggressive and impatient responses.
- Funny Mode: Generates humorous responses and jokes.
- Sad Mode: Generates emotional and melancholic responses.

### Command-Line Application

- Happy Mode
- Funny Mode
- Sad Mode

## System Workflow

```text
User selects AI personality
           |
           v
Personality-specific system prompt
           |
           v
User input and conversation history
           |
           v
LangChain message processing
           |
           v
Mistral AI model
           |
           v
Personality-based response
           |
           v
Display response and update chat history
```

## Project Structure

```text
Mood-Based-AI-Chatbot/
|
|-- src/
|   |-- basic_chat.py
|   |-- cli_chatbot.py
|   |-- streamlit_app.py
|
|-- images/
|-- requirements.txt
|-- .gitignore
|-- .env.example
|-- README.md
```

## Implementation

The project consists of three stages:

### 1. Basic LLM Interaction

`basic_chat.py` demonstrates basic interaction with the Mistral AI model through LangChain.

### 2. Command-Line Chatbot

`cli_chatbot.py` implements a terminal-based chatbot with personality selection and conversation history.

### 3. Streamlit Application

`streamlit_app.py` provides an interactive web interface with personality selection, chat history, and reset functionality.

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/urujmirza/Mood-Based-AI-Chatbot.git
cd Mood-Based-AI-Chatbot
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Configure API key

Create a `.env` file in the project root directory using `.env.example` as a reference.

```env
MISTRAL_API_KEY=your_mistral_api_key_here
```

Obtain your API key from the Mistral AI platform.

Never share or commit your actual API key.

## How to Run

### Basic LLM Interaction

```bash
python src/basic_chat.py
```

### Command-Line Chatbot

```bash
python src/cli_chatbot.py
```

### Streamlit Application

```bash
streamlit run src/streamlit_app.py
```

Open the local URL displayed in the terminal to interact with the chatbot.

## Project Screenshots

### Basic LLM Interaction

![Basic Chat](images/chat_file_screenshot.png)

### Command-Line Chatbot

![CLI Chatbot](images/chatbot_file_screenshot.png)

### Streamlit Interface

![Streamlit Interface](images/UIchatbot_file_screenshot.png)

![Chatbot Interaction](images/UIchatbot_file_screenshot2.png)

![Chatbot Output](images/UIchatbot_file_screenshot3.png)

## Learning Outcomes

- Integration of Large Language Models using APIs
- Prompt engineering for AI personality customization
- Context-aware conversation management
- LangChain message handling
- Interactive AI application development using Streamlit
- Secure API key configuration

## Limitations

- Requires an active internet connection and a valid Mistral API key.
- Response quality depends on the underlying language model.
- Conversation history is not permanently stored.
- The application does not currently perform emotion detection from user input.

## Future Enhancements

- Automatic user emotion detection
- Additional AI personalities
- Persistent conversation storage
- Voice-based interaction
- Improved error handling
- Cloud deployment

## Author

**Uruj Mirza**

MSc Artificial Intelligence and Machine Learning

Jamia Millia Islamia

[GitHub Profile](https://github.com/urujmirza)
