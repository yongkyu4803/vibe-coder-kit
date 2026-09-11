---
name: ai-chat-setup
description: "Anthropic Claude API로 AI 챗봇을 Next.js 앱에 추가하는 스킬. SDK 설치 → API 키 자리 만들기 → API 라우트 → 채팅 UI 컴포넌트까지 자동 생성. Use when user wants to add an AI chat, chatbot, or Claude integration to their app."
skill_id: VCK-08
skill_name: ai-chat-setup
aliases:
  - ai-chat
  - chatbot
  - 챗봇
  - claude-chat
  - ai
category: development
priority: medium
version: 1.5.0
tags:
  - anthropic
  - claude
  - ai
  - chatbot
  - beginner
created_at: "2026-06-15"
updated_at: "2026-09-12"
author: ykpark
---

# AI 챗봇 세팅 스킬 (Claude API)

Anthropic의 Claude API로 앱에 AI 챗봇을 추가한다. 서버 쪽 API 라우트(`/api/chat`)와 채팅 UI 컴포넌트를 만든다.

## 진행 방식

사용자는 코딩이 처음인 초보자다. 전문 용어는 풀어서 설명하고, 메시지는 짧고 분명하게 쓴다.
단계를 시작할 때 무엇을 하는지 한 문장으로 말하고, 끝나면 결과를 ✅/❌ 한 줄로 알려 준다.
이 스킬은 SDK 설치, API 키 자리, `/api/chat` 라우트, 채팅 컴포넌트까지만 한다. 페이지 디자인 같은 다른 작업은 한 문장으로 제안만 한다.
막히면 원인을 쉬운 말로 설명하고, 사용자가 할 다음 행동 하나를 알려 준다.

API 키는 비밀번호와 같다. 채팅창에 붙여 넣게 하지 말고 사용자가 `.env.local` 파일에 직접 넣게 한다. 대화 기록에 키가 남지 않게 하기 위해서다.

---

## 시작 전 — API 키 준비

vibe-start에서 계정을 기록해 뒀으면 먼저 확인한다:
```bash
node -e "const fs=require('fs');let a={};try{a=JSON.parse(fs.readFileSync('vibe-coder-kit.json','utf8')).accounts||{}}catch{};console.log(a.anthropic===true?'HAVE':'UNKNOWN')"
```
- `HAVE` → "✅ Anthropic 계정 확인됨. 콘솔에서 API 키만 발급받아 주세요."
- `UNKNOWN` → 아래 가입 안내 (구글 로그인으로 간편 가입)

```
1. https://platform.claude.com 접속 후 가입 (구글 로그인 가능)
2. 왼쪽 메뉴 API Keys → "Create Key" 클릭
3. 키 이름을 입력하고 생성
4. 표시된 API 키(sk-ant-...)를 복사해 두세요
   (창을 닫으면 다시 볼 수 없어요)
```

비용도 함께 알려 준다: Claude API는 쓴 만큼 비용이 나오고, 콘솔의 Billing에서 크레딧을 충전해 두어야 동작한다.
이 스킬의 코드는 가벼운 설정(`effort: 'low'`)으로 짧고 빠르게 답해서 비용을 아낀다. 가격: https://claude.com/pricing

---

## 시작 메시지 (예시)

```
🤖 AI 챗봇 세팅을 시작합니다.

진행 순서:
  [1/4] @anthropic-ai/sdk 패키지 설치
  [2/4] API 키 자리 만들기 (.env.local)
  [3/4] AI API 라우트 생성
  [4/4] 채팅 UI 컴포넌트 생성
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
  AI 챗봇을 추가하려면 먼저 앱이 있어야 해요.

  👉 /nextjs-init 을 먼저 실행한 다음, 이 스킬을 다시 실행해 주세요.
  ```
- `OK_NEXTJS` → 계속 진행

