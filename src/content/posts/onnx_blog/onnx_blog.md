---
title: "Making models smaller, faster and still smart"
published: 2026-01-08
description: How ONNX quantization shrinks models, speeds inference keeping accuracy in production.
tags: [ONNX, Quantization, Optimization, Deployment]
category: Machine Learning
draft: false
---

## Introduction

As deep learning systems move from research notebooks into production environments, a familiar tension emerges: models keep getting larger, but deployment constraints - latency, memory, power - stay stubbornly finite. Quantization is one of the most effective ways to resolve this tension, and within the cross-framework ecosystem, ONNX quantization has become a practical, engineering-first solution.

ONNX (Open Neural Network Exchange) defines a common representation for machine learning models, enabling them to move cleanly between training frameworks and inference runtimes. Quantization in ONNX focuses on transforming high-precision floating-point models into lower-precision equivalents - most commonly INT8 - while preserving as much accuracy as possible.

This post walks through the why, what, and how of ONNX quantization, with an emphasis on production realities rather than academic abstractions.

---

## What Quantization Actually Does

At its core, quantization replaces floating-point arithmetic with integer arithmetic. A typical FP32 tensor is represented as:

```text
x_fp32 ∈ ℝ
```

Quantization maps it to an integer domain:

```text
x_int8 = round(x_fp32 / scale) + zero_point
```

Where:
- `scale` maps real values to integer ranges
- `zero_point` ensures zero is exactly representable

During inference, integer matrix multiplications dominate, followed by inexpensive rescaling operations. Modern CPUs, NPUs, and edge accelerators are heavily optimized for this pattern.

The result:
- ~4x smaller model size
- Lower memory bandwidth
- Significantly faster inference on supported hardware

---

## Why ONNX Is a Natural Home for Quantization

Quantization can be done inside training frameworks like PyTorch or TensorFlow, but ONNX offers a crucial advantage: separation of concerns.

- Training remains framework-specific
- Quantization becomes deployment-specific
- Inference runtimes (ONNX Runtime, TensorRT, OpenVINO) consume the same artifact

ONNX quantization operates directly on the computation graph, rewriting operators, inserting quantize/dequantize nodes, and optionally folding constants. This makes it reproducible, inspectable, and framework-agnostic.

---

## Types of Quantization in ONNX

### 1. Dynamic Quantization

Dynamic quantization quantizes weights ahead of time but quantizes activations at runtime.

Characteristics:
- No calibration dataset required
- Minimal accuracy risk
- Best suited for transformer-style models (GEMM-heavy)

Tradeoff:
- Activations still incur runtime quantization overhead

This is often the first choice when converting NLP or recommendation models.

---

### 2. Static Quantization (Post-Training Quantization)

Static quantization quantizes both weights and activations ahead of time using a calibration dataset.

Characteristics:
- Requires representative calibration data
- Produces fully INT8 graphs
- Maximizes inference performance

Tradeoff:
- Accuracy depends on calibration quality
- Slightly more setup complexity

This is the preferred approach for CNNs and vision models deployed at scale.

---

### 3. Quantization-Aware Training (QAT)

In QAT, quantization effects are simulated during training so the model learns to compensate.

ONNX itself does not train models, but it can consume QAT-exported graphs produced by frameworks.

Characteristics:
- Highest INT8 accuracy
- Training cost is higher
- Best for accuracy-critical deployments

---

## How ONNX Quantization Works Internally

When quantizing a model, ONNX tooling performs several graph-level transformations:

1. Weight quantization
   - FP32 initializers -> INT8 + scale/zero_point
2. Operator rewriting
   - MatMul / Conv -> QLinearMatMul / QLinearConv
3. Quantize/Dequantize (QDQ) insertion
   - Explicit boundaries between integer and float domains
4. Optional graph optimizations
   - Constant folding, redundant QDQ elimination

The resulting graph makes precision transitions explicit, which is critical for correctness and debuggability.

---

## Accuracy Considerations

Quantization is not free. The main sources of error are:
- Outlier activation ranges
- Poor calibration data
- Per-tensor quantization where per-channel is needed

ONNX supports per-channel weight quantization, which is often essential for convolutional layers. In practice, most accuracy regressions can be traced back to calibration that does not reflect real inference distributions.

---

## Deployment Reality

Quantized ONNX models shine when paired with optimized runtimes:
- ONNX Runtime (CPU, CUDA, TensorRT EPs)
- Edge accelerators with INT8 support
- Server CPUs with AVX2 / VNNI

However, performance gains depend on:
- Operator coverage in INT8
- Runtime execution provider
- Hardware instruction support

Quantization is not a silver bullet - but when aligned with the target runtime, it is one of the highest-ROI optimizations available.

---

## Closing Thoughts

ONNX quantization sits at the intersection of model optimization and system engineering. It does not change what your model knows - only how efficiently that knowledge is executed. By operating at the graph level, ONNX makes quantization explicit, portable, and production-friendly.

For teams deploying models across heterogeneous environments, ONNX quantization is less about squeezing benchmarks and more about enforcing predictable, repeatable inference behavior - a property that matters far more once models leave the lab.

If you want to go deeper next, the natural follow-ups are:
- QDQ vs QLinear operator tradeoffs
- Calibration strategies that actually work
- Quantization failure modes in transformers vs CNNs
