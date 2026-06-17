---
name: deploy-vercel
description: "Next.js 앱을 Vercel에 배포해서 공유 가능한 URL을 얻는 스킬. 대시보드 GitHub Import(추천) 또는 Vercel CLI 두 방법 안내. Use when user wants to deploy their app or get a shareable URL."
skill_id: VCK-04
skill_name: deploy-vercel
aliases:
  - vercel
  - deploy
  - 배포
  - 버셀
category: development
priority: high
version: 2.1.0
tags:
  - vercel
  - deploy
  - hosting
  - url
  - beginner
created_at: "2026-06-15"
updated_at: "2026-06-16"
author: ykpark
---

# Vercel 배포 스킬

Next.js 앱을 인터넷에 올려서 누구나 접속할 수 있는 URL을 얻습니다.
Vercel은 Next.js를 만든 회사가 운영하는 무료 호스팅 서비스입니다.

> 💚 **무료로 시작 가능**: 개인 프로젝트는 무료(Hobby) 플랜으로 충분합니다. 신용카드 없이 배포돼요.

> 🌟 **초보자는 "대시보드(GitHub Import)" 방법을 강력 추천합니다.**
> 클릭만으로 끝나고, 이후 `git push`만 하면 자동 재배포됩니다.
> Vercel CLI 로그인은 터미널 인증이 까다로워 초보자가 자주 막힙니다.

---

## 시작 메시지

```
🚀 Vercel 배포를 시작합니다.

배포가 끝나면 이런 공유 URL을 받게 돼요:
  https://my-awesome-app.vercel.app

배포 방법은 두 가지예요:
  🖱️  방법 A — Vercel 웹사이트에서 GitHub 저장소 가져오기 (추천, 클릭만)
  ⌨️  방법 B — Vercel CLI (터미널)
```

---

## [0/3] 준비 확인

### Next.js 프로젝트 + 빌드 + GitHub 연결 확인

```bash
node -e "
const fs=require('fs');
const out={};
out.nextjs = fs.existsSync('package.json') && !!JSON.parse(fs.readFileSync('package.json','utf8')).dependencies?.next;
out.build = fs.existsSync('package.json') && !!JSON.parse(fs.readFileSync('package.json','utf8')).scripts?.build;
out.git = fs.existsSync('.git');
console.log(JSON.stringify(out));
"
```
GitHub 원격 연결 여부도 확인:
```bash
git remote get-url origin 2>/dev/null || echo "NO_REMOTE"
```

- `nextjs=false` → "아직 배포할 앱이 없어요. 먼저 `/nextjs-init`을 실행해 주세요." (AskUserQuestion으로 실행 제안)
- `nextjs=true` → 계속 진행

### 로컬 빌드 미리 테스트 (배포 실패 예방 — 에이전트가 실행)

> 배포가 깨지는 가장 흔한 원인은 빌드 오류다. 올리기 전에 로컬에서 먼저 확인한다.

```bash
npm run build
```
- 성공(`✓ Compiled successfully`) → ✅ "빌드 통과 — 배포해도 안전해요"
- 실패 → 오류를 먼저 고친다 (타입 오류/환경변수 누락 등). 고치기 전엔 배포로 넘어가지 않는다.

---

## [1/3] 배포 방법 선택

> vibe-start에서 계정을 기록해 뒀으면 먼저 확인한다 (없으면 아래 그대로):
> ```bash
> node -e "const fs=require('fs');let a={};try{a=JSON.parse(fs.readFileSync('vibe-coder-kit.json','utf8')).accounts||{}}catch{};console.log(a.vercel===true?'HAVE':'UNKNOWN')"
> ```
> - `HAVE` → "✅ Vercel 계정 확인됨. 로그인은 이미 됐을 수 있으니 바로 배포로 갈게요."
> - `UNKNOWN` → Vercel 계정이 없다면 방법 A에서 "Continue with GitHub"로 가입하면 된다고 안내
>   (GitHub 계정만 있으면 별도 가입 불필요).

AskUserQuestion으로 선택:

