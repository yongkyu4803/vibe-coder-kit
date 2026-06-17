# vibe-coder-kit

> 코딩이 처음이어도 괜찮아요. 아이디어를 진짜 웹앱으로 만드는 **Claude Code 플러그인**입니다. 🚀

`/vibe-start` 한 줄이면 지금 무엇을 해야 하는지 **딱 하나씩** 알려주고,
Next.js 앱 생성 → 환경변수 보안 → GitHub 백업 → Vercel 배포 → (선택) DB·로그인·AI까지
초보자도 따라만 하면 됩니다. 각 단계는 설치 후 즉시 ✅/❌로 검증합니다.

---

## 📦 설치 (Claude Code)

Claude Code에서 아래 두 줄을 입력하세요:

```
/plugin marketplace add yongkyu4803/vibe-coder-kit
/plugin install vibe-coder-kit@vibe-coder-kit
```

설치 후 시작:

```
/vibe-coder-kit:vibe-start
```

> 업데이트가 올라오면 `/plugin marketplace update vibe-coder-kit` 로 최신화할 수 있어요.

---

## 🔑 시작 전 — 계정 하나로 준비하기 (선택)

이 키트는 무료 서비스 몇 개를 씁니다. **GitHub 계정을 "열쇠"로** 쓰면 가장 매끄러워요
(Gmail로 GitHub에 가입하면 사실상 구글 계정 하나로 시작):

| 서비스 | 가입 방법 | 쓰는 곳 |
|--------|----------|---------|
| **GitHub** | Gmail 주소로 가입 — github.com/signup | 코드 백업 + 아래 둘의 로그인 열쇠 |
| **Vercel** | "Continue with GitHub" — vercel.com/signup | 배포 (공유 URL) |
| **Supabase** | "Continue with GitHub" — supabase.com | DB·로그인 (선택) |
| **Anthropic** | 구글 로그인 — console.anthropic.com | AI 챗봇 (선택) |

→ GitHub 하나만 만들어두면 Vercel·Supabase는 클릭 한 번으로 연결됩니다.
미리 안 만들어도 돼요 — `/vibe-start`가 시작할 때 물어보고 각 단계에서 다시 안내합니다.

---

## 🗺️ 포함된 스킬 (7개) + 커맨드

| 스킬 | 한마디로 |
|------|----------|
| `nextjs-init` | Next.js + Tailwind + shadcn/ui 프로젝트 생성 (폴더 준비부터) |
| `env-setup` | API 키 유출 방지 (.env·.gitignore·.env.example) |
| `git-flow` | Git 초기화 + GitHub 인증·백업 |
| `deploy-vercel` | Vercel 배포 (대시보드 Import 권장) + 공유 URL |
| `supabase-init` | Supabase 데이터베이스 연결 (선택) |
| `auth-setup` | Supabase 로그인 — 구글 OAuth + 이메일 (선택) |
| `ai-chat-setup` | Claude AI 챗봇 (선택) |

커맨드: `/vibe-coder-kit:vibe-start` — 현재 상태를 보고 다음 할 일을 안내하는 길잡이.

자세한 안내서는 [`plugins/vibe-coder-kit/guide.html`](plugins/vibe-coder-kit/guide.html)
(브라우저로 열면 보기 좋아요).

---

## ✨ 특징
- **한 번에 하나씩** — 초보자가 압도되지 않도록 다음 할 일을 딱 하나만 추천
- **즉시 검증** — 각 단계마다 ✅/❌
- **크로스플랫폼** — macOS · Windows · Linux
- **무료로 시작** — 사용하는 서비스(Vercel·Supabase)는 무료 플랜으로 충분

## 라이선스
MIT · v1.14.0
