---
title: "[선형대수 #2] 내적, 길이, 각도 — 한영 용어 정리 (dot product, norm, orthogonal)"
date: 2026-12-02 19:00:00 +0900
categories: [TIL, Linear Algebra]
tags: [linear-algebra, dot-product, vocabulary, strang]
series: linear-algebra
series_order: 2
group: concept
group_order: 2
math: true
description: 스트랭 선형대수 1장의 내적·길이·각도 개념을 영어 용어와 함께 정리하고, dot product와 inner product의 차이를 짚어본 노트
---

{% include series-nav.html series="linear-algebra" %}

스트랭의 *Introduction to Linear Algebra*와 MIT 18.06 강의를 같이 보면서 공부하고 있는데, 한국어 교재와 영어 강의를 오가다 보니 같은 개념이 두 가지 이름으로 들려서 헷갈렸다. 그래서 1.2절(내적으로부터의 길이와 각도)에 나오는 용어를 한영 병기로 먼저 정리했다.

## 용어 표

| 한국어 | English | 기호 / 비고 |
|---|---|---|
| 내적 | **dot product** | $\mathbf{v}\cdot\mathbf{w}$ |
| 내적 | **inner product** | $\mathbf{v}^T\mathbf{w}$, $\langle \mathbf{v},\mathbf{w}\rangle$ |
| 길이 | **length**, **norm** | $\lVert\mathbf{v}\rVert$ — "norm of v" |
| 단위벡터 | **unit vector** | 길이가 1인 벡터 |
| 정규화 | **normalize** | $\mathbf{v}/\lVert\mathbf{v}\rVert$ |
| 각도 | **angle** | $\theta$ — "theta" |
| 직교, 수직 | **orthogonal**, perpendicular | 내적이 0 |
| 코시-슈바르츠 부등식 | **Cauchy–Schwarz inequality** | $\lvert\mathbf{v}\cdot\mathbf{w}\rvert \le \lVert\mathbf{v}\rVert\,\lVert\mathbf{w}\rVert$ |
| 삼각 부등식 | **triangle inequality** | $\lVert\mathbf{v}+\mathbf{w}\rVert \le \lVert\mathbf{v}\rVert+\lVert\mathbf{w}\rVert$ |

## dot product와 inner product는 뭐가 다를까

- **dot product**는 보통 $\mathbb{R}^n$의 벡터에서 성분끼리 곱해 더하는 계산을 가리킨다.
- **inner product**는 같은 성질을 만족하는 곱을 통틀어 부르는 더 넓은 개념이라, 함수나 복소수 벡터에도 정의된다.
- 지금 단계에서는 같은 것으로 생각해도 된다. 영어 자료에서는 `v · w`, `vᵀw`, `⟨v, w⟩` 세 표기가 섞여 나온다.

## 숫자로 한 번 확인

$\mathbf{v}=(1,2,3)$, $\mathbf{w}=(4,5,6)$일 때:

- 내적: $\mathbf{v}\cdot\mathbf{w} = 4+10+18 = 32$
- 길이: $\lVert\mathbf{v}\rVert = \sqrt{14} \approx 3.742$
- 각도: $\cos\theta = \dfrac{32}{\sqrt{14}\sqrt{77}} \approx 0.975$, 즉 $\theta \approx 12.93^\circ$

```python
import numpy as np

v = np.array([1, 2, 3])
w = np.array([4, 5, 6])

dot = v @ w                                   # 32
cos_theta = dot / (np.linalg.norm(v) * np.linalg.norm(w))
print(np.degrees(np.arccos(cos_theta)))       # 약 12.93
```

## 로보틱스에서는

내적은 두 방향이 얼마나 같은 쪽을 향하는지 재는 도구다. 로봇 팔이 목표 방향을 향하고 있는지, 센서의 방향 벡터가 기준 방향과 얼마나 벌어졌는지를 `cos θ` 하나로 판단할 수 있다.

아래 그림에서 사례를 골라 직접 움직여 볼 수 있다. 목표점 조향에서는 목표가 로봇 앞인지(내적의 부호), 센서 시야각에서는 물체가 시야 안인지(cos θ와 기준값 비교)를 본다.

<iframe src="/assets/demos/dot-cross-robotics.html" title="로봇 코드 속 내적과 외적 사례" loading="lazy" style="width:100%;height:1250px;border:1px solid rgba(127,127,127,.35);border-radius:8px;"></iframe>

## 배운 점

- 같은 개념이라도 한국어와 영어 용어를 짝지어 두면 영어 강의가 훨씬 잘 들린다.
- dot product는 계산, inner product는 그 계산을 일반화한 개념이라고 구분해 두면 뒤 장에서 덜 헷갈린다.
- 직교는 "내적이 0"이라는 한 줄로 외우면 된다. 4장 직교성에서 다시 만난다.

## 🇺🇸 Summary

A vocabulary note for Section 1.2 of Strang's *Introduction to Linear Algebra* (lengths and angles from dot products), pairing Korean terms with their English equivalents: dot product / inner product, length / norm, unit vector, normalize, orthogonal, and the Cauchy–Schwarz and triangle inequalities. It explains that "dot product" usually means the componentwise sum of products in $\mathbb{R}^n$, while "inner product" is the general concept that also covers functions and complex vectors — treated as the same thing for now. A worked example with $\mathbf{v}=(1,2,3)$ and $\mathbf{w}=(4,5,6)$ gives a dot product of 32 and an angle of about 12.93°, with a short NumPy check and a one-line robotics connection (using $\cos\theta$ to test whether two directions align).
