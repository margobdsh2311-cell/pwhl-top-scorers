# PWHL Top Scorers, 2023-24 to 2025-26

**Question:** Who are the top scorers in the Professional Women's Hockey League (PWHL), and how do totals compare with scoring rate?

**Live dashboard:** https://datastudio.google.com/reporting/12804d2f-3d47-4b51-9df7-771538664ed3

## Why I did this
I can't decide on my favourite player (who needs to be top-performing). I am doing this as a learning exercise and also to decide.

## Data
- 461 player-seasons (skaters only, regular season) from the PWHL's first three seasons
- Source: Elite Prospects, collected by hand on Dec 5, 2026 (see `data/SOURCES.md`)
- Raw files in `data/raw/`, cleaned file in `data/clean/`

## Tools
- Google Sheets (collection)
- Python + pandas in Google Colab (cleaning, analysis)
- Looker Studio (dashboard)

## Cleaning steps
- Combined three season files into one table
- Split position out of the player name, e.g. "Natalie Spooner (F)"
- Grouped positions into forwards (C, LW, RW, F) and defence (D); players with two positions grouped by the first one listed
- Renamed 2023-24 placeholder teams (e.g. "PWHL Toronto") to their later names ("Toronto Sceptres")
- Kept traded players once, with combined totals, and flagged them
- Fixed inconsistent column names and spacing

## Key findings
- **Best single season:** Kelly Pannek, 33 points in 2025-26 (Taylor Fox next with 30)
- **Most points across all three seasons:** Marie-Philip Poulin, 67 points
- **Most productive (min. 15 games):** Natalie Spooner, 1.13 points per game in 2023-24
- **A different leader every season:** Spooner (2023-24, 27 pts), Hilary Knight and Sarah Fillier tied (2024-25, 29 pts), Pannek (2025-26, 33 pts)
- **Forwards vs defence:** forwards averaged 4.25 goals per season vs 1.58 for defenders (2.7 times)

## Limitations
- 2023-24 had 24 games and later seasons had 30, so totals aren't directly comparable; points per game helps
- Traded players aren't counted toward either team in team comparisons
- F (Forward) and defence (D) should be evaluated separately for fair comparisons, especially when making a decision as a coach or as a sponsor
- Data copied by hand, so small copying errors are possible

## What I learned / next steps
- Rates must always be calculated from totals
- Points per game is important data to evaluate players; for example, a player who plays 50 games and scores 80 points is not as productive as someone who plays 30 games and scores 60 points.
- A minimum of 15 games would provide fair comparisons. Under 15 is too small of a sample and will distort rankings
- Reminder for myself to check the results and not just the code: idxmax ran properly but hid a tie between Knight and Fillier
- Labels should be organized before coding (C/LW/RW vs F and D)
- Check data type in every tool (Looker shows penalty as date)
- **If I were a sponsor** looking for a reliable face for a campaign, I'd look at **career points**, (a player's points added up across all 3 seasons) since it rewards consistency across seasons. Marie-Philip Poulin (67 points over 3 seasons) stands out.
- Next steps: analyze goalie stats and playoff data to create a bigger picture 
