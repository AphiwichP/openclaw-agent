# openclaw-agent — Runbook

**Cluster:** `sre-lab-cluster` · Zone: `asia-southeast1-c` · Project: `sre-lab-493007`  
**Namespace:** `ai-platform`  
**Updated:** 2026-05-06

---

## Architecture

```
[User Browser]
      │
      ▼
[OpenClaw :18789]  ──groq plugin──►  [Bifrost :8080]  ──►  [Groq API]
  webchat UI                          AI Gateway              llama-3.3-70b
  port-forward :3333                  allow_direct_keys:false
      │
      ├── DuckDuckGo plugin (web_search tool)
      └── web-readability plugin (web_fetch tool)
```

---

## Prerequisites

```bash
# Connect to cluster
gcloud container clusters get-credentials sre-lab-cluster \
  --zone asia-southeast1-c --project sre-lab-493007

# Verify namespace
kubectl get pods -n ai-platform
```

---

## Task 1 — Deploy Bifrost AI Gateway

### 1.1 สร้าง Groq API Key Secret

```bash
# สร้าง secret สำหรับ Groq API key
kubectl create secret generic bifrost-groq-secret -n ai-platform \
  --from-literal=GROQ_API_KEY=<your-groq-api-key>
```

### 1.2 สร้าง values.yaml สำหรับ Bifrost

```yaml
# bifrost/values.yaml
bifrost:
  client:
    allowDirectKeys: false    # CRITICAL: ต้อง false เสมอ
  providers:
    groq:
      keys:
        - id: groq-primary
          value: "${GROQ_API_KEY}"
          weight: 100
      models:
        - id: llama-3.3-70b-versatile
          concurrency: 5
  server:
    port: 8080
```

### 1.3 Deploy

```bash
helm upgrade --install bifrost bifrost \
  --repo https://maximhq.github.io/bifrost \
  --version 2.1.13 \
  -n ai-platform \
  -f bifrost/values.yaml \
  --set envFrom[0].secretRef.name=bifrost-groq-secret
```

### 1.4 Verify

```bash
kubectl get statefulset -n ai-platform bifrost
# Expected: bifrost   1/1

# Test Groq endpoint via Bifrost
kubectl port-forward -n ai-platform svc/bifrost 8081:8080 &
curl -X POST http://localhost:8081/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model":"groq/llama-3.3-70b-versatile","messages":[{"role":"user","content":"hello"}],"max_tokens":10}'
# Expected: {"choices":[{"message":{"content":"..."}}]}
```

### Known Gotchas

- `allow_direct_keys: true` → Bifrost forwards Bearer token to upstream provider → upstream rejects fake token → 401
- `PUT /api/config` มี bug (`mcp_agent_depth` validation) → ใช้ helm upgrade แทนเสมอ
- Helm chart schema ไม่มี `enableLitellmFallbacks` → ใช้ helm values แทน

---

## Task 2 — Deploy Vald Vector Search

> **Note:** Vald เป็น task แยกต่างหาก ดู `~/lodash-work/vald-vector-search/` สำหรับ full runbook

### Quick Reference

```bash
# Vald gRPC endpoint (in-cluster)
# Host: vald-lb-gateway.ai-platform.svc.cluster.local:8081

# Port-forward ต้องไปที่ pod ไม่ใช่ svc (Headless Service)
VALD_POD=$(kubectl get pod -n ai-platform -l app=vald-lb-gateway -o jsonpath='{.items[0].metadata.name}')
kubectl port-forward -n ai-platform pod/$VALD_POD 8082:8081

# Dimension: 1536 (OpenAI text-embedding-3-small)
# Distance: cosine
```

### Critical Rules

- StorageClass **ต้องเป็น `standard-rwo`** (ไม่ใช่ `standard` legacy)
- StatefulSet `volumeClaimTemplates` เปลี่ยนหลัง create ไม่ได้ → uninstall + reinstall เท่านั้น
- CPU request ต่ำ (100m), limit สูง (1000m) เพราะ cluster resource จำกัด

---

