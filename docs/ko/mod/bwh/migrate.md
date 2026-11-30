---
url: /ko/mod/bwh/migrate.md
---
# x bwh migrate

VPS를 다른 위치로 이전합니다.

## 예시

VPS를 USCA_2 데이터 센터(캘리포니아주 로스앤젤레스)로 이전합니다.

```sh
x bwh migrate start USCA_2
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x bwh migrate start](#x-bwh-migrate-start) | VPS를 새 위치로 마이그레이션 시작. |
| [x bwh migrate available](#x-bwh-migrate-available) | 가능한 모든 마이그레이션 위치를 반환. |


### x bwh migrate start

VPS를 새 위치로 마이그레이션 시작.


- **사용법**:

```sh
x bwh migrate start
```

### x bwh migrate available

가능한 모든 마이그레이션 위치를 반환.


- **사용법**:

```sh
x bwh migrate available
```