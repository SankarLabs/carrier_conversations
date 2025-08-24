---
title: myspace
app_file: app.py
sdk: gradio
sdk_version: 5.43.1
---
# Personal Website Chatbot

A Gradio-based chatbot application that impersonates the owner using their LinkedIn profile and personal summary to answer questions about their background, skills, and experience.

## Features

- **AI-Powered Conversations**: Uses OpenAI's GPT-4o-mini model with function calling
- **Lead Capture**: Automatically records user contact information and notes
- **Unknown Question Tracking**: Records questions the bot cannot answer for continuous improvement
- **Real-time Notifications**: Sends Pushover notifications for user interactions
- **Web Interface**: Clean Gradio chat interface accessible via web browser

## Quick Start

1. **Clone and navigate to the repository**
   ```bash
   git clone <repository-url>
   cd carrier_conversations
   ```

2. **Set up virtual environment and install dependencies**
   ```bash
   python3 -m venv venv
   source venv/bin/activate
   pip install -r requirements.txt
   ```

3. **Set up environment variables**
   ```bash
   cp .env.example .env
   # Edit .env with your actual API keys
   ```

4. **Add your profile data**
   - Create `documents/` directory
   - Add `documents/linkedin.pdf` (LinkedIn profile export)
   - Add `documents/summary.txt` (personal summary text)

5. **Run the application**
   ```bash
   
   python app.py
   ```

The chatbot will be available at the URL shown in the terminal (typically `http://127.0.0.1:7860`).

## Configuration

### Environment Variables

- `OPENAI_API_KEY`: Your OpenAI API key for GPT-4o-mini access
- `PUSHOVER_TOKEN`: Pushover app token for notifications
- `PUSHOVER_USER`: Pushover user key for notifications

### Profile Data Files

- `me/linkedin.pdf`: Export of your LinkedIn profile as PDF
- `me/summary.txt`: Plain text summary of your background and experience

## How It Works

The chatbot loads your profile data at startup and uses it to answer questions about your career, background, and experience. When users provide contact information or ask questions the bot cannot answer, it sends notifications via Pushover for follow-up.

## Deployment

### Hugging Face Spaces

Deploy your chatbot to Hugging Face Spaces for public access:

1. **Deploy using Gradio**
   ```bash
   gradio deploy
   ```
   
   During deployment, Gradio will prompt you to create secrets. Enter these **exact names** and their corresponding values:
   
   **Secret Name**: `OPENAI_API_KEY`  
   **Value**: Your OpenAI API key (e.g., `sk-...`)
   
   **Secret Name**: `PUSHOVER_TOKEN`  
   **Value**: Your Pushover app token
   
   **Secret Name**: `PUSHOVER_USER`  
   **Value**: Your Pushover user key

2. **Alternative: Set environment variables in Spaces UI**
   If you skip the secrets during deployment, you can add them later:
   - Go to your Space settings on huggingface.co
   - Navigate to "Repository secrets" section
   - Add the following secrets with exact names:
     - `OPENAI_API_KEY`: Your OpenAI API key
     - `PUSHOVER_TOKEN`: Your Pushover app token
     - `PUSHOVER_USER`: Your Pushover user key

3. **Upload profile files**
   - Create `me/` folder in your Space
   - Upload `linkedin.pdf` and `summary.txt` files

**Note**: Your Space will be publicly accessible. Ensure your profile data is appropriate for public viewing.

## Architecture

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│                 │    │                  │    │                 │
│  Web Browser    │◄──►│   Gradio Web     │◄──►│   Me Class      │
│  (User Interface)│    │   Interface      │    │  (Chatbot Core) │
│                 │    │                  │    │                 │
└─────────────────┘    └──────────────────┘    └─────────┬───────┘
                                                         │
                                                         │
                       ┌─────────────────┐               │
                       │                 │               │
                       │  Profile Data   │◄──────────────┤
                       │                 │               │
                       │ • linkedin.pdf  │               │
                       │ • summary.txt   │               │
                       │                 │               │
                       └─────────────────┘               │
                                                         │
┌─────────────────┐    ┌──────────────────┐             │
│                 │    │                  │             │
│  Pushover API   │◄───│  Notification    │◄────────────┤
│  (Push Messages)│    │   Functions      │             │
│                 │    │                  │             │
└─────────────────┘    └──────────────────┘             │
                                                         │
                       ┌─────────────────┐               │
                       │                 │               │
                       │   OpenAI API    │◄──────────────┘
                       │                 │
                       │  • GPT-4o-mini  │
                       │  • Function     │
                       │    Calling      │
                       │                 │
                       └─────────────────┘
```

**Component Overview:**
- **Single-file Python application** (`app.py`)
- **Gradio web interface** for chat interactions
- **OpenAI function calling** for lead capture and question tracking
- **Pushover integration** for real-time notifications
- **PDF processing** for LinkedIn profile data extraction