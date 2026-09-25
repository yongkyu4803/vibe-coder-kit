---
name: supabase-init
description: "Supabase 백엔드(데이터베이스 + 인증 + 파일저장)를 Next.js 프로젝트에 연결하는 스킬. 패키지 설치 → 환경변수 설정 → 브라우저·서버용 클라이언트 파일 생성까지 자동 진행. Use when user wants to add a database or file storage to their app."
---

# Supabase 연결 스킬

Supabase는 데이터베이스 + 로그인 + 파일저장을 한 번에 제공하는 서비스다. 백엔드 서버를 직접 만들지 않아도 된다.
취미·연습 프로젝트는 무료 플랜으로 충분하고, 신용카드 없이 가입할 수 있다.

클라이언트는 처음부터 `@supabase/ssr` 방식(브라우저용 + 서버용)으로 만든다. 나중에 `/auth-setup`으로 로그인을 붙여도
같은 파일을 그대로 쓰고, 서버에서도 로그인한 사용자의 권한으로 데이터를 읽어 DB 보안 규칙(RLS)의 `auth.uid()`가 동작한다.

## 진행 방식

사용자는 코딩이 처음인 초보자다. 전문 용어는 풀어서 설명하고, 메시지는 짧고 분명하게 쓴다.
단계를 시작할 때 무엇을 하는지 한 문장으로 말하고, 끝나면 결과를 ✅/❌ 한 줄로 알려 준다.
이 스킬은 패키지 설치, 환경변수, 클라이언트 파일 생성, 테이블 안내까지만 한다. 로그인 기능은 `/auth-setup`이 맡는다.
막히면 원인을 쉬운 말로 설명하고, 사용자가 할 다음 행동 하나를 알려 준다.

---

## 시작 전 — Supabase 프로젝트 준비

사용자가 준비할 것 (계정이 없으면 GitHub 계정으로 "Continue with GitHub"가 가장 빠르다):

```
1. https://supabase.com 접속 후 로그인 (GitHub로 간편 가입 가능)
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
  [1/4] Supabase 패키지 설치
  [2/4] 환경변수(.env.local) 설정
  [3/4] Supabase 클라이언트 파일 생성
  [4/4] 테이블 만들기 안내
```

---

## [0/4] 프로젝트 확인

`package.json`의 dependencies에 `next`가 없으면 "Supabase를 연결하려면 먼저 앱이 있어야 해요. `/nextjs-init`을 먼저 실행해 주세요"라고
안내하고, 지금 실행할지 AskUserQuestion으로 묻는다.

---

## [1/4] 패키지 설치

프로젝트에 `pnpm-lock.yaml`이나 `bun.lock`(`bun.lockb`)이 있으면 예전 버전 키트로 만든 프로젝트다. lock 파일이 섞이지 않도록 그 패키지 매니저로 설치한다 (`pnpm add ...` / `bun add ...`).

```bash
npm install @supabase/supabase-js @supabase/ssr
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
} else { console.log('ALREADY_EXISTS'); }
"
```

`ALREADY_EXISTS`인데 값이 `여기에_..._입력` 같은 자리 표시자라면, 사용자가 붙여 넣은 값으로 `.env.local`의 두 줄을 Edit 도구로 바꾼다.

---

## [3/4] Supabase 클라이언트 파일 생성

아래 두 파일을 **Write 도구**로 만든다. `src/` 폴더가 있으면 `src/utils/supabase/`, 없으면 `utils/supabase/`에 둔다.
이미 파일이 있으면(`/auth-setup`을 먼저 했던 경우) 건너뛴다.
쿠키 처리 코드는 Supabase 공식 예제와 같아야 로그인 세션이 제대로 유지되므로 내용을 그대로 쓴다.

예전 버전 키트가 만든 `src/lib/supabase.ts`가 있으면 지우지 않는다. 기존 코드가 쓰고 있을 수 있기 때문이다.
새 코드에서는 아래 두 파일을 쓰라고 한 줄로 알려 준다.

### 3-A. 브라우저용 — `utils/supabase/client.ts`

```typescript
import { createBrowserClient } from '@supabase/ssr'

export function createClient() {
  return createBrowserClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!
  )
}
```

### 3-B. 서버용 — `utils/supabase/server.ts`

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
            // Server Component에서 호출된 경우 — 로그인 세션은 프록시가 갱신하므로 무시해도 된다
          }
        },
      },
    }
  )
}
```

두 파일 모두 함수 안에서 클라이언트를 만든다. 파일을 불러오는 순간 만들면 `.env.local`이 아직 자리 표시자일 때
빌드가 `Invalid supabaseUrl`로 멈추기 때문이다.

---

## [4/4] 테이블 만들기 안내

연결 코드는 준비됐다. 실제로 데이터를 저장하고 읽으려면 테이블이 있어야 한다.

```
1. Supabase 대시보드 → 왼쪽 메뉴 Table Editor → "New Table"
2. 테이블 이름 입력 (예: todos)
3. 컬럼 추가 (id, created_at은 자동 생성됨) — 예: title (text)
4. "Save"
```

또는 사용자가 "할 일 테이블 만들어줘"처럼 말하면, SQL을 써 주고 대시보드의 SQL Editor에 붙여 넣어 실행하게 안내해도 된다.

### Row Level Security (RLS) — 가장 흔한 함정

Supabase는 테이블마다 RLS(보안 규칙)가 기본으로 켜져 있다. 규칙을 만들지 않으면 코드에서 데이터를 읽어도
빈 배열 `[]`이 돌아온다. 연결이 안 된 게 아니라 규칙이 막은 것이라고 사용자에게 설명한다.

개발 중 빠르게 테스트하려면 대시보드에서 테이블의 RLS를 잠시 끌 수 있다 (Table Editor → 테이블 → "RLS enabled" 토글).
RLS를 끈 채로 배포하면 누구나 데이터를 읽고 지울 수 있으니, 배포 전에는 RLS 정책을 설정하라고 안내한다.
→ 공식 문서: https://supabase.com/docs/guides/database/postgres/row-level-security

---

## 완료 메시지 (예시)

```
🗄️  Supabase 연결 완료!

✅ [1/4] Supabase 패키지 설치
✅ [2/4] 환경변수 설정 (.env.local)
✅ [3/4] 클라이언트 파일 생성 (src/utils/supabase/client.ts · server.ts)
✅ [4/4] 테이블 안내

⚠️  잊지 마세요:
  1. 개발 서버가 켜져 있었다면 재시작하세요
     (Ctrl+C로 끄고 다시 npm run dev — 새 환경변수는 재시작해야 적용돼요)
  2. Supabase 대시보드에서 테이블을 먼저 만들어야 해요
  3. 쿼리 결과가 빈 배열이면 RLS 설정을 확인하세요

💡 사용 방법 — 서버 컴포넌트(기본 페이지)에서 읽기:
  import { createClient } from '@/utils/supabase/server'
  const supabase = await createClient()
  const { data, error } = await supabase.from('todos').select('*')

💡 버튼 클릭처럼 브라우저('use client')에서 쓰기:
  import { createClient } from '@/utils/supabase/client'
  await createClient().from('todos').insert({ title: '새 할 일' })

👉 로그인 기능이 필요하면: /auth-setup
📚 공식 문서: https://supabase.com/docs
```
