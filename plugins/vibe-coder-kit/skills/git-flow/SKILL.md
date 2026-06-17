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
version: 1.6.0
tags:
  - git
  - github
  - version-control
  - beginner
created_at: "2026-06-15"
updated_at: "2026-06-15"
author: ykpark
---

# Git 워크플로 스킬

코드를 안전하게 저장하고 GitHub에 올리는 방법을 단계별로 안내합니다.

**git** = 코드의 저장·백업·되돌리기 시스템
**GitHub** = 그 저장소를 인터넷에 올려두는 서비스

---

## 시작 메시지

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

- `NO_PROJECT` → 친절하게 안내:
  ```
  아직 백업할 프로젝트가 없네요! 😊

  👉 /nextjs-init 으로 앱을 먼저 만든 뒤 다시 실행해 주세요.
  ```
  그리고 "지금 /nextjs-init을 실행할까요?"를 물어본다 (AskUserQuestion).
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

설치 후 터미널을 재시작하고 재검증:
```bash
git --version
```

---

## [2/5] git 저장소 초기화

### 2-A. 이미 git이 있는지 확인

```bash
node -e "const fs=require('fs'); console.log(fs.existsSync('.git')?'ALREADY_GIT':'NO_GIT')"
```

- `ALREADY_GIT` → "이미 git 저장소입니다. 커밋 단계로 건너뜁니다." → 3단계로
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

비어있으면 AskUserQuestion으로 이름과 이메일을 물어본 뒤 설정:
```bash
git config --global user.name "홍길동"
git config --global user.email "email@example.com"
```

### 2-D. 하네스 검증

```bash
node -e "const fs=require('fs'); console.log(fs.existsSync('.git')?'✅ PASS: git 저장소 초기화 완료':'❌ FAIL: .git 폴더 없음')"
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
    '# 환경변수 (중요: API 키 보호)',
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

### 3-E. 하네스 검증

```bash
git log --oneline -1
```

커밋 해시가 출력되면 → ✅ `[3/5] 첫 번째 커밋 완료`

---

## [4/5] GitHub 인증 설정

> vibe-start에서 계정을 기록해 뒀으면 먼저 확인한다 (없으면 아래 안내 그대로):
> ```bash
> node -e "const fs=require('fs');let a={};try{a=JSON.parse(fs.readFileSync('vibe-coder-kit.json','utf8')).accounts||{}}catch{};console.log(a.github===true?'HAVE':'UNKNOWN')"
> ```
> - `HAVE` → "✅ GitHub 계정 확인됨. 가입은 건너뛰고 로그인(인증)만 할게요."
> - `UNKNOWN` → **GitHub 계정이 없다면 먼저 가입**: https://github.com/signup (Gmail 주소로 가입 가능)
>   가입 후 아래 인증으로 진행한다.

> ⚠️ **중요**: GitHub는 2021년부터 비밀번호로 push할 수 없습니다.
> 반드시 아래 방법 중 하나로 인증을 설정해야 합니다.

AskUserQuestion으로 인증 방법 선택:

**A. GitHub CLI 사용 (가장 쉬운 방법 — 추천)**
**B. 개인 액세스 토큰 (HTTPS)**
**C. 이미 설정되어 있음**

---

### 방법 A: GitHub CLI (추천)

GitHub CLI는 브라우저로 클릭 몇 번에 인증을 완료할 수 있습니다.

**설치 확인:**
```bash
gh --version
```

설치 안 된 경우:
- **macOS**: `brew install gh`
- **Windows**: `winget install GitHub.cli`
- **Linux**: https://cli.github.com 에서 설치

**로그인:**

> 🧑‍💻 **이 명령은 에이전트가 직접 실행하지 않는다.** 브라우저 인증 + 대화형 선택이라
> 직접 실행하면 멈춘다. 아래 명령과 답변 가이드를 **사용자에게 보여주고 직접 실행하게** 한다:

```bash
gh auth login
```

다음 선택지가 나타납니다 (사용자가 방향키·Enter로 선택):
```
? What account do you want to log into? → GitHub.com 선택
? What is your preferred protocol? → HTTPS 선택
? Authenticate Git with your GitHub credentials? → Yes
? How would you like to authenticate? → Login with a web browser 선택
```

브라우저가 열리면 로그인 → 화면의 8자리 코드 입력 → 완료.
끝나면 "완료되면 알려주세요" 하고 다음으로 진행한다.

**하네스 검증:**
```bash
gh auth status
```

`Logged in to github.com` 이 나오면 → ✅ `[4/5] GitHub 인증 완료`

---

### 방법 B: 개인 액세스 토큰 (HTTPS)

1. GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic)
2. "Generate new token (classic)" 클릭
3. Note에 이름 입력, 만료일 선택
4. `repo` 체크박스 선택 → "Generate token"
5. 생성된 토큰 복사 (다시 볼 수 없음!)

이후 `git push` 시 비밀번호 대신 이 토큰을 입력하면 됩니다.

---

## [5/5] GitHub 연결 및 업로드

### 5-A. GitHub 저장소 만들기 + 업로드

**방법 A (gh CLI 사용 중인 경우 — remote + push 한번에 가능):**

> 🧑‍💻 **이 명령도 대화형이라 사용자가 직접 실행한다.** 아래 명령과 답변 가이드를 보여준다:

```bash
gh repo create
```

다음 선택 (사용자가 입력):
```
? What would you like to do? → Push an existing local repository to GitHub 선택
  ↑ 반드시 이 옵션! "Create a new repository"가 아님
