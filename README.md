# PFE Wildfire Spread Prediction Organization

Welcome to the PFE Wildfire Spread Prediction project - a comprehensive deep learning framework for predicting wildfire propagation using geospatial raster data.

## About Us

We are a team of researchers and engineers developing machine learning solutions to predict wildfire spread patterns. Our work combines cutting-edge deep learning architectures with geospatial data analysis to create accurate predictive models for fire propagation.

## Core Mission

To provide open-source tools and datasets that enable researchers and practitioners to:

- Accurately predict wildfire spread patterns
- Estimate fire velocity and direction
- Support emergency response and resource allocation
- Contribute to wildfire management and prevention strategies

## Our Projects

### 1. SeasFire-dataset

The main project repository containing:

- Multiple deep learning models (U-Net, SegNet, Attention variants, CNN-LSTM, Vision Transformers)
- Comprehensive dataset preparation and preprocessing pipeline
- Web-based inference interface using Streamlit
- Custom evaluation metrics for fire spread prediction
- Unit tests and CI/CD workflows

Status: ACTIVE - Latest updates every week
Repository: https://github.com/PFE-Wildfire-spreed-predection/SeasFire-dataset

Key Features:
- 19 geospatial input features (temperature, humidity, vegetation, soil moisture, etc.)
- Binary segmentation for fire area detection
- Regression models for velocity and direction estimation
- 256x256 pixel resolution raster data
- TensorFlow/Keras-based implementation
- Production-ready Streamlit interface

### 2. next-day-wildfire-spread

Dataset preparation repository for next-day wildfire spread prediction.

Status: ARCHIVED - Use SeasFire-dataset instead
Repository: https://github.com/PFE-Wildfire-spreed-predection/next_day_wildfire_spread

Note: This repository contains initial dataset exploration work. For current development, please refer to SeasFire-dataset.

## Quick Start

### Installation

```bash
git clone https://github.com/PFE-Wildfire-spreed-predection/SeasFire-dataset
cd SeasFire-dataset
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
