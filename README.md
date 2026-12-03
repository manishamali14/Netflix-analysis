# Netflix Movies and TV Shows Analysis

## About the Project

In this project I worked with a Netflix dataset to understand what kind of content is on the platform and how it changed over the years. I picked this dataset because I watch Netflix a lot and wanted to see what is actually in its library. I cleaned the data first and then made charts to look at content type, ratings, genres, movie length and when titles were added.

## Dataset

I used the [Netflix dataset on Kaggle](https://www.kaggle.com/datasets/manishamali/netflix-data-analysis) (`netflix_titles.csv`). It has 8,807 titles and 12 columns like type, title, director, cast, country, date added, release year, rating, duration and genre. The data only goes up to September 2021.

## Requirements

You need Python 3 and either Jupyter Notebook or a Kaggle account. The libraries used are pandas, numpy, matplotlib and seaborn, which you can install with:

```
pip install pandas numpy matplotlib seaborn
```

## Tools and Technologies

I used Python with Pandas and NumPy for cleaning the data, and Matplotlib and Seaborn for the charts. All the code was written and run in a Kaggle notebook and then pushed to GitHub.

## Process

**1. Understanding the data**
First I checked the shape of the data, the column types and how many values were missing in each column.

**2. Data cleaning**
* No duplicate rows were found
* Removed extra spaces from the text columns
* Three movies had their duration typed in the rating column by mistake, so I moved it back to the duration column
* Missing director, cast and country values were filled with "Not Specified"
* Missing ratings were filled with "Not Rated". I also merged NR and UR into this group because they mean the same thing
* 10 titles had no date added. I kept them instead of deleting them, so they still show up in all the charts that are not based on date
* Converted the date column and made new year and month columns
* Split duration into a number and a unit (minutes for movies, seasons for TV shows)
* Calculated how many years after release each title was added. 14 titles had a negative gap, which doesn't make sense, so I left them out of that chart

I didn't remove any rows, so all 8,807 titles were used.

**3. Exploratory analysis**
After cleaning I looked at movies vs TV shows, titles added each year, content ratings, top genres, movie length by genre and the gap between release and added year.

## Insights

* Around 70% of the titles are movies (6,131 movies and 2,676 TV shows).
* Hardly anything was added before 2015. After that it grew really fast and peaked in 2019 with about 2,000 titles.
* 2021 looks lower but that's only because the data stops in September.
* More TV shows were added in later years, but movies were still the bigger group every year.
* Most content is for mature audiences, followed by content for teens.
* International Movies, Dramas and Comedies are the most common genres.
* Documentaries (86 min) and kids movies (87 min) are the shortest. Dramas are the longest at 109 min.
* In most years titles were added within a year of release, so Netflix mostly adds new content rather than old films.

## Recommendations

**For the project**
* Use a newer version of the dataset to see what happened after 2021
* Fill in the missing directors and countries using another source like IMDb instead of just writing "Not Specified"
* Look at countries and directors in more detail, like which countries make the most content
* Try some text analysis on the descriptions to find common themes
* Make the charts interactive with Plotly

**For Netflix**
* I think Netflix could add more kids and family content because it is only a small part of the library right now.
* TV show additions were going up every year, so it would make sense to keep adding more series.
* Most titles fall into just a few genres, so having more variety might bring in viewers with different tastes.

## Files

* `EDA_Netflix data analysis` is the notebook with all the cleaning, charts and notes
* `images` has the charts from the notebook

## How to Run

The notebook was made on Kaggle, so the easiest way is to open it there with the dataset attached and click Run All.

To run it on your own computer, download `netflix_titles.csv` from the Kaggle link above and change the path in the first code cell to:

```python
df = pd.read_csv("netflix_titles.csv")
```
