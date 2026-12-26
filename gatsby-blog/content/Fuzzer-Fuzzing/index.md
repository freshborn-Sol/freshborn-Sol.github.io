---
title: "[미션] Fuzzer와 Fuzzing 알아보기"
date: "2026-12-26"
categories: ["블로그/기술문서"]
author: "류한솔"
emoji: "🧪"
---

이번 미션에서는 퍼징의 개념과 종류를 정리하고, AFL++와 Jackalope의 동작 방식을 비교했다.

## 1. 퍼징과 퍼저

**퍼징**(fuzzing)은 프로그램에 다양한 입력을 자동으로 넣어 예상한 대로 처리하는지 확인하는 테스트 방법이다. **퍼저**(fuzzer)는 테스트에 사용할 입력을 만들거나 바꿔서 프로그램에 전달하는 도구다.

## 2. 퍼징의 종류

### 입력을 만드는 방법

- **변이 기반 퍼징**(Mutation-based fuzzing)은 기존 입력을 바꿔 새 입력을 만든다. 출발점으로 사용하는 입력을 시드(seed)라고 한다. 변이 방법 중 하나인 비트 플리핑(bit flipping)은 특정 비트를 0에서 1로 또는 1에서 0으로 뒤집는다.
- **생성 기반 퍼징**(Generation-based fuzzing)은 데이터의 구조나 프로토콜을 바탕으로 입력 형식에 맞는 데이터를 새로 만든다. 형식에 맞는 입력을 구성할 수 있고, 복잡한 형식은 생성 규칙을 준비하는 데 시간이 걸릴 수 있다.

### 실행 결과를 활용하는 방법

**커버리지 기반 퍼징**(Coverage-guided fuzzing)은 각 입력으로 프로그램의 어느 부분이 실행됐는지 살피고, 그 결과를 다음 테스트에 활용하는 방식이다. 이전에 실행되지 않았던 코드에 도달한 입력을 보관해 이후 테스트에 사용할 수 있다.

## 3. 퍼저

### AFL++

C 코드를 `afl-clang-fast`로 컴파일하면 실행 파일에 **어느 코드가 실행됐는지 기록하는 명령**이 들어간다. 그다음 `afl-fuzz`가 여러 입력을 넣어 프로그램을 실행하고, 그 기록을 읽어 실제로 어느 코드가 실행됐는지 확인한다.

![AFL++ 메시지 길이 검사 결과](./AFL-1.png)

메시지 길이 검사 실습에서는 20초 동안 48,012회 실행했고, 저장된 충돌과 멈춤은 모두 0건이었다.

![AFL++ 충돌과 멈춤 기록](./AFL-2.png)

충돌과 멈춤을 확인한 별도 실습에서는 최종 통계에 각각 1건이 저장됐다.

### Jackalope

먼저 일반 `clang`으로 C 코드를 컴파일해 실행 파일을 만든다. Jackalope가 이 파일을 실행하면 **TinyInst가 실행 중에 기록 기능을 붙여** 어느 코드가 실행됐는지 파악한다. 이렇게 실행 정보를 기록할 수 있도록 하는 작업을 **계측**이라고 한다.

![Jackalope 충돌과 멈춤 기록](./Jackalope.png)

미리 준비한 입력 세 개를 실행했고, 충돌과 멈춤이 각각 1건씩 기록됐다.

이번 실습에서 확인한 차이는 계측 시점이다. **AFL++는 컴파일할 때, Jackalope는 실행 중에** 기록 기능을 붙였다.

## 참고 자료

- [google/fuzzing 입문 문서](https://github.com/google/fuzzing/blob/master/docs/intro-to-fuzzing.md)
- [AFL++ GitHub](https://github.com/AFLplusplus/AFLplusplus)
- [Jackalope GitHub](https://github.com/googleprojectzero/Jackalope)
- [Fuzzing Study Tistory](https://dhkstn.tistory.com/entry/Fuzzing-Study)

