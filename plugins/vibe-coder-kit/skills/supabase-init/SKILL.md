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
version: 1.4.0
tags:
  - supabase
  - database
  - backend
  - baas
  - beginner
created_at: "2026-06-15"
updated_at: "2026-06-15"
author: ykpark
---

# Supabase 연결 스킬

Supabase는 데이터베이스 + 로그인 + 파일저장을 한 번에 제공하는 서비스입니다.
백엔드 서버를 직접 만들 필요 없이 바로 사용할 수 있습니다.

> 💚 **무료로 시작 가능**: 취미·연습 프로젝트는 무료 플랜으로 충분합니다.
> 신용카드 없이 가입할 수 있어요.

---

## 시작 전 — Supabase 프로젝트 준비

> vibe-start에서 계정을 기록해 뒀으면 그 결과를 먼저 확인한다 (없으면 그냥 아래 안내):
> ```bash
> node -e "const fs=require('fs');let a={};try{a=JSON.parse(fs.readFileSync('vibe-coder-kit.json','utf8')).accounts||{}}catch{};console.log(a.supabase===true?'HAVE':'UNKNOWN')"
> ```
> - `HAVE` → "✅ Supabase 계정이 있다고 하셨죠. 가입은 건너뛰고 프로젝트 URL·키만 준비할게요."
> - `UNKNOWN` → 아래 가입 안내를 그대로 보여준다. (GitHub 계정이 있으면 "GitHub로 계속하기"가 가장 빠름)

이 스킬 실행 전에 아래를 미리 준비해야 합니다:

```
1. https://supabase.com 접속 후 회원가입 (GitHub로 간편 가입 가능)
2. "New Project" 클릭
3. 프로젝트 이름 입력, 데이터베이스 비밀번호 설정, 리전 선택
   (리전은 Northeast Asia 또는 Seoul 권장)
4. 프로젝트 생성 완료 대기 (약 1~2분)
5. 왼쪽 메뉴 → Settings → API 에서 아래 두 값을 복사:
   - Project URL  (https://xxxxxxxxxxxx.supabase.co)
   - anon public key (eyJ로 시작하는 긴 문자열)
```

준비됐으면 스킬을 실행합니다.

---

## 시작 메시지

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

- `NO_PROJECT` 또는 `NO_NEXTJS` → 차갑게 멈추지 말고 친절하게 안내:
  ```
  아직 Next.js 프로젝트가 없네요! 😊
  Supabase를 연결하려면 먼저 앱이 있어야 해요.

  👉 /nextjs-init 을 먼저 실행해서 프로젝트를 만든 다음,
     이 스킬을 다시 실행해 주세요.
  ```
  그리고 사용자에게 "지금 /nextjs-init을 실행할까요?"를 물어본다 (AskUserQuestion).
- `OK_NEXTJS` → 계속 진행

### 0-B. 패키지 매니저 자동 감지 (다시 묻지 않음)

```bash
node -e "
const fs=require('fs');
let pm='npm';
if(fs.existsSync('pnpm-lock.yaml'))pm='pnpm';
else if(fs.existsSync('bun.lockb')||fs.existsSync('bun.lock'))pm='bun';
console.log('PM:'+pm);
"
```

감지된 패키지 매니저(`PM`)를 이후 설치 명령에 사용한다.
nextjs-init에서 이미 정한 것을 자동으로 따라가므로 다시 물어보지 않는다.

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

### 하네스 검증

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

AskUserQuestion으로 두 값을 입력받는다:
- Supabase Project URL (https://xxxx.supabase.co)
- Supabase anon key (eyJ...)

`.env.local`에 추가 (없으면 새로 생성):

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

### 하네스 검증

```bash
node -e "
const fs=require('fs');
if(!fs.existsSync('.env.local')){console.log('❌ FAIL: .env.local 없음'); process.exit(1)}
const env=fs.readFileSync('.env.local','utf8');
const hasUrl=env.includes('NEXT_PUBLIC_SUPABASE_URL=');
const hasKey=env.includes('NEXT_PUBLIC_SUPABASE_ANON_KEY=');
console.log((hasUrl&&hasKey)?'✅ PASS: Supabase 환경변수 설정 완료':'❌ FAIL: 환경변수 누락');
"
```

---

## [3/4] Supabase 클라이언트 파일 생성

`src/lib/supabase.ts` 생성 (src 없으면 `lib/supabase.ts`):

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

### 하네스 검증

```bash
node -e "
const fs=require('fs');
const path=fs.existsSync('src/lib/supabase.ts')?'src/lib/supabase.ts':fs.existsSync('lib/supabase.ts')?'lib/supabase.ts':null;
console.log(path?'✅ PASS: '+path+' 생성 완료':'❌ FAIL: 클라이언트 파일 없음');
"
```

---

## [4/4] 다음 단계 안내

Supabase 연결 코드가 준비됐습니다.
실제로 데이터를 저장하고 읽으려면 테이블을 만들어야 합니다.

### 테이블 만들기 (필수)

```
1. https://supabase.com 대시보드 접속
2. 왼쪽 메뉴 → Table Editor → "New Table" 클릭
3. 테이블 이름 입력 (예: todos, posts)
4. 컬럼 추가 (id, created_at은 자동 생성됨):
   - 원하는 컬럼 이름 입력 (예: title text)
5. "Save" 클릭
```

### ⚠️ Row Level Security (RLS) — 가장 흔한 함정

> Supabase는 기본적으로 RLS(보안 규칙)가 켜져 있습니다.
> 규칙을 설정하지 않으면 코드에서 데이터를 읽어도 **빈 배열 `[]`** 이 돌아옵니다.
> "연결이 안 됐나?" 싶지만 사실 연결은 됐고 규칙이 막은 것입니다.

**개발 중 빠르게 테스트하려면** (보안 규칙 임시 비활성화):
```
방법 1 (대시보드 UI):
  Supabase 대시보드 → Table Editor
  → 테이블 클릭 → 우측 상단 "RLS enabled" 토글 → 비활성화

방법 2 (SQL 에디터):
  Supabase 대시보드 → SQL Editor → 아래 쿼리 실행:
  ALTER TABLE 테이블명 DISABLE ROW LEVEL SECURITY;
```

**배포 전에는** 반드시 RLS 정책을 올바르게 설정해야 합니다.
→ 공식 문서: https://supabase.com/docs/guides/auth/row-level-security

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

## 완료 메시지

```
🗄️  Supabase 연결 완료!

✅ [1/4] @supabase/supabase-js 설치
✅ [2/4] 환경변수 설정 (.env.local)
✅ [3/4] 클라이언트 파일 생성 (src/lib/supabase.ts)
✅ [4/4] 다음 단계 안내 완료

⚠️  잊지 마세요:
  1. 개발 서버가 켜져 있었다면 반드시 재시작하세요!
     (Ctrl+C로 끄고 다시 npm run dev — 새 환경변수는 재시작해야 적용됨)
  2. Supabase 대시보드에서 테이블을 먼저 만들어야 합니다
  3. 쿼리 결과가 빈 배열이면 RLS 설정을 확인하세요

💡 사용 방법:
  import { supabase } from '@/lib/supabase'
  const { data } = await supabase.from('테이블명').select('*')

📚 공식 문서: https://supabase.com/docs
```
