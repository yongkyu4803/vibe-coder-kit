---
name: auth-setup
description: "Supabase Auth로 Next.js 앱에 로그인/회원가입(구글 OAuth + 이메일 매직링크)을 추가하는 스킬. supabase-init이 만든 클라이언트 위에 프록시(proxy.ts) 세션 갱신 → OAuth 콜백 → 로그인 페이지를 만든다. Use when user wants to add authentication, login, signup, OAuth, or user accounts with Supabase."
---

# 로그인/회원가입 세팅 스킬 (Supabase Auth)

Supabase Auth로 로그인·회원가입을 추가한다. **구글 로그인(OAuth)** 과 **이메일 매직링크**(비밀번호 없이 메일로 로그인)를 모두 만든다.
데이터베이스와 같은 Supabase 프로젝트·같은 키를 쓰고, DB 보안 규칙(RLS)의 `auth.uid()`와 바로 연결된다.
인증은 Supabase 무료 플랜에 포함되어 있다.

## 진행 방식

사용자는 코딩이 처음인 초보자다. 전문 용어는 풀어서 설명하고, 메시지는 짧고 분명하게 쓴다.
단계를 시작할 때 무엇을 하는지 한 문장으로 말하고, 끝나면 결과를 ✅/❌ 한 줄로 알려 준다.
이 스킬은 아래 4단계의 파일과 설정까지만 한다. 페이지 보호나 회원 전용 화면 같은 추가 기능은 한 문장으로 제안만 한다.
막히면 원인을 쉬운 말로 설명하고, 사용자가 할 다음 행동 하나를 알려 준다.

---

## 시작 메시지 (예시)

```
🔐 Supabase 로그인 세팅을 시작합니다.

진행 순서:
  [1/4] 세션 갱신 헬퍼 생성
  [2/4] 프록시(proxy.ts) — 로그인 상태 자동 유지
  [3/4] 로그인 후 돌아올 주소(콜백) 생성
  [4/4] 로그인 페이지 생성 (구글 + 이메일)
```

---

## [0/4] 준비 확인

이 스킬은 `/supabase-init`이 만든 연결(패키지, 환경변수, 클라이언트 파일)을 그대로 쓴다. 같은 코드를 두 번 만들지 않기 위해서다.

```bash
node -e "
const fs=require('fs');
let pkg={}; try{ pkg=JSON.parse(fs.readFileSync('package.json','utf8')); }catch{ console.log('NO_PROJECT'); process.exit(0); }
if(!pkg.dependencies?.next){ console.log('NO_PROJECT'); process.exit(0); }
const base=fs.existsSync('src/app')?'src/':'';
const ready=!!pkg.dependencies?.['@supabase/ssr'] && fs.existsSync(base+'utils/supabase/server.ts') && fs.existsSync(base+'utils/supabase/client.ts');
const env=fs.existsSync('.env.local')?fs.readFileSync('.env.local','utf8'):'';
const get=k=>((env.match(new RegExp('^'+k+'=(.*)$','m'))||[])[1]||'').trim();
const url=get('NEXT_PUBLIC_SUPABASE_URL'), key=get('NEXT_PUBLIC_SUPABASE_ANON_KEY');
const envState=/^https:\/\//.test(url)&&key&&!/여기에_/.test(key)?'OK':(url||key)?'PLACEHOLDER':'MISSING';
console.log(JSON.stringify({supabase: ready?'READY':'NEED_SUPABASE_INIT', env: envState, base}));
"
```

- `NO_PROJECT` → "로그인을 추가하려면 먼저 앱이 있어야 해요. `/nextjs-init`을 먼저 실행해 주세요."
- `NEED_SUPABASE_INIT` → "로그인은 Supabase 연결 위에서 동작해요. 먼저 `/supabase-init`을 진행할게요."라고 알리고,
  AskUserQuestion으로 확인한 뒤 Skill 도구로 `supabase-init`을 실행한다. 끝나면 이 스킬을 이어서 진행한다.
