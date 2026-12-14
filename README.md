# KotiOne for Claude

Review an AI agent before you build it. Describe the process you want to automate; KotiOne maps the agent's
steps, gives every tool a permission level, decides where a person must check, separates what is proven from
what is only assumed, and recommends the simplest way to build it — including when you don't need an agent.
It ends with a brief your team can build from.

Website: https://kotione.com

## Connect

**Claude (web, desktop, mobile):** add KotiOne from the Connectors Directory, or under
Settings → Connectors → Add custom connector with the URL `https://kotione.com/mcp`. Sign in with Google when asked.

**Claude Code (plugin):**

```
/plugin marketplace add kotione/kotione-claude-plugin
/plugin install kotione@kotione
```

Then run `/mcp`, choose **kotione** and sign in.

## Use

Ask Claude about an agent you are planning, for example:

- "I want an agent that answers customer emails about orders and issues refunds up to $50 in Shopify. Review it before we build."
- "Should our weekly competitor report be an agent, a workflow or just a prompt?"
- "Plan an agent that triages Zendesk tickets: what permissions does it need and where should a person check?"

Claude asks one question at a time, shares a link to the live agent map, and at the end gives you the pilot brief:
steps, human checks, tool permissions, success and stop criteria, test plan, build method, and what still has to be
validated.

## Tools

| Tool | What it does | Read only |
|---|---|---|
| `start_agent_review` | Starts a review from your description; returns the next question and the map link | no |
| `record_answer` | Records your next answer in the review | no |
| `get_agent_review` | The review's current state: stage, risks, human checks, build method | yes |
| `get_pilot_brief` | The hand-off brief, the Agent Decision Record (Markdown); on the free plan a preview, the full record is in [KotiOne Pro](https://kotione.com/pricing) | yes |
| `record_pilot_outcome` | Records how the pilot turned out (building, live, killed…) | no |

No tool reads or changes anything in your own systems; every write is to your KotiOne review.

## Privacy

KotiOne stores your review (what you tell it about the agent, and the map derived from it) in your KotiOne account.
It is not sold or used for advertising. Full policy: https://kotione.com/privacy-policy.html ·
Terms: https://kotione.com/terms-of-service.html

## Support

support@kotione.com
