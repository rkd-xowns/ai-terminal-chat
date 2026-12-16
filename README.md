# AI Terminal Chat

터미널용 Claude Code(`claude -p`)를 채팅 화면으로 쓰는 맥·윈도우 앱입니다. 개발자용입니다.
A small macOS and Windows chat window for the Claude Code CLI. For developers.

> Anthropic과 관계없는 개인 프로젝트입니다. Not affiliated with Anthropic.

## 무엇이 좋은가
- 데스크톱 앱보다 대화마다 쓰는 토큰이 적음
- 프로젝트 폴더별 대화 목록, 허락 카드, `/` 명령, 사용 한도 보기
- 가벼운 대화(코드 작업 없이 질문·웹 검색만)
- 일이 끝나거나 허락이 필요하면 맥 알림, 사용 한도가 초기화되는 시각에도 알림(앱이 켜져 있을 때)
- 설정 창(⌘,): 테마, 언어(한국어·English), 짧은 답, 자동 정리, 작업 폴더, 로그인 계정, MCP 연결 상태
- **웹 미리보기**(보기 → 미리보기, ⌘K): Claude가 만든 웹 화면을 채팅 옆 칸이나 따로 창에 띄움(⇧⌘K로 오감). Claude가 그 화면을 직접 찍어 보고 눌러 볼 수 있음. 화면에서 요소를 골라 누르면 그 요소의 위치·글·모양이 입력창에 들어감
- **터미널 칸**(보기 → 터미널, ⌘T): 채팅 칸 아래에 그 대화 폴더의 셸을 엶. 탭으로 여러 개, 16색 표시
- **정리하고 끝내기**(⌘E): 대화 내용을 프로젝트 `CLAUDE.md`의 '현재 상황'에 정리해 다음 대화가 이어받게 함. 설정에서 켜면 대화가 길어질 때 자동으로 정리. 끝나거나 실패하면 알림
- **짧은 답**: 인사·되풀이 없이 짧게 답하게 해 출력 토큰을 아낌
- **토큰 사용량 창**(⌘U): 오늘·최근 7일·폴더별·대화별 사용량, 많이 쓴 메시지, 줄이는 팁
- 모든 것이 내 컴퓨터 안(127.0.0.1)에서만 돎. 대화 기록도 내 컴퓨터에만 저장

## 꼭 필요한 것 (없으면 앱이 안 돎)
맥:
- macOS 13 이상, Apple Silicon(M1 이후) 맥
- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) (내 Claude 요금제/계정을 그대로 씀). 처음 실행할 때 안내 창에서 설치와 로그인을 함. Claude Pro나 Max 구독 필요

윈도우: Windows 10·11(64비트). Node.js는 필요 없고 Claude Code는 위처럼 처음 실행할 때 설치·로그인함

