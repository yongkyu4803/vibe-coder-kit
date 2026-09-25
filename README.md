# vibe-coder-kit

> 코딩이 처음이어도 괜찮아요. 아이디어를 진짜 웹앱으로 만드는 **Claude Code 플러그인**입니다. 🚀

`/vibe-coder-kit:vibe-start` 한 줄이면 지금 무엇을 해야 하는지 **딱 하나씩** 알려 주고,
Next.js 앱 생성 → GitHub 백업 → Vercel 배포 → (선택) DB·로그인·AI까지
초보자도 따라만 하면 됩니다. 각 단계가 끝날 때마다 ✅/❌로 결과를 알려 줍니다.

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
미리 안 만들어도 돼요 — 각 단계에서 필요할 때 다시 안내합니다.

---

## 🗺️ 포함된 스킬 (7개) + 커맨드

| 스킬 | 한마디로 |
|------|----------|
| `nextjs-init` | Next.js + Tailwind + shadcn/ui 프로젝트 생성 |
| `git-flow` | Git 초기화 + GitHub 로그인·백업 |
| `deploy-vercel` | Vercel 배포 (대시보드 Import 권장) + 공유 URL |
| `supabase-init` | Supabase 데이터베이스 연결 (선택) |
| `auth-setup` | Supabase 로그인 — 구글 OAuth + 이메일 (선택, supabase-init 다음) |
| `ai-chat-setup` | Claude AI 챗봇 (선택) |
| `env-setup` | 환경변수 템플릿 정리 — .env.local·.env.example (선택) |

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

---

## 📝 변경 기록

### v2.0.0 (2026-09-25) — 덜어내기 (하위 호환 깨짐: pnpm·bun 선택, 하위 폴더 설치 제거)

기능을 더하지 않고, 초보자에게 필요 없는 선택지와 그걸 떠받치던 코드를 뺐습니다. 스킬·커맨드 전체 분량이 2,793줄에서 1,844줄로 줄었습니다 (약 34%).

**단순해진 것**
- **패키지 매니저는 npm 하나로** — 시작할 때 npm/pnpm/bun을 고르던 질문을 없앴습니다. 모든 스킬의 명령이 한 갈래가 되었고, pnpm 전용 대응 코드도 사라졌습니다.
- **필수 단계가 4개 → 3개** — 앱 만들기 → GitHub 백업 → 배포. `env-setup`은 선택 기능이 되었습니다. 새 앱의 `.gitignore`가 이미 `.env` 파일을 막고 있고, 키가 필요한 스킬은 `.env.local`을 스스로 채우기 때문입니다.
- **계정 보유 질문과 기록 제거** — `/vibe-start`가 계정 보유 여부를 묻고 파일에 저장하던 과정을 없애고 가입 링크만 보여 줍니다. 상태 파일(`vibe-coder-kit.json`)에는 배포 주소만 남습니다.
- **GitHub 업로드가 명령 한 줄로** — 사용자는 `gh auth login`으로 로그인만 하고, 저장소 만들기와 업로드는 Claude가 합니다. 개인 액세스 토큰 방식은 뺐습니다.
- **`nextjs-init` 정리** — git·VS Code 확인과 OS별 Node.js 설치 명령을 뺐습니다. Node.js가 없으면 공식 설치 파일(nodejs.org LTS)을 안내합니다. "새 하위 폴더에 설치"도 뺐습니다. 설치 뒤에도 Claude의 작업 위치가 그대로라 다른 스킬이 프로젝트를 못 찾았기 때문입니다. 이제 다른 프로젝트가 있는 폴더라면 새 폴더에서 Claude Code를 켜도록 안내합니다.
- **중복 제거** — 파일 쓰기 전에 폴더를 만들던 스크립트(Write 도구가 알아서 만듦), 설치 직후 버전 재확인, 스킬 메타데이터 필드(`skill_id`, `aliases`, `usage_count` 등, Claude Code가 읽지 않음), 가이드 페이지 사본(`guide.html`), marketplace.json의 버전 중복을 뺐습니다. 버전은 이제 `plugin.json` 한 곳에서 관리합니다.

