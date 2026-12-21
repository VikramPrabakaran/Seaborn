**Seaborn**

A Jupyter notebook where I practise statistical data visualization with Seaborn, the Python library built on top of Matplotlib and tightly connected to Pandas data frames.

Notebook: Seaborn.ipynb

What is Seaborn?

Seaborn makes it easy to draw clear, good-looking statistical charts from a Pandas DataFrame with very little code. It has attractive default styles and colour palettes, and it works together with Matplotlib.

Topics covered
Loading Seaborn's built-in sample datasets with sns.load_dataset()
Styles, themes and colour palettes
Distribution plots: histograms and KDE plots
Relationship plots: scatter plots and line plots
Categorical plots: bar, count, box and violin plots
Heatmaps and correlation matrices
Pair plots for comparing many columns at once
Requirements
Python 3.10 or newer
seaborn
pandas
matplotlib
Jupyter (or the Jupyter extension in VS Code)
How to run
Clone the repo:
bash
git clone https://github.com/VikramPrabakaran/Seaborn.git
cd Seaborn
Create and activate a virtual environment (macOS / Linux):
bash
python3 -m venv .venv
source .venv/bin/activate
Install the libraries:
bash
pip install seaborn pandas matplotlib notebook ipykernel
Open the notebook, either way:
VS Code: open Seaborn.ipynb, click Select Kernel (top right) and choose the .venv Python.
Browser: run jupyter notebook and open Seaborn.ipynb.
Click Run All to see every chart.

The first time you load a sample dataset, Seaborn downloads it, so you need an internet connection.

Quick example
python
import seaborn as sns
import matplotlib.pyplot as plt

df = sns.load_dataset("tips")
sns.scatterplot(data=df, x="total_bill", y="tip", hue="day")
plt.show()
Project structure
Seaborn/
├── Seaborn.ipynb   # all the code and charts
└── README.md       # this file
Related repositories
Matplotlib: Matplotlib practice notebook
Python-Projects: Python programs and small projects
Author

Vikram Prabakaran GitHub: VikramPrabakaran
