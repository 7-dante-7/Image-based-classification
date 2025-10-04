# Image Classification Project

A comprehensive machine learning project that demonstrates image classification using both traditional neural networks and Convolutional Neural Networks (CNNs) on the MNIST dataset.

## Project Overview

This project compares two different approaches to image classification:

1. **Dense Neural Network**: A simple feedforward network achieving 92.5% accuracy
2. **Convolutional Neural Network (CNN)**: A more sophisticated architecture achieving 98.8% accuracy

## Features

- MNIST digit classification
- Data preprocessing and normalization
- Model training and evaluation
- Performance comparison between different architectures
- Confusion matrix visualization
- Classification report analysis

## Results

| Model Type | Accuracy | Loss |
|------------|----------|------|
| Dense NN   | 92.5%    | 0.27 |
| CNN        | 98.8%    | 0.035|

The CNN model significantly outperforms the dense network, demonstrating the effectiveness of convolutional layers for image classification tasks.

## Installation

1. Clone the repository:
```bash
git clone https://github.com/7-dante-7/Image-based-classification.git
cd Image-based-classification
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

## Usage

1. Open the Jupyter notebook:
```bash
jupyter notebook Image_classify.ipynb
```

2. Run all cells to execute the complete workflow:
   - Data loading and preprocessing
   - Model training (both dense and CNN)
   - Model evaluation
   - Performance analysis and visualization

## Project Structure

```
Image-based-classification/
├── Image_classify.ipynb    # Main Jupyter notebook with complete workflow
├── requirements.txt        # Python dependencies
└── README.md              # Project documentation
```

## Technologies Used

- **TensorFlow/Keras**: Deep learning framework
- **NumPy**: Numerical computing
- **Matplotlib**: Data visualization
- **Scikit-learn**: Machine learning utilities
- **Seaborn**: Statistical data visualization
- **Jupyter**: Interactive development environment

## Key Insights

1. **CNN Superiority**: Convolutional Neural Networks significantly outperform dense networks for image classification
2. **Feature Learning**: CNNs automatically learn spatial features through convolutional layers
3. **Performance Gap**: 6.3% accuracy improvement demonstrates the importance of architecture choice
4. **Visualization**: Confusion matrices help identify model strengths and weaknesses

## Future Enhancements

- Experiment with different CNN architectures
- Try other datasets (CIFAR-10, Fashion-MNIST)
- Implement data augmentation techniques
- Add hyperparameter tuning
- Create a web interface for real-time predictions

## Contributing

Feel free to submit issues and enhancement requests!

## License

This project is open source and available under the [MIT License](LICENSE).
