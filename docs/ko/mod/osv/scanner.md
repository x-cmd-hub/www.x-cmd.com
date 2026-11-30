---
url: /ko/mod/osv/scanner.md
---
# x osv scanner

osv-scanner로 취약점 검사

## 예시

osv-scanner로 Python, Node.js 등의 프로젝트를 검사

```sh
x osv scanner project/dir/
```

osv-scanner로 requirements.txt, package-lock.json 등 특정 파일을 스캔하여 패키지 확인

```sh
x osv scanner --lockfile requirements.txt
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x osv scanner scan](#x-osv-scanner-scan) | 다양한 매체의 종속성을 스캔하고 OSV 데이터베이스와 대조합니다 |
| [x osv scanner fix](#x-osv-scanner-fix) | [실험적] 매니페스트 및/또는 잠금 파일을 스캔하여 취약점을 찾고 수정 방법을 제안합니다 |


### x osv scanner scan

다양한 매체의 종속성을 스캔하고 OSV 데이터베이스와 대조합니다


- **사용법**:

```sh
x osv scanner scan
```

### x osv scanner fix

[실험적] 매니페스트 및/또는 잠금 파일을 스캔하여 취약점을 찾고 수정 방법을 제안합니다


- **사용법**:

```sh
x osv scanner fix
```