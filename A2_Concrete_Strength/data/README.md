# Task A2 Dataset: Concrete Compressive Strength

- **Dataset Name:** Concrete Compressive Strength (UCI ML Repository ID: 165)
- **Source URL:** https://archive.ics.uci.edu/dataset/165/concrete+compressive+strength
- **Citation:** I-Cheng Yeh, "Modeling of strength of high-performance concrete using artificial neural networks," *Cement and Concrete Research*, vol. 28, no. 12, pp. 1797–1808, 1998.
- **License:** CC BY 4.0

## How to Download

Option 1 (via `ucimlrepo` in Python — used in `A2_notebook.ipynb`):
```python
from ucimlrepo import fetch_ucirepo
concrete = fetch_ucirepo(id=165)
X = concrete.data.features
y = concrete.data.targets
```

Option 2 (direct UCI archive ZIP):
```bash
curl -L -o concrete_data.zip https://archive.ics.uci.edu/static/public/165/concrete+compressive+strength.zip
unzip concrete_data.zip -d data/
```
