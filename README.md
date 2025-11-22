# Grocery Demand Prediction (On-Device TFLite)

![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-FF6F00?logo=tensorflow)
![TFLite](https://img.shields.io/badge/TFLite-Edge_AI-FF6F00?logo=google)
![Performance](https://img.shields.io/badge/R²_Score-0.96-success)

An ultra-lightweight Machine Learning model designed to predict **Product Demand** for Indonesian grocery applications. It enables real-time scoring of inventory items based on their names and categories, solving the "Cold Start" problem for new items without transaction history.

---

## Model Functionality

This model acts as an intelligent ranking engine. It analyzes the semantic meaning of a product's name and category to estimate its potential popularity in the Indonesian market.

### Input / Output Signature
The model is compiled as a `.tflite` file with the following signature:

| Type | Tensor Name | Shape | Data Type | Description |
| :--- | :--- | :--- | :--- | :--- |
| **Input 1** | `title_text` | `[1, 1]` | `String` | Product Name (e.g., *"Indomie Goreng"*) |
| **Input 2** | `category_text` | `[1, 1]` | `String` | Sub-category (e.g., *"Noodles"*) |
| **Output** | `demand_output` | `[1, 1]` | `Float32` | **Demand Score** (0.0 - 1.0) |

### How It Works
1.  **Text Vectorization:** Converts raw text input into numerical vectors.
2.  **Embedding Layers:** Maps products into a high-dimensional space where "Indomie" is mathematically close to "Popular".
3.  **Inference:** Outputs a probability score where:
    * `> 0.8`: **High Demand** (Fast Moving Goods like Rice, Instant Noodles, Water).
    * `0.5 - 0.8`: **Moderate Demand** (Personal Care, Snacks).
    * `< 0.3`: **Low Demand** (Niche or Unknown items).

---

## Performance

The model has been rigorously evaluated using a validation dataset, achieving an **R² Score of 0.959**. Below is a detailed breakdown of its performance.

### 1. Accuracy: Actual vs. Predicted
The scatter plot below shows the alignment between the model's predictions and the ground truth.

<img width="250" height="478" alt="actual vs prediction" src="https://github.com/user-attachments/assets/00cacf2f-a2cd-4be4-82b5-ecfb09a52095" />

* **Analysis:** The tight clustering of purple dots along the diagonal red line indicates exceptionally high accuracy.
* **Tier Recognition:** The horizontal banding patterns show the model successfully learned specific "Demand Tiers" (e.g., the distinct popularity gap between "Galon Aqua" vs. "Shampoo").
* **Metric:** **R² = 0.959** (The model explains ~96% of the variance in the data).

### 2. Stability: Learning Curve
This graph visualizes the training process over 15 epochs.

<img width="344" height="456" alt="learning curve" src="https://github.com/user-attachments/assets/2f327ce6-ca0a-49e4-bc50-bcebebed26d3" />


* **Analysis:** The **Training Loss (Blue)** and **Validation Loss (Orange)** decrease simultaneously and converge at a very low error rate.
* **Result:** No signs of Overfitting (orange line rising) or Underfitting (high error). The model generalizes well to unseen data.

### 3. Reliability: Error Distribution
This histogram shows the frequency of prediction errors (Residuals).

<img width="343" height="470" alt="error distribution" src="https://github.com/user-attachments/assets/76c92783-ea8d-4ca9-87f7-ef124c2c3f82" />


* **Analysis:** The distribution follows a perfect **Gaussian Bell Curve** centered at zero.
* **Result:** The model is unbiased. It does not consistently overestimate or underestimate demand. Extreme errors are statistically rare.

---

## Hybrid Implementation Strategy

For the most robust production environment, we recommend a **Hybrid Scoring System**. This combines the model's "Static Intelligence" with "Real-time Data".

### The Formula
Use this logic within your Mobile App (Flutter/Kotlin):

$$\text{Final Score} = (\text{AI Prediction} \times 0.6) + (\text{Realtime Sales} \times 0.4)$$

* **AI Prediction (60%):** Ensures new items (like a new flavor of Indomie) immediately get a high score based on brand reputation.
* **Realtime Sales (40%):** Allows actual sales data to adjust the ranking over time.

---

## Tech Stack

* **Training:** Python 3.11, TensorFlow Keras, Pandas.
* **Deployment:** TensorFlow Lite (TFLite).
* **Optimization:** Quantization & Select TF Ops.

---

This project validates the feasibility of deploying lightweight machine learning models on edge devices for retail analytics. By leveraging a hybrid scoring mechanism that integrates static inference with real-time data, the system effectively addresses the cold start problem while adapting to dynamic market trends. This approach provides a scalable, cost-effective solution for digitizing traditional retail operations without relying on heavy cloud infrastructure.
