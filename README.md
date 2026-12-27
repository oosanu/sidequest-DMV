# sidequest-DMV

An AI tool that matches DMV residents with local community groups and events, built with Claude, ChatGPT, and Python. 
Check out the [Research Folder!](https://drive.google.com/drive/folders/1fzmLRZwnskvkHulbvmZNZNAaDXyNu-Yh?usp=sharing)

## Why
Discovering local communities in the DMV is a matching problem, not just a search problem.
People need more than a list of clubs. They need to find groups that align with their interests, schedules, budgets, locations, and social preferences. Yet information about communities across the DMV is scattered across platforms, making it difficult to identify the right fit. **sidequest-DMV** helps people discover local communities through personalized, AI-powered recommendations.

## Status
- [] In planning (December 2026): building the project plan.
Recruiting people to interview.
Building tool

## How it will work
1. **Curated community database:** 30–50 real clubs and groups across DC, Northern Virginia, and Maryland, each recorded with interests, location, meeting frequency, cost, audience, activity level, and joining requirements.
2. **Matching:** users share their interests, preferred locations, budget, availability, and the kind of social experience they want. Structured filters narrow the options, then Claude ranks the best matches and explains why each one fits.
3. **Agentic discovery:** once the first version works, an agent searches selected public sources, finds potential groups and events, extracts their details, and checks that listings are current before adding them.
4. **Live events:** event-site integrations, supported APIs, or web extraction where permitted.

## How I'm using Claude
- Planning and scoping the project and drafting its documentation.
- In the product, Claude ranks and explains matches. Facts like dates, prices, and registration links come from verified sources, not from the model's guesses.

## Next steps
- [ ] Finish the project plan
- [ ] Recruit and interview DMV residents
- [ ] Curate the first 30–50 groups
- [ ] Build the first matching prototype

## Project docs
- [Problem and users](docs/problem-and-users.md)
- [Research plan](docs/research-plan.md)
- [Decisions log](docs/decisions-log.md)
