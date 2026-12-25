![Football Prediction — Python, pandas, scikit-learn, FastAPI and Next.js](docs/pitch.svg)

Five random forest models estimate match outcomes from historical football data. A Next.js dashboard displays the predictions and confidence scores served by FastAPI.

[Sample predictions](data/predict/predictions.json) · [Training code](src/train.py) · [Validation metrics](models/train_metrics.json) · [Run locally](#run-locally)

## Reading a forecast

For **Wolfsburg vs Hoffenheim**, the [saved forecast](data/predict/predictions.json) assigns **80.5%** confidence to over 1.5 goals. The most likely match result gets just **36.1%**. The models were much more confident about the goal threshold than about which side would win or whether the match would end in a draw.

Each score is the highest class probability returned by its [classifier](src/predict.py). It describes one prediction. Accuracy measures how often the classifier was right across a set of matches.

## Model performance

| Prediction | Validation accuracy |
| --- | ---: |
| Home win, draw or away win | 51.5% |
| Both teams to score | 55.6% |
| Over 1.5 goals | 77.6% |
| Over 2.5 goals | 57.6% |
| Double chance (custom labels) | 73.2% |

The [labeling code](src/features.py) assigns draws only to `1X`, even though both `1X` and `X2` cover a draw. The double chance figure measures agreement with those labels.

These figures come from the [saved training run](models/train_metrics.json). The split was random, so these results do not measure performance on a later season. The targets also have different class distributions. A useful next evaluation would compare each model with a majority-class baseline on future fixtures.

## How it works

1. **Prepare the data.** The [feature set](models/feature_columns.json) includes team rankings, head-to-head records and goals scored and conceded.
2. **Train and predict.** The [training pipeline](src/train.py) fits a separate classifier for each target. The [prediction step](src/predict.py) saves each selected class and its confidence to JSON.
3. **Serve the results.** [FastAPI](src/api.py) loads the saved predictions at startup. The [Next.js server](frontend/src/app/api/predictions/route.ts) requests them on behalf of the dashboard, keeping the API key on the server.

## Run locally

To explore the saved predictions, use Python 3.11, Node.js with npm and Redis for the last-update timestamp. No external football data key is needed to read the saved file.

### API

From the repository root, activate a Python virtual environment and install the dependencies.

```bash
python -m pip install -r requirements.txt
```

Before starting Uvicorn, create a local `.env` file in the repository root. Replace the placeholder with a private value and keep both environment files out of version control.

```dotenv
ENDPOINT_API_KEY=replace-with-your-local-key
REDIS_URL=redis://localhost:6379/0
```

Start the API from the repository root.

```bash
python -m uvicorn src.api:app --env-file .env --reload
```

### Dashboard

Create `frontend/.env.local` with the same endpoint key.

```dotenv
BACKEND_API_URL=http://127.0.0.1:8000
ENDPOINT_API_KEY=replace-with-your-local-key
```

In a second terminal, run the following from the repository root.

```bash
cd frontend
npm ci
npm run dev
```

Open [the dashboard](http://localhost:3000) or check the [API health endpoint](http://127.0.0.1:8000/health).

## Refreshing predictions

For fresh fixtures, configure the SoccerDataAPI key as `API_KEY` in the root environment. Review [the configuration](config/config.yaml) before running the pipeline, which can overwrite local model and prediction files.

```bash
python main.py --mode full
```

Restart the API to load the updated file. The [GitHub Actions workflow](.github/workflows/run_weekly.yml) is configured to run daily at 03:30 UTC despite its filename. Check the [workflow history](https://github.com/fernandosc14/football-prediction/actions/workflows/run_weekly.yml) for actual runs.

## Contributing

Please follow the [Code of Conduct](CODE_OF_CONDUCT.md) and run `python -m pytest` before submitting a pull request.

[MIT License](LICENSE) · [Support the project](https://buymeacoffee.com/fernandosc14)
