<div align="center">

❄️ &nbsp; · &nbsp; ❅ &nbsp; · &nbsp; ❆ &nbsp; · &nbsp; ❄️ &nbsp; · &nbsp; ❅ &nbsp; · &nbsp; ❆ &nbsp; · &nbsp; ❄️

![CyberShield AI: machine learning DDoS detection](assets/banner.svg)

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-Random%20Forest-F7931E?logo=scikitlearn&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-Dashboard-FF4B4B?logo=streamlit&logoColor=white)
![Dataset](https://img.shields.io/badge/Dataset-CIC--IDS2017-555)

❄️ &nbsp; · &nbsp; ❅ &nbsp; · &nbsp; ❆ &nbsp; · &nbsp; ❄️ &nbsp; · &nbsp; ❅ &nbsp; · &nbsp; ❆ &nbsp; · &nbsp; ❄️

</div>

## ❄️ What It Does

A DDoS attack floods a service with traffic until real users cannot reach it. CyberShield AI reads network flow records from a CSV file and labels each one **BENIGN** or **DDoS**.

![Upload, validate, predict, classify, report](assets/pipeline.svg)

| | |
|---|---|
| 🔍 **Detect** | Classify uploaded flows with confidence scores |
| ✅ **Verify** | Compare actual and predicted labels, with a confusion matrix and classification report |
| 🧠 **Understand** | See the 15 features the model relies on most |
| 📥 **Export** | Download detection reports |

<details>
<summary><b>❄️ Screenshots</b></summary>

### Dashboard
![Dashboard with dataset statistics and traffic distribution](assets/dashboard.png)

### Threat Detection
![CSV upload and prediction results](assets/threat-detection.png)
![Validation of detection results](assets/threat-detection1.png)


![Feature importance view](assets/model-insights.png)
![About page](assets/about.png)



</details>

<details>
<summary><b>❄️ Quick Start</b></summary>

You need Python 3.10+, pip and Git.

```bash
git clone https://github.com/21vicky/CyberShield-AI.git
cd CyberShield-AI
python -m venv venv
```

Activate the environment:

```powershell
# Windows PowerShell
.\venv\Scripts\Activate.ps1
```

```bash
# macOS / Linux
source venv/bin/activate
```

Install the dependencies:

```bash
pip install pandas numpy scikit-learn matplotlib seaborn streamlit joblib
```

Place your dataset at `data/network_traffic.csv`, then run:

```bash
python src/preprocess.py   # clean the data
python src/train.py        # train and save the model
streamlit run app.py       # open the dashboard
```

The trained model should be saved at `models/cybershield_model.joblib`.

</details>

<details>
<summary><b>❄️ How It Works</b></summary>

```mermaid
flowchart LR
    subgraph Training
        A[CIC-IDS2017 data] --> B[Clean and preprocess]
        B --> C[Train Random Forest]
        C --> D[(Saved model)]
    end
    subgraph Detection
        E[Upload CSV] --> F[Validate features]
        F --> G[Predict]
        G --> H[BENIGN or DDoS]
        H --> I[Report]
    end
    D --> G
```

Preprocessing handles missing values, infinite values, duplicate records and data type optimization.

</details>

## ❄️ Results

![99.99% accuracy on a random split, 178,465 training samples, 44,617 testing samples, 78 features](assets/stats.svg)

| Class | Meaning | Precision | Recall | F1-score |
|---|---|---:|---:|---:|
| BENIGN | Normal traffic | 99.98% | 100% | 99.99% |
| DDoS | Attack traffic | 100% | 99.99% | 99.99% |

> [!IMPORTANT]
> These scores come from a random train/test split of **one dataset**. They do not show how the model performs on independent network traffic. Testing on unseen captures is still required.

<details>
<summary><b>❄️ Project Structure</b></summary>

```text
CyberShield-AI/
├── app.py                  # Streamlit dashboard
├── assets/                 # Images and screenshots
├── data/
│   ├── network_traffic.csv
│   └── processed_traffic.csv
├── models/
│   └── cybershield_model.joblib
├── src/
│   ├── preprocess.py
│   └── train.py
├── .gitignore
└── README.md
```

</details>

<details>
<summary><b>❄️ Limitations</b></summary>

- Detects only two classes: BENIGN and DDoS.
- Needs CSV files with compatible network flow features.
- Processes up to 50,000 valid records per upload.
- Analyzes files offline and does not monitor live packets.
- Is not validated for production use.

</details>

<details>
<summary><b>❄️ Roadmap</b></summary>

- [ ] Test on independent traffic captures
- [ ] Add multi-class intrusion detection
- [ ] Add explanations for individual predictions
- [ ] Add live traffic monitoring and alerts
- [ ] Track model performance over time

</details>

<details>
<summary><b>❄️ Developer</b></summary>

**Vignesh U.** · [GitHub](https://github.com/21vicky) · [LinkedIn](https://linkedin.com/in/vignesh1121)

⭐ If you find this project useful, consider starring the repository.

</details>

<div align="center">

❄️ &nbsp; · &nbsp; ❅ &nbsp; · &nbsp; ❆ &nbsp; · &nbsp; ❄️ &nbsp; · &nbsp; ❅ &nbsp; · &nbsp; ❆ &nbsp; · &nbsp; ❄️

</div>
