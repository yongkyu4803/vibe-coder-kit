---
name: auth-setup
description: "Supabase Auth로 Next.js 앱에 로그인/회원가입(구글 OAuth + 이메일 매직링크)을 추가하는 스킬. @supabase/ssr 설치 → 클라이언트/서버 클라이언트 → 미들웨어 세션 갱신 → OAuth 콜백 → 로그인 페이지까지 자동 생성. Use when user wants to add authentication, login, signup, OAuth, or user accounts with Supabase."
skill_id: VCK-06
skill_name: auth-setup
aliases:
  - auth
  - 로그인
  - 인증
  - login
  - oauth
  - supabase-auth
category: development
priority: high
version: 2.1.0
tags:
  - auth
  - supabase
  - oauth
  - login
  - beginner
created_at: "2026-06-15"
updated_at: "2026-06-16"
author: ykpark
---

# 로그인/회원가입 세팅 스킬 (Supabase Auth)

Supabase Auth로 로그인·회원가입을 추가합니다.
**구글 로그인(OAuth)** 과 **이메일 매직링크**(비밀번호 없이 메일로 로그인)를 모두 만들어 드립니다.

> 💡 Supabase를 이미 데이터베이스로 쓰고 있다면, 인증도 **같은 프로젝트·같은 키**로 통합됩니다.
> 별도 서비스 가입이 필요 없고, DB 보안 규칙(RLS)의 `auth.uid()`와 바로 연결됩니다.

> 💚 **무료로 시작 가능**: Supabase 무료 플랜에 인증이 포함되어 있습니다.

---

## 시작 전 — Supabase 준비

> vibe-start에서 계정을 기록해 뒀으면 먼저 확인한다 (없으면 아래 안내 그대로):
> ```bash
> node -e "const fs=require('fs');let a={};try{a=JSON.parse(fs.readFileSync('vibe-coder-kit.json','utf8')).accounts||{}}catch{};console.log(a.supabase===true?'HAVE':'UNKNOWN')"
> ```
> - `HAVE` → "✅ Supabase 계정 확인됨. 가입은 건너뛰고 진행할게요."
> - `UNKNOWN` → 아래 가입 안내 표시 (GitHub 계정이 있으면 "GitHub로 계속하기"가 가장 빠름)

이 스킬은 Supabase 프로젝트가 필요합니다.

```
✅ 이미 /supabase-init 을 실행했다면 → 환경변수(URL·anon key)가 이미 있으니 그대로 진행됩니다.
❌ 아직 안 했다면 → 아래를 준비하세요:
   1. https://supabase.com 가입 → New Project 생성
   2. Settings → API 에서 Project URL, anon public key 복사
```

### 구글 로그인을 쓰려면 (선택 — 나중에 해도 됨)

> 당장은 **이메일 매직링크**로 바로 테스트할 수 있습니다 (아래 설정 불필요).
> 구글 로그인은 준비가 조금 필요하니, 급하지 않으면 나중에 켜세요.

```
1. Google Cloud Console에서 OAuth 2.0 클라이언트 ID 생성 (웹 애플리케이션)
2. Supabase 대시보드 → Authentication → Providers → Google → 켜고
   Client ID / Client Secret 붙여넣기
3. Google Console의 "승인된 리디렉션 URI"에 Supabase가 알려주는
   콜백 URL(https://<프로젝트>.supabase.co/auth/v1/callback) 등록
```

---

## 시작 메시지

