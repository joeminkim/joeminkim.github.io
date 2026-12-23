---
layout: post
title: "Day 5: LLM Fundamentals"
date: 2026-12-23 16:50:32+0900
description:
tags: concept
---
## Goal

- What I wanted to understand:

LLM의 작동 원리와 활용 방법에 대해서 배운다.

## Key Concepts

- **What** (definition): 
  - LLM의 작동 원리
- **How** (mechanism): 
  - Embedding
    - 문장을 토큰화 과정을 통해서 토큰으로 만든 뒤에 숫자로 바꾸어 다차원 배열에 mapping 해서 벡터 공간의 좌표로 만드는 과정.
    - 의미가 유사하다면, 벡터 공간에서 서로 가까이 있다, (Semantic similarity)
  - Mapping
    - 단어를 벡터 공간으로 배치하는 것.
  - 공간정리기법
    - 단어의 맥락, 주제, 의미 등을 다른 평가 기준 (차원)으로 공간을 정리한다. 
  - word2vec
    - 단어의 의미를 반영하는 임베딩 모델
    - ex) king - man + woman = queen
  - Next-token Prediction
    - LLM은 확률을 기반으로 다음 단어를 예측한다.
- **Why** (purpose): 
  - Embedding
    - 컴퓨터가 이해하고 연산할 수 있도록 바꾼다.



- **What** (definition): 
  - 프롬프트 엔지니어링
    - 프롬프트를 어떻게 작성하는지에 따라 LLM의 결과물에 영향을 많이 끼친다.

- **How** (mechanism): 
  - 프롬프트 엔지니어링
    - 역할, 목적, 맥락, 형식, 조건 등이 프롬프팅 할 때 중요하다.
  - Attention mechanism
    - LLM은 중요한 단어와 그렇지 않은 단어를 가중치에 따라 계산해서 처리한다.
  - Negative Prompting
    - 하지 말아야 할 내용을 명시해서 프롬프트를 작성한다.
  - Chain of Thoughts
    - 중간의 추론 단계를 명시해서 프롬프트 작성한다.
    - Context를 활용한다
  - 프롬프팅 패턴
    - zero-shot: 한번에 지시문을 작성한다.
    - few-shot: 여러가지 예시를 주어 지시문을 작성한다.

- **Why** (purpose): 





## Use Cases & Limitations <!-- optional -->

- When to use:
- Limitations / caveats:
- Compared to what I already know:

## Open Questions <!-- optional -->

- 