---
layout: post
title: "Python & Data Analysis — VO₂max & Physiological Thresholds"
date: 2026-04-14
order: 1
description: "A Python analysis of breath-by-breath gas exchange data that finds the gas exchange threshold and respiratory compensation point and plots them against VO₂max."
categories: [Python, Kinesiology]
tags: [python, matplotlib, numpy, pandas, VO2max, data analysis]
---
As part of KNES 381 (Computer Applications in Kinesiology) at the University of Calgary, I developed a Python script that analyzes a VO₂ dataset to identify key physiological thresholds. The dataset was sourced from Kaggle and processed using NumPy, Pandas, and Matplotlib.

---

## What is VO₂max?

VO₂max is the maximum rate at which the body can take up and use oxygen during intense exercise. It is the gold-standard measure of cardiorespiratory fitness and a strong predictor of endurance performance: a higher VO₂max means the heart, lungs and muscles can deliver and use more oxygen.

Alongside VO₂max, two critical thresholds help paint a fuller picture of an athlete's aerobic profile:

- **GET (Gas Exchange Threshold)** — the point where VCO₂ begins rising non-linearly relative to VO₂, signaling the transition from aerobic to mixed energy metabolism. Identified via the V-slope method.
- **RCP (Respiratory Compensation Point)** — where FECO₂ drops after its plateau, indicating the onset of hyperventilation and the upper limit of sustainable high-intensity effort.

Understanding where these thresholds fall relative to VO₂max allows coaches and clinicians to design precise training zones and assess an athlete's readiness for competition.

---

## The Analysis

The script processes breath-by-breath gas exchange data and programmatically plots VO₂ over time, marking GET and RCP as vertical reference lines. A second figure plots FECO₂ and VCO₂ against VO₂ to visualize the gas exchange dynamics that define each threshold.

All charts update automatically when the underlying data or threshold values are changed.

**Tools used:** Python, NumPy, Pandas, Matplotlib, Kaggle Notebooks

---

## Notebook

The full notebook is embedded below. If it doesn't load, you can [open it on Kaggle](https://www.kaggle.com/code/joaopelinca/vo2-script-ipynb).

<iframe src="https://www.kaggle.com/embed/joaopelinca/vo2-script-ipynb?kernelSessionId=311669436" height="800" style="display: block; margin: 0 auto; width: 100%; max-width: 950px; border: 0;" loading="lazy" title="VO₂max analysis notebook (vo2_script.ipynb)"></iframe>
