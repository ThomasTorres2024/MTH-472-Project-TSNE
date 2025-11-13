I was on the bus when I wrote this I didn't want to write tex on my phone on overleaf

# Dataset Description
Facial recognition is a supervised learning problem in Machine Learning. An eigenface dataset consists of $m$ images. Each image is square and of size $n \times n$ and is stored as a vector $x_{i} \in \mathbb{R}^{n^2}$. Each pixel out of the $n^2$ pixels is a feature of the dataset.  

Let $A \in \mathbb{R}^{m \times n}$ be the eigenface dataset of the form 
$$A=\{\vec{x_{1}},\vec{x_{2}},\cdots,\vec{x_{m}} \}$$
Each image is grey-scale. 

Provide image example(s)

---
# PCA Part 
Compute the mean vector as the sum of the images:
$$\vec{\mu}= \frac{1}{m} \sum_{i=1}^m \vec{x_{i}}$$
Subtract $\vec{\mu}$ from each column of $A$.  