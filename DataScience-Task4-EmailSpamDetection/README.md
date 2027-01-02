# Task 4: Email Spam Detection with Machine Learning
 
A Natural Language Processing (NLP) binary classifier that separates **spam** from legitimate (**ham**) messages.
 
Completed as part of the **Oasis Infobyte Data Science Internship**.
 
## Dataset
 
[SMS Spam Collection](https://archive.ics.uci.edu/dataset/228/sms+spam+collection) (UCI Machine Learning Repository, also available on Kaggle as `spam.csv`).
 
| | Messages | Share |
|---|---|---|
| Ham | 4,516 | 87.37% |
| Spam | 653 | 12.63% |
| **Total** | **5,169** | 100% |
 
Counts are after removing 403 duplicates from the original 5,572 rows. The dataset contains SMS messages rather than emails.
 
## Tech Stack
 
Python, pandas, scikit-learn, NLTK, Matplotlib, WordCloud, Jupyter Notebook
 
## Workflow
 
1. Data loading and duplicate removal
2. Class distribution check
3. Text preprocessing: lowercase, punctuation removal, stopword removal, stemming
4. Stratified 80/20 train/test split
5. TF-IDF feature extraction, fitted on training data only
6. Model training: Multinomial Naive Bayes, Logistic Regression, Linear SVM
7. Evaluation: accuracy, precision, recall, F1-score, confusion matrices, 5-fold cross-validation
8. Word clouds for spam and ham
 
## Results (test set)
 
| Model | Accuracy | Precision | Recall | F1-score |
|---|---|---|---|---|
| **Linear SVM** | **98.4%** | 96.0% | **90.8%** | **0.933** |
| Logistic Regression | 97.4% | 88.8% | 90.8% | 0.898 |
| Multinomial Naive Bayes | 96.3% | **98.9%** | 71.8% | 0.832 |
 
Precision, recall and F1-score refer to the spam class.
 
**Linear SVM** gave the best balance between catching spam and protecting genuine messages.
 
## Why Recall Matters
 
Recall is the share of actual spam that the model catches. Low recall lets spam, including scams and phishing links, reach the inbox. Precision matters too, because a genuine message marked as spam may never be seen.
 
## How to Run
 
1. Install the libraries:
 
   ```bash
   pip install pandas scikit-learn nltk matplotlib wordcloud notebook
   ```
 
2. Keep `spam.csv` in the same folder as the notebook.
3. Open and run all cells:
 
   ```bash
   jupyter notebook Email Spam Detection.ipynb
   ```
 
## Project Files
 
| File | Description |
|---|---|
| `Email Spam Detection.ipynb` | Commented notebook with code, outputs and discussion |
| `spam.csv` | Dataset |
| `README.md` | Project overview |
 
## Limitations and Future Work
 
- The data is an older SMS collection, so it may miss modern phishing styles.
- Next steps: train on an email dataset, tune hyperparameters and try bigrams.
