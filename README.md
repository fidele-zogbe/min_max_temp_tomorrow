# WeatherUS: Tomorrow's Temperature Prediction

This project uses Australian weather observations to explore and predict the
next day's minimum and maximum temperatures.

## Project layout

```text
├── dataset
│   └── original
│       └── weatherAUS.csv
├── notebook
│   ├── min_max_temp_tomorrow.ipynb
│   ├── model.png
│   ├── predict_min_max_temp_tomorrow.ipynb
│   └── weather_data_cleaning.ipynb
├── README.md
└── requirements.txt
```

## Work in the notebooks

- `weather_data_cleaning.ipynb` checks that each location's observations are
  correctly ordered, then labels each row with the next calendar day's minimum
  and maximum temperatures. It adds seasonal month features and saves
  chronological training, validation, and test splits to
  `dataset/cleaned_weather_data/`.
- `predict_min_max_temp_tomorrow.ipynb` prepares the splits by filling missing
  numeric values and encoding categorical features. It trains and compares
  Linear Regression, Ridge, HistGradientBoosting, and dense neural-network
  models for both temperature targets.
- `model.png` is an image saved with the notebook work.
