이성빈 · 2026년 12월 21~23일 · [기준 코드](https://github.com/TeamPLJ/open-agentic-web-challenge/tree/7e55c8f2f22312f28452bfe9f419c5c4cbfb688e/src/platform) · [팀 회의 자료](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/피해자-데스크와-두-사이트의-연결-검토)

**“제 사진이 여기 올라왔어요.”** 이렇게 말한 사람이 소셜 사이트에서는 프로필 하나를, 영상 사이트에서는 12초에 나오는 장면을 가리켰다고 해 보겠습니다. 어떤 글을 찾았는지, 무엇을 보내기로 했는지, 접수한 뒤 글이 어떻게 됐는지까지 같은 대상을 따라갈 수 있어야 합니다.

<img src="images/sb-1223/Weave-post.png" width="221" alt="Weave에서 demo가 올린 프로필 게시물 17의 열기구 그림"> <img src="images/sb-1223/Frame-post.png" width="221" alt="Frame에서 Gaon Studio의 51번 영상을 12초에 멈춘 화면">

열기구가 보이는 곳은 소셜 사이트 **Weave**, 해 질 녘 바다가 보이는 곳은 영상 사이트 **Frame**입니다. 팀에서 만든 합성 게시물과 시연용 계정으로, 같은 브라우저 안에서 작성자와 신고자, 운영자를 바꿔 가며 확인할 수 있습니다.

## 어느 장면부터 볼까요?

| 해 볼 일 | 개발 기록 |
|---|---|
| 글을 찾고 작성자와 공개 상태를 확인합니다. | [P01~05 · 같은 17번인데 왜 다른 글일까요?](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/같은-17번인데-왜-다른-글일까요) |
| 양식을 고르고 신고한 뒤 운영자와 신고자가 각각 처리 상태를 봅니다. | [P06~10 · 신고가 접수되면 글은 바로 사라질까요?](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/신고가-접수되면-글은-바로-사라질까요) |
| 신고를 건너뛰고 사본 대조용 지문을 내거나 앞으로 올라올 자료에 대한 보호를 신청합니다. | [P11~15 · 신고 없이 보호만 신청하면 어떻게 될까요?](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/신고-없이-보호만-신청하면-어떻게-될까요) |

```mermaid
flowchart TD
 A["피해 상황과 요청"] --> B{"글을 신고할까요?"}
 B -->|예| C["글과 근거 확인"]
 B -->|아니요| G["신고 0건"]
 C --> D{"한 건씩 승인했나요?"}
 D -->|예| E["접수 · 처리 · 조회"]
 D -->|아니요| F["전송 보류"]
 A --> H["지문 또는 보호 선택"]
 H --> I{"별도로 승인했나요?"}
 I -->|예| J["제출 이력 또는 등록"]
 I -->|아니요| F
```

그림은 목표로 하는 흐름입니다. 신고와 보호를 모두 원한다면 각각 승인합니다. 보류한 건은 보내지 않습니다. 두 사이트에서 공개 글 탐색과 운영자 처리, 신고자 조회는 화면으로 확인했습니다. 신고를 처음 넣는 동작은 로컬 서버에 시험 요청을 보냈습니다. 보호 등록과 해지는 사이트 내부 함수를 시험했습니다. **데스크에 말하면 이 과정이 자동으로 이어지는 단계는 아직 남았습니다.**

## 12월 21일에 먼저 본 것

데스크가 알아낸 것은 계정명일 수도 있고, 같은 번호가 붙은 사진과 프로필이 따로 있을 수도 있습니다. 계정명 하나로 글을 정하거나, 공개 조회에 동의했다는 이유로 신고까지 보내면 안 됩니다.

그래서 [공유 명세](https://github.com/TeamPLJ/open-agentic-web-challenge/tree/bc3298ab6552bd2d67c4aa9ea7112180ce40bb22/docs/service-design/current)와 당시 [박준 님의 D01~05 병합본](https://github.com/TeamPLJ/open-agentic-web-challenge/tree/e7857d7323e47eba560f1f404f862a3c105b9779/src/desk), 정승희 님이 남긴 [공개 파일 검사](https://github.com/TeamPLJ/open-agentic-web-challenge/issues/28#issuecomment-7905537018)와 [에이전트 정의 검사](https://github.com/TeamPLJ/open-agentic-web-challenge/issues/28#issuecomment-7906649799)를 대조했습니다. 데스크 쪽은 시작·진술·캡처에서 읽은 글자·주소·동의의 예시 입력을 함수에 넣어 봤습니다. 당시 캡처는 문자 인식이 끝난 값부터 확인했고, 실행기 두 건은 위 댓글로 확인했습니다.

제가 맡은 사이트에서는 **계정으로 글 목록을 찾는 일과 글 한 건을 보는 일을 분리**하고, 사람이 보는 화면과 에이전트가 읽는 결과가 같은 버전인지 먼저 확인하기로 했습니다. [12월 21일 회의 기록](https://github.com/TeamPLJ/team/issues/32)과 [사진 대조 시연](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/얼굴-임베딩-교차검증-재확인-및-SSCD-PDQ-기반-분석·지문-처리-결과-시연)도 함께 참고했습니다.

## 12월 22일과 23일에 달라진 점

- **22일**에 공개 조회부터 신고·보완, 보호 알림까지 P01~13이 병합됐습니다. 운영자가 글을 비공개로 바꾸면 공개 조회에도 빠지고, 신고 처리를 마쳐도 글은 그대로 보일 수 있었습니다. 보호 해지는 [첫 구현](https://github.com/TeamPLJ/open-agentic-web-challenge/commit/53050a9)을 23시 58분에 남겼습니다.
- **23일** 0시 3분에 [해지 확인을 보완](https://github.com/TeamPLJ/open-agentic-web-challenge/commit/33d6b49)하고 0시 11분에 [P14](https://github.com/TeamPLJ/open-agentic-web-challenge/pull/89), 1시 16분에 [P15](https://github.com/TeamPLJ/open-agentic-web-challenge/pull/90)를 병합했습니다. 이후 같은 글을 두 방문자가 보거나, 승인한 사유와 자료가 다르거나, 접수 응답이 늦을 때를 따로 시험했습니다. 시간은 한국 기준입니다.

## 직접 열어 보기

[이 버전의 코드](https://github.com/TeamPLJ/open-agentic-web-challenge/tree/7e55c8f2f22312f28452bfe9f419c5c4cbfb688e)를 내려받아 프로젝트 맨 위 폴더에서 Node.js 24로 실행합니다. 두 사이트만 볼 때는 아래 한 줄이면 됩니다.

```sh
node scripts/p01.ts
```

1. [Weave 프로필 17](http://127.0.0.1:4311/#post/PROFILE/17)과 [Frame 영상 51](http://127.0.0.1:4312/#post/VIDEO/51)을 엽니다. 주소는 서버를 실행한 컴퓨터에서만 열립니다.
2. 프로필 메뉴에서 Viewer `@visitor`, Creator `@demo`, Moderator `@mod`로 바꿔 봅니다. Frame의 좁은 화면에서는 오른쪽 아래 **Account**를 엽니다.
3. 같은 사이트를 탭 두 개에 열고 계정과 게시물 상태가 함께 바뀌는지 확인합니다. 현재 같은 서버를 쓰는 다른 방문자에게도 시연 기록이 보일 수 있습니다. 합성 자료만 사용합니다.
4. 터미널에서 Ctrl+C로 종료합니다. 다시 실행하면 시연 계정과 기록이 처음 상태로 돌아옵니다.

각 글의 시험 명령도 같은 폴더에서 실행합니다. 전체 검사에는 `npm ci`, `npm run typecheck`, `npm run build`, `npm test`를 차례로 씁니다. [병합본 자동 검사](https://github.com/TeamPLJ/open-agentic-web-challenge/actions/runs/51107019567)와 [로컬 실행 안내](https://github.com/TeamPLJ/open-agentic-web-challenge/blob/7e55c8f2f22312f28452bfe9f419c5c4cbfb688e/src/platform/README.md)를 참고하세요.

**세 사람이 함께 이어 볼 장면**은 [팀 회의 자료](https://github.com/TeamPLJ/open-agentic-web-challenge/wiki/피해자-데스크와-두-사이트의-연결-검토)에 따로 모았습니다. 영상 한 건의 접수 직후 창이 닫혀도, 같은 신고를 다시 보내지 않고 처리 상태를 찾을 수 있는지부터 봅니다.
