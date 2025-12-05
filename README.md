# Four-Role-Multi-Agent-Based-on-LangGraph
基于 LangGraph 的四角色多智能体（Communicator / Analyzer / Supervisor / Executor），通过 FastAPI 提供 API（含 OpenAI 风格接口）。后端默认接入本地 Ollama 的 `llama-3.2-3b-Instruct` 模型；当模型不可用时回退到启发式规则，保证最小可用。
