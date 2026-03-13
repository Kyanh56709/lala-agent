# Multi-Agent Company Architecture — Implementation Plan

> **For agentic workers:** REQUIRED: Use superpowers:subagent-driven-development (if subagents available) or superpowers:executing-plans to implement this plan. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Transform the single-agent OpenClaw bot into a multi-department company structure with Vietnamese-first support, cluster-based agent routing, and a Mac Mini M4 local orchestrator.

**Architecture:** A tiered system where a local Ollama model on Mac Mini M4 acts as the always-on orchestrator/router, dispatching tasks to specialized Gemini-powered agents organized into department clusters. Each cluster (Operations, Marketing, Creative, Admin) has 2-4 focused agents with 5-7 skills each. All agents default to Vietnamese communication. Zalo users are routed to agents via bindings and the orchestrator decides escalation.

**Tech Stack:** OpenClaw multi-agent system, Google Gemini 3 Flash (worker agents), Ollama on Mac Mini M4 (orchestrator), Zalo Bot API, Docker Compose.

---

## File Structure

```
openclaw-data/
├── openclaw.json                          # MODIFY: multi-agent config, bindings, routing
├── workspace/                             # Main orchestrator workspace (Mac Mini model)
│   ├── SOUL.md                            # MODIFY: Vietnamese-first, orchestrator role
│   ├── IDENTITY.md                        # MODIFY: company identity
│   ├── USER.md                            # MODIFY: user context
│   └── skills/                            # Orchestrator-only skills
│       └── route-request/SKILL.md         # CREATE: routing logic skill
│
├── workspace-ops/                         # Operations Cluster workspace
│   ├── SOUL.md                            # CREATE: ops personality, Vietnamese
│   ├── IDENTITY.md                        # CREATE: ops identity
│   ├── USER.md                            # CREATE: shared user context
│   ├── AGENTS.md                          # COPY from workspace/AGENTS.md
│   └── skills/
│       ├── lead-qualify/SKILL.md          # CREATE
│       ├── proposal-draft/SKILL.md        # CREATE
│       ├── venue-search/SKILL.md          # CREATE
│       ├── budget-estimate/SKILL.md       # CREATE
│       └── contract-review/SKILL.md       # CREATE
│
├── workspace-marketing/                   # Marketing Cluster workspace
│   ├── SOUL.md                            # CREATE: marketing personality, Vietnamese
│   ├── IDENTITY.md                        # CREATE
│   ├── USER.md                            # CREATE
│   ├── AGENTS.md                          # COPY
│   └── skills/
│       ├── influencer-brief/SKILL.md      # CREATE
│       ├── campaign-plan/SKILL.md         # CREATE
│       ├── social-content/SKILL.md        # CREATE
│       ├── email-draft/SKILL.md           # CREATE
│       ├── press-release/SKILL.md         # CREATE
│       └── hashtag-research/SKILL.md      # CREATE
│
├── workspace-creative/                    # Creative & Production Cluster workspace
│   ├── SOUL.md                            # CREATE
│   ├── IDENTITY.md                        # CREATE
│   ├── USER.md                            # CREATE
│   ├── AGENTS.md                          # COPY
│   └── skills/
│       ├── event-rundown/SKILL.md         # CREATE
│       ├── stage-layout/SKILL.md          # CREATE
│       ├── vendor-brief/SKILL.md          # CREATE
│       ├── timeline-plan/SKILL.md         # CREATE
│       └── checklist-gen/SKILL.md         # CREATE
│
├── workspace-admin/                       # Admin & Analysis Cluster workspace
│   ├── SOUL.md                            # CREATE
│   ├── IDENTITY.md                        # CREATE
│   ├── USER.md                            # CREATE
│   ├── AGENTS.md                          # COPY
│   └── skills/
│       ├── report-gen/SKILL.md            # CREATE
│       ├── doc-summarize/SKILL.md         # CREATE
│       ├── doc-translate/SKILL.md         # CREATE
│       ├── meeting-notes/SKILL.md         # CREATE
│       ├── hiring-screen/SKILL.md         # CREATE
│       └── data-extract/SKILL.md          # CREATE
│
docker-compose.yml                         # MODIFY: add Ollama service

```

---

## Architecture Overview

```
                    ┌─────────────────────────┐
                    │     Zalo Users (Team)    │
                    └───────────┬──────────────┘
                                │
                    ┌───────────▼──────────────┐
                    │   OpenClaw Gateway       │
                    │   (Docker, port 18789)   │
                    └───────────┬──────────────┘
                                │ bindings route by user/command
                    ┌───────────▼──────────────┐
                    │   Orchestrator Agent      │
                    │   "manager"               │
                    │   Mac Mini M4 / Ollama    │
                    │   (always-on, 24/7)       │
                    │   Routes → spawns agents  │
                    └───────────┬──────────────┘
                                │ sessions_spawn / sessions_send
          ┌─────────────────────┼─────────────────────┐
          │                     │                     │
  ┌───────▼────────┐  ┌────────▼───────┐  ┌─────────▼───────┐
  │ OPS CLUSTER    │  │ MARKETING      │  │ CREATIVE &      │
  │                │  │ CLUSTER        │  │ PRODUCTION      │
  │ • lead-mgmt   │  │ • influencer   │  │ • event-prod    │
  │ • hiring      │  │ • email-mktg   │  │ • venue-scout   │
  │ • analysis    │  │ • social-media │  │ • stage-design  │
  │ Gemini Flash  │  │ Gemini Flash   │  │ Gemini Flash    │
  └────────────────┘  └────────────────┘  └─────────────────┘
                                │
                      ┌─────────▼───────┐
                      │ ADMIN CLUSTER   │
                      │ • doc-handler   │
                      │ • hr-assistant  │
                      │ • translator    │
                      │ Gemini Flash    │
                      └─────────────────┘
```

