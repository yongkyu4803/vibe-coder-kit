---
name: supabase-init
description: "Supabase 백엔드(데이터베이스 + 인증 + 파일저장)를 Next.js 프로젝트에 연결하는 스킬. 패키지 설치 → 환경변수 설정 → 클라이언트 파일 생성까지 자동 진행. Use when user wants to add a database, authentication, or file storage to their app."
skill_id: VCK-05
skill_name: supabase-init
aliases:
  - supabase
  - 수파베이스
  - database
  - db-setup
category: development
priority: high
version: 1.5.0
tags:
  - supabase
  - database
  - backend
  - baas
  - beginner
created_at: "2026-06-15"
updated_at: "2026-09-12"
author: ykpark
---

# Supabase 연결 스킬

Supabase는 데이터베이스 + 로그인 + 파일저장을 한 번에 제공하는 서비스다. 백엔드 서버를 직접 만들지 않아도 된다.
취미·연습 프로젝트는 무료 플랜으로 충분하고, 신용카드 없이 가입할 수 있다.

## 진행 방식

사용자는 코딩이 처음인 초보자다. 전문 용어는 풀어서 설명하고, 메시지는 짧고 분명하게 쓴다.
단계를 시작할 때 무엇을 하는지 한 문장으로 말하고, 끝나면 결과를 ✅/❌ 한 줄로 알려 준다.
이 스킬은 패키지 설치, 환경변수, 클라이언트 파일 생성, 테이블 안내까지만 한다. 로그인 기능은 `/auth-setup`이 맡는다.
막히면 원인을 쉬운 말로 설명하고, 사용자가 할 다음 행동 하나를 알려 준다.

---

## 시작 전 — Supabase 프로젝트 준비

vibe-start에서 계정을 기록해 뒀으면 먼저 확인한다:
```bash
node -e "const fs=require('fs');let a={};try{a=JSON.parse(fs.readFileSync('vibe-coder-kit.json','utf8')).accounts||{}}catch{};console.log(a.supabase===true?'HAVE':'UNKNOWN')"
```
- `HAVE` → "✅ Supabase 계정이 있다고 하셨죠. 가입은 건너뛰고 프로젝트 URL·키만 준비할게요."
- `UNKNOWN` → 아래 가입 안내를 보여 준다 (GitHub 계정이 있으면 "Continue with GitHub"가 가장 빠름)

사용자가 준비할 것:

```
1. https://supabase.com 접속 후 회원가입 (GitHub로 간편 가입 가능)
2. "New Project" 클릭
3. 프로젝트 이름 입력, 데이터베이스 비밀번호 설정, 리전 선택
   (리전은 Northeast Asia (Seoul) 권장)
4. 프로젝트 생성 완료 대기 (약 1~2분)
5. 프로젝트 화면 위쪽의 "Connect" 버튼 (또는 Project Settings → API Keys)에서 두 값을 복사:
   - Project URL      (https://xxxxxxxxxxxx.supabase.co)
   - Publishable key  (sb_publishable_ 로 시작 — 예전 프로젝트라면 eyJ로 시작하는 anon key도 돼요)
```

---

## 시작 메시지 (예시)

```
🗄️  Supabase 연결을 시작합니다.

진행 순서:
  [1/4] @supabase/supabase-js 패키지 설치
  [2/4] 환경변수(.env.local) 설정
  [3/4] Supabase 클라이언트 파일 생성
  [4/4] 다음 단계 안내
```

---

## Phase 0 — 프로젝트 확인 & 준비

### 0-A. Next.js 프로젝트가 있는지 확인

```bash
node -e "
const fs=require('fs');
if(!fs.existsSync('package.json')){ console.log('NO_PROJECT'); process.exit(0); }
const pkg=JSON.parse(fs.readFileSync('package.json','utf8'));
console.log(pkg.dependencies?.next?'OK_NEXTJS':'NO_NEXTJS');
"
```

- `NO_PROJECT` 또는 `NO_NEXTJS` → 아래처럼 안내하고 "지금 /nextjs-init을 실행할까요?"를 묻는다 (AskUserQuestion).
  ```
  아직 Next.js 프로젝트가 없네요! 😊
  Supabase를 연결하려면 먼저 앱이 있어야 해요.

  👉 /nextjs-init 을 먼저 실행해서 프로젝트를 만든 다음,
     이 스킬을 다시 실행해 주세요.
  ```
- `OK_NEXTJS` → 계속 진행

### 0-B. 패키지 매니저 자동 감지

nextjs-init에서 고른 패키지 매니저를 lock 파일로 알아내서 다시 묻지 않는다:

```bash
node -e "
const fs=require('fs');
let pm='npm';
if(fs.existsSync('pnpm-lock.yaml'))pm='pnpm';
else if(fs.existsSync('bun.lockb')||fs.existsSync('bun.lock'))pm='bun';
console.log('PM:'+pm);
"
```

---

## [1/4] 패키지 설치

**npm:**
```bash
npm install @supabase/supabase-js
```

**pnpm:**
```bash
pnpm add @supabase/supabase-js
```

**bun:**
```bash
bun add @supabase/supabase-js
```

설치된 버전 확인:

```bash
node -e "
const fs=require('fs');
const pkg=JSON.parse(fs.readFileSync('package.json','utf8'));
const v=pkg.dependencies?.['@supabase/supabase-js'];
console.log(v?'✅ PASS: @supabase/supabase-js '+v+' 설치 확인':'❌ FAIL: 패키지 없음');
"
```

---

## [2/4] 환경변수 설정

사용자에게 Project URL과 Publishable key를 붙여 넣어 달라고 한다. 두 값은 브라우저에 공개되는 값이라 채팅에 붙여 넣어도 괜찮다.

`.env.local`에 추가한다 (없으면 새로 생성). 변수 이름은 예전 버전과 호환되도록 `NEXT_PUBLIC_SUPABASE_ANON_KEY`를 쓴다:

```bash
node -e "
const fs=require('fs');
const url='[입력받은_URL]';
const key='[입력받은_KEY]';
const existing=fs.existsSync('.env.local')?fs.readFileSync('.env.local','utf8'):'';
if(!existing.includes('NEXT_PUBLIC_SUPABASE_URL')){
  fs.appendFileSync('.env.local','\n# Supabase\nNEXT_PUBLIC_SUPABASE_URL='+url+'\nNEXT_PUBLIC_SUPABASE_ANON_KEY='+key+'\n');
  console.log('ADDED');
} else { console.log('ALREADY_EXISTS: 기존 Supabase 설정 유지'); }
"
```

`ALREADY_EXISTS`인데 값이 `여기에_..._입력` 같은 자리 표시자라면, 사용자가 붙여 넣은 값으로 `.env.local`의 두 줄을 Edit 도구로 바꾼다.

---

## [3/4] Supabase 클라이언트 파일 생성

`src/lib/supabase.ts`를 만든다 (src가 없으면 `lib/supabase.ts`):

```bash
node -e "
const fs=require('fs');
const dir=fs.existsSync('src')?'src/lib':'lib';
fs.mkdirSync(dir,{recursive:true});
const content=[
  \"import { createClient } from '@supabase/supabase-js'\",
  '',
  'const supabaseUrl = process.env.NEXT_PUBLIC_SUPABASE_URL!',
  'const supabaseAnonKey = process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!',
  '',
  'export const supabase = createClient(supabaseUrl, supabaseAnonKey)',
  '',
].join('\n');
fs.writeFileSync(dir+'/supabase.ts', content);
console.log('DONE:'+dir+'/supabase.ts');
"
```

---

## [4/4] 다음 단계 안내

연결 코드는 준비됐다. 실제로 데이터를 저장하고 읽으려면 테이블이 있어야 한다.

### 테이블 만들기

```
1. https://supabase.com 대시보드 접속
2. 왼쪽 메뉴 → Table Editor → "New Table" 클릭
3. 테이블 이름 입력 (예: todos, posts)
4. 컬럼 추가 (id, created_at은 자동 생성됨):
   - 원하는 컬럼 이름 입력 (예: title text)
5. "Save" 클릭
```

### Row Level Security (RLS) — 가장 흔한 함정

Supabase는 테이블마다 RLS(보안 규칙)가 기본으로 켜져 있다. 규칙을 만들지 않으면 코드에서 데이터를 읽어도
빈 배열 `[]`이 돌아온다. 연결이 안 된 게 아니라 규칙이 막은 것이라고 사용자에게 설명한다.

개발 중 빠르게 테스트하려면 (보안 규칙 임시 비활성화):
```
방법 1 (대시보드 UI):
  Supabase 대시보드 → Table Editor
  → 테이블 클릭 → 우측 상단 "RLS enabled" 토글 → 비활성화

방법 2 (SQL 에디터):
  Supabase 대시보드 → SQL Editor → 아래 쿼리 실행:
  ALTER TABLE 테이블명 DISABLE ROW LEVEL SECURITY;
```

RLS를 끈 채로 배포하면 누구나 데이터를 읽고 지울 수 있으니, 배포 전에는 RLS 정책을 설정하라고 안내한다.
→ 공식 문서: https://supabase.com/docs/guides/database/postgres/row-level-security

### 코드 사용 예시

```typescript
import { supabase } from '@/lib/supabase'

// 데이터 읽기
const { data, error } = await supabase.from('todos').select('*')
if (error) console.error('오류:', error.message)
else console.log('데이터:', data)

// 데이터 추가
await supabase.from('todos').insert({ title: '새 할 일' })

// 데이터 삭제
await supabase.from('todos').delete().eq('id', 1)
```

---

## 완료 메시지 (예시)

```
🗄️  Supabase 연결 완료!

✅ [1/4] @supabase/supabase-js 설치
✅ [2/4] 환경변수 설정 (.env.local)
✅ [3/4] 클라이언트 파일 생성 (src/lib/supabase.ts)
✅ [4/4] 다음 단계 안내 완료

⚠️  잊지 마세요:
  1. 개발 서버가 켜져 있었다면 재시작하세요
     (Ctrl+C로 끄고 다시 npm run dev — 새 환경변수는 재시작해야 적용돼요)
  2. Supabase 대시보드에서 테이블을 먼저 만들어야 해요
  3. 쿼리 결과가 빈 배열이면 RLS 설정을 확인하세요

💡 사용 방법:
  import { supabase } from '@/lib/supabase'
  const { data } = await supabase.from('테이블명').select('*')

📚 공식 문서: https://supabase.com/docs
```
