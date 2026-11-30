---
url: /ko/mod/webtop/container.md
---
# x webtop container

webtop 컨테이너 관리

## 예시

webtop 이미지에서 ubuntu-kde 데스크톱 시스템 컨테이너 생성

```sh
x webtop container run ubuntu-kde
```

모든 webtop 컨테이너 나열

```sh
x webtop container ps
```

x-webtop-40000 컨테이너에 로그인하고 bash 세션 열기

```sh
x webtop container bash x-webtop-40000
```

x-webtop-40000 컨테이너 중지

```sh
x webtop container stop x-webtop-40000
```

모든 webtop 컨테이너를 강제로 제거

```sh
x webtop container rmfa
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x webtop container rmfa](#x-webtop-container-rmfa) | 모든 webtop 컨테이너를 강제로 제거 |
| [x webtop container run](#x-webtop-container-run) | webtop 이미지로 새 컨테이너를 생성하고 실행하기 |
| [x webtop container ps](#x-webtop-container-ps) | 모든 webtop 컨테이너 나열하기 |
| [x webtop container stop](#x-webtop-container-stop) | webtop 컨테이너 중지 |
| [x webtop container restart](#x-webtop-container-restart) | Webtop 컨테이너 재시작 |
| [x webtop container start](#x-webtop-container-start) | 중지된 Webtop 컨테이너 시작 |
| [x webtop container rm](#x-webtop-container-rm) | webtop 컨테이너 삭제 |
| [x webtop container pause](#x-webtop-container-pause) | webtop 컨테이너 내의 모든 프로세스 일시 중지 |
| [x webtop container unpause](#x-webtop-container-unpause) | webtop 컨테이너 내의 프로세스 재개 |
| [x webtop container bash](#x-webtop-container-bash) | webtop 컨테이너에 로그인하고 bash 세션 열기 |
| [x webtop container all](#x-webtop-container-all) | 한 번의 클릭으로 모든 webtop 컨테이너 처리 |


### x webtop container rmfa

모든 webtop 컨테이너를 강제로 제거


- **사용법**:

```sh
x webtop container|c rmfa
```

### x webtop container run

webtop 이미지로 새 컨테이너를 생성하고 실행하기


- **예시**:

webtop 이미지로 ubuntu-kde 데스크톱 시스템 컨테이너 생성

```sh
x webtop container run ubuntu-kde
```

ubuntu-kde 컨테이너를 생성하고 컨테이너의 접미사로 007 설정

```sh
x webtop container run --name 007 ubuntu-kde
```

ubuntu-kde 컨테이너를 생성하고 40001 포트를 사용하도록 설정

```sh
x webtop container run -p 40001 ubuntu-kde
```

- **사용법**:

```sh
x webtop container|c run <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | webtop 이미지 |


### x webtop container ps

모든 webtop 컨테이너 나열하기


- **사용법**:

```sh
x webtop container|c ps [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--csv` | CSV 형식으로 출력 |


### x webtop container stop

webtop 컨테이너 중지


- **예시**:

이름이 x-webtop-40000인 컨테이너 중지

```sh
x webtop container stop x-webtop-40000
```

접미사 이름이 40000인 컨테이너 중지

```sh
x webtop container stop 40000
```

ID가 1c574bbf68f1인 컨테이너 중지

```sh
x webtop container stop --id 1c574bbf68f1
```

모든 webtop 컨테이너 중지

```sh
x webtop container stop --all
```

- **사용법**:

```sh
x webtop container|c stop [SUB_COMMAND] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 컨테이너 |


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x webtop container stop --all](#x-webtop-container-stop-all) | 모든 webtop 컨테이너 중지 |


### x webtop container stop --all

모든 webtop 컨테이너 중지


- **사용법**:

```sh
x webtop container|c stop --all|-a
```

### x webtop container restart

Webtop 컨테이너 재시작


- **예시**:

이름이 x-webtop-40000인 컨테이너 재시작

```sh
x webtop container restart x-webtop-40000
```

접미사 이름이 40000인 컨테이너 재시작

```sh
x webtop container restart 40000
```

ID가 1c574bbf68f1인 컨테이너 재시작

```sh
x webtop container restart --id 1c574bbf68f1
```

- **사용법**:

```sh
x webtop container|c restart <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 컨테이너 |


### x webtop container start

중지된 Webtop 컨테이너 시작


- **예시**:

이름이 x-webtop-40000인 컨테이너 시작

