# NYC Citi Bike Usage Study

**Business question:** Can a bike-share business work in a new city? NYC Citi Bike data shows who rides, when they ride, and for how long.

**Interactive Tableau story:** [View on Tableau Public](https://public.tableau.com/app/profile/samuel.aboma/viz/NYCCityBike_16802944127760/NYCstory)

**Tools:** Tableau · Python (pandas) for data cleaning

## What I did
1. Cleaned the Citi Bike trip data in pandas and converted trip duration into a time format Tableau can use.
2. Built six Tableau visualizations and combined them into one story for stakeholders.

## Findings
- **Most trips are short:** the bulk of checkouts last under 20 minutes, so pricing should target quick trips.
- **Demand by hour and weekday:** the heatmaps show when demand peaks, which tells the business when bikes need rebalancing.
- **Who rides:** the breakdowns by user type and gender show which customer groups drive volume and where marketing could grow ridership.

## Visualizations in the story
| View | What it shows |
|---|---|
| Checkout times for users | Distribution of trip length |
| Checkout times by gender | Trip length split by gender |
| Trips by weekday per hour | Heatmap of demand by hour and day |
| Trips by gender (weekday per hour) | Heatmap of demand by hour and day for each gender |
| User trips by gender by weekday | Subscriber vs. one-time customer patterns |

## Recommendation
Price for short trips, schedule bike rebalancing around the peak hours in the heatmaps, and aim marketing at the rider groups the story shows are underrepresented.
