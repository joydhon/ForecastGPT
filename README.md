# ForecastGPT

[Open the executed notebook](ForecastGPT.ipynb) · [Download the sample data](AirPassengers.csv)

A planner can upload a monthly series, compare forecasts and ask how a change in demand would affect capacity. The notebook produces a Word report and a multi-sheet Excel workbook.

## Run in Google Colab

1. Download the notebook and open it in Colab. Upload AirPassengers.csv to the runtime at `/content/AirPassengers.csv`, or select Upload for another CSV or Excel file.
2. Run the cells in order. Confirm the detected date, values and monthly aggregation. For Gemini, add `GEMINI_API_KEY` to Colab Secrets and grant notebook access. Keep keys out of code and outputs.
3. Select Both for Word and Excel. Use public or simulated data for external AI reviews.
4. Run the final prompt cell. You can reuse that cell after setup in the same session.

> Forecast the next 12 months. What if the forecast increases by 20%?

## Saved results

The [AirPassengers series](https://stat.ethz.ch/R-manual/R-devel/library/datasets/html/AirPassengers.html) covers 144 months from January 1949 through December 1960. Values are thousands of passengers. The forecast covers January through December 1961.

Across 36 historical validation months, Log SARIMA ranked first among nine models. Its mean absolute error was 22.98 thousand passengers compared with 35.92 thousand for seasonal naive, a 36% reduction. The extra 20% is a planning scenario. Revalidate model selection for each new dataset.

Gemini with retrieval answered all 10 fictional practice questions correctly. This measures planning answers separately from forecast error. The saved run does not include Gemini scores for the 20 final cases.

## Team Neural Nexus

Joy Dhon Chakma and Md Abu Yousuf · Batch 33
