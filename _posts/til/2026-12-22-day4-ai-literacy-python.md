---
layout: post
title: "Day 4: AI Literacy & Python"
date: 2026-12-22 08:06:25+0900
description:
tags: concept
---
## Goal

- What I wanted to understand:

AI의 발전과 관련된 중요한 키워드를 안다.

토큰과 임베딩에 대해서 배우고, Python으로 실습을 해본다.



## Key Concepts

- **What** (definition):
  - Neural Network

- 

- **How** (mechanism):
  - 그간의 역사
    - linear한 관계로는 XOR 문제를 해결할 수 없었고, 여러 layer를 통과하고 Sigmoid 함수를 통해서 non-linear 한 관계를 찾았다.
    - 더 많은 layer를 쌓으면 문제가 해결될 수 있지 않을까?
      - Deep Learning으로의 시작
  - Deep learning
    - input / hidden / output layer 존재
    - \# of parameters
      - 파라미터를 갯수를 구하는 방법을 배웠고. bias term을 잊으면 안된다.
      - 학습을 할 때 sigmoid를 통과한다.
      - 하나의 변수를 배우기 위해선 그 전 모든 변수를 알고 수정을 해야한다. 
        - 따라서, feed-forward 방식으로는 parameter를 배우기 어렵다.
      - Backpropagation을 통하면 배울 수 있다.
        - Geoffrey Hinton
  - Vanishing Gradient
    - Backpropagation을 할 때 layer 수가 많아지면 output layer에 가까운 layer는 괜찮지만, 갈수록 gradient가 0으로 가면서 학습이 어려워 진다.
    - 나중에 ReLU 함수를 사용하면서 문제가 해결된다.
  - ReLU (Rectified Linear Unit)
    - max(0, x)
    - vanishing gradient 문제를 해결한다.
  - Dropout
    - Hidden layers에 특정 노드를 랜덤하게 제외시킨다.
    - Overfitting 문제를 해결하는데 도움이 된다.
  - AlexNet
    - DL 시대의 시작.
  - GAN (Generative Adversarial Network)
    - Generator는 가짜 데이터를 만들어 Discriminator을 속이는 역할을 한다.
    - Discriminator는 진짜 데이터와 가짜 데이터를 판별하는 역할을 한다.
    - 서로 경쟁한다.
  - Seq2Seq
    - 초기의 NLP 방식으로 번역을 할 때 쓰였다.
    - 문장을 토큰으로 나누어, 각 토큰을 모델에 입력을 받는데.
    - 순차적으로 입력을 해야해서, 속도가 느리고 (Transformer 대비), 시간이 지날수록 앞쪽 내용을 까먹는다는 단점이 있음.
  - 토큰
    - 의미를 가진 최소 단위로 쪼갠 것을 의미한다.
    - 문장을 잘게 쪼개어 토큰으로 만드는 것을 Tokenizer 라고 한다.
  - Embedding
    - 토큰의 의미와, 관계를 벡터 형태로 맵핑하는 것을 임베딩이라고 한다. 

- **Why** (purpose):



- **What** (definition):
  - Python의 string을 처리하는 기본적인 함수들
- **How** (mechanism):
  - strip: 앞뒤 공백을 없앤다.
  - split: 특정 문자를 기준으로 앞 뒤로 나누어 주는 함수다.
  - lower: 문자를 소문자로 바꾸어 준다.
  - casefold: 문자를 대소문자로 구분해준다. 
  - join: 문자들을 사이에 원하는 문자를 끼워주는 함수다.
- **Why** (purpose):

## Use Cases & Limitations <!-- optional -->

- When to use:
- Limitations / caveats:
- Compared to what I already know:

## Open Questions <!-- optional -->

- 