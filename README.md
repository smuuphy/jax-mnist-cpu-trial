# JAX MNIST CPU trial

A small, reproducible learning artifact based on the JAX Authors' neural-network tutorial. The notebook uses JAX for the model and updates, and PyTorch/torchvision for MNIST data loading. This is a tutorial run, not an original model or a production benchmark.

## Artifact

[JAX_MNIST_CPU_trial.ipynb](JAX_MNIST_CPU_trial.ipynb) contains the tutorial code and the saved outputs from an eight-epoch run. The trained weights were not saved.

The tutorial configuration uses a fully connected 784-512-512-10 network, step size 0.01, batch size 128, eight epochs, and a JAX initialization key of 0. These settings describe the saved tutorial run, not a tuned experiment.

[BENCHMARK_PLAN.md](BENCHMARK_PLAN.md) describes a proposed CPU–AMD GPU comparison. It is a plan, not a completed GPU test.

[RUN_REPORT.md](RUN_REPORT.md) transcribes the saved CPU run's epoch metrics and explains their limits.


## Observed run

On December 23, 2026, the notebook was run in a hosted Google Colab CPU runtime with Python 3.12.3. No GPU was used. The final printed training accuracy was 0.9733 and test accuracy was 0.9662. These are MNIST tutorial metrics from one run; the test set is evaluated each epoch, so this is not independent real-world validation.

## Reproduce

Open the notebook in a Jupyter-compatible environment or Colab and select a CPU runtime. It requires compatible JAX, NumPy, PyTorch and torchvision installations. The data-loading cell downloads public MNIST data to temporary storage. Run the cells in order and inspect the output. Package versions were not locked for the original hosted run, so results and compatibility may vary. The notebook's installation cell was not run in the saved trial.

## Provenance and scope

The source is the JAX Authors' [Training a simple neural network, with PyTorch data loading](https://github.com/jax-ml/jax/blob/main/docs/notebooks/Neural_Network_and_Data_Loading.ipynb). The notebook retains its Copyright 2018 The JAX Authors notice and Apache-2.0 license header; the license text is included in this repository. The saved execution and this documentation were prepared with assistant help. The upstream authors wrote the tutorial; this repository records a learning run, not a claim of original authorship.

No AMD accelerator was tested here. A future GPU comparison would need a verified device, pinned environment, repeated runs and a documented timing method before drawing performance conclusions.
