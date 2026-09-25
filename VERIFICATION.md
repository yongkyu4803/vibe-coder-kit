# 검증 기록 — vibe-coder-kit v2.0.0

- 날짜: 2026-09-25
- 수행: Claude Code (Claude Opus 5.5)
- 환경: macOS, Node.js 26.7.0, npm, next 16.3.6
- 목표: 오버엔지니어링 없이 덜어내기 + 리뷰에서 찾은 버그 수정 (새 기능 추가 없음)

## 1. 검증 방법

v1.15.0과 같은 방식이다. SKILL.md의 코드 블록을 그대로 추출해 새 폴더에서 실행했다 (`CLAUDE.md`("# my notes")·`.claude/`·사용자 git 커밋이 있는 폴더).

| ID | 검증 | 결과 |
|---|---|---|
| V1 | `claude plugin validate .` / `claude plugin validate ./plugins/vibe-coder-kit --strict` | ✅ 둘 다 통과 (marketplace.json에서 버전을 빼도 통과) |
| V2 | nextjs-init 전체 흐름 (npm 고정) — 위치 확인 → 임시 폴더 생성 → 병합 → 설치 → shadcn → 빌드 | ✅ 기존 `CLAUDE.md` 보존 + `@AGENTS.md` 추가 · git 기록은 사용자 커밋만 · 컴포넌트 9개 · 빌드 통과 |
| V3 | auth-setup `[0/4]` 준비 확인 | ✅ supabase-init 전 `NEED_SUPABASE_INIT`/`MISSING`, 후 `READY`/`PLACEHOLDER` |
| V4 | supabase-init(`@supabase/ssr` 클라이언트) → auth-setup → ai-chat-setup을 한 프로젝트에 적용, 자리 표시자 키 상태로 빌드 | ✅ 빌드 통과 · `ƒ Proxy (Middleware)` 인식 · 서버 클라이언트를 쓰는 테스트 페이지 포함 |
| V5 | 자리 표시자 키 상태로 `next start` 후 요청 | 수정 전 ❌ `/`·`/login` 모두 500 (`Invalid supabaseUrl`, 프록시가 모든 요청에서 실패). 수정 후 ✅ 200 |
| V6 | `/api/chat` 입력 검증 | ✅ 빈 요청·assistant로 시작하는 요청 → 400 · 정상 요청 → 검증 통과 후 API 호출 단계까지 진행 (키 없음 → 500) |
| V7 | git-flow `.gitignore` 보강 스크립트 | ✅ 없는 규칙만 추가(`!.env.example`, `vibe-coder-kit.json`) · 두 번째 실행 `ALREADY_OK` · `.env.local` 무시 · `.env.example` 추적 |
| V8 | deploy-vercel 환경변수 검사 (Supabase 진짜 값 + Anthropic 자리 표시자) | ✅ `REAL: NEXT_PUBLIC_SUPABASE_URL, NEXT_PUBLIC_SUPABASE_ANON_KEY` / `PLACEHOLDER: ANTHROPIC_API_KEY` (수정 전에는 전체가 `ONLY_PLACEHOLDER`) |
| V9 | vibe-start 상태 감지 | ✅ supabase-init과 auth-setup이 모두 `@supabase/ssr`을 설치해도 `auth`는 로그인 파일 기준으로 판단 |

## 2. 확인하지 못한 것

- `gh repo create --source=. --push`: 실제 GitHub 계정이 필요해서 실행하지 않았다 (공식 CLI 문서 기준 옵션).
- Claude API 실제 호출, Supabase 실제 로그인, Vercel 실제 배포: 계정·키가 필요해서 빌드와 요청 처리까지만 확인했다.
- Windows·Linux: macOS에서만 실행했다. npm 고정으로 확인해야 할 경로는 v1.15.0보다 줄었다.

---

# (이전) 검증 기록 — vibe-coder-kit v1.15.0

- 날짜: 2026-09-12
- 수행: Claude Code (Claude Opus 5)
- 환경: macOS (Darwin 24.6), Node.js 26.7.0, npm, Claude Code 2.1.268
- 대상: `plugins/vibe-coder-kit` (커맨드 1개, 스킬 7개), README 2개, 가이드 페이지(`index.html` = `guide.html`, v2.0.0에서 사본 삭제)

## 1. 계획

