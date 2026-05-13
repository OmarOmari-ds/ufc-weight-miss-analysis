# UFC Weight Miss Analysis

## A beginner data collection and analysis project on UFC fighters who missed weight

This project looks at UFC fighters who missed weight and compares their fight results in a small manually collected dataset. The main question is simple: **in this sample, did UFC fighters who missed weight lose more often than they won?**

The project uses a 30-row dataset of UFC missed-weight cases, a Jupyter Notebook for basic analysis, and a written report that explains the process, results, and limitations. This is a beginner student data science project focused on data collection, source checking, simple exploratory analysis, and clear communication.

## Project Summary

Weight cutting is a major part of mixed martial arts and UFC competition. When a fighter misses weight, it can raise questions about preparation, conditioning, and how the weight cut may have affected performance.

For this project, I collected UFC missed-weight cases and analyzed the fight result after the missed weight. The final dataset includes 30 fighters who missed weight. In this sample:

- 22 fighters lost
- 8 fighters won
- About 73% of fighters in the sample lost after missing weight

This result does **not** prove that missing weight causes a fighter to lose. It only shows what happened in this small collected sample.

## Research Question

**Do UFC fighters who miss weight lose more often than they win?**

## Dataset

The dataset is manually collected and stored in:

```text
ufc_weight_miss_raw - Sheet1.csv
```

Each row represents a UFC fighter who missed weight for a bout. The dataset includes columns such as:

- Fighter name
- Opponent
- Event date
- Weight class
- Allowed weight limit
- Actual weigh-in weight
- Miss amount
- Fight result
- Source or verification information

The first version of the data collection process used BetMMA as a lead source to find possible missed-weight cases. After source-quality issues were found, Tapology and available video evidence were used as stronger verification sources for the final dataset.

## Methodology

The analysis followed this basic workflow:

```mermaid
flowchart TD
    A[Find UFC missed-weight cases] --> B[Check source reliability]
    B --> C[Build clean 30-row dataset]
    C --> D[Load CSV into Jupyter Notebook]
    D --> E[Count wins and losses]
    E --> F[Create bar chart]
    F --> G[Write report and document limitations]
```

The Jupyter Notebook loads the CSV file with pandas, counts the fight results, calculates the win/loss percentages, and creates a bar chart using matplotlib.

## Results

The analysis found that fighters in this sample lost more often than they won after missing weight.

| Result | Count | Percentage |
|---|---:|---:|
| Loss | 22 | 73.33% |
| Win | 8 | 26.67% |

The chart is included in the notebook and written report.

## Files in This Repository

```text
Code.ipynb                         # Jupyter Notebook used for the analysis
ufc_weight_miss_raw - Sheet1.csv   # Manually collected dataset
W_L Write Up.docx                  # Written report explaining the project
README.md                          # Project overview and instructions
```

## How to Use This Project

1. Download or clone the repository.
2. Open `Code.ipynb` in Jupyter Notebook, JupyterLab, or Google Colab.
3. Make sure `ufc_weight_miss_raw - Sheet1.csv` is in the same folder as the notebook.
4. Run the notebook cells from top to bottom.
5. Review the win/loss counts, percentages, and bar chart.
6. Open `W_L Write Up.docx` for the written explanation of the project.

## Basic Requirements

This project uses Python with the following libraries:

```text
pandas
matplotlib
```

If running locally, install them with:

```bash
pip install pandas matplotlib
```

## Known Issues and Limitations

This is a beginner student project and has several important limitations:

- The dataset only includes 30 UFC missed-weight cases.
- The data was collected manually, so entry errors are possible.
- The analysis does not prove that missing weight causes a fighter to lose.
- The project does not control for fighter skill, opponent strength, betting odds, injuries, short-notice fights, or other factors.
- The analysis only compares wins and losses. It does not test whether the size of the weight miss affects the result.
- Some source verification may need to be expanded in a future version.

These limitations are part of the project and should be considered when interpreting the result.

## Future Work

Possible next steps include:

- Expanding the dataset with more UFC missed-weight cases.
- Using web scraping to collect data more efficiently.
- Comparing fighters who missed weight against similar fighters who made weight.
- Adding betting odds, opponent records, short-notice status, and other context variables.
- Testing whether larger weight misses are linked to worse outcomes.
- Saving the chart as a separate image file and embedding it directly in the README.

## Contributor Expectations

This is currently a personal student project. Contributions are welcome if they improve data quality, documentation, or analysis.

Before opening a pull request:

- Explain what you changed.
- Include the source for any new data.
- Do not add unsourced fight results or weigh-in information.
- Keep the analysis honest and avoid causal claims that the data does not support.
- Make sure the notebook still runs from top to bottom.

## Project Status

This project is complete as a small beginner data collection and analysis project. It can be improved later with a larger dataset, more source verification, and stronger statistical analysis.
