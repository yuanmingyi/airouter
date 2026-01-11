# Gateway API

AI service proxy endpoints for accessing Claude, OpenAI, Gemini, and Antigravity APIs.

## Endpoint Summary

### Claude API Compatibility

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| POST | `/v1/messages` | Create message | API Key |
| GET | `/v1/models` | List models | API Key |

### OpenAI API Compatibility

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| POST | `/v1/chat/completions` | Chat completion | API Key |
| POST | `/v1/completions` | Text completion | API Key |
| GET | `/v1/models` | List models | API Key |

### Gemini API

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| POST | `/v1beta/models/*:generateContent` | Generate content | API Key |
| POST | `/v1beta/models/*:streamGenerateContent` | Stream generate content | API Key |

### Antigravity Routes

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| POST | `/antigravity/v1/messages` | Claude-compatible endpoint | API Key |
| POST | `/antigravity/v1beta/models/*:generateContent` | Gemini-compatible endpoint | API Key |

---

## Table of Contents

- [Overview](#overview)
- [Claude API](#claude-api)
- [OpenAI API](#openai-api)
- [Gemini API](#gemini-api)
- [Antigravity API](#antigravity-api)

---

## Overview

The gateway provides unified access to multiple AI service platforms through a single API key. All gateway endpoints require **API Key authentication**.

**Authentication Header:**
```
Authorization: Bearer sk-your_api_key_here
```

---

## Claude API

Claude-compatible API endpoints. See [Anthropic's Message API documentation](https://docs.anthropic.com/claude/reference/messages-post) for full request/response formats.

### Create Message

**Endpoint:** `POST /v1/messages`

**Authentication:** API Key

**Request Body:**
```json
{
  "model": "claude-3-sonnet-20240229",
  "max_tokens": 1024,
  "messages": [
    {
      "role": "user",
      "content": "Hello, Claude!"
    }
  ],
  "stream": false,
  "temperature": 0.7
}
```

**Response:**
```json
{
  "id": "msg_abc123",
  "type": "message",
  "role": "assistant",
  "content": [
    {
      "type": "text",
      "text": "Hello! How can I help you today?"
    }
  ],
  "model": "claude-3-sonnet-20240229",
  "stop_reason": "end_turn",
  "stop_sequence": null,
  "usage": {
    "input_tokens": 10,
    "output_tokens": 25
  }
}
```

---

### Count Tokens

**Endpoint:** `POST /v1/messages/count_tokens`

**Authentication:** API Key

**Request Body:** Same as Create Message

**Response:**
```json
{
  "input_tokens": 10
}
```

---

### List Models

**Endpoint:** `GET /v1/models`

**Authentication:** API Key

**Response:**
```json
{
  "object": "list",
  "data": [
    {
      "id": "claude-3-sonnet-20240229",
      "name": "Claude 3 Sonnet",
      "type": "model"
    },
    {
      "id": "claude-3-opus-20240229",
      "name": "Claude 3 Opus",
      "type": "model"
    },
    {
      "id": "claude-3-haiku-20240307",
      "name": "Claude 3 Haiku",
      "type": "model"
    }
  ]
}
```

---

### Get Usage (CC Switch)

**Endpoint:** `GET /v1/usage`

**Authentication:** API Key

**Response:**
```json
{
  "balance": 100.0
}
```

---

## OpenAI API

OpenAI-compatible API endpoints. See [OpenAI's Chat Completion documentation](https://platform.openai.com/docs/api-reference/chat/create) for full details.

### Create Chat Completion

**Endpoint:** `POST /v1/responses` or `POST /responses`

**Authentication:** API Key

**Request Body:**
```json
{
  "model": "gpt-4",
  "messages": [
    {
      "role": "system",
      "content": "You are a helpful assistant."
    },
    {
      "role": "user",
      "content": "Hello!"
    }
  ],
  "temperature": 0.7,
  "max_tokens": 150
}
```

**Response:**
```json
{
  "id": "chatcmpl-abc123",
  "object": "chat.completion",
  "created": 1677652288,
  "model": "gpt-4",
  "choices": [
    {
      "index": 0,
      "message": {
        "role": "assistant",
        "content": "Hello! How can I assist you today?"
      },
      "finish_reason": "stop"
    }
  ],
  "usage": {
    "prompt_tokens": 10,
    "completion_tokens": 20,
    "total_tokens": 30
  }
}
```

---

## Gemini API

Gemini-compatible API endpoints. Requires both API Key authentication and Google OAuth token.

### List Models

**Endpoint:** `GET /v1beta/models`

**Authentication:** API Key + Google Auth

**Headers:**
```
Authorization: Bearer sk-your_api_key_here
X-Google-Authorization: Bearer ya29.google_oauth_token
```

**Response:**
```json
{
  "models": [
    {
      "name": "models/gemini-1.5-pro",
      "displayName": "Gemini 1.5 Pro",
      "description": "Best for complex tasks"
    },
    {
      "name": "models/gemini-1.5-flash",
      "displayName": "Gemini 1.5 Flash",
      "description": "Fast and cost-effective"
    }
  ]
}
```

---

### Generate Content

**Endpoint:** `POST /v1beta/models/{model}:generateContent`

**Authentication:** API Key + Google Auth

**Request Body:**
```json
{
  "contents": [
    {
      "parts": [
        {
          "text": "Hello!"
        }
      ]
    }
  ],
  "generationConfig": {
    "temperature": 0.7,
    "maxOutputTokens": 1024
  }
}
```

**Response:**
```json
{
  "candidates": [
    {
      "content": {
        "parts": [
          {
            "text": "Hello! How can I help you?"
          }
        ],
        "role": "model"
      },
      "finishReason": "STOP"
    }
  ],
  "usageMetadata": {
    "promptTokenCount": 10,
    "candidatesTokenCount": 25,
    "totalTokenCount": 35
  }
}
```

---

### Stream Generate Content

**Endpoint:** `POST /v1beta/models/{model}:streamGenerateContent?alt=sse`

**Authentication:** API Key + Google Auth

**Request Body:** Same as generate content

**Response:** Server-Sent Events stream

---

## Antigravity API

Antigravity-specific endpoints with enhanced features including image generation.

### List Models

**Endpoint:** `GET /antigravity/models`

**Authentication:** API Key

**Response:**
```json
{
  "object": "list",
  "data": [
    {
      "id": "claude-3-sonnet-20240229",
      "type": "model",
      "supports_image_generation": true
    }
  ]
}
```

---

### Create Message

**Endpoint:** `POST /antigravity/v1/messages`

**Authentication:** API Key

Same request/response format as Claude API

---

### Generate Content (Gemini)

**Endpoint:** `POST /antigravity/v1beta/models/{model}:generateContent`

**Authentication:** API Key

Same request/response format as Gemini API (without Google Auth required)

---

## Streaming

All gateway endpoints support streaming responses. Set `stream: true` in the request body.

### Streaming Request (Claude)

```bash
curl -X POST http://localhost:8080/v1/messages \
  -H "Authorization: Bearer sk-your_api_key" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "claude-3-sonnet-20240229",
    "max_tokens": 1024,
    "messages": [{"role": "user", "content": "Count to 10"}],
    "stream": true
  }'
```

### Streaming Response Format

```
data: {"type":"message_start","message":{"id":"msg_abc123","type":"message","role":"assistant"}}

data: {"type":"content_block_start","index":0,"content_block":{"type":"text","text":""}}

data: {"type":"content_block_delta","index":0,"delta":{"type":"text_delta","text":"1"}}

data: {"type":"content_block_delta","index":0,"delta":{"type":"text_delta","text":", 2"}}

...

data: {"type":"content_block_stop","index":0}

data: {"type":"message_stop"}
```

---

## Examples

### cURL Examples

```bash
# Claude API - Create message
curl -X POST http://localhost:8080/v1/messages \
  -H "Authorization: Bearer sk-your_api_key" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "claude-3-sonnet-20240229",
    "max_tokens": 1024,
    "messages": [{"role": "user", "content": "Hello!"}]
  }'

# List Claude models
curl -X GET http://localhost:8080/v1/models \
  -H "Authorization: Bearer sk-your_api_key"

# OpenAI-compatible request
curl -X POST http://localhost:8080/v1/responses \
  -H "Authorization: Bearer sk-your_api_key" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-4",
    "messages": [{"role": "user", "content": "Hello!"}]
  }'

# Gemini request (requires Google OAuth token)
curl -X POST "http://localhost:8080/v1beta/models/gemini-1.5-pro:generateContent" \
  -H "Authorization: Bearer sk-your_api_key" \
  -H "X-Google-Authorization: Bearer ya29.google_token" \
  -H "Content-Type: application/json" \
  -d '{
    "contents": [{"parts": [{"text": "Hello!"}]}]
  }'
```

### JavaScript Examples

```javascript
// Claude API - Create message
const claudeRequest = async (apiKey, message) => {
  const response = await fetch('http://localhost:8080/v1/messages', {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${apiKey}`,
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      model: 'claude-3-sonnet-20240229',
      max_tokens: 1024,
      messages: [{ role: 'user', content: message }]
    })
  });
  return await response.json();
};

// Streaming request
const streamRequest = async (apiKey, message) => {
  const response = await fetch('http://localhost:8080/v1/messages', {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${apiKey}`,
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      model: 'claude-3-sonnet-20240229',
      max_tokens: 1024,
      messages: [{ role: 'user', content: message }],
      stream: true
    })
  });

  const reader = response.body.getReader();
  const decoder = new TextDecoder();

  while (true) {
    const { done, value } = await reader.read();
    if (done) break;

    const chunk = decoder.decode(value);
    const lines = chunk.split('\n');

    for (const line of lines) {
      if (line.startsWith('data: ')) {
        const data = JSON.parse(line.slice(6));
        console.log(data);
      }
    }
  }
};

// Usage
claudeRequest('sk-your_api_key', 'Hello, Claude!')
  .then(data => console.log(data.content[0].text));
```

### Python Examples

```python
import requests

# Claude API - Create message
def claude_request(api_key: str, message: str):
    response = requests.post(
        'http://localhost:8080/v1/messages',
        headers={'Authorization': f'Bearer {api_key}'},
        json={
            'model': 'claude-3-sonnet-20240229',
            'max_tokens': 1024,
            'messages': [{'role': 'user', 'content': message}]
        }
    )
    return response.json()

# Streaming request
def stream_request(api_key: str, message: str):
    response = requests.post(
        'http://localhost:8080/v1/messages',
        headers={'Authorization': f'Bearer {api_key}'},
        json={
            'model': 'claude-3-sonnet-20240229',
            'max_tokens': 1024,
            'messages': [{'role': 'user', 'content': message}],
            'stream': True
        },
        stream=True
    )

    for line in response.iter_lines():
        if line:
            line = line.decode('utf-8')
            if line.startswith('data: '):
                data = json.loads(line[6:])
                print(data)

# Usage
result = claude_request('sk-your_api_key', 'Hello, Claude!')
print(result['content'][0]['text'])
```

---

## Error Responses

Gateway errors follow the platform's error format:

### Claude Format
```json
{
  "type": "error",
  "error": {
    "type": "invalid_request_error",
    "message": "Invalid request"
  }
}
```

### OpenAI Format
```json
{
  "error": {
    "message": "Invalid request",
    "type": "invalid_request_error",
    "code": null
  }
}
```

---

## See Also

- [API Keys API](./api-keys.md) - Create and manage API keys
- [Usage API](./usage.md) - Track your usage
- [Common Reference](./common.md) - Authentication methods
