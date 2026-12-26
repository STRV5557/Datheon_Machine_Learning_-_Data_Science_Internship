# Sentiment Classification (TF-IDF)

Internship Task 4: classify reviews as positive or negative.

## Data
The supplied `sentiment_reviews.csv` has only 10 reviews, so training uses NLTK's `movie_reviews` corpus (2,000 reviews, balanced). The supplied file is used as an extra test (neutral review excluded).

## Steps
Lowercase, remove HTML and punctuation, remove stopwords (negations kept), lemmatize, TF-IDF (5,000 features), Multinomial Naive Bayes and Logistic Regression, `predict_sentiment()` helper.

## Results
| Model | Movie test accuracy | Supplied product reviews |
|---|---|---|
| Naive Bayes | 81.8% | 8 of 9 |
| Logistic Regression | 83.2% | 5 of 9 |

The product test is too small to rank the models, and training on movie reviews limits results on product reviews.

## Run
    pip install -r requirements.txt
    jupyter notebook sentiment_classification.ipynb

The last cell asks for your own review; press Enter on an empty box to stop.
