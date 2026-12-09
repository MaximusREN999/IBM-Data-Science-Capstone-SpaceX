# IBM Data Science Capstone - SpaceX Falcon 9 landing prediction

Capstone project for the IBM Data Science Professional Certificate (Applied Data Science Capstone).

SpaceX can sell Falcon 9 launches much cheaper than other providers because it reuses the first stage.
The goal here is to predict whether the first stage lands successfully, which tells us a lot about what a launch actually costs.

## Notebooks / files

| Step | File |
|---|---|
| Data collection - SpaceX REST API | `jupyter-labs-spacex-data-collection-api.ipynb` |
| Data collection - web scraping (Wikipedia) | `jupyter-labs-webscraping.ipynb` |
| Data wrangling | `labs-jupyter-spacex-Data wrangling.ipynb` |
| EDA with SQL | `jupyter-labs-eda-sql-coursera_sqllite.ipynb` |
| EDA with data visualization | `jupyter-labs-eda-dataviz.ipynb` |
| Interactive map with Folium | `lab_jupyter_launch_site_location.ipynb` |
| Dashboard with Plotly Dash | `spacex_dash_app.py` (needs `spacex_launch_dash.csv` in the same folder) |
| Machine learning prediction | `SpaceX_Machine_Learning_Prediction_Part_5.ipynb` |
| Final presentation | `Data Science Capstone Project Report.pdf` |

## Quick summary of results

- Overall landing success rate is about 67%, going from 0% before 2014 to about 90% in 2019
- KSC LC-39A has the best success rate of the launch sites (76.9%)
- ES-L1, GEO, HEO and SSO orbits had 100% success, GTO is the hardest (~52%)
- Best model: SVM with 84.8% cross-validation accuracy and 83.3% accuracy on the test set

## Running the dashboard

```
pip install pandas dash plotly
python spacex_dash_app.py
```
The dashboard then runs on your own computer; open the local address printed in the terminal in your browser.
