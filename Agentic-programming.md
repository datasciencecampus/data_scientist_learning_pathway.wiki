# Agentic Programming

> [Back to pathway](Home) | [Awareness](#awareness) | [Working](#working) | [Practitioner](#practitioner) | [Expert](#expert)

Agentic programming involves developing autonomous systems and AI agents that can perceive their environment, make decisions, take actions, and adapt based on feedback. This includes working with large language models (LLMs), building agent frameworks, and creating systems that operate with minimal human intervention.

> Agentic programming is an emerging specialist topic that complements the GDD data scientist capabilities. It is not a separately named capability in the current GDD data scientist profile.

* **Awareness**: Show understanding of autonomous agents, LLMs, and basic agent architectures; understand when agentic approaches are appropriate.
* **Working**: Build simple agents using LLM APIs, implement basic agent loops, and integrate tools with language models with guidance.
* **Practitioner**: Design and implement complex multi-agent systems, optimise agent behaviour, integrate with external services, and handle edge cases and failures.
* **Expert**: Lead agentic AI strategy within the organisation, design novel agent architectures, mentor colleagues, and evaluate emerging agentic frameworks and methodologies.

The table below shows which skill level each grade should be working at within three to six months of starting a new role.

| GDD role level | Trainee | Associate | Data scientist | Principal | Lead | Head |
| --- | --- | --- | --- | --- | --- | --- |
| Typical skill level | Awareness | Working | Practitioner | Practitioner | Expert | Expert |

```mermaid
flowchart LR
	A[Awareness] --> W[Working] --> P[Practitioner] --> E[Expert]
	classDef awareness fill:#E8F1FF,stroke:#3973B9,color:#17324D
	classDef working fill:#E8F7EE,stroke:#3A8F5B,color:#163B25
	classDef practitioner fill:#FFF4D6,stroke:#C68A00,color:#4A3500
	classDef expert fill:#F5E8F7,stroke:#8B4C99,color:#3A2042
	class A awareness
	class W working
	class P practitioner
	class E expert
```

| Colour | Level | Typical emphasis |
| --- | --- | --- |
| Blue | **Awareness** | Understand the fundamentals |
| Green | **Working** | Apply the skill with support |
| Amber | **Practitioner** | Work independently and share knowledge |
| Purple | **Expert** | Lead, guide, and set best practice |

# General Resources

## LLM and Agent Frameworks

[LangChain Documentation](https://python.langchain.com/) - Most popular framework for building LLM applications and agents.

[AutoGen Documentation](https://microsoft.github.io/autogen/) - Microsoft's framework for multi-agent systems.

[OpenAI API Documentation](https://platform.openai.com/docs) - Primary commercial LLM provider.

[Anthropic Claude API](https://docs.anthropic.com/en/api/getting-started) - Advanced LLM from Anthropic.

## Foundational Concepts

[YouTube: What are AI Agents?](https://www.youtube.com/watch?v=F8NKVhkZZWI) - Conceptual overview of agent-based systems.

[Article: LLMs and Autonomous Agents](https://www.deeplearning.ai/short-courses/ai-agents-in-langgraph/) - Understanding agent paradigms.

[OpenAI: GPT Best Practices](https://platform.openai.com/docs/guides/gpt-best-practices) - Fundamental principles for working with LLMs.

## Cross-References

Agentic programming draws on skills covered throughout this pathway:
* **[[Programming]]** - Strong Python skills essential before working with agent frameworks
* **[[Problem Resolution (Data)]]** - Debugging agents requires systematic troubleshooting and logging
* **[[Testing]]** - Comprehensive testing critical for autonomous systems; edge cases can be dangerous
* **[[Data Analysis and Synthesis]]** - Understanding data formats, validation, and quality matters for agent inputs/outputs

<a id="awareness"></a>
# 🟦 Awareness

## Large Language Model Fundamentals

[Article: How Large Language Models Work](https://www.ibm.com/topics/large-language-models) - Conceptual overview.

[YouTube: Transformers Explained](https://www.youtube.com/watch?v=SyksWAqfQX8) - Understanding the architecture behind LLMs.

[DeepLearning.AI: Generative AI Short Courses](https://www.deeplearning.ai/short-courses/) - Intro to generative AI and LLMs (requires signup).

## When NOT to Use Agentic Approaches

**Important:** Autonomous agents are not appropriate for all scenarios. Consider simpler approaches if:
* Task is well-defined and deterministic — standard functions or simple scripts are safer and faster
* Human oversight is essential — agents reduce transparency and can be difficult to audit
* Safety/compliance risks are high — autonomous systems require rigorous testing and governance
* Latency is critical — LLM calls and reasoning loops add delay
* Explainability is critical — agent reasoning can be opaque to stakeholders
* Cost is constrained — LLM API calls at scale become expensive
* You need 100% reliability — LLMs can hallucinate or make unexpected errors
* Task involves sensitive data — sending data to external LLM APIs may violate policies

[Article: Agentic AI Overview](https://www.anthropic.com/research/agents) - Understanding agent-based approaches.

[YouTube: AI Agents Explained](https://www.youtube.com/watch?v=cal_DqFKX2w) - Visual introduction to agent concepts.

## Common Agent Patterns

[Article: Reflection and Tool Use in LLMs](https://towardsdatascience.com/ai-agents-with-tools-a-deeper-dive-into-structured-outputs-in-langgraph-b02bc46b6f03) - Key agent capabilities.

[OpenAI Function Calling](https://platform.openai.com/docs/guides/function-calling) - Enabling agents to use tools.

## Prompt Engineering Basics

[Article: Prompt Engineering Guide](https://www.promptingguide.ai/) - Comprehensive guide to working with LLMs.

[YouTube: Prompt Engineering Fundamentals](https://www.youtube.com/watch?v=dGF6lNyVD-k) - Core techniques explained.

<a id="working"></a>
# 🟩 Working

## LLM API Integration

[LangChain: Getting Started](https://python.langchain.com/docs/get_started) - Building applications with LLMs.

[Tutorial: Building a Simple Chatbot](https://towardsdatascience.com/building-a-chatbot-with-python-and-openai-api-e3e7c2c4ce2f) - Practical LLM integration example.

[OpenAI Python Client](https://github.com/openai/openai-python) - Official SDK for OpenAI API.

## Basic Agent Development

[LangChain: Agents and Tools](https://python.langchain.com/docs/modules/agents/) - Building agents with LangChain.

[Article: Simple Agent Patterns](https://blog.langchain.dev/agents/) - Common agent architectures.

[YouTube: Building Your First Agent](https://www.youtube.com/watch?v=E1gpED3Kpc8) - Step-by-step agent development.

## Tool Use and Function Calling

[Article: Enabling LLM Tool Use](https://towardsdatascience.com/how-to-use-tools-with-language-models-d5e9f2d3c854) - Connecting agents to external systems.

[LangChain: Tools and Callbacks](https://python.langchain.com/docs/modules/agents/tools/) - Integrating tools with agents.

[Tutorial: Building Agent Tools](https://docs.anthropic.com/en/docs/build-a-system-prompt) - Custom tool development.

## Error Handling and Reliability

[Article: Making LLM Applications Reliable](https://towardsdatascience.com/making-language-model-applications-more-reliable-with-structured-outputs-2b78f0ffc95b) - Handling LLM failures gracefully.

[LangChain: Memory and Callbacks](https://python.langchain.com/docs/modules/agents/how_to/custom_agent_with_tool_retrieval/) - Maintaining state in agents.

## Common Use Cases

[Article: RAG - Retrieval Augmented Generation](https://towardsdatascience.com/retrieval-augmented-generation-rag-explained-f3d0a2398666) - Connecting agents to knowledge bases.

[LangChain: Question Answering over Documents](https://python.langchain.com/docs/use_cases/question_answering/) - Building document Q&A systems.

[Tutorial: Building Search-enabled Agents](https://blog.langchain.dev/web-search-agent/) - Agents with external data retrieval.

<a id="practitioner"></a>
# 🟨 Practitioner

## Advanced Agent Architectures

[AutoGen: Multi-Agent Conversation Framework](https://microsoft.github.io/autogen/docs/tutorial/introduction/) - Building systems with multiple agents.

[LangGraph Documentation](https://langchain-ai.github.io/langgraph/) - Stateful multi-agent orchestration.

[Article: Agent Design Patterns](https://towardsdatascience.com/ai-agent-design-patterns-for-production-63a13c2b2bfb) - Proven patterns for complex systems.

## LLM Fine-tuning and Customization

[OpenAI Fine-tuning Guide](https://platform.openai.com/docs/guides/fine-tuning) - Customizing models for specific tasks.

[HuggingFace Fine-tuning](https://huggingface.co/docs/transformers/training) - Fine-tuning open-source models.

[Article: When to Fine-tune vs Prompt Engineer](https://towardsdatascience.com/fine-tuning-large-language-models-vs-prompt-engineering-4a4e6d5a7c89) - Choosing approaches.

## Retrieval Augmented Generation (RAG) Systems

[LangChain: RAG Tutorial](https://python.langchain.com/docs/use_cases/question_answering/quickstart) - Complete RAG implementation.

[Article: Advanced RAG Techniques](https://towardsdatascience.com/advanced-rag-patterns-part-1-retrieval-b4fa2c4b4659) - Improving retrieval systems.

[Langsmith: Evaluation Frameworks](https://docs.smith.langchain.com/) - Evaluating RAG and agent systems.

## Agent Memory and Context Management

[Article: Types of LLM Memory](https://towardsdatascience.com/prompt-engineering-memory-management-in-llms-48fa51a4a1a6) - Maintaining state across interactions.

[LangChain: Memory Types](https://python.langchain.com/docs/modules/memory/) - Different memory strategies.

## Performance Optimization

[Article: Optimizing LLM Inference](https://huggingface.co/docs/transformers/performance) - Reducing latency and costs.

[Prompt Caching Techniques](https://platform.openai.com/docs/guides/prompt-caching) - Efficient prompt usage.

[Token Optimization Strategies](https://towardsdatascience.com/optimizing-tokens-in-large-language-models-3c3d82a6b3f8) - Reducing API costs.

## Safety and Responsible Agent Deployment

[Article: AI Safety in Autonomous Systems](https://www.anthropic.com/research/interp) - Safety considerations for agents.

[OpenAI: Safety Best Practices](https://platform.openai.com/docs/guides/safety-best-practices) - Responsible LLM usage.

[Article: Agent Guardrails and Constraints](https://towardsdatascience.com/putting-guardrails-on-large-language-models-a5c16b9d3e6e) - Controlling agent behavior.

<a id="expert"></a>
# 🟪 Expert

## Research and Novel Approaches

[ArXiv: Agent-Related Papers](https://arxiv.org/search/?query=agent&searchtype=all) - Latest research in autonomous agents.

[Article: Emerging Agent Paradigms](https://www.anthropic.com/research) - Frontier approaches to agentic AI.

## Building Custom LLMs and Specialized Agents

[HuggingFace: Training from Scratch](https://huggingface.co/docs/transformers/training) - Building custom language models.

[Article: Domain-Specific Agent Development](https://towardsdatascience.com/domain-specific-language-models-5ce8e9ceeb8d) - Specialized agent design.

## Multi-Agent Systems and Orchestration

[JADE Multi-Agent Framework](https://jade.tilab.com/) - Enterprise multi-agent systems.

[Article: Multi-Agent Collaboration Patterns](https://towardsdatascience.com/multi-agent-systems-architectures-and-patterns-eaefc9a94cca) - Designing agent teams.

[Research: Emergent Behavior in Multi-Agent Systems](https://arxiv.org/abs/2302.00805) - Understanding agent interactions.

## Production Agent Deployment

[Article: Deploying Agents at Scale](https://towardsdatascience.com/deploying-machine-learning-models-to-production-part-2-agents-and-services-e3a488a3e85a) - Production considerations.

[Monitoring and Observability](https://www.anthropic.com/research/monitoring-ai-systems) - Tracking agent behavior in production.

## Ethical Considerations and Alignment

[Article: AI Alignment and Agent Behavior](https://www.anthropic.com/research/alignment) - Ensuring agents behave as intended.

[Constitutional AI Approach](https://www.anthropic.com/research/constitutional-ai-harmlessness-from-ai-feedback) - Aligning agent behavior with values.

## ONS Governance and Policy for AI Agents and LLMs

**Important:** Before working with LLMs and autonomous agents at ONS, you must understand and comply with current organisational policies:

* Review the [ONS AI Governance Guidance](https://officenationalstatistics.sharepoint.com/sites/onswiki) (check for current policies on LLM usage, approved vendors, and data handling)
* Understand which LLM providers and tools are approved for use at ONS
* Be aware of restrictions on data that can be sent to external LLM APIs
* Document all agent behaviours, limitations, and potential risks
* Ensure transparency about when users are interacting with autonomous systems
* See [Data Knowledge Hub](https://officenationalstatistics.sharepoint.com/sites/onswiki/SitePages/Data-Knowledge-Hub.aspx) for current guidance

At time of writing, check with your team lead about approved AI tools and services. Policies are evolving rapidly and may change.

## Mentoring and Leadership

Lead agentic AI practice through:
* Establishing agent development standards and best practices
* Conducting code reviews of agent systems
* Teaching agentic AI concepts to colleagues
* Evaluating new frameworks and LLM providers
* Contributing to organisational AI strategy
* Addressing governance and compliance for autonomous systems
* Ensuring ethical and responsible use of AI agents across the organisation
