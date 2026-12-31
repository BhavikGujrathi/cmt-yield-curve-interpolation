# Interpolating CMT Yield Curves

A quantitative finance project that retrieves Constant Maturity Treasury (CMT) rates via the FRED API and constructs smooth yield curves using multiple interpolation methods.

## Features & Methodology
* **Data Retrieval:** Connected directly to the FRED API to fetch historical Treasury yield data.
* **Data Cleaning:** Cleaned, formatted, and structured raw rate data for modeling.
* **Curve Interpolation:** Plotted and compared CMT yield curves using **Cubic Spline**, **Nelson-Siegel-Svensson (NSS)**, and **Monotone Convex** methods.

## Tools & Libraries
* Python
* SciPy
* Pandas
* FRED API
