---
url: /ko/start/china-boost.md
---

# 중국 사용자 경험 최적화

<a href="https://gitee.com/x-cmd/x-cmd" target="_blank">
<img
    src="https://img.shields.io/badge/Gitee-x--cmd%2Fx--cmd-blue?logoColor=C71D23&style=flat&colorA=18181B&colorB=107fbc&logo=gitee"
    alt="Gitee:x-cmd/x-cmd"
    class="inline-block mr-2" />
</a>
<a href="https://gitcode.com/x-cmd/x-cmd" target="_blank">
<img
    src="https://img.shields.io/badge/GitCode-x--cmd%2Fx--cmd-blue?logoColor=DA203E&style=flat&colorA=18181B&colorB=107fbc&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAGAAAABgCAMAAADVRocKAAAAPFBMVEUAAADbIEDaID7aID/bID7fIEDaID7bIEDaID7aID7bID7cIEDbID3aID/aID/aID/YID3aID7dID7aID5zWHPKAAAAE3RSTlMAIN+/7xCfQGCAkDBwz69QcM9vGOdDSAAAArBJREFUaN7tmdtS7SAMhoEknArtUt7/XbfjdmbrsiQE2gtn+905o3+aIwHN/4d9w9yBPYqvrn3gYE+BrhMv3rUTqj+uUE/Q+qAPS+oUoUm4aKflE7YR0Ns1eRlM+owfrmlwUZlaaFp2TZxesenBx3D0c5vD01h4apul0oi+a/Pssv6GbYV4s36rUnywLRKk+K/C1ipp9fP2vVQ5A14nD9YY1Bh41U2f92i/fHOKScBzTXMBg9hxmjnknvXIhK9HJTr3/rPby2Y+KM8G+iMvnv5qSFBbwzfN80M+DKfAujMDMvA1MVZRQduQgTCYAdvpSZn0KUlR1QLRKC2A5Up03oCx0QP4wuYs8mNrnbOeshfqh7NRoBXRTjn/0yN0qQPpZgcM3OyAuduB7W4HDnUXU0zewwc+pxI2UuXYserntzaEXMJom/nZiw/ukS8iOUJ14q7z0p4hNpyyCWlQAD9UZJLwR1moaJmd2D57SFNLBlgPwoQHXBTc+MJCOGzhYAxYuSllHPX7wDDkYQup38nC+85ehwKF/Y8iI0HhKMkDsG0R+nu1+hlvC2XvF9LWrSKdId+byaRZGjUF0J12WSHKdYntWa4XLXC2O2Homv3HdgdAuiYJ/V7GSQMvPZWwVkedegdmSCJdsCE+OtmZrtRXZiCQ+oYm3/OA341w0+o79hNt4y3o9Z18kDwU+gE7w5o9bTMp8itun4XZ0fQv3WjZKv4HBMVLtBBeizP/4Qj7+PNpaR2ghN4jxflHodWvJJA/XWPIHiUD6h+Ya5NA5xw2gSx2y/L79a0WnJU6fl2ft7Cuf6cFZ9WNr9eXSbP6MDod41yYknqR1b73M6w7kUm9B2pMQJj6Z7hTyuuJIKvjHswCNlf+4wuZVWz050ZcjmQugkJJO1SHf88E8DluZH75CfwBt54WqcTQWY8AAAAASUVORK5CYII="
    alt="GitCode:x-cmd/x-cmd"
    class="inline-block mr-2" />
</a>

국내 사용자의 경험을 보장하기 위해 상당한 작업을 해 왔습니다:

::::ul
:::li 중국어-영어 이중 언어 지원
로그뿐 아니라 모든 도움말 문서와 데모에 중국어와 영어 이중 언어 버전을 제공해 쉽게 이해하고 쓸 수 있게 했습니다. 기본 언어는 환경 언어에 맞춰 자동으로 전환됩니다.

문제 해결을 돕기 위해 로그는 통일해 영어로 기록합니다. 해법이 여러 언어를 걸칠 수 있기 때문에, 영어 로그를 붙여 넣으면 사용자가 어떤 언어의 검색을 하든 더 포괄적인 검색 결과를 얻어 잠재적 해법을 놓치지 않습니다.
:::

