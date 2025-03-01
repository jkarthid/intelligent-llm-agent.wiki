# API Documentation

## Overview

The Intelligent LLM Agent API provides endpoints for processing customer feedback using various LLM-powered tools. The API is implemented as an AWS Lambda function with a function URL endpoint.

## Base URL

The base URL for the API depends on your deployment environment:

- **Development**: `https://<lambda-function-url>.lambda-url.<region>.on.aws/`
- **Production**: `https://<lambda-function-url>.lambda-url.<region>.on.aws/`

## Authentication

The API uses AWS IAM authentication for production environments. For development and testing, authentication may be disabled.

## Endpoints

### Process Feedback

Processes customer feedback using the intelligent LLM agent system.

**URL**: `/`

**Method**: `POST`

**Request Body**:

```json
{
  "feedback": [
    {
      "feedback_id": "string",
      "feedback_text": "string",
      "customer_name": "string",
      "timestamp": "string",
      "instructions": "string"
    }
  ]
}
```

**Request Parameters**:

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| feedback | array | Yes | Array of feedback entries to process |
| feedback_id | string | Yes | Unique identifier for the feedback |
| feedback_text | string | Yes | The customer feedback text to process |
| customer_name | string | Yes | Name of the customer who provided the feedback |
| timestamp | string | Yes | ISO 8601 timestamp of when the feedback was provided |
| instructions | string | No | Optional instructions for processing the feedback |

**Response**:

```json
{
  "results": [
    {
      "feedback_id": "string",
      "tools_executed": ["string"],
      "sentiment_analysis": {
        "overall_sentiment": "string",
        "scores": {
          "positive": "number",
          "negative": "number",
          "neutral": "number"
        },
        "explanation": "string"
      },
      "topic_categorization": {
        "primary_topic": "string",
        "secondary_topics": ["string"],
        "confidence_scores": {
          "topic1": "number",
          "topic2": "number"
        }
      },
      "keyword_contextualization": {
        "keywords": ["string"],
        "context": {
          "keyword1": "string",
          "keyword2": "string"
        },
        "importance_scores": {
          "keyword1": "number",
          "keyword2": "number"
        }
      },
      "summarization": {
        "summary": "string",
        "recommendations": ["string"],
        "key_points": ["string"]
      },
      "processing_time": "number",
      "cache_hit": "boolean"
    }
  ]
}
```

**Response Fields**:

| Field | Type | Description |
|-------|------|-------------|
| results | array | Array of processed feedback results |
| feedback_id | string | Unique identifier for the feedback |
| tools_executed | array | List of tools that were executed for this feedback |
| sentiment_analysis | object | Results of sentiment analysis (if executed) |
| topic_categorization | object | Results of topic categorization (if executed) |
| keyword_contextualization | object | Results of keyword contextualization (if executed) |
| summarization | object | Results of summarization (if executed) |
| processing_time | number | Total processing time in seconds |
| cache_hit | boolean | Whether the results were retrieved from cache |

**Error Response**:

```json
{
  "error": "string",
  "error_type": "string",
  "feedback_id": "string",
  "suggestion": "string"
}
```

**Error Fields**:

| Field | Type | Description |
|-------|------|-------------|
| error | string | Error message |
| error_type | string | Type of error (e.g., ValueError, KeyError) |
| feedback_id | string | Feedback ID associated with the error |
| suggestion | string | Suggestion for resolving the error |

**Example Request**:

```json
{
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
```

**Example Response**:

```json
{
  "results": [
    {
      "feedback_id": "12345",
      "tools_executed": ["sentiment_analysis", "summarization"],
      "sentiment_analysis": {
        "overall_sentiment": "positive",
        "scores": {
          "positive": 0.8,
          "negative": 0.1,
          "neutral": 0.1
        },
        "explanation": "The text expresses satisfaction with the product but mentions a minor issue with delivery."
      },
      "summarization": {
        "summary": "Customer is satisfied with the product quality but experienced delivery delays, which caused frustration.",
        "recommendations": [
          "Improve delivery logistics to reduce delays",
          "Proactively communicate shipping status to customers"
        ],
        "key_points": [
          "Product quality is good",
          "Delivery was delayed",
          "Customer experienced frustration"
        ]
      },
      "processing_time": 1.25,
      "cache_hit": false
    }
  ]
}
```

## Rate Limiting

The API is subject to rate limiting based on the AWS Lambda concurrency limits and the rate limits of the underlying LLM providers.

## Error Codes

| Status Code | Description |
|-------------|-------------|
| 200 | Success |
| 400 | Bad Request - Invalid input data |
| 401 | Unauthorized - Authentication failed |
| 403 | Forbidden - Insufficient permissions |
| 404 | Not Found - Resource not found |
| 429 | Too Many Requests - Rate limit exceeded |
| 500 | Internal Server Error - Server-side error |

## Best Practices

1. **Batch Processing**: When possible, batch multiple feedback entries in a single request to reduce overhead.
2. **Caching**: The system implements caching to improve performance and reduce costs. Identical requests will be served from the cache.
3. **Instructions**: Provide clear instructions to guide the processing of feedback. For example, specify which aspects of the feedback to focus on.
4. **Error Handling**: Implement proper error handling in your client code to handle API errors gracefully.
