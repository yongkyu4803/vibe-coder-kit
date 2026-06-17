---
name: ai-chat-setup
description: "Anthropic Claude API로 AI 챗봇을 Next.js 앱에 추가하는 스킬. SDK 설치 → 환경변수 → API 라우트 → 채팅 UI 컴포넌트까지 자동 생성. Use when user wants to add AI chat, chatbot, or Claude/OpenAI integration to their app."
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
version: 1.4.0
tags:
  - anthropic
  - claude
  - ai
  - chatbot
  - beginner
created_at: "2026-06-15"
updated_at: "2026-06-15"
author: ykpark
---

# AI 챗봇 세팅 스킬 (Claude API)

Anthropic의 Claude API를 사용해 앱에 AI 챗봇을 추가합니다.
API 라우트와 채팅 UI 컴포넌트를 자동으로 만들어 드립니다.

---

## 시작 전 — API 키 준비

> vibe-start에서 계정을 기록해 뒀으면 먼저 확인한다 (없으면 아래 안내 그대로):
> ```bash
> node -e "const fs=require('fs');let a={};try{a=JSON.parse(fs.readFileSync('vibe-coder-kit.json','utf8')).accounts||{}}catch{};console.log(a.anthropic===true?'HAVE':'UNKNOWN')"
> ```
> - `HAVE` → "✅ Anthropic 계정 확인됨. 콘솔에서 API 키만 발급받아 주세요."
> - `UNKNOWN` → 아래 가입 안내 그대로 (구글 로그인으로 간편 가입)

```
1. https://console.anthropic.com 접속 후 회원가입
2. API Keys 메뉴 → "Create Key" 클릭
3. 키 이름 입력 후 생성
4. 표시된 API 키 복사 (sk-ant-...)
   ⚠️ 이 창을 닫으면 다시 볼 수 없으니 반드시 복사해두세요!
```

> 💰 **비용 안내**: Claude API는 사용량에 따라 비용이 발생합니다.
> 처음에는 무료 크레딧이 제공되지만, 다 쓰면 결제가 필요합니다.
> 테스트 중에는 `max_tokens`를 작게 유지해서 비용을 아낄 수 있습니다.
> 현재 가격: https://www.anthropic.com/pricing

---

## 시작 메시지

```
🤖 AI 챗봇 세팅을 시작합니다.

진행 순서:
  [1/4] @anthropic-ai/sdk 패키지 설치
  [2/4] 환경변수(.env.local) 설정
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

- `NO_PROJECT` 또는 `NO_NEXTJS` → 친절하게 안내:
  ```
  아직 Next.js 프로젝트가 없네요! 😊
  AI 챗봇을 추가하려면 먼저 앱이 있어야 해요.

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

### 하네스 검증

```bash
node -e "
const pkg=JSON.parse(require('fs').readFileSync('package.json','utf8'));
const v=pkg.dependencies?.['@anthropic-ai/sdk'];
console.log(v?'✅ PASS: @anthropic-ai/sdk '+v+' 설치 확인':'❌ FAIL: 패키지 없음');
"
```

---

## [2/4] 환경변수 설정

AskUserQuestion으로 API 키 입력받기.

`.env.local`에 추가:

```bash
node -e "
const fs=require('fs');
const key='[입력받은_api_key]';
const existing=fs.existsSync('.env.local')?fs.readFileSync('.env.local','utf8'):'';
if(!existing.includes('ANTHROPIC_API_KEY')){
  fs.appendFileSync('.env.local','\n# Anthropic Claude AI\nANTHROPIC_API_KEY='+key+'\n');
  console.log('ADDED');
} else { console.log('ALREADY_EXISTS'); }
"
```

### 하네스 검증

```bash
node -e "
const env=require('fs').readFileSync('.env.local','utf8');
console.log(env.includes('ANTHROPIC_API_KEY=')?'✅ PASS: API 키 설정 완료':'❌ FAIL: API 키 없음');
"
```

---

## [3/4] AI API 라우트 생성

`src/app/api/chat/route.ts` 생성:

```bash
node -e "
const fs=require('fs');
const dir=fs.existsSync('src')&&fs.existsSync('src/app')?'src/app':'app';
fs.mkdirSync(dir+'/api/chat',{recursive:true});
const content=[
  \"import Anthropic from '@anthropic-ai/sdk'\",
  \"import { NextRequest, NextResponse } from 'next/server'\",
  '',
  'const client = new Anthropic()',
  '',
  'export async function POST(request: NextRequest) {',
  '  try {',
  '    const { messages } = await request.json()',
  '',
  '    const response = await client.messages.create({',
  \"      model: 'claude-sonnet-4-6',\",
  '      max_tokens: 1024,',
  '      messages,',
  '    })',
  '',
  '    const content = response.content[0]',
  \"    if (content.type !== 'text') {\",
  \"      return NextResponse.json({ error: 'Unexpected response type' }, { status: 500 })\",
  '    }',
  '',
  '    return NextResponse.json({ message: content.text })',
  '  } catch (error) {',
  '    console.error(error)',
  \"    return NextResponse.json({ error: 'AI 응답 생성 실패' }, { status: 500 })\",
  '  }',
  '}',
  '',
].join('\n');
fs.writeFileSync(dir+'/api/chat/route.ts', content);
console.log('DONE:'+dir+'/api/chat/route.ts');
"
```

### 하네스 검증

```bash
node -e "
const fs=require('fs');
const p=fs.existsSync('src/app/api/chat/route.ts')?'src/app/api/chat/route.ts':fs.existsSync('app/api/chat/route.ts')?'app/api/chat/route.ts':null;
console.log(p?'✅ PASS: AI API 라우트 생성 완료':'❌ FAIL: 라우트 파일 없음');
"
```

---

## [4/4] 채팅 UI 컴포넌트 생성

먼저 컴포넌트 디렉토리를 생성한다:

```bash
node -e "
const fs=require('fs');
const dir=fs.existsSync('src')?'src/components':'components';
fs.mkdirSync(dir,{recursive:true});
console.log('DIR:'+dir);
"
```

그 다음 Write 도구로 아래 내용을 `src/components/Chat.tsx` (또는 `components/Chat.tsx`)에 저장한다:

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
    } catch (e) {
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
          onKeyDown={e => e.key === 'Enter' && sendMessage()}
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

### 하네스 검증

```bash
node -e "
const fs=require('fs');
const p=fs.existsSync('src/components/Chat.tsx')?'src/components/Chat.tsx':fs.existsSync('components/Chat.tsx')?'components/Chat.tsx':null;
console.log(p?'✅ PASS: 채팅 UI 컴포넌트 생성 완료':'❌ FAIL: 컴포넌트 파일 없음');
"
```

---

## 완료 메시지

```
🤖 AI 챗봇 세팅 완료!

✅ [1/4] @anthropic-ai/sdk 설치
✅ [2/4] API 키 설정 (.env.local)
✅ [3/4] AI API 라우트: /api/chat
✅ [4/4] 채팅 UI: src/components/Chat.tsx

⚠️  개발 서버가 켜져 있었다면 반드시 재시작하세요!
   (Ctrl+C로 끄고 다시 npm run dev — 새 환경변수는 재시작해야 적용됨)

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

💡 AI 성격 바꾸기 (src/app/api/chat/route.ts에서):
client.messages.create({
  model: 'claude-sonnet-4-6',
  max_tokens: 1024,
  system: '당신은 친절한 한국어 상담사입니다.',  // 이 줄 추가
  messages,
})

📚 Claude 모델 목록: https://docs.anthropic.com/en/docs/about-claude/models
```