| 단계 | 내용 |
|---|---|
| 1 | 정본 확인 — 로컬에 흩어진 사본 중 GitHub `vibe-coder-kit` 저장소를 정본으로 정하고, 로컬 설치본이 v1.14.0과 같은지 확인 |
| 2 | 공식 문서 확인 — Opus 5 프롬프트 가이드, Claude Code 플러그인·스킬 문서, Next.js·Supabase 최신 문서 |
| 3 | 기준선 실측 — v1.14.0 명령을 새 폴더에서 그대로 실행해 실제로 깨지는 곳을 찾음 |
| 4 | 수정 — 프롬프트 원칙 반영 + 실측으로 확인된 문제만 수정 (새 스킬·새 기능은 추가하지 않음) |
| 5 | 검증 — 아래 V1~V5 |
| 6 | 로컬 설치본 동기화, 커밋·푸시 |

### 적용한 Opus 5 프롬프트 원칙

[Prompting Claude Opus 5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5)와
[Prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)에서 이 플러그인에 해당하는 것만 골랐다.

| 원칙 (문서 내용) | 이 키트에 적용한 방식 |
|---|---|
| 모델이 스스로 검증하므로 검증 지시와 검증 스캐폴딩은 지운다 (Task scope and over-verification) | 방금 쓴 파일이 있는지 다시 확인하던 스크립트를 뺐다. 외부 상태를 확인하는 검사(Node 버전, `gh auth status`, `git check-ignore`, 빌드, URL 응답)는 남겼다 |
| 범위를 넓히지 않도록 범위를 명시한다 | 스킬마다 "이 스킬은 …까지만 한다. 다른 작업은 한 문장으로 제안만 한다"를 넣었다 |
| 진행 중 소통 방식을 구체적으로 적는다 (User-facing progress updates) | "시작할 때 한 문장, 끝나면 ✅/❌ 한 줄, 막히면 다음 행동 하나"로 통일했다 |
| 응답 길이는 프롬프트로 조절한다 (Response length and verbosity) | 초보자 대상이라 "짧고 분명하게"를 명시했다 |
| 강조 표현 대신 평이한 문장과 이유 | `반드시`·`절대`·`⚠️ 중요` 같은 강조 26곳 → 0곳. 제약에는 이유를 붙였다 (예: 대화형 명령은 에이전트가 실행하면 멈춘다) |
| 순서가 꼭 필요한 곳만 절차를 고정한다 | 설치 명령·병합 스크립트·인증 코드처럼 틀리면 안 되는 부분은 그대로 두고, 판단이 필요한 부분은 목표와 이유로 적었다 |

### 의도적으로 범위에서 뺀 것

- `2606-vibestart` 저장소의 자동 업데이트 체크와 `connect-accounts` 스킬은 가져오지 않았다. 자동 업데이트는 비공개 저장소와 마켓플레이스 설치와 다른 캐시 경로를 전제로 해서 동작하지 않고, 업데이트는 `/plugin marketplace update`가 맡는다. `connect-accounts`는 토큰을 `~/.claude/settings.json`에 평문으로 쓰고, 기존 스킬(git-flow·deploy-vercel)의 인증 단계와 겹친다.
- 스킬 frontmatter의 메타데이터 필드(skill_id, aliases 등)는 그대로 두고 버전·날짜만 올렸다. Claude Code가 쓰지 않는 필드라 동작에 영향이 없고, 작성자의 기존 관리 체계를 깨지 않기 위해서다.
- Supabase 키 변수 이름(`NEXT_PUBLIC_SUPABASE_ANON_KEY`)은 기존 프로젝트와 호환되도록 유지했다. 값에는 새 Publishable key를 넣으면 된다.

## 2. 기준선(v1.14.0) 실측에서 찾은 문제

