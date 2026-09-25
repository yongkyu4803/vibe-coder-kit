---
name: git-flow
description: "초보자를 위한 git 워크플로 스킬. git 초기화 → 첫 커밋 → GitHub CLI 로그인 → 저장소 생성·업로드까지 단계별로 안내. Use when user wants to initialize git, make first commit, back up code, or connect to GitHub."
---

# Git 워크플로 스킬

코드를 안전하게 저장하고 GitHub에 올리는 과정을 단계별로 안내한다.

**git** = 코드의 저장·백업·되돌리기 시스템
**GitHub** = 그 저장소를 인터넷에 올려 두는 서비스

GitHub 인증은 GitHub CLI(`gh`) 하나로 한다. 브라우저 클릭으로 로그인이 끝나고, 로그인 뒤에는 저장소 생성과 업로드를
에이전트가 명령 한 줄로 처리할 수 있어서 초보자가 막히는 곳이 가장 적다.

## 진행 방식

사용자는 코딩이 처음인 초보자다. 전문 용어는 풀어서 설명하고, 메시지는 짧고 분명하게 쓴다.
단계를 시작할 때 무엇을 하는지 한 문장으로 말하고, 끝나면 결과를 ✅/❌ 한 줄로 알려 준다.
이 스킬은 git 초기화, 첫 커밋, GitHub 로그인·업로드까지만 한다. 코드 수정 같은 다른 작업은 한 문장으로 제안만 한다.
막히면 원인을 쉬운 말로 설명하고, 사용자가 할 다음 행동 하나를 알려 준다.

---

## 시작 메시지 (예시)

```
📦 Git 세팅을 시작합니다.

진행 순서:
  [1/4] git 준비
  [2/4] 첫 번째 커밋 (저장)
  [3/4] GitHub 로그인
  [4/4] GitHub에 저장소 만들고 업로드
```

---

## [0/4] 프로젝트 위치 확인

현재 폴더에 `package.json`이 없으면 "아직 백업할 프로젝트가 없네요. `/nextjs-init`으로 앱을 먼저 만들어 주세요"라고 안내하고,
지금 실행할지 AskUserQuestion으로 묻는다.

---

## [1/4] git 준비

### 1-A. git 설치 확인

```bash
git --version
```

실패하면 OS별로 설치를 안내한다: macOS `xcode-select --install` (또는 `brew install git`) · Windows `winget install Git.Git` ·
Linux `sudo apt-get install -y git`. 설치 후 터미널을 재시작하고 다시 확인한다.

### 1-B. 저장소 초기화

`.git` 폴더가 이미 있으면 건너뛴다. 없으면:

```bash
git init -b main
```

### 1-C. 사용자 정보 확인

```bash
git config user.name && git config user.email
```

비어 있으면 사용자에게 이름과 이메일(GitHub 가입 이메일 권장)을 물어본 뒤 설정한다:
```bash
git config --global user.name "홍길동"
git config --global user.email "email@example.com"
```

---

## [2/4] 첫 번째 커밋

### 2-A. 올리면 안 되는 파일 막기

API 키가 담긴 `.env.local`이 커밋되면 GitHub에 그대로 공개된다. 커밋 전에 무시 규칙을 보장한다
(create-next-app이 만든 `.gitignore`에 대부분 있지만, 없는 줄만 채운다):

```bash
node -e "
const fs=require('fs');
const g=fs.existsSync('.gitignore')?fs.readFileSync('.gitignore','utf8'):'';
const lines=g.split(/\r?\n/).map(s=>s.trim().replace(/^\//,'').replace(/\/$/,''));
// [이미 있다고 볼 규칙의 시작, 없을 때 추가할 줄]
const need=[['node_modules','/node_modules'],['.next','/.next/'],['.env','.env*'],['!.env.example','!.env.example'],['vibe-coder-kit.json','vibe-coder-kit.json'],['.vercel','.vercel']];
const add=need.filter(([p])=>!lines.some(l=>l.startsWith(p))).map(([,line])=>line);
if(add.length){ fs.appendFileSync('.gitignore','\n'+add.join('\n')+'\n'); console.log('ADDED: '+add.join(', ')); } else console.log('ALREADY_OK');
"
```

확인 (외부 상태라 직접 검사한다):

```bash
git check-ignore -q .env.local && echo "✅ .env.local 보호됨" || echo "❌ .env.local이 보호되지 않음"
```

`❌`이면 `.gitignore`를 고친 뒤 다시 확인한다. 보호되기 전에는 커밋하지 않는다.

