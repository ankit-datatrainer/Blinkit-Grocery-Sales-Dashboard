# Blinkit Grocery Sales Dashboard

This is a Power BI dashboard I built on top of Blinkit's grocery sales data. The idea was simple — take a flat Excel sheet full of order-level records and turn it into something a manager could actually read in 30 seconds: where the sales are coming from, which outlets are pulling their weight, and whether customers are happy.

![Blinkit Dashboard](dashboard.png)

## What this project is about

Blinkit (the quick-commerce grocery app) sells across a bunch of outlet types, locations and item categories. The raw data tells you everything and nothing at the same time — 8,500-odd rows are impossible to "feel". So I pulled it into Power BI, cleaned it up, wrote a few measures, and laid out a single-page dashboard that answers the questions I'd actually ask if I ran the business.

## The data

Everything sits in one Excel file — `BlinkIT Grocery Data.xlsx`. It's a single table (`Table1`) with **8,523 records** and **12 columns**. No fancy joins, no separate dimension tables — just one wide sheet.

| Column | What it means |
|---|---|
| Item Identifier | Product code (e.g. FDX32, NCB42) |
| Item Type | Category — Fruits & Vegetables, Snack Foods, Dairy, Frozen Foods, Household, etc. |
| Item Fat Content | Low Fat / Regular |
| Item Weight | Weight of the product |
| Item Visibility | How much shelf/display space the item gets (a % value) |
| Outlet Identifier | Store code (OUT049, OUT018, …) |
| Outlet Establishment Year | The year that outlet opened |
| Outlet Size | Small / Medium / High |
| Outlet Location Type | Tier 1, Tier 2, Tier 3 cities |
| Outlet Type | Grocery Store, Supermarket Type 1 / 2 / 3 |
| Sales | Sales value for that record |
| Rating | Customer rating (1–5) |

## How I actually built it

I won't pretend it was one clean shot — most of the time went into cleaning, not the charts.

**1. Cleaning the Item Fat Content column.** This was the messy one. The same thing was written four different ways — `Low Fat`, `low fat`, `LF` all meant the same, and `Regular` / `reg` meant the same. If you don't fix this, Power BI treats them as separate categories and your fat-content chart looks ridiculous. I standardised everything down to just `Low Fat` and `Regular` in Power Query.

**2. Sorting out blanks and types.** A few `Item Weight` values were missing, and I made sure the numeric columns (Sales, Rating, Visibility) were actually read as numbers and not text, otherwise the totals don't add up.

**3. Writing the measures.** Nothing crazy here — Total Sales, Average Sales, Number of Items, Average Rating, and Average Visibility as DAX measures so the KPI cards stay live when you use the filters.

**4. Building the visuals.** Once the data was clean the rest was layout work — picking the right chart for each question and keeping it on Blinkit's green so it doesn't look like a generic template.

## Walking through the dashboard

The KPI strip at the top gives you the headline numbers at a glance — **total sales of roughly $1.2M**, **8,523 items**, an **average rating around 3.9**, and average item visibility near 0.07. Below that, each visual answers one specific question:

- **Item Fat Content Distribution** — the split between Low Fat and Regular items, and how sales lean between the two.
- **Sales by Outlet Size** — Small vs Medium vs High outlets.
- **Sales by Outlet Type** — Grocery Store against the three Supermarket types.
- **Sales Trend Over Time** — sales across outlet establishment years, so you can see how newer vs older stores stack up.
- **Top 5 Items by Sales** — the products doing the heavy lifting, with their ratings next to them.
- **Sales by Outlet Establishment Year** — a breakdown of which "store generations" bring in the most.

The left sidebar (Overview, Fat Content, Outlets, Sales Performance, Ratings, Item Details) is how I planned to break the report into focused pages instead of cramming everything onto one screen.

## What the data actually told me

A few things stood out once it was all on one page:

- **Supermarket Type 1 carries the business.** It contributes far more sales than any other outlet type — the grocery stores barely register next to it.
- **Tier 3 locations punch above their weight.** You'd assume the big-city Tier 1 stores lead, but Tier 3 outlets bring in a serious chunk of the sales.
- **Low Fat items sell more than Regular ones.** The customer base clearly leans toward the "healthier" label.
- **Ratings are flat at ~3.9 across the board.** Almost nothing stands out as loved or hated — quality is consistent, but there's nothing pushing reviews towards 5 either. That's honestly a sign there's room to improve the experience.
- **Medium-sized outlets are the sweet spot** for sales volume, not the big ones.

## Tools I used

- **Power BI Desktop** — data model, DAX measures and the dashboard itself (`Blinkit Dashboard.pbix`)
- **Power Query** — cleaning and shaping the data
- **Excel** — the source file (`BlinkIT Grocery Data.xlsx`)

## Files in this repo

| File | What it is |
|---|---|
| `Blinkit Dashboard.pbix` | The Power BI file — open this to play with the report |
| `BlinkIT Grocery Data.xlsx` | The raw dataset |
| `Blinkit Dashboard.pdf` | A static PDF export of the dashboard |
| `dashboard.png` | The screenshot used above |

## How to open it

You'll need **Power BI Desktop** (free from Microsoft). Download the repo, open `Blinkit Dashboard.pbix`, and you can click through the filters yourself. If you just want a quick look without installing anything, open the PDF or the PNG.

---

If you spot something I could've done better or have a question about how a particular measure works, feel free to open an issue — happy to talk through it.
