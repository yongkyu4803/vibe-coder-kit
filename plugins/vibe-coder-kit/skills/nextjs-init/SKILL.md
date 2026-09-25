---
name: nextjs-init
description: "Next.js 프로젝트 초기화 스킬. Node.js 확인 → Next.js App Router + TypeScript + Tailwind 설치 → shadcn/ui 세팅 → 빌드 확인까지 현재 폴더에 자동 진행. Use when user wants to scaffold a new Next.js project with shadcn/ui."
---

# Next.js 프로젝트 초기화 스킬

Next.js + shadcn/ui 개발환경을 처음 만드는 사람을 위한 스킬이다. macOS · Linux · Windows를 모두 지원한다.
패키지 매니저는 npm으로 고정한다. Node.js에 기본으로 들어 있어 따로 설치할 게 없고, 초보자에게 고를 이유가 없는 선택지를 줄이기 위해서다.

## 진행 방식

사용자는 코딩이 처음인 초보자다. 전문 용어는 풀어서 설명하고, 메시지는 짧고 분명하게 쓴다.
단계를 시작할 때 무엇을 하는지 한 문장으로 말하고, 끝나면 결과를 ✅/❌ 한 줄로 알려 준다.
이 스킬은 Node.js 확인, 프로젝트 생성, shadcn/ui 설치, 빌드 확인까지만 한다. 화면 만들기 같은 다음 작업은 완료 메시지에서 제안만 한다.
단계가 실패하면 거기서 멈추고, 원인을 쉬운 말로 설명한 뒤 사용자가 할 다음 행동 하나를 알려 준다.

---

## 시작 메시지 (예시)

```
안녕하세요! Next.js 프로젝트 초기화를 시작합니다 🚀

다음 순서로 진행됩니다:
  [1/4] Node.js 확인
  [2/4] Next.js 프로젝트 생성
  [3/4] shadcn/ui 설치
  [4/4] 빌드 확인 + 개발 서버 안내

각 단계가 끝나면 ✅ 또는 ❌ 로 결과를 알려 드려요.
```

---

## [0/4] 설치 위치 확인

Claude Code를 켠 지금 폴더에 앱을 만든다. 이후 다른 스킬도 모두 이 폴더를 기준으로 동작하기 때문이다.

```bash
node -e "
const fs=require('fs');
const files=fs.readdirSync('.').filter(f=>f!=='.git'&&f!=='.DS_Store');
console.log('위치: '+process.cwd());
console.log('파일: '+(files.length?files.slice(0,8).join(', '):'없음 (빈 폴더)'));
if(fs.existsSync('package.json')) console.log('HAS_PACKAGE_JSON');
"
```

- `HAS_PACKAGE_JSON` → 이미 다른 프로젝트가 있는 폴더다. 여기에 설치하면 기존 프로젝트와 섞이므로 멈추고 이렇게 안내한다:
  ```
  이 폴더에는 이미 다른 프로젝트가 있어요.
  새 앱은 새 폴더에서 시작하는 게 안전해요:
    1. 원하는 곳에 새 폴더를 만드세요 (예: my-first-app)
    2. 그 폴더에서 Claude Code를 다시 켜세요
    3. /nextjs-init 을 다시 실행하세요
  ```
- 폴더가 홈 폴더(`~`)나 바탕화면처럼 앱 폴더로 보이지 않으면 위와 같이 새 폴더를 권한다.
- 그 외에는 AskUserQuestion으로 "이 폴더에 앱을 만들까요?"를 확인한다 (옵션: "네, 여기에 만들게요" / "다른 폴더에서 할게요").
  "다른 폴더"를 고르면 위 안내를 보여 주고 끝낸다.

폴더에 Claude 관련 파일(CLAUDE.md, .claude/ 등)이 있어도 괜찮다고 알려 준다. 기존 파일은 그대로 두고 새 파일만 추가한다.

---

## [1/4] Node.js 확인

Next.js 16은 Node.js 20.9.0 이상이 필요하다.

```bash
node -e "const v=process.versions.node.split('.').map(Number); const ok=(v[0]>20||(v[0]===20&&v[1]>=9)); console.log(ok?'PASS:'+process.versions.node:'FAIL:'+process.versions.node)"
```

- `PASS:X.X.X` → ✅ `[1/4] Node.js vX.X.X 확인 완료`
- `FAIL:X.X.X` 또는 `node` 명령이 없음 → Node.js 설치가 필요하다.

### Node.js 설치 / 업데이트 (필요할 때만)

