# Learning Rate Effect on MNIST

Trains a logistic regression classifier on MNIST with four different learning rates (0.0001, 0.01, 0.1, 1.0) and plots all loss curves simultaneously to show the trade-off between convergence speed and stability.

## Key findings
| Learning Rate | Final Accuracy |
|---|---|
| 0.0001 | 90.2% — stable but very slow |
| 0.01 | 97.7% — solid balance |
| 0.1 | 99.0% — fast convergence |
| 1.0 | ~99% — fast but risky on complex nets |

## What's covered
- Binary MNIST classification (digit 0 vs rest)
- Gradient descent from scratch
- Multi-curve loss plot across all learning rates
- Accuracy evaluation per learning rate

## Tech
Python, NumPy, Matplotlib, TensorFlow (MNIST loading only)

## Run
```bash
jupyter notebook learning_rate_effect_on_mnist.ipynb
```
