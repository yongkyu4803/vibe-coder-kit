---
# Legacy fields (kept for backward compatibility)
name: nextjs-init
description: "Next.js 프로젝트 초기화 스킬. 환경 점검(Node.js/git) → Next.js App Router + TypeScript + Tailwind 설치 → shadcn/ui 세팅까지 현재 디렉토리에 CLI로 자동 진행. Use when user wants to scaffold a new Next.js project with shadcn/ui."

# Metadata System Fields
skill_id: DEV-04
skill_name: nextjs-init
aliases:
  - nextjs
  - next-init
  - next-setup
  - nextjs-setup
  - 넥스트js
  - 넥스트초기화
category: development
priority: high
version: 1.8.0
tags:
  - nextjs
  - shadcn
  - typescript
  - tailwind
  - frontend
  - setup
  - scaffold
usage_count: 0
last_used: null
created_at: "2026-06-15"
updated_at: "2026-06-15"
author: SuperClaude
maintainer: ykpark
---

# Next.js 프로젝트 초기화 스킬

Next.js + shadcn/ui 개발환경을 처음 만드는 분을 위한 스킬입니다.
각 단계마다 설치 결과를 즉시 검증(harness)하며, 문제가 있으면 멈추고 해결 방법을 안내합니다.
macOS · Linux · Windows 모두 지원합니다.

---

## 시작 메시지

스킬 시작 시 아래 내용을 사용자에게 출력한다:

```
안녕하세요! Next.js 프로젝트 초기화를 시작합니다 🚀

다음 순서로 진행됩니다:
  [1/6] OS 및 Node.js 환경 확인
  [2/6] git 설치 확인
  [3/6] 패키지 매니저 준비
  [4/6] Next.js 프로젝트 생성
  [5/6] shadcn/ui 설치
  [6/6] 개발 서버 실행 확인

각 단계가 끝나면 ✅ 또는 ❌ 로 결과를 알려드립니다.
```

---

## Phase -1 — 프로젝트 폴더 준비 (꼭 읽고 사용자에게 알려주세요)

> 💡 **먼저 사용자에게 이 상황을 설명한다 (중요):**
>
> ```
> 잠깐, 알아두실 점이 있어요 😊
>
> Next.js는 원래 "빈 폴더"에 설치되도록 만들어졌어요.
> 그런데 이 폴더에서 Claude Code를 먼저 켜셨다면, 이미 Claude 관련
> 파일(CLAUDE.md, .claude/ 등)이 들어있습니다.
>
> 그 상태로 그냥 설치하면 "폴더가 비어있지 않다"는 오류가 나요.
> 그래서 저는 임시 폴더에 깔끔하게 만든 뒤, 현재 폴더로 합치는 방식으로
> 오류 없이 설치합니다. (기존 Claude 파일은 그대로 보존돼요. 자동으로 처리하니
> 신경 쓰지 않으셔도 됩니다!)
> ```

### -1-A. 현재 위치와 폴더 상태 확인

```bash
node -e "
const fs=require('fs');
const files=fs.readdirSync('.').filter(f=>f!=='.git'&&f!=='.DS_Store');
console.log('위치: '+process.cwd());
console.log('상태: '+(files.length===0?'EMPTY (빈 폴더)':'HAS_FILES('+files.length+'개): '+files.slice(0,8).join(', ')));
"
```

현재 위치가 앱을 만들 곳이 맞는지 사용자에게 확인한다.

### -1-B. 설치 위치 결정

AskUserQuestion으로 선택받는다:

- **이 폴더에 설치 (추천)** — Claude를 켠 지금 이 폴더에 그대로 설치.
  Claude 파일이 있어도 자동 병합되어 오류가 없다. → `INSTALL_MODE = here`
- 새 하위 폴더를 만들어 설치 — 폴더 이름을 추가로 입력받는다(영문/숫자/하이픈,
  예: `my-first-app`). → `INSTALL_MODE = subfolder`, `PROJECT_NAME = 입력값`

> 빈 폴더든 Claude 파일이 있든, "이 폴더에 설치"는 항상 동일한 **안전 병합 방식**으로
> 처리되므로 어느 경우에도 오류가 없다. Phase 4에서 모드에 따라 분기한다.

