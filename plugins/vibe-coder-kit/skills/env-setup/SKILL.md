---
name: env-setup
description: "환경변수(.env) 파일을 안전하게 생성하는 스킬. API 키 유출 방지를 위해 .gitignore 설정과 .env.example 템플릿까지 한 번에 세팅. Use when user needs to set up environment variables or API keys."
skill_id: VCK-02
skill_name: env-setup
aliases:
  - env
  - env-init
  - 환경변수
  - dotenv
category: development
priority: high
version: 1.6.0
tags:
  - env
  - dotenv
  - security
  - api-keys
  - beginner
created_at: "2026-06-15"
updated_at: "2026-09-12"
author: ykpark
---

# 환경변수(.env) 세팅 스킬

API 키나 비밀번호 같은 민감한 정보를 코드에 직접 쓰지 않고 `.env.local` 파일에 보관하도록 세팅한다.
코드에 키를 직접 쓰면 GitHub에 올릴 때 키가 함께 공개되기 때문이다.

## 진행 방식

사용자는 코딩이 처음인 초보자다. 전문 용어는 풀어서 설명하고, 메시지는 짧고 분명하게 쓴다.
단계를 시작할 때 무엇을 하는지 한 문장으로 말하고, 끝나면 결과를 ✅/❌ 한 줄로 알려 준다.
이 스킬은 `.gitignore`, `.env.local`, `.env.example` 세 파일만 다룬다. 실제 키 값은 사용자가 파일에 직접 넣는다.
막히면 원인을 쉬운 말로 설명하고, 사용자가 할 다음 행동 하나를 알려 준다.

---

## 시작 메시지 (예시)

```
🔐 환경변수 세팅을 시작합니다.

API 키가 GitHub에 노출되는 사고를 막는 설정이에요.
다음 파일들을 만들어 드려요:

  .env.local      → 실제 API 키를 여기에 입력 (git에 올라가지 않음)
  .env.example    → 팀원/미래의 나를 위한 키 목록 템플릿
  .gitignore 수정 → .env 파일이 실수로 올라가지 않도록 차단
```

---

## [0/3] 프로젝트 위치 확인

이 스킬은 프로젝트 폴더(`package.json`이 있는 곳)에서 실행해야 한다.

```bash
node -e "const fs=require('fs'); console.log(fs.existsSync('package.json')?'OK':'NO_PROJECT')"
```

- `NO_PROJECT` → 아래처럼 안내하고 "지금 /nextjs-init을 실행할까요?"를 묻는다 (AskUserQuestion).
  ```
  아직 프로젝트가 없네요! 😊
  환경변수는 앱 폴더 안에 만들어야 안전하게 보호돼요.

  👉 /nextjs-init 으로 앱을 먼저 만든 뒤 다시 실행해 주세요.
  ```
- `OK` → 계속 진행

---

## Phase 0 — 사용할 서비스 확인

AskUserQuestion (multiSelect):

**Q. 어떤 서비스의 API 키를 사용할 예정인가요? (여러 개 선택 가능)**
- Supabase (데이터베이스 + 로그인)
- Anthropic (Claude AI)
- OpenAI
- 아직 모름 (빈 템플릿으로 생성)

선택에 따라 `.env.local`에 넣을 블록이 달라진다.

---

## [1/3] .gitignore 설정

```bash
node -e "
const fs=require('fs');
const envBlock='\n# 환경변수 파일 (git에 올리지 마세요)\n.env\n.env.local\n.env.*.local\n.env.development.local\n.env.test.local\n.env.production.local\n';
if(!fs.existsSync('.gitignore')){
  fs.writeFileSync('.gitignore', '# Next.js\n/.next/\n/out/\n\n# 의존성\n/node_modules/\n\n# 빌드\n/build\n'+envBlock+'\n# Vercel\n.vercel\n\n# TypeScript\n*.tsbuildinfo\nnext-env.d.ts\n');
  console.log('CREATED');
} else {
  const content=fs.readFileSync('.gitignore','utf8');
  // .env로 시작하는 무시 규칙이 이미 있으면 건너뛴다 (create-next-app 기본값 '.env*'도 여기에 해당)
  if(!/^\s*\.env/m.test(content)){
    fs.appendFileSync('.gitignore', envBlock);
    console.log('UPDATED');
  } else {
    console.log('ALREADY_OK');
  }
}
"
```

`CREATED` / `UPDATED` / `ALREADY_OK` 중 하나면 ✅.

---

## [2/3] .env.local 생성

Phase 0에서 고른 서비스의 블록만 모아 `.env.local`을 만든다 (Write 도구).
파일이 이미 있으면 덮어쓰지 않고 빠진 블록만 덧붙인다. 사용자가 이미 넣은 키를 지우지 않기 위해서다.

**Supabase:**
```
# Supabase (데이터베이스)
NEXT_PUBLIC_SUPABASE_URL=여기에_supabase_프로젝트_URL_입력
NEXT_PUBLIC_SUPABASE_ANON_KEY=여기에_supabase_publishable_key_입력
```

> 로그인(Supabase Auth)도 같은 URL·키를 쓴다. 변수 이름은 예전 버전과 호환되도록 `ANON_KEY`를 유지하고,
> 값에는 Supabase의 Publishable key(`sb_publishable_...`)를 넣는다. 예전 프로젝트의 anon key(`eyJ...`)도 동작한다.

