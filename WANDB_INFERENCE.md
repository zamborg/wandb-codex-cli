# Using Weights & Biases Inference with Codex CLI

This guide explains how to use Weights & Biases (wandb) Inference service with codex-cli to leverage hosted models.

## Prerequisites

1. **wandb Account**: You need a wandb account. Sign up at [https://wandb.ai](https://wandb.ai) if you don't have one.
2. **API Key**: Get your API key from [https://wandb.ai/authorize](https://wandb.ai/authorize)
3. **Access to wandb Inference**: Ensure you have access to wandb's inference service.

## Setup

### 1. Set Environment Variables

Set your wandb API key as an environment variable:

```bash
export WANDB_API_KEY="your-api-key-here"
```

Optionally, set a custom project for usage tracking (defaults to "zubin-dump"):

```bash
export WANDB_PROJECT="your-team/your-project"
```

### 2. Configure Codex CLI

The wandb provider is built into codex-cli. You can use it in two ways:

#### Option A: Use the built-in wandb provider

```bash
codex --model-provider wandb --model "moonshotai/Kimi-K2-Instruct" "Tell me a joke"
```

#### Option B: Configure via config file

Create or edit `~/.codex/config.toml`:

```toml
model_provider_id = "wandb"
model = "moonshotai/Kimi-K2-Instruct"

[model_providers.wandb]
name = "Weights & Biases Inference"
base_url = "https://api.inference.wandb.ai/v1"
env_key = "WANDB_API_KEY"
env_key_instructions = "Get your API key from https://wandb.ai/authorize"
wire_api = "chat"
http_headers = { project = "zubin-dump" }
env_http_headers = { project = "WANDB_PROJECT" }
```

## Available Models

wandb Inference supports various models. Some examples include:

- `moonshotai/Kimi-K2-Instruct`
- `mistralai/Mixtral-8x7B-Instruct-v0.1`
- `meta-llama/Llama-2-70b-chat-hf`

Check the wandb inference documentation for the complete list of available models.

## Usage Examples

### Basic Usage

```bash
# Set your API key
export WANDB_API_KEY="your-api-key-here"

# Use wandb provider with a specific model
codex --model-provider wandb --model "moonshotai/Kimi-K2-Instruct" "Write a Python function to calculate fibonacci numbers"
```

### With Custom Project Tracking

```bash
# Set API key and project
export WANDB_API_KEY="your-api-key-here"
export WANDB_PROJECT="my-team/my-project"

# Use the model
codex --model-provider wandb --model "moonshotai/Kimi-K2-Instruct" "Help me debug this code"
```

### Interactive Mode

```bash
# Set environment variables
export WANDB_API_KEY="your-api-key-here"

# Start interactive session
codex --model-provider wandb --model "moonshotai/Kimi-K2-Instruct"
```

## Configuration Options

The wandb provider supports the following configuration options:

| Option | Default | Description |
|--------|---------|-------------|
| `base_url` | `https://api.inference.wandb.ai/v1` | wandb inference API endpoint |
| `env_key` | `WANDB_API_KEY` | Environment variable for API key |
| `wire_api` | `chat` | Uses OpenAI-compatible chat completions API |
| `project` | `zubin-dump` | Default project for usage tracking |

### Headers

The provider automatically sends the following headers:

- `Authorization: Bearer <WANDB_API_KEY>` - API authentication
- `project: <project-name>` - For usage tracking (defaults to "zubin-dump")

You can override the project by setting the `WANDB_PROJECT` environment variable.

## Troubleshooting

### Authentication Issues

If you get authentication errors:

1. Verify your API key is correct: `echo $WANDB_API_KEY`
2. Ensure you have access to wandb inference
3. Check the API key has the necessary permissions

### Model Not Found

If you get model not found errors:

1. Verify the model name is correct
2. Check if the model is available in wandb inference
3. Ensure your account has access to the specific model

### Network Issues

If you experience connectivity issues:

1. Check your internet connection
2. Verify you can reach `https://api.inference.wandb.ai`
3. Check if you're behind a corporate firewall

### Usage Tracking

The `project` header is used by wandb for usage tracking and billing. Make sure to:

1. Use a valid team/project format: `"team-name/project-name"`
2. Set `WANDB_PROJECT` environment variable for custom projects
3. Coordinate with your team on project naming conventions

## Support

For issues related to:
- **Codex CLI**: Open an issue at the codex-cli repository
- **wandb Inference**: Contact wandb support or check their documentation
- **API Access**: Check your wandb account settings and permissions

## Advanced Usage

### Custom Configuration

You can create a custom provider configuration in your `~/.codex/config.toml` for different endpoints or settings:

```toml
[model_providers.wandb-custom]
name = "Custom wandb Setup"
base_url = "https://api.inference.wandb.ai/v1"
env_key = "WANDB_API_KEY"
wire_api = "chat"
http_headers = { project = "my-team/special-project" }
request_max_retries = 3
stream_max_retries = 2
```

Then use it with:

```bash
codex --model-provider wandb-custom --model "your-model" "Your prompt"
```