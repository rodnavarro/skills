# Next 2. The product factory

For most of the history of software, a small business had two choices. Buy an app off the shelf, and bend your business to fit it. Or pay for custom software: months of work, tens of thousands of dollars, and a good chance it was out of date by the time it arrived.

On Day 16 you watched a coding agent remodel your website in an afternoon. Now picture that as a line that never stops. That's a **product factory**: an assembly line where AI agents build small tools made for your business, one after another.

## How the line works

Every piece of software, from a phone app to a spreadsheet tool, goes through the same stations. People in the software business call this the **life cycle**. In a product factory, agents do most of the work at each station:

1. **Idea.** What tool would save your team the most hours this month?
2. **One-page spec.** A short description of what the tool must do, for whom, and how you'll know it works.
3. **Build.** Coding agents write it, the way one remodeled your website on Day 16.
4. **Inspect.** It's tested before anyone depends on it, the way you learned on Day 27.
5. **Ship.** Your team starts using it.
6. **Learn.** What worked, what got sent back, and what people asked for next go back to the start of the line.

People steer at two points: **what to build**, and **is it right**. Agents do the rest.

## The crew on the line

Who works the line? A crew of agents, organized like a small software company. This is the setup I use to build my own products:

- **You,** at the top. You decide what to build and say yes to each release. You can follow the whole line from your phone.
- **A coordinator agent.** It plans the work, hands each task to a team, and reports to you every hour: what's done, what's next, what it's waiting on. It builds nothing itself.
- **Teams of two:** a **builder** and a **tester** (the pairs from Day 29). The builder writes the change. The tester checks it in a real browser, on a test copy with made-up data, never your real customers, and sends back a verdict: accept, or send back with the reason.
- **Every change is a proposal.** Engineers call it a **pull request**: one small change per task, shown before it joins the product. Only after the tester accepts it does the coordinator add it.
- **One rulebook.** A single written page every agent reads before it starts: how to test, how to name things, what never happens (no passwords in the open, nothing goes live before it works on the test copy, a bug is shown happening before it's fixed). When something goes wrong, you add a rule, the way you add a line to the punch list (Day 27).
- **A budget.** The strongest model plans and reviews; the builders and testers run on a lighter one with the strong one as an advisor. The coordinator watches the usage limits (Day 22) and slows the line before it runs out.

*(Figure in the printed book.)*

## Teams build their own tools

Here's what that looks like in a roofing company:

- **Week 1:** the office manager asks for an estimate tool that uses the company's own prices. It's ready the next day.
- **Week 2:** the crew lead asks for a schedule board. It reads the estimates from week 1, so jobs show up with the right crew size.
- **Week 3:** the owner asks for a customer page that shows each job's status. It reads from the schedule board.

Each tool took days, not months. And notice who asked: the people who do the work. They know what they need, and now they get it without waiting for a software project.

## Why it gets better and better

A factory that forgets everything after each job builds the tenth tool as slowly as the first. A product factory doesn't forget. Every station is connected to your **business context**, the clean data and the knowledge from Next 1: your customers, your prices, your words, your rules. And every finished tool adds to it: the specs, the inspection results, the fixes.

So tool number ten already knows how your business talks, what your numbers mean and what your inspector sent back last time. It's like a new crew member after a year on your jobs.

## Keep it safe

A factory needs rules, or it builds a mess quickly:

- **One owner per tool**, who decides what it should do and when it's done.
- **The inspection before shipping**, every time (Day 27).
- **Paved roads**: the approved places where tools live and the data they may touch, so nothing reaches customer or money data by accident.
- **Buy when it's cheap.** If a $10-a-month app does the job well, use it, and aim the factory at what's unique to your business.

**Try it:** Send this to your AI:

> Here's my business: [what I do, my team, the apps I use]. List the 5 small tools my team would use every week that no app does the way we work. For each one, say who would use it and how many hours a week it would save. Then write a one-page spec for the one that saves the most hours: what it does, who uses it, what data it needs, and how we'll test that it works.

**Leader's Takeaway:** Software used to be something you bought and bent to fit. Now it's something your business can make for itself, in days, and every tool it makes teaches the factory to make the next one better.

*(Figure in the printed book.)*
