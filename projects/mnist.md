# How much does a two-pixel shift affect digit recognition?

*Team project · Machine learning · Python and PyTorch*

A fully connected network scored slightly higher on the original MNIST test images. Moving the same digits two pixels to the right reversed the ranking.

## Experiment

We evaluated both trained networks on the same 10,500 test images, then repeated the evaluation with the original labels and shifted pixels. We filled the empty columns on the left with zeros and discarded pixels that crossed the right edge.

| Measurement | Fully connected | Convolutional |
|---|---:|---:|
| Correct predictions on original images | 10,300 | 10,210 |
| Correct predictions after shifting | 8,961 | 9,333 |
| Original accuracy | 98.10% | 97.24% |
| Shifted accuracy | 85.34% | 88.89% |
| Accuracy loss in percentage points | 12.75 | 8.35 |
| Parameters | 1,457,674 | 20,490 |

On the shifted images, the convolutional network classified **372 more digits correctly**. It used about 1/71 as many parameters, though it took longer per epoch on our CPU.

## What the comparison can tell us

The convolutional network lost less accuracy in this experiment. Shared filters can detect a stroke at different positions, which may help explain the result. Shifting can also crop the right edge of a digit, so this test measures more than position sensitivity.

The training schedules differed. The fully connected model trained for 10 epochs with batches of 16 and a learning rate of 0.1. The convolutional model trained for 5 epochs with batches of 64 and a learning rate of 0.01.

## Follow-up experiment

Match the training schedules, repeat each run with several random seeds, and test shifts in all four directions. Report the average drop and its variation across runs, separating images that lose foreground pixels from those that stay intact.
