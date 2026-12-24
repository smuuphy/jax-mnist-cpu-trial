# Saved CPU tutorial run

This report transcribes the output saved in [JAX_MNIST_CPU_trial.ipynb](JAX_MNIST_CPU_trial.ipynb). It is one execution of the JAX Authors' MNIST tutorial, not an original model or a hardware benchmark.

## Context

The saved run used a hosted Google Colab CPU runtime with Python 3.12.3 on December 23, 2026. No GPU was used. The tutorial configuration was a 784-512-512-10 fully connected network, step size 0.01, batch size 128, eight epochs, and JAX initialization key 0. Exact package versions were not captured; trained weights were not saved.

## Printed output

Accuracies are rounded to four decimal places; times are the seconds printed by the notebook. Epoch numbering starts at zero.

| Epoch | Training accuracy | Test accuracy | Printed seconds |
| ---: | ---: | ---: | ---: |
| 0 | 0.9134 | 0.9169 | 8.98 |
| 1 | 0.9359 | 0.9354 | 9.07 |
| 2 | 0.9475 | 0.9462 | 6.22 |
| 3 | 0.9560 | 0.9526 | 6.57 |
| 4 | 0.9620 | 0.9576 | 7.63 |
| 5 | 0.9663 | 0.9607 | 6.01 |
| 6 | 0.9701 | 0.9639 | 7.07 |
| 7 | 0.9733 | 0.9662 | 7.65 |

## Interpretation and limits

Training and test accuracy both rose over the printed epochs. At the last epoch the rounded training–test gap was about 0.0071. These are tutorial metrics from one run; the test set was evaluated each epoch, so this is not an independent real-world validation or evidence of generalization beyond MNIST.

The notebook starts its timer before the minibatch iteration and stops it after the update loop, before calculating the printed accuracies. The loop includes data iteration and may include setup or compilation. It does not explicitly synchronize the backend in the timed section. These single-run times are not controlled measurements and should not be used for CPU–GPU comparisons.

See the [README](README.md) for reproduction and provenance, and [BENCHMARK_PLAN.md](BENCHMARK_PLAN.md) for a proposed comparison protocol. No AMD GPU test or result is claimed. This report was prepared with assistant help from the saved notebook output.
