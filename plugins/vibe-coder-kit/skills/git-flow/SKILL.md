---
name: git-flow
description: "초보자를 위한 git 워크플로 스킬. git 초기화 → .gitignore 생성 → 첫 커밋 → GitHub 인증 → 연결까지 단계별로 안내. Use when user wants to initialize git, make first commit, or connect to GitHub."
skill_id: VCK-03
skill_name: git-flow
aliases:
  - git-init
  - 깃
  - git-setup
  - github
category: development
priority: high
version: 1.7.0
tags:
  - git
  - github
  - version-control
  - beginner
created_at: "2026-06-15"
updated_at: "2026-09-12"
author: ykpark
---

# Git 워크플로 스킬

코드를 안전하게 저장하고 GitHub에 올리는 과정을 단계별로 안내한다.

**git** = 코드의 저장·백업·되돌리기 시스템
**GitHub** = 그 저장소를 인터넷에 올려 두는 서비스

## 진행 방식

사용자는 코딩이 처음인 초보자다. 전문 용어는 풀어서 설명하고, 메시지는 짧고 분명하게 쓴다.
단계를 시작할 때 무엇을 하는지 한 문장으로 말하고, 끝나면 결과를 ✅/❌ 한 줄로 알려 준다.
이 스킬은 git 초기화, 첫 커밋, GitHub 인증·연결까지만 한다. 코드 수정 같은 다른 작업은 한 문장으로 제안만 한다.
막히면 원인을 쉬운 말로 설명하고, 사용자가 할 다음 행동 하나를 알려 준다.

---

## 시작 메시지 (예시)

```
📦 Git 세팅을 시작합니다.

진행 순서:
  [1/5] git 설치 확인
  [2/5] git 저장소 초기화
  [3/5] 첫 번째 커밋 (저장)
  [4/5] GitHub 인증 설정
  [5/5] GitHub 연결 및 업로드
```

---

## [0/5] 프로젝트 위치 확인

```bash
node -e "const fs=require('fs'); console.log(fs.existsSync('package.json')?'OK':'NO_PROJECT')"
```

- `NO_PROJECT` → 아래처럼 안내하고 "지금 /nextjs-init을 실행할까요?"를 묻는다 (AskUserQuestion).
  ```
  아직 백업할 프로젝트가 없네요! 😊

  👉 /nextjs-init 으로 앱을 먼저 만든 뒤 다시 실행해 주세요.
  ```
- `OK` → 계속 진행

---

## [1/5] git 설치 확인

```bash
git --version
```

- 성공 → ✅ `git X.X.X 확인 완료`
- 실패 → OS별 설치 안내:

**macOS:**
```bash
brew install git
```

**Windows:**
```bash
winget install Git.Git
```
또는 https://git-scm.com 에서 설치 파일 다운로드

**Linux (Ubuntu/Debian):**
```bash
sudo apt-get install -y git
```

설치 후 터미널을 재시작하고 `git --version`으로 다시 확인한다.

---

## [2/5] git 저장소 초기화

### 2-A. 이미 git이 있는지 확인

```bash
node -e "const fs=require('fs'); console.log(fs.existsSync('.git')?'ALREADY_GIT':'NO_GIT')"
```

- `ALREADY_GIT` → "이미 git 저장소예요. 커밋 단계로 넘어갈게요." → 3단계로
- `NO_GIT` → 초기화 진행

### 2-B. git 초기화

```bash
git init
git branch -M main
```

### 2-C. git 사용자 정보 확인

```bash
git config user.name
git config user.email
```

비어 있으면 사용자에게 이름과 이메일(GitHub 가입 이메일 권장)을 물어본 뒤 설정한다:
```bash
git config --global user.name "홍길동"
git config --global user.email "email@example.com"
```

---

## [3/5] 첫 번째 커밋

### 3-A. .gitignore 확인 및 생성