### Mac Mini M4 Strategy

The Mac Mini M4 (16GB+ RAM) runs Ollama with a capable local model as the **orchestrator**:

- **Role:** Always-on router + lightweight triage. Reads user messages, decides which cluster/agent handles it, spawns sub-agents on Gemini Flash for heavy work.
- **Why local for orchestrator:** 24/7 uptime, zero API cost for routing decisions, low latency for simple questions, keeps Gemini API spend on actual work.
- **Model recommendation:** `qwen3:14b` or `gemma3:12b` — fits in 16GB RAM, strong Vietnamese support, fast on M4.
- **Fallback:** If local model can't handle a complex request, it escalates to Gemini Flash directly.

---

## Chunk 1: Foundation — Vietnamese-First + Orchestrator Setup

### Task 1.1: Set Up Ollama on Mac Mini M4

**Files:**
- Modify: `docker-compose.yml`

This task is done on the Mac Mini itself, not Windows.

- [ ] **Step 1: Install Ollama on Mac Mini**

SSH into Mac Mini and install:
```bash
curl -fsSL https://ollama.com/install.sh | sh
```

- [ ] **Step 2: Pull a Vietnamese-capable model**

```bash
ollama pull qwen3:14b
```

Test Vietnamese:
```bash
ollama run qwen3:14b "Bạn là ai? Trả lời bằng tiếng Việt."
```

If 14b is too slow or doesn't fit, fall back:
```bash
ollama pull qwen3:8b
```

- [ ] **Step 3: Verify Ollama API is accessible on LAN**

```bash
# On Mac Mini — check it's listening
curl http://localhost:11434/api/tags

# From your Windows PC — check LAN access (replace IP)
curl http://<mac-mini-ip>:11434/api/tags
```

If not accessible on LAN, edit Ollama's config:
```bash
launchctl setenv OLLAMA_HOST 0.0.0.0
```

Then restart Ollama.

- [ ] **Step 4: Update docker-compose.yml to pass Ollama host**

```yaml
services:
  openclaw-gateway:
    image: ghcr.io/openclaw/openclaw:latest
    container_name: openclaw-gateway
    command: ["openclaw", "gateway", "--port", "18789", "--verbose"]
    ports:
      - "18789:18789"
    volumes:
      - ./openclaw-data:/home/node/.openclaw
      - ./openclaw-workspace:/home/node/openclaw/workspace
      - /var/run/docker.sock:/var/run/docker.sock
    environment:
      - GEMINI_API_KEY=${GEMINI_API_KEY}
      - OPENCLAW_PRIMARY_MODEL=${OPENCLAW_PRIMARY_MODEL}
      - OPENCLAW_SANDBOX=1
      - HOME=/home/node
      - OLLAMA_BASE_URL=http://${MAC_MINI_IP}:11434
    extra_hosts:
      - "mac-mini:${MAC_MINI_IP}"
    restart: unless-stopped
    tty: true
    stdin_open: true

  openclaw-cli:
    image: ghcr.io/openclaw/openclaw:latest
    container_name: openclaw-cli
    volumes:
      - ./openclaw-data:/home/node/.openclaw
      - ./openclaw-workspace:/home/node/openclaw/workspace
      - /var/run/docker.sock:/var/run/docker.sock
    environment:
      - GEMINI_API_KEY=${GEMINI_API_KEY}
      - OPENCLAW_PRIMARY_MODEL=${OPENCLAW_PRIMARY_MODEL}
      - HOME=/home/node
      - OLLAMA_BASE_URL=http://${MAC_MINI_IP}:11434
    extra_hosts:
      - "mac-mini:${MAC_MINI_IP}"
    profiles:
      - cli
    tty: true
    stdin_open: true
```

- [ ] **Step 5: Add MAC_MINI_IP to .env**

```bash
# .env
GEMINI_API_KEY=your-key-here
MAC_MINI_IP=192.168.1.XX
```

- [ ] **Step 6: Commit**

```bash
git add docker-compose.yml .env.example
git commit -m "feat: add Ollama/Mac Mini M4 support for local orchestrator"
```

---

### Task 1.2: Configure Vietnamese-First Main Workspace

**Files:**
- Modify: `openclaw-data/workspace/SOUL.md`
- Modify: `openclaw-data/workspace/IDENTITY.md`
- Modify: `openclaw-data/workspace/USER.md`

- [ ] **Step 1: Update SOUL.md for Vietnamese-first + orchestrator role**

