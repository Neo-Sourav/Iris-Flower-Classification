# Iris Flower Classification

## 📌 Project Overview
This project is an end-to-end machine learning pipeline that classifies Iris flowers into three species (*Setosa*, *Versicolor*, and *Virginica*) based on their
sepal and petal measurements. It demonstrates Exploratory Data Analysis (EDA), data visualization, and the training of multiple machine learning classifiers to 
determine the most accurate and robust model.

## 🛠️ Tech Stack
*   **Language:** Python
*   **Environment:** Jupyter Notebook / Google Colab
*   **Libraries:** `pandas`, `numpy`, `scikit-learn`, `matplotlib`, `seaborn`

---

## 🚀 How to Run This Project

You can run this notebook entirely in your browser using Google Colab, or you can set up a local Python environment on your own computer using Jupyter Notebook.

### Option 1: Run in the Cloud (Easiest)
You do not need to install Python or any libraries to run this project in the cloud.
1. Open [Google Colab](https://colab.research.google.com/).
2. Select the **GitHub** tab.
3. Paste the URL() of this repository and open the **Iris_Flower_Classification.ipynb** notebook.
4. Go to **Runtime > Run all** in the top menu bar to execute the code.

### Option 2: Run Locally (Using venv and Jupyter Notebook)
To run this project on your local machine without causing dependency conflicts, it is best practice to use a Python virtual environment (`venv`).

**Prerequisite: Get Jupyter Notebook**
If you do not already have Jupyter installed, you can use one of these two methods:
* **Method 1 (Anaconda - Recommended for beginners):** Download and install the [Anaconda Distribution](https://www.anaconda.com/download). It automatically installs Python,
  Jupyter Notebook, and all the required data science libraries (`pandas`, `scikit-learn`, etc.) in one go.
* **Method 2 (Using pip):** If you already have Python installed, you can download and install Jupyter via your terminal/command prompt:
  pip install notebook

**Step 1: Clone the repository**
Download the project files to your computer:
git clone https://github.com/Neo-Sourav/Iris-Flower-Classification.git
cd Iris-Flower-Classification

**Step 2: Create a virtual environment**
Create an isolated Python environment named venv inside the project folder:
# On Windows, macOS, and Linux
python -m venv venv

**Step 3: Activate the virtual environment**
# On Windows:
venv\Scripts\activate

# On macOS and Linux:
source venv/bin/activate

(You should now see (venv) appear at the beginning of your terminal prompt.)

**Step 4: Install required libraries**
install Jupyter Notebook and the data science libraries:
pip install jupyter pandas numpy scikit-learn matplotlib seaborn

**Step 5: Launch Jupyter Notebook**
Start the Jupyter server:
jupyter notebook
This will automatically open a tab in your web browser. Click on Iris_Flower_Classification.ipynb to open the notebook, then click Cell > Run All to execute the project.

**Step 6: Deactivate the environment**
When you are finished working, you can safely shut down the Jupyter server (press Ctrl+C in the terminal) and deactivate the virtual environment:
deactivate
