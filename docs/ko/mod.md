---
url: /ko/mod.md
---
# `x <mod>`

> Functional modules provided by X-CMD, invoked using the `x <mod>`, For more information [get-started](/ko/mod/get-started.md)

## Modules

### AI & Agent 🌟

- [x claw 🔥](/ko/mod/claw.md): x-cmd AI 메시지 봇
- [x agent 🔥](/ko/mod/agent.md): x-cmd AI 에이전트 통합 도구
- [x skill0 🔥](/ko/mod/skill0.md): 시드 스킬 모음과 관리 도구: 방법론 + 모범 규칙으로 LLM의 잠재력을 발휘
- [x skill](/ko/mod/skill.md): Skill 관리
- [x repo](/ko/mod/repo.md): 코드 저장소 관리자 (에이전트 공유)
- [x abox](/ko/mod/abox.md): AI Agent Box - Docker 컨테이너 관리 모듈
- [x slash](/ko/mod/slash.md): Agent Slash Command 관리자
- [x ask](/ko/mod/ask.md): AI 질문 답변 도우미
- [x gram](/ko/mod/gram.md): 모든 에이전트 프로세스를 강제 종료하고 메모리 데이터를 보관한 뒤 원본 파일을 정리합니다.
- [x whisper](/ko/mod/whisper.md): whisper.cpp를 위한 확장 모듈
- [x claude](/ko/mod/claude.md): Claude Code용 강화된 명령줄 모듈
- [x codex](/ko/mod/codex.md): Codex를 위한 확장된 명령줄 모듈
- [x openai](/ko/mod/openai.md): OpenAI API를 통합하여 ChatGPT 대화, 텍스트 생성, 이미지 생성, 음성 변환 등 강력한 AI 기능을 제공합니다
- [x gemini](/ko/mod/gemini.md): Gemini AI 모델 사용
- [x deepseek](/ko/mod/deepseek.md): DeepSeek AI 모델 사용
- [x moonshot](/ko/mod/moonshot.md): Moonshot이 제공하는 AI 서비스를 사용합니다. Moonshot의 대형 모델은 Kimi라는 이름입니다
- [x kimi](/ko/mod/kimi.md): kimi-cli를 위한 강화된 명령줄 모듈
- [x zhipu](/ko/mod/zhipu.md): Zhipu AI 모델 사용
- [x doubao](/ko/mod/doubao.md): Volcano Ark 플랫폼을 통해 Doubao 대형 모델에 접속
- [x mistral](/ko/mod/mistral.md): Mistral이 제공하는 AI 서비스를 사용하기
- [x grok](/ko/mod/grok.md): xAI grok 모델 사용
- [x clawhub](/ko/mod/clawhub.md): ClawHub 스킬 마켓플레이스 클라이언트
- [x openclaw](/ko/mod/openclaw.md): OpenClaw을 위한 명령줄 확장 모듈
- [x crush](/ko/mod/crush.md): crush를 위한 강화된 명령줄 모듈
- [x aider](/ko/mod/aider.md): aider를 위한 강화된 명령줄 모듈
- [x lms](/ko/mod/lms.md): LM Studio 명령줄
- [x llmf](/ko/mod/llmf.md): llamafile 기반 무의존성 로컬 LLM 실행기
- [x ollama](/ko/mod/ollama.md): Ollama를 위한 명령줄 클라이언트 도구로, 대규모 언어 모델을 로컬에서 실행하기 위한 오픈소스 프레임워크입니다.
- [x writer](/ko/mod/writer.md): AI 텍스트 처리 모듈
- [x jina](/ko/mod/jina.md): jina.ai용 CLI로, 웹사이트 콘텐츠 가져오기, 벡터 데이터 생성 등의 기능을 제공합니다.
- [x buse](/ko/mod/buse.md): browser-use를 위한 확장 모듈
- [x openspec](/ko/mod/openspec.md): openspec 명령 기능 확장
- [x speckit](/ko/mod/speckit.md): Spec Kit을 위한 확장 모듈

