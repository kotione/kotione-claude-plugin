---
name: agent-pilot-review
description: Review an AI agent or automation before it is built. Use when someone wants to build, scope, plan or evaluate an AI agent, a workflow automation, a skill or a multi-agent system, or asks "should this be an agent?", "what should I build?" or "is this safe to automate?". Maps the agent's steps, sets a permission level for each tool, decides where a person must check, separates what is proven from what is only assumed, and recommends the simplest build method, including "you don't need an agent".
---

# Agent pilot review (KotiOne)

Run a short review *before* anyone writes agent code. The goal is the simplest thing that will work, with the
checks a pilot needs, not the most impressive architecture.

## When to use

- Someone describes a process they want an AI agent, automation or assistant to handle.
- Someone is about to build an agent and asks how, or which framework or platform to use.
- Someone asks whether a task needs an agent at all.

Don't use it for questions about a specific framework's API, or for an agent that is already live and only needs debugging.

## How to run it

The KotiOne connector (MCP server at `https://kotione.com/mcp`) does the mapping and the rules. If its tools are
available, use them:

1. **Start:** call `start_agent_review` with the user's description, verbatim. Keep the returned `pilot_id` and `token`.
2. **Ask one question at a time:** the tool returns the next question. Ask it in your own words, conversationally.
   Raise any `challenges` it returns: they are the risks a reviewer would flag.
3. **Record every answer:** call `record_answer` with the user's reply, verbatim, every time the user adds information.
   Fill `facts` only with what the user actually said; never guess.
4. **Show the map:** share the map link the tools return, so the user can see the steps, checks and tool permissions.
5. **Hand off:** when the review is complete (or the user wants to stop), call `get_pilot_brief` and give the user the
   brief: decision summary, human checks, tool permissions, success and stop criteria, test plan, build method,
   value and cost, and what still has to be validated.
   On the free plan the tool returns a preview of the Agent Decision Record: the decision summary, what the agent
   does and the human checks, followed by the names of the other sections. Give the user those three sections as
   they are, list the other sections by name, and say the full record is part of KotiOne Pro (early access on
   request: support@kotione.com, see https://kotione.com/pricing). Don't fill in the missing sections yourself.
6. **Later:** if the user reports how the pilot went (building, live, killed), call `record_pilot_outcome`.

If the connector isn't available, ask the user to connect KotiOne (https://kotione.com/mcp) and then start the review.

## Output

Keep answers short and plain. End with the recommended build method, the human checkpoints, and the three things
most worth validating before building.
