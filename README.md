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

## Going further: a deep learning version
I also built a deep learning model that decides whether a comment is cyberbullying at all. It fine-tunes **BERT** and adds two extra signals from pre-trained transformer models: the comment's **sentiment** (RoBERTa) and its **strongest emotion** (DistilRoBERTa). It came with a Streamlit app where you type a comment and get a verdict.

## Files
| File | What's in it |
|---|---|
| `main_code.ipynb` | Data preparation and cleaning |
| `EDA of Cyberbullying Dataset.ipynb` | Exploring the data |
| `Multilable_Classification_Balanced_Data_1.ipynb` / `_2.ipynb` | Training and comparing models |
| `preprocess_data.csv`, `balanced_data_type1.csv`, `balanced_data_type2.csv` | Cleaned and balanced data |

## Tools
Python · pandas · scikit-learn · XGBoost · Jupyter · TensorFlow · Hugging Face Transformers (BERT) · Streamlit

## Data
M. Hamlett, G. Powell, Y. N. Silva, D. L. Hall. *A Labeled Dataset for Investigating Cyberbullying Content Patterns in Instagram.* ICWSM 2022.
