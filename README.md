[README.md](https://github.com/user-attachments/files/36126671/README.md)
# User Funnel Analysis

An e-commerce funnel analysis in Python that finds where users drop off between landing on the site and completing a purchase.

## Goal

Measure conversion at each step of a five-stage purchase funnel and find the biggest opportunity to improve it.

**Funnel:** Homepage → Product page → Cart → Checkout → Purchase

## Data

- `User Funnel Dataset.zip` contains `user_data.csv`, with **17,175 events**.
- Each row has a `user_id`, the funnel `stage` the user reached and a `conversion` flag.

## Approach

1. Counted users at each funnel stage.
2. Calculated each stage as a share of all users who reached the homepage.
3. Calculated each stage as a share of the stage before it, which gives the step-to-step conversion.
4. Charted both views to compare where the funnel loses the most users.

## Results

| Stage | Users | % of all users | % of previous stage | Drop-off from previous stage |
|---|---:|---:|---:|---:|
| Homepage | 10,000 | 100.0% | — | — |
| Product page | 5,000 | 50.0% | 50% | 50% |
| Cart | 1,500 | 15.0% | 30% | **70%** |
| Checkout | 450 | 4.5% | 30% | **70%** |
| Purchase | 225 | 2.25% | 50% | 50% |

**Overall conversion:** 2.25% of visitors purchase.

## Key findings

- **Absolute loss:** the biggest drop in total users is from homepage to product page, where 5,000 users (50% of all visitors) leave.
- **Step-to-step loss:** the weakest steps are **product page → cart** and **cart → checkout**. Each loses **70%** of the users who reach it.
- The product page and cart are where interested users fail to commit. That makes them the highest-leverage places to test changes, because these users have already shown intent.

## Recommendations to test

- **Product page → cart:** test clearer pricing, social proof such as reviews and ratings, and a more visible add-to-cart button.
- **Cart → checkout:** show total cost, shipping and delivery dates early, and add guest checkout to reduce friction.
- Measure each change with an A/B test on step-to-step conversion, not only overall conversion.

## Tools

Python, pandas, matplotlib, seaborn, Jupyter / Google Colab

## How to run

1. Unzip `User Funnel Dataset.zip` so `user_data.csv` sits next to the notebook.
2. Open `User_Funnel_Analytics.ipynb` in Jupyter or Google Colab.
3. Run all cells.
