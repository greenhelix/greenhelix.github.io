---
title: "[선형대수 #6] 1.3 열공간 — 독립, 종속, 그리고 4차원은 어떻게 판단하나"
date: 2026-12-21 15:30:00 +0900
categories: [TIL, Linear Algebra]
tags: [linear-algebra, column-space, independence, rank, strang, robotics]
series: linear-algebra
series_order: 7
group: concept
group_order: 5
math: true
description: 스트랭 선형대수 1.3절. 선형독립, 선형종속, 열공간을 세 예시 행렬로 비교하고, 열공간이 육면체가 아닌 이유와 그릴 수 없는 4차원 행렬의 판단법을 직접 돌려 보는 3D 그림으로 정리했다
---

{% include series-nav.html series="linear-algebra" %}

**로보틱스에서 왜 필요한가:** 로봇팔 야코비안의 열공간이 "끝점이 움직일 수 있는 방향 전체"다. 열이 종속이 되는 순간이 특이점이다.

## 용어 (한영 병기)

| 한국어 | English | 뜻 |
|---|---|---|
| 선형독립 | linearly independent | $$A\mathbf{x} = \mathbf{0}$$의 해가 $$\mathbf{x} = \mathbf{0}$$뿐 |
| 선형종속 | linearly dependent | 0이 아닌 $$\mathbf{x}$$로 $$A\mathbf{x} = \mathbf{0}$$이 된다 |
| 생성, 스팬 | span | 벡터들의 모든 선형결합 |
| 열공간 | column space, $$C(A)$$ | 열들의 span, 즉 $$A\mathbf{x}$$로 만들 수 있는 모든 결과 |
| 벡터공간 | vector space | 더하고 배수해도 밖으로 안 나가는 집합 (0 포함) |
| 계수 | rank | 독립인 열의 개수 |
| 특이 행렬 | singular matrix | 역행렬이 없는 행렬 (열이 종속) |
| 행렬식 | determinant | 열이 만드는 평행육면체의 부피 (5장) |
| 평행육면체 | parallelepiped | 세 열을 0~1배씩 섞은 상자 |

## 열공간을 한 문장으로

> 열공간 = 모든 열의 선형결합 = 열들의 span

처음에는 "열공간을 **시각화**하는 것이 모든 열의 선형결합"이라고 적었는데, 시각화가 아니라 **정의** 그 자체다. 몇 가지를 덧붙이면 이렇다.

- 열이 독립이든 종속이든 열공간은 정의된다. 종속이면 더 좁을 뿐이다.
- $$\mathbf{x} = \mathbf{0}$$이면 결과도 $$\mathbf{0}$$이니까 열공간은 **항상 원점을 지난다.**
- 열공간 안의 두 결과를 더하거나 배수해도 여전히 열의 선형결합이다. 그래서 열공간은 벡터공간이다 (3장에서 자세히).

## 교재 예시 세 개

교재에 나온 행렬 그대로다. 독립인지 종속인지는 "한 열을 나머지 열로 만들 수 있나?"를 보면 된다.

$$
A_1 = \begin{bmatrix} 1 & 0 & 0 \\ 2 & 4 & 0 \\ 3 & 5 & 6 \end{bmatrix}
\quad
A_2 = \begin{bmatrix} 1 & 1 & 6 \\ 2 & 4 & 0 \\ 3 & 5 & 6 \end{bmatrix}
\quad
A_3 = \begin{bmatrix} 1 & 3 & 4 \\ 2 & 6 & 8 \\ 5 & 15 & 20 \end{bmatrix}
$$

| 예시 | 열 사이 관계 | 계수 | 열공간 | 행렬식 |
|---|---|---|---|---|
| $$A_1$$ | 없음 | 3 | 공간 전체 | 24 |
| $$A_2$$ | 3열 = 12×1열 − 6×2열 | 2 | 평면 | 0 |
| $$A_3$$ | 2열 = 3×1열, 3열 = 4×1열 | 1 | 직선 | 0 |

- **$$A_1$$ (독립):** 아래 삼각형 모양이라 $$A_1\mathbf{x} = \mathbf{0}$$을 위 행부터 풀면 $$x_1 = 0$$, $$2x_1 + 4x_2 = 0$$에서 $$x_2 = 0$$, 마지막 행에서 $$x_3 = 0$$이 차례로 나온다. 해가 0뿐이니 독립이다.
- **$$A_2$$ (종속):** 1열 $$(1,2,3)$$과 2열 $$(1,4,5)$$로 3열 $$(6,0,6)$$을 만들 수 있다. $$a(1,2,3) + b(1,4,5) = (6,0,6)$$을 첫 두 성분으로 풀면 $$a = 12$$, $$b = -6$$이고, 셋째 성분도 $$36 - 30 = 6$$으로 맞는다. 그래서 $$\mathbf{x} = (12, -6, -1)$$이면 $$A_2\mathbf{x} = \mathbf{0}$$이다.
- **$$A_3$$ (종속):** 2열은 1열 $$(1,2,5)$$의 3배, 3열은 4배다. 방향이 하나뿐이다.

