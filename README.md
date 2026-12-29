🇪🇸 [Leer en español](README.es.md)
# 🤖 AI Automation Portfolio

Hi! I'm **Josefina Giannelli Bozzini**, an AI Automation Specialist based in Argentina.

I design and build AI-powered workflows that automate real business processes: chatbots, voice assistants, RAG agents, document processing, legal client intake, AI quality evaluation, and human-in-the-loop approvals, built with **n8n** and integrated with tools like WhatsApp, Telegram, Slack, Gmail, Google Sheets, Google Drive, HubSpot, Pinecone, OpenAI, Google Gemini, and ElevenLabs.

Each project lives in its own folder with exported n8n workflows, screenshots, and a README explaining how it works.

## 📂 Projects

| Project | Description | Stack |
|---|---|---|
| [🧑‍💼 AI Recruiting Agent](ai-recruiting-agent/) | Reads a CV, compares it with the job requirements, and shows the recruiter real quotes from the CV as evidence. The score is calculated in code, not by the AI, and a person makes the final decision in Slack. Includes a decision log, duplicate check and an error workflow. [🎥 Demo](https://drive.google.com/file/d/1--KJpbiSTHD3T4UXHkEHQrgRXcqTzfbH/view?usp=sharing) | n8n · Google Gemini · Airtable · Slack · Gmail · JavaScript |
| [⚖️ UK Legal Intake & Client Care Letter](uk-legal-intake-client-care/) | UK version of the legal intake system, extended to the engagement letter: AI conflict check and case brief, one-click solicitor approval, HubSpot CRM, and an AI-drafted Client Care Letter with fixed fee and SRA templates, approved before it's sent. Includes a shared error workflow. [🎥 Demo](https://drive.google.com/file/d/1ryQE05HFwn3VLweZoAONkBYVY3zTIoVx/view?usp=sharing) | n8n · Google Gemini · Tally · Gmail · HubSpot · Google Sheets |
| [⚖️ Legal Intake & Conflict Check (US)](legal-intake-conflict-check/) | AI client intake for a U.S. law firm: conflict-of-interest check against the firm's client database, AI case evaluation, one-click attorney approval, and every lead saved in HubSpot CRM. | n8n · Google Gemini · Tally · Gmail · HubSpot · Google Sheets |
| [⚖️ Legal Inquiry Responder with AI-as-a-Judge](legal-inquiry-ai-judge/) | AI replies to potential clients of a law firm, scored 1 to 5 by an AI-as-a-Judge, with an A/B test between two prompts and lawyer approval on Slack before anything is sent. Includes Google Sheets logging, a weekly A/B report and an error workflow. | n8n · Google Gemini · Slack · Gmail · Google Sheets |
| [🎾 AI Padel Booking Assistant](padel-booking-assistant/) | WhatsApp AI agent that checks court availability and books or cancels slots in natural language. | n8n · Google Gemini · WhatsApp Cloud API · Google Sheets |
| [💬 NovaTech Support Bot](novatech-support-bot/) | Telegram support agent that answers questions using RAG over a company knowledge base indexed from Google Drive. | n8n · AI Agent · Pinecone · Telegram · Google Drive |
| [🧾 Invoice Processor](invoice-processor/) | Extracts data from supplier invoices received by email and loads it into a spreadsheet. | n8n · AI · Gmail · Google Sheets |
| [🏠 Real Estate Lead Management](real-estate-lead-management/) | Processes real estate leads from a Tally form using sub-workflows, error handling, and human approval. | n8n · Tally · Sub-workflows · Human-in-the-loop |
| [🎙️ Voice AI Assistant](voice-ai-assistant/) | Voice-to-voice customer assistant for a coffee shop: customers send a voice note on Telegram and get a natural voice reply, with no audio ever stored. | n8n · Whisper · GPT-4o-mini · ElevenLabs · Telegram |

## 🛠️ Skills Demonstrated

- **AI agents with tools:** agents that decide which action to take and read or update external systems.
- **RAG (Retrieval-Augmented Generation):** answering questions from a custom knowledge base with a vector database.
- **Voice AI:** speech-to-text, voice-optimized AI responses, and text-to-speech in a single conversational flow.
- **Document processing:** turning unstructured documents into structured data.
- **CRM automation:** creating and updating contacts in HubSpot with the right status.
- **AI quality evaluation:** AI-as-a-Judge scoring with structured output and A/B testing of prompts.
- **Human-in-the-loop:** approval steps before critical actions.
- **Workflow architecture:** sub-workflows, error handling, fallback routes, and reusable logic.
- **Privacy by design:** minimal data retention and least-privilege API credentials.
- **Messaging integrations:** WhatsApp and Telegram bots.

## 📫 Contact

- **LinkedIn:** [Josefina Giannelli Bozzini](https://www.linkedin.com/in/josefina-giannelli-bozzini)
- **Email:** josefina.giannellibozzini@gmail.com

Open to remote opportunities in AI automation and workflow automation.
