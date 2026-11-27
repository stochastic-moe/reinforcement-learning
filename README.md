# Reinforcement Learning

Runnable notebooks on reinforcement learning, starting with Sutton and Barto’s textbook experiments and extending to research papers and independent experiments.

## Multi-armed bandits

- [Greedy action selection on the 10-armed Gaussian testbed](multi-armed-bandits/01-greedy-gaussian-testbed.ipynb) uses sample-average updates and plots average reward and optimal-action percentage across 2,000 runs.

Next experiments will cover epsilon-greedy exploration and constant step sizes. Future topics can sit alongside `multi-armed-bandits/`, with topic-specific paper notes under a `papers/` subfolder as they are added.

## Run locally

In your active Python environment, install the notebook dependencies.

```sh
python -m pip install numpy matplotlib ipykernel
```

Open the notebook in VS Code, select that Python environment as the kernel, and choose **Run All**.

## Reference and license

Richard S. Sutton and Andrew G. Barto (2018). *Reinforcement Learning: An Introduction*, 2nd ed., Chapter 2, §§2.2–2.4. [The MIT Press](https://mitpress.mit.edu/9780262039246/reinforcement-learning/).

The [MIT License](LICENSE) covers original repository material. Third-party publications retain their respective terms.