## 깔아 두면 좋은 것 (앱 메뉴가 이걸 전제로 만들어짐)
| 무엇 | 왜 | 설치 |
|---|---|---|
| ponytail 플러그인 | 입력창 옆 **ponytail** 메뉴(끔·lite·full·ultra)가 이 플러그인을 씀. 군더더기 코드와 긴 답을 줄여 토큰을 아낌. 없으면 메뉴가 꺼져 보임 | 처음 설정 창의 '기본 플러그인'에서 설치(Git 필요). 나중에 깔려면 터미널에서 `claude` 실행 후 `/plugin marketplace add dietrichgebert/ponytail` → `/plugin install ponytail@ponytail` |
| `~/.claude/CLAUDE.md` | 짧은 답 말투·작업 규칙을 모든 대화에 적용 | 이 저장소의 `CLAUDE.example.md`를 복사해 고쳐 씀(개인정보·비밀 값은 적지 말 것) |
| [Ollama](https://ollama.com) + `gemma4:26b` | '정리하고 끝내기'와 `/` 명령 한국어 설명을 내 맥에서 처리해 Claude 토큰을 아낌 | Ollama 설치 후 `ollama pull gemma4:26b` (약 16GB, 메모리 32GB 이상 권장) |

다 없어도 채팅·허락 카드·알림 같은 기본 기능은 그대로 씀.

## 설치
1. [최신 릴리스](https://github.com/rkd-xowns/ai-terminal-chat/releases/latest)에서 `AI-Terminal-Chat.dmg`를 받아 열고, 안의 앱을 두 번 눌러 **설치하기**를 누릅니다. 이어서 Claude Code 설치 → 로그인 → 기본 플러그인(ponytail·unslop, 뺄 수 있음) 순서로 안내합니다. Apple 공증을 받은 앱입니다.
2. 메뉴 **AI Terminal Chat → 설정…**(⌘,)의 '바꾸기…'나 **작업 폴더 바꾸기…**에서 프로젝트들이 들어 있는 폴더를 고릅니다. 처음엔 `~/dev`가 있으면 그것, 없으면 홈 폴더입니다.
3. (선택) 위 '깔아 두면 좋은 것'을 준비합니다. 플러그인을 깐 뒤에는 앱을 다시 열어 주세요.

## 윈도우판 설치
1. [최신 릴리스](https://github.com/rkd-xowns/ai-terminal-chat/releases/latest)에서 `AI-Terminal-Chat-Windows.zip`(약 161MB)을 받아 풀고, `AI Terminal Chat Setup.exe`를 실행합니다. 관리자 권한 없이 내 계정에 설치되고 시작 메뉴에 생깁니다. 지울 때는 Windows 설정의 앱 목록에서 제거합니다.
2. 코드 서명이 없어 'Windows의 PC 보호' 창이 뜨면 **추가 정보 → 실행**을 누릅니다.
3. 메뉴 **파일 → 작업 폴더 바꾸기…**에서 프로젝트 폴더를 고릅니다.

위 기능 설명의 ⌘는 윈도우에서 Ctrl입니다. 터미널 칸은 PowerShell이고, 아이메시지 폰 알림은 없습니다.

## 골라 쓰는 기능 (준비가 좀 필요함, 안 써도 앱은 그대로 돎)
따로 깔거나 적어 넣어야 켜지는 기능입니다. 귀찮으면 건너뛰세요. 준비하지 않으면 그냥 꺼져 있고, 다른 기능에는 영향이 없습니다.

- **폰 알림(아이메시지):** 맥 알림이 뜰 때 폰으로도 메시지를 보냅니다.
  - 준비: 맥 '메시지' 앱에 애플 계정으로 로그인되어 있어야 함. **설정…**(⌘,) → '폰 알림'에 받을 번호(`+8210…`)나 애플 계정 메일을 적고 켭니다.
  - 처음 보낼 때 맥이 '메시지 앱 제어'를 허락할지 묻습니다. 앱이 켜져 있고 맥이 깨어 있을 때만 보냅니다.
- **로컬 모델로 '정리하고 끝내기' + `/` 명령 한국어 설명:** 내 맥의 AI 모델이 대신 해서 Claude 토큰을 아낍니다.
  - 준비: 위 표의 Ollama 줄.
  - Ollama가 없거나 꺼져 있으면 정리는 예전처럼 Claude가 하고, `/` 명령 설명은 영어로 보입니다.
  - 로컬 모델은 Claude보다 정리가 짧고 가끔 빠뜨립니다. 정리 결과가 마음에 안 들면 Ollama를 끄고 쓰세요.

## 주의
- 허락 방식 기본값은 **물어보고 함**입니다. '알아서 함'으로 바꾸면 코드 수정·명령을 묻지 않고 실행합니다(위험한 일은 Claude Code 안전 검사가 막음).
- 화면은 한국어·영어입니다(설정 → 언어, 기본은 맥 언어를 따름).
- 설정을 바꾸는 기능(플러그인 켜고 끄기, '정리하고 끝내기')은 바꾸기 전 파일을 `~/Library/Application Support/claude-chat/backups`에 남깁니다.

## 라이선스
무료로 쓸 수 있지만 고치기·다시 배포·코드 가져다 쓰기는 안 됩니다. 자세한 건 [LICENSE](LICENSE). All rights reserved.

터미널 칸은 [SwiftTerm](https://github.com/migueldeicaza/SwiftTerm)(MIT, Copyright (c) 2019-2026 Miguel de Icaza)을 씁니다. 윈도우판은 Electron, [xterm.js](https://github.com/xtermjs/xterm.js)(MIT), [node-pty](https://github.com/microsoft/node-pty)(MIT)를 씁니다.
