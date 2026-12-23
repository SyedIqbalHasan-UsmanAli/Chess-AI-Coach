Chess AI Coach – Automated Analysis & Training System - Upgrade

An automated, two‑stage chess coaching system built in n8n that analyzes real Chess.com data, generates a professional strategy report, and produces a personalized 30‑day training plan.

Overview

This project connects to the Chess.com API, fetches a player's recent games and stats, analyzes their performance using LLM agents, and delivers two polished HTML reports by email:

• Strategy Report (Workflow 1)  
• 30‑Day Training Plan (Workflow 2)

All processing—data fetch, analysis, reasoning, HTML generation, and email delivery—is fully automated.

Features
• Fetches recent PGNs directly from Chess.com
• Retrieves player stats (Rapid, Blitz, Bullet)
• Cleans and processes games (last 4 games optimized for LLM context)
• Multi‑agent reasoning using GPT‑4o + tool calls
• Generates a visually appealing Tailwind‑styled HTML strategy report
• Produces a personalized 30‑day, week‑by‑week training plan
• Sends two emails automatically
• Modular workflows for easy extension
• Optional evaluation workflow for automated testing

Workflows
Workflow 1 – Analysis & Strategy
• Triggered via webhook  
• Extracts username  
• Fetches PGN archives and latest games  
• Retrieves player stats  
• Runs the Tactics Specialist Agent to generate:
  - Strengths
  - Weaknesses
  - Style assessment
  - Opening recommendations
  - High‑level 30‑day plan  
• Generates a full Tailwind HTML strategy report  
• Emails the report  
• Triggers Workflow 2 with structured JSON

Workflow 2 – 30‑Day Training Plan
• Receives analysis data from WF1  
• Fetches fresh stats  
• Runs the Training Planner Agent to produce:
  - Strategy recommendation
  - Detailed weekly training plan
  - Daily schedule template
  - Resources & tools
  - Measurable improvement targets  
• Generates a Tailwind HTML training plan  
• Emails it automatically

Workflow 3 – Evaluation (WIP)
• Golden dataset testing  
• Automatic workflow triggering  
• LLM‑as‑Judge scoring  
• Ship‑gate logic (Green/Amber/Red)  
• Summary report

Folder Structure

``
/
  workflows/
    workflow1analysis.json
    workflow2trainingplan.json
    workflow3evaluation.json
  docs/
    ChessAICoachSystemDocumentation.pdf
  README.md
`

Requirements
• n8n (Cloud or self‑hosted)
• Chess.com public API (no auth required)
• SMTP credentials for email delivery
• OpenAI API key (GPT‑4o)

How It Works (High Level)
User sends POST to Workflow 1 webhook  
WF1 fetches PGNs + stats → analyzes → generates report → emails it  
WF1 sends structured analysis to WF2  
WF2 builds a detailed 30‑day plan → emails it  
(Optional) WF3 evaluates system performance

Triggering the System

Send a POST request to Workflow 1’s webhook:

`json
{
  "username": "yourchesscomusername"
}
``

The system handles everything end‑to‑end.

Customization

You can customize:
• Prompting logic
• HTML templates
• Number of games analyzed
• Stats sources (Lichess, FIDE, etc.)
• Email templates

Status
• Workflow 1: Implemented  
• Workflow 2: Implemented  
• Workflow 3: Evaluation in progress  

If you'd like, I can generate a shorter README, an extended version with diagrams, or a GitHub‑optimized version with badges.
