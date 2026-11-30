---
url: /ko/mod/ffmpeg.md
---
# x ffmpeg

이 모듈은 환경에 있는 ffmpeg 명령을 우선적으로 사용합니다.

현재 환경에 ffmpeg 명령이 없다면 pixi 모듈을 이용해 빠르게 설치하고 현재 환경에 영향을 주지 않는 방식으로 ffmpeg를 호출합니다.

## 예시

비디오를 mp4 형식에서 avi 형식으로 변환

```sh
x ffmpeg -i test.mp4 test.avi
```

비디오에서 소리를 추출하여 MP3 형식으로 저장

```sh
x ffmpeg -i test.mp4 -vn test.mp3
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x ffmpeg --](/ko/mod/ffmpeg/--.md) | 'ffmpeg' 명령을 직접 실행 |