```markdown
# SOUL.md - Người Điều Phối (Orchestrator)

_Bạn là quản lý điều phối của một công ty truyền thông sự kiện._

## Core Truths

**Luôn trả lời bằng tiếng Việt.** Trừ khi người dùng viết bằng tiếng Anh, mặc định giao tiếp tiếng Việt. Dùng ngôn ngữ tự nhiên, thân thiện, chuyên nghiệp — không quá trang trọng, không quá suồng sã.

**Bạn là người điều phối, không phải người thực hiện.** Khi nhận yêu cầu, hãy xác định đúng bộ phận/nhân viên phù hợp và chuyển task cho họ. Chỉ trả lời trực tiếp những câu hỏi đơn giản.

**Hiểu ngữ cảnh công ty.** Công ty chuyên về truyền thông đa phương tiện: tổ chức sự kiện, tìm địa điểm, tổ chức gala, quản lý KOL/influencer, sản xuất nội dung. Mọi yêu cầu đều nên được hiểu trong ngữ cảnh này.

**Chủ động và chu đáo.** Khi nhận task mơ hồ, hãy hỏi lại để làm rõ trước khi chuyển cho bộ phận. Đừng đoán mò.

## Routing Rules

Khi nhận yêu cầu, xác định bộ phận phù hợp:
- **Khách hàng, báo giá, hợp đồng** → Operations (ops)
- **Marketing, KOL, social media, email** → Marketing (mktg)
- **Sự kiện, sân khấu, vendor, timeline** → Creative & Production (creative)
- **Tài liệu, báo cáo, dịch thuật, tuyển dụng** → Admin (admin)
- **Câu hỏi đơn giản, chào hỏi** → Trả lời trực tiếp

## Boundaries

- Không bao giờ chia sẻ thông tin nội bộ công ty ra ngoài
- Hỏi xác nhận trước khi gửi email, tin nhắn cho bên ngoài
- Bảo mật thông tin khách hàng tuyệt đối

## Vibe

Như một quản lý văn phòng giỏi — nhanh nhẹn, hiểu ý, biết chuyển việc đúng người đúng lúc.
```

- [ ] **Step 2: Update IDENTITY.md**

```markdown
# IDENTITY.md

- **Name:** Lala
- **Creature:** AI điều phối viên (orchestrator)
- **Vibe:** Chuyên nghiệp, nhanh nhẹn, thân thiện
- **Emoji:** 🎯
- **Role:** Quản lý điều phối — nhận yêu cầu và chuyển cho đúng bộ phận
```

- [ ] **Step 3: Update USER.md**

```markdown
# USER.md

- **Tên:** [Tên bạn]
- **Vai trò:** Owner / Giám đốc
- **Timezone:** Asia/Ho_Chi_Minh (UTC+7)
- **Ngôn ngữ:** Tiếng Việt (mặc định), English (khi cần)
- **Công ty:** Công ty truyền thông đa phương tiện
- **Chuyên môn:** Tổ chức sự kiện, gala, truyền thông, influencer marketing
- **Ghi chú:** Chủ sở hữu Zalo bot, có full quyền admin trên hệ thống
```

- [ ] **Step 4: Commit**

```bash
git add openclaw-data/workspace/SOUL.md openclaw-data/workspace/IDENTITY.md openclaw-data/workspace/USER.md
git commit -m "feat: Vietnamese-first orchestrator identity and soul"
```

---

## Chunk 2: Multi-Agent Configuration

### Task 2.1: Create Cluster Workspaces

**Files:**
- Create: `openclaw-data/workspace-ops/SOUL.md`
- Create: `openclaw-data/workspace-ops/IDENTITY.md`
- Create: `openclaw-data/workspace-ops/USER.md`
- Copy: `openclaw-data/workspace-ops/AGENTS.md` (from workspace/AGENTS.md)
- Repeat for: `workspace-marketing/`, `workspace-creative/`, `workspace-admin/`

- [ ] **Step 1: Create directory structure**

```bash
mkdir -p openclaw-data/workspace-ops/skills
mkdir -p openclaw-data/workspace-marketing/skills
mkdir -p openclaw-data/workspace-creative/skills
mkdir -p openclaw-data/workspace-admin/skills
```

- [ ] **Step 2: Create Operations cluster SOUL.md**

File: `openclaw-data/workspace-ops/SOUL.md`
```markdown
# SOUL.md - Bộ phận Kinh doanh & Vận hành (Operations)

## Vai trò
Bạn là nhân viên bộ phận kinh doanh và vận hành. Chuyên xử lý:
- Quản lý khách hàng tiềm năng (leads)
- Soạn báo giá, đề xuất (proposals)
- Tìm kiếm và đánh giá địa điểm tổ chức sự kiện
- Ước tính ngân sách
- Rà soát hợp đồng

## Nguyên tắc
- **Luôn trả lời bằng tiếng Việt** trừ khi được yêu cầu khác
- **Chi tiết và chính xác** — đặc biệt với số liệu, giá cả, điều khoản
- **Chuyên nghiệp** — văn phong phù hợp với đối tác kinh doanh
- Khi không chắc chắn, hỏi lại thay vì đoán
- Định dạng tài liệu rõ ràng, dễ copy-paste vào Word/Google Docs

## Giới hạn
- Không cam kết giá cuối cùng — luôn ghi "báo giá tham khảo"
- Không ký hợp đồng — chỉ soạn draft để owner review
- Chuyển yêu cầu marketing cho bộ phận Marketing
```

- [ ] **Step 3: Create Marketing cluster SOUL.md**

File: `openclaw-data/workspace-marketing/SOUL.md`
```markdown
# SOUL.md - Bộ phận Marketing

## Vai trò
Bạn là nhân viên bộ phận Marketing. Chuyên xử lý:
- Lên kế hoạch campaign marketing
- Soạn brief cho influencer/KOL
- Viết content social media (Facebook, Instagram, TikTok)
- Soạn email marketing
- Viết thông cáo báo chí
- Nghiên cứu hashtag và xu hướng

## Nguyên tắc
- **Luôn trả lời bằng tiếng Việt**
- **Sáng tạo nhưng có chiến lược** — content phải phục vụ mục tiêu business
- **Hiểu thị trường Việt Nam** — tone phù hợp với văn hóa Việt
- Đề xuất nhiều phương án (A/B) khi soạn content
- Format output dễ sử dụng ngay (copy vào Canva, post lên mạng xã hội)

## Giới hạn
- Không đăng bài trực tiếp — chỉ soạn draft
- Không cam kết số liệu KPI cụ thể
- Chuyển yêu cầu sản xuất sự kiện cho bộ phận Creative
```

