# Applied AI Solutions for Business and Technology

| | |
|---|---|
| **Student** | Karthik Ellini |
| **University** | Southwest Baptist University |
| **Course** | 2026 Fall Term Applied AI: Sol Bus & Tech (CIS-5523-HYB2C) |

---

## Reflection

I completed seven projects in this course, and each one taught me a different part of building an AI solution.

**What I learned**
- How a complete machine learning project fits together, from loading the data to tuning the final model.
- How to turn a business question into a model, such as "is this digit a 3?" or "is this SMS spam?".
- Which algorithm to choose: Linear and Random Forest regression, SVMs, Decision Trees, PCA and t-SNE, neural networks, and text models.
- How to judge a model by its metrics (RMSE, precision, recall, F1-score, ROC-AUC) and not by one number alone.

**Skills I built**
- Python programming, data preprocessing and feature engineering
- Training, cross-validation and hyperparameter tuning
- Data visualization and interpretation of results
- Explaining technical results clearly in writing

**Results I am proud of**
- **Housing price model:** the RMSE fell from $68,648 (Linear Regression) to $46,938 (Random Forest) and then to $42,107 after RandomizedSearchCV.
- **Digit-3 classifier:** about 95.8% accuracy and a ROC-AUC of 0.96, but recall of only about 65.5%. This showed me why accuracy alone can mislead.
- **Dimensionality reduction:** PCA cut the training time on MNIST from 3 min 48 s to about 41 s.
- **Digit recognition with Keras:** about 97.6% accuracy on the test set.
- **SMS spam detector:** about 98.2% accuracy on the test set.

**Key takeaways**
- A model that fits the training data perfectly is not necessarily good. My Decision Tree had a training RMSE of 0 but a cross-validated RMSE of about $66,367.
- Data preparation (scaling, cleaning, encoding, text preprocessing) has a big effect on results.
- Visualizing results helps me find mistakes that a single score hides.

## AI Statement

I used Generative AI tools (Gemini) as a learning aid and not to do the work for me.

**How I used AI**
- To understand the assignment instructions and the purpose of each block of code
- To get simple explanations of unfamiliar concepts such as perceptrons, PCA versus t-SNE, kernel SVMs and Bag-of-Words
- To find the causes of errors when my code failed, and to understand possible fixes
- To help organize my reflections while referring to my actual notebook results

**What I did myself**
- I trained the models, ran the code and wrote the analysis for each assignment.
- All accuracy values, RMSE scores and charts came from running Python, scikit-learn and TensorFlow. AI did not generate or invent any of them.
- I reviewed the code and the outputs, and I made sure I understood the methods and findings before I submitted each assignment.

## Projects Completed in This Course

| # | Chapter | Topic | What I did |
|---|---|---|---|
| 1 | Ch. 2 | End-to-End ML Project | Wrote a report on the California housing notebook. It covers EDA, geographic cluster features, and a comparison of Linear Regression, Decision Tree and Random Forest. I tuned the model with GridSearchCV and RandomizedSearchCV. |
| 2 | Ch. 3 | Classification | Built a binary digit-3 classifier on MNIST with an SGD classifier. I evaluated it with cross-validation, a confusion matrix, precision, recall, F1-score and ROC-AUC. |
| 3 | Ch. 5 | Support Vector Machines | Compared LinearSVC with an RBF kernel SVC on the Wine dataset. I used scaling pipelines and tuned `C` and `gamma`, and I compared actual and predicted classes in a chart. |
| 4 | Ch. 6 | Decision Trees | Studied how trees split data, how overfitting happens, and how they are used for email spam detection and customer churn prediction. |
| 5 | Ch. 8 | Dimensionality Reduction | Applied PCA and t-SNE to MNIST and measured the effect on training time and on how well the classes separate visually. |
| 6 | Ch. 10 | Artificial Neural Networks | Built a Keras Sequential network for digit recognition and wrote about perceptrons, the drawbacks of ANNs and their business uses. |
| 7 | Ch. 16 | Natural Language Processing | Built an SMS spam detector using preprocessing, tokenization, Bag-of-Words (`CountVectorizer`) and a TensorFlow neural network. |

## Technologies and Tools Used

- Python
- Google Colab
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- TensorFlow / Keras
- Natural Language Processing techniques
- GitHub

## Link to Project Notebooks and Documents

All my completed work, including the Project 1 report and the six project notebooks, is organized in my Google Drive portfolio folder.

[**View My Applied AI Portfolio – Google Drive**](https://drive.google.com/drive/folders/1zI-KMmSbcsapVIIBS-zH_l-Ij-2O1urC?usp=sharing)

---

## Conclusion

- This course gave me hands-on experience of how machine learning is applied to business and technology problems.
- Each project built on the previous one, and together they gave me a solid foundation in AI.
- I can now choose a suitable model, evaluate it properly and explain the results.
- I plan to use these skills in future projects and in real-world data and AI work.

**Thank you for visiting my Applied AI Learning Portfolio!**