## Task 3 — Deploy OpenClaw Agent

### 3.1 เตรียม Models Config

สร้าง `models.json` สำหรับ OpenClaw:

```json
{
  "providers": {
    "bifrost": {
      "baseUrl": "http://bifrost.ai-platform.svc.cluster.local:8080/v1",
      "apiKey": "bifrost",
      "api": "openai-completions",
      "models": [
        {
          "id": "groq/llama-3.3-70b-versatile",
          "name": "Llama 3.3 70B (via Bifrost)",
          "input": ["text"],
          "contextWindow": 128000,
          "maxTokens": 8192,
          "reasoning": false,
          "api": "openai-completions",
          "cost": {"input": 0, "output": 0, "cacheRead": 0, "cacheWrite": 0}
        }
      ]
    }
  }
}
```

> **Double-prefix hack:** Model ID ต้องเป็น `groq/llama-3.3-70b-versatile` (ไม่ใช่ `groq/groq/...`)  
> เพราะ OpenClaw's groq plugin strip `groq/` prefix หนึ่งชั้น — ใน models.json ให้ใส่ตามที่ Bifrost ต้องการ

### 3.2 สร้าง values.yaml สำหรับ OpenClaw

```yaml
# openclaw/values.yaml
config:
  openclaw:
    skills:
      load:
        extraDirs:
          - "~/skills"
    plugins:
      entries:
        duckduckgo:
          enabled: true
        web-readability:
          enabled: true
    models:
      providers:
        openai:
          baseUrl: "http://bifrost.ai-platform.svc.cluster.local:8080/v1"
          apiKey: "bifrost"
  gateway:
    args: "--verbose"
  secrets:
    - name: OPENAI_API_KEY
      value: "bifrost"

resources:
  requests:
    cpu: 100m
    memory: 2Gi
  limits:
    cpu: 2000m     # ต้อง 2000m+ เพราะ native binary ใช้ CPU มาก
    memory: 4Gi
```

### 3.3 Deploy

```bash
helm upgrade --install openclaw oci://registry.gitlab.com/xrow-public/helm-openclaw/openclaw \
  --version 1.17.2 \
  -n ai-platform \
  -f openclaw/values.yaml
```

### 3.4 Push models.json ไปที่ PVC

OpenClaw startup script merge ConfigMap + PVC (PVC ชนะ):

```bash
OPENCLAW_POD=$(kubectl get pod -n ai-platform \
  -l app.kubernetes.io/name=openclaw \
  -o jsonpath='{.items[0].metadata.name}')

# Write models.json ไปที่ PVC (ทำหลัง pod start)
kubectl exec -n ai-platform $OPENCLAW_POD -c openclaw -- \
  sh -c "cat > /opt/app-root/src/.openclaw/agents/main/agent/models.json" << 'EOF'
{"providers":{"bifrost":{"baseUrl":"http://bifrost.ai-platform.svc.cluster.local:8080/v1","apiKey":"bifrost","api":"openai-completions","models":[{"id":"groq/llama-3.3-70b-versatile","name":"Llama 3.3 70B (via Bifrost)","input":["text"],"contextWindow":128000,"maxTokens":8192,"reasoning":false,"api":"openai-completions","cost":{"input":0,"output":0,"cacheRead":0,"cacheWrite":0}}]}}}
EOF
```

> **Warning:** `openclaw doctor --fix` จะ restore จาก last-good backup ถ้า config ผิด schema  
> ต้องแก้ schema ให้ถูกก่อน — array ของ models, มีทั้ง `id` และ `name`, `input` เป็น array of string

### 3.5 ดึง Login Token

```bash
# Token สำหรับ login OpenClaw UI
kubectl get secret openclaw-token -n ai-platform \
  -o jsonpath='{.data.token}' | base64 -d
```

---

## Daily Operations

### เปิด Port-forward

```bash
# OpenClaw UI
kubectl port-forward -n ai-platform svc/openclaw 3333:18789 &

# Bifrost dashboard + API
kubectl port-forward -n ai-platform svc/bifrost 8081:8080 &
```

