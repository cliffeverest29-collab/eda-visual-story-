# Video Game Sales — Exploratory Data Analysis & Visual Story

An exploratory data analysis (EDA) and visual storytelling project uncovering historical trends, regional preferences, platform lifecycles, and publisher dominance across more than 16,500 video game releases.

The global video game market has evolved dramatically over four decades—from early console wars to modern multi-platform blockbusters. This project explores the **Video Game Sales (`vgsales.csv`)** dataset to answer key questions:

- **How have global video game sales evolved over time**, and what drove major industry peaks and declines?
- **Which genres and platforms dominate**, and how do platform lifecycles rise and fade?
- **How do regional tastes differ** across North America (`NA`), Europe (`EU`), Japan (`JP`), and the rest of the world (`Other`)?
- **Which publishers lead the market**, and is total revenue driven by high release volume or blockbuster hits?

## Dataset Summary

- **Source:** [Video Game Sales (`vgsales.csv`)](https://www.kaggle.com/datasets/gregorut/videogamesales) 
- **Size:** ~16,598 records (games with global sales exceeding 100,000 copies)
- **Time Span:** 1980 – 2020 *(note: coverage tapers off after 2015–2016)*



## Repository Structure

```text
eda-visual-story-/
├── data/
│   └── vgsales.csv               # Raw dataset
├── notebooks/
│   └── eda_visual_story.ipynb    # Main exploratory analysis & visual narrative
├── visuals/                      # Exported charts and figures
├── requirements.txt              # Python dependencies
└── README.md                     # Project documentation
