---
name: env-setup
description: "(선택) 환경변수(.env) 파일을 정리하는 스킬. .gitignore 보호 확인, API 키 입력용 .env.local, 공유용 .env.example 템플릿을 만든다. Use when user wants to set up environment variables, an .env file, or an .env.example template."
---

# 환경변수(.env) 세팅 스킬 (선택)

API 키나 비밀번호 같은 민감한 정보를 코드에 직접 쓰지 않고 `.env.local` 파일에 보관하도록 세팅한다.
코드에 키를 직접 쓰면 GitHub에 올릴 때 키가 함께 공개되기 때문이다.

필수 단계는 아니다. `/nextjs-init`이 만든 `.gitignore`는 이미 `.env*` 파일을 막고 있고,
키가 필요한 스킬(`/supabase-init`, `/ai-chat-setup`)은 `.env.local`에 필요한 줄을 스스로 추가한다.
사용자가 환경변수를 직접 정리하고 싶거나 `.env.example` 템플릿이 필요할 때 쓴다.

## 진행 방식

사용자는 코딩이 처음인 초보자다. 전문 용어는 풀어서 설명하고, 메시지는 짧고 분명하게 쓴다.
단계를 시작할 때 무엇을 하는지 한 문장으로 말하고, 끝나면 결과를 ✅/❌ 한 줄로 알려 준다.
이 스킬은 `.gitignore`, `.env.local`, `.env.example` 세 파일만 다룬다. 실제 키 값은 사용자가 파일에 직접 넣는다.
막히면 원인을 쉬운 말로 설명하고, 사용자가 할 다음 행동 하나를 알려 준다.

---

## [0/3] 프로젝트 위치 확인

이 스킬은 프로젝트 폴더(`package.json`이 있는 곳)에서 실행해야 한다. 없으면 "환경변수는 앱 폴더 안에 만들어야 보호돼요.
`/nextjs-init`으로 앱을 먼저 만들어 주세요"라고 안내하고, 지금 실행할지 AskUserQuestion으로 묻는다.

## Phase 0 — 사용할 서비스 확인

AskUserQuestion (multiSelect):

**Q. 어떤 서비스의 API 키를 사용할 예정인가요? (여러 개 선택 가능)**
- Supabase (데이터베이스 + 로그인)
- Anthropic (Claude AI)
- OpenAI
- 아직 모름 (빈 템플릿으로 생성)

---

## [1/3] .gitignore 확인

```bash
node -e "
const fs=require('fs');
const g=fs.existsSync('.gitignore')?fs.readFileSync('.gitignore','utf8'):'';
let add='';
// .env로 시작하는 무시 규칙이 없으면 추가 (create-next-app 기본값 '.env*'가 있으면 건너뜀)
if(!/^\s*\.env/m.test(g)) add+='\n# 환경변수 파일 (git에 올리지 마세요)\n.env*\n';
// 공개용 템플릿 .env.example은 백업되도록 예외
if(!/^\s*!\.env\.example\s*$/m.test(g)) add+='\n# 공개용 템플릿은 백업되도록 예외\n!.env.example\n';
if(add){ fs.appendFileSync('.gitignore', add); console.log('UPDATED'); } else console.log('ALREADY_OK');
"
```

`UPDATED` / `ALREADY_OK`면 ✅.

---

## [2/3] .env.local 생성

Phase 0에서 고른 서비스의 블록만 모아 `.env.local`을 만든다.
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

---

## [3/3] .env.example 생성

`.env.local`의 값을 `your-value-here`로 바꾼 공개용 템플릿을 만든다:

```bash
node -e "
const fs=require('fs');
const env=fs.readFileSync('.env.local','utf8');
const example=env.split('\n').map(line=>{
  if(line.startsWith('#')||line.trim()===''||!line.includes('=')) return line;
  return line.split('=')[0]+'=your-value-here';
}).join('\n');
fs.writeFileSync('.env.example', example);
console.log('✅ PASS: .env.example 생성 완료');
"
```

git 저장소가 이미 있으면 보호가 제대로 걸렸는지 확인한다 (`.env.local`은 무시, `.env.example`은 추적되어야 정상):

```bash
git check-ignore -q .env.local && echo "LOCAL_IGNORED"; git check-ignore -q .env.example || echo "EXAMPLE_TRACKED"
```

둘 다 출력되면 ✅. git 저장소가 아직 없으면 이 확인은 `/git-flow`가 커밋 전에 한다.

---

## 완료 메시지 (예시)

```
🔐 환경변수 세팅 완료!

✅ [1/3] .gitignore  — .env 파일 차단 확인
✅ [2/3] .env.local  — API 키 입력 자리 생성
✅ [3/3] .env.example — 공개용 템플릿 생성

📝 지금 할 일:
  .env.local 파일을 열고 "여기에_XXX_입력" 부분에
  실제 API 키를 붙여 넣으세요. (키는 채팅창에 붙여 넣지 마세요)

💡 코드에서 환경변수 쓰는 법:
  // NEXT_PUBLIC_ 로 시작하는 변수: 브라우저에서도 사용 가능 (공개돼도 되는 값만)
  const url = process.env.NEXT_PUBLIC_SUPABASE_URL

  // NEXT_PUBLIC_ 없는 변수: 서버에서만 사용 가능 (비밀 키는 여기에)
  const key = process.env.ANTHROPIC_API_KEY
```
