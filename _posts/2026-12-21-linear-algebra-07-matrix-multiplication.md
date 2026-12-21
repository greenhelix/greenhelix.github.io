---
title: "[선형대수 #7] 1.4 행렬곱 AB와 A = CR — 순서, 괄호, 그리고 계산 4가지"
date: 2026-12-21 18:00:00 +0900
categories: [TIL, Linear Algebra]
tags: [linear-algebra, matrix-multiplication, outer-product, rref, rank, strang, robotics]
series: linear-algebra
series_order: 8
group: concept
group_order: 6
math: true
description: 스트랭 선형대수 1.4절. 행렬곱의 네 가지 계산법, AB ≠ BA와 결합·분배법칙을 로봇 예시와 계산량으로 정리하고, A = CR을 소거법과 rref로 구하는 과정, 외적의 합을 직접 쌓아 보는 그림, 1장 한 장 요약을 담았다
---

{% include series-nav.html series="linear-algebra" %}

**로보틱스에서 왜 필요한가:** 로봇팔 끝점의 위치는 관절마다 변환 행렬을 차례로 곱해서 구한다 ($$T = T_1T_2T_3\cdots$$). 곱하는 순서가 자세를 정하고, 묶는 방법이 계산 속도를 정한다.

## 1.4 핵심 다섯 줄

1. 크기: (m×n)(n×p) = m×p. A의 열 개수와 B의 행 개수가 같아야 곱할 수 있다.
2. $$(AB)_{ij}$$ = A의 i행 · B의 j열 (내적).
3. A × (B의 j열) = AB의 j열. AB의 모든 열은 **A의 열들의 선형결합**이다.
4. 보통 $$AB \ne BA$$지만, 항상 $$(AB)C = A(BC)$$이고 $$A(B+C) = AB + AC$$이다.
5. $$A = CR$$: C는 독립인 열(m×r), R은 그 열들을 몇 배씩 섞을지 적은 표(r×n).

## AB를 계산하는 4가지 방법

$$A = \begin{bmatrix}1&2\\3&4\end{bmatrix}$$, $$B = \begin{bmatrix}5&6\\7&8\end{bmatrix}$$이면 $$AB = \begin{bmatrix}19&22\\43&50\end{bmatrix}$$이다. 네 방법 모두 이 답이 나온다.

| 방법 | 식 | 한 번에 나오는 것 | 쓰는 곳 |
|---|---|---|---|
| 1. 내적 | $$(AB)_{ij}$$ = A의 i행 · B의 j열 | 숫자 1개 | 손계산, 원소 하나 확인 |
| 2. 열 | AB의 j열 = A × (B의 j열) | 열 1개 | 열공간 이해, 점 N개를 한 번에 변환 |
| 3. 행 | AB의 i행 = (A의 i행) × B | 행 1개 | 신경망 배치 (데이터 하나가 한 행) |
| 4. 열 × 행 | $$AB = \sum_k$$ (A의 k열)(B의 k행) | 랭크 1 행렬 1개 | 저랭크 분해, 공분산 누적, 라이다 정합 |

**곱셈 수는 넷 다 같다** (mnp번). 다른 건 무엇이 눈에 보이느냐다.

## 순서는 못 바꾼다: AB ≠ BA

로봇에서 가장 자주 만나는 예는 3D 회전 순서다. 점 (1, 0, 0)을 두 번 90° 돌려 보자.

- y축 90° → x축 90°: (1, 0, 0) → (0, 0, −1) → **(0, 1, 0)**
- x축 90° → y축 90°: (1, 0, 0) → (1, 0, 0) → **(0, 0, −1)**

같은 두 회전인데 결과가 다르다. 그래서 오일러 각은 "어느 순서로 돌리는지"(ZYX 등)를 반드시 함께 적고, ROS tf에서 부모와 자식 프레임을 바꿔 곱하면 엉뚱한 자세가 나온다.

- 같아지는 경우도 있다: 한쪽이 $$I$$, 둘 다 대각 행렬, 같은 축 회전끼리.

## 괄호는 바꿔도 된다: 결합법칙과 계산량

$$(AB)C = A(BC)$$라서 결과는 같지만 **계산량은 크게 다를 수 있다.**

- 1000×1000 행렬 A, B와 벡터 x: $$(AB)\mathbf{x}$$는 약 10⁹번, $$A(B\mathbf{x})$$는 약 2×10⁶번 곱한다. 500배 차이다.
- 라이다 점 N개를 회전 두 번: 점마다 두 번 곱하면 18N번, 회전끼리 먼저 곱해 하나로 만들면 27 + 9N번. 점이 많을수록 미리 묶는 쪽이 이긴다.

