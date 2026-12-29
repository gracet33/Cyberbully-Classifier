# Cyberbullying Type Classifier

**Most cyberbullying studies only ask "is this comment bullying?" This project asks "what kind of bullying is it?"**  
A multi-label text classifier that sorts Instagram comments into 7 cyberbullying types. One comment can belong to several types at once.

## The 7 types
Sexual (type 1) · Sexual (type 2) · Physical appearance · Race · Intellectual · Religious · General hate

## How it works
1. **Explore:** find the words and phrases most linked to each type ([`EDA of Cyberbullying Dataset.ipynb`](EDA%20of%20Cyberbullying%20Dataset.ipynb))
2. **Clean the text:** remove duplicates and empty comments, then expand slang, emoticons and contractions using the lookup lists in [`slangs/`](slangs), [`emoticons/`](emoticons) and [`appos/`](appos)
3. **Turn text into features:** TF-IDF
4. **Balance the classes:** two balanced versions of the data
5. **Train and compare:** each model wrapped as a multi-output classifier, one prediction per type

## Results

Exact-match accuracy means **all 7 labels** for a comment were right, a strict measure.

| Model | Balanced data 1 | Balanced data 2 |
|---|---|---|
| Logistic regression | 75.7% | 55.9% |
| Naive Bayes | 70.2% | 53.6% |
| k-nearest neighbours | 78.0% | 67.7% |
| **SVM** | **78.3%** | 76.1% |
| **XGBoost** | – | **77.3%** |

Best Hamming loss (share of individual labels wrong): **0.05**. Models were also checked with precision, recall, F1-score, specificity and confusion matrices.

## Going further: deep learning (my Master's research)
My research project asked a yes/no question instead: **is this Instagram comment cyberbullying?** I compared SVM, LightGBM and a fine-tuned **BERT** model, each in three versions: the text alone, text plus the comment's **sentiment** (RoBERTa), and text plus sentiment and its strongest **emotion** (DistilRoBERTa).

| Model | Accuracy | F1 | Precision | Recall |
|---|---|---|---|---|
| SVM, text + sentiment + emotion | 88% | 0.75 | 0.81 | 0.70 |
| LightGBM, text + sentiment + emotion | 88% | 0.75 | 0.76 | 0.74 |
| **BERT, text + sentiment** | **90%** | **0.78** | 0.75 | **0.82** |

- **BERT did best**, even on a fairly small dataset, catching 82% of bullying comments.
- **Adding sentiment helped every model.** Adding emotion helped SVM and LightGBM, but made BERT flag too many harmless comments (recall up, precision down).
- **Tested on fresh data:** I scraped recent comments from 31 Instagram accounts, hand-labelled a sample, and the model scored 85% accuracy on it.
- Instagram-specific clean-up: kept @mentions as a special token, turned emojis into words and handled Instagram hashtags and slang.
- Built a Streamlit app where you type a comment and get a verdict.

## Files
| File | What's in it |
|---|---|
| `main_code.ipynb` | Data preparation and cleaning |
| `EDA of Cyberbullying Dataset.ipynb` | Exploring the data |
| `Multilable_Classification_Balanced_Data_1.ipynb` / `_2.ipynb` | Training and comparing models |
| `preprocess_data.csv`, `balanced_data_type1.csv`, `balanced_data_type2.csv` | Cleaned and balanced data |

## Tools
Python · pandas · scikit-learn · XGBoost · Jupyter · TensorFlow · Hugging Face Transformers (BERT) · LightGBM · Streamlit

## Data
M. Hamlett, G. Powell, Y. N. Silva, D. L. Hall. *A Labeled Dataset for Investigating Cyberbullying Content Patterns in Instagram.* ICWSM 2022.
