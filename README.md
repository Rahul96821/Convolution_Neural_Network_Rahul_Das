# 🖼️ Image Convolution and Pooling with TensorFlow

This project demonstrates how to perform **image convolution** and **pooling** operations using **TensorFlow** and **Matplotlib**.
We apply an **edge-detection filter (Laplacian kernel)** on an input image, and then use **max pooling** to condense the result.

---

## 🚀 Features

* Load and preprocess an image with TensorFlow
* Apply a custom **3×3 convolution kernel** (Laplacian filter)
* Visualize the original and filtered images
* Apply **Max Pooling** to reduce image size and highlight strong features
* Side-by-side comparison of convolution vs pooling

---

## 🛠️ Tech Stack

* **Python 3.x**
* **TensorFlow 2.x**
* **Matplotlib**
* **NumPy**

---

## 📂 Project Structure

```
├── Ganesh.jpg          # Sample input image
├── convolution.py      # Main script with convolution & pooling code
├── requirements.txt    # Dependencies
└── README.md           # Project documentation
```

---

## 📥 Installation

Clone the repo and install dependencies:

```bash
git clone https://github.com/your-username/image-convolution-pooling.git
cd image-convolution-pooling
pip install -r requirements.txt
```

`requirements.txt` should include:

```
tensorflow
matplotlib
numpy
```

---

## ▶️ Usage

Run the script:

```bash
python convolution.py
```


## 🧠 Key Concepts

* **Convolution** → Highlights patterns (edges, textures, shapes).
* **Pooling (Max Pooling)** → Reduces spatial dimensions while preserving important features.
* Together, these steps form the foundation of **Convolutional Neural Networks (CNNs)**.
