# LLM Agent Orchestrator

A **stateful multi-agent system** for complex task automation (e.g., travel planning, event coordination) using **LangGraph**.  
The system combines **planning, critique, tool use, and real-time event handling** in a cyclic workflow.

🏆 **Key features**:
- **6 specialized agents**: Supervisor, Planner, Critic, Orchestrator, Event Handler, Response Generator  
- **Human-in-the-loop**: requests missing info from user when needed  
- **Real-time event reaction**: handles external events (e.g., flight cancellations) with user confirmation  
- **Structured output**: uses Pydantic models to ensure reliable JSON parsing  
- **Tool integration**: web search, flight/hotel lookup (via DuckDuckGo, custom APIs)

Built with **LangGraph** — ideal for production-grade agentic workflows.

## 🛠️ Tech Stack
- **Framework**: LangGraph, LangChain  
- **LLM**: GigaChat (easily adaptable to Qwen, OpenAI, etc.)  
- **Tools**: DuckDuckGo Search, custom flight/hotel APIs  
- **Output Schema**: Pydantic models (`SupervisorDecision`, etc.)

## 📦 Installation
```bash
pip install -r requirements.txt
# Set your LLM API key
echo "GIGACHAT_API_KEY=your_key" > .env
