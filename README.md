# RandAhead™

*Clear forecasts. Confident decisions.*

A budget forecasting web app for South African small and medium businesses.

A business uploads its past income statements from Excel. RandAhead forecasts each category, warns about economic changes that could affect it, and helps the owner choose a budget and track it.

## What it does

- Reads yearly income statements and monthly management accounts from Excel.
- Forecasts one to three years ahead using Moving Average and Exponential Smoothing.
- Raises warnings from South African inflation, fuel and electricity price data.
- Compares the chosen budget with actual results, and tracks KPI targets.
- Produces reports to download or print, and keeps an activity log.

It supports budgeting decisions. It is not an accounting system and gives no financial advice.

## Built with

C# and ASP.NET Core, Python and FastAPI, PostgreSQL, HTML, CSS and JavaScript, and Docker.

## About this version

This is my independent, end-to-end rebuild of a university group project. It reuses only the parts I wrote originally: the database, the external data service and the forecasting service. The demo business and its figures are fictional.

## Credits

Forecasting algorithms adapted from [TheAlgorithms/Python](https://github.com/TheAlgorithms/Python) (MIT). Excel files are read with [ClosedXML](https://github.com/ClosedXML/ClosedXML) (MIT). Charts use [Chart.js](https://www.chartjs.org/) (MIT).
