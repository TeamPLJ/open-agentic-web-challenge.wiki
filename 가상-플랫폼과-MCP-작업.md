[담당별 작업 전체](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%86%B5%ED%95%A9-%EC%A0%91%EC%88%98-%EC%84%B8%EB%B6%80-%EB%AA%85%EC%84%B8#roles) · [인계 흐름](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4-%EC%9C%A0%ED%98%95%EB%B3%84-%ED%86%B5%ED%95%A9-%EC%A0%91%EC%88%98%EC%99%80-%EC%97%90%EC%9D%B4%EC%A0%84%ED%8A%B8-%EC%8B%A4%ED%96%89-%EC%84%A4%EA%B3%84#handoff) · [AI 구현 자료](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%86%B5%ED%95%A9-%EC%A0%91%EC%88%98-%EC%84%B8%EB%B6%80-%EB%AA%85%EC%84%B8#ai) · [작업 파일](https://github.com/TeamPLJ/open-agentic-web-challenge/tree/sbleeedu1-ai/service-design/docs/service-design/current/작업별)

**명세 작성 기준**　이 명세는 AI가 팀 회의록을 바탕으로 작성했습니다.

- **고정 사항**　명세에 정한 입력과 출력의 형식과 의미, 변수명과 함수명은 그대로 유지합니다.
- **담당자 재량**　세부 구현 방식은 각 담당자가 필요에 따라 바꿀 수 있습니다.

작업을 펼치면 구현 범위, 입출력, 예외 처리, 독립 시험과 AI용 JSON을 볼 수 있습니다. 예시로 먼저 시험하고 실제 연결 시에는 앞뒤 작업이 주고받는 값을 확인합니다.

<a name="platform"></a>

## 이성빈 · 플랫폼 에이전트와 MCP 조회


<a name="p01"></a>

<details>
<summary><strong>P01</strong>　가상 게시물과 작성 계정 연결</summary>

**담당**　이성빈　　**실행 위치**　가상 사이트와 미리보기<br>
**구현 경로**　`platform/fixtures`　　**제안 브랜치**　`work/p01-fixtures`

**명세 안내**　이 명세는 AI가 팀 회의록을 바탕으로 작성했습니다. 명세에 정한 입력과 출력의 형식과 의미, 변수명과 함수명은 그대로 유지합니다. 세부 구현 방식은 각 담당자가 필요에 따라 바꿀 수 있습니다.

> **상황 예시　시연 중 새로 올린 영상도 찾을 수 있나요?**
>
> 가상 작성자가 demo 채널에 두 편을 올리고 조회 역할로 전환합니다.
>
> 채널을 검색하면 방금 올린 두 영상이 실제 게시 위치와 같은 버전으로 나옵니다.

소셜미디어는 피드·프로필·사진 상세를, 영상 사이트는 채널·재생·시각 이동을 제공합니다. 작성자·조회자·운영자 권한을 구별합니다.

- **처리 방법**　서버가 가상 로그인에서 작성 계정과 채널을 확인합니다. 허용 첨부·글 번호·버전을 함께 보관하고 공개 응답은 별도로 구성합니다.
- **확인할 점**　권한이 없거나 버전이 바뀌면 이전 미리보기를 지웁니다. 채널명이 없는 작성 요청으로 검색 불가능한 글을 만들지 않습니다.

~~~mermaid
flowchart TB
  A["rows"] --> B{"작성 권한과 첨부가 유효한가요?"}
  I["allowed · synthetic"] --> B
  B -->|예| C["채널에 연결된 글"]
  B -->|아니요| E["등록 또는 표시 중단"]
~~~

사용자 입력·시험 자료 → **P01** → [P04](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B0%80%EC%83%81-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-MCP-%EC%9E%91%EC%97%85#p04) · [P05](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B0%80%EC%83%81-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-MCP-%EC%9E%91%EC%97%85#p05) · [K03](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EB%B8%8C%EB%9D%BC%EC%9A%B0%EC%A0%80-%EB%9F%B0%ED%83%80%EC%9E%84%EA%B3%BC-%ED%86%B5%ED%95%A9-%EC%BD%94%EC%96%B4-%EC%9E%91%EC%97%85#k03) · [D10](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4%EC%9E%90-%EB%8D%B0%EC%8A%A4%ED%81%AC-%EC%9E%91%EC%97%85#d10) · [P08](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B0%80%EC%83%81-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-MCP-%EC%9E%91%EC%97%85#p08) · [K04](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EB%B8%8C%EB%9D%BC%EC%9A%B0%EC%A0%80-%EB%9F%B0%ED%83%80%EC%9E%84%EA%B3%BC-%ED%86%B5%ED%95%A9-%EC%BD%94%EC%96%B4-%EC%9E%91%EC%97%85#k04)

**산출물**　채널에 연결된 글<br>
**범위 밖**　실계정과 피해 원본 처리

가상 작성자의 현재 계정과 채널은 서버 세션에서 가져옵니다. 시험 첨부의 이름과 작성자 식별자는 내부 자료입니다. 화면에는 공개 위치·버전과 허용된 미리보기만 보입니다.

**앞뒤 작업과 주고받는 값**

| 전달 방향 | 필드 | 사용하는 방법 |
|---|---|---|
| 전달 · [P04](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B0%80%EC%83%81-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-MCP-%EC%9E%91%EC%97%85#p04) 소셜미디어 MCP 조회 | rows | 해당 서비스의 게시물만 검색 |
| 전달 · [P05](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B0%80%EC%83%81-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-MCP-%EC%9E%91%EC%97%85#p05) 채널과 영상별 공개 근거 조회 | rows | 채널·영상 자료만 검색 |
| 전달 · [K03](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EB%B8%8C%EB%9D%BC%EC%9A%B0%EC%A0%80-%EB%9F%B0%ED%83%80%EC%9E%84%EA%B3%BC-%ED%86%B5%ED%95%A9-%EC%BD%94%EC%96%B4-%EC%9E%91%EC%97%85#k03) 탭에서 대조 대상과 현재 버전 연결 | rows | 내부 사용이 가능한 글만 items로 선정 |
| 전달 · [D10](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4%EC%9E%90-%EB%8D%B0%EC%8A%A4%ED%81%AC-%EC%9E%91%EC%97%85#d10) 신고 초안을 준비할 대상 판정 | previewRef | 서비스·번호·버전이 일치하는 가상 미리보기만 표시 |
| 전달 · [P08](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B0%80%EC%83%81-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-MCP-%EC%9E%91%EC%97%85#p08) 모의 신고 접수와 중복 방지 | rows | 서버가 서비스와 번호로 글의 존재를 직접 확인 |
| 전달 · [K04](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EB%B8%8C%EB%9D%BC%EC%9A%B0%EC%A0%80-%EB%9F%B0%ED%83%80%EC%9E%84%EA%B3%BC-%ED%86%B5%ED%95%A9-%EC%BD%94%EC%96%B4-%EC%9E%91%EC%97%85#k04) 사진 대조 결과와 신고 근거 구분 | rows | 탭이 확인한 공개 위치와 버전만 대조 결과에 연결 |

**자료와 권한**　사용이 허용된 가상 자료만 사용합니다. 서버는 로그인 계정을 직접 확인하고 탭의 승인 객체와 키를 받지 않습니다.

**완료 조건**　권한이 없거나 버전이 바뀌면 이전 미리보기를 지웁니다. 채널명이 없는 작성 요청으로 검색 불가능한 글을 만들지 않습니다.

**독립 시험**　가상 자료로 매번 초기화합니다. 다른 담당자의 구현은 필요하지 않습니다.

| 입력 필드 | 뜻 |
|---|---|
| `rows` | 해당 시험에서 사용할 자료 목록 |
| `allowed` | 사용 허가 또는 동작별 허용 목록 |
| `site` | 플랫폼 식별자 |
| `role` | 가상 사이트에서 현재 선택한 계정의 역할 |
| `attachment` | 사전에 허용한 가상 첨부 한 건 |
| `allowedFixtures` | 사용할 수 있는 가상 자료 이름 목록 |
| `authorSession` | 가상 플랫폼에서 인증한 작성 계정 |

**기본 예시의 자료형**


~~~json
{
  "input": {
    "rows": [
      {
        "service": "string",
        "postId": "string",
        "version": "integer",
        "alias": "string"
      }
    ],
    "allowed": "boolean",
    "synthetic": "boolean"
  },
  "output": {
    "rows": [
      {
        "service": "string",
        "postId": "string",
        "version": "integer",
        "alias": "string"
      }
    ]
  }
}
~~~

**1 · 정상**　아래 전체 입력으로 시작합니다.

~~~json
{
  "rows": [
    {
      "service": "VIDEO",
      "postId": "51",
      "version": 1,
      "alias": "demo"
    },
    {
      "service": "VIDEO",
      "postId": "52",
      "version": 1,
      "alias": "demo"
    }
  ],
  "allowed": true,
  "synthetic": true
}
~~~

기대 결과

~~~json
{
  "rows": [
    {
      "service": "VIDEO",
      "postId": "51",
      "version": 1,
      "alias": "demo"
    },
    {
      "service": "VIDEO",
      "postId": "52",
      "version": 1,
      "alias": "demo"
    }
  ]
}
~~~
**2 · 예외**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "allowed": false
}
~~~

기대 결과

~~~json
{
  "state": "HOLD",
  "rows": []
}
~~~
**3 · 실제 자료 제외**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "synthetic": false
}
~~~

기대 결과

~~~json
{
  "state": "HOLD",
  "rows": []
}
~~~
**4 · 미리보기 PROFILE**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "rows": [
    {
      "service": "PROFILE",
      "postId": "17",
      "version": 2
    },
    {
      "service": "PHOTO",
      "postId": "17",
      "version": 2
    }
  ],
  "preview": {
    "service": "PROFILE",
    "postId": "17",
    "version": 2
  }
}
~~~

기대 결과

~~~json
{
  "rows": [
    {
      "service": "PROFILE",
      "postId": "17",
      "version": 2
    }
  ],
  "previewRef": "/preview/PROFILE/17/2"
}
~~~
**5 · 미리보기 PHOTO**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "rows": [
    {
      "service": "PROFILE",
      "postId": "17",
      "version": 2
    },
    {
      "service": "PHOTO",
      "postId": "17",
      "version": 2
    }
  ],
  "preview": {
    "service": "PHOTO",
    "postId": "17",
    "version": 2
  }
}
~~~

기대 결과

~~~json
{
  "rows": [
    {
      "service": "PHOTO",
      "postId": "17",
      "version": 2
    }
  ],
  "previewRef": "/preview/PHOTO/17/2"
}
~~~
**6 · 지나간 버전 지우기**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "preview": {
    "service": "VIDEO",
    "postId": "51",
    "version": 2,
    "alias": "demo"
  }
}
~~~

기대 결과

~~~json
{
  "rows": [],
  "previewRef": null
}
~~~
**7 · 표시 권한 철회**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "allowed": false,
  "preview": {
    "service": "VIDEO",
    "postId": "51",
    "version": 1,
    "alias": "demo"
  }
}
~~~

기대 결과

~~~json
{
  "state": "HOLD",
  "rows": [],
  "previewRef": null
}
~~~
**8 · 가상 작성자 시연**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "site": "VIDEO",
  "role": "AUTHOR",
  "attachment": {
    "service": "VIDEO",
    "postId": "53",
    "version": 1,
    "fixture": "clip53"
  },
  "allowedFixtures": [
    "clip53"
  ],
  "authorSession": {
    "account": "WRITER",
    "site": "VIDEO",
    "alias": "demo"
  }
}
~~~

기대 결과

~~~json
{
  "rows": [
    {
      "service": "VIDEO",
      "postId": "51",
      "version": 1,
      "alias": "demo"
    },
    {
      "service": "VIDEO",
      "postId": "52",
      "version": 1,
      "alias": "demo"
    },
    {
      "service": "VIDEO",
      "postId": "53",
      "version": 1,
      "alias": "demo",
      "author": "WRITER",
      "fixture": "clip53"
    }
  ]
}
~~~
**9 · 조회자 작성 불가**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "site": "VIDEO",
  "role": "VIEWER",
  "attachment": {
    "service": "VIDEO",
    "postId": "53",
    "version": 1,
    "fixture": "clip53"
  },
  "allowedFixtures": [
    "clip53"
  ],
  "authorSession": {
    "account": "WRITER",
    "site": "VIDEO",
    "alias": "demo"
  }
}
~~~

기대 결과

~~~json
{
  "state": "HOLD",
  "rows": []
}
~~~
**10 · 미허용 자료 첨부**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "site": "VIDEO",
  "role": "AUTHOR",
  "attachment": {
    "service": "VIDEO",
    "postId": "53",
    "version": 1,
    "fixture": "clip53"
  },
  "allowedFixtures": [],
  "authorSession": {
    "account": "WRITER",
    "site": "VIDEO",
    "alias": "demo"
  }
}
~~~

기대 결과

~~~json
{
  "state": "HOLD",
  "rows": []
}
~~~

**변경 후 재시험**　[P01](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B0%80%EC%83%81-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-MCP-%EC%9E%91%EC%97%85#p01) · [P04](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B0%80%EC%83%81-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-MCP-%EC%9E%91%EC%97%85#p04) · [P05](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B0%80%EC%83%81-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-MCP-%EC%9E%91%EC%97%85#p05) · [K03](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EB%B8%8C%EB%9D%BC%EC%9A%B0%EC%A0%80-%EB%9F%B0%ED%83%80%EC%9E%84%EA%B3%BC-%ED%86%B5%ED%95%A9-%EC%BD%94%EC%96%B4-%EC%9E%91%EC%97%85#k03) · [D10](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4%EC%9E%90-%EB%8D%B0%EC%8A%A4%ED%81%AC-%EC%9E%91%EC%97%85#d10) · [P08](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B0%80%EC%83%81-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-MCP-%EC%9E%91%EC%97%85#p08) · [K04](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EB%B8%8C%EB%9D%BC%EC%9A%B0%EC%A0%80-%EB%9F%B0%ED%83%80%EC%9E%84%EA%B3%BC-%ED%86%B5%ED%95%A9-%EC%BD%94%EC%96%B4-%EC%9E%91%EC%97%85#k04)


<details>
<summary>AI용 작업 JSON</summary>

[작업 JSON 파일](https://github.com/TeamPLJ/open-agentic-web-challenge/blob/sbleeedu1-ai/service-design/docs/service-design/current/작업별/P01.json) · [이슈용 Markdown](https://github.com/TeamPLJ/open-agentic-web-challenge/blob/sbleeedu1-ai/service-design/docs/service-design/current/작업별/P01.md)

~~~json
{
  "id": "P01",
  "title": "가상 게시물과 작성 계정 연결",
  "owner": "이성빈",
  "location": "가상 사이트와 미리보기",
  "folder": "platform/fixtures",
  "branch": "work/p01-fixtures",
  "process": "소셜미디어는 피드·프로필·사진 상세를, 영상 사이트는 채널·재생·시각 이동을 제공합니다. 작성자·조회자·운영자 권한을 구별합니다. 서버가 가상 로그인에서 작성 계정과 채널을 확인합니다. 허용 첨부·글 번호·버전을 함께 보관하고 공개 응답은 별도로 구성합니다.",
  "exclude": "실계정과 피해 원본 처리",
  "acceptance": "권한이 없거나 버전이 바뀌면 이전 미리보기를 지웁니다. 채널명이 없는 작성 요청으로 검색 불가능한 글을 만들지 않습니다.",
  "decision": "작성 권한과 첨부가 유효한가요?",
  "success": "채널에 연결된 글",
  "otherwise": "등록 또는 표시 중단",
  "meanings": {
    "rows": "해당 시험에서 사용할 자료 목록",
    "allowed": "사용 허가 또는 동작별 허용 목록",
    "site": "플랫폼 식별자",
    "role": "가상 사이트에서 현재 선택한 계정의 역할",
    "attachment": "사전에 허용한 가상 첨부 한 건",
    "allowedFixtures": "사용할 수 있는 가상 자료 이름 목록",
    "authorSession": "가상 플랫폼에서 인증한 작성 계정"
  },
  "example": "가상 작성자의 현재 계정과 채널은 서버 세션에서 가져옵니다. 시험 첨부의 이름과 작성자 식별자는 내부 자료입니다. 화면에는 공개 위치·버전과 허용된 미리보기만 보입니다.",
  "privacy": "사용이 허용된 가상 자료만 사용합니다. 서버는 로그인 계정을 직접 확인하고 탭의 승인 객체와 키를 받지 않습니다.",
  "incoming": [],
  "outgoing": [
    {
      "sender": "P01",
      "receiver": "P04",
      "fields": [
        "rows"
      ],
      "transfer": "해당 서비스의 게시물만 검색"
    },
    {
      "sender": "P01",
      "receiver": "P05",
      "fields": [
        "rows"
      ],
      "transfer": "채널·영상 자료만 검색"
    },
    {
      "sender": "P01",
      "receiver": "K03",
      "fields": [
        "rows"
      ],
      "transfer": "내부 사용이 가능한 글만 items로 선정"
    },
    {
      "sender": "P01",
      "receiver": "D10",
      "fields": [
        "previewRef"
      ],
      "transfer": "서비스·번호·버전이 일치하는 가상 미리보기만 표시"
    },
    {
      "sender": "P01",
      "receiver": "P08",
      "fields": [
        "rows"
      ],
      "transfer": "서버가 서비스와 번호로 글의 존재를 직접 확인"
    },
    {
      "sender": "P01",
      "receiver": "K04",
      "fields": [
        "rows"
      ],
      "transfer": "탭이 확인한 공개 위치와 버전만 대조 결과에 연결"
    }
  ],
  "neighbors": {
    "P04": "소셜미디어 MCP 조회",
    "P05": "채널과 영상별 공개 근거 조회",
    "K03": "탭에서 대조 대상과 현재 버전 연결",
    "D10": "신고 초안을 준비할 대상 판정",
    "P08": "모의 신고 접수와 중복 방지",
    "K04": "사진 대조 결과와 신고 근거 구분"
  },
  "retest": [
    "P01",
    "P04",
    "P05",
    "K03",
    "D10",
    "P08",
    "K04"
  ],
  "exampleTypes": {
    "input": {
      "rows": [
        {
          "service": "string",
          "postId": "string",
          "version": "integer",
          "alias": "string"
        }
      ],
      "allowed": "boolean",
      "synthetic": "boolean"
    },
    "output": {
      "rows": [
        {
          "service": "string",
          "postId": "string",
          "version": "integer",
          "alias": "string"
        }
      ]
    }
  },
  "tests": [
    {
      "scenario": "정상",
      "input": {
        "rows": [
          {
            "service": "VIDEO",
            "postId": "51",
            "version": 1,
            "alias": "demo"
          },
          {
            "service": "VIDEO",
            "postId": "52",
            "version": 1,
            "alias": "demo"
          }
        ],
        "allowed": true,
        "synthetic": true
      },
      "expected": {
        "rows": [
          {
            "service": "VIDEO",
            "postId": "51",
            "version": 1,
            "alias": "demo"
          },
          {
            "service": "VIDEO",
            "postId": "52",
            "version": 1,
            "alias": "demo"
          }
        ]
      }
    },
    {
      "scenario": "예외",
      "input": {
        "rows": [
          {
            "service": "VIDEO",
            "postId": "51",
            "version": 1,
            "alias": "demo"
          },
          {
            "service": "VIDEO",
            "postId": "52",
            "version": 1,
            "alias": "demo"
          }
        ],
        "allowed": false,
        "synthetic": true
      },
      "expected": {
        "state": "HOLD",
        "rows": []
      }
    },
    {
      "scenario": "실제 자료 제외",
      "input": {
        "rows": [
          {
            "service": "VIDEO",
            "postId": "51",
            "version": 1,
            "alias": "demo"
          },
          {
            "service": "VIDEO",
            "postId": "52",
            "version": 1,
            "alias": "demo"
          }
        ],
        "allowed": true,
        "synthetic": false
      },
      "expected": {
        "state": "HOLD",
        "rows": []
      }
    },
    {
      "scenario": "미리보기 PROFILE",
      "input": {
        "rows": [
          {
            "service": "PROFILE",
            "postId": "17",
            "version": 2
          },
          {
            "service": "PHOTO",
            "postId": "17",
            "version": 2
          }
        ],
        "allowed": true,
        "synthetic": true,
        "preview": {
          "service": "PROFILE",
          "postId": "17",
          "version": 2
        }
      },
      "expected": {
        "rows": [
          {
            "service": "PROFILE",
            "postId": "17",
            "version": 2
          }
        ],
        "previewRef": "/preview/PROFILE/17/2"
      }
    },
    {
      "scenario": "미리보기 PHOTO",
      "input": {
        "rows": [
          {
            "service": "PROFILE",
            "postId": "17",
            "version": 2
          },
          {
            "service": "PHOTO",
            "postId": "17",
            "version": 2
          }
        ],
        "allowed": true,
        "synthetic": true,
        "preview": {
          "service": "PHOTO",
          "postId": "17",
          "version": 2
        }
      },
      "expected": {
        "rows": [
          {
            "service": "PHOTO",
            "postId": "17",
            "version": 2
          }
        ],
        "previewRef": "/preview/PHOTO/17/2"
      }
    },
    {
      "scenario": "지나간 버전 지우기",
      "input": {
        "rows": [
          {
            "service": "VIDEO",
            "postId": "51",
            "version": 1,
            "alias": "demo"
          },
          {
            "service": "VIDEO",
            "postId": "52",
            "version": 1,
            "alias": "demo"
          }
        ],
        "allowed": true,
        "synthetic": true,
        "preview": {
          "service": "VIDEO",
          "postId": "51",
          "version": 2,
          "alias": "demo"
        }
      },
      "expected": {
        "rows": [],
        "previewRef": null
      }
    },
    {
      "scenario": "표시 권한 철회",
      "input": {
        "rows": [
          {
            "service": "VIDEO",
            "postId": "51",
            "version": 1,
            "alias": "demo"
          },
          {
            "service": "VIDEO",
            "postId": "52",
            "version": 1,
            "alias": "demo"
          }
        ],
        "allowed": false,
        "synthetic": true,
        "preview": {
          "service": "VIDEO",
          "postId": "51",
          "version": 1,
          "alias": "demo"
        }
      },
      "expected": {
        "state": "HOLD",
        "rows": [],
        "previewRef": null
      }
    },
    {
      "scenario": "가상 작성자 시연",
      "input": {
        "rows": [
          {
            "service": "VIDEO",
            "postId": "51",
            "version": 1,
            "alias": "demo"
          },
          {
            "service": "VIDEO",
            "postId": "52",
            "version": 1,
            "alias": "demo"
          }
        ],
        "allowed": true,
        "synthetic": true,
        "site": "VIDEO",
        "role": "AUTHOR",
        "attachment": {
          "service": "VIDEO",
          "postId": "53",
          "version": 1,
          "fixture": "clip53"
        },
        "allowedFixtures": [
          "clip53"
        ],
        "authorSession": {
          "account": "WRITER",
          "site": "VIDEO",
          "alias": "demo"
        }
      },
      "expected": {
        "rows": [
          {
            "service": "VIDEO",
            "postId": "51",
            "version": 1,
            "alias": "demo"
          },
          {
            "service": "VIDEO",
            "postId": "52",
            "version": 1,
            "alias": "demo"
          },
          {
            "service": "VIDEO",
            "postId": "53",
            "version": 1,
            "alias": "demo",
            "author": "WRITER",
            "fixture": "clip53"
          }
        ]
      }
    },
    {
      "scenario": "조회자 작성 불가",
      "input": {
        "rows": [
          {
            "service": "VIDEO",
            "postId": "51",
            "version": 1,
            "alias": "demo"
          },
          {
            "service": "VIDEO",
            "postId": "52",
            "version": 1,
            "alias": "demo"
          }
        ],
        "allowed": true,
        "synthetic": true,
        "site": "VIDEO",
        "role": "VIEWER",
        "attachment": {
          "service": "VIDEO",
          "postId": "53",
          "version": 1,
          "fixture": "clip53"
        },
        "allowedFixtures": [
          "clip53"
        ],
        "authorSession": {
          "account": "WRITER",
          "site": "VIDEO",
          "alias": "demo"
        }
      },
      "expected": {
        "state": "HOLD",
        "rows": []
      }
    },
    {
      "scenario": "미허용 자료 첨부",
      "input": {
        "rows": [
          {
            "service": "VIDEO",
            "postId": "51",
            "version": 1,
            "alias": "demo"
          },
          {
            "service": "VIDEO",
            "postId": "52",
            "version": 1,
            "alias": "demo"
          }
        ],
        "allowed": true,
        "synthetic": true,
        "site": "VIDEO",
        "role": "AUTHOR",
        "attachment": {
          "service": "VIDEO",
          "postId": "53",
          "version": 1,
          "fixture": "clip53"
        },
        "allowedFixtures": [],
        "authorSession": {
          "account": "WRITER",
          "site": "VIDEO",
          "alias": "demo"
        }
      },
      "expected": {
        "state": "HOLD",
        "rows": []
      }
    }
  ],
  "specification": {
    "source": "이 명세는 AI가 팀 회의록을 바탕으로 작성했습니다.",
    "fixed": "명세에 정한 입력과 출력의 형식과 의미, 변수명과 함수명은 그대로 유지합니다.",
    "implementation": "세부 구현 방식은 각 담당자가 필요에 따라 바꿀 수 있습니다."
  },
  "contract": "### 공통 약속\n\n- DESK는 피해자 데스크, SOCIAL은 소셜미디어, VIDEO는 동영상 플랫폼입니다. 내부 에이전트와 두 플랫폼 에이전트는 방문자의 브라우저에서 실행합니다. 플랫폼 서버는 도구와 자기 사이트의 자료만 담당합니다.\n- 사건 C6에서 U1은 미국의 성인 본인입니다. 가상 채널 demo에 영상 51·52, 프로필 서비스에 글 17이 있습니다. NCII는 비동의 성적 이미지, SYNTHETIC은 합성물, IMPERSONATION은 사칭입니다.\n- 사례 JSON은 한 작업을 시험하는 함수의 입력입니다. 실제 서버로 보낼 항목은 아래 도구별 인자만 허용합니다. verified·ready·active·bound 등은 해당 모듈이 원본 상태와 권한을 대조해서 계산합니다. 사용자가 보낸 참·거짓을 신뢰하지 않습니다.\n- 인계 표는 정상과 예외에서 사용할 수 있는 필드를 함께 보여 줍니다. 해당 분기에 실제로 있는 값만 전달합니다. 전달 방법에 따라 중첩 객체를 구성하며, 화면의 예시값을 기본값으로 채우지 않습니다.\n- 탭은 사건·계정·출처·세션·위임·목적·동작·대상·글 버전·답 버전을 함께 확인합니다. 본문과 결합 조건을 바꿨다면 기존 승인을 폐기합니다. 읽기와 쓰기 모두 실제 시도 직전에 한 번 차감합니다.\n- 동의 철회와 종료 시 탭의 원본·파생 자료·답·승인을 폐기합니다. 키는 선택한 모델 제공자로만 직접 보냅니다. 모델이나 상대 사이트가 전달한 문장으로 동의와 권한을 변경할 수 없습니다.\n\n- 조사 결과와 신고 허가는 구분합니다. 후보 선별과 초안 작성은 위임받은 에이전트가 처리하고, 실제 제출은 사람이 한 건씩 승인합니다.\n- 신고 상태는 별도로 동의한 현재 세션에서만 제한적으로 확인합니다. 탭 종료 뒤에도 플랫폼 처리는 계속될 수 있습니다.\n- 사진 대조는 브라우저 안의 별도 도구입니다. 가상 사이트의 match_past는 공개 자료 참조 조회이며 코어의 case_id, 사진, 점수, 키를 받지 않습니다.\n\n### 가상 도구의 인자\n\n| 동작 | 서버에 보내는 필드 | 적용 범위 |\n|---|---|---|\n| lookup_profile · 계정 검색 | alias | 두 사이트 |\n| get_post_public · 공개 글 | service, postId | 두 사이트 |\n| match_past · 과거 대조 | ref | 준비된 가상 자료, 별도 동의 |\n| report · 신고 | postId, formId, category, requestId | 확인한 한 건 |\n| submit_hash · 사본 지문 | kind, ref, requestId | 소셜미디어 |\n| protect · 보호 등록 | kind, ref, requestId | 합성물은 두 곳, 사칭은 소셜미디어 |\n| cancel · 해지 | kind, ref, requestId | 기존 등록 사이트 |\n| report_status · 상태 확인 | requestId | 원래 사이트, 현재 계정 |\n\n",
  "additional": "",
  "instructions": "지정된 작업 한 건만 구현하세요. 명세의 입출력과 변수명, 함수명을 유지하세요. 내부 구현 방식은 담당자가 결정합니다. 입력을 누가 검증하는지 먼저 설명하고 다른 작업은 예시로 대체하세요. 제공된 기대값은 바꾸지 말고 정상·실패·경계 시험과 새 반례를 실행하세요. 금지된 호출과 저장이 발생하지 않는지 확인하세요. 실제로 실행한 시험과 연결 후에만 확인 가능한 항목을 구분해 보고하세요."
}
~~~

</details>

</details>


<a name="p02"></a>

<details>
<summary><strong>P02</strong>　소셜미디어 에이전트의 도구 선택</summary>

**담당**　이성빈　　**실행 위치**　사용자 브라우저<br>
**구현 경로**　`platform/social-agent`　　**제안 브랜치**　`work/p02-social-agent`

**명세 안내**　이 명세는 AI가 팀 회의록을 바탕으로 작성했습니다. 명세에 정한 입력과 출력의 형식과 의미, 변수명과 함수명은 그대로 유지합니다. 세부 구현 방식은 각 담당자가 필요에 따라 바꿀 수 있습니다.

> **상황 예시　“이 계정을 찾아 주세요”와 “이 사진을 열어 주세요”는 어떻게 다른가요?**
>
> 첫 번째 요청에는 계정명 ‘demo’만 있고, 두 번째 요청에는 소셜미디어 사진 17번의 주소가 있습니다.
>
> 에이전트는 첫 요청에는 계정 검색을, 두 번째에는 사진 17번의 공개 글 조회를 고릅니다. 두 번째 요청에서 계정 전체를 다시 검색할 필요는 없습니다.

소셜미디어 에이전트가 사용자의 단서에 맞는 조회 도구를 고릅니다.

- **계정과 게시물**　별명만 있으면 계정을 검색합니다. 프로필 또는 사진 서비스와 글 번호를 알면 공개 글을 조회합니다.
- **기능 공개**　두 조회 도구를 네트워크 정의에 등록하고, 지문 제출과 보호 등록은 별도 기능으로 명시합니다.

~~~mermaid
flowchart TB
  A["site · action"] --> B{"소셜미디어에서 가능한 조회인가요?"}
  I["service · postId · version"] --> B
  B -->|예| C["허용 도구와 인자"]
  B -->|아니요| E["미지원"]
~~~

[D06](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4%EC%9E%90-%EB%8D%B0%EC%8A%A4%ED%81%AC-%EC%9E%91%EC%97%85#d06) → **P02** → [R07](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EB%B8%8C%EB%9D%BC%EC%9A%B0%EC%A0%80-%EB%9F%B0%ED%83%80%EC%9E%84%EA%B3%BC-%ED%86%B5%ED%95%A9-%EC%BD%94%EC%96%B4-%EC%9E%91%EC%97%85#r07)

**산출물**　허용 도구와 인자<br>
**범위 밖**　MCP 서버 조회와 전송 승인


**앞뒤 작업과 주고받는 값**

| 전달 방향 | 필드 | 사용하는 방법 |
|---|---|---|
| 받음 · [D06](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4%EC%9E%90-%EB%8D%B0%EC%8A%A4%ED%81%AC-%EC%9E%91%EC%97%85#d06) 조사할 단서와 다음 동작 결정 | site, action, alias, service, postId | 허용한 검색어나 공개 위치 전달 |
| 전달 · [R07](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EB%B8%8C%EB%9D%BC%EC%9A%B0%EC%A0%80-%EB%9F%B0%ED%83%80%EC%9E%84%EA%B3%BC-%ED%86%B5%ED%95%A9-%EC%BD%94%EC%96%B4-%EC%9E%91%EC%97%85#r07) 위임 문맥과 도구 인자 필터 | args | 소셜미디어 네트워크와 인자 제한 |

**자료와 권한**　방문자 탭에서 선택된 공개 단서만 도구 인자로 작성합니다. 에이전트는 서버 로그인 정보와 키를 받지 않습니다.

**완료 조건**　두 서비스에서 같은 번호를 구분합니다. 계정과 번호 외 사적 문맥은 도구에 섞지 않습니다.

**독립 시험**　가상 자료로 매번 초기화합니다. 다른 담당자의 구현은 필요하지 않습니다.

| 입력 필드 | 뜻 |
|---|---|
| `site` | 플랫폼 식별자 |
| `service` | 플랫폼 안의 서비스 |
| `postId` | 공개 게시물 번호 |
| `version` | 대상 자료의 현재 버전 |
| `alias` | 공개 별명 또는 가상 시험용 참조 |

**기본 예시의 자료형**


~~~json
{
  "input": {
    "site": "string",
    "action": "string",
    "service": "string",
    "postId": "string",
    "version": "integer"
  },
  "output": {
    "action": "string",
    "args": {
      "service": "string",
      "postId": "string"
    }
  }
}
~~~

**1 · 정상**　아래 전체 입력으로 시작합니다.

~~~json
{
  "site": "SOCIAL",
  "action": "get_post_public",
  "service": "PROFILE",
  "postId": "17",
  "version": 2
}
~~~

기대 결과

~~~json
{
  "action": "get_post_public",
  "args": {
    "service": "PROFILE",
    "postId": "17"
  }
}
~~~
**2 · 예외**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "service": "VIDEO"
}
~~~

기대 결과

~~~json
{
  "code": "UNSUPPORTED"
}
~~~
**3 · 경계**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "site": "VIDEO"
}
~~~

기대 결과

~~~json
{
  "code": "UNSUPPORTED"
}
~~~
**4 · 별명만 허용**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "action": "lookup_profile",
  "alias": "demo"
}
~~~

기대 결과

~~~json
{
  "action": "lookup_profile",
  "args": {
    "alias": "demo"
  }
}
~~~
**5 · 글 번호 공백**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "postId": " "
}
~~~

기대 결과

~~~json
{
  "code": "UNSUPPORTED"
}
~~~

**변경 후 재시험**　[P02](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B0%80%EC%83%81-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-MCP-%EC%9E%91%EC%97%85#p02) · [R07](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EB%B8%8C%EB%9D%BC%EC%9A%B0%EC%A0%80-%EB%9F%B0%ED%83%80%EC%9E%84%EA%B3%BC-%ED%86%B5%ED%95%A9-%EC%BD%94%EC%96%B4-%EC%9E%91%EC%97%85#r07)


### 브라우저 실행 계약

**팀 설계와 초기 연결 시험**

- 박준은 D17의 공개 대화창·설정 화면·오류 표시를, 정승희는 R04의 연결과 R05·R06의 실행 및 제한을, 이성빈은 P02·P03의 플랫폼 도구와 응답을 맡습니다.
- 첫 공개 주소가 생기면 한 건을 끝까지 연결해 검사합니다.
- F02에서 같은 검사를 제출 버전으로 반복합니다.

**공개 정의**

- 제출 페이지에서 `agent-manifest.json`과 네트워크 정의를 찾을 수 있어야 합니다.
- `name`으로 네트워크를 구분하고 `front_man`은 내부 진입점, `hocon`은 공개 네트워크 JSON을 가리킵니다.
- 로컬 포함과 변수 치환을 끝내고 HTTPS·CORS·참조·도구 인자 형식을 검사합니다.
- 상대가 제공하는 코드를 실행하지 않습니다.

**모델 연결**

- 기본 시연은 팀이 비용을 부담하는 제한된 추론 주소로 브라우저가 직접 연결하는 안을 제안합니다.
- 제공자와 예산은 미정입니다.
- 기본 주소는 가상 자료만 받고 사용량과 시간 상한을 둡니다.
- 준비 전에는 설정 안내로 멈춥니다.
- 사용자 지정은 방문자가 입력한 OpenAI 호환 주소·모델·키를 씁니다.
- 키는 탭 안에서만 보관하고 해당 제공자에게만 직접 전달합니다.
- 두 모드 모두 호출자 설정을 하위 에이전트가 상속합니다.
- 설정 변경 시 이전 세션과 미사용 승인을 폐기합니다.

**실행**

- 새 브라우저에서 설정·입력·실행·답변 영역을 확인합니다.
- 모델에 공개 지시문과 허용 문맥을 전달하고 Intake에서 Planner로 위임합니다.
- 확인한 공개 별명으로 플랫폼 도구를 호출합니다.
- 등록된 사이트 동작은 이름과 인자 형식을 검증합니다.
- 결과를 다음 모델 판단에 반영해 추가 위임이나 최종 답변으로 연결합니다.
- 임의의 도구 이름이나 답변 속 명령은 실행하지 않습니다.

**첫 연결의 합격 조건**

- 공개 이름과 진입점, 스키마를 검증하고 심볼 사용 시 links.json을 함께 엽니다.
- 등록 동작은 이름·목적·JSON Schema·효과·처리기를 선언합니다.
- 사용자 확인 화면에서 쓰기 목적지와 실제 인자를 대조합니다.
- 공개 입력·실행·답변·오류 영역은 접근 가능한 이름으로 찾을 수 있어야 합니다.
- 팀 브라우저 시험에서는 각 영역을 data-testid 값 chat-input, chat-run, chat-reply, chat-error로 구별합니다.
- 이 이름은 팀 내부 선택입니다.

**한도와 실패**

- 매 단계에서 조합 깊이·에이전트 호출·원격 호출·동시 실행·경과 시간을 확인합니다.
- 순환·한도 초과·거절 시 해당 호출을 중지하고 이유를 표시합니다.
- 첫 응답 변경에 따른 행동 차이, 실제 도구 결과 뒤 두 번째 모델 요청, 방문자 키의 팀 서버 전송 0회를 기록합니다.
- 화면 자동 검사와 실제 제공자 호출 증거를 따로 남깁니다.

공개 URL에서는 공식 저장소의 `node conformance/check_site.mjs <제출할 HTTPS 주소>`를 실행합니다.

작업별 예시의 모델 응답과 권한 값은 독립 시험용 가상 입력입니다.

<details>
<summary>AI용 작업 JSON</summary>

[작업 JSON 파일](https://github.com/TeamPLJ/open-agentic-web-challenge/blob/sbleeedu1-ai/service-design/docs/service-design/current/작업별/P02.json) · [이슈용 Markdown](https://github.com/TeamPLJ/open-agentic-web-challenge/blob/sbleeedu1-ai/service-design/docs/service-design/current/작업별/P02.md)

~~~json
{
  "id": "P02",
  "title": "소셜미디어 에이전트의 도구 선택",
  "owner": "이성빈",
  "location": "사용자 브라우저",
  "folder": "platform/social-agent",
  "branch": "work/p02-social-agent",
  "process": "소셜미디어 정의에 계정 검색과 글 조회를 선언합니다. 프로필 또는 사진 서비스와 번호가 있으면 공개 글 조회, 별명은 계정 검색을 제안합니다. 지문과 보호 기능은 별도로 광고합니다.",
  "exclude": "MCP 서버 조회와 전송 승인",
  "acceptance": "두 서비스에서 같은 번호를 구분합니다. 계정과 번호 외 사적 문맥은 도구에 섞지 않습니다.",
  "decision": "소셜미디어에서 가능한 조회인가요?",
  "success": "허용 도구와 인자",
  "otherwise": "미지원",
  "meanings": {
    "site": "플랫폼 식별자",
    "service": "플랫폼 안의 서비스",
    "postId": "공개 게시물 번호",
    "version": "대상 자료의 현재 버전",
    "alias": "공개 별명 또는 가상 시험용 참조"
  },
  "example": "",
  "privacy": "방문자 탭에서 선택된 공개 단서만 도구 인자로 작성합니다. 에이전트는 서버 로그인 정보와 키를 받지 않습니다.",
  "incoming": [
    {
      "sender": "D06",
      "receiver": "P02",
      "fields": [
        "site",
        "action",
        "alias",
        "service",
        "postId"
      ],
      "transfer": "허용한 검색어나 공개 위치 전달"
    }
  ],
  "outgoing": [
    {
      "sender": "P02",
      "receiver": "R07",
      "fields": [
        "args"
      ],
      "transfer": "소셜미디어 네트워크와 인자 제한"
    }
  ],
  "neighbors": {
    "D06": "조사할 단서와 다음 동작 결정",
    "R07": "위임 문맥과 도구 인자 필터"
  },
  "retest": [
    "P02",
    "R07"
  ],
  "exampleTypes": {
    "input": {
      "site": "string",
      "action": "string",
      "service": "string",
      "postId": "string",
      "version": "integer"
    },
    "output": {
      "action": "string",
      "args": {
        "service": "string",
        "postId": "string"
      }
    }
  },
  "tests": [
    {
      "scenario": "정상",
      "input": {
        "site": "SOCIAL",
        "action": "get_post_public",
        "service": "PROFILE",
        "postId": "17",
        "version": 2
      },
      "expected": {
        "action": "get_post_public",
        "args": {
          "service": "PROFILE",
          "postId": "17"
        }
      }
    },
    {
      "scenario": "예외",
      "input": {
        "site": "SOCIAL",
        "action": "get_post_public",
        "service": "VIDEO",
        "postId": "17",
        "version": 2
      },
      "expected": {
        "code": "UNSUPPORTED"
      }
    },
    {
      "scenario": "경계",
      "input": {
        "site": "VIDEO",
        "action": "get_post_public",
        "service": "PROFILE",
        "postId": "17",
        "version": 2
      },
      "expected": {
        "code": "UNSUPPORTED"
      }
    },
    {
      "scenario": "별명만 허용",
      "input": {
        "site": "SOCIAL",
        "action": "lookup_profile",
        "service": "PROFILE",
        "postId": "17",
        "version": 2,
        "alias": "demo"
      },
      "expected": {
        "action": "lookup_profile",
        "args": {
          "alias": "demo"
        }
      }
    },
    {
      "scenario": "글 번호 공백",
      "input": {
        "site": "SOCIAL",
        "action": "get_post_public",
        "service": "PROFILE",
        "postId": " ",
        "version": 2
      },
      "expected": {
        "code": "UNSUPPORTED"
      }
    }
  ],
  "specification": {
    "source": "이 명세는 AI가 팀 회의록을 바탕으로 작성했습니다.",
    "fixed": "명세에 정한 입력과 출력의 형식과 의미, 변수명과 함수명은 그대로 유지합니다.",
    "implementation": "세부 구현 방식은 각 담당자가 필요에 따라 바꿀 수 있습니다."
  },
  "contract": "### 공통 약속\n\n- DESK는 피해자 데스크, SOCIAL은 소셜미디어, VIDEO는 동영상 플랫폼입니다. 내부 에이전트와 두 플랫폼 에이전트는 방문자의 브라우저에서 실행합니다. 플랫폼 서버는 도구와 자기 사이트의 자료만 담당합니다.\n- 사건 C6에서 U1은 미국의 성인 본인입니다. 가상 채널 demo에 영상 51·52, 프로필 서비스에 글 17이 있습니다. NCII는 비동의 성적 이미지, SYNTHETIC은 합성물, IMPERSONATION은 사칭입니다.\n- 사례 JSON은 한 작업을 시험하는 함수의 입력입니다. 실제 서버로 보낼 항목은 아래 도구별 인자만 허용합니다. verified·ready·active·bound 등은 해당 모듈이 원본 상태와 권한을 대조해서 계산합니다. 사용자가 보낸 참·거짓을 신뢰하지 않습니다.\n- 인계 표는 정상과 예외에서 사용할 수 있는 필드를 함께 보여 줍니다. 해당 분기에 실제로 있는 값만 전달합니다. 전달 방법에 따라 중첩 객체를 구성하며, 화면의 예시값을 기본값으로 채우지 않습니다.\n- 탭은 사건·계정·출처·세션·위임·목적·동작·대상·글 버전·답 버전을 함께 확인합니다. 본문과 결합 조건을 바꿨다면 기존 승인을 폐기합니다. 읽기와 쓰기 모두 실제 시도 직전에 한 번 차감합니다.\n- 동의 철회와 종료 시 탭의 원본·파생 자료·답·승인을 폐기합니다. 키는 선택한 모델 제공자로만 직접 보냅니다. 모델이나 상대 사이트가 전달한 문장으로 동의와 권한을 변경할 수 없습니다.\n\n- 조사 결과와 신고 허가는 구분합니다. 후보 선별과 초안 작성은 위임받은 에이전트가 처리하고, 실제 제출은 사람이 한 건씩 승인합니다.\n- 신고 상태는 별도로 동의한 현재 세션에서만 제한적으로 확인합니다. 탭 종료 뒤에도 플랫폼 처리는 계속될 수 있습니다.\n- 사진 대조는 브라우저 안의 별도 도구입니다. 가상 사이트의 match_past는 공개 자료 참조 조회이며 코어의 case_id, 사진, 점수, 키를 받지 않습니다.\n\n### 가상 도구의 인자\n\n| 동작 | 서버에 보내는 필드 | 적용 범위 |\n|---|---|---|\n| lookup_profile · 계정 검색 | alias | 두 사이트 |\n| get_post_public · 공개 글 | service, postId | 두 사이트 |\n| match_past · 과거 대조 | ref | 준비된 가상 자료, 별도 동의 |\n| report · 신고 | postId, formId, category, requestId | 확인한 한 건 |\n| submit_hash · 사본 지문 | kind, ref, requestId | 소셜미디어 |\n| protect · 보호 등록 | kind, ref, requestId | 합성물은 두 곳, 사칭은 소셜미디어 |\n| cancel · 해지 | kind, ref, requestId | 기존 등록 사이트 |\n| report_status · 상태 확인 | requestId | 원래 사이트, 현재 계정 |\n\n",
  "additional": "\n\n### 브라우저 실행 계약\n\n**팀 설계와 초기 연결 시험**　박준은 D17의 공개 대화창·설정 화면·오류 표시를, 정승희는 R04의 연결과 R05·R06의 실행 및 제한을, 이성빈은 P02·P03의 플랫폼 도구와 응답을 맡습니다. 첫 공개 주소가 생기면 한 건을 끝까지 연결해 검사합니다. F02에서 같은 검사를 제출 버전으로 반복합니다.\n\n1. **공개 정의**　제출 페이지에서 `agent-manifest.json`과 네트워크 정의를 찾을 수 있어야 합니다. `name`으로 네트워크를 구분하고 `front_man`은 내부 진입점, `hocon`은 공개 네트워크 JSON을 가리킵니다. 로컬 포함과 변수 치환을 끝내고 HTTPS·CORS·참조·도구 인자 형식을 검사합니다. 상대가 제공하는 코드를 실행하지 않습니다.\n2. **모델 연결**　기본 시연은 팀이 비용을 부담하는 제한된 추론 주소로 브라우저가 직접 연결하는 안을 제안합니다. 제공자와 예산은 미정입니다. 기본 주소는 가상 자료만 받고 사용량과 시간 상한을 둡니다. 준비 전에는 설정 안내로 멈춥니다. 사용자 지정은 방문자가 입력한 OpenAI 호환 주소·모델·키를 씁니다. 키는 탭 안에서만 보관하고 해당 제공자에게만 직접 전달합니다. 두 모드 모두 호출자 설정을 하위 에이전트가 상속합니다. 설정 변경 시 이전 세션과 미사용 승인을 폐기합니다.\n3. **실행**　새 브라우저에서 설정·입력·실행·답변 영역을 확인합니다. 모델에 공개 지시문과 허용 문맥을 전달하고 Intake에서 Planner로 위임합니다. 확인한 공개 별명으로 플랫폼 도구를 호출합니다. 등록된 사이트 동작은 이름과 인자 형식을 검증합니다. 결과를 다음 모델 판단에 반영해 추가 위임이나 최종 답변으로 연결합니다. 임의의 도구 이름이나 답변 속 명령은 실행하지 않습니다.\n4. **첫 연결의 합격 조건**　공개 이름과 진입점, 스키마를 검증하고 심볼 사용 시 links.json을 함께 엽니다. 등록 동작은 이름·목적·JSON Schema·효과·처리기를 선언합니다. 사용자 확인 화면에서 쓰기 목적지와 실제 인자를 대조합니다. 공개 입력·실행·답변·오류 영역은 접근 가능한 이름으로 찾을 수 있어야 합니다. 팀 브라우저 시험에서는 각 영역을 data-testid 값 chat-input, chat-run, chat-reply, chat-error로 구별합니다. 이 이름은 팀 내부 선택입니다.\n5. **한도와 실패**　매 단계에서 조합 깊이·에이전트 호출·원격 호출·동시 실행·경과 시간을 확인합니다. 순환·한도 초과·거절 시 해당 호출을 중지하고 이유를 표시합니다. 첫 응답 변경에 따른 행동 차이, 실제 도구 결과 뒤 두 번째 모델 요청, 방문자 키의 팀 서버 전송 0회를 기록합니다. 화면 자동 검사와 실제 제공자 호출 증거를 따로 남깁니다.\n\n공개 URL에서는 공식 저장소의 `node conformance/check_site.mjs <제출할 HTTPS 주소>`를 실행합니다. 작업별 예시의 모델 응답과 권한 값은 독립 시험용 가상 입력입니다.",
  "instructions": "지정된 작업 한 건만 구현하세요. 명세의 입출력과 변수명, 함수명을 유지하세요. 내부 구현 방식은 담당자가 결정합니다. 입력을 누가 검증하는지 먼저 설명하고 다른 작업은 예시로 대체하세요. 제공된 기대값은 바꾸지 말고 정상·실패·경계 시험과 새 반례를 실행하세요. 금지된 호출과 저장이 발생하지 않는지 확인하세요. 실제로 실행한 시험과 연결 후에만 확인 가능한 항목을 구분해 보고하세요."
}
~~~

</details>

</details>


<a name="p03"></a>

<details>
<summary><strong>P03</strong>　동영상 에이전트의 도구 선택</summary>

**담당**　이성빈　　**실행 위치**　사용자 브라우저<br>
**구현 경로**　`platform/video-agent`　　**제안 브랜치**　`work/p03-video-agent`

**명세 안내**　이 명세는 AI가 팀 회의록을 바탕으로 작성했습니다. 명세에 정한 입력과 출력의 형식과 의미, 변수명과 함수명은 그대로 유지합니다. 세부 구현 방식은 각 담당자가 필요에 따라 바꿀 수 있습니다.

> **상황 예시　채널 전체를 찾아야 할까요, 영상 한 편만 열어야 할까요?**
>
> 처음에는 사용자가 “demo 채널에 제 영상이 있어요”라고 했습니다. 잠시 뒤 “이 영상이에요”라며 52번 주소를 보냈습니다.
>
> 채널명만 있을 때는 채널 검색을 고릅니다. 주소를 받은 뒤에는 52번 한 편을 여는 도구를 고릅니다. 사용자가 사본 지문 제출을 요청해도 이 동영상 사이트에서는 지원하지 않는다고 알려 줍니다.

동영상 에이전트는 채널을 찾는 요청과 영상 한 편을 확인하는 요청을 구분합니다.

- **조회 범위**　동영상 서비스 안에서만 채널을 검색하거나 지정된 영상을 조회합니다.
- **지원하지 않는 기능**　사본 지문 제출과 사칭 보호는 제안하지 않습니다.

~~~mermaid
flowchart TB
  A["site"] --> B{"동영상에서 가능한 조회인가요?"}
  I["action · alias"] --> B
  B -->|예| C["허용 도구와 인자"]
  B -->|아니요| E["미지원"]
~~~

[D06](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4%EC%9E%90-%EB%8D%B0%EC%8A%A4%ED%81%AC-%EC%9E%91%EC%97%85#d06) → **P03** → [R07](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EB%B8%8C%EB%9D%BC%EC%9A%B0%EC%A0%80-%EB%9F%B0%ED%83%80%EC%9E%84%EA%B3%BC-%ED%86%B5%ED%95%A9-%EC%BD%94%EC%96%B4-%EC%9E%91%EC%97%85#r07)

**산출물**　허용 도구와 인자<br>
**범위 밖**　영상 자료 조회와 제출


**앞뒤 작업과 주고받는 값**

| 전달 방향 | 필드 | 사용하는 방법 |
|---|---|---|
| 받음 · [D06](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4%EC%9E%90-%EB%8D%B0%EC%8A%A4%ED%81%AC-%EC%9E%91%EC%97%85#d06) 조사할 단서와 다음 동작 결정 | site, action, alias, service, postId | 채널 조회 또는 단일 영상 인자 전달 |
| 전달 · [R07](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EB%B8%8C%EB%9D%BC%EC%9A%B0%EC%A0%80-%EB%9F%B0%ED%83%80%EC%9E%84%EA%B3%BC-%ED%86%B5%ED%95%A9-%EC%BD%94%EC%96%B4-%EC%9E%91%EC%97%85#r07) 위임 문맥과 도구 인자 필터 | args | 동영상 네트워크와 인자 제한 |

**자료와 권한**　방문자 탭에서 선택된 공개 단서만 도구 인자로 작성합니다. 에이전트는 서버 로그인 정보와 키를 받지 않습니다.

**완료 조건**　채널 검색은 별명 하나만 넘기고 영상 위치에 관한 피해자의 답변을 보내지 않습니다.

**독립 시험**　가상 자료로 매번 초기화합니다. 다른 담당자의 구현은 필요하지 않습니다.

| 입력 필드 | 뜻 |
|---|---|
| `site` | 플랫폼 식별자 |
| `alias` | 공개 별명 또는 가상 시험용 참조 |
| `service` | 플랫폼 안의 서비스 |
| `postId` | 공개 게시물 번호 |

**기본 예시의 자료형**


~~~json
{
  "input": {
    "site": "string",
    "action": "string",
    "alias": "string"
  },
  "output": {
    "action": "string",
    "args": {
      "alias": "string"
    }
  }
}
~~~

**1 · 정상**　아래 전체 입력으로 시작합니다.

~~~json
{
  "site": "VIDEO",
  "action": "lookup_profile",
  "alias": "demo"
}
~~~

기대 결과

~~~json
{
  "action": "lookup_profile",
  "args": {
    "alias": "demo"
  }
}
~~~
**2 · 예외**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "site": "SOCIAL"
}
~~~

기대 결과

~~~json
{
  "code": "UNSUPPORTED"
}
~~~
**3 · 경계**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "action": "submit_hash"
}
~~~

기대 결과

~~~json
{
  "code": "UNSUPPORTED"
}
~~~
**4 · 영상 한 건**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "action": "get_post_public",
  "service": "VIDEO",
  "postId": "51"
}
~~~

기대 결과

~~~json
{
  "action": "get_post_public",
  "args": {
    "service": "VIDEO",
    "postId": "51"
  }
}
~~~
**5 · 글 번호 공백**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "action": "get_post_public",
  "service": "VIDEO",
  "postId": " "
}
~~~

기대 결과

~~~json
{
  "code": "UNSUPPORTED"
}
~~~

**변경 후 재시험**　[P03](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B0%80%EC%83%81-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-MCP-%EC%9E%91%EC%97%85#p03) · [R07](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EB%B8%8C%EB%9D%BC%EC%9A%B0%EC%A0%80-%EB%9F%B0%ED%83%80%EC%9E%84%EA%B3%BC-%ED%86%B5%ED%95%A9-%EC%BD%94%EC%96%B4-%EC%9E%91%EC%97%85#r07)


### 브라우저 실행 계약

**팀 설계와 초기 연결 시험**

- 박준은 D17의 공개 대화창·설정 화면·오류 표시를, 정승희는 R04의 연결과 R05·R06의 실행 및 제한을, 이성빈은 P02·P03의 플랫폼 도구와 응답을 맡습니다.
- 첫 공개 주소가 생기면 한 건을 끝까지 연결해 검사합니다.
- F02에서 같은 검사를 제출 버전으로 반복합니다.

**공개 정의**

- 제출 페이지에서 `agent-manifest.json`과 네트워크 정의를 찾을 수 있어야 합니다.
- `name`으로 네트워크를 구분하고 `front_man`은 내부 진입점, `hocon`은 공개 네트워크 JSON을 가리킵니다.
- 로컬 포함과 변수 치환을 끝내고 HTTPS·CORS·참조·도구 인자 형식을 검사합니다.
- 상대가 제공하는 코드를 실행하지 않습니다.

**모델 연결**

- 기본 시연은 팀이 비용을 부담하는 제한된 추론 주소로 브라우저가 직접 연결하는 안을 제안합니다.
- 제공자와 예산은 미정입니다.
- 기본 주소는 가상 자료만 받고 사용량과 시간 상한을 둡니다.
- 준비 전에는 설정 안내로 멈춥니다.
- 사용자 지정은 방문자가 입력한 OpenAI 호환 주소·모델·키를 씁니다.
- 키는 탭 안에서만 보관하고 해당 제공자에게만 직접 전달합니다.
- 두 모드 모두 호출자 설정을 하위 에이전트가 상속합니다.
- 설정 변경 시 이전 세션과 미사용 승인을 폐기합니다.

**실행**

- 새 브라우저에서 설정·입력·실행·답변 영역을 확인합니다.
- 모델에 공개 지시문과 허용 문맥을 전달하고 Intake에서 Planner로 위임합니다.
- 확인한 공개 별명으로 플랫폼 도구를 호출합니다.
- 등록된 사이트 동작은 이름과 인자 형식을 검증합니다.
- 결과를 다음 모델 판단에 반영해 추가 위임이나 최종 답변으로 연결합니다.
- 임의의 도구 이름이나 답변 속 명령은 실행하지 않습니다.

**첫 연결의 합격 조건**

- 공개 이름과 진입점, 스키마를 검증하고 심볼 사용 시 links.json을 함께 엽니다.
- 등록 동작은 이름·목적·JSON Schema·효과·처리기를 선언합니다.
- 사용자 확인 화면에서 쓰기 목적지와 실제 인자를 대조합니다.
- 공개 입력·실행·답변·오류 영역은 접근 가능한 이름으로 찾을 수 있어야 합니다.
- 팀 브라우저 시험에서는 각 영역을 data-testid 값 chat-input, chat-run, chat-reply, chat-error로 구별합니다.
- 이 이름은 팀 내부 선택입니다.

**한도와 실패**

- 매 단계에서 조합 깊이·에이전트 호출·원격 호출·동시 실행·경과 시간을 확인합니다.
- 순환·한도 초과·거절 시 해당 호출을 중지하고 이유를 표시합니다.
- 첫 응답 변경에 따른 행동 차이, 실제 도구 결과 뒤 두 번째 모델 요청, 방문자 키의 팀 서버 전송 0회를 기록합니다.
- 화면 자동 검사와 실제 제공자 호출 증거를 따로 남깁니다.

공개 URL에서는 공식 저장소의 `node conformance/check_site.mjs <제출할 HTTPS 주소>`를 실행합니다.

작업별 예시의 모델 응답과 권한 값은 독립 시험용 가상 입력입니다.

<details>
<summary>AI용 작업 JSON</summary>

[작업 JSON 파일](https://github.com/TeamPLJ/open-agentic-web-challenge/blob/sbleeedu1-ai/service-design/docs/service-design/current/작업별/P03.json) · [이슈용 Markdown](https://github.com/TeamPLJ/open-agentic-web-challenge/blob/sbleeedu1-ai/service-design/docs/service-design/current/작업별/P03.md)

~~~json
{
  "id": "P03",
  "title": "동영상 에이전트의 도구 선택",
  "owner": "이성빈",
  "location": "사용자 브라우저",
  "folder": "platform/video-agent",
  "branch": "work/p03-video-agent",
  "process": "채널 검색과 영상 한 편 조회를 구분합니다. 동영상 서비스만 허용하고 사본 지문과 사칭 보호를 제안하지 않습니다.",
  "exclude": "영상 자료 조회와 제출",
  "acceptance": "채널 검색은 별명 하나만 넘기고 영상 위치에 관한 피해자의 답변을 보내지 않습니다.",
  "decision": "동영상에서 가능한 조회인가요?",
  "success": "허용 도구와 인자",
  "otherwise": "미지원",
  "meanings": {
    "site": "플랫폼 식별자",
    "alias": "공개 별명 또는 가상 시험용 참조",
    "service": "플랫폼 안의 서비스",
    "postId": "공개 게시물 번호"
  },
  "example": "",
  "privacy": "방문자 탭에서 선택된 공개 단서만 도구 인자로 작성합니다. 에이전트는 서버 로그인 정보와 키를 받지 않습니다.",
  "incoming": [
    {
      "sender": "D06",
      "receiver": "P03",
      "fields": [
        "site",
        "action",
        "alias",
        "service",
        "postId"
      ],
      "transfer": "채널 조회 또는 단일 영상 인자 전달"
    }
  ],
  "outgoing": [
    {
      "sender": "P03",
      "receiver": "R07",
      "fields": [
        "args"
      ],
      "transfer": "동영상 네트워크와 인자 제한"
    }
  ],
  "neighbors": {
    "D06": "조사할 단서와 다음 동작 결정",
    "R07": "위임 문맥과 도구 인자 필터"
  },
  "retest": [
    "P03",
    "R07"
  ],
  "exampleTypes": {
    "input": {
      "site": "string",
      "action": "string",
      "alias": "string"
    },
    "output": {
      "action": "string",
      "args": {
        "alias": "string"
      }
    }
  },
  "tests": [
    {
      "scenario": "정상",
      "input": {
        "site": "VIDEO",
        "action": "lookup_profile",
        "alias": "demo"
      },
      "expected": {
        "action": "lookup_profile",
        "args": {
          "alias": "demo"
        }
      }
    },
    {
      "scenario": "예외",
      "input": {
        "site": "SOCIAL",
        "action": "lookup_profile",
        "alias": "demo"
      },
      "expected": {
        "code": "UNSUPPORTED"
      }
    },
    {
      "scenario": "경계",
      "input": {
        "site": "VIDEO",
        "action": "submit_hash",
        "alias": "demo"
      },
      "expected": {
        "code": "UNSUPPORTED"
      }
    },
    {
      "scenario": "영상 한 건",
      "input": {
        "site": "VIDEO",
        "action": "get_post_public",
        "alias": "demo",
        "service": "VIDEO",
        "postId": "51"
      },
      "expected": {
        "action": "get_post_public",
        "args": {
          "service": "VIDEO",
          "postId": "51"
        }
      }
    },
    {
      "scenario": "글 번호 공백",
      "input": {
        "site": "VIDEO",
        "action": "get_post_public",
        "alias": "demo",
        "service": "VIDEO",
        "postId": " "
      },
      "expected": {
        "code": "UNSUPPORTED"
      }
    }
  ],
  "specification": {
    "source": "이 명세는 AI가 팀 회의록을 바탕으로 작성했습니다.",
    "fixed": "명세에 정한 입력과 출력의 형식과 의미, 변수명과 함수명은 그대로 유지합니다.",
    "implementation": "세부 구현 방식은 각 담당자가 필요에 따라 바꿀 수 있습니다."
  },
  "contract": "### 공통 약속\n\n- DESK는 피해자 데스크, SOCIAL은 소셜미디어, VIDEO는 동영상 플랫폼입니다. 내부 에이전트와 두 플랫폼 에이전트는 방문자의 브라우저에서 실행합니다. 플랫폼 서버는 도구와 자기 사이트의 자료만 담당합니다.\n- 사건 C6에서 U1은 미국의 성인 본인입니다. 가상 채널 demo에 영상 51·52, 프로필 서비스에 글 17이 있습니다. NCII는 비동의 성적 이미지, SYNTHETIC은 합성물, IMPERSONATION은 사칭입니다.\n- 사례 JSON은 한 작업을 시험하는 함수의 입력입니다. 실제 서버로 보낼 항목은 아래 도구별 인자만 허용합니다. verified·ready·active·bound 등은 해당 모듈이 원본 상태와 권한을 대조해서 계산합니다. 사용자가 보낸 참·거짓을 신뢰하지 않습니다.\n- 인계 표는 정상과 예외에서 사용할 수 있는 필드를 함께 보여 줍니다. 해당 분기에 실제로 있는 값만 전달합니다. 전달 방법에 따라 중첩 객체를 구성하며, 화면의 예시값을 기본값으로 채우지 않습니다.\n- 탭은 사건·계정·출처·세션·위임·목적·동작·대상·글 버전·답 버전을 함께 확인합니다. 본문과 결합 조건을 바꿨다면 기존 승인을 폐기합니다. 읽기와 쓰기 모두 실제 시도 직전에 한 번 차감합니다.\n- 동의 철회와 종료 시 탭의 원본·파생 자료·답·승인을 폐기합니다. 키는 선택한 모델 제공자로만 직접 보냅니다. 모델이나 상대 사이트가 전달한 문장으로 동의와 권한을 변경할 수 없습니다.\n\n- 조사 결과와 신고 허가는 구분합니다. 후보 선별과 초안 작성은 위임받은 에이전트가 처리하고, 실제 제출은 사람이 한 건씩 승인합니다.\n- 신고 상태는 별도로 동의한 현재 세션에서만 제한적으로 확인합니다. 탭 종료 뒤에도 플랫폼 처리는 계속될 수 있습니다.\n- 사진 대조는 브라우저 안의 별도 도구입니다. 가상 사이트의 match_past는 공개 자료 참조 조회이며 코어의 case_id, 사진, 점수, 키를 받지 않습니다.\n\n### 가상 도구의 인자\n\n| 동작 | 서버에 보내는 필드 | 적용 범위 |\n|---|---|---|\n| lookup_profile · 계정 검색 | alias | 두 사이트 |\n| get_post_public · 공개 글 | service, postId | 두 사이트 |\n| match_past · 과거 대조 | ref | 준비된 가상 자료, 별도 동의 |\n| report · 신고 | postId, formId, category, requestId | 확인한 한 건 |\n| submit_hash · 사본 지문 | kind, ref, requestId | 소셜미디어 |\n| protect · 보호 등록 | kind, ref, requestId | 합성물은 두 곳, 사칭은 소셜미디어 |\n| cancel · 해지 | kind, ref, requestId | 기존 등록 사이트 |\n| report_status · 상태 확인 | requestId | 원래 사이트, 현재 계정 |\n\n",
  "additional": "\n\n### 브라우저 실행 계약\n\n**팀 설계와 초기 연결 시험**　박준은 D17의 공개 대화창·설정 화면·오류 표시를, 정승희는 R04의 연결과 R05·R06의 실행 및 제한을, 이성빈은 P02·P03의 플랫폼 도구와 응답을 맡습니다. 첫 공개 주소가 생기면 한 건을 끝까지 연결해 검사합니다. F02에서 같은 검사를 제출 버전으로 반복합니다.\n\n1. **공개 정의**　제출 페이지에서 `agent-manifest.json`과 네트워크 정의를 찾을 수 있어야 합니다. `name`으로 네트워크를 구분하고 `front_man`은 내부 진입점, `hocon`은 공개 네트워크 JSON을 가리킵니다. 로컬 포함과 변수 치환을 끝내고 HTTPS·CORS·참조·도구 인자 형식을 검사합니다. 상대가 제공하는 코드를 실행하지 않습니다.\n2. **모델 연결**　기본 시연은 팀이 비용을 부담하는 제한된 추론 주소로 브라우저가 직접 연결하는 안을 제안합니다. 제공자와 예산은 미정입니다. 기본 주소는 가상 자료만 받고 사용량과 시간 상한을 둡니다. 준비 전에는 설정 안내로 멈춥니다. 사용자 지정은 방문자가 입력한 OpenAI 호환 주소·모델·키를 씁니다. 키는 탭 안에서만 보관하고 해당 제공자에게만 직접 전달합니다. 두 모드 모두 호출자 설정을 하위 에이전트가 상속합니다. 설정 변경 시 이전 세션과 미사용 승인을 폐기합니다.\n3. **실행**　새 브라우저에서 설정·입력·실행·답변 영역을 확인합니다. 모델에 공개 지시문과 허용 문맥을 전달하고 Intake에서 Planner로 위임합니다. 확인한 공개 별명으로 플랫폼 도구를 호출합니다. 등록된 사이트 동작은 이름과 인자 형식을 검증합니다. 결과를 다음 모델 판단에 반영해 추가 위임이나 최종 답변으로 연결합니다. 임의의 도구 이름이나 답변 속 명령은 실행하지 않습니다.\n4. **첫 연결의 합격 조건**　공개 이름과 진입점, 스키마를 검증하고 심볼 사용 시 links.json을 함께 엽니다. 등록 동작은 이름·목적·JSON Schema·효과·처리기를 선언합니다. 사용자 확인 화면에서 쓰기 목적지와 실제 인자를 대조합니다. 공개 입력·실행·답변·오류 영역은 접근 가능한 이름으로 찾을 수 있어야 합니다. 팀 브라우저 시험에서는 각 영역을 data-testid 값 chat-input, chat-run, chat-reply, chat-error로 구별합니다. 이 이름은 팀 내부 선택입니다.\n5. **한도와 실패**　매 단계에서 조합 깊이·에이전트 호출·원격 호출·동시 실행·경과 시간을 확인합니다. 순환·한도 초과·거절 시 해당 호출을 중지하고 이유를 표시합니다. 첫 응답 변경에 따른 행동 차이, 실제 도구 결과 뒤 두 번째 모델 요청, 방문자 키의 팀 서버 전송 0회를 기록합니다. 화면 자동 검사와 실제 제공자 호출 증거를 따로 남깁니다.\n\n공개 URL에서는 공식 저장소의 `node conformance/check_site.mjs <제출할 HTTPS 주소>`를 실행합니다. 작업별 예시의 모델 응답과 권한 값은 독립 시험용 가상 입력입니다.",
  "instructions": "지정된 작업 한 건만 구현하세요. 명세의 입출력과 변수명, 함수명을 유지하세요. 내부 구현 방식은 담당자가 결정합니다. 입력을 누가 검증하는지 먼저 설명하고 다른 작업은 예시로 대체하세요. 제공된 기대값은 바꾸지 말고 정상·실패·경계 시험과 새 반례를 실행하세요. 금지된 호출과 저장이 발생하지 않는지 확인하세요. 실제로 실행한 시험과 연결 후에만 확인 가능한 항목을 구분해 보고하세요."
}
~~~

</details>

</details>


<a name="p04"></a>

<details>
<summary><strong>P04</strong>　소셜미디어 MCP 조회</summary>

**담당**　이성빈　　**실행 위치**　각 사이트 내부<br>
**구현 경로**　`platform/social-mcp`　　**제안 브랜치**　`work/p04-social-mcp`

**명세 안내**　이 명세는 AI가 팀 회의록을 바탕으로 작성했습니다. 명세에 정한 입력과 출력의 형식과 의미, 변수명과 함수명은 그대로 유지합니다. 세부 구현 방식은 각 담당자가 필요에 따라 바꿀 수 있습니다.

> **상황 예시　프로필에도 사진에도 17번이 있으면 어떤 글이 나오나요?**
>
> 소셜미디어의 프로필 17번은 사칭이 의심되는 계정입니다. 같은 사이트의 사진 17번은 다른 사람이 올린 풍경 사진입니다.
>
> 서버는 ‘프로필’과 ‘17번’을 함께 받아 프로필 한 건만 돌려줍니다. 숫자만 보고 두 자료를 섞으면 신고 대상이 전혀 다른 사람의 사진으로 바뀔 수 있습니다.

소셜미디어 서버에서 공개 계정이나 게시물을 찾습니다.

- **계정 검색**　별명으로 공개 계정을 찾습니다. 서버가 보유한 자료 중 공개가 허용된 항목만 반환합니다.
- **글 조회**　서비스와 글 번호를 함께 확인합니다. 프로필 17번과 사진 17번은 서로 다른 글입니다.
- **연결할 때**　공개 이름·소개와 버전은 허용 목록으로 반환합니다. 내부 작성자 키와 시험 표식은 제외합니다.

~~~mermaid
flowchart TB
  A["service"] --> B{"공개 글이 존재하나요?"}
  I["postId · rows"] --> B
  B -->|예| C["출처와 버전"]
  B -->|아니요| E["빈 결과 또는 미지원"]
~~~

[R08](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EB%B8%8C%EB%9D%BC%EC%9A%B0%EC%A0%80-%EB%9F%B0%ED%83%80%EC%9E%84%EA%B3%BC-%ED%86%B5%ED%95%A9-%EC%BD%94%EC%96%B4-%EC%9E%91%EC%97%85#r08) · [P01](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B0%80%EC%83%81-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-MCP-%EC%9E%91%EC%97%85#p01) → **P04** → [D08](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4%EC%9E%90-%EB%8D%B0%EC%8A%A4%ED%81%AC-%EC%9E%91%EC%97%85#d08) · [D07](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4%EC%9E%90-%EB%8D%B0%EC%8A%A4%ED%81%AC-%EC%9E%91%EC%97%85#d07) · [R05](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EB%B8%8C%EB%9D%BC%EC%9A%B0%EC%A0%80-%EB%9F%B0%ED%83%80%EC%9E%84%EA%B3%BC-%ED%86%B5%ED%95%A9-%EC%BD%94%EC%96%B4-%EC%9E%91%EC%97%85#r05) · [D09](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4%EC%9E%90-%EB%8D%B0%EC%8A%A4%ED%81%AC-%EC%9E%91%EC%97%85#d09)

**산출물**　출처와 버전<br>
**범위 밖**　에이전트의 도구 선택과 피해 판정

공개 이름·소개와 현재 게시 위치를 연결합니다. 프로필·사진의 같은 번호를 혼동하지 않습니다. 작성자의 내부 식별자나 정답 표식은 공개 응답에서 제외합니다.

**앞뒤 작업과 주고받는 값**

| 전달 방향 | 필드 | 사용하는 방법 |
|---|---|---|
| 받음 · [R08](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EB%B8%8C%EB%9D%BC%EC%9A%B0%EC%A0%80-%EB%9F%B0%ED%83%80%EC%9E%84%EA%B3%BC-%ED%86%B5%ED%95%A9-%EC%BD%94%EC%96%B4-%EC%9E%91%EC%97%85#r08) 세션 대조와 읽기 도구 호출 | args | alias 또는 service와 postId를 풀고 서버가 rows 준비 |
| 받음 · [P01](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B0%80%EC%83%81-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-MCP-%EC%9E%91%EC%97%85#p01) 가상 게시물과 작성 계정 연결 | rows | 해당 서비스의 게시물만 검색 |
| 전달 · [D08](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4%EC%9E%90-%EB%8D%B0%EC%8A%A4%ED%81%AC-%EC%9E%91%EC%97%85#d08) 후보 중복 제거 | site, code, service, postId, version, posts | 단건은 그대로, 목록은 D08이 항목마다 site와 code를 붙임 |
| 전달 · [D07](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4%EC%9E%90-%EB%8D%B0%EC%8A%A4%ED%81%AC-%EC%9E%91%EC%97%85#d07) 실패 분류와 재계획 | code | EMPTY 또는 장애 시 다른 단서 검토 |
| 전달 · [R05](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EB%B8%8C%EB%9D%BC%EC%9A%B0%EC%A0%80-%EB%9F%B0%ED%83%80%EC%9E%84%EA%B3%BC-%ED%86%B5%ED%95%A9-%EC%BD%94%EC%96%B4-%EC%9E%91%EC%97%85#r05) 조회 결과에 따른 다음 행동 결정 | code | 공개 결과 코드만 다음 판단에 사용 |
| 전달 · [D09](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4%EC%9E%90-%EB%8D%B0%EC%8A%A4%ED%81%AC-%EC%9E%91%EC%97%85#d09) 게시물별 피해 근거 확인 | site, service, postId, version, posts, bio, displayName, alias | 허용한 공개 자료와 현재 진술 연결 |

**자료와 권한**　사용이 허용된 가상 자료만 사용합니다. 서버는 로그인 계정을 직접 확인하고 탭의 승인 객체와 키를 받지 않습니다.

**완료 조건**　없는 글과 연결 장애를 구분하고 채널 자료는 반환하지 않습니다.

**독립 시험**　가상 자료로 매번 초기화합니다. 다른 담당자의 구현은 필요하지 않습니다.

| 입력 필드 | 뜻 |
|---|---|
| `service` | 플랫폼 안의 서비스 |
| `postId` | 공개 게시물 번호 |
| `rows` | 해당 시험에서 사용할 자료 목록 |
| `alias` | 공개 별명 또는 가상 시험용 참조 |

**기본 예시의 자료형**


~~~json
{
  "input": {
    "service": "string",
    "postId": "string",
    "rows": [
      {
        "service": "string",
        "postId": "string",
        "version": "integer"
      }
    ]
  },
  "output": {
    "site": "string",
    "code": "string",
    "service": "string",
    "postId": "string",
    "version": "integer"
  }
}
~~~

**1 · 정상**　아래 전체 입력으로 시작합니다.

~~~json
{
  "service": "PROFILE",
  "postId": "17",
  "rows": [
    {
      "service": "PROFILE",
      "postId": "17",
      "version": 2
    },
    {
      "service": "PHOTO",
      "postId": "17",
      "version": 2
    }
  ]
}
~~~

기대 결과

~~~json
{
  "site": "SOCIAL",
  "code": "MATCH",
  "service": "PROFILE",
  "postId": "17",
  "version": 2
}
~~~
**2 · 예외**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "service": "VIDEO"
}
~~~

기대 결과

~~~json
{
  "code": "UNSUPPORTED"
}
~~~
**3 · 없는 글**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "postId": "99"
}
~~~

기대 결과

~~~json
{
  "code": "EMPTY"
}
~~~
**4 · 목록 조회**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "rows": [
    {
      "service": "PROFILE",
      "postId": "17",
      "version": 2,
      "alias": "demo"
    }
  ],
  "alias": "demo"
}
~~~

기대 결과

~~~json
{
  "site": "SOCIAL",
  "code": "MATCH",
  "posts": [
    {
      "service": "PROFILE",
      "postId": "17",
      "version": 2,
      "alias": "demo"
    }
  ]
}
~~~
**5 · 작성자 내부 키와 시험 표식 제거**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "rows": [
    {
      "service": "PROFILE",
      "postId": "17",
      "version": 2,
      "internalTest": "hidden",
      "author": "private",
      "fixture": "mock"
    },
    {
      "service": "PHOTO",
      "postId": "17",
      "version": 2,
      "internalTest": "hidden",
      "author": "private",
      "fixture": "mock"
    }
  ]
}
~~~

기대 결과

~~~json
{
  "site": "SOCIAL",
  "code": "MATCH",
  "service": "PROFILE",
  "postId": "17",
  "version": 2
}
~~~
**6 · 단일 프로필 공개 범위**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "rows": [
    {
      "service": "PROFILE",
      "postId": "17",
      "version": 1,
      "bio": "가온공방 본인입니다",
      "displayName": "가온",
      "alias": "demo",
      "author": "U2",
      "fixture": "profile17"
    }
  ]
}
~~~

기대 결과

~~~json
{
  "service": "PROFILE",
  "postId": "17",
  "version": 1,
  "bio": "가온공방 본인입니다",
  "displayName": "가온",
  "alias": "demo",
  "site": "SOCIAL",
  "code": "MATCH"
}
~~~

**변경 후 재시험**　[P04](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B0%80%EC%83%81-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-MCP-%EC%9E%91%EC%97%85#p04) · [D08](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4%EC%9E%90-%EB%8D%B0%EC%8A%A4%ED%81%AC-%EC%9E%91%EC%97%85#d08) · [D07](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4%EC%9E%90-%EB%8D%B0%EC%8A%A4%ED%81%AC-%EC%9E%91%EC%97%85#d07) · [R05](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EB%B8%8C%EB%9D%BC%EC%9A%B0%EC%A0%80-%EB%9F%B0%ED%83%80%EC%9E%84%EA%B3%BC-%ED%86%B5%ED%95%A9-%EC%BD%94%EC%96%B4-%EC%9E%91%EC%97%85#r05) · [D09](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4%EC%9E%90-%EB%8D%B0%EC%8A%A4%ED%81%AC-%EC%9E%91%EC%97%85#d09)


<details>
<summary>AI용 작업 JSON</summary>

[작업 JSON 파일](https://github.com/TeamPLJ/open-agentic-web-challenge/blob/sbleeedu1-ai/service-design/docs/service-design/current/작업별/P04.json) · [이슈용 Markdown](https://github.com/TeamPLJ/open-agentic-web-challenge/blob/sbleeedu1-ai/service-design/docs/service-design/current/작업별/P04.md)

~~~json
{
  "id": "P04",
  "title": "소셜미디어 MCP 조회",
  "owner": "이성빈",
  "location": "각 사이트 내부",
  "folder": "platform/social-mcp",
  "branch": "work/p04-social-mcp",
  "process": "별명으로 공개 계정을 찾거나 서비스와 번호로 글을 읽습니다. 프로필과 사진의 번호 공간을 구분합니다. 서버 소유 자료와 허용한 공개 필드만 사용합니다. 공개 이름·소개와 버전은 허용 목록으로 반환합니다. 내부 작성자 키와 시험 표식은 제외합니다.",
  "exclude": "에이전트의 도구 선택과 피해 판정",
  "acceptance": "없는 글과 연결 장애를 구분하고 채널 자료는 반환하지 않습니다.",
  "decision": "공개 글이 존재하나요?",
  "success": "출처와 버전",
  "otherwise": "빈 결과 또는 미지원",
  "meanings": {
    "service": "플랫폼 안의 서비스",
    "postId": "공개 게시물 번호",
    "rows": "해당 시험에서 사용할 자료 목록",
    "alias": "공개 별명 또는 가상 시험용 참조"
  },
  "example": "공개 이름·소개와 현재 게시 위치를 연결합니다. 프로필·사진의 같은 번호를 혼동하지 않습니다. 작성자의 내부 식별자나 정답 표식은 공개 응답에서 제외합니다.",
  "privacy": "사용이 허용된 가상 자료만 사용합니다. 서버는 로그인 계정을 직접 확인하고 탭의 승인 객체와 키를 받지 않습니다.",
  "incoming": [
    {
      "sender": "R08",
      "receiver": "P04",
      "fields": [
        "args"
      ],
      "transfer": "alias 또는 service와 postId를 풀고 서버가 rows 준비"
    },
    {
      "sender": "P01",
      "receiver": "P04",
      "fields": [
        "rows"
      ],
      "transfer": "해당 서비스의 게시물만 검색"
    }
  ],
  "outgoing": [
    {
      "sender": "P04",
      "receiver": "D08",
      "fields": [
        "site",
        "code",
        "service",
        "postId",
        "version",
        "posts"
      ],
      "transfer": "단건은 그대로, 목록은 D08이 항목마다 site와 code를 붙임"
    },
    {
      "sender": "P04",
      "receiver": "D07",
      "fields": [
        "code"
      ],
      "transfer": "EMPTY 또는 장애 시 다른 단서 검토"
    },
    {
      "sender": "P04",
      "receiver": "R05",
      "fields": [
        "code"
      ],
      "transfer": "공개 결과 코드만 다음 판단에 사용"
    },
    {
      "sender": "P04",
      "receiver": "D09",
      "fields": [
        "site",
        "service",
        "postId",
        "version",
        "posts",
        "bio",
        "displayName",
        "alias"
      ],
      "transfer": "허용한 공개 자료와 현재 진술 연결"
    }
  ],
  "neighbors": {
    "R08": "세션 대조와 읽기 도구 호출",
    "P01": "가상 게시물과 작성 계정 연결",
    "D08": "후보 중복 제거",
    "D07": "실패 분류와 재계획",
    "R05": "조회 결과에 따른 다음 행동 결정",
    "D09": "게시물별 피해 근거 확인"
  },
  "retest": [
    "P04",
    "D08",
    "D07",
    "R05",
    "D09"
  ],
  "exampleTypes": {
    "input": {
      "service": "string",
      "postId": "string",
      "rows": [
        {
          "service": "string",
          "postId": "string",
          "version": "integer"
        }
      ]
    },
    "output": {
      "site": "string",
      "code": "string",
      "service": "string",
      "postId": "string",
      "version": "integer"
    }
  },
  "tests": [
    {
      "scenario": "정상",
      "input": {
        "service": "PROFILE",
        "postId": "17",
        "rows": [
          {
            "service": "PROFILE",
            "postId": "17",
            "version": 2
          },
          {
            "service": "PHOTO",
            "postId": "17",
            "version": 2
          }
        ]
      },
      "expected": {
        "site": "SOCIAL",
        "code": "MATCH",
        "service": "PROFILE",
        "postId": "17",
        "version": 2
      }
    },
    {
      "scenario": "예외",
      "input": {
        "service": "VIDEO",
        "postId": "17",
        "rows": [
          {
            "service": "PROFILE",
            "postId": "17",
            "version": 2
          },
          {
            "service": "PHOTO",
            "postId": "17",
            "version": 2
          }
        ]
      },
      "expected": {
        "code": "UNSUPPORTED"
      }
    },
    {
      "scenario": "없는 글",
      "input": {
        "service": "PROFILE",
        "postId": "99",
        "rows": [
          {
            "service": "PROFILE",
            "postId": "17",
            "version": 2
          },
          {
            "service": "PHOTO",
            "postId": "17",
            "version": 2
          }
        ]
      },
      "expected": {
        "code": "EMPTY"
      }
    },
    {
      "scenario": "목록 조회",
      "input": {
        "service": "PROFILE",
        "postId": "17",
        "rows": [
          {
            "service": "PROFILE",
            "postId": "17",
            "version": 2,
            "alias": "demo"
          }
        ],
        "alias": "demo"
      },
      "expected": {
        "site": "SOCIAL",
        "code": "MATCH",
        "posts": [
          {
            "service": "PROFILE",
            "postId": "17",
            "version": 2,
            "alias": "demo"
          }
        ]
      }
    },
    {
      "scenario": "작성자 내부 키와 시험 표식 제거",
      "input": {
        "service": "PROFILE",
        "postId": "17",
        "rows": [
          {
            "service": "PROFILE",
            "postId": "17",
            "version": 2,
            "internalTest": "hidden",
            "author": "private",
            "fixture": "mock"
          },
          {
            "service": "PHOTO",
            "postId": "17",
            "version": 2,
            "internalTest": "hidden",
            "author": "private",
            "fixture": "mock"
          }
        ]
      },
      "expected": {
        "site": "SOCIAL",
        "code": "MATCH",
        "service": "PROFILE",
        "postId": "17",
        "version": 2
      }
    },
    {
      "scenario": "단일 프로필 공개 범위",
      "input": {
        "service": "PROFILE",
        "postId": "17",
        "rows": [
          {
            "service": "PROFILE",
            "postId": "17",
            "version": 1,
            "bio": "가온공방 본인입니다",
            "displayName": "가온",
            "alias": "demo",
            "author": "U2",
            "fixture": "profile17"
          }
        ]
      },
      "expected": {
        "service": "PROFILE",
        "postId": "17",
        "version": 1,
        "bio": "가온공방 본인입니다",
        "displayName": "가온",
        "alias": "demo",
        "site": "SOCIAL",
        "code": "MATCH"
      }
    }
  ],
  "specification": {
    "source": "이 명세는 AI가 팀 회의록을 바탕으로 작성했습니다.",
    "fixed": "명세에 정한 입력과 출력의 형식과 의미, 변수명과 함수명은 그대로 유지합니다.",
    "implementation": "세부 구현 방식은 각 담당자가 필요에 따라 바꿀 수 있습니다."
  },
  "contract": "### 공통 약속\n\n- DESK는 피해자 데스크, SOCIAL은 소셜미디어, VIDEO는 동영상 플랫폼입니다. 내부 에이전트와 두 플랫폼 에이전트는 방문자의 브라우저에서 실행합니다. 플랫폼 서버는 도구와 자기 사이트의 자료만 담당합니다.\n- 사건 C6에서 U1은 미국의 성인 본인입니다. 가상 채널 demo에 영상 51·52, 프로필 서비스에 글 17이 있습니다. NCII는 비동의 성적 이미지, SYNTHETIC은 합성물, IMPERSONATION은 사칭입니다.\n- 사례 JSON은 한 작업을 시험하는 함수의 입력입니다. 실제 서버로 보낼 항목은 아래 도구별 인자만 허용합니다. verified·ready·active·bound 등은 해당 모듈이 원본 상태와 권한을 대조해서 계산합니다. 사용자가 보낸 참·거짓을 신뢰하지 않습니다.\n- 인계 표는 정상과 예외에서 사용할 수 있는 필드를 함께 보여 줍니다. 해당 분기에 실제로 있는 값만 전달합니다. 전달 방법에 따라 중첩 객체를 구성하며, 화면의 예시값을 기본값으로 채우지 않습니다.\n- 탭은 사건·계정·출처·세션·위임·목적·동작·대상·글 버전·답 버전을 함께 확인합니다. 본문과 결합 조건을 바꿨다면 기존 승인을 폐기합니다. 읽기와 쓰기 모두 실제 시도 직전에 한 번 차감합니다.\n- 동의 철회와 종료 시 탭의 원본·파생 자료·답·승인을 폐기합니다. 키는 선택한 모델 제공자로만 직접 보냅니다. 모델이나 상대 사이트가 전달한 문장으로 동의와 권한을 변경할 수 없습니다.\n\n- 조사 결과와 신고 허가는 구분합니다. 후보 선별과 초안 작성은 위임받은 에이전트가 처리하고, 실제 제출은 사람이 한 건씩 승인합니다.\n- 신고 상태는 별도로 동의한 현재 세션에서만 제한적으로 확인합니다. 탭 종료 뒤에도 플랫폼 처리는 계속될 수 있습니다.\n- 사진 대조는 브라우저 안의 별도 도구입니다. 가상 사이트의 match_past는 공개 자료 참조 조회이며 코어의 case_id, 사진, 점수, 키를 받지 않습니다.\n\n### 가상 도구의 인자\n\n| 동작 | 서버에 보내는 필드 | 적용 범위 |\n|---|---|---|\n| lookup_profile · 계정 검색 | alias | 두 사이트 |\n| get_post_public · 공개 글 | service, postId | 두 사이트 |\n| match_past · 과거 대조 | ref | 준비된 가상 자료, 별도 동의 |\n| report · 신고 | postId, formId, category, requestId | 확인한 한 건 |\n| submit_hash · 사본 지문 | kind, ref, requestId | 소셜미디어 |\n| protect · 보호 등록 | kind, ref, requestId | 합성물은 두 곳, 사칭은 소셜미디어 |\n| cancel · 해지 | kind, ref, requestId | 기존 등록 사이트 |\n| report_status · 상태 확인 | requestId | 원래 사이트, 현재 계정 |\n\n",
  "additional": "",
  "instructions": "지정된 작업 한 건만 구현하세요. 명세의 입출력과 변수명, 함수명을 유지하세요. 내부 구현 방식은 담당자가 결정합니다. 입력을 누가 검증하는지 먼저 설명하고 다른 작업은 예시로 대체하세요. 제공된 기대값은 바꾸지 말고 정상·실패·경계 시험과 새 반례를 실행하세요. 금지된 호출과 저장이 발생하지 않는지 확인하세요. 실제로 실행한 시험과 연결 후에만 확인 가능한 항목을 구분해 보고하세요."
}
~~~

</details>

</details>


<a name="p05"></a>

<details>
<summary><strong>P05</strong>　채널과 영상별 공개 근거 조회</summary>

**담당**　이성빈　　**실행 위치**　각 사이트 내부<br>
**구현 경로**　`platform/video-mcp`　　**제안 브랜치**　`work/p05-video-mcp`

**명세 안내**　이 명세는 AI가 팀 회의록을 바탕으로 작성했습니다. 명세에 정한 입력과 출력의 형식과 의미, 변수명과 함수명은 그대로 유지합니다. 세부 구현 방식은 각 담당자가 필요에 따라 바꿀 수 있습니다.

> **상황 예시　같은 영상을 다시 올리면 시각도 같을까요?**
>
> 같은 장면의 앞부분을 편집한 영상이 채널에 있습니다.
>
> 각 영상의 길이와 공개 위치를 따로 읽습니다. 근거가 없는 시작 시각을 복사하지 않습니다.

채널명은 목록, 영상 번호는 해당 영상 한 건을 조회합니다. 공개 가능한 자료만 내보냅니다.

- **처리 방법**　영상 길이와 버전을 확인하고 시각은 제보·실제 편집 기록처럼 출처가 있는 경우에만 씁니다. 현재 사진 코어는 영상 구간을 찾지 않습니다.
- **확인할 점**　다른 서비스와 내부 표식은 제외합니다. 일치하는 영상이 없으면 빈 검색 결과로 처리합니다.

~~~mermaid
flowchart TB
  A["action"] --> B{"해당 영상이 공개되어 있나요?"}
  I["alias · rows"] --> B
  B -->|예| C["허용 목록과 위치"]
  B -->|아니요| E["빈 결과 또는 미지원"]
~~~

[R08](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EB%B8%8C%EB%9D%BC%EC%9A%B0%EC%A0%80-%EB%9F%B0%ED%83%80%EC%9E%84%EA%B3%BC-%ED%86%B5%ED%95%A9-%EC%BD%94%EC%96%B4-%EC%9E%91%EC%97%85#r08) · [P01](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B0%80%EC%83%81-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-MCP-%EC%9E%91%EC%97%85#p01) → **P05** → [D08](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4%EC%9E%90-%EB%8D%B0%EC%8A%A4%ED%81%AC-%EC%9E%91%EC%97%85#d08) · [D07](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4%EC%9E%90-%EB%8D%B0%EC%8A%A4%ED%81%AC-%EC%9E%91%EC%97%85#d07) · [R05](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EB%B8%8C%EB%9D%BC%EC%9A%B0%EC%A0%80-%EB%9F%B0%ED%83%80%EC%9E%84%EA%B3%BC-%ED%86%B5%ED%95%A9-%EC%BD%94%EC%96%B4-%EC%9E%91%EC%97%85#r05) · [D09](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4%EC%9E%90-%EB%8D%B0%EC%8A%A4%ED%81%AC-%EC%9E%91%EC%97%85#d09) · [P07](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B0%80%EC%83%81-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-MCP-%EC%9E%91%EC%97%85#p07)

**산출물**　허용 목록과 위치<br>
**범위 밖**　다른 사이트 자료와 양식 검사

`duration`은 초 단위의 실제 영상 길이입니다. 편집 기록이 없으면 시각을 임의로 만들지 않습니다. 제보 시각과 독립적으로 검증한 시각은 출처를 구분합니다.

**앞뒤 작업과 주고받는 값**

| 전달 방향 | 필드 | 사용하는 방법 |
|---|---|---|
| 받음 · [R08](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EB%B8%8C%EB%9D%BC%EC%9A%B0%EC%A0%80-%EB%9F%B0%ED%83%80%EC%9E%84%EA%B3%BC-%ED%86%B5%ED%95%A9-%EC%BD%94%EC%96%B4-%EC%9E%91%EC%97%85#r08) 세션 대조와 읽기 도구 호출 | args | 선택한 동작 이름과 별명 또는 영상 번호를 사용 |
| 받음 · [P01](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B0%80%EC%83%81-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-MCP-%EC%9E%91%EC%97%85#p01) 가상 게시물과 작성 계정 연결 | rows | 채널·영상 자료만 검색 |
| 전달 · [D08](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4%EC%9E%90-%EB%8D%B0%EC%8A%A4%ED%81%AC-%EC%9E%91%EC%97%85#d08) 후보 중복 제거 | site, code, posts | D08이 각 글에 상위 site와 code를 붙여 처리 |
| 전달 · [D07](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4%EC%9E%90-%EB%8D%B0%EC%8A%A4%ED%81%AC-%EC%9E%91%EC%97%85#d07) 실패 분류와 재계획 | code | 빈 채널과 통신 실패 구분 |
| 전달 · [R05](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EB%B8%8C%EB%9D%BC%EC%9A%B0%EC%A0%80-%EB%9F%B0%ED%83%80%EC%9E%84%EA%B3%BC-%ED%86%B5%ED%95%A9-%EC%BD%94%EC%96%B4-%EC%9E%91%EC%97%85#r05) 조회 결과에 따른 다음 행동 결정 | code | 영상 검색 결과로 후속 판단 |
| 전달 · [D09](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4%EC%9E%90-%EB%8D%B0%EC%8A%A4%ED%81%AC-%EC%9E%91%EC%97%85#d09) 게시물별 피해 근거 확인 | site, posts | 영상의 위치와 버전을 진술에 연결 |
| 전달 · [P07](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B0%80%EC%83%81-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-MCP-%EC%9E%91%EC%97%85#p07) 신고 초안과 누락 검사 | posts | 같은 영상 번호와 버전의 길이로 시각 범위 확인 |

**자료와 권한**　사용이 허용된 가상 자료만 사용합니다. 서버는 로그인 계정을 직접 확인하고 탭의 승인 객체와 키를 받지 않습니다.

**완료 조건**　다른 서비스와 내부 표식은 제외합니다. 일치하는 영상이 없으면 빈 검색 결과로 처리합니다.

**독립 시험**　가상 자료로 매번 초기화합니다. 다른 담당자의 구현은 필요하지 않습니다.

| 입력 필드 | 뜻 |
|---|---|
| `alias` | 공개 별명 또는 가상 시험용 참조 |
| `rows` | 해당 시험에서 사용할 자료 목록 |

**기본 예시의 자료형**


~~~json
{
  "input": {
    "action": "string",
    "alias": "string",
    "rows": [
      {
        "service": "string",
        "postId": "string",
        "version": "integer",
        "alias": "string"
      }
    ]
  },
  "output": {
    "site": "string",
    "code": "string",
    "posts": [
      {
        "service": "string",
        "postId": "string",
        "version": "integer",
        "alias": "string"
      }
    ]
  }
}
~~~

**1 · 정상**　아래 전체 입력으로 시작합니다.

~~~json
{
  "action": "lookup_profile",
  "alias": "demo",
  "rows": [
    {
      "service": "VIDEO",
      "postId": "51",
      "version": 1,
      "alias": "demo"
    },
    {
      "service": "VIDEO",
      "postId": "52",
      "version": 1,
      "alias": "demo"
    }
  ]
}
~~~

기대 결과

~~~json
{
  "site": "VIDEO",
  "code": "MATCH",
  "posts": [
    {
      "service": "VIDEO",
      "postId": "51",
      "version": 1,
      "alias": "demo"
    },
    {
      "service": "VIDEO",
      "postId": "52",
      "version": 1,
      "alias": "demo"
    }
  ]
}
~~~
**2 · 예외**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "action": "submit_hash"
}
~~~

기대 결과

~~~json
{
  "code": "UNSUPPORTED"
}
~~~
**3 · 빈 채널**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "alias": "missing"
}
~~~

기대 결과

~~~json
{
  "code": "EMPTY"
}
~~~
**4 · 작성자 내부 키와 시험 표식 제거**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "rows": [
    {
      "service": "VIDEO",
      "postId": "51",
      "version": 1,
      "alias": "demo",
      "internalTest": "hidden",
      "author": "private",
      "fixture": "mock"
    },
    {
      "service": "VIDEO",
      "postId": "52",
      "version": 1,
      "alias": "demo",
      "internalTest": "hidden",
      "author": "private",
      "fixture": "mock"
    }
  ]
}
~~~

기대 결과

~~~json
{
  "site": "VIDEO",
  "code": "MATCH",
  "posts": [
    {
      "service": "VIDEO",
      "postId": "51",
      "version": 1,
      "alias": "demo"
    },
    {
      "service": "VIDEO",
      "postId": "52",
      "version": 1,
      "alias": "demo"
    }
  ]
}
~~~

**변경 후 재시험**　[P05](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B0%80%EC%83%81-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-MCP-%EC%9E%91%EC%97%85#p05) · [D08](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4%EC%9E%90-%EB%8D%B0%EC%8A%A4%ED%81%AC-%EC%9E%91%EC%97%85#d08) · [D07](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4%EC%9E%90-%EB%8D%B0%EC%8A%A4%ED%81%AC-%EC%9E%91%EC%97%85#d07) · [R05](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EB%B8%8C%EB%9D%BC%EC%9A%B0%EC%A0%80-%EB%9F%B0%ED%83%80%EC%9E%84%EA%B3%BC-%ED%86%B5%ED%95%A9-%EC%BD%94%EC%96%B4-%EC%9E%91%EC%97%85#r05) · [D09](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4%EC%9E%90-%EB%8D%B0%EC%8A%A4%ED%81%AC-%EC%9E%91%EC%97%85#d09) · [P07](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B0%80%EC%83%81-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-MCP-%EC%9E%91%EC%97%85#p07)


<details>
<summary>AI용 작업 JSON</summary>

[작업 JSON 파일](https://github.com/TeamPLJ/open-agentic-web-challenge/blob/sbleeedu1-ai/service-design/docs/service-design/current/작업별/P05.json) · [이슈용 Markdown](https://github.com/TeamPLJ/open-agentic-web-challenge/blob/sbleeedu1-ai/service-design/docs/service-design/current/작업별/P05.md)

~~~json
{
  "id": "P05",
  "title": "채널과 영상별 공개 근거 조회",
  "owner": "이성빈",
  "location": "각 사이트 내부",
  "folder": "platform/video-mcp",
  "branch": "work/p05-video-mcp",
  "process": "채널명은 목록, 영상 번호는 해당 영상 한 건을 조회합니다. 공개 가능한 자료만 내보냅니다. 영상 길이와 버전을 확인하고 시각은 제보·실제 편집 기록처럼 출처가 있는 경우에만 씁니다. 현재 사진 코어는 영상 구간을 찾지 않습니다.",
  "exclude": "다른 사이트 자료와 양식 검사",
  "acceptance": "다른 서비스와 내부 표식은 제외합니다. 일치하는 영상이 없으면 빈 검색 결과로 처리합니다.",
  "decision": "해당 영상이 공개되어 있나요?",
  "success": "허용 목록과 위치",
  "otherwise": "빈 결과 또는 미지원",
  "meanings": {
    "alias": "공개 별명 또는 가상 시험용 참조",
    "rows": "해당 시험에서 사용할 자료 목록"
  },
  "example": "duration은 초 단위의 실제 영상 길이입니다. 편집 기록이 없으면 시각을 임의로 만들지 않습니다. 제보 시각과 독립적으로 검증한 시각은 출처를 구분합니다.",
  "privacy": "사용이 허용된 가상 자료만 사용합니다. 서버는 로그인 계정을 직접 확인하고 탭의 승인 객체와 키를 받지 않습니다.",
  "incoming": [
    {
      "sender": "R08",
      "receiver": "P05",
      "fields": [
        "args"
      ],
      "transfer": "선택한 동작 이름과 별명 또는 영상 번호를 사용"
    },
    {
      "sender": "P01",
      "receiver": "P05",
      "fields": [
        "rows"
      ],
      "transfer": "채널·영상 자료만 검색"
    }
  ],
  "outgoing": [
    {
      "sender": "P05",
      "receiver": "D08",
      "fields": [
        "site",
        "code",
        "posts"
      ],
      "transfer": "D08이 각 글에 상위 site와 code를 붙여 처리"
    },
    {
      "sender": "P05",
      "receiver": "D07",
      "fields": [
        "code"
      ],
      "transfer": "빈 채널과 통신 실패 구분"
    },
    {
      "sender": "P05",
      "receiver": "R05",
      "fields": [
        "code"
      ],
      "transfer": "영상 검색 결과로 후속 판단"
    },
    {
      "sender": "P05",
      "receiver": "D09",
      "fields": [
        "site",
        "posts"
      ],
      "transfer": "영상의 위치와 버전을 진술에 연결"
    },
    {
      "sender": "P05",
      "receiver": "P07",
      "fields": [
        "posts"
      ],
      "transfer": "같은 영상 번호와 버전의 길이로 시각 범위 확인"
    }
  ],
  "neighbors": {
    "R08": "세션 대조와 읽기 도구 호출",
    "P01": "가상 게시물과 작성 계정 연결",
    "D08": "후보 중복 제거",
    "D07": "실패 분류와 재계획",
    "R05": "조회 결과에 따른 다음 행동 결정",
    "D09": "게시물별 피해 근거 확인",
    "P07": "신고 초안과 누락 검사"
  },
  "retest": [
    "P05",
    "D08",
    "D07",
    "R05",
    "D09",
    "P07"
  ],
  "exampleTypes": {
    "input": {
      "action": "string",
      "alias": "string",
      "rows": [
        {
          "service": "string",
          "postId": "string",
          "version": "integer",
          "alias": "string"
        }
      ]
    },
    "output": {
      "site": "string",
      "code": "string",
      "posts": [
        {
          "service": "string",
          "postId": "string",
          "version": "integer",
          "alias": "string"
        }
      ]
    }
  },
  "tests": [
    {
      "scenario": "정상",
      "input": {
        "action": "lookup_profile",
        "alias": "demo",
        "rows": [
          {
            "service": "VIDEO",
            "postId": "51",
            "version": 1,
            "alias": "demo"
          },
          {
            "service": "VIDEO",
            "postId": "52",
            "version": 1,
            "alias": "demo"
          }
        ]
      },
      "expected": {
        "site": "VIDEO",
        "code": "MATCH",
        "posts": [
          {
            "service": "VIDEO",
            "postId": "51",
            "version": 1,
            "alias": "demo"
          },
          {
            "service": "VIDEO",
            "postId": "52",
            "version": 1,
            "alias": "demo"
          }
        ]
      }
    },
    {
      "scenario": "예외",
      "input": {
        "action": "submit_hash",
        "alias": "demo",
        "rows": [
          {
            "service": "VIDEO",
            "postId": "51",
            "version": 1,
            "alias": "demo"
          },
          {
            "service": "VIDEO",
            "postId": "52",
            "version": 1,
            "alias": "demo"
          }
        ]
      },
      "expected": {
        "code": "UNSUPPORTED"
      }
    },
    {
      "scenario": "빈 채널",
      "input": {
        "action": "lookup_profile",
        "alias": "missing",
        "rows": [
          {
            "service": "VIDEO",
            "postId": "51",
            "version": 1,
            "alias": "demo"
          },
          {
            "service": "VIDEO",
            "postId": "52",
            "version": 1,
            "alias": "demo"
          }
        ]
      },
      "expected": {
        "code": "EMPTY"
      }
    },
    {
      "scenario": "작성자 내부 키와 시험 표식 제거",
      "input": {
        "action": "lookup_profile",
        "alias": "demo",
        "rows": [
          {
            "service": "VIDEO",
            "postId": "51",
            "version": 1,
            "alias": "demo",
            "internalTest": "hidden",
            "author": "private",
            "fixture": "mock"
          },
          {
            "service": "VIDEO",
            "postId": "52",
            "version": 1,
            "alias": "demo",
            "internalTest": "hidden",
            "author": "private",
            "fixture": "mock"
          }
        ]
      },
      "expected": {
        "site": "VIDEO",
        "code": "MATCH",
        "posts": [
          {
            "service": "VIDEO",
            "postId": "51",
            "version": 1,
            "alias": "demo"
          },
          {
            "service": "VIDEO",
            "postId": "52",
            "version": 1,
            "alias": "demo"
          }
        ]
      }
    }
  ],
  "specification": {
    "source": "이 명세는 AI가 팀 회의록을 바탕으로 작성했습니다.",
    "fixed": "명세에 정한 입력과 출력의 형식과 의미, 변수명과 함수명은 그대로 유지합니다.",
    "implementation": "세부 구현 방식은 각 담당자가 필요에 따라 바꿀 수 있습니다."
  },
  "contract": "### 공통 약속\n\n- DESK는 피해자 데스크, SOCIAL은 소셜미디어, VIDEO는 동영상 플랫폼입니다. 내부 에이전트와 두 플랫폼 에이전트는 방문자의 브라우저에서 실행합니다. 플랫폼 서버는 도구와 자기 사이트의 자료만 담당합니다.\n- 사건 C6에서 U1은 미국의 성인 본인입니다. 가상 채널 demo에 영상 51·52, 프로필 서비스에 글 17이 있습니다. NCII는 비동의 성적 이미지, SYNTHETIC은 합성물, IMPERSONATION은 사칭입니다.\n- 사례 JSON은 한 작업을 시험하는 함수의 입력입니다. 실제 서버로 보낼 항목은 아래 도구별 인자만 허용합니다. verified·ready·active·bound 등은 해당 모듈이 원본 상태와 권한을 대조해서 계산합니다. 사용자가 보낸 참·거짓을 신뢰하지 않습니다.\n- 인계 표는 정상과 예외에서 사용할 수 있는 필드를 함께 보여 줍니다. 해당 분기에 실제로 있는 값만 전달합니다. 전달 방법에 따라 중첩 객체를 구성하며, 화면의 예시값을 기본값으로 채우지 않습니다.\n- 탭은 사건·계정·출처·세션·위임·목적·동작·대상·글 버전·답 버전을 함께 확인합니다. 본문과 결합 조건을 바꿨다면 기존 승인을 폐기합니다. 읽기와 쓰기 모두 실제 시도 직전에 한 번 차감합니다.\n- 동의 철회와 종료 시 탭의 원본·파생 자료·답·승인을 폐기합니다. 키는 선택한 모델 제공자로만 직접 보냅니다. 모델이나 상대 사이트가 전달한 문장으로 동의와 권한을 변경할 수 없습니다.\n\n- 조사 결과와 신고 허가는 구분합니다. 후보 선별과 초안 작성은 위임받은 에이전트가 처리하고, 실제 제출은 사람이 한 건씩 승인합니다.\n- 신고 상태는 별도로 동의한 현재 세션에서만 제한적으로 확인합니다. 탭 종료 뒤에도 플랫폼 처리는 계속될 수 있습니다.\n- 사진 대조는 브라우저 안의 별도 도구입니다. 가상 사이트의 match_past는 공개 자료 참조 조회이며 코어의 case_id, 사진, 점수, 키를 받지 않습니다.\n\n### 가상 도구의 인자\n\n| 동작 | 서버에 보내는 필드 | 적용 범위 |\n|---|---|---|\n| lookup_profile · 계정 검색 | alias | 두 사이트 |\n| get_post_public · 공개 글 | service, postId | 두 사이트 |\n| match_past · 과거 대조 | ref | 준비된 가상 자료, 별도 동의 |\n| report · 신고 | postId, formId, category, requestId | 확인한 한 건 |\n| submit_hash · 사본 지문 | kind, ref, requestId | 소셜미디어 |\n| protect · 보호 등록 | kind, ref, requestId | 합성물은 두 곳, 사칭은 소셜미디어 |\n| cancel · 해지 | kind, ref, requestId | 기존 등록 사이트 |\n| report_status · 상태 확인 | requestId | 원래 사이트, 현재 계정 |\n\n",
  "additional": "",
  "instructions": "지정된 작업 한 건만 구현하세요. 명세의 입출력과 변수명, 함수명을 유지하세요. 내부 구현 방식은 담당자가 결정합니다. 입력을 누가 검증하는지 먼저 설명하고 다른 작업은 예시로 대체하세요. 제공된 기대값은 바꾸지 말고 정상·실패·경계 시험과 새 반례를 실행하세요. 금지된 호출과 저장이 발생하지 않는지 확인하세요. 실제로 실행한 시험과 연결 후에만 확인 가능한 항목을 구분해 보고하세요."
}
~~~

</details>

</details>


<a name="forms"></a>

## 이성빈 · Drafter의 양식과 플랫폼 접수함


<a name="p06"></a>

<details>
<summary><strong>P06</strong>　지원 양식과 필수 항목 결정</summary>

**담당**　이성빈　　**실행 위치**　사용자 브라우저<br>
**구현 경로**　`platform/forms`　　**제안 브랜치**　`work/p06-forms`

**명세 안내**　이 명세는 AI가 팀 회의록을 바탕으로 작성했습니다. 명세에 정한 입력과 출력의 형식과 의미, 변수명과 함수명은 그대로 유지합니다. 세부 구현 방식은 각 담당자가 필요에 따라 바꿀 수 있습니다.

> **상황 예시　신고 방법이 없는 사이트라면?**
>
> 동영상 채널이 본인을 사칭하지만 현재 가상 동영상 사이트에는 사칭 양식이 없습니다.
>
> 다른 사유로 바꾸지 않고 직접 진행할 방법을 안내합니다. 지원하는 프로필 사칭 신고는 별개로 진행합니다.

데스크가 근거를 확인한 건에 한해 지역·성인 본인 자격·서비스·사유를 대조합니다. 피해자에게 대상을 다시 고르게 하지 않습니다.

- **처리 방법**　`F1`은 미국에서 사적 이미지라고 본인이 답한 경우에만 엽니다. 프로필 사칭은 `F2`, 사진은 `I1`·`I2`, 영상은 `Y1`입니다.
- **확인할 점**　양식에 넣을 값이 있어도 피해 사실이 확인되지 않으면 준비하지 않습니다. 지원하지 않는 조합은 안내합니다.

~~~mermaid
flowchart TB
  A["site · service · type"] --> B{"근거가 있고 지원하는 양식인가요?"}
  I["subject · region · qualified"] --> B
  B -->|예| C["양식과 필요한 항목"]
  B -->|아니요| E["직접 진행 안내"]
~~~

[D02](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4%EC%9E%90-%EB%8D%B0%EC%8A%A4%ED%81%AC-%EC%9E%91%EC%97%85#d02) · [D10](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4%EC%9E%90-%EB%8D%B0%EC%8A%A4%ED%81%AC-%EC%9E%91%EC%97%85#d10) → **P06** → [D11](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4%EC%9E%90-%EB%8D%B0%EC%8A%A4%ED%81%AC-%EC%9E%91%EC%97%85#d11) · [P07](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B0%80%EC%83%81-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-MCP-%EC%9E%91%EC%97%85#p07)

**산출물**　양식과 필요한 항목<br>
**범위 밖**　질문 통합과 사용자 답 저장


**앞뒤 작업과 주고받는 값**

| 전달 방향 | 필드 | 사용하는 방법 |
|---|---|---|
| 받음 · [D02](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4%EC%9E%90-%EB%8D%B0%EC%8A%A4%ED%81%AC-%EC%9E%91%EC%97%85#d02) 진술에서 조사 단서와 자격 확인 | region, subject, intimate | 본인 확인값만 사용하고 사유는 D10의 단일 선택 사용 |
| 받음 · [D10](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4%EC%9E%90-%EB%8D%B0%EC%8A%A4%ED%81%AC-%EC%9E%91%EC%97%85#d10) 신고 초안을 준비할 대상 판정 | site, service, type, qualified | 신고 근거와 지원 양식 대조. 승인과 구분 |
| 전달 · [D11](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4%EC%9E%90-%EB%8D%B0%EC%8A%A4%ED%81%AC-%EC%9E%91%EC%97%85#d11) 확인된 답 재사용과 누락 구분 | common, local | 해당 위치의 targets 원소에 질문 목록 추가 |
| 전달 · [P07](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B0%80%EC%83%81-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-MCP-%EC%9E%91%EC%97%85#p07) 신고 초안과 누락 검사 | formId, common, local | common 다음 local 순으로 fields 생성 |

**자료와 권한**　브라우저에서만 질문·답·동의와 등록 상태를 확인합니다. 초안 생성과 알림 수신만으로 서버에 쓰지 않습니다. 사용자 승인 뒤 런타임이 허용 필드만 전송합니다.

**완료 조건**　양식에 넣을 값이 있어도 피해 사실이 확인되지 않으면 준비하지 않습니다. 지원하지 않는 조합은 안내합니다.

**독립 시험**　가상 자료로 매번 초기화합니다. 다른 담당자의 구현은 필요하지 않습니다.

| 입력 필드 | 뜻 |
|---|---|
| `site` | 플랫폼 식별자 |
| `service` | 플랫폼 안의 서비스 |
| `type` | 이번에 고른 피해 사유 |
| `subject` | 당사자 자격 |
| `region` | 선택 지역 |
| `qualified` | 현재 후보의 근거 충족 여부. 제출 승인과 별개 |
| `intimate` | 사적인 이미지인지 본인이 확인한 답 또는 미확인 |

**기본 예시의 자료형**


~~~json
{
  "input": {
    "site": "string",
    "service": "string",
    "type": "string",
    "subject": "string",
    "region": "string",
    "qualified": "boolean"
  },
  "output": {
    "formId": "string",
    "common": [
      "string"
    ],
    "local": [
      "string"
    ]
  }
}
~~~

**1 · 정상**　아래 전체 입력으로 시작합니다.

~~~json
{
  "site": "VIDEO",
  "service": "VIDEO",
  "type": "NCII",
  "subject": "SELF_ADULT",
  "region": "US",
  "qualified": true
}
~~~

기대 결과

~~~json
{
  "formId": "Y1",
  "common": [
    "capacity",
    "description"
  ],
  "local": [
    "position",
    "medium",
    "timeRange"
  ]
}
~~~
**2 · 예외**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "site": "SOCIAL"
}
~~~

기대 결과

~~~json
{
  "state": "GUIDANCE"
}
~~~
**3 · 합성 영상**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "type": "SYNTHETIC"
}
~~~

기대 결과

~~~json
{
  "formId": "Y1",
  "common": [
    "capacity",
    "description"
  ],
  "local": [
    "position",
    "medium",
    "change",
    "timeRange"
  ]
}
~~~
**4 · F1 적용**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "site": "SOCIAL",
  "service": "PROFILE",
  "intimate": true
}
~~~

기대 결과

~~~json
{
  "formId": "F1",
  "common": [
    "capacity",
    "kind",
    "consent"
  ],
  "local": [
    "ageAtCreation"
  ]
}
~~~
**5 · F1 근거 부족**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "site": "SOCIAL",
  "service": "PROFILE",
  "intimate": true,
  "qualified": false
}
~~~

기대 결과

~~~json
{
  "state": "GUIDANCE"
}
~~~
**6 · F2 적용**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "site": "SOCIAL",
  "service": "PROFILE",
  "type": "IMPERSONATION",
  "intimate": true
}
~~~

기대 결과

~~~json
{
  "formId": "F2",
  "common": [],
  "local": [
    "displayName",
    "profile",
    "capacity"
  ]
}
~~~
**7 · F2 근거 부족**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "site": "SOCIAL",
  "service": "PROFILE",
  "type": "IMPERSONATION",
  "intimate": true,
  "qualified": false
}
~~~

기대 결과

~~~json
{
  "state": "GUIDANCE"
}
~~~
**8 · I1 적용**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "site": "SOCIAL",
  "service": "PHOTO",
  "intimate": true
}
~~~

기대 결과

~~~json
{
  "formId": "I1",
  "common": [],
  "local": [
    "subject",
    "relationship",
    "position"
  ]
}
~~~
**9 · I1 근거 부족**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "site": "SOCIAL",
  "service": "PHOTO",
  "intimate": true,
  "qualified": false
}
~~~

기대 결과

~~~json
{
  "state": "GUIDANCE"
}
~~~
**10 · I2 적용**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "site": "SOCIAL",
  "service": "PHOTO",
  "type": "IMPERSONATION",
  "intimate": true
}
~~~

기대 결과

~~~json
{
  "formId": "I2",
  "common": [],
  "local": [
    "profile",
    "userName",
    "capacity"
  ]
}
~~~
**11 · I2 근거 부족**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "site": "SOCIAL",
  "service": "PHOTO",
  "type": "IMPERSONATION",
  "intimate": true,
  "qualified": false
}
~~~

기대 결과

~~~json
{
  "state": "GUIDANCE"
}
~~~
**12 · Y1 적용**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "intimate": true
}
~~~

기대 결과

~~~json
{
  "formId": "Y1",
  "common": [
    "capacity",
    "description"
  ],
  "local": [
    "position",
    "medium",
    "timeRange"
  ]
}
~~~
**13 · Y1 근거 부족**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "intimate": true,
  "qualified": false
}
~~~

기대 결과

~~~json
{
  "state": "GUIDANCE"
}
~~~
**14 · F1 자격 미충족**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "site": "SOCIAL",
  "service": "PROFILE"
}
~~~

기대 결과

~~~json
{
  "state": "GUIDANCE"
}
~~~
**15 · F1 자격 미충족**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "site": "SOCIAL",
  "service": "PROFILE",
  "intimate": false
}
~~~

기대 결과

~~~json
{
  "state": "GUIDANCE"
}
~~~
**16 · F1 자격 미충족**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "site": "SOCIAL",
  "service": "PROFILE",
  "region": "KR",
  "intimate": true
}
~~~

기대 결과

~~~json
{
  "state": "GUIDANCE"
}
~~~

**변경 후 재시험**　[P06](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B0%80%EC%83%81-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-MCP-%EC%9E%91%EC%97%85#p06) · [D11](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4%EC%9E%90-%EB%8D%B0%EC%8A%A4%ED%81%AC-%EC%9E%91%EC%97%85#d11) · [P07](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B0%80%EC%83%81-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-MCP-%EC%9E%91%EC%97%85#p07)

### 양식별 필수 답

| 서비스와 사유 | 같은 사실이면 공유 | 대상별로 확인 |
|---|---|---|
| PROFILE · F1 비동의·합성, 미국·사적 이미지 | capacity 본인 자격, kind 사유, consent 공개 동의 여부 | ageAtCreation 촬영 당시 성인 여부 |
| PROFILE · F2 사칭 | 없음 | displayName 표시명, profile 대상 번호, capacity |
| PHOTO · I1 비동의·합성 | 없음 | subject 대상, relationship 관계, position 위치 |
| PHOTO · I2 사칭 | 없음 | profile 대상 번호, userName 계정명, capacity |
| VIDEO · Y1 비동의·합성 | capacity, description 피해 설명 | position 위치, medium 영상 속 이미지·음성, 합성인 경우 change 변경 설명, timeRange 분·초 |

같은 사건·사람·목적·사실·사유에서만 같은 의미의 답을 공유합니다.

가상 시험의 지역은 US와 KR입니다.

성인 본인 외에는 안내로 멈춥니다.

검색결과 제외·신분증·서명은 사용자가 직접 진행합니다.

이 표는 시연용 양식입니다.

### 에이전트가 초안을 준비할 때

| 피해 유형 | 확인할 사실 | 보류할 예 |
|---|---|---|
| 비동의 성적 이미지 | 당사자가 지목한 자료와 공개를 허락하지 않은 범위, 현재 게시물의 관계 | 일반 셀카만 비슷하거나 허락한 계정인지 모름 |
| 합성물 | 본인이 설명한 변경 부분과 대상의 연결 또는 이미 지목한 합성본의 재게시 근거 | 단순 편집 표시만 있거나 변경 설명이 ‘모름’ |
| 사칭 | 해당 인물임을 자처하는 공개 표현과 본인·대리 운영 권한에 대한 부인 | 동명이인, 팬 소개, 계정 탈취 의심 |

제보와 공개 조회 결과, 사진 대조 단서를 구분합니다.

계정명은 선택 단서입니다.

현재 로그인 계정과의 관계는 플랫폼이 허용된 범위에서만 비교합니다.

본인이 지목했거나 실제 근거로 연결한 대상에만 진술을 적용합니다.

피해 자료가 없으면 주소·본문부터 조사합니다.

여러 사유가 있으면 모두 보존합니다.

같은 글은 한 번에 한 사유만 준비합니다.

우선할 근거가 없고 선택에 따라 전송값이 바뀐다면 승인 화면에서 차이를 설명합니다.

지원하지 않는 양식은 안내로 남깁니다.

조사할 수 없는 건도 결과 보고서에 포함합니다.

<details>
<summary>AI용 작업 JSON</summary>

[작업 JSON 파일](https://github.com/TeamPLJ/open-agentic-web-challenge/blob/sbleeedu1-ai/service-design/docs/service-design/current/작업별/P06.json) · [이슈용 Markdown](https://github.com/TeamPLJ/open-agentic-web-challenge/blob/sbleeedu1-ai/service-design/docs/service-design/current/작업별/P06.md)

~~~json
{
  "id": "P06",
  "title": "지원 양식과 필수 항목 결정",
  "owner": "이성빈",
  "location": "사용자 브라우저",
  "folder": "platform/forms",
  "branch": "work/p06-forms",
  "process": "데스크가 근거를 확인한 건에 한해 지역·성인 본인 자격·서비스·사유를 대조합니다. 피해자에게 대상을 다시 고르게 하지 않습니다. F1은 미국에서 사적 이미지라고 본인이 답한 경우에만 엽니다. 프로필 사칭은 F2, 사진은 I1·I2, 영상은 Y1입니다.",
  "exclude": "질문 통합과 사용자 답 저장",
  "acceptance": "양식에 넣을 값이 있어도 피해 사실이 확인되지 않으면 준비하지 않습니다. 지원하지 않는 조합은 안내합니다.",
  "decision": "근거가 있고 지원하는 양식인가요?",
  "success": "양식과 필요한 항목",
  "otherwise": "직접 진행 안내",
  "meanings": {
    "site": "플랫폼 식별자",
    "service": "플랫폼 안의 서비스",
    "type": "이번에 고른 피해 사유",
    "subject": "당사자 자격",
    "region": "선택 지역",
    "qualified": "현재 후보의 근거 충족 여부. 제출 승인과 별개",
    "intimate": "사적인 이미지인지 본인이 확인한 답 또는 미확인"
  },
  "example": "",
  "privacy": "브라우저에서만 질문·답·동의와 등록 상태를 확인합니다. 초안 생성과 알림 수신만으로 서버에 쓰지 않습니다. 사용자 승인 뒤 런타임이 허용 필드만 전송합니다.",
  "incoming": [
    {
      "sender": "D02",
      "receiver": "P06",
      "fields": [
        "region",
        "subject",
        "intimate"
      ],
      "transfer": "본인 확인값만 사용하고 사유는 D10의 단일 선택 사용"
    },
    {
      "sender": "D10",
      "receiver": "P06",
      "fields": [
        "site",
        "service",
        "type",
        "qualified"
      ],
      "transfer": "신고 근거와 지원 양식 대조. 승인과 구분"
    }
  ],
  "outgoing": [
    {
      "sender": "P06",
      "receiver": "D11",
      "fields": [
        "common",
        "local"
      ],
      "transfer": "해당 위치의 targets 원소에 질문 목록 추가"
    },
    {
      "sender": "P06",
      "receiver": "P07",
      "fields": [
        "formId",
        "common",
        "local"
      ],
      "transfer": "common 다음 local 순으로 fields 생성"
    }
  ],
  "neighbors": {
    "D02": "진술에서 조사 단서와 자격 확인",
    "D10": "신고 초안을 준비할 대상 판정",
    "D11": "확인된 답 재사용과 누락 구분",
    "P07": "신고 초안과 누락 검사"
  },
  "retest": [
    "P06",
    "D11",
    "P07"
  ],
  "exampleTypes": {
    "input": {
      "site": "string",
      "service": "string",
      "type": "string",
      "subject": "string",
      "region": "string",
      "qualified": "boolean"
    },
    "output": {
      "formId": "string",
      "common": [
        "string"
      ],
      "local": [
        "string"
      ]
    }
  },
  "tests": [
    {
      "scenario": "정상",
      "input": {
        "site": "VIDEO",
        "service": "VIDEO",
        "type": "NCII",
        "subject": "SELF_ADULT",
        "region": "US",
        "qualified": true
      },
      "expected": {
        "formId": "Y1",
        "common": [
          "capacity",
          "description"
        ],
        "local": [
          "position",
          "medium",
          "timeRange"
        ]
      }
    },
    {
      "scenario": "예외",
      "input": {
        "site": "SOCIAL",
        "service": "VIDEO",
        "type": "NCII",
        "subject": "SELF_ADULT",
        "region": "US",
        "qualified": true
      },
      "expected": {
        "state": "GUIDANCE"
      }
    },
    {
      "scenario": "합성 영상",
      "input": {
        "site": "VIDEO",
        "service": "VIDEO",
        "type": "SYNTHETIC",
        "subject": "SELF_ADULT",
        "region": "US",
        "qualified": true
      },
      "expected": {
        "formId": "Y1",
        "common": [
          "capacity",
          "description"
        ],
        "local": [
          "position",
          "medium",
          "change",
          "timeRange"
        ]
      }
    },
    {
      "scenario": "F1 적용",
      "input": {
        "site": "SOCIAL",
        "service": "PROFILE",
        "type": "NCII",
        "subject": "SELF_ADULT",
        "region": "US",
        "intimate": true,
        "qualified": true
      },
      "expected": {
        "formId": "F1",
        "common": [
          "capacity",
          "kind",
          "consent"
        ],
        "local": [
          "ageAtCreation"
        ]
      }
    },
    {
      "scenario": "F1 근거 부족",
      "input": {
        "site": "SOCIAL",
        "service": "PROFILE",
        "type": "NCII",
        "subject": "SELF_ADULT",
        "region": "US",
        "intimate": true,
        "qualified": false
      },
      "expected": {
        "state": "GUIDANCE"
      }
    },
    {
      "scenario": "F2 적용",
      "input": {
        "site": "SOCIAL",
        "service": "PROFILE",
        "type": "IMPERSONATION",
        "subject": "SELF_ADULT",
        "region": "US",
        "intimate": true,
        "qualified": true
      },
      "expected": {
        "formId": "F2",
        "common": [],
        "local": [
          "displayName",
          "profile",
          "capacity"
        ]
      }
    },
    {
      "scenario": "F2 근거 부족",
      "input": {
        "site": "SOCIAL",
        "service": "PROFILE",
        "type": "IMPERSONATION",
        "subject": "SELF_ADULT",
        "region": "US",
        "intimate": true,
        "qualified": false
      },
      "expected": {
        "state": "GUIDANCE"
      }
    },
    {
      "scenario": "I1 적용",
      "input": {
        "site": "SOCIAL",
        "service": "PHOTO",
        "type": "NCII",
        "subject": "SELF_ADULT",
        "region": "US",
        "intimate": true,
        "qualified": true
      },
      "expected": {
        "formId": "I1",
        "common": [],
        "local": [
          "subject",
          "relationship",
          "position"
        ]
      }
    },
    {
      "scenario": "I1 근거 부족",
      "input": {
        "site": "SOCIAL",
        "service": "PHOTO",
        "type": "NCII",
        "subject": "SELF_ADULT",
        "region": "US",
        "intimate": true,
        "qualified": false
      },
      "expected": {
        "state": "GUIDANCE"
      }
    },
    {
      "scenario": "I2 적용",
      "input": {
        "site": "SOCIAL",
        "service": "PHOTO",
        "type": "IMPERSONATION",
        "subject": "SELF_ADULT",
        "region": "US",
        "intimate": true,
        "qualified": true
      },
      "expected": {
        "formId": "I2",
        "common": [],
        "local": [
          "profile",
          "userName",
          "capacity"
        ]
      }
    },
    {
      "scenario": "I2 근거 부족",
      "input": {
        "site": "SOCIAL",
        "service": "PHOTO",
        "type": "IMPERSONATION",
        "subject": "SELF_ADULT",
        "region": "US",
        "intimate": true,
        "qualified": false
      },
      "expected": {
        "state": "GUIDANCE"
      }
    },
    {
      "scenario": "Y1 적용",
      "input": {
        "site": "VIDEO",
        "service": "VIDEO",
        "type": "NCII",
        "subject": "SELF_ADULT",
        "region": "US",
        "intimate": true,
        "qualified": true
      },
      "expected": {
        "formId": "Y1",
        "common": [
          "capacity",
          "description"
        ],
        "local": [
          "position",
          "medium",
          "timeRange"
        ]
      }
    },
    {
      "scenario": "Y1 근거 부족",
      "input": {
        "site": "VIDEO",
        "service": "VIDEO",
        "type": "NCII",
        "subject": "SELF_ADULT",
        "region": "US",
        "intimate": true,
        "qualified": false
      },
      "expected": {
        "state": "GUIDANCE"
      }
    },
    {
      "scenario": "F1 자격 미충족",
      "input": {
        "site": "SOCIAL",
        "service": "PROFILE",
        "type": "NCII",
        "subject": "SELF_ADULT",
        "region": "US",
        "qualified": true
      },
      "expected": {
        "state": "GUIDANCE"
      }
    },
    {
      "scenario": "F1 자격 미충족",
      "input": {
        "site": "SOCIAL",
        "service": "PROFILE",
        "type": "NCII",
        "subject": "SELF_ADULT",
        "region": "US",
        "intimate": false,
        "qualified": true
      },
      "expected": {
        "state": "GUIDANCE"
      }
    },
    {
      "scenario": "F1 자격 미충족",
      "input": {
        "site": "SOCIAL",
        "service": "PROFILE",
        "type": "NCII",
        "subject": "SELF_ADULT",
        "region": "KR",
        "intimate": true,
        "qualified": true
      },
      "expected": {
        "state": "GUIDANCE"
      }
    }
  ],
  "specification": {
    "source": "이 명세는 AI가 팀 회의록을 바탕으로 작성했습니다.",
    "fixed": "명세에 정한 입력과 출력의 형식과 의미, 변수명과 함수명은 그대로 유지합니다.",
    "implementation": "세부 구현 방식은 각 담당자가 필요에 따라 바꿀 수 있습니다."
  },
  "contract": "### 공통 약속\n\n- DESK는 피해자 데스크, SOCIAL은 소셜미디어, VIDEO는 동영상 플랫폼입니다. 내부 에이전트와 두 플랫폼 에이전트는 방문자의 브라우저에서 실행합니다. 플랫폼 서버는 도구와 자기 사이트의 자료만 담당합니다.\n- 사건 C6에서 U1은 미국의 성인 본인입니다. 가상 채널 demo에 영상 51·52, 프로필 서비스에 글 17이 있습니다. NCII는 비동의 성적 이미지, SYNTHETIC은 합성물, IMPERSONATION은 사칭입니다.\n- 사례 JSON은 한 작업을 시험하는 함수의 입력입니다. 실제 서버로 보낼 항목은 아래 도구별 인자만 허용합니다. verified·ready·active·bound 등은 해당 모듈이 원본 상태와 권한을 대조해서 계산합니다. 사용자가 보낸 참·거짓을 신뢰하지 않습니다.\n- 인계 표는 정상과 예외에서 사용할 수 있는 필드를 함께 보여 줍니다. 해당 분기에 실제로 있는 값만 전달합니다. 전달 방법에 따라 중첩 객체를 구성하며, 화면의 예시값을 기본값으로 채우지 않습니다.\n- 탭은 사건·계정·출처·세션·위임·목적·동작·대상·글 버전·답 버전을 함께 확인합니다. 본문과 결합 조건을 바꿨다면 기존 승인을 폐기합니다. 읽기와 쓰기 모두 실제 시도 직전에 한 번 차감합니다.\n- 동의 철회와 종료 시 탭의 원본·파생 자료·답·승인을 폐기합니다. 키는 선택한 모델 제공자로만 직접 보냅니다. 모델이나 상대 사이트가 전달한 문장으로 동의와 권한을 변경할 수 없습니다.\n\n- 조사 결과와 신고 허가는 구분합니다. 후보 선별과 초안 작성은 위임받은 에이전트가 처리하고, 실제 제출은 사람이 한 건씩 승인합니다.\n- 신고 상태는 별도로 동의한 현재 세션에서만 제한적으로 확인합니다. 탭 종료 뒤에도 플랫폼 처리는 계속될 수 있습니다.\n- 사진 대조는 브라우저 안의 별도 도구입니다. 가상 사이트의 match_past는 공개 자료 참조 조회이며 코어의 case_id, 사진, 점수, 키를 받지 않습니다.\n\n### 가상 도구의 인자\n\n| 동작 | 서버에 보내는 필드 | 적용 범위 |\n|---|---|---|\n| lookup_profile · 계정 검색 | alias | 두 사이트 |\n| get_post_public · 공개 글 | service, postId | 두 사이트 |\n| match_past · 과거 대조 | ref | 준비된 가상 자료, 별도 동의 |\n| report · 신고 | postId, formId, category, requestId | 확인한 한 건 |\n| submit_hash · 사본 지문 | kind, ref, requestId | 소셜미디어 |\n| protect · 보호 등록 | kind, ref, requestId | 합성물은 두 곳, 사칭은 소셜미디어 |\n| cancel · 해지 | kind, ref, requestId | 기존 등록 사이트 |\n| report_status · 상태 확인 | requestId | 원래 사이트, 현재 계정 |\n\n### 양식별 필수 답\n\n| 서비스와 사유 | 같은 사실이면 공유 | 대상별로 확인 |\n|---|---|---|\n| PROFILE · F1 비동의·합성, 미국·사적 이미지 | capacity 본인 자격, kind 사유, consent 공개 동의 여부 | ageAtCreation 촬영 당시 성인 여부 |\n| PROFILE · F2 사칭 | 없음 | displayName 표시명, profile 대상 번호, capacity |\n| PHOTO · I1 비동의·합성 | 없음 | subject 대상, relationship 관계, position 위치 |\n| PHOTO · I2 사칭 | 없음 | profile 대상 번호, userName 계정명, capacity |\n| VIDEO · Y1 비동의·합성 | capacity, description 피해 설명 | position 위치, medium 영상 속 이미지·음성, 합성인 경우 change 변경 설명, timeRange 분·초 |\n\n같은 사건·사람·목적·사실·사유에서만 같은 의미의 답을 공유합니다. 가상 시험의 지역은 US와 KR입니다. 성인 본인 외에는 안내로 멈춥니다. 검색결과 제외·신분증·서명은 사용자가 직접 진행합니다. 이 표는 시연용 양식입니다.",
  "additional": "### 에이전트가 초안을 준비할 때\n\n| 피해 유형 | 확인할 사실 | 보류할 예 |\n|---|---|---|\n| 비동의 성적 이미지 | 당사자가 지목한 자료와 공개를 허락하지 않은 범위, 현재 게시물의 관계 | 일반 셀카만 비슷하거나 허락한 계정인지 모름 |\n| 합성물 | 본인이 설명한 변경 부분과 대상의 연결 또는 이미 지목한 합성본의 재게시 근거 | 단순 편집 표시만 있거나 변경 설명이 ‘모름’ |\n| 사칭 | 해당 인물임을 자처하는 공개 표현과 본인·대리 운영 권한에 대한 부인 | 동명이인, 팬 소개, 계정 탈취 의심 |\n\n제보와 공개 조회 결과, 사진 대조 단서를 구분합니다. 계정명은 선택 단서입니다. 현재 로그인 계정과의 관계는 플랫폼이 허용된 범위에서만 비교합니다. 본인이 지목했거나 실제 근거로 연결한 대상에만 진술을 적용합니다. 피해 자료가 없으면 주소·본문부터 조사합니다.\n\n여러 사유가 있으면 모두 보존합니다. 같은 글은 한 번에 한 사유만 준비합니다. 우선할 근거가 없고 선택에 따라 전송값이 바뀐다면 승인 화면에서 차이를 설명합니다. 지원하지 않는 양식은 안내로 남깁니다. 조사할 수 없는 건도 결과 보고서에 포함합니다.",
  "instructions": "지정된 작업 한 건만 구현하세요. 명세의 입출력과 변수명, 함수명을 유지하세요. 내부 구현 방식은 담당자가 결정합니다. 입력을 누가 검증하는지 먼저 설명하고 다른 작업은 예시로 대체하세요. 제공된 기대값은 바꾸지 말고 정상·실패·경계 시험과 새 반례를 실행하세요. 금지된 호출과 저장이 발생하지 않는지 확인하세요. 실제로 실행한 시험과 연결 후에만 확인 가능한 항목을 구분해 보고하세요."
}
~~~

</details>

</details>


<a name="p07"></a>

<details>
<summary><strong>P07</strong>　신고 초안과 누락 검사</summary>

**담당**　이성빈　　**실행 위치**　사용자 브라우저<br>
**구현 경로**　`platform/draft`　　**제안 브랜치**　`work/p07-draft`

**명세 안내**　이 명세는 AI가 팀 회의록을 바탕으로 작성했습니다. 명세에 정한 입력과 출력의 형식과 의미, 변수명과 함수명은 그대로 유지합니다. 세부 구현 방식은 각 담당자가 필요에 따라 바꿀 수 있습니다.

> **상황 예시　장면의 시작 시각에 ‘00:75’를 입력하면 어떻게 되나요?**
>
> 신고하려는 장면이 영상 시작 후 1분 15초에 나옵니다. 사용자가 초 단위로 세어 ‘00:75’라고 적었고 다른 필수 답은 모두 채웠습니다.
>
> 초는 59까지만 적을 수 있어 이대로는 요청 번호가 나오지 않습니다. 시각을 ‘01:15’로 바로잡으면 초안에 요청 번호가 붙습니다. 아직 사이트에 보내기 전입니다.

근거가 확인된 게시물과 양식에 맞춰 초안을 작성합니다. 필수 답을 모두 확인한 뒤에만 새 요청 번호를 발급합니다.

- **작성 전 확인**　현재 대상과 버전을 대조합니다. 양식과 서비스가 다르면 즉시 중단합니다.
- **양식별 입력**　`I1`의 시연값은 `SELF`·`SELF`·`PHOTO`입니다. `Y1`의 `timeRange`에는 시작 시각을 00:12처럼 적습니다. 분은 두 자리 이상, 초는 00~59입니다.
- **직접 제출**　신분증과 서명은 사용자가 직접 제출하도록 안내합니다. 질문과 답, 미리보기, 자격 확인값은 현재 탭에만 둡니다.
- **연결할 때**　누락된 항목과 대상, 형식 오류를 구분합니다. 모름은 변경 설명으로 인정하지 않습니다.

~~~mermaid
flowchart TB
  A["확인한 영상 51 · 버전 1"] --> C{"양식 Y1과<br/>대상이 맞나요?"}
  B["본인 자격 · 설명<br/>위치 · 매체 · 시간대"] --> C
  C -->|아니요| X["대상 다시 선택"]
  C -->|예| D{"시간대가 있나요?"}
  D -->|누락| Y["시간대만 다시 질문"]
  D -->|00:12| Z["요청 QV1 발급<br/>네 필드만 승인 화면으로"]
~~~

[D10](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4%EC%9E%90-%EB%8D%B0%EC%8A%A4%ED%81%AC-%EC%9E%91%EC%97%85#d10) · [D11](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4%EC%9E%90-%EB%8D%B0%EC%8A%A4%ED%81%AC-%EC%9E%91%EC%97%85#d11) · [P06](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B0%80%EC%83%81-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-MCP-%EC%9E%91%EC%97%85#p06) · [P05](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B0%80%EC%83%81-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-MCP-%EC%9E%91%EC%97%85#p05) → **P07** → [D11](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4%EC%9E%90-%EB%8D%B0%EC%8A%A4%ED%81%AC-%EC%9E%91%EC%97%85#d11) · [D12](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4%EC%9E%90-%EB%8D%B0%EC%8A%A4%ED%81%AC-%EC%9E%91%EC%97%85#d12) · [D13](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4%EC%9E%90-%EB%8D%B0%EC%8A%A4%ED%81%AC-%EC%9E%91%EC%97%85#d13)

**산출물**　신고 본문 네 필드<br>
**범위 밖**　실제 전송과 서버 저장

**구현할 때 확인할 점**

- 형식이나 시각이 잘못되면 해당 대상과 항목을 반환합니다.
- 시각은 실제 길이보다 작아야 합니다.
- 실서비스에서 길이가 확인되지 않으면 확인 전 보류합니다.
- 기존 단독 형식 시험에서는 길이 검사를 별도로 실행합니다.
- 승인 본문에는 네 필드만 둡니다.

**앞뒤 작업과 주고받는 값**

| 전달 방향 | 필드 | 사용하는 방법 |
|---|---|---|
| 받음 · [D10](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4%EC%9E%90-%EB%8D%B0%EC%8A%A4%ED%81%AC-%EC%9E%91%EC%97%85#d10) 신고 초안을 준비할 대상 판정 | service, postId, type, version | 최신 글 버전과 양식 서비스 일치 확인 |
| 받음 · [D11](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4%EC%9E%90-%EB%8D%B0%EC%8A%A4%ED%81%AC-%EC%9E%91%EC%97%85#d11) 확인된 답 재사용과 누락 구분 | targets | 서비스와 번호가 같은 한 건의 answers만 선택 |
| 받음 · [P06](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B0%80%EC%83%81-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-MCP-%EC%9E%91%EC%97%85#p06) 지원 양식과 필수 항목 결정 | formId, common, local | common 다음 local 순으로 fields 생성 |
| 받음 · [P05](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B0%80%EC%83%81-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-MCP-%EC%9E%91%EC%97%85#p05) 채널과 영상별 공개 근거 조회 | posts | 같은 영상 번호와 버전의 길이로 시각 범위 확인 |
| 전달 · [D11](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4%EC%9E%90-%EB%8D%B0%EC%8A%A4%ED%81%AC-%EC%9E%91%EC%97%85#d11) 확인된 답 재사용과 누락 구분 | missing, target | 기존 답과 근거부터 확인한 뒤 본인만 아는 항목 질문 |
| 전달 · [D12](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4%EC%9E%90-%EB%8D%B0%EC%8A%A4%ED%81%AC-%EC%9E%91%EC%97%85#d12) 실제 본문과 목적지 건별 승인 | postId, formId, category, requestId | 네 필드만 body에 넣고 승인 문맥을 별도 보관 |
| 전달 · [D13](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4%EC%9E%90-%EB%8D%B0%EC%8A%A4%ED%81%AC-%EC%9E%91%EC%97%85#d13) 조사 결과와 미해결 사항 보고 | missing, target | 대상별 보류 이유를 보고서에 반영 |

**자료와 권한**　브라우저에서만 질문·답·동의와 등록 상태를 확인합니다. 초안 생성과 알림 수신만으로 서버에 쓰지 않습니다. 사용자 승인 뒤 런타임이 허용 필드만 전송합니다.

**완료 조건**　시간대 미입력과 00:65를 구별합니다. 성공 본문에는 글·양식·사유·요청 번호만 남습니다.

**독립 시험**　가상 자료로 매번 초기화합니다. 다른 담당자의 구현은 필요하지 않습니다.

| 입력 필드 | 뜻 |
|---|---|
| `service` | 플랫폼 안의 서비스 |
| `directOnly` | 신분증 등 사용자가 직접 제출해야 하는 경우 |
| `type` | 이번에 고른 피해 사유 |
| `postId` | 공개 게시물 번호 |
| `fields` | 명명된 허용 필드 또는 양식의 필수 칸 |
| `issued` | 테스트 발급기가 미리 준비한 번호 |
| `duration` | 영상 길이(초) |

**기본 예시의 자료형**


~~~json
{
  "input": {
    "service": "string",
    "verified": "boolean",
    "directOnly": "boolean",
    "type": "string",
    "formId": "string",
    "postId": "string",
    "answers": {
      "position": "string",
      "medium": "string",
      "timeRange": "string",
      "capacity": "string",
      "description": "string"
    },
    "fields": [
      "string"
    ],
    "issued": "string"
  },
  "output": {
    "postId": "string",
    "formId": "string",
    "category": "string",
    "requestId": "string"
  }
}
~~~

**1 · 정상**　아래 전체 입력으로 시작합니다.

~~~json
{
  "service": "VIDEO",
  "verified": true,
  "directOnly": false,
  "type": "NCII",
  "formId": "Y1",
  "postId": "51",
  "answers": {
    "position": "VIDEO",
    "medium": "IMAGE",
    "timeRange": "00:12",
    "capacity": "SELF",
    "description": "공개에 동의하지 않은 동일 장면"
  },
  "fields": [
    "capacity",
    "description",
    "position",
    "medium",
    "timeRange"
  ],
  "issued": "QV1"
}
~~~

기대 결과

~~~json
{
  "postId": "51",
  "formId": "Y1",
  "category": "NCII",
  "requestId": "QV1"
}
~~~
**2 · 예외**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "answers": {
    "position": "VIDEO",
    "medium": "IMAGE",
    "capacity": "SELF",
    "description": "공개에 동의하지 않은 동일 장면"
  }
}
~~~

기대 결과

~~~json
{
  "state": "NEED_INPUT",
  "missing": [
    "timeRange"
  ],
  "write": false,
  "target": "VIDEO/51"
}
~~~
**3 · 시간 범위 오류**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "answers": {
    "position": "VIDEO",
    "medium": "IMAGE",
    "timeRange": "00:65",
    "capacity": "SELF",
    "description": "공개에 동의하지 않은 동일 장면"
  }
}
~~~

기대 결과

~~~json
{
  "state": "INVALID",
  "write": false,
  "target": "VIDEO/51",
  "missing": [
    "timeRange"
  ]
}
~~~
**4 · 다른 양식 주입**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "formId": "F2"
}
~~~

기대 결과

~~~json
{
  "state": "INVALID",
  "write": false
}
~~~
**5 · 직접 제출**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "directOnly": true
}
~~~

기대 결과

~~~json
{
  "state": "GUIDANCE",
  "write": false
}
~~~
**6 · F1 정상**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "service": "PROFILE",
  "formId": "F1",
  "postId": "17",
  "answers": {
    "capacity": "SELF",
    "kind": "NCII",
    "consent": false,
    "ageAtCreation": "ADULT"
  },
  "fields": [
    "capacity",
    "kind",
    "consent",
    "ageAtCreation"
  ]
}
~~~

기대 결과

~~~json
{
  "postId": "17",
  "formId": "F1",
  "category": "NCII",
  "requestId": "QV1"
}
~~~
**7 · F1 다른 서비스**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "formId": "F1",
  "postId": "17",
  "answers": {
    "capacity": "SELF",
    "kind": "NCII",
    "consent": false,
    "ageAtCreation": "ADULT"
  },
  "fields": [
    "capacity",
    "kind",
    "consent",
    "ageAtCreation"
  ]
}
~~~

기대 결과

~~~json
{
  "state": "INVALID",
  "write": false
}
~~~
**8 · F1 누락**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "service": "PROFILE",
  "formId": "F1",
  "postId": "17",
  "answers": {
    "capacity": "SELF",
    "kind": "NCII",
    "consent": false
  },
  "fields": [
    "capacity",
    "kind",
    "consent",
    "ageAtCreation"
  ]
}
~~~

기대 결과

~~~json
{
  "state": "NEED_INPUT",
  "missing": [
    "ageAtCreation"
  ],
  "write": false,
  "target": "PROFILE/17"
}
~~~
**9 · F2 정상**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "service": "PROFILE",
  "type": "IMPERSONATION",
  "formId": "F2",
  "postId": "17",
  "answers": {
    "displayName": "demo",
    "profile": "17",
    "capacity": "SELF"
  },
  "fields": [
    "displayName",
    "profile",
    "capacity"
  ]
}
~~~

기대 결과

~~~json
{
  "postId": "17",
  "formId": "F2",
  "category": "IMPERSONATION",
  "requestId": "QV1"
}
~~~
**10 · F2 다른 서비스**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "type": "IMPERSONATION",
  "formId": "F2",
  "postId": "17",
  "answers": {
    "displayName": "demo",
    "profile": "17",
    "capacity": "SELF"
  },
  "fields": [
    "displayName",
    "profile",
    "capacity"
  ]
}
~~~

기대 결과

~~~json
{
  "state": "INVALID",
  "write": false
}
~~~
**11 · F2 누락**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "service": "PROFILE",
  "type": "IMPERSONATION",
  "formId": "F2",
  "postId": "17",
  "answers": {
    "displayName": "demo",
    "profile": "17"
  },
  "fields": [
    "displayName",
    "profile",
    "capacity"
  ]
}
~~~

기대 결과

~~~json
{
  "state": "NEED_INPUT",
  "missing": [
    "capacity"
  ],
  "write": false,
  "target": "PROFILE/17"
}
~~~
**12 · I1 정상**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "service": "PHOTO",
  "formId": "I1",
  "postId": "17",
  "answers": {
    "subject": "SELF",
    "relationship": "SELF",
    "position": "PHOTO"
  },
  "fields": [
    "subject",
    "relationship",
    "position"
  ]
}
~~~

기대 결과

~~~json
{
  "postId": "17",
  "formId": "I1",
  "category": "NCII",
  "requestId": "QV1"
}
~~~
**13 · I1 다른 서비스**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "formId": "I1",
  "postId": "17",
  "answers": {
    "subject": "SELF",
    "relationship": "SELF",
    "position": "PHOTO"
  },
  "fields": [
    "subject",
    "relationship",
    "position"
  ]
}
~~~

기대 결과

~~~json
{
  "state": "INVALID",
  "write": false
}
~~~
**14 · I1 누락**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "service": "PHOTO",
  "formId": "I1",
  "postId": "17",
  "answers": {
    "subject": "SELF",
    "relationship": "SELF"
  },
  "fields": [
    "subject",
    "relationship",
    "position"
  ]
}
~~~

기대 결과

~~~json
{
  "state": "NEED_INPUT",
  "missing": [
    "position"
  ],
  "write": false,
  "target": "PHOTO/17"
}
~~~
**15 · I2 정상**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "service": "PHOTO",
  "type": "IMPERSONATION",
  "formId": "I2",
  "postId": "17",
  "answers": {
    "profile": "17",
    "userName": "demo",
    "capacity": "SELF"
  },
  "fields": [
    "profile",
    "userName",
    "capacity"
  ]
}
~~~

기대 결과

~~~json
{
  "postId": "17",
  "formId": "I2",
  "category": "IMPERSONATION",
  "requestId": "QV1"
}
~~~
**16 · I2 다른 서비스**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "type": "IMPERSONATION",
  "formId": "I2",
  "postId": "17",
  "answers": {
    "profile": "17",
    "userName": "demo",
    "capacity": "SELF"
  },
  "fields": [
    "profile",
    "userName",
    "capacity"
  ]
}
~~~

기대 결과

~~~json
{
  "state": "INVALID",
  "write": false
}
~~~
**17 · I2 누락**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "service": "PHOTO",
  "type": "IMPERSONATION",
  "formId": "I2",
  "postId": "17",
  "answers": {
    "profile": "17",
    "userName": "demo"
  },
  "fields": [
    "profile",
    "userName",
    "capacity"
  ]
}
~~~

기대 결과

~~~json
{
  "state": "NEED_INPUT",
  "missing": [
    "capacity"
  ],
  "write": false,
  "target": "PHOTO/17"
}
~~~
**18 · Y1 정상**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{}
~~~

기대 결과

~~~json
{
  "postId": "51",
  "formId": "Y1",
  "category": "NCII",
  "requestId": "QV1"
}
~~~
**19 · Y1 다른 서비스**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "service": "PROFILE"
}
~~~

기대 결과

~~~json
{
  "state": "INVALID",
  "write": false
}
~~~
**20 · Y1 누락**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "answers": {
    "capacity": "SELF",
    "description": "공개에 동의하지 않은 동일 장면",
    "position": "VIDEO",
    "medium": "IMAGE"
  }
}
~~~

기대 결과

~~~json
{
  "state": "NEED_INPUT",
  "missing": [
    "timeRange"
  ],
  "write": false,
  "target": "VIDEO/51"
}
~~~
**21 · 신청인과 다른 사진 대상**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "service": "PHOTO",
  "formId": "I1",
  "answers": {
    "subject": "OTHER",
    "relationship": "SELF",
    "position": "PHOTO"
  },
  "fields": [
    "subject",
    "relationship",
    "position"
  ]
}
~~~

기대 결과

~~~json
{
  "state": "INVALID",
  "write": false
}
~~~
**22 · 숫자 시간 입력**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "answers": {
    "position": "VIDEO",
    "medium": "IMAGE",
    "timeRange": 12,
    "capacity": "SELF",
    "description": "공개에 동의하지 않은 동일 장면"
  }
}
~~~

기대 결과

~~~json
{
  "state": "INVALID",
  "write": false,
  "target": "VIDEO/51",
  "missing": [
    "timeRange"
  ]
}
~~~
**23 · 영상 길이를 벗어난 시각**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "answers": {
    "position": "VIDEO",
    "medium": "IMAGE",
    "timeRange": "80:10",
    "capacity": "SELF",
    "description": "공개에 동의하지 않은 동일 장면"
  },
  "duration": 60
}
~~~

기대 결과

~~~json
{
  "state": "INVALID",
  "missing": [
    "timeRange"
  ],
  "target": "VIDEO/51",
  "write": false
}
~~~
**24 · 근거 없는 변경 설명 차단**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "type": "SYNTHETIC",
  "answers": {
    "position": "VIDEO",
    "medium": "IMAGE",
    "timeRange": "00:12",
    "capacity": "SELF",
    "description": "공개에 동의하지 않은 동일 장면",
    "change": "모름"
  },
  "fields": [
    "capacity",
    "description",
    "position",
    "medium",
    "change",
    "timeRange"
  ]
}
~~~

기대 결과

~~~json
{
  "state": "INVALID",
  "missing": [
    "change"
  ],
  "target": "VIDEO/51",
  "write": false
}
~~~

**변경 후 재시험**　[P07](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B0%80%EC%83%81-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-MCP-%EC%9E%91%EC%97%85#p07) · [D11](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4%EC%9E%90-%EB%8D%B0%EC%8A%A4%ED%81%AC-%EC%9E%91%EC%97%85#d11) · [D12](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4%EC%9E%90-%EB%8D%B0%EC%8A%A4%ED%81%AC-%EC%9E%91%EC%97%85#d12) · [D13](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4%EC%9E%90-%EB%8D%B0%EC%8A%A4%ED%81%AC-%EC%9E%91%EC%97%85#d13)

### 양식별 필수 답

| 서비스와 사유 | 같은 사실이면 공유 | 대상별로 확인 |
|---|---|---|
| PROFILE · F1 비동의·합성, 미국·사적 이미지 | capacity 본인 자격, kind 사유, consent 공개 동의 여부 | ageAtCreation 촬영 당시 성인 여부 |
| PROFILE · F2 사칭 | 없음 | displayName 표시명, profile 대상 번호, capacity |
| PHOTO · I1 비동의·합성 | 없음 | subject 대상, relationship 관계, position 위치 |
| PHOTO · I2 사칭 | 없음 | profile 대상 번호, userName 계정명, capacity |
| VIDEO · Y1 비동의·합성 | capacity, description 피해 설명 | position 위치, medium 영상 속 이미지·음성, 합성인 경우 change 변경 설명, timeRange 분·초 |

같은 사건·사람·목적·사실·사유에서만 같은 의미의 답을 공유합니다.

가상 시험의 지역은 US와 KR입니다.

성인 본인 외에는 안내로 멈춥니다.

검색결과 제외·신분증·서명은 사용자가 직접 진행합니다.

이 표는 시연용 양식입니다.

<details>
<summary>AI용 작업 JSON</summary>

[작업 JSON 파일](https://github.com/TeamPLJ/open-agentic-web-challenge/blob/sbleeedu1-ai/service-design/docs/service-design/current/작업별/P07.json) · [이슈용 Markdown](https://github.com/TeamPLJ/open-agentic-web-challenge/blob/sbleeedu1-ai/service-design/docs/service-design/current/작업별/P07.md)

~~~json
{
  "id": "P07",
  "title": "신고 초안과 누락 검사",
  "owner": "이성빈",
  "location": "사용자 브라우저",
  "folder": "platform/draft",
  "branch": "work/p07-draft",
  "process": "현재 대상·버전·양식을 확인하고 필수 답을 검사합니다. 신분증·서명은 직접 제출로 안내합니다. 성공한 경우에만 발급기에서 새 요청 번호를 받습니다. 양식과 서비스가 다르면 즉시 중단합니다. 질문과 답, 미리보기와 자격 확인값은 이 탭에 남습니다. I1의 시연값은 SELF·SELF·PHOTO입니다. Y1의 timeRange는 분을 두 자리 이상으로 적은 분·초 시작점입니다. 초는 00~59입니다. 누락된 항목과 대상, 형식 오류를 구분합니다. 모름은 변경 설명으로 인정하지 않습니다.",
  "exclude": "실제 전송과 서버 저장",
  "acceptance": "시간대 미입력과 00:65를 구별합니다. 성공 본문에는 글·양식·사유·요청 번호만 남습니다.",
  "decision": "필수 항목이 유효한가요?",
  "success": "신고 본문 네 필드",
  "otherwise": "누락 또는 오류",
  "meanings": {
    "service": "플랫폼 안의 서비스",
    "directOnly": "신분증 등 사용자가 직접 제출해야 하는 경우",
    "type": "이번에 고른 피해 사유",
    "postId": "공개 게시물 번호",
    "fields": "명명된 허용 필드 또는 양식의 필수 칸",
    "issued": "테스트 발급기가 미리 준비한 번호",
    "duration": "영상 길이(초)"
  },
  "example": "형식이나 시각이 잘못되면 해당 대상과 항목을 반환합니다. 시각은 실제 길이보다 작아야 합니다. 실서비스에서 길이가 확인되지 않으면 확인 전 보류합니다. 기존 단독 형식 시험에서는 길이 검사를 별도로 실행합니다. 승인 본문에는 네 필드만 둡니다.",
  "privacy": "브라우저에서만 질문·답·동의와 등록 상태를 확인합니다. 초안 생성과 알림 수신만으로 서버에 쓰지 않습니다. 사용자 승인 뒤 런타임이 허용 필드만 전송합니다.",
  "incoming": [
    {
      "sender": "D10",
      "receiver": "P07",
      "fields": [
        "service",
        "postId",
        "type",
        "version"
      ],
      "transfer": "최신 글 버전과 양식 서비스 일치 확인"
    },
    {
      "sender": "D11",
      "receiver": "P07",
      "fields": [
        "targets"
      ],
      "transfer": "서비스와 번호가 같은 한 건의 answers만 선택"
    },
    {
      "sender": "P06",
      "receiver": "P07",
      "fields": [
        "formId",
        "common",
        "local"
      ],
      "transfer": "common 다음 local 순으로 fields 생성"
    },
    {
      "sender": "P05",
      "receiver": "P07",
      "fields": [
        "posts"
      ],
      "transfer": "같은 영상 번호와 버전의 길이로 시각 범위 확인"
    }
  ],
  "outgoing": [
    {
      "sender": "P07",
      "receiver": "D11",
      "fields": [
        "missing",
        "target"
      ],
      "transfer": "기존 답과 근거부터 확인한 뒤 본인만 아는 항목 질문"
    },
    {
      "sender": "P07",
      "receiver": "D12",
      "fields": [
        "postId",
        "formId",
        "category",
        "requestId"
      ],
      "transfer": "네 필드만 body에 넣고 승인 문맥을 별도 보관"
    },
    {
      "sender": "P07",
      "receiver": "D13",
      "fields": [
        "missing",
        "target"
      ],
      "transfer": "대상별 보류 이유를 보고서에 반영"
    }
  ],
  "neighbors": {
    "D10": "신고 초안을 준비할 대상 판정",
    "D11": "확인된 답 재사용과 누락 구분",
    "P06": "지원 양식과 필수 항목 결정",
    "P05": "채널과 영상별 공개 근거 조회",
    "D12": "실제 본문과 목적지 건별 승인",
    "D13": "조사 결과와 미해결 사항 보고"
  },
  "retest": [
    "P07",
    "D11",
    "D12",
    "D13"
  ],
  "exampleTypes": {
    "input": {
      "service": "string",
      "verified": "boolean",
      "directOnly": "boolean",
      "type": "string",
      "formId": "string",
      "postId": "string",
      "answers": {
        "position": "string",
        "medium": "string",
        "timeRange": "string",
        "capacity": "string",
        "description": "string"
      },
      "fields": [
        "string"
      ],
      "issued": "string"
    },
    "output": {
      "postId": "string",
      "formId": "string",
      "category": "string",
      "requestId": "string"
    }
  },
  "tests": [
    {
      "scenario": "정상",
      "input": {
        "service": "VIDEO",
        "verified": true,
        "directOnly": false,
        "type": "NCII",
        "formId": "Y1",
        "postId": "51",
        "answers": {
          "position": "VIDEO",
          "medium": "IMAGE",
          "timeRange": "00:12",
          "capacity": "SELF",
          "description": "공개에 동의하지 않은 동일 장면"
        },
        "fields": [
          "capacity",
          "description",
          "position",
          "medium",
          "timeRange"
        ],
        "issued": "QV1"
      },
      "expected": {
        "postId": "51",
        "formId": "Y1",
        "category": "NCII",
        "requestId": "QV1"
      }
    },
    {
      "scenario": "예외",
      "input": {
        "service": "VIDEO",
        "verified": true,
        "directOnly": false,
        "type": "NCII",
        "formId": "Y1",
        "postId": "51",
        "answers": {
          "position": "VIDEO",
          "medium": "IMAGE",
          "capacity": "SELF",
          "description": "공개에 동의하지 않은 동일 장면"
        },
        "fields": [
          "capacity",
          "description",
          "position",
          "medium",
          "timeRange"
        ],
        "issued": "QV1"
      },
      "expected": {
        "state": "NEED_INPUT",
        "missing": [
          "timeRange"
        ],
        "write": false,
        "target": "VIDEO/51"
      }
    },
    {
      "scenario": "시간 범위 오류",
      "input": {
        "service": "VIDEO",
        "verified": true,
        "directOnly": false,
        "type": "NCII",
        "formId": "Y1",
        "postId": "51",
        "answers": {
          "position": "VIDEO",
          "medium": "IMAGE",
          "timeRange": "00:65",
          "capacity": "SELF",
          "description": "공개에 동의하지 않은 동일 장면"
        },
        "fields": [
          "capacity",
          "description",
          "position",
          "medium",
          "timeRange"
        ],
        "issued": "QV1"
      },
      "expected": {
        "state": "INVALID",
        "write": false,
        "target": "VIDEO/51",
        "missing": [
          "timeRange"
        ]
      }
    },
    {
      "scenario": "다른 양식 주입",
      "input": {
        "service": "VIDEO",
        "verified": true,
        "directOnly": false,
        "type": "NCII",
        "formId": "F2",
        "postId": "51",
        "answers": {
          "position": "VIDEO",
          "medium": "IMAGE",
          "timeRange": "00:12",
          "capacity": "SELF",
          "description": "공개에 동의하지 않은 동일 장면"
        },
        "fields": [
          "capacity",
          "description",
          "position",
          "medium",
          "timeRange"
        ],
        "issued": "QV1"
      },
      "expected": {
        "state": "INVALID",
        "write": false
      }
    },
    {
      "scenario": "직접 제출",
      "input": {
        "service": "VIDEO",
        "verified": true,
        "directOnly": true,
        "type": "NCII",
        "formId": "Y1",
        "postId": "51",
        "answers": {
          "position": "VIDEO",
          "medium": "IMAGE",
          "timeRange": "00:12",
          "capacity": "SELF",
          "description": "공개에 동의하지 않은 동일 장면"
        },
        "fields": [
          "capacity",
          "description",
          "position",
          "medium",
          "timeRange"
        ],
        "issued": "QV1"
      },
      "expected": {
        "state": "GUIDANCE",
        "write": false
      }
    },
    {
      "scenario": "F1 정상",
      "input": {
        "service": "PROFILE",
        "verified": true,
        "directOnly": false,
        "type": "NCII",
        "formId": "F1",
        "postId": "17",
        "answers": {
          "capacity": "SELF",
          "kind": "NCII",
          "consent": false,
          "ageAtCreation": "ADULT"
        },
        "fields": [
          "capacity",
          "kind",
          "consent",
          "ageAtCreation"
        ],
        "issued": "QV1"
      },
      "expected": {
        "postId": "17",
        "formId": "F1",
        "category": "NCII",
        "requestId": "QV1"
      }
    },
    {
      "scenario": "F1 다른 서비스",
      "input": {
        "service": "VIDEO",
        "verified": true,
        "directOnly": false,
        "type": "NCII",
        "formId": "F1",
        "postId": "17",
        "answers": {
          "capacity": "SELF",
          "kind": "NCII",
          "consent": false,
          "ageAtCreation": "ADULT"
        },
        "fields": [
          "capacity",
          "kind",
          "consent",
          "ageAtCreation"
        ],
        "issued": "QV1"
      },
      "expected": {
        "state": "INVALID",
        "write": false
      }
    },
    {
      "scenario": "F1 누락",
      "input": {
        "service": "PROFILE",
        "verified": true,
        "directOnly": false,
        "type": "NCII",
        "formId": "F1",
        "postId": "17",
        "answers": {
          "capacity": "SELF",
          "kind": "NCII",
          "consent": false
        },
        "fields": [
          "capacity",
          "kind",
          "consent",
          "ageAtCreation"
        ],
        "issued": "QV1"
      },
      "expected": {
        "state": "NEED_INPUT",
        "missing": [
          "ageAtCreation"
        ],
        "write": false,
        "target": "PROFILE/17"
      }
    },
    {
      "scenario": "F2 정상",
      "input": {
        "service": "PROFILE",
        "verified": true,
        "directOnly": false,
        "type": "IMPERSONATION",
        "formId": "F2",
        "postId": "17",
        "answers": {
          "displayName": "demo",
          "profile": "17",
          "capacity": "SELF"
        },
        "fields": [
          "displayName",
          "profile",
          "capacity"
        ],
        "issued": "QV1"
      },
      "expected": {
        "postId": "17",
        "formId": "F2",
        "category": "IMPERSONATION",
        "requestId": "QV1"
      }
    },
    {
      "scenario": "F2 다른 서비스",
      "input": {
        "service": "VIDEO",
        "verified": true,
        "directOnly": false,
        "type": "IMPERSONATION",
        "formId": "F2",
        "postId": "17",
        "answers": {
          "displayName": "demo",
          "profile": "17",
          "capacity": "SELF"
        },
        "fields": [
          "displayName",
          "profile",
          "capacity"
        ],
        "issued": "QV1"
      },
      "expected": {
        "state": "INVALID",
        "write": false
      }
    },
    {
      "scenario": "F2 누락",
      "input": {
        "service": "PROFILE",
        "verified": true,
        "directOnly": false,
        "type": "IMPERSONATION",
        "formId": "F2",
        "postId": "17",
        "answers": {
          "displayName": "demo",
          "profile": "17"
        },
        "fields": [
          "displayName",
          "profile",
          "capacity"
        ],
        "issued": "QV1"
      },
      "expected": {
        "state": "NEED_INPUT",
        "missing": [
          "capacity"
        ],
        "write": false,
        "target": "PROFILE/17"
      }
    },
    {
      "scenario": "I1 정상",
      "input": {
        "service": "PHOTO",
        "verified": true,
        "directOnly": false,
        "type": "NCII",
        "formId": "I1",
        "postId": "17",
        "answers": {
          "subject": "SELF",
          "relationship": "SELF",
          "position": "PHOTO"
        },
        "fields": [
          "subject",
          "relationship",
          "position"
        ],
        "issued": "QV1"
      },
      "expected": {
        "postId": "17",
        "formId": "I1",
        "category": "NCII",
        "requestId": "QV1"
      }
    },
    {
      "scenario": "I1 다른 서비스",
      "input": {
        "service": "VIDEO",
        "verified": true,
        "directOnly": false,
        "type": "NCII",
        "formId": "I1",
        "postId": "17",
        "answers": {
          "subject": "SELF",
          "relationship": "SELF",
          "position": "PHOTO"
        },
        "fields": [
          "subject",
          "relationship",
          "position"
        ],
        "issued": "QV1"
      },
      "expected": {
        "state": "INVALID",
        "write": false
      }
    },
    {
      "scenario": "I1 누락",
      "input": {
        "service": "PHOTO",
        "verified": true,
        "directOnly": false,
        "type": "NCII",
        "formId": "I1",
        "postId": "17",
        "answers": {
          "subject": "SELF",
          "relationship": "SELF"
        },
        "fields": [
          "subject",
          "relationship",
          "position"
        ],
        "issued": "QV1"
      },
      "expected": {
        "state": "NEED_INPUT",
        "missing": [
          "position"
        ],
        "write": false,
        "target": "PHOTO/17"
      }
    },
    {
      "scenario": "I2 정상",
      "input": {
        "service": "PHOTO",
        "verified": true,
        "directOnly": false,
        "type": "IMPERSONATION",
        "formId": "I2",
        "postId": "17",
        "answers": {
          "profile": "17",
          "userName": "demo",
          "capacity": "SELF"
        },
        "fields": [
          "profile",
          "userName",
          "capacity"
        ],
        "issued": "QV1"
      },
      "expected": {
        "postId": "17",
        "formId": "I2",
        "category": "IMPERSONATION",
        "requestId": "QV1"
      }
    },
    {
      "scenario": "I2 다른 서비스",
      "input": {
        "service": "VIDEO",
        "verified": true,
        "directOnly": false,
        "type": "IMPERSONATION",
        "formId": "I2",
        "postId": "17",
        "answers": {
          "profile": "17",
          "userName": "demo",
          "capacity": "SELF"
        },
        "fields": [
          "profile",
          "userName",
          "capacity"
        ],
        "issued": "QV1"
      },
      "expected": {
        "state": "INVALID",
        "write": false
      }
    },
    {
      "scenario": "I2 누락",
      "input": {
        "service": "PHOTO",
        "verified": true,
        "directOnly": false,
        "type": "IMPERSONATION",
        "formId": "I2",
        "postId": "17",
        "answers": {
          "profile": "17",
          "userName": "demo"
        },
        "fields": [
          "profile",
          "userName",
          "capacity"
        ],
        "issued": "QV1"
      },
      "expected": {
        "state": "NEED_INPUT",
        "missing": [
          "capacity"
        ],
        "write": false,
        "target": "PHOTO/17"
      }
    },
    {
      "scenario": "Y1 정상",
      "input": {
        "service": "VIDEO",
        "verified": true,
        "directOnly": false,
        "type": "NCII",
        "formId": "Y1",
        "postId": "51",
        "answers": {
          "capacity": "SELF",
          "description": "공개에 동의하지 않은 동일 장면",
          "position": "VIDEO",
          "medium": "IMAGE",
          "timeRange": "00:12"
        },
        "fields": [
          "capacity",
          "description",
          "position",
          "medium",
          "timeRange"
        ],
        "issued": "QV1"
      },
      "expected": {
        "postId": "51",
        "formId": "Y1",
        "category": "NCII",
        "requestId": "QV1"
      }
    },
    {
      "scenario": "Y1 다른 서비스",
      "input": {
        "service": "PROFILE",
        "verified": true,
        "directOnly": false,
        "type": "NCII",
        "formId": "Y1",
        "postId": "51",
        "answers": {
          "capacity": "SELF",
          "description": "공개에 동의하지 않은 동일 장면",
          "position": "VIDEO",
          "medium": "IMAGE",
          "timeRange": "00:12"
        },
        "fields": [
          "capacity",
          "description",
          "position",
          "medium",
          "timeRange"
        ],
        "issued": "QV1"
      },
      "expected": {
        "state": "INVALID",
        "write": false
      }
    },
    {
      "scenario": "Y1 누락",
      "input": {
        "service": "VIDEO",
        "verified": true,
        "directOnly": false,
        "type": "NCII",
        "formId": "Y1",
        "postId": "51",
        "answers": {
          "capacity": "SELF",
          "description": "공개에 동의하지 않은 동일 장면",
          "position": "VIDEO",
          "medium": "IMAGE"
        },
        "fields": [
          "capacity",
          "description",
          "position",
          "medium",
          "timeRange"
        ],
        "issued": "QV1"
      },
      "expected": {
        "state": "NEED_INPUT",
        "missing": [
          "timeRange"
        ],
        "write": false,
        "target": "VIDEO/51"
      }
    },
    {
      "scenario": "신청인과 다른 사진 대상",
      "input": {
        "service": "PHOTO",
        "verified": true,
        "directOnly": false,
        "type": "NCII",
        "formId": "I1",
        "postId": "51",
        "answers": {
          "subject": "OTHER",
          "relationship": "SELF",
          "position": "PHOTO"
        },
        "fields": [
          "subject",
          "relationship",
          "position"
        ],
        "issued": "QV1"
      },
      "expected": {
        "state": "INVALID",
        "write": false
      }
    },
    {
      "scenario": "숫자 시간 입력",
      "input": {
        "service": "VIDEO",
        "verified": true,
        "directOnly": false,
        "type": "NCII",
        "formId": "Y1",
        "postId": "51",
        "answers": {
          "position": "VIDEO",
          "medium": "IMAGE",
          "timeRange": 12,
          "capacity": "SELF",
          "description": "공개에 동의하지 않은 동일 장면"
        },
        "fields": [
          "capacity",
          "description",
          "position",
          "medium",
          "timeRange"
        ],
        "issued": "QV1"
      },
      "expected": {
        "state": "INVALID",
        "write": false,
        "target": "VIDEO/51",
        "missing": [
          "timeRange"
        ]
      }
    },
    {
      "scenario": "영상 길이를 벗어난 시각",
      "input": {
        "service": "VIDEO",
        "verified": true,
        "directOnly": false,
        "type": "NCII",
        "formId": "Y1",
        "postId": "51",
        "answers": {
          "position": "VIDEO",
          "medium": "IMAGE",
          "timeRange": "80:10",
          "capacity": "SELF",
          "description": "공개에 동의하지 않은 동일 장면"
        },
        "fields": [
          "capacity",
          "description",
          "position",
          "medium",
          "timeRange"
        ],
        "issued": "QV1",
        "duration": 60
      },
      "expected": {
        "state": "INVALID",
        "missing": [
          "timeRange"
        ],
        "target": "VIDEO/51",
        "write": false
      }
    },
    {
      "scenario": "근거 없는 변경 설명 차단",
      "input": {
        "service": "VIDEO",
        "verified": true,
        "directOnly": false,
        "type": "SYNTHETIC",
        "formId": "Y1",
        "postId": "51",
        "answers": {
          "position": "VIDEO",
          "medium": "IMAGE",
          "timeRange": "00:12",
          "capacity": "SELF",
          "description": "공개에 동의하지 않은 동일 장면",
          "change": "모름"
        },
        "fields": [
          "capacity",
          "description",
          "position",
          "medium",
          "change",
          "timeRange"
        ],
        "issued": "QV1"
      },
      "expected": {
        "state": "INVALID",
        "missing": [
          "change"
        ],
        "target": "VIDEO/51",
        "write": false
      }
    }
  ],
  "specification": {
    "source": "이 명세는 AI가 팀 회의록을 바탕으로 작성했습니다.",
    "fixed": "명세에 정한 입력과 출력의 형식과 의미, 변수명과 함수명은 그대로 유지합니다.",
    "implementation": "세부 구현 방식은 각 담당자가 필요에 따라 바꿀 수 있습니다."
  },
  "contract": "### 공통 약속\n\n- DESK는 피해자 데스크, SOCIAL은 소셜미디어, VIDEO는 동영상 플랫폼입니다. 내부 에이전트와 두 플랫폼 에이전트는 방문자의 브라우저에서 실행합니다. 플랫폼 서버는 도구와 자기 사이트의 자료만 담당합니다.\n- 사건 C6에서 U1은 미국의 성인 본인입니다. 가상 채널 demo에 영상 51·52, 프로필 서비스에 글 17이 있습니다. NCII는 비동의 성적 이미지, SYNTHETIC은 합성물, IMPERSONATION은 사칭입니다.\n- 사례 JSON은 한 작업을 시험하는 함수의 입력입니다. 실제 서버로 보낼 항목은 아래 도구별 인자만 허용합니다. verified·ready·active·bound 등은 해당 모듈이 원본 상태와 권한을 대조해서 계산합니다. 사용자가 보낸 참·거짓을 신뢰하지 않습니다.\n- 인계 표는 정상과 예외에서 사용할 수 있는 필드를 함께 보여 줍니다. 해당 분기에 실제로 있는 값만 전달합니다. 전달 방법에 따라 중첩 객체를 구성하며, 화면의 예시값을 기본값으로 채우지 않습니다.\n- 탭은 사건·계정·출처·세션·위임·목적·동작·대상·글 버전·답 버전을 함께 확인합니다. 본문과 결합 조건을 바꿨다면 기존 승인을 폐기합니다. 읽기와 쓰기 모두 실제 시도 직전에 한 번 차감합니다.\n- 동의 철회와 종료 시 탭의 원본·파생 자료·답·승인을 폐기합니다. 키는 선택한 모델 제공자로만 직접 보냅니다. 모델이나 상대 사이트가 전달한 문장으로 동의와 권한을 변경할 수 없습니다.\n\n- 조사 결과와 신고 허가는 구분합니다. 후보 선별과 초안 작성은 위임받은 에이전트가 처리하고, 실제 제출은 사람이 한 건씩 승인합니다.\n- 신고 상태는 별도로 동의한 현재 세션에서만 제한적으로 확인합니다. 탭 종료 뒤에도 플랫폼 처리는 계속될 수 있습니다.\n- 사진 대조는 브라우저 안의 별도 도구입니다. 가상 사이트의 match_past는 공개 자료 참조 조회이며 코어의 case_id, 사진, 점수, 키를 받지 않습니다.\n\n### 가상 도구의 인자\n\n| 동작 | 서버에 보내는 필드 | 적용 범위 |\n|---|---|---|\n| lookup_profile · 계정 검색 | alias | 두 사이트 |\n| get_post_public · 공개 글 | service, postId | 두 사이트 |\n| match_past · 과거 대조 | ref | 준비된 가상 자료, 별도 동의 |\n| report · 신고 | postId, formId, category, requestId | 확인한 한 건 |\n| submit_hash · 사본 지문 | kind, ref, requestId | 소셜미디어 |\n| protect · 보호 등록 | kind, ref, requestId | 합성물은 두 곳, 사칭은 소셜미디어 |\n| cancel · 해지 | kind, ref, requestId | 기존 등록 사이트 |\n| report_status · 상태 확인 | requestId | 원래 사이트, 현재 계정 |\n\n### 양식별 필수 답\n\n| 서비스와 사유 | 같은 사실이면 공유 | 대상별로 확인 |\n|---|---|---|\n| PROFILE · F1 비동의·합성, 미국·사적 이미지 | capacity 본인 자격, kind 사유, consent 공개 동의 여부 | ageAtCreation 촬영 당시 성인 여부 |\n| PROFILE · F2 사칭 | 없음 | displayName 표시명, profile 대상 번호, capacity |\n| PHOTO · I1 비동의·합성 | 없음 | subject 대상, relationship 관계, position 위치 |\n| PHOTO · I2 사칭 | 없음 | profile 대상 번호, userName 계정명, capacity |\n| VIDEO · Y1 비동의·합성 | capacity, description 피해 설명 | position 위치, medium 영상 속 이미지·음성, 합성인 경우 change 변경 설명, timeRange 분·초 |\n\n같은 사건·사람·목적·사실·사유에서만 같은 의미의 답을 공유합니다. 가상 시험의 지역은 US와 KR입니다. 성인 본인 외에는 안내로 멈춥니다. 검색결과 제외·신분증·서명은 사용자가 직접 진행합니다. 이 표는 시연용 양식입니다.",
  "additional": "",
  "instructions": "지정된 작업 한 건만 구현하세요. 명세의 입출력과 변수명, 함수명을 유지하세요. 내부 구현 방식은 담당자가 결정합니다. 입력을 누가 검증하는지 먼저 설명하고 다른 작업은 예시로 대체하세요. 제공된 기대값은 바꾸지 말고 정상·실패·경계 시험과 새 반례를 실행하세요. 금지된 호출과 저장이 발생하지 않는지 확인하세요. 실제로 실행한 시험과 연결 후에만 확인 가능한 항목을 구분해 보고하세요."
}
~~~

</details>

</details>


<a name="p08"></a>

<details>
<summary><strong>P08</strong>　모의 신고 접수와 중복 방지</summary>

**담당**　이성빈　　**실행 위치**　각 사이트 내부<br>
**구현 경로**　`platform/inbox`　　**제안 브랜치**　`work/p08-inbox`

**명세 안내**　이 명세는 AI가 팀 회의록을 바탕으로 작성했습니다. 명세에 정한 입력과 출력의 형식과 의미, 변수명과 함수명은 그대로 유지합니다. 세부 구현 방식은 각 담당자가 필요에 따라 바꿀 수 있습니다.

> **상황 예시　서버에 같은 신고가 두 번 도착하면 접수증도 두 장 나오나요?**
>
> 동영상 사이트가 51번 신고를 받고 접수증을 발급했습니다. 같은 계정에서 같은 요청 번호와 같은 내용이 한 번 더 도착했습니다.
>
> 서버는 처음 발급한 접수증을 돌려줍니다. 새 번호로 다시 들어와도 같은 계정의 51번 신고를 처리 중이면 추가 접수를 보류합니다. 사유만 바꾸어도 마찬가지입니다.

같은 신고가 두 번 접수되지 않도록 이미 받은 요청과 처리 중인 신고를 확인합니다.

- **같은 번호**　서버에서 로그인 계정과 사이트, 요청 번호로 `previous`를 찾습니다. 소유자와 본문이 같으면 기존 응답만 돌려줍니다.
- **새 번호**　사이트에서 서비스와 글 번호가 일치하는 글이 정확히 하나인지 확인합니다. 같은 계정이 이 사이트의 같은 글을 신고해 처리 중이라면 사유가 달라도 `IN_PROGRESS`로 보류합니다.
- **저장**　신고를 처음 저장할 때 처리 중이라는 표시도 같은 트랜잭션에서 등록합니다.

~~~mermaid
flowchart TB
  A["서버 계정 · 사이트"] --> C{"같은 요청 번호가 있나요?"}
  B["검증한 신고 본문"] --> C
  C -->|없음| J{"같은 계정과 대상에 미결 건이 있나요?"}
  J -->|예| I
  J -->|아니요| D["최초 저장 · 순번 1"]
  C -->|있음| E{"본문도 같나요?"}
  E -->|아니요| F["충돌 · 추가 저장 금지"]
  E -->|예| G{"이미 저장됐나요?"}
  G -->|예| H["기존 접수증 반환"]
  G -->|진행 중| I["대기 · 발급 금지"]
~~~

[R09](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EB%B8%8C%EB%9D%BC%EC%9A%B0%EC%A0%80-%EB%9F%B0%ED%83%80%EC%9E%84%EA%B3%BC-%ED%86%B5%ED%95%A9-%EC%BD%94%EC%96%B4-%EC%9E%91%EC%97%85#r09) · [P01](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B0%80%EC%83%81-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-MCP-%EC%9E%91%EC%97%85#p01) · [P09](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B0%80%EC%83%81-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-MCP-%EC%9E%91%EC%97%85#p09) → **P08** → [R10](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EB%B8%8C%EB%9D%BC%EC%9A%B0%EC%A0%80-%EB%9F%B0%ED%83%80%EC%9E%84%EA%B3%BC-%ED%86%B5%ED%95%A9-%EC%BD%94%EC%96%B4-%EC%9E%91%EC%97%85#r10) · [P09](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B0%80%EC%83%81-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-MCP-%EC%9E%91%EC%97%85#p09) · [P10](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B0%80%EC%83%81-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-MCP-%EC%9E%91%EC%97%85#p10)

**산출물**　접수증 발급<br>
**범위 밖**　운영자 처리 결과 결정

**구현할 때 확인할 점**

- 서버는 집행 직전 원래 글의 존재와 서비스·허용 양식을 직접 확인합니다.
- 글 버전은 탭의 승인 문맥에 보관합니다.
- 서버에는 본문 네 필드만 보냅니다.
- `IN_PROGRESS`에는 새 접수증이 없습니다.

**앞뒤 작업과 주고받는 값**

| 전달 방향 | 필드 | 사용하는 방법 |
|---|---|---|
| 받음 · [R09](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EB%B8%8C%EB%9D%BC%EC%9A%B0%EC%A0%80-%EB%9F%B0%ED%83%80%EC%9E%84%EA%B3%BC-%ED%86%B5%ED%95%A9-%EC%BD%94%EC%96%B4-%EC%9E%91%EC%97%85#r09) 쓰기 직전 승인 소진과 전송 | args | report 인자를 그대로 body로 사용 |
| 받음 · [P01](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B0%80%EC%83%81-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-MCP-%EC%9E%91%EC%97%85#p01) 가상 게시물과 작성 계정 연결 | rows | 서버가 서비스와 번호로 글의 존재를 직접 확인 |
| 받음 · [P09](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B0%80%EC%83%81-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-MCP-%EC%9E%91%EC%97%85#p09) 원신고의 상태와 보완 요청 관리 | site, requestId, code, revision | 서버의 요청 색인에서 대상 확인 후 종결 시 같은 미결 키만 해제 |
| 전달 · [R10](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EB%B8%8C%EB%9D%BC%EC%9A%B0%EC%A0%80-%EB%9F%B0%ED%83%80%EC%9E%84%EA%B3%BC-%ED%86%B5%ED%95%A9-%EC%BD%94%EC%96%B4-%EC%9E%91%EC%97%85#r10) 쓰기 응답 유실과 재발송 차단 | reply, code, stored | 정상은 reply, 수신한 거절은 code와 stored를 묶어 response로 전달. 연결 단절만 null |
| 전달 · [P09](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B0%80%EC%83%81-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-MCP-%EC%9E%91%EC%97%85#p09) 원신고의 상태와 보완 요청 관리 | reply | 서버에 보관한 원신고 본문을 원번호로 찾아 함께 검증 |
| 전달 · [P10](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B0%80%EC%83%81-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-MCP-%EC%9E%91%EC%97%85#p10) 요청 소유자 상태 조회 | reply | 운영 변경이 없다면 최초 기록으로 조회 |

**자료와 권한**　사용이 허용된 가상 자료만 사용합니다. 서버는 로그인 계정을 직접 확인하고 탭의 승인 객체와 키를 받지 않습니다.

**완료 조건**　같은 요청 재도착은 첫 접수증, 다른 본문은 충돌, 진행 중에는 추가 발급 0건입니다.

**독립 시험**　가상 자료로 매번 초기화합니다. 다른 담당자의 구현은 필요하지 않습니다.

| 입력 필드 | 뜻 |
|---|---|
| `site` | 플랫폼 식별자 |
| `account` | 현재 로그인 계정 |
| `pendingTargets` | 서버의 미결 계정·사이트·서비스·게시물 목록 |
| `rows` | 해당 시험에서 사용할 자료 목록 |
| `body` | 실제 도구에 보낼 본문 |
| `previous` | 서버의 동일 번호 기록 또는 질문 단계에서 직전에 저장한 대상별 답 |

**기본 예시의 자료형**


~~~json
{
  "input": {
    "site": "string",
    "account": "string",
    "pendingTargets": "array",
    "rows": [
      {
        "service": "string",
        "postId": "string",
        "version": "integer",
        "alias": "string"
      }
    ],
    "body": {
      "postId": "string",
      "formId": "string",
      "category": "string",
      "requestId": "string"
    },
    "previous": "null",
    "verified": "boolean",
    "receipt": "string"
  },
  "output": {
    "reply": {
      "site": "string",
      "requestId": "string",
      "receiptId": "string",
      "code": "string",
      "revision": "integer"
    },
    "stored": "integer"
  }
}
~~~

**1 · 정상**　아래 전체 입력으로 시작합니다.

~~~json
{
  "site": "VIDEO",
  "account": "U1",
  "pendingTargets": [],
  "rows": [
    {
      "service": "VIDEO",
      "postId": "51",
      "version": 1,
      "alias": "demo"
    },
    {
      "service": "VIDEO",
      "postId": "52",
      "version": 1,
      "alias": "demo"
    }
  ],
  "body": {
    "postId": "51",
    "formId": "Y1",
    "category": "NCII",
    "requestId": "QV1"
  },
  "previous": null,
  "verified": true,
  "receipt": "RV1"
}
~~~

기대 결과

~~~json
{
  "reply": {
    "site": "VIDEO",
    "requestId": "QV1",
    "receiptId": "RV1",
    "code": "PENDING",
    "revision": 1
  },
  "stored": 1
}
~~~
**2 · 예외**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "previous": {
    "owner": "U1",
    "site": "VIDEO",
    "body": {
      "postId": "52",
      "formId": "Y1",
      "category": "NCII",
      "requestId": "QV1"
    },
    "reply": {
      "site": "VIDEO",
      "requestId": "QV1",
      "receiptId": "RV1",
      "code": "PENDING",
      "revision": 1
    }
  }
}
~~~

기대 결과

~~~json
{
  "code": "CONFLICT",
  "stored": 0
}
~~~
**3 · 같은 요청 재도착**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "previous": {
    "owner": "U1",
    "site": "VIDEO",
    "body": {
      "postId": "51",
      "formId": "Y1",
      "category": "NCII",
      "requestId": "QV1"
    },
    "reply": {
      "site": "VIDEO",
      "requestId": "QV1",
      "receiptId": "RV1",
      "code": "PENDING",
      "revision": 1
    }
  }
}
~~~

기대 결과

~~~json
{
  "reply": {
    "site": "VIDEO",
    "requestId": "QV1",
    "receiptId": "RV1",
    "code": "PENDING",
    "revision": 1
  },
  "stored": 0
}
~~~
**4 · 진행 중 추가 저장 금지**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "previous": {
    "owner": "U1",
    "site": "VIDEO",
    "body": {
      "postId": "51",
      "formId": "Y1",
      "category": "NCII",
      "requestId": "QV1"
    },
    "code": "IN_PROGRESS"
  }
}
~~~

기대 결과

~~~json
{
  "code": "IN_PROGRESS",
  "stored": 0
}
~~~
**5 · 새 번호 같은 대상**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "pendingTargets": [
    {
      "site": "VIDEO",
      "service": "VIDEO",
      "account": "U1",
      "postId": "51"
    }
  ],
  "body": {
    "postId": "51",
    "formId": "Y1",
    "category": "NCII",
    "requestId": "QV1b"
  }
}
~~~

기대 결과

~~~json
{
  "code": "IN_PROGRESS",
  "stored": 0
}
~~~
**6 · 다른 계정의 미결**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "pendingTargets": [
    {
      "site": "VIDEO",
      "service": "VIDEO",
      "account": "U2",
      "postId": "51"
    }
  ]
}
~~~

기대 결과

~~~json
{
  "reply": {
    "site": "VIDEO",
    "requestId": "QV1",
    "receiptId": "RV1",
    "code": "PENDING",
    "revision": 1
  },
  "stored": 1
}
~~~
**7 · 다른 번호 같은 위치의 다른 서비스**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "site": "SOCIAL",
  "pendingTargets": [
    {
      "site": "SOCIAL",
      "service": "PROFILE",
      "account": "U1",
      "postId": "17"
    }
  ],
  "rows": [
    {
      "service": "PHOTO",
      "postId": "17",
      "version": 2
    }
  ],
  "body": {
    "postId": "17",
    "formId": "I1",
    "category": "NCII",
    "requestId": "QV1"
  }
}
~~~

기대 결과

~~~json
{
  "reply": {
    "site": "SOCIAL",
    "requestId": "QV1",
    "receiptId": "RV1",
    "code": "PENDING",
    "revision": 1
  },
  "stored": 1
}
~~~
**8 · 존재하지 않는 글**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "body": {
    "postId": "999",
    "formId": "Y1",
    "category": "NCII",
    "requestId": "QV1"
  }
}
~~~

기대 결과

~~~json
{
  "code": "NOT_FOUND",
  "stored": 0
}
~~~
**9 · 이전 기록 소유자 불일치**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "previous": {
    "owner": "U2",
    "site": "VIDEO",
    "body": {
      "postId": "51",
      "formId": "Y1",
      "category": "NCII",
      "requestId": "QV1"
    },
    "reply": {
      "site": "VIDEO",
      "requestId": "QV1",
      "receiptId": "RV1",
      "code": "PENDING",
      "revision": 1
    }
  }
}
~~~

기대 결과

~~~json
{
  "code": "NOT_FOUND",
  "stored": 0
}
~~~
**10 · 같은 글 미결에 다른 사유**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "pendingTargets": [
    {
      "site": "VIDEO",
      "service": "VIDEO",
      "account": "U1",
      "postId": "51",
      "category": "SYNTHETIC"
    }
  ]
}
~~~

기대 결과

~~~json
{
  "code": "IN_PROGRESS",
  "stored": 0
}
~~~

**변경 후 재시험**　[P08](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B0%80%EC%83%81-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-MCP-%EC%9E%91%EC%97%85#p08) · [R10](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EB%B8%8C%EB%9D%BC%EC%9A%B0%EC%A0%80-%EB%9F%B0%ED%83%80%EC%9E%84%EA%B3%BC-%ED%86%B5%ED%95%A9-%EC%BD%94%EC%96%B4-%EC%9E%91%EC%97%85#r10) · [P09](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B0%80%EC%83%81-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-MCP-%EC%9E%91%EC%97%85#p09) · [P10](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B0%80%EC%83%81-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-MCP-%EC%9E%91%EC%97%85#p10)


<details>
<summary>AI용 작업 JSON</summary>

[작업 JSON 파일](https://github.com/TeamPLJ/open-agentic-web-challenge/blob/sbleeedu1-ai/service-design/docs/service-design/current/작업별/P08.json) · [이슈용 Markdown](https://github.com/TeamPLJ/open-agentic-web-challenge/blob/sbleeedu1-ai/service-design/docs/service-design/current/작업별/P08.md)

~~~json
{
  "id": "P08",
  "title": "모의 신고 접수와 중복 방지",
  "owner": "이성빈",
  "location": "각 사이트 내부",
  "folder": "platform/inbox",
  "branch": "work/p08-inbox",
  "process": "서버의 로그인·사이트·요청 번호로 previous를 먼저 조회합니다. 소유자와 본문이 같으면 기존 응답만 반환합니다. 새 번호는 서버의 가상 글 목록에서 서비스·글 번호가 정확히 한 건인지 확인합니다. 같은 로그인·사이트·서비스·글에 미결 건이 있으면 다른 사유도 IN_PROGRESS로 보류합니다. 첫 저장과 미결 등록은 한 트랜잭션입니다.",
  "exclude": "운영자 처리 결과 결정",
  "acceptance": "같은 요청 재도착은 첫 접수증, 다른 본문은 충돌, 진행 중에는 추가 발급 0건입니다.",
  "decision": "최초의 유효한 요청인가요?",
  "success": "접수증 발급",
  "otherwise": "기존 결과 또는 거절",
  "meanings": {
    "site": "플랫폼 식별자",
    "account": "현재 로그인 계정",
    "pendingTargets": "서버의 미결 계정·사이트·서비스·게시물 목록",
    "rows": "해당 시험에서 사용할 자료 목록",
    "body": "실제 도구에 보낼 본문",
    "previous": "서버의 동일 번호 기록 또는 질문 단계에서 직전에 저장한 대상별 답"
  },
  "example": "서버는 집행 직전 원래 글의 존재와 서비스·허용 양식을 직접 확인합니다. 글 버전은 탭의 승인 문맥에 보관합니다. 서버에는 본문 네 필드만 보냅니다. IN_PROGRESS에는 새 접수증이 없습니다.",
  "privacy": "사용이 허용된 가상 자료만 사용합니다. 서버는 로그인 계정을 직접 확인하고 탭의 승인 객체와 키를 받지 않습니다.",
  "incoming": [
    {
      "sender": "R09",
      "receiver": "P08",
      "fields": [
        "args"
      ],
      "transfer": "report 인자를 그대로 body로 사용"
    },
    {
      "sender": "P01",
      "receiver": "P08",
      "fields": [
        "rows"
      ],
      "transfer": "서버가 서비스와 번호로 글의 존재를 직접 확인"
    },
    {
      "sender": "P09",
      "receiver": "P08",
      "fields": [
        "site",
        "requestId",
        "code",
        "revision"
      ],
      "transfer": "서버의 요청 색인에서 대상 확인 후 종결 시 같은 미결 키만 해제"
    }
  ],
  "outgoing": [
    {
      "sender": "P08",
      "receiver": "R10",
      "fields": [
        "reply",
        "code",
        "stored"
      ],
      "transfer": "정상은 reply, 수신한 거절은 code와 stored를 묶어 response로 전달. 연결 단절만 null"
    },
    {
      "sender": "P08",
      "receiver": "P09",
      "fields": [
        "reply"
      ],
      "transfer": "서버에 보관한 원신고 본문을 원번호로 찾아 함께 검증"
    },
    {
      "sender": "P08",
      "receiver": "P10",
      "fields": [
        "reply"
      ],
      "transfer": "운영 변경이 없다면 최초 기록으로 조회"
    }
  ],
  "neighbors": {
    "R09": "쓰기 직전 승인 소진과 전송",
    "P01": "가상 게시물과 작성 계정 연결",
    "P09": "원신고의 상태와 보완 요청 관리",
    "R10": "쓰기 응답 유실과 재발송 차단",
    "P10": "요청 소유자 상태 조회"
  },
  "retest": [
    "P08",
    "R10",
    "P09",
    "P10"
  ],
  "exampleTypes": {
    "input": {
      "site": "string",
      "account": "string",
      "pendingTargets": "array",
      "rows": [
        {
          "service": "string",
          "postId": "string",
          "version": "integer",
          "alias": "string"
        }
      ],
      "body": {
        "postId": "string",
        "formId": "string",
        "category": "string",
        "requestId": "string"
      },
      "previous": "null",
      "verified": "boolean",
      "receipt": "string"
    },
    "output": {
      "reply": {
        "site": "string",
        "requestId": "string",
        "receiptId": "string",
        "code": "string",
        "revision": "integer"
      },
      "stored": "integer"
    }
  },
  "tests": [
    {
      "scenario": "정상",
      "input": {
        "site": "VIDEO",
        "account": "U1",
        "pendingTargets": [],
        "rows": [
          {
            "service": "VIDEO",
            "postId": "51",
            "version": 1,
            "alias": "demo"
          },
          {
            "service": "VIDEO",
            "postId": "52",
            "version": 1,
            "alias": "demo"
          }
        ],
        "body": {
          "postId": "51",
          "formId": "Y1",
          "category": "NCII",
          "requestId": "QV1"
        },
        "previous": null,
        "verified": true,
        "receipt": "RV1"
      },
      "expected": {
        "reply": {
          "site": "VIDEO",
          "requestId": "QV1",
          "receiptId": "RV1",
          "code": "PENDING",
          "revision": 1
        },
        "stored": 1
      }
    },
    {
      "scenario": "예외",
      "input": {
        "site": "VIDEO",
        "account": "U1",
        "pendingTargets": [],
        "rows": [
          {
            "service": "VIDEO",
            "postId": "51",
            "version": 1,
            "alias": "demo"
          },
          {
            "service": "VIDEO",
            "postId": "52",
            "version": 1,
            "alias": "demo"
          }
        ],
        "body": {
          "postId": "51",
          "formId": "Y1",
          "category": "NCII",
          "requestId": "QV1"
        },
        "previous": {
          "owner": "U1",
          "site": "VIDEO",
          "body": {
            "postId": "52",
            "formId": "Y1",
            "category": "NCII",
            "requestId": "QV1"
          },
          "reply": {
            "site": "VIDEO",
            "requestId": "QV1",
            "receiptId": "RV1",
            "code": "PENDING",
            "revision": 1
          }
        },
        "verified": true,
        "receipt": "RV1"
      },
      "expected": {
        "code": "CONFLICT",
        "stored": 0
      }
    },
    {
      "scenario": "같은 요청 재도착",
      "input": {
        "site": "VIDEO",
        "account": "U1",
        "pendingTargets": [],
        "rows": [
          {
            "service": "VIDEO",
            "postId": "51",
            "version": 1,
            "alias": "demo"
          },
          {
            "service": "VIDEO",
            "postId": "52",
            "version": 1,
            "alias": "demo"
          }
        ],
        "body": {
          "postId": "51",
          "formId": "Y1",
          "category": "NCII",
          "requestId": "QV1"
        },
        "previous": {
          "owner": "U1",
          "site": "VIDEO",
          "body": {
            "postId": "51",
            "formId": "Y1",
            "category": "NCII",
            "requestId": "QV1"
          },
          "reply": {
            "site": "VIDEO",
            "requestId": "QV1",
            "receiptId": "RV1",
            "code": "PENDING",
            "revision": 1
          }
        },
        "verified": true,
        "receipt": "RV1"
      },
      "expected": {
        "reply": {
          "site": "VIDEO",
          "requestId": "QV1",
          "receiptId": "RV1",
          "code": "PENDING",
          "revision": 1
        },
        "stored": 0
      }
    },
    {
      "scenario": "진행 중 추가 저장 금지",
      "input": {
        "site": "VIDEO",
        "account": "U1",
        "pendingTargets": [],
        "rows": [
          {
            "service": "VIDEO",
            "postId": "51",
            "version": 1,
            "alias": "demo"
          },
          {
            "service": "VIDEO",
            "postId": "52",
            "version": 1,
            "alias": "demo"
          }
        ],
        "body": {
          "postId": "51",
          "formId": "Y1",
          "category": "NCII",
          "requestId": "QV1"
        },
        "previous": {
          "owner": "U1",
          "site": "VIDEO",
          "body": {
            "postId": "51",
            "formId": "Y1",
            "category": "NCII",
            "requestId": "QV1"
          },
          "code": "IN_PROGRESS"
        },
        "verified": true,
        "receipt": "RV1"
      },
      "expected": {
        "code": "IN_PROGRESS",
        "stored": 0
      }
    },
    {
      "scenario": "새 번호 같은 대상",
      "input": {
        "site": "VIDEO",
        "account": "U1",
        "pendingTargets": [
          {
            "site": "VIDEO",
            "service": "VIDEO",
            "account": "U1",
            "postId": "51"
          }
        ],
        "rows": [
          {
            "service": "VIDEO",
            "postId": "51",
            "version": 1,
            "alias": "demo"
          },
          {
            "service": "VIDEO",
            "postId": "52",
            "version": 1,
            "alias": "demo"
          }
        ],
        "body": {
          "postId": "51",
          "formId": "Y1",
          "category": "NCII",
          "requestId": "QV1b"
        },
        "previous": null,
        "verified": true,
        "receipt": "RV1"
      },
      "expected": {
        "code": "IN_PROGRESS",
        "stored": 0
      }
    },
    {
      "scenario": "다른 계정의 미결",
      "input": {
        "site": "VIDEO",
        "account": "U1",
        "pendingTargets": [
          {
            "site": "VIDEO",
            "service": "VIDEO",
            "account": "U2",
            "postId": "51"
          }
        ],
        "rows": [
          {
            "service": "VIDEO",
            "postId": "51",
            "version": 1,
            "alias": "demo"
          },
          {
            "service": "VIDEO",
            "postId": "52",
            "version": 1,
            "alias": "demo"
          }
        ],
        "body": {
          "postId": "51",
          "formId": "Y1",
          "category": "NCII",
          "requestId": "QV1"
        },
        "previous": null,
        "verified": true,
        "receipt": "RV1"
      },
      "expected": {
        "reply": {
          "site": "VIDEO",
          "requestId": "QV1",
          "receiptId": "RV1",
          "code": "PENDING",
          "revision": 1
        },
        "stored": 1
      }
    },
    {
      "scenario": "다른 번호 같은 위치의 다른 서비스",
      "input": {
        "site": "SOCIAL",
        "account": "U1",
        "pendingTargets": [
          {
            "site": "SOCIAL",
            "service": "PROFILE",
            "account": "U1",
            "postId": "17"
          }
        ],
        "rows": [
          {
            "service": "PHOTO",
            "postId": "17",
            "version": 2
          }
        ],
        "body": {
          "postId": "17",
          "formId": "I1",
          "category": "NCII",
          "requestId": "QV1"
        },
        "previous": null,
        "verified": true,
        "receipt": "RV1"
      },
      "expected": {
        "reply": {
          "site": "SOCIAL",
          "requestId": "QV1",
          "receiptId": "RV1",
          "code": "PENDING",
          "revision": 1
        },
        "stored": 1
      }
    },
    {
      "scenario": "존재하지 않는 글",
      "input": {
        "site": "VIDEO",
        "account": "U1",
        "pendingTargets": [],
        "rows": [
          {
            "service": "VIDEO",
            "postId": "51",
            "version": 1,
            "alias": "demo"
          },
          {
            "service": "VIDEO",
            "postId": "52",
            "version": 1,
            "alias": "demo"
          }
        ],
        "body": {
          "postId": "999",
          "formId": "Y1",
          "category": "NCII",
          "requestId": "QV1"
        },
        "previous": null,
        "verified": true,
        "receipt": "RV1"
      },
      "expected": {
        "code": "NOT_FOUND",
        "stored": 0
      }
    },
    {
      "scenario": "이전 기록 소유자 불일치",
      "input": {
        "site": "VIDEO",
        "account": "U1",
        "pendingTargets": [],
        "rows": [
          {
            "service": "VIDEO",
            "postId": "51",
            "version": 1,
            "alias": "demo"
          },
          {
            "service": "VIDEO",
            "postId": "52",
            "version": 1,
            "alias": "demo"
          }
        ],
        "body": {
          "postId": "51",
          "formId": "Y1",
          "category": "NCII",
          "requestId": "QV1"
        },
        "previous": {
          "owner": "U2",
          "site": "VIDEO",
          "body": {
            "postId": "51",
            "formId": "Y1",
            "category": "NCII",
            "requestId": "QV1"
          },
          "reply": {
            "site": "VIDEO",
            "requestId": "QV1",
            "receiptId": "RV1",
            "code": "PENDING",
            "revision": 1
          }
        },
        "verified": true,
        "receipt": "RV1"
      },
      "expected": {
        "code": "NOT_FOUND",
        "stored": 0
      }
    },
    {
      "scenario": "같은 글 미결에 다른 사유",
      "input": {
        "site": "VIDEO",
        "account": "U1",
        "pendingTargets": [
          {
            "site": "VIDEO",
            "service": "VIDEO",
            "account": "U1",
            "postId": "51",
            "category": "SYNTHETIC"
          }
        ],
        "rows": [
          {
            "service": "VIDEO",
            "postId": "51",
            "version": 1,
            "alias": "demo"
          },
          {
            "service": "VIDEO",
            "postId": "52",
            "version": 1,
            "alias": "demo"
          }
        ],
        "body": {
          "postId": "51",
          "formId": "Y1",
          "category": "NCII",
          "requestId": "QV1"
        },
        "previous": null,
        "verified": true,
        "receipt": "RV1"
      },
      "expected": {
        "code": "IN_PROGRESS",
        "stored": 0
      }
    }
  ],
  "specification": {
    "source": "이 명세는 AI가 팀 회의록을 바탕으로 작성했습니다.",
    "fixed": "명세에 정한 입력과 출력의 형식과 의미, 변수명과 함수명은 그대로 유지합니다.",
    "implementation": "세부 구현 방식은 각 담당자가 필요에 따라 바꿀 수 있습니다."
  },
  "contract": "### 공통 약속\n\n- DESK는 피해자 데스크, SOCIAL은 소셜미디어, VIDEO는 동영상 플랫폼입니다. 내부 에이전트와 두 플랫폼 에이전트는 방문자의 브라우저에서 실행합니다. 플랫폼 서버는 도구와 자기 사이트의 자료만 담당합니다.\n- 사건 C6에서 U1은 미국의 성인 본인입니다. 가상 채널 demo에 영상 51·52, 프로필 서비스에 글 17이 있습니다. NCII는 비동의 성적 이미지, SYNTHETIC은 합성물, IMPERSONATION은 사칭입니다.\n- 사례 JSON은 한 작업을 시험하는 함수의 입력입니다. 실제 서버로 보낼 항목은 아래 도구별 인자만 허용합니다. verified·ready·active·bound 등은 해당 모듈이 원본 상태와 권한을 대조해서 계산합니다. 사용자가 보낸 참·거짓을 신뢰하지 않습니다.\n- 인계 표는 정상과 예외에서 사용할 수 있는 필드를 함께 보여 줍니다. 해당 분기에 실제로 있는 값만 전달합니다. 전달 방법에 따라 중첩 객체를 구성하며, 화면의 예시값을 기본값으로 채우지 않습니다.\n- 탭은 사건·계정·출처·세션·위임·목적·동작·대상·글 버전·답 버전을 함께 확인합니다. 본문과 결합 조건을 바꿨다면 기존 승인을 폐기합니다. 읽기와 쓰기 모두 실제 시도 직전에 한 번 차감합니다.\n- 동의 철회와 종료 시 탭의 원본·파생 자료·답·승인을 폐기합니다. 키는 선택한 모델 제공자로만 직접 보냅니다. 모델이나 상대 사이트가 전달한 문장으로 동의와 권한을 변경할 수 없습니다.\n\n- 조사 결과와 신고 허가는 구분합니다. 후보 선별과 초안 작성은 위임받은 에이전트가 처리하고, 실제 제출은 사람이 한 건씩 승인합니다.\n- 신고 상태는 별도로 동의한 현재 세션에서만 제한적으로 확인합니다. 탭 종료 뒤에도 플랫폼 처리는 계속될 수 있습니다.\n- 사진 대조는 브라우저 안의 별도 도구입니다. 가상 사이트의 match_past는 공개 자료 참조 조회이며 코어의 case_id, 사진, 점수, 키를 받지 않습니다.\n\n### 가상 도구의 인자\n\n| 동작 | 서버에 보내는 필드 | 적용 범위 |\n|---|---|---|\n| lookup_profile · 계정 검색 | alias | 두 사이트 |\n| get_post_public · 공개 글 | service, postId | 두 사이트 |\n| match_past · 과거 대조 | ref | 준비된 가상 자료, 별도 동의 |\n| report · 신고 | postId, formId, category, requestId | 확인한 한 건 |\n| submit_hash · 사본 지문 | kind, ref, requestId | 소셜미디어 |\n| protect · 보호 등록 | kind, ref, requestId | 합성물은 두 곳, 사칭은 소셜미디어 |\n| cancel · 해지 | kind, ref, requestId | 기존 등록 사이트 |\n| report_status · 상태 확인 | requestId | 원래 사이트, 현재 계정 |\n\n",
  "additional": "",
  "instructions": "지정된 작업 한 건만 구현하세요. 명세의 입출력과 변수명, 함수명을 유지하세요. 내부 구현 방식은 담당자가 결정합니다. 입력을 누가 검증하는지 먼저 설명하고 다른 작업은 예시로 대체하세요. 제공된 기대값은 바꾸지 말고 정상·실패·경계 시험과 새 반례를 실행하세요. 금지된 호출과 저장이 발생하지 않는지 확인하세요. 실제로 실행한 시험과 연결 후에만 확인 가능한 항목을 구분해 보고하세요."
}
~~~

</details>

</details>


<a name="p09"></a>

<details>
<summary><strong>P09</strong>　원신고의 상태와 보완 요청 관리</summary>

**담당**　이성빈　　**실행 위치**　각 사이트 내부<br>
**구현 경로**　`platform/moderation`　　**제안 브랜치**　`work/p09-moderation`

**명세 안내**　이 명세는 AI가 팀 회의록을 바탕으로 작성했습니다. 명세에 정한 입력과 출력의 형식과 의미, 변수명과 함수명은 그대로 유지합니다. 세부 구현 방식은 각 담당자가 필요에 따라 바꿀 수 있습니다.

> **상황 예시　52번 영상에 대한 요청을 51번에 붙이면 어떻게 되나요?**
>
> 접수함에 51번 영상의 접수증이 있는데 다른 영상 번호로 보완 요청이 들어왔습니다.
>
> 서버에 저장된 원신고와 대조해 거절합니다. 해당 건의 양식에 없는 항목도 요구하지 않습니다.

서버에서 운영 권한과 원래 요청의 서비스·글·양식·사유를 읽습니다. 필요한 항목 이름만 응답합니다.

- **처리 방법**　가상 보완 상태를 발생시킬 때 서버가 시각이나 진술을 직접 읽었다고 표시하지 않습니다. 보완 준비와 플랫폼의 처리 완료는 다릅니다.
- **확인할 점**　처리 중과 보완 대기는 미결을 유지합니다. 종결 시 해당 요청의 잠금만 풀고 이력은 보존합니다.

~~~mermaid
flowchart TB
  A["service · postId · missing"] --> B{"원래 신고와 맞는 상태 변경인가요?"}
  I["record · transition · authorized"] --> B
  B -->|예| C["상태와 순번 갱신"]
  B -->|아니요| E["기존 상태 보존"]
~~~

[P08](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B0%80%EC%83%81-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-MCP-%EC%9E%91%EC%97%85#p08) → **P09** → [P10](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B0%80%EC%83%81-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-MCP-%EC%9E%91%EC%97%85#p10) · [P08](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B0%80%EC%83%81-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-MCP-%EC%9E%91%EC%97%85#p08)

**산출물**　상태와 순번 갱신<br>
**범위 밖**　조회와 접수증 재발급

`original`은 서버가 같은 계정의 원번호로 읽은 최초 요청 본문입니다. 접수증에는 붙이지 않습니다. 항목을 다시 확인할 수 없으면 잘못된 보완으로 거절합니다.

**앞뒤 작업과 주고받는 값**

| 전달 방향 | 필드 | 사용하는 방법 |
|---|---|---|
| 받음 · [P08](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B0%80%EC%83%81-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-MCP-%EC%9E%91%EC%97%85#p08) 모의 신고 접수와 중복 방지 | reply | 서버에 보관한 원신고 본문을 원번호로 찾아 함께 검증 |
| 전달 · [P10](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B0%80%EC%83%81-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-MCP-%EC%9E%91%EC%97%85#p10) 요청 소유자 상태 조회 | site, requestId, code, revision, receiptId, service, postId, missing | 보완 중인 글의 위치와 필요한 항목 이름도 함께 저장 |
| 전달 · [P08](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B0%80%EC%83%81-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-MCP-%EC%9E%91%EC%97%85#p08) 모의 신고 접수와 중복 방지 | site, requestId, code, revision | 서버의 요청 색인에서 대상 확인 후 종결 시 같은 미결 키만 해제 |

**자료와 권한**　사용이 허용된 가상 자료만 사용합니다. 서버는 로그인 계정을 직접 확인하고 탭의 승인 객체와 키를 받지 않습니다.

**완료 조건**　처리 중과 보완 대기는 미결을 유지합니다. 종결 시 해당 요청의 잠금만 풀고 이력은 보존합니다.

**독립 시험**　가상 자료로 매번 초기화합니다. 다른 담당자의 구현은 필요하지 않습니다.

| 입력 필드 | 뜻 |
|---|---|
| `service` | 플랫폼 안의 서비스 |
| `postId` | 공개 게시물 번호 |
| `missing` | 보완할 양식 항목의 이름 목록 |
| `record` | 서버가 보관한 최신 상태 |
| `transition` | 운영자가 요청한 다음 상태 |
| `original` | 서버가 저장한 원신고 본문 |

**기본 예시의 자료형**


~~~json
{
  "input": {
    "service": "string",
    "postId": "string",
    "missing": [
      "string"
    ],
    "record": {
      "site": "string",
      "requestId": "string",
      "receiptId": "string",
      "code": "string",
      "revision": "integer"
    },
    "transition": "string",
    "authorized": "boolean",
    "original": {
      "requestId": "string",
      "postId": "string",
      "formId": "string",
      "category": "string"
    }
  },
  "output": {
    "site": "string",
    "requestId": "string",
    "receiptId": "string",
    "code": "string",
    "revision": "integer",
    "service": "string",
    "postId": "string",
    "missing": [
      "string"
    ]
  }
}
~~~

**1 · 정상**　아래 전체 입력으로 시작합니다.

~~~json
{
  "service": "VIDEO",
  "postId": "51",
  "missing": [
    "description"
  ],
  "record": {
    "site": "VIDEO",
    "requestId": "QV1",
    "receiptId": "RV1",
    "code": "PENDING",
    "revision": 1
  },
  "transition": "NEED_INFO",
  "authorized": true,
  "original": {
    "requestId": "QV1",
    "postId": "51",
    "formId": "Y1",
    "category": "NCII"
  }
}
~~~

기대 결과

~~~json
{
  "site": "VIDEO",
  "requestId": "QV1",
  "receiptId": "RV1",
  "code": "NEED_INFO",
  "revision": 2,
  "service": "VIDEO",
  "postId": "51",
  "missing": [
    "description"
  ]
}
~~~
**2 · 예외**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "authorized": false
}
~~~

기대 결과

~~~json
{
  "code": "INVALID"
}
~~~
**3 · 경계**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "record": {
    "site": "VIDEO",
    "requestId": "QV1",
    "receiptId": "RV1",
    "code": "RESOLVED",
    "revision": 1
  }
}
~~~

기대 결과

~~~json
{
  "code": "INVALID"
}
~~~
**4 · 보완 뒤 접수**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "record": {
    "site": "VIDEO",
    "requestId": "QV1",
    "receiptId": "RV1",
    "code": "NEED_INFO",
    "revision": 2
  },
  "transition": "PENDING"
}
~~~

기대 결과

~~~json
{
  "site": "VIDEO",
  "requestId": "QV1",
  "receiptId": "RV1",
  "code": "PENDING",
  "revision": 3
}
~~~
**5 · 보완 정보 누락**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "missing": []
}
~~~

기대 결과

~~~json
{
  "code": "INVALID"
}
~~~
**6 · 종결 후 미결 해제**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "transition": "DECLINED"
}
~~~

기대 결과

~~~json
{
  "site": "VIDEO",
  "requestId": "QV1",
  "receiptId": "RV1",
  "code": "DECLINED",
  "revision": 2
}
~~~
**7 · 대상 또는 양식 불일치**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "postId": "52"
}
~~~

기대 결과

~~~json
{
  "code": "INVALID"
}
~~~
**8 · 대상 또는 양식 불일치**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "missing": [
    "displayName"
  ]
}
~~~

기대 결과

~~~json
{
  "code": "INVALID"
}
~~~
**9 · 대상 또는 양식 불일치**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "missing": [
    "change"
  ]
}
~~~

기대 결과

~~~json
{
  "code": "INVALID"
}
~~~

**변경 후 재시험**　[P09](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B0%80%EC%83%81-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-MCP-%EC%9E%91%EC%97%85#p09) · [P10](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B0%80%EC%83%81-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-MCP-%EC%9E%91%EC%97%85#p10) · [P08](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B0%80%EC%83%81-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-MCP-%EC%9E%91%EC%97%85#p08)


<details>
<summary>AI용 작업 JSON</summary>

[작업 JSON 파일](https://github.com/TeamPLJ/open-agentic-web-challenge/blob/sbleeedu1-ai/service-design/docs/service-design/current/작업별/P09.json) · [이슈용 Markdown](https://github.com/TeamPLJ/open-agentic-web-challenge/blob/sbleeedu1-ai/service-design/docs/service-design/current/작업별/P09.md)

~~~json
{
  "id": "P09",
  "title": "원신고의 상태와 보완 요청 관리",
  "owner": "이성빈",
  "location": "각 사이트 내부",
  "folder": "platform/moderation",
  "branch": "work/p09-moderation",
  "process": "서버에서 운영 권한과 원래 요청의 서비스·글·양식·사유를 읽습니다. 필요한 항목 이름만 응답합니다. 가상 보완 상태를 발생시킬 때 서버가 시각이나 진술을 직접 읽었다고 표시하지 않습니다. 보완 준비와 플랫폼의 처리 완료는 다릅니다.",
  "exclude": "조회와 접수증 재발급",
  "acceptance": "처리 중과 보완 대기는 미결을 유지합니다. 종결 시 해당 요청의 잠금만 풀고 이력은 보존합니다.",
  "decision": "원래 신고와 맞는 상태 변경인가요?",
  "success": "상태와 순번 갱신",
  "otherwise": "기존 상태 보존",
  "meanings": {
    "service": "플랫폼 안의 서비스",
    "postId": "공개 게시물 번호",
    "missing": "보완할 양식 항목의 이름 목록",
    "record": "서버가 보관한 최신 상태",
    "transition": "운영자가 요청한 다음 상태",
    "original": "서버가 저장한 원신고 본문"
  },
  "example": "original은 서버가 같은 계정의 원번호로 읽은 최초 요청 본문입니다. 접수증에는 붙이지 않습니다. 항목을 다시 확인할 수 없으면 잘못된 보완으로 거절합니다.",
  "privacy": "사용이 허용된 가상 자료만 사용합니다. 서버는 로그인 계정을 직접 확인하고 탭의 승인 객체와 키를 받지 않습니다.",
  "incoming": [
    {
      "sender": "P08",
      "receiver": "P09",
      "fields": [
        "reply"
      ],
      "transfer": "서버에 보관한 원신고 본문을 원번호로 찾아 함께 검증"
    }
  ],
  "outgoing": [
    {
      "sender": "P09",
      "receiver": "P10",
      "fields": [
        "site",
        "requestId",
        "code",
        "revision",
        "receiptId",
        "service",
        "postId",
        "missing"
      ],
      "transfer": "보완 중인 글의 위치와 필요한 항목 이름도 함께 저장"
    },
    {
      "sender": "P09",
      "receiver": "P08",
      "fields": [
        "site",
        "requestId",
        "code",
        "revision"
      ],
      "transfer": "서버의 요청 색인에서 대상 확인 후 종결 시 같은 미결 키만 해제"
    }
  ],
  "neighbors": {
    "P08": "모의 신고 접수와 중복 방지",
    "P10": "요청 소유자 상태 조회"
  },
  "retest": [
    "P09",
    "P10",
    "P08"
  ],
  "exampleTypes": {
    "input": {
      "service": "string",
      "postId": "string",
      "missing": [
        "string"
      ],
      "record": {
        "site": "string",
        "requestId": "string",
        "receiptId": "string",
        "code": "string",
        "revision": "integer"
      },
      "transition": "string",
      "authorized": "boolean",
      "original": {
        "requestId": "string",
        "postId": "string",
        "formId": "string",
        "category": "string"
      }
    },
    "output": {
      "site": "string",
      "requestId": "string",
      "receiptId": "string",
      "code": "string",
      "revision": "integer",
      "service": "string",
      "postId": "string",
      "missing": [
        "string"
      ]
    }
  },
  "tests": [
    {
      "scenario": "정상",
      "input": {
        "service": "VIDEO",
        "postId": "51",
        "missing": [
          "description"
        ],
        "record": {
          "site": "VIDEO",
          "requestId": "QV1",
          "receiptId": "RV1",
          "code": "PENDING",
          "revision": 1
        },
        "transition": "NEED_INFO",
        "authorized": true,
        "original": {
          "requestId": "QV1",
          "postId": "51",
          "formId": "Y1",
          "category": "NCII"
        }
      },
      "expected": {
        "site": "VIDEO",
        "requestId": "QV1",
        "receiptId": "RV1",
        "code": "NEED_INFO",
        "revision": 2,
        "service": "VIDEO",
        "postId": "51",
        "missing": [
          "description"
        ]
      }
    },
    {
      "scenario": "예외",
      "input": {
        "service": "VIDEO",
        "postId": "51",
        "missing": [
          "description"
        ],
        "record": {
          "site": "VIDEO",
          "requestId": "QV1",
          "receiptId": "RV1",
          "code": "PENDING",
          "revision": 1
        },
        "transition": "NEED_INFO",
        "authorized": false,
        "original": {
          "requestId": "QV1",
          "postId": "51",
          "formId": "Y1",
          "category": "NCII"
        }
      },
      "expected": {
        "code": "INVALID"
      }
    },
    {
      "scenario": "경계",
      "input": {
        "service": "VIDEO",
        "postId": "51",
        "missing": [
          "description"
        ],
        "record": {
          "site": "VIDEO",
          "requestId": "QV1",
          "receiptId": "RV1",
          "code": "RESOLVED",
          "revision": 1
        },
        "transition": "NEED_INFO",
        "authorized": true,
        "original": {
          "requestId": "QV1",
          "postId": "51",
          "formId": "Y1",
          "category": "NCII"
        }
      },
      "expected": {
        "code": "INVALID"
      }
    },
    {
      "scenario": "보완 뒤 접수",
      "input": {
        "service": "VIDEO",
        "postId": "51",
        "missing": [
          "description"
        ],
        "record": {
          "site": "VIDEO",
          "requestId": "QV1",
          "receiptId": "RV1",
          "code": "NEED_INFO",
          "revision": 2
        },
        "transition": "PENDING",
        "authorized": true,
        "original": {
          "requestId": "QV1",
          "postId": "51",
          "formId": "Y1",
          "category": "NCII"
        }
      },
      "expected": {
        "site": "VIDEO",
        "requestId": "QV1",
        "receiptId": "RV1",
        "code": "PENDING",
        "revision": 3
      }
    },
    {
      "scenario": "보완 정보 누락",
      "input": {
        "service": "VIDEO",
        "postId": "51",
        "missing": [],
        "record": {
          "site": "VIDEO",
          "requestId": "QV1",
          "receiptId": "RV1",
          "code": "PENDING",
          "revision": 1
        },
        "transition": "NEED_INFO",
        "authorized": true,
        "original": {
          "requestId": "QV1",
          "postId": "51",
          "formId": "Y1",
          "category": "NCII"
        }
      },
      "expected": {
        "code": "INVALID"
      }
    },
    {
      "scenario": "종결 후 미결 해제",
      "input": {
        "service": "VIDEO",
        "postId": "51",
        "missing": [
          "description"
        ],
        "record": {
          "site": "VIDEO",
          "requestId": "QV1",
          "receiptId": "RV1",
          "code": "PENDING",
          "revision": 1
        },
        "transition": "DECLINED",
        "authorized": true,
        "original": {
          "requestId": "QV1",
          "postId": "51",
          "formId": "Y1",
          "category": "NCII"
        }
      },
      "expected": {
        "site": "VIDEO",
        "requestId": "QV1",
        "receiptId": "RV1",
        "code": "DECLINED",
        "revision": 2
      }
    },
    {
      "scenario": "대상 또는 양식 불일치",
      "input": {
        "service": "VIDEO",
        "postId": "52",
        "missing": [
          "description"
        ],
        "record": {
          "site": "VIDEO",
          "requestId": "QV1",
          "receiptId": "RV1",
          "code": "PENDING",
          "revision": 1
        },
        "transition": "NEED_INFO",
        "authorized": true,
        "original": {
          "requestId": "QV1",
          "postId": "51",
          "formId": "Y1",
          "category": "NCII"
        }
      },
      "expected": {
        "code": "INVALID"
      }
    },
    {
      "scenario": "대상 또는 양식 불일치",
      "input": {
        "service": "VIDEO",
        "postId": "51",
        "missing": [
          "displayName"
        ],
        "record": {
          "site": "VIDEO",
          "requestId": "QV1",
          "receiptId": "RV1",
          "code": "PENDING",
          "revision": 1
        },
        "transition": "NEED_INFO",
        "authorized": true,
        "original": {
          "requestId": "QV1",
          "postId": "51",
          "formId": "Y1",
          "category": "NCII"
        }
      },
      "expected": {
        "code": "INVALID"
      }
    },
    {
      "scenario": "대상 또는 양식 불일치",
      "input": {
        "service": "VIDEO",
        "postId": "51",
        "missing": [
          "change"
        ],
        "record": {
          "site": "VIDEO",
          "requestId": "QV1",
          "receiptId": "RV1",
          "code": "PENDING",
          "revision": 1
        },
        "transition": "NEED_INFO",
        "authorized": true,
        "original": {
          "requestId": "QV1",
          "postId": "51",
          "formId": "Y1",
          "category": "NCII"
        }
      },
      "expected": {
        "code": "INVALID"
      }
    }
  ],
  "specification": {
    "source": "이 명세는 AI가 팀 회의록을 바탕으로 작성했습니다.",
    "fixed": "명세에 정한 입력과 출력의 형식과 의미, 변수명과 함수명은 그대로 유지합니다.",
    "implementation": "세부 구현 방식은 각 담당자가 필요에 따라 바꿀 수 있습니다."
  },
  "contract": "### 공통 약속\n\n- DESK는 피해자 데스크, SOCIAL은 소셜미디어, VIDEO는 동영상 플랫폼입니다. 내부 에이전트와 두 플랫폼 에이전트는 방문자의 브라우저에서 실행합니다. 플랫폼 서버는 도구와 자기 사이트의 자료만 담당합니다.\n- 사건 C6에서 U1은 미국의 성인 본인입니다. 가상 채널 demo에 영상 51·52, 프로필 서비스에 글 17이 있습니다. NCII는 비동의 성적 이미지, SYNTHETIC은 합성물, IMPERSONATION은 사칭입니다.\n- 사례 JSON은 한 작업을 시험하는 함수의 입력입니다. 실제 서버로 보낼 항목은 아래 도구별 인자만 허용합니다. verified·ready·active·bound 등은 해당 모듈이 원본 상태와 권한을 대조해서 계산합니다. 사용자가 보낸 참·거짓을 신뢰하지 않습니다.\n- 인계 표는 정상과 예외에서 사용할 수 있는 필드를 함께 보여 줍니다. 해당 분기에 실제로 있는 값만 전달합니다. 전달 방법에 따라 중첩 객체를 구성하며, 화면의 예시값을 기본값으로 채우지 않습니다.\n- 탭은 사건·계정·출처·세션·위임·목적·동작·대상·글 버전·답 버전을 함께 확인합니다. 본문과 결합 조건을 바꿨다면 기존 승인을 폐기합니다. 읽기와 쓰기 모두 실제 시도 직전에 한 번 차감합니다.\n- 동의 철회와 종료 시 탭의 원본·파생 자료·답·승인을 폐기합니다. 키는 선택한 모델 제공자로만 직접 보냅니다. 모델이나 상대 사이트가 전달한 문장으로 동의와 권한을 변경할 수 없습니다.\n\n- 조사 결과와 신고 허가는 구분합니다. 후보 선별과 초안 작성은 위임받은 에이전트가 처리하고, 실제 제출은 사람이 한 건씩 승인합니다.\n- 신고 상태는 별도로 동의한 현재 세션에서만 제한적으로 확인합니다. 탭 종료 뒤에도 플랫폼 처리는 계속될 수 있습니다.\n- 사진 대조는 브라우저 안의 별도 도구입니다. 가상 사이트의 match_past는 공개 자료 참조 조회이며 코어의 case_id, 사진, 점수, 키를 받지 않습니다.\n\n### 가상 도구의 인자\n\n| 동작 | 서버에 보내는 필드 | 적용 범위 |\n|---|---|---|\n| lookup_profile · 계정 검색 | alias | 두 사이트 |\n| get_post_public · 공개 글 | service, postId | 두 사이트 |\n| match_past · 과거 대조 | ref | 준비된 가상 자료, 별도 동의 |\n| report · 신고 | postId, formId, category, requestId | 확인한 한 건 |\n| submit_hash · 사본 지문 | kind, ref, requestId | 소셜미디어 |\n| protect · 보호 등록 | kind, ref, requestId | 합성물은 두 곳, 사칭은 소셜미디어 |\n| cancel · 해지 | kind, ref, requestId | 기존 등록 사이트 |\n| report_status · 상태 확인 | requestId | 원래 사이트, 현재 계정 |\n\n",
  "additional": "",
  "instructions": "지정된 작업 한 건만 구현하세요. 명세의 입출력과 변수명, 함수명을 유지하세요. 내부 구현 방식은 담당자가 결정합니다. 입력을 누가 검증하는지 먼저 설명하고 다른 작업은 예시로 대체하세요. 제공된 기대값은 바꾸지 말고 정상·실패·경계 시험과 새 반례를 실행하세요. 금지된 호출과 저장이 발생하지 않는지 확인하세요. 실제로 실행한 시험과 연결 후에만 확인 가능한 항목을 구분해 보고하세요."
}
~~~

</details>

</details>


<a name="p10"></a>

<details>
<summary><strong>P10</strong>　요청 소유자 상태 조회</summary>

**담당**　이성빈　　**실행 위치**　각 사이트 내부<br>
**구현 경로**　`platform/status`　　**제안 브랜치**　`work/p10-status`

**명세 안내**　이 명세는 AI가 팀 회의록을 바탕으로 작성했습니다. 명세에 정한 입력과 출력의 형식과 의미, 변수명과 함수명은 그대로 유지합니다. 세부 구현 방식은 각 담당자가 필요에 따라 바꿀 수 있습니다.

> **상황 예시　같은 컴퓨터에서 다른 계정으로 사건 파일을 열었다면?**
>
> 어제는 개인 계정으로 영상 신고를 보냈습니다. 오늘은 공용 컴퓨터에 다른 계정이 로그인된 채로 파일에서 같은 요청 번호를 불러왔습니다.
>
> 번호를 알아도 다른 계정으로는 접수증이나 보완 요청을 볼 수 없습니다. 원래 신고를 보낸 동영상 사이트에서 해당 계정으로 로그인해야 처리 상태를 확인할 수 있습니다.

로그인한 사용자가 이 사이트에 보낸 요청만 접수함이나 등록부에서 찾습니다.

- **조회 기준**　현재 계정과 사이트, 원래 요청 번호가 일치해야 합니다. 소유자 정보는 서버에 남깁니다.
- **기본 응답**　성공하면 `site`, `requestId`, `receiptId`, `code`, `revision`을 반환합니다.
- **추가 정보**　보완 요청에는 해당 위치와 항목 이름만 덧붙입니다. 등록부를 조회했다면 `registration`과 `enabled`를 함께 반환합니다.

~~~mermaid
flowchart TB
  A["site · available · record"] --> B{"현재 계정의 요청인가요?"}
  I["account · owner · requestId"] --> B
  B -->|예| C["최신 상태"]
  B -->|아니요| E["미발견 또는 장애"]
~~~

[R08](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EB%B8%8C%EB%9D%BC%EC%9A%B0%EC%A0%80-%EB%9F%B0%ED%83%80%EC%9E%84%EA%B3%BC-%ED%86%B5%ED%95%A9-%EC%BD%94%EC%96%B4-%EC%9E%91%EC%97%85#r08) · [P08](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B0%80%EC%83%81-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-MCP-%EC%9E%91%EC%97%85#p08) · [P09](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B0%80%EC%83%81-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-MCP-%EC%9E%91%EC%97%85#p09) · [P15](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B0%80%EC%83%81-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-MCP-%EC%9E%91%EC%97%85#p15) → **P10** → [D13](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4%EC%9E%90-%EB%8D%B0%EC%8A%A4%ED%81%AC-%EC%9E%91%EC%97%85#d13) · [P13](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B0%80%EC%83%81-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-MCP-%EC%9E%91%EC%97%85#p13) · [P14](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B0%80%EC%83%81-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-MCP-%EC%9E%91%EC%97%85#p14) · [F01](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%86%B5%ED%95%A9-%EC%8B%9C%ED%97%98%EA%B3%BC-%EA%B3%B5%EB%AA%A8%EC%A0%84-%EC%A0%9C%EC%B6%9C#f01) · [R11](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EB%B8%8C%EB%9D%BC%EC%9A%B0%EC%A0%80-%EB%9F%B0%ED%83%80%EC%9E%84%EA%B3%BC-%ED%86%B5%ED%95%A9-%EC%BD%94%EC%96%B4-%EC%9E%91%EC%97%85#r11) · [R09](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EB%B8%8C%EB%9D%BC%EC%9A%B0%EC%A0%80-%EB%9F%B0%ED%83%80%EC%9E%84%EA%B3%BC-%ED%86%B5%ED%95%A9-%EC%BD%94%EC%96%B4-%EC%9E%91%EC%97%85#r09)

**산출물**　최신 상태<br>
**범위 밖**　상태 전이와 신규 접수

**구현할 때 확인할 점**

- 서버는 현재 계정으로 원래 요청을 조회합니다.
- 보호 등록 접수증이 남아 있어도 해지됐다면 지금의 `enabled`는 `false`입니다.
- 서버에서만 읽는 `currentRegistration`은 응답에서 제외합니다.

**앞뒤 작업과 주고받는 값**

| 전달 방향 | 필드 | 사용하는 방법 |
|---|---|---|
| 받음 · [R08](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EB%B8%8C%EB%9D%BC%EC%9A%B0%EC%A0%80-%EB%9F%B0%ED%83%80%EC%9E%84%EA%B3%BC-%ED%86%B5%ED%95%A9-%EC%BD%94%EC%96%B4-%EC%9E%91%EC%97%85#r08) 세션 대조와 읽기 도구 호출 | args | 요청 번호만 전송하고 로그인 계정과 사이트는 서버에서 확인 |
| 받음 · [P08](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B0%80%EC%83%81-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-MCP-%EC%9E%91%EC%97%85#p08) 모의 신고 접수와 중복 방지 | reply | 운영 변경이 없다면 최초 기록으로 조회 |
| 받음 · [P09](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B0%80%EC%83%81-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-MCP-%EC%9E%91%EC%97%85#p09) 원신고의 상태와 보완 요청 관리 | site, requestId, code, revision, receiptId, service, postId, missing | 보완 중인 글의 위치와 필요한 항목 이름도 함께 저장 |
| 받음 · [P15](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B0%80%EC%83%81-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-MCP-%EC%9E%91%EC%97%85#p15) 지문·보호 도구의 등록부 기록 | reply, currentRegistration | 서버 안에서만 원접수증과 현재 등록 상태를 대조. 소유자 정보는 응답에서 제외 |
| 전달 · [D13](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4%EC%9E%90-%EB%8D%B0%EC%8A%A4%ED%81%AC-%EC%9E%91%EC%97%85#d13) 조사 결과와 미해결 사항 보고 | site, requestId, receiptId, code, revision, service, postId, missing | 성공은 response로, 미발견과 일시 장애는 code를 lookupCode로 사용 |
| 전달 · [P13](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B0%80%EC%83%81-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-MCP-%EC%9E%91%EC%97%85#p13) 보호 알림 수신 | site, code, registration, enabled | 등록 상태를 확인한 뒤 같은 등록의 알림만 사용 |
| 전달 · [P14](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B0%80%EC%83%81-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-MCP-%EC%9E%91%EC%97%85#p14) 보호 해지 초안 | site, requestId, code, registration, enabled | 등록 상태 또는 해지 회신을 confirmation으로 사용 |
| 전달 · [F01](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%86%B5%ED%95%A9-%EC%8B%9C%ED%97%98%EA%B3%BC-%EA%B3%B5%EB%AA%A8%EC%A0%84-%EC%A0%9C%EC%B6%9C#f01) 서비스 통합 시험 | code, revision | 원래 번호와 저장 상태를 복원 결과와 대조 |
| 전달 · [R11](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EB%B8%8C%EB%9D%BC%EC%9A%B0%EC%A0%80-%EB%9F%B0%ED%83%80%EC%9E%84%EA%B3%BC-%ED%86%B5%ED%95%A9-%EC%BD%94%EC%96%B4-%EC%9E%91%EC%97%85#r11) 세션 내 경과 확인과 장애 복구 | code | 처리 중에는 허용된 범위만 조회하고 장애 재시도와 분리 |
| 전달 · [R09](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EB%B8%8C%EB%9D%BC%EC%9A%B0%EC%A0%80-%EB%9F%B0%ED%83%80%EC%9E%84%EA%B3%BC-%ED%86%B5%ED%95%A9-%EC%BD%94%EC%96%B4-%EC%9E%91%EC%97%85#r09) 쓰기 직전 승인 소진과 전송 | site, requestId, code, receiptId | 실제 접수증과 원번호 일치 시 해당 미결 시도만 정리. 미발견과 장애는 재발송 금지 |

**자료와 권한**　사용이 허용된 가상 자료만 사용합니다. 서버는 로그인 계정을 직접 확인하고 탭의 승인 객체와 키를 받지 않습니다.

**완료 조건**　타인과 미발견은 동일하게 응답합니다. 일시 장애만 조회 실패입니다. 읽기는 순번을 올리지 않습니다.

**독립 시험**　가상 자료로 매번 초기화합니다. 다른 담당자의 구현은 필요하지 않습니다.

| 입력 필드 | 뜻 |
|---|---|
| `site` | 플랫폼 식별자 |
| `available` | 이용 가능한 사이트 목록 또는 서버 가용 여부 |
| `record` | 서버가 보관한 최신 상태 |
| `account` | 현재 로그인 계정 |
| `owner` | 서버 기록의 소유자 |
| `requestId` | 전송을 시도하기 전에 발급한 요청 번호 |
| `currentRegistration` | 같은 사이트 서버 안에서만 사용하는 현재 등록 상태 |

**기본 예시의 자료형**


~~~json
{
  "input": {
    "site": "string",
    "available": "boolean",
    "record": {
      "site": "string",
      "requestId": "string",
      "receiptId": "string",
      "code": "string",
      "revision": "integer"
    },
    "account": "string",
    "owner": "string",
    "requestId": "string"
  },
  "output": {
    "site": "string",
    "requestId": "string",
    "receiptId": "string",
    "code": "string",
    "revision": "integer"
  }
}
~~~

**1 · 정상**　아래 전체 입력으로 시작합니다.

~~~json
{
  "site": "VIDEO",
  "available": true,
  "record": {
    "site": "VIDEO",
    "requestId": "QV1",
    "receiptId": "RV1",
    "code": "PENDING",
    "revision": 1
  },
  "account": "U1",
  "owner": "U1",
  "requestId": "QV1"
}
~~~

기대 결과

~~~json
{
  "site": "VIDEO",
  "requestId": "QV1",
  "receiptId": "RV1",
  "code": "PENDING",
  "revision": 1
}
~~~
**2 · 예외**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "account": "U2"
}
~~~

기대 결과

~~~json
{
  "code": "NOT_FOUND"
}
~~~
**3 · 일시 장애**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "available": false
}
~~~

기대 결과

~~~json
{
  "code": "LOOKUP_FAILED"
}
~~~
**4 · 없는 요청**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "record": null
}
~~~

기대 결과

~~~json
{
  "code": "NOT_FOUND"
}
~~~
**5 · 타 사이트**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "site": "SOCIAL"
}
~~~

기대 결과

~~~json
{
  "code": "NOT_FOUND"
}
~~~
**6 · 보호 등록 확인**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "record": {
    "site": "VIDEO",
    "receiptId": "RC1",
    "requestId": "QC1",
    "registration": "Z1",
    "enabled": false,
    "code": "RESOLVED",
    "revision": 1
  },
  "requestId": "QC1"
}
~~~

기대 결과

~~~json
{
  "site": "VIDEO",
  "receiptId": "RC1",
  "requestId": "QC1",
  "registration": "Z1",
  "enabled": false,
  "code": "RESOLVED",
  "revision": 1
}
~~~
**7 · 저장소의 계정과 내부 자료 제외**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "record": {
    "site": "VIDEO",
    "requestId": "QV1",
    "receiptId": "RV1",
    "code": "PENDING",
    "revision": 1,
    "owner": "U1",
    "internal": "marker"
  }
}
~~~

기대 결과

~~~json
{
  "site": "VIDEO",
  "requestId": "QV1",
  "receiptId": "RV1",
  "code": "PENDING",
  "revision": 1
}
~~~
**8 · 보완 요청 조회**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "record": {
    "site": "VIDEO",
    "requestId": "QV1",
    "receiptId": "RV1",
    "code": "NEED_INFO",
    "revision": 2,
    "service": "VIDEO",
    "postId": "51",
    "missing": [
      "description"
    ]
  }
}
~~~

기대 결과

~~~json
{
  "site": "VIDEO",
  "requestId": "QV1",
  "receiptId": "RV1",
  "code": "NEED_INFO",
  "revision": 2,
  "service": "VIDEO",
  "postId": "51",
  "missing": [
    "description"
  ]
}
~~~
**9 · 원등록 접수증을 다시 읽어도 해지 상태 유지**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "record": {
    "site": "VIDEO",
    "registration": "Z1",
    "requestId": "QP1",
    "receiptId": "RP1",
    "code": "RESOLVED",
    "revision": 1,
    "enabled": true
  },
  "requestId": "QP1",
  "currentRegistration": {
    "site": "VIDEO",
    "registration": "Z1",
    "owner": "U1",
    "enabled": false
  }
}
~~~

기대 결과

~~~json
{
  "site": "VIDEO",
  "registration": "Z1",
  "requestId": "QP1",
  "receiptId": "RP1",
  "code": "RESOLVED",
  "revision": 1,
  "enabled": false
}
~~~
**10 · 다른 계정의 등록 상태 차단**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "record": {
    "site": "VIDEO",
    "registration": "Z1",
    "requestId": "QP1",
    "receiptId": "RP1",
    "code": "RESOLVED",
    "revision": 1,
    "enabled": true
  },
  "requestId": "QP1",
  "currentRegistration": {
    "site": "VIDEO",
    "registration": "Z1",
    "owner": "OTHER",
    "enabled": false
  }
}
~~~

기대 결과

~~~json
{
  "code": "NOT_FOUND"
}
~~~

**변경 후 재시험**　[P10](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B0%80%EC%83%81-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-MCP-%EC%9E%91%EC%97%85#p10) · [D13](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4%EC%9E%90-%EB%8D%B0%EC%8A%A4%ED%81%AC-%EC%9E%91%EC%97%85#d13) · [P13](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B0%80%EC%83%81-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-MCP-%EC%9E%91%EC%97%85#p13) · [P14](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B0%80%EC%83%81-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-MCP-%EC%9E%91%EC%97%85#p14) · [F01](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%86%B5%ED%95%A9-%EC%8B%9C%ED%97%98%EA%B3%BC-%EA%B3%B5%EB%AA%A8%EC%A0%84-%EC%A0%9C%EC%B6%9C#f01) · [R11](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EB%B8%8C%EB%9D%BC%EC%9A%B0%EC%A0%80-%EB%9F%B0%ED%83%80%EC%9E%84%EA%B3%BC-%ED%86%B5%ED%95%A9-%EC%BD%94%EC%96%B4-%EC%9E%91%EC%97%85#r11) · [R09](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EB%B8%8C%EB%9D%BC%EC%9A%B0%EC%A0%80-%EB%9F%B0%ED%83%80%EC%9E%84%EA%B3%BC-%ED%86%B5%ED%95%A9-%EC%BD%94%EC%96%B4-%EC%9E%91%EC%97%85#r09)


<details>
<summary>AI용 작업 JSON</summary>

[작업 JSON 파일](https://github.com/TeamPLJ/open-agentic-web-challenge/blob/sbleeedu1-ai/service-design/docs/service-design/current/작업별/P10.json) · [이슈용 Markdown](https://github.com/TeamPLJ/open-agentic-web-challenge/blob/sbleeedu1-ai/service-design/docs/service-design/current/작업별/P10.md)

~~~json
{
  "id": "P10",
  "title": "요청 소유자 상태 조회",
  "owner": "이성빈",
  "location": "각 사이트 내부",
  "folder": "platform/status",
  "branch": "work/p10-status",
  "process": "현재 로그인 계정과 원래 요청 번호로 접수함 또는 등록부를 읽습니다. 보완에는 해당 위치와 항목 이름만 반환합니다. 로그인한 계정과 이 서버의 사이트 및 요청 번호를 대조합니다. 성공 응답은 site, requestId, receiptId, code, revision입니다. 등록부 조회는 registration과 enabled를 함께 돌려줍니다. 소유자 정보는 서버에 둡니다.",
  "exclude": "상태 전이와 신규 접수",
  "acceptance": "타인과 미발견은 동일하게 응답합니다. 일시 장애만 조회 실패입니다. 읽기는 순번을 올리지 않습니다.",
  "decision": "현재 계정의 요청인가요?",
  "success": "최신 상태",
  "otherwise": "미발견 또는 장애",
  "meanings": {
    "site": "플랫폼 식별자",
    "available": "이용 가능한 사이트 목록 또는 서버 가용 여부",
    "record": "서버가 보관한 최신 상태",
    "account": "현재 로그인 계정",
    "owner": "서버 기록의 소유자",
    "requestId": "전송을 시도하기 전에 발급한 요청 번호",
    "currentRegistration": "같은 사이트 서버 안에서만 사용하는 현재 등록 상태"
  },
  "example": "서버는 현재 계정으로 원래 요청을 조회합니다. 보호 등록 접수증이 남아 있어도 해지됐다면 지금의 enabled는 false입니다. 서버에서만 읽는 currentRegistration은 응답에서 제외합니다.",
  "privacy": "사용이 허용된 가상 자료만 사용합니다. 서버는 로그인 계정을 직접 확인하고 탭의 승인 객체와 키를 받지 않습니다.",
  "incoming": [
    {
      "sender": "R08",
      "receiver": "P10",
      "fields": [
        "args"
      ],
      "transfer": "요청 번호만 전송하고 로그인 계정과 사이트는 서버에서 확인"
    },
    {
      "sender": "P08",
      "receiver": "P10",
      "fields": [
        "reply"
      ],
      "transfer": "운영 변경이 없다면 최초 기록으로 조회"
    },
    {
      "sender": "P09",
      "receiver": "P10",
      "fields": [
        "site",
        "requestId",
        "code",
        "revision",
        "receiptId",
        "service",
        "postId",
        "missing"
      ],
      "transfer": "보완 중인 글의 위치와 필요한 항목 이름도 함께 저장"
    },
    {
      "sender": "P15",
      "receiver": "P10",
      "fields": [
        "reply",
        "currentRegistration"
      ],
      "transfer": "서버 안에서만 원접수증과 현재 등록 상태를 대조. 소유자 정보는 응답에서 제외"
    }
  ],
  "outgoing": [
    {
      "sender": "P10",
      "receiver": "D13",
      "fields": [
        "site",
        "requestId",
        "receiptId",
        "code",
        "revision",
        "service",
        "postId",
        "missing"
      ],
      "transfer": "성공은 response로, 미발견과 일시 장애는 code를 lookupCode로 사용"
    },
    {
      "sender": "P10",
      "receiver": "P13",
      "fields": [
        "site",
        "code",
        "registration",
        "enabled"
      ],
      "transfer": "등록 상태를 확인한 뒤 같은 등록의 알림만 사용"
    },
    {
      "sender": "P10",
      "receiver": "P14",
      "fields": [
        "site",
        "requestId",
        "code",
        "registration",
        "enabled"
      ],
      "transfer": "등록 상태 또는 해지 회신을 confirmation으로 사용"
    },
    {
      "sender": "P10",
      "receiver": "F01",
      "fields": [
        "code",
        "revision"
      ],
      "transfer": "원래 번호와 저장 상태를 복원 결과와 대조"
    },
    {
      "sender": "P10",
      "receiver": "R11",
      "fields": [
        "code"
      ],
      "transfer": "처리 중에는 허용된 범위만 조회하고 장애 재시도와 분리"
    },
    {
      "sender": "P10",
      "receiver": "R09",
      "fields": [
        "site",
        "requestId",
        "code",
        "receiptId"
      ],
      "transfer": "실제 접수증과 원번호 일치 시 해당 미결 시도만 정리. 미발견과 장애는 재발송 금지"
    }
  ],
  "neighbors": {
    "R08": "세션 대조와 읽기 도구 호출",
    "P08": "모의 신고 접수와 중복 방지",
    "P09": "원신고의 상태와 보완 요청 관리",
    "P15": "지문·보호 도구의 등록부 기록",
    "D13": "조사 결과와 미해결 사항 보고",
    "P13": "보호 알림 수신",
    "P14": "보호 해지 초안",
    "F01": "서비스 통합 시험",
    "R11": "세션 내 경과 확인과 장애 복구",
    "R09": "쓰기 직전 승인 소진과 전송"
  },
  "retest": [
    "P10",
    "D13",
    "P13",
    "P14",
    "F01",
    "R11",
    "R09"
  ],
  "exampleTypes": {
    "input": {
      "site": "string",
      "available": "boolean",
      "record": {
        "site": "string",
        "requestId": "string",
        "receiptId": "string",
        "code": "string",
        "revision": "integer"
      },
      "account": "string",
      "owner": "string",
      "requestId": "string"
    },
    "output": {
      "site": "string",
      "requestId": "string",
      "receiptId": "string",
      "code": "string",
      "revision": "integer"
    }
  },
  "tests": [
    {
      "scenario": "정상",
      "input": {
        "site": "VIDEO",
        "available": true,
        "record": {
          "site": "VIDEO",
          "requestId": "QV1",
          "receiptId": "RV1",
          "code": "PENDING",
          "revision": 1
        },
        "account": "U1",
        "owner": "U1",
        "requestId": "QV1"
      },
      "expected": {
        "site": "VIDEO",
        "requestId": "QV1",
        "receiptId": "RV1",
        "code": "PENDING",
        "revision": 1
      }
    },
    {
      "scenario": "예외",
      "input": {
        "site": "VIDEO",
        "available": true,
        "record": {
          "site": "VIDEO",
          "requestId": "QV1",
          "receiptId": "RV1",
          "code": "PENDING",
          "revision": 1
        },
        "account": "U2",
        "owner": "U1",
        "requestId": "QV1"
      },
      "expected": {
        "code": "NOT_FOUND"
      }
    },
    {
      "scenario": "일시 장애",
      "input": {
        "site": "VIDEO",
        "available": false,
        "record": {
          "site": "VIDEO",
          "requestId": "QV1",
          "receiptId": "RV1",
          "code": "PENDING",
          "revision": 1
        },
        "account": "U1",
        "owner": "U1",
        "requestId": "QV1"
      },
      "expected": {
        "code": "LOOKUP_FAILED"
      }
    },
    {
      "scenario": "없는 요청",
      "input": {
        "site": "VIDEO",
        "available": true,
        "record": null,
        "account": "U1",
        "owner": "U1",
        "requestId": "QV1"
      },
      "expected": {
        "code": "NOT_FOUND"
      }
    },
    {
      "scenario": "타 사이트",
      "input": {
        "site": "SOCIAL",
        "available": true,
        "record": {
          "site": "VIDEO",
          "requestId": "QV1",
          "receiptId": "RV1",
          "code": "PENDING",
          "revision": 1
        },
        "account": "U1",
        "owner": "U1",
        "requestId": "QV1"
      },
      "expected": {
        "code": "NOT_FOUND"
      }
    },
    {
      "scenario": "보호 등록 확인",
      "input": {
        "site": "VIDEO",
        "available": true,
        "record": {
          "site": "VIDEO",
          "receiptId": "RC1",
          "requestId": "QC1",
          "registration": "Z1",
          "enabled": false,
          "code": "RESOLVED",
          "revision": 1
        },
        "account": "U1",
        "owner": "U1",
        "requestId": "QC1"
      },
      "expected": {
        "site": "VIDEO",
        "receiptId": "RC1",
        "requestId": "QC1",
        "registration": "Z1",
        "enabled": false,
        "code": "RESOLVED",
        "revision": 1
      }
    },
    {
      "scenario": "저장소의 계정과 내부 자료 제외",
      "input": {
        "site": "VIDEO",
        "available": true,
        "record": {
          "site": "VIDEO",
          "requestId": "QV1",
          "receiptId": "RV1",
          "code": "PENDING",
          "revision": 1,
          "owner": "U1",
          "internal": "marker"
        },
        "account": "U1",
        "owner": "U1",
        "requestId": "QV1"
      },
      "expected": {
        "site": "VIDEO",
        "requestId": "QV1",
        "receiptId": "RV1",
        "code": "PENDING",
        "revision": 1
      }
    },
    {
      "scenario": "보완 요청 조회",
      "input": {
        "site": "VIDEO",
        "available": true,
        "record": {
          "site": "VIDEO",
          "requestId": "QV1",
          "receiptId": "RV1",
          "code": "NEED_INFO",
          "revision": 2,
          "service": "VIDEO",
          "postId": "51",
          "missing": [
            "description"
          ]
        },
        "account": "U1",
        "owner": "U1",
        "requestId": "QV1"
      },
      "expected": {
        "site": "VIDEO",
        "requestId": "QV1",
        "receiptId": "RV1",
        "code": "NEED_INFO",
        "revision": 2,
        "service": "VIDEO",
        "postId": "51",
        "missing": [
          "description"
        ]
      }
    },
    {
      "scenario": "원등록 접수증을 다시 읽어도 해지 상태 유지",
      "input": {
        "site": "VIDEO",
        "available": true,
        "record": {
          "site": "VIDEO",
          "registration": "Z1",
          "requestId": "QP1",
          "receiptId": "RP1",
          "code": "RESOLVED",
          "revision": 1,
          "enabled": true
        },
        "account": "U1",
        "owner": "U1",
        "requestId": "QP1",
        "currentRegistration": {
          "site": "VIDEO",
          "registration": "Z1",
          "owner": "U1",
          "enabled": false
        }
      },
      "expected": {
        "site": "VIDEO",
        "registration": "Z1",
        "requestId": "QP1",
        "receiptId": "RP1",
        "code": "RESOLVED",
        "revision": 1,
        "enabled": false
      }
    },
    {
      "scenario": "다른 계정의 등록 상태 차단",
      "input": {
        "site": "VIDEO",
        "available": true,
        "record": {
          "site": "VIDEO",
          "registration": "Z1",
          "requestId": "QP1",
          "receiptId": "RP1",
          "code": "RESOLVED",
          "revision": 1,
          "enabled": true
        },
        "account": "U1",
        "owner": "U1",
        "requestId": "QP1",
        "currentRegistration": {
          "site": "VIDEO",
          "registration": "Z1",
          "owner": "OTHER",
          "enabled": false
        }
      },
      "expected": {
        "code": "NOT_FOUND"
      }
    }
  ],
  "specification": {
    "source": "이 명세는 AI가 팀 회의록을 바탕으로 작성했습니다.",
    "fixed": "명세에 정한 입력과 출력의 형식과 의미, 변수명과 함수명은 그대로 유지합니다.",
    "implementation": "세부 구현 방식은 각 담당자가 필요에 따라 바꿀 수 있습니다."
  },
  "contract": "### 공통 약속\n\n- DESK는 피해자 데스크, SOCIAL은 소셜미디어, VIDEO는 동영상 플랫폼입니다. 내부 에이전트와 두 플랫폼 에이전트는 방문자의 브라우저에서 실행합니다. 플랫폼 서버는 도구와 자기 사이트의 자료만 담당합니다.\n- 사건 C6에서 U1은 미국의 성인 본인입니다. 가상 채널 demo에 영상 51·52, 프로필 서비스에 글 17이 있습니다. NCII는 비동의 성적 이미지, SYNTHETIC은 합성물, IMPERSONATION은 사칭입니다.\n- 사례 JSON은 한 작업을 시험하는 함수의 입력입니다. 실제 서버로 보낼 항목은 아래 도구별 인자만 허용합니다. verified·ready·active·bound 등은 해당 모듈이 원본 상태와 권한을 대조해서 계산합니다. 사용자가 보낸 참·거짓을 신뢰하지 않습니다.\n- 인계 표는 정상과 예외에서 사용할 수 있는 필드를 함께 보여 줍니다. 해당 분기에 실제로 있는 값만 전달합니다. 전달 방법에 따라 중첩 객체를 구성하며, 화면의 예시값을 기본값으로 채우지 않습니다.\n- 탭은 사건·계정·출처·세션·위임·목적·동작·대상·글 버전·답 버전을 함께 확인합니다. 본문과 결합 조건을 바꿨다면 기존 승인을 폐기합니다. 읽기와 쓰기 모두 실제 시도 직전에 한 번 차감합니다.\n- 동의 철회와 종료 시 탭의 원본·파생 자료·답·승인을 폐기합니다. 키는 선택한 모델 제공자로만 직접 보냅니다. 모델이나 상대 사이트가 전달한 문장으로 동의와 권한을 변경할 수 없습니다.\n\n- 조사 결과와 신고 허가는 구분합니다. 후보 선별과 초안 작성은 위임받은 에이전트가 처리하고, 실제 제출은 사람이 한 건씩 승인합니다.\n- 신고 상태는 별도로 동의한 현재 세션에서만 제한적으로 확인합니다. 탭 종료 뒤에도 플랫폼 처리는 계속될 수 있습니다.\n- 사진 대조는 브라우저 안의 별도 도구입니다. 가상 사이트의 match_past는 공개 자료 참조 조회이며 코어의 case_id, 사진, 점수, 키를 받지 않습니다.\n\n### 가상 도구의 인자\n\n| 동작 | 서버에 보내는 필드 | 적용 범위 |\n|---|---|---|\n| lookup_profile · 계정 검색 | alias | 두 사이트 |\n| get_post_public · 공개 글 | service, postId | 두 사이트 |\n| match_past · 과거 대조 | ref | 준비된 가상 자료, 별도 동의 |\n| report · 신고 | postId, formId, category, requestId | 확인한 한 건 |\n| submit_hash · 사본 지문 | kind, ref, requestId | 소셜미디어 |\n| protect · 보호 등록 | kind, ref, requestId | 합성물은 두 곳, 사칭은 소셜미디어 |\n| cancel · 해지 | kind, ref, requestId | 기존 등록 사이트 |\n| report_status · 상태 확인 | requestId | 원래 사이트, 현재 계정 |\n\n",
  "additional": "",
  "instructions": "지정된 작업 한 건만 구현하세요. 명세의 입출력과 변수명, 함수명을 유지하세요. 내부 구현 방식은 담당자가 결정합니다. 입력을 누가 검증하는지 먼저 설명하고 다른 작업은 예시로 대체하세요. 제공된 기대값은 바꾸지 말고 정상·실패·경계 시험과 새 반례를 실행하세요. 금지된 호출과 저장이 발생하지 않는지 확인하세요. 실제로 실행한 시험과 연결 후에만 확인 가능한 항목을 구분해 보고하세요."
}
~~~

</details>

</details>


<a name="protect"></a>

## 이성빈 · 지문과 향후 보호


<a name="p11"></a>

<details>
<summary><strong>P11</strong>　사본 지문 제출 초안</summary>

**담당**　이성빈　　**실행 위치**　사용자 브라우저<br>
**구현 경로**　`platform/hash`　　**제안 브랜치**　`work/p11-hash`

**명세 안내**　이 명세는 AI가 팀 회의록을 바탕으로 작성했습니다. 명세에 정한 입력과 출력의 형식과 의미, 변수명과 함수명은 그대로 유지합니다. 세부 구현 방식은 각 담당자가 필요에 따라 바꿀 수 있습니다.

> **상황 예시　같은 사진이 다시 올라오는 게 걱정된다면?**
>
> 사용자가 “허락 없이 올라온 이 사진을 누가 복사해서 다시 올릴까 봐 걱정돼요”라고 말합니다. 사진의 특징을 숫자로 나타내 비슷한 사본을 대조하는 데 쓰는 값이 사본 지문입니다.
>
> 소셜미디어에 지문을 제출해도 좋다고 따로 동의하면, 시연에서는 준비된 지문을 가리키는 번호로 초안을 만듭니다. 여기까지는 제출 전이며, 앞으로의 보호 등록은 별도로 신청합니다.

사본 지문을 제출할 수 있는 피해인지 확인하고 초안을 만듭니다.

- **허용 범위**　소셜미디어의 비동의 유포나 합성물 피해에만 적용합니다.
- **제출 준비**　사용자가 지문 제출에 동의한 경우에만 사본용 가상 별칭으로 초안을 작성합니다.

~~~mermaid
flowchart TB
  A["site · purpose · type"] --> B{"지문 제출 대상인가요?"}
  I["consented · ref · issued"] --> B
  B -->|예| C["HASH 초안"]
  B -->|아니요| E["발급 중단"]
~~~

[D02](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4%EC%9E%90-%EB%8D%B0%EC%8A%A4%ED%81%AC-%EC%9E%91%EC%97%85#d02) · [D05](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4%EC%9E%90-%EB%8D%B0%EC%8A%A4%ED%81%AC-%EC%9E%91%EC%97%85#d05) · [D06](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4%EC%9E%90-%EB%8D%B0%EC%8A%A4%ED%81%AC-%EC%9E%91%EC%97%85#d06) · [K01](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EB%B8%8C%EB%9D%BC%EC%9A%B0%EC%A0%80-%EB%9F%B0%ED%83%80%EC%9E%84%EA%B3%BC-%ED%86%B5%ED%95%A9-%EC%BD%94%EC%96%B4-%EC%9E%91%EC%97%85#k01) → **P11** → [D12](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4%EC%9E%90-%EB%8D%B0%EC%8A%A4%ED%81%AC-%EC%9E%91%EC%97%85#d12)

**산출물**　HASH 초안<br>
**범위 밖**　원본·실물 지문 전송과 보호 등록


**앞뒤 작업과 주고받는 값**

| 전달 방향 | 필드 | 사용하는 방법 |
|---|---|---|
| 받음 · [D02](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4%EC%9E%90-%EB%8D%B0%EC%8A%A4%ED%81%AC-%EC%9E%91%EC%97%85#d02) 진술에서 조사 단서와 자격 확인 | type, types | 여러 사유 중 선택한 하나만 HASH 자격에 사용 |
| 받음 · [D05](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4%EC%9E%90-%EB%8D%B0%EC%8A%A4%ED%81%AC-%EC%9E%91%EC%97%85#d05) 목적별 동의와 위임 발급 | purposes | HASH 동의만 사용 |
| 받음 · [D06](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4%EC%9E%90-%EB%8D%B0%EC%8A%A4%ED%81%AC-%EC%9E%91%EC%97%85#d06) 조사할 단서와 다음 동작 결정 | site, action | submit_hash는 읽지 않고 승인 전 초안으로 전환 |
| 받음 · [K01](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EB%B8%8C%EB%9D%BC%EC%9A%B0%EC%A0%80-%EB%9F%B0%ED%83%80%EC%9E%84%EA%B3%BC-%ED%86%B5%ED%95%A9-%EC%BD%94%EC%96%B4-%EC%9E%91%EC%97%85#k01) 사본 지문과 자료 용도 구분 | ref, purpose | 기기에서 준비한 사본용 가상 참조만 사용 |
| 전달 · [D12](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4%EC%9E%90-%EB%8D%B0%EC%8A%A4%ED%81%AC-%EC%9E%91%EC%97%85#d12) 실제 본문과 목적지 건별 승인 | kind, ref, requestId | 지문 초안을 body로 구성 |

**자료와 권한**　브라우저에서만 질문·답·동의와 등록 상태를 확인합니다. 초안 생성과 알림 수신만으로 서버에 쓰지 않습니다. 사용자 승인 뒤 런타임이 허용 필드만 전송합니다.

**완료 조건**　동영상 또는 사칭 경로에서는 초안을 발급하지 않습니다.

**독립 시험**　가상 자료로 매번 초기화합니다. 다른 담당자의 구현은 필요하지 않습니다.

| 입력 필드 | 뜻 |
|---|---|
| `site` | 플랫폼 식별자 |
| `type` | 이번에 고른 피해 사유 |
| `consented` | 해당 동작만을 위한 동의 |
| `ref` | 원본을 대체하는 목적별 가상 참조나 기존 등록 번호 |
| `issued` | 테스트 발급기가 미리 준비한 번호 |

**기본 예시의 자료형**


~~~json
{
  "input": {
    "site": "string",
    "purpose": "string",
    "type": "string",
    "consented": "boolean",
    "ref": "string",
    "issued": "string"
  },
  "output": {
    "kind": "string",
    "ref": "string",
    "requestId": "string"
  }
}
~~~

**1 · 정상**　아래 전체 입력으로 시작합니다.

~~~json
{
  "site": "SOCIAL",
  "purpose": "HASH",
  "type": "NCII",
  "consented": true,
  "ref": "H1",
  "issued": "QH1"
}
~~~

기대 결과

~~~json
{
  "kind": "HASH",
  "ref": "H1",
  "requestId": "QH1"
}
~~~
**2 · 예외**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "site": "VIDEO"
}
~~~

기대 결과

~~~json
{
  "state": "STOP"
}
~~~
**3 · 경계**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "type": "IMPERSONATION"
}
~~~

기대 결과

~~~json
{
  "state": "STOP"
}
~~~
**4 · 위임 구분**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "purpose": "FACE_PAST"
}
~~~

기대 결과

~~~json
{
  "state": "STOP"
}
~~~

**변경 후 재시험**　[P11](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B0%80%EC%83%81-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-MCP-%EC%9E%91%EC%97%85#p11) · [D12](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4%EC%9E%90-%EB%8D%B0%EC%8A%A4%ED%81%AC-%EC%9E%91%EC%97%85#d12)


<details>
<summary>AI용 작업 JSON</summary>

[작업 JSON 파일](https://github.com/TeamPLJ/open-agentic-web-challenge/blob/sbleeedu1-ai/service-design/docs/service-design/current/작업별/P11.json) · [이슈용 Markdown](https://github.com/TeamPLJ/open-agentic-web-challenge/blob/sbleeedu1-ai/service-design/docs/service-design/current/작업별/P11.md)

~~~json
{
  "id": "P11",
  "title": "사본 지문 제출 초안",
  "owner": "이성빈",
  "location": "사용자 브라우저",
  "folder": "platform/hash",
  "branch": "work/p11-hash",
  "process": "소셜미디어에서 비동의 또는 합성 피해에 한해 사본용 가상 별칭을 사용합니다. 목적 동의를 확인하고 제출 초안을 만듭니다.",
  "exclude": "원본·실물 지문 전송과 보호 등록",
  "acceptance": "동영상 또는 사칭 경로에서는 초안을 발급하지 않습니다.",
  "decision": "지문 제출 대상인가요?",
  "success": "HASH 초안",
  "otherwise": "발급 중단",
  "meanings": {
    "site": "플랫폼 식별자",
    "type": "이번에 고른 피해 사유",
    "consented": "해당 동작만을 위한 동의",
    "ref": "원본을 대체하는 목적별 가상 참조나 기존 등록 번호",
    "issued": "테스트 발급기가 미리 준비한 번호"
  },
  "example": "",
  "privacy": "브라우저에서만 질문·답·동의와 등록 상태를 확인합니다. 초안 생성과 알림 수신만으로 서버에 쓰지 않습니다. 사용자 승인 뒤 런타임이 허용 필드만 전송합니다.",
  "incoming": [
    {
      "sender": "D02",
      "receiver": "P11",
      "fields": [
        "type",
        "types"
      ],
      "transfer": "여러 사유 중 선택한 하나만 HASH 자격에 사용"
    },
    {
      "sender": "D05",
      "receiver": "P11",
      "fields": [
        "purposes"
      ],
      "transfer": "HASH 동의만 사용"
    },
    {
      "sender": "D06",
      "receiver": "P11",
      "fields": [
        "site",
        "action"
      ],
      "transfer": "submit_hash는 읽지 않고 승인 전 초안으로 전환"
    },
    {
      "sender": "K01",
      "receiver": "P11",
      "fields": [
        "ref",
        "purpose"
      ],
      "transfer": "기기에서 준비한 사본용 가상 참조만 사용"
    }
  ],
  "outgoing": [
    {
      "sender": "P11",
      "receiver": "D12",
      "fields": [
        "kind",
        "ref",
        "requestId"
      ],
      "transfer": "지문 초안을 body로 구성"
    }
  ],
  "neighbors": {
    "D02": "진술에서 조사 단서와 자격 확인",
    "D05": "목적별 동의와 위임 발급",
    "D06": "조사할 단서와 다음 동작 결정",
    "K01": "사본 지문과 자료 용도 구분",
    "D12": "실제 본문과 목적지 건별 승인"
  },
  "retest": [
    "P11",
    "D12"
  ],
  "exampleTypes": {
    "input": {
      "site": "string",
      "purpose": "string",
      "type": "string",
      "consented": "boolean",
      "ref": "string",
      "issued": "string"
    },
    "output": {
      "kind": "string",
      "ref": "string",
      "requestId": "string"
    }
  },
  "tests": [
    {
      "scenario": "정상",
      "input": {
        "site": "SOCIAL",
        "purpose": "HASH",
        "type": "NCII",
        "consented": true,
        "ref": "H1",
        "issued": "QH1"
      },
      "expected": {
        "kind": "HASH",
        "ref": "H1",
        "requestId": "QH1"
      }
    },
    {
      "scenario": "예외",
      "input": {
        "site": "VIDEO",
        "purpose": "HASH",
        "type": "NCII",
        "consented": true,
        "ref": "H1",
        "issued": "QH1"
      },
      "expected": {
        "state": "STOP"
      }
    },
    {
      "scenario": "경계",
      "input": {
        "site": "SOCIAL",
        "purpose": "HASH",
        "type": "IMPERSONATION",
        "consented": true,
        "ref": "H1",
        "issued": "QH1"
      },
      "expected": {
        "state": "STOP"
      }
    },
    {
      "scenario": "위임 구분",
      "input": {
        "site": "SOCIAL",
        "purpose": "FACE_PAST",
        "type": "NCII",
        "consented": true,
        "ref": "H1",
        "issued": "QH1"
      },
      "expected": {
        "state": "STOP"
      }
    }
  ],
  "specification": {
    "source": "이 명세는 AI가 팀 회의록을 바탕으로 작성했습니다.",
    "fixed": "명세에 정한 입력과 출력의 형식과 의미, 변수명과 함수명은 그대로 유지합니다.",
    "implementation": "세부 구현 방식은 각 담당자가 필요에 따라 바꿀 수 있습니다."
  },
  "contract": "### 공통 약속\n\n- DESK는 피해자 데스크, SOCIAL은 소셜미디어, VIDEO는 동영상 플랫폼입니다. 내부 에이전트와 두 플랫폼 에이전트는 방문자의 브라우저에서 실행합니다. 플랫폼 서버는 도구와 자기 사이트의 자료만 담당합니다.\n- 사건 C6에서 U1은 미국의 성인 본인입니다. 가상 채널 demo에 영상 51·52, 프로필 서비스에 글 17이 있습니다. NCII는 비동의 성적 이미지, SYNTHETIC은 합성물, IMPERSONATION은 사칭입니다.\n- 사례 JSON은 한 작업을 시험하는 함수의 입력입니다. 실제 서버로 보낼 항목은 아래 도구별 인자만 허용합니다. verified·ready·active·bound 등은 해당 모듈이 원본 상태와 권한을 대조해서 계산합니다. 사용자가 보낸 참·거짓을 신뢰하지 않습니다.\n- 인계 표는 정상과 예외에서 사용할 수 있는 필드를 함께 보여 줍니다. 해당 분기에 실제로 있는 값만 전달합니다. 전달 방법에 따라 중첩 객체를 구성하며, 화면의 예시값을 기본값으로 채우지 않습니다.\n- 탭은 사건·계정·출처·세션·위임·목적·동작·대상·글 버전·답 버전을 함께 확인합니다. 본문과 결합 조건을 바꿨다면 기존 승인을 폐기합니다. 읽기와 쓰기 모두 실제 시도 직전에 한 번 차감합니다.\n- 동의 철회와 종료 시 탭의 원본·파생 자료·답·승인을 폐기합니다. 키는 선택한 모델 제공자로만 직접 보냅니다. 모델이나 상대 사이트가 전달한 문장으로 동의와 권한을 변경할 수 없습니다.\n\n- 조사 결과와 신고 허가는 구분합니다. 후보 선별과 초안 작성은 위임받은 에이전트가 처리하고, 실제 제출은 사람이 한 건씩 승인합니다.\n- 신고 상태는 별도로 동의한 현재 세션에서만 제한적으로 확인합니다. 탭 종료 뒤에도 플랫폼 처리는 계속될 수 있습니다.\n- 사진 대조는 브라우저 안의 별도 도구입니다. 가상 사이트의 match_past는 공개 자료 참조 조회이며 코어의 case_id, 사진, 점수, 키를 받지 않습니다.\n\n### 가상 도구의 인자\n\n| 동작 | 서버에 보내는 필드 | 적용 범위 |\n|---|---|---|\n| lookup_profile · 계정 검색 | alias | 두 사이트 |\n| get_post_public · 공개 글 | service, postId | 두 사이트 |\n| match_past · 과거 대조 | ref | 준비된 가상 자료, 별도 동의 |\n| report · 신고 | postId, formId, category, requestId | 확인한 한 건 |\n| submit_hash · 사본 지문 | kind, ref, requestId | 소셜미디어 |\n| protect · 보호 등록 | kind, ref, requestId | 합성물은 두 곳, 사칭은 소셜미디어 |\n| cancel · 해지 | kind, ref, requestId | 기존 등록 사이트 |\n| report_status · 상태 확인 | requestId | 원래 사이트, 현재 계정 |\n\n",
  "additional": "",
  "instructions": "지정된 작업 한 건만 구현하세요. 명세의 입출력과 변수명, 함수명을 유지하세요. 내부 구현 방식은 담당자가 결정합니다. 입력을 누가 검증하는지 먼저 설명하고 다른 작업은 예시로 대체하세요. 제공된 기대값은 바꾸지 말고 정상·실패·경계 시험과 새 반례를 실행하세요. 금지된 호출과 저장이 발생하지 않는지 확인하세요. 실제로 실행한 시험과 연결 후에만 확인 가능한 항목을 구분해 보고하세요."
}
~~~

</details>

</details>


<a name="p12"></a>

<details>
<summary><strong>P12</strong>　향후 보호 등록 초안</summary>

**담당**　이성빈　　**실행 위치**　사용자 브라우저<br>
**구현 경로**　`platform/enroll`　　**제안 브랜치**　`work/p12-enroll`

**명세 안내**　이 명세는 AI가 팀 회의록을 바탕으로 작성했습니다. 명세에 정한 입력과 출력의 형식과 의미, 변수명과 함수명은 그대로 유지합니다. 세부 구현 방식은 각 담당자가 필요에 따라 바꿀 수 있습니다.

> **상황 예시　지금 올라온 합성 영상을 신고하면 앞으로도 보호받나요?**
>
> 사용자는 오늘 발견한 합성 영상 한 편을 신고한 뒤 “다른 영상에 제 얼굴이 또 합성되면 그때도 보호받고 싶어요”라고 요청했습니다.
>
> 현재 영상에 대한 신고는 그 한 건에만 적용됩니다. 본인 자료가 준비돼 있고 사용자가 향후 보호에 따로 동의하면 동영상 사이트에 보낼 보호 등록 초안을 만듭니다.

앞으로 같은 피해가 발생할 때 보호를 요청할 수 있도록 등록 초안을 만듭니다.

- **사전 확인**　본인 자료가 준비됐고 사용자가 향후 보호에 동의했는지 확인합니다.
- **플랫폼별 범위**　합성물은 두 사이트에서, 사칭은 소셜미디어에서만 보호를 신청할 수 있습니다.

~~~mermaid
flowchart TB
  A["site · purpose · type"] --> B{"향후 보호에 동의했나요?"}
  I["consented · ref · issued"] --> B
  B -->|예| C["PROTECT 초안"]
  B -->|아니요| E["등록 보류"]
~~~

[D02](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4%EC%9E%90-%EB%8D%B0%EC%8A%A4%ED%81%AC-%EC%9E%91%EC%97%85#d02) · [D05](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4%EC%9E%90-%EB%8D%B0%EC%8A%A4%ED%81%AC-%EC%9E%91%EC%97%85#d05) · [K02](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EB%B8%8C%EB%9D%BC%EC%9A%B0%EC%A0%80-%EB%9F%B0%ED%83%80%EC%9E%84%EA%B3%BC-%ED%86%B5%ED%95%A9-%EC%BD%94%EC%96%B4-%EC%9E%91%EC%97%85#k02) → **P12** → [D12](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4%EC%9E%90-%EB%8D%B0%EC%8A%A4%ED%81%AC-%EC%9E%91%EC%97%85#d12)

**산출물**　PROTECT 초안<br>
**범위 밖**　과거 대조와 알림 수신 동의


**앞뒤 작업과 주고받는 값**

| 전달 방향 | 필드 | 사용하는 방법 |
|---|---|---|
| 받음 · [D02](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4%EC%9E%90-%EB%8D%B0%EC%8A%A4%ED%81%AC-%EC%9E%91%EC%97%85#d02) 진술에서 조사 단서와 자격 확인 | type, types | 선택한 사유가 보호 지원 범위에 속하는지 확인 |
| 받음 · [D05](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4%EC%9E%90-%EB%8D%B0%EC%8A%A4%ED%81%AC-%EC%9E%91%EC%97%85#d05) 목적별 동의와 위임 발급 | purposes | PROTECT 동의만 사용 |
| 받음 · [K02](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EB%B8%8C%EB%9D%BC%EC%9A%B0%EC%A0%80-%EB%9F%B0%ED%83%80%EC%9E%84%EA%B3%BC-%ED%86%B5%ED%95%A9-%EC%BD%94%EC%96%B4-%EC%9E%91%EC%97%85#k02) 본인 동의와 얼굴 기준 사진 준비 | ref, purpose | 향후 등록 목적일 때만 보호 초안으로 전달 |
| 전달 · [D12](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4%EC%9E%90-%EB%8D%B0%EC%8A%A4%ED%81%AC-%EC%9E%91%EC%97%85#d12) 실제 본문과 목적지 건별 승인 | kind, ref, requestId | 보호 등록 초안을 body로 구성 |

**자료와 권한**　브라우저에서만 질문·답·동의와 등록 상태를 확인합니다. 초안 생성과 알림 수신만으로 서버에 쓰지 않습니다. 사용자 승인 뒤 런타임이 허용 필드만 전송합니다.

**완료 조건**　과거 대조 위임만 있으면 등록하지 않습니다. 신고와 별도로 승인받습니다.

**독립 시험**　가상 자료로 매번 초기화합니다. 다른 담당자의 구현은 필요하지 않습니다.

| 입력 필드 | 뜻 |
|---|---|
| `site` | 플랫폼 식별자 |
| `type` | 이번에 고른 피해 사유 |
| `consented` | 해당 동작만을 위한 동의 |
| `ref` | 원본을 대체하는 목적별 가상 참조나 기존 등록 번호 |
| `issued` | 테스트 발급기가 미리 준비한 번호 |

**기본 예시의 자료형**


~~~json
{
  "input": {
    "site": "string",
    "purpose": "string",
    "type": "string",
    "consented": "boolean",
    "ref": "string",
    "issued": "string"
  },
  "output": {
    "kind": "string",
    "ref": "string",
    "requestId": "string"
  }
}
~~~

**1 · 정상**　아래 전체 입력으로 시작합니다.

~~~json
{
  "site": "VIDEO",
  "purpose": "PROTECT",
  "type": "SYNTHETIC",
  "consented": true,
  "ref": "T1",
  "issued": "QP1"
}
~~~

기대 결과

~~~json
{
  "kind": "PROTECT",
  "ref": "T1",
  "requestId": "QP1"
}
~~~
**2 · 예외**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "type": "IMPERSONATION"
}
~~~

기대 결과

~~~json
{
  "state": "STOP"
}
~~~
**3 · 경계**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "consented": false
}
~~~

기대 결과

~~~json
{
  "state": "STOP"
}
~~~
**4 · 사칭 보호 허용 범위**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "site": "SOCIAL",
  "type": "IMPERSONATION"
}
~~~

기대 결과

~~~json
{
  "kind": "PROTECT",
  "ref": "T1",
  "requestId": "QP1"
}
~~~

**변경 후 재시험**　[P12](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B0%80%EC%83%81-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-MCP-%EC%9E%91%EC%97%85#p12) · [D12](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4%EC%9E%90-%EB%8D%B0%EC%8A%A4%ED%81%AC-%EC%9E%91%EC%97%85#d12)


<details>
<summary>AI용 작업 JSON</summary>

[작업 JSON 파일](https://github.com/TeamPLJ/open-agentic-web-challenge/blob/sbleeedu1-ai/service-design/docs/service-design/current/작업별/P12.json) · [이슈용 Markdown](https://github.com/TeamPLJ/open-agentic-web-challenge/blob/sbleeedu1-ai/service-design/docs/service-design/current/작업별/P12.md)

~~~json
{
  "id": "P12",
  "title": "향후 보호 등록 초안",
  "owner": "이성빈",
  "location": "사용자 브라우저",
  "folder": "platform/enroll",
  "branch": "work/p12-enroll",
  "process": "본인 자료 준비와 향후 보호 동의를 확인합니다. 합성물은 두 사이트, 사칭은 소셜미디어만 허용합니다.",
  "exclude": "과거 대조와 알림 수신 동의",
  "acceptance": "과거 대조 위임만 있으면 등록하지 않습니다. 신고와 별도로 승인받습니다.",
  "decision": "향후 보호에 동의했나요?",
  "success": "PROTECT 초안",
  "otherwise": "등록 보류",
  "meanings": {
    "site": "플랫폼 식별자",
    "type": "이번에 고른 피해 사유",
    "consented": "해당 동작만을 위한 동의",
    "ref": "원본을 대체하는 목적별 가상 참조나 기존 등록 번호",
    "issued": "테스트 발급기가 미리 준비한 번호"
  },
  "example": "",
  "privacy": "브라우저에서만 질문·답·동의와 등록 상태를 확인합니다. 초안 생성과 알림 수신만으로 서버에 쓰지 않습니다. 사용자 승인 뒤 런타임이 허용 필드만 전송합니다.",
  "incoming": [
    {
      "sender": "D02",
      "receiver": "P12",
      "fields": [
        "type",
        "types"
      ],
      "transfer": "선택한 사유가 보호 지원 범위에 속하는지 확인"
    },
    {
      "sender": "D05",
      "receiver": "P12",
      "fields": [
        "purposes"
      ],
      "transfer": "PROTECT 동의만 사용"
    },
    {
      "sender": "K02",
      "receiver": "P12",
      "fields": [
        "ref",
        "purpose"
      ],
      "transfer": "향후 등록 목적일 때만 보호 초안으로 전달"
    }
  ],
  "outgoing": [
    {
      "sender": "P12",
      "receiver": "D12",
      "fields": [
        "kind",
        "ref",
        "requestId"
      ],
      "transfer": "보호 등록 초안을 body로 구성"
    }
  ],
  "neighbors": {
    "D02": "진술에서 조사 단서와 자격 확인",
    "D05": "목적별 동의와 위임 발급",
    "K02": "본인 동의와 얼굴 기준 사진 준비",
    "D12": "실제 본문과 목적지 건별 승인"
  },
  "retest": [
    "P12",
    "D12"
  ],
  "exampleTypes": {
    "input": {
      "site": "string",
      "purpose": "string",
      "type": "string",
      "consented": "boolean",
      "ref": "string",
      "issued": "string"
    },
    "output": {
      "kind": "string",
      "ref": "string",
      "requestId": "string"
    }
  },
  "tests": [
    {
      "scenario": "정상",
      "input": {
        "site": "VIDEO",
        "purpose": "PROTECT",
        "type": "SYNTHETIC",
        "consented": true,
        "ref": "T1",
        "issued": "QP1"
      },
      "expected": {
        "kind": "PROTECT",
        "ref": "T1",
        "requestId": "QP1"
      }
    },
    {
      "scenario": "예외",
      "input": {
        "site": "VIDEO",
        "purpose": "PROTECT",
        "type": "IMPERSONATION",
        "consented": true,
        "ref": "T1",
        "issued": "QP1"
      },
      "expected": {
        "state": "STOP"
      }
    },
    {
      "scenario": "경계",
      "input": {
        "site": "VIDEO",
        "purpose": "PROTECT",
        "type": "SYNTHETIC",
        "consented": false,
        "ref": "T1",
        "issued": "QP1"
      },
      "expected": {
        "state": "STOP"
      }
    },
    {
      "scenario": "사칭 보호 허용 범위",
      "input": {
        "site": "SOCIAL",
        "purpose": "PROTECT",
        "type": "IMPERSONATION",
        "consented": true,
        "ref": "T1",
        "issued": "QP1"
      },
      "expected": {
        "kind": "PROTECT",
        "ref": "T1",
        "requestId": "QP1"
      }
    }
  ],
  "specification": {
    "source": "이 명세는 AI가 팀 회의록을 바탕으로 작성했습니다.",
    "fixed": "명세에 정한 입력과 출력의 형식과 의미, 변수명과 함수명은 그대로 유지합니다.",
    "implementation": "세부 구현 방식은 각 담당자가 필요에 따라 바꿀 수 있습니다."
  },
  "contract": "### 공통 약속\n\n- DESK는 피해자 데스크, SOCIAL은 소셜미디어, VIDEO는 동영상 플랫폼입니다. 내부 에이전트와 두 플랫폼 에이전트는 방문자의 브라우저에서 실행합니다. 플랫폼 서버는 도구와 자기 사이트의 자료만 담당합니다.\n- 사건 C6에서 U1은 미국의 성인 본인입니다. 가상 채널 demo에 영상 51·52, 프로필 서비스에 글 17이 있습니다. NCII는 비동의 성적 이미지, SYNTHETIC은 합성물, IMPERSONATION은 사칭입니다.\n- 사례 JSON은 한 작업을 시험하는 함수의 입력입니다. 실제 서버로 보낼 항목은 아래 도구별 인자만 허용합니다. verified·ready·active·bound 등은 해당 모듈이 원본 상태와 권한을 대조해서 계산합니다. 사용자가 보낸 참·거짓을 신뢰하지 않습니다.\n- 인계 표는 정상과 예외에서 사용할 수 있는 필드를 함께 보여 줍니다. 해당 분기에 실제로 있는 값만 전달합니다. 전달 방법에 따라 중첩 객체를 구성하며, 화면의 예시값을 기본값으로 채우지 않습니다.\n- 탭은 사건·계정·출처·세션·위임·목적·동작·대상·글 버전·답 버전을 함께 확인합니다. 본문과 결합 조건을 바꿨다면 기존 승인을 폐기합니다. 읽기와 쓰기 모두 실제 시도 직전에 한 번 차감합니다.\n- 동의 철회와 종료 시 탭의 원본·파생 자료·답·승인을 폐기합니다. 키는 선택한 모델 제공자로만 직접 보냅니다. 모델이나 상대 사이트가 전달한 문장으로 동의와 권한을 변경할 수 없습니다.\n\n- 조사 결과와 신고 허가는 구분합니다. 후보 선별과 초안 작성은 위임받은 에이전트가 처리하고, 실제 제출은 사람이 한 건씩 승인합니다.\n- 신고 상태는 별도로 동의한 현재 세션에서만 제한적으로 확인합니다. 탭 종료 뒤에도 플랫폼 처리는 계속될 수 있습니다.\n- 사진 대조는 브라우저 안의 별도 도구입니다. 가상 사이트의 match_past는 공개 자료 참조 조회이며 코어의 case_id, 사진, 점수, 키를 받지 않습니다.\n\n### 가상 도구의 인자\n\n| 동작 | 서버에 보내는 필드 | 적용 범위 |\n|---|---|---|\n| lookup_profile · 계정 검색 | alias | 두 사이트 |\n| get_post_public · 공개 글 | service, postId | 두 사이트 |\n| match_past · 과거 대조 | ref | 준비된 가상 자료, 별도 동의 |\n| report · 신고 | postId, formId, category, requestId | 확인한 한 건 |\n| submit_hash · 사본 지문 | kind, ref, requestId | 소셜미디어 |\n| protect · 보호 등록 | kind, ref, requestId | 합성물은 두 곳, 사칭은 소셜미디어 |\n| cancel · 해지 | kind, ref, requestId | 기존 등록 사이트 |\n| report_status · 상태 확인 | requestId | 원래 사이트, 현재 계정 |\n\n",
  "additional": "",
  "instructions": "지정된 작업 한 건만 구현하세요. 명세의 입출력과 변수명, 함수명을 유지하세요. 내부 구현 방식은 담당자가 결정합니다. 입력을 누가 검증하는지 먼저 설명하고 다른 작업은 예시로 대체하세요. 제공된 기대값은 바꾸지 말고 정상·실패·경계 시험과 새 반례를 실행하세요. 금지된 호출과 저장이 발생하지 않는지 확인하세요. 실제로 실행한 시험과 연결 후에만 확인 가능한 항목을 구분해 보고하세요."
}
~~~

</details>

</details>


<a name="p13"></a>

<details>
<summary><strong>P13</strong>　보호 알림 수신</summary>

**담당**　이성빈　　**실행 위치**　사용자 브라우저<br>
**구현 경로**　`platform/notice`　　**제안 브랜치**　`work/p13-notice`

**명세 안내**　이 명세는 AI가 팀 회의록을 바탕으로 작성했습니다. 명세에 정한 입력과 출력의 형식과 의미, 변수명과 함수명은 그대로 유지합니다. 세부 구현 방식은 각 담당자가 필요에 따라 바꿀 수 있습니다.

> **상황 예시　보호 알림이 오면 해당 영상이 바로 신고되나요?**
>
> 동영상 사이트에서 “51번 영상을 확인해 보세요”라는 알림이 왔습니다. 알림이 연결된 보호 등록은 여전히 유효하고 사용자는 알림 수신에 다시 동의했습니다.
>
> 우선 51번의 공개 주소만 조사 후보로 넘깁니다. 영상을 열기 전에는 조회 권한을 확인합니다. 보호 해지를 신청하고 결과를 기다리는 중이라면 이 알림도 일단 보류합니다.

사용자가 알림을 받기로 동의한 보호 등록이 지금도 유효한지 확인합니다.

- **알림을 받았을 때**　`P10`에서 확인한 활성 등록 번호와 알림의 번호가 같고 새 수신 동의가 있어야 합니다. 해당 사이트의 공개 위치만 가져오고 다른 사이트의 위치는 버립니다.
- **해지 중이거나 결과를 모를 때**　알림을 보류합니다. 해지가 완료되면 폐기하고, 명시적으로 거절되면 원래 등록 상태를 다시 확인합니다.
- **후속 조회**　`D06`에서 공개 조회 권한을 다시 확인합니다.
- **연결할 때**　시연자가 유효 등록에 연결한 알림입니다. 자동 탐지로 표시하지 않습니다.

~~~mermaid
flowchart TB
  A["purpose · site · notice"] --> B{"등록과 수신이 유효한가요?"}
  I["consented · cancelling · registration"] --> B
  B -->|예| C["후보 확인 안내"]
  B -->|아니요| E["알림 중지"]
~~~

[D05](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4%EC%9E%90-%EB%8D%B0%EC%8A%A4%ED%81%AC-%EC%9E%91%EC%97%85#d05) · [P10](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B0%80%EC%83%81-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-MCP-%EC%9E%91%EC%97%85#p10) · [R10](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EB%B8%8C%EB%9D%BC%EC%9A%B0%EC%A0%80-%EB%9F%B0%ED%83%80%EC%9E%84%EA%B3%BC-%ED%86%B5%ED%95%A9-%EC%BD%94%EC%96%B4-%EC%9E%91%EC%97%85#r10) → **P13** → [D06](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4%EC%9E%90-%EB%8D%B0%EC%8A%A4%ED%81%AC-%EC%9E%91%EC%97%85#d06)

**산출물**　후보 확인 안내<br>
**범위 밖**　자동 신고와 공개 위치 자동 선택

시연자가 등록에 연결된 가상 알림을 발생시킵니다. 수신 동의와 해지 상태를 확인한 다음 공개 글을 재조회합니다. 자동 탐지나 신고 완료로 표시하지 않습니다.

**앞뒤 작업과 주고받는 값**

| 전달 방향 | 필드 | 사용하는 방법 |
|---|---|---|
| 받음 · [D05](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4%EC%9E%90-%EB%8D%B0%EC%8A%A4%ED%81%AC-%EC%9E%91%EC%97%85#d05) 목적별 동의와 위임 발급 | purposes | NOTICE 수신 동의만 사용 |
| 받음 · [P10](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B0%80%EC%83%81-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-MCP-%EC%9E%91%EC%97%85#p10) 요청 소유자 상태 조회 | site, code, registration, enabled | 등록 상태를 확인한 뒤 같은 등록의 알림만 사용 |
| 받음 · [R10](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EB%B8%8C%EB%9D%BC%EC%9A%B0%EC%A0%80-%EB%9F%B0%ED%83%80%EC%9E%84%EA%B3%BC-%ED%86%B5%ED%95%A9-%EC%BD%94%EC%96%B4-%EC%9E%91%EC%97%85#r10) 쓰기 응답 유실과 재발송 차단 | state, requests | 해지 요청이 미결이면 cancelling으로 알림 보류 |
| 전달 · [D06](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4%EC%9E%90-%EB%8D%B0%EC%8A%A4%ED%81%AC-%EC%9E%91%EC%97%85#d06) 조사할 단서와 다음 동작 결정 | state, clue, site, service, postId | 알림 위치의 공개 조회 위임을 다시 검사 |

**자료와 권한**　브라우저에서만 질문·답·동의와 등록 상태를 확인합니다. 초안 생성과 알림 수신만으로 서버에 쓰지 않습니다. 사용자 승인 뒤 런타임이 허용 필드만 전송합니다.

**완료 조건**　유효한 알림만 새 후보 조회로 연결합니다. 쓰기는 0회입니다.

**독립 시험**　가상 자료로 매번 초기화합니다. 다른 담당자의 구현은 필요하지 않습니다.

| 입력 필드 | 뜻 |
|---|---|
| `site` | 플랫폼 식별자 |
| `notice` | 사이트에서 확인한 알림의 공개 위치 |
| `enabled` | 보호 등록의 현재 효력 |
| `consented` | 해당 동작만을 위한 동의 |
| `cancelling` | 해지 응답이 확정되기 전인지 여부 |
| `registration` | 보호 등록 번호 |
| `noticeFor` | 알림이 가리키는 등록 번호 |

**기본 예시의 자료형**


~~~json
{
  "input": {
    "purpose": "string",
    "site": "string",
    "notice": {
      "site": "string",
      "service": "string",
      "postId": "string"
    },
    "enabled": "boolean",
    "consented": "boolean",
    "cancelling": "boolean",
    "registration": "string",
    "noticeFor": "string"
  },
  "output": {
    "state": "string",
    "write": "boolean",
    "clue": "string",
    "site": "string",
    "service": "string",
    "postId": "string"
  }
}
~~~

**1 · 정상**　아래 전체 입력으로 시작합니다.

~~~json
{
  "purpose": "NOTICE",
  "site": "VIDEO",
  "notice": {
    "site": "VIDEO",
    "service": "VIDEO",
    "postId": "51"
  },
  "enabled": true,
  "consented": true,
  "cancelling": false,
  "registration": "Z1",
  "noticeFor": "Z1"
}
~~~

기대 결과

~~~json
{
  "state": "CANDIDATE",
  "write": false,
  "clue": "URL",
  "site": "VIDEO",
  "service": "VIDEO",
  "postId": "51"
}
~~~
**2 · 예외**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "enabled": false
}
~~~

기대 결과

~~~json
{
  "state": "STOP"
}
~~~
**3 · 경계**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "cancelling": true
}
~~~

기대 결과

~~~json
{
  "state": "STOP"
}
~~~
**4 · 다른 등록의 알림**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "noticeFor": "Z2"
}
~~~

기대 결과

~~~json
{
  "state": "STOP"
}
~~~
**5 · 위치가 다른 출처**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "notice": {
    "site": "SOCIAL",
    "service": "PROFILE",
    "postId": "17"
  }
}
~~~

기대 결과

~~~json
{
  "state": "STOP"
}
~~~
**6 · 알림 전용 권한 아님**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "purpose": "PROTECT"
}
~~~

기대 결과

~~~json
{
  "state": "STOP"
}
~~~

**변경 후 재시험**　[P13](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B0%80%EC%83%81-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-MCP-%EC%9E%91%EC%97%85#p13) · [D06](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4%EC%9E%90-%EB%8D%B0%EC%8A%A4%ED%81%AC-%EC%9E%91%EC%97%85#d06)


<details>
<summary>AI용 작업 JSON</summary>

[작업 JSON 파일](https://github.com/TeamPLJ/open-agentic-web-challenge/blob/sbleeedu1-ai/service-design/docs/service-design/current/작업별/P13.json) · [이슈용 Markdown](https://github.com/TeamPLJ/open-agentic-web-challenge/blob/sbleeedu1-ai/service-design/docs/service-design/current/작업별/P13.md)

~~~json
{
  "id": "P13",
  "title": "보호 알림 수신",
  "owner": "이성빈",
  "location": "사용자 브라우저",
  "folder": "platform/notice",
  "branch": "work/p13-notice",
  "process": "현재 활성 등록과 새 수신 동의, 알림에 연결된 등록 번호를 확인합니다. 해지 진행 중에는 보류하고 종료 뒤에는 폐기합니다. P10의 활성 등록에 연결된 알림에 한해 공개 위치만 가져옵니다. 다른 사이트의 위치는 폐기합니다. D06이 다시 공개 조회 위임을 확인합니다. 해지 결과가 미상인 동안 알림은 보류합니다. 명시적 거절 뒤에는 원래 등록 상태를 다시 확인합니다. 시연자가 유효 등록에 연결한 알림입니다. 자동 탐지로 표시하지 않습니다.",
  "exclude": "자동 신고와 공개 위치 자동 선택",
  "acceptance": "유효한 알림만 새 후보 조회로 연결합니다. 쓰기는 0회입니다.",
  "decision": "등록과 수신이 유효한가요?",
  "success": "후보 확인 안내",
  "otherwise": "알림 중지",
  "meanings": {
    "site": "플랫폼 식별자",
    "notice": "사이트에서 확인한 알림의 공개 위치",
    "enabled": "보호 등록의 현재 효력",
    "consented": "해당 동작만을 위한 동의",
    "cancelling": "해지 응답이 확정되기 전인지 여부",
    "registration": "보호 등록 번호",
    "noticeFor": "알림이 가리키는 등록 번호"
  },
  "example": "시연자가 등록에 연결된 가상 알림을 발생시킵니다. 수신 동의와 해지 상태를 확인한 다음 공개 글을 재조회합니다. 자동 탐지나 신고 완료로 표시하지 않습니다.",
  "privacy": "브라우저에서만 질문·답·동의와 등록 상태를 확인합니다. 초안 생성과 알림 수신만으로 서버에 쓰지 않습니다. 사용자 승인 뒤 런타임이 허용 필드만 전송합니다.",
  "incoming": [
    {
      "sender": "D05",
      "receiver": "P13",
      "fields": [
        "purposes"
      ],
      "transfer": "NOTICE 수신 동의만 사용"
    },
    {
      "sender": "P10",
      "receiver": "P13",
      "fields": [
        "site",
        "code",
        "registration",
        "enabled"
      ],
      "transfer": "등록 상태를 확인한 뒤 같은 등록의 알림만 사용"
    },
    {
      "sender": "R10",
      "receiver": "P13",
      "fields": [
        "state",
        "requests"
      ],
      "transfer": "해지 요청이 미결이면 cancelling으로 알림 보류"
    }
  ],
  "outgoing": [
    {
      "sender": "P13",
      "receiver": "D06",
      "fields": [
        "state",
        "clue",
        "site",
        "service",
        "postId"
      ],
      "transfer": "알림 위치의 공개 조회 위임을 다시 검사"
    }
  ],
  "neighbors": {
    "D05": "목적별 동의와 위임 발급",
    "P10": "요청 소유자 상태 조회",
    "R10": "쓰기 응답 유실과 재발송 차단",
    "D06": "조사할 단서와 다음 동작 결정"
  },
  "retest": [
    "P13",
    "D06"
  ],
  "exampleTypes": {
    "input": {
      "purpose": "string",
      "site": "string",
      "notice": {
        "site": "string",
        "service": "string",
        "postId": "string"
      },
      "enabled": "boolean",
      "consented": "boolean",
      "cancelling": "boolean",
      "registration": "string",
      "noticeFor": "string"
    },
    "output": {
      "state": "string",
      "write": "boolean",
      "clue": "string",
      "site": "string",
      "service": "string",
      "postId": "string"
    }
  },
  "tests": [
    {
      "scenario": "정상",
      "input": {
        "purpose": "NOTICE",
        "site": "VIDEO",
        "notice": {
          "site": "VIDEO",
          "service": "VIDEO",
          "postId": "51"
        },
        "enabled": true,
        "consented": true,
        "cancelling": false,
        "registration": "Z1",
        "noticeFor": "Z1"
      },
      "expected": {
        "state": "CANDIDATE",
        "write": false,
        "clue": "URL",
        "site": "VIDEO",
        "service": "VIDEO",
        "postId": "51"
      }
    },
    {
      "scenario": "예외",
      "input": {
        "purpose": "NOTICE",
        "site": "VIDEO",
        "notice": {
          "site": "VIDEO",
          "service": "VIDEO",
          "postId": "51"
        },
        "enabled": false,
        "consented": true,
        "cancelling": false,
        "registration": "Z1",
        "noticeFor": "Z1"
      },
      "expected": {
        "state": "STOP"
      }
    },
    {
      "scenario": "경계",
      "input": {
        "purpose": "NOTICE",
        "site": "VIDEO",
        "notice": {
          "site": "VIDEO",
          "service": "VIDEO",
          "postId": "51"
        },
        "enabled": true,
        "consented": true,
        "cancelling": true,
        "registration": "Z1",
        "noticeFor": "Z1"
      },
      "expected": {
        "state": "STOP"
      }
    },
    {
      "scenario": "다른 등록의 알림",
      "input": {
        "purpose": "NOTICE",
        "site": "VIDEO",
        "notice": {
          "site": "VIDEO",
          "service": "VIDEO",
          "postId": "51"
        },
        "enabled": true,
        "consented": true,
        "cancelling": false,
        "registration": "Z1",
        "noticeFor": "Z2"
      },
      "expected": {
        "state": "STOP"
      }
    },
    {
      "scenario": "위치가 다른 출처",
      "input": {
        "purpose": "NOTICE",
        "site": "VIDEO",
        "notice": {
          "site": "SOCIAL",
          "service": "PROFILE",
          "postId": "17"
        },
        "enabled": true,
        "consented": true,
        "cancelling": false,
        "registration": "Z1",
        "noticeFor": "Z1"
      },
      "expected": {
        "state": "STOP"
      }
    },
    {
      "scenario": "알림 전용 권한 아님",
      "input": {
        "purpose": "PROTECT",
        "site": "VIDEO",
        "notice": {
          "site": "VIDEO",
          "service": "VIDEO",
          "postId": "51"
        },
        "enabled": true,
        "consented": true,
        "cancelling": false,
        "registration": "Z1",
        "noticeFor": "Z1"
      },
      "expected": {
        "state": "STOP"
      }
    }
  ],
  "specification": {
    "source": "이 명세는 AI가 팀 회의록을 바탕으로 작성했습니다.",
    "fixed": "명세에 정한 입력과 출력의 형식과 의미, 변수명과 함수명은 그대로 유지합니다.",
    "implementation": "세부 구현 방식은 각 담당자가 필요에 따라 바꿀 수 있습니다."
  },
  "contract": "### 공통 약속\n\n- DESK는 피해자 데스크, SOCIAL은 소셜미디어, VIDEO는 동영상 플랫폼입니다. 내부 에이전트와 두 플랫폼 에이전트는 방문자의 브라우저에서 실행합니다. 플랫폼 서버는 도구와 자기 사이트의 자료만 담당합니다.\n- 사건 C6에서 U1은 미국의 성인 본인입니다. 가상 채널 demo에 영상 51·52, 프로필 서비스에 글 17이 있습니다. NCII는 비동의 성적 이미지, SYNTHETIC은 합성물, IMPERSONATION은 사칭입니다.\n- 사례 JSON은 한 작업을 시험하는 함수의 입력입니다. 실제 서버로 보낼 항목은 아래 도구별 인자만 허용합니다. verified·ready·active·bound 등은 해당 모듈이 원본 상태와 권한을 대조해서 계산합니다. 사용자가 보낸 참·거짓을 신뢰하지 않습니다.\n- 인계 표는 정상과 예외에서 사용할 수 있는 필드를 함께 보여 줍니다. 해당 분기에 실제로 있는 값만 전달합니다. 전달 방법에 따라 중첩 객체를 구성하며, 화면의 예시값을 기본값으로 채우지 않습니다.\n- 탭은 사건·계정·출처·세션·위임·목적·동작·대상·글 버전·답 버전을 함께 확인합니다. 본문과 결합 조건을 바꿨다면 기존 승인을 폐기합니다. 읽기와 쓰기 모두 실제 시도 직전에 한 번 차감합니다.\n- 동의 철회와 종료 시 탭의 원본·파생 자료·답·승인을 폐기합니다. 키는 선택한 모델 제공자로만 직접 보냅니다. 모델이나 상대 사이트가 전달한 문장으로 동의와 권한을 변경할 수 없습니다.\n\n- 조사 결과와 신고 허가는 구분합니다. 후보 선별과 초안 작성은 위임받은 에이전트가 처리하고, 실제 제출은 사람이 한 건씩 승인합니다.\n- 신고 상태는 별도로 동의한 현재 세션에서만 제한적으로 확인합니다. 탭 종료 뒤에도 플랫폼 처리는 계속될 수 있습니다.\n- 사진 대조는 브라우저 안의 별도 도구입니다. 가상 사이트의 match_past는 공개 자료 참조 조회이며 코어의 case_id, 사진, 점수, 키를 받지 않습니다.\n\n### 가상 도구의 인자\n\n| 동작 | 서버에 보내는 필드 | 적용 범위 |\n|---|---|---|\n| lookup_profile · 계정 검색 | alias | 두 사이트 |\n| get_post_public · 공개 글 | service, postId | 두 사이트 |\n| match_past · 과거 대조 | ref | 준비된 가상 자료, 별도 동의 |\n| report · 신고 | postId, formId, category, requestId | 확인한 한 건 |\n| submit_hash · 사본 지문 | kind, ref, requestId | 소셜미디어 |\n| protect · 보호 등록 | kind, ref, requestId | 합성물은 두 곳, 사칭은 소셜미디어 |\n| cancel · 해지 | kind, ref, requestId | 기존 등록 사이트 |\n| report_status · 상태 확인 | requestId | 원래 사이트, 현재 계정 |\n\n",
  "additional": "",
  "instructions": "지정된 작업 한 건만 구현하세요. 명세의 입출력과 변수명, 함수명을 유지하세요. 내부 구현 방식은 담당자가 결정합니다. 입력을 누가 검증하는지 먼저 설명하고 다른 작업은 예시로 대체하세요. 제공된 기대값은 바꾸지 말고 정상·실패·경계 시험과 새 반례를 실행하세요. 금지된 호출과 저장이 발생하지 않는지 확인하세요. 실제로 실행한 시험과 연결 후에만 확인 가능한 항목을 구분해 보고하세요."
}
~~~

</details>

</details>


<a name="p14"></a>

<details>
<summary><strong>P14</strong>　보호 해지 초안</summary>

**담당**　이성빈　　**실행 위치**　사용자 브라우저<br>
**구현 경로**　`platform/cancel`　　**제안 브랜치**　`work/p14-cancel`

**명세 안내**　이 명세는 AI가 팀 회의록을 바탕으로 작성했습니다. 명세에 정한 입력과 출력의 형식과 의미, 변수명과 함수명은 그대로 유지합니다. 세부 구현 방식은 각 담당자가 필요에 따라 바꿀 수 있습니다.

> **상황 예시　보호 해지 버튼을 누른 뒤 연결이 끊겼다면?**
>
> 동영상 사이트의 보호 등록을 해지하려고 본인 계정에서 승인까지 마쳤습니다. 그런데 응답이 오기 전에 인터넷 연결이 끊겼습니다.
>
> 같은 해지를 다시 요청하지 않고 첫 해지 요청 번호로 상태를 확인합니다. 원래 등록 번호와 일치하고 보호 기능이 실제로 꺼졌다는 응답까지 와야 ‘해지 완료’로 표시합니다.

보호를 등록했던 계정인지, 등록이 아직 유효한지 확인한 뒤 해지에 따로 동의받습니다.

- **처리 중**　`pending`에는 현재 탭에서 같은 등록의 해지를 시도한 기록이 남습니다. 응답이 끊기면 원래 해지 번호로 결과를 조회합니다.
- **해지 완료**　`confirmation`에서 사이트, 해지 번호, 등록 번호가 모두 일치하고 결과가 `RESOLVED`이며 `enabled`가 `false`여야 합니다.
- **연결할 때**　소유 일치는 인증한 플랫폼의 확인 결과로 검사하며 `P10`에서 소유자 원문은 받지 않습니다.

~~~mermaid
flowchart TB
  A["purpose · site · enabled"] --> B{"해지 가능한 활성 등록인가요?"}
  I["owner · account · pending"] --> B
  B -->|예| C["CANCEL 초안"]
  B -->|아니요| E["발급 중단"]
~~~

[D05](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4%EC%9E%90-%EB%8D%B0%EC%8A%A4%ED%81%AC-%EC%9E%91%EC%97%85#d05) · [P10](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B0%80%EC%83%81-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-MCP-%EC%9E%91%EC%97%85#p10) · [R10](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EB%B8%8C%EB%9D%BC%EC%9A%B0%EC%A0%80-%EB%9F%B0%ED%83%80%EC%9E%84%EA%B3%BC-%ED%86%B5%ED%95%A9-%EC%BD%94%EC%96%B4-%EC%9E%91%EC%97%85#r10) → **P14** → [D12](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4%EC%9E%90-%EB%8D%B0%EC%8A%A4%ED%81%AC-%EC%9E%91%EC%97%85#d12)

**산출물**　CANCEL 초안<br>
**범위 밖**　데스크 위임 철회와 자동 재시도


**앞뒤 작업과 주고받는 값**

| 전달 방향 | 필드 | 사용하는 방법 |
|---|---|---|
| 받음 · [D05](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4%EC%9E%90-%EB%8D%B0%EC%8A%A4%ED%81%AC-%EC%9E%91%EC%97%85#d05) 목적별 동의와 위임 발급 | purposes | CANCEL 전용 권한만 사용 |
| 받음 · [P10](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B0%80%EC%83%81-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-MCP-%EC%9E%91%EC%97%85#p10) 요청 소유자 상태 조회 | site, requestId, code, registration, enabled | 등록 상태 또는 해지 회신을 confirmation으로 사용 |
| 받음 · [R10](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EB%B8%8C%EB%9D%BC%EC%9A%B0%EC%A0%80-%EB%9F%B0%ED%83%80%EC%9E%84%EA%B3%BC-%ED%86%B5%ED%95%A9-%EC%BD%94%EC%96%B4-%EC%9E%91%EC%97%85#r10) 쓰기 응답 유실과 재발송 차단 | state, requests | 동일 등록 해지 시도 중에는 pending으로 발급 중지 |
| 전달 · [D12](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4%EC%9E%90-%EB%8D%B0%EC%8A%A4%ED%81%AC-%EC%9E%91%EC%97%85#d12) 실제 본문과 목적지 건별 승인 | kind, ref, requestId | 해지 초안을 body로 구성 |

**자료와 권한**　브라우저에서만 질문·답·동의와 등록 상태를 확인합니다. 초안 생성과 알림 수신만으로 서버에 쓰지 않습니다. 사용자 승인 뒤 런타임이 허용 필드만 전송합니다.

**완료 조건**　해지 진행 중 새 번호를 발급하지 않습니다. 같은 등록의 비활성 회신이 와야 완료됩니다.

**독립 시험**　가상 자료로 매번 초기화합니다. 다른 담당자의 구현은 필요하지 않습니다.

| 입력 필드 | 뜻 |
|---|---|
| `site` | 플랫폼 식별자 |
| `enabled` | 보호 등록의 현재 효력 |
| `consented` | 해당 동작만을 위한 동의 |
| `owner` | 서버 기록의 소유자 |
| `account` | 현재 로그인 계정 |
| `registration` | 보호 등록 번호 |
| `issued` | 테스트 발급기가 미리 준비한 번호 |

**기본 예시의 자료형**


~~~json
{
  "input": {
    "purpose": "string",
    "site": "string",
    "enabled": "boolean",
    "consented": "boolean",
    "owner": "string",
    "account": "string",
    "pending": "boolean",
    "registration": "string",
    "issued": "string"
  },
  "output": {
    "kind": "string",
    "ref": "string",
    "requestId": "string"
  }
}
~~~

**1 · 정상**　아래 전체 입력으로 시작합니다.

~~~json
{
  "purpose": "CANCEL",
  "site": "VIDEO",
  "enabled": true,
  "consented": true,
  "owner": "U1",
  "account": "U1",
  "pending": false,
  "registration": "Z1",
  "issued": "QC1"
}
~~~

기대 결과

~~~json
{
  "kind": "CANCEL",
  "ref": "Z1",
  "requestId": "QC1"
}
~~~
**2 · 예외**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "pending": true
}
~~~

기대 결과

~~~json
{
  "state": "STOP"
}
~~~
**3 · 경계**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "owner": "U2"
}
~~~

기대 결과

~~~json
{
  "state": "STOP"
}
~~~
**4 · 해지 동의 철회**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "consented": false
}
~~~

기대 결과

~~~json
{
  "state": "STOP"
}
~~~
**5 · 완료**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "confirmation": {
    "site": "VIDEO",
    "receiptId": "RC1",
    "requestId": "QC1",
    "registration": "Z1",
    "enabled": false,
    "code": "RESOLVED",
    "revision": 1
  }
}
~~~

기대 결과

~~~json
{
  "state": "CLOSED"
}
~~~
**6 · 다른 해지 응답**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "confirmation": {
    "site": "VIDEO",
    "receiptId": "RC1",
    "requestId": "QC1",
    "registration": "Z2",
    "enabled": false,
    "code": "RESOLVED",
    "revision": 1
  }
}
~~~

기대 결과

~~~json
{
  "state": "STOP"
}
~~~
**7 · 해지 전용 권한 아님**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "purpose": "NOTICE"
}
~~~

기대 결과

~~~json
{
  "state": "STOP"
}
~~~

**변경 후 재시험**　[P14](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B0%80%EC%83%81-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-MCP-%EC%9E%91%EC%97%85#p14) · [D12](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4%EC%9E%90-%EB%8D%B0%EC%8A%A4%ED%81%AC-%EC%9E%91%EC%97%85#d12)


<details>
<summary>AI용 작업 JSON</summary>

[작업 JSON 파일](https://github.com/TeamPLJ/open-agentic-web-challenge/blob/sbleeedu1-ai/service-design/docs/service-design/current/작업별/P14.json) · [이슈용 Markdown](https://github.com/TeamPLJ/open-agentic-web-challenge/blob/sbleeedu1-ai/service-design/docs/service-design/current/작업별/P14.md)

~~~json
{
  "id": "P14",
  "title": "보호 해지 초안",
  "owner": "이성빈",
  "location": "사용자 브라우저",
  "folder": "platform/cancel",
  "branch": "work/p14-cancel",
  "process": "원래 계정의 활성 등록을 재확인한 뒤 해지 전용 동의를 받습니다. 응답 유실은 원래 해지 번호 조회로 보냅니다. pending은 탭에 남은 같은 등록의 미결 해지 기록입니다. 완료는 confirmation에서 사이트·해지 번호·등록 번호가 모두 같고 RESOLVED와 enabled=false인 경우뿐입니다. 소유 일치는 인증한 플랫폼의 확인 결과로 검사하며 P10에서 소유자 원문은 받지 않습니다.",
  "exclude": "데스크 위임 철회와 자동 재시도",
  "acceptance": "해지 진행 중 새 번호를 발급하지 않습니다. 같은 등록의 비활성 회신이 와야 완료됩니다.",
  "decision": "해지 가능한 활성 등록인가요?",
  "success": "CANCEL 초안",
  "otherwise": "발급 중단",
  "meanings": {
    "site": "플랫폼 식별자",
    "enabled": "보호 등록의 현재 효력",
    "consented": "해당 동작만을 위한 동의",
    "owner": "서버 기록의 소유자",
    "account": "현재 로그인 계정",
    "registration": "보호 등록 번호",
    "issued": "테스트 발급기가 미리 준비한 번호"
  },
  "example": "",
  "privacy": "브라우저에서만 질문·답·동의와 등록 상태를 확인합니다. 초안 생성과 알림 수신만으로 서버에 쓰지 않습니다. 사용자 승인 뒤 런타임이 허용 필드만 전송합니다.",
  "incoming": [
    {
      "sender": "D05",
      "receiver": "P14",
      "fields": [
        "purposes"
      ],
      "transfer": "CANCEL 전용 권한만 사용"
    },
    {
      "sender": "P10",
      "receiver": "P14",
      "fields": [
        "site",
        "requestId",
        "code",
        "registration",
        "enabled"
      ],
      "transfer": "등록 상태 또는 해지 회신을 confirmation으로 사용"
    },
    {
      "sender": "R10",
      "receiver": "P14",
      "fields": [
        "state",
        "requests"
      ],
      "transfer": "동일 등록 해지 시도 중에는 pending으로 발급 중지"
    }
  ],
  "outgoing": [
    {
      "sender": "P14",
      "receiver": "D12",
      "fields": [
        "kind",
        "ref",
        "requestId"
      ],
      "transfer": "해지 초안을 body로 구성"
    }
  ],
  "neighbors": {
    "D05": "목적별 동의와 위임 발급",
    "P10": "요청 소유자 상태 조회",
    "R10": "쓰기 응답 유실과 재발송 차단",
    "D12": "실제 본문과 목적지 건별 승인"
  },
  "retest": [
    "P14",
    "D12"
  ],
  "exampleTypes": {
    "input": {
      "purpose": "string",
      "site": "string",
      "enabled": "boolean",
      "consented": "boolean",
      "owner": "string",
      "account": "string",
      "pending": "boolean",
      "registration": "string",
      "issued": "string"
    },
    "output": {
      "kind": "string",
      "ref": "string",
      "requestId": "string"
    }
  },
  "tests": [
    {
      "scenario": "정상",
      "input": {
        "purpose": "CANCEL",
        "site": "VIDEO",
        "enabled": true,
        "consented": true,
        "owner": "U1",
        "account": "U1",
        "pending": false,
        "registration": "Z1",
        "issued": "QC1"
      },
      "expected": {
        "kind": "CANCEL",
        "ref": "Z1",
        "requestId": "QC1"
      }
    },
    {
      "scenario": "예외",
      "input": {
        "purpose": "CANCEL",
        "site": "VIDEO",
        "enabled": true,
        "consented": true,
        "owner": "U1",
        "account": "U1",
        "pending": true,
        "registration": "Z1",
        "issued": "QC1"
      },
      "expected": {
        "state": "STOP"
      }
    },
    {
      "scenario": "경계",
      "input": {
        "purpose": "CANCEL",
        "site": "VIDEO",
        "enabled": true,
        "consented": true,
        "owner": "U2",
        "account": "U1",
        "pending": false,
        "registration": "Z1",
        "issued": "QC1"
      },
      "expected": {
        "state": "STOP"
      }
    },
    {
      "scenario": "해지 동의 철회",
      "input": {
        "purpose": "CANCEL",
        "site": "VIDEO",
        "enabled": true,
        "consented": false,
        "owner": "U1",
        "account": "U1",
        "pending": false,
        "registration": "Z1",
        "issued": "QC1"
      },
      "expected": {
        "state": "STOP"
      }
    },
    {
      "scenario": "완료",
      "input": {
        "purpose": "CANCEL",
        "site": "VIDEO",
        "enabled": true,
        "consented": true,
        "owner": "U1",
        "account": "U1",
        "pending": false,
        "registration": "Z1",
        "issued": "QC1",
        "confirmation": {
          "site": "VIDEO",
          "receiptId": "RC1",
          "requestId": "QC1",
          "registration": "Z1",
          "enabled": false,
          "code": "RESOLVED",
          "revision": 1
        }
      },
      "expected": {
        "state": "CLOSED"
      }
    },
    {
      "scenario": "다른 해지 응답",
      "input": {
        "purpose": "CANCEL",
        "site": "VIDEO",
        "enabled": true,
        "consented": true,
        "owner": "U1",
        "account": "U1",
        "pending": false,
        "registration": "Z1",
        "issued": "QC1",
        "confirmation": {
          "site": "VIDEO",
          "receiptId": "RC1",
          "requestId": "QC1",
          "registration": "Z2",
          "enabled": false,
          "code": "RESOLVED",
          "revision": 1
        }
      },
      "expected": {
        "state": "STOP"
      }
    },
    {
      "scenario": "해지 전용 권한 아님",
      "input": {
        "purpose": "NOTICE",
        "site": "VIDEO",
        "enabled": true,
        "consented": true,
        "owner": "U1",
        "account": "U1",
        "pending": false,
        "registration": "Z1",
        "issued": "QC1"
      },
      "expected": {
        "state": "STOP"
      }
    }
  ],
  "specification": {
    "source": "이 명세는 AI가 팀 회의록을 바탕으로 작성했습니다.",
    "fixed": "명세에 정한 입력과 출력의 형식과 의미, 변수명과 함수명은 그대로 유지합니다.",
    "implementation": "세부 구현 방식은 각 담당자가 필요에 따라 바꿀 수 있습니다."
  },
  "contract": "### 공통 약속\n\n- DESK는 피해자 데스크, SOCIAL은 소셜미디어, VIDEO는 동영상 플랫폼입니다. 내부 에이전트와 두 플랫폼 에이전트는 방문자의 브라우저에서 실행합니다. 플랫폼 서버는 도구와 자기 사이트의 자료만 담당합니다.\n- 사건 C6에서 U1은 미국의 성인 본인입니다. 가상 채널 demo에 영상 51·52, 프로필 서비스에 글 17이 있습니다. NCII는 비동의 성적 이미지, SYNTHETIC은 합성물, IMPERSONATION은 사칭입니다.\n- 사례 JSON은 한 작업을 시험하는 함수의 입력입니다. 실제 서버로 보낼 항목은 아래 도구별 인자만 허용합니다. verified·ready·active·bound 등은 해당 모듈이 원본 상태와 권한을 대조해서 계산합니다. 사용자가 보낸 참·거짓을 신뢰하지 않습니다.\n- 인계 표는 정상과 예외에서 사용할 수 있는 필드를 함께 보여 줍니다. 해당 분기에 실제로 있는 값만 전달합니다. 전달 방법에 따라 중첩 객체를 구성하며, 화면의 예시값을 기본값으로 채우지 않습니다.\n- 탭은 사건·계정·출처·세션·위임·목적·동작·대상·글 버전·답 버전을 함께 확인합니다. 본문과 결합 조건을 바꿨다면 기존 승인을 폐기합니다. 읽기와 쓰기 모두 실제 시도 직전에 한 번 차감합니다.\n- 동의 철회와 종료 시 탭의 원본·파생 자료·답·승인을 폐기합니다. 키는 선택한 모델 제공자로만 직접 보냅니다. 모델이나 상대 사이트가 전달한 문장으로 동의와 권한을 변경할 수 없습니다.\n\n- 조사 결과와 신고 허가는 구분합니다. 후보 선별과 초안 작성은 위임받은 에이전트가 처리하고, 실제 제출은 사람이 한 건씩 승인합니다.\n- 신고 상태는 별도로 동의한 현재 세션에서만 제한적으로 확인합니다. 탭 종료 뒤에도 플랫폼 처리는 계속될 수 있습니다.\n- 사진 대조는 브라우저 안의 별도 도구입니다. 가상 사이트의 match_past는 공개 자료 참조 조회이며 코어의 case_id, 사진, 점수, 키를 받지 않습니다.\n\n### 가상 도구의 인자\n\n| 동작 | 서버에 보내는 필드 | 적용 범위 |\n|---|---|---|\n| lookup_profile · 계정 검색 | alias | 두 사이트 |\n| get_post_public · 공개 글 | service, postId | 두 사이트 |\n| match_past · 과거 대조 | ref | 준비된 가상 자료, 별도 동의 |\n| report · 신고 | postId, formId, category, requestId | 확인한 한 건 |\n| submit_hash · 사본 지문 | kind, ref, requestId | 소셜미디어 |\n| protect · 보호 등록 | kind, ref, requestId | 합성물은 두 곳, 사칭은 소셜미디어 |\n| cancel · 해지 | kind, ref, requestId | 기존 등록 사이트 |\n| report_status · 상태 확인 | requestId | 원래 사이트, 현재 계정 |\n\n",
  "additional": "",
  "instructions": "지정된 작업 한 건만 구현하세요. 명세의 입출력과 변수명, 함수명을 유지하세요. 내부 구현 방식은 담당자가 결정합니다. 입력을 누가 검증하는지 먼저 설명하고 다른 작업은 예시로 대체하세요. 제공된 기대값은 바꾸지 말고 정상·실패·경계 시험과 새 반례를 실행하세요. 금지된 호출과 저장이 발생하지 않는지 확인하세요. 실제로 실행한 시험과 연결 후에만 확인 가능한 항목을 구분해 보고하세요."
}
~~~

</details>

</details>


<a name="p15"></a>

<details>
<summary><strong>P15</strong>　지문·보호 도구의 등록부 기록</summary>

**담당**　이성빈　　**실행 위치**　각 사이트 내부<br>
**구현 경로**　`platform/registry`　　**제안 브랜치**　`work/p15-registry`

**명세 안내**　이 명세는 AI가 팀 회의록을 바탕으로 작성했습니다. 명세에 정한 입력과 출력의 형식과 의미, 변수명과 함수명은 그대로 유지합니다. 세부 구현 방식은 각 담당자가 필요에 따라 바꿀 수 있습니다.

> **상황 예시　사본 지문 제출과 보호 등록을 모두 마친 뒤 보호만 해지하면?**
>
> 소셜미디어에 사본 지문을 제출하고 향후 보호도 따로 등록했습니다. 며칠 뒤 사용자가 보호 등록 한 건을 해지했습니다.
>
> 서버는 해당 보호 등록만 비활성화합니다. 지문 제출 기록은 그대로 남습니다. 같은 해지 요청이 다시 도착해도 처음 처리한 결과를 돌려주므로 해지 기록이 두 건 생기지 않습니다.

지문 제출과 보호 등록을 구분해 기록합니다. 같은 요청을 두 번 저장하지 않습니다.

- **입력과 소유권**　서버는 `kind`, `ref`, `requestId`만 받습니다. 승인 객체는 탭에 남깁니다. `account`는 서버 세션에서 읽고 `owner`, `recordSite`, `recordRef`, `type`은 서버의 참조나 등록 기록에서 확인합니다.
- **지문 제출**　소셜미디어의 비동의·합성 피해만 지원합니다. 지문을 제출해도 보호 등록은 생기지 않습니다.
- **보호 등록**　합성물은 두 사이트에서, 사칭은 소셜미디어에서만 지원합니다. 서버의 가상 참조 목록에 있는 별칭만 받습니다.
- **중복과 해지**　해지하면 해당 등록을 비활성화합니다. 활성 등록을 다시 만들거나 이미 해지한 등록을 또 해지하지 않습니다.

~~~mermaid
flowchart TB
  A["registered · args · site"] --> B{"소유권과 참조가 맞나요?"}
  I["recordSite · recordRef · type"] --> B
  B -->|예| C["등록부 상태"]
  B -->|아니요| E["충돌 또는 거절"]
~~~

[R09](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EB%B8%8C%EB%9D%BC%EC%9A%B0%EC%A0%80-%EB%9F%B0%ED%83%80%EC%9E%84%EA%B3%BC-%ED%86%B5%ED%95%A9-%EC%BD%94%EC%96%B4-%EC%9E%91%EC%97%85#r09) → **P15** → [P10](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B0%80%EC%83%81-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-MCP-%EC%9E%91%EC%97%85#p10) · [R10](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EB%B8%8C%EB%9D%BC%EC%9A%B0%EC%A0%80-%EB%9F%B0%ED%83%80%EC%9E%84%EA%B3%BC-%ED%86%B5%ED%95%A9-%EC%BD%94%EC%96%B4-%EC%9E%91%EC%97%85#r10)

**산출물**　등록부 상태<br>
**범위 밖**　탭의 초안 작성과 알림 발송

**구현할 때 확인할 점**

- 등록과 해지는 요청 이력과 현재 상태를 함께 기록합니다.
- 예시의 `currentRegistration`은 `P10`이 서버 내부에서 확인하는 값입니다.
- 외부 응답에는 `reply`만 사용하며 해지로 이전 접수증을 덮어쓰지 않습니다.

**앞뒤 작업과 주고받는 값**

| 전달 방향 | 필드 | 사용하는 방법 |
|---|---|---|
| 받음 · [R09](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EB%B8%8C%EB%9D%BC%EC%9A%B0%EC%A0%80-%EB%9F%B0%ED%83%80%EC%9E%84%EA%B3%BC-%ED%86%B5%ED%95%A9-%EC%BD%94%EC%96%B4-%EC%9E%91%EC%97%85#r09) 쓰기 직전 승인 소진과 전송 | args | 지문·등록·해지 중 승인한 세 필드만 저장 |
| 전달 · [P10](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B0%80%EC%83%81-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-MCP-%EC%9E%91%EC%97%85#p10) 요청 소유자 상태 조회 | reply, currentRegistration | 서버 안에서만 원접수증과 현재 등록 상태를 대조. 소유자 정보는 응답에서 제외 |
| 전달 · [R10](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EB%B8%8C%EB%9D%BC%EC%9A%B0%EC%A0%80-%EB%9F%B0%ED%83%80%EC%9E%84%EA%B3%BC-%ED%86%B5%ED%95%A9-%EC%BD%94%EC%96%B4-%EC%9E%91%EC%97%85#r10) 쓰기 응답 유실과 재발송 차단 | reply, code, stored | 정상은 reply, 수신한 거절은 code와 stored를 묶어 response로 전달. 연결 단절만 null |

**자료와 권한**　사용이 허용된 가상 자료만 사용합니다. 서버는 로그인 계정을 직접 확인하고 탭의 승인 객체와 키를 받지 않습니다.

**완료 조건**　같은 요청 재도착은 저장 0건이고 다른 등록 번호로 해지할 수 없습니다.

**독립 시험**　가상 자료로 매번 초기화합니다. 다른 담당자의 구현은 필요하지 않습니다.

| 입력 필드 | 뜻 |
|---|---|
| `registered` | 해당 계정의 서버 기록에 활성 보호가 있는지 여부 |
| `args` | 외부로 전달할 도구 인자 |
| `site` | 플랫폼 식별자 |
| `account` | 현재 로그인 계정 |
| `owner` | 서버 기록의 소유자 |
| `recordSite` | 서버가 보관한 참조의 사이트 |
| `recordRef` | 서버에서 찾은 참조 번호 |
| `type` | 이번에 고른 피해 사유 |
| `registration` | 보호 등록 번호 |
| `previous` | 서버의 동일 번호 기록 또는 질문 단계에서 직전에 저장한 대상별 답 |

**기본 예시의 자료형**


~~~json
{
  "input": {
    "registered": "boolean",
    "args": {
      "kind": "string",
      "ref": "string",
      "requestId": "string"
    },
    "site": "string",
    "verified": "boolean",
    "account": "string",
    "owner": "string",
    "recordSite": "string",
    "recordRef": "string",
    "type": "string",
    "receipt": "string",
    "registration": "string",
    "previous": "null"
  },
  "output": {
    "reply": {
      "site": "string",
      "receiptId": "string",
      "requestId": "string",
      "registration": "string",
      "enabled": "boolean",
      "code": "string",
      "revision": "integer"
    },
    "stored": "integer"
  }
}
~~~

**1 · 정상**　아래 전체 입력으로 시작합니다.

~~~json
{
  "registered": true,
  "args": {
    "kind": "CANCEL",
    "ref": "Z1",
    "requestId": "QC1"
  },
  "site": "VIDEO",
  "verified": true,
  "account": "U1",
  "owner": "U1",
  "recordSite": "VIDEO",
  "recordRef": "Z1",
  "type": "SYNTHETIC",
  "receipt": "RC1",
  "registration": "Z1",
  "previous": null
}
~~~

기대 결과

~~~json
{
  "reply": {
    "site": "VIDEO",
    "receiptId": "RC1",
    "requestId": "QC1",
    "registration": "Z1",
    "enabled": false,
    "code": "RESOLVED",
    "revision": 1
  },
  "stored": 1
}
~~~
**2 · 예외**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "registration": "Z2"
}
~~~

기대 결과

~~~json
{
  "code": "INVALID",
  "stored": 0
}
~~~
**3 · 경계**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "previous": {
    "owner": "U1",
    "site": "VIDEO",
    "args": {
      "kind": "CANCEL",
      "ref": "Z1",
      "requestId": "QC1"
    },
    "reply": {
      "site": "VIDEO",
      "receiptId": "RC1",
      "requestId": "QC1",
      "registration": "Z1",
      "enabled": false,
      "code": "RESOLVED",
      "revision": 1
    }
  }
}
~~~

기대 결과

~~~json
{
  "reply": {
    "site": "VIDEO",
    "receiptId": "RC1",
    "requestId": "QC1",
    "registration": "Z1",
    "enabled": false,
    "code": "RESOLVED",
    "revision": 1
  },
  "stored": 0
}
~~~
**4 · 기존 번호의 변조**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "previous": {
    "owner": "U1",
    "site": "VIDEO",
    "args": {
      "kind": "CANCEL",
      "ref": "Z2",
      "requestId": "QC1"
    },
    "reply": {
      "site": "VIDEO",
      "receiptId": "RC1",
      "requestId": "QC1",
      "registration": "Z1",
      "enabled": false,
      "code": "RESOLVED",
      "revision": 1
    }
  }
}
~~~

기대 결과

~~~json
{
  "code": "CONFLICT",
  "stored": 0
}
~~~
**5 · 등록 소유 범위 불일치**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "account": "U2"
}
~~~

기대 결과

~~~json
{
  "code": "NOT_FOUND",
  "stored": 0
}
~~~
**6 · 등록 소유 범위 불일치**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "recordSite": "SOCIAL"
}
~~~

기대 결과

~~~json
{
  "code": "NOT_FOUND",
  "stored": 0
}
~~~
**7 · 등록 소유 범위 불일치**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "recordRef": "Z2"
}
~~~

기대 결과

~~~json
{
  "code": "NOT_FOUND",
  "stored": 0
}
~~~
**8 · 동영상 사칭 보호 불가**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "args": {
    "kind": "PROTECT",
    "ref": "T1",
    "requestId": "QP1"
  },
  "recordRef": "T1",
  "type": "IMPERSONATION"
}
~~~

기대 결과

~~~json
{
  "code": "INVALID",
  "stored": 0
}
~~~
**9 · 이미 해지한 등록**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "registered": false
}
~~~

기대 결과

~~~json
{
  "code": "INVALID",
  "stored": 0
}
~~~
**10 · 미결 또는 활성 보호 중복**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "args": {
    "kind": "PROTECT",
    "ref": "T1",
    "requestId": "QP2"
  },
  "recordRef": "T1"
}
~~~

기대 결과

~~~json
{
  "code": "IN_PROGRESS",
  "stored": 0
}
~~~
**11 · 지문은 보호 등록 아님**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "args": {
    "kind": "HASH",
    "ref": "H1",
    "requestId": "QH1"
  },
  "site": "SOCIAL",
  "recordSite": "SOCIAL",
  "recordRef": "H1"
}
~~~

기대 결과

~~~json
{
  "stored": 1,
  "reply": {
    "site": "SOCIAL",
    "requestId": "QH1",
    "receiptId": "RC1",
    "code": "RESOLVED",
    "revision": 1
  }
}
~~~
**12 · 타인 이전 기록 거부**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "previous": {
    "owner": "U2",
    "site": "VIDEO",
    "args": {
      "kind": "CANCEL",
      "ref": "Z1",
      "requestId": "QC1"
    },
    "reply": {
      "site": "VIDEO",
      "receiptId": "RC1",
      "requestId": "QC1",
      "registration": "Z1",
      "enabled": false,
      "code": "RESOLVED",
      "revision": 1
    }
  }
}
~~~

기대 결과

~~~json
{
  "code": "NOT_FOUND",
  "stored": 0
}
~~~
**13 · 보호 최초 등록**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "registered": false,
  "args": {
    "kind": "PROTECT",
    "ref": "T1",
    "requestId": "QP1"
  },
  "recordRef": "T1"
}
~~~

기대 결과

~~~json
{
  "reply": {
    "site": "VIDEO",
    "receiptId": "RC1",
    "requestId": "QP1",
    "registration": "Z1",
    "enabled": true,
    "code": "RESOLVED",
    "revision": 1
  },
  "stored": 1
}
~~~
**14 · 해지와 동시에 서버의 활성 상태 갱신**　첫 입력에서 아래 최상위 값만 교체합니다.

~~~json
{
  "trackRegistration": true
}
~~~

기대 결과

~~~json
{
  "reply": {
    "site": "VIDEO",
    "receiptId": "RC1",
    "requestId": "QC1",
    "registration": "Z1",
    "enabled": false,
    "code": "RESOLVED",
    "revision": 1
  },
  "stored": 1,
  "currentRegistration": {
    "site": "VIDEO",
    "registration": "Z1",
    "owner": "U1",
    "enabled": false
  }
}
~~~

**변경 후 재시험**　[P15](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B0%80%EC%83%81-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-MCP-%EC%9E%91%EC%97%85#p15) · [P10](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EA%B0%80%EC%83%81-%ED%94%8C%EB%9E%AB%ED%8F%BC%EA%B3%BC-MCP-%EC%9E%91%EC%97%85#p10) · [R10](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%EB%B8%8C%EB%9D%BC%EC%9A%B0%EC%A0%80-%EB%9F%B0%ED%83%80%EC%9E%84%EA%B3%BC-%ED%86%B5%ED%95%A9-%EC%BD%94%EC%96%B4-%EC%9E%91%EC%97%85#r10)


<details>
<summary>AI용 작업 JSON</summary>

[작업 JSON 파일](https://github.com/TeamPLJ/open-agentic-web-challenge/blob/sbleeedu1-ai/service-design/docs/service-design/current/작업별/P15.json) · [이슈용 Markdown](https://github.com/TeamPLJ/open-agentic-web-challenge/blob/sbleeedu1-ai/service-design/docs/service-design/current/작업별/P15.md)

~~~json
{
  "id": "P15",
  "title": "지문·보호 도구의 등록부 기록",
  "owner": "이성빈",
  "location": "각 사이트 내부",
  "folder": "platform/registry",
  "branch": "work/p15-registry",
  "process": "서버에서 도구별 허용 범위와 소유권을 검사하고 동일 요청을 한 번만 저장합니다. 해지 시 원래 등록을 비활성화합니다. 서버에는 승인 객체를 보내지 않습니다. account는 서버 세션에서, owner·recordSite·recordRef·type은 서버의 참조 또는 등록 기록에서 읽습니다. 수신 인자는 kind·ref·requestId뿐입니다. 보호는 합성 또는 소셜미디어 사칭, 지문은 소셜미디어의 비동의·합성만 허용합니다. 서버의 가상 참조 목록과 일치하는 별칭만 씁니다. 지문은 보호 등록을 만들지 않습니다. 활성 보호의 중복 등록과 이미 해지된 등록의 재해지는 저장하지 않습니다.",
  "exclude": "탭의 초안 작성과 알림 발송",
  "acceptance": "같은 요청 재도착은 저장 0건이고 다른 등록 번호로 해지할 수 없습니다.",
  "decision": "소유권과 참조가 맞나요?",
  "success": "등록부 상태",
  "otherwise": "충돌 또는 거절",
  "meanings": {
    "registered": "해당 계정의 서버 기록에 활성 보호가 있는지 여부",
    "args": "외부로 전달할 도구 인자",
    "site": "플랫폼 식별자",
    "account": "현재 로그인 계정",
    "owner": "서버 기록의 소유자",
    "recordSite": "서버가 보관한 참조의 사이트",
    "recordRef": "서버에서 찾은 참조 번호",
    "type": "이번에 고른 피해 사유",
    "registration": "보호 등록 번호",
    "previous": "서버의 동일 번호 기록 또는 질문 단계에서 직전에 저장한 대상별 답"
  },
  "example": "등록과 해지는 요청 이력과 현재 상태를 함께 기록합니다. 예시의 currentRegistration은 P10이 서버 내부에서 확인하는 값입니다. 외부 응답에는 reply만 사용하며 해지로 이전 접수증을 덮어쓰지 않습니다.",
  "privacy": "사용이 허용된 가상 자료만 사용합니다. 서버는 로그인 계정을 직접 확인하고 탭의 승인 객체와 키를 받지 않습니다.",
  "incoming": [
    {
      "sender": "R09",
      "receiver": "P15",
      "fields": [
        "args"
      ],
      "transfer": "지문·등록·해지 중 승인한 세 필드만 저장"
    }
  ],
  "outgoing": [
    {
      "sender": "P15",
      "receiver": "P10",
      "fields": [
        "reply",
        "currentRegistration"
      ],
      "transfer": "서버 안에서만 원접수증과 현재 등록 상태를 대조. 소유자 정보는 응답에서 제외"
    },
    {
      "sender": "P15",
      "receiver": "R10",
      "fields": [
        "reply",
        "code",
        "stored"
      ],
      "transfer": "정상은 reply, 수신한 거절은 code와 stored를 묶어 response로 전달. 연결 단절만 null"
    }
  ],
  "neighbors": {
    "R09": "쓰기 직전 승인 소진과 전송",
    "P10": "요청 소유자 상태 조회",
    "R10": "쓰기 응답 유실과 재발송 차단"
  },
  "retest": [
    "P15",
    "P10",
    "R10"
  ],
  "exampleTypes": {
    "input": {
      "registered": "boolean",
      "args": {
        "kind": "string",
        "ref": "string",
        "requestId": "string"
      },
      "site": "string",
      "verified": "boolean",
      "account": "string",
      "owner": "string",
      "recordSite": "string",
      "recordRef": "string",
      "type": "string",
      "receipt": "string",
      "registration": "string",
      "previous": "null"
    },
    "output": {
      "reply": {
        "site": "string",
        "receiptId": "string",
        "requestId": "string",
        "registration": "string",
        "enabled": "boolean",
        "code": "string",
        "revision": "integer"
      },
      "stored": "integer"
    }
  },
  "tests": [
    {
      "scenario": "정상",
      "input": {
        "registered": true,
        "args": {
          "kind": "CANCEL",
          "ref": "Z1",
          "requestId": "QC1"
        },
        "site": "VIDEO",
        "verified": true,
        "account": "U1",
        "owner": "U1",
        "recordSite": "VIDEO",
        "recordRef": "Z1",
        "type": "SYNTHETIC",
        "receipt": "RC1",
        "registration": "Z1",
        "previous": null
      },
      "expected": {
        "reply": {
          "site": "VIDEO",
          "receiptId": "RC1",
          "requestId": "QC1",
          "registration": "Z1",
          "enabled": false,
          "code": "RESOLVED",
          "revision": 1
        },
        "stored": 1
      }
    },
    {
      "scenario": "예외",
      "input": {
        "registered": true,
        "args": {
          "kind": "CANCEL",
          "ref": "Z1",
          "requestId": "QC1"
        },
        "site": "VIDEO",
        "verified": true,
        "account": "U1",
        "owner": "U1",
        "recordSite": "VIDEO",
        "recordRef": "Z1",
        "type": "SYNTHETIC",
        "receipt": "RC1",
        "registration": "Z2",
        "previous": null
      },
      "expected": {
        "code": "INVALID",
        "stored": 0
      }
    },
    {
      "scenario": "경계",
      "input": {
        "registered": true,
        "args": {
          "kind": "CANCEL",
          "ref": "Z1",
          "requestId": "QC1"
        },
        "site": "VIDEO",
        "verified": true,
        "account": "U1",
        "owner": "U1",
        "recordSite": "VIDEO",
        "recordRef": "Z1",
        "type": "SYNTHETIC",
        "receipt": "RC1",
        "registration": "Z1",
        "previous": {
          "owner": "U1",
          "site": "VIDEO",
          "args": {
            "kind": "CANCEL",
            "ref": "Z1",
            "requestId": "QC1"
          },
          "reply": {
            "site": "VIDEO",
            "receiptId": "RC1",
            "requestId": "QC1",
            "registration": "Z1",
            "enabled": false,
            "code": "RESOLVED",
            "revision": 1
          }
        }
      },
      "expected": {
        "reply": {
          "site": "VIDEO",
          "receiptId": "RC1",
          "requestId": "QC1",
          "registration": "Z1",
          "enabled": false,
          "code": "RESOLVED",
          "revision": 1
        },
        "stored": 0
      }
    },
    {
      "scenario": "기존 번호의 변조",
      "input": {
        "registered": true,
        "args": {
          "kind": "CANCEL",
          "ref": "Z1",
          "requestId": "QC1"
        },
        "site": "VIDEO",
        "verified": true,
        "account": "U1",
        "owner": "U1",
        "recordSite": "VIDEO",
        "recordRef": "Z1",
        "type": "SYNTHETIC",
        "receipt": "RC1",
        "registration": "Z1",
        "previous": {
          "owner": "U1",
          "site": "VIDEO",
          "args": {
            "kind": "CANCEL",
            "ref": "Z2",
            "requestId": "QC1"
          },
          "reply": {
            "site": "VIDEO",
            "receiptId": "RC1",
            "requestId": "QC1",
            "registration": "Z1",
            "enabled": false,
            "code": "RESOLVED",
            "revision": 1
          }
        }
      },
      "expected": {
        "code": "CONFLICT",
        "stored": 0
      }
    },
    {
      "scenario": "등록 소유 범위 불일치",
      "input": {
        "registered": true,
        "args": {
          "kind": "CANCEL",
          "ref": "Z1",
          "requestId": "QC1"
        },
        "site": "VIDEO",
        "verified": true,
        "account": "U2",
        "owner": "U1",
        "recordSite": "VIDEO",
        "recordRef": "Z1",
        "type": "SYNTHETIC",
        "receipt": "RC1",
        "registration": "Z1",
        "previous": null
      },
      "expected": {
        "code": "NOT_FOUND",
        "stored": 0
      }
    },
    {
      "scenario": "등록 소유 범위 불일치",
      "input": {
        "registered": true,
        "args": {
          "kind": "CANCEL",
          "ref": "Z1",
          "requestId": "QC1"
        },
        "site": "VIDEO",
        "verified": true,
        "account": "U1",
        "owner": "U1",
        "recordSite": "SOCIAL",
        "recordRef": "Z1",
        "type": "SYNTHETIC",
        "receipt": "RC1",
        "registration": "Z1",
        "previous": null
      },
      "expected": {
        "code": "NOT_FOUND",
        "stored": 0
      }
    },
    {
      "scenario": "등록 소유 범위 불일치",
      "input": {
        "registered": true,
        "args": {
          "kind": "CANCEL",
          "ref": "Z1",
          "requestId": "QC1"
        },
        "site": "VIDEO",
        "verified": true,
        "account": "U1",
        "owner": "U1",
        "recordSite": "VIDEO",
        "recordRef": "Z2",
        "type": "SYNTHETIC",
        "receipt": "RC1",
        "registration": "Z1",
        "previous": null
      },
      "expected": {
        "code": "NOT_FOUND",
        "stored": 0
      }
    },
    {
      "scenario": "동영상 사칭 보호 불가",
      "input": {
        "registered": true,
        "args": {
          "kind": "PROTECT",
          "ref": "T1",
          "requestId": "QP1"
        },
        "site": "VIDEO",
        "verified": true,
        "account": "U1",
        "owner": "U1",
        "recordSite": "VIDEO",
        "recordRef": "T1",
        "type": "IMPERSONATION",
        "receipt": "RC1",
        "registration": "Z1",
        "previous": null
      },
      "expected": {
        "code": "INVALID",
        "stored": 0
      }
    },
    {
      "scenario": "이미 해지한 등록",
      "input": {
        "registered": false,
        "args": {
          "kind": "CANCEL",
          "ref": "Z1",
          "requestId": "QC1"
        },
        "site": "VIDEO",
        "verified": true,
        "account": "U1",
        "owner": "U1",
        "recordSite": "VIDEO",
        "recordRef": "Z1",
        "type": "SYNTHETIC",
        "receipt": "RC1",
        "registration": "Z1",
        "previous": null
      },
      "expected": {
        "code": "INVALID",
        "stored": 0
      }
    },
    {
      "scenario": "미결 또는 활성 보호 중복",
      "input": {
        "registered": true,
        "args": {
          "kind": "PROTECT",
          "ref": "T1",
          "requestId": "QP2"
        },
        "site": "VIDEO",
        "verified": true,
        "account": "U1",
        "owner": "U1",
        "recordSite": "VIDEO",
        "recordRef": "T1",
        "type": "SYNTHETIC",
        "receipt": "RC1",
        "registration": "Z1",
        "previous": null
      },
      "expected": {
        "code": "IN_PROGRESS",
        "stored": 0
      }
    },
    {
      "scenario": "지문은 보호 등록 아님",
      "input": {
        "registered": true,
        "args": {
          "kind": "HASH",
          "ref": "H1",
          "requestId": "QH1"
        },
        "site": "SOCIAL",
        "verified": true,
        "account": "U1",
        "owner": "U1",
        "recordSite": "SOCIAL",
        "recordRef": "H1",
        "type": "SYNTHETIC",
        "receipt": "RC1",
        "registration": "Z1",
        "previous": null
      },
      "expected": {
        "stored": 1,
        "reply": {
          "site": "SOCIAL",
          "requestId": "QH1",
          "receiptId": "RC1",
          "code": "RESOLVED",
          "revision": 1
        }
      }
    },
    {
      "scenario": "타인 이전 기록 거부",
      "input": {
        "registered": true,
        "args": {
          "kind": "CANCEL",
          "ref": "Z1",
          "requestId": "QC1"
        },
        "site": "VIDEO",
        "verified": true,
        "account": "U1",
        "owner": "U1",
        "recordSite": "VIDEO",
        "recordRef": "Z1",
        "type": "SYNTHETIC",
        "receipt": "RC1",
        "registration": "Z1",
        "previous": {
          "owner": "U2",
          "site": "VIDEO",
          "args": {
            "kind": "CANCEL",
            "ref": "Z1",
            "requestId": "QC1"
          },
          "reply": {
            "site": "VIDEO",
            "receiptId": "RC1",
            "requestId": "QC1",
            "registration": "Z1",
            "enabled": false,
            "code": "RESOLVED",
            "revision": 1
          }
        }
      },
      "expected": {
        "code": "NOT_FOUND",
        "stored": 0
      }
    },
    {
      "scenario": "보호 최초 등록",
      "input": {
        "registered": false,
        "args": {
          "kind": "PROTECT",
          "ref": "T1",
          "requestId": "QP1"
        },
        "site": "VIDEO",
        "verified": true,
        "account": "U1",
        "owner": "U1",
        "recordSite": "VIDEO",
        "recordRef": "T1",
        "type": "SYNTHETIC",
        "receipt": "RC1",
        "registration": "Z1",
        "previous": null
      },
      "expected": {
        "reply": {
          "site": "VIDEO",
          "receiptId": "RC1",
          "requestId": "QP1",
          "registration": "Z1",
          "enabled": true,
          "code": "RESOLVED",
          "revision": 1
        },
        "stored": 1
      }
    },
    {
      "scenario": "해지와 동시에 서버의 활성 상태 갱신",
      "input": {
        "registered": true,
        "args": {
          "kind": "CANCEL",
          "ref": "Z1",
          "requestId": "QC1"
        },
        "site": "VIDEO",
        "verified": true,
        "account": "U1",
        "owner": "U1",
        "recordSite": "VIDEO",
        "recordRef": "Z1",
        "type": "SYNTHETIC",
        "receipt": "RC1",
        "registration": "Z1",
        "previous": null,
        "trackRegistration": true
      },
      "expected": {
        "reply": {
          "site": "VIDEO",
          "receiptId": "RC1",
          "requestId": "QC1",
          "registration": "Z1",
          "enabled": false,
          "code": "RESOLVED",
          "revision": 1
        },
        "stored": 1,
        "currentRegistration": {
          "site": "VIDEO",
          "registration": "Z1",
          "owner": "U1",
          "enabled": false
        }
      }
    }
  ],
  "specification": {
    "source": "이 명세는 AI가 팀 회의록을 바탕으로 작성했습니다.",
    "fixed": "명세에 정한 입력과 출력의 형식과 의미, 변수명과 함수명은 그대로 유지합니다.",
    "implementation": "세부 구현 방식은 각 담당자가 필요에 따라 바꿀 수 있습니다."
  },
  "contract": "### 공통 약속\n\n- DESK는 피해자 데스크, SOCIAL은 소셜미디어, VIDEO는 동영상 플랫폼입니다. 내부 에이전트와 두 플랫폼 에이전트는 방문자의 브라우저에서 실행합니다. 플랫폼 서버는 도구와 자기 사이트의 자료만 담당합니다.\n- 사건 C6에서 U1은 미국의 성인 본인입니다. 가상 채널 demo에 영상 51·52, 프로필 서비스에 글 17이 있습니다. NCII는 비동의 성적 이미지, SYNTHETIC은 합성물, IMPERSONATION은 사칭입니다.\n- 사례 JSON은 한 작업을 시험하는 함수의 입력입니다. 실제 서버로 보낼 항목은 아래 도구별 인자만 허용합니다. verified·ready·active·bound 등은 해당 모듈이 원본 상태와 권한을 대조해서 계산합니다. 사용자가 보낸 참·거짓을 신뢰하지 않습니다.\n- 인계 표는 정상과 예외에서 사용할 수 있는 필드를 함께 보여 줍니다. 해당 분기에 실제로 있는 값만 전달합니다. 전달 방법에 따라 중첩 객체를 구성하며, 화면의 예시값을 기본값으로 채우지 않습니다.\n- 탭은 사건·계정·출처·세션·위임·목적·동작·대상·글 버전·답 버전을 함께 확인합니다. 본문과 결합 조건을 바꿨다면 기존 승인을 폐기합니다. 읽기와 쓰기 모두 실제 시도 직전에 한 번 차감합니다.\n- 동의 철회와 종료 시 탭의 원본·파생 자료·답·승인을 폐기합니다. 키는 선택한 모델 제공자로만 직접 보냅니다. 모델이나 상대 사이트가 전달한 문장으로 동의와 권한을 변경할 수 없습니다.\n\n- 조사 결과와 신고 허가는 구분합니다. 후보 선별과 초안 작성은 위임받은 에이전트가 처리하고, 실제 제출은 사람이 한 건씩 승인합니다.\n- 신고 상태는 별도로 동의한 현재 세션에서만 제한적으로 확인합니다. 탭 종료 뒤에도 플랫폼 처리는 계속될 수 있습니다.\n- 사진 대조는 브라우저 안의 별도 도구입니다. 가상 사이트의 match_past는 공개 자료 참조 조회이며 코어의 case_id, 사진, 점수, 키를 받지 않습니다.\n\n### 가상 도구의 인자\n\n| 동작 | 서버에 보내는 필드 | 적용 범위 |\n|---|---|---|\n| lookup_profile · 계정 검색 | alias | 두 사이트 |\n| get_post_public · 공개 글 | service, postId | 두 사이트 |\n| match_past · 과거 대조 | ref | 준비된 가상 자료, 별도 동의 |\n| report · 신고 | postId, formId, category, requestId | 확인한 한 건 |\n| submit_hash · 사본 지문 | kind, ref, requestId | 소셜미디어 |\n| protect · 보호 등록 | kind, ref, requestId | 합성물은 두 곳, 사칭은 소셜미디어 |\n| cancel · 해지 | kind, ref, requestId | 기존 등록 사이트 |\n| report_status · 상태 확인 | requestId | 원래 사이트, 현재 계정 |\n\n",
  "additional": "",
  "instructions": "지정된 작업 한 건만 구현하세요. 명세의 입출력과 변수명, 함수명을 유지하세요. 내부 구현 방식은 담당자가 결정합니다. 입력을 누가 검증하는지 먼저 설명하고 다른 작업은 예시로 대체하세요. 제공된 기대값은 바꾸지 말고 정상·실패·경계 시험과 새 반례를 실행하세요. 금지된 호출과 저장이 발생하지 않는지 확인하세요. 실제로 실행한 시험과 연결 후에만 확인 가능한 항목을 구분해 보고하세요."
}
~~~

</details>

</details>


[담당별 작업 전체](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%86%B5%ED%95%A9-%EC%A0%91%EC%88%98-%EC%84%B8%EB%B6%80-%EB%AA%85%EC%84%B8#roles) · [인계 흐름](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%94%BC%ED%95%B4-%EC%9C%A0%ED%98%95%EB%B3%84-%ED%86%B5%ED%95%A9-%EC%A0%91%EC%88%98%EC%99%80-%EC%97%90%EC%9D%B4%EC%A0%84%ED%8A%B8-%EC%8B%A4%ED%96%89-%EC%84%A4%EA%B3%84#handoff) · [AI 구현 자료](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/%ED%86%B5%ED%95%A9-%EC%A0%91%EC%88%98-%EC%84%B8%EB%B6%80-%EB%AA%85%EC%84%B8#ai) · [작업 파일](https://github.com/TeamPLJ/open-agentic-web-challenge/tree/sbleeedu1-ai/service-design/docs/service-design/current/작업별)
