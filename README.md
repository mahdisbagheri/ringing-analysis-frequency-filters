# Ringing Analysis in Frequency Domain Image Filtering

## Overview

This project investigates the **Ringing Artifact** produced by frequency-domain image filtering techniques. The effects of **Ideal Low-Pass Filters** and **Butterworth Low-Pass Filters** are analyzed and compared using several quantitative metrics around image edges.

The goal is to study how filter parameters such as **cutoff frequency** and **Butterworth order** influence ringing behavior and image quality.

---

## Objectives

* Apply frequency-domain low-pass filtering on grayscale images.
* Compare Ideal and Butterworth filters.
* Detect edge regions where ringing artifacts are most noticeable.
* Measure ringing intensity using multiple quantitative metrics.
* Analyze the impact of filter parameters on image quality.

---

## Methods

### Fourier Transform

The input image is transformed into the frequency domain using a 2D Fast Fourier Transform (FFT):

* FFT
* Frequency shifting (`fftshift`)
* Frequency-domain filtering
* Inverse FFT reconstruction

---

### Filters

#### Ideal Low-Pass Filter (ILPF)

A sharp frequency cutoff that completely removes frequencies above a specified radius.

#### Butterworth Low-Pass Filter (BLPF)

A smoother frequency response controlled by:

* Cutoff Frequency (D0)
* Filter Order (n)

Higher orders make the Butterworth filter behave more similarly to the Ideal filter.

---

## Edge-Based Ringing Evaluation

Since ringing artifacts mainly appear around image edges, an edge-band mask is generated using:

1. Sobel edge detection
2. Edge thresholding
3. Distance Transform
4. Edge neighborhood extraction

Metrics are calculated only inside this edge region.

---

## Evaluation Metrics

### 1. Standard Deviation Around Edges

Measures the variation introduced by filtering around image edges.

### 2. Overshoot / Undershoot Metric

Measures the amplitude of oscillations caused by ringing artifacts near edges.

### 3. Negative Energy Metric

Quantifies the accumulated negative deviations (undershoots) introduced by filtering.

---

## Experiment Parameters

### Cutoff Frequencies

```python
[20, 40, 60]
```

### Butterworth Orders

```python
[1, 2, 4]
```

---

## Results

The experiments show that:

* Increasing cutoff frequency reduces ringing artifacts.
* Ideal Low-Pass Filters produce the strongest ringing effects.
* Butterworth filters generate smoother responses and fewer artifacts.
* Lower-order Butterworth filters provide the best trade-off between smoothing and ringing suppression.
* Overshoot/Undershoot is the most informative metric for evaluating ringing artifacts.

---

## Conclusion

The Ideal filter exhibits the highest ringing due to its abrupt frequency transition.

Butterworth filters significantly reduce ringing, especially at lower orders. Increasing cutoff frequency decreases oscillatory artifacts and improves visual quality.

Among all evaluation metrics, the Overshoot/Undershoot metric provides the clearest representation of ringing behavior around image edges.