## 열공간이 3차원이면 육면체인가?

**아니다.** 열공간이 3차원이라는 말은 **공간 전체**라는 뜻이다.

- 세 열을 각각 0~1배씩만 섞으면 **평행육면체**(비스듬한 상자)가 나온다.
- 계수를 음수나 큰 수까지 마음대로 쓰면 그 상자가 사방으로 끝없이 늘어나서 공간 전체를 채운다. 이게 열공간이다.
- 상자의 부피가 **행렬식의 절댓값**이다. $$A_1$$은 삼각 행렬이라 대각선을 곱한 $$1 \times 4 \times 6 = 24$$다.
- 열이 종속이면 상자가 종이처럼 납작해져서 부피가 0이다. "행렬식이 0이면 역행렬이 없다"는 말이 이 그림이다.

아래 그림에서 예시를 바꿔 보면 점선 상자가 $$A_1$$에서는 입체, $$A_2$$에서는 납작한 판, $$A_3$$에서는 선분으로 무너진다. x를 움직이면 결과 b가 $$A_2$$에서는 초록 평면을, $$A_3$$에서는 초록 직선을 벗어나지 못한다.

<iframe src="/assets/demos/column-space.html" title="열공간: 독립, 종속, 평행육면체" loading="lazy" style="width:100%;height:1000px;border:1px solid rgba(127,127,127,.35);border-radius:8px;"></iframe>

[새 탭에서 크게 보기](/assets/demos/column-space.html){:target="_blank"}

## 4차원은 그릴 수 없는데 어떻게 판단하나

**그림은 3차원까지만 되지만, 판단 도구는 차원과 상관없이 똑같이 쓴다.** 도구는 두 가지다.

1. 한 열을 나머지 열의 선형결합으로 만들 수 있나?
2. 0이 아닌 $$\mathbf{x}$$로 $$A\mathbf{x} = \mathbf{0}$$을 만들 수 있나?

$$
A_4 = \begin{bmatrix} 1&1&1&1 \\ 0&1&1&1 \\ 0&0&1&1 \\ 0&0&0&1 \end{bmatrix}
\qquad
A_5 = \begin{bmatrix} 1&1&0&0 \\ 0&1&1&0 \\ 0&0&1&1 \\ 1&0&0&1 \end{bmatrix}
$$

**$$A_4$$는 독립이다.**
- 위 삼각형 모양이고 대각선이 모두 1이다.
- $$A_4\mathbf{x} = \mathbf{0}$$을 아래 행부터 풀면 $$x_4 = 0$$, $$x_3 + x_4 = 0$$에서 $$x_3 = 0$$, 이렇게 차례로 모두 0이 된다.
- 계수는 4이고 열공간은 4차원 공간 전체다.

**$$A_5$$는 종속이다.**
- 각 행에 1이 두 개씩, 끝과 처음이 이어진 고리 모양이다. #5 글의 순환 행렬과 같은 구조다.
- 부호를 번갈아 넣은 $$\mathbf{x} = (1, -1, 1, -1)$$을 곱하면 모든 행이 $$1 - 1 = 0$$이 된다.

$$
A_5 \begin{bmatrix} 1 \\ -1 \\ 1 \\ -1 \end{bmatrix} = \begin{bmatrix} 0 \\ 0 \\ 0 \\ 0 \end{bmatrix}
\quad\Rightarrow\quad \text{1열} - \text{2열} + \text{3열} - \text{4열} = \mathbf{0}
$$

- 독립인 열은 3개라 계수는 3이다. 열공간은 4차원 안의 3차원 조각이다.

코드에서는 이 판단을 한 줄로 한다.

```python
import numpy as np

A5 = np.array([[1,1,0,0],[0,1,1,0],[0,0,1,1],[1,0,0,1]])
print(np.linalg.matrix_rank(A5))
```

결과는 3이다. 열이 4개인데 계수가 3이니 종속이다.

## A = CR: 독립인 열만 남기기

1.3절 끝에서 교재가 강조하는 분해다. 예시 $$A_2 = \begin{bmatrix}1&1&6\\2&4&0\\3&5&6\end{bmatrix}$$에서 왼쪽부터 "앞 열로 못 만드는 열"만 고르면 1열, 2열이 남는다.

- 3열 = a × 1열 + b × 2열: 1행 $$a + b = 6$$, 2행 $$2a + 4b = 0$$ → $$a = 12,\ b = -6$$. 3행 $$3(12) + 5(-6) = 6$$으로 검산된다.
- 그래서 $$C = \begin{bmatrix}1&1\\2&4\\3&5\end{bmatrix}$$, $$R = \begin{bmatrix}1&0&12\\0&1&-6\end{bmatrix}$$, $$A_2 = CR$$이다. R의 각 열은 "C의 열을 몇 배씩 섞을지"이고, 고른 열 자리에는 1과 0(단위행렬)이 들어간다.
- 종속인 3열까지 C에 넣으면 R이 하나로 정해지지 않고 압축도 안 된다. C에는 독립인 열만 넣는다.

