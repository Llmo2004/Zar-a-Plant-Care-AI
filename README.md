<div align="center">
  <img src="assets\logo.svg" alt="Zar'a logo" width="110" />
  <h1>Zar'a | زرعة</h1>
  <h3>Houseplant Identifier &amp; Care Guide</h3>
  <p><strong>Created by Lama </strong></p>

## 🎥 Live Demo

Watch the project demo:

[▶️ Watch Zar'a Demo](demo/Zar_a.mp4)




</div>Project Poster
<div align="center">
  <img src="assets\zarah-poster.png" alt="Zar'a project poster" width="780" />


## 📌 About the Project
- Zar'a is a deep-learning application that identifies houseplant species from an uploaded image.
- Uses a fine-tuned **MobileNetV2** model with Transfer Learning.
- Predicts the top 3 plant species with confidence scores.
- Provides general plant care guidance, including:
   Watering
   Light
   Soil
   Temperature

## 📊 Key Results
- **Validation Accuracy:** 92.5%
- **Macro F1-Score:** 0.93
- **Plant Species:** 15
- **Images Used:** 5,500

## ⚙️ How It Works
1. **Upload:** The user uploads a plant photo.
2. **Classify:** MobileNetV2 processes the image using Transfer Learning.
3. **Identify:** The application displays the top 3 predictions and their confidence scores.
4. **Care Guide:** The application provides care recommendations for the identified plant.

## 🛠️ Technologies
- Python
- PyTorch
- torchvision
- scikit-learn
- Matplotlib
- Gradio
- Jupyter Notebook
- Google Colab

## 📁 Repository Contents
- `Zar'a.ipynb` – Notebook walkthrough covering the dataset, preprocessing, model, training, evaluation, and inference.
- `assets\logo.svg` – Project logo.
- `assets\zarah-poster.png` – Project poster.
- `assets\confusion_matrix.png` – Model confusion matrix.
- `assets\Zar'a-1.PNG` to `assets\Zar'a-4.PNG` – Application screenshots.

## 📚 Dataset Attribution & Usage Rights
- **Dataset:** [House Plant Species – Kaggle](https://www.kaggle.com/datasets/kacpergregorowicz/house-plant-species)
- Original dataset contains **14,790 images** across **47 plant-species folders**.
- Selected the **15 species with the highest image counts** for training and validation only.
- Original dataset images are **not included or redistributed** in this repository.
- All dataset and image rights remain with the original dataset owner and respective image owners.

## ⚠️ Limitations
- The model recognizes only the 15 species included in its training classes.
- Other plant species may be classified as the closest known class.
- Visually similar plant species may be confused.
- Dataset labels may contain noise.
- Real-world performance may differ from validation results.
- Care instructions are general guidelines and should not be treated as expert horticultural advice.
