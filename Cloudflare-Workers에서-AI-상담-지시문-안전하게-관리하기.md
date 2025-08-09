# Cloudflare Workers에서 AI 상담 지시문 안전하게 관리하기

현재 서비스에서는 AI가 일일 심리상태를 체크하는 상담사 역할을 수행해요.  
이때 AI가 일관된 톤과 질문 순서를 유지하려면 **'지시문(프롬프트)'**이 반드시 필요해요.  
이 지시문은 상담 시 사용할 대화 규칙, 질문 순서, 응답 방식 등을 담고 있기 때문에 **코드와 분리해 안전하게 저장**하고,  
실행 시에만 불러와서 AI에게 전달하는 것이 좋아요.

Cloudflare Workers KV를 사용하면 이런 긴 지시문을 안전하게 보관하고, Worker 코드에서 바로 불러올 수 있어요.  
아래 단계대로 하면 처음 설정부터 지시문 업로드, 불러오기까지 한 번에 할 수 있어요.

---

## 1. KV 네임스페이스 만들기

먼저 KV 네임스페이스를 만들어야 해요.  
프로젝트 루트(`wrangler.toml`이 있는 위치)에서 다음 명령을 실행해요.

```bash
wrangler kv namespace create DAILY_PSYCHOLOGY_CHECK_INSTRUCTIONS_KV
```

실행하면 id와 preview_id가 나오는데, 이 값을 다음 단계에서 wrangler.toml에 넣어야 해요.

## 2. wrangler.toml에 KV 바인딩 추가하기

```toml
[[kv_namespaces]]
binding = "DAILY_PSYCHOLOGY_CHECK_INSTRUCTIONS_KV"
id = "<개발용 id>"
preview_id = "<개발용 id>"
```

- binding 값은 Worker 코드에서 사용하는 이름이에요.
- 개발/운영 환경을 나눌 거라면 env.production 블록에 따로 작성하면 돼요.

## 3. 지시문 업로드하기

지시문을 `daily_psychology_check_instructions_kv.md` 파일로 저장했다고 가정할게요.
다음 명령으로 KV에 업로드하면 돼요.

```bash
wrangler kv key put \
  --binding=DAILY_PSYCHOLOGY_CHECK_INSTRUCTIONS_KV \
  daily_psychology_check_instructions_kv \
  --path=./daily_psychology_check_instructions_kv.md \
  --metadata='{"version":"2025-08-09","lang":"ko"}'
```

- `--path` 옵션을 쓰면 파일 내용을 그대로 KV 값으로 저장해요.
- `--metadata` 옵션은 버전이나 언어 정보처럼 부가 데이터 넣을 때 써요.

## 4. Worker에서 불러오기

```typescript
interface Env {
  DAILY_PSYCHOLOGY_CHECK_INSTRUCTIONS_KV: KVNamespace;
}

export default {
  async fetch(req: Request, env: Env) {
    const instruction = await env.DAILY_PSYCHOLOGY_CHECK_INSTRUCTIONS_KV.get(
      "daily_psychology_check_instructions_kv",
      "text"
    );

    return new Response(instruction || "No instruction found", {
      headers: { "content-type": "text/plain; charset=utf-8" }
    });
  }
} satisfies ExportedHandler<Env>;
```

- `"text"`를 지정하면 문자열로 바로 받을 수 있어요.
- JSON 데이터면 `"json"`을 쓰면 돼요.

