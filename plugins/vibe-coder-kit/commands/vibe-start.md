---
allowed-tools: [Read, Bash, Glob, AskUserQuestion]
description: "초보 바이브코더를 위한 시작 가이드. 계정 준비를 안내하고, 현재 프로젝트 상태를 감지해서 다음에 해야 할 일을 알려주는 네비게이터 커맨드."
---

# /vibe-coder-kit:vibe-start

처음 시작하는 분도 길을 잃지 않도록, 현재 상태를 분석하고 "지금 뭘 하면 되는지"를 딱 하나 짚어줍니다.

## 실행 시 동작

### 0. 환영 인사 + 현재 위치 안내

먼저 따뜻하게 맞이하고, 초보자가 가장 헷갈리는 "내가 지금 어느 폴더에 있지?"를 해결해준다:

```bash
node -e "console.log('📍 지금 터미널 위치: ' + process.cwd())"
```

아래 환영 메시지를 출력한다:

```
👋 안녕하세요! vibe-coder-kit입니다.
   아이디어를 진짜 웹앱으로 만드는 여정을 함께할게요.

📍 지금 작업 위치: [위 명령 결과]
   (이 폴더가 맞는지 한 번 확인해 주세요. 아니어도 괜찮아요 —
    /nextjs-init이 새 폴더 만드는 것부터 도와드려요.)
```

### 0.5 계정 준비 확인 (선택 — 건너뛰어도 됨)

> 이 키트는 무료 서비스 몇 개(GitHub·Vercel·Supabase·Anthropic)를 씁니다.
> **미리 가입할 필요는 없지만**, 한 번에 준비해두면 이후가 훨씬 매끄럽습니다.
> 핵심은 **GitHub을 "열쇠"로** 쓰는 것 — GitHub 하나면 Vercel·Supabase는 클릭 한 번에 연결됩니다.

**A. 이미 기록된 계정 상태가 있으면 먼저 읽는다:**

```bash
node -e "
const fs=require('fs');
let a={};
try{ a=JSON.parse(fs.readFileSync('vibe-coder-kit.json','utf8')).accounts||{}; }catch{}
console.log(Object.keys(a).length? '기록됨: '+JSON.stringify(a) : 'NO_RECORD');
"
```
- `NO_RECORD` → 아래 안내 + 질문 진행
- 이미 기록이 있으면 → 현황만 보여주고 "변경하려면 다시 골라주세요"로 질문 진행(병합 저장)

**B. 계정 가이드를 출력한다 (그대로):**

```
🔑 계정 하나로 시작하기 (구글 계정 권장)

  1. GitHub      — Gmail로 가입 → 코드 백업 + Vercel·Supabase 로그인의 '열쇠'
                   가입: https://github.com/signup
  2. Vercel      — "Continue with GitHub" → 배포 (무료)
                   가입: https://vercel.com/signup
  3. Supabase    — "Continue with GitHub" → DB·로그인 (선택, 무료)
                   가입: https://supabase.com
  4. Anthropic   — 구글 로그인 → AI 챗봇 (선택)
                   가입: https://console.anthropic.com

💡 GitHub 하나만 만들어두면 Vercel·Supabase는 따로 가입할 필요가 없어요.
   지금 안 만들어도 됩니다 — 각 단계에서 필요할 때 다시 안내해드려요.
```

**C. AskUserQuestion으로 보유 계정을 물어본다** (multiSelect):
질문: "이미 가지고 있는 계정을 모두 골라주세요 (없으면 '아직 없음')"
옵션: GitHub / Vercel / Supabase / Anthropic / 아직 없음 (나중에 할게요)

**D. 선택 결과를 `vibe-coder-kit.json`에 병합 저장한다** (선택된 키만 true, 기존 보존):

```bash
node -e "
const fs=require('fs');
const selected=[/* 예: 'github','vercel' — 사용자가 고른 것만. '아직 없음'이면 빈 배열 */];
const f='vibe-coder-kit.json';
let data={version:1,accounts:{}};
try{ data=JSON.parse(fs.readFileSync(f,'utf8')); data.accounts=data.accounts||{}; }catch{}
for(const k of ['github','vercel','supabase','anthropic']){
  if(selected.includes(k)) data.accounts[k]=true;
  else if(!(k in data.accounts)) data.accounts[k]=false;
}
data.version=1; data.updatedAt=new Date().toISOString();
fs.writeFileSync(f, JSON.stringify(data,null,2)+'\n');
console.log('SAVED: '+JSON.stringify(data.accounts));
"
```

