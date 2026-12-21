---
title: "[선형대수 #3] 내적의 의미 — 비춘 길이, 앞뒤·좌우 판단, 장부 균형, 법선"
date: 2026-12-15 16:20:00 +0900
categories: [TIL, Linear Algebra]
tags: [linear-algebra, dot-product, cross-product, robotics, strang]
series: linear-algebra
series_order: 3
group: concept
group_order: 3
math: true
description: 내적을 거리가 아닌 "비춘 길이"로 이해하고, 부호로 앞뒤를, 수직 벡터와의 내적으로 좌우를 판단하는 법과 장부 균형, 법선과 평면까지 그림으로 정리한 노트
---

{% include series-nav.html series="linear-algebra" %}

1.2절(내적으로부터의 길이와 각도)을 공부하면서 "내적이 얼마다"라는 말이 무슨 뜻인지 계속 막혔다. 공식은 외웠는데 숫자의 의미가 안 잡혀서, 질문을 하나씩 던지며 정리한 기록이다. 직접 움직여 볼 수 있는 그림도 함께 만들었다.

## 내적 공식 한 장 정리

| 공식 | 내용 |
|---|---|
| 정의 | $$\mathbf{v}\cdot\mathbf{w} = v_1w_1 + \cdots + v_nw_n = \mathbf{v}^T\mathbf{w}$$, 결과는 숫자 |
| 길이 | $$\lVert\mathbf{v}\rVert^2 = \mathbf{v}\cdot\mathbf{v}$$ |
| 단위벡터 | $$\mathbf{v}/\lVert\mathbf{v}\rVert$$, 2차원이면 $$(\cos\theta, \sin\theta)$$ 꼴 |
| 직교 | $$\mathbf{v}\cdot\mathbf{w} = 0$$ |
| 코사인 공식 | $$\cos\theta = \dfrac{\mathbf{v}\cdot\mathbf{w}}{\lVert\mathbf{v}\rVert\,\lVert\mathbf{w}\rVert}$$ |
| 코시-슈바르츠 | $$\lvert\mathbf{v}\cdot\mathbf{w}\rvert \le \lVert\mathbf{v}\rVert\,\lVert\mathbf{w}\rVert$$ |
| 삼각 부등식 | $$\lVert\mathbf{v}+\mathbf{w}\rVert \le \lVert\mathbf{v}\rVert + \lVert\mathbf{w}\rVert$$ |

왜 cos가 나오는지는 단위벡터 두 개로 보면 바로 보인다.

$$(\cos\alpha, \sin\alpha)\cdot(\cos\beta, \sin\beta) = \cos\alpha\cos\beta + \sin\alpha\sin\beta = \cos(\beta - \alpha)$$

## 내적은 거리가 아니다

처음에는 inner product라는 이름 때문에 "두 점 사이의 거리" 같은 것인 줄 알았다. 아니다. 거리는 $$\lVert\mathbf{v}-\mathbf{w}\rVert$$이고, 내적은 **두 벡터가 같은 방향으로 얼마나 겹치는지**다.

$$\mathbf{v}\cdot\mathbf{w} = \lVert\mathbf{v}\rVert \times (\mathbf{w}\text{를 }\mathbf{v}\text{ 방향으로 비춘 길이})$$

한쪽이 단위벡터라면 내적은 그냥 **"다른 벡터가 그 방향으로 얼마나 가는가"**다.

| 예 | 내적 | 의미 |
|---|---|---|
| $$\mathbf{h}=(1,0)$$, $$\mathbf{t}=(3,2)$$ | 3 | t는 h 방향으로 3만큼 간다 |
| 힘 10N, 같은 방향으로 2m | 20 | 일 20J |
| 힘 10N, 수직 방향으로 2m | 0 | 기여 없음 |
| 힘 10N, 반대 방향으로 2m | −20 | 반대로 작용 |

다만 내적에는 길이가 곱해져 있어서, 값만 보고 방향이 비슷한지 판단하면 안 된다. 방향 비교는 길이로 나눈 $$\cos\theta$$로 한다.

거리와의 관계도 있다. 거리는 내적 세 개로 계산된다.

