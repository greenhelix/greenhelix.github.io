---
title: "[선형대수 #5] 1.3 행렬 — Ax, 행렬 종류, 차분 행렬과 순환 행렬"
date: 2026-12-18 19:30:00 +0900
categories: [TIL, Linear Algebra]
tags: [linear-algebra, matrix, column-space, strang, robotics]
series: linear-algebra
series_order: 6
group: concept
group_order: 4
math: true
description: 스트랭 선형대수 1.3절. Ax를 열의 선형결합으로 보는 법, 코드에서 자주 보는 행렬 종류, 차분 행렬과 순환 행렬의 차이를 직접 움직이는 그림과 로보틱스 관점으로 정리하고, 1.1~1.2 복습 문제를 풀었다
---

{% include series-nav.html series="linear-algebra" %}

**로보틱스에서 왜 필요한가:** 좌표 변환, 회전, 관절 속도에서 끝점 속도를 구하는 계산이 전부 행렬 곱하기 벡터, $$A\mathbf{x}$$다.

## 시작 전 복습 (1.1~1.2)

세션을 시작할 때 지난 내용에서 세 문제를 풀었다. 세 문제 중 하나 반만 맞혔다.

### 1. $$(1,0,1)$$, $$(0,1,1)$$, $$(2,3,5)$$의 선형결합은 직선, 평면, 공간 중 무엇?

- 내 답: 공간 ❌
- 정답: **평면**
- 세 번째 벡터를 앞의 두 벡터로 만들 수 있는지부터 본다. 첫 성분에서 $$2$$, 둘째 성분에서 $$3$$이 정해지고, 셋째 성분은 $$2 + 3 = 5$$로 맞는다.

$$
(2,3,5) = 2(1,0,1) + 3(0,1,1)
$$

- 새 방향은 두 개뿐이라 평면이다. 벡터 개수가 아니라 **독립인 방향의 개수**를 센다.

### 2. 로봇이 $$\mathbf{h} = (0,1)$$을 보고 있고 목표 방향이 $$\mathbf{t} = (-2,-1)$$이면?

- 내 답: 뒤, 좌우는 모름 (반만 맞음)
- 앞뒤: $$\mathbf{h}\cdot\mathbf{t} = -1 < 0$$이라 **뒤**
- 좌우: 진행 방향을 왼쪽으로 90° 돌린 $$\mathbf{h}_\perp = (-h_y, h_x) = (-1, 0)$$과 내적한다. $$\mathbf{h}_\perp\cdot\mathbf{t} = 2 > 0$$이라 **왼쪽**
- 정리하면 목표는 왼쪽 뒤에 있다. `atan2(2, -1)`은 약 117°로, 왼쪽으로 117° 돌면 된다.

### 3. $$\mathbf{v} = (1,1)$$, $$\mathbf{w} = (3,1)$$일 때 $$\mathbf{w} - c\mathbf{v}$$가 $$\mathbf{v}$$에 수직이 되는 $$c$$는?

- 내 답: 1, −5 ❌
- 수직 조건을 그대로 식으로 쓴다.

$$
\mathbf{v}\cdot(\mathbf{w} - c\mathbf{v}) = 0 \;\Rightarrow\; c = \frac{\mathbf{v}\cdot\mathbf{w}}{\mathbf{v}\cdot\mathbf{v}} = \frac{4}{2} = 2
$$

- 확인: $$\mathbf{w} - 2\mathbf{v} = (1,-1)$$이고 $$\mathbf{v}$$와 내적하면 $$1 - 1 = 0$$이다.
- $$c\mathbf{v} = (2,2)$$는 $$\mathbf{w}$$를 $$\mathbf{v}$$ 방향으로 비춘 그림자(투영)다. 4장 투영과 최소제곱이 이 식에서 시작한다.

## 1.3 핵심 5줄

1. **$$A\mathbf{x}$$는 A의 열들의 선형결합이다.** $$A\mathbf{x} = x_1(\text{1열}) + x_2(\text{2열}) + x_3(\text{3열})$$. 행 관점(각 행과 $$\mathbf{x}$$의 내적)으로 계산해도 결과는 같다.
2. **$$A\mathbf{x} = \mathbf{b}$$는 거꾸로 묻는 질문이다.** "열을 어떻게 섞으면 $$\mathbf{b}$$가 되나?"
3. **열공간** $$C(A)$$는 $$A\mathbf{x}$$로 만들 수 있는 $$\mathbf{b}$$ 전체, 즉 "갈 수 있는 곳"이다.
4. 3×3에서 **열이 독립**이면 공간 전체를 채워서 해가 딱 하나이고 역행렬이 있다. **종속**이면 갈 수 있는 곳이 평면 등으로 좁아져서, $$\mathbf{b}$$에 따라 해가 없거나 무한히 많다.
5. 독립인 열의 개수를 **계수(rank)**라고 한다.