**엔지니어에게 중요한 점:** 로봇팔의 $$T_1T_2\cdots T_6$$은 자세가 바뀔 때만 다시 곱해 두고, 수많은 점에는 합친 행렬 하나만 곱한다.

## 쪼개도 된다: 분배법칙

- **동작 합성:** 관절 속도 두 개를 더해 보내면 끝점 속도도 더해진다. $$J(\dot{\mathbf{q}}_1 + \dot{\mathbf{q}}_2) = J\dot{\mathbf{q}}_1 + J\dot{\mathbf{q}}_2$$. "앞으로 가기"와 "장애물 피하기"를 따로 설계해 합칠 수 있다.
- **잡음 분리:** A(신호 + 잡음) = A·신호 + A·잡음. 잡음이 변환을 거쳐 어떻게 퍼지는지 따로 계산할 수 있다.
- **LoRA (덧붙인 연결):** $$(W + BA)\mathbf{x} = W\mathbf{x} + B(A\mathbf{x})$$. 크기 4096, 랭크 8이면 앞쪽은 곱셈 약 1.5억 번, 뒤쪽은 약 1700만 번이다. 분배한 뒤 괄호를 옮기면 약 9배 빨라진다.

> 정리: 쪼개서 더해도 되지만 **곱하는 쪽은 그대로**다. $$A(B+C) = AB + AC$$이지 $$BA + CA$$가 아니다. 평행이동처럼 선형이 아닌 변환은 3×3 곱으로 못 쓰기 때문에 로봇에서는 4×4 동차 좌표를 쓴다 (8장).
{: .prompt-tip }

## 열 관점: 곱해서 새 방향은 안 생긴다

$$A = \begin{bmatrix}1&2\\2&4\end{bmatrix}$$의 두 열은 모두 (1, 2) 방향이다. $$B = \begin{bmatrix}3&1\\0&5\end{bmatrix}$$를 곱하면 $$AB = \begin{bmatrix}3&11\\6&22\end{bmatrix}$$이고, 두 열 (3, 6)과 (11, 22)도 (1, 2) 방향이다.

AB의 모든 열은 A의 열공간 안에 있다. 그래서 $$\text{rank}(AB) \le \text{rank}(A)$$이다.

- **카메라:** 3D를 2D로 투영하면 깊이 방향이 사라진다. 뒤에 무슨 행렬을 곱해도 사진 한 장으로는 깊이를 되살릴 수 없다. 깊이 카메라나 스테레오를 쓰는 이유다.
- **로봇팔:** 특이점에서 야코비안 랭크가 떨어지면, 그 방향은 게인을 아무리 곱해도 움직일 수 없다.

## 열 × 행: 랭크 1 조각의 합 (직접 쌓아 보기)

열 × 행은 **외적(outer product)**이고, 결과는 모든 열이 같은 방향인 랭크 1 행렬이다.

$$
AB = \begin{bmatrix}1\\3\end{bmatrix}\begin{bmatrix}5&6\end{bmatrix} + \begin{bmatrix}2\\4\end{bmatrix}\begin{bmatrix}7&8\end{bmatrix}
= \begin{bmatrix}5&6\\15&18\end{bmatrix} + \begin{bmatrix}14&16\\28&32\end{bmatrix}
= \begin{bmatrix}19&22\\43&50\end{bmatrix}
$$

"간편해 보이는데 정말 빠른가?"라는 의문이 들었다. 답은 **빠르지는 않다**이다. 결과 칸 하나의 내적 항이 조각마다 하나씩 흩어져 있을 뿐, 곱셈 수는 같다. 아래 그림에서 조각을 켜고 끄고, 결과 칸을 눌러 확인할 수 있다.

<iframe src="/assets/demos/outer-product.html" title="AB = 열 × 행 조각의 합" loading="lazy" style="width:100%;height:1450px;border:1px solid rgba(127,127,127,.35);border-radius:8px;"></iframe>

이 관점이 좋은 건 **구조가 보이기 때문**이다.

