# Wzmocnienie nowości — konkretne zmiany w short2.tex

## Zmiana A — Koniec wstępu (zastąpić akapit przy linii 172)

While each of the two compression techniques that constitute the proposed
framework draws on prior work — filter approximation via learned basis
representations \cite{Jaderbergetal, Lebedevetal, Rigamontietal} and sparse
topologies inspired by fast transform algorithms \cite{Alfordetal2019,
PuchalaStokfiszewski2021, RobinettKepner2018} — the novelty of this paper
lies in their systematic integration. Specifically, the contributions are:
(i) a unified end-to-end compression pipeline that jointly addresses
convolutional and fully connected modules within a single procedure,
(ii) a per-layer automated selection of the number of prototype filters
using golden-section search guided by a predefined MAE threshold, which
eliminates manual rank tuning required in prior low-rank approaches, and
(iii) the empirical demonstration that this holistic combination not only
compresses the model by up to $14\times$ but also improves classification
accuracy by approximately $1.2\%$, an effect attributed to the
regularization induced by structural sparsification. The approach is
evaluated on VGG-16 inspired models for CIFAR-10 and CIFAR-100 datasets.

## Zmiana B — Koniec sekcji 4 (zastąpić ostatnie zdanie przy linii 359)

It is worth emphasizing that the proposed framework is more than a simple
concatenation of existing techniques. The convolutional approximation and
the sparse classifier are designed to operate synergistically: the sparse
classifier is trained on the outputs of the already-compressed CNN module,
and both components are fine-tuned jointly (Procedure~1, step~5), which
allows the network to adapt its feature representations to the reduced
classifier topology. Moreover, the automated per-layer prototype count
selection (Procedure~2) removes the need for labor-intensive manual rank
assignments, a practical bottleneck in prior low-rank compression methods
\cite{IdelbayevCarreiraPerpinan}. Together, these design choices form a
holistic compression framework whose combined effect exceeds what either
technique achieves in isolation.

## Zmiana C — Konkluzja (wstawić przed ostatnim zdaniem, ok. linii 678)

The primary contribution of this work is not any single compression
technique in isolation, but the demonstration that their unified
application — systematically addressing both feature extraction and
classification within one coherent pipeline — can simultaneously reduce
model size, lower computational cost, and improve predictive performance
through a regularization effect.
