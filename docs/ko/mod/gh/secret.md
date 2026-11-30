---
url: /ko/mod/gh/secret.md
---
# x gh secret

GitHub secret 관리

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x gh secret ls](#x-gh-secret-ls) | 비밀값 목록 |
| [x gh secret set](#x-gh-secret-set) | 비밀값 생성 또는 업데이트 |
| [x gh secret rm](#x-gh-secret-rm) | 비밀값 삭제 |


### x gh secret ls

비밀값 목록


- **예시**:

x-cmd 조직의 비밀값 목록

```sh
x gh secret ls --org x-cmd
```

- **사용법**:

```sh
x gh secret ls
```

### x gh secret set

비밀값 생성 또는 업데이트


- **예시**:

&lt;org_name&gt; 조직의 action 비밀값 생성 또는 업데이트

```sh
x gh secret set --org <org_name> <secret_name>=<secret_value>
```

&lt;owner/repo&gt; 저장소의 action 비밀값 생성 또는 업데이트

```sh
x gh secret set --repo <owner/repo> <secret_name>=<secret_value>
```

".env" 파일에서 가져온 여러 비밀값을 &lt;owner/repo&gt; 저장소의 action 비밀값으로 설정

```sh
x gh secret set --repo <owner/repo> --file .env
```

- **사용법**:

```sh
x gh secret set <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 대상 비밀값. &lt;secret_name&gt;=&lt;secret_value&gt; |


### x gh secret rm

비밀값 삭제


- **사용법**:

```sh
x gh secret rm <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 비밀값 이름 |
