<div align="center">
  <img src="logo.svg" alt="Zar'a logo" width="110" />
  <h1>Zar'a | زرعة</h1>
  <h3>Houseplant Identifier &amp; Care Guide</h3>
  <p><strong>Created by Lama </strong></p>
</div>Project Poster
<div align="center">
  <img src="zarah-poster.png" alt="Zar'a project poster" width="780" />
</div>Dataset Attribution & Usage Rights
This project uses the House Plant Species dataset obtained from Kaggle:
- Dataset: House Plant Species – Kaggle
- The original dataset contains 14,790 images across 47 plant-species folders.
- The project selected the 15 species with the highest image counts for model training and validation.
- The original dataset images are not included or redistributed in this repository.
- All dataset and image rights remain with the original dataset owner and respective image owners. Please refer to the dataset page and its license/terms before reusing the data.
About the Project
Zar'a (زرعة) is a deep-learning application that identifies 15 houseplant species from a photo and provides general care guidance. It uses a fine-tuned MobileNetV2 model with transfer learning to classify a plant image, return the top-3 predictions with confidence scores, and display care information about watering, light, soil, and temperature.
Key Results
Metric	Result
Validation accuracy	92.5%
Macro F1-score	0.93
Plant species	15
Images used	5,500
How It Works
1. Upload – The user uploads a plant photo.
2. Classify – MobileNetV2 processes the image using transfer learning.
3. Identify – The app displays the top-3 predicted species and confidence scores.
4. Care guide – The app provides general guidance on watering, light, soil, and temperature.
Technologies
- Python
- PyTorch and torchvision
- scikit-learn
- Matplotlib
- Gradio
- Jupyter Notebook
- Google Colab
Repository Contents
- Zar'a.ipynb – Notebook walkthrough covering the dataset, preprocessing, model, training, evaluation, and inference.
- logo.svg – Project logo.
- zarah-poster.png – Project poster displayed above.
- confusion_matrix.png – Model confusion matrix, if included in the repository.
- Zar'a-1.PNG to Zar'a-4.PNG – Application screenshots, if included in the repository.
Limitations
- The model recognizes only the 15 species included in its training classes. Other plants may be assigned to the closest known class.
- Visually similar plant species may be confused.
- Dataset labels may contain noise, and real-world performance may differ from validation performance.
- Care instructions are general guidelines and should not be treated as expert horticultural advice.
