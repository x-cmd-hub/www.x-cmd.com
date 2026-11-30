---
url: /ko/mod/zuz/cookbook-1.md
---

# x zuz (1) - 여러 형식을 지원하는 압축·해제 도구

## 파일이나 디렉터리를 아카이브로 묶기

일상적인 작업에서 파일이나 디렉터리를 아카이브로 묶어야 할 때가 많습니다. 하지만 압축 형식마다 필요한 도구가 다르고, 그 도구들의 명령어 형식도 서로 맞지 않는 경우가 많습니다.

그래서 `x-cmd` 는 `x zuz` 모듈을 만들었습니다. 여러 형식을 지원하고 크로스 플랫폼에서 동작하는 압축·해제 도구로, 압축 형식마다 다른 명령어를 기억할 필요 없이 — 명령어 하나로 모든 작업을 편하게 끝낼 수 있도록 설계했습니다.

`x z` 는 `x zuz compress` 명령어의 축약형으로, 지정한 파일이나 디렉터리를 묶어 지정한 형식의 아카이브를 만듭니다.

::: tip
압축에는 `x z` 명령어를 사용하세요
:::

- 예를 들어 `setup.log` 파일을 `zip` 형식으로 압축하려면:

    ```sh
    x z log.zip setup.log
    ```

- 예를 들어 `setup.log` 파일과 `bin/` 디렉터리를 함께 `tar.gz` 형식으로 묶으려면:

    ```sh
    x z example.tar.gz setup.log bin/
    ```

<!-- [image] x z 명령어로 zip 과 tar.gz 아카이브를 만드는 모습 -->
![x z](/ko/image/mod/zuz.1_1.webp)

파일 하나든 여러 파일과 디렉터리든, `x z` 명령어가 알아서 해당 압축 작업을 끝내 줍니다 — 어떤 압축 도구나 명령어 옵션을 쓸지 고민할 필요가 없습니다. 대상 압축 형식과 원본 파일이나 디렉터리만 지정하면 됩니다.

## 지원하는 아카이브 형식 보기

`x zuz` 모듈은 여러 압축 형식을 지원해 흔한 압축·해제 요구를 모두 다룹니다. 다음 명령어로 현재 지원하는 압축·해제 형식을 볼 수 있습니다:

```sh
x zuz show
```

<!-- [image] x zuz show 명령어의 출력 -->
![x zuz show](/ko/image/mod/zuz.1_2.webp)

:::: ul
::: li **지원하는 압축 형식**

- `tar`, `tar.gz`, `tar.Z`, `tar.xz`, `tar.zst`
- `gz`, `bz2`, `xz`, `tgz`, `zst`, `zip`, `rar`, `7z`, `lha`, `lzh`

:::
::: li **지원하는 해제 형식**

- `tar`, `tar.gz`, `tar.Z`, `tar.xz`, `tar.zst`, `tbz`
- `gz`, `bz2`, `xz`, `tgz`, `zst`, `zip`, `rar`, `7z`, `lha`, `lzh`, `Z`

:::
::::

## 압축 해제 없이 아카이브 내용 나열하기

아카이브 내용을 편하게 확인하거나, 파일 무결성을 점검하거나, 특정 파일을 빠르게 찾으려면 `x zuz` 모듈은 전체를 압축 해제하지 않고도 아카이브 안의 파일을 나열할 수 있게 해 줍니다.

예를 들어 `log.zip` 과 `example.tar.gz` 아카이브의 파일을 나열하려면:

```sh
x zuz ls log.zip
x zuz ls example.tar.gz
```

<!-- [image] x zuz ls 명령어의 출력 -->
![x zuz ls](/ko/image/mod/zuz.1_3.webp)

---
[More] zuz 모듈에 대해 더 알아보려면 x-cmd.com/mod/zuz 를 방문해 보세요
