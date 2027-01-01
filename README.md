# Smart Adaptive Suspension

A random forest that picks a suspension mode (soft, medium or hard) from the pothole ahead and the vehicle's speed.

**Live app:** https://sid-smart-suspension.streamlit.app (after a quiet spell it may need a minute to wake up)

## Results

Tested on 330 samples held out from training (a 70/30 split). Overall accuracy is **91.5%** and macro F1 is **0.77**.

| Mode | Precision | Recall | F1 | Test samples |
|---|---|---|---|---|
| Soft | 0.94 | 0.98 | 0.96 | 251 |
| Hard | 0.87 | 0.84 | 0.85 | 55 |
| Medium | 0.69 | 0.38 | 0.49 | 24 |

Medium is the weak spot: there are few examples of it, and the model misses most of them.

![Confusion matrix](reports/images/confusion_matrix_full_70_30.png)

Full report: https://sidkatrunar-dot.github.io/suspension/

## Run the demo

Needs Python 3.11 or newer.

```
pip install -r requirements.txt
streamlit run app.py
```

Choose the road event, pothole depth and width, speed and severity, then press **Predict mode**.

## Files

| Path | What it is |
|---|---|
| `app.py` | Streamlit demo |
| `models/rf_best_mode_core.joblib` | Trained model. Needs scikit-learn 1.8.0 |
| `index.html` | Test report |
| `reports/` | Scores, example predictions and charts |

The training code and dataset are not in this repository.
