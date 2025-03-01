# Usage Guide

## Getting Started

This guide will help you get started with the Intelligent LLM Agent system.

### Prerequisites

- Python 3.9 or higher
- AWS account with appropriate permissions
- API keys for the LLM provider of your choice (OpenAI, Anthropic, etc.)

### Installation

1. Clone the repository:

```bash
git clone https://github.com/yourusername/intelligent-llm-agent.git
cd intelligent-llm-agent/intelligent-llm-agent-aws
```

2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Create a `.env` file based on `.env.example`:

```bash
cp .env.example .env
```

4. Edit the `.env` file with your configuration:

```
# LLM Provider Configuration
LLM_PROVIDER=openai  # openai, anthropic, bedrock, groq
LLM_MODEL=gpt-4  # gpt-4, claude-3-opus, anthropic.claude-3-opus-20240229-v1:0, llama3-70b-8192
LLM_API_KEY=your_api_key_here

# Cache Configuration
USE_CACHE=true
CACHE_TYPE=memory  # memory, dynamodb
CACHE_TTL=86400  # 24 hours in seconds

# AWS Configuration (for DynamoDB cache and CloudWatch logging)
DYNAMODB_TABLE=intelligent-llm-agent-cache-dev
AWS_REGION=us-east-1

# Logging Configuration
LOG_LEVEL=INFO  # DEBUG, INFO, WARNING, ERROR, CRITICAL

# CloudWatch Configuration
CLOUDWATCH_NAMESPACE=IntelligentLLMAgent
CLOUDWATCH_LOG_GROUP=/aws/lambda/intelligent-llm-agent-dev
```

### Running Locally

You can run the system locally using the provided `run_local.py` script:

```bash
python run_local.py
```

This will process a sample feedback entry and print the results.

## Using the System

### Processing Feedback

The system is designed to process customer feedback using various LLM-powered tools. You can process feedback by sending a POST request to the API endpoint:

```python
import requests
import json

url = "https://your-lambda-function-url.lambda-url.us-east-1.on.aws/"

payload = {
    "feedback": [
        {
            "feedback_id": "12345",
            "feedback_text": "I really love your product! The quality is excellent and it has made my life so much easier. However, the delivery was a bit delayed which was frustrating.",
            "customer_name": "John Doe",
            "timestamp": "2025-01-10T10:30:00Z",
            "instructions": "Analyze the sentiment and provide a summary."
        }
    ]
}

response = requests.post(url, json=payload)
results = response.json()

print(json.dumps(results, indent=2))
```

### Customizing Tool Selection

The system dynamically selects tools based on the content and context of the feedback. You can influence tool selection by providing specific instructions:

```python
# For sentiment analysis
payload["feedback"][0]["instructions"] = "Analyze the sentiment of this feedback."

# For topic categorization
payload["feedback"][0]["instructions"] = "Categorize this feedback into topics."

# For keyword contextualization
payload["feedback"][0]["instructions"] = "Extract and contextualize keywords from this feedback."

# For summarization
payload["feedback"][0]["instructions"] = "Provide a summary and recommendations based on this feedback."

# For multiple tools
payload["feedback"][0]["instructions"] = "Analyze the sentiment, categorize into topics, and provide a summary."
```

### Batch Processing

You can process multiple feedback entries in a single request:

```python
payload = {
    "feedback": [
        {
            "feedback_id": "12345",
            "feedback_text": "I really love your product! The quality is excellent and it has made my life so much easier. However, the delivery was a bit delayed which was frustrating.",
            "customer_name": "John Doe",
            "timestamp": "2025-01-10T10:30:00Z",
            "instructions": "Analyze the sentiment and provide a summary."
        },
        {
            "feedback_id": "67890",
            "feedback_text": "The product is defective and customer service was unhelpful. I'm very disappointed with my purchase.",
            "customer_name": "Jane Smith",
            "timestamp": "2025-01-11T14:20:00Z",
            "instructions": "Analyze the sentiment and categorize into topics."
        }
    ]
}
```