### ดู Logs

```bash
# OpenClaw logs (สำหรับ debug)
OPENCLAW_POD=$(kubectl get pod -n ai-platform -l app.kubernetes.io/name=openclaw -o jsonpath='{.items[0].metadata.name}')
kubectl logs -n ai-platform $OPENCLAW_POD -c openclaw -f

# Filter สำหรับ tool call debug
kubectl logs -n ai-platform $OPENCLAW_POD -c openclaw | \
  grep -E "(tool|web_search|web_fetch|function|embedded run)"

# Bifrost logs
kubectl logs -n ai-platform bifrost-0 -f
```

### Helm Upgrade

```bash
# Upgrade Bifrost (ใช้สำหรับ config change)
helm upgrade bifrost bifrost \
  --repo https://maximhq.github.io/bifrost \
  -n ai-platform \
  -f bifrost/values.yaml

# Upgrade OpenClaw
helm upgrade openclaw oci://registry.gitlab.com/xrow-public/helm-openclaw/openclaw \
  --version 1.17.2 \
  -n ai-platform \
  -f openclaw/values.yaml

# ดู revision history
helm history openclaw -n ai-platform
helm history bifrost -n ai-platform
```

### Restart Pod

```bash
kubectl rollout restart deployment/openclaw -n ai-platform
kubectl rollout status deployment/openclaw -n ai-platform --timeout=180s
```

---

## Debug Runbook

### ปัญหา: Pod ไม่ start / crash loop

```bash
kubectl describe pod -n ai-platform $OPENCLAW_POD
kubectl logs -n ai-platform $OPENCLAW_POD -c openclaw --previous
```

สาเหตุที่พบบ่อย:
- `models.json` schema ผิด → ดู error จาก logs แล้วแก้ตาม
- PVC ไม่มีพื้นที่ → `kubectl get pvc -n ai-platform`

### ปัญหา: Chat ตอบไม่ได้ (504 / timeout)

```bash
# ดู event loop delay
kubectl logs -n ai-platform $OPENCLAW_POD -c openclaw | grep -E "eventLoopDelay|cpuCoreRatio"

# ถ้า eventLoopDelayP99 > 10s → pod ใช้ CPU เกินไป → restart
kubectl rollout restart deployment/openclaw -n ai-platform
```

### ปัญหา: HTTP 401 จาก Groq

```bash
# ตรวจสอบ allow_direct_keys ใน Bifrost config
kubectl exec -n ai-platform bifrost-0 -- cat /app/data/config.json | grep direct_keys

# ต้องเป็น false
helm upgrade bifrost bifrost --repo https://maximhq.github.io/bifrost \
  -n ai-platform -f bifrost/values.yaml
```

### ปัญหา: Tool calls ไม่ execute (web_search แสดงเป็น text)

**Status (2026-05-06): Known issue, under investigation**

Root cause: Groq's llama-3.3-70b-versatile generate invalid JSON args สำหรับ `web_search` tool  
→ Groq ส่ง `400 tool_use_failed` → OpenClaw fallback ไป PI harness text mode  
→ PI harness text ไม่ execute → เก็บใน session history → model เรียน pattern ผิด → วนซ้ำ

**วิธีแก้ชั่วคราว (ลดผลกระทบ):**

```bash
# 1. เริ่ม New Chat session ใน UI (ไม่ใช่ session เก่าที่มี corrupted history)
# ไปที่ http://localhost:3333 → New Chat

# 2. ถ้ายังไม่หาย ให้ reset session history
OPENCLAW_POD=$(kubectl get pod -n ai-platform -l app.kubernetes.io/name=openclaw -o jsonpath='{.items[0].metadata.name}')

# Backup sessions.json ก่อน
kubectl cp -n ai-platform $OPENCLAW_POD:/opt/app-root/src/.openclaw/agents/main/sessions/sessions.json /tmp/sessions.json.backup

# ลบ session หลัก (สร้างใหม่อัตโนมัติ)
# WARNING: ประวัติการสนทนาจะหายหมด
kubectl exec -n ai-platform $OPENCLAW_POD -c openclaw -- \
  rm /opt/app-root/src/.openclaw/agents/main/sessions/sessions.json
kubectl rollout restart deployment/openclaw -n ai-platform
```

