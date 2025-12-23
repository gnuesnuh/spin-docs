# Spin – Product & Development Docs

Spin 서비스의 기획 · 개발 · 운영을 위한 공식 문서 저장소입니다.  
본 저장소의 모든 문서는 **Markdown(.md)** 형식으로 관리되며,  
**사람과 AI 모두가 이해할 수 있는 구조**를 목표로 합니다.

---

## 1. 문서 관리 원칙

### 1.1 Single Source of Truth
- 본 저장소(`spin-docs`)가 Spin 서비스의 **유일한 공식 문서 기준**입니다.
- 기획, 개발, 운영, 데이터 논의는 반드시 본 문서를 기준으로 합니다.

### 1.2 Markdown First
- 모든 문서는 `.md` 파일로 작성합니다.
- 특정 툴(Notion 등)에 종속되지 않는 것을 원칙으로 합니다.
- AI 분석/요약/확장을 전제로 문서를 작성합니다.

### 1.3 Local-first + GitHub
- 로컬에서 Obsidian으로 작성합니다.
- GitHub는 버전 관리 및 동기화 용도로 사용합니다.
- 문서는 코드처럼 관리합니다.

---

## 2. 문서 구조

spin-docs/  
├─ README.md # 문서 시스템 안내 (본 파일)  
├─ 01_PRD/ # 제품 요구사항 문서  
│ └─ PRD.md  
├─ 02_Vision/ # 비전 & 포지셔닝  
├─ 03_Journey/ # 유저 여정  
├─ 04_Features/ # 기능별 상세 스펙  
├─ 05_Data/ # 데이터/스코어링/모델  
├─ 06_Tech/ # 기술 아키텍처/API/DB  
├─ 07_Operations/ # 컨시어지/운영/정책  
└─ 99_Archive/ # 폐기/보관 문서


---

## 3. 문서 작성 규칙

### 3.1 파일 네이밍
- 영문 + Snake_case 사용
- 예: `AI_Decision_Card.md`, `Vehicle_Compare.md`

### 3.2 문서 헤더 필수 항목
모든 주요 문서는 아래 헤더를 포함합니다.

```md
---
title: 문서 제목
type: PRD | Feature Spec | Data | Tech | Ops
status: Draft | In Progress | Final
owner: 작성자
last_updated: YYYY-MM-DD
---

```
## 4. 문서 연결 규칙 (중요)

- 문서 간 연결은 Obsidian Wiki Link를 사용합니다.
    
    - 예: `[[PRD]]`, `[[AI_Decision_Card]]`
        
- 상위 문서 → 하위 문서 방향으로 연결합니다.
    
- 모든 문서는 **PRD.md로부터 파생**됩니다.
    

---

## 5. 핵심 기준 문서

- ▶️ **[[01_PRD/PRD.md]]**  
    Spin 서비스의 모든 기획·개발의 기준점
    

---

## 6. 변경 이력 관리

- 모든 변경 사항은 Git commit으로 기록합니다.
    
- 커밋 메시지 규칙(권장):
    
    - `init:` 초기 설정
        
    - `docs:` 문서 내용 수정
        
    - `feat:` 신규 문서 추가
        
    - `refactor:` 구조/링크 변경
        

---

## 7. 목표

이 문서 시스템의 목표는 다음과 같습니다.

- Spin 서비스를 **누구나 이해할 수 있게 설명할 수 있다**
    
- AI에게 문서를 넘겨도 **기능/의도/제약을 정확히 해석할 수 있다**
    
- 개발·운영·확장이 쉬운 **지식 그래프**를 만든다