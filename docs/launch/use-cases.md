# Sift · Five practical workflows

Switch aggregations on four synthetic records and inspect the matching SQL. These recipes use example data. The example computes in JavaScript and displays equivalent SQL. The application uses DuckDB.

[Installation](../../README.md#get-started) · [Offline exercise](index.html) · [Captioned walkthrough](demo.mp4)

## 1. Monthly revenue

Open the revenue sample, add a metric and inspect its query. Compare a monthly sum with an average before labeling a panel.

**Try it offline.** Choose **Monthly revenue** in the exercise and compare **Sum** with **Mean**. SUM and AVG describe different business questions.

## 2. Support volume

Import a CSV with one row per day. Create a bar panel and compare the maximum with the mean. Inspect the dates before calling a spike a trend.

**Try it offline.** Choose **Support volume** in the exercise and compare **Sum** with **Mean**. An average can hide a single busy day.

## 3. Export verification

Save an orders view and export the underlying result as CSV. Recompute the aggregate from the same rows and check for truncation.

**Try it offline.** Choose **Export verification** in the exercise and compare **Sum** with **Mean**. The four visible rows add up to 105 orders.

## 4. Compare workbooks

Select a worksheet explicitly when importing time records. Compare a mean with the sum for the same selected sheet and review field types.

**Try it offline.** Choose **Compare workbooks** in the exercise and compare **Sum** with **Mean**. Choose the worksheet before comparing hours.

## 5. Capacity analysis

Arrange a table and a metric on one dashboard. Compare observed usage with peak capacity. Export the workspace definition separately from the rows.

**Try it offline.** Choose **Capacity analysis** in the exercise and compare **Sum** with **Mean**. The largest observation is 91 seats.

The downloaded JSON records the selected exercise, its inputs and its result. It is an illustration, not an import file for the application.
