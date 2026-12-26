# Aditya Kadam

I build machine learning, AI agent and data analytics projects. Below are the ones I'm most proud of, followed by the rest of my work.

## Featured work

**1. Sourcewright: AI Research Agent** · [Code](https://github.com/1adityakadam/sourcewright) · [Live demo](https://sourcewright.onrender.com/)

Give it a topic and it returns a cited article or research report. It researches the web, writes the sections in parallel, checks every link against its sources in code, and rewrites the draft when an LLM critic scores it below target.
`LangGraph` `OpenAI API` `Tavily` `Pydantic` `Streamlit`

<img width="800" height="450" alt="Sourcewright" src="https://github.com/user-attachments/assets/d840dbe7-19e9-47c6-b20b-21f49af6d0ac" />


**2. Claim Denial Checker** · [Code](https://github.com/1adityakadam/claim-denial-checker) · [Live demo](https://claim-denial-checker.onrender.com/)

Four agents check a medical claim before a clinic sends it. They read the claim PDF, test it against coverage rules in code, and suggest fixes that cite the rule. If no rule matches, it says so and a billing worker decides. Uses made-up data.
`LangGraph` `Claude API` `Supabase` `Streamlit`

<img width="800" height="450" alt="Claim Denial Checker" src="https://github.com/user-attachments/assets/7de2d76f-a2c2-4c8b-ad75-f227e8a415a4" />


**3. Invoice Payment Gate** · [Code](https://github.com/1adityakadam/invoice-payment-gate) · [Live demo](https://invoice-payment-gate.onrender.com/)

Four agents review a supplier invoice before anyone pays it. Nine checks in code catch duplicate billing, overcharges and changed bank details, one agent looks for an honest explanation, and a person makes the final call. Uses made-up data.
`LangGraph` `Claude API` `Supabase` `Streamlit`

<img width="800" height="450" alt="Invoice Payment Gate" src="https://github.com/user-attachments/assets/bc10cd40-1f82-40fa-a24b-efde5ed244c3" />


**4. Credit Risk Assessment** · [Code](https://github.com/1adityakadam/Credit-Risk-Assessment-using-XGBoost-SHAP-MLFlow) · [Live demo](https://cardloans.onrender.com/)

Works out whether a loan applicant is likely to default. Trained with XGBoost, explained with SHAP, tracked in MLflow and served through a FastAPI app. 94% accuracy and 98% precision.
`XGBoost` `SHAP` `MLflow` `FastAPI`

<img width="800" height="450" alt="Credit Risk Assessment" src="https://github.com/user-attachments/assets/24171193-e22c-4068-993c-07023353fc34" />


**5. Carnegie Classifications Explorer** · [Code](https://github.com/1adityakadam/Carnegie-classifications-ancestry-grid) · [Live demo](https://vborden.pages.iu.edu/CCIHE/)

Follows any US college or university back through its history using Carnegie classification data from 1973 to 2021.
`Dash` `Pandas` `Python`

<img width="800" height="450" alt="Carnegie  Classifications Explorer" src="https://github.com/user-attachments/assets/4d8592e8-b8ce-4aa0-8eac-89247eaa1d90" />

**6. IndyGo On-Time Performance** · [Code](https://github.com/1adityakadam/Indygo_OTP_analysis)

A Power BI dashboard showing how often IndyGo buses run on time, split by time of day, route type and individual routes.
`Power BI` `DAX` `Python`

<img width="800" height="450" alt="Indigo OTP Dashboard" src="https://github.com/user-attachments/assets/613902f5-a018-4cc3-acb1-212948cdc0aa" />


**7. Uber Data Analytics** · [Code](https://github.com/1adityakadam/Uber_data_analytics)

Took NYC taxi trip data, moved it through BigQuery and Mage, and put the results in Looker Studio so the numbers are easy to read.
`BigQuery` `Mage` `Looker Studio`

<img width="800" height="450" alt="NYC Taxi Mobility Dashboard" src="https://github.com/user-attachments/assets/86eaf568-17b8-4fd6-b106-882dad93fc4b" />


## More projects

| Project | What it does | Stack |
|---|---|---|
| [Formula 1 Race Prediction](https://github.com/1adityakadam/Formula-1-Race-Prediction) | Uses results from past races to predict how a Formula 1 race is likely to finish. | Python, ML |
| [Global Health HIV Impact Score](https://github.com/1adityakadam/global_health_hiv_impact_score_workflow) | A repeatable Python workflow that calculates country level HIV Impact Scores, including the entity mapping and the scoring model behind them. | Pandas, Modeling |
| [Medical Insurance Cost Prediction](https://github.com/1adityakadam/medical_insurance_cost_prediction) | Predicts medical insurance costs from age, lifestyle and demographic data. Tries several model types, stacks the best ones, and uses SHAP to show what drives each prediction. | CatBoost, LightGBM, XGBoost, SHAP |
| [Tweet Toxicity Classifier](https://github.com/1adityakadam/Tweet-Classification-using-NLP-Techniques) | Reads a tweet and decides whether it is toxic. Compares Logistic Regression, Random Forest and XGBoost after the text has been cleaned. | NLTK, scikit-learn, XGBoost |
| [Footwear Clustering](https://github.com/1adityakadam/Footwear-Classification-with-Machine-Learning) | Groups footwear into categories without any labels, using K-means and Expectation Maximization after reducing the number of features. | K-means, EM |
| [Car Acceptability Classification](https://github.com/1adityakadam/Multi-Model-Car-Acceptability-Classification) | Looks at whether a car configuration is acceptable, and compares Logistic Regression, SVM and Random Forest to see which handles this data best. | Ensembles, SVM |
| [Rock Classification](https://github.com/1adityakadam/Rock-Classification-Using-Machine-Learning) | Predicts the type of rock from 11 measured features using tuned Logistic Regression, SVM and Random Forest. | SVM, Random Forest |
| [Movie Recommender](https://github.com/1adityakadam/Content-Based-Movie-Recommender-System) | Suggests films close to one you already like by comparing plots, genres and keywords. Runs as a Streamlit app that pulls posters from TMDb. | NLP, Streamlit, TMDb API |
| [Netflix ELT Pipeline](https://github.com/1adityakadam/Netflix_data_analysis) | Moves movie data through Amazon S3 and Snowflake, then shapes it with dbt so it is ready to analyze. | AWS S3, Snowflake, dbt |
| [USDA Food Distribution](https://github.com/1adityakadam/USDA_food_distribution_analysis) | Explores USDA food procurement by year, region and congregation size in a Tableau dashboard you can filter. | Tableau, SQL, Pandas |
| [T20 World Cup Insights](https://github.com/1adityakadam/Sports_Analytics_Cricket_Data_Insights) | Scraped and cleaned the 2022 T20 Cricket World Cup, then built Power BI dashboards to answer questions about the tournament. | Power BI, Scraping |
| [Weather Predictive Modeling](https://github.com/1adityakadam/Weather-History-Data-Analysis-and-Predictive-Modeling) | Predicts weather patterns from historical records using regression models with regularization and K-fold cross validation. | Regression, K-Fold |
