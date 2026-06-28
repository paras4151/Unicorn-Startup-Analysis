# 🦄 Unicorn Companies — Exploratory Data Analysis

A deep dive into the world's unicorn startups (companies valued at $1B+) to figure out where they come from, who's funding them, and what actually makes a startup hit unicorn status.

## 📌 What this project is about

I wanted to go beyond just "cleaning a CSV and making a few charts" and actually answer some real business-style questions using the data:

- 🌍 Which countries and cities produce the most unicorns?
- 🏭 Which industries dominate the unicorn club?
- 💰 Does more funding actually mean a higher valuation?
- 📈 How has unicorn creation changed over time?
- 🏆 Who are the top players (companies + investors) in this space?

So this isn't just an EDA notebook, it's basically a mini "why does the startup world look the way it does" investigation.

## 🗂️ Dataset

Used the `Unicorn_Companies.csv` dataset, which has details like:

- Company name, valuation, country, city, industry
- Date joined the unicorn club + founded year
- Total funding raised
- Investors and financial stage info

A good chunk of the early work was just cleaning this up — missing values, weird `$` and `B` symbols in numeric columns, duplicate checks, etc. Standard messy real-world data stuff.

## 🛠️ Tools used

- 🐍 Python
- 🐼 Pandas & NumPy for cleaning and analysis
- 📊 Matplotlib & Seaborn for visualizations
- 📓 Jupyter Notebook

## 🔍 What's inside the notebook

1. **Data Cleaning** — handling nulls, fixing data types, dropping junk columns, checking duplicates
2. **EDA** — top companies, top countries, average/median valuations
3. **Grouped Analysis** — valuation by country and industry
4. **Time Analysis** — how unicorn creation trends over the years
5. **Visualizations** — bar charts, line plots, histograms, boxplots, scatter plots
6. **Business Insights** — every graph has a short written takeaway right after it, so it's not just "here's a chart, figure it out yourself"
7. **Final Business Insights** — a wrap-up section at the end tying everything together

## 💡 Some of the key takeaways

- 🇺🇸 The US absolutely dominates unicorn creation, no other country is even close
- 💳 Fintech and SaaS/Internet software are the leading industries
- 💵 More funding generally correlates with higher valuation, but it's not a strict rule, plenty of exceptions
- 🚀 Unicorn creation really picked up speed after 2015
- 🏙️ Startup activity is heavily concentrated in a few cities — San Francisco is basically the unicorn capital of the world

## ▶️ How to run it

1. Clone this repo
2. Make sure you have `pandas`, `numpy`, `matplotlib`, and `seaborn` installed
3. Open `main.ipynb` in Jupyter and run all cells top to bottom

## 🙋 About this project

This was a self-driven project as part of my data science learning journey, built to practice end-to-end EDA — cleaning, analysis, visualization, and actually drawing conclusions from the data instead of just plotting charts for the sake of it.

Feedback and suggestions are always welcome! 🌟
