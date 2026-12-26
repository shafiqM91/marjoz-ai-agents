# Three AI agents that help run a small business, and argue about it

A chief of staff, a growth agent and a finance agent that help run Marjoz Farm, a fresh produce supplier in Kampala. Each has its own job, and each is told to disagree when the evidence says so.

**Status:** in use since November 2026
**My role:** founder. I designed the roles, wrote the rules with Claude, and approve anything that leaves the business.

## The idea

The agents are there to make the team's work easier. They take on the time-consuming parts, so people can focus on customers, suppliers and decisions. For example:

- **Social media:** creating posts for Instagram
- **Sales:** drafting cold emails, then sending them once a person approves
- **Orders:** turning clients' order forms into packing lists for the different restaurants, before the team packs and delivers

## The team

| Agent | What it does |
|---|---|
| **Chief of staff** | Gives out tasks, checks one agent's work against another's, and writes the weekly management report |
| **Growth and product** | Searches public listings for leads, researches them, drafts emails and proposals, and looks after content and the website |
| **Procurement and finance** | Turns customer orders into packing lists for each restaurant, checks prices, records tax (EFRIS) invoices in Zoho Books, tracks what customers owe and what we owe, and prepares profit reports |

```mermaid
flowchart TD
  F[Founder: approves and decides] --> C[Chief of staff]
  C --> G[Growth and product]
  C --> P[Procurement and finance]
  G <-->|challenge each other| P
  G --> C
  P --> C
```

## How they argue

1. Each agent forms its own view before reading anyone else's.
2. They question each other's numbers and assumptions.
3. The chief of staff records the decision and the reason.
4. If they still disagree, it comes to me with both sides written out.

**Rank doesn't win, evidence does.** They may disagree with the chief of staff, and with me.

Real examples:
- The chief of staff caught two arithmetic errors in one sales report.
- The sales agent showed that my target for new customers was wrong for that month, using our own order data.
- The marketing agent found that our Instagram link pointed to a web address that didn't exist.

## What they've done so far

| Work | Result by 25 December 2026 |
|---|---|
| Potential customers found and recorded | 896 |
| Prospects marked as contacted | 65 |
| Tasks tracked across the business | 56, with 14 finished |
| Customer reporting | A weekly customer report since mid-November |

**What hasn't worked yet:** the first round of ten Instagram messages got no replies. Every new message now includes a price list.

## What the agents can't do alone

- Send a message to a new customer
- Change a price or approve credit
- Move money
- Invent a number. "I don't know" is an accepted answer

## What I learned

- **Fewer agents worked better.** I started with five. They spent more effort debating one pricing question than it was worth, so I merged them into three, with one owner for each question.
- **Agree where the true number lives.** Careful checking against the wrong file still gives a wrong answer. Each type of data now has one official source.
- **Let code do the arithmetic.** AI reads the orders. Scripts compare the prices and add the totals.

## Built with

Claude Code, Claude skills, small scripts, Zoho Books and Google Drive. The weekly cycle is started by hand, not on a schedule.

## Note

This is a case study. Customer names, prices and accounts are private.

Built by Shafiq Manafa, Kampala. [Connect with me on LinkedIn](https://linkedin.com/in/sharfikmanafa)
