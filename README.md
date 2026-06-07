

# Common Ways to Connect to AI Models

How AI models are typically accessed and integrated


## About

This document provides a high-level overview of the most common ways applications connect to AI models, from self-hosted deployments to provider APIs, enterprise platforms, gateways, and model-agnostic frameworks. 


Presentation slides:
- https://docs.google.com/presentation/d/1bTyCjtO9N7pElnGWnl3DxVvg4YNnLpuA-ns7yw-rHQA/edit?usp=sharing

<br>


## Intro

- Modern AI applications can connect to models in several ways, each offering different trade-offs in control, flexibility, cost, and operational complexity. 
- Teams may choose to host models themselves, access them through provider APIs, or use tools that make it easier to switch between models. 
- Understanding these options helps engineers select the right approach for their application's requirements and scale.

<br>


## Common Ways to Connect to AI Models

A. Self-Hosting (for open-weight models)
    - Running models on your own infrastructure and inference stack.

B. Direct API Access
    - Connecting to an AI provider through its API.

C. AI Gateways (Multi-Provider APIs)
    - Using third-party services that provide a unified API to access and switch between multiple model providers.

D. Enterprise AI Platforms (Managed AI Infrastructure)
    - Using enterprise AI platforms that combine model access with built-in tools for security, governance, deployment, and scaling.

E. Model-Agnostic Frameworks and Libraries
    - Using tools that abstract model-specific details to build applications across different models and deployment setups.

Note: These are just some possibilities, there's many options, variations, etc.

<br>


## A. Self-Hosting (open-weight and custom models)

> Hosting and serving your own models on your own infrastructure and inference stack.

Popular inference engines:
- vLLM
- Ollama
- ...

Benefits:
- Full control and customization
- Data stays in your environment
- No per-token API fees

Challenges:
- Infrastructure costs
- Deployment complexity
- Maintenance

<br>


## B. Direct API Access

> Connecting to an AI provider through its API.

Popular AI Providers: 
- OpenAI API, Anthropic API, Gemini API...

Benefits:
- Simple and fast to get started
- Access to state-of-the-art models
- High reliability and scalability
- No infrastructure management required

Challenges:
- Pay-per-token costs
- Vendor lock-in (provider-specific APIs)
- Less control over infrastructure and deployment
- Data leaves your environment (depending on setup)

<br>


## C. AI Gateways (Multi-Provider APIs)

> Using third-party services that provide a unified API to access and switch between providers.

Popular AI Gateways:
- OpenRouter
- LiteLLM

Benefits:
- Access to many providers through a single API
- Easy model switching
- Allows quick experimentation across models
- Reduced vendor lock-in

Challenges:
- Added dependency layer
- Some provider-specific or latest features may not be available

<br>


## D. Enterprise AI Platforms

> Using enterprise AI platforms that combine model access with built-in tools for security, governance, deployment, and scaling.

Popular Enterprise AI Platforms:
- AWS Bedrock
- Google Vertex AI
- Azure AI Foundry

Benefits:
- Enterprise-grade security and compliance
- Access to multiple models with tools for deployment, fine-tuning, and customization
- Monitoring, logging, and governance features

Challenges:
- More complex and heavier setup
- Vendor ecosystem lock-in
- Less flexibility than raw APIs or gateways
- Can be more expensive due to added managed and enterprise features

<br>


## E. Model-Agnostic Frameworks and Libraries

> Using tools that abstract model-specific details to build applications across different models and deployment setups.


Popular tools:
- LangChain / LangGraph
- LlamaIndex

Characteristics:
- Unified interface across multiple models
- Focus on application logic (not model details)
- Built-in support for tools, memory, retrieval, agents (varies by framework)
- Can work with APIs, AI gateways, enterprise AI platforms, or self-hosted models

Typical use cases:
- RAG (retrieval-augmented generation) systems
- AI agents and workflows
- Multi-step reasoning pipelines