```
🔐 Supabase 로그인 세팅을 시작합니다.

진행 순서:
  [1/6] @supabase/ssr 패키지 설치
  [2/6] 환경변수 확인 (Supabase URL · anon key)
  [3/6] Supabase 클라이언트 생성 (브라우저 + 서버)
  [4/6] 미들웨어 — 로그인 세션 자동 갱신
  [5/6] OAuth 콜백 라우트 생성
  [6/6] 로그인 페이지 생성 (구글 + 이메일)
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

- `NO_PROJECT` 또는 `NO_NEXTJS` → 친절하게 안내:
  ```
  아직 Next.js 프로젝트가 없네요! 😊
  로그인 기능을 추가하려면 먼저 앱이 있어야 해요.

  👉 /nextjs-init 을 먼저 실행한 다음, 이 스킬을 다시 실행해 주세요.
  ```
  그리고 "지금 /nextjs-init을 실행할까요?"를 물어본다 (AskUserQuestion).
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

---

## [1/6] 패키지 설치

`@supabase/ssr`(인증 + 쿠키/세션 처리)과 `@supabase/supabase-js`를 설치한다.
(supabase-init을 먼저 했다면 supabase-js는 이미 있을 수 있다 — 그래도 함께 적어주면 안전)

**npm:**
```bash
npm install @supabase/ssr @supabase/supabase-js
```
**pnpm:**
```bash
pnpm add @supabase/ssr @supabase/supabase-js
```
**bun:**
```bash
bun add @supabase/ssr @supabase/supabase-js
```

### 하네스 검증

```bash
node -e "
const pkg=JSON.parse(require('fs').readFileSync('package.json','utf8'));
const ok=pkg.dependencies?.['@supabase/ssr']&&pkg.dependencies?.['@supabase/supabase-js'];
console.log(ok?'✅ PASS: Supabase 패키지 설치 확인':'❌ FAIL: 패키지 누락');
"
```

---

## [2/6] 환경변수 확인

`.env.local`에 Supabase URL과 anon key가 있는지 확인한다.

```bash
node -e "
const fs=require('fs');
const env=fs.existsSync('.env.local')?fs.readFileSync('.env.local','utf8'):'';
const ok=env.includes('NEXT_PUBLIC_SUPABASE_URL=')&&env.includes('NEXT_PUBLIC_SUPABASE_ANON_KEY=');
console.log(ok?'OK':'MISSING');
"
```

- `OK` (supabase-init에서 이미 설정됨) → 다음 단계로
- `MISSING` → AskUserQuestion으로 Project URL과 anon key를 입력받아 추가:

```bash
node -e "
const fs=require('fs');
const url='[입력받은_URL]';
const key='[입력받은_KEY]';
const existing=fs.existsSync('.env.local')?fs.readFileSync('.env.local','utf8'):'';
if(!existing.includes('NEXT_PUBLIC_SUPABASE_URL')){
  fs.appendFileSync('.env.local','\n# Supabase\nNEXT_PUBLIC_SUPABASE_URL='+url+'\nNEXT_PUBLIC_SUPABASE_ANON_KEY='+key+'\n');
  console.log('ADDED');
} else { console.log('ALREADY_EXISTS'); }
"
```

### 하네스 검증

```bash
node -e "
const env=require('fs').readFileSync('.env.local','utf8');
const ok=env.includes('NEXT_PUBLIC_SUPABASE_URL=')&&env.includes('NEXT_PUBLIC_SUPABASE_ANON_KEY=');
console.log(ok?'✅ PASS: 환경변수 확인':'❌ FAIL: 환경변수 누락');
"
```

---

## [3/6] Supabase 클라이언트 생성 (브라우저 + 서버)

먼저 디렉토리를 만든다 (src 있으면 src/utils, 없으면 utils):

```bash
node -e "const fs=require('fs'); const base=fs.existsSync('src')?'src/utils/supabase':'utils/supabase'; fs.mkdirSync(base,{recursive:true}); console.log('DIR:'+base)"
```

> 아래 3개 파일은 **Write 도구**로 생성한다 (경로의 `src/` 유무는 위 결과를 따른다).
> 쿠키 처리 코드는 정확해야 하므로 내용을 그대로 작성한다.

### 3-A. 브라우저 클라이언트 — `utils/supabase/client.ts`

```typescript
import { createBrowserClient } from '@supabase/ssr'

export function createClient() {
  return createBrowserClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!
  )
}
```

### 3-B. 서버 클라이언트 — `utils/supabase/server.ts`

```typescript
import { createServerClient } from '@supabase/ssr'
import { cookies } from 'next/headers'

export async function createClient() {
  const cookieStore = await cookies()

  return createServerClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!,
    {
      cookies: {
        getAll() {
          return cookieStore.getAll()
        },
        setAll(cookiesToSet) {
          try {
            cookiesToSet.forEach(({ name, value, options }) =>
              cookieStore.set(name, value, options)
            )
          } catch {
            // Server Component에서 호출된 경우 — 미들웨어가 세션을 갱신하므로 무시 가능
          }
        },
      },
    }
  )
}
```

### 3-C. 미들웨어용 세션 갱신 헬퍼 — `utils/supabase/middleware.ts`

```typescript
import { createServerClient } from '@supabase/ssr'
import { NextResponse, type NextRequest } from 'next/server'

