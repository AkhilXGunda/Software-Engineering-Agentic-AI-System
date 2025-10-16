# AI Engineering Team

An intelligent multi-agent system that automates the complete software development lifecycle using AI agents. This project leverages [crewAI](https://crewai.com) to orchestrate a team of specialized AI agents that collaborate to design, implement, test, and demonstrate software solutions.

## 🚀 What It Does

This AI Engineering Team takes high-level requirements and automatically produces:

- **📋 Detailed Design Documents** - Comprehensive technical specifications
- **💻 Production-Ready Code** - Clean, self-contained Python modules
- **🧪 Unit Tests** - Complete test coverage for the implementation
- **🖥️ Interactive Demo UI** - Gradio-based frontend to showcase functionality

## 🏗️ Architecture

The system consists of four specialized AI agents working in sequence:

### 👨‍💼 Engineering Lead
- **Role**: System architect and technical lead
- **Responsibility**: Analyzes requirements and creates detailed technical designs
- **Output**: Markdown design documents with class/method specifications

### 👨‍💻 Backend Engineer  
- **Role**: Python implementation specialist
- **Responsibility**: Translates designs into working code
- **Output**: Self-contained Python modules with full functionality
- **Features**: Safe code execution with Docker isolation

### 🎨 Frontend Engineer
- **Role**: UI/UX specialist for Gradio applications
- **Responsibility**: Creates interactive demos and user interfaces
- **Output**: Simple, functional Gradio applications

### 🧪 Test Engineer
- **Role**: Quality assurance and testing specialist
- **Responsibility**: Ensures code quality through comprehensive testing
- **Output**: Complete unit test suites
- **Features**: Safe code execution with Docker isolation

## 📁 Project Structure

```
engineering_team/
├── src/engineering_team/
│   ├── config/
│   │   ├── agents.yaml      # Agent configurations and roles
│   │   └── tasks.yaml       # Task definitions and workflows
│   ├── crew.py              # Main crew orchestration logic
│   └── main.py              # Entry point with example requirements
├── example_output_*/        # Sample outputs from different runs
├── knowledge/               # User preferences and context
└── output/                  # Generated artifacts (created at runtime)
```

## 🛠️ Installation

### Prerequisites
- Python >=3.12
- [UV](https://docs.astral.sh/uv/) package manager

### Setup

1. **Install UV** (if not already installed):
```bash
pip install uv
```

2. **Install dependencies**:
```bash
uv sync
```

3. **Configure API Keys**:
Create a `.env` file in the project root:
```bash
OPENAI_API_KEY=your_openai_api_key_here
ANTHROPIC_API_KEY=your_anthropic_api_key_here
```

## 🚀 Usage

### Quick Start
Run the engineering team with the default example (account management system):

```bash
uv run python src/engineering_team/main.py
```

### Custom Requirements
Modify the requirements in `src/engineering_team/main.py`:

```python
requirements = """
Your custom requirements here...
"""

module_name = "your_module.py"
class_name = "YourClass"
```

## 📊 Example Output

The system generates a complete software solution in the `output/` directory:

- `{module_name}_design.md` - Technical design document
- `{module_name}` - Implementation code
- `app.py` - Interactive Gradio demo
- `test_{module_name}` - Unit test suite

### Sample: Account Management System
The default example creates a trading simulation platform with:
- Account creation and fund management
- Buy/sell transaction tracking
- Portfolio valuation and P&L calculation
- Transaction history and reporting
- Balance validation and error handling

## ⚙️ Configuration

### Agents (`config/agents.yaml`)
Customize agent roles, goals, and LLM models:
- Engineering Lead: GPT-4o
- Backend Engineer: GPT-4o
- Frontend Engineer: GPT-4o  
- Test Engineer: GPT-4o

### Tasks (`config/tasks.yaml`)
Define the workflow and task dependencies:
1. Design Task → 2. Code Task → 3. Frontend Task → 4. Test Task

### Crew Settings (`crew.py`)
- Sequential process execution
- Safe code execution with Docker
- Configurable timeouts and retry limits

## 🔧 Customization

### Adding New Agents
1. Define agent in `config/agents.yaml`
2. Add agent method in `crew.py`
3. Create corresponding task in `config/tasks.yaml`

### Modifying Workflows
Update task dependencies and execution order in `config/tasks.yaml`

### Custom Tools
Add specialized tools in `src/engineering_team/tools/` and configure agents to use them

## 🛡️ Safety Features

- **Docker Isolation**: Code execution runs in secure containers
- **Time Limits**: Configurable execution timeouts
- **Retry Logic**: Automatic retry with limits for failed operations
- **Input Validation**: Requirements validation before processing

## 📚 Examples

Check the `example_output_*/` directories for sample outputs:
- `example_output_4o/` - GPT-4o generated account management system
- `example_output_mini/` - Minimal implementation example
- `example_output_new/` - Latest generation example




