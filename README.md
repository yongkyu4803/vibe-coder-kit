# vibe-coder-kit

> 코딩이 처음이어도 괜찮아요. 아이디어를 진짜 웹앱으로 만드는 **Claude Code 플러그인**입니다. 🚀

`/vibe-coder-kit:vibe-start` 한 줄이면 지금 무엇을 해야 하는지 **딱 하나씩** 알려 주고,
Next.js 앱 생성 → 환경변수 보안 → GitHub 백업 → Vercel 배포 → (선택) DB·로그인·AI까지
초보자도 따라만 하면 됩니다. 각 단계가 끝날 때마다 ✅/❌로 결과를 알려 줍니다.

---

## 🆕 v1.15.0 주요 변경 사항 (2026-09-12)

- **Claude Opus 5 프롬프트 원칙 반영** — 공식 가이드([Prompting Claude Opus 5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5))에 맞춰 커맨드와 스킬 문구를 정리했습니다. 과한 강조 표현을 줄이고 이유를 붙였으며, 모델이 스스로 하는 검증과 겹치던 확인 스크립트를 뺐습니다. 초보자와의 소통 방식(짧게, 단계마다 ✅/❌, 맡은 범위만)은 스킬마다 적어 두었습니다.
- **Next.js 16 대응** (`nextjs-init`) — 이제 create-next-app이 `CLAUDE.md`를 직접 만들기 때문에, 기존 `CLAUDE.md`와 git 기록을 덮어쓰지 않도록 설치 방식을 바꿨습니다. 새 프로젝트에서 가짜 타입 오류를 내던 `tsc` 검사는 `build`로 바꿨고, Node.js 최소 버전을 20.9로 올렸습니다.
- **로그인 수정** (`auth-setup`) — Next.js 16의 `proxy.ts`로 전환했습니다. `src/` 폴더 구조에서 세션 갱신 파일이 인식되지 않던 문제를 고쳤고, Supabase 최신 권장 방식(`getClaims()`)을 반영했습니다.
- **AI 챗봇 업데이트** (`ai-chat-setup`) — 최신 모델 `claude-sonnet-5`로 바꿨습니다. 응답 앞에 생각(thinking) 블록이 와도 답을 제대로 찾도록 고쳤고, 한글 입력 중 Enter를 누르면 두 번 전송되던 문제도 해결했습니다. API 키는 채팅창 대신 `.env.local`에 직접 넣도록 바꿨습니다.
- **길잡이 개선** (`vibe-start`) — GitHub 연결과 대시보드 배포까지 인식해서 이미 끝난 단계를 다시 추천하지 않습니다. 추천한 단계는 그 자리에서 바로 시작할 수 있습니다.
- **Supabase 안내 최신화** — 새 Publishable key(`sb_publishable_...`) 기준으로 안내합니다. 기존 프로젝트와 호환되도록 변수 이름은 그대로 두었습니다.
- **문서 정리** — 실제로는 동작하지 않던 단축 명령(`/nextjs`, `/넥스트js` 등) 안내를 빼고, 바뀐 링크를 최신 주소로 고쳤습니다.

검증 기록: [VERIFICATION.md](./VERIFICATION.md)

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

> 이미 설치했다면 `/plugin marketplace update vibe-coder-kit` 로 최신 버전을 받을 수 있어요.

---

## 🔑 시작 전 — 계정 하나로 준비하기 (선택)

이 키트는 무료 서비스 몇 개를 씁니다. **GitHub 계정을 "열쇠"로** 쓰면 가장 매끄러워요
(Gmail로 GitHub에 가입하면 사실상 구글 계정 하나로 시작):

| 서비스 | 가입 방법 | 쓰는 곳 |
|--------|----------|---------|
| **GitHub** | Gmail 주소로 가입 — github.com/signup | 코드 백업 + 아래 둘의 로그인 열쇠 |
| **Vercel** | "Continue with GitHub" — vercel.com/signup | 배포 (공유 URL) |
| **Supabase** | "Continue with GitHub" — supabase.com | DB·로그인 (선택) |
| **Anthropic** | 구글 로그인 — platform.claude.com | AI 챗봇 (선택) |

→ GitHub 하나만 만들어 두면 Vercel·Supabase는 클릭 한 번으로 연결됩니다.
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

스킬은 "Next.js 프로젝트 만들어줘"처럼 말로 요청해도 알아서 실행됩니다. 슬래시로 직접 부를 때는
`/vibe-coder-kit:nextjs-init`처럼 입력하세요 (다른 명령과 이름이 겹치지 않으면 `/nextjs-init`도 됩니다).

📖 **온라인 가이드(브라우저에서 바로 열림)**: https://yongkyu4803.github.io/vibe-coder-kit/

---

## ✨ 특징
- **한 번에 하나씩** — 초보자가 압도되지 않도록 다음 할 일을 딱 하나만 추천
- **즉시 확인** — 각 단계마다 ✅/❌
- **크로스플랫폼** — macOS · Windows · Linux
- **무료로 시작** — 사용하는 서비스(Vercel·Supabase)는 무료 플랜으로 충분

## 라이선스
MIT · v1.15.0