**Anthropic:**
```
# Anthropic Claude AI
ANTHROPIC_API_KEY=여기에_anthropic_api_key_입력
```

**OpenAI:**
```
# OpenAI
OPENAI_API_KEY=여기에_openai_api_key_입력
```

**아무것도 선택 안 함:**
```
# 환경변수 파일
# 이 파일은 git에 올라가지 않습니다. 안전하게 API 키를 입력하세요.
# 예시: MY_API_KEY=값입력
```

이미 `.env.local`이 있을 때 빠진 블록만 덧붙이는 예 (Supabase):

```bash
node -e "
const fs=require('fs');
const existing=fs.existsSync('.env.local')?fs.readFileSync('.env.local','utf8'):'';
if(!existing.includes('NEXT_PUBLIC_SUPABASE_URL')){
  fs.appendFileSync('.env.local','\n# Supabase\nNEXT_PUBLIC_SUPABASE_URL=여기에_supabase_프로젝트_URL_입력\nNEXT_PUBLIC_SUPABASE_ANON_KEY=여기에_supabase_publishable_key_입력\n');
  console.log('ADDED:Supabase');
} else { console.log('SKIP:Supabase already exists'); }
"
```

---

## [3/3] .env.example 생성

`.env.local`의 값을 `your-value-here`로 바꾼 공개용 템플릿을 만든다:

```bash
node -e "
const fs=require('fs');
const env=fs.readFileSync('.env.local','utf8');
const example=env.split('\n').map(line=>{
  if(line.startsWith('#')||line.trim()===''||!line.includes('=')) return line;
  const key=line.split('=')[0];
  return key+'=your-value-here';
}).join('\n');
fs.writeFileSync('.env.example', example);
console.log('✅ PASS: .env.example 생성 완료');
"
```

### .env.example은 git에 올라가도록 예외 처리

`.env.example`은 공개용 템플릿이라 백업·공유되어야 한다. 그런데 create-next-app 기본 `.gitignore`의 `.env*` 규칙이
이 파일까지 막는다. `!.env.example` 예외를 넣어 이 파일만 추적되게 한다 (`.env.local`은 계속 무시된다).

```bash
node -e "
const fs=require('fs');
let g=fs.existsSync('.gitignore')?fs.readFileSync('.gitignore','utf8'):'';
if(!/^\s*!\.env\.example\s*$/m.test(g)){
  fs.appendFileSync('.gitignore','\n# 공개용 템플릿은 백업되도록 예외\n!.env.example\n');
  console.log('ADDED: !.env.example 예외');
} else { console.log('ALREADY_OK'); }
"
```

확인 (`.env.local`은 무시, `.env.example`은 추적되어야 정상):

```bash
node -e "
const { execSync } = require('child_process');
function ignored(f){ try{ execSync('git check-ignore '+f, {stdio:'pipe'}); return true; }catch{ return false; } }
const inGit = require('fs').existsSync('.git');
if(!inGit){ console.log('ℹ️ 아직 git 저장소 아님 — /git-flow 후 자동 적용됨'); process.exit(0); }
const localIgn = ignored('.env.local');
const exampleIgn = ignored('.env.example');
console.log((localIgn && !exampleIgn) ? '✅ PASS: .env.local 무시 · .env.example 추적' : '⚠️  확인 필요 (.env.local 무시='+localIgn+', .env.example 무시='+exampleIgn+')');
"
```

---

## 완료 메시지 (예시)

```
🔐 환경변수 세팅 완료!

✅ [1/3] .gitignore  — .env 차단 완료
✅ [2/3] .env.local  — API 키 입력 템플릿 생성
✅ [3/3] .env.example — 공개용 템플릿 생성

📝 지금 할 일:
  .env.local 파일을 열고 "여기에_XXX_입력" 부분에
  실제 API 키를 붙여 넣으세요. (키는 채팅창에 붙여 넣지 마세요)

⚠️  주의:
  .env.local 파일은 git에 올리면 안 돼요.
  .gitignore가 막아 주지만, 커밋 전에 한 번씩 확인하는 습관을 들이세요.

💡 코드에서 환경변수 쓰는 법:
  // NEXT_PUBLIC_ 로 시작하는 변수: 브라우저에서도 사용 가능
  const url = process.env.NEXT_PUBLIC_SUPABASE_URL

  // NEXT_PUBLIC_ 없는 변수: 서버에서만 사용 가능 (더 안전)
  const key = process.env.ANTHROPIC_API_KEY
```

---

## 오류 처리

| 상황 | 해결 |
|------|------|
| "package.json이 없습니다" | Next.js 프로젝트 폴더로 이동 후 재실행. `/nextjs-init`을 먼저 실행했는지 확인 |
| .env.local에 이미 값이 있음 | 기존 값 유지, 빠진 항목만 추가 — 덮어쓰지 않음 |
| .gitignore 쓰기 실패 | 현재 폴더에 쓰기 권한 확인: `node -e "require('fs').writeFileSync('test.tmp','ok'); require('fs').unlinkSync('test.tmp'); console.log('OK')"` |
