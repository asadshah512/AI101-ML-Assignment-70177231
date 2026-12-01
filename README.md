# AI-101 Machine Learning Assignment — Three Data Modalities

| Field | Details |
| :--- | :--- |
| **Student Name** | Asad Hussain Shah |
| **Roll Number** | 70177231 |
| **Section** | C |
| **Course** | Introduction to Artificial Intelligence (AI-101), Fall 2026 |
| **Instructor** | Dr. Muhammad Awais, AI Architect (Department of Intelligent Systems, The University of Lahore) |
| **Repository** | https://github.com/asadshah512/AI101-ML-Assignment-70177231 |

## Graded Tasks Attempted (One per Pool)

| Pool | Task ID | Task Title | Dataset | Notebook | Report PDF |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Pool A (Numerical)** | `A2` | Predicting Concrete Compressive Strength | UCI Concrete Compressive Strength (ID 165) | [A2_notebook.ipynb](A2_Concrete_Strength/A2_notebook.ipynb) | [70177231_A2_Report.pdf](A2_Concrete_Strength/report/70177231_A2_Report.pdf) |
| **Pool B (Mixed)** | `B3` | Predicting Star Ratings of E-Commerce Clothing Reviews | Women's E-Commerce Clothing Reviews | [B3_notebook.ipynb](B3_Clothing_Review_Ratings/B3_notebook.ipynb) | [70177231_B3_Report.pdf](B3_Clothing_Review_Ratings/report/70177231_B3_Report.pdf) |
| **Pool C (Seq2Seq)** | `C1` | English-to-Urdu Neural Machine Translation | OPUS-100 (`en-ur`) | [C1_notebook.ipynb](C1_English_Urdu_Translation/C1_notebook.ipynb) | [70177231_C1_Report.pdf](C1_English_Urdu_Translation/report/70177231_C1_Report.pdf) |

## How to Run

1. Create and activate a Python 3.11 environment and install dependencies:
   ```bash
   conda create -n ai-lab python=3.11 -y
   conda activate ai-lab
   pip install -r requirements.txt
   ```
2. Follow each task folder's `data/README.md` if local files are not already cached (notebooks automatically load from `data/` or download from the official public sources).
3. Run each Jupyter notebook from top to bottom (`jupyter nbconvert --to notebook --execute --inplace <notebook>.ipynb`).