- `env`가 `PLACEHOLDER`/`MISSING` → 사용자에게 Project URL과 Publishable key를 붙여 넣어 달라고 한 뒤 `.env.local`에 넣는다
  (둘 다 브라우저에 공개되는 값이라 채팅에 붙여 넣어도 괜찮다). 이대로면 로그인이 동작하지 않기 때문이다.
- 모두 준비됨 → 계속 진행. 이후 경로의 `src/`는 `base` 값을 따른다.

### 구글 로그인을 쓰려면 (선택 — 나중에 해도 됨)

이메일 매직링크는 추가 설정 없이 바로 테스트할 수 있다. 구글 로그인은 준비가 조금 필요하니 급하지 않으면 나중에 켜도 된다.

```
1. Google Cloud Console에서 OAuth 2.0 클라이언트 ID 생성 (웹 애플리케이션)
2. Supabase 대시보드 → Authentication → Providers → Google → 켜고
   Client ID / Client Secret 붙여 넣기
3. Google Console의 "승인된 리디렉션 URI"에 Supabase가 알려 주는
   콜백 URL(https://<프로젝트>.supabase.co/auth/v1/callback) 등록
```

---

## [1/4] 세션 갱신 헬퍼 — `utils/supabase/proxy.ts`

**Write 도구**로 만든다 (`src/`가 있으면 `src/utils/supabase/proxy.ts`).
쿠키 처리 코드는 Supabase 공식 예제와 같아야 세션이 제대로 유지되므로 내용을 그대로 쓴다.

```typescript
import { createServerClient } from '@supabase/ssr'
import { NextResponse, type NextRequest } from 'next/server'

export async function updateSession(request: NextRequest) {
  let supabaseResponse = NextResponse.next({ request })

  // Supabase 주소가 아직 없으면(자리 표시자, 또는 Vercel에 환경변수 미등록) 세션 갱신을 건너뛴다.
  // 이 확인이 없으면 프록시가 모든 요청에서 오류를 내서 사이트 전체가 열리지 않는다.
  if (!process.env.NEXT_PUBLIC_SUPABASE_URL?.startsWith('http')) {
    return supabaseResponse
  }

  const supabase = createServerClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!,
    {
      cookies: {
        getAll() {
          return request.cookies.getAll()
        },
        setAll(cookiesToSet, headers) {
          cookiesToSet.forEach(({ name, value }) =>
            request.cookies.set(name, value)
          )
          supabaseResponse = NextResponse.next({ request })
          cookiesToSet.forEach(({ name, value, options }) =>
            supabaseResponse.cookies.set(name, value, options)
          )
          Object.entries(headers).forEach(([key, value]) =>
            supabaseResponse.headers.set(key, value)
          )
        },
      },
    }
  )

  // createServerClient와 getClaims() 사이에 다른 코드를 넣지 마세요.
  // 이 호출이 만료된 로그인 세션을 갱신합니다. 지우면 사용자가 무작위로 로그아웃될 수 있어요.
  await supabase.auth.getClaims()

  return supabaseResponse
}
```

---

## [2/4] 프록시(proxy.ts) 생성 — 로그인 세션 자동 갱신

Next.js 16부터 예전 `middleware.ts`는 `proxy.ts`로 이름이 바뀌었다. Next.js는 `app` 폴더와 같은 위치에 있는
`proxy.ts`만 인식하고, 위치가 틀리면 오류 없이 무시되어 로그인이 자꾸 풀린다. 그래서 위치를 먼저 정한다:

```bash
node -e "const fs=require('fs'); console.log(fs.existsSync('src/app')?'PROXY_PATH:src/proxy.ts':'PROXY_PATH:proxy.ts'); for(const f of ['middleware.ts','src/middleware.ts']) if(fs.existsSync(f)) console.log('OLD_FILE:'+f)"
```

`OLD_FILE`이 나오면 이전 버전 키트가 만든 `middleware.ts`다. proxy.ts가 같은 역할을 대신하고 둘이 함께 있으면
충돌하므로, 사용자에게 알리고 삭제한다 (`utils/supabase/middleware.ts`가 있으면 함께 지운다).