| # | 문제 | 근거 | 조치 |
|---|---|---|---|
| 1 | nextjs-init이 기존 `CLAUDE.md`를 덮어씀 | create-next-app(16.3.4)이 `CLAUDE.md`(`@AGENTS.md`)를 직접 생성 → `cpSync(force:true)`가 사용자 파일("# my notes")을 덮어씀. 임시 폴더의 `.git`도 함께 복사됨 | `--disable-git` + 덮어쓰지 않는 병합 + `@AGENTS.md` 한 줄 추가 |
| 2 | 새 프로젝트에서 `tsc --noEmit` 실패 | `error TS2304: Cannot find name 'LayoutProps'` (Next 16 라우트 타입은 빌드/typegen 때 생성됨) | 6-B를 `npm run build`로 교체 |
| 3 | Node 최소 버전이 틀림 | 키트는 18.17 검사, Next 16 `engines`는 `>=20.9.0` | 20.9.0으로 수정 |
| 4 | auth-setup 세션 갱신이 동작하지 않음 | Next 16에서 `middleware`는 폐기되고 `proxy`로 바뀜. `src/` 구조에서는 `app`과 같은 위치여야 인식되는데 키트는 루트에 생성 | `src/proxy.ts`(또는 루트) + `export async function proxy`, Supabase 공식 예제대로 `getClaims()`·헤더 전달 |
| 5 | AI 챗봇 모델이 구형이고 응답 파싱이 취약 | `claude-sonnet-4-6`, `content[0]`을 text로 가정 — 최신 모델은 thinking 블록이 먼저 올 수 있음. `max_tokens: 1024`는 thinking 포함 한도라 답이 잘릴 수 있음 | `claude-sonnet-5` + `effort: 'low'` + text 블록 탐색 + `max_tokens: 16000` |
| 6 | 한글 입력 중 Enter 중복 전송 | `onKeyDown`에서 IME 조합 상태를 확인하지 않음 | `!e.nativeEvent.isComposing` 추가 |
| 7 | API 키를 채팅창에 붙여 넣게 함 | ai-chat-setup이 비밀 키를 질문으로 입력받음 → 대화 기록에 남음 | 사용자가 `.env.local`에 직접 입력, 에이전트는 값을 출력하지 않고 형식만 확인 |
| 8 | vibe-start가 끝난 단계를 계속 추천 | 추천 배포 방법(대시보드)은 `.vercel` 폴더를 만들지 않음. git은 GitHub 연결 없이도 ✅ | 배포 URL을 `vibe-coder-kit.json`에 기록해 인식, GitHub은 원격 연결까지 확인 |
| 9 | vibe-start 계정 질문이 도구 제한을 넘음 | AskUserQuestion 선택지는 최대 4개인데 5개를 지정 | 4개로 줄이고 "없음"은 '기타'로 받음 |
| 10 | 자리 표시자 상태에서 빌드 실패 (검증 중 발견) | `.env.local`이 `여기에_..._입력`이면 `/login` 사전 렌더링 중 `Invalid supabaseUrl`로 빌드 중단 | 로그인 페이지가 버튼을 누를 때 클라이언트를 만들도록 변경(공식 예제 방식), `[2/6]`이 자리 표시자를 감지 |
| 11 | 문서의 사실 오류 | 동작하지 않는 단축 명령(`/nextjs`, `/넥스트js` 등) 안내, plugin.json 설명의 "결제"(해당 기능 없음), 옮겨진 링크(console.anthropic.com, docs.anthropic.com 등) | README·가이드 페이지·매니페스트 수정 |

## 3. 검증 결과

스크립트와 코드는 SKILL.md의 코드 블록을 그대로 추출해 실행했다. 손으로 옮겨 쓴 코드가 아니라 스킬 파일 자체를 검증하기 위해서다.

