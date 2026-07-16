Spring Boot Test Guide

Practical Spring Boot Testing Guide
JUnit5 · AssertJ · Mockito · H2 · MockMvc · SpringBootTest · Hexagonal Architecture

⸻

📖 소개

이 Repository는 단순한 JUnit 문법을 정리한 문서가 아닙니다.

실제 Spring Boot 프로젝트에서 사용하는 테스트 전략과 테스트 코드를
처음부터 끝까지 실습하며 배울 수 있도록 작성된 실무 가이드입니다.

다음 내용을 모두 다룹니다.

* JUnit5
* AssertJ
* Mockito
* H2 Database
* Spring Test
* MockMvc
* SpringBootTest
* Hexagonal Architecture
* Jenkins
* 테스트 전략
* 실무 프로젝트

⸻

🎯 목표

이 Repository를 모두 학습하면 아래 수준을 목표로 합니다.

* Spring Boot 테스트 코드 작성
* Service Layer 테스트 작성
* Repository 테스트 작성
* Controller 테스트 작성
* Integration 테스트 작성
* Hexagonal Architecture 테스트 작성
* Jenkins에서 테스트 실행
* 실무 코드 리뷰 대응

⸻

👨‍💻 대상

이 Repository는 다음과 같은 개발자를 대상으로 합니다.

* Spring Boot를 처음 시작하는 개발자
* 프론트엔드에서 백엔드로 전향하는 개발자
* SI 프로젝트(Spring Boot) 투입 예정인 개발자
* 테스트 코드를 제대로 배우고 싶은 개발자

⸻

📚 학습 순서

Chapter01
JUnit5
↓
Chapter02
AssertJ
↓
Chapter03
Mockito
↓
Chapter04
Repository Test(H2)
↓
Chapter05
Controller Test(MockMvc)
↓
Chapter06
Integration Test(SpringBootTest)
↓
Chapter07
Hexagonal Architecture
↓
Chapter08
Real Project

⸻

📂 Repository 구조

spring-boot-test-guide
├── README.md
│
├── docs
│   ├── chapter01-junit5.md
│   ├── chapter02-assertj.md
│   ├── chapter03-mockito.md
│   ├── chapter04-repository-test.md
│   ├── chapter05-controller-test.md
│   ├── chapter06-integration-test.md
│   ├── chapter07-hexagonal.md
│   └── chapter08-real-project.md
│
├── sample-project
│
├── images
│
├── diagrams
│
└── LICENSE

⸻

💻 Sample Project

Sample Project는 실제 Spring Boot 프로젝트 구조를 기반으로 작성합니다.

sample-project
src
├── main
│
│   ├── domain
│   ├── application
│   ├── adapter
│   ├── common
│   └── config
│
└── test

Hexagonal Architecture를 기반으로 구현하며 모든 계층의 테스트를 포함합니다.

⸻

🛠 기술 스택

Category	Stack
Language	Java 21
Framework	Spring Boot 3.x
Build	Gradle
Database	H2
ORM	Spring Data JPA
Test	JUnit5
Assertion	AssertJ
Mock	Mockito
MVC Test	MockMvc
Integration Test	SpringBootTest

⸻

📖 문서 구성

각 Chapter는 아래 형식을 유지합니다.

* 학습 목표
* 개념 설명
* 왜 사용하는가?
* 실무 사용 사례
* 좋은 코드
* 나쁜 코드
* 실습 예제
* 실행 방법
* Jenkins 실행
* 코드 리뷰 포인트
* 면접 질문
* Summary

⸻

🚀 Sample Project 기능

* 회원가입
* 로그인
* 상품 조회
* 상품 등록
* 주문
* 주문 조회
* 예외 처리
* Validation
* 테스트 코드

⸻

📈 진행 상황

* Chapter01 - JUnit5
* Chapter02 - AssertJ
* Chapter03 - Mockito
* Chapter04 - Repository Test
* Chapter05 - Controller Test
* Chapter06 - Integration Test
* Chapter07 - Hexagonal Architecture
* Chapter08 - Real Project

⸻

📌 학습 방법

추천 순서는 다음과 같습니다.

1. Chapter 문서를 읽는다.
2. Sample Project 코드를 확인한다.
3. 직접 테스트를 실행한다.
4. 코드를 수정하며 테스트가 어떻게 실패하는지 확인한다.
5. 다시 테스트를 통과시킨다.

⸻

🎯 최종 목표

이 Repository의 목표는 단순한 문법 정리가 아닙니다.

실제 Spring Boot 프로젝트에서 사용하는 테스트 작성법과
실무에서 유지보수 가능한 테스트 코드를 익히는 것이 목적입니다.

모든 Chapter를 완료하면 Spring Boot 프로젝트의 테스트 코드를
직접 작성하고 리뷰할 수 있는 수준을 목표로 합니다.
