# Tachometer — AI API Tachometer

Elysia + Bun + MongoDB 기반 AI API 프록시 성능 계측기.

## 동작

- `https://tach.cometer/pass/<provider-host>/<path>` 형태로 요청 → 해당 프로바이더로 그대로 패스스루
  - 예: `https://tach.cometer/pass/api.openai.com/v1/responses`
  - 예: `https://tach.cometer/pass/api.anthropic.com/v1/messages`
  - 예: `https://tach.cometer/pass/api.some.provider/api/v1/chat/completions`
- 모든 헤더/바디를 그대로 전달하고, 응답도 그대로 스트리밍 반환
- 동시에 측정값 저장: latency, TTFT, P50/P95/P99/AVG, input/output/cached tokens, total tokens, RPM, TPM, tokens/sec, 성공률 등

로컬에서는 `http://localhost:3000/pass/api.openai.com/v1/responses` 처럼 호출.

## 실행

```bash
bun install
# MongoDB 없으면 메모리 저장소로 자동 폴백
MONGO_URL=mongodb://localhost:27017 bun run src/index.ts
# REQUIRE_MONGO=1 이면 Mongo 미연결 시 서버가 시작되지 않음 (폴백 금지)
# 또는
bun run dev
```

## MongoDB 9.0 업그레이드

`docker-compose.yml`은 `mongo:9.0`을 사용합니다. 기존 `mongo:7` 데이터 볼륨은 9.0으로 바로 올릴 수 없고 8.0을 거쳐야 합니다. 드라이버(`mongodb@8`)는 7.0/8.0/9.0 모두와 호환되므로 먼저 배포해도 됩니다.

```bash
# 0) 백업 (볼륨 이름은 docker volume ls로 확인)
docker run --rm -v tachometer_mongo_data:/data -v "$PWD":/backup alpine \
  tar czf /backup/mongo_data-7.tgz -C /data .

docker compose stop app

# 1) 7.0 -> 8.0: docker-compose.yml 이미지를 mongo:8.0으로 바꾼 뒤
docker compose up -d mongo
docker compose exec mongo mongosh --eval 'db.adminCommand({ setFeatureCompatibilityVersion: "8.0", confirm: true })'

# 2) 8.0 -> 9.0: docker-compose.yml 이미지를 mongo:9.0으로 되돌린 뒤
docker compose up -d mongo
docker compose exec mongo mongosh --eval 'db.adminCommand({ setFeatureCompatibilityVersion: "9.0", confirm: true })'

docker compose up -d app
```

업그레이드 중 문제가 생기면 0)의 백업을 복원하는 것이 가장 안전합니다. FCV를 9.0으로 올린 뒤에는 8.0으로의 다운그레이드가 제한됩니다.

## 엔드포인트

- `GET /` 대시보드
- `GET /health`
- `GET /api/stats?window=60` 집계 (window 분, `all` = 전체 시간)
- `GET /api/requests?limit=100` 최근 요청
- `ALL /pass/<target-host>/<rest>` 프록시

## 측정 항목

- `latencyMs`, `ttftMs` (첫 바이트까지), `isStreaming`
- `inputTokens`, `outputTokens`, `cachedTokens`, `totalTokens`, `model`
- 파생: RPM, TPM(in/out/total), tokens/sec, P50/P95/P99/AVG, 성공률/에러율
- OpenAI / Anthropic / Gemini / 일반 OpenAI-호환 usage 스키마 자동 파싱 (SSE 포함)
