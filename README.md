# Industrial Anomaly Detection — a Post-Saturation Survey (in progress)

A systematic survey of **industrial visual anomaly detection** after the
saturation of classic benchmarks: with top methods clustering above 99%
I-AUROC on MVTec AD, where does the field actually stand, and what still
separates methods in practice?

> 📄 **Status:** paper in preparation. This repository will host the public
> materials (scope, taxonomy, extracted metrics) — the manuscript will be
> linked here on release.

## Scope

- **Method families:** embedding-based, normalizing flows, knowledge
  distillation, reconstruction, synthetic-anomaly, diffusion, and
  VLM-based approaches.
- **Benchmarks covered:** MVTec AD, VisA, Real-IAD, MVTec AD 2.
- **Settings:** single-class and multi-class (unified) training.
- **Metrics extracted per method:** I-AUROC, P-AUROC, AU-PRO, I-F1, I-AP,
  latency (ms) and parameter count — because post-saturation, efficiency
  and localisation quality discriminate more than image-level AUROC.
- **Screening:** PRISMA-style inclusion criteria (≥ 2020, results on
  MVTec/VisA, verifiable code or metrics; no reproducible metrics → excluded).

## Why "post-saturation"?

Image-level AUROC on MVTec AD no longer separates the state of the art.
The survey re-reads the field along the axes that still do: robustness on
harder benchmarks (Real-IAD, MVTec AD 2), multi-class unified models,
pixel-level localisation (AU-PRO), and deployment cost (latency/parameters)
— the constraints that decide adoption on real production lines.

## Author

**Sergio Duarte** — Machine Vision & AI Engineer (MSc, University of
Luxembourg); 2.5 years deploying industrial visual-inspection systems in
Luxembourg manufacturing.
Related: [cv-detection-seg-benchmark](https://github.com/andrudebaran7/cv-detection-seg-benchmark) — reproducible detection/segmentation benchmark with Zenodo DOI.

## Citation

Citation entry will be added when the preprint is available.
