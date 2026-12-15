---
title: "[선형대수 기초] 삼각함수, 역삼각함수, 기호 정리 (계속 업데이트)"
date: 2026-12-15 16:35:00 +0900
categories: [TIL, Linear Algebra]
tags: [linear-algebra, trigonometry, atan2, notation]
series: linear-algebra
series_order: 5
group: basics
group_order: 1
math: true
description: 선형대수를 공부하며 여러 장에 반복해서 나오는 cos·sin·tan, acos·atan·atan2를 고르는 법, 그리스 문자와 기호를 한곳에 모은 참고용 글
---

{% include series-nav.html series="linear-algebra" %}

선형대수를 공부하다 보면 삼각함수와 기호가 장마다 다시 나온다. 매번 찾아보지 않도록 한곳에 모아 두고, 새로 나올 때마다 이 글에 추가한다.

## 삼각함수: 길이 1인 화살표로 보기

원점에서 길이 1인 화살표를 각도 θ만큼 들어 올리면 끝점이 $$(\cos\theta,\ \sin\theta)$$다.

| 함수 | 구하는 것 | 한 줄로 |
|---|---|---|
| cos θ | 끝점의 x 좌표 | 기준 방향(옆, 앞)으로 얼마나 |
| sin θ | 끝점의 y 좌표 | 수직 방향(위, 왼쪽)으로 얼마나 |
| tan θ | sin ÷ cos | 얼마나 가파른가 (기울기) |

- 화살표 길이가 r이면 각각 r을 곱한다. tan은 비율이라 길이와 상관없다.
- 로봇 기준으로 보면 cos는 앞으로, sin은 왼쪽으로 간 양이다.
- 90°에서 tan은 무한대다. 옆으로 0만큼 가면서 올라가니 기울기를 정할 수 없다.

| θ | cos | sin | tan |
|---|---|---|---|
| 0° | 1 | 0 | 0 |
| 30° | 0.87 | 0.5 | 0.58 |
| 45° | 0.71 | 0.71 | 1 |
| 60° | 0.5 | 0.87 | 1.73 |
| 90° | 0 | 1 | ∞ |
| 120° | −0.5 | 0.87 | −1.73 |
| 180° | −1 | 0 | 0 |

**cos로 앞, 옆, 뒤 읽기:** +1이면 정면, 0이면 옆, −1이면 바로 뒤다. 다만 cos는 왼쪽과 오른쪽을 구분하지 못한다.

**로봇 팔 예:** 길이 1m 팔을 30° 들면 끝점은 (0.87, 0.5)다. 순기구학(FK)의 가장 단순한 형태이고, 반대로 끝점에서 각도를 구하는 게 역기구학(IK)이다.

## 역삼각함수: 값에서 각도로

| 수학 표기 | Python / NumPy | 결과 범위 | 언제 쓰나 |
|---|---|---|---|
| arccos | `math.acos` / `np.arccos` | 0° ~ 180° | cos 값 하나만 알 때 (두 벡터 사잇각, 팔꿈치 각도) |
| arctan | `math.atan` / `np.arctan` | −90° ~ 90° | 기울기 하나만 알 때 (경사로) |
| 없음 | `math.atan2(y, x)` / `np.arctan2(y, x)` | −180° ~ 180° | x와 y를 둘 다 알 때 (방향 벡터) |

**규칙:** x와 y를 둘 다 알면 `atan2`, cos 값 하나면 `acos`, 기울기 하나면 `atan`.

```python
import math

math.degrees(math.acos(0.5))       # 60.0
math.degrees(math.atan2(1, 1))     # 45.0    (앞 왼쪽)
math.degrees(math.atan2(-1, -1))   # -135.0  (atan(1)로는 45가 나온다)
```

주의할 점:

- $$\cos^{-1}$$은 $$1/\cos$$가 아니라 역함수다.
- 결과는 라디안이다. 도로 보려면 `degrees()`로 바꾼다.
- `atan2`는 y를 먼저 넣는다.
- `acos`에는 −1~1만 들어간다. 계산 오차로 1.0000001이 되면 실패하므로 `max(-1, min(1, c))`로 잘라 넣는다.
- `acos`는 0°와 180° 근처에서 정밀도가 떨어진다. 정밀한 계산에서는 3차원 사잇각도 `atan2(‖a×b‖, a·b)`로 구한다.

## 기호와 읽는 법

| 기호 | 읽는 법 | 뜻 |
|---|---|---|
| θ | 세타 | 각도 |
| α, β | 알파, 베타 | 각도, 계수 |
| φ | 파이(phi) | 두 번째 각도, 자세 |
| π | 파이(pi) | 원주율 |
| λ | 람다 | 고유값 (6장) |
| Σ, σ | 시그마 | 합, 특잇값 (7장) |
| ⊥ | 퍼프(perp), 수직 | 직교, 수직인 벡터, 직교 여공간 (4장) |
| ‖v‖ | norm of v | 길이 |
| · | dot | 내적 |
| × | cross | 3D 외적 |
| @ | at, matmul | Python 행렬 곱 연산자 |

φ와 π는 한국어로 둘 다 "파이"라 헷갈린다.

Python에서 `v @ w`는 벡터끼리면 내적, 행렬과 벡터면 $$A\mathbf{x}$$다. NumPy의 `v * w`는 성분끼리 곱하기만 하고 더하지 않는다.

## 2차원에서 90° 돌리기

$$\mathbf{h} = (h_x, h_y)$$를 왼쪽으로 90° 돌리면 $$(-h_y,\ h_x)$$, 오른쪽으로 돌리면 $$(h_y,\ -h_x)$$다. x와 y를 맞바꾸고 한쪽에 마이너스를 붙이면 되고, 원래 벡터와 내적해서 0이 나오는지로 검산한다. 어느 쪽을 ⊥로 부를지는 자료마다 약속이 다르니 확인해야 한다.

## 🇺🇸 Summary

A living reference post for recurring math tools in my linear algebra study series. It explains cos, sin and tan using a unit-length arrow (cos is how far along the reference direction, sin how far perpendicular to it, tan the slope), with a table of common values and a one-link robot arm as the simplest forward kinematics example. It then gives a rule for choosing inverse trig functions: `atan2(y, x)` when both components are known, `acos` when only a cosine value is known (angles between vectors, elbow angles), and `atan` when only a slope is known, along with pitfalls such as radians, argument order, clamping inputs to `acos`, and its poor precision near 0° and 180°. It closes with a table of Greek letters and symbols (⊥, norm, dot, cross, Python's `@` operator) and how to rotate a 2D vector by 90°. The post will be updated as new basics come up.
