Wearable medical devices are contributing signifi-
cantly to early detection of potential problems and continuous
physiological monitoring. ECG and PPG biosignals provide
relevant physiological and cardiovascular health information.
However, the analytic capability of many current wearable mon-
itors is limited and not designed to generate useful explanations
for detected anomalies.
A wearable health anomaly detection framework with a
combination of PPG and ECG inputs that exploits AI is
demonstrated in this paper. Various signal preprocessing steps
including filtering, normalization, segmentation and simulating
wearable noise are employed to enhance signal quality and
simulate real wearable environments. A hybrid CNN-LSTM
model is employed to extract local signal features and temporal
dependencies between segments for anomaly detection.
Incorporating the LLM with retrieval mechanism through
RAG is proposed to enhance explainability of anomalies by
retrieving and utilizing related medical knowledge and generates
meaningful explanations. Also, an application to track and
explain detected anomalies and visualize the biosignals are imple-
mented using Streamlit. This system demonstrates a promising
combination of deep learning techniques and explainable AI
to provide efficient, interpretable and user-oriented wearable
healthcare monitoring.
Index Terms—ECG, PPG, Health Anomaly Detection, Deep
Learning, CNN-LSTM, Retrieval-Augmented Generation (RAG),
Explainable AI, Healthcare Monitoring, Physiological Signal
Analysis.
