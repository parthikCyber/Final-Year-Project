![Python](https://img.shields.io/badge/Python-3.10-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-Web_App-000000?logo=flask&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?logo=scikitlearn&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-Data-150458?logo=pandas&logoColor=white)
![Accuracy](https://img.shields.io/badge/Accuracy-94.02%25-brightgreen)
![Dataset](https://img.shields.io/badge/Dataset-CSE--CIC--IDS2018-blue)
![Status](https://img.shields.io/badge/Status-Completed-success)

# ML-Based Intrusion Detection System for Network Traffic Classification

A Flask web application that uses supervised machine learning to classify network traffic as **Benign** or one of **13 attack classes**, trained on the CSE-CIC-IDS2018 dataset. Built as my Final Year Project for the Bachelor of Computer Science (Network Security) at INTI International University.

## Highlights

- Compares **Random Forest** and **Decision Tree** classifiers on the same test set
- Random Forest reached **94.02% accuracy** on 179,081 held-out records
- Role-based access control (Admin / Normal User) with Flask sessions
- Upload a CSV of network flows and get classification results with Chart.js visualizations
- Side-by-side model comparison dashboard
- Standalone rule-based **email phishing threat analysis** module

## Results

| Model | Accuracy | Precision | Recall | F1 Score |
| --- | --- | --- | --- | --- |
| Decision Tree | 92.60% | 92.36% | 92.60% | 92.42% |
| **Random Forest (selected)** | **94.02%** | **92.61%** | **94.02%** | **93.10%** |

Both models classified Bot, DDoS-HOIC, DDoS-LOIC-UDP, DoS-GoldenEye, DoS-Hulk and SSH-Bruteforce with perfect or near-perfect scores.

**Known limitations:** both models struggled with heavily under-represented classes. Infiltration recall was 16% (RF) and 22% (DT), and SQL Injection recall was 0% for both, caused by severe class imbalance in the dataset.

## Dataset and Preprocessing

- **Source:** [CSE-CIC-IDS2018](https://www.unb.ca/cic/datasets/ids-2018.html) (Canadian Institute for Cybersecurity)
- 100,000 rows randomly sampled from each of 10 daily capture files (`random_state=42`), merged into a 1,000,000-record dataset
- Cleaned, with labels encoded using `LabelEncoder`
- Feature selection guided by Random Forest feature importance. The top feature was `Init Fwd Win Byts`, followed by `Dst Port`.
- Trained models are saved with `joblib` and loaded at app start-up, so no retraining is needed

> The dataset is not included in this repository because of its size. Download it from the link above.

## Tech Stack

| Component | Technology |
| --- | --- |
| Language | Python 3.10 |
| Web framework | Flask |
| ML | scikit-learn |
| Data processing | pandas, NumPy |
| Model serialization | joblib |
| Visualization | Chart.js |
| User storage | JSON file (`users.json`) |

## Project Structure

> Adjust this to match your actual folders.

```
.
├── app.py                 # Flask application
├── models/                # Trained model files (.joblib) - see note below
├── templates/             # HTML templates
├── static/                # CSS, JS, images
├── notebooks/             # Training and evaluation notebook(s)
├── screenshots/           # UI screenshots
├── requirements.txt
└── README.md
```

## Getting Started

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>

# 2. Create a virtual environment (Python 3.10)
python -m venv venv
venv\Scripts\activate        # Windows
# source venv/bin/activate   # macOS / Linux

# 3. Install dependencies
pip install -r requirements.txt

# 4. Run the app
python app.py
```

Open **http://127.0.0.1:5000** in your browser.

### Trained models

If the `.joblib` files are not in `models/`, either download them from the [Releases](../../releases) page or retrain them using the notebook in `notebooks/`.

### Login

Create your own accounts in `users.json` (passwords should be hashed). No default credentials are shipped with this repository.

## Features

| Module | Description |
| --- | --- |
| Login and authentication | Session-based login with role-based access control |
| Dataset upload | Upload a CSV of network flows and choose Random Forest or Decision Tree |
| Detection results | Per-class counts, attack summary and Chart.js charts |
| Model comparison | Accuracy, precision, recall and F1 side by side |
| System workflow | Overview of the pipeline and tech stack |
| Email threat analysis | Rule-based scoring of email text for phishing indicators |

## Screenshots

<img width="846" height="665" alt="image" src="https://github.com/user-attachments/assets/e34f4c39-3857-4a0a-afa0-335e28bf6b39" />


## Future Improvements

- Apply SMOTE oversampling to improve recall on rare attack classes
- Reduce multicollinearity among Inter-Arrival Time features with PCA or feature pruning
- Replace the rule-based email module with a trained classifier on a labelled phishing dataset
- Replace `users.json` with a proper database and hashed credentials

## Author

**Parthikkumar Thirukumaran**
Network Security student, INTI International University
[LinkedIn](https://www.linkedin.com/in/parthikkumar-thirukumaran-057278260) | parthikthiru@gmail.com

## Acknowledgements

Supervisors Dr. Abdulnaser Hagar and Miss Sarasvathi Nagalingham, and the Canadian Institute for Cybersecurity for the CSE-CIC-IDS2018 dataset.

## License

For academic and educational purposes. Add a license (for example MIT) if you want others to reuse the code.
