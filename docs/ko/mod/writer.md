---
url: /ko/mod/writer.md
---
# x writer

AI 모델을 사용하여 텍스트 처리

## 예시

AI를 사용해 중국어로 번역

```sh
echo hello world | @zh
```

AI를 사용해 중국어로 번역

```sh
@zh hello world
```

AI를 사용해 스페인어로 번역

```sh
x writer tran -f ./txt  -c  "Translate to spanish"
```

중국어로 텍스트 요약 생성

```sh
cat ./txt | @zh abs
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x writer init](/ko/mod/writer/init.md) | 대화형 모드에서 프록시 구성을 초기화 |
| [x writer --cfg](/ko/mod/writer/--cfg.md) | AI 모델 및 기본 동작에 대한 설정 관리 |
| [x writer abs](/ko/mod/writer/abs.md) | 텍스트 요약 작성 |
| [x writer refine](/ko/mod/writer/refine.md) | 텍스트 다듬기 |
| [x writer expand](/ko/mod/writer/expand.md) | 텍스트 확장 |
| [x writer tran](/ko/mod/writer/tran.md) | 텍스트 번역 |
| [x writer explain](/ko/mod/writer/explain.md) | 텍스트 설명 |
| [x writer polish](/ko/mod/writer/polish.md) | 문장이 더 우아하고 친근하도록 텍스트 다듬기 |