### 표준 라이브러리

- [x tailer](/ko/mod/tailer.md): 메시지 큐 테일러
- [x service](/ko/mod/service.md): 시스템 서비스 관리자
- [x worker](/ko/mod/worker.md): 워커 프로세스 관리자
- [x sudo](/ko/mod/sudo.md): 사용자의 PATH와 환경 변수를 유지하면서 상승된 권한으로 명령 실행
- [x os](/ko/mod/os.md): 운영체제 정보
- [x is](/ko/mod/is.md): 값이 기대에 맞는지 확인
- [x tmp](/ko/mod/tmp.md): 임시 파일 및 디렉터리 관리자
- [x ccmd](/ko/mod/ccmd.md): 명령 결과 캐시
- [x tee](/ko/mod/tee.md): 출력을 파일과 표준 출력으로 리디렉션 (종료 코드 유지)
- [x str](/ko/mod/str.md): 문자열 처리 도구
- [x rand](/ko/mod/rand.md): 랜덤 데이터 생성기
- [x uuid](/ko/mod/uuid.md): UUID 생성기
- [x assert](/ko/mod/assert.md): 테스트 단언 모듈 - 예상 동작 검증
- [x date](/ko/mod/date.md): 날짜 및 시간
- [x cron](/ko/mod/cron.md): cron 작업 스케줄러
- [x epoch](/ko/mod/epoch.md): Unix epoch 타임스탬프 유틸리티
- [x humantime](/ko/mod/humantime.md): 사람이 읽기 쉬운 시간 변환기
- [x timeout](/ko/mod/timeout.md): 시간 제한을 두고 명령 실행
- [x tmo](/ko/mod/tmo.md): 시간 제한으로 명령 실행
- [x sleep](/ko/mod/sleep.md): 잠자기 및 작업 예약
- [x fsiter](/ko/mod/fsiter.md): 파일 시스템 반복 및 검색 도구
- [x seq](/ko/mod/seq.md): 숫자 수열을 출력하거나 처리
- [x cutt](/ko/mod/cutt.md): cut과 유사하며, 테이블 형식 데이터 입력에서 출력할 행 및 열 범위를 선택하는 데 사용됩니다
- [x line](/ko/mod/line.md): 행 단위 처리를 위한 함수
- [x column](/ko/mod/column.md): 표 정렬 도구
- [x bakman](/ko/mod/bakman.md): 백업 관리자
- [x root](/ko/mod/root.md): x-cmd 루트 디렉터리 관리
- [x shortcut](/ko/mod/shortcut.md): 셸 간 별칭 관리자
- [x notify](/ko/mod/notify.md): 시스템 알림 보내기

### 터미널 최적화

- [x theme](/ko/mod/theme.md): 터미널 명령줄 프롬프트 테마 변경
- [x tmux](/ko/mod/tmux.md): 강화된 tmux 명령
- [x advise](/ko/mod/advise.md): advise jso를 기반으로 명령 완성을 생성합니다
- [x starship](/ko/mod/starship.md): starship을 위해 설계된 확장 모듈
- [x ohmyposh](/ko/mod/ohmyposh.md): oh-my-posh를 위해 설계된 확장 모듈
- [x font](/ko/mod/font.md): 폰트 도구 모음
- [x cd](/ko/mod/cd.md): 향상된 cd 명령
- [x hotkey](/ko/mod/hotkey.md): 단축키로 바인딩된 위젯 관리
- [x colr](/ko/mod/colr.md): 컬러 파인더
- [x pick](/ko/mod/pick.md): 터미널의 대화형 GREP 도구
- [x cowsay](/ko/mod/cowsay.md): ASCII 아트 이미지 모듈

### OS 관리

