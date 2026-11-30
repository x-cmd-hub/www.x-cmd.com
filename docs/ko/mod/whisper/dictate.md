---
url: /ko/mod/whisper/dictate.md
---
# x whisper dictate

음성을 텍스트로 변환

## 사용법

```sh
x whisper dictate [OPTIONS] [FLAGS]
```

## 옵션

| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `-f`, `--file` &lt;file dir&gt; |  | 인식할 오디오 파일 경로 |
| `-m`, `--model` &lt;name&gt; |  | 인식에 사용할 모델을 명시적으로 지정 |
| `-o`, `-of`, `--output-file` &lt;name&gt; |  | 결과를 파일로 출력 |
| `-t`, `--threads` &lt;N&gt; |  | 계산에 사용할 스레드 수 |
| `-p`, `--processors` &lt;N&gt; |  | 계산에 사용할 프로세서 수 |
| `-ot`, `--offset-t` &lt;N&gt; |  | 시간 오프셋(밀리초) |
| `-on`, `--offset-n` &lt;N&gt; |  | 세그먼트 인덱스 오프셋 |
| `-d`, `--duration` &lt;N&gt; |  | 처리할 오디오 길이(밀리초) |
| `-mc`, `--max-context` &lt;N&gt; |  | 저장할 텍스트 컨텍스트 토큰의 최대 개수 |
| `-ml`, `--max-len` &lt;N&gt; |  | 세그먼트 최대 길이(문자) |
| `-bo`, `--best-of` &lt;N&gt; |  | 유지할 최상위 후보 수 |
| `-bs`, `--beam-size` &lt;N&gt; |  | 빔 탐색의 빔 크기 |
| `-wt`, `--word-thold` &lt;N&gt; |  | 단어 타임스탬프 확률 임계값 |
| `-et`, `--entropy-thold` &lt;N&gt; |  | 디코더 실패 엔트로피 임계값 |
| `-lpt`, `--logprob-thold` &lt;N&gt; |  | 디코더 실패 로그 확률 임계값 |
| `-l`, `--language` &lt;LANG&gt; |  | 발화 언어 |
| `--prompt` &lt;PROMPT&gt; |  | 초기 프롬프트 |
| `-oved`, `--ov-e-device` &lt;DNAME&gt; |  | 인코딩 추론에 사용할 OpenVINO 디바이스 |


## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--csv` | 결과를 CSV 파일에 출력 |
| `--json` | 결과를 JSON 파일에 출력 |
| `--txt` | 결과를 텍스트 파일에 출력 |
| `--srt` | 결과를 srt(자막) 파일에 출력 |
| `--karaok` | 노래방 동영상 생성용 스크립트 출력 |
| `-fp`, `--font-path` | 노래방 동영상용 고정폭 글꼴 경로 |
| `-ovtt`, `--output-vtt` | 결과를 vtt 파일에 출력 |
| `-sow`, `--split-on-word` | 토큰이 아닌 단어 단위로 분할 |
| `-debug`, `--debug-mode` | 디버그 모드 활성화 |
| `-tr`, `--translate` | 원래 언어에서 영어로 번역 |
| `-di`, `--diarize` | 스테레오 오디오 화자 분리 |
| `-tdrz`, `--tinydiarize` | tinydiarize 활성화(tdrz 모델 필요) |
| `-nf`, `--no-fallback` | 디코딩 중 온도 폴백을 사용하지 않음 |
| `-ojf`, `--output-json-full` | JSON 파일에 더 많은 정보 포함 |
| `-ps`, `--print-special` | 특수 토큰 출력 |
| `-pc`, `--print-colors` | 색상 출력 |
| `-pp`, `--print-progress` | 진행 상황 출력 |
| `-nt`, `--no-timestamps` | 타임스탬프를 출력하지 않음 |
| `-dl`, `--detect-language` | 언어를 자동 감지한 후 종료 |
| `-ls`, `--log-score` | 토큰의 최상위 디코더 점수를 기록 |
| `-ng`, `--no-gpu` | GPU 비활성화 |