## 코드에서 자주 보는 행렬 종류

처음에는 이름 정도로 생각했는데, 코드에서 계속 마주치는 것들이라 용도와 같이 정리했다.

| 종류 | 모양 | 로보틱스와 코드에서 |
|---|---|---|
| 정사각 (square) | n×n | 입력과 출력의 차원이 같다. 역행렬은 정사각 행렬에만 있다 |
| 항등 (identity) $$I$$ | 대각선 1, 나머지 0 | $$I\mathbf{x} = \mathbf{x}$$, 아무것도 안 하는 변환. 변환을 곱해 나갈 때 시작값 `T = np.eye(4)` |
| 대각 (diagonal) | 대각선 밖이 0 | 축마다 따로 배율. 모터 게인 $$K_p$$, LQR 가중치 $$Q, R$$, 서로 독립인 센서들의 공분산 |
| 대칭 (symmetric) | $$A = A^T$$ | 공분산 행렬(칼만 필터, ROS 메시지의 covariance), 관성 텐서, 최소제곱의 $$A^TA$$ |
| 삼각 (triangular) | 대각선 위나 아래가 0 | 위에서부터 차례로 대입해서 바로 풀린다. 2장 소거법의 목표 모양 |
| 차분 (difference) | 대각선 1, 바로 아래 −1 | 연속한 값의 차이. 엔코더 위치에서 구간 이동량(속도)을 구하는 계산 |

- **항등 행렬은 곱셈의 1 같은 기준값**이다. 로봇팔 순기구학은 `T = I`에서 시작해 관절 변환을 차례로 곱한다.
- **대칭 행렬은 6장에서 다시 중요해진다.** 고윳값이 실수이고 고유벡터가 서로 직교해서, 공분산의 "가장 많이 퍼진 방향"을 구할 수 있다.
- **실무 팁:** 칼만 필터를 오래 돌리면 계산 오차로 공분산 $$P$$의 대칭이 조금씩 깨진다. 그래서 `P = (P + P.T) / 2`로 주기적으로 다시 맞춘다.

## 차분 행렬 A와 순환 행렬 C

두 행렬은 1행 하나만 다르다. C는 마지막 칸과 첫 칸을 이어서 차이를 고리처럼 잰다.

$$
A = \begin{bmatrix} 1 & 0 & 0 \\ -1 & 1 & 0 \\ 0 & -1 & 1 \end{bmatrix}
\qquad
C = \begin{bmatrix} 1 & 0 & -1 \\ -1 & 1 & 0 \\ 0 & -1 & 1 \end{bmatrix}
$$

$$
A\mathbf{x} = (x_1,\; x_2 - x_1,\; x_3 - x_2)
\qquad
C\mathbf{x} = (x_1 - x_3,\; x_2 - x_1,\; x_3 - x_2)
$$

| | 차분 행렬 A | 순환 행렬 C |
|---|---|---|
| 세 열 | 독립 | 종속 (세 열을 더하면 0) |
| 결과가 갈 수 있는 곳 | 공간 전체 | 평면 $$b_1 + b_2 + b_3 = 0$$ |
| $$M\mathbf{x} = \mathbf{b}$$의 해 | 항상 딱 하나 | 평면 위의 b면 무한히 많음, 평면 밖이면 없음 |
| 0이 아닌 x로 결과 0 | 불가능 | $$\mathbf{x} = (1,1,1)$$의 배수 |
| 역행렬 | 있음 (합 행렬 S) | 없음 |

처음에는 순환 행렬을 "딱 떨어지는 답이 없는 무한한 공간"으로 이해했는데, 실제로는 반대다.

- C의 결과는 항상 **성분 합이 0**이다. 고리를 한 바퀴 돈 차이를 다 더하면 0이기 때문이다. 그래서 갈 수 있는 곳이 공간에서 **평면으로 좁아진다.**
- 해가 무한히 많은 건 b가 평면 위에 있을 때뿐이다. x의 모든 성분에 같은 값을 더해도 차이는 그대로라서 $$\mathbf{x} + k(1,1,1)$$이 전부 답이 된다.
- 평면 밖의 b, 예를 들어 $$(1,0,0)$$은 아무리 해도 만들 수 없다.

