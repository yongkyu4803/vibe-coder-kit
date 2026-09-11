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
version: 1.9.0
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
updated_at: "2026-09-12"
author: SuperClaude
maintainer: ykpark
---

# Next.js 프로젝트 초기화 스킬

Next.js + shadcn/ui 개발환경을 처음 만드는 사람을 위한 스킬이다. macOS · Linux · Windows를 모두 지원한다.

## 진행 방식

사용자는 코딩이 처음인 초보자다. 전문 용어는 풀어서 설명하고, 메시지는 짧고 분명하게 쓴다.
단계를 시작할 때 무엇을 하는지 한 문장으로 말하고, 끝나면 결과를 ✅/❌ 한 줄로 알려 준다.
이 스킬은 개발 도구 확인, 프로젝트 생성, shadcn/ui 설치, 빌드 확인까지만 한다. 화면 만들기 같은 다음 작업은 완료 메시지에서 제안만 한다.
단계가 실패하면 거기서 멈추고, 원인을 쉬운 말로 설명한 뒤 사용자가 할 다음 행동 하나를 알려 준다.

---

## 시작 메시지 (예시)

```
안녕하세요! Next.js 프로젝트 초기화를 시작합니다 🚀

다음 순서로 진행됩니다:
  [1/6] OS 및 Node.js 환경 확인
  [2/6] git 설치 확인
  [3/6] 패키지 매니저 준비
  [4/6] Next.js 프로젝트 생성
  [5/6] shadcn/ui 설치
  [6/6] 빌드 확인 + 개발 서버 안내

각 단계가 끝나면 ✅ 또는 ❌ 로 결과를 알려 드려요.
```

---

## Phase -1 — 프로젝트 폴더 준비

Next.js 설치 도구(create-next-app)는 빈 폴더에 설치하도록 만들어져 있다. 이 폴더에서 Claude Code를 먼저 켰다면
Claude 관련 파일(CLAUDE.md, .claude/ 등)이 이미 있어서, 그대로 설치하면 "폴더가 비어 있지 않다"는 오류가 난다.
그래서 임시 폴더에 만든 뒤 현재 폴더로 합친다. 먼저 사용자에게 이렇게 설명한다:

```
잠깐, 알아 두실 점이 있어요 😊

Next.js는 원래 "빈 폴더"에 설치되도록 만들어졌어요.
이 폴더에는 이미 Claude 관련 파일(CLAUDE.md, .claude/ 등)이 있을 수 있어서,
임시 폴더에 깔끔하게 만든 뒤 지금 폴더로 합치는 방식으로 설치할게요.
이미 있는 파일은 그대로 두고 새 파일만 추가하니 걱정하지 않으셔도 돼요.
```

### -1-A. 현재 위치와 폴더 상태 확인

```bash
node -e "
const fs=require('fs');
const files=fs.readdirSync('.').filter(f=>f!=='.git'&&f!=='.DS_Store');
console.log('위치: '+process.cwd());
console.log('상태: '+(files.length===0?'EMPTY (빈 폴더)':'HAS_FILES('+files.length+'개): '+files.slice(0,8).join(', ')));
if(fs.existsSync('package.json')) console.log('HAS_PACKAGE_JSON');
"
```

현재 위치가 앱을 만들 곳이 맞는지 사용자에게 확인한다.
`HAS_PACKAGE_JSON`이 나오면 이미 다른 프로젝트가 있는 폴더일 수 있다. 이 폴더에 합치면 기존 `package.json`이 남아 설치가 꼬이므로, 아래에서 "새 하위 폴더"를 권한다.

### -1-B. 설치 위치 결정

AskUserQuestion으로 선택받는다:

- **이 폴더에 설치 (추천)** — Claude를 켠 지금 이 폴더에 설치. 기존 파일은 보존하고 새 파일만 합친다. → `INSTALL_MODE = here`
- 새 하위 폴더를 만들어 설치 — 폴더 이름을 추가로 받는다 (영문/숫자/하이픈, 예: `my-first-app`). → `INSTALL_MODE = subfolder`, `PROJECT_NAME = 입력값`

---

## Phase 0 — 패키지 매니저 선택

AskUserQuestion으로 하나만 확인한다:

