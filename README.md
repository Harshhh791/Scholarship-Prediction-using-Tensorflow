# Scholarship prediction with TensorFlow

A Flask prototype combines two workflows. Students can enter an academic and financial profile to get a model prediction, or browse scholarship listings collected separately with Selenium and stored in Cloud Firestore.

[Prediction form](templates/prediction.html) · [Flask application](app.py) · [Training notebooks](Models/) · [Listing collector](scraper.py)

## How the application works

```mermaid
flowchart TD
  A[Student form] --> B[Encode and scale inputs]
  B --> C[TensorFlow inference]
  C --> D[Decode predicted class]
  D --> E[Prediction page]
  F[Selenium collector] --> G[(Cloud Firestore)]
  G --> H[Scholarship listings page]
```

**Prediction.** The Flask route `POST /predict` converts numeric fields such as GPA, school percentages and family income, encodes categorical features and applies the stored scaler. The Keras model returns class scores. The application selects the highest score and decodes its label.

**Listings.** The collector writes scholarship records to the Firestore collection `scholarship`. The route `/scholarships.html` reads that collection. The prediction endpoint uses the trained model independently of these listings.

## Explore the model

| File | Purpose |
| --- | --- |
| [Model notebook](Models/Model.ipynb) and [second notebook](Models/My_Model.ipynb) | Training experiments |
| [Training data](Models/Data.csv) | Input for model development |
| `my_model.h5` | TensorFlow model used by the prediction endpoint |
| `scaler_tensorflow.pkl` and `label_encoder.pkl` | Input scaling and class decoding |
| `model.pkl` | Additional artifact loaded at startup |

## Local setup

This version contains machine-specific Windows paths. Configure them before running the app.

```bash
git clone https://github.com/Harshhh791/Scholarship-Prediction-using-Tensorflow.git
cd Scholarship-Prediction-using-Tensorflow
python -m venv .venv
source .venv/bin/activate
python -m pip install flask tensorflow pandas numpy joblib scikit-learn imbalanced-learn firebase-admin
```

In Windows PowerShell use `.venv\Scripts\Activate.ps1` for activation. Dependencies are unpinned. Serialized models may require the library versions used during training.

1. In your local copy of [app.py](app.py), set the model, scaler and encoder paths to the corresponding files in the repository. Only load trusted artifacts.
2. Configure a development Firebase project with Firestore. Point `FIREBASE_CONFIG_PATH` to a service account file **outside the repository**. The app initializes Firebase at startup.
3. For a loopback-only development server, run `python -m flask --app app run --host 127.0.0.1`. Open the [prediction page](http://127.0.0.1:5000/prediction.html) and try a synthetic student record.
4. To explore listing collection separately, install `selenium` and `schedule`, configure the local credential and browser driver paths in [scraper.py](scraper.py), and use a trusted driver compatible with your browser. Review the target site's access rules before running the scheduled collector.

## Limitations

The predicted label is an experimental estimate. Scholarship providers determine eligibility. The repository does not establish fairness across groups or real-world decision accuracy. Before deployment, validate the model against current eligibility criteria and evaluate error rates across relevant groups.

**Author** [Harsh Jethwa](https://github.com/Harshhh791) · Narsee Monjee College of Commerce and Economics
