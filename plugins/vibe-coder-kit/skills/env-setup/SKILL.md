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
version: 1.5.0
tags:
  - env
  - dotenv
  - security
  - api-keys
  - beginner
created_at: "2026-06-15"
updated_at: "2026-06-15"
author: ykpark
---

# 환경변수(.env) 세팅 스킬

API 키, 비밀번호 같은 민감한 정보를 코드에 직접 쓰지 않고
`.env.local` 파일에 안전하게 보관하는 방법을 세팅합니다.

> ⚠️ 환경변수를 코드에 직접 쓰면 GitHub에 올라가서 API 키가 노출됩니다!
> 이 스킬이 그 문제를 방지해줍니다.

---

## 시작 메시지

```
🔐 환경변수 세팅을 시작합니다.

API 키가 GitHub에 노출되는 사고를 방지하는 설정입니다.
다음 파일들을 만들어 드립니다:

  .env.local      → 실제 API 키를 여기에 입력 (git에 올라가지 않음)
  .env.example    → 팀원/미래의 나를 위한 키 목록 템플릿
  .gitignore 수정 → .env 파일이 실수로 올라가지 않도록 차단
```

---

## [0/3] 프로젝트 위치 확인

이 스킬은 프로젝트 폴더(`package.json`이 있는 곳) 안에서 실행해야 합니다.

```bash
node -e "const fs=require('fs'); console.log(fs.existsSync('package.json')?'OK':'NO_PROJECT')"
```

- `NO_PROJECT` → 친절하게 안내:
  ```
  아직 프로젝트가 없네요! 😊
  환경변수는 앱 폴더 안에 만들어야 안전하게 보호돼요.

  👉 /nextjs-init 으로 앱을 먼저 만든 뒤 다시 실행해 주세요.
  ```
  그리고 "지금 /nextjs-init을 실행할까요?"를 물어본다 (AskUserQuestion).
- `OK` → 계속 진행

---

## Phase 0 — 사용자 확인

AskUserQuestion으로 확인:

**Q. 어떤 서비스의 API 키를 사용할 예정인가요? (여러 개 선택 가능)**
- Supabase (데이터베이스 + 로그인)
- Anthropic (Claude AI)
- OpenAI
- 아직 모름 (빈 템플릿으로 생성)

선택 결과에 따라 `.env.local` 내용을 다르게 생성한다.

---

## [1/3] .gitignore 설정

### 1-A. .gitignore 존재 확인 및 처리

```bash
node -e "
const fs=require('fs');
const envBlock='\n# 환경변수 파일 (절대 git에 올리지 마세요)\n.env\n.env.local\n.env.*.local\n.env.development.local\n.env.test.local\n.env.production.local\n';
if(!fs.existsSync('.gitignore')){
  fs.writeFileSync('.gitignore', '# Next.js\n/.next/\n/out/\n\n# 의존성\n/node_modules/\n\n# 빌드\n/build\n'+envBlock+'\n# Vercel\n.vercel\n\n# TypeScript\n*.tsbuildinfo\nnext-env.d.ts\n');
  console.log('CREATED');
} else {
  const content=fs.readFileSync('.gitignore','utf8');
  // .env, .env*, .env.local 등 .env로 시작하는 무시 규칙이 이미 있으면 건너뛴다
  // (create-next-app 기본 .gitignore는 '.env*' 글로브를 사용 → 이미 보호됨)
  if(!/^\s*\.env/m.test(content)){
    fs.appendFileSync('.gitignore', envBlock);
    console.log('UPDATED');
  } else {
    console.log('ALREADY_OK');
  }
}
"
```

### 1-B. 하네스 검증

```bash
node -e "
const fs=require('fs');
if(!fs.existsSync('.gitignore')){console.log('❌ FAIL: .gitignore 없음');process.exit(1)}
const content=fs.readFileSync('.gitignore','utf8');
console.log(content.includes('.env.local')?'✅ PASS: .env.local이 .gitignore에 포함됨':'❌ FAIL: .gitignore에 .env 차단 항목 없음');
"
```

---

## [2/3] .env.local 생성

Phase 0에서 선택한 서비스에 맞게 `.env.local` 파일을 생성한다.

**이미 존재하는 경우**: 기존 파일을 읽어 누락된 항목만 추가한다 (덮어쓰지 않음).

Phase 0에서 사용자가 선택한 서비스에 따라 아래에서 해당하는 블록만 골라 `.env.local` 파일에 Write 도구로 작성한다.