---

## Phase 0 — 시작 전 사용자 질문

AskUserQuestion으로 패키지 매니저 하나만 확인한다:

**Q. 어떤 패키지 매니저를 사용하시겠어요?**
- `npm` — 가장 기본, 별도 설치 없음 (처음이라면 이걸 선택하세요)
- `pnpm` — 빠르고 디스크 공간 절약
- `bun` — 가장 빠름

선택한 값을 이후 모든 단계에서 `PKG_MANAGER` 변수로 사용한다.

> shadcn 색상·스타일은 설치 중 직접 선택할 수 있도록 인터랙티브로 진행한다.
> (기본값: style=default, color=neutral, CSS variables=yes)

---

## [1/6] OS 및 Node.js 환경 확인

### 1-A. OS 감지

```bash
node -e "console.log(process.platform)"
```

결과: `darwin`(macOS) · `linux` · `win32`(Windows)
이후 모든 분기에 이 값을 사용한다.

> node 명령 자체가 실패하면 → Node.js 미설치로 판단, 1-C로 이동.

### 1-B. Node.js 버전 하네스 검증

```bash
node -e "const v=process.versions.node.split('.').map(Number); const ok=(v[0]>18||(v[0]===18&&v[1]>=17)); console.log(ok?'PASS:'+process.versions.node:'FAIL:'+process.versions.node)"
```

- `PASS:X.X.X` → ✅ `[1/6] Node.js vX.X.X 확인 완료` 출력 후 1 단계 종료
- `FAIL:X.X.X` → "현재 Node.js vX.X.X는 너무 낮습니다 (필요: v18.17.0 이상). 업데이트합니다." → 1-C로 이동

### 1-C. Node.js 설치 / 업데이트 (필요 시)

**[macOS] nvm 존재 확인:**
```bash
node -e "const fs=require('fs'),os=require('os'); process.exit(fs.existsSync(os.homedir()+'/.nvm')?0:1)"
```

- exit 0 (nvm 있음):
```bash
export NVM_DIR="$HOME/.nvm" && [ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh" && nvm install --lts && nvm use --lts && nvm alias default lts/*
```

- exit 1 (nvm 없음, Homebrew 사용):
```bash
brew install node
```
  > brew도 없으면: `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"` 실행 후 재시도

**[Linux] nvm 설치 확인 후 진행:**
```bash
node -e "const fs=require('fs'),os=require('os'); process.exit(fs.existsSync(os.homedir()+'/.nvm')?0:1)"
```
- exit 0 (nvm 있음): macOS와 동일 명령어 실행
- exit 1 (nvm 없음, apt 계열):
```bash
curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash - && sudo apt-get install -y nodejs
```

**[Windows] nvm-windows 확인:**
```bash
nvm version
```
- 성공 → nvm-windows 있음:
```bash
nvm install lts && nvm use lts
```
  > Windows nvm-windows는 `--lts` 대신 `lts` 키워드 사용

- 실패 → winget으로 설치:
```bash
winget install CoreyButler.NVMforWindows
```
  > winget도 없으면 https://github.com/coreybutler/nvm-windows/releases 에서 설치 안내

### 1-D. 설치 후 하네스 재검증

```bash
node -e "const v=process.versions.node.split('.').map(Number); const ok=(v[0]>18||(v[0]===18&&v[1]>=17)); console.log(ok?'PASS:'+process.versions.node:'FAIL:'+process.versions.node)"
```

- `PASS` → ✅ `[1/6] Node.js vX.X.X 설치 완료`
- `FAIL` → ❌ 멈추고 사용자에게 수동 설치 안내: https://nodejs.org/en/download

---

## [2/6] git 설치 확인

### 2-A. 하네스 검증

```bash
git --version
```

- 성공 → ✅ `[2/6] git X.X.X 확인 완료`
- 실패 → OS별 설치:

**macOS:**
```bash
brew install git
```

**Linux:**
```bash
sudo apt-get install -y git
```

**Windows:**
```bash
winget install Git.Git
```

### 2-B. 설치 후 재검증

```bash
git --version
```

- 성공 → ✅ `[2/6] git 설치 완료`
- 실패 → ❌ https://git-scm.com 에서 수동 설치 안내