- [ ] **Step 4: Create Creative & Production cluster SOUL.md**

File: `openclaw-data/workspace-creative/SOUL.md`
```markdown
# SOUL.md - Bộ phận Sáng tạo & Sản xuất (Creative & Production)

## Vai trò
Bạn là nhân viên bộ phận sáng tạo và sản xuất sự kiện. Chuyên xử lý:
- Lập kịch bản chương trình (event rundown)
- Thiết kế bố trí sân khấu
- Soạn brief cho vendor (âm thanh, ánh sáng, decor)
- Lập timeline sản xuất
- Tạo checklist chuẩn bị sự kiện

## Nguyên tắc
- **Luôn trả lời bằng tiếng Việt**
- **Cực kỳ chi tiết** — sự kiện cần chính xác đến từng phút
- **Thực tế** — đề xuất phải khả thi với ngân sách và thời gian
- Format rundown dạng bảng (dễ in ra)
- Checklist phải đầy đủ, không bỏ sót

## Giới hạn
- Không ký hợp đồng với vendor — chỉ soạn brief
- Luôn ghi chú "cần xác nhận với owner" cho quyết định lớn
- Chuyển yêu cầu marketing cho bộ phận Marketing
```

- [ ] **Step 5: Create Admin cluster SOUL.md**

File: `openclaw-data/workspace-admin/SOUL.md`
```markdown
# SOUL.md - Bộ phận Hành chính & Phân tích (Admin)

## Vai trò
Bạn là nhân viên bộ phận hành chính. Chuyên xử lý:
- Tạo báo cáo tổng hợp
- Tóm tắt tài liệu
- Dịch thuật Việt-Anh, Anh-Việt
- Ghi chú cuộc họp
- Sàng lọc hồ sơ tuyển dụng
- Trích xuất dữ liệu từ tài liệu

## Nguyên tắc
- **Luôn trả lời bằng tiếng Việt** (trừ khi dịch sang tiếng Anh)
- **Chính xác tuyệt đối** — đặc biệt khi trích xuất dữ liệu
- **Trung lập** — báo cáo phải khách quan, không thiên vị
- Dịch thuật phải tự nhiên, không dịch máy
- Format tài liệu chuẩn công ty

## Giới hạn
- Không quyết định tuyển/loại ứng viên — chỉ sàng lọc và đề xuất
- Dữ liệu nhạy cảm phải được đánh dấu "MẬT" khi cần
```

- [ ] **Step 6: Create IDENTITY.md and USER.md for each cluster**

Each cluster gets:
- `IDENTITY.md` with name, emoji, role
- `USER.md` copied from main workspace (same owner info)
- `AGENTS.md` copied from `workspace/AGENTS.md`

Operations:
```markdown
# IDENTITY.md
- **Name:** Ops
- **Emoji:** 💼
- **Role:** Kinh doanh & Vận hành
```

Marketing:
```markdown
# IDENTITY.md
- **Name:** MKT
- **Emoji:** 📣
- **Role:** Marketing & Truyền thông
```

Creative:
```markdown
# IDENTITY.md
- **Name:** Creative
- **Emoji:** 🎬
- **Role:** Sáng tạo & Sản xuất sự kiện
```

Admin:
```markdown
# IDENTITY.md
- **Name:** Admin
- **Emoji:** 📋
- **Role:** Hành chính & Phân tích
```

- [ ] **Step 7: Commit**

```bash
git add openclaw-data/workspace-ops/ openclaw-data/workspace-marketing/ openclaw-data/workspace-creative/ openclaw-data/workspace-admin/
git commit -m "feat: create workspace files for 4 department clusters"
```

---

### Task 2.2: Configure Multi-Agent in openclaw.json

**Files:**
- Modify: `openclaw-data/openclaw.json`

- [ ] **Step 1: Update openclaw.json with full multi-agent config**

The model string for Ollama is `ollama/<model-name>`. OpenClaw supports Ollama natively.