아래 그림에서 행렬을 바꿔 가며 x를 움직여 보면 차이가 바로 보인다. A에서는 $$x_3$$을 움직이면 b가 평면 밖으로 나가는데, C에서는 어떻게 움직여도 b가 초록 평면에 붙어 있다. "x = (1,1,1)" 버튼을 누르면 C에서는 결과가 0이 된다.

<iframe src="/assets/demos/difference-circulant.html" title="차분 행렬과 순환 행렬이 만드는 결과 비교" loading="lazy" style="width:100%;height:1000px;border:1px solid rgba(127,127,127,.35);border-radius:8px;"></iframe>

[새 탭에서 크게 보기](/assets/demos/difference-circulant.html){:target="_blank"}

**참고 영상:** [스트랭의 선형대수 복습 강의](https://youtu.be/0oBJN8F616U) — 같은 두 열에 세 번째 열만 바꿔서, 완벽히 풀리는 A와 풀리지 않는 C를 비교한다. 이 절의 내용을 강의로 한 번 더 보기 좋다.

## 로보틱스에서는 (덧붙인 연결)

교재에는 없고 뒤 장과 로봇 상황에 이어서 덧붙인 내용이다.

- **야코비안 $$J$$:** 관절 속도를 끝점 속도로 바꾸는 행렬이다($$\dot{\mathbf{p}} = J\dot{\mathbf{q}}$$). 각 열은 관절 하나만 움직일 때 끝점이 움직이는 방향이고, 열공간은 끝점이 낼 수 있는 속도 방향 전체다. 열이 종속이 되는 자세가 **특이점**이다. 팔을 쭉 폈을 때 더 바깥으로 못 가는 상황이 대표적이다.
- **차분 행렬과 합 행렬:** 엔코더 위치의 차이가 구간 이동량이고, 거꾸로 이동량을 누적하면 위치가 된다. 합 행렬 $$S = A^{-1}$$이 바로 오도메트리 누적이다.
- **순환 행렬과 루프:** 로봇이 한 바퀴 돌아 제자리에 오면 상대 이동량의 합은 0이어야 한다(루프 클로저). 모든 위치에 같은 값을 더해도 상대 측정은 똑같아서 절대 위치가 하나로 정해지지 않는다. 그래서 SLAM에서는 첫 위치를 원점으로 고정한다. C에서 사라진 방향 $$(1,1,1)$$이 바로 이 "고정하지 않은 기준"이다.

아래 그림은 농장 로봇이 구역 둘레를 한 바퀴 도는 상황이다. 오차를 넣으면 누적(합 행렬) 때문에 끝점이 출발점에서 벗어나고, 기준점을 옮겨도 이동량은 그대로라는 것, 루프 클로저로 오차를 나눠 되돌리는 것을 볼 수 있다.

<iframe src="/assets/demos/odometry-loop.html" title="오도메트리 누적과 루프 클로저" loading="lazy" style="width:100%;height:1000px;border:1px solid rgba(127,127,127,.35);border-radius:8px;"></iframe>

야코비안 이야기는 [로봇팔 야코비안 그림](/assets/demos/robot-arm-jacobian.html){:target="_blank"}에서 직접 움직여 볼 수 있다 ([#6](/posts/linear-algebra-06-column-space/)에도 넣었다).

## 배운 점

- $$A\mathbf{x}$$는 열의 선형결합이고, 열공간은 "갈 수 있는 곳"이다.
- 열이 종속이면 갈 수 있는 곳이 좁아지고, 대신 결과를 0으로 만드는 입력 방향이 생긴다.
- 항등, 대각, 대칭, 삼각 행렬은 이름만 외울 게 아니라 코드에서 각각 기준값, 축별 배율, 공분산, 쉽게 풀리는 모양으로 쓰인다.

## 🇺🇸 Summary

Notes from Section 1.3 of Strang's *Introduction to Linear Algebra*. The product Ax is a linear combination of the columns of A, and the column space is the set of every b that Ax can reach. With independent columns a 3×3 matrix reaches all of space and is invertible; with dependent columns the reachable set shrinks to a plane or line, so Ax = b has either no solution or infinitely many. The post also covers matrix types that show up constantly in robotics code (identity as the starting transform, diagonal gain and weight matrices, symmetric covariance matrices with the `(P + P.T)/2` fix, triangular matrices for back substitution) and compares the difference matrix with the cyclic (circulant) matrix: the cyclic one only reaches the plane b₁ + b₂ + b₃ = 0 and sends (1,1,1) to zero, which an interactive 3D demo shows. Robotics links, marked as the author's own extension, cover the Jacobian and singularities, odometry as the inverse of differencing, and loop closure with a fixed anchor pose in SLAM. It opens with three review problems from Sections 1.1–1.2 with full solutions.