### 2-B. 커밋

```bash
git add .
git commit -m "feat: 프로젝트 초기 세팅"
```

이미 커밋이 있고 바뀐 게 없으면("nothing to commit") 그대로 다음 단계로 간다.
✅ `[2/4] 첫 번째 커밋 완료`

---

## [3/4] GitHub 로그인

GitHub 계정이 없으면 먼저 가입하게 한다: https://github.com/signup (Gmail 주소로 가입 가능)

### 3-A. GitHub CLI 확인

```bash
gh --version
```

없으면 설치한다: macOS `brew install gh` · Windows `winget install GitHub.cli` ·
그 외 또는 위 명령이 안 되면 https://cli.github.com 에서 설치 파일을 받게 한다 (설치 후 터미널 재시작).

### 3-B. 로그인 상태 확인

```bash
gh auth status
```

`Logged in to github.com`이 나오면 이미 로그인된 것이므로 [4/4]로 간다.

### 3-C. 로그인 — 사용자가 직접 실행

`gh auth login`은 브라우저 인증과 방향키 선택이 필요해서 에이전트가 실행하면 멈춘다.
아래 안내를 보여 주고 사용자가 직접 실행하게 한다 (Claude Code 입력창에서 `! gh auth login`으로 실행해도 된다):

```
🧑‍💻 아래 명령을 실행해 주세요:

  gh auth login

선택지 (방향키·Enter로 선택):
  ? Where do you use GitHub?            → GitHub.com
  ? Preferred protocol for Git?         → HTTPS
  ? Authenticate Git with your GitHub credentials? → Yes
  ? How would you like to authenticate? → Login with a web browser

화면의 8자리 코드를 복사 → Enter → 브라우저에서 로그인하고 코드 붙여 넣기 → 완료!
끝나면 "다 했어요"라고 알려 주세요.
```

사용자가 알려 주면 `gh auth status`로 확인한다. 성공하면 ✅ `[3/4] GitHub 로그인 완료`

---

## [4/4] GitHub에 저장소 만들고 업로드

이미 `origin`이 연결되어 있으면(`git remote get-url origin` 성공) 저장소를 새로 만들지 않고 `git push -u origin main`만 한다.

없으면 AskUserQuestion으로 공개 범위를 묻는다:
- **비공개 (Private, 추천)** — 나만 볼 수 있어요
- **공개 (Public)** — 누구나 코드를 볼 수 있어요

저장소 이름은 `package.json`의 `name`을 기본값으로 쓴다. 로그인이 끝났으니 대화형 입력 없이 한 줄로 만들고 업로드한다:

```bash
gh repo create [저장소_이름] --private --source=. --remote=origin --push
```

(공개를 골랐으면 `--public`) 같은 이름의 저장소가 이미 있다는 오류가 나면 다른 이름을 물어보고 다시 실행한다.

확인:

```bash
git remote get-url origin
```

URL이 나오면 ✅ `[4/4] GitHub 업로드 완료` — 이 URL(`.git` 제외)을 완료 메시지에 보여 준다.

---

## 완료 메시지 (예시)

```
📦 Git 세팅 완료!

✅ [1/4] git 준비 (main 브랜치)
✅ [2/4] 첫 번째 커밋 (.env.local 보호 확인)
✅ [3/4] GitHub 로그인
✅ [4/4] GitHub 업로드

🔗 내 저장소: https://github.com/[사용자]/[저장소]

💡 앞으로 코드를 저장하는 방법 (그냥 "GitHub에 저장해줘"라고 말해도 돼요):
  git add .                          ← 변경 파일 선택
  git commit -m "변경 내용 설명"      ← 저장 (스냅샷)
  git push                           ← GitHub에 백업

👉 다음 단계: /deploy-vercel 로 인터넷에 공개하고 공유 URL 받기
```

---

## 자주 묻는 것

**커밋 메시지는 뭐라고 쓰나요?**
변경한 내용을 짧게 씁니다. 예: `"feat: 로그인 버튼 추가"`, `"fix: 오타 수정"`

**실수로 .env 파일을 올렸어요!**
아래를 실행하고, 노출된 API 키는 새로 발급받으세요 (이미 공개된 키는 지워도 기록에 남아요):
```bash
git rm --cached .env.local
git commit -m "fix: .env.local 추적 제거"
git push
```

**remote: Repository not found 오류가 나요**
`git remote -v`로 주소를 확인하고, 틀렸으면 `git remote set-url origin [올바른_URL]`
