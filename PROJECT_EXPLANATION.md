# TensorLabX Project Explanation

## Project Overview

**TensorLabX** is a simple, easy-to-use, lightweight open-source C++ neural network toolkit. Developed and maintained by AuroraKarow, this project aims to provide developers with a CPU-based Artificial Neural Network (ANN) experimentation and learning platform.

## Core Features

### 1. Lightweight Design
- Pure C++ implementation with minimal dependencies
- CPU-based computation for easy deployment and debugging
- Clear code structure for learning and secondary development

### 2. Platform Support
- Currently primarily supports **Windows Platform**
- GPU computation support (based on NVIDIA CUDA) is scheduled for future development

### 3. Open Source License
- Licensed under **GPL-3.0**
- Fully open source, free to use and modify

## Main Functional Modules

TensorLabX provides a complete toolkit from basic data structures to full neural networks:

### 1. Basic Data Structure Applications
Multiple data structure implementations:
- **Bitmap Processing** (`bmio`) - Image data reading and processing
- **CSV Table I/O** (`csvio`) - Dataset import/export
- **Timer** (`net_chrono`) - Performance testing tool
- **Dynamic Set** (`net_set`) - Flexible data collections
- **Dynamic Sequence** (`net_sequence`) - Sequence data management
- **Linked List** (`net_list`) - Linked data structure
- **Red-Black Tree** (`net_tree`) - Efficient tree structure
- **Hash Map** (`net_map`) - Key-value storage
- **Memory Allocator** (`net_memory`) - Custom memory management

### 2. Mathematical Calculation and Processing
- High-precision numerical computation (`net_decimal`)
- Support for complex mathematical operations
- Optimized numerical processing algorithms

### 3. Matrix Calculation Experiment
- Complete matrix operation library (`matrix.hpp`)
- Strassen matrix multiplication optimization
- Im2Col format tensor matrix operations
- Support for various matrix algebraic operations

### 4. Multi-thread Programming Experiment
- Asynchronous task processing (`async.hpp`)
- Thread pool management (`async_pool`)
- Asynchronous controller (`async_controller`)
- Support for efficient parallel computing

### 5. Neural Network Experiment
The core functionality of TensorLabX, providing complete neural network building and training capabilities:

#### Supported Network Layer Types
- **Convolution Layer** (`NetLayerConv`) - Feature extraction
- **Fully Connected Layer** (`NetLayerFC`) - Classification and regression
- **Batch Normalization Layer** (`NetLayerBN`) - Accelerate training and improve stability
- **Activation Layer** (`NetLayerAct`) - ReLU, Sigmoid, Softmax, etc.
- **Pooling Layer** (`NetLayerPool`) - Average and max pooling
- **Flatten Layer** (`NetLayerFlat`) - Dimension conversion

#### Activation Functions
- ReLU (Rectified Linear Unit)
- Sigmoid
- Softmax
- Other common activation functions

#### Training Features
- Forward Propagation
- Backpropagation
- Gradient Descent optimization
- Batch Training
- Multi-threaded training support

#### Dataset Support
- Built-in **MNIST dataset** support (`mnist.hpp`)
- Custom dataset interface
- Data loading and preprocessing tools

## Project Structure

```
TensorLabX/
├── Core/              # Core types and utilities
│   ├── Matrix.hpp     # Matrix implementation
│   ├── MemoryBlock.hpp # Memory management
│   └── Helper.hpp     # Helper functions
├── Src/               # Source code and resources
├── Wiki/              # Detailed documentation
│   ├── DataStructure/      # Data structure docs
│   ├── DigitalCalculation/ # Numerical computation docs
│   ├── MatrixCalculation/  # Matrix operation docs
│   ├── ThreadsProgramming/ # Multi-threading docs
│   └── NeunralNetwork/     # Neural network docs
├── Tool/              # Tool scripts
├── Modernization/     # Modernization improvements
├── *.hpp              # Header file libraries
└── main.cpp           # Example program
```

## Code Example

The `main.cpp` in the project demonstrates a complete Convolutional Neural Network (CNN) example for MNIST handwritten digit recognition:

```cpp
// Create network core
NeunetCore net_core(125, 125, .1l);

// Add network layers
AddLayer<NetLayerConv>(net_core, 20, 5, 5, 1, 1, 0, 0, dNormLearnRate);
AddLayer<NetLayerBN>(net_core, 0, 1, dBNLearnRate, dBNLearnRate);
AddLayer<NetLayerAct>(net_core, NEUNET_RELU);
AddLayer<NetLayerPool>(net_core, NEUNET_POOL_AVG, 2, 2, 2, 2);
// ... more layers

// Load MNIST data
mnist train(train_images, train_labels);
mnist test(test_images, test_labels);

// Train and test
TrainTestThread(net_core, train.elem, train.lbl, ...);
```

## Technical Features

### 1. Im2Col Convolution Implementation
Uses Im2Col (Image to Column) algorithm to optimize convolution operations by converting them to matrix multiplication, improving computational efficiency.

### 2. Winograd Algorithm
Implements Winograd fast convolution algorithm (`winograd.cpp`) to further accelerate convolution computation.

### 3. Memory Management
- Custom memory allocator
- Memory statistics and monitoring
- Memory block management (MemoryBlock)
- Singleton pattern memory factory

### 4. Multi-threading Optimization
- Thread pool manages training tasks
- Asynchronous data loading
- Parallel batch processing

## Development Status

⚠️ **Experimental Stage**

This project is currently in the experimental stage and may undergo significant changes. Recommended for:
- Learning and research purposes
- Neural network experiments
- Understanding neural network implementation principles

## Dependencies

- **Microsoft GDI+** - For image processing and bitmap operations
- C++ compiler (supporting C++11 or higher)
- Windows platform development environment

## Use Cases

### Learning and Education
- Understand low-level neural network implementation
- Learn C++ applications in machine learning
- Study various optimization algorithms (Strassen, Winograd, etc.)

### Experimentation and Research
- Small-scale neural network experiments
- Algorithm performance testing
- Custom network layer development

### Prototype Development
- Rapid neural network prototyping
- Algorithm idea validation
- Model training in CPU environments

## Related Projects

- [neural_net_batch](https://github.com/AuroraKarow/neural_net_batch) - Batch neural network
- [net_decimal](https://github.com/AuroraKarow/net_decimal) - High-precision numerical computation library

## Contributors

- **AuroraKarow** - Project creator and primary maintainer
- **LSK (David262)** - Contributing developer
- **Cataphract (cAtAphrACtCtl)** - Contributing developer

## Summary

TensorLabX is a feature-complete lightweight C++ neural network framework, particularly suitable for:

✅ Learning neural network principles and implementation  
✅ Conducting small-scale machine learning experiments  
✅ Understanding deep learning framework internals  
✅ Rapid prototyping in CPU environments  
✅ Researching and implementing custom algorithms  

The project provides a complete implementation from low-level data structures to high-level neural network APIs, with clear, readable code and detailed documentation, making it an excellent resource for learning and researching neural network implementations.

---

*This documentation is written based on TensorLabX current version (1.30)*
