<a id="readme-top"></a>

<div align="center">

<img src="docs/images/logo.png" width="320" alt="Q-Flow 로고" />

### 마스크팩 제조공정 모니터링

**가상 제조공정의 생산 진행과 품질 상태를 LOT 단위로 추적하고,<br />검사와 조치 결과에 따라 다음 공정의 진행을 제어하는 웹 시스템입니다.**

![기간](https://img.shields.io/badge/기간-2026.09.15~10.15-0F172A?style=flat-square)
![인원](https://img.shields.io/badge/인원-4명-2563EB?style=flat-square)
![역할](https://img.shields.io/badge/역할-팀장-1D4ED8?style=flat-square)

![Java](https://img.shields.io/badge/Java_17-007396?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot_4.1-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![JPA](https://img.shields.io/badge/Spring_Data_JPA-59666C?style=flat-square&logo=hibernate&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![React](https://img.shields.io/badge/React_19-61DAFB?style=flat-square&logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?style=flat-square&logo=chartdotjs&logoColor=white)

</div>

<br />

<details>
<summary><b>📌 목차</b></summary>
<br />

1. [프로젝트 소개](#-프로젝트-소개)
2. [화면](#-화면)
3. [주요 기능](#-주요-기능)
4. [서비스 아키텍처](#-서비스-아키텍처)
5. [담당 구현 사례](#-담당-구현-사례)
6. [기술 스택](#-기술-스택)
7. [저장소 구성](#-저장소-구성)
8. [실행 방법](#%EF%B8%8F-실행-방법)

</details>

## 📋 프로젝트 소개

| 항목 | 내용 |
| --- | --- |
| 주제 | 마스크팩 제조공정 기반 가상 공정 모니터링 및 생산 관리 |
| 기간 | 2026.09.15 ~ 2026.10.15 |
| 팀 구성 | 4명 |
| 내 역할 | 팀장 · 공정 흐름 구현 · 품질 판정 및 폐기 기준 정리 |

> [!NOTE]
> **배경** 제조 과정에서 이상이 발견되면, 관리자는 어떤 LOT와 공정에서 문제가 발생했는지 확인하고 조치 결과에 따라 다음 공정의 진행 여부를 결정해야 합니다. Q-Flow는 실제 설비 없이도 이 흐름을 검토할 수 있도록 가상 측정값을 생성하고 생산·공정·품질 데이터를 연결했습니다.

**담당 범위** 팀장으로 구현 우선순위와 진행 상황을 조율했습니다. 백엔드에서는 공정의 시작·종료·재개 흐름을 구현하고, 측정값 판정과 알람·검사 결과를 공정 전환에 반영했습니다. 벌크 검사 불합격과 최종 포장 불합격 제품의 폐기 기준도 정리했습니다.

<p align="right"><a href="#readme-top">⬆️ 맨 위로</a></p>

## 📸 화면

<p align="center">
  <img src="docs/images/dashboard.png" width="100%" alt="최신 LOT 대시보드" />
  <br /><sub><b>대시보드</b> 최신 LOT의 양품 생산량, 불량 건수, 이상 발생 이력과 15분 간격 생산·품질 추이</sub>
</p>

<p align="center">
  <img src="docs/images/process-monitoring.png" width="100%" alt="공정 모니터링" />
  <br /><sub><b>공정 모니터링</b> 원료 칭량 → 가열/혼합 → 냉각 → 벌크 검사 → 최종 포장 검사의 단계별 상태와 시작·종료 시각</sub>
</p>

<table>
<tr>
<td width="26%" align="center"><img src="docs/images/anomaly-popup.png" width="240" alt="공정 이상 감지 팝업" /><br /><sub><b>공정 이상 감지 알림</b><br />측정값이 기준을 벗어나면 팝업으로 알리고, 담당 관리자가 사원번호로 확인</sub></td>
<td width="74%" align="center"><img src="docs/images/alarm-management.png" width="100%" alt="알람 조치 관리" /><br /><sub><b>알람 조치 관리</b> 발생 기간, 조치 상태, LOT, 공정, 이상 유형으로 알람을 찾고 확인·조치 상태를 관리</sub></td>
</tr>
</table>

| 생산 관리 · LOT 상세 | 품질 관리 · 벌크 검사 상세 |
|:---:|:---:|
| <img src="docs/images/production-detail.png" width="100%" alt="생산 관리 LOT 상세" /> | <img src="docs/images/quality-detail.png" width="100%" alt="벌크 품질검사 상세" /> |
| LOT별 목표·실제 조제량, 양품·불량 수량, 사용 탱크, 데이터 출처 | pH, 점도, 비중, 외관, 미세기포 측정값과 종합 검사 결과 |

<p align="right"><a href="#readme-top">⬆️ 맨 위로</a></p>

## ✨ 주요 기능

| 기능 | 설명 |
| --- | --- |
| 📊 LOT별 공정 모니터링 | 원료 칭량 → 가열·혼합 → 냉각 → 벌크 검사 → 최종 포장 검사의 진행 상태를 조회합니다. |
| 🏭 생산 및 품질 관리 | LOT별 생산 내역과 품질 검사 결과를 확인하고, 대시보드에서 생산·품질 추이를 봅니다. |
| 🚨 측정값 판정과 이상 알림 | 공정별 활성 규칙으로 측정값을 정상·주의·심각으로 분류합니다. 화면은 알림 목록을 5초 주기로 조회합니다. |
| 🧪 가상 공정 시뮬레이션 | 가상 측정 데이터를 생성해 REST API로 저장을 요청하고, 공정 응답에 따라 실행을 이어갑니다. |

<p align="right"><a href="#readme-top">⬆️ 맨 위로</a></p>

## 🧱 서비스 아키텍처

```mermaid
flowchart LR
    Manager["공정 관리자"]
    UI["React / Vite<br/>공정 모니터링 · 대시보드"]
    API["Spring MVC Controller<br/>제조 REST API"]
    Logic["Spring Service<br/>측정값 판정 · 공정 상태 전환"]
    Repo["Spring Data JPA<br/>Repository"]
    DB[("MySQL<br/>LOT · 공정 실행 · 검사 · 이상 이력")]
    Sim["Spring Boot 내 시뮬레이션 모듈<br/>스케줄러 · 가상 데이터 생성"]

    Manager --> UI
    UI -->|"Axios 요청 · 알림 5초 주기 조회"| API
    API -->|"조회·처리 결과 응답"| UI
    Sim -->|"RestClient로 측정값 전송 · 공정 종료 및 재개 요청"| API
    API --> Logic
    Logic --> Repo
    Repo --> DB
```

- **화면에서 조회·조치** 관리자 요청을 Controller가 받고, Service가 상태와 권한을 확인한 후 결과를 응답합니다.
- **가상 데이터로 공정 실행** 백엔드 내부의 생성기가 측정값을 API로 전송합니다. 공정 종료·재개 응답을 읽어 다음 실행을 이어가거나 대기합니다.
- **LOT 중심으로 이력 연결** LOT 아래 공정 실행을 두고, 실행 단위로 측정값·검사 결과·이상 이력을 연결합니다.

<p align="right"><a href="#readme-top">⬆️ 맨 위로</a></p>

## 🔧 담당 구현 사례

### 1. 측정값 판정

공정과 측정 항목에 맞는 활성 규칙을 조회한 뒤 공통 함수에서 심각 범위 이탈을 먼저 검사합니다. 심각 범위 안에서 주의 범위를 벗어나면 **주의**, 두 범위 안에 있으면 **정상**으로 판정합니다. 경계값은 범위 안에 포함합니다.

```mermaid
flowchart LR
    M[측정값] --> R{심각 범위<br/>안인가?}
    R -->|아니오| C[심각]
    R -->|예| W{주의 범위<br/>안인가?}
    W -->|아니오| A[주의]
    W -->|예| N[정상]
```

### 2. 벌크 검사 이후 공정 진행

현재 공정의 **종료**와 다음 공정의 **시작**을 분리했습니다. 벌크 검사 종료 후 알람 처리가 끝나고 검사 조건이 충족되면 최종 포장 검사를 시작합니다. 조건이 남아 있으면 공정 전환을 보류하고, 조치 후 `resume`에서 다시 확인합니다.

### 3. 중복 완료 요청 처리

트랜잭션 안에서 LOT와 공정 실행 기록을 순서대로 잠근 뒤 현재 상태를 확인합니다.

| 요청 상황 | 코드 기준 처리 결과 |
| --- | --- |
| 진행 중인 실행에 최초 `finish` 요청 | 현재 실행을 완료하고, 진행 조건을 충족하면 다음 실행을 생성합니다. |
| 이미 완료된 실행에 `finish` 재요청 | `409 Conflict`를 반환합니다. |
| 다음 실행이 이미 생성된 상태에서 `resume` 요청 | 기존 다음 실행 정보를 반환합니다. |

<p align="right"><a href="#readme-top">⬆️ 맨 위로</a></p>

## 🧰 기술 스택

| 구분 | 기술 | 적용 범위 |
| --- | --- | --- |
| 프런트엔드 | JavaScript, React 19, Vite, React Router | 대시보드와 공정·품질 관리 화면, 화면 전환 |
| API 통신·시각화 | Axios, Chart.js, react-chartjs-2 | REST API 호출, 생산·품질 추이 시각화 |
| 백엔드 | Java 17, Spring Boot 4.1, Spring MVC, Gradle | REST API, 공정 상태 전환과 품질 판정 |
| 데이터 저장 | Spring Data JPA, MySQL | LOT, 공정 실행, 측정값, 검사 결과, 이상 이력 저장 |
| 가상 데이터 생성 | Spring 스케줄링, RestClient | 측정 데이터 생성 주기 관리와 제조 API 호출 |

<p align="right"><a href="#readme-top">⬆️ 맨 위로</a></p>

## 📁 저장소 구성

| 경로 | 내용 |
| --- | --- |
| [`Q_FLOW Back/`](Q_FLOW%20Back/) | Spring Boot 백엔드 (Controller, Service, JPA Entity·Repository, 시뮬레이션 모듈) |
| [`q_flow_front/`](q_flow_front/) | React·Vite 프런트엔드 (대시보드, 공정·생산·품질·알람 화면) |
| [`mask_datas/`](mask_datas/) | 마스킹한 공정 샘플 데이터(CSV)와 SQL |
| [`docs/images/`](docs/images/) | README 로고와 화면 캡처 |

<p align="right"><a href="#readme-top">⬆️ 맨 위로</a></p>

## ▶️ 실행 방법

**준비물**: JDK 17, Node.js, MySQL

```bash
# 1. 백엔드 (8080) — localhost:3306의 maskpack 데이터베이스에 연결
cd "Q_FLOW Back"
./gradlew bootRun

# 2. 프런트엔드 (새 터미널에서 저장소 루트 기준)
cd q_flow_front
npm install
npm run dev
```

DB 접속 정보는 [`application.properties`](Q_FLOW%20Back/src/main/resources/application.properties)에서 바꿉니다.

<p align="right"><a href="#readme-top">⬆️ 맨 위로</a></p>
