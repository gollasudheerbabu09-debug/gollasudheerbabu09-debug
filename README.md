![Sudheer Babu Golla, M.Tech in Robotics and Artificial Intelligence, IIT Guwahati](./banner.png)

[![Portfolio](https://img.shields.io/badge/Portfolio-0B7079?style=for-the-badge&logo=githubpages&logoColor=white)](https://gollasudheerbabu09-debug.github.io/gollasudheerbabu09-debug/) [![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/sudheer321/) [![Email](https://img.shields.io/badge/Email-2D383E?style=for-the-badge&logo=gmail&logoColor=white)](mailto:gollasudheerbabu09@gmail.com)

## Hi, I'm Sudheer 👋

I'm an M.Tech student at IIT Guwahati. Most of my time goes into my thesis, where I use machine learning to predict how well riveted metal joints hold. Outside it, I build projects with language models, medical images and heart signals, and I try to turn each one into an app that people can open and use.

## What I work on

| Area | What I have used |
|---|---|
| **Machine learning** | Random Forest, Extra Trees, XGBoost, LightGBM, model averaging, data cleaning |
| **Deep learning** | Feed-forward networks, LSTM, CNNs, vision transformers |
| **Computer vision** | Classification with ViT-B/16, ResNet50 and VGG16; segmentation with U-Net |
| **Large language models** | QLoRA fine-tuning; evaluation with ROUGE-L and BERTScore |
| **RAG** | Chunking, embeddings, FAISS vector search, top-k retrieval |
| **Generative and agentic AI** | How agents plan and call tools (studying now) |

## Projects

### Predicting rivet joint quality (M.Tech thesis)

Testing a rivet joint means making it and then breaking it. I wanted to see how much of the result could be predicted from published data. I collected **2,299 joints from 277 studies** and trained models on them.

**What happened:** cleaning the data raised R² for joint strength from **0.17 to 0.58**. Changing the algorithm made far less difference. Interlock and bottom thickness are still hard to predict, with R² near 0.3, so that is what I'm working on now.

![Random Forest](https://img.shields.io/badge/Random%20Forest-0B7079?style=flat-square) ![Extra Trees](https://img.shields.io/badge/Extra%20Trees-0B7079?style=flat-square) ![XGBoost](https://img.shields.io/badge/XGBoost-0B7079?style=flat-square) ![Data cleaning](https://img.shields.io/badge/Data%20cleaning-0B7079?style=flat-square)

### MedAI, a medical question-answering chatbot

A small language model (Qwen2.5-1.5B) that I fine-tuned on medical questions and answers from MedQuAD. It looks up relevant passages before it answers.

**What happened:** ROUGE-L went from **0.14 to 0.26** on 50 test questions. Most of that came from fine-tuning, and retrieval added a little more. This is a learning project, not medical advice.

![QLoRA](https://img.shields.io/badge/QLoRA-0B7079?style=flat-square) ![RAG](https://img.shields.io/badge/RAG-0B7079?style=flat-square) ![FAISS](https://img.shields.io/badge/FAISS-0B7079?style=flat-square) ![Streamlit](https://img.shields.io/badge/Streamlit-0B7079?style=flat-square)

[See the code](https://github.com/gollasudheerbabu09-debug/medical_chatbot)

### CareVision, brain tumor detection from MRI

Compares three networks for classifying brain tumors in MRI scans. A separate U-Net, trained on the Figshare dataset, then marks where the tumor is. It runs as a Streamlit app.

![ViT-B/16](https://img.shields.io/badge/ViT--B%2F16-0B7079?style=flat-square) ![ResNet50](https://img.shields.io/badge/ResNet50-0B7079?style=flat-square) ![VGG16](https://img.shields.io/badge/VGG16-0B7079?style=flat-square) ![U-Net](https://img.shields.io/badge/U--Net-0B7079?style=flat-square)

### Sleep apnea detection from ECG

Finds signs of sleep apnea in heart signals. I started with a simple neural network, then moved to an LSTM because the order of the heartbeats matters.

![ECG](https://img.shields.io/badge/ECG-0B7079?style=flat-square) ![ANN](https://img.shields.io/badge/ANN-0B7079?style=flat-square) ![LSTM](https://img.shields.io/badge/LSTM-0B7079?style=flat-square)

### Urban heat islands in Andhra Pradesh

My B.Tech final-year project. Built-up areas often get hotter than the land around them. I trained machine learning models on surface heat data for cities in Andhra Pradesh and put them in a Streamlit app.

![Machine learning](https://img.shields.io/badge/Machine%20learning-0B7079?style=flat-square) ![Streamlit](https://img.shields.io/badge/Streamlit-0B7079?style=flat-square)

## Tools I use

![Python](https://img.shields.io/badge/Python-2D383E?style=flat-square&logo=python&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-2D383E?style=flat-square&logo=pytorch&logoColor=white) ![TensorFlow](https://img.shields.io/badge/TensorFlow-2D383E?style=flat-square&logo=tensorflow&logoColor=white) ![Scikit-learn](https://img.shields.io/badge/Scikit--learn-2D383E?style=flat-square&logo=scikitlearn&logoColor=white) ![Pandas](https://img.shields.io/badge/Pandas-2D383E?style=flat-square&logo=pandas&logoColor=white) ![OpenCV](https://img.shields.io/badge/OpenCV-2D383E?style=flat-square&logo=opencv&logoColor=white) ![Hugging Face](https://img.shields.io/badge/Hugging%20Face-2D383E?style=flat-square&logo=huggingface&logoColor=white) ![Streamlit](https://img.shields.io/badge/Streamlit-2D383E?style=flat-square&logo=streamlit&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2D383E?style=flat-square&logo=docker&logoColor=white) ![Git](https://img.shields.io/badge/Git-2D383E?style=flat-square&logo=git&logoColor=white)

## Get in touch

I'm looking for AI and machine learning roles. If you'd like to talk about any of these projects, write to me at **gollasudheerbabu09@gmail.com**.