```bash
node -e "
const fs=require('fs');
if(!fs.existsSync('.gitignore')){
  const content=[
    '# 의존성',
    '/node_modules',
    '/.pnp',
    '.pnp.js',
    '.yarn/install-state.gz',
    '',
    '# Next.js 빌드 결과물',
    '/.next/',
    '/out/',
    '/build',
    '',
    '# 환경변수 (API 키 보호)',
    '.env',
    '.env.local',
    '.env.*.local',
    '',
    '# Vercel',
    '.vercel',
    '',
    '# TypeScript',
    '*.tsbuildinfo',
    'next-env.d.ts',
  ].join('\n');
  fs.writeFileSync('.gitignore', content);
  console.log('CREATED:.gitignore');
} else {
  console.log('EXISTS:.gitignore');
}
"
```

### 3-B. .env.local이 .gitignore에 있는지 확인

API 키가 담긴 `.env.local`이 커밋되면 GitHub에 그대로 공개되므로, 커밋 전에 무시 규칙을 확인한다:

```bash
node -e "
const fs=require('fs');
if(fs.existsSync('.gitignore')){
  let g=fs.readFileSync('.gitignore','utf8');
  // .env로 시작하는 무시 규칙이 이미 있으면 건너뛴다 (create-next-app은 '.env*' 사용)
  if(!/^\s*\.env/m.test(g)){
    fs.appendFileSync('.gitignore','\n.env\n.env.local\n.env.*.local\n');
    console.log('ADDED:.env to .gitignore');
  } else { console.log('OK:.env already in .gitignore'); }
  // .env.example이 있는데 .env* 규칙에 막혀 있으면 예외(!.env.example) 추가
  g=fs.readFileSync('.gitignore','utf8');
  if(fs.existsSync('.env.example') && !/^\s*!\.env\.example\s*$/m.test(g)){
    fs.appendFileSync('.gitignore','\n# 공개용 템플릿은 백업되도록 예외\n!.env.example\n');
    console.log('ADDED:!.env.example 예외 (공개 템플릿 백업)');
  }
}
"
```

### 3-C. 모든 파일 스테이징

```bash
git add .
git status --short
```

### 3-D. 첫 커밋

```bash
git commit -m "feat: 프로젝트 초기 세팅"
```

`git log --oneline -1`에 커밋이 보이면 ✅ `[3/5] 첫 번째 커밋 완료`.

---

## [4/5] GitHub 인증 설정

vibe-start에서 계정을 기록해 뒀으면 먼저 확인한다:
```bash
node -e "const fs=require('fs');let a={};try{a=JSON.parse(fs.readFileSync('vibe-coder-kit.json','utf8')).accounts||{}}catch{};console.log(a.github===true?'HAVE':'UNKNOWN')"
```
- `HAVE` → "✅ GitHub 계정 확인됨. 가입은 건너뛰고 로그인(인증)만 할게요."
- `UNKNOWN` → GitHub 계정이 없다면 먼저 가입하게 한다: https://github.com/signup (Gmail 주소로 가입 가능)

GitHub는 비밀번호로 push할 수 없어서, 아래 방법 중 하나로 인증해야 한다.

AskUserQuestion으로 인증 방법 선택:

- **A. GitHub CLI (가장 쉬움 — 추천)**
- **B. 개인 액세스 토큰 (HTTPS)**
- **C. 이미 설정되어 있음**

---

### 방법 A: GitHub CLI (추천)

GitHub CLI는 브라우저 클릭 몇 번으로 인증을 끝낸다.

**설치 확인:**
```bash
gh --version
```

설치 안 된 경우:
- **macOS**: `brew install gh`
- **Windows**: `winget install GitHub.cli`
- **Linux**: https://cli.github.com 에서 설치

**로그인 — 사용자가 직접 실행:**

`gh auth login`은 브라우저 인증과 방향키 선택이 필요해서 에이전트가 실행하면 멈춘다.
아래 명령과 답변 가이드를 보여 주고 사용자가 직접 실행하게 한다:

```bash
gh auth login
```

선택지 (방향키·Enter로 선택):
```
? What account do you want to log into? → GitHub.com
? What is your preferred protocol? → HTTPS
? Authenticate Git with your GitHub credentials? → Yes
? How would you like to authenticate? → Login with a web browser
```