- $$A = CR$$이면 조각이 r개다. 랭크가 r을 넘을 수 없는 이유가 바로 보인다.
- **공분산:** $$\Sigma = \frac1N\sum_i (\mathbf{x}_i-\boldsymbol\mu)(\mathbf{x}_i-\boldsymbol\mu)^T$$. 측정이 하나 들어올 때마다 외적 하나를 더한다.
- **라이다 정합(ICP):** 점 쌍마다 $$\mathbf{p}_i\mathbf{q}_i^T$$를 더해 3×3 행렬 하나를 만들고, SVD로 회전을 구한다. 점이 10만 개여도 누적되는 건 3×3 하나다.
- **압축:** 큰 조각만 남기고 버리면 저랭크 근사다 (SVD, 7장).

## A = CR 구하기: 소거법과 rref

예시 $$A = \begin{bmatrix}1&3&4\\2&4&2\\3&7&6\end{bmatrix}$$.

1. 행 연산으로 단순하게: 2행 − 2×1행, 3행 − 3×1행 → $$\begin{bmatrix}1&3&4\\0&-2&-6\\0&-2&-6\end{bmatrix}$$
2. 3행 − 2행 → 상삼각 행렬 $$U = \begin{bmatrix}1&3&4\\0&-2&-6\\0&0&0\end{bmatrix}$$
3. 2행 ÷ (−2), 1행 − 3×2행 → $$\begin{bmatrix}1&0&-5\\0&1&3\\0&0&0\end{bmatrix}$$ (기약 행 사다리꼴, rref)
4. 0인 행을 빼면 $$R = \begin{bmatrix}1&0&-5\\0&1&3\end{bmatrix}$$, 1이 선 열(피벗 열) 1, 2열이 $$C = \begin{bmatrix}1&3\\2&4\\3&7\end{bmatrix}$$이다.

R의 3열 (−5, 3)은 "3열 = −5 × 1열 + 3 × 2열"이라는 뜻이다. 원래 A로 검산하면 −5(1, 2, 3) + 3(3, 4, 7) = (4, 2, 6)으로 맞다.

**행을 바꿨는데 왜 열 관계가 그대로일까?** 행 연산은 A 왼쪽에 되돌릴 수 있는 행렬 E를 곱하는 것이다. $$A\mathbf{x} = \mathbf{0}$$이면 $$EA\mathbf{x} = \mathbf{0}$$이고 반대도 성립한다. 그래서 "어떤 열 조합이 0이 되나"는 바뀌지 않는다.

**rref**는 reduced row echelon form이다. echelon은 "에셜론"으로 읽는다 (ch를 sh처럼). 원래 계단 모양 대형이라는 뜻이다.

```matlab
A = [1 3 4; 2 4 2; 3 7 6];
[R0, piv] = rref(A)        % R0 = [1 0 -5; 0 1 3; 0 0 0], piv = [1 2]
C = A(:, piv);
R = R0(1:numel(piv), :);   % MATLAB rref는 0인 행을 남기므로 잘라 낸다
```

Python에서는 `sympy.Matrix(A).rref()`가 같은 일을 한다.

**엔지니어에게 중요한 점: 실무 실수 데이터에는 rref를 잘 안 쓴다.** 센서 값처럼 잡음이 있는 실수에서는 0이 정확히 0이 되지 않는다. 위 A를 직접 짠 rref로 돌려도 마지막 칸에 1.3×10⁻¹⁵ 같은 값이 남는다.

| 하고 싶은 것 | 교재 방식 | 실무 함수 |
|---|---|---|
| 랭크 | rref의 피벗 개수 | `np.linalg.matrix_rank` (SVD와 허용 오차) |
| 독립 열 고르기 | 피벗 열 | `scipy.linalg.qr(A, pivoting=True)` |
| Ax = b 풀기 | 소거 | `np.linalg.solve` (LU), 최소제곱 `lstsq` |

rref가 빛나는 곳은 정수나 기호로 된 작은 행렬이다. 예를 들어 스마트팜 센서 열 [온도, 습도, 조도, 합산값]에서 합산값이 온도 + 습도로 계산된 값이라면, 데이터 행렬의 랭크는 3이고 R의 4열이 (1, 1, 0)으로 나와 "4열 = 1열 + 2열"이 드러난다. 회귀 모델에 그대로 넣으면 다중공선성 문제가 생기니 빼야 할 열이다.

## 기저와 차원

기저는 느낌이 아니라 **조건 두 개**다.

| 용어 | 영어 | 뜻 |
|---|---|---|
| 기저 | basis (복수 bases) | ① 서로 독립이고 ② 공간 전체를 만드는(span) 벡터 묶음 |
| 차원 | dimension | 기저 벡터의 개수 |

