# fin-commerce

계좌·원장·주문·결제·매칭을 직접 만들며 배우는 학습용 금융 커머스 백엔드.

## 로컬 실행

```bash
cp .env.example .env   # 비밀번호를 바꾼다
docker compose up -d --wait
set -a; . ./.env; set +a
./gradlew bootRun
curl localhost:8080/actuator/health
```

## 검사

```bash
./gradlew check        # 린트(Spotless+ktlint) + 테스트(Testcontainers MySQL, Docker 필요)
./gradlew spotlessApply  # 포맷 자동 수정
```

## 문서

- [ADR](docs/adr)
- [0단계 셋업 설명서](docs/stage0-walkthrough.md)
