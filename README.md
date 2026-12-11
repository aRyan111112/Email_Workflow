
# 📧 AI Email Workflow Agent

An AI-powered email automation agent built using **LangGraph, Groq, and Python** that generates professional emails from natural language instructions, allows users to review and refine drafts, and sends emails only after human approval.

The project demonstrates how AI agents can automate real-world tasks using state management, conditional workflows, structured LLM outputs, and Human-in-the-Loop (HITL) interaction.

## 🚀 Features

- **Natural Language Understanding:** Extracts recipient details, email addresses, and the purpose of an email from user instructions.
- **AI Email Generation:** Automatically generates professional email subjects and bodies using an LLM.
- **Human-in-the-Loop (HITL):** Allows users to review and approve emails before sending.
- **Feedback-Based Refinement:** Regenerates email drafts based on user feedback.
- **Conditional Workflow Routing:** Uses LangGraph to determine whether to regenerate, send, or cancel an email.
- **Automated Email Delivery:** Sends approved emails through Gmail SMTP.
- **State Management:** Maintains workflow state using LangGraph.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| LangGraph | Agent workflow orchestration |
| LangChain | LLM integration |
| Groq | LLM inference |
| GPT-OSS-20B | Language model |
| Pydantic | Structured output validation |
| SMTP | Email delivery |
| python-dotenv | Environment variable management |

## ⚙️ How It Works

The application follows a state-driven workflow orchestrated using LangGraph.

1. **User Input:** The user describes the email they want to send in natural language.
2. **Information Extraction:** The LLM extracts the recipient's name, email address, and reason for sending the email using structured output.
3. **Email Drafting:** The AI generates an appropriate subject and professional email body.
4. **Human Review:** The generated email is presented to the user for approval.
5. **Feedback Processing:** If the user requests changes, the agent regenerates the email based on the feedback.
6. **Email Delivery:** Once approved, the email is sent using Gmail SMTP.
7. **Cancellation:** The workflow stops if the feedback limit is exceeded.

## 🔄 LangGraph Workflow

The workflow consists of the following nodes:

- `retrieve`: Extracts recipient information and email requirements.
- `draft`: Generates or revises the email.
- `review_node`: Pauses execution for human approval.
- `send`: Sends the approved email.
- `cancel`: Terminates the workflow when the feedback limit is reached.

### Workflow Architecture

```mermaid
flowchart TD
    A([Start]) --> B[Retrieve User Details]
    B --> C[Generate Email Draft]
    C --> D[Human Review]
    D --> E{User Decision}
    E -->|Approve| F[Send Email]
    E -->|Request Changes| G{Feedback Limit}
    G -->|Within Limit| C
    G -->|Exceeded| H[Cancel Workflow]
    F --> I([End])
    H --> I
```

## 📂 Project Structure

```text
Email_Workflow/
│
├── agent.py           # LangGraph agent and workflow orchestration
├── send_email.py      # Gmail SMTP email delivery
├── requirements.txt   # Project dependencies
├── .env.sample        # Environment variable template
└── README.md          # Project documentation
```

## 🔧 Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/aRyan111112/Email_Workflow.git
cd Email_Workflow
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment:

**Windows:**

```bash
venv\Scripts\activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file in the project root directory using `.env.sample` as a reference.

```env
GROQ_API_KEY=your_groq_api_key
EMAIL_ADDRESS=your_gmail_address
EMAIL_PASSWORD=your_gmail_app_password
```

**Important:**

- Obtain your Groq API key from [Groq Console](https://console.groq.com/).
- Use a Gmail App Password instead of your regular Gmail account password.
- Never commit your `.env` file or expose your API credentials publicly.

### 5. Run the Application

```bash
python agent.py
```

## 💬 Example Usage

**User Input:**

```text
Write an email to john@example.com explaining that
I need an extension for my project submission
because of unexpected technical issues.
```

**AI-Generated Email:**

```text
Subject: Request for Project Submission Extension

Dear John,

I hope you are doing well.

I am writing to request an extension for my project
submission due to some unexpected technical issues.

I apologize for the inconvenience and would appreciate
your consideration.

Thank you for your understanding.

Best regards
```

**Human Review:**

```text
Type "yes" to send the email or provide the feedback:
```

- Enter `yes` to approve and send the email.
- Provide feedback to regenerate the draft.

## 🔐 Security Considerations

- Store API keys and email credentials in environment variables.
- Use Gmail App Passwords for SMTP authentication.
- Keep sensitive configuration files out of version control.
- Review generated emails before approving delivery.

## 🎯 Learning Outcomes

Through this project, I explored:

- Building AI agents using LangGraph.
- Designing state-driven agent workflows.
- Implementing Human-in-the-Loop interactions.
- Using structured outputs with Pydantic.
- Implementing conditional routing and feedback loops.
- Integrating LLMs with external services.
- Automating real-world tasks using AI agents.

## 👨‍💻 Author

**Aryan Verma**

- GitHub: [@aRyan111112](https://github.com/aRyan111112)

---
