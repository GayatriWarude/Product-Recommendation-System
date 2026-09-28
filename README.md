# Product Recommendation System

## Overview

This project combines **Machine Learning** with **SerpApi-powered product discovery**.

The Machine Learning component analyzes product ratings and rating counts, performs feature engineering, and groups products using clustering techniques.

The Streamlit application extends the system with **real-time product discovery using text-based Google Shopping search and image-based Google Lens search through SerpApi**. Users can explore product images, prices, ratings, reviews, sellers, and direct product links.

## 🚀 Live Demo

[Click here to try the Product Recommendation System](https://appuct-recommendation-system-5pzsamwv2fdm3kjrn4ojgm.streamlit.app/)

## ✨ Features

### Machine Learning

* Product rating analysis
* Exploratory Data Analysis (EDA)
* Product feature engineering
* K-Means clustering
* Hierarchical clustering
* DBSCAN clustering
* Model comparison
* Product grouping based on rating-related features

### SerpApi-Powered Product Discovery

* Text-based product search
* Image-based product search
* Google Shopping product results
* Google Lens image search
* Product price information
* Product ratings
* Review counts
* Seller/source information
* Product images
* Direct product links

### Web Application

* Interactive Streamlit interface
* Search products using text
* Upload a product image
* View visually similar products
* Explore product details
* Open direct product links

## 🔍 How SerpApi Is Used

SerpApi powers the real-time product discovery features of the application.

### Text-Based Product Search

Users can search for products using natural text queries such as:

* Black running shoes
* Handbags
* Watches
* Scarves
* Sandals

The application uses **SerpApi's Google Shopping results** to retrieve product information such as:

* Product title
* Price
* Rating
* Reviews
* Seller/source
* Product image
* Direct product link

### Image-Based Product Search

Users can upload a product image to search for visually similar products.

The application uses **SerpApi's Google Lens results** to find relevant visual product matches and displays available product information.

This allows users to discover products using either **text or an image**.

## 🔄 Application Workflow

User
  │
  ├── Text Search
  │       │
  │       ▼
  │   SerpApi Google Shopping
  │       │
  │       ▼
  │   Product Results
  │
  └── Image Upload
          │
          ▼
      SerpApi Google Lens
          │
          ▼
      Visual Product Matches
          │
          ▼
   Product Information
   ├── Image
   ├── Price
   ├── Rating
   ├── Reviews
   ├── Source
   └── Product Link

## 🤖 Machine Learning Workflow

The Machine Learning component follows these steps:

1. Data Loading
2. Data Cleaning
3. Exploratory Data Analysis
4. Feature Engineering
5. Product Feature Creation
6. Clustering
7. Model Comparison
8. Product Search Integration
9. Streamlit Deployment

## 📊 Machine Learning Models

| Model                   | Score | Purpose            |
| ----------------------- | ----: | ------------------ |
| K-Means                 | 0.648 | Product clustering |
| Hierarchical Clustering | 0.657 | Product clustering |
| DBSCAN                  | 0.934 | Product clustering |

### Model Selection

K-Means clustering was selected for the final recommendation component because it provides practical and interpretable product groups based on product ratings and rating counts.

The models were compared during the experimentation stage, while K-Means was selected for its practical use in creating clearly defined product groups.

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Streamlit
* SerpApi
* Pillow
* Matplotlib
* Seaborn

## 📁 Project Structure

Product-Recommendation-System/
│
├── app.py
├── Product Recommendation System.ipynb
├── rating_short.csv
├── product_features.csv
├── requirements.txt
├── .gitignore
└── README.md

### Project Files

| File                                  | Description                                       |
| ------------------------------------- | ------------------------------------------------- |
| `app.py`                              | Streamlit web application                         |
| `Product Recommendation System.ipynb` | Machine Learning and data analysis                |
| `rating_short.csv`                    | Product rating dataset                            |
| `product_features.csv`                | Processed product features and clustering results |
| `requirements.txt`                    | Required Python libraries                         |
| `.gitignore`                          | Files excluded from GitHub                        |
| `README.md`                           | Project documentation                             |

## 🧠 Key Learning Outcomes

Through this project, I worked with:

* Exploratory Data Analysis
* Feature engineering
* Unsupervised Machine Learning
* Clustering algorithms
* Model comparison
* Streamlit application development
* API integration
* Text-based product search
* Image-based product search
* Working with real-time search results
* Deploying a Machine Learning application

## 🏆 Recognition

The project was featured in SerpApi's **#BuiltWithSerpApi** roundup, highlighting projects built using SerpApi.


## 👩‍💻 Author

**Gayatri Warude**

Data Science | Machine Learning | Python | SQL

GitHub: [GayatriWarude](https://github.com/GayatriWarude)
