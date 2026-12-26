# Netflix Movie Recommendation with SVD

A collaborative filtering recommender built on the Netflix Prize ratings. It learns from how customers rated films, then estimates the rating one customer would give to each film and sorts the films by that estimate. It uses ratings only, not genres, cast or plot.

## Data

[Netflix Prize data](https://www.kaggle.com/datasets/netflix-inc/netflix-prize-data) from Kaggle. The notebook uses two of its files:

- `combined_data_1.txt`: the first part of the ratings
- `movie_titles.csv`: film IDs, years and names

| | Count |
|---|---|
| Ratings | 24,053,764 |
| Films | 4,499 |
| Customers | 470,758 |
| Ratings left after filtering | 19,695,836 |

## How it works

1. **Rebuild the film IDs.** The raw file puts each film ID on its own line above its ratings, so the notebook turns those lines into a `Movie_Id` column.
2. **Explore.** Count films, customers and ratings, and plot how many ratings gave each star value.
3. **Filter.** Drop films with fewer than 908 ratings and customers with fewer than 36 ratings (the 60th percentile of each). This leaves 1,800 films.
4. **Model.** Run 3-fold cross-validation of the `SVD` matrix factorisation model from the Surprise library, with default settings, on the first 100,000 filtered ratings.
5. **Recommend.** Estimate the ratings of one example customer (ID 1723068) and list the five highest.

## Result

| Metric | Value |
|---|---|
| RMSE, mean of 3 folds | **1.018** |

The estimates are off by about one star (root mean square error) on the 1 to 5 scale. The notebook does not compare this with a simple baseline, such as always predicting the average rating.

## Limitations

- **Only a small part of the data is used for the model.** The file is sorted by film, so the first 100,000 filtered ratings cover only a few films with low IDs.
- **Most films get the same estimate.** Films the model has not seen all get one default score for the customer (3.587 in the saved run). In the example, only the top four suggestions score above that default.
- **Films the customer already rated are not removed.** *Lilo and Stitch* is suggested although this customer had already rated it.

The next steps are to train on a random sample across all films, compare the RMSE with a simple baseline, and remove films already rated.

## Tech stack

Python, Pandas, NumPy, Matplotlib, Seaborn, scikit-surprise, Jupyter Notebook

## How to run

1. Clone this repository and install the libraries. `scikit-surprise` may need a C compiler to install, and the setup was checked with Python 3.12.

   ```bash
   pip install -r requirements.txt
   ```

2. Download the two files from [Kaggle](https://www.kaggle.com/datasets/netflix-inc/netflix-prize-data) and place them in a `data` folder. Zip `combined_data_1.txt`, because the notebook reads the zipped file:

   ```
   data/combined_data_1.txt.zip
   data/movie_titles.csv
   ```

3. Open `Netflix-Project.ipynb` and run the cells in order. The ratings file has 24 million rows, so this needs several GB of memory.

SVD starts from random values, so your RMSE and suggestions can differ slightly from the saved output.
