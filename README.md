# Fingerprint Identification with Pretrained CNN Embeddings (SOCOFing Real)

This project demonstrates a simple fingerprint identification system using the SOCOFing Real dataset and a pretrained ResNet50 model. Instead of training a neural network from scratch, each fingerprint image is converted into an embedding vector using the pretrained CNN. Cosine similarity is then used to compare embeddings, and a similarity threshold is applied to classify pairs as either genuine or impostor. The method is evaluated on a subset of fingerprint pairs and supported with visualizations showing both similarity distributions and example misclassifications.

---
## Dataset

**Dataset used:** SOCOFing 
Only the **Real** folder is used for this project.


---
## Method Overview

1. A pretrained **ResNet50** model (ImageNet weights) is used as a **feature extractor**.  
2. Each fingerprint is converted into a **2048-dimensional embedding vector**.  
3. Cosine similarity is computed between embedding pairs.  
4. A **similarity threshold** is chosen by scanning values and selecting the one with the highest accuracy.  
5. Pairs are classified as:
   - **Genuine (1)** — same subject  
   - **Impostor (0)** — different subjects  


---
##  Requirements

1. Python 3.x
2. TensorFlow / Keras
3. NumPy
4. scikit-learn
5. matplotlib
6. Pillow


---
## Running the Notebook

1. Download the SOCOFing **Real** dataset.  
2. Set the `DATA_DIR` variable to point to your Real folder.  
3. Run all cells in order.  
4. The notebook will extract embeddings, compute similarities, find the best threshold, and generate visualizations.