- **🖱️ Vercel 웹사이트에서 가져오기 (추천 — 클릭만, 자동배포)** → 방법 A
- **⌨️ Vercel CLI로 배포 (터미널)** → 방법 B

> 추천 판단:
> - GitHub에 코드가 올라가 있다(`git remote`에 origin 있음) → **방법 A**가 압도적으로 쉽다.
> - 아직 GitHub에 안 올렸다 → 먼저 `/git-flow`로 올리고 방법 A를 쓰는 걸 권한다.
>   (또는 GitHub 없이 바로 올리려면 방법 B)

---

## 방법 A — Vercel 대시보드에서 GitHub Import (추천) 🖱️

> 사전 조건: 코드가 GitHub에 올라가 있어야 한다(`/git-flow` 완료). 위 [0/3]에서 `origin` 확인.
> 터미널 인증이 전혀 필요 없고, 클릭만으로 배포된다.

아래를 **사용자에게 단계별로 안내한다** (에이전트가 대신 할 수 없는 웹 클릭 작업):

```
🖱️ Vercel 대시보드 배포 (약 2분)

1. https://vercel.com/new 접속
2. "Continue with GitHub" 클릭 → GitHub로 로그인 (Vercel 처음이면 가입)
   (Vercel이 GitHub 저장소 접근 권한을 물으면 허용)
3. 저장소 목록에서 내 저장소([저장소명])를 찾아 "Import" 클릭
   - 안 보이면 "Adjust GitHub App Permissions"로 저장소 접근 허용
4. 설정 화면이 나오면:
   - Framework Preset: Next.js (자동 감지됨)
   - 환경변수(.env.local에 진짜 키가 있다면): "Environment Variables" 펼쳐서
     Key/Value 입력 (지금 placeholder뿐이면 건너뛰어도 됨)
5. "Deploy" 클릭 → 1~2분 빌드 대기
6. 🎉 화면에 축하 메시지 + 도메인이 뜨면 "Continue to Dashboard" 또는
   "Visit"으로 URL 확인 (예: https://내앱.vercel.app)
```

> ✨ 이렇게 하면 **앞으로 `git push`할 때마다 Vercel이 자동 재배포**한다. 별도 명령 불필요.

배포가 끝나면 [3/3]에서 URL을 확인한다 (사용자에게 URL을 물어본다).

---

## 방법 B — Vercel CLI ⌨️

> ⚠️ **로그인·배포는 에이전트가 직접 실행하지 않는다.** 그리고 중요:
> **Claude 프롬프트의 `!` 프리픽스로 `vercel login`을 실행하지 마세요.**
> 방향키 메뉴 + 브라우저 인증이 잘 안 맞물려 실패합니다(실제로 자주 막힘).
> 반드시 **별도의 진짜 터미널 창**(맥 터미널 / VS Code 터미널)을 열어 실행하게 안내한다.

### B-1. Vercel CLI 설치 확인 (에이전트 실행 OK)

```bash
vercel --version
```
- 실패 → 설치: `npm install -g vercel` 후 재확인

### B-2. 로그인 — 🧑‍💻 사용자가 "별도 터미널"에서 직접

사용자에게 안내:
```
🧑‍💻 새 터미널 창을 열고 (Claude의 ! 프리픽스 말고!) 프로젝트 폴더에서 실행:

  cd [프로젝트 경로]
  vercel login

  1. ↑↓ 방향키로 "Continue with GitHub" 선택 → Enter
  2. 브라우저가 열리면 로그인 → 권한 허용
  3. 터미널에 "Success!"가 뜰 때까지 기다리기
```
로그인 끝나면 사용자가 알려주고, 에이전트가 확인:
```bash
vercel whoami
```
- 사용자명 출력 → ✅ 로그인 완료. 안 되면 "별도 터미널에서 vercel login을 다시" 안내.

### B-3. 배포 — 🧑‍💻 사용자가 "별도 터미널"에서 직접

