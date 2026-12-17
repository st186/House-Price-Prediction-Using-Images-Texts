# House prices from photos and details

Estimates the price of a house using both its basic details and its photos, combined in one neural network. A course mini-project from 2019.

## Data

The [Houses dataset](https://github.com/emanhamed/Houses-dataset) by Ahmed and Moustafa has 535 houses. Each has:

- the number of bedrooms and bathrooms, the area and the zip code
- four photos: bathroom, bedroom, front and kitchen

I kept the 452 houses priced between $50,000 and $900,000, with 316 for training and 136 for testing.

## How it works

1. The four photos are shrunk and joined into one 128 x 128 image per house.
2. A small convolutional network reads that image.
3. A second network reads the details.
4. The two are merged, and further layers predict the price.

The whole model has about 744,000 parameters and is built with Keras.

## Results

| Measure | Test set |
|---|---|
| R² | **0.66** |
| RMSE | $139,922 |

- The model explains about two thirds of the variation in price, but is often off by a large amount.
- The test set was also used to decide when to stop training, so the real score is probably a little lower.
- I did not train a version without photos, so this does not show how much the photos help. That is the next thing I would test.

## Run it

1. Download the dataset.
2. Open `Mini Project 3 House Price Prediction.ipynb` in Google Colab. It expects the data in Google Drive under `Colab Notebooks/Houses Dataset/`, so change the paths if yours is elsewhere.

## Reference

Ahmed and Moustafa, [House price estimation from visual and textual features](https://arxiv.org/abs/1609.08399), 2016