**고친 것**
- **배포 때 환경변수 등록 안내 누락** (`deploy-vercel`) — `.env.local`에 자리 표시자가 하나라도 있으면 진짜 키가 있어도 등록 안내를 건너뛰었습니다. 이제 키마다 확인하고, 등록할 키 이름을 보여 줍니다.
- **AI 챗봇 비용 보호** (`ai-chat-setup`) — 배포된 `/api/chat`은 누구나 부를 수 있어서, 한 번에 보내는 대화 수(20개)와 글자 수(4,000자)를 서버에서 제한합니다. 콘솔에서 월 사용 한도를 걸라는 안내도 넣었습니다.
- **Supabase 연결 방식 통일** (`supabase-init` ↔ `auth-setup`) — DB 연결과 로그인이 서로 다른 클라이언트를 만들어, 서버에서 로그인한 사용자 기준 보안 규칙(`auth.uid()`)이 동작하지 않았습니다. 이제 `supabase-init`이 처음부터 `@supabase/ssr` 방식의 브라우저용·서버용 클라이언트를 만들고, `auth-setup`은 그 위에 로그인 파일만 추가합니다. 키가 아직 자리 표시자일 때 빌드가 멈추던 문제도 함께 막았습니다. 예전 버전이 만든 `src/lib/supabase.ts`는 지우지 않습니다.
- **키가 없을 때 사이트 전체가 열리지 않던 문제** (`auth-setup`) — `.env.local`이 자리 표시자이거나 Vercel에 환경변수를 등록하지 않으면, 로그인 프록시가 모든 요청에서 오류를 내서 첫 화면까지 500 오류가 났습니다. 이제 Supabase 주소가 없으면 세션 갱신만 건너뜁니다.
- **로그인 완료 감지** (`vibe-start`) — 패키지가 아니라 로그인 파일(`proxy.ts`, `/login`)로 판단합니다.
- **이메일 로그인 실패 안내** (`auth-setup`) — 메일 앱 안의 브라우저처럼 다른 브라우저에서 링크를 열면 실패하는 경우를 오류 표에 넣었습니다.

검증 기록: [VERIFICATION.md](./VERIFICATION.md)

기존 v1.15.0 사용자: 이미 만든 프로젝트는 그대로 동작합니다. pnpm·bun으로 만든 프로젝트는 스킬이 lock 파일을 보고 그 패키지 매니저를 그대로 씁니다. `/plugin marketplace update vibe-coder-kit`로 받으면 됩니다.

### v1.15.0 (2026-09-12)

- **Claude Opus 5 프롬프트 원칙 반영** — 공식 가이드([Prompting Claude Opus 5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5))에 맞춰 커맨드와 스킬 문구를 정리했습니다. 과한 강조 표현을 줄이고 이유를 붙였으며, 모델이 스스로 하는 검증과 겹치던 확인 스크립트를 뺐습니다. 초보자와의 소통 방식(짧게, 단계마다 ✅/❌, 맡은 범위만)은 스킬마다 적어 두었습니다.
- **Next.js 16 대응** (`nextjs-init`) — 이제 create-next-app이 `CLAUDE.md`를 직접 만들기 때문에, 기존 `CLAUDE.md`와 git 기록을 덮어쓰지 않도록 설치 방식을 바꿨습니다. 새 프로젝트에서 가짜 타입 오류를 내던 `tsc` 검사는 `build`로 바꿨고, Node.js 최소 버전을 20.9로 올렸습니다.
- **로그인 수정** (`auth-setup`) — Next.js 16의 `proxy.ts`로 전환했습니다. `src/` 폴더 구조에서 세션 갱신 파일이 인식되지 않던 문제를 고쳤고, Supabase 최신 권장 방식(`getClaims()`)을 반영했습니다.
- **AI 챗봇 업데이트** (`ai-chat-setup`) — 최신 모델 `claude-sonnet-5`로 바꿨습니다. 응답 앞에 생각(thinking) 블록이 와도 답을 제대로 찾도록 고쳤고, 한글 입력 중 Enter를 누르면 두 번 전송되던 문제도 해결했습니다. API 키는 채팅창 대신 `.env.local`에 직접 넣도록 바꿨습니다.
- **길잡이 개선** (`vibe-start`) — GitHub 연결과 대시보드 배포까지 인식해서 이미 끝난 단계를 다시 추천하지 않습니다. 추천한 단계는 그 자리에서 바로 시작할 수 있습니다.
- **Supabase 안내 최신화** — 새 Publishable key(`sb_publishable_...`) 기준으로 안내합니다. 기존 프로젝트와 호환되도록 변수 이름은 그대로 두었습니다.
- **문서 정리** — 실제로는 동작하지 않던 단축 명령(`/nextjs`, `/넥스트js` 등) 안내를 빼고, 바뀐 링크를 최신 주소로 고쳤습니다.


---

## 라이선스
MIT · v2.0.0
