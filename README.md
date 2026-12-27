# Hi, I'm Avanish Rawat

Data Science BS + MS in AI student at NJIT, building AI systems spanning agent memory, RAG, computer vision, and multimodal analytics.

📍 Jersey City, NJ · B.S. Data Science (2027) · M.S. Artificial Intelligence (2028) · Seeking Summer 2027 ML/AI and data science internships

---

## Projects

### 🕒 Time-Aware Event Memory for Conversational Agents
Capstone project; I led a team of four. A memory layer that tracks when events happened and whether they were planned, completed, or cancelled. On the LoCoMo benchmark, correct dates rose from 19% to 62% over a flat TF-IDF baseline. Single-hop F1 fell by about 5 points, and overall F1 was about even.

`Python` `Qwen2.5` `Ollama` `sentence-transformers` `scikit-learn`

🔗 [github.com/AvanishRawat/temporal-graph-memory-agent](https://github.com/AvanishRawat/temporal-graph-memory-agent)

---

### 🧠 Graph RAG AI Tutor
Knowledge graph + RAG system that ingests course websites, PDFs, and YouTube transcripts,
builds a NetworkX concept graph with prerequisite chains, and serves a Flask chat UI
powered by a local Qwen2.5 LLM via Ollama.

`Python` `NetworkX` `MongoDB` `Flask` `Ollama` `sentence-transformers`

🔗 [github.com/AvanishRawat/graph-rag-ai-tutor](https://github.com/AvanishRawat/graph-rag-ai-tutor)

---

### 🏀 Basketball Game Analytics
Multimodal NBA analytics pipeline combining YOLOv8 player detection, Whisper speech
transcription, DistilBERT QA, and pytesseract jersey OCR to classify 931 plays and
generate timestamped HTML game reports.

`Python` `YOLOv8` `Whisper` `DistilBERT` `OpenCV` `pytesseract`

🔗 [github.com/AvanishRawat/basketball-game-analytics](https://github.com/AvanishRawat/basketball-game-analytics)

---

### ⚽ Football Player Tracking
YOLOv11n + DeepSORT pipeline that detects and persistently tracks players
and the ball across 1,074 frames of football match video, maintaining
consistent IDs through occlusions using Kalman filter motion prediction
and ReID appearance embeddings.

`Python` `YOLOv11` `DeepSORT` `OpenCV` `PyTorch`

🔗 [github.com/AvanishRawat/football-player-tracking](https://github.com/AvanishRawat/football-player-tracking)

---

### 🐱🐶 CNN Image Classifier with Interpretability
PyTorch CNN trained on 4,000 images with Grad-CAM and Occlusion Sensitivity
interpretability, FGSM adversarial robustness testing, and Qdrant vector similarity search.

`Python` `PyTorch` `Captum` `Qdrant` `scikit-learn` `HuggingFace`

🔗 [github.com/AvanishRawat/cats-vs-dogs-cnn](https://github.com/AvanishRawat/cats-vs-dogs-cnn)

---

### 📉 Customer Churn Prediction
Predicts which telecom customers will leave, using 7,043 customer records. Logistic regression matched a random forest (0.84 ROC-AUC each), and lowering the decision threshold to 0.3 caught 85% of churners at 48% precision.

`Python` `scikit-learn` `pandas` `Jupyter`

🔗 [github.com/AvanishRawat/ml-churn-prediction](https://github.com/AvanishRawat/ml-churn-prediction)

---

## Tech Stack

**ML/AI** · PyTorch · YOLOv8 · Whisper · Captum · HuggingFace Transformers · Ollama · scikit-learn

**Data & Search** · MongoDB · Qdrant · NetworkX · pandas · NumPy

**Engineering** · Python · Docker · Flask · Git · Linux

---

## Contact

📧 ar2668@njit.edu
💼 [linkedin.com/in/avanish-rawat](https://linkedin.com/in/avanish-rawat)
