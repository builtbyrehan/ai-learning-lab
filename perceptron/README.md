# Perceptron Learning Notebook

A complete, beginner-friendly, and exam-focused learning resource covering the **Perceptron**, its mathematics, training process, logic-gate implementation, limitations, and a small Multi-Layer Perceptron solution for XOR.

This repository is designed to document and preserve my learning progress in **Artificial Intelligence**, **Machine Learning**, and **Artificial Neural Networks**.

---

## Project Overview

The perceptron is the simplest artificial neuron and one of the foundational concepts behind neural networks.

This project explains the perceptron from both:

- theoretical perspective,
- mathematical perspective,
- exam perspective,
- and programming perspective.

The notebook progresses from basic binary classification to perceptron training and finally to a small multi-layer network for XOR.

---

## Learning Objectives

After studying this notebook, you should be able to:

- explain what a perceptron is,
- describe why perceptrons are used,
- understand inputs, weights, bias, weighted sum, and activation functions,
- solve basic perceptron numericals,
- calculate prediction error,
- update weights and bias,
- implement AND and OR gates,
- explain why a single perceptron cannot solve XOR,
- understand the role of hidden layers,
- and implement a simple XOR Multi-Layer Perceptron in Python.

---

## Topics Covered

### Perceptron Fundamentals

- Definition of perceptron
- Purpose of perceptron
- Binary classification
- Inputs and features
- Weights and their importance
- Bias and decision threshold
- Weighted sum
- Step activation function

### Mathematical Concepts

- Perceptron output formula
- Error calculation
- Weight-update rule
- Bias-update rule
- One-step training numerical
- Forward propagation

### Logic Gates

- AND gate using a perceptron
- OR gate using a perceptron
- NAND gate concept
- XOR limitation

### Multi-Layer Perceptron

- Why XOR is not linearly separable
- Hidden-layer concept
- XOR decomposition
- OR + NAND + AND solution
- Python implementation of XOR using multiple perceptrons

### Programming

- Basic perceptron output program
- Perceptron training step
- Generic `Perceptron` class
- Trainable perceptron for the AND dataset
- XOR Multi-Layer Perceptron implementation

### Exam and Viva Preparation

- Important formulas
- Common viva questions
- Difference between output calculation and training questions
- Practice questions
- Key limitations of a single perceptron

---

## Core Perceptron Formula

The weighted sum is:

```math
z = \sum w_i x_i + b
```

The step activation function is:

```math
y =
\begin{cases}
1, & z > 0 \\
0, & z \leq 0
\end{cases}
```

The prediction error is:

```math
e = t - y
```

The weight-update rule is:

```math
w_i^{new} = w_i^{old} + \eta e x_i
```

The bias-update rule is:

```math
b^{new} = b^{old} + \eta e
```

where:

- `x` represents inputs,
- `w` represents weights,
- `b` represents bias,
- `t` represents target output,
- `y` represents predicted output,
- `e` represents error,
- and `η` represents learning rate.

---

## Repository Structure

```text
perceptron-learning/
│
├── perceptron_complete_learning_notebook.ipynb
├── README.md
├── requirements.txt
└── LICENSE
```

---

## Main Notebook

The main learning resource is:

```text
perceptron_complete_learning_notebook.ipynb
```

It contains:

- complete theory,
- solved numericals,
- Python code,
- logic-gate implementations,
- XOR explanation,
- exam notes,
- viva questions,
- and practice problems.

---

## How to Run the Notebook

### Option 1: Jupyter Notebook

Install Jupyter:

```bash
pip install notebook
```

Start Jupyter Notebook:

```bash
jupyter notebook
```

Then open:

```text
perceptron_complete_learning_notebook.ipynb
```

### Option 2: JupyterLab

Install JupyterLab:

```bash
pip install jupyterlab
```

Run:

```bash
jupyter lab
```

### Option 3: Visual Studio Code

1. Install Python.
2. Install the Python extension in VS Code.
3. Install the Jupyter extension.
4. Open the notebook file.
5. Select a Python kernel.
6. Run the cells one by one.

### Option 4: Google Colab

1. Open Google Colab.
2. Select **Upload Notebook**.
3. Upload the `.ipynb` file.
4. Run all cells.

---

## Requirements

This project uses only standard Python features.

Recommended environment:

```text
Python 3.9+
Jupyter Notebook or JupyterLab
```

A minimal `requirements.txt` may contain:

```text
notebook
jupyterlab
```

---

## Key Learning Insight

A perceptron is not just a mathematical formula.

It is a decision-making model that:

1. receives inputs,
2. assigns importance using weights,
3. adjusts the threshold using bias,
4. calculates a weighted sum,
5. applies an activation function,
6. predicts a class,
7. compares prediction with the target,
8. and updates its parameters when the prediction is wrong.

---

## Important Limitation

A single perceptron can solve only **linearly separable** problems.

It can solve:

- AND
- OR

It cannot solve:

- XOR

XOR requires multiple perceptrons and at least one hidden layer.

---

## XOR Idea

The XOR problem can be decomposed as:

```math
XOR = (OR) \; AND \; (NAND)
```

The notebook demonstrates this using:

- one hidden neuron for OR,
- one hidden neuron for NAND,
- and one output neuron for AND.

---

## Skills Demonstrated

This repository demonstrates learning in:

- Artificial Intelligence
- Machine Learning fundamentals
- Artificial Neural Networks
- Binary classification
- Mathematical modeling
- Python programming
- Jupyter Notebook documentation
- Logic-gate implementation
- Model training concepts
- Technical communication

---

## Intended Audience

This project is suitable for:

- AI and Machine Learning beginners,
- undergraduate Computer Science students,
- exam preparation,
- viva preparation,
- professors reviewing foundational understanding,
- recruiters evaluating learning consistency,
- and students building a GitHub learning portfolio.

---

## Future Improvements

Possible future extensions include:

- graphical decision-boundary visualization,
- perceptron training history plots,
- comparison with logistic regression,
- NumPy-based implementation,
- scikit-learn perceptron comparison,
- sigmoid and ReLU activation functions,
- backpropagation,
- and a complete neural-network implementation from scratch.

---

## Author

**Muhammad Rehan**  
Software Engineer specializing in AI Engineering

GitHub: [builtbyrehan](https://github.com/builtbyrehan)

LinkedIn: [Muhammad Rehan](https://www.linkedin.com/in/muhammad-rehan-35b670387)

---

## Academic Purpose

This repository was created to preserve and demonstrate my learning journey in perceptrons and foundational neural-network concepts.

The work focuses on understanding, mathematical reasoning, implementation, and exam-oriented preparation rather than only using pre-built libraries.

---

## License

This project may be used for educational and learning purposes.

Consider adding an MIT License to the repository.

---