**Q. 어떤 패키지 매니저를 사용하시겠어요?**
- `npm` — 가장 기본, 별도 설치 없음 (처음이라면 이걸 선택하세요)
- `pnpm` — 빠르고 디스크 공간 절약
- `bun` — 가장 빠름

고른 값을 이후 모든 단계에서 `PKG_MANAGER`로 쓴다.
shadcn 색상·스타일은 기본값(style=default, color=neutral, CSS variables=yes)으로 설치하고, 나중에 바꿀 수 있다.

---

## [1/6] OS 및 Node.js 환경 확인

### 1-A. OS 감지

```bash
node -e "console.log(process.platform)"
```

결과: `darwin`(macOS) · `linux` · `win32`(Windows). 이후 OS별 분기에 이 값을 쓴다.
node 명령 자체가 실패하면 Node.js가 없는 것이므로 1-C로 간다.

### 1-B. Node.js 버전 확인

Next.js 16은 Node.js 20.9.0 이상이 필요하다.

```bash
node -e "const v=process.versions.node.split('.').map(Number); const ok=(v[0]>20||(v[0]===20&&v[1]>=9)); console.log(ok?'PASS:'+process.versions.node:'FAIL:'+process.versions.node)"
```

- `PASS:X.X.X` → ✅ `[1/6] Node.js vX.X.X 확인 완료`
- `FAIL:X.X.X` → "지금 Node.js vX.X.X는 너무 낮아요 (필요: v20.9.0 이상). 업데이트할게요." → 1-C

### 1-C. Node.js 설치 / 업데이트 (필요할 때만)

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
  brew도 없으면 `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"` 실행 후 다시 시도한다.

**[Linux] nvm 확인 후 진행:**
```bash
node -e "const fs=require('fs'),os=require('os'); process.exit(fs.existsSync(os.homedir()+'/.nvm')?0:1)"
```
- exit 0 (nvm 있음): macOS와 같은 명령어
- exit 1 (nvm 없음, apt 계열):
```bash
curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash - && sudo apt-get install -y nodejs
```

**[Windows] nvm-windows 확인:**
```bash
nvm version
```
- 성공 → nvm-windows 있음 (Windows는 `--lts` 대신 `lts` 키워드를 쓴다):
```bash
nvm install lts && nvm use lts
```
- 실패 → winget으로 설치:
```bash
winget install CoreyButler.NVMforWindows
```
  winget도 없으면 https://github.com/coreybutler/nvm-windows/releases 에서 설치하도록 안내한다.

### 1-D. 설치 후 다시 확인

```bash
node -e "const v=process.versions.node.split('.').map(Number); const ok=(v[0]>20||(v[0]===20&&v[1]>=9)); console.log(ok?'PASS:'+process.versions.node:'FAIL:'+process.versions.node)"
```

- `PASS` → ✅ `[1/6] Node.js vX.X.X 설치 완료`
- `FAIL` → ❌ 멈추고 수동 설치를 안내한다: https://nodejs.org/en/download (터미널을 새로 열어야 반영되는 경우가 많다)

---

## [2/6] git 설치 확인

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

설치 후 `git --version`으로 다시 확인한다. 그래도 실패하면 ❌ https://git-scm.com 에서 수동 설치를 안내한다.

---

## [3/6] 패키지 매니저 준비

Phase 0에서 고른 `PKG_MANAGER` 기준으로 진행한다.

### npm

```bash
npm -v
```
- 성공 → ✅ `[3/6] npm vX.X.X 준비 완료`
- 실패 → Node.js를 다시 설치해야 한다 (1단계로)

### pnpm

```bash
pnpm -v
```
- 성공 → ✅ `[3/6] pnpm vX.X.X 준비 완료`
- 실패 → `npm install -g pnpm`으로 설치한 뒤 `pnpm -v`로 다시 확인. 그래도 실패하면 "pnpm 설치에 실패했어요. npm으로 진행할까요?"를 묻는다 (AskUserQuestion).

