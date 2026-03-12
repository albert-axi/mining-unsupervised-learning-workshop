
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/albert-axi/mining-unsupervised-learning-workshop/blob/main/notebooks/participant_unsupervised_mining_lab.ipynb)

# Mining Unsupervised Learning Workshop

This repository contains a workshop lab for **unsupervised machine learning using mining operational data**.

## Scenario

Mining operations teams collect large amounts of sensor and equipment data.  
Often this data does **not contain labels**, meaning analysts must explore patterns without knowing the correct groups beforehand.

This lab demonstrates how to:

- explore mining operational data
- identify numeric features suitable for clustering
- scale features before applying clustering
- apply **K-Means clustering**
- use the **elbow method** to estimate cluster count
- interpret cluster patterns in an operational mining context

## Repository Structure

mining-unsupervised-learning-workshop/
│
├── notebooks/
│   ├── participant_unsupervised_mining_lab.ipynb
│   └── instructor_unsupervised_mining_lab.ipynb
│
├── environment/
│   └── requirements.txt
│
├── data/
│   └── (place dataset files here if running locally)
│
└── README.md

## Running the Lab

### Option 1: Local Jupyter

1. Install dependencies

pip install -r environment/requirements.txt

2. Launch Jupyter

jupyter notebook

3. Open the participant notebook inside the notebooks folder.

### Option 2: Google Colab

1. Upload the notebook to Colab.
2. Upload the dataset if required.
3. Run the notebook from top to bottom.

## Suggested Workshop Flow

Introduction to unsupervised learning: 10 minutes  
Dataset exploration: 15 minutes  
Feature selection and scaling: 15 minutes  
Elbow method and clustering: 20 minutes  
Cluster interpretation discussion: 20 minutes  

Total: ~80 minutes

## Teaching Focus

Participants should focus on:

- interpreting cluster profiles
- identifying unusual behaviour patterns
- connecting clusters to operational mining scenarios
