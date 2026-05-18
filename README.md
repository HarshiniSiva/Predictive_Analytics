🎯 Project Objective

The goal of this project is to build a time-series predictive model using historical airline passenger data and forecast future passenger trends.

This project demonstrates:

Data preprocessing
Time-series modeling using ARIMA
Visualization of predictions and future forecasts
📊 Dataset

The dataset contains monthly airline passenger counts from 1949 to 1960.

Column used:

Passengers → number of passengers per month
Index:
Month → datetime index used for time-series analysis
🧹 Data Preprocessing

Steps performed:

Converted the Month column to datetime format.
Set Month as the index.
Visualized the historical passenger trend.

This prepares the dataset for time-series modeling.

🤖 Model Used — ARIMA

We used the ARIMA (AutoRegressive Integrated Moving Average) model.

Model configuration:

ARIMA(2,1,2)

This model learns patterns such as:

Trend over time
Relationship between past and present values
🧠 Model Training

The dataset was split into:

Training data → 1949–1958
Testing data → 1959–1960

The model was trained using the training dataset to learn historical patterns.

🔮 Predictions

The trained model was used to predict passenger values for the testing period.

These predictions help verify that the model can follow the historical trend.

📈 Future Forecast

Finally, the model was used to forecast 12 months into the future.

The forecast shows the expected passenger trend based on past patterns.

✅ Conclusion

The project successfully demonstrates how historical time-series data can be used to:

Learn patterns from past data
Predict future trends
Visualize forecasts for decision making
