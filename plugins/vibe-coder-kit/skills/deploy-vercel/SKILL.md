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
version: 2.2.0
tags:
  - vercel
  - deploy
  - hosting
  - url
  - beginner
created_at: "2026-06-15"
updated_at: "2026-09-12"
author: ykpark
---

# Vercel 배포 스킬

Next.js 앱을 인터넷에 올려서 누구나 접속할 수 있는 URL을 얻는다.
Vercel은 Next.js를 만든 회사가 운영하는 호스팅 서비스이고, 개인 프로젝트는 무료(Hobby) 플랜으로 충분하다.

초보자에게는 대시보드(GitHub Import) 방법을 추천한다. 클릭만으로 끝나고, 이후 `git push`만 하면 자동으로 다시 배포된다.
Vercel CLI 로그인은 터미널 인증 과정에서 초보자가 자주 막힌다.

## 진행 방식

사용자는 코딩이 처음인 초보자다. 전문 용어는 풀어서 설명하고, 메시지는 짧고 분명하게 쓴다.
단계를 시작할 때 무엇을 하는지 한 문장으로 말하고, 끝나면 결과를 ✅/❌ 한 줄로 알려 준다.
이 스킬은 배포와 배포 URL 확인까지만 한다. 빌드 오류를 고치는 것 외의 코드 변경은 한 문장으로 제안만 한다.
막히면 원인을 쉬운 말로 설명하고, 사용자가 할 다음 행동 하나를 알려 준다.

---

## 시작 메시지 (예시)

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

### Next.js 프로젝트 + 빌드 스크립트 + GitHub 연결 확인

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
GitHub 원격 연결 여부:
```bash
git remote get-url origin 2>/dev/null || echo "NO_REMOTE"
```

- `nextjs=false` → "아직 배포할 앱이 없어요. 먼저 `/nextjs-init`을 실행해 주세요." (AskUserQuestion으로 실행 제안)
- `nextjs=true` → 계속 진행

### 로컬 빌드 미리 테스트 (에이전트가 실행)

배포가 깨지는 가장 흔한 원인은 빌드 오류라서, 올리기 전에 로컬에서 먼저 빌드한다:

```bash
npm run build
```
- 성공 → ✅ "빌드 통과 — 배포해도 안전해요"
- 실패 → 오류(타입 오류, 환경변수 누락 등)를 먼저 고친다. 빌드가 통과하기 전에는 배포로 넘어가지 않는다.

---

## [1/3] 배포 방법 선택

vibe-start에서 계정을 기록해 뒀으면 먼저 확인한다:
```bash
node -e "const fs=require('fs');let a={};try{a=JSON.parse(fs.readFileSync('vibe-coder-kit.json','utf8')).accounts||{}}catch{};console.log(a.vercel===true?'HAVE':'UNKNOWN')"
```
- `HAVE` → "✅ Vercel 계정 확인됨. 바로 배포로 갈게요."
- `UNKNOWN` → 방법 A에서 "Continue with GitHub"로 가입하면 된다고 안내한다 (GitHub 계정만 있으면 별도 가입 불필요).

AskUserQuestion으로 선택:

- **🖱️ Vercel 웹사이트에서 가져오기 (추천 — 클릭만, 자동배포)** → 방법 A
- **⌨️ Vercel CLI로 배포 (터미널)** → 방법 B

추천 기준:
- GitHub에 코드가 올라가 있다 (`origin` 있음) → 방법 A가 가장 쉽다.
- 아직 GitHub에 안 올렸다 → 먼저 `/git-flow`로 올리고 방법 A를 쓰는 걸 권한다. GitHub 없이 바로 올리려면 방법 B.

---

## 방법 A — Vercel 대시보드에서 GitHub Import (추천) 🖱️

코드가 GitHub에 올라가 있어야 한다 (`/git-flow` 완료, [0/3]에서 `origin` 확인). 터미널 인증 없이 클릭만으로 배포된다.
웹 클릭 작업은 에이전트가 대신할 수 없으므로 사용자에게 단계별로 안내한다:

```
🖱️ Vercel 대시보드 배포 (약 2분)

1. https://vercel.com/new 접속
2. "Continue with GitHub" 클릭 → GitHub로 로그인 (Vercel이 처음이면 가입)
   (Vercel이 GitHub 저장소 접근 권한을 물으면 허용)
3. 저장소 목록에서 내 저장소([저장소명])를 찾아 "Import" 클릭
   - 안 보이면 "Adjust GitHub App Permissions"에서 저장소 접근 허용
4. 설정 화면에서:
   - Framework Preset: Next.js (자동 감지됨)
   - .env.local에 진짜 키가 있다면 "Environment Variables"를 펼쳐
     Key/Value 입력 (지금 placeholder뿐이면 건너뛰어도 됨)
5. "Deploy" 클릭 → 1~2분 빌드 대기
6. 🎉 축하 화면이 뜨면 "Continue to Dashboard" 또는 "Visit"으로
   URL 확인 (예: https://내앱.vercel.app)
```

