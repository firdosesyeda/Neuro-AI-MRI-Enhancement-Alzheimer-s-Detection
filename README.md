# Image Harmonization

This repository contains a set of Jupyter notebooks for MRI image harmonization and downstream disease prediction using OASIS-3 data.

## Project Overview

The workflow is built across multiple notebooks:

1. `01_data_preprocessing.ipynb`
   - Loads OASIS-3 NIfTI MRI scans
   - Applies N4 bias correction and skull stripping
   - Normalizes image intensity and extracts axial slices
   - Saves 128×128 PNG slices and `labels.csv`

2. `02_fusionnet.ipynb`
   - Trains a small FusionNet-style U-Net model for harmonization
   - Uses synthetic scanner noise augmentation
   - Produces harmonized MRI slices
   - Computes PSNR / SSIM metrics and training graphs

3. `03_cyclegan.ipynb`
   - Implements an unpaired CycleGAN domain translation pipeline
   - Translates between CN and AD MRI slice domains
   - Saves translated harmonized slice outputs

4. `04_srgan.ipynb`
   - Trains a super-resolution GAN on harmonized slices
   - Upscales 128×128 inputs to 256×256 outputs
   - Builds a higher-resolution harmonized MRI dataset

5. `05_disease_prediction.ipynb`
   - Trains a disease prediction classifier on harmonized MRI images
   - Uses a PyTorch model for CN / MCI / AD prediction
   - Generates evaluation metrics such as classification reports and confusion matrices

6. `05_disease_prediction1.ipynb`
   - Performs data diagnostics and folder/CSV consistency checks
   - Helps verify OASIS subject matching and dataset labels

7. `06_explainable_ai_report.ipynb`
   - Uses a trained disease prediction model to produce explainability outputs
   - Generates Grad-CAM visualizations
   - Integrates with Ollama for natural-language diagnostic report generation

8. `07_streamlit_website.ipynb`
   - Generates a Streamlit web application for MRI disease prediction
   - Loads a saved classification model from `disease_prediction/disease_model.pth`
   - Displays predictions, probabilities, Grad-CAM heatmaps, and AI-generated reports
   - Uses Ollama `tinyllama` if available for natural-language commentary

## Data

- Expected dataset: OASIS-3
- Current configuration points at:
  - `C:\Users\Firdose\Downloads\oasis-scripts-master\oasis_images`
  - Diagnosis CSV: `OASIS3_UDSd1_diagnoses.csv`
- Output folder example:
  - `C:\Users\Firdose\Downloads\oasis_processed`

> Update the path constants in each notebook before running, especially on a different machine.

## Requirements

The notebooks install required packages automatically, but the main packages used include:

- `numpy`, `pandas`, `matplotlib`, `seaborn`
- `scikit-image`, `opencv-python`, `scipy`, `Pillow`
- `nibabel`, `SimpleITK`
- `torch`, `torchvision`
- `scikit-learn`, `tqdm`
- `streamlit` (for the web app)
- `grad-cam` / `pytorch-grad-cam` (for explainability)
- `requests` (for Ollama integration)

## Running the Notebooks

1. Open the notebook you want to run in Jupyter or VS Code.
2. Update the local path variables in the configuration cells.
3. Run the cells sequentially.
4. For long training notebooks, reduce `EPOCHS`, `BATCH_SIZE`, or `MAX_SUBJECTS` to test quickly.

## Streamlit App

The Streamlit app is generated in `07_streamlit_website.ipynb` and expects:

- `MODEL_PATH` pointing to a saved PyTorch model file
- `OLLAMA_URL` and `OLLAMA_MODEL` for local Ollama inference

Start the app with:

```bash
streamlit run 07_streamlit_website.py
```

## Notes

- The notebooks are designed for a Windows environment.
- `NUM_WORKERS` is explicitly set to `0` in most notebooks to avoid Windows multiprocessing issues.
- The pipeline is CPU-friendly by default, but training deep learning models on CPU may still be slow.
- `05_disease_prediction1.ipynb` is diagnostic and helps check that the dataset and label CSV are aligned.

## Suggested Workflow

1. Run `01_data_preprocessing.ipynb` to generate harmonized slice data.
2. Train harmonization models in `02_fusionnet.ipynb`, `03_cyclegan.ipynb`, and `04_srgan.ipynb`.
3. Train the classifier in `05_disease_prediction.ipynb`.
4. Generate explainability reports in `06_explainable_ai_report.ipynb`.
5. Launch the interactive demo via `07_streamlit_website.ipynb` / `07_streamlit_website.py`.

## Contact

This repository was developed by the current workspace owner and is intended for MRI harmonization and Alzheimer’s disease classification research.