- [x termux](/ko/mod/termux.md): Termux Android 환경
- [x mac](/ko/mod/mac.md): macOS 유틸리티
- [x ps](/ko/mod/ps.md): 프로세스 보기
- [x neo](/ko/mod/neo.md): ASCII 아트 로고와 함께 시스템 정보 표시 (neofetch 유사)
- [x top](/ko/mod/top.md): 대화형 UI를 갖춘 프로세스 뷰어
- [x btop](/ko/mod/btop.md): 시스템 리소스 모니터
- [x htop](/ko/mod/htop.md): htop을 위한 강화된 모듈
- [x id](/ko/mod/id.md): 사용자 신원 표시
- [x uname](/ko/mod/uname.md): 시스템 정보 표시
- [x sysctl](/ko/mod/sysctl.md): sysctl을 위한 확장 모듈
- [x uptime](/ko/mod/uptime.md): 시스템 가동 시간과 로드 평균 표시
- [x kill](/ko/mod/kill.md): kill 명령 개선
- [x last](/ko/mod/last.md): 사용자 로그인 기록 표시
- [x pb](/ko/mod/pb.md): 크로스 플랫폼 클립보드 도구

### 하드웨어

- [x hw](/ko/mod/hw.md): 하드웨어 주변기기 개요
- [x free](/ko/mod/free.md): 메모리 사용량 표시
- [x cpu](/ko/mod/cpu.md): CPU 정보, 통계 및 감지
- [x gpu](/ko/mod/gpu.md): GPU 정보, 통계 및 디스플레이 세부 정보
- [x df](/ko/mod/df.md): 디스크 공간 사용량 표시
- [x smart](/ko/mod/smart.md): smartctl 명령 기능 확장
- [x ncdu](/ko/mod/ncdu.md): ncdu용 확장 모듈
- [x disk](/ko/mod/disk.md): 디스크 정보, 파일 시스템 사용량 및 파티션 목록
- [x wifi](/ko/mod/wifi.md): WiFi 인터페이스 정보, 네트워크 스캔 및 연결 관리
- [x usb](/ko/mod/usb.md): USB 장치 정보 및 목록
- [x display](/ko/mod/display.md): 디스플레이 정보 및 상태

### 파일/스토리지

- [x zuz](/ko/mod/zuz.md): 파일 압축 및 해제, 파일 내용 보기
- [x ls](/ko/mod/ls.md): 향상된 ls 명령
- [x ll](/ko/mod/ll.md): 목록 정보
- [x lsof](/ko/mod/lsof.md): lsof를 위한 확장 모듈
- [x path](/ko/mod/path.md): 명령줄에서 PATH 변수 관리
- [x stat](/ko/mod/stat.md): 파일 또는 파일 시스템 상태를 표시한다
- [x facl](/ko/mod/facl.md): 파일 액세스 제어 목록(ACL) 가져오기

### 네트워크

- [x gg](/ko/mod/gg.md): Google Gemini AI 검색 도구
- [x ping](/ko/mod/ping.md): ping을 위한 확장 모듈
- [x tping](/ko/mod/tping.md): TCP 포트 ping
- [x hi](/ko/mod/hi.md): HTTP 정보 출력
- [x ip](/ko/mod/ip.md): IP 주소 조회
- [x arp](/ko/mod/arp.md): ARP 테이블 가져오기
- [x dns](/ko/mod/dns.md): DNS 유틸리티
- [x nets](/ko/mod/nets.md): netstat를 위한 확장 모듈
- [x host](/ko/mod/host.md): /etc/hosts 파일을 기반으로 한 호스트 테이블 관리
- [x hostname](/ko/mod/hostname.md): 시스템 호스트명 관리
- [x route](/ko/mod/route.md): 라우팅 테이블 가져오기
- [x proxy](/ko/mod/proxy.md): 프록시 설정 도구

### XaaS

- [x ossinsight](/ko/mod/ossinsight.md): ossinsight CLI
- [x umami](/ko/mod/umami.md): umami의 CLI
- [x mirror](/ko/mod/mirror.md): 개발용 미러 소스 설정
- [x hub](/ko/mod/hub.md): 스크립트를 클라우드에 안전하게 업로드, 저장, 공유하기
- [x ws](/ko/mod/ws.md): 워크스페이스 관리 도구

