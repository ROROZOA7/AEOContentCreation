# Quick Start Guide - AEOContentCreation

This guide will help you set up and run the AEOContentCreation project with GPT-5-Mini and DuckDuckGo search.

## Prerequisites

- Python 3.11
- Conda (recommended) or Python virtual environment
- OpenAI API key (for GPT-5-Mini)

## Step-by-Step Setup

### Step 1: Create and Activate Conda Environment

```bash
# Create conda environment
conda create -n dra python=3.11
conda activate dra
```

### Step 2: Install Dependencies

Choose one of the following installation methods:

#### Option A: Using Poetry (Recommended)
```bash
make install
```

#### Option B: Using requirements.txt
```bash
make install-requirements
```

**Note:** The Makefile will automatically install:
- Poetry
- markitdown (for file processing)
- browser-use (for browser automation)
- playwright (for browser control)
- All project dependencies

### Step 3: Install Playwright Browser

If not already installed by Makefile:
```bash
pip install playwright
playwright install chromium --with-deps --no-shell
```

### Step 4: Create `.env` File

Create a `.env` file in the project root directory:

```bash
# Create .env file
touch .env
```

Add your API key to the `.env` file:

```bash
# Required: OpenAI API Key for GPT-5-Mini
OPENAI_API_KEY=your_openai_api_key_here

# Optional: If you want to use other search engines
# SERPAPI_API_KEY=your_serpapi_key_here  # For Google search
# SERPER_API_KEY=your_serper_key_here     # Alternative Google search
```

**Get your OpenAI API key:**
1. Go to https://platform.openai.com/api-keys
2. Sign in or create an account
3. Click "Create new secret key"
4. Copy the key and paste it in your `.env` file

### Step 5: Verify Configuration

Your current configuration uses:
- **All Agents**: GPT-5-Mini
- **Search Engine**: DuckDuckGo (no API key needed)
- **Content Fetching**: crawl4ai (no API key needed)

Verify the config files:
- `configs/config_main.py` - Should have `model_id="gpt-5-mini"` for all agents
- `configs/base.py` - Should have `engine="DuckDuckGo"` and `model_id="gpt-5-mini"` for tools

## Running the Project

### Method 1: Run Main Example (Default)

The default example uses the hierarchical agent system:

```bash
python main.py
```

This will:
1. Load the configuration from `configs/config_main.py`
2. Initialize all agents (Planning, Deep Researcher, Deep Analyzer, Browser Use)
3. Execute the default task: "Use deep_researcher_agent to search the latest papers on the topic of 'AI Agent' and then summarize it."

### Method 2: Run with Custom Task

You can modify the task in `main.py` (line 55) or create a custom script:

```python
# Create a file: run_custom.py
import asyncio
import os
import sys
from pathlib import Path
from mmengine import DictAction

root = str(Path(__file__).resolve().parents[0])
sys.path.append(root)

from src.logger import logger
from src.config import config
from src.models import model_manager
from src.agent import create_agent

async def main():
    # Initialize configuration
    config.init_config(os.path.join(root, "configs", "config_main.py"), None)
    
    # Initialize logger
    logger.init_logger(log_path=config.log_path)
    
    # Initialize models
    model_manager.init_models(use_local_proxy=False)
    
    # Create agent
    agent = await create_agent(config)
    
    # Your custom task
    task = "Your custom task here"
    result = await agent.run(task)
    print(f"Result: {result}")

if __name__ == '__main__':
    asyncio.run(main())
```

Then run:
```bash
python run_custom.py
```

### Method 3: Run Single Agent Example

For testing a single agent without the hierarchical system:

```bash
python examples/run_general.py
```

### Method 4: Run with Custom Config

You can specify a different config file:

```bash
python main.py --config configs/config_general.py
```

### Method 5: Override Config Options

You can override specific config options via command line:

```bash
python main.py --cfg-options agent_config.model_id="gpt-4.1" agent_config.max_steps=10
```

## Understanding the Output

When you run the project, you'll see:

1. **Initialization logs**: Shows which models and agents are being loaded
2. **Agent tree visualization**: Shows the hierarchical structure of agents
3. **Execution logs**: Shows each step the agents take
4. **Final result**: The completed task result

Example output structure:
```
| Logger initialized at: log.txt
| Config: [configuration details]
| Registed models: gpt-4o, gpt-4.1, gpt-5, gpt-5-mini, ...
| Creating a hierarchical agent.
| Managed agents initialized: deep_analyzer_agent, browser_use_agent, deep_researcher_agent
| [Agent execution logs...]
| Result: [Final answer]
```

## Troubleshooting

### Issue: "Model 'gpt-5-mini' not found"

**Solution**: GPT-5-Mini might not be available yet. Change to a supported model:
- Edit `configs/config_main.py` and change `model_id="gpt-5-mini"` to `model_id="gpt-4.1"` or `model_id="gpt-4o"`
- Edit `configs/base.py` and change all `gpt-5-mini` to `gpt-4.1` or `gpt-4o`

### Issue: "Missing API key"

**Solution**: 
1. Check that your `.env` file exists in the project root
2. Verify `OPENAI_API_KEY` is set correctly
3. Make sure there are no extra spaces or quotes around the key

### Issue: Playwright/Browser errors

**Solution**:
```bash
pip install playwright
playwright install chromium --with-deps --no-shell
```

### Issue: Import errors

**Solution**: Make sure you're in the conda environment:
```bash
conda activate dra
```

### Issue: Search engine fails

**Solution**: The system will automatically fall back to other search engines. If all fail:
- Check your internet connection
- Verify DuckDuckGo is accessible
- You can change the search engine in `configs/base.py`:
  ```python
  engine="Google",  # Requires SERPAPI_API_KEY or SERPER_API_KEY
  ```

## Project Structure

```
AEOContentCreation/
├── main.py              # Main entry point
├── configs/             # Configuration files
│   ├── config_main.py   # Main hierarchical agent config
│   └── base.py          # Base configuration
├── src/                 # Source code
│   ├── agent/           # Agent implementations
│   ├── tools/           # Tool implementations
│   └── models/          # Model wrappers
├── examples/            # Example scripts
├── .env                 # Your API keys (create this)
└── requirements.txt     # Python dependencies
```

## Next Steps

1. **Try different tasks**: Modify the task in `main.py` to test different capabilities
2. **Explore examples**: Check `examples/` directory for more usage examples
3. **Customize agents**: Modify agent configs in `configs/config_main.py`
4. **Add custom tools**: See `src/tools/` for examples of creating custom tools
5. **Read documentation**: Check `docs/system_architecture.md` for detailed architecture

## Example Tasks to Try

```python
# Research task
task = "Search for the latest developments in quantum computing and summarize the top 3 findings"

# Analysis task  
task = "Analyze the attached PDF file and extract key insights"

# Browser task
task = "Navigate to example.com and find the contact information"

# Complex multi-step task
task = "Research the best practices for machine learning model deployment, then create a summary document"
```

## Support

- Check the main README.md for more details
- Review docs/system_architecture.md for architecture understanding
- Check GitHub issues for common problems

Happy coding! 🚀




