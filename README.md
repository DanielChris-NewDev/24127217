# Data Preprocessing Project
- **Name:** Hồ Gia Phúc
- **Student ID:** 24127217

## 1. Project Description
This project explores tabular and text datasets using Python, focusing on statistical analysis, data visualization, and exploratory data analysis (EDA).

## 2. Datasets

**Adult Census Income**
- Source: [UCI Repository](https://archive.ics.uci.edu/dataset/2/adult)
- 48,842 instances, 14 input features.
- Used for tabular EDA.

**IMDb Movie Reviews**
- Source: [Kaggle](https://www.kaggle.com/datasets/lakshmi25npathi/imdb-dataset-of-50k-movie-reviews)
- 50,000 movie reviews.
- Used for text EDA and Zipf analysis.

Raw datasets are not stored in this repository.

## 3. Installation

Clone the repository:

```bash
git clone https://github.com/DanielChris-NewDev/data-preprocessing.git
cd data-preprocessing
```

Create and activate a virtual environment:

```bash
python -m venv .venv
.venv\Scripts\activate
```

Install dependencies:
```bash
pip install -r requirements.txt
```

## 4. Run Notebooks

```bash
jupyter notebook
```
Open the notebooks in the `book/` directory.

## 5. Build Book

```bash
pip install jupyter-book
jupyter-book build book/
```
## 6. References
- [Adult Dataset](https://archive.ics.uci.edu/dataset/2/adult)
- [IMDb Dataset](https://www.kaggle.com/datasets/lakshmi25npathi/imdb-dataset-of-50k-movie-reviews)
- [Jupyter Book Documentation](https://jupyterbook.org/)