### 정보

- [x tldr](/ko/mod/tldr.md): 콘솔 명령을 위한 협업 치트시트
- [x tlfz](/ko/mod/tlfz.md): TLDR FZF - fzf를 사용하는 대화형 TLDR 브라우저
- [x man](/ko/mod/man.md): 향상된 man 명령어
- [x mankier](/ko/mod/mankier.md): ManKier의 man 페이지를 검색하고 탐색
- [x cht](/ko/mod/cht.md): 개발자를 위한 치트시트
- [x dbnomics](/ko/mod/dbnomics.md): DBnomics 경제 데이터 API 클라이언트
- [x hn](/ko/mod/hn.md): 명령줄 대화형 테이블 인터페이스에서 Hacker News 탐색
- [x se](/ko/mod/se.md): Stack Exchange 검색 및 둘러보기
- [x wkp](/ko/mod/wkp.md): 위키백과 검색 및 문서 요약 가져오기
- [x ddgo](/ko/mod/ddgo.md): 인터넷 검색 엔진 DuckDuckGo CLI
- [x rfc](/ko/mod/rfc.md): RFC 문서를 위해 설계된 모듈
- [x gtb](/ko/mod/gtb.md): 거턴베르크 프로젝트에서 책을 검색하고 둘러본다
- [x coin](/ko/mod/coin.md): 암호화폐 마켓 뷰어 (CoinPaprika 데이터 소스)
- [x coincap](/ko/mod/coincap.md): CoinCap 암호화폐 마켓 플랫폼 뷰어
- [x ascii](/ko/mod/ascii.md): ASCII 관련 작업 처리
- [x wttr](/ko/mod/wttr.md): 날씨 보기
- [x emoji](/ko/mod/emoji.md): 이모티콘 나열
- [x hua](/ko/mod/hua.md): 중국 고전 시 읽기 도구

### 캘린더

- [x ccal](/ko/mod/ccal.md): 중국 음력
- [x gcal](/ko/mod/gcal.md): GNU gcal 캘린더 유틸리티를 위한 확장 모듈
- [x cal](/ko/mod/cal.md): 기본적으로 그레고리력을 사용하는 개선된 cal 명령

### 데이터 처리

- [x jq](/ko/mod/jq.md): jq를 위한 강화 모듈
- [x yq](/ko/mod/yq.md): yq를 위한 확장 모듈
- [x sed](/ko/mod/sed.md): sed를 위한 강화 모듈
- [x sd](/ko/mod/sd.md): sd를 위한 확장 모듈
- [x grep](/ko/mod/grep.md): 대화형 기능을 갖춘 패턴 검색
- [x rg](/ko/mod/rg.md): rg을 위한 확장 모듈
- [x find](/ko/mod/find.md): AI 에이전트를 위해 find를 감싼 셸 래퍼. 기본적으로 노이즈 디렉터리를 가지치기합니다. 가지치기는 세 가지 차원(숨김 디렉터리, 프로젝트 노이즈, HOME의 플랫폼 디렉터리)으로 관리됩니다.
- [x bfind](/ko/mod/bfind.md): 기본 가지치기를 적용하는 BFS 래퍼, 얕은 계층 우선, AI 에이전트용

### 패키지 관리