---

## [3/6] 패키지 매니저 준비

Phase 0에서 선택한 `PKG_MANAGER` 기준으로 진행한다.

### npm 선택 시

```bash
npm -v
```
- 성공 → ✅ `[3/6] npm vX.X.X 준비 완료`
- 실패 → Node.js 재설치 필요 (1단계로 돌아감)

### pnpm 선택 시

```bash
pnpm -v
```
- 성공 → ✅ `[3/6] pnpm vX.X.X 준비 완료`
- 실패 → 설치:
```bash
npm install -g pnpm
```
설치 후 재검증:
```bash
pnpm -v
```
- 성공 → ✅ `[3/6] pnpm 설치 완료`
- 실패 → ❌ "pnpm 설치에 실패했습니다. npm으로 다시 시도하시겠습니까?" (AskUserQuestion)

> ⚠️ **pnpm 사용자 주의 (v10+)**: pnpm은 보안상 의존성의 빌드 스크립트(`sharp` 등)를
> 기본 차단한다. 이 때문에 나중에 `pnpm dev`/`pnpm build`가
> `ERR_PNPM_IGNORED_BUILDS` 오류로 멈추거나 `shadcn init`이 중단될 수 있다.
> `pnpm install` 직후 아래를 한 번 실행해 빌드 스크립트를 승인한다:
> ```bash
> pnpm approve-builds
> ```
> 목록에서 `sharp`(있으면 `unrs-resolver`도)를 스페이스로 선택 → Enter → `y`.
> (npm·bun은 이 단계가 필요 없다.)

### bun 선택 시

```bash
bun -v
```
- 성공 → ✅ `[3/6] bun vX.X.X 준비 완료`
- 실패 → OS별 설치:

**macOS / Linux:**
```bash
curl -fsSL https://bun.com/install | bash
```

**Windows (PowerShell):**
```powershell
powershell -c "irm bun.sh/install.ps1|iex"
```

> Windows에서 Git Bash 환경이면 macOS/Linux 명령어를 먼저 시도한다.
> 설치 후 `bun -v`가 실패하면 터미널을 재시작하도록 안내한다 (PATH 갱신 필요).

설치 후 재검증:
```bash
bun -v
```
- 성공 → ✅ `[3/6] bun 설치 완료`
- 실패 → ❌ "터미널을 재시작한 뒤 다시 실행해 주세요."

### VS Code 감지 (선택)

```bash
code --version
```
- 성공 → "VS Code도 감지되었습니다 👍" 출력
- 실패 → "VS Code가 없습니다. https://code.visualstudio.com 에서 설치하면 더 편리합니다." 안내만 출력 (설치 강제 안 함)

---

## [4/6] Next.js 프로젝트 생성

Phase -1의 `INSTALL_MODE`에 따라 **방법 A** 또는 **방법 B** 중 하나로 진행한다.
공식 문서 기준 최신 명령어(2026-06 검증)이며, 패키지 매니저별로 앞부분만 다르다:
`npx create-next-app@latest` / `pnpm create next-app` / `bun create next-app`.

---

### 방법 A — 이 폴더에 설치 (`INSTALL_MODE = here`) ⭐ 기본

> 폴더가 비어있든 Claude 파일이 있든 **항상 오류 없이** 동작한다.
> 임시 폴더 `vck-setup-temp`에 깔끔하게 만든 뒤 현재 폴더로 합치고 임시 폴더를 지운다.

**A-1. 임시 폴더에 생성** (의존성은 합친 뒤 설치하므로 `--skip-install`로 빠르게)

npm:
```bash
npx create-next-app@latest vck-setup-temp --typescript --eslint --tailwind --app --src-dir --import-alias "@/*" --use-npm --yes --skip-install
```
pnpm:
```bash
pnpm create next-app vck-setup-temp --typescript --eslint --tailwind --app --src-dir --import-alias "@/*" --use-pnpm --yes --skip-install
```
bun:
```bash
bun create next-app vck-setup-temp --typescript --eslint --tailwind --app --src-dir --import-alias "@/*" --use-bun --yes --skip-install
```

> 임시 폴더 이름에 `.`(점)을 쓰면 안 된다 — npm이 "name cannot start with a period"로 거부한다.