```
🧑‍💻 같은 터미널에서 실행:  vercel --prod

첫 배포는 질문이 나와요 (순서대로):
  ? Set up and deploy? → y
  ? Which scope? → 본인 계정 선택
  ? Link to existing project? → N
  ? What's your project's name? → Enter (기본값) 또는 이름 입력
  ? In which directory is your code located? → Enter (현재 폴더 ./)

빌드 후 "✅ Production: https://...vercel.app" 가 출력됩니다.
```

---

## [3/3] 배포 URL 확인 및 환경변수 등록 (공통)

### 3-A. URL 정상 응답 확인

사용자에게 **배포된 URL을 물어본 뒤** (방법 A는 대시보드 화면, 방법 B는 터미널 출력),
`[URL]`을 실제 값으로 바꿔 실행한다. 예: `const url='https://my-app.vercel.app';`

```bash
node -e "
const https=require('https');
const url='[배포된_URL]';
https.get(url,res=>{
  console.log(res.statusCode===200
    ? '✅ PASS: 사이트가 정상 응답합니다 (200 OK)'
    : '⚠️  응답코드: '+res.statusCode+' — 1~2분 후 다시 확인해 보세요');
}).on('error',e=>console.log('❌ 연결 실패: '+e.message+' (배포 직후라면 잠시 후 재시도)'));
"
```

### 3-B. 환경변수 등록 (진짜 API 키가 있을 때만)

```bash
node -e "
const fs=require('fs');
if(!fs.existsSync('.env.local')){console.log('NO_ENV');process.exit(0)}
const c=fs.readFileSync('.env.local','utf8');
const hasReal=!/여기에_.*_입력|your-value-here/.test(c) && /=\S/.test(c.replace(/^#.*$/gm,''));
console.log(hasReal?'HAS_REAL_KEYS':'ONLY_PLACEHOLDER');
"
```
- `ONLY_PLACEHOLDER` → "아직 진짜 키가 없어서 지금 등록할 건 없어요. 나중에 키를 넣으면 아래 방법으로 등록하세요." 만 안내
- `HAS_REAL_KEYS` → 등록 필요 안내:

```
⚠️ .env.local의 키는 Vercel에 자동으로 안 올라가요 (.gitignore가 막으니까요).
   배포된 앱에서도 작동하게 하려면 대시보드에 등록:
   1. https://vercel.com → 프로젝트 클릭
   2. Settings → Environment Variables
   3. Key/Value 입력 → Save (Production 체크)
   4. Deployments → 최신 배포 → Redeploy (또는 git push)
```

---

## 완료 메시지

```
🎉 배포 완료!

✅ 로컬 빌드 통과
✅ 배포 완료 ([방법 A: GitHub 자동배포 / 방법 B: CLI])
✅ 사이트 정상 응답 (200 OK)

🌐 내 앱 URL:
   https://내-앱-이름.vercel.app

📤 이 링크를 친구에게 공유해보세요!

💡 앞으로 업데이트하는 법:
   - 방법 A로 배포했다면: 코드 수정 → git add . && git commit -m "..." && git push
     → Vercel이 자동 재배포 (제일 편함!)
   - 방법 B(CLI)라면: 별도 터미널에서 vercel --prod
```

---

## 오류 처리

| 상황 | 해결 |
|------|------|
| `vercel login`이 `!` 프리픽스로 안 됨 | **별도 진짜 터미널**에서 실행. 더 쉬운 건 방법 A(대시보드 Import) |
| 대시보드에 저장소가 안 보임 | Vercel Import 화면의 "Adjust GitHub App Permissions"에서 해당 저장소 접근 허용 |
| 빌드 오류 | `npm run build`로 로컬에서 먼저 수정 후 재배포 |
| 배포 앱에서 기능이 안 됨 | 환경변수 미등록일 가능성 → 대시보드 Settings → Environment Variables 등록 후 Redeploy |
| URL 접속 안 됨 | 배포 직후 1~2분 대기 후 재시도. 대시보드에서 배포 상태(Building/Ready) 확인 |
| 커스텀 도메인 원함 | 대시보드 → 프로젝트 → Settings → Domains |
