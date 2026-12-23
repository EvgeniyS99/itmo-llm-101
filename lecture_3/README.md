# Lecture 3: Introduction to LangChain

This lecture introduces LangChain as a framework for building LLM applications, covering chat models, message types, prompt templates, LCEL and Runnables, streaming, batching, runtime configuration, callbacks, fallbacks, and retries. It explores how tool calling and structured output work under the hood, from tool schemas and chat templates to inference-server parsers and guided decoding. The lecture also discusses the limitations of chain-based workflows and the motivation for LangGraph. The homework applies these concepts to a simple math tutor chain.

## Learning Outcomes

After this lecture, participants will be able to:

- compose reusable LLM pipelines using LCEL and Runnables;
- work with chat models, message roles, prompts, streaming, batching, runtime configuration, callbacks, fallbacks, and retries;
- define and execute tools using typed arguments and Pydantic schemas;
- explain how tool schemas, chat templates, and inference-server parsers enable tool calling;
- implement structured output with JSON schemas and explain the role of guided decoding;
- identify the limitations of chain-based workflows for stateful and agentic applications.

## Materials

- [Presentation: Introduction to LangChain](langchain_introduction.pdf)
- [Seminar notebook](seminar_3.ipynb)
- [Homework](hw_2.ipynb)