### 0-B. 패키지 매니저 자동 감지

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
npm install @anthropic-ai/sdk
```
**pnpm:**
```bash
pnpm add @anthropic-ai/sdk
```
**bun:**
```bash
bun add @anthropic-ai/sdk
```

설치된 버전 확인:

```bash
node -e "
const pkg=JSON.parse(require('fs').readFileSync('package.json','utf8'));
const v=pkg.dependencies?.['@anthropic-ai/sdk'];
console.log(v?'✅ PASS: @anthropic-ai/sdk '+v+' 설치 확인':'❌ FAIL: 패키지 없음');
"
```

---

## [2/4] API 키 자리 만들기

`.env.local`에 키 줄이 없으면 빈 자리를 추가한다:

```bash
node -e "
const fs=require('fs');
const existing=fs.existsSync('.env.local')?fs.readFileSync('.env.local','utf8'):'';
if(!/^ANTHROPIC_API_KEY=/m.test(existing)){
  fs.appendFileSync('.env.local','\n# Anthropic Claude AI\nANTHROPIC_API_KEY=여기에_anthropic_api_key_입력\n');
  console.log('ADDED');
} else { console.log('ALREADY_EXISTS'); }
"
```

사용자에게 `.env.local` 파일을 열어 `여기에_anthropic_api_key_입력` 자리에 복사한 키를 붙여 넣고 저장해 달라고 한다.
끝났다고 하면 키 값은 출력하지 않고 형식만 확인한다:

```bash
node -e "
const env=require('fs').readFileSync('.env.local','utf8');
const m=env.match(/^ANTHROPIC_API_KEY=(.*)$/m);
console.log(!m?'MISSING':/^sk-ant-/.test(m[1].trim())?'OK':'PLACEHOLDER');
"
```
- `OK` → 다음 단계
- `PLACEHOLDER` / `MISSING` → 아직 키가 안 들어갔다고 알려 준다. 키가 없어도 코드는 만들 수 있으니, 사용자가 원하면 계속 진행하고 키는 나중에 넣게 한다.

---

## [3/4] AI API 라우트 생성

디렉토리를 만든 뒤 `route.ts`를 **Write 도구**로 만든다 (src가 있으면 `src/app/api/chat/route.ts`, 없으면 `app/api/chat/route.ts`):

```bash
node -e "const fs=require('fs'); const base=fs.existsSync('src/app')?'src/app':'app'; fs.mkdirSync(base+'/api/chat',{recursive:true}); console.log('DIR:'+base+'/api/chat')"
```

```typescript
import Anthropic from '@anthropic-ai/sdk'
import { NextRequest, NextResponse } from 'next/server'

const client = new Anthropic()

export async function POST(request: NextRequest) {
  try {
    const { messages } = await request.json()

    const response = await client.messages.create({
      model: 'claude-sonnet-5',
      max_tokens: 16000,
      output_config: { effort: 'low' },
      system: '당신은 친절한 한국어 도우미입니다. 짧고 분명하게 답하세요.',
      messages,
    })

    // 응답 앞부분에 생각(thinking) 블록이 올 수 있어서, 글(text) 블록을 찾아서 쓴다
    const text = response.content.find(
      (block): block is Anthropic.TextBlock => block.type === 'text'
    )
    if (!text) {
      return NextResponse.json({ error: 'AI가 답변을 만들지 못했어요' }, { status: 502 })
    }

    return NextResponse.json({ message: text.text })
  } catch (error) {
    console.error(error)
    return NextResponse.json({ error: 'AI 응답 생성 실패' }, { status: 500 })
  }
}
```

사용자에게는 세 가지만 짧게 설명한다:
- `model: 'claude-sonnet-5'` — 빠르고 가격이 합리적인 최신 Claude 모델
- `effort: 'low'` — AI가 고민하는 깊이. 채팅은 낮게 두면 빠르고 저렴하다
- `system` — AI의 성격과 말투. 이 문장을 바꾸면 챗봇 성격이 바뀐다

---

## [4/4] 채팅 UI 컴포넌트 생성

먼저 컴포넌트 디렉토리를 만든다:

```bash
node -e "
const fs=require('fs');
const dir=fs.existsSync('src')?'src/components':'components';
fs.mkdirSync(dir,{recursive:true});
console.log('DIR:'+dir);
"
```

그다음 **Write 도구**로 아래 내용을 `src/components/Chat.tsx` (또는 `components/Chat.tsx`)에 저장한다:

```typescript
'use client'

import { useState } from 'react'

interface Message {
  role: 'user' | 'assistant'
  content: string
}