## Deployment

### Deploying to AWS

You can deploy the system to AWS using Terraform:

```bash
# Deploy to dev environment
make deploy-dev

# Deploy to production environment
make deploy-prod
```

### CI/CD Pipeline

The project includes a GitHub Actions workflow for CI/CD. The workflow will:

1. Run tests
2. Run linting checks
3. Validate Terraform configuration
4. Deploy to the dev environment on push to main
5. Deploy to the production environment on manual trigger

## Monitoring

### CloudWatch Dashboard

The system creates a CloudWatch dashboard for monitoring performance and health. You can access the dashboard at:

```
https://<region>.console.aws.amazon.com/cloudwatch/home?region=<region>#dashboards:name=intelligent-llm-agent-dashboard-<environment>
```

### Metrics

The system tracks the following metrics:

- **Lambda Metrics**: Invocations, Errors, Duration
- **Cache Metrics**: Cache Hits, Cache Misses, Cache Hit Ratio
- **Tool Metrics**: Tool Execution Time, Tool Success Rate

## Troubleshooting

### Common Issues

1. **Missing API Keys**: Ensure that you have set the `LLM_API_KEY` environment variable.
2. **Invalid Input**: Check that your input data conforms to the expected format.
3. **Rate Limiting**: If you encounter rate limiting errors, reduce the frequency of requests or implement backoff and retry logic.
4. **Permissions**: Ensure that your AWS user or role has the necessary permissions to access Lambda, DynamoDB, and CloudWatch.

### Logging

The system logs events and errors to CloudWatch Logs. You can view the logs at:

```
https://<region>.console.aws.amazon.com/cloudwatch/home?region=<region>#logsV2:log-groups/log-group/$252Faws$252Flambda$252Fintelligent-llm-agent-<environment>
```

## Advanced Usage

### Custom Tools

You can create custom tools by implementing the Tool interface and registering them with the Tool Factory:

```python
from src.tools.base_tool import BaseTool

class CustomTool(BaseTool):
    """Custom tool for specific processing."""
    
    def __init__(self, provider, model, **kwargs):
        """Initialize the custom tool."""
        super().__init__(provider, model, **kwargs)
    
    def execute(self, input_data):
        """Execute the custom tool."""
        # Implement your custom logic here
        return {
            "custom_result": "Your custom result"
        }

# Register the custom tool with the Tool Factory
from src.tools.tool_factory import ToolFactory

ToolFactory.register_tool("custom_tool", CustomTool)
```

### Custom Agents

You can create custom agents by implementing the Agent interface and registering them with the Agent Factory:

```python
from src.agents.base_agent import BaseAgent

class CustomAgent(BaseAgent):
    """Custom agent for specific processing."""
    
    def __init__(self, provider, model, **kwargs):
        """Initialize the custom agent."""
        super().__init__(provider, model, **kwargs)
    
    def process(self, input_data):
        """Process the input data."""
        # Implement your custom logic here
        return {
            "custom_result": "Your custom result"
        }

# Register the custom agent with the Agent Factory
from src.agents.agent_factory import AgentFactory

AgentFactory.register_agent("custom_agent", CustomAgent)
```

### Custom Cache Providers

You can create custom cache providers by implementing the Cache interface and registering them with the Cache Manager:

```python
from src.cache.base_cache import BaseCache

class CustomCache(BaseCache):
    """Custom cache provider."""
    
    def __init__(self, **kwargs):
        """Initialize the custom cache."""
        super().__init__(**kwargs)
    
    def get(self, key):
        """Get a value from the cache."""
        # Implement your custom logic here
        return None
    
    def set(self, key, value, ttl=None):
        """Set a value in the cache."""
        # Implement your custom logic here
        return True
    
    def delete(self, key):
        """Delete a value from the cache."""
        # Implement your custom logic here
        return True

# Register the custom cache with the Cache Manager
from src.cache.cache_manager import CacheManager

CacheManager.register_cache("custom_cache", CustomCache)
```