**วิธีแก้ระยะยาว (TODO):**

- ลอง model อื่น เช่น `groq/meta-llama/llama-4-scout-17b-16e-instruct` ที่ tool calling ดีกว่า
- หรือ `groq/qwen/qwen3-32b` ที่ handle tool schemas ได้ดีกว่า
- เพิ่ม `search_engine` parameter ใน web_search tool schema (ต้องแก้ OpenClaw config)

### ปัญหา: WebSocket timeout ใน CLI

```bash
# ใช้ embedded mode แทน (bypass gateway WebSocket)
SESSION_ID=$(kubectl exec -n ai-platform $OPENCLAW_POD -c openclaw -- \
  python3 -c "import json; d=json.load(open('/opt/app-root/src/.openclaw/agents/main/sessions/sessions.json')); print(list(d.values())[0]['sessionId'])")

openclaw agent --local --session-id $SESSION_ID -m "your message" --timeout 180
```

---

## Test Checklist (Step 3.4)

### Test A — Basic Chat

```
1. เปิด http://localhost:3333 → login ด้วย token
2. ส่ง: "สวัสดี แนะนำตัวเองหน่อย"
3. Pass: ตอบได้ ไม่มี error ใน logs
```

### Test B — Web Search

```
1. ส่ง: "ช่วย search หาข้อมูลเกี่ยวกับ Kubernetes 1.31 ให้หน่อย"
2. Pass: ได้ผลลัพธ์การ search จริงๆ (ไม่ใช่ <function>web_search...</function> text)
3. ถ้า fail: ดู logs ว่า tool execute หรือไม่
```

### Test C — Web Fetch

```
1. ส่ง URL ให้ summarize: "ช่วยสรุปเนื้อหาจาก https://kubernetes.io/docs/concepts/overview/"
2. Pass: ได้ summary จริงๆ
```

### Verify via Bifrost Dashboard

```bash
# ดู request logs ใน Bifrost
curl -s http://localhost:8081/api/logs | python3 -c "
import json, sys
data = json.load(sys.stdin)
for log in data['logs'][:5]:
    print('ts:', log['timestamp'][:19])
    print('model:', log['model'])
    print('status:', log['status'])
    print('tools:', len(log.get('tools', [])), 'tools sent')
    print()
"
```

---

## Resource Limits (Cluster)

Cluster มี 2 nodes, 4 vCPU total, 16GB RAM — resource จำกัดมาก

| Service | CPU Request | CPU Limit | Memory Request | Memory Limit |
|---------|------------|-----------|----------------|--------------|
| openclaw | 100m | 2000m | 2Gi | 4Gi |
| bifrost | 100m | 1000m | 512Mi | 2Gi |
| vald agents | 100m | 1000m | 1Gi | 2Gi |

**Rule:** CPU request ต่ำ (100m), limit สูง — ให้ kubernetes scheduler จัด allocate

---

## Key Files

| Path | Purpose |
|------|---------|
| `~/lodash-work/openclaw-agent/CLAUDE.md` | Cluster context + rules |
| `~/work/openclaw/values.yaml` | Helm values หลัก |
| `~/work/bifrost/values.yaml` | Bifrost Helm values |
| `~/work/solution.md` | Detailed problem/solution log |
| `~/work/README.md` | Sprint status overview |
| `~/lodash-work/vald-vector-search/solution.md` | Vald lessons learned |

---

## Helm Chart References

| Service | Chart | Version | Repo |
|---------|-------|---------|------|
| Bifrost | bifrost | 2.1.13 | https://maximhq.github.io/bifrost |
| OpenClaw | openclaw | 1.17.2 | oci://registry.gitlab.com/xrow-public/helm-openclaw/openclaw |
| Vald | vald | 1.7.17 | https://vald-helm-chart.vald.vdaas.org |
