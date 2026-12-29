🇬🇧 [Read in English](README.md)

# 🤖 Portfolio de automatización con IA

¡Hola! Soy **Josefina Giannelli Bozzini**, especialista en automatización con IA en Argentina.

Diseño y construyo flujos con IA que automatizan procesos reales de negocio: chatbots, asistentes de voz, agentes con RAG, procesamiento de documentos, ingreso de clientes para estudios jurídicos, evaluación de calidad de la IA y aprobación humana. Todo está construido en **n8n** e integrado con herramientas como WhatsApp, Telegram, Slack, Gmail, Google Sheets, Google Drive, HubSpot, Pinecone, OpenAI, Google Gemini y ElevenLabs.

Cada proyecto está en su propia carpeta, con los workflows de n8n exportados, capturas y un README que explica cómo funciona.

## 📂 Proyectos

| Proyecto | Descripción | Herramientas |
|---|---|---|
| [🧑‍💼 AI Recruiting Agent](ai-recruiting-agent/) | Lee un CV, lo compara con los requisitos del puesto y le muestra al reclutador frases reales del CV como prueba. El puntaje se calcula con código, no con la IA, y una persona toma la decisión final en Slack. Incluye registro de decisiones, control de duplicados y un error workflow. [🎥 Demo](https://drive.google.com/file/d/1--KJpbiSTHD3T4UXHkEHQrgRXcqTzfbH/view?usp=sharing) | n8n · Google Gemini · Airtable · Slack · Gmail · JavaScript |
| [⚖️ UK Legal Intake & Client Care Letter](uk-legal-intake-client-care/) | Versión para el Reino Unido del sistema de ingreso de clientes para estudios jurídicos, ampliada hasta la carta de encargo: control de conflictos de interés y resumen del caso con IA, aprobación del abogado con un clic, HubSpot CRM y una Client Care Letter redactada por IA con plantillas fijas de honorarios y de la SRA, aprobada antes del envío. Incluye un error workflow compartido. [🎥 Demo](https://drive.google.com/file/d/1ryQE05HFwn3VLweZoAONkBYVY3zTIoVx/view?usp=sharing) | n8n · Google Gemini · Tally · Gmail · HubSpot · Google Sheets |
| [⚖️ Legal Intake & Conflict Check (EE.UU.)](legal-intake-conflict-check/) | Ingreso de clientes con IA para un estudio jurídico de EE.UU.: control de conflictos de interés contra la base de clientes del estudio, evaluación del caso con IA, aprobación del abogado con un clic y cada consulta guardada en HubSpot CRM. | n8n · Google Gemini · Tally · Gmail · HubSpot · Google Sheets |
| [⚖️ Respuestas a consultas legales con AI-as-a-Judge](legal-inquiry-ai-judge/) | La IA responde a posibles clientes de un estudio jurídico; un AI-as-a-Judge puntúa cada respuesta del 1 al 5, con un test A/B entre dos prompts y aprobación del abogado en Slack antes de enviar nada. Incluye registro en Google Sheets, un reporte semanal del test A/B y un error workflow. | n8n · Google Gemini · Slack · Gmail · Google Sheets |
| [🎾 Asistente de turnos de pádel con IA](padel-booking-assistant/) | Agente de IA por WhatsApp que consulta la disponibilidad de las canchas y reserva o cancela turnos en lenguaje natural. | n8n · Google Gemini · WhatsApp Cloud API · Google Sheets |
| [💬 Bot de soporte NovaTech](novatech-support-bot/) | Agente de soporte por Telegram que responde preguntas con RAG sobre una base de conocimiento de la empresa indexada desde Google Drive. | n8n · Agente de IA · Pinecone · Telegram · Google Drive |
| [🧾 Procesador de facturas](invoice-processor/) | Extrae los datos de las facturas de proveedores que llegan por email y los carga en una planilla. | n8n · IA · Gmail · Google Sheets |
| [🏠 Gestión de leads inmobiliarios](real-estate-lead-management/) | Procesa los leads inmobiliarios de un formulario de Tally con subworkflows, manejo de errores y aprobación humana. | n8n · Tally · Subworkflows · Aprobación humana |
| [🎙️ Asistente de voz con IA](voice-ai-assistant/) | Asistente de atención al cliente por voz para una cafetería: el cliente manda un audio por Telegram y recibe una respuesta con voz natural, sin guardar nunca ningún audio. | n8n · Whisper · GPT-4o-mini · ElevenLabs · Telegram |

## 🛠️ Habilidades

- **Agentes de IA con herramientas:** agentes que deciden qué acción tomar y leen o actualizan sistemas externos.
- **RAG (Retrieval-Augmented Generation):** respuestas a partir de una base de conocimiento propia, con una base de datos vectorial.
- **IA de voz:** de voz a texto, respuestas de IA pensadas para voz y de texto a voz, en un mismo flujo de conversación.
- **Procesamiento de documentos:** convertir documentos sin estructura en datos ordenados.
- **Automatización de CRM:** creación y actualización de contactos en HubSpot con el estado correcto.
- **Evaluación de calidad de la IA:** puntaje con AI-as-a-Judge con salida estructurada y test A/B de prompts.
- **Aprobación humana:** pasos de aprobación antes de las acciones importantes.
- **Arquitectura de workflows:** subworkflows, manejo de errores, caminos alternativos y lógica reutilizable.
- **Privacidad desde el diseño:** guardar la menor cantidad de datos posible y credenciales con los permisos mínimos.
- **Integraciones de mensajería:** bots de WhatsApp y Telegram.

## 📫 Contacto

- **LinkedIn:** [Josefina Giannelli Bozzini](https://www.linkedin.com/in/josefina-giannelli-bozzini)
- **Email:** josefina.giannellibozzini@gmail.com

Busco oportunidades remotas en automatización con IA y automatización de procesos.
