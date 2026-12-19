<p align="center">
  <img src="assets/model-card.svg" width="100%" alt="Model card for rithick-jayaseelan, a Data and ML Engineer. Evaluation: satellite land-use classifier 93.5% test accuracy, CIFAR-10 classifier 87.6% test accuracy, person re-identification similarity 0.94 on a small check. Status: open to work in the UK."/>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/rithick-jayaseelan-477b77346"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="Connect on LinkedIn"/></a>
</p>

## Model details

| Property | Value |
|---|---|
| **Developed by** | Rithick Jayaseelan (Jay) |
| **Model type** | Data & ML Engineer |
| **Version** | `2027.05`, on completing the MSc in May 2027 |
| **Deployment region** | United Kingdom: Leicester, London, Birmingham, Nottingham or remote |
| **License** | Open to full-time roles |

## Intended use

**Primary uses**

- Turning messy data into clear insights with SQL, pandas and Power BI
- Building and evaluating machine-learning models, especially for computer vision
- Shipping models as tools people can use: Streamlit apps, ONNX models, Django web apps

**Best suited for:** Data Analyst · Data Scientist · ML / AI Engineer roles

**Out of scope:** guessing the answer before looking at the data.

## Training data

| Stage | Source | Period |
|---|---|---|
| Base model | B.Tech, Artificial Intelligence & Data Science, India | 2021–2025 |
| Fine-tuning | MSc Artificial Intelligence, University of Leicester | 2026–2027 |
| Field data | Project Intern (Power BI), WE & Data | 2023 |
| Field data | Machine Learning Intern, Corizo | 2025 |
| Supplementary | DeepLearning.AI & AWS (Data Engineering) · IBM (Data Fundamentals) · freeCodeCamp (Data Analysis with Python, ML with Python) · HackerRank (SQL, Python) | 2025 |

## Training procedure

| Stage | Tools |
|---|---|
| **Data** | Python · SQL · PostgreSQL · pandas · NumPy · Power BI |
| **Modelling** | PyTorch · TensorFlow · scikit-learn · OpenCV · ONNX · statsmodels |
| **Shipping** | Streamlit · Django · Docker · pytest · Git · AWS |

## Evaluation

Each result is measured in the linked repository, along with its method and caveats.

| Project | Task | Result | Stack |
|---|---|---|---|
| [Person Re-Identification](https://github.com/Rith-Jhay/Person-Re-Identification) | Recognise the same person across videos | 0.94 similarity with faces (small check, not a benchmark) | OpenCV · YOLOX · Streamlit |
| [Satellite Land-Use](https://github.com/Rith-Jhay/satellite-land-use-classification) | 10-class satellite image classification | **93.5%** test accuracy, beating an EfficientNet-B0 baseline (91.3%). Led a 5-person team. | PyTorch |
| [CIFAR-10 Classifier](https://github.com/Rith-Jhay/cifar10-image-classifier) | 10-class object recognition | **87.6%** test accuracy, exported to ONNX | PyTorch · ONNX · Streamlit |
| [Stock Forecast Lab](https://github.com/Rith-Jhay/stock-forecast-lab) | Share price forecasting | Every model backtested against past prices | statsmodels · Streamlit |
| [Clinic Appointment Scheduler](https://github.com/Rith-Jhay/Clinic-Appointment-Scheduler) | Booking web app | Private patient accounts and a staff schedule, containerised | Django · Docker |
| [Translate & Speak](https://github.com/Rith-Jhay/translate-and-speak) | Translation and speech | Many languages at once, read aloud, subtitle files | Streamlit · gTTS |
| NHS A&E Performance *(currently training)* | Analytics pipeline | Python ETL → PostgreSQL star schema → Power BI dashboard | Python · SQL · Power BI |

## Known limitations

- Production experience so far comes from two internships. Currently fine-tuning on real-world data.
- May spend longer than planned cleaning a dataset. The results are usually worth it.

## How to use

```python
from rithick import Engineer

jay = Engineer.from_pretrained("rith-jhay/2027.05")
jay.predict(your_data_problem)  # -> clean data, clear insights, working models
```

The fastest way to run this model is a message on [LinkedIn](https://www.linkedin.com/in/rithick-jayaseelan-477b77346).

## Citation

```bibtex
@misc{jayaseelan2027,
  author = {Jayaseelan, Rithick},
  title  = {Data and ML Engineer},
  year   = {2027},
  note   = {MSc Artificial Intelligence, University of Leicester},
  url    = {https://www.linkedin.com/in/rithick-jayaseelan-477b77346}
}
```