| ID | 검증 | 결과 |
|---|---|---|
| V1 | `claude plugin validate .` / `claude plugin validate ./plugins/vibe-coder-kit --strict` | ✅ 둘 다 통과, 경고 0건 (수정 전: 마켓플레이스 description 누락 경고 1건) |
| V2 | 정적 점검 — 구형 모델 ID·옮겨진 링크·틀린 Node 버전 잔존, 강조 표현 수, frontmatter 파싱 | ✅ 잔존 0건 · 강조 표현 26 → 0 · 중복 검증("하네스") 언급 28 → 0 · frontmatter 8개 파싱 성공 |
| V3 | nextjs-init 전체 흐름 — `CLAUDE.md`("# my notes")·`.claude/`·사용자 git 커밋이 있는 폴더에서 A-1 → A-2 → 설치 → shadcn → 빌드 | ✅ 기존 `CLAUDE.md` 보존 + `@AGENTS.md` 추가 · git 기록은 사용자 커밋만 남음 · 임시 폴더 제거 · 컴포넌트 9개 · 빌드 통과 |
| V4 | env-setup → supabase-init → auth-setup → ai-chat-setup 코드를 한 프로젝트에 적용 후 빌드 | ✅ `.env.local` 무시·`.env.example` 추적 · 빌드 출력에 `ƒ Proxy (Middleware)` 표시 · 자리 표시자 상태와 실제 값 상태 모두 빌드 통과 · 빌드 후 `tsc` 통과 · 키 형식 검사 PLACEHOLDER/OK · 배포 키 감지 ONLY_PLACEHOLDER/HAS_REAL_KEYS · auth `[2/6]` 감지 PLACEHOLDER/OK/MISSING |
| V4-b | vibe-start 상태 감지 스크립트 | ✅ 원격 없음 → `github:false`, 원격 추가 → `true`, 배포 URL 기록 → `vercel:true`, 빈 폴더 → 전부 `false` |
| V5 | `claude -p "/vibe-coder-kit:vibe-start" --plugin-dir ./plugins/vibe-coder-kit` 실제 실행 | 아래 참고 |

사용한 패키지 버전: next 16.3.4, react 19.2.8, shadcn 4.21.0, @anthropic-ai/sdk 0.125.0, @supabase/ssr 0.12.7, @supabase/supabase-js 2.116.0

### V5 — 헤드리스 실행으로 동작 확인

**1차 (최소 폴더: `package.json`·`.env.local`·`.git`만 있음)** — ✅ 통과
- 플러그인이 로드되고 커맨드가 끝까지 실행됐다 (exit 0).
- 흐름을 지켰다: 위치 안내 → 계정 가이드(새 링크 platform.claude.com) → 현황 지도 → 추천 1개 → 전체 지도 → "준비되면 `/nextjs-init`…" 마무리.
- 선택 창(AskUserQuestion)을 띄울 수 없는 환경에서 텍스트 답장으로 대신 안내했다.
- 관찰: 감지 스크립트는 Next.js·환경변수를 ✅로 냈지만, 모델이 폴더에 앱 파일이 없는 것을 보고 `/nextjs-init`을 추천했다. 인위적으로 만든 폴더라 타당한 판단이다. `.gitignore`가 없어 `.env.local`이 보호되지 않는다는 점도 짚었다.
- 관찰: 실행한 컴퓨터의 전역 환경(커넥터 인증 상태, Vercel CLI 버전)에 대한 부가 메모가 붙었다. 한 번의 관찰이고 초보자 환경에서는 나오지 않을 가능성이 커서, 이것 때문에 규칙을 더 추가하지는 않았다.

**2차 (V3에서 만든 실제 Next.js 16 앱, `.env.local` 없음, GitHub 원격 없음)** — ✅ 통과
- 현황을 Next.js ✅ / 환경변수 ⬜ / Git & GitHub ⬜("컴퓨터 안에 git은 있지만 아직 GitHub에 안 올라갔어요")로 정확히 표시했다.
- 기대대로 `/vibe-coder-kit:env-setup` 하나만 추천하고, 이유를 초보자 말로 설명했다.
- "바로 시작할까요?" 질문을 띄울 수 없자 아무 설정도 시작하지 않고 "준비되면 입력하거나 말해 달라"로 마무리했다. 실행 뒤 폴더에 바뀐 파일이 없었다 (`vibe-coder-kit.json`도 만들지 않음).

## 4. 확인하지 못한 것

- Claude API 실제 호출: 이 환경에 API 키가 없어 SDK 타입 검사와 빌드로만 확인했다 (`claude-sonnet-5`, `output_config.effort`는 SDK 0.125.0 타입에 있다).
- Supabase 실제 로그인, Vercel 실제 배포: 계정 연동이 필요해서 코드 빌드와 프록시 인식까지만 확인했다.
- pnpm·bun 경로, Windows·Linux: macOS + npm으로만 실행했다.
- 대화형 질문(AskUserQuestion): 헤드리스 모드에서는 띄울 수 없어 V5에서는 대체 흐름만 확인했다.

## 5. 로컬 설치본

작성자 컴퓨터의 수동 설치본(커맨드 1개, 스킬 7개)을 v1.15.0으로 동기화했고, 저장소 파일과 같은지 `diff`로 확인했다. 이전 설치본은 따로 백업해 두었다.