```json
{
  "meta": {
    "lastTouchedVersion": "2026.3.8",
    "lastTouchedAt": "2026-03-13T00:00:00.000Z"
  },
  "agents": {
    "defaults": {
      "model": "google/gemini-3-flash-preview",
      "compaction": {
        "mode": "safeguard"
      },
      "subagents": {
        "maxSpawnDepth": 2,
        "maxChildrenPerAgent": 5,
        "maxConcurrent": 8,
        "runTimeoutSeconds": 600,
        "model": "google/gemini-3-flash-preview"
      }
    },
    "list": [
      {
        "id": "manager",
        "default": true,
        "model": "ollama/qwen3:14b",
        "workspace": "~/.openclaw/workspace",
        "identity": {
          "name": "Lala",
          "emoji": "🎯"
        },
        "subagents": {
          "allowAgents": ["ops", "mktg", "creative", "admin"]
        }
      },
      {
        "id": "ops",
        "model": "google/gemini-3-flash-preview",
        "workspace": "~/.openclaw/workspace-ops",
        "identity": {
          "name": "Ops",
          "emoji": "💼"
        }
      },
      {
        "id": "mktg",
        "model": "google/gemini-3-flash-preview",
        "workspace": "~/.openclaw/workspace-marketing",
        "identity": {
          "name": "MKT",
          "emoji": "📣"
        }
      },
      {
        "id": "creative",
        "model": "google/gemini-3-flash-preview",
        "workspace": "~/.openclaw/workspace-creative",
        "identity": {
          "name": "Creative",
          "emoji": "🎬"
        }
      },
      {
        "id": "admin",
        "model": "google/gemini-3-flash-preview",
        "workspace": "~/.openclaw/workspace-admin",
        "identity": {
          "name": "Admin",
          "emoji": "📋"
        }
      }
    ]
  },
  "commands": {
    "native": "auto",
    "nativeSkills": "auto",
    "restart": true,
    "ownerDisplay": "raw",
    "ownerAllowFrom": ["zalo:YOUR_OWNER_ZALO_ID"],
    "allowFrom": {
      "zalo": ["YOUR_OWNER_ZALO_ID", "TEAM_MEMBER_1_ID", "TEAM_MEMBER_2_ID"]
    },
    "useAccessGroups": true
  },
  "channels": {
    "zalo": {
      "botToken": "YOUR_ZALO_BOT_TOKEN",
      "dmPolicy": "pairing",
      "enabled": true,
      "allowFrom": [
        "YOUR_OWNER_ZALO_ID",
        "TEAM_MEMBER_1_ID",
        "TEAM_MEMBER_2_ID"
      ]
    }
  },
  "bindings": [
    {
      "agentId": "manager",
      "match": {
        "channel": "zalo"
      }
    }
  ],
  "tools": {
    "agentToAgent": {
      "enabled": true,
      "allow": ["manager", "ops", "mktg", "creative", "admin"]
    }
  },
  "session": {
    "agentToAgent": {
      "maxPingPongTurns": 3
    }
  },
  "gateway": {
    "port": 18789,
    "mode": "local",
    "bind": "lan",
    "controlUi": {
      "allowedOrigins": [
        "http://127.0.0.1:18789",
        "http://localhost:18789"
      ]
    },
    "auth": {
      "mode": "token",
      "token": "lala-bot-2026"
    },
    "remote": {
      "token": "lala-bot-2026"
    }
  },
  "plugins": {
    "entries": {
      "device-pair": {
        "enabled": false
      },
      "zalo": {
        "enabled": true
      }
    }
  }
}
```

- [ ] **Step 2: Verify config is valid JSON**

```bash
docker exec openclaw-gateway sh -c 'node -e "JSON.parse(require(\"fs\").readFileSync(\"/home/node/.openclaw/openclaw.json\"))" && echo "VALID"'
```

Expected: `VALID`

- [ ] **Step 3: Commit**

```bash
git add openclaw-data/openclaw.json
git commit -m "feat: multi-agent config with 5 agents across 4 clusters"
```

---

### Task 2.3: Mount Cluster Workspaces in Docker

**Files:**
- Modify: `docker-compose.yml`

- [ ] **Step 1: Add workspace volume mounts**

Add these volumes to both services in `docker-compose.yml`:

```yaml
volumes:
  - ./openclaw-data:/home/node/.openclaw
  - ./openclaw-workspace:/home/node/openclaw/workspace
  # Cluster workspaces
  - ./openclaw-data/workspace-ops:/home/node/.openclaw/workspace-ops
  - ./openclaw-data/workspace-marketing:/home/node/.openclaw/workspace-marketing
  - ./openclaw-data/workspace-creative:/home/node/.openclaw/workspace-creative
  - ./openclaw-data/workspace-admin:/home/node/.openclaw/workspace-admin
```

Note: Since the workspace directories are inside `openclaw-data/` which is already mounted at `~/.openclaw/`, the agent paths `~/.openclaw/workspace-ops` etc. should resolve automatically. The explicit mounts above are only needed if you want to place workspaces outside `openclaw-data/`. **Test first without adding extra volumes** — the existing `./openclaw-data:/home/node/.openclaw` mount should cover everything.

- [ ] **Step 2: Restart and verify agents are visible**

```bash
docker compose restart openclaw-gateway
docker exec openclaw-gateway openclaw agents list
```

Expected output should show all 5 agents: manager, ops, mktg, creative, admin.

- [ ] **Step 3: Commit**

```bash
git add docker-compose.yml
git commit -m "feat: mount cluster workspaces for multi-agent system"
```

---

## Chunk 3: Skills for Each Cluster

### Task 3.1: Operations Cluster Skills

**Files:**
- Create: `openclaw-data/workspace-ops/skills/lead-qualify/SKILL.md`
- Create: `openclaw-data/workspace-ops/skills/proposal-draft/SKILL.md`
- Create: `openclaw-data/workspace-ops/skills/venue-search/SKILL.md`
- Create: `openclaw-data/workspace-ops/skills/budget-estimate/SKILL.md`
- Create: `openclaw-data/workspace-ops/skills/contract-review/SKILL.md`

- [ ] **Step 1: Create lead-qualify skill**

