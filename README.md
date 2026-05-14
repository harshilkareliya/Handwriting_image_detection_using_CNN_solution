# Handwritten Digit Recognition using CNN (MNIST)

## 📌 Project Overview
This project demonstrates a **Handwritten Digit Recognition System** using a **Convolutional Neural Network (CNN)** trained on the **MNIST dataset**.

The model is capable of identifying handwritten digits (0–9) from grayscale images with high accuracy using Deep Learning techniques.

---

## 🎯 Business Use Cases
Handwritten digit recognition is widely used in:

- Banking systems (Cheque processing)
- Postal mail sorting
- OCR (Optical Character Recognition)
- Form digitization
- Document processing automation

---

## 📂 Dataset
The project uses the famous **MNIST dataset** available in TensorFlow/Keras.

### Dataset Details
- 70,000 grayscale images
- Image size: **28 × 28**
- 10 output classes (Digits 0–9)

Dataset split:
- Training set
- Validation set
- Testing set

---

## ⚙️ Technologies Used

- Python
- TensorFlow / Keras
- NumPy
- Pandas
- Matplotlib
- OpenCV

---

## 🧠 Deep Learning Model

The CNN architecture contains:

- Conv2D Layers
- MaxPooling Layers
- Dropout Layers
- Flatten Layer
- Dense Neural Network Layers

### Model Workflow
1. Load MNIST dataset
2. Visualize digit images
3. Normalize pixel values
4. Split data into train/validation/test sets
5. One-hot encode labels
6. Build CNN model
7. Train model
8. Evaluate predictions

---

## 🔄 Data Preprocessing

### Steps Performed
- Rescaled image pixels by dividing by 255
- Converted labels using one-hot encoding
- Reshaped image dimensions for CNN input

---

## 📊 Model Training

- Loss Function: `categorical_crossentropy`
- Optimizer: `Adam`
- Epochs: `10`
- Batch Size: `32`

Model checkpoints were used to save the best weights during training.

---

## 📈 Results
The trained CNN model successfully predicts handwritten digits with high accuracy.

### Key Achievements
- Accurate digit classification
- Efficient CNN implementation
- End-to-end deep learning workflow
- Real-world applicability

---

## 🖼️ Visualization
The notebook includes:
- Visualization of training images
- Prediction comparison between actual and predicted digits

---

## 🚀 Future Improvements
Possible enhancements include:

- Hyperparameter tuning
- Data augmentation
- Deploying as a web application
- Real-time handwriting recognition
- Using advanced CNN architectures

---

## ✅ Conclusion
This project successfully demonstrates a complete handwritten digit recognition pipeline using CNNs and Deep Learning.

The model is:
- Accurate
- Scalable
- Fast
- Suitable for real-world OCR applications

---

## 📁 Project Structure

```bash
├── Handwriting_image_detection_using_CNN_solution.ipynb
├── README.md
```

---

## 👨‍💻 Author
Developed as a Data Science & Deep Learning project using CNN and the MNIST dataset.
