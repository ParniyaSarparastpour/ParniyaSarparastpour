# Parnia Sarparastpour

**Computer Engineering Undergraduate | Machine Learning · Computer Vision · Data Science**

Islamic Azad University, Science and Research Branch, Tehran, Iran · GPA: **19.10/20**

I am a final-year Computer Engineering student interested in how machine learning models behave beyond their training environments. My work spans biometric verification, network intrusion detection, large-scale Persian text classification, and applied data mining. I focus on experimental design, generalization, reproducibility, and the engineering of data-driven systems. I am preparing for MSc study in Artificial Intelligence, Data Science, or Computer Engineering.

[Linkedin](https://www.linkedin.com/in/parnia-sarparastpour/) · [Academic portfolio & CV](https://drive.google.com/drive/folders/1LX0PWTrMJ5FsjW2mL8bkjoaHPMiyiiY6) · [Email](mailto:parniya.sarparastpour@gmail.com)

## Selected research and machine learning projects

### [Face Auth Liveness](https://github.com/ParniyaSarparastpour/face-auth-liveness)
*Individual bachelor's research project · Implemented research prototype · 2026*

- Built a browser-based 1:1 face verification pipeline with passive presentation attack detection and selectable audiovisual or hand-gesture challenges.
- Trained a 22-feature logistic regression baseline and integrated pretrained MiniFASNet-V2-SE using ONNX Runtime Web, with MediaPipe, Node.js and SQLite.
- Compared both passive models on 842 paired development frames: 123 incorrect predictions for the baseline versus 3 for the CNN. Person-held-out experiments exposed generalization limitations; these are not independent biometric accuracy estimates.
- Published research release v1.0.0 (82 automated checks); the documented later main revision includes 89 checks.

[Source & methodology](https://github.com/ParniyaSarparastpour/face-auth-liveness) · [Research release](https://github.com/ParniyaSarparastpour/face-auth-liveness/releases/tag/v1.0.0) · [Research documentation](https://drive.google.com/drive/folders/1wjR80jjEC6epUD8l24BFcG9ME0jgJTl3?usp=sharing)

### [ML-Based Network Intrusion Detection](https://github.com/ParniyaSarparastpour/ml-network-intrusion-detection)
*Completed collaborative academic research · 2026 · With Amirhossein Goudarzi*

- Compared eight model implementations and variants using four CSE-CIC-IDS2018-derived files containing 2.91 million original network-flow records.
- Contributed the from-scratch Python logistic regression implementation, leakage-aware preprocessing, reference and tree-model experiments, SHAP/permutation analysis, feature ablation and robustness evaluation.
- Controlled Python/C++ benchmarks produced identical predicted classes in ten paired comparisons. XGBoost achieved 99.9876% accuracy on the internal test split, but independent capture-day evaluation revealed severe generalization failures.

[Source & results](https://github.com/ParniyaSarparastpour/ml-network-intrusion-detection) · [Research release](https://github.com/ParniyaSarparastpour/ml-network-intrusion-detection/releases/tag/v1.0.0) · [Research documentation](https://drive.google.com/drive/folders/1FtRLVwI-84XurBJV0zcrs2DnmJt6amHr)

### [Large-Scale Persian Product Classification and Clustering](https://github.com/ParniyaSarparastpour/persian-product-classification-clustering)
*Completed machine learning capstone · Tehran Institute of Technology · 2026*

- Processed 521,406 Persian and mixed-language product records; modeled 602 training classes using training-only text transformations, imbalance handling, TF-IDF/SVD and Word2Vec/PCA.
- Evaluated nine classifier configurations. The best observed decision tree achieved 46.48% accuracy and 39.67% macro F1 on the grouped holdout; a stricter overlap-excluded subset was also reported.
- Investigated product groupings with MiniBatch K-Means and documented weak cluster separation, the generalization gap, and data redistribution constraints.

[Source, notebooks & results](https://github.com/ParniyaSarparastpour/persian-product-classification-clustering)

### [Applied Data Mining Coursework](https://github.com/ParniyaSarparastpour/data-mining-kaggle-coursework)
*Individual undergraduate coursework · 2026*

Four computational notebooks covering 9.63 million labeled and unlabeled competition records combined. The wider academic portfolio includes six additional studies on data engineering and pandas fundamentals.

| Applied project | Recorded local hold-out result |
| --- | --- |
| [Retail Return Risk](https://github.com/ParniyaSarparastpour/data-mining-kaggle-coursework/blob/main/notebooks/01_Retail_Return_Risk.ipynb) | Weighted linear SVM: ROC-AUC 0.5889; F1 0.5457 |
| [Horse Health Prediction](https://github.com/ParniyaSarparastpour/data-mining-kaggle-coursework/blob/main/notebooks/02_Horse_Health_Prediction.ipynb) | Group-aware tuned SVM: macro F1 0.6736 |
| [Time Series Forecasting](https://github.com/ParniyaSarparastpour/data-mining-kaggle-coursework/blob/main/notebooks/03_Time_Series_Forecasting.ipynb) | RMSLE 0.400694; 25.97% lower than the 21-day reference |
| [Song Recommender System](https://github.com/ParniyaSarparastpour/data-mining-kaggle-coursework/blob/main/notebooks/04_Song_Recommender_System.ipynb) | Regularized item mean: RMSE 1.705215; modest baseline improvement |

These are local coursework results, not competition leaderboard scores.

## Software engineering and design

- **[Hesab Assist](https://github.com/ParniyaSarparastpour/accounting-support-chatbot)** — Individual Persian RTL rule-based accounting support chatbot with modular JavaScript, local conversation persistence and 70/70 recorded passing cases in both local and CI runs (unit, browser regression and BDD). [Live demo](https://parniyasarparastpour.github.io/accounting-support-chatbot/) · [v1.0.0](https://github.com/ParniyaSarparastpour/accounting-support-chatbot/releases/tag/v1.0.0)
- **[Bank-Up: Smart Gamification Engine](https://drive.google.com/drive/folders/1KXvcM6dIXHOOJx1hWZ383E1Bg6_kmZ0L)** — Academic system-design project: SRS, five use case specifications, ten class specifications and seven UML view types. Design documentation, not an implemented banking system.
- **UI/UX and product design** — Amoozeshyar redesign, My Police redesign, Karsha BPM product redesign and Ikad brand design; selected documentation in my [academic portfolio](https://drive.google.com/drive/folders/1LX0PWTrMJ5FsjW2mL8bkjoaHPMiyiiY6).

## Research interests and technical skills

- **Interests:** Machine learning, computer vision, biometric security, data mining, model generalization and trustworthy evaluation.
- **Programming:** Python, C/C++, SQL, JavaScript, HTML/CSS; basic MATLAB.
- **ML and data:** pandas, NumPy, scikit-learn, XGBoost, SHAP, Gensim, OpenCV, MediaPipe, ONNX Runtime; classification, clustering, temporal validation and feature engineering.
- **Engineering:** Git/GitHub, Linux, Node.js, Express, SQLite, SQL Server, GitHub Actions, pytest, Selenium, Behave, UML and Power BI.

## Academic portfolio

[Open the full portfolio](https://drive.google.com/drive/folders/1LX0PWTrMJ5FsjW2mL8bkjoaHPMiyiiY6) for my CV, research summaries, technical reports, coursework, design case studies and certificates. Selected course-based reviews cover MLOps, LLVM and WebAssembly, real-time cloud databases, and machine learning/deep learning.

The research and coursework listed here are academic projects, not peer-reviewed publications or production-certified systems. Individual contributions are identified in collaborative work.
