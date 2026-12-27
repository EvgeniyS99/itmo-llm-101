# Lecture 4: Introduction to LangGraph

This lecture focuses on stateful LLM workflows built as graphs. It covers graph state, nodes and transitions, persistence, interrupts, streaming, tool execution, and a basic Gradio chat interface.

## Learning Outcomes

After this lecture, participants will be able to:

- model stateful LLM applications as LangGraph graphs;
- implement nodes, transitions, conditional routing, and tool execution;
- use checkpointing and interrupts for persistent human-in-the-loop workflows;
- stream graph and model events to a client interface;
- connect a LangGraph application to a Gradio chat UI.

## Materials

- [Presentation: Introduction to LangGraph](langgraph_introduction.pdf)
- [Presentation: Gradio](gradio_part.pdf)
- [Seminar 4: LangGraph](seminar_4_langgraph.ipynb)
- [Seminar 5: Gradio](seminar_5_gradio.ipynb)
- [Homework](hw_3.ipynb)

The LangGraph seminar loads `BASE_URL`, `MODEL_NAME`, and `API_KEY` from a local `.env` file.