이렇게 배포하면 앞으로 `git push`할 때마다 Vercel이 자동으로 다시 배포한다.
배포가 끝나면 사용자에게 URL을 물어보고 [3/3]으로 간다.

---

## 방법 B — Vercel CLI ⌨️

로그인과 배포는 방향키 메뉴와 브라우저 인증이 필요해서 에이전트가 실행하면 멈춘다.
Claude 프롬프트의 `!` 접두사로 `vercel login`을 실행해도 메뉴와 브라우저 인증이 맞물리지 않아 자주 실패한다.
그래서 사용자에게 별도의 터미널 창(맥 터미널 / VS Code 터미널)을 열어 직접 실행하게 한다.

### B-1. Vercel CLI 설치 확인 (에이전트 실행)

```bash
vercel --version
```
- 실패 → `npm install -g vercel` 설치 후 다시 확인

### B-2. 로그인 — 사용자가 별도 터미널에서 직접

```
🧑‍💻 새 터미널 창을 열고 (Claude의 ! 접두사 말고) 프로젝트 폴더에서 실행:

  cd [프로젝트 경로]
  vercel login

  1. ↑↓ 방향키로 "Continue with GitHub" 선택 → Enter
  2. 브라우저가 열리면 로그인 → 권한 허용
  3. 터미널에 "Success!"가 뜰 때까지 기다리기
```
사용자가 끝났다고 알리면 확인한다:
```bash
vercel whoami
```
- 사용자명 출력 → ✅ 로그인 완료. 안 되면 별도 터미널에서 `vercel login`을 다시 하도록 안내한다.

### B-3. 배포 — 사용자가 별도 터미널에서 직접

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

사용자에게 배포된 URL을 물어본 뒤 (방법 A는 대시보드 화면, 방법 B는 터미널 출력), `[배포된_URL]`을 실제 값으로 바꿔 실행한다:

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

정상 응답이면 배포 URL을 `vibe-coder-kit.json`에 기록한다. `/vibe-start`가 이 기록으로 배포 완료를 알아본다
(대시보드 배포는 프로젝트 폴더에 `.vercel` 폴더를 만들지 않기 때문이다):

```bash
node -e "
const fs=require('fs');
const f='vibe-coder-kit.json';
let d={version:1,accounts:{}};
try{ d=JSON.parse(fs.readFileSync(f,'utf8')); }catch{}
d.deployUrl='[배포된_URL]'; d.updatedAt=new Date().toISOString();
fs.writeFileSync(f, JSON.stringify(d,null,2)+'\n');
console.log('SAVED: '+d.deployUrl);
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
- `ONLY_PLACEHOLDER` → "아직 진짜 키가 없어서 지금 등록할 건 없어요. 나중에 키를 넣으면 아래 방법으로 등록하세요."만 안내
- `HAS_REAL_KEYS` → 등록 방법 안내:

```
⚠️ .env.local의 키는 Vercel에 자동으로 올라가지 않아요 (.gitignore가 막으니까요).
   배포된 앱에서도 작동하게 하려면 대시보드에 등록:
   1. https://vercel.com → 프로젝트 클릭
   2. Settings → Environment Variables
   3. Key/Value 입력 → Save (Production 체크)
   4. Deployments → 최신 배포 → Redeploy (또는 git push)
```

---

## 완료 메시지 (예시)

```
🎉 배포 완료!

✅ 로컬 빌드 통과
✅ 배포 완료 ([방법 A: GitHub 자동배포 / 방법 B: CLI])
✅ 사이트 정상 응답 (200 OK)

🌐 내 앱 URL:
   https://내-앱-이름.vercel.app

📤 이 링크를 친구에게 공유해 보세요!

💡 앞으로 업데이트하는 법:
   - 방법 A로 배포했다면: 코드 수정 → git add . && git commit -m "..." && git push
     → Vercel이 자동으로 다시 배포 (제일 편해요!)
   - 방법 B(CLI)라면: 별도 터미널에서 vercel --prod
```

---

## 오류 처리

| 상황 | 해결 |
|------|------|
| `vercel login`이 `!` 접두사로 안 됨 | 별도 터미널에서 실행. 더 쉬운 건 방법 A(대시보드 Import) |
| 대시보드에 저장소가 안 보임 | Vercel Import 화면의 "Adjust GitHub App Permissions"에서 해당 저장소 접근 허용 |
| 빌드 오류 | `npm run build`로 로컬에서 먼저 고친 뒤 다시 배포 |
| 배포된 앱에서 기능이 안 됨 | 환경변수 미등록일 가능성 → 대시보드 Settings → Environment Variables 등록 후 Redeploy |
| URL 접속 안 됨 | 배포 직후 1~2분 기다린 뒤 재시도. 대시보드에서 배포 상태(Building/Ready) 확인 |
| 커스텀 도메인을 쓰고 싶음 | 대시보드 → 프로젝트 → Settings → Domains |
