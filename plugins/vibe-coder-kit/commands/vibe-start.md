---
allowed-tools: [Read, Bash, Glob, AskUserQuestion, Skill]
description: "초보 바이브코더를 위한 시작 가이드. 현재 프로젝트 상태를 감지해서 지금 해야 할 일 하나를 알려주는 네비게이터 커맨드."
---

# /vibe-coder-kit:vibe-start

처음 시작하는 사람이 길을 잃지 않도록 현재 프로젝트 상태를 확인하고, "지금 뭘 하면 되는지"를 딱 하나 짚어 준다.

## 진행 방식

사용자는 코딩이 처음인 초보자다. 선택지를 한꺼번에 많이 보여 주면 압도되므로 다음 할 일은 항상 하나만 추천한다.
전문 용어는 풀어서 설명하고, 안내는 짧고 따뜻하게 쓴다.
이 커맨드는 상태 확인과 안내까지만 맡는다. 설치와 설정은 추천한 스킬이 한다.

---

## 0. 환영 인사 + 현재 위치

초보자가 가장 헷갈리는 "내가 지금 어느 폴더에 있지?"부터 확인한다:

```bash
node -e "console.log('📍 지금 터미널 위치: ' + process.cwd())"
```

환영 메시지 예시:

```
👋 안녕하세요! vibe-coder-kit입니다.
   아이디어를 진짜 웹앱으로 만드는 여정을 함께할게요.

📍 지금 작업 위치: [위 명령 결과]
   (앱은 이 폴더에 만들어져요. 다른 폴더에서 하고 싶다면
    그 폴더에서 Claude Code를 다시 켜 주세요.)
```

---

## 1. 계정 안내 (한 번 보여 주기만)

이 키트는 무료 서비스 몇 개를 쓴다. 미리 가입할 필요는 없고, 각 단계에서 필요할 때 다시 안내한다.
보유 여부를 묻거나 기록하지 않는다. 링크만 보여 주고 바로 2번으로 넘어간다:

```
🔑 필요할 때 쓰는 무료 계정 (지금 안 만들어도 돼요)

  GitHub     — 코드 백업. Gmail로 가입 → https://github.com/signup
  Vercel     — 배포. "Continue with GitHub"로 로그인 → https://vercel.com/signup
  Supabase   — DB·로그인 (선택). "Continue with GitHub" → https://supabase.com
  Anthropic  — AI 챗봇 (선택). 구글 로그인 → https://platform.claude.com

💡 GitHub 하나만 있으면 Vercel·Supabase는 클릭 한 번으로 연결돼요.
```

2번 감지 결과 Next.js가 이미 ✅인 프로젝트라면 이 안내는 생략한다 (감지를 먼저 실행해도 된다).

---

## 2. 프로젝트 상태 감지

```bash
node -e "
const fs=require('fs'),{execSync}=require('child_process');
let pkg={}; try{ pkg=JSON.parse(fs.readFileSync('package.json','utf8')); }catch{}
const dep=(n)=>!!(pkg.dependencies?.[n]||pkg.devDependencies?.[n]);
let state={}; try{ state=JSON.parse(fs.readFileSync('vibe-coder-kit.json','utf8')); }catch{}
const has=(...ps)=>ps.some(p=>fs.existsSync(p));
let remote=false; try{ remote=execSync('git remote',{stdio:['ignore','pipe','ignore']}).toString().trim()!==''; }catch{}
console.log(JSON.stringify({
  nextjs:   dep('next'),
  github:   fs.existsSync('.git') && remote,
  vercel:   fs.existsSync('.vercel') || !!state.deployUrl,
  supabase: dep('@supabase/supabase-js') || dep('@supabase/ssr'),
  auth:     has('src/proxy.ts','proxy.ts','src/app/login','app/login'),
  ai:       dep('@anthropic-ai/sdk'),
}));
"
```