pnpm v10+ 참고: pnpm은 보안상 의존성의 빌드 스크립트(`sharp` 등)를 기본으로 막는다. 그래서 나중에 `pnpm dev`/`pnpm build`가
`ERR_PNPM_IGNORED_BUILDS` 오류로 멈추거나 `shadcn init`이 중간에 끊길 수 있다. `pnpm install` 직후 한 번 실행해 승인한다:
```bash
pnpm approve-builds
```
목록에서 `sharp`(있으면 `unrs-resolver`도)를 스페이스로 선택 → Enter → `y`. (npm·bun은 필요 없다)

### bun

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

Windows의 Git Bash 환경이면 macOS/Linux 명령어를 먼저 시도한다.
설치 후 `bun -v`가 실패하면 PATH가 아직 갱신되지 않은 것이므로 터미널을 재시작하도록 안내한다.

### VS Code 감지 (선택)

```bash
code --version
```
- 성공 → "VS Code도 감지되었어요 👍"
- 실패 → "VS Code가 있으면 더 편해요: https://code.visualstudio.com" 안내만 한다 (설치를 강요하지 않는다)

---

## [4/6] Next.js 프로젝트 생성

Phase -1의 `INSTALL_MODE`에 따라 **방법 A** 또는 **방법 B**로 진행한다.
공식 문서 기준 명령어(2026-09 검증, Next.js 16)이며, 패키지 매니저별로 앞부분만 다르다:
`npx create-next-app@latest` / `pnpm create next-app` / `bun create next-app`.

`--disable-git`은 create-next-app이 git 저장소를 따로 만들지 않게 한다. git은 `/git-flow`에서 GitHub 백업과 함께
설정하고, 폴더에 이미 있던 git 기록과 섞이는 것도 막기 위해서다.

---

### 방법 A — 이 폴더에 설치 (`INSTALL_MODE = here`) ⭐ 기본

임시 폴더 `vck-setup-temp`에 만든 뒤 현재 폴더로 합치고 임시 폴더를 지운다.

**A-1. 임시 폴더에 생성** (의존성은 합친 뒤 설치하므로 `--skip-install`로 빠르게)

npm:
```bash
npx create-next-app@latest vck-setup-temp --typescript --eslint --tailwind --app --src-dir --import-alias "@/*" --use-npm --yes --skip-install --disable-git
```
pnpm:
```bash
pnpm create next-app vck-setup-temp --typescript --eslint --tailwind --app --src-dir --import-alias "@/*" --use-pnpm --yes --skip-install --disable-git
```
bun:
```bash
bun create next-app vck-setup-temp --typescript --eslint --tailwind --app --src-dir --import-alias "@/*" --use-bun --yes --skip-install --disable-git
```

임시 폴더 이름은 `.`(점)으로 시작하면 안 된다 — npm이 "name cannot start with a period"로 거부한다.

**A-2. 현재 폴더로 병합 + 임시 폴더 삭제 + package.json 이름 정리**

create-next-app은 `CLAUDE.md`(내용: `@AGENTS.md`)와 `AGENTS.md`(최신 Next.js 문서를 먼저 읽으라는 안내)도 만든다.
이미 있는 파일은 덮어쓰지 않고, 사용자의 `CLAUDE.md`를 지켰다면 `@AGENTS.md` 한 줄만 이어 붙여 Next.js 안내도 함께 읽히게 한다:

