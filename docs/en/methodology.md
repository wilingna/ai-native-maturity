**English** · [中文](../methodology.md)

# The six-stage playbook

The [self-test](https://wilingna.github.io/ai-native-maturity/?lang=en) tells you where you are. This tells you where to go next. Start with your weakest link, not your favorite strength.

## Six principles

1. **Score the lowest dimension.** Adoption is a chain, and it stops at the weakest link.
2. **Look at the organization, not the technology.** Companies rarely get stuck because the model is too weak. They get stuck because knowledge was never written down, permissions are a mess, or people don't want to take part.
3. **Prove it, then expand.** Each stage ends with a result you can check, not with a tool you launched.
4. **Find where work happens first.** The same agent can be essential in one place and furniture in another.
5. **Count only what is already happening.** Plans and slides don't score.
6. **Brakes first, then autonomy.** An agent never gets more freedom than you have control.

## The map

```
⓪ Locate   ① Aim        ② Recover    ③ Redesign   ④ Spread     ⑤ Reward     ⑥ Govern
where work  leadership   knowledge    workflow     more teams   incentives   control
happens
```

This isn't a strict order. Go to the stage that matches your weakest link. Two exceptions: always do ⓪ first, and run the lethal trifecta check in ⑥ before your first agent goes live.

---

## ⓪ Locate: where does work happen?

**The problem:** scores look fine, but nothing moves. The agent may be sitting in the right tool in an empty room.

Work usually lives in one of four places: chat, meetings, documents or systems. To find yours, ask where last week's most important decision was made.

It settles two things: where the agent belongs, and where people can watch it work. [More on this](work-substrate.md)

## ① Aim: get one sentence from the top

**The problem:** leadership supports AI but never opens it, or projects are scattered across departments.

- Get a one-sentence goal tied to a business result. "Improve efficiency" doesn't count.
- Have the person at the top use AI where others can see it.
- Choose three or four workflows that matter most to the business, and run them as one multi-year program.
- Decide from the first day how value will show up in the P&L or a business KPI.

**You're done when** the sentence is written down, the leader has visibly used AI at least three times in a month, and the priority list has four workflows or fewer.

## ② Recover: get know-how out of people's heads

**The problem:** what matters lives in a few people's heads and old chat threads, where AI can't reach it.

- Pick one frequent, valuable scenario. Turn what your experts know into context AI can read.
- Start with a single source, not a company-wide knowledge base.
- Later, move from "people can look it up" to "agents can read and use it", with clear structure, an owner and access limits.
- Bring corrections back. Where people change AI's work, and why, is the most valuable knowledge you have.

**You're done when** one key scenario has a maintained source and AI produces usable work from it.

## ③ Redesign: rebuild one real workflow

**The problem:** AI is used now and then, or bolted onto the old process as a search box.

- Pick one workflow from end to end. Define the result first, then decide who does what.
- Choose how people and AI work together at each step. More autonomy isn't always better.

  | Mode | Your role | Good for |
  |---|---|---|
  | Ask | Ask and take | Looking something up, fixing a sentence |
  | Explore | Test the limits | New scenarios and tools |
  | Delegate | Set direction, check the result | Clear goals with a clear standard |
  | Collaborate | Build together in rounds | Work where each result changes the next question |

- Name who owns the outcome, and write the workflow into standard procedure.
- Record the HITL rate from the first day. [What that is](honest-metrics.md)

**You're done when** one redesigned workflow runs in the real business, with before-and-after numbers and a HITL rate.

## ④ Spread: from one workflow to many

**The problem:** it works once but doesn't copy, or everyone uses AI and rework eats the time saved.

- Turn the workflow into something another team can copy.
- Train ordinary staff, and let some people start managing several agents.
- Plan the workforce for people and agents together: which roles exist, which tasks agents take, and who checks.

**You're done when** at least two core dimensions reach L3 and nothing is left at L1.

### Teach delegation, not prompts

Working with an agent is closer to managing a person than to asking a question.

| | Asking | Writing a spec |
|---|---|---|
| Mindset | I don't know, you tell me | I know what I want, you do it |
| Limits | Implied | Stated |
| Done means | Looks fine to me | Defined in advance |
| When it fails | The AI was bad | My spec wasn't clear |

Only the right-hand column makes people better at this. So the people who learn fastest are often not the most technical. They're the ones who have led teams and know how to check work.

### Don't let AI eat the apprenticeship

People who can judge AI's work learned by doing the basic work themselves. Hand all of that to agents, and in a few years nobody will be able to tell whether the agents are right. Keep newcomers next to the agents: checking, handling exceptions, reviewing what went wrong.

## ⑤ Reward: make it worth people's while

**The problem:** people feel they're digging their own grave, or use AI in secret.

- Give weight in reviews to redesigning your own work and contributing shared assets.
- Reward the attempt, even when early results are uneven.
- Decide where saved time goes. If it silently becomes more work, people stop telling you they saved any.

**You're done when** the formal system recognizes this work, and there's a clear rule for reinvesting saved time.

People don't adopt a tool because it's efficient. They adopt it because someone like them used it and did well. So public recognition beats another training session, and watching an agent work, including when it fails, beats a course.

Reward what AI helped achieve. Never count how often it was used. Count activity and you get theatre.

## ⑥ Govern: brakes first

**The problem:** nobody dares to scale, or agents already act on their own and nobody can say who owns them.

### Six controls for every agent

| Control | Ask |
|---|---|
| Owner | When it goes wrong, who do we call? |
| Visibility | Can we see what it did, and why? |
| Approval and rollback | Which actions need a person? Can we undo them? |
| Least access | Can it reach only what it needs? |
| Audit log | Is there an append-only record outside the agent? |
| Cost limit | Is there a cap, and is someone watching the bill? |

### The lethal trifecta

An agent is high risk when all three are true:

1. It can read **private data**
2. It reads **content you don't control**, such as web pages, uploads or incoming email
3. It can **send things out**

An attacker can hide instructions in something the agent reads. The agent can't reliably tell your request from the text in front of it, so it may follow them and send your data out.

List every agent and check each one. If all three apply, remove one. The third is usually easiest: the agent drafts, a person sends.

### Three resilience tests

**Could you change models?** If your prompts are full of workarounds for one model, changing means rebuilding. Don't invest heavily in today's flaws.

**Could you lose a vendor?** Treat every outside service as access that can be withdrawn. Prepare a backup for the most critical ones, and test it while the main one still works.

**Could you lose one step?** Keep state outside the agent, in an append-only log. You get recovery, an audit trail and a list of what to improve. [Template](honest-metrics.md#a-log-you-can-start-today)

**You're done when** key workflows have clear permissions, a fallback and an owner, and every running agent has a log.

---

## What success looks like

Not L5. Success is a working engine, one proven win, and at least one level above where you started, counted after the evidence check.

Take the test when you begin and keep the result. Later, tell the story of how you got from there to here.

---

[Take the test](https://wilingna.github.io/ai-native-maturity/?lang=en) · [Four honest metrics](honest-metrics.md) · [A real case](../../cases/en/recruiting-pipeline.md) · [Sources](evidence-2026.md)
