# Data Mining

Visualization projects from the Data Mining Specialization (University of Illinois) on Coursera. Both charts were peer graded at 100% in August 2023.

The original code was not kept, so in December 2026 I rebuilt both projects as notebooks from the same course data. Each notebook walks from the raw data to the chart and ends with what the chart shows.

## Projects

**[Temperature Anomalies Over Time](notebooks/01_temperature_anomalies.ipynb)**

NASA GISTEMP data from 1880 to 2014, for the globe, both hemispheres and eight latitude bands. Global temperature climbs sharply after about 1980, the Northern Hemisphere warms faster than the Southern, and the Arctic band moves the most, about 2.6 °C warmer in 2005 to 2014 than in 1880 to 1914.

![Temperature anomalies](images/temperature_anomalies.png)

**[Top 100 Products and Review Helpfulness Network](notebooks/02_review_helpfulness_network.ipynb)**

Amazon Patio, Lawn and Garden reviews. The 100 most reviewed products are linked to the helpfulness groups their reviews fall into, based on shoppers' votes. Highly Helpful links to 98 of the 100 products, and on average 56% of a product's voted reviews land there.

![Review helpfulness network](images/review_helpfulness_network.png)

## Interactive versions from 2023

- [Temperature Anomalies Over Time](https://artcasasa.github.io/Data-Mining/temperature_anomalies.html)
- [Product Helpfulness Network](https://artcasasa.github.io/Data-Mining/plotly_product_helpfulness_100.html)

## Run it

Python 3 with pandas, matplotlib and networkx. Open the notebooks in Jupyter. The reviews file is not stored here, see [data/README.md](data/README.md) for where to get it.