```bash
node -e "
const fs=require('fs'), path=require('path');
const tmp='vck-setup-temp';
if(!fs.existsSync(tmp)){console.log('❌ FAIL: 임시 폴더가 없습니다 (A-1 실패)'); process.exit(1)}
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

**A-3. 의존성 설치** (고른 패키지 매니저로)

```bash
npm install      # 또는: pnpm install / bun install
```

이후 [5/6]·[6/6]은 현재 폴더에서 그대로 진행한다.

---

### 방법 B — 새 하위 폴더에 설치 (`INSTALL_MODE = subfolder`)

새 폴더가 만들어지므로 충돌이 없다 (`PROJECT_NAME` = Phase -1 입력값):

npm:
```bash
npx create-next-app@latest PROJECT_NAME --typescript --eslint --tailwind --app --src-dir --import-alias "@/*" --use-npm --yes --disable-git
```
pnpm / bun도 같다 (`pnpm create next-app` / `bun create next-app`, `--use-pnpm` / `--use-bun`).

이후 [5/6]·[6/6]의 명령은 모두 `PROJECT_NAME` 폴더 안에서 실행해야 한다.
각 명령을 `cd PROJECT_NAME && <명령>`처럼 폴더를 명시해서 실행하면 위치가 헷갈리지 않는다.

---

### 4-C. 설치 확인

방법 A는 현재 폴더(`.`), 방법 B는 `PROJECT_NAME` 폴더를 기준으로 확인한다:

```bash
node -e "const fs=require('fs'); const base='.'; /* 방법 B면 base를 'PROJECT_NAME'으로 */ const pkg=JSON.parse(fs.readFileSync(base+'/package.json','utf8')); const v=pkg.dependencies?.next||pkg.devDependencies?.next; console.log(v?'PASS:next@'+v:'FAIL')"
```

- `PASS:next@X.X.X` → ✅ `[4/6] Next.js vX.X.X 설치 완료`
- `FAIL` → ❌ "Next.js 설치에 실패했어요." 오류 메시지를 쉬운 말로 설명한다.

---

## [5/6] shadcn/ui 설치

### 5-A. shadcn 초기화

에이전트가 직접 실행하는 명령이다. 대화형 선택(Style/Color)이 뜨면 에이전트 환경에서는 멈추므로 `-d`(기본값) 플래그로 실행한다.
색상은 나중에 `components.json`에서 바꾸거나 "색을 바꿔 줘"라고 말하면 된다.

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

### 5-B. 초기화 확인 (+ utils.ts 보장)

shadcn 컴포넌트는 모두 `@/lib/utils`의 `cn` 헬퍼를 가져다 쓴다. 이 파일은 `shadcn init`이 만들지만,
pnpm v10+에서 빌드 스크립트 차단(`ERR_PNPM_IGNORED_BUILDS`)으로 init이 중간에 끊기면 `utils.ts`가 빠져서
이후 빌드가 깨진다. 그래서 여기서 있는지 확인하고 없으면 만든다:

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

- `FAIL` → shadcn 초기화를 다시 실행한다.

### 5-C. 기본 컴포넌트 설치

`-y`로 확인 질문을 건너뛴다 (에이전트 실행 중 멈춤 방지):

```bash
# npm
npx shadcn@latest add button card input label dialog sonner badge separator skeleton -y

# pnpm
pnpm dlx shadcn@latest add button card input label dialog sonner badge separator skeleton -y

# bun
bunx shadcn@latest add button card input label dialog sonner badge separator skeleton -y
```

설치된 컴포넌트 수를 확인해 완료 메시지에 쓴다:

```bash
node -e "const fs=require('fs'); const dir=fs.existsSync('src/components/ui')?'src/components/ui':fs.existsSync('components/ui')?'components/ui':null; if(!dir){console.log('FAIL'); process.exit(1)} const files=fs.readdirSync(dir); console.log('PASS:'+files.length+'개 컴포넌트 ('+files.map(f=>f.replace('.tsx','')).join(', ')+')')"
```

- `PASS:N개 컴포넌트 (...)` → ✅ `[5/6] shadcn/ui 설치 완료 — N개 컴포넌트`
- `FAIL` → ❌ "컴포넌트 폴더를 찾을 수 없어요." shadcn 초기화 상태를 확인한다.

---

## [6/6] 빌드 확인 + 개발 서버 안내

### 6-A. 의존성 확인

```bash
node -e "const fs=require('fs'); process.exit(fs.existsSync('node_modules')?0:1)"
```

- exit 1 → 의존성이 빠졌으므로 설치한다: `npm install` / `pnpm install` / `bun install`

### 6-B. 빌드 확인

```bash
npm run build      # 또는: pnpm build / bun run build
```

Next.js 16은 빌드하면서 페이지 타입(`LayoutProps` 등)을 만들고 타입 검사까지 한다. 새 프로젝트에서 `tsc --noEmit`만 따로 돌리면
이 타입이 아직 없어서 가짜 오류가 나므로, 빌드로 확인한다.

- 성공 → ✅ "빌드 통과 — 앱이 정상이에요"
- 실패 → ❌ 오류 내용을 쉬운 말로 설명하고 고친 뒤 다시 빌드한다.

### 6-C. 개발 서버 실행 안내

개발 서버는 계속 켜져 있는 프로그램이라, 에이전트가 실행하면 터미널을 차지한 채 멈춘다.
명령어를 안내하고 사용자가 직접 실행하게 한다 (백그라운드 실행이 가능한 환경이면 백그라운드로 실행해도 된다).

```bash
# npm 사용 시
npm run dev

