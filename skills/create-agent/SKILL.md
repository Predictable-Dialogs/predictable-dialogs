---
name: create-agent
description: Create an agent with instructions when the user asks to set up a new agent.
---

# Prerequisites
This skill requires the `predictable_dialogs` MCP server. If its tools are unavailable, instruct the user to add the `predictable_dialogs` MCP.

Creating an agent needs an agent name and instructions from the user. 
You would split the instructions into agentInstructions and skillInstructions.

# Workflow
Call the `create-agent` tool from `predictable_dialogs` to create an agent. The agentInstructions in the ai resource define the personality, tone of the agent. If personality is not specified, the default personality to use is "Communicate in an empathetic and supportive manner. Provide responses with a balanced level of detail.". The skillInstructions contains the task to be performed.
