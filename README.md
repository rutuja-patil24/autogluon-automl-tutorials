<div align="center">

# 🧠 AutoGluon AutoML Tutorials

**Hands-on with AutoGluon across tabular, text, image, document, multimodal and time-series tasks**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![AutoGluon](https://img.shields.io/badge/AutoGluon-232F3E?style=flat-square&logo=amazonaws&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![Google Colab](https://img.shields.io/badge/Google_Colab-F9AB00?style=flat-square&logo=googlecolab&logoColor=white)

🎥 [Demo walkthrough video](https://www.youtube.com/watch?v=gcAig8H-o6Q)

</div>

---

## 💡 About

[AutoGluon](https://auto.gluon.ai/) is an open-source AutoML library from Amazon that trains strong models for tabular, text, image, multimodal and time-series data with a few lines of code.

These notebooks **follow AutoGluon's official tutorials** and were run end to end on Google Colab, as a tour of what modern AutoML can do across 25 tasks. The last notebook applies AutoGluon's example script to the Kaggle *California House Prices* competition.

---

## 📊 Tabular

Folder: [`tabular`](tabular)

| Notebook | What it covers |
|---|---|
| [Classification & regression quick start](tabular/B_a1_Tabular_Classification_Regression.ipynb) | Training and evaluating `TabularPredictor` |
| [Multimodal tabular](tabular/B_a2_Multimodal_Tabular.ipynb) | Tables that mix numbers, categories, text and images |
| [Automatic feature engineering](tabular/B_a3_Automatic_Feature_Engineering.ipynb) | How AutoGluon transforms raw columns into features |
| [Multi-label prediction](tabular/B_a4_Multi_Label.ipynb) | Predicting several target columns at once |
| [Training with GPU](tabular/B_a5_Autogluon_With_GPU.ipynb) | Using a GPU for tabular models |

## 📝 Text

Folder: [`text`](text)

| Notebook | What it covers |
|---|---|
| [Sentiment & sentence similarity](text/B_b1_Sentiment_Analysis_and_Sentence_Similarity_.ipynb) | Text classification and sentence-pair similarity |
| [Fine-tuning foundation models](text/B_b2_Finetune_Foundation_Models.ipynb) | Cross-lingual sentiment on English and German Amazon reviews |
| [Named entity recognition](text/B_b3_Named_Entity_Recognition.ipynb) | Finding names, places and other entities in text |

## 🖼️ Images

Folder: [`images`](images)

| Notebook | What it covers |
|---|---|
| [Image classification](images/B_d1_Image_Classifier.ipynb) | Training an image classifier |
| [Zero-shot classification](images/B_d2_Zero_Shot_Classification.ipynb) | Classifying images with CLIP, without training |
| [Object detection](images/B_d3_Image_Object_Detection.ipynb) | Finding and boxing objects in images |
| [Semantic segmentation](images/B_e1_Semantic_Segmentation.ipynb) | Labeling every pixel of an image |

## 📄 Documents

Folder: [`documents`](documents)

| Notebook | What it covers |
|---|---|
| [Document classification](documents/B_e2_Document_Classification.ipynb) | Classifying scanned document images |
| [PDF classification](documents/B_e3_Pdf_Classification.ipynb) | Classifying PDF files directly |

## 🔎 Matching & search

Folder: [`matching-search`](matching-search)

| Notebook | What it covers |
|---|---|
| [Image-to-image matching](matching-search/B_f1_Image_To_Image_Matching.ipynb) | Finding matching image pairs |
| [Text-to-text matching](matching-search/B_f2_Text_to_Text_Matching.ipynb) | Detecting matching or paraphrased sentences |
| [Image-text matching](matching-search/B_f3_Image_Text_Semantic_Matching.ipynb) | Matching images with captions |
| [Zero-shot image-text matching](matching-search/B_f4_Zero_Shot_Image_Text_Matching.ipynb) | Image-text retrieval without training |
| [Semantic text search](matching-search/B_f5_Text_semantic_Search.ipynb) | Searching documents by meaning, not keywords |

## 🧩 Multimodal

Folder: [`multimodal`](multimodal)

| Notebook | What it covers |
|---|---|
| [Text + tabular](multimodal/B_g1_Text_Tabular_Multimodal.ipynb) | Tables with several free-text columns |
| [Images + text + tabular](multimodal/B_g2_Image_Text_Tabular.ipynb) | Combining images, text and table data |
| [Entity extraction, multimodal](multimodal/B_g3_Entity_Extraction_in_Multi_Modal.ipynb) | Named entity recognition alongside other data types |
| [Image, text & tabular prediction](multimodal/B_h3_Multi_Modal_Image_Text_Tabular_Prediction.ipynb) | End-to-end prediction from all three data types |

## ⏱️ Time series

Folder: [`time-series`](time-series)

| Notebook | What it covers |
|---|---|
| [Forecasting in depth](time-series/B_h1_Forecasting_Time_Series_in_Depth.ipynb) | `TimeSeriesPredictor` on M4 daily data: models, metrics, ensembling |
| [Forecasting with Chronos](time-series/B_h2_Forecasting_with_Chronos.ipynb) | Zero-shot forecasting with Amazon's **Chronos** foundation model |

## 🏠 Kaggle: California house prices

Folder: [`kaggle-california-house-prices`](kaggle-california-house-prices)

Runs AutoGluon's example script for the Kaggle [California House Prices](https://www.kaggle.com/competitions/california-house-prices) competition, using `TabularPredictor` and `MultiModalPredictor`. Downloading the data requires your own Kaggle API key (`kaggle.json`).

---

## ▶️ Running the notebooks

Open a notebook in Google Colab, choose a GPU runtime for the image, text and multimodal notebooks (**Runtime → Change runtime type**), and run all cells. AutoGluon installs in the first cell.

---

<div align="center">

🔗 **See also:** [pycaret-automl-ml-tasks](https://github.com/rutuja-patil24/pycaret-automl-ml-tasks): low-code AutoML with PyCaret across seven ML tasks, plus Gradio apps

<sub>Built as part of CMPE 255 (Data Mining) · MS Software Engineering · San José State University</sub>

</div>