# pnpm 사용 시
pnpm dev

# bun 사용 시
bun dev
```

함께 보여 줄 초보자 안내:

```
🚀 개발 서버 실행 방법

위 명령어를 입력하고 Enter를 누르세요. 그러면:

  ✅ 브라우저에서 http://localhost:3000 으로 접속하면 내 앱이 보여요.

  ℹ️ 화면에 글자가 멈춘 것처럼 보여도 고장 난 게 아니에요!
     서버가 "계속 실행 중"이라 원래 그래요.

  ⛔ 서버를 끄려면: 터미널에서 Ctrl + C (맥도 Ctrl)

  💡 서버를 켠 채로 다른 명령어(예: 컴포넌트 추가)를 쓰려면
     "새 터미널 창"을 하나 더 열어서 사용하세요.

  💾 코드를 수정하고 저장하면 브라우저가 자동으로 새로고침돼요.
```

---

## 완료 메시지 (예시)

```
🎉 Next.js 프로젝트 준비 완료!

✅ [1/6] Node.js  — vX.X.X
✅ [2/6] git      — vX.X.X
✅ [3/6] [PKG_MANAGER] — vX.X.X
✅ [4/6] Next.js  — vX.X.X
✅ [5/6] shadcn/ui — 9개 컴포넌트
✅ [6/6] 빌드 통과 — 개발 서버: http://localhost:3000

📁 프로젝트 구조:
  src/app/           → 페이지 파일 (여기서 개발 시작)
  src/components/ui/ → shadcn 컴포넌트 (버튼, 카드 등)
  src/lib/           → 유틸리티 함수
  AGENTS.md          → Claude가 최신 Next.js 문서를 참고하게 하는 안내 (지우지 마세요)

📦 설치된 shadcn 컴포넌트 (9개):
  button · card · input · label · dialog
  sonner(알림) · badge · separator · skeleton

💡 다음 단계:
  - 만들고 싶은 걸 그냥 말로 설명하세요. 예: "할 일 목록 앱 만들어줘"
  - src/app/page.tsx 파일이 첫 화면이에요 (여기서 개발 시작)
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
| `ERR_PNPM_IGNORED_BUILDS` (pnpm) | pnpm v10+가 빌드 스크립트(sharp 등) 차단 | `pnpm approve-builds` 실행 → sharp 선택(스페이스) → Enter → y |
| `Cannot find module '@/lib/utils'` | shadcn init이 중간에 끊겨 utils.ts 누락 | [5/6] 5-B가 자동 보강. 수동으로는 `src/lib/utils.ts`에 cn 헬퍼 생성 |
| `npm warn install-scripts ...` 경고 | npm이 설치 스크립트 승인 여부를 알려 주는 안내 | 빌드가 통과하면 무시해도 된다 |
| `tsc`에서 `Cannot find name 'LayoutProps'` | Next.js 16 타입이 아직 생성되지 않음 | `npm run build`(또는 `npx next typegen`) 후 다시 확인 |
| 네트워크 오류 | 인터넷 연결 문제 | `npm ping` 으로 레지스트리 연결 확인 |

---

## 명령어 출처 (2026-09 검증)

| 도구 | 명령어 | 출처 |
|------|--------|------|
| Next.js 생성 (npm) | `npx create-next-app@latest` | nextjs.org/docs/app/api-reference/cli/create-next-app |
| Next.js 생성 (pnpm) | `pnpm create next-app` | 동일 |
| Next.js 생성 (bun) | `bun create next-app` | 동일 |
| shadcn | `npx shadcn@latest` | ui.shadcn.com/docs/cli |
| bun 설치 (macOS/Linux) | `curl -fsSL https://bun.com/install \| bash` | bun.com/docs/installation |
| bun 설치 (Windows) | `powershell -c "irm bun.sh/install.ps1\|iex"` | 동일 |
| Next.js 16 최소 요구 Node.js | v20.9.0 | next 패키지 `engines` |
