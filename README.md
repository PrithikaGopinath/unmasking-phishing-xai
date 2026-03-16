# 🛡️ UNMASKING PHISHING: AN EXPLAINABLE AI APPROACH TO DETECT AND EDUCATE NON-TECHNICAL USERS 

## 📌 Overview
This project combines machine learning-based phishing detection with 
Explainable AI techniques (SHAP and LIME) to classify emails as 
phishing or legitimate — and explain why. Unlike existing tools that 
treat detection as the endpoint, this system is designed to transfer 
phishing literacy directly to the user, empowering them to recognise 
threats even when automated filters fail.


---

## 🎯 Problem Statement
Phishing and social engineering attacks manipulate victims through 
fear, urgency, and trust — causing serious financial and psychological 
harm. While major platforms like Gmail and Microsoft deploy AI-based 
filters, these systems inevitably fail. Students and lay users are 
particularly vulnerable due to their inexperience in recognising threats.

---

## 💡 Solution
A dual, human-centric system that:
- **Detects** phishing emails using Machine Learning
- **Explains** why an email is suspicious using SHAP and LIME
- **Educates** non-technical users about phishing patterns
- **Empowers** users to protect themselves even when AI fails

---

## 🗂️ Dataset
- **Source:** Kaggle Phishing Email Dataset
- **Size:** 82,486 emails
- **Classes:** 42,891 phishing | 39,595 legitimate
- **Features:** Text content extracted via TF-IDF (5,000 words)

---

## ⚙️ Methodology
1. Load and explore dataset
2. Clean text — remove URLs, HTML tags, stopwords
3. Feature extraction using TF-IDF
4. Train Logistic Regression model (80/20 split)
5. Evaluate using accuracy, precision, recall, confusion matrix
6. Apply SHAP and LIME for human-readable explanations

---

## 📊 Results
| Metric | Score |
|--------|-------|
| Accuracy | 98% |
| Precision | 98% |
| Recall | 98% |
| F1-Score | 98% |
| Test Samples | 16,498 |

Only 321 misclassifications out of 16,498 emails!

---

## 🔍 Explainability
### SHAP — Global Explanation
Shows which words matter most across ALL emails. Top phishing 
indicators identified: **account, bank, money, click, http, 
verify, suspended**

### LIME — Local Explanation
Explains why ONE specific email was flagged. Green bars = pushed 
towards phishing, Red bars = pushed away. Tested on a custom 
phishing email with 97% confidence detection.

---

## 🛠️ Tools & Technologies
- Python
- Scikit-learn
- SHAP
- LIME
- Pandas
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## 🔮 Future Work
- Conduct user study to evaluate whether explanations improve 
phishing literacy
- Test on real-world and multilingual datasets
- Explore deep learning models (BERT) for improved accuracy
- Build a real-time browser extension

---

## 📚 References
- Kaggle Phishing Email Dataset
- SHAP: SHapley Additive exPlanations
- LIME: Local Interpretable Model-agnostic Explanations
