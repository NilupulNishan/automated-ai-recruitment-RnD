# automated-ai-recruitment-RnD
> AI agents that screen candidates and schedule interviews automatically.

14 Mar 2026

A research-driven autonomous recruitment system that uses AI agents to filter job applications, extract CV information, perform semantic CV–job description matching, shortlist candidates, and automatically coordinate interview scheduling through email and calendar integrations.

---

## 🚀 Project Overview

This project explores an AI-driven recruitment workflow that automates the end-to-end candidate screening process. The system leverages LLM-powered agents to intelligently process job applications, evaluate candidate suitability, and assist recruiters with interview scheduling.

Key capabilities include:

- 📥 Email monitoring for incoming job applications
- 📄 Automated CV parsing and information extraction
- 🧠 Semantic matching between CVs and job descriptions
- 🎯 Threshold-based candidate shortlisting
- ✉️ Automated recruiter notifications and email drafting
- 📅 Interview scheduling with calendar availability detection
- 🤖 Agent-driven workflow orchestration

---

## 🧠 Core Idea

The system simulates a virtual recruitment assistant that continuously monitors applications and helps recruiters reduce manual screening effort.

**Workflow overview:**

```
Candidate sends CV → Email Inbox
        │
        ▼
Email Agent filters job applications
        │
        ▼
CV Parsing → Extract candidate information
        │
        ▼
Semantic Matching Engine
(CV vs Job Description)
        │
        ▼
Candidate Shortlisting
        │
        ▼
Recruiter Notification
        │
        ▼
Interview Scheduling
(Google Meet + Email Draft)
```

---

## 🔧 Technology Stack

- LLM-based agents
- Vector similarity matching
- CV parsing tools
- Email automation
- Calendar scheduling integration

Possible frameworks used in this research:

- LangGraph
- LangChain
- LlamaIndex
- ChromaDB

---

## 🎯 Research Goal

To design and evaluate an agentic AI workflow that can automate recruitment tasks while maintaining accuracy, transparency, and recruiter control.