**행 랭크 = 열 랭크:** A의 모든 행은 R의 행 r개를 섞어 만든 것이다 (A의 i행 = C의 i행 × R). 그래서 독립인 행도 r개를 넘지 못한다. 같은 논리를 $$A^T$$에 쓰면 반대도 성립해서, 독립인 행의 수와 독립인 열의 수는 항상 같다.

**엔지니어에게 중요한 점:** 랭크는 데이터의 진짜 정보량이다. 1년치 급수량 표(365×4)라도 한 열이 다른 열의 합이면 랭크는 3이고, 저장과 계산을 C와 R로 줄일 수 있다. 이 생각이 SVD와 LoRA 같은 저랭크 압축으로 이어진다. 구하는 과정(소거법, rref)은 [#7](/posts/linear-algebra-07-matrix-multiplication/)에 정리했다.

## 로보틱스에서는 (덧붙인 연결)

- **6축 로봇팔:** 야코비안은 6×6 행렬이다. 6차원이라 그릴 수 없지만, 계수가 6보다 작아지는 자세가 특이점이다. 실무에서는 행렬식이나 계수를 계속 감시하다가 특이점에 가까워지면 속도를 줄인다.

  6축은 그릴 수 없으니 2관절 팔로 같은 현상을 본다. 끝점의 회색 상자가 "관절 속도 범위 안에서 낼 수 있는 끝점 속도 전체"다. 위의 평행육면체 그림과 같은 모양(2D라 평행사변형)이고, 넓이가 행렬식에 비례한다. 팔을 펴면 상자가 납작해지고 랭크가 1로 떨어진다.

<iframe src="/assets/demos/robot-arm-jacobian.html" title="로봇팔 야코비안과 특이점" loading="lazy" style="width:100%;height:1080px;border:1px solid rgba(127,127,127,.35);border-radius:8px;"></iframe>

- **센서로 알 수 있는 것 (관측 가능성):** 센서가 측정하는 값이 상태의 선형결합일 때, 측정 행렬의 열이 종속이면 어떤 상태 변화는 센서에 전혀 안 잡힌다. 예를 들어 농장 로봇이 바퀴 회전수만 잰다면, 바퀴가 진흙에서 헛돌아도 그 차이를 구분하지 못한다. GPS나 카메라처럼 다른 방향을 재는 센서를 더해야 계수가 채워진다.

  아래 그림에서 두 로봇의 바퀴는 똑같이 돌지만 실제로 간 거리는 다르다. 엔코더만 있으면 측정 행렬이 [1 1]이라 구분이 안 되고, GPS를 켜면 랭크 2가 되어 미끄러짐까지 구할 수 있다.

<iframe src="/assets/demos/wheel-slip-observability.html" title="바퀴 헛돎과 관측 가능성" loading="lazy" style="width:100%;height:1020px;border:1px solid rgba(127,127,127,.35);border-radius:8px;"></iframe>

## 배운 점

- 열공간은 열들의 모든 선형결합이고, 항상 원점을 지난다.
- 열공간이 3차원이면 상자가 아니라 공간 전체다. 상자(평행육면체)의 부피가 행렬식이다.
- 그릴 수 없는 차원에서도 "Ax = 0이 x = 0뿐인가?"로 독립과 종속을 판단한다.
- A = CR은 독립인 열(C)과 섞는 비율(R)로 나눈 것이고, 여기서 행 랭크 = 열 랭크가 나온다.

## 🇺🇸 Summary

Notes from Section 1.3 of Strang's *Introduction to Linear Algebra* on independence, dependence and the column space, with a Korean–English glossary. The column space is by definition the span of the columns (all their linear combinations), always contains the origin, and is defined whether or not the columns are independent. Three 3×3 examples show rank 3 (the whole space), rank 2 (a plane, the third column is a combination of the first two) and rank 1 (a line). A "three-dimensional column space" is not a box: combinations with coefficients from 0 to 1 form a parallelepiped whose volume is the absolute determinant, and free coefficients stretch it to fill all of space; dependent columns flatten the box to zero volume. An interactive 3D demo shows all three cases. For 4×4 examples that cannot be drawn, the same test works in any dimension: the upper-triangular matrix of ones has only the zero solution to Ax = 0 and is independent, while a cyclic matrix is sent to zero by (1, −1, 1, −1) and has rank 3, which `numpy.linalg.matrix_rank` confirms. The factorization A = CR keeps only the independent columns in C and records in R how to mix them, which also shows that row rank equals column rank. Robotics links, marked as the author's own extension, cover Jacobian rank and singularities in a 6-axis arm and observability of sensor measurements on a farm robot.
