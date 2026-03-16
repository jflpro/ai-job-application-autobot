# 🤖 AI Job Application Auto-Pilot

This project is a custom-built **AI Automation Engine** designed to streamline my job search in Berlin. It monitors job alerts, analyzes fit, and prepares tailored application materials (CV & Cover Letter) automatically.

![Workflow Preview](./ai-job-application-autobot.png)

## 🎯 How it works
1. **Trigger (Job Alerts)**: Monitors incoming emails from LinkedIn and StepStone via IMAP.
2. **AI Agent 1 (The Screener)**: Extracts the job description and compares it with my skills and experience to check for a match.
3. **Condition (The Filter)**: Only proceeds if the job matches my target profile (Berlin, Junior IT Administrator/SOC Analyst).
4. **AI Agent 2 (The Copywriter)**: Drafts a hyper-personalized CV and Cover Letter using my background, perfectly tailored to the specific job requirements.
5. **Document Generation**: Sends the content to a PDF generation service (preserving my professional template).
6. **Delivery**: Sends the final PDFs to my inbox for a final "human-in-the-loop" review before I manually submit.

## 🛠️ Tech Stack
* **n8n** (Advanced Workflow Orchestration)
* **AI Agents (LLM)**: Analysis and personalized content generation (OpenAI/Mistral).
* **HTTP Request**: For professional PDF rendering.
* **IMAP/Gmail**: Email monitoring and delivery.

## 🚀 Impact
This workflow demonstrates how AI can handle time-consuming administrative tasks, allowing me to focus on high-value activities like interview preparation and networking.

---
*Created by a Junior Systems Administrator to showcase the power of AI in business process automation.*
