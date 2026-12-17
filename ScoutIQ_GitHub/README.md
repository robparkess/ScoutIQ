# ScoutIQ | Football Recruitment Intelligence

**An interactive football recruitment analytics platform designed to support data driven player evaluation, comparison and recruitment decisions.**

ScoutIQ combines football event data, performance metrics and positional evaluation frameworks to provide a structured approach to identifying and assessing football talent.

Explore the live application: [ScoutIQ Platform](https://scoutiq-analytics.lovable.app)

## Project Overview

Football recruitment involves evaluating players across different positions, competitions and playing environments. Traditional scouting methods can be difficult to standardise, particularly when comparing players using large volumes of performance data.

ScoutIQ was developed to explore how data analytics can support this process by transforming football event data into structured player evaluations and recruitment insights.

**Additional documentation:**
- [Project Methodology](docs/methodology.md)
- [Data Sources and Attribution](docs/data_sources.md)

The platform focuses on three core areas:

- **Player Evaluation:** Assessing individual player performances through position specific metrics and weighted scoring frameworks.
- **Player Comparison:** Comparing players against positional benchmarks to identify relative strengths and weaknesses.
- **Recruitment Intelligence:** Supporting the identification of established and emerging talent through data driven rankings and performance profiles.

The project brings together data collection, performance analysis, statistical modelling and application development within one integrated recruitment analytics platform.

## Dataset and Competition Coverage

ScoutIQ uses football event data from StatsBomb Open Data, covering four major international tournaments:

| Competition | Year |
|---|---:|
| FIFA World Cup | 2022 |
| Africa Cup of Nations | 2023 |
| UEFA European Championship | 2024 |
| Copa América | 2024 |

### Dataset Summary

The combined dataset contains:

- **199 matches** across four international tournaments.
- **685,788 event records** collected from match data.
- **1,718 unique players** identified across the event dataset.
- **680 players** included in the recruitment evaluation pool.

The recruitment dataset was developed through a structured data preparation process, combining player statistics, positional classifications and performance metrics to support consistent player evaluation.

**Data source:** [StatsBomb Open Data](https://github.com/hudl/open-data)

## Performance Evaluation Framework

ScoutIQ uses a position specific evaluation framework to assess players across seven positional groups.

Rather than applying the same performance criteria to every player, the framework recognises that different positions require different attributes and responsibilities.

### Evaluation Structure

The framework consists of:

- **7 positional groups:** Separate evaluation frameworks tailored to different playing positions.
- **28 evaluation attributes:** A structured set of attributes used to assess player performance.
- **69 metric assignments:** Individual performance metrics mapped to the relevant evaluation attributes.
- **Per 90 metrics:** Performance statistics adjusted for playing time to support more meaningful comparisons.
- **Weighted scoring:** Metrics are combined through a scoring framework to generate player evaluations and rankings.

### Player Evaluation

Players are assessed within their relevant positional group, allowing performance to be compared against position specific expectations.

The recruitment scoring framework retains all 680 players in the evaluation pool, regardless of minutes played. Minutes and matches played are also retained as contextual information when interpreting player performance and the reliability of their statistical profiles.

This approach aims to provide a consistent and transparent foundation for data driven recruitment analysis.

## Player Profiles and Recruitment Insights

ScoutIQ translates player performance data into structured profiles designed to support recruitment analysis and player comparison.

## Application Screenshots

The ScoutIQ platform provides an interactive environment for exploring player performance, comparing recruitment targets and analysing positional rankings.

### Recruitment Dashboard

![ScoutIQ Dashboard](images/scoutiq_dashboard.png)

### Player Database

![Player Database](images/player_database.png)

### Individual Player Profile

![Player Profile](images/player_profile.png)

### Player Comparison

![Player Comparison](images/player_comparison.png)

### Recruitment Shortlists

![Recruitment Shortlists](images/recruitment_shortlists.png)

### Attribute Analysis

![Attribute Analysis](images/attribute_analysis.png)

## Technology Stack and Development

ScoutIQ was developed using a combination of data analytics, programming and application development technologies.

### Core Technologies

- **Python:** Data processing, statistical analysis and development of the recruitment scoring engine.
- **Pandas and NumPy:** Data manipulation, transformation and numerical analysis.
- **Jupyter Notebook:** Data collection, exploration, performance metric development and model evaluation.
- **StatsBomb Open Data:** Source of football event data used throughout the project.
- **Lovable:** Development of the interactive ScoutIQ application interface.

### Development Workflow

The project followed a structured development process:

1. Data collection from StatsBomb Open Data.
2. Data cleaning, validation and preparation.
3. Player profiling and positional classification.
4. Development of performance metrics and benchmarking frameworks.
5. Construction of the recruitment scoring model.
6. Development of the interactive application.
7. Model validation and evaluation.

The analytical workflow was developed in Python, with the resulting recruitment framework integrated into an interactive application.

## Model Validation and Evaluation

The ScoutIQ recruitment scoring framework was developed with an emphasis on consistency, transparency and positional relevance.

The evaluation process included:

- **Metric validation:** Checking the calculation and availability of performance metrics across the recruitment dataset.
- **Positional validation:** Ensuring metrics were assigned to the appropriate positional groups and evaluation attributes.
- **Data quality checks:** Assessing player records, playing time and statistical completeness.
- **Scoring consistency:** Reviewing the application of metric weightings and the resulting player evaluations.
- **Ranking analysis:** Examining player rankings within their respective positional groups.

The framework was designed to retain all 680 players in the recruitment evaluation pool, rather than excluding players based on a minimum playing time threshold.

Playing time and match appearances remain important contextual factors when interpreting player profiles and the reliability of their statistical output.

## Repository Structure

The repository is organised to separate the analytical notebooks, supporting documentation and visual assets.

```text
ScoutIQ/
│
├── README.md
│
├── notebooks/
│   ├── 01_data_collection.ipynb
│   ├── 02_data_exploration.ipynb
│   ├── 03_position_benchmarking.ipynb
│   ├── 04_performance_metrics.ipynb
│   ├── 05_recruitment_scoring.ipynb
│   └── 06_scoutiq_app_development.ipynb
│
├── docs/
│   ├── methodology.md
│   └── data_sources.md
│
└── images/
    ├── scoutiq_dashboard.png
    ├── player_database.png
    ├── player_profile.png
    ├── player_comparison.png
    ├── recruitment_shortlists.png
    └── attribute_analysis.png
```

### Folder Descriptions

- **notebooks/**: Original Jupyter notebooks documenting the development and analysis process.
- **docs/**: Project methodology, data sources and supporting documentation.
- **images/**: Application screenshots and project visuals.


## Future Development

ScoutIQ provides a foundation for further development in football recruitment analytics. Potential areas of future improvement include:

- **Expanded Data Coverage:** Incorporating additional leagues, competitions and seasons to broaden the available player pool.
- **Longitudinal Player Analysis:** Tracking player development and performance trends across multiple seasons.
- **Recruitment Recommendations:** Developing more advanced tools to identify players who align with specific recruitment requirements.
- **Injury and Availability Analysis:** Exploring how injury history and player availability could contribute to recruitment decisions.
- **Advanced Player Comparisons:** Expanding comparative analysis through additional statistical and visualisation features.
- **Platform Development:** Continuing to improve the application interface, accessibility and user experience.

These developments would aim to enhance the depth of analysis and broaden the practical applications of ScoutIQ within football recruitment.

## Project Outcomes

ScoutIQ demonstrates how football event data can be transformed into a structured recruitment intelligence platform.

The project brings together several areas of data analytics and software development:

- Collection and processing of large scale football event datasets.
- Development of a structured, position specific player evaluation framework.
- Creation of a recruitment scoring engine covering 680 players.
- Development of interactive player profiles, comparisons and recruitment rankings.
- Integration of the analytical framework into a functional web application.

The completed project provides an end to end example of applying data analytics to a practical challenge within professional football recruitment.

## Acknowledgements and Data Attribution

ScoutIQ uses football event data made available through **StatsBomb Open Data**.

The data was accessed from the official StatsBomb Open Data repository and used as the foundation for the project's player performance analysis, positional evaluation and recruitment modelling.

**Data source:** [StatsBomb Open Data](https://github.com/hudl/open-data)

StatsBomb is acknowledged as the original data provider. The project is independently developed and is not affiliated with or endorsed by StatsBomb.

Any use of StatsBomb data and derived analysis is subject to the applicable StatsBomb Public Data User Agreement and attribution requirements.