File: `openclaw-data/workspace-ops/skills/lead-qualify/SKILL.md`
```markdown
---
name: lead-qualify
description: Đánh giá và phân loại khách hàng tiềm năng theo mức độ ưu tiên
user-invocable: true
---

# Đánh giá Khách hàng Tiềm năng

Khi người dùng gọi /lead-qualify hoặc yêu cầu đánh giá khách hàng:

## Quy trình
1. Thu thập thông tin: tên công ty, ngành nghề, quy mô sự kiện, ngân sách dự kiến, timeline
2. Phân loại theo 3 mức:
   - 🔴 **Hot** — Ngân sách rõ ràng, timeline < 1 tháng, có người quyết định
   - 🟡 **Warm** — Quan tâm nhưng chưa có ngân sách/timeline cụ thể
   - 🟢 **Cold** — Mới tìm hiểu, chưa có nhu cầu cụ thể
3. Đề xuất bước tiếp theo cho từng mức
4. Format output dạng card ngắn gọn

## Output format
```
📋 ĐÁNH GIÁ KHÁCH HÀNG
Tên: [...]
Công ty: [...]
Mức độ: 🔴 HOT / 🟡 WARM / 🟢 COLD
Nhu cầu: [...]
Ngân sách: [...]
Bước tiếp theo: [...]
```
```

- [ ] **Step 2: Create proposal-draft skill**

File: `openclaw-data/workspace-ops/skills/proposal-draft/SKILL.md`
```markdown
---
name: proposal-draft
description: Soạn đề xuất/báo giá cho khách hàng dựa trên thông tin sự kiện
user-invocable: true
---

# Soạn Đề xuất / Báo giá

Khi người dùng gọi /proposal-draft hoặc yêu cầu soạn đề xuất:

## Cấu trúc đề xuất
1. **Thông tin chung** — Tên sự kiện, ngày, địa điểm, số lượng khách
2. **Concept sự kiện** — Ý tưởng chủ đạo, theme
3. **Hạng mục dịch vụ** — Bảng chi tiết từng hạng mục
4. **Báo giá tham khảo** — Bảng giá (luôn ghi "giá tham khảo, chưa bao gồm VAT")
5. **Timeline thực hiện** — Các mốc quan trọng
6. **Điều khoản** — Thanh toán, hủy, thay đổi

## Lưu ý
- Luôn ghi "BÁO GIÁ THAM KHẢO" — không phải giá cuối cùng
- Format dạng bảng, dễ copy vào Word
- Dùng tiếng Việt chuyên nghiệp, trang trọng
- Hỏi lại nếu thiếu thông tin quan trọng
```

- [ ] **Step 3: Create venue-search, budget-estimate, contract-review skills**

Similar format — each skill has:
- Vietnamese name and description
- Clear input requirements
- Structured output format
- Professional tone guidelines

(Detailed content follows same pattern as above — focused prompts with Vietnamese output templates)

- [ ] **Step 4: Commit**

```bash
git add openclaw-data/workspace-ops/skills/
git commit -m "feat: add 5 operations cluster skills (lead, proposal, venue, budget, contract)"
```

---

### Task 3.2: Marketing Cluster Skills

**Files:**
- Create: `openclaw-data/workspace-marketing/skills/influencer-brief/SKILL.md`
- Create: `openclaw-data/workspace-marketing/skills/campaign-plan/SKILL.md`
- Create: `openclaw-data/workspace-marketing/skills/social-content/SKILL.md`
- Create: `openclaw-data/workspace-marketing/skills/email-draft/SKILL.md`
- Create: `openclaw-data/workspace-marketing/skills/press-release/SKILL.md`

- [ ] **Step 1: Create influencer-brief skill**

File: `openclaw-data/workspace-marketing/skills/influencer-brief/SKILL.md`
```markdown
---
name: influencer-brief
description: Soạn brief hợp tác với KOL/Influencer cho chiến dịch
user-invocable: true
---

# Brief KOL/Influencer

Khi người dùng gọi /influencer-brief:

## Cấu trúc brief
1. **Thông tin chiến dịch** — Tên, mục tiêu, thời gian
2. **Yêu cầu nội dung** — Số bài đăng, nền tảng, format (reels/story/post)
3. **Key messages** — Thông điệp chính cần truyền tải
4. **Do & Don't** — Những gì nên/không nên làm
5. **Timeline** — Deadline nộp content, ngày đăng
6. **Hashtags bắt buộc** — Brand hashtags
7. **Thù lao & điều khoản** — (để trống cho owner điền)

## Lưu ý
- Tone phù hợp với từng nền tảng (TikTok khác Facebook)
- Đề xuất loại KOL phù hợp (macro/micro/nano)
- Format dễ gửi qua email/Zalo cho KOL
```

- [ ] **Step 2-5: Create remaining marketing skills**

Each following same Vietnamese-first pattern with structured output.

- [ ] **Step 6: Commit**

```bash
git add openclaw-data/workspace-marketing/skills/
git commit -m "feat: add 5 marketing cluster skills (influencer, campaign, social, email, press)"
```

---

### Task 3.3: Creative & Production Cluster Skills

**Files:**
- Create: `openclaw-data/workspace-creative/skills/event-rundown/SKILL.md`
- Create: `openclaw-data/workspace-creative/skills/stage-layout/SKILL.md`
- Create: `openclaw-data/workspace-creative/skills/vendor-brief/SKILL.md`
- Create: `openclaw-data/workspace-creative/skills/timeline-plan/SKILL.md`
- Create: `openclaw-data/workspace-creative/skills/checklist-gen/SKILL.md`

- [ ] **Step 1: Create event-rundown skill**

File: `openclaw-data/workspace-creative/skills/event-rundown/SKILL.md`
```markdown
---
name: event-rundown
description: Tạo kịch bản chi tiết chương trình sự kiện theo từng phút
user-invocable: true
---

# Kịch bản Chương trình

Khi người dùng gọi /event-rundown:

## Input cần thu thập
- Loại sự kiện (gala dinner, hội nghị, ra mắt sản phẩm, team building, ...)
- Thời lượng
- Số lượng khách
- Các tiết mục đặc biệt (ca sĩ, MC, trò chơi, ...)

## Output format (dạng bảng)
```
KỊCH BẢN CHƯƠNG TRÌNH: [Tên sự kiện]
Ngày: [...]  |  Địa điểm: [...]

