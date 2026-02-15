MNIST Digit Classification using CNN (PyTorch)

👨‍💻 Project Type

Deep Learning | Computer Vision | PyTorch Implementation

This project demonstrates the end-to-end development of a Convolutional Neural Network (CNN) for handwritten digit classification using the MNIST dataset.

The focus of this implementation is on:
	•	Understanding spatial feature extraction
	•	Designing efficient CNN architecture
	•	Implementing training and evaluation pipeline
	•	Applying optimization and loss functions properly

⸻

📌 Problem Statement

Given a grayscale image (28×28), the objective is to classify it into one of 10 digit classes (0–9).

This problem represents a fundamental supervised learning task in computer vision and serves as a foundation for advanced deep learning systems.

⸻

🏗️ Model Architecture

The network consists of:
	•	Convolution Layer (feature extraction)
	•	ReLU Activation
	•	Max Pooling (spatial downsampling)
	•	Second Convolution Layer
	•	ReLU Activation
	•	Max Pooling
	•	Fully Connected Layer
	•	Output Layer (10 logits)

Input Shape:

(1 × 28 × 28)

Output:

10 class logits

Softmax is applied implicitly via CrossEntropyLoss.

⸻

⚙️ Training Pipeline
	•	Loss Function: CrossEntropyLoss
	•	Optimizer: Adam
	•	Backpropagation with automatic differentiation
	•	Mini-batch gradient descent
	•	Evaluation on test dataset

⸻

📊 Performance
	•	Training Accuracy: ~99%
	•	Test Accuracy: ~98%

The model generalizes well due to convolutional feature learning and parameter sharing.

⸻

🧠 Concepts Demonstrated
	•	Convolution and receptive fields
	•	Parameter sharing
	•	Non-linearity (ReLU)
	•	Spatial downsampling
	•	Flattening and dense layers
	•	Logits vs probabilities
	•	Gradient-based optimization
	•	Overfitting control

⸻

🛠 used
	•	Python
	•	PyTorch
	•	Torchvision
	•	NumPy
	•	Matplotlib
_____

 How to run
    git clone https://github.com/manish0360-coder/mnist-cnn-pytorch.git
    cd mnist-cnn-pytorch
    pip install torch torchvision matplotlib
    python MNIST_Classification_using_CNN_Pytorch_code.py


Career Relevance

This project demonstrates foundational knowledge required for:
	•	Machine Learning Engineer
	•	Deep Learning Engineer
	•	Computer Vision Engineer
	•	AI Research Intern

It reflects understanding of CNN internals rather than only high-level API usage.

⸻

🔮 Future Improvements
	•	Add Dropout regularization
	•	Implement Batch Normalization
	•	Compare with MLP baseline
	•	Add model checkpointing
	•	Hyperparameter tuning experiments
