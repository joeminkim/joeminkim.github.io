---
layout: post
title: "Day 2: Git-and-Github"
date: 2026-12-18 07:57:06+0900
description:
tags: concept
---
## Goal

- What I wanted to understand:

버전 컨트롤과 협업을 위해서 Git과 GitHub에 관련된 내용을 배운다.

핵심이 되는 git의 commands의 기능과 사용 방법을 배운다.



## Key Concepts

- **What** (definition): 
  - Git의 key commands
- **How** (mechanism):
  - merge: branch가 나뉜 파일들을 하나의 파일로 합쳐준다. 
  - rebase: git의 내용이 분기된 부분을, main의 commit 다음에 새로운 commit으로 수정을 해서 linear 한 기록을 남긴다.
  - reset: 기존의 commit의 기록을 없애고 이전 commit으로 되돌리는 기능. 다른 사람과 동시에 작업한다면, 꼬일 수 있다.
    - HEAD를 다른 commit으로 옮긴다.
    - soft, mixed, hard 옵션이 있다.
  - restore:   commit 하기 전에 쓴다. 파일이 바뀐 부분을 원래대로 돌린다.
    - staged: staging에 add 한 파일을 다시 취소한다.
    - 일반적으론 파일 수정을 원래대로 돌린다. 
  - revert: 파일은 이전의 commit 내용으로 돌아가지만, 새로운 commit으로 저장. 다른 사람과 동시에 작업한다면 revert를 써야한다. 
  - fetch: remote에 있는 commit을 가져온다.
  - pull: remote에 있는 commit을 가져와 working tree에 있는 파일과 merge 까지 한다.
  - branch: 하나의 프로젝트에서 동시에 여러 일을 할 수 있도록 split 한다.
  - switch: git의 다른 branch로 이동한다.
  - clone: remote에서 가져온다.
  - config: 사용자 정보를 설정한다. 이름, 이메일, 에디터 등.
  - 그 외: status, log, diff etc.

- **Why** (purpose):
  - 각 상황에 맞는 방식으로 버전을 관리해야한다.
  - 여러 사람이 함께 작업을 한다면, 구체적인 ground rules를 정하고 진행한다.
  - 동시에 작업하는 사람들을 배려하는 방식으로 commands를 사용한다.

  
- **What** (definition):
  - GitHub은  git 을 저장할 수 있는 remote repository.
- **How** (mechanism):
  - .gitignore: 보안의 위협이나, trace 하지 않을 파일을 관리하는 파일.
  - 
- **Why** (purpose):



## Use Cases & Limitations <!-- optional -->

- When to use:
- Limitations / caveats:
- Compared to what I already know:

## Open Questions <!-- optional -->

- 