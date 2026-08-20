# Neural_Network_DL

The objective of this analysis is to introduce and demonstrate the working of neural networks
using the MNIST handwritten digit dataset. MNIST contains 70,000 grayscale images of digits
0–9, with each image having a resolution of 28 × 28 pixels. The analysis focuses on
understanding how different neural network configurations and hyperparameters affect model
learning, accuracy and training time.
The data is divided into training, validation and test sets, normalized from the original 0–255
pixel range to 0–1, and reshaped from 28 × 28 images into 784-dimensional vectors. The target
labels are converted into one-hot encoded representations for the ten digit classes. A sequence of
neural network models is then developed by varying epochs, batch size, hidden layers, number
of neurons and activation functions.
The baseline model contains no hidden layer and uses vanilla gradient descent. With 10 epochs,
it achieves only about 15% accuracy. Increasing the number of epochs substantially improves
performance, while using smaller batch sizes through stochastic gradient descent produces much
faster learning. Adding a hidden layer further improves performance when combined with an
appropriate batch size. Experiments with sigmoid, tanh and ReLU show that tanh and ReLU
perform better than sigmoid for this analysis.
Further experiments with additional hidden layers provide small improvements. The final three-
hidden-layer model using ReLU achieves approximately 97–98% validation accuracy, although
increasing the epochs to 100 raises training accuracy to 100% without significant improvement
in validation accuracy. This demonstrates the importance of balancing model complexity,
training duration and generalization. Overall, the analysis provides a practical understanding of
how neural network architecture and hyperparameters influence learning performance.