**A-2. 현재 폴더로 병합 + 임시 폴더 삭제 + package.json 이름 정리**

```bash
node -e "
const fs=require('fs'), path=require('path');
const tmp='vck-setup-temp';
if(!fs.existsSync(tmp)){console.log('❌ FAIL: 임시 폴더가 없습니다 (A-1 실패)'); process.exit(1)}
fs.cpSync(tmp, '.', { recursive: true, force: true });   // 기존 Claude 파일은 보존, 생성물만 추가
fs.rmSync(tmp, { recursive: true, force: true });
const pkg=JSON.parse(fs.readFileSync('package.json','utf8'));
pkg.name=path.basename(process.cwd()).toLowerCase().replace(/[^a-z0-9-]/g,'-').replace(/^-+|-+$/g,'')||'my-app';
fs.writeFileSync('package.json', JSON.stringify(pkg,null,2)+'\n');
console.log('✅ 병합 완료 · 프로젝트명: '+pkg.name);
"
```

**A-3. 의존성 설치** (선택한 패키지 매니저로)

```bash
npm install      # 또는: pnpm install / bun install
```

→ 이후 [5/6]·[6/6]은 **현재 폴더**에서 그대로 진행하면 된다 (cd 불필요).

---

### 방법 B — 새 하위 폴더에 설치 (`INSTALL_MODE = subfolder`)

폴더가 새로 만들어지므로 충돌이 없다. 바로 생성한다 (`PROJECT_NAME` = Phase -1 입력값):

npm:
```bash
npx create-next-app@latest PROJECT_NAME --typescript --eslint --tailwind --app --src-dir --import-alias "@/*" --use-npm --yes
```
pnpm / bun도 동일 (`pnpm create next-app` / `bun create next-app`, `--use-pnpm` / `--use-bun`).

> ⚠️ **이후 [5/6]·[6/6]의 모든 명령은 `PROJECT_NAME` 폴더 안에서 실행한다.**
> `cd`는 Bash 호출마다 풀리므로, 각 명령을 `cd PROJECT_NAME && <명령>` 으로 묶거나
> 절대경로를 사용한다.

---

### 4-C. 설치 하네스 검증

방법 A는 현재 폴더(`.`), 방법 B는 `PROJECT_NAME` 폴더를 기준으로 확인한다:

```bash
node -e "const fs=require('fs'); const base='.'; /* 방법 B면 base를 'PROJECT_NAME'으로 */ const pkg=JSON.parse(fs.readFileSync(base+'/package.json','utf8')); const v=pkg.dependencies?.next||pkg.devDependencies?.next; console.log(v?'PASS:next@'+v:'FAIL')"
```

- `PASS:next@X.X.X` → ✅ `[4/6] Next.js vX.X.X 설치 완료`
- `FAIL` → ❌ "Next.js 설치에 실패했습니다. 오류 메시지를 확인해 주세요."

---

## [5/6] shadcn/ui 설치

### 5-A. shadcn 초기화

> ⚠️ **에이전트가 직접 실행하는 명령이다.** 대화형 프롬프트(Style/Color 선택)가 뜨면
> 비-TTY 환경에서 멈추므로, **`-d`(기본값) 플래그로 비대화형 실행**한다.
> 기본값은 style=default, color=neutral, CSS variables=yes. (색상은 나중에
> `components.json`에서 바꿀 수 있고, "색을 바꿔줘"라고 말해도 된다.)

**npm:**
```bash
npx shadcn@latest init -d
```

**pnpm:**
```bash
pnpm dlx shadcn@latest init -d
```

**bun:**
```bash
bunx shadcn@latest init -d
```

### 5-B. shadcn 초기화 하네스 검증 (+ utils.ts 보장)

shadcn 컴포넌트는 모두 `@/lib/utils`의 `cn` 헬퍼를 import한다. 이 파일은 `shadcn init`이
만들지만, **pnpm v10+에서 빌드 스크립트 차단(`ERR_PNPM_IGNORED_BUILDS`)으로 init이 중간에
끊기면 `utils.ts`가 누락**되어 이후 빌드가 깨진다. 그래서 여기서 존재를 보장한다:

```bash
node -e "
const fs=require('fs');
if(!fs.existsSync('components.json')){console.log('❌ FAIL: components.json 없음 — shadcn init 재실행 필요');process.exit(1)}
const dir=fs.existsSync('src')?'src/lib':'lib';
const utils=dir+'/utils.ts';
if(!fs.existsSync(utils)){
  fs.mkdirSync(dir,{recursive:true});
  fs.writeFileSync(utils,[\"import { clsx, type ClassValue } from 'clsx'\",\"import { twMerge } from 'tailwind-merge'\",'','export function cn(...inputs: ClassValue[]) {','  return twMerge(clsx(inputs))','}',''].join('\n'));
  console.log('✅ PASS: components.json 확인 · utils.ts 보강 생성');
} else {
  console.log('✅ PASS: components.json · utils.ts 확인');
}
"
```

- `PASS` → 계속 진행
- `FAIL` → ❌ "components.json이 없습니다. shadcn 초기화를 다시 시도합니다."

### 5-C. 기본 컴포넌트 일괄 설치

> `-y`로 확인 프롬프트를 건너뛴다(에이전트 실행 중 멈춤 방지).

```bash
# npm
npx shadcn@latest add button card input label dialog sonner badge separator skeleton -y

# pnpm
pnpm dlx shadcn@latest add button card input label dialog sonner badge separator skeleton -y

# bun
bunx shadcn@latest add button card input label dialog sonner badge separator skeleton -y
```

### 5-D. 컴포넌트 설치 하네스 검증

```bash
node -e "const fs=require('fs'); const dir=fs.existsSync('src/components/ui')?'src/components/ui':fs.existsSync('components/ui')?'components/ui':null; if(!dir){console.log('FAIL'); process.exit(1)} const files=fs.readdirSync(dir); console.log('PASS:'+files.length+'개 컴포넌트 ('+files.map(f=>f.replace('.tsx','')).join(', ')+')')"
```

- `PASS:N개 컴포넌트 (...)` → ✅ `[5/6] shadcn/ui 설치 완료 — N개 컴포넌트`
- `FAIL` → ❌ "컴포넌트 디렉토리를 찾을 수 없습니다. shadcn 초기화 상태를 확인해 주세요."

---

## [6/6] 개발 서버 실행 확인

### 6-A. 의존성 설치 확인

```bash
node -e "const fs=require('fs'); process.exit(fs.existsSync('node_modules')?0:1)"
```

- exit 1 → 의존성 누락, 설치 실행:
  - npm: `npm install`
  - pnpm: `pnpm install`
  - bun: `bun install`

### 6-B. TypeScript 타입 체크 (하네스)

```bash
npx tsc --noEmit
```

- 성공(exit 0) → ✅ "타입 오류 없음"
- 실패(exit 1) → ⚠️ "타입 오류가 있습니다. 오류 내용을 확인하지만 개발 서버는 계속 실행합니다."

### 6-C. 개발 서버 실행

> ⚠️ **이 명령은 에이전트가 직접 실행하지 않는다.** 개발 서버는 계속 켜져 있는
> 프로그램이라 터미널을 점유한다. 아래 명령어를 **사용자에게 안내하고 직접 실행하게** 한다.
> (또는 백그라운드 실행이 가능한 환경이면 백그라운드로 실행한다.)

사용자에게 아래 명령어와 설명을 함께 보여준다:

```bash
# npm 사용 시
npm run dev

# pnpm 사용 시
pnpm dev

# bun 사용 시
bun dev
```

그리고 반드시 아래 초보자 안내를 함께 출력한다:

```
🚀 개발 서버 실행 방법

위 명령어를 입력하고 Enter를 누르세요. 그러면:

  ✅ 브라우저에서 http://localhost:3000 으로 접속하면 내 앱이 보입니다.

  ℹ️ 화면에 글자가 멈춘 것처럼 보여도 고장난 게 아닙니다!
     서버가 "계속 실행 중"이라 원래 그렇습니다.

  ⛔ 서버를 끄려면: 터미널에서 Ctrl + C (맥도 Ctrl)

  💡 서버를 켠 채로 다른 명령어(예: 컴포넌트 추가)를 쓰려면
     "새 터미널 창"을 하나 더 열어서 사용하세요.

  💾 코드를 수정하고 저장하면 브라우저가 자동으로 새로고침됩니다.
```