:::li 중국 미러 가속
배포되는 모든 인덱스 메타데이터 파일을 중국 지역에도 동시에 공개해, 필요한 리소스를 더 빠르게 내려받을 수 있게 했습니다.
:::

:::li 두 플랫폼 이중 바이너리 패키지 배포
바이너리 패키지를 해외에는 GitHub에, 국내에는 codeberg.org나 NPM에 함께 배포해 중국 사용자도 고속 다운로드 경험을 누릴 수 있게 했습니다.
:::

:::li 리소스 패키징과 호스팅
재패키징된 외부 리소스([tldr](/ko/mod/tldr.md) 등)는 중국 지역 미러를 제공해 다운로드 속도를 더 높입니다.
:::

:::li 편리한 미러 소스와 프록시 설정 도구
[apt](/ko/mod/apt.md), [apk](/ko/mod/apk.md), [brew](/ko/mod/brew.md) 같은 모듈은 설정 파일을 직접 수정하지 않고도 국내 미러 소스(예: 청화 원)를 지정하는 미러 하위 명령어를 제공해 절차가 단순해집니다. 게다가 모듈 안의 프록시 하위 명령어로 애플리케이션별 프록시도 쉽게 설정할 수 있습니다.
:::
::::

## 경험 최적화가 켜졌는지 어떻게 확인하나요?

보통 <u>X-CMD를 설치할 때 네트워크와 현재 환경 설정을 감지해 경험 최적화가 자동으로 켜집니다</u>. 켜지지 않았다면 아래 방법으로 확인할 수 있습니다.

::::ul
:::li 언어 설정
**도움말 문서, 데이터 정보, 자동 완성 항목이 중국어를 우선합니다**: `lang` 모듈이 담당합니다

```sh
# 현재 선호 언어 보기
x lang get
# 선호 언어를 중국어로 설정
x lang use zh
```
:::

:::li 다운로드 소스 설정
**X-CMD 바이너리 패키지, 외부 정보, 인덱스 소스 파일에 국내 다운로드 미러가 활성화됩니다**: `websrc` 모듈이 담당합니다

```sh
# 현재 다운로드 소스 보기
x websrc
# 다운로드 소스를 국내 미러로 설정
x websrc use cn
```
:::
::::

## 아직 더 할 일이 있습니다

일부 소프트웨어 내부 코드가 다운로드 소스를 가리키고 있어(Terraform 플러그인 다운로드 같은 것) 접근 문제가 생길 수 있습니다. 소스 코드를 고쳐 다시 컴파일하거나 시스템 수준에서 인증서를 수정하고 redirection을 걸면 해결할 수 있지만, 이런 방법은 너무 침습적이라 현재는 채택하지 않았습니다.

예를 들어 [asdf](/ko/mod/asdf.md)는 github에 의존합니다. `http_proxy`로 현재 shell 환경 프록시를 설정하는 방법 외에도 `x asdf proxy set` 명령어로 asdf의 프록시를 설정할 수 있습니다. 앞으로 사용자가 `x asdf`를 실행하면 x-cmd가 프록시 설정 파일을 자동으로 읽어 프록시를 통해 asdf를 사용하도록 하겠습니다.

## 함께해요

중국의 소프트웨어 공급망에는 아직 개선할 여지가 많습니다. 모두 WeChat 그룹에 참여해 토론해 주세요.

<table>
    <thead>
        <tr>
            <th class="text-center! table-border-right">x-cmd 사용자 교환</th>
            <th class="text-center! table-border-right">oh my x</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td class="w-50% table-border-right"><img src="/image/start/qywx.webp" alt="qywx-qrcode" class="m-auto"></td>
            <td class="w-50% table-border-right"><img src="/imgs/wechat_qrcode.webp" alt="wechat-qrcode" class="m-auto"></td>
        </tr>
        <tr>
            <td class="table-border-right">스캔해 어시스턴트를 추가하고 인증을 마치면 x-cmd 사용자 교환 그룹에 참여해 사용 경험과 모범 사례를 나눌 수 있습니다</td>
            <td class="table-border-right">x-cmd 구독 계정. x-cmd 공식 웹사이트의 새 글을 정기적으로 게시합니다</td>
        </tr>
    </tbody>
</table>
