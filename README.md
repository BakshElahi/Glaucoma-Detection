# Quality-Adaptive Glaucoma Detection 

## 📖 Overview
Glaucoma is one of the leading causes of irreversible blindness worldwide. Early detection is paramount in preventing severe vision loss. This repository contains the official implementation of a **Quality-Adaptive Glaucoma Detection** system. 

By leveraging deep learning algorithms (such as ResNet-based architectures) on retinal fundus images, the model adapts to varying image qualities to provide robust and accurate Glaucoma screening.

## ✨ Key Features
- **Deep Learning Architecture:** Utilizes robust convolutional neural networks (ResNet-based) for precise feature extraction.
- **Quality-Adaptive:** Specifically designed to maintain high performance across datasets with varying imaging qualities.
- **Comprehensive Evaluation:** Detailed analytical outputs including Spider Graphs, Training Curves, and Model Performance indicators.
- **Reproducible Pipeline:** An easy-to-use Jupyter Notebook to train, test, and evaluate the model from scratch.

## 🗂️ Project Structure
```bash
├── Glaucoma_Detection.ipynb            # Main Jupyter Notebook containing the training and evaluation pipeline
├── Glaucoma_Detection_Figures/         # Directory containing architectural diagrams and result graphs
│   ├── figure1_sample_od.png
│   ├── figure3_Resnet.drawio.png
│   ├── figure4_Whole-Architecture.drawio.png
│   └── ...
├── metadata - standardized.csv         # Standardized metadata associated with the dataset
├── requirements.txt                    # Project dependencies
└── README.md                           # Project documentation
```

*Note: The dataset and the pre-trained model weights (`best_model.pth`) are omitted from this repository due to size constraints.*

## 🚀 Getting Started

### 1. Clone the Repository
```bash
git clone https://github.com/BakshElahi/Glaucoma-Detection.git
cd Glaucoma-Detection
```

### 2. Install Dependencies
It's recommended to use a virtual environment.
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### 3. Running the Code
Launch Jupyter Notebook to interact with the system:
```bash
jupyter notebook Glaucoma_Detection.ipynb
```
Follow the cells sequentially to preprocess the data, build the ResNet model, and generate evaluation figures.

## 📊 Results & Architecture

**ResNet Feature Extractor**
![Resnet Model](Glaucoma_Detection_Figures/figure3_Resnet.drawio.png)

**Model Performance & Comparison**
![Model Performance](Glaucoma_Detection_Figures/figure5_model_performance.png)

## 📄 License
This project is licensed under the MIT License - see the LICENSE file for details.
