# Projet Scoring Crédit

Credit scoring project configured for Python Jupyter notebooks in VS Code.

## Project Structure

```text
Projet-scoring-credit/
├── .vscode/                        # VS Code Python & Jupyter settings/extensions
├── data/
│   ├── raw/                        # Raw datasets (ignored by git)
│   └── processed/                  # Cleaned/feature-engineered datasets (ignored by git)
├── notebooks/
│   └── credit_scoring_starter.ipynb
├── src/                            # Reusable Python modules (preprocessing, features, modeling)
├── requirements.txt                # Python & Jupyter dependencies
└── README.md
```

## Quick Start in VS Code (Local Machine)

1. **Clone the repository and open it in VS Code:**

   ```bash
   git clone https://github.com/colinglm/Projet-scoring-credit.git
   cd Projet-scoring-credit
   code .
   ```

2. **Install recommended VS Code extensions:**
   Accept the prompt to install **Python** (`ms-python.python`) and **Jupyter** (`ms-toolsai.jupyter`).

3. **Create the virtual environment and install dependencies:**

   **macOS / Linux:**
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   pip install --upgrade pip
   pip install -r requirements.txt
   python -m ipykernel install --user --name projet-scoring-credit --display-name "Python (Projet Scoring Credit)"
   ```

   **Windows (PowerShell):**
   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   python -m pip install --upgrade pip
   pip install -r requirements.txt
   python -m ipykernel install --user --name projet-scoring-credit --display-name "Python (Projet Scoring Credit)"
   ```

4. **Run the starter notebook:**
   - Open `notebooks/credit_scoring_starter.ipynb` in VS Code.
   - Click **Select Kernel** (top-right) → choose **Python Environments** → `.venv` (or **Jupyter Kernel** → `Python (Projet Scoring Credit)`).
   - Click **Run All** to verify all libraries and the sample credit scoring pipeline.
