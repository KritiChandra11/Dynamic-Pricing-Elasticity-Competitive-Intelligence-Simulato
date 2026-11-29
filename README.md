# Dynamic Pricing, Elasticity & Competitive Intelligence Simulator

PriceIQ is a Flask web app for exploring retail pricing scenarios. It estimates product demand from market inputs, calculates revenue and profit at a selected price, and searches for the most profitable price in that product's historical price range.

The included dataset is synthetic and is intended for demonstration and experimentation, not as a source of real market forecasts.

## Features

- Predicts estimated demand, revenue, and profit for a pricing scenario.
- Recommends a profit-maximizing price by evaluating 50 candidate prices within the selected product's data range.
- Includes competitor prices, promotions, holidays, weekends, and month as scenario inputs.
- Displays demand and profit curves in an interactive dashboard using Chart.js.
- Trains an scikit-learn pipeline with one-hot encoding and an Extra Trees regressor.
- Generates a synthetic dataset covering 80 products across four retail categories.
- Includes a Render deployment configuration.

## Project structure

```text
.
├── app.py                    # Flask routes, model training, predictions, and optimization
├── extended_retail_data.py   # Synthetic retail dataset generator
├── extended_retail_data.csv  # Dataset loaded by the app
├── retail_price.csv          # Additional retail-price data file
├── requirements.txt          # Python dependencies
├── render.yaml               # Render web service configuration
└── templates/
	 └── index.html            # Responsive dashboard and client-side charts
```

## Run locally

Use Python 3.10 or later.

1. Clone the repository and enter the project directory:

	```bash
	git clone https://github.com/KritiChandra11/Dynamic-Pricing-Elasticity-Competitive-Intelligence-Simulato.git
	cd Dynamic-Pricing-Elasticity-Competitive-Intelligence-Simulato
	```

2. (Optional) Create and activate a virtual environment:

	```bash
	python -m venv .venv
	```

	Windows PowerShell:

	```powershell
	.\.venv\Scripts\Activate.ps1
	```

	macOS/Linux:

	```bash
	source .venv/bin/activate
	```

3. Install dependencies:

	```bash
	pip install -r requirements.txt
	```

4. Ensure `extended_retail_data.csv` is in the project root. Regenerate it if needed:

	```bash
	python extended_retail_data.py
	```

5. Start the app:

	```bash
	python app.py
	```

	Open [http://127.0.0.1:5000](http://127.0.0.1:5000) in your browser. The model is trained when the Flask app starts.

## Dataset

`extended_retail_data.py` creates `extended_retail_data.csv` in the current working directory. The generated data has one row per simulated product-market observation and includes:

| Column | Description |
| --- | --- |
| `product_name` | Product identifier |
| `product_category` | Retail category |
| `promotion` | Whether a promotion is active (0 or 1) |
| `unit_price` | Product selling price |
| `comp_1`, `comp_2`, `comp_3` | Competitor prices |
| `holiday`, `weekend` | Market calendar indicators (0 or 1) |
| `month` | Month number (1–12) |
| `qty` | Simulated quantity sold; model prediction target |

## How predictions work

The app trains an `ExtraTreesRegressor` in a scikit-learn pipeline using product and market inputs to estimate `qty`. It calculates revenue as price multiplied by predicted demand, and profit as revenue minus unit cost multiplied by predicted demand. To recommend a price, it evaluates candidate prices across the selected product's observed minimum-to-maximum price range and returns the price with the highest estimated profit.

These are model-based estimates from synthetic data, not guaranteed outcomes or financial advice. Replace the sample data with appropriately validated business data before relying on results.

## Deployment

The included `render.yaml` configures a Python web service that installs `requirements.txt` and starts the app with Gunicorn. The deployed service must have `extended_retail_data.csv` available in the project root because the app loads it during startup.

## Technology

- Python, Flask
- pandas, NumPy, scikit-learn
- HTML, CSS, JavaScript, Chart.js
- Gunicorn, Render


<img width="671" height="434" alt="FullWebsite" src="https://github.com/user-attachments/assets/c909f306-ff2e-4e5a-9fac-3e8e7435ba1b" />
<img width="578" height="161" alt="SearchAnalysis" src="https://github.com/user-attachments/assets/fe235f56-fb87-4bbc-97eb-b6a7a4264e39" />
<img width="183" height="325" alt="Recommendation" src="https://github.com/user-attachments/assets/27fced0f-e853-4407-947f-ce3d588b98a6" />


