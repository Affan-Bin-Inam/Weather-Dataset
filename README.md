# Weather Data Analysis with Pandas

A beginner-friendly data analysis project demonstrating how to explore and analyze a weather dataset using **Python** and **Pandas**.

This notebook walks through common data analysis operations such as inspecting data, filtering records, grouping data, calculating statistics, handling missing values, and answering practical questions using a real-world weather dataset.

## Technologies Used

* Python
* Pandas
* NumPy
* Jupyter Notebook

## Dataset

The project uses a weather dataset containing information such as:

* Date/Time
* Temperature
* Dew Point Temperature
* Relative Humidity
* Wind Speed
* Visibility
* Pressure
* Weather Condition

## Project Tasks

The notebook covers several common exploratory data analysis (EDA) tasks, including:

* Loading and inspecting the dataset
* Viewing data types and dimensions
* Finding unique values
* Counting occurrences of weather conditions
* Checking for missing values
* Renaming columns
* Calculating statistical measures

  * Mean
  * Standard Deviation
  * Variance
* Filtering data using single and multiple conditions
* Finding weather records containing specific values (e.g., Snow)
* Grouping data by Weather Condition
* Computing aggregate statistics (Mean, Minimum, Maximum)

## Example Questions Answered

* What are the unique wind speed values?
* How many times was the weather clear?
* How many records have a wind speed of exactly 4 km/h?
* Are there any missing values?
* What is the average visibility?
* What is the mean of each numeric column for every weather condition?
* What are the minimum and maximum values for each weather condition?
* How can multiple filtering conditions be combined using logical operators?

## Repository Structure

```text
├── Weather_Dataset.ipynb      # Jupyter Notebook containing the analysis
├── 1. Weather Data.csv        # Dataset
└── README.md
```

## Getting Started

1. Clone the repository:

```bash
git clone https://github.com/your-username/your-repository.git
```

2. Install the required libraries:

```bash
pip install pandas numpy
```

3. Open the notebook:

```bash
jupyter notebook Weather_Dataset.ipynb
```

Run the notebook cells sequentially to reproduce the analysis.

## Learning Objectives

This project is intended for beginners learning data analysis with Pandas. It demonstrates how to:

* Read CSV files
* Explore datasets
* Filter and query data
* Use `groupby()`
* Perform statistical analysis
* Work with missing values
* Answer real-world questions using Python

## License

This project is available for educational and learning purposes.
