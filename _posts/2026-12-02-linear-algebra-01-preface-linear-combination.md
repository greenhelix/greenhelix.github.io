---
title: "[선형대수 #1] 머리말과 1.1 — 선형결합, 그리고 '새 방향이 몇 개인가'"
date: 2026-12-02 17:00:00 +0900
categories: [TIL, Linear Algebra]
tags: [linear-algebra, strang, linear-combination, linear-dependence, robotics]
series: linear-algebra
series_order: 1
group: concept
group_order: 1
math: true
description: 스트랭 선형대수 머리말의 큰 그림과 1.1절 선형결합을 정리하고, 연습문제로 직선·평면·공간을 판단하는 방법을 익힌 기록
---

{% include series-nav.html series="linear-algebra" %}

로보틱스와 딥러닝을 제대로 이해하려고 스트랭의 *Introduction to Linear Algebra*(6판 번역본)를 공부하기 시작했다. 이 글은 머리말에서 잡은 큰 그림, 1.1절 개념, 그리고 연습문제를 풀면서 정리한 판단 방법을 기록한 것이다.

## 머리말: 선형대수는 "행렬의 분해"

머리말의 핵심 메시지는, 각 장이 결국 행렬을 어떻게 쪼개는지 배우는 과정이라는 것이다.

| 분해 | 장 | 한 줄 설명 |
|---|---|---|
| $A = LU$ | 2장 | 가우스 소거법을 행렬로 표현 |
| $A = QR$ | 4장 | 직교화 (Gram-Schmidt) |
| $A = Q\Lambda Q^T$ | 6장 | 대칭행렬의 고유값 분해 |
| $A = U\Sigma V^T$ | 7장 | SVD, 모든 행렬에 적용되는 분해 |

행렬은 세 가지 얼굴을 가진다.

- **데이터 그릇:** 행은 샘플, 열은 특성이다 (데이터 과학 관점).
- **변환:** 벡터에 곱하면 새로운 벡터가 나온다 (기하학 관점).
- **연립방정식의 압축:** $A\mathbf{x}=\mathbf{b}$ (수학 관점).

딥러닝의 신경망은 $W\mathbf{x}+\mathbf{b}$ 형태의 행렬-벡터 곱을 층층이 쌓은 것이라서, 1~2장의 내용이 곧 순전파(forward pass)의 계산이다.

## 1.1 선형결합: 벡터로 할 수 있는 일은 두 가지뿐

벡터로 할 수 있는 건 **숫자를 곱하기**와 **더하기**뿐이다. 이 둘을 합친 것이 선형결합(linear combination)이다.

$$c\mathbf{v} + d\mathbf{w}$$

선형대수 전체를 관통하는 질문은 이것이다. **"어떤 $c, d$를 쓰면 목표 벡터 $\mathbf{b}$를 만들 수 있는가?"**

### 선형결합이 만드는 모양

$c, d$를 모든 값으로 바꿔 가며 만든 점들의 모양은 벡터들의 관계에 따라 달라진다.

| 벡터들의 관계 | 결합이 채우는 곳 |
|---|---|
| 모두 한 벡터의 배수 | 원점을 지나는 **직선** |
| 독립인 방향이 2개 | 원점을 지나는 **평면** |
| 독립인 방향이 3개 (3차원) | **공간 전체** |

### 판단하는 생각의 흐름

벡터를 하나씩 추가하면서 매번 이렇게 묻는다.

> **"새로 온 이 벡터를, 이미 가진 벡터들로 만들 수 있나?"**

- **만들 수 있다:** 추가해도 갈 수 있는 곳이 늘지 않는다.
- **만들 수 없다:** 새로운 방향이 생겨서 직선 → 평면 → 공간으로 넓어진다.

벡터의 **개수**가 아니라 **독립인 방향의 개수**를 센다. 벡터가 3개여도 방향이 2개뿐이면 평면이다.

## 연습문제로 확인하기

각 문제는 번호와 한 줄 요약만 적었다. 답은 저자의 공식 풀이집과 대조했다.

### 1번: 두 벡터가 같은 직선 위에 있을 조건

$(c,d)$가 $(a,b)$의 $m$배라면 $c=ma$, $d=mb$이다. $m$을 없애면 $ad = bc$, 즉 $ad - bc = 0$이다. 나중에 행렬식으로 다시 만나는 식이다.

### 3번: 선형결합의 모양 판단

- **(a)** 두 번째 벡터가 첫 번째의 3배라서 **직선**이다.
- **(b)** 두 벡터가 서로의 배수가 아니라서 **평면**이다.
- **(c)** 앞의 두 벡터가 만든 평면에 세 번째가 들어가는지 식으로 확인했더니 들어가지 않아서 **공간 전체**다.

(c)처럼 확인할 때는 "세 번째 = $s \times$ 첫째 $+ t \times$ 둘째"를 성분별로 풀어서, 세 식을 동시에 만족하는 $s, t$가 있는지 본다. 없으면 새 방향이다.

### 7번: 세 벡터가 한 평면에 있는 이유

세 벡터의 합이 영벡터이다. 그러면 $\mathbf{w} = -\mathbf{u} - \mathbf{v}$이므로 $\mathbf{w}$는 $\mathbf{u}, \mathbf{v}$가 만든 평면 안에 있다. 이런 관계를 **선형종속**이라고 한다.