`PROXY_PATH` 위치에 **Write 도구**로 만든다
(import 경로 `@/utils/supabase/proxy`의 `@/`는 src 유무에 맞게 자동으로 연결된다):

```typescript
import { type NextRequest } from 'next/server'
import { updateSession } from '@/utils/supabase/proxy'

export async function proxy(request: NextRequest) {
  return await updateSession(request)
}

export const config = {
  matcher: [
    '/((?!_next/static|_next/image|favicon.ico|.*\\.(?:svg|png|jpg|jpeg|gif|webp)$).*)',
  ],
}
```

---

## [3/4] OAuth 콜백 라우트 생성

로그인 후 Supabase가 돌려보내는 코드를 세션으로 바꾸는 라우트다.
`app/auth/callback/route.ts`를 **Write 도구**로 만든다 (src가 있으면 `src/app/...`):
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

---

## [4/4] 로그인 페이지 생성

`app/login/page.tsx`를 **Write 도구**로 만든다 (src가 있으면 `src/app/...`, 구글 OAuth + 이메일 매직링크):
```typescript
'use client'

import { useState } from 'react'
import { createClient } from '@/utils/supabase/client'

export default function LoginPage() {
  const [email, setEmail] = useState('')
  const [sent, setSent] = useState(false)

  // 클라이언트는 버튼을 누를 때 만든다 (빌드 중 미리 렌더링할 때 환경변수가 없어도 실패하지 않도록)
  const signInWithGoogle = async () => {
    const supabase = createClient()
    await supabase.auth.signInWithOAuth({
      provider: 'google',
      options: { redirectTo: `${window.location.origin}/auth/callback` },
    })
  }

  const signInWithEmail = async () => {
    if (!email) return
    const supabase = createClient()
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

---

## 완료 메시지 (예시)

```
🔐 Supabase 로그인 세팅 완료!

✅ [1/4] 세션 갱신 헬퍼
✅ [2/4] 프록시 proxy.ts (로그인 상태 자동 유지)
✅ [3/4] 콜백 라우트 (/auth/callback)
✅ [4/4] 로그인 페이지 (/login)

⚠️  개발 서버가 켜져 있었다면 재시작하세요
   (Ctrl+C로 끄고 다시 npm run dev — 새 환경변수/프록시는 재시작해야 적용돼요)

🔧 마지막 설정 — Supabase 대시보드 (안 하면 로그인 후 콜백이 실패해요):
   Authentication → URL Configuration 에서
   - Site URL: http://localhost:3000
   - Redirect URLs에 추가: http://localhost:3000/**
   (배포 후엔 https://내앱.vercel.app/** 도 추가)

🚀 이미 배포한 앱이 있다면 Vercel → Settings → Environment Variables에
   NEXT_PUBLIC_SUPABASE_URL · NEXT_PUBLIC_SUPABASE_ANON_KEY를 등록하고 Redeploy 하세요.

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
| 메일의 링크를 눌렀는데 `/login?error=auth`로 돌아옴 | 로그인 링크는 **요청한 브라우저와 같은 브라우저**에서 열어야 한다. 메일 앱 안의 내장 브라우저나 다른 기기에서 열면 실패하므로, 링크를 복사해 원래 브라우저에 붙여 넣기 |
| 이메일이 안 옴 | 스팸함 확인. Supabase 무료 플랜은 메일 발송에 시간당 제한이 있음 |
| 구글 버튼을 눌러도 안 됨 | 대시보드에서 Google provider를 켰는지, Client ID/Secret을 넣었는지 확인 |
| 로그인이 자꾸 풀림 / `getUser()`가 항상 null | 개발 서버 재시작 + `proxy.ts`가 `app` 폴더와 같은 위치(`src/proxy.ts` 또는 루트)에 있는지 확인 |
| "middleware와 proxy가 함께 있다"는 오류 | 예전 `middleware.ts`를 삭제 (proxy.ts가 대신함) |
| 로그인할 때 `Invalid supabaseUrl` 오류 | `.env.local`(배포한 앱이면 Vercel 환경변수)에 Supabase URL·키가 자리 표시자가 아닌 진짜 값으로 들어 있는지 확인 |