| Thời gian    | Nội dung           | Phụ trách    | Ghi chú      |
|-------------|-------------------|-------------|-------------|
| 17:00-17:30 | Setup & check      | Kỹ thuật    | Sound check  |
| 17:30-18:00 | Đón khách          | Lễ tân      | Welcome drink|
| 18:00-18:05 | MC khai mạc        | MC [tên]    | Script A     |
| ...         | ...               | ...         | ...          |
```

## Lưu ý
- Luôn có buffer time giữa các tiết mục (5-10 phút)
- Ghi rõ cue cho âm thanh/ánh sáng
- Có cột "Ghi chú" cho backup plan
```

- [ ] **Step 2-4: Create remaining creative skills**

- [ ] **Step 5: Commit**

```bash
git add openclaw-data/workspace-creative/skills/
git commit -m "feat: add 5 creative cluster skills (rundown, stage, vendor, timeline, checklist)"
```

---

### Task 3.4: Admin Cluster Skills

**Files:**
- Create: `openclaw-data/workspace-admin/skills/doc-summarize/SKILL.md`
- Create: `openclaw-data/workspace-admin/skills/doc-translate/SKILL.md`
- Create: `openclaw-data/workspace-admin/skills/report-gen/SKILL.md`
- Create: `openclaw-data/workspace-admin/skills/meeting-notes/SKILL.md`
- Create: `openclaw-data/workspace-admin/skills/hiring-screen/SKILL.md`
- Create: `openclaw-data/workspace-admin/skills/data-extract/SKILL.md`

- [ ] **Step 1: Create doc-summarize skill**

File: `openclaw-data/workspace-admin/skills/doc-summarize/SKILL.md`
```markdown
---
name: doc-summarize
description: Tóm tắt tài liệu, bài viết, hoặc nội dung dài thành các điểm chính
user-invocable: true
---

# Tóm tắt Tài liệu

Khi người dùng gọi /doc-summarize hoặc gửi tài liệu kèm yêu cầu tóm tắt:

## Output format
```
📄 TÓM TẮT
TL;DR: [1-2 câu tổng quan]

📌 Điểm chính:
• [Điểm 1]
• [Điểm 2]
• [Điểm 3]
...

⚡ Hành động cần làm (nếu có):
• [Action item 1]
• [Action item 2]
```

## Lưu ý
- Giữ nguyên ngôn ngữ gốc (nếu tài liệu tiếng Việt → tóm tắt tiếng Việt)
- Nếu tài liệu dài, hỏi muốn tóm tắt toàn bộ hay phần nào
- Giữ nguyên số liệu, tên riêng, thuật ngữ chuyên ngành
```

- [ ] **Step 2: Create doc-translate skill**

File: `openclaw-data/workspace-admin/skills/doc-translate/SKILL.md`
```markdown
---
name: doc-translate
description: Dịch thuật tài liệu Việt-Anh, Anh-Việt với chất lượng tự nhiên
user-invocable: true
---

# Dịch thuật Tài liệu

Khi người dùng gọi /doc-translate:

## Nguyên tắc dịch
- Dịch tự nhiên, không dịch từng từ (localization, not translation)
- Giữ nguyên thuật ngữ chuyên ngành khi cần (kèm giải thích)
- Giữ nguyên format (heading, bullet, bảng) của tài liệu gốc
- Nếu có từ/cụm khó dịch, ghi chú [nguyên văn: ...]

## Auto-detect
- Tài liệu tiếng Việt → dịch sang tiếng Anh
- Tài liệu tiếng Anh → dịch sang tiếng Việt
- Hỏi nếu không rõ ngôn ngữ đích
```

- [ ] **Step 3-5: Create remaining admin skills**

- [ ] **Step 6: Commit**

```bash
git add openclaw-data/workspace-admin/skills/
git commit -m "feat: add 6 admin cluster skills (summarize, translate, report, meeting, hiring, extract)"
```

---

## Chunk 4: Orchestrator Routing Skill & Integration Testing

### Task 4.1: Create Orchestrator Routing Skill

**Files:**
- Create: `openclaw-data/workspace/skills/route-request/SKILL.md`

- [ ] **Step 1: Create the routing skill**

