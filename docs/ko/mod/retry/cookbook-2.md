---
url: /ko/mod/retry/cookbook-2.md
---

# x retry – 지원되는 재시도 대상

바이너리로 만들어진 재시도 명령은 외부 명령만 재시도할 수 있고, 현재 셸에 정의된 셸 함수는 재시도할 수 없습니다. 그래서 `x retry` 모듈의 설계 목표는 셸 함수를 지원하게 하는 것이었습니다.

그런데 실제로 깊이 써 보면 여전히 특별히 처리해야 하는 경우가 몇 가지 있습니다. 여기에서 살펴보겠습니다:

## alias로 정의한 명령 재시도하기

alias는 매크로처럼 동작하고 정의 시점에 확장되어야 하므로, 실행하려면 `eval` 함수에 의존합니다.

예를 들어 alias를 이렇게 정의했다고 합시다:

```sh
alias watch-some-file='[ -f $HOME/somefile ] && echo "some file exists."'
```

`x retry watch-some-file`을 그대로 쓰면 `command not found`를 만나게 됩니다.

이럴 때는 `x retry eval 'watch-some-file'`을 쓸 수 있습니다.

일반적으로 **일부 POSIX 셸에서 alias 동작은 조금 복잡할 수 있으니, 가능하면 함수를 쓰는 것을 권장합니다**.

```sh
watch_some_file(){ [ -f $HOME/somefile ] && echo "some file exists."; }
x retry watch_some_file
```

## 환경 변수 전달하는 방법

예를 들어 실행할 명령이 환경 변수를 필요로 한다면:

```sh
JAVA_HOME='$HOME/jdk/home' java_run_app
```

**방법 1**: `retry` 앞에 환경 변수를 붙입니다

```sh
JAVA_HOME="$HOME/jdk/home" x retry java_run_app
```

**방법 2**: `eval`을 사용합니다

```sh
x retry 'eval JAVA_HOME="$HOME/jdk/home" java_run_app'
```

사실 저희는 방법 3도 구현을 고려하고 있습니다:

```sh
x retry -e JAVA_HOME="$HOME/jdk/home" java_run_app
```

지금은 필요한 사용 사례를 아직 찾지 못해 방법 3을 구현하지 않았습니다. 방법 1이나 방법 2로 해결되지 않는 상황을 만나면 [알려 주세요](https://x-cmd.com/start/community).

## 같은 셸에서 정의한 nushell(또는 fish, pwsh, elvish 등) 함수 재시도하기

non-POSIX 셸 환경에서는 x-cmd가 외부 명령으로 실행되므로 nushell에 정의한 함수를 넘길 수 없어, 현재로는 지원하지 않습니다.

다만 `x cd`와 비슷하게, 나중에 이 기능을 쓸 수 있도록 전용 구현을 제공할 예정입니다.