$$\lVert\mathbf{v}-\mathbf{w}\rVert^2 = \mathbf{v}\cdot\mathbf{v} - 2\,\mathbf{v}\cdot\mathbf{w} + \mathbf{w}\cdot\mathbf{w}$$

이름의 inner는 모양에서 왔다. $$\mathbf{v}^T\mathbf{w}$$는 (1×n)(n×1)이라 1×1 숫자, $$\mathbf{v}\mathbf{w}^T$$는 n×n 행렬(outer product)이다.

## 부호로 앞뒤 판단하기

로봇 진행 방향을 단위벡터 $$\mathbf{h}$$, 목표 방향을 $$\mathbf{t}$$라고 하면:

| 내적 | 사잇각 | 판정 |
|---|---|---|
| + | 90° 미만 | 앞쪽 절반 |
| 0 | 90° | 정확히 옆 |
| − | 90° 초과 | 뒤쪽 절반 |

$$\cos\theta$$의 부호는 내적의 부호와 항상 같다(길이는 양수). 그래서 cos 값 하나로 +1 정면, 0 옆, −1 바로 뒤를 모두 읽을 수 있다. 여기서 "앞"은 정면이 아니라 진행 방향에 수직인 선을 경계로 한 **앞쪽 절반 전체**라는 점이 중요하다.

목표 점과 진행 방향을 끌어 보면 경계가 어떻게 움직이는지 볼 수 있다. 굵은 막대가 "h 방향으로 비춘 길이"다.

<iframe src="/assets/demos/dot-front-back.html" title="내적의 부호로 앞뒤 판단하기" loading="lazy" style="width:100%;height:980px;border:1px solid rgba(127,127,127,.35);border-radius:8px;"></iframe>

[새 탭에서 크게 보기](/assets/demos/dot-front-back.html){:target="_blank"}

## 좌우는 수직 벡터와 내적하면 된다

cos는 왼쪽 60°와 오른쪽 60°를 구분하지 못한다. 좌우는 진행 방향을 왼쪽으로 90° 돌린 벡터 $$\mathbf{h}_\perp = (-h_y, h_x)$$와 내적해서 판단한다. ⊥는 "수직(perp)" 기호다.

$$\mathbf{h}_\perp\cdot\mathbf{t} = h_x t_y - h_y t_x$$

양수면 왼쪽, 음수면 오른쪽이다. 이 값은 2차원 외적이자 2×2 행렬식이고, 1.1 연습문제 1번에서 본 $$ad - bc$$와 같은 모양이다. 결국 앞 축과 왼쪽 축에 각각 내적해서 **목표를 로봇 기준 좌표로 바꾼 것**이고, 두 값을 함께 넣으면 부호 있는 방향 오차가 나온다.

```python
forward = h @ t                    # 앞(+) / 뒤(-)
left = h[0]*t[1] - h[1]*t[0]       # 왼쪽(+) / 오른쪽(-)
err = np.arctan2(left, forward)    # -180° ~ 180°, +면 왼쪽으로 회전
```

`acos`, `atan`, `atan2`를 언제 쓰는지는 [기초 도구 글](/posts/linear-algebra-basics-trig-symbols/)에 따로 정리했다.

## 경제 예시: 장부 균형 = 직교

교재에는 내적을 경제에도 쓸 수 있다는 이야기가 나온다. 세 상품의 가격을 $$\mathbf{p}$$, 거래 수량을 $$\mathbf{q}$$(판 것은 +, 산 것은 −로 정함)라고 하면 $$\mathbf{p}\cdot\mathbf{q}$$는 받은 돈에서 낸 돈을 뺀 순현금이다.

가격이 $$\mathbf{p} = (3, 2, 5)$$(만원)일 때:

| 거래 $$\mathbf{q}$$ | 계산 | 내적 | 의미 |
|---|---|---|---|
| $$(4, -1, -2)$$ | 12 − 2 − 10 | 0 | 장부 균형 |
| $$(4, -1, -1)$$ | 12 − 2 − 5 | +5 | 5만원 남음 |
| $$(2, -1, -2)$$ | 6 − 2 − 10 | −6 | 6만원 모자람 |

