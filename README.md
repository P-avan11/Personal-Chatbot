Markdown
# ARIA – Personal AI Chatbot

ARIA is a lightweight, responsive, full-stack personal AI assistant application. Built with a clean web workspace, it provides an interactive digital companion capable of natural, intelligent, and context-aware dialogue. 

The application utilizes a robust asynchronous client-server architecture that links a Python-based backend framework with ultra-low latency, cloud-accelerated Large Language Models (LLMs).

---

## 🚀 Key Features

* **Advanced LLM Integration:** Leverages Meta's state-of-the-art **LLaMA 3.3 70B Versatile** model (`llama-3.3-70b-versatile`) for deep linguistic reasoning and highly fluent dialogue generation.
* **Persistent Session Memory:** Implements a state-management pipeline that continuously appends conversational roles (`user` and `assistant`) to preserve full multi-turn context.
* **Immutable System Persona:** Pre-seeds core initialization tokens to securely anchor the AI's identity as ARIA throughout the interaction lifecycle.
* **Asynchronous Data Exchange:** Utilizes a non-blocking JSON communication pipeline (`POST` requests) to update the chat interface live without reloading the web page.
* **Automated Developer Workflow:** Features an integrated `webbrowser` automated launch script that fires up the local server interface instantly upon execution.

---

## 🛠️ Tech Stack & Dependencies

* **Backend Framework:** Python, Flask
* **Inference Pipeline:** Groq Cloud API, Groq Python SDK
* **Core Model:** LLaMA 3.3 (70B Parameters)
* **Data Format:** JSON streams (asynchronous request objects)

---

## 📂 Project Architecture

```text
├── app.py                # Main Flask server engine, API endpoints, and memory logic
├── templates/
│   └── index.html        # Front-end user interface and conversation layout
└── requirements.txt      # Managed Python package dependencies
⚙️ Installation & Setup
1. Environment Configuration
Clone this repository to your localized machine and navigate to the project directory:

Bash
git clone [https://github.com/yourusername/aria-ai-assistant.git](https://github.com/yourusername/aria-ai-assistant.git)
cd aria-ai-assistant
2. Install Dependencies
Install all required libraries using pip:

Bash
pip install flask groq
3. Set Up API Key
Ensure you have an authorized Groq API key. Replace the key in app.py or export it securely to your environment variables:

Bash
# Example for app.py initialization client
client = Groq(api_key="YOUR_GROQ_API_KEY")
4. Run the Chatbot
Launch the server module using your terminal:

Bash
python app.py
Note: The script will automatically trigger your system's default web browser and navigate directly to the hosted local instance at http://127.0.0.1:5000.

🧠 How the Pipeline Works
User Request Ingestion: The client types a string into the front-end UI text-field, which converts it to a standard JSON format and fires an asynchronous POST request to the /get_response route.

Context Memory Evaluation: The Flask server picks up the payload and dynamically appends the text into a centralized memory stack tracking the active session.

Hardware Acceleration Processing: The complete, sequential chat_history list is pushed downstream to the cloud infrastructure via the Groq API client.

Model Response & Interface Push: The LLaMA 3.3 model computes the response, spits out the text data, appends its own response to update its long-term context, and returns a clean JSON string to seamlessly append a text bubble on screen.
