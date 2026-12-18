# Open Agentic Web Challenge

Team PLJ는 온라인에 퍼진 사진의 삭제를 요청할 때 피해자와 플랫폼의 AI 에이전트가 어떻게 협력할 수 있는지 실험합니다.

[팀 위키](https://github.com/TeamPLJ/team/wiki) · [공모전 저장소](https://github.com/TeamPLJ/open-agentic-web-challenge) · [팀 보드](https://github.com/orgs/TeamPLJ/projects/1)

**서비스 설계**　[전체 구조도와 서비스 흐름](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4-%EC%9C%A0%ED%98%95%EB%B3%84-%ED%86%B5%ED%95%A9-%EC%A0%91%EC%88%98%EC%99%80-%EC%97%90%EC%9D%B4%EC%A0%84%ED%8A%B8-%EC%8B%A4%ED%96%89-%EC%84%A4%EA%B3%84) · [담당별 작업 51개](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%86%B5%ED%95%A9-%EC%A0%91%EC%88%98-%EC%84%B8%EB%B6%80-%EB%AA%85%EC%84%B8) · [HTML 설계 브랜치](https://github.com/TeamPLJ/open-agentic-web-challenge/tree/sbleeedu1-ai/service-design/docs/service-design)

## 01. 프로젝트 소개와 기획

- [출품 제안서 v3 · 2026년 12월 4일](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B8%B0%ED%9A%8D-%EC%A0%95%EB%A6%AC)

## 02. 공모전 규격과 제출 요건

- [공모전 자료와 공식 원문](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B3%B5%EB%AA%A8%EC%A0%84-%EC%9E%90%EB%A3%8C)
- [진행 방식과 참가 범위](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B3%B5%EB%AA%A8%EC%A0%84-%EC%9D%B4%ED%95%B4%EC%A0%95%EB%A6%AC)
- [제출 요건과 운영진 답변](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B3%B5%EB%AA%A8%EC%A0%84-%EC%9A%94%EA%B1%B4%EC%A0%95%EB%A6%AC)
- [공식 최소 규격과 점검 항목 7개](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B3%B5%EB%AA%A8%EC%A0%84-%EC%B5%9C%EC%86%8C%EA%B7%9C%EA%B2%A9)

## 03. 도메인과 정책 조사

- [디지털 장의사 업계의 서비스와 절차](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EB%94%94%EC%A7%80%ED%84%B8-%EC%9E%A5%EC%9D%98%EC%82%AC-%EC%97%85%EA%B3%84-%EC%A0%95%EB%A6%AC-%EB%B0%8F-%EB%B6%84%EC%84%9D)
- [플랫폼별 삭제 요청 기준](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%8C%EB%9E%AB%ED%8F%BC%EB%B3%84-%EC%82%AD%EC%A0%9C-%EC%9A%94%EC%B2%AD-%EA%B8%B0%EC%A4%80)
- [삭제 신청 양식과 개인정보 처리 동의서 초안](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%8C%EB%9E%AB%ED%8F%BC%EB%B3%84-%EC%82%AD%EC%A0%9C-%EC%9A%94%EC%B2%AD-%EA%B8%B0%EC%A4%80-%EC%9B%90%EB%B3%B8%EC%9D%84-%ED%86%A0%EB%8C%80%EB%A1%9C-%ED%95%84%EC%9A%94%ED%95%9C-%EC%96%91%EC%8B%9D-%EB%B0%8F-%EA%B0%9C%EC%9D%B8%EC%A0%95%EB%B3%B4-%EC%B2%98%EB%A6%AC-%EB%8F%99%EC%9D%98%EC%84%9C-%EC%A0%95%EB%A6%AC)
- [플랫폼의 얼굴 인식 기반 사칭·딥페이크 대응 사례](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%8C%EB%9E%AB%ED%8F%BC%EC%9D%98-%EC%96%BC%EA%B5%B4-%EC%9D%B8%EC%8B%9D-%EA%B8%B0%EB%B0%98-%EC%82%AC%EC%B9%AD%C2%B7%EB%94%A5%ED%8E%98%EC%9D%B4%ED%81%AC-%EB%8C%80%EC%9D%91-%EC%82%AC%EB%A1%80)

## 04. 시스템 구조와 에이전트 설계

- [전체 구조도](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4-%EC%9C%A0%ED%98%95%EB%B3%84-%ED%86%B5%ED%95%A9-%EC%A0%91%EC%88%98%EC%99%80-%EC%97%90%EC%9D%B4%EC%A0%84%ED%8A%B8-%EC%8B%A4%ED%96%89-%EC%84%A4%EA%B3%84#architecture) · [서비스 흐름](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4-%EC%9C%A0%ED%98%95%EB%B3%84-%ED%86%B5%ED%95%A9-%EC%A0%91%EC%88%98%EC%99%80-%EC%97%90%EC%9D%B4%EC%A0%84%ED%8A%B8-%EC%8B%A4%ED%96%89-%EC%84%A4%EA%B3%84#service) · [담당자 간 인계](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4-%EC%9C%A0%ED%98%95%EB%B3%84-%ED%86%B5%ED%95%A9-%EC%A0%91%EC%88%98%EC%99%80-%EC%97%90%EC%9D%B4%EC%A0%84%ED%8A%B8-%EC%8B%A4%ED%96%89-%EC%84%A4%EA%B3%84#handoff) · [실행 순서](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4-%EC%9C%A0%ED%98%95%EB%B3%84-%ED%86%B5%ED%95%A9-%EC%A0%91%EC%88%98%EC%99%80-%EC%97%90%EC%9D%B4%EC%A0%84%ED%8A%B8-%EC%8B%A4%ED%96%89-%EC%84%A4%EA%B3%84#workflow)
- [피해자와 플랫폼 에이전트의 업무 흐름 · 12월 10일 조사](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EC%97%90%EC%9D%B4%EC%A0%84%ED%8A%B8-%EB%84%A4%ED%8A%B8%EC%9B%8C%ED%81%AC-%EC%9B%8C%ED%81%AC%ED%94%8C%EB%A1%9C%EC%9A%B0)
- [에이전트 간 통신 규격(JSON)과 예제 시연](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B3%B5%EB%AA%A8%EC%A0%84-%EA%B3%B5%EC%8B%9D-%EB%AC%B8%EC%84%9C%EC%9D%98-%EC%97%90%EC%9D%B4%EC%A0%84%ED%8A%B8-%EA%B0%84-%ED%86%B5%EC%8B%A0-%EA%B7%9C%EA%B2%A9%28JSON%29-%EB%B6%84%EC%84%9D-%EB%B0%8F-%EC%98%88%EC%A0%9C-%EC%8B%9C%EC%97%B0-%EC%A0%95%EB%A6%AC)

## 05. 얼굴 인식과 이미지 분석

- [얼굴 비식별화 및 Image‐to‐Text 오픈소스 분석](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EC%96%BC%EA%B5%B4-%EB%B9%84%EC%8B%9D%EB%B3%84%ED%99%94-%EB%B0%8F-Image%E2%80%90to%E2%80%90Text-%EC%98%A4%ED%94%88%EC%86%8C%EC%8A%A4-%EB%B6%84%EC%84%9D)
- [사용자가 올릴 필수·선택 데이터](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EC%9D%B4%EB%AF%B8%EC%A7%80-%EC%9D%B8%EC%8B%9D%EC%9D%84-%EC%9C%84%ED%95%B4-%EC%82%AC%EC%9A%A9%EC%9E%90%EA%B0%80-%EC%97%85%EB%A1%9C%EB%93%9C%ED%95%B4%EC%95%BC-%ED%95%98%EB%8A%94-%ED%95%84%EC%88%98%E2%88%95%EC%84%A0%ED%83%9D-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EC%A1%B0%EC%82%AC)
- [대조할 이미지 선택과 신분증 처리](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EC%9D%B4%EB%AF%B8%EC%A7%80-%EA%B3%A8%EB%9D%BC-%EB%B0%9B%EA%B8%B0-%ED%81%B0-%ED%8B%80-%EC%A1%B0%EC%82%AC)
- [기획서 02 · 특징값과 지문 추출 기술 조사](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%5B%EA%B8%B0%ED%9A%8D%EC%84%9C%5D-02-%ED%8A%B9%EC%A7%95%EA%B0%92%C2%B7%EC%A7%80%EB%AC%B8-%EC%B6%94%EC%B6%9C-%EA%B8%B0%EC%88%A0-%EC%A1%B0%EC%82%AC)
- [얼굴 임베딩 테스트용 공통 데이터셋](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EC%96%BC%EA%B5%B4-%EC%9E%84%EB%B2%A0%EB%94%A9-%ED%85%8C%EC%8A%A4%ED%8A%B8%EC%9A%A9-%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%85%8B)

## 06. 기술 검증과 시연

같은 사진으로 진행한 세 사람의 실험입니다. 각 발표는 당시의 제안과 측정 결과를 담고 있습니다.

- [박준 · 얼굴 식별값과 지문 추출 발표](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EC%96%BC%EA%B5%B4-%EC%8B%9D%EB%B3%84%EA%B0%92%C2%B7%EC%A7%80%EB%AC%B8-%EC%B6%94%EC%B6%9C-%EB%B0%9C%ED%91%9C)
- [이성빈 · 얼굴 임베딩으로 옆얼굴 찾기와 합성 흔적 검사](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EC%96%BC%EA%B5%B4-%EC%9E%84%EB%B2%A0%EB%94%A9%EC%9C%BC%EB%A1%9C-%EC%98%86%EC%96%BC%EA%B5%B4-%EC%B0%BE%EA%B8%B0%EC%99%80-%ED%95%A9%EC%84%B1-%ED%9D%94%EC%A0%81-%EA%B2%80%EC%82%AC)
- [정승희 · 얼굴 임베딩 교차검증 시연](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EC%96%BC%EA%B5%B4-%EC%9E%84%EB%B2%A0%EB%94%A9-%EA%B5%90%EC%B0%A8%EA%B2%80%EC%A6%9D-%EC%8B%9C%EC%97%B0)

## 07. 개발 명세와 역할 분담

[통합 접수 세부 명세](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%86%B5%ED%95%A9-%EC%A0%91%EC%88%98-%EC%84%B8%EB%B6%80-%EB%AA%85%EC%84%B8) · [AI 구현 자료](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%86%B5%ED%95%A9-%EC%A0%91%EC%88%98-%EC%84%B8%EB%B6%80-%EB%AA%85%EC%84%B8#ai)

- [박준 · 접수와 계획, 질문과 승인, 사건 관리](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4%EC%9E%90-%EB%8D%B0%EC%8A%A4%ED%81%AC-%EC%9E%91%EC%97%85)
- [이성빈 · 두 플랫폼 에이전트, 신고 양식, MCP와 가상 사이트](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B0%80%EC%83%81-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-MCP-%EC%9E%91%EC%97%85)
- [정승희 · 공통 LLM 라우터, 도구 호출과 복구, 사진 대조](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EB%B8%8C%EB%9D%BC%EC%9A%B0%EC%A0%80-%EB%9F%B0%ED%83%80%EC%9E%84%EA%B3%BC-%ED%86%B5%ED%95%A9-%EC%BD%94%EC%96%B4-%EC%9E%91%EC%97%85)
- [팀 · 통합 시험, 규격 확인, 제출과 시연](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%86%B5%ED%95%A9-%EC%8B%9C%ED%97%98%EA%B3%BC-%EA%B3%B5%EB%AA%A8%EC%A0%84-%EC%A0%9C%EC%B6%9C)

**HTML 공유본**　[브랜치에서 보기](https://github.com/TeamPLJ/open-agentic-web-challenge/tree/sbleeedu1-ai/service-design/docs/service-design) · [ZIP 받기](https://github.com/TeamPLJ/open-agentic-web-challenge/archive/refs/heads/sbleeedu1-ai/service-design.zip) 후 `docs/service-design/index.html` 열기

## 08. 제출과 최종 결과

[심사 환경 점검](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4-%EC%9C%A0%ED%98%95%EB%B3%84-%ED%86%B5%ED%95%A9-%EC%A0%91%EC%88%98%EC%99%80-%EC%97%90%EC%9D%B4%EC%A0%84%ED%8A%B8-%EC%8B%A4%ED%96%89-%EC%84%A4%EA%B3%84#check)과 [통합 시험·규격 확인·제출](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%86%B5%ED%95%A9-%EC%8B%9C%ED%97%98%EA%B3%BC-%EA%B3%B5%EB%AA%A8%EC%A0%84-%EC%A0%9C%EC%B6%9C)을 참고하세요. 제출 내역과 심사 결과는 확정되면 이곳에 기록합니다.