`nvm`을 이미 쓰고 있으면(`nvm --version` 성공) `nvm install --lts && nvm use --lts`로 올린다.
그 외에는 공식 설치 파일을 안내한다. 클릭만으로 끝나고 운영체제별 명령어를 다룰 필요가 없어 초보자가 가장 덜 막힌다:

```
Node.js를 설치해 주세요 (약 2분):
  1. https://nodejs.org 접속
  2. "LTS" 버전 설치 파일을 받아서 실행 → 계속 "다음"
  3. 설치가 끝나면 터미널(또는 Claude Code)을 껐다가 다시 켜 주세요
  4. 다시 켠 뒤 /nextjs-init 을 실행하면 이어서 진행돼요
```

설치 직후에는 터미널을 새로 열어야 반영되는 경우가 많으므로, 같은 세션에서 다시 확인해 `FAIL`이면 재시작을 안내하고 멈춘다.

---

## [2/4] Next.js 프로젝트 생성

create-next-app은 빈 폴더에 설치하도록 만들어져 있어서, 임시 폴더 `vck-setup-temp`에 만든 뒤 현재 폴더로 합친다.
공식 문서 기준 명령어다 (2026-09 검증, Next.js 16).

`--disable-git`은 create-next-app이 git 저장소를 따로 만들지 않게 한다. git은 `/git-flow`에서 GitHub 백업과 함께 설정하고,
폴더에 이미 있던 git 기록과 섞이는 것도 막기 위해서다. 임시 폴더 이름은 `.`(점)으로 시작하면 안 된다 (npm이 거부한다).

**2-A. 임시 폴더에 생성** (의존성은 합친 뒤 설치하므로 `--skip-install`로 빠르게)

```bash
npx create-next-app@latest vck-setup-temp --typescript --eslint --tailwind --app --src-dir --import-alias "@/*" --use-npm --yes --skip-install --disable-git
```

**2-B. 현재 폴더로 병합 + 임시 폴더 삭제 + package.json 이름 정리**

create-next-app은 `CLAUDE.md`(내용: `@AGENTS.md`)와 `AGENTS.md`(최신 Next.js 문서를 먼저 읽으라는 안내)도 만든다.
이미 있는 파일은 덮어쓰지 않고, 사용자의 `CLAUDE.md`를 지켰다면 `@AGENTS.md` 한 줄만 이어 붙여 Next.js 안내도 함께 읽히게 한다:

```bash
node -e "
const fs=require('fs'), path=require('path');
const tmp='vck-setup-temp';
if(!fs.existsSync(tmp)){console.log('❌ FAIL: 임시 폴더가 없습니다 (2-A 실패)'); process.exit(1)}
const kept=fs.readdirSync(tmp).filter(f=>fs.existsSync(f));
fs.cpSync(tmp, '.', { recursive: true, force: false, errorOnExist: false });
fs.rmSync(tmp, { recursive: true, force: true });
if(fs.existsSync('AGENTS.md') && fs.existsSync('CLAUDE.md') && !/@AGENTS\.md/.test(fs.readFileSync('CLAUDE.md','utf8'))){
  fs.appendFileSync('CLAUDE.md','\n@AGENTS.md\n');
}
const pkg=JSON.parse(fs.readFileSync('package.json','utf8'));
pkg.name=path.basename(process.cwd()).toLowerCase().replace(/[^a-z0-9-]/g,'-').replace(/^-+|-+$/g,'')||'my-app';
fs.writeFileSync('package.json', JSON.stringify(pkg,null,2)+'\n');
console.log('✅ 병합 완료 · 프로젝트명: '+pkg.name+' · 그대로 둔 기존 파일: '+(kept.join(', ')||'없음'));
"
```

**2-C. 의존성 설치**

```bash
npm install
```

성공하면 ✅ `[2/4] Next.js 프로젝트 생성 완료`

---

## [3/4] shadcn/ui 설치

대화형 선택(Style/Color)이 뜨면 에이전트 환경에서는 멈추므로 `-d`(기본값), `-y`(확인 생략) 플래그로 실행한다.
색상은 나중에 `components.json`에서 바꾸거나 "색을 바꿔 줘"라고 말하면 된다.

```bash
npx shadcn@latest init -d
npx shadcn@latest add button card input label dialog sonner badge separator skeleton -y
```

`src/components/ui`에 컴포넌트 파일이 생겼으면 ✅ `[3/4] shadcn/ui 설치 완료 — 9개 컴포넌트`

---

## [4/4] 빌드 확인 + 개발 서버 안내

### 4-A. 빌드 확인

```bash
npm run build
```

