# Proposed CPU–AMD GPU comparison

Status: plan only. No AMD GPU has been tested in this repository, and no GPU configuration or performance result is claimed. This small MNIST tutorial is a learning workload, not an industry benchmark.

## Question

Can the same JAX training workload run correctly on a verified CPU and a compatible AMD GPU, and how do their measured times differ under a documented setup? Accuracy and timing must both be reported. This small model may not saturate a GPU.

## Before a run

Verify the specific device, operating system and supported JAX/ROCm combination against current vendor documentation. Record the device list and backend reported by JAX; if an intended GPU run falls back to CPU, label it as CPU rather than GPU.

Record the repository commit, CPU and GPU models, memory, OS, Python, JAX and jaxlib versions, driver and ROCm versions, and relevant package versions. Record precision and any environment settings that affect the run. Do not assume the original Colab environment can be reconstructed exactly.

Keep the model, dataset split, batch size, number of steps, initialization seed and data-processing path the same across devices. Record any changes and sources of nondeterminism. The saved tutorial uses a 784-512-512-10 network, batch size 128, eight epochs, step size 0.01 and initialization key 0.

## Measure and validate

Separate first-run compilation and warm-up from steady-state compute time, and report end-to-end time including data loading separately. Use the same timing boundaries on each device. Synchronize JAX results, for example with block_until_ready(), before stopping a timer; otherwise asynchronous dispatch can make timings misleading.

Repeat independent runs, save individual timings and report a median and range rather than one number. Record failures and device availability. Check output shapes and final metrics on both devices; numerical differences are possible, so avoid requiring bitwise identity. The tutorial evaluates the test set each epoch and is not independent real-world validation.

## Result record

For each run: date, commit, device/backend, environment and versions, configuration, warm-up/compile time, steady-state time, end-to-end time, final training and test metrics, repetitions, raw observations and deviations. Do not make a speedup claim until comparable measurements exist.

This plan was prepared with assistant help. It is a proposed next step, not evidence of a completed GPU experiment or AMD approval.
