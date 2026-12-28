# Three AI agents that help run a small business, and check each other's work

Most small businesses have the same four problems: finding customers, getting orders right, keeping the money straight, and knowing what to do next. I gave those jobs to three AI agents and made it a rule that they must question each other.

**The agents support the team. They don't replace it.** They prepare the work, and people check it, change it and make the final decisions.

**In use since:** November 2026, on one of the personal projects I work on, a fresh produce business in Kampala  
**My part:** I designed the roles and wrote the rules with Claude.

## What they take off our hands

| The problem | Before | What the agents prepare | What the team decides |
|---|---|---|---|
| **Finding customers** | Searching and writing each email by hand | Find businesses in public listings, research them and draft the email | Who to contact, and what gets sent |
| **Getting orders right** | Retyping each client's order form | Turn the forms into one packing list per client | Whether the list is right, then packs and delivers |
| **Keeping money straight** | Comparing prices and invoices line by line | Check prices, record tax invoices, track who owes what | Prices, credit and payments |
| **Knowing what's next** | Work scattered across chats and files | One task list and one weekly report | What matters this week |
| **Being seen** | Starting every post from a blank page | Draft posts and look after website content | What gets posted |

## Who does what

- **Chief of staff:** gives out tasks, compares one agent's work with another's and writes the weekly report
- **Growth:** leads, emails, content and the website
- **Finance & procurement:** orders, prices, supplier costs, invoices and draft profit reports
- **The team:** makes the final decision on all of it

```mermaid
flowchart TD
  F[The team: makes the final decisions] --> C[Chief of staff]
  C --> G[Growth]
  C --> P["Finance & procurement"]
  G <-->|question each other| P
  G --> C
  P --> C
```

## Why I made them argue

One AI agent can be wrong and sound sure. So:

1. Each agent forms its own view before it reads the others'.
2. They question each other's numbers.
3. The chief of staff writes down the decision and the reason.
4. If they still disagree, the team hears both sides and decides.

**Evidence wins, not rank.** They can disagree with people too, but people have the last word. It has already helped:

- The chief of staff caught two arithmetic errors in a sales report.
- The growth side used our own order data to show that our target for new customers was wrong that month.

## Results so far

| | By 25 December 2026 |
|---|---|
| Possible customers found and recorded | 896 |
| Contacted | 65 |
| Cold emails | We sent a number of them, and 2% got a positive reply on day one |
| Tasks tracked | 56, with 14 finished |

## What I'm learning now: who to call first

With 896 names and a 2% reply rate, the question is which ones are worth contacting first. I'm learning to rank leads by how likely they are to convert, using what happened with earlier leads. It's the same idea as expected goals in football: every shot has a chance of going in, and every lead has a chance of becoming a customer.

## What the agents can't do alone

- Message a new customer
- Change a price or approve credit
- Move money
- Invent a number. "I don't know" is an accepted answer

## Try it in your own business

You don't need three agents. Start with one job.

1. Pick a task you repeat every week and write down each step.
2. Ask AI to do one step. Check it against your own answer.
3. Write a short "never do this alone" list.
4. Add a second agent only when you need someone to check the first.

**What I'd do differently:** I started with five agents. They spent more effort debating one pricing question than it was worth, so I merged them into three. I'd also decide earlier which file holds the true number, and let simple code do the arithmetic.

My [free AI learning plan](https://shafiqm91.github.io/ai-learning-plan/) helps you choose that first job.

## Built with

Claude Code, Claude skills, small scripts, accounting software and Google Drive. A person starts the weekly cycle.

This is a case study. Customer names, prices and accounts are private.

Built by Shafiq Manafa, Kampala. [Connect with me on LinkedIn](https://linkedin.com/in/sharfikmanafa)
