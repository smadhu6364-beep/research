# Research

Peer-reviewed papers and writing by Madhu Sudhan (published as "Madhu Sudhan"; ORCID [0009-0004-6883-9969](https://orcid.org/0009-0004-6883-9969)), co-authored with Kruthik Jadhav (New York University, corresponding author on both papers). Both papers study one question: do near-perfect scores on the Juliet vulnerability benchmark mean anything?

## Peer-reviewed papers

### 1. Rethinking Juliet: Label Validity, Structural Shortcuts, and Transfer in Learned Vulnerability Detection
K. Jadhav and M. Sudhan, *IEEE Access*, vol. 14, 2026. Open access (CC BY 4.0).

- DOI: [10.1109/ACCESS.2026.3764936](https://doi.org/10.1109/ACCESS.2026.3764936)
- IEEE Xplore: [document 11851835](https://ieeexplore.ieee.org/document/11851835/)
- PDF: [accepted author version](papers/Jadhav_Sudhan_2026_Rethinking_Juliet_IEEE_Access_accepted.pdf) (final files submitted to IEEE; the typeset version of record is on Xplore)

**What it found.** A common regex recipe for building Juliet's function-level dataset silently drops most vulnerable C/C++ functions and creates a fourfold length gap between classes. After re-labelling every function against Juliet's own flaw manifest, the length gap disappears (length-only accuracy 0.633 vs 0.615 majority class), yet a TF-IDF Random Forest still reaches F1 0.987 with whole template families held out, and CodeBERT/GraphCodeBERT reach 0.992/0.991. None of it transfers: on 2,732 real functions from the Devign test set, every model scores between 0.003 and 0.278 F1. Juliet works as a unit test for a detector, not as evidence of real-world detection.

```bibtex
@article{jadhav2026rethinking,
  author  = {Jadhav, Kruthik and Sudhan, Madhu},
  title   = {Rethinking Juliet: Label Validity, Structural Shortcuts, and Transfer in Learned Vulnerability Detection},
  journal = {IEEE Access},
  volume  = {14},
  year    = {2026},
  doi     = {10.1109/ACCESS.2026.3764936}
}
```

### 2. Benchmark Artefacts in Automated Vulnerability Detection: A Diagnostic Study of the Juliet C/C++ Test Suite
K. Jadhav and M. Sudhan, *2026 10th Cyber Security in Networking Conference (CSNet)*, short paper.

- IEEE Xplore: [document 11811344](https://ieeexplore.ieee.org/document/11811344/)
- Full text: on IEEE Xplore only (copyright held by IEEE).

**What it found.** On a deduplicated Juliet C/C++ set (91,619 unique functions), a one-feature classifier on code length alone scored 99.25% accuracy, and a TF-IDF Random Forest, CodeBERT, GraphCodeBERT and a hybrid all sat at or near a perfect score. Three artefacts separate the classes without reading the code: length, data-flow function names, and FLAW/FIX comments. On 35 hand-written functions from outside the benchmark, the model labelled every safe function vulnerable (18/35 correct, not distinguishable from chance), and its attention weights did not explain its predictions. The IEEE Access paper above is the extended follow-up, with corrected labels.

```bibtex
@inproceedings{jadhav2026artefacts,
  author    = {Jadhav, Kruthik and Sudhan, Madhu},
  title     = {Benchmark Artefacts in Automated Vulnerability Detection: A Diagnostic Study of the Juliet {C/C++} Test Suite},
  booktitle = {2026 10th Cyber Security in Networking Conference (CSNet)},
  publisher = {IEEE},
  year      = {2026},
  note      = {IEEE Xplore document 11811344}
}
```

## Writing

- [How We Caught an LLM Scoring Bug and Fixed It Without Compromising Our Research](https://hackernoon.com/how-we-caught-an-llm-scoring-bug-and-fixed-it-without-compromising-our-research), HackerNoon, 11 Oct 2026, with Kruthik Jadhav.
- [A Journal Asked for Three Seeds. We Had a Laptop and €0](https://hackernoon.com/a-journal-asked-for-three-seeds-we-had-a-laptop-and-euro0), HackerNoon, Nov 2026, with Kruthik Jadhav.

## Code

- [public-reproducible-benchmark](https://github.com/smadhu6364-beep/public-reproducible-benchmark): LLM risk-register benchmark (three LLMs, three prompting strategies, 21 real planning documents).