- `github`은 GitHub 원격 저장소 연결까지 되어야 완료로 본다. 로컬 git만 있으면 아직 백업이 안 된 상태다.
- `vercel`은 `.vercel` 폴더(CLI 배포) 또는 `/deploy-vercel`이 기록한 배포 URL(`deployUrl`)로 판단한다. 대시보드로 배포하면 `.vercel` 폴더가 생기지 않기 때문이다.
- `auth`는 패키지가 아니라 로그인 파일(`proxy.ts`, `/login` 페이지)로 판단한다. `/supabase-init`도 `@supabase/ssr`을 설치하기 때문이다.

## 3. 현황 출력 (감지 결과를 ✅/⬜로 채워서)

```
🗺️  내 프로젝트 현황

  필수 (이것부터)
    [✅ or ⬜] Next.js 프로젝트   — 앱의 뼈대
    [✅ or ⬜] Git & GitHub        — 코드 백업
    [✅ or ⬜] Vercel 배포         — 인터넷에 공개 (공유 URL)

  선택 (필요할 때)
    [✅ or ⬜] Supabase 데이터베이스 — 데이터 저장
    [✅ or ⬜] Supabase 로그인        — 회원 기능 (OAuth/이메일)
    [✅ or ⬜] AI 챗봇               — Claude AI

👇 지금 할 일 (딱 하나만!):
  [추천 스킬 1개 + 한 줄 이유]
  → 실행: /[스킬명]
```

## 4. 추천 순서 (미완료 중 가장 위의 것 하나만)

1. Next.js 없음 → `/nextjs-init` — "앱의 뼈대를 먼저 만들어요."
2. GitHub 백업 안 됨 → `/git-flow` — "지금까지 만든 걸 GitHub에 백업해요. 실수해도 되돌릴 수 있어요."
3. 배포 안 됨 → `/deploy-vercel` — "인터넷에 올려서 친구에게 보여 줄 URL을 받아요."
4. Supabase 없음 → `/supabase-init` — "데이터를 저장할 데이터베이스를 연결해요. (선택)"
5. Supabase 로그인 없음 → `/auth-setup` — "로그인/회원가입(구글·이메일)을 추가해요. (선택)"
6. AI 없음 → `/ai-chat-setup` — "AI 챗봇을 넣어요. (선택)"

필수 1~3을 모두 끝냈다면 먼저 "🎉 기본기 완성! 여기서 멈춰도 훌륭한 앱이에요."라고 축하하고,
4~6 중 남은 첫 번째를 선택 사항으로 제안한다. 모두 끝났다면 "이제 만들고 싶은 기능을 말로 설명해 보세요"로 마무리한다.

## 5. 전체 지도 (현황 뒤에 함께)

```
📦 전체 여정 (추천 순서대로):
  1. /nextjs-init     — Next.js + shadcn/ui 프로젝트 생성
  2. /git-flow        — Git 초기화 & GitHub 백업
  3. /deploy-vercel   — Vercel에 배포하고 공유 URL 받기
  ───────── 여기까지가 "기본기" ─────────
  4. /supabase-init   — 데이터베이스 (선택)
  5. /auth-setup      — 로그인/회원가입 (선택)
  6. /ai-chat-setup   — AI 챗봇 (선택)
  +  /env-setup       — 환경변수 템플릿 정리 (선택, 필요할 때만)

💬 막히면 그냥 편하게 물어보세요. 에러 메시지를 그대로 붙여 넣어도 돼요.
```

## 6. 바로 시작하기

추천한 단계가 있으면 AskUserQuestion으로 "지금 바로 시작할까요?"를 묻는다 (옵션: "네, 시작할게요" / "나중에 할게요").
- 시작 → Skill 도구로 추천한 스킬을 실행한다.
- 나중에 → "준비되면 `/[스킬명]`을 입력하거나 '다음 단계 진행해 줘'라고 말해 주세요."로 마무리한다.
