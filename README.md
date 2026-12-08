# Techlab4_Week12_Team8 — 파티클 시스템과 UE5식 에디터

> 크래프톤 정글 게임테크랩 4기 · 12주차 (2026-11-12 ~ 2026-11-19) · 8팀
> 11주차 Hitori 엔진을 가져와서 시작했습니다 (`Import Week11 Hitori engine`).

## 개요

이미터와 모듈을 조합하는 **파티클 시스템**과 그 전용 에디터를 만들었습니다.
동시에 레벨 에디터의 레이아웃·뷰포트·아웃라이너·콘텐츠 브라우저를 UE5 모습으로 바꾸고, 렌더러의 뷰 구조를 언리얼처럼 정리했습니다.

## 팀

`SeokwonPark`(박석원), `이재용(JaeyongLEE)`, `Sangyun Jeong`, `김현준`

## 주요 기능

- 파티클 에셋(`UParticleSystem`), 이미터, 모듈, 저장·불러오기
- 스프라이트·리본·빔·메시 이미터, 메시 이미터 GPU 인스턴싱
- 동적 버텍스 버퍼, 정렬, PSO(블렌드·깊이)
- 충돌 모듈과 파티클 이벤트 매니저
- 파티클 에디터, UE5식 레벨 에디터
- PDB 소스 인덱싱, 미니덤프

## 내가 맡은 부분

- **파티클 런타임**: `ParticleSystemComponent` 인터페이스, 렌더 데이터, `ParticleSystemSceneProxy`, 동적 VB, 정렬, 스프라이트 셰이더, PSO
- **이미터**: 리본·빔 이미터
- **파티클 에디터·에셋**: 파티클 에디터, 에셋 만들기·열기, 저장·불러오기, Stat 오버레이
- **UE5식 에디터**: 레벨 에디터 레이아웃·상태 표시줄, 뷰포트 레이아웃(직교 6방향), 툴바와 Transform 도구, 아웃라이너·디테일·선택 모드, 콘텐츠 브라우저, 아이콘과 테마
- **렌더러 리팩터링**: `FViewport`, `FSceneViewFamily`, 쇼 플래그·뷰 모드 분리, 패스 추가 함수를 패스별로 분리

## 구조

```mermaid
classDiagram
    UParticleSystem o-- UParticleEmitter
    UParticleEmitter o-- UParticleLODLevel
    UParticleLODLevel o-- UParticleModule
    UParticleModule <|-- UParticleModuleLifetime
    UParticleModule <|-- UParticleModuleColorOverLife
    UParticleModule <|-- UParticleModuleCollision
    UParticleSystemComponent --> UParticleSystem
    UParticleSystemComponent --> FParticleEmitterInstance
    FParticleSystemSceneProxy ..> FParticleEmitterInstance : 동적 데이터
```

```mermaid
flowchart LR
    VP[FViewport] --> VF["FSceneViewFamily<br/>ShowFlags · ViewMode"]
    VF --> SR[Scene Renderer]
    SR --> Core["Core Passes"]
    SR --> VPass["Viewport Passes"]
    SR --> PT["Particle Pass<br/>정렬 · PSO"]
```

## 빌드 및 실행

1. 서브모듈을 받습니다: `git submodule update --init --recursive`
2. `SlnGenerator.bat`으로 `Hitori.slnx`를 생성합니다.
3. Visual Studio 2022에서 `x64`로 빌드하고 에디터에서 `Hitori.hproject`를 엽니다.

## 저장소 이력

이전: [Week11](https://github.com/Seokwon-Park/Techlab4_Week11_Team1) · 다음: [Week13](https://github.com/Seokwon-Park/Techlab4_Week13_Team8)