- 기저가 있으면 공간의 모든 벡터를 **딱 한 가지** 선형결합으로 쓸 수 있다. 그 계수가 좌표다.
- 로봇 좌표계의 x, y, z 축이 3차원 공간의 기저다. 좌표계를 바꾸는 건 기저를 바꾸는 것이다 (8장).
- 기저는 여러 가지지만 개수(차원)는 항상 같다. 그래서 "열공간은 r차원"이라고 말할 수 있다.

## 행렬식 한 줄 미리 보기

$$\det\begin{bmatrix}a&b\\c&d\end{bmatrix} = ad - bc$$, 열이 만드는 평행사변형(3D는 평행육면체)의 넓이 배율이다. 0이면 열이 종속이고 역행렬이 없다. 로봇에서는 $$\det J = 0$$이 특이점이고, 회전 행렬은 $$\det = +1$$이다. 캘리브레이션 결과가 −1이면 축 하나가 뒤집힌 것이다 (5장).

## 로보틱스에서는 (덧붙인 연결)

**회전 순서 (AB ≠ BA):** 위에서 숫자로 본 "y90° → x90°"와 "x90° → y90°"를 그리퍼로 직접 돌려 본다. 진행 슬라이더를 0에서 2로 옮기면 두 단계 회전이 차례로 일어난다.

<iframe src="/assets/demos/rotation-order.html" title="회전 순서와 AB ≠ BA" loading="lazy" style="width:100%;height:1130px;border:1px solid rgba(127,127,127,.35);border-radius:8px;"></iframe>

**변환 묶기 (결합법칙):** 로봇팔 끝점은 $$T = T_1T_2$$로 구하고, 이 T를 한 번 만들어 두면 그리퍼 앞의 점 여러 개를 T 하나로 옮길 수 있다. 끝점 속도는 야코비안의 열을 섞어 만든다 (열 관점). 2관절 팔 그림은 [여기](/assets/demos/robot-arm-jacobian.html){:target="_blank"}에서 볼 수 있다.

## 1장 한 장 요약

| 절 | 핵심 | 로보틱스에서 |
|---|---|---|
| 1.1 벡터와 선형결합 | $$c\mathbf{v} + d\mathbf{w}$$. 독립인 두 벡터는 평면, 세 벡터는 공간을 채운다 | 바퀴, 관절 움직임의 합성 |
| 1.2 길이와 내적 | $$\mathbf{v}\cdot\mathbf{w} = \|\mathbf{v}\|\|\mathbf{w}\|\cos\theta$$, 0이면 직교 | 방향 비교, 투영, 앞/뒤 판단 |
| 1.3 행렬과 열공간 | $$A\mathbf{x}$$ = 열의 선형결합, 열공간, 랭크 = 독립 열 수 | 야코비안 랭크 = 움직일 수 있는 방향 수 |
| 1.4 행렬곱과 CR | $$AB \ne BA$$, $$(AB)C = A(BC)$$, $$A = CR$$, 행 랭크 = 열 랭크 | 변환 곱 순서, 계산량, 저랭크 압축 |

한 문장으로: **행렬 × 벡터는 열의 선형결합이고, 만들 수 있는 것 전체가 열공간, 그 차원이 랭크다.**

다음은 2장 "선형방정식 Ax = b 풀기", 2.1 소거법과 역대입법이다.

## 🇺🇸 Summary

Notes from Section 1.4 of Strang's *Introduction to Linear Algebra*, closing Chapter 1. Matrix multiplication can be computed four ways (row·column dot products, A times each column of B, each row of A times B, and a sum of column-times-row outer products), all with the same number of multiplications but each revealing a different structure. Order matters (AB ≠ BA, shown with two 90° rotations in 3D, the reason Euler-angle conventions and ROS tf frame order matter), while parentheses do not ((AB)C = A(BC)), which makes grouping a performance choice: A(Bx) can be hundreds of times cheaper than (AB)x. The distributive law lets joint-velocity commands, signal and noise, and LoRA updates be computed separately. Every column of AB lies in the column space of A, so rank(AB) ≤ rank(A), which explains why a single camera image cannot recover depth. An interactive demo builds AB from rank-one layers and shows that each entry's dot product is split across the layers; this view underlies covariance accumulation, ICP alignment and low-rank compression. The post walks through finding A = CR by elimination and the reduced row echelon form (with MATLAB `rref`), explains why row operations keep column relations, and notes that real-valued sensor data calls for `matrix_rank` or pivoted QR instead. It ends with basis and dimension, a one-line preview of the determinant and a one-page summary of Chapter 1.
