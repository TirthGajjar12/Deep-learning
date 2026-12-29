# Daily Deep Learning Practice

A structured log and roadmap for building strong deep learning fundamentals and hands-on fluency through consistent daily practice.

- **Repository:** https://github.com/TirthGajjar12/Deep-learning.git
- **Start Date:** 2026-12-29
- **Daily Target:** 60–90 minutes (minimum 20 minutes on busy days)

---

## Daily Routine Split

| Block | Time | Focus |
| :--- | :--- | :--- |
| **Theory & Math** | 20 min | Read a concept, derive a formula, or watch a short lecture segment |
| **Hands-on Code** | 35 min | Implement from scratch or train/debug a model in PyTorch / NumPy |
| **Experiment & Review** | 15 min | Change one hyperparameter, compare loss curves, note what happened |
| **Log & Commit** | 10 min | Fill in today's log entry below and commit your work |

---

## 4-Week Practice Roadmap

### Week 1 — Math & Core Mechanics
- [ ] Day 1: Linear algebra refresher (vectors, matrices, dot products, broadcasting in NumPy)
- [ ] Day 2: Derivatives, partial derivatives, gradients, and the chain rule
- [ ] Day 3: Probability, distributions, expectation, variance, and cross-entropy intuition
- [ ] Day 4: Perceptron & logistic regression from scratch in NumPy
- [ ] Day 5: Loss functions (MSE, BCE, Cross-Entropy) and numerical stability
- [ ] Day 6: Gradient descent variants (Batch, SGD, Mini-batch) & learning rate intuition
- [ ] Day 7: Review day — clean up notebooks and summarize key takeaways

### Week 2 — Neural Networks & Backpropagation
- [ ] Day 8: Multi-layer perceptron (MLP) forward pass in NumPy
- [ ] Day 9: Backpropagation by hand and implementation in NumPy
- [ ] Day 10: Activation functions (Sigmoid, Tanh, ReLU, LeakyReLU, GELU, Softmax)
- [ ] Day 11: PyTorch tensors, autograd, and computational graphs
- [ ] Day 12: Custom `Dataset`, `DataLoader`, and clean training/validation loop
- [ ] Day 13: Regularization (L2/weight decay, Dropout, early stopping, data augmentation)
- [ ] Day 14: Optimizers & schedulers (Momentum, Adam, AdamW, cosine annealing)

### Week 3 — Computer Vision & Sequence Models
- [ ] Day 15: Convolutions, padding, stride, and pooling math
- [ ] Day 16: Build and train a CNN on MNIST / Fashion-MNIST / CIFAR-10
- [ ] Day 17: BatchNorm vs LayerNorm and weight initialization (Xavier, He)
- [ ] Day 18: Residual connections (ResNet) & transfer learning with pretrained weights
- [ ] Day 19: Embeddings & word/token representations
- [ ] Day 20: RNN basics and vanishing/exploding gradients
- [ ] Day 21: LSTM / GRU for sequence modeling or text classification

### Week 4 — Attention, Transformers & Production Basics
- [ ] Day 22: Scaled dot-product attention from scratch
- [ ] Day 23: Multi-head self-attention & positional encoding
- [ ] Day 24: Build a mini Transformer block / tiny GPT-style language model
- [ ] Day 25: Tokenization (BPE basics) and fine-tuning a small pretrained model
- [ ] Day 26: Evaluation metrics beyond accuracy (precision, recall, F1, ROC-AUC, confusion matrix)
- [ ] Day 27: Debugging training runs (overfit a single batch, gradient checking, learning rate finder)
- [ ] Day 28: Model saving/loading, inference timing, and reproducible seeds
- [ ] Day 29: Read and summarize one classic paper (e.g., *ResNet*, *Adam*, or *Attention Is All You Need*)
- [ ] Day 30: Capstone mini-project retrospective & plan next 30 days

---

## Progress Tracker

| Day | Date | Topic | Time | Status | Code / Notes |
| :---: | :---: | :--- | :---: | :---: | :--- |
| 1 | 2026-12-29 | Setup & Linear Algebra Refresher | — | In Progress | [Day 1](#day-1--2026-12-29) |

---

## Daily Log Template

Copy the block below for each new day:

```markdown
### Day X — YYYY-MM-DD
- **Topic:**
- **Time Spent:** 0 min
- **Goal for Today:**

#### What I Learned
-

#### What I Coded / Practiced
- File/Notebook:
- Summary:

#### Experiment Results (optional)
| Run | Change Made | Train Loss | Val Loss | Val Metric | Notes |
| :---: | :--- | :---: | :---: | :---: | :--- |
| 1 | Baseline | | | | |

#### Blockers / Questions to Revisit
-

#### Next Session
-
```

---

## Daily Entries

### Day 1 — 2026-12-29
- **Topic:** Repository setup & linear algebra refresher
- **Time Spent:** —
- **Goal for Today:** Initialize daily practice log and review matrix multiplication, shapes, and NumPy broadcasting.

#### What I Learned
-

#### What I Coded / Practiced
- File/Notebook:
- Summary:

#### Experiment Results (optional)
| Run | Change Made | Train Loss | Val Loss | Val Metric | Notes |
| :---: | :--- | :---: | :---: | :---: | :--- |
| 1 | Baseline | | | | |

#### Blockers / Questions to Revisit
-

#### Next Session
- Review derivatives, gradients, and the chain rule (Day 2).

---

## Quick Debugging Checklist

When a model refuses to learn:
1. Check input shapes, dtypes, and target encoding (logits vs probabilities).
2. Verify the data pipeline by plotting/printing a batch of inputs and labels.
3. Try to overfit a single mini-batch to loss near zero.
4. Check learning rate (try `1e-3`, `3e-4`, `1e-4`, `1e-2`).
5. Inspect gradient norms for vanishing (`~0`) or exploding (`nan` / `inf`) gradients.
6. Confirm `model.train()` and `model.eval()` / `torch.no_grad()` are placed correctly.
7. Confirm `optimizer.zero_grad()` runs before `loss.backward()`.
8. Compare against a trivial baseline (e.g., constant prediction or linear model).

## Useful Git Commands

```bash
# Stage and commit today's practice
git add .
git commit -m "Day 1: linear algebra refresher"

# First push to origin
git push -u origin main

# Subsequent pushes
git push
```
