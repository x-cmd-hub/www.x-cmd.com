---
url: /ko/mod/tee.md
---
# x tee

명령을 실행하고 그 출력을 표준 출력과 파일 양쪽에 기록합니다.

기존 파이프 tee와 달리, 명명된 파이프 기법을 사용하여

명령의 종료 코드와 환경 변수 변경 사항을 유지합니다.

## 예시

예: 빌드하고 로그 기록 (CI 검사를 위해 종료 코드 유지)

```sh
x tee output.txt -- make build
```

예: 로그와 함께 배포 (실패 시 종료 코드 확인 가능)

```sh
x tee deploy.log -- ./deploy.sh
```

예: 테스트 실행 및 결과 저장 (실패 상태 유지)

```sh
x tee results.txt -- pytest tests/
```

예: 여러 명령 (eval 로 셸 연산자를 감싸기)

```sh
x tee -a build.log -- eval 'make clean && make'
```

예: 표준 출력과 표준 오류를 모두 파일로 캡처

```sh
x tee /tmp/build.log -- make 2>&1
```

## 사용법

```sh
x tee
```