**선택된 서비스에 해당하는 항목만 포함해서 파일을 생성한다.**

**Supabase 포함 시:**
```
# Supabase (데이터베이스)
NEXT_PUBLIC_SUPABASE_URL=여기에_supabase_프로젝트_URL_입력
NEXT_PUBLIC_SUPABASE_ANON_KEY=여기에_supabase_anon_key_입력
```

> 로그인(Supabase Auth)도 위 Supabase URL·anon key를 그대로 사용합니다. 별도 키가 필요 없습니다.

**Anthropic 포함 시:**
```
# Anthropic Claude AI
ANTHROPIC_API_KEY=여기에_anthropic_api_key_입력
```

**OpenAI 포함 시:**
```
# OpenAI
OPENAI_API_KEY=여기에_openai_api_key_입력
```

**아무것도 선택 안 한 경우:**
```
# 환경변수 파일
# 이 파일은 git에 올라가지 않습니다. 안전하게 API 키를 입력하세요.
# 예시: MY_API_KEY=값입력
```

이미 `.env.local`이 있으면 기존 내용을 확인한 뒤 누락된 블록만 node -e appendFileSync로 추가한다:

```bash
node -e "
const fs=require('fs');
const existing=fs.existsSync('.env.local')?fs.readFileSync('.env.local','utf8'):'';
// 선택한 서비스의 key가 없으면 해당 블록을 append
// 예: Supabase를 선택했다면:
if(!existing.includes('NEXT_PUBLIC_SUPABASE_URL')){
  fs.appendFileSync('.env.local','\n# Supabase\nNEXT_PUBLIC_SUPABASE_URL=여기에_입력\nNEXT_PUBLIC_SUPABASE_ANON_KEY=여기에_입력\n');
  console.log('ADDED:Supabase');
} else { console.log('SKIP:Supabase already exists'); }
"
```

### 하네스 검증

```bash
node -e "const fs=require('fs'); console.log(fs.existsSync('.env.local')?'✅ PASS: .env.local 생성 완료':'❌ FAIL: .env.local 생성 실패')"
```

---

## [3/3] .env.example 생성

`.env.local`의 실제 값을 `your-value-here`로 바꾼 공개용 템플릿 생성:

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

### 3-B. .env.example은 git에 올라가도록 예외 처리 (중요!)

> `.env.example`은 **공개용 템플릿이라 백업·공유되어야** 한다. 그런데 `.gitignore`의
> `.env*` 글로브(create-next-app 기본값)가 이것까지 막아버린다. `!.env.example` 예외를
> 추가해 이 파일만 추적되게 한다. (`.env.local`은 계속 무시되어 안전)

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

검증 (`.env.local`은 무시, `.env.example`은 추적되어야 정상):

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

## 완료 메시지

```
🔐 환경변수 세팅 완료!

✅ [1/3] .gitignore  — .env 차단 완료
✅ [2/3] .env.local  — API 키 입력 템플릿 생성
✅ [3/3] .env.example — 공개용 템플릿 생성

📝 지금 해야 할 일:
  .env.local 파일을 열고 "여기에_XXX_입력" 부분에
  실제 API 키를 붙여넣으세요.

⚠️  절대 하면 안 되는 것:
  .env.local 파일을 git add 하지 마세요!
  .gitignore가 자동으로 막아주지만, 확인 습관을 들이세요.

💡 환경변수 사용 방법 (코드에서):
  // NEXT_PUBLIC_ 로 시작하는 변수: 브라우저에서도 사용 가능
  const url = process.env.NEXT_PUBLIC_SUPABASE_URL

  // NEXT_PUBLIC_ 없는 변수: 서버에서만 사용 가능 (더 안전)
  const key = process.env.ANTHROPIC_API_KEY
```

---

## 오류 처리

| 상황 | 해결 |
|------|------|
| "package.json이 없습니다" | Next.js 프로젝트 폴더로 이동 후 재실행. `/nextjs-init` 스킬을 먼저 실행했는지 확인 |
| .env.local에 이미 값이 있음 | 기존 값 유지, 누락 항목만 추가함 — 덮어쓰지 않음 |
| .gitignore 쓰기 실패 | 현재 폴더에 쓰기 권한 확인: `node -e "require('fs').writeFileSync('test.tmp','ok'); require('fs').unlinkSync('test.tmp'); console.log('OK')"` |