브라우저가 열리면 로그인 → 화면의 8자리 코드 입력 → 완료.
"끝나면 알려 주세요"라고 한 뒤, 사용자가 알려 주면 확인한다:

```bash
gh auth status
```

`Logged in to github.com`이 나오면 ✅ `[4/5] GitHub 인증 완료`

---

### 방법 B: 개인 액세스 토큰 (HTTPS)

1. GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic)
2. "Generate new token (classic)" 클릭
3. Note에 이름 입력, 만료일 선택
4. `repo` 체크박스 선택 → "Generate token"
5. 생성된 토큰 복사 (다시 볼 수 없어요)

이후 `git push` 때 비밀번호 대신 이 토큰을 입력한다. 토큰은 채팅창에 붙여 넣지 말라고 안내한다.

---

## [5/5] GitHub 연결 및 업로드

### 5-A. GitHub 저장소 만들기 + 업로드

**방법 A (gh CLI 사용 중 — remote 연결과 push를 한 번에):**

`gh repo create`도 대화형이라 사용자가 직접 실행한다. 아래 명령과 답변 가이드를 보여 준다:

```bash
gh repo create
```

선택 (사용자가 입력):
```
? What would you like to do? → Push an existing local repository to GitHub
  ← 이 옵션을 고르세요 ("Create a new repository"가 아님)
? Path to local repository → . (현재 폴더, Enter)
? Repository name → [프로젝트 이름 입력]
? Description → [선택사항, Enter로 생략 가능]
? Visibility → Public 또는 Private
? Add a remote? → Yes
? What should the new remote be called? → origin (Enter)
? Would you like to push commits from the current branch to "origin"? → Yes
```

끝나면 remote 연결과 push가 함께 완료된다.

**방법 B (수동 — gh CLI 없음):**

```
1. https://github.com/new 접속
2. Repository name 입력
3. Public 또는 Private 선택
4. "Add a README file" 체크 해제 (이미 파일이 있어요)
5. "Add .gitignore" → None (이미 있어요)
6. "Create repository" 클릭
7. 생성된 페이지에서 HTTPS URL 복사
   (예: https://github.com/username/my-awesome-app.git)
```

사용자에게 복사한 URL을 붙여 넣어 달라고 한 뒤 연결한다 (비대화형이라 에이전트가 실행해도 된다):
```bash
git remote add origin [입력받은_URL]
```

`git push`는 토큰 방식이면 사용자명·토큰을 입력해야 하므로 사용자가 직접 실행하게 안내한다
(gh CLI로 인증했다면 입력 없이 바로 성공한다):
```bash
git push -u origin main
```

### 5-B. 연결 확인

```bash
git remote get-url origin
```

URL이 나오면 ✅ `[5/5] GitHub 연결 완료` — 이 URL을 완료 메시지에 보여 준다.

---

## 완료 메시지 (예시)

```
📦 Git 세팅 완료!

✅ [1/5] git 설치 확인
✅ [2/5] git 저장소 초기화 (main 브랜치)
✅ [3/5] 첫 번째 커밋 완료
✅ [4/5] GitHub 인증 설정
✅ [5/5] GitHub 연결 및 push 완료

💡 앞으로 코드를 저장하는 방법:
  git add .                          ← 변경 파일 선택
  git commit -m "변경 내용 설명"      ← 저장 (스냅샷)
  git push                           ← GitHub에 백업

🔗 내 저장소: [git remote get-url origin 결과]
```

---

## 자주 묻는 것

**커밋 메시지는 뭐라고 쓰나요?**
변경한 내용을 짧게 씁니다. 예: `"feat: 로그인 버튼 추가"`, `"fix: 오타 수정"`, `"chore: 패키지 업데이트"`

**실수로 .env 파일을 올렸어요!**
아래를 실행하고, 노출된 API 키는 새로 발급받으세요 (이미 공개된 키는 지워도 기록에 남아요):
```bash
git rm --cached .env.local
git commit -m "fix: .env.local 추적 제거"
git push
```

**remote: Repository not found 오류가 나요**
GitHub URL이 맞는지 확인하세요: `git remote -v`
틀렸으면: `git remote set-url origin [올바른_URL]`
