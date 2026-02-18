# 📊 Seaborn Project

This repository contains practice notebooks exploring **Seaborn**, a powerful Python library for statistical data visualization. The goal is to experiment with different plots, styles, and customization options to better understand how Seaborn can be used for **bivariate analysis, correlation, and advanced visualization techniques**.

---

## 📂 Project Structure
- **`seaborn_practice.ipynb`**  
  A Jupyter Notebook showcasing various Seaborn plots with practical examples of analyzing relationships between variables and customizing visualizations.

---

## 🚀 Features
- Introduction to Seaborn basics  
- Loading and exploring built-in Seaborn datasets (`tips`, `iris`, `flights`, etc.)  
- Visualization of categorical and numerical data  
- Customization of plots using:
  - **`hue`** – add a categorical dimension with color encoding  
  - **`size`** – represent magnitude or additional variables with marker size  
  - **`style`** – differentiate categories with marker styles  
  - **themes & palettes** – improve aesthetics and readability  
- Hands-on practice with datasets  
- Focus on **bivariate analysis and correlation**  

---

## 🛠️ Requirements
Make sure you have the following installed:

- Python 3.x  
- Jupyter Notebook  
- Libraries:
  - `seaborn`
  - `matplotlib`
  - `pandas`
  - `numpy`

Install dependencies with:

```bash
pip install seaborn matplotlib pandas numpy
```

---

## ▶️ Usage
1. Clone the repository:
   ```bash
   git clone https://github.com/mukulsarswat/seaborn_project.git
   ```
2. Navigate into the project folder:
   ```bash
   cd seaborn_project
   ```
3. Launch Jupyter Notebook:
   ```bash
   jupyter notebook
   ```
4. Open `seaborn_practice.ipynb` and run the cells to explore visualizations.

---

## 📊 Bivariate Analysis & Correlation

This notebook demonstrates how Seaborn can be used to explore relationships between two variables and uncover correlations in datasets. The following plots are included:

- **Bar Plots** – Compare categorical variables against numerical values to identify trends and differences.  
- **Line Plots** – Show how one variable changes with respect to another, useful for time series or continuous data.  
- **Scatter Plots** – Visualize the relationship between two continuous variables, often used to detect correlation patterns.  
- **Histograms (with hue/grouping)** – Compare distributions across categories to see how one variable influences another.  
- **Heatmaps** – Display correlation matrices to quickly identify strong positive or negative relationships between multiple variables.  
- **Pair Plots** – Provide a grid of scatter plots and histograms for multiple variables, making it easy to spot correlations and interactions.  

---

## 📈 Example Correlation Matrix

```python
import seaborn as sns
import matplotlib.pyplot as plt

# Load example dataset
df = sns.load_dataset("iris")

corr = df.corr()
sns.heatmap(corr, annot=True, cmap="coolwarm")
plt.show()
```

---

## 🎓 Learning Outcomes
By working through this notebook, you will learn:
- How to **load and explore Seaborn datasets** (`sns.load_dataset`)  
- How to use **hue, size, and style** parameters to add dimensions to plots  
- How to customize plots with **themes, palettes, and labels**  
- How to perform **bivariate analysis** to study relationships between variables  
- How to visualize **correlation matrices** and interpret them effectively  