? Path to local repository → . (현재 폴더, Enter)
? Repository name → [프로젝트 이름 입력]
? Description → [선택사항, Enter 생략 가능]
? Visibility → Public 또는 Private
? Add a remote? → Yes
? What should the new remote be called? → origin (Enter)
? Would you like to push commits from the current branch to "origin"? → Yes
```

완료되면 remote 추가 + push 가 동시에 됩니다.

**방법 B (수동 — gh CLI 없는 경우):**

```
1. https://github.com/new 접속
2. Repository name 입력
3. Public 또는 Private 선택
4. ⚠️ "Add a README file" 체크 해제 (이미 파일이 있음)
5. ⚠️ "Add .gitignore" → None (이미 있음)
6. "Create repository" 클릭
7. 생성된 페이지에서 HTTPS URL 복사
   (예: https://github.com/username/my-awesome-app.git)
```

AskUserQuestion으로 GitHub URL 입력받기.

`git remote add origin`은 에이전트가 실행해도 된다 (비대화형):
```bash
git remote add origin [입력받은_URL]
```

> 🧑‍💻 `git push`는 토큰 방식일 때 사용자명·토큰을 직접 입력해야 하므로
> **사용자가 직접 실행**하게 안내한다 (gh CLI로 인증했다면 멈춤 없이 바로 성공):
```bash
git push -u origin main
```

### 5-B. 하네스 검증

```bash
git remote -v
```

`origin`이 출력되면 → ✅ `[5/5] GitHub 연결 완료`

GitHub URL도 출력해준다:
```bash
git remote get-url origin
```

---

## 완료 메시지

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

🔗 내 저장소: [git remote get-url origin 결과로 출력]
```

---

## 자주 묻는 것

**커밋 메시지는 뭐라고 쓰나요?**
변경한 내용을 짧게 씁니다. 예: `"feat: 로그인 버튼 추가"`, `"fix: 오타 수정"`, `"chore: 패키지 업데이트"`

**실수로 .env 파일을 올렸어요!**
즉시 아래를 실행하고, API 키를 새로 발급받으세요:
```bash
git rm --cached .env.local
git commit -m "fix: .env.local 추적 제거"
git push
```

**remote: Repository not found 오류가 나요**
GitHub URL이 올바른지 확인하세요: `git remote -v`
틀렸으면: `git remote set-url origin [올바른_URL]`