export default function Chat() {
  const [messages, setMessages] = useState<Message[]>([])
  const [input, setInput] = useState('')
  const [loading, setLoading] = useState(false)
  const [error, setError] = useState<string | null>(null)

  const sendMessage = async () => {
    if (!input.trim() || loading) return

    const userMessage: Message = { role: 'user', content: input }
    const newMessages = [...messages, userMessage]
    setMessages(newMessages)
    setInput('')
    setLoading(true)
    setError(null)

    try {
      const res = await fetch('/api/chat', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ messages: newMessages }),
      })
      if (!res.ok) throw new Error(await res.text())
      const data = await res.json()
      setMessages([...newMessages, { role: 'assistant', content: data.message }])
    } catch {
      setError('메시지 전송 실패. 다시 시도해 주세요.')
      setMessages(messages)
    } finally {
      setLoading(false)
    }
  }

  return (
    <div className="flex flex-col h-96 border rounded-lg p-4 gap-4">
      <div className="flex-1 overflow-y-auto flex flex-col gap-2">
        {messages.map((msg, i) => (
          <div
            key={i}
            className={`p-3 rounded-lg text-sm ${
              msg.role === 'user'
                ? 'bg-blue-100 ml-8 text-right'
                : 'bg-gray-100 mr-8'
            }`}
          >
            {msg.content}
          </div>
        ))}
        {loading && (
          <div className="bg-gray-100 mr-8 p-3 rounded-lg text-sm text-gray-500">
            답변 생성 중...
          </div>
        )}
        {error && (
          <div className="text-red-500 text-sm text-center">{error}</div>
        )}
      </div>
      <div className="flex gap-2">
        <input
          value={input}
          onChange={e => setInput(e.target.value)}
          onKeyDown={e => {
            // 한글 입력 중(조합 중)에 Enter를 누르면 두 번 전송되는 문제를 막는다
            if (e.key === 'Enter' && !e.nativeEvent.isComposing) sendMessage()
          }}
          placeholder="메시지를 입력하세요..."
          className="flex-1 border rounded px-3 py-2 text-sm"
        />
        <button
          onClick={sendMessage}
          disabled={loading}
          className="bg-blue-500 text-white px-4 py-2 rounded text-sm disabled:opacity-50"
        >
          전송
        </button>
      </div>
    </div>
  )
}
```

---

## 완료 메시지 (예시)

```
🤖 AI 챗봇 세팅 완료!

✅ [1/4] @anthropic-ai/sdk 설치
✅ [2/4] API 키 자리 (.env.local)
✅ [3/4] AI API 라우트: /api/chat
✅ [4/4] 채팅 UI: src/components/Chat.tsx

📝 .env.local에 API 키를 아직 안 넣었다면 지금 넣어 주세요.
⚠️  개발 서버가 켜져 있었다면 재시작하세요
   (Ctrl+C로 끄고 다시 npm run dev — 새 환경변수는 재시작해야 적용돼요)

💡 사용 방법 (src/app/page.tsx에 추가):
import Chat from '@/components/Chat'

export default function Home() {
  return (
    <main className="p-8 max-w-lg mx-auto">
      <h1 className="text-2xl font-bold mb-4">AI 챗봇</h1>
      <Chat />
    </main>
  )
}

💡 AI 성격 바꾸기: src/app/api/chat/route.ts의 system 문장을 원하는 말투로 바꾸세요.
   예: system: '당신은 고양이처럼 말하는 요리 선생님입니다.'

🚀 배포한 앱에서도 쓰려면 Vercel → Settings → Environment Variables에
   ANTHROPIC_API_KEY를 등록하고 Redeploy 하세요.

📚 Claude 모델 목록: https://platform.claude.com/docs/en/models/overview
```

---

## 오류 처리

| 상황 | 해결 |
|------|------|
| 채팅에 "메시지 전송 실패" | 개발 서버 터미널의 오류 메시지를 복사해서 물어보기. 가장 흔한 원인은 API 키 |
| 터미널에 `authentication_error` (401) | `.env.local`의 `ANTHROPIC_API_KEY` 확인 후 개발 서버 재시작 |
| `credit balance is too low` | 콘솔(platform.claude.com)의 Billing에서 크레딧 충전 |
| 배포된 앱에서만 안 됨 | Vercel에 `ANTHROPIC_API_KEY` 등록 후 Redeploy |
