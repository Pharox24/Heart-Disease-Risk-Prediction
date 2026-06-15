# Defense Study Notes — Heart Disease Risk Prediction

These are your talking points and likely questions for the oral defense (worth 50%).
Read them until you can say them in your own words. Don't memorise word-for-word — examiners
can tell. Understand the *why* behind each answer.

---

## 0. The 30-second summary (say this if asked "explain your project")

> "I built a data-mining project that predicts whether a patient has heart disease, using the
> UCI Cleveland dataset of 303 patients. We cleaned the data — filled missing values, capped
> outliers, encoded the categories and scaled the numbers — then trained four classifiers:
> Decision Tree, KNN, SVM and Random Forest. We evaluated them with accuracy, precision, recall
> and F1-score. The SVM was best with about 92% accuracy. Finally I found the five most
> important features, which were the number of blocked vessels, maximum heart rate, the
> thalassemia result, ST depression and cholesterol — all medically sensible."

---

## 1. Numbers to memorise (your cheat sheet)

| Thing | Value |
|-------|-------|
| Patients (rows) | 303 |
| Features (before encoding) | 13 + target |
| Missing values | 6 (4 in `ca`, 2 in `thal`) |
| Train / Test split | 80% / 20% → 242 / 61 patients |
| Columns after one-hot encoding | 23 |
| Best KNN value of k | 19 |
| **Best model** | **SVM** |
| SVM scores | Accuracy 0.918, Precision 0.897, Recall 0.929, F1 0.912 |
| Top-5 features | ca, thalach, thal_3.0, oldpeak, chol |

---

## 2. Likely questions and good answers

### Preprocessing

**Q: Why did you fill missing values instead of deleting those rows?**
A: Only 6 of 303 values were missing. Deleting whole patients would throw away useful
information from their other 13 columns. Filling them in (imputation) keeps all the data.

**Q: Why median for `ca` but mode for `thal`?**
A: `ca` is a number (count of vessels 0–3), so the median is a sensible "typical" value that
isn't pulled by extremes. `thal` is a category (normal / fixed defect / reversible defect), and
you can't take a median of categories, so we use the most common value (mode).

**Q: What is an outlier and how did you handle them?**
A: An outlier is a value far from the rest. We used the IQR rule: anything below Q1 − 1.5×IQR
or above Q3 + 1.5×IQR is an outlier. Instead of deleting those patients, we *capped* (clipped)
the value to the boundary, so we keep the patient but stop extreme values distorting the model.

**Q: Why one-hot encoding and not just leaving the numbers?**
A: Columns like `cp` (chest-pain type) use 1,2,3,4 only as labels. If we left them as numbers,
the model would think type 4 is "greater" than type 1, which is meaningless. One-hot encoding
makes a separate 0/1 column for each category, removing that false order.

**Q: Why standardise the features?**
A: Features are on very different scales — cholesterol is ~200, oldpeak is ~1. KNN and SVM
measure distances between patients, so a big-scale feature would dominate. Standardising makes
every feature have mean 0 and standard deviation 1, so they're treated fairly.

**Q: You said you avoided "data leakage" — what does that mean?**
A: Data leakage is when information from the test set sneaks into training. We fitted the scaler
*only* on the training data, then applied it to the test data. If we had calculated the scaling
using the test data too, the model would have indirectly "seen" the test set, giving us an
unfairly good score.

### Models

**Q: How does each model work (in one line)?**
- Decision Tree: a flowchart of yes/no questions about the features.
- KNN: classify a patient by the majority vote of its *k* most similar patients.
- SVM: draw the boundary that separates the two classes with the widest gap (RBF kernel allows
  a curved boundary).
- Random Forest: build 100 decision trees and let them vote — more stable than one tree.

**Q: How did you choose k = 19 for KNN?**
A: We didn't guess. We tried every k from 1 to 20 and used 5-fold cross-validation to measure
each one, then kept the k with the best score, which was 19.

**Q: What is cross-validation?**
A: It splits the training data into 5 parts, trains on 4 and tests on the 1 left out, and rotates
through all 5. Averaging the results gives a more reliable estimate than a single split.

**Q: Why does the single Decision Tree perform worst?**
A: A single tree easily *overfits* — it memorises the training data, including its noise, so it
does worse on new patients. Random Forest fixes this by averaging many trees.

### Evaluation

**Q: What is the difference between precision and recall?**
A: Precision = of the patients we *predicted* sick, how many really are. Recall = of the
patients who really *are* sick, how many we caught. In medicine recall matters most, because
missing a sick patient (a false negative) is the most dangerous mistake.

**Q: What is F1-score?**
A: A single number that balances precision and recall (their harmonic mean). It's high only when
*both* are high, so it's a fair overall summary.

**Q: How do you read a confusion matrix?**
A: It's a 2×2 table. The diagonal is correct predictions. The off-diagonal is mistakes. The
bottom-left cell (truly sick but predicted healthy) is the costly one we want small.

**Q: Why is accuracy an acceptable metric here?**
A: Because the classes are fairly balanced (≈54% vs 46%). If one class were rare, accuracy could
be misleading and we'd rely more on F1 and recall.

### Results & features

**Q: Why did SVM win?**
A: With scaled features and the RBF kernel, the SVM found a clear margin between the two classes.
It scored highest on every metric, including 0.929 recall, so it caught the most sick patients.

**Q: What are the top features and do they make sense?**
A: ca (blocked major vessels), thalach (max heart rate), thal_3.0 (normal thalassemia result),
oldpeak (ST depression during exercise) and chol (cholesterol). They all match real medical
knowledge about heart disease, which gives us confidence the model learned real patterns.

**Q: Why is `thal_3.0` a separate column?**
A: It's one of the one-hot columns. It equals 1 when the thalassemia test is "normal". A normal
result strongly suggests the patient does NOT have disease, so it's very informative.

### Wrap-up / critical questions

**Q: What are the limitations of your project?**
A: The dataset is small (303 patients) from one hospital, so results may not generalise to other
populations. We used a binary target instead of full severity. We could also tune the models'
hyper-parameters more.

**Q: How would you improve it?**
A: Tune hyper-parameters with grid search, try the multi-class severity target, test on the other
UCI heart datasets (Hungarian, Switzerland), and possibly try more models like Logistic Regression
or gradient boosting.

**Q: Why binary instead of multi-class (0–4)?**
A: The assignment allowed it. Binary (disease / no disease) is the most clinically useful question,
gives cleaner and more reliable metrics on a small dataset, and is easier to interpret.

---

## 3. If you get stuck

If you don't know an answer, stay calm and reason out loud from basics — e.g. "Recall is about how
many sick patients we caught, so in a hospital that's the metric we'd care about most." Examiners
reward understanding and honest reasoning over a memorised script.