export async function updateSession(request: NextRequest) {
  let supabaseResponse = NextResponse.next({ request })

  const supabase = createServerClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!,
    {
      cookies: {
        getAll() {
          return request.cookies.getAll()
        },
        setAll(cookiesToSet) {
          cookiesToSet.forEach(({ name, value }) =>
            request.cookies.set(name, value)
          )
          supabaseResponse = NextResponse.next({ request })
          cookiesToSet.forEach(({ name, value, options }) =>
            supabaseResponse.cookies.set(name, value, options)
          )
        },
      },
    }
  )

  // 중요: 이 줄을 지우지 마세요 (만료된 세션을 갱신합니다)
  await supabase.auth.getUser()

  return supabaseResponse
}
```

### 하네스 검증

```bash
node -e "
const fs=require('fs');
const base=fs.existsSync('src/utils/supabase')?'src/utils/supabase':'utils/supabase';
const need=['client.ts','server.ts','middleware.ts'];
const miss=need.filter(f=>!fs.existsSync(base+'/'+f));
console.log(miss.length===0?'✅ PASS: 클라이언트 3종 생성 완료':'❌ FAIL: 누락 '+miss.join(', '));
"
```

---

## [4/6] 루트 미들웨어 생성

프로젝트 루트에 `middleware.ts`를 **Write 도구**로 생성한다.
(import 경로 `@/utils/supabase/middleware` — src 유무와 무관하게 `@/`가 src 또는 루트를 가리킴)

```typescript
import { type NextRequest } from 'next/server'
import { updateSession } from '@/utils/supabase/middleware'

export async function middleware(request: NextRequest) {
  return await updateSession(request)
}

export const config = {
  matcher: [
    '/((?!_next/static|_next/image|favicon.ico|.*\\.(?:svg|png|jpg|jpeg|gif|webp)$).*)',
  ],
}
```

### 하네스 검증

```bash
node -e "const fs=require('fs'); console.log(fs.existsSync('middleware.ts')?'✅ PASS: middleware.ts 생성 완료':'❌ FAIL: 없음')"
```

---

## [5/6] OAuth 콜백 라우트 생성

로그인 후 Supabase가 돌려보내는 코드를 세션으로 교환하는 라우트.
`app/auth/callback/route.ts`를 **Write 도구**로 생성한다 (src 있으면 `src/app/...`).

먼저 디렉토리:
```bash
node -e "const fs=require('fs'); const base=fs.existsSync('src/app')?'src/app':'app'; fs.mkdirSync(base+'/auth/callback',{recursive:true}); console.log('DIR:'+base+'/auth/callback')"
```

파일 내용:
```typescript
import { NextResponse } from 'next/server'
import { createClient } from '@/utils/supabase/server'

export async function GET(request: Request) {
  const { searchParams, origin } = new URL(request.url)
  const code = searchParams.get('code')
  let next = searchParams.get('next') ?? '/'
  if (!next.startsWith('/')) next = '/'

  if (code) {
    const supabase = await createClient()
    const { error } = await supabase.auth.exchangeCodeForSession(code)
    if (!error) {
      return NextResponse.redirect(`${origin}${next}`)
    }
  }

  return NextResponse.redirect(`${origin}/login?error=auth`)
}
```

### 하네스 검증

```bash
node -e "
const fs=require('fs');
const p=fs.existsSync('src/app/auth/callback/route.ts')?'src/app/auth/callback/route.ts':fs.existsSync('app/auth/callback/route.ts')?'app/auth/callback/route.ts':null;
console.log(p?'✅ PASS: 콜백 라우트 생성 완료':'❌ FAIL: 없음');
"
```

---

## [6/6] 로그인 페이지 생성

`app/login/page.tsx`를 **Write 도구**로 생성한다 (구글 OAuth + 이메일 매직링크).

먼저 디렉토리:
```bash
node -e "const fs=require('fs'); const base=fs.existsSync('src/app')?'src/app':'app'; fs.mkdirSync(base+'/login',{recursive:true}); console.log('DIR:'+base+'/login')"
```

파일 내용:
```typescript
'use client'

import { useState } from 'react'
import { createClient } from '@/utils/supabase/client'