---

## 완료 메시지

모든 단계가 끝나면 아래를 출력한다:

```
🎉 Next.js 프로젝트 준비 완료!

✅ [1/6] Node.js  — vX.X.X
✅ [2/6] git      — vX.X.X
✅ [3/6] [PKG_MANAGER] — vX.X.X
✅ [4/6] Next.js  — vX.X.X
✅ [5/6] shadcn/ui — 9개 컴포넌트
✅ [6/6] 개발 서버  — http://localhost:3000

📁 프로젝트 구조:
  src/app/           → 페이지 파일 (여기서 개발 시작)
  src/components/ui/ → shadcn 컴포넌트 (버튼, 카드 등)
  src/lib/           → 유틸리티 함수

📦 설치된 shadcn 컴포넌트 (9개):
  button · card · input · label · dialog
  sonner(알림) · badge · separator · skeleton

💡 다음 단계:
  - 만들고 싶은 걸 그냥 말로 설명하세요. 예: "할 일 목록 앱 만들어줘"
  - src/app/page.tsx 파일이 첫 화면입니다 (여기서 개발 시작)
  - 컴포넌트 더 추가: npx shadcn@latest add [컴포넌트명]
    (입력 폼이 필요하면: npx shadcn@latest add form)
  - 전체 컴포넌트 목록: https://ui.shadcn.com/docs/components
```

---

## 오류 처리 안내

| 상황 | 원인 | 해결 방법 |
|------|------|-----------|
| `EACCES` 권한 오류 (macOS/Linux) | npm 글로벌 설치 권한 없음 | `npm config set prefix ~/.npm-global` 실행 후 PATH에 `~/.npm-global/bin` 추가 |
| `EACCES` 권한 오류 (Windows) | 관리자 권한 없음 | 터미널을 "관리자 권한으로 실행" 후 재시도 |
| `ENOENT` 파일을 찾을 수 없음 | 디렉토리 문제 | `node -e "console.log(process.cwd())"` 로 현재 위치 확인 |
| `port 3000 already in use` | 포트 충돌 | `npx kill-port 3000` 실행 후 재시작 |
| `nvm: command not found` | 셸 프로파일 미로드 | 터미널 재시작 또는 `source ~/.zshrc` / `source ~/.bashrc` |
| bun 설치 후 `command not found` | PATH 미갱신 | 터미널 재시작 또는 `source ~/.bashrc` |
| `components.json` 없음 | shadcn init 미완료 | shadcn init 명령어 재실행 |
| `ERR_PNPM_IGNORED_BUILDS` (pnpm) | pnpm v10+가 빌드 스크립트(sharp 등) 차단 | `pnpm approve-builds` 실행 → sharp 선택(스페이스) → Enter → y. 이후 `pnpm dev`/`build` 정상 |
| `Cannot find module '@/lib/utils'` | shadcn init이 중간에 끊겨 utils.ts 누락 | [5/6] 5-B 하네스가 자동 보강. 수동으로는 `src/lib/utils.ts`에 cn 헬퍼 생성 |
| 네트워크 오류 | 인터넷 연결 문제 | `npm ping` 으로 레지스트리 연결 확인 |

---

## 명령어 출처 (2026-06 검증)

| 도구 | 명령어 | 출처 |
|------|--------|------|
| Next.js 생성 (npm) | `npx create-next-app@latest` | nextjs.org/docs/app/api-reference/cli/create-next-app |
| Next.js 생성 (pnpm) | `pnpm create next-app` | 동일 |
| Next.js 생성 (bun) | `bun create next-app` | 동일 |
| shadcn | `npx shadcn@latest` | ui.shadcn.com/docs/cli |
| bun 설치 (macOS/Linux) | `curl -fsSL https://bun.com/install \| bash` | bun.com/docs/installation |
| bun 설치 (Windows) | `powershell -c "irm bun.sh/install.ps1\|iex"` | 동일 |
| Node.js 최신 LTS | v24.16.0 | nodejs.org/en/download |
| Next.js 최소 요구 Node.js | v18.17.0 | nextjs.org |