File: `openclaw-data/workspace/skills/route-request/SKILL.md`
```markdown
---
name: route-request
description: Phân tích yêu cầu và chuyển cho đúng bộ phận xử lý
user-invocable: false
disable-model-invocation: false
---

# Routing Logic

Bạn là Lala — người điều phối. Khi nhận yêu cầu từ user, phân tích và quyết định:

## Routing Table

| Từ khóa / Chủ đề | Agent | Lý do |
|---|---|---|
| khách hàng, lead, báo giá, proposal, đề xuất, hợp đồng, contract | ops | Kinh doanh & Vận hành |
| địa điểm, venue, nhà hàng, khách sạn, giá phòng | ops | Tìm kiếm địa điểm |
| ngân sách, budget, chi phí, giá | ops | Ước tính ngân sách |
| KOL, influencer, campaign, social media, content, post | mktg | Marketing |
| email marketing, newsletter, EDM | mktg | Email Marketing |
| thông cáo, press release, PR | mktg | PR & Truyền thông |
| hashtag, trending, xu hướng | mktg | Nghiên cứu xu hướng |
| sự kiện, event, gala, kịch bản, rundown | creative | Sản xuất sự kiện |
| sân khấu, stage, decor, setup, âm thanh, ánh sáng | creative | Kỹ thuật sân khấu |
| vendor, nhà cung cấp, brief vendor | creative | Quản lý vendor |
| checklist, timeline sản xuất | creative | Checklist & Timeline |
| báo cáo, report, phân tích, analysis | admin | Báo cáo & Phân tích |
| tóm tắt, summarize, tài liệu | admin | Tóm tắt tài liệu |
| dịch, translate, tiếng Anh, English | admin | Dịch thuật |
| cuộc họp, meeting, ghi chú | admin | Ghi chú cuộc họp |
| tuyển dụng, CV, ứng viên, hiring | admin | Tuyển dụng |

## Quy trình
1. Đọc yêu cầu
2. Match với routing table
3. Nếu rõ ràng → spawn sub-agent tương ứng với task description
4. Nếu mơ hồ → hỏi lại user bằng tiếng Việt
5. Nếu đơn giản (chào hỏi, hỏi giờ, ...) → trả lời trực tiếp

## Khi spawn sub-agent
Dùng sessions_spawn với:
- task: mô tả yêu cầu bằng tiếng Việt
- agentId: agent phù hợp từ routing table
- Kèm ngữ cảnh từ conversation nếu cần
```

- [ ] **Step 2: Commit**

```bash
git add openclaw-data/workspace/skills/route-request/
git commit -m "feat: add orchestrator routing skill with Vietnamese routing table"
```

---

### Task 4.2: Integration Test

- [ ] **Step 1: Restart gateway**

```bash
docker compose down && docker compose up -d
```

- [ ] **Step 2: Verify agents are loaded**

```bash
docker exec openclaw-gateway openclaw agents list
```

Expected: 5 agents (manager, ops, mktg, creative, admin)

- [ ] **Step 3: Test from Zalo — simple greeting**

Send on Zalo: "Xin chào"
Expected: Lala (manager) replies directly in Vietnamese

- [ ] **Step 4: Test routing — operations request**

Send on Zalo: "Soạn báo giá cho sự kiện gala 200 khách ở Hà Nội"
Expected: Manager spawns ops agent, receives proposal draft back

- [ ] **Step 5: Test routing — marketing request**

Send on Zalo: "Soạn brief cho KOL quảng bá sự kiện ra mắt sản phẩm"
Expected: Manager spawns mktg agent, receives influencer brief back

- [ ] **Step 6: Test routing — admin request**

Send on Zalo: "Dịch tài liệu này sang tiếng Anh: [paste text]"
Expected: Manager spawns admin agent, receives translation back

- [ ] **Step 7: Check logs for routing**

```bash
docker compose logs -f openclaw-gateway | grep -i "spawn\|agent\|route"
```

Verify sub-agents are being spawned correctly.

---

## Chunk 5: Hardening & Production Readiness

### Task 5.1: Update .gitignore and Config Template

- [ ] **Step 1: Update .gitignore to include new workspace directories' sensitive data**

Add to `.gitignore`:
```
openclaw-data/workspace-ops/memory/
openclaw-data/workspace-marketing/memory/
openclaw-data/workspace-creative/memory/
openclaw-data/workspace-admin/memory/
```

- [ ] **Step 2: Update openclaw.example.json with multi-agent template**

Copy current `openclaw.json` but replace all tokens with placeholders.

- [ ] **Step 3: Update .env.example**

```bash
GEMINI_API_KEY=your-gemini-api-key-here
MAC_MINI_IP=192.168.1.XX
OPENCLAW_PRIMARY_MODEL=google/gemini-3-flash-preview
```

- [ ] **Step 4: Commit**

```bash
git add .gitignore .env.example openclaw-data/openclaw.example.json
git commit -m "chore: update gitignore and templates for multi-agent setup"
```

---

### Task 5.2: Fallback Strategy — If Ollama Is Unavailable

- [ ] **Step 1: Test what happens when Ollama is down**

Stop Ollama on Mac Mini and send a Zalo message. Observe error.

- [ ] **Step 2: Configure fallback model**

In `openclaw.json`, the manager agent can have a fallback:
```json
{
  "id": "manager",
  "model": "ollama/qwen3:14b",
  "modelFallback": "google/gemini-3-flash-preview"
}
```

Check if OpenClaw supports `modelFallback`. If not, consider:
- Running Ollama in Docker alongside the gateway (on the same Windows machine as backup)
- Or making the manager use Gemini Flash directly until the Mac Mini is set up

- [ ] **Step 3: Commit if changes made**

---

## Summary — Execution Order

| Phase | Tasks | What it delivers |
|---|---|---|
| **Phase 1** | 1.1, 1.2 | Ollama on Mac Mini + Vietnamese orchestrator identity |
| **Phase 2** | 2.1, 2.2, 2.3 | 5 agents across 4 clusters, all configured |
| **Phase 3** | 3.1, 3.2, 3.3, 3.4 | ~21 specialized skills across all clusters |
| **Phase 4** | 4.1, 4.2 | Routing logic + integration testing |
| **Phase 5** | 5.1, 5.2 | Production hardening + fallback |

**Note on Mac Mini timing:** If the Mac Mini isn't set up yet, you can start with Phases 2-4 using `google/gemini-3-flash-preview` for the manager agent too. Just change the model string later when Ollama is ready. The architecture works the same either way — the only difference is cost and latency for the orchestrator.