장부가 맞는다는 건 **거래 벡터가 가격 벡터와 직교한다**는 뜻이다. 상품이 100개면 100차원이라 그림은 못 그리지만, 계산과 직관은 2차원과 똑같이 통한다.

## 법선과 평면: w·n = 0인 벡터들

1.2 연습문제에서 "$$\mathbf{w}\cdot\mathbf{n} = 0$$인 벡터들이 3차원 안의 평면을 채운다"는 말이 잘 안 그려졌다. 깃대와 바닥으로 생각하면 쉽다. 바닥에 꽂힌 깃대가 법선 $$\mathbf{n}$$이고, 바닥에 눕힌 화살표는 어느 방향이든 깃대와 직각이다. 그런 화살표를 다 모으면 바닥 평면이 된다.

- $$\mathbf{n} = (0,0,1)$$이면 조건은 $$z = 0$$, 즉 xy평면이다.
- $$\mathbf{n} = (1,1,1)$$이면 $$x + y + z = 0$$인 기운 평면이다.
- 조건이 하나 붙으면 자유도가 3에서 2로 줄어서 2차원 평면이 된다.

<iframe src="/assets/demos/normal-plane.html" title="법선 n과 n에 수직인 평면" loading="lazy" style="width:100%;height:900px;border:1px solid rgba(127,127,127,.35);border-radius:8px;"></iframe>

[새 탭에서 크게 보기](/assets/demos/normal-plane.html){:target="_blank"}

## 로보틱스에서는 (덧붙인 연결)

교재 범위를 넘지만, 내적과 외적이 로봇 코드에서 어떻게 쓰이는지 사례 네 개(목표점 조향, 센서 시야각, 경로 추종, 렌치 토크)를 직접 움직여 볼 수 있게 정리했다.

<iframe src="/assets/demos/dot-cross-robotics.html" title="로봇 코드 속 내적과 외적 사례" loading="lazy" style="width:100%;height:1250px;border:1px solid rgba(127,127,127,.35);border-radius:8px;"></iframe>

| 연산 | 결과 | 실무에서 묻는 질문 |
|---|---|---|
| 내적 | 숫자 | 이 방향으로 얼마나? 앞인가? |
| 2D 외적 | 숫자 (부호) | 왼쪽인가? 경로에서 얼마나 벗어났나? |
| 3D 외적 | 벡터 | 두 방향에 수직인 방향은? 회전축은? |

- **센서 시야각:** 시야각 120°라면 $$\cos\theta > 0.5$$인지만 보면 된다. arccos가 필요 없다.
- **바닥 높이:** 점 $$\mathbf{p}$$의 바닥 높이는 $$\mathbf{p}\cdot\hat{\mathbf{n}}$$이다. 포인트 클라우드에서 바닥과 장애물을 가를 때 쓴다.
- **정규화:** 방향 벡터는 계산 오차로 길이가 1에서 벗어나므로 주기적으로 다시 정규화한다.

## 배운 점

- 내적은 거리가 아니라 "비춘 길이 × 길이", 즉 겹침의 정도다.
- 부호는 앞뒤를, cos의 크기는 얼마나 어긋났는지를, 수직 벡터와의 내적은 좌우를 알려 준다.
- "내적 = 0"은 직교, 장부 균형, 평면 위에 있음을 모두 같은 한 줄로 표현한다.

## 🇺🇸 Summary

Notes from Section 1.2 of Strang's *Introduction to Linear Algebra* on what a dot product value actually means. The dot product is not a distance: it measures overlap, equal to one vector's length times the length of the other's projection onto it, so with a unit vector it is simply "how far the other vector goes in that direction". Its sign tells front from back relative to a heading (the boundary is the perpendicular line, so "front" is a half-plane), the cosine tells how far off-axis a direction is, and dotting with the heading rotated by 90° (the 2D cross product, i.e. a 2×2 determinant) tells left from right; combining both with `atan2` gives a signed steering error. Two more readings of "dot product = 0" are covered: a balanced ledger (price vector orthogonal to the trade vector) and the plane of all vectors perpendicular to a normal vector. Interactive demos are included for front/back judgment and the normal plane, plus a page of four robotics cases (steering, sensor field of view, path following with cross-track error, and wrench torque), with the robotics material marked as the author's own extension beyond the textbook.
