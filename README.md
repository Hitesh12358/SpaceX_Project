# SpaceX Falcon 9 | Predicting first-stage landings

**Can launch data tell us whether a Falcon 9 booster will land successfully?** A successful landing gives SpaceX the option to reuse the booster. For my IBM Applied Data Science Capstone, I explored how payload, orbit, launch site and booster history relate to that outcome.

**The decision tree correctly classified 16 of 18 test launches (88.9%).** Each of the other three models got 15 right. A single launch separated the models, so I would test on later flights before choosing one for future predictions.

[View the model comparison](./labs_module_4_SpaceX_Machine_Learning_Prediction_Part_5.jupyterlite.ipynb) · [Explore the charts](./eda-dataviz.ipynb) · [Run the dashboard](#run-the-dashboard)

## What the launch data shows

A mission can deliver its payload successfully even if the booster fails to land. I used the **first-stage outcome** as the prediction target. In the 90-flight dataset, 60 records received a positive label. The course definition counts successful ocean landings as positive and missing outcomes as negative, so the label alone cannot tell us whether a booster flew again.

In the separate [56-flight dashboard dataset](./Dash%20Plotly/spacex_launch_dash.csv), **KSC LC-39A recorded 10 successful landings in 13 launches**, compared with 7 in 26 at CCAFS LC-40. The busier site had fewer successful landings. Differences in mission mix and booster generation could help explain the gap.

![SpaceX Dash dashboard with launch site selection and payload mass plotted against landing outcome](./Dash%20Plotly/payload%20dashboard.jpg)

## Model comparison

I used 83 features, split the data into 72 training and 18 test records, and tuned each classifier with 10-fold cross-validation on the training set. These are the scores saved in the notebook.

| Classifier | Mean validation accuracy | Test accuracy | Correct predictions |
| --- | ---: | ---: | ---: |
| **Decision tree** | **88.9%** | **88.9%** | **16/18** |
| Support vector machine | 84.8% | 83.3% | 15/18 |
| K-nearest neighbours | 84.8% | 83.3% | 15/18 |
| Logistic regression | 84.6% | 83.3% | 15/18 |

**How I would strengthen the evaluation**  
The notebook fits the scaler before splitting the data, which lets test-set information influence preprocessing. I would move scaling inside a scikit-learn pipeline, fix the decision tree’s random seed and reserve the latest launches for a final test. That would better reflect the challenge of predicting future flights.

## Explore the analysis

| Stage | What to look for | Project files |
| --- | --- | --- |
| Data collection | Retrieve launch records and enrich them with rocket, payload and launch site details | [SpaceX API](./lab1_spacex-data-collection-api.ipynb) · [Launch records](./dataset_part_1.csv) |
| Data preparation | Check missing values and convert landing outcomes into binary labels | [Data wrangling](./lab2_data%20wrangling.ipynb) |
| SQL analysis | Query payload totals, group mission outcomes and identify the first successful ground-pad landing | IBM Db2 and SQL in Jupyter |
| Visual analysis | Compare outcomes by orbit and year, then encode categorical features | [Pandas, Seaborn and Matplotlib](./eda-dataviz.ipynb) |
| Geospatial analysis | Inspect launch locations and clustered outcome markers | [Folium map notebook](./Folium%20Notebook.ipynb) |
| Classification | Review grid searches, test scores and confusion matrices | [Scikit-learn notebook](./labs_module_4_SpaceX_Machine_Learning_Prediction_Part_5.jupyterlite.ipynb) |

The modelling notebook uses JupyterLite and loads the prepared datasets from IBM Skills Network. You can inspect its saved results directly on GitHub.

## Run the dashboard

With Python 3.11 in an activated virtual environment, run the following commands. The [dashboard script](./Dash%20Plotly/dss) uses Dash 2 and reads the CSV from its working directory.

```bash
git clone https://github.com/Hitesh12358/SpaceX_Project.git
cd "SpaceX_Project/Dash Plotly"
python -m pip install "dash==2.18.2" "pandas>=2,<3" "plotly>=5,<6"
python dss
```

Open [localhost:8050](http://localhost:8050). Select **KSC LC-39A** to see its landing outcomes, then narrow the payload range to explore the scatter plot. The all-sites pie counts all launches by site, despite its success-only title.

---

**Hitesh Kathiriya** · [Engineering portfolio](https://hitesh12358.github.io/) · [GitHub](https://github.com/Hitesh12358)

Based on the IBM Data Science Professional Certificate capstone labs and datasets.
