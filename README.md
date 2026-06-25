# Implement Human-in-the-Loop Middleware for LangChain Agent

## Requirements
- [high] Configure Agent with Middleware: Create the agent using create_agent, include HumanInTheLoopMiddleware with interrupt_on for the desired tool(s) and a description_prefix. Attach a MemorySaver as the checkpointer to persist state across pauses.
- [high] Invoke Agent with Thread ID: Call agent.invoke with a user message and a config containing a unique thread_id (e.g., {'configurable':{'thread_id':'session-1'}}).
- [high] Detect Interrupt and Extract Action Requests: After invocation, check for the '__interrupt__' key in the result. If present, extract action_requests and review_configs from result['__interrupt__'][0].value for display and decision collection.
- [high] Display Tool Calls and Collect Decisions: Iterate over action_requests, print each tool name, arguments, and optional description. Prompt the user for each action to choose approve or reject (optionally edit). Build a decisions list matching the order of action_requests, using {'type':'approve'} or {'type':'reject','message':<reason>} structures.
- [high] Resume Execution via Command: Invoke the agent again with Command(resume={'decisions': decisions}) and the same config. Verify that the agent continues execution and check for any further interrupts.
- [normal] Ensure Persistence Across Pauses: Confirm that the MemorySaver correctly stores the agent's state so that resuming restores the context and tool call history.