Next.js 16은 빌드하면서 페이지 타입(`LayoutProps` 등)을 만들고 타입 검사까지 한다. 새 프로젝트에서 `tsc --noEmit`만 따로 돌리면
이 타입이 아직 없어서 가짜 오류가 나므로, 빌드로 확인한다.

- 성공 → ✅ "빌드 통과 — 앱이 정상이에요"
- 실패 → ❌ 오류 내용을 쉬운 말로 설명하고 고친 뒤 다시 빌드한다.

### 4-B. 개발 서버 실행 안내

개발 서버는 계속 켜져 있는 프로그램이라, 에이전트가 실행하면 터미널을 차지한 채 멈춘다.
명령어를 안내하고 사용자가 직접 실행하게 한다 (백그라운드 실행이 가능한 환경이면 백그라운드로 실행해도 된다).

```
🚀 개발 서버 실행 방법

  npm run dev

위 명령어를 입력하고 Enter를 누르세요. 그러면:

  ✅ 브라우저에서 http://localhost:3000 으로 접속하면 내 앱이 보여요.

  ℹ️ 화면에 글자가 멈춘 것처럼 보여도 고장 난 게 아니에요!
     서버가 "계속 실행 중"이라 원래 그래요.

  ⛔ 서버를 끄려면: 터미널에서 Ctrl + C (맥도 Ctrl)

  💡 서버를 켠 채로 다른 명령어를 쓰려면 "새 터미널 창"을 하나 더 여세요.

  💾 코드를 수정하고 저장하면 브라우저가 자동으로 새로고침돼요.
```

---

## 완료 메시지 (예시)

```
🎉 Next.js 프로젝트 준비 완료!

✅ [1/4] Node.js  — vX.X.X
✅ [2/4] Next.js  — vX.X.X
✅ [3/4] shadcn/ui — 9개 컴포넌트
✅ [4/4] 빌드 통과 — 개발 서버: http://localhost:3000

📁 프로젝트 구조:
  src/app/           → 페이지 파일 (여기서 개발 시작)
  src/components/ui/ → shadcn 컴포넌트 (버튼, 카드 등)
  src/lib/           → 유틸리티 함수
  AGENTS.md          → Claude가 최신 Next.js 문서를 참고하게 하는 안내 (지우지 마세요)

💡 다음 단계:
  - 만들고 싶은 걸 그냥 말로 설명하세요. 예: "할 일 목록 앱 만들어줘"
  - src/app/page.tsx 파일이 첫 화면이에요
  - 컴포넌트 더 추가: npx shadcn@latest add [컴포넌트명]
  - 전체 컴포넌트 목록: https://ui.shadcn.com/docs/components
  - 코드를 GitHub에 백업하려면: /git-flow
```

---

## 오류 처리 안내

| 상황 | 원인 | 해결 방법 |
|------|------|-----------|
| `node: command not found` | Node.js 미설치 또는 설치 후 터미널 미재시작 | nodejs.org에서 LTS 설치 → 터미널(Claude Code) 재시작 |
| `EACCES` 권한 오류 (macOS/Linux) | npm 전역 폴더 권한 없음 | nodejs.org 설치 파일로 다시 설치하거나 nvm 사용 |
| `EACCES` 권한 오류 (Windows) | 관리자 권한 없음 | 터미널을 "관리자 권한으로 실행" 후 재시도 |
| `port 3000 already in use` | 이미 다른 개발 서버가 켜져 있음 | 켜 둔 터미널에서 Ctrl+C, 또는 `npx kill-port 3000` |
| `components.json` 없음 | shadcn init 미완료 | `npx shadcn@latest init -d` 재실행 |
| `Cannot find module '@/lib/utils'` | shadcn init이 중간에 끊김 | `npx shadcn@latest init -d` 재실행 |
| `npm warn install-scripts ...` 경고 | npm이 설치 스크립트 승인 여부를 알려 주는 안내 | 빌드가 통과하면 무시해도 된다 |
| `tsc`에서 `Cannot find name 'LayoutProps'` | Next.js 16 타입이 아직 생성되지 않음 | `npm run build`(또는 `npx next typegen`) 후 다시 확인 |
| 네트워크 오류 | 인터넷 연결 문제 | `npm ping` 으로 레지스트리 연결 확인 |

---

## 명령어 출처 (2026-09 검증)

| 도구 | 명령어 | 출처 |
|------|--------|------|
| Next.js 생성 | `npx create-next-app@latest` | nextjs.org/docs/app/api-reference/cli/create-next-app |
| shadcn | `npx shadcn@latest` | ui.shadcn.com/docs/cli |
| Next.js 16 최소 요구 Node.js | v20.9.0 | next 패키지 `engines` |
