---
layout: page
title: Cross-Material Generalization for Pore Detection in FDM 3D Printing
permalink: /research/cross-material-pore-detection/
nav: false
description: Ongoing journal extension of WACV 2026.
---

<link rel="stylesheet" href="{{ '/assets/css/academic.css' | relative_url }}">

**Status:** Manuscript in preparation  
**Research support:** U.S. Department of Defense (AFOSR); related WACV paper acknowledges award FA9550-23-1-0725  
**Related publication:** IEEE/CVF WACV 2026

## Research Motivation

Porosity is a major defect in fused deposition modeling (FDM). In-situ visual monitoring offers a way to detect pores during printing, but detectors trained on one filament may not generalize to another. This journal extension of my WACV 2026 work investigates cross-material robustness and the annotation requirements for adapting segmentation models to new materials.

## My Research Contributions

- Develop a cross-material study using annotated printing video frames from two filament types.
- Audit temporal dependence in video data and implement blocked temporal splits with separation between partitions.
- Develop a unified evaluation framework covering instance and semantic segmentation, size-stratified recall, counting error, and morphology.
- Benchmark YOLOv8, YOLOv11, Mask R-CNN, DeepLabV3+, SegFormer, Mask2Former, and SAM2 with LoRA across within-material and cross-material settings.
- Investigate few-shot adaptation using small labeled target-domain subsets.
- Maintain a versioned experimental protocol with documented amendments and multi-seed experiments.

## Current Progress

Model training is complete. Final held-out evaluation, statistical analysis, morphology analysis, annotation agreement assessment, and manuscript preparation are ongoing or planned.

## Technical Areas

Computer vision, instance and semantic segmentation, domain adaptation, few-shot learning, reproducible experimental design, Python, PyTorch, Ultralytics, Hugging Face Transformers, and PEFT/LoRA.

[Back to Research](/research/) · [Publications](/publications/)