```sh
x webtop container start x-webtop-40000
```

접미사 이름이 40000인 컨테이너 시작

```sh
x webtop container start 40000
```

ID가 1c574bbf68f1인 컨테이너 시작

```sh
x webtop container start --id 1c574bbf68f1
```

- **사용법**:

```sh
x webtop container|c start <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 컨테이너 |


### x webtop container rm

webtop 컨테이너 삭제


- **예시**:

이름이 x-webtop-40000인 컨테이너 삭제

```sh
x webtop container rm x-webtop-40000
```

접미사 이름이 40000인 컨테이너 삭제

```sh
x webtop container rm 40000
```

ID가 1c574bbf68f1인 컨테이너 삭제

```sh
x webtop container rm --id 1c574bbf68f1
```

- **사용법**:

```sh
x webtop container|c rm <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 컨테이너 |


### x webtop container pause

webtop 컨테이너 내의 모든 프로세스 일시 중지


- **예시**:

x-webtop-40000 컨테이너 내의 모든 프로세스 일시 중지

```sh
x webtop container pause x-webtop-40000
```

ID가 1c574bbf68f1인 컨테이너 내부의 프로세스 일시 중지

```sh
x webtop container pause --id 1c574bbf68f1
```

webtop 컨테이너들 내의 모든 프로세스 일시 중지

```sh
x webtop container pause --all
```

- **사용법**:

```sh
x webtop container|c pause [SUB_COMMAND] <#n>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#n` | 컨테이너 |


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x webtop container pause --all](#x-webtop-container-pause-all) | 모든 webtop 컨테이너 |


### x webtop container pause --all

모든 webtop 컨테이너


- **사용법**:

```sh
x webtop container|c pause --all|-a
```

### x webtop container unpause

webtop 컨테이너 내의 프로세스 재개


- **예시**:

x-webtop-40000 컨테이너 내의 모든 프로세스 재개

```sh
x webtop container unpause x-webtop-40000
```

ID가 1c574bbf68f1인 컨테이너 내부의 프로세스 재개

```sh
x webtop container unpause --id 1c574bbf68f1
```

webtop 컨테이너들 내의 모든 프로세스 재개

```sh
x webtop container unpause --all
```

- **사용법**:

```sh
x webtop container|c unpause [SUB_COMMAND] <#n>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#n` | 컨테이너 |


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x webtop container unpause --all](#x-webtop-container-unpause-all) | 모든 webtop 컨테이너 |


### x webtop container unpause --all

모든 webtop 컨테이너


- **사용법**:

```sh
x webtop container|c unpause --all|-a
```

### x webtop container bash

webtop 컨테이너에 로그인하고 bash 세션 열기


- **예시**:

x-webtop-40000 컨테이너에 로그인하고 bash 세션 열기

```sh
x webtop container bash x-webtop-40000
```

- **사용법**:

```sh
x webtop container|c bash <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 컨테이너 |


### x webtop container all

한 번의 클릭으로 모든 webtop 컨테이너 처리


- **예시**:

모든 webtop 컨테이너 중지

```sh
x webtop container all stop
```

모든 webtop 컨테이너 재시작

```sh
x webtop container all restart
```

- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x webtop container all pause](#x-webtop-container-all-pause) | webtop 컨테이너들 내의 모든 프로세스 중지 |
| [x webtop container all unpause](#x-webtop-container-all-unpause) | 모든 webtop 컨테이너 내의 프로세스 재개 |
| [x webtop container all start](#x-webtop-container-all-start) | 모든 webtop 컨테이너 시작 |
| [x webtop container all restart](#x-webtop-container-all-restart) | 모든 webtop 컨테이너 재시작 |
| [x webtop container all stop](#x-webtop-container-all-stop) | 모든 webtop 컨테이너 중지 |


### x webtop container all pause

webtop 컨테이너들 내의 모든 프로세스 중지


- **사용법**:

```sh
x webtop container|c all pause
```

### x webtop container all unpause

모든 webtop 컨테이너 내의 프로세스 재개


- **사용법**:

```sh
x webtop container|c all unpause
```

### x webtop container all start

모든 webtop 컨테이너 시작


- **사용법**:

```sh
x webtop container|c all start
```

### x webtop container all restart

모든 webtop 컨테이너 재시작


- **사용법**:

```sh
x webtop container|c all restart
```

### x webtop container all stop

모든 webtop 컨테이너 중지


- **사용법**:

```sh
x webtop container|c all stop
```