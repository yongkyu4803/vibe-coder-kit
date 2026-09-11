# vibe-coder-kit

> 코딩이 처음이어도 괜찮아요. 아이디어를 진짜 웹앱으로 만드는 키트입니다. 🚀

명령어를 외울 필요 없어요. `/vibe-coder-kit:vibe-start`라고 입력하면 지금 무엇을 해야 하는지
**딱 하나씩** 알려 주고, 그대로 따라만 하면 됩니다.

---

## 🌱 코딩이 처음이라면 — 이렇게 시작하세요

1. **Claude Code를 켭니다.**
2. 아래 한 줄을 입력하세요:
   ```
   /vibe-coder-kit:vibe-start
   ```
3. 화면이 안내하는 대로 한 단계씩 따라가면 끝!
   - 어려운 말이 나오면 "쉽게 설명해줘"라고 하세요.
   - 빨간 에러가 떠도 당황하지 마세요. **그대로 복사해서 붙여 넣으면** 함께 고쳐요.

> 💡 각 단계는 "설치 → 바로 확인(✅/❌)" 방식이라, 뭐가 잘됐고 뭐가 안 됐는지 바로 알 수 있어요.

---

## 🔑 시작 전 — 계정 하나로 준비하기 (선택)

이 키트는 무료 서비스 몇 개를 씁니다. **GitHub 계정을 "열쇠"로** 쓰면 가장 매끄러워요
(구글 Gmail로 GitHub에 가입하면 사실상 구글 계정 하나로 시작하는 셈):

| 서비스 | 가입 방법 | 쓰는 곳 |
|--------|----------|---------|
| **GitHub** | Gmail 주소로 가입 — https://github.com/signup | 코드 백업 + 아래 둘의 로그인 열쇠 |
| **Vercel** | "Continue with GitHub" — https://vercel.com/signup | 배포 (공유 URL) |
| **Supabase** | "Continue with GitHub" — https://supabase.com | DB·로그인 (선택) |
| **Anthropic** | 구글 로그인 — https://platform.claude.com | AI 챗봇 (선택) |

→ **GitHub 하나만 만들어 두면** Vercel·Supabase는 따로 가입할 필요 없이 클릭 한 번으로 연결됩니다.
미리 안 만들어도 괜찮아요 — `/vibe-start`가 시작할 때 물어보고, 각 단계에서 필요할 때 다시 안내합니다.

---

## 📦 무엇을 할 수 있나요?

스킬은 아래처럼 **말로 요청하면** 알아서 실행돼요. 슬래시로 직접 부르려면 `/vibe-coder-kit:스킬이름`
(예: `/vibe-coder-kit:nextjs-init`)을 입력하세요. 다른 명령과 이름이 겹치지 않으면 `/nextjs-init`도 됩니다.

### 기본기 (이 4개면 진짜 앱이 완성돼요)

| 스킬 | 이렇게 말해도 돼요 | 한마디로 |
|------|----------|----------|
| `nextjs-init` | "Next.js 프로젝트 만들어줘" | 앱의 뼈대 만들기 (Next.js + 예쁜 UI 컴포넌트) |
| `env-setup` | "환경변수 세팅해줘" | API 키가 새어 나가지 않게 안전장치 걸기 |
| `git-flow` | "GitHub에 백업해줘" | 코드 백업 + GitHub에 올리기 (실수해도 되돌리기) |
| `deploy-vercel` | "배포해줘" | 인터넷에 공개해서 **공유 URL** 받기 |

### 선택 기능 (필요할 때 추가)

| 스킬 | 이렇게 말해도 돼요 | 한마디로 |
|------|----------|----------|
| `supabase-init` | "데이터베이스 연결해줘" | 데이터 저장하는 데이터베이스 연결 |
| `auth-setup` | "로그인 기능 넣어줘" | Supabase 로그인 (구글 OAuth + 이메일) |
| `ai-chat-setup` | "AI 챗봇 넣어줘" | Claude AI 챗봇 넣기 |

### 길잡이 커맨드

| 커맨드 | 역할 |
|--------|------|
| `/vibe-coder-kit:vibe-start` | **여기서 시작!** 현재 상태를 보고 다음 할 일을 알려 주고, 바로 시작할 수 있어요 |

---

## 🗺️ 추천 여정

```
/vibe-start      ← 막히면 언제든 여기로 (현황 + 다음 단계 안내)
   │
1. /nextjs-init   ← 앱 만들기 (폴더 생성부터 도와줌)
2. /env-setup     ← API 키 보안
3. /git-flow      ← 코드 백업
4. /deploy-vercel ← 배포 (공유 URL 획득)  ← 여기까지가 "기본기" 🎉
   │
5. /supabase-init ← 데이터베이스 (선택)
6. /auth-setup    ← 로그인 (선택)
7. /ai-chat-setup ← AI 챗봇 (선택)
```

---

## ⚙️ 설치

Claude Code에서:
```
/plugin marketplace add yongkyu4803/vibe-coder-kit
/plugin install vibe-coder-kit@vibe-coder-kit
```

설치 후 `/vibe-coder-kit:vibe-start` 로 시작하세요.
이미 설치했다면 `/plugin marketplace update vibe-coder-kit` 로 최신 버전을 받을 수 있어요.

---

## ✨ 이 키트의 특징

- **한 번에 하나씩** — 초보자가 압도되지 않도록 다음 할 일을 딱 하나만 알려 줘요
- **바로 확인** — 각 단계마다 ✅/❌로 성공 여부를 바로 확인
- **친절한 한국어** — 전문 용어는 풀어서, 에러는 함께 해결
- **크로스플랫폼** — macOS · Windows · Linux 모두 지원
- **무료로 시작** — 사용하는 서비스(Vercel/Supabase)는 무료 플랜으로 충분

## 버전

v1.15.0 · 2026-09-12 — Opus 5 프롬프트 원칙 반영, Next.js 16 대응, 로그인(proxy.ts)·AI 챗봇(claude-sonnet-5) 업데이트.
자세한 변경 사항은 [저장소 README](https://github.com/yongkyu4803/vibe-coder-kit#-v1150-주요-변경-사항-2026-09-12)를 보세요.
