<img src="assets/banner.svg" alt="Maram Khalid, AI Engineer" width="100%">

Hi, I'm Maram 🌸 an AI Engineer in Cairo. I build LLM agents and retrieval pipelines with LangGraph and LangChain, train and evaluate computer vision models in PyTorch, and ship them as services with FastAPI and Docker.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-maram--khalid--mohamed-E58AAE?style=flat-square)](https://www.linkedin.com/in/maram-khalid-mohamed) [![Kaggle](https://img.shields.io/badge/Kaggle-maramkhalid67-B79AD8?style=flat-square)](https://www.kaggle.com/maramkhalid67)

## About me

- AI Engineer at Beyond Apps Group (2025 to 2026): multi-agent workflows with LangGraph and LLM features in Python and FastAPI, deployed with Docker on AWS Lambda.
- Freelance projects: dental caries detection for a clinic and a diabetic foot care assistant.
- AI and data science instructor at NTI and DEPI.
- BSc in Computer Science (Artificial Intelligence), Helwan University, 2025.

## Featured work

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/Maram678/customer-support-agent"><img src="assets/support-agent.svg" alt="Diagram of the support agent: an LLM node and a tool node loop until the model answers"></a>
</td>
<td valign="top">
<h3><a href="https://github.com/Maram678/customer-support-agent">Customer support agent</a></h3>
A tool-using agent built with LangGraph. It looks up customers and orders, opens tickets, and answers policy questions from a ChromaDB knowledge base. Runs as a FastAPI service with Docker, tests and a small evaluation set.
<br><br>
<code>LangGraph</code> <code>RAG</code> <code>FastAPI</code> <code>Docker</code>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/Maram678/construction-safety-yolov8"><img src="assets/construction-safety-predictions.jpg" alt="Validation images with predicted boxes for hard hats, vests, people and vehicles"></a>
</td>
<td valign="top">
<h3><a href="https://github.com/Maram678/construction-safety-yolov8">Construction site safety detection</a></h3>
YOLOv8n fine-tuned on 25 classes, including missing hard hats, masks and vests. The image shows the model's predictions on validation photos from the original training run.
<br><br>
<code>YOLOv8</code> <code>Object detection</code> <code>PyTorch</code>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/Maram678/plant-disease-vit"><img src="assets/plant-disease-vit-f1.png" alt="Bar chart of the five highest and five lowest per-class F1 scores on the test split"></a>
</td>
<td valign="top">
<h3><a href="https://github.com/Maram678/plant-disease-vit">Plant disease Vision Transformer</a></h3>
A Vision Transformer assembled from PyTorch layers and trained from scratch on PlantVillage (38 classes, 0.92M parameters). It reaches 82.65% test accuracy after two epochs; the chart shows its strongest and weakest classes. Includes a FastAPI service and Docker.
<br><br>
<code>ViT</code> <code>PyTorch</code> <code>FastAPI</code>
</td>
</tr>
</table>

## More projects

Every README says what was measured, on which data, and what has not been verified yet.

**LLM and retrieval**

- [Rag_With_LangChain](https://github.com/Maram678/Rag_With_LangChain): question answering over a PDF with page citations, a Gradio interface and a retrieval hit-rate script.
- [diabetic-foot-ulcer-assistant](https://github.com/Maram678/diabetic-foot-ulcer-assistant): "Rafiqi", an Arabic patient-support web app with an LLM chat and an EfficientNet classifier for foot photos.

**Computer vision**

- [dental-caries-detection](https://github.com/Maram678/dental-caries-detection): a fine-tuned YOLOv5s served by a Flask app that highlights detected regions.
- [maskrcnn-pedestrian-segmentation](https://github.com/Maram678/maskrcnn-pedestrian-segmentation): instance segmentation with Mask R-CNN, evaluated with box and mask mAP.
- [carvana-unet-segmentation](https://github.com/Maram678/carvana-unet-segmentation): U-Net car segmentation with a split by car and per-image Dice and IoU.
- [siamese-face-verification](https://github.com/Maram678/siamese-face-verification): Siamese CNN with contrastive loss, evaluated on unseen identities.
- [oral-disease-classification](https://github.com/Maram678/oral-disease-classification): ResNet18 fine-tuned on six oral conditions.

**Machine learning**

- [air-quality-prediction](https://github.com/Maram678/air-quality-prediction): dense network regression with leak-free preprocessing, a chronological split and naive baselines.
- [eeg-to-text](https://github.com/Maram678/eeg-to-text): team graduation project that decodes sentences from EEG with a CNN and Transformer encoder feeding BART or T5.
- [EA_gomoku_game](https://github.com/Maram678/EA_gomoku_game): a Gomoku player whose neural networks are co-evolved with a genetic algorithm.

## Skills

- **Generative AI:** LangGraph, LangChain, RAG, tool calling, ChromaDB, FAISS, embeddings
- **Deep learning:** PyTorch, TensorFlow and Keras, Transformers (ViT, BART, T5)
- **Computer vision:** YOLO, U-Net, Mask R-CNN, Siamese networks, image classification
- **Engineering:** Python, FastAPI, Flask, Docker, AWS Lambda, Git, pytest, Streamlit
- **Data:** scikit-learn, pandas, NumPy, SQL
