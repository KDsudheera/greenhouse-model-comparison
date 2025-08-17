# 🧠 Greenhouse AI Model Comparison Study

> **A comprehensive comparison of machine learning models demonstrating the importance of avoiding overfitting in real-world IoT applications**

[![Machine Learning](https://img.shields.io/badge/ML-TensorFlow-orange)](https://tensorflow.org)
[![IoT](https://img.shields.io/badge/IoT-ESP32-blue)](https://www.espressif.com/en/products/socs/esp32)
[![Flutter](https://img.shields.io/badge/Mobile-Flutter-blue)](https://flutter.dev)
[![Status](https://img.shields.io/badge/Status-Research%20Complete-green)]()

## 📊 Project Overview

This repository contains a detailed comparison between two machine learning models trained for greenhouse fan control:

- **🏆 20-Epoch Model (`grenhouse`)** - Recommended for production
- **⚠️ 400-Epoch Model (`greenhouse`)** - Demonstrates overfitting

## 🎯 Key Findings

**Counter-intuitive Result:** The model with **lower** training accuracy performs **better** in real-world scenarios!

| Metric | 20 Epochs | 400 Epochs | Winner |
|--------|-----------|------------|---------|
| Training Accuracy | ~98% | ~99%+ | 400 📊 |
| Real-world Performance | ✅ Excellent | ❌ Poor | **20** 🏆 |
| Uncertainty Handling | ✅ Realistic | ❌ Overconfident | **20** 🏆 |
| Production Ready | ✅ Yes | ❌ No | **20** 🏆 |

## 🔍 Real-World Validation

### 20-Epoch Model (Production):
```
🧠 AI Prediction: 0.387, Decision: OFF    # Appropriate uncertainty
🧠 AI Prediction: 0.521, Decision: ON     # Reasonable confidence  
🧠 AI Prediction: 0.634, Decision: ON     # Gradual transitions
```

### 400-Epoch Model (Overfitted):
```
🧠 AI Prediction: 0.000, Decision: OFF    # Overconfident
🧠 AI Prediction: 1.000, Decision: ON     # Binary thinking
🧠 AI Prediction: 1.000, Decision: ON     # No uncertainty
```

## 📁 Repository Structure

```
greenhouse-model-comparison/
├── README.md                    # This file
├── MODEL_COMPARISON.md          # Detailed technical comparison
├── model_20_epochs/            # 🏆 RECOMMENDED MODEL
│   ├── grenhouse_model_20epoch.tflite
│   ├── training_notebook_20epoch.ipynb
│   └── README.md
└── model_400_epochs/           # ⚠️ OVERFITTED MODEL
    ├── greenhouse_model_400epoch.tflite
    ├── training_notebook_400epoch.ipynb
    └── README.md
```

## 🚀 Quick Start

### 1. Explore the Comparison
```bash
# Read the main comparison document
cat MODEL_COMPARISON.md
```

### 2. Use the Recommended Model
```python
import tensorflow as tf

# Load the recommended model
interpreter = tf.lite.Interpreter(model_path="model_20_epochs/grenhouse_model_20epoch.tflite")
interpreter.allocate_tensors()
```

## 🎓 Educational Value

### What You'll Learn:
1. **Overfitting Recognition** - How to identify when models memorize vs. learn
2. **Real-world Validation** - Why test accuracy doesn't guarantee real performance  
3. **Model Selection** - Choosing models based on practical performance
4. **IoT ML Integration** - Deploying models on resource-constrained devices
5. **Uncertainty Quantification** - Why confidence levels matter in control systems

### Perfect For:
- 📚 **Students** learning machine learning fundamentals
- 🔬 **Researchers** studying overfitting in small datasets
- 🏗️ **Engineers** building IoT ML applications
- 👨‍💼 **Data Scientists** validating model performance

## 🔬 Technical Details

### Dataset:
- **Size:** 17,521 samples
- **Features:** Temperature (20.9°C - 90.5°C), Humidity (31.69% - 100%)
- **Target:** Binary fan control (ON/OFF)
- **Real sensors:** DHT22 temperature/humidity sensor

### Architecture:
```python
model = Sequential([
    Dense(16, activation='relu', input_shape=(2,)),
    Dense(8, activation='relu'),  
    Dense(1, activation='sigmoid')
])
```

## 🌟 Key Insights

> **"Perfect training accuracy often indicates imperfect real-world performance"**

### 🔑 Main Lessons:
1. **Early stopping** prevents overfitting
2. **Uncertainty is valuable** in control systems
3. **Real-world validation** is crucial
4. **Simpler can be better** than complex

## 🤝 Related Projects

This model comparison was developed as part of the [greenhouse-ai-fancontroller](https://github.com/KDsudheera/greenhouse-ai-fancontroller) project.

## 📖 Citation

If you use this comparison in your research or projects, please cite:

```
Greenhouse AI Model Comparison Study
https://github.com/KDsudheera/greenhouse-model-comparison
Demonstrates overfitting vs optimal training in IoT ML applications
```

## 📞 Contact

- **GitHub:** [@KDsudheera](https://github.com/KDsudheera)
- **Project:** [greenhouse-ai-fancontroller](https://github.com/KDsudheera/greenhouse-ai-fancontroller)

---

## ⭐ If This Helped You

If this comparison helped you understand overfitting or validate your own models, please:
- ⭐ **Star this repository**
- 🔄 **Share with others learning ML**
- 💬 **Open issues for questions**

---

*"Sometimes the best lesson comes from what doesn't work as expected"* 🧠
