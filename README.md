# One Country's Trash, Another Country's Arsenal

This is my DATASCI 112 class project from Winter 2026 (with Will Thurman).
We study trends in US foreign military aid through the lens of excess defense articles.
While most aid is new equipment, the global distribution of defense articles compared to
new equipment and sales compared to gifts can yield clues as to US defense and foreign policy.

## Data and approach

We use two datasets: one obtained by the Data Liberation Project through a
Freedom of Information Act request and military aid records from ForeignAssistance.gov.
Due to the timing of the FOIA request, that dataset extends only to 2023, while the
ForeignAssistance.gov dataset extends through 2024. We merge the datasets for between-set
comparisons in merged.csv, taking only the years in which we have data from both sets.
We believed merging was beneficial because the ForeignAssistance.gov dataset contains
sales in addition to gifts, but not depreciation values, while the FOIA set contains depreciation but not sales.
Some items and countries were listed under slightly different titles in the the two datasets;
in order to properly merge, we identified countries manually and identified item names that were
lexicographically similar to produce the combined data set.

We found that developing countries (as identified by the UN) have the expected positive
correlation between excess defense article grants and sales, while developed countries
have the opposite correlation. We expect this opposite correlation is due to specific
US foreign policies with respect to two of the four outlier countries. The US sends
large amounts of excess defense articles to both Israel and Taiwan, but favorable sentiment
towards Israel has historically meant they always came as grants, while fear of antagonizing
China has meant Taiwan has had to pay for theirs.

We also found that excess defense articles are not the primary means of supporting
actively warring allies, through a study of post-February 2022 Ukraine and
post-October 7 Israel aid. Excess defense articles made up less than 1 percent of the
additional aid. However, the US has sent a significant portion of its support to Morocco
in EDAs, likely because Morocco faces a much lesser-armed adversary, so old equipment
is expected to remain effective.

## Files and running the analysis

- `DATASCI 112 Final Project Code.ipynb` is a Google Colab notebook containing the code used for the project, including some but not all data-cleaning functions.
- `FA_GOV_EDA_Cleaned.csv`, `FOIA_EDA_Cleaned.csv`, `Military_Aid_Cleaned.csv`, and `merged_data.csv` are the data tables needed for the Colab notebook. Some cleaning was done prior to these files, as the initial FOIA dataset was 4 GB.
- `world-administrative-boundaries.zip` contains country boundaries, used to construct the charts in the poster. Due to GitHub constraints, this .zip must be reconstructed from the five world-administrative-boundaries.xxx files in the repository.
- `DATASCI 112 Project Poster.pdf` is the poster we presented at the class poster session in March 2026.

The notebook uses Python and the Pandas, NumPy, Matplotlib, Seaborn, GeoPandas, and Plotly extensions.

