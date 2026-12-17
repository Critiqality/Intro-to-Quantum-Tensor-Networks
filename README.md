# Intro to Quantum Tensor Networks

An 2-days course on quantum tensor networks for physicists. The course runs on two
self-contained Jupyter notebooks: all figures are embedded, every cell runs top to bottom on
a plain Google Colab runtime, and no local installation is required.

| Lecture | Notebook | Open in Colab |
|---|---|---|
| 1. Foundations | [`01_tensor_networks_foundations.ipynb`](01_tensor_networks_foundations.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/critiqality/Intro-to-Quantum-Tensor-Networks/blob/main/01_tensor_networks_foundations.ipynb) |
| 2. Quantum Circuits and Machine Learning | [`02_tensor_networks_quantum_circuits_and_ml.ipynb`](02_tensor_networks_quantum_circuits_and_ml.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/critiqality/Intro-to-Quantum-Tensor-Networks/blob/main/02_tensor_networks_quantum_circuits_and_ml.ipynb) |

## Instructor Contacts

Cristiano De Nobili: [LinkedIn](https://www.linkedin.com/in/cristiano-de-nobili/), [Personal Website](https://cristianodenobili.com/), cristiano@critiqality.ai

This course was supported by Critiqality: [critiqality.ai](https://www.critiqality.ai/)

## About Lecture 1

**Foundations: from the exponential wall to SVD, MPO and MPS.**

A quantum state of $N$ spins needs $2^N$ numbers, which is impossible beyond roughly 50 spins.
The states Nature actually prepares, however, occupy a vanishingly small corner of that space,
and the name of that corner is low entanglement. This lecture builds the data structure that
stores exactly that corner.

We start from tensors, diagrammatic notation and contraction, then introduce the bond
dimension as an entanglement budget. The Singular Value Decomposition arrives as the one tool
behind everything that follows, together with the Eckart-Young theorem that makes truncation
optimal rather than merely convenient. We then measure, rather than assert, why tensor
networks work: the entanglement entropy of a random state against the ground state of the
transverse field Ising model, the area law, and the central charge read straight off a
spectrum of singular values. The second half builds Matrix Product Operators and Matrix
Product States from scratch, closing with canonical forms and gauge freedom. The applied
payoff is a neural network layer compressed 32 times by an MPO at no loss of accuracy, which
is the mechanism behind recent work on compressing large language models.

Needs only `numpy`, `scipy`, `matplotlib`, `scikit-learn` and `torch`.

## About Lecture 2

**Quantum circuits and machine learning.**

Tensor networks give a quantum circuit its shape, and they also give you the means to simulate
it. This lecture covers both directions.

We use PennyLane's `qml.MPS` and `qml.TTN` templates to turn tensor network diagrams into
variational circuit ansatze, then verify numerically that the architecture caps the
entanglement the circuit can generate: a block on $k$ wires can never exceed $k/2$ bits across
any cut. We look at why the shape matters for training, measuring how gradient variance decays
with qubit number for tree, chain and generic ansatze, and what causal cones have to do with
barren plateaus. A complete variational classifier is trained on the bars and stripes dataset.
We then turn the idea around and use tensor networks as circuit simulators with
`default.tensor`, reaching 200 qubits in a fraction of a second and watching the method break
exactly where entanglement grows. The lecture closes with a Matrix Product State classifier
built from scratch in PyTorch that reads handwritten digits, with no quantum computer involved
at any point.

Needs `pennylane` (installed by the first cell) plus `numpy`, `matplotlib` and `torch`.

## Other Information

If you're finishing up your PhD or postdoc and are interested in working in the deep tech sector in Europe, check out [Phase Transition](https://phase-transition.eu/): it's a dynamic map of the science-based startup ecosystem. It's the perfect place to find European deep tech companies where your scientific expertise really matters. You can follow this project also subscribing to its [newsletter](https://joinphasetransition.substack.com/).

## License

This course is released under the [MIT License](LICENSE).
© 2026 Critiqality S.r.l. Course created by Cristiano De Nobili.

If you reuse or adapt it, please credit *"Intro to Quantum Tensor Networks" by Cristiano De Nobili, Critiqality*.
Third-party figures, where present, remain under their original licences.
