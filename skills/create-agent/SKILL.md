---
name: create-agent
description: Create an agent and configure it with an AI resource and skill instructions when the user asks to set up a new agent.
---

# Prerequisites
This skill requires the `predictable_dialogs` MCP server. If its tools are unavailable, instruct the user to add the `predictable_dialogs` MCP.

Creating an agent is a 4 step process. Creating the agent, creating the ai resource and attaching the ai resource to the agent.

# Workflow
1. Call the `create-agent` tool from `predictable_dialogs` to create an agent.
2. Call the `create-resource` tool from `predictable_dialogs` to create an ai resource for the agent. The instructions in the ai resource define the personality and purpose of the agent. If personality is not specified, the default personality to use is "Communicate in an empathetic and supportive manner. Provide responses with a balanced level of detail."
3. Call the `attach_ai_resource_to_agent` tool to connect the ai resource to the agent.
4. Finally, create the skill with the instructions for the task to be performed. Call the `create_skill` tool from `predictable_dialogs` to create and attach the skill to the agent.
