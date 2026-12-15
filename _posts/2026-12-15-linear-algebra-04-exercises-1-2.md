---
title: "[선형대수 #4] 1.2 연습문제 — 단위벡터, 직교, 투영의 시작"
date: 2026-12-15 16:30:00 +0900
categories: [TIL, Linear Algebra]
tags: [linear-algebra, dot-product, exercises, strang]
series: linear-algebra
series_order: 4
group: problem
group_order: 1
math: true
description: 스트랭 선형대수 1.2절 연습문제 중 핵심 8문제를 골라 생각의 흐름과 함께 풀고, 1.1 5번을 다시 자세히 푼 기록
---

{% include series-nav.html series="linear-algebra" %}

1.2절 연습문제는 29개라 다 풀기보다 핵심 문제를 골랐다. 기준은 부호, 직교, 단위벡터, 각도, 그리고 로보틱스와 이어지는지다. 문제 원문은 옮기지 않고 번호와 내 말로 쓴 요약만 적었다. 답은 저자의 공식 풀이집과 대조했고, 설명과 생각의 흐름은 직접 정리한 것이다.

## 고른 문제

| 구분 | 번호 | 주제 |
|---|---|---|
| 필수 | 3, 4, 6, 7, 8, 12 | 단위벡터, 단위벡터 성질, 수직인 벡터들의 모양, 각도, 참/거짓, 수직 벡터 만들기 |
| 연결 | 11 | 내적이 음수인 벡터들 |
| 도전 | 20 | 삼각 부등식 증명 |

## 3번: 단위벡터와 사잇각

$$\mathbf{v} = (4,3)$$, $$\mathbf{w} = (1,2)$$ 방향의 단위벡터와 사잇각.

- 단위벡터는 길이로 나눈다: $$(0.8,\ 0.6)$$, $$(1,2)/\sqrt5$$
- $$\cos\theta = \dfrac{10}{5\sqrt5} = \dfrac{2}{\sqrt5} \approx 0.894$$, 약 26.6°
- $$\mathbf{w}$$와 90°인 벡터는 $$(2, -1)$$이다. x와 y를 맞바꾸고 한쪽에 마이너스를 붙이면 된다.

## 4번: 단위벡터의 성질

$$\mathbf{v}\cdot\mathbf{v} = 1$$과 분배법칙만 쓰면 된다.

| | 답 |
|---|---|
| (a) $$\mathbf{v}\cdot(-\mathbf{v})$$ | −1 |
| (b) $$(\mathbf{v}+\mathbf{w})\cdot(\mathbf{v}-\mathbf{w})$$ | 1 − 1 = 0, 즉 90° |
| (c) $$(\mathbf{v}-2\mathbf{w})\cdot(\mathbf{v}+2\mathbf{w})$$ | 1 − 4 = −3 |

(b)에서 가운데 두 항은 $$\mathbf{v}\cdot\mathbf{w} = \mathbf{w}\cdot\mathbf{v}$$라 지워진다. **변 길이가 같은 평행사변형(마름모)은 대각선이 직교한다**는 뜻이다. 아래 1.1의 5번은 반대로 변이 직교해서 대각선 길이가 같은 경우라, 둘을 구분해 두었다.

## 6번: 수직인 벡터들은 어떤 모양인가

"수직"을 "내적 = 0" 식으로 바꾸면 모양이 보인다.

- $$(2,-1)$$에 수직: $$2x - y = 0$$, **직선**
- $$(1,1,1)$$에 수직: $$x + y + z = 0$$, **평면**
- $$(1,1,1)$$과 $$(1,2,3)$$ 모두에 수직: 식 두 개, **직선**

3차원에서는 조건이 하나 붙을 때마다 차원이 하나 줄어든다. 마지막 직선의 방향은 3D 외적으로 바로 나온다: $$(1,1,1)\times(1,2,3) = (1,-2,1)$$. 포인트 클라우드에서 평면의 법선을 구하는 방법과 같다.

## 7번: 각도 구하기

| | 내적 | 길이 | cos | 각 |
|---|---|---|---|---|
| (a) $$(1,\sqrt3)$$, $$(1,0)$$ | 1 | 2, 1 | 1/2 | 60° |
| (b) $$(2,2,-1)$$, $$(2,-1,2)$$ | 0 | 3, 3 | 0 | 90° |
| (c) $$(1,\sqrt3)$$, $$(-1,\sqrt3)$$ | 2 | 2, 2 | 1/2 | 60° |
| (d) $$(3,1)$$, $$(-1,-2)$$ | −5 | $$\sqrt{10}$$, $$\sqrt5$$ | $$-1/\sqrt2$$ | 135° |

(b)는 내적이 0이라 길이를 구할 필요도 없다. (d)는 cos가 음수라 둔각, 즉 "뒤쪽"을 향한다.

## 8번: 참 / 거짓

