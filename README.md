# Brain-Tumor-Segmentation

- **Username**: AbhishekBichare
- **Repo Link**: https://github.com/AbhishekBichare/Brain_Tumor_Segment_Model.git

## About the Project
This project involves the development of a Deep Learning model to perform Brain Tumor Segmentation using MRI scans. The model uses the U-Net architecture, which is highly effective for biomedical image segmentation, to precisely identify and outline the tumor regions in brain MRI images.

## Tech Stack
- **Python 3.x**
- **TensorFlow / Keras** (Deep Learning framework for U-Net implementation)
- **NumPy** & **Pandas** (Data manipulation)
- **OpenCV** & **Matplotlib** (Image processing & visualization)
- **Scikit-Learn** (Model evaluation & train/test splits)
- **Jupyter Notebook / Google Colab** (Development environment)

## Requirements
To run this project, make sure you have the required libraries installed. You can install them using pip:

```bash
pip install tensorflow numpy pandas opencv-python matplotlib scikit-learn
```

## How to Run
1. Clone this repository to your local machine:
   ```bash
   git clone https://github.com/AbhishekBichare/Brain_Tumor_Segment_Model.git
   cd Brain_Tumor_Segment_Model
   ```
2. Open the Jupyter Notebook `brain_tumour_segmentation(unet).ipynb` in your local environment or upload it to Google Colab.
3. If running locally, ensure you have downloaded the dataset and updated the data paths in the notebook as needed.
4. Run the cells sequentially to preprocess the data, build the U-Net model, train it, and visualize the segmentation results.