### 8번: 만들 수 있는 벡터와 없는 벡터

$\mathbf{v}$와 $\mathbf{w}$의 성분 합이 각각 0이면, 어떻게 섞어도 성분 합은 0이다. 그래서 성분 합이 0인 $(3,3,-6)$은 만들 수 있고($c=3,\ d=9$), 합이 12인 $(3,3,6)$은 만들 수 없다.

### 10번(도전): 독립인지 종속인지

$\mathbf{u}=(1,1,0)$, $\mathbf{v}=(0,1,1)$은 독립이다. 그러므로 $\mathbf{w}=(a,b,c)$가 이 둘의 결합이면 종속이다. 결합은 $(s,\ s+t,\ t)$ 꼴이라서 조건은 $b = a + c$이다. $b \ne a+c$이면 독립이다.

### 나머지 문제 답

| 번호 | 답 |
|---|---|
| 2 | $(5,0)$, $(-5,12)$, $(0,-12)$, 합은 영벡터, 길이는 5, 13, 12 |
| 4 | $\mathbf{v}+\mathbf{w}=(2,3)$, $\mathbf{v}-\mathbf{w}=(6,-1)$ |
| 5 | $\mathbf{v}=(3,3)$, $\mathbf{w}=(2,-2)$ |
| 6 | $3\mathbf{v}+\mathbf{w}=(7,5)$, $c\mathbf{v}+d\mathbf{w}=(2c+d,\ c+2d)$ |
| 11 | $(4,0)$, $(-2,2)$, $(4,4)$ |

## 헷갈렸던 점: 종속이면 직선인가?

처음에는 선형종속이면 "선 위에 있는 것"이라고 생각했다. 그런데 7번의 세 벡터는 **평면** 위에 있다. 종속은 "방향이 부족하다"는 뜻일 뿐이고, 몇 개가 부족한지는 따로 세어야 한다.

- 3개 중 독립인 방향이 1개 → 직선
- 3개 중 독립인 방향이 2개 → 평면

## 로보틱스 관점에서 짚어 둘 것

1장 단계에서는 아래 네 가지를 이해해 두면 뒤에서 덜 헷갈린다. (이 부분은 강의나 교재에 나온 내용이 아니라, 뒤 장과 연결해서 내가 덧붙인 정리다.)

| 개념 | 로보틱스에서 |
|---|---|
| 선형결합 | 여러 관절이 만드는 움직임을 더해서 끝점의 움직임을 얻는다. 속도 합성이 대표적이다 |
| $A\mathbf{x}$ = 열의 선형결합 | 야코비안의 각 열은 관절 하나가 끝점을 움직이는 방향이고, 관절 속도로 섞어서 끝점 속도를 만든다 |
| 결합이 채우는 곳 | 로봇이 낼 수 있는 속도의 범위다. 독립인 방향이 모자라면 못 가는 방향이 생긴다 (8번의 $(3,3,6)$과 같은 구조) |
| 선형종속 | 열이 종속이면 특정 자세에서 어떤 방향으로도 움직일 수 없는 특이점이 된다 |

표의 네 줄을 그림 하나로 보면 아래와 같다. 2관절 로봇팔의 끝점에 그려진 두 화살표가 야코비안의 열이고, 관절 속도로 두 열을 섞은 것이 끝점 속도다. 팔을 쭉 펴면 두 열이 한 직선에 놓이고(선형종속), 바깥 방향으로는 움직일 수 없게 된다.

<iframe src="/assets/demos/robot-arm-jacobian.html" title="로봇팔 야코비안과 특이점" loading="lazy" style="width:100%;height:1080px;border:1px solid rgba(127,127,127,.35);border-radius:8px;"></iframe>

## 배운 점

- 벡터로 할 수 있는 일은 선형결합뿐이고, 그 결과의 모양은 독립인 방향의 개수가 정한다.
- 판단할 때는 "새로 온 벡터가 이미 가진 것들로 만들어지는가"를 식으로 확인한다.
- 종속이라고 항상 직선은 아니다. 평면일 수도 있다.

## 🇺🇸 Summary

Notes from the preface and Section 1.1 of Strang's *Introduction to Linear Algebra* (6th edition, Korean translation). The preface frames linear algebra as matrix factorization (LU, QR, eigen-decomposition, SVD) and shows that neural-network layers are repeated matrix-vector products. Section 1.1 centers on linear combinations: the set of all combinations of some vectors forms a line, a plane, or the whole space depending on how many independent directions the vectors contain, not on how many vectors there are. The practical test is to add vectors one at a time and ask whether the new one can already be built from the previous ones. Worked exercises cover when two vectors are parallel ($ad=bc$), identifying the shape of a span, why three vectors summing to zero lie in one plane (linear dependence), why a combination of vectors whose components each sum to zero can never reach a vector whose components sum to 12, and the independence condition $b = a + c$ for a third vector. Answers were checked against the author's published solution manual. A common misconception is also recorded: linear dependence does not imply a line, it can also mean a plane. Finally, four robotics connections are noted (velocity composition, Jacobian columns as per-joint end-effector directions, reachable velocity range, and singular configurations), marked as the author's own preview of later chapters.