- [x install](/ko/mod/install.md): 소프트웨어, 스킬 등을 위한 크로스 플랫폼 설치 도구
- [x uninstall](/ko/mod/uninstall.md): 소프트웨어 제거 프로그램
- [x env](/ko/mod/env.md): 환경 관리
- [x pkg](/ko/mod/pkg.md): 패키지 관리자
- [x eget](/ko/mod/eget.md): 프로젝트 공식 저장소에서 바로 쓸 수 있는 바이너리를 직접 받아오세요. 최신부터 구버전까지 원하는 버전을 모두 지원합니다. 여기에 단순 이름 한 번으로 설치하는 기능까지 — sudo 불필요, 중국 지역용 내장 호스팅 가속 지원
- [x cosmo](/ko/mod/cosmo.md): Cosmopolitan 으로 빌드된 애플리케이션 실행
- [x asdf](/ko/mod/asdf.md): adsf를 강화하기 위해 설계되었습니다
- [x pixi](/ko/mod/pixi.md): pixi를 위한 확장 모듈
- [x pkgx](/ko/mod/pkgx.md): pkgx를 위한 확장 모듈
- [x apt](/ko/mod/apt.md): apt 명령 확장
- [x pacman](/ko/mod/pacman.md): pacman 명령 개선
- [x aur](/ko/mod/aur.md): AUR의 애플리케이션을 검색하고 둘러보기
- [x paru](/ko/mod/paru.md): paru 명령 기능 확장
- [x dnf](/ko/mod/dnf.md): dnf 명령 기능 개선
- [x yum](/ko/mod/yum.md): yum 명령어 기능 확장
- [x brew](/ko/mod/brew.md): Homebrew 패키지 관리자 래퍼
- [x apk](/ko/mod/apk.md): apk 명령 개선
- [x scoop](/ko/mod/scoop.md): Windows 패키지 관리 도구
- [x choco](/ko/mod/choco.md): 오픈소스 소프트웨어를 위한 서드파티 Windows 패키지 관리자.
- [x winget](/ko/mod/winget.md): Microsoft가 공식적으로 Windows 패키지 관리자를 출시

### 메시지 푸시

- [x weixin](/ko/mod/weixin.md): WeChat iLink 봇
- [x qywx](/ko/mod/qywx.md): x qywx 를 사용하여 WXwork 메시지를 보내고 수신합니다.
- [x discord](/ko/mod/discord.md): Discord 그룹 봇을 사용하여 메시지 보내기
- [x telegram](/ko/mod/telegram.md): Telegram 그룹 봇을 사용하여 메시지 전송
- [x feishu](/ko/mod/feishu.md): x feishu를 사용하여 Feishu 메시지를 보냅니다.
- [x dingtalk](/ko/mod/dingtalk.md): Dingtalk 그룹 봇을 사용하여 메시지 전송

### 멀티미디어

- [x ffmpeg](/ko/mod/ffmpeg.md): 멀티미디어 변환, 편집 및 스트리밍
- [x gm](/ko/mod/gm.md): graphicsmagick 용 강화 모듈
- [x pandoc](/ko/mod/pandoc.md): pandoc용 확장 모듈

### 보안 및 암호화 🌟

- [x keyring](/ko/mod/keyring.md): 암호화된 로컬 노트 — 재사용 가능한 키 / 자격 증명 / 중요 정보를 OS 암호화 저장소에 보관합니다. OS 수준 보호, 세션 간 조회 가능
- [x cve](/ko/mod/cve.md): x-cmd 기반 CVE 명령줄 인터페이스가 curl을 통해 x-cmd/cve 에서 CVE 인덱스를 가져옵니다.
- [x cwe](/ko/mod/cwe.md): x-cmd가 구동하는 CWE 명령줄 인터페이스는 curl을 통해 MITRE CWE 카탈로그를 가져옵니다.
- [x osv](/ko/mod/osv.md): OSV(Open Source Vulnerabilities) 프로젝트의 CLI
- [x scorecard](/ko/mod/scorecard.md): OpenSSF scorecard 프로젝트를 위해 설계된 모듈
- [x shodan](/ko/mod/shodan.md): shodan 명령줄 인터페이스는 x-cmd를 기반으로 하며 주로 posix shell, awk, curl을 사용합니다.
- [x kev](/ko/mod/kev.md): KEV 카탈로그(알려진 악용 취약점)
- [x hash](/ko/mod/hash.md): 파일 또는 파이프 입력에 대해 MD5, SHA1, SHA256, SHA384, SHA512 체크섬을 계산합니다
- [x hashdir](/ko/mod/hashdir.md): 디렉터리 내용의 해시 계산 (모든 파일 순회)

### SSH