- **u가 v와 w에 각각 수직이면 v와 w도 수직이다 → 거짓.** 반례는 $$\mathbf{u}=(0,0,1)$$, $$\mathbf{v}=\mathbf{w}=(1,0,0)$$. u에 수직인 벡터들은 평면 하나를 이루고, 그 안에서는 아무 방향이나 될 수 있다. "수직의 수직은 수직"이 아니다.
- **u가 v와 w에 수직이면 v + 2w에도 수직이다 → 참.** $$\mathbf{u}\cdot(\mathbf{v}+2\mathbf{w}) = 0 + 0$$. 선형결합도 계속 수직이라, 수직인 벡터들의 모임이 평면(부분공간)이 된다.
- **수직인 단위벡터 u, v에 대해 두 벡터 차의 길이는 √2다 → 참.** 제곱하면 1 − 0 + 1 = 2.

## 11번: 내적이 음수인 벡터들

내적이 음수면 사잇각이 90°보다 크고, 그런 벡터들은 기준 벡터에 수직인 평면을 경계로 **반대쪽 절반 공간**을 채운다. 2차원에서 본 "뒤쪽 절반"을 3차원으로 옮긴 것이다.

## 12번: 수직인 벡터 만들기 (가장 중요)

$$\mathbf{v} = (1,1)$$, $$\mathbf{w} = (1,5)$$에서 $$\mathbf{w} - c\mathbf{v}$$가 $$\mathbf{v}$$에 수직이 되는 $$c$$.

$$\mathbf{v}\cdot(\mathbf{w} - c\mathbf{v}) = \mathbf{v}\cdot\mathbf{w} - c\,(\mathbf{v}\cdot\mathbf{v}) = 6 - 2c = 0 \;\Rightarrow\; c = 3$$

검산하면 $$\mathbf{w} - 3\mathbf{v} = (-2, 2)$$이고 $$(1,1)$$과의 내적이 0이다. 일반식은 $$c = \dfrac{\mathbf{v}\cdot\mathbf{w}}{\mathbf{v}\cdot\mathbf{v}}$$다.

$$c\mathbf{v}$$는 $$\mathbf{w}$$ 중 $$\mathbf{v}$$ 방향으로 비친 부분이고, 그걸 빼면 수직인 부분만 남는다. 4장의 투영과 Gram-Schmidt가 이 계산이고, 로봇 경로 추종에서 "경로를 따라 온 거리"와 "경로에서 벗어난 거리"를 나누는 것도 같은 구조다.

## 20번 (도전): 삼각 부등식

길이 문제는 제곱해서 내적으로 바꾸는 게 정석이다.

$$\lVert\mathbf{v}+\mathbf{w}\rVert^2 = \mathbf{v}\cdot\mathbf{v} + 2\,\mathbf{v}\cdot\mathbf{w} + \mathbf{w}\cdot\mathbf{w} \le \lVert\mathbf{v}\rVert^2 + 2\lVert\mathbf{v}\rVert\lVert\mathbf{w}\rVert + \lVert\mathbf{w}\rVert^2 = (\lVert\mathbf{v}\rVert + \lVert\mathbf{w}\rVert)^2$$

가운데에 코시-슈바르츠를 끼워 넣은 뒤 양변에 제곱근을 씌우면 끝이다.

## 복습: 1.1 5번 다시 풀기

$$\mathbf{v}+\mathbf{w} = (5,1)$$, $$\mathbf{v}-\mathbf{w} = (1,5)$$에서 $$\mathbf{v}$$, $$\mathbf{w}$$ 구하기. 모르는 벡터 두 개, 식 두 개라 숫자 연립방정식처럼 더하고 뺀다.

1. 더하기: $$2\mathbf{v} = (6,6)$$이라 $$\mathbf{v} = (3,3)$$
2. 빼기: $$2\mathbf{w} = (4,-4)$$라 $$\mathbf{w} = (2,-2)$$
3. 검산: $$(3+2,\ 3-2) = (5,1)$$, $$(3-2,\ 3+2) = (1,5)$$

두 대각선이 주어지고 변을 찾는 문제다. 구해 보면 $$\mathbf{v}\cdot\mathbf{w} = 0$$이고 길이도 같아서, 이 평행사변형은 정사각형이다.

## 배운 점

- "수직"은 항상 "내적 = 0"이라는 식으로 바꿔서 푼다.
- 길이가 나오는 문제는 제곱해서 내적으로 바꾼다.
- 12번의 "비친 부분을 빼면 수직 성분만 남는다"는 투영, Gram-Schmidt, 경로 추종으로 계속 이어진다.

## 🇺🇸 Summary

Worked solutions for eight selected exercises from Section 1.2 of Strang's *Introduction to Linear Algebra* (6th edition), chosen for unit vectors, orthogonality, angles and links to robotics; problem statements are summarized in my own words and answers were checked against the author's published solution manual. Highlights: for unit vectors, $(v+w)\cdot(v-w)=0$ shows a rhombus has perpendicular diagonals; vectors perpendicular to one vector in 3D form a plane and those perpendicular to two form a line whose direction is their cross product; "perpendicular to perpendicular" is not perpendicular; and the key exercise, choosing $c = v\cdot w / v\cdot v$ so that $w - cv$ is perpendicular to $v$, is the seed of projection and Gram-Schmidt and mirrors splitting a robot's position into along-path progress and cross-track error. The post ends with the triangle inequality proved from Cauchy–Schwarz and a step-by-step redo of exercise 1.1 #5.