export default function LoginPage() {
  const supabase = createClient()
  const [email, setEmail] = useState('')
  const [sent, setSent] = useState(false)

  const signInWithGoogle = async () => {
    await supabase.auth.signInWithOAuth({
      provider: 'google',
      options: { redirectTo: `${window.location.origin}/auth/callback` },
    })
  }

  const signInWithEmail = async () => {
    if (!email) return
    await supabase.auth.signInWithOtp({
      email,
      options: { emailRedirectTo: `${window.location.origin}/auth/callback` },
    })
    setSent(true)
  }

  return (
    <div className="flex min-h-screen flex-col items-center justify-center gap-4 p-6">
      <h1 className="text-2xl font-bold">로그인</h1>

      <button
        onClick={signInWithGoogle}
        className="w-72 rounded border px-4 py-2 text-sm hover:bg-gray-50"
      >
        Google로 계속하기
      </button>

      <div className="text-xs text-gray-400">또는</div>

      {sent ? (
        <p className="text-sm text-green-600">
          메일함을 확인하세요! 로그인 링크를 보냈어요.
        </p>
      ) : (
        <div className="flex w-72 flex-col gap-2">
          <input
            type="email"
            value={email}
            onChange={(e) => setEmail(e.target.value)}
            placeholder="이메일 주소"
            className="rounded border px-3 py-2 text-sm"
          />
          <button
            onClick={signInWithEmail}
            className="rounded bg-blue-500 px-4 py-2 text-sm text-white"
          >
            이메일로 로그인 링크 받기
          </button>
        </div>
      )}
    </div>
  )
}
```

### 하네스 검증

```bash
node -e "
const fs=require('fs');
const p=fs.existsSync('src/app/login/page.tsx')?'src/app/login/page.tsx':fs.existsSync('app/login/page.tsx')?'app/login/page.tsx':null;
console.log(p?'✅ PASS: 로그인 페이지 생성 완료':'❌ FAIL: 없음');
"
```

---

## 완료 메시지

```
🔐 Supabase 로그인 세팅 완료!

✅ [1/6] @supabase/ssr 설치
✅ [2/6] 환경변수 확인
✅ [3/6] 클라이언트 3종 (브라우저·서버·미들웨어)
✅ [4/6] 루트 미들웨어 (세션 자동 갱신)
✅ [5/6] OAuth 콜백 라우트 (/auth/callback)
✅ [6/6] 로그인 페이지 (/login)

⚠️  개발 서버가 켜져 있었다면 반드시 재시작하세요!
   (Ctrl+C로 끄고 다시 npm run dev — 새 환경변수/미들웨어는 재시작해야 적용됨)

🔧 마지막 필수 설정 — Supabase 대시보드 (안 하면 로그인 후 콜백 실패):
   Authentication → URL Configuration 에서
   - Site URL: http://localhost:3000
   - Redirect URLs에 추가: http://localhost:3000/**
   (배포 후엔 https://내앱.vercel.app/** 도 추가)

📧 지금 바로 테스트 (설정 불필요):
   http://localhost:3000/login → 이메일 입력 → "로그인 링크 받기"
   → 메일의 링크 클릭 → 로그인 완료!

🔵 구글 로그인을 켜려면:
   Supabase 대시보드 → Authentication → Providers → Google 활성화
   (Google Cloud Console에서 Client ID/Secret 발급 필요)

💡 로그인한 유저 정보 가져오기 (서버 컴포넌트):
import { createClient } from '@/utils/supabase/server'
const supabase = await createClient()
const { data: { user } } = await supabase.auth.getUser()
if (!user) { /* 비로그인 처리 */ }

💡 로그아웃 (클라이언트 컴포넌트):
import { createClient } from '@/utils/supabase/client'
await createClient().auth.signOut()

💡 DB 보안 규칙(RLS)과 연결:
   정책에서 auth.uid() 로 "본인 데이터만" 접근 제한 가능
   예: (auth.uid() = user_id)

📚 공식 문서: https://supabase.com/docs/guides/auth/server-side/nextjs
```

---

## 오류 처리

| 상황 | 해결 |
|------|------|
| 로그인 후 `/login?error=auth`로 튕김 | Supabase 대시보드 → Authentication → URL Configuration에 `http://localhost:3000/**` 등록했는지 확인 |
| 이메일이 안 옴 | 스팸함 확인. Supabase 무료 플랜은 메일 발송에 분당 제한이 있음 |
| 구글 버튼 눌러도 안 됨 | 대시보드에서 Google provider를 켰는지, Client ID/Secret을 넣었는지 확인 |
| `auth.getUser()`가 항상 null | 개발 서버 재시작 + middleware.ts가 루트에 있는지 확인 |
