# ForecastGPT

<img align="right" width="235" src="ForecastGPT.png" alt="ForecastGPT cover">

**Team Neural Nexus · BUET BK-IAC · Batch 33**

[Combined presentation (PDF)](Team_Neural_Nexus_Projects.pdf) · [Assignment 1 report (PDF)](https://github.com/joydhon/News-Summarization-from-Scratch/blob/main/News_Summarization_Assignment_1.pdf)

How much capacity should an airline plan for July? We compared nine forecasts and tested what a 20% jump in demand would mean for the summer schedule.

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

Joy Dhon Chakma (165020) and Md Abu Yousuf (164913) · Batch 33


## Connect your own Gemini API key

Gemini supports the question comparison and the optional business review. You can run the local forecast without a key. No Python edits are required.

1. Create a key for your own project in [Google AI Studio](https://aistudio.google.com/apikey). Check quota and billing before running the evaluation.
2. In Google Colab, open **Secrets** in the left sidebar. Add a secret named `GEMINI_API_KEY`. Paste only the key as its value and enable **Notebook access** for this notebook.
3. Leave `key_source` on **Auto**. In Jupyter, set the same environment variable before starting the kernel, or use **Hidden input** at the notebook prompt.
4. Select **Practice** and run the comparison cell. Check the Gemini row for completed answers. If you see `SecretNotFoundError`, check spelling and notebook access, then rerun the cell. If quota is exhausted, resume later.
5. Keep `gemini_review` on **Ask first** to inspect the facts before sharing. Use only public or synthetic data for external review. Select **Skip Gemini** and **Local only** to disable Gemini calls.

Keep the key out of code, outputs, screenshots and GitHub. Revoke any key shared by mistake.

## Example reports

[Word business report](ForecastGPT_Report.docx) · [Excel workbook with forecasts and practice results](ForecastGPT_Report.xlsx)

[News Summarization from Scratch](https://github.com/joydhon/News-Summarization-from-Scratch) is our separate news project.
