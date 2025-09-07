# Exploratory Data Analysis on the Country Dataset

This repository contains a Jupyter Notebook that performs exploratory data analysis (EDA) on a comprehensive dataset of world countries. The analysis aims to uncover insights and answer various questions about countries' demographics, political systems, and geography.

## Dataset

The dataset used is `Countries.csv`, which includes 64 columns of diverse information for 194 countries, such as:
-   Basic country information (name, capital, currency, continent, region)
-   Geographical data (latitude, longitude, land area)
-   Economic indicators (GDP, inflation, unemployment)
-   Demographics (population, median age, life expectancy)
-   Political data (democracy score, political leader)
-   And many more.

## Libraries Used

-   **Pandas:** For data manipulation and analysis, primarily using its DataFrame structures.
-   **NumPy:** For numerical operations.

## Code Explanation

The analysis is performed in a Jupyter Notebook (`Country dataset.ipynb`). Below is a step-by-step explanation of the code.

### 1. Data Loading and Initial Inspection

First, we import the necessary libraries and load the dataset into a pandas DataFrame.

```python
import pandas as pd
import numpy as np

df = pd.read_csv('/Countries.csv')
```

We then inspect the data to understand its structure and contents.

```python
# Display the first 5 rows
df.head()

# Get a concise summary of the DataFrame
df.info()

# Check for the number of missing values in each column
df.isnull().sum()
```

### 2. Answering Analytical Questions

The core of the notebook involves querying the data to answer specific questions.

**Q: Which country has the highest population and what is its capital?**

```python
# Find the country with the maximum population
df[df['population'] == df['population'].max()]['country']

# Find the capital of the country with the maximum population
df[df['population'] == df['population'].max()]['capital_city']
```
*Result: India, with the capital New Delhi.*

**Q: Which country has the lowest population and what is its capital?**

```python
# Find the country with the minimum population
df[df['population']== df['population'].min()]['country']

# Find the capital of the country with the minimum population
df[df['population']== df['population'].min()]['capital_city']
```
*Result: Tuvalu, with the capital Funafuti.*

**Q: What are the top 5 countries with the highest democracy score?**

The DataFrame is sorted by `democracy_score` in descending order, and the top 5 countries are displayed.

```python
df.sort_values(by= 'democracy_score', ascending = False, inplace = True)
df['country'].head()
```
*Result: Norway, Iceland, Sweden, New Zealand, and Denmark.*

**Q: How many unique regions are there, and how many countries are in 'Eastern Europe'?**

```python
# Count the total number of unique regions
df['region'].value_counts().count()

# Count the number of countries in the 'Eastern Europe' region
df['region'].value_counts()['Eastern Europe']
```
*Result: There are 22 unique regions, and 10 countries are in Eastern Europe.*

**Q: Who is the political leader of the second most populous country?**

This finds the second largest population value and then retrieves the political leader for that country.

```python
df[df['population']== df['population'].nlargest(2).iloc[1]]['political_leader']
```
*Result: Xi Jinping.*

**Q: Which countries have missing data for the 'political_leader' column?**

```python
df.loc[df['political_leader'].isnull()]['country']
```
*Result: A list of 7 countries, including Cabo Verde and Timor-Leste, is returned.*

**Q: How many countries have 'republic' in their official long name?**

A function is applied to the `country_long` column to count occurrences of the word "republic".

```python
count = 0
def counting(txt):
  global count
  if 'republic' in txt.lower():
    count += 1
  return txt

df['country_long'] = df['country_long'].apply(counting)
print(count)
```
*Result: 125 countries.*

**Q: Which country in Africa has the highest population?**

A new DataFrame is created containing only African countries, and then the country with the maximum population is found.

```python
africa_df = df[df['continent'] == 'Africa']
africa_df[africa_df['population'] == africa_df['population'].max()]['country']
```
*Result: Nigeria.*