- [x ssh](/ko/mod/ssh.md): ssh를 위한 확장 모듈
- [x cowrie](/ko/mod/cowrie.md): Docker를 사용하여 Cowrie를 빠르게 실행하기
- [x endlessh](/ko/mod/endlessh.md): Docker를 사용하여 endlessh-go를 빠르게 실행
- [x mosh](/ko/mod/mosh.md): mosh를 위한 확장 모듈

### 클라우드 서비스

- [x bwh](/ko/mod/bwh.md): BandwagonHost VPS 관리자
- [x gddy](/ko/mod/gddy.md): Godaddy 웹사이트 명령줄 관리 도구

### Git

- [x gh](/ko/mod/gh.md): 명령줄에서 GitHub 작업을 관리합니다
- [x gt](/ko/mod/gt.md): 명령줄에서 Gitee 작업 관리
- [x gl](/ko/mod/gl.md): 명령줄에서 GitLab 작업을 관리하기
- [x tea](/ko/mod/tea.md): 명령줄에서 gitea 작업을 관리
- [x cb](/ko/mod/cb.md): Codeberg를 위한 경량 CLI
- [x fjo](/ko/mod/fjo.md): 명령줄에서 forgejo 작업을 관리
- [x git](/ko/mod/git.md): git용 강화 모듈
- [x gitconfig](/ko/mod/gitconfig.md): Git 설정 관리
- [x githook](/ko/mod/githook.md): Git 훅 관리

### 컨테이너

- [x docker](/ko/mod/docker.md): 향상된 docker 명령
- [x webtop](/ko/mod/webtop.md): linuxserver/webtop을 위해 설계된 모듈
- [x sb](/ko/mod/sb.md): Deno나 Docker의 최소 권한 샌드박스처럼 제한된 환경에서 명령을 안전하게 실행
- [x lsio](/ko/mod/lsio.md): linuxserver.io에서 빌드한 Docker 이미지를 조회하기 위한

### Shell

- [x nu](/ko/mod/nu.md): nushell을 위한 확장 모듈
- [x elv](/ko/mod/elv.md): elvish를 위한 확장 모듈
- [x fish](/ko/mod/fish.md): fish 셸을 강화하도록 설계된 모듈
- [x onsh](/ko/mod/onsh.md): xonsh를 위한 확장 모듈
- [x tcsh](/ko/mod/tcsh.md): tcsh용 확장 모듈
- [x pwsh](/ko/mod/pwsh.md): PowerShell 명령줄 관리 도구 &lt;unstable&gt;

### 편집기

- [x nano](/ko/mod/nano.md): nano 명령을 감싸는 래퍼로, 필요할 때 GNU nano를 자동으로 설치하여 사용합니다
- [x nanorc](/ko/mod/nanorc.md): nano 구문 강조 및 설정

### 프로그래밍 언어

- [x zig](/ko/mod/zig.md): zig 명령 확장
- [x lua](/ko/mod/lua.md): Lua 확장 모듈
- [x luarocks](/ko/mod/luarocks.md): luarocks 확장 모듈

### Python

- [x python](/ko/mod/python.md): 강화된 python 명령
- [x pip](/ko/mod/pip.md): 강화된 pip 명령

### JS

- [x node](/ko/mod/node.md): 서버 사이드 JavaScript 런타임
- [x npm](/ko/mod/npm.md): Node 패키지 관리자
- [x npx](/ko/mod/npx.md): 로컬 또는 원격 npm 패키지에서 명령 실행
- [x deno](/ko/mod/deno.md): 현대적인 JavaScript 및 TypeScript 런타임
- [x bun](/ko/mod/bun.md): 빠르고 올인원인 JavaScript 런타임

### Perl & Raku

- [x perl](/ko/mod/perl.md): 향상된 perl 명령
- [x raku](/ko/mod/raku.md): 강화된 Raku 명령

### Java

- [x java](/ko/mod/java.md): 확장된 java 명령
- [x groovy](/ko/mod/groovy.md): 확장된 groovy 명령
