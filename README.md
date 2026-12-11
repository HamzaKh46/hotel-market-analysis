# 🏨 Hotel Market Analysis: Belgium vs. the Netherlands

Exploratory and comparative data analysis of hotel pricing, availability and quality across two markets, Belgium and the Netherlands.

**Author:** Hamza Khayi

## Overview

The dataset combines daily hotel pricing data (arrival date, lead time, room type, refundable / non-refundable price, sold-out status) with hotel information (name, stars, review score, room count, location). About 25,000 price records were merged on hotel ID and analysed to answer:

- How does hotel **availability** differ between the two markets over the next 90 days?
- Are **prices** different between Belgium and the Netherlands, and between refundable and non-refundable rates?
- How are **star ratings** and **review scores** distributed?
- Is there a link between **hotel size** and **review score**?
- How do **prices evolve over time**?

## Workflow

1. **Data preprocessing**
   - Merged the pricing and hotel-information datasets
   - Analysed missing values and found that they are linked to sold-out rooms (2,624 sold-out rows with no room or price details)
   - Context-aware imputation: placeholders for sold-out rooms, mode / median for the others
   - Cleaned noisy data (invalid review scores of -1)
2. **Identifying the markets**: plotted the hotel coordinates, found two geographic clusters and created a `country` feature (Belgium / Netherlands)
3. **Comparative EDA**
   - Hotel availability per arrival day
   - Price distributions (refundable vs. non-refundable) with Welch's t-tests
   - Star rating and review score distributions
   - Room count vs. review score correlation
   - Monthly price trends

## Key findings

- **Availability:** the Netherlands has about twice as many available hotels per day (~160 vs. 70–80) but with stronger, weekly-looking fluctuations; Belgium is more stable.
- **Pricing:** refundable rates carry a small premium for flexibility. Prices in the two countries differ significantly (Welch's t-test, p < 0.001), and the Netherlands shows a wider spread with more high-end outliers.
- **Quality:** most hotels in both countries are 3–4 stars. The Netherlands has more budget (1–2★) and more luxury (5★) hotels. Review scores are similar (~8.2–8.3).
- **Hotel size:** only a weak positive correlation between room count and review score (r ≈ 0.14 in both countries).
- **Trend:** average prices rise over time.

## How to view / run

```bash
git clone https://github.com/HamzaKh46/hotel-market-analysis.git
cd hotel-market-analysis
pip install -r requirements.txt
jupyter notebook hotel_data_analysis.ipynb
```

The data files are included in the repo:

| File | Contents |
|------|----------|
| `pricing_data_(5).csv` | 25,380 daily price records: arrival date, lead time, room, meal type, refundable / non-refundable price, sold-out flag |
| `hotels_information_(6).csv` | 282 hotels: name, review score, stars, latitude / longitude, room count |

## Tech stack

Python · pandas · Matplotlib · Seaborn · SciPy · Jupyter
