# WeatherUS: Tomorrow's Temperature Prediction

This project explores weather observations and predicts the next day's minimum
and maximum temperatures. The work is organized as Jupyter notebooks, with the
raw observations and chronologically split, prepared datasets stored as CSV
files.

## Project contents

```text
WeatherUS/
├── dataset/
│   ├── original/
│   │   └── weatherAUS.csv
│   └── cleaned_weather_data/
│       ├── train.csv
│       ├── validation.csv
│       └── test.csv
├── notebook/
│   ├── weather_data_cleaning.ipynb
│   ├── predict_min_max_temp_tomorrow.ipynb
│   ├── min_max_temp_tomorrow.ipynb
│   └── model.png
├── .gitignore
├── README.md
└── requirements.txt
```

### Data

- `dataset/original/weatherAUS.csv` is the input dataset. It contains 145,460
  observations and 23 columns. The cleaning notebook records dates from
  2007-11-01 through 2017-06-25 across 49 locations.
- The three files in `dataset/cleaned_weather_data/` contain 23 columns each,
  including the two prediction labels, `MinTempTomorrow` and
  `MaxTempTomorrow`, and the `TargetDate` and cyclical month features.
- The current prepared split sizes are 99,873 training rows, 17,430 validation
  rows, and 26,092 test rows. The split is chronological by target date:
  training through 2014-12-31, validation during 2015, and test from 2016-01-01
  through 2017-06-25.

The folder does not currently record the raw dataset's download URL, attribution,
or license. Verify and document those details before redistributing the data.

### Notebooks and workflow

1. `notebook/weather_data_cleaning.ipynb` inspects the raw data, checks
   location/date row identity, creates next-calendar-day temperature labels,
   adds cyclical month features, and writes the chronological train, validation,
   and test CSVs.
2. `notebook/predict_min_max_temp_tomorrow.ipynb` loads the prepared splits,
   preprocesses numeric and categorical features, compares Linear Regression,
   Ridge, and HistGradientBoosting regressors, and experiments with Keras dense
   models.
3. `notebook/min_max_temp_tomorrow.ipynb` is an earlier exploratory notebook
   for temperature analysis and initial modeling experiments.
4. `notebook/model.png` is a saved project image and is not excluded by
   `.gitignore`.

The saved output in the prediction notebook reports validation MAE values of
1.637 for minimum temperature and 2.063 for maximum temperature for the
HistGradientBoosting model. Its recorded dense-model test results are MAE 1.849
and 2.311, and R² 0.864 and 0.809, respectively. Within each pair, the first
value is for minimum temperature and the second is for maximum temperature;
temperature errors are in the dataset's units (°C). These are notebook outputs
already present in the folder, not results from a fresh run.

## Set up the Python environment

Use a Python version supported by TensorFlow. The notebook outputs indicate
Python 3.12 was used for a previous run.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m ipykernel install --user --name weatherus --display-name "Python (WeatherUS)"
jupyter notebook
```

Select the `Python (WeatherUS)` kernel when opening a notebook. The input-path
cells support running with the project root or the `notebook/` directory as the
working directory.

Run the cleaning notebook before the prediction notebook if you want to rebuild
the prepared CSVs. The cleaning notebook writes into
`dataset/cleaned_weather_data/`, replacing the existing split files.

## Git tracking notes

The `.gitignore` excludes local Python environments, caches, build output,
notebook checkpoint folders, and local environment-variable files. It also
intentionally ignores `notebook/min_max_temp_tomorrow.ipynb`; the other
notebooks, their saved outputs, the model image, and CSV datasets remain
trackable.

This folder is not currently a Git repository. The files are prepared for
tracking, but no repository initialization, staging, or commit has been done.
Before sharing the repository, verify dataset redistribution terms and add any
needed source attribution or license information.
