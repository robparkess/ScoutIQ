# ScoutIQ | Methodology

## 1. Overview

ScoutIQ is a football recruitment intelligence project designed to explore how event data and performance analytics can support player evaluation, comparison and recruitment decisions.

The methodology combines football event data, player performance metrics, positional evaluation frameworks and a weighted scoring model to produce structured player profiles and recruitment rankings.

The framework was developed to recognise the different responsibilities and performance requirements associated with different playing positions.

## 2. Data Preparation

The project uses football event data sourced from StatsBomb Open Data, covering four international tournaments:

| Competition | Year |
|---|---:|
| FIFA World Cup | 2022 |
| Africa Cup of Nations | 2023 |
| UEFA European Championship | 2024 |
| Copa América | 2024 |

The combined event dataset contains:

- 199 matches.
- 685,788 event records.
- 1,718 unique players.

Following data collection, processing and player classification, a recruitment evaluation pool of 680 players was established.

Data preparation involved:

- Collecting and combining match event data.
- Validating match and player records.
- Identifying and classifying player positions.
- Consolidating player level performance statistics.
- Calculating playing time and match appearances.
- Preparing the recruitment dataset for positional evaluation.

## 3. Positional Classification

ScoutIQ uses seven positional groups to ensure that players are evaluated against relevant positional expectations.

Rather than applying a universal scoring framework, individual metrics and evaluation attributes are assigned according to the responsibilities of each positional group.

This allows players to be assessed within a more relevant performance context.

## 4. Performance Metrics

Player performance is assessed using a structured collection of statistical metrics.

The evaluation framework contains:

- 28 evaluation attributes.
- 69 metric assignments.
- Seven positional groups.

Metrics are selected and assigned according to their relevance to the responsibilities of each position.

### Per 90 Calculations

Performance statistics are adjusted for playing time using per 90 calculations.

This provides a standardised way of interpreting statistical output across players with different amounts of playing time.

Per 90 metrics are calculated using each player's actual minutes played.

Minutes and matches played are retained alongside performance metrics to provide additional context when interpreting player profiles.

## 5. Positional Evaluation Framework

The 28 evaluation attributes provide the structure through which individual performance metrics are organised.

Each positional group has its own evaluation framework, reflecting the different characteristics and responsibilities associated with that position.

The 69 metric assignments connect the underlying statistical measures to the relevant evaluation attributes.

This structure provides the foundation for generating player attribute scores and overall recruitment evaluations.

## 6. Recruitment Scoring Model

ScoutIQ uses a weighted scoring framework to combine individual performance metrics into structured player evaluations.

The scoring process considers the relationship between underlying performance metrics and their assigned evaluation attributes.

The resulting framework produces:

- Individual attribute scores.
- Overall player performance scores.
- Position specific player rankings.
- Comparative player evaluations.

Scores and rankings are position specific. Players should therefore be compared within their relevant positional groups rather than directly across different positions.

## 7. Player Eligibility and Playing Time

The recruitment evaluation pool retains all 680 players, regardless of minutes played.

A minimum playing time threshold is not used as an eligibility restriction for scoring or ranking.

Instead, playing time and match appearances are retained as contextual information when interpreting player performance.

This approach allows players with limited playing time to remain visible within the recruitment framework while recognising that smaller samples may provide less reliable indications of underlying performance.

## 8. Data Reliability

Playing time is incorporated into the interpretation of player profiles through reliability classifications.

These classifications provide additional context regarding the amount of available performance data supporting an individual player's evaluation.

Reliability should be interpreted alongside the player's statistical profile and playing time, rather than as a replacement for the underlying performance score.

## 9. Player Comparison and Recruitment Analysis

The evaluation framework supports several recruitment analysis features within the ScoutIQ application.

These include:

- Individual player performance profiles.
- Positional attribute breakdowns.
- Underlying metric and percentile comparisons.
- Player comparisons within the same positional group.
- Recruitment rankings.
- Player shortlists.

The platform is designed to help users explore player performance, identify relative strengths and weaknesses, and investigate potential recruitment targets.

## 10. Methodological Considerations

The ScoutIQ framework is an exploratory recruitment analytics model rather than a definitive measure of player quality.

Several considerations should be taken into account when interpreting its outputs:

- Performance statistics reflect the competitions and matches included in the dataset.
- Players may have different levels of available playing time.
- Smaller samples can limit the reliability of statistical comparisons.
- Positional classification influences the metrics used in player evaluation.
- Overall scores depend on the selected metrics and their assigned weightings.
- Statistical performance should be considered alongside contextual scouting and football knowledge.

The scoring framework is intended to support recruitment analysis and decision making, not replace traditional scouting judgement.

## 11. Future Methodological Development

Potential areas for further development include:

- Expanding competition and league coverage.
- Incorporating additional seasons to support longitudinal player analysis.
- Exploring age related recruitment indicators.
- Developing more advanced player similarity and recruitment recommendation methods.
- Incorporating additional contextual information into player evaluations.
- Further evaluating scoring consistency and reliability.

---

**Project:** ScoutIQ | Football Recruitment Intelligence

**Data source:** StatsBomb Open Data

**Application:** https://scoutiq-analytics.lovable.app