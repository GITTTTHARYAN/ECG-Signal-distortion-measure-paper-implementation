# ECG-Signal-distortion-measure-paper-implementation
# Image Classification of Season and Rubber Balls

A computer vision project for classifying **Season Balls** and **Rubber Balls** using handcrafted image features and a Support Vector Machine (SVM).

## Overview

This project investigates whether different types of balls can be distinguished based on their **shape, seam structure, and surface-texture characteristics**.

The implemented system extracts meaningful visual features from input images and combines them into feature vectors. These feature vectors are then used to train an **RBF-kernel Support Vector Machine (SVM)** for binary classification.

The project was developed as a course project related to image processing, computer vision, and image mining.

## Problem Statement

The project explores the problem of identifying different types of balls from images using visual information.

The main objective is to determine whether characteristics such as:

- Shape
- Seam structure
- Surface texture
- Edge information
- Surface roughness

can provide sufficient information to distinguish between Season Balls and Rubber Balls.

The project also relates to the broader concept of image mining and image retrieval systems, where visual features are extracted from images to support object recognition and classification.

## Methodology

The complete classification pipeline consists of image preprocessing, feature extraction, feature vector formation, and SVM-based classification.

### 1. Image Preprocessing

The input images are processed before feature extraction.

The preprocessing stage includes:

- Conversion of images to grayscale
- Detection and extraction of the ball region
- Resizing of the extracted region to a fixed resolution

This provides a standardized representation of the input images for subsequent feature extraction.

### 2. Feature Extraction

Multiple handcrafted visual features are extracted from the ball images.

#### Canny Edge Detection

Canny edge detection is used to identify important edges and seam structures present on the surface of the ball.

The extracted edge information provides shape and seam-related characteristics that help distinguish between the two classes.

#### Local Binary Pattern (LBP)

Local Binary Pattern is used to describe the local texture of the ball surface.

LBP captures local intensity variations and produces a texture histogram that represents the surface characteristics of the image.

#### Gray-Level Co-occurrence Matrix (GLCM)

GLCM-based features are extracted to describe the statistical properties of the image texture.

The extracted properties include:

- Contrast
- Energy
- Homogeneity
- Correlation

These features provide additional information about the surface texture of the balls.

#### Laplacian Variance

Laplacian variance is used as a measure of surface roughness and high-frequency image variations.

This feature provides additional information about differences in surface appearance between the two ball classes.

### 3. Feature Vector Formation

The extracted features are combined to form a single feature vector for every image.

The feature vector contains information from:

- Edge/seam characteristics
- LBP texture
- GLCM texture
- Surface roughness

These combined features provide a more comprehensive representation of each ball image.

### 4. Data Augmentation

Data augmentation is applied to increase the diversity of the training data.

The implemented augmentation operations include:

- 90° rotation
- 180° rotation
- 270° rotation
- Horizontal flipping
- Vertical flipping

The augmented images are used during model training.

### 5. Feature Standardization

Before training the classifier, the extracted features are standardized using `StandardScaler`.

This ensures that features with different numerical ranges are appropriately scaled before being supplied to the SVM.

### 6. SVM Classification

A **Support Vector Machine with an RBF (Radial Basis Function) kernel** is used for binary classification.

The RBF kernel allows the classifier to model non-linear relationships between the extracted visual features.

The SVM uses the combined seam and texture features to create a non-linear decision boundary between the Season Ball and Rubber Ball classes.

## Classification Pipeline

```text
Input Image
      |
      v
Image Preprocessing
      |
      v
Ball Detection and Region Extraction
      |
      v
Feature Extraction
      |
      +-------------------+
      |                   |
      v                   v
 Canny Edge          Texture Features
 / Seam              |
                     +---- LBP
                     |
                     +---- GLCM
                     |
                     +---- Laplacian
      |                   |
      +---------+---------+
                |
                v
        Feature Vector
                |
                v
       Feature Standardization
                |
                v
          RBF-SVM Classifier
                |
                v
       +---------------------+
       |                     |
       v                     v
 Season Ball            Rubber Ball
