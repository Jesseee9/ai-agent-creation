# ai-agent-creation
This project demonstrates how to build and configure two AI agents in Azure AI Foundry that can work together.

The goal was to:
	•	Create one agent grounded in internal documents
	•	Create a second agent that analyzes newsletter data
	•	Connect both agents so they communicate when needed

⸻

Project Structure

1️⃣ CRAN Agent

CRAN is the main agent users interact with.

It:
	•	Uses internal Project Cranberry documents as knowledge
	•	Answers questions related to those documents
	•	Invokes the News agent when a question relates to newsletter statistics
	•	Responds with “I don’t know” if a question is unclear

Model Used:
GPT-4.1 Nano (Global Standard Deployment)

Grounding:
Files uploaded from C:\Resources\Project_Cranberry

⸻

2️⃣ News Agent

The News agent is responsible for analyzing newsletter campaign data.

It:
	•	Uses Code Interpreter
	•	Analyzes the Newsletter Performance Report CSV file
	•	Calculates metrics such as:
	•	Emails sent
	•	Emails delivered
	•	Open rates
	•	Click rates
	•	Conversion rates
	•	Unsubscribe rates

This agent does not use document grounding.
It strictly uses the attached CSV file and tools.

⸻

How the Agents Work Together
	1.	A user asks CRAN a question.
	2.	If the question relates to internal documentation → CRAN answers directly.
	3.	If the question relates to newsletter statistics → CRAN invokes the News agent.
	4.	The News agent processes the CSV using Code Interpreter and returns the result.

This setup demonstrates agent delegation and controlled task routing.

⸻

Tools & Technologies Used
	•	Azure AI Foundry
	•	GPT-4.1 Nano
	•	Code Interpreter
	•	Document grounding (vector store)
	•	Connected agents configuration

⸻

What I Learned
	•	How to deploy and configure AI models in Azure
	•	How to ground an agent using internal documents
	•	How to use Code Interpreter for structured data analysis
	•	How to connect multiple agents inside one project
	•	How to verify delegation through testing in the playground

⸻

Why This Project Matters

This project shows practical experience with:
	•	Multi-agent AI systems
	•	Delegating tasks between agents
	•	Combining document knowledge with data analysis
	•	Working within a controlled cloud resource group

It reflects hands-on understanding rather than just theory.