그리고 `.gitignore`가 있으면 이 상태 파일을 무시 목록에 추가한다 (비밀은 아니지만 정리용):

```bash
node -e "
const fs=require('fs');
if(fs.existsSync('.gitignore')){
  const g=fs.readFileSync('.gitignore','utf8');
  if(!/^\s*vibe-coder-kit\.json\s*$/m.test(g)){
    fs.appendFileSync('.gitignore','\n# vibe-coder-kit 상태 파일\nvibe-coder-kit.json\n');
    console.log('gitignore 추가');
  } else { console.log('gitignore OK'); }
} else { console.log('gitignore 없음 — 생략'); }
"
```

**E. 준비 현황을 보여준다** (보유=✅, 미보유=⬜ + 가입 링크). 미보유가 있어도
"지금 안 해도 각 단계에서 안내해드려요"로 마무리하고 다음(1번)으로 넘어간다.

---

### 1. 프로젝트 상태 감지

```bash
node -e "
const fs=require('fs');
const dep=(name)=>{ try{ const p=JSON.parse(fs.readFileSync('package.json','utf8')); return !!(p.dependencies?.[name]||p.devDependencies?.[name]); }catch{return false} };
const checks={
  nextjs:   dep('next'),
  git:      fs.existsSync('.git'),
  env:      fs.existsSync('.env.local'),
  vercel:   fs.existsSync('.vercel'),
  supabase: dep('@supabase/supabase-js'),
  auth:     dep('@supabase/ssr'),
  ai:       dep('@anthropic-ai/sdk'),
};
console.log(JSON.stringify(checks));
"
```

### 2. 현황 출력 (감지 결과를 ✅/⬜로 채워서)

```
🗺️  내 프로젝트 현황

  필수 (이것부터)
    [✅ or ⬜] Next.js 프로젝트   — 앱의 뼈대
    [✅ or ⬜] 환경변수 보안       — API 키 보호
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

### 3. 추천 우선순위 로직 (미완료 중 가장 위에 있는 것 하나만 추천)

1. Next.js 없음 → `/nextjs-init` — "앱의 뼈대를 먼저 만들어요. 폴더 생성부터 도와드려요."
2. 환경변수 없음 → `/env-setup` — "API 키가 새어나가지 않게 안전장치를 만들어요."
3. Git 없음 → `/git-flow` — "지금까지 만든 걸 백업해요. 실수해도 되돌릴 수 있어요."
4. Vercel 없음 → `/deploy-vercel` — "인터넷에 올려서 친구에게 보여줄 URL을 받아요."
5. Supabase 없음 → `/supabase-init` — "데이터를 저장할 데이터베이스를 연결해요. (선택)"
6. Supabase 로그인 없음 → `/auth-setup` — "Supabase로 로그인/회원가입(구글·이메일)을 추가해요. (선택)"
7. AI 없음 → `/ai-chat-setup` — "AI 챗봇을 넣어요. (선택)"
8. 필수 4개 모두 완료 → "🎉 기본기 완성! 여기서 멈춰도 훌륭한 앱이에요. 선택 기능을 더하거나 바로 개발을 시작하세요."

> 핵심 원칙: 한 번에 **하나만** 추천한다. 초보자가 여러 선택지에 압도되지 않도록.
> 1~4번(필수)을 먼저 끝내도록 유도하고, 5~7번은 "선택"임을 분명히 한다.

### 4. 전체 지도 (현황 출력 뒤 항상 함께)

```
📦 전체 여정 (추천 순서대로):
  0. (선택) 계정 준비  — GitHub 하나 만들면 Vercel·Supabase까지 해결 (위 안내 참고)
  1. /nextjs-init     — Next.js + shadcn/ui 프로젝트 생성
  2. /env-setup       — 환경변수(.env) 안전하게 세팅
  3. /git-flow        — Git 초기화 & GitHub 백업
  4. /deploy-vercel   — Vercel에 배포하고 공유 URL 받기
  ───────── 여기까지가 "기본기" ─────────
  5. /supabase-init   — 데이터베이스 (선택)
  6. /auth-setup      — 로그인/회원가입 (선택)
  7. /ai-chat-setup   — AI 챗봇 (선택)

💬 막히면 그냥 편하게 물어보세요. 에러 메시지를 그대로 붙여넣어도 돼요.
```
