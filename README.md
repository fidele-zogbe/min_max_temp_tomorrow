# WeatherUS: Tomorrow's Temperature Prediction

Given one day of weather observations at an Australian station, predict the
next day's minimum and maximum temperature.

The data is the public `weatherAUS.csv` file: 145,460 rows, 23 columns, 49
locations, from late 2007 to mid 2017. Most of the work in this project went
into making sure the labels and the splits are honest, so the models are
compared on fair ground.

## Project layout

```text
├── dataset
│   └── original
│       └── weatherAUS.csv
├── notebook
│   ├── weather_data_cleaning.ipynb
│   ├── predict_min_max_temp_tomorrow.ipynb
│   ├── min_max_temp_tomorrow.ipynb
│   └── model.png
├── README.md
└── requirements.txt
```

Run `weather_data_cleaning.ipynb` first. It writes the train, validation and
test files to `dataset/cleaned_weather_data/`, which the prediction notebook
reads.

## Cleaning (`weather_data_cleaning.ipynb`)

The target for a row is the next day's temperature, so most of the care goes
into building that label correctly.

- **Row identity is checked first.** A row is a `Location` + `Date` pair. If any
  pair appears twice, the notebook stops with an error instead of letting
  `shift` pick a row arbitrarily.
- **"Next row" is not "next day".** Labels are made with a per-location shift,
  and the shifted date must be exactly one day after the current one. Out of
  the full file, 192 rows are followed by a gap, and 1,927 more have a missing
  minimum or maximum temperature for tomorrow. Those rows are dropped whole,
  and targets are never imputed. Labels are built before any filtering, so a
  gap can't make a later observation pass as tomorrow.
- **Missing inputs are kept.** A missing temperature today is an input problem
  that can be imputed later. Dropping those rows would also shift the series
  and misalign the labels.
- **Seasonality uses the forecast date.** Month is encoded as sine and cosine
  of `TargetDate`, so December and January end up next to each other, with
  January at angle 0.
- **Columns removed on purpose.** `Evaporation`, `Sunshine`, `Cloud9am` and
  `Cloud3pm` are 38 to 48% missing, so they are left out of the first feature
  set. `RainTomorrow` is also removed, because it describes the future. This
  can be reconsidered using validation results, never test results.
- **Chronological split by target date:** train up to 2014, validation 2015,
  test from 2016. Assertions confirm the three periods don't overlap.

## Modeling (`predict_min_max_temp_tomorrow.ipynb`)

- **Preprocessing is fit on the training split only.** Numeric columns use
  median imputation. `Location` and the other categorical columns use
  most-frequent imputation and one-hot encoding that ignores unseen
  categories. Assertions check that no label is missing, that the three splits
  have the same number of columns, and that no leaky column slipped in.
- **Baselines first.** Linear Regression, Ridge and HistGradientBoosting are
  compared on validation MAE, one model per target:

  | Model | Minimum-temperature MAE (°C) | Maximum-temperature MAE (°C) |
  |---|---:|---:|
  | Linear Regression | 1.809 | 2.285 |
  | Ridge | 1.812 | 2.287 |
  | HistGradientBoosting | **1.637** | **2.063** |

  HistGradientBoosting lowers validation MAE compared with Linear Regression
  by 0.172 °C for minimum temperature and 0.222 °C for maximum temperature.
- **Neural networks in Keras.** A dense network (128 → 64, dropout 0.2) predicts
  both temperatures at once. ReLU is used in the hidden layers because it lets
  the network learn non-linear relationships while remaining simple and
  efficient to train. The network uses Huber loss, Adam, and early stopping on
  validation MAE with the best weights restored. Data goes through a `tf.data`
  pipeline and the random seed is fixed. In the recorded test run, its overall
  MAE was **2.507 °C** across both targets. ReLU supports learning these
  patterns, but this score does not show that the dense network outperformed
  the linear reference.
- **A linear Keras model as a reference.** It is trained the same way as the
  deeper network, so any gain from the hidden layers is visible. Training and
  validation curves (loss and MAE) show whether a model is overfitting. The
  final Keras linear model's held-out test scores are:

  | Target | Test MAE (°C) | Test R² |
  |---|---:|---:|
  | Minimum temperature | 1.849 | 0.864 |
  | Maximum temperature | 2.311 | 0.809 |

`min_max_temp_tomorrow.ipynb` holds my earlier exploration and `model.png`
shows the network architecture.
