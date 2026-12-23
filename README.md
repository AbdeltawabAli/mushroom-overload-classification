# Mushroom Overload Classification

Learning notebook that compares scikit-learn classifiers on a tabular mushroom dataset.

## How it works

1. Inspect the data and handle missing fields.
2. Encode and scale the selected features, then prepare training and test partitions.
3. Compare decision trees, random forests, and nearest neighbors with classification reports and confusion matrices.

## Run locally

**Stack:** Python, Jupyter Notebook. See [requirements.txt](requirements.txt) for the project libraries.

1. Open a local copy of the repository in a terminal.
2. Obtain authorized `mushroom_overload.csv` separately and replace the Kaggle data path with its local location.
3. Install the dependencies and start Jupyter:

   ```bash
   python -m pip install -r requirements.txt
   jupyter notebook classification-using-machine-learning.ipynb
   ```

4. Select the notebook you want to run, review any platform-specific paths or setup cells, then execute it from the top. Previously saved outputs are not required.

## Repository layout

- [`LICENSE`](LICENSE): License and its terms.
- [`classification-using-machine-learning.ipynb`](classification-using-machine-learning.ipynb): Project notebook.
- [`requirements.txt`](requirements.txt): Python dependencies.

## Scope

No dataset or results are bundled. The model is not a guide for deciding which mushrooms are safe to eat.

## Source and license

See the [project announcement](https://www.linkedin.com/posts/abdeltawab-ali-a66b56292_classification-using-machine-learning-activity-7236852189984391169-RRdC) and the related Kaggle notebook [Classification Using Machine Learning](https://www.kaggle.com/code/hossamfakher/classification-using-machine-learning) by Hossam Fakher, listed under Apache-2.0. [LICENSE](LICENSE) preserves the upstream terms for reused material. Saved outputs and environment metadata were removed from this copy.
