# Maram Khalid

AI Engineer in Cairo, Egypt. I build LLM agents and retrieval pipelines with LangGraph and LangChain, train and evaluate computer vision models in PyTorch, and ship them as services with FastAPI and Docker.

- Previously AI Engineer at Beyond Apps Group, building multi-agent workflows with LangGraph and LLM features in Python and FastAPI, deployed with Docker on AWS Lambda.
- Freelance projects: dental caries detection for a clinic and a diabetic foot care assistant.
- AI and data science instructor at the National Telecommunication Institute (NTI) and the Digital Egypt Pioneers Initiative (DEPI).
- BSc in Computer Science (Artificial Intelligence), Helwan University, 2025.

[LinkedIn](https://www.linkedin.com/in/maram-khalid-mohamed) · [Kaggle](https://www.kaggle.com/maramkhalid67)

## Projects

Each repository has a README that states what was measured, on what data, and what has not been verified yet.

### LLM agents and retrieval

| Project | What it is |
|---|---|
| [customer-support-agent](https://github.com/Maram678/customer-support-agent) | Tool-using support agent built with LangGraph: customer and order lookup, ticket creation, and policy answers from a ChromaDB knowledge base. FastAPI service, Docker, tests and a small evaluation set. |
| [Rag_With_LangChain](https://github.com/Maram678/Rag_With_LangChain) | Question answering over a PDF with LangChain, FastEmbed and ChromaDB, with page citations, a Gradio interface and a retrieval hit-rate script. |
| [diabetic-foot-ulcer-assistant](https://github.com/Maram678/diabetic-foot-ulcer-assistant) | "Rafiqi", an Arabic patient-support web app: LLM chat through OpenRouter plus a Keras EfficientNet classifier for foot photos. Flask, with the classifier training code. |

### Computer vision

| Project | What it is |
|---|---|
| [plant-disease-vit](https://github.com/Maram678/plant-disease-vit) | Vision Transformer assembled from PyTorch layers and trained from scratch on PlantVillage (38 classes). 82.65% test accuracy after two epochs with 0.92M parameters. Training, evaluation, FastAPI service, Docker. |
| [caries_Detection](https://github.com/Maram678/caries_Detection) | Dental caries detection for a clinic: a fine-tuned YOLOv5s served by a Flask app that highlights the detected regions. |
| [construction-safety-yolov8](https://github.com/Maram678/construction-safety-yolov8) | YOLOv8n fine-tuned on 25 construction-site classes (hard hats, vests, people, vehicles), with dataset analysis and image and video inference tools. |
| [maskrcnn-pedestrian-segmentation](https://github.com/Maram678/maskrcnn-pedestrian-segmentation) | Instance segmentation of pedestrians with torchvision Mask R-CNN on Penn-Fudan, evaluated with box and mask mAP. |
| [Carnava_Segmentation](https://github.com/Maram678/Carnava_Segmentation) | U-Net for car segmentation on the Carvana dataset, with a split by car and per-image Dice and IoU. |
| [siamese-face-verification](https://github.com/Maram678/siamese-face-verification) | Siamese CNN with contrastive loss for face verification on LFW, evaluated on people the model has not seen. |
| [oral-disease-classification](https://github.com/Maram678/oral-disease-classification) | ResNet18 fine-tuned to classify six oral conditions from photos. |

### Machine learning

| Project | What it is |
|---|---|
| [air-quality-prediction](https://github.com/Maram678/air-quality-prediction) | Dense network regression for pollutant concentration, with leak-free preprocessing, a chronological split, Hyperband tuning and naive baselines. |
| [EA_gomoku_game](https://github.com/Maram678/EA_gomoku_game) | Gomoku player whose neural networks are co-evolved with a genetic algorithm in NumPy. |

## Skills

- **Generative AI:** LangGraph, LangChain, RAG, tool calling, ChromaDB, FAISS, embeddings, prompt design
- **Deep learning:** PyTorch, TensorFlow and Keras, Transformers (ViT, BART, T5)
- **Computer vision:** detection (YOLO), segmentation (U-Net, Mask R-CNN), classification, Siamese networks
- **Engineering:** Python, FastAPI, Flask, Docker, AWS Lambda, Git, pytest, Streamlit
- **Data:** scikit-learn, pandas, NumPy, SQL
