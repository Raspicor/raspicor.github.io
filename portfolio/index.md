---
layout: portfolio
title: 김용범 | Engineering Portfolio
description: 김용범 Software Engineer 포트폴리오 — Flutter · C#/.NET · Infrastructure
---

<article id="intro" markdown="1">

ENGINEERING PORTFOLIO / 2026
{: .eyebrow}

# 김용범<br>Software Engineer

Flutter · C#/.NET · Infrastructure
{: .lead}

Mobile · Backend · Infrastructure \| Architecture · Reliability
{: .muted}

Flutter 기반 모바일 애플리케이션부터 백엔드 API, 중계 인프라까지 설계·개발·배포·운영합니다. 복잡한 시스템의 변경 지점을 줄이고, 구현 차이를 격리하며, 테스트 가능한 구조와 재현 가능한 검증을 통해 운영 안정성을 확보하는 데 집중합니다.

- **7 → 1**Flutter 앱 모듈 통합
- **1,022건**DB 독립 테스트
- **재배포 없이**중계 서버 신규 서비스 연결
- **300회 / 0회**스테이징 반복 서명 / 크래시
{: .stats}

SELECTED PROJECTS
{: .eyebrow}

1. [전자동의서 모바일 서비스](#p1)
2. [병원 통합 WAS — 환자 포털 · 비대면 진료 · 공통 파일 API](#p2)
3. [클라우드 공통 중계 서버](#p3)
4. [HeartMEDIA 건강 관리 앱](#p4)
{: .projects}

### 서비스 환경과 담당 범위

공통 중계 서버와 병원 통합 WAS는 직렬로 연결된 구성 요소가 아니라 각각의 환경을 담당하는 독립적인 서버입니다.

- 클라우드 서비스
- 공통 중계 서버
- Kubernetes 업무망
{: .flow}

- 폐쇄망 서비스
- 병원 통합 WAS
- HIS REST API / DB
{: .flow}

</article>

<article id="p1" markdown="1">

PROJECT / 01
{: .eyebrow}

## 전자동의서 서비스

Mobile Architecture · Native Integration · Backend Reliability
{: .tags}

병원별 전자동의서 작성·서명 및 HIS 연동 서비스

**역할:** 주 개발 (2024.05~) → 2026.03부터 재구축 주도 (모바일 2인) → 이후 기술 지원. 별도로 HTML 캡처 서버 안정화 담당.

### 대표 성과

| Flutter 앱 모듈 | 지원 병원 시스템 | 운영 규모 |
|---|---|---|
| 7 → 1 | 3종 | 고유 병원·서비스 19개 |

- 병원별 앱 모듈 7개
- 단일 코드베이스
- 병원 × 환경 Flavor
{: .flow}

- 공통 화면 / 상태 관리
- UseCase 인터페이스
- DI로 시스템별 구현 선택
- Repository / API
{: .flow}

### 모바일 아키텍처 재구축

**문제:** 재구축 직전 앱 디렉터리 파일 1,452개 중 93%가 다른 모듈과 바이트 단위로 동일했으며, 병원별 복제 구조로 공통 변경을 반복해야 했습니다.

- **단일 코드베이스:** 병원별 앱 모듈 7개를 병원 × 환경 Flavor 구조로 통합.
- **이기종 HIS 추상화:** 시스템별 앱 분리나 전역 조건 분기 대신 인터페이스와 DI를 선택해 API·업무 로직·데이터 모델 차이를 격리.
- **모델 및 WebView 연동:** Sealed 도메인 모델과 exhaustive switch, Mapper로 데이터 차이를 관리하고 JavaScript 연동 인터페이스 및 비동기 결과 처리 공통화.
- **아키텍처 유지 장치:** 2인 개발 체제에서 통합한 모듈의 구조가 다시 분산되지 않도록 계층별 규칙을 문서화하고 주요 규칙을 커밋 전 수동 실행 검사 스크립트로 검증.

### 설계 대안과 선택

| 구조 | 장점 | 구조적 비용 |
|---|---|---|
| 병원별 앱 모듈 분리 | 개별 앱의 독립성 | 공통 변경 반복 및 코드 중복 |
| 전역 조건 분기 | 공통 코드 내에서 차이 처리 | 시스템별 분기가 여러 계층으로 확산될 수 있음 |
| 인터페이스 + DI (선택) | 시스템별 구현 차이 격리 | 인터페이스 및 의존성 구성 관리 필요 |

Flavor는 병원과 환경별 앱 구성을 담당하고, 인터페이스와 DI는 HIS별 업무 구현 차이를 격리하는 구조로 구분했습니다. Sealed 모델과 exhaustive switch는 모델별 처리 경로를 명시적으로 관리하는 데 활용했습니다.

### Native 연동 및 서비스 운영

- **MDM Plugin:** Android 전용 MDM SDK를 Flutter Plugin으로 구현하고 타 서비스에서도 재사용 가능한 독립 패키지로 구성.
- **안정성 개선:** 인증·토큰 갱신·세션 관리, Overlay 해제 누락 및 이미지 메모리 관리 개선.
- **마이그레이션:** Native Android 서비스 2개의 Flutter 전환 및 기존 Native 운영 종료.
- **운영 및 이관:** Native Android·iOS 및 Flutter 유지보수·배포, Android 개발 환경 및 인증·프로세스 복원 오류 개선, 후임 개발자 온보딩 및 기술 지원.

| 항목 | 결과 |
|---|---|
| 릴리스 버전 변경 파일 | 7 → 1 |
| 개선 아키텍처 운영 적용 | 4개 병원 |
| Crash-free sessions (최근 90일, 클라우드 운영 앱 3개 개별 측정) | 99.82~100% |

### 기술 사례 — Android WebView 크래시 해결

**통제 실험 9/10회 → 0/11회 · 개선 후 서명 300회 크래시 0회 · Chromium 담당자 원인 확인**

기존 Native Android 전자동의서 앱에서 반복되는 WebView 렌더러 비정상 종료를 분석하고 앱 코드·외부 SDK·실행 환경의 영향을 분리했습니다.

#### 원인 분석과 해결 과정

1. **장애 범위 분리:** 네이티브 크래시 로그를 분석하고 앱 코드, 외부 SDK, 실행 환경을 원인 후보로 구분했습니다. 여러 해결 대안을 비교하며 단순 증상 완화와 발생 조건 확인을 구분했습니다.
2. **통제 실험:** 동일 APK·기기·WebView 버전을 유지하고 앱의 32비트·64비트 실행 환경을 비교해 크래시 발생 조건을 특정했습니다. 비교 조건에서 발생 횟수가 9/10회에서 0/11회로 달라졌습니다.
3. **앱 측 해결:** 통제 실험에서 확인한 발생 조건을 피하도록 인증서 SDK를 교체하고 Native Android 앱을 64비트 실행 환경으로 전환했으며, 기존 소프트웨어 렌더링 우회책을 제거했습니다. Chromium 자체 수정 없이 앱 측에서 대응했습니다.
4. **회귀 검증:** adb·uiautomator 기반 반복 서명 및 저장 테스트를 수행하고 기존 버전에서의 업데이트 경로를 확인했습니다. 단일 재현 성공에 그치지 않고 반복 동작을 검증했습니다.
5. **외부 검증:** Chromium 프로젝트에 크래시 로그와 분석 자료를 제출했습니다. 담당자가 크래시 스택을 심볼화하여 기존 결함과 동일한 원인임을 확인했으며, 기존 이슈의 중복으로 분류했습니다(2026.12.03).

| 검증 항목 | 결과 |
|---|---|
| 통제 실험 | 크래시 9/10회 → 0/11회 |
| 서명 반복 테스트 (staging) | 300회 크래시 0회 |
| 저장 테스트 (staging) | 10건 크래시 0회 |
| 운영 브랜치 반영 | 2026.11.30 |
| 외부 검증 | Chromium 담당자의 크래시 스택 심볼화 분석으로 동일 원인 확인 및 중복 처리 |

운영 규모: 2026.12.03 기준, 일부 기존 앱 병행 운영. Crash-free sessions는 최근 90일 개별 측정값. WebView 결과는 스테이징 검증 기준. 기여 범위: 장애 분석, 앱 측 대응, 검증 및 외부 제보. 외부 이슈의 공개 제한에 따라 이슈 번호 및 상세 분석 자료는 미기재. Chromium 자체 패치 개발 제외.
{: .note}

**백엔드 운영 개선:** HTML 캡처 서버의 Chrome 실행 환경 고정, 동시 실행 제한·타임아웃 및 폐쇄망 배포 자동화.

**기술:** Flutter · Dart · Riverpod · GetIt · Freezed · Flutter Plugin · MethodChannel · Kotlin · Android · iOS · WebView · JavaScript · Firebase · C#/.NET · Chrome

</article>

<article id="p2" markdown="1">

PROJECT / 02
{: .eyebrow}

## 병원 통합 WAS

Backend Architecture · Data Integrity · Testability
{: .tags}

폐쇄망 서비스와 병원 HIS REST API·DB를 연결하는 의료 서비스 공통 API 플랫폼

**역할:** 백엔드 2인 개발 · 데이터 접근 구조 설계·마이그레이션 및 공통 기능 개발

### 대표 성과

| 정적 DB 호출 지점 | DB 독립 테스트 | CI 체크아웃 전송량 |
|---|---|---|
| 65 → 1 | 1,022건 / 3초 이내 | 96.7% 감소 |

- 업무 서비스
- 공통 기반 서비스
- Oracle 실행기 / REST 연동
{: .flow}

### 데이터 접근 구조 재설계 (2026.10–11)

**문제:** 정적 Oracle 호출과 분산된 실행 정책으로 실제 DB 없이 업무 로직을 검증하기 어려웠으며, REST/DB 이중 구현의 파라미터 불일치 위험이 존재했습니다.

- **실행 정책 통합:** 인스턴스 기반 실행기로 전환하고 타임아웃·세션·트랜잭션·재시도·예외 처리 정책을 공통화.
- **REST/DB 중복 제거:** 공통 파라미터 블록과 설정 기반 경로 선택 구조로 구현체 중복 및 변경 불일치 위험 감소.
- **테스트 가능성 확보:** 업무 서비스의 조회·저장 헬퍼를 대체하는 스파이 테스트 구조 및 프로시저 계약 테스트 구축.
- **데이터 정합성 개선:** 위치 바인딩에서 이름 바인딩으로 전환하며 날짜 형식, 분할 투여량 타입, 입원일 매핑 누락 등 기존 데이터 결함 개선.

### 개선 전후 구조

Before
{: .flow-label}

- 업무 서비스
- 정적 Oracle 호출
- Oracle DB
{: .flow}

After
{: .flow-label}

- 업무 서비스
- 공통 기반 서비스
- Oracle 실행기 / REST
{: .flow}

테스트 경계: 업무 서비스의 조회·저장 헬퍼를 스파이로 대체. 계약·실행기·재시도 테스트는 별도 검증. 실제 HIS 연동 검증은 별도 수행.
{: .note}

| 구조 개선 지표 | 결과 |
|---|---|
| 적용 범위 | 3개 병원 · 6개 업무 영역 |
| 정적 공개 메서드 | 16 → 0 |
| 연결 생성 코드 파일 | 17 → 3 |
| 데이터 접근 계층 코드 | 2,230 → 1,183 LOC |
| 계약·실행기·재시도 테스트 | 376건 / 0.7초 |

### 공통 플랫폼 및 운영 개선

| 영역 | 주요 구현 |
|---|---|
| 푸시 알림 | FCM 직접 발송·Relay 설정 기반 선택, 1개 병원 내 2개 앱 설정 |
| 파일 API | 공통 업로드 API, 3개 병원 적용 |
| 파일서버 통합 | 업로드·다운로드 공통 솔루션, 다운로드 스트리밍으로 파일 전체 메모리 적재 방지, ConfigMap 기반 허용 확장자 관리, GUID 파일명 및 지정 디렉터리 내 경로 제한 |
| SSRF 방어 | HTML 처리 과정에서 `file://` 읽기 및 내부망 요청 제한 |
| 인증 | 외부 포털 인증 설계 및 실제 라우트 인증 메타데이터 회귀 테스트 |
| 인프라 | .NET 8 → 10 업그레이드, Kubernetes 배포 관리 |
| CI | 얕은 클론·원격 태그 기반 버전 채번 등 적용, 479MB → 15.7MB |

LOC 감소에는 일부 기반 서비스로 이동한 코드가 포함됩니다. 실행기 통합 설계·정책 분리·마이그레이션을 담당하고 동료의 트랜잭션 및 바인딩·재시도 개선을 통합했습니다.
{: .note}

### 환자 포털(마이베스트케어) HIS 연동 API (2026.11~)

병원 통합 WAS의 업무 서비스로 환자 포털과 HIS 간 데이터 및 문서 연동 기능을 개발했습니다.

- **HIS 연동:** 진료·처방·수납 관련 연동 항목 매핑 및 입원일, 투여량, 수납일 등 데이터 결함 개선.
- **문서 생성:** HTML 템플릿에 의료 데이터를 매핑하여 진료비 영수증·세부내역서·처방전을 PDF로 생성하고 제공.
- **서비스 인증:** 공개망과 폐쇄망 간 연동을 위한 API Key 기반 인증 구조 설계 및 HMAC 방식과 비교.
- **공통 처리:** 여러 계열 서비스의 요청 처리 진입점을 공통 디스패처로 통합하고, 환자 포털 코드 구조를 기존 KBC 솔루션의 구조에 맞춰 정비.

**비대면 진료 및 알림:** 영상 진료방 생성·참여자 푸시 발송, 그룹 영상 진료 및 알림함 API 개발.

**기술:** C#/.NET · Oracle · ODP.NET · Dapper · NUnit · FCM · Kubernetes · Jenkins

</article>

<article id="p3" markdown="1">

PROJECT / 03
{: .eyebrow}

## 클라우드 공통 중계 서버

Infrastructure · Reliability · Service Ownership
{: .tags}

클라우드 모바일 앱과 Kubernetes 클라우드 업무망의 대상 서버를 연결하는 독립 중계 인프라

**역할:** 단독 설계·개발·운영 (2025.11~)

### 대표 성과

| 일일 요청 규모 | 신규 서비스 연결 | 서비스 연동 범위 |
|---|---|---|
| 일 약 10만 건 요청 | 중계 서버 재배포 없이 연결 | 모바일 앱 3개 · 업무 서버 5종 |

- 모바일 앱 3개
- 공통 중계 서버
- Kubernetes 대상 서버 5종
{: .flow}

### 설계 목표와 핵심 엔지니어링

앱별 접속 경로와 대상 서버 선택을 중계 계층으로 통합했습니다. 신규 서비스 연결을 중계 서버 재배포와 분리하고, 요청 전달뿐 아니라 장애 추적과 배포 안정성까지 중계 인프라의 책임으로 다뤘습니다.

- **동적 라우팅:** 앱별 접속 경로를 통합하고 서비스 조회 기반 대상 서버 선택 및 폴백 구현.
- **스트리밍 및 장애 추적:** 요청·응답 본문 스트리밍, Request ID의 로그 및 연동 구간 전파, 서비스 조회 타임아웃 60초 → 5초 조정.
- **배포 안정성:** 환경 설정 검증, 스테이징 검증, 운영 서버 순차 배포 및 직전 이미지 기반 수동 롤백 체계 구축.
- **보안 대응:** NGINX 보안 권고 영향 분석, 초기 완화 및 후속 패치 적용.

동적 라우팅은 신규 연결에 따른 배포 의존성을 줄이는 대신 서비스 조회 경로의 실패 처리와 타임아웃 관리가 중요해지는 구조입니다.

### 검증 및 운영

| 항목 | 결과 |
|---|---|
| 연동 범위 | 앱 3개 · 대상 서버 5종 |
| 스트리밍 | 15MB × 20건 동시 업로드 무결성 확인 (Mock E2E) |
| 보안 대응 | 공개 후 9시간 이내 스테이징 초기 조치, 2026.12.02 운영 패치 반영 |

Mock E2E 결과는 해당 조건의 전송 무결성 검증입니다.
{: .note}

**기술:** OpenResty · Lua · Linux · Docker · Shell Script

</article>

<article id="p4" markdown="1">

PROJECT / 04
{: .eyebrow}

## HeartMEDIA 건강 관리 앱

Greenfield Architecture · Native SDK Integration · Knowledge Transfer
{: .tags}

Samsung Health·Apple Health 데이터 연동 기반 모바일 건강 관리 앱

**역할:** 초기 단독 설계·개발 (2025.07~) → 2인 개발 (2025.10~) → 기술 조언 (2026.06~)

### 대표 성과

| Native SDK 연동 | 기능 확장 | 배포 |
|---|---|---|
| Samsung Health SDK Flutter Plugin 연동 구현 | 후임 개발자 Handler 약 65개 추가 | Android·iOS 빌드 및 스토어 업로드 자동화 |

- Presentation
- Mediator
- Application Handler
- Domain / Health Module
{: .flow}

- 공통 Dart 인터페이스
- Android / iOS Plugin
- Samsung Health SDK / HealthKit
{: .flow}

### 신규 설계와 핵심 엔지니어링

건강 관리 앱은 홈 화면 진입 시 건강 데이터 접근 권한 확인과 데이터 동기화 등 여러 업무 처리가 반복됩니다. 화면 계층이 개별 업무 객체에 직접 의존하는 구조를 줄이기 위해 Mediator와 Command/Query Handler를 적용했습니다.

- **패키지 구성:** 사내 Flutter 앱의 5개 패키지(app·presentation·domain·data·resource) 컨벤션을 유지하면서 요구사항에 맞춰 2개 패키지를 추가해 7개로 구성하고, 이후 Melos로 멀티 패키지 관리 환경 구축.
  - **health_module:** 기획 단계의 필수 요구사항인 Samsung Health·HealthKit 연동의 기술적 리스크를 먼저 검증하고 플랫폼별 구현을 분리.
  - **application:** Mediator 기반 Command·Handler로 기능 간 직접 의존성 감소.
- **외부 SDK 도입:** Samsung Health SDK의 서비스 적용을 위한 파트너십 체결 과정 주도 및 기술 요구사항 대응.
- **Flutter Plugin 재구성:** 기존 오픈소스 건강 데이터 플러그인의 Native 연동 구조를 분석하고 Android 조회 구현을 Samsung Health SDK 기반으로 교체해 Flutter에서 활용할 수 있도록 구현.
- **플랫폼별 구현 격리:** Android Samsung Health SDK와 iOS HealthKit의 권한·데이터 조회 차이를 공통 Dart 인터페이스 뒤로 격리.
- **공통 기능:** JWT 인증, Riverpod 상태 관리, 전역 오류 처리, Firebase Analytics·FCM 연동.
- **배포 및 기술 이관:** Fastlane 기반 빌드·스토어 업로드 자동화, 배포 가이드 작성 및 후임 개발 지원.

### 설계 경계와 트레이드오프

Mediator는 화면 계층과 업무 처리 객체 사이의 직접적인 의존성을 줄이고, Handler는 기능별 처리 진입점을 제공합니다. 반면 단순 기능에도 파일 수와 간접 호출이 증가하며 패키지 간 의존성 관리 비용이 발생합니다.

기존 팀의 개발 컨벤션과 후속 개발자의 학습 비용을 고려해 GetIt으로 서비스 의존성을, Riverpod으로 UI 상태를 관리했습니다.

### 확장 및 기술 이관

전체 Handler 약 86개 중 후임 개발자가 약 65개를 기존 구조에 맞춰 추가했습니다. 초기 설계와 배포 체계를 후임 개발자가 이어받아 2026.09 정식 출시했습니다.

백그라운드 동기화는 후임 개발자가 구현했으며 구조 및 수정 방향 검토에 참여했습니다.
{: .note}

**기술:** Flutter · Dart · Riverpod · GetIt · Melos · Mediator · Retrofit · Kotlin · Flutter Plugin · Samsung Health SDK · HealthKit · Firebase · Fastlane

</article>
