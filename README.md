# Kerala University Affiliated Colleges – Web Scraping and EDA

## Project Overview

This project focuses on collecting, cleaning, and analyzing information about colleges affiliated with the University of Kerala.

The data was extracted from the official University of Kerala website using Python web scraping techniques.

## Objectives

- Extract college information from the university website.
- Collect contact details and college information.
- Clean and validate the extracted dataset.
- Perform Exploratory Data Analysis (EDA).
- Visualize college distributions and data completeness.
- Identify important findings and recommendations.

## Tools and Technologies

- Python
- Requests
- BeautifulSoup
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab

## Data Collection

Source: https://www.keralauniversity.ac.in/affiliated-colleges

A total of 204 college records were extracted.

The dataset contains:

- College ID
- College Name
- Address
- Contact Number
- Email Address
- Website URL
- District
- Establishment Year
- College Type

## Data Cleaning

The following activities were performed:

- Checked for duplicate records.
- Cleaned email addresses and website URLs.
- Validated email formats.
- Identified missing contact information.
- Converted establishment year into numeric format.
- Checked data quality and completeness.

## Exploratory Data Analysis

Key observations:

- Total colleges scraped: 204.
- Unique districts found: 4.
- Thiruvananthapuram has the highest number of colleges (93).
- Self Financing colleges form the largest category (133).
- 50 colleges have missing email addresses.
- 38 colleges have missing website URLs.
- 94 colleges have complete contact information.

## Visualizations

The project includes visualizations for:

- Colleges by district.
- Colleges with and without websites.
- Colleges with and without email addresses.
- College type distribution.
- Establishment year distribution.
- Contact information completeness.

## Project Files

- `Kerala_University_Web_Scraping.ipynb` – Complete project notebook.
- `kerala_college_scraper.py` – Python scraping script.
- `kerala_university_affiliated_colleges.csv` – Cleaned dataset.

## Conclusion

This project demonstrates the use of Python web scraping, data cleaning, and exploratory data analysis to transform publicly available college information into a structured dataset and generate useful insights.

## Author

Swathi V
