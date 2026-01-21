# Conversable Agents

A demonstration of multi-agent conversations using AutoGen for marketing strategy development in an EdTech environment.

## Overview

This project showcases the power of conversable agents—autonomous AI agents that can engage in meaningful dialogue with each other. Using Microsoft's AutoGen framework, we simulate realistic business conversations between marketing professionals with different strategic objectives.

## Project Description

### Scenario
You are the Chief Marketing Officer (CMO) of an EdTech company specializing in Project Management courses. The project explores two key scenarios:

1. **Single Agent Strategy Development**: A Marketing Strategist agent generates B2B marketing strategies for Project Management courses
2. **Multi-Agent Conversation**: A dialogue between the CMO (advocating for B2B focus) and the CEO (advocating for B2C focus)

### Key Concepts Demonstrated

- **ConversableAgent**: Creating autonomous agents with specific roles and expertise
- **Agent Communication**: Initiating conversations between multiple agents
- **LLM Configuration**: Setting up OpenAI GPT models for agent reasoning
- **Token Efficiency**: Understanding cost and cached inference for repeated operations

## Features

-  Multi-agent conversation system
-  Realistic B2B vs B2C business strategy debates
-  Marketing strategy generation for EdTech
-  Cost tracking and token usage monitoring
-  Support for cached inference to reduce computational costs

## Requirements

- Python >= 3.12
- AutoGen >= 0.10.4
- IPython >= 9.9.0
- OpenAI API key (for GPT-4o-mini)

## Installation

1. Clone the repository:
```bash
git clone https://github.com/not2511/Marketing-Agent.git
cd Conversable-Agent
```

2. Create a virtual environment (optional but recommended):
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. Install dependencies:
```bash
pip install -r requirements.txt
# or
pip install autogen ipython
```

4. Set up your OpenAI API key:
   - Create a `.env` file in your project directory
   - Add your OpenAI API key:
     ```
     OPENAI_API_KEY=your_api_key_here
     ```

## Usage

1. Open `Conversable_Agents.ipynb` in Jupyter Notebook or VS Code

2. Update the `.env` file path in the notebook to match your system:
   ```python
   load_dotenv('/path/to/your/.env')
   ```

3. Run the notebook cells in sequence:
   - **Cell 1-2**: Import required libraries
   - **Cell 3**: Load your OpenAI API key
   - **Cell 4-6**: Create the Marketing Strategist agent and generate B2B strategies
   - **Cell 7-10**: Set up CMO and CEO agents and initiate their conversation
   - **Cell 11-12**: Analyze results and costs

## Agent Configuration

### ConversableAgent Parameters

- **name**: Identifier for the agent (e.g., "Marketing Strategist", "CMO")
- **system_message**: Defines the agent's role and expertise
- **llm_config**: Specifies the language model and parameters
- **code_execution_config**: Whether the agent can execute code
- **human_input_mode**: Interaction mode - "NEVER", "ALWAYS", or "TERMINATE"

### Available Agents

#### Marketing Strategist
- Specializes in B2B and B2C marketing strategies
- Expertise in EdTech industry promotions
- Role: Generate comprehensive marketing strategies

#### CMO (Chief Marketing Officer)
- Advocates for B2B business focus
- Discusses strategy priorities with CEO
- Role: Debate business direction with executive leadership

#### CEO (Chief Executive Officer)
- Advocates for B2C business focus
- Counterpoint to CMO perspective
- Role: Provide executive perspective on market direction

## Example Output

When running the multi-agent conversation, you'll see:
- Back-and-forth dialogue between CMO and CEO
- Marketing arguments for B2B vs B2C approaches
- Cost analysis including token usage
- Conversation summary with key insights

## Cost Optimization

The project demonstrates cached inference—when the same inputs are processed multiple times, the model retrieves cached responses instead of re-computing, resulting in:
-  Faster execution
-  Reduced token consumption
-  Lower API costs

## Project Structure

```
Conversable-Agent/
├── Conversable_Agents.ipynb    # Main notebook with all demonstrations
├── pyproject.toml              # Project metadata and dependencies
├── README.md                   # This file
└── .env                        # Environment variables (not tracked)
```

## Dependencies

- **autogen**: Microsoft's multi-agent framework
- **ipython**: Enhanced interactive Python environment

## Notes

- The project uses GPT-4o-mini with temperature set to 0 for consistent, deterministic responses
- Ensure you have sufficient OpenAI API credits before running
- Token usage is tracked automatically for cost monitoring
- The conversation's max_turns parameter controls dialogue depth (currently set to 3)

## Future Enhancements

- Add more specialized agents (Product Manager, Finance Officer, etc.)
- Implement custom decision-making logic between agents
- Create more complex multi-turn conversations
- Add logging and audit trails for agent interactions
- Build a web interface for interactive agent conversations

## Author
Ranjot Singh
Created as part of AutoGen educational modules for understanding multi-agent AI systems.

---

For more information about AutoGen, visit: [Microsoft AutoGen Documentation](https://microsoft.github.io/autogen/)
