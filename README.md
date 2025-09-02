# ⚽ Soccer Match Outcome Prediction – EPL 2021/22

## 📌 Overview
This project applies **machine learning** to predict the outcomes of English Premier League (EPL) matches using match statistics such as **venue, team rankings, attendance, and day of the week**.  
It explores how different **models, features, and train-test splits** affect prediction accuracy, and includes **interactive widgets** for experimentation.

The notebook is designed for **sports analytics enthusiasts, data science learners, and betting strategy researchers** who want to explore predictive modeling in football.

---

## 🎯 Objectives
- Build and evaluate multiple classification models for match outcome prediction.
- Compare model performance across different feature sets and data splits.
- Provide an **interactive environment** for testing model configurations.
- Demonstrate a reproducible workflow for sports analytics projects.

---

## 📂 Project Structure
```
soccer-match-prediction/
│
├── data/                # (Optional) Raw or processed datasets (if shareable)
├── notebooks/           # Jupyter/Colab notebooks
│   └── Project.ipynb
├── src/                 # Python scripts (if modularized)
├── README.md
├── requirements.txt     # Python dependencies
├── .gitignore
└── LICENSE
```

---

## 📊 Dataset
- **Source**: EPL 2021–2022 season data from:
  - [FBref](https://fbref.com/en/)
  - [football-data.co.uk](https://www.football-data.co.uk/)
- **Features Used**:
  - `Venue` (Home/Away)
  - `Rank Difference` (Home team rank – Away team rank)
  - `Attendance`
  - `Day of the Week`
- **Target Variable**: Match outcome (Win / Draw / Loss for the home team)

---

## 🛠️ Models Implemented
- **Random Forest Classifier**
- **Logistic Regression**
- **Support Vector Machines** (Linear, Polynomial, RBF kernels)
- **K-Nearest Neighbors**

---

## 📈 Methodology
1. **Data Preprocessing**:
   - Cleaning and encoding categorical variables.
   - Handling missing values.
2. **Feature Engineering**:
   - Creating rank difference.
   - Encoding day of the week.
3. **Model Training & Evaluation**:
   - Train-test split (configurable via widgets).
   - Accuracy score comparison.
4. **Interactive Exploration**:
   - ipywidgets for selecting:
     - Model type
     - Feature set
     - Train-test split ratio

---

## 🚀 How to Run

### **Option 1: Google Colab**
1. Open the notebook in Colab:
   ```
   [Open in Colab Badge here]
   ```
2. Upload the dataset (if not included).
3. Run all cells and interact with the widgets.

### **Option 2: Local Environment**
1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/soccer-match-prediction.git
   cd soccer-match-prediction
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Launch Jupyter Notebook:
   ```bash
   jupyter notebook notebooks/Project.ipynb
   ```

---

## 📦 Requirements
```
pandas
numpy
scikit-learn
matplotlib
ipywidgets
```

---

## 📊 Example Results
| Model                  | Feature Set         | Accuracy |
|------------------------|--------------------|----------|
| Random Forest          | All features       | 0.72     |
| Logistic Regression    | Rank diff + venue  | 0.68     |
| SVM (RBF)              | All features       | 0.70     |
| KNN (k=5)              | All features       | 0.66     |

*(Results will vary depending on train-test split and random seed)*

---

## 🔮 Future Improvements
- Incorporate player-level statistics.
- Add rolling averages for team form.
- Explore deep learning models.
- Integrate live data APIs for real-time predictions.

---

## 📜 License
This project is licensed under the **MIT License** – see the [LICENSE](LICENSE) file for details.

---

## 🙌 Acknowledgements
- [FBref](https://fbref.com/en/) for match statistics.
- [football-data.co.uk](https://www.football-data.co.uk/) for historical results.
- EPL fans and the open-source data